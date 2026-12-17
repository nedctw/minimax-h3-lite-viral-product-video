# Analyse a reference video

The point is to copy the **structure** of a video that sells (beats, timing, camera, what the hook does), never its content. An imitation is judged beat by beat, so look closely before writing anything: a missed beat or a misread action wastes a paid take.

## 1. Get the file

- If the user gives a file, use it.
- If they give a link, ask before downloading. Then: `yt-dlp -o ref.mp4 "<url>"`. For TikTok, the `/share/video/<id>` or `vm.tiktok.com` form of the link tends to work better than `/@user/video/<id>`. If the download fails, ask the user to save the video and give you the file.
- The file is for study only. Do not put any of it in the output.

## 2. Measure it

```
ffprobe -v error -show_entries format=duration -of csv=p=0 ref.mp4
ffmpeg -i ref.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time
```

The second command lists the hard cuts (`pts_time`). Soft cuts and whip pans may not show; check them by eye in step 3.

## 3. Look at it

Make contact sheets of the whole video at about 6 frames per second, a few seconds per sheet, and view each image:

```
ffmpeg -y -ss 0 -t 4 -i ref.mp4 -vf "fps=6,scale=240:-1,tile=6x4" sheet-00.png
ffmpeg -y -ss 4 -t 4 -i ref.mp4 -vf "fps=6,scale=240:-1,tile=6x4" sheet-04.png
```

Zoom into small actions (a finger pressing, a hand turning the product) with a crop: `-vf "fps=10,crop=iw/2:ih/2:iw/4:ih/3,scale=360:-1,tile=5x4"`.

For each beat ask **why it happens**: what is the hand proving, what is the joke, what does the viewer learn. Write the reason, not only the pose. A pose with no reason means it has been misread.

## 4. Listen to it

- Speech: if the video has subtitles, `yt-dlp --write-auto-subs --skip-download` may fetch them. If a local Whisper is installed, use it. Otherwise ask the user what is said, or work from the on-screen text.
- Sound: name each sound from the picture first (a click when the lid closes, a whoosh on a cut), then note its time. Note whether there is music, its style and roughly how loud it is against the voice.

## 5. Write the beats table and show it

| # | Time | Camera (size, angle, move) | Action and why | On-screen text | Sound |
|---|---|---|---|---|---|

Then map each row to the user's product: the same beat, the same timing, a new action that makes the same point with their product, a new line in their language. Show both tables to the user before writing prompts.

## 6. After generating

Put the original and the new video side by side and check every row: timing of each beat, camera behaviour, the action's point, caption times. Fix or tell the user about every mismatch before handing over.

```
ffmpeg -y -i ref.mp4 -i final.mp4 -filter_complex "[0]scale=-2:960[a];[1]scale=-2:960[b];[a][b]hstack" -an compare.mp4
```
