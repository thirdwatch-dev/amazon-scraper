# Amazon Scraper

> Extract Amazon product listings, prices, reviews, ratings, and seller data at scale

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C853?style=for-the-badge)](https://apify.com/thirdwatch)
[![Website](https://img.shields.io/badge/Website-thirdwatch.dev-000?style=for-the-badge)](https://thirdwatch.dev)

## What it does

Scrapes Amazon product data including titles, prices, ratings, review counts, images, seller information, and product specifications. Supports keyword search, category browsing, and ASIN lookup across multiple Amazon marketplaces (US, UK, IN, DE, etc.).

## Output fields

| Field | Type | Description |
|-------|------|-------------|
| title | String | Product title |
| price | Number | Current price |
| currency | String | Currency code |
| rating | Number | Average rating (1-5) |
| reviewCount | Number | Total reviews |
| asin | String | Amazon Standard ID |
| brand | String | Brand name |
| category | String | Product category |
| images | Array | Product image URLs |
| seller | String | Seller name |
| isPrime | Boolean | Prime eligible |
| url | String | Amazon product URL |

## Input parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| queries | Array | Product search keywords |
| marketplace | String | Amazon domain (com, co.uk, in, de, etc.) |
| maxResults | Number | Maximum results per query |
| category | String | Category filter |

## Example output

```json
{
  "title": "Sony WH-1000XM5 Wireless Noise Cancelling Headphones",
  "price": 328.00,
  "currency": "USD",
  "rating": 4.6,
  "reviewCount": 15234,
  "asin": "B09XS7JWHH",
  "brand": "Sony",
  "category": "Electronics > Headphones",
  "images": ["https://m.media-amazon.com/images/I/..."],
  "seller": "Amazon.com",
  "isPrime": true,
  "url": "https://www.amazon.com/dp/B09XS7JWHH"
}
```

## Pricing

| Plan | Price |
|------|-------|
| Pay per result | $0.002/result |
| Free tier | Available on Apify |

## Use cases

- E-commerce price monitoring and competitive intelligence
- Product research and market analysis
- Review sentiment analysis and brand monitoring
- Dropshipping product discovery
- Amazon SEO and keyword research

## Getting started

1. Go to the [Apify Store](https://apify.com/thirdwatch)
2. Find the **Amazon Scraper**
3. Enter product search keywords or ASINs
4. Run and download results as JSON, CSV, or Excel

## Related scrapers by Thirdwatch

- [Flipkart Scraper](https://github.com/thirdwatch-dev/flipkart-scraper) -- India e-commerce
- [Trustpilot Scraper](https://github.com/thirdwatch-dev/trustpilot-scraper) -- Product reviews
- [Google Maps Scraper](https://github.com/thirdwatch-dev/google-maps-scraper) -- Business data
- [IndiaMart Scraper](https://github.com/thirdwatch-dev/indiamart-scraper) -- B2B suppliers
- [Craigslist Scraper](https://github.com/thirdwatch-dev/craigslist-scraper) -- Classifieds

## About Thirdwatch

[Thirdwatch](https://thirdwatch.dev) builds production-ready web scraping APIs. 18 scrapers for jobs, e-commerce, reviews, social media, and business data.

## License

MIT
