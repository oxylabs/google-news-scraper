# Google News scraper

[![Google_news_scraper](https://github.com/oxylabs/google-news-scraper/blob/main/2-Google-news-Scraper%20new%20logo.png)](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

- [Free Google News Scraper](#free-google-news-scraper)
    + [Prerequisites](#prerequisites)
    + [Installation](#installation)
    + [Getting the topic to scrape](#getting-the-topic-to-scrape)
    + [Scraping](#scraping)
    + [Notes](#notes)
- [Oxylabs Web API](#oxylabs-web-api)
    + [Request sample](#request-sample)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Featured in Technical Communities](#featured-in-technical-communities)
- [Contacts](#contacts)


## Free Google News Scraper

### Prerequisites

To run this tool, you need to have Python 3.11 installed in your system.

### Installation

Open up a terminal window, navigate to this repository and run this command:

`make install`

### Getting the topic to scrape

This tool is used to scrape Google News articles based on the topic they're listed in. 

First of all, open up Google News, and look through the topics listed in the top header of the webpage. 

<img width="1388" alt="image" src="https://github.com/oxylabs/google-news-scraper/assets/44357929/c30be402-90cb-41ba-95a4-b2f63cdf5a7f">

Click on a topic you wish to scrape. In this example we'll be accessing news data in the the `Business` topic. 

Next, look at the URL in your browser and copy the string of characters that come after `/topics/`, that's your topic ID.

<img width="831" alt="image" src="https://github.com/oxylabs/google-news-scraper/assets/44357929/cc3efc01-e719-4497-80f9-45710cb47977">

In the URL shown in the screenshot, the topic ID would be `CAAqJggKIiBDQkFTRWdvSUwyMHZNRGx6TVdZU0FtVnVHZ0pWVXlnQVAB`. 

Save this value, you'll need it for scraping the articles.

### Scraping 

To scrape Google News data from your selected topic, run this command in your terminal:
`make scrape TOPIC_ID=<your_selected_topic_id>`

With the `Business` topic ID selected before, the command should look like this:

`make scrape TOPIC_ID=CAAqJggKIiBDQkFTRWdvSUwyMHZNRGx6TVdZU0FtVnVHZ0pWVXlnQVAB`

After running the command, you should see this in your terminal:

<img width="1177" alt="image" src="https://github.com/oxylabs/google-news-scraper/assets/44357929/ad3e8211-043d-40fe-87e3-89fc9fea2381">

When the tool has finished running, you should see a file named `articles.csv` in the directory you were running the tool.

If you open the generated CSV file, the data should look something like this:

<img width="1277" alt="image" src="https://github.com/oxylabs/google-news-scraper/assets/44357929/7127198e-1aa9-468d-a6e6-b989a68085f3">


### Notes

In case the code doesn't work or your project is of bigger scale, please refer to the second part of the tutorial. There, we showcase how to scrape public data with Oxylabs Web API.

## Oxylabs Web API

[Web API](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877) is Oxylabs REST API for searching the web and scraping pages in real time. The `/scrape` endpoint includes a dedicated source to scrape Google News data & pull **sources, titles, URLs, and dates from published articles** straight from the News tab of Google Search results. It handles JavaScript rendering, rotating proxies, and geo-targeting for you, returning clean, parsed data so you can focus on processing it instead of maintaining a scraper.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

Using Web API consists of three main steps:
1. Create a Web API instance and generate an API key via our [dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877)
2. Send a request
3. Retrieve the data in JSON, HTML, or Markdown

### Request sample
In the examples below, we make a request to the dedicated Google Search scraper to obtain News results for the search term `adidas`. Setting `udm` to `12` switches Google's UI mode to the News tab, the same way it would if you clicked "News" on google.com.

```
import os
import requests
from pprint import pprint

# Structure payload.
payload = {
    'query': 'adidas',
    'udm': '12',
    'output': ['json'],
}

# Get response.
response = requests.post(
    'https://webapi.oxylabs.io/v1/scrape/google/search',
    headers={'Authorization': f"Bearer {os.environ['OXYLABS_WEB_API_KEY']}"},
    json=payload,
)

# Print prettified response to stdout.
pprint(response.json())
```

To see **request samples in other languages** and **parameter values** along with their **descriptions**, please take a look at our extensive [Google News API documentation](https://developers.oxylabs.io/products/web-api/scrape/dedicated-scrapers?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877).

## Practical use cases


Whether you're running the free topic-based scraper in this repo or use the Oxylabs Google News scraper, the news data can be used for common workflows like:

| Use case | What you collect |
| --- | --- |
| Brand monitoring | Every mention of a company or product in the news, as soon as it is published |
| AI training data | Structured news articles at scale, for building or evaluating datasets on current events |
| SEO and content research | Headlines, publishers and publication dates across a topic, which is where content gaps show |
| Product launch tracking | News about launches in your industry or a competitor's, as it appears on Google News |
| Publisher analysis | Which outlets cover a topic, and how often each one appears |
| Sentiment and narrative tracking | How coverage of a story changes in tone and framing over time |

## Why choose Oxylabs?

- **Handles large volumes:** Automatic proxy rotation and IP management mean you're not maintaining web scraping infrastructure yourself to collect Google News data at scale.
- **Structured data on demand:** Get results as clean JSON, HTML, or Markdown, instead of parsing raw Google News articles yourself.
- **Reliable success rates:** Built to keep working even as Google's markup and anti-bot defenses change.
- **Dedicated support:** Get help from integration to debugging, through live chat or [Discord](https://discord.gg/Pds3gBmKMH).

## FAQ

### Is this Google News scraper free?

Yes. The Python tool in this repository is a free tool — it scrapes public Google News topic pages directly and requires no API key. [Oxylabs Web API](#oxylabs-web-api) is a separate, paid option for larger-scale or more resilient scraping needs.

### Is there a dedicated Google News API endpoint?

Not as a separate endpoint. Web API's Google Search scraper (`/v1/scrape/google/search`) covers Google News through the `udm` parameter: setting `udm` to `12` switches results to the News tab, the same filter Google's own UI uses.

### Can I search Google News by keyword instead of a topic ID?

The free scraper in this repo only supports topic-based web scraping (see [Getting the topic to scrape](#getting-the-topic-to-scrape)). Web API's Google News data scraper accepts a query`query`  parameter instead, so you can run a Google News search for any keyword and still get back the same kind of search results.

## Learn more

For a full walkthrough of both approaches in this repo — the free scraper and Web API — see the companion guide: [How to Scrape Google News: Step-by-Step Guide](https://oxylabs.io/blog/how-to-scrape-google-news?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877). Full parameters and request samples for Web API are in the [dedicated scrapers documentation](https://developers.oxylabs.io/products/web-api/scrape/dedicated-scrapers?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877).

## Featured in Technical Communities

This project's companion tutorial has been shared across developer communities:
- [How to Scrape Google News: Step-by-Step Guide](https://oxylabs.io/blog/how-to-scrape-google-news?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877) — Oxylabs Blog
- [How to Scrape Google News with Python: Step-by-Step Guide](https://dev.to/oxylabs-io/how-to-scrape-google-news-with-python-step-by-step-guide-2gkf) — DEV Community

Read More Google Scraping Related Repositories: [Google Sheets for Basic Web Scraping](https://github.com/oxylabs/web-scraping-google-sheets), [Google Play Scraper](https://github.com/oxylabs/google-play-scraper), [How To Scrape Google Jobs](https://github.com/oxylabs/how-to-scrape-google-jobs), [How to Scrape Google Scholar](https://github.com/oxylabs/how-to-scrape-google-scholar), [How to Scrape Google Flights with Python](https://github.com/oxylabs/how-to-scrape-google-flights), [How To Scrape Google Images](https://github.com/oxylabs/how-to-scrape-google-images), [Scrape Google Search Results](https://github.com/oxylabs/scrape-google-python), [Scrape Google Trends](https://github.com/oxylabs/how-to-scrape-google-trends)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=google-news-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). For enterprise inquiries, contact your dedicated account manager.
