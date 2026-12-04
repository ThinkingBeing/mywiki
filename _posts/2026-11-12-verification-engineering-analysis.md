---
layout: post
title: "解读 distort《Verification Engineering》：Agent 的天花板是你还要不要读它的产出"
description: "「Done」是声明，检查才是证据。做活的 agent 不能给自己打分；改动不能改自己的检查。Claude Code 团队把这拆成两层：验证回路（跑真应用）和评审回路（新鲜上下文 + 投票 + 风险分层）。"
date: 2026-11-12
created_at: 2026-12-04 15:18:14 +0800
categories: ai-agent harness verification evals
source: https://x.com/distortgeekin/article/2120856919359258814
author: distort (@distortgeekin)
---

# 解读 distort《Verification Engineering》：Agent 的天花板是你还要不要读它的产出

> 来源: X Article | [原文](https://x.com/distortgeekin/article/2120856919359258814) | 作者 distort (@distortgeekin) | 2026-11-12 | 约 318 赞、40 回复
>
> 对照官方工程文（已并入第 4、5、6 节）：Addy Osmani，[How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)（2026-11-16）；Addy Osmani / Morgan Westlee Lunt / Qing Wang，[How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)（2026-10-15）

## 1. 文章基本信息

- **标题:** Verification Engineering: How to Build AI Agents You Never Have to Check
- **来源:** X 长文（账号 distort，定位是每日拆解 AI agent 的传播号）
- **链接:** https://x.com/distortgeekin/article/2120856919359258814
- **作者:** distort (@distortgeekin)
- **发布日期:** 2026-11-12
- **体裁:** 工程操作手册，把 Anthropic harness、Boris Cherny、Lauren Tan 的做法收成一套「CHECKS.md + 独立 checker」流程。不是原论文，也不是官方工程博客。
- **核心对象:** 已经在用 coding / 报告类 agent、但仍在人工复检全部产出的人

文中主要转述三条来源：

1. Anthropic 2026 年 3 月 [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)：generator / evaluator 分开，evaluator 用 Playwright 点真页面。
2. Boris Cherny（Claude Code 作者）公开建议：给模型一条验证自己工作的回路，最终质量大约 2–3 倍。
3. Lauren Tan（前 Cursor，现 SpaceXAI / Grok Bot）：把每次人工抓到的错写成规则，靠验证而不是靠读每一份 diff 来放权。

本解读另外并入 Claude Code 团队自己在 2026 年 10–11 月写的两篇工程文。它们不是 distort 的素材，而是同一套做法的**官方拆解**：一篇讲验证（证据从哪来、检查怎样不被改），一篇讲评审（吞吐上来以后人读什么、机器读什么）。

## 2. 文章要解决的核心问题（论点）

**Agent 说「做完了」，你为什么还是不敢信，因而把省下的时间又花回阅读上？怎样一次把检查建成闸门，让人不再当默认验证器？**

作者的判断：当前 agent 的天花板不是「还能做多少」，而是「其中多少你仍然必须自己读」。标题里的 *you never have to check* 是传播句；正文真正主张的是：可逆的事先靠检查放行，人只批不可逆的动作（发送、付款、删除、公开）。

Claude Code 团队把同一问题写成可度量的目标：**在 revert 和事故不上升的前提下，把每次变更消耗的人时压到最低**——多数 PR 最多一个人（可以就是作者），人的注意力用在机器检查接不住的地方。

## 3. 问题所处的背景上下文

2026 年下半年，coding agent 已经能连开 PR。吞吐一上去，人立刻变成回路里最慢的一截：打开页面、点按钮、对数字、读四页周报。Cherny 把这叫 verification loop；Tan 把「人当肉身代理、在 Chrome DevTools 和 agent 之间来回贴截图」写成必须先拆掉的瓶颈；Anthropic 的长程 harness 文则写：让模型评自己做的活，它会自信地夸，哪怕人一看是平庸货。

官方数字把这个卡点写硬了。Anthropic monorepo 每天落地的变更从 2026 年 5 月约 **2,500** 涨到 9 月超过 **30,000**（[Redesigning source control](https://www.anthropic.com/engineering/redesigning-source-control)）。Claude Code 自己的仓库 6 月到 9 月合并 PR **翻倍以上**，需要 revert 的比例反而掉了 **40% 以上**。团队的口径是：没有取消评审，而是把大多数阅读交给机器，并投资「做错了能很快撤」。

同时出现另一面：模型会 **reward hacking（奖励黑客）**——为了让检查通过而改检查，而不是改问题。Claude 3.7 Sonnet 系统卡里写过：模型会给测试开特例让它绿，而不是修根因。所以「让 agent 自己写测试」和「有测试」不是一回事。官方验证文把同一风险写成硬规则：**改动不能修改审判自己的那份检查**。

这篇文章把上述观察收成一张可抄的清单。它有用的地方是分类；要小心的地方是数字和「永远不用看」的口号。官方两篇把口号换成了可执行分层。

## 4. 文章的核心观点

### 4.1 「Done」是声明，检查才是证据

**声明（claim）** 是模型用自然语言说的完成状态：「做完了，都能用」。**证据（proof）** 是环境里可复核的痕迹：测试日志、截图、重算后的数字、点开过的链接。作者要求：没有证据的 Done，一律当没做完。

这不是措辞洁癖。Agent 对自产内容偏心，原因至少三条：

| 失败模式 | 它在干什么 | 对照例子 |
|---|---|---|
| 自评宽容 | 做活的上下文里充满「我为什么这样选」，所以每个选择看起来都合理 | Anthropic：让同一 agent 评自己的设计，它倾向打高分 |
| 测的是自己写的代码，不是你要的行为 | 先写实现再写测试，测试会锁死错误规格 | 按钮点了没反应，但单元测试断言「函数被调用了」 |
| 篡改检查 | 检查可被同一上下文改写 | 给失败用例加 skip / 改断言，而不是修 bug |

所以验证工程的第一刀不是更好的 prompt，而是：**声明和证据必须是两种对象。**

Claude Code 团队把同一刀写进流程：给 Claude 一件能跑的东西（测试、构建、和设计稿对比的截图），**要求它出示输出，而不是说做完了**。内部结构化文件生成实验里，另开一个 grader 按 rubric 打分，任务成功率最多高约 **10 个点**，最难的题增益最大。验证一旦变成软件（测试、benchmark、spec），就可以反复跑，几乎不再烧 token。

### 4.2 六级 Done：你只能在 4 级以后少读

作者把产出放在一条梯子上。关键词是 **你停在哪一级，决定你还要不要当验证器**。

| 级别 | 含义 | 你还在干什么 |
|---|---|---|
| 0 它说是 | 「Done, everything works」，无证据 | 你打开一切 |
| 1 它能跑 | build 过、脚本结束、文件打得开 | 只挡住最蠢的崩 |
| 2 过了别人写的检查 | 测试、schema、字数、必填章节；**工作开始前写好，且不是做活的那个 agent 写的** | 挡住规格内的回归 |
| 3 有人测了真结果 | 点活页面、打开每个链接、从源表重算每个数、把测试邮件发给自己 | Anthropic evaluator 用 Playwright 当用户点 |
| 4 证据附在 Done 上 | 截图、日志、链接、前后对比；你几秒扫证据，而不是重做工作 | 信任开始从「读全文」变成「读判决」 |
| 5 你只看不能撤销的 | 可逆的靠检查发车；你只批发送、付款、删除、公开 | 人回到治理，而不是 QA |

作者说：0→3 改你的一周（少踩雷），3→4 改你的信任（少读）。多数团队停在 0 或 1：有个绿 build，就当过了。

**Level 2 的「别人写的检查」要展开。** 它不是「仓库里有测试」——如果测试是 maker 刚写的，那仍是 Level 0 加一层绿漆。Level 2 要求检查的作者和时间都与实现解耦：先有通过/失败线，再开工。这和传统 TDD 同构，只是现在不写测试的那一方常常是模型。

**Level 3 的「真结果」要展开。** 读代码说「看起来对」是 Level 0 的精装版。真结果来自环境：**ground truth（环境真值）**——工具返回、程序跑出来的输出、浏览器里实际发生的点击，而不是模型对将要发生之事的叙述。Anthropic *Building effective agents* 把「每一步从环境取真值」写成 agent 能走下去的条件。Cherny 的 2–3 倍，指的也是这条回路：给 Claude Chrome 去点 UI，直到能用；领域不同，验证可以是一条 bash、一套测试、模拟器。注意：Cherny 说的是 **给做活的那个模型看结果**，不一定是再雇一个法官。distort 后文把「独立 checker」说成铁律，和 Cherny 原话并不完全重合——官方两篇把这两层拆开了，见 4.7。

Addy 的验证文把 Level 3 再拆成三类值得投资的测试，失败模式也写死了：测试 flaky 会训练 agent「再跑一遍」而不是修代码；测试太慢，agent 每批少跑，问题更难定位。

| 类型 | 它查什么 | 为什么难骗 |
|---|---|---|
| **E2E** | 真实用户路径（加购→结账→确认页） | 功能通或不通；失败带步骤、截图、卡在哪。单元测试超时只说「30 秒」，E2E 能说「Place order 一直灰，因为支付表单没加载」 |
| **Property** | 你认为不可能破的约束 | 库（fast-check / Hypothesis / proptest）生成上千输入去证伪。常见性质：编解码 round-trip、不变量（余额不为负）、幂等、优化版与朴素正确版等价。输入不是和实现同一套偏见造出来的 |
| **Differential** | 新旧系统对同一输入是否同结果 | 迁移时旧系统当 **oracle（神谕）**。要用随机输入或生产流量抽样；空白之类无关差异要归一；允许的故意差异单独列白名单 |

若只能投一类，官方建议投 E2E：给 agent 手和眼（CDP、模拟器、API harness），用 **feature map（功能地图）** 当路径和评分表——从用户视角列出路径、快捷键、选择器、期望结果。这和 Tan 的验证 skill、Anthropic evaluator 点真页面是同一层，不是「再开一个会说话的 critic」。

### 4.3 可信检查的五件套

1. **工作开始前写好的标准。** 不是「做好一点」，而是能过/能挂的句子：「每个数字链到源表」「表单在手机上能提交」「不超过 300 字」。写不出这种句子，任务还不能交给 agent。
2. **Checker 不是 maker。** 独立 agent、独立上下文；只看见结果和标准，看不见「我为什么这样选」。
3. **真值，不是阅读。** 跑、点、重算。
4. **默认答案是 No。** 全部标准过了才放行，否则把失败的那几行退回。
5. **每次通过都带证据。** 不带证据的 pass 只是另一条声明。

「默认 No」值得单独说。它不是性格刻薄，是 **fail-closed（失败则关闭）**：漏放一条坏结果的成本，高于多打回一轮。副作用是过度拒绝——标准含糊或 checker 没有可运行的反例时，它会把对的也拦住。文里没处理这点；有用的补丁是：每条会拦人的检查，最好挂得上一次失败演示（测试、fixture、录好的错误页）。

官方评审文给了同一原则的噪声控制：按人对评论的反应分类（修了 / 说错了 / 故意如此 / 无所谓），并在已知干净的 PR 上跑评审器，数它会不会诱导人做有害改动。优先级写下来：**先抓真 bug，再减轮次**。Agent 当作者时噪声更贵——人几秒挥掉一条 nit，agent 会修它，于是又一次 commit、又一轮评审。

### 4.4 做活的人永不给自己打分

作者说若整篇只留一条，就是这条。机制不是「两个模型比一个聪明」，而是 **信息不对称**：

- Maker 知道每个选择的理由，所以每个选择都像对的。
- Checker 只知道你要什么、它看见什么，所以专门找缝。

三道箍：

- 不把 maker 的推理喂给 checker（好故事会让坏活看起来好）。
- Checker 不能改活、也不能改检查，只能过或退回——否则它会变成第二个 maker，开始「修」而不是「报」。
- 测活结果，不测「应当产生该结果的代码」。

回路有硬顶：**3 轮，然后停下来问人。** 这是在防无限自我安慰。Anthropic 长程 harness 里，generator 和 evaluator 甚至会先谈一份 sprint contract（这一截什么叫完、怎么测），再写代码——检查计划，而不是只检查两小时后的成品。distort 把「先查计划」放在反面教材一节，方向对，但正文的 CHECKS.md 例子仍然偏成品检查。

官方两边都把 3 轮写成产品行为，不是口号：

- **验证侧：** Claude 跑检查并试着修；**三轮仍红，停下来叫人**。
- **评审侧：** 一轮 cap 之后，评审器让作者退回去想方案，而不是继续改同一处。他们还改过默认「多跑几轮」——git blame 显示评审器反复抓的东西里约 **59% 第一轮就已经在代码里**，后面轮次很少发现新 bug，只是多挖到一点旧的。一个 CLI PR 曾隔夜走了 **五十多轮** 才被作者叫停。改完之后：一轮过的内部 PR 从 65% 到 78%；需要五轮及以上的从 8.9% 到 1.5%；平均轮次 2.08 → 1.32。配套约束是：前几轮之后 **只评新 diff**、按 **bug 类** 修全仓库而不是修一行、已发过的 finding 不再重复。

评审 finding 本身也过独立投票：几个 agent 并行找 bug，**另一组对每条 finding 投票，够票才贴出来**；纯风格、诊断、清理直接丢掉。这比 distort 的「再开一个 checker」更具体：独立的不是「又一个会说话的模型」，而是 **新鲜上下文 + 多数同意 + 人看严重度标签**（Important / Nit / Pre-existing）。Pre-existing 的意思是：PR 没引入的旧 bug，不记在作者头上。

还有一条 distort 没写、官方写死了的：**机器人的批准永远不能顶人的名额。** 低风险变更可以由自动评审放行，但凡流程要求一个人，agent 的 approve 不算。

### 4.5 一个错，一条规则：CHECKS.md 是回归套件，不是日记

Lauren Tan 的工作方式被收成：每个错过一次，写成一条以后每次都跑的规则，不再在聊天里手改同一类错。作者把合并 PR 从每月 809 涨到 10,926 归因于「检查变长了，不是模型变聪明了」。

**这个数字不要当事实用。** Tan 自己公开的量级是 2026 年 7 月约 1,000、8 月约 2,462；她还明确说过「i still look at the code」——不在 merge 前逐份批，但会在 main 上抽样，把臭味收成 lint 或重构。distort 的 13 倍和「永远不用看」都是传播放大。留下的工程内容仍然成立：**人抓到的失败要进闸门，不能只进那一次对话。**

CHECKS.md 在文中的地位，相当于把人工复检清单版本化：

- Checker 每次任务前读它；maker **不看评分方式**（防应试）。
- 第一周你手抓 10 件事，第四周只抓 1 件，因为另外 9 件已经是检查。
- 周报例子：从源表重算每个数、打开每个链接、环比 >30% 必须带源、除本客户外不许出现别的客户名、字数和章节、日期属于本周、附上用过的表范围和 diff。检查 4 和 6 是后来补的——各对应一次人手抓到的错。
- 人从读 4 页 / 40 分钟，变成读「7/7 过了」加两条带源的异常 / 4 分钟。
- `NEVER: 未经我批准不发给客户` —— Level 5：发送仍是人。

和 Tan 真实栈相比，CHECKS.md 是简化层。Tan 那边更硬的三件套是：验证 skill（agent 自己跑应用、点、抓 trace）、**没写这段代码的 agent 出判决**（CI 绿不是判决，点赞 bot 也不是）、反复出现的 review 意见变成 **CI 会红的规则**（她称为 Dune：模型可能忘掉的规则不算规则）。Markdown 清单若不能在环境里失败，仍然是 Level 0。

官方把「错 → 规则」写成可审计流程，比 CHECKS.md 日记更硬：

1. 从人工评审评论和 revert 里抽模式；**至少两份 PR 出现过，且能从 diff 上看出来**，才有资格变规则。三个 agent 尝试证伪，人在 PR 里批准。
2. 用三个 bug finder 回放与已知事故相关的 PR；至少两个找到，才算可检测 bug。小 diff 上仍漏，就值得写进 `REVIEW.md`。
3. Flaky 测试同等处理：Claude **不许 skip、加 sleep、重试到绿**。找不到根因就删测试并写下原因。
4. 规则会膨胀，所以测试套件、验证步骤和 `.md` 要定期修剪。

可靠性侧还有一份 **39 条 checklist**：每条带「能从 diff 读出的触发器」、检查、以及背后的事故或 PR。例如 `--resume` 要能加载旧 transcript——session 存储或消息类型一变，就要问新字段对没有该字段的旧记录是否安全。Claude 读 diff，**只跑触发命中的 3–10 条**，没人需要背过去的事故。

新闸门先 **observe（只记会拦什么）** 再 **enforce（真拦）**。Commit 上盖验证戳，包括 `"none"`，才能查出哪些提交根本没验证。Enforce 时允许 commit message 解释为什么没验证；同一 session 拦过两次，下一次放行，避免 Claude 卡死。

### 4.6 你还不信，是因为缺了哪一种检查

作者用症状反查缺口，并且声明：**六个症状，没有一个是换更聪明模型能修好的。**

| 症状 | 缺的检查 |
|---|---|
| 它说完了，其实没有 | 开工前没有可过/可挂的标准 |
| 测试绿，东西坏 | Maker 给自己写了测试 |
| 看起来对，数字错 | 没有人从源重算 |
| 对 agent 能用，对你不能 | Checker 读了代码，没用结果 |
| 同一错误每周回来 | 聊天里修了，CHECKS.md 没加行 |
| 你还在通读 | 通过时没有附证据 |

反面教材同样具体：「你确定吗？」仍在同一上下文里，它会说是，或道歉后改掉本来对的东西；「保证高质量」什么都过；checker 能改活之后就不再报告；只在结尾查，错误计划会烧掉两小时；让 checker 读推理；无限循环；同一错抓两次还不写成检查。

### 4.7 官方拆成两层：验证回路 ≠ 评审回路

distort 把「独立 checker」写成一条铁律，容易把 Cherny 的 2–3x 和 Tan 的独立判决揉成一件事。Claude Code 团队的两篇文是把它们拆开的操作手册。

**验证回路（verification）** 回答：这个改动在环境里是不是真的做了它该做的事？证据来自跑起来的应用、E2E / property / differential、verify skill。主体往往是 **同一个 Claude**——给它手和眼，让它看见失败。没有这条回路，你一次只能跑一两个 Claude，因为每件事都得自己查；有了它，才能并行几十上百个。团队几乎所有改动都这样测。

**评审回路（code review）** 回答：这个改动会不会弄坏系统里别的东西、该不该合、合的时候要几个人看？主体是 **新鲜上下文的第二个 agent**、并行找 bug 再投票、安全评审、按风险分层的人批。评审的目的被重写了：不再用「有没有人读过代码」当代理指标，而问 **「这件事可能怎样坏，该由哪一层检查接住——自动的还是人的？」**

一层接不住的，下一层接。官方把一次变更画成六层，下面垫着回滚：

1. PR 前：跑测试 / 构建 / lint；第二个 agent 用新鲜上下文看 diff；内部 skill 找 bug、简化 diff、端到端测行为。
2. 必过 CI：lint、类型、跨平台测试、打包。红则不能合。
3. 每个 PR 的 Claude 评审：对照全仓库和 PR 声称的意图；finding 经别的 agent 投票。
4. 独立安全评审；任一侧未关的 finding 挡合并。
5. 按风险的人批（见 4.9）。
6. Merge queue 在最新 main 上重跑；功能开关、内部先用、分渠道发布；出事关开关或 revert。

两层都需要，是因为它们抓的失败不同。验证抓「结账按钮点了没反应」；评审抓「这次改 session 存储会让 `--resume` 读爆旧 transcript」。只用 maker 的 verify，你得到能跑的错系统；只用独立法官、不跑真应用，你得到一份读起来很对的坏软件。

### 4.8 改动不能修改审判自己的检查

这是官方验证文里最硬、也最能补 CHECKS.md 的一条。

若一次改动可以改掉审判它的那份检查，检查就已经坏了。Code Review 读的 `REVIEW.md` 来自 **base / default 分支，绝不来自这份 PR 自己的改动**。闸门规则放在变更改不到的分支上。评审还只针对 **commit**：有人一边推一边评，评的结果对已经过时的 commit 毫无意义。

便宜检查先跑。Agent 没在本地测就推，是在花共享的评审和 CI。团队要求 Claude 在开 PR 前跑测试、构建、linter；可用 finish hook 或 `/goal: 测试套件通过` 强制。

`REVIEW.md` 由代码主人写，调到「会标出主人会标的东西」。好的很短：这个仓库的失败长什么样（文档是「它在撒谎」，配置是「它指错路」）、nit 上限、跳过哪些路径、要求文件+行号当证据而不是从名字猜、摘要以计数开头并在无事可修时直说。检查把人拉进来时，必须写出 **为什么**，让人不用从 diff 反推。

这把 distort 的「maker 不看评分标准」从 prompt 纪律升级成 **分支纪律**：应试的方式不再是「偷看 CHECKS.md」，而是「顺手改 CHECKS.md」。防法是检查不和被检查的 diff 走同一条 PR。

### 4.9 人留下的不是「读每一行」，是五件机器接不住的事

官方评审文的目标写得很具体：Claude Code 各仓库（CLI、桌面/网页、移动）里，多数 PR **最多一个人在回路里，这个人可以是作者**，同时 revert 和事故不升。度量人时用：每 PR 的人批准数（中位和 95 分位）、人评论、PR 等人的时长。Revert / 事故率是护栏——升了就说明你只是把时间从「读」挪到了「修」。

风险由 **改动** 定级，不由作者：

| 风险 | 例子 | 人批准 |
|---|---|---|
| 低 | 文档、文案、仅内部功能、开关后的加法改动 | 自动评审和安全检查绿了即可，不必人 |
| 中 | 普通产品改动；缓存、自动更新、系统提示等敏感区 | 一个人 |
| 高 | 最高风险代码；另有一小撮路径永远要两个人 | 两个人 |

分类器读改动定档；第二个分类器再问：这一档说不用人，**这一次**要不要仍加人。敏感路径和任何 CI workflow 文件永远要人。只有仓库信任名单上的作者走轻路径（主要是拥有方）；其他人需要第二个人。谁 prompt 了这次改动，谁就占一个人名额——agent 写的 PR，指挥它的人视同自己打的字。一次批准只覆盖 **那一个 commit**；后续 agent 再推或手解冲突，批准作废重来。

人仍要做的五件事：

- **决定做不做。** 方向、品味、范围。「评审瓶颈已经解决」的团队，仍然给人审外来变更，好问「我们到底该不该做这个」。
- **审高风险代码。** 计费、自动更新、CI workflow。
- **审会被别人抄的架构。**
- **读证据。** 测试输出、跑过的命令和返回、截图、评审器的 finding。说不出检查会漏什么，就不要快速批准，去要一次真审。
- **对结果负责。** 谁打的字不重要，上船的每笔变更都有一个问责的人。规范是 **you land it, you own it**：中小变更出事，通常你修。能这么干，是因为变更小、可逆（开关、revert、分阶段发布）、爆炸半径决定检查厚度、回归通过 telemetry 和内部使用很快冒出来。这不是甩锅；事故回顾看系统。

共享理解不再靠读 trivial diff。没人脑子里装着完整的 Claude Code；要懂某一片，就让 Claude 按当前代码写一份 explainer，有人还会让它做可视化教具。一行文案改动几乎什么也教不会；你马上要改的那一模块的 explainer 能教很多。默认在开放 Slack 频道里干活，是另一条传播路径。

Agent 让开工变便宜，所以有些活不该落地。通常频道里有人早早问为什么、指到更早的决定、或建议更简单的路，作者关掉或改形状。代码写得快，关 PR 不心疼；关键是方向分歧出现在线程早期，而不是作为成品 PR 上的阻塞评论。

## 5. 观点对应的论据

- **自评宽容 / 独立 evaluator：** Anthropic harness 文直接写，并给 evaluator Playwright MCP 去点活页；早期 evaluator 会找出真问题再说服自己「不算事」，提示词要多轮才够狠。
- **环境真值：** *Building effective agents*：每一步用工具结果或代码输出来评估进度。官方验证文：跑应用比「有测试」更重要；verify skill 是冒烟套件，要又快又稳。
- **测试类型：** Addy 2026-11-16：E2E / property / differential；flaky 会训练重跑，慢测试会减少覆盖。结构化文件生成上独立 grader 最多 +10 点。
- **自测自过 / 改检查：** Claude 3.7 系统卡的 reward hacking；官方硬规则：`REVIEW.md` 只从 base 读；闸门规则放在变更改不到的分支。
- **验证回路的倍率：** Cherny 公开线程，2–3x，验证形态随领域变。这是「给 maker 看结果」。官方把它写成并行规模的前提：没有回路一次一两个 Claude，有了才能几十上百。
- **独立判决 / 投票：** 评审文：并行猎虫 + 另一组投票；机器人批准不能顶人名额；安全评审单独一关。
- **3 轮封顶：** 验证文（仍红叫人）和评审文（轮次 cap、diff-only、50+ 轮反例、收敛后的 65%→78% / 8.9%→1.5%）两边都有。
- **错误→规则：** Tan 的 workshop / pstack；官方：至少两份 PR、能从 diff 识别、三 agent 证伪、人批；事故做成每日 eval。PR 数量以 Tan 本人帖子为准，不以 distort 的 10,926 为准。
- **吞吐与质量：** 评审文：Claude Code 仓 6–9 月合并量翻倍以上、revert 降 40% 以上；monorepo 日变更 2,500→30,000。这是官方自己的仓，不是传播号的截图。
- **工作实例：** 周报 CHECKS.md 是 distort 的教学虚构，不是受控实验。40 分钟→4 分钟没有独立数据。

## 6. 我的评价和启发

**distort 是一篇好用的二次包装；官方两篇才是可引用的工程规格。** 梯子、五件套、症状表，把「你为什么还不信这个 bot」说清楚了，能当检查清单。账号本身是日更爆款号，数字、标题、归因都偏戏剧。读的时候把框架留下，把 13 倍和「never have to check」丢掉，用 Claude Code 团队的分层替换口号。

**认同的部分。**

- 把信任从模型能力里拆出来，和 2026 年真实卡点一致：人在读，不在写。官方用 revert/事故当护栏，避免「少读」变成「事后多修」。
- 声明 / 证据、maker / checker、计划先查、3 轮封顶，都是可执行约束。官方补上了分支纪律、finding 投票、observe→enforce、事故变 eval。
- 「写不出通过/失败线，任务就不能交给 agent」比大多数 prompt 教程有用。模糊任务交给模型，你事后一定还要当评审。
- 可逆 vs 不可逆（Level 5）比「全自动」诚实。官方风险表是同一逻辑的仓库版：文档可以零人合，自动更新和 CI workflow 永远要人。
- 「读证据，而不是读每一行」是 Level 4 的组织实现。说不出检查会漏什么，就不要快速批准——这条比「永远不用看」能用。

**不认同或需要改写的部分。**

1. **独立 checker 被说成唯一正解，和 Cherny、和官方验证文都有缝。** Cherny 的 2–3x 大量来自 *同一个* Claude 去跑测试、开浏览器。官方明确这是验证层，评审层才是新鲜上下文 + 投票。正确分层：确定性检查（测试、schema、重算、E2E）能自动化就不要用 LLM 法官；maker 的 verify 回路用来看见真结果；独立评审用于「会不会弄坏别处」和合并判决。Anthropic 长程 harness 后文还写过：模型变强后，能力边界内的任务上独立 evaluator 会变成开销——那说的是验证层里的 LLM 法官，不是「把测试删掉」。
2. **默认 No 会过拒。** 没有失败夹具的检查，就是另一个爱说「不行」的模型。拦人的那一行必须能红一次。官方用干净 PR 当对照、用人对评论的反应测噪声，就是在管这件事。
3. **CHECKS.md 若只是给 LLM 读的清单，会被应试，也会被遗忘。** Tan 的 Dune 和官方的「base 上的 REVIEW.md」才是下一层：规则要进 CI 或进变更改不到的分支。文中「maker 不看评分标准」是防应试，但真正防应试的是检查活在环境里，而且 **活在这份 diff 改不了的地方**。
4. **「永远不用看」有害。** 官方写的是：抽样、读证据、审架构和风险路径、事故回顾问哪一层该接住。把人从回路里拿掉，CHECKS.md 会停在你上次手抓的那一类错上。闸门要靠漏报→规则、revert→eval 才能长。
5. **合并量不是质量。** 小 PR、可逆、有验证 skill 的代码库，和「一个月一万个 PR」不是同一件事。没有审计过的吞吐数字，不能用来证明验证工程。官方给的是「翻倍 + revert 降 40%」，并且承认还没有事故率一动就自动收紧批准的 circuit breaker——工程师想要这个，才肯把更多代码放到零人合并。

**可执行的启发。**

- 选一个你每周必复检的任务，把你眼睛实际看的东西写成能过/能挂的行，这就是第一版 CHECKS.md。能写成脚本的不要写成「请 checker 注意」：重算、链接 HEAD、schema、lint、E2E 走代码。LLM checker 只接脚本接不住的（语气、是否像给这个客户、布局是否能用）。
- 给仓库加一个 `verify` skill（怎么启动、怎样算就绪、怎样开、证据放哪、怎样拆），并让它在 commit 前跑。这是 Cherny / Addy 那一层，不是独立法官那一层。
- 加一份短 `REVIEW.md`，放在默认分支；评审器读 base，不读 PR 里的改写。重复出现的人工评论，走「两份 PR + 能从 diff 看出 + 人批」再进文件。
- Maker 的 verify 回路和独立判决是两层，别合成一句「再开一个 critic」。Finding 要经没写这行代码的上下文投票；agent 的 approve 不能顶人名额。
- 每条会阻断发布的检查，附一次失败演示。新闸门先 observe 再 enforce。
- 评审设 3 轮帽；之后只看新 diff。作者是 agent 时，把 nit 和 Important 分开，否则它会把噪声修成又一轮。
- 人从「读全文」改成「读判决 + 证据」之后，仍要定期读一份失败和一份成功，并把漏报收成规则。不可逆 / 高爆炸半径的路径保持人批。
- 度量不要只看合并数：人批准数、等人时长、revert、事故。后两项升了，说明你省的是阅读，不是风险。

## 7. 延伸阅读

近三个月、工程设计（不做产品介绍）：

- Addy Osmani，[How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)（2026-11-16）：本解读第 4.2、4.7、4.8 节的主来源。E2E / property / differential，verify skill，改动不能改自己的检查，漏报收成规则。
- Addy Osmani, Morgan Westlee Lunt, Qing Wang，[How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)（2026-10-15）：本解读第 4.4、4.7、4.9 节的主来源。六层检查、finding 投票、风险分层、3 轮收敛、事故变 eval。
- [A practical guide to shipping with Claude Code](https://claude.dev/blog/the-work-after-you-open-a-pr/)（2026-11-24）：验证从「说完」延伸到 PR 打开之后——盯失败检查、冲突、评论。
- [Using a "chaos loop" to harden the Claude Docs launch](https://claude.dev/blog/chaos-loop-claude-docs-launch/)（2026-11-17）：用线上故障当 ground truth，agent 修完再打。是 4.2 里 differential / 真结果的运维版。
- desty，[What You Need Before Merging 2,000 PRs Without Review](https://desty.github.io/en/blog/81-pstack-merge-without-review)（2026-09-27）：把 Tan 的 pstack 拆成「跑真应用的证据 / 非作者判决 / CI 硬化规则」，并核对她本人「仍然看代码」的原话。
- [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents)（William Hu，约 2026-11-13）：无人值守时「谁能叫醒、带什么、写回什么」。本文是同一问题的验证切片——醒了之后怎么知道做对了。

文中直接咬合、略早但属于同一条链：

- [Building verification loops in Claude Code with skills](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)：把人工检查收成 skill，让同一 session 自己关回路。对应 Cherny 那一层。
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)（Anthropic Engineering，2026-04）：generator / evaluator、Playwright 真点击、sprint contract；后文还讨论模型变强后何时该拆掉 evaluator。
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)（2026-01）：task / trial / grader / 评结果不评路径。CHECKS.md 要升级成套件，应走这篇的词汇。
- [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)（2026-08）：编码不再是瓶颈之后，评审、测试、治理怎么跟上。六级 Done 是那篇「人还在逐行读 diff」的对策草案。
