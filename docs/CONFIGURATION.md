# 配置与部署（CONFIGURATION）

> 配置项、必需性、环境差异、外部依赖与风险。真实密码/Token/私钥不在仓库中，本文不复述任何敏感值。

## 1. 配置文件

| 文件 | 作用 | 必需性 |
|---|---|---|
| `.env.example` | 根目录参考，不被 `make dev-backend` 读取 | 否 |
| `backend/.env.example` | 开发后端模板，复制为 `backend/.env` | 开发必需 |
| `backend/config.example.toml` | 说明后端不读 TOML | 否 |
| `deploy/prod.env.example` | 生产 Compose 变量，复制为 `deploy/.env.production`（0600） | 生产必需 |
| `deploy/relay.env.example` | 旧版 relay-only Compose 变量 | 条件必需 |
| `deploy/standalone/.env.example` | 单机生产栈变量 | 条件必需 |
| `k8s/env/relay-config.env.example` | K8s ConfigMap | K8s 必需 |
| `k8s/env/relay-secret.env.example` | K8s Secret | K8s 必需 |
| `docker-compose.dev.yml` | 开发基础设施 | 开发必需 |
| `deploy/compose.yaml` | 生产基础栈 | 生产必需 |
| `deploy/compose.model-hosting.yaml` | Manufact 托管 overlay | 条件必需 |
| `deploy/compose.protocol-adapter.yaml` | 协议适配器 overlay | 条件必需（依赖上一项） |
| `deploy/standalone/docker-compose.yml` | 单机生产栈 | 条件必需 |
| `deploy/nginx/*` | TLS、反代、静态控制台 | 生产必需 |
| `deploy/redis/*` | Redis 配置与密码注入 | 生产必需 |
| `deploy/postgres/*` | PostgreSQL + pgBackRest | 生产必需 |
| `deploy/prometheus/*` | 指标与告警 | 可选 |
| `deploy/systemd/*` | 备份/恢复演练定时器 | 可选 |
| `deploy/scripts/*` | 预检、渲染、启动、drain、备份、恢复 | 生产必需 |
| `k8s/manifests/*` | K8s Deployment/Service/NetworkPolicy/Job | K8s 必需 |

## 2. 后端环境变量

### 2.1 启动与数据库

| 配置项 | 默认 | 作用 | 必需性 | 注意 |
|---|---|---|---|---|
| `APP_ENVIRONMENT` | `production` | development/test/production | 否 | 影响严格校验与默认 profile |
| `APP_DATABASE_PROFILE` | test→transfer；dev/prod→ataas | schema 选择 | 否 | 设错会读写错误表 |
| `APP_DATABASE_URL` / `_FILE` | 无 | PostgreSQL | **必需** | 生产用 `_FILE` |
| `APP_REDIS_URL` / `_FILE` | 无 | Redis | **必需** | 生产用 `_FILE` |
| `APP_LISTEN_ADDR` | `0.0.0.0:3000` | HTTP 监听 | 否 | |
| `APP_METRICS_LISTEN_ADDR` | `0.0.0.0:9100` | 指标监听 | 否 | 仅私网 |
| `APP_PUBLIC_BASE_URL` | 生产 `https://localhost:8180`；开发 `http://127.0.0.1:3000` | 对外 origin | 生产强烈建议 | 纯 origin，无路径/查询 |
| `APP_COOKIE_SECURE` | `true` | Cookie 仅 HTTPS | 否 | 生产 false 需 `APP_ALLOW_INSECURE_HTTP=true` |
| `APP_ALLOW_INSECURE_HTTP` | `false` | 允许 HTTP | 否 | 放宽安全 |
| `APP_TRUSTED_PROXY_CIDRS` | 空 | 可信反代网段 | 生产建议 | 为空则无法恢复真实客户端 IP |
| `APP_DB_MAX_CONNECTIONS` | `20`（1–200） | 连接池 | 否 | 副本数 × 此值 ≤ PG 上限 |
| `APP_REQUEST_BODY_LIMIT_MIB` | `8`（1–32） | 请求体上限 | 否 | 与 Nginx 32m 协调 |
| `RUST_LOG` | 未设 | 日志级别 | 否 | 生产 `info` |
| `RELAY_NODE_NAME` | 未设 | 节点名 | 否 | |
| `APP_MIGRATION_INSTANCE_ID` | 未设 | 迁移实例标识 | 否 | cutover 场景 |
| `AMAAS_BOOTSTRAP_SECRET` | 未设 | AMaaS SSO | 条件必需 | |

