# tiskit — objectives and roadmap

Status: draft, updated 2026-07-28.

## Two deployment targets, opposite rules

The project serves two purposes that must not be confused, because they have different
answers to "may PHI live on the server?"

| | **Home instance** (`tiskit.nickknows.net`) | **Customer instance** (the product) |
|---|---|---|
| Runs on | Nick's home cluster | Inside the practice's / billing company's own environment |
| Holds PHI? | **Never.** Synthetic and blank-form data only. | Yes — legitimately, under a BAA |
| Purpose | Development, demo, blank template library | The actual product |
| Data model | Server: templates only. PHI (if any) client-side. | Full providers → patients → documents |

**The home instance is a development and demo environment. Real patient data never
reaches it.** Her employer owns the PHI she works with; she is a workforce member, and
moving that data to a personally-controlled server is a disclosure outside the covered
entity's control regardless of how well the cluster is hardened.

The customer instance has no such problem: deployed inside the customer's environment,
under their BAA, using their credentials. The hardened Helm chart already in this repo is
most of what that requires — which is the happy accident that makes the product plausible.

**For her use specifically**, until her employer is a customer: server holds blank
templates and field mappings, the provider → patient hierarchy lives client-side in
IndexedDB on her work machine, and form filling happens in-browser. See "Her workflow"
below.

## The domain

She works in a **central admissions hub** for a company operating multiple long-term
recovery facilities. The job is screening and qualifying prospective residents: verifying
coverage and funding, confirming clinical fit (likely ASAM level-of-care criteria),
running exclusion checks including sex offender registry lookups, and placing people into
an available bed at a facility that matches.

This is **not** medical billing. Reframe accordingly: the forms are intake packets, prior
authorizations for level of care, and screening documentation — not claims.

### 42 CFR Part 2 applies, on top of HIPAA

Substance use disorder records are governed by a separate, stricter federal rule. Consent
requirements are narrower than HIPAA's, and the 2024 final rule's compliance date passed
in February 2026, so it is fully in force. Implications:

- The no-PHI-on-the-home-instance rule is now **doubly** load-bearing. Part 2 data on a
  personal server is worse than ordinary PHI on a personal server.
- **No screen recordings of real work.** A recording of an admissions session is itself a
  Part 2 record. Audio narration only, or a sandbox environment with dummy patients.
- For the product track this is a **differentiator, not just a burden**. Part 2 handling is
  specialized, and generic tools do it badly or not at all. Purpose-built compliance is a
  credible moat in this vertical.

## What tiskit is

**A last-mile form filler.** Something already retrieves the data; tiskit gets it into the
specific form or checklist without a human retyping it.

The existing analyzer (`POST /api/templates/analyze`) is the template-ingestion step: its
output — name, type, page, rect per field — is exactly what a filler needs.

## Findings so far

- **T1 passed.** Her VPN'd work machine reaches `tiskit.nickknows.net` and can upload.
  Nothing is blocked. This unblocks the entire browser-side design.
- **She uses Availity and Optum** — both multi-payer aggregators, not single insurers.
  Much of the "connect to many payers" problem is already solved for her.
- **The VPN is probably for internal tools, not the payer portals.** Availity and Optum
  are public internet services. The VPN almost certainly fronts their internal admissions
  system and file shares. Low-stakes now that scraping is retired, but it means the
  original constraint was never as tight as it appeared.
- **A PDF failed to analyze.** Root cause not yet confirmed; see Phase 0.
- **Unknown and important: what the internal admissions system is.** A behavioral health
  EHR (Kipu, BestNotes, Alleva, Sunwave, Ritten), a CRM, or spreadsheets. This is either
  the biggest integration target or the biggest competitor, and the follow-up question is
  sharper than the first: *why is it not already doing this?*

### What that means for "central connector"

The connector layer is a crowded, partly commoditized category. Clearinghouses and
aggregators (Availity, Waystar, Optum/Change, Office Ally, Trizetto) already move
eligibility, claim status, and prior auth over the X12 rails — 270/271, 276/277, 278 — and
CMS-0057-F requires impacted payers to expose FHIR Provider Access, Payer-to-Payer, and
Prior Auth APIs by **2027-01-01**, roughly six months out. Availity Essentials is free to
providers because payers fund it. Competing there is not attractive.

