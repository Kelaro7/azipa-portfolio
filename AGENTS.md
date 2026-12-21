# AGENTS.md

Shared project knowledge for agents working on this repo. Read this file and `docs/` before changing code. Do not rely on chat memory for routes, env vars, or commands.

## Project

Personal portfolio for András Czipa. Production site: [https://azipa.hu](https://azipa.hu) (Vercel project `azipa`; apex redirects to `www.azipa.hu`). Also served at [https://azipa.vercel.app](https://azipa.vercel.app).

Single-page React app with English and Hungarian i18n. Contact form and resume download use Vercel serverless functions in `api/`.

## Stack (verified)

- Vite (`rolldown-vite` 7.1.14) + React 19 + TypeScript
- i18next / react-i18next (`src/locales/en.json`, `src/locales/hu.json`)
- Vercel Node functions: `api/send-email.ts`, `api/resume.ts` (helpers in `lib/`)
- Deployed on Vercel; SPA rewrites live in `vercel.json`

## Commands

From the repo root (`package.json`):

- `npm run dev` — Vite dev server
- `npm run build` — production build (`vite build`)
- `npm run lint` — ESLint (`eslint .`; config currently targets `**/*.{js,jsx}`)
- `npm run preview` — preview the production build

`package.json` has no `test` script.

`npm run dev` serves the SPA and a local `/api/resume` middleware in `vite.config.js`. `/api/send-email` is not implemented in the Vite dev server; it runs as a Vercel function.

## Git and PRs

- Default branch: `main`
- Open a pull request targeting `main`. Do not change production without owner approval.
- Never commit secrets, `.env`, `.env.local`, or credential values. `.env.example` is the only env file that belongs in git.

## Multi-location config

When a key or config value lives in more than one place, update every location in the same change:

- Resume PDF `andras_czipa_resume_frontend.pdf`: `private/` file, `src/config/contact.ts`, `api/resume.ts`, `vite.config.js`, `vercel.json` (`includeFiles`), `.env.example`, `README.md`
- Turnstile site key: `VITE_TURNSTILE_SITE_KEY` in `.env.local` / Vercel, `.env.example`, `src/components/ContactModal.tsx` (env read + Cloudflare test-key fallback), `README.md`
- Turnstile secret: `TURNSTILE_SECRET_KEY` in `.env.local` / Vercel, `.env.example`, `lib/turnstile.ts`, `README.md`
- Gmail: `GMAIL_USER` and `GMAIL_APP_PASSWORD` in `.env.local` / Vercel, `.env.example`, `api/send-email.ts`, `README.md`
- Contact submit delay `MIN_SUBMIT_MS` (`3000`): `src/components/ContactModal.tsx` and `api/send-email.ts`
- Nav section ids: `NAV_SECTION_IDS` in `src/Sections/utils.ts`, plus matching ids in `src/App.tsx` and `src/components/Navbar.tsx`
- UI copy: both `src/locales/en.json` and `src/locales/hu.json`

## Docs-as-code

If you change routes, serverless endpoints, or env vars, update `docs/` in the same PR (especially `docs/00-overview.md` and `docs/09-env-and-ops.md`).

## Where to look

- Docs index: `docs/README.md`
- Frontend: `src/` (`App.tsx`, `Sections/`, `components/`, `i18n/`, `locales/`)
- Serverless: `api/`; shared helpers: `lib/`
- Resume file (not a public static asset): `private/andras_czipa_resume_frontend.pdf`
- Static assets: `public/`
- Deploy and routing: `vercel.json`, `vite.config.js`
- Env template: `.env.example`
