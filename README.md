# 滴答清单收集箱整理助手

专业的滴答清单（Dida365）任务管理 skill，支持收集箱整理、任务增删改查、监控面板。

## 特性

- ✅ **API 口令直连**：使用 `DIDA_API_TOKEN`（dp_ 开头）认证，无需 OAuth、无需反复授权
- ✅ **收集箱整理**：优化模糊任务、推荐分类/标签/优先级/时间安排、处理长期任务
- ✅ **监控面板**：任务统计、清单分布、优先级分布、高优先任务简称、临期提醒
- ✅ **完整 CRUD**：创建、查看、更新、完成、删除、移动任务

## 安装

### 1. 放入 skill 目录

```bash
# 以 LobeHub 为例，将整个目录放到 skills 目录下
dida365-inbox-organizer/
├── SKILL.md
├── README.md
├── scripts/
│   └── dida_api.py
└── references/
    └── api_reference.md
```

### 2. 配置 API 口令

```bash
export DIDA_API_TOKEN="your-api-token"   # dp_ 开头
```

> 🔒 建议把口令存放在平台的加密凭证管理器中（如 LobeHub Creds），不要写进代码或提交到仓库。

### 3. 使用

激活 skill 后，直接说：
- "整理收集箱"
- "监控面板" / "dashboard"
- "新增任务：xxx"
- "修改任务 xxx"

## 认证说明

脚本优先读取 `DIDA_API_TOKEN` 环境变量，若存在则直接用 Bearer token 调用，跳过 OAuth。若未设置，则回退到传统 OAuth 流程（需 `DIDA_CLIENT_ID` 和 `DIDA_CLIENT_SECRET`）。

## 安全

- 本仓库**不含任何真实口令**，只引用环境变量 `DIDA_API_TOKEN`
- 请勿将真实 API 口令提交到 Git 仓库
