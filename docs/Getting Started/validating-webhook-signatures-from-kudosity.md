---
title: Verify webhook signatures
excerpt: Check that a webhook delivery came from Kudosity and wasn't changed on the way
deprecated: false
hidden: false
metadata:
  title: ''
  description: >-
    How to turn on signing for a Transmit Message API webhook and verify its
    Standard Webhooks signature, and how to verify the x-transmitsms-signature
    header on classic Transmit SMS API callbacks.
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
Verify that each webhook request came from Kudosity before you act on it. A valid signature proves that Kudosity sent the request and that nobody changed the body on the way, so you can safely reject anything else.

Which signature you check depends on how you set up the webhook:

| How you set up the webhook | Signature header | Read |
| --- | --- | --- |
| With the Transmit Message API (`/v2/webhook`) | `webhook-signature` | [Verify Transmit Message API webhooks](#verify-transmit-message-api-webhooks) |
| As a callback URL in **Settings**, on a `send-sms` call, or on a number, keyword or list (Transmit SMS API) | `x-transmitsms-signature` | [Verify classic callbacks](#verify-classic-callbacks) |

## Verify Transmit Message API webhooks

Webhooks that you create with `POST /v2/webhook` are signed only after you turn signing on for them. Signed deliveries follow the [Standard Webhooks](https://www.standardwebhooks.com) specification, so you can verify them with an official Standard Webhooks library instead of writing the cryptography yourself.

### Before you begin

* A webhook created with `POST /v2/webhook`, and its `id`. To list your webhooks, call `GET /v2/webhook`.
* Your API key, from the **Settings** page under **API Settings**.
* A receiver that can read the request body exactly as it arrived. The signature covers the raw bytes, so a body that your framework has parsed and serialized again won't verify.

### Turn on signing

Call `POST /v2/webhook/{id}/signing-secret` with the webhook's `id`. You don't need a request body.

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

> ⚠️ Store the secret now
> The `secret` is returned only in this response. You can't read it back later. If you lose it, call the same endpoint again to generate a new one.

Signing starts within about 30 seconds. A delivery that was already queued when you turned signing on, and any retry of that delivery, can still arrive unsigned.

### Read the signature headers

Each signed delivery carries three headers:

| Header | Contains |
| --- | --- |
| `webhook-id` | The ID of the event. It stays the same on every retry of the delivery. |
| `webhook-timestamp` | When the delivery attempt was signed, in Unix seconds. Each retry is signed again with a new timestamp. |
| `webhook-signature` | One or more signatures, separated by spaces. Each signature is `v1,` followed by a base64-encoded HMAC-SHA256 value. |

```http
POST /webhooks/kudosity HTTP/1.1
Content-Type: application/json
webhook-id: 8b0c9d1e-2f3a-4b5c-9d6e-7f8a9b0c1d2e
webhook-timestamp: 1764720000
webhook-signature: v1,DHZ26LoK+CslCrpMESPU0ooba3h+BFnhQpTDWuPw3l4=
```

### Verify each delivery with a library

The official libraries check the signature and reject a timestamp that is more than 5 minutes from your server's clock, which protects you against replayed requests. Pass the library the full secret, including the `whsec_` prefix.

#### Node.js

Install the library:

```bash
npm install standardwebhooks express
```

Read the body as raw bytes, verify it, then parse it:

```javascript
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

    // Process the event, then acknowledge it.
    console.log(event.event_type, req.headers["webhook-id"]);
    res.sendStatus(204);
  }
);

app.listen(3000);
```

#### Python

Install the library:

```bash
pip install standardwebhooks flask
```

Verify the raw body with `request.get_data()`:

```python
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

    # Process the event, then acknowledge it.
    print(event["event_type"], request.headers["webhook-id"])
    return "", 204
```

Libraries for other languages, including Go, Java, PHP, Ruby, Rust and C#, are listed in the [Standard Webhooks repository](https://github.com/standard-webhooks/standard-webhooks/tree/main/libraries).

### Verify a delivery without a library

If no library fits your stack, follow these steps:

1. Remove the `whsec_` prefix from the secret, and base64-decode the rest. The result is the HMAC key.
2. Build the signed content by joining the `webhook-id` header, the `webhook-timestamp` header and the raw request body with periods: `{webhook-id}.{webhook-timestamp}.{body}`.
3. Calculate the HMAC-SHA256 of the signed content with the key, and base64-encode the result.
4. Split the `webhook-signature` header on spaces. For each entry, remove the `v1,` prefix and compare the rest with your value using a constant-time comparison. Accept the delivery if any entry matches.
5. Reject the delivery if `webhook-timestamp` is more than 5 minutes before or after your server's current time.

To check your implementation, use these values. They produce the signature in the example headers above. Skip step 5 for this test, because the timestamp is in the past.

| Input | Value |
| --- | --- |
| Secret | `whsec_tNDDZbq+h+FoVzN1wozhImUeBKV2NP4Q8yN/JmRf1kk=` |
| `webhook-id` | `8b0c9d1e-2f3a-4b5c-9d6e-7f8a9b0c1d2e` |
| `webhook-timestamp` | `1764720000` |
| Body | `{"event_type":"SMS_STATUS","timestamp":"2025-12-03T00:00:00.123456Z","webhook_id":"fd0e6485-b905-44c1-bd55-fee1d0d6d864","webhook_name":"SMS Status Webhook","status":{"id":"e48d3e71-264e-4afb-9c06-edec1f0bb9d4","type":"SMS","sender":"61481074190","recipient":"61400000001","status":"DELIVERED"}}` |
| Expected `webhook-signature` | `v1,DHZ26LoK+CslCrpMESPU0ooba3h+BFnhQpTDWuPw3l4=` |

### Ignore repeated deliveries

Kudosity retries a delivery that fails, so your receiver can get the same event more than once. Every attempt carries the same `webhook-id`, so record the IDs you have processed and skip any you have seen.

If two of your webhooks subscribe to the same event, each delivery carries the same `webhook-id`. To tell them apart, combine `webhook-id` with the `webhook_id` field in the body, which identifies the webhook.

### Respond to a delivery

Return any `2xx` status as soon as you have verified and stored the event. The rest of your processing can happen afterwards.

When a signature doesn't verify, return `401`. Kudosity doesn't retry `4xx` responses other than `408` and `429`, so the delivery is dropped. That's what you want for a forged request, but it also applies to a genuine delivery that your receiver can't verify yet, for example while you rotate the secret.

### Rotate the secret

To replace the secret, call `POST /v2/webhook/{id}/signing-secret` again. The response contains a new secret, and the old one stops working at once. Deliveries are signed with the new secret from their next attempt, including retries of deliveries that were already queued.

To avoid losing deliveries while you switch:

1. Have your receiver return `503` instead of `401` when a signature doesn't verify. Kudosity retries `503` responses, starting 10 seconds later.
2. Call `POST /v2/webhook/{id}/signing-secret` and update your receiver with the new secret.
3. Change the failure response back to `401`.

To confirm that the rotation took effect, call `GET /v2/webhook/{id}/signing-secret`. Its `updated_at` value is the time the current secret was generated.

### Check whether a webhook is signed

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

When `enabled` is `false`, the webhook's deliveries are unsigned. The secret itself is never returned by this endpoint.

### Turn off signing

Stop requiring a signature in your receiver first. Then call `DELETE /v2/webhook/{id}/signing-secret`, which returns `204`.

The change takes effect immediately, including for retries of deliveries that were already queued. Unsigned deliveries carry no `webhook-id`, `webhook-timestamp` or `webhook-signature` header, so if you skip repeated deliveries by `webhook-id`, you need another way to spot them. To turn signing back on, call `POST /v2/webhook/{id}/signing-secret`, which generates a new secret.

## Verify classic callbacks

> 📘 Applies to the Transmit SMS API
> This section covers callback URLs that you set in **Settings**, on a `send-sms` call, or on a number, keyword or list. Webhooks created with the Transmit Message API use a different signature. See [Verify Transmit Message API webhooks](#verify-transmit-message-api-webhooks).

Kudosity signs classic callbacks with an `x-transmitsms-signature` HTTP header.

### How the signature is built

The `x-transmitsms-signature` header contains an HMAC-SHA256 hash. It's calculated over the callback's query string parameters, encoded as JSON, with your account's API secret as the key.

### Sample PHP script

This PHP script shows how the hash is built. Use it as a guide for code that checks `x-transmitsms-signature` against the query string parameters and your API secret.

```php
<?php
$params = [
  'message_id' => 'example_message_id',
  'mobile' => 'example_mobile_number',
  'datetime' => 'example_datetime',
  'status' => 'delivered',
  'user_id' => 'example_user_id',
  'rate' => 10,
];

$builturl = "https://example-url.com";
$builturl .= (strpos($builturl, '?') ? '&' : '?') . http_build_query($params);
$secret = 'your_api_secret';

echo "URL: {$builturl}\n";
$query = parse_url($builturl, PHP_URL_QUERY);
parse_str($query, $hashparams);
$json = json_encode($hashparams);

echo "JSON: {$json}\n";
$hash = hash_hmac('sha256', $json, $secret);
echo "Generated Hash: {$hash}\n";
?>
```

To use the script:

1. Replace the values in `$params` with the query string parameters from the callback.
2. Set `$builturl` to the callback's target URL.
3. Set `$secret` to the API secret from the **Settings** page.

> ⚠️ Keep the parameter order
> Build the hash with the parameters in the exact order they appear in the callback. A different order produces a different hash. Tools such as Webhook.site can reorder parameters when they display a request, so don't copy the order from them.

### Sample delivery receipt (DLR) callback

Example send:

<Image align="center" className="border" border={true} src="https://files.readme.io/365d90a4ceb7c41bc97539f7781b7dfba65b4c0a1d64ea88c9e1c59f84023ab9-Screenshot_2024-11-12_at_4.11.10_pm.png" />

The DLR callback captured on Webhook.site:

<Image align="center" className="border" border={true} src="https://files.readme.io/949842c9c5b80fe03eaa41bc1334fdb507d6548bdd26e87f0bea080e9d787c3a-Screenshot_2024-11-12_at_4.12.31_pm.png" />

The `x-transmitsms-signature` header on that callback was `27b6822a9014c87da728cd510d51c7731464f59274fddc4e14959df712956f72`. The script's output for the same parameters:

```text
URL: https://webhook.site/fdf0e2c2-c4bb-42d4-8405-0ab90e16aec9?message_id=483979011&mobile=XXXXXXX&datetime=2021-04-26+04%3A18%3A00&status=delivered&user_id=XXXXXXX&rate=10
array(6) {
  ["message_id"]=>
  string(9) "483979011"
  ["mobile"]=>
  string(11) "XXXXXXXXXXX"
  ["datetime"]=>
  string(19) "2021-04-26 04:18:00"
  ["status"]=>
  string(9) "delivered"
  ["user_id"]=>
  string(5) "XXXXX"
  ["rate"]=>
  string(2) "10"
}
JSON: {"message_id":"483979011","mobile":"XXXXXXXXX","datetime":"2021-04-26 04:18:00","status":"delivered","user_id":"XXXXXX","rate":"10"}
Built: 27b6822a9014c87da728cd510d51c7731464f59274fddc4e14959df712956f72
```
