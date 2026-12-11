# AGENTS.md

tiskit: a last-mile form filler for SUD treatment admissions screening. Today it is a hardened FastAPI service that analyzes a blank PDF template and reports its fillable fields. Live (dev/demo) at `tiskit.nickknows.net`.

Project status, goals and the open to-do list live in [IDEA.md](IDEA.md). The IdeaBRD tracker app reads and writes that file, so keep its YAML frontmatter (`status`, `progress`) and the `## Todos` checkbox list format intact when you edit it, and tick or add to-dos there when your change completes or creates one.

## Read first: no PHI on the home instance

There are two deployment targets with opposite rules (see `docs/ROADMAP.md`):

- **Home instance** (`tiskit.nickknows.net`, this repo's chart and CI): dev/demo only. **Never** real patient data. Synthetic data and blank forms only. 42 CFR Part 2 applies on top of HIPAA.
- **Customer instance**: runs inside the customer's environment under their BAA. Not built yet.

Practical rules for changes here:

- Never add patient-shaped tables, fixtures or sample data to this repo. Test fixtures are blank forms or synthetic data only.
- Do not write uploaded PDFs to disk, and do not log request bodies or filenames. The pod runs with a read-only root filesystem.
- Keep the app-level security headers and CSP (`script-src 'self'`, no CDNs) intact; bundle any JS locally.

## Stack

- Python 3.12, FastAPI, uvicorn, pypdf, Jinja2, python-multipart (pinned in `requirements.txt`)
- pytest + httpx (`requirements-dev.txt`)
- Image `ncging/tiskit` on Docker Hub; Helm chart behind Traefik (middlewares, optional oauth2-proxy forward-auth), cert-manager, external-dns; deployed by Argo CD

## Layout

```
app/main.py             FastAPI app, security/request-id middleware, /healthz, /readyz, /, POST /api/templates/analyze
app/pdf_analyzer.py     AcroForm/XFA detection and field enumeration
app/templates/, static/ upload UI (vanilla JS)
tests/test_app.py       smoke tests via TestClient (adds app/ to sys.path)
chart/tiskit/           Helm chart: deployment, service, ingress, NetworkPolicy, PDB, Traefik middlewares, oauth2-proxy
docs/ROADMAP.md         deployment targets, 42 CFR Part 2, phase plan, data model
docs/DISCOVERY.md       admissions-workflow questionnaire; Part 11 is the Flax gap list
```

## Setup

```
python3.12 -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt
```

Env vars read by the app: `MAX_UPLOAD_BYTES` (default 25 MiB), `LOG_LEVEL` (default `INFO`). The image sets `PORT=8080`.

## Build

```
docker build -t tiskit .
```

`.dockerignore` excludes `chart/`, `docs/`, `tests/` and `*.md`. CI builds `linux/amd64` with provenance and SBOM.

## Test

```
pytest tests/ -v
```

This is the same command CI runs; it gates the image build.

## Run locally

```
cd app && uvicorn main:app --host 127.0.0.1 --port 8080
```

Or run the image: `docker run --rm -p 8080:8080 tiskit`. Health: `GET /healthz`, `GET /readyz`. OpenAPI/docs endpoints are disabled.

## Deploy

- `.github/workflows/build-and-deploy.yml` runs on push to `main` (ignoring `chart/tiskit/values.yaml` and `**/*.md`) or on manual dispatch. Jobs run test, then build/push `<DOCKERHUB_USERNAME>/tiskit:{sha-<12>,latest}`, then rewrite `image.tag` in `chart/tiskit/values.yaml` and push a `[skip ci]` commit.
- Argo CD syncs the chart. The Argo Application is not defined in this repo.
- `image.repository` is hardcoded in `values.yaml` on purpose: GitHub masks job outputs derived from secrets.
- oauth2-proxy is disabled (`oauth2Proxy.enabled: false`, placeholder `oidcIssuerUrl`). Enabling it requires the pre-created `tiskit-oauth2-proxy` secret (keys listed in `values.yaml`).

## Conventions

- Hardening is deliberate: non-root UID 10001, read-only rootfs, all capabilities dropped, no SA token, NetworkPolicy with DNS-only egress. Any new egress (DB, object store, IdP) needs an explicit NetworkPolicy rule.
- Upload size is capped at both Traefik (buffering middleware) and the app. Keep `maxUploadBytes` and `MAX_UPLOAD_BYTES` aligned.
- Logs are JSON lines with no PHI. Correlate by `X-Request-ID`.

## Gotchas

- Changes touching only `values.yaml` or Markdown do not trigger CI.
- The CI bump commits to `main`; pull before pushing.
- Encrypted PDFs are currently rejected outright. An open to-do is to try `reader.decrypt("")` first.

## Other docs

- [IDEA.md](IDEA.md): status, positioning vs. Flax Health, to-dos
- [docs/ROADMAP.md](docs/ROADMAP.md): targets, compliance, phases, data model
- [docs/DISCOVERY.md](docs/DISCOVERY.md): user-research questionnaire
- No README yet.
