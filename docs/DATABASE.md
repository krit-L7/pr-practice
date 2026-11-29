# 数据层（DATABASE）

> 数据库类型、核心表、关系与读写逻辑。所有表名来自迁移文件与实际 SQL。

## 1. 数据库类型

| 存储 | 用途 | 是否权威 |
|---|---|---|
| PostgreSQL 15+（生产 17） | 用户、令牌、渠道、密钥、模型、额度、请求事实、计费、审计、隐私、订阅、托管 | **是** |
| Redis 7.4 | 会话缓存、限流、在途租约、熔断、nonce、路由亲和、Codex 历史、运行时设置版本 | 否，可重建 |
| 本地磁盘 | 元数据响应缓存、生成资产 | 否 |
| 私有卷 | 订阅适配器凭据（`subscription_adapter_data`） | 是（对订阅凭据） |
| S3 兼容对象存储 | pgBackRest 备份 | 备份 |

## 2. 两套 Schema Profile

| Profile | 迁移目录 | 主键 | 适用 |
|---|---|---|---|
| `Transfer` | `backend/migrations/` | UUID | 测试、旧版 |
| `Ataas` | `backend/migrations/ataas_runtime/` | bigint identity | 开发/生产默认，One-API/new-api 兼容 |

选择逻辑：`backend/src/config.rs` 中 `Environment::Test => Transfer`，`Development | Production => Ataas`；可用 `APP_DATABASE_PROFILE` 覆盖。

迁移机制：

- Transfer：`sqlx::migrate!("./migrations")`，维护 `_sqlx_migrations`。
- ATaaS：`relay_schema_migrations(version, checksum, applied_at)`；迁移 SQL 用 `include_bytes!` 编译进二进制；SHA-256 校验；`relay_compat::prepare_before_migration` / `reconcile_after_migrations` 兼容钩子。
- 见 `backend/src/db.rs` 的 `migrate_for_profile`、`migrate_ataas_migrations`。

## 3. Transfer 核心表

| 表 | 作用 | 关键列 |
|---|---|---|
| `groups` | 用户组、倍率、并发 | `id`、`name`、`price_multiplier_bps`、`status` |
| `users` | 用户、角色、额度 | `role`、`group_id`、`quota_balance`、`used_quota`、`auth_version` |
| `web_sessions` | Web 会话 | `session_digest`、`csrf_digest`、`user_id`、过期时间 |
| `channels` | 上游渠道 | `vendor`、`base_url`、`plan_type`、`priority`、`weight`、`health_state` |
| `channel_keys` | 加密上游密钥 | `ciphertext`、`nonce`、`key_version`、`fingerprint`、`status`、`cooldown_until` |
| `models` | 模型目录与价格 | `public_name`、`upstream_name`、`price_type`、`input/output_price_per_1k` |
| `tokens` | Relay Token | `token_digest`、`quota_limit`、`quota_used`、`ip_allowlist`、`status` |
| `token_model_allowlist` | 令牌-模型白名单 | `token_id`、`model_id` |
| `channel_models` | 渠道-模型能力/路径 | `channel_id`、`model_id`、`upstream_model_name`、`native_path_pattern` |
| `abilities` | 分组-模型-渠道路由 | `group_id`、`model_id`、`channel_id`、`priority`、`weight` |
| `proxy_requests` | 请求事实 | `request_id`、`state`、`reserved/actual/charged_quota`、`pricing_snapshot` |
| `proxy_attempts` | 每次上游尝试 | `proxy_request_id`、`attempt_no`、`dispatch_state`、`error_class` |
| `quota_transactions` | 额度流水 | `operation_key`、`account_type`、`type`、`delta`、`balance_before/after` |
| `logs` | 用户可见请求日志 | `request_id`、`quota`、`input/output_tokens`、`result` |
| `outbox_events` | 事务性事件 | `aggregate_type/id`、`payload`、`processed_at` |
| `audit_logs` | 管理操作审计 | `actor_user_id`、`action`、`resource_*`、`changes` |
| `options` | 运行时设置 | `key`、`value jsonb`、`category` |

### 关系

```mermaid
erDiagram
    groups ||--o{ users : has
    groups ||--o{ abilities : defines
    users ||--o{ tokens : owns
    users ||--o{ web_sessions : has
    tokens ||--o{ token_model_allowlist : allows
    models ||--o{ token_model_allowlist : allowed
    channels ||--o{ channel_keys : has
    channels ||--o{ channel_models : exposes
    models ||--o{ channel_models : mapped
    models ||--o{ abilities : routed
    channels ||--o{ abilities : serves
    proxy_requests ||--o{ proxy_attempts : has
    proxy_requests ||--o{ quota_transactions : charges
    users ||--o{ proxy_requests : makes
    tokens ||--o{ proxy_requests : uses
```

