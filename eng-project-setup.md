# 工程项目初始化

为工程方法论体系搭建仓库级配置：Issue 追踪器、分诊标签词汇、领域文档布局。首次使用工程流程前运行一次。

这是一个交互式过程，不是确定性脚本。探索、呈现发现、与用户确认、然后写入。

## 流程

### 1. 探索

查看当前仓库了解起始状态。读取已存在的东西；不要假设：

- `git remote -v` 和 `.git/config` — 这是 GitHub 仓库吗？哪个？
- `AGENTS.md` 和 `CLAUDE.md` 在仓库根目录 — 是否存在？是否已有 Agent 配置段落？
- `CONTEXT.md` 和 `CONTEXT-MAP.md` 在仓库根目录
- `docs/adr/` 和任何 `src/*/docs/adr/` 目录
- `docs/agents/` — 本方法论的先前输出是否已存在？
- `.scratch/` — 本地 Markdown Issue 追踪约定是否已在使用

### 2. 呈现发现并询问

总结已存在和缺失的。然后**逐一**引导用户做三个决定——呈现一个部分，获得用户回答，再进入下一个。不要一次倒出三个。

假设用户不知道这些术语的含义。每个部分以简短解释开始（它是什么、为什么方法论需要它、选不同的会怎样）。然后展示选项和默认。

**部分 A — Issue 追踪器**

> 解释："Issue 追踪器"是问题存放的地方。拆分 Issue、分诊、PRD、QA 等方法论会从中读写——它们需要知道是调 `gh issue create`、在 `.scratch/` 下写 Markdown 文件，还是遵循你描述的其他工作流。选择你实际用来追踪这个仓库工作的位置。

默认立场：如果 `git remote` 指向 GitHub，建议 GitHub。如果指向 GitLab，建议 GitLab。否则（或用户偏好），提供：

- **GitHub** — Issue 存在 GitHub Issues（使用 `gh` CLI）
- **GitLab** — Issue 存在 GitLab Issues（使用 `glab` CLI）
- **本地 Markdown** — Issue 存在本仓库 `.scratch/<feature>/` 下（适合单人项目或无远程的仓库）
- **其他**（Jira、Linear 等）— 请用户一段话描述工作流；记录为自由文本

当且仅当用户选了 GitHub 或 GitLab 时，追问一个问题：

> 解释：开源仓库常通过 Pull Request 接收需求——PR 是附带代码的 Issue。如果开启，分诊会将外部 PR 拉入同一队列，用同样的标签和状态处理（协作者的进行中 PR 不受影响）。如果 PR 不是你的需求入口，关闭。

- **PR 作为需求入口** — 是 / 否（默认：否）

**部分 B — 分诊标签词汇**

> 解释：分诊处理进来的 Issue 时，会把它推过一个状态机——需要评估、等待报告者、Agent 可拾取、需要人工、不修。为此，它需要应用你实际配置过的标签名。如果你的仓库已用不同的标签名（如 `bug:triage` 而非 `needs-triage`），在这里映射。

五个标准角色：

| 标准角色 | 含义 |
|---------|------|
| `needs-triage` | 维护者需要评估 |
| `needs-info` | 等待报告者提供更多信息 |
| `ready-for-agent` | 完全明确，Agent 可自主拾取 |
| `ready-for-human` | 需要人工实现 |
| `wontfix` | 不会处理 |

默认：每个角色的字符串等于其名称。问用户是否要覆盖。如果 Issue 追踪器没有现有标签，默认即可。

**部分 C — 领域文档**

> 解释：一些方法论（改善代码库架构、Bug 诊断、TDD）读 `CONTEXT.md` 文件学习项目的领域语言，读 `docs/adr/` 了解过去的架构决策。它们需要知道仓库是单一上下文还是多上下文（如 monorepo 的前后端独立上下文），以便在正确位置查找。

确认布局：

