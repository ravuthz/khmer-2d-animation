# Khmer 2D Animation

1. Create the Khmer stories
2. Create the Khmer animation videos

All steps use Gemini (or any AI agent that reads `AGENTS.md`).

## Master prompts

| Request                                | Master prompt                                              |
| -------------------------------------- | ---------------------------------------------------------- |
| Generate / make / create a Khmer story | [`prompts/story-generator.md`](prompts/story-generator.md) |
| Generate / make / create a Khmer video | [`prompts/video-generator.md`](prompts/video-generator.md) |

AI agents working in this repo pick the right master prompt automatically from these rules, defined in [`AGENTS.md`](AGENTS.md) (`CLAUDE.md` imports it).
