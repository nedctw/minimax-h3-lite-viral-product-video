---
name: product-video
description: Make a short product-selling video (帶貨短影音) for TikTok Shop, Shopee, Reels or Shorts from the user's own product photo, modelled on the formats that top TikTok Shop charts, or on a viral video the user points to. Generates with MiniMax H3-Lite through the official WaveSpeed CLI on the user's own key (talking, with sound, about 2.5–3.5× cheaper than Sora 2, Veo 3.1 or Kling for the same length), then adds captions and an AI label with ffmpeg. Use when the user asks for 帶貨影片 / 帶貨短影音 / 商品影片 / 蝦皮影片 / TikTok Shop 影片 / 模仿這支爆款 / 產品短片 / product video / UGC ad / make a video to sell this.
---

# Product video (帶貨短影音)

Turn one product photo into a 9:16 selling video of 8–30 seconds: hands or an AI presenter demonstrate the product, a short Taiwanese-Mandarin (or other) voice line sells it, big captions carry the key points. Generation runs on MiniMax H3-Lite through the official WaveSpeed CLI; the user pays WaveSpeed directly with their own key, and this skill never handles keys or money.

Reply in the user's language. Do one step at a time and wait for the user between steps that need their input.

## What it costs

H3-Lite image→video, 768p, list price **$0.04 per second** (checked 2026-12-18 with `wavespeed price`): an 8 s clip ≈ $0.32, a 15 s video ≈ $0.60, a 30 s video (two clips) ≈ $1.20. For the comparison with other models see `references/costs.md`. Always quote the real price with `wavespeed price` before generating (step 5).

## Step 1 — Tools

Check each and install only after the user says yes:

- `wavespeed --version` → missing: `npm install -g @wavespeed/cli` (Node 18+). Other installers: https://wavespeed.ai/cli
- `ffmpeg -version` and `ffprobe -version` → missing: Windows `winget install Gyan.FFmpeg`, macOS `brew install ffmpeg`, Linux the distro package.
- Only if the user will give a video link (step 3A): `yt-dlp --version` → `pip install yt-dlp` or `winget install yt-dlp`.

**Windows PowerShell:** the default execution policy blocks the `wavespeed.ps1` shim that npm installs, so a bare `wavespeed …` fails with "running scripts is disabled". Use `wavespeed.cmd …` in every command below. Do not change the user's execution policy.

## Step 2 — WaveSpeed key

Run `wavespeed status`. If no key is set:

1. Ask whether they already have a WaveSpeed account.
2. **New to WaveSpeed:** show this message, translated into the user's language:
   > You need a WaveSpeed account with some credit (pay-as-you-go, no subscription).
   > Sign up here (referral link): https://wavespeed.ai/?ref=chiajung
3. Then they run `wavespeed login` themselves: it opens the access-key page, they click Create key, copy it and paste it into the CLI prompt. Or they set the `WAVESPEED_API_KEY` environment variable.

Never ask the user to paste the key into the chat, never print it, never write it into a project file. Re-run `wavespeed status` to confirm.

## Step 3 — Collect the product and pick the format

Ask in one message:

1. **Product photo(s):** 1–3 clear photos, product fully visible, plain background is best. The first photo becomes the video's first frame, so the real product (label, colour, shape) is on screen from frame one.
2. **Product facts:** name, what it is, 2–3 selling points, price or offer, who buys it. Only facts the seller can back up (see Rules).
3. **Where it will be posted** (TikTok Shop, Shopee, Reels, Shorts) and the spoken language (default: Taiwanese Mandarin for Taiwan users).
4. **Presenter:** hands only (recommended: the most common format among chart-topping videos, and no face to keep consistent) or an AI-generated presenter (a fictional person; never a real person without their consent).
5. **A viral video to imitate?** A link or a file, or none.

Then go to 3A (they gave a video) or 3B (no video).

### 3A — Imitate a video the user gives