- **单一上下文** — 仓库根一个 `CONTEXT.md` + `docs/adr/`。大多数仓库是这种。
- **多上下文** — 根目录 `CONTEXT-MAP.md` 指向每个上下文的 `CONTEXT.md`（典型 monorepo）。

### 3. 确认并编辑

向用户展示以下草稿：

- 要添加到 Agent 配置文件的 `## Agent skills` 段落
- `docs/agents/issue-tracker.md` 的内容
- `docs/agents/triage-labels.md` 的内容
- `docs/agents/domain.md` 的内容

让用户编辑后再写入。

### 4. 写入

**选择要编辑的文件：**

- 如果 `CLAUDE.md` 存在，编辑它
- 否则如果 `AGENTS.md` 存在，编辑它
- 都不存在，问用户要创建哪个——不要替他们选

不要在 `CLAUDE.md` 已存在时创建 `AGENTS.md`（反之亦然）——始终编辑已有的那个。

如果已选文件中已有 Agent 配置段落，原地更新内容而非追加重复。不要覆盖用户对周围段落的编辑。

要添加的段落模板：

```markdown
## Agent skills

### Issue tracker

[一行概述问题追踪在哪里，以及外部 PR 是否是分诊入口]

### Triage labels

[一行概述标签词汇]

### Domain docs

[一行概述布局——"单一上下文"或"多上下文"]
```

然后写入三个文档文件：

**issue-tracker.md** — 根据选择写入对应内容：
- GitHub：记录使用 `gh` CLI 的约定（创建、查看、列表、评论、标签、关闭）
- GitLab：记录使用 `glab` CLI 的对应操作
- 本地 Markdown：记录 `.scratch/` 下的文件约定
- 其他：使用用户描述写入

**triage-labels.md** — 标签映射表：

| 标准角色 | 本仓库标签 | 含义 |
|---------|-----------|------|
| `needs-triage` | `needs-triage` | 维护者需要评估 |
| `needs-info` | `needs-info` | 等待报告者 |
| `ready-for-agent` | `ready-for-agent` | Agent 可拾取 |
| `ready-for-human` | `ready-for-human` | 需人工实现 |
| `wontfix` | `wontfix` | 不修 |

编辑右列匹配实际使用的词汇。

**domain.md** — 领域文档消费规则 + 布局：

消费规则：
- 探索前读 `CONTEXT.md`（根目录），或多上下文时读 `CONTEXT-MAP.md` 指向的各上下文 `CONTEXT.md`
- 读 `docs/adr/` 中与工作区域相关的 ADR
- 这些文件不存在时静默继续，不要标记缺失
- 输出中使用 `CONTEXT.md` 定义的术语，不要漂移到同义词
- 输出与现有 ADR 矛盾时显式标注

单一上下文布局：
```
/
├── CONTEXT.md
├── docs/adr/
│   ├── 0001-xxx.md
│   └── 0002-xxx.md
└── src/
```

多上下文布局：
```
/
├── CONTEXT-MAP.md
├── docs/adr/          ← 系统级决策
└── src/
    ├── context-a/
    │   ├── CONTEXT.md
    │   └── docs/adr/  ← 上下文级决策
    └── context-b/
        ├── CONTEXT.md
        └── docs/adr/
```

### 5. 完成

告知用户设置完成，以及哪些工程方法论现在会读取这些文件。提醒可以直接编辑 `docs/agents/*.md`——重新运行本方法论仅在需要切换 Issue 追踪器或从零开始时。

## 检查清单

- [ ] 已探索仓库现有状态（remote、配置文件、文档目录）
- [ ] 已逐一引导用户确认三个决定
- [ ] 已向用户展示草稿并获得编辑确认
- [ ] 已写入 Agent 配置段落到正确文件
- [ ] 已写入 `docs/agents/issue-tracker.md`
- [ ] 已写入 `docs/agents/triage-labels.md`
- [ ] 已写入 `docs/agents/domain.md`
- [ ] 未创建冗余配置文件（CLAUDE.md vs AGENTS.md 二选一）
