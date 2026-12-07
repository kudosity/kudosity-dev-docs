---
title: Verify webhook signatures
excerpt: Check that a webhook delivery came from Kudosity and wasn't changed in transit
deprecated: false
hidden: false
metadata:
  title: ''
  description: >-
    How to turn on signing for a Transmit Message API webhook and verify its
    Standard Webhooks signature, and how to verify the x-transmitsms-signature
    header on Transmit SMS API callbacks.
  keywords:
    - webhooks
    - webhook signature
    - standard webhooks
    - hmac
    - dlr
  robots: index
next:
  description: ''
---
Verify each webhook delivery before you act on it. A *delivery* is one HTTP request that Kudosity sends to your webhook URL. A valid signature proves that Kudosity sent the request and that the body wasn't changed in transit. Reject any request that fails the check.

Which signature you check depends on the API you set the webhook up with:

| API | How you set up the webhook | Signature header | See |
| --- | --- | --- | --- |
| Transmit Message API | With `POST /v2/webhook` | `webhook-signature` | [Verify Transmit Message API webhooks](#verify-transmit-message-api-webhooks) |
| Transmit SMS API | As a callback URL in **Settings**, on a `send-sms` call, or on a number, keyword or list | `x-transmitsms-signature` | [Verify Transmit SMS API callbacks](#verify-transmit-sms-api-callbacks) |

## Verify Transmit Message API webhooks

Webhooks that you create with `POST /v2/webhook` are signed only after you turn signing on. Signed deliveries follow the [Standard Webhooks](https://www.standardwebhooks.com) specification, so you can verify them with an official Standard Webhooks library instead of writing the cryptography yourself.

### Turn on signing

> ⚠️ Accept unsigned deliveries while signing starts
> You get the secret only when you turn signing on, so your receiver can't verify signatures before then. A delivery that was already being retried when you turn signing on stays unsigned for all of its remaining retries, which can take up to about 20 hours. If your receiver rejects unsigned deliveries straight away, Kudosity drops them without retrying.

To turn on signing for a webhook, you need the webhook's `id` and your API key. To find the `id`, call `GET /v2/webhook`. Your API key is on the **Settings** page under **API Settings**.

1. Call `POST /v2/webhook/{id}/signing-secret`. You don't need a request body.

   ```bash
   curl -X POST https://api.transmitmessage.com/v2/webhook/67e3e4af-62e8-4515-8b67-6f20d0c51ffb/signing-secret \
     -H "x-api-key: your-api-key"
   ```

   The response contains the signing secret:

   ```json
   {
     "data": {
       "type": "HMAC_SHA256",
       "secret": "whsec_tNDDZbq+h+FoVzN1wozhImUeBKV2NP4Q8yN/JmRf1kk=",
       "created_at": "2025-12-03T00:00:00Z",
       "updated_at": "2025-12-03T00:00:00Z"
     }
   }
   ```

   The response is the only time you see the secret, so store it securely. If you lose it, call the endpoint again. That generates a new secret and replaces the old one immediately. See [Rotate the secret](#rotate-the-secret).

2. Update your receiver to verify every delivery that has signature headers, and to accept deliveries that have none. Until you deploy that change, your current receiver keeps accepting deliveries, because the signature headers don't change the body.

3. When deliveries arrive signed, start rejecting unsigned ones. If your endpoint was failing before you turned signing on, Kudosity can still be retrying those deliveries unsigned. Keep accepting unsigned deliveries for about 20 hours to receive them.

### Read the signature headers

Each signed delivery has three headers:

| Header | Contains |
| --- | --- |
| `webhook-id` | The ID of the event. It stays the same on every retry of the delivery, and it's the same for every webhook that receives the event. For V2 deliveries, the `webhook_id` field in the body identifies the webhook. |
| `webhook-timestamp` | When this delivery attempt was signed, in Unix seconds. Each retry is signed again with a new timestamp. |
| `webhook-signature` | The signature: `v1,` followed by a base64-encoded HMAC-SHA256 value. The header can hold more than one signature, separated by spaces. Accept the delivery if any of them matches. |

```http
POST /webhooks/kudosity HTTP/1.1
Content-Type: application/json
webhook-id: 8b0c9d1e-2f3a-4b5c-9d6e-7f8a9b0c1d2e
webhook-timestamp: 1764720000
webhook-signature: v1,DHZ26LoK+CslCrpMESPU0ooba3h+BFnhQpTDWuPw3l4=
```

### Verify each delivery

Use an official Standard Webhooks library. Pass it the full secret, including the `whsec_` prefix, the request headers, and the body exactly as it arrived. The signature covers the raw bytes, so a body that your framework has parsed and serialized again won't verify.

The libraries reject a delivery whose `webhook-timestamp` is more than 5 minutes from your server's clock. This check protects you against replayed requests.

Install the library and a web framework:

```bash Node.js
npm install standardwebhooks express
```
```bash Python
pip install standardwebhooks flask
```

Read the body as raw bytes, verify it, and then parse it:

```javascript Node.js
import express from "express";
import { Webhook } from "standardwebhooks";

const app = express();
const wh = new Webhook(process.env.KUDOSITY_WEBHOOK_SECRET);

app.post(
  "/webhooks/kudosity",
  express.raw({ type: "application/json" }),
  (req, res) => {
    let event;
    try {
      event = wh.verify(req.body, req.headers);
    } catch (err) {
      return res.status(401).send("Invalid signature");
    }

    // Store the event, then acknowledge it.
    console.log(event.event_type, req.headers["webhook-id"]);
    res.sendStatus(204);
  }
);

app.listen(3000);
```
```python Python
import os

from flask import Flask, request
from standardwebhooks.webhooks import Webhook, WebhookVerificationError

app = Flask(__name__)
wh = Webhook(os.environ["KUDOSITY_WEBHOOK_SECRET"])


@app.post("/webhooks/kudosity")
def kudosity_webhook():
    try:
        event = wh.verify(request.get_data(), dict(request.headers))
    except WebhookVerificationError:
        return "Invalid signature", 401

    # Store the event, then acknowledge it.
    print(event["event_type"], request.headers["webhook-id"])
    return "", 204
```

The [Standard Webhooks repository](https://github.com/standard-webhooks/standard-webhooks/tree/main/libraries) lists libraries for other languages, including Go, Java, PHP, Ruby, Rust and C#.

To get a delivery to test with, send an SMS to your own phone with `POST /v2/sms`. A webhook that subscribes to `SMS_STATUS` receives a delivery when the message is sent and another when it's delivered.

### Handle webhook retries

If Kudosity doesn't receive a response from your server in time, it retries the webhook delivery. For example, the connection might drop before Kudosity receives your server's response. Your server can receive the same event more than once.

For V2 deliveries, use the `webhook-id` header and the `webhook_id` field in the body together to recognise repeats. Record the combinations your server has successfully processed. If a delivery has a combination you have already processed, skip processing it again.

The `webhook-id` header identifies the event, while the `webhook_id` field identifies the webhook. If two of your webhooks receive the same event, both deliveries have the same `webhook-id`. Checking both values lets your server distinguish those separate deliveries from retries.

### Respond to a delivery

Return any `2xx` status as soon as you've verified and stored the event, and do the rest of your processing afterwards.

When a signature doesn't verify, return `401`. Kudosity doesn't retry a `401`, so it drops the delivery. That's right for a forged request. But a genuine delivery that you can't verify yet is lost too, for example while you rotate the secret. For the responses that Kudosity retries, and when, see [How deliveries work](https://developers.kudosity.com/reference/about-webhooks#how-deliveries-work).

### Rotate the secret

Calling `POST /v2/webhook/{id}/signing-secret` again generates a new secret and replaces the old one immediately. Kudosity signs each delivery attempt when it sends it, so every attempt after the call uses the new secret. That includes retries of deliveries that were already queued.

To avoid losing deliveries while you switch:

1. Change your receiver to return `503` instead of `401` when a signature doesn't verify. Kudosity retries a `503`, starting 10 seconds later.
2. Call `POST /v2/webhook/{id}/signing-secret`.
3. Update your receiver with the new secret as soon as you have it.
4. Wait a few minutes, and then change the failure response back to `401`.

A delivery that Kudosity sent just before step 2 is signed with the old secret. If your receiver already has the new secret when it arrives, it returns `503`, and Kudosity retries the delivery, signed with the new secret. Waiting a few minutes in step 4 gives those retries time to arrive.

To confirm that the rotation took effect, check the webhook's signing status. Its `updated_at` value is when the current secret was generated.

### Check whether a webhook is signed

To check a webhook's signing status, call `GET /v2/webhook/{id}/signing-secret`:

```bash
curl https://api.transmitmessage.com/v2/webhook/67e3e4af-62e8-4515-8b67-6f20d0c51ffb/signing-secret \
  -H "x-api-key: your-api-key"
```

```json
{
  "data": {
    "enabled": true,
    "type": "HMAC_SHA256",
    "created_at": "2025-12-03T00:00:00Z",
    "updated_at": "2025-12-03T00:00:00Z"
  }
}
```

When `enabled` is `false`, the webhook's deliveries are unsigned. This endpoint never returns the secret.

### Turn off signing

Stop requiring a signature in your receiver first. Then call `DELETE /v2/webhook/{id}/signing-secret`, which returns `204`.

The change takes effect immediately, including for retries of deliveries that were already queued. Unsigned deliveries have no `webhook-id`, `webhook-timestamp` or `webhook-signature` header. If you skip repeated deliveries by `webhook-id`, you need another way to spot them. To turn signing back on, call `POST /v2/webhook/{id}/signing-secret`, which generates a new secret.

### If you can't use a library

The signed content is the `webhook-id` header, the `webhook-timestamp` header and the raw request body, joined with periods: `{webhook-id}.{webhook-timestamp}.{body}`. The HMAC key is the secret without its `whsec_` prefix, base64-decoded. For the rest of the algorithm, see the [Standard Webhooks specification](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md).

#### Signature calculation test

Use these values to check a signature calculation, with or without a library. They also help you debug a body that your framework has changed. Skip the timestamp check for this test, because the timestamp is in the past.

| Input | Value |
| --- | --- |
| Secret | `whsec_tNDDZbq+h+FoVzN1wozhImUeBKV2NP4Q8yN/JmRf1kk=` |
| `webhook-id` | `8b0c9d1e-2f3a-4b5c-9d6e-7f8a9b0c1d2e` |
| `webhook-timestamp` | `1764720000` |
| Body | `{"event_type":"SMS_STATUS","timestamp":"2025-12-03T00:00:00.123456Z","webhook_id":"fd0e6485-b905-44c1-bd55-fee1d0d6d864","webhook_name":"SMS Status Webhook","status":{"id":"e48d3e71-264e-4afb-9c06-edec1f0bb9d4","type":"SMS","sender":"61481074190","recipient":"61400000001","status":"DELIVERED"}}` |
| Expected `webhook-signature` | `v1,DHZ26LoK+CslCrpMESPU0ooba3h+BFnhQpTDWuPw3l4=` |

These values produce the signature in the example headers earlier on this page.

## Verify Transmit SMS API callbacks

> 📘 Applies to the Transmit SMS API
> This section covers callback URLs that you set in **Settings**, on a `send-sms` call, or on a number, keyword or list. Webhooks created with the Transmit Message API use a different signature. See [Verify Transmit Message API webhooks](#verify-transmit-message-api-webhooks).

Kudosity signs each callback with an `x-transmitsms-signature` header. Callbacks are `GET` requests, and the signature covers the callback URL's query string.

### How the signature is built

The header contains a hex-encoded HMAC-SHA256 hash. Kudosity builds it from every query string parameter in the callback URL, in the order they appear. That includes any parameters you added to the URL yourself.

1. Decode the query string into names and values. Every value is a string.
2. Encode the parameters as a JSON object, in the same order. The encoding matches PHP's `json_encode` defaults: no spaces, `/` escaped as `\/`, and each non-ASCII character escaped as `\u` followed by four lowercase hex digits.
3. Calculate the HMAC-SHA256 of that JSON, with your API secret as the key. Your API secret is on the **Settings** page under **API Settings**.
4. Compare the hex-encoded result with the `x-transmitsms-signature` header, using a constant-time comparison.

> ⚠️ Match PHP's JSON encoding
> Most JSON libraries don't escape `/` or non-ASCII characters, so their output differs from PHP's for any callback that contains a URL, an emoji or an accented letter. Escape them yourself, as the following example does.

### Verify a callback

This Node.js example uses Express. It rebuilds the hash from the raw query string and compares it with the header:

```javascript
import crypto from "node:crypto";
import express from "express";

const app = express();
const apiSecret = process.env.KUDOSITY_API_SECRET;

// Encodes the parameters the way PHP's json_encode does by default: in order,
// with "/" escaped and every non-ASCII character as \uXXXX.
function phpJsonEncode(params) {
  const json =
    "{" +
    [...params].map(([name, value]) => JSON.stringify(name) + ":" + JSON.stringify(value)).join(",") +
    "}";
  return json
    .replace(/\//g, "\\/")
    .replace(/[\u0080-￿]/g, (c) => "\\u" + c.charCodeAt(0).toString(16).padStart(4, "0"));
}

function isValidSignature(rawQuery, signature) {
  // A Map keeps each name where it first appears, and a repeated name takes the last value, as PHP does.
  const params = new Map(new URLSearchParams(rawQuery));
  const expected = Buffer.from(
    crypto.createHmac("sha256", apiSecret).update(phpJsonEncode(params)).digest("hex")
  );
  const received = Buffer.from(String(signature ?? ""));
  return received.length === expected.length && crypto.timingSafeEqual(received, expected);
}

app.get("/callbacks/kudosity", (req, res) => {
  const rawQuery = req.originalUrl.split("?")[1] ?? "";
  if (!isValidSignature(rawQuery, req.get("x-transmitsms-signature"))) {
    return res.status(401).send("Invalid signature");
  }

  // Store the callback, then acknowledge it.
  res.sendStatus(200);
});

app.listen(3000);
```

### Signature calculation test

Use these values to check your implementation. The callback URL includes two parameters added by the account owner, `source` and `branch`. They show the `/` and non-ASCII escaping.

| Input | Value |
| --- | --- |
| API secret | `example-api-secret-7f3a9c` |
| Callback URL | `https://example.com/kudosity/dlr?source=sms/au&branch=Z%C3%BCrich&message_id=483979011&mobile=61400000001&datetime=2025-12-03+04%3A18%3A00&status=delivered&user_id=123456&rate=10` |
| JSON that is hashed | `{"source":"sms\/au","branch":"Zürich","message_id":"483979011","mobile":"61400000001","datetime":"2025-12-03 04:18:00","status":"delivered","user_id":"123456","rate":"10"}` |
| Expected `x-transmitsms-signature` | `bf8c625056dc01e64e3a02a1c08be24cb1f252c4b0dfa068c547666a21b06733` |

Your implementation is correct if it produces the expected value from the callback URL and the API secret.
