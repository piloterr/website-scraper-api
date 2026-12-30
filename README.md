<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=website-scraper-api"><img src="images/banner.png" alt="Website Scraping API by Piloterr – scrape Website Scraping data as JSON" width="100%"></a>
</p>

# Website Scraping API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Website Scraping API** lets you extract public data from Website Scraping as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Website Antibot API** — Detect which anti-bot protection guards a website before you scrape it: vendor, confidence level and matching clues from one URL or domain.
- **Website Crawler API** — Fetch the HTML of a public page over fast HTTP, without JavaScript, from its URL.
- **Website Email Phone Extractor API** — Extract emails, phone numbers, contact pages and social profile links from a web page URL, to enrich company records and prospect lists.
- **Website Rendering API** — Load a URL in a headless browser and get the HTML after JavaScript has run, for scraping single page apps and dynamic pages.
- **Website Screenshot API** — Screenshot API that captures any webpage URL as a PNG, JPEG, WebP or PDF file, for previews, QA checks, reporting, monitoring and archiving.
- **Website Technology API** — Detect the CMS, frameworks, analytics, CDN and security tools behind a website from its URL, for competitive analysis and lead qualification.
- **Website WebUnlocker API** — Fetch the HTML of an allowlisted website protected by anti-bot systems from its URL, for scraping product pages, listings and prices.

