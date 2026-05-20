# Noble-meeting

Noble Pay **Admin** dashboard (React + Vite + TypeScript + MUI). Connects to the Noble Pay Admin API for login, user search, and KYC review.

## Prerequisites

- Node.js 20+ recommended
- NPM

## Setup

```bash
npm install
```

Copy `.env.example` to `.env.development` (or `.env.local`) and set the API base URL:

```bash
# Example — use your server root, no trailing slash required
VITE_API_BASE_URL=https://your-api-host:3000
```

## Build

```bash
npm run build
```

Output is written to `dist/` (ignored by git).

## Development

```bash
npm run dev
```

## Scripts

| Command        | Description              |
| -------------- | ------------------------ |
| `npm run dev`  | Vite dev server          |
| `npm run build`| Production build + `tsc` |
| `npm run lint` | ESLint                   |

## Deploy

Production output is static files in `dist/` after `npm run build`.

- **Vercel / Netlify / Cloudflare Pages:** connect the repo, set **build command** `npm run build`, **output directory** `dist`, and add `VITE_API_BASE_URL` (or `VITE_AUTH_BASE_URL`) in the host’s environment UI — **do not** bake secrets into the client; only the public API base URL is needed here.
- **Any static host:** upload the contents of `dist/` (SPA: configure fallback to `index.html` for client-side routes).
