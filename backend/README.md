# Backend setup

[Frontend setup](../docs/LOCAL-DEVELOPMENT.md) · [AI tagging](../docs/AI-TAGGING.md)

The Cloudflare Worker handles protected catalog requests and optional AI/reviewer services. TMDB supplies movies/TV; Hardcover supplies book search/details. Open Library also supplies public book discovery through the frontend. Google Books is not connected, and IGDB/Twitch is not needed for the current Book/Movie/TV interface.

Run commands from the repository root after `npm ci`, using the installed Wrangler version. **Do not deploy the checked-in production configuration unchanged into another account:** its database ID and allowed origin belong to the original installation.

## Obtain provider tokens

- **TMDB:** create/sign into a [TMDB account](https://www.themoviedb.org/), open Settings → API and complete the developer application. Copy the **API Read Access Token**, not the shorter v3 API key, into `TMDB_TOKEN`. Mosaic supplies the Bearer header. [Authentication reference](https://developer.themoviedb.org/docs/authentication-application).
- **Hardcover:** create/sign into [Hardcover](https://hardcover.app/), open Settings → API and obtain a token for `HARDCOVER_TOKEN`. Raw tokens and tokens with a `Bearer ` prefix are accepted. [API entry point](https://api.hardcover.app/) · [Getting started](https://docs.hardcover.app/api/getting-started/).

Hardcover requests use fixed read-only catalog queries, not users' personal libraries. Retain provider attribution in forks. Access, quotas and Cloudflare charges depend on your accounts; check current usage/billing before enabling hosted services, especially AI.

## Run the Worker locally

The [local configuration template](wrangler.local.example.jsonc) omits AI and D1 so catalog testing does not use the project's production database or hosted inference.

Create your private config copy:

```sh
node -e "require('node:fs').copyFileSync('backend/wrangler.local.example.jsonc','backend/wrangler.local.jsonc')"
```

Create `backend/.dev.vars` in your editor:

```dotenv
TMDB_TOKEN=replace_with_your_tmdb_read_access_token
HARDCOVER_TOKEN=replace_with_your_hardcover_token
```

Replace the placeholders. Both files are ignored by Git. The config allows frontend origin `http://localhost:3000`; change it if your frontend runs elsewhere.

```sh
npx wrangler dev --config backend/wrangler.local.jsonc --port 8787
```

Keep this terminal open. Set root `.env.local` to `NEXT_PUBLIC_CATALOG_API=http://127.0.0.1:8787` and start the frontend in another terminal. Backend address and allowed **frontend** origin are different settings. Local catalog requests still contact real providers.

Open `http://127.0.0.1:8787/status`. Token presence should make `tmdb`/`hardcover` true; `semantic`, `feedback` and `igdb` are false in this minimal configuration. Then test real searches below. If Wrangler requests authentication, sign into your own Cloudflare account.

## Deploy your own Worker

1. Create/sign into [Cloudflare](https://dash.cloudflare.com/) and initialize Workers/your workers.dev subdomain if prompted.
2. Authenticate:

   ```sh
   npx wrangler login
   npx wrangler whoami
   ```

   Confirm the intended account. If you have several accounts, set the correct `account_id` in your fork's configuration.

3. Edit `backend/wrangler.jsonc` **in your fork**:
   - Choose your Worker `name`; retain `main: "worker.ts"` and the current compatibility date.
   - Set `vars.ALLOWED_ORIGIN` to `https://YOUR-USER.github.io` or your actual frontend origin, without a path/trailing slash.
   - For catalog-only deployment, remove `ai` and `d1_databases`. Do not reuse the project's database ID. The optional sections below explain adding your own services.
   - Retain `CATALOG_LIMITER`. Unused AI/feedback limiters do not enable those features. Choose distinct namespace IDs if the supplied IDs overlap with unrelated limiters in your account.

4. Store runtime secrets interactively:

   ```sh
   npx wrangler secret put TMDB_TOKEN --config backend/wrangler.jsonc
   npx wrangler secret put HARDCOVER_TOKEN --config backend/wrangler.jsonc
   ```

   Enter each value at its prompt. If Wrangler offers to create the Worker, confirm only after checking its account/name. Local `.dev.vars` values are not production secrets.

5. Deploy and copy the HTTPS origin printed by Wrangler:

   ```sh
   npx wrangler deploy --config backend/wrangler.jsonc
   ```

6. Run `/status` and real searches, then set the frontend's GitHub Actions variable `CATALOG_API_URL` to that origin and follow [Pages deployment](../docs/LOCAL-DEVELOPMENT.md#6-publish-on-github-pages).

The Worker supports **one allowed browser origin**. Run a local Worker or separate development Worker for localhost rather than replacing production's origin. CORS is not authentication; requests without an Origin header remain possible, so private-route authorization and limits still matter.

## Smoke checks

Use your local or deployed origin. On Windows use `curl.exe`; on macOS/Linux use `curl`:

```sh
curl.exe "http://127.0.0.1:8787/status"
curl.exe "http://127.0.0.1:8787/search?type=Movie&q=Spirited%20Away"
curl.exe "http://127.0.0.1:8787/search?type=TV&q=Avatar"
curl.exe "http://127.0.0.1:8787/search?type=Book&q=The%20Hobbit"
curl.exe "http://127.0.0.1:8787/discover?type=Movie&tags=fantasy&page=1"
```

- Status flags confirm configuration, not token validity or upstream health.
- Successful catalog calls return `items` and `hasMore`. Inspect title, type, ID and source/provenance. Live records change.
- Test `/verify?type=Movie&id=NUMERIC_PROVIDER_ID` using the numeric provider ID from a search result, not its normalized provider prefix. Repeat with TV/Hardcover records. Verification returns the same `items` envelope.
- Add `-H "Origin: http://localhost:3000"` to a local request to check the allowed browser origin. A deliberately different origin should receive 403.
- An empty search query should return 400. A real query with no results should return an empty list, not fixtures. Automated tests simulate rate limits; do not deliberately flood a deployed service.
- Finally search, select, rate, save and reload in the frontend. Direct HTTP checks alone do not test browser persistence or CORS.

Book recommendation discovery normally uses Open Library; Worker `/discover` behavior varies by provider. Empty results or a bounded page budget do not establish whole-catalog exhaustion.

Inspect deployed errors with:

```sh
npx wrangler tail --config backend/wrangler.jsonc
```

Do not share secret headers or participant data in logs. See the [troubleshooting table](../docs/LOCAL-DEVELOPMENT.md#troubleshooting).

## Optional AI

1. In your production config, add top-level `"ai": { "binding": "AI" }` and retain the `AI_LIMITER` configuration.
2. For reviewer analysis, generate a long random key and enter it through:

   ```sh
   npx wrangler secret put TAGGING_REVIEW_KEY --config backend/wrangler.jsonc
   ```

3. Redeploy. `/status` should report `semantic: true`; verify a real Based On description comparison, not just the binding flag. Normal For You does not make a fresh synopsis AI call.
4. Open frontend `/review/`, edit a saved title's tags, enter the key privately and analyze its source description. Verify suggestions retain evidence and remain inactive until accepted. Reject a suggestion and confirm it does not add features. See [the review workflow](../docs/AI-TAGGING.md).

Workers AI is hosted inference, not a local model. The minimal local config disables it. For real development AI checks, use a separately deployed development Worker allowing your local frontend origin. Monitor usage and limits. Accepting reviews does not train the model.

Reference: [Workers AI bindings](https://developers.cloudflare.com/workers-ai/configuration/bindings/).

## Optional private feedback inbox

The D1 inbox is separate from personal library storage. Public cards no longer submit feedback; the user study uses a questionnaire. Skip D1 if you do not need reviewer infrastructure.

1. Create a database in your own account:

   ```sh
   npx wrangler d1 create mosaic-feedback --config backend/wrangler.jsonc
   ```

2. Add its returned ID to the config:

   ```json
   "d1_databases": [{
     "binding": "FEEDBACK_DB",
     "database_name": "mosaic-feedback",
     "database_id": "YOUR_RETURNED_DATABASE_ID",
     "migrations_dir": "migrations"
   }]
   ```

   Use a different database name consistently if needed. Keep the binding name `FEEDBACK_DB`, retain `FEEDBACK_LIMITER`, and set `TAGGING_REVIEW_KEY`. The inbox does not require an AI binding.

3. Apply migrations and deploy:

   ```sh
   npx wrangler d1 migrations apply mosaic-feedback --remote --config backend/wrangler.jsonc
   npx wrangler deploy --config backend/wrangler.jsonc
   ```

   The migrations create the feedback and review tables. For isolated local testing, add the D1 binding to your local config and use `--local --config backend/wrangler.local.jsonc` instead. Local and remote databases are separate.

4. Check `feedback: true` in `/status`. Unauthenticated `/feedback/inbox` should return 401. Authenticate through `/review/`; a new inbox should be empty.
5. For full delivery verification, run this once against **your own** Worker, replacing the final URL:

   ```sh
   node -e "fetch(process.argv[1]+'/feedback',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({submissionId:crypto.randomUUID(),itemId:'setup-test',title:'SYSTEM TEST - setup verification',type:'Book',kind:'incorrect-details',reason:'Synthetic setup check; exclude from evaluation.'})}).then(async r=>console.log(r.status,await r.text()))" https://YOUR-WORKER.workers.dev
   ```

   Expect HTTP 200 with `received: true` and a submission ID. Locate that row in `/review/`, mark it reviewed with evaluation approval **off**, save, lock/unlock and reload to verify persistence. Exclude it from analysis. A configuration flag alone does not establish delivery success. This command creates a real, clearly labeled test row; it does not submit participant data.

Reference: [D1 creation and migration commands](https://developers.cloudflare.com/d1/wrangler-commands/).

## Optional accounts: experimental, not enabled by default

Supabase is not needed for the supported local-library prototype. If developing the existing integration:

- Create your own project and run `backend/account-schema.sql` once. It creates per-user rows and row-level security policies.
- Configure email OTP delivery; the applicable Supabase email template must contain `{{ .Token }}` so the user receives the code expected by the UI rather than only a link. Verify delivery to other users before inviting them.
- Locally set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_KEY` in root `.env.local`. The Pages workflow uses repository variables `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY`, mapping them to those frontend names.
- Use a publishable key, never a secret/service-role key, and rebuild/restart the frontend.
- Verify login, sign-out, explicit snapshot save/load, guest merge and two-account row isolation in separate browsers before claiming supported synchronization.

## Developer checks and updates

```sh
npm run typecheck
npm test
node scripts/build-api.mjs
```

These commands do not create Cloudflare resources. Apply new D1 migrations before deploying code that needs them; deploy Worker changes separately from Pages and recheck live calls after rotating credentials. [Wrangler command reference](https://developers.cloudflare.com/workers/wrangler/commands/).
