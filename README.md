# Trip Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=trip-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trip-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trip-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

This repository shows how to collect public Trip.com data with Oxylabs’ [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877): the request below points the API’s Universal source at a Trip.com URL, and the API handles proxy selection, rendering and retries before returning the page. There is no dedicated Trip.com endpoint — Universal is the supported route, and the code examples below are ready to run.

- [What is the Trip.com Scraper?](#what-is-the-tripcom-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Trip.com Scraper?

Trip.com sells flights, hotels, trains and packages from one site, and each of those verticals has
its own page shape. A hotel page is a dated, party-sized search; a flight page is an origin,
destination and date pair; a train page is a route and a departure window. Deciding which vertical
you are collecting is the first decision, because nothing else transfers between them.

Prices are quoted in the currency and point of sale the session carries, and the site is heavily
client-side, so a useful request pins the locale and asks for a rendered page. The example below
uses Web API's Universal source, which is the supported way to reach Trip.com.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) instead.

## How it works

You can get Trip results by providing your own URLs to our service. We can return the HTML for any Trip page you like.

### Python code example

The example below illustrates how you can get HTML of Trip page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.trip.com/flights?locale=en-xx&allianceid=742331&sid=2506234&ppcid=adid-660427218467_akid-kwd-11635721_adgid-144762786930&utm_source=google&utm_medium=cpc&utm_campaign=sitelink&utm_extensiontype=sitelink&utm_extension=flight&gad_source=1&gclid=cj0kcqia7oqrbhd9arisak3uxh0t8thl3l86ic0h1fo1wind3utjhjhrafxiu3yeyfc3trwbfv4pz0kaahvlealw_wcb'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/trip-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html lang=\"en-XX\" data-idc=\"SHARB\" style=\"font-size:57.5px\" data-cargo=\"locale:en-XX ... </html>",
      "created_at": "2023-12-18 11:21:22",
      "updated_at": "2023-12-18 11:21:24",
      "page": 1,
      "url": "https://www.trip.com/flights?locale=en-xx&allianceid=742331&sid=2506234&ppcid=adid-660427218467_akid-kwd-11635721_adgid-144762786930&utm_source=google&utm_medium=cpc&utm_campaign=sitelink&utm_extensiontype=sitelink&utm_extension=flight&gad_source=1&gclid=cj0kcqia7oqrbhd9arisak3uxh0t8thl3l86ic0h1fo1wind3utjhjhrafxiu3yeyfc3trwbfv4pz0kaahvlealw_wcb",
      "job_id": "7142473917087645697",
      "status_code": 200
    }
  ]
}
```
With our Trip Scraper, you can smoothly glean public information from any Trip.com web page. Draw out crucial travel specifics such as flight details, hotel bookings, eateries, or locations, to plan your journey seamlessly and stay updated on your travel plan. If you encounter any hiccups, get in touch with our support team via live chat or email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Fare and rate monitoring | Flight or hotel prices for a route or property across a booking window |
| Cross-vertical comparison | Flights and hotels for the same trip, so a package can be read against its parts |
| Market coverage | Which carriers, properties or routes appear for a given origin and destination |
| Seasonality research | The same search sampled across departure dates, to measure how far ahead prices move |
| Currency and locale effects | The same itinerary priced under different points of sale |
| Rail and intercity routes | Train schedules and fares, which Trip.com lists alongside air and hotel inventory |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Trip.com verticals can I collect?

Flights, hotels, trains and packages are all public pages and all reachable the same way. They differ in page structure, so plan a parser per vertical rather than one for the whole site.

### How do I control currency and language?

Both follow the point of sale in the URL and the locale of the request. Send the localised URL you actually want and geo-target the request to match, or you may get a different currency than you expect.

### Does it render JavaScript?

Yes. Search results are assembled client-side, so request a rendered page. The example below does this through the Universal source.

### Can I get structured output?

There is no dedicated Trip.com parser. You will get the rendered page and parse the fields you need, or supply your own parsing instructions.

### Is scraping Trip.com legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) — the product this example calls, and its Universal source
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) — targets with a dedicated endpoint
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=trip-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
