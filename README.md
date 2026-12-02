# ResearchWitness

[![CI](https://github.com/Smkzz/ResearchWitness/actions/workflows/ci.yml/badge.svg)](https://github.com/Smkzz/ResearchWitness/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Smkzz/ResearchWitness/actions/workflows/codeql.yml/badge.svg)](https://github.com/Smkzz/ResearchWitness/actions/workflows/codeql.yml)

**Open-source research verification with reproducible, source-linked evidence.**

The installed core verifies narrowly defined claims after an investigator or agent
supplies a formalization and possible counterexample. The installed JATS audit extracts supported count/percentage relationships
and records arithmetic candidates or explicit abstentions. Separate checkout
tools retain guarded metadata discovery and scientific-development comparisons. It does **not** autonomously fact-check any
paper, authenticate publisher origin, establish misconduct or certify conclusions.

**Candidate:** `0.3.1` · **engineering preview, not a scientific-performance result or tagged GitHub Release** · Python 3.11+ · CI tests Python
3.11–3.13 on Ubuntu, Windows and macOS · no installed runtime dependencies · Apache-2.0.

## Agent start and development plan

Every development agent starts with **[AGENTS.md](AGENTS.md)**, then
[the current status](docs/PROJECT_STATUS.md), [the development plan](docs/DEVELOPMENT_PLAN.md)
and [the execution ledger](docs/EXECUTION_STATE.json). The active plan is
`RW-PLAN-2026-10-24`: consolidate existing implementations, establish a benchmark,
add source-bound claim proposals and bounded adversarial search, then measure them.
The plan revision and informal "v4" vision are not package versions or implemented
features. [Continuation instructions](prompts/CONTINUE.md) resume the same queue.

Agents make ordinary technical choices, review and qualified merges autonomously.
Only new safety-sensitive authority or actual unauthorized money use needs a human
decision. Evidence and security gates remain mandatory; missing scientific evidence
is not replaced by an opinion. Default incremental spending authorization is EUR 0.

## Status

The latest verified 0.3.1 engineering-preview baseline on main is
`b06ccc6aac362304cfb59a22d6e07283c50139e5` (2026-12-02). [PR #115](https://github.com/Smkzz/ResearchWitness/pull/115)
passed 13/13 exact-head checks, followed by 11/11 postmerge
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/46815870882) and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/46815870954) jobs.
The [original-source pilot receipt](https://github.com/Smkzz/ResearchWitness/issues/35#issuecomment-7335538224) records a real PMC capture,
exact offline replay, two candidates agreeing with a known published correction,
eight matches and eight abstentions. This previously exposed single-article
result is not an independent discovery, precision/recall estimate or scientific
validation. Independent source-context review remains pending.
See [project status](docs/PROJECT_STATUS.md) for exact receipts. There is no
tagged GitHub Release or PyPI publication; scientific source/rights/reviewer
and protected-custody qualification remain incomplete.

The internal 10-category engineering assessment used owner-accepted AI review,
not an independent human audit, security certification or scientific evaluation.
[Its report](docs/OSS_QUALITY_FINAL.md) is a pinned record. PR #6-#12 remains a separate
unmerged paper-audit/UI/custody stack. Real PDF extraction and Windows managed
metadata acquisition remain unavailable until their boundaries are qualified.
Scientific Wave 3 and sealed confirmatory evaluation have not run.

## Strict source-to-math candidate workflow (RW-MATH-02)

The installed [source-claim compiler](docs/SOURCE_CLAIM_COMPILER.md) accepts only
explicit bounded-real mathematical blocks in exact UTF-8 source bytes. It
can deterministically compile these **candidates** to the existing rational
optimization checker, replay a complete source→model→upper-certificate proof,
or verify a source-bound *formal-model counterexample*. It does **not** infer
unsupported paper prose, authenticate sources or certify publication errors.
Synthetic [examples](examples/source-claim-v1/README.md) and explicit refusal
cases are provided. The `0.3.0` candidate remains restricted to formal models.

## Conservative unmarked mathematical candidate screening (RW-MATH-03)

The optional [literal-sentence scanner](docs/PROSE_MATH_CANDIDATES.md) can now
recognize a narrow class of exact, self-contained English universal inequalities
in unmarked UTF-8 text. For up to three independent bounded real variables and
an affine expression, it reuses the exact checker to prove the formal box bound
or verify a strict counterexample. It **never** concludes that an article's
author asserted the sentence or that the publication contains an error.
All other prose remains uninterpreted; zero candidates is not a clean-paper result.

Run only on source bytes you are permitted to inspect, with an independently
retained SHA-256 of those bytes:

```text
python -m researchwitness.prose_math scan --source examples/prose-math-v1/illustrative-source.txt --expected-source-sha256 SOURCE_SHA256
```

Reports contain original byte anchors and derived mathematics, not raw
quotations. See the documented private-report replay and refusal limits.
This is an engineering development aid, **not** general paper interpretation.

## Current MVP loop

```text
paper and source material
    -> investigator / research agent: claim, assumptions, proposed witness
    -> structured intake with source anchors
    -> deterministic verification and evidence bundle
    -> JSON report, optional HTML and reproducible private ZIP
```

The long-term source-to-discovery goal is broader than this implementation.
Candidate discovery, source interpretation and mathematical verification are
different jobs. `FORMALIZATION_COUNTEREXAMPLE_VERIFIED` proves something about the
supplied formalization/witness; `paper_error_established` remains `false`.
Unsupported inputs are rejected or abstained on, not guessed into a positive.

## First run: one command, no research data required

The candidate wheel installs without third-party runtime dependencies. In a clean
Python 3.11+ environment, run the following using a **fresh** output directory:

```text
python -m researchwitness demo --output work/first-run
```

This creates a synthetic intake, a source-anchored evidence bundle and a small
`demo-result.json` reporting `FORMALIZATION_COUNTEREXAMPLE_VERIFIED` with
`paper_error_established: false` and `contact_readiness: NOT_READY`. The demo
performs no network access, research-paper download or author contact. It never
overwrites an existing output directory. The results are **not** research evidence.

Afterwards, verify the generated bundle with the independently retained digest:

```text
python -m researchwitness verify work/first-run/bundle --as-of 2026-10-04 --expected-bundle-sha256 SHA256_FROM_DEMO_RESULT
```

See [engineering preview installation and boundaries](docs/ENGINEERING_PREVIEW.md)
for clean-wheel installation, the supported CLI surfaces, and data-handling limits.

## Quick start

Install from source; this candidate is not advertised as available on PyPI.
You need Python 3.11+ and Git on PATH:

```text
git clone https://github.com/Smkzz/ResearchWitness.git
cd ResearchWitness
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS/Linux or
`.venv\Scripts\Activate.ps1` in Windows PowerShell, then:

```text
python -m pip install .
python -m researchwitness --version
python -m researchwitness capabilities --json
python -m researchwitness schema intake
```

From the repository root run this **synthetic** example:

<!-- docs-smoke: core -->
```text
python -m researchwitness verify examples/counterexample --as-of 2026-10-04
```

Expected: exit 0, `FORMALIZATION_COUNTEREXAMPLE_VERIFIED` and
`paper_error_established: false`. The fixed date makes the fixture replayable;
it is not the capture date of a new research finding.

### Exit codes and interpretation

Exit 0 means evaluation completed, not that an error was found.
`NO_REFUTATION_AT_WITNESS` is a valid result; `validate-intake` may return
`valid: true` with that witness status. Inspect verdict, source context and readiness
separately. Malformed core inputs normally exit 2 with `INVALID`; argument errors
also exit 2 and may show argparse usage. JATS/PDF audits exit 0 for completed
processing (including abstentions), 2 for unsupported/failed extraction, and the
comparison's `--require-no-regression` exits 3 for its development-gate failure.
None establishes paper-level truth or contact authority.

### Prepare a case, replay and export

Use fresh output directories:

```text
python -m researchwitness scaffold finite_map_fixed_point --output work/fixed-point
python -m researchwitness validate-intake work/fixed-point/audit.json
python -m researchwitness audit work/fixed-point/audit.json --output work/fixed-point-bundle --as-of 2026-10-04
python -m researchwitness verify work/fixed-point-bundle --as-of 2026-10-04
python -m researchwitness report work/fixed-point-bundle --as-of 2026-10-04 --output work/fixed-point-report.html
python -m researchwitness pack work/fixed-point-bundle --as-of 2026-10-04 --output work/fixed-point-evidence.zip
```

The scaffold is synthetic, with an unchecked correction search and unresolved
objection; do not remove objections to present it as real evidence. Report/draft
parent directories must exist. The deterministic ZIP needs a new output filename.
Packing includes only manifested artifacts and reserved generated metadata, not
an entire directory. Intake/verification/export share bounded validation.

## Offline original PMC OAI-PMH → JATS pilot (checkout-only)

For a previously authorized, lawfully retained **original, complete PMC OAI-PMH
`GetRecord` HTTP response entity**, the opt-in checkout utility
[`tools.pmc_oai_jats_pilot`](docs/PMC_OAI_JATS_ONE_SHOT.md) re-derives exact JATS
article bytes, runs the current installed JATS arithmetic review and independently
replays its source-bound results. The input must include a separately retained
SHA-256 pin, strict transfer declaration and matching article ID. No provider
request, source download, publisher authentication or scientific adjudication is
performed by this script. It is **not part of the installed Python wheel**.

```text
python -m tools.pmc_oai_jats_pilot \
  --raw-envelope PRIVATE_RESPONSE.xml \
  --transfer PRIVATE_TRANSFER.json \
  --expected-raw-sha256 PIN_FROM_SEPARATE_TRUSTED_RECORD \
  --document-id PMC11845954 \
  --output-dir FRESH_PRIVATE_OUTPUT --include-structure --include-denominator-trace
```

Only supported JATS relationships are checked; arithmetic discrepancies remain
**unreviewed candidates**. One original PMC GetRecord response was acquired
by an authorized operator and replayed offline on 2026-12-02
([receipt](https://github.com/Smkzz/ResearchWitness/issues/35#issuecomment-7335538224)). It does not recover the old 13 Europe PMC originals
(still 0/13). Public tests use fabricated XML; independent source-context,
multi-family evidence, rights adjudication and protected-custody gates remain
open. See the [prospective next-pilot design](docs/PMC_SELECTION_FRAME.md#prospective-four-family-development-pilot--2026-12-02).

## Local JATS preview UI

```sh
researchwitness ui --no-browser --port 8765 --state-dir /path/to/private/jats-preview
```

Open the printed loopback URL to upload JATS XML, select existing audit slices,
review summaries and the sandboxed HTML report, and export a deterministic,
manifest-pinned replay bundle. JATS XML only on this version: no text, Markdown,
PDF, network retrieval or model calls. Only queued jobs can be cancelled.

**Local preview, not a custody boundary; any local process that can reach the
port with the right Host can obtain the token.** `paper_error_established`
remains false. Human visual/assistive-technology review is pending. Sources and
reports persist locally with bounded retention; deletion is not secure erasure.
See [LOCAL_UI.md](docs/LOCAL_UI.md) for replay, storage and attack-surface limits.

## Installed JATS review (development scope)

The distribution now includes the existing bounded JATS percentage detector without
loading network-discovery tools. It produces unreviewed arithmetic candidates, not a
whole-paper conclusion, misconduct allegation or author-contact authorization.
Use a new output directory (create the parent first):

```text
researchwitness audit-jats examples/synthetic-jats/article.xml --document-id synthetic-jats --output-dir out/installed-jats
researchwitness replay-jats out/installed-jats --expected-manifest-sha256 <manifest-sha256-from-audit>
```

Add --include-structure to audit-jats to include a source-mapped table model
(headers, spans, row labels, footnotes and denominator cues) within the same
private JSON bundle. This does NOT resolve ambiguous populations or adjustment
scope. See [JATS table model](docs/JATS_TABLE_PROJECTION.md).

The bundle stores original XML, structured JSON, escaped offline HTML, and a SHA-256
manifest. Replay re-extracts from the preserved source and checks the exact report.
Save the manifest hash externally if later coherent modification must be detected.
The synthetic example includes one match, one candidate and one abstention.
PDF/OCR and independent scientific evaluation remain unqualified.

### Optional source-mapped unadjusted 2×2 odds ratios

The installed JATS audit also supports a narrow **opt-in** calculation
against four explicit event/non-event counts and a printed *crude* odds ratio
in the same clearly labelled table row. Use an existing parent and a fresh
output path:

```text
python -m researchwitness audit-jats examples/synthetic-jats/odds-ratio.xml --document-id invented-or --output-dir work/odds-review --include-unadjusted-2x2
python -m researchwitness replay-jats work/odds-review --expected-manifest-sha256 HASH_FROM_PRIOR_AUDIT
```

The entirely invented example prints `2.20` where the exact ratio of its
explicit counts rounds to `2.14`. The result is an **unreviewed source-bound
arithmetic candidate**, not a statement that a real paper contains an error.
The review remains separate from percentage findings and is independently
reconstructed from the saved original source when replayed. Missing timepoint, explicit independent-group scope,
orientation, adjustment status, cell disjointness, extra rows, footnotes, spans
or unrecognized table structure cause abstention. There is no PDF access,
publisher authentication or author communication.

See the [strict scope and evidence contract](docs/JATS_2X2_RATIO_REVIEW.md).

### Optional source-mapped JATS prose sample-flow review

The installed `audit-jats --include-prose-flows` option reviews *only* one
source-linked body paragraph at a time for an explicit participant/record
total, exclusions and included remainder. It reuses the existing bounded
sample-flow arithmetic engine. No AI, cross-paragraph inference, second XML
parser, publisher authentication, PDF runtime or external action is activated.

```text
python -m researchwitness audit-jats examples/synthetic-jats/prose-flow.xml --document-id synthetic-flow --output-dir work/prose-flow --include-prose-flows
python -m researchwitness replay-jats work/prose-flow --expected-manifest-sha256 HASH_FROM_PRIOR_AUDIT
```

The entirely invented fixture includes an unreviewed arithmetic mismatch,
a balanced relation and one relation with missing exclusion assumptions.
All are retained in the JSON; HTML candidates are escaped. Every normalized
operand quote is bound to its **entire original XML paragraph** byte range,
not a claim that a character projection supplies exact token byte offsets.
Nested/caption/figure/abstract/quoted prose and multiple paragraphs are never
joined. Negated or unrelated partition claims never establish disjoint
exclusions; skipped body paragraph counts are reported explicitly.
Whole-article coverage and scientific correctness remain unestablished.
See the [narrow review contract](docs/JATS_PROSE_FLOW_REVIEW.md).

### Optional caption-declared SD/SE/n JATS review

For explicitly captioned independent observations with the stated arithmetic
rule **SE = SD / sqrt(n)**, the installed `audit-jats --include-sd-se-n`
option compares the reported standard error with the computed value.
Only supported, unadjusted, source-bound rows are considered. Use a fresh
output directory under an existing parent:

```text
python -m researchwitness audit-jats examples/synthetic-jats/se-statistics.xml --document-id invented-se --output-dir work/se-review --include-sd-se-n
python -m researchwitness replay-jats work/se-review --expected-manifest-sha256 MANIFEST_HASH_SAVED_OUTSIDE_BUNDLE
```

The invented example reports SE 2.9 for n=4, SD=6.0, for which that explicitly
declared formula produces SE near 3.0. Both the displayed SD and SE may
themselves be rounded; the checker reports a discrepancy only if **no**
underlying values within their exact display intervals can satisfy the rule. It is **not** an accusation that a real study
contains an error. The default JATS audit remains unchanged, and optional
review results replay from original XML bytes. Without explicit formula and
independence assumptions, or with complex/adjusted/weighted contexts, the
checker abstains. See [the source and scientific scope](docs/JATS_SD_SE_N_REVIEW.md).

### Original-byte denominator evidence trace (opt-in)

The installed JATS detector already makes conservative percentage/denominator
decisions. The additional `--include-denominator-trace` flag **does not change
those decisions**: it emits a source-linked ledger showing the exact XML
elements for each printed denominator fact and each existing result, including
missing or contradictory numeric clues.

```text
researchwitness audit-jats examples/synthetic-jats/denominator-trace.xml --document-id synthetic-denominator --output-dir work/denominator-evidence --include-denominator-trace
researchwitness replay-jats work/denominator-evidence --expected-manifest-sha256 EXTERNALLY_PRESERVED_DIGEST
```

The default percentage audit is unchanged; the private JSON contains *all*
source-referenced facts and HTML a compact escaped preview (at most eight
facts displayed per relation). Original XML and reported source spans are
reparsed and validated on replay, so a newly invented denominator fact is
not accepted simply because an attacker recomputes the bundle manifest.

This is **not** an independent source-context, population, or statistical
denominator determination. The detector's original arithmetic and abstention
status is retained. A differing denominator may belong to a legitimate
subgroup. See [the denominator evidence contract](docs/JATS_DENOMINATOR_TRACE.md).

### Development denominator-scope reviewer packet

The checkout-only offline `tools.denominator_scope_review` prepares a
source-anchored denominator-fact packet that deliberately omits the existing
detector's chosen numeric base and arithmetic verdict. Two complete reviewer
declarations can then be reconciled while preserving conflicting source
numbers, copied review rows, absent facts, disagreements and uncertainty.

This is a **development annotation protocol only**. Identifiers and reviewer
agreement are not authenticated independence or scientific truth. No real
independently adjudicated dataset is supplied. See the
[review contract](docs/DENOMINATOR_SCOPE_REVIEW.md) and
[fictional example](examples/denominator-scope-review/README.md). Keep real
licensed source and private review files out of public Git.

### Private source-version and rights capture (development only)

The offline, checkout-only `tools.source_capture_manifest` helper records an
operator-supplied original JATS file hash and source record/version identity,
declared retrieval timestamp/route, rights evidence, exposure and
correction/supplement lineage. Source bytes are validated and replayed locally
without downloading or exposing the paper in CLI output. A registry groups
declared versions/corrections into conservative work families, detecting
duplicate bytes even under new version IDs and broken parent chains.

**No publisher authenticity, legal permission, timestamp, reviewer identity or
scientific family independence is verified by this tool.** Real-paper source
bytes and manifests are private inputs and are not part of the public
regression corpus. See the [capture contract](docs/SOURCE_CAPTURE_LINEAGE.md)
and [synthetic example](examples/source-capture/README.md). This does not
grant protected custody or confirmatory evaluation access.

### Pinned Europe PMC historical source recovery (RW-01Q1)

The [offline-first historical source-recovery tool](docs/HISTORICAL_SOURCE_RECOVERY.md)
and [13-record hash index](examples/historical-source-recovery/wave1-source-index.json)
make the **October 5, 2026 developer-exposed** wave-1 JATS article
snapshots explicitly recoverable and verifiable *only* against their
original exact source-byte length and SHA-256. The index contains
nine original-paper identities and four correction identities, **not
full paper text or independent labels**. Normal audit mode uses no
network and does not write sources. Actual provider recovery is
explicitly opt-in, allows only the official Europe PMC HTTPS XML
endpoint, blocks redirects, caps requests and rejects changed
publication bodies rather than relabeling them as the old version.
No egress permission, copyright licence, old transport authenticity
or scientific performance is granted by this utility. The actual
[RW-01Q same-source research comparison](https://github.com/Smkzz/ResearchWitness/issues/50)
remains `blocked_evidence` until real permitted source bytes and
independently grounded context reviews become available.

### Real-paper development evidence and honest current scope

[The 2026-10-06 real-paper evidence review](docs/HISTORICAL_EXPOSED_REAL_PAPER_EVIDENCE.md)
separates a 9-paper rendered-JATS-to-Markdown development screen from
33-source direct JATS experimental-branch replays. In the later **old,
unmerged** source-mapped branch only 2 of 16 known correction-backed issues
were eligible for checking; 33 of 33 documents had incomplete coverage,
and 8 of 12 candidate items remained unresolved. These post-hoc exposed
results are not current-main precision/recall or proof that a new PRISMA
checker improves real error detection. The next priority is permission-cleared
original-source acquisition and an independently grounded **same-source
development comparison**, not a synthetic-only accuracy claim.

### Opt-in JATS participant category totals (RW-01R)

`researchwitness audit-jats --include-count-totals` now optionally checks
the exact integer sum of **source-declared mutually exclusive and exhaustive**
participant categories against an explicit final `Total` row in a clean
two-column JATS table. Every operand is bound to the original XML cell bytes
and the check is replayed with the installed source/manifest bundle.
Missingness, ambiguous scope, overlapping categories, footnotes and complex
tables **abstain**. A mismatched total is an *unreviewed candidate*, never
proof that a published paper is wrong. See
[the narrow count-total contract](docs/JATS_COUNT_TOTALS.md).
The older October 2026 exposed correction labels have **not** been rerun or
reclassified as eligible for this new mechanism.

### Installed PRISMA review of explicit JATS record flow (RW-01P)

`researchwitness audit-jats --include-prisma-flows` now optionally checks a
narrow **single original JATS body paragraph** explicitly listing records
identified, duplicates removed and records screened in PRISMA/systematic-review
context. The exact integer relation is `identified - duplicates = screened`.
The original XML paragraph element bytes, normalized quote and source hash
remain linked in the report and independently replayed in the evidence
bundle. Unsupported contexts abstain; mismatches are **unreviewed candidates,
not confirmed research errors**. This selectively ports an older unmerged
development source mapper without replacing the bounded current parser.
See [PRISMA workflow and limitations](docs/JATS_PRISMA_FLOW.md). No general
PRISMA diagram, full-paper or scientific-quality assurance is implied.

### Preselected PMC source frame (RW-01O2)

The [separately pinned private selection frame](docs/PMC_SELECTION_FRAME.md)
binds exact PMC OAI identifiers, work family/version and correction lineage
to the complete RW-01O1 attempt ledger. It **rejects omitted selected
articles or silent source substitutions**, and explicitly records
`not_attempted` entries instead of treating them as failed provider calls.
The original unframed v1 ledger remains a limited development diagnostic;
future real-source pilot reports use the framed v2 command. Neither a local
SHA-256 commitment nor a matching record count authenticates the timing of
selection, real publisher retrieval, permissions or scientific truth.

### Private real-source pilot denominator ledger (RW-01O1)

The offline, checkout-only [PMC pilot intake ledger](docs/PMC_PILOT_LEDGER.md)
requires every selected development article/version to be accounted for as
unavailable, rights-excluded, explicitly parser-refused, fully source-chain
replayed but review-pending, or paired developer-review-submitted. It reuses
RW-01M/N/K/J/L byte/version/packet replay and registry checks for captured
records, emits only aggregate counts and never silently removes failures.
**No actual PMC response or scientifically independent paper label has
been collected by this tool**; official provider acquisition, legal rights
review and genuinely separated source adjudication remain external gates.

### Raw PMC OAI-PMH source-identity derivation (RW-01M)

The checkout-only offline [PMC envelope adapter](docs/PMC_OAI_ENVELOPE.md)
preserves a supplied complete OAI-PMH response digest and original article byte
span, then derives a separately hashed standalone JATS source. It records any
inherited namespace declarations inserted in the derived XML and supports exact
replay. It never fetches an article, authenticates origin or licence, or turns
development reviews into independent labels. Keep raw responses and receipts
private; real provider capture and custody gates remain unqualified.

### Source-version-bound development review

The checkout-only [RW-01L binding](docs/SOURCE_REVIEW_BINDING.md) checks that an RW-01K original-JATS capture manifest and an RW-01J denominator review packet refer to **exactly the same source bytes and declared version**. Optional completed source-linked review records remain unauthenticated development annotations, never protected or scientifically adjudicated labels.

The checkout-only [RW-01N full development chain](docs/PMC_OAI_ENVELOPE.md#rw-01n-enforce-the-complete-declared-identity-chain) binds the raw PMC transfer, derived JATS, RW-01K manifest and RW-01J/L review packet with separately pinned hashes. It is a replay of declarations, not proof of acquisition, rights, independent adjudication or scientific validity.

## Agent intake format

The agent supplies `audit.json` beside referenced source files. Schemas are available
through `python -m researchwitness schema intake` and
[schemas/intake.schema.json](schemas/intake.schema.json). Record exact source/version,
capture assertion, correction evidence, one atomic claim, assumptions/exclusions,
quote, formalization, witness and unresolved objections. Follow
[the investigation protocol](prompts/AGENT_PROTOCOL.md).

`quote_offset` is a **zero-based byte offset into original source bytes**, matching
the UTF-8 quote, not a character index. Supply it when the quote repeats. A source
hash or quote match establishes byte consistency, not publisher authenticity.

## Deterministic verifier plugins

`capabilities --json` lists ten bounded families with contracts, limits and examples:

| Family | Scope of the supplied witness |
|---|---|
| Scalar/radical comparison | Exact rational comparison with certified square-root enclosures. |
| Polynomial upper-bound witness | Polynomial evaluation at a supplied bounded-domain point. |
| Rational-expression upper-bound witness | Exact closed rational AST evaluation at one point, not a global inequality. |
| Binary UC functional | QEH-derived finite independent-source regression check. |
| Finite-field polynomial solution-count residue | Exhaustive enumeration under a hard work budget. |
| Quadratic/quartic residue rule | Parameter residue classification and point-count check. |
| Finite self-map fixed-point conclusion | Fixed points of an explicit finite map; theorem premises stay separate. |
| Finite graph chromatic lower bound | A supplied proper coloring refutes a larger lower bound; no optimal search. |
| Finite PMF bound | Event probability/expectation for a supplied distribution, not population inference. |
| Modular linear-system certificate | A supplied solution or left-annihilator certificate for the encoded system. |

The graph checker accepts 1–256 vertices and at most 8,192 edges. See
[EXPRESSION_DSL.md](docs/EXPRESSION_DSL.md), [PROTOCOL.md](docs/PROTOCOL.md) and
[synthetic examples](examples/). Unsupported mathematics is not approximated into
an unrelated scalar check. Future certificate extensions follow RW-08.

## Source-checkout research-audit tools

The wheel installs `researchwitness`, not `tools/`. From the **repository root** in
the activated environment install optional development dependencies:

```text
python -m pip install -e '.[dev]'
```

These include `jsonschema`; a core-only install is not sufficient for source tools.

### Offline JATS audit

Use the invented local fixture without a network request:

<!-- docs-smoke: jats -->
```text
python -m tools.research_audit audit examples/synthetic-jats/article.xml --document-id synthetic-jats --format jats --json-output out/synthetic-jats/audit.json --markdown-output out/synthetic-jats/audit.md
```

Expected: two tables, three relationships, one arithmetic match, one mismatch
candidate and one abstention. `4/50` is `8.00%`; one fixture row prints `8.10%`.
The other table lacks an explicit denominator. All findings stay `unreviewed`,
scientific error `not_established`, and provenance `unverified_local`.

The command creates JSON/Markdown directories and repeats identical outputs
idempotently; different existing reports are not overwritten. Use fresh outputs
when inputs/code change. Own permitted sources need honest provenance assertions.
See [OFFLINE_RESEARCH_AUDIT.md](docs/OFFLINE_RESEARCH_AUDIT.md) for limits and comparison.

### Public metadata discovery

The separate collector retrieves leads through approved HTTPS services and inherited
managed proxy controls, not paper full text. Rate/response/redirect limits remain;
access denial is not bypassed by a different route. Windows discovery remains blocked
pending ACL qualification, separately from installed-core Windows support. Follow
[SCIENTIFIC_CANDIDATE_REVIEW.md](docs/SCIENTIFIC_CANDIDATE_REVIEW.md). Development-discovered
cases never become untouched holdouts merely by being reviewed later.

### PDF aid

Real PDF extraction is **not qualified**. It needs a reviewed SHA-256-pinned minimal
Poppler image and real Docker isolation/resource/cleanup evidence. There is no host
fallback. Mock tests do not lift the gate. See
[PDF_SANDBOX_QUALIFICATION.md](docs/PDF_SANDBOX_QUALIFICATION.md); do not use developer
aids on protected evaluation material.

## Research protocol draft (offline)

The checkout tool `python -m tools.research_preregistration` validates a
prospective **study draft** with study/arm commitments, work-family sampling
rules, primary detection and negative false-alarm endpoints, alpha allocation,
resource caps, zero incremental spend and no interim sealed looks. A synthetic
example is in `examples/synthetic-study-registration/draft.json`. See
[the preregistration guide](docs/RESEARCH_STUDY_REGISTRATION.md).
It neither runs a study nor verifies statistical power/independent custody.

The offline [RW-04E exact family analysis](docs/EXACT_FAMILY_ANALYSIS.md)
replays a draft-pinned development paired comparison and calculates exact
positive-family discordance plus a conservative negative-family
false-alarm-increase bound. At the example's 0.025 safety alpha, 86 independent
negative families with zero alarms in both arms are needed to clear a
5-percentage-point harm margin; 15 families do not suffice. This is a numerical
design feasibility result, **not** an independent scientific validation,
registered experiment, actual power calculation or permission to use sealed data.

The separate [RW-04F hypothetical power planner](docs/POWER_FEASIBILITY.md)
uses exact paired-discordance probabilities rather than equating a minimum
test count with adequate study power. In the invented 25%-versus-10%
candidate-only/baseline-only scenario, reaching 80% primary-test power
with a 10-point practical improvement target first requires **129 independent
positive families**. The zero/zero-alarm safety minimum of 86 negative
families is **not** an 80%-powered safety plan: with a hypothetical 98%
per-family probability of neither arm alarming, only about 17.6% of
86-family samples have all zero alarms. No actual source labels,
pre-outcome registration or scientific improvement are implied.

The follow-on [RW-04G paired negative-alarm power engine](docs/JOINT_POWER_FEASIBILITY.md)
computes the probability of passing the **actual conservative safety
bound** from all four invented *paired* negative outcomes, then multiplies
the primary and safety probabilities only under explicit hypothetical
cross-stratum independence. In the source-free 129-positive/86-negative
example, primary power is 80.28%, negative safety pass probability 42.17%,
and the **joint success chance only 33.85%**. Thus 215 is not a powered
real study design. No independently obtained source, label or study outcome
was used or certified.

## Real-paper validation and benchmark

The executable historical fixtures include a 2007 elliptic-curve corrigendum over
`F_29` and a 2012 finite-map conclusion. These three replay cases are development
reproductions, not untouched discoveries. Earlier 0.2.0 notes also mention cases
whose runnable bundles are absent from the recovered tree; they are historical
claims, not freshly reproduced evidence. The frozen 15-case mechanism screen is
not an end-to-end paper benchmark. See [validation assets](validation/) and
[the historical record](docs/VALIDATION.md).

The v1/v2 percentage studies remain developer-exposed, with their failures and
adjudication limits preserved. They establish no independent general precision/
recall. [BENCHMARK_PROTOCOL.md](docs/BENCHMARK_PROTOCOL.md) specifies future measurement;
it is not an already frozen or completed evaluation.

## Contact readiness

`READY_FOR_USER_REVIEW` is the unchanged legacy draft-readiness result. It requires
a verified formalization counterexample and conservative context gates; it does
not authenticate the source, resolve all possible interpretations or authorize
contact. `author_contact_authorized` stays `false`. For an eligible bundle,
`python -m researchwitness contact-draft BUNDLE --as-of YYYY-MM-DD --output inquiry.txt`
creates a local draft. An agent may prepare it autonomously; sending remains outside
this software and needs a separate safety decision. The synthetic scaffold stays
`NOT_READY` intentionally. Never remove its objections to manufacture eligibility.

## Evidence integrity and security

Bundles bind source bytes/quote offsets, formalization, witness, correction evidence,
objections and manifests. `subject_sha256` commits to the verification question;
`bundle_sha256` to the bundle. A separately trusted expected-bundle hash detects
later byte changes, not original truth. The core has no network, LLM, optimizer,
paper-code execution or dynamic loading. It rejects/bounds unsafe JSON, paths/links,
special files, excessive inputs and work. Read [SECURITY.md](SECURITY.md) for local
process, quiescent-directory and source-origin assumptions.

## Development

Use a real Git checkout with Git on PATH and the activated environment. The release
gate uses `--no-build-isolation`, so install its backend explicitly:

```text
python -m pip install 'setuptools>=68'
python -m pip install -e '.[dev]'
python -m ruff check .
python -m coverage run -m pytest -q
python -m coverage report
python -m coverage report --include='researchwitness/*.py' --fail-under=90
python benchmarks/run_synthetic.py
python validation/mvp_real/run_validation.py
python tools/quality_gate.py
```

Follow [CONTRIBUTING.md](CONTRIBUTING.md) and [RELEASING.md](docs/RELEASING.md) for
reviewed staging, checksum regeneration, exact-head checks and qualified releases.
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and issue templates apply. Do not post private
material or sensitive security reports publicly. Current capabilities are indexed
in [PROJECT_STATUS.md](docs/PROJECT_STATUS.md); historical evidence stays unchanged.

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

## Source-declared sentence attribution (RW-MATH-04)

The optional [context-attribution layer](docs/PROSE_ATTRIBUTION.md) accepts an
**exact three-line declaration** around one existing RW-MATH-03 literal
sentence, labeling it asserted, quoted, negated, hypothetical or corrected
**only as a source declaration**. In the synthetic
[example](examples/prose-attribution-v1/illustrative-source.txt), the same
mathematically false sentence appears as both a declared assertion and a
quotation. Exact mathematical evidence is identical but its declared
context differs. Neither label authenticates an author or reports a paper
error. Run `python -m researchwitness.prose_attribution scan --source FILE
--expected-source-sha256 SHA` and follow the separately pinned replay
instructions. This is an opt-in engineering aid, not automatic paper analysis.
