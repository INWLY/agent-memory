# agent-memory

一个遵循 **Agent Skills** 开放标准的纯指令型（Instruction-only）跨厂商项目共享记忆 Skill。所有运行规则全部集中在 [`skills/agent-memory/SKILL.md`](skills/agent-memory/SKILL.md)，不依赖数据库、MCP Server、后台服务、Hooks 或任何厂商专属机制。

**核心目标**：让一个从未参与过该项目的 AI Agent，只需读取有限的几份 Markdown 文件（默认 `WORKING.md` + `PROJECT.md`），就能准确理解项目当前状态并无缝继续工作。

---

## 安装与接入方式

推荐**安装到用户级全局目录**：一次安装后，本机所有项目和所有已安装的 Agent 软件（Codex、Claude Code、Gemini CLI、Antigravity、Pi Agent）都能直接识别并共用 `agent-memory`。

### 方式一：直接和 Agent 对话安装（最省心，推荐）

打开你常用的任意一个 Coding Agent，把下面这段话直接发给它即可：

```text
请帮我把 GitHub 仓库 https://github.com/INWLY/agent-memory 中的 `skills/agent-memory/` 安装到本机的用户级全局 skills 目录，让所有已安装的 AI Agent 都能在任意项目中识别到 `agent-memory`：
1. 将 `skills/agent-memory/SKILL.md` 安装到 `~/.agents/skills/agent-memory/SKILL.md` 作为主目录；
2. 检查本机是否存在其他 Agent 的用户级目录（如 `~/.claude/`、`~/.gemini/config/`、`~/.gemini/`、`~/.codex/`、`~/.pi/agent/`），对存在的客户端将其对应的 `skills/agent-memory` 链接或复制到主目录（macOS/Linux 用软链接，Windows 用 `mklink /J` 目录联接或直接复制）；
3. 安装完成后告诉我实际写入/链接了哪些路径。
```

### 方式二：使用 CLI 一键安装到用户级目录

支持 Agent Skills CLI 的环境可直接运行（`-g` 表示安装到用户级全局目录）：

```bash
npx skills add INWLY/agent-memory -g
```

> 如果只希望在当前单个项目内生效，去掉 `-g` 即可：`npx skills add INWLY/agent-memory`。

### 方式三：手动安装与各 Agent 路径对照

将本仓库中的 `skills/agent-memory/` 整个目录复制到用户级全局目录（保持文件夹名 `agent-memory` 与 `SKILL.md` 中的 `name: agent-memory` 一致）。建议以 `~/.agents/skills/agent-memory/` 为主副本，其他不自动扫描 `~/.agents/skills/` 的客户端通过软链接或复制复用同一份文件：

| Agent | 用户级全局路径（推荐，跨项目通用） | 项目级路径（可选，随仓库共享） | 说明 |
| :--- | :--- | :--- | :--- |
| **Codex** | `~/.agents/skills/agent-memory/`（或 `~/.codex/skills/agent-memory/`） | `.agents/skills/agent-memory/`（或 `.codex/skills/agent-memory/`） | 原生扫描 `~/.agents/skills/`，自动发现 `SKILL.md`。 |
| **Claude Code** | `~/.claude/skills/agent-memory/` | `.claude/skills/agent-memory/` | 建议链接或复制到 `~/.agents/skills/agent-memory/`，避免多份副本漂移。 |
| **Gemini CLI** | `~/.agents/skills/agent-memory/` 或 `~/.gemini/skills/agent-memory/` | `.agents/skills/agent-memory/` 或 `.gemini/skills/agent-memory/` | 启动时索引 `name`/`description`，按需加载完整 `SKILL.md`。 |
| **Antigravity** | `~/.gemini/config/skills/agent-memory/` | `.agents/skills/agent-memory/` | 用户级全局目录位于 `~/.gemini/config/skills/`。 |
| **Pi Agent** | `~/.agents/skills/agent-memory/`（或 `~/.pi/agent/skills/agent-memory/`） | `.agents/skills/agent-memory/` | 原生扫描 `~/.agents/skills/` 与项目级 `.agents/skills/`。 |

