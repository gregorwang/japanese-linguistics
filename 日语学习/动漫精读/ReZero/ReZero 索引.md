---
type: index
anime: ReZero
anime_cn: "Re:从零开始的异世界生活"
tags: [日语学习/索引, 番剧/ReZero]
---

# Re:从零开始的异世界生活

## 已精读

```dataview
TABLE WITHOUT ID
  file.link AS 精读,
  "S" + season + "E" + episode AS 集,
  grammar AS 主讲语法,
  vocab AS 生词,
  lines AS 精读句
FROM "日语学习/动漫精读"
WHERE type = "episode" AND anime = this.anime
SORT season ASC, episode ASC
```

## 这部番讲过的语法

每个语法下面列出讲到它的集。

```dataview
LIST rows.file.link
FROM "日语学习/动漫精读"
WHERE type = "episode" AND anime = this.anime
FLATTEN grammar AS g
GROUP BY g
```

字幕素材在仓库的 `字幕/ReZero/` 里。

← [[动漫精读索引]] · [[首页]]
