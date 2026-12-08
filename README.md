# Deadline Manager

> A Discord bot written in C++ with D++ by our team for the Coding101 programming contest (finalist round, 2022). Members register deadlines with slash commands; the bot keeps them in linked lists, shows what is still open, and reports who missed a deadline.

Coding101 程式競賽的複賽作品（2022，團隊專題）：用 C++ 和 [D++](https://dpp.dev/) 寫的 Discord 機器人，幫專案小組記錄每個人負責的任務與截止時間。

影片：[複賽作品介紹](https://www.youtube.com/watch?v=gC13vb3KaMc) · [作品展示](https://www.youtube.com/watch?v=wt5gavAVwCQ)

## 指令

| 指令 | 說明 |
|---|---|
| `/setdeadline` | 新增一筆 deadline，格式：`2022/12/31 23:59 名字 任務` |
| `/set_period_deadline` | 新增週期性 deadline（每天、每週幾、每月幾號） |
| `/how_to_set_period_deadline` | 週期性 deadline 的輸入說明 |
| `/mydeadline` | 查詢某位成員還沒完成的 deadline |
| `/mission_complete` | 把某筆 deadline 標記為完成 |
| `/check` | 列出所有 deadline 與繳交狀況，找出誰逾期 |

詳細的輸入範例見 [`測資.txt`](測資.txt)。

## 實作

- `Data` / `PeriodData` 類別存放單筆 deadline 與週期性 deadline，時間轉成 epoch 方便比較先後。
- 自己實作的 `LinkedList` / `PeriodList` 依時間順序插入、刪除資料。
- 以 D++ 註冊 slash command，並在 `on_slashcommand` 裡解析輸入、回覆結果。

## 執行

1. 用 Visual Studio 2022 開啟 `MyBot.sln`（D++ 的相依檔已放在 `MyBot/dependencies`）。
2. 到 [Discord Developer Portal](https://discord.com/developers/applications) 建立自己的 bot，取得 token。
3. 設定環境變數 `DISCORD_BOT_TOKEN` 後執行。

```powershell
$env:DISCORD_BOT_TOKEN = "你的 bot token"
```

## 關於這個 repo

- 這是作品展示用的版本。原本寫在程式碼裡的 bot token 已從**所有歷史紀錄**中移除，改成從環境變數讀取。
- 專案以 [D++ 的 Windows 範本](https://github.com/brainboxdotcc/windows-bot-template) 為基礎。
