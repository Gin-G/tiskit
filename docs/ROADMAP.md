# tiskit — objectives and roadmap

Status: draft, updated 2026-08-11.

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

The current bet on *which* form: the payer's level-of-care authorization questionnaire and
the concurrent reviews that follow it. Highest repetition, most retyping, and the place
Part 2 bites hardest. See "The incumbent" below for why Flax probably does not cover it.

## Findings so far

- **Her company adopted Flax Health, and she reports it is missing a lot.** The most
  consequential finding to date; it gets its own section below.
- **T1 passed.** Her VPN'd work machine reaches `tiskit.nickknows.net` and can upload.
  Nothing is blocked. This unblocks the entire browser-side design.
- **She uses Availity and Optum** — both multi-payer aggregators, not single insurers.
  Much of the "connect to many payers" problem is already solved for her.
- **The VPN is probably for internal tools, not the payer portals.** Availity and Optum
  are public internet services. The VPN almost certainly fronts their internal admissions
  system and file shares. Low-stakes now that scraping is retired, but it means the
  original constraint was never as tight as it appeared.
- **A PDF failed to analyze.** Root cause not yet confirmed; see Phase 0.
- **Partly answered: what the internal admissions system is.** Flax is now one layer of it.
  But Flax is not a system of record, and whatever sits underneath — a behavioral health
  EHR (Kipu, BestNotes, Alleva, Sunwave, Ritten), a CRM, or spreadsheets — is still
  unidentified and still either the biggest integration target or the biggest competitor.
  The follow-up question is unchanged and still sharper than the first: *why is it not
  already doing this?*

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

## The incumbent — Flax Health

Her company has adopted **Flax Health** (flax.ai) and she reports it is missing a lot. That
one sentence is worth more than most of the discovery document: a tool people already
complain about is a specification, and the complaints are about software rather than
patients, so they carry no PHI and can be collected without any compliance friction.

**Flax is a skilled-nursing product.** Founded 2025, Salt Lake City, $3.5M pre-seed in
September 2025. Three modules, per their own site:

| Module | What they claim |
|---|---|
| Admissions | Summarizes referrals and assesses them against your criteria |
| Intake | Populates the **MDS** form from the referral |
| Billing | Auto-generates appeals using evidence from clinical notes |

Named integrations are MatrixCare and one other post-acute EHR. Nothing on the site mentions
ASAM, addiction treatment, behavioral health, or 42 CFR Part 2. The MDS is a CMS-mandated
nursing home assessment instrument — it does not exist in SUD treatment.

So the working explanation for "missing a lot" is **category mismatch, not immaturity**: an
SUD admissions hub running an adjacent-vertical tool, where the gaps are systematic rather
than incidental. Discovery question 83 tests it directly — was Flax bought for a nursing or
post-acute line and rolled out company-wide, or for her hub specifically?

Caveats: their `/admissions` page 404s, so the above is homepage copy plus press coverage —
marketing, not documentation. And a company this young may be moving into behavioral health
without having said so publicly.

### Why this is good news

- **The market is validated by someone other than us.** Investors funded the premise that
  admissions paperwork automation is a real problem people pay to solve.
- **Hypothesis 1 has external support.** Flax's Intake module pre-populates forms from
  existing patient data — the last-mile hypothesis, built and sold by a team that did
  diligence before building it.
- **The behavioral health vertical is unoccupied by them.** And the compliance surface that
  makes it unattractive to a generalist — Part 2 — is already a first-class constraint here.
- **Budget exists.** Previously unknown, now demonstrated: the company buys tools for this.

### Positioning: complement, do not replace

Flax is installed, presumably under BAA, and already wired to whatever referral portals they
use. Displacing it means winning a procurement fight against an incumbent; filling a gap
beside it does not. Everything below assumes the complement posture until the gap list says
otherwise.

Note the **direction** of Flax's admissions module: a referral arrives and is assessed
against the facility's criteria. That is inbound screening. A level-of-care prior
authorization runs the opposite way — the facility justifying medical necessity outward to a
payer, on that payer's form, repeated at each concurrent review. Different direction,
different document, plausibly untouched. That asymmetry is the current bet; discovery
questions 96 and 97 confirm or kill it.

### Two questions that carry the weight

