# Hosted Paperclip: Vercel + Render + Supabase

This setup keeps the board on Vercel, runs Paperclip's always-on API and
background workers on Render, and stores PostgreSQL data in Supabase. You do
not need to run Paperclip on your computer. The API service and persistent disk
are paid Render resources (the blueprint requests 1 CPU and 2 GB RAM); Vercel
and Supabase have their own plan limits.

## 1. Create the Supabase database

1. Create a Supabase project.
2. In **Project Settings → Database**, copy the PostgreSQL connection URI.
3. Use the Supavisor session-pooler URI on port `5432` for both
   `DATABASE_URL` and `DATABASE_MIGRATION_URL`. Keep the password private.
   See [DATABASE.md](../DATABASE.md#hosted-postgresql-supabase) for connection
   details.

## 2. Deploy the board on Vercel

1. In Vercel, choose **Add New → Project** and import the same GitHub
   repository. Keep the **Root Directory** at the repository root and select
   Node.js `24.x` in the project build settings.
2. Vercel reads [`vercel.json`](../../vercel.json) to build the UI and proxy
   `/api/*` to Render. The first deployment's API will not work until the
   Render service is deployed. The browser stays on the Vercel origin, which
   keeps login cookies same-origin.
3. Copy the production Vercel URL, for example `https://my-paperclip.vercel.app`.

If you add a custom domain later, set `PAPERCLIP_PUBLIC_URL` to that domain.

## 3. Deploy the API on Render

1. In Render, choose **New → Blueprint**, select the repository, and let it
   read [`render.yaml`](../../render.yaml).
2. Set `DATABASE_URL` and `DATABASE_MIGRATION_URL` to the Supabase URI, and set
   `PAPERCLIP_PUBLIC_URL` to the Vercel production URL from step 2, without a
   trailing slash.
3. Deploy. Wait for `/api/health` to pass.
4. If Render assigns a URL other than `https://paperclip-api.onrender.com`,
   update `PAPERCLIP_API_URL` and `PAPERCLIP_ALLOWED_HOSTNAMES` in Render, and
   update the API rewrite destination in [`vercel.json`](../../vercel.json).
   Redeploy the API and Vercel after changing their settings.

Keep the Render persistent disk attached at `/paperclip`: Paperclip stores
instance files and credentials there. Keep all generated secrets stable when
restarting or redeploying; changing them can make saved credentials or sessions
unreadable.

## 4. Connect an AI and run a first task

1. Open the Vercel URL and complete the initial Paperclip admin setup.
2. In the UI, open **AI Connections** and add Gemini (shown as **Antigravity**)
   or another provider. Enter API keys only in Paperclip's credential form,
   never in Vercel's frontend variables or in chat.
3. Add a hosted execution workspace/provider such as Daytona from the available
   workspace settings, then create an agent and assign it a small test issue.
4. Confirm the run finishes and its output appears in the issue before relying
   on it for important work.

## Important checks and limits

- The API stays on Render because Paperclip needs background workers and
  long-lived server processes; Vercel hosts only the UI.
- The UI uses WebSockets for live updates and falls back to polling. Vercel's
  WebSocket proxy support and your deployed plan/domain must be tested after
  deployment; this repository cannot validate account-specific cloud behavior.
- The repository config uses `paperclip-api.onrender.com` as the initial
  Render hostname. If that hostname is unavailable, update both Render and
  Vercel as described above before relying on sign-in or API calls.
- Never share Supabase passwords, provider keys, or generated secrets. Enter
  them only in the respective provider dashboards or Paperclip's credential
  UI.
