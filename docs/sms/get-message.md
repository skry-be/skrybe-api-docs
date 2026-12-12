---
title: Get Message
sidebar_label: Get message
sidebar_position: 3
---

This method gets one SMS your brand sent with [Send SMS](./send.md), with its delivery status as the mobile network last reported it.

**URL**  
https://dashboard.skry.be/api/sms/get-message.php

**PARAMETERS**(POST, JSON body or form-encoded)  

1. `api_key` your API key for the brand that sent the message.
2. `id` the `id` that [Send SMS](./send.md) returned.

**RESPONSE** (JSON)

```json title="Success (200)"
{
  "id": 1042,
  "to": "+2348031234567",
  "sender_id": "Skrybe",
  "type": "transactional",
  "status": "delivered",
  "segments": 1,
  "error": null,
  "created_at": 1765526400,
  "sent_at": 1765526401,
  "delivered_at": 1765526405
}
```

1. `sender_id` the sender ID the message was sent as.
2. `type` `transactional` or `promotional`.
3. `status` one of:
    - `queued` charged, but not yet handed to the mobile network provider
    - `sent` the provider accepted it; there's no delivery report yet
    - `delivered` the phone received it
    - `failed` or `rejected` it wasn't delivered. `error` says why, and the segments are refunded.
4. `segments` how many segments the message was charged.
5. `error` why the message failed, or `null`.
6. `created_at`, `sent_at`, `delivered_at` Unix timestamps, or `null` until that happens.

Delivery reports usually arrive within seconds, but some networks take longer. A message can stay `sent` if its network never reports back.

Error (405): `Use POST`

Error (401): `API key not passed`

Error (401): `Invalid API key`

Error (403): `Use a brand API key` (the main account's key was used)

Error (400): `Message ID not passed`

Error (404): `Message does not exist` (also for a message sent by another brand)

**EXAMPLES**

```bash title="Example request with curl"
curl https://dashboard.skry.be/api/sms/get-message.php \
  -H "Content-Type: application/json" \
  -d '{"api_key": "<YOUR_API_KEY>", "id": 1042}'
```

```js title="Example request in JavaScript with fetch API"
var myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: JSON.stringify({ "api_key": "<YOUR_API_KEY>", "id": 1042 }),
  redirect: 'follow'
};

fetch("https://dashboard.skry.be/api/sms/get-message.php", requestOptions)
  .then(response => response.json())
  .then(result => console.log(result))
  .catch(error => console.log('error', error));
```
