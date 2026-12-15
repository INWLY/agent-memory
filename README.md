# agent-memory-skill (`shared-memory`)

一个遵循 **Agent Skills** 开放标准的纯指令型（Instruction-only）跨厂商项目共享记忆 Skill。所有运行规则全部集中在 [`skills/shared-memory/SKILL.md`](skills/shared-memory/SKILL.md)，不依赖数据库、MCP Server、后台服务、Hooks 或任何厂商专属机制。

**核心目标**：让一个从未参与过该项目的 AI Agent，只需读取有限的几份 Markdown 文件（默认 `WORKING.md` + `PROJECT.md`），就能准确理解项目当前状态并无缝继续工作。

## 目录结构

```text
.
├── LICENSE
├── README.md
└── skills/
    └── shared-memory/
        └── SKILL.md
```

在目标项目中使用时，Agent 会在目标项目根目录维护统一的 `agent-memory/` 目录（纯 Markdown）：

```text
<project-root>/agent-memory/
├── PROJECT.md
├── WORKING.md
├── DECISIONS.md
├── LEARNINGS.md
├── sessions/
│   └── YYYY-MM-DD/
│       └── HHMM-<agent>-<task-slug>.md
└── experiments/          # 可选，仅在 ML/科研/基准实验项目中创建
    └── <experiment-slug>.md
```

## 安装与接入方式

### 方式一：一键安装（推荐）

支持 Agent Skills CLI 的环境可直接从本仓库安装：

```bash
npx skills add INWLY/agent-memory-skill
```

### 方式二：手动复制或软链接

将 `skills/shared-memory/` 整个目录复制或软链接（symlink）到对应 Agent 的 skills 目录中（保证父目录名 `shared-memory` 与 `SKILL.md` 中的 `name: shared-memory` 一致）。

#### 跨厂商项目级共享安装（推荐）

如果多个 Agent 共用同一个代码仓库，建议优先放在项目级通用目录：

```text
<your-project>/.agents/skills/shared-memory/SKILL.md
```

`Codex`、`Gemini CLI`、`Antigravity`、`Pi Agent` 均原生支持项目级 `.agents/skills/` 发现；对于仅扫描自身目录的环境（如部分 `Claude Code` 配置），可将 `.claude/skills/shared-memory` 软链接指向 `../../.agents/skills/shared-memory`。

> **Windows 提示**：若未开启开发者模式或 `git config core.symlinks=false`，仓库内的软链接可能退化为纯文本文件导致识别失败。Windows 团队成员建议在本机使用目录联接（`mklink /J .claude\skills\shared-memory .agents\skills\shared-memory`），或直接复制目录。

#### 各 Agent 路径对照

| Agent | 项目级路径（仓库内共享） | 用户级全局路径（跨项目复用） | 说明 |
| :--- | :--- | :--- | :--- |
| **Codex** | `.agents/skills/shared-memory/`（或 `.codex/skills/shared-memory/`） | `~/.agents/skills/shared-memory/`（或 `~/.codex/skills/shared-memory/`） | 遵循 Agent Skills 标准，自动发现 `SKILL.md`。 |
| **Claude Code** | `.claude/skills/shared-memory/` | `~/.claude/skills/shared-memory/` | 建议项目内通过软链接（Windows 可用 `mklink /J` 或复制）复用 `.agents/skills/shared-memory/`，避免多份副本漂移。 |
| **Gemini CLI** | `.agents/skills/shared-memory/` 或 `.gemini/skills/shared-memory/` | `~/.agents/skills/shared-memory/` 或 `~/.gemini/skills/shared-memory/` | 启动时按渐进式披露加载 `name`/`description`，触发时读取完整 `SKILL.md`。 |
| **Antigravity** | `.agents/skills/shared-memory/` | `~/.gemini/config/skills/shared-memory/` | 自动向上遍历工作区目录发现 `.agents/skills/*/SKILL.md`。 |
| **Pi Agent** | `.agents/skills/shared-memory/` | `~/.agents/skills/shared-memory/`（或 `~/.pi/agent/skills/shared-memory/`） | 原生支持 Agent Skills 规范，自动扫描工作区及用户级目录。 |

### 可选强化提示（跨厂商 `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`）

由于不同 Agent 对 Skill 自动触发的积极程度不同，如果希望团队所有 Agent 在每次开工时都更稳定地触发 `shared-memory`，可在目标仓库根目录的 `AGENTS.md` 中添加一行轻量约定（非必需）：

```markdown
- Project memory lives in `agent-memory/`. Follow the `shared-memory` skill to read `WORKING.md` / `PROJECT.md` before substantive work and archive updates afterward.
```

## 快速使用

- **初始化记忆**：向任意 Agent 发送 `init memory`、`initialize memory`、`初始化记忆` 或 `创建项目记忆`。
- **自动恢复与交接**：在已有 `agent-memory/` 的项目中开始实质性开发、排错或接手前序任务时，Agent 会优先读取 `WORKING.md` 与 `PROJECT.md`，按需读取 `DECISIONS.md`、`LEARNINGS.md` 及特定 Session。
- **更新与归档**：仅在产出对后续工作有实质影响的变更时更新记忆；微小单点修正直接局部更新对应文件，重要任务、架构变更、决策、排错、实验或中断交接则创建独立 `sessions/YYYY-MM-DD/HHMM-<agent>-<slug>.md` 并以乐观对比合并方式更新 `WORKING.md` 等共享文件；也可随时要求「更新项目记忆」。
- **整理与压缩**：向任意 Agent 发送 `consolidate memory`、`clean memory`、`整理记忆` 或 `压缩记忆`。

> 所有具体行为规则、模板、身份标识与并发写入规范均以 [`skills/shared-memory/SKILL.md`](skills/shared-memory/SKILL.md) 为唯一权威定义。

## License

[MIT](LICENSE)