### 2.2 密钥环

| 配置项 | 默认 | 作用 | 必需性 | 注意 |
|---|---|---|---|---|
| `APP_SESSION_HMAC_KEYRING` / `_FILE` | **内置固定默认密钥环** | 会话签名 | **生产必需** | 未设置会回退到代码内固定值（风险 P0） |
| `APP_TOKEN_HMAC_KEYRING` / `_FILE` | **内置固定默认密钥环** | Token 摘要 | **生产必需** | 更换使旧 Token 失效 |
| `APP_CHANNEL_MASTER_KEYRING` / `_FILE` | **内置固定默认密钥环** | 渠道密钥加密 | **生产必需** | 更换后旧密文无法解密 |
| `MODEL_GATEWAY_SERVICE_SECRET` / `_FILE` | 空 | Manufact HMAC | 条件必需 | ≥32 字符；与 `APP_MODEL_HOSTING_CLIENTS` 互斥 |
| `APP_MODEL_HOSTING_CLIENTS` | `[]` | 多客户端配置 | 否 | 设置共享密钥时必须为空 |
| `APP_SANDBOX_CREDENTIAL_TTL_SECONDS` | `3600`（300–86400） | 沙箱租约 | 否 | |
| `APP_MODEL_HOSTING_TEST_EXECUTORS` | 空 | 连接测试执行器 | 否 | 只指向可信后端 |

### 2.3 适配器

| 配置项 | 默认 | 作用 | 必需性 | 注意 |
|---|---|---|---|---|
| `APP_SUBSCRIPTION_ADAPTER_URL` | 空 | 订阅适配器 | 条件必需 | 订阅渠道需要 |
| `APP_SUBSCRIPTION_ADAPTER_TOKEN` / `_FILE` | 空 | 订阅 Token | 条件必需 | 与适配器一致 |
| `APP_PROTOCOL_ADAPTER_URL` | 空 | 协议适配器 | 条件必需 | **URL 与 Token 必须同时为空或同时设置** |
| `APP_PROTOCOL_ADAPTER_TOKEN` / `_FILE` | 空 | 协议 Token | 条件必需 | 同上 |
| `APP_PROTOCOL_ADAPTER_TIMEOUT_SECONDS` | `600`（1–600） | 跨协议超时 | 否 | K8s 示例 120 |

### 2.4 超时与流

| 配置项 | 默认 | 生产上限 |
|---|---|---|
| `APP_UPSTREAM_CONNECT_TIMEOUT_SECONDS` | 10 | 10 |
| `APP_UPSTREAM_HEADER_TIMEOUT_SECONDS` | 60 | 60 |
| `APP_STREAM_IDLE_TIMEOUT_SECONDS` | 300 | 300 |
| `APP_STREAM_MAX_SECONDS` | 3600 | 3600 |
| `APP_DRAIN_TIMEOUT_SECONDS` | 3900 | 3900 |

### 2.5 日志与存储

| 配置项 | 默认 | 作用 | 注意 |
|---|---|---|---|
| `APP_LOG_FILE_ENABLED` | 开发有目录则 true；生产 false | 文件日志 | 只读根文件系统需可写目录 |
| `APP_LOG_DIR` | 开发 `logs/backend` | 日志目录 | 开启文件日志时必需 |
| `APP_LOG_MAX_BYTES` | 50 MiB | 轮转阈值 | |
| `APP_LOG_RETENTION_DAYS` | 30 | 保留天数 | |
| `APP_LOG_ARCHIVE_RETENTION_MONTHS` | 12 | 归档月数 | |
| `APP_PERFORMANCE_CACHE_DIR` | `logs/backend/disk-cache` | 元数据缓存 | 生产 Compose 未挂载可写目录（风险） |
| `APP_GENERATED_ASSETS_DIR` | `logs/backend/generated-assets` | 生成资产 | 同上 |
| `APP_GENERATED_ASSETS_MAX_BYTES` | 20 MiB | 单资产上限 | |
| `APP_GENERATED_ASSETS_ALLOW_PRIVATE_DOWNLOADS` | false | 允许私网下载 | 保持 false |

