---
name: crawlbrulee-mcp-local
description: use when crawlbrulee's mcp tools should run from the local `@crawlbrulee/mcp` stdio server, started with npx and an api key from the environment, for example to send your own headers and cookies with a scrape, attach a webhook to a background job, or ask for raw html. covers installing it in each host, the key setup, its seven tools and its error codes. for the hosted server with a browser sign-in, use crawlbrulee-mcp.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# 🍮 crawlbrulee mcp server, local

`@crawlbrulee/mcp` runs crawlbrulee's mcp tools on your user's machine, so the agent can scrape and map without any glue code. it's a thin stdio adapter over `@crawlbrulee/sdk`, `npx`-runnable with zero install, and it reads an api key from its environment.

most users don't need it: the hosted server at `https://api.crawlbrulee.com/mcp` has the same seven tools, needs no install and signs your user in through their browser (see **crawlbrulee-mcp**; the crawlbrulee plugin connects to it). the local server is for the few fields the hosted one leaves out: your own `headers` and `cookies`, a `webhook` on a background job, `extract.raw_html`, and the screenshot's `viewport`. both servers take the same `actions` (see below).

this skill is the tool surface. for what the api actually does — extract formats, proxy tiers, caching, errors — read **crawlbrulee-api** and the capability skills.

## install

the server reads `CRAWLBRULEE_API_KEY` (a `cwbl_…` key) from its environment each time it starts. your user gets the key and puts it in their shell profile themselves, as in **crawlbrulee** (set up auth). never ask for the key in the chat, and never print it.

add the server with no key in its config, before or after the export:

```bash
claude mcp add crawlbrulee -- npx -y @crawlbrulee/mcp
```

hosts that read a json mcp config take the same thing as an entry: the command `npx` and the args `-y @crawlbrulee/mcp`.

where the variable doesn't reach the server on its own:

- **Codex** passes it only when it's listed. in `~/.codex/config.toml`, add `env_vars = ["CRAWLBRULEE_API_KEY"]` under `[mcp_servers.crawlbrulee]`.
- **Gemini CLI** passes it only when it's listed. in `~/.gemini/settings.json` (or `.gemini/settings.json` in a project), give the `crawlbrulee` entry under `mcpServers` the line `"env": { "CRAWLBRULEE_API_KEY": "$CRAWLBRULEE_API_KEY" }`.
- **Cursor and Windsurf:** name it to be sure. in `~/.cursor/mcp.json` (Cursor) or `mcp_config.json` (Windsurf, opened from its mcp settings), give the `crawlbrulee` entry under `mcpServers` the line `"env": { "CRAWLBRULEE_API_KEY": "${env:CRAWLBRULEE_API_KEY}" }`.
- **apps opened from the dock or the start menu**, like Claude Desktop, may not read the shell profile. there, your user writes the key into the app's config themselves. for Claude Desktop that's `~/Library/Application Support/Claude/claude_desktop_config.json` on macOS, `%APPDATA%\Claude\claude_desktop_config.json` on Windows.

the full entry for each host: <https://crawlbrulee.com/docs/mcp/local#install>.

other ways your user can enter the key, without the shell profile: VS Code asks in a masked prompt with an `inputs` entry (`"password": true`, then `"CRAWLBRULEE_API_KEY": "${input:crawlbrulee-api-key}"` in the server's `env`); or they write it into the config themselves, in their own terminal (in Claude Code, not with the `!` prefix: that adds the command and its output to the chat).

when your user says it's done, call `whoami` to check the key works. the tools tell you what to do when the key is wrong: `missing_api_key` means your user needs to get a key, `invalid_credentials` means it's expired, revoked or mistyped and your user creates a new one. either way they put it in place themselves.

## tools

seven tools, all schema-described — the agent sees every parameter inline.

| tool | what it does |
| --- | --- |
| `scrape` | fetch one url, wait for the result |
| `scrape_async` | submit a background scrape → `{ job_id }` |
| `scrape_status` | look up a job: `pending` / `running` / `done` / `failed` |
| `scrape_result` | fetch a finished job's result |
| `map` | enumerate a site's urls |
| `usage` | credits, quota, concurrency, cycle reset — no arguments |
| `whoami` | org name, token name, masked token preview — no arguments |

### `scrape`

only `url` is required. a bare call returns markdown + metadata — **cleaned html is opt-in**.

```jsonc
{
  "url": "https://example.com",
  "extract": {
    "markdown": true,
    "links": true,
    "screenshot": { "type": "full_page", "device_mode": "desktop" }
  },
  "require_js": false,
  "proxy": "auto",
  "cleanup": { "ads_and_popups": true, "exclude_selectors": ["nav", "footer"] },
  "cache": { "max_age": 3600 },
  "location": { "locale": "en-US", "country": "US" },
  "zero_data_retention": false // true keeps the result out of the shared cache, +1 credit — see below
}
```

`proxy` defaults to `auto` (steps up on its own when a site needs more: a stronger proxy, a real browser, or both). `require_js: true` goes straight to a browser; without it, a page that needs one still gets one. screenshots come back as urls the agent fetches separately; in the rare case one can't be captured, the `screenshot` field is left out and the rest of the outputs still arrive — unless the screenshot was the *only* output requested, in which case the call errors (`unsupported_screenshot_output` for content types that can't be screenshotted) and isn't billed. scrape results carry `response_meta.usage`, so the agent can see per-call cost without calling `usage`: `total_credit_cost` is what the call cost, and `engine_credit_cost`, `proxy_multiplier`, `screenshot_slicing_credit_cost` and `zero_data_retention_credit_cost` are the parts that make it up. use `engine: "cache"` to identify a cache hit.

