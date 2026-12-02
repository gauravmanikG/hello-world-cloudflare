# Hello World on Cloudflare (free plan)

A one-page static site (HTML + CSS) for practising Cloudflare deployment.

```
deploy/
├── public/            <- the website (this is what gets deployed)
│   ├── index.html
│   └── style.css
├── server.js          <- local preview server (Node, no dependencies; NOT deployed)
├── wrangler.jsonc     <- Cloudflare config: "serve ./public as static assets"
├── package.json       <- npm scripts + wrangler dev dependency
└── .gitignore
```

## Run locally

```bash
npm install          # first time only
npm start            # plain Node server  -> http://localhost:3100
npm run dev          # Cloudflare's local emulator -> http://localhost:8787
```

If port 3100 is busy: `$env:PORT=4000; npm start` (PowerShell).

## Option A: deploy from your terminal with Wrangler (fastest)

```bash
npx wrangler login   # opens browser, sign in / sign up (free), click "Allow"
npm run deploy       # uploads ./public
```

You get a URL like `https://hello-world-cloudflare.<your-subdomain>.workers.dev`.
The first time, Wrangler asks you to pick a workers.dev subdomain.

To update: edit files in `public/`, then `npm run deploy` again.

## Option B: auto-deploy from GitHub (CI/CD)

1. Push this folder to a new GitHub repo:
   ```bash
   git init
   git add .
   git commit -m "Hello world site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Import a repository**
   → connect GitHub → choose the repo.
3. Build settings: build command empty (or `npm install`), deploy command `npx wrangler deploy`.
4. Click **Deploy**. Every `git push` to `main` now redeploys automatically.

## Option C: drag-and-drop (no tools)

Dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets** →
name the project → drag the `public` folder in → **Deploy**.
URL: `https://<project-name>.pages.dev`.

## Optional: custom domain

Only if you own a domain added to Cloudflare: open the Worker/Pages project →
**Settings → Domains & Routes → Add → Custom domain**.

## Free plan notes

- Static assets are free and requests for them are unlimited.
- Free plan file limits: up to 20,000 files, 25 MiB each. This site is under 1 KB.
- Delete a practice deploy: dashboard → the project → **Settings** → **Delete**.
