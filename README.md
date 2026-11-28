<p align="center">
  <a href="https://amelu.org"><img src=".github/assets/amelu-logo.png" alt="Amelu" height="48" /></a>
</p>

<p align="center">
  <a href="https://ordnary.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/powered-by-ordnary-white.png" />
      <img src=".github/assets/powered-by-ordnary-dark.png" alt="powered by Ordnary" height="16" />
    </picture>
  </a>
</p>

<p align="center">
  <strong>Amelu has rebranded to <a href="https://yatega.cloud">Yatega Cloud</a>.</strong>
</p>

> [!IMPORTANT]
> **This repository is archived.** Amelu is now [Yatega Cloud](https://yatega.cloud), and development continues at [github.com/yatega/app](https://github.com/yatega/app). This repository is kept for reference only and is no longer updated. Existing Amelu accounts, mailboxes and domains moved over; sign in at [console.yatega.com](https://console.yatega.com).

<p align="center">
  <img src="https://img.shields.io/badge/status-archived-6e7781" alt="Status: archived" />
  <a href="https://github.com/ordnary-com/amelu/actions/workflows/go.yml"><img src="https://github.com/ordnary-com/amelu/actions/workflows/go.yml/badge.svg" alt="Go" /></a>
  <a href="https://github.com/ordnary-com/amelu/actions/workflows/edge-worker.yml"><img src="https://github.com/ordnary-com/amelu/actions/workflows/edge-worker.yml/badge.svg" alt="Edge Worker" /></a>
  <img src="https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white" alt="Go 1.26" />
  <img src="https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white" alt="Angular 22" />
  <img src="https://img.shields.io/badge/mail-Stalwart-4B5563" alt="Stalwart" />
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/license-source--available-0051fe" alt="License: source-available" /></a>
</p>

<p align="center">
  <a href="https://yatega.cloud">Yatega Cloud</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/yatega/app">Current repository</a>
  &nbsp;·&nbsp;
  <a href="#security">Security</a>
</p>

---

Amelu gives businesses and individuals mailboxes on their own domain with
real IMAP, POP3 and SMTP, a branded webmail, and a dashboard that walks you
through DNS. The mail itself is handled by [Stalwart](https://stalw.art), an
open-source mail server we run ourselves in the EU; Amelu is everything
around it.

## What it does

- **Domains:** add a domain, see which DNS records are right and which are
  missing, and fix them in one click at providers that support Domain
  Connect.
- **Mailboxes and addresses:** mailboxes with their own limits, aliases,
  domain aliases, catch-all recipients, Bcc captures, pattern rewrites and
  CSV import and export.
- **Spam filtering:** on by default, with adjustable strictness and allow and
  block lists per domain.
- **Webmail:** Roundcube on `webmail.amelu.org`, or on the customer's own
  hostname with their name, logo and colour.
- **Organizations:** teammates, an activity log, API keys and billing through
  Stripe.
- **Any mail client:** it's plain IMAP, POP3 and SMTP, with autoconfig for the
  common clients.

## How it's built

```
app.amelu.org  ─┐
                ├─> api.amelu.org (edge Worker) ─> Go API (Cloudflare Container) ─┬─> Postgres (pg1-nbg)
webmail.amelu.org ─> Roundcube on marduk                                         └─> Stalwart on marduk
```

| Part | Where | What |
|---|---|---|
| `frontend/` | Worker `amelu-beta` on `app.amelu.org` | The dashboard: Angular 22 (standalone, signals) and Tailwind v4 |
| `backend/` | Cloudflare Container behind the edge Worker | Go API, stdlib `net/http`, Postgres via `pgx`, no framework, no ORM |

The edge Worker, the queues and workflows, the webmail Worker, mail client
autoconfig, the status page and the mail server scripts run the same
platform but are not part of this repository.

Postgres holds accounts, domains and billing. Mail lives only in Stalwart's
own store on **marduk**, the mail server, and never in Postgres.

### Sending network

Outgoing mail leaves marduk from dedicated addresses, split into pools so new
domains can't hurt the reputation of established ones.
Customers see the list on the dashboard's Sending IPs page.

The sending addresses come from Ordnary's block **89.106.70.0/24 on
AS218905**, announced by Ordnary's routers and carried to marduk over
WireGuard. The routers, the tunnels and the failover on marduk are
documented and configured in the `ordnary-infra` repo (`network/`), not here.

## Running it locally

You need Node 20+ (see `.nvmrc`), pnpm 9, Go 1.26+ and a PostgreSQL database.

```bash
pnpm install
cp backend/.env.example backend/.env   # fill in DATABASE_URL and the Stalwart settings
pnpm dev        # Go API on :8081 and the dashboard on :4200, /api proxied to :8081
```

Migrations are `.sql` files in `backend/internal/db/migrations/`, embedded
with `go:embed` and applied when the API starts. Optional integrations
(Domain Connect, mail relay, Stripe, Ordnary sign-in) report themselves as
unavailable when their settings are missing, instead of stopping the API.

> **Careful:** a local `.env` usually points at the production Stalwart.
> Mailboxes and domains you create or delete locally change for real, so keep
> `SENDING_LIMITS_SYNC=off`.

Tests:

```bash
cd backend && go vet ./... && go test ./...
```

## Deploying

| What | How |
|---|---|
| Dashboard (`app.amelu.org`) | `pnpm deploy:frontend` from the repo root |

The API and edge Worker are deployed from outside this repository.

## Security

- **Sign-in** goes through the customer's Ordnary account, so two-step
  verification and passkeys come from there. Amelu itself stores no account
  passwords.
- **Sessions** are server-side. The cookie carries a random token and only its
  SHA-256 hash is stored; it's `HttpOnly`, `Secure` and `SameSite=Lax`. API
  keys can't create further keys or change the account.
- **Nothing internal is public.** The Go API has no public listener, Postgres
  and Stalwart's admin API aren't exposed, and each hop is authenticated on
  its own: the edge signs requests to the API (HMAC), background jobs use a
  separate secret, and Stripe webhooks are verified before anything happens.
  Logs redact credentials and never include request bodies.

Report security issues to **abuse@ordnary.com**, not in a public issue.

## Contributing

Issues and pull requests are welcome. Read `AGENTS.md` first: no backend
framework, no ORM, and new pages and endpoints follow the closest existing
one. Contributing means you agree to the terms in
[`LICENSE.md`](LICENSE.md#4-contributions).

## License

Amelu is source-available, not open source in the OSI sense. The code is
public so you can read it, see how Amelu works and contribute improvements
back. The terms are in [`LICENSE.md`](LICENSE.md); for anything beyond them,
email notices@ordnary.com.
