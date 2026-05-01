# 🗂 DASHBOARD

> 開啟 Obsidian 的第一站。選一件有感應的事，啟動番茄鐘，開始衝刺。
> Your first stop when opening Obsidian. Pick one thing that feels right, start the timer, begin the sprint.

---

## ⚡ 快速進入 / Quick Access

| 專案 Project | 進度 Log | 動機 Why |
|---|---|---|
| 範例專案 | [[02-Projects/範例專案/_log\|_log/]] | [[02-Projects/範例專案/_why\|為什麼]] |

---

## 📋 待辦事項 / All Tasks

```tasks
not done
path includes 02-Projects
```

---

## 📋 今日待辦 / Due Today

```tasks
not done
due today
```

---

## 📅 最近衝刺 / Recent Sprints

```dataview
TABLE file.mtime AS "最後更新 Last Updated"
FROM "02-Projects"
WHERE contains(file.folder, "_log")
SORT file.mtime DESC
LIMIT 10
```

---

## 領域 / Areas

- [[01-Areas/範例領域|範例領域 Example Area]]
