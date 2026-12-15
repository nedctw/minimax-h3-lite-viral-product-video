# H3-Lite 影片 Skill（Claude Code／Codex 用）

[English](README.md)

一個免費的 agent skill，讓 **Claude Code** 或 **Codex** 用 **MiniMax H3-Lite** 生成短影片，直接用中文說就可以：

> 「幫我做一支 5 秒的直式影片：黃昏的燈塔，鏡頭慢慢推近。」
> 「讓這張圖動起來：./cat.png，貓咪慢慢轉頭。」

它透過 WaveSpeed 官方 CLI 呼叫 API，用的是**你自己的 API 金鑰**（用多少付多少，沒有月費）。功能：

- **文字轉影片**、**圖片轉影片**（可另外指定最後一格畫面）
- **自動優化提示詞**：照 MiniMax 官方 H3 提示詞指南和實測經驗改寫（結構、運鏡、避免畫面出現亂碼文字）
- **內建商用範本**：商品主視覺、商品使用情境、電影運鏡、短影音素材、讓照片動起來
- **生成前先顯示預估費用**，你同意才開始
- **自動下載**到 `./h3-lite-output/`，並存一份記錄提示詞和參數的 JSON，任何人都能重現同樣的結果

## 費用

WaveSpeed 上的 H3-Lite 標價（2026-12-16 查證）：

| 解析度 | 每秒 | 5 秒 | 15 秒 |
|---|---|---|---|
| 768p | $0.04 | $0.20 | $0.60 |
| 480p | $0.025 | $0.125 | $0.375 |

價格可能會變；Skill 每次都會先用 `wavespeed price` 查即時報價。

實際成品、提示詞和真實花費：**https://nedc.tw/** *（展示頁即將上線）*

## 安裝

### 方法 A：一行指令

```bash
npx skills add nedctw/h3-lite-video-skill
```

### 方法 B：手動

**Claude Code**（所有專案都能用）：

```bash
git clone https://github.com/nedctw/h3-lite-video-skill
cp -r h3-lite-video-skill/skills/h3-lite-video ~/.claude/skills/
```

**Codex**（單一專案）：把 `skills/h3-lite-video` 複製到專案的 `.agents/skills/` 資料夾。

裝好後開新的對話，直接說要做什麼影片。第一次使用時，Skill 會檢查有沒有裝 WaveSpeed CLI、有沒有 API 金鑰，並一步步帶你設定。

### 需要

- Node.js 18 以上（用來 `npm install -g @wavespeed/cli`），或用 Skill 提供的免 Node 安裝方式
- 一個有儲值的 WaveSpeed 帳號

## 取得 WaveSpeed 金鑰

- 用我的推薦連結註冊：**https://wavespeed.ai/?ref=REPLACE_WITH_AFFILIATE_CODE**
- 或直接到官網註冊：https://wavespeed.ai

> **揭露：** 第一個是聯盟推薦連結。透過它註冊，你之後儲值時 WaveSpeed 會付我佣金，你不用多付任何錢。用哪個連結註冊，Skill 的功能都一樣。

註冊後執行 `wavespeed login`，把金鑰貼進 CLI 的提示（不要貼到對話裡）。

## 商用授權

2026-12-16 查證，非法律意見：

- **WaveSpeed 條款：** 生成結果歸你所有，但也要遵守模型原廠的條款；AI 生成的內容不一定受著作權保護，別人也可能生成相似的結果。
- **MiniMax API 條款：** 生成內容的所有權歸你，沒有禁止商用；公開發布或提供給大眾時，**要明顯標示是 AI 生成**。
- H3-Lite 只能透過 API 使用。開源權重版「MiniMax H3 Community License」排除美國、歐盟、英國、韓國的限制，是針對自己架設開源模型，不適用於這個 API。

來源：[WaveSpeed 條款](https://wavespeed.ai/terms-of-service)・[MiniMax 開放平台條款](https://platform.minimax.io/protocol/terms-of-service)

## 隱私與安全

- Skill 不會讀取、顯示或儲存你的 API 金鑰，金鑰由 CLI 自己保管。
- 提示詞和圖片會送到 WaveSpeed 生成影片。
- 不要生成可辨識真人的影片（除非取得本人同意）；公開發布時請標註是 AI 生成。

## 非官方專案

這是獨立的社群專案，不是 WaveSpeedAI 或 MiniMax 製作、經營或背書的。各產品名稱屬於其所有者。

## 授權

MIT
