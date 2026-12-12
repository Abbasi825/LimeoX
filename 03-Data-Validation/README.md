# 03 - Data Validation

## Project Phase

This folder documents the Data Validation phase of the LimeoX news article project.

## Uploaded Files

- `Data-Validation.ipynb` - cleaned, code-only validation notebook.
- `validation_sample_10.csv` - 10-row metadata-only validation sample.
- `news_validation_summary.json` - complete validation counts and disposition summary.
- `news_validation_issues.csv` - all detected issue records.
- `news_field_completeness.csv` - field-level completeness metrics.
- `validation_config.json` - validation contract and rule configuration.
- `requirements.txt` - Python libraries used by the notebook.

## Validation Method

The validation notebook applies the following checks:

- required-column and schema checks
- field completeness and type checks
- URL and domain validation
- publication timestamp validation
- short-title and short-content warnings
- known extraction/access-error text detection
- duplicate URL and duplicate text detection
- issue logging with stable rule IDs
- ACCEPT, WARNING, and QUARANTINE dispositions

## Validation Summary

- Input rows: 49,995
- Input columns: 45
- Total issues: 35
- Affected rows: 35
- ACCEPT rows: 49,960
- WARNING rows: 35
- QUARANTINE rows: 0

All detected issues are rule `TEXT_003`, severity `WARNING`. These rows contain text that may be a block, CAPTCHA, or access-error response.

## Disposition Policy

- **ACCEPT:** no row-level validation issue.
- **WARNING:** non-fatal quality issue requiring review.
- **QUARANTINE:** fatal issue such as missing required data or invalid URL.

The 35 warning rows were flagged for review, not removed by the base validation run.

## Validation Contract

- Required: `news_url_clean`, `title_clean`, `content_clean`
- Optional: `published_at_utc`, `author_clean`, `domain`, `scraped_at_utc`
- Minimum title length warning: 8 characters
- Minimum content length warning: 200 characters

## Sample Data Policy

The GitHub sample excludes full article content and contains metadata and validation outcomes only.

## Run Instructions

Run the notebook from the project folder:

```bash
pip install -r requirements.txt
jupyter notebook Data-Validation.ipynb
```