### 2.6 隐私 / Auto / 出口

| 配置项 | 默认 | 作用 | 注意 |
|---|---|---|---|
| `APP_PRIVACY_HMAC_KEY` | 空 | 隐私租户密钥 | 启用隐私时必需；Base64 ≥32 字节；**仅环境变量，无 `_FILE`** |
| `APP_PRIVACY_MAX_INFLIGHT` | 32（1–128） | worker 并发 | 超出 503 |
| `APP_PRIVACY_WORKER_PATH` | 镜像内 `/usr/local/bin/privacy-worker` | worker 路径 | |
| `APP_PRIVACY_MODEL_DIR` | 镜像内 `/opt/privacy` | 检测模型 | |
| `AUTO_MODEL_ENABLED` | false | 虚拟 auto 模型 | |
| `AUTO_SCORING_MESSAGES_MAX_TOKENS` | 8192 | 评分输出预算 | |
| `JEV_API_KEY` / `JEV_BASE_URL` / `JEV_MODEL` / `JEV_TIMEOUT_SECONDS` | 空 / 官方端点 / `jev-1.14.0` / 30 | Jev 路由 | 可选 |
| `AUTO_EMBEDDING_*` | 空/15s | embedding 兜底 | 可选 |
| `RELAY_EGRESS_CHECK_URL` | `https://api.ipify.org?format=json` | 出口 IP 检测 | 外网依赖 |

## 3. 生产 Compose 变量

| 配置项 | 必需性 | 注意 |
|---|---|---|
| `RELAY_SECRETS_DIR` | **必需** | 0700、非符号链接 |
| `RELAY_TLS_DIR` | **必需** | `fullchain.pem` 0444、`privkey.pem` 0400 |
| `RELAY_PUBLIC_HOSTNAME` | **必需** | 与证书 SAN 一致 |
| `APP_PUBLIC_BASE_URL` | **必需** | Compose `${...:?}` 强制 |
| `MODEL_GATEWAY_SERVICE_SECRET` | 启用托管时必需 | ≥32，拒绝示例占位值 |
| `PGBACKREST_REPO1_S3_ENDPOINT/BUCKET/REGION` | **必需** | 缺失导致 postgres 启动失败 |
| `PGBACKREST_REPO1_S3_URI_STYLE` | 否 | 默认 `path` |
| `RELAY_INTERNAL_BIND_ADDR` | 否 | 默认 `127.0.0.1`，不能 `0.0.0.0` |
| `RELAY_INTERNAL_PORT` | 否 | 默认 `3006` |
| `HTTP_BIND_ADDR` / `HTTPS_BIND_ADDR` | 否 | 默认 `0.0.0.0` |
| `APP_PRIVACY_HMAC_KEY` / `APP_PRIVACY_MAX_INFLIGHT` | 条件 | 通过环境注入 |
| `AUTO_*` | 否 | 通过环境注入 |
| `PROTOCOL_ADAPTER_MAX_INFLIGHT` | 否 | Compose 默认 8 |

### 必需密钥文件（`RELAY_SECRETS_DIR`）

| 文件 | 最小字节 | mode | owner UID |
|---|---:|---:|---:|
| `database_url` | 16 | 0400 | 10001 |
| `backend_redis_url` | 16 | 0400 | 10001 |
| `redis_url` | 16 | 0400 | 999 |
| `postgres_password` | 16 | 0400 | 999 |
| `session_hmac_key` | 32 | 0400 | 10001 |
| `token_hmac_key` | 32 | 0400 | 10001 |
| `channel_keyring` | 32 | 0400 | 10001 |
| `subscription_adapter_token` | 32 | 0400 | 10001 |
| `subscription_adapter_token_worker` | 32 | 0400 | 10002 |
| `pgbackrest_cipher_pass` | 32 | 0400 | 999 |
| `object_store_access_key` | 16 | 0400 | 999 |
| `object_store_secret_key` | 32 | 0400 | 999 |

