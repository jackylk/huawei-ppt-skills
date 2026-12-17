# 华为风格 PPT、视频与开发计划技能

这套技能面向中文企业汇报、技术规划、架构评审和产品讲解。可以把调研和设计写成演示文稿，也可以沿用已有 PPT 和项目素材，继续做带中文旁白与字幕的介绍视频、开发任务书或实施计划书。

## 先选交付物

| 我想做什么 | 使用的技能 | 最终拿到什么 |
| --- | --- | --- |
| 做一份方便同事继续改的架构评审、产品方案或企业汇报，或只修改现有 PPT 的几页 | [`huawei-editable-ppt`](skills/huawei-editable-ppt/SKILL.md) | **可编辑 PPTX**，文字、表格、自绘模块和连线可在 PowerPoint 中逐项编辑 |
| 专门写一页现实挑战，或为已有技术难题补充证据 | [`huawei-challenge-ppt`](skills/huawei-challenge-ppt/SKILL.md) | 默认交付左侧证据、右侧挑战的可编辑 PPTX，可单独安装 |
| 从调研开始做技术规划，或按已有提纲快速制作一份图片式汇报 | [`huawei-imagegen-ppt`](skills/huawei-imagegen-ppt/SKILL.md) | **ImageGen 图片式 PPTX**，每页是一张整页图，页内文字和图形无法逐项编辑。保留页稿和提示词，便于按页重生成 |
| 把单页、几页或整份 PPT 改编成中文产品介绍或技术讲解 | [`ppt-to-video`](skills/ppt-to-video/SKILL.md) | **MP4、字幕和可复用源码**，按旁白组织镜头和对象动画 |
| 把已评审的 PPT 变成研发可以接手的任务或分阶段计划 | [`ppt-to-plan`](skills/ppt-to-plan/SKILL.md) | **开发任务书或实施计划书**，复用本地项目的原图、页稿和评审结论，明确任务、依赖与验收 |

## 现实挑战页 · `huawei-challenge-ppt`

用 [挑战页写法](skills/huawei-challenge-ppt/references/challenge-page.md) 把材料整理成左侧证据、右侧技术问题的可编辑页。指南包含证据选图、指标可比性、企业语义层示例和验收清单。

```text
用 $huawei-challenge-ppt 写一页现实挑战。左侧 60% 用评测截图、口径对照表和轨迹筛选图解释问题成因，
右侧 40% 分别写语义提取、跨域治理与语义演进的难点。每组两条问题，来源放备注，示意数据单独标明。
```

## 1. 可编辑 PPT · `huawei-editable-ppt`

适合需要多轮评审、跨人协作和现场修改的演示稿。可以复用已有演示稿的主题、字体和尺寸，也可以下载 [7 页 PowerPoint 样板](skills/huawei-editable-ppt/assets/architecture-review.pptx)，直接修改其中的文字、控制台控件、架构节点、连线和表格。

![可编辑样板预览，展示趋势曲线、控制台示意、总体架构和验收表](assets/editable-ppt-preview.jpg)

- **架构评审**。先给业务场景和总体架构，再用关键部件页说明服务职责、调用顺序、数据流向、权限和异常处理。详图沿用总图的模块名称和连线含义。
- **产品体验**。用控制台示意讲用户怎么选菜单、填参数、验证结果。需要说明运行机制时，单独用架构图展开。真实截图和设计示意分别标注。
- **局部改稿**。以用户认可的版本为基础，修改指定页面或插入新页。保留原有主题、备注、图片和跳转，复核受页序变化影响的引用。
- **业界与友商研究**。先围绕待验证的观点上网找证据和原图，再把相关的官方架构图、产品截图、发布会图表或论文图嵌成独立图片并标注出处。页上的结论、解释和标注仍可编辑。 [业界研究与原图流程](skills/huawei-editable-ppt/references/research-figures.md)

**从内容做新稿**

```text
用 $huawei-editable-ppt 做一份 8 页的门店巡检助手架构评审。
沿「业务场景 → 用户旅程 → 总体架构 → 关键部件 → 验收」组织。
每个关键部件页左侧画调用图和步骤，右侧写系统行为与异常处理。
交付可编辑的 PowerPoint。
```

**修改一份已有稿**

```text
用 $huawei-editable-ppt 修改这份 PPT。
在「上下文归属」之后插一页，说明身份校验、项目授权和跨 Space 召回。
沿用原来的页面样式，检查页码、备注和返回架构总图的链接。
```

[视觉风格与评审页型指南](skills/huawei-editable-ppt/references/review-layouts.md) 提供字号层级、用色与图文比例参考，涵盖全宽证据页、左图右解读和上下分层对照。

## 2. ImageGen 图片版 PPT · `huawei-imagegen-ppt`

