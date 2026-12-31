---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: Wrangler commands for managing Basin Pipelines resources.
title: Wrangler commands
image: https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/og.png?v=56104d764447ca64
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/basin-pipelines/llms.txt
> Use this file to discover all available pages before exploring further.

# Wrangler commands

Use the `basin pipelines` command family to manage resources:

npmyarnpnpm

```
npx wrangler basin pipelines setup
```

```
yarn wrangler basin pipelines setup
```

```
pnpm wrangler basin pipelines setup
```

npmyarnpnpm

```
npx wrangler basin pipelines streams list
```

```
yarn wrangler basin pipelines streams list
```

```
pnpm wrangler basin pipelines streams list
```

npmyarnpnpm

```
npx wrangler basin pipelines sinks list
```

```
yarn wrangler basin pipelines sinks list
```

```
pnpm wrangler basin pipelines sinks list
```

npmyarnpnpm

```
npx wrangler basin pipelines list
```

```
yarn wrangler basin pipelines list
```

```
pnpm wrangler basin pipelines list
```

## Jurisdiction

In Wrangler 4.178.0 or later, `--jurisdiction` (alias `-J`) specifies the jurisdiction for `basin pipelines streams create`, `basin pipelines sinks create`, and `basin pipelines setup`. The flag accepts `fedramp`. If you omit the flag, Wrangler creates resources in the default jurisdiction.

- `streams create` creates the stream in the jurisdiction.
- `sinks create` sets the sink's jurisdiction and checks that the R2 bucket exists in it. Generated R2 credentials are scoped to the bucket in that jurisdiction.
- `setup` creates the stream, sink, and R2 bucket in the jurisdiction, and enables Basin Catalog in it for Basin Catalog sinks.

For setup and examples, refer to [Data location](https://developers.cloudflare.com/basin-pipelines/platform/data-location/).

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/#page","headline":"Wrangler commands","description":"Wrangler commands for managing Basin Pipelines resources.","url":"https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/","inLanguage":"en","image":"https://developers.cloudflare.com/basin-pipelines/reference/wrangler-commands/og.png?v=56104d764447ca64","dateModified":"2026-12-30","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