启用协议适配器时额外：

| 文件 | 最小字节 | mode | owner UID |
|---|---:|---:|---:|
| `protocol_adapter_token` | 32 | 0400 | 10001 |
| `protocol_adapter_token_worker` | 32 | 0400 | 10003 |

两份订阅 Token、两份协议 Token 必须逐字节相同。

## 4. Go 服务环境变量

### protocol-adapter

| 配置项 | 默认 | 作用 |
|---|---|---|
| `PROTOCOL_ADAPTER_ADDR` | `127.0.0.1:8082`（Docker `0.0.0.0:8082`） | 监听 |
| `PROTOCOL_ADAPTER_TOKEN` / `_FILE` | 空 | 内部鉴权 |
| `PROTOCOL_ADAPTER_MAX_INFLIGHT` | 4（1–16） | 并发上限 |

### subscription-adapter

| 配置项 | 默认 | 作用 |
|---|---|---|
| `SUBSCRIPTION_ADAPTER_ADDR` | `127.0.0.1:8081`（Docker `0.0.0.0:8081`） | 监听 |
| `SUBSCRIPTION_ADAPTER_TOKEN` / `_FILE` | 空 | 内部鉴权 |
| `SUBSCRIPTION_ADAPTER_DATA_DIR` | `/var/lib/subscription-adapter` | 凭据持久卷 |
| `SUBSCRIPTION_ADAPTER_MOCK` | 未设 | 仅测试 |
| `SUBSCRIPTION_CLAUDE_EXECUTABLE` | `claude` | CLI 路径 |
| `SUBSCRIPTION_CODEX_*` / `SUBSCRIPTION_OPENAI_*` | 官方端点 | 测试/私有端点覆盖 |

## 5. 环境差异

| 维度 | 开发 | 测试 | 生产 |
|---|---|---|---|
| `APP_ENVIRONMENT` | development | test | production |
| 默认 profile | ataas | transfer | ataas |
| PostgreSQL | 127.0.0.1:55432 | 测试容器 | Compose `postgres:5432` |
| Redis | 127.0.0.1:56379 | 测试容器 | Compose `redis:6379` |
| 适配器 | 58081/58082 | fake provider | 私网服务 |
| Cookie Secure | false | 通常 false | true |
| 公网 URL | `http://127.0.0.1:3005` | 测试地址 | HTTPS 正式域名 |
| DB 连接池 | 5 | 测试值 | 20 |
| TLS | 无 | 无 | Nginx 443/Ingress |
| 密钥 | 示例/默认 | 测试 | 12+ secret 文件 |
| 备份 | 无 | 无 | pgBackRest |

## 6. 外部依赖

| 服务 | 必需性 | 用途 |
|---|---|---|
| PostgreSQL | **是** | 业务/计费/审计 |
| Redis | **是** | 会话/限流/在途/熔断 |
| 上游 LLM Provider | **是**（至少一个渠道） | 推理 |
| 订阅 Provider | 条件 | Claude/Codex/OpenAI |
| S3 兼容对象存储 | 生产 Compose **必需** | pgBackRest |
| TLS 证书/CA | 生产 **必需** | HTTPS |
| Nginx/Ingress/LB | 生产 **必需** | 入口 |
| Prometheus | 可选 | 指标/告警 |
| Manufact 后端 | 条件 | 模型托管 |
| Jev / Embedding API | 可选 | Auto 路由 |
| SMTP / OAuth / 支付 | 可选 | 对应业务功能 |

## 7. 限流、权限、安全、超时、重试

### 限流

