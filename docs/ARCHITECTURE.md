# 系统架构（ARCHITECTURE）

> 基于仓库实际代码。重点描述组件边界、模块职责、依赖方向与核心交互。

## 1. 整体架构

```mermaid
graph LR
    C[客户端 / SDK] --> N[Nginx / Ingress]
    N -->|/api, /v1, /{route_slug}, /hosting| G[Rust gateway]
    G --> P[(PostgreSQL)]
    G --> X[(Redis)]
    G -->|可选| E[出口代理]
    G -->|原生/直连| U[上游 LLM Provider]
    G -->|内部 HTTP| PA[protocol-adapter]
    G -->|内部 HTTP| SA[subscription-adapter]
    G -->|stdio 子进程| PW[privacy-worker]
    G -->|私网 HMAC| M[Manufact 后端]
    PR[Prometheus] -->|/metrics :9100| G
```

### 进程/服务

| 组件 | 形态 | 职责 | 入口 |
|---|---|---|---|
| Nginx | 容器 | TLS、静态控制台、反代、屏蔽 `/internal` 与 `/metrics` | `deploy/nginx/` |
| gateway | Rust 进程 | 认证、路由、计费、审计、上游派发 | `backend/src/bin/relay-server.rs` |
| protocol-adapter | Go 进程 | 跨协议转换，单次上游请求 | `protocol-adapter/cmd/protocol-adapter` |
| subscription-adapter | Go 进程 | 订阅登录、刷新、Claude/Codex/OpenAI 执行 | `subscription-adapter/main.go` |
| privacy-worker | Go 子进程 | 每请求独立 PII 脱敏/还原 | `privacy-engine/cmd/privacy-worker` |
| PostgreSQL | 数据库 | 业务、配置、计费、审计真相 | `backend/migrations/` |
| Redis | 缓存/协调 | 会话、限流、在途、熔断、nonce、订阅历史 | `backend/src/cache.rs` |
| Prometheus | 监控 | 抓取 `gateway:9100/metrics` | `deploy/prometheus/` |

## 2. 后端模块职责

模块来自 `backend/src/lib.rs`：

| 模块 | 职责 | 关键文件 |
|---|---|---|
| `app` | Router 装配、请求观测中间件、Request ID | `app.rs` |
| `config` | 环境变量、版本化密钥环、超时、profile | `config.rs` |
| `state` | `AppState`：配置、PgPool、Redis、运行时设置、监控 | `state.rs` |
| `db` | 连接池、双轨迁移、schema 校验 | `db.rs` |
| `error` | `ApiError` 与统一 JSON 响应 | `error.rs` |
| `auth` | Web 会话、CSRF、Relay Token、RBAC | `auth/` |
| `http` | 所有管理 API | `http/` |
| `proxy` | 直连中继、请求解析、派发、SSRF、Header 过滤 | `proxy/` |
| `routing` | 选择、健康、熔断、重试、在途、亲和 | `routing/` |
| `billing` | Transfer profile 计费 | `billing/` |
| `ataas` | ATaaS profile 全部业务 | `ataas/` |
| `repository` | Transfer SQL 仓储 | `repository/` |
| `domain` | 领域模型 | `domain/` |
| `migration` | One-API/ATaaS 迁移与 cutover | `migration/` |
| `workers` | Outbox、计费恢复、运维、隐私清理 | `workers/` |
| `privacy` | 隐私策略、worker 生命周期、审计 | `privacy.rs`、`privacy/` |
| `commerce` | 商品、订单、支付事件、兑换码 | `commerce/` |
| `operations` | 渠道探测与调度 | `operations/` |
| `tasks` | 异步任务观测 | `tasks/` |
| `performance` | 磁盘缓存、系统监控、性能采样 | `performance/` |
| `rate_limit` | Redis 限流与并发租约 | `rate_limit/` |
| `telemetry` | Prometheus 指标 | `telemetry.rs` |
| `runtime_settings` | 数据库/Redis 热更新设置 | `runtime_settings.rs` |
| `classic` | new-api 兼容辅助 | `classic.rs` |

## 3. 模块依赖关系

```mermaid
graph TD
    APP[app.rs] --> HTTP[http::*]
    APP --> PROXY[proxy::service]
    APP --> ATAAS_PROXY[ataas::proxy]
    HTTP --> AUTH[auth]
    HTTP --> REPO[repository / ataas]
    HTTP --> BILLING[billing]
    ATAAS_PROXY --> ATAAS_ROUTES[ataas::routes]
    ATAAS_PROXY --> ATAAS_BILLING[ataas::billing]
    ATAAS_PROXY --> ROUTING[routing]
    ATAAS_PROXY --> PRIVACY[privacy]
    ATAAS_PROXY --> ADAPTER[protocol/subscription adapter]
    PROXY --> ROUTING
    PROXY --> BILLING
    ROUTING --> DB[(PostgreSQL)]
    ROUTING --> REDIS[(Redis)]
    BILLING --> DB
    ATAAS_BILLING --> DB
    PRIVACY --> PW[privacy-worker]
    AUTH --> DB
    AUTH --> REDIS
    ALL[所有模块] --> STATE[AppState]
    ALL --> ERROR[ApiError]
```

**依赖原则**：