**`zero_data_retention: true`** (on `scrape`, `scrape_async` and `map`; needs `@crawlbrulee/mcp` `1.2.0` or newer) keeps the result out of the shared cache; anything stored to deliver it is kept for 24 hours, then deleted. it adds 1 credit and must be enabled for your organization. see [zero data retention](https://crawlbrulee.com/docs/zero-data-retention). only send it when the user asks for it.

**`priority`** (on `scrape` and `map`, not on `scrape_async`; needs `@crawlbrulee/mcp` `2.1.0` or newer): `normal` (the default) or `high`. it only matters when every concurrency slot of the plan is in use, for example while `scrape_async` jobs run at the account's maximum concurrency. then `normal` fails at once with `usage_allocation_error` (`concurrency_limit`), and `high` waits up to 30 seconds for a free slot, ahead of the waiting jobs. if none frees up, it fails the same way. same price. a `high` call can take up to 30 seconds longer. if the tool's input has no `priority` field, the server is too old: tell your user to update it.

**check `page_status_code` before you use the content.** a page the site really served is a normal `scrape` result, not a tool error — a `404`, `410` or `503` page comes back with its content, and the site's status is in `page_status_code` at the top level. the markdown of a `404` page is the site's "not found" text; tell the user the page answered `404` instead of treating that text as the page. `5xx` pages are never billed, and neither are `403`, `407`, `408`, `429`, `444` or `451` pages — see **crawlbrulee-api**. if a result has no `page_status_code`, it came from before the field existed, and the page was served normally.

**need to click or scroll first?** `scrape` and `scrape_async` take `actions`: a list of `wait`, `scroll`, `wait_for` (an element), `hover` and `click`, run in order before the page is read (needs `@crawlbrulee/mcp` `2.0.0` or newer). up to 12, and 60 seconds for the waits and scroll durations of the whole list:

```jsonc
{
  "url": "https://shop.example.com/books/",
  "actions": [
    { "type": "click", "selector": "button.load-more" },
    { "type": "scroll", "to": "bottom" }
  ]
}
```

cleanup runs first, so ads, popups and cookie banners are already gone; a popup that opens later can block a click, so click its close button first with `"optional": true`. a failed action stops the list: the page still comes back, with the `actions_incomplete` warning, and the result's `actions` says what happened to each one: `ok`, `failed`, `skipped` (it failed, but it was `optional`) or `not_run`. a click that loads a new page is followed: the result is that page, and the rest of the list runs there. when you know the next page's url, such as `?page=2`, scrape it directly instead of clicking to it: it loads once, so it comes back faster, and it can come from the cache. a call with actions never uses the cache, and a long list on a slow page can take longer than your app waits for a tool reply, so use `scrape_async` for it. a retry runs the actions again from the start, so never use them for anything that must happen only once, such as an order. to fill in and send a form (type text into a field, pick an option in a dropdown), call the http api: this server does not offer those actions. from `2.0.0` the screenshot no longer takes `actions_before`: put its waits and scrolls in `actions`, where `{ "type": "wait", "ms": 1000 }` and `{ "type": "scroll", "pixels": 800 }` work as before. see [actions](https://crawlbrulee.com/docs/scrape/actions).

**need a few values, not the whole page?** name them by css selector in `extract.elements` and the result has just those, as json, under a top-level `elements` (needs `@crawlbrulee/mcp` `1.3.0` or newer). far less for the agent to read than the markdown, and no extra credits:

```jsonc
{
  "url": "https://shop.example.com/books/",
  "extract": {
    "markdown": false, "metadata": false,
    "elements": {
      "heading": "h1",
      "books": {
        "selector": "article.book",
        "all": true,
        "fields": {
          "title": { "selector": "h3 a", "output": "attribute", "attribute": "title" },
          "price": ".price"
        }
      }
    }
  }
}
// → "elements": { "heading": "Books", "books": [{ "title": "The Night Garden", "price": "€18.90" }, …] }
```

`fields` are read inside each match (`:scope` reads the match itself), so each product's values stay together. a name with no match is `null` (`[]` for a list); JSON-LD blocks can be selected (`script[type="application/ld+json"]` with `all: true` gives each block's text, for you to parse), other scripts and `<style>` can't; an invalid selector is a `validation_error`; `elements_truncated` in `warnings` means a value hit a limit; a json, plain-text, xml or markdown page lists `elements` in `unsupported_fields`. the same input works on `scrape_async`. see **crawlbrulee-scrape** and [targeted extraction](https://crawlbrulee.com/docs/scrape/targeted-extraction).

**your own headers and cookies.** `scrape` and `scrape_async` take `headers` (an object of name → value) and `cookies` (a list of `{ "name", "value" }`), sent to the site with the request (needs `@crawlbrulee/mcp` `1.4.0` or newer):

```jsonc
{
  "url": "https://app.example.com/orders",
  "extract": { "markdown": true },
  "headers": { "Authorization": "Bearer <short-lived token>" },
  "cookies": [{ "name": "session_id", "value": "<session>" }]
}
```

- **the values pass through the chat.** a tool call's input stays in the chat history, so ask your user for a short-lived token or session made for this, never a password or a long-lived key. say so before you ask. for long-lived secrets, use the cli or an sdk, where you can read them from an environment variable or a file.
- headers go only to the origin of `url` (or its https version, for an http url), cookies only to its host. the call skips the cache and is billed as a normal fresh scrape. a header you can't set is a `validation_error` whose message names it. your own `User-Agent` adds the `custom_user_agent` warning. `map` doesn't take them.
- a server older than `1.4.0` doesn't know these fields and drops them. if the `scrape` tool's input has no `headers` field, the server is too old: tell your user to update it. if the field is there and the result is still the site's login page, the token or session has likely expired.
- see **crawlbrulee-scrape** and [headers and cookies](https://crawlbrulee.com/docs/scrape/custom-headers-and-cookies).

**a pdf, and dark-mode screenshots.** `scrape` and `scrape_async` take `extract.pdf` (`{}` for every default) and `extract.screenshot.color_scheme` (`light` or `dark`), as in the api (needs `@crawlbrulee/mcp` `1.5.0` or newer).

- the pdf comes back as a top-level `pdf` with a signed `url` and its size in `bytes`. the link expires 24 hours after the scrape: download the file if your user needs it later. it costs what a screenshot costs, and a pdf with a screenshot in one call is billed once.
- in the rare case the pdf can't be made, `pdf` is left out and `warnings` has `pdf_unavailable`. a pdf-only call errors instead (`unsupported_pdf_output` when the content type can't be made into a pdf) and isn't billed.
- `color_scheme: "dark"` asks the site for its dark theme, at no extra cost. a pdf in the same call shows it too; a pdf without a screenshot is made with the light theme.
- the options are in **crawlbrulee-scrape** (pdf) and **crawlbrulee-screenshots** (`color_scheme`).

see **crawlbrulee-scrape** and **crawlbrulee-screenshots** for what the fields mean.

### `scrape_async`, `scrape_status`, `scrape_result`

for slow pages or batches: submit, poll, fetch. `scrape_async` takes the same input as `scrape`, except `priority`, plus an optional per-job completion `webhook`:

```jsonc
{
  "url": "https://example.com",
  "extract": { "markdown": true },
  "webhook": {
    "url": "https://hooks.example.com/cwbl",
    "metadata": { "ref": "order-42" }
  }
}
```

`scrape_async` returns `{ "job_id": "…" }`. poll `scrape_status` until `done`, then call `scrape_result` — which returns the same shape as `scrape`, `page_status_code` included. `scrape_status` carries `response_meta.usage` once the job is `done`. when it's `failed`, `error` is the failure type: `queue_timeout` (it waited too long to start, so it was not run), `insufficient_credits` (not enough credits left when it was about to start, so it was not run) or `scrape_failed` (any other failure); treat one you don't know as `scrape_failed`. `error_msg` says what went wrong and what to do: show `error_msg` to the user, branch on `error`. `scrape_result` errors if the job hasn't finished, so check status first. `done` means a page came back — a `404` page ends `done` too — so check `page_status_code` on the result. `failed` means no page came back, or a job that asked only for a screenshot or a pdf got none (not billed; `scrape_result` then errors with `job_failed`, whose text ends with `Failure type: <type>.` from mcp `2.1.0`, or with `unsupported_screenshot_output` / `unsupported_pdf_output` when the content type can't be captured).

