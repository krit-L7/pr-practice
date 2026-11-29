# 核心业务流程（BUSINESS_FLOWS）

> 以真实调用链为准。行号可能随代码演进变化，定位时优先使用函数名。

## 1. 统一推理中继（ATaaS 主链路）

### 1.1 入口

- Nginx 将 `/v1/**` 转到 `gateway:3000`。
- Axum 路由：`backend/src/app.rs` 中 `/v1/{*path}` → `ataas::proxy::handle_unified`；fallback 同样指向该 handler。

### 1.2 调用链

```text
app.rs router
└─ ataas::proxy::handle_unified                 (ataas/proxy.rs)
   └─ handle_internal                           (隐私门禁)
      └─ handle_internal_unprotected
         ├─ proxy::request::read_raw_proxy_request
         ├─ proxy::native::inspect              (解析 operation/model/stream)
         ├─ proxy::endpoint::resolve_route_identity
         ├─ ataas::auth::authenticate_candidates_with_model
         ├─ ataas::unified::prepare             (资源绑定/模型解析)
         ├─ billing::create_request             (relay_proxy_requests)
         ├─ billing::reserve_request            (relay_billing_operations)
         └─ unified::execute
            └─ unified::run
               ├─ unified::select
               ├─ unified::start_request
               ├─ billing::mark_dispatching
               ├─ reqwest / protocol-adapter / subscription-adapter
               ├─ unified::failure             (健康/冷却/能力)
               └─ unified::respond
                  └─ billing::settle / refund_request
```

### 1.3 流程

```mermaid
sequenceDiagram
    participant C as Client
    participant G as gateway
    participant DB as PostgreSQL
    participant R as Redis
    participant U as Upstream

    C->>G: POST /v1/chat/completions
    G->>G: 隐私策略门禁
    G->>DB: 认证 Token、用户、配额
    G->>G: native::inspect 解析
    G->>DB: create_request (created)
    G->>DB: reserve_request (扣减额度)
    loop attempts <= 16
        G->>DB: select 候选渠道/池/端点/密钥
        G->>R: 在途计数
        G->>DB: mark_dispatching (attempt)
        G->>U: 发送上游请求
        alt 可重试失败
            G->>DB: 记录失败/能力/冷却
        else 成功
            G->>G: 流式回传
        end
    end
    G->>DB: settle 或 refund
    G->>DB: 写 logs/quota_data
    G-->>C: 透明响应
```

### 1.4 关键方法

| 方法 | 文件 | 作用 |
|---|---|---|
| `handle_unified` | `backend/src/ataas/proxy.rs` | ATaaS 统一入口 |
| `handle_internal` | 同上 | 隐私门禁、认证、脱敏、响应还原 |
| `handle_internal_unprotected` | 同上 | 解析、认证、配额、定价、预留、分派 |
| `unified::execute` / `run` | `backend/src/ataas/proxy/unified.rs` | 尝试循环、总超时、派发、结算 |
| `unified::select` | 同上 | 渠道/池/端点/密钥选择 |
| `unified::start_request` | 同上 | 解密密钥、改写认证、构建上游请求 |
| `unified::respond` | 同上 | 流式回传、结算/退款、健康复位 |
| `billing::reserve_request` | `backend/src/ataas/billing.rs` | 预留额度 |
| `billing::settle` | 同上 | 按实际用量结算 |
| `billing::refund_request` | 同上 | 退款 |

### 1.5 异常处理

- 认证/配额：`ApiError` 401/403/402。
- 无候选：退款 + 503。
- 上游失败：按分类记录健康/能力，排除后重试。
- 流中断/客户端断开：退款（`BillingStreamGuard::drop`）。
- 总预算耗尽：attempt 标记 `ambiguous` + 退款。

## 2. 路由选择与故障转移

### 2.1 流程

```mermaid
flowchart TD
    A[请求: group + model + operation] --> B[unified::channels]
    B --> C{按 priority 遍历渠道}
    C --> D[unified::service_pools]
    D --> E{api_key 还是 subscription?}
    E -->|api_key| F[unified::select_key]
    E -->|subscription| G[subscriptions::select_for_service_pool]
    F --> H[端点模板兼容过滤]
    H --> I[密钥 SQL + 模型能力 + 代理健康]
    I --> J[capability_allowed 负缓存过滤]
    J --> K[select_policy_candidate]
    G --> K
    K --> L{选中?}
    L -->|否| C
    L -->|是| M[返回 Selected]
    M --> N[派发]
    N -->|失败| O[failure: 冷却/禁用/能力记录]
    O --> P[排除当前 key/endpoint/pool]
    P --> C
```

### 2.2 选择算法

`backend/src/routing/selector.rs`：

