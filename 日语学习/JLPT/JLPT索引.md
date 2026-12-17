---
type: index
tags: [日语学习/索引]
---

# JLPT 索引

讲考试本身：题从哪来、怎么计分、每种题怎么解、出题人怎么设陷阱。官方说法都标了出处，查不到官方原文的地方标了「不确定」或「据经验」。

```dataview
TABLE WITHOUT ID
  file.link AS 文档,
  title_cn AS 内容,
  jlpt AS 级别,
  topic AS 科目,
  created AS 日期
FROM "日语学习/JLPT"
WHERE type = "jlpt"
SORT created DESC
```

## 真题逐题讲

一套真题拆成文字词汇、语法、读解三篇，每题配一张做题卡片和一份 JSON 数据。

- [[N4真题-2025-12 索引]]：N4 2025年12月（57 题，听力没有原文，没讲）

配套的新闻精读（题目素材就是从这篇新闻改出来的）：[[日経-20261213-EV補助金]]

← [[首页]]
