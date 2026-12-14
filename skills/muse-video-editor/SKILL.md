---
name: video-editor
description: Cut, caption, and assemble vertical video with ffmpeg
version: 1.0.0
---

## What it does
Takes a source video and produces a vertical (9:16) cut with burned-in
captions. Output is a single H.264/AAC file ready for short-form platforms.

## Prerequisites
- `ffmpeg` and `ffprobe` on `PATH`
- Read access to `~/workspace/input`
- Write access to `~/workspace/output`

## Verify environment
Run this before anything else:

    command -v ffmpeg && command -v ffprobe

If either is missing, stop and report: `MISSING_DEP: ffmpeg`. Do not attempt a
fallback encoder.

## Steps
1. Confirm the source exists:

       test -f ~/workspace/input/source.mp4

   If it does not exist, report `MISSING_INPUT: ~/workspace/input/source.mp4`.

2. Probe the dimensions before touching the file:

       ffprobe -v error -select_streams v:0 -show_entries stream=width,height \
         -of csv=p=0 ~/workspace/input/source.mp4

3. Ensure the output directory exists:

       mkdir -p ~/workspace/output

4. Run the cut:

       bash scripts/cut.sh ~/workspace/input/source.mp4 ~/workspace/output/final.mp4

5. Confirm the result is a real file and report its path and size:

       ls -lh ~/workspace/output/final.mp4

## Never assume
- Never assume the input is already 9:16 — always probe first.
- Never assume `~/workspace/output` exists — `mkdir -p` it.
- Never overwrite an existing output without confirming with the user first.
- Never assume the source has an audio track — check with
  `ffprobe -select_streams a -show_entries stream=codec_type -of csv=p=0`.

## Output
`~/workspace/output/final.mp4` — H.264, 1080x1920, AAC audio, `-crf 20`.

## Failure handling
- `ffprobe` fails → the file is not valid video. Report `BAD_INPUT`.
- `cut.sh` exits non-zero → surface its stderr verbatim. Do not retry blindly.
- Output is 0 bytes → report `EMPTY_OUTPUT` and stop.

<!-- YOUFLOW1-CURRENT-START -->
## YouFlow 1 (current, Git-FED Dec 13-14, 2026)

0. Hook: black and white, slow zoom, bottom pop-up subtitles ON the hook. Hook must land on SPEECH, not silence. Builder refuses a mostly-silent hook. Hook sound checked.
1. Remove silence. NEVER create silence. Creating silence means the workflow was not followed.
2. Bad words cut, Dolphin sound, subtitles keep the word.
3. Moderator talk cut.
4. SOUND EFFECT OPTIMIZATION: no sound should be significantly higher than the other sounds, and none of them should be significantly higher than Git-FED voice. Every sound measured against the other sounds and against his voice, numbers side by side. Any sound significantly higher = FAIL, lower it, measure again. ALL sounds, every video.
5. Subscribe GIF at start.
6. Fast Whoosh in and out, chime full.
7. Bottom pop-up subtitles.
8. Live chat transparent, avatar bottom right, pop-up cards 4 per 2 minutes.
9. Main end fade, outro whoosh. Nothing ends abruptly.
10. TTS opinion card, fade out, ad fade in and out.
11. His end card, fanfare fade.
12. LISTEN CHECK: sound scanner tool listens to the WHOLE finished video, reports silent stretches and levels at hook, intro, main, middle, end, summary, ad, end card. Silent stretch over 2 seconds = FAIL. Silent beginning = FAIL.
13. LISTEN AGAIN after any fix, new numbers.
14. Eyes plus sound watch. Frames alone is not watching.
15. PROOF in every report: episode number, title, sound scan numbers, Drive link. No proof = not done.
16. Show Git-FED videos ONE BY ONE. No upload until pass.
17. Titles file with every batch.

If a silent video ships again, the workflow was not used.
<!-- YOUFLOW1-CURRENT-END -->

## Leo and Spider-Man memes (Git-FED Dec 14, 2026)
Leo and Spider-Man memes are allowed WITH NO SOUND, NO FADE, hard in and out, his voice keeps going underneath. Silent meme only, never meme audio, never fading a meme in or out. Appropriate timing, joke already there.