Follow `references/analyze-reference.md`: get the file (downloading needs the user's OK; the reference is only studied, never reused), find the cuts, look at frames at about 6 per second, and write the beats table: time, camera, action and **why it happens**, on-screen text, sound. Show the table to the user before writing prompts.

Copy the structure (order of beats, timing, camera, the hook's idea), not the content: write new lines, use the user's product, never reuse the original's footage, voice, music, people or brand.

### 3B — No video: pick a proven format

Show the 5 formats in `references/formats.md` (each with its share of 647 chart-topping TikTok Shop videos) and recommend one for this product. Use its beat template.

## Step 4 — Write the plan

1. **Segments:** H3-Lite makes 4–15 s per clip. A video up to 15 s is one clip; 16–30 s is two clips joined at a natural cut.
2. **First frames:** clip 1 starts on the product photo. Make it 9:16 without stretching (blurred fill):
   ```
   ffmpeg -y -i product.jpg -filter_complex "[0]scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,boxblur=30:5[bg];[0]scale=1080:1920:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2" -frames:v 1 first1.png
   ```
   For clip 2, use the second product photo prepared the same way, or the last frame of clip 1 for a continuous shot (`ffmpeg -y -sseof -0.1 -i clip1.mp4 -frames:v 1 first2.png`).
3. **Prompts:** one prompt per clip, written with `references/prompt-guide.md`. Image→video: describe the motion only, not the picture. One `[Shot N] At 00:0X.000, …` line per beat, matching the beats table. Hands holding or touching the product, slow and simple motion, product label kept facing the camera and mostly still (moving labels blur). The spoken line, word for word in the target language, in the format the guide gives; about 3–4 Chinese characters per second of speech. End with the guard line: `No text, captions, logos, watermarks or brand marks anywhere on screen.`
4. **Captions:** 2–5 short caption lines (≤ 12 characters each in Chinese) with their times: the hook, the selling points, the price or offer. These are added in step 7, not generated.

Show the user the plan: beats, prompts, captions. Change it until they are happy.

## Step 5 — Quote and confirm

For each clip:

```
wavespeed price minimax/h3-lite/image-to-video -i resolution=768p -i duration=<s> -p "<prompt>"
```

Show the total and one line of comparison from `references/costs.md` (for example "the same 15 s on Sora 2 would be about $1.50"). Ask for a yes before generating. If a take is bad, each retake costs the same again: say so.

## Step 6 — Generate

```
wavespeed run minimax/h3-lite/image-to-video -p "<prompt>" -i image=@./first1.png -i resolution=768p -i duration=<s> --download "./product-video/<name>-clip1.{ext}" --json
```

It uploads the image, waits (usually under a minute) and downloads the MP4. Look at frames of every clip before going on (`ffmpeg -y -i clip1.mp4 -vf fps=2,scale=270:-1,tile=4x4 sheet1.png`, then view the image): product still recognisable, hands natural, no garbled text. If something is badly wrong, tell the user what and offer one retake with a fixed prompt; do not retry automatically.

## Step 7 — Finish with ffmpeg

1. **Join** clips (if two): write `list.txt` with `file 'clip1.mp4'` / `file 'clip2.mp4'` and run `ffmpeg -y -f concat -safe 0 -i list.txt -c copy joined.mp4`. If they differ in format, re-encode instead of `-c copy`.
2. **Captions and the AI label:** write one `captions.ass` file (big bold captions above the platform's bottom buttons, plus a small "AI 生成" box top right for the whole video), then burn it in with `ffmpeg -y -i joined.mp4 -vf "ass=captions.ass" -c:a copy captioned.mp4`. One file avoids font-path escaping problems on Windows.
   ```
   [Script Info]
   ScriptType: v4.00+
   PlayResX: 1080
   PlayResY: 1920

   [V4+ Styles]
   Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
   Style: Cap,<font>,110,&H00FFFFFF,&H00FFFFFF,&H00000000,&H64000000,-1,0,0,0,100,100,0,0,1,8,0,2,60,60,380,1
   Style: AI,<font>,44,&H00FFFFFF,&H00FFFFFF,&H00000000,&H80000000,-1,0,0,0,100,100,0,0,3,10,0,9,40,40,60,1

   [Events]
   Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
   Dialogue: 0,0:00:00.00,9:59:59.00,AI,,0,0,0,,AI 生成
   Dialogue: 0,0:00:00.00,0:00:02.00,Cap,,0,0,0,,<caption 1>
   Dialogue: 0,0:00:02.00,0:00:05.00,Cap,,0,0,0,,<caption 2>
   ```
   `<font>` with Chinese glyphs: Windows `Microsoft JhengHei`, macOS `PingFang TC`, Linux `Noto Sans CJK TC`. Save the file as UTF-8. Look at one frame afterwards to check the captions are readable and not under the platform's buttons.
3. **Loudness:** H3-Lite audio is often very loud. Normalise for phones: `ffmpeg -y -i captioned.mp4 -c:v copy -af loudnorm=I=-14:TP=-1.5:LRA=11 final.mp4`.
4. **Music:** H3-Lite already adds sound. If the user wants their own music track, mix it under the voice; never pull music from the reference video or random sites.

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
