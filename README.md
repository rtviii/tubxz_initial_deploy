# tubxz_deploy

Deployment wrapper for [tube.xyz](https://tube.xyz) -- a structural biology
database for tubulin structures. This repo contains no application code; it
pulls pre-built Docker images from the registry and orchestrates them.

## Quick start

```bash
./setup.sh              # first run: creates .env, tells you to fill it in
# edit .env
./setup.sh              # second run: pulls images, starts everything
```

That's it. No source clones, no local builds. The site is live at
`http://localhost` within ~30 seconds. Database population happens
automatically in the background (~1-2 hours on a fresh deploy depending on
memory and download speed).

## What happens on first deploy

1. `setup.sh` validates your `.env`
2. `docker compose pull` fetches pre-built images from GHCR:
   - `ghcr.io/rtviii/tubulinxyz` (backend, used by 4 services)
   - `ghcr.io/rtviii/tubulinxyz-frontend` (Next.js UI)
3. Neo4j starts and passes a health check (~10s)
4. Backend API starts (~15s)
5. Frontend + nginx come up -- site is browsable immediately
6. A `bootstrap` service runs in the background:
   - Creates database constraints and indexes
   - Downloads ~814 tubulin structures (entries with fewer than 50 chains) from PDB
   - Runs the ETL pipeline (classification, alignment, binding sites)
   - Uploads everything to Neo4j
7. Structures appear in the catalogue as they are uploaded
8. A `scheduler` service runs weekly ingestion (Sundays 3am UTC) to pick up
   new PDB deposits

Monitor bootstrap progress:
```bash
curl http://localhost/api/bootstrap-status
docker compose logs -f bootstrap
```

## What's in here

```
tubxz_deploy/
  .env.example            -- template config (copy to .env)
  docker-compose.yml      -- production: pulls images
  docker-compose.dev.yml  -- override for local-source builds (--local mode)
  setup.sh                -- the only script you run
  nginx/
    nginx.conf            -- reverse proxy config
    certs/                -- drop cert.pem + key.pem here for HTTPS
```

No binaries are shipped here -- the MUSCLE 3.8.1 alignment binary lives
inside the backend image.

## Environment variables

Copy `.env.example` to `.env`. Required:

```
NEO4J_USER            default: neo4j
NEO4J_PASSWORD        at least 8 characters
SECRET_KEY            auto-generated on first deploy if left as "changeme"
TUBETL_DATA_HOST      absolute path on host for structure data (~4GB)
```

Optional:
```
CORS_ALLOWED_ORIGINS  comma-separated whitelist (typically not needed
                      since everything is same-origin behind nginx)
BACKEND_IMAGE         pin a specific backend image tag (default: :latest)
FRONTEND_IMAGE        pin a specific frontend image tag (default: :latest)
BACKEND_PULL_POLICY   "always" (default) | "missing" | "never"
FRONTEND_PULL_POLICY  "always" (default) | "missing" | "never"
```

The frontend uses a relative `/api` URL that nginx routes to the backend.
This means the same image works for any deployment domain (localhost, IP,
https://your.domain) -- no rebuild needed.

## Assistant (LLM) settings

The assistant and the catalogue search bar call an LLM through an
OpenAI-compatible endpoint. Production uses e-INFRA CZ (CERIT-SC). Without
these lines the site works, but the assistant cannot answer anything.
`.env.example` has them with comments; the six that matter:

```
NL_TRANSLATOR_PROVIDER   openai_compat
OPENAI_API_KEY           the e-INFRA key (sent to you out of band)
OPENAI_BASE_URL          https://llm.ai.e-infra.cz/v1/
OPENAI_MODEL             deepseek   (search bar, and the assistant's fallback)
OPENAI_ASSISTANT_MODEL   gemma4     (assistant)
OPENAI_EXTRA_BODY        {"chat_template_kwargs":{"thinking":false,"enable_thinking":false}}
```

Copy the `OPENAI_EXTRA_BODY` line from `.env.example` exactly: one line, no
surrounding quotes.

The key is personal and its traffic is monitored. It goes in the host `.env`
only (`setup.sh` sets mode 600) and reaches the backend container alone.
Never put it in git or in an image: both GHCR images are public.

The host needs outbound HTTPS to `llm.ai.e-infra.cz`.

If e-INFRA retires `gemma4`, the backend falls back to `OPENAI_MODEL` on its
own; answers get slower (10-15 s instead of 3-5 s). Set
`OPENAI_ASSISTANT_MODEL=qwen3.8-27b` and apply it as described below.

### Changing the key or any other setting

Settings are not part of the images. They are read from `.env` when a container is
created, so a new key needs no new image and no re-deploy:

1. Edit the line in `.env` (for a new key: `OPENAI_API_KEY=...`).
2. Recreate the backend, which is the only container that receives the LLM settings:

   ```bash
   docker compose up -d backend
   ```

The site is back within a few seconds; the database and the other containers are not
touched. `docker compose restart backend` is not enough: it restarts the container
with the values it was created with. `./setup.sh` also works, but restarts everything.

To check the key afterwards (200 means it is accepted, 401 that it is not):

```bash
docker compose exec backend sh -c 'curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $OPENAI_API_KEY" "${OPENAI_BASE_URL%/}/models"'
```

If the site answers 502 on `/api/` after the backend was recreated, nginx is still
pointing at the old container: `docker compose restart nginx`.

Optional tuning, all with working defaults: `OPENAI_MAX_TOKENS`,
`OPENAI_TIMEOUT_SECONDS`, `ASSISTANT_BUDGET_SECONDS` (time limit per question,
default 40; keep it under nginx's 60 s proxy timeout) and
`ASSISTANT_CACHE_TTL_SECONDS` (how long a repeated question reuses its answer,
default 6 h; the cache is in memory and empties on a backend restart).

## Rate limit on the LLM endpoints

`nginx/nginx.conf` limits `/api/assistant/query` and `/api/nl_query/*` to 10
requests a minute per visitor address (burst 5) and 30 a minute for the whole
site (burst 15). Over the limit nginx answers 429 and the site shows a "try
again in a minute" message. Request bodies on these endpoints are capped at
64k. The rest of the API is not limited. Change the rates in the two
`limit_req_zone` lines at the top of the file.

If another proxy sits in front of this nginx, every request arrives from the
proxy's address and the per-visitor limit becomes a second site-wide limit of
10 a minute. The next section says how to tell and what to set.

If you enable the HTTPS server block, it carries the same limits (they are
already in the commented block).

## Behind another proxy

To see whether there is one, open the site from two different computers and look at
the first and the last field of nginx's log lines:

```bash
docker compose logs --no-log-prefix --tail 20 nginx
```

The first field is the address nginx sees; the last, in quotes, is what a proxy
reported in `X-Forwarded-For`. Different first fields and `"-"` at the end: no proxy,
nothing to do. The same first field for everyone: there is a proxy at that address.

In that case create `nginx/local/realip.conf` with the address from the first field
(a range such as `10.0.0.0/24` works too):

```
set_real_ip_from 10.0.0.5;
real_ip_header X-Forwarded-For;
```

and run `docker compose restart nginx`. The first field now shows the visitors'
own addresses, and the rate limit counts per visitor again. Name only the proxy
there: whoever is listed can claim any address. Files in `nginx/local/` are not in
git, so `git pull` leaves them alone.

If the first field is a `172.x.x.x` address, the proxy runs on this same host and
reaches nginx through Docker. Use `set_real_ip_from 172.16.0.0/12;`, because the exact
address can change when the stack is recreated.

If the last field is `"-"` as well, the proxy does not pass the visitor's address
on. It has to be configured to send `X-Forwarded-For`; until then the limit and the
visit statistics cannot tell visitors apart. The proxy should also allow a request
at least 60 seconds, since an assistant answer can take up to 40.

## Visit statistics

How many visits the site gets and from which countries, counted by a self-hosted
[Umami](https://umami.is) (two extra containers, `umami` and `umami-db`). It sets
no cookies and nothing leaves this host. It is optional and the site never depends
on it: with the containers off or down, the only effect is that visits are not
counted.

Switching it on takes two steps, because the website's id only exists once Umami is
running.

1. Make sure `.env` has `COMPOSE_PROFILES=stats` (it is in `.env.example`; add the
   line to an older `.env`) and run `./setup.sh`. The script generates the three
   Umami secrets into `.env` and starts the two containers. Never change
   `UMAMI_DB_PASSWORD` afterwards.
2. Open the dashboard. It listens on this machine only, port 3900, so from your own
   computer:

   ```bash
   ssh -L 3900:localhost:3900 <this host>
   ```

   then http://localhost:3900. Log in as `admin` / `umami`; it asks for a new
   password at once. Under Websites, add a website (any name, the site's host name
   as domain) and copy its Website ID into `.env`:

   ```
   UMAMI_WEBSITE_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
   ```

   then `docker compose up -d frontend`.

To check: `curl -s http://localhost/visits.js` prints a short loader script with the
id in it (and `/* visit counting is off */` while the id is missing or malformed).
Open the site in a browser and the visit appears under Realtime in the dashboard
within a few seconds. Browsers that send Do Not Track are not counted, and neither
are most ad-blocker users, so the numbers are a lower bound.

Countries come from the visitor's address, which Umami reads from the leftmost entry
of `X-Forwarded-For`. nginx here sets that header. If another proxy sits in front of
this nginx it has to pass the header on as well (the same condition as for the rate
limit above), otherwise every visit is located at the proxy. On a laptop every visit
comes from a private address and has no country.

To let other people see the numbers without an account, create a share URL for the
website in the dashboard. That link points at the dashboard, so it only works for
people who can reach it: either set `UMAMI_DASHBOARD_BIND=0.0.0.0:3900` in `.env`
(plain HTTP on that port) or give it a host name of its own with a `server` block
in `nginx/nginx.conf`. Serving the dashboard under a path of the main site (such as
`/umami`) does not work with Umami's published image.

To switch counting off, empty `UMAMI_WEBSITE_ID` and run `docker compose up -d
frontend`. To remove Umami, take `stats` out of `COMPOSE_PROFILES` and run
`./setup.sh`; the collected data stays in the `umami_db` volume. `./setup.sh --hard`
deletes it with everything else.

## Services

| Service   | Purpose                                | Ports                  |
|-----------|----------------------------------------|------------------------|
| neo4j     | Graph database                         | internal (bolt://7687) |
| backend   | FastAPI API                            | internal (:8000)       |
| frontend  | Next.js UI                             | internal (:3000)       |
| nginx     | Reverse proxy                          | 80, 443                |
| bootstrap | One-time DB init + data collection     | none                   |
| scheduler | Weekly cron for new PDB structures     | none                   |
| umami     | Visit statistics (optional)            | 127.0.0.1:3900         |
| umami-db  | Postgres for umami (optional)          | internal               |

All traffic goes through nginx: `/api/*` routes to the backend, everything
else to the frontend.

## setup.sh flags

```bash
./setup.sh              # pull pre-built images, start
./setup.sh --local      # build from local source repos (development)
./setup.sh --hard       # tear down everything, delete volumes, archive .env
```

`--local` rsyncs from `/Users/rtviii/dev/tubulinxyz` and
`/Users/rtviii/dev/fend_tubulinxyz` into `./tubulinxyz_src` and
`./tubulinxyz_fend_src`, then builds. Override the source paths with
`LOCAL_BACKEND` and `LOCAL_FRONTEND` env vars.

## Updating

To pull the latest images and restart:

```bash
./setup.sh              # docker compose pull && up -d
```

To pin a specific version (recommended for production), set
`BACKEND_IMAGE=ghcr.io/rtviii/tubulinxyz:0.3.1` (and similarly for
`FRONTEND_IMAGE`) in `.env`. The tags carry no leading `v`. The two images are
versioned separately; `.env.example` has the pair that belongs together.

Neo4j data persists in a Docker volume across restarts. Structure profiles
persist in `TUBETL_DATA_HOST` on the host filesystem.

### Upgrading to 0.3.0: contacts are re-extracted once

From 0.3.0 the binding-site and interface residues carry the kinds of contact they
make (hydrogen bond, hydrophobic, water bridge, ...). Entries collected by an older
image do not have them, so on the first start after the upgrade the `bootstrap`
service re-runs the Mol* step for every existing entry and re-uploads it
(`cli.py reextract-contacts --upload`, after its usual collect and upload steps).
No RCSB downloads are involved. Allow up to about three hours for 800 entries on one
worker; the site stays up, each entry leaves the catalogue for a few seconds while it
is replaced, and "in contact" views fill in as entries are done. The step is
resumable and a no-op once every entry is current. Progress:

```bash
docker compose logs -f bootstrap | grep -E "Re-extracted|Failed to re-extract|Done:"
```

### Upgrading to 0.3.1: binding means a contact; large entries are removed

Set the image tags in `.env` to the ones in `.env.example` (backend 0.3.1, frontend
0.3.2) and run `./setup.sh`.

From 0.3.1 a ligand or partner protein counts as bound to a chain only where it
makes at least one typed contact; being within 5 A is no longer enough. On the first
start the `bootstrap` service adds a contact count to the binding edges already in
Neo4j (seconds, no downloads). Coming from 0.3.0 that is all. Coming from 0.2.x the
entries have no typed contacts yet, so binding sites and ligand filters are empty for
an entry until the re-extraction described above has redone it; they fill in while it
runs.

Entries with 50 or more polymer chains (lattice and axoneme reconstructions, up to
1500 chains) are no longer collected: they took hours to extract and held up
everything queued behind them. On the first start after the upgrade the `bootstrap`
service also deletes the ones an earlier image ingested, from Neo4j and from disk:
each such entry's folder under `TUBETL_DATA_HOST` is removed whole. In December 2026
that was 55 entries and about 7 GB. Nothing else in the data directory is touched,
and the step is a no-op afterwards. To see the list without deleting anything:

```bash
docker compose run --rm ingest prune-over-limit --dry-run
```

The limit is `MAX_CHAINS` in the backend's `lib/etl/constants.py`.

To completely start over:

```bash
./setup.sh --hard       # nukes everything (asks for confirmation)
./setup.sh              # fresh deploy
```

## Checking health

```bash
curl http://localhost/api/health             # neo4j connectivity
curl http://localhost/api/bootstrap-status   # init progress (fresh deploy)
curl http://localhost/api/ingest-status      # last weekly ingestion result
curl -s 'http://localhost/api/structures?limit=1' | grep -oE '"total_count":[0-9]+'   # entries in the catalogue
```

## Ad-hoc CLI access

The `ingest` service is a profile-gated container for manual operations:

```bash
docker compose run --rm ingest collect-missing     # fetch new structures from PDB
docker compose run --rm ingest upload-missing      # push to neo4j
docker compose run --rm ingest weekly-ingest       # both at once
docker compose run --rm ingest init-db             # re-run schema init (idempotent)
```

## HTTPS

1. Drop `cert.pem` and `key.pem` into `nginx/certs/`
2. Uncomment the HTTPS server block and HTTP-to-HTTPS redirect in
   `nginx/nginx.conf`
3. Restart: `docker compose down && docker compose up -d`

The frontend does not need rebuilding for different domains -- it uses a
relative `/api` URL.
