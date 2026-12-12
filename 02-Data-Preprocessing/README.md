# 02 - Data Preprocessing

## Project Phase

This folder documents the Data Preprocessing phase of the LimeoX news article project.

## Uploaded Files

- `Preprocessing.ipynb` - cleaned, code-only notebook for the preprocessing pipeline.
- `preprocessing_sample_10.csv` - metadata-only sample containing exactly 10 rows.
- `news_preprocessing_summary.json` - complete preprocessing counts and quality results.
- `preprocessing_config.json` - preprocessing settings and transformation documentation.
- `requirements.txt` - Python libraries used by the notebook.

## Preprocessing Method

The preprocessing pipeline performed the following operations:

- standardization of source column names
- merging equivalent title, author, content, date, and URL columns
- missing-value normalization
- whitespace and Unicode normalization
- HTML tag removal and HTML entity decoding
- URL cleaning and domain extraction
- ISO-style publication timestamp conversion
- title and content length checks
- exact row, URL, and text duplicate detection
- page/paywall indicator detection
- clean, review, and rejection dataset exports

## Dataset Summary

- Input rows: 49,995
- Clean rows: 49,995
- Rows needing review: 35
- Rejected rows: 0
- Critical rows: 0
- Exact duplicate rows: 0
- Duplicate URL rows: 0
- Duplicate text rows: 0
- Invalid or missing URLs: 0
- Missing titles: 0
- Missing publication times: 0
- Missing authors: 0
- Missing content: 0

## Quality Results

The main URL, title, author, content, and publication fields were complete for all 49,995 rows.

The 35 review rows were identified through quality flags such as short content, short titles, missing/invalid publication timestamps, or possible block/paywall text. They were not automatically rejected.

## Sample Data Policy

The GitHub sample contains only article metadata:

- cleaned title
- cleaned author
- cleaned URL
- published timestamp
- published year
- domain
- review/rejection flags

Full article `content` text is not included because public reuse rights for the original article text have not been confirmed.

## Run Instructions

Run the notebook from the `02-Preprocessing` project folder:

```bash
pip install -r requirements.txt
jupyter notebook Preprocessing.ipynb
```