**But she is already using two aggregators and still retyping.** That gap is the product.
None of those platforms fills anybody's forms. The working hypothesis is that the value is
the last mile, and `docs/DISCOVERY.md` is written to confirm or refute it.

### Scraping is retired

Both Availity and Optum publish documented APIs — Availity's developer program (coverages,
claim status, service reviews / 278) and Optum's former Change Healthcare developer
platform (eligibility, claims, prior auth). Terms and pricing need confirming directly,
but a sanctioned path exists, granted per-organization to the customer's own account.

So the browser-extension relay, the bookmarklet, and every other VPN workaround are **off
the table** — not because they were technically impossible (the extension was viable:
content scripts run in the portal's origin with a live session, relaying via a background
service worker that bypasses CORS), but because a supported integration exists and a
product built on scraping is not sellable to a compliance department.

---

### The shared spreadsheet

Her team runs on a shared spreadsheet they treat as their bible. This is the strongest
signal so far and it shifts the odds between the hypotheses below.

A spreadsheet that a team calls their bible is the system of record, whatever the official
software claims to be. It exists because the real systems do not do something, and its
column headers are a precise, hand-evolved data model for the job — free, already
validated by daily use, and safe to ask about since headers are labels rather than values.
Discovery question 16 asks for them directly.

The failure modes are the usual ones and they are worth confirming: concurrent edits
overwriting each other, no history, no validation, no access control over what may be
Part 2 data sitting in a spreadsheet, and a formula nobody but one person understands.

## Working hypotheses

Stated so the discovery answers can settle them.

1. **Last mile.** The valuable unsolved part is getting information out of whatever system
   holds it and into a specific form or checklist without retyping.
   *Confirmed by:* most time going to retyping; a small number of forms carrying most of
   the volume; forms that are mostly boilerplate plus a few looked-up values; errors that
   are mostly transcription errors.

2. **Retrieval.** The time actually goes to *finding* information, chasing people, and
   waiting on payers, and the typing is trivial. Then the connector is the product after
   all.

3. **Coordination.** The bottleneck is neither — it is knowing which facility has a bed,
   what stage each referral is at, and who is waiting on whom. **The spreadsheet is
   evidence for this one.** If its rows turn out to track pipeline rather than patient
   data, this is the answer, and the product is a workflow tool rather than a form filler.

Hypothesis 3 has moved ahead of 1. Question 15 ("what does one row represent") largely
decides it: a row per referral means coordination, a row per form or task means last mile.

## Phase 0 — Now

- [x] **T1 — Reachability.** Passed; not blocked on the VPN.
- [ ] **Fix the failing PDF.** Likely an empty-owner-password PDF: `analyze_pdf_template`
      raises on `reader.is_encrypted` before attempting `reader.decrypt("")`. Payers
      secure forms this way constantly — permissions-restricted but openable with no
      password. Small fix; needs the failing file (or any blank form from the same payer)
      to confirm. Second candidate is XFA, already detected but not enumerable.
- [ ] **Collect blank forms.** Blank payer forms contain no PHI and can be shared freely.
      A folder of them is the test corpus and costs nothing to assemble.
- [ ] **Run discovery** (`docs/DISCOVERY.md`), especially Part 5b: if Availity already
      hands her the data, the last-mile hypothesis is confirmed.
- [ ] **Form inventory.** Five forms means the mapping editor can be crude; fifty means it
      has to be good.

## Phase 1 — Template library (server, zero PHI)

- [ ] Postgres + Alembic for templates, fields, mappings. **No patient tables.**
- [ ] Object storage (or PVC) for blank template PDFs, keyed by sha256
- [ ] Persist analyzer output as `form_template` + `form_field`
- [ ] Enable oauth2-proxy (populate `oidcIssuerUrl`, create the `tiskit-oauth2-proxy`
      secret, flip `enabled: true`) — the library is not PHI but should not be public
- [ ] NetworkPolicy egress for DB + object store (currently DNS-only)
- [ ] Keep `/api/templates/analyze` stateless for ad-hoc analysis
- [ ] README and CLAUDE.md (both absent), leading with the two-target distinction
- [ ] CI check that fails if a patient-shaped table appears in a migration on the home
      deployment path — makes the constraint enforceable rather than a comment