这里有两条工作路径。**完整技术规划**把原始资料和用户已有判断梳理成趋势洞察与技术主张，再用总体架构、关键技术、建设节奏和验收来支撑。**已有内容的图片式短稿**从确定的提纲、正文或参考材料出发，直接规划页面和生成图片。

![技术规划工作区示例，展示研究资料、观点、页稿、提示词和交付物的关系](assets/tech-planning-live-workspace.png)

| 版式 | 适合内容 | 画面组织 |
| --- | --- | --- |
| **汇报版**，默认 | 战略、规划、比较、路线图 | 白底、灰色结构和少量红色强调，用表格、图表与证据支撑主张 |
| **生动版** | 技术机制、业务场景、协作流程 | 用人物、系统、文件和设备解释谁做什么、数据怎么走，同时保留技术细节 |

![ImageGen 生动版示例，展示方案总览、处理机制与详细表格](skills/huawei-imagegen-ppt/assets/lively-examples.jpg)

**从调研到规划**

```text
用 $huawei-imagegen-ppt 做一份企业知识库的技术规划。
先研究客户场景、友商能力与证据，整理建设方向和争议点，再写页稿。
每项关键技术写清原理、模块、建设节奏和验证方式，保留来源。
```

**按现有提纲制作短稿**

```text
用 $huawei-imagegen-ppt 按这份提纲做 4 页图片式汇报，采用生动版。
用具体人物和业务对象画清协作过程。论文图用原图，标明出处。
保留页稿与 ImageGen 提示词，方便我之后单独改第 3 页。
```

完整项目通常会保存原始资料与索引、观点和页稿、逐页提示词、最终页面图片与 PPTX。可以只做调研，也可以用 [`ppt-to-plan`](skills/ppt-to-plan/SKILL.md) 把已有规划交给研发，用 [`ppt-to-video`](skills/ppt-to-video/SKILL.md) 做技术讲解。生成后的图片式 PPTX 每页只有一张整页图，局部改稿通过更新页稿或提示词后重生成受影响页面。

查看 [完整技术规划流程](skills/huawei-imagegen-ppt/SKILL.md)、[图片式短稿流程](skills/huawei-imagegen-ppt/references/short-imagegen-deck.md)、[汇报版规范](skills/huawei-imagegen-ppt/references/report-style.md) 与 [生动版规范](skills/huawei-imagegen-ppt/references/lively-style.md)。

## 3. PPT 转中文介绍视频 · `ppt-to-video`

适合产品功能介绍、技术机制讲解和企业方案传播。先从听众和任务出发写分镜，再按照实际配音长度调整画面。角色、系统、文档与业务事件用独立视觉对象呈现，镜头之间保留持续存在的场景和角色。简单主题通常做成 30–60 秒，复杂主题按讲解所需展开。

![巡检助手的 40 秒分镜示意，依次表现发现异常、核对规则和库存、确认后生成工单](assets/ppt-to-video-storyboard.jpg)

```text
用 $ppt-to-video 把这两页架构 PPT 改编成一段约 40 秒的中文产品介绍。
从门店员工发现库存异常讲起，说明助手如何核对制度、库存和权限，
最后展示员工确认后生成工单。交付 MP4、中文字幕和可复用的制作文件。
```

已有 PPT 项目时，视频、字幕和制作文件放在同一项目目录。讲解对象按旁白出场，技术细节和来源按原稿核对。成片检查动作连贯性、字幕可读性和音画同步。

查看 [视频制作流程](skills/ppt-to-video/SKILL.md)、[分镜与素材](skills/ppt-to-video/references/story-and-assets.md) 和 [成片验收](skills/ppt-to-video/references/acceptance.md)。

## 4. PPT 转开发任务书或实施计划书 · `ppt-to-plan`

评审会定下一个特性后，研发需要知道首版改什么、先做哪一部分、怎么验收。这个 Skill 先从 PPT 项目目录找回原图、来源索引、页稿、架构图和研讨记录，再把已经确认的设计写成任务。提供目标代码仓库时，还会核对现有模块、接口与测试，将确认过的改动位置写入文档。

- **开发任务书**。按特性拆出模块、接口、依赖和开发步骤，为每项任务写清预期行为与可验证的验收用例。
- **实施计划书**。按里程碑安排交付能力、前置依赖、责任方和完成条件。评审未定的决策或日期标为待确认。

```text
用 $ppt-to-plan 把这份评审 PPT 和本地项目里的页稿、架构图与研讨记录整理成开发任务书。
围绕联合召回，列清首版范围、依赖、Access 授权、沙箱召回和验收用例。
按任务标注对应页或评审结论，把任务书存回 PPT 项目目录。
```

默认把开发任务书或实施计划书分别存为 `planning/codex-dev-taskbook.md` 或 `planning/implementation-plan.md`。查看 [PPT 转计划的完整流程](skills/ppt-to-plan/SKILL.md)。

## 安装与使用

