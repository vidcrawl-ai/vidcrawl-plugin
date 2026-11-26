---
name: summarize-video
description: "Summarize a video from a link with timestamped key points and exact quotes. Use when the user shares a YouTube, TikTok, Instagram, or X video URL and asks what it says, for a summary, notes, takeaways, chapters, or quotes."
---

# Summarize a video

Use this when the user gives a video link and wants to know what is said in it.

## Steps

1. Call `vidcrawl_scrape` with the video `url`. Leave `formats` unset for the default Markdown view, or pass `formats: ["markdown", "segments"]` when the user wants exact quotes or a precise timeline.
2. Read the metadata first: title, author, duration, and chapters. If the video has chapters, use them as the outline.
3. Write the summary from the transcript, not from the title or the description. The description is written by the uploader and can be unrelated to the video.
4. Put a timestamp such as `[04:12]` on every key point so the user can jump to it.
5. Quote sparingly and exactly. Only put words in quotation marks when they appear in the transcript.

## Output

- One sentence saying what the video is and who made it.
- Three to seven key points, each with a timestamp. Match the length the user asked for.
- If the user asked a specific question, answer it first and then give the supporting moments.

## When something is missing

- If the transcript is marked truncated, say which part of the video the summary covers.
- If there is no transcript, say so plainly. Offer to describe what is on screen with `vidcrawl_frames`, or to analyze the video with `vidcrawl_agent`.
- If the tool reports that the usage allowance is used up, tell the user and stop. Do not retry.
