---
name: product-video
description: Teach and do the remake of an overseas viral product-selling video (照海外爆款做商品短影音) for the user's own product and home market — the same beats, timing and hook as a video that topped TikTok Shop sales in another country, localised into the user's language, currency and everyday settings. Finds a #1-ranked video in the product's category from an open dataset covering 15 markets (or uses a TikTok, Douyin or Reels link the user gives), breaks it down frame by frame, writes a sectioned MiniMax H3 Lite prompt, generates through the official WaveSpeed CLI on the user's own key (talking, with sound, about 2.5–3.5× cheaper than Sora 2, Veo 3.1 or Kling and about 5× cheaper than Seedance 2.0 for the same length), then adds the title, jumping captions, cart arrow, call to action and AI label with ffmpeg. Use when the user asks for 商品短影音 / 蝦皮短影音 / AI 影片生成 商品 / 復刻海外爆款 / 復刻爆款 / 模仿這支爆款 / 帶貨影片 / 帶貨短影音 / 抖音帶貨 / 蝦皮影片 / TikTok Shop 影片 / 商品影片 / product video / UGC ad / remake this viral video.
---

# Remake an overseas viral product video (照海外爆款做商品短影音)

Take a product-selling video that really sold in another market, study it shot by shot, and remake it for the user's own market as a 9:16 video of 8–30 seconds for the user's product: the same beats and timing, new lines in Taiwanese Mandarin (or another language), the same kind of captions and call to action. Copy the structure, never the content. Generation runs on MiniMax H3 Lite through the official WaveSpeed CLI; the user pays WaveSpeed directly with their own key, and this skill never handles keys or money.

Reply in the user's language. Do one step at a time and wait for the user between steps that need their input.

## What it costs

MiniMax H3 Lite image→video, 768p, list price **$0.04 per second** (checked 2026-12-18 with `wavespeed price`): an 8 s clip ≈ $0.32, a 15 s video ≈ $0.60, a 30 s video (two clips) ≈ $1.20. For the comparison with other models see `references/costs.md`. **Pay for the content, not the length:** many chart-topping videos say everything in the first 7–8 s and then replay that part to fill 15 s. Generate only the 8 s ($0.32) and build the replay in post for free (step 7); a 15 s video without replay costs $0.60. Always quote the real price with `wavespeed price` before generating (step 5).

## Step 1 — Tools

Check each and install only after the user says yes:

- `wavespeed --version` → missing: `npm install -g @wavespeed/cli` (Node 18+). Other installers: https://wavespeed.ai/cli
- `ffmpeg -version` and `ffprobe -version` → missing: Windows `winget install Gyan.FFmpeg`, macOS `brew install ffmpeg`, Linux the distro package.
- `yt-dlp --version` (to fetch the video to remake) → `pip install yt-dlp`, Windows `winget install yt-dlp`, macOS `brew install yt-dlp`.

**Windows PowerShell:** the default execution policy blocks the `wavespeed.ps1` shim that npm installs, so a bare `wavespeed …` fails with "running scripts is disabled". Use `wavespeed.cmd …` in every command below. Do not change the user's execution policy.

## Step 2 — WaveSpeed key

Run `wavespeed status`. If no key is set:

1. Ask whether they already have a WaveSpeed account.
2. **New to WaveSpeed:** show this message, translated into the user's language:
   > You need a WaveSpeed account with some credit (pay-as-you-go, no subscription).
   > Sign up here (referral link): https://nedc.tw/go/wavespeed
3. Then they run `wavespeed login` themselves: it opens the access-key page, they click Create key, copy it and paste it into the CLI prompt. Or they set the `WAVESPEED_API_KEY` environment variable.

Never ask the user to paste the key into the chat, never print it, never write it into a project file. Re-run `wavespeed status` to confirm.

## Step 3 — Pick the viral video to remake

The method: take one video that really sold, study it shot by shot, and remake the same structure with the user's product. Ask in one message:

