# RW-01O2: a separately pinned private selection frame for the PMC pilot

**Status:** engineering safeguard for the source-exposed development cohort.
This is not an independently time-stamped preregistration, authenticated
publisher retrieval, publisher-permitted reuse, independently adjudicated
science or a protected/sealed evaluation. No network operation is performed.

## The scientific accounting problem solved

The RW-01O1 private attempt ledger records and replays all rows **that it
contains**, but its hash does not prove those were all cases originally
selected. For example, someone could remove a difficult third paper,
recalculate the ledger digest and still get a valid two-paper report.

RW-01O2 therefore introduces a **separately committed, outcome-free list of
source identities**. The later complete attempt ledger must match that list
*exactly* before any source chain is processed. Every selected item must be
present, including `not_attempted`, failed acquisitions, licence exclusions,
replayed parser refusals and still-unreviewed source captures.

The full selection frame remains **private**. A checksum can establish
continuity with a separately saved frame; it cannot establish that the frame
was created before viewing study outcomes. A genuinely independent
pre-outcome timestamp and custodian are separate, still-unqualified gates.

## Selection frame v1

Exactly these top-level keys are allowed:

```json
{
  "schema_version": "rw-private-pmc-selection-frame.v1",
  "partition": "development_exposed",
  "selection": "operator_declared_not_time_authenticated",
  "records": [
    {
      "record_id": "demo-original",
      "family_id": "demo-family-a",
      "version_id": "v1",
      "oai_identifier": "oai:pubmedcentral.nih.gov:12345",
      "kind": "article",
      "parent_record_id": null
    },
    {
      "record_id": "demo-second",
      "family_id": "demo-family-b",
      "version_id": "v1",
      "oai_identifier": "oai:pubmedcentral.nih.gov:67890",
      "kind": "article",
      "parent_record_id": null
    }
  ]
}
```

These numeric OAI identifiers are *invented example identities*, not real
article assertions. The frame declares 2–12 selected source/version
records from 2–5 independent *declared* work families. It contains
**no results, labels, licence approvals, actual transfers or timestamps**.

A record identifies the exact article to attempt via official PMC
`GetRecord` with `metadataPrefix=pmc`, its declared work family/version
and whether it is an initial article, correction, supplement or revision.
Corrections and supplements must name a selected parent of the same family.
Revisions reuse their parent's OAI identity; records with the same OAI
identity cannot be counted as distinct independent families. Cyclic
parent relationships, repeated records or family/version combinations,
incomplete family counts and cross-family identifier reuse are refused.

## Required private v2 replay procedure

1. **Before attempting selected articles**, write the private selection
   frame into an already-authorized private work area and retain its
   canonical sorted-key ASCII/JSON + LF SHA-256 independently. For genuine
   scientific preregistration, an actually independent custodian must
   additionally preserve the protocol, scope and timestamp. A self-declared
   local hash is *not* that authority.
2. Build a private RW-01O1 attempt ledger with **exactly one row per frame
   record**, preserving the same record/family/version keys. Use outcome
   `not_attempted` with `reason=null`, `files=null`, `pins=null`
   before work begins. Never fabricate a provider failure as a placeholder.
3. When an article is legally acquired through an **already approved**
   official PMC retrieval environment, record its actual transfer/time,
   article-specific rights and private raw bytes, and complete RW-01M/N/K/J/L
   evidence. The attempted `transfer.requested_identifier` must exactly
   match its selected `oai_identifier`. For accepted captures,
   `metadata.kind` and `metadata.parent_record_id` must match the
   selection frame, in addition to the existing source/version constraints.
   Parser-refused cases must likewise bind the originally requested OAI ID.
4. Supply **both** separately saved canonical SHA-256 values to the
   dedicated framed CLI; retain output only under appropriate private
   storage controls.

```text
python -m tools.pmc_pilot_selection_frame \
  --frame PRIVATE_SELECTION_FRAME.json \
  --expected-frame-sha256 PREVIOUSLY_STORED_FRAME_DIGEST \
  --ledger PRIVATE_PILOT_LEDGER.json \
  --private-root PRIVATE_SOURCE_DIRECTORY \
  --expected-ledger-sha256 PREVIOUSLY_STORED_LEDGER_DIGEST
```

