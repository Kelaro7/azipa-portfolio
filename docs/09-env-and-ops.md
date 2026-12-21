# Env and ops

## Commands

From `package.json`: `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`. There is no `test` script.

Copy `.env.example` to `.env.local` for local development. On Vercel, set the same keys in the project dashboard. Never commit real values.

## Environment variables

| Variable | Used by | Purpose |
|---|---|---|
| `GMAIL_USER` | `api/send-email.ts` | Gmail SMTP user; also the From/To address |
| `GMAIL_APP_PASSWORD` | `api/send-email.ts` | Gmail app password |
| `VITE_TURNSTILE_SITE_KEY` | `src/components/ContactModal.tsx` | Cloudflare Turnstile site key (client) |
| `TURNSTILE_SECRET_KEY` | `lib/turnstile.ts` | Cloudflare Turnstile secret (server) |

If `VITE_TURNSTILE_SITE_KEY` is unset, the contact modal falls back to Cloudflare’s public test site key `1x00000000000000000000AA`. Matching test keys are documented in `.env.example`.

Vercel project `azipa` currently defines these four keys. `GMAIL_*` target development, preview, and production. Turnstile keys target preview and production.

## Serverless endpoints

### `POST /api/send-email` (`api/send-email.ts`)

JSON body: `name`, `email`, `subject`, `message`, `turnstileToken`, `elapsedMs`, optional honeypot `website`.

Checks, in order: method POST; honeypot (returns success without sending); rate limit 5 requests / hour / IP (`lib/rate-limit.ts`); `elapsedMs` ≥ 3000; Turnstile verify; required fields and email format. Sends mail via `smtp.gmail.com:465`.

### `GET /api/resume` (`api/resume.ts`)

Rate limit 10 requests / hour / IP. Reads `private/andras_czipa_resume_frontend.pdf` and returns it as an attachment. `vercel.json` includes that file in the function bundle.

Rate-limit state is an in-memory `Map` per function instance.

## Local vs production

- Local `npm run dev`: Vite serves the SPA. `vite.config.js` implements `GET /api/resume` only. It does not run `POST /api/send-email`.
- Production: Vercel runs both `api/` handlers. Node version on the Vercel project is `22.x`.

## Resume file

Place the PDF at `private/andras_czipa_resume_frontend.pdf`. The filename is also set in `src/config/contact.ts`, `api/resume.ts`, `vite.config.js`, and `vercel.json`. The file is not served from `public/`.

## Deploy

Vercel project `azipa`, framework Vite. Production domains: `azipa.hu` (redirects to `www.azipa.hu`), `www.azipa.hu`, `azipa.vercel.app`. Git default branch is `main`. Do not change production without owner approval.