1. **Product photo(s):** 1–3 clear photos, product fully visible.
2. **Product facts:** name, what it is, 2–3 selling points, price or offer, who buys it. Only facts the seller can back up (see Rules).
3. **Where it will be posted** and the spoken language (default: Taiwanese Mandarin for Taiwan users).
4. **A viral video to remake?** A link or a file. If they have none, offer to find one (3B).
5. **Who appears** (ask after step 4 if the chosen video has people). Recommend the simplest: **a fictional person described in words** (nothing to prepare; keep one person to one clip, since a described person looks different in every take) or **hands only**. Only if the user already has a character photo (a fictional or consenting person) use it as the first frame (step 4).

### 3A — The user gives a video

Go to step 4.

### 3B — Find a chart-topping video for this product

Use the open dataset *Awesome TikTok Shop Video Prompts* by Clipcat (CC BY 4.0): every entry is a video that was the week's #1 seller video in its category in one of 15 markets. Fetch the data file (public, no account):

```
curl -L -o viral.jsonl https://raw.githubusercontent.com/Clipcat-ai/awesome-tiktok-shop-video-prompts/main/data/prompts.jsonl
```

Each line is one video with `category` (e.g. `phones-electronics`, `kitchenware`, `beauty-personal-care`, `home-supplies`), `duration_sec`, `video_type`, `hook`, `presenter` (`real-person`, `hands-only`, `no-person`), `voiceover`, `hook_line` (English), `pain_point` and `source` (the TikTok link). Filter for the user's category, 15 s or shorter (one MiniMax H3 Lite clip), and prefer `hands-only` or `no-person` (no face to keep consistent). Show 3 candidates: link, length, type, hook and the opening line in the user's language. The user opens the links and picks one. Credit the dataset if the user publishes the analysis. If nothing fits, use one of the five beat templates in `references/formats.md` instead of a video, and skip step 4's breakdown.

## Step 4 — Break it down shot by shot

Follow `references/analyze-reference.md`: get the file (downloading needs the user's OK; the reference is only studied, never reused), find the cuts, view frames at about 6 per second, zoom into small actions, and write the beats table: time, camera, action and **why it happens**, on-screen text, sound. Note the post-production too: title, caption style, arrows, call to action, music, and whether the second half replays the first.

Then map every row to the user's product and market: same beat, same timing, a new action that makes the same point with their product, new lines written fresh in their language (not a translation of the original's words). Localise what viewers would notice: currency and price (NT$ for Taiwan), places (MRT, convenience store, scooter instead of a subway, a 7-Eleven, a car), and how people talk (short, casual, Taiwanese particles like 欸、超、喔 where natural). Show both tables and change them until the user is happy.

Write the prompt with `references/remake-prompt.md`: one sectioned prompt per clip, a `[Shot N] At 00:0X.000` line per beat, spoken lines word for word.

**First frame.** MiniMax H3 Lite on WaveSpeed takes one picture as the first frame (no extra reference pictures, no voice reference), so the first frame decides how the product looks:

- Shot 1 is the product itself: use the product photo, made 9:16 without stretching:
  ```
  ffmpeg -y -i product.jpg -filter_complex "[0]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=30:5[bg];[0]scale=1080:1920:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -frames:v 1 first1.png
  ```
- Shot 1 is a scene (a desk, a hand, a kitchen): make the opening frame from the product photo with an image-edit model, then check the product still looks right (label, colour, shape) before using it. Quote first: `wavespeed price microsoft/mai-image-2.7/edit …` (about $0.035 on 2026-12-18; run `wavespeed run microsoft/mai-image-2.7/edit -h` for its inputs).
- The product is generic and needs no exact look (a plain screen protector, a cable): text→video with no picture is fine (`minimax/h3-lite/text-to-video -i aspect_ratio=9:16`).

**Plan for the replay.** When the original replays its first half, or when the user wants a 14–15 s video on a small budget, generate only the part with the voice (7–8 s) and replay it in step 7. Tell the user the saving when quoting.

A video longer than 15 s is two clips; clip 2 starts from the last frame of clip 1 (`ffmpeg -y -sseof -0.1 -i clip1.mp4 -frames:v 1 first2.png`) or from its own prepared picture.

## Step 5 — Quote and confirm

For each clip:

```
wavespeed price minimax/h3-lite/image-to-video -i resolution=768p -i duration=<s> -p "price check"
```

