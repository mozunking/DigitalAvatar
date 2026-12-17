<p align="center">
  <img src="assets/architecture.svg" alt="Digital Avatar architecture: Web Console → FastAPI → policy/context → provider → task result; audit log and human-confirmed memories" width="920">
</p>

# Digital Avatar

[![CI](https://github.com/mozunking/DigitalAvatar/actions/workflows/ci.yml/badge.svg)](https://github.com/mozunking/DigitalAvatar/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](apps/api)
[![Vue 3](https://img.shields.io/badge/Vue_3-4FC08D?logo=vuedotjs&logoColor=white)](apps/web)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**面向个人专业用户与 AI-native 小团队的开源数字分身系统。** 把风格、知识、偏好和工作方式沉淀为可控、可审计、可持续成长的分身。

- **风格复刻**：输出更像你本人，而不是通用 AI。
- **可控执行**：在授权范围内辅助完成真实任务。
- **长期记忆**：只沉淀经你确认的长期价值信息。
- **审计可回溯**：关键动作、策略命中、状态变化全程留痕。
- **成长报告**：系统最近学到了什么、依据是什么、接下来怎样更好帮你——持续可见。

## 工作方式

<p align="center">
  <img src="assets/demo-flow.svg" alt="MVP 演示闭环：登录→创建 Avatar→生成 Persona→创建 Agent→执行任务→确认/拒绝候选记忆→审计与成长报告" width="920">
</p>

MVP 聚焦一条可验证的闭环：登录 → 创建 Avatar → 导入资料生成 Persona → 创建 Agent → 执行任务 → 候选记忆确认/拒绝 → 查询审计与成长报告。

## 快速开始

### 后端

```bash
cd apps/api
python3 -m uvicorn app.main:app --reload --port 8000
```

### 前端

```bash
cd apps/web
npm install
npm run dev
```

### 测试

```bash
cd apps/api && python3 -m pytest
cd apps/web && npm test -- --run
```

### Docker Compose

```bash
cd deploy/docker
docker compose up --build
```

默认启动 `web`(4173)、`api`(8000)、`worker` 与 `ollama`。为保证本地演示与 CI 稳定，Compose 默认使用 `PROVIDER_MODE=mock`；切换到 live provider 需显式改环境变量并确保 Ollama 可用（默认模型 `qwen3.5:latest`，先 `ollama pull qwen3.5:latest`）。

## 当前状态

可运行的 MVP：前后端脚手架、基础部署文件与自动化测试已在仓库，主链路已覆盖登录、Avatar、Persona、Agent、任务、候选记忆确认/拒绝与审计查询。

已知外部环境项（不阻塞 mock 模式演示）：

- live provider 验收依赖较新的本机 Ollama 与 `qwen3.5:latest`。
- Docker Compose 真机联调受本机 Docker daemon 可用性影响；CI 中的 docker smoke 另行运行。

## 文档

- [docs/README.md](docs/README.md) — 文档总入口与阅读顺序
- [docs/01-product/product-design.md](docs/01-product/product-design.md) — 产品与方案总览
- [docs/01-product/functional-spec.md](docs/01-product/functional-spec.md) — 分身成长报告、页面状态与信息结构
- [docs/02-architecture/architecture.md](docs/02-architecture/architecture.md) — 总体技术架构
- [docs/02-architecture/api.md](docs/02-architecture/api.md) — API 合同与错误码
- [docs/03-delivery/development-plan.md](docs/03-delivery/development-plan.md) — 开发计划与里程碑
- [docs/05-review/acceptance-checklist.md](docs/05-review/acceptance-checklist.md) — MVP 验收清单

## 贡献与许可

- [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) · [PRIVACY.md](PRIVACY.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- 许可：[MIT](LICENSE)。旧版方案文档保留作历史输入与追溯依据。
