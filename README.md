> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# QuantDesk (Open Source Edition)

An open-source branch of an A-share call-auction short-term stock selection workbench. The UI exposes only three entry points: **Today’s Workspace**, **Selection Log**, and **Settings**. It does not include a backtesting research entry.

The system is intended for research and record-keeping. It does not connect to brokers, does not place orders automatically, and does not prefill or guarantee strategy returns.

## What the Open Source Edition Does

- After the morning call auction snapshot is ready, click “Start Screening” in the workspace.
- Run **C** (composite score ranking) and **D** (nine-tier weighted ranking) against the same stored 09:25 snapshot.
- View both lists side by side in the comparison area; results are not written to the official ledger.
- View past runs in Selection Log; configure Tushare / 扶摇 credentials and basic parameters on the Settings page.

## Features Explicitly Not Included

- Backtesting research (menus, pages, and API are unavailable; source code remains in place to avoid breaking stock-selection dependencies)
- Factor research, data health, and rule description menus

## Accounts and Authentication

- No third-party OAuth dependency
- Create an administrator on first access; the first local account automatically gets the `admin` role
- After initialization, public registration is disabled by default (`ALLOW_REGISTRATION=false`)
- Passwords are hashed with Node.js `scrypt` and a random salt

## Tech Stack

- React 19, TypeScript, Vite, Tailwind CSS
- Hono, tRPC, Zod, Drizzle ORM, MySQL
- Node.js 20 or 22

## Local Startup

```bash
cp .env.example .env
# 填写 DATABASE_URL、APP_SECRET、CREDENTIAL_SECRET
npm ci
npm run db:migrate
npm run build
npm start
```

Development mode: `npm run dev` (default port 3000).

## Common Commands

| Command | Purpose |
| --- | --- |
| `npm run check` | TypeScript type checking |
| `npm run test` | Unit tests |
| `npm run build` | Build frontend and server |
| `npm start` | Start production server |

## Security

- The repository does not contain a real `.env`, databases, logs, or plaintext API keys
- Do not write Tushare / 扶摇 tokens into Git; save them encrypted on the Settings page
- Generate `APP_SECRET` and `CREDENTIAL_SECRET` with `openssl rand -hex 32` respectively
- Deployment instructions are in `docs/部署说明.md` and `docs/Hostinger部署说明.md`
- See `docs/OPEN-SOURCE-REPORT.md` for privacy and scope notes before open-sourcing

## Constraints

- Do not change the official 09:26 C pinned ranking criteria (`C_RANKING_PINS`)
- In the open-source edition, the morning button writes comparison results, not `runs.official`
- Run the scheduler as a single instance; for PM2, use fork mode with `instances: 1`

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
