# KAVORA API (prototype)

Deployed Worker: https://kavora-api.finvault11.workers.dev
Database: `kavora-db` (Cloudflare D1)

## Routes
- `GET /health` — service health and free-play mode.
- `GET /api/catalog` — demo catalogue.
- `POST /api/demo/start` — creates a 7-day demo session and sets an HttpOnly cookie; grants 1,000 virtual credits.
- `GET /api/demo/balance` — reads server-side demo balance.
- `POST /api/demo/spin` — body `{"stake":10}`; accepts demo stakes of 10, 25, or 50 credits, generates the result on the server, and updates the D1 balance and ledger.
- `POST /api/demo/spend` — body `{"amount":10}`; legacy demo-only debit endpoint (1–100 virtual credits).

All balances are virtual, have zero cash value, and cannot be deposited, withdrawn, transferred, or redeemed. The website slot interface uses the server-side `/api/demo/spin` route; the browser no longer calculates or stores the authoritative balance.

This API is a prototype foundation, not a production gambling system. Real-user authentication, admin authorization, rate limiting, stronger abuse controls, comprehensive transaction/audit consistency tests, and full game settlement review remain necessary before public production use. No real-money features are enabled.
