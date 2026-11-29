# 关键技术（TECH_STACK）

> 只记录项目中实际使用的技术，重点说明“用在哪、怎么实现、为什么”。

## 1. Axum 0.8 + Tower

| 维度 | 内容 |
|---|---|
| 使用场景 | 统一 HTTP 入口、路由分流、中间件、Extractor、流式响应 |
| 具体实现 | `backend/src/app.rs`：`Router::new().merge(...)` 组装 management/proxy；`middleware::from_fn_with_state` 实现请求观测与 CONNECT 隧道；`DefaultBodyLimit` 限制管理端 1MB；`fallback` 兜底到统一代理 |
| 设计原因 | 类型安全路由、原生流式 Body、生态成熟；多入口网关需要清晰的路由分组 |
| 注意 | 30+ 子 Router 合并、中间件顺序隐式；`observe_request` 在 `registry_connect` 内层 |

关键点：

- `/v1/{*path}` → `ataas::proxy::handle_unified`
- `/{route_slug}/{*path}` → `proxy::service::handle_channel_proxy`
- `/api/{*path}` → 各管理模块
- `ApiError` 实现 `IntoResponse`，统一 JSON 错误

## 2. Tokio 异步运行时

| 维度 | 内容 |
|---|---|
| 使用场景 | SSE 长连接、请求超时预算、后台 worker、在途租约续期、隐私子进程、优雅退出 |
| 具体实现 | `#[tokio::main]`；`tokio::spawn` 启动 worker；`watch` 通道做 drain；`timeout_at` 控制总预算/单次尝试；`CancellationToken` 管理租约续期；`Semaphore` 限制隐私并发；`OnceCell` 复用 Redis 连接；`task_local!` 传递 request_id 与隐私上下文 |
| 设计原因 | 高并发 I/O + 长流；同步线程模型无法支撑 |
| 注意 | `task_local` 隐式依赖；spawn 任务无统一监管；取消安全需逐点审计 |

关键代码：

- `backend/src/bin/relay-server.rs`：启动/退出
- `backend/src/ataas/proxy/unified.rs`：`timeout_at`
- `backend/src/routing/inflight.rs`：`select!` + 续期
- `backend/src/privacy.rs`：`Semaphore` + `ROUTING`

## 3. SQLx + PostgreSQL

| 维度 | 内容 |
|---|---|
| 使用场景 | 认证、路由候选、计费、审计、迁移 |
| 具体实现 | `PgPool`；`sqlx::query/query_scalar/query_as` 原生 SQL；事务 + `FOR UPDATE`；`ON CONFLICT DO NOTHING` 幂等；`sqlx::migrate!`（Transfer）+ 自定义 `relay_schema_migrations`（ATaaS） |
| 设计原因 | 资金/额度强一致；候选查询需要 CTE/窗口函数/JSONB；双 schema 需要自定义迁移 |
| 注意 | 主要用运行时 SQL，无编译期列检查；长 SQL 可读性差；双轨迁移维护成本高 |

关键代码：

- `backend/src/db.rs`：`migrate_for_profile`、`migrate_ataas_migrations`
- `backend/src/ataas/billing.rs`：`reserve_request`、`settle`、`refund_request`
- `backend/src/ataas/routes.rs`：候选 SQL
- `backend/src/routing/selector.rs`：加权算法

## 4. Redis + Lua

| 维度 | 内容 |
|---|---|
| 使用场景 | 多窗口限流、在途租约、会话缓存、nonce 防重放、路由亲和、Codex 历史 |
| 具体实现 | `redis 0.32` + `ConnectionManager` + `OnceCell`；Lua 脚本保证原子性；ZSET 做租约；`SET NX EX` 做 nonce；`SETEX` 做亲和 |
| 设计原因 | 多副本共享状态；Lua 原子检查/扣减；TTL 自清理 |
| 注意 | Redis 成为强依赖；Lua 调试成本；集群模式下 key slot 需注意 |

关键代码：

- `backend/src/cache.rs`：会话、nonce、活跃 SSE
- `backend/src/rate_limit/redis.rs`：4 窗口 Lua
- `backend/src/routing/inflight.rs`：ZSET 租约 + 续期
- `backend/src/routing/affinity.rs`：路由亲和

## 5. 加密与密钥管理

| 维度 | 内容 |
|---|---|
| 使用场景 | 上游密钥、Relay Token、会话、CSRF、密码 |
| 具体实现 | XChaCha20-Poly1305 + AAD；HMAC-SHA256 摘要；Argon2/bcrypt；`VersionedKeyring`；`SecretString/SecretBox/Zeroizing`；手写 `Debug` redaction |
| 设计原因 | 密钥不落明文；支持轮换；AAD 绑定渠道/密钥身份；内存零化 |
| 注意 | 无 KMS/HSM；轮换需保留旧版本；默认密钥环回退是风险点 |

