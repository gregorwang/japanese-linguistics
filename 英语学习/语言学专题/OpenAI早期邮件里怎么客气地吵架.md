---
type: topic
language: 英语
title_cn: OpenAI 早期邮件精读：他们怎么在客气话里吵架（语用学篇）
title_en: "Polite Words, Hard Fights: A Close Reading of the Early OpenAI Emails"
topic: 语用学・邮件精读（面子、礼貌策略、模糊限制语、先夸后转、间接拒绝、人称 we 和 I、元话语、邮件语域）
level: CET-6 → IELTS 6.5
format: 英文正文＋折叠中文
source_material: 2015–2022 年 Musk、Altman、Brockman、Sutskever 等人的邮件和短信（法庭证据、OpenAI 官网公开部分）
emails: 17
words: 11700
original_words: 5200
cards: 13
created: 2026-12-21
updated: 2026-12-23
已读: false
已读日期:
tags:
  - 英语学习/语言学专题
  - 语用学
  - 英语阅读
  - 职场英语
---

# Polite Words, Hard Fights: A Close Reading of the Early OpenAI Emails

> [!info] 这篇怎么读
> - **素材是什么**：2015 到 2022 年，OpenAI 的几位创始人（Elon Musk、Sam Altman、Greg Brockman、Ilya Sutskever）互相发的邮件和短信。它们是在 Musk 起诉 OpenAI 的官司里作为**证据**公开的，OpenAI 也在 2024 年 3 月和 12 月两次把其中一部分贴在官网上。出处见文末。
> - **为什么适合精读**：真人写的、写给真人看的、而且是在吵架。外刊是写给陌生读者的，这些邮件是写给"老板""合伙人""投资人"的，所以每一句都在照顾对方的**面子**，又要把硬话说出去。这正是语用学要研究的东西，也是你以后写英文工作邮件最用得上的东西。
> - **先读原文，再看拆解**：17 组邮件都贴了**整封原文**（2026-12-23 补上），排在每一节最前面的引用框里，注明日期、发件人、收件人。建议这样读：
>   1. **Full text 原文**：先自己读完整封，只抓"他想干什么、什么语气"。
>   2. **中文（整封）**：折叠着，附生词，读不动再点开。
>   3. **Breakdown 拆解**：再看哪句话用了什么手法。
> - **原文里的记号**：错别字照抄，后面标 [sic]（原文如此）。标点统一成直引号。[redacted] 和 ████ 是公开时就涂掉的，我没有猜。网址换成了 [link]。标着「选读」的背景邮件是折叠的，跳过不影响。
> - **不做道德评判**：谁对谁错不是这篇的事。我只讲**语言怎么做事**：这句话在请求、拒绝、批评还是威胁，用了什么手段把它包起来。事实按原文和公开来源说，凡是我的推断都标「我的推断」。
> - **难度**：我写的部分控制在六级到雅思 6 分。邮件原句是母语者的随手写法，口语、缩写、习语很多，这些在原句下面的拆解里解释。
> - **生词**：六级以上的词第一次出现时**加粗**，括号里给中文。文末有总词表。
> - **难句**：下面有折叠的「中文」框。先读英文，读不懂再点开。
> - **先猜后看**：每部分开头一个 Before you read，先想十秒。
> - **分四晚读**，最后两套练习：一套用原句练"这句话真正想说什么"，一套是雅思题型，考这篇正文。
> - **姊妹篇**：[[经济学人为什么难读]] 讲过模糊限制语、转述动词、先让步后表态，这篇直接用，例句追加进那几张卡片。日语那边的 [[JLPT-N2读解听解-言外之意]] 讲过「断りの型」「言いさし」，可以对照着看：英语和日语拒绝人的套路，一半一样，一半相反。

> [!summary] Seven answers in one line each
> 1. **Every request, refusal and criticism threatens someone's face.** Polite language is the set of tools people use to soften that threat. Linguists call the tools "politeness strategies".
> 2. **Praise comes before "but".** The most critical email in this collection opens each section with warm praise, and the criticism arrives after *But*.
> 3. **Blame the structure, not the person.** *"The current structure provides you with a path…"* sounds much softer than *"You want to control AGI."*
> 4. **Hedges protect the writer; boosters push the reader.** The same people use *"almost definitely"* and *"0%. Not 1%."* depending on what they need.
> 5. **"We" is a weapon.** Who is inside "we" changes from line to line, and the changes show who is on whose side.
> 6. **Short sentences are a strategy too.** When someone stops softening (*"Guys, I've had enough."*), the shortness itself is the message.
> 7. **The register is casual, the stakes are huge.** Lowercase *i*, *lmk*, *on it* and *Sounds good* sit next to decisions about billions of dollars.
>
> > [!note]- 中文
> > 1. **每一次请求、拒绝、批评，都会伤到某人的面子。**礼貌用语就是用来减轻这种伤害的工具，语言学叫"礼貌策略"。
> > 2. **先夸再"但是"。**这批邮件里批评最重的一封，每一节都先热情地夸，批评在 But 后面才来。
> > 3. **怪结构，不怪人。**"现行结构给了你一条路……"比"你想控制 AGI"软得多。
> > 4. **弱化词保护自己，强化词推对方。**同一个人，需要的时候说 almost definitely（几乎肯定），需要的时候说"0%。不是 1%。"
> > 5. **"we"是武器。**"我们"里包括谁，一行一行地在变，变化本身就显示谁跟谁站一边。
> > 6. **短句也是策略。**当一个人不再软化（"伙计们，我受够了。"），短本身就是信息。
> > 7. **语体很随意，赌注很大。**小写的 i、lmk、on it、Sounds good，就挨着几十亿美元的决定。

```mermaid
mindmap
  root((客气地吵架))
    工具箱
      面子 积极 消极
      四种策略
        直说
        积极礼貌 拉近
        消极礼貌 不强加
        暗示
    背景
      2015 非营利起步
      2017 控制权谈崩
      2018 Musk 离开
      2019 有上限的营利公司
      2022 估值短信
    十七封邮件
      提议 包装成问题
      新人对大佬
      Honest Thoughts
        先认错
        先夸后转
        怪结构
        问句当指控
      不软化的回复
      一行字的立场
    贯穿的手法
      模糊限制语和强化语
      we 和 I 的切换
      To be clear
      同意感受不同意事实
      二选一框架
      邮件缩写和省主语
    落地
      写英文工作邮件
      拒绝和反对的语块
      对照日语断りの型
```

## Reading plan 阅读计划

| 晚上 | 读什么 | 大约 |
|---|---|---|
| 第一晚 | Part 0–1：工具箱（面子和四种礼貌策略）、时间线和人物 | 1,300 词 |
| 第二晚 | E1–E6：创业期（2015–2016 年初） | 原文 850 词＋拆解 |
| 第三晚 | E7：薪酬和微软（薪酬那封可以速读） | 原文 1,100 词＋拆解 |
| 第四晚 | E8–E9：控制权谈判 | 原文 950 词＋拆解 |
| 第五晚 | **E10 *Honest Thoughts***，全篇重点，一晚只读这一封 | 原文 950 词＋拆解 |
| 第六晚 | E11–E13：谈崩和离开（Brockman 的长回信可以速读） | 原文 1,050 词＋拆解 |
| 第七晚 | E14–E17：最后几封，都很短 | 原文 350 词＋拆解 |
| 第八晚 | Part 6–7 和两套练习：贯穿的手法、怎么用到自己的邮件里 | 1,000 词＋题 |

原文一共约 5,200 词，原来的讲解约 6,500 词。选读的背景邮件另有约 950 词，不算在里面。