| 类型 | 配置位置 | 默认 |
|---|---|---|
| 令牌/模型多窗口 | DB `options` / 模型配置 | 关闭或按配置 |
| 用户/令牌并发 | `groups.concurrency_limit`、`tokens.rate_limit_override` | 不限制 |
| 登录失败 | 代码 | 5 次 / 10 分钟 |
| 注册 | 代码 | 5 次 / 10 分钟 |
| CSRF 引导 | 代码 | 30 次 / 60 秒 |
| 隐私 worker | `APP_PRIVACY_MAX_INFLIGHT` | 32 |
| 协议适配器 | `PROTOCOL_ADAPTER_MAX_INFLIGHT` | 4（Compose 8） |
| Nginx body | `client_max_body_size` | 32m（hosting 256m） |

### 权限

- 角色：`users.role` + `backend/src/auth/rbac.rs`。
- 细粒度：`admin_permissions`（system/users/channels/billing/audit）。
- Token：模型限制、IP 白名单、额度、过期。
- 分组：倍率、渠道可用性、限流。
- 托管：实例、外部用户、渠道版本、scope。

### 安全

| 项 | 默认 |
|---|---|
| SSRF 保护 | 开启；拒绝私网 IP；仅 443（可配） |
| 自定义 Base URL | ATaaS 默认允许 |
| CSRF | HMAC + Origin/Referer |
| Cookie | HttpOnly、SameSite=Lax、Secure（生产） |
| Header 过滤 | hop-by-hop、Cookie、Origin、`x-forwarded-*`、`sec-fetch-*` |
| `/internal`、`/metrics` | Nginx 404 |
| 容器 | 非 root、只读根、cap drop、no-new-privileges |
| 网络 | edge/data/egress/backup_egress 内部网络 |

### 超时

| 层 | 默认 |
|---|---|
| 上游连接 | 10s |
| 上游响应头 | 60s |
| 流空闲 / 最大 | 300s / 3600s |
| 排空 | 3900s |
| 协议适配器 | 600s（K8s 120） |
| 隐私命令 | 15s |
| Nginx `/api` | 60s |
| Nginx 推理 | 5m |
| Ingress | 3600s |

### 重试

| 项 | 默认 |
|---|---|
| 直连最大尝试 | 2（1–3，运行时设置） |
| 统一路由最大尝试 | 16 |
| 统一总预算 / 单次 | 120s / 30s |
| 健康探测间隔 | 300s |
| 冷却退避 | 30/300s 起，最多 600s |
| 429 冷却 | 60s |
| 端点能力负缓存 | 5 分钟 |
| 协议适配器 | **不重试** |

## 8. 构建、启动、部署

### 开发

```bash
make dev-deps
cp backend/.env.example backend/.env
make dev-backend
cd web/console && bun install && bun run dev
```

### 生产 Compose

```bash
cp deploy/prod.env.example deploy/.env.production
chmod 600 deploy/.env.production
make prod-up
```

`prod-up`：校验 0600 → 启用两个 overlay → preflight → render → `docker compose up --build --wait` → healthcheck。

### 单机

```bash
cd deploy/standalone
cp .env.example .env && chmod 600 .env
docker compose up -d --build --wait
```

### K8s

```bash
cp k8s/env/relay-config.env.example k8s/env/relay-config.env
bash k8s/scripts/generate-secret-env.sh
kubectl create configmap relay-config ...
kubectl create secret generic relay-secrets ...
kubectl create secret tls relay-tls ...
bash k8s/scripts/deploy.sh
```

### 镜像

```bash
docker build --platform linux/amd64 -f backend/Dockerfile --target runtime -t relay-backend:amd64 .
docker build --platform linux/amd64 -f web/Dockerfile --target runtime -t relay-web:amd64 .
docker build --platform linux/amd64 -f protocol-adapter/Dockerfile --target runtime -t relay-protocol-adapter:amd64 .
docker build --platform linux/amd64 -f subscription-adapter/Dockerfile --target runtime -t relay-subscription-adapter:amd64 .
```

## 9. 失败点与安全风险

### P0

1. **未设置密钥环时回退到内置固定密钥**（`backend/src/config.rs`）。生产 Compose 的 preflight 会拦截文件缺失，但直接运行二进制/K8s Secret 漏配时可能使用已知密钥。
2. **`deploy/docker-compose.relay.yml` 直接发布 3000 端口**，绕过 Nginx 的 `/internal`、`/metrics` 屏蔽。
3. **standalone 默认 `GATEWAY_BIND_ADDR=0.0.0.0:3006`**，Manufact 内部 API 暴露；需防火墙或改 `127.0.0.1`。
4. **standalone 默认 `APP_ALLOW_INSECURE_HTTP=true`、`APP_COOKIE_SECURE=false`**；LB 未终止 TLS 时会话明文。

