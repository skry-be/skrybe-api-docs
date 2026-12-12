---
title: SMS
sidebar_label: Overview
sidebar_position: 1
---

Send one-off text messages (login codes, receipts, delivery alerts) from your server to your customers' phones, and check whether each one was delivered. You don't need an account with an SMS provider: send with your brand's Skrybe API key, and each message is charged to your brand's SMS allowance.

| Endpoint | What it does |
| --- | --- |
| [Send SMS](./send.md) | Sends one SMS to one phone number |
| [Get message](./get-message.md) | Gets one SMS you sent, with its delivery status |

## Before you start

- **SMS must be turned on for your brand.** Until it is, sends fail with `SMS is not enabled for this brand`. Ask Skrybe support to turn it on.
- **Use your brand's API key**, from **Settings** in your Skrybe dashboard. The main account's key is refused with `Use a brand API key`, because every message is charged to one brand.
- **Keep the key on your server.** Never call these endpoints from browser or mobile app code.

## Requests and responses

Unlike most of the API, the SMS endpoints:

- take a **JSON body** (`Content-Type: application/json`). Form-encoded parameters work too.
- always answer **JSON**, with an HTTP status code. Errors are `{"error": "<message>"}` with a 4xx or 5xx status:

| Status | Meaning |
| --- | --- |
| 400 | A parameter is missing or invalid |
| 401 | `API key not passed` or `Invalid API key` |
| 402 | Not enough SMS allowance or prepaid credits. Nothing was sent or charged |
| 403 | A main account key, SMS not turned on for the brand, or the account is under review |
| 404 | `Message does not exist` |
| 405 | The request wasn't a `POST` |
| 500 | The message couldn't be recorded. Nothing was sent or charged, so it's safe to retry |

After 10 requests with an invalid API key from the same IP address within 15 minutes, that IP address is blocked for 15 minutes, and every request from it gets `Invalid API key` (see [Authentication](../authentication.md)).

## Phone numbers

Only Nigerian mobile numbers are supported for now. Pass them in any common format: `08031234567`, `8031234567`, `2348031234567`, `+2348031234567`, `+234 803 123 4567` or `0803-123-4567`. Responses always give the number in international format, `+2348031234567`.

## Segments and cost

Each message is charged in **segments**, the way mobile networks bill it:

| Message text | Fits in one segment | Each segment once it's split |
| --- | --- | --- |
| Plain text: letters, digits and common punctuation | 160 characters | 153 characters |
| Anything else, such as an emoji, a curly quote `’` or non-Latin script | 70 characters | 67 characters |

A single emoji or curly quote switches the whole message to the second row. The characters `^ { } [ ] ~ \ | €` count as two each. A message can be at most 6 segments long (918 plain-text characters).

Your brand's SMS allowance is counted in segments: a monthly allowance that resets on the 1st (Lagos time), prepaid credits that never expire, or both. Brands can top up prepaid credits from the SMS page in the dashboard. A message that fails or is rejected is refunded.

## Sender ID

Messages show your brand's own sender ID once it's set up, and `Skrybe` until then. A sender ID has to be registered with the mobile networks first; ask Skrybe support to set one up for your brand.

## Transactional and promotional messages

Numbers on Nigeria's Do-Not-Disturb (DND) register only receive **transactional** messages. That's the default, and the right choice for login codes, receipts and alerts. Send marketing messages with `"type": "promotional"`: numbers on the DND register never receive them.