> **Windows 提示**：若未开启开发者模式或权限受限，符号链接可能创建失败或失效；跨目录复用时优先使用目录联接（例如 `cmd /c mklink /J "%USERPROFILE%\.claude\skills\agent-memory" "%USERPROFILE%\.agents\skills\agent-memory"`），或直接复制目录。安装完成后**新开一个 Agent 对话**即可生效。

---

## 使用方式

`agent-memory` 是纯指令型 Skill，无需启动后台服务，直接通过自然语言或在正常开发中触发即可：

| 使用场景 | 你可以怎么说 | Agent 会做什么 |
| :--- | :--- | :--- |
| **首次初始化记忆** | `初始化记忆` / `init memory` / `创建项目记忆` | 检查项目根目录，分析 README、代码结构、配置与当前对话，生成 `agent-memory/` 核心文件并列出待确认缺口（不会覆盖已有记忆）。 |
| **新 Agent 接手 / 开工恢复** | 直接下达实质性开发任务，或说 `用 agent-memory 恢复上下文，然后继续……` | 默认只读 `WORKING.md` + `PROJECT.md`（≤ 200 行），按需再读 `DECISIONS.md` / `LEARNINGS.md` 或最新 1 份 Session，核对实时代码后直接续干。 |
| **完成任务 / 切换 Agent 交接** | `更新记忆` / `update memory` / `交接` | 在 `sessions/YYYY-MM-DD/` 写入独立交接记录，并按乐观对比合并规则更新 `WORKING.md` 与受影响的共享文件。 |
| **任务中断 / 临时暂停** | `先暂停，用 agent-memory 做好交接` | 记录未提交改动、失败测试和精确的 `Resume Point`（文件、符号或命令），方便下一个 Agent 无缝接着做。 |
| **长期整理与压缩** | `整理记忆` / `consolidate memory` / `压缩记忆` | 去重、将 `WORKING.md` 压回 80 行内、将已取代决策移至 `## Superseded`（不删历史）、清理失效经验，并核验新 Agent 冷启动可接手性。 |

### 可选：让每次开工更稳定自动触发

纯 Skill 依赖模型按需决定是否触发。如果希望不同厂商的 Agent 每次开工都几乎 100% 自动先读项目记忆，可以在项目根目录的 `AGENTS.md`（或各客户端的全局规则文件）中加一行轻量约定：

```markdown
- Project memory lives in `agent-memory/`. Follow the `agent-memory` skill to read `WORKING.md` / `PROJECT.md` before substantive work and archive updates afterward.
```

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

在目标项目中使用时，所有 Agent 共同读写项目根目录下的同一份 `agent-memory/`（纯 Markdown）：

```text
<project-root>/agent-memory/
├── PROJECT.md       # ≤ 120 行：稳定项目目标、架构、关键路径、技术栈、构建/测试命令与约束
├── WORKING.md       # ≤ 80 行：当前焦点、进度、阻塞/待确认项、下一步与中断入口、最近 3-5 条索引
├── DECISIONS.md     # Active 决策在上、Superseded 在下（DEC-YYYYMMDD-<slug>，永不删除历史）
├── LEARNINGS.md     # ≤ 120 行：仅收录 [Verified] 的可复用排错经验与技术坑
├── sessions/        # 按日追加的各 Agent 独立交接记录（不互相覆盖）
│   └── YYYY-MM-DD/
│       └── HHMM-<agent>-<task-slug>.md
└── experiments/     # 可选，仅在 ML / 科研 / 基准实验项目中创建
    └── <experiment-slug>.md
```

> 所有具体行为规则、模板、身份标识与并发写入规范均以 [`skills/agent-memory/SKILL.md`](skills/agent-memory/SKILL.md) 为唯一权威定义。

---

## License

[MIT](LICENSE)
