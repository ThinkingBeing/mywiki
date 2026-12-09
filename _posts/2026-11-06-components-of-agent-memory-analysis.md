---
layout: post
title: "解读 Anthropic《The components of agent memory》：记忆是对未来要用什么的预测，dreaming 是空闲时用日志重做记忆"
description: "Agent 记忆不是权重更新。当场记的是显著性判断；dreaming 在交互之间回头读日志，改错、建 wiki、把少量索引注入下一场。只存查不回来的东西；错笔记比没有记忆更糟。"
date: 2026-11-06
created_at: 2026-12-09 16:09:48 +0800
categories: anthropic ai-agent memory dreaming
author: Lance Martin
source: https://www.anthropic.com/research/components-of-agent-memory
---

# 解读 Anthropic《The components of agent memory》：记忆是对未来要用什么的预测，dreaming 是空闲时用日志重做记忆

> 来源: Anthropic Research | [原文](https://www.anthropic.com/research/components-of-agent-memory) | 作者 Lance Martin | 约 2026-11-06 | HN 190 分 / 105 评

## 1. 文章基本信息

- **标题:** The components of agent memory
- **来源:** Anthropic Research（工程实验文；挂了 Managed Agents 的 [Dreams](https://platform.claude.com/docs/en/managed-agents/dreams) cookbook，正文是评测和分层，不是功能发布稿）
- **链接:** https://www.anthropic.com/research/components-of-agent-memory
- **作者:** Lance Martin（编辑 Caitlin Love、Tom Chivers、Rebecca Hiscott、Jake Eaton、Blake Wilson；Pokémon 实验致谢 David Hershey）
- **发布日期:** 约 2026-11-06（HN 主帖 2026-11-07）
- **体裁:** 用几组内部评测拆「当场写笔记 / dreaming / wiki / 注入上下文」各贡献什么。数字全部来自 Anthropic 自家跑分，不是第三方复现。

文中 **dreaming** 保留英文，中文按原文操作含义说成 **离线记忆整理**：交互之间回头读日志，改错、写新笔记、做新表征。**sleep-time compute** 译为空闲时段计算；**memory store / memory directory** 译为记忆库 / 记忆目录。

## 2. 文章要解决的核心问题（论点）

**跨 session 的 Agent 该记住什么、记在哪一层、何时整理？怎样让「写下来」变成对未来有用的预测，而不是一份过期的流水账？**

克尔凯郭尔那句被拿来当题眼：生活只能向后理解，却必须向前过。Agent 当场写笔记时还不知道下一场要什么；**dreaming** 才是向后看——用已经发生过的会话日志，把记忆整理成以后用得上的结构。

## 3. 问题所处的背景上下文

权重不会在你用的时候改。一次对话里的 **in-context learning（上下文内学习）** 窗口一关就没了；**compaction（压缩）** 只是把旧轮次收成摘要，好在同一条长任务里继续干，并不跨 session。所以「agent memory」在文里被收窄成：**从经验和任务里长出来、存成以后能读的上下文、跨 session 还在的知识**。不是微调，不是 RAG 产品名，也不是把聊天记录整段塞回去。

当场写笔记有两个硬伤，原文后文也当作开放问题：主任务还在跑，写笔记会抢注意力；而且这一刻不知道下一场真正需要什么，于是要么什么都记（档案爆炸、状态过期），要么该记的没记。Letta / UC Berkeley 的 [sleep-time compute](https://arxiv.org/abs/2504.13171) 把解法写成：用户不在时，拿空闲算力重组已有上下文。Anthropic 把同一过程叫 dreaming。文中同时链到 Google 的 [SLEEP](https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/)：睡眠隐喻相同，Google 落在权重巩固，本文落在外存上的笔记和 wiki。

2026 年下半年这个分层变得急：coding agent、常开助手、公司语料问答都已经跨很多 session。本文用 CL-Bench、Pokémon、Stainless 内部语料、Harvey LAB 来看每一层到底买到了什么。

## 4. 文章的核心观点

### 4.1 Dreaming：交互之间，用日志把记忆重新组织一遍

原文用人脑分工起笔，不是当诗用。海马体当场编码，经验立刻能用；只有一部分会在睡眠和安静休息时被 **replay（重放）**，慢慢蒸进新皮层——我们平时说的「知识」多半在那里。Agent 可以按同一套分工来：干活时把过程写进日志或 transcript；交互之间的空闲时间，回头看这些日志，改错、写新笔记、做出新的表征。Letta / Berkeley 把空闲时段的重组叫 sleep-time compute；Anthropic 把用日志整理记忆的这一步叫 **dreaming**。

原文给 dreaming 的产出列得很具体（图 1）：纠正笔记、创建笔记、构建表征（例如 wiki）、塑造下一场预先装进窗口的内容。它可以从 transcript 往上改每一层，也可以在相邻上层之间来回整理。

当场写和离线整理抢的是不同时候的注意力。当场写，这一场立刻能用刚记下的东西，但写笔记的那几步不在打游戏、不在答题。Dreaming 把整理挪到没人交互的空档，主任务不被打断；代价是这一场结束时，整理结果可能还没写好，要等下一场。原文把「何时写记忆、如何保持不过期」列为开放问题：不可能对全部记忆持续全量核对，所以整理要对准**会变的信息**，并按访问频率调节奏。

### 4.2 四层外存

记忆被画成从下到上的四层：

| 层 | 是什么 | 谁读、何时读 | 类比 |
|---|---|---|---|
| **transcripts（会话日志）** | 可搜索的事件记录 | 需要时搜；dreaming 时当对照 | 原始单据，不是报表 |
| **memory notes（记忆笔记）** | Claude 写下的显著观察 | 下一场按需读 | 便利贴 |
| **representations（表征）** | wiki 这类有链接的主题页 | 按主题逛，而不是扫全部笔记 | 有目录的手册 |
| **injected context（注入上下文）** | 每场一上来就塞进窗口的那一小截 | 不搜也会看见 | 工位上那张不能太长的看板 |

文中明确排除的三件事，避免把「记忆」说成万能词：

- **权重**：训练时定下的参数，用户 session 改不了。
- **In-context learning**：这一场对话里临时学会的，窗口一换就没。
- **Compaction**：同一窗口里用摘要替换旧轮次，好继续干，不负责跨 session。

### 4.3 记忆是对「未来会需要什么」的预测

写下一句规则，等于赌：**以后还会碰到同类事，而且那时愿意不复查就信这句。** 把一条已核实的事实写进记忆，是在预测未来 session 会靠它，而不是再去对一遍源。

这把「该不该写」从情感（这件事有意思）改成赌注（这件事以后还值钱）。赌错了有两种烂法：写了过期的地图，Agent 会按错图走路；没写查不回来的策略，下一场得重新发现。

**Salience（显著性）** 是当场做的判断：这一刻什么值得标、值得写。人脑用化学信号给经验打标，打过标的在离线期被重放得更多。Agent 没有未来的全景，只能用当前 session 做这个判断——所以它必然会错。Dreaming 的用处之一，就是事后用日志把这场赌注对一遍。

### 4.4 学得会的记忆，是一条「错 → 假说 → 测 → 规则」的回路

CL-Bench 1.0 的数据库题：每题一场新 session，唯一跨场的是一个持久 **memory directory（记忆目录）**。答完后告诉它正确答案，看它会不会写下对以后有用的东西。这是当场写笔记那一层的评测。

各代模型停在回路的不同节：

| 模型 | 记忆实际在干什么 | 无记忆 → 有记忆（文中均值） |
|---|---|---|
| Sonnet 4.6 | 散落文件，一堆**没测过的猜测** | 0.330 → 0.364，几乎没涨 |
| Opus 4.7 | 收成一份参考，开始标「已核 / 未核」 | 0.383 → 0.700 |
| Sonnet 5 | 评分器确认后才标 confirmed，答错就写更正 | 0.306 → 0.610 |
| Opus 5 | **第一次把回路关上**：规则 + 何以知为真 + 旧题答案 + 陷阱警告 | 0.564 → 0.828 |
| Sonnet 5.5 / Opus 5.5 | 同样关回路，有记忆后和 Opus 5 差不多 | 约 0.64/0.66 → 约 0.83 |

**关闭回路**不是「文件变多」。完整的一圈是：答错 → 记下这次失败 → 提出几种可能的原因 → 去测这些原因 → 把测过的写成下次怎么答，并且写明「我怎么知道这是真的」。Sonnet 4.6 停在「提出原因」、没去测；Opus 5 才把测过的规则、证据和陷阱写进同一份记忆，下一场开场就能直接用。

**怎么指路：** 告诉它记忆是干什么的，不要规定怎么用。CL-Bench 上只说「有一个记忆文件夹」，Opus 4.7 / Opus 5 就够用。加死规则反而伤强模型——「只记失败」让 Opus 5 的记忆增益掉 **0.234**、Opus 4.7 掉 **0.150**。弱模型才需要手把手：让 Sonnet 4.6 答前先读记忆、并显式去测假说，分数从 0.330 到 **0.641**，几乎翻倍。Sonnet 5 不用催，10 次里 9 次会先读记忆；Sonnet 4.6 不到一半。

前沿 Claude 的默认策略被收成一句：人要求记、或明显值得记时再写，显著性判断交给模型。

### 4.5 显著性判断：只存查不回来的东西

Pokémon Red 被当成「它觉得什么值得写」的显微镜。各给一个可读写的记忆文件夹，对比大约 10,000 步时的目录。

| | Sonnet 3.7 | Fable 5 |
|---|---|---|
| 规模 | 413 个文件 / 225 个文件夹 / 约 97.8 万字符 | 9 个文件 + `global.md` / 约 4.3 万字符 |
| 内容 | 每场战斗、每件物品、每个 NPC 一份档案 | 当前目标、道馆计划、自己的记忆规则；地点导航；测过的玩法 |
| 进度 | 1 枚徽章 | 4 枚徽章 |

问题不是「记性好」，是游戏状态一直在变。钱、坐标每回合都能从屏幕读到，存下来立刻过期，下一场还要花时间在档案里翻。约第 10,000 步，Sonnet 3.7 开了第四套「master」记忆，随后 17 步里新建 6 个文件、删 9 个，**对游戏零操作**。

Fable 5 把记忆用在游戏**不会写在屏幕上**的东西：策略、计划、测过的规则。例如连续 7 个精灵球抓不住一条最容易抓的 Magikarp 之后，它写下：若 3 个球以上连续失败，就在菜单步骤之间插入额外 wait——刚这么做就抓到了。这种规则不写就消失，也读不回屏幕。`global.md` 当看板：当前目标、预写的道馆计划、记忆自己的用法。Opus 5.5 同样维持一小撮目标/下一步笔记，边打边改，通关了。

这和《Building always-on agents》里「记忆只存查不回来的东西，能再查的只留指针」是同一条工程约束，这里用徽章数把它测出来了。

### 4.6 Dreaming 在原文里的四件事

后半篇把 dreaming 拆成四种贡献，对应图 1 里从日志往上的几支箭头。

**（1）对照日志改错笔记。** 当场写的笔记从一开始就可能错，或环境变了之后漂掉；下一场会读它、信它。Dreaming 把笔记拿去对原始日志。Mt. Moon 是例子：洞口在西、出口在东，入口附近有一条单向悬崖，掉下去就回到来时的路上。Claude 把宝可梦中心的位置写反了（记成东侧），出中心时宣布「月见山已经在身后」，笔记改成 `Mt Moon DONE`。导航工具看不见那一跳，掉下去之后它解释成「我往西走过头了」，更加确信自己一直在正确的一侧。

对这份错文件夹跑一次 dreaming：对照 transcript 抓住错误并改写。带改正笔记的 run 在约 1,935 步到达华蓝市。未改正的 run 掉下悬崖三次，第三次它写「我不要再循环了」；自动回复让它继续，一路退回月见山前的尼比市，run 结束时没到华蓝。无记忆的 run 同样过不了山。**错的记忆比没有记忆更糟**——它会把 Agent 锁进一张错地图。

原文把 transcript 写成对照记忆的依据：笔记是当场的预测，日志是已经发生过的过程。能改对，是因为日志里有走下悬崖、回到来路这件事。

**（2）建新表征，尤其是 wiki。** **Wiki** 在文中指 Claude 自己写、自己维护的一组主题页，页与页有链接，当一张能逛的知识地图，而不是一堆孤立 md。出处是 Karpathy 那套「LLM 维护的 markdown wiki」想法。Stainless 被收购公司的内部语料：约 **35 万文件 / 4.2 亿 token**，25 道题。Opus 5 用 dreaming 连续 128 场去逛文件、写/改链接页、合并重复、拿源核对主张，靠一份共享日志衔接。

| 条件 | 结果 |
|---|---|
| 只有 wiki，整理从 2 场 → 128 场 | 评分标准 13% → **48%**（页 103→222，链接 766→12,893） |
| 只有搜索 | 约 **53%**，不随整理轮次涨 |
| wiki + 搜索 | 54% → **61%**，每题大约少 2 万 token |

早期 wiki 像新员工能答的范围；多整理几轮才像老员工的知识地图。单独用 wiki 始终没超过「只搜索」（48% vs 53%）。所以 wiki 的价值不在替代搜索，而在搜索做不好的那类题。

原文用并购 24 问和 Harvey LAB 对照（图 11），分界线是：**答案是不是已经作为一段连续文字写在某一份文件里**。

- **搜索就够：** 评分标准能在单份文件里用关键词捞到。LAB 有一组任务，多数标准落在交易概述备忘录这一份上，wiki 相对搜索没有明显增益。
- **wiki 有增益：** 零件散在多份文件里，捞齐之后还要再做一步——把两个数字加起来，或拿两段条款对照着判断。并购 24 问里，一半以上的标准要连着两份以上文件，其中 9 条还要判断或算术；在这些条目上 wiki 87%，只搜索 73%。

「判断或算术」不是 wiki 让模型更会做数学、更会做法律判断。能力没变。变的是**加数和对照物有没有预先被放到一起**。例如「两份协议的分手费加总是多少」：搜索可能命中其中一份协议里的那个数，另一份没捞到，加法缺一个加数。Wiki 若已按主题把各协议的条款链到相邻页上，两个数都在手边。又例如「收购协议里的重大不利变化条款，和 8-K 披露是否打架」：这不是某份文件里的一句现成话，必须两段并排看。搜索给的是互不相干的命中；wiki 给的是带链接的主题页。

还有一次 wiki 长到比语料还大（10 份文件 115 KB → 68 页 203 KB，**1.77 倍**），像博尔赫斯《论科学的精确》里和帝国一样大的地图：几乎原文复印，没有合并、没有省略，下一场读 wiki 并不比读原文省事。

**（3）把笔记提升到注入层。** Dreaming 可以把少量内容放到每场一上来就装进上下文的那一层，Agent 不必先去搜，甚至不必知道有东西可搜。必须很小心：这段文字占用上下文 token；写错了会进**每一场**；装进去也不保证照做——Claude Code 文档写过，指令文件越长，遵守率越低。所以顶层必须小。Claude Code 的 auto memory 只装 `MEMORY.md` 的前 **200 行或 25 KB**，这段当目录：告诉它自己知道什么、其余去哪找。这一层的主要工作，常常是把细节**从必装的那一截里拿出去**，只留链接。

**（4）按目标长记忆，并补单场看不见的缝。** 整理时的指令决定「什么算重要」。Claude Duet 这类助手，记忆要围着这个人组织，而不是围着语料目录。LAB 收购任务里，评分看合同条款是否写对。没说怎么用 wiki 时，多个 agent 同时写同一张 `provisions.md`，互相覆盖，57 条里只活下来 **41 条（72%）**。用「对着失败改指令、再跑一轮整理」的回路之后：一份合同一页、一个 agent 写、条款**逐字引用**不进共享摘要表，**57/57**。第二轮还会修单场留下的缝：九条链到不存在的 `escrow-agreement`，改指到已有的 `buyer-form-escrow-agreement`，并补上 index 等三页。

## 5. 观点对应的论据

- **记忆 ̸ 权重 / ICL / compaction：** 文首定义，指向 in-context learning 文和 compaction 文档。
- **Dreaming：** 文中定义为对日志做离线整理（改错、写笔记、建表征、提升注入层）；谱系指向 Letta/Berkeley sleep-time compute（arXiv 2504.13171）和 Google SLEEP（权重向）。平台实现见 [Dreams](https://platform.claude.com/docs/en/managed-agents/dreams)。
- **学习回路：** CL-Bench 1.0 数据库题 + Managed Agents 持久目录；图 3 跨模型；「只记失败」伤强模型，读+测假说救弱模型（图 5）。
- **显著性：** Pokémon，Sonnet 3.7 vs Fable 5 各一轮约 1 万步；Opus 5.5 通关。样本量是「各一轮」，不是大 N。
- **错记忆有害：** Mt. Moon 对照实验，dreaming 改正 vs 生笔记 vs 无记忆；改正组 ~1935 步到华蓝。
- **wiki：** Stainless 35 万文件 / 25 题 / 128 场；Harvey LAB + 并购问答。答案散在多份文件、捞齐后还要加总或对照时 wiki 有增益；答案已在单份文件里可搜到时无；有一次 wiki 比原文还长。
- **并发写坏记忆：** 共享条款表 41/57 → 每合同一页逐字引 57/57。
- **注入层要小：** Claude Code `MEMORY.md` 200 行 / 25 KB。

## 6. 我的评价和启发

**这是一篇诚实的分层实验文，不是记忆产品说明书。** 它愿意写失败：wiki 大过原文、共享页互相覆盖、错笔记把 Claude 锁在月见山前、弱模型有文件夹也不读。数字全是内部评测，Pokémon 还是单次 run，引用时当「机制演示」而不是「Fable 一定四倍于 3.7」。128 场整理在 4.2 亿 token 语料上花了多少算力，文中没给——这正是生产里 wiki 打不打得过纯搜索的那道题。

**认同的部分。**

- 把记忆定义成**对未来需求的预测**，比「把重要的事存下来」可操作：写之前问「以后不复查也敢用吗」。
- 四层分工清楚。日志当真值、笔记当赌注、wiki 当地图、注入层当不能太长的看板。Dreaming 在层与层之间搬运，不是第五种存储。
- 「只存查不回来的」被 Pokémon 写死了。屏幕上每回合能读的状态，写进 md 只会过期并抢注意力。
- 强模型给目标、弱模型给步骤。给 Opus 5 下「只记失败」是在替它做显著性判断，而它比你的规则更会判断。
- 错记忆有害，所以整理必须能对照 transcript。这和验证工程同构：笔记是 claim，日志是 proof。没有离线核对，当场写下的规则会把第一次的错冻成制度。

**不认同或需要改写的部分。**

1. **生物学类比只能当脚手架。** 海马体/新皮层映射到「当场写 / 空闲时整理」好懂，但人脑巩固会改回路；本文明确不改权重。别从这篇推出「Claude 在权重上持续学习」。HN 上有人指出这是在用 markdown 绕开持续学习——方向批评成立，只是批的不是这篇给自己划的范围。
2. **wiki 的增益被说得比表上大。** 搜索已经 53%，wiki+搜索到 61%，8 个点；纯 wiki 48% 还低于纯搜索。值得养 wiki 的条件是：答案不是某份文件里的一段现成文字，必须先从多份文件凑齐零件，再加总或对照。零件本来就在一份备忘录里的任务，建 wiki 是多抄一遍原文。
3. **对照日志能改对，前提是日志里有环境事实。** Mt. Moon 能改对，是因为过程里发生了走下悬崖。若日志里主要是模型自己的叙述（「月见山已经在身后」），离线整理仍可能把错声明再巩固一遍。Dreaming 不能替代环境真值，它只能拿已有过程去打笔记。
4. **「告诉它干什么、别告诉它怎么干」有适用范围。** 合同条款那种必须逐字保真的任务，放任摘要+多 agent 写同一页会丢事实。目标要具体到「什么不许丢」，手段可以不规定——但「什么算成功」必须能过/能挂，否则整理会优化成一份好看的空百科。
5. **注入层的遵守率问题被点到却没测。** 装进窗口 ≠ 照做。200 行上限是工程直觉，文中没有「索引变长之后规则被忽略」的曲线。

**可执行的启发。**

- 给 Agent 一个跨 session 的目录之前，先写一句：记忆用来存**以后还要用、且不能从环境再读到**的东西。钱、坐标、build 状态不进笔记。
- 笔记格式向 Opus 5 对齐：规则、何以知为真、反例/陷阱。没测过的假说标 unconfirmed，禁止和下一条已核规则平级。
- 把 transcript 当记忆的测试集。定期跑一次 dreaming：抽一批笔记去对日志；对不上的改或删。错笔记不删，就会在每一场被当成地图。
- 答案要靠多份文件凑齐再加总或对照时，再养 wiki；能在一份文件里 grep 到现成句子的任务不要养。wiki 开始比源文件还长，就剪，不要再追加页。
- 多 agent 写记忆：一份事实一个作者，共享页只放索引。合同、数字、条款逐字引用，不要进「摘要表」。
- 注入层当 `MEMORY.md` 的头 200 行：当前目标、去哪找、几条硬规则。细节下沉，留链接。
- 弱模型（不读记忆、不测假说）用提示词补回路；强模型只给「记忆是干什么的」。用「只记失败」这种死规则之前，先看它会不会把增益吃掉。

## 7. 延伸阅读

近三个月、工程/研究（不做产品介绍）：

- [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)（William Hu，约 2026-11-13）：常开的五块积木里，「记忆」那一块在本文被拆开。本文提供「只存查不回来的」的评测版。
- Google Research，[The SLEEP framework](https://research.google/blog/the-sleep-framework-a-new-way-for-llms-to-retain-knowledge-in-continual-learning/)（HN 约 2026-10-28）：同一套睡眠隐喻，落在**权重巩固**，和本文的外存 dreaming 对照着读。
- 解读 [distort《Verification Engineering》](https://thinkingbeing.github.io/mywiki/ai-agent/harness/verification/evals/2026/11/12/verification-engineering-analysis.html)：dreaming 拿 transcript 打笔记，就是「声明 vs 证据」。错的 `Mt Moon DONE` 是 Level 0 的 Done。
- Karpathy，[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)（文中 wiki 层的直接出处；2026-04，略早于三个月，但是本文表征层的原型）。

文中直接咬合、或作为实现手册：

- [Dreams](https://platform.claude.com/docs/en/managed-agents/dreams)、Cookbook：[Dreaming with a dynamic workflow](https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow)
- Lin et al.，[Sleep-time Compute](https://arxiv.org/abs/2504.13171)（Letta / Berkeley，2025-04）
- [Claude Code memory](https://code.claude.com/docs/en/memory)：`MEMORY.md` 200 行 / 25 KB 注入上限
- [knowledge wikis cookbook](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki)
- [Continual Learning Bench](https://continual-learning-bench.com/news/cl-bench-1-0/)、[Harvey LAB](https://github.com/harveyai/harvey-labs)
