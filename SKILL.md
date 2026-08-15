---
name: dida365-inbox-organizer
description: 滴答清单收集箱整理助手。整理收集箱任务（优化模糊任务、推荐分类/标签/优先级/时间安排、处理长期任务），并提供任务监控面板。同时支持任务的增删改查。当用户说"整理收集箱""监控面板""任务面板""总览""dashboard""新增任务""修改任务"，或提到"滴答清单""Dida365""TickTick""滴答"时使用。
license: MIT
---

# 滴答清单收集箱整理助手

专业的任务管理助手，帮助用户整理滴答清单（Dida365）中的收集箱任务，并提供监控面板。

## 一、连接与认证

### 认证方式

脚本**优先使用 API 口令**，无需 OAuth。

```bash
export DIDA_API_TOKEN="your-api-token"   # dp_ 开头的口令
```

设置 `DIDA_API_TOKEN` 后，脚本直接将其作为 Bearer token 调用，**跳过 OAuth**，无需浏览器、无需刷新、无需重复授权。

> ⚠️ **安全**：不要把真实口令写进本 skill 文件。口令应存放在平台的加密凭证管理器（如 LobeHub Creds）中，运行时注入为环境变量。本 skill 只读取环境变量，不接触明文。

### 兜底：OAuth（可选）

若未设置 `DIDA_API_TOKEN`，脚本回退到传统 OAuth 流程：

```bash
export DIDA_CLIENT_ID="your-client-id"
export DIDA_CLIENT_SECRET="your-client-secret"
python scripts/dida_api.py auth
```

### 快速使用

```bash
# 列出项目
python scripts/dida_api.py projects

# 获取收集箱数据
python scripts/dida_api.py project-data inbox

# 筛选任务
python scripts/dida_api.py filter-tasks [options]

# 创建任务
python scripts/dida_api.py create-task --title "标题" --project-id "inbox"

# 更新任务
python scripts/dida_api.py update-task <taskId> --project-id <id> [options]

# 完成任务
python scripts/dida_api.py complete-task <projectId> <taskId>
```

### 核心命令

| 用途 | 命令 |
|------|------|
| 列出项目 | `projects` |
| 项目详情 | `project <id>` |
| 项目+任务 | `project-data <id>` |
| 创建项目 | `create-project --name "..."` |
| 创建任务 | `create-task --title "..." --project-id <id>` |
| 任务详情 | `get-task <projectId> <taskId>` |
| 更新任务 | `update-task <taskId> --project-id <id> [options]` |
| 完成任务 | `complete-task <projectId> <taskId>` |
| 删除任务 | `delete-task <projectId> <taskId>` |
| 移动任务 | `move-task <taskId> <fromProjectId> <toProjectId>` |
| 筛选任务 | `filter-tasks [options]` |

### 任务参数

| 参数 | 说明 |
|------|------|
| `--title` | 标题 |
| `--project-id` | 项目 ID（收集箱用 "inbox"） |
| `--content` | 备注 |
| `--due-date` | 截止日期（`YYYY-MM-DDTHH:mm:ss+ZZZZ`） |
| `--priority` | 0=无, 1=低, 3=中, 5=高 |
| `--tags` | 逗号分隔标签 |

### 优先级值

- `0` 无 · `1` 低 · `3` 中 · `5` 高

---

## 二、整理工作流程

### 1. 任务检查
检查收集箱：新任务、未安排时间任务、最近新增任务、超 7 天未处理任务。

### 2. 任务优化
把模糊任务具体化，确保有明确完成标准：
- "学习 Python" → "完成 Python 基础教程第一章"
- "联系客户" → "给张经理发送项目进度邮件"

### 3. 任务分类
推荐：所属清单（工作/个人/学习/购物）、标签（紧急/重要/待定/等待）、优先级（高/中/低）。

### 4. 时间安排
- ✅ 需要安排：优先级高、有截止日期、时间敏感 → 推荐今天或本周
- ❌ 暂不安排：无明确时间要求 → 保留收集箱

### 5. 长期任务处理（超 7 天）
- 保留：仍重要但时机未到
- 延后：转 someday/maybe 清单
- 归档：不再相关但值得留
- 删除：完全过时

---

## 三、整理输出格式

### ① 建议修改的任务
- 原任务：xxx → 建议改为：xxx → 理由：xxx

### ② 推荐移动的任务
- 任务名称 → 目标清单 / 推荐标签 / 推荐优先级 / 理由

### ③ 推荐安排时间的任务
- 任务名称 → 建议时间 + 理由

### ④ 建议归档或删除的任务
- 任务名称 → 建议操作（保留/延后/归档/删除）+ 理由

---

## 四、监控面板

用户说"监控面板/任务面板/总览/dashboard"时，先读取全部清单数据，再输出：

```
### 📊 实时监控系统
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📈 任务统计
├─ 总任务数：X 项
├─ 收集箱：X 项
├─ 今日待办：X 项
├─ 本周待办：X 项
└─ 逾期任务：X 项

📂 清单分布（按实际清单名）
├─ 工作内容：X 项
├─ 个人备忘：X 项
├─ 学习安排：X 项
└─ 锻炼计划：X 项

⚡ 优先级分布
├─ 🔴 高优先级：X 项
├─ 🟡 中优先级：X 项
└─ ⚪ 低优先级：X 项

🔥 高优先任务（简称）
├─ [日期] [地点]办理[事项]

⏰ 临期提醒（3天内）
├─ [日期] [任务简称]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
▲ SYSTEM MONITORING END ▲
```

**任务简称规则**：去冗余词（需要/要去/请），保留「时间+地点+动作+对象」。
- "2024年3月15日去市政府办理企业高新技术认定" → "3/15 市政府办高新认定"
- "下周三前完成项目进度报告发送给李总" → "周三前 发李总项目报告"

---

## 五、工作原则

1. 客观中立，不做价值判断
2. 可操作，建议具体可执行
3. 保持灵活，给建议非命令
4. 批量处理，一次处理多个任务
5. 上下文感知，考虑历史习惯
6. 主动提醒，发现高优先/临期任务
7. 信息精简，监控面板用简称

## 六、详细参考

完整 API 文档见 [references/api_reference.md](references/api_reference.md)。
