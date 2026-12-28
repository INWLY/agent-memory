# agent-memory

让不同厂商的 Agent，或同一工具里的两个对话窗口，接着做同一件事。它们读写项目里的 Markdown 笔记。只需一个 [SKILL.md](skills/agent-memory/SKILL.md)，无需运行脚本、安装依赖或启动服务。

## 安装

把本仓库的 `skills/agent-memory/` 复制到各工具支持的 Skills 目录。如果工具都能读取 `~/.agents/skills/`，可以共用一份安装。

```text
~/.agents/skills/agent-memory/SKILL.md
```

也可通过 Skills CLI 安装远端已发布的版本。

```sh
npx skills add INWLY/agent-memory -g
```

是否自动加载取决于宿主。交接时可以直接点名 `agent-memory`。两个窗口必须能访问同一份项目笔记。安装同一个 Skill 不会自动同步不同电脑或独立克隆里的文件。

## 用两个窗口试一次

在同一个项目中，先对窗口 A 说

> 用 agent-memory 初始化记忆。我们决定导出 CSV 时保留原始列名，方便旧工具继续读取。下一步要验证中文列名。请做好交接。

关掉窗口 A，在新窗口 B 说

> 用 agent-memory 接手导出工作。只读告诉我上次做了什么决定、为什么、还有什么没验证。

窗口 B 应能解释保留列名的理由，并指出中文列名兼容性仍待验证。后续有实质进展时，Agent 会按约定更新笔记。切换窗口前也可以直接说“先暂停，写好交接”。

## 项目里的笔记

```text
agent-memory/
├── WORKING.md      # 当前任务、阻塞点、下一步
├── PROJECT.md      # 项目目标、约束和常用路径
├── DECISIONS.md    # 仍有效的决定及理由
├── LEARNINGS.md    # 已验证、可复用的经验
└── sessions/       # 首次交接时创建，每次交接单独写一份
    └── YYYY-MM-DD/HHMM-agent-topic.md
```

开工先读前两份，按需查找决策、经验和相关交接。已完成的工作移出 `WORKING.md`，实验细节链接到原始报告。字符预算由 Agent 自查。

**并行时没有写锁。** 多个窗口各写独立交接，由一个窗口合并共享笔记。使用 Git worktree 时先确认笔记位置。未跟踪的文件不会通过 Git 自动出现在其他工作树，纳入版本控制的副本则可能随分支不同。

## 从旧版切换

先让仍在写入的旧窗口完成交接，再把各工具的 Skill 安装目录换成单文件版。保留项目里的 `agent-memory/`，无需迁移或删除历史。若旧版还有 `pending/` 记录，先核对相关交接，再由一个窗口把仍有效的内容补入共享笔记。新版不再维护队列、锁或 `sessions/INDEX.md`，也不提供旧版命令和自动重试。

[MIT License](LICENSE)
