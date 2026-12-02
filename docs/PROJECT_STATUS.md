# Project status

## 2026-12-02: original PMC response captured and replayed (development-exposed)

The operator's [2026-12-02 original-source receipt](https://github.com/Smkzz/ResearchWitness/issues/35#issuecomment-7335538224) records one HTTP 200 PMC GetRecord capture and replay of the development-exposed article, 8 arithmetic matches, 2 correction-concordant candidates and 8 abstentions. All 18 original source locations were checked. [PR #115](https://github.com/Smkzz/ResearchWitness/pull/115) fixed only the offline JATS Archiving 1.4 envelope and nested licence syntax, reproducing the frozen numerical findings. Independent scientific review remains pending.

The authorized native operator reports one successful GetRecord at
2026-12-02 04:53:06 UTC, 72,344 decoded bytes. The previously exposed source
is PMC11845954.1. The source and individual review material remain private.
The original supplied capture package refused the nested licence markup;
the private transport observation retained the response without retry.
The old numerical auditor (`ad80c4103ae64ec82f0207ee373c5a7cbbb0f032`)
replayed the exact article span; the later format repair reproduced its
frozen 18 results from the full envelope. The known correction concordance
is limited to two Table 2 percentage cells; the manually checked Fisher
p-value is not an automated detection. No out-of-sample accuracy, novel
error discovery or independent scientific judgement is established.

Engineering receipts: PR #115 final head `de02875a9e46321923075b7983d37fec622320b6` (13/13 exact-head checks);
merged main `b06ccc6aac362304cfb59a22d6e07283c50139e5`,
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/46815870882) and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/46815870954) successful (11/11 postmerge jobs).
The present documentation reconciliation verifies these GitHub receipts;
it does not independently inspect or authenticate the private original bytes.

**Next evidence gate:** prospective outcome-free selection of four new
development-only work families, complete private attempt accounting and
separate substantive source-context review. See
[the prospective design](PMC_SELECTION_FRAME.md#prospective-four-family-development-pilot--2026-12-02).
No new full-text request is authorized by this record. RW-01O and RW-01Q
remain open, historical exact recovery remains 0/13, and protected custody
and PDF execution remain unqualified. Older dated entries below preserve
their historical evidence boundaries.

## Synthetic-only custody worker port

The offline worker from source PR #12 (`78b26e2`) is ported as synthetic-only
engineering code, separate from the installed verifier wheel. The CLI refuses
all commands without `--dev-root` before production preflight or store access.
Production is disabled pending Sami's separate security review; protected
custody **NOT RUN**, not custody-qualified. No private sources, production
installation or historical qualification results are imported by this port.
The existing pytest matrix collects the worker unittest suite; the release job
also exercises the offline synthetic zipapp. These are engineering checks only.

PR #108 (merge `91c170c`, head `6c3c748`, 14/14 exact-head CI and Devin Review
0 findings) adds bounded,
locked synthetic recovery: `recover` and import retries remove exact interrupted
write temporaries and hash-valid unreferenced objects only after validating the
import ledger and object integrity. Failed imports best-effort roll back only
newly created objects before manifest commit. Verification remains read-only;
referenced objects, records and manifest-based seals are preserved.
PR #110 (merge `0173072`, head `6d75e6d`, 14/14 exact-head CI and Devin Review
with no issues found) merged persistent OS
advisory locks and V3 recovery after holder death, never deleting the lock file
or taking over a live V3 holder. Legacy V2 takeover requires explicit recover
and an operator assertion; unknown markers fail closed. Network filesystems are
unsupported. The separate `custody-stale-lock-recovery` production prerequisite
is done with the PR #110 engineering receipt. Production disabled / NOT RUN /
not qualified / awaiting Sami's security
review remain unchanged.

Never delete `audit/.exclusive-lock` by hand: deleting it while a holder is live
lets a second process acquire a lock on a new inode. Stop all workers, then use
`recover`; leave unknown-content locks for manual review without deletion.

**As of:** 2026-12-02
**Version:** `0.3.1` (technically accepted engineering preview on main)
**Release:** NO tagged GitHub Release / no PyPI upload
**Branch:** protected `main`
**Verified engineering baseline main:** `b06ccc6aac362304cfb59a22d6e07283c50139e5`

The current development instructions are [AGENTS.md](../AGENTS.md),
[DEVELOPMENT_PLAN.md](DEVELOPMENT_PLAN.md) and [EXECUTION_STATE.json](EXECUTION_STATE.json).
New changes require their own exact-head checks; historical green runs do not
qualify a later commit. A plan, source bridge or execution runner does not establish
independent scientific performance or qualify PDF/custody execution.

## Denominator trace follow-ups — merged engineering receipt

Base: main `da7c28b`; branch:
`devin/1795391107-denominator-trace-followups`. Commits `dc1ce89`, `dd942d1`,
`0d5af12` and `330fde6` cover exact-replay documentation, v3 comparison semantics,
the defensive missing-cell contract and shared detector/projection execution.
Every product report fingerprints its implementation, so plain and trace bundles
must be replayed with the implementation commit that created them; replay remains
strict. Trace v3 counts only differing existing bases as disagreement and records
resolver selections without detector bases separately. The missing projected-cell
fallback remains defense in depth and is covered by a contract-bypassing test.
Private paths let products run the detector once and project at most once, while
public adapters retain full supplied-report recomputation and comparison.

Synthetic tests cover all 128 product-mode combinations on populated and empty
XML, invalid input, public adapters, missing/equal/different bases and unchanged
detector findings; existing fabricated-report rejection tests remain applicable.
PR #107 merged head `2cf7b5115bca921eca7399f686827218d419305f` as
`bf08705cb81c357e6d6d699a32090c762e4efcef`. Exact-head checks observed:
14/14 PASS, including Devin Review with no issues found. The PR review records
engineering Verdict: APPROVE at that head. Post-merge checks observed at
`bf08705`: 11/11 PASS (nine Python/platform matrix jobs, Release gate and Analyze
Python). Evidence links and the closed lease are in EXECUTION_STATE.json.
Detector decisions and arithmetic
are unchanged; no scientific adjudication or PDF/custody qualification is claimed.

## Advisory denominator resolver port — pre-merge receipt

Base: main `4389217`; source resolver: closed PR #11 head `6843593`.
Branch: `devin/1795389451-denominator-provenance-port`. Trace v2 adds a
deterministic fail-closed scope-first resolver report over original-byte Tables,
without changing detector decisions. The resolver is advisory, not adjudication.
Only the standalone resolver was imported; no legacy audit/arithmetic/replay stack.
Synthetic Table and JATS tests cover local and broader bases, ambiguity,
missing explicit bases, missing projected cells and unchanged detector results.
Local acceptance commands: Ruff, full coverage (core >=90%), quality gate.
Results belong to the implementation commit receipt; no exact-head CI, separate
review, merge or postmerge success is claimed here. No reviewer is invented.
PDF qualification and protected custody gates are unchanged.

PR #106's Devin Review raised five reproducible synthetic failures at
`7a54b14`: ignored printed ratios, cross-body subgroup leakage, unsupported
header layouts resolving, lost invalid-candidate evidence and stale subgroup
scope-cell anchors. Focused fixes are in `c98d457`, `76dcfa0`, `e857593`,
`845846f` and `45bd664` respectively, with regression tests. Review findings
are not a completed approval; final local checks and exact-head CI remain
separate receipts. No detector decisions or arithmetic were changed.

Second-review regressions at `f29b106` reproduced normalization of grouped
ratio tokens and an empty rejection reason on a broader candidate blocked by
an invalid local base. Fixes `be3d8cc` and `f2e6286` preserve printed numeric
tokens for resolver validation and explicitly explain blocked competitors,
respectively. At the observed `f29b106` CI snapshot, 13 checks had passed,
none failed and Devin Review was pending; this is not a 14/14 receipt.

## RW-03 native test run receipt

