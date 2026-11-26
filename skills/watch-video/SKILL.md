---
name: watch-video
description: "Look at what is shown on screen in a video: slides, code, charts, products, on-screen text, or a specific moment. Use when the user asks what a video shows, what a slide or screen says, what happens at a timestamp, or wants details the transcript alone cannot give."
---

# See what is on screen

A transcript only carries what was said. Use this when the answer depends on what was shown.

## Steps

1. Call `vidcrawl_scrape` with the video `url`. The result includes storyboard contact sheets: small frames sampled across the whole video at a fixed `interval_sec`, so tile number N shows roughly N x interval_sec seconds. For the exact time of every tile, call it again with `formats: ["storyboard"]`.
2. Use the storyboard to find where the relevant visuals are. Combine it with the transcript to pick exact moments, for example the second a speaker says "as you can see on this slide".
3. Call `vidcrawl_frames` with `timestamps_sec` for those moments. Ask for a few well-chosen frames, at most 20 per call, not a dense sweep.
4. Read each returned frame and check its reported source. When a video only offers a preview frame, the frame is lower resolution and reports the nearby time it was taken from, which can differ from the time you asked for. Say so if that limits what you can read.
5. Describe only what is visible. If text is too small or blurred to read, say that instead of guessing.

## Good uses

- Reading a slide, a code sample, a terminal, or a chart that the speaker refers to.
- Checking what product, place, or person appears at a given moment.
- Comparing two moments, such as a before and after.

## Keep it efficient

Start from the storyboard. Request frames only for moments the storyboard or transcript points to.