Use it to render, unlock, crawl or enrich any website or domain without running your own scraping infrastructure.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Website Antibot API](#website-antibot-api) | `/v2/website/antibot` | 100 | Detect which anti-bot protection guards a website before you scrape it |
| [Website Crawler API](#website-crawler-api) | `/v2/website/crawler` | 100 | Fetch the HTML of a public page over fast HTTP, without JavaScript, from its URL. The first choice for static or server-rendered sites. |
| [Website Email Phone Extractor API](#website-email-phone-extractor-api) | `/v2/website/email_phone_extractor` | 100 | Extract emails, phone numbers, contact pages and social profile links from a web page URL, to enrich company records and prospect lists. |
| [Website Rendering API](#website-rendering-api) | `/v2/website/rendering` | 200 | Load a URL in a headless browser and get the HTML after JavaScript has run, for scraping single page apps and dynamic pages. |
| [Website Screenshot API](#website-screenshot-api) | `/v2/website/screenshot` | 200 | Screenshot API that captures any webpage URL as a PNG, JPEG, WebP or PDF file, for previews, QA checks, reporting, monitoring and archiving. |
| [Website Technology API](#website-technology-api) | `/v2/website/technology` | 100 | Detect the CMS, frameworks, analytics, CDN and security tools behind a website from its URL, for competitive analysis and lead qualification. |
| [Website WebUnlocker API](#website-webunlocker-api) | `/v2/website/webunlocker` | 300 | Fetch the HTML of an allowlisted website protected by anti-bot systems from its URL, for scraping product pages, listings and prices. |

## Table of contents

- [How it works](#how-it-works)
- [Website Antibot API](#website-antibot-api)
- [Website Crawler API](#website-crawler-api)
- [Website Email Phone Extractor API](#website-email-phone-extractor-api)
- [Website Rendering API](#website-rendering-api)
- [Website Screenshot API](#website-screenshot-api)
- [Website Technology API](#website-technology-api)
- [Website WebUnlocker API](#website-webunlocker-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Website Antibot API

Detect which anti-bot protection guards a website before you scrape it: vendor, confidence level and matching clues from one URL or domain.

`GET https://api.piloterr.com/v2/website/antibot` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL or domain name to analyze for anti-bot protection. Without a scheme, https is assumed. |
| `timeout` | number | — | Seconds to wait for the site to answer. Defaults to 15. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/antibot",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.crunchbase.com/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteAntibot = {
  status?: number;
  vendor?: string;
  final_url?: string;
  confidence?: string;
  detections?: {
    vendor?: string;
    evidence?: string[];
    confidence?: string;
  }[];
  requested_url?: string;
};

const params = new URLSearchParams({
  "query": "https://www.crunchbase.com/",
});

const response = await fetch(`https://api.piloterr.com/v2/website/antibot?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteAntibot;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```



### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "status": 200,
  "vendor": "cloudflare",
  "final_url": "https://www.crunchbase.com/",
  "confidence": "high",
  "detections": [
    {
      "vendor": "cloudflare",
      "evidence": [
        "Header cf-ray: a7112eee7b6c2a25-CDG",
        "Header cf-cache-status: HIT"
      ],
      "confidence": "high"
    }
  ],
  "requested_url": "https://www.crunchbase.com/"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `status` | integer | HTTP status code answered by the target site, such as 200 or 403. |
| `vendor` | string | Strongest protection detected, or none when nothing matched. |
| `final_url` | string | URL reached after redirects. |
| `confidence` | string | Confidence of the main vendor: high, medium or low. Null when vendor is none. |
| `detections[]` | object[] | Every match, strongest first, each with vendor, confidence and evidence (the headers, cookies or page markers that matched). |
| `detections[].vendor` | string |  |
| `detections[].evidence` | string[] |  |
| `detections[].confidence` | string |  |
| `requested_url` | string | URL that was analyzed, with its scheme. |

## Website Crawler API

Fetch the HTML of a public page over fast HTTP, without JavaScript, from its URL. The first choice for static or server-rendered sites.

`GET | POST https://api.piloterr.com/v2/website/crawler` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A public website URL to fetch over plain HTTP, without JavaScript. Must include http:// or https://. |
| `allow_redirects` | boolean | — | Whether to follow HTTP redirects. Defaults to true. With false, a redirecting URL returns an error. |
| `return_page_source` | boolean | — | false (default) returns the HTML itself; true returns a JSON object with the HTML in the return field. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/crawler",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://example.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteCrawler = {
  return?: string;
};

const params = new URLSearchParams({
  "query": "https://example.com",
});

const response = await fetch(`https://api.piloterr.com/v2/website/crawler?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteCrawler;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/crawler
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://example.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
"<html><head></head><body><header>\n<title>http://info.cern.ch</title>\n</header>\n\n<h1>http://info.cern.ch - home of the first website</h1>\n…"
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `return` | string | HTML of the page, present when return_page_source is true. Otherwise the response body is the HTML itself. |

## Website Email Phone Extractor API

Extract emails, phone numbers, contact pages and social profile links from a web page URL, to enrich company records and prospect lists.

`GET | POST https://api.piloterr.com/v2/website/email_phone_extractor` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of the page to read, with http:// or https://. Only this page is read. |
| `country_code` | string | — | ISO 3166-1 alpha-2 country code of the site. Accepted, but it does not currently change the results. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/email_phone_extractor",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.hexa.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteEmailPhoneExtractor = {
  emails?: string[];
  contact_pages?: unknown[];
  phone_numbers?: unknown[];
  reddit_profiles?: unknown[];
  tiktok_profiles?: unknown[];
  twitter_profiles?: string[];
  youtube_channels?: unknown[];
  facebook_profiles?: unknown[];
  linkedin_profiles?: string[];
  snapchat_profiles?: unknown[];
  telegram_channels?: unknown[];
  instagram_profiles?: string[];
  pinterest_profiles?: unknown[];
  crunchbase_profiles?: unknown[];
};

const params = new URLSearchParams({
  "query": "https://www.hexa.com",
});

const response = await fetch(`https://api.piloterr.com/v2/website/email_phone_extractor?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteEmailPhoneExtractor;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/email_phone_extractor
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.hexa.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "emails": [
    "love@hexa.com"
  ],
  "contact_pages": [],
  "phone_numbers": [],
  "reddit_profiles": [],
  "tiktok_profiles": [],
  "twitter_profiles": [
    "https://x.com/joinhexa"
  ],
  "youtube_channels": [],
  "facebook_profiles": [],
  "linkedin_profiles": [
    "https://www.linkedin.com/company/joinhexa/"
  ],
  "snapchat_profiles": [],
  "telegram_channels": [],
  "instagram_profiles": [
    "https://www.instagram.com/joinhexa/"
  ],
  "pinterest_profiles": [],
  "crunchbase_profiles": []
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `emails` | string[] | Email addresses found in the links of the page. |
| `contact_pages` | any[] | URLs of contact pages linked from the page. |
| `phone_numbers` | any[] | Numbers from tel: links, each with number (digits only) and valid. |
| `reddit_profiles` | any[] | Reddit user links. |
| `tiktok_profiles` | any[] | TikTok links. |
| `twitter_profiles` | string[] | X (Twitter) links. |
| `youtube_channels` | any[] | YouTube channel links (youtube.com/channel/ addresses). |
| `facebook_profiles` | any[] | Facebook links. |
| `linkedin_profiles` | string[] | LinkedIn profile or company page links. |
| `snapchat_profiles` | any[] | Snapchat links. |
| `telegram_channels` | any[] | Telegram (t.me) links. |
| `instagram_profiles` | string[] | Instagram links. |
| `pinterest_profiles` | any[] | Pinterest links. |
| `crunchbase_profiles` | any[] | Crunchbase links. |

## Website Rendering API

Load a URL in a headless browser and get the HTML after JavaScript has run, for scraping single page apps and dynamic pages.

`GET | POST https://api.piloterr.com/v2/website/rendering` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of the page to render, with http or https. Example: ``` https://example.com ``` |
| `wait_in_seconds` | number | — | Extra wait in seconds after loading, from 0 to 30. Example: ``` 5 ``` |
| `wait_for` | string | — | CSS selector of an element to wait for. Example: ``` #loading-container ``` |
| `block_ads` | boolean | — | Ad blocking flag (default false). Example: ``` false ``` |
| `timeout` | number | — | Time limit of the render in seconds (default 30). Example: ``` 30 ``` |
| `return_page_source` | boolean | — | When true, return the HTML inside a JSON object in the result field instead of the raw HTML string. An error page is still reported as an error. Example: ``` true ``` |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/rendering",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://example.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteRendering = {
  result?: string;
};

const params = new URLSearchParams({
  "query": "https://example.com",
});

const response = await fetch(`https://api.piloterr.com/v2/website/rendering?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteRendering;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/rendering
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://example.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
"<!DOCTYPE html><html lang=\"en\"><head><title>Example Domain</title><meta name=\"viewport\" content=\"width=device-width, initial-scale=1\"><st…"
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `result` | string | Rendered HTML, only when return_page_source is true. By default the whole response body is the HTML string itself. |

## Website Screenshot API

Screenshot API that captures any webpage URL as a PNG, JPEG, WebP or PDF file, for previews, QA checks, reporting, monitoring and archiving.

`GET | POST https://api.piloterr.com/v2/website/screenshot` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | string | ✅ | The URL of the webpage to capture. Examples: ``` https://www.amazon.com/s?k=pokemon ``` |
| `format` | string (`jpeg`, `jpg`, `pdf`, `png`, `webp`) | — | The output format of the screenshot: webp, jpeg, jpg, png or pdf. Example: ``` png ``` |
| `device` | string (`galaxy_fold4`, `galaxy_s23`, `galaxy_s23_ultra`, `galaxy_s8`, `huawei_mate_50_pro`, `huawei_p60_pro`) | — | The device type to emulate, picked from the list of iPhone, iPad, Galaxy, Pixel, Redmi and Huawei models. Example: ``` iphone_14_pro ``` |
| `full_page` | boolean | — | Capture the entire page instead of just the visible viewport. |
| `full_page_scroll` | boolean | — | Scroll the page to fully load lazy-loaded elements before capturing a full-page screenshot. |
| `full_page_scroll_duration` | number | — | Time in milliseconds for scrolling before capturing the full page. Example: ``` 400 ``` |
| `viewport_width` | number | — | The width of the browser viewport in pixels. Example: ``` 1280 ``` |
| `viewport_height` | number | — | The height of the browser viewport in pixels. Example: ``` 1024 ``` |
| `scale_factor` | number | — | The scale factor for high-resolution screenshots. Example: ``` 2 ``` |
| `image_quality` | string | — | Custom quality for jpeg and webp output. Example: ``` 80 ``` |
| `selector` | string | — | CSS selector of one element to capture instead of the full viewport. Example: ``` .product-card ``` |
| `cache` | boolean | — | Serve the stored capture again while it lives, instead of taking a new screenshot at every call. false by default; the lifetime is set with cache_ttl. |
| `cache_ttl` | number | — | Custom cache lifetime in seconds, from 3600 to 2592000. Example: ``` 86400 ``` |
| `remove_selectors` | string | — | Comma-separated CSS selectors of elements to hide before capturing. Example: ``` .element-1, .element-2 ``` |
| `remove_cookie_banners` | boolean | — | Automatically remove cookie banners before capturing. |
| `remove_ads` | boolean | — | Automatically remove ads before capturing. |
| `block_resources` | string (`document`, `eventsource`, `fetch`, `font`, `image`, `manifest`) | — | Comma-separated resource types to block, to load pages faster: document, stylesheet, image, media, font, script, texttrack, xhr, fetch, eventsource, websocket, manifest or other. Example: ``` image,stylesheet,font ``` |
| `block_urls` | string | — | Comma-separated URL patterns or domains to block. Example: ``` analytics,tracking,advertisement ``` |
| `delay` | number | — | Delay in seconds before capturing, from 0 to 10. Example: ``` 3 ``` |
| `wait_until` | array (`domcontentloaded`, `load`, `networkidle0`, `networkidle2`) | — | Page event to wait for before capturing: networkidle2, load, domcontentloaded or networkidle0. Example: ``` networkidle2 ``` |
| `wait_for_selector` | string | — | Wait for this element to appear before capturing. Example: ``` .my-element ``` |
| `proxy` | string | — | Proxy to route the request through (HTTP, HTTPS or SOCKS5). Format: ``` http://username:password@proxy.com:PORT ``` |
| `s3_secret_key` | string | — | Secret access key of the S3-compatible storage that receives the captured file. Pair it with the other s3_* fields; leave them all empty to get the file in the response body. |
| `s3_access_key_id` | string | — | Access key ID of the S3-compatible storage that receives the captured file. Pair it with the other s3_* fields; leave them all empty to get the file in the response body. |
| `s3_bucket` | string | — | The S3 bucket where the screenshot is uploaded. Example: ``` my-screenshots ``` |
| `s3_object_key` | string | — | The filename of the S3 object (auto-generated if not provided). Example: ``` home-page.png ``` |
| `s3_region` | string | — | AWS S3 region for storage. Example: ``` eu-west-1 ``` |
| `storage_endpoint` | string | — | Leave empty for AWS S3. Set it only for an S3-compatible storage service, such as Cloudflare R2. Example: ``` https://ACCOUNT_ID.r2.cloudflarestorage.com ``` |
| `s3_url` | boolean | — | Use S3 storage for screenshots. The S3 URL is returned in the response. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/screenshot",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "url": "https://www.amazon.com/s?k=pokemon",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteScreenshot = {
  body?: string;
};

const params = new URLSearchParams({
  "url": "https://www.amazon.com/s?k=pokemon",
});

const response = await fetch(`https://api.piloterr.com/v2/website/screenshot?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteScreenshot;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/screenshot
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"url": "https://www.amazon.com/s?k=pokemon"}
```
</details>

### Output example

Response shape with placeholder values — field names follow the API reference.

```json
{
  "body": "example"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `body` | string | The response body is the captured file itself (PNG, JPEG, WebP or PDF), with the matching content type. It is not JSON. |

## Website Technology API

Detect the CMS, frameworks, analytics, CDN and security tools behind a website from its URL, for competitive analysis and lead qualification.

`GET | POST https://api.piloterr.com/v2/website/technology` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Website URL to analyze, including the http or https protocol. Example: ``` https://github.com ``` |
| `mode` | string | — | Level of detail: expert (default) returns confidence scores, versions, CPE identifiers, categories and descriptions; simple returns the CMS, URL statuses and technology names. Example: ``` simple ``` |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/technology",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://github.com",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteTechnology = {
  cms?: string;
  urls?: {
    "https://piloterr.com/"?: {
      status?: number;
    };
    "https://www.piloterr.com/"?: {
      status?: number;
    };
  };
  technologies?: string[];
};

const params = new URLSearchParams({
  "query": "https://github.com",
});

const response = await fetch(`https://api.piloterr.com/v2/website/technology?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteTechnology;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/technology
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://github.com"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "cms": "Webflow",
  "urls": {
    "https://piloterr.com/": {
      "status": 301
    },
    "https://www.piloterr.com/": {
      "status": 200
    }
  },
  "technologies": [
    "Webflow",
    "jsDelivr"
  ]
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `cms` | string | Detected content management system, returned in simple mode only. |
| `urls` | object | URLs visited during the analysis, each with its HTTP status code. |
| `urls.https://piloterr.com/` | object |  |
| `urls.https://www.piloterr.com/` | object |  |
| `technologies` | string[] | Detected technologies: objects with name, slug, description, confidence, version, website, icon, cpe, rootPath and categories in expert mode, or plain names in  |

## Website WebUnlocker API

Fetch the HTML of an allowlisted website protected by anti-bot systems from its URL, for scraping product pages, listings and prices.

`GET | POST https://api.piloterr.com/v2/website/webunlocker` · **300 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full URL of the page to fetch, on an allowlisted domain. Example: ``` https://www.norauto.fr/t/pneu/w-185-h-55-r-14/ete-s/80-l-h-q.html ``` |
| `allow_redirects` | boolean | — | Follow redirects (default true). When false, a redirect is reported as an error. Example: ``` true ``` |
| `return_page_source` | boolean | — | When true, return the HTML inside a JSON object in the return field instead of the raw HTML string. Example: ``` true ``` |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/website/webunlocker",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.norauto.fr/t/pneu/w-185-h-55-r-14/ete-s/80-l-h-q.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type WebsiteWebunlocker = {
  return?: string;
};

const params = new URLSearchParams({
  "query": "https://www.norauto.fr/t/pneu/w-185-h-55-r-14/ete-s/80-l-h-q.html",
});

const response = await fetch(`https://api.piloterr.com/v2/website/webunlocker?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as WebsiteWebunlocker;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/website/webunlocker
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.norauto.fr/t/pneu/w-185-h-55-r-14/ete-s/80-l-h-q.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
"<!DOCTYPE html><html lang=\"fr\"><head><meta charset=\"UTF-8\"><title>Pneus été 185/55 R14 | Norauto</title><meta name=\"viewport\" content=\"wi…"
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `return` | string | HTML of the page, only when return_page_source is true. By default the whole response body is the HTML string itself. |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Website Antibot | Website Crawler | Website Email Phone Extractor | Website Rendering | Website Screenshot | Website Technology | Website WebUnlocker |
|---|---|---|---|---|---|---|---|
| cURL (Bash) | [`antibot`](examples/curl/antibot.sh) | [`crawler`](examples/curl/crawler.sh) | [`email-phone-extractor`](examples/curl/email_phone_extractor.sh) | [`rendering`](examples/curl/rendering.sh) | [`screenshot`](examples/curl/screenshot.sh) | [`technology`](examples/curl/technology.sh) | [`webunlocker`](examples/curl/webunlocker.sh) |
| PHP | [`antibot`](examples/php/antibot.php) | [`crawler`](examples/php/crawler.php) | [`email-phone-extractor`](examples/php/email_phone_extractor.php) | [`rendering`](examples/php/rendering.php) | [`screenshot`](examples/php/screenshot.php) | [`technology`](examples/php/technology.php) | [`webunlocker`](examples/php/webunlocker.php) |
| C# | [`antibot`](examples/csharp/Antibot.cs) | [`crawler`](examples/csharp/Crawler.cs) | [`email-phone-extractor`](examples/csharp/EmailPhoneExtractor.cs) | [`rendering`](examples/csharp/Rendering.cs) | [`screenshot`](examples/csharp/Screenshot.cs) | [`technology`](examples/csharp/Technology.cs) | [`webunlocker`](examples/csharp/Webunlocker.cs) |
| Go | [`antibot`](examples/go/antibot.go) | [`crawler`](examples/go/crawler.go) | [`email-phone-extractor`](examples/go/email_phone_extractor.go) | [`rendering`](examples/go/rendering.go) | [`screenshot`](examples/go/screenshot.go) | [`technology`](examples/go/technology.go) | [`webunlocker`](examples/go/webunlocker.go) |
| Java | [`antibot`](examples/java/AntibotExample.java) | [`crawler`](examples/java/CrawlerExample.java) | [`email-phone-extractor`](examples/java/EmailPhoneExtractorExample.java) | [`rendering`](examples/java/RenderingExample.java) | [`screenshot`](examples/java/ScreenshotExample.java) | [`technology`](examples/java/TechnologyExample.java) | [`webunlocker`](examples/java/WebunlockerExample.java) |
| Ruby | [`antibot`](examples/ruby/antibot.rb) | [`crawler`](examples/ruby/crawler.rb) | [`email-phone-extractor`](examples/ruby/email_phone_extractor.rb) | [`rendering`](examples/ruby/rendering.rb) | [`screenshot`](examples/ruby/screenshot.rb) | [`technology`](examples/ruby/technology.rb) | [`webunlocker`](examples/ruby/webunlocker.rb) |
| Node.js | [`antibot`](examples/nodejs/antibot.mjs) | [`crawler`](examples/nodejs/crawler.mjs) | [`email-phone-extractor`](examples/nodejs/email_phone_extractor.mjs) | [`rendering`](examples/nodejs/rendering.mjs) | [`screenshot`](examples/nodejs/screenshot.mjs) | [`technology`](examples/nodejs/technology.mjs) | [`webunlocker`](examples/nodejs/webunlocker.mjs) |

## Practical use cases

- **Scraping any website** — Render JavaScript and unlock protected pages through one API.
- **Data enrichment** — Enrich domains, emails and companies in your pipelines.
- **Security & compliance** — Check domains against blocklists and threat sources.
- **Lead qualification** — Verify contacts and detect website technologies.
- **Automation** — Plug results into ETL, no-code tools and AI agents.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Website Scraping plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Website Scraping?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/website/antibot` **100**, `/v2/website/crawler` **100**, `/v2/website/email_phone_extractor` **100**, `/v2/website/rendering` **200**, `/v2/website/screenshot` **200**, `/v2/website/technology` **100**, `/v2/website/webunlocker` **300**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api) for plans.

### What data does the Website Scraping API return?

Each endpoint returns structured JSON: **Website Antibot** — `status`, `vendor`, `final_url`, `confidence`, `detections[]`, `detections[].vendor`; **Website Crawler** — `return`; **Website Email Phone Extractor** — `emails`, `contact_pages`, `phone_numbers`, `reddit_profiles`, `tiktok_profiles`, `twitter_profiles`; **Website Rendering** — `result`.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Domain Intelligence API](https://github.com/piloterr/domain-lookup-api)
- [Email Finder & Verifier API](https://github.com/piloterr/email-finder-api)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=website-scraper-api).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=website-scraper-api">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=website-scraper-api">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Website Scraping is a trademark of its respective owner. This repository is not affiliated with or endorsed by Website Scraping. Examples are released under the MIT license.</sub>
