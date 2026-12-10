---
name: crawlbrulee-sdk-python
description: use when calling crawlbrulee from Python code, sync or async — the `crawlbrulee` PyPI package. covers the Crawlbrulee and AsyncCrawlbrulee clients, every method, background jobs with wait_for_scrape, webhook signature verification, and the typed error classes.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# 🍮 crawlbrulee python sdk

the `crawlbrulee` package is the official Python client. fully typed (ships `py.typed`), sync **and** async clients, one runtime dependency (`httpx`), Python 3.12+.

this skill is the client surface. for what the api actually does — extract formats, proxy tiers, caching, errors — read **crawlbrulee-api** and the capability skills.

## install & construct

```bash
pip install crawlbrulee   # or: uv add crawlbrulee
```

```python
from crawlbrulee import Crawlbrulee, ScrapeExtract

client = Crawlbrulee(api_key="cwbl_…")
# or read CRAWLBRULEE_API_KEY from the environment:
client = Crawlbrulee.from_env()

page = client.scrape(url="https://example.com", extract=ScrapeExtract(markdown=True, links=True))
print(page.markdown)
print(page.metadata.title if page.metadata else None)
```

| option | default | notes |
| --- | --- | --- |
| `api_key` | — | sent as `Authorization: Bearer …`; required, or use `from_env()` |
| `base_url` | `https://api.crawlbrulee.com` | override the target host; trailing slashes stripped |
| `timeout` | `None` (**no timeout**) | per-request, in **seconds**; a per-call `timeout=` overrides it |

`from_env(**overrides)` reads the key from `CRAWLBRULEE_API_KEY` and forwards any other option through. it raises if the variable is unset or blank.

**the default is no timeout**, so a slow page can hang a request indefinitely. pass `timeout=` if you need a ceiling.

both clients are context managers and expose `close()` / `aclose()` to release the connection pool:

```python
with Crawlbrulee.from_env() as client:
    page = client.scrape(url="https://example.com")
```

## async client

`AsyncCrawlbrulee` mirrors the sync client method for method:

```python
import asyncio
from crawlbrulee import AsyncCrawlbrulee

async def main() -> None:
    async with AsyncCrawlbrulee.from_env() as client:
        page = await client.scrape(url="https://example.com", extract={"markdown": True})
        print(page.markdown)

asyncio.run(main())
```

## request inputs

top-level fields are keyword arguments. nested structures are typed dataclasses (importable from `crawlbrulee`) — or plain `dict`s, your choice:

```python
from crawlbrulee import ScrapeCleanup, ScrapeExtract, ScreenshotRequest

client.scrape(
    url="https://news.example.com/article-1",
    extract=ScrapeExtract(
        markdown=True,
        links=True,
        screenshot=ScreenshotRequest(type="full_page", device_mode="desktop"),
    ),
    require_js=True,
    proxy="advanced",
    cleanup=ScrapeCleanup(ads_and_popups=True, exclude_selectors=["nav", "footer"]),
    cache={"max_age": 3600},      # dataclass or dict
    location={"country": "US"},
    zero_data_retention=False,    # True keeps the result out of the shared cache — see below
)
```

`None`-valued options are dropped from the request entirely, so the server's defaults apply — passing `proxy=None` is the same as not passing `proxy`. a bare `scrape` returns markdown + metadata; **cleaned html is opt-in**.

**sharing options between calls.** `ScrapeOptions`, `ScrapeAsyncOptions` and `MapOptions` are the types of the keyword arguments of `scrape`, `scrape_async` and `map` (needs `crawlbrulee` `1.8.0` or newer). keep the options you reuse in a dict:

```python
from crawlbrulee import ScrapeOptions

shared: ScrapeOptions = {"require_js": True, "location": {"country": "US"}}

client.scrape("https://example.com", **shared)
client.scrape("https://example.com/about", **shared)
```

## methods

each returns a typed dataclass and accepts a per-call `timeout=` in seconds.

| method | description |
| --- | --- |
| `scrape(url, **opts)` | scrape a url, block until done |
| `scrape_async(url, **opts)` | submit a background job → `{ job_id }` |
| `get_scrape_status(job_id)` | `pending` · `running` · `done` · `failed` |
| `get_scrape_result(job_id)` | result of a completed job (raises if not finished) |
| `wait_for_scrape(job_id, interval=2.0, timeout=300.0)` | poll until terminal, then return the result |
| `fetch_scrape_result_from_webhook(webhook)` | the result for a verified webhook body |
| `map(url, **opts)` | enumerate a site's urls |
| `usage()` | credits, quota, concurrency, reset |
| `whoami()` | org + token identity |

