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
## Create a Kudosity account

Both paths start here. If you already have an account, skip this section.

1. Sign up for a [developer trial](https://kudosity.com/developer-trial?utm_source=website\&utm_medium=banner\&utm_campaign=developer-portal), including your mobile number.
2. Open the verification email and select the link to sign in.

> 🚧 Trial accounts
>
> A trial account can send only to the mobile number you registered at sign-up. Trial messages may be replaced with preconfigured demo text.

## Choose your path

Both paths use the same account and the same API credentials. Pick one.

<Cards columns={2}>
  <Card title="Path A: Use your AI assistant (recommended)" href="#path-a-use-your-ai-assistant" icon="fa-robot">
    Paste one prompt into Claude, Cursor, GitHub Copilot or another assistant that supports the Model Context Protocol (MCP). It connects to Kudosity, checks your setup and sends a test SMS after you approve it.
  </Card>

  <Card title="Path B: Call the API yourself" href="#path-b-call-the-api-yourself" icon="fa-terminal">
    Get your API key and secret, then send an SMS with one HTTP request from your terminal.
  </Card>
</Cards>

## Path A: Use your AI assistant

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

To go one prompt at a time, or to set up Agent Skills for your coding agent, see [Use your AI assistant](https://developers.kudosity.com/docs/use-your-ai-assistant).

## Path B: Call the API yourself

1. [Get your API key and secret](https://developers.kudosity.com/docs/step-2-get-your-api-key)
2. [Send an SMS with the API](https://developers.kudosity.com/docs/step-3-make-an-api-request)