A full report includes original bounded RW-01O1 chain replay/attempt
counts plus `selection_frame_sha256`,
`selection_frame_coverage=all_selected_record_ids_accounted`,
`selected_attempts_not_yet_run`,
`selected_attempts_with_declared_outcomes` and
`source_identifiers_and_lineage_match_frame=true`. It explicitly returns
`pre_outcome_frame_timing_authenticated=false`,
`independent_scientific_labels_established=false` and
`scientific_detection_improvement_established=false`.

The **legacy** `python -m tools.pmc_pilot_ledger` remains available
only for *unframed* source-accounting development diagnostics. Its older
v1 result cannot claim population completeness. Use the new framed CLI
for future RW-01O development-pilot reporting.

## Precise protection and remaining gaps

- This protects **against omissions and source substitutions relative to
  the provided separately pinned frame**, not against a dishonest original
  frame, re-pinning after outcomes, publication bias, dataset overlap or
  altered official retrieval logs.
- Work families remain researcher/operator declarations. Byte hashes,
  matching OAI identifiers and a valid parent graph do not authenticate
  article rights, versions, publisher identity or scientific independence.
- A `not_attempted` row contributes to the selected denominator; it is
  neither a successful acquisition nor an observed failure.
- The frame and its identifiers remain private. Only sanitized counts
  and digest continuity are emitted; even a frame digest is not proof of
  independence or chronological preregistration.
