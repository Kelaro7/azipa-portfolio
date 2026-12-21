# Overview

Personal portfolio SPA. Production: [https://azipa.hu](https://azipa.hu).

## Stack

- Vite + React 19 + TypeScript (`package.json`, `vite.config.js`)
- CSS in `src/index.css` (no CSS framework)
- i18n: `en` and `hu` via i18next (`src/i18n/`, `src/locales/`)
- Vercel Analytics (`@vercel/analytics` in `src/App.tsx`)
- Serverless API under `api/`

## Frontend

`src/main.tsx` mounts `src/App.tsx`. The page is one scrollable layout with section ids:

`about`, `skills`, `projects`, `experience`, `education`, `certifications`

Defined in `NAV_SECTION_IDS` (`src/Sections/utils.ts`) and rendered from `src/App.tsx` / `src/components/Navbar.tsx`.

Language URLs use `/en` and `/hu` (`src/i18n/language.ts`). Preference is also stored in `localStorage` key `portfolio-lang`. First visit shows `LanguagePickerModal`.

Client calls:

- `POST /api/send-email` from `src/components/ContactModal.tsx`
- `GET /api/resume` from `src/utils/downloadResume.ts`

`vercel.json` rewrites `/api/(.*)` to the matching function and all other paths to `/index.html`.

## Directories

| Path | Role |
|---|---|
| `src/` | React UI, i18n, contact/resume client helpers |
| `api/` | Vercel serverless handlers (`send-email.ts`, `resume.ts`) |
| `lib/` | Rate limit and Turnstile verification used by `api/` |
| `public/` | Static images and favicon |
| `private/` | Resume PDF served only through `/api/resume` |
| `vercel.json` | Function file include + SPA/API rewrites |
| `vite.config.js` | React plugin + local `/api/resume` middleware |

## Content sources

- Section copy: `src/locales/en.json`, `src/locales/hu.json`
- Experience/project/skill metadata: `src/Sections/utils.ts`
- LinkedIn URL, resume filename, phone href: `src/config/contact.ts`
