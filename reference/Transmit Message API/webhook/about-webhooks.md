---
title: About Webhooks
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
Kudosity’s Webhooks API lets you subscribe to key messaging events in real time. To receive events, you must configure a publicly accessible HTTPS endpoint that can accept POST requests. Each event includes an `event_type` field to indicate the kind of event, and an object with the event's details, such as `status` for a status event or `mo` for an inbound message.

To check that a delivery came from Kudosity, turn on signing for the webhook. See [Verify webhook signatures](https://developers.kudosity.com/docs/validating-webhook-signatures-from-kudosity).

## Supported `event_type` values

| Event Type         | Description                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------- |
| `LINK_HIT`         | Triggered when a tracked link in a message is clicked                                    |
| `OPT_OUT`          | Triggered when a recipient opts out via link or STOP reply                               |
| `MMS_INBOUND`      | Triggered when an inbound MMS is received                                                |
| `MMS_STATUS`       | Delivery status updates for MMS messages                                                 |
| `SMS_INBOUND`      | Triggered when an inbound SMS is received                                                |
| `SMS_STATUS`       | Delivery status updates for SMS messages                                                 |
| `RCS_STATUS`       | Delivery status updates for RCS messages (includes extra RCS-specific info)              |
| `RCS_INBOUND`      | Triggered when an inbound RCS message is received (supports rich content)                 |
| `WHATSAPP_STATUS`  | Delivery status updates for WhatsApp messages (submitted, delivered, read, failed, etc.) |
| `WHATSAPP_INBOUND` | Triggered when an inbound WhatsApp message is received (supports rich content)           |

### ⚠️ Important: `event_type` field deprecation

The `event_type` field is **deprecated** and will be removed in a future version. All new webhook implementations should use the `filter.event_type` array instead.

**Timeline:** Existing webhooks using `event_type` will continue to work, but we recommend migrating to the new filter-based approach as soon as possible.

#### Migration example

```json
// ❌ Old approach (deprecated)
{
  "event_type": "SMS_STATUS",
  "name": "SMS Status Webhook",
  "url": "https://example.com/webhook"
}

// ✅ New approach (recommended)
{
  "filter": {
    "event_type": ["SMS_STATUS"]
  },
  "name": "SMS Status Webhook",
  "url": "https://example.com/webhook"
}
```

## Status events

For all status-related events (MMS_STATUS, SMS_STATUS, RCS_STATUS), the payload includes a status object that contains metadata about the message and its delivery state.

### Common status values

These values apply to both SMS and MMS messages:

* `SENT`: Message has been submitted to the carrier.
* `DELIVERED`: Message has been delivered to the recipient's handset.
* `FAILED`: Message failed due to an error from the carrier or device.
* `ACCEPTED`: Message was accepted by the carrier; delivery may have been attempted.
* `SOFT_BOUNCE`: Message was undeliverable due to a temporary issue (e.g., handset off or out of range).
* `HARD_BOUNCE`: Message failed due to a permanent issue (e.g., number disconnected).
* `REJECTED`: Message was rejected by Kudosity (e.g., due to compliance validation).
* `OTHER`: A status that does not match any known enum; provided as-is from the carrier.

### RCS status events

The RCS_STATUS event is triggered when the status of an RCS message changes. These updates are sent as a webhook with a status object that includes delivery metadata and a status field indicating the message’s current state.

**Supported RCS Status Values**

| Status      | Description                                                               |
| ----------- | ------------------------------------------------------------------------- |
| `SENT`      | The message has been submitted to the carrier for delivery.               |
| `DELIVERED` | The message has been delivered to the recipient’s device.                 |
| `FAILED`    | Delivery failed due to a carrier or handset error.                        |
| `READ`      | The message was read by the recipient (when supported by device/carrier). |
| `REJECTED`      | The carrier or gateway rejected the message (for example, a non-RCS-capable handset).     |
| `UNDELIVERABLE` | The message reached the carrier but couldn’t be delivered (handset unreachable or expired). |
| `OTHER`         | A status that doesn’t map to a known value; passed through as-is from the carrier.        |

> 📘 Polling vs. webhooks
> The `GET /v2/rcs/messages` and `GET /v2/rcs/messages/{id}` endpoints collapse `REJECTED`, `UNDELIVERABLE`, and expiry into `FAILED`. A message that reads `FAILED` when polled may have reported the more specific `REJECTED` or `UNDELIVERABLE` over the webhook.

If you send RCS messages with an SMS fallback, see [Track an RCS message that falls back to SMS](https://developers.kudosity.com/docs/rcs-sms-fallback) to follow a message across both channels.

### WhatsApp status events

The `WHATSAPP_STATUS` event is triggered when the status of a WhatsApp message changes.

Supported WhatsApp Status Values:

* `SUBMITTED` - Message submitted to provider
* `DELIVERED` - Delivered to recipient
* `READ` - Message read by recipient
* `REJECTED` - Message rejected
* `UNDELIVERABLE` - Message undeliverable
* `FAILED` - Failed delivery

## Enhanced filtering capabilities

The new `filter` object provides powerful filtering beyond the legacy `event_type` field:

### Multiple event types

Subscribe to multiple event types in one webhook:

```json
{
  "filter": {
    "event_type": ["SMS_STATUS", "SMS_INBOUND", "OPT_OUT"]
  },
  "name": "Multi-Event Webhook",
  "url": "https://example.com/webhook"
}
```

### Advanced filtering

Filter by sender, status, message reference, and campaign:

```json
{
  "filter": {
    "event_type": ["SMS_STATUS"],
    "sender": ["+61412345678", "+61487654321"],
    "status": ["DELIVERED", "FAILED"],
    "campaign_id": ["summer-sale"]
  },
  "name": "Filtered SMS Webhook",
  "url": "https://example.com/webhook"
}
```

### Filter logic

* **Within each filter array**: OR logic (matches any value)
* **Between different filters**: AND logic (must match all conditions)

### Available filter fields

* **`event_type`**: Array of event types to subscribe to (replaces the deprecated single `event_type` field)
* **`sender`**: Array of sender addresses to filter by
* **`message_ref`**: Array of message references to filter by
* **`status`**: Array of message statuses to filter by (applies to status events only)
* **`campaign_id`**: Array of campaign IDs to filter by

## Webhook URL requirements

* The `url` must be an absolute `https://` URL.
* Its host must resolve to a public address. A host that doesn't resolve, or that resolves to a private or reserved address, is rejected with `400`.
* If the host can't be looked up at the moment, for example because DNS timed out, the request fails with `503` and nothing is saved. Retry the request.
* Deliveries follow redirects only to public addresses. A delivery that redirects to a private or reserved address is dropped without retrying.

## Duplicate webhooks

* Creating a webhook with the same `url` and `filter` as an existing one returns the existing webhook with `200 OK` instead of creating another, even when `name` or `rate_limit` differ. To change the existing webhook, use `PUT /v2/webhook/{id}`.
* If your account already has more than one webhook with the same `url` and `filter`, each event is delivered once. Only the most recently updated webhook receives it.

## Webhook limit

An account can have at most 25 webhooks. Creating another returns `409 Conflict`. Delete a webhook with `DELETE /v2/webhook/{id}` before you create a new one.

## How deliveries work

Kudosity sends each event to your `url` as an HTTPS `POST` request with a JSON body and a `Content-Type: application/json` header.

### Acknowledge a delivery

Respond with any `2xx` status within 5 seconds. A slower response counts as a timeout. Store the event and respond first, then do the rest of your processing.

### Retries

What happens next depends on your endpoint's response:

| Your endpoint | What Kudosity does |
| --- | --- |
| Returns any `2xx` status | Marks the delivery as done. |
| Returns `408`, `429` or any `5xx` status, times out, or refuses the connection | Retries the delivery. |
| Returns any other status, such as `400`, `401` or `404` | Drops the delivery without retrying. |
| Has a host name that doesn't resolve, resolves to a private or reserved address, or redirects to one | Drops the delivery without retrying. |

Kudosity retries a delivery up to 7 times, waiting 10 seconds, 1 minute, 5 minutes, 15 minutes, 2 hours, 6 hours and 12 hours between attempts. If the last retry also fails, Kudosity drops the delivery. That's about 20 hours after the first attempt.

If requests to your host keep timing out, Kudosity pauses deliveries to that host for 5 minutes at a time, and sends a single delivery to test the host before resuming. Deliveries that wait during a pause don't use up their retries. Kudosity drops a delivery that is still waiting after about 20 hours.

### Order and repeats

Because of retries, deliveries can arrive out of order, and the same event can arrive more than once. Use the `timestamp` field to order events. To skip repeats, turn on signing and record the `webhook-id` header and the `webhook_id` field of each delivery you process. See [Handle webhook retries](https://developers.kudosity.com/docs/validating-webhook-signatures-from-kudosity#handle-webhook-retries).

## Link hit

The LINK_HIT event is triggered any time a recipient visits a link that is tracked. Track Links is an optional flag on the send message API calls. Along with the URL that was being tracked is a hits field indicating how many visits this tracked link has in total and a source_message which contains the track link sent to the recipient.

Example Payloads

```json JSON
{
  "event_type": "LINK_HIT",
  "timestamp": "2021-05-06T05:19:42.123456Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "Link Tracking Webhook",
  "link_hit": {
    "hits": 1,
    "url": "https://www.example.com/abc",
    "source_message": {
      "type": "MMS",
      "id": "b50e4dc1-e57f-459c-a15c-526bee00a4c4",
      "message": "Hey, Check this out! http://clckme.info/KYhSsuIH Opt-out reply STOP",
      "message_ref": "D701",
      "recipient": "61435790000",
      "sender": "61481074191",
      "subject": "Hello",
      "content_urls": [
        "https://res.cloudinary.com/burstsms/image/upload/v1618798563/284KB_qgqtbe.jpg"
      ]
    }
  }
}

```

<br />

```json JSON
{
  "event_type": "LINK_HIT",
  "timestamp": "2021-07-20T23:14:04.789012Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "Link Tracking Webhook",
  "link_hit": {
    "hits": 1,
    "url": "https://www.example.com/abc",
    "source_message": {
      "type": "SMS",
      "id": "faf68308-16cd-4cf9-aef7-47342bd405be",
      "message": "Hey, Check this out! http://clckme.info/KYhSsuIH for Opt-out reply STOP or hit opt out link - http://nsub.me/vqHTcCsh",
      "message_ref": "D301",
      "recipient": "61435795809",
      "sender": "61481074185"
    }
  }
}

```

## Opt out

The OPT_OUT event is triggered when a recipient has visited an opt-out link in a message they have received or by sending a message with the text "STOP".

Using parameter [opt-out-link] in message body, inserts the opt-out link.

The source field will be set according to the method a recipient has used to opt-out and contain a value of either link or SMS.

Example Payloads

```json JSON
{
  "event_type": "OPT_OUT",
  "timestamp": "2021-05-06T05:16:20.456789Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "Opt Out Webhook",
  "opt_out": {
    "source": "LINK_HIT",
    "source_message": {
      "type": "SMS",
      "id": "a51ebe4e-a412-440e-a8d9-464e68a521cc",
      "message": "Hey, Check this out! http://clckme.info/KYhSsuIH for Opt-out reply STOP or hit opt out link - http://nsub.me/vqHTcCsh",
      "message_ref": "ncc5009d",
      "recipient": "61435790000",
      "sender": "61481074190"
    }
  }
}
```

```json JSON
{
  "event_type": "OPT_OUT",
  "timestamp": "2021-05-06T05:16:20.654321Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "Opt Out Webhook",
  "opt_out": {
    "source": "SMS_INBOUND",
    "source_message": {
      "type": "SMS",
      "id": "a51ebe4e-a412-440e-a8d9-464e68a521cc",
      "message": "Hey, Check this out! http://clckme.info/KYhSsuIH for Opt-out reply STOP or hit opt out link - http://nsub.me/vqHTcCsh",
      "message_ref": "ncc5009d",
      "recipient": "61435790000",
      "sender": "61481074190"
    }
  }
}
```

## MMS inbound

The MMS_INBOUND event is posted to you on receipt of an MMS sent from a recipient to one of the senders listed on your account. For convenience we will try and find a message that you have sent to this recipient from that sender in the past `72 hours` and supply it as the last_message field. This is useful for determining if an inbound message is potentially a reply.

```json JSON
{
  "event_type": "MMS_INBOUND",
  "timestamp": "2021-05-06T05:16:33.987654Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "MMS Inbound Webhook",
  "mo": {
    "type": "MMS",
    "id": "alss-2way-605b31c7-d2c49104",
    "sender": "61435790000",
    "recipient": "61481074190",
    "message": "Here's a cute picture",
    "media": [
      {
        "name": "image-0.png",
        "content": "BASE64-encoded-string------"
      }
    ],
    "last_message": {
      "type": "SMS",
      "id": "a51ebe4e-a412-440e-a8d9-464e68a521cc",
      "message": "Hey, check this out!",
      "message_ref": "ncc5009d",
      "recipient": "61435790000",
      "sender": "61481074190"
    }
  }
}
```

## MMS status

The MMS_STATUS event data is posted to you for changes to an MMS message status. These are currently only comprised of internal statuses (SENT, FAILED).

```json JSON
{
  "event_type": "MMS_STATUS",
  "timestamp": "2021-05-06T05:19:33.234567Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "MMS Status Webhook",
  "status": {
    "type": "MMS",
    "id": "b50e4dc1-e57f-459c-a15c-526bee00a4c4",
    "message_ref": "D7001",
    "recipient": "61435790000",
    "sender": "61481074191",
    "status": "SENT"
  }
}
```

## SMS inbound

The SMS_INBOUND event is posted to you on receipt of an SMS sent from a recipient to one of the senders listed on your account. For convenience we will try and find a message that you have sent to this recipient from that sender and supply it as the last_message field. This is useful for determining if an inbound message is potentially a reply. The routed_via field will display when a shared local number has been used to deliver your message.

```json JSON
{
  "event_type": "SMS_INBOUND",
  "timestamp": "2021-05-06T05:16:33.345678Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "SMS Inbound Webhook",
  "mo": {
    "type": "SMS",
    "id": "alss-2way-605b31c7-d2c49104",
    "message": "Stop",
    "recipient": "61481074190",
    "routed_via": "447507333300",
    "sender": "447507222200",
    "last_message": {
      "type": "SMS",
      "id": "a51ebe4e-a412-440e-a8d9-464e68a521cc",
      "message": "Hey, check this out!",
      "message_ref": "ncc5009d",
      "recipient": "447507222200",
      "routed_via": "447507333300",
      "sender": "61481074190"
    }
  }
}

```

## SMS status

The SMS_STATUS event data is posted to you for changes to a SMS message status. Multiple status events can be triggered for a single message. The routed_via field will display when a shared local number has been used to deliver your message.

**SMS_Status: SENT**

```json JSON
{
  "event_type": "SMS_STATUS",
  "timestamp": "2025-04-23T00:05:18.123456Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "SMS Status Webhook",
  "status": {
    "id": "e48d3e71-264e-4afb-9c06-edec1f0bb9d4",
    "type": "SMS",
    "message_ref": "test V2 QA SMS Send",
    "sender": "447507222200",
    "routed_via": "6140000000",
    "recipient": "6140000000",
    "status": "SENT"
  }
}
```

**SMS_Status: DELIVERED**

```json JSON
{
  "event_type": "SMS_STATUS",
  "timestamp": "2025-04-23T00:05:18.567890Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "SMS Status Webhook",
  "status": {
    "id": "e48d3e71-264e-4afb-9c06-edec1f0bb9d4",
    "type": "SMS",
    "message_ref": "test V2 QA SMS Send",
    "sender": "447507222200",
    "routed_via": "6140000000",
    "recipient": "6140000000",
    "status": "DELIVERED"
  }
}
```

## RCS status

Example Payloads

```json
{
  "event_type": "RCS_STATUS",
  "timestamp": "2025-07-01T09:32:10.876543Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "RCS Status Webhook",
  "status": {
    "type": "RCS",
    "id": "bc2e0a4a-7e21-49de-9912-20cb4148c21f",
    "message_ref": "promo-campaign-001",
    "sender": "DemoAgent",
    "recipient": "61400000000",
    "status": "READ"
  }
}
```

## RCS inbound

The `RCS_INBOUND` event is posted to you when a recipient replies in an RCS conversation. This includes free-text replies, which are not opt-out keywords, taps on a suggested reply or action, and rich replies such as images and shared locations. The reply is delivered as a mobile-originated (`mo`) message.

The `mo.sender` field is the recipient who sent the reply, and the `mo.recipient` field is the RCS agent that received it. The `mo.content_type` field identifies the type of reply, and the matching content is nested under `mo.content`. Supported RCS content types are `TEXT`, `SUGGESTION`, `IMAGE`, `VIDEO`, `AUDIO`, `FILE`, `LOCATION`, and `CONTACT`.

Example Payloads

```json
{
  "event_type": "RCS_INBOUND",
  "timestamp": "2025-07-01T09:34:51.246802Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "RCS Inbound Webhook",
  "mo": {
    "type": "RCS",
    "id": "bc2e0a4a-7e21-49de-9912-20cb4148c21f",
    "sender": "61400000000",
    "recipient": "DemoAgent",
    "content_type": "TEXT",
    "content": {
      "text": {
        "message": "Yes, that time works for me."
      }
    }
  }
}
```

A `SUGGESTION` event is sent when the recipient taps a suggested reply or action on a message you sent. The label of the suggestion is in `mo.content.suggestion.text`, and the `postback_data` value for the suggestion is in `mo.content.suggestion.postback_data`. See [Handle a tap in your application](https://developers.kudosity.com/docs/rcs-message-guide#handle-a-tap-in-your-application).

```json
{
  "event_type": "RCS_INBOUND",
  "timestamp": "2025-07-01T09:35:20.246802Z",
  "webhook_id": "fd0e6485-b905-44c1-bd55-fee1d0d6d864",
  "webhook_name": "RCS Inbound Webhook",
  "mo": {
    "type": "RCS",
    "id": "5d1c7a90-3f6e-4b0a-8f27-91c4e2a6b7d3",
    "sender": "61400000000",
    "recipient": "DemoAgent",
    "content_type": "SUGGESTION",
    "content": {
      "suggestion": {
        "text": "Yes",
        "postback_data": "appt-789-yes"
      }
    }
  }
}
```

## WhatsApp status

Example Payloads

### WhatsApp read event

```json
{
  "event_type": "WHATSAPP_STATUS",
  "status": {
    "id": "9a372bac-8c39-4ce3-bde1-f8f7562c6933",
    "message_ref": "payment-reminder-ref-002",
    "recipient": "61411111111",
    "sender": "61411111111",
    "status": "READ",
    "type": "WHATSAPP"
  },
  "timestamp": "2025-12-16T08:01:02Z",
  "webhook_id": "d68f7766-ed51-443e-852f-8a0c7655b7f4",
  "webhook_name": "WhatsApp All Events Webhook"
}
```

### WhatsApp delivered event

```json
{
  "event_type": "WHATSAPP_STATUS",
  "status": {
    "id": "9a372bac-8c39-4ce3-bde1-f8f7562c6933",
    "message_ref": "payment-reminder-ref-002",
    "recipient": "61411111111",
    "sender": "61411111111",
    "status": "DELIVERED",
    "type": "WHATSAPP"
  },
  "timestamp": "2025-12-16T08:00:48Z",
  "webhook_id": "d68f7766-ed51-443e-852f-8a0c7655b7f4",
  "webhook_name": "WhatsApp All Events Webhook"
}
```

### WhatsApp inbound event

```json
{
  "event_type": "WHATSAPP_INBOUND",
  "mo": {
    "content": {
      "reaction": {
        "action": "react",
        "emoji": "❤️"
      }
    },
    "content_type": "REACTION",
    "id": "552e8cfc-5d5a-4b13-9523-c4bbce93c5c0",
    "recipient": "61411111111",
    "sender": "61411111111",
    "type": "WHATSAPP"
  },
  "timestamp": "2025-12-16T08:24:33Z",
  "webhook_id": "d68f7766-ed51-443e-852f-8a0c7655b7f4",
  "webhook_name": "WhatsApp All Events Webhook"
}
```

<br />