## 4. ATaaS 核心表

ATaaS 保留 One-API/new-api 的业务表，再叠加 `relay_*` 扩展。

### 4.1 业务表（bigint 主键）

| 表 | 作用 | 关键列 |
|---|---|---|
| `users` | 用户 | `id`、`username`、`password`、`role`、`status`、`quota`、`used_quota`、`group` |
| `tokens` | Relay Token | `id`、`user_id`、`key`、`status`、`expired_time`、`remain_quota`、`unlimited_quota`、`model_limits`、`allow_ips` |
| `channels` | 上游渠道 | `id`、`type`、`key`、`status`、`name`、`base_url`、`models`、`group`、`priority`、`weight` |
| `abilities` | 分组-模型-渠道 | `group`、`model`、`channel_id`、`priority`、`weight` |
| `models` | 模型目录 | 模型名、倍率、价格等 |
| `logs` | 请求日志 | `user_id`、`model_name`、`quota`、`prompt/completion_tokens`、`channel_id`、`request_id` |
| `quota_data` | 小时聚合 | `user_id`、`model_name`、`token_used`、`quota` |
| `options` | 运行时配置 | `key`、`value` |
| `redemptions` / `top_ups` / `subscription_*` | 兑换、充值、订阅套餐 | — |
| `tasks` / `midjourneys` | 异步任务/绘图 | — |
| `passkey_credentials` / `two_fas` / `user_oauth_bindings` | 身份安全 | — |

### 4.2 relay_* 扩展表（按领域）

| 领域 | 表 |
|---|---|
| 路由 | `relay_channel_routes`、`relay_channel_id_map`、`relay_channel_groups` |
| 服务池 | `relay_channel_service_pools` |
| 端点 | `relay_channel_endpoints`、`relay_channel_endpoint_keys`、`relay_endpoint_capabilities`、`relay_endpoint_profiles` |
| 密钥 | `relay_channel_keys`、`relay_channel_key_models`、`relay_channel_key_health`、`relay_channel_key_probes` |
| 请求/计费 | `relay_proxy_requests`、`relay_proxy_attempts`、`relay_billing_operations`、`relay_outbox_events` |
| 出口代理 | `relay_egress_proxies` |
| 订阅 | `relay_subscription_accounts`、`relay_channel_subscription_bindings`、`relay_hosted_subscription_*` |
| 托管 | `relay_hosted_*`、`relay_sandbox_credentials`、`relay_registry_*`、`relay_external_principals` |
| 隐私 | `relay_privacy_policy`、`relay_privacy_events`、`relay_privacy_audit` |
| 自动路由 | `relay_auto_*`、`relay_model_scores` |
| 会话/身份 | `relay_web_sessions`、`relay_passkey_credentials`、`relay_token_id_map` |
| 运维 | `relay_channel_test_runs`、`relay_channel_test_attempts`、`relay_generated_assets` |

### 4.3 核心扩展表结构要点

**`relay_channel_routes`**

- `channel_id bigint PRIMARY KEY`
- `route_slug varchar(128) UNIQUE`，约束 `^[a-z0-9][a-z0-9_-]{0,127}$`
- `entry_mode`（direct/unified）
- `source_kind`（api_key/subscription/mixed）
- `base_url`、`upstream_auth_scheme`
- `health_state`（unknown/closed/open/half_open）
- `settings jsonb`（模型映射、协议端点、auto_ban 等）

**`relay_channel_service_pools`**

- `id uuid`、`channel_id`
- `source_kind`（api_key/subscription）
- `provider`（codex/claude）
- `priority`、`position`、`enabled`
- `models jsonb`（数组）
- `deleted_at`

**`relay_channel_endpoints`**

- `id uuid`、`channel_id`
- `template_id`（openai-chat、anthropic-messages、gemini 等）
- `base_url`、`enabled`、`position`
- `config_version`、`legacy_config jsonb`
- `service_pool_id`

**`relay_channel_keys`**

- `id uuid`、`channel_id`
- `ciphertext`、`nonce(24)`、`key_version`、`fingerprint(32)`、`last_four`
- `priority`、`weight`、`status`、`cooldown_until`、`failure_streak`
- `service_pool_id`、`pool_removed_at`
- `egress_proxy_id`

**`relay_channel_key_models`**

- 主键 `(channel_key_id, model_name)`
- `source`（fetched/manual/migrated）、`status`（active/disabled/unverified）

**`relay_channel_key_health`**

- 主键 `(channel_key_id, model_name, protocol_path)`
- `config_fingerprint`、`state`、`generation`、`failure_streak`
- `next_probe_at`、`lease_id`、`lease_until`

