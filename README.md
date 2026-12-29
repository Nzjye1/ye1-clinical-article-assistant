# Ye1 临床文章助手

[`总入口 0.1.1-dev`](skills/ye1-clinical-article-assistant/SKILL.md) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-clinical-article-assistant/issues)

**1 个总入口，14 个可独立安装的专业 Skill。** 总入口根据已有方案、数据、统计结果、稿件或审稿意见判断当前进度，把同一篇文章的材料和已确认事项交给对应工具。可以只处理一个环节，也可以在条件具备时连续推进。

[**看示例**](#example) · [复制提问](#try) · [**安装全部 15 项**](#install) · [按需安装](#select) · [工具目录](#tools) · [不同 Agent](#agents) · [检查与更新](#manage)

<a name="example"></a>

## 614 条电话记录，论文里该写多少人？

一份出院表、一份拨号日志和一段初稿，已经可以开始。先看每行记录代表谁，再检查正文里的人数和结论。下面用同一组**模拟数据**展示几个环节，你可以从手头已有的材料开始。

| 手上有什么 | 先做哪件事 | 打开对应成果 |
|---|---|---|
| 只有研究问题 | 定义什么算完成一次随访 | [研究方案与收数表](https://github.com/Nzjye1/ye1-clinical-study-design#example) |
| 出院表和拨号日志 | 排除 80 条窗外记录，把余下 534 条归并到 400 人 | [多表整理示例](https://github.com/Nzjye1/ye1-clinical-data-organizing#example) |
| 每人一行的分析表 | 比较两组的完成比例，再看调整后的关联 | [结果表](https://github.com/Nzjye1/ye1-clinical-analysis-python#example) · [双面板图](https://github.com/Nzjye1/ye1-medical-research-figure#example) |
| 已有回归结果 | 说明参照组、效应量和区间 | [方法和结果段](https://github.com/Nzjye1/ye1-paper-writing#example) |
| 已有稿件和意见 | 核对分母和结论，再逐条修改 | [批注稿](https://github.com/Nzjye1/ye1-paper-review#example) · [修订稿与回复信](https://github.com/Nzjye1/ye1-paper-revision#example) |

**如果已经有稿件**，可以直接交给总入口检查。需要处理的文件留在获准环境，实际可调用的工具取决于当前 Agent 的安装和权限。

<a name="try"></a>

### 安装后可以这样问

```text
我有出院表和电话记录，想比较预约与未预约两组的随访完成情况。先核对人数，再用汇总结果起草结果段。每一步都保留依据。
```

<details>
<summary>再看两种问法</summary>

```text
我已有初稿和结果表。只核对摘要与表 1 的人数和比例，发现不一致时指出具体位置。
```

```text
这是第二轮审稿意见和上次回复。请沿用编辑看到的版本，判断哪些意见需要补分析，先处理材料已经齐全的部分。
```

</details>

[查看安装指令](#install)

## 总入口如何使用已有材料

- **还在定方案**　根据可获得的临床资料查文献、核对研究可行性。确认人群、结局和时间点后，再把字段带入收数表和伦理材料。
- **已有表格或统计结果**　需要提取和关联的记录先整理，已有合适工作表的研究可直接分析。已有汇总结果时，可从画图、写结果或核对稿件开始。
- **已有初稿或在投稿件**　按实际目标区分结构修改、语言处理、学术检查和投稿。收到审稿意见后，将补做的分析和文献带回相应意见、正文与回复信。

<a name="install"></a>

## 安装全部 15 项

把这条指令发给支持安装 Skill 的 AI 助手。整套包含总入口和 14 个专业 Skill。

```text
请从 https://github.com/Nzjye1/ye1-clinical-article-assistant 安装 Ye1 临床文章助手总入口和全部 14 项专业 Skill。先核对已有来源和本地修改，避免覆盖。完成后按名称核对 15 项，列出实际装好和仍缺的项目。
```

### 只装总入口

下面两条指令任选一条。总入口负责判断进度和建议下一步，专业工具按需另装。

**[SkillHub](https://skillhub.cn/skills/user_016da6f4/ye1-clinical-article-assistant)**

```text
请根据 https://skillhub.cn/install/skillhub.md，安装 @user_016da6f4/ye1-clinical-article-assistant。
```

**GitHub**

```text
请从 https://github.com/Nzjye1/ye1-clinical-article-assistant 只安装「Ye1 临床文章助手」总入口（ye1-clinical-article-assistant），不加装其他工具。先核对已有版本，保留本地修改。装好后请回读总入口的来源和版本。
```

### 用命令行装齐 15 项

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill "*"
```

在目标项目目录打开终端。命令行方式需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。`--skill "*"` 选择本仓库中的全部 Skill，安装时按提示选择目标 Agent。安装完成后可用 [已安装清单](#manage) 核对。

<a name="select"></a>

### 查看与按需安装

只查看仓库内可选的 Skill 名称，不安装文件。

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --list
```

<details>
<summary><strong>只安装总入口</strong>　识别进度并衔接当前已有的工具</summary>

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill ye1-clinical-article-assistant
```

单独安装总入口时，其余 14 项不会自动安装。

</details>

<details>
<summary><strong>只安装一个或多个专业 Skill</strong>　从总仓库选择，或直接从独立仓库安装</summary>

从总仓库中只选择科研组图。

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill ye1-medical-research-figure
```

同时选择临床分析与科研组图。

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill ye1-clinical-analysis-python --skill ye1-medical-research-figure
```

也可以直接从独立仓库安装同一个 Skill。下表的项目名称均链接到对应仓库，里面有各自的命令和可复制的 Agent 安装指令。

```bash
npx skills add Nzjye1/ye1-medical-research-figure
```

同名 Skill 在同一安装范围内建议只保留一个来源，后续按原来源更新。

</details>

<details>
<summary>手动导入</summary>

从仓库的 Code 菜单选择 Download ZIP，解压后导入 `skills/` 下需要的完整目录。也可[只下载总入口 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-clinical-article-assistant/main/downloads/ye1-clinical-article-assistant-skill.zip)，该文件只包含总入口。

</details>

<a name="tools"></a>

## 14 项专业 Skill

| 专业 Skill 和安装入口 | 功能与输出 |
| :--- | :--- |
| [**Ye1 临床研究方案与数据准备**](https://github.com/Nzjye1/ye1-clinical-study-design)<br>[安装](https://github.com/Nzjye1/ye1-clinical-study-design#install) · [源码](https://github.com/Nzjye1/ye1-clinical-study-design/tree/main/skills/ye1-clinical-study-design) | 比较相近研究，核对样本、分组和结局的可获得性，形成研究方案、字段说明和收数表（CRF）。 |
| [**Ye1 医学文献调研**](https://github.com/Nzjye1/ye1-medical-literature-research)<br>[安装](https://github.com/Nzjye1/ye1-medical-literature-research#install) · [源码](https://github.com/Nzjye1/ye1-medical-literature-research/tree/main/skills/ye1-medical-literature-research) | 分页检索 PubMed，去重、记录逐篇筛选依据，整理可用全文和本地文献库，支持增量追踪。 |
| [**Ye1 医学文献精读与汇报**](https://github.com/Nzjye1/ye1-medical-literature-reading)<br>[安装](https://github.com/Nzjye1/ye1-medical-literature-reading#install) · [源码](https://github.com/Nzjye1/ye1-medical-literature-reading/tree/main/skills/ye1-medical-literature-reading) | 定位原文、解释关键图表、对照多篇研究，制作带逐页来源和讲者备注的 PPT 或 HTML。 |
| [**Ye1 医学研究伦理与登记**](https://github.com/Nzjye1/ye1-research-ethics-registration)<br>[安装](https://github.com/Nzjye1/ye1-research-ethics-registration#install) · [源码](https://github.com/Nzjye1/ye1-research-ethics-registration/tree/main/skills/ye1-research-ethics-registration) | 按机构模板准备申请表、知情同意材料和登记字段，核对不同文件中的研究事实并回复审查意见。 |
| [**Ye1 临床医学数据整理**](https://github.com/Nzjye1/ye1-clinical-data-organizing)<br>[安装](https://github.com/Nzjye1/ye1-clinical-data-organizing#install) · [源码](https://github.com/Nzjye1/ye1-clinical-data-organizing/tree/main/skills/ye1-clinical-data-organizing) | 从表格、病历和报告提取字段，按患者、就诊和时间窗关联数据，保留来源及待核清单。 |
| [**Ye1 临床医学数据预处理**](https://github.com/Nzjye1/ye1-clinical-research-preprocess)<br>[安装](https://github.com/Nzjye1/ye1-clinical-research-preprocess#install) · [源码](https://github.com/Nzjye1/ye1-clinical-research-preprocess/tree/main/skills/ye1-clinical-research-preprocess) | 在本机副本移除姓名、手机号、身份证号列，建立或复用患者 ID，保留其他字段及完整时间。 |
| [**Ye1 临床分析**](https://github.com/Nzjye1/ye1-clinical-analysis-python)<br>[安装](https://github.com/Nzjye1/ye1-clinical-analysis-python#install) · [源码](https://github.com/Nzjye1/ye1-clinical-analysis-python/tree/main/skills/ye1-clinical-analysis-python) | 执行组间比较、回归、生存分析、匹配、重复测量及预测建模，导出汇总表、图件和计算参数。 |
| [**Ye1 医学科研图片美化与组图**](https://github.com/Nzjye1/ye1-medical-research-figure)<br>[安装](https://github.com/Nzjye1/ye1-medical-research-figure#install) · [源码](https://github.com/Nzjye1/ye1-medical-research-figure/tree/main/skills/ye1-medical-research-figure) | 用汇总结果绘图或编排已有面板，核对字号和图注，导出论文图、脚本或可调整的布局文件。 |
| [**Ye1 医学论文图形摘要**](https://github.com/Nzjye1/ye1-graphical-abstract)<br>[安装](https://github.com/Nzjye1/ye1-graphical-abstract#install) · [源码](https://github.com/Nzjye1/ye1-graphical-abstract/tree/main/skills/ye1-graphical-abstract) | 对照论文、图号和统计量选取面板，用 HTML 和内联 SVG 组织研究流程、主要比较与结果。 |
| [**Ye1 医学论文写作**](https://github.com/Nzjye1/ye1-paper-writing)<br>[安装](https://github.com/Nzjye1/ye1-paper-writing#install) · [源码](https://github.com/Nzjye1/ye1-paper-writing/tree/main/skills/ye1-paper-writing) | 从方案和实际结果起草中英文全文或章节，补查文献、调整论证并生成可编辑 Word 稿。 |
| [**Ye1 医学论文去AI味**](https://github.com/Nzjye1/ye1-paper-humanizer)<br>[安装](https://github.com/Nzjye1/ye1-paper-humanizer#install) · [源码](https://github.com/Nzjye1/ye1-paper-humanizer/tree/main/skills/ye1-paper-humanizer) | 修改机械表达与重复铺垫，复核数字、否定关系、引文及结论强度，支持 Word 原生修订。 |
| [**Ye1 医学论文检查**](https://github.com/Nzjye1/ye1-paper-review)<br>[安装](https://github.com/Nzjye1/ye1-paper-review#install) · [源码](https://github.com/Nzjye1/ye1-paper-review/tree/main/skills/ye1-paper-review) | 对照方案、摘要、正文、表图和参考文献，定位不一致之处，输出原生批注与问题清单。 |
| [**Ye1 医学论文投稿助手**](https://github.com/Nzjye1/ye1-journal-submission)<br>[安装](https://github.com/Nzjye1/ye1-journal-submission#install) · [源码](https://github.com/Nzjye1/ye1-journal-submission/tree/main/skills/ye1-journal-submission) | 选刊、准备文件、经授权填报和提交，跟踪多篇稿件、补件、改投、校样与出版事项。 |
| [**Ye1 医学论文返修**](https://github.com/Nzjye1/ye1-paper-revision)<br>[安装](https://github.com/Nzjye1/ye1-paper-revision#install) · [源码](https://github.com/Nzjye1/ye1-paper-revision/tree/main/skills/ye1-paper-revision) | 逐条对应审稿意见，衔接补分析和文献核实，按最终修改稿核对回复信、章节与图表位置。 |

<a name="agents"></a>

## 不同 Agent 的安装方式

命令默认把 Skill 安装到当前项目，加 `--global` 后供同一用户跨项目使用。CLI 的 Agent 参数指定安装目标。实际执行还取决于 Agent 可用的文件、网络、浏览器和本机计算工具。

| Agent | 安装与核对 |
| --- | --- |
| Codex | 使用 `--agent codex`。项目目录为 `.agents/skills/`。 |
| Claude Code | 使用 `--agent claude-code`。在项目的 `.claude/skills/` 下核对。 |
| Cursor | 使用 `--agent cursor`。项目目录为 `.agents/skills/`，可与同项目的 Codex 共享。 |
| WorkBuddy | 从各独立仓库的「手动导入」获取所需单项包，通过「技能 → 添加技能 → 上传技能」选择本地包。平台对话安装面向技能市场，GitHub 单项请用上传入口。 |

[CLI 支持的 Agent 与安装路径](https://github.com/vercel-labs/skills/blob/main/docs/agents.md#supported-agents) · [WorkBuddy 官方技能说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)

<details>
<summary><strong>指定 Agent 和安装范围</strong>　复制其中一条即可</summary>

Codex · 仅当前项目

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill "*" --agent codex
```

Claude Code · 仅当前项目

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill "*" --agent claude-code
```

Cursor · 仅当前项目

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill "*" --agent cursor
```

Codex · 全局安装，跨项目使用

```bash
npx skills add Nzjye1/ye1-clinical-article-assistant --skill "*" --agent codex --global
```

</details>

<a name="manage"></a>

## 检查与更新

在安装时的项目目录运行。`add … --list` 查看远端可选项，`list` 查看本机已装项。核对整套时，按名称确认 1 个总入口和上表 14 项，其他已安装工具不计入。

**查看当前项目的已安装清单**

```bash
npx skills list
```

**检查上游变化和本地修改**

```bash
npx skills check
```

**只更新从临床文章助手总仓库安装的项目内 Skill**

```bash
npx skills update --project --source Nzjye1/ye1-clinical-article-assistant
```

<details>
<summary><strong>单项、全局和手动导入的更新方式</strong></summary>

更新当前项目中已安装的单项。将末尾名称换成安装清单里的实际名称。

```bash
npx skills update --project ye1-medical-research-figure
```

查看全局安装。

```bash
npx skills list --global
```

只更新从总仓库全局安装的 Skill。

```bash
npx skills update --global --source Nzjye1/ye1-clinical-article-assistant
```

从独立仓库安装的项目保留自己的来源。手动导入的包由对应 Agent 管理，更新时按原方式重新导入。

</details>

更新前先保留自行修改的内容。旧安装只有总入口时，请按[整套命令](#install)补齐其余项目。完成后重新查看清单。[Skills CLI 命令说明](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

<a name="versions"></a>

## 一项研究可以有多篇稿件

手里有一批病例，还没确定先做哪一题？可以用 [Ye1 病例选题助手](https://github.com/Nzjye1/ye1-case-research-topics) 判断哪些问题值得单做、哪些适合合写。它需要[单独安装](https://github.com/Nzjye1/ye1-case-research-topics#install)，不在这 15 项合集中。

总入口分别识别研究、稿件、版本和投稿轮次。沿用已确认的方案、结果表、图件、文献和作者决定，保留仍有疑问的事项。不同文章即使来自同一批数据，也要按实际归属使用材料。

- **分析转写作**　保留方案原定的设计与实际使用的方法。正文采用真正完成的分析和对应版本的汇总表。
- **返修转补分析**　保留意见原文、基准稿和原方法。补做的结果和局限回到同一条意见，未完成的工作继续标为待办。
- **投稿转进度管理**　分别记录草稿、正式提交、在审、录用、校样和发表状态，保留实际来源与核实时间。

## 运行条件与适用范围

单装专业 Skill 可以直接完成它负责的任务，无需先装总入口。只装总入口时，它能判断当前进度，并调用当前 Agent 实际可见、可用的工具。整套包含上表 14 项和总入口，不含 Meta 分析、原版临床分析客户包或付费数据库产品。

文件读写、联网检索、本机 Python、浏览器操作与跨会话记录取决于 Agent 的实际环境。任务可以直接交付成果，也可以结合当前操作说明方法和核对步骤。涉及正式提交或对外操作时，按授权范围执行。

患者原始和处理后的逐行记录、身份对照表与私有日志留在数据所在电脑。跨环节使用获准的字段说明、汇总结果和对应文件位置。

<a name="source"></a>

## 仓库目录

- [`skills`](https://github.com/Nzjye1/ye1-clinical-article-assistant/tree/main/skills)　整套目录，包含入口和 14 项独立 Skill。
- [`总入口 SKILL.md`](skills/ye1-clinical-article-assistant/SKILL.md)　当前任务判断、材料复用、稿件版本与专业工具选择。
- [`downloads`](https://github.com/Nzjye1/ye1-clinical-article-assistant/tree/main/downloads)　独立总入口的手动导入包，只含总入口。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-clinical-article-assistant/commit/5ad378fbef77b454a0b7de63daab31ca9fb21383)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-11](https://github.com/Nzjye1/ye1-clinical-article-assistant/commit/2ebfeb197af084d0fc1f94d903c77b0ff278d1e9)　同步 Skill 内容与对应的独立导入包。

[查看完整提交记录](https://github.com/Nzjye1/ye1-clinical-article-assistant/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-clinical-article-assistant/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-clinical-article-assistant/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-clinical-article-assistant/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
