# FixerRent — Case Study

**Live product:** [app.fixerrent.com](https://app.fixerrent.com) · **Founder:** Charles Narh Nortey

---

## The problem

In Ghana, most small landlords still collect rent in cash or via personal Mobile Money
numbers, then reconcile everything manually — notebooks, WhatsApp messages, memory.
Tenants have no payment history, landlords have no financial records, and disputes
are settled by argument. Property management software exists, but it's built for
Western markets: priced in dollars, assuming bank transfers, and ignoring Mobile Money —
the rails Ghana actually runs on.

## What I built

FixerRent is a property management and rent-collection platform for Ghanaian landlords.
Tenants pay rent into a wallet by Mobile Money; landlords track properties, tenants,
invoices, and move-in/move-out workflows from a dashboard — with automated SMS
reminders and full payment records.

### Features

- **Mobile Money rent collection** — tenants top up a wallet and pay rent, deposits,
  and fees directly from the app; landlords get paid out to their own MoMo number
- **Property & tenant management** — multiple properties, per-property staff access
  roles, tenant portals, move-in/move-out checklists with itemized records
- **Invoicing & reminders** — automated rent invoices, SMS/email payment reminders,
  and late-payment tracking
- **Maintenance-fund ledger** — per-property reserve accounting for repairs
- **Agent & video tools** — listing pages and an AI-assisted property video maker
  so landlords can market units themselves
- **Mobile app** — React Native (Expo) client for iOS and Android
- **Subscription tiers** — Starter / Growth / Pro annual plans

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, SQLAlchemy |
| Database | SQLite with automated verified backups |
| Payments | Hubtel — collections & disbursements across MTN MoMo, Vodafone Cash, AirtelTigo |
| Notifications | SMS & email via Hubtel |
| Mobile | React Native / Expo |
| Infra | Ubuntu VPS, Nginx, Gunicorn, Docker |
| Frontend | Jinja2 templates, Tailwind CSS |

## Security

- OTP-verified tenant logins; signed, rotating mobile API tokens
- CSRF protection, rate limiting, and account lockouts
- Payment webhooks cryptographically verified (HMAC)
- Automated daily database backups with restore verification

## Traction (real numbers)

| Metric | Figure |
|---|---|
| Landlords on platform | 78 |
| Tenants | 34 |
| Rent payments recorded | GHS 208,613 |
| — collected through platform wallets | GHS 47,657 (68 payments) |
| Tenant wallet top-ups | GHS 49,225 |
| Paid out to landlords | GHS 47,434 (218 withdrawals) |

The platform-vs-manual split is deliberate transparency: most early landlords record
rent collected offline, and the product is designed to convert that volume onto
Mobile Money rails over time.

## What I'd highlight in an interview

- **Payments are the hard part** — MoMo collections, webhook verification,
  disbursements, wallet accounting, and reconciliation, all in production
- **Solo ownership end-to-end** — product, payments compliance, security hardening,
  mobile app, and ops
- **Local-market fit** — built for how Ghanaian landlords actually work, not a
  reskinned Western SaaS