**`relay_proxy_requests`**

- `id uuid`、`request_id varchar(64) UNIQUE`
- `user_id bigint`、`token_id bigint`（无外键，ATaaS 表未加约束）
- `route_slug`、`requested_model`、`method`、`path`、`query`
- `state`（created/dispatching/responded/failed/uncertain/settled；ATaaS 运行时主要为 created→dispatching→settled/failed，`responded`/`uncertain` 主要由 Transfer 路径使用）
- `selected_channel_id`、`selected_channel_key_id`
- `attempt_count`、`upstream_status`
- `input_tokens`、`output_tokens`、`token_used`、`quota`
- `usage_source`、`usage_details jsonb`、`error_class`

**`relay_proxy_attempts`**

- `proxy_request_id` FK（CASCADE）
- `attempt_no`、`channel_id`、`channel_key_id`、`subscription_account_id`
- `dispatch_state`（selected/dispatching/headers_received/succeeded/failed/ambiguous）
- `request_write_started`、`upstream_headers_received`、`downstream_started`
- `error_class`、`header_latency_ms`、`total_latency_ms`、`response_bytes`
- 唯一 `(proxy_request_id, attempt_no)`

**`relay_billing_operations`**

- `operation_key UNIQUE`（`ataas-reserve:{request_id}` / `ataas-settle:{request_id}` / `ataas-refund:{request_id}`）
- `proxy_request_id`、`user_id`、`token_id`
- `operation_type`（reserve/settle/refund/usage）
- `status`（pending/applied/failed）
- `quota_delta`、`token_delta`、`payload jsonb`
- 唯一 `(proxy_request_id, operation_type)`

**`relay_subscription_accounts`**

- `id uuid`、`provider`（openai/claude/codex）
- `display_name`、`credential_ref`
- `status`（pending/connected/expired/disabled）
- `models jsonb`、健康字段

**`relay_privacy_policy`**

- 单例 `singleton boolean PRIMARY KEY`
- `version bigint`、`document jsonb`

**`relay_privacy_events`**

- 主键 `request_id text`
- `user_id`、`source`、`policy_version`、`status`
- `model`、`pii_enabled`、`hits/sources/actions/exempted_channels jsonb`
- `restore_status`（not_started/pending/completed/interrupted）
- `duration_ms`

### 4.4 ATaaS 关系图

```mermaid
erDiagram
    users ||--o{ tokens : owns
    channels ||--o{ relay_channel_routes : has
    channels ||--o{ relay_channel_service_pools : has
    relay_channel_service_pools ||--o{ relay_channel_endpoints : contains
    relay_channel_service_pools ||--o{ relay_channel_keys : contains
    relay_channel_keys ||--o{ relay_channel_key_models : exposes
    relay_channel_keys ||--o{ relay_channel_key_health : health
    relay_channel_endpoints ||--o{ relay_channel_endpoint_keys : binds
    relay_channel_keys ||--o{ relay_channel_endpoint_keys : bound
    channels ||--o{ relay_channel_subscription_bindings : binds
    relay_subscription_accounts ||--o{ relay_channel_subscription_bindings : used
    relay_proxy_requests ||--o{ relay_proxy_attempts : attempts
    relay_proxy_requests ||--o{ relay_billing_operations : billing
    users ||--o{ relay_proxy_requests : makes
    tokens ||--o{ relay_proxy_requests : uses
    relay_privacy_policy ||--o{ relay_privacy_events : governs
```

> 图中为**逻辑关系**。ATaaS 兼容表大量沿用 One-API/new-api 风格，部分关联（如 `relay_channel_routes.channel_id -> channels.id`、`relay_proxy_requests.user_id -> users.id`）没有物理外键，完整性由应用层保证。

## 5. 重要数据读写逻辑

| 场景 | 读 | 写 | 文件 |
|---|---|---|---|
| 认证 | `tokens JOIN users` | 无 | `backend/src/ataas/auth.rs` |
| 请求建档 | 定价上下文 | `relay_endpoint_profiles`、`relay_proxy_requests` | `backend/src/ataas/billing.rs::create_request` |
| 预留 | 用户/令牌/订阅 | `users.quota`、`tokens.remain_quota`、`relay_billing_operations` | `reserve_request` |
| 选路 | `relay_channel_routes`、`service_pools`、`endpoints`、`keys`、`key_models`、`key_health`、`relay_egress_proxies` | 无 | `backend/src/ataas/routes.rs`、`backend/src/ataas/unified.rs` |
| 派发标记 | 请求/路由 | `relay_proxy_requests.state`、`relay_proxy_attempts` | `mark_dispatching` |
| 结算 | 预留 operation、响应 usage | `relay_billing_operations`、`users`、`tokens`、`logs`、`quota_data`、`channels.used_quota`、`tasks` | `settle` |
| 退款 | 预留/结算 operation | `relay_billing_operations`、`users`、`tokens`、`user_subscriptions`、`logs`、`tasks` | `refund_request` |
| 健康 | `relay_channel_key_health` | 状态/退避/租约 | `backend/src/ataas/key_health.rs` |
| 端点能力 | `relay_endpoint_capabilities` | 5 分钟负缓存 | `backend/src/ataas/upstream_endpoints.rs` |
| 隐私 | `relay_privacy_policy` | `relay_privacy_events` | `backend/src/http/privacy.rs`、`backend/src/privacy.rs` |
| 订阅选择 | `relay_subscription_accounts`、bindings | `mark_used`、`mark_outcome` | `backend/src/ataas/subscriptions.rs` |
| 管理审计 | — | `audit_logs` | `backend/src/repository/audit.rs`、`backend/src/http/classic.rs` |

