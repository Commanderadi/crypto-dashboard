# Crypto Dashboard

Live cryptocurrency dashboard: market data, interactive price charts, a news-sentiment API, and a personal watchlist and portfolio behind JWT login.

**Live:** [intelicrypto.netlify.app](https://intelicrypto.netlify.app) (frontend on Netlify, API on Render's free tier, so the first request after idle can take ~30 s)

## Features

- **Market overview**: top 50 coins by market cap from the CoinGecko API, with search, sorting and pagination. The server caches the coin list for 5 minutes to stay under CoinGecko's rate limits.
- **Coin detail pages**: price, market cap, volume, supply and 24h change, plus a Chart.js price chart with 1D / 7D / 30D / 1Y / All ranges.
- **News + sentiment API**: endpoints that fetch the latest headlines for a coin from NewsAPI and score them with the AFINN-based `sentiment` library (positive / neutral / negative).
- **Accounts**: register and log in with bcrypt-hashed passwords and JWT (1-day expiry). Protected routes for a per-user **watchlist** and **portfolio**.
- **Dark / light theme**, saved in the browser.

## Stack

| Layer | Tech |
|-------|------|
| Frontend | React, TypeScript, React Router, Chart.js, Tailwind CSS, Axios |
| Backend | Node.js, Express 5, JWT, bcryptjs |
| Data | CoinGecko API (market data), NewsAPI (headlines) |
| Hosting | Netlify (client), Render (API) |

## Project structure

```
client/   React + TypeScript frontend
server/   Express API
  routes/coin.js    coin list (cached), details, history, news, sentiment
  routes/user.js    register, login, watchlist, portfolio (JWT-protected)
ml/       Experimental CatBoost prototype (see below)
```

## API

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/api/coins/list` | Top 50 coins by market cap (5-min cache) |
| GET | `/api/coins/:id` | Coin details and market data |
| GET | `/api/coins/:id/history?days=30` | Price history for charts |
| GET | `/api/coins/:id/news` | Latest 5 headlines |
| GET | `/api/coins/:id/sentiment` | Average headline sentiment score + label |
| POST | `/api/user/register` · `/api/user/login` | Create an account / get a JWT |
| GET / POST / DELETE | `/api/user/watchlist` | Manage watchlist (auth required) |
| GET / POST / DELETE | `/api/user/portfolio` | Manage portfolio holdings (auth required) |

## Run locally

```bash
git clone https://github.com/Commanderadi/crypto-dashboard.git
cd crypto-dashboard

# API
cd server
npm install
# create server/.env (never commit it):
#   NEWS_API_KEY=your_newsapi_key
#   JWT_SECRET=any_long_random_string
node index.js          # http://localhost:5000

# Frontend (new terminal)
cd client
npm install
npm start              # http://localhost:3000
```

The client points to the deployed API in `client/src/services/api.ts`. Change `baseURL` to `http://localhost:5000/api` to use your local server.

## Limitations and next steps

- Show news and sentiment on the coin detail page (the endpoints are ready).
- Users, watchlists and portfolios are kept **in memory**, so they reset when the server restarts. Next step: move them to PostgreSQL or MongoDB.
- `ml/` holds an **early CatBoost prototype** trained on sample data. It isn't connected to the app and isn't a real forecasting model.
- There are draft routes for Gemini-based portfolio analysis and simple rule-based transaction flags, but they aren't wired into the app yet.

## License

MIT
