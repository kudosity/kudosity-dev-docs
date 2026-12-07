---
title: Use your AI assistant
excerpt: >-
  Connect Claude, Cursor, GitHub Copilot or another MCP-compatible assistant to
  Kudosity and send your first message.
deprecated: false
hidden: false
metadata:
  title: Use your AI assistant with Kudosity
  description: >-
    Connect your AI assistant to Kudosity with the MCP server, send a test SMS,
    and give your coding agent the Kudosity docs and Agent Skills.
  robots: index
next:
  description: ''
---
The fastest way to start is the single prompt on [Get started with Kudosity](https://developers.kudosity.com/docs/getting-started#path-a-use-your-ai-assistant). Your assistant connects, checks your setup and sends a test SMS in one conversation.

To go one prompt at a time instead:

1. [Connect your AI assistant](https://developers.kudosity.com/docs/getting-started-with-ai)
2. [Send your first message with AI](https://developers.kudosity.com/docs/first-message-with-ai)

## Teach your coding agent the Kudosity APIs

If you build with a coding agent such as Claude Code, Cursor or GitHub Copilot, install [Agent Skills](https://developers.kudosity.com/docs/agent-skills). They teach your agent which API to use for each channel, how each API authenticates and the payload shapes for SMS, MMS, WhatsApp and RCS.

```bash
npx skills add kudosity/skills
```

For plugins built for Claude Code, GitHub Copilot, Gemini CLI and OpenClaw, see the [AI and agents overview](https://developers.kudosity.com/docs/overview).

## Point any AI tool at the docs

Give your AI tool [developers.kudosity.com/llms.txt](https://developers.kudosity.com/llms.txt). It indexes every page on this site. To get any page as Markdown, add `.md` to its URL.
