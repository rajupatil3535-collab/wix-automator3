# Deploy Wix Automator v5.5 to Render (via GitHub)

Yes — it deploys and runs on Render. The only things Render needs are: **Node v22**
(the prebuilt native modules `better-sqlite3` + `sharp` are ABI 127), **a no-op build**
(the slim build removed the C++ source so `npm install` would fail — use the committed
`node_modules` as-is), and **three env vars** (the Wix key + account id + proxies) because
Render's free-tier filesystem is ephemeral and the SQLite DB resets on each deploy.

## What works where
| Concern | Render free | Render Starter ($7/mo) + Disk ($1/mo) |
|---|---|---|
| Native modules (better-sqlite3, sharp) | ✅ Node v22 (.nvmrc) | ✅ Node v22 |
| Auth (NMJ/NMJ login) | ✅ self-contained in the bundle | ✅ |
| Dashboard + Invoice tab (v4) + Invoice Blast | ✅ | ✅ |
| SQLite DB (api_keys, proxies, logs) | ⚠️ ephemeral — re-seeded from env on each boot | ✅ persistent on Disk |
| Activity logs / blast history | ⚠️ lost on restart | ✅ persisted |
| Proxies from Render's egress IP | depends on your proxy provider (username/password-auth proxies usually work from any IP — verify) | same |

> The **Invoice Blast** and **single Invoice** features work on BOTH plans — they don't
> depend on DB persistence (each send calls Wix live). DB persistence only matters for
> keeping blast history + avoiding re-seeding on each boot.

---

## Steps

### 1. Push to GitHub
Unzip `wix-automator-linux-portable-slim-v5.5-render.zip`, then:
```bash
cd wix-automator
git init && git add -A && git commit -m "Wix Automator v5.5 (Invoices v4 + Blast)"
# Use a PRIVATE repo — node_modules + db are bundled, and you'll set secrets via env.
git remote add origin git@github.com:<you>/wix-automator.git
git push -u origin main
```
> `node_modules/` IS committed on purpose (prebuilt native binaries for Node v22).
> Do **not** add a `.gitignore` that excludes `node_modules/` or `db/`.

### 2. Create the Render service
In Render: **New → Web Service** → connect your GitHub repo. Render reads `render.yaml`
if you use **New → Blueprint**, or set these manually:

| Field | Value |
|---|---|
| Runtime | Node |
| Build Command | `true`  *(critical — do NOT use `npm install`; the slim build has no C++ source to rebuild `better-sqlite3`)* |
| Start Command | `bash start-render.sh` |
| Node version | `22.16.0` (set via env `NODE_VERSION`, or `.nvmrc` is auto-detected) |
| Plan | Free (ephemeral DB) or Starter + Disk (persistent DB — see `render.yaml`) |

### 3. Set environment variables (Render → Environment)
| Key | Value | Notes |
|---|---|---|
| `WIX_API_KEY` | your `IST.eyJ...` JWT | secret |
| `WIX_ACCOUNT_ID` | your Wix account id | e.g. `94607bf9-...` |
| `PROXY_LIST` | JSON array of proxies | `[{"host":"1.2.3.4","port":6014,"username":"u","password":"p"},...]` — or newline-separated `user:pass@host:port` lines. If omitted, Wix calls go direct (may be IP-blocked — proxies recommended). |
| `NODE_VERSION` | `22.16.0` | |

On first boot, `start-render.sh` runs `scripts/seed-from-env.js`, which inserts the API
key + proxies into the SQLite DB (idempotent — only if missing). On the free plan this
runs every boot (DB is ephemeral); on Starter+Disk it runs once.

### 4. (Optional) Persistent DB on Starter plan
Edit `render.yaml`, uncomment the `disks:` block, set `plan: starter`, and redeploy.
The DB then lives on `/opt/render/data/db/custom.db` and survives deploys/restarts.

### 5. Open the app
Render gives you a URL like `https://wix-automator.onrender.com`. Log in with
**NMJ / NMJ**. Use the **Invoice** tab (single invoice — now works via Wix Invoices v4)
or click the floating **📨 Invoice Blast** button (bulk list + randomization).

---

## Verifying the proxies work from Render
After deploy, open the app → **Invoice** tab → create one invoice to a test email. If it
fails with "fetch failed" repeatedly, your proxies may not accept Render's egress IP —
switch to username/password-auth proxies (they usually allow any source IP) or whitelist
Render's IP in your proxy dashboard.

## Local pre-flight (optional)
```bash
cd wix-automator
export WIX_API_KEY="IST.eyJ..." WIX_ACCOUNT_ID="94607bf9-..." \
       PROXY_LIST='[{"host":"...","port":6014,"username":"...","password":"..."}]'
bash start-render.sh   # then open http://localhost:3000
```

## Files added for Render
- `.nvmrc` — pins Node 22
- `package.json` — `engines.node: 22.x`, `scripts.start:render`
- `render.yaml` — Render Blueprint (buildCommand `true`, startCommand, env vars, optional disk)
- `start-render.sh` — Render launcher (Node resolution, PORT, persistent-disk DB, env-seed)
- `scripts/seed-from-env.js` — seeds Wix key + proxies from env into the SQLite DB
