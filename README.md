# ADHD Obsidian 工作系統 / ADHD Obsidian Work System

一套專為 ADHD 設計的 Obsidian 工作系統，強調低摩擦、不依賴意志力、可中斷後無痛恢復。

A low-friction Obsidian work system designed for ADHD — built to work without willpower, and resume without pain.

> 靈感來自 / Inspired by: [chiukaun.com/p/adhd](https://blog.chiukaun.com/p/adhd)

---

## 核心理念 / Core Philosophy

| 中文 | English |
|---|---|
| 寫作是進入專注的工具，不只是記錄 | Writing is a tool for focus, not just documentation |
| 把自己視為跨時間的團隊 | Treat yourself as a team across time |
| 每次衝刺只推進一小步 | Each sprint only moves one small step forward |
| 絕不依賴意志力 | Never rely on willpower |

---

## 資料夾結構 / Folder Structure

```
00-DASHBOARD.md        ← 每日入口 / Daily entry point
01-Areas/              ← 領域（寫作、學習、遊戲創作…）/ Life areas
02-Projects/           ← 所有專案 / All projects
  └── 你的專案/
      ├── _why.md      ← 動機與目標 / Motivation & goals (re-read before every session)
      ├── _info.md     ← 永久資訊、SOP / Permanent info & SOPs
      └── _log/        ← 每次衝刺一個檔案 / One file per sprint
03-Daily/              ← 每日筆記 / Daily notes
04-Templates/          ← 模板 / Templates
99-Archive/            ← 封存 / Archive
```

---

## 每日工作流程 / Daily Workflow

```
1. 開啟 00-DASHBOARD.md
   Open 00-DASHBOARD.md

2. 選一件今天有感應的事
   Pick one task that feels right today

3. 在 _log/ 建立新衝刺紀錄，填「今日問題」和「步驟」
   Create a new sprint log in _log/, fill in focus & steps (3 min)

4. 啟動番茄鐘（40 分鐘），邊做邊記錄過程
   Start Pomodoro (40 min), take notes as you work

5. 寫結論與下一步（2 分鐘）
   Write conclusion & next steps (2 min)
```

---

## 必裝插件 / Required Plugins

在 Obsidian 設定 → 社群插件 安裝以下四個：
Install these four from Obsidian Settings → Community Plugins:

| 插件 Plugin | 用途 Purpose |
|---|---|
| **Dataview** | Dashboard 動態查詢 / Dynamic dashboard queries |
| **Tasks** | 跨文件待辦管理 / Cross-file task management |
| **Templater** | 快速套用模板 / Quick template insertion |
| **Obsidian Git** | 自動備份至 GitHub / Auto-backup to GitHub |

### Obsidian Git 設定建議 / Recommended Settings
- Auto commit + push interval: `30` 分鐘 / minutes
- Template folder: `04-Templates`

### Daily Notes 設定（內建插件）/ Daily Notes Settings (built-in)
- New file location: `03-Daily`
- Template: `04-Templates/每日筆記模板`
- Date format: `YYYY-MM-DD`

---

## 如何開始 / How to Get Started

1. 下載或 clone 這個 repo / Download or clone this repo
2. 在 Obsidian 開啟為 Vault（Open folder as vault）
3. 安裝上方四個社群插件 / Install the four community plugins above
4. 把 `01-Areas/範例領域.md` 改成你自己的領域 / Rename `範例領域` to your own area
5. 在 `02-Projects/` 新增你的第一個專案 / Add your first project in `02-Projects/`
6. 開啟 `00-DASHBOARD.md` 開始工作 / Open `00-DASHBOARD.md` and start working

---

## License

MIT — 自由使用、修改、分享。/ Free to use, modify, and share.