> [!tip] 只想读一封的话
> 直接读 [[#^full-e10|E10 *Honest Thoughts*]]，再读九分钟后的回信 [[#^full-e11|E11]]。一封 950 词、小心到每一句的长信，换来几句话的"我受够了"。整批邮件的戏都在这两封里。

### 原文速查 Jump to the full texts

| 点这里跳转 | 谁写给谁 | 时间 | 原文 |
|---|---|---|---|
| [[#^full-e1\|E1 question]] | Altman → Musk | 2015-05 | 114 词 |
| [[#^full-e2\|E2 一句话回复]] | Musk → Altman | 2015-05 | 4 词 |
| [[#^full-e3\|E3 follow up from call]] | Brockman → Musk | 2015-11 | 338 词 |
| [[#^full-e4\|E4 十亿美元]] | Musk → Brockman | 2015-11 | 144 词 |
| [[#^full-e5\|E5 The OpenAI Company]] | Musk → 创始团队 | 2015-12 | 146 词 |
| [[#^full-e6\|E6 Open 是什么意思]] | Sutskever → Musk 等 | 2016-01 | 119 词 |
| [[#^full-e7a\|E7 ① 薪酬]] | Brockman ↔ Musk | 2016-02 | 758 词（可速读） |
| [[#^full-e7b\|E7 ② 微软]] | Altman ↔ Musk | 2016-09 | 333 词 |
| [[#^full-e8\|E8 OpenAI notes]] | Zilis ↔ Musk | 2017-08 | 575 词 |
| [[#^full-e9\|E9 Current State]] | Musk → Sutskever | 2017-09-13 | 368 词 |
| [[#^full-e10\|**E10 Honest Thoughts**]] | Sutskever、Brockman → Musk、Altman | 2017-09-20 | 957 词，**首选** |
| [[#^full-e11\|E11 I've had enough]] | Musk → 大家 | 2017-09-20 | 80 词 |
| [[#^full-e12\|E12 还是喜欢非营利]] | Altman → 大家 | 2017-09-21 | 7 词 |
| [[#^full-e13\|E13 certain failure]] | Musk → 大家 | 2018-01 | 和回信共 943 词 |
| [[#^full-e13b\|E13 Brockman 的回信]] | Brockman → Musk | 2018-01 | （可速读） |
| [[#^full-e14\|E14 并入特斯拉]] | Musk → Sutskever、Brockman | 2018-02 | 46 词 |
| [[#^full-e15\|E15 0%. Not 1%.]] | Musk → 大家 | 2018-12 | 94 词 |
| [[#^full-e16\|E16 on it]] | Musk ↔ Altman | 2019-03 | 28 词 |
| [[#^full-e17\|E17 iMessage]] | Musk ↔ Altman | 2022-10 | 168 词 |

---

## Part 0 — The toolkit: face and four ways to say a hard thing

> [!question] Before you read
> Your manager asks you to work this weekend, and you don't want to. Write (in Chinese or English) three different ways to say no: one very direct, one friendly, one very careful. What changes between them?
>
> > [!success]- 想好了再点开
> > 你大概写出了这几种：① 直接："不行，周末我不加班。" ② 拉近关系："哎呀老大，这周末我真有事，下周我多干点？" ③ 小心翼翼："不好意思，这周末可能有点困难……请问可以换个时间吗？" 还可能有第四种：什么都不拒绝，只说"这周末我家里有点事"，让对方自己明白。这四种正好对应下面讲的四种礼貌策略。

Almost everything people do with words in a workplace — asking, refusing, correcting, complaining — creates a small risk for the relationship. The sociologist Erving Goffman called the public self-image that people want to protect **face**（面子）. Later, the linguists Penelope Brown and Stephen Levinson split face into two kinds:

| | Positive face 积极面子 | Negative face 消极面子 |
|---|---|---|
| What I want | to be liked, approved of, seen as competent | to be free, not pushed, not imposed on |
| What hurts it | criticism, disagreement, "you are wrong" | orders, requests, deadlines, "you must" |
| How to protect it | praise, agreement, "we", shared jokes | hedges, apologies, questions, "if possible" |

Any act that hurts face is a **face-threatening act**（威胁面子的行为）. A refusal threatens the other person's positive face (their plan is rejected). A request threatens their negative face (their time is taken). Brown and Levinson said that a speaker has four main choices when doing such an act. They are ordered from most direct to least direct:

1. **Bald on record**（直说）: *"Discussions are over."* No softening at all. People do this in emergencies, when they have much more power, or when they no longer care about the relationship.
2. **Positive politeness**（积极礼貌，拉近）: *"I have always been impressed by your focus on the big picture…"* You make the listener feel liked before (or while) you threaten them.
3. **Negative politeness**（消极礼貌，不强加）: *"I don't yet feel comfortable making decisions here on my own, and would love any guidance."* You make the act smaller, give the listener a way out, or show deference.
4. **Off record**（暗示）: *"i remain enthusiastic about the non-profit structure!"* You say something that only *implies* the real message, so you can always deny you meant it.

There is a fifth choice: don't do the act at all. In the most important email below, two writers admit they made exactly this choice for weeks, and that it was a mistake.

> [!note]- 中文
> 职场上几乎所有用语言做的事——请求、拒绝、纠正、抱怨——都会给关系带来一点风险。社会学家戈夫曼把人们想保住的公众形象叫作**面子**。后来语言学家布朗和莱文森把面子分成两种：**积极面子**（想被喜欢、被认可、被看作有能力；批评、反对会伤它；用夸奖、附和、"我们"、共同的玩笑来保护）和**消极面子**（想自由、不被推着走、不被强加；命令、请求、截止日期会伤它；用模糊词、道歉、问句、"如果可能"来保护）。
>
> 伤面子的行为叫**威胁面子的行为**。拒绝伤对方的积极面子（他的方案被否了），请求伤对方的消极面子（占了他的时间）。布朗和莱文森说，做这种事时说话人主要有四种选择，从最直接到最间接：① **直说**，一点不软化，用在紧急情况、权力差距很大、或者已经不在乎关系的时候；② **积极礼貌**，先让对方觉得被喜欢，再（或同时）威胁他；③ **消极礼貌**，把这件事说小，给对方留退路，或者表示恭敬；④ **暗示**，只说一句"暗含"真实意思的话，以后随时可以否认。
>
> 还有第五种选择：干脆不说。下面最重要的那封邮件里，两位作者承认自己好几个星期都选了这一种，而且承认这是个错误。

```mermaid
graph TD
  A["我要说一句会伤对方面子的话"] --> B{"情况紧急或者已经不在乎关系了吗？"}
  B -->|是| C["直说<br>Discussions are over."]
  B -->|否| D{"伤的是对方的认可感吗？<br>比如批评 反对"}
  D -->|是| E["积极礼貌：先夸 先附和 用 we<br>Thank you for the thoughtful note."]
  D -->|否 是占用对方| F["消极礼貌：缩小 道歉 给退路<br>would love any guidance"]
  E --> G{"直说还是太危险吗？"}
  F --> G
  G -->|是| H["暗示：只说相关的事<br>i remain enthusiastic about…"]
  G -->|否| I["把软化过的话说出来"]
```

> [!abstract]- 语言学透镜：面子理论在 bk 里是"半熟区"，这里只补三句
> - 布朗和莱文森 1987 年的《Politeness》是这套框架的来源。"积极 / 消极"不是好坏，是"想被接近 / 想被放过"。
> - 这套理论被批评过"太西方"：日语、汉语里礼貌更多是**按身份用对的形式**（敬语、称呼），不全是个人策略。日本学者井出祥子把这叫"わきまえ"（分寸）。这是有争议的地方，**定论是框架好用，普遍性有争议**。
> - 对你最有用的一点：英语职场邮件里，**消极礼貌**（could you, would you mind, if possible, I was wondering）出现得最多；日语职场里同样的功能大多交给敬语和「〜ていただけますか」，再加上 [[断りの型（詫び先行）]] 里讲的先道歉。

---

## Part 1 — Who, when, and why they fought

> [!question] Before you read
> A group starts a non-profit research lab. Two years later they discover they need billions of dollars. What do you think they will argue about?
>
> > [!success]- 想好了再点开
> > 钱从哪来（捐款、融资、上市、并到别的公司），以及**钱来了之后谁说了算**。OpenAI 这批邮件吵的正是这两件事：要不要变成营利公司，以及营利公司由谁控制。

### 1.1 The people

| Name | Role at the time (per the emails and public sources) | How they write |
|---|---|---|
| **Elon Musk** | co-founder and co-chair; the main early funder; CEO of Tesla and SpaceX | short, direct, many boosters; long when he designs structures |
| **Sam Altman** | co-founder and co-chair; president of the start-up accelerator YC | short, lowercase, often one line; careful about what he commits to |
| **Greg Brockman** | co-founder; former CTO of Stripe; ran day-to-day work | friendly, positive politeness, many "would love" |
| **Ilya Sutskever** | co-founder and research director | logical, numbered, uses machine-learning metaphors |
| Andrej Karpathy | founding researcher; moved to Tesla in 2017 | technical, "it seems to me" |
| Shivon Zilis, Sam Teller | people close to Musk who passed messages between the sides | reports, summaries |

### 1.2 The timeline

| When | What happened (facts as the sources state them) |
|---|---|
| May 2015 | Altman emails Musk with the idea of an AI lab that "belongs to the world". |
| Dec 2015 | OpenAI is announced as a **non-profit**（非营利组织） with a $1 billion funding commitment. |
| 2016 | Hiring battles with Google's DeepMind; a computing deal with Microsoft. |
| Summer 2017 | The researchers conclude they will need billions of dollars of computing power. Everyone agrees a **for-profit**（营利性的） arm is the next step. |
| Sept 2017 | Negotiations about the new company: who gets how much **equity**（股权）, who sits on the board, who is CEO. Sutskever and Brockman send *Honest Thoughts*. Musk ends the talks. |
| Jan–Feb 2018 | Musk proposes attaching OpenAI to Tesla. OpenAI says Musk resigned as co-chair in February 2018. |
| Dec 2018 | Musk: the chance of OpenAI keeping up with Google "is 0%". |
| Mar 2019 | OpenAI creates a "capped-profit" company controlled by the non-profit. |
| Oct 2022 | Musk texts Altman about OpenAI's $20 billion **valuation**（估值）. |
| 2024 | Musk sues OpenAI. OpenAI publishes emails in March and December. The court exhibits become public in late 2024. |

> [!warning]- 这篇不讲什么
> - **官司的结果**：这篇只用已经公开的邮件，不讲判决，也不判断谁的说法对。
> - **双方怎么解读这些邮件**：OpenAI 官网的说法是"Musk 想要多数股权和完全控制，没拿到就走了"；Musk 一方的说法是"OpenAI 背离了非营利的初衷"。两边都只是一方的说法，这里两边都不采信，只分析语言。
> - 原句后面的"它在做什么"是我从语用学角度的分析，**不是**对作者内心想法的断言。

> [!note]- 中文
> 人物：Musk（联合创始人、联合主席、早期主要出资人，特斯拉和 SpaceX 的 CEO，写得短、直接、强化词多，设计股权结构时会写很长）；Altman（联合创始人、联合主席，当时是创业孵化器 YC 的总裁，写得短、常常小写、常常一行，对承诺很谨慎）；Brockman（联合创始人，前 Stripe CTO，管日常，友好、积极礼貌、常用 would love）；Sutskever（联合创始人、研究主管，逻辑清楚、爱分条、用机器学习的比喻）；Karpathy（创始研究员，2017 年去了特斯拉）；Zilis、Teller（Musk 身边的人，在两边传话）。
>
> 时间线：2015 年 5 月 Altman 给 Musk 发邮件提出想法；12 月 OpenAI 作为非营利组织宣布成立，承诺 10 亿美元资金；2016 年和 DeepMind 抢人、和微软谈算力；2017 年夏发现需要几十亿美元算力，大家都同意下一步要有营利部门；2017 年 9 月谈新公司的股权、董事会、CEO，Sutskever 和 Brockman 发出 *Honest Thoughts*，Musk 终止谈判；2018 年初 Musk 提议把 OpenAI 并到特斯拉，OpenAI 说 Musk 2 月辞去联合主席；2018 年 12 月 Musk 说 OpenAI 追上谷歌的概率是 0%；2019 年 3 月成立"利润有上限"的公司，由非营利母体控制；2022 年 10 月 Musk 就 200 亿美元估值给 Altman 发短信；2024 年 Musk 起诉，OpenAI 3 月和 12 月公开邮件，法庭证据年底公开。

---

## Part 2 — The founding years (2015–2016): asking without asking

> [!question] Before you read
> You want to suggest a big, risky idea to a famous person you barely know. Would you write "I want to do X" or "Do you think X would be good?" Why?
>
> > [!success]- 想好了再点开
> > 大多数人会选问句。问句把"提议"包装成"征求意见"，对方拒绝时双方都不丢面子——他拒绝的只是一个问题。下面第一封就是这么写的。

### E1 · Altman → Musk, May 25, 2015 · subject: *question*

#### Full text 原文

> [!quote] Altman → Musk · May 25, 2015, 9:10 PM · Subject: question
> Been thinking a lot about whether it's possible to stop humanity from developing AI.
>
> I think the answer is almost definitely not.
>
> If it's going to happen anyway, it seems like it would be good for someone other than Google to do it first.
>
> Any thoughts on whether it would be good for YC to start a Manhattan Project for AI? My sense is we could get many of the top ~50 to work on it, and we could structure it so that the tech belongs to the world via some sort of nonprofit but the people working on it get startup-like compensation if it works. Obviously we'd comply with/aggressively support all regulation.
>
> Sam

^full-e1

> [!note]- 中文（整封）
> 一直在想，人类到底有没有可能停止发展 AI。
>
> 我觉得答案几乎肯定是不可能。
>
> 既然反正会发生，似乎最好让谷歌以外的人先做出来。
>
> 你觉得 YC 来搞一个 AI 版的曼哈顿计划怎么样？我感觉我们能把最顶尖那 50 来个人里的很多人拉来，也可以这样设计：技术通过某种非营利组织属于全世界，但做成了的话，干活的人能拿到创业公司那样的报酬。当然，我们会遵守、并积极支持所有监管。
>
> **生词**：structure（动词，设计架构）· via（通过）· compensation（薪酬）· aggressively（大力地，这里不是"有攻击性"）

#### Breakdown 拆解

This is the email that started OpenAI. Notice how a huge proposal is wrapped in layers of softening.

*"Been thinking a lot about whether it's possible to stop humanity from developing AI."* ^dropsubj-oai-1

*"I think the answer is almost definitely not."* ^hedge-oai-1

*"If it's going to happen anyway, it seems like it would be good for someone other than Google to do it first."*

*"Any thoughts on whether it would be good for YC to start a Manhattan Project for AI?"*

*"Obviously we'd comply with/aggressively support all regulation."*

**Words.** *Manhattan Project*: the secret American programme that built the atomic bomb in the 1940s. Using it here is an **allusion**（用典）: it signals "huge, urgent, world-changing", and also "dangerous". *comply with*（遵守）.

**Grammar.** *"Been thinking a lot…"* has no subject. The full form is *"I've been thinking…"*. Dropping *I've* is normal in casual emails and texts (see [[Subject drop in emails (Sounds good)]]).

**What the language does.**
- The real message is a proposal: *"Let's build an AI lab together."* But the sentence that carries it is a **question** (*"Any thoughts on whether…"*). If Musk says no, he only answers a question; nobody is rejected.
- Count the hedges: *I think*, *almost definitely*, *it seems like*, *it would be good*, *any thoughts on whether*. Five layers in four sentences.
- Then a booster at the end: *"Obviously we'd comply with…"*. *Obviously* treats safety as something nobody needs to argue about. Hedges for the risky idea, boosters for the reassuring part — this pattern appears again and again.

> [!note]- 中文
> "一直在想，人类到底有没有可能停止发展 AI。我觉得答案几乎肯定是不可能。既然反正会发生，似乎最好让谷歌以外的人先做出来。你觉得 YC 来搞一个 AI 版的曼哈顿计划怎么样？……当然，我们会遵守、并积极支持所有监管。"
>
> 真正的意思是提议"我们一起建个 AI 实验室"，却用问句"有什么想法吗"包起来：对方拒绝，拒绝的只是一个问题。四句里叠了五层弱化（I think、almost definitely、it seems like、it would be good、any thoughts on whether），结尾却用 Obviously 加强"会守规矩"这部分。**冒险的部分弱化，让人放心的部分加强**，这个模式后面反复出现。

### E2 · Musk → Altman, same night

#### Full text 原文

> [!quote] Musk → Altman · May 25, 2015, 11:09 PM
> Probably worth a conversation

^full-e2

#### Breakdown 拆解

*"Probably worth a conversation"* ^understate-oai-1

Four words, no subject, no verb, no full stop. *Probably* is a hedge, but the meaning is clearly "yes". This is the English habit of **understatement**（轻描淡写）: saying less than you mean (compare [[Litotes and understatement]]). Note the contrast in **register**（语体）: Altman wrote a careful paragraph; Musk answered like a text message. The person with more power can afford to write less.

> [!note]- 中文
> "大概值得聊一聊"。四个词，没主语、没动词、没句号。Probably 是弱化词，但意思显然是"可以"。这是英语的轻描淡写：说得比想的少。注意语体反差：Altman 写了一段小心翼翼的话，Musk 像发短信一样回。权力大的一方可以写得少。

### E3 · Brockman → Musk (cc Altman), Nov 22, 2015 · *follow up from call*

Brockman had just been introduced to Musk. He is sending a draft of the public announcement. Look at how carefully a newcomer writes to a very powerful person.

#### Full text 原文

> [!quote] Brockman → Musk (cc Altman) · Nov 22, 2015, 6:11 PM · Subject: follow up from call
> Hey Elon,
>
> Nice chatting earlier.
>
> As I mentioned on the phone, here's the latest early draft of the blog post: [link]. (Sam, Ilya, and I are thinking about new names; would love any input from you.)
>
> Obviously, there's a lot of other detail to change too, but I'm curious what you think of that kind of messaging. I don't want to pull any punches, and would feel comfortable broadcasting a stronger message if it feels right. I think it's mostly important that our messaging appeals to the research community (or at least the subset we want to hire). I hope for us to enter the field as a neutral group, looking to collaborate widely and shift the dialog towards being about humanity winning rather than any particular group or company. (I think that's the best way to bootstrap ourselves into being a leading research institution.)
>
> I've attached the offer letter template we've been using, with a salary of \$175k. Here's the email template I've been sending people:
>
> > Attached is your official YCR offer letter! Please sign and date the your convenience. [sic] There will be two more documents coming:
> > - A separate letter offering you 0.25% of each YC batch you are present for (as compensation for being an Advisor to YC).
> > - The At-Will Employment, Confidential Information, Invention Assignment and Arbitration Agreement
> >
> > (As this is the first batch of official offers we've done, please forgive any bumpiness along the way, and please let me know if anything looks weird!)
> >
> > We plan to offer the following benefits:
> > - Health, dental, and vision insurance
> > - Unlimited vacation days with a recommendation of four weeks per year
> > - Paid parental leave
> > - Paid conference attendance when you are presenting YC AI work or asked to attend by YC AI
> >
> > We're also happy to provide visa support. When you're ready to talk about visa-related questions, I'm happy to put you in touch with Kirsty from YC.
> >
> > Please let me know if you have any questions — I'm available to chat any time! Looking forward to working together :).
>
> \- gdb

^full-e3

> [!note]- 中文（整封）
> 嘿 Elon，刚才聊得很愉快。
>
> 电话里说过，这是博客文章最新的初稿：[链接]。（Sam、Ilya 和我在想新名字，很希望听听你的意见。）
>
> 当然还有很多细节要改，不过我很想知道你觉得这种宣传口径怎么样。我不想留情面，如果你觉得合适，我也很愿意对外发一个更强硬的信息。我觉得最重要的是，我们的口径要能打动研究圈（至少是我们想招的那一部分人）。我希望我们以中立团体的身份进入这个领域，广泛合作，把话题转到"全人类赢"，而不是哪个团体、哪家公司赢。（我觉得这是我们从零把自己做成一流研究机构的最好办法。）
>
> 附件是我们一直在用的录用信模板，年薪 17.5 万美元。下面是我一直发给大家的邮件模板：
>
> "附件是你正式的 YCR 录用信！请在方便时签名并写上日期。后面还有两份文件：一封单独的信，你在职期间每一届 YC 公司给你 0.25%（作为担任 YC 顾问的报酬）；以及《自由雇佣、保密信息、发明转让和仲裁协议》。（这是我们第一批正式录用，路上有颠簸请多包涵，看到什么奇怪的地方请告诉我！）我们计划提供这些福利：医疗、牙科、眼科保险；不限天数的休假，建议每年四周；带薪育儿假；代表 YC AI 发言或受 YC AI 指派时带薪参会。我们也乐意提供签证支持，想聊签证时我可以帮你联系 YC 的 Kirsty。有问题请告诉我，我随时可以聊！期待一起共事 :)。"
>
> **生词**：subset（子集，一部分）· shift the dialog（转移话题的焦点）· bootstrap（白手起家，靠自己做起来）· at-will employment（随时可解约的雇佣）· bumpiness（颠簸，不顺）· gdb 是 Brockman 的缩写签名

#### Breakdown 拆解

*"(Sam, Ilya, and I are thinking about new names; would love any input from you.)"*

*"Obviously, there's a lot of other detail to change too, but I'm curious what you think of that kind of messaging."*

*"I don't want to pull any punches, and would feel comfortable broadcasting a stronger message if it feels right."* ^negpol-oai-1

*"I hope for us to enter the field as a neutral group, looking to collaborate widely…"*

**Words.** *pull (one's) punches*（出拳留力，说话留情面）: from boxing. *not pull any punches* = say it strongly, hold nothing back. *broadcast*（广播，公开宣布）. *messaging*（对外口径，宣传措辞）: a business word for "what we say to the public".

**What the language does.**
- *would love any input*, *I'm curious what you think*, *if it feels right*: all **negative politeness**. They ask for Musk's opinion without forcing him to give one, and leave the final decision to him.
- The brackets are interesting: the request for help with a name is put *in brackets*, as if it were a small aside. Making a request look small is a classic way to reduce the imposition.
- *"I don't want to pull any punches"* is clever. Brockman guesses that Musk might want a stronger message, and offers it before Musk asks. This protects Musk's positive face (his view is already accepted) and Brockman's own (he will not look timid).

> [!note]- 中文
> "（Sam、Ilya 和我在想新名字，很希望听听你的意见。）""当然还有很多细节要改，不过我很想知道你觉得这种宣传口径怎么样。""我不想留情面，如果你觉得合适，我也很愿意对外发一个更强硬的信息。""我希望我们以中立团体的身份进入这个领域，广泛合作……"
>
> would love any input、I'm curious what you think、if it feels right 都是消极礼貌：问意见但不逼对方给，决定权留给对方。起名字的请求放在括号里，像顺带一提——把请求做小，是减轻强加的经典办法。"我不想留情面"很聪明：先猜到对方可能想要更强硬的口径，主动提出来，既保住对方的面子（他的看法已被接受），也保住自己的（不显得怯）。

### E4 · Musk → Brockman (cc Altman), the same evening

#### Full text 原文

> [!quote] Musk → Brockman (cc Altman) · Nov 22, 2015, 7:48 PM · Subject: follow up from call
> Blog sounds good, assuming adjustments for neutrality vs being YC-centric.
>
> I'd favor positioning the blog to appeal a bit more to the general public -- there is a lot of value to having the public root for us to succeed -- and then having a longer, more detailed and inside-baseball version for recruiting, with a link to it at the end of the general public version.
>
> We need to go with a much bigger number than \$100M to avoid sounding hopeless relative to what Google or Facebook are spending. I think we should say that we are starting with a \$1B funding commitment. This is real. I will cover whatever anyone else doesn't provide.
>
> Template seems fine, apart from shifting to a vesting cash bonus as default, which can optionally be turned into YC or potentially SpaceX (need to understand how much this will be) stock.

^full-e4

> [!note]- 中文（整封）
> 博客不错，前提是调整一下，中立一点，别那么以 YC 为中心。
>
> 我倾向让这篇博客更能打动普通大众——让公众盼着我们成功，价值很大——另外再写一个更长、更细、更内行的版本用来招人，链接放在大众版的末尾。
>
> 我们得报一个比 1 亿美元大得多的数字，不然和谷歌、脸书的投入比起来显得没希望。我觉得应该说我们从 10 亿美元的资金承诺起步。这是真的。别人不出的部分我全兜。
>
> 模板没问题，只是默认要改成分期兑现的现金奖金，可以选择换成 YC 的股票，也可能换成 SpaceX 的（得先弄清楚会是多少）。
>
> **生词**：favor（动词，倾向于）· root for（为……加油，盼着……赢）· inside-baseball（内行人才懂的细节，来自棒球）· vesting（分期兑现的，股权和奖金常用）

#### Breakdown 拆解

*"Blog sounds good, assuming adjustments for neutrality vs being YC-centric."*

*"We need to go with a much bigger number than $100M to avoid sounding hopeless relative to what Google or Facebook are spending."*

*"I think we should say that we are starting with a $1B funding commitment. This is real. I will cover whatever anyone else doesn't provide."* ^wei-oai-1

**Words.** *YC-centric*（以 YC 为中心的）: *-centric* = "centred on". *hopeless*（没希望的）. *cover*（兜底，补足）.

**What the language does.**
- The first sentence is praise plus condition: *sounds good, assuming…*. The condition is the real request (make it less about YC), but it hides in a participle phrase.
- Then three sentences that move from *we* to *I*: *"We need…"* (the team), *"we should say"* (the team's public voice), *"I will cover…"* (Musk alone). The money comes from *I*. The *we* in the first two sentences makes the plan sound shared; the *I* in the last one makes the promise personal. Keep an eye on this *we → I* movement — it returns in 2017.
- *"This is real."* Three words, a pure booster. It answers a doubt nobody has said aloud.

> [!note]- 中文
> "博客不错，前提是调整一下，中立一点，别那么以 YC 为中心。""我们得报一个比 1 亿美元大得多的数字，不然和谷歌、脸书的投入比起来显得没希望。""我觉得应该说我们从 10 亿美元的资金承诺起步。这是真的。别人不出的部分我全兜。"
>
> 第一句是"夸＋条件"，条件才是真正的要求，藏在分词短语 assuming… 里。后面三句从 we 走到 I：我们需要、我们应该说、**我**来兜底。前两句的 we 让计划听起来是大家的，最后的 I 让承诺变成个人的。留意这个 we → I 的移动，2017 年还会出现。"This is real." 三个词，纯强化，回答一个没人说出口的怀疑。

### E5 · Musk → the first team, Dec 11, 2015 · *The OpenAI Company*

Sent on the day of the launch to the founding researchers.

#### Full text 原文

> [!quote] Musk → Sutskever, Vagata, Cheung, Kingma, Karpathy, Schulman, Blackwell, Brockman (cc Altman) · Dec 11, 2015, 4:41 PM · Subject: The OpenAI Company
> Congratulations on a great beginning!
>
> We are outmanned and outgunned by a ridiculous margin by organizations you know well, but we have right on our side and that counts for a lot. I like the odds.
>
> Our most important consideration is recruitment of the best people. The output of any company is the vector sum of the people within it. If we are able to attract the most talented people over time and our direction is correctly aligned, then OpenAI will prevail.
>
> To this end, please give a lot of thought to who should join. If I can be helpful with recruitment or anything else, I am at your disposal. I would recommend paying close attention to people who haven't completed their grad or even undergrad, but are obviously brilliant. Better to have them join before they achieve a breakthrough.
>
> Looking forward to working together,
>
> Elon

^full-e5

> [!note]- 中文（整封）
> 祝贺有个好开头！
>
> 我们在人数和火力上都被你们熟悉的那些机构甩开了荒唐的差距，但正义在我们这边，这一点很有分量。我喜欢这个胜算。
>
> 我们最重要的考虑是招到最好的人。任何公司的产出，都是里面所有人的向量和。只要我们能一直吸引最有才华的人，而且方向对齐，OpenAI 就会胜出。
>
> 为此，请好好想想谁应该加入。招人或者别的事，只要我帮得上，随时吩咐。我建议特别留意那些研究生甚至本科还没读完、但明显极有天赋的人。最好在他们做出突破之前就把人招进来。
>
> 期待一起共事。
>
> **生词**：vector sum（向量和：方向一致才会相加，方向相反会抵消）· prevail（获胜）· to this end（为此）· at your disposal（任你差遣）

#### Breakdown 拆解

*"Congratulations on a great beginning!"*

*"We are outmanned and outgunned by a ridiculous margin by organizations you know well…"*

*"I like the odds."*

**Words.** *outmanned and outgunned*（人比对方少、枪比对方少，寡不敌众）: military language. *margin*（差距）. *odds*（胜算）.

**What the language does.** This is a rallying speech. The *we* here is **inclusive**（包括听话人的）: Musk puts himself in the same small army as the researchers. Admitting weakness (*outgunned*) and then saying *"I like the odds"* is a familiar heroic structure — compare a coach before a final. It builds positive face for the whole group. See [[Inclusive and exclusive we]].

> [!note]- 中文
> "祝贺有个好开头！""我们在人数和火力上都被你们熟悉的那些机构甩开了荒唐的差距……""我喜欢这个胜算。"
>
> 典型的动员讲话。这里的 we 是包括听话人的"咱们"：Musk 把自己放进研究员这支小部队里。先承认弱（寡不敌众），再说"我喜欢这个胜算"，是熟悉的英雄叙事结构，像决赛前的教练。它给整个团队撑面子。

### E6 · Sutskever → Musk, Altman, Brockman, Jan 2, 2016 · on being "open"

#### Full text 原文

> [!quote] Sutskever → Musk, Altman, Brockman · Jan 2, 2016, 9:06 AM · Subject: Fwd: congrats on the falcon 9
> The article is concerned with a hard takeoff scenario: if a hard takeoff occurs, and a safe AI is harder to build than an unsafe one, then by opensorucing [sic] everything, we make it easy for someone unscrupulous with access to overwhelming amount of hardware to build an unsafe AI, which will experience a hard takeoff.
>
> As we get closer to building AI, it will make sense to start being less open. The Open in openAI means that everyone should benefit from the fruits of AI after its [sic] built, but it's totally OK to not share the science (even though sharing everything is definitely the right strategy in the short and possibly medium term for recruitment purposes).

^full-e6

> [!quote] Musk → Sutskever · Jan 2, 2016, 9:11 AM
> Yup

> [!note]- 中文（整封）
> 那篇文章担心的是"硬起飞"的情形：如果发生硬起飞，而安全的 AI 又比不安全的 AI 更难造，那么我们把一切都开源，就等于让某个没有底线、又有海量硬件的人很容易造出不安全的 AI，然后它就会硬起飞。
>
> 离做出 AI 越近，就越应该开始不那么开放。OpenAI 里的 Open 是说，AI 做出来后人人都应受益于它的成果，但完全可以不公开科学本身（尽管从招人的角度看，在短期、可能还有中期，全部公开肯定是对的策略）。
>
> Musk："嗯。"
>
> **生词**：hard takeoff（硬起飞：AI 能力在极短时间内爆发式增长）· scenario（情形，设想）· unscrupulous（没有底线的）· overwhelming（压倒性的，海量的）

> [!quote]- 背景原文：引出这段对话的那封提醒信（选读）
> **[name redacted] → Musk · Jan 2, 2016, 10:12 AM CST · Subject: congrats on the falcon 9**（Musk 当天早上 8:18 转发给 Altman、Sutskever、Brockman）
>
> Hi Elon
>
> Happy new year to you, ██████!
>
> Congratulations on landing the Falcon 9, what an amazing achievement. Time to build out the fleet now!
>
> I've seen you (and Sam and other OpenAI people) doing a lot of interviews recently extolling the virtues of open sourcing AI, but I presume you realise that this is not some sort of panacea that will somehow magically solve the safety problem? There are many good arguments as to why the approach you are taking is actually very dangerous and in fact may increase the risk to the world. Some of the more obvious points are well articulated in this blog post, that I'm sure you've seen, but there are also other important considerations: [link to the blog post "Should AI Be Open?"]
>
> I'd be interested to hear your counter-arguments to these points.
>
> Best,
> ████
>
> **中文**：Elon 你好，新年快乐！祝贺猎鹰 9 号着陆成功，太了不起了，现在该扩建机队了！最近看到你（还有 Sam 和 OpenAI 的其他人）接受了很多采访，大赞开源 AI 的好处，不过我想你应该明白，这不是什么能神奇地解决安全问题的万灵药吧？有很多很好的论据说明，你们的做法其实非常危险，实际上可能增加世界面临的风险。比较明显的几点，这篇博客讲得很清楚，你肯定看过了，不过还有别的重要考虑。很想听听你对这些观点的反驳。
>
> **生词**：extol the virtues of（大赞……的好处）· presume（料想）· panacea（万灵药）· articulate（清楚地表达）

> [!tip]- 读法：这封提醒信本身就是"客气地吵架"
> 先祝贺新年和火箭（夸），再用 I presume you realise that… 提出批评：字面是"我想你应该明白"，意思是"你怎么连这都没想到"。最后 I'd be interested to hear your counter-arguments 是客气的挑战。和 [[Praise before but]]、[[Questions that accuse]] 是同一套手法。

#### Breakdown 拆解

Someone had forwarded Musk a warning that open-sourcing powerful AI could be dangerous. Sutskever replied:

*"As we get closer to building AI, it will make sense to start being less open."*

*"The Open in openAI means that everyone should benefit from the fruits of AI after its [sic] built, but it's totally OK to not share the science…"*

Musk's whole reply: *"Yup"*.

**What the language does.**
- *it will make sense to* is a soft way of saying "we should". The subject is *it*, not *we* — nobody is the agent of the decision.
- The sentence **redefines a word**: *"The Open in openAI means…"*. Defining a key word is a powerful move, because whoever controls the definition controls the argument. Note *totally OK*: a casual booster that makes a big change sound small.
- *"Yup"*: agreement in one syllable. In 2024 OpenAI quoted this exchange in its own blog post.

> [!note]- 中文
> "离做出 AI 越近，就越应该开始不那么开放。""OpenAI 里的 Open 是说，AI 做出来后人人都应受益于它的成果，但完全可以不公开科学本身……"Musk 的回复只有一个词："嗯"。
>
> it will make sense to 是"我们应该"的软说法，主语是 it 不是 we，决定没有施事者。这句话**重新定义了一个词**：谁掌握定义，谁就掌握争论。totally OK 是随意的强化，把大变化说得像小事。

### E7 · Two short threads, 2016: money and Microsoft

#### Full text 原文 ①：薪酬

> [!quote] Brockman → Musk (cc Altman) · Feb 21, 2016, 11:34 AM · Subject: compensation framework
> Hi all,
>
> We're currently doing our first round of full-time offers post-founding. It's obviously super important to get these right, as the implications are very long-term. I don't yet feel comfortable making decisions here on my own, and would love any guidance.
>
> Here's what we're currently doing:
>
> Founding team: \$275k salary + 25bps of YC stock
> \- Also have option of switching permanently to \$125k annual bonus or equivalent in YC or SpaceX stock. I don't know if anyone's taken us up on this.
>
> New offers: \$175k annual salary + \$125k annual bonus || equivalent in YC or SpaceX stock. Bonus is subject to performance review, where you may get 0% or significantly greater than 100%.
>
> Special cases: gdb + Ilya + Trevor
>
> The plan is to keep a mostly flat salary, and use the bonus multiple as a way to reward strong performers.
>
> Some notes:
> \- We use a 20% annualized discount for the 8 years until the stock becomes liquid, the \$125k bonus equates to 12bps in YC. So the terminal value is more like \$750k. This number sounds a lot more impressive, though obviously it's hard to value exactly.
> \- The founding team was initially offered \$175k each. The day after the lab launched, we proactively increased everyone's salary by \$100k, telling them that we are financially committed to them as the lab becomes successful, and asking for a personal promise to ignore all counteroffers and trust we'll take care of them.
> \- We're currently interviewing Ian Goodfellow from Brain, who is one of the top 2 scientists in the field we don't have (the other being Alex Graves, who is a DeepMind loyalist). He's the best person on Brain, so Google will fight for him. We're grandfathering him into the founding team offer.
>
> Some salary datapoints:
> \- John was offered \$250k all-in annualized at DeepMind, thought he could negotiate to \$300k easily.
> \- Wojciech was verbally offered ~\$1.25M/year at FAIR (no concrete letter though)
> \- Andrew Tulloch is getting \$800k/year at FB. (A lot is stock which is vesting.)
> \- Ian Goodfellow is currently getting \$165k cash + \$600k stock/year at Google.
> \- Apple is a bit desperate and offering people \$550k cash (plus stock, presumably). I don't think anyone good is saying yes.
>
> Two concrete candidates that are on my mind:
> \- Andrew is very close to saying yes. However, he's concerned about taking such a large paycut.
> \- Ian has stated he's not primarily concerned with money, but the Bay Area is expensive / wants to make sure he can buy a house. I don't know what will happen if/when Google starts throwing around the numbers they threw at Ilya.
>
> My immediate questions:
> 1. I expect Andrew will try to negotiate up. Should we stick to his offer, and tell him to only join if he's excited enough to take that kind of paycut (and that others have left more behind)?
> 2. Ian will be interviewing + (I'm sure) getting an offer on Wednesday. Should we consider his offer final, or be willing to slide depending on what Google offers?
> 3. Depending on the answers to 1 + 2, I'm wondering if this flat strategy makes sense. If we keep it, I feel we'll have to really sell people on the bonus multiplier. Maybe one option would be using a signing bonus as a lever to get people to sign?
> 4. Very secondary, but our intern comp is also below market: \$9k/mo. (FB offers \$9k + free housing, Google offers like \$11k/mo all-in.) Comp is much less important to interns than to FT people, since the experience is primary. But I think we may have lost a candidate who was on the edge to this. Given the dollar/hour is so much lower than for FT, should we consider increasing the amount?
>
> I'm happy to chat about this at any time.
>
> \- gdb

^full-e7a

> [!quote] Musk → Brockman (cc Altman) · Feb 22, 2016, 12:09 AM
> We need to do what it takes to get the top talent. Let's go higher. If, at some point, we need to revisit what existing people are getting paid, that's fine.
>
> Either we get the best people in the world or we will get whipped by Deepmind.
>
> Whatever it takes to bring on ace talent is fine by me.
>
> Deepmind is causing me extreme mental stress. If they win, it will be really bad news with their one mind to rule the world philosophy. They are obviously making major progress and well they should, given the talent level over there.

> [!quote] Brockman → Musk (cc Altman) · Feb 22, 2016, 12:21 AM
> Read you loud and clear. Sounds like a plan. Will plan to continue working with sama on specifics, but let me know if you'd like to be kept in the loop.
>
> \- gdb

> [!tip] 这封可以速读
> Brockman 那封一大半是工资数字，扫一眼就行。慢读三处：第一段（求指导）、My immediate questions 的四个问题（全是 Should we…?）、Musk 的回复。

> [!note]- 中文（整封）
> **Brockman**：大家好，我们正在发成立后的第一轮全职录用。这件事显然非常要紧，因为影响很长远。我还不太敢自己在这里做决定，很希望得到指导。
>
> 目前的做法：创始团队是 27.5 万美元年薪＋0.25% 的 YC 股票，也可以选择永久换成 12.5 万年度奖金，或等值的 YC、SpaceX 股票，不知道有没有人选。新录用的人是 17.5 万年薪＋12.5 万年度奖金，或等值股票；奖金看绩效，可能是 0，也可能远超 100%。特例：gdb、Ilya、Trevor。思路是工资基本拉平，用奖金倍数奖励表现好的人。
>
> 几点说明：股票要 8 年才能变现，按每年 20% 折算，12.5 万奖金相当于 YC 的 0.12%，所以最终价值更接近 75 万，这个数字听着厉害得多，虽然很难准确估值。创始团队最初每人 17.5 万，实验室成立第二天，我们主动给每人涨了 10 万，告诉他们实验室成功了我们会在经济上对他们负责，并请他们个人承诺：不理会别家的挽留报价，相信我们会照顾好他们。我们正在面试谷歌大脑的 Ian Goodfellow，他是这个领域里我们还没拿到的最顶尖的两位科学家之一（另一位是 Alex Graves，他死忠 DeepMind）。他是谷歌大脑最强的人，谷歌一定会抢，我们会按创始团队的老条件给他。
>
> （接着是几个人在别家的薪酬数据，和两位候选人的情况：一位快答应了，但担心降薪太多；一位说钱不是首要的，但湾区太贵，想确保买得起房。）
>
> 我眼下的问题：1. 我估计 Andrew 会往上谈。我们要不要坚持原报价，告诉他只有兴奋到愿意接受这种降薪才来（别人放弃的更多）？2. Ian 周三面试，（我确定）会拿到录用。这个报价算最终价，还是看谷歌出多少可以浮动？3. 取决于前两个答案，我在想这种拉平的策略到底合不合理。要保留它，就得好好推销奖金倍数。也许可以用签约奖金当杠杆？4. 很次要：我们实习生的报酬也低于市价，每月 9 千……要不要考虑提高？随时乐意聊。
>
> **Musk**：我们得不惜代价拿到顶尖人才。往高了给。将来要是需要重新看看现有员工的工资，也没问题。要么我们拿到全世界最好的人，要么被 DeepMind 打得落花流水。只要能招来王牌，怎样都行。DeepMind 让我精神压力极大。他们要是赢了，凭他们那套"一个头脑统治世界"的理念，会是非常坏的消息。他们显然进展很大，以那边的人才水平，也理应如此。
>
> **Brockman**：收到，清清楚楚。听起来是个计划。我会继续和 sama 敲定细节，如果你想随时知道进展就告诉我。
>
> **生词**：bps（basis points，万分之一；25bps＝0.25%）· liquid（可变现的）· counteroffer（挽留报价，还价）· loyalist（死忠）· grandfather sb into（按老条件对待某人）· paycut（降薪）· lever（杠杆，手段）· ace（王牌的）· keep sb in the loop（让某人随时知情）

#### Breakdown 拆解 ①

**Compensation, Feb 21–22, 2016.** Brockman asks Musk about salaries for new hires:

*"I don't yet feel comfortable making decisions here on my own, and would love any guidance."* ^negpol-oai-2

Musk replies just after midnight:

*"We need to do what it takes to get the top talent. Let's go higher."*

*"Either we get the best people in the world or we will get whipped by Deepmind."* ^eitheror-oai-1

Brockman, twelve minutes later:

*"Read you loud and clear. Sounds like a plan. Will plan to continue working with sama on specifics…"* ^dropsubj-oai-2

**Words.** *whipped*（被打得落花流水，口语）. *read you loud and clear*: radio language, "I hear you clearly" → "understood". *sama*: Altman's nickname and username.

**What the language does.**
- Brockman's *I don't yet feel comfortable…on my own* lowers himself (deference) and turns the question into a request for help. That is how you ask a superior to decide without saying "please decide".
- Musk's *Either…or* frames the situation as only two outcomes. It makes spending money feel unavoidable. See [[Either-or framing]].
- Brockman's reply has three sentences and no *I* at all: *(I) read you…*, *(It) sounds like…*, *(I) will plan…*. Dropping the subject makes the reply fast and cheerful, like a soldier answering an officer.

#### Full text 原文 ②：微软的算力合同

> [!quote] Altman → Musk (cc Teller) · Sep 16, 2016, 2:37 PM · Subject: MSFT hosting deal
> Here are the MSFT terms. \$60MM of compute for \$10MM, and input from us on what they deploy in the cloud. LMK if you have any feedback.
>
> Sam
>
> *（后面附了一份很长的合同条款，和语言分析无关，这里没有收。）*

^full-e7b

> [!quote] Musk → Altman (cc Teller) · Sep 16, 2016, 3:10 PM
> This actually made me feel nauseous. It sucks and is exactly what I would expect from them.
>
> > **Evaluation, Evangelization, and Usage of CNTK v2, Azure Batch and HD-Insight:** OpenAI will evaluate CNTK v2, Azure Batch, and HD-Insight for their research, provide feedback on how Microsoft can improve these products. OpenAI will work with Microsoft to evangelize these products to their research and developer ecosystems, and evangelize Microsoft Azure as their preferred public cloud provider. At their sole discretion, and as it makes sense for their research, OpenAI will adopt these products
>
> Let's just say that we are willing to have Microsoft donate spare computing time to OpenAI and have that be known, but we want do [sic] any contract or agree to "evangelize". They can turn us off at any time and we can leave at any time.

> [!quote] Altman → Musk (cc Teller) · Sep 16, 2016, 3:33 PM
> I had the same reaction after reading that section and they've already agreed to drop.
>
> We had originally just wanted space cycles [sic] donated but the team wanted more certainty that capacity will be available. But I'll work with MSFT to make sure there are no strings attached

> [!quote] 这条线的后续四封（Sep 16–21, 2016）
> **Musk → Altman, Sep 16:** We should just do this low key. No certainty either way. No contract.
>
> **Altman → Musk, Sep 16, 6:45 PM:** ok will see how much \$ I can get in that direction.
>
> **Teller → Musk, Sep 20, 8:05 PM:** Microsoft is now willing to do the agreement for a full \$50m with "good faith effort at OpenAI's sole discretion" and full mutual termination rights at any time. No evangelizing. No strings attached. No looking like lame Microsoft marketing pawns. Ok to move ahead?
>
> **Musk → Teller, Sep 21, 12:09 AM:** Fine by me if they don't use this in active messaging. Would be worth way more than \$50M not to seem like Microsoft's marketing bitch.

> [!note]- 中文（整封）
> **Altman**：这是微软的条款。1000 万美元买 6000 万美元的算力，外加我们对他们云上部署什么提意见。有意见告诉我。
>
> **Musk**：这真让我恶心。烂透了，正是我对他们的预期。（引用条款：OpenAI 要评估微软的几款产品、反馈改进意见，和微软一起向自己的研究和开发者圈子"布道"这些产品，并宣传 Azure 是首选公有云；是否采用由 OpenAI 自行决定。）我们就说：愿意让微软把闲置算力捐给 OpenAI，也可以让外界知道，但我们**不会**签任何合同，也不同意替他们"布道"。他们随时可以关掉我们，我们随时可以走。
>
> （原文写的是 we want do any contract，从上下文看是 we won't do 的笔误，这是**我的判断**。下一封的 space cycles 应该是 spare cycles，"闲置算力"。）
>
> **Altman**：我读到那部分时也是同样的反应，他们已经同意删掉了。我们本来只想要他们捐点闲置算力，但团队希望算力更有保证。不过我会跟微软谈，确保不附带任何条件。
>
> **后续** — Musk：我们低调点做就好。两边都不保证。不签合同。/ Altman：好，我看看照这个方向能拿到多少钱。/ Teller：微软现在愿意按整整 5000 万美元签，条件是"由 OpenAI 自行决定的善意努力"，双方随时可以终止。不用布道，不附带条件，不会看起来像微软蹩脚的营销棋子。可以推进吗？/ Musk：只要他们不拿这个主动宣传，我没意见。不显得像微软的营销婊子，这件事的价值远超 5000 万。
>
> **生词**：compute（名词，算力）· evangelize（布道，替产品大力宣传）· sole discretion（单方自行决定）· no strings attached（不附带条件）· low key（低调）· pawn（棋子，卒）· lame（蹩脚的）

#### Breakdown 拆解 ②

**Microsoft, Sep 16, 2016.** Altman forwards the terms of a computing deal: *"LMK if you have any feedback."* Musk replies:

*"This actually made me feel nauseous. It sucks and is exactly what I would expect from them."*

Altman, about twenty minutes later:

*"I had the same reaction after reading that section and they've already agreed to drop."* ^tokenagree-oai-1

**Words.** *nauseous*（恶心想吐的）. *It sucks*（很烂，口语，比较粗）. *LMK* = let me know.

**What the language does.** Altman does not defend the deal. He first **agrees with Musk's feeling** (*"I had the same reaction"*), which protects Musk's positive face, and then reports a fact that removes the problem (*"they've already agreed to drop"*). Agree with the emotion first, then move on with facts: we will see Altman do this again in 2022. In a later message Musk adds that he would not want OpenAI to look like Microsoft's "marketing b\*\*\*\*" — a very rude word, written to a close colleague. Rude words in private emails tell you about the relationship, not only the mood.

> [!note]- 中文
> **薪酬**：Brockman："我还不太敢自己在这里做决定，很希望得到指导。"Musk："我们得不惜代价拿到顶尖人才。往高了给。要么我们拿到全世界最好的人，要么被 DeepMind 打得落花流水。"Brockman："收到，清清楚楚。听起来是个计划。我会继续和 sama 敲定细节……"
>
> Brockman 先放低自己，把问题变成求助——这是不说"请您决定"却让上级决定的办法。Musk 的 Either…or 把局面框成只有两个结果，让花钱显得不可避免。Brockman 的回复三句都没有 I，省主语让回复又快又爽快，像士兵回答长官。
>
> **微软**：Altman 转来算力合同条款："有意见告诉我。"Musk："这真让我恶心。烂透了，正是我对他们的预期。"Altman："我读到那部分时也是同样的反应，他们已经同意删掉了。"
>
> Altman 不为合同辩护，先**认同对方的感受**（保住对方面子），再报一个让问题消失的事实。先同意情绪、再用事实往前走，2022 年 Altman 还会这么做。后来 Musk 还说不想让 OpenAI 看起来像微软的"营销婊子"——私人邮件里的脏话，说明的是关系，不只是情绪。

---

## Part 3 — 2017: the fight over control

> [!question] Before you read
> Two junior partners must tell two senior partners: "We don't trust you." What would you put *before* that sentence to make it survivable?
>
> > [!success]- 想好了再点开
> > 常见的几招：先认自己的错（"是我们没早说"）；先夸对方（"你是最好的合作者"）；把问题说成"结构""制度"的问题而不是"你这个人"的问题；最后要一个具体的、能做到的行动（"今天能见一面吗"）。*Honest Thoughts* 这四招全用上了。

By summer 2017, everyone agreed OpenAI needed a for-profit company to raise billions. The fight was about control of that company. The emails get shorter, sharper, and in one case much longer.

### E8 · Musk → Zilis (cc Teller), Aug 28, 2017 · *OpenAI notes*

#### Full text 原文

> [!quote] Zilis → Musk (cc Teller) · Aug 28, 2017, 12:01 AM · Subject: OpenAI notes
> Elon,
>
> As I'd mentioned, Greg had asked to talk through a few things this weekend. Ilya ended up joining, and they pretty much just shared all of what they are still trying to think through. This is the distillation of that random walk of a conversation... came down to 7 unanswered questions with their commentary below. Please note that I'm not advocating for any of this, just structuring and sharing the information I heard.
>
> **1. Short-term control structure?**
> \-Is the requirement for absolute control? They wonder if there is a scenario where there could be some sort of creative overrule provision if literally everyone else disagreed on direction (not just the three of them, but perhaps a broader board)?
>
> **2. Duration of control and transition?**
> \-\*The\* non-negotiable seems to be an ironclad agreement to not have any one person have absolute control of AGI if it's created. Satisfying this means a situation where, regardless of what happens to the three of them, it's guaranteed that power over the company is distributed after the 2-3 year initial period.
>
> **3. Time spent?**
> \-How much time does Elon want to spend on this, and how much time can he actually afford to spend on this? In what timeframe? Is this an hour a week, ten hours a week, something in between?
>
> **4. What to do with time spent?**
> \-They don't really know how he prefers to spend time at his other companies and how he'd want to spend his time on this. Greg and Ilya are confident they could build out SW / ML side of things pretty well. They are not confident on the hardware front. They seemed hopeful Elon could spend some time on that since that's where they are weak, but did want his help in all domains he was interested in.
>
> **5. Ratio of time spent to amount of control?**
> \-They are cool with less time / less control, more time / more control, but not less time / more control. Their fear is that there won't be enough time to discuss relevant contextual information to make correct decisions if too little time is spent.
>
> **6. Equity split?**
> \-Greg still instinctually anchored on equal split. I personally disagree with him on that instinct and he asked for and was receptive to hearing other things he could use to recalibrate his mental model.
> \-Greg noted that Ilya in some ways has contributed millions by leaving his earning potential on the table at Google.
> \-One concern they had was the proposed employee pool was too small.
>
> **7. Capitalization strategy?**
> \-Their instinct is to raise much more than \$100M out of the gate. They are of the opinion that the datacenter they need alone would cost that so they feel more comfortable raising more.
>
> **Takeaways:**
> Unsure if any of this is amenable but just from listening to all of the data points they threw out, the following would satisfy their current sticky points:
> \-Spending 5-10 hours a week with near full control, or spend less time and have less control.
> \-Having a creative short-term override just for extreme scenarios that was not just Greg / Sam / Ilya.
> \-An ironclad 2-3yr minority control agreement, regardless of the fates of Greg / Sam / Ilya.
> \-\$200M-\$1B initial raise.
> \-Greg and Ilya's stakes end up higher than 1/10 of Elon's but not significantly (this remains the most ambiguous).
> \-Increasing employee pool.

^full-e8

> [!quote] Musk → Zilis (cc Teller) · Aug 28, 2017, 12:08 AM
> This is very annoying. Please encourage them to go start a company. I've had enough.

> [!tip] 先看两个时间
> 长长一封转述 12:01 发出，三句话的回复 12:08 就到了。**七分钟**。

> [!note]- 中文（整封）
> **Zilis**：Elon，之前说过，Greg 约我这个周末聊几件事，后来 Ilya 也来了，他们基本上把还没想通的全讲了一遍。下面是那场漫无边际的谈话的提炼……归结为 7 个没答案的问题，附他们的说法。请注意，我不是在支持其中任何一条，只是把听到的信息整理一下转给你。
>
> 1\. **短期的控制结构？** 是要求绝对控制吗？他们想知道，如果真的其他所有人（不只他们三个，也许是更大的董事会）都不同意方向，能不能有某种有创意的否决条款？
> 2\. **控制多久、怎么过渡？** *唯一*没得谈的，似乎是一条铁板钉钉的协议：万一造出 AGI，任何一个人都不能对它有绝对控制。也就是说，不管他们三个将来怎样，2 到 3 年的初始期之后，公司的权力保证要分散。
> 3\. **投入多少时间？** Elon 想花多少时间，实际花得起多少？在什么时间段？一周一小时、十小时，还是中间？
> 4\. **时间花在什么上？** 他们不太清楚他在别的公司喜欢怎么花时间。软件和机器学习这边他们很有信心，硬件没有。硬件是他们的弱项，所以希望 Elon 能花点时间在那里，不过他感兴趣的所有领域都欢迎他帮忙。
> 5\. **时间和控制权的比例？** 时间少、控制少，可以；时间多、控制多，可以；时间少、控制多，不行。他们怕投入时间太少，就没有足够时间讨论背景信息、做出正确决定。
> 6\. **股权怎么分？** Greg 本能上还是锚定在平分。我个人不同意他这个直觉，他也主动问、并且愿意听别的参照，好重新校准想法。Greg 提到，Ilya 放弃了在谷歌能挣的钱，某种意义上等于贡献了几百万。他们还担心员工股权池太小。
> 7\. **融资策略？** 他们的直觉是一开始就融远超 1 亿美元，因为光是需要的数据中心就要这个数。
>
> **小结**：不确定这些能不能接受，但就我听到的，下面几条能解决他们目前卡住的点：每周花 5 到 10 小时、接近完全控制，或者少花时间、少控制；有一个只用于极端情况的短期否决机制，不只靠 Greg、Sam、Ilya；一份铁板钉钉的 2 到 3 年后转为少数控制的协议，不管这三个人命运如何；首轮融 2 亿到 10 亿；Greg 和 Ilya 的股份最终比 Elon 的十分之一高一点，但不多（这条最模糊）；扩大员工池。
>
> **Musk**：这很烦人。请鼓励他们自己去开一家公司吧。我受够了。
>
> **生词**：distillation（提炼）· advocate for（主张，支持）· overrule provision（否决条款）· ironclad（铁板钉钉的）· anchored on（锚定在）· leave … on the table（放弃本可拿到的好处）· out of the gate（一开始就）· amenable（可接受的；标准用法多指人"愿意听从的"）· sticky point（卡住的点）

#### Breakdown 拆解

Zilis had sent Musk a summary of what the others wanted, adding: *"Please note that I'm not advocating for any of this, just structuring and sharing the information I heard."* Musk replied:

*"This is very annoying. Please encourage them to go start a company. I've had enough."* ^bald-oai-1

**What the language does.**
- Zilis's line is a **disclaimer**（免责声明）: she separates the messenger from the message, to protect her own face. Messengers do this in every language (日语：「私が言ってるわけじゃないんですけど」).
- Musk's reply is bald on record — but notice who receives it. It goes to Zilis, not to the people it is about. Saying the harsh thing to a third party is itself a kind of distance: the targets hear it only if someone passes it on.
- *Please encourage them to go start a company*: the word *please* is there, but the content is a dismissal. *Please* alone does not make a sentence polite. See [[Bald on record]].

> [!note]- 中文
> Zilis 转述完别人的要求，加了一句："请注意，我不是在支持其中任何一条，只是把听到的信息整理一下转给你。"Musk 回："这很烦人。请鼓励他们自己去开一家公司吧。我受够了。"
>
> Zilis 那句是免责声明：把传话人和话分开，保自己的面子。Musk 的回复是直说，但注意收件人：他是对第三方说的，不是对当事人。对第三方说狠话本身就是一种距离。Please 在，内容却是打发人走——光有 please 不等于礼貌。

### E9 · Musk → Sutskever (cc Brockman), Sep 13, 2017 · *Re: Current State*

Musk sets out how the board of the new company would work. This is one of his longest emails, and it is full of hedges — the opposite of his usual style.

#### Full text 原文

> [!quote] Musk → Sutskever (cc Brockman) · Sep 13, 2017, 12:40 AM · Subject: Re: Current State
> Sounds good. The three common stock seats (you, Greg and Sam) should be elected by common shareholders. They will de facto be yours, but not in the unlikely event that you lose the faith of a huge percentage of common stockholders over time or step away from the company by choice.
>
> I think that the Preferred A investment round (supermajority me) should have the right to appoint four (not three) seats. I would not expect to appoint them immediately, but, like I said I would unequivocally have initial control of the company, but this will change quickly.
>
> The rough target would be to get to a 12 person board (probably more like 16 if this board really ends up deciding the fate of the world) where each board member has a deep understanding of technology, at least a basic understanding of AI and strong & sensible morals.
>
> Apart from the Series A four and the Common three, there would likely be a board member with each new lead investor/ally. However, the specific individual new board members can only be added if all but one existing board member agrees. Same for removing board members.
>
> There will also be independent board members we want to add who aren't associated with an investor. Same rules apply: requires all but one of existing directors to add or remove.
>
> I'm super tired and don't want to overcomplicate things, but this seems approx right. At the sixteen person board level, we would have 7/16 votes and I'd have a 25% influence, which is my min comfort level. That sounds about right to me. If everyone else we asked to join our board is truly against us, we should probably lose.
>
> As mentioned, my experience with boards (assuming they consist of good, smart people) is that they are rational and reasonable. There is basically never a real hardcore battle where an individual board vote is pivotal, so this is almost certainly (sure hope so) going to be a moot point.
>
> As a closing note, I've been really impressed with the quality of discussion with you guys on the equity and board stuff. I have a really good feeling about this.
>
> Lmk if above seems reasonable.
>
> Elon

^full-e9

> [!note]- 中文（整封）
> 听起来不错。三个普通股席位（你、Greg 和 Sam）应该由普通股股东选出。事实上它们就是你们的，除非发生不太可能的情况：你们随着时间推移失去了绝大部分普通股股东的信任，或者自己选择离开公司。
>
> 我认为优先股 A 轮（绝大多数是我）应该有权任命四个（不是三个）席位。我不打算马上任命他们，不过就像我说的，公司起步阶段我毫无疑问要有控制权，但这会很快改变。
>
> 大致目标是做到 12 人的董事会（如果这个董事会最后真的要决定世界的命运，可能更像 16 人），每位董事都要对技术有深刻理解，对 AI 至少有基本理解，并且有坚定而明智的道德观。
>
> 除了 A 轮的四席和普通股的三席，每来一个新的领投方或盟友，大概会加一位董事。不过，具体加谁，必须现有董事里最多只有一人反对才行。罢免董事也一样。
>
> 我们还会想加一些和投资方无关的独立董事，规则相同：增减都需要现有董事中除一人之外全部同意。
>
> 我超级累，不想把事情弄得太复杂，不过这样大概差不多。到 16 人董事会时，我们会有 16 票里的 7 票，我会有 25% 的影响力，这是我能接受的最低限度。我觉得差不多。如果我们请来的董事会其他人全都真心反对我们，那我们大概就该输。
>
> 前面说过，以我的经验，董事会（假设由优秀聪明的人组成）是理性讲道理的。基本上从来不会出现某一票起决定作用的硬仗，所以这几乎肯定（真希望如此）是个没有实际意义的问题。
>
> 最后说一句，你们在股权和董事会这些事上讨论的质量让我印象很深。我对这件事感觉非常好。上面这些你觉得合理的话告诉我。
>
> **生词**：common stock（普通股）· preferred（优先股）· supermajority（绝对多数）· appoint（任命）· lead investor（领投方）· all but one（除一个以外全部）· overcomplicate（弄得过于复杂）
>
> **先记住倒数第二段**：I have a really good feeling about this。七天后就是 E10 和 E11。

#### Breakdown 拆解

*"I would not expect to appoint them immediately, but, like I said I would unequivocally have initial control of the company, but this will change quickly."*

*"At the sixteen person board level, we would have 7⁄16 votes and I'd have a 25% influence, which is my min comfort level."* ^wei-oai-2

*"If everyone else we asked to join our board is truly against us, we should probably lose."*

*"There is basically never a real hardcore battle where an individual board vote is pivotal, so this is almost certainly (sure hope so) going to be a moot point."*

*"Lmk if above seems reasonable."*

**Words.** *unequivocally*（毫不含糊地，明确地）. *initial*（最初的）. *pivotal*（关键的，起决定作用的）. *moot point*（没有实际意义的问题，争了也白争）. *min comfort level* = minimum level I am comfortable with.

**What the language does.**
- The sentence about control has **two buts**: *"I would not expect…, but… I would unequivocally have initial control…, but this will change quickly."* A strong claim (*unequivocally… control*) is wrapped on both sides by reassurance. Read only the middle and you get the core.
- *we would have 7⁄16 votes and I'd have a 25% influence* — the pronoun jumps from *we* to *I* inside one sentence. *We* (Musk's side) has the votes; *I* has the influence.
- Hedges pile up exactly where the reader might be worried: *basically never*, *almost certainly*, *(sure hope so)*, *probably*. The bracket *(sure hope so)* is very human: a hedge on top of a hedge.
- The ending *Lmk if above seems reasonable* is negative politeness, inviting disagreement. But note *above*: the decision is already written; the reader is asked to check it, not to design it.

> [!note]- 中文
> "我不打算马上任命他们，不过就像我说的，公司起步阶段我毫无疑问要有控制权，但这会很快改变。""到 16 人董事会时，我们会有 16 票里的 7 票，我会有 25% 的影响力，这是我能接受的最低限度。""如果我们请来的董事会其他人全都真心反对我们，那我们大概就该输。""董事会里基本上从来不会出现某一票起决定作用的硬仗，所以这几乎肯定（真希望如此）是个没有实际意义的问题。""上面这些你觉得合理的话告诉我。"
>
> 关于控制权那句有**两个 but**：强硬的核心（毫无疑问要控制）被两边的安抚夹住，只读中间就是核心。7/16 票那句，代词在一句之内从 we 跳到 I：票是"我们"的，影响力是"我"的。弱化词恰好堆在读者可能担心的地方：basically never、almost certainly、（真希望如此）、probably。括号里的 sure hope so 很有人味：弱化上再加一层弱化。结尾"合理的话告诉我"是消极礼貌，邀请反对；但注意 above——决定已经写好了，请你检查，不是请你设计。

### E10 · Sutskever (with Brockman) → Musk and Altman, Sep 20, 2017 · *Honest Thoughts*

This is the centre of the whole collection. Two co-founders tell the two most powerful people in the company that they cannot fully trust either of them. OpenAI quoted parts of it in 2024; it was also an exhibit in the court case. Read it as a model of how to say something extremely face-threatening in writing.

#### Full text 原文

> [!quote] Sutskever → Musk, Altman (cc Brockman, Teller, Zilis) · Sep 20, 2017, 2:08 PM · Subject: Honest Thoughts
> Elon, Sam,
>
> This process has been the highest stakes conversation that Greg and I have ever participated in, and if the project succeeds, it'll turn out to have been the highest stakes conversation the world has seen. It's also been a deeply personal conversation for all of us.
>
> Yesterday while we were considering making our final commitment given the non-solicit agreement, we realized we'd made a mistake. We have several important concerns that we haven't raised with either of you. We didn't raise them because we were afraid to: we were afraid of harming the relationship, having you think less of us, or losing you as partners.
>
> There is some chance that our concerns will prove to be unresolvable. We really hope it's not the case, but we know we will fail for sure if we don't all discuss them now. And we have hope that we can work through them and all continue working together.
>
> **Elon:**
>
> We really want to work with you. We believe that if we join forces, our chance of success in the mission is the greatest. Our upside is the highest. There is no doubt about that. Our desire to work with you is so great that we are happy to give up on the equity, personal control, make ourselves easily firable — whatever it takes to work with you.
>
> But we realized that we were careless in our thinking about the implications of control for the world. Because it seemed so hubristic, we have not been seriously considering the implications of success.
>
> The current structure provides you with a path where you end up with unilateral absolute control over the AGI. You stated that you don't want to control the final AGI, but during this negotiation, you've shown to us that absolute control is extremely important to you.
>
> As an example, you said that you needed to be CEO of the new company so that everyone will know that you are the one who is in charge, even though you also stated that you hate being CEO and would much rather not be CEO.
>
> Thus, we are concerned that as the company makes genuine progress towards AGI, you will choose to retain your absolute control of the company despite current intent to the contrary. We disagree with your statement that our ability to leave is our greatest power, because once the company is actually on track to AGI, the company will be much more important than any individual.
>
> The goal of OpenAI is to make the future good and to avoid an AGI dictatorship. You are concerned that Demis could create an AGI dictatorship. So do we. So it is a bad idea to create a structure where you could become a dictator if you chose to, especially given that we can create some other structure that avoids this possibility.
>
> We have a few smaller concerns, but we think it's useful to mention it here:
>
> In the event we decide to buy Cerebras, my strong sense is that it'll be done through Tesla. But why do it this way if we could also do it from within OpenAI? Specifically, the concern is that Tesla has a duty to shareholders to maximize shareholder return, which is not aligned with OpenAI's mission. So the overall result may not end up being optimal for OpenAI.
>
> We believe that OpenAI the non-profit was successful because both you and Sam were in it. Sam acted as a genuine counterbalance to you, which has been extremely fruitful. Greg and I, at least so far, are much worse at being a counterbalance to you. We feel this is evidenced even by this negotiation, where we were ready to sweep the long-term AGI control questions under the rug while Sam stood his ground.
>
> **Sam:**
>
> When Greg and I are stuck, you've always had an answer that turned out to be deep and correct. You've been thinking about the ways forward on this problem extremely deeply and thoroughly. Greg and I understand technical execution, but we don't know how structure decisions will play out over the next month, year, or five years.
>
> But we haven't been able to fully trust your judgements throughout this process, because we don't understand your cost function.
>
> We don't understand why the CEO title is so important to you. Your stated reasons have changed, and it's hard to really understand what's driving it.
>
> Is AGI truly your primary motivation? How does it connect to your political goals? How has your thought process changed over time?
>
> **Greg and Ilya:**
>
> We had a fair share of our own failings during this negotiation, and we'll list some of them here (Elon and Sam, I'm sure you'll have plenty to add...):
>
> During this negotiation, we realized that we have allowed the idea of financial return 2-3 years down the line to drive our decisions. This is why we didn't push on the control — we thought that our equity is good enough, so why worry? But this attitude is wrong, just like the attitude of AI experts who don't think that AI safety is an issue because they don't really believe that they'll build AGI.
>
> We did not speak our full truth during the negotiation. We have our excuses, but it was damaging to the process, and we may lose both Sam and Elon as a result.
>
> There's enough baggage here that we think it's very important for us to meet and talk it out. Our collaboration will not succeed if we don't. Can all four of us meet today? If all of us say the truth, and resolve the issues, the company that we'll create will be much more likely to withstand the very strong forces it'll experience.
>
> \- Greg & Ilya

^full-e10

> [!warning]- 两个公开版本有几处不一样
> 上面按 LessWrong 整理的法庭证据版。OpenAI 官网 2024 年 12 月贴的同一封，有几处字词不同：
>
> | 这里（法庭证据整理版） | OpenAI 官网版 |
> |---|---|
> | making our final commitment **given** the non-solicit agreement | making our final commitment **(even** the non-solicit agreement**)** |
> | we can work through **them and all continue** working together | we can work through **them all and continue** working together |
> | your **judgements** | your **judgments** |
>
> 第一处意思有差别：前者是"在有不招揽协议的前提下"，后者是"连不招揽协议都（答应）"。我没能打开法庭 PDF 原件，**判断不了哪个是原样**。官网版还把几段排成了带圆点的列表，内容一样。

> [!note]- 中文（整封）
> Elon、Sam：
>
> 这个过程是 Greg 和我参与过的赌注最高的对话；如果项目成功，回头看它会是世界上赌注最高的对话。对我们所有人来说，它也是一场非常私人的对话。
>
> 昨天我们考虑在不招揽协议的前提下做最终承诺时，意识到我们犯了个错。我们有几个重要的担忧，没有对你们任何一位提过。我们没提，是因为我们怕：怕伤害关系，怕你们看轻我们，怕失去你们这两个合伙人。
>
> 我们的担忧有可能最后解决不了。我们真心希望不是这样，但我们知道，如果现在不一起谈，就一定会失败。我们也抱着希望：能把它们解决掉，大家继续一起干。
>
> **Elon：** 我们真的想和你一起干。我们相信联手的话，使命成功的机会最大。我们的上行空间最大。这一点毫无疑问。我们想和你合作的愿望强烈到愿意放弃股权、放弃个人控制、让自己随时可以被开除——只要能和你一起干，怎样都行。
>
> 但我们意识到，我们对控制权给世界带来的影响想得太草率了。因为这么想显得太狂妄，我们一直没有认真考虑"成功了会怎样"。
>
> 现行结构给了你一条路，让你最终对 AGI 拥有单方面的绝对控制。你说过你不想控制最终的 AGI，但在这次谈判中，你向我们表明了绝对控制对你极其重要。
>
> 举个例子，你说你必须当新公司的 CEO，好让所有人知道谁说了算，尽管你也说过你讨厌当 CEO，巴不得不当。
>
> 因此我们担心，随着公司真正接近 AGI，你会选择保留对公司的绝对控制，尽管你现在的意图相反。我们不同意你说的"我们随时能走就是我们最大的权力"，因为一旦公司真走上通往 AGI 的路，公司会比任何个人都重要得多。
>
> OpenAI 的目标是让未来变好、避免 AGI 独裁。你担心 Demis 会造出一个 AGI 独裁。我们也担心。所以，建一个你想当独裁者就能当的结构是个坏主意，尤其是我们完全可以建一个避免这种可能的结构。
>
> 还有几个小一点的担忧，我们觉得在这里提一下有用：
>
> 如果我们决定收购 Cerebras，我强烈感觉会通过特斯拉来做。但既然在 OpenAI 内部也能做，为什么要那样做呢？具体说，担忧在于特斯拉对股东负有责任，要让股东回报最大化，这和 OpenAI 的使命并不一致。所以最后的整体结果对 OpenAI 未必最优。
>
> 我们相信，非营利的 OpenAI 之所以成功，是因为你和 Sam 都在。Sam 真正起到了制衡你的作用，成果非常丰硕。Greg 和我，至少到目前为止，在制衡你这件事上差得多。我们觉得连这次谈判都能证明这一点：我们都准备把 AGI 长期控制权的问题扫到地毯下面了，Sam 却坚持了立场。
>
> **Sam：** Greg 和我卡住的时候，你总有答案，而且事后看来既深刻又正确。对这个问题该怎么往前走，你想得极深、极透。Greg 和我懂技术执行，但我们不知道架构上的决定在下个月、明年、五年后会怎样发展。
>
> 但在整个过程中，我们一直没能完全信任你的判断，因为我们不理解你的代价函数。
>
> 我们不理解 CEO 头衔为什么对你这么重要。你给的理由变过，很难真正理解背后的驱动是什么。
>
> AGI 真的是你的首要动机吗？它和你的政治目标有什么关系？你的想法是怎么随时间变化的？
>
> **Greg 和 Ilya：** 这次谈判里我们自己也有不少过失，下面列几条（Elon 和 Sam，我相信你们还能补充一大堆……）：
>
> 谈判中，我们意识到自己让"两三年后的经济回报"左右了决定。所以我们没有在控制权上坚持——我们想，股权已经够好了，何必操心？但这种态度是错的，就像有些 AI 专家不觉得 AI 安全是个问题，因为他们并不真的相信自己会造出 AGI。
>
> 谈判中我们没有把真话说全。我们有我们的借口，但这损害了整个过程，我们可能因此同时失去 Sam 和 Elon。
>
> 这里的包袱已经够多了，我们认为非常有必要见面把话说开。不说开，我们的合作不会成功。今天我们四个人能见一面吗？如果我们都说真话，把问题解决掉，我们要建的这家公司就更有可能扛住它将面对的那些非常强大的力量。
>
> **生词（拆解里没讲到的）**：unresolvable（无法解决的）· hubristic（狂妄的）· counterbalance（制衡者）· fruitful（成果丰硕的）· sweep sth under the rug（把问题藏起来）· stand one's ground（坚持立场）· play out（逐渐发展）· withstand（经受住）

#### Breakdown 拆解

The email has a clear shape:

```mermaid
graph TD
  A["Opening: Elon, Sam,"] --> B["Shared stakes<br>highest stakes conversation"]
  B --> C["Confession<br>we realized we'd made a mistake"]
  C --> D["Section Elon:<br>praise then But then concern"]
  D --> E["Smaller concerns<br>Cerebras and Tesla"]
  E --> F["Section Sam:<br>praise then But then questions"]
  F --> G["Section Greg and Ilya:<br>our own failings"]
  G --> H["Request<br>Can all four of us meet today?"]
```

#### Move 1 — Share the stakes, then confess

*"This process has been the highest stakes conversation that Greg and I have ever participated in, and if the project succeeds, it'll turn out to have been the highest stakes conversation the world has seen."*

*"Yesterday while we were considering making our final commitment given the non-solicit agreement, we realized we'd made a mistake."* ^confess-oai-1

*"We didn't raise them because we were afraid to: we were afraid of harming the relationship, having you think less of us, or losing you as partners."*

**Words.** *stakes*（赌注，利害）. *non-solicit agreement*（不招揽协议：离开后不能挖原公司的人）. *think less of sb*（看轻某人）.

**What the language does.** Before any criticism, the writers criticise *themselves*. A confession lowers the writer and makes the criticism that follows look honest, not aggressive. It also names the fifth choice from Part 0 — not saying the hard thing — and calls it a mistake. Look at *it'll turn out to have been*: a future perfect infinitive, imagining looking back from the future. It raises the stakes for everyone before the hard part begins. See [[Confession before criticism]].

> [!note]- 中文
> "这个过程是 Greg 和我参与过的赌注最高的对话；如果项目成功，回头看它会是世界上赌注最高的对话。""昨天我们考虑在不招揽协议的前提下做最终承诺时，意识到我们犯了个错。""我们没提，是因为我们怕：怕伤害关系，怕你们看轻我们，怕失去你们这两个合伙人。"
>
> 批评别人之前先批评自己。认错把写信人放低，让后面的批评显得是诚实，不是攻击。它还点名了第 0 部分的"第五种选择"——不说——并承认那是个错。it'll turn out to have been 是从未来回望的说法，在难听的话出现之前，先把所有人的赌注抬高。

#### Move 2 — Praise Elon, then *But*

*"We really want to work with you. We believe that if we join forces, our chance of success in the mission is the greatest. Our upside is the highest. There is no doubt about that."*

*"Our desire to work with you is so great that we are happy to give up on the equity, personal control, make ourselves easily firable — whatever it takes to work with you."*

*"But we realized that we were careless in our thinking about the implications of control for the world."* ^praisebut-oai-1

**Words.** *join forces*（联手）. *upside*（好的一面，潜在收益）. *firable*（可以被开除的，口语造词，词典常写 fireable）. *implications*（影响，后果）.

**What the language does.** Four short positive sentences, one of them a pure booster (*There is no doubt about that*). Then a long sentence of sacrifice: *happy to give up…whatever it takes*. Only after that comes *But*. And even then, the *But* sentence criticises the writers again (*we were careless*), not Musk. This is [[Praise before but]] in its strongest form.

#### Move 3 — Blame the structure, then name the behaviour

*"The current structure provides you with a path where you end up with unilateral absolute control over the AGI."* ^structure-oai-1

*"You stated that you don't want to control the final AGI, but during this negotiation, you've shown to us that absolute control is extremely important to you."* ^stated-oai-1

*"Thus, we are concerned that as the company makes genuine progress towards AGI, you will choose to retain your absolute control of the company despite current intent to the contrary."*

**Words.** *unilateral*（单方面的）. *absolute*（绝对的）. *retain*（保留）. *intent*（意图）. *to the contrary*（与此相反的）.

**What the language does.**
- The first sentence has a non-human subject: *The current structure provides you with a path*. The structure is the agent; Musk is only the receiver of a path. The fact that would hurt most — "you would control AGI" — is presented as a property of a design, which can be changed without anyone losing face. See [[Blame the structure, not the person]].
- The second sentence moves closer: *You stated… but… you've shown*. The verb *stated* puts distance between what Musk said and what the writers believe (compare [[Reporting verbs and stance]]: *stated* is "what you said", not "what is true"). *You've shown to us* presents the behaviour as evidence, not as an accusation.
- *Thus, we are concerned that…*: the criticism is about the future (*you will choose*), and it is framed as the writers' feeling (*we are concerned*), which nobody can argue with. They even add *despite current intent to the contrary* — giving Musk credit for his present intentions.

> [!note]- 中文
> "我们真的想和你一起干。我们相信联手的话，使命成功的机会最大。我们的上行空间最大。这一点毫无疑问。""我们想和你合作的愿望强烈到愿意放弃股权、放弃个人控制、让自己随时可以被开除——只要能和你一起干，怎样都行。""但我们意识到，我们对控制权给世界带来的影响想得太草率了。"
>
> "现行结构给了你一条路，让你最终对 AGI 拥有单方面的绝对控制。""你说过你不想控制最终的 AGI，但在这次谈判中，你向我们表明了绝对控制对你极其重要。""因此我们担心，随着公司真正接近 AGI，你会选择保留对公司的绝对控制，尽管你现在的意图相反。"
>
> 先四句短的正面话，其中一句纯强化（毫无疑问），再一长句"牺牲"，然后才是 But。连 But 那句批评的也还是自己（我们太草率）。接着：第一句主语是"结构"，不是人——最伤人的事实（"你会控制 AGI"）被说成一个设计的属性，改设计谁也不丢脸。第二句靠近一步：You stated… but… you've shown。stated 把"你说的"和"我们信的"拉开距离；you've shown to us 把行为当证据，不当指控。第三句批评的是**将来**（you will choose），而且框成写信人的感受（we are concerned），这没法反驳；还加上 despite current intent to the contrary，承认对方**现在**的意图是好的。

**A syntax tree for the longest sentence in this part:**

```mermaid
graph TD
  S["Thus, we are concerned that … contrary."] --> M["主干：we are concerned"]
  S --> T["that 从句：担心的内容"]
  T --> W["时间状语：as the company makes genuine progress towards AGI"]
  T --> C["核心：you will choose to retain your absolute control of the company"]
  T --> D["让步：despite current intent to the contrary"]
  C --> C1["choose to retain：选择保留"]
  C --> C2["your absolute control of the company：宾语"]
```

> [!tip] 读法
> 主干只有三个词 *we are concerned*。真正的内容在 that 后面，而 that 后面又被 as… 和 despite… 前后夹住。**先盖住 as 和 despite 两块，读中间**：you will choose to retain your absolute control。这跟 E9 里 Musk 那句"两个 but 夹核心"是同一种结构，只是方向相反：Musk 用安抚包住强硬，这里用公平包住批评。

#### Move 4 — Agree before disagreeing

*"We disagree with your statement that our ability to leave is our greatest power, because once the company is actually on track to AGI, the company will be much more important than any individual."*

*"The goal of OpenAI is to make the future good and to avoid an AGI dictatorship. You are concerned that Demis could create an AGI dictatorship. So do we."* ^wei-oai-3

*"So it is a bad idea to create a structure where you could become a dictator if you chose to, especially given that we can create some other structure that avoids this possibility."*

**Words.** *dictatorship*（独裁）. *Demis*: Demis Hassabis, head of Google DeepMind.

**What the language does.**
- *We disagree with your statement* is the only fully direct disagreement in the email. It is immediately followed by *because…*: a reason makes a disagreement feel less personal.
- *So do we.* Three words that put the writers on Musk's side — the shared enemy is "an AGI dictatorship", not Musk. Then the next sentence uses *you could become a dictator* — the hardest word in the email — but inside a conditional (*if you chose to*) and next to a solution (*we can create some other structure*). Hard word, soft grammar.

> [!note]- 中文
> "我们不同意你说的'我们随时能走就是我们最大的权力'，因为一旦公司真走上通往 AGI 的路，公司会比任何个人都重要得多。""OpenAI 的目标是让未来变好、避免 AGI 独裁。你担心 Demis 会造出一个 AGI 独裁。我们也担心。""所以，建一个你想当独裁者就能当的结构是个坏主意，尤其是我们完全可以建一个避免这种可能的结构。"
>
> We disagree with your statement 是全信唯一一句完全直接的反对，紧跟 because——给理由让反对显得不针对人。So do we 三个词把写信人放到 Musk 一边：共同的敌人是"AGI 独裁"，不是 Musk。下一句用了全信最重的词 dictator，却放在条件句里（如果你想的话），旁边还摆着解决办法。**词重，语法软。**

#### Move 5 — Praise Sam, then ask questions that accuse

*"When Greg and I are stuck, you've always had an answer that turned out to be deep and correct."*

*"But we haven't been able to fully trust your judgements throughout this process, because we don't understand your cost function."* ^costfn-oai-1

*"We don't understand why the CEO title is so important to you. Your stated reasons have changed, and it's hard to really understand what's driving it."*

*"Is AGI truly your primary motivation? How does it connect to your political goals? How has your thought process changed over time?"* ^question-oai-1

**Words.** *cost function*（代价函数，损失函数）: in machine learning, the number a system tries to make as small as possible; it defines what the system "wants". *judgement*（判断）. *motivation*（动机）.

**What the language does.**
- The same shape as Move 2: one sentence of strong praise (*always… deep and correct*), then *But*.
- *we don't understand your cost function* is a metaphor from the writers' own field. It means "we don't know what you are really trying to maximise". The metaphor makes a very personal doubt sound technical and neutral — a researcher's problem, not a moral charge. It is also **hedged by "understand"**: the problem is stated as *our* lack of understanding, not *your* hidden goal.
- *haven't been able to fully trust*: not *don't trust*, but *haven't been able to fully*. Three softeners (*been able to*, *fully*, present perfect = "so far") around the word *trust*.
- *Your stated reasons* — *stated* again, the same distancing verb used for Musk.
- Then three questions. They are not real requests for information; they express doubt. A question gives the listener a turn to answer, which is more polite than a statement — but the questions themselves (*Is AGI truly…?*) suggest the answer might be no. See [[Questions that accuse]].

> [!note]- 中文
> "Greg 和我卡住的时候，你总有答案，而且事后看来既深刻又正确。""但在整个过程中，我们一直没能完全信任你的判断，因为我们不理解你的代价函数。""我们不理解 CEO 头衔为什么对你这么重要。你给的理由变过，很难真正理解背后的驱动是什么。""AGI 真的是你的首要动机吗？它和你的政治目标有什么关系？你的想法是怎么随时间变化的？"
>
> 和第 2 步同一个形状：一句强烈的夸，然后 But。"我们不理解你的代价函数"是写信人本行的比喻：代价函数是机器学习系统想最小化的那个数，定义了系统"想要什么"。这个比喻把一个非常私人的怀疑说得像技术问题，而且用 understand 弱化了：问题被说成**我们**不理解，而不是**你**藏着目的。haven't been able to fully trust 不是 don't trust，trust 四周三层软化。Your stated reasons 又是 stated。最后三个问句不是真要信息，而是表达怀疑：问句把话轮让给对方，比陈述客气；但 Is AGI truly…? 本身暗示答案可能是"不是"。

#### Move 6 — Turn the criticism on yourself, then ask for one small action

*"We had a fair share of our own failings during this negotiation, and we'll list some of them here (Elon and Sam, I'm sure you'll have plenty to add…)"*

*"We did not speak our full truth during the negotiation."*

*"There's enough baggage here that we think it's very important for us to meet and talk it out. Our collaboration will not succeed if we don't. Can all four of us meet today?"* ^request-oai-1

**Words.** *a fair share of*（相当多的，不少）. *failings*（缺点，过失）. *baggage*（包袱，积怨）. *talk it out*（把话说开）.

**What the language does.**
- The section titled *Greg and Ilya:* treats the writers exactly like the other two: they also get a section, and their section is all criticism. This balance is a fairness signal.
- The bracket *(Elon and Sam, I'm sure you'll have plenty to add…)* is a small joke. Humour is positive politeness: it says "we are still on the same team". Notice the slip to *I'm sure* — the only place where one writer speaks alone in a section signed by both. (Earlier, in the Cerebras paragraph, Sutskever also writes *my strong sense*.)
- The email ends with the smallest possible request: *Can all four of us meet today?* After a long list of serious doubts, the action asked for is just a meeting. And *all four of us* is the most inclusive *we* in the whole collection.

> [!note]- 中文
> "这次谈判里我们自己也有不少过失，下面列几条（Elon 和 Sam，我相信你们还能补充一大堆……）""谈判中我们没有把真话说全。""这里的包袱已经够多了，我们认为非常有必要见面把话说开。不说开，我们的合作不会成功。今天我们四个人能见一面吗？"
>
> 写信人给自己也开了一节，而且这一节全是自我批评——平衡本身就是公平的信号。括号里的玩笑是积极礼貌，意思是"我们还是一个队的"。注意这里溜出一个 I'm sure：两人署名的信里，唯一一处单人发声（前面 Cerebras 那段也有 my strong sense）。信的结尾是最小的请求：今天见个面。列完一长串严重怀疑后，要的只是一次见面；all four of us 是整批邮件里范围最大的 we。

> [!abstract]- 语言学透镜：这封信里的弱化词和强化词，各用在哪
> 我把上面引到的句子里的弱化词和强化词分了一下（只算本篇引用的部分，**是我的分类**，不是统计软件算的）：
>
> | 用途 | 强化词 booster | 弱化词 hedge |
> |---|---|---|
> | 夸对方、说合作的好处 | There is no doubt about that、the greatest、the highest、always、deep and correct | — |
> | 说风险本身 | unilateral absolute control、extremely important、much more important | — |
> | 说对方这个人 | — | haven't been able to fully trust、we don't understand、it's hard to really understand、despite current intent to the contrary |
> | 说自己 | careless、did not speak our full truth、a fair share of our own failings | — |
>
> 规律很清楚：**夸人、说风险、批评自己时用力；说对方这个人时收力。**这正是布朗和莱文森说的：威胁越大，软化越多。这也解释了为什么这封信批评很重，读起来却不像吵架。

### E11 · Musk → Sutskever and Altman (cc others), the same afternoon — nine minutes later

#### Full text 原文

> [!quote] Musk → Sutskever (cc Altman, Brockman, Teller, Zilis) · Sep 20, 2017, 2:17 PM · Re: Honest Thoughts
> Guys, I've had enough. This is the final straw. Either go do something on your own or continue with OpenAI as a nonprofit. I will no longer fund OpenAI until you have made a firm commitment to stay or I'm just being a fool who is essentially providing free funding for you to create a startup. Discussions are over

^full-e11

> [!quote] Musk → Sutskever, Altman (cc Brockman, Teller, Zilis) · Sep 20, 2017, 3:08 PM
> To be clear, this is not an ultimatum to accept what was discussed before. That is no longer on the table.

> [!info]- 版本说明
> OpenAI 官网版在 Discussions are over 后面有句号，并且把后面两封（这封 To be clear 和 E12）的时间也都写成 9 月 20 日下午 2:17。这里按法庭证据整理版的时间。

#### Breakdown 拆解

*"Guys, I've had enough. This is the final straw."* ^bald-oai-2

*"Either go do something on your own or continue with OpenAI as a nonprofit."*

*"I will no longer fund OpenAI until you have made a firm commitment to stay or I'm just being a fool who is essentially providing free funding for you to create a startup."*

*"Discussions are over"*

And fifty minutes after that:

*"To be clear, this is not an ultimatum to accept what was discussed before. That is no longer on the table."* ^clear-oai-1

**Words.** *the final straw*（压垮骆驼的最后一根稻草）. *firm commitment*（明确的承诺）. *ultimatum*（最后通牒）. *on the table*（在谈判桌上的，可以谈的）.

**What the language does.**
- This is bald on record: short sentences, no praise, no hedges on the main point. After a long, careful letter, the shortness is itself the reply. *Guys* is a casual, group **vocative**（称呼语） — friendly in form, but here it signals "I'm addressing you as a group, not one by one".
- *Either… or…* again: two options, both decided by Musk.
- The one hedge, *essentially*, sits inside a sentence about Musk himself (*a fool who is essentially providing free funding*). He softens the insult to himself, not the message to them.
- The second email starts with **metadiscourse**（元话语） — words about one's own words: *To be clear*. It corrects a possible reading (*this is not an ultimatum to accept…*) and then removes the old offer (*no longer on the table*). *To be clear* almost always introduces something firm. See [[To be clear (metadiscourse)]].

> [!note]- 中文
> "伙计们，我受够了。这是最后一根稻草。要么你们自己去干点什么，要么作为非营利组织继续 OpenAI。在你们明确承诺留下之前，我不再给 OpenAI 出钱，否则我就是个傻子，基本上是在免费出钱让你们去创业。讨论结束。"五十分钟后："说清楚：这不是让你们接受之前谈的东西的最后通牒。那些已经不在桌上了。"
>
> 典型的直说：短句、不夸、主要观点不弱化。在一封长而小心的信之后，"短"本身就是回答。Guys 形式上很随意友好，这里却是"我把你们当一群人说话"。又是 Either…or，两个选项都由 Musk 定。唯一的弱化词 essentially 用在骂自己的那句里——他软化的是对自己的贬低，不是给对方的信息。第二封用元话语 To be clear 开头，纠正一种可能的理解，然后撤回旧条件。To be clear 后面几乎总是硬话。

### E12 · Altman → Musk and Sutskever, Sep 21, 2017

#### Full text 原文

> [!quote] Altman → Musk, Sutskever (cc Brockman, Teller, Zilis) · Sep 21, 2017, 9:17 AM · Re: Honest Thoughts
> i remain enthusiastic about the non-profit structure!

^full-e12

> [!info]- 版本说明
> OpenAI 官网版写的是大写的 *I remain*，法庭证据整理版是小写的 *i remain*。下面说到"小写"的分析，以整理版为准。

> [!quote]- 背景原文：第二天 Zilis 向 Musk 转述 Altman 的话（选读）
> **Zilis → Musk (cc Teller) · Sep 22, 2017, 5:54 PM · Subject: Non-profit**
>
> From Altman:
>
> **Structure:** Great with keeping non-profit and continuing to support it.
>
> **Trust:** Admitted that he lost a lot of trust with Greg and Ilya through this process. Felt their messaging was inconsistent and felt childish at times.
>
> **Hiatus:** Sam told Greg and Ilya he needs to step away for 10 days to think. Needs to figure out how much he can trust them and how much he wants to work with them. Said he will come back after that and figure out how much time he wants to spend.
>
> **Fundraising:** Greg and Ilya have the belief that 100's of millions can be achieved with donations if there is a definitive effort. Sam thinks there is a definite path to 10's of millions but TBD on more. He did mention that Holden was irked by the move to for-profit and potentially offered more substantial amount of money if OpenAI stayed a non-profit, but hasn't firmly committed. Sam threw out a \$100M figure for this if it were to happen.
>
> **Communications:** Sam was bothered by how much Greg and Ilya keep the whole team in the loop with happenings as the process unfolded. Felt like it distracted the team. On the other hand, apparently in the last day almost everyone has been told that the for-profit structure is not happening and he is happy about this at least since he just wants the team to be heads down again.
>
> Shivon
>
> **中文**：Altman 说——结构：保留非营利没问题，继续支持。信任：承认在这个过程中失去了对 Greg 和 Ilya 的很多信任，觉得他们说法前后不一，有时很幼稚。暂停：Sam 告诉两人他需要离开 10 天想一想，弄清楚能信任他们多少、还想和他们共事多少，之后再回来决定投入多少时间。筹款：Greg 和 Ilya 相信认真去做能靠捐款筹到几亿；Sam 认为几千万有明确的路，更多还不好说。他提到 Holden 对转向营利很恼火，如果 OpenAI 保持非营利，可能会给一笔更大的钱，但没有敲定；Sam 随口说了 1 亿这个数。沟通：Greg 和 Ilya 把过程中发生的事都告诉整个团队，这让 Sam 不舒服，觉得分散了团队的注意力。另一方面，最近一天几乎所有人都被告知营利结构不搞了，至少这点他高兴，因为他只想让团队重新埋头干活。
>
> **生词**：hiatus（暂停，间断）· TBD＝to be determined（待定）· irked（恼火的）· unfold（逐步展开）· heads down（埋头干活）

#### Breakdown 拆解

*"i remain enthusiastic about the non-profit structure!"* ^offrecord-oai-1

**What the language does.** One line, lowercase, with an exclamation mark. On the surface it is a happy, positive statement. Its function is **off record**: it tells everyone which option Altman chooses (stay non-profit, so no new company with the disputed control) without refusing anything or criticising anyone. *remain* is the key word: "I have not changed" — so the person who changed must be someone else. This is an implicature（会话含义）: the meaning is in what the reader works out, not in the words. Later, Zilis reported to Musk that Altman "admitted that he lost a lot of trust with Greg and Ilya through this process" — the private side of this cheerful public line.

> [!note]- 中文
> "我对非营利结构依然很有热情！"一行、小写、感叹号。表面上是一句开心的正面话，功能却是**暗示**：它告诉所有人 Altman 选哪条路（保持非营利，也就不存在有争议控制权的新公司），却没拒绝任何东西、没批评任何人。关键词是 remain："我没变"——那变了的就是别人。意思在读者推出来的东西里，不在字面上，这叫会话含义。后来 Zilis 告诉 Musk，Altman"承认在这个过程中失去了对 Greg 和 Ilya 的很多信任"——这是那句欢快公开话的私下一面。

---

## Part 4 — 2018–2019: leaving

> [!question] Before you read
> You think a project you funded will fail. You want to warn the team, and also protect your own reputation. Which two things would you say?
>
> > [!success]- 想好了再点开
> > 通常是：① 一个很强的判断（"照这样下去一定失败"），② 一句"我还是尊重你们"的缓冲，免得像是人身攻击。再加上一条退路："要么我们改，要么我退出。"下面 E13 正好是这个配方。

### E13 · Musk → Brockman, Sutskever, Altman, Jan 31, 2018 · *Top AI institutions today* — and Brockman's reply

#### Full text 原文

> [!quote] Musk → Brockman, Sutskever, Altman (cc Teller, Zilis) · Jan 31, 2018, 2:02 PM · Subject: Fwd: Top AI institutions today
> OpenAI is on a path of certain failure relative to Google. There obviously needs to be immediate and dramatic action or everyone except for Google will be consigned to irrelevance.
>
> I have considered the ICO approach and will not support it. In my opinion, that would simply result in a massive loss of credibility for OpenAI and everyone associated with the ICO. If something seems too good to be true, it is. This was, in my opinion, an unwise diversion.
>
> The only paths I can think of are a major expansion of OpenAI and a major expansion of Tesla AI. Perhaps both simultaneously. The former would require a major increase in funds donated and highly credible people joining our board. The current board situation is very weak.
>
> I will set up a time for us to talk tomorrow. To be clear, I have a lot of respect for your abilities and accomplishments, but I am not happy with how things have been managed. That is why I have had trouble engaging with OpenAI in recent months. Either we fix things and my engagement increases a lot or we don't and I will drop to near zero and publicly reduce my association. I will not be in a situation where the perception of my influence and time doesn't match the reality.

^full-e13

> [!quote] Brockman → Musk (cc Sutskever, Altman, [redacted], Zilis) · Jan 31, 2018, 10:56 PM
> Hi Elon,
>
> Thank you for the thoughtful note. I have always been impressed by your focus on the big picture, and agree completely we must change trajectory to achieve our goals. Let's speak tomorrow, any time 4p or later will work.
>
> My view is that the best future will come from a major expansion of OpenAI. Our goal and mission are fundamentally correct, and that will increasingly be a superpower as AGI grows near.
>
> **Fundraising**
>
> Our fundraising conversations show that:
> - Ilya and I are able to convince reputable people that AGI can really happen in the next ≤10 years
> - There's appetite for donations from those people
> - There's very large appetite for investments from those people
>
> I respect your decision on the ICO idea, which matches the evolution of our own thinking. Sam Altman has been working on a fundraising structure that does not rely on a public offering, and we will be curious to hear your feedback.
>
> Of the people we've been talking to, the following people are currently my top suggestions for board members. Would also love suggestions for your top picks not on this list, and we can figure out how to approach them.
> - [six names, all redacted]
>
> **The next 3 years**
>
> Over the next 3 years, we must build 3 things:
> - Custom AI hardware (such as [redacted] computer)
> - Massive AI data center (likely multiple revs thereof)
> - Best software team, mixing between algorithm development, public demonstrations, and safety
>
> We've talked the most about the custom AI hardware and AI data center. On the software front, we have a credible path (self-play in a competitive multiagent environment) which has been validated by Dota and AlphaGo. We also have identified a small but finite number of limitations in today's deep learning which are barriers to learning from human levels of experience. And we believe we uniquely are on trajectory to solving safety (at least in broad strokes) in the next three years.
>
> We would like to scale headcount in this way:
> - Beginning of 2017: ~40
> - End of 2018: 100
> - End of 2019: 300
> - End of 2020: 900
>
> ██████████████ [one passage blacked out]
>
> **Moral high ground**
>
> Our biggest tool is the moral high ground. To retain this, we must:
> - Try our best to remain a non-profit. AI is going to shake up the fabric of society, and our fiduciary duty should be to humanity.
> - Put increasing effort into the safety/control problem, rather than the fig leaf you've noted in other institutions. It doesn't matter who wins if everyone dies. Related to this, we need to communicate a "better red than dead" outlook — we're trying to build safe AGI, and we're not willing to destroy the world in a down-to-the-wire race to do so.
> - Engage with government to provide trusted, unbiased policy advice — we often hear that they mistrust recommendations from companies such as ████████.
> - Be perceived as a place that provides public good to the research community, and keeps the other actors honest and open via leading by example.
>
> **The past 2 years**
>
> I would be curious to hear how you rate our execution over the past two years, relative to resources. In my view:
> - Over the past five years, there have two major [sic] demonstrations of working systems: AlphaZero [DeepMind] and Dota 1v1 [OpenAI]. (There are a larger number of breakthroughs of "capabilities" popular among practitioners, the top of which I'd say are: ProgressiveGAN [NVIDIA], unsupervised translation [Facebook], WaveNet [DeepMind], Atari/DQN [DeepMind], machine translation [Ilya at Google — now at OpenAI], generative adversarial network [Ian Goodfellow at grad school — now at Google], variational autoencoder [Durk at grad school — now at OpenAI], AlexNet [Ilya at grad school — now at OpenAI].) We benchmark well on this axis.
> - We grew very rapidly in 2016, and in 2017 iterated to a working management structure. We're now ready to scale massively, given the resources. We lose people on comp currently, but pretty much only on comp. I've been resuming the style of recruiting I did in the early days, and believe I can exceed those results.
> - We have the most talent dense team in the field, and we have the reputation for it as well.
> - We don't encourage paper writing, and so paper acceptance isn't a measure we optimize. For the ICLR chart Andrej sent, I'd expect our (accepted papers)/(people submitting papers) to be the highest in the field.
>
> \- gdb

^full-e13b

> [!tip] 这封回信可以速读
> 慢读开头两段和 Moral high ground 那一节就够了，后面的技术清单跳过没关系。

> [!note]- 中文（整封）
> **Musk**：OpenAI 相对谷歌正走在必然失败的路上。显然需要立刻采取剧烈的行动，否则除了谷歌，所有人都会沦为无足轻重。
>
> 我考虑过 ICO（发行代币筹款）的办法，不会支持。在我看来，那只会让 OpenAI 和所有与 ICO 有关的人信誉大损。一件事好得不像真的，那它就不是真的。在我看来，这是一次不明智的分心。
>
> 我能想到的路只有两条：大幅扩张 OpenAI，和大幅扩张特斯拉 AI。也许两者同时。前者需要捐款大增，还要有信誉极高的人加入董事会。现在的董事会很弱。
>
> 我会约个时间明天谈。说清楚，我很尊重你们的能力和成就，但我对事情的管理方式不满意。这就是最近几个月我很难投入 OpenAI 的原因。要么我们把事情理顺，我的投入大幅增加；要么不理顺，我降到接近零，并公开减少我和它的关联。我不会让自己处在"外界以为的影响力和时间"和现实对不上的境地。
>
> **Brockman**：Elon 你好，谢谢你这封用心的信。我一直很佩服你着眼全局，也完全同意我们必须改变方向才能达成目标。明天聊吧，下午 4 点以后都行。
>
> 我的看法是，最好的未来来自 OpenAI 的大幅扩张。我们的目标和使命从根本上是对的，随着 AGI 临近，这会越来越成为一种超能力。
>
> **筹款**：我们的筹款谈话表明：Ilya 和我能让有声望的人相信 AGI 真的可能在 10 年内实现；这些人有捐款的意愿；这些人有非常大的投资意愿。我尊重你对 ICO 的决定，这和我们自己想法的变化一致。Sam Altman 在设计一个不靠公开发行的筹款结构，很想听听你的意见。在谈过的人里，下面几位是我目前最推荐的董事人选（六个名字都被涂掉）。也很希望听到你心里、这份名单之外的人选。
>
> **未来三年**：必须建三样东西：定制 AI 硬件；巨大的 AI 数据中心（可能要好几代）；最好的软件团队，兼顾算法、公开演示和安全。软件方面，我们有一条可信的路（在竞争性多智能体环境里自我对弈），已被 Dota 和 AlphaGo 验证。我们也找出了今天深度学习的少数几个局限。而且我们相信，未来三年只有我们走在解决安全问题（至少大体上）的轨道上。人数计划：2017 年初约 40，2018 年底 100，2019 年底 300，2020 年底 900。
>
> **道德高地**：我们最大的工具是道德高地。要保住它，必须：尽力保持非营利。AI 会动摇社会的结构，我们的受托责任应该是对全人类的。在安全和控制问题上投入越来越多，而不是像你指出的别家那样只拿来遮羞。如果所有人都死了，谁赢都没意义。与此相关，我们要传达"宁可输也不要死"的态度：我们想造安全的 AGI，不愿意为了抢在最后一刻冲线而毁掉世界。和政府打交道，提供可信、不偏不倚的政策建议。让人觉得我们为研究界提供公共利益，并以身作则让其他参与者保持诚实和开放。
>
> **过去两年**：很想知道，相对于资源，你给我们过去两年的执行打几分。在我看来：过去五年有两个重大的可运行系统演示，AlphaZero 和 Dota 1v1（后面是一长串技术突破的名字），这方面我们表现不错。2016 年我们增长很快，2017 年摸索出可行的管理结构，现在有资源就能大规模扩张。目前我们会因为薪酬丢人，但几乎只因为薪酬。我们的团队人才密度全行业最高，也有这个名声。我们不鼓励写论文，所以论文录用不是我们优化的指标。
>
> **生词**：consign to irrelevance（使沦为无足轻重）· ICO＝initial coin offering（首次代币发行）· credibility（信誉）· diversion（分心，岔路）· appetite for（对……的意愿）· rev（一代，一版）· in broad strokes（大体上）· moral high ground（道德高地）· fabric of society（社会结构）· fiduciary duty（受托责任）· fig leaf（遮羞布）· better red than dead（冷战口号"宁可赤化也不要死"，这里借指宁可输掉竞赛）· down-to-the-wire（拼到最后一刻的）

#### Breakdown 拆解

*"OpenAI is on a path of certain failure relative to Google."* ^boost-oai-1

*"If something seems too good to be true, it is."*

*"Either we fix things and my engagement increases a lot or we don't and I will drop to near zero and publicly reduce my association."*

*"To be clear, I have a lot of respect for your abilities and accomplishments, but I am not happy with how things have been managed."* ^praisebut-oai-2

**Words.** *certain failure*（必然的失败）. *engagement*（投入程度）. *association*（关联，挂名）. *accomplishments*（成就）.

**What the language does.**
- *certain* is a strong booster. Compare it with the hedges of E9: the same writer uses whichever tool fits the goal.
- *If something seems too good to be true, it is.* The usual proverb is "…it probably is". Dropping *probably* turns a warning into a certainty — a booster built by deleting a hedge.
- Another *Either… or*. This time *we* (the team) and *I* (Musk) are on different sides of the same sentence: *we fix things* → *my engagement increases*.
- The last sentence is the classic praise-then-but, introduced by *To be clear*. Here the praise comes *after* the criticism, to limit damage: "I'm criticising the management, not you as people."

Brockman's reply, the same night:

*"Thank you for the thoughtful note. I have always been impressed by your focus on the big picture, and agree completely we must change trajectory to achieve our goals."*

*"My view is that the best future will come from a major expansion of OpenAI."* ^tokenagree-oai-2

**Words.** *trajectory*（轨迹，走向）. *expansion*（扩张）.

**What the language does.** Brockman thanks, praises and agrees — completely — but only with the general point (*we must change trajectory*). Then *My view is that…* introduces his own different answer (expand OpenAI, not attach it to Tesla). This is **token agreement**（象征性同意）: agree on the level you can, disagree on the level that matters. Notice there is no *but*: he never says "I disagree". The new paragraph does the work of *but*. See [[Token agreement (agree with the feeling)]].

> [!note]- 中文
> Musk："OpenAI 相对谷歌正走在必然失败的路上。""一件事好得不像真的，那它就不是真的。""要么我们把事情理顺，我的投入大幅增加；要么不理顺，我降到接近零，并公开减少我和它的关联。""说清楚，我很尊重你们的能力和成就，但我对事情的管理方式不满意。"
>
> certain 是强化词，和 E9 的弱化对比：同一个人，哪个工具合适用哪个。俗语原本是"好得不像真的，那**大概**不是真的"，删掉 probably，警告变成断言——**删掉弱化词也是一种强化**。又一个 Either…or，这次 we（团队）和 I（Musk）在同一句的两边。最后一句是 To be clear 引出的"夸＋but"，这里夸放在批评**后面**，用来止损："我批评的是管理，不是你们这些人。"
>
> Brockman 当晚回复："谢谢你这封用心的信。我一直很佩服你着眼全局，也完全同意我们必须改变方向才能达成目标。""我的看法是，最好的未来来自 OpenAI 的大幅扩张。"
>
> 感谢、夸奖、同意——而且是"完全同意"——但只同意大方向。然后 My view is that… 引出他自己不同的答案（扩张 OpenAI，不是并进特斯拉）。这叫象征性同意：在能同意的层面同意，在要紧的层面不同意。全程没有 but，没说"我不同意"，新的一段起了 but 的作用。

### E14 · Musk → Sutskever and Brockman, Feb 1, 2018

#### Full text 原文

> [!quote] Musk → Sutskever, Brockman · Feb 1, 2018, 3:52 AM · Subject: Fwd: Top AI institutions today
> Andrej is exactly right. We may wish it otherwise, but, in my and Andrej's opinion, Tesla is the only path that could even hope to hold a candle to Google. Even then, the probability of being a counterweight to Google is small. It just isn't zero.

^full-e14

> [!quote]- 背景原文：他转发的 Karpathy 那封（选读，约 430 词）
> **Karpathy → Musk · Jan 31, 2018, 11:54 PM**
>
> Working at the cutting edge of AI is unfortunately expensive. For example, DeepMind's operating expenses in 2016 were at around \$250M USD (does not include compute). With their growing team today it might be ~0.5B/yr. But then Alphabet in 2016 reported ~20B net income so it's still fairly cheap even if DeepMind had no revenue of its own. In addition to DeepMind, Google also has Google Brain, Research, and Cloud. And TensorFlow, TPUs, and they own about a third of all research (in fact, they hold their own AI conferences).
>
> I also strongly suspect that compute horsepower will be necessary (and possibly even sufficient) to reach AGI. If historical trends are any indication, progress in AI is primarily driven by systems - compute, data, infrastructure. The core algorithms we use today have remained largely unchanged from the ~90s. Not only that, but any algorithmic advances published in a paper somewhere can be almost immediately re-implemented and incorporated. Conversely, algorithmic advances alone are inert without the scale to also make them scary.
>
> It seems to me that OpenAI today is burning cash and that the funding model cannot reach the scale to seriously compete with Google (an 800B company). If you can't seriously compete but continue to do research in open, you might in fact be making things worse and helping them out "for free", because any advances are fairly easy for them to copy and immediately incorporate, at scale.
>
> A for-profit pivot might create a more sustainable revenue stream over time and would, with the current team, likely bring in a lot of investment. However, building out a product from scratch would steal focus from AI research, it would take a long time and it's unclear if a company could "catch up" to Google scale, and the investors might exert too much pressure in the wrong directions.
>
> The most promising option I can think of, as I mentioned earlier, would be for OpenAI to attach to Tesla as its cash cow. I believe attachments to other large suspects (e.g. Apple? Amazon?) would fail due to an incompatible company DNA. Using a rocket analogy, Tesla already built the "first stage" of the rocket with the whole supply chain of Model 3 and its onboard computer and a persistent internet connection. The "second stage" would be a full self driving solution based on large-scale neural network training, which OpenAI expertise could significantly help accelerate. With a functioning full self-driving solution in ~2-3 years we could sell a lot of cars/trucks. If we do this really well, the transportation industry is large enough that we could increase Tesla's market cap to high O(~100K), and use that revenue to fund the AI work at the appropriate scale.
>
> I cannot see anything else that has the potential to reach sustainable Google-scale capital within a decade.
>
> \-Andrej
>
> **中文**：在 AI 最前沿干活，不幸很贵。比如 DeepMind 2016 年的运营开支约 2.5 亿美元（不含算力），以今天的团队规模可能每年 5 亿。但 Alphabet 2016 年净利润约 200 亿，所以就算 DeepMind 自己没有收入，也还算便宜。除了 DeepMind，谷歌还有 Google Brain、Research、Cloud、TensorFlow、TPU，全部研究里约三分之一是他们的。我也强烈怀疑，算力是达到 AGI 的必要条件（甚至可能是充分条件）。从历史趋势看，AI 的进步主要靠系统：算力、数据、基础设施。今天用的核心算法从 90 年代以来基本没变，而且论文里发表的任何算法进步几乎马上就能被重新实现和吸收。反过来，没有规模，光有算法进步是死的。在我看来，OpenAI 现在在烧钱，这种筹资模式达不到能和谷歌认真竞争的规模。如果没法认真竞争，却继续公开做研究，可能反而让事情更糟，等于免费帮他们，因为他们很容易照抄并大规模用上。转向营利也许能带来更可持续的收入，以现在的团队很可能引来大量投资。但从零做产品会分走研究的精力，要很久，而且不清楚一家公司能不能"追上"谷歌的规模，投资人也可能往错误的方向施压。我能想到最有希望的选择，前面提过，是 OpenAI 挂靠特斯拉，让它当摇钱树。用火箭打比方，特斯拉已经造好"第一级"（Model 3 的整条供应链、车载电脑和持续联网），"第二级"是靠大规模神经网络训练的完全自动驾驶，OpenAI 的专长能大大加速它。两三年内做出能用的完全自动驾驶，就能卖出很多车，用那笔收入在合适的规模上支持 AI。我看不到别的办法有潜力在十年内拿到可持续的、谷歌级别的资本。
>
> **生词**：cutting edge（最前沿）· net income（净利润）· conversely（反过来）· inert（惰性的，不起作用的）· burn cash（烧钱）· pivot（转向）· from scratch（从零开始）· exert pressure（施压）· cash cow（摇钱树）· analogy（类比）· market cap（市值）

> [!info]- 版本说明
> OpenAI 官网 2024 年 3 月版里，Andrej 的名字和前两句的 DeepMind 开支数字是涂掉的；法庭证据整理版里都有。这里按后者。

#### Breakdown 拆解

Musk forwards an email from Karpathy, who argued that attaching OpenAI to Tesla was the most promising way to get enough money. Musk's own lines on top:

*"Andrej is exactly right. We may wish it otherwise, but, in my and Andrej's opinion, Tesla is the only path that could even hope to hold a candle to Google."* ^concede-oai-1

*"Even then, the probability of being a counterweight to Google is small. It just isn't zero."*

**Words.** *hold a candle to*（比得上，多用于否定：not hold a candle to = 远远比不上）. *counterweight*（制衡力量）.

**What the language does.**
- *in my and Andrej's opinion* borrows authority: Musk's view now has a second owner, a respected researcher.
- *We may wish it otherwise, but…* is a concession that protects the readers' feelings: "I know you don't like this". Compare [[Concession then claim]].
- *small… It just isn't zero.* A very precise hedge — it lowers expectations and still keeps the argument alive.

> [!note]- 中文
> "Andrej 说得完全对。我们也许希望不是这样，但在我和 Andrej 看来，特斯拉是唯一一条有望和谷歌一较高下的路。""即便如此，成为谷歌制衡力量的概率也很小。只是不为零。"
>
> in my and Andrej's opinion 借了别人的权威：观点有了第二个主人。We may wish it otherwise, but… 是保护读者感受的让步："我知道你们不喜欢这个"。small… just isn't zero 是很精确的弱化：压低预期，又让论点活着。

### E15 · Musk → Sutskever and Brockman (cc Altman, Zilis), Dec 26, 2018 · *I feel I should reiterate*

#### Full text 原文

> [!quote] Musk → Sutskever, Brockman (cc Altman, Zilis) · Dec 26, 2018, 12:07 PM · Subject: I feel I should reiterate
> My probability assessment of OpenAI being relevant to DeepMind/Google without a dramatic change in execution and resources is 0%. Not 1%. I wish it were otherwise.
>
> Even raising several hundred million won't be enough. This needs billions per year immediately or forget it.
>
> Unfortunately, humanity's future is in the hands of [redacted]. [Link to article]
>
> ██████████████ [one passage blacked out]
>
> OpenAI reminds me of Bezos and Blue Origin. They are hopelessly behind SpaceX and getting worse, but the ego of Bezos has him insanely thinking that they are not!
>
> I really hope I'm wrong.
>
> Elon

^full-e15

> [!info]- 涂黑的地方
> 公开版涂掉了一个名字和一段话，我没有猜。OpenAI 两次公布涂掉的地方不一样：2024 年 3 月版在"in the hands of ……"后面留着一句 *And they are doing a lot more than this.*，但没显示 Bezos 那一段；2024 年 12 月版显示了 Bezos 那段，那一句的位置却是黑条。

> [!note]- 中文（整封）
> 我对 OpenAI 在执行和资源没有巨大变化的情况下还能和 DeepMind/谷歌相提并论的概率评估是 0%。不是 1%。我希望不是这样。
>
> 就算筹到几亿也不够。这需要每年几十亿，而且马上要，不然就算了。
>
> 不幸的是，人类的未来掌握在 [涂掉] 手里。[文章链接]
>
> OpenAI 让我想起贝索斯和蓝色起源。他们远远落后于 SpaceX，而且越来越糟，但贝索斯的自负让他疯了一样地以为没有！
>
> 我真心希望我错了。
>
> **生词**：hopelessly behind（落后得没救）· ego（自负，自尊心）· insanely（疯狂地）

#### Breakdown 拆解

*"My probability assessment of OpenAI being relevant to DeepMind/Google without a dramatic change in execution and resources is 0%. Not 1%. I wish it were otherwise."* ^regret-oai-1

*"This needs billions per year immediately or forget it."*

*"I really hope I'm wrong."*

**Words.** *reiterate*（重申）. *probability assessment*（概率评估）. *execution*（执行力）.

**What the language does.**
- The subject line is a hedge: *I feel I should reiterate*. It apologises for repeating, before repeating.
- *0%. Not 1%.* is a booster by correction: he denies a softer version nobody had suggested. Numbers sound objective, which makes a personal opinion feel like a measurement.
- *I wish it were otherwise* uses the past subjunctive (*were*). It frames bad news with regret: "I'm not happy to say this". The same structure softens rejection letters everywhere. See [[I wish it were otherwise (regret softener)]].
- *or forget it*: another bare either-or.
- *I really hope I'm wrong* closes with a hedge on the whole email. After 0%, he opens a small door.

> [!note]- 中文
> 主题行"我觉得应该再说一遍"本身就是弱化：重复之前先为重复道歉。"我对 OpenAI 在执行和资源没有巨大变化的情况下还能和 DeepMind/谷歌相提并论的概率评估是 0%。不是 1%。我希望不是这样。""这需要每年几十亿，而且马上要，不然就算了。""我真心希望我错了。"
>
> 0%. Not 1%. 是靠"纠正"来强化：否认一个没人提过的更软的说法。数字听着客观，让个人看法像测量结果。I wish it were otherwise 用虚拟语气 were，给坏消息套上遗憾的框："我也不想这么说"，拒信里到处都是这个结构。or forget it 又是光秃秃的二选一。结尾 I really hope I'm wrong 给整封信加一层弱化：说完 0%，再开一扇小门。

### E16 · Musk → Altman, Mar 11, 2019, after news of the capped-profit company

#### Full text 原文

> [!quote] Musk → Altman · Mar 11, 2019, 3:04 PM
> Please be explicit that I have no financial interest in the for-profit arm of OpenAI
>
> *（下面是他分享的 Bloomberg 新闻，标题：*AI Research Group Co-Founded by Elon Musk Starts For-Profit Arm*。新闻正文不收。）*

^full-e16

> [!quote] Altman → Musk · Mar 11, 2019, 3:11 PM
> on it

#### Breakdown 拆解

*"Please be explicit that I have no financial interest in the for-profit arm of OpenAI"*

Altman, seven minutes later: *"on it"*. ^shorthand-oai-1

**Words.** *explicit*（明确的，说清楚的）. *arm*（分支机构）.

**What the language does.** A request with *please*, but its content is about public image: make sure the world knows I am not part of this. Altman's *on it* (= "I'm on it, I'm handling it") is two lowercase words with no subject. Very fast compliance, very little warmth — or simply very busy people. We can't tell which from the text, and that is an honest limit of reading emails. See [[Email shorthand (lmk, fwiw, on it)]].

> [!note]- 中文
> "请明确说明我在 OpenAI 的营利部门没有任何经济利益。"Altman 七分钟后："在办"。
>
> 带 please 的请求，内容是公众形象："让外界知道我不在里面"。on it 是两个小写词、没主语：执行得很快，温度很低——或者只是两个很忙的人。从文字上分不出是哪一种，这是读邮件的诚实局限。

---

## Part 5 — Coda, October 2022: the text messages

> [!question] Before you read
> Someone accuses you of unfairness. You don't accept the accusation, but you want to stay on good terms. What is the first thing you say?
>
> > [!success]- 想好了再点开
> > 很多人会先说"我理解你的感受"或"这确实让人不舒服"——同意**感受**，不同意**事实**。下面 Altman 的第一句就是这样。

### E17 · Musk ↔ Altman, iMessage

#### Full text 原文

> [!quote] Musk → Altman · Oct 23, 2022, 3:06 AM · iMessage
> Elon here
>
> New Austin number
>
> I was disturbed to see OpenAI with a \$20B valuation. De facto. I provided almost all the seed, A and most of B round funding.
>
> [link to a news article: "OpenAI valued at nearly \$20 billion…"]
>
> This is a bait and switch

^full-e17

> [!quote] Altman's reply · Oct 23, 2022, 9:13 PM
> I agree this feels bad—we offered you equity when we established the cap profit, which you didn't want at the time but we are still very happy to do if you'd like.
>
> We saw no alternative to a structure change given the amount of capital we needed and still to preserve a way to 'give the AGI to humanity' other than the capped profit thing, which also lets the board cancel all equity if needed for safety.
>
> Fwiw I personally have no equity and never have. Am trying to navigate tricky tightrope the best I can and would love to talk about how it can be better any time you are free. Would also love to show you recent updates.

^full-e17b

> [!info]- 这条回复是怎么公开的
> 公开的不是 Altman 和 Musk 的聊天截图，而是 Altman 和 Zilis 的聊天。早上 8:07，Altman 把 Musk 的短信转给她，问 "what do you suggest"；她的建议是 "don't text back immediately"（别马上回）。晚上 9:13 他把上面这段**草稿**发给她看（"quick read if you have a second?"），10:50 说 "(i sent)"，并转来 Musk 的回复：*I will be in SF most of this week for the Twitter acquisition. Let's talk Tues or Wed.* 所以上面是草稿的文字，**发出去的那条是不是一字不差，公开材料里看不到**。
>
> 对学英语的人来说，这恰好是一条好消息：连他也要放一整天、找人看一遍，才发出这种回复。

> [!note]- 中文（整封）
> **Musk**：我是 Elon。奥斯汀的新号码。看到 OpenAI 估值 200 亿美元，我很不安。事实上（就是营利公司）。种子轮、A 轮和 B 轮的大部分钱几乎都是我出的。[新闻链接] 这是引诱调包。
>
> **Altman**：我同意这感觉很糟——我们成立利润有上限的公司时给过你股权，你当时不要，但如果你愿意，我们现在仍然很乐意给。考虑到我们需要的资金量，又想保留"把 AGI 交给全人类"的办法，除了利润有上限这个方案，我们看不到别的结构调整；而且它还允许董事会在安全需要时取消所有股权。顺便说一句，我个人没有股权，从来没有过。我在尽力走好这根很难走的钢丝，你什么时候有空，我都很想聊聊怎样能做得更好。也很想给你看看最近的进展。
>
> **生词**：capped profit（利润有上限）· preserve（保留）· navigate（设法应付）· tightrope（钢丝，走钢丝般的处境）

#### Breakdown 拆解

*"I was disturbed to see OpenAI with a $20B valuation. De facto. I provided almost all the seed, A and most of B round funding."*

*"This is a bait and switch"*

Altman's reply begins (the text is his draft, see the note above):

*"I agree this feels bad—we offered you equity when we established the cap profit, which you didn't want at the time but we are still very happy to do if you'd like."* ^tokenagree-oai-3

*"Fwiw I personally have no equity and never have."*

**Words.** *disturbed*（不安的，被惊扰的）. *de facto*（事实上的，拉丁语）. *seed, A, B round*（种子轮、A 轮、B 轮融资）. *bait and switch*（引诱调包：先用便宜的东西吸引你，再换成别的；也指一种违法的销售手法）. *Fwiw* = for what it's worth（不管有没有用，说一句）.

**What the language does.**
- Musk's *De facto.* is a one-word sentence that adds a legal-sounding claim: it is a for-profit in practice, whatever the label says. *bait and switch* is an accusation borrowed from consumer law.
- Altman's first words are *I agree*. But what does he agree with? *this feels bad* — the feeling, not the accusation. *feels* is the key verb: "it is a bait and switch" and "it feels bad" are very different claims. This is token agreement again, the same move as in 2016 (*"I had the same reaction"*).
- Then an offer (*still very happy to do if you'd like*) — negative politeness: the choice is left to Musk.
- *Fwiw* marks the next fact as minor, even though it may be his strongest point. Shrinking your strongest point is a modest way to make it.

> [!note]- 中文
> Musk："看到 OpenAI 估值 200 亿美元，我很不安。事实上（就是营利公司）。种子轮、A 轮和 B 轮的大部分钱几乎都是我出的。""这是引诱调包。"Altman 回复的开头："我同意这感觉很糟——我们成立利润有上限的公司时给过你股权，你当时不要，但如果你愿意，我们现在仍然很乐意给。""顺便说一句，我个人没有股权，从来没有过。"
>
> Musk 的 De facto. 一个词成一句，加上一个法律味的判断：不管叫什么，实际上就是营利公司。bait and switch 是借自消费者法的指控。Altman 第一句就是 I agree，但同意的是 this feels bad——**感受**，不是指控。feels 是关键动词："这是调包"和"这感觉很糟"是两件很不一样的事。这又是象征性同意，和 2016 年"我也是同样的反应"同一招。接着是一个提议，选择权留给对方（消极礼貌）。Fwiw 把下一个事实标成"小事"，尽管它可能是他最有力的一点。**把最强的论点说小**，是一种谦虚的说法。

---

## Part 6 — Patterns across seven years

> [!question] Before you read
> Without looking back: which writer used the most hedges, and which used the most one-line replies?
>
> > [!success]- 想好了再点开
> > 弱化最多的是 *Honest Thoughts*（Sutskever 和 Brockman），一行回复最多的是 Altman 和 Musk。但这是**本篇挑出来的邮件**里的印象，不是全部邮件的统计。

### 6.1 The politeness map

| # | Email | Main act | Main strategy | The giveaway |
|---|---|---|---|---|
| E1 | Altman, May 2015 | propose | negative politeness | *Any thoughts on whether…?* |
| E2 | Musk, May 2015 | accept | understatement | *Probably worth a conversation* |
| E3 | Brockman, Nov 2015 | ask for input | negative politeness | *would love any input* |
| E4 | Musk, Nov 2015 | correct, promise | praise + condition; we → I | *sounds good, assuming…* |
| E5 | Musk, Dec 2015 | rally | positive politeness | *We are outmanned… I like the odds.* |
| E6 | Sutskever, Jan 2016 | change a principle | redefinition | *The Open in openAI means…* |
| E7 | Brockman / Musk / Altman, 2016 | ask; order; agree | deference; either-or; token agreement | *Read you loud and clear* |
| E8 | Musk, Aug 2017 | dismiss | bald on record (via a third party) | *I've had enough.* |
| E9 | Musk, Sep 2017 | set terms | hedges around a strong core | *(sure hope so)* |
| E10 | Sutskever & Brockman, Sep 2017 | criticise, request | confession, praise + but, blame the structure, questions | *we don't understand your cost function* |
| E11 | Musk, Sep 2017 | end talks | bald on record; metadiscourse | *To be clear* |
| E12 | Altman, Sep 2017 | choose a side | off record | *i remain enthusiastic* |
| E13 | Musk / Brockman, Jan 2018 | warn; counter-propose | boosters + respect; token agreement | *My view is that…* |
| E14 | Musk, Feb 2018 | persuade | borrowed authority; concession | *in my and Andrej's opinion* |
| E15 | Musk, Dec 2018 | warn | numbers as boosters; regret | *0%. Not 1%.* |
| E16 | Musk / Altman, Mar 2019 | request; comply | bare request; shorthand | *on it* |
| E17 | Musk / Altman, Oct 2022 | accuse; defend | token agreement; offer | *I agree this feels bad* |

### 6.2 Who is "we"?

| Sentence | Who is inside "we" | Effect |
|---|---|---|
| *We are outmanned and outgunned* (E5) | Musk + all researchers | inclusive: one team |
| *we would have 7⁄16 votes and I'd have a 25% influence* (E9) | Musk's side of the board, then Musk alone | the power moves from *we* to *I* |
| *You are concerned that Demis… So do we.* (E10) | Greg + Ilya | sides with the reader against a third party |
| *Can all four of us meet today?* (E10) | everyone | widest possible *we* at the moment of the request |
| *Either we fix things and my engagement increases* (E13) | the team vs Musk | *we* and *I* on opposite sides of one sentence |
| *we offered you equity* (E17) | OpenAI as an institution | **exclusive** *we*: the company, not including the listener |

The rule of thumb: **inclusive *we*** (including the listener) builds solidarity; **exclusive *we*** (the speaker's group, not the listener) builds a wall. When a sentence switches from *we* to *I*, look at what is attached to *I* — usually the money, the power, or the decision.

### 6.3 Five ways to say no without saying "no"

| Way | Example from the emails | Chinese / Japanese equivalent |
|---|---|---|
| Ask a question instead | *Is AGI truly your primary motivation?* | 中文："你真的是为了这个吗？" 日语：「本当にそれが目的なんですか」 |
| Agree with the feeling | *I agree this feels bad* | 中文："我理解你的心情"；日语：「お気持ちはわかります」 |
| Restate your own position | *i remain enthusiastic about the non-profit structure!* | 中文："我还是觉得原来的方案挺好"；日语：言いさし「私としては今のままで…」 |
| Blame the structure | *The current structure provides you with a path…* | 中文："现在的制度不允许"；日语：「規定上、難しいです」 |
| Offer a different answer after praise | *agree completely… My view is that…* | 中文："您说得对，不过我的想法是……"；日语：「おっしゃる通りです。ただ…」 |

> [!abstract]- 语言学透镜：英语和日语拒绝，哪里一样、哪里相反
> - **一样**：都偏好不说"no"这个词，都爱用"同意一部分""怪制度"。
> - **相反一**：日语拒绝几乎一定**先道歉**（[[断りの型（詫び先行）]]）；英语工作邮件更常**先感谢、先夸**（Thank you for…, I appreciate…）。日语的「すみません」在英语里常常要换成 *Thanks for*，不是 *Sorry*。
> - **相反二**：日语可以把拒绝**说一半**（[[言いさし]]「ちょっと…」）。英语书面里很少把句子停在半截，暗示要靠**说别的事**（E12 那句），不是靠省略。
> - **相反三**：英语用 *I* 和 *you* 说得很明白（*You stated that…*），日语里同样的话往往不出现人称。所以英语要用别的办法（结构做主语、stated 拉距离）来软化。这是**我的归纳**，有语用学研究支持大方向（英日拒绝对比研究很多），细节因人因场合不同。

### 6.4 Register: casual form, serious content

These emails mix very casual forms with very serious decisions. That mix is normal in American tech culture, and it is a trap for learners.

| Casual form | Meaning | Use it in your own work emails? |
|---|---|---|
| *lmk / LMK* | let me know | ⚠️ only with colleagues you know well |
| *fwiw* | for what it's worth | ⚠️ chats, not formal emails |
| *on it* | I'm handling it | ✅ chat with your team; ❌ to a client |
| *Sounds good. / Sounds like a plan.* | I agree | ✅ very common and safe |
| *Read you loud and clear.* | understood | ⚠️ friendly, slightly playful |
| lowercase *i* | — | ❌ never in your own emails; it looks careless from a learner |
| *Guys,* | you all | ⚠️ common, but some people find it informal or not inclusive |
| *It sucks.* | it's very bad | ❌ |

> [!note]- 中文
> 6.2：包括听话人的 we 建立团结，不包括听话人的 we（只是说话人那一方）筑起墙。一句话从 we 切到 I 时，看 I 后面挂着什么——通常是钱、权力或决定。
>
> 6.4：这些邮件把非常随意的形式和非常严肃的决定混在一起。这在美国科技圈很正常，但对学习者是个坑：lmk、fwiw 只对熟同事；on it 团队聊天可以，对客户不行；Sounds good 很常用也安全；自己写邮件**永远不要**小写 i，学习者这么写只会显得粗心；Guys 很常见，但有人觉得太随意或不够包容；It sucks 别用。

---

## Part 7 — Using it: write your own polite-but-firm email

> [!question] Before you read
> Which of these is the most polite way to disagree with a manager in English? (a) *I disagree.* (b) *That's wrong.* (c) *I see your point. My concern is that…*
>
> > [!success]- 想好了再点开
> > (c)。先承认（I see your point），再把反对说成"我的担心"（My concern is that…）——这正是 *Honest Thoughts* 里 we are concerned 的用法。(a) 不算错，但太光秃；(b) 直接否定对方，伤积极面子。

Here is a flowchart for reading any polite email — at work, from a university, or from a company:

```mermaid
graph TD
  A["一封很客气的英文邮件"] --> B{"有 but however that said 吗？"}
  B -->|有| C["真正的意思在它后面<br>前面的夸奖是缓冲"]
  B -->|没有| D{"有 To be clear 或 Just to confirm 吗？"}
  D -->|有| E["后面是硬话或最终立场"]
  D -->|没有| F{"有问句吗？"}
  F -->|有| G{"答案对方已经知道吗？"}
  G -->|知道| H["这是批评或请求 不是提问"]
  G -->|不知道| I["真问题 照实回答"]
  F -->|没有| J{"主语是人还是制度 结构 政策？"}
  J -->|制度| K["是在拒绝你 但不想点名谁"]
  J -->|人| L["按字面理解 再看弱化词有多少"]
```

> [!example] 可模仿语块：礼貌但坚定（按场景）
> **提一个大想法**
> - ✅ *I've been thinking about X. Any thoughts on whether it would make sense to…?*
> - ✅ *My sense is that… but I'd love your view.*
>
> **请上级决定**
> - ✅ *I don't feel comfortable deciding this on my own, and would love your guidance.*
> - ✅ *Would it be OK if…?*
>
> **反对**
> - ✅ *Thank you for the thoughtful note. I agree that… My view is that…*
> - ✅ *I see your point. My concern is that…*
> - ✅ *We disagree with…, because…* （一定接理由）
>
> **说坏消息**
> - ✅ *I wish it were otherwise, but…*
> - ✅ *Unfortunately, the current process doesn't allow…*
>
> **澄清立场**
> - ✅ *To be clear, I'm not asking you to…*
> - ✅ *Just to be clear, this is not…*
>
> **收尾要一个小行动**
> - ✅ *Can we find 15 minutes this week to talk it through?*
> - ✅ *Let me know if this seems reasonable.*
>
> **别学**
> - ❌ *I've had enough. / Discussions are over.*（只有你真想结束关系时）
> - ❌ 小写 *i*、*it sucks*

> [!warning]- 易错点：中式英语邮件里常见的三个"不礼貌"
> 1. **太多 Sorry**：中文、日语习惯先道歉，英语工作邮件里 *Sorry to bother you* 偶尔可以，每封都用会显得不自信。多用 *Thanks for…*。
> 2. **祈使句开头**：*Please send me the file.* 语法对，但对上级显得像命令。改成 *Could you send me the file when you have a moment?*
> 3. **must / should 太重**：*You must check this.* 改成 *It might be worth checking…* 或 *Would you mind checking…?*

---

## Practice 1 — What does this sentence really do?

Each line is from the emails. Say (1) what the writer is really doing — proposing, refusing, criticising, warning, agreeing? — and (2) which tool softens or strengthens it.

1. *"Any thoughts on whether it would be good for YC to start a Manhattan Project for AI?"*
2. *"I don't want to pull any punches, and would feel comfortable broadcasting a stronger message if it feels right."*
3. *"I would unequivocally have initial control of the company, but this will change quickly."*
4. *"The current structure provides you with a path where you end up with unilateral absolute control over the AGI."*
5. *"we don't understand your cost function."*
6. *"i remain enthusiastic about the non-profit structure!"*
7. *"To be clear, this is not an ultimatum to accept what was discussed before."*
8. *"If something seems too good to be true, it is."*
9. *"0%. Not 1%. I wish it were otherwise."*
10. *"I agree this feels bad"*

> [!success]- 答案
> 1. **提议**（建实验室），包装成**问题**；any thoughts on whether 是消极礼貌，对方拒绝也不丢面子。
> 2. **主动让步**：猜到对方想要强硬口径，先提出来；if it feels right 把决定权交给对方。
> 3. **提出控制权要求**；unequivocally 是强化，前后的 I would not expect… but 和 but this will change quickly 是安抚。核心在中间。
> 4. **批评**（你会控制 AGI），主语换成**结构**，人只是接受者。
> 5. **表达不信任**，用本行比喻（代价函数）说得像技术问题，用 we don't understand 弱化成"我们的不理解"。
> 6. **选边、拒绝新结构**，靠**暗示**：remain 暗示"我没变"。
> 7. **撤回旧条件**；To be clear 是元话语，纠正一种理解，后面是硬话。
> 8. **警告**；俗语原本有 probably，删掉弱化词变成断言。
> 9. **断言失败**；数字＋纠正（Not 1%）强化，I wish it were otherwise 用虚拟语气加遗憾的缓冲。
> 10. **回应指控**；同意的是**感受**（feels bad），不是指控（bait and switch）——象征性同意。

## Reading test 阅读题（雅思题型）

These questions are about **the explanations** in this document (not the full emails).

### Questions 1–6: TRUE / FALSE / NOT GIVEN

1. Brown and Levinson divided face into two kinds.
2. According to the document, a refusal threatens the listener's negative face.
3. The *Honest Thoughts* email begins with criticism of Musk.
4. The document says that the *Honest Thoughts* email was written entirely by Sutskever without help.
5. In the *Honest Thoughts* email, the writers use more hedges when talking about the other person than when praising them.
6. The document claims that Altman's one-line email in September 2017 was written in anger.

### Questions 7–10: Matching

Match each sentence with the strategy (A–E). You may use a letter more than once.

A. bald on record　B. off record　C. token agreement　D. blame the structure　E. borrowed authority

7. *"I agree this feels bad"*
8. *"in my and Andrej's opinion"*
9. *"Guys, I've had enough."*
10. *"i remain enthusiastic about the non-profit structure!"*

### Questions 11–13: Sentence completion

Complete each sentence with **NO MORE THAN TWO WORDS** from the document.

11. Defining a key word is powerful, because whoever controls the ______ controls the argument.
12. In machine learning, a ______ defines what the system "wants".
13. When a sentence switches from *we* to *I*, look at what is attached to *I* — usually the money, the power, or the ______.

> [!success]- 答案（括号里是出处）
> 1. TRUE（Part 0："split face into two kinds"）
> 2. FALSE（Part 0：拒绝伤的是**积极**面子，请求伤消极面子）
> 3. FALSE（E10 Move 1：先讲共同赌注，再先批评**自己**）
> 4. FALSE（E10：信是 Sutskever 发的，署名 Greg & Ilya，正文写 Greg and I）
> 5. TRUE（E10 的语言学透镜表：说对方这个人时用弱化词，夸人时用强化词）
> 6. NOT GIVEN（E12 只说它表面开心、功能是暗示，没说是不是生气写的）
> 7. C（E17）
> 8. E（E14）
> 9. A（E11）
> 10. B（E12）
> 11. definition（E6）
> 12. cost function（E10 Move 5）
> 13. decision（6.2）

---

## Word list 生词总表

✅ 雅思阅读、写作用得上 · 📖 认得就行 · 🔬 术语

| Word | 中文 | |
|---|---|---|
| face | 面子 | 🔬 |
| face-threatening act | 威胁面子的行为 | 🔬 |
| bald on record | 直说（不加礼貌修饰） | 🔬 |
| off record | 暗示，不明说 | 🔬 |
| allusion | 用典 | ✅ |
| comply with | 遵守 | ✅ |
| understatement | 轻描淡写 | ✅ |
| register | 语体 | 🔬 |
| pull (one's) punches | 说话留情面 | 📖 |
| broadcast | 公开宣布 | ✅ |
| messaging | 对外口径 | 📖 |
| hopeless | 没希望的 | ✅ |
| outmanned / outgunned | 寡不敌众 | 📖 |
| odds | 胜算 | ✅ |
| whipped | 被打得落花流水 | 📖 |
| nauseous | 恶心的 | 📖 |
| disclaimer | 免责声明 | ✅ |
| unequivocally | 毫不含糊地 | ✅ |
| pivotal | 关键的 | ✅ |
| moot point | 没实际意义的问题 | 📖 |
| stakes | 利害，赌注 | ✅ |
| join forces | 联手 | ✅ |
| upside | 好处，上行空间 | 📖 |
| implications | 影响，后果 | ✅ |
| unilateral | 单方面的 | ✅ |
| retain | 保留 | ✅ |
| intent | 意图 | ✅ |
| dictatorship | 独裁 | ✅ |
| cost function | 代价函数 | 🔬 |
| motivation | 动机 | ✅ |
| a fair share of | 不少的 | ✅ |
| baggage | 包袱，积怨 | ✅ |
| the final straw | 最后一根稻草 | ✅ |
| ultimatum | 最后通牒 | ✅ |
| on the table | 可以谈的 | ✅ |
| vocative | 称呼语 | 🔬 |
| metadiscourse | 元话语 | 🔬 |
| implicature | 会话含义 | 🔬 |
| engagement | 投入 | ✅ |
| trajectory | 轨迹，走向 | ✅ |
| token agreement | 象征性同意 | 🔬 |
| hold a candle to | 比得上 | 📖 |
| counterweight | 制衡力量 | ✅ |
| reiterate | 重申 | ✅ |
| execution | 执行力 | ✅ |
| explicit | 明确的 | ✅ |
| de facto | 事实上的 | ✅ |
| valuation | 估值 | ✅ |
| equity | 股权 | ✅ |
| bait and switch | 引诱调包 | 📖 |

## 术语对照

| English | 中文 | 日本語 |
|---|---|---|
| face | 面子 | フェイス（面子） |
| positive / negative face | 积极 / 消极面子 | ポジティブ／ネガティブ・フェイス |
| face-threatening act | 威胁面子的行为 | フェイス侵害行為（FTA） |
| politeness strategy | 礼貌策略 | ポライトネス・ストラテジー |
| bald on record | 直说 | あからさまに言う |
| off record | 暗示 | ほのめかし |
| hedge / booster | 模糊限制语 / 强化语 | ヘッジ / ブースター |
| metadiscourse | 元话语 | メタディスコース |
| implicature | 会话含义 | 含意（推意） |
| inclusive / exclusive we | 包括式 / 排除式"我们" | 包括的／除外的「私たち」 |
| vocative | 称呼语 | 呼びかけ語 |
| register | 语体 | 文体・レジスター |
| disclaimer | 免责声明 | 但し書き・免責 |
| token agreement | 象征性同意 | 部分的同意 |

## 哪些是定论、哪些是假说、哪些我没核实

| 说法 | 状态 |
|---|---|
| 邮件原文 | 整封原文按 LessWrong 上按时间整理的法庭证据合集录入。E4、E6、E9–E15 和 E17 里 Altman 的回复，又和 OpenAI 官网公开的版本对过，不一样的地方在那一节注明（E10 字词、E11 时间、E12 大小写、E14 和 E15 涂黑的位置）。E1–E3、E5、E7、E8、E16 和 E17 里 Musk 的短信，只有合集这一个来源。合集作者说转录用了 AI、并和原件对过；**我没能打开法庭 PDF 原件，没有逐页对照** |
| 涂黑和省略 | E3 的录用信附件、E7 的微软合同全文、E16 的新闻正文没收；E13、E15 有公开时就涂黑的段落；邮箱地址、原文里的网址都没放 |
| E17 里 Altman 的回复 | 公开的是他发给 Zilis 看的草稿，他随后说"(i sent)"；发出的是否一字不差，**没有材料能核实** |
| *Honest Thoughts* 是法庭证据 | 已核对：Brockman 2025 年证词节选里把它列为 Exhibit 23（CourtListener） |
| 时间线（2015 成立、2017 谈判、2018-02 Musk 离开联合主席、2019-03 利润有上限公司） | 按 OpenAI 官网和邮件本身；"Musk 辞去联合主席"是 OpenAI 的说法 |
| 人物当时的职务 | 按邮件和公开报道，Zilis、Teller 的身份只写到"Musk 身边、在两边传话"这一层 |
| 面子、四种礼貌策略（Brown & Levinson 1987） | 语用学通行框架；"普遍适用"有争议（井出祥子等的批评） |
| 弱化词、强化词的分类表 | **我的分类**，只算本篇引用的句子 |
| "怪结构不怪人""删掉弱化词也是强化""词重语法软"这些说法 | **我的归纳**，用来帮记忆，不是术语 |
| 英日拒绝对比（日语先道歉、英语先感谢） | 大方向有对比语用学研究支持；**细节是我的归纳** |
| 任何关于作者"为什么这么写"的说法 | 只从语言功能讲，**不是**对作者内心的断言；双方对事件的说法都只是一方说法 |

## 钩子

- 〔文〕**收到 英文邮件「Sorry to bother you, but…」「Would you mind…?」** → 先照顾对方的"不想被打扰"（消极面子），再提要求。日语靠「恐れ入りますが」做同样的事。→ [[Positive and negative face]]
- 〔气〕**收到 回复「Thank you for the thoughtful note. … My view is that…」** → 先夸先谢，真正的立场在 My view、However、That said 后面。→ [[Praise before but]]
- 〔气〕**看到 公司通知、客服「The current policy doesn't allow…」「Our system can't…」** → 主语换成制度，是在拒绝你，但不点名任何人。→ [[Blame the structure, not the person]]
- 〔气〕**看到 发布会、公司声明「We're all in this together」** → 包括听众的 we 拉近距离；「We at OpenAI…」不包括你，是在划边界。→ [[Inclusive and exclusive we]]
- 〔气〕**听到 美剧吵架「Is that really what you want?」「Do you even care?」** → 答案说话人心里有数，这是指控，不是提问。→ [[Questions that accuse]]
- 〔气〕**收到 邮件「To be clear, …」「Just to be clear, …」** → 元话语：对方在纠正你可能的理解，后面往往是不再让步的话。→ [[To be clear (metadiscourse)]]
- 〔气〕**看到 名人、老板只回一句「Noted.」「Absolutely.」「Discussions are over.」** → 不加任何缓冲，短本身就是态度。→ [[Bald on record]]
- 〔气〕**听到 客服「I understand how frustrating this must be」** → 同意的是你的感受，不是你的诉求。→ [[Token agreement (agree with the feeling)]]
- 〔法〕**看到 Slack、群聊「Sounds good」「Will do」「Got it」** → 主语 I、It 被省掉，口语邮件很常见；正式邮件补上主语。→ [[Subject drop in emails (Sounds good)]]
- 〔词〕**看到 推特、聊天「lmk」「fwiw」「imo」** → let me know、for what it's worth、in my opinion，口语语域，给客户的邮件别用。→ [[Email shorthand (lmk, fwiw, on it)]]
- 〔句〕**看到 广告、演讲「Either you … or you …」** → 二选一框架：把局面说成只有两条路，逼人选说话人想要的那条。→ [[Either-or framing]]
- 〔气〕**收到 拒信「We wish the outcome were different」「I wish it were otherwise」** → 虚拟语气 were 表遗憾，给坏消息套个缓冲。→ [[I wish it were otherwise (regret softener)]]
- 〔气〕**看到 公司道歉声明开头「We made a mistake.」** → 先认错，后面才是解释或要求；认错把后面的话变得可信。→ [[Confession before criticism]]

## 出处

- **LessWrong 合集**：habryka, "OpenAI Email Archives (from Musk v. Altman and OpenAI blog)", 2024-11-16。按时间整理了官司证据和 OpenAI 博客里的邮件、短信。https://www.lesswrong.com/posts/5jjk4CDnj9tA7ugxr （镜像：greaterwrong.com 同一 ID）
- **OpenAI 官网**：
  - "OpenAI and Elon Musk"（2024-03-05）：https://openai.com/index/openai-elon-musk/ （E4、E6、E14、E15 的整封原文）
  - "Elon Musk wanted an OpenAI for-profit"（2024-12）：https://openai.com/index/elon-musk-wanted-an-openai-for-profit （E9、E10、E11、E12、E13、E15 的整封原文，E17 的聊天记录，还有时间线）
- **法庭证据**：*Musk v. Altman*, No. 4:24-cv-04722-YGR (N.D. Cal.)，Greg Brockman 证词节选（2025-09-23），其中 *Honest Thoughts* 为 Exhibit 23：https://storage.courtlistener.com/recap/gov.uscourts.cand.433688/gov.uscourts.cand.433688.379.67.pdf
- Brown, P. & Levinson, S. C. (1987). *Politeness: Some Universals in Language Usage*. Cambridge University Press.
- Goffman, E. (1967). *Interaction Ritual: Essays on Face-to-Face Behavior*.
- 井出祥子关于"わきまえ"（分寸）的论述，对面子理论普遍性的批评，通行观点，未逐条标页码。
- **关于版权**：邮件的版权归各自的作者。这里贴的整封原文，都是法庭公开的证据或 OpenAI 自己在官网公布的文字，用来逐封讲解学英语。要转载或另作他用，请回到上面的来源。

## 这篇的知识卡片

- [[Positive and negative face]]
- [[Bald on record]]
- [[Praise before but]]
- [[Confession before criticism]]
- [[Blame the structure, not the person]]
- [[Questions that accuse]]
- [[Inclusive and exclusive we]]
- [[To be clear (metadiscourse)]]
- [[Token agreement (agree with the feeling)]]
- [[Either-or framing]]
- [[I wish it were otherwise (regret softener)]]
- [[Subject drop in emails (Sounds good)]]
- [[Email shorthand (lmk, fwiw, on it)]]

追加了例句的旧卡片：[[Hedging and boosting]]（almost definitely、0%. Not 1%.）· [[Reporting verbs and stance]]（You stated that）· [[Concession then claim]]（We may wish it otherwise, but）· [[Litotes and understatement]]（Probably worth a conversation）

相关：[[经济学人为什么难读]]（模糊限制语、转述动词）· [[JLPT-N2读解听解-言外之意]]（日语的拒绝和言外之意）· [[断りの型（詫び先行）]] · [[言いさし]] · [[用类型学看英语]]

← [[英语语言学专题索引]] · [[英语学习首页]]