### P1

5. `deploy/standalone/.env` **未被 `.gitignore` 忽略**，存在误提交真实密码风险。
6. 生产 Compose 未设置 `APP_PERFORMANCE_CACHE_DIR` / `APP_GENERATED_ASSETS_DIR`，只读根文件系统下启用相关功能会写失败（**待确认是否启用**）。
7. `database_url` 与 `postgres_password`、`backend_redis_url` 与 `redis_url` 未做一致性校验。
8. `APP_TRUSTED_PROXY_CIDRS` 为空或过宽，导致 IP 白名单/限流失效或可伪造。
9. 密钥环/隐私 HMAC 更换未保留旧版本，导致会话/Token/密文/占位符不可用。
10. `APP_PROTOCOL_ADAPTER_URL` 与 Token 只设一个 → 启动失败。
11. `MODEL_GATEWAY_SERVICE_SECRET` 与 `APP_MODEL_HOSTING_CLIENTS` 同时非空，或密钥 <32 → 启动失败。
12. `APP_LOG_FILE_ENABLED=true` 但无可写 `APP_LOG_DIR` → 启动/写入失败。
13. TLS 证书 14 天内过期或域名不匹配 → `prod-up` 失败。
14. Docker <28.5 或 Compose <2.40 → preflight 失败。
15. 172.30.10.0/24 ~ 172.30.13.0/24 网段冲突 → 启动失败。
16. DB 连接池 × 副本数超过 PG 上限 → 请求 503。
17. `APP_PUBLIC_BASE_URL` 与实际域名不一致 → OAuth/沙箱 URL 异常。
18. `APP_PROTOCOL_ADAPTER_TIMEOUT_SECONDS` 默认 600s，跨协议请求可能长时间挂起。

### P2

19. `custom_base_url_enabled=true` + 管理员关闭 SSRF 保护 → 可访问私网。
20. `APP_MODEL_HOSTING_TEST_EXECUTORS` 指向不可信 URL → SSRF。
21. Jev/Embedding/隐私密钥仅环境变量，会出现在 `docker inspect`。
22. K8s 默认 1 副本、无 HPA/PDB。
23. Nginx 推理路径正则限制 route slug 为 `[a-z0-9][a-z0-9-]{0,63}`。
24. `RELAY_EGRESS_CHECK_URL` 外网依赖。
25. 测试夹具中的假密钥可能被扫描器误报。
26. `deploy/standalone` 无内置备份/TLS。
27. Prometheus 只定义告警规则，未配置 Alertmanager。
28. `APP_REQUEST_BODY_LIMIT_MIB` 最大 32，hosting 路径 Nginx 允许 256m，大上传会被网关限制。

## 10. 最小配置 Checklist

- [ ] `APP_DATABASE_URL` / `_FILE`
- [ ] `APP_REDIS_URL` / `_FILE`
- [ ] `APP_SESSION_HMAC_KEYRING`
- [ ] `APP_TOKEN_HMAC_KEYRING`
- [ ] `APP_CHANNEL_MASTER_KEYRING`
- [ ] `APP_ENVIRONMENT=production`
- [ ] `APP_PUBLIC_BASE_URL`
- [ ] `APP_COOKIE_SECURE=true`（或显式允许 HTTP）
- [ ] `APP_TRUSTED_PROXY_CIDRS`
- [ ] `APP_DB_MAX_CONNECTIONS`
- [ ] `APP_REQUEST_BODY_LIMIT_MIB`
- [ ] 生产 Compose：`RELAY_SECRETS_DIR`、`RELAY_TLS_DIR`、`RELAY_PUBLIC_HOSTNAME`、S3 备份参数、12 个 secret 文件
- [ ] 按功能：Manufact 密钥、协议 Token、订阅 URL/Token、隐私 HMAC