```python
job = client.scrape_async(url="https://example.com")
page = client.wait_for_scrape(job.job_id, interval=2.0, timeout=300.0)
```

`wait_for_scrape`'s `timeout` is the **overall wait budget**, not an http timeout (`timeout=0` waits forever). it raises `CrawlbruleeError` with `error_name="job_failed"` if the job fails, or `"request_timeout"` if the budget runs out. a job whose page was a `404` doesn't fail — it returns, and the result carries `page_status_code`.

pass `webhook=` to `scrape_async` to be called instead of polling — see **crawlbrulee-scrape-async**.

### reading the response

```python
page = client.scrape(url="https://example.com")

if page.page_status_code is not None and page.page_status_code >= 400:
    print("the site answered", page.page_status_code)   # a 404 page is data, not an error

if page.response_meta:
    usage = page.response_meta.usage
    print(usage.total_credit_cost, usage.engine, usage.proxy, usage.screenshot_slicing_credit_cost)

if page.screenshot:
    print(page.screenshot.url)
```

**a page the site served never raises, whatever its status.** a `404`, `410` or `503` page returns like any page, with the site's status in `page.page_status_code`. check it before you use the content — the markdown of a `404` page is the site's "not found" text. it is `None` when the response came from before the field existed; then the page was served normally.

