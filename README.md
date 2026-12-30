<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eneba-scraper"><img src="images/banner.png" alt="Eneba Scraper API by Piloterr – scrape Eneba data as JSON" width="100%"></a>
</p>

# Eneba Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Eneba Scraper API** lets you extract public data from Eneba as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Eneba Product API** — Read one Eneba game key listing from its URL or slug: lowest price, offer count, platform, region, DRM, release date and description.
- **Eneba Search API** — Search the Eneba game key marketplace by keyword or search URL and get one page of listings with name, price, region, image and link.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Eneba Product API](#eneba-product-api) | `/v2/eneba/product` | 100 | Read one Eneba game key listing from its URL or slug |
| [Eneba Search API](#eneba-search-api) | `/v2/eneba/search` | 100 | Search the Eneba game key marketplace by keyword or search URL and get one page of listings with name, price, region, image and link. |

## Table of contents

- [How it works](#how-it-works)
- [Eneba Product API](#eneba-product-api)
- [Eneba Search API](#eneba-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Eneba Product API

Read one Eneba game key listing from its URL or slug: lowest price, offer count, platform, region, DRM, release date and description.

`GET | POST https://api.piloterr.com/v2/eneba/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Eneba product slug, or product page URL on eneba.com. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/eneba/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "xbox-hades-xbox-live-key-europe",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type EnebaProduct = {
  id?: string;
  drm?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  genres?: string[];
  region?: string;
  currency?: string;
  in_stock?: boolean;
  developer?: string;
  languages?: string[];
  platforms?: string[];
  publisher?: string;
  age_rating?: string;
  description?: string;
  offer_count?: number;
  product_type?: string;
  release_date?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "xbox-hades-xbox-live-key-europe",
});

const response = await fetch(`https://api.piloterr.com/v2/eneba/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as EnebaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/eneba/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "xbox-hades-xbox-live-key-europe"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "xbox-hades-xbox-live-key-europe",
  "drm": "Xbox Live",
  "url": "https://www.eneba.com/xbox-hades-xbox-live-key-europe",
  "name": "Hades XBOX LIVE Key EUROPE",
  "image": "https://imgproxy.eneba.games/1Tb2SjcEF3ry4llYMq-0vCqtyctB8Isnc0L7LpHRf-s/rs:fit:300/ar:1/czM6Ly9wcm9kdWN0/cy5lbmViYS5nYW1l/cy9wcm9kdWN0cy…",
  "price": 23.03,
  "genres": [
    "Action",
    "Single Player"
  ],
  "region": "Europe",
  "currency": "EUR",
  "in_stock": true,
  "developer": "Supergiant Games",
  "languages": [
    "English"
  ],
  "platforms": [
    "Xbox One",
    "Xbox Series X"
  ],
  "publisher": "Supergiant Games",
  "age_rating": "PEGI 12",
  "description": "Feeling like defying the god of the dead? In that case, we are proud to present a Supergiant’s gem that won the 2020 Game of the Year award.",
  "offer_count": 4,
  "product_type": "Game",
  "release_date": "2021-08-13",
  "price_display": "€23.03"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Product slug. |
| `drm` | string | Service where the key is activated, such as Steam or PSN. |
| `url` | string | URL of the product page. |
| `name` | string | Title of the listing. |
| `image` | string | URL of the cover image. |
| `price` | number | Lowest price among the offers. |
| `genres` | string[] | Genres of the game. |
| `region` | string | Region where the key is valid, such as Europe. |
| `currency` | string | Currency code of the price, such as EUR. |
| `in_stock` | boolean | Whether the product is shown as in stock. |
| `developer` | string | Developer of the game. |
| `languages` | string[] | Languages listed for the product. |
| `platforms` | string[] | Systems or consoles the key works on. |
| `publisher` | string | Publisher of the game. |
| `age_rating` | string | Age rating, such as PEGI 16. |
| `description` | string | Description text published on the page. |
| `offer_count` | integer | Number of offers for this product. |
| `product_type` | string | Kind of product, such as Game or DLC. |
| `release_date` | string | Release date, YYYY-MM-DD. |
| `price_display` | string | Lowest price with its currency symbol. |

## Eneba Search API

Search the Eneba game key marketplace by keyword or search URL and get one page of listings with name, price, region, image and link.

`GET | POST https://api.piloterr.com/v2/eneba/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a search URL on eneba.com with a text or q argument. |
| `page` | number | — | Page number, starting at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/eneba/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "elden ring",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type EnebaSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    region?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "elden ring",
});

const response = await fetch(`https://api.piloterr.com/v2/eneba/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as EnebaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/eneba/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "elden ring"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "psn-elden-ring-shadow-of-the-erdtree-dlc-ps5-psn-key-europe",
      "url": "https://www.eneba.com/psn-elden-ring-shadow-of-the-erdtree-dlc-ps5-psn-key-europe",
      "name": "ELDEN RING Shadow of the Erdtree (DLC) (PS5) PSN Key EUROPE",
      "image": "https://imgproxy.eneba.games/j7p9bMMcQ6Yvvoch33tF35pXkF_I_6oBcQCCd-hLJYE/rs:fit:300/ar:1/czM6Ly9wcm9kdWN0/cy5lbmViYS5nYW1l/cy9wcm9kdWN0cy…",
      "price": 22.68,
      "region": "Europe",
      "price_display": "€22.68"
    },
    {
      "id": "xbox-elden-ring-nightreign-xbox-live-key-europe",
      "url": "https://www.eneba.com/xbox-elden-ring-nightreign-xbox-live-key-europe",
      "name": "ELDEN RING NIGHTREIGN XBOX LIVE Key EUROPE",
      "image": null,
      "price": 23.45,
      "region": "Europe",
      "price_display": "€23.45"
    }
  ],
  "pagination": {
    "next": "https://www.eneba.com/store/all?text=elden+ring&page=2",
    "page": 1,
    "per_page": 20,
    "total_pages": 11,
    "total_results": 211
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Listings of the page: id (product slug), name, url, price, price_display, image and region. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].region` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | Paging: page, per_page (listings returned), total_results, total_pages and next (URL of the following page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Eneba plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Eneba?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/eneba/product` **100**, `/v2/eneba/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper) for plans.

### What data does the Eneba API return?

Each endpoint returns structured JSON: **Eneba Product** — `id`, `drm`, `url`, `name`, `image`, `price`; **Eneba Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate Eneba results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=eneba-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eneba-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=eneba-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Eneba is a trademark of its respective owner. This repository is not affiliated with or endorsed by Eneba. Examples are released under the MIT license.</sub>
