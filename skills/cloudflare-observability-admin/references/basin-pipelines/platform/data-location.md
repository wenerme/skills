---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: Choose a jurisdiction for Basin Pipelines streams, sinks, and the R2 buckets they write to.
title: Data location
image: https://developers.cloudflare.com/basin-pipelines/platform/data-location/og.png?v=731aad8658595cf0
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/basin-pipelines/llms.txt
> Use this file to discover all available pages before exploring further.

# Data location

Basin Pipelines streams and sinks run in the default jurisdiction unless you specify one when you create them. Sinks write to an R2 bucket, and the sink's jurisdiction must match the jurisdiction of that bucket. For how R2 places data, refer to [R2 data location](https://developers.cloudflare.com/r2/reference/data-location/).

## Jurisdictional restrictions

A jurisdiction restricts where Basin Pipelines ingests and processes events and where R2 stores the output. You select a jurisdiction when you create a stream or sink, and you cannot change it afterward.

All streams and sinks in a pipeline must share the same jurisdiction. A stream in the default jurisdiction cannot feed a sink in the FedRAMP Moderate jurisdiction, and the reverse is also true.

FedRAMP Moderate is the only jurisdiction you can specify in Basin Pipelines.

FedRAMP Moderate beta

Basin Pipelines support for the FedRAMP Moderate jurisdiction is in beta and is awaiting FedRAMP Moderate certification.

### Create a pipeline in the FedRAMP Moderate jurisdiction

With Wrangler 4.178.0 or later, pass `--jurisdiction fedramp` to the setup wizard:

npmyarnpnpm

```
npx wrangler basin pipelines setup --jurisdiction fedramp
```

```
yarn wrangler basin pipelines setup --jurisdiction fedramp
```

```
pnpm wrangler basin pipelines setup --jurisdiction fedramp
```

The wizard creates the stream, the sink, and the R2 bucket in the FedRAMP Moderate jurisdiction. If the bucket does not exist, the wizard creates it. For a Basin Catalog sink, the wizard prompts for a catalog API token and enables [Basin Catalog in the FedRAMP Moderate jurisdiction](https://developers.cloudflare.com/basin-catalog/platform/data-location/#jurisdictional-restrictions) on the bucket. Catalog names are unique across jurisdictions, so the wizard stops if a catalog with the same bucket name already exists in another jurisdiction.

### Create streams and sinks individually

To create a stream in the FedRAMP Moderate jurisdiction, pass `--jurisdiction fedramp` to `basin pipelines streams create`:

npmyarnpnpm

```
npx wrangler basin pipelines streams create my_stream --jurisdiction fedramp
```

```
yarn wrangler basin pipelines streams create my_stream --jurisdiction fedramp
```

```
pnpm wrangler basin pipelines streams create my_stream --jurisdiction fedramp
```

The stream's HTTP endpoint is on `fedramp.ingest.cloudflare.com`. To find the full endpoint URL, run `basin pipelines streams get <STREAM_NAME_OR_ID>`.

To create a sink that writes to an R2 bucket in the FedRAMP Moderate jurisdiction, pass `--jurisdiction fedramp` to `basin pipelines sinks create`. The bucket must already exist in that jurisdiction.

npmyarnpnpm

```
npx wrangler basin pipelines sinks create my_sink --type r2 --bucket my-bucket --jurisdiction fedramp
```

```
yarn wrangler basin pipelines sinks create my_sink --type r2 --bucket my-bucket --jurisdiction fedramp
```

```
pnpm wrangler basin pipelines sinks create my_sink --type r2 --bucket my-bucket --jurisdiction fedramp
```

If you do not provide R2 credentials, Wrangler generates credentials scoped to the FedRAMP Moderate bucket.

For a [Basin Catalog sink](https://developers.cloudflare.com/basin-pipelines/sinks/available-sinks/r2-data-catalog/), enable Basin Catalog on the FedRAMP Moderate bucket first. For instructions, refer to [Create a catalog in the FedRAMP Moderate jurisdiction](https://developers.cloudflare.com/basin-catalog/platform/data-location/#create-a-catalog-in-the-fedramp-moderate-jurisdiction).

Note

Cloudflare Enterprise customers may contact their account team or [**Cloudflare Support**](https://developers.cloudflare.com/support/contacting-cloudflare-support/) to get access to the FedRAMP jurisdiction.

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/basin-pipelines/platform/data-location/#page","headline":"Data location","description":"Choose a jurisdiction for Basin Pipelines streams, sinks, and the R2 buckets they write to.","url":"https://developers.cloudflare.com/basin-pipelines/platform/data-location/","inLanguage":"en","image":"https://developers.cloudflare.com/basin-pipelines/platform/data-location/og.png?v=731aad8658595cf0","dateModified":"2026-12-30","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
