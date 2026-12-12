---
title: Send SMS
sidebar_label: Send SMS
sidebar_position: 2
---

This method sends one SMS to one phone number straight away, as your brand's sender ID, and charges it to your brand's SMS allowance. Use it for login codes, receipts and alerts. See the [SMS overview](./overview.md) for supported numbers, segments and sender IDs.

**URL**  
https://dashboard.skry.be/api/sms/send.php

**PARAMETERS**(POST, JSON body or form-encoded)  

1. `api_key` your API key for the brand.
2. `to` the recipient's Nigerian mobile number, in any common format, eg. `08031234567` or `+2348031234567`.
3. `message` the text of the message, up to 6 segments.
4. `type` either `transactional` (default) or `promotional`. Transactional messages reach numbers on the Do-Not-Disturb register; promotional messages never do. (optional)

**RESPONSE** (JSON)

```json title="Success (200)"
{
  "id": 1042,
  "to": "+2348031234567",
  "status": "sent",
  "segments": 1,
  "error": null,
  "allowance_remaining": 4999
}
```

1. `id` the message id. Keep it to check delivery with [Get message](./get-message.md).
2. `to` the number in international format.
3. `status` `sent` once the mobile network provider has accepted the message, or `failed` if it refused it.
4. `segments` how many segments the message was charged.
5. `error` why the message failed, or `null`.
6. `allowance_remaining` segments left this month plus prepaid credits, or `null` if your brand's SMS is unlimited.

`sent` means the message is on its way, not that it has arrived. Use [Get message](./get-message.md) to see when it's delivered.

If the provider refuses the message, the response is still `200`, because the message was recorded and has an `id`. Its `status` is `failed`, `error` says why, and the segments are refunded:

```json title="Refused by the provider (200)"
{
  "id": 1043,
  "to": "+2348031234567",
  "status": "failed",
  "segments": 1,
  "error": "<reason from the provider>",
  "allowance_remaining": 5000
}
```

Every other error is `{"error": "<message>"}` with an HTTP status code:

Error (405): `Use POST`

Error (401): `API key not passed`

Error (401): `Invalid API key`

Error (403): `Use a brand API key` (the main account's key was used)

Error (400): `Phone number not passed`

Error (400): `Message not passed`

Error (400): `type must be transactional or promotional`

Error (403): `Account under review: sending is disabled`

Error (400): `Invalid phone number` (not a Nigerian mobile number)

Error (400): `Message is longer than 6 SMS segments`

Error (403): `SMS is not enabled for this brand`

Error (402): `Not enough SMS allowance or prepaid credits` (nothing was sent or charged)

Error (500): `Unable to record the message` (nothing was sent or charged; safe to retry)

**EXAMPLES**

```bash title="Example request with curl"
curl https://dashboard.skry.be/api/sms/send.php \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "<YOUR_API_KEY>",
    "to": "08031234567",
    "message": "Your login code is 482913. It expires in 10 minutes."
  }'
```

```js title="Example request in JavaScript with fetch API"
var myHeaders = new Headers();
myHeaders.append("Content-Type", "application/json");

var payload = {
  "api_key": "<YOUR_API_KEY>",
  "to": "08031234567",
  "message": "Your login code is 482913. It expires in 10 minutes."
};

var requestOptions = {
  method: 'POST',
  headers: myHeaders,
  body: JSON.stringify(payload),
  redirect: 'follow'
};

fetch("https://dashboard.skry.be/api/sms/send.php", requestOptions)
  .then(response => response.json())
  .then(result => {
    if (result.error && !result.id) console.log('not sent:', result.error);
    else console.log(result);
  })
  .catch(error => console.log('error', error));
```

```js title="Example request in JavaScript with axios"
const axios = require('axios');
let data = JSON.stringify({
  'api_key': '<YOUR_API_KEY>',
  'to': '08031234567',
  'message': 'Your login code is 482913. It expires in 10 minutes.'
});

let config = {
  method: 'post',
  maxBodyLength: Infinity,
  url: 'https://dashboard.skry.be/api/sms/send.php',
  headers: { 
    'Content-Type': 'application/json'
  },
  data : data
};

axios.request(config)
.then((response) => {
  console.log(JSON.stringify(response.data));
})
.catch((error) => {
  // Error responses use HTTP error statuses; the JSON body is in error.response.data
  console.log(error.response ? error.response.data : error);
});
```
