# live-chat-eval

**AI dialogue evaluation framework with rule-based & LLM-judge scoring for live streaming quality assurance.**

直播间 AI 主播对话评估框架。把真实聊天记录或弹幕剧本跑成会话，用规则分和 LLM 裁判分给每条主播回复打分，用来比较不同模型、人设和回复配置的效果。

## ✨ 核心特性

- **三种会话来源**：导入直播聊天记录（自动配对弹幕与回复）、弹幕剧本模拟、单人实时直播间（边聊边打分）
- **可复现的模拟**：剧本模式跑在虚拟时钟上，可倍速、跳过等待、单步；模型调用的真实耗时计入虚拟时间
- **规则分**：响应延迟、漏回弹幕、回复长度、重复度、AI 套话，全部确定性计算，不调用模型
- **LLM 裁判**：逐条维度（去 AI 味、回应与逻辑、趣味性、人设一致性、性格遵从）+ 整场维度（整场一致性、互动节奏），1–5 分锚点描述；JSON 解析失败会把错误回给模型重试，可多次打分取平均
- **综合指数**：规则分与 LLM 分按模板权重合成，评分模板可在界面编辑
- **快照**：会话保存开播时的配置快照，评估保存当时的模板快照，改配置后旧分数不变
- **多模型适配**：OpenAI 兼容 / Anthropic / Gemini / Ollama，自动识别接口格式

## 🏗️ 系统架构

```
 Input                          Core (packages/core, pure logic, no DB)
 ─────                          ───────────────────────────────────────
 chat log (.md) ──► importers ──► pairing: reply ↔ danmu, latency,
                                           proactive turns
 danmu script  ──┐
                 ├► LiveRoomEngine on SimClock
 live (1 user) ──┘   (virtual clock for scripts, real time for live)
                     danmu → decideReply → generate → record
                              │
                              ▼
                         session + config snapshot
                              │
 Eval pipeline                ▼
 ─────────────   rules (sync) ─► plan items (each turn + whole session)
                 ─► LLM judge per item (serial; JSON-parse retry;
                    optional multi-sample average)
                 ─► summary updated after every item, pushed over SSE
                 ─► composite index

 Server: Hono + SSE · SQLite (Drizzle) · zod validation
 Web:    React + Vite + Tailwind + shadcn/ui · TanStack Query
```

详细说明见 [docs/architecture.md](docs/architecture.md)。

## 📊 项目现状

- **端到端可用**：导入 / 模拟 / 实时三条路径都能生成会话并完成评估
- **测试**：core 与 server 有 Vitest 单元测试，`pnpm typecheck` 覆盖全部包
- **部署**：Docker Compose 与原生 Node 两种启动方式，附 doctor / smoke 自检脚本
- **未做**：同一剧本 × 多套配置的对比实验，数据结构已支持，界面尚未提供

版本：v0.1.0-rc.1 · [使用指南](docs/guide.md) · [部署说明](docs/deployment.md) · [故障排查](docs/troubleshooting.md)

## 🚀 快速开始

两种启动方式任选其一：

### 方式一：本地 Node 启动（推荐开发者）

```bash
node scripts/launcher.mjs
```

脚本自动处理环境检测、依赖安装、前端构建、服务启动。

### 方式二：Docker Compose（推荐生产）

```bash
docker compose up --build
```

启动后访问：**http://localhost:8787**

更多详情见 [部署说明](docs/deployment.md)

## 配置

复制 `.env.example` 为 `.env`，根据需要修改端口或数据路径（可选）：

```bash
cp .env.example .env
```

端口和数据路径默认值已可直接使用，不修改也能正常启动。模型服务的 API Key 在应用内的设置页面配置，不在 `.env` 中。

> **原生启动不会自动读取 `.env`**，需在命令前置传入（如 `PORT=9000 node scripts/launcher.mjs`）。Docker Compose 会自动读取 `.env`，但内部端口已固定，宿主机侧用 `APP_PORT` / `APP_HOST` 控制，详见 [deployment.md 配置参数](docs/deployment.md#配置参数)。

---

## 数据

- 本地数据存储在 `data/app.db`（原生启动）或 Docker 命名卷 `lce_data`（Compose 启动）
- 首次启动自动建表并写入预设主播、配置和剧本
- 升级前请先备份 `data/` 目录，详见 [部署说明 · 升级与备份](docs/deployment.md#升级与备份)

---

## 检查

```bash
pnpm test        # 单元测试
pnpm typecheck   # 类型检查
```

---

## 文档

| 文档 | 说明 |
|------|------|
| [docs/guide.md](docs/guide.md) | 首次使用、两条主要任务路径 |
| [docs/deployment.md](docs/deployment.md) | Docker、原生安装、配置、升级、备份 |
| [docs/troubleshooting.md](docs/troubleshooting.md) | 常见问题与诊断 |
| [docs/validation.md](docs/validation.md) | 验证者功能清单与反馈模板 |
| [docs/architecture.md](docs/architecture.md) | 技术架构（开发者阅读）|
| [CHANGELOG.md](CHANGELOG.md) | 版本历史 |

---

## 当前进度（v0.1.0-rc.1）

- [x] 聊天记录导入：解析发言人、选择角色、主播档案按名字识别、场次去重
- [x] 回复配对：关联弹幕、响应延迟、主动发言、动作挂接、未回应弹幕
- [x] 模型接入：服务商配置、自动识别接口格式（OpenAI 兼容 / Anthropic / Gemini / Ollama）、流式测试
- [x] 主播配置：人设上传 / 在线编辑、回复配置与主播解耦
- [x] 单人实时 / 多人弹幕剧本模拟：剧本编辑、实时 / 倍速 / 单步回放、会话自动保存
- [x] 评估：规则基础分 + LLM 裁判逐条 / 整场打分、可编辑评分模板、综合指数报告
- [x] 实时评估：直播中每条主播回复自动打分，分数气泡展示
- [x] 导航：4 个顶层页面（直播间 / 评估分析 / 评分标准 / 设置），URL 路由
