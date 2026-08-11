---
status: active
progress: 20
---

# Tiskit

<!--
IdeaBRD parses this file. It is the source of truth for this idea's tile:
the app re-reads it on every open and commits its own edits back here, so
the shape below matters more than it looks. Anything the parser
(backend/app/ideafile.py) can't read is dropped silently.

  frontmatter  status: one of idea, active, paused, done. progress: 0-100.
               Any other key is ignored.
  # heading    The idea title (first H1).
  prose        Everything outside the Todos section becomes the tile's
               notes, shown on the board — so keep it short. Documentation
               written here is published, not filed away.
  ## Todos     That heading exactly (or "## To-Dos"); "## ToDo", "## TODO"
               and "## Tasks" do not match and the whole list is lost.
               Inside it, only "- [ ] open" / "- [x] done" lines survive:
               sub-headings and blank-line grouping are discarded, and a
               wrapped item is cut at the line break, so keep each to-do on
               one line. The next "## " heading ends the list.

To-dos are matched to the board by exact text, so rewording one replaces it
rather than editing it in place — expect a checked item to come back
unchecked if you reword it.

HTML comments are stripped on read, so this block never reaches the board.
-->

A last-mile form filler for SUD treatment admissions screening. Something already
holds the data; tiskit gets it into the specific payer questionnaire, prior auth, or
screening checklist without anyone retyping it.

Shipped today: a hardened FastAPI service that analyzes a blank PDF template and
reports its fillable fields (name, type, page, rect), deployed to
`tiskit.nickknows.net` via Argo CD. PDFs are processed in memory and never written
to disk or logged.

**Her company now uses Flax Health, and it has a lot of missing features.** Flax
sells to *skilled nursing facilities* — its three modules are Admissions, Intake
(which fills the MDS, a nursing-home form), and Billing, and its site mentions
neither ASAM nor 42 CFR Part 2. So an SUD admissions hub running Flax is running an
adjacent-vertical tool, and the gaps are probably systematic rather than incidental.
That is good news twice: it proves someone funded this exact problem, and it says
the behavioral-health version of it is still open. Complement Flax; do not fight it.

**Two deployment targets, opposite rules.** The home instance is dev and demo and
holds no PHI, ever — nothing leaves Flax into anything personal. The customer
instance runs inside the practice's environment under their BAA. Part 2 on top of
HIPAA is the moat, since generic tools handle it badly or not at all.

The wedge to test first is the payer questionnaire: level-of-care prior auth and
concurrent review, the same forms over and over, which Flax appears not to touch.
`docs/DISCOVERY.md` Part 11 is the gap list; `docs/ROADMAP.md` has the phase plan.

## Todos

