---
name: analyze-short-video
description: "Break down a short-form video such as a TikTok, Instagram Reel, or YouTube Short: hook, structure, on-screen text, pacing, and call to action. Use when the user asks why a short video works, wants a script or shot breakdown, or is studying a competitor ad or creator."
---

# Break down a short-form video

Short videos carry much of their message in on-screen text and cuts. Use this to analyze one as a piece of content.

## Steps

1. Call `vidcrawl_scrape` with the video `url` to get the transcript, metadata, and storyboard.
2. Call `vidcrawl_frames` for the opening second and for each moment where the storyboard shows a clear change of scene or new on-screen text.
3. Build a timeline from the transcript and the frames together.

## Output

- **Hook (first three seconds):** the exact opening line and what is on screen.
- **Structure:** the beats in order, each with a timestamp, for example problem, proof, demonstration, payoff.
- **On-screen text:** captions and overlays as written, with timestamps.
- **Call to action:** what the viewer is asked to do, and when.
- **Script:** the spoken words in order when the user asks for a script.

## Ground rules

- Report what is in the video. Keep observations ("the product appears at 00:04") separate from judgments ("this likely holds attention because...").
- Do not estimate views, revenue, or audience reactions beyond the numbers the metadata returns.
- This reads public videos only. If a link is private, removed, or region-locked, say that it could not be read.
