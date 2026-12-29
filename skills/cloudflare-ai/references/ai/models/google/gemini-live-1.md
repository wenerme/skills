---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: Gemini Live 1 is Google's real-time voice model. It takes streaming audio, text, and images over a WebSocket and answers with natural speech, with barge-in, function calling, configurable thinking, and Google Search grounding.
title: Gemini Live 1
image: https://developers.cloudflare.com/og-docs.png
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/llms.txt
> Use this file to discover all available pages before exploring further.

![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![Google logo](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg)

# Gemini Live 1

websocket • Google

Model ID

`google/gemini-live-1` Copy

Use with the [Workers AI binding](https://developers.cloudflare.com/ai-gateway/usage/worker-binding-methods/), the AI Gateway [REST API](https://developers.cloudflare.com/ai-gateway/usage/rest-api/), or the [Unified API](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/).

Calling the provider directly? Use the provider's model name instead, including with [provider-native endpoints](https://developers.cloudflare.com/ai-gateway/usage/providers/) or the provider's own SDK. For example, Anthropic's name for `anthropic/claude-opus-5.6` is `claude-opus-5-6`.

- Third-party

Gemini Live 1 is Google's real-time voice model. It takes streaming audio, text, and images over a WebSocket and answers with natural speech, with barge-in, function calling, configurable thinking, and Google Search grounding.

| Model Info | |
| --- | --- |
| Context Window [↗](https://developers.cloudflare.com/workers-ai/platform/glossary/) | 131,072 tokens |
| Terms and License | [link ↗](https://ai.google.dev/gemini-api/terms) |
| More information | [link ↗](https://ai.google.dev/gemini-api/docs/models/gemini-live-1) |

## Providers

These providers serve this model, in order of preference. To choose providers for a request, use the provider ID with [multi-provider routing](https://developers.cloudflare.com/ai-gateway/features/routing/multi-provider-routing/).

| Provider | ID | Pricing |
| --- | --- | --- |
| ![](https://examples.aig.cloudflare.com/provider-icons/google/brand-475df4ceb2e4354e.svg)![](https://examples.aig.cloudflare.com/provider-icons/google/brand-dark-553c4f8d640e5a3c.svg) [Google ↗](https://ai.google/) | `google-ai-studio` | <ul><li>Input text: $0.75 per 1M tokens</li><li>Input audio: $3.00 per 1M tokens</li><li>Input image: $1.00 per 1M tokens</li><li>Input video: $1.00 per 1M tokens</li><li>Cached input text: $0.0375 per 1M tokens</li><li>Cached input audio: $0.15 per 1M tokens</li><li>Cached input image: $0.05 per 1M tokens</li><li>Cached input video: $0.05 per 1M tokens</li><li>Output text: $4.50 per 1M tokens</li><li>Output audio: $12.00 per 1M tokens</li><li>Reasoning: $4.50 per 1M tokens</li></ul> |

## Usage

```ts
// Open the WebSocket session
const response = await fetch(
  `https://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run?model=google/gemini-live-1`,
  {
    method: 'GET',
    headers: {
      'Authorization': `Bearer $CLOUDFLARE_API_TOKEN`,
      'Upgrade': 'websocket'
    }
  }
)

const ws = response.webSocket
ws.accept()

// Gemini Live sends its JSON messages as binary frames
ws.addEventListener('message', (event) => {
  const text = typeof event.data === 'string' ? event.data : new TextDecoder().decode(event.data)
  const message = JSON.parse(text)

  if (message.setupComplete) {
    // The session is ready: stream audio, images, or text
    ws.send(JSON.stringify({ realtimeInput: { text: 'Hello! What can you do?' } }))
  }
  for (const part of message.serverContent?.modelTurn?.parts ?? []) {
    // Base64 PCM16 audio at 24kHz
    if (part.inlineData) playAudio(part.inlineData.data)
  }
  if (message.serverContent?.turnComplete) {
    ws.close(1000, 'done')
  }
})

// The first message must be setup
ws.send(JSON.stringify({
  setup: {
    model: 'models/gemini-live-1',
    generationConfig: { responseModalities: ['AUDIO'] },
    outputAudioTranscription: {}
  }
}))
```

```bash
# WebSocket connections require a WebSocket client; curl does not support them
# Use wscat, websocat, or a programming language WebSocket library

wscat -c 'wss://api.cloudflare.com/client/v4/accounts/$CLOUDFLARE_ACCOUNT_ID/ai/run?model=google/gemini-live-1' \
  -H 'Authorization: Bearer $CLOUDFLARE_API_TOKEN'

# Then send the setup message first:
# {"setup":{"model":"models/gemini-live-1","generationConfig":{"responseModalities":["AUDIO"]}}}
```

## Parameters

websocket

`boolean`requiredconst: trueOpens a real-time WebSocket session. Send a Gemini Live API \`setup\` message first, wait for \`setupComplete\`, then stream audio, text, or images with \`realtimeInput\` messages.

url

`string`WebSocket URL for the realtime connection (e.g., wss://...)

▶headers{}

`object`Optional headers to include when establishing the WebSocket connection (e.g., Authorization)

## API Schemas (Raw)

Input [Open](https://developers.cloudflare.com/ai/models/google/gemini-live-1/schema-input.json) [Download](https://developers.cloudflare.com/ai/models/google/gemini-live-1/schema-input.json)

Output [Open](https://developers.cloudflare.com/ai/models/google/gemini-live-1/schema-output.json) [Download](https://developers.cloudflare.com/ai/models/google/gemini-live-1/schema-output.json)

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/ai/models/google/gemini-live-1/#page","headline":"Gemini Live 1","description":"Gemini Live 1 is Google's real-time voice model. It takes streaming audio, text, and images over a WebSocket and answers with natural speech, with barge-in, function calling, configurable thinking, and Google Search grounding.","url":"https://developers.cloudflare.com/ai/models/google/gemini-live-1/","inLanguage":"en","image":"https://developers.cloudflare.com/og-docs.png","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
