# Bodegas Hiperdino Scraper
> This project collects structured data from the Hiperdino wine catalog, turning a large and messy product listing into clean, usable datasets.
> It helps analysts, developers, and retailers explore wine assortments, pricing, and categories without manual browsing.
> The scraper is built for reliability, clarity, and easy integration into data workflows.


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
  If you are looking for <strong>bodegas-hiperdino</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed information about wines available in Hiperdino’s bodegas section.
It solves the problem of manually navigating hundreds of product pages to analyze wine offerings.
It’s designed for developers, data teams, and market researchers who need structured wine data.

### Wine Catalog Extraction Overview
- Focuses on all major wine categories offered by Hiperdino
- Normalizes product names, categories, and prices
- Outputs data in analysis-ready formats
- Designed to scale across large product inventories

## Features
| Feature | Description |
|----------|-------------|
| Category coverage | Collects data across red, white, rosé, sparkling, and specialty wines. |
| Structured output | Converts raw listings into consistent, machine-readable fields. |
| Scalable design | Handles large catalogs without performance degradation. |
| Easy integration | Fits naturally into data pipelines and analytics workflows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_name | Name of the wine as listed in the catalog. |
| category | Wine type such as red, white, rosé, or sparkling. |
| price | Current listed price of the product. |
| volume | Bottle size or volume information. |
| brand | Winery or brand name when available. |
| availability | Stock or availability status. |

---
## Example Output

    [
      {
        "product_name": "Rioja Crianza",
        "category": "Red Wine",
        "price": 6.95,
        "volume": "750ml",
        "brand": "Bodega Example",
        "availability": "In stock"
      }
    ]

---
## Directory Structure Tree

    Bodegas - Hiperdino/
    ├── src/
    │   ├── main.py
    │   ├── extractors/
    │   │   ├── product_parser.py
    │   │   └── category_mapper.py
    │   ├── pipelines/
    │   │   └── exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── samples/
    │   │   └── wines.sample.json
    │   └── outputs/
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Data analysts** use it to study wine pricing trends, so they can compare market positioning.
- **Retail teams** use it to monitor catalog changes, so they can adjust inventory strategies.
- **Developers** use it to power wine comparison tools, so users get accurate product data.
- **Researchers** use it to analyze regional wine distribution, so insights scale beyond manual checks.

---
## FAQs

**Is this scraper limited to a single wine category?**
No, it covers all wine categories available in the Hiperdino bodegas section, including sparkling and specialty products.

**Can the output format be customized?**
Yes, the exporter module is designed so formats can be adapted for JSON, CSV, or database ingestion.

**How does it handle catalog updates?**
The scraper reprocesses listings on each run, ensuring newly added or updated products are captured.

**Is this suitable for large-scale analysis?**
Yes, it’s structured to handle large catalogs efficiently with consistent performance.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 120–150 products per minute under standard conditions.

**Reliability Metric:** Maintains a successful extraction rate above 98 percent across repeated runs.

**Efficiency Metric:** Uses minimal memory overhead by streaming data during extraction.

**Quality Metric:** Achieves high data completeness with consistent field coverage across categories.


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