This is a **native test run (logs linked)**, not a qualification claim.
Run session: [354eb40b35be48a49fa03c200a4e25ca](https://app.devin.ai/sessions/354eb40b35be48a49fa03c200a4e25ca).
Authority: Sami's answer to the "Use a Windows machine" card on
**2026-11-21 19:59 UTC** authorized RW-03 native runs on the org Windows Devin
machine; it does not waive any gate. The
[Windows log header](../evidence/rw03-native-2026-11-21/windows-focused.log)
records Windows Server 2022 Standard, build **10.0.20348.5622** and Python
3.13.12. The PDF runtime log linked below records Docker Desktop **4.98.0**
with Linux engine **29.9.2**. Logs are LF-normalized without changing output text.

**Windows managed metadata:** [PR #86](https://github.com/Smkzz/ResearchWitness/pull/86)
merged as [`7a5f550f4f815adc37fccb1409d6203d1db68bcf`](https://github.com/Smkzz/ResearchWitness/commit/7a5f550f4f815adc37fccb1409d6203d1db68bcf).
At that main commit, the [focused native test log](../evidence/rw03-native-2026-11-21/windows-focused.log)
records **6 passed / 1 deselected**, including owner/ACL/reparse/msvcrt-lock
tests and the rate-state fail-closed test. The
[release sequence log](../evidence/rw03-native-2026-11-21/windows-release.log)
records **1472 passed / 7 skipped**, with every release command exiting **0**:
ruff, coverage suite/report and trusted-core 90% floor (93%), synthetic benchmark
(500/500), historical MVP replay (3/3), and quality_gate including reproducible
wheel/install/CLI smoke checks. These are test results, not security certification.
Post-merge checks at that SHA passed **11/11**: Python 3.11-3.13 on
Ubuntu/Windows/macOS, Release gate and Analyze Python (CodeQL workflow), as
observed in the linked run session. Dependency evidence was **not run on the
merge commit**: its workflow triggers only on `pull_request`/`workflow_dispatch`,
not pushes to main. `windows_managed_metadata` remains `unqualified`.

The ACL/cleanup follow-up [PR #89](https://github.com/Smkzz/ResearchWitness/pull/89)
merged as [`0ad921cfc22e5c09973e09b6b9d2f686f1f0d6ff`](https://github.com/Smkzz/ResearchWitness/commit/0ad921cfc22e5c09973e09b6b9d2f686f1f0d6ff).
Its post-merge checks passed **11/11**: the nine Python/platform jobs,
Release gate and Analyze Python. These CI observations are recorded in the
linked run session; they do not change the historical native-log counts above.
The message-assertion follow-up [PR #90](https://github.com/Smkzz/ResearchWitness/pull/90)
merged as [`a776a165bf5be9b96aaf8287a2aa36dca2cfffef`](https://github.com/Smkzz/ResearchWitness/commit/a776a165bf5be9b96aaf8287a2aa36dca2cfffef).
Its post-merge checks also passed **11/11** (the same nine Python/platform jobs,
Release gate and Analyze Python), as observed in the linked run session.

**PDF transport:** [PR #87](https://github.com/Smkzz/ResearchWitness/pull/87)
merged as [`09286c1b88a2e31ddfcc97565d2f5d80c0e8788f`](https://github.com/Smkzz/ResearchWitness/commit/09286c1b88a2e31ddfcc97565d2f5d80c0e8788f).
Its post-merge checks passed **11/11**: the nine Python/platform jobs,
Release gate and Analyze Python, as observed in the linked run session.
Dependency evidence did not run on either #87's or #89's merge commit
(the same workflow trigger restriction noted above).
The PDF evidence below landed with #87 and is not duplicated by this receipt.
At the earlier head
`f7e17793abe151f5b7bcd68a3d5bfa11419528b6`, the native test run is recorded in
[`evidence/rw03-native-2026-11-21/pdf-focused.log`](https://github.com/Smkzz/ResearchWitness/blob/509e4de1f46b9458a859542bc118e23205caebe7/evidence/rw03-native-2026-11-21/pdf-focused.log)
(**25 passed**, exit 0),
[`pdf-runtime.log`](https://github.com/Smkzz/ResearchWitness/blob/509e4de1f46b9458a859542bc118e23205caebe7/evidence/rw03-native-2026-11-21/pdf-runtime.log)
and [`pdf-smoke.json`](https://github.com/Smkzz/ResearchWitness/blob/509e4de1f46b9458a859542bc118e23205caebe7/evidence/rw03-native-2026-11-21/pdf-smoke.json)
in the same directory (real named-pipe
seccomp check exit 0 with empty config and PATH/LANG/LC_ALL only; missing-image
smoke exit 2, `sandbox_qualified: false`; empty container inventory, pre-existing
hello-world image only), and
[`pdf-release.log`](https://github.com/Smkzz/ResearchWitness/blob/509e4de1f46b9458a859542bc118e23205caebe7/evidence/rw03-native-2026-11-21/pdf-release.log)
(**1468 passed / 7 skipped**,
every release command exit 0, trusted-core 93%, synthetic 500/500, MVP 3/3,
reproducible wheel/install/CLI smoke PASS). These logs back transport and
fail-closed observations, not real PDF isolation.

**Pipe identity narrowing:** [PR #91](https://github.com/Smkzz/ResearchWitness/pull/91)
merged as [`83fec7e65eb54ed9dcedd14388323e1e476b5cac`](https://github.com/Smkzz/ResearchWitness/commit/83fec7e65eb54ed9dcedd14388323e1e476b5cac).
Post-merge checks passed **11/11** (the same nine Python/platform jobs,
Release gate and Analyze Python), as observed in the linked run session.
Dependency evidence did not run on #90/#91 merge commits (the workflow trigger
restriction noted above). The
[native identity log](../evidence/rw03-npipe-identity-2026-11-21/native-identity.log)
records this follow-up's working-tree tests over that base, with LF-normalized
source hashes: with `RW_NATIVE_DOCKER_DESKTOP=1` and with it unset, each run
records **10 passed / 1 skipped** (the mutually exclusive native mode), exit **0**.
The explicit uniquely named Python-server pipe test records **1 passed /
10 deselected**, exit **0**, without needing Docker. It verifies the real server
SID/image before asserting rejection, with a 15-second child timeout and handle
cleanup. This narrows identity risk; it does not resolve it or qualify execution.

The mandatory-rejection follow-up [PR #92](https://github.com/Smkzz/ResearchWitness/pull/92)
merged as [`03963c0370f3cdc7ceda2994435d93b807ff8a73`](https://github.com/Smkzz/ResearchWitness/commit/03963c0370f3cdc7ceda2994435d93b807ff8a73).
The known-folder/signature follow-up [PR #93](https://github.com/Smkzz/ResearchWitness/pull/93)
merged as [`ba7dc5db97556b88eead5f20f0aaf808a46a5074`](https://github.com/Smkzz/ResearchWitness/commit/ba7dc5db97556b88eead5f20f0aaf808a46a5074).
Each merge passed **11/11** post-merge checks: the nine Python/platform jobs,
Release gate and Analyze Python, as observed in the linked run session.
Dependency evidence did not run on either merge commit (the workflow trigger
restriction noted above). The
[native signature log](../evidence/rw03-npipe-signature-2026-11-22/native-signature.log)
records unchanged runner/test source hashes at #93's merge. With
`RW_NATIVE_DOCKER_DESKTOP=1` and with it unset, each run records **17 passed /
1 skipped**, exit **0**; the explicit fake-pipe rejection records **1 passed /
17 deselected**, exit **0**. The log's actual capture time is **2026-11-21 UTC**;
the directory date is the requested receipt label. Certificate Subject, Issuer
and Thumbprint are read offline with `X509Certificate.CreateFromSignedFile`,
which does not validate the signature (metadata status `NOT_CHECKED`). A separate
offline name-based `WinVerifyTrust` check records **PASS**, exit **0**. Neither
result establishes current revocation status, installation integrity or qualification.

**PDF execution: UNQUALIFIED; candidate evidence recorded.** The pinned image and
native synthetic isolation/resource/cleanup receipts below are available; separate
security review remains outstanding; no reviewer has been named. Sami accepted
the remaining pipe risks on 2026-11-23, as recorded below. Sami's bounded
download approval was relayed by the coordinator on 2026-11-22. Pipe-server
identity is narrowed, not resolved: the check
requires a current-user or SYSTEM token owner and a resolved image location under
`Program Files\Docker`, obtained via `SHGetKnownFolderPath`, not the environment.
The executable must pass an offline, name-based Authenticode signature check;
the leaf signer's simple display name must equal `Docker Inc`. There is no issuer
restriction, chain-root pin or certificate-fingerprint check: any otherwise valid
signature chaining to a trusted root with that subject name passes the signer
check. A standalone Docker-signed Engine there could also pass; it does not
distinguish Docker Desktop. Residual risks remain: the check-then-use race before
the CLI's separate connection, same-user/admin attackers, offline-only revocation
(revoked certificates are not detected), name-only signer matching and the rest
of the installation's integrity. Another local process can
create `\\.\pipe\docker_engine` when the daemon is absent. These residual risks
were accepted, not resolved or mitigated, by Sami (project owner) on 2026-11-23:
"Accept these risks", relayed by the ResearchWitness coordinator. This owner
decision is not a review or an execution-qualification claim.

Source: Sami answered the decision prompt in the ResearchWitness coordinator
bot's Devin chat on 2026-11-23 at about **00:39 EET** (**22:39 UTC on
2026-11-22**). The record lives on the [coordinator bot page](https://app.devin.ai/org/smkzz/bots/bb5d480d5bb849b6abf8208c64dd5111).
**No direct link to the answer exists**; the bot-page URL is not an answer permalink.

`pdf_execution` stays `unqualified`. Protected custody
was **NOT RUN** (no authorized isolated custodian); it stays `unqualified`.
`scientific_wave_3` remains `not_run`. No human certification is claimed.

**RW-03 remains `blocked_external`. Both remaining unlocks must be satisfied:**

1. Separate security review of the image inventory and recorded evidence bound to
   `sha256:a526f5d88b02e0af23ae5105d4f14da0f8c664595462afc65cac73b94744c944`;
   no reviewer has been named.
2. Protected custody is **NOT RUN** and requires an authorized, actually isolated
   custodian and its capability receipt. Owner pipe-risk acceptance is not custody
   qualification and does not satisfy this unlock.

The ledger's state rules do not promote a blocked
package merely because runtime evidence exists; capability acceptance is absent.
`next_unblocked_task` was deliberately set to `null`: the old RW-01 pointer was
stale, and no next eligible package is identified after RW-04L. Original-source
RW-01O/RW-01Q evidence remains missing. No gate is waived by this receipt.

### RW-03 PDF candidate-image evidence - 2026-11-22

Step A at `947ac3126ebd4867bfa91912dcd047c6a95ef580` records a 114-package
signed snapshot lock (`20261120T000000Z`, trixie/main) using builder
`debian@sha256:7378260c0a098d27ac206225db5e7d92b8c7c84ea7afccc86eeb513756bbd392`.
The candidate ID is
`sha256:a526f5d88b02e0af23ae5105d4f14da0f8c664595462afc65cac73b94744c944`.
The [full provenance and identity table](PDF_SANDBOX_QUALIFICATION.md#candidate-image-provenance-and-native-evidence---2026-11-22)
records signature fingerprints, rootfs/layer and archive SHA256, approved hosts,
HTTP plus OpenPGP/SHA256 integrity and the Docker Desktop internal proxy.
Offline docker import was necessary because both builders injected PATH.
Inventories/rootfs tar reproduce; import image IDs do not. The overwritten raw
BuildKit build log remains a disclosed gap; its rejected smoke is preserved.

Step B's [native report](../evidence/rw03-pdf-image-2026-11-22/isolation-final.json),
[raw inspect](../evidence/rw03-pdf-image-2026-11-22/isolation-final-container-inspect.json)
and [command log](../evidence/rw03-pdf-image-2026-11-22/isolation-final.log) record
all 32 effective-config inspection and synthetic benign fixture checks passing
on the authorized Windows machine; these are **not escape or exploit attempts**,
using the production argument helper and unchanged production defaults. The
created inspection container was not started. Real success, malformed input,
0.5-second lowered-timeout rejection and over-2-MiB output rejection each left
zero ancestor containers, with individual CID absence checked. Cleanup-denial
regressions were **mocked**, 3 passed / 12 subtests, exit 0. No downloads or
external network were used for Step B. The image's earlier smoke passed all
three fixtures, `smoke_passed_not_qualified`, `sandbox_qualified: false`.

**No separate security review has happened.** The review must bind both inventory
and native evidence to this exact image ID; AI review is acceptable, not a human
audit. Windows pipe residual risks above remain present but were accepted by
Sami's dated owner decision, not resolved or mitigated. All gates remain unchanged:
`pdf_execution` and protected custody `unqualified`, custody **NOT RUN**,
scientific gates unchanged. EUR 0; no new privileges.

### PR #95 merge and follow-up receipt

[PR #95](https://github.com/Smkzz/ResearchWitness/pull/95) at exact head
`bcdf888c862a74790966555771e6f98faa5b90f4` merged as main
`6a26ab5147c2443b7bff1e8cd5469d1409b43c96`.
[Reviewer approval](https://github.com/Smkzz/ResearchWitness/pull/95#pullrequestreview-6009551621)
is an engineering review, not separate security qualification of the image.
Post-merge main CI: **11/11 PASS**, confirmed by the coordinator on 2026-11-22
(nine Python/platform matrix jobs, Release gate, Analyze Python/CodeQL).

The old isolation capture recorded base HEAD 947ac31 with uncommitted source
hashes: Git proves the runner differs at merged main and the harness was absent
from that base commit. Therefore fresh [local-only isolation and smoke receipts](../evidence/rw03-pdf-followup-2026-11-22/provenance.md)
were recorded against the unchanged merged-main runtime sources and existing
local pinned image; old evidence is preserved. All 32 effective-config/benign
synthetic checks and three smoke fixtures passed, without escape/exploit attempts.
The follow-up recipe also enforces the recorded tar digest and independently
verified exact signer set. No new build, package download or egress was used.
PDF execution remains unqualified, RW-03 blocked_external, custody NOT RUN and
scientific gates unchanged.

### PR #96 merge and pending rebuild receipt

[PR #96](https://github.com/Smkzz/ResearchWitness/pull/96) at exact head
`87bd4f43759dcf198f176f3914488ea94777d4ca` merged as main
`a304c71b32cf07edece7817fd59fa856ebcfa5f6`.
[Reviewer approval and note](https://github.com/Smkzz/ResearchWitness/pull/96#pullrequestreview-6009671867):
the new build.py hash and signer-set guards were not exercised end to end because
there was no rebuild. The [next authorized rebuild must commit a receipt](../tools/pdf_sandbox_image/README.md#next-authorized-rebuild-mandatory-new-check-receipt)
showing the rootfs.tar SHA256 matched the pin before import and sqv returned
exactly the locked fingerprint set, with both checks executed and passed.
Mocked tests and standalone offline verification are not a rebuild receipt.

Post-merge main CI: **11/11 PASS**, confirmed by the coordinator on 2026-11-22
(nine Python/platform matrix jobs, Release gate, Analyze Python/CodeQL).

This engineering approval and documentation follow-up do not qualify PDF
execution or change any state: pdf_execution unqualified, RW-03 blocked_external,
custody NOT RUN and scientific gates unchanged. No rebuild or Docker run was
performed for this documentation-only change.

### PR #97 merge receipt

[PR #97](https://github.com/Smkzz/ResearchWitness/pull/97) was Reviewer-approved
at `13d8def0ba191acb75d96ed8fc2ad97c7f8ff42a` and merged as main
`5b2262cbeea5d6f21cea449eae2b752b0fa9545f`. The ResearchWitness coordinator
verified post-merge **11/11 PASS**: nine CI matrix jobs, Release gate and Analyze
Python/CodeQL. This is an engineering receipt, not the separate image security
review. The next authorized real rebuild must still commit the required
pre-import tar-hash and exact signer-set receipt; no rebuild is claimed here.

### PR #103 merge receipt

[Reviewer approval](https://github.com/Smkzz/ResearchWitness/pull/103#pullrequestreview-6014942102)
for PR #103 was at `8d221c7544ab813a44ef2d1853b72916c942c484`, merged as main
`bbf4d0415ec60f04fcb3b9ffc2d2cc4a197f286a`. This engineering approval is not the
separate image security review or protected-custody qualification.

Post-merge main CI: **11/11 PASS**, verified by the ResearchWitness coordinator:
nine-job Python matrix, Release gate and Analyze Python/CodeQL.

## RW-04L accepted engineering receipt

[PR #84](https://github.com/Smkzz/ResearchWitness/pull/84), exact head
`fe11f11be3e9974364df53b7fabc49748fb8ca18`, merged to protected main as
`7b67c1b2f59fd623395bb519f9f7207c703ac53c` with the identical tree
`fe150a19b22d23fc0a50e61fc7da0f47c9780384`.
Exact-head checks passed **14/14**:
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44875720393),
[CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44875720326),
[Dependency evidence](https://github.com/Smkzz/ResearchWitness/actions/runs/44875720295),
and separate [Devin Review](https://app.devin.ai/review/smkzz/researchwitness/pull/84).
The automated AI engineering review reported **0 findings**, not a human or
scientific review. The 2026-11-21 dependency capture reported zero advisories
and `REQUIRES_REVIEW_OF_CAPTURED_TEXTS`; it is not a license clearance.

Separate postmerge checks at the merge commit passed **11/11**: nine Python
3.11–3.13 jobs across Ubuntu, Windows and macOS and Release gate in
[main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44893240343),
plus Analyze Python in
[main CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44893240358).
No postmerge check failed, remained pending or was skipped.

The opt-in [frozen-arm replay profile](PAIRED_DEVELOPMENT_COMPARISON.md#frozen-arm-replay-rw-04l)
re-executes two pinned searches (exact midpoint and objective corner) over
the same registered, explicitly marked affine box claim. A family counts as
a baseline miss or clean negative only if every member replays as completed
without an alarm. Missing, mismatched, unsupported, rejected or incomplete
outcomes do not become known non-alarms. Denominators, statistical thresholds
and the default accepted-refutation replay profile are unchanged.

The exact-head local quality gate (Python 3.12.16) passed with **1474 tests
and 380 subtests**, 500/500 synthetic conformance cases, 3/3 historical MVP
replays, checksum/schema checks and reproducible offline wheel smoke checks.
Adversarial tests in `tests/test_frozen_arm_replay.py` exercise forged or
missing evidence and hidden alarms. A synthetic 6-positive/86-negative-family
fixture reaches `met_on_replay_verified_development_data` without relaxing
the gate. No original-source pilot, independent scientific review or protected
evaluation was run. Neither synthetic thresholds nor formal replay establish
authenticity, interpretive fidelity, historical execution or scientific accuracy.

**Next:** No further slice is presently identified as eligible under existing
authority. The next material package is the exposed original-source pilot
([RW-01O #35](https://github.com/Smkzz/ResearchWitness/issues/35) /
[RW-01Q #50](https://github.com/Smkzz/ResearchWitness/issues/50)), still blocked
on permission-cleared original response bytes, transport/rights evidence and
genuinely separate source-context review. RW-04 remains incomplete and
`blocked_evidence` for real-source calibration and a grounded study registration;
another source-free power layer would not unblock it.

## RW-04K accepted engineering receipt

Historical receipt: the opt-in RW-04L profile above addresses the non-alarm
limitation of the accepted-refutation profile described here.

[PR #82](https://github.com/Smkzz/ResearchWitness/pull/82), final head
`5922eda4a839f3bb8691669197031b42e167cc91` (`5922eda`, the implementation
plus a merge of main after [PR #81](https://github.com/Smkzz/ResearchWitness/pull/81)),
squash-merged to main as `733916a6f11d3bac8911ba887fdea394c7da7727`
(tree `3abb9ce01d3569375b3b6c3a1456ae00d30a7af7`).
Exact-head checks passed **14/14**: the 11 required by the active
[main-quality-gates ruleset](https://github.com/Smkzz/ResearchWitness/rules/25233301)
(Python 3.11–3.13 across Ubuntu, Windows and macOS, Release gate and Analyze
Python), plus CodeQL, Dependency evidence and Devin Review. Evidence:
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44874498270),
[CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44874498218),
[Dependency evidence](https://github.com/Smkzz/ResearchWitness/actions/runs/44874498272).
The separate [Devin Review](https://app.devin.ai/review/smkzz/researchwitness/pull/82)
is an automated AI engineering review, not a human or scientific review. On the
first head `a35cd5a` it reported one bug: the exact analysis flagged
refutations as replayed even when none replayed. Commit `26989a0` fixed it by
reporting per-arm replayed counts (`null` in declaration-only mode), with a
regression test. Its reviews of `26989a0` and `5922eda` reported **0 findings**.

Separate postmerge checks at the exact squash merge passed **11/11**:
all nine Python 3.11–3.13/Ubuntu-Windows-macOS jobs and Release gate in
[main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44875098150),
and Analyze Python in
[main CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44875098117).
No postmerge check failed, remained pending or was skipped.

The paired development comparison and exact family analysis accept optional
per-arm evidence roots and run pins (all or none). With them
(`rw-development-paired-comparison.replay-bound.v1`,
`aggregation_evidence: replay_verified_only`), a family outcome counts only
through a replayed accepted formal refutation; every other eligible family,
including forged or missing bundles, non-refuting points and relabelled
abstentions, stays in the denominator as unknown. Declared summaries are
reported beside the counted ones as `declared_*_not_counted`. Declaration-only
exact analysis can no longer pass: meeting thresholds on it is
`declared_thresholds_met_not_replay_verified` with reason
`DECLARATION_ONLY_RECEIPTS_NOT_REPLAYED`. Adversarial synthetic tests are in
`tests/test_replay_bound_aggregation.py`.

Implementation-head local qualification (Python 3.12.16) ran ruff, the full
coverage suite (**1449 passed, 380 subtests**; trusted-core 90% gate passed),
synthetic conformance, historical MVP replay, checksum regeneration and
`python tools/quality_gate.py` (exit 0). These results do not qualify later
receipt changes.

**Limits:** replay proves a formal refutation of the declared source block,
not source authenticity, interpretation fidelity or a paper error. The current
replay profile verifies only accepted formal refutations, so baseline misses
and clean negatives stay unknown and the replay-bound numerical pass
`met_on_replay_verified_development_data` is not reachable yet. Synthetic
tests are engineering evidence, not scientific measurements. RW-04 remains
incomplete and `ready`; no scientific accuracy, qualified custody, new source
acquisition or release publication is established.

**Next eligible engineering task:** a separately reviewed replay profile for
non-alarm outcomes (baseline misses and clean negatives), so replay-bound
exact analysis can become complete without a looser counting rule. Authentic
original source bytes and rights plus genuinely separate source-context
interpretation remain scientific blockers under
[RW-01O #35](https://github.com/Smkzz/ResearchWitness/issues/35) and
[RW-01Q #50](https://github.com/Smkzz/ResearchWitness/issues/50).

## RW-04J accepted engineering receipt

[PR #80](https://github.com/Smkzz/ResearchWitness/pull/80), head
`9ebd1be917bebad6b453da47047cbd1b622095e6` (`9ebd1be`), squash-merged
to main as `6759c5bfc5c9310a3206947dea73286152c88eb6`.
Exact-head checks passed **14/14**: the 11 required by the active
[main-quality-gates ruleset](https://github.com/Smkzz/ResearchWitness/rules/25233301)
(Python 3.11–3.13 across Ubuntu, Windows and macOS, Release gate and Analyze
Python), plus CodeQL, Dependency evidence and Devin Review. Evidence:
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44872842447),
[CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44872842428),
[Dependency evidence](https://github.com/Smkzz/ResearchWitness/actions/runs/44872842355).
The separate [Devin Review](https://app.devin.ai/review/smkzz/researchwitness/pull/80)
was an automated AI engineering review with **0 findings**, not a human or
scientific review.

Separate postmerge checks at the exact squash merge passed **11/11**:
all nine Python 3.11–3.13/Ubuntu-Windows-macOS jobs and Release gate in
[main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/44873054327),
and Analyze Python in
[main CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/44873054419).
No postmerge check failed, remained pending or was skipped.

On base `ad80c4103ae64ec82f0207ee373c5a7cbbb0f032`, the exact development
analysis now uses distinct eligible negative `(source_sha256,
interpretation_sha256)` pairs for the relationship minimum. It exposes both
the distinct count and raw work-record count, preserves the legacy raw-count
field, and reports duplicate representations. Synthetic regressions cover a
duplicate version failing the minimum, a distinct interpretation meeting it,
and an empty eligible-negative set. Family statistical counts, registry
validation and frozen historical records are unchanged.

Implementation-head local qualification used Python 3.12.16 in an isolated
environment and ran:

```text
python -m pytest -q tests/test_exact_family_analysis.py
python -m ruff check .
python -m coverage run -m pytest -q
python -m coverage report
python -m coverage report --include='researchwitness/*.py' --fail-under=90
python benchmarks/run_synthetic.py
python validation/mvp_real/run_validation.py
python -c "from tools.make_release import write_checksums; write_checksums()"
python tools/quality_gate.py
```

Results: focused tests **17 passed**; ruff passed; full suite **1436 passed,
380 subtests passed**; total coverage **84%**, trusted-core coverage **93%**
(90% gate passed); synthetic conformance **500/500**; historical MVP replay
**3/3**; quality gate passed source checksums, schema/static checks,
reproducible wheel builds, offline installation and CLI smoke checks.
Checksums were regenerated before the full suite and quality gate so those
checks validated the updated manifest. No local qualification command was
skipped. These implementation results do not qualify future receipt changes.

**Limits unchanged:** The correction is identity deduplication, not a verified
relationship census, source-label adjudication, paper-error finding or protected
scientific evaluation. RW-04 remains incomplete and `ready`; no scientific
accuracy, qualified custody, new source acquisition or release publication is
established.

**Next eligible engineering task:** the strict evidence-bound comparative
aggregation gap: bind both complete runs to their execution/replay evidence
before paired/exact aggregation, without falling back to declaration-only
validation. No more source-free hypothetical power tools. Authentic original
source bytes and rights plus genuinely separate source-context interpretation
remain scientific blockers under [RW-01O #35](https://github.com/Smkzz/ResearchWitness/issues/35)
and [RW-01Q #50](https://github.com/Smkzz/ResearchWitness/issues/50). Mathematical
replay supports exposed development and must not promote declared labels to
scientific truth.

## 2026-11-05: 0.3.1 preview receipt and private-source output guard

The 0.3.1 engineering preview [PR #77](https://github.com/Smkzz/ResearchWitness/pull/77)
merged to main at `e92c93cb904cafe4c093fcd78c903492e33b45d1` after
exact-head PR qualification. Independent main
[CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41918316046)
and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41918316227)
passed at that commit (12/12 completed main checks). No GitHub Release tag or
PyPI publication exists. The installed verifier is a bounded offline tool,
not an autonomously validated paper-error detector.

The optional checkout-only PMC OAI pilot now additionally refuses output paths
inside the source checkout or a version-controlled working tree, including
symbolically aliased parents and Git linked-worktree markers. This prevents one
avoidable route for accidental inclusion of raw article XML in a public commit.
It does **not** guarantee that arbitrary destinations are private or backed by
lawful reuse rights. The local synthetic regression suite tests the guard,
not a publisher-original source retrieval.

[PR #78](https://github.com/Smkzz/ResearchWitness/pull/78) merged as `090e230223e00c14722de3cb33d5494d8fa77d96` on 2026-11-05. Its final head `65c9ae6e41e0672ab3cad8df53596c6f59299446` passed 13/13 exact-head checks (nine Python/OS jobs, Release gate, CodeQL and dependency evidence). Independent merged-main [CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41949465883) and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41949466016) passed 11/11 jobs at that merge commit.

The local focused 173 Python tests and 24 optimized-mode pilot tests passed; the
local comprehensive quality gate did not finish before its execution deadline,
so that incomplete run is **not** counted as a pass. The hosted exact-head
Release gate passed. No new full-text response or independent source evidence
was acquired.

**Scientific gate unchanged:** Zero actual PMC11845954 full `GetRecord` raw
response entities were obtained; historical Europe PMC exact-XML recovery is
0/13. Independent publisher identity, rights, separate source interpretation,
source sampling and protected custody still require outside evidence.

## 2026-11-04: RW-01O3 offline original PMC OAI → JATS adapter accepted

[PR #76](https://github.com/Smkzz/ResearchWitness/pull/76) merged as
`35639595a9adabea11ed259c3a6652c17c358175`, passing 13/13 exact-head
checks and 11/11 separate postmerge CI/CodeQL checks
([CI 41916157194](https://github.com/Smkzz/ResearchWitness/actions/runs/41916157194),
[CodeQL 41916157124](https://github.com/Smkzz/ResearchWitness/actions/runs/41916157124)).
The checkout-only [RW-01O3 tool](PMC_OAI_JATS_ONE_SHOT.md) composes the existing
strict PMC OAI-PMH envelope derivation with installed JATS arithmetic review
and replay. The selected original article/transfer bytes and rights must be
obtained separately in an already-authorized environment. Hosted and local
tests used fabricated XML; **zero original PMC11845954 OAI response entities**
were captured. No actual source-publisher authentication or independent source
review took place. RW-01O #35 and RW-01Q #50 remain open.

## 2026-11-04: 0.3.1 versioned engineering preview (accepted)

The qualified 0.3.1 engineering preview keeps the installed core offline and
dependency-free, and distributes RW-01O3 via the source ZIP only. Neither the
version bump nor passing CI changes scientific source/custody gates; no tag or
PyPI upload exists. See the exact-head and main receipts above.

## 2026-11-04: engineering preview packaging (accepted on main)

[PR #75](https://github.com/Smkzz/ResearchWitness/pull/75) was accepted
on protected main as `8df6c0b47ecfeb6575efac9edf1c3e6eb33e0d84` after
exact-head 13/13 checks and separate successful postmerge main CI/CodeQL
([CI 41832672114](https://github.com/Smkzz/ResearchWitness/actions/runs/41832672114),
[CodeQL 41832672140](https://github.com/Smkzz/ResearchWitness/actions/runs/41832672140)).
The 0.3.0 engineering preview has an installed offline demo, a clean-wheel smoke,
explicit first-run guidance and reproducible wheel/source artifacts. The package
was **not published as a tagged GitHub Release or PyPI distribution**.

This release lane does **not** complete the RW-01/O/Q original-paper evidence
or the RW-03/RW-05/11 protected scientific evaluation gates. Old frozen studies
and their original software-version identities remain unchanged. The candidate
contains no source-data acquisition, article accusation or external contact.

## 2026-11-01: RW-04I replays accepted development proof receipts

[RW-04I / PR #72](https://github.com/Smkzz/ResearchWitness/pull/72)
merged to main as `e9fb168f5a6fa6fa3dc0367758b9895b984f3bcf`.
The exact proposed head `54312bd3b56ddedb3e812bd35499ba311fc14aae`
passed 13/13 checks (nine OS/Python jobs, Release gate, CodeQL and dependency
evidence). Main [CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41336847318)
and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41336847339)
are recorded separately after the merge. Both were **successful (11/11 completed checks)** on the merged main commit.

The optional [RW-04I replay](DEVELOPMENT_ARTIFACT_REPLAY.md) closes one
specific development-accounting loophole: a receipt declaring mathematical
acceptance must be supported by actually replayed source bytes, the exact
source-compiled mathematical model, and a strict rational refuting point.
A missing, changed or non-refuting accepted receipt aborts an audited score.
The existing legacy scorer still reports supplied declarations; RW-04I
returns its complete work/family denominators and emitted alarms without
improving them by dropping failures or unknowns.

All new tests are synthetic engineering checks (20 new regression tests;
163 local focused/source-claim/receipt tests). This is **not** verification
of original published-paper error, source authenticity, independent labels,
scientific performance or sealed evaluation. Historic original Europe PMC XML
recovery remains 0/13 and the RW-01O/Q source-evidence blockers remain.
The package remains `0.3.0.dev0` UNRELEASED.

## 2026-11-01: RW-MATH-03 and RW-MATH-04 accepted on main

[RW-MATH-03 / PR #64](https://github.com/Smkzz/ResearchWitness/pull/64)
merged as `696ad7c5ed3f8b3767262733dd457edc30f748d3`, with 13/13
exact-head checks and separate successful postmerge main CI/CodeQL.
The optional [literal mathematical scanner](PROSE_MATH_CANDIDATES.md) proves
or refutes only narrowly recognized universal affine inequalities. Surrounding
prose and authorial attribution remain expressly unresolved.

[RW-MATH-04 / PR #70](https://github.com/Smkzz/ResearchWitness/pull/70)
merged as `ceca3c3453071a1606a7c46caf6e870402e78d1f` with exact-head **13/13** hosted
checks ([CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41318840973),
[CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41318840786),
[dependency review](https://github.com/Smkzz/ResearchWitness/actions/runs/41318840942)).
Separate [main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41319047368)
and [CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41319047491)
passed **11/11** checks on the merged SHA. Main Ubuntu/Python 3.12 ran
**1,384 tests + 366 subtests**, installed verifier-core coverage **93%**.

The optional [declared-context profile](PROSE_ATTRIBUTION.md) distinguishes
the same mathematically refuted literal sentence in an explicitly declared
assertion versus a quotation in the same source. Mathematical proof results
are unchanged; declared roles do **not** authenticate publisher or author
intent. Original historical PMC recovery remains **0/13**, publication errors
and general scientific accuracy are not established, and the package is
still UNRELEASED.

## 2026-11-01: mathematical lane and source-claim compilation

[RW-MATH-01 PR #61](https://github.com/Smkzz/ResearchWitness/pull/61) merged
on 31 October as `47223afdcf755314b8091c927147a8174bc1d085`.
Its exact-head 13 checks (9 OS/Python, Release gate, CodeQL, dependency review)
and independent postmerge 11 checks (9 OS/Python, Release gate and CodeQL)
passed. On main Ubuntu/Python 3.12, 1,201 tests + 346 subtests passed;
installed core coverage was 93%. The exact rational verifier accepts
externally pinned bilinear-model proof certificates and a separately AI-authored
reference checker agrees on synthetic engineering inputs. A020 private known-
case replay is not an untouched independent scientific benchmark.

**RW-MATH-02 accepted on protected main:** [PR #62](https://github.com/Smkzz/ResearchWitness/pull/62)
merged as `ac3272fba5eaa4f99918452e7022fb4e6ebba4bd` after **13/13**
exact-head checks (9 Python/OS jobs, Release gate, CodeQL, dated dependency
review) and **11/11** postmerge main checks. [PR CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41280371978),
[PR CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41280371973),
[main CI](https://github.com/Smkzz/ResearchWitness/actions/runs/41280517178) and
[main CodeQL](https://github.com/Smkzz/ResearchWitness/actions/runs/41280517159)
are separately pinned to their actual heads. The new
[source-bound compiler](SOURCE_CLAIM_COMPILER.md) accepts only explicit
bounded-real mathematical markup and exact source UTF-8 byte anchors. It
reconstructs the model for solver-free certificate replay or a checked
formal counterexample. It does **not** verify surrounding unmarked paper prose,
automatic semantic interpretation, unrecorded premises, publisher identity,
mathematical-model-to-science correspondence or a real publication error.

The accepted candidate's targeted regression suite covered **95 tests** and
the local final source quality gate reported **1,296 tests and 355 subtests**,
500/500 synthetic conformance and 3/3 historical fixture replays. These are
engineering tests, not scientific precision/recall or sealed benchmark evidence.
RW-06 remains `todo` because RW-01 and RW-02 dependencies are not satisfied.

RW-01O #35 / RW-01Q #50 remain open; original historical Europe PMC recovery
is still 0/13 and independent source-context labels are unavailable. Package
version remains `0.3.0.dev0`, UNRELEASED. No external researcher, paper author,
provider account or paid service was contacted by the new mathematical lane.

## 2026-10-30: public quantum preprint correction metadata and pilot handoff

A [separate external correction-lineage case](PUBLIC_CORRECTION_VERSION_CASE.md)
records that the public arXiv:2404.12790v2 version history reports a
corrected general observational classical bound and dependent robustness
figures, with conclusions described as unchanged. This is **author-reported
preprint revision metadata**: not an installed ResearchWitness discovery,
journal-level erratum verification, independent scientific review, or
priority-of-discovery evidence. No private mathematical script or
correspondence is disclosed.

An [external source and independent-review handoff](INDEPENDENT_PILOT_HANDOFF.md)
now spells out exactly what an authorized source operator, two genuinely
separate subject-matter reviewers and the project coordinator must supply
to unblock RW-01O #35 / RW-01Q #50. It does not appoint reviewers,
authorize new egress, bypass custody, or enable spending. Historical
Europe PMC XML original recovery remains **0/13**; original PMC OAI-PMH
GetRecord envelopes and independent paper labels remain unavailable.

## 2026-10-29 RW-04H: bounded hypothetical dependence and missingness

[PR #57](https://github.com/Smkzz/ResearchWitness/pull/57) merged to protected
main `fc9cfcb543d204e1be693ba03fa57922145e3320`. Exact proposed head
`4f7bbb0e2a8a912ab9657c0a15ce1104237c71e1` passed
[CI 40800732784](https://github.com/Smkzz/ResearchWitness/actions/runs/40800732784)
(10/10 OS/Python/release jobs, Ubuntu/Python 3.12 **1,119 tests + 340 subtests**),
[CodeQL 40800732780](https://github.com/Smkzz/ResearchWitness/actions/runs/40800732780)
and [Dependency evidence 40800732999](https://github.com/Smkzz/ResearchWitness/actions/runs/40800732999).
Independently after merge, [main CI 40800960061](https://github.com/Smkzz/ResearchWitness/actions/runs/40800960061)
and [main CodeQL 40800959974](https://github.com/Smkzz/ResearchWitness/actions/runs/40800959974)
completed successfully at the merged SHA.

The checkout-only [RW-04H sensitivity tool](STUDY_SENSITIVITY.md) distinguishes
joint endpoint independence from sharp Fréchet bounds and provides exactly
calculated, bounded binomial family-retention quotas under **invented**
independent-within-stratum missingness. At illustrative rounded marginal
endpoint pass rates 80.28% and 42.17%, the joint endpoint chance lies from
**22.45% to 42.17%** without an inter-endpoint independence premise; the
previous **33.85%** is only the conditional independence example. At an
invented 10% missing-family probability, **152 positive + 102 negative
enrolled families** are sufficient to exceed a 95% lower bound for collecting
**129 + 86 complete families**, assuming within-stratum independent losses.
This is a **completion-probability** guarantee under that model, not research
power, scientific performance or a recommendation based on real attrition.

[RW-01S / PR #56](https://github.com/Smkzz/ResearchWitness/pull/56) also
merged previously as `ea472bd485e934c23ac6c0d248d2f2c0e95c0a47`:
its **optional** table-section denominator hypotheses recovered one
already-known corrected J-EINSTEIN location in a 21-pair **developer-exposed**
diagnostic, not a blinded error discovery or trusted core score change.

**Scientific blockers unchanged:** historical Europe PMC original XML
source recovery is **0/13**; a current provider-display derivative does not
establish original response bytes. Original PMC OAI-PMH GetRecord envelopes,
article-specific rights review, independent source-context adjudication,
real paired paper comparisons, protected custody and research accuracy remain
unqualified. [RW-01Q #50](https://github.com/Smkzz/ResearchWitness/issues/50)
and [RW-01O #35](https://github.com/Smkzz/ResearchWitness/issues/35)
remain open. Package `0.3.0.dev0` is still **UNRELEASED**; do not extend
source-free simulations merely to claim scientific progress.

## 2026-10-28 RW-01Q2: actual derived-source comparison completed

The unchanged installed `7115c0a` code was run on **two current Europe PMC
display derivatives**, after a public pre-method commitment. Four complete
captures were retained: two articles and their two correction records. The
selected control failed complete text transfer and remains missing. All 13
historical source records remain accounted for; **original recovery is 0/13**.

All four article/configuration runs completed and all four bundles passed
pinned replay. The percentage-only baseline and the same implementation with
all five existing opt-ins produced identical results: vitiligo had 8 arithmetic
matches, 2 mismatch candidates and 8 abstentions; J-EINSTEIN had 1 match,
0 mismatch candidates and 139 abstentions. **The optional mechanisms added no
checked arithmetic relationships or candidates on these retained inputs.**
The two vitiligo candidates correspond to locations in an already exposed
correction. J-EINSTEIN exposed missing prose coverage and unresolved local
table-section scope; its zero candidates do not establish correctness.

[Acquisition, results and interpretation](REAL_SOURCE_ACQUISITION_2026-10-28.md)
and [sanitized machine-readable evidence](../validation/current-source-comparison-20261028/results.json)
record the input transformation, failed control, frozen identities, replay and
limits. This is an observed development diagnostic, not an original-response
benchmark, independent scientific evaluation, new error discovery or measured
general superiority. RW-01Q #50 and RW-01O #35 remain open. No scientific
implementation changed and `0.3.0.dev0` remains UNRELEASED.

## 2026-10-28 RW-01Q1 source recovery engineering acceptance

[RW-01Q1 PR #53](https://github.com/Smkzz/ResearchWitness/pull/53)
qualified at exact code head `0d7d52e22bd68baf5fe938858482dd7c5a96eb64`:
[CI 40681162504](https://github.com/Smkzz/ResearchWitness/actions/runs/40681162504)
**10/10** across Python3.11–3.13 × Ubuntu/macOS/Windows plus release;
Ubuntu/Python 3.12 **1,102 tests + 337 subtests**;
[CodeQL 40681162471](https://github.com/Smkzz/ResearchWitness/actions/runs/40681162471)
and [dependency evidence 40681162539](https://github.com/Smkzz/ResearchWitness/actions/runs/40681162539)
both succeeded. Protected main squash merge
`6131bccef55e1fe3c2d789e50821c7f51aafb2aa`
then passed independent
[postmerge CI 40681472187](https://github.com/Smkzz/ResearchWitness/actions/runs/40681472187)
(10/10 jobs) and
[CodeQL 40681472250](https://github.com/Smkzz/ResearchWitness/actions/runs/40681472250).
Version still `0.3.0.dev0`, UNRELEASED.

**Scientific source acquisition NOT achieved:** none of the 13
historical original provider XML response bodies were recovered;
no article-specific licence adjudication, historical transfer
timestamp, independent scientific label, new research error or
same-source comparative result is established. A successful
synthetic offline CI test is not an observed real corpus restoration.

## RW-01Q1: original historical source recovery (merged, technically accepted)

A read-only LocalControl check of the **authorized** local
`C:\Projects\ResearchWitness` tree found no original XML/JATS/NXML
source files across 329 folders / 1,291 files; there were no
recognized source ZIP/TAR/7z caches and no same-project sibling
directories. The model-side runtime also cannot resolve
`www.ebi.ac.uk`; web lookup of the exact fullTextXML resource was
unavailable. No original paper fulltext was retrieved.

The historical wave-1 **metadata** are preserved at old public Git
SHA `6843593ff443d4a44c48d15a76949b323d0951ca`:
original manifest raw SHA
`f626061019cafddb25164abe647fa127f3843ef8f1187bbbbf94398a8c19134d`.
New [13-record source index](../examples/historical-source-recovery/wave1-source-index.json)
raw SHA
`d0a3ee22f15868f9c97b4cdf8faa866211f753f562a33370b610a67549958f95`.
The [offline-first exact recovery tool](HISTORICAL_SOURCE_RECOVERY.md)
checks existing private original bodies, and in a *separately already
approved* retrieval environment can attempt strict single-provider
HTTPS recovery without overwriting drifted current versions. This **merged engineering tool** passed exact-head and
postmerge CI/CodeQL. No scientific labels or protected custody were
qualified.

The actual old JATS bytes, article licence adjudication, original
2026 transfer proof and independently grounded paper labels remain
absent. [RW-01Q issue #50](https://github.com/Smkzz/ResearchWitness/issues/50)
and [RW-01O issue #35](https://github.com/Smkzz/ResearchWitness/issues/35)
stay open. Europe PMC `fullTextXML` is **not** PMC OAI-PMH
original GetRecord envelope.

## RW-01R: explicit JATS table count-total review (merged)

The current installed JATS audit gains opt-in
`--include-count-totals`: integer sum of at least two distinct participant
categories versus their final Total row, only for a clean exact two-column
table that *explicitly* states categories are mutually exclusive and
exhaustive. Original XML cell bytes and source digest remain pinned; the
new report/HTML is independently replayed. Overlapping responses,
noninteger counts, unsupported spans, missing-data, footnotes and
unresolved scope abstain, not "pass". Findings remain `unreviewed`,
`scientific_error_established=false`.

Archived real-paper correction categories include count-only typos and
demographic categories, but the sources were not found in the already
authorized local project checkout. A read-only search of 329 directories
under `C:\Projects\ResearchWitness` found **zero** files ending
`.xml`, `.jats` or `.nxml`. No original saved XML bytes,
article-specific rights, source version or same-source current-version
performance was established. The verified historical SHA manifests
are **not** the original bodies. This does not imply that other
operator-authorized source stores were exhaustively searched.

**Qualified engineering implementation:** [PR #51](https://github.com/Smkzz/ResearchWitness/pull/51)
exact head `3b103bee0232cb1e97228fda500521302a434460`
passed [CI 40661750774](https://github.com/Smkzz/ResearchWitness/actions/runs/40661750774)
10/10 OS/Python + Release checks, including **1,080 pytest
and 331 subtests** (Ubuntu 3.12), and
[CodeQL 40661750816](https://github.com/Smkzz/ResearchWitness/actions/runs/40661750816)
plus [dependency evidence 40661750792](https://github.com/Smkzz/ResearchWitness/actions/runs/40661750792).
Squash-merged protected main `73cbe833343cb42975d9c0e59353b0bfb26628e0`
then passed separate [postmerge CI 40662162735](https://github.com/Smkzz/ResearchWitness/actions/runs/40662162735)
and [CodeQL 40662162659](https://github.com/Smkzz/ResearchWitness/actions/runs/40662162659).
These are synthetic/software checks only; no real correction-source
detection performance has been established.
[RW-01R scope](JATS_COUNT_TOTALS.md);
[RW-01Q same-source real validation](https://github.com/Smkzz/ResearchWitness/issues/50)
remains open and cannot be replaced by synthetic qualification.

## 2026-10-28 verified engineering acceptance of RW-01P

RW-01P [PR #48](https://github.com/Smkzz/ResearchWitness/pull/48)
qualified on exact proposed head
`c2dc7cba720e0696774a85ca1c64da424a7bae20`:
[CI 40609081228](https://github.com/Smkzz/ResearchWitness/actions/runs/40609081228)
passed **all 10 OS/Python/release jobs**, with **1,058 pytest cases
and 323 subtests** passing under Ubuntu Python 3.12.
[CodeQL 40609081250](https://github.com/Smkzz/ResearchWitness/actions/runs/40609081250)
and [Dependency evidence 40609081311](https://github.com/Smkzz/ResearchWitness/actions/runs/40609081311)
also passed. Squash-merged protected main
`e71a81f4ec670e25cc3c25eb93800c2899edc913` independently passed
[CI 40609291106](https://github.com/Smkzz/ResearchWitness/actions/runs/40609291106)
and [CodeQL 40609291112](https://github.com/Smkzz/ResearchWitness/actions/runs/40609291112).
No source re-acquisition, real-paper benchmark or independent scientific
label validation occurred in these checks. Version remains UNRELEASED.

### Historic development-exposed real-paper evidence, preserved separately

A new [historical evidence record](HISTORICAL_EXPOSED_REAL_PAPER_EVIDENCE.md)
grounds three **incomparable** October 2026 legacy experiments: an old
JATS-to-Markdown 9-paper development set (3/4 selected correction
mechanisms rediscovered after hardening), an original-byte **unmerged
branch** 33-document capability replay with 1/16 eligible correction
issues, and a subsequent unmerged branch 2/16 eligible on those same
sources. In the 2/16 replay, all 33 papers had incomplete coverage
and 8 of 12 candidate items remained unmatched/unadjudicated.
These are historical/posthoc development findings, not present-main
precision/recall, new detections, eligible PRISMA-positive evidence,
a sealed experiment or source licence certificates.
The next empirical task is **same-source, frozen-method** development
replay on authentic, permission-cleared local original bytes and separately
grounded source-context interpretation; issue #35 remains open.

## RW-01P: installed opt-in PRISMA record-flow JATS mapper (merged)

Found archived actual-development evidence on a **2026-10-06 unmerged
branch**: 33 real JATS documents, 16 correction-backed issue families
of which only 2 were eligible under that branch's supported source
contracts, 2/2 eligible detected, 0/17 selected controls with
candidates, and 33/33 papers had incomplete table coverage.
No correction-backed PRISMA positive was eligible and no scientific
error was independently established. These **post-hoc exposed**
development figures describe the old draft, **not** present main
performance or a blinded study. The original licensed full-text
bodies were not copied or newly obtained here.

The first actionable scope improvement selectively ports the old
narrow PRISMA explicit record-removal mapping into the currently
installed source-preserving JATS audit path, using opt-in
`--include-prisma-flows`, original XML paragraph anchors,
candidate-only disclosure, deterministic bundle replay and conservative
source-ambiguity abstentions. It does **not** join multi-paragraph
counts or read PRISMA diagrams/PDFs, and is merged, **exact-head qualified** but not an observed real-paper gain.
See [the implementation scope](JATS_PRISMA_FLOW.md).

## RW-01O2: separately pinned PMC selection frame (merged)

Engineering review found that a valid RW-01O1 source-attempt ledger hash
covers only the rows **still present in that ledger**. A dropped source
and newly pinned smaller ledger could pass its old tests. The new
`tools.pmc_pilot_selection_frame` requires a separately committed,
strict 2–5-family source/version/OAI-identifier selection frame and
checks **every** subsequently reported attempt against it on the same
replay read. Selected but untouched work is explicit `not_attempted`.
The frame binds correction-parent/declared article kind and prevents
multiple families from claiming the same PMC source ID.
See [RW-01O2 contract](PMC_SELECTION_FRAME.md).

The engineering implementation is **merged and exact-head qualified**.
[PR #46](https://github.com/Smkzz/ResearchWitness/pull/46) at head
`396e3245c6f1c39fd529cca98f121d89ea1a806c` passed
[CI 40588470149](https://github.com/Smkzz/ResearchWitness/actions/runs/40588470149)
with 10/10 jobs (**1,047 tests + 319 subtests** on Ubuntu Python 3.12),
[CodeQL 40588470430](https://github.com/Smkzz/ResearchWitness/actions/runs/40588470430)
and [dependency evidence 40588470226](https://github.com/Smkzz/ResearchWitness/actions/runs/40588470226).
The squash merge `a1e35b6a39abcf58b42e42f6c53f295a33f088c0`
then passed the independent
[post-merge CI 40588807993](https://github.com/Smkzz/ResearchWitness/actions/runs/40588807993)
and [CodeQL 40588807961](https://github.com/Smkzz/ResearchWitness/actions/runs/40588807961)
at the exact merged SHA.
It does **not** attest the chronology of selection, external publisher
authenticity, per-article rights, real independent reviewer labels,
original PMC acquisition, registered study power or scientific improvement.
The actual [real-source pilot issue #35](https://github.com/Smkzz/ResearchWitness/issues/35)
remains open.

## 2026-10-27 RW-01O1 exact technical acceptance (not scientific proof)

RW-01O1 [PR #44](https://github.com/Smkzz/ResearchWitness/pull/44)
passed all nine OS/Python jobs plus Release gate **10/10** on the exact
qualified code commit `b291c930561b9300c9f23558d465c435359e49b4`:
[CI 40507534319](https://github.com/Smkzz/ResearchWitness/actions/runs/40507534319)
reported **1,037 tests + 315 subtests** on Ubuntu Python 3.12.
[CodeQL 40507534336](https://github.com/Smkzz/ResearchWitness/actions/runs/40507534336)
and [dependency evidence 40507534318](https://github.com/Smkzz/ResearchWitness/actions/runs/40507534318)
passed. Protected main squash-merged to
`2478f797b8c2be798cbbc413b6d352a84173adc4`, and the
[post-merge CI 40507826285](https://github.com/Smkzz/ResearchWitness/actions/runs/40507826285)
and [CodeQL 40507826264](https://github.com/Smkzz/ResearchWitness/actions/runs/40507826264)
passed independently at that SHA.

These are **synthetic software acceptance checks**, not independently
retrieved provider bytes or scientific source reviews. No release was
published; `0.3.0.dev0` remains UNRELEASED.

## RW-01O1: private original-PMC pilot evidence-denominator ledger (merged)

The checkout-only `tools.pmc_pilot_ledger` validates a privately held
selection/attempt ledger for 2–5 declared work families. It preserves
unavailable/rights-excluded/refused attempts and validates actually supplied
raw PMC-to-derived-JATS-to-capture-to-review chains against separately
pinned digests and declared correction family registry. Only sanitized
aggregate counts are printed. This closes an engineering accounting gap
between individual RW-01M/N tools and a future real-source pilot.

No actual original PMC transfer, article-specific legal clearance,
independent scientific reviewer adjudication, protected corpus or real
research-error detection is established. Engineering code passed exact-head and post-merge CI; [RW-01O issue #35](https://github.com/Smkzz/ResearchWitness/issues/35)
is explicitly still open. [Private pilot contract](PMC_PILOT_LEDGER.md).

## 2026-10-27 RW-04G engineering qualification (not scientific validation)

RW-04G [PR #42](https://github.com/Smkzz/ResearchWitness/pull/42)
passed all nine Python 3.11–3.13 / Linux, Windows and macOS jobs plus Release
gate **10/10** on its exact proposed head
`7fd69d84eedbd1c86e4db1d950dcbb57ff6e4194`:
[CI 40495408427](https://github.com/Smkzz/ResearchWitness/actions/runs/40495408427)
reported **1,022 passed tests and 309 subtests** on Ubuntu Python 3.12.
[CodeQL 40495408513](https://github.com/Smkzz/ResearchWitness/actions/runs/40495408513)
and [dependency evidence 40495408772](https://github.com/Smkzz/ResearchWitness/actions/runs/40495408772)
passed. The protected squash merge `eade087e07ea6ddc10de670b644f8dbe214648be`
then independently passed
[main CI 40495834136](https://github.com/Smkzz/ResearchWitness/actions/runs/40495834136)
and [main CodeQL 40495834162](https://github.com/Smkzz/ResearchWitness/actions/runs/40495834162).

This is a synthetic/exact arithmetic *software* acceptance only; no real
PMC source, empirical four-category alarm rate, independent scientific label,
power-qualified confirmatory frame, protected-custody authorization or
scientific-error discovery is established. Version remains `0.3.0.dev0`,
UNRELEASED; the real-source pilot RW-01O stays open.

## RW-04G: hypothetical paired-negative safety and joint power (merged)

The checkout-only `tools.joint_power_feasibility` calculates exact finite
bivariate negative-family alarm-count distributions from four strict invented
paired probabilities. The same conservative RW-04E harm-bound decision is
then applied to **every** possible marginal candidate/baseline alarm
count pair, yielding a hypothetical safety-pass probability. RW-04F's
positive-family power is multiplied with this result **only** under an
explicit cross-stratum independence assumption. The illustrative model
gives 80.28% positive, 42.17% safety and 33.85% **combined** success
for 129 positives + 86 negatives. This is mathematical study-design
planning, not empirical evidence. The draft still lacks real-world rate
estimates, missingness sensitivity, actual independent source labels,
licence provenance, qualified custody and confirmed scientific power.
See [joint-power protocol](JOINT_POWER_FEASIBILITY.md).

## RW-04F: hypothetical paired-family power design (merged)

The checkout-only `tools.power_feasibility` calculates exact primary-family
paired-discordance rejection probabilities from bounded, explicitly
**invented** assumptions tied to an existing RW-04D study *draft*. It also
calculates the smallest zero/zero-alarm negative-family count that can satisfy
RW-04E's conservative safety margin, **without** claiming the statistical
power of the negative safety test. In the example, primary assumptions
a=0.25/b=0.10 and alpha=0.025 require 129 independent positives for 80%
primary power. The previous 86 negative-family zero/zero threshold gives
only a ~17.6% chance of observing no alarms in 86 families when the invented
joint no-alarm probability is 0.98 per family.

These are mathematical scenario outcomes, **not** independent real-paper
labels, source acquisition, scientific superiority, practical sample-size
power verification, or an actual preregistration. The pilot RW-01O remains
an open [evidence issue](https://github.com/Smkzz/ResearchWitness/issues/35).
See [power scenario design](POWER_FEASIBILITY.md).

## 2026-10-27 exact-head engineering qualification

RW-04E [PR #39](https://github.com/Smkzz/ResearchWitness/pull/39)
qualified on its exact proposed head `82efd6ee8b4add5cf65b80a409aeaa524e58f993`:
[CI 40487322350](https://github.com/Smkzz/ResearchWitness/actions/runs/40487322350)
passed all nine Python/OS jobs and Release gate (10/10). Ubuntu Python
3.12 reported **989 tests + 300 subtests passed**.
[CodeQL 40487322199](https://github.com/Smkzz/ResearchWitness/actions/runs/40487322199)
and [dependency evidence 40487322084](https://github.com/Smkzz/ResearchWitness/actions/runs/40487322084)
also passed.

Main is the protected squash merge `36c65c5d83a42c45e2797ca91993dad7879647e6`.
Post-merge [CI 40487613265](https://github.com/Smkzz/ResearchWitness/actions/runs/40487613265)
and [CodeQL 40487613212](https://github.com/Smkzz/ResearchWitness/actions/runs/40487613212)
passed independently at that SHA. No scientific accuracy, acquisition,
rights, qualified custody, sample-size power or protected-data access is
inferred from these checks. The current release remains `UNRELEASED`.

## RW-04E: exact family-level statistical development diagnostics (merged)

The checkout-only `tools.exact_family_analysis` validates a pinned prospective
study *draft*, then recomputes the RW-04C paired development comparison from
the original declared registry/protocol/run inputs. The exact one-sided
discordance test and outward-conservative Bonferroni Clopper-Pearson harm
bound operate at declared work-family level and fail closed on unknown or
incomplete data. They do not validate registered power, actual acquisition,
labels, reviewer/custodian separation, source/certificate truth or scientific
superiority. The illustrative 86-negative-family zero-alarm feasibility
threshold is a mathematical design requirement under the example's assumptions,
not an observed real-paper result. [Statistical protocol](EXACT_FAMILY_ANALYSIS.md).

## RW-01N: complete offline raw-PMC capture and review identity chain (merged)

The checkout-only `tools.pmc_source_review_chain` checks three separately pinned
stage envelopes: original PMC response to derived JATS (RW-01M), derived source
capture (RW-01K) and source-fact/reviewer packet (RW-01J/L). It refuses source,
route, declared UTC capture time and licence/evidence mismatches while reusing
all earlier independent replays and optional developer-review reconciliation.
No real provider transfer is authenticated, legal reuse independently assessed,
work-family independence established, scientific label adjudicated or protected
holdout accessed. See [RW-01N private workflow](PMC_OAI_ENVELOPE.md#rw-01n-enforce-the-complete-declared-identity-chain).

## RW-01M: offline PMC OAI-PMH envelope-to-source bridge (merged)

The checkout-only `tools.pmc_oai_envelope` prepares deterministic raw-envelope,
original-article-span and separately derived-JATS commitments for an
operator-supplied OAI-PMH GetRecord response. It rejects mismatched OAI
identifiers, unsupported article types, ambiguous licence links, unsafe XML,
duplicate articles, and unsupported namespaces. Inherited namespace declarations
may be inserted into the standalone JATS start tag with a separate SHA-256.
Only the already-supplied bytes are processed, with no network acquisition.
Source origin, observed transfer status, licence rights, custody independence,
scientific source meaning and source labels remain unauthenticated. The
candidate's exact-head CI and post-merge checks must be inspected separately.
See [PMC envelope contract](PMC_OAI_ENVELOPE.md) and [issue #35](https://github.com/Smkzz/ResearchWitness/issues/35).

## RW-01L: declared source/version and denominator-review binding (candidate)

The checkout-only `tools.source_review_binding` replays the same JATS source bytes through the earlier RW-01K capture manifest and RW-01J review packet. It rejects mismatched source digests, version metadata or packet facts and accounts for an optional complete pair of developer-supplied reviews. It **does not** authenticate publisher rights, real reviewer independence, source meaning, or scientific denominator correctness. See [RW-01L protocol](SOURCE_REVIEW_BINDING.md).

## RW-01K: private source-version evidence capture and declared lineage (candidate)

The offline, checkout-only `tools.source_capture_manifest` utility creates a
replayable capture manifest for a user-supplied original JATS XML file,
including the source hash, declared version/family, correction/supplement
parent, retrieval route/time, rights evidence and developer exposure.
A separate registry checks duplicate versions, byte-identical independent
family claims, byte-identical purported new versions inside the same family,
and declared version/parent relationships.

These are operator **declarations**; the tool does not authenticate the
publisher, verify legal permission, prove when capture occurred, establish
real-data labelling or open protected custody. No real copyrighted paper is
committed. See [source capture protocol](SOURCE_CAPTURE_LINEAGE.md).
The next RW-01 evidence gate requires legally usable independently verified
original-source/version captures and substantively independent source-scope
annotations before comparing the legacy PR #11 denominator resolver.

## RW-01J: source-bound development annotation and review protocol (candidate)

The checkout-only `tools.denominator_scope_review` tool prepares original-byte
JATS denominator-fact packets without disclosing the detector's selected
denominator, comparison or source-scope verdict. It validates two separately
submitted complete development annotations, source/packet commitments and
explicit source-fact references, then preserves dissent, missing evidence,
copied records and visible competing bases. The tool cannot authenticate
reviewer identities or scientific truth; synthetic tests are **not** an
independently labelled real-paper dataset.

Genuinely separate licensed real-source review and substantive adjudication
remain missing evidence. No protected custody, PDF/Windows privilege, author
contact or scientific superiority evaluation is qualified by this tool.
See [denominator scope review](DENOMINATOR_SCOPE_REVIEW.md).

## RW-01I: original-byte denominator source evidence (candidate)

The installed `audit-jats --include-denominator-trace` option makes the
**current** JATS percentage detector's denominator decisions inspectable by
linking its source facts back to original XML element byte ranges and stable
paths. It does not independently resolve paper scopes, change which
denominator the existing detector accepts, infer missing populations or
promote a conditional computation into a verified scientific relationship.
Competing values and unresolved results remain visible, with all source
facts in private JSON and a bounded escaped HTML preview.

Optional source-fact checks reparse unchanged XML and refuse fabricated
numeric references. Bundle replay checks original source, implementation
and recorded trace; an externally held manifest digest is still needed to
detect coordinated replacement. See
[JATS_DENOMINATOR_TRACE.md](JATS_DENOMINATOR_TRACE.md).

RW-01 is still partial. The broader old PR #11 denominator resolver and
source population adjudication remain to be reconciled separately; no
protected evaluation or PDF/Windows custody gate is passed by this slice.

## RW-01H: opt-in original-byte JATS SD/SE/n source review (candidate)

The installed `audit-jats --include-sd-se-n` option reuses the narrowly
scoped legacy `paper_statistics_source.py` checker on the existing immutable,
original-byte table projection. It compares only a single-row source triple
n, SD and SE with compatible column scope **and** a table caption explicitly
stating independent observations and the formula SE = SD / sqrt(n).
Adjusted, weighted, paired, clustered, repeated, negated, panel-specific or
missingness contexts remain unreviewed/unsupported. The eligibility decision
compares exact rounding intervals for both SD and SE; a difference compatible
with some underlying values is **not** reported as a discrepancy. Original XML cell/row anchors are preserved;
source hashes do not establish publisher authenticity. The default JATS
percentage audit and earlier opt-in methods are unchanged.

Results are unreviewed arithmetic candidates in a private JSON/escaped HTML
bundle and replayed from preserved XML. See
[RW-01H contract](JATS_SD_SE_N_REVIEW.md). This is partial RW-01; remaining
denominator/source qualification and independent scientific study evidence
are outstanding. No protected PDF/custody execution is activated.

## RW-01G: opt-in original-byte JATS prose sample-flow review (candidate)

A new `audit-jats --include-prose-flows` option projects eligible, standalone
body `<p>` elements using the *same* bounded, original-byte parser used for
tables. The narrow legacy one-paragraph sample-flow adapter and already
integrated `check_flow_relation` are reused for explicit totals, exclusions and
remaining cohorts. Each operand's text quote refers to a normalized
projection; the attached byte range covers the **whole original paragraph
element**, not the individual number token. Other prose and multi-paragraph
relationships are excluded with visible limitations. Disjointness,
exhaustiveness/sequential operation, group and timepoint must be explicit;
quoted examples, negated exclusion partition cues and unrelated category
descriptions are not promoted. Unclear cases remain inconclusive/unsupported.
Body paragraphs excluded for context/complex markup are counted explicitly.

Opt-in cases appear in the private JSON/escaped HTML report, and are replayed
from preserved XML; the unchanged default audit remains percentage-only.
This is still partial RW-01, not automatic research verification or
independent source-truth qualification. See
[JATS_PROSE_FLOW_REVIEW.md](JATS_PROSE_FLOW_REVIEW.md) and the
[integration map](INTEGRATION_MAP.md).

## RW-01F: optional original-source 2×2 arithmetic (candidate)

The installed `audit-jats --include-unadjusted-2x2` option maps bounded
explicitly unadjusted odds-ratio rows from the current original-byte-preserving
JATS table projection to the existing `recompute_two_by_two` arithmetic helper.
It is a selective adaptation of the legacy PR #11 source checker, not a second
parser, a full source-interpretation system or a new trusted proof family.
Unknown layout, matched/paired designs, absent explicit independent-group
scope, adjustment, source cues, extra rows, footnotes and zero-cell conventions
abstain. Source-mapped candidates are human-review material only;
source origin and scientific correctness are NOT established.

The opt-in review and optional table projection are replayed against preserved
source bytes and implementation identifiers inside the existing private bundle.
See [the detailed contract](JATS_2X2_RATIO_REVIEW.md) and [integration map](INTEGRATION_MAP.md).
Candidate CI and exact main post-merge receipts belong to the associated PR.
RW-01 is still partial; legacy source-flow parsing and other ratios remain open.

## RW-01E: explicit sample-flow arithmetic (candidate)

The unchanged bounded `paper_flow.py` model from legacy PR #11 and its
original operand-only test cases are selectively integrated. It checks only
explicit same-population/timepoint operations with disjointness and completeness
affirmed by the caller. Unknown scope, overlap or relation structure abstains.
This is NOT automatic sample-flow extraction from a paper or evidence that
published results are erroneous. Source mapping and remaining legacy stack
still need separate qualification. See [integration map](INTEGRATION_MAP.md).

## RW-01D: source-mapped table projection (candidate)

The installed audit-jats --include-structure optionally projects the existing
original-byte JATS parser to the immutable PaperDocument table model. Header
references, row/column spans, original XML offsets, caption denominator cues,
numeric surface forms and footnotes are preserved without guessing scientific
context. The existing detector's conditional/unknown denominator decisions stay
unresolved. See [the table model contract](JATS_TABLE_PROJECTION.md).

This is partial RW-01 work. Rich legacy flow/ratio integrations and protected
custody remain pending. Qualification belongs to the exact PR head; a proposal
is not independent scientific accuracy evidence.

## RW-04D — prospective preregistration draft (candidate)

A new checkout-only offline `tools.research_preregistration` validator accepts
strict versioned prospective study **drafts**, with an accompanying JSON Schema
and entirely synthetic pilot fixture. It requires explicit work-family split,
positive and false-alarm endpoints, predeclared paired tests, sample-size
justification, separate alpha allocation, resource/time limits, a finite
stopping plan, and a no-peeking/no-reuse policy. Its canonical digest may
be matched to an externally kept hash.

This validation **does not timestamp or freeze a study with an independent
custodian**, verify source labels/sample-size power, see any holdout or authorize
actual money use. It always returns a draft-only non-qualified receipt.
RW-04, RW-03 custody and RW-05 scientific evidence remain unfinished. See
[the registration contract](RESEARCH_STUDY_REGISTRATION.md) and
[the benchmark specification](BENCHMARK_PROTOCOL.md).

## Paired development comparison slice - 2026-10-26

RW-04C adds `tools.paired_development_comparison`, a checkout-only,
deterministic comparison of two externally pinned registered development runs.
It preserves all work-family denominators, negative-family alarms before
certificate validation, missing results and resource-budget equivalence.
The output is a descriptive comparison of declarations, not a scientifically
independent accuracy estimate. RW-04 remains incomplete pending independent
source/certificate adapters, sample registration and sealed evaluation.

## Installed JATS review candidate - 2026-10-26

PR #22 introduces the installed `audit-jats` and `replay-jats` CLI using
the current bounded JATS parser as one implementation shared with the checkout
tool. Results use immutable source hashes, exact source offsets, JSON/HTML and a
recomputed manifest-validated replay. Decimal context mutation does not silently
change arithmetic. Denominator and scientific interpretation ambiguity still
abstain. Engineering qualification of the exact proposed head is recorded in
PR #22; the historical 752-test uncommitted result is not a CI receipt.

This is no sealed research evaluation, PDF isolation or scientific discovery proof.
No author contact, provider billing or public package publication is performed.

## Source-bound execution slices - 2026-10-25

RW-01B preserves the legacy immutable canonical model and bridges the current JATS
detector to exact original XML element anchors and numeric assertions. Unknown
context, denominator ambiguity and conditional results remain explicit. Separate
integer arithmetic replay checks resolved numerical relationships. The legacy
normalizing parser and full installed paper-audit stack remain unmerged.

RW-04B adds a fixed registered JATS runner and runnable synthetic example. Unlike
the earlier receipt-only scorer, it actually captures source bytes, runs the source
adapter in a pinned-code subprocess, replays arithmetic and records outcomes.
It retains known alarms before semantic validation, preserves registered denominators,
requires the registered target rather than substituting another finding, and
supports read-only interrupted-run recovery. Its code snapshot and pipe/time caps
are not an OS security sandbox, source authentication or independent adjudication.
See [the runner guide](JATS_DEVELOPMENT_RUNNER.md),
[integration map](INTEGRATION_MAP.md) and
[implementation receipt](IMPLEMENTATION_2026-10-25.md).

Both RW-01 and RW-04 remain partial. Rich table/source-detector consolidation,
installed CLI wiring, formal comparative registration, reviewed labels and sealed
scientific evaluation are still pending. No package/tag release, protected-data
access, paid provider, author contact or native PDF/custody activation is claimed.
Exact candidate and post-merge qualification is recorded in the containing PR,
not invented in a document written before CI.

## Initial implementation slices - 2026-10-24

PR [#19](https://github.com/Smkzz/ResearchWitness/pull/19) adopted the plan as
`32a8f20f0f64a0dd6c6e9c9cb8a0a4c4e3e12732`. PR
[#20](https://github.com/Smkzz/ResearchWitness/pull/20) merged the first code slices as
`b2d4863d28e037d35bd8052997e6b02318977771`. RW-01A selectively migrated the standalone
2x2 helper; RW-04A added [development receipt accounting](DEVELOPMENT_RECEIPT_SCORER.md).
That scorer remains explicitly about supplied declarations, not certificate replay.
The new runner supplies an outer execution layer without silently changing those
scorer semantics. The [2026-10-24 implementation receipt](IMPLEMENTATION_2026-10-24.md)
preserves its earlier focused checks and scoped AI-review limitations.

PR #20's qualified candidate reported 616 tests and 262 subtests on Ubuntu/Python
3.12, with all nine platform/Python jobs, Release gate, CodeQL and Dependency evidence
passing. Post-merge [CI 40126923144](https://github.com/Smkzz/ResearchWitness/actions/runs/40126923144)
and [CodeQL 40126923193](https://github.com/Smkzz/ResearchWitness/actions/runs/40126923193)
passed at that baseline. These are historical receipts, not new results for RW-01B/RW-04B.

## Merged baseline

PR [#13](https://github.com/Smkzz/ResearchWitness/pull/13) merged on 2026-10-16 at
`cb0270490a9bf1592a1d194cad395912afcefe9f`, tree
`657bc3effdf3d85707565a5cb386389787ac2299`. Its qualified head was
`469c3160a4f58402841f60ddb95e28b67800198a`, with the identical tree.
Post-merge [CI 38900068975](https://github.com/Smkzz/ResearchWitness/actions/runs/38900068975)
and [CodeQL 38900068843](https://github.com/Smkzz/ResearchWitness/actions/runs/38900068843)
passed. These are historical integration identities, not the current head.

PR [#17](https://github.com/Smkzz/ResearchWitness/pull/17) merged on 2026-10-16 at
`397ef8a978ff8e9bc406f7de330e45b2a0f8b5f2`, aligning documentation. PR
[#18](https://github.com/Smkzz/ResearchWitness/pull/18) merged on 2026-10-17 at
`242abaa2b5fe1f064ac10f14ae88e9bdfc825c1a`, aligning intake/export validation,
reserving generated metadata names and enforcing the 64 MiB aggregate input limit.
Main [CI 39030296638](https://github.com/Smkzz/ResearchWitness/actions/runs/39030296638)
and [CodeQL 39030296605](https://github.com/Smkzz/ResearchWitness/actions/runs/39030296605)
passed. The later scheduled [CodeQL 39233639894](https://github.com/Smkzz/ResearchWitness/actions/runs/39233639894)
passed on 2026-10-19 at that same head.

[Issue #14](https://github.com/Smkzz/ResearchWitness/issues/14) is closed. Internal
10/10 engineering acceptance used disclosed AI-assisted review, not an independent
human audit, security certification or scientific evaluation. The
[final assessment](OSS_QUALITY_FINAL.md), [maintainer record](OSS_MAINTAINER_REVIEW.md)
and [checkpoint](../validation/OSS_QUALITY_CHECKPOINT.json) remain pinned records.
No GitHub Release or PyPI publication is claimed for this development version.

## Available and pending

| Area | Observed state | Planned package |
|---|---|---|
| Deterministic verifier, intake, reports/export | Available for ten bounded families | Preserve in RW-01/RW-08 |
| JATS/metadata tools | Checkout-only, narrow supported relationships | RW-01/RW-02/RW-09 |
| Paper-audit stack #6-#11 | Stack unmerged; 2x2 helper and canonical model selectively reused | RW-01 |
| Canonical JATS bridge | Original-byte source evidence and exact percentage replay; not full rich table consolidation | RW-01 |
| Registered development execution | Fixed JATS worker, bounded recording and read-only recovery | RW-04 |
| #12 local preview/custody worker | #12 closed on GitHub; UI half landed as #99 (JATS-only on main's pipeline); custody separate in #98, held for Sami's security review; authority not qualified | RW-03/RW-09 |
| Real PDF extraction | Disabled pending real sandbox/image qualification | RW-03 |
| Windows managed metadata | Fails closed pending ACL ownership qualification | RW-03 |
| Claim compiler and adversarial search | Proposed system components, not implemented end to end | RW-06/RW-07 |
| Independent scientific evaluation | Comparative design, reviewed labels and sealed study pending | RW-04/RW-05/RW-10/RW-11 |
| Routine agent authority | Autonomous within safety and zero-incremental-cost limits | AGENTS.md |

#5 is an ancestor of #6, not independent duplicate work. Dependency PRs #15/#16
were open at the earlier snapshot; refresh before acting. Installed-core Windows
support is separate from managed metadata ACLs. No synthetic PDF/custody test or
fixed JATS subprocess establishes real isolation, scientific Wave 3 or broad
independent precision/recall. Missing evidence remains missing.

## Current operating policy

Agents make ordinary technical decisions, obtain scoped AI review, perform qualified
merges and prepare scoped releases without routine human signoff. Only new safety
authority or actual unauthorized spending requires escalation. Scientific evidence
is a gate, not a request for an opinion. See [DECISIONS.md](DECISIONS.md).

## Historical records

Current interfaces: [README](../README.md), [architecture](ARCHITECTURE.md),
[protocol](PROTOCOL.md), [offline tools](OFFLINE_RESEARCH_AUDIT.md),
[source review](SCIENTIFIC_CANDIDATE_REVIEW.md), [security](../SECURITY.md),
[PDF qualification](PDF_SANDBOX_QUALIFICATION.md), [contributing](../CONTRIBUTING.md)
and [release procedure](RELEASING.md). [MVP.md](MVP.md) describes the existing narrow
product contract, not a competing future priority list.

The following are dated evidence, not instructions to repeat old approval loops:

- [Initial OSS audit](OSS_QUALITY_AUDIT.md) and pinned final engineering records.
- [2026-10-15 campaign report](../RESEARCHWITNESS_NEXT_CAMPAIGN_REPORT.md) and its
  [checkpoint](../validation/RESEARCHWITNESS_NEXT_CAMPAIGN_CHECKPOINT.json).
- [2026-10-14 scientific-readiness record](../validation/SCIENTIFIC_EVALUATION_READINESS.md).
- [Historical MVP validation](VALIDATION.md) and [verifier-wave records](../validation/verifier-wave/README.md).
- [Preserved pre-merge checkpoint](../validation/history/OSS_QUALITY_CHECKPOINT-premerge-20261016.json).

Preserve frozen dates, source hashes, failed attempts, exposure decisions and labels.
Append new evidence; never relabel old results as independent, human-reviewed or
successful. No private custody records belong in public Git or run receipts.

## RW-09 local JATS UI merge receipt

[PR #99](https://github.com/Smkzz/ResearchWitness/pull/99) merged as
`c973f802d5dc9a4dd8eefd9bacce810c68391389`, from head
`ae155a2a22de5dd6b57035aad1e51160f1f2dcbe`. This partial engineering slice
adds the loopback local preview on main's JATS pipeline, installed assets and
manifest-pinned bundle replay; it does not complete RW-09. The ledger retains
`todo` because the package dependencies and full acceptance remain unmet.

Post-merge checks were awaited on that exact merge SHA (12 success, no failures,
pending or skipped). GitHub check-runs and the separate CodeQL workflow were
also inspected. Exact check conclusions and job IDs:

| Check | Conclusion | Job ID |
|---|---|---|
| Python 3.11 / ubuntu-latest | success | 137374193602 |
| Python 3.12 / ubuntu-latest | success | 137374193683 |
| Python 3.13 / ubuntu-latest | success | 137374193624 |
| Python 3.11 / windows-latest | success | 137374193656 |
| Python 3.12 / windows-latest | success | 137374193694 |
| Python 3.13 / windows-latest | success | 137374193663 |
| Python 3.11 / macos-latest | success | 137374193629 |
| Python 3.12 / macos-latest | success | 137374193630 |
| Python 3.13 / macos-latest | success | 137374193712 |
| Release gate | success | 137374193479 |
| Analyze Python (CodeQL workflow) | success | 137374193348 |
| update-pip-graph | success | 137374215058 |

Runs: [CI 45076312218](https://github.com/Smkzz/ResearchWitness/actions/runs/45076312218),
[CodeQL 45076312187](https://github.com/Smkzz/ResearchWitness/actions/runs/45076312187),
[graph update 45076318299](https://github.com/Smkzz/ResearchWitness/actions/runs/45076318299).
There is no additional check named `CodeQL` on this merge SHA: its workflow's
check is `Analyze Python`. Dependency evidence and Devin Review were PR checks,
not additional post-merge checks.

Reviewer approved for engineering only. Devin Review was automated AI review;
the Devin testing agent's browser test was at `1959024`, not the final head.
That is not independent human visual/accessibility or security review.
Human visual and accessibility review remain pending. Independent security
review of the `researchwitness_ui` HTTP adapter remains pending and gates **any
RW-09 preview release and any use with non-public sources**. JATS XML only;
scientific performance remains unestablished. Protected custody stays **NOT RUN**,
PDF stays **unqualified**, and custody PR #98 stays held for Sami's security
review. No release, security qualification or custody activation is recorded.
