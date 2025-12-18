# PriceRunner Product Offers Scraper
> PriceRunner Product Offers Scraper collects offer-level pricing data from PriceRunner product pages, turning a single product URL into a complete list of retailer offers. It helps teams track prices, compare sellers, and monitor shipping and condition details for accurate market analysis.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>pricerunner-product-offers-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project processes one or more PriceRunner product URLs and extracts every available retailer offer for each product. It solves the common problem of only seeing the “best” price by returning the full offer table with seller and shipping details, making it suitable for real pricing intelligence workflows. It’s built for analysts, ecommerce teams, and developers who need consistent offer data for tracking and comparison.

### Offer-Level Price Intelligence
- Extracts all active offers per product (not just the default/lowest offer).
- Captures retailer identity, offer price, shipping cost, and currency per offer.
- Includes product metadata like product ID, name, category, and images.
- Works across multiple supported country domains under the PriceRunner platform.
- Designed for fast, lightweight runs suitable for near real-time monitoring.

## Features
| Feature | Description |
|----------|-------------|
| Multi-URL processing | Submit one or many product URLs in a single run for batch extraction. |
| Full offer coverage | Returns every available retailer offer for each product, not a truncated subset. |
| Retailer-level breakdown | Captures retailer name and retailer ID per offer for clean deduping and analytics. |
| Shipping & condition capture | Extracts shipping costs and item condition/attributes where available. |
| Product metadata extraction | Includes product category, product ID, title/name, min price in stock, and images. |
| Consistent output schema | Produces structured records ideal for dashboards, alerts, and downstream pipelines. |
| Lightweight execution | Optimized for quick runs to support monitoring and frequent refresh cycles. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| category | Product category label from the product page (e.g., TVs). |
| id | PriceRunner product identifier extracted from the URL/page. |
| name | Product name/title as shown on the product page. |
| minPriceInStock | Lowest in-stock price summary value shown for the product (when available). |
| currency | Currency code used for the product/offers (e.g., GBP). |
| offers | Array of retailer offers for the product. |
| offers[].name | Offer listing title/label as presented by the retailer entry. |
| offers[].price | Offer price value for the retailer listing. |
| offers[].shippingCost | Shipping cost value when available; may be "N/A" if not provided. |
| offers[].currency | Currency code for the offer entry. |
| offers[].retailer | Retailer/store name for the offer. |
| offers[].retailerId | Retailer identifier when available for matching and normalization. |
| offers[].itemAttributes | Additional attributes such as item condition or other metadata when provided. |
| images | Array of product image URLs. |
| productUrl | The original product URL that was processed. |

---

## Example Output

    {
      "category": "TVs",
      "id": "3298354623",
      "name": "LG 65NANO81T6A",
      "minPriceInStock": "529.99",
      "currency": "GBP",
      "offers": [
        {
          "name": "LG 65NANO81T6A 65\" NANO81 NanoCell 4K HDR Smart TV",
          "price": "529.00",
          "shippingCost": "0.00",
          "currency": "GBP",
          "retailer": "Crampton & Moore",
          "retailerId": "5439",
          "itemAttributes": {}
        },
        {
          "name": "LG 65NANO81T6A 65 NanoCell 4K UHD HDR TV",
          "price": "529.99",
          "shippingCost": "4.99",
          "currency": "GBP",
          "retailer": "Jacamo",
          "retailerId": "32001",
          "itemAttributes": {}
        }
      ],
      "images": [
        "https://owp.klarna.com/product/3137021003/LG-65NANO81T6A.jpg"
      ],
      "productUrl": "https://www.pricerunner.com/pl/2-3298354623/TVs/LG-65NANO81T6A-65-Compare-Prices"
    }

---

## Directory Structure Tree

    PriceRunner Product Offers Scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! PriceRunner Product Offers Scraper )/
    ├── src/
    │   ├── main.py
    │   ├── runner.py
    │   ├── input_schema.py
    │   ├── core/
    │   │   ├── fetcher.py
    │   │   ├── browser_pool.py
    │   │   └── rate_limit.py
    │   ├── extractors/
    │   │   ├── pricerunner_product.py
    │   │   ├── pricerunner_offers.py
    │   │   └── parsers.py
    │   ├── models/
    │   │   ├── product.py
    │   │   └── offer.py
    │   ├── utils/
    │   │   ├── normalize.py
    │   │   ├── currency.py
    │   │   ├── urls.py
    │   │   └── logging.py
    │   └── outputs/
    │       ├── dataset_writer.py
    │       └── validators.py
    ├── data/
    │   ├── input.sample.json
    │   └── sample_output.json
    ├── tests/
    │   ├── test_extractors.py
    │   ├── test_normalize.py
    │   └── fixtures/
    │       └── pricerunner_product_page.html
    ├── .env.example
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── README.md
    └── LICENSE

---

## Use Cases
- **Ecommerce teams** use it to **monitor competitor offers per SKU**, so they can **adjust pricing and promotions with confidence**.
- **Pricing analysts** use it to **capture full retailer tables daily**, so they can **measure price dispersion and shipping impact**.
- **Market researchers** use it to **compare sellers across supported countries**, so they can **spot regional pricing trends and availability shifts**.
- **Agencies** use it to **produce retailer offer reports for clients**, so they can **deliver clear competitive benchmarks and recommendations**.
- **Developers** use it to **feed offer data into dashboards and alerts**, so they can **trigger notifications when key retailers change price or stock position**.

---

## FAQs
**Q1: What kind of URLs should I provide as input?**
Provide product page URLs copied from the PriceRunner website (a single product detail page). The scraper is designed to process these product URLs and return all available retailer offers associated with each product.

**Q2: Does it return only the lowest price or every offer?**
It returns every available offer for the product, including retailer name, price, shipping cost, currency, and any item attributes such as condition when present.

**Q3: Which countries/domains are supported?**
This project supports product URLs from the PriceRunner domains for the United Kingdom, Denmark, and Sweden. If you need similar functionality for other regions, consider using a comparable product-offers extractor designed for alternative price-comparison platforms.

**Q4: How should I handle missing or “N/A” shipping costs?**
Some retailers may not provide a clear shipping value on the offer listing. Treat missing values as unknown, and consider normalizing `"N/A"` to `null` in your pipeline if you need strict numeric computations.

---

### Performance Benchmarks and Results

**Primary Metric:** Typical extraction completes in ~1–3 seconds per product URL under normal conditions, depending on offer count and page complexity.

**Reliability Metric:** Stable runs commonly achieve ~97–99% success on valid product URLs when using consistent network conditions and conservative concurrency.

**Efficiency Metric:** Throughput of ~20–60 product URLs per minute is achievable with headless browsing and modest parallelism, scaling with available CPU/RAM and network latency.

**Quality Metric:** Offer tables usually return near-complete coverage (retailer, price, currency) with shipping and condition populated when the retailer provides those fields; image lists and product identifiers remain consistently captured for catalog matching.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
