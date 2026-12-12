# 01 - Data Scraping

## Project Phase

This folder documents the Data Scraping phase of the LimeoX news article project.

## Uploaded Files

- `sources.csv` - source registry used for scraping.
- `articles_sample_10.csv` - metadata-only sample containing exactly 10 rows.
- `data_scraping_summary.json` - counts, source information, database/CSV results, and limitations.
- `scraping_config.json` - documented scraping settings and pipeline parameters.
- `requirements.txt` - Python libraries used in the scraping pipeline.

## Scraping Method

The scraping process used the following methods:

- RSS feed discovery
- XML sitemap discovery
- `robots.txt` checks
- HTTP requests through `requests`
- Article extraction through `trafilatura`
- URL and content deduplication
- SQLite checkpoints and CSV exports

## Dataset Summary

- Historical database rows: 103,051
- Historical source labels: 91
- Presentation/balanced dataset rows: 49,995
- Presentation dataset source labels: 88
- Categories: 15
- Rows per category in the balanced dataset: approximately 3,333

The pre-balancing dataset contained 49,795 rows. The final balanced dataset contains 49,995 rows.

## Permission and Data-Availability Note

The latest permission-gated run reported:

- Status: `NO_ELIGIBLE_PERMISSION_VERIFIED_SOURCES`
- Eligible URLs: 0
- Newly scraped articles: 0

Therefore, the historical 103,051-row database and 49,995-row CSV must not be described as outputs created by the latest permission-approved run.

## Sample Data Policy

The GitHub dataset sample includes only article metadata:

- title
- author
- link
- publish year
- category
- source

The full article `content` field is intentionally excluded because the public reuse rights for the original article text have not been confirmed.

## Dependencies

Install the documented dependencies with:

```bash
pip install -r requirements.txt
```