1. 取最高 `priority` 候选；
2. 按 `ability_weight × channel_weight` 加权选渠道；
3. 渠道内取最高 `key_priority`；
4. 按 `key_weight / (inflight + 1)` 加权选密钥；
5. 确定性桶：`SHA256(request_id + attempt_no) % total_weight`；
6. preferred 密钥/端点可强制指定。

### 2.3 故障处理

| 失败类别 | 处理 |
|---|---|
| `credential_rejected` | `routes::mark_outcome(401)`，`auto_ban` 时 `auto_disabled` |
| `quota_exhausted` / `rate_limited` | 密钥 `cooldown`，退避 60/300s |
| 端点不支持 | `relay_endpoint_capabilities` 5 分钟负缓存 |
| 其他上游失败 | 排除 `(endpoint, key)` 或整个池，继续 |
| 出口代理不可用 | 记录代理失败并排除 |
| 流中断 | 不回退，退款并记录 |

### 2.4 健康作用域

`backend/src/ataas/key_health.rs`：

- 维度：`channel_key_id + model_name + protocol_path`；
- 配置指纹：密钥指纹 + Base URL + 认证方式 + 端点配置 + health revision；
- 状态：`unknown/healthy/open/half_open`；
- 半开探测租约 30 秒；
- 退避：认证/配额 300s 起，其他 30s 起，最多 600s。

## 3. 两阶段计费

### 3.1 状态机

ATaaS 运行时主要使用 `created → dispatching → settled/failed`；schema 还允许 `responded`/`uncertain`，Transfer 路径会用到（`backend/src/proxy/service.rs`）。

```mermaid
stateDiagram-v2
    [*] --> created: create_request
    created --> dispatching: reserve + mark_dispatching
    dispatching --> settled: 响应成功 + settle
    dispatching --> failed: 派发失败/流错误 + refund
    created --> failed: 预留失败/恢复任务
    failed --> failed: settle 早退
    settled --> failed: 后续 refund
```

注意：`headers_received` 是 **attempt** 的 `dispatch_state`，不是请求状态。`relay_proxy_attempts` 还有 `selected/dispatching/headers_received/succeeded/failed/ambiguous`。

### 3.2 调用链

```text
handle_internal_unprotected
├─ billing::create_request
├─ billing::reserve_request
└─ unified::run
   ├─ billing::mark_dispatching
   ├─ 成功 → billing::settle
   └─ 失败 → billing::refund_request
```

### 3.3 关键逻辑

- **幂等**：`relay_billing_operations.operation_key` 唯一；
- **行锁**：`users`、`tokens`、`relay_proxy_requests` 使用 `FOR UPDATE`；
- **定价快照**：预留时固化，结算按快照；
- **资金来源**：钱包 + 令牌 + 订阅；
- **流取消**：`BillingStreamGuard` Drop 时异步退款；
- **崩溃恢复**：`recover_stale_requests` 扫描 `created/dispatching` 并退款。

### 3.4 关键方法

| 方法 | 文件 |
|---|---|
| `reserve_request` | `backend/src/ataas/billing.rs` |
| `settle` | 同上 |
| `refund_request` | 同上 |
| `recover_stale_requests` | 同上 |
| `BillingStreamGuard` | `backend/src/ataas/proxy.rs` |
| Transfer `reserve/settle/refund` | `backend/src/billing/repository.rs` |

## 4. 订阅账号登录与派发

### 4.1 登录

```mermaid
sequenceDiagram
    participant Admin as 管理员
    participant G as gateway
    participant A as subscription-adapter
    participant P as Provider
    Admin->>G: POST /api/admin/subscription-accounts/{id}/login/start
    G->>A: POST /internal/accounts/{id}/login/start
    A-->>G: attempt_id + authorize_url
    G->>G: Redis 绑定 attempt→admin/account/proxy (TTL 300s)
    G-->>Admin: authorize_url
    Admin->>P: 浏览器 OAuth
    P-->>Admin: callback URL
    Admin->>G: POST /api/admin/subscription-logins/{attempt}/complete
    G->>A: POST /internal/logins/{attempt}/complete
    A->>P: 换取 token
    A->>A: 写入私有卷
    A-->>G: account_id/email
    G-->>Admin: 成功
```

### 4.2 推理派发

```text
handle_internal_unprotected
├─ subscriptions::route_is_subscription(slug)
└─ dispatch_subscription                     (ataas/proxy.rs)
   ├─ 校验 fake key 只在 Header
   ├─ Codex 历史/工具归属校验（Redis）
   ├─ subscriptions::select_for_slug
   ├─ mark_used + mark_dispatching_subscription
   ├─ privacy::outbound（例外渠道还原）
   └─ POST adapter /internal/dispatch
      ├─ provider=claude → claude_bridge.go
      ├─ provider=codex  → codex.go
      └─ provider=openai → openai.go
```

### 4.3 关键点

