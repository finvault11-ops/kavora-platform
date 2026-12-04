# Architecture decisions

## First release
Static HTML, CSS and JavaScript. No backend, no personal data collection, no payments, no odds, and no real-money functionality.

## Planned evolution
- Customer web: React + TypeScript when application complexity warrants it
- API: TypeScript service on Cloudflare Workers or a managed application host
- Database: PostgreSQL (Supabase for development)
- Security edge: Cloudflare
- Source control: GitHub
- Admin: separate application with server-enforced roles and MFA

## Trust boundaries
- Demo credits are virtual and have no cash value.
- Browser local storage is only for prototype convenience; it is not authoritative accounting.
- Production demo balances must be server-authoritative.
- Real-money accounts and ledgers must be isolated from demo data and disabled until legal and technical approval.
- Never put provider or payment secrets in browser code.
