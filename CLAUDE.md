# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**VAT** turns an exported Excel sales report into an e-Faktur CSV, without Microsoft Excel. Branding: the logo is a spreadsheet grid whose last column becomes an arrow; accent teal `#0F6B5E`; icons in `web/public/`.

It has two parts: `web/` (Vite + React + Tailwind on Netlify) and `server/` (Node 26 LTS + Fastify API in Docker on an Ubuntu server, reached through a Cloudflare Tunnel). There is no root package. Deployment, secrets and operations are in `DEPLOY.md`.

It replaced "Output VAT", an Electron desktop app that has been removed from the repo (its code is in git history, for example at tag `v1.3.0`). Comments that mention "the desktop app" refer to it. The engine reproduces its output byte for byte.

## Commands

- `server/`, using npm:
  - `npm run dev` starts tsx watch. Use `ACCESS_MODE=off` locally; it is the default when `NODE_ENV` is not production.
  - `npm test` runs node:test over `test/*.test.ts`. Run one file with `node --test --import tsx test/formula.test.ts`.
  - `npm run typecheck`, `npm run build` (tsc into `dist/`).
  - `PARITY_DATA_DIR=../../output-vat-db [PARITY_HISTORY_DIR=…] [PARITY_ONLY=<regex>] npm run parity` runs the parity harness against real historical Excel outputs. The data is private and lives outside the repo.
  - `docker build --target test .` builds an image that runs the tests and the parity harness inside Linux.
- `web/`: `npm run dev` (Vite on :5173, proxies `/api` to :8080), `npm run build`, `npx netlify-cli deploy --prod --build`.

## Architecture

- **Engine** (`server/src/engine/`) is a pure function. The desktop pipeline was: fill the template, have Excel recalculate it, then convert to CSV. Here the Excel step is replaced by a built-in formula evaluator.
  - `fill.ts` is a 1:1 port of the desktop `parseExcelTemplate`, quirks included.
  - `csv.ts` is a 1:1 port of the CSV step, using the same `node-xlsx` version. It parses only the second sheet because the template's Data sheet is about 16k columns wide.
  - `recalc.ts` evaluates every formula and stores the results as cached values.
  - `formula/` contains the parser and evaluator for exactly the functions the templates use: IF, COUNTIF, ISNUMBER, INDIRECT, ADDRESS, ROW, COLUMN, TEXT, MONTH, YEAR, CONCATENATE, TRIM, ROUND/ROUNDDOWN/ROUNDUP, SUM, plus the `%` operator.
- **Engine invariants:**
  - Anything unsupported throws `UnsupportedFormulaError`. Templates are dry-run at upload time, so a template that would diverge from Excel is rejected rather than producing wrong numbers. Never silently approximate.
  - Excel semantics that matter:
    - Text dates are parsed as DMY (`DATE_ORDER` in `formula/dates.ts`, verified against history).
    - Number → text conversion uses 15 significant digits.
    - A reference to a blank cell yields 0.
    - Text comparison ignores case.
    - ROUND works on the decimal value, not the binary one.
- `engine/exceljs-patches.ts` fixes an exceljs 4.4.0 bug that writes a wrong `<dimension>` after rows are cleared, which made SheetJS read empty CSVs. Excel used to hide the bug by re-saving the file. Keep the patch imported wherever workbooks are written.
- **Untrusted-input limits:**
  - `engine/zipguard.ts` inflates every zip entry under a hard cap before exceljs runs, because Buffers bypass the worker heap limit.
  - `csv.ts` refuses any value containing `;`, CR or LF, because the CSV has no escaping.
  - COUNTIF wildcards use a linear matcher, not a RegExp.
  - SUM is capped at 2M cells.
- **Workers:** conversions run in `worker/` threads with heap and time limits. Results are copied before transfer, because pooled Buffers can't be transferred on Node 24+. In dev, workers start through `dev-bootstrap.mjs` because workers ignore `--import tsx`.
- **Auth layers**, all enforced in `app.ts`'s onRequest hook:
  1. Cloudflare Access protects both hostnames.
  2. The Netlify edge function (`web/netlify/edge-functions/api.ts`) verifies the user's Access JWT itself, plus the `x-ovat-edge` shared secret that a Cloudflare Transform Rule adds. Only then does it attach the service token and forward the JWT as `X-User-Access-Jwt`. No cookies are forwarded.
  3. The API verifies both JWTs (`auth/access.ts`) and checks the Origin header on non-GET requests. The user's identity is the verified Access email, which must also be on `ALLOWED_EMAILS`. Users are auto-created by email (`auth/identity.ts`); there are no app passwords or sessions.
- **Web routing:** `/` is a public landing page (`pages/Landing.tsx`, no API calls). The app lives under `/app` (`BrowserRouter basename="/app"`), and Access protects only `/app` and `/api`. Sign-out goes to `/cdn-cgi/access/logout`.
- **Storage:** SQLite (`node:sqlite`, migrations in `db.ts`) plus AES-256-GCM encrypted files (`storage.ts`, AAD = kind/id/part).
- Admin tasks (`list-users`, `import-template`) go through `server/src/cli.ts`.
