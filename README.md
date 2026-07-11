[Jameda Reviews Scraper](https://apify.com/muhammetakkurtt/jameda-reviews-scraper?fpr=data)

![Jameda Reviews Scraper](https://images.apifyusercontent.com/dV-4deFq4AmarLPbjSonCZ6jUFnxjvJzDQljpL94gcI/w:1800/cb:1/aHR0cHM6Ly9naXRodWIuY29tL3VzZXItYXR0YWNobWVudHMvYXNzZXRzL2JmODdkMTczLTA4ZDctNGE2Yy05NTBkLTY0ZTk0MGU4MWY3ZQ.webp)

# Jameda Reviews Scraper

The **Jameda Reviews Scraper** is a powerful data extraction tool designed to scrape patient reviews, ratings, and doctor profiles from [jameda.de](https://www.jameda.de/). Whether you need to analyze healthcare trends, monitor doctor reputation, or gather medical market data in Germany, this Apify Actor provides a reliable and efficient solution.

## What can this Jameda Scraper do?

This scraper allows you to extract detailed data from one of Germany's leading medical platforms. It supports flexible input methods, allowing you to search by criteria or scrape specific search result pages directly.

Key features include:

- **Scrape Doctor Reviews**: Get patient feedback, ratings, and review dates.
- **Doctor Profiles**: Extract doctor names, IDs, and profile URLs.
- **Filter by Specialty**: Target specific medical fields like Cardiology, Dermatology, etc.
- **Filter by Location**: Narrow down your search to specific cities or regions.
- **Direct URL Scraping**: Paste a specific search URL from Jameda to scrape exactly what you see.
- **Export Data**: Download data in JSON, CSV, Excel, XML, and more.

## Why scrape Jameda?

Scraping medical review platforms like Jameda typically serves several use cases:

- **Market Research**: Analyze the supply and demand for medical services in different German cities.
- **Sentiment Analysis**: Understand patient satisfaction and common complaints across different specialties.
- **Reputation Management**: Monitor feedback for specific doctors or clinics.
- **Lead Generation**: Identify popular doctors and clinics for B2B healthcare services.

## How to scrape Jameda reviews

It's easy to get started with the Jameda Reviews Scraper. You can choose between two methods:

### Method 1: Search by Specialty and City

1. **Create a free Apify account** if you don't have one already.
2. Open the **Jameda Reviews Scraper** on the Apify Store.
3. Set the `specialization` input (e.g., *kardiologe*, *zahnarzt*).
4. Set the `city` input (e.g., *Berlin*, *München*).
5. Click **Start**.

### Method 2: Direct URL

1. Go to [jameda.de](https://www.jameda.de/) and perform your desired search.
2. Copy the URL from your browser address bar.
3. Paste it into the `url` input field in the actor input.
4. Click **Start**.

*Note: If a direct URL is provided, the specialization and city inputs will be ignored.*

## Input Parameters

The input capability is straightforward and user-friendly:

| Field | Type | Description |
| --- | --- | --- |
| `specialization` | Array | List of medical specialties to search for (e.g., `["kardiologe", "gynäkologe"]`). |
| `city` | String | The city where you want to search for doctors. |
| `url` | String | (Optional) Direct Jameda search URL. Overrides other inputs. |
| `proxyConfiguration` | Object | (Optional) Proxy settings. |

## Output Data

The scraper stores the results in a dataset. Each item represents a single review or doctor profile entry.

### Example Output JSON

```
{
  "doctor_id": "350560",
  "doctor_url": "https://www.jameda.de/max-mustermann/kardiologe/berlin",
  "review_id": "6042374",
  "author_name": "Julia",
  "review_rating": "5",
  "review_text": "Sehr kompetenter Arzt. Hat viel erklärt. Ich empfehle ihn!",
  "review_date": "2026-01-06T11:59:48+01:00",
  "verification_type": "Verifizierter Besuch",
  "clinic_service": "Kardiologische Klinik Berlin kardiologische Beratung",
  "fetch_time": "2026-01-07T12:29:19"
}
```

## How much will scraping Jameda cost?

This actor is designed to be efficient. The cost mainly depends on the number of results you scrape and the complexity of the pages.

Apify provides $5 USD of free credit every month on the Personal plan, which is usually sufficient for smaller scraping tasks. For large-scale data extraction, you can upgrade to a paid plan.

## Integrations

Since this scraper runs on the **Apify platform**, you can easily integrate it with other tools:

- **Cloud Storage**: Save results to Google Drive, AWS S3, etc.
- **Databases**: Push data to MongoDB, PostgreSQL, or Apify datasets.
- **Automation**: Schedule runs to monitor reviews daily or weekly.
- **API**: Access your data programmatically via the Apify API.