---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: P-Image-Ideogram is a text-to-image model from Pruna with strong typography and prompt understanding, well suited to posters, logos and layouts with rendered text. A thinking level trades speed for quality, at 1K or 2K resolution.
title: P-Image-Ideogram
image: https://developers.cloudflare.com/og-docs.png
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/llms.txt
> Use this file to discover all available pages before exploring further.

![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![Pruna AI logo](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg)

# P-Image-Ideogram

Text-to-Image • Pruna AI

Model ID

`pruna/p-image-ideogram` Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

- Third-party

P-Image-Ideogram is a text-to-image model from Pruna with strong typography and prompt understanding, well suited to posters, logos and layouts with rendered text. A thinking level trades speed for quality, at 1K or 2K resolution.

| Model Info | |
| --- | --- |
| More information | [link ↗](https://docs.api.pruna.ai/guides/models/p-image-ideogram) |

## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

| Provider | ID | Pricing |
| --- | --- | --- |
| ![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-7f9dd9bd2e82a091.svg)![](https://examples.aig.cloudflare.com/provider-icons/prunaai/brand-dark-9bfe4ade0422023c.svg) [Pruna AI ↗](https://www.pruna.ai/) | `pruna` | <ul><li>Per provider unit: $0.0005</li></ul> |

## Usage

```ts
const response = await env.AI.run(
  'pruna/p-image-ideogram',
  {
    prompt:
      'A bold modern conference poster in a clean Swiss layout. Headline "BUILD AT THE EDGE", subheading "Developer Week · March 12–14", footer "Register at example.com". Orange and black geometric shapes on an off-white background.',
    image_size: '2K',
    aspect_ratio: '3:4',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "pruna/p-image-ideogram",
  "input": {
    "prompt": "A bold modern conference poster in a clean Swiss layout. Headline \"BUILD AT THE EDGE\", subheading \"Developer Week · March 12–14\", footer \"Register at example.com\". Orange and black geometric shapes on an off-white background.",
    "image_size": "2K",
    "aspect_ratio": "3:4"
  }
}'
```

![Event Poster with Exact Text](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/event-poster-with-exact-text.jpg)

```json
{
  "state": "Completed",
  "result": {
    "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/event-poster-with-exact-text.jpg"
  }
}
```

## Examples

<details>

<summary>**Logo with Tagline** — Brand mark and tagline at a custom 16:9 size, medium thinking.</summary>



```ts
const response = await env.AI.run(
  'pruna/p-image-ideogram',
  {
    prompt:
      'A minimalist logo for a coffee roaster called "Northbound Coffee" with a compass-needle mark and the tagline "Roasted in small batches", flat vector style, dark green on a cream background',
    thinking: 'medium',
    aspect_ratio: 'custom',
    width: 1600,
    height: 900,
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "pruna/p-image-ideogram",
  "input": {
    "prompt": "A minimalist logo for a coffee roaster called \"Northbound Coffee\" with a compass-needle mark and the tagline \"Roasted in small batches\", flat vector style, dark green on a cream background",
    "thinking": "medium",
    "aspect_ratio": "custom",
    "width": 1600,
    "height": 900
  }
}'
```

![Logo with Tagline](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/logo-with-tagline.jpg)

```json
{
  "state": "Completed",
  "result": {
    "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/logo-with-tagline.jpg"
  }
}
```

</details>

<details>

<summary>**Fast Draft** — The fastest, cheapest thinking level for quick drafts.</summary>



```ts
const response = await env.AI.run(
  'pruna/p-image-ideogram',
  {
    prompt:
      'A yellow sticky note on a laptop lid that says "Ship it Friday" in handwritten black marker',
    thinking: 'very low',
  },
)
console.log(response)
```

```bash
curl https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run \
  --header "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
  "model": "pruna/p-image-ideogram",
  "input": {
    "prompt": "A yellow sticky note on a laptop lid that says \"Ship it Friday\" in handwritten black marker",
    "thinking": "very low"
  }
}'
```

![Fast Draft](https://examples.aig.cloudflare.com/pruna/p-image-ideogram/fast-draft.jpg)

```json
{
  "state": "Completed",
  "result": {
    "image": "https://examples.aig.cloudflare.com/pruna/p-image-ideogram/fast-draft.jpg"
  }
}
```

</details>

## Parameters

prompt

`string`requiredminLength: 1Short text prompt describing the image to generate.

thinking

`string`enum: very low, low, medium, high, very highReasoning effort: higher levels are slower and cost more. Defaults to "high".

image\_size

`string`enum: 1K, 2KOutput resolution budget. Defaults to "1K". Ignored for custom dimensions.

aspect\_ratio

`string`enum: 1:1, 16:9, 9:16, 4:3, 3:4, 3:2, 2:3, customAspect ratio of the image. Use "custom" with width and height. Defaults to "1:1".

width

`integer`minimum: 256maximum: 2560Width in pixels for aspect\_ratio "custom" (up to 2560).

height

`integer`minimum: 256maximum: 2560Height in pixels for aspect\_ratio "custom" (up to 2560).

prompt\_upsampling

`boolean`Enhance the prompt before generation. Defaults to true.

seed

`integer`minimum: -9007199254740991maximum: 9007199254740991Random seed for reproducible generation.

output\_format

`string`enum: jpg, png, webpOutput format. Defaults to jpg.

output\_quality

`integer`minimum: 0maximum: 100Output quality from 0 to 100; ignored for png. Defaults to 80.

enable\_safety\_filter

`boolean`Also block hate, harassment, threats, illicit content and graphic violence. Defaults to false.

enable\_copyright\_filter

`boolean`Reject prompts that ask for a copyrighted character, a trademark or logo, or a real person's likeness. Defaults to false.

image

`string`format: uriPresigned URL for the generated image.

## API Schemas (Raw)

Input [Open](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-input.json) [Download](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-input.json)

Output [Open](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-output.json) [Download](https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/schema-output.json)

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/#page","headline":"P-Image-Ideogram","description":"P-Image-Ideogram is a text-to-image model from Pruna with strong typography and prompt understanding, well suited to posters, logos and layouts with rendered text. A thinking level trades speed for quality, at 1K or 2K resolution.","url":"https://developers.cloudflare.com/ai/models/pruna/p-image-ideogram/","inLanguage":"en","image":"https://developers.cloudflare.com/og-docs.png","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
