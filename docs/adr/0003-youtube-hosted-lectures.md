# 0003. Lecture videos hosted on YouTube

Status: Accepted (reasoning to be confirmed by the author)

## Context
Sign language lessons are video. Storing and streaming video yourself is costly and slow to build.

## Decision
Teachers paste a YouTube URL when creating a lecture. The app extracts the video ID and embeds the player.

## Consequences
- No video storage or bandwidth cost, and adaptive streaming for free.
- Dependent on YouTube availability and its terms. A removed video breaks a lecture.
- Videos cannot be access-controlled beyond YouTube's own visibility settings.
