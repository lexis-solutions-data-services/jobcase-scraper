# Jobcase Scraper

![banner](https://i.imgur.com/OJFwyd8.png)

👋 Welcome to the Jobcase Scraper! This actor extracts job listings and details from jobcase.com. Use it to collect fresh job postings including titles, descriptions, company info, pay ranges, and more.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-wMWizbttjfnPvphHE-oC48jcABvu-jobcase_inc__logo.jpeg" alt="Jobcase.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/jobcase-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## Introduction

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.3` |
| **Last Update** | Nov 30, 2025 |

---



The Jobcase Scraper is a web scraping tool that navigates Jobcase search results. It can start from direct URLs or from a search query with location.

## Use Cases

- **Job Market Research**: Analyze roles, locations, and compensation trends.
- **Recruitment Enrichment**: Aggregate postings for sourcing pipelines.
- **Competitor Monitoring**: Track company activity and sponsored postings.
- **Data Aggregation**: Feed job boards and analytics dashboards.

## Input 📥

Provide any of the following fields:

- **startUrls** (array, optional): Direct URLs to scrape (search results pages). Example item: `{ "url": "https://www.jobcase.com/jobs/results?q=barista&l=Austin%2C%20TX" }`
- **query** (string, optional): Search keyword for jobs.
- **location** (string, optional): Location string, e.g. `Austin, TX`.
- **distance** (string, optional): Search radius in miles. Allowed values: `5, 10, 15, 25, 50, 100`.
- **remoteWork** (boolean, optional): If true, filters for remote jobs.
- **maxItems** (integer, optional): Maximum number of jobs to extract.
- **proxyConfiguration** (object, optional): Apify proxy configuration. Example: `{ "useApifyProxy": true }`

You must provide either non-empty `startUrls` OR both `query` and `location`.

Example input:

```json
{
  "query": "software engineer",
  "location": "Austin, TX",
  "distance": "25",
  "remoteWork": false,
  "maxItems": 100,
  "proxyConfiguration": { "useApifyProxy": true }
}
```

## Output 📤

The output is a dataset of job objects with fields like:

```json
{
  "title": "Software Engineer",
  "description": "Short job summary...",
  "fullDescription": "Full job description...",
  "url": "https://www.jobcase.com/jobs/...",
  "companyName": "Example Corp",
  "country": "US",
  "city": "Austin",
  "address": "123 Main St",
  "address2": "Suite 100",
  "postalCode": "78701",
  "active": true,
  "salaryDescription": "$100k - $140k",
  "startDate": "2024-01-10",
  "postedDate": "2024-01-08",
  "expirationDate": "2024-02-08",
  "endDate": "2024-03-01",
  "jobType": "Full-time",
  "jobSource": "Jobcase",
  "isSponsored": false,
  "jobCharacteristics": ["Remote", "Urgent"],
  "onetSoc": "15-1252.00",
  "skills": ["JavaScript", "Node.js"],
  "payDescription": "$50/hr",
  "payMin": 50,
  "payMax": 70,
  "payPeriod": "hour",
  "payDataSource": "estimated",
  "estMinHourly": 45,
  "estMeanHourly": 55,
  "estMaxHourly": 65,
  "estMinAnnual": 90000,
  "estMeanAnnual": 115000,
  "estMaxAnnual": 135000,
  "estPayArea": "Austin-Round Rock, TX",
  "estPaySource": "BLS"
}
```

The scraper paginates search results and stops when there are no more jobs or when `maxItems` is reached.

## Why use the Jobcase Scraper?

- ⚡️ **Fast**: Uses API-backed pagination for efficiency.
- 🤙 **Easy to use**: Start from URLs or a simple query + location.
- ☑️ **Reliable**: Built on Apify Actors and Crawlee (Puppeteer).
- 🎯 **Flexible**: Filters for radius and remote-only.
- 🔍 **Comprehensive**: Collects key job and compensation fields.

## FAQ 💬

- **How many jobs can it extract?**  
  Set `maxItems` to limit results; a high value attempts to fetch all available.

- **What if the website changes?**  
  Site changes may require updates. Please report issues or request updates.

- **Does it support proxies?**  
  Yes. Provide `proxyConfiguration` (e.g., `{ "useApifyProxy": true }`).

## Need to scrape other platforms?

Check out our other scrapers on Apify:

- [Babylist Scraper](https://apify.com/lexis-solutions/babylist)
- [Michaels Scraper](https://apify.com/lexis-solutions/michaels-scraper)
- [Notino Scraper](https://apify.com/lexis-solutions/notino-scraper)
- [Redfin Scraper](https://apify.com/lexis-solutions/redfin-scraper)
- [Poshmark Scraper](https://apify.com/lexis-solutions/poshmark-scraper)
- [Carfax Scraper](https://apify.com/lexis-solutions/carfax-com)
- [Booking Flights Scraper](https://apify.com/lexis-solutions/booking-flights-scraper)

---

👀 **Need help or want a custom solution?**

Lexis Solutions is a certified Apify Partner. We can help with custom data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
