---
name: h3-lite-video
description: Generate short videos (4–15 s) with MiniMax H3-Lite from a text prompt or an image, using the official WaveSpeed CLI with the user's own API key. Shows the estimated cost before generating and downloads the result. Use when the user asks to make, generate or animate a video clip, turn a picture into a video, or mentions H3 / H3-Lite / 文生影片 / 圖生影片 / 做一支影片 / 讓這張圖動起來.
---

# H3-Lite video

Make a 4–15 second video clip with MiniMax H3-Lite through the official WaveSpeed CLI (`wavespeed`). The user pays WaveSpeed directly with their own key; this skill never handles money or keys.

Reply in the user's language. Keep each step short.

## Models and prices

| Mode | Model ID | Required inputs |
|---|---|---|
| Text → video | `minimax/h3-lite/text-to-video` | `prompt` |
| Image → video | `minimax/h3-lite/image-to-video` | `prompt`, `image` (first frame); optional `last_image` |

Inputs: `resolution` = `768p` (default) or `480p`; `duration` = 4–15 seconds (default 5); text→video also takes `aspect_ratio` = `16:9` (default), `9:16`, `1:1`, `4:3`, `3:4`, `21:9`. Image→video follows the image's own ratio.

List price on WaveSpeed (checked 2026-12-16): **768p $0.04 per second, 480p $0.025 per second**. A 5 s 768p clip ≈ $0.20. Prices can change: always confirm with `wavespeed price` (step 3).

## Step 1 — CLI installed?

Run `wavespeed --version`. If the command is missing, ask the user before installing, then:

- Any OS with Node.js 18+: `npm install -g @wavespeed/cli`
- macOS / Linux without Node: `curl -fsSL https://raw.githubusercontent.com/WaveSpeedAI/wavespeed-cli/main/install.sh | bash`
- Windows PowerShell without Node: `irm https://raw.githubusercontent.com/WaveSpeedAI/wavespeed-cli/main/install.ps1 | iex`

## Step 2 — API key set?

Run `wavespeed status`. If it shows an API key (masked), go to step 3. If it says the key is "not set":

1. Ask whether they already have a WaveSpeed account.
2. **Already have an account:** they run `wavespeed login` themselves (it opens the access-key page; they paste the key into the CLI prompt), or set the `WAVESPEED_API_KEY` environment variable. Go to step 3.
3. **New to WaveSpeed:** show this message, translated into the user's language, with both links:

   > To generate videos you need a WaveSpeed account with some credit (pay-as-you-go, no subscription).
   > - Sign up with the skill author's referral link: https://wavespeed.ai/?ref=REPLACE_WITH_AFFILIATE_CODE
   >   **Disclosure:** this is an affiliate link. If you sign up through it, the author of this free skill earns a commission from WaveSpeed on your top-ups. It costs you nothing extra.
   > - Or sign up directly, without referral: https://wavespeed.ai
   >
   > After signing up and adding credit, run `wavespeed login` and paste your key there.

   Then wait for the user to finish and re-run `wavespeed status`.

Never ask the user to paste their API key into the chat, never print it, and never write it into any file in the project.

## Step 3 — Build the request and show the cost

1. Pick the mode: an image path or URL given → image→video; otherwise text→video.
   - Local image: pass it as `-i image=@./path/to/file.png` (the CLI uploads it). A URL is passed as `-i image=https://…`.
2. Fill in settings. Always use `768p` unless the user explicitly asks for 480p. Defaults: `5` s, and for text→video `16:9` — but use `9:16` when the user mentions Shorts, Reels, TikTok, vertical or 直式.
3. Write the prompt:
   - If the request is a product ad, product demo, cinematic shot, short-form B-roll, or "animate this photo", start from the matching template in `references/templates.md`.
   - Always optimise the prompt with the rules in `references/prompt-guide.md` (structure, no on-screen text, one camera move, props attached to hands, motion-only for image→video).
   - Keep the user's intent; never add real people's names, brands or logos. Show the final prompt to the user.
   - If the user says "use my prompt as is", skip the rewrite but still add the no-text guard line.
4. Get the price without charging:
   ```
   wavespeed price minimax/h3-lite/text-to-video -i resolution=768p -i duration=5 -i aspect_ratio=9:16 -p "<prompt>"
   ```
   (For image→video use the image-to-video model ID and the same `-i image=@…`; add `--upload` only if the quote needs the image.)
   If the price command fails, estimate from the table above (duration × per-second price) and say it is an estimate from the list price.
5. Show a short summary: mode, resolution, duration, ratio, prompt, **estimated cost in USD**, and where the file will be saved. Ask for a yes before generating. Skip the question only if the user already approved a budget that covers it in this conversation.

## Step 4 — Generate and download

Run (it waits for the result and downloads it):

```
wavespeed run minimax/h3-lite/text-to-video -p "<prompt>" -i resolution=768p -i duration=5 -i aspect_ratio=9:16 --download "./h3-lite-output/<short-name>-{index}.{ext}" --json
```

For image→video:

```
wavespeed run minimax/h3-lite/image-to-video -p "<prompt>" -i image=@./photo.png -i resolution=768p -i duration=5 --download "./h3-lite-output/<short-name>-{index}.{ext}" --json
```

Use a short ASCII `<short-name>` from the idea (e.g. `lighthouse-dusk`). Generation usually takes a few minutes.

## Step 5 — Report and make it reproducible

1. Tell the user the saved file path, the prediction ID from the JSON, and the estimated cost. The exact charge is visible with `wavespeed usage` or `wavespeed billings`.
2. Save a sidecar file next to the video, `./h3-lite-output/<short-name>.json`, containing: model ID, all inputs (prompt, resolution, duration, ratio, image file name), estimated cost, prediction ID and date. Anyone can re-run the same request from it.

## If something fails

- Insufficient balance: suggest `wavespeed top-up` (opens the top-up page) and stop.
- Input rejected: run `wavespeed run <model-id> -h` to see the live input schema and fix the input.
- Failed generation: report the error; do not retry automatically more than once, because retries may cost money.

## Rules

- Do not generate videos of identifiable real people without their consent, or anything meant to deceive (WaveSpeed's terms forbid deepfakes and require consent for real likenesses).
- When the user publishes the video, suggest labelling it as AI-generated.
- Commercial use (checked 2026-12-16): WaveSpeed's terms say the customer owns the outputs and must follow the model provider's terms; MiniMax's API terms let users keep ownership of generated content and do not forbid commercial use, but require a prominent mark that the content is AI-generated when it is offered to the public. Neither says "ads are allowed" in so many words, and AI output may not be protected by copyright. Tell the user this if they ask, link https://wavespeed.ai/terms-of-service and https://platform.minimax.io/protocol/terms-of-service, and say it is not legal advice.
- H3-Lite is a hosted model; the regional limits of the open-weights "MiniMax H3 Community License" do not apply to API use.
