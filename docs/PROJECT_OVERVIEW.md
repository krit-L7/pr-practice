# 项目概览（PROJECT_OVERVIEW）

> 面向后续开发人员与 AI Agent。所有结论基于仓库实际代码；不确定项标注“待确认”。

## 1. 项目背景

**Manufact LLM Gateway** 是一个生产级多供应商 LLM API 网关/中继。它让客户端继续使用上游供应商的原生 API 路径（如 `/v1/chat/completions`、`/v1/messages`、`/v1/responses`），由网关在后台完成：

- Relay Token 到上游密钥的替换；
- 多渠道路由、多密钥负载、健康检查与自动故障转移；
- 配额、计费、审计与用量记录；
- 出口代理绑定；
- 订阅账号（Claude / Codex / ChatGPT）接入；
- 跨协议转换；
- 隐私脱敏；
- 为 Manufact 平台提供模型配置托管与推理入口。

项目同时兼容 One-API / new-api 风格的数据模型与管理 API（ATaaS profile），支持从旧系统迁移。

## 2. 核心功能

| 功能 | 说明 | 主要代码 |
|---|---|---|
| 统一推理中继 | 客户端原生路径透传，替换上游凭证，流式转发 | `backend/src/ataas/proxy.rs` |
| 直连渠道路由 | `/{route_slug}/...` 传统通道 | `backend/src/proxy/service.rs` |
| 多渠道路由与故障转移 | 渠道/服务池/端点/密钥四级选择，排除集合 + 健康状态 | `backend/src/ataas/routes.rs`、`backend/src/ataas/proxy/unified.rs`、`backend/src/routing/` |
| 两阶段计费 | reserve → settle/refund，幂等 operation，崩溃恢复 | `backend/src/ataas/billing.rs`、`backend/src/billing/repository.rs` |
| 订阅账号 | Claude Code / Codex / ChatGPT 登录与执行 | `backend/src/ataas/subscriptions.rs`、`subscription-adapter/` |
| 协议转换 | Anthropic Messages / OpenAI Responses / Chat 互转 | `protocol-adapter/`、`backend/src/ataas/protocol_adapter.rs` |
| 隐私脱敏 | 请求掩码/阻断/告警，响应还原，审计 | `backend/src/privacy.rs`、`privacy-engine/` |
| 模型托管 | Manufact 私网 HMAC API、沙箱凭证、注册表 | `backend/src/http/model_hosting.rs`、`backend/src/http/hosting_registry.rs`、`backend/src/ataas/model_hosting.rs` |
| 管理控制台 | 用户/令牌/渠道/计费/日志/订阅/隐私/托管 | `web/console/` |
| 运维 | Outbox、计费恢复、渠道探测、生成资产重试 | `backend/src/workers/`、`backend/src/operations/` |

## 3. 技术栈

| 层 | 技术 |
|---|---|
| 后端 | Rust 1.97（edition 2024）、Axum 0.8、Tokio、SQLx 0.8、Reqwest 0.13、Serde |
| 数据库 | PostgreSQL 15+（生产 Compose 使用 17） |
| 运行时状态 | Redis 7.4 |
| 私有 Go 服务 | 订阅适配器、协议适配器、隐私 worker |
| 主控制台 | React 19、Rsbuild 2、Semi Design、React Router 6、SWR、i18next、VChart |
| 备用前端 | React 19、Vite、React Router 7、Zustand（`web/`，非生产镜像） |
| 部署 | Docker Compose、Nginx、Kubernetes、Prometheus、pgBackRest |

## 4. 项目目录结构

