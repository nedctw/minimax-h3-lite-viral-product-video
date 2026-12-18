# MiniMax H3 Lite prompt optimisation

Rewrite the user's idea with these rules before quoting the price. Show the user the final prompt.

## Structure (one paragraph per line, in this order)

1. **Format** — live-action / animation / 3D, and the frame (9:16 vertical, 16:9, 21:9).
2. **Subject** — one main subject, concretely described (material, colour, size, age, clothing). Generic people only.
3. **Action** — one clear action that fits the clip length. 5 s ≈ one action, 10 s ≈ two linked actions at most.
4. **Camera** — shot size (close-up / medium / wide) **and** one camera move (push-in, pull-out, orbit, pan, tilt, tracking, crane, handheld, static). Always state the shot size, otherwise framing comes out wide.
5. **Lighting and look** — light source and direction, time of day, depth of field, colour grade.
6. **Guard line** — `No text, captions, logos, watermarks or brand marks anywhere on screen.`

Write the description in English (MiniMax's official H3 prompt guide asks for English descriptions). Spoken lines stay word for word in their own language.

Camera moves are written in plain English, not in brackets: Push In / Pull Out, Pan, Truck, Tilt, Pedestal, Zoom, Arc Shot (orbit), Tracking Shot, Static Shot, Shake, POV, Roll. Add "at slow speed" or "with small amplitude" only when it should not be medium. (The bracketed `[Push in]` commands are for the older Hailuo models, not H3.)

For a clip with a cut (10–15 s only), write `[Shot 2] At 00:05.000, the camera cuts to …`. Do not add a cut that only changes distance; use a camera move instead.

## Rules that raise the success rate

- **No on-screen text.** MiniMax H3 Lite draws garbled pseudo-text on signs, labels and posters. Ask for plain, unprinted packaging and add captions, prices or logos later in an editor.
- **Attach every prop to a hand or a surface.** "An umbrella slides into frame" gives a floating umbrella; write "a hand holding an umbrella reaches in from the right edge".
- **One camera move per clip.** Combining orbit + zoom + pan makes the motion messy.
- **End product shots on a 2-second hold** so the clip can be used as an end card.
- **Natural beats polished for realism.** "Clean polished advertising style, beautiful model" looks obviously AI. Prefer "realistic film photography, ordinary person with a natural face, practical light, slight film grain, muted natural colours".
- **Say what to show, not what to avoid.** "No snow" still produces snow patches; describe the ground instead ("dry asphalt pavement").
- **Logos and brand text on moving products blur.** For brand accuracy use image→video with a real product photo and keep the product mostly still.
- **Image→video: describe only the motion.** Do not re-describe the picture; that fights the image. Describe how the action starts, develops and ends, and what stays still. With `last_image`, describe one continuous shot that moves step by step toward the last frame.
- **Fast or complex motion** (running, fighting, many people, hands doing fine work) fails more often. Slow, simple motion succeeds most.
- **Real people, celebrities, brands and copyrighted characters**: do not prompt for them (consent and moderation).

## Sound

MiniMax H3 Lite generates its own audio (ambience, effects, and speech if a line is written). WaveSpeed's MiniMax H3 Lite endpoints have no switch to turn audio off, so control it in the prompt: end with one sentence for sound (`Sound: quiet cafe ambience and a soft glass clink.`) and one for music with concrete instruments and tempo (`Music: light acoustic guitar at a relaxed tempo.`) or `No music.`

Spoken line format: `The woman (S1) says in Taiwanese Mandarin, calm and natural: <d>這一瓶，夏天剛剛好。</d>` One short line per clip.

The audio can be loud: suggest normalising it before publishing. If the user wants silence or their own music, add `No music.` and replace the audio afterwards.

## Example

User: 「幫我做一支冷泡茶的廣告」

Optimised (9:16, 6 s):

```
Live-action commercial product shot, 9:16 vertical frame.
A clear glass bottle of cold-brew oolong tea with a plain unprinted cork cap stands on a light oak table beside a sunny window.
A single drop of condensation slides slowly down the bottle while tea leaves drift gently inside.
Camera: close-up, slow orbit to the left around the bottle, ending in a steady 2-second hold.
Lighting: bright natural daylight from the window, soft backlight making the tea glow amber, shallow depth of field, crisp realistic reflections.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```
