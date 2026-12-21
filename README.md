# SentiStock

A real-time stock watchlist web app with AI-assisted sentiment analysis, built to help users follow tickers, company context, and market signals in one place.

**Live demo:** https://abbas-lokhandwala.github.io/SentiStock
**Backend:** [SentiStock-backend](https://github.com/Abbas-Lokhandwala/SentiStock-backend)

## Features
- Watchlist for tracking stocks with historical pricing trends
- Interactive price charts (Chart.js)
- AI-generated company overviews and sector insights
- News sentiment analysis that flags bullish / bearish signals

## Tech stack
- **Frontend:** React, React Router, Chart.js / react-chartjs-2
- **Backend:** Django + PostgreSQL (separate repo, linked above)
- **APIs / ML:** OpenAI API, MarketStack, Keras CNN-LSTM sentiment model

## Run locally
```bash
npm install
npm start
```
Then open http://localhost:3000. The frontend expects the SentiStock-backend API to be running for live data and sentiment results.

## Notes
This is a personal project for learning and portfolio purposes, not financial advice.