## Phase 2 — Records (client-side for her; server-side for customers)

- [ ] IndexedDB schema: providers → patients → documents
- [ ] Export/import the store to a local file — build this **before** anyone puts real
      data into something with no backup
- [ ] Provider and patient CRUD
- [ ] Documents attached to a patient
- [ ] Search

## Phase 3 — Fill engine

- [ ] Bundle pdf-lib locally (CSP is `script-src 'self'`, no CDN)
- [ ] Mapping editor: template field → record attribute, authored against the server-side
      field map, saved to the server (mappings hold no PHI)
- [ ] Fill AcroForm fields in-browser; download the result, never upload it
- [ ] Coordinate-overlay fallback for flat PDFs using `rect`
- [ ] Clear rejection message for XFA templates (already detected)

## Phase 4 — Connector (product track only)

- [ ] Confirm Availity API access terms and what the customer's admin must authorize
- [ ] Confirm Optum API terms
- [ ] Eligibility (270/271) and prior auth / service review (278) retrieval — note that
      for admissions, **278 matters more than claims**; this is authorization for a level
      of care, not billing
- [ ] Map retrieved values into template fields — the last mile, end to end
- [ ] Evaluate FHIR Provider Access APIs as payers turn them on through 2027

**Exclusion screening is a second, separate connector** — and possibly the more
defensible one, since no payer aggregator touches it:

- [ ] Establish which registries are actually checked (national at nsopw.gov, specific
      state registries, a paid background service, or several)
- [ ] Note: NSOPW is a public search interface, not an API, and its terms restrict
      automated querying. Some states publish downloadable datasets. Assume this stays
      **human-in-the-loop** — the realistic win is pre-filling the search, capturing the
      result as evidence, and filing it, not automating the judgment
- [ ] Evidence capture and retention: what gets saved as proof a check was run, where it
      is filed, and how it is produced later if audited

---

## Data model

### Server-side (Postgres) — no PHI on the home instance

```
form_template
  id, name, payer_name, version, form_kind (acroform|flat|xfa), page_count,
  storage_key, sha256, created_at, updated_at

form_field
  id, form_template_id, name, type, page, rect, flags, max_length

form_field_mapping
  id, form_template_id, form_field_id, source_expr, transform
  -- source_expr names an attribute ("patient.dob"); it never holds a value

app_user
  id, oidc_subject, email, display_name, role, active, last_seen_at
```

### Records — client-side (IndexedDB) for her; server-side tables on a customer instance

```
provider    { id, name, npi, taxId, type, parentProviderId, createdAt, updatedAt }
patient     { id, externalMrn, firstName, lastName, dob, sex, address, phone, email }
patientProvider { patientId, providerId, relationship, active, since }
insurancePolicy { id, patientId, payerName, memberId, groupNumber, plan, effective* }
document    { id, patientId, providerId, kind, filename, contentType, blob, addedAt }
formInstance { id, formTemplateId, patientId, providerId, status, filledAt, blob }
```

A customer instance adds `audit_event` (HIPAA §164.312(b)) — record *that* PHI was
accessed, never the PHI itself.

Notes:
- `provider.parentProviderId` covers group practice → individual clinician without a
  second table.
- Scale unknown; the model is indifferent. Build for tens, add pagination when a real
  dataset demands it.
- Client-side storage tradeoffs: can be wiped by a policy push or profile reset, no
  backup, no sync, encrypted only by the machine's full-disk encryption. Export/import
  makes it survivable. Treat it as a working cache, not a system of record.

## Open questions

1. Why is she still retyping when Availity and Optum both aggregate payers? (Discovery
   Part 6, question 8 — the single most important answer in the document.)
2. What is the internal admissions system, and why is it not already doing this?
3. What did the failing PDF actually say? Determines whether Phase 0 is a five-line fix.
4. How many facilities, in how many states? State-by-state screening rules are either the
   hardest part of the problem or the moat.
5. Is the real bottleneck transcription, retrieval, or **coordination** — knowing which
   facility has a bed and what stage each referral is at? If her personal spreadsheets
   track pipeline rather than patient data, it is coordination, and that changes the
   product substantially. (Discovery Part 5, question 5 is the tell.)
6. Does her employer have a policy on browser-local storage of PHI?
