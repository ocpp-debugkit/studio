# CURRENT_STATE.md

> Living document — updated inside every PR before merge.

## Current version

`0.5.5` - `contract-v2` (#96/#97): the conformance corpus grows from 15 scenarios
to 18, regenerated against toolkit `0.4.5`, and the harness and `studio ci` gate on
18/18. The three additions cover the firmware statuses and the non-`Invalid`
authorization refusals the frozen corpus never reached, which is how the 0.5.4 rule
defects stayed green at 15/15. Detection behavior is unchanged from 0.5.4;
`contract-v2` is a strict superset of v1, with v1's 15 fixtures and goldens
identical byte for byte.
Earlier: `0.5.4` (OCPP 1.6 spec-conformance fixes to three detection rules,
#92/#93, parity with toolkit 0.4.5), `0.5.3` (per-connector
`METER_VALUE_ANOMALY` and `STATUS_TRANSITION_VIOLATION`, parity with toolkit
0.4.1/0.4.2), `0.5.2` (one-line macOS installer), `0.5.1` (macOS app-bundle
naming), `0.5.0` (first public release).

## Active milestone

**S5 — Live capture (0.4.0): complete.** S0–S5 are done. S5's flagship — a live
WebSocket MITM proxy between a charge point and its CSMS — works end to end from
the terminal (WS codec #54, decode #55, proxy #56, the `studio capture` CLI #57)
and in the GUI: a live-capture surface (#59) streams the proxy's events into the
inspector through the effects channel (#58, ADR-0009), and explicit-fault
criticals raise OS notifications live (#60, ADR-0011) — all **in-runner**
(`update_fx` + `fx.spawn` + the effects-bound platform services), no runner-eject.

**S6 — public release & launch (0.5.0): complete — released.** Packaging is
wired (#70) — `native package` builds a macOS `.app` (ad-hoc `.dmg`) and a Linux
`.tar.gz`, and a tag-triggered [release workflow](.github/workflows/release.yml)
publishes both to a GitHub release (see [RELEASING.md](RELEASING.md)). The
automation smoke now **drives** the GUI (#71) — clicking the replay transport,
a filter facet, and the Live tab, asserting the semantics tree after each and
screenshotting the inspector + live surfaces. The conformance contract is frozen
as `contract-v1` (#72, [docs/CONTRACT.md](docs/CONTRACT.md), ADR-0012). The docs
are release-ready (#73): the README is present-tense with install / usage and a
live inspector screenshot, and a [CHANGELOG](CHANGELOG.md) records the 0.5.0
notes. **v0.5.0 is cut and published (#74)** — the tag drives the release
workflow, which builds and attaches the macOS + Linux packages. Next themes
(menu-bar monitor, notarization, TLS, 2.0.1) are post-0.5; see
[ROADMAP.md](ROADMAP.md).

## What's done

### contract-v2: the 18-scenario corpus (Issue #96)

The vendored corpus was frozen at 15 scenarios for 0.5.0 (ADR-0012) while the
toolkit's grew to 18. The three missing ones were exactly the blind spots that let
#92 hide: no pinned fixture exercised a `FirmwareStatusNotification` status, a
non-`Invalid` `idTagInfo`, or the connector-status transitions the old matrix got
wrong, so the harness sat at 15/15 while three rules disagreed with the spec.

- ✅ **`contract-v2`** cut per ADR-0012's rule, recorded in
  [ADR-0013](docs/adr/0013-contract-v2-corpus.md): 18 fixtures + goldens
  regenerated from the published toolkit `0.4.5`, harness gate now **18/18** under
  both `native test` and `studio ci`
- ✅ Added `firmware-update-success` (`[]`), `firmware-update-failure`
  (`["FIRMWARE_UPDATE_FAILURE"]`, covering the `InstallationFailed` the old rule
  missed) and `refused-authorization` (`["FAILED_AUTHORIZATION"]`, covering
  `Blocked` / `Expired` / `ConcurrentTx`)
- ✅ **Strict superset of v1:** regenerating all 18 reproduces v1's 15 fixtures and
  goldens byte for byte, so nothing previously asserted changed. `contract-v1`
  stays reachable through the `v0.5.4` tag's tree rather than being vendored twice
- ✅ `harness.zig` derives everything from `scenario_names`, so the three names are
  the only code change; `docs/CONTRACT.md`, the conformance README, the top-level
  README and `docs/cli-parity.md` updated. ADRs and CHANGELOG history left as
  written
- The contract docs now say plainly that the corpus is a sample rather than a
  proof: 18 scenarios still do not cover the 81 ordered connector-status pairs or
  most of the status cross-products, so a green harness is evidence, not proof
- Does not settle #94 (whether a rule fix that moves no golden needs a bump); "a
  new scenario" is named explicitly by ADR-0012, so this cut is the clear case

### OCPP 1.6 spec-conformance parity (Issue #92)

Three rules read the 1.6 spec wrongly in the same way the toolkit's did, fixed
there in toolkit#154/#155/#156 and published as toolkit 0.4.5. Ported here so the
two engines stay equivalent:

- **`FIRMWARE_UPDATE_FAILURE`** matches exactly the two failure values of the
  `FirmwareStatus` enumeration (edition 2, section 7.25), `DownloadFailed` and
  `InstallationFailed`. It previously matched `DownloadPaused`, `InstallFailed`
  and `InstallRebootingFailed`, none of them 1.6 values, and missed
  `InstallationFailed`, so a conformant failed install went undetected.
- **`STATUS_TRANSITION_VIOLATION`** uses the section 4.9 transition table
  transcribed cell by cell, 53 permitted transitions, with the spec's cell labels
  alongside each row. The old matrix flagged 22 transitions the table permits,
  most of them in the `Faulted` and `Unavailable` recovery rows, and permitted 2
  it omits (`Preparing -> Unavailable`, `Finishing -> Reserved`).
- **`FAILED_AUTHORIZATION`** reports every refusing `AuthorizationStatus`
  (section 7.2): `Blocked`, `Expired`, `ConcurrentTx` alongside `Invalid`, with
  the status named in the description. It fired on `Invalid` alone.

`contract-v1` is untouched: no fixture or golden edited, and the harness is
15/15 under `native test` and `studio ci`. Verified against the published
toolkit 0.4.5 directly, not just through the corpus: both engines return
identical failure-code sets on 97 probe traces covering 10 firmware statuses,
6 authorization statuses, and all 81 ordered `ChargePointStatus` pairs. Three
tests added, one of them transcribing the section 4.9 table independently so the
matrix cannot drift again without a named failure.

Deliberately unchanged, each its own issue if wanted: a repeated identical
status is still a violation (the table has no diagonal, though a
`TriggerMessage`-driven `StatusNotification` legitimately repeats), and
connectorId 0 is not checked against its narrower applicable set.

### S0 — Foundation ✅

- **Repository genesis** — Apache-2.0 `LICENSE`, `.gitignore`.
- **Scaffold + identity** (#5) — native-rendered Native SDK skeleton (`app.zon`,
  `src/main.zig`, `src/app.native`, `src/tests.zig`), `NOTICE`, `.editorconfig`;
  bundle id `io.github.ocpp-debugkit.studio`, display name "OCPP DebugKit Studio".
  A window opens; the placeholder counter view stands in until S3.
- **CI + automation smoke test** (#6) — `.github/workflows/ci.yml`: a `verify`
  matrix (macOS + Linux) running doctor / validate / headless null-platform
  tests / strict check, and a Linux Xvfb `smoke` job that drives the running
  app through its automation server and uploads a rendered screenshot.
  `scripts/smoke.sh` is the portable driver.
- **Founding docs & governance** (#7) — README, ROADMAP, CURRENT_STATE, AGENTS,
  CONTRIBUTING, CODE_OF_CONDUCT, SECURITY.
- **Architecture decision records** (#8) — ADR-0001..0004: independent
  implementation, macOS-first platforms, native-rendered UI, Zig zero-config.

**Exit criteria met:** CI green on macOS + Linux; `native doctor --strict` clean.

### S1 — Engine core ✅

The pure-Zig, headless OCPP engine under `src/ocpp/`, mirroring the toolkit's
conformance contract (behavior, not source) and tested via
`native test -Dplatform=null`:

- **Types & value boundary** (#11) — canonical `Event` / `Session` / trace /
  parse-result types, the `Direction` / `MessageType` / `Status` enums, and the
  `std.json.Value` payload boundary (ADR-0005).
- **Event normalizer** (#12) — message classification, ISO 8601 / epoch
  timestamp normalization, and two-pass direction inference.
- **Trace parser** (#13) — JSON object / JSONL / bare-array formats, structural
  validation, per-entry warnings, and untrusted-input limits (10 MB, 10 000
  events), into a caller-owned arena.
- **Session timeline** (#14) — transactionId correlation, connector / time-based
  distribution of un-keyed events, and session status.

**Exit criteria met:** the vendored `normal-session` fixture parses and
correlates end to end (one completed session, transactionId 100001); engine
tests green headlessly on macOS + Linux.

### S2 — Detection + conformance ✅

The full 16-rule OCPP 1.6J failure taxonomy in `src/ocpp/detection.zig`, mirroring
the toolkit's `detection.ts`, plus a harness that locks Studio's output to the
toolkit's:

- **Failure model + foundational rules** (#19) — the `Failure` / `FailureCode` /
  `FailureSeverity` model and rules 1–3.
- **Protocol & transaction rules** (#20) — rules 4–10.
- **Timing & anomaly rules** (#21) — rules 11–16.
- **Conformance harness** (#22) — 15 vendored scenario traces + goldens
  (`src/ocpp/conformance/`, `contract-v1`, generated from the toolkit) and a
  `native test` gate asserting Studio's de-duplicated, sorted `FailureCode` set
  matches each golden.

**Exit criteria met:** 15/15 scenarios match the locked goldens.

### S3 — Inspector UI (0.2.0) ✅

Every issue landed:

- **Inspector shell (#27)** — the placeholder counter is replaced by a Zig
  `canvas.Ui` builder view (ADR-0006), a bounded multi-trace workspace `Model` /
  `Msg` / `update` (`src/ui/`), and trace loading from command-line path
  arguments (read unbounded in `main` via `init.io`) plus a built-in sample.
- **Virtualized event timeline (#28)** — a windowed virtual list
  (`ui.virtualList`) in a model-owned `split`: one row per event (severity dot,
  time, direction, message, type), row selection, and a first-cut detail pane.
  The window stays viewport-sized in widget nodes no matter the trace length.
- **Trusted ingestion + capacity (#29)** — trace files the user opens now parse
  under raised `trusted_limits` (256 MB / 2M events) vs. the browser-scale
  `untrusted_limits` kept for live/pasted data (ADR-0007). A 500k-event trace
  parses, correlates, and stays viewport-bounded in the timeline. Failure
  detection is capped at 50k events (several rules are O(n²)); past it the trace
  is fully inspectable but detection is skipped and the UI says so — the O(n)
  detection rewrite is tracked in #36.
- **Message inspector + session panel (#30)** — selecting a timeline row unpacks
  the event in the detail pane: normalized fields, the session it correlates
  into (transaction id, status, connector, start/stop, event count) with a
  jump-to-first-event control, a model-owned disclosure tree over the payload
  (`ui.tree` + the ARIA keymap, bounded in depth/breadth/node-count for hostile
  input), and the raw OCPP-J array pretty-printed. Jump selects the session's
  first event (highlighting it and driving the panels); the literal timeline
  viewport scroll rides the same runtime-eject as #33.
- **Failure panel (#31)** — a fixed-height drawer under the timeline lists every
  detected failure, ranked critical → warning → info (then by first event), each
  with its severity, code, and description. Selecting one expands its remediation
  steps and affected events (accordion) and jumps to its primary event, so a
  failure and its evidence line up. A clean trace shows a positive
  "no failures detected" state; the status bar carries the severity breakdown.
- **Search & filter (#32)** — a toolbar over the timeline: a free-text search
  field (matching action / unique id / payload, case-insensitive) plus AND-composable
  toggle facets (message type, direction, severity). The filtered index set is
  derived in the build arena and drives the virtual list, so filtering a huge
  trace stays viewport-sized (hidden rows never become widgets); the status bar
  shows the match count and an empty result shows a quiet "no matching events".

Deferred out of S3: interactive open — native dialog + drag-drop (#33) — and the
timeline viewport scroll on jump (session/failure), both of which need an ejected
runner (see ADR-0006). Tracked as follow-ups, not blockers.

### S4 — Analysis parity+ (0.3.0) ✅

Every issue landed:

- **Report generation (#41)** — `src/ocpp/report.zig` renders a trace analysis as
  Markdown and self-contained HTML, mirroring the toolkit's reporter (the same six
  sections: header, session overview, timeline summary, failures, suggested next
  steps, event appendix). All trace-derived text is escaped on both paths (HTML
  entities; Markdown table/line-structural chars) — hardening the untrusted-input
  path beyond the toolkit's HTML-only escaping — and every list section is bounded
  so a dataset-scale trace can't produce an unbounded document. A small
  `src/ocpp/summarizer.zig` (ADR-0003 parity) derives the per-session summaries
  the report consumes.
- **Anonymize-on-export (#42)** — `src/ocpp/anonymize.zig` rewrites a parsed trace
  to shareable JSON: known sensitive keys (idTag / serials / stationId /
  identifier) are replaced, `transactionId`s resequenced, and email / phone / IPv4
  patterns redacted in string values (hand-rolled matchers, since Zig std has no
  regex), emitting pretty JSON. It mirrors the toolkit's code — including its two
  documented quirks (meter values are not transformed; `transactionId` resequences
  per occurrence) — flagged in-code rather than silently diverging.
- **Semantic trace diff (#43)** — `src/ocpp/diff.zig` compares two parsed traces
  (mirroring the toolkit's `diffTraces`): events matched by OCPP UniqueId, with
  field-level diffs (timestamp / direction / action / payload-deep-equal /
  errorCode), added/removed events, a failure-set delta by code, and a
  first-session summary comparison. Includes a recursive JSON deep-equality check
  and a compact-JSON renderer for the changed values.
- **Replay (#44)** — `src/ocpp/replay.zig`, a deterministic, timer-free
  `ReplayEngine` (step / stepBack / jumpTo / getState / reset) at parity with the
  toolkit, plus a manual-scrub **transport** in the timeline pane (First / Prev /
  Next / Last + a position readout) that steps the selection over the visible
  (filtered) events, reusing `select_event`. Real wall-clock auto-play is deferred
  to the runner-eject bucket (#33), since the zero-config runner exposes no timer
  effect (spiked).
- **Headless CLI (#45)** — `src/cli.zig`, a second face in the same binary:
  `inspect` / `report` / `diff` / `anonymize` / `ci` / `scenario`, dispatched in
  `main` before any window opens (no runner eject — the spike confirmed a clean
  `main`-branch). A testable render core (pure `render*(bytes) → bytes`) under a
  thin argv / `init.io` / stdout shell; `conformance/harness.zig` grew a callable
  `runAll` / `runNamed` for `ci` / `scenario`. Parity and the intentional
  differences are documented in [docs/cli-parity.md](docs/cli-parity.md).

## What's next

**S6 — public release & launch (0.5.0)** — package the app (signed/notarized
macOS + a Linux package via `native package`), freeze `contract-v1`, and polish
docs for a first public release. Studio stays pre-1.0 while Zig, the Native SDK,
and the toolkit conformance reference are all pre-1.0 (see the ROADMAP versioning
note). The S5 flagship — the live WS proxy, the `studio capture` CLI, and the
live inspector surface with notifications (#54–#60) — is landed.

## Known blockers / decisions pending

- None. Foundational decisions are captured as ADRs.

## Area status

| Area | Status |
| --- | --- |
| `repo` (tooling, CI) | ✅ S0 CI + S6 packaging/release (#70) + driven GUI suite (#71) |
| `docs` (docs, ADRs) | ✅ done for S0 |
| `ocpp` (engine) | ✅ S2 + ingestion (#29) + reports (#41) + anonymize (#42) + diff (#43) + replay core (#44); O(n) detection pending (#36) |
| `ui` (native views) | ✅ S3 inspector (#27–#32) + replay transport (#44) + live-capture view (#59) + live notifications (#60) |
| `capture` (live proxy) | ✅ S5: WS transport (#54) + frame decode (#55) + MITM proxy (#56) + live notifications (#60) |
| `cli` (headless) | ✅ inspect/report/diff/anonymize/ci/scenario (#45) + live `capture` (#57) |
| `conformance` | ✅ S2 (15/15) + frozen `contract-v1` (#72, docs/CONTRACT.md); widened to `contract-v2` (18/18) in #96 |
