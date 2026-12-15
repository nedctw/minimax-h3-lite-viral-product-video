# H3-Lite Video Skill for Claude Code & Codex

[繁體中文](README.zh-TW.md)

A free agent skill that lets **Claude Code** or **Codex** make short videos with **MiniMax H3-Lite** — just ask in plain language:

> "Make a 5-second vertical video of a lighthouse at dusk, slow push-in."
> "Animate this photo: ./cat.png, the cat slowly turns its head."

The skill uses the official [WaveSpeed CLI](https://github.com/WaveSpeedAI/wavespeed-cli) with **your own API key** (pay-as-you-go, no subscription). It:

- supports **text → video** and **image → video** (optional last frame)
- **rewrites your idea into an H3-friendly prompt** (structure, camera, no garbled on-screen text) — based on MiniMax's official H3 prompt guide plus real test runs
- ships **ready-made templates**: product hero shot, product in use, cinematic camera move, short-form B-roll, animate a photo
- shows the **estimated cost before generating** and waits for your OK
- **downloads the result** to `./h3-lite-output/` and saves a JSON sidecar with the exact prompt and settings, so anyone can reproduce it

## Cost

H3-Lite on WaveSpeed (list price, checked 2026-12-16):

| Resolution | Price | 5 s clip | 15 s clip |
|---|---|---|---|
| 768p | $0.04 / s | $0.20 | $0.60 |
| 480p | $0.025 / s | $0.125 | $0.375 |

Prices can change; the skill always quotes the live price with `wavespeed price` first.

Real examples with prompts and actual costs: **https://nedc.tw/** *(showcase page coming soon)*

## Install

### Option A — one command (any supported agent)

```bash
npx skills add nedctw/h3-lite-video-skill
```

### Option B — manual

**Claude Code** (all projects):

```bash
git clone https://github.com/nedctw/h3-lite-video-skill
cp -r h3-lite-video-skill/skills/h3-lite-video ~/.claude/skills/
```

**Codex** (per project): copy `skills/h3-lite-video` into your project's `.agents/skills/` folder.

Then start a new session and ask for a video. On first use the skill checks for the WaveSpeed CLI and your API key and walks you through setup.

### Requirements

- Node.js 18+ (for `npm install -g @wavespeed/cli`), or the standalone installers the skill offers
- A WaveSpeed account with credit

## Getting a WaveSpeed key

- Sign up with my referral link: **https://wavespeed.ai/?ref=REPLACE_WITH_AFFILIATE_CODE**
- Or sign up directly: https://wavespeed.ai

> **Disclosure:** the first link is an affiliate link. If you sign up through it, I earn a commission from WaveSpeed on your top-ups, at no extra cost to you. The skill works the same either way.

Then run `wavespeed login` and paste your key into the CLI prompt (never into the chat).

## Commercial use

Checked 2026-12-16, not legal advice:

- **WaveSpeed terms:** you own your outputs; you must also follow the model provider's terms. Outputs may not be copyrightable, and similar outputs can be generated for others.
- **MiniMax API terms:** you keep ownership of generated content; commercial use isn't prohibited. If you publish or offer it to the public, **mark it clearly as AI-generated**.
- H3-Lite is API-only. The regional limits of the open-weights *MiniMax H3 Community License* (excluding the US/EU/UK/KR) apply to self-hosting the open model, not to this API.

Sources: [WaveSpeed Terms](https://wavespeed.ai/terms-of-service) · [MiniMax Open Platform Terms](https://platform.minimax.io/protocol/terms-of-service)

## Privacy & safety

- The skill never reads, prints or stores your API key; the CLI keeps it in its own config.
- Prompts and images are sent to WaveSpeed to generate the video.
- Don't generate videos of identifiable real people without consent. Label published videos as AI-generated.

## Not affiliated

This is an independent community project. It is not made, operated or endorsed by WaveSpeedAI or MiniMax. Product names belong to their owners.

## License

MIT