- `AppState` 是共享 Facade，所有 handler 通过它访问配置、DB、Redis、监控。
- 业务模块不直接互相 import 过多；跨域通过 `ataas::*`、`repository::*` 的函数边界。
- 适配器只通过 HTTP/stdio 协议交互，不共享数据库。
- `privacy` 通过 `task_local!` 向深层路由调用暴露约束，避免污染函数签名。

## 4. 两套 DatabaseProfile

| Profile | 触发 | Schema | 业务实现 |
|---|---|---|---|
| `Transfer` | `APP_ENVIRONMENT=test` 默认；或显式 `APP_DATABASE_PROFILE=transfer` | `backend/migrations/`，UUID 主键 | `proxy/`、`routing/`、`billing/`、`repository/` |
| `Ataas` | development/production 默认 | `backend/migrations/ataas_runtime/`，bigint 主键 + `relay_*` 扩展 | `ataas/`、`http/classic.rs` |

代码分叉点：

- `db::migrate_for_profile`（`backend/src/db.rs`）；
- `AppState::load` 选择 `RuntimeSettingsService::load` / `ataas_load`；
- `proxy::service::handle_native_proxy` / `handle_channel_proxy` 在 ATaaS 下转调 `ataas::proxy`；
- `ataas::proxy::handle_unified` 在非 ATaaS 下返回不支持。

## 5. 核心组件交互

### 5.1 推理请求

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Nginx
    participant A as app.rs
    participant P as ataas::proxy
    participant R as ataas::routes
    participant B as ataas::billing
    participant U as Upstream/Adapter
    C->>N: POST /v1/chat/completions
    N->>A: 反代
    A->>P: handle_unified
    P->>P: 隐私门禁 + 认证 + 配额
    P->>B: create_request + reserve
    loop 最多 16 次
        P->>R: select 渠道/池/端点/密钥
        P->>U: 派发
        alt 可重试失败
            P->>P: 记录健康/能力并排除
        else 成功
            P->>B: settle
        end
    end
    P-->>C: 透明响应
```

### 5.2 管理端

- 会话：`/api/auth/csrf` → `/api/auth/login` → Cookie（HttpOnly/SameSite/Secure），数据库存 HMAC 摘要。
- 权限：`auth/rbac.rs` + `admin_permissions`。
- 兼容：`http/classic.rs` 提供 new-api 风格 `/api/user/*`、`/api/channel/*` 等。

### 5.3 适配器边界

| 边界 | 协议 | 认证 | 数据 |
|---|---|---|---|
| gateway → protocol-adapter | HTTP `/internal/dispatch` | `X-Adapter-Token` | 已解密的上游密钥、目标 URL/IP、请求体 |
| gateway → subscription-adapter | HTTP `/internal/dispatch` | `X-Adapter-Token` | account_id、scope、credential_ref、请求体、出口代理 |
| gateway → privacy-worker | stdio JSON-line | 租户 HMAC | 请求/响应 JSON、流式块 |
| Manufact → gateway | 私网 HMAC `/internal/v1/*` | HMAC 签名 | 托管配置、注册表、用量 |

## 6. 设计原则与取舍

| 原则 | 落地 |
|---|---|
| PostgreSQL 是业务真相 | 用户、渠道、密钥、额度、请求事实、审计全部落库 |
| Redis 是可重建运行时状态 | 会话缓存、限流、在途、熔断、nonce、订阅历史 |
| 适配器隔离高风险逻辑 | 订阅凭据、协议编解码、PII 检测不进入主进程 |
| 失败可恢复 | 请求状态机、计费 operation 幂等、stale 恢复、RAII 退款 |
| 默认安全 | SSRF 固定解析、Header 过滤、CSRF、非 root/只读容器、`/internal` 屏蔽 |
| 透明优先 | 请求/响应默认不改写，仅模型映射/隐私/协议转换时重写 |

**主要取舍**：

- Rust 主进程 + Go 适配器增加一次网络跳转，但换来了生态复用与安全隔离。
- 手写 Prometheus 文本而非通用 metrics 库，轻量但缺少分布式追踪。
- 双 profile 兼容旧系统，但增加维护成本；长期应规划 Transfer 下线。

## 7. 部署拓扑

| 环境 | 拓扑 |
|---|---|
| 开发 | 本机 Rust + 本机/容器 Postgres/Redis + 容器适配器 + Rsbuild dev server |
| 生产 Compose | Nginx（edge）→ gateway（edge/data/egress）→ Postgres（data/backup_egress）、Redis（data）、适配器（data/egress） |
| 单机 | web + gateway + 适配器 + Postgres + Redis，TLS 由外部 LB 终止 |
| K8s | Ingress → relay-web → gateway → 外部 Postgres/Redis；protocol-adapter 私有 NetworkPolicy |

## 8. 已知架构风险（详见 CONFIGURATION.md）

- 生产未显式配置密钥环时，代码会回退到内置固定密钥。
- 旧版/单机 Compose 可能直接发布 gateway 端口，绕过 Nginx 的 `/internal` 屏蔽。
- 生产 Compose 的只读根文件系统与默认磁盘缓存/生成资产目录不匹配（待确认是否启用）。
- `docs/` 被 `.gitignore` 忽略，本文档默认不进入 Git。