with a `webhook` attached we deliver a single signed `scrape.complete` `POST` when the job finishes, with your `metadata` echoed back — react on completion instead of polling. see **crawlbrulee-scrape-async** for the lifecycle and signature verification.

### `map`

```jsonc
{
  "url": "https://example.com",
  "sitemap_url": "https://example.com/sitemap-products.xml", // optional: read this one sitemap file
  "depth": 3, // levels of nested sitemaps to read, 0 to 3, default 3
  "entries": "pages", // "pages" (default), "sitemaps" or "all"
  "modified_since": "2026-11-01T00:00:00Z", // optional: only entries changed since then
  "max_results": 5000, // collection ceiling, default 5000, max 100000
  "sitemap_only": false,
  "types": { "internal": true, "external": false, "internal_subdomains": true },
  "page": 1,
  "limit": 1000, // page size — default 5000, max 10000
  "zero_data_retention": false, // true keeps the result out of the shared cache, +1 credit
  "priority": "normal" // "high" waits up to 30 s for a free concurrency slot, see scrape
}
```

use it to plan which pages to scrape — there's no crawl tool, so a crawl is map plus repeated `scrape`. send only `url` for a plain map: it reads the site's top sitemap files and two nested levels, adds the home page links, and returns pages. the response's `response_meta` carries `pagination`, `truncation`, and map usage (`total_credit_cost`, `engine_credit_cost`, `proxy_multiplier`, `zero_data_retention_credit_cost`, `engine`, `proxy`; nothing for screenshots). map has no `page_status_code`: a map that found urls is a normal result even if the home page was a `404`, and a site that answered only with statuses we don't bill (a `5xx`, for example), or not at all, gives an empty list that costs 0. map `engine` is `http` or `cache`, and its resolved `proxy` is `basic` or `advanced` (never `auto`).

