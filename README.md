# PixVibe skill for AI agents

An [Agent Skill](https://agentskills.io) that lets your AI agent compress, convert, resize, crop and clean up images, PDFs and videos with [PixVibe](https://pixvibe.ai), right in the user's own browser.

The point is privacy. Files the agent adds from the user's device are processed inside the browser tab and never uploaded, so the agent can handle a contract scan, an ID or a personal photo without sending it to an online service. Nothing to install, and one file at a time is free without an account.

The agent needs a browser it can drive: Claude in Chrome, Playwright, computer use, or similar.

## What it covers

Compress an image or a PDF (optionally to a target size), convert image formats, PDF to images, images to PDF, resize, crop, upscale, remove a background, remove photo metadata, make a passport or ID photo, compress a video.

## Install

**Claude Code**

```
/plugin marketplace add Funovate-Technology/pixvibe-skills
/plugin install pixvibe@pixvibe
```

**GitHub Copilot CLI** (reads the same marketplace file)

```
copilot plugin marketplace add Funovate-Technology/pixvibe-skills
copilot plugin install pixvibe@pixvibe
```

**Gemini CLI**

```
gemini extensions install https://github.com/Funovate-Technology/pixvibe-skills
```

**OpenClaw** (from [ClawHub](https://clawhub.ai/funovate/skills/pixvibe))

```
clawhub install @Funovate/pixvibe
```

**Any agent that reads Agent Skills** (Codex, Cursor and others)

```
npx skills add Funovate-Technology/pixvibe-skills
```

Or copy [`skills/pixvibe`](skills/pixvibe) into your agent's skills folder.

## Example

> "Compress this contract scan so it fits under 2 MB, then attach it to the form."

The agent opens `https://pixvibe.ai/tools/compress-pdf?level=smaller&agent=<its name>&from=skill`, adds the PDF from the user's disk to the page, waits until the page reports `done`, downloads `<name>-compressed.pdf` and continues with the form. The PDF never leaves the computer.

## How it stays private

The free tools run in the browser (WebAssembly and Web Workers). Each tool page shows a "Processed locally · 0 files uploaded" badge that lists every request the page sends, so the user can check for themselves. More at https://pixvibe.ai/local-processing.

Pro tools on PixVibe (the cloud HD options) do upload files; the skill tells the agent to ask the user before using them.

## What data goes where

The skill only tells the agent how to use pixvibe.ai pages. It has no code of its own and talks to no other service.

- **Files added from the device**: read by the browser tab and processed there. Their contents and names are not sent to pixvibe.ai.
- **Files passed as `img=<url>`**: already public. The browser fetches them directly; if the other site blocks cross-origin reads, pixvibe.ai relays the file to the browser without storing it.
- **What pixvibe.ai receives**: normal page requests, plus anonymous usage events (which tool, its settings, the agent name you pass in `agent=`, and an anonymous visitor cookie). No file contents, file names or IP addresses are stored with these events. They are kept as usage statistics. See https://pixvibe.ai/privacy.
- **Pro tools** (cloud HD options) do upload the file, are deleted within 24 hours, and need the user's account. The skill tells the agent to ask first.

## Updates

`SKILL.md` is generated from PixVibe's [Agent Fast Lane guide](https://webforagents.org/site/pixvibe.ai/agent-fast-lane), so it follows the site's URL parameters. Please do not edit it by hand in a pull request; open an issue instead.

## License

MIT-0. PixVibe is made by Funovate Technology, Tokyo, Japan.
