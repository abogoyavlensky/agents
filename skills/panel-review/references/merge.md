# Merge: one set from many finders

Read this when the finders have returned: all of them, or in full mode every codex finder for stage 1
(see "Two stages" below). Merging is bookkeeping done by you, the main session. You do
not review code here, you do not add findings, and you do not judge whether a finding is true. A
verifier with the code in front of it does that next. An opinion formed here would bias the set the
verifier gets, so stay mechanical.

Work only from the `finder-<P>.md` files in the round folder.

## Steps

1. **Split out what is not a defect in the change.** Open questions (`?` ids) go to `## Open
   questions`. Findings marked `pre_existing: yes` go to `## Pre-existing`. Neither is deduped or
   boosted, and neither goes to verify.
2. **Deduplicate.** Two findings are the same when they name the same file within two lines of each
   other **and** describe the same problem. Merge them into one, keeping the clearest title and body.
   Same location with different problems stays as two findings.
3. **Confidence** on a merged finding is `min(99, highest + 10 × (distinct models − 1))`. The model
   comes from the finder id: every id starting with `X` (`X`, `XB`, `XQ`, `XD`, `XA`) is codex, and
   `O` is Claude. There are two models, so the boost is at most +10, and only when codex and Opus
   both reported the problem. Two codex finders agreeing (`XB1` and `XA2`) share one model's blind
   spots and earn no boost; neither does one finder reporting the problem under two of its lenses.
   Still merge them and list every id under `sources`.
4. **Severity** is the highest severity any input claimed. The verifier can lower it.
5. **Drop nothing.** A single-source, low-confidence finding is kept and verified like any other. Low
   confidence says how far the finder traced the failure; finishing the trace is the verifier's job. One
   reviewer looking in the right place is the normal case for the worst bugs.

## Two stages (full mode)

In full mode the codex finders usually finish well before Opus. Do not wait for it:

- **Stage 1**: when every codex finder has finished, merge their findings by the steps above and send
  them to verify. Number them `M1…` most severe first.
- **Stage 2**: when `finder-O.md` arrives, take each Opus finding in turn:
  - **Same problem as an existing `M` finding** (same rule as step 2): add the `O` id to its
    `sources`, recompute the confidence (now two models, +10) and keep the `M` id. Do not verify it
    again; its verdict is already on the way. One exception: when the Opus finding claims a
    **higher severity** than the `M` finding was sent to verify with, raise the severity and send the
    finding to stage 2 as well, so the raised severity is judged rather than taken on trust.
  - **New problem**: append it as a new `M` finding, numbered after the last stage-1 id, and send it
    to stage 2.
  - **Open questions and pre-existing**: add them to their sections as usual.
- Mark each finding sent on in stage 2 with `- stage: 2` so Step 5 can collect them.

`M` ids are stable labels once assigned, so after stage 2 they are no longer strictly most-severe
first. The report orders findings by gating, then severity, not by id. If Opus finishes before or
together with codex, merge everything in one pass and skip the staging.

## `merged.md` template

```markdown
# Merged findings: <task> / <round>

Sources that reported: XB, XQ, XD, XA, O. Missing: none.

## Findings

### M1: <title>
- sources: XB2, O1
- location: app/sync/worker.go:88
- severity: major
- confidence: 95
- lenses: bugs, impl
- trigger: <…>
- fix: <…>

<body>

## Open questions

- O3?: <question> (app/config.go:41)

## Pre-existing

- XQ4: <title> (app/cache.go:12), <severity>
```

Number `M` ids most severe first (within a stage). Every `M` finding lists the finder ids it came
from, since that is how the report shows which models agreed.

**Examples.**

- `O2` (major, 70, worker.go:88) and `XB1` (minor, 85, worker.go:89) describe the same missing reset.
  Two models: they become one finding with severity major, confidence `min(99, 85 + 10) = 95`,
  sources `XB1, O2`.
- `XB1` (major, 70, worker.go:88) and `XA3` (major, 80, worker.go:88) describe the same missing
  reset. One model: they become one finding with confidence `80`, no boost, sources `XB1, XA3`.
