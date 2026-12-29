---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: MiniMax Hailuo 02 generates native 1080P video with realistic physics and precise instruction following. It supports text-to-video, image-to-video, and first-and-last-frame video, plus in-prompt camera commands such as [Pan left] or [Push in].
title: MiniMax Hailuo 02
image: https://developers.cloudflare.com/og-docs.png
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/llms.txt
> Use this file to discover all available pages before exploring further.

![MiniMax logo](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-93fa673a0daeb78f.svg)![MiniMax logo](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-dark-7dcda19bc9b6dae8.svg)

# MiniMax Hailuo 02

Text-to-Video • MiniMax

Model ID

`minimax/hailuo-02` Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

- Third-party

MiniMax Hailuo 02 generates native 1080P video with realistic physics and precise instruction following. It supports text-to-video, image-to-video, and first-and-last-frame video, plus in-prompt camera commands such as \[Pan left] or \[Push in].

| Model Info | |
| --- | --- |
| Terms and License | [link ↗](https://hailuoai.com/terms) |
| More information | [link ↗](https://platform.minimax.io/docs/api-reference/video-generation-i2v) |

## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

| Provider | ID | Pricing |
| --- | --- | --- |
| ![](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-93fa673a0daeb78f.svg)![](https://examples.aig.cloudflare.com/provider-icons/minimax/brand-dark-7dcda19bc9b6dae8.svg) [MiniMax ↗](https://www.minimaxi.com/) | `minimax` | <ul><li>Default (per second): $0.047</li><li>6s @1080p: $0.49</li><li>10s @512p: $0.15</li><li>6s @512p: $0.10</li><li>10s @768p: $0.56</li><li>6s @768p: $0.28</li></ul> |

## Usage

```ts
const response = await env.AI.run(
  'minimax/hailuo-02',
  {
    prompt:
      'An Olympic gymnast performs a full twisting backflip on a balance beam in a sunlit arena, chalk dust bursting from her hands as she sticks the landing, the beam flexing under her weight [Tracking shot]',
    duration: 6,
    resolution: '768P',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "minimax/hailuo-02",
  "input": {
    "prompt": "An Olympic gymnast performs a full twisting backflip on a balance beam in a sunlit arena, chalk dust bursting from her hands as she sticks the landing, the beam flexing under her weight [Tracking shot]",
    "duration": 6,
    "resolution": "768P"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/extreme-physics.mp4",
    "task_id": "464387783565642",
    "status": "Success"
  }
}
```

## Examples

<details>

<summary>**Native 1080P** — Native 1080P text-to-video with fluid dynamics and a slow camera push.</summary>



```ts
const response = await env.AI.run(
  'minimax/hailuo-02',
  {
    prompt:
      'Macro shot of a crystal glass tipping over on a dark walnut table, red wine splashing out in slow motion, droplets catching the warm candlelight as the liquid spreads across the wood [Push in]',
    duration: 6,
    resolution: '1080P',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "minimax/hailuo-02",
  "input": {
    "prompt": "Macro shot of a crystal glass tipping over on a dark walnut table, red wine splashing out in slow motion, droplets catching the warm candlelight as the liquid spreads across the wood [Push in]",
    "duration": 6,
    "resolution": "1080P"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/native-1080p.mp4",
    "task_id": "464388429955266",
    "status": "Success"
  }
}
```

</details>

<details>

<summary>**First and Last Frame** — Give the first and the last frame, and Hailuo 02 animates the journey between them. Unique to Hailuo 02.</summary>



```ts
const response = await env.AI.run(
  'minimax/hailuo-02',
  {
    prompt: 'A little girl grows up into a young woman, in one continuous shot',
    first_frame_image:
      'https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg',
    last_frame_image: 'https://filecdn.minimax.chat/public/97b7cd08-764e-4b8b-a7bf-87a0bd898575.jpeg',
    duration: 6,
    resolution: '768P',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "minimax/hailuo-02",
  "input": {
    "prompt": "A little girl grows up into a young woman, in one continuous shot",
    "first_frame_image": "https://filecdn.minimax.chat/public/fe9d04da-f60e-444d-a2e0-18ae743add33.jpeg",
    "last_frame_image": "https://filecdn.minimax.chat/public/97b7cd08-764e-4b8b-a7bf-87a0bd898575.jpeg",
    "duration": 6,
    "resolution": "768P"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/first-and-last-frame.mp4",
    "task_id": "464386183463227",
    "status": "Success"
  }
}
```

</details>

<details>

<summary>**Budget Image-to-Video** — Image-to-video at 512P, Hailuo 02's lowest-cost tier, with a full 10 seconds of motion.</summary>



```ts
const response = await env.AI.run(
  'minimax/hailuo-02',
  {
    prompt:
      'The mouse scurries toward the camera, whiskers twitching, then stops, blinks and smiles [Push in]',
    first_frame_image:
      'https://cdn.hailuoai.com/prod/2024-09-18-16/user/multi_chat_file/9c0b5c14-ee88-4a5b-b503-4f626f018639.jpeg',
    duration: 10,
    resolution: '512P',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "minimax/hailuo-02",
  "input": {
    "prompt": "The mouse scurries toward the camera, whiskers twitching, then stops, blinks and smiles [Push in]",
    "first_frame_image": "https://cdn.hailuoai.com/prod/2024-09-18-16/user/multi_chat_file/9c0b5c14-ee88-4a5b-b503-4f626f018639.jpeg",
    "duration": 10,
    "resolution": "512P"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/minimax/hailuo-02/budget-image-to-video.mp4",
    "task_id": "464388636573919",
    "status": "Success"
  }
}
```

</details>

## Parameters

prompt

`string`maxLength: 2000

first\_frame\_image

`string`

last\_frame\_image

`string`

prompt\_optimizer

`boolean`requireddefault: true

fast\_pretreatment

`boolean`

▶duration

`one of`required

resolution

`string`requireddefault: 768Penum: 512P, 768P, 1080P

video

`string`format: uri

task\_id

`string`

status

`string`enum: Preparing, Queueing, Processing, Success, Fail

## API Schemas (Raw)

Input [Open](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-input.json) [Download](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-input.json)

Output [Open](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-output.json) [Download](https://developers.cloudflare.com/ai/models/minimax/hailuo-02/schema-output.json)

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/ai/models/minimax/hailuo-02/#page","headline":"MiniMax Hailuo 02","description":"MiniMax Hailuo 02 generates native 1080P video with realistic physics and precise instruction following. It supports text-to-video, image-to-video, and first-and-last-frame video, plus in-prompt camera commands such as [Pan left] or [Push in].","url":"https://developers.cloudflare.com/ai/models/minimax/hailuo-02/","inLanguage":"en","image":"https://developers.cloudflare.com/og-docs.png","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
