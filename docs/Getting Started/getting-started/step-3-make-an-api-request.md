---
title: 'Step 3: Send an SMS with the API'
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: Read more about our API Docs
  pages:
    - type: endpoint
      slug: post_v2-sms
      title: Send SMS
---
Send your first SMS from a terminal with your API key and API secret. This example uses the V1 `send-sms.json` endpoint, which works on a trial account without a registered sender.

> 🚧 Trial accounts
>
> A trial account can send only to the mobile number you registered at sign-up. Trial messages are replaced with preconfigured demo text.

## Create your authorization token

The V1 API uses HTTP Basic authentication. The token is your API key and API secret joined by a colon (`:`) and Base64-encoded.

**macOS or Linux**

```bash
echo -n "a1b2c3d4e5f6:Xq7rT2mVp9LwZ4" | base64
```

**Windows PowerShell**

```powershell
$credentials = "a1b2c3d4e5f6:Xq7rT2mVp9LwZ4"
$base64String = [Convert]::ToBase64String([System.Text.Encoding]::ASCII.GetBytes($credentials))
echo $base64String
```

Replace `a1b2c3d4e5f6` with your API key and `Xq7rT2mVp9LwZ4` with your API secret. The output is your token, for example `YTFiMmMzZDRlNWY2OlhxN3JUMm1WcDlMd1o0`.

## Send the message

Replace the token with yours and `61412345678` with your own mobile number in international format.

**macOS or Linux**

```bash
curl --location 'https://api.transmitsms.com/send-sms.json' \
--header 'Authorization: Basic YTFiMmMzZDRlNWY2OlhxN3JUMm1WcDlMd1o0' \
--form 'message="Hello, World"' \
--form 'to="61412345678"'
```

**Windows PowerShell**

```powershell
$apiUrl = "https://api.transmitsms.com/send-sms.json"

$headers = @{
    "Authorization" = "Basic " + $base64String
}

$form = @{
    message = "Hello, World"
    to      = "61412345678"
}

# Form-encode the body
$formEncoded = ($form.GetEnumerator() | ForEach-Object { [System.Uri]::EscapeDataString($_.Key) + "=" + [System.Uri]::EscapeDataString($_.Value) }) -join "&"

$response = Invoke-RestMethod -Uri $apiUrl -Method Post -Body $formEncoded -Headers $headers -ContentType "application/x-www-form-urlencoded"

echo $response
```

## Check the response

A successful request returns `SUCCESS` in `error.code`, along with a `message_id`:

```json
{
  "message_id": 1141834139,
  "send_at": "2024-05-09 02:29:33",
  "recipients": 1,
  "cost": 0.087,
  "sms": 1,
  "delivery_stats": {
    "delivered": 0,
    "pending": 0,
    "bounced": 0,
    "responses": 0,
    "optouts": 0
  },
  "message_overidden": "Your message has been overridden by this pre configured demo message during the trial period",
  "error": {
    "code": "SUCCESS",
    "description": "OK"
  }
}
```

`SUCCESS` means Kudosity accepted the message, not that it has been delivered. Check your phone for the SMS. On a trial account, `message_overidden` confirms that the demo text was sent in place of your message.

To send from your own sender number over the V2 API, see [Send SMS](https://developers.kudosity.com/reference/post_v2-sms).