```text
manufact-llm-gateway/
├── backend/                     # Rust 中继后端
│   ├── src/
│   │   ├── bin/                 # relay-server、relay-admin
│   │   ├── app.rs               # Axum 路由装配
│   │   ├── config.rs            # 环境配置、密钥环、超时
│   │   ├── state.rs             # AppState
│   │   ├── db.rs                # 连接池、双轨迁移
│   │   ├── auth/                # 会话/CSRF/Token/RBAC
│   │   ├── http/                # 管理 API（按业务域）
│   │   ├── proxy/               # 直连通道中继（Transfer profile）
│   │   ├── routing/             # 选择、健康、重试、在途、亲和
│   │   ├── billing/             # Transfer 计费
│   │   ├── ataas/               # ATaaS profile 全部业务
│   │   ├── repository/          # Transfer SQL 仓储
│   │   ├── domain/              # 领域模型
│   │   ├── migration/           # One-API/ATaaS 迁移
│   │   ├── workers/             # 后台任务
│   │   ├── privacy.rs           # 隐私编排
│   │   └── classic.rs           # new-api 兼容辅助
│   ├── migrations/              # Transfer UUID schema
│   │   └── ataas_runtime/       # ATaaS 兼容 schema + relay_* 扩展
│   └── Dockerfile
├── web/
│   ├── console/                 # 主控制台（生产镜像）
│   └── src/                     # 备用 Vite 前端
├── subscription-adapter/        # Go：Claude/Codex/ChatGPT
├── protocol-adapter/            # Go：协议转换
├── privacy-engine/              # Go：PII 脱敏 worker
├── deploy/                      # Compose、Nginx、Postgres、Redis、Prometheus、脚本
├── k8s/                         # Kubernetes 清单
├── docs/                        # 契约与运维文档
├── compat/                      # Transfer vs ATaaS 对比场景
├── tests/                       # Python E2E + Rust 集成测试
└── scripts/                     # OpenAPI、模型导入、cutover
```

## 5. 关键概念

| 概念 | 含义 |
|---|---|
| **DatabaseProfile** | `transfer`（UUID schema，测试/旧版）与 `ataas`（bigint，One-API/new-api 兼容，开发/生产默认） |
| **Relay Token** | 客户端持有 `sk-...` 令牌，数据库只存 HMAC 摘要 |
| **Channel** | 上游供应商渠道；ATaaS 下对应 `channels` 表 |
| **Channel Route** | `relay_channel_routes`，决定 `route_slug`、`entry_mode`、Base URL |
| **Service Pool** | `relay_channel_service_pools`，一个渠道内的 API Key 池或订阅池 |
| **Endpoint** | `relay_channel_endpoints`，端点模板（openai-chat、anthropic-messages、gemini 等） |
| **Channel Key** | `relay_channel_keys`，加密后的上游密钥，可绑定出口代理 |
| **Unified Channel** | `entry_mode='unified'`，客户端使用原生路径，由模型/操作路由 |
| **Subscription Account** | `relay_subscription_accounts`，订阅账号元数据；真实凭据在适配器私有卷 |
| **Sandbox Credential** | Manufact 沙箱 `sbx-...` 凭证，带实例/外部用户/渠道版本约束 |
| **Billing Operation** | `relay_billing_operations`，reserve/settle/refund 幂等记录 |

## 6. 启动方式

### 6.1 开发

```bash
make dev-deps        # PostgreSQL 55432 / Redis 56379 / 订阅适配器 58081 / 协议适配器 58082
cp backend/.env.example backend/.env
make dev-backend     # 先编译 privacy-worker，再 cargo run -p relay-backend --bin relay-server
cd web/console && bun install && bun run dev   # 控制台 5177
```

- 后端：`http://127.0.0.1:3005`
- 指标：`http://127.0.0.1:9100`
- 首次访问 `/setup` 创建管理员

### 6.2 生产 Compose

```bash
cp deploy/prod.env.example deploy/.env.production
chmod 600 deploy/.env.production
# 准备 RELAY_SECRETS_DIR、RELAY_TLS_DIR、S3 备份参数
make prod-up
```

生产入口由 Nginx 提供 80/443；gateway、Postgres、Redis、适配器均在内部网络。

### 6.3 单机 / K8s

- 单机：`deploy/standalone/docker-compose.yml`
- K8s：`k8s/README.md`、`k8s/scripts/deploy.sh`

## 7. 阅读顺序建议

1. `docs/ai/ARCHITECTURE.md`：组件与模块边界；
2. `docs/ai/BUSINESS_FLOWS.md`：请求如何流转；
3. `docs/ai/DATABASE.md`：状态存在哪里；
4. `docs/ai/CONFIGURATION.md`：如何运行；
5. `docs/ai/TECH_STACK.md`：关键技术实现。

## 8. 已知边界

- 不支持 WebSocket / gRPC 推理（README 明确；`/hosting/v1/relay/` 有 WebSocket 转发例外）。
- Batch 创建、跨上游资源列表在统一路由中显式拒绝，直到归属聚合与计费实现。
- 真实订阅账号可用性仍需验收测试；代码级不能证明。
- `docs/` 目录被 `.gitignore` 忽略（`/docs/`），本目录文件默认不会进入 Git，需维护者决定是否强制跟踪。
