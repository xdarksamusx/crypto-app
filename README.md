# Crypto Dashboard

A crypto pricing and portfolio app built with Next.js, React, TypeScript, and Firebase.

**Live:** https://crypto-app-ehxi.vercel.app

![Screenshot of the crypto dashboard](screenshot.png)

## What it does
- Price charts for 7 time ranges: 1D, 7D, 14D, 1M, 3M, 1Y, and 5Y
- Portfolio tracker where you add and remove assets
- Investment calculator

## The problem I solved
CoinGecko's free API allows only 5 calls per minute, which is too low to load charts on every visit. I stored roughly 10,000 price data points in Firebase and serve all 7 chart ranges from there, so the browser makes 0 CoinGecko requests.

## Performance
Desktop Lighthouse performance scores of about 80 to 100 across the app's pages.

## Tech stack
Next.js, React, TypeScript, Firebase, CoinGecko API, deployed on Vercel.

## Run locally
npm install
npm run dev
Then open http://localhost:3000
