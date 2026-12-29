---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: Muse Video 2 is Meta's video model. It generates 4 to 30 second clips with synchronized dialogue and sound from a text prompt, reference images and voice or music clips, keeping characters consistent from one shot to the next.
title: Muse Video 2
image: https://developers.cloudflare.com/og-docs.png
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/llms.txt
> Use this file to discover all available pages before exploring further.

![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![Meta logo](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg)

# Muse Video 2

Text-to-Video • Meta

Model ID

`meta/muse-video-2.0` Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

- Third-party

Muse Video 2 is Meta's video model. It generates 4 to 30 second clips with synchronized dialogue and sound from a text prompt, reference images and voice or music clips, keeping characters consistent from one shot to the next.

| Model Info | |
| --- | --- |
| More information | [link ↗](https://dev.meta.ai/docs/muse-video) |

## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

| Provider | ID | Pricing |
| --- | --- | --- |
| ![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-4d03d101eaca7459.svg)![](https://examples.aig.cloudflare.com/provider-icons/meta/brand-dark-c204964989531c07.svg) [Meta ↗](https://ai.meta.com/) | `meta` | <ul><li>Default (per second): $0.08</li></ul> |

## Usage

```ts
const response = await env.AI.run(
  'meta/muse-video-2.0',
  {
    duration: 4,
    prompt: 'Night, a roadside diner. A trucker slams his plate down: "I said no onions."',
    ratio: '16:9',
    safety_identifier: 'user-1234',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "meta/muse-video-2.0",
  "input": {
    "duration": 4,
    "prompt": "Night, a roadside diner. A trucker slams his plate down: \"I said no onions.\"",
    "ratio": "16:9",
    "safety_identifier": "user-1234"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/diner-dialogue.mp4"
  }
}
```

## Examples

<details>

<summary>**Fern After Rain** — A vertical close-up with shallow depth of field and natural sound.</summary>



```ts
const response = await env.AI.run(
  'meta/muse-video-2.0',
  {
    duration: 4,
    prompt:
      'Vertical macro shot of a raindrop rolling down a fern frond. The camera follows the droplet as it falls into a small puddle, sending ripples through the reflection. Quiet rainfall, no music.',
    ratio: '9:16',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "meta/muse-video-2.0",
  "input": {
    "duration": 4,
    "prompt": "Vertical macro shot of a raindrop rolling down a fern frond. The camera follows the droplet as it falls into a small puddle, sending ripples through the reflection. Quiet rainfall, no music.",
    "ratio": "9:16"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/fern-after-rain.mp4"
  }
}
```

</details>

<details>

<summary>**Paper Garden** — A square stop-motion clip with synchronized paper sound effects.</summary>



```ts
const response = await env.AI.run(
  'meta/muse-video-2.0',
  {
    duration: 4,
    prompt:
      'Overhead stop-motion shot on a pale blue tabletop. Bright paper petals slide into place around a yellow center, forming a flower. A tiny paper bee lands on the flower at the end. Soft paper rustles, no dialogue.',
    ratio: '1:1',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "meta/muse-video-2.0",
  "input": {
    "duration": 4,
    "prompt": "Overhead stop-motion shot on a pale blue tabletop. Bright paper petals slide into place around a yellow center, forming a flower. A tiny paper bee lands on the flower at the end. Soft paper rustles, no dialogue.",
    "ratio": "1:1"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/paper-garden.mp4"
  }
}
```

</details>

<details>

<summary>**Lighthouse at Dawn** — A landscape shot that reveals depth through a slow camera move.</summary>



```ts
const response = await env.AI.run(
  'meta/muse-video-2.0',
  {
    duration: 6,
    prompt:
      'The camera glides sideways past dark beach grass at dawn, revealing a lighthouse on a rocky headland. Mist drifts across the rocks as foam curls at their base. Distant waves and wind, no music or dialogue.',
    ratio: '16:9',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "meta/muse-video-2.0",
  "input": {
    "duration": 6,
    "prompt": "The camera glides sideways past dark beach grass at dawn, revealing a lighthouse on a rocky headland. Mist drifts across the rocks as foam curls at their base. Distant waves and wind, no music or dialogue.",
    "ratio": "16:9"
  }
}'
```

```json
{
  "state": "Completed",
  "result": {
    "video": "https://examples.aig.cloudflare.com/meta/muse-video-2.0/lighthouse-at-dawn.mp4"
  }
}
```

</details>

## Parameters

prompt

`string`requiredminLength: 1maxLength: 32000What happens in the clip: who, where, what happens, and the camera. Put dialogue in quotes with the speaker. Name references as @Image1 and @Audio1, counting from 1 in the order of each list.

duration

`integer`requireddefault: 10minimum: 4maximum: 30Clip length in whole seconds, 4 to 30.

ratio

`string`requireddefault: 16:9enum: 16:9, 9:16, 4:3, 3:4, 1:1, 21:9Aspect ratio. At 720p, 16:9 is 1280x720 and 9:16 is 720x1280.

resolution

`string`enum: 720pOutput resolution. Only 720p.

▶reference\_images\[]

`array`maxItems: 20Up to 20 images for faces, products, places, a style or the first frame.

▶reference\_audios\[]

`array`maxItems: 5Up to 5 voice or music clips (MP3, WAV, OGG, FLAC or M4A).

safety\_identifier

`string`maxLength: 64A stable ID for the end user behind the request, such as a hashed user ID.

video

`string`URL of the generated MP4 video, with its audio track.

## API Schemas (Raw)

Input [Open](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-input.json) [Download](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-input.json)

Output [Open](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-output.json) [Download](https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/schema-output.json)

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/#page","headline":"Muse Video 2","description":"Muse Video 2 is Meta's video model. It generates 4 to 30 second clips with synchronized dialogue and sound from a text prompt, reference images and voice or music clips, keeping characters consistent from one shot to the next.","url":"https://developers.cloudflare.com/ai/models/meta/muse-video-2.0/","inLanguage":"en","image":"https://developers.cloudflare.com/og-docs.png","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
