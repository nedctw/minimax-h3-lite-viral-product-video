# Cost comparison

Quoted on 2026-12-18 (Seedance rows the same day, generate_audio on, which does not change the price) with `wavespeed price` on WaveSpeed (same platform, same day), converted to one 8-second vertical clip. Prices change: re-quote before telling the user a number.

| Model | Sound and speech | 8 s clip |
|---|---|---|
| **MiniMax H3 Lite, 768p** | yes | **$0.32** |
| OpenAI Sora 2, 720p | yes | $0.80 |
| Google Veo 3.1 Fast, 720p, audio on | yes | $0.80 |
| Kling 2.6 Pro, sound on | yes | about $1.12 |
| Seedance 2.0 Mini, 720p | yes | $0.77 |
| Seedance 2.0 Fast, 720p | yes | $1.28 |
| Seedance 2.0, 720p | yes | $1.73 (sale; list $1.92) |
| Seedance 2.5, 720p | yes | $2.59 (sale; list $2.88) |
| Wan 2.2, 480p | no | $0.24 |
| Seedance 1 Pro Fast | no | $0.10 |

What to tell the user:

- Among models that make a talking clip with sound in one go, MiniMax H3 Lite costs about **2.5–3.5× less** than Sora 2, Veo 3.1 Fast or Kling, and about **5× less than Seedance 2.0** (8× less than Seedance 2.5) for the same length.
- Be fair about quality: Seedance 2.x is a top model for motion and detail; MiniMax H3 Lite is the cheap one that is good enough for a product video, as the privacy-protector remake shows.
- Silent models can be cheaper per second, but then the voice-over and lip movement have to be made separately.
- Do not call MiniMax H3 Lite "the cheapest"; say "the cheapest of the models that talk".

Typical video costs on MiniMax H3 Lite 768p ($0.04/s): 8 s $0.32 · 15 s $0.60 · 30 s $1.20, plus any retakes.

**Replay trick:** a 15 s TikTok Shop video often says everything in its first 7–8 s and then replays it. Generating 8 s and replaying it in post gives a 14.9 s video for $0.32 instead of $0.60. Tested on a remake of a Spanish chart-topping privacy screen protector video (2026-12-18): one take, cuts exactly where written, $0.32 in all.

## WaveSpeed vs Higgsfield

Checked 2026-12-18 on https://higgsfield.ai/pricing (prices change; re-check before quoting).

| | WaveSpeed | Higgsfield |
|---|---|---|
| How you pay | Pay per use, no subscription | Monthly plan: Starter $15 (200 credits), Plus $39 (1,000), Ultra $79 (3,000); cheaper if billed yearly. The free plan has no monthly credits |
| Money needed to make one 8 s talking clip | $0.32 | At least one month of a plan ($15) |
| MiniMax H3 Lite (talks, with sound, $0.04/s) | Yes | Not offered |
| An 8 s clip with sound on the nearest model | MiniMax H3 Lite $0.32 | Kling 2.6 with sound, about 16 credits: about $0.62 at the Plus monthly rate, about $1.20 at Starter's |
| Seedance 2.0, 720p, 8 s | $1.73 | about 35 credits: about $1.37 at the Plus monthly rate |
| Driven by your own AI (CLI / MCP) | Official CLI, every model | Has MCP and CLI, but the plans' unlimited and free generations are web-only, not via MCP/CLI |

What to tell the user: for a few videos a month, or for trying the method, WaveSpeed costs cents with nothing to subscribe to. Higgsfield suits people who generate a lot every month in its web app and want its own tools (unlimited image models on some plans). Do not claim WaveSpeed is cheaper for every model or every heavy user.