- **Q102 — did the shared spreadsheet survive Flax?** A team that keeps its bible after
  buying the software meant to replace it is pointing straight at the gap. This settles the
  last-mile / coordination fork better than anything else available, because it is answered
  by what already happened rather than by introspection.
- **Q95 — has Flax promised these features?** Do not build what a funded team ships next
  quarter.

### New constraint

Flax holds real records under the employer's BAA. **Nothing is exported from Flax into
anything personally controlled** — not to the home instance, not onto a laptop, not into a
test fixture. That is precisely the disclosure the two-target rule exists to prevent, made
worse by Part 2. Blank forms and synthetic data only.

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

Hypothesis 3 moved ahead of 1 on the strength of the spreadsheet. Flax now pulls in both
directions at once: a funded team bet on hypothesis 1 hard enough to build and sell it, but
if the spreadsheet is still open next to Flax every day, hypothesis 3 is exactly what Flax
failed to absorb.

Two questions decide it between them. Question 15 ("what does one row represent") — a row
per referral means coordination, a row per form or task means last mile. And question 102
("did the spreadsheet survive Flax"), which is the sharper of the two.

## Phase 0 — Now

Flax reordered this list. The gap list may re-order everything below it in turn, so it goes
first — and it is free of PHI, so there is no compliance reason to wait on it.

- [x] **T1 — Reachability.** Passed; not blocked on the VPN.
- [x] **Identify the incumbent.** Flax Health, skilled-nursing focused. See above.
- [ ] **Get the Flax gap list** (Part 11, question 92). Worst first, in her own words.
- [ ] **Q102 — did the spreadsheet survive Flax?** The sharpest single question available.
- [ ] **Q96 / Q97 — does Flax touch payer questionnaires or prior auth at all?** Confirms or
      kills the level-of-care wedge before any of Phase 3 is built around it.
- [ ] **Q95 — has Flax promised the missing features?** Do not build what is already coming.
- [ ] **Q83 — was Flax bought for a nursing line?** Tests the category-mismatch explanation.
- [ ] **Q103–Q106 — export, API, copy-paste.** Decides complement-with-integration versus
      standalone at the form layer. Their site advertises no API, so assume standalone.
- [ ] **Pick the wedge** from the gap list once it lands, rather than from this document.
- [ ] **Fix the failing PDF.** Likely an empty-owner-password PDF: `analyze_pdf_template`
      raises on `reader.is_encrypted` before attempting `reader.decrypt("")`. Payers
      secure forms this way constantly — permissions-restricted but openable with no
      password. Small fix; needs the failing file (or any blank form from the same payer)
      to confirm. Second candidate is XFA, already detected but not enumerable.
- [ ] **Collect blank forms.** Blank payer forms contain no PHI and can be shared freely.
      A folder of them is the test corpus and costs nothing to assemble.
- [ ] **Run the rest of discovery** — Parts 1, 2, 5 and 8, after Part 11. Part 5b still
      matters: if Availity already hands her the data, the last-mile hypothesis is confirmed.
- [ ] **Form inventory.** Five forms means the mapping editor can be crude; fifty means it
      has to be good.
- [ ] **Employer sign-off** before any real workflow touches tiskit, now that a BAA'd vendor
      holds the same records. Ask the policy owner, not a manager.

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

1. **What is actually missing from Flax?** Now the first question in the document.
   (Part 11, question 92.)
2. Why is she still retyping with Availity, Optum, *and* now Flax in the building? Three
   tools that each move data around, and the typing survived all of them. (Question 69.)
3. Will Flax's own roadmap close the gap before anything here ships? (Question 95.)
4. What does Flax sit on top of — which EHR or CRM is the actual system of record, and why
   is *it* not already doing this?
5. What did the failing PDF actually say? Determines whether the fix is five lines.
6. How many facilities, in how many states? State-by-state screening rules are either the
   hardest part of the problem or the moat.
7. Is the real bottleneck transcription, retrieval, or **coordination** — knowing which
   facility has a bed and what stage each referral is at? If the spreadsheet outlived Flax,
   it is coordination, and that changes the product substantially. (Questions 15 and 102.)
8. Does her employer have a policy on browser-local storage of PHI?
9. Does her employer restrict buying software from an employee's family? Cheap to check
   now, expensive to discover after the product track is underway.
