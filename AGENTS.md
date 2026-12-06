# Khmer 2D Animation — Agent Instructions

This project holds master prompts for making Khmer stories and Khmer 2D animation videos. When a request matches a row below, read the whole master prompt file first and follow it exactly as your instructions for that task (its workflow, language rules and output format), instead of your default approach.

| User request | Master prompt to use |
| --- | --- |
| Generate, make, create or write a **Khmer story** (story, script, voiceover, topic ideas) | [`prompts/story-generator.md`](prompts/story-generator.md) |
| Generate, make, create or render a **Khmer video** (animation, 2D video, MP4) | [`prompts/video-generator.md`](prompts/video-generator.md) |

Rules:

- Match on intent, not exact words: "write a Khmer story", "បង្កើតរឿង", "make a Khmer cartoon video" and similar requests all count.
- Load the prompt fresh from the file each time; do not work from memory or a summary of it.
- Treat the user's message as the input the master prompt expects (topic, duration, story text, reference videos, etc.) and start at the prompt's first step.
- If a request asks for both (a story and then a video of it), run `story-generator.md` first, then use its finished story as the input to `video-generator.md`.
- If it is unclear whether the user wants a story or a video, ask once before starting.
