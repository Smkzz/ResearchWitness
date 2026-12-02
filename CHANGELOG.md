# Changelog

## 0.3.1 — engineering preview candidate — UNRELEASED

- [PR #115](https://github.com/Smkzz/ResearchWitness/pull/115) adds a narrow JATS Archiving 1.4 PMC envelope profile
  with unique PMCID and concordant ALI/article-level licence declarations.
  The operator's [2026-12-02 original-source receipt](https://github.com/Smkzz/ResearchWitness/issues/35#issuecomment-7335538224) records that
  full replay reproduced all 18 frozen source-linked findings without
  changing arithmetic detection. Two candidates agree with a known correction;
  eight matches and eight abstentions are retained. The final PR head passed
  13/13 checks; the merged commit passed 11/11 postmerge CI/CodeQL jobs.
  Independent scientific review, multi-family validation and historical
  source recovery are still pending. No new scientific-accuracy claim.

- RW-04L: optional frozen-arm replay of exact alarm and no-alarm outcomes on
  explicitly marked affine box models. Baseline misses and clean negatives
  count only when every family member has a replayed completed non-alarm.
  A synthetic fixture reaches the existing numeric gate; scientific evidence
  and protected evaluation status are unchanged.
- RW-04K: optional replay-bound aggregation in the paired development
  comparison and exact family analysis. With per-arm evidence roots and run
  pins, only outcomes backed by RW-04I replay of accepted formal refutations
  count; every other eligible family stays in the denominator as unverified.
  Declaration-only exact analysis can no longer report a numerical pass
  (`declared_thresholds_met_not_replay_verified`; schema v2). Adversarial tests
  cover forged certificate/candidate hashes, missing or non-refuting bundles
  and relabelled abstentions. No scientific validation is claimed.
- RW-04J: gate the exact development analysis's negative-relationship minimum
  on distinct eligible `(source_sha256, interpretation_sha256)` pairs, not
  repeated work/version rows. Report distinct and raw counts and flag duplicate
  representations while preserving legacy output counts and family statistics.
  This deduplicates declared identities; it does not verify a relationship
  census, scientific labels or paper errors. Review and exact-head CI pending.
- Package the independently checked 0.3.0 offline verifier and newly merged
  [RW-01O3 PR #76](https://github.com/Smkzz/ResearchWitness/pull/76)
  checkout-only PMC original-response/JATS pilot under a new pinned version.
  The OAI helper is in the **source ZIP**, not the installed wheel.
- Reconcile technical acceptance of PR #76 (13/13 exact-head checks, 11/11
  postmerge main CI/CodeQL) while retaining the RW-01/O/Q scientific evidence
  blockers, original-response custody and unmet independent rights/review gates.
- Update first-run, source-utility, version and citation instructions.
  No new runtime dependency, source download, paper-error allegation, author
  contact, protected study evaluation or paid service is added.
- [PR #77](https://github.com/Smkzz/ResearchWitness/pull/77) merged
  to protected main as `e92c93cb904cafe4c093fcd78c903492e33b45d1`.
  Exact-head PR checks and separate postmerge main
  [CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41918316046) and
  [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41918316227)
  were successful. This version has **not** been tagged/published on GitHub
  Releases or PyPI. No independently validated scientific accuracy is claimed.

### Original-response private-output containment — 2026-11-05

- Harden the checkout-only PMC OAI/JATS pilot so a caller cannot accidentally
  write original research XML into the source checkout (including an extracted
  ZIP without `.git`) or any Git/Mercurial/SVN working tree. Examine resolved
  parent aliases before creating output; fail with a fixed diagnostic code.
- Preserve the original input pins, the separately private successful output
  workflow and scientific-uncertainty flags. This limits accidental VCS leaks;
  it **cannot** prove that an arbitrary filesystem location is private or that
  article rights are verified. Add cross-platform adversarial tests.
- [PR #78](https://github.com/Smkzz/ResearchWitness/pull/78) merged as
  `090e230223e00c14722de3cb33d5494d8fa77d96` after 13/13 exact-head checks. Independent
  [main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41949465883)
  and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41949466016)
  passed 11/11 postmerge jobs. This is engineering acceptance, not a
  tagged publication, provider-original acquisition, or scientific accuracy result.

## 0.3.0 — engineering preview candidate — UNRELEASED

### RW-01O3 original PMC OAI → JATS checkout adapter (merged) — 2026-11-04

- Add a narrow offline utility that consumes an externally retained full PMC
  OAI-PMH `GetRecord` response, derives the JATS article, runs installed JATS
  arithmetic review, independently replays the saved JATS result and writes a
  final completion receipt only after both checks pass.
- Pin and check source bytes, requested identifier, transfer declaration,
  derived JATS and replay identities. Reject malformed/mismatched input and
  existing output directories; distinguish a partial directory from success.
- Add fabricated OAI-positive and negative-control tests, including simulated
  interruptions, changed result identities, symlinks and hardlinks.
- No actual original PMC11845954 HTTP entity, source authenticity, independent
  article rights review, scientific error discovery or evaluation has been
  verified; [PR #76](https://github.com/Smkzz/ResearchWitness/pull/76)
  passed 13/13 exact-head checks and 11/11 postmerge main checks.


- Prepare a Python 3.11+ offline package based on the accepted exact-rational
  proof core, installed source-bound audit aids, and registered developer-only
  evidence accounting. Preserve historical scientific-evaluation gates.
- Add `researchwitness demo --output FRESH_DIR`: end-to-end packaged synthetic
  scaffold, audit, proof replay and machine-readable evidence bundle. It returns
  explicit non-scientific, non-contact flags and never overwrites a directory.
- Add install/first-run/replay guidance and clean-wheel regression coverage;
  ensure old immutable development records retain their original versions.
- [PR #75](https://github.com/Smkzz/ResearchWitness/pull/75) passed
  exact-head and postmerge checks; commit `8df6c0b47ecfeb6575efac9edf1c3e6eb33e0d84`.
  No tagged GitHub Release, PyPI publication, independent scientific accuracy,
  protected-source run, author contact or research-error finding is asserted.

## 0.3.0.dev0 — on main — UNRELEASED

### RW-04I: replay accepted development proof receipts — 2026-11-01

- Add an optional checkout-only evidence-bound mode that re-derives the
  exact RW-MATH-02 source formalization and checks each claimed accepted
  **formal-refutation point** against the installed rational verifier.
- Require independently supplied registry/protocol/run pins; source, candidate
  and point byte pins; a single explicitly marked source block; and exact
  source-block identity. Missing/invalid evidence refuses an audited score.
- Preserve the RW-04A score's original registered work-family denominators,
  incomplete/abstained cases and emitted negative-family alarms unchanged.
- Add synthetic mutation, boundary, CLI and optimized-Python regression tests.
  No independent source labels, private corpus, scientific accuracy, general
  paper attribution, paid provider, protected evaluation or release is claimed.
  See [the v1 contract](docs/DEVELOPMENT_ARTIFACT_REPLAY.md).


### RW-MATH-04: source-declared literal context — 2026-11-01

- Add an opt-in three-line, exact-byte source declaration for one unchanged
  RW-MATH-03 inequality: asserted, quoted, negated, hypothetical or corrected.
  Roles remain self-declared, never authenticated author or publication intent.
- Preserve identical rational mathematical results and certificate for the
  same asserted/quoted sentence. Reparse matching source-byte/line anchors;
  reject nested/partial/malformed markers, stale external pins and tampered
  private-report replay.
- Add fabricated same-document negative control, adversarial syntax/hash tests,
  and clean installed-wheel smoke. No paid service, private paper, publication
  accusation, source/custody waiver, or new runtime dependency.
- Package remains UNRELEASED. Source-origin authentication and complete
  scientific claim understanding are not established.
- [PR #70](https://github.com/Smkzz/ResearchWitness/pull/70) merged as
  `ceca3c3453071a1606a7c46caf6e870402e78d1f` after exact-head 13/13 and postmerge main
  11/11 checks. No release, paper-level attribution or scientific claim.



### RW-MATH-03: unmarked literal sentence screening — 2026-11-01

- Add an optional offline screen for exact, self-contained universal inequalities
  over one to three bounded real variables in ordinary UTF-8 lines; retain exact
  source-byte spans and separately supplied SHA-256 commitments without
  normalizing whitespace, Unicode or line endings.
- Reuse the installed exact rational upper-certificate verifier and feasible-point
  checker. Prove or refute **only** the extracted formal model's claim, returning
  exact maximum, a checked attaining point and any strict rational violation.
- Expose audit counts for unrecognized and unsupported candidate-like text;
  preserve permanent ambiguity about surrounding quotations, author intent,
  source legitimacy and complete paper coverage. No paper error verdict.
- Add deterministic private-report replay, exclusive output, bounded parsing,
  adversarial syntax/pin tests and synthetic examples. No new dependency,
  source download, protected research data or external contact.
- Keep original RW-MATH-02 marked claims and all scientific evidence gates intact.


### RW-MATH-02: bounded source claim compilation and replay — 2026-11-01

- Merged as [PR #62](https://github.com/Smkzz/ResearchWitness/pull/62)
  at `ac3272fba5eaa4f99918452e7022fb4e6ebba4bd`; exact PR checks
  13/13 and independent postmerge main checks 11/11 succeeded.

- Add the installed, source-byte-anchored controlled-markup claim compiler for
  explicit bounded-real affine objectives, linear constraints and bilinear
  product relations; preserve exact UTF-8 spans and candidate identity.
- Replay source, hints, canonical model and a complete exact rational proof
  with distinct externally supplied hashes and strict claim-bound binding.
  Also verify exact feasible points that refute a formal bound.
- Reject unsupported ordinary prose, approximate/ambiguous expressions,
  negation/comments, unsupported AST nodes, substitutions, stale pins and
  missing/incorrect source or proof identities. No dynamic evaluation or
  installed runtime dependency is introduced.
- Include synthetic positive/refutable/unsupported fixtures and independent
  mathematical-verifier reuse. No original source, private proof corpus,
  protected labels, scientific accuracy, new egress or external outreach.
  Source-block compilation is a proposal, not article-level interpretation.

### RW-MATH-01: reusable exact optimization certificates — 2026-10-31

- Add an optional installed, solver-free rational checker for supplied bounded
  linear/bilinear models, complete dyadic partitions and dual certificates.
- Add a separately AI-authored integer reference checker with bottom-up coverage,
  exact feasible-point verification and six synthetic transfer examples.
- Add bounded checkout-only SciPy proposal search; every admitted proof is checked
  exactly, with failures and exhausted budgets reported as inconclusive.
- Cover input pins, unsupported inputs, file/link safety, optimized Python,
  repinned corruptions, false optimality, residual arithmetic and coverage holes.
- See [the supported contract](docs/EXACT_OPTIMIZATION_CERTIFICATES.md) and
  [qualification scope](validation/rw-math-01/README.md). No private research
  sources, correspondence, proof corpus, external outreach or new dependencies
  are included. This is not automatic paper interpretation or scientific
  accuracy validation; the package remains UNRELEASED.

### Public correction and independent pilot handoff — 2026-10-30

- Record a public version-history update for arXiv:2404.12790v2,
  expressly separating an author-reported correction from an
  independently checked mathematical proof, a journal erratum and
  installed ResearchWitness product evidence.
- Publish an actionable zero-spend pilot handoff for original-source
  operators and genuinely separate source/correction reviewers.
  No private correspondence, script, licensed full-text or research
  labels are added; the 0/13 historical source and custody gates remain.

### RW-04H: hypothetical study dependence and missingness bounds — 2026-10-29

- Add a fully offline, source-free bounded rational tool computing sharp
  Fréchet bounds on a joint endpoint success chance, without assuming
  independence of positive and negative endpoint events.
- Add an exact binomial complete-family quota planner with conservative
  union-bound cross-stratum guarantee under explicitly **invented**,
  independent-within-stratum missingness; no power/retention multiplication.
- Document 22.45%–42.17% marginal-based bounds versus the earlier 33.85%
  independence scenario, and illustrative 152+102 enrolled families for
  129+86 complete families at invented 10% loss.
- Seven new synthetic focused tests, no empirical source, protected data,
  source-truth labels, rights qualification or scientific validation. PR #57
  exact-head and postmerge checks passed; package remains UNRELEASED.

### RW-01Q1: exact historical Europe PMC source recovery (pre-empirical) — 2026-10-28

- Preserve the original public October 5 JATS manifest's **13 exact
  source-hash/byte commitments** (nine originals, four corrections) in
  a source-free exposed-development recovery index.
- Add zero-network default private-cache auditing. Optional bounded
  provider recovery requires pre-existing egress and article rights,
  accepts only official HTTPS and unchanged historical original-body
  SHA/length, refuses redirects and forbids silent overwrites.
- Report all missing, drifted, rights-ambiguous, blocked and recovered
  cases while keeping complete historical sample and no new science claim.
- Actual original provider bodies could not be recovered in the
  current network-disabled environment. RW-01Q real-paper validation,
  independent source labels and RW-01O PMC raw envelopes remain open.

### RW-01R: explicit source-anchored count-only participant table totals — 2026-10-28

- Add a narrowly scoped opt-in source-mapped integer sum check for exactly
  two-column JATS participant category tables with an explicit
  mutually-exclusive-and-exhaustive statement and a final unique Total row.
- Reject unresolved layout, category overlap, footnotes, weighted/adjusted
  contexts, missingness, malformed counts and ambiguous population grouping.
- Provide original XML cell anchors, guarded candidate-only HTML and
  source/manifest-bound replay through `audit-jats --include-count-totals`.
- No real-paper sensitivity, independently checked corrections or protected
  source power is established by synthetic/engineering tests.

### RW-01P: installed source-mapped PRISMA arithmetic review — 2026-10-28

- Selectively port the previously scoped explicit PRISMA record-removal mapper
  from unmerged PR #11 through the current strict original-byte JATS model.
- Add opt-in `audit-jats --include-prisma-flows`, source-mapped whole-paragraph
  byte spans, bounded exact stage arithmetic, HTML candidate disclosure and
  independent source/manifest replay; avoid any trusted-core expansion.
- Ambiguous stages, multiple database contexts, unsupported syntax, diagrams
  and cross-paragraph joins remain unsupported/abstained. No real-paper
  improvement, external rights, independent labels or holdout has been proven.

### RW-01O2: prevent post-outcome pilot source selection changes — 2026-10-27

- Add separately pinned, strict outcome-free PMC source selection frame with
  exact OAI identifiers, work-family/version and correction-parent lineage.
- Require the entire private pilot ledger to account for every chosen record,
  including explicit `not_attempted`, and match source/transfer metadata
  on the **same replay read**, not a separate mutable preflight.
- Preserve legacy unframed v1 development diagnostics while the framed v2
  path rejects silent article substitution/omission. Frame digests do not
  prove pre-outcome timing, rights, independent labels or real scientific power.

### RW-01O1: private PMC pilot original-evidence accounting — 2026-10-27

- Add offline private-input ledger across 2–5 declared work families with
  acquisition failures, licence exclusions and replay-verified parser refusals.
  Every source-captured entry replays the full RW-01M/N/K/J/L raw-to-review
  chain, and the captured-family registry checks duplicate source bytes
  and declared correction/supplement lineage.
- Preserve unreviewed/missing study outcomes and produce sanitized aggregate
  accounting without paper IDs, source text or reviewer rationale.
- Source origin, actual rights, review independence and scientific error
  detection remain expressly unverified. Tests are synthetic only.

### RW-04G: hypothetical paired negative safety and combined study power — 2026-10-27

- Add bounded exact integer bivariate outcome calculation for all four
  within-family negative alarm patterns, using the unchanged outward-conservative
  RW-04E Bonferroni Clopper-Pearson family-level safety criterion.
- Calculate the primary and negative safety pass chances separately, multiplying
  them only under a declared hypothetical between-strata independence assumption.
- Invented 129-positive/86-negative-family example: 80.28% primary pass,
  42.17% negative safety pass, and just 33.85% combined success. None
  of these numbers is an observed real-paper accuracy or scientific-power result.

### RW-04F: exact hypothetical family-level power design — 2026-10-27

- Add bounded exact multinomial/binomial paired-discordance primary-test
  power search under explicitly invented positive-family probabilities, with
  strict preregistration draft hash/alpha/practical-effect binding.
- Derive the necessary zero/zero-alarm negative-family safety threshold by
  exact rational inequality and display the probability of obtaining zero
  alarms under an invented joint silence model. It does **not** certify
  safety-test power or combined statistical power.
- Record example: 129 positive families for a hypothetical 80%-powered
  primary test and 86 negative families for zero/zero safety feasibility;
  98% per-family joint silence yields only ~17.6% probability of all
  86 remaining silent. No real sources, labels, custody or scientific claim.

### RW-04E: exact family-level statistical development diagnostics — 2026-10-27

- Add offline integer-exact paired discordance calculation and outward-conservative
  Bonferroni Clopper-Pearson harm bound with separately validated preregistration
  draft, arm resource/identity links and missingness safeguards.
- Demonstrate that the example's 5-point safety margin requires at least 86
  independent negative families with zero emitted alarms in both arms; the
  historical 15-family minimum is not a sufficient sample-size gate.
- Keep exposed/synthetic numerical thresholds distinct from independent source
  truth, scientific improvement, sealed custody and post-outcome power claims.

### RW-01N: complete offline development-source identity replay — 2026-10-26

- Bind the already-derived PMC JATS bytes to RW-01K private capture metadata and RW-01J/L source-scope review packets, checking separately pinned stage digests and exact source, route, time and licence declarations.
- Add synthetic cross-stage mismatch and CLI regressions. No authentic provider transfer, independent scientific reviewer, real-source corpus, source licence verification, new privilege, paid call or sealed evaluation is claimed.

### RW-01M: offline PMC OAI-PMH response-to-JATS derivation — 2026-10-26

- Add checkout-only replayable original-response and article-byte-span identity,
  strict GetRecord/PMCID and declared-license matching, safe inherited-namespace
  derivation with a separate JATS SHA-256, and private exclusive-file output.
- Reject ambiguous/malformed content and inconsistent transfer declarations.
  Tests are synthetic; there is no network fetch, verified publisher provenance,
  independent source/rights review, protected custody or scientific-performance claim.

### RW-01L: source-version-bound review packets — 2026-10-26

- Add an offline checkout-only bridge between RW-01K capture replay and RW-01J source-fact packet/review reconciliation; reject stale metadata, mismatched bytes, external digests and incomplete reviewer pairs.
- Preserve all non-authentication/scientific limitations. Add synthetic validation regressions with no paid provider, protected custody or new verifier capabilities.


### Source capture and declared version lineage (RW-01K) — 2026-10-26

- Add checkout-only, offline bounded JATS source capture/replay that records
  original byte hash, declared retrieval/version/rights/exposure metadata and
  explicit nonauthenticated provenance without publishing raw source text.
- Add pinned developer-version registry grouping articles with their
  revisions/corrections/supplements, refusing duplicated independent families,
  broken/circular parent chains and inconsistent declarations.
- Add source/rights/correction/lineage adversarial tests and private capture
  instructions. No independent publisher/license adjudication, gold corpus,
  protected custody, paid provider, live fetch or verifier authority change.


### Denominator scope development-review packet (RW-01J) — 2026-10-26

- Add a checkout-only offline JATS source-fact annotation packet over the
  qualified original-byte trace, with the detector's decisions excluded from
  the reviewer-facing view. Fact ordering uses original XML position.
- Require full source/packet commitments, a complete separate pair of reviewer
  records and exact original source-fact references. Record conflicts,
  copied reviews, abstentions and disagreements without pretending to
  authenticate reviewer independence or determine scientific truth.
- Add synthetic-only regressions for source/packet tampering, missing or
  invented fact references, incorrect external pins, JSON and review controls.
- No real independently adjudicated corpus, protected data, paid service,
  trusted verifier change, PDF activation or new scientific accuracy claim.


### Source-anchored denominator evidence tracing (RW-01I) - 2026-10-26

- Add an opt-in `audit-jats --include-denominator-trace` over the **existing**
  bounded percentage detector, preserving resolved, conditional and
  ambiguous outcomes without importing the legacy 46-KiB semantic resolver.
- Recompute any supplied detector result against original XML before
  tracing numeric source fact roles and original element byte/path anchors.
  Reject missing/fabricated references, source version changes or overflow.
- Add a private JSON audit ledger, escaped HTML preview, manifest-validated
  replay, synthetic competing/direct/missing-denominator fixtures,
  negative/tamper tests and clean installed-wheel smoke.
- No assumption that equal numbers prove compatible population scopes;
  no real-paper error claim, no trusted core family or custody privileges.


### Optional source-mapped JATS SD/SE/n arithmetic - 2026-10-26

- Adapt the narrow legacy statistics source checker to the current original-byte
  JATS table projection, retaining source row/header mapping and fail-closed
  ambiguity rules. Require a caption declaring independent observations and
  the SE = SD / sqrt(n) relationship before comparing. Reject negated,
  panel-only or missingness contexts, and use exact rational arithmetic to
  check *both* displayed SD and SE rounding intervals before raising a
  discrepancy candidate.
- Add `audit-jats --include-sd-se-n`, source-anchored private JSON and escaped
  HTML review, deterministic report/replay, an invented fixture, original and
  new hard-negative regression tests and installed-wheel smoke checks.
- No new trusted proof family, global scientific accuracy claim, PDF/custody,
  network provider, author outreach, expenses or release.


### Opt-in JATS source-mapped single-paragraph flow review - 2026-10-26

- Selectively reuse the narrow legacy PR #11 prose sample-flow adapter and
  current `paper_flow` arithmetic model, replacing its old XML parser dependency
  with optional original-byte JATS body-paragraph projection.
- Add `audit-jats --include-prose-flows` with all mapped results, source
  paragraph element byte spans, explicit abstentions, private JSON/escaped
  HTML and same-source recomputation on manifest-validated replay.
- Preserve installed wheel/offline regression tests and synthetic positive,
  negative, omitted-source, scope, negated/unrelated partition wording,
  displaced quotations, overflow, overlap and tamper scenarios.
- Developer-exposed arithmetic review only; no paper error certification,
  source authentication, PDF or protected custody permission.


### Opt-in source-mapped unadjusted odds ratio review - 2026-10-26

- Adapt the reviewed legacy PR #11 same-row crude 2×2 arithmetic detector
  to the installed, original-byte-preserving JATS projection without importing
  the older XML-normalizing parser. Retain explicit group/timepoint and strict
  source-layout/context checks; refusals and caps remain visible.
  A caption-level independent-group declaration is required; matched, paired,
  conditional and stratified contexts are unsupported.
- Add optional `audit-jats --include-unadjusted-2x2` JSON/escaped HTML review
  and deterministic bundle replay. The default review remains percentage-only.
- Add invented positive, consistent and hard-negative fixtures, tamper cases,
  source-byte anchors and clean-wheel smoke. These are unreviewed arithmetic
  candidates, not scientific results, protected data or a new core proof family.


### Explicit sample-flow helper - 2026-10-26

- Selectively reuse unchanged legacy flow types, bounded count arithmetic and
  retained regression tests. Only explicit complete, disjoint and same-scope
  count flows are supported; ambiguous relationships abstain. No automatic
  source extraction, new trusted proof family or scientific discovery claim.


### Prospective study design contract (RW-04D) — 2026-10-26

- Add strict offline future-study **draft** validation and canonical digest with
  a public JSON Schema and entirely synthetic pilot declaration.
- Require two pinned method arms, work-family sampling rules, separate primary
  detection/safety false-alarm endpoints, preallocated alpha, missingness,
  study cost/time limits, stop rules, explicit exposure and unqualified custody.
- A valid draft is never called a frozen, adequately powered or independently
  evaluated experiment. No sealed material, spending or external registration
  is touched.



### Rich JATS table projection candidate - 2026-10-26

- Add optional audit-jats --include-structure output of source-bound
  PaperDocument tables from the existing original-byte parser.
- Preserve headers, spans, row labels, footnotes, typed lexemes and
  detector denominator evidence; flag uncertain or malformed structures.
- Include the optional structure in manifest-validated replay without
  changing the smaller default audit path. No new trusted checker,
  scientific accuracy, protected custody, PDF or paid-provider claim.


### Paired development comparison candidate - 2026-10-26

- Add a strict paired development-result comparer reusing the existing
  receipt scorer, preserving unknown outcomes and all registered work families.
- Require identical registered schedules, external commitments and resource
  limits across arms. Report only descriptive missing-outcome bounds, not
  statistical confidence, independent truth or an established superiority claim.
- Add synthetic regressions for partial runs, rejected certificates, mismatched
  budgets and pins, CLI output and repeatability.

### Installed offline JATS review candidate - 2026-10-26

- Reuse the existing JATS parser inside the installed wheel, preserving old
  checkout module imports and direct script entry points.
- Remove the parser's dependency on network-discovery modules and use a fully
  specified Decimal context for exact percentage display arithmetic.
- Add `audit-jats` and `replay-jats`, source and JSON/HTML review bundles,
  strict manifest checks and a clean-wheel smoke check. No whole-paper verdict,
  real PDF/custody qualification or scientific accuracy claim is made.


### Source-bound development execution - 2026-10-25

- Preserved the canonical immutable source model from the legacy paper-audit stack
  and bridged current JATS results to original-byte element anchors and numeric
  assertions without changing denominator/abstention semantics.
- Added independent exact percentage replay, registered source-only JATS execution,
  bounded private code snapshots, emission-preserving journals and read-only recovery.
- Added a runnable three-case synthetic demonstration and source/runner regressions.
  This does not complete the installed audit product, scientific benchmark or
  native PDF/Windows/custody qualification; existing trusted checker families,
  protocol schemas and frozen evidence remain unchanged.

### Initial implementation slices - 2026-10-24

- Selectively integrated the standalone 2x2 calculator, strict input handling and
  fully isolated Decimal context, with original scenario and differential tests.
- Added the offline development receipt scorer with externally pinned registrations,
  complete denominator accounting and explicit supplied-declaration limitations.
- Corrected canonical CLI bytes on Windows. These were partial RW-01/RW-04 slices,
  not a complete paper-audit integration or independent scientific evaluation.

### Autonomous development plan - 2026-10-24

- Added canonical AGENTS.md, provider/continuation pointers, a 12-package dependency
  plan, machine-readable execution state, decision log and benchmark specification.
- Recorded standing autonomous engineering authority: human decisions only for new
  safety-sensitive authority or actual unauthorized spending; default incremental
  budget EUR 0. Scientific evidence/security gates are not relaxed.
- Aligned active status, architecture, roadmap, contribution/release and investigation
  instructions; distinguished planned compiler/search/benchmark work from available
  code and engineering previews from scientifically supported claims.
- Corrected export metadata documentation and changed discovery examples to use fresh
  campaign paths instead of overwriting historical evidence.
- Included agent entry points in the source archive inventory and added documentation/
  task-graph consistency tests. No runtime verifier algorithm, label or frozen study
  was changed; no planned research component is implemented by this documentation.

### Public repository audit fixes

- Reserve generated export filenames and their directory prefixes, including
  `contact-readiness.json`, so evidence packing cannot overwrite manifested bytes.
- Align intake validation and its packaged JSON Schema with bundle identifier,
  unique-list and list-size rules; malformed checker-kind values are rejected
  through the normal invalid-input response.
- Apply the 64 MiB cumulative artifact limit and generated-path checks during
  both intake validation and preparation, before creating an output bundle.

### Integrated PR #13 and post-merge documentation

- Merged guarded public metadata discovery and separate source-checkout JATS
  percentage audits, source-bound comparison and JSON/Markdown reports.
- Added v1/v2 reference-annotation contracts, source anchors, conservative
  denominator/missing-data abstentions and exact percentage-feasibility helpers.
- Added fail-closed PDF runner preparation, hard-link input rejection and a
  Windows managed-discovery ownership guard. Real PDF qualification and Windows
  managed acquisition remain unavailable under the documented conditions.
- Restricted release selection to reviewed Git-index paths with portable-name,
  collision, link and unstaged-file checks; tested deterministic source ZIPs.
- Added Python 3.11–3.13 CI on Ubuntu, Windows and macOS, Ruff, visible coverage,
  a 90% verifier-core coverage floor and separate dated dependency evidence.
- Preserved LF checkout/report bytes and made path-collision tests independent
  of the host filesystem's case behavior.
- Documented the actual merged state, current/historical evidence separation,
  build/development prerequisites, checksum regeneration, command verdicts and
  UTF-8 byte offsets; added a synthetic JATS example and documentation regressions.

### Earlier verifier-wave changes

- Added bounded rational-expression, finite-graph coloring, finite-PMF probability/expectation, and modular linear-system verifiers.
- Added per-family exact resource contracts and replayable synthetic examples to `capabilities --json`.
- Added agent-intake JSON Schema, packaged schema access, synthetic `scaffold`, and read-only `validate-intake` CLI commands.
- Fixed multiline intake values from reshaping generated contact drafts by rendering claim and scope as quoted blocks and normalizing subject fields to one line.
- Preserved the frozen 15-case screen and added a separate post-wave representability review; no sealed holdout or new-paper discovery evaluation is claimed.
- This development candidate is not a published release. See `docs/ROADMAP.md` for the release gate.

## 0.2.0 — 2026-10-04 — MVP research preview

This section preserves the historical development record. It does not assert
that a GitHub Release exists or that every historical case is executable in
the current tree; see [the validation record](docs/VALIDATION.md).

### Product workflow

- Added `audit` intake flow for research agents.
- Added automatic evidence-bundle construction and unique quote anchoring.
- Added machine-readable `capabilities` output for verifier routing.
- Added static offline HTML evidence reports.
- Added conservative `READY_FOR_USER_REVIEW` / `NOT_READY` contact-readiness policy.
- Added author-inquiry draft generation; sending remains outside the product.

### Verifier coverage

- Retained scalar/radical, polynomial and QEH binary-UC checkers.
- Added bounded finite-field polynomial solution-count residue verification.
- Added quadratic/quartic power-class + point-count residue verification.
- Added finite self-map fixed-point conclusion verification.
- Added hard finite-field enumeration/work budgets.

### Validation

- Replayed previous network-reliability and QTT real-paper validation cases without regression.
- Added end-to-end MVP historical validation for the 2007 elliptic-curve corrigendum (`p=29,c=4` and `c=7`).
- Added the 2012 modular-metric fixed-point counterexample as a conclusion-only case with the unverified theorem premise preserved as an objection.

### Scope

ResearchWitness still certifies only supported formalization/witness relationships. `paper_error_established` remains false and `author_contact_authorized` remains false.

## 1.0.0-internal — 2026-10-04

Internal pre-MVP deterministic-core qualification artifact. It was never recommended as a broadly validated public research-verifier release; the public preview line was reset to `0.2.x` after real-paper coverage testing.
