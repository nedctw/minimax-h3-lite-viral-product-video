# MiniMax H3 Lite: a talking product video for $0.32

[繁體中文](README.zh-TW.md)

**MiniMax H3 Lite** makes video clips with sound and spoken lines in one go, and on WaveSpeed it costs **$0.04 per second**. An 8-second talking clip is **$0.32**. A 15-second product video, built with the replay trick below, is also **$0.32**.

This repo is a free skill for **Claude Code** or **Codex** that puts that price to work on the job with the most commercial demand: **remaking an overseas viral product-selling video for your own product.** Paste the skill into your AI, give it photos of your product, and it does the rest on your own WaveSpeed key.

## What it costs compared with other models

One 8-second vertical clip with sound and speech, quoted with `wavespeed price` on WaveSpeed on 2026-12-18:

| Model | 8 s clip |
|---|---|
| **MiniMax H3 Lite, 768p** | **$0.32** |
| OpenAI Sora 2, 720p | $0.80 |
| Google Veo 3.1 Fast, 720p | $0.80 |
| Kling 2.6 Pro, sound on | about $1.12 |
| Seedance 2.0, 720p | $1.73 (sale; list $1.92) |
| Seedance 2.5, 720p | $2.59 (sale; list $2.88) |

MiniMax H3 Lite is about 2.5–3.5× cheaper than Sora 2, Veo 3.1 Fast or Kling, and about 5× cheaper than Seedance 2.0. Seedance is stronger on motion and detail; MiniMax H3 Lite is the one that is good enough for a product video at a fraction of the price.

**Compared with Higgsfield:** Higgsfield sells monthly plans (from $15), and its free plan has no monthly credits. It does not offer MiniMax H3 Lite. On WaveSpeed you pay per clip with no subscription, so trying this costs cents.

Prices change. The skill quotes the live price before every generation and waits for your OK.

## The replay trick

Many chart-topping 15-second product videos say everything in the first 7–8 seconds and then play it again. So the skill generates only 8 seconds and builds the replay for free with ffmpeg: 14.9 seconds for $0.32 instead of $0.60.

## What the skill does

1. **Picks a video to remake.** Give it a TikTok, Douyin or Reels link, or let it pick: it searches 647 weekly #1 seller videos from TikTok Shop in 15 markets (the [Awesome TikTok Shop Video Prompts](https://github.com/Clipcat-ai/awesome-tiktok-shop-video-prompts) dataset by Clipcat, CC BY 4.0) and shows you three in your product's category.
2. **Breaks it down shot by shot:** timing, camera, what each action is for, and the sound.
3. **Localises it:** new lines written in your language, your currency, settings your customers know. It copies the structure, never the content.
4. **Asks who appears:** a person described in words, or hands only. No real people.
5. **Quotes, then generates** with MiniMax H3 Lite through the official [WaveSpeed CLI](https://github.com/WaveSpeedAI/wavespeed-cli).
6. **Finishes it with ffmpeg:** the replay, a title, jumping captions, a cart arrow, a call to action, an "AI-generated" label, and loudness set for phones.

Tested on 2026-12-18 by remaking a Spanish chart-topping privacy screen protector video: first take, the cuts landed where they were written, both lines were spoken correctly, $0.32 in all. Side-by-side with the original: **https://nedc.tw/notes/minimax-h3-lite-product-video/**

## Install

### Easiest: paste one sentence into your AI

In Claude Code or Codex, paste:

> Read https://nedc.tw/skill/minimax-h3-lite (source on github.com/nedctw/minimax-h3-lite-viral-product-video) and follow it step by step to remake an overseas viral product video for my own product with MiniMax H3 Lite (I'll give you photos).

### Option A: one command

```bash
npx skills add nedctw/minimax-h3-lite-viral-product-video
```

### Option B: manual

**Claude Code** (all projects):

```bash
git clone https://github.com/nedctw/minimax-h3-lite-viral-product-video
cp -r minimax-h3-lite-viral-product-video/skills/product-video ~/.claude/skills/
```

**Codex** (per project): copy `skills/product-video` into your project's `.agents/skills/` folder.

Start a new session and say what you want, for example "Remake a viral TikTok Shop video for my phone case". On first use the skill checks for the WaveSpeed CLI, ffmpeg and yt-dlp, and walks you through setup.

### Requirements

- Node.js 18+ (for `npm install -g @wavespeed/cli`)
- ffmpeg and yt-dlp
- A WaveSpeed account with credit

## Getting a WaveSpeed key

Sign up at **https://wavespeed.ai/?ref=chiajung**, add credit, then run `wavespeed login` and paste your key into the CLI prompt, never into the chat.

## Commercial use

Checked 2026-12-16, not legal advice:

- **WaveSpeed terms:** you own your outputs; you must also follow the model provider's terms. Outputs may not be copyrightable, and similar outputs can be generated for others.
- **MiniMax API terms:** you keep ownership of generated content; commercial use isn't prohibited. If you publish it, **mark it clearly as AI-generated**.
- MiniMax H3 Lite is API-only. The regional limits of the open-weights *MiniMax H3 Community License* apply to self-hosting that open model, not to this API.
- Remaking means copying a video's structure and timing. Don't reuse its footage, music, lines or brand, and don't make fake reviews or claims your product can't back up.

Sources: [WaveSpeed Terms](https://wavespeed.ai/terms-of-service) · [MiniMax Open Platform Terms](https://platform.minimax.io/protocol/terms-of-service)

## Privacy & safety

- The skill never reads, prints or stores your API key; the CLI keeps it in its own config.
- Prompts and images are sent to WaveSpeed to generate the video.
- Don't generate videos of identifiable real people without consent.

## About

Made by [nedc.tw](https://nedc.tw/), where I write up AI tools I use myself, with real costs and results.

This is an independent project. It is not made, operated or endorsed by WaveSpeedAI, MiniMax or Clipcat. Product names belong to their owners.

## License

MIT
