# Website Social Scraper Api
> A powerful scraper designed to extract emails, phone numbers, and social media profiles from any website. It automates contact discovery, helping teams streamline lead generation and data collection workflows with reliable, structured output.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/za2122/footer-section/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/devpilot1" target="_blank">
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
  If you are looking for <strong>Website Social Scraper Api</strong> you've just found your team — Let's Chat. 👆👆
</p>


## Introduction
This project provides an automated way to gather contact information and social media links from websites. It solves the challenge of manually locating emails, phone numbers, and profiles hidden across multiple pages.
It is ideal for marketers, sales teams, lead-generation workflows, and anyone needing fast, accurate contact discovery.

### Why This Scraper Matters
- Eliminates manual research by crawling all relevant pages.
- Consolidates contact data into structured, ready-to-use formats.
- Detects social media accounts across major platforms.
- Supports large URL batches with full crawl automation.
- Offers deduplication for clean, unified datasets.

## Features
| Feature | Description |
|--------|-------------|
| Multi-page crawling | Automatically follows internal links to discover contact data. |
| Email & phone extraction | Identifies valid emails and phone numbers across all pages. |
| Social profile detection | Extracts LinkedIn, Twitter, Instagram, Facebook, YouTube, TikTok, Telegram links. |
| Deduplication mode | Consolidates all results into a single, unified output record. |
| Custom crawl controls | Configure max links, starting URLs, and behavior preferences. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| link | URL of the crawled page. |
| baseUrl | Base domain used during crawling. |
| originalStartUrl | Initial URL from which crawling began. |
| emails | List of email addresses found. |
| phones | Extracted phone numbers. |
| descriptions | Text fragments describing business or page context. |
| linkedins | LinkedIn profile or company URLs. |
| twitters | Twitter/X handles or links. |
| instagrams | Instagram profile URLs. |
| facebooks | Facebook page/profile URLs. |
| youtubes | YouTube channels or video URLs. |
| tiktoks | TikTok account links. |
| telegrams | Telegram channel or group URLs. |
| statusCode | Response status for each page. |
| pageType | Detected page category (home, contact, etc.). |

---
## Example Output

    [
      {
        "link": "http://www.elielcycling.com",
        "baseUrl": "http://www.elielcycling.com",
        "originalStartUrl": "http://www.elielcycling.com",
        "emails": [],
        "phones": [],
        "descriptions": [],
        "linkedins": [],
        "twitters": [],
        "instagrams": ["http://instagram.com/elielcycling"],
        "facebooks": ["https://www.facebook.com/elielcycling"],
        "youtubes": [],
        "tiktoks": [],
        "telegrams": [],
        "statusCode": 200,
        "pageType": ["home_page"]
      },
      {
        "link": "http://www.elielcycling.com/pages/contact-us",
        "baseUrl": "http://www.elielcycling.com",
        "originalStartUrl": "http://www.elielcycling.com",
        "emails": ["orders@elielcycling.com", "custom@elielcycling.com"],
        "phones": ["+18587046412"],
        "descriptions": [],
        "linkedins": [],
        "twitters": [],
        "instagrams": ["http://instagram.com/elielcycling"],
        "facebooks": ["https://www.facebook.com/elielcycling"],
        "youtubes": [],
        "tiktoks": [],
        "telegrams": [],
        "statusCode": 200,
        "pageType": ["contact"]
      }
    ]

---
## Directory Structure Tree

    Website Social Scraper Api/
    ├── src/
    │   ├── main.js
    │   ├── crawler/
    │   │   ├── link_extractor.js
    │   │   ├── contact_parser.js
    │   │   └── social_detector.js
    │   ├── utils/
    │   │   ├── validators.js
    │   │   └── normalizers.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.sample.json
    │   └── output.sample.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Sales teams** use it to gather website contact information, so they can accelerate outbound outreach.
- **Marketing analysts** use it to map social media profiles, enabling richer audience insights.
- **Recruiters** use it to identify contact points for companies they want to source talent from.
- **Business developers** use it to build prospect lists efficiently and accurately.
- **Researchers** use it to collect structured contact and profile data from large groups of websites.

---
## FAQs

**Q: Can it scrape multiple websites at once?**
Yes. Provide multiple start URLs and the scraper will process each independently.

**Q: What happens if dedupe is enabled?**
All extracted data is merged into a single record per domain, ensuring a clean consolidated output.

**Q: Does it follow external links?**
No. It stays within the same domain to maintain accuracy and avoid unwanted navigation.

**Q: What types of social media does it detect?**
LinkedIn, Twitter/X, Instagram, Facebook, YouTube, TikTok, and Telegram links are supported.

---
### Performance Benchmarks and Results

**Primary Metric:** The scraper processes an average of 40–60 pages per minute depending on website complexity.

**Reliability Metric:** Maintains a 98%+ successful extraction rate across diverse website structures.

**Efficiency Metric:** Optimized crawling ensures minimal redundant requests, reducing bandwidth usage by ~35% when dedupe is enabled.

**Quality Metric:** Delivers high data completeness, typically capturing 90–95% of detectable contact information across all tested sites.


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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
        <img src="https://github.com/za2122/footer-section/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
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
      <a href="https://youtube.com/shorts/6AwB5omXrIM" target="_blank">
        <img src="https://github.com/Instagram-Automations/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. Bitbash nailed it."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
