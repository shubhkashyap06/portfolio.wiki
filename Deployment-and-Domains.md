# Deployment and Domains

## Vercel

The site deploys from `main` on Vercel's free tier. Vercel detects Vite on its own:

- Build: `npm run build` → `dist/`
- Every push to `main` creates a production deploy; other branches get preview URLs.

### `vercel.json`

```json
{
  "rewrites": [{ "source": "/((?!journey/).*)", "destination": "/index.html" }],
  "headers": [{ "source": "/assets/(.*)", "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }] }]
}
```

- **Rewrite:** every route except `/journey/*` serves the React app, so deep links like `/projects/killswitch` work on refresh.
- **Cache:** hashed files in `/assets` are cached for a year. Vite changes their names whenever their content changes, so this is safe.

### Build output (`vite.config.js`)

- React, ReactDOM and the scheduler go in their own `react` chunk. They change far less often than my content, so visitors keep them cached.
- `cssCodeSplit: false`: one CSS file.
- Target `es2020`.

## Domains

| Domain | Status |
| --- | --- |
| `portfolio-livid-beta-79.vercel.app` | Live |
| `shubhkashyap.is-a.dev` | Requested ([is-a-dev/register#66994](https://github.com/is-a-dev/register/pull/66994)); added in Vercel, waiting for the PR to merge |

### How the is-a.dev domain is wired

1. In Vercel → **Settings → Domains**, add `shubhkashyap.is-a.dev` (no `www` redirect).
2. Vercel asks for an A record and a TXT verification record, because the parent domain belongs to another Vercel account.
3. Both records go in the is-a.dev registry as `domains/shubhkashyap.json` (A → `216.198.79.1`) and `domains/_vercel.shubhkashyap.json` (TXT `vc-domain-verify=…`).
4. After the PR merges, click **Refresh** next to the domain in Vercel. It verifies and issues HTTPS automatically.

### Adding another domain later

Add it in Vercel, then point it at the main domain with a **permanent (308/301) redirect**, so search engines credit one address. Only print or share domains you're sure you'll keep renewing.

## Local commands

```bash
npm install
npm run dev       # http://localhost:5173
npm run build     # dist/
npm run preview   # serve dist/ locally
```