every link is `{ url, type, lastmod }`: `type` is `page`, `sitemap` or `sitemap_index` (a sitemap file the map found to be an index, one that lists other sitemap files). read either kind of sitemap file with `sitemap_url` in another call (a file on another site only when the site's robots.txt names its host); `lastmod` is the sitemap's date in utc, or `null` (always `null` for a home page link). there is no `source` field. each url comes back normalized, matching the url `scrape` reports. the most useful links come first, and the order is stable across pages.

**check `response_meta.truncation` before you treat the list as the whole site.** `limit` only trims this response — page for the rest. `max_results` is different: discovery *stops* there, so a big site comes back as exactly 5000 links with `response_capped: false`, which looks complete and isn't. the honest signal is `discovery_capped: true` plus `discovery_cap_reason`:

- `"max_results"` — **call `map` again with a higher `max_results`**; this is the reason a retry is guaranteed to help.
- `"depth"` — there are sitemap files below the `depth` you asked for. not a fault: they are in `unread_sitemaps`; read each with `sitemap_url`, or ask with a higher `depth`.
- `"unread_files"` — some sitemap files couldn't be read whole this time (a `429`/`5xx`, a file that is not a readable sitemap, a download that broke off: its links before the break come back). often transient: **a retry may return more**, so a retry soon is worth it. if it keeps happening, the site is publishing something we can't read and the list won't grow.
- `"time"` · `"file_budget"` · `"file_size"` — the site is too big or slow for one pass, or a file was too large; a bigger `max_results` changes nothing. read the files in `unread_sitemaps` with `sitemap_url` (no call reads a file that says it is over the size limit), or accept a partial list.
- `null` — nothing capped discovery; the list is complete.

`sitemaps_skipped` counts sitemap files skipped or read only in part, and `unread_sitemaps` lists the ones this call didn't read whole. a retry with a bigger `max_results` re-runs discovery and is billed as a fresh map: the smaller cached one is not reused.

**sitemaps one at a time (needs `@crawlbrulee/mcp` `1.5.0` or newer for `sitemap_url`, `depth`, `entries`, `modified_since` and `max_results`).**

- **list a site's sitemap files:** `{ "url": …, "depth": 1, "entries": "sitemaps" }` returns the top files and every file they list, in one call. a top file that is an index comes back as `sitemap_index`. a listed file shows as `sitemap` until a map reads it, even when it is an index itself. the listed files are also in `unread_sitemaps`, with `discovery_cap_reason: "depth"`: expected, since `depth: 1` doesn't read them. to go deeper, read a listed file with `sitemap_url`, or ask with a higher `depth`.
- **read one file:** `{ "url": …, "sitemap_url": <file> }`. no home page links are added.
- **a sitemap index returns no pages** at a low `depth` with the default `entries: "pages"`: it holds only sitemap files. an empty `links` with reason `"depth"` is the sign. ask with `entries: "sitemaps"` or a higher `depth`.
- **what changed since a date:** add `modified_since`. entries with no `lastmod` (and every home page link) are left out. every sitemap file is read whatever its own date, and each entry is judged by its own `lastmod`: with `entries: "sitemaps"` a file comes back by its own date, so ask with `entries: "pages"` to find the pages that changed. it never uses the cache, so every call and every `page` is billed as a fresh map.
- **a very large or deep site:** list the sitemap files as above, read each link of type `sitemap`, plus each `sitemap_index` link that is also in `unread_sitemaps` (an index this map read only in part), with `sitemap_url` and `max_results: 100000`: the files of an index read whole are already in your list. add the `unread_sitemaps` of those later calls to your list, and read them too. when `unread_sitemaps` is full (1000), ask the same with `entries: "sitemaps"` to get every sitemap file as links.
- if the site answers `429` on the file in `sitemap_url`, its robots.txt or a top sitemap file, the call errors with `too_many_requests` (not billed): wait, then try again.

see **crawlbrulee-map** for every field and the full flow.

## errors

a failed tool call returns an mcp error result (`isError: true`) with text in a stable format:

```
[<errorName>] <message> (HTTP <status>)
```

branch on the code. the set is the api's own error names (see **crawlbrulee-api** for the full table and what to do about each), plus three the mcp adds itself:

| code | meaning |
| --- | --- |
| `missing_api_key` | `CRAWLBRULEE_API_KEY` isn't set in the mcp host's environment. your user needs to get a key and put it in place themselves |
| `crawlbrulee_error` | an api error without a typed name |
| `internal_error` | a bug in this mcp — please open an issue |

the ones worth handling: `zero_data_retention_not_enabled` (HTTP 403 — the organization doesn't have zero data retention; not billed, don't retry, send the request without the flag or point the user to sales@crawlbrulee.com), `too_many_requests` (back off), `usage_allocation_error` (out of credits or concurrency — show the user `usage`; on `concurrency_limit`, retry once a request finishes, or call `scrape` or `map` with `priority: "high"`), `antibot_blocked` (the target's bot protection blocked the request — don't retry automatically), `too_many_redirects` (the target redirected in a loop — same, don't retry automatically), `page_too_large` (the page's html was too large to process — terminal, never retry it), `target_unreachable` (HTTP 502 — we could not reach the site at all, and it isn't billed; retry once after a pause, then check the url with the user), `request_timeout` (safe to retry), `queue_full` (HTTP 429 on `scrape_async` — the account already has as many jobs waiting to start as it may hold, and from mcp `2.1.0` the text gives the limit; nothing was created or billed; not a rate limit, so retrying at once won't help: wait for some jobs to start, then submit again), `service_unavailable` (a 503 from our side — back off and retry; the key is fine, don't prompt the user for a new one).

from mcp `1.1.0`, a `target_unreachable` error adds a short next step after the message; the `[target_unreachable]` prefix is the same, so branch on that. a `404` page is not in this list — it is a normal result with `page_status_code: 404`.

## when to prefer mcp

- the work happens **inside an agent session** and you want the model to decide when to scrape or map.
- you don't want to maintain client code — the tool schemas describe every parameter inline.

scripting in a shell instead? use **crawlbrulee-cli**. writing app code? use **crawlbrulee-sdk-js** or **crawlbrulee-sdk-python**.

## see also

- the hosted server, with a browser sign-in: **crawlbrulee-mcp**
- what the api does: **crawlbrulee-api**, **crawlbrulee-scrape**, **crawlbrulee-screenshots**, **crawlbrulee-scrape-async**, **crawlbrulee-map**
- the library underneath: **crawlbrulee-sdk-js**
- docs: <https://crawlbrulee.com/docs/mcp>
