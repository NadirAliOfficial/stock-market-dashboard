# Stock Market Data Analysis Dashboard

Interactive dashboard for visualizing and analyzing stock market data — built with Streamlit, Matplotlib and Seaborn.

## Description
This repository provides a Streamlit‑based web application that fetches historical stock data from Yahoo Finance and visualizes it. Users can select a ticker symbol and date range to view price charts with 50‑day and 200‑day simple moving averages, daily returns distribution, rolling volatility, and a statistical summary of the data.

## Features
- Historical price chart from Yahoo Finance with 50/200-day simple moving averages
- Daily returns distribution and 20-day rolling volatility
- Statistical summary of the selected date range
- Input validation with clear errors for empty symbols, bad date ranges and unknown tickers

## Requirements
The project relies on the following Python packages (see `requirements.txt`):
- pandas
- numpy
- matplotlib
- seaborn
- streamlit
- yfinance

## Installation
```bash
pip install -r requirements.txt
```

## Configuration
No environment variables are required for this application. All configuration is performed through the Streamlit sidebar.

## Usage
```bash
streamlit run stock_analysis.py
```
Open `http://localhost:8501` in your browser.

## Project Structure
```
.
├── .gitignore          # Git ignore rules
├── LICENSE             # MIT license
├── README.md           # Project documentation
├── requirements.txt    # Python dependencies
└── stock_analysis.py   # Streamlit application source code
```

## License
MIT
