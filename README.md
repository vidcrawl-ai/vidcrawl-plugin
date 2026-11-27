# VidCrawl

VidCrawl lets Claude, Cursor, and Google Antigravity understand public videos. Paste a link from YouTube, TikTok, Instagram, or X and ask what the video says, what it shows, or how several videos compare.

## What you can ask

- "Summarize this video with timestamps: <link>"
- "What does the slide at 12:40 say?"
- "Find recent videos about sourdough starters and compare their advice."
- "Break down the hook and structure of this Reel."

## What is in this plugin

| Component | What it does |
| --- | --- |
| VidCrawl connector | Five read-only tools: read a video's transcript and metadata, get still frames, find videos, analyze videos with citations, and check your remaining usage. |
| `summarize-video` skill | Timestamped summaries and exact quotes from a video link. |
| `watch-video` skill | Reads slides, code, charts, and other on-screen content at specific moments. |
| `research-videos` skill | Finds and compares several videos on a topic, with sources. |
| `analyze-short-video` skill | Breaks down the hook, structure, and on-screen text of a short-form video. |

## Setup

1. Install the plugin.
   - Claude: install VidCrawl from the plugin directory.
   - Cursor: install VidCrawl from the Cursor Marketplace.
   - Antigravity: run `agy plugin install https://github.com/vidcrawl-ai/vidcrawl-plugin`.
2. When the assistant first uses a VidCrawl tool, sign in to your VidCrawl account in the window that opens and select **Allow**. You can create an account on that page.

Documentation: https://vidcrawl.com/docs/connector

## What this plugin connects to and sends

The plugin runs no code on your machine. It has no hooks, scripts, or local servers.

Its tools call one remote server, `https://vidcrawl.com/mcp/connector`, operated by Arcolabs. A tool call sends the arguments the assistant chooses for that call (the video link, timestamps, a search query, or your question about a video) and the access token issued when you signed in, which identifies your VidCrawl account. VidCrawl then reads the public video and returns its transcript, metadata, and frames.

The plugin does not read your files, your conversation history, or the assistant's memory. Requests are tied to the VidCrawl account you signed in with. Reading videos, getting frames, live searches, and analyses count against that account's usage allowance; checking your usage and searching videos VidCrawl has already read do not, unless you also ask it to read each result in full.

VidCrawl is an independent service. It is not affiliated with YouTube, TikTok, Instagram, or X, and it reads publicly available videos only.

## Privacy Policy

https://vidcrawl.com/privacy

## Support

support@vidcrawl.com

## License

MIT. See [LICENSE](LICENSE).