Show the total and one line of comparison from `references/costs.md` (if the user mentions Higgsfield, use its Higgsfield section) (for example "the same 15 s on Sora 2 would be about $1.50"). Ask for a yes before generating. If a take is bad, each retake costs the same again: say so.

## Step 6 — Generate

```
wavespeed run minimax/h3-lite/image-to-video --input-file clip1.json -i image=@./first1.png --json > clip1.result.json
```

Put the prompt and settings in `clip1.json`, written as UTF-8 (`{"prompt": "<the whole sectioned prompt>", "resolution": "768p", "duration": 8}`; for text→video add `"aspect_ratio": "9:16"`). **Never pass the sectioned prompt with `-p`**: on Windows, `wavespeed.cmd` cuts an argument at its first line break and drops every option after it, so the model gets only `summary:` at the default 16:9 and 5 s, and the run is still charged. Then download the video from the URL in `clip1.result.json` (`curl -L -o clip1.mp4 <url>`) and check it is 9:16 and the right length with `ffprobe` before anything else.

It uploads the image and waits (usually under a minute). Look at frames of every clip before going on (`ffmpeg -y -i clip1.mp4 -vf fps=2,scale=270:-1,tile=4x4 sheet1.png`, then view the image): product still recognisable, hands natural, no garbled text. If something is badly wrong, tell the user what and offer one retake with a fixed prompt; do not retry automatically.

## Step 7 — Finish with ffmpeg