- This offline, network-disabled tool cannot acquire original HTTP response
  bodies or authenticate rights and reviewers. One operator-acquired original
  was replayed on 2026-12-02 ([receipt](https://github.com/Smkzz/ResearchWitness/issues/35#issuecomment-7335538224)); this known-correction
  development case is not an independent label set. Do not use CI egress,
  a search snippet or an alternate tool to bypass a runtime restriction.
- Protected evaluation still requires RW-03/RW-05 custody qualification
  and fresh, genuinely untouched materials; this feature does not open
  those gates.

## Prospective four-family development pilot — 2026-12-02

**Design fixed before any new sampling query; no actual cohort selected or
independently preregistered.** This proposed next RW-01O development slice
is a feasibility check, not a powered or sealed experiment. It does not
grant a new retrieval, storage, reviewer-contact or security permission.
The single previously authorized GetRecord request was consumed on
2026-12-02. Proceed with provider calls only under a separately established
bounded authority and existing approved runtime/private destination.

### Selection and frozen identities

- Target exactly four new primary research families: two with an explicit
  indexed published-erratum link and two with no indexed correction link
  in the saved metadata snapshot. Neither stratum is a truth label; absence
  of an erratum is not evidence that a paper has no errors. The choice of
  randomized trials and January–March 2025 is an engineering feasibility
  decision made without examining new candidate identities or results.
- Use only the official PubMed ESearch and EFetch metadata interfaces
  ([PubMed search guide](https://pubmed.ncbi.nlm.nih.gov/help/);
  [E-utilities](https://www.ncbi.nlm.nih.gov/books/NBK25499/)).
  The literal query is
  `"Randomized Controlled Trial"[pt] AND "pubmed pmc"[sb] AND ("2025/01/01"[dp] : "2025/03/31"[dp])`.
  Preserve the response, actual query translation, UTC time, count,
  full PMID list and exact metadata byte digests privately. Require a
  complete ESearch result (retmax 10000; stop if count exceeds cap or
  IDs are incomplete). EFetch in sequential batches of at most 200 IDs,
  at most 50 batches; no concurrent calls or automatic retries. Use
  only bibliographic identifiers, publication types, date, linked
  erratum/revision status and trial/family metadata for selection, not
  abstracts, numerical results or correction content.
- Require a unique PMCID and unambiguous primary article identity. Use
  explicit PubMed correction metadata for stratum assignment. Unknown,
  conflicting, retracted or expression-of-concern identities do not qualify
  for either selection stratum. Preserve all preselection exclusions and
  reasons. Consolidate linked versions and duplicate trial families; apply
  a privately frozen, complete prior-exposure exclusion list (including
  PMC11845954/PMC12063958 and all earlier development and historical cases).
  If exposure history cannot be checked, stop rather than certify novelty.
- Within each stratum, rank eligible families by lowercase hex SHA-256
  of the UTF-8 string `RW-01O4-20261202|<canonical-primary-PMID>`,
  using the lowest numeric eligible PMID as the family representative
  and numeric PMID as the tie-break. Take the first two in each stratum.
  If fewer than two are eligible in either stratum, stop inconclusive;
  do not widen the date range or change the seed after seeing the results.
  Retain the full screened denominator and ranks. The four selected
  primary IDs form the private v1 selection frame; initialize every
  ledger row to `not_attempted`. Keep related erratum/version identifiers
  and metadata in a separate private lineage record.
- Pin the entire sampling metadata, exposure exclusion list, selection
  frame and audit configurations separately before obtaining any selected
  full text. Require actual role separation and an independent pre-outcome
  receipt for any claim of independent preregistration. Otherwise describe
  the resulting pilot as operator-declared and development-exposed.

### Execution and labels

- Proposed maximum: four sequential primary full-text PMC GetRecord
  attempts, one per selected family, only after article-specific rights
  precheck. No substitution, retry, extra full-text route or replacement
  after the frame is frozen. Respect the [official PMC OAI rules](https://pmc.ncbi.nlm.nih.gov/tools/oai).
  Record exact decoded response, provider status/time/identity, actual
  version, licence links and SHA-256 in the private ledger. If an attempted
  response is unavailable, rights-excluded, parser-refused, a corrected
  version, or reveals a related family, retain the original selection and
  outcome. If a valid ledger state or lineage cannot be represented, report
  the blocked/inconclusive record; never fabricate the version or review.
- Use the accepted offline envelope adapter at
  `b06ccc6aac362304cfb59a22d6e07283c50139e5`. Freeze the numerical candidate at that same commit
  and the historical comparison arm at
  `ad80c4103ae64ec82f0207ee373c5a7cbbb0f032` before selection.
  Run the same default percentage audit on identical derived bytes, with
  the same explicit structure/trace configuration in both arms. Replay
  each arm with its own implementation fingerprints and retained manifest.
  An unsupported arm is an abstention/refusal, not a negative result.
  Do not alter parser or detector rules after observing these cases;
  a repair becomes a separately identified exposed development result.
- Two substantively independent reviewers must inventory supported
  percentage relationships and their source-context denominators across
  the selected source, not merely review alarms. Record per-relationship
  eligibility, explicit source anchors, denominator, arithmetic validity,
  ambiguous contexts and disagreement. Withhold detector outputs and
  correction text/stratum from reviewers where possible; record any
  inadvertent exposure. Freeze both reviews before unblinding algorithm
  outputs and linked correction content, then reconcile transparently.
  A correction index is not the independent label; a source showing an
  updated value must be interpreted as that actual captured version.
  No reviewer independence is inferred from model personas or names.
- Report all four selected families, attempted/available/rights-eligible/
  replayed/reviewed counts, relation-level adjudicated positives and
  negatives, matches, misses, false alarms, abstentions, unsupported
  regions, unresolved context and family conflicts. Use only independently
  supported labels for descriptive agreement; preserve all unknowns and
  do not publish identifiers, full text or accusations. With four
  purposefully stratified families, there is no population precision,
  recall, superiority, safety-rate or discovery-rate claim. Preserve
  historical recovery 0/13 as a separate task.

This is a fixed *design proposal*, not a completed selection, scientific
preregistration, or acquisition receipt. No new metadata or full-text query
was run to create it. The exact selected IDs and labels must stay private.

All committed tests use **invented** XML and OAI identifiers. The tool
never acquires, modifies, publishes or contacts any paper or author.
