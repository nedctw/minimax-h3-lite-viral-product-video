# MiniMax H3 Lite：AI 影片生成，一支會講話的商品短影音只要 $0.32

[English](README.md)

**MiniMax H3 Lite** 一次就能生成有聲音、有台詞的影片，在 WaveSpeed 上每秒只要 **$0.04**。一段 8 秒會講話的影片是 **$0.32**，約新台幣 10 元；用下面的「重播技巧」做成 15 秒的商品短影音，一樣是 **$0.32**。

這個 repo 是給 **Claude Code** 或 **Codex** 用的免費 Skill，拿這個價格來做商業需求最高的事：**照一支海外爆款商品影片的結構，換成你自己的商品，做成蝦皮、TikTok、IG 用的在地版短影音。** 把 Skill 貼給你的 AI，給它商品照片，剩下的它會用你自己的 WaveSpeed 金鑰做完。

## 跟其他模型比，貴多少？

一段 8 秒、有聲音和台詞的直式影片，2026-12-18 在 WaveSpeed 上用 `wavespeed price` 查的報價：

| 模型 | 8 秒 |
|---|---|
| **MiniMax H3 Lite，768p** | **$0.32** |
| OpenAI Sora 2，720p | $0.80 |
| Google Veo 3.1 Fast，720p | $0.80 |
| Kling 2.6 Pro，開聲音 | 約 $1.12 |
| Seedance 2.0，720p | $1.73（特價，原價 $1.92） |
| Seedance 2.5，720p | $2.59（特價，原價 $2.88） |

MiniMax H3 Lite 比 Sora 2、Veo 3.1 Fast、Kling 便宜約 2.5–3.5 倍，比 Seedance 2.0 便宜約 5 倍。Seedance 的動作和細節比較強；MiniMax H3 Lite 是「拿來做商品短影音夠用、價格只要零頭」的那一個。

**跟 Higgsfield 比：** Higgsfield 是月費方案（最低 $15），免費方案沒有每月額度，而且沒有 MiniMax H3 Lite。WaveSpeed 是用多少付多少、不用訂閱，試做一支只要幾毛錢美金。

價格會變。Skill 每次生成前都會先查即時報價，你同意才開始。

## 重播技巧

很多 15 秒的爆款商品影片，其實前 7、8 秒就把話講完，後面再重播一次。所以 Skill 只生成 8 秒，重播的部分用免費的 ffmpeg 做：14.9 秒的影片只花 $0.32，不用花 $0.60。

## Skill 會幫你做什麼

1. **挑一支爆款來復刻。** 你可以給 TikTok、抖音或 Reels 連結，也可以讓它挑：它會從 15 國 TikTok Shop 的 647 支週銷售冠軍影片（Clipcat 的 [Awesome TikTok Shop Video Prompts](https://github.com/Clipcat-ai/awesome-tiktok-shop-video-prompts) 資料集，CC BY 4.0）裡，找出同品類的三支給你選。
2. **逐鏡拆解：** 每個鏡頭的時間、運鏡、動作的用意和聲音。
3. **在地化：** 台詞用你的語言重寫，價格換成你的幣別，場景換成你的客人熟悉的。只學結構，不抄內容。
4. **問你誰入鏡：** 用文字描述的虛構人物，或只拍手。不用真人。
5. **先報價，再生成：** 透過 WaveSpeed 官方 [CLI](https://github.com/WaveSpeedAI/wavespeed-cli) 用 MiniMax H3 Lite 生成。
6. **用 ffmpeg 後製：** 重播、標題、跳動字幕、購物車箭頭、行動呼籲、「AI 生成」標示，音量也調到適合手機。

2026-12-18 實測：復刻一支西班牙的防窺保護貼爆款，第一次就成功，鏡頭切換落在寫好的時間點，兩句台詞都講對，總共 $0.32。原片和復刻版的並排對照：**https://nedc.tw/notes/minimax-h3-lite-product-video/**

## 安裝

### 最簡單：貼一句話給你的 AI

在 Claude Code 或 Codex 裡貼上：

> 請讀 https://nedc.tw/skill/minimax-h3-lite （原始碼公開在 github.com/nedctw/minimax-h3-lite-viral-product-video），照裡面的步驟帶我用 MiniMax H3 Lite 照一支海外爆款影片，做我自己商品的短影音（我會給你照片）。

### 方法 A：一行指令

```bash
npx skills add nedctw/minimax-h3-lite-viral-product-video
```

### 方法 B：手動

**Claude Code**（所有專案都能用）：

```bash
git clone https://github.com/nedctw/minimax-h3-lite-viral-product-video
cp -r minimax-h3-lite-viral-product-video/skills/product-video ~/.claude/skills/
```

**Codex**（單一專案）：把 `skills/product-video` 複製到專案的 `.agents/skills/` 資料夾。

開新的對話，直接說你要做什麼，例如「幫我的手機殼復刻一支 TikTok Shop 爆款影片」。第一次使用時，Skill 會檢查 WaveSpeed CLI、ffmpeg 和 yt-dlp，並一步步帶你設定。

### 需要

- Node.js 18 以上（用來 `npm install -g @wavespeed/cli`）
- ffmpeg 和 yt-dlp
- 一個有儲值的 WaveSpeed 帳號

## 取得 WaveSpeed 金鑰

到 **https://wavespeed.ai/?ref=chiajung** 註冊、儲值，再執行 `wavespeed login`，把金鑰貼進 CLI 的提示，不要貼到對話裡。

## 商用授權

2026-12-16 查證，非法律意見：

- **WaveSpeed 條款：** 生成結果歸你所有，但也要遵守模型原廠的條款；AI 生成的內容不一定受著作權保護，別人也可能生成相似的結果。
- **MiniMax API 條款：** 生成內容的所有權歸你，沒有禁止商用；公開發布時，**要明顯標示是 AI 生成**。
- MiniMax H3 Lite 只能透過 API 使用。開源權重版「MiniMax H3 Community License」的地區限制，是針對自己架設那個開源模型，不適用於這個 API。
- 復刻是學一支影片的結構和節奏。不要沿用原片的畫面、音樂、台詞或品牌，也不要做假評價或商品做不到的宣稱。

來源：[WaveSpeed 條款](https://wavespeed.ai/terms-of-service)・[MiniMax 開放平台條款](https://platform.minimax.io/protocol/terms-of-service)

## 隱私與安全

- Skill 不會讀取、顯示或儲存你的 API 金鑰，金鑰由 CLI 自己保管。
- 提示詞和圖片會送到 WaveSpeed 生成影片。
- 不要生成可辨識真人的影片（除非取得本人同意）。

## 關於

由 [nedc.tw](https://nedc.tw/) 製作。我在那裡寫自己真的在用的 AI 工具，附上實際花費和成品。

這是獨立專案，不是 WaveSpeedAI、MiniMax 或 Clipcat 製作、經營或背書的。各產品名稱屬於其所有者。

## 授權

MIT
