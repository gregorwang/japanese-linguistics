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
words: 6500
cards: 13
created: 2026-12-21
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
> - **只引用要分析的句子**：仓库是公开的，我**不贴整封邮件**，只引拿来拆的那几句，每句注明日期和发件人。原文里的错别字照抄，后面标 [sic]（原文如此）。标点统一成直引号。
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
| 第二晚 | Part 2：创业期 7 封（2015–2016） | 1,500 词 |
| 第三晚 | Part 3：2017 年谈崩，重点 *Honest Thoughts* | 1,900 词 |
| 第四晚 | Part 4–7 和两套练习：离开、尾声、贯穿的手法、怎么用到自己的邮件里 | 1,500 词＋题 |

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

*"Probably worth a conversation"* ^understate-oai-1

Four words, no subject, no verb, no full stop. *Probably* is a hedge, but the meaning is clearly "yes". This is the English habit of **understatement**（轻描淡写）: saying less than you mean (compare [[Litotes and understatement]]). Note the contrast in **register**（语体）: Altman wrote a careful paragraph; Musk answered like a text message. The person with more power can afford to write less.

> [!note]- 中文
> "大概值得聊一聊"。四个词，没主语、没动词、没句号。Probably 是弱化词，但意思显然是"可以"。这是英语的轻描淡写：说得比想的少。注意语体反差：Altman 写了一段小心翼翼的话，Musk 像发短信一样回。权力大的一方可以写得少。

### E3 · Brockman → Musk (cc Altman), Nov 22, 2015 · *follow up from call*

Brockman had just been introduced to Musk. He is sending a draft of the public announcement. Look at how carefully a newcomer writes to a very powerful person.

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

*"Thank you for the thoughtful note. I have always been impressed by your focus on the big picture and agree completely we must change trajectory to achieve our goals."*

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

*"I was disturbed to see OpenAI with a $20B valuation. De facto. I provided almost all the seed, A and most of B round funding."*

*"This is a bait and switch"*

Altman's reply begins:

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

These questions are about **this document's English text** (not the original emails).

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
| 邮件原文 | 按 LessWrong 上按时间整理的合集核对；其中 *Honest Thoughts*、2015-11 的 $1B 邮件、2017-09-13、2018-01-31、2018-02-01、2018-12-26 的句子，和 OpenAI 官网公开的版本一致。合集作者说转录用了 AI、并和原件对过；**我没逐页对照法庭 PDF 原件** |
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
  - "OpenAI and Elon Musk"（2024-03-05）：https://openai.com/index/openai-elon-musk/ （E4 的 $1B、E6 的 open、E14、E15 的句子）
  - "Elon Musk wanted an OpenAI for-profit"（2024-12）：https://openai.com/index/elon-musk-wanted-an-openai-for-profit （E9、E10、E11、E13、E15 的句子和时间线）
- **法庭证据**：*Musk v. Altman*, No. 4:24-cv-04722-YGR (N.D. Cal.)，Greg Brockman 证词节选（2025-09-23），其中 *Honest Thoughts* 为 Exhibit 23：https://storage.courtlistener.com/recap/gov.uscourts.cand.433688/gov.uscourts.cand.433688.379.67.pdf
- Brown, P. & Levinson, S. C. (1987). *Politeness: Some Universals in Language Usage*. Cambridge University Press.
- Goffman, E. (1967). *Interaction Ritual: Essays on Face-to-Face Behavior*.
- 井出祥子关于"わきまえ"（分寸）的论述，对面子理论普遍性的批评，通行观点，未逐条标页码。
- 只引用分析到的句子，没有贴整封邮件；邮件版权和隐私归各自作者，文字以法庭公开版本为准。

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
