---
title: 'Step 2: Get your API key and secret'
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Your API key and API secret are on the **API Settings** page in Kudosity.

1. Sign in to Kudosity.
2. Select **Developers** > **API Settings**.
3. Under **API credentials**, copy your **API key**.
4. If you haven't set an API secret, select **Set secret**, enter a long random string, and then select **Save secret**.

Which credentials you need depends on the API:

| API | Base URL | Authentication |
| --- | --- | --- |
| V2 | `https://api.transmitmessage.com` | API key in the `x-api-key` header |
| V1 | `https://api.transmitsms.com` | HTTP Basic with your API key and API secret |

For more detail, see [Authentication](https://developers.kudosity.com/reference/authentication).

> 📘 Using an AI assistant?
>
> Store your credentials in your assistant's MCP configuration or in environment variables. Don't paste them into a chat. The [Kudosity MCP server guide](https://developers.kudosity.com/docs/mcp) shows where they go for each client.