关键代码：

- `backend/src/crypto.rs`：`TokenCrypto`、`ChannelKeyCrypto`、`channel_key_aad`
- `backend/src/config.rs`：`VersionedKeyring`、`parse_keyring`
- `backend/src/auth/session.rs`、`csrf.rs`

## 6. SSE 流式转发

| 维度 | 内容 |
|---|---|
| 使用场景 | LLM 流式响应、用量捕获、错误事件检测、客户端断开退款 |
| 具体实现 | `reqwest::Response::bytes_stream()` + `async_stream`；`stream::once(...).chain(...)` 回填首包；`preflight_response` 首包预检；`SseErrorObserver`；`completion::track`；32MB 捕获上限；idle/max 双超时 |
| 设计原因 | 低延迟、背压自然、流中错误可检测、用量可计费 |
| 注意 | 捕获缓冲内存压力；协议解析手写；流开始后不换上游 |

关键代码：

- `backend/src/ataas/proxy/unified.rs::respond`
- `backend/src/proxy/completion.rs`
- `backend/src/proxy/response.rs`
- `backend/src/ataas/proxy.rs::preflight_response`

## 7. 路由选择与故障转移

| 维度 | 内容 |
|---|---|
| 使用场景 | 多渠道/池/端点/密钥选择，失败切换 |
| 具体实现 | 最高 priority → 渠道加权 → 密钥 priority → `weight/(inflight+1)` 加权；确定性哈希桶；排除集合；`relay_channel_key_health` 作用域健康；`relay_endpoint_capabilities` 5 分钟负缓存 |
| 设计原因 | 可解释、可测试、重试不重复选坏密钥；避免热点；按模型/协议精确隔离 |
| 注意 | 启发式非最优；候选 SQL 较重；16 次尝试需预算约束 |

关键代码：

- `backend/src/routing/selector.rs`
- `backend/src/ataas/routes.rs`
- `backend/src/ataas/proxy/unified.rs::select/failure`
- `backend/src/ataas/key_health.rs`

## 8. 两阶段计费

| 维度 | 内容 |
|---|---|
| 使用场景 | 请求前冻结额度、请求后按用量结算、失败退款 |
| 具体实现 | `relay_billing_operations` + `operation_key` 幂等；`FOR UPDATE` 锁用户/令牌/请求；预留时固化 pricing snapshot；`BillingStreamGuard` Drop 退款；`recover_stale_requests` 恢复 |
| 设计原因 | 防止并发超扣/重复扣；崩溃可恢复；价格变更不影响在途请求 |
| 注意 | 用户/令牌行锁是吞吐瓶颈；订阅+钱包+令牌逻辑复杂；operation 表需归档 |

关键代码：

- `backend/src/ataas/billing.rs`
- `backend/src/ataas/proxy.rs::BillingStreamGuard`
- `backend/src/billing/repository.rs`（Transfer）

## 9. Go 子进程 + stdio JSON-line

| 维度 | 内容 |
|---|---|
| 使用场景 | 隐私脱敏/PII 检测 |
| 具体实现 | 每请求 `tokio::process::Command` 启动 `privacy-worker`；stdin/stdout 一行 JSON 命令/响应；15s 超时；32MB 行上限；`kill_on_drop`；`APP_PRIVACY_MAX_INFLIGHT` 信号量；租户 HMAC |
| 设计原因 | 复用 Go 脱敏/ONNX 生态；进程隔离避免租户占位符串数据；流式还原需要长驻状态 |
| 注意 | 进程启动开销；高并发内存/CPU；JSON-line 大请求上限 |

关键代码：

- `backend/src/privacy.rs::Worker`
- `privacy-engine/cmd/privacy-worker/main.go`

## 10. Go 适配器服务

| 维度 | 内容 |
|---|---|
| 使用场景 | 跨协议转换、订阅 OAuth/CLI 执行 |
| 具体实现 | 私网 HTTP `/internal/dispatch`；`X-Adapter-Token`；protocol-adapter 单次上游、不跟随重定向/不用环境代理；subscription-adapter 按 provider 分派；Claude 走 CLI + MCP；Codex/OpenAI 走 Responses API |
| 设计原因 | 复用 Magpie 编解码；订阅凭据隔离在主进程外；Rust 专注认证/路由/计费 |
| 注意 | 多一次网络跳转；静态 Token 无 mTLS；适配器升级需与主进程契约同步 |

关键代码：

