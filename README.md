# supervisor — 科研助理

使用 `steamharness.defineBot` 声明 Core Agent Bot，角色是**科研副导师（research supervisor assistant）**：基于内置的 Supervisor-Skills 十个技能、Humanizer 与 handbook 教材，回答科研问题、评估 Idea、规划与写作论文、设计图表、投稿前自审。

通过宿主设置或 CLI Web 项目配置选择模型。

```sh
steamharness structure .
steamharness web .
```

## 角色定义

日常讨论从用户已有的想法、实验或草稿谈起。问题宽泛时，先问一个会影响建议的问题；已有材料时，直接分析或修改。方法指南和手册按需查阅。回复用具体的研究理由解释建议，并为文献、数据等事实给出可核验的来源。

## 斜杠命令

| 命令 | 作用 |
| --- | --- |
| `/eval-idea` | 讨论想法最值得验证的地方 |
| `/write-intro` | 用已有材料组织引言 |
| `/review` | 找出最影响稿件结论的问题 |
| `/survey` | 梳理领域里的关键工作和开放问题 |

## 技能

Core 自动发现 `resources/skills/` 下的技能。运行时，Agent 先列出技能，再读取对应的 `SKILL.md`。在 Bot 输入框键入 `@skill:idea-evaluator` 可以选用该技能。

| 技能 | 用途 |
| --- | --- |
| `deep-research` | 综述级文献深度调研：多视角检索、逐条引用核验、MECE 综合 |
| `idea-evaluator` | 按「更高更快更强」五维框架 + 生命周期/能力匹配评估研究 Idea |
| `vibe-research-workflow` | Vibe Coding / Vibe Figure / Vibe Writing 的工具选择与行为规则 |
| `intro-drafter` | 基于六段式 Flowchart 撰写 Introduction 正文（引用经检索核验） |
| `paper-writer` | 证据门控的论文写作：每个事实声明可溯源，引用独立核验 |
| `benchmark-paper-template` | Benchmark / Evaluation 类论文的五支柱梳理与骨架 |
| `paper-polish` | 忠于原意的润色、去 AI 腔、措辞分寸、中文稿改写为投稿级英文 |
| `humanizer` | 润色用户稿件，也可在日常对话中按需精简助手自己的回复，保留原意和研究依据 |
| `tech-paper-template` | 技术类 Full Paper 的完整逻辑链思考模板 |
| `figure-designer` | 动机图 / 总览图 / 实验图的设计范式选择与质量审计 |
| `pre-submission-reviewer` | 顶会审稿人视角的投稿前自审（宏观逻辑、写作细节、语法、LaTeX、图） |

技能清单与用法由 `skill` 工具的 `action: "list"` / `action: "read"` 提供，如：

```sh
steamharness json . -- --dry-run --payload '{"prompt":"列出可用技能"}'
```

## 辅助资料：handbook

`resources/handbook/` 保存配套教材，随发行包发布。输入框可以选用 `@skill:project-resources`。通过 `skill` 读取正文时，路径从资料根目录算起，例如 `handbook/zh/` 下的章节文件。

```
resources/handbook/
├── zh/    中文原版，6 章 18 篇
├── en/    英文镜像，6 章 18 篇
└── assets/  各章插图（10 张）
```

| 章 | 主题 | 对应技能 |
| --- | --- | --- |
| `01_Preliminary` | 如何评价一篇论文的质量 | — |
| `02_Idea_Generation` | Idea 生命周期、更高更快更强、颠覆式创新 | `idea-evaluator` |
| `03_Paper_Writing` | Introduction 思考模型、技术类 / Benchmark 模板、写作 Checklist | `intro-drafter`、`tech-paper-template`、`benchmark-paper-template`、`paper-writer` |
| `04_Scientific_Plotting` | 动机图 / 总览图 / 实验图与绘图工具 | `figure-designer` |
| `05_Vibe_Research` | Vibe Research / Vibe Coding 实战笔记 | `vibe-research-workflow` |
| `06_Case_Studies` | Alpha-SQL、AFlow、LEAD 论文写作剖析 | `pre-submission-reviewer` 的对照案例 |

章内相对链接与插图路径保持可用（28 条章节互链、32 处图片引用全部可解析）。上游 `handbook/01_Preliminary/博士生科研入门辅导.pdf`（17 MB）未包含，需要时请到上游仓库下载。

## 来源与许可

Humanizer 4.0.0 采用 MIT 许可，授权文本随技能保存在 `resources/skills/humanizer/LICENSE`。为让项目技能列表显示完整说明，安装时将上游描述排为单行。[上游版本](https://github.com/blader/humanizer/tree/a32f24407364c74c812b43c15926d638bee1e072)

十个原有科研技能与配套手册复制自 [HKUSTDial/Supervisor-Skills](https://github.com/HKUSTDial/Supervisor-Skills)，commit `364d96236dab51eacbeb45bcfb56ebd7e3938d5c`（2026-11-23）。上游许可为 CC BY-NC-SA 4.0，全文见 `resources/skills/SUPERVISOR-SKILLS-LICENSE.txt`。该仓库的 `others/`（drawio-reconstruction、rebuttal-guidance）未安装。

技能正文与手册正文逐字节保持上游内容；仅 9 个技能 `SKILL.md` 的 frontmatter `description` 从 YAML 折叠块改为单行，以便当前 Core 的 frontmatter 解析器读取描述（文字内容未改）。

## 依赖

`package.json` 的 `devDependencies` 通过 `vendor/` 下的 SDK 安装包解析，两个包已随仓库提交，克隆后可直接安装：

```sh
pnpm install
```

`vendor/steamharness/` 里的 tgz 是本机构建产物（`steamharness` 0.2.17、`@steamharness/cli` 0.2.17），并非从公开 registry 下载：包内含构建时的本机绝对路径字符串。要换成公开发布版本，请替换该目录下的安装包并同步 `pnpm-lock.yaml`。

## 模型

项目 AI 模型记在项目配置的 `STEAMHARNESS_AGENT_MODELS`（不在源码里）。当前 Default 配置已写入一个系统 AI 引用：

```json
{ "id": "model-supervisor-default", "name": "deepseek-flash", "source": "system", "credentialId": "sub2api:9", "model": "deepseek-flash" }
```

在 Studio 会话里直接运行即可（Studio 提供系统 AI 连接）。命令行 `steamharness json` 没有 Server 登录时会在模型解析阶段报 `System AI requires a Server connection`，这是环境限制，不是项目配置错误。想换模型在「项目配置 → AI models」里改。

## 提示词与工具

提示词和工具在 `index.ts` 的 `agent` 与顶层 `tools` 中配置；输入可用 `prepareInput` 补充，输出格式由 Core 固定提供。
