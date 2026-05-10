# Financial News Sentiment Analysis (FNSPID)

## Project Overview

This project builds a predictive analytics pipeline for Nova Financial Solutions to quantify the relationship between financial news sentiment and stock price movements for AAPL, AMZN, GOOG, META, and NVDA.

## Repository Structure

- `notebooks/`: EDA and Technical Analysis
- `src/`: Core logic and helper functions
- `data/`: Raw data (excluded from Git)
- `.github/workflows/`: CI/CD configuration

## Key Features

- **NLP Topic Modeling:** Used LDA to identify recurring themes in 50k+ headlines.
- **Technical Indicators:** Computed SMA, RSI, and MACD for five major tech stocks.
- **CI/CD:** Automated testing via GitHub Actions.

## Installation

`pip install -r requirements.txt`