1. **Join** clips (if two): write `list.txt` with `file 'clip1.mp4'` / `file 'clip2.mp4'` and run `ffmpeg -y -f concat -safe 0 -i list.txt -c copy joined.mp4`. If they differ in format, re-encode instead of `-c copy`.
2. **Overlays, copied from the original's style:** write one `post.ass` file and burn it in. One file avoids font-path escaping problems on Windows. It holds:
   - a **title** at the top while the product is introduced;
   - **captions that jump chunk by chunk with the voice** (2–5 characters each, big yellow with a dark outline, mid-screen like TikTok Shop videos). Time each chunk: find when each line starts and ends by listening, or split the line's slot by character count;
   - the **call to action** near the end ("點下方購物車" / "tap the cart below") with a **red arrow bobbing** toward the platform's cart button;
   - a small **"AI 生成" label** for the whole video.
   ```
   [Script Info]
   ScriptType: v4.00+
   PlayResX: 1080
   PlayResY: 1920

   [V4+ Styles]
   Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
   Style: Title,<font>,92,&H00FFC878,&H00FFFFFF,&H005A2814,&H00000000,-1,0,0,0,100,100,0,0,1,8,0,8,40,40,260,1
   Style: Cap,<font>,112,&H0028E1FF,&H00FFFFFF,&H00191919,&H00000000,-1,0,0,0,100,100,0,0,1,9,0,5,40,40,0,1
   Style: CTA,<font>,88,&H00FFC878,&H00FFFFFF,&H005A2814,&H00000000,-1,0,0,0,100,100,0,0,1,8,0,8,40,40,300,1
   Style: Arrow,<font>,20,&H001414EB,&H00FFFFFF,&H00FFFFFF,&H00000000,0,0,0,0,100,100,0,0,1,4,0,7,0,0,0,1
   Style: AI,<font>,40,&H00FFFFFF,&H00FFFFFF,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,3,10,0,3,40,40,40,1

   [Events]
   Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
   Dialogue: 0,0:00:00.00,9:59:59.00,AI,,0,0,0,,AI 生成
   Dialogue: 0,0:00:00.00,0:00:03.00,Title,,0,0,0,,<title>
   Dialogue: 0,0:00:00.00,0:00:00.70,Cap,,0,0,0,,{\pos(540,1110)}<chunk 1>
   Dialogue: 0,0:00:00.70,0:00:01.30,Cap,,0,0,0,,{\pos(540,1110)}<chunk 2>
   Dialogue: 0,0:00:11.80,0:00:15.00,CTA,,0,0,0,,點下方購物車\N帶一組回家！
   Dialogue: 1,0:00:11.80,0:00:12.20,Arrow,,0,0,0,,{\move(150,1560,150,1600)\p1}m 0 0 l 100 0 l 100 70 l 150 70 l 50 170 l -50 70 l 0 70{\p0}
   Dialogue: 1,0:00:12.20,0:00:12.60,Arrow,,0,0,0,,{\move(150,1600,150,1560)\p1}m 0 0 l 100 0 l 100 70 l 150 70 l 50 170 l -50 70 l 0 70{\p0}
   ```
   (Repeat the two arrow lines, alternating, until the end. The arrow points down; move it with the `\move` x and y to sit over the platform's cart button. Colours are `&HBBGGRR`.) `<font>` with Chinese glyphs: Windows `Microsoft JhengHei`, macOS `PingFang TC`, Linux `Noto Sans CJK TC`. Save as UTF-8.
   ```
   ffmpeg -y -i joined.mp4 -vf "scale=1080:1920,ass=post.ass" -c:a copy captioned.mp4
   ```
   **If the original replays its first half** (common in short TikTok Shop videos, to fill 15 s), do the same in the same command: `-filter_complex "[0:v]trim=0:<A>,setpts=PTS-STARTPTS[a];[0:v]trim=0:<R>,setpts=PTS-STARTPTS[b];[a][b]concat=n=2:v=1,scale=1080:1920,ass=post.ass[v];[0:a]atrim=0:<A>,asetpts=PTS-STARTPTS,apad=whole_dur=<A+R>[aud]" -map "[v]" -map "[aud]" -c:v libx264 -crf 18 -c:a aac captioned.mp4`, where `<A>` is where the voice ends and `<R>` the length replayed; music (item 4) then fills the quiet replay.
   Look at a frame during the captions and one during the call to action: readable, not under the platform's buttons.
3. **Loudness:** MiniMax H3 Lite audio is often very loud. Normalise for phones: `ffmpeg -y -i captioned.mp4 -c:v copy -af loudnorm=I=-14:TP=-1.5:LRA=11 final.mp4`.
4. **Music:** the prompt asks MiniMax H3 Lite for no music, so the voice stays clean. If the original has music, ask the user for a track they have the rights to (or the platform's own music library when posting) and mix it under the voice, as loud as the original has it; never pull music from the reference video or random sites. Normalise loudness after mixing.

## Step 8 — Hand over

Give the user: the final file path, the cost (quoted total; exact charge with `wavespeed usage`), and a sidecar `product-video/<name>.json` with the model ID, prompts, inputs, caption text, prediction IDs and date, so it can be remade. Remind them:

- Turn on the platform's AI-generated label when posting (TikTok: "AI-generated content"; YouTube: altered or synthetic content).
- Check the captions and the spoken line for typos before posting.

## Rules

- **No fake reviews.** The voice line and captions may describe the product and what it does, but never invent a personal experience the seller did not have ("I've used it for three months", "my skin cleared up"), invent sales numbers, or fake customer testimonials. Health, cosmetic and food claims must be ones the seller can prove. Misleading ads can break consumer-protection and fair-trade law (in Taiwan: 公平交易法, 食品安全衛生管理法, 化粧品衛生安全管理法).
- **No real people** (celebrities, creators from the reference video, anyone) without consent; no deepfakes. WaveSpeed's terms forbid them.
- **Imitate structure, not content.** Never reuse the reference video's footage, audio, voice, music, logo or exact script.
- **Commercial use** (checked 2026-12-16): WaveSpeed's terms give the customer ownership of outputs, subject to the model provider's terms; MiniMax's API terms let users keep ownership and do not forbid commercial use, but require a prominent mark that the content is AI-generated when offered to the public (the "AI 生成" label in step 7 covers this). AI output may not be protected by copyright. Link https://wavespeed.ai/terms-of-service and https://platform.minimax.io/protocol/terms-of-service if asked; this is not legal advice.
- **Spending:** quote before every paid run, never retry a failed or bad take on your own, and stop at the user's budget.

## Only a single clip?

If the user just wants one clip (not a selling video), skip steps 3–4 and 7: write one prompt with `references/prompt-guide.md` (text→video uses `minimax/h3-lite/text-to-video` with `-i aspect_ratio=9:16|16:9|1:1|4:3|3:4|21:9`), quote, generate. `references/templates.md` has five starting prompts.
