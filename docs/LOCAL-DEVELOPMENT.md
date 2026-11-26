# Set up Mosaic

[Project overview](../README.md) · [Backend setup](../backend/README.md) · [Implementation](IMPLEMENTATION.md)

This guide covers a fresh clone, local development and GitHub Pages deployment. Run commands from the repository root—the folder containing `package.json`.

## Choose your setup

| Goal | Requirements |
| --- | --- |
| Try the existing app | Open [Mosaic](https://anonymousxbelle.github.io/mosaic/); no installation required. |
| Run the interface and tests | Git, Node.js and npm. Public catalog fallbacks have limited coverage. |
| Run full Book/Movie/TV catalog workflows | The above, your TMDB/Hardcover credentials, and a local or deployed Worker. |
| Publish your own installation | Your GitHub repository and Cloudflare account. |
| Enable AI or a private inbox | Optional services in [Backend setup](../backend/README.md). |

Games, music, Google Books and IMDb API access are not supported participant workflows. Supabase is not required for the browser-local library.

## 1. Install prerequisites

Install [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/en/download) with npm. The project requires **Node 22.13 or later**; Node 22 matches CI. Use an available current patch release of that version.

```sh
git --version
node --version
npm --version
```

Use PowerShell, macOS Terminal or a Linux shell. On Windows, if PowerShell blocks `npm.ps1`/`npx.ps1`, use `npm.cmd`/`npx.cmd` instead; there is no need to change system execution policy. Reopen the terminal after installing Node.

## 2. Clone and install

```sh
git clone https://github.com/anonymousxbelle/mosaic.git
cd mosaic
npm ci
```

For your own deployment, fork the repository first and clone your fork's URL. Keep its name `mosaic` to use the existing Pages configuration. `npm ci` installs the locked dependencies; do not upgrade them as part of initial setup.

## 3. Run the frontend

```sh
npm run dev
```

Open the printed URL, normally `http://localhost:3000/`. Ctrl+C stops the server. The normal library starts empty, without demo favorites. Without a configured Worker, some public fallback searches remain available, but this is not equivalent to the deployed catalog/AI service.

For full catalog access, follow [Run the Worker locally](../backend/README.md#run-the-worker-locally), then create **`.env.local` in the repository root**:

```dotenv
NEXT_PUBLIC_CATALOG_API=http://127.0.0.1:8787
```

Restart the frontend after editing this file. Keep the Worker running in another terminal. Open the frontend at `http://localhost:3000`, matching the template's allowed origin. If the frontend uses another port/hostname, update the Worker configuration too.

You may instead use your own deployed Worker origin, provided it allows your frontend's origin. The production Mosaic Worker is configured for the hosted website; it is not a general-purpose localhost backend. Use a separate development Worker instead of changing a working production site's origin.

## 4. Configuration reference

| Setting | Location | Meaning |
| --- | --- | --- |
| `NEXT_PUBLIC_CATALOG_API` | Root `.env.local` | Public Worker origin, without `/search` or another endpoint path. |
| `CATALOG_API_URL` | GitHub Actions repository **variable** | Production Worker origin; the workflow maps it to the frontend setting above. |
| `ALLOWED_ORIGIN` | Worker config `vars` | Exact frontend origin: scheme, hostname and port, without a path/trailing slash. |
| `TMDB_TOKEN`, `HARDCOVER_TOKEN` | `backend/.dev.vars` locally; Cloudflare secrets when deployed | Provider credentials; never frontend variables. |
| `TAGGING_REVIEW_KEY` | Same Worker secret locations, optional | Protects AI tag analysis and private inbox access. |

Local environment files and the private local Worker config are ignored by Git. Never put API tokens in `NEXT_PUBLIC_*`, committed source or public repository variables. Browser library data is separate from environment configuration.

## 5. Verify the installation

```sh
npm run typecheck
npm test
npm run build:pages
```

All should exit successfully. The static Pages build is written under `dist/client/mosaic`. Do not open built files with `file://`; use the dev server or Pages deployment. Tests do not validate your live credentials.

With both servers running:

1. Open the Worker's `/status`. `tmdb` and `hardcover` should be true when their tokens are present. AI/inbox flags may be false. These flags indicate configuration, not provider health.
2. Search for a real book, movie and TV show in Mosaic. Select the right record, rate it and save it.
3. Reload and confirm ratings persist. Different browser profiles, hostnames and ports use separate local storage.
4. Generate For You recommendations from rated titles and use Based On with another target medium. A provider/filter combination can legitimately return no matches.
5. Save an unfamiliar title for later, then rate it. Confirm its shelf changes without losing the discovery results.

Use [Testing](TESTING.md) for mobile, keyboard and failure-state checks. `/milestones/` and `/week8/` contain isolated course fixtures; they do not prove live integrations work.

## 6. Publish on GitHub Pages

First [deploy your own Worker](../backend/README.md#deploy-your-own-worker), allowing `https://YOUR-USER.github.io` as its frontend origin.

1. Enable Actions in your fork if prompted. Under **Settings → Pages**, select **GitHub Actions** as the publishing source, not a `/docs` folder.
2. Open **Settings → Secrets and variables → Actions → Variables**. Add `CATALOG_API_URL` with your Worker's public HTTPS origin. Catalog tokens stay in Cloudflare.
3. Push to `main` or use **Actions → Publish Mosaic → Run workflow**.
4. Wait for both build and deploy jobs to succeed. The workflow installs, tests, type-checks, builds and publishes.
5. Use **Settings → Pages → Visit site**. With the existing repository name, the URL is `https://YOUR-USER.github.io/mosaic/`.
6. Repeat the live search/save/reload checks on the deployed URL.

GitHub **Releases** is separate: “No releases published” does not mean the website is unavailable. See [GitHub's Pages configuration guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

### Repository names and custom domains

`next.config.ts` sets `/mosaic` when building for Pages; `.github/workflows/pages.yml` uploads `dist/client/mosaic`. For a different repository name, root user site or custom domain, adjust both consistently and inspect the output folder before deploying. Update the Worker's allowed origin to match the browser URL. An origin never contains `/mosaic`.

### Backend deployment is separate

The Pages workflow does not deploy the Worker. Redeploy it when backend code/configuration changes. If using Cloudflare Workers Builds instead of manual deployment, connect your fork, use repository root `/`, build command `node scripts/build-api.mjs`, and deploy command `npx wrangler deploy --config backend/wrangler.jsonc`. First configure that file for your own account/resources. Avoid overlapping manual and automatic deployments.

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| `ENOENT ... package.json` | Run commands inside the cloned `mosaic` directory. |
| Node engine/dependency errors | Check Node version and run `npm ci`; do not delete the lockfile to bypass a mismatch. |
| Package downloads fail | Check network/proxy access to the npm registry. |
| Frontend uses another port | Use its printed URL and update `ALLOWED_ORIGIN`, or free the intended port. |
| `403 Origin not allowed` / CORS error | Match scheme, hostname and port exactly; omit paths/trailing slashes. `localhost` differs from `127.0.0.1`. |
| No configured catalogs | Check `.env.local`, restart the frontend, inspect `/status` and run the backend smoke checks. |
| Provider 401/403 | Confirm the correct token type, validity and account permission; re-enter it in Worker secrets. |
| HTTP 429 | Wait before retrying. Both Mosaic and upstream providers apply limits. |
| HTTP 503 / temporarily unavailable | Check Worker logs and missing configuration/provider availability. Do not treat fixtures as live results. |
| Old backend URL on Pages | Change `CATALOG_API_URL` and rebuild; frontend settings are embedded at build time. |
| Pages 404 / missing assets | Check deployment success, `/mosaic/` base path and the workflow's upload folder. |
| Library empty in another browser | Profiles are local to each browser origin; basic setup has no cloud synchronization. |
| AI unavailable while catalogs work | AI is optional; follow its separate binding/reviewer-key setup. |

## Updates and data

Preserve your changes before pulling. Run `npm ci` when the lockfile changes, rerun checks, and restart servers. Apply new D1 migrations before deploying code that needs them. Redeploy backend changes separately from Pages. Back up any important browser data before clearing site storage; reinstalling packages does not migrate personal libraries. Check `git status` before pushing and keep secrets out of commits.
