# agent-memory

一个遵循 **Agent Skills** 开放标准的纯指令型（Instruction-only）跨厂商项目共享记忆 Skill。所有运行规则集中在 [`skills/agent-memory/SKILL.md`](skills/agent-memory/SKILL.md)，不依赖数据库、MCP Server、后台服务、Hooks 或任何厂商专属机制。

**核心目标**：让一个从未参与过该项目的 AI Agent，只需读取有限的 2 份短 Markdown 文件（默认 `WORKING.md` + `PROJECT.md`，合计 ≤ 8,500 字符），就能准确理解项目当前状态并无缝继续工作。

---

## 安装与接入方式

推荐安装在**用户级全局目录**：安装一次，本机所有项目和常用 Agent 都能直接识别。

### 方式一：直接和 Agent 对话安装（推荐）

打开任意 Coding Agent，按需要发送其中一句即可：

- **安装到通用用户级目录（推荐，多 Agent 共用）**：
  ```text
  请从 https://github.com/INWLY/agent-memory 安装 skills/agent-memory/，安装到 ~/.agents/skills/agent-memory/ 用户级目录
  ```

- **仅安装到当前 Agent 的目录**：
  ```text
  请从 https://github.com/INWLY/agent-memory 安装 skills/agent-memory/，安装到当前agent的 skills 目录
  ```

### 方式二：CLI 一键全局安装

```bash
npx skills add INWLY/agent-memory -g
```

### 方式三：手动复制安装

将 `skills/agent-memory/` 复制到以下对应目录（完成后新开对话生效）：

| 安装目标 | 目标路径 |
| :--- | :--- |
| **通用用户级目录（推荐）** | `~/.agents/skills/agent-memory/` |
| **Antigravity** | `~/.gemini/config/skills/agent-memory/` |
| **Codex** | `~/.codex/skills/agent-memory/`（或 `~/.agents/skills/agent-memory/`） |
| **Claude Code** | `~/.claude/skills/agent-memory/` |
| **安装到本项目下** | `<project-root>/.agents/skills/agent-memory/`（随当前仓库共享） |
| **其他 Agent** | 支持 Agent Skills 标准的工具（如 Gemini CLI、Pi 等）通常支持 `~/.agents/skills/agent-memory/` |

---

## 使用方式

无需启动任何后台服务，直接在对话中触发即可：

| 使用场景 | 你可以怎么说 | Agent 会做什么 |
| :--- | :--- | :--- |
| **首次初始化记忆** | `初始化记忆` / `init memory` / `创建项目记忆` | 分析项目文档、代码结构、配置与当前对话，在项目根目录生成 `agent-memory/`（不覆盖已有记忆）。 |
| **新 Agent 接手 / 开工恢复** | 直接下达实质性开发任务，或说 `用 agent-memory 恢复上下文，然后继续……` | 默认只读 `WORKING.md` + `PROJECT.md`（合计 ≤ 8,500 字符），按需再读 `DECISIONS.md`、`LEARNINGS.md` 或检索 `sessions/INDEX.md`。 |
| **完成任务 / 切换 Agent 交接** | `更新记忆` / `update memory` / `交接` | 写入 `sessions/YYYY-MM-DD/` 与 1 行 `sessions/INDEX.md`，更新对应 Track 并主动移出已归档项。 |
| **任务中断 / 临时暂停** | `先暂停，用 agent-memory 做好交接` | 记录未提交改动、失败测试、带解除条件的暂停范围与精确 `Resume Point`，方便下一个 Agent 无缝续跑。 |
| **长期整理与压缩** | `整理记忆` / `consolidate memory` / `压缩记忆` | 主动遗忘已归档状态、压回字符与条目预算、把旧决策迁入 `archive/DECISIONS-history.md`、清理失效经验。 |
| **只读健康体检** | `检查记忆` / `audit memory` / `审计记忆` | 默认只读，全面检查预算膨胀、长单行、过期暂停指令、新旧决策冲突、重复抄写和 Worktree 可见性。 |

> **可选强化**：如果希望所有 Agent 每次开工都更稳定地自动触发，可在项目 `AGENTS.md`（或全局规则文件）中加一行：
> ```markdown
> - Project memory lives in `agent-memory/`. Follow the `agent-memory` skill to read `WORKING.md` / `PROJECT.md` before substantive work and archive updates afterward.
> ```

---

## 目录结构

### 本仓库结构

```text
.
├── LICENSE
├── README.md
└── skills/
    └── agent-memory/
        └── SKILL.md
```

### 目标项目生成的记忆目录

```text
<project-root>/agent-memory/
├── PROJECT.md                    # ≤ 5,000 字符 / 100 行：稳定项目目标、当前架构、关键路径、命令与约束
├── WORKING.md                    # ≤ 3,500 字符 / 60 行：按 Active Tracks 组织的实时快照（已归档即移除）
├── DECISIONS.md                  # ≤ 6,000 字符：仅保留 Active 决策（DEC-YYYYMMDD-<slug>）
├── LEARNINGS.md                  # ≤ 8,000 字符 / 20 条：仅收录 [Verified] 可复用工程/方法论经验（不塞跑分）
├── sessions/                     # 按日追加的独立交接记录 + 单行可检索索引
│   ├── INDEX.md
│   └── YYYY-MM-DD/
│       └── HHMM-<agent>-<task-slug>.md
├── archive/                      # 按需创建：存放被取代/归档的历史决策，不污染热读
│   └── DECISIONS-history.md
└── experiments/                  # 可选：仅当项目本身缺少原生实验报告（如 REPORT.md）时创建
    └── <experiment-slug>.md
```

> 所有具体行为规则与模板均以 [`skills/agent-memory/SKILL.md`](skills/agent-memory/SKILL.md) 为唯一权威定义。

---

## License

[MIT](LICENSE)
