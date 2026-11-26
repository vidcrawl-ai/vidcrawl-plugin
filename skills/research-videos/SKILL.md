---
name: research-videos
description: "Research a topic across several videos and report what they say, with sources and timestamps. Use when the user asks to find videos about something, compare how different creators or channels cover a topic, or collect evidence from video content."
---

# Research a topic across videos

Use this when one video is not enough: the user wants to find videos, compare them, or gather evidence.

## Steps

1. Call `vidcrawl_search` with a focused `query` and `source: "live"` to find current videos. Keep `limit` small, around five, unless the user asks for more.
2. Pick the results that match the question. Judge by title, channel, and duration. Skip results that are clearly off topic rather than reading everything.
3. For each video worth reading, call `vidcrawl_scrape` with its URL. Read the transcript.
4. For a question that needs both the spoken words and the visuals of several videos, call `vidcrawl_agent` with the `urls` and a precise `prompt`. Start with `effort: "low"` and raise it only when the answer is thin.
5. Report findings per video and then across videos.

## Output

- A short answer to the user's question.
- Evidence grouped by video: title, channel, link, and the timestamped moments that support each point.
- Where the videos agree, where they disagree, and what none of them covers.

## Ground rules

- Attribute every claim to the video it came from. Do not blend sources into unattributed statements.
- A search result's title is not evidence. Only cite what the transcript or the frames show.
- If a video could not be read, name it and say so. Do not fill the gap from memory.
