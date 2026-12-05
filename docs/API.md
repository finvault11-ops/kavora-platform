# KAVORA API (prototype)

Deployed Worker: https://kavora-api.finvault11.workers.dev
Database: `kavora-db` (Cloudflare D1)

## Routes
- `GET /health` — service health and free-play mode.
- `GET /api/catalog` — demo catalogue.
- `POST /api/demo/start` — creates a 7-day demo session and sets an HttpOnly cookie; grants 1,000 virtual credits.
- `GET /api/demo/balance` — reads server-side demo balance.
- `POST /api/demo/spend` — body `{"amount":10}`; spends 1–100 virtual credits.

All balances are virtual, have zero cash value, and cannot be deposited, withdrawn, transferred, or redeemed. This API is a prototype foundation, not a production gambling system. Authentication for real users, admin authorization, rate limiting, audit review, and full game settlement still need implementation before public production use.