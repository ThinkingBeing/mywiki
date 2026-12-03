---
layout: post
title: "解读 Anthropic《Building always-on agents》：常开是体验，不是进程醒着"
description: "Always-on 不是 24 小时烧 token，而是睡眠 + 短 run + 五块积木（收件箱、定时器、记忆、权限、发件箱）。记忆只存查不回来的东西；能再查的只留指针。"
date: 2026-11-13
created_at: 2026-12-03 08:01:39 +0800
categories: anthropic ai-agent harness
author: William Hu
source: claude.com
---

# 解读 Anthropic《Building always-on agents》：常开是体验，不是进程醒着

> 来源: Claude by Anthropic | [原文](https://claude.com/resources/articles/building-always-on-agents) | 作者 William Hu | 第三方报道发布于 2026-11-13（原文抽取未见明确日期）

## 1. 文章基本信息

- **标题:** Building always-on agents
- **来源:** Claude / Anthropic 产品文章
- **链接:** https://claude.com/resources/articles/building-always-on-agents
- **作者:** William Hu（致谢 Rodrigo Olivares、Michael Segner）
- **发布日期:** 约 2026-11-13（Reddit / Towards AI 等转述；页面正文未给出日期）
- **体裁:** 工程设计指南，不是功能发布稿

## 2. 文章要解决的核心问题（论点）

**怎样把「看起来一直在线」的 Agent 做成可运维的产品：它何时醒来、跨 run 带什么、怎样在无人值守时行动、结果怎样回到用户手里。**

## 3. 问题所处的背景上下文

Anthropic 把 always-on 定义成 **有状态、会主动做事**：跨 session 管上下文，不必每次等人发话。

底层还是同一套 agent loop（他们指向更早的 *Building effective agents*），差别在 **loop 外面的架构**：谁叫醒它、什么持久化、怎么交付。

他们认为这波回潮主要因为模型变了：判断更好（更懂意图、更知道何时来问人），长程任务更便宜。文中例子：某长程 coding benchmark 上，Opus 5.5 相对 Opus 5 **每解一题便宜 78%**，普通负载大约 **40%**。平台文档把 78% 对应到 SWE-bench Pro 子集、分数大致持平（约 91.9% → 92.8%）。数字来自 Anthropic 自家口径，不是第三方复现。

客户两类需求：把现有 Agent 做主动；从零搭 always-on 产品。

## 4. 文章的核心观点

### 4.1 Always-on 是体验，不是进程一直醒着

用户感觉「助手一直在」，是因为：**事情来了它会动，过一阵还会自己跟进**，不是机器上挂着一个永不退出、每秒都在烧 token 的模型循环。

拆成三个时间尺度：

| 词 | 是什么 | 类比 |
|---|---|---|
| **睡** | 没有事件，不调模型，不花钱 | cron 还没到点、收件箱是空的 |
| **run** | 被一件（或一批）事件叫醒，干完就停 | 一次「检查博客有没有新文」 |
| **session** | 这一段工作的聊天记录 + 工具调用记录 | 同一次任务里连续几轮 observe → 再点 |

「无限循环」靠的是：**run 结束时把该记住的写下，并可能给自己设一个以后再醒的闹钟**。下次醒时读这些东西，接着干。所以 always-on 的工程问题不是「怎样让模型 24 小时推理」，而是「谁叫醒、叫醒时带什么、干完写回什么」。

### 4.2 外围五块积木，loop 本身不用换

Anthropic 说底层还是普通 agent loop（读上下文 → 调工具 → 再想）。always-on 多出来的是 loop **外面**的五件事：

1. **谁能叫醒它** → 事件收件箱
2. **它怎么自己约下次** → 定时器
3. **两次醒来之间靠什么不断档** → 记忆
4. **没人盯着时哪些动作能自己做** → 权限
5. **做完怎么说话、说多少** → 发件箱

缺任何一块，体验都会歪：没有 inbox 会丢事件或双跑；没有 timer 就只会等人说话；没有 memory 每次都像失忆；没有权限要么不敢动要么乱来；没有 outbox 要么刷屏要么用户根本不知道它干了啥。

### 4.3 收件箱：所有叫醒都先排队，再由一个工人领取

多数 Agent 只在用户发消息时跑。Always-on 还会被 webhook、定时任务、后台作业叫醒。若每个来源**直接调 Agent**，会有两类事故：

- 两件事同时到 → 两个 run 抢同一份状态，互相覆盖
- 进程崩溃 → 那次事件从世界上消失，没有重试依据

所以中间加一个 **inbox**：来源只往里写一行；一个 worker 读「还没做完的」再开 run。Inbox 才是真相源——worker 挂了，换一个接着读同一行即可。

文中几条实践，对应的是「队列纪律」，不是模型能力：

- **Handler 要快应答。** Webhook 提供商把慢响应当失败，会重发。深度检查（比如页面里有没有注入）放到 run 里做，不要堵在接收口。
- **同一 inbox 同时只有一个 worker。** 跑到一半又来新事件：推到下次、并进当前 run、或打断重来——要显式选一种，不能默默再开一个。
- **把挤在一起的事件合并。** 用户连发三条，合并成一次 run、回一条，而不是三条并行三个大脑。
- **接着上次的事件（用户回复）恢复旧 session；全新事件开新 session。**

「每用户一个 inbox」是起步并行度：一个人的事串行，避免自己打自己。真要一个人身上多任务并行，再拆 inbox，而不是一个 inbox 里开多个 worker。

### 4.4 定时器：闹钟本身不开跑，只往收件箱塞事件

主动行为来自两类闹钟：

| 类型 | 谁设的 | 例子 | 到期后 |
|---|---|---|---|
| **Follow-up** | Agent 给自己设的一次性截止 | 「如果用户 2 小时没回审批，再问一次」 | 标记完成，不再响 |
| **Schedule** | 用户设的周期 | 「每天 5:00 扫博客」 | 把下次到期改到下一周期 |

定时器放在**另一张表**，不进 inbox——inbox 里只放「现在就能干」的事，免得把「三天后才该做」的和「现在该做」的混在一起。

Scheduler 轮询到期项 → 改定时器状态 → **往 inbox 写一条事件** → 叫醒 worker。这样所有醒来路径（人说话、webhook、闹钟）都汇进同一套排队，不会出现「cron 直连 Agent、消息另走一套」两套并发。

和常见系统的差别：crontab 已经覆盖 **schedule**；文章多强调的是 **follow-up**——一次 run 结束时，模型自己写下「何时再醒、醒了看什么」，而不是人预先把所有闹钟写死。

### 4.5 记忆：只存「查不回来」的东西

这是一句操作规则，不是「记忆越少越好」。

**能再查到的，不要当记忆正文，只存指针。**
GitHub issue 当前状态、日历、网页、仓库 log、邮件正文，下次用工具还能拉到，而且会变。写进 memory 的是过期副本。正确做法：存 `issue #123`、URL、路径，要用时再读源系统。

**查不回来的，必须写下来，否则下一次 run 等于失忆。**
典型四类，文章要求分文件，而且**不是每次把全部塞进窗口**：

**（1）用户对 Agent 行为的指令**
例如「解读先给我确认再推 wiki」「通知不超过 100 字、别重复推」。用户不会每次都再说一遍，Agent 又经常在用户不在时跑，所以要**单独文件，每个 run 开头必载**。

**（2）关于用户的笔记**
角色、偏好、纠正：「默认中文」「飞书优先、Telegram 备用」。这不是网上能搜到的事实，只存在你们的互动里。笔记变多以后：每 run 只载**目录/索引**，细节文件用到再读，避免固定开销膨胀。

**（3）已经对用户说过什么**
Always-on 最脏的一类 bug 是：每天 5 点扫到同一篇博客，再总结一遍再推一遍。源网站上查不到「我是否已经通知过」。所以要记「已汇报过的标题/链接」，每 run 载入或由 worker 带上最近几条对用户的话。

**（4）进行中任务的进度**
「这篇解读写到第 4 节，等用户确认才推」「某项评估结论已出，尚未实施」。下一 run 可能是用户说「确认，推 wiki」，必须能接上，而不是重写全文。同样：只先载进度索引，点开某一个任务再读那份进度文件。

「查不回来 vs 能再查」的对照：

| 信息 | 能否再查 | 该存什么 |
|---|---|---|
| 某博客最新一篇的标题和 URL | 能，再抓站点 | 不要当长期记忆；去重列表另说 |
| 「这篇已经推过飞书了」 | **不能**，站点不知道 | 已发送 ID/URL |
| 文章此刻的正文 | 能，再打开链接 | 最多缓存指针 + 抓取时间 |
| 「解读必须先确认再 push」 | **不能** | `instructions.md`，每 run 必载 |
| GitHub Actions 构建红了没有 | 能，查 Actions | 存仓库/workflow 指针 |
| 「用户说先别实施」 | **不能** | 任务进度 / 用户纠正 |
| 模型 API 是否 429 | 能，再打一次或看日志 | 不必进 memory |

一句话：**记忆是给未来那次 run 的预测——「下次还会需要、而且届时从外面拿不到」。** 能再查的存指针；会变的以源系统为准；只有「互动里产生、系统里不存在」的才写成记忆正文。

另外还有 **dreaming**：不在干活的 run 里写记忆，而用空闲时间回看旧 session，删过期项、归纳跨很多次才出现的规律。那是整理层，不能替代上面四类在 run 内的必写。

**和上下文窗口的关系：** 每次 run 开头都有一块固定开销（系统提示 + 工具定义 + 必载记忆）。这块要瘦，并靠 prompt cache 降价。续上的 session 会把旧 transcript 整段带回来，太长就 compact 或新开 session——两种都会丢细节，所以**该活过 compact 的东西必须事先写进 memory**，不能指望聊天记录自己还在。

### 4.6 权限：无人值守时，每个工具调用都要能「自己做 / 拒绝 / 停下来问人」

Always-on 的 run **拿着用户的访问权，而且设计上没人盯着**，所以风险最大的不是记错偏好，是乱执行。

三层，对应三种失败：

1. **凭证不要进 Agent 环境。** 模型发出的是「去拉这个 API」的无密钥请求，旁边的 proxy 才把 token 打上去。防的是：transcript、记忆文件、被黑的工作目录里出现密码。
2. **Auto mode / 分类器。** 一部分高风险动作自动拦下，逼它换更安全的做法；最关键的决定仍要人看。防的是：能执行 ≠ 该执行。
3. **Deferred tool call（推迟的工具调用）。** 需要确认或补充信息时，**不要让 worker 卡在那儿空等**。做法是：这次 run 结束，session 冻在「工具调用尚未返回」；把请求做成卡片发给用户；用户的回答作为**新事件进 inbox**；下一次 run 恢复那个 session，把人的输入当成工具结果继续。等的时候 worker 可以去处理别的 inbox 事件。

和「记忆只存查不回来的」是同一逻辑的另一面：源系统里的数据和权限策略都应该在系统里，而不是靠模型「记得不该乱删生产库」。模型要做的是**停在门槛前**，不是把整本安全手册背进 memory。

### 4.7 发件箱：用户看到结局，且默认少说话

交互式 Agent 把推理过程流式打给用户。Always-on 在后台干活，用户需要的是 **结果 + 少量关键细节**，不是逐步 chain-of-thought。

一次 run 的三种收场：

- 往 outbox 放一条要发给用户的话
- 判断这次**不必说话**（例如扫描了、没有新文章）
- 发出一条 deferred 请求（要权限或要你补一句）

只有 send 工具、消息直接推人，多数场景够用。正式 **outbox 表 + dispatcher** 是为了：控制节奏、失败重试、从发送错误里恢复。

调参方向写得很死：**先宁可太安静，再慢慢争取更多注意力**；用 eval 找「该吵 / 不该吵」的边界。太吵会被关，太静会漏必须让人知道的事。

这和 4.5 的「已对用户说过什么」是一对：outbox 决定**这一次说不说**；memory 里的已汇报列表决定**会不会把同一件事再说一遍**。

### 4.8 五块如何合成一个圈

每次醒来都从 inbox 的一条事件开始（人话 / webhook / 定时器到期）。Worker 开一个 run，挂到新 session 或旧 session 上。Agent 先读必载记忆当基线，在权限框里行动，把新学到的**查不回来的东西**写回记忆；结束时可能往 outbox 丢消息，也可能设一个 follow-up 闹钟。用户若回复，回复再进 inbox。单次 run 很短，圈不停，体验上才像 always-on。

他们画的 Managed Agents 分工也值得记：平台可内置 schedule、memory、permissions、session/run；**follow-up 定时器、事件 inbox、outbox 往往仍要产品自己做**。也就是说，买平台买不到「怎样排队、怎样少说话、怎样让 Agent 给自己约下次」。

## 5. 观点对应的论据

- **产品侧观察：** 客户开始问怎么把这种体验嵌进自己的产品。
- **成本数字：** 长程任务降本更明显（78% vs 普通 40%），用来解释「现在才划得来常开」。数字来自 Anthropic 自家文档/发布。
- **工程失败模式：** 多事件源直连 → 竞态、丢事件；handler 太慢 → webhook 超时重试；双 worker → 重复劳动或互相覆盖。
- **对照自家产品：** Claude Code auto memory / Messages memory tool（目录当记忆）；auto mode + hook defer；Managed Agents 图里：schedule/memory/permissions/session 内置，follow-up、inbox、outbox 仍要自己建。
- **几乎没有：** 端到端案例、延迟/成本账本、失败率。这是蓝图，不是实测报告。

## 6. 评价和启发

**可信度：** 作为 Anthropic 工程白皮书，积木切分清楚，和他们过去「简单可组合、先别上框架」一致。数字和产品名都是自家口径，当架构清单用可以，当「按这个做就稳」不够。

**认同：**

- 「常开 = 睡眠 + 短 run + 持久状态」比「挂一个永不退出的 agent 进程」正确。cron / webhook / session 本质上已经是这套，不是 24 小时占着模型。
- Inbox 做真相源、单 worker、事件去重合并，是把 chat agent 做成服务时最先爆的点。
- 记忆「只存查不回来的」——进度、偏好、已汇报过什么——比把网页全文塞进 memory 有用。
- Outbox 控噪：监控类 bot 默认就该安静，异常才说话。
- Defer 而不是把整个 worker 堵在等人：和「人机确认 / 登录验证」同类。

**不认同 / 要补的洞：**

- 五块积木是 **控制面**，不是智能本身。判断何时 follow-up、何时安静，文章甩给「模型更好了」和「做 eval」。没有评测，always-on 会变成定时骚扰。
- 「每用户一个 inbox、同时一个 worker」在低并行没问题；多任务真并行要拆 inbox 或显式排队，文中一笔带过。
- 凭证代理解决「模型看不到 secret」，不解决「模型拿着用户身份乱点」。身份绑定、工具白名单、blast radius 要另文（他们自己有 agent identity 文章）。
- Dreaming 写得很轻，真正难的是记忆过期和写错规则；他们另一篇 memory 文更关键。
- 对「Agent 在服务器、浏览器/聊天在用户设备」这种远程形状，本文几乎不谈传输和配对，只谈进程内原语。

**可落地的对照：**

| 原语 | 文中做法 | 常见缺口 |
|---|---|---|
| Inbox | DB 行 + 单 worker | 入站消息 + cron/webhook 直连 spawn，同一会话并发 |
| Timer | follow-up vs schedule | cron 覆盖 schedule；**缺的是 agent 给自己设 deadline** |
| Memory | 文件目录 + 每 run 瘦加载 | 更该强制「进度文件 / 已推送去重」而不是印象 |
| Permissions | proxy 注入凭证 + 可 defer | 无人值守时「停在半调用等确认」往往不完整 |
| Outbox | 可重试、可限流 | 聊天通道直发，没有统一待发队列和静默策略 |

要把监控、解读、定时任务收成「像一直在」的助手，不必换产品，缺的是：**事件入队而不是直接 spawn、run 结束必须写进度、默认少说话、高风险动作 defer 回用户。** 上下文工程在这里不是堆材料，而是把大任务收成可验收的短 run。

**可再挖：** 1）给 Agent 加「自设 follow-up」而不是只有 crontab；2）用评测定义「该不该通知」；3）对照 Managed Agents：哪些该买平台、哪些该自建 inbox/outbox。

## 7. 延伸阅读

- [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — 同一套 loop 的前作
- [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) — 78%/40% 数字出处
- [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) — dreaming / 显著性
- [Building effective agent automations](https://claude.dev/blog/building-effective-agent-automations/) — 从零搭建
- [Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode)
- [Agent identity and access model](https://claude.com/resources/articles/agent-identity-access-model)

## Sources

[1] Building always-on agents. https://claude.com/resources/articles/building-always-on-agents