two more shapes to guard for: **`page.response_meta` is `Optional`** on a scrape (unlike `MapResponse.response_meta`, which is always there), and **`page.screenshot` is `Optional`** — when you requested other outputs too, a capture that couldn't be made leaves it `None` while the rest of the payload still arrives. a screenshot-only request that can't deliver raises instead (`error_name="unsupported_screenshot_output"` when the content type can't be screenshotted). a pdf you asked for is `Optional` the same way, and a pdf-only request that can't deliver raises the same error class, with `error_name="unsupported_pdf_output"`.

`page.response_meta.usage` has `total_credit_cost` (what the call cost) and its parts, with the parts adding up to it (formula below), plus `engine` and `proxy`. use `engine == "cache"` to identify a cache hit. `total_credit_cost` and `screenshot_slicing_credit_cost` are always set. `engine_credit_cost`, `proxy_multiplier` and `zero_data_retention_credit_cost` are `None` when the response doesn't send them; the formula is `total_credit_cost == engine_credit_cost * proxy_multiplier + screenshot_slicing_credit_cost + zero_data_retention_credit_cost`.

`map()` returns `MapUsage` under `response_meta.usage`: `total_credit_cost`,
`engine_credit_cost`, `proxy_multiplier`, `zero_data_retention_credit_cost`, `engine`, `proxy`.
map `engine` is `http` or `cache`; its resolved `proxy` is `basic` or `advanced`, never
`auto`. map usage has nothing for screenshots, and a map has no `page_status_code`.

`page_status_code`, the `*_credit_cost` fields, `proxy_multiplier` and `TargetUnreachableError`
need `crawlbrulee` `1.1.0` or newer. on an older release, upgrade to see the page's status.

**picking values with `elements`.** when you need a few values (prices, titles, links, a table's rows), name them by css selector in `extract`'s `elements` and read `page.elements` — clean json instead of the whole page, and no extra credits. the names are the api's own snake_case keys (needs `crawlbrulee` `1.3.0` or newer):

```python
page = client.scrape(
    url="https://shop.example.com/books/",
    extract=ScrapeExtract(
        markdown=False,
        metadata=False,
        elements={
            "heading": "h1",
            "books": {
                "selector": "article.book",
                "all": True,
                "fields": {
                    "title": {"selector": "h3 a", "output": "attribute", "attribute": "title"},
                    "price": ".price",
                },
            },
        },
    ),
)
books = page.elements["books"] if page.elements is not None else []
if isinstance(books, list):   # `all: True` gives a list
    for book in books[:2]:
        print(book)           # {'title': 'The Night Garden', 'price': '€18.90'}
```

`page.elements` is `None` when you didn't ask for it. `fields` are read inside each match (`:scope` reads the match itself), so each product's values stay together. a name with no match is `None` (`[]` for a list). an invalid selector raises `ValidationError`; `elements_truncated` in `page.warnings` means a value hit a limit; a json, plain-text, xml or markdown page lists `elements` in `page.unsupported_fields`. it works the same on `scrape_async`. see **crawlbrulee-scrape** and [targeted extraction](https://crawlbrulee.com/docs/scrape/targeted-extraction).

**actions: click, scroll, wait and fill in forms first.** `actions` is a list of things to do on the page, in order, before we read it (needs `crawlbrulee` `1.8.0` or newer). it works on `scrape` and `scrape_async`, sync and async clients alike:

```python
from crawlbrulee import ScrapeClickAction, ScrapeTypeAction, ScrapeWaitForAction

page = client.scrape(
    url="https://shop.example.com/books/",
    actions=[
        ScrapeClickAction(selector="button.close-newsletter", optional=True),
        ScrapeTypeAction(selector="input[name=q]", text="night garden"),
        ScrapeClickAction(selector="form.search button"),
        ScrapeWaitForAction(selector="article.book"),
    ],
)

if "actions_incomplete" in (page.warnings or []):
    for action in page.actions or []:
        print(action.type, action.status)   # click skipped, type failed, …
```

| action | class |
| --- | --- |
| `wait` | `ScrapeWaitAction(ms=…)` |
| `scroll` | `ScrapeScrollByAction(pixels=…)` or `ScrapeScrollToAction(to=…)` |
| `wait_for` | `ScrapeWaitForAction(selector=…)` |
| `hover` | `ScrapeHoverElementAction(selector=…)` or `ScrapeHoverPointAction(x=…, y=…)` |
| `click` | `ScrapeClickAction(selector=…)` |
| `type` | `ScrapeTypeAction(selector=…, text=…)` |
| `select` | `ScrapeSelectByValueAction(selector=…, value=…)` or `ScrapeSelectByLabelAction(selector=…, label=…)` |

a plain dict works in place of any of them: `{"type": "click", "selector": "form.search button"}`. to build the list first, annotate it as `ScrapeActions`.

**a failed action doesn't raise.** the list stops there, and you get the page as it was then, with the `actions_incomplete` warning. `page.actions` has the `type` and `status` of each action: `ok`, `failed`, `skipped` (it failed, but it was `optional`) or `not_run`. we may retry a scrape, and then the actions run again from the start, so never use them for anything that must happen only once, such as an order. the limits and the cost are in **crawlbrulee-scrape** and [actions](https://crawlbrulee.com/docs/scrape/actions).

**your own headers and cookies: `headers` and `cookies`.** send your own http headers and cookies with the scrape (needs `crawlbrulee` `1.4.0` or newer). read the secrets from the environment, not from source:

```python
import os

page = client.scrape(
    url="https://app.example.com/orders",
    extract=ScrapeExtract(markdown=True),
    headers={"Authorization": f"Bearer {os.environ['APP_TOKEN']}"},
    cookies=[{"name": "session_id", "value": os.environ["APP_SESSION"]}],
)
```

`headers` is a name → value dict, `cookies` a list of dicts with `name` and `value`. both work on `scrape` and `scrape_async`, sync and async clients alike, not on `map`. headers go only to the origin of `url` (or its https version, for an http url), cookies only to its host; the request skips the cache and is billed as a normal fresh scrape. a header you can't set, or values over the limits, raises `ValidationError` (the message names the header). your own `User-Agent` adds `custom_user_agent` to `page.warnings`. see **crawlbrulee-scrape** and [headers and cookies](https://crawlbrulee.com/docs/scrape/custom-headers-and-cookies).

**a pdf, dark mode, and sitemaps one at a time** (needs `crawlbrulee` `1.5.0` or newer). they are the api's own fields:

- `extract.pdf` on `scrape` and `scrape_async` saves the page as a pdf (every option has a default; `layout`, `paper`, `landscape`, `media` in **crawlbrulee-scrape**). the result's `pdf` has a signed `url` that expires 24 hours after the scrape, and `bytes`: download the file, don't keep the link. it costs what a screenshot costs.
- `extract.screenshot.color_scheme="dark"` asks the site for its dark theme (see **crawlbrulee-screenshots**). no extra credits.
- `map` takes `sitemap_url=`, `depth=`, `entries=`, `modified_since=` and `max_results=`: list a site's sitemap files, read one at a time, or get only what changed since a date. every link has `url`, `type` (`"page"`, `"sitemap"` or `"sitemap_index"`) and `lastmod` (a utc date string or `None`), and `response_meta.truncation.unread_sitemaps` lists the files to read in further calls. see **crawlbrulee-map** for the levels and the several-calls flow.

**zero data retention.** `zero_data_retention=True` is accepted on `scrape`, `scrape_async` and `map`, sync and async clients alike; it keeps the result out of the shared cache (anything stored to deliver it is kept for 24 hours, then deleted) and adds 1 credit. it must be enabled for your organization, otherwise the call raises `ZeroDataRetentionNotEnabledError` (needs `crawlbrulee` `1.2.0` or newer). see [zero data retention](https://crawlbrulee.com/docs/zero-data-retention).

## webhooks

```python
from crawlbrulee import verify_webhook_signature

result = verify_webhook_signature(
    payload=raw,               # the RAW bytes you received — not re-serialized json
    headers=request.headers,   # case-insensitive lookup
    secret=WEBHOOK_SECRET,
    tolerance_seconds=300,     # optional replay window; 0 disables the check
)

if not result.verified:
    return Response(status_code=400)   # result.reason says why
print(result.signed_with)              # "primary" | "rotated"
```

all parameters are keyword-only. it's pure crypto — no network, no extra dependency — and **returns a result instead of raising**, because a forged or replayed delivery is normal control flow. `reason` is one of `missing_signature`, `malformed_signature`, `timestamp_out_of_tolerance`, `signature_mismatch`.

then fetch the page — it accepts the decoded `dict` or a `ScrapeCompleteWebhook`:

```python
page = client.fetch_scrape_result_from_webhook(webhook)
```

it returns the result for a `success` job and raises for `failed` or `cancelled` ones. always verify **before** parsing or trusting the body. in FastAPI the raw body is `await request.body()`; in Flask it's `request.get_data()`. see **crawlbrulee-scrape-async**.

## errors

every failure subclasses `CrawlbruleeError`, which carries `status`, `error_name`, and `message`:

| class | when |
| --- | --- |
| `AuthenticationError` | 401 / 403 — missing, invalid, or unauthorized key |
| `AntibotBlockedError` | 403 `antibot_blocked` — the target site's bot protection blocked us; not a key problem, don't retry blindly |
| `TooManyRedirectsError` | 422 `too_many_redirects` — the target site redirected in a loop; not a bad request, don't retry blindly |
| `PageTooLargeError` | 422 `page_too_large` — the page's html was too large to process; terminal, don't retry it |
| `TargetUnreachableError` | 502 `target_unreachable` — we could not reach the site at all; not billed, retrying later may help (from `1.1.0`; older releases raise a plain `CrawlbruleeError` with this `error_name`) |
| `ZeroDataRetentionNotEnabledError` | 403 `zero_data_retention_not_enabled` — `zero_data_retention=True` is not enabled for your organization; not billed (from `1.2.0`; older releases raise a plain `CrawlbruleeError` with this `error_name`) |
| `RateLimitError` | 429 — exposes `retry_after_ms`, `limited_by` |
| `UsageAllocationError` | credit or concurrency cap — exposes `reason`, `usage` |
| `ValidationError` | bad request (`invalid_url`, `url_too_long`, `blocked_url`, …) |
| `NotFoundError` | 404 (e.g. an unknown job id, or one submitted more than 24 hours ago) |
| `ServiceUnavailableError` | 503 — we're briefly unavailable; retryable, and never a reason to rotate the key |
| `TransportError` | network failure, timeout, non-json response |
| `CrawlbruleeError` | base class for anything else |

```python
import time
from crawlbrulee import Crawlbrulee, RateLimitError, UsageAllocationError

client = Crawlbrulee.from_env()
try:
    client.scrape(url="https://example.com")
except RateLimitError as err:
    time.sleep((err.retry_after_ms or 1000) / 1000)  # retry
except UsageAllocationError as err:
    print("plan limit hit:", err.reason, err.usage)
```

for exhaustive branching switch on `err.error_name`; `is_crawlbrulee_error(err)` is the type guard. the full error table is in **crawlbrulee-api**.

a `404` page is **not** an error, so no class above catches it — check `page.page_status_code` on the result instead.

## see also

- what the api does: **crawlbrulee-api**, **crawlbrulee-scrape**, **crawlbrulee-screenshots**, **crawlbrulee-scrape-async**, **crawlbrulee-map**
- the js/ts equivalent: **crawlbrulee-sdk-js**
- docs: <https://crawlbrulee.com/docs/sdks/python>
