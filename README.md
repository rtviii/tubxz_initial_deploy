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
   - Downloads ~809 tubulin structures from PDB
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
`OPENAI_ASSISTANT_MODEL=qwen3.8-27b` and restart the backend to fix that.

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
10 a minute. Either set `real_ip_header` and `set_real_ip_from` for that proxy
in `nginx.conf`, or raise the per-visitor rate.

If you enable the HTTPS server block, it carries the same limits (they are
already in the commented block).

## Services

| Service   | Purpose                                | Ports                  |
|-----------|----------------------------------------|------------------------|
| neo4j     | Graph database                         | internal (bolt://7687) |
| backend   | FastAPI API                            | internal (:8000)       |
| frontend  | Next.js UI                             | internal (:3000)       |
| nginx     | Reverse proxy                          | 80, 443                |
| bootstrap | One-time DB init + data collection     | none                   |
| scheduler | Weekly cron for new PDB structures     | none                   |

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
`BACKEND_IMAGE=ghcr.io/rtviii/tubulinxyz:v1.2.0` (and similarly for
`FRONTEND_IMAGE`) in `.env`.

Neo4j data persists in a Docker volume across restarts. Structure profiles
persist in `TUBETL_DATA_HOST` on the host filesystem.

### Upgrading to 0.3.0: contacts are re-extracted once

From 0.3.0 the binding-site and interface residues carry the kinds of contact they
make (hydrogen bond, hydrophobic, water bridge, ...). Entries collected by an older
image do not have them, so on the first start after the upgrade the `bootstrap`
service re-runs the Mol* step for every existing entry and re-uploads it
(`cli.py reextract-contacts --upload`, after its usual collect and upload steps).
No RCSB downloads are involved. Expect one to two hours for about 800 entries on one
worker; the site stays up, each entry leaves the catalogue for a few seconds while it
is replaced, and "in contact" views fill in as entries are done. The step is
resumable and a no-op once every entry is current. Progress:

```bash
docker compose logs -f bootstrap | grep -E "Re-extracted|Failed to re-extract|Done:"
```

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
```

## Ad-hoc CLI access

The `ingest` service is a profile-gated container for manual operations:

```bash
docker compose run --rm ingest collect-missing     # fetch new structures from PDB
docker compose run --rm ingest upload-missing      # push to neo4j
docker compose run --rm ingest weekly-ingest       # both at once
docker compose run --rm ingest db-stats            # show database counts
docker compose run --rm ingest init-db             # re-run schema init (idempotent)
```

## HTTPS

1. Drop `cert.pem` and `key.pem` into `nginx/certs/`
2. Uncomment the HTTPS server block and HTTP-to-HTTPS redirect in
   `nginx/nginx.conf`
3. Restart: `docker compose down && docker compose up -d`

The frontend does not need rebuilding for different domains -- it uses a
relative `/api` URL.
