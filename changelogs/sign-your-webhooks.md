---
title: Sign your webhooks
author: Tony Becker
hidden: false
published_at: '2026-12-07T05:21:04.699Z'
type: added
---
# Sign your webhooks

Webhook deliveries can now be signed, so your server can check that each one came from Kudosity and wasn't changed in transit.

## Webhook signing

* **Opt in per webhook:** Signing is off until you turn it on. Existing webhooks keep working as they do now.
* **Standard Webhooks:** Signed deliveries follow the [Standard Webhooks](https://www.standardwebhooks.com) specification and include `webhook-id`, `webhook-timestamp` and `webhook-signature` headers. Verify them with an official Standard Webhooks library for your language.
* **New endpoints:**
  * [`POST /v2/webhook/{id}/signing-secret`](https://developers.kudosity.com/reference/generatewebhooksigningsecret) turns on signing, or rotates the secret if signing is already on.
  * [`GET /v2/webhook/{id}/signing-secret`](https://developers.kudosity.com/reference/getwebhooksigningstatus) shows whether a webhook is signed.
  * [`DELETE /v2/webhook/{id}/signing-secret`](https://developers.kudosity.com/reference/deletewebhooksigningsecret) turns off signing.
* **New guide:** [Verify webhook signatures](https://developers.kudosity.com/docs/validating-webhook-signatures-from-kudosity) covers turning on signing, verifying each delivery, [handling retries](https://developers.kudosity.com/docs/validating-webhook-signatures-from-kudosity#handle-webhook-retries), rotating the secret and turning signing off.

## Webhook deliveries

[About Webhooks](https://developers.kudosity.com/reference/about-webhooks) now explains how deliveries work:

* Respond with any `2xx` status within 5 seconds.
* Kudosity retries a delivery that times out or returns `408`, `429` or a `5xx` status, up to 7 times over about 20 hours. Other errors aren't retried.
* Your webhook `url` must be an absolute `https://` URL whose host resolves to a public address.