本文演示如何把一个运行在 Kubernetes 上的模型服务接入网关，使用 EPP 做调度，并在控制面完成配置后通过 curl 验证。即使你没有太多网关经验，也可以按步骤完成。

本文的示例环境如下，实际操作时请替换成你自己的地址和名称。

- 控制面：`http://172.19.1.187:30183`，账号 `admin`，密码 `admin`
- 网关入口（BFE）：`http://172.19.1.187:30180`
- 网关监控：`http://172.19.1.187:30421`

## 目录

- [使用 EPP 调度 K8s 模型服务并验证](#使用-epp-调度-k8s-模型服务并验证)
  - [目录](#目录)
  - [一、目标与整体链路](#一目标与整体链路)
  - [二、组件、端口与命名](#二组件端口与命名)
  - [三、前置条件](#三前置条件)
  - [四、部署 K8s 模型服务](#四部署-k8s-模型服务)
  - [五、控制面配置模型服务商](#五控制面配置模型服务商)
  - [六、控制面配置 AI 业务集群（EPP）](#六控制面配置-ai-业务集群epp)
  - [七、创建 API Key 与路由规则](#七创建-api-key-与路由规则)
  - [八、用 curl 验证](#八用-curl-验证)
  - [九、常见问题：传输与调度报错](#九常见问题传输与调度报错)
  - [十、常见问题：配置与验证](#十常见问题配置与验证)
  - [十一、清理与命名速查](#十一清理与命名速查)
  - [附录 A：模型服务部署清单](#附录-a模型服务部署清单)
  - [附录 B：ai-gateway-controller 部署要点](#附录-bai-gateway-controller-部署要点)
  - [附录 C：EPP 部署与注意事项](#附录-cepp-部署与注意事项)

## 一、目标与整体链路

完成后，客户端请求网关的 `/v1/chat/completions`，网关会先向 EPP 询问应该把请求发到哪个模型实例，再把请求转发过去。整条链路分为五段：

1. 模型工作负载运行在 K8s，暴露一个带标签的 Service。
2. ai-gateway-controller 发现该 Service，把实例列表上报到控制面，形成 K8s 实例池。
3. EPP 从控制面拉取调度配置，为对应集群创建调度单元（cell）。
4. 控制面里配置模型服务商、AI 业务集群、API Key 与路由规则，并生成 BFE 配置。
5. BFE 按路由和 EPP 决策转发请求，客户端拿到模型回复。

本文用到的命名对应关系如下，先记住它，后面每一步都会用到：

| 概念 | 本文示例名称 | 说明 |
|------|--------------|------|
| K8s 模型服务 | `vllm-llama3-8b-instruct-svc` | 位于 `default` 命名空间，端口 8000 |
| K8s 实例池 | `k8s_default_vllm-llama3-8b-instruct-svc_http_szyf` | 控制器自动生成 |
| 模型服务商 | `vllm` | 引用上面的 K8s 实例池 |
| AI 业务集群 | `vllm-cluster` | 为了与服务商区分，本文使用该名称 |
| API Key | `AI_product-...` | 客户端请求头里携带 |

> 请保证集群名、API Key 路由目标、curl 使用的 Key 三者一致。

## 二、组件、端口与命名

先确认各组件的职责和端口，排查问题时能快速定位是哪个环节出错。

| 组件 | 命名空间与名称 | 端口 | 作用 |
|------|----------------|------|------|
| BFE 数据面 | `ai-gateway-system/bfe` | 8080（NodePort 30180） | 对外入口，转发模型请求 |
| 控制面 API | `ai-gateway-system/ai-gateway-api` | 8183（NodePort 30183） | 配置存储与下发、控制台页面 |
| 控制器 | `ai-gateway-system/bfe-ai-gateway-controller` | 9080/9081 | 发现 K8s Service 并上报实例池 |
| EPP | `ai-gateway-system/epp-0`、`epp-1` | 9002/9003/9090 | 推理调度，向 BFE 返回目标实例 |
| 模型服务 | `default/vllm-llama3-8b-instruct-svc` | 8000 | 被调度的推理后端 |

EPP 的 9002 是调度 gRPC 端口，9003 是健康检查，9090 是指标。模型服务只需要一个命名端口，本文示例叫 `http`。

## 三、前置条件

开始前确认以下条件已满足，否则后面会卡住。

- 已有一个可用的 Rainway AI Gateway，控制台能打开并登录。
- 拥有集群管理权限，能创建 Namespace、Deployment、Service、StatefulSet。
- 节点能拉取 `llm-d-inference-sim`、`ai-gateway-epp` 等镜像。
- 本机可执行 `kubectl` 和 `curl`，并能访问节点的 NodePort。

## 四、部署 K8s 模型服务

这一步部署一个兼容 OpenAI 接口的模拟推理服务，并为它创建带标签的 Service。控制器只发现带正确标签、且端口有名字的 Service。

在 `default` 命名空间应用示例清单。关键内容如下，完整文件为 `llm-d-inference-sim-deploy.yaml`：

```yaml
apiVersion: v1
kind: Service
metadata:
  name: vllm-llama3-8b-instruct-svc
  namespace: default
  labels:
    ai-gateway-api-name: demo-test
spec:
  selector:
    app: vllm-llama3-8b-instruct
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
      name: http
  type: ClusterIP
```

这里有两个必须满足的约定：

- Service 必须带标签 `ai-gateway-api-name`，其值要能被控制器的 `-ai-gateway-api-name` 参数匹配（`*` 表示任意值）。
- `ports` 里的每个端口必须有 `name`，控制器按「命名空间 + 服务名 + 端口名」生成池名。

执行并确认成功：

```bash
kubectl apply -f deploy/llm-d-inference-sim-deploy.yaml
kubectl get pods -n default -l app=vllm-llama3-8b-instruct
kubectl get svc  -n default vllm-llama3-8b-instruct-svc
```

预期结果是 3 个 Pod 处于 `Running`，Service 的 8000 端口正常。记下 Service 的命名空间、名称和端口名，下一步要用。

## 五、控制面配置模型服务商

登录控制面后，先在「模型服务商」里创建 `vllm`，让它引用控制器发现的 K8s 实例池。

操作步骤：

1. 打开「模型服务商」，点击新建。
2. 名称填 `vllm`，模型协议勾选 `openai`。
3. 实例来源选择「K8s 实例池（k8s_pool）」。
4. K8s 池名称从下拉里选择 `k8s_default_vllm-llama3-8b-instruct-svc_http_szyf`。
5. 模型列表接口填协议 `http`、URI `/v1/models`,获得model server提供的模型。
6. 模型列表加入 `meta-llama/Llama-3.1-8B-Instruct`（如需 LoRA，再加 `food-review-1`），保存。

验证方式：打开该服务商详情，「服务商实例池」应显示 3 个实例，且时间接近当前。若显示「尚未同步到实例」或「池不存在」，回到附录 B 检查控制器。

## 六、控制面配置 AI 业务集群（EPP）

接着在「AI业务集群」创建 `vllm-cluster`，引用服务商 `vllm`，并启用 EPP 调度。集群是请求转发的目标单元，EPP 相关参数都在这里。

操作步骤（向导共「基础配置、超时与重传、被动健康检查、大模型配置、审核」五步）：

1. 基础配置：名称填 `vllm-cluster`，协议选 `http`，其余保持默认。
2. 超时与重传、被动健康检查：初次验证保持默认即可。
3. 大模型配置：所属服务商选 `vllm`，转发模型选择 `meta-llama/Llama-3.1-8B-Instruct`。
4. 在同一页的「均衡模式配置」里，负载均衡模式选择 `EPP（EPP 调度）`。
5. 调度参数建议：实例负载画像 `balanced`，亲和强度 `medium`，开启前缀缓存亲和性。
6. 「EPP 运行时参数」保持默认（健康检查间隔 2s、连接超时 500ms、调用超时 11s）。
7. 审核并提交。

提交后确认两点：控制面中该集群的「负载均衡模式」显示为 EPP；EPP 日志出现该集群的 `cell created`。若分配没有自动落到某个组，可在「EPP调度」页面把 `vllm-cluster` 分配给运行中的 EPP 组。

## 七、创建 API Key 与路由规则

客户端用 API Key 访问网关，Key 上的路由规则决定请求进哪个集群。这一步把 Key 指向 `vllm-cluster`。

操作步骤：

1. 打开「API Key 管理」，新建 Key。
2. 基本信息里启用该 Key，允许模型可设为「全部模型」或指定 `meta-llama/Llama-3.1-8B-Instruct`。
3. 打开「路由规则」并启用，添加一条规则,创建好后，要启用路由表。。
4. 匹配条件使用默认条件（`default_t()`，表示默认命中），目标集群选择 `vllm-cluster`，权重 100。
5. 保存后复制生成的 Key，形如 `AI_product-xxxxxxxx`。

路由规则的目标集群名必须与第六步的集群名完全一致。本文统一用 `vllm-cluster`。

## 八、用 curl 验证

用上一步复制的 Key 调用网关的 OpenAI 兼容接口。示例命令如下（其中的 Key 为演示环境示例，生产请替换为你自己的 Key）：

```bash
curl -v http://172.19.1.187:30180/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H 'Authorization: AI_product-Wu5y6cuHAFfiyNTMnwde2s1J' \
  -d '{"model":"meta-llama/Llama-3.1-8B-Instruct","messages":[{"role":"user","content":"Hello"}]}'
```

预期返回 200，响应体是一段 `chat.completion` JSON，`model` 字段为请求的模型名。模拟服务的内容是随机文本，只要结构正确即表示链路通了，例如：

```json
{"object":"chat.completion","model":"meta-llama/Llama-3.1-8B-Instruct",
 "choices":[{"index":0,"finish_reason":"stop",
 "message":{"role":"assistant","content":"..."}}]}
```

进一步确认请求确实走了 EPP，而不是退化为本地轮询。查看网关监控：

```bash
curl -s http://172.19.1.187:30421/monitor/epp_metrics \
  | grep 'epp_calls_total.*vllm-cluster'
```

预期 `result="ok"` 持续增长，且没有大量 `result="transport"` 或 `result="unknown_pool"`。同时 BFE 日志不出现 `EPP addr ... failed`。

## 九、常见问题：传输与调度报错

下面按现象给出排查入口。

**报错 server preface EOF 或连接被重置。** 说明 BFE 与 EPP 的传输方式不一致：控制面固定明文，而 EPP 开了 TLS。检查 EPP 启动日志的 `grpcTLS`，应为 `false`；若为 `true`，移除 `AI_GATEWAY_EPP_TLS_CERT` 与 `AI_GATEWAY_EPP_TLS_KEY` 后重启。

**报错 unknown inference pool。** 说明 EPP 收到了请求但没有该集群的 cell。多为 EPP 镜像过旧（按 instance-id 匹配），或 EPP 组与分配不匹配。确认镜像为 `v0.3.0`，并确认 EPP 日志出现该集群的 `cell created`。

## 十、常见问题：配置与验证

**模型服务商里看不到实例。** 检查 Service 是否带 `ai-gateway-api-name` 标签、端口是否有 `name`；再看控制器日志是否有 `replace k8s pool instances succ`。返回 402 表示 Token 缺少 `k8s_pools` 权限。

**curl 返回 404 或 500。** 多为 API Key 路由规则未启用、目标集群名写错，或集群尚未下发到 BFE。核对 Key 目标与集群名一致。

**请求成功却没走 EPP。** EPP 失败时 BFE 会退化为本地轮询，请求仍成功。用 `/monitor/epp_metrics` 的 `result` 标签确认，出现 `transport` 或 `unknown_pool` 说明仍在降级。

## 十一、清理与命名速查

验证完成后按需清理资源，先删模型服务，再删网关组件，避免残留引用。

```bash
kubectl delete -f deploy/llm-d-inference-sim-deploy.yaml
```

最后给出本文关键命名速查，便于对照控制面与 K8s：

| 位置 | 值 |
|------|----|
| Service | `default/vllm-llama3-8b-instruct-svc`，端口名 `http` |
| K8s 实例池 | `k8s_default_vllm-llama3-8b-instruct-svc_http_szyf` |
| 模型服务商 | `vllm` |
| AI 业务集群 | `vllm-cluster` |
| EPP 组（示例） | `epp-1` |
| 网关入口 | `http://172.19.1.187:30180` |
| 控制面 | `http://172.19.1.187:30183` |

## 附录 A：模型服务部署清单

本附录是第四步使用的完整清单，保存为 `llm-d-inference-sim-deploy.yaml` 后执行 `kubectl apply -f` 即可。它包含一个 3 副本的推理模拟 Deployment，以及一个带 `ai-gateway-api-name` 标签、命名端口为 `http` 的 Service。

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vllm-llama3-8b-instruct
  namespace: default
  labels:
    app.kubernetes.io/name: vllm-llama3-8b-instruct
    app.kubernetes.io/instance: vllm-llama3-8b-instruct

spec:
  replicas: 3
  selector:
    matchLabels:
      app: vllm-llama3-8b-instruct
  template:
    metadata:
      labels:
        app: vllm-llama3-8b-instruct
    spec:
      containers:
      - args:
        - --model
        - meta-llama/Llama-3.1-8B-Instruct
        - --port
        - "8000"
        - --max-loras
        - "2"
        - --lora-modules
        - '{"name": "food-review-1"}'
        image: ghcr.nju.edu.cn/llm-d/llm-d-inference-sim:latest
        imagePullPolicy: IfNotPresent
        name: vllm-sim
        env:
          - name: POD_NAME
            valueFrom:
              fieldRef:
                apiVersion: v1
                fieldPath: metadata.name
          - name: POD_NAMESPACE
            valueFrom:
              fieldRef:
                apiVersion: v1
                fieldPath: metadata.namespace
          - name: POD_IP
            valueFrom:
              fieldRef:
                apiVersion: v1
                fieldPath: status.podIP
        ports:
        - containerPort: 8000
          name: http
          protocol: TCP
---
apiVersion: v1
kind: Service
metadata:
  name: vllm-llama3-8b-instruct-svc
  namespace: default
  labels:
    app: vllm-llama3-8b-instruct
    ai-gateway-api-name: demo-test

spec:
  selector:
    app: vllm-llama3-8b-instruct
  ports:
    - protocol: TCP
      port: 8000
      targetPort: 8000
      name: http
  type: ClusterIP
```

## 附录 B：ai-gateway-controller 部署要点

> 这里采用 Rainway AI Gateway 默认的部署配置，正常安装无需改动。当控制面里「服务商看不到实例」或池名不符合预期时，用本附录逐项核对。

控制器负责把 K8s Service 的实例同步到控制面。部署参数写错会导致「服务商里看不到实例」。

控制器的关键启动参数如下，对应文件 `ai-gateway-controller-deploy.yaml`：

```yaml
args:
  - '-ai-gateway-api-name=*'
  - '-ai-gateway-api-addr=http://ai-gateway-api.ai-gateway-system.svc.cluster.local:8183/'
  - '-ai-gateway-api-token=Token <系统Token>'
  - '-k8s-cluster-name=szyf'
  - '-namespace=*'
```

各参数的注意事项：

- `-ai-gateway-api-name`：与 Service 标签匹配，`*` 表示任意值。若改成具体值，Service 标签必须等于它。
- `-ai-gateway-api-token`：必须是控制面系统 Token，且具备 `k8s_pools` 的 Update/Delete 权限，否则上报会返回 402。
- `-k8s-cluster-name`：会拼进池名，本文为 `szyf`，所以池名以 `_szyf` 结尾。
- `-namespace`：`*` 表示监听所有命名空间，但只有带标签的 Service 会被处理。
- RBAC：示例使用 `cluster-admin`。生产环境应收紧到只读 Service/Endpoints 加写入池所需的权限。

验证控制器是否正常发现：

```bash
kubectl logs -n ai-gateway-system \
  -l app.kubernetes.io/name=bfe-ai-gateway-controller --tail=30 \
  | grep -E "replace k8s pool instances succ|servie controller status"
```

预期能看到 `poolname":"k8s_default_vllm-llama3-8b-instruct-svc_http_szyf"` 且 `instances:3`。池名规则是 `k8s_<命名空间>_<服务名>_<端口名>_<集群名>`。

## 附录 C：EPP 部署与注意事项

> 这里采用 Rainway AI Gateway 默认的部署配置，正常安装无需改动。当出现 `server preface`、`unknown inference pool` 或 BFE 降级到本地轮询时，用本附录逐项核对。

EPP 是调度核心。它从控制面拉取「集群到实例组」的分配，为分配的集群创建 cell，并向 BFE 返回选中的实例地址。

本文环境使用的镜像是 `ai-gateway-epp:v0.3.0`。部署前确认 YAML 的 `image` 与实际控制面匹配，不要沿用旧标签。

实例组必须与分配对上。EPP 通过环境变量 `AI_GATEWAY_EPP_GROUP` 声明自己属于哪个组，示例用 Pod 名作为组名（`epp-0`、`epp-1`）。控制面的分配是「集群 → 组」，例如 `vllm-cluster → epp-1`。只有组名对上的 Pod 才会创建对应 cell。

关键环境变量如下：

```yaml
containers:
- name: epp
  #image: ghcr.io/rainway-ai-gateway/ai-gateway-epp:v0.3.0
  image: ghcr.nju.edu.cn/rainway-ai-gateway/ai-gateway-epp:v0.3.0
  imagePullPolicy: IfNotPresent
  env:
    - name: AI_GATEWAY_API_ADDR
      value: http://ai-gateway-api.ai-gateway-system.svc.cluster.local:8183/inner-api/v1
    - name: AI_GATEWAY_API_TOKEN
      value: <系统Token>
    - name: AI_GATEWAY_EPP_GROUP
      valueFrom:
        fieldRef:
          fieldPath: metadata.name
```

部署后，并且为集群配置 EPP 调度后，可以通过如下的方式确认 EPP 已为你的集群建出 cell：

```bash
kubectl logs -n ai-gateway-system epp-1 --tail=30 | grep -E "cell created|matches no cluster"
```

预期看到 `cell created` 且 `cell=vllm-cluster`。只分到某个组时，另一个 Pod 提示「matches no cluster」是正常的，表示它不负责该集群。
