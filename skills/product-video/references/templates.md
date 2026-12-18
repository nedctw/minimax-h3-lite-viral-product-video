# Commercial prompt templates (MiniMax H3 Lite, 768p)

Fill the `{…}` slots from the user's request, then run the result through the checklist in `prompt-guide.md`. Each template is one clip of 5–10 s with **one subject, one action, one camera move**. Write the final prompt in English (Chinese is fine for spoken lines only).

Every template ends with the same guard line:

> No text, captions, logos, watermarks or brand marks anywhere on screen.

---

## 1. Product ad — hero shot (text→video or image→video)

Best with image→video: pass a clean product photo as `image`.

```
Live-action commercial product shot, {aspect} vertical/horizontal frame.
A {product, colour, material, size} stands on {surface} in {setting}.
{One action: e.g. a drop of water slides down the side / steam rises / the cap twists open by a hand entering from the right edge}.
Camera: slow {arc shot to the left | push in | truck right} around the product, ending in a steady 2-second hold on the product.
Lighting: {soft key light from the left with a warm rim light | bright natural window daylight}, shallow depth of field, crisp detail, realistic reflections.
Mood: {fresh and clean | warm and cosy | premium and calm}.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```

Defaults: 768p, 6 s, 9:16 for Shorts/Reels, 16:9 for websites.

## 2. Product demo — in use (text→video or image→video)

```
Live-action, realistic everyday footage.
An ordinary {age} {Taiwanese | East Asian | person} with a natural face, wearing {plain clothes}, {uses the product: e.g. presses the button of a small white kettle} in {real setting: a small apartment kitchen in the morning}.
Close-up on the hands and the product; the {result: water starts to boil, steam rises}.
Camera: handheld, slight natural movement, medium close-up.
Lighting: practical light from the window, slight film grain, muted natural colours.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```

Note: generic people only. Never a real, identifiable person without consent.

## 3. Cinematic camera move (text→video)

```
Cinematic live-action shot, 21:9 | 16:9.
{Subject} in {location}, {time of day and weather}.
Camera: {one move: slow aerial push-in | low-angle tracking shot following the subject | crane up revealing the landscape | slow dolly-in to a close-up}.
Lighting: {golden-hour backlight with lens flare | blue-hour city lights reflecting on wet streets}.
Style: shot on a full-frame cinema camera, anamorphic lens, natural film grain, rich but realistic colour grade.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```

## 4. Short-form B-roll / social clip (text→video, 9:16)

```
Vertical 9:16 short-form B-roll, live-action.
{Simple scene: hands pouring iced coffee into a glass on a sunny cafe table}.
{One action}, smooth and satisfying, loopable ending close to the opening frame.
Camera: {static top-down | slow push-in | macro slide along the subject}.
Lighting: bright natural daylight, clean and airy, shallow depth of field.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```

Captions, prices and the call to action are added afterwards in an editor, not generated.

## 5. Animate a photo (image→video)

Describe **only the motion**, not what is already in the picture.

```
{Main subject} {slowly does one thing: turns its head to the left | the hair moves in a light breeze | the waves roll in}.
Background stays stable. Camera: {static | very slow push-in}.
Natural, smooth motion, realistic physics, no morphing.
No text, captions, logos, watermarks or brand marks anywhere on screen.
```

Optional: pass `last_image` when the user wants the clip to end on a specific frame.

---

## Spoken lines (optional)

MiniMax H3 Lite makes its own sound and can speak. Only add a line if the user asks for one:

```
{The woman} (S1) says in {Taiwanese Mandarin | English}, calm and natural: <d>{short line, max ~12 words}</d>
```

Keep it to one short line per clip; longer speech gets cut off or rushed.