可以直接让 Codex 从 [仓库](https://github.com/jackylk/huawei-ppt-skills) 安装这五个技能，也可以从本地 checkout 手工复制。下列命令在**仓库根目录**执行。

**Codex**

```bash
mkdir -p ~/.codex/skills
cp -R skills/huawei-challenge-ppt skills/huawei-editable-ppt skills/huawei-imagegen-ppt skills/ppt-to-video skills/ppt-to-plan ~/.codex/skills/
```

**Claude Code**

```bash
mkdir -p ~/.claude/skills
cp -R skills/huawei-challenge-ppt skills/huawei-editable-ppt skills/huawei-imagegen-ppt skills/ppt-to-video skills/ppt-to-plan ~/.claude/skills/
```

在 Codex 或 Claude Code 中，安装后可在新会话里按技能名调用，例如「用 `$huawei-editable-ppt` 修改这份 PPT」。如果本机以前安装过 `huawei-style-ppt`，请留意其汇报版、生动版和图片式短稿能力已经迁入 `huawei-imagegen-ppt`。之前安装的 `huawei-tech-planning-ppt` 已更名为 `huawei-imagegen-ppt`。按上面的命令安装新名称后，用新名称调用。仓库与本机安装副本需要分别更新。

### DeepSeek Harness（DSH）

这五个技能是带 `SKILL.md` 的本地目录包。已安装 DSH 时，可以先用 `dsh --version` 确认命令可用。DSH 会在用户技能目录和项目技能目录里发现它们。 [DSH 技能目录与加载优先级](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/subsystems/skills.zh.md#本地发现优先级)

**安装到用户目录**。在本仓库根目录执行，安装后可在不同项目中使用。设置了 `DSH_HOME` 时，使用该目录下的 `skills`。

```bash
dsh_skills_dir="${DSH_HOME:-$HOME/.dsh}/skills"
mkdir -p "$dsh_skills_dir"
cp -R skills/huawei-challenge-ppt skills/huawei-editable-ppt skills/huawei-imagegen-ppt skills/ppt-to-video skills/ppt-to-plan "$dsh_skills_dir/"
```

**仅在一个项目中使用**。在目标项目根目录执行以下命令，将示例路径替换为本仓库的实际位置。项目里的同名技能优先于用户目录的版本。

```bash
ppt_skills_repo="$HOME/code/huawei-ppt-skills"
mkdir -p .dsh/skills
cp -R "$ppt_skills_repo/skills/huawei-challenge-ppt" \
  "$ppt_skills_repo/skills/huawei-editable-ppt" \
  "$ppt_skills_repo/skills/huawei-imagegen-ppt" \
  "$ppt_skills_repo/skills/ppt-to-video" \
  "$ppt_skills_repo/skills/ppt-to-plan" .dsh/skills/
```

复制后，目录结构应为 `skills/<技能名>/SKILL.md`，并保留相邻的 `references/`、`scripts/` 和 `assets/`。如果会话运行在远程工作区，请把项目级技能装到实际运行该会话的工作区。启动或打开 DSH 会话，在输入框里用 `/<技能名>` 显式调用。在终端可用 `dsh --profile tui`，网页界面可用 `dsh web`。 [DSH 显式调用说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/skill/tool-skill/README.md#what-the-model-gets)

```text
/huawei-challenge-ppt 提炼三项技术挑战，逐项说明证据与成因。
/huawei-editable-ppt 把这份方案做成 8 页可编辑的架构评审 PPT，保留原生架构节点和连线。
/huawei-imagegen-ppt 按这份提纲做 4 页 ImageGen 图片式汇报，保留页稿和逐页提示词。
/ppt-to-video 把这两页 PPT 做成约 40 秒的中文介绍视频，交付 MP4 和字幕。
/ppt-to-plan 根据评审 PPT 和项目里的页稿、研讨记录，整理首版开发任务、依赖和验收用例。
```

首次验证可发送 `/huawei-editable-ppt 先说明你加载了哪个技能，只列出制作步骤，暂不生成文件`。如果没有发现技能，检查 DSH 的实际工作目录、`DSH_HOME` 和 `SKILL.md` 的层级，再检查当前 profile 是否启用了本地技能加载。图片和视频能否生成，还取决于该 profile 提供的工具，见下方运行依赖。

## 运行依赖

| 交付 | 运行环境 |
| --- | --- |
| 可编辑 PPTX | 需要能创建和检查 PowerPoint 对象的演示文稿工具。采用 Python 路径时可安装 `python-pptx` |
| ImageGen 图片式 PPTX | 需要可用的 ImageGen。仓库的图片打包和原图嵌入脚本依赖 `python-pptx`、`Pillow` |
| 带旁白的 MP4 | 需要可用的素材生成、中文语音和视频渲染环境。采用 Remotion 时还需相应的 Node.js、浏览器与 FFmpeg 等依赖 |
