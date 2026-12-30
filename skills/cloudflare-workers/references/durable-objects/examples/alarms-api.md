---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
description: Use the Durable Objects Alarms API to batch requests to a Durable Object.
title: Use the Alarms API
image: https://developers.cloudflare.com/durable-objects/examples/alarms-api/og.png?v=6688fcda3f42613f
---

[Skip to content](#main-content)

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/durable-objects/llms.txt
> Use this file to discover all available pages before exploring further.

# Use the Alarms API

Use the Durable Objects Alarms API to batch requests to a Durable Object.

This example implements an `alarm()` handler that allows batching of requests to a single Durable Object.

Each request stores its body under a unique key. If no alarm is pending, the request schedules a one-time alarm for 10 seconds later. When the alarm runs, it reads the queued entries and sends their bodies as a JSON array.

Replace `https://example.com/some-upstream-service` with an endpoint that accepts a `POST` request containing a JSON array of request body strings.

*src/index.jsjs*

```js
import { DurableObject } from "cloudflare:workers";

// Worker
export default {
	async fetch(request, env) {
		return await env.BATCHER.getByName("foo").fetch(request);
	},
};

// Durable Object
export class Batcher extends DurableObject {
	storage;

	constructor(ctx, env) {
		super(ctx, env);
		this.storage = ctx.storage;
	}

	async fetch(request) {
		const body = await request.text();
		const key = `item:${crypto.randomUUID()}`;

		// Store the request with a unique key before scheduling the alarm.
		await this.storage.put(key, body);

		// If there is no alarm currently set, set one for 10 seconds from now.
		// Later requests can join the batch until the alarm reads the queue.
		const currentAlarm = await this.storage.getAlarm();
		if (currentAlarm == null) {
			await this.storage.setAlarm(Date.now() + 1000 * 10);
		}

		return new Response(JSON.stringify({ queued: key }), {
			headers: {
				"content-type": "application/json;charset=UTF-8",
			},
		});
	}

	async alarm() {
		const vals = await this.storage.list({ prefix: "item:" });
		if (vals.size === 0) {
			return;
		}

		const response = await fetch("https://example.com/some-upstream-service", {
			method: "POST",
			headers: {
				"content-type": "application/json;charset=UTF-8",
			},
			body: JSON.stringify(Array.from(vals.values())),
		});
		if (!response.ok) {
			throw new Error(`Upstream rejected batch: ${response.status}`);
		}

		// Delete only the keys sent in this batch so requests that arrived
		// during fetch() and their scheduled alarm remain intact.
		const keys = Array.from(vals.keys());
		for (let i = 0; i < keys.length; i += 128) {
			await this.storage.delete(keys.slice(i, i + 128));
		}
	}
}
```

*src/index.tsts*

```ts
import { DurableObject } from "cloudflare:workers";

interface BatcherEnv {
	BATCHER: DurableObjectNamespace<Batcher>;
}

// Worker
export default {
	async fetch(request: Request, env: BatcherEnv) {
		return await env.BATCHER.getByName("foo").fetch(request);
	},
};

// Durable Object
export class Batcher extends DurableObject<BatcherEnv> {
	private readonly storage: DurableObjectStorage;

	constructor(ctx: DurableObjectState, env: BatcherEnv) {
		super(ctx, env);
		this.storage = ctx.storage;
	}

	async fetch(request: Request) {
		const body = await request.text();
		const key = `item:${crypto.randomUUID()}`;

		// Store the request with a unique key before scheduling the alarm.
		await this.storage.put(key, body);

		// If there is no alarm currently set, set one for 10 seconds from now.
		// Later requests can join the batch until the alarm reads the queue.
		const currentAlarm = await this.storage.getAlarm();
		if (currentAlarm == null) {
			await this.storage.setAlarm(Date.now() + 1000 * 10);
		}

		return new Response(JSON.stringify({ queued: key }), {
			headers: {
				"content-type": "application/json;charset=UTF-8",
			},
		});
	}

	async alarm() {
		const vals = await this.storage.list({ prefix: "item:" });
		if (vals.size === 0) {
			return;
		}

		const response = await fetch("https://example.com/some-upstream-service", {
			method: "POST",
			headers: {
				"content-type": "application/json;charset=UTF-8",
			},
			body: JSON.stringify(Array.from(vals.values())),
		});
		if (!response.ok) {
			throw new Error(`Upstream rejected batch: ${response.status}`);
		}

		// Delete only the keys sent in this batch so requests that arrived
		// during fetch() and their scheduled alarm remain intact.
		const keys = Array.from(vals.keys());
		for (let i = 0; i < keys.length; i += 128) {
			await this.storage.delete(keys.slice(i, i + 128));
		}
	}
}
```

*src/entry.pypy*

```py
from pyodide.ffi import to_js
from workers import DurableObject, Response, WorkerEntrypoint, fetch
import json
import time
import uuid

# Worker
class Default(WorkerEntrypoint):
	async def fetch(self, request):
		stub = self.env.BATCHER.getByName("foo")
		return await stub.fetch(request)

# Durable Object
class Batcher(DurableObject):
	def __init__(self, ctx, env):
		super().__init__(ctx, env)
		self.storage = ctx.storage

	async def fetch(self, request):
		body = await request.text()
		key = f"item:{uuid.uuid4()}"

		# Store the request with a unique key before scheduling the alarm.
		await self.storage.put(key, body)

		# If there is no alarm currently set, set one for 10 seconds from now.
		# Later requests can join the batch until the alarm reads the queue.
		current_alarm = await self.storage.getAlarm()
		if current_alarm is None:
			await self.storage.setAlarm(int(time.time() * 1000) + 1000 * 10)

		return Response.json(
			{"queued": key}
		)

	async def alarm(self):
		vals = await self.storage.list(prefix="item:")
		if len(vals) == 0:
			return

		response = await fetch(
			"https://example.com/some-upstream-service",
			method="POST",
			headers={"content-type": "application/json;charset=UTF-8"},
			body=json.dumps(list(vals.values())),
		)
		if not response.ok:
			raise RuntimeError(f"Upstream rejected batch: {response.status}")

		# Delete only the keys sent in this batch so requests that arrived
		# during fetch() and their scheduled alarm remain intact.
		keys = list(vals.keys())
		for i in range(0, len(keys), 128):
			await self.storage.delete(to_js(keys[i : i + 128]))
```

An outbound `fetch()` does not hold the input gate while it waits for the upstream response. New requests can enqueue entries during that wait. While `alarm()` is running, `getAlarm()` returns no pending alarm until another request schedules one.

After a successful `2xx` response, the handler deletes only the keys it read for that batch, in groups of up to 128. This leaves newer entries and their scheduled alarm intact.

If `fetch()` throws or the upstream returns a non-`2xx` response, the handler throws before deleting the entries. The [Alarms API](https://developers.cloudflare.com/durable-objects/api/alarms/#alarm) retries a failed alarm with backoff up to six times, unless a newer alarm is already scheduled. A newer alarm reads the retained entries along with any new ones. If retries run out, the entries stay queued until another alarm is scheduled.

Ensure that the upstream endpoint is idempotent. The same entries may be sent again if the upstream processes them without the Worker receiving the response or having finished deleting the entries.

## Configure the Worker

Use the configuration for your language to bind `BATCHER` to the `Batcher` class and [create its SQLite-backed namespace](https://developers.cloudflare.com/durable-objects/reference/durable-objects-migrations/).

### JavaScript and TypeScript

Save the TypeScript example as `src/index.ts`. For JavaScript, save it as `src/index.js` and change the entrypoint path to match.

With the [Cloudflare CLI (`cf`)](https://developers.cloudflare.com/cf/get-started/), configure the class and binding in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/). With Wrangler, use your [Wrangler configuration file](https://developers.cloudflare.com/workers/wrangler/configuration/).

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

*cloudflare.config.tsts*

```ts
import { bindings, defineConfig, exports } from "cf/config";
import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
worker: {
	name: "durable-object-alarm",
	entrypoint,
	// Set this to today's date
	compatibilityDate: "2026-12-30",
	exports: {
		Batcher: exports.durableObject({ storage: "sqlite" }),
	},
	env: {
		BATCHER: bindings.durableObject({
			worker: "durable-object-alarm",
			exportName: "Batcher",
		}),
	},
},
});
```

Wrangler

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "durable-object-alarm",
  "main": "src/index.ts",
  // Set this to today's date
  "compatibility_date": "2026-12-30",
  "upload_source_maps": true,
  "durable_objects": {
    "bindings": [
      {
        "name": "BATCHER",
        "class_name": "Batcher"
      }
    ]
  },
  "exports": {
    "Batcher": {
      "type": "durable-object",
      "storage": "sqlite"
    }
  }
}
```

```toml
name = "durable-object-alarm"
main = "src/index.ts"
# Set this to today's date
compatibility_date = "2026-12-30"
upload_source_maps = true

[[durable_objects.bindings]]
name = "BATCHER"
class_name = "Batcher"

[exports.Batcher]
type = "durable-object"
storage = "sqlite"
```

Deploy the Worker:

The following content appears twice: first for the Cloudflare CLI (`cf`), then for Wrangler. Use `cf` for new projects. In an existing project, use the CLI that the project already uses.

Cloudflare CLI

```sh
cf deploy
```

Wrangler

npmyarnpnpm

```
npx wrangler deploy
```

```
yarn wrangler deploy
```

```
pnpm wrangler deploy
```

### Python

Save the Python example as `src/entry.py`. Follow the [Python Workers package setup](https://developers.cloudflare.com/workers/languages/python/packages/) to add `workers-py` and `workers-runtime-sdk` as development dependencies and run the Worker locally.

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "durable-object-alarm",
  "main": "src/entry.py",
  // Set this to today's date
  "compatibility_date": "2026-12-30",
  "compatibility_flags": [
    "python_workers"
  ],
  "durable_objects": {
    "bindings": [
      {
        "name": "BATCHER",
        "class_name": "Batcher"
      }
    ]
  },
  "migrations": [
    {
      "tag": "v1",
      "new_sqlite_classes": [
        "Batcher"
      ]
    }
  ]
}
```

```toml
name = "durable-object-alarm"
main = "src/entry.py"
# Set this to today's date
compatibility_date = "2026-12-30"
compatibility_flags = ["python_workers"]

[[durable_objects.bindings]]
name = "BATCHER"
class_name = "Batcher"

[[migrations]]
tag = "v1"
new_sqlite_classes = ["Batcher"]
```

Deploy the Python Worker:

```sh
uv run pywrangler deploy
```

Was this helpful?

YesNo

## On this page

[![](https://developers.cloudflare.com/_astro/logo.te5VL_aD.svg)Docs](https://developers.cloudflare.com/)

```json
{"@context":"https://schema.org","@type":"TechArticle","@id":"https://developers.cloudflare.com/durable-objects/examples/alarms-api/#page","headline":"Use the Alarms API","description":"Use the Durable Objects Alarms API to batch requests to a Durable Object.","url":"https://developers.cloudflare.com/durable-objects/examples/alarms-api/","inLanguage":"en","image":"https://developers.cloudflare.com/durable-objects/examples/alarms-api/og.png?v=6688fcda3f42613f","dateModified":"2026-12-30","publisher":{"@type":"Organization","name":"Cloudflare","description":"One platform for your apps, agents, and workforce. Build, secure, and scale without managing infrastructure","url":"https://www.cloudflare.com/","sameAs":["https://github.com/cloudflare","https://www.linkedin.com/company/cloudflare","https://x.com/cloudflare"],"logo":{"@type":"ImageObject","url":"https://developers.cloudflare.com/logo.svg"},"address":{"@type":"PostalAddress","streetAddress":"101 Townsend St","addressLocality":"San Francisco","addressRegion":"CA","postalCode":"94107","addressCountry":"US"},"contactPoint":[{"@type":"ContactPoint","contactType":"Customer Support","url":"https://support.cloudflare.com/","availableLanguage":["English"]},{"@type":"ContactPoint","contactType":"Sales","url":"https://www.cloudflare.com/contact/","availableLanguage":["English"]}]},"isPartOf":{"@type":"WebSite","@id":"https://developers.cloudflare.com/#website","name":"Cloudflare Docs","url":"https://developers.cloudflare.com/"}}
```
