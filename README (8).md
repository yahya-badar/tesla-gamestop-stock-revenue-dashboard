# Tesla & GameStop Stock–Revenue Dashboard

Extracting and visualizing historical stock price and quarterly revenue data for **Tesla (TSLA)** and **GameStop (GME)**, combining data collected via the `yfinance` API and web scraping with `BeautifulSoup`.

## Overview

As part of a data extraction and visualization exercise, this project builds a simple financial dashboard comparing each company's stock price movement against its revenue trend over time. It demonstrates two common data-collection approaches used in data science workflows:

1. **API-based extraction** — pulling historical share price data with the `yfinance` Python library.
2. **Web scraping** — extracting quarterly revenue figures from HTML pages using `requests` and `BeautifulSoup`.

## What's inside

- Extracts historical stock price data for TSLA and GME using `yfinance.Ticker().history()`
- Scrapes and parses quarterly revenue tables from HTML pages
- Cleans revenue data (removes `$`, commas, and null values)
- Builds a two-panel dashboard (stock price + revenue) for each company using `matplotlib`

## Tech stack

- Python
- pandas
- yfinance
- requests
- BeautifulSoup (bs4)
- matplotlib

## Example output

Each dashboard displays:
- **Top panel:** historical share price over time
- **Bottom panel:** historical quarterly revenue over time

## How to run

```bash
pip install yfinance bs4 pandas matplotlib
jupyter notebook Revenue_Data_and_Building_a_Dashboard.ipynb
```

Run all cells top to bottom. The notebook fetches live stock data and scrapes revenue tables, so an internet connection is required.

## Notes

This project was built as part of an applied data science exercise on data extraction techniques. The `make_graph` function limits plotted data through mid-2021 to align with the revenue dataset used in the original exercise.