## 6. Redis 键与用途

| 键模式 | 类型 | TTL | 用途 | 文件 |
|---|---|---|---|---|
| `web_session:{hex_digest}` | string | idle/absolute 取小 | Web 会话缓存 | `backend/src/cache.rs` |
| `login_rate:username:{hex}` / `login_rate:ip:{hex}` | string | 10 分钟 | 登录限流 | `backend/src/cache.rs` |
| `registration_rate:username/ip:{hex}` | string | 10 分钟 | 注册限流 | `backend/src/cache.rs` |
| `csrf_bootstrap_rate:ip:{hex}` | string | 60 秒 | CSRF 引导限流 | `backend/src/cache.rs` |
| `rl:token:{id}:m:{minute}` | string | 窗口结束 | 令牌/分钟限流 | `backend/src/rate_limit/redis.rs` |
| `rl:model:{id}:m/h/d:{bucket}` | string | 窗口结束 | 模型多窗口限流 | 同上 |
| `concurrency:user:*` / `concurrency:token:*`（ATaaS 带 `:ataas:`） | zset | 租约 90s，30s 续期 | 用户/令牌并发限制 | `backend/src/rate_limit/concurrency.rs` |
| `inflight:key:{key_uuid}` | zset | 租约 15min，5min 续期 | 在途请求计数 | `backend/src/routing/inflight.rs` |
| `route-affinity:{token_id}:{slug}` | string | 300s | 路由此钥亲和 | `backend/src/routing/affinity.rs` |
| `runtime:active_sse` | zset | 流最大时长+30s | 活跃 SSE 计数/排空 | `backend/src/cache.rs` |
| HMAC nonce key | string | 601s | 防重放 | `backend/src/cache.rs::claim_hosting_nonce` |
| `runtime_settings:platform_settings:version` | string | 无 | 运行时设置版本 | `backend/src/runtime_settings.rs` |
| `subscription:real-login:{attempt}` | string | 300s | 登录 attempt 绑定 | `backend/src/http/subscriptions.rs` |
| `unified:binding:{sha256}` | string | 1h | Codex 历史/资源绑定 | `backend/src/ataas/proxy/unified.rs` |

## 7. 迁移、备份与保留

- 启动时自动迁移；ATaaS 迁移校验和防止“改文件不改版本”。
- 生产备份：pgBackRest + S3 + AES-256；每日全备，保留 7 份；systemd timer。
- 恢复演练：`deploy/scripts/restore-drill.sh`，隔离项目内 PITR。
- 隐私事件清理：`privacy::prune_events` 按 `retention_days` 清理。
- 请求/日志表长期增长；**待确认**是否有归档/分区策略（当前未在迁移中发现分区）。

## 8. 注意事项

1. **profile 决定表名**：`proxy_requests`（Transfer）与 `relay_proxy_requests`（ATaaS）不是同一张表。
2. **ATaaS 的 `users.id`/`tokens.id` 是 bigint**，`relay_*` 中大量 `user_id`/`token_id` 没有外键；完整性由应用保证。
3. **`relay_channel_keys.ciphertext` 不能手工修改**；必须通过管理 API 用 channel keyring 加密。
4. **`relay_billing_operations` 是资金事实**；不要绕过 reserve/settle/refund 直接改额度。
5. **`relay_channel_key_health` 的配置指纹**包含密钥/URL/认证/端点配置，改配置后旧健康状态自动失效。
6. **`relay_privacy_policy` 是单例**；保存时校验版本号，避免并发覆盖。
7. **`logs.other` 是 JSON 字符串**（ATaaS），包含 usage/定价详情；解析时注意兼容。
8. **Redis 不是权威**；清空 Redis 会丢失会话缓存、限流计数、在途租约和 Codex 历史，但不丢业务数据。
