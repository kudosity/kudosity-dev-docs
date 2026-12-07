---
title: Get started with Kudosity
excerpt: >-
  Send your first message in a few minutes, with your AI assistant or directly
  from the API.
deprecated: false
hidden: false
metadata:
  title: Get started with Kudosity
  description: >-
    Connect your AI assistant to Kudosity with one prompt and send your first
    test SMS, or call the API directly.
  robots: index
next:
  description: ''
---
There are two ways to send your first message. Both use the same account and the same API credentials.

| Path | Best for |
| --- | --- |
| [**With your AI assistant**](#send-your-first-message-with-your-ai-assistant) (recommended) | You work in Claude, Cursor, GitHub Copilot or another assistant that supports the Model Context Protocol (MCP). You paste one prompt, and your assistant connects to Kudosity, checks your setup and sends a test SMS after you approve it. |
| [**With the API**](#send-your-first-message-with-the-api) | You want to see and run the HTTP request yourself. |

## Create a Kudosity account

If you already have an account, skip this section.

Sign up for a [developer trial](https://kudosity.com/developer-trial?utm_source=website\&utm_medium=banner\&utm_campaign=developer-portal), then verify your email address. For details, see [Step 1: Create a Kudosity account](https://developers.kudosity.com/docs/step-1-create-a-kudosity-account).

> 🚧 Trial accounts
>
> A trial account can send only to the mobile number you registered at sign-up. Trial messages may be replaced with preconfigured demo text.

## Send your first message with your AI assistant

Copy this prompt and paste it into your AI assistant:

```text
Help me connect Kudosity to this AI app and send my first test SMS. Guide me one step at a time.

1. **Connect**
   Reuse an existing Kudosity MCP connection if available. Otherwise, help me add the hosted server:
   https://developers.kudosity.com/mcp

If you cannot configure this app directly, give me the steps. If you need to know which app I’m using, ask.

2. **Set up access**
   Use the official MCP guide for authentication:
   https://developers.kudosity.com/docs/mcp

Explain where to enter the credentials needed for sending an SMS. I can find them under Developers > API Settings in Kudosity. Do not ask me to paste credentials into this conversation.

3. **Check the setup**
   Confirm which tools are available and use a documented read-only check to verify the access needed. Clearly explain anything you cannot verify. Access to documentation alone does not confirm account access.

4. **Send a test**
   Help me prepare one SMS to my own mobile number. Ask for any missing details, including the sender. For a trial account, use my registered mobile number. Explain that this is a real send and normal account charges may apply.

Show me the sender, recipient and message, then wait for my explicit approval. Send it once.

5. **Check the result**
   Report the message ID and returned status. Check delivery if the available tools support it. Do not treat an accepted request as confirmed delivery or resend if the outcome is uncertain.

Finish by suggesting three useful things I could try next.
```

Your assistant then works through five steps with you:

1. **Connect.** It connects to the [Kudosity MCP server](https://developers.kudosity.com/docs/mcp), or gives you the steps if it can't change its own configuration.
2. **Set up access.** It tells you where to enter your API key and secret, which you'll find in Kudosity under **Developers** > **API Settings**. You never paste them into the chat.
3. **Check the setup.** It runs a read-only check and tells you what works and what it couldn't verify.
4. **Send a test.** It shows you the sender, recipient and message, and sends nothing until you approve.
5. **Check the result.** It reports the message ID and the status the API returned.

> 🚧 This sends a real SMS
>
> Send the test to your own phone. Normal account charges apply.

To go through the same flow one prompt at a time, use [Getting started with AI](https://developers.kudosity.com/docs/getting-started-with-ai) and then [Get your first message working with your AI assistant](https://developers.kudosity.com/docs/first-message-with-ai).

### Teach your coding agent the Kudosity APIs

If you build with a coding agent such as Claude Code, Cursor or GitHub Copilot, install [Agent Skills](https://developers.kudosity.com/docs/agent-skills). They teach your agent which API to use for each channel, how each API authenticates and the payload shapes for SMS, MMS, WhatsApp and RCS.

```bash
npx skills add kudosity/skills
```

For plugins built for Claude Code, GitHub Copilot, Gemini CLI and OpenClaw, see the [AI and agents overview](https://developers.kudosity.com/docs/overview).

### Point any AI tool at the docs

Give your AI tool [developers.kudosity.com/llms.txt](https://developers.kudosity.com/llms.txt). It indexes every page on this site. To get any page as Markdown, add `.md` to its URL.

## Send your first message with the API

1. [Step 1: Create a Kudosity account](https://developers.kudosity.com/docs/step-1-create-a-kudosity-account)
2. [Step 2: Get your API key and secret](https://developers.kudosity.com/docs/step-2-get-your-api-key)
3. [Step 3: Send an SMS with the API](https://developers.kudosity.com/docs/step-3-make-an-api-request)