- `protocol-adapter/main.go`
- `subscription-adapter/main.go`
- `subscription-adapter/claude_bridge.go`、`codex.go`、`openai.go`
- `backend/src/ataas/protocol_adapter.rs`

## 11. 可观测性

| 维度 | 内容 |
|---|---|
| 使用场景 | 请求追踪、延迟分布、依赖健康、告警 |
| 具体实现 | `tracing` 结构化 JSON；ULID request_id；`Telemetry` 手写 Prometheus 文本；独立 9100 监听；Nginx JSON access log；Prometheus 抓取 + alerts |
| 设计原因 | 黑盒链路需要 request_id 串联；指标轻量、无额外依赖 |
| 注意 | 无 OpenTelemetry span；进程内聚合重启归零；标签基数受控 |

关键代码：

- `backend/src/app.rs::observe_request`
- `backend/src/telemetry.rs`
- `deploy/prometheus/`
- `deploy/nginx/nginx.conf`

## 12. 安全防护

| 维度 | 内容 |
|---|---|
| 使用场景 | SSRF、Header 注入、CSRF、会话劫持、越权 |
| 具体实现 | SSRF：DNS 解析 + 私有 IP 拒绝 + `resolve_to_addrs` 固定 + `no_proxy` + 禁止重定向；Header 过滤：hop-by-hop/Cookie/Origin/`x-forwarded-*`/`sec-fetch-*`；CSRF：HMAC + Origin/Referer；会话：HttpOnly/SameSite/Secure；RBAC + `admin_permissions` |
| 设计原因 | 公网网关持有上游密钥，必须默认拒绝 |
| 注意 | 自定义 Base URL 放宽模式；适配器静态 Token；可增加 CSP/HSTS 细化 |

关键代码：

- `backend/src/proxy/ssrf.rs`
- `backend/src/proxy/headers.rs`
- `backend/src/auth/session.rs`、`csrf.rs`、`rbac.rs`
- `backend/src/http/client_ip.rs`

## 13. 前端技术栈

| 维度 | 内容 |
|---|---|
| 使用场景 | 管理控制台 |
| 具体实现 | React 19 + Rsbuild 2 + Semi Design；React Router 6；Axios 拦截器自动 CSRF、错误本地化、GET 去重；SWR 数据获取；i18next；VChart |
| 设计原因 | 大量表格/表单/图表；需要组件库与国际化；Rsbuild 构建快 |
| 注意 | JS/TS 混用；两套前端（`web/console` 与 `web/`）重复；包体较大 |

关键代码：

- `web/console/src/index.jsx`
- `web/console/src/App.jsx`
- `web/console/src/helpers/api.js`
- `web/console/src/helpers/csrf.js`
- `web/console/rsbuild.config.ts`

## 14. 部署与运行

| 维度 | 内容 |
|---|---|
| 使用场景 | 生产交付、升级、备份 |
| 具体实现 | Docker Compose 多服务；Nginx TLS/静态/反代；PostgreSQL + pgBackRest；Redis AOF；Prometheus；K8s manifests；systemd 备份/恢复演练；preflight/render/prod-up 脚本 |
| 设计原因 | 可重复构建、密钥隔离、健康检查、优雅 drain |
| 注意 | Compose 文件组合复杂；65 分钟 stop grace；K8s 默认单副本；`docs/` 被 Git 忽略 |

关键代码：

- `deploy/compose.yaml`
- `deploy/nginx/conf.d/default.conf`
- `deploy/scripts/preflight.sh`、`prod-up.sh`、`drain.sh`
- `k8s/manifests/`

## 15. 设计模式与取舍

| 模式 | 落地 |
|---|---|
| Facade | `AppState` |
| Middleware Chain | Axum `layer` |
| Repository | `repository/`、`ataas/*` 查询函数 |
| Strategy | 路由选择、适配器 provider 分派 |
| State Machine | 请求状态、计费 operation |
| Circuit Breaker | `relay_channel_key_health`、`relay_channel_routes.health_state` |
| Idempotency Key | `operation_key` |
| RAII Guard | `BillingStreamGuard`、`InflightLease` |
| Task-local Context | `REQUEST_ID`、`ROUTING` |
| Adapter | protocol/subscription adapter |
| Negative Cache | `relay_endpoint_capabilities` |
| Snapshot | pricing snapshot |

**主要取舍**：

- 双 profile 兼容旧系统，但增加维护成本。
- Rust + Go 混合架构复用生态，但增加部署与契约复杂度。
- 手写指标与 SSE 解析轻量可控，但缺少通用追踪/协议框架。
- 行锁 + 事务保证资金一致，但高并发下需要容量规划与可能的账本化改造。