- [x] Ship POST /api/templates/analyze — in-memory only, no disk spill, no PDF logging
- [x] Enumerate AcroForm fields with name, type, page index, rect, flags, and max length
- [x] Classify templates as acroform, acroform+xfa, xfa, empty_acroform, or none
- [x] Browser UI: upload a template, see the summary and the field table
- [x] Hardened Helm chart: non-root, read-only rootfs, NetworkPolicy, PDB, Traefik middlewares
- [x] Ingress with cert-manager (letsencrypt-cloudflare) and external-dns
- [x] CI: pytest gate, Docker Hub build, automatic chart image bump for Argo CD
- [x] Smoke tests for startup, security headers, upload rejection, and flat-PDF analysis
- [x] Write docs/ROADMAP.md — two deployment targets, working hypotheses, phase plan
- [x] Write docs/DISCOVERY.md — the admissions workflow questionnaire
- [x] Confirm the domain is admissions screening, not billing, and that 42 CFR Part 2 applies
- [x] Retire scraping and the browser-extension relay in favor of sanctioned payer APIs
- [x] T1 — confirm the VPN'd work machine reaches tiskit.nickknows.net and can upload
- [x] Get the registry screening answers: nsopw.gov, all states, print to PDF, a hit always disqualifies
- [x] Identify the incumbent: Flax Health, an SNF-focused admissions AI, with no behavioral health story
- [x] Write DISCOVERY Part 11 to turn the Flax complaints into a specification
- [ ] Phase 0 — Get the Flax gap list, worst first (question 92); it outranks everything else here
- [ ] Phase 0 — Find out whether Flax touches payer questionnaires or prior auth at all (questions 96, 97)
- [ ] Phase 0 — Find out whether the shared spreadsheet survived Flax, and what it holds that Flax cannot
- [ ] Phase 0 — Confirm whether Flax was bought for a nursing line rather than the recovery facilities
- [ ] Phase 0 — Check whether Flax has an export or an API; this decides complement versus standalone
- [ ] Phase 0 — Ask whether Flax has promised the missing features, before building any of them
- [ ] Phase 0 — Pick the wedge from the gap list; the current bet is level-of-care auth questionnaires
- [ ] Phase 0 — Fix the failing PDF: attempt reader.decrypt("") before rejecting an encrypted file
- [ ] Phase 0 — Obtain the failing file, or any blank form from the same payer, to confirm root cause
- [ ] Phase 0 — Collect a corpus of blank payer forms as test fixtures (blank forms carry no PHI)
- [ ] Phase 0 — Get DISCOVERY Parts 1, 2, 5 and 8 answered once Part 11 is done
- [ ] Phase 0 — Get the shared spreadsheet's column headers (question 16) — decides last mile vs coordination
- [ ] Phase 0 — Inventory the forms: five means the mapping editor can be crude, fifty means it cannot
- [ ] Phase 0 — Identify the underlying EHR or system of record that Flax sits on top of
- [ ] Confirm the employer's policy owner is fine with this before real work touches tiskit, given Flax's BAA
- [ ] Check whether the employer restricts buying software from an employee's family, before the product track
- [ ] Write README.md and CLAUDE.md, both absent, leading with the home-vs-customer distinction
- [ ] Phase 1 — Postgres and Alembic for templates, fields, and mappings; no patient tables
- [ ] Phase 1 — Object storage or a PVC for blank template PDFs, keyed by sha256
- [ ] Phase 1 — Persist analyzer output as form_template and form_field rows
- [ ] Phase 1 — Enable oauth2-proxy: set oidcIssuerUrl, create the tiskit-oauth2-proxy secret, flip enabled
- [ ] Phase 1 — NetworkPolicy egress for the database and object store (currently DNS-only)
- [ ] Phase 1 — Keep /api/templates/analyze stateless for ad-hoc analysis
- [ ] Phase 1 — CI check that fails if a patient-shaped table reaches the home deployment path
- [ ] Phase 2 — IndexedDB schema: providers, patients, documents
- [ ] Phase 2 — Export and import the local store to a file, before any real data goes into it
- [ ] Phase 2 — Provider and patient CRUD in the browser
- [ ] Phase 2 — Attach documents to a patient
- [ ] Phase 2 — Search across the local store
- [ ] Phase 3 — Bundle pdf-lib locally; the CSP is script-src 'self', so no CDN
- [ ] Phase 3 — Mapping editor: template field to record attribute, authored server-side, holding no PHI
- [ ] Phase 3 — Fill AcroForm fields in-browser and download the result, never upload it
- [ ] Phase 3 — Coordinate-overlay fallback for flat PDFs using the stored rect
- [ ] Phase 3 — Clear rejection message for XFA templates, which are already detected
- [ ] Phase 4 — Confirm Availity API access terms and what the customer's admin must authorize
- [ ] Phase 4 — Confirm Optum API terms and which Optum product she actually uses
- [ ] Phase 4 — Retrieve eligibility (270/271) and prior auth / service review (278); 278 matters most here
- [ ] Phase 4 — Map retrieved payer values into template fields, end to end
- [ ] Phase 4 — Evaluate FHIR Provider Access APIs as payers turn them on ahead of 2027-01-01
- [ ] Phase 4 — Establish which registries are actually checked and which publish usable datasets
- [ ] Phase 4 — Pre-fill the registry search and capture the result as evidence; keep the judgment human
- [ ] Phase 4 — Decide what proof each check retains, where it is filed, and how it is produced under audit