- 真实凭据只在 `subscription_adapter_data` 卷；
- 网关只存 `credential_ref` 与账号元数据；
- Codex 历史 TTL 1 小时、最大 4MB；
- 工具调用 ID 绑定账号，跨账号冲突拒绝；
- 失败按 `credential_invalid/quota_exhausted/rate_limited/transient_upstream` 分类；
- 订阅派发失败 → `refund_after_reservation`。

## 5. 隐私脱敏

### 5.1 流程

```mermaid
sequenceDiagram
    participant C as Client
    participant G as gateway
    participant DB as PostgreSQL
    participant W as privacy-worker
    participant U as Upstream
    C->>G: POST /v1/chat/completions
    G->>DB: relay_privacy_policy 快照
    G->>G: 仅允许 3 种 POST，拒绝有状态请求
    G->>DB: 认证 Token
    G->>W: spawn + initialize(租户 HMAC)
    G->>W: mask(body)
    W-->>G: masked body + hits/actions/blocked
    G->>DB: relay_privacy_events
    alt blocked
        G-->>C: 400
    else 放行
        G->>U: 上游请求（必要时还原例外渠道）
        U-->>G: 响应
        G->>W: restore / stream_chunk
        G-->>C: 原文响应
    end
```

### 5.2 关键点

- 每请求独立 Go 子进程，`APP_PRIVACY_MAX_INFLIGHT` 默认 32；
- 租户密钥：`HMAC(APP_PRIVACY_HMAC_KEY, "gateway-privacy-v1\0" + scope)`；
- 只支持 `/messages`、`/chat/completions`、`/responses`，且无 `previous_response_id`/`conversation`；
- 响应带非 identity `content-encoding` 时失败（fail closed）；
- `ROUTING` task-local 传递 alternate/例外渠道；
- 审计状态：`pending → completed/interrupted`。

### 5.3 关键方法

| 方法 | 文件 |
|---|---|
| `handle_internal` 隐私门禁 | `backend/src/ataas/proxy.rs` |
| `snapshot` | `backend/src/http/privacy.rs` |
| `Worker::start` | `backend/src/privacy.rs` |
| `inspect_record` | 同上 |
| `restore_scoped_response` | 同上 |
| `outbound` | 同上 |
| Go worker | `privacy-engine/cmd/privacy-worker/main.go` |

## 6. 直连渠道路径（`/{route_slug}/...`）

- `app.rs` → `proxy::service::handle_channel_proxy`。
- ATaaS：检查 `relay_channel_routes.entry_mode`；非 direct 转统一路由，direct 走 `ataas::proxy::handle_prefixed`。
- Transfer：`execute_native_proxy`：
  1. 解析目标/端点预检/Header 校验；
  2. Relay Token 认证；
  3. 限流/并发/资源准入；
  4. `billing::reserve`；
  5. 最多 3 次尝试：`routing::select_route` → 派发 → 失败排除重试；
  6. `billing::settle` / `refund`。

关键文件：`backend/src/proxy/service.rs`、`backend/src/routing/mod.rs`、`backend/src/billing/repository.rs`。

## 7. 模型托管（Manufact）

- 私网 HMAC：`/internal/v1/model-hosting/**`、`/internal/v1/model-registry/**`。
- 签名头：`x-hosting-key-id`、`x-hosting-timestamp`、`x-hosting-nonce`、`x-hosting-signature`。
- 标准部署：两端配置相同 `MODEL_GATEWAY_SERVICE_SECRET`，网关自动注册 `manufact` 客户端。
- 能力：系统/用户配置、沙箱凭证、用量游标、注册表解析/测试、跨协议转换。
- 关键文件：`backend/src/http/model_hosting.rs`、`backend/src/http/hosting_registry.rs`、`backend/src/ataas/model_hosting.rs`、`docs/model-hosting-contract.md`。

## 8. 请求标识与错误归因

- 每个请求生成 ULID `request_id`（`app.rs::observe_request`）。
- `REQUEST_ID` task-local 供深层代码读取。
- `ApiError` 统一输出 `{error:{message,type,code,source,field,request_id,details}}`。
- `source` 区分 `relay` / `upstream` / `adapter` / `upstream_transport`。
- 透明上游响应带 `TransparentUpstreamResponse` 扩展，避免网关改写并跳过 `x-request-id` 注入。

## 9. 流程相关表

| 流程 | 主要表 |
|---|---|
| 统一中继 | `relay_proxy_requests`、`relay_proxy_attempts`、`relay_channel_*` |
| 计费 | `relay_billing_operations`、`users`、`tokens`、`logs`、`quota_data` |
| 订阅 | `relay_subscription_accounts`、`relay_channel_subscription_bindings` |
| 隐私 | `relay_privacy_policy`、`relay_privacy_events` |
| 托管 | `relay_hosted_*`、`relay_sandbox_credentials`、`relay_registry_*` |
| 审计 | `audit_logs`、`relay_web_sessions` |
