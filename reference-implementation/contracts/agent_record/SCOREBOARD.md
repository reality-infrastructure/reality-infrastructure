# AGENT-RECORD SCOREBOARD — gates + pasted evidence (Day 1: PAPER)

Evidence pasted verbatim, never summarized. Run on 2026-10-22 (local) from
`C:\Users\newce\Reality-Infrastructure\reference-implementation`, branch `contract/agent-record`.

## Commit ordering (the proof)

```
6c5b1cf AGENT-RECORD-P0: closed contract + frozen prereg + pinned PAPER input (the operator's own GDEX preview beside its paper fill at the public mid) + capture tool
```
The adapter, runner and gates land in the strictly later `AGENT-RECORD-P1:` commit.

## Pinned inputs (LF bytes · sha256)

```
2352 9565b3826c344df4a732f869af95450bcb0d29adfe5ea9f02461e6b92065fa6f MANIFEST_PAPER_2026-10-23_pv_f1998cef7df0489e.json
2078 564d0781708f448fff1c53a60a71791162d3aeefae6a982c84666941cbfc3674 capture_PAPER_2026-10-23_pv_f1998cef7df0489e.json
1330 f4f776912c431a24aa6c0b5287a69117e694ad78497531d1e87139196a36e96d gdex_preview_pv_f1998cef7df0489e.json
25277 d5eda47cc6e9dacb32ddeb1b69144729fbee695cc7d2eaae208707032e6062f5 hl_allMids_1792715169653.json
```

## Gate 1 + 3 + 4 — `pytest tests/test_agent_record_gates.py -q`

```
................                                                         [100%]
16 passed in 0.33s
```

## Gate 2 — engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (pre-existing 728 + 16 new, 0 modified):

```
........................................................................ [ 96%]
........................                                                 [100%]
744 passed in 33.15s
```

## Runner, end to end — `python -m rights_events.agent_record --out rights_events/fixtures/agent_record/run_PAPER_2026-10-23_pv_f1998cef7df0489e.ri`

```
======================================================================
AGENT-RECORD EVIDENCE RUN -- END TO END
PAPER capture: capture_PAPER_2026-10-23_pv_f1998cef7df0489e.json
The operator's own intent (GDEX preview, nothing submitted) beside
the outcome it produced; see the MANIFEST beside the capture.
No belief is folded. No trade is executed.
======================================================================

Subject: agent:0x9f976123e7c48952be487664b8130aad144b7f23
Events submitted through the engine (EP-typed, signed, logged):
  [0] agent_record:fill:paper:pv_f1998cef7df0489e:open
      chain_assertion, self_asserted, observed 2026-10-23, claimant paper-simulator
  [1] agent_record:intent:pv_f1998cef7df0489e
      chain_assertion, self_asserted, observed 2026-10-23, claimant gdex-preview

Event log root: 14ffd9c75c78491c1e175391c25284ad29e8d2d13fa17f58ca0e769883b47c9c
Run file:       ... (3496 bytes)

Checks:
  PASS  C1 adapter produced 2 events: 1 intent, 1 fill, 0 dispute (tolerance 50 bps)
  PASS  C2 all 2 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged

AGENT-RECORD RUN: OK
```

The committed run file (the operator's first two signed rows):

```
3496 598761ff5f99fea49ddcee34721a8c35711b7896deea752cabd784ecb6141699 run_PAPER_2026-10-23_pv_f1998cef7df0489e.ri
```

## Stranger's check — `python -m rights_events.agent_record --verify --run <run file>`

```
VERIFY ...: reloaded 2 events, all signatures re-verified, all inclusion proofs verified; event-log root 14ffd9c75c78491c1e175391c25284ad29e8d2d13fa17f58ca0e769883b47c9c
RESULT: OK
```

## Known answer (PREREG §5)

Quote 81169 · paper fill 81141.5 · deviation 3.387992952974657812711749560 bps ≤ 50 →
two events, zero disputes (as committed). Tolerance lowered to 1 bps in memory → one
`dispute`, mechanism `quote-vs-fill-deviation`, prior refs = (intent, fill) (as committed).

## A1 (Day 2 machinery, built night one 2026-10-22) — the paper CLOSE leg

Commit ordering: `c81312c AGENT-RECORD-A1` (the amendment) strictly before this
`AGENT-RECORD-P2` commit (adapter R6-R9, runner over both legs in one log, capture tool
`--close`, 10 new gates on in-memory derived close documents). The real close capture is
taken on 2026-10-23 and pinned in A1.1 before its own gate.

Gates (16 Day-1 + 10 A1):

```
..........................                                               [100%]
26 passed in 0.51s
```

Full suite (754 = 728 pre-existing + 26 new, 0 modified):

```
..................................                                       [100%]
754 passed in 26.26s
```

Default run (open leg only, nothing pinned for the close yet) reproduces the Day-1 root
unchanged: `14ffd9c75c78491c1e175391c25284ad29e8d2d13fa17f58ca0e769883b47c9c`.

Smoke test of `--close` against live HyperLiquid data in a TEMP directory (deleted
after; NOT pinned, NOT the Day-2 capture):

```
PAPER capture (open leg): capture_PAPER_2026-10-23_pv_f1998cef7df0489e.json
PAPER capture (close leg): capture_PAPER_2026-10-23_pv_f1998cef7df0489e_close.json
Realized paper PnL (pv_f1998cef7df0489e): 0.032060 USD, GAIN (open 81141.5, close 81370.5, size 0.00014, fees 0)
  PASS  C1 adapter produced 5 events: 2 intent, 2 fill, 1 realized, 0 dispute
  PASS  C2 all 5 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log
AGENT-RECORD RUN: OK
RESULT: OK
```

Morning of 2026-10-23, the whole of Day 2 is:

```
python rights_events/fixtures/agent_record/capture_from_gdex_preview.py --close --open-capture rights_events/fixtures/agent_record/capture_PAPER_2026-10-23_pv_f1998cef7df0489e.json
```
then A1.1 (pin the close capture + payloads, the real known answer), the gate on it, the
Day-2 run file, one commit, push.

## A1.1 + P3 (Day 2, 2026-10-23) — the paper CLOSE leg, taken and settled

Run on 2026-10-23 (local) from the same directory and branch.

### Commit ordering (the proof)

```
cd642cc AGENT-RECORD-A1.1: pin the real paper CLOSE capture (Day 2, 2026-10-23) before its gate — ...
```
The gates on the real close capture and the Day-2 run file land in the strictly later
`AGENT-RECORD-P3:` commit.

### Pinned inputs (LF bytes · sha256)

```
2182  6096d82739f2b086b180145998e6c784ada37978ef8074a6a9fba57c6c094ab0  capture_PAPER_2026-10-23_pv_f1998cef7df0489e_close.json
2334  ed25860f57c8fbbe826b9481ef75587618388207fc81818beee1a8f2109bd014  MANIFEST_PAPER_2026-10-23_pv_f1998cef7df0489e_close.json
72071 76bfa09e9a2f826ac26c84b5594d78b036c73f668e7776af8e96e8f3710d3a3b  hl_metaAndAssetCtxs_1792756277107.json
25329 b9a3dc803583f67838b66c13cf837859cce0604936e79724da5b00c90c00f83d  hl_allMids_1792756277922.json
```

### Gates — `pytest tests/test_agent_record_gates.py -q` (16 Day-1 + 10 A1 + 9 A1.1)

```
...................................                                      [100%]
35 passed in 0.62s
```

### Engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (763 = 728 pre-existing + 35 new, 0 modified):

```
........................................................................ [ 94%]
...........................................                              [100%]
763 passed in 38.67s
```

### Runner, end to end — `python -m rights_events.agent_record --out rights_events/fixtures/agent_record/run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri`

```
======================================================================
AGENT-RECORD EVIDENCE RUN -- END TO END
PAPER capture (open leg): capture_PAPER_2026-10-23_pv_f1998cef7df0489e.json
PAPER capture (close leg): capture_PAPER_2026-10-23_pv_f1998cef7df0489e_close.json
The operator's own intent beside the outcome it produced; see the
MANIFEST beside each capture. No belief is folded. No trade is executed.
======================================================================

Subject: agent:0x9f976123e7c48952be487664b8130aad144b7f23
Events submitted through the engine (EP-typed, signed, logged):
  [0] agent_record:fill:paper:pv_f1998cef7df0489e:close:fill
      chain_assertion, self_asserted, observed 2026-10-23, claimant paper-simulator
  [1] agent_record:fill:paper:pv_f1998cef7df0489e:open
      chain_assertion, self_asserted, observed 2026-10-23, claimant paper-simulator
  [2] agent_record:intent:paper:pv_f1998cef7df0489e:close
      chain_assertion, self_asserted, observed 2026-10-23, claimant paper-agent
  [3] agent_record:intent:pv_f1998cef7df0489e
      chain_assertion, self_asserted, observed 2026-10-23, claimant gdex-preview
  [4] agent_record:realized:pv_f1998cef7df0489e
      chain_assertion, third_party_attested, observed 2026-10-23, claimant paper-pnl-check

Realized paper PnL (pv_f1998cef7df0489e): 0.087640 USD, GAIN (open 81141.5, close 81767.5, size 0.00014, fees 0)

Event log root: 2b5a846b714d578da06f71d3dc1e9e29c6d92e1358e0c76cbabf5f6f32adfc38
Run file:       rights_events/fixtures/agent_record/run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri (8479 bytes)

Checks:
  PASS  C1 adapter produced 5 events: 2 intent, 2 fill, 1 realized, 0 dispute
  PASS  C2 all 5 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log

AGENT-RECORD RUN: OK
```

The committed Day-2 run file (the operator's first settled pair: five signed rows):

```
8479 8abb84a25d0809ae6bd56b383c41e2ae9e9951c25a3be697ac88e8f53a4dd13d run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri
```

The Day-1 run file is untouched (sha256 598761ff…1699, root 14ffd9c7…; gated).

### Stranger's check — `python -m rights_events.agent_record --verify --run <Day-2 run file>`

```
VERIFY rights_events/fixtures/agent_record/run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri: reloaded 5 events, all signatures re-verified, all inclusion proofs verified; event-log root 2b5a846b714d578da06f71d3dc1e9e29c6d92e1358e0c76cbabf5f6f32adfc38
RESULT: OK
```

### Known answer (PREREG A1.1)

Close quote 81765.0 · close paper fill 81767.5 · deviation 0.3057542958478566623861065248
bps ≤ 50 → no dispute (as committed). Realized = (81767.5 − 81141.5) × 0.00014 − 0 =
0.087640 USD, GAIN (as committed). Five events, zero disputes (as committed).

## A2 + P4 (Day 3, 2026-10-24) — LIVE mode machinery, before any live capture exists

Run on 2026-10-24 (local) from the same directory and branch. The account is still
unfunded (HyperLiquid `clearinghouseState` for the actor: `null`). Nothing LIVE is pinned
in this commit; that is A2.1 / A2.2, each on the day its capture is taken.

### Commit ordering (the proof)

```
8fbba13 AGENT-RECORD-A2: prereg amendment for Day 3 (LIVE mode ...)       <- rules first
<this>  AGENT-RECORD-P4: the LIVE machinery + 39 gates on derived documents  <- code after
```

### What P4 adds (PREREG A2 R10-R19, S11-S17)

- `rights_events/adapters/agent_record.py`: mode `LIVE`; the live fill typed
  `cryptographically_signed`, claimant `hyperliquid-l1`, rejected without an L1 tx hash
  (S11), with a non-USDC fee (S13), with a `dir` inconsistent with the intent's kind and
  side, a time outside the declared window, or a size other than the intent's (S12); the
  PAPER shadow fill (`self_asserted`, mode PAPER on the event); the sim-to-real gap as one
  `third_party_attested` number with a cost sign (R14); stale-shadow, per-fill deviation
  and venue-PnL-reconciliation disputes (R15, R16, R18); the live CLOSE leg with realized
  live PnL net of both chain fees (R17). The PAPER path is refactored through shared
  helpers and produces byte-identical run files (the Day-2 byte-identity gate still passes).
- `rights_events/agent_record.py` (runner): refuses a PAPER/LIVE mix in one run (R19);
  prints the gap and the live realized PnL; C1 counts fills, gaps and signed events per mode.
- `capture_from_gdex_preview.py --live`: reads the preview the operator saved, POLLS
  `POST https://api.hyperliquid.xyz/info {"type":"userFillsByTime","user":<actor>,
  "startTime":<created_ms>}` until the rows that ARE the intent's fill appear
  (`select_fill_rows`, pure: coin, chain `dir`, window, one `oid`, sizes summing exactly),
  then at once takes `allMids` as the shadow, pins both payloads verbatim, and writes
  `capture_LIVE_<date>_<previewId>.json` + MANIFEST. With `--open-capture` on a
  `perp_close` preview it writes the `_close` capture. It never submits (S14; gated by
  source inspection).
- `tests/test_agent_record_live_gates.py`: 39 gates on in-memory derived documents — the
  A2 known answers (gap exactly +1 / −1 bps in all four buy/sell cases), only the live fill
  signed, stale shadow disputes but keeps the gap, deviation per fill, every S11-S13/S16
  rejection, the close leg (realized 0.006 GAIN on 0.014 gross − 0.008 fees; venue recon
  dispute when the venue disagrees; the venue's number recorded, never substituted), nine
  events in one log with refs resolving and byte-identical run files, PAPER/LIVE mix
  refused, default run still PAPER-only, `select_fill_rows` on partial fills / noise / two
  orders / oversize, and no submit path in the tool's source.

### Gates — `pytest tests/test_agent_record_live_gates.py tests/test_agent_record_gates.py -q`

```
........................................................................ [ 97%]
..                                                                       [100%]
74 passed in 0.51s
```

### Engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (802 = 763 pre-existing + 39 new, 0 modified):

```
........................................................................ [ 98%]
..........                                                               [100%]
802 passed in 30.36s
```

### Smoke test of `--live`, in TEMP only (nothing pinned, fixtures dir untouched)

A copy of the tool in a scratch folder, fed the pinned Day-1 preview, a SYNTHETIC
`userFillsByTime` payload (two partial fills of one order, 0.00010 + 0.00004, plus noise
rows in another coin and outside the window) and the pinned Day-1 `allMids` payload as the
shadow; then a synthetic `perp_close` preview and one `Close Long` row for the close leg:

```
open live_fill: 81150.57142857142857142857143 (size-weighted), fee 0.004075 (fee + builderFee), 2 rows, 2 tx hashes | shadow 81141.5
gap: 1.117976445028570020097167294 bps, lag 1197 ms
runner: 11 events: 2 intent, 4 fill, 1 realized, 2 dispute, 2 gap, 2 cryptographically_signed
        (disputes = the synthetic close shadow's deviation and a venue-PnL reconciliation
         on the invented closedPnl - both expected on invented numbers)
C1-C4 PASS; --verify: reloaded 11 events, all signatures re-verified, all inclusion proofs verified
fixtures dir untouched: True
```

Two honest notes from the smoke test. A partial-fill set yields a size-weighted mean price
at Decimal's 28-digit context, so the realized figure carries that precision; a single fill
(the expected case at this size) is exact. The venue reconciliation tolerance defaults to
0.000001 USD; if HyperLiquid's `closedPnl` rounds its entry price, a `venue-pnl-
reconciliation` dispute will be recorded beside the computed figure — recorded, not hidden.

### Day 3, the operator's hand (in this order; no step below is code in this repo)

```
# 1. fund the managed wallet and deposit to the perp account (operator's own GDEX account);
#    read-only check that it landed:
curl -s -X POST https://api.hyperliquid.xyz/info -H "Content-Type: application/json" -d "{\"type\":\"clearinghouseState\",\"user\":\"0x9f976123e7c48952be487664b8130aad144b7f23\"}"

# 2. preview the open (gdex_preview_trade: perp_open BTC long 0.00014, 1x cross) and save the
#    response VERBATIM as rights_events/fixtures/agent_record/gdex_preview_<previewId>.json

# 3. start the capture tool polling BEFORE submitting, so the shadow lands at the fill instant:
python rights_events/fixtures/agent_record/capture_from_gdex_preview.py --live --preview-json rights_events/fixtures/agent_record/gdex_preview_<previewId>.json --actor-id 0x9f976123e7c48952be487664b8130aad144b7f23 --control-wallet 0xa62993eb48ddcf74e2ac5cbeede580be0c915b92 --poll-seconds 120

# 4. submit the preview through the operator's own GDEX account inside its 60-second expiry
#    -> the tool writes capture_LIVE_<date>_<previewId>.json, its MANIFEST,
#       hl_userFillsByTime_<ms>.json and hl_allMids_<ms>.json  -> A2.1 pins them (one commit)

# 5. the close: preview perp_close BTC 0.00014, save verbatim, then
python rights_events/fixtures/agent_record/capture_from_gdex_preview.py --live --preview-json rights_events/fixtures/agent_record/gdex_preview_<closePreviewId>.json --actor-id 0x9f976123e7c48952be487664b8130aad144b7f23 --control-wallet 0xa62993eb48ddcf74e2ac5cbeede580be0c915b92 --open-capture rights_events/fixtures/agent_record/capture_LIVE_<date>_<previewId>.json
#    submit the close by hand inside its expiry -> capture_LIVE_<date>_<previewId>_close.json -> A2.2 pins

# 6. the Day-3 run, beside the untouched PAPER run files:
python -m rights_events.agent_record --capture rights_events/fixtures/agent_record/capture_LIVE_<date>_<previewId>.json --capture rights_events/fixtures/agent_record/capture_LIVE_<date>_<previewId>_close.json --out rights_events/fixtures/agent_record/run_LIVE_<date>_<previewId>.ri
```

Then P5: the gates on the real captures and the run file, this SCOREBOARD's evidence, the
DONE report, push.

## A2.1 + A2.2 + A2.3 + P5 (Day 3, 2026-10-24) — the first settled LIVE pair

Run on 2026-10-24 (local) from the same directory and branch.

### Commit ordering (the proof)

```
8fbba13 AGENT-RECORD-A2    rules for LIVE mode                     (before any LIVE code; account unfunded)
14cb736 AGENT-RECORD-P4    the LIVE machinery + 39 derived gates    (before any LIVE capture existed)
144b78a AGENT-RECORD-A2.1  the real LIVE OPEN capture pinned        (before its gate; position open)
07882b9 AGENT-RECORD-A2.2  the close preview's own shape, measured  (before the close; probe pinned)
0da24d8 AGENT-RECORD-P4.1  the close-shape code + 7 derived gates   (after A2.2, before the close)
56c6195 AGENT-RECORD-A2.3  the real LIVE CLOSE capture pinned       (before its gate; position flat)
<this>  AGENT-RECORD-P5    gates on the real captures + the Day-3 run file + this evidence + DONE
```

### The operator's hand, in order (nothing below is code in this repo)

1. 25.28 USDC (native Arbitrum USDC, 0xaf88…5831) sent to the managed wallet 0x9f97…b7f23.
2. `perp_deposit 20` rejected by the backend: `insufficient funds for gas * price + value …
   have 0 want 5258925000000` — nothing moved. 0.001 ETH sent (0.000514 arrived).
3. `perp_deposit 20` → Arbitrum tx `0x7550079d4dd563a290fcb935e181650d0a7558f085e37c456dc98294d62d19c9`,
   landed as perp account value 20.00 about nine minutes later.
4. `gdex_preview_trade {perp_open, BTC, long, market, leverage 1, notionalUsd 11.5}` →
   `pv_e1849abce514440c`, size 0.00014, quote 80776. Capture tool started polling. On the
   operator's explicit term-bounded "go": `gdex_execute_trade {previewId, userApproved:
   true}` → `op_aaf20be973d74bd2` filled, entry 80778.0.
5. `gdex_preview_trade {perp_close, BTC, size 0.00014}` → `VALIDATION_ERROR No open BTC
   position found` (with `size`); without `size` → the close preview, a different shape
   (A2.2 probe `pv_b3918dbcef0b40d7`, pinned, never executed). STOP → A2.2 → P4.1.
6. The close could not be submitted by `gdex_execute_trade`: its close path loads
   `@gdexsdk/hyper-liquid-trader` (installed at 1.1.1 on the operator's "install"), whose
   dependencies require Node ≥ 20.19.0 against Node 20.18.0 here (`ERR_REQUIRE_ESM`).
   `place_perp_order` market with `price "0"` hits the same module; with an explicit price
   it reached GDEX and was rejected: `Min order size value is 11$`. Three close previews
   expired unexecuted meanwhile (`pv_a92f…`, `pv_11bb…`, `pv_3351…`; files removed).
7. Fresh close preview `pv_286c449157434b1e` (markPx 80758), saved verbatim; capture tool
   started; `place_perp_order {BTC, isLong false, isMarket false, price "80690", size
   "0.00014", reduceOnly true}` inside the preview's window → filled as a taker at 80758.0
   (the preview's own markPx), position flat. Recorded in A2.3 in full.

### Pinned inputs (LF bytes · sha256), all under `rights_events/fixtures/agent_record/`

```
3097  2e9538c0629b751c847726058421439ab8202c3e5f203157c08aad508e8f7e5c  capture_LIVE_2026-10-24_pv_e1849abce514440c.json
3672  33d7d39e7019e7017cb1828acac8bc3e5dfcf94f5f81d6caf10acf38cf804483  MANIFEST_LIVE_2026-10-24_pv_e1849abce514440c.json
1340  0a56d9994c8e637f1d3783d1ca646f8166d7acad99774e30fa150826fd6cfaf5  gdex_preview_pv_e1849abce514440c.json
342   d90c24212a18c29af61b35ce8d2e22b940a92f504a529426dcd213859bc6747f  hl_userFillsByTime_1792823307404.json
25166 b800493b2b5af0efcc93cc7c78fae48767c5f07be90386c43f0c81e358eefe51  hl_allMids_1792823307660.json
899   29617e0f66720a93dda929d3588981bd338f2b08375ab74eb0f9be07ac3a0e1c  gdex_preview_pv_b3918dbcef0b40d7_probe.json
3669  9404f0502910828260b2a64af1e091fe0e3cf509720b6b2693821e8f30d80850  capture_LIVE_2026-10-24_pv_e1849abce514440c_close.json
4435  ff00fac48c3c1aa209f26baf1d7ddb686d816077500a9d2998b3aa87476924eb  MANIFEST_LIVE_2026-10-24_pv_e1849abce514440c_close.json
899   c586a311f7e0156b57dd0254d04ae682d3eacce6f8de38b7ab28ef6fcdca24e1  gdex_preview_pv_286c449157434b1e.json
352   a2f3595419831f4fa8a5c81f1192efd8ecd6513dcbdbb78cf5cc882eb17f1d40  hl_userFillsByTime_1792824335531.json
25149 137e4c5a912fdce869c4f199914306efc86c9f5093cbb90a056f06610b3e5be6  hl_allMids_1792824335729.json
```

### Gates — `pytest tests/test_agent_record_day3_gates.py tests/test_agent_record_live_gates.py tests/test_agent_record_gates.py -q` (35 Days 1-2 + 46 A2/A2.2 derived + 20 Day 3 real)

```
........................................................................ [ 71%]
.............................                                            [100%]
101 passed in 0.91s
```

### Engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (829 = 763 pre-existing + 66 new since Day 2, 0 modified):

```
.....................................                                    [100%]
829 passed in 35.31s
```

### Runner, end to end — `python -m rights_events.agent_record --capture <open> --capture <close> --out rights_events/fixtures/agent_record/run_LIVE_2026-10-24_pv_e1849abce514440c.ri`

```
Subject: agent:0x9f976123e7c48952be487664b8130aad144b7f23
  [0] agent_record:fill:live:pv_e1849abce514440c:close      chain_assertion, cryptographically_signed, claimant hyperliquid-l1
  [1] agent_record:fill:live:pv_e1849abce514440c:open       chain_assertion, cryptographically_signed, claimant hyperliquid-l1
  [2] agent_record:fill:paper:pv_e1849abce514440c:close:shadow  chain_assertion, self_asserted, claimant paper-simulator
  [3] agent_record:fill:paper:pv_e1849abce514440c:open:shadow   chain_assertion, self_asserted, claimant paper-simulator
  [4] agent_record:gap:pv_286c449157434b1e:close            chain_assertion, third_party_attested, claimant sim-to-real-check
  [5] agent_record:gap:pv_e1849abce514440c:open             chain_assertion, third_party_attested, claimant sim-to-real-check
  [6] agent_record:intent:pv_286c449157434b1e               chain_assertion, self_asserted, claimant gdex-preview
  [7] agent_record:intent:pv_e1849abce514440c               chain_assertion, self_asserted, claimant gdex-preview
  [8] agent_record:realized:live:pv_e1849abce514440c        chain_assertion, third_party_attested, claimant live-pnl-check

Sim-to-real gap (pv_e1849abce514440c, open leg): 0.06189842468509176441459564854 bps (live 80778.0 vs paper 80777.5, cost sign +1, shadow lag 2056 ms, live fee 0.016193 USD)
Sim-to-real gap (pv_e1849abce514440c, close leg): 0.06191298748738522879944525963 bps (live 80758.0 vs paper 80758.5, cost sign -1, shadow lag 938 ms, live fee 0.016190 USD)
Realized live PnL (pv_e1849abce514440c): -0.035183 USD, LOSS (open 80778.0, close 80758.0, size 0.00014, fees 0.032383, venue closedPnl -0.0028)

Event log root: 8777b0a1e37df424f804943eb6c2e37b6c9853d8e241e1daefd8b772a754ee95
Run file:       rights_events/fixtures/agent_record/run_LIVE_2026-10-24_pv_e1849abce514440c.ri (16678 bytes)

Checks:
  PASS  C1 adapter produced 9 events: 2 intent, 4 fill, 1 realized, 0 dispute, 2 gap, 2 cryptographically_signed
  PASS  C2 all 9 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log

AGENT-RECORD RUN: OK
```

The committed Day-3 run file (the operator's first settled LIVE pair: nine signed rows):

```
16678 126afbe5a4bb5116162919c6cd47cedcaa41d55805475ceb1b4167de13c9559a run_LIVE_2026-10-24_pv_e1849abce514440c.ri
```

The PAPER run files are untouched and gated (Day 1 root 14ffd9c7…, Day 2 root 2b5a846b…).

### Stranger's check — `python -m rights_events.agent_record --verify --run <Day-3 run file>`

```
VERIFY rights_events/fixtures/agent_record/run_LIVE_2026-10-24_pv_e1849abce514440c.ri: reloaded 9 events, all signatures re-verified, all inclusion proofs verified; event-log root 8777b0a1e37df424f804943eb6c2e37b6c9853d8e241e1daefd8b772a754ee95
RESULT: OK
```

Anyone can also check the two fills against the chain:
`https://app.hyperliquid.xyz/explorer/tx/0x8402a8c353e460c7857c04473db27f02010b00a8eee77f9927cb541612e83ab2` (open) and
`https://app.hyperliquid.xyz/explorer/tx/0x906ccd1d991bb21c91e604473de9e402041d0003341ed0ee34357870581f8c07` (close).

### Known answers (PREREG A2.1 / A2.3), as committed

Open: quote 80776 · live 80778.0 · shadow 80777.5 · gap +0.0619 bps · lag 2056 ms · fee 0.016193 · no dispute.
Close: quote 80758 · live 80758.0 · shadow 80758.5 · gap +0.0619 bps · lag 938 ms · fee 0.016190 · no dispute.
Realized −0.035183 USD LOSS = price −0.0028 (the chain's closedPnl, exactly) − fees 0.032383. Nine events, two signed, zero disputes.

### The sim-to-real number, published

| | paper said | live did | gap |
|---|---|---|---|
| open price | 80777.5 | 80778.0 | +0.0619 bps |
| close price | 80758.5 | 80758.0 | +0.0619 bps |
| fees, round trip | 0 | 0.032383 USD | 28.6 bps of notional |
| realized | −0.0028 USD | −0.035183 USD | the fee |

On a market order of this size at the mid, paper and live agree on price to six hundredths
of a basis point. The whole sim-to-real gap is the fee, and a third of the fee is GDEX's
builder code (0.005654 + 0.005653 USDC) — the mechanism the north star's rule 4 depends
on, now observed on the operator's own rows.

### Carried to Day 4 (environment, not rules)

- Node ≥ 20.19.0 on this machine, so the GDEX MCP server's trader paths (close by
  preview, trade history, mark price) load; the server itself should move to 5.1.0.
- The 11 USD backend floor on market closes at this size: either size the next position
  so a market close clears it, or keep the marketable reduce-only limit as the close path
  and say so in the prereg before the next trade.

## A3 + P6 + A3.1 + P7 (Day 4, 2026-10-25) — the honest week-board mirror

Run on 2026-10-25 (local) from the same directory and branch. Preflight before anything:
head `727e29f` = origin, frozen-path diff empty, `829 passed`.

### Commit ordering (the proof)

```
dc79102 AGENT-RECORD-A3    rules for the mirror (R20-R25, S18-S22, known answer predicted)  (before any mirror code)
382393a AGENT-RECORD-P6    adapter + runner + renderer + capture tool + 18 derived gates        (before any board payload existed)
59c8ae4 AGENT-RECORD-A3.1  the real board payload pinned (30 rows, actor on no board)          (before its gate)
<this>  AGENT-RECORD-P7    gates on the real capture + the board run + the mirror files + this evidence + DONE
```

### The daily list, applied (doc "Week one" tab, "Every day, in order", added today)

1 preflight green · 2 prereg first (A3 before P6; A3.1 before P7) · 3 the settled pair is
pre-registered next (A4) and taken on the operator's go, not by this code · 4 the real
payload pinned before its gate · 5 run + `--verify` below · 6 the Day-3 gaps carried into
the verified row unchanged · 7 size unchanged (one unit) · 8 this evidence + DONE + push ·
9 Standing row after the push · 10 nothing missed yet today; the Node upgrade is recorded
as deferred, not as a miss.

### Pinned inputs (LF bytes · sha256), all under `rights_events/fixtures/agent_record/`

```
55608 4caa7ef634ebe3bb23767f5062a4cfc57d5f1ed501e0a34552f2ce3940b19316 gdex_hl_top_traders_by_pnl_2026-10-25.json
9080  3c79b46c7b300c63b6aa14e00c5d07d4c355618f7224fdf92543d2c7b9417504 capture_BOARD_2026-10-25.json
1686  e158701124bfef1e7dd6b9a4c51bf2a853a10e33a6e03fa0b2d793ff3979d3b9 MANIFEST_BOARD_2026-10-25.json
```

### Gates — `pytest tests/test_agent_record_day4_gates.py tests/test_agent_board_gates.py -q` (18 derived + 14 real)

```
................................                                         [100%]
32 passed in 0.53s
```

All agent-record gates (Days 1-4): `133 passed in 0.75s`.

### Engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (861 = 829 pre-existing + 32 new, 0 modified):

```
.....................................................................    [100%]
861 passed in 21.91s
```

### Runner, end to end — `python -m rights_events.agent_board --out rights_events/fixtures/agent_record/run_BOARD_2026-10-25.ri --mirror-out rights_events/fixtures/agent_record/board_2026-10-25`

```
Subject: agent:0x9f976123e7c48952be487664b8130aad144b7f23
  [0] agent_record:board:week:1792906235038   chain_assertion, self_asserted, observed 2026-10-25, claimant gdex-leaderboard
  [1] agent_record:mirror:2026-10-25          chain_assertion, third_party_attested, observed 2026-10-25, claimant record-mirror-check

Venue board: 30 rows, window week, payload sha256 4caa7ef634ebe3bb23767f5062a4cfc57d5f1ed501e0a34552f2ce3940b19316, actor on board: False
Verified row: 3 run files, 2 chain hashes, settled pairs {'PAPER': 1, 'LIVE': 1}, realized PAPER 0.08764 USD, realized LIVE -0.035183 USD (fees 0.032383), gaps ['0.06189842468509176441459564854', '0.06191298748738522879944525963'] bps

Event log root: 6190df8f34f3066b6c52a9e088f6c6957e0d81e810bc1bdf91883267f66e72d3
Run file:       rights_events/fixtures/agent_record/run_BOARD_2026-10-25.ri (18095 bytes)
Mirror:         rights_events\fixtures\agent_record\board_2026-10-25.json (17265 bytes)
Mirror:         rights_events\fixtures\agent_record\board_2026-10-25.md (6487 bytes)
Mirror:         rights_events\fixtures\agent_record\board_2026-10-25.html (16973 bytes)

Checks:
  PASS  C1 adapter produced 2 events: 1 board (self_asserted), 1 verified row (third_party_attested), 0 dispute, 0 cryptographically_signed
  PASS  C2 all 2 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log
  PASS  C5 verified row traces: every number is a claim value of a reloaded run-file event
  PASS  C6 venue rows carry the pinned payload's strings unchanged

AGENT-RECORD BOARD RUN: OK
```

(`0.08764` is the canonical form of the Day-2 figure `0.087640`; Decimal-equal, and the
Day-4 gate compares them as Decimals.)

The committed Day-4 run file and mirror files (bytes · sha256):

```
18095 3d4f13d611d0383bdd6af71a4285e5aa4a6d1cb2a77b968f5ac5eb9c09b8d1ab run_BOARD_2026-10-25.ri
17265 79240201ac3acfdf883a0d32abb94fc55751e0a4891d1ac21de9f201d563bce9 board_2026-10-25.json
6487  677371aa2d124cbda4d482c08df5395feb7bb4a5d7e87e160049cd0c193d8211 board_2026-10-25.md
16973 d16b07c86db96ad32e195e869f30a4ed39fbc5f9900e64702db06d6824d5772b board_2026-10-25.html
```

The PAPER and LIVE run files are untouched and gated (roots 14ffd9c7…, 2b5a846b…,
8777b0a1…).

### Stranger's check — `python -m rights_events.agent_board --verify --run rights_events/fixtures/agent_record/run_BOARD_2026-10-25.ri`

```
VERIFY rights_events/fixtures/agent_record/run_BOARD_2026-10-25.ri: reloaded 2 events, all signatures re-verified, all inclusion proofs verified; event-log root 6190df8f34f3066b6c52a9e088f6c6957e0d81e810bc1bdf91883267f66e72d3
RESULT: OK
```

### Known answers (PREREG A3 / A3.1), as committed

Board: 30 rows · actor on board false · listing [] · payload sha 4caa7ef6…9316 (as
predicted in A3; S22 not triggered). Verified row: 3 run files, roots 14ffd9c7… /
2b5a846b… / 8777b0a1…, 2 hashes (0x8402a8c3…3ab2, 0x906ccd1d…8c07), settled pairs PAPER 1
/ LIVE 1, realized PAPER +0.087640, realized LIVE −0.035183, LIVE fees 0.032383, gaps
+0.0619 / +0.0619 bps, never summed across modes. Two events, zero disputes, zero
`cryptographically_signed` (R25). Trace gate (S20): every number in the verified row is a
claim value of a reloaded run-file event.

### The mirror, published

`board_2026-10-25.html` is published as a private page:
https://claude.ai/artifact/Tb9EiDkMyvWrGgBbtFnFVu (the same bytes as the committed file;
the page renders from the repo's file, nothing else). Thirty rows read `self-reported`;
one row reads `verified`, and it is the row with the smallest numbers and a loss. That is
the point: the row is there because a stranger can check it, not because of its sign.

### Carried forward (environment, not rules)

- Node ≥ 20.19 on this machine remains deferred: not the binding constraint while the
  reduce-only limit close path works (A3 decision). Revisit when it binds.
- Rung 2 (nightly board mirror, 2026-11-04): the same tool and runner, run nightly, each
  night's payload its own pinned capture and its own board run.
- Rung 3 (2026-11-18): the venue's thirty rows checked against `userFillsByTime`, each
  with a status that can move from `self_reported` to `verified` or to a dispute.


## A4 + A5 + P8a + A4.1 + P8b + A4.2 + P8c + A5.1 + P8d (Day 4, 2026-10-25) — the settled LIVE pair under a watched stop, with the paper stop forks on the same tape

Run on 2026-10-25 (local) from the same directory and branch, after the P7 push.
Preflight before the pair: head `dda4892` = origin, frozen-path diff empty, `861 passed`.

### Commit ordering (the proof)

```
2578914 AGENT-RECORD-A4    the close path pre-registered (R26 marketable reduce-only limit), S23-S26   (before any Day-4 LIVE capture)
412aa88 AGENT-RECORD-A5    the watched stop (30 bps live control) + paper forks on one tape, R27-R31    (before the watcher tool, before the pair)
7d56010 AGENT-RECORD-P8a   the watcher (reads allMids only; marks forks; pins payloads)                 (before the pair)
5d76416 AGENT-RECORD-A4.1  the real LIVE OPEN capture pinned                                            (before its gate)
fc59cec AGENT-RECORD-P8b   fork adapter + runner route + 8 derived gates; one Day-3 gate widened        (before the fork capture completed)
c946cb3 AGENT-RECORD-A4.2  the real LIVE CLOSE capture pinned (the control fired; R26 close)            (before its gate)
ddd1204 AGENT-RECORD-P8c   18 gates on the real pair                                                    (after A4.1 / A4.2)
c21c415 AGENT-RECORD-A5.1  the real fork capture + tape + payloads pinned                               (before its gate)
<this>  AGENT-RECORD-P8d   14 gates on the real forks + the fifteen-event run file + this evidence + DONE
```

### The daily list, applied

1 preflight green · 2 prereg first (A4, A5 before anything was taken; A4.1 / A4.2 / A5.1
each before its gate) · 3 ONE settled pair, taken on the operator's explicit term-bounded
go ("go", covering open, stop close, gate close) · 4 every capture pinned before its gate ·
5 run + `--verify` below · 6 the gaps: +0.6831 bps open, +0.0624 bps close · 7 size
unchanged (one unit, 0.00014 BTC at 1x) · 8 this evidence + DONE + push · 9 Standing row
after the push · 10 the miss recorded (below: the refused close preview and the 144 s).

### The operator's own hand (what was submitted, in order)

```
gdex_preview_trade  {kind: perp_open,  coin: BTC, side: long, orderType: market, leverage: 1, notionalUsd: "11.5"}  -> pv_aca51be96df9478c (quote 80534)
gdex_execute_trade  {previewId: pv_aca51be96df9478c, userApproved: true}                                          -> op_021607a50d744e4e accepted; chain fill 80522.0
   ... watcher on the tape; 10 bps fork at 80440.5, 20 bps at 80354.5 ...
   ... live control crossed 30 bps at ms 1792919581626, mid 80260.5 (32.48 bps) ...
gdex_preview_trade  {kind: perp_close, coin: BTC}                        -> REFUSED: "No open BTC position found for 0x9f97...b7f23" (the chain showed it open)
gdex_positions / HL clearinghouseState                                   -> BTC szi 0.00014 entry 80522.0, no open orders (read-only)
gdex_preview_trade  {kind: perp_close, coin: BTC}                        -> pv_3e5df69d73074fd2 (markPx 80160, created 1792919676572, expires 1792919736572)
place_perp_order    {coin: BTC, isLong: false, isMarket: false, reduceOnly: true, size: "0.00014", price: "80070"}  -> isSuccess; chain fill 80110.0 at 1792919725716
```

P = floor(80160 × 0.999 / 10) × 10 = 80070, as R26 declares. One order, one attempt (S25
not reached). The two earlier open previews (`pv_c5f97c90d642402f`, `pv_45f7f1dfe17e4747`)
expired unexecuted while the stop was decided; never in the fixtures.

### Pinned inputs (LF bytes · sha256), all under `rights_events/fixtures/agent_record/`

```
3097   71b181749208262ddb43f712922096418d3b5e36bf42af2fbc2a2275a90d5258  capture_LIVE_2026-10-25_pv_aca51be96df9478c.json          (A4.1)
3669   904d5c28e15fbf34d4706f16f2bc32384277ca8f2fac879b485b3feb5e4fe19e  MANIFEST_LIVE_2026-10-25_pv_aca51be96df9478c.json
1340   4583eac293f047c9031128915efd2392ac47ddf4a12715a13653c20db6b94ba6  gdex_preview_pv_aca51be96df9478c.json
342    61f133c2c29f23fb046d5f138195882bd87626fed4c91b707ee835433aae773e  hl_userFillsByTime_1792907352982.json
25253  35efd07aa26ea6e19282bdbe3e15f8b6c17ccd27954fa0930f78971f5d8d0bad  hl_allMids_1792907353204.json
3669   883ac6494bdb19873ca382ca773e72d65314123ddba6e01c9999c9e33b4b144f  capture_LIVE_2026-10-25_pv_aca51be96df9478c_close.json    (A4.2)
4460   815d174da508b08e82fc94d47dbabc2d2d6784849f723c871e194dc5fca7ff71  MANIFEST_LIVE_2026-10-25_pv_aca51be96df9478c_close.json
899    afe123a25a43f93bf07150c04660d365ac05d33c8f5a566c4174fcf5e4b26b79  gdex_preview_pv_3e5df69d73074fd2.json
352    9520c3decb3f810acc77cba76d8be274e2cc81d2e8527f84c03c67874cca7608  hl_userFillsByTime_1792919726408.json
25138  551f1c133565208ac146704eb1a408d73f42471793124f2d5a9aa889e49bfcd4  hl_allMids_1792919726691.json
4493   8499ce2927952dfb33a36d35040d4a97bdeae9895fd217f310f24836db3fc9cd  forks_LIVE_2026-10-25_pv_aca51be96df9478c.json            (A5.1)
134545 1e9a9e9216c0c4357efbea454d2a152ab353b211b36bbfab7810ec196359b64b  watch_LIVE_2026-10-25_pv_aca51be96df9478c.jsonl
25305  a774ffc72f05be10046d9a1ea361ebe1cf320af95ab8eac9d05ebc11fbe102ce  hl_allMids_1792911091777.json
25352  7b22b3603d8646a6f4133fa9b4760e85fa69728bd464120fdd4cff7c492a4e72  hl_allMids_1792916921385.json
25338  56a9589fdf862001d474fd35186544bb53bfd81cb19b83761297084bb1d777c3  hl_allMids_1792919581626.json
25122  c58c3335df9cc1a87fd2e23d945ba4f097443b430079a0e021a896eaf7044e73  hl_allMids_1792919698491.json
25172  71f2826ddca32a5853662365a33efea9cb1f7aae32cb15536524ce6e8aa0fa45  hl_allMids_1792925356293.json
```

### Gates — `pytest tests/test_agent_record_day4_live_gates.py -q` (18 on the pair + 14 on the forks and the run file)

```
................................                                         [100%]
32 passed in 0.55s
```

All agent-record gates (Days 1-4, board, forks): `173 passed in 1.25s`.

### Engine untouched

```
$ git diff --stat contract/trading-frame -- ri_core/ rights_events/schema.py rights_events/policy.py rights_events/pipeline.py rights_events/replay.py
(empty)
```

Full suite (901 = 861 at P7 + 8 fork gates at P8b + 18 at P8c + 14 at P8d, 0 removed):

```
.....................................                                    [100%]
901 passed in 25.93s
```

### Runner, end to end — `python -m rights_events.agent_record --capture rights_events/fixtures/agent_record/capture_LIVE_2026-10-25_pv_aca51be96df9478c.json --capture rights_events/fixtures/agent_record/capture_LIVE_2026-10-25_pv_aca51be96df9478c_close.json --capture rights_events/fixtures/agent_record/forks_LIVE_2026-10-25_pv_aca51be96df9478c.json --out rights_events/fixtures/agent_record/run_LIVE_2026-10-25_pv_aca51be96df9478c.ri`

```
======================================================================
AGENT-RECORD EVIDENCE RUN -- END TO END
LIVE capture (open leg): capture_LIVE_2026-10-25_pv_aca51be96df9478c.json
LIVE capture (close leg): capture_LIVE_2026-10-25_pv_aca51be96df9478c_close.json
PAPER fork capture (stop forks of the live position): forks_LIVE_2026-10-25_pv_aca51be96df9478c.json
The operator's own intent beside the outcome it produced; see the
MANIFEST beside each capture. No belief is folded. No trade is executed.
======================================================================

Subject: agent:0x9f976123e7c48952be487664b8130aad144b7f23
Events submitted through the engine (EP-typed, signed, logged):
  [0] agent_record:fill:live:pv_aca51be96df9478c:close
      chain_assertion, cryptographically_signed, observed 2026-10-25, claimant hyperliquid-l1
  [1] agent_record:fill:live:pv_aca51be96df9478c:open
      chain_assertion, cryptographically_signed, observed 2026-10-25, claimant hyperliquid-l1
  [2] agent_record:fill:paper:pv_aca51be96df9478c:close:shadow
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [3] agent_record:fill:paper:pv_aca51be96df9478c:open:shadow
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [4] agent_record:fork:pv_aca51be96df9478c:10
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [5] agent_record:fork:pv_aca51be96df9478c:100
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [6] agent_record:fork:pv_aca51be96df9478c:20
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [7] agent_record:fork:pv_aca51be96df9478c:30
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [8] agent_record:fork:pv_aca51be96df9478c:50
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [9] agent_record:fork:pv_aca51be96df9478c:gate_only
      chain_assertion, self_asserted, observed 2026-10-25, claimant paper-simulator
  [10] agent_record:gap:pv_3e5df69d73074fd2:close
      chain_assertion, third_party_attested, observed 2026-10-25, claimant sim-to-real-check
  [11] agent_record:gap:pv_aca51be96df9478c:open
      chain_assertion, third_party_attested, observed 2026-10-25, claimant sim-to-real-check
  [12] agent_record:intent:pv_3e5df69d73074fd2
      chain_assertion, self_asserted, observed 2026-10-25, claimant gdex-preview
  [13] agent_record:intent:pv_aca51be96df9478c
      chain_assertion, self_asserted, observed 2026-10-25, claimant gdex-preview
  [14] agent_record:realized:live:pv_aca51be96df9478c
      chain_assertion, third_party_attested, observed 2026-10-25, claimant live-pnl-check

Sim-to-real gap (pv_aca51be96df9478c, open leg): 0.6830898014692640638875261592 bps (live 80522.0 vs paper 80516.5, cost sign +1, shadow lag 1166 ms, live fee 0.016141 USD)
Sim-to-real gap (pv_aca51be96df9478c, close leg): 0.06241379095124858788797972800 bps (live 80110.0 vs paper 80110.5, cost sign -1, shadow lag 975 ms, live fee 0.016059 USD)
Paper stop fork        10: triggered, exit by stop at mid 80440.5 (adverse 10.12145748987854251012145749 bps), gross -0.011410 USD
Paper stop fork        20: triggered, exit by stop at mid 80354.5 (adverse 20.80176846079332356374655374 bps), gross -0.023450 USD
Paper stop fork        30 (live control): triggered, exit by stop at mid 80260.5 (adverse 32.47559673132808425026700777 bps), gross -0.036610 USD
Paper stop fork        50: triggered, exit by stop at mid 80115.5 (adverse 50.48309778694021509649536773 bps), gross -0.056910 USD
Paper stop fork       100: untriggered, exit by gate at mid 80194.5 (adverse 40.67211445319291622165370955 bps), gross -0.045850 USD
Paper stop fork gate_only: untriggered, exit by gate at mid 80194.5 (adverse 40.67211445319291622165370955 bps), gross -0.045850 USD
Realized live PnL (pv_aca51be96df9478c): -0.089880 USD, LOSS (open 80522.0, close 80110.0, size 0.00014, fees 0.032200, venue closedPnl -0.05768)

Event log root: c805f1240831a27f6ce924e7172e76f4cb19b4ca810ca71fd5815aea166605d9
Run file:       rights_events/fixtures/agent_record/run_LIVE_2026-10-25_pv_aca51be96df9478c.ri (32846 bytes)

Checks:
  PASS  C1 adapter produced 15 events: 2 intent, 4 fill, 1 realized, 0 dispute, 2 gap, 2 cryptographically_signed, 6 paper stop fork
  PASS  C2 all 15 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log

Verify independently (reload + re-verify signatures + inclusions):
  python -m rights_events.agent_record --verify --run rights_events/fixtures/agent_record/run_LIVE_2026-10-25_pv_aca51be96df9478c.ri

AGENT-RECORD RUN: OK
```

The committed Day-4 run file (bytes · sha256): `32846
4c03441d4c6224fb8fc2358eea2b5819ed34bd98dca0fa3cec38c3766ec80d1b
run_LIVE_2026-10-25_pv_aca51be96df9478c.ri`. The Day 1-3 and board run files are untouched
and gated (598761ff…, 8abb84a2…, 126afbe5…, 3d4f13d6…).

### Stranger's check — `python -m rights_events.agent_record --verify --run rights_events/fixtures/agent_record/run_LIVE_2026-10-25_pv_aca51be96df9478c.ri`

```
VERIFY rights_events/fixtures/agent_record/run_LIVE_2026-10-25_pv_aca51be96df9478c.ri: reloaded 15 events, all signatures re-verified, all inclusion proofs verified; event-log root c805f1240831a27f6ce924e7172e76f4cb19b4ca810ca71fd5815aea166605d9
RESULT: OK
```

### Known answers (PREREG A4.1 / A4.2 / A5.1), as committed

Open 80522.0 (tx 0x239c825c…ecf9, fee 0.016141), shadow 80516.5, gap +0.6831 bps, lag
1166 ms. Close 80110.0 (tx 0x19606256…9facb8, fee 0.016059, closedPnl −0.05768), shadow
80110.5, gap +0.0624 bps, lag 975 ms. **Realized LIVE PnL −0.089880 USD, LOSS**; gross
−0.057680 = the venue's closedPnl exactly; fees 0.032200 (a third of it builder fee).
Fifteen events, two `cryptographically_signed`, zero disputes, root c805f124…05d9. Forks on
gross: 10 → −0.011410, 20 → −0.023450, 30 (control) → −0.036610, 50 → −0.056910, 100 and
gate_only → −0.045850; worst excursion on the tape 58.43 bps; 3366 polls, 19 null.

### The day's bit

The control was set at 30 bps and the chain closed at **51.17 bps** adverse. The distance
was not the binding constraint; the close latency was: 144 s from trigger to fill, of which
about 95 s were a refused close preview (the venue said no position while the chain showed
one) and the position check that answered it, about 49 s the preview-to-fill path itself.
That latency cost 18.75 bps of the trigger mid, 0.021070 USD on the unit — more than the
whole paper difference between the 10 and 30 bps forks. Every tighter fork beat the control
today and every wider one lost more, but that is one day of three (R29): recorded, not
promoted.

### Disclosed

- The first close preview was refused (`No open BTC position found`) and retried once; a
  preview submits nothing; one order, one attempt (A4.2).
- The running watcher predated the `source_url` line added in P8b; the fork document has no
  `source_url`; the adapter's declared-constant fallback (the URL the watcher read) applies
  (A5.1, gated).
- Seven pre-existing board gates (`test_agent_record_day4_gates.py`,
  `test_agent_board_gates.py`) rendered the board over "every run file in the directory";
  Day 4's own run file now sits beside the three the board observed. They were re-pointed
  at the record AS OF the observation (the three run files the committed board run's own
  verified row names) and the directory gate now asserts the record GREW (four files, the
  fourth pinned). The committed board files are byte-unchanged; the widening is in the
  gates' reading, not the record. (P8b had widened one Day-3 gate the same way.)
- The A4.1 commit message was written in cp1252 and lost two typographic characters
  (cosmetic; not rewritten).
- The gdex MCP's `get_mark_price` and `get_hl_open_orders` still fail (`ERR_REQUIRE_ESM`,
  Node 20.18.0); neither is on the path. Node stays by the A3 decision.

### Carried forward (environment, not rules)

Position FLAT; perp account about 19.90 USDC. The venue `slPrice` stop (preview accepts it;
execution path untested) is a later single variable. Rung 2 = the board mirror nightly
(2026-11-04), now with `--run-file` naming the record as of each observation. Day 5 =
weekly review.


### Correction to the P8d block above (appended 2026-10-25, with PREREG A6)

"The day's bit" says the 0.021070 USD close latency was "more than the whole paper
difference between the 10 and 30 bps forks". That difference is 0.036610 − 0.011410 =
0.025200 USD; the latency cost is 84 % of it, and larger than the 20-to-30 difference
(0.013160 USD). The numbers in the block are right; the comparison sentence was wrong. The
block is not rewritten (append-only); the Day-4 DONE report in CONTRACT.md carries the same
sentence and the same correction applies.

### Correction to every LIVE fee figure above (appended 2026-10-26, with PREREG A8 — the week-one fee mechanics check)

The chain's `userFills` field `fee` is "the total fee, inclusive of builderFee" (the venue's
own documentation; and the account's balance moved by `fee` alone on the Day-5 open:
19.896976 → 19.885703 = 0.010433 + 0.00084 unrealized). The R11 rule `fee_usd = Σ(fee +
builderFee)` therefore counted the builder fee twice on every LIVE leg. The committed
captures, run files and gates are not rewritten (R42); the corrected figures are:

| day | pair | fees recorded | fees corrected | realized recorded | realized corrected |
|---|---|---|---|---|---|
| 3 (2026-10-24) | pv_e1849abce514440c | 0.032383 | 0.021076 | −0.035183 | −0.023876 |
| 4 (2026-10-25) | pv_aca51be96df9478c | 0.032227 | 0.020957 | −0.089880 | −0.078637 |
| 5 open (2026-10-26) | pv_e9e6406179d94a4f | 0.016030 | 0.010433 | — | — |

Signs unchanged. Measured fee line for week two: 4.32 bps exchange taker (4.5 bps less the
referral's 4 %) + 5.00 bps builder, inside one charge of 9.32 bps per leg, 18.64 bps per
pair, on this unit. Pins: `hl_referral_1792990054144.json`, `hl_userFees_1792990054415.json`,
`hl_userFills_1792990054686.json` (shas in PREREG A8). The tool's fix is `P9c`, after the
Day-5 pair (R43).

**Correction to the block above (appended 2026-10-26, with P9c):** the Day-4 "fees recorded"
cell reads 0.032227; the committed capture carries **0.032200**. The corrected figures stand.


## Day 5 (2026-10-26): the settled LIVE pair under A6/A7, the paper forks, the fee correction, the week-one review — evidence (P9d)

### Gates — `python -m pytest -q tests/test_agent_record_day5_live_gates.py tests/test_agent_record_fee_gates.py`

```
47 passed in 0.79s
```

(42 Day-5 gates: 12 pinned-input gates, the pair as 24 gates in P9b, 18 fork/run gates in
this commit; 5 fee gates in P9c.) All agent-record gates — `python -m pytest -q tests/ -k agent`:

```
254 passed, 722 deselected in 5.30s
```

Full suite — `python -m pytest -q`:

```
976 passed in 56.48s
```

Frozen-path diff (`git diff --stat eb39180 -- ri_core`): empty.

### Runner, end to end — `python -m rights_events.agent_record --capture …_pv_e9e6406179d94a4f.json --capture …_pv_e9e6406179d94a4f_close.json --capture forks_LIVE_2026-10-26_pv_e9e6406179d94a4f.json --out run_LIVE_2026-10-26_pv_e9e6406179d94a4f.ri`

```
Sim-to-real gap (pv_e9e6406179d94a4f, open leg): 0.06252383721293743239610101351 bps (live 79970.0 vs paper 79969.5, cost sign +1, shadow lag 1888 ms, live fee 0.016030 USD)
Sim-to-real gap (pv_e9e6406179d94a4f, close leg): -1.821047541899792149401252127 bps (live 79639.0 vs paper 79624.5, cost sign -1, shadow lag 2040 ms, live fee 0.015964 USD)
Paper stop fork        10: triggered, exit by stop at mid 79870.5 (adverse 12.44216581217956733775165687 bps), gross -0.013930 USD
Paper stop fork        20: triggered, exit by stop at mid 79807.5 (adverse 20.32012004501688133049893710 bps), gross -0.022750 USD
Paper stop fork        30 (live control): triggered, exit by stop at mid 79714.5 (adverse 31.94948105539577341503063649 bps), gross -0.035770 USD
Paper stop fork        50: untriggered, exit by gate at mid 79941.5 (adverse 3.563836438664499187195198199 bps), gross -0.003990 USD
Paper stop fork       100: untriggered, exit by gate at mid 79941.5 (adverse 3.563836438664499187195198199 bps), gross -0.003990 USD
Paper stop fork gate_only: untriggered, exit by gate at mid 79941.5 (adverse 3.563836438664499187195198199 bps), gross -0.003990 USD
Realized live PnL (pv_e9e6406179d94a4f): -0.078334 USD, LOSS (open 79970.0, close 79639.0, size 0.00014, fees 0.031994, venue closedPnl -0.04634)

Event log root: 5215bc902440f8fcd925ec964d34fc699af5bb8ec3b7b9c06692e4b44ecc4e02
Run file:       rights_events/fixtures/agent_record/run_LIVE_2026-10-26_pv_e9e6406179d94a4f.ri (32864 bytes)

Checks:
  PASS  C1 adapter produced 15 events: 2 intent, 4 fill, 1 realized, 0 dispute, 2 gap, 2 cryptographically_signed, 6 paper stop fork
  PASS  C2 all 15 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log

AGENT-RECORD RUN: OK
```

### Stranger's check — `--verify` on every run file on the record

```
run_PAPER_2026-10-23_pv_f1998cef7df0489e.ri: RESULT: OK
run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri: RESULT: OK
run_LIVE_2026-10-24_pv_e1849abce514440c.ri: RESULT: OK
run_BOARD_2026-10-25.ri: RESULT: OK
run_LIVE_2026-10-25_pv_aca51be96df9478c.ri: RESULT: OK
run_LIVE_2026-10-26_pv_e9e6406179d94a4f.ri: RESULT: OK
```

`VERIFY run_LIVE_2026-10-26_pv_e9e6406179d94a4f.ri: reloaded 15 events, all signatures
re-verified, all inclusion proofs verified; event-log root 5215bc90…4e02`. Run file LF
sha256 `a5d0793cd576f91571a0c447298d3461bd56079610f0014fc03b3f95e2898b60`, byte-identical
to a fresh run of the three pinned captures (gate).

### Known answers (PREREG A7.1 / A7.2 / A7.3 / A8), as committed

- Open 79970.0 (fee 0.016030 by R11; chain fee 0.010433), shadow 79969.5, gap +0.0625 bps,
  lag 1888 ms. The executed preview carried `terms.slPrice 79730`; **no stop rested** (A7).
- Close 79639.0 (fee 0.015964 by R11; chain fee 0.01039), closedPnl −0.04634, shadow
  79624.5, gap −1.8210 bps (the fill better than the mid), lag 2040 ms.
- Realized **−0.078334 USD, LOSS** as the capture carries it (R11); **−0.067163 USD corrected
  (A8)**; reconciles to the venue's closedPnl at 0.000001 either way.
- R38 close latency **26 619 ms, 9.4713 bps, 0.010570 USD** (Day 4: 144 090 ms, 18.75 bps,
  0.021070 USD). The R34 pass line (< 10 000 ms, < 5 bps) was for a venue-side stop that did
  not exist; by the hand path it is not met, as expected.
- Forks on gross: 10 → −0.013930, 20 → −0.022750, 30 (control) → −0.035770, 50 / 100 /
  gate_only → −0.003990 at a gate mark 4 h 34 min late (unusable for R29, A7.3).
- Fifteen events, two signed, zero disputes, root 5215bc90…4e02.

### The day's bit

The venue's `slPrice` on the open preview does nothing on the chain. The field is accepted
and echoed; no trigger order is ever sent to the L1 (open orders empty at +11, +23, +86 s;
the account's whole order history has no trigger order). Retired as a candidate. The exit
remains the limiting factor: 9.47 bps today by a hand that was five times faster than on
Day 4, against 18.64 bps of fees per pair. The week's second bit, found by the fee check:
the record had counted the builder fee twice; three live pairs lost 0.169676 USD net of
fees, not 0.203397.

### Disclosed

- A7 was written and pushed while the position was open and before any close (the case A6
  did not foresee); the close then followed A4 R26 under the operator's word.
- The chain records both the Day-4 and the Day-5 "R26 limit" closes as immediate-or-cancel
  orders at the mark minus 5 % (76355.0, 75833.0), filled at the book; the price sent never
  rested. The Day-5 gate asserts the fill 11 USD BELOW the price sent as the fact; the Day-4
  gate's "fills at or above P" is left as it was and is now known to have passed by luck.
- The fee rule (R11) double-counted the builder fee on every live leg; corrected under A8
  (Day 3 −0.035183 → −0.023876, Day 4 −0.089880 → −0.078637), nothing regenerated; the tool
  fixed under P9c after the pair; two synthetic P9a expectations re-pointed; A8's own table
  had printed the Day-4 "as recorded" fees as 0.032227 (the capture carries 0.032200),
  appended as a note.
- The fork tape has a 5 h 26 min hole caused by this machine's network (Windows' log:
  disconnected 08:49:57Z, connected 14:15:37Z); the gate forks' marks are late by 4 h 34 min
  and declared unusable for R29 today; the venue's candles over the hole are pinned and show
  the opposite sign at the declared gate (+0.0718 gross). Recorded as a miss (item 10).
- The expired first preview of the day (pv_f7a0778488bb468e) is pinned as a probe and is
  in no capture.
- One pre-existing board directory gate re-pointed to the record that grew by one more run
  file (the board run still names the record as of its observation).

### Carried forward (environment, not rules)

Node 20.18 stays (the gdex mark and open-order tools still fail with ERR_REQUIRE_ESM;
neither is on any path used). The watcher's gate rule needs a declared condition for a
gate mark later than `gate_ms` by more than one poll (A7.3, next amendment that touches the
watcher). No gdex path known to rest a trigger order on the L1; to be measured read-only
before it is a candidate (A7 R40).

## Day 6 (2026-10-27, week two's first day): the settled LIVE pair under A9, closed OUTSIDE the five-hour gate (a miss, A9.6), the paper forks on the restarted tape, the first R29 reading — evidence (P10b)

### Commit ordering (the proof)

```
85a2a06  AGENT-RECORD-A9     Day 6 pre-registered: R45/R46 late gate, R47 pair unchanged, R48 forks, R49 the R29 criterion, R50 inventory, S41-S44
f506427  AGENT-RECORD-P10    the watcher declares a late gate; adapter S41; runner GATE LATE line; 25 synthetic gates; 1001 passed
9bee327  AGENT-RECORD-A9.4   the read-only resting-trigger inventory (R50); preflight re-run after a connection drop, flat
f1ba0ab  AGENT-RECORD-A9.1   the real LIVE OPEN capture pinned before its gate (79776.0, tx 0xec47b024…a7a4)
f999900  AGENT-RECORD-A9.1   addendum: the two chain payloads beside the open leg, pinned
495e59c  AGENT-RECORD-A9.5   the watcher died with its host session; declared, segmented, restarted detached under the same gate
f1d8bbc  AGENT-RECORD-A9.5   addendum: the as-executed launcher, the segment pin, the gap's candles, the P10b known answers
aa663f8  AGENT-RECORD-A9.6   the control fired and the gate passed with NO HAND PRESENT: a MISS on the gate, declared before the late close (D1-D3, R52-R54, S46/S47)
90649c4  AGENT-RECORD-A9.2   the real LIVE CLOSE capture pinned before its gate: the late close under R52 (80957.0, tx 0x3c12dbd5…d54a)
c2933bc  AGENT-RECORD-A9.3   the real paper stop-fork capture pinned before its gate: the restarted tape, six forks, the first R29 reading
<this>   AGENT-RECORD-P10b   43 gates on the real captures + the fifteen-event run file + this evidence + DONE (the miss on it)
```

Every amendment strictly before the code or gate that consumes it; A9.5 and A9.6 written
and pushed while the position was open and before any close. No code was touched after
P10 (R53: the adapter is not taught about the gate; the breach is carried by amendment,
gate and this evidence).

### The daily list, applied

1 preflight (A9.4, 05:03Z: origin even at f506427, frozen diff empty, 1001 passed, six run
files verify, flat at 19.829363) · 2 prereg before anything new (A9 before P10; A9.5 and
A9.6 before the close) · 3 one settled pair — one intent, one outcome, one signature on each
leg — **closed OUTSIDE the five-hour gate (the miss, A9.6 D1)** · 4 pins before gates
(A9.1, A9.5, A9.2, A9.3) · 5 run + `--verify` + venue closedPnl reconciled at 0.000000 ·
6 gaps +0.0627 / +0.0618 bps and fees 0.010408 / 0.010562 published, never averaged ·
7 size unchanged (one unit, 0.00014 BTC at 1x) · 8 this evidence + DONE + push · 9 Standing
row · **10 the miss recorded (A9.6): the control fired at 10:10:22Z and the gate passed at
10:18:09Z with no hand present; cause = the hand's absence, not the network or the venue.**

### The operator's own hand (what was submitted, in order)

1. 2026-10-27 ~05:17Z, the go covering the A9 plan: `gdex_preview_trade` perp_open BTC long
   0.00014 at 1x cross, no slPrice → `pv_65cbfed9bef849b6` → `gdex_execute_trade` →
   op_245ba1b78c5f40c5 → chain fill **79776.0** at ms 1793078284458 (A9.1).
2. The A9/P10 watcher started on the open leg (control 79536.7, gate ms 1793096284458 =
   10:18:04Z); it died with the session at row 220 and was restarted detached at 05:42Z
   (A9.5, PID 32616). It ran to the gate and exited cleanly. **No hand was present at the
   trigger (10:10:22Z) or the gate (10:18:09Z).**
3. 2026-10-28 04:0xZ (local evening 2026-10-27), on the go "go and finish day 6" after A9.6
   was pushed: `gdex_preview_trade {kind: perp_close, coin: BTC}` → `pv_6ea7c2ad3e754726`
   (markPx 80976) → the capture tool polling → `place_perp_order {isLong false, isMarket
   false, reduceOnly true, size 0.00014, price 80890}` (R26: floor(80976 × 0.999 / 10) × 10)
   → `isSuccess true` → chain fill **80957.0** at ms 1793160808256, a taker 67 USD above the
   price sent (the price never rests, A7). One order, one attempt. Position flat, nothing
   resting, account 19.970509.

### Pinned inputs (LF bytes · sha256), all under `rights_events/fixtures/agent_record/`

Listed in PREREG A9.1 (3 + 2), A9.5 (2), A9.2 (5) and A9.3 (8); every one of the twenty is
re-hashed by a gate in `tests/test_agent_record_day6_live_gates.py`. The run file:

```
34042  63b27168429f77bebd82a17444deae06c87ecf207aa9d850dccfad534677b5cd  run_LIVE_2026-10-27_pv_65cbfed9bef849b6.ri
```

### Gates — `python -m pytest -q tests/test_agent_record_day6_live_gates.py tests/test_agent_record_day6_gates.py`

```
68 passed in 0.62s
```

(43 Day-6 live gates: 11 on the open leg, the segment and the gap's candles; 13 on the close
leg — the pins, the verbatim payloads, R52 as declared, **the breach asserted as the fact**
(fill 64 523 798 ms after gate_ms, 64 985 665 ms after the trigger), R38, the A9.2 known
answer, the fee line and the account's own arithmetic, the pair as nine events; 19 on the
forks and the run — the pins, the A9 declaration with an on-time gate, the tape re-read,
every trigger payload, the watcher's log in order with no GATE LATE line, the candles over
the hole, the A9.3 known answer, **the first R29 reading**, the run as fifteen events, the
committed run file byte-identical to a fresh run and verifying, the runner's lines, Day 1-5
run files untouched. 25 P10 gates from before the pair.) All agent-record gates —
`python -m pytest -q tests/ -k agent`:

```
322 passed, 722 deselected in 2.19s
```

Full suite — `python -m pytest -q`:

```
1044 passed in 28.32s
```

(+43 today, 0 removed; one pre-existing board directory gate re-pointed at the record that
grew by one more run file, as on Days 4 and 5 — disclosed below.) Frozen-path diff
(`git diff --stat 5bbae46 -- ri_core`): empty.

### Runner, end to end — `python -m rights_events.agent_record --capture …_2026-10-27_pv_65cbfed9bef849b6.json --capture …_2026-10-28_pv_65cbfed9bef849b6_close.json --capture forks_LIVE_2026-10-27_pv_65cbfed9bef849b6.json --out run_LIVE_2026-10-27_pv_65cbfed9bef849b6.ri`

```
Sim-to-real gap (pv_65cbfed9bef849b6, open leg): 0.06267588420003635201283602108 bps (live 79776.0 vs paper 79775.5, cost sign +1, shadow lag 3909 ms, live fee 0.010408 USD)
Sim-to-real gap (pv_65cbfed9bef849b6, close leg): 0.06176080041997344285581941142 bps (live 80957.0 vs paper 80957.5, cost sign -1, shadow lag 294 ms, live fee 0.010562 USD)
Paper stop fork        10: triggered, exit by stop at mid 79680.5 (adverse 11.97101885278780585639791416 bps), gross -0.013370 USD
Paper stop fork        20: triggered, exit by stop at mid 79601.5 (adverse 21.87374649017248295226634577 bps), gross -0.024430 USD
Paper stop fork        30 (live control): triggered, exit by stop at mid 79531.5 (adverse 30.64831528279181708784596871 bps), gross -0.034230 USD
Paper stop fork        50: untriggered, exit by gate at mid 79559.5 (adverse 27.13848776574408343361411953 bps), gross -0.030310 USD
Paper stop fork       100: untriggered, exit by gate at mid 79559.5 (adverse 27.13848776574408343361411953 bps), gross -0.030310 USD
Paper stop fork gate_only: untriggered, exit by gate at mid 79559.5 (adverse 27.13848776574408343361411953 bps), gross -0.030310 USD
Realized live PnL (pv_65cbfed9bef849b6): 0.144370 USD, GAIN (open 79776.0, close 80957.0, size 0.00014, fees 0.020970, venue closedPnl 0.16534)

Event log root: 38d30373d605b94bdccfb42d4ead5177d2e5e06395ed315cd04e3bb32ad01a87
Run file:       rights_events/fixtures/agent_record/run_LIVE_2026-10-27_pv_65cbfed9bef849b6.ri (34042 bytes)

Checks:
  PASS  C1 adapter produced 15 events: 2 intent, 4 fill, 1 realized, 0 dispute, 2 gap, 2 cryptographically_signed, 6 paper stop fork
  PASS  C2 all 15 inclusion proofs verify against the root
  PASS  C3 saved run reloads; every signature re-verifies; root unchanged
  PASS  C4 every prior_event_ref resolves inside this run's own log

AGENT-RECORD RUN: OK
```

No `GATE LATE` line: the gate mark was 4627 ms after `gate_ms`, under two polls (R45). The
runner does not know the close came 18 h later — by design (R53); the line above it is
true and the breach is written here, in A9.6 and in the gate.

### Stranger's check — `--verify` on every run file on the record

```
run_PAPER_2026-10-23_pv_f1998cef7df0489e.ri: RESULT: OK
run_PAPER_2026-10-23_pv_f1998cef7df0489e_both.ri: RESULT: OK
run_LIVE_2026-10-24_pv_e1849abce514440c.ri: RESULT: OK
run_BOARD_2026-10-25.ri: RESULT: OK
run_LIVE_2026-10-25_pv_aca51be96df9478c.ri: RESULT: OK
run_LIVE_2026-10-26_pv_e9e6406179d94a4f.ri: RESULT: OK
run_LIVE_2026-10-27_pv_65cbfed9bef849b6.ri: RESULT: OK
```

`VERIFY run_LIVE_2026-10-27_pv_65cbfed9bef849b6.ri: reloaded 15 events, all signatures
re-verified, all inclusion proofs verified; event-log root 38d30373…1a87`. Run file LF
sha256 `63b27168429f77bebd82a17444deae06c87ecf207aa9d850dccfad534677b5cd`, byte-identical
to a fresh run of the three pinned captures (gate).

### Known answers (PREREG A9.1 / A9.5 / A9.6 / A9.2 / A9.3), as committed

- Open **79776.0** (chain fee 0.010408 with builderFee 0.005584 inside it, R41 — the first
  open leg captured under the corrected rule), shadow 79775.5, gap +0.0627 bps, lag 3909 ms;
  the preview carried no slPrice (R47).
- The watcher died with its host session at tape row 220 (zero nulls, max poll gap 5730 ms:
  the process, not the uplink) and was restarted detached 304 778 ms later; the venue's
  candles over the gap have min low 79807.0, above every fork line (A9.5, S45 not
  triggered).
- The control fired at **10:10:22Z, mid 79531.5, 30.648 bps**, after 0 null rows; the gate
  mark at 10:18:09Z, `late_ms 4627`, **not late** (R45). The restarted tape: 3162 rows, 678
  null rows in ONE span of 56 min 46 s (this machine's uplink, the third day). **No hand was
  present at either** (A9.6).
- Close **80957.0** (the late close, R52, taken 04:13Z 2026-10-28): chain fee 0.010562
  (builderFee 0.005666 inside), closedPnl 0.16534, shadow 80957.5, gap +0.0618 bps, lag
  294 ms. Realized **+0.144370 USD, GAIN**, fees 0.020970; reconciles to the venue at
  0.000000; the account 19.829363 → 19.970509 = +0.141146 after 0.003224 of funding.
  **Outside the gate, by luck: not evidence for the method** (A9.6 D1).
- R38 close latency **64 985 665 ms (18 h 3 min 5.7 s), −179.24 bps, −0.199570 USD** against
  the trigger mid (the market's sign, not the hand's). Day 4: 144 090 ms / 18.75 bps /
  0.021070 USD; Day 5: 26 619 ms / 9.47 bps / 0.010570 USD. Printed, never averaged.
- Forks on gross: 10 → −0.013370, 20 → −0.024430, 30 (control) → −0.034230, 50 / 100 /
  gate_only → −0.030310 at an on-time gate mark; every mark usable for R29.
- **The first R29 reading (R49):** 10 and 20 beat the control's paper gross on each of Days
  4, 5 and 6 with every mark a stop exit; both qualify; three-day cumulative 10 → −0.038710,
  20 → −0.070630, control → −0.106610. **Candidate carried to Day 7 = 10 bps.** 50 / 100 /
  gate_only: forward day 1 of 3. Nothing promoted here; A10 before Day 7's open.
- Fifteen events, two signed, zero disputes, root 38d30373…1a87.

### The week-two tally (R53: each pair on its own line; no average includes a miss)

| day | pair | realized LIVE PnL net of chain fees (USD) | gate |
|---|---|---|---|
| Day 6, 2026-10-27 | pv_65cbfed9bef849b6 | +0.144370 | **outside the gate (miss)** |
| Day 7, 2026-10-28 | — (pv_d67efff104914944, a probe, never filled) | — | **MISS on both clocks: no go at 13:00Z (A11.1); the go given, the gateway refused the session, 403 SESSION_ORIGIN_DENIED (A12.1)** |
| Day 8, 2026-10-29 | — (no preview) | — | **MISS (S57): the sign-in refused twice by GDEX's gateway, 403 SESSION_ORIGIN_DENIED, on the session refresh and on a fresh control-key sign-in (A13.1, A13.2); nothing on the chain** |

Week one (Days 3-5, corrected per A8): −0.023876, −0.078637, −0.067163 = −0.169676, all
inside the gate. Pairs inside the gate in week two so far: none (Day 6 outside the gate, Days 7 and 8 no pair).

### The day's bit

The exit is a person. A9.5 made the watcher survive its host; nothing made the hand survive
it, and the control fired into an empty room. The first positive LIVE pair on the record is
therefore a miss on the gate and says nothing about the method; it is labeled so wherever
it appears. The reading that the day was for came in regardless, because R49 was written to
keep the hand out of it: three forward days, three times the tightest stop lost the least,
10 bps is the Day-7 candidate. R54 is the lesson in rule form: no open without a hand
committed through the gate, the mechanism named before the open.

### Disclosed

- The pair settled outside the five-hour gate: declared before the close (A9.6, pushed while
  the position was open), carried by a gate that asserts the breach as the fact, and marked
  on every line this number appears on.
- The capture tool names the close files by the UTC day it observed them (`…2026-10-28…`);
  the pair is Day 6 and the run file carries the pair's day. Nothing renamed.
- The first watcher died with the session that launched it (A9.5); its 220-row tape is
  pinned as segment 1, unchanged, and the restart is a second tape; the 304 778 ms between
  them is covered by the venue's candles. The A9.5 commit's as-executed block landed in an
  addendum (f1d8bbc) because the edit had failed before the hand committed.
- The restarted tape has a 56 min 46 s null hole (this machine's uplink, the third day in a
  row: Days 5, 6); the control's trigger poll followed a mid, and the candles over the hole
  show no 20/30/50/100 crossing inside it (the 10 line was crossed inside it, after fork 10
  had already been marked). The tape's longest poll gap was 25 033 ms.
- gdex MCP `get_hl_open_orders` and `get_mark_price` fail with ERR_REQUIRE_ESM;
  `get_hl_clearinghouse_state`, `gdex_positions`, `gdex_preview_trade` and
  `place_perp_order` worked; the HL info API was the read for every chain fact.
- One pre-existing board directory gate re-pointed to the record that grew by one more run
  file (`test_agent_record_day4_gates.py`; the board run still names the record as of its
  observation; board files byte-unchanged).
- The run file was written by the runner from the three pinned captures after A9.3 and is
  committed with this block; the gate asserts it byte-identical to a fresh run.

### Carried forward (environment, not rules)

**R54 binds Day 7:** the day's amendment (A10) names, before the open, the gate clock in Z
and local time and how the watcher's `TRIGGER live` line reaches the hand (a session that
stays alive to the gate, or an alarm the operator sets); without a hand committed through
the gate, no open that day. The watcher starts detached by the A9.5 launcher, named before
the open. Day 7's ONE variable is A10's decision; the R49 candidate is the 10 bps control
(the R50 resting-stop path is unmeasured and would be a second variable). Node 20.18 stays.
This machine's uplink has produced a null hole on three consecutive days; the venue's
1-minute candles are the read that fills a hole's context. Rung 2 (the board mirror
nightly) keeps its 50th-percentile date, 2026-11-04.

## Day 7 (2026-10-28) — MISS on both clocks: no pair, nothing on the chain (A11.1, A12.1)

Recorded under daily-rule item 10 (a day without a settled pair, and a tool path that
failed, go into the log as data). Written 2026-10-29 06:1xZ, flat, after A13.

| clock | what happened | evidence |
|---|---|---|
| 13:00Z (08:00 CDT), the A11 R61 scheduled open | The one-shot fired 12:58:38Z; the standing go A11 required "in reply, quoted in A11.1" was absent (the operator's last message 05:37:30Z). R64 preflight run read-only and green (19.970509, no position, no orders, BTC mid 80731.5, api ok, even with origin at 0097628). No preview, no execute, no watcher. | A11.1, commit `0f708dd` |
| 13:4xZ (08:4x CDT), the A12 re-clock under the go given 13:3xZ | Preview `pv_d67efff104914944` on exact terms (BTC long 0.00014 1x cross, slPrice "", markPx 80838; one input correction disclosed: notionalUsd 11.311 → VALIDATION_ERROR "Order too small", 11.72 floors to 0.00014). `gdex_execute_trade` **REJECTED by GDEX's gateway before the venue**: `AUTH_FAILED / SESSION_ORIGIN_DENIED`, 403, `submission rejected`; the MCP session 8000 min old. One attempt (S54, S25). Chain at 13:42:49Z: 19.970509, no position, no resting order, no fill since 13:40Z. Capture poller (PID 32221) started and stopped, no capture written. | A12, `eb75c17`; A12.1, `cf1fbfd`; `gdex_preview_pv_d67efff104914944.json` sha256 `60d99c59…8d41` (a probe) |

**Consequences on the record:** R63 (the automated exit) untested; the R49 forward counts
do not advance (50/100/gate_only stay day 1 of 3); the 10 bps candidate carried, then
retired as the daily variable by A13 R69c; zero bits toward the day's question.

**The day's bit (not the one the day was for):** the automated path depends on the gdex
session key's standing with the gateway, which the hand's path never showed (Days 3–6 went
through the same session and were accepted; at 5.6 days old it was refused at the origin
check). A13 makes the sign-in item 1 of preflight (R69b) and puts the go in the night-before
amendment (R69a).

**Week-two tally after Day 7:** Day 6 +0.144370 outside the gate (miss), Day 7 no pair
(miss). Pairs inside the gate in week two: none. Week one (Days 3–5, corrected per A8):
−0.169676, all inside the gate.

## Day 8 (2026-10-29) — MISS (S57): the gateway refused the sign-in twice; no preview, nothing on the chain (A13, A13.1, A13.2)

Recorded under daily-rule item 10, written 06:1xZ (01:1x CDT), flat, before the day's own
clock (A13 R68, open ≤ 07:30Z) had run out, because S57 had already fired.

| step | what happened | evidence |
|---|---|---|
| A13 pushed first | Day 8 pre-registered flat: the go quoted, the three transcripts read, R66–R70, S57–S62, the week-two rule changes, the environment pre-registered before any tape is read. | A13 `ef732cf` |
| Day 7 line | The miss of Day 7 entered in this tally (item 10). | P11.0 `7502f5d` |
| P11a | The stdio client for the same gdex server binary shipped before any preview (A13 R67). | `81464fd`, `gdex_stdio_client.py` |
| 06:08:06Z sign-in, form 1 | `gdex_connect {accountRef}` (the session refresh) → 403 AUTH_FAILED / SESSION_ORIGIN_DENIED; session 8985 min before and after. Chain flat (19.970509, no orders, BTC mid 80224.5). | A13.1 `c107d2b`; `gdex_connect_1793254086222.json` |
| 06:10:21Z sign-in, form 2 | `gdex_connect {keyFile}` (a fresh control-key sign-in, the form the server's own `next` names) → the byte-identical 403. Session 8988 min after. Chain at 06:12:00Z: flat, no orders, no fills in 3 h, BTC mid 80143.5. | A13.2; `gdex_connect_keyfile_1793254221059.json`, `hl_postcheck_1793254320280.json` |
| Inventory | A read-only `gdex_status` on server 5.1.0 (no sign-in) was denied by the tool's permission classifier (fetching a package version not on this machine). Not run; the operator's act. | A13.2 step 4 |

**The day's bit:** the refusal is not the session's age. A fresh control-key sign-in on the
same binary (5.0.0) that every accepted order on this record went through is refused at
the gateway's origin check with the same error as the 8000-minute session. Three refusals
in 17 hours on three request shapes (execute, refresh, fresh sign-in). Day 9's amendment
names ONE variable on the operator's word: the server binary 5.1.0 first (read-only
status, then one sign-in if allowed), the session's MCP client path second.

**Consequences:** R63 untested a second day; week two has no pair inside the gate after
three days (Day 6 outside, Days 7–8 no pair); S61 in sight (the gateway has refused on two
days of the week: the live line's only variable is the session path until it passes). The
environment line (A13 R70) is unblocked: it needs no gdex session.

**Week-two tally after Day 8:** Day 6 +0.144370 outside the gate (miss), Day 7 no pair,
Day 8 no pair. Pairs inside the gate in week two: none.

## P11b — the environment's tape is live (A13 R70, Day 8's environment item), 06:24Z

The live line stopped at S57; the environment line does not need a gdex session and ran.

| item | as executed | evidence |
|---|---|---|
| The declared set | `metaAndAssetCtxs` fetched 06:20:24Z and pinned (`hl_metaAndAssetCtxs_1793254824422.json`, 72323 B, sha256 `d7a6f053…e7c9`); the 100 M USD 24 h-notional floor leaves **six coins: BTC, ETH, HYPE, ZEC, SOL, NEAR** (PUMP at 72.1 M is the first below it). A13 R70's "top 20" is trimmed to these by the floor, as it said it would be. | gate `test_declared_set_is_the_six_coins_named_in_the_amendment` |
| The tape writer | `tape_mids.py` (P11b `3950149`): one `allMids` poll per 5 s, one `{"ms","mids"}` row per poll with every declared coin's mid as the venue printed it, null on an outage, one file per UTC day rolling at 00:00Z, the file's sha printed on exit; observes only; independent of the pair-day watcher (R28: the stop forks keep their own tape). 7 gates, 1051 suite. | `tests/test_agent_tape_gates.py` |
| Started detached | PowerShell `Start-Process` of `python.exe -I tape_mids.py --coins BTC,ETH,HYPE,ZEC,SOL,NEAR --poll-seconds 5 --hours 0`, working directory the fixtures folder, window hidden, stdout → `tape_MIDS_2026-10-29.log`; **PID 14084, started 06:24:34Z, first row ms 1793255074661** (BTC 80022.5, ETH 2313.25, HYPE 78.9905, ZEC 1245.45, SOL 100.005, NEAR 4.4596); alive after its parent shell exited. | the log's `TAPE` line |
| Not committed while it grows | `tape_MIDS_<date>.jsonl` and its log stay untracked until a day closes; each closed day file is pinned (rows, null rows, longest null span, sha256) in that day's amendment, as the watcher's tapes were. | A14 onward |

The stdio client gained an explicit `GDEX_MCP_SERVER_CMD` override (default unchanged) so a
locally installed server version, if Day 9's amendment names one, is run by name and not by
accident. The read-only status on 5.1.0 remains undone: fetching that version was denied by
the tool's permission classifier twice; it is the operator's act.


## A13.3 / P11c — the Day-8 tape died with the laptop; restarted; the sensor's move to the VPS declared (the operator's act); the ablation history pinned; the academy applied as R71–R75, 17:xxZ

| item | as executed | evidence |
|---|---|---|
| The laptop's tape | 2 517 rows from 06:24:34Z; last mids at **08:49:40Z** (1 653 good rows, 2 h 25 min); **864 null rows 08:49:40Z–10:02:05Z** (72 min, no network); the process gone at 10:02Z — the System log: clean shutdown `6006` at 10:02:20Z, boot 15:45:44Z, unclean reboot `Kernel-Power 41` at 16:37:47Z (and one at 04:12:16Z before the tape). Restarted detached **16:59:09Z, PID 12156, first row ms 1793293148212**; the day file now carries a 6 h 57 min hole beside the null span; pinned at 00:00Z in A14. | `tape_MIDS_2026-10-29.jsonl` (untracked until pinned), `tape_MIDS_2026-10-29_restart2.log` |
| The sensor's host (R71) | The VPS (`root@66.135.15.102`, up 75 days, Python 3.12.3, hood's feed already there) becomes the tape of record's host via the systemd unit `poo-tape`. The executor's one install attempt was refused by its permission classifier ("Unauthorized Persistence") and NOT worked around; the install is the operator's: `bash rights_events/fixtures/agent_record/ops/poo_tape_vps.sh`; the pull: `ops/poo_tape_pull.sh`. | `ops/poo_tape_vps.sh` sha256 `f8d8e769…42e2e`; `ops/poo_tape_pull.sh` sha256 `cc46744c…c12dc` |
| The ablation history (P11c) | `backfill_hl.py` (sha256 `42070e02…168`): per declared coin the venue's 15m `candleSnapshot` over 52 requested days (served: **4 993 candles**, first `t` 1788800400000, last `T` 1793294099999, 0 gaps, 52.01 d) and the hourly `fundingHistory` (**4 pages, 1 248 prints = 52 × 24, 0 gaps, 0 dupes**), every payload pinned verbatim; one manifest with bytes, sha and summaries, fetched 17:00:40Z (ms 1793293240584), rebuilt from the pinned bytes after the hour rule was corrected (the venue stamps prints a few ms after the hour; the first rule counted that jitter as 1 232 gaps). 4.6 MB pinned. | `backfill_MANIFEST_1793293240584.json` sha256 `5d242297…ed15`; `hl_candleSnapshot_<coin>_15m_1793293240584.json` ×6; `hl_fundingHistory_<coin>_<startMs>.json` ×24 |
| Gates | `tests/test_agent_backfill_gates.py`: 16 — the manifest covers exactly the six coins; per coin the candle bytes match the pinned sha and are 4 993 contiguous 15m candles of that coin over ≥ 51.9 d; per coin the funding pages match their shas and are 1 248 hourly prints, 0 gaps, 0 dupes; a skipped candle is a gap; ms jitter is not a gap and a missing hour is; the tool posts only the two info queries. | `python -m pytest -q tests/test_agent_backfill_gates.py` → 16 passed; full suite **1067 passed** |
| The academy applied | R71 the sensor's host; R72 the limiting factor by a fixed six-step rule (read today: the sensor, then the hand); R73 the answer term from this record's own live legs; R74 the ladder with a group of 12 and the kill; R75 the objective line from fills; S63, S64; the layer-by-layer table. | A13.3 |

**Week-two tally after A13.3:** unchanged (Day 6 outside the gate, Days 7–8 no pair). The
limiting factor by R72 today: **the sensor** (the laptop), then **the hand** (no pair inside
the gate since Day 5). The live line's next variable is unchanged: server 5.1.0, the
operator's act, then A14's go.

| The VPS unit (A13.4) | On the operator's word ("ops/poo_tape_vps.sh") the unit was installed and started: `poo-tape.service` active, MainPID 952995, 17:41:44Z; the deployed `tape_mids.py` byte-identical to the repo's (sha256 `95dc0b2a…f131d`); first row ms 1793295705612 with all six mids. The pull path tested once (`ops/poo_tape_pull.sh 2026-10-29` → 6 rows into `vps/`, untracked until pinned). From Day 9 the VPS file is the tape of record; the laptop's is the redundant copy; Day 8's two partial files are both pinned in A14. | A13.4; the VPS's `/root/poo/tape/poo-tape.log` |

## Day 9 (2026-10-30) — MISS, unrecorded on the day; Day 10 (2026-10-31) — A14 + A14.1: preflight green, the tape of record's first full day pinned, the fourth 403 through the session's own client (S65)

Run on 2026-10-31 05:57Z–06:1xZ (00:57–01:1x CDT) from `reference-implementation` on
`contract/agent-record`. The operator's word, verbatim: "what are the results of today's proof
of outcome . Run the checklists and solve the binding contraint:" + the doc's daily list and
the seven rules. No go for an open in those words (A14 S66).

### Commit ordering (the proof)

```
d487719  AGENT-RECORD-A13.4  (Day 8, 17:4xZ)                                 ← nothing after it on 2026-10-30
fd9fbd8  AGENT-RECORD-A14    Day 9 miss recorded; preflight; tape pins; R76/R77; S65-S67   (before the probe)
<this>   AGENT-RECORD-A14.1  the probe's answer verbatim (403, fourth); this evidence
```

### The daily list, applied

| item | today | evidence |
|---|---|---|
| 1 preflight | origin even at `d487719`; frozen-path diff **empty**; **1067 passed in 103.15s**; seven run files `--verify` → `RESULT: OK`; tracked fixtures byte-identical; chain flat (managed `0x9f97…7f23` accountValue **19.970509**, 0 positions, 0 open orders, 0 fills since 10-28, 0 ledger updates since 10-26); `gdex_status` `api ok` through the session's own client (sessionAgeMinutes 11858; two `perp_open` ops `accepted` in the local store, none on the chain); VPS `poo-tape.service` active, MainPID 952995, the 10-31 file growing (4 048 rows at 05:58:49Z) | A14 |
| 2 prereg first | A14 (`fd9fbd8`) before the probe; A14.1 after it | git log |
| 3 one settled pair | **none** (Day 9: nothing attempted; Day 10: S66, no go in the operator's words, and S65, no accepted sign-in) | A14, A14.1 |
| 4 pins | `vps/tape_MIDS_2026-10-30.jsonl` **15 874 rows, 00:00:04Z → 23:59:57Z, 0 null rows, 0 gaps > 15 s (max 10.4 s)**, sha256 `5471b89695e07ef2f0e66c7997a748a53cd2fae520c23859a33d211f2ed8c94a` — the tape of record's first full day; `vps/tape_MIDS_2026-10-29.jsonl` 4 183 rows from 17:41:45Z, 2 null rows, sha `44ae6cee…fcb60`; laptop `tape_MIDS_2026-10-29.jsonl` 3 916 rows, 864-row null run 08:50:10Z → 10:02:05Z, hole 10:02:05Z → 16:59:02Z, last row 19:14:45Z, sha `9aecca9a…574ff` (+ its two logs) | A14 table |
| 5 run + verify | no new run file (no pair); the seven existing verify | item 1 |
| 6 gap | none to record (no leg) | — |
| 7 size | one unit, unchanged | — |
| 8 evidence, DONE, push | this section; A14 pushed (`fd9fbd8` = origin), A14.1 pushed after | git log |
| 9 Standing row | Week two tab, 2026-10-31 (Days 9 and 10) | doc |
| 10 the miss | **Day 9 = MISS** (no commit, no sign-in, no pair, the 5.1.0 inventory not run); **Day 10 live line = MISS under S65 unless the operator runs R77 (ii)** | A14, A14.1 |

### The probe (A14 R77 (i)), 06:06Z, one attempt

`gdex_connect {accountRef: "acct_8c48b321e89c"}` through this session's own MCP client, binary
5.0.0 → `403 AUTH_FAILED / SESSION_ORIGIN_DENIED` ("Request origin denied"), `submission:
rejected`, `retryable: true`, `next: Sign in again (fresh session key)`. Not retried. The
fourth refusal: Day 7 execute (session client), Day 8 accountRef refresh and key-file sign-in
(stdio client), Day 10 accountRef refresh (session client). Three shapes, two paths, three
days, one binary.

### What the executor could not do today (not worked around)

The read-only `gdex_status` through the registry's current binary (5.2.1) via
`gdex_stdio_client.py` with `GDEX_MCP_SERVER_CMD` — **DENIED twice by the auto-mode permission
classifier ("Code from External")**, as on Day 8. R77 (ii) gives the operator the two `!`
commands (status, then one sign-in) and the `~/.claude.json` pin if 5.2.1 is accepted.

**Week-two tally after Day 10 (A14.1):** Day 6 +0.144370 outside the gate (miss); Days 7, 8,
9 no pair; Day 10 no pair (S65 pending the operator's R77 (ii)). Five days, zero settled pairs
inside the gate. The limiting factor by R72: the sensor closed (first full VPS day, 0 nulls);
**the hand (the venue's gateway) binding**; the registry's 5.2.1 binary is the one
unobserved variable and it is the operator's to fetch.

### A14.2 — the sign-in ACCEPTED on binary 5.2.1 (the operator's act, 06:40:15Z); the cause was the venue's backend change of 2026-10-28

| item | evidence |
|---|---|
| The cause | `GemachDAO/gdex-skill` CHANGELOG: "Every sign-in and trade failed with 403 `SESSION_ORIGIN_DENIED` after backend PR #382 (deployed 2026-10-28)"; fix commit `8d3759b` 2026-10-30 22:32Z; released 5.2.0 (22:44Z) and 5.2.1 (2026-10-31 02:27Z). The record's five refusals (Days 7, 8, 10) are all this. |
| The operator's probe | `ops/gdex_probe_521.sh` (sha256 `93e14b440438ec880d580b0991dc987b0e9a97837305dbb1aa9372f13a8f197c`): npx fetched 5.2.1 into the cache at 06:38:43Z on Node v20.18.0; `gdex_status` → `api ok` twice (06:38:35Z `194d86a8…1cf648`, 06:40:07Z `8827416f…1337c`); **`gdex_connect {accountRef}` at 06:40:15Z → ACCEPTED, sessionAgeMinutes 0** (`probe_5.2.1_connect_20261031T064007Z.json` sha256 `6f15457ca0b8c1e3120cfd9a078a907e40f308f097a32926e0330af84bceba61`). |
| Before it | two `$env:` attempts in the Git Bash `!` prompt fell through to 5.0.0 (06:2xZ): one status, one refresh → the fifth 403 on 5.0.0, the operator's hand, stdio path. |
| What remains the operator's | the `~/.claude.json` pin (`@gemachdao/gdex-mcp-server@5.2.1`) and the session restart (R78); until then the session's own client is on 5.0.0 and R60 is unavailable. |
| Rules | R78 binary of record 5.2.1+; R79 the 30 min / 8 h cookie and the re-sign before the open; S66 holds (no pair today, no pre-registered clock); Node 20.18 stands for Day 11. |
| Chain | flat; nothing submitted. |

**Week-two tally after A14.2:** five days (6–10), zero settled pairs inside the gate; the
hand is unblocked on 5.2.1 as of 06:40:15Z; the next pair is Day 11's under A15 (the
night-before go, the restarted client's `gdex_status` on 5.2.1 quoted, R60 exit, 30 bps
control). Day 10's live line = MISS (no clock was pre-registered); Day 10's build = the
gateway finding and the fix, pinned.

### A15 — R78 satisfied: the restarted session's own client is on 5.2.1 (06:45:16Z); Day 11 pre-registered to the standing rules; the go and clock awaited in the operator's words

| item | evidence |
|---|---|
| The operator's act | `~/.claude.json` gdex args now `["-y", "@gemachdao/gdex-mcp-server@5.2.1"]`; the session restarted (claude.exe PID 27420, 06:44:32Z). |
| The proof | `gdex_status {}` through this session's own MCP client at 06:45:16Z → `api ok`, `sessionAgeMinutes 5` (the probe's 06:40:15Z sign-in, same account store), the two stale `perp_open` ops still `accepted`; `gdex_accounts` the same. The payload has no version field: the process tree (claude.exe 27420 → `npx -y @gemachdao/gdex-mcp-server@5.2.1` 20132 → … → node 29540 serving `_npx/46e894932c43c359/…/dist/index.js`) and that cache directory's `package.json` `"version": "5.2.1"` prove the binary. Pinned: `session_5.2.1_status_20261031T064516Z.json` sha256 `0aeab64e3e85c4603ff46b9038e44f5d62addf03ed32d631b057e726226b26f2`. |
| Also seen | five other claude.exe sessions on this machine run unpinned servers that resolved to the cached 5.0.0 (`npx -y` reused the cache for eleven days) — the mechanism behind the 5.0.0 refusals, not this record's sessions; no action. |
| Chain | 06:48:12Z HL direct: accountValue 19.970509, 0 positions, 0 open orders. Flat; nothing submitted. |
| Rules | R78 satisfied for PID 27420; R80 the process-tree check after any restart; S66 holds for Day 10 (MISS); Day 11 frame: R69a go in A15.1 (S68: none by 23:59Z 11-01 → MISS), R70 C1 random-minute entry (P12 unbuilt), R60 exit with the cookie re-sign named as the untested link, R69c 30 bps, S69 restart rule; DST ends 07:00Z 11-01 (CDT → CST), clocks in Z. |
| What remains the operator's | the go and its window, in their words. |

**Week-two tally after A15:** five days (6–10), zero settled pairs inside the gate; the hand
is unblocked AND the executor's own client is on 5.2.1 as of 06:45:16Z, so R60 is available;
the next pair is Day 11's (2026-11-01) under A15.1 — a C1 control episode at the window's
drawn minute, 30 bps, R60 exit — the moment the go is given. The limiting factor by R72:
the go (a hand-off), then search (P12).

### A15.1 — the go given: window 14:00–15:00Z 2026-11-01 (08:00–09:00 CST); C1 minute drawn = 14:08:00Z; four in-session clocks set

| item | evidence |
|---|---|
| The go, verbatim | "The go is given: open window 14:00Z to 15:00Z 2026-11-01" (the operator, 2026-10-31 06:5xZ). Covers one long 0.00014 BTC open inside the window through this session's client + its R60 close; expires 15:00:00Z unused → MISS. |
| The draw | `random.seed('ef46830e6b00789af206b6f5750cc40b3e1fc0d3'); randrange(60)` → **8** → open at **14:08:00Z = 08:08 CST**; gate ≈ 19:08Z (13:08 CST). DST ends 07:00Z 11-01, so the window is CST. |
| The clocks | one-shots in this session (die with it): `16e00e08` 13:20Z preflight/A15.2; `6e346c56` 14:01Z sign-in + open at 14:08Z/A15.3; backstops `b66225f6` 12:20Z and `e7e2256d` 13:01Z, one hour early on purpose (every job checks `date -u` first). |
| Operator's backstop | alarms at 08:00 CST (session alive?) and 13:08 CST (the gate; hand close by R26 if open). |
| Order | A15.1 → A15.2 (preflight, pushed before the window) → sign-in → open 14:08Z → A15.3 → R60 → A15.4 → run + verify → SCOREBOARD → Standing row → memory. |
| Chain | flat (06:48:12Z); nothing submitted. |

### A16 / P12.0 — the objective restated by the operator (income at a job's level from THIS line); the arithmetic; the program; the marker pre-registered

| item | evidence |
|---|---|
| The objective, verbatim | "I'm telling you now we have to do it with this. It is mandatory and we must use everything from the three interviews to make it happen fast. We can also start with here. PPG is out right now. the holder accounts don't work" (the operator, 2026-10-31 07:0xZ). |
| Mechanism A (own trading) | measured net edge per pair after fees ≈ −60 bps on 11 USD notional (Days 3–5); capital at 1x for 165 USD/day: 82 500 (1 pair × 20 bps), 20 600 (4 × 20), 8 300 (4 × 50); none at today's edge. Order of attack: edge → pairs/day → capital. |
| Mechanism B (fees) | `hl_builder_referral` platform aggregate read 07:1xZ: 59 users, 32 traders, 1.35 M copy vol, 6.03 M order vol, 4 576 USD builder rewards lifetime. Cannot pay a salary in weeks; the 6–12-month line. |
| Mechanism C (leaders) | month top 30: ROI 26–598 %, accounts 6–207 M USD; day leader −500 USD all-time; a month top-10 −18 M all-time. Survivorship; tested for free as family F4, never funded blind. Pinned `hl_top_traders_by_pnl_1793430256616.json`. |
| The program | 1 search first (P12: 24 forks + 2 controls), 2 delete tonight (in-sample replay kills, promotes nothing), 3 reality grades (k = 7 forward days vs both controls), 4 pairs/day before size, 5 dates: 11-06 first read, 11-08/11-13 first candidate, 12-01 first 4-unit week, 165 USD/day not before 2027-Q1 in the good case. |
| Rules | R81 the income row on every push (today **0 USD/day against 165**); R82 build hours to the marker first. Unchanged: daily rule, ladder, no leverage, one attempt, gate, fee line, controls, single writer. |
| P12.0 | F1 funding ≥ p95 against; F2 3σ 15m move with 3× median notional against; F3 24 h breakout with; F4 leader opens ≥ 10 k USD (month top 30, all-time > 0, ≥ 1 M USD, fixed for the week); C0, C1 (seeded by the commit sha); costs 9.32 bps + half-spread (replay: 1.0 bps proxy, disclosed); N = 24, k = 7; S70–S73. |
| Open, the operator's | the target if not 5 000 USD/month; the capital at the first passed rung; F4's filter. |

**Income row (R81), 2026-10-31:** 19.97 USD × 1 pair/day × negative net edge = **0 USD a day against 165**. Forward forks alive: 0 (the marker is unbuilt; P12 starts now).

### P12.1 — the marker built and the in-sample replay run once: F1, F2, F3 DELETED; F4 forward on 16 episodes; the structure costs 20.64 bps an episode and 10.0 of the 18.64 bps fee line is GDEX's builder fee

| item | evidence |
|---|---|
| Built | `marker/marker.py` `acf754f9…1d5f0b`, `replay.py` `0c932a40…444649`, `families.json` `db01aa33…02974` (pinned before the run), `leaders_2026-11-01.json` (28 of 30), funding for 5 coins (40 pages via P11c's tool), 28 leaders' fill histories (47 219 fills); 21 gates; **1088 passed in 34 s**; frozen-path diff empty. |
| Replay (53 days, 6 coins, in-sample, counts for nothing) | gross / net mean bps: **C1 −3.62 / −24.16** (n 316); F1 −3.96 / −24.29 (879) **DELETED**; F2 −8.33 / −28.93 (323) **DELETED**; F3 −17.84 / −38.58 (516) **DELETED**; F4 +22.46 / +2.04 (16) KEEP forward, not a reading. Seed `c6942308…e380db`. Rows `cfd300ed…71d947`, summary `25602726…ea1e2f`. |
| S70 | corrected to C1's GROSS mean: −3.62 within 2σ/√n 14.20 → the harness is read. |
| The finding | 20.64 bps an episode before any entry; stop-first 63–79 %; **builderFee = 5.00 bps/leg of the 9.32** (pinned live fills: fee 0.010433, builderFee 0.005597 on 11.20 USD) → GDEX takes 10.0 of 18.64 bps per pair; HL direct taker ≈ 8.64, maker ≈ 3. |
| Rules | R83 the venue question (the operator's words; nothing changes until then; Day 11 runs on GDEX per A15.1); R84 deletions bind for the week; R85 N = 6 → k = 5. |
| Next | P12.2 `forward.py` on the VPS beside the tape (the operator installs); first forward day = the rest of 2026-11-01, recorded as partial. |

**Income row (R81), 2026-10-31 after P12.1:** 19.97 USD × 1 pair/day × no measured net edge = **0 USD a day against 165**. Forward forks alive from 11-01: 6 (F4 × 6 coins) + 2 controls; k = 5. Families killed tonight: 3 of 4.

### P12.2 — the forward marker built and smoke-tested; the VPS install is the operator's act

| item | evidence |
|---|---|
| Built | `marker/forward.py` `6fd373b8…681c76`; F4 + C1 only (R84); entries only on a FRESH tape (the smoke tick's stale-tape entry defect found and fixed); `signals_`/`marks_`/`l2book/` pins; 23 gates; **1090 passed**. |
| Smoke tick | against the pulled 10-30 tape: 28 leaders polled, today voided (S72), no entry; `C1_missed` recorded for the minute that passed stale. |
| Install (operator) | `SEED=<P12.2 sha> bash rights_events/fixtures/agent_record/ops/poo_marker_vps.sh` (`90c3550a…`); pull `ops/poo_marker_pull.sh` (`e1352715…`). |
| First forward day | the rest of 2026-11-01, PARTIAL; k = 5 counts from the first full day. S74, S75 added. |

**Income row (R81), 2026-10-31 after P12.2:** 0 USD a day against 165; forward forks alive 6 + 2 controls once the unit is live; the operator's install is the next act.

### A16.1 / P12.2.1 — the target confirmed (5 000 USD a month); the forward marker LIVE on the VPS

| item | evidence |
|---|---|
| The target | "Yes the monthly target for me is $5,000 USD" (the operator, 07:2xZ) → R81 denominator 165 USD/day. |
| The install (on the operator's word) | `poo-marker.service` active, MainPID 1198200, 07:28:55Z; four deployed shas = the repo's (forward.py `6fd373b8…81c76`); seed `37ee0a55…c42ad`; first tick: tape fresh, both day files read to the end, 28 leaders polled, no void, no signal yet. Script defect (apostrophe in the usage message) fixed and committed. |
| The alarms | Google Calendar refused the executor (no permission); the operator sets 08:00 and 13:08 CST on their own device. |
| Days | 2026-10-31 = PARTIAL forward day from 07:29Z; 2026-11-01 = first FULL day; k = 5 → earliest candidate 2026-11-05. |
| Open | the capital at the first passed rung; R83 (GDEX vs HyperLiquid direct). |

**Income row (R81), 2026-10-31 after A16.1:** 19.97 USD × 1 pair/day × no measured net edge = **0 USD a day against 165** (the target now the operator's number). Forward forks alive: 6 + 2 controls, LIVE since 07:28:55Z.

### A17 / P13 — Day 11 MISS recorded; the operator away for the week; the automated day built (VPS → GitHub channel, frozen-marker reader, cloud routine); the venue leg only with a hand

| item | evidence |
|---|---|
| Day 11 (11-01) | MISS — the go expired unused; the clocks died with their session (R65); flat; fifth day with zero settled pairs, same stage each time (no hand at the gate). |
| The hand's host | 16 Wi-Fi drops in 14 days, 12 not rejoined for 1–19 h; power/adapter settings changed; watchdog written; task registration and Remote Control = the operator's acts. |
| The channel | `vps/poo-files` orphan branch, hourly :07 cron on the VPS (`ops/poo_publish_vps.sh` `51db6c2a…21a6`); first pushes 8361749, f1e402e; both services active at 01:34Z. |
| The reader | `ops/poo_forward_read.py`, offline, frozen marker imported by path; gates S76–S80 (+1) → 6 passed; **suite 1096 passed in 50.94 s**; frozen shas unchanged. |
| The routine | `ops/POO_DAILY.md`, daily 00:40Z, model claude-opus-5-5, writ R87; sensor check every 6 h; A17.1 = its first run on 11-01. |
| 11-01 through the reader (health only) | 59 episodes, 44 stop / 15 gate, 4 036 F4 signals, all forks net-negative, F4:BTC gross +9.24 / net −9.53 on 6; run 0 of k = 5 everywhere; nothing void; funding 0 at write time (disclosed). |
| Rules / STOPs | R86 channel, R87 writ, R88 standing go; S81 push/branch, S82 two sensor alerts void the week. |

**Income row (R81), 2026-11-02 after A17:** 0 USD a day against 165. Forward forks alive 6 + 2 controls, first full day on the branch. Nothing on the chain.

| The first run (01:44–01:47Z) | Pipeline held to the push: gates, channel, health, reader, pins all good. Push refused 403 (Claude GitHub App not installed for the repo); Gmail "Precondition check failed"; phone notification delivered. A17.1 (ebef9df2) lost with the container; re-run after the operator installs the app. Two protocol defects fixed (git archive from the root; frozen paths). |

| The decision (01:5xZ) | "we'll let everything run without github for right now" -> READ-AND-REPORT mode this week: the routine reads, pins, commits locally, puts the full amendment in its run log, notifies the phone; subject carries READ, UNPUSHED (replay pending); the laptop replays each A17.<j> onto the branch later from the same channel files. Not DONE under rule 8 until replayed. |

### A17.1 — Day 11 (2026-11-01) read: every fork net-negative, run 0 of k = 5; live leg MISS; READ, UNPUSHED (replay pending)

| item | evidence |
|---|---|
| Preflight | HEAD `8d12d8f7`; frozen shas hold (marker `acf754f9…`, forward `6fd373b8…`, families `db01aa33…`); **29 passed**. |
| Channel | `vps/poo-files` `5fb508f8`; 15/15 shas match; manifest 02:07:02Z, both services active, tape 3 s fresh, no void day → health holds. |
| 11-01 reading | 59 episodes, 44 stop-first, 4 036 F4 signals; every fork net-negative; best F4:BTC +9.24 gross / −9.53 net on 6; sum −2 060.4 bps; cost 18.7–21.1 bps an episode; funding excluded (API unreachable). |
| Pass line | run 0 of k = 5 on all six F4 forks; earliest candidate 2026-11-05. |
| Pins | marks `42331680…`, signals `bc5dfd3b…` (= the first run's), manifest `d634bae7…`, marker_state `236f3f3f…`. |
| Live leg | Day 11 (2026-11-01): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-02 after A17.1:** 0 USD a day against 165. Forward forks alive 6 + 2 controls; 1 full forward day. Nothing on the chain. Not DONE until replayed (push refused by design this week).

| The GitHub App (02:11Z, on the operator's authorization) | Installed for the one repository (installation 177678167); the routine's third run PUSHED A17.1 = 1cd28590 -> Day 11 DONE; its "READ, UNPUSHED" label superseded; Gmail still refuses (operator reconnects); Docs connector not surfaced; next fire 00:40Z 11-03. |

### A17.2 — Day 12 (2026-11-02) read: sum −948.8 bps on 79 episodes; F4:NEAR +15.59 net on 8, run 1 of k = 5; Day 11's file gained a late episode; live leg MISS

| item | evidence |
|---|---|
| Preflight | HEAD `ad209e06`; frozen shas hold (marker `acf754f9…`, forward `6fd373b8…`, families `db01aa33…`); **29 passed**. |
| Channel | `vps/poo-files` `c6134aa3`; 17/17 shas match; manifest 00:07:02Z, both services active, tape 3 s fresh, no void day → health holds. |
| 11-02 reading | 79 episodes, 65 stop-first, 11 047 F4 signals; 9 of 11 rows net-negative; positive: F4:NEAR +35.26 gross / +15.59 net on 8 and C1:BTC +30.70 on 1; sum −948.8 bps; cost 18.75–21.13 bps an episode; funding excluded (API unreachable); 6 episodes from 11-02 still open. |
| Pass line (11-01, 11-02) | F4:NEAR run 1, the rest 0, of k = 5; no 2σ clause clears (2σ/√n 24–68 bps); earliest candidate F4:NEAR 2026-11-06, others 2026-11-07. |
| Day 11 moved | `marks_2026-11-01.jsonl` `42331680…` (59 rows, A17.1's pin) → `ed0698e5…` (60 rows): one F4:SOL episode appended at close, net +169.55; Day 11 sum now −1 890.9; runs unchanged. |
| Pins | marks `f246094a…`, signals `ed5cbb4c…`, manifest `8906153a…`, marker_state `6de4d467…`, marks 11-01 as read `ed0698e5…`. |
| Live leg | Day 12 (2026-11-02): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-03 after A17.2:** 0 USD a day against 165. Forward forks alive 6 + 2 controls; 2 full forward days. Nothing on the chain.

### A18 — PREREG: the arena (Proof of Outcome for any address), the founder's document, the fills tape

| item | evidence |
|---|---|
| Preflight | HEAD `e7c3d3b` = origin; frozen shas hold; **1096 passed**; channel `1aab5d4` 18/18, health holds. |
| Written before code | this amendment + `SETTLED.md` (DRAFT, R89) in their own commit; P14 code, A18.1 captures, A18.2 run and page follow in later commits. |
| Rules | R89 settled outcome; R90 verifier with pages verbatim and coverage FULL/PARTIAL/NONE; R91 one table, one row type, ranked on FULL rows only, out of sample; R92 cohorts (10-25 payload, 80 addresses; fresh payload today); R93 the fills tape on the VPS; R94 R72 answers question 1; R95 honeypot gate; R96 reasoning never graded; R97 strategist and distillation deferred with conditions. |
| Known answer | the operator's four pairs by closedPnl − fee: −0.023876, −0.078637, −0.067163, +0.144370; cohort-1 window row: realized 0.144370, funding −0.003224, net 0.141146. |
| Measured tonight | `userFillsByTime`: ≤ 2 000 fills a page, only the 10 000 most recent available; rank-1 week trader = 2 000 fills per 1.8 h; 5 of the first 12 addresses serve zero fills in 8 days. |
| STOPs | S83–S86 added. |

**Income row (R81), 2026-11-03 after A18:** 0 USD a day against 165. Nothing on the chain.

### P14 — the arena's code: adapter, runner, capture tool, tape builder, the VPS fills tape, the protocol lines (A18 R90–R96)

| item | evidence |
|---|---|
| Adapter | `rights_events/adapters/agent_arena.py`: boards event (self_asserted), one settled event per address by SETTLED.md's arithmetic, coverage FULL/PARTIAL/NONE, the ranking (FULL rows only); pure, no clock, no network, no reasoning as input. |
| Runner | `rights_events/agent_arena.py`: pages read byte-for-byte from gzip, sha-checked (S84 → REFUSED row), RECORD row from the operator's own pages + reloaded run files, PAPER rows from pinned marks, one run file, `--verify`, the arena rendered as json/md/html with one chart per cohort and one for the operator. |
| Capture tools | `arena/capture_arena_from_hl.py` (network: boards + paged fills/funding, one HTTP body a line, gzip mtime 0); `arena/arena_capture_from_tape.py` (offline: the VPS tape's pages → the same capture schema). |
| The fills tape | `ops/arena_fills_tape.py` (hourly, paged, append-only, budgeted), `ops/arena_tape_vps.sh` (systemd service + timer at :20, cohort files), `ops/poo_publish_vps.sh` now publishes `arena/`. |
| Protocol | POO_DAILY.md: question 1 by R72's order (R94); step 3b the arena from the channel, VOID after 2 h (S85). |
| Gates | `tests/test_agent_record_arena.py`: 9 (founder's arithmetic, coverage, window after observation, ranking, determinism, honeypot page, honeypot run file, end to end, R96). Full suite **1105 passed in 36.28 s**. |
| Smoke | the real path on 3 cohort addresses + the operator: `AGENT-RECORD ARENA RUN: OK`, C1–C7 PASS. |

**Income row (R81), 2026-11-03 after P14:** 0 USD a day against 165. Nothing on the chain.

### A18.1 — the arena's captures pinned: cohort 1 (80 + operator, 163 files, 217 285 fills served), cohort 2 (69 addresses, window not started)

| item | evidence |
|---|---|
| Cohort 1 | capture `1471de78…`, 163 files / 14.7 MB, 81 rows, 0 errors; served: 49 addresses zero fills, 18 at the 10 000 horizon, 14 some. |
| Cohort 2 | payload `0cd4bb5f…` observed 07:29:49Z, 69 addresses, window 11-04 … 11-10; capture `19c1cc1f…`. |
| Known answer corrected | the operator's cohort-1 window row is 4 fills: realized 0.077207, funding −0.003674, net 0.073533 (A18 used a 10-27 start; not edited). |
| Not done | the VPS fills tape (operator's act; classifier refused the remote write). |

**Income row (R81), after A18.1:** 0 USD a day against 165.

### A18.2 — THE ARENA run: cohort 1 graded (8 FULL / 23 PARTIAL / 49 NONE / 0 REFUSED), the operator's RECORD row 0.073533 USD, the page public, suite 1121

| gate | evidence |
|---|---|
| Prereg before code | A18 `62c3acb` → P14 `bcae40c` → A18.1 `15a9659` → this. |
| Pins before gates | A18.1 pinned 163 + 2 files; `tests/test_agent_record_arena_pins.py` 16 gates on them and on this run's outputs. |
| Run and verify | cohort 1: 83 events, root `dda593db…`, C1–C7 PASS, `--verify` OK; cohort 2: 2 events, root `3e23db83…`. |
| The reading | FULL 8 (median net 3 937.15 USD, 6 of 8 positive; ranks 2, 3, 5 positive only through funding), PARTIAL 23, NONE 49; RECORD 4 fills, realized 0.077207, funding −0.003674, net 0.073533 (= the corrected known answer). |
| Suite | **1121 passed in 37.82 s**. |
| Public page | https://claude.ai/artifact/JHvvyjwNJXBVsRxatXKqHd (share from its menu); inputs and page on the branch under `arena/`. |
| Not done | the VPS fills tape (operator's act); SETTLED.md ratification (operator's act). |

**Income row (R81), 2026-11-03 after A18.2:** 0 USD a day against 165. Nothing on the chain.

### A17.3 — Day 13 (2026-11-03) read: 72 episodes, −2 259.9 bps; F4:BTC and F4:SOL run 1, F4:NEAR's run broke; R72: the hand; live leg MISS

| gate | evidence |
|---|---|
| Preflight | HEAD `61c76f09`; frozen marker/forward/families shas hold; 29 passed (23 + 6). |
| Channel | `vps/poo-files` `0d84d8c3`; 20 files sha-equal to the manifest; health holds (manifest 34 min old, tape 4 s behind it, void_days []). |
| Day 13 | 72 episodes, 59 stop-first, sum −2 259.9 bps (F4 −2 074.8, C1 −185.1); F4:BTC +33.04 net on 4 and F4:SOL +9.44 on 6 beat C0 and C1; funding not applied (API unreachable). |
| Pass line (11-01 … 11-03) | runs: BTC 1, SOL 1, ETH/HYPE/NEAR/ZEC 0; no 2σ clause clears; no candidate; earliest candidate 2026-11-07. |
| Late closes | Day 12's file 79 → 85 rows (prefix-equal), sum −948.8 → −859.0; pinned as `marks_2026-11-02_as_read_2026-11-04.jsonl`. |
| Live leg | Day 13 (2026-11-03): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-04 after A17.3:** 0 USD a day against 165. Nothing on the chain.

### A19 — PREREG: the grader re-derives its own frame (R98–R101, S87–S89); written before code

| gate | evidence |
|---|---|
| Preflight | HEAD `83ff1ff` = origin; frozen marker/forward/families shas hold; arena gates 25 passed. |
| Prereg before code | this amendment in its own commit; R98 cohort from the payload bytes, R99 window from the cohort date, R100 payload sha inside `build()`, R101 the boundary; known answers for six planted captures. |
| The review | dates table: cohort 1 on time, R72 on time, the fills tape LATE 1 day (operator's command, classifier refused twice), first candidate ≥ 11-07, cohort 2 at risk until the tape. |

**Income row (R81), 2026-11-04 after A19:** 0 USD a day against 165. Nothing on the chain.

### A19.1 — the frame gates run: six planted captures refused whole, nothing committed moved, suite 1136

| gate | evidence |
|---|---|
| Prereg before code | A19 `ebc6ce8` → P15 `fb33cf9` → this. |
| Known answers | all met: S87 ×3 (planted, changed figure, reordered), S88 ×4 (moved, shortened, 8 days on a later cohort, flag), S89 ×2 (byte changed, payload missing); R101 boundary as stated; CLI REFUSED, no run file. |
| Nothing moved | cohort 2 run bytes `cmp`-equal; cohort 1 by the pins gate; 11 pins unchanged; no rendered page touched. |
| On the real capture | a 70th address planted into cohort 2's capture → `REFUSED WHOLE: S87: 70 addresses declared, 69 derived from the payload`. |
| Suite | **1136 passed in 64.43 s** (+15). |
| Not done | the VPS fills tape (operator's command, classifier refused twice); SETTLED.md ratification. |

**Income row (R81), 2026-11-04 after A19.1:** 0 USD a day against 165. Nothing on the chain.

### A20 — PREREG: the leader screen (R102–R104, S90–S92); known answer: cohort 1 selects zero; written before code

| gate | evidence |
|---|---|
| Preflight | HEAD `1d7b223` = origin; frozen shas hold; the fills tape live on the VPS at 05:26Z (first cycle 219 pages). |
| Prereg before code | nine criteria A–I with thresholds; the eight FULL rows' failing criteria named; the PARTIAL rows fail A. |
| What a selection buys | a PAPER copy fork on the next window by a later amendment, with controls, at an independent tape's mid after a stated latency; never live. |

**Income row (R81), 2026-11-04 after A20:** 0 USD a day against 165. Nothing on the chain.

### A21 — PREREG: the population ledger with retirement (R105–R107, S93–S95); written before any fork can trigger it

| gate | evidence |
|---|---|
| Preflight | HEAD `99c1046` (P16); frozen shas hold; suite 1146. |
| Prereg before code | statuses ALIVE / CANDIDATE / PROMOTED / RETIRED by rule; retirement = mean + 2σ/√n below both controls after 7 days, sticky; promotion only by amendment; the slot refilled only by prereg. |
| Known answer | as of 11-03: 6 ALIVE, 0 candidate, 0 retired; runs BTC 1, SOL 1, others 0; earliest retirement read 2026-11-08. |

**Income row (R81), 2026-11-04 after A21:** 0 USD a day against 165. Nothing on the chain.

### A18.3 — the fills tape live and on the channel; the pipeline proven on real pages

| gate | evidence |
|---|---|
| Deploy | operator-authorized 05:18Z; first cycle 05:19–05:26Z, 219 pages, timer active. |
| Channel | `8793ee7` 06:07Z; 144 arena files, 0 sha mismatches; 19 of 70 addresses with fills in the first 5 h; 164 239 fills served; the window's start caught (first fill 00:00:04Z). |
| Dry run | builder → grader on the real pages: 72 events, C1–C7 PASS, 11 FULL / 8 PARTIAL / 50 NONE at 5 h; nothing committed. |
| Finding | F1: tape coverage by page continuity, for a later amendment. |

### A20.1 — the leader screen run: 0 selected of 80; letters pinned; A20's hand letters corrected

| gate | evidence |
|---|---|
| Prereg before code | A20 `2b8c818` → P16 `99c1046` → this. |
| Result | SELECTED 0 / REFUSED 80; pins `cf810f26…` `fdb495a3…`; rank 1 fails D G H. |
| Correction | six rows' letter sets differ from A20's hand reading (fill days vs entry days; settled daily nets); the verdict holds; A20 not edited. |
| Suite | 1146 at P16. |

### A21.1 — the population ledger as of 11-03: 6 ALIVE / 0 / 0 / 0, the known answer exactly

| gate | evidence |
|---|---|
| Prereg before code | A21 `e394b32` → P17 `5ea5dff` → this. |
| Result | pins `bd3d23c8…` `ee2a77ba…`; runs BTC 1, SOL 1; every pooled mean negative; earliest retirement read 2026-11-08. |
| Suite | **1153 passed**. |

**Income row (R81), 2026-11-04 after A21.1:** 0 USD a day against 165. Nothing on the chain.

### A22 — SETTLED.md ratified; sha frozen; decisions traced to the three transcripts (R108)

| gate | evidence |
|---|---|
| The act | the operator's words on the last line, dated 2026-11-04; nothing else changed. |
| Frozen | sha256 `c6b590de…` in `tests/test_agent_record_settled.py` (3 gates: the sha, the ratified last line, the grader's arithmetic = the document's). |
| Traced | Schulman (the objective is the human job), Musk (the founder writes it, the machine never edits it), Brown (fix what the grader grades against). |

**Income row (R81), 2026-11-04 after A22:** 0 USD a day against 165. Nothing on the chain.

### A17.4 — POO SENSOR: the channel stopped at 11-04 20:07Z; Day 14 read as published (81 episodes, −1 803.7 bps) and VOID by health; Day 13 re-read −957.4; F4:NEAR run 3, F4:SOL run 2; arena VOID; R72: the sensor; live leg MISS

| gate | evidence |
|---|---|
| Preflight | HEAD `8dc6de35`; frozen marker/forward/families shas hold; 29 passed (23 + 6). |
| Channel | `vps/poo-files` `287374eb` (20:08:57Z); 165 files sha-equal to the manifest; **health FAILS**: manifest 4 h 34 min old at the read; last tape row 274 min old; 15 null-mid rows near :20 hourly since 06:20Z. |
| Day 14 (partial, VOID) | 81 episodes to 20:07Z, 72 stop-first, sum −1 803.7 bps (F4 −1 551.2, C1 −252.5); F4:NEAR +108.07 on 6 and F4:SOL +8.33 on 8 beat C0 and C1; 4 episodes open at the last publish; funding not applied (API unreachable). |
| Late closes | Day 13's file 72 → 79 rows (prefix-equal), sum −2 259.9 → −957.4; F4:NEAR's 11-03 −54.10 → +35.06 (its run did not break); pinned as `marks_2026-11-03_as_read_2026-11-05.jsonl`. |
| Ledger / arena | ledger 11-04 `9cd8c989…`: 6 ALIVE, 0 candidate; runs NEAR 3, SOL 2, others 0; earliest candidate read 2026-11-07. Arena day VOID (S85): newest page 19:23:50Z, 5 h 17 min old; graded nothing. |
| Live leg | Day 14 (2026-11-04): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-05 after A17.4:** 0 USD a day against 165. Nothing on the chain.

### A17.5 — POO SENSOR, second day: the channel silent since 11-04 20:08:57Z; Day 15 (11-05) has no files, 0 episodes, VOID; nothing moved since A17.4; reader runs 0 on the empty day, ledger keeps NEAR 3 / SOL 2; arena VOID; R72: the sensor; live leg MISS

| gate | evidence |
|---|---|
| Preflight | HEAD `d75a8ad6`; frozen marker/forward/families shas hold; 29 passed (23 + 6). |
| Channel | `vps/poo-files` `287374eb` (unchanged since A17.4); 165 files sha-equal to the manifest; **health FAILS**: manifest 28 h 34 min old; last tape row 1 714 min old; no 11-05 tape, marks or signals. |
| Day 15 (VOID) | 0 episodes; nothing to pin but `manifest_2026-11-05.json` `6f1211eb…` and `marker_state_2026-11-05.json` `7a53e1b6…` (byte-equal to 11-04's); funding not applied (API unreachable). |
| Runs | reader (11-05 counted empty): every run 0; ledger 11-05 `7f01e6de…` (11-05 absent): 6 ALIVE, 0 candidate, NEAR 3, SOL 2. Both recorded; no rule chosen. |
| Arena | VOID (S85): newest page 11-04 19:23:50Z, 29 h 17 min old; graded nothing. |
| Live leg | Day 15 (2026-11-05): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-06 after A17.5:** 0 USD a day against 165. Nothing on the chain.

### A17.6 — POO SENSOR, third day: the channel silent since 11-04 20:08:57Z; Day 16 (11-06) has no files, 0 episodes, VOID; nothing moved since A17.4; reader runs 0, ledger keeps NEAR 3 / SOL 2; arena VOID; R72: the sensor; live leg MISS; Week-two review

| gate | evidence |
|---|---|
| Preflight | HEAD `22d91909`; frozen marker/forward/families shas hold; 29 passed (23 + 6). |
| Channel | `vps/poo-files` `287374eb` (unchanged since A17.4); 165 files sha-equal to the manifest; **health FAILS**: manifest 52 h 34 min old; last tape row 3 154 min old; no 11-05 or 11-06 tape, marks or signals. |
| Day 16 (VOID) | 0 episodes; nothing to pin but `manifest_2026-11-06.json` `6f1211eb…` and `marker_state_2026-11-06.json` `7a53e1b6…` (byte-equal to 11-04's and 11-05's); funding not applied (API unreachable). |
| Runs | reader (11-05, 11-06 counted empty): every run 0; ledger 11-06 `20477871…` (both absent): 6 ALIVE, 0 candidate, NEAR 3, SOL 2. Both recorded; no rule chosen. |
| Arena | VOID (S85): newest page 11-04 19:23:50Z, 53 h 17 min old; cohort 2 three days in, graded nothing. |
| Live leg | Day 16 (2026-11-06): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Week two:** limiting factor the sensor; no 50th-percentile candidate date can be stated (F4:NEAR's 2σ clause needs ≈ 21 more observed days if its mean held); settled live pairs 0.

**Income row (R81), 2026-11-07 after A17.6:** 0 USD a day against 165. Nothing on the chain.

### A17.7 — the sensor's cause found (GitHub 100 MB limit from 11-04 21:07Z, then the VPS disk at 100 %); the publish repo rebuilt on the operator's word; tape and marker alive again; the push still rejected by two oversize arena pages (rule = A17.8, the operator's); preflight: suite 1155 + 1 failing known-answer gate (ledger as of 11-03 moved under R105)

| gate | evidence |
|---|---|
| Preflight | HEAD `2c2ddd4e`; frozen marker/forward/families/SETTLED shas hold; full suite **1155 passed, 1 failed** (`test_known_answer_as_of_2026_11_03`: F4:NEAR run 2 ≠ 0, the 11-05 re-pin of 11-03 under R105). |
| Cause | stage 1 `publish.log` l.102: page 104.34 MB > 100 MB, `GH001`, push declined from 11-04 21:07Z; stage 2 disk 52 G / 0 free at 11-06 ~08:03Z, `.git` 5.4 GB, stale `index.lock`; ENOSPC ×172 (tape) ×285 (marker); restarts 5 588 / 2 914. |
| The act | operator: "execute … 1. Rebuild the publish repo"; `rm -rf .git` → shallow child of `287374e` (history kept, no force-push); 0 → 2.8 GB free; `poo-tape`, `poo-marker` active 03:08Z; nothing else deleted or restarted. |
| Result | cron 03:07Z committed `9574821` (158 files) and was declined again: 326.83 MB + 201.19 MB pages; `origin/vps/poo-files` still `287374e`; the VPS holds marks 11-05 (101 rows), 11-06 (62), 11-07 (4). |
| Open | A17.8 the publisher's oversize rule (a / b / c put to the operator); the R105 as-of rule or the gate (i / ii); the go for Day 17. |

**Income row (R81), 2026-11-07 after A17.7:** 0 USD a day against 165. Nothing on the chain.

### A23 / P19 / A23.1 — a ledger's points never move (R105 amended): the ledger as of 11-03 is A21.1's again; suite 1166 / 0

| gate | evidence |
|---|---|
| Prereg before code | A23 `272d337` → P19 `0a22a83` → this. |
| Rule | a ledger as of D reads each day's newest reading pinned by D + 1; a later re-pin enters later ledgers only (R105 amended; R112 gates are never rewritten to follow a reading). |
| Known answers | 11-03: readings `as_read_11-03` / `as_read_11-04` / `marks_11-03`, NEAR run 0, `.json` + `.md` byte for byte (A21.1's pins hold); 11-04 … 11-06: the routine's readings, NEAR 3 / SOL 2, markdown byte-equal; F2 (float last digits across interpreters) recorded. |
| Gates | ledger file 9 passed; A21's newest-reading gate amended with the rule (old assertion quoted in A23.1); **full suite 1166 passed, 0 failed**. |

**Income row (R81), 2026-11-07 after A23.1:** 0 USD a day against 165. Nothing on the chain.

### A17.8 / P18 / A17.8.1 — the channel carries the arena's pages in parts; GitHub accepts; the channel is back

| gate | evidence |
|---|---|
| Prereg before code | A17.8 `c377512` → P18 `e28c9bd` → this. |
| Rule | R109 line-complete parts ≤ 8 MiB, raw pages out of the tree; R110 the reader joins (byte-identical capture proven); R111 housekeeping; S96. |
| Known answers | 275 parts for 140 page files, largest 8 387 065 bytes, 309 manifest files, **0 sha mismatches** from the laptop; health active ×3; reader on the real parts: 70 rows, 5 022 fills pages, 3 134 780 fills, first page sha = the index's. |
| The push | a single ≈ 590 MB push is dropped by GitHub mid-transfer (finding); the catch-up went in 12 commits of ≤ 25 parts, all accepted: `69f8da4` … `c395d8f` by 04:41:17Z (19 min before the 50th-percentile 05:00Z). |
| Hourly | the 05:07Z cron, unattended: `84d1cb1` pushed 05:10:03Z, 142 tail parts + 7 files, `.git` +21 MB for the hour. |
| Finding | F3: 11 page files carry one glued torn line each from the full-disk hours; 14 pages recoverable by index suffix → A24. |
| Suite | at P18 1162 + 8; at A23.1 **1166 / 0**. |

**Income row (R81), 2026-11-07 after A17.8.1:** 0 USD a day against 165. Nothing on the chain.

### A24 / P20 / A24.1 — coverage by continuity; cohort 2's first graded read (as of 11-06): FULL 27 / PARTIAL 1 / NONE 41 / REFUSED 0

| gate | evidence |
|---|---|
| Prereg before code | A24 `a67a438` → P20 `a0e6c5f` → this. |
| Rule | R113 a page is a line or the index-pinned suffix of a glued torn line (S97 otherwise); R114 tape-sourced rows graded on measured continuity (capped cycles, post-cap gap vs the address's own largest gap), API-sourced rows on A18's rules. |
| Known answers | 8 910 pages aligned = the index, 14 recovered, 0 dropped; the one PARTIAL = the heaviest address, 15 capped of 58, 28 827 s vs 1 458 s; the next two heaviest FULL; cohort 1's pins unedited. |
| The read | capture `9e62c2db…` (70 rows, 5 031 fills pages, 3 152 780 fills), run `b813b46d…` C1–C7 PASS, `--verify` OK (72 events, root `94c7a5b…`); median FULL net 270 305.76 USD, 23/27 positive; RECORD row NONE, 0 fills. |
| Disclosed | one read as of 11-06 with per-day nets in every row, no back-dated run files; F4: the 226 MB of pinned gz pages are not on this branch (bytes = the channel's parts at `c395d8f`; rebuild documented), the operator decides A25. |
| Suite | pins gates 4 (`test_agent_record_arena_pins_c2.py`); **full suite 1180 passed, 0 failed**. |

**Income row (R81), 2026-11-07 after A24.1:** 0 USD a day against 165. Nothing on the chain.

### A17.10 — Day 17 (2026-11-07): the reader refuses the day (torn lines, void rows); cohort 2 as of 11-07 FULL 27 / PARTIAL 1 / NONE 41; ledger six ALIVE, F4:SOL run 3/5; live leg MISS

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `57b2f85`; frozen shas hold; 29 passed (23 + 6). |
| Channel | `fd07d9b`, 324 files, 0 sha mismatches; health holds (manifest 33 min old, tape and marker active, `void_days` ["2026-11-06"]); three 45-min tape holes 11-07 00:22Z → 03:07Z; marker wrote three S72 void rows into 11-07's marks. |
| Reader | **exit 1, no reading**: JSONDecodeError on `marks_2026-11-06` line 40; also torn `signals_2026-11-07` lines 41/120/204 and `KeyError: 'family'` on the void rows. Code not fixed, no day dropped. Disclosed outside the reader: 40 episodes on 11-07, sum −434.2 bps (funding excluded). |
| Arena | capture `8bfb3abd…` (70 rows, 11 801 pages, 14 recovered), run `9c4ca046…` C1–C7 PASS, `--verify` OK (root `e0306f0e…`); FULL 27 / PARTIAL 1 / NONE 41 / REFUSED 0; RECORD row NONE, 0 fills. |
| Ledger | as of 11-07 (`d9d673c0…`): 6 ALIVE, 0 CANDIDATE; runs SOL 3, HYPE 1, NEAR 0 (from 3), others 0; 11-05/11-06 unpinned. |
| Live leg | Day 17 (2026-11-07): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-08 after A17.10:** 0 USD a day against 165. Nothing on the chain.

### A26 / P21 / A26.1 — torn lines and void days by rule; Days 15–17 read and pinned as served; 11-06 and 11-07 VOID by the marker's own mark; pass line over 11-01 … 11-05: F4:SOL run 3/5, no candidate

| gate | evidence |
|---|---|
| Prereg before code | A26 `d00d999` (rules R115–R117, S98, known answers measured on the channel at `8ac89a3`) → P21 `292e009` → this. |
| Rule | R115 a day-file line is a row, the row-suffix of a glued torn line (fragment counted, its row lost, never reconstructed) or an in-flight tail, else S98 refuses the file; R116 a day the marker voided (S72 mark) is disclosed and counted for nothing (reader now; ledgers as of 2026-11-08 on); R117 a pin dated ≥ 11-08 enters only the ledgers from its date. |
| Known answers | 19 glued lines (marks 11-06 line 40; signals 11-06 ×15; signals 11-07 ×3) all read as the row behind the fragment, 0 in-flight, 0 refusals; VOID = 11-06 (1 mark), 11-07 (3 marks); Day 15: 101 episodes, sum −1 958.5 bps, F4:SOL +143.9 on 15; pass line 11-01 … 11-05: F4:SOL run 3/5 (mean +3.27, 2σ/√n 32.54, n 51), every other fork run 0, no candidate; `ledger("2026-11-07")` = A17.10's markdown byte for byte. |
| Pins | `marks_2026-11-05_as_read_2026-11-08` `603bb6e0…`, `marks_2026-11-06_as_read_2026-11-08` `f321c94e…`, `marks_2026-11-07_as_read_2026-11-08` `6e4a56d6…` (48 lines: 45 + 3 void), `signals_2026-11-05` `82ae16e4…`, `signals_2026-11-06` `6467375e…`; channel bytes unchanged. |
| Disclosed | 11-06: 61 episodes −2 137.5 bps, one lost episode (F4:BTC head), counted for nothing; 11-07: 45 episodes −362.4 bps (5 closed after the routine's pin), counted for nothing; the as-of-11-07 ledger stands as plotted (counted a voided day); F1 `marks_2026-11-04` 97 lines on the channel vs 81 pinned, not re-pinned tonight. |
| Suite | A23's synthetic re-pin gate moved into A23's date domain (original lines quoted, assertions unchanged); + 11 + 8 gates; **full suite 1198 passed, 0 failed**. |
| Live leg | Day 18 (2026-11-08) not opened; no go in the operator's words (R88); flat. |

**Income row (R81), 2026-11-08 after A26.1:** 0 USD a day against 165. Nothing on the chain.

### A27 / A27.1 — the four open items decided on the three transcripts; 11-04 re-pinned whole (97 rows); A25 dated 2026-11-11; the go stays the operator's; the routine left alone

| gate | evidence |
|---|---|
| Prereg before the act | A27 `d9145ef` (the verdicts, each traced to Brown, Musk and the panel by file and timestamp) → this. |
| (1) 11-04 re-pin | `vps/marks_2026-11-04_as_read_2026-11-08.jsonl` `e973d784…`, 97 rows (16 late, 0 void, 0 torn); the 81-row pin untouched and its exact prefix; as-of-11-07 ledger byte-identical (R117); as of 11-08: F4:SOL +3.55 on 53 run 3/5, F4:NEAR +18.61 on 32, no candidate. |
| (2) A25 | archive cohort 2's pages once on the record branch on 2026-11-11 after the full-window grade (gz, split under 90 MB with per-part shas, pushes of ≤ 25 files, decompressed shas = the capture's pins); until then the channel sha is the pointer. Measured: 296 parts, 1 280.8 MB raw on the channel; 11 801 pages, 1 251.3 MB pinned as of 11-07. |
| (3) live leg | the transcripts do not give the go (Schulman 15:47: defining the objective is the human's job; the operator's seventh rule); it stays R88's written word; Day 18 not opened; flat. |
| (4) routine | left alone (Musk 2:15:14: no advance preparation); the 00:40Z 11-09 run is the first under R116; its reading or refusal is A17.11. |
| Suite | the A26.1 pins gate amended with its old line quoted; **full suite 1199 passed, 0 failed**. |

**Income row (R81), 2026-11-08 after A27.1:** 0 USD a day against 165. Nothing on the chain.

### A28 / P22 / A28.1 — THE COPIER'S GRADE: one machine-readable row a day for every address on the boards; cohort 2026-10-25 KEEP 7 / DROP 51 / UNDECIDED 23, cohort 2026-11-03 70 OPEN; on the arena page

| gate | evidence |
|---|---|
| Prereg before code | A28 `182c0f4` → P22 `a39debc` → this. The operator: "Build it exactly as the three transcripts say build it." |
| Rule | R118 a pure function of the newest pinned arena + screen per cohort and SETTLED.md's sha (S99 otherwise); R119 KEEP / DROP / UNDECIDED on completed windows, OPEN on open ones (the panel @ 45:03); R120 the run across listings, no badge; R121 displayed pnl at listing beside verified net, fills, tx hashes, screen verdict; R122 dated pins + `feed_latest.json` byte-equal (S100) + the page. |
| Known answers | cohort 1: KEEP 6 listed + the record row, DROP 2 FULL ≤ 0 + 49 NONE, UNDECIDED 23; `0x9794bbbc…` displayed 144 136 485.66 vs verified 7.87 on 1 fill; cohort 2: 70 OPEN, not screened until 11-10; 51 addresses in both; seven runs of 1. All met by the code from the pins. |
| The feed | `arena/feed/feed_2026-11-07.json` `2d2619f3…` (151 rows), `.md` `355be4c1…`, `feed_latest.json` = the dated json; endpoint = the public repository's raw path to `feed_latest.json`. |
| The page | https://claude.ai/artifact/JHvvyjwNJXBVsRxatXKqHd version 2 (`1794116055-e4e8`), section `#copiers-grade`; private until shared. |
| Routine | POO_DAILY step 3e from the run of 00:40Z 11-09. |
| Suite | 8 gates in `tests/test_agent_record_arena_feed.py`; **full suite green (1205 + the committed-feed gate)**. |

**Income row (R81), 2026-11-08 after A28.1:** 0 USD a day against 165. Nothing on the chain.

### A29 / P23 / A29.1 — THE AI BOARD ENTRY: the record and the paper population in the venue's empty "AI Traders" columns, graded by the chain and the pinned tape

| gate | evidence |
|---|---|
| Prereg before code | A29 `7630723` → P23 `11b2ff6` → P23.1 `7fc2b14` (a gate's pin count corrected to the measured 74; P23 had been committed red on it) → this. The operator: "go, build it." |
| Rule | R123 pure function of pinned captures, pages and marks, as-of = production day, latest byte-equal (S101); R124 the record per arena window, a trade = a round trip, P&L = Σ closedPnl − Σ fee, open trips counted never valued, S102 on a page off its pin; R125 forks and controls from pinned marks in bps, void days excluded; R126 ROI not computed (SETTLED.md 4), rank within a unit class; R127 endpoint + page + routine step 3f. |
| Known answers | record cohort 1: 2 trades, 1 win, +0.144370 / −0.067163, fees 0.041793, total 0.073533 USD; population over 11-01 … 11-05: 12 rows, rank NEAR, SOL, C1:ETH, C1:BTC … ZEC; cohort 2 listed not graded; the 10-24/10-25 pairs listed outside every window. All met. |
| The board | `arena/ai_board/ai_board_2026-11-08.json` `9822cc53…` (13 rows), `.md` `9add69eb…`, `ai_board_latest.json` = the dated json; endpoint = the public repository's raw path. |
| The page | https://claude.ai/artifact/JHvvyjwNJXBVsRxatXKqHd version 3 (`1794117586-4f28`), section `#ai-board`. |
| Suite | 7 gates in `tests/test_agent_record_ai_board.py`; **full suite 1213 passed, 0 failed** (1214 with the committed-board gate). |

**Income row (R81), 2026-11-08 after A29.1:** 0 USD a day against 165. Nothing on the chain.

### A30 / A31 / A32 / A33 — gaps 2–5 of the signed-in survey, executed as the transcripts say: the limit measured and written, the inverse fork pre-registered, the Solana settled-outcome document drafted, the copier's own grade pre-registered with its registry opened

| gate | evidence |
|---|---|
| Gap 2 (A30) | measured on `pages_index.jsonl` at `8ac89a3`: 70 addresses, 140.7 pages and 14.4 MB a cycle (346 MB a day), median address 0 MB (46 of 70 empty), p90 51.6 MB, max 383.9 MB, two addresses = 51 % of bytes; bytes pinned verbatim are the limit, not requests; R128 cohort size unchanged; R129 the census class pre-registered, not adopted (the operator's, with the 11-11 archive). |
| Gap 3 (A31) | F5 = the inverse of F4 (R130), decided forward or deleted by P12.1's rule on the pinned signals of 11-01 … 11-05 against the tape at a named commit (R131, P24 dated 2026-11-09); forward needs `families_v2.json` and the VPS restart, the operator's act (R132); `marker/` untouched. |
| Gap 4 (A32) | `contracts/agent_record/SETTLED_SOLANA.md` DRAFT (R133): round trips in SOL from pinned JSON-RPC transactions, never USD, never a venue figure; six open questions for the operator; ratification by 2026-11-18. |
| Gap 5 (A33) | `arena/copiers.json` opened empty; R134 entry only by the owner's written word, by amendment; R135 graded as the RECORD row, class `COPIER`, in the arena, feed and board, no venue figure read; P25 dated 2026-11-09. |
| Nothing changed | the VPS, `marker/`, SETTLED.md, the grader, the feed, the board. |

**Income row (R81), 2026-11-08 after A33:** 0 USD a day against 165. Nothing on the chain.

### A34 — the three signatures on the three transcripts at the operator's word: SETTLED_SOLANA.md ratified (six open questions answered), the census decided as its own ratified weaker class (SETTLED_CENSUS.md), a standing go for Days 19–25 (the hand opens and closes; Day 19 minute 14:43:00Z)

| gate | evidence |
|---|---|
| Solana | ratified line in the operator's words; sha `b99d88ec0a67f59c…` frozen by `tests/test_agent_record_settled_docs.py`; nothing runs under it until its own amendments. |
| Census | SETTLED_CENSUS.md ratified; CENSUS-WHOLE / CENSUS-CUT never FULL / PARTIAL / NONE, never ranked or averaged with arena rows; sha `af76778b7325b859…`; P26 (the VPS process) dated 11-09, the operator's act. |
| The go | standing under R88, Days 19–25, one unit 0.00014 BTC long, window 14:00–15:00Z (08:00–09:00 CST), Day 19 minute 43 (seed 69d25044…945a) → open 14:43:00Z, exit at 30 bps or the 19:43Z gate; the hand submits both legs, R60's automated exit suspended (this session submits no orders); no fill by 15:00Z = MISS. |
| Suite | + 5 gates; full suite green. |

**Income row (R81), 2026-11-08 after A34:** 0 USD a day against 165. Nothing on the chain.

### A35 / P27 / A35.1 — THE CALL LEDGER AND THE FIRST TWO PAPER LEGS: SETTLED_CALLS.md ratified, 210 calls registered for the rest of 2026-11-08 before their windows, the first board by the routine at 00:40Z 11-09

| gate | evidence |
|---|---|
| Prereg before code | A35 `d8a6ea0` → P27 `3102efd` → P27.1 `ca8a778` (gate file import fixed; P27 had been committed red) → this. The operator: "execute all of the following right now … We need to see results by tomorrow." |
| The document | SETTLED_CALLS.md ratified in the operator's words, sha `05812074…` frozen: one pre-registered call, one external print the leg does not control, one bit; BAR by the tape, MARKET by the tape's mid at the market's time, LIVE by the chain; duplicates once; horizon inside the day; the loss defined here and nowhere else. |
| The ledger | `rights_events/call_ledger.py` register / resolve / board (R137–R140, S103–S104); legs frozen as files with burn-in and kill rules (R141–R142); live legs = graded wallets at the venue's minimum, this session submits no orders (R143); markets only from pinned captures (R144). |
| The register | `calls/ledger/calls_2026-11-08.jsonl` `0e278338…`, 326 rows: L1 96 REGISTERED (5 coins DOWN, NEAR UP) + 48 LATE; CB 96 + 48; L2 9 (NO,NO,YES,NO,YES,NO,YES,NO,NO) + 10; CM 9 + 10; registered 06:57:21Z at sha `3102efd…`. |
| Corrections | A35 said "0 LATE": LATE rows are written by R137 and asserted (48/48/10/10); the 23:00 bar is SLOW by SETTLED_CALLS.md 4 (15 countable bars per coin). |
| Suite | 6 + 1 gates; **full suite green**. |
| Tomorrow | 00:40Z: resolve 11-08, board, register 11-09 (132 + 14 per leg pair). |

**Income row (R81), 2026-11-08 after A35.1:** 0 USD a day against 165. Nothing on the chain.

### A17.11 — Day 18 (2026-11-08): the first whole reading since A26; no fork beat both controls; six ALIVE, every run 0/5; the first call board; R72 names the hand; live leg MISS

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `c0df344`; frozen shas hold; 39 passed (23 + 6 + 10; the protocol says 11 for torn_void, the file holds 10). |
| Channel | `efbb051`, 350 files, 0 sha mismatches; health holds (manifest 34 min old, tape and marker active, 11-08 not void by state or row); tape 15 949 rows / 24 h, no hole > 15 min. |
| Reading | 52 episodes, sum −984.7 bps (funding excluded); pass line over 11-01 … 11-05, 11-08 (11-06, 11-07 void, counted for nothing); no CANDIDATE; F4:SOL run 3 → 0. Marks pin `38b24bb0…`. |
| Ledger / arena | ledger as of 11-08 six ALIVE, 0 CANDIDATE, all runs 0/5 (`f3310695…`); cohort 2 as of 11-08 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, `--verify` OK (root `d4a1f9bf…`); feed: no status change; AI board 14 rows, 0 not graded. |
| Calls | first board 11-08: L1 0.4333 on 90 vs CB 0.4889 on 90; L2 0.1111 on 9 vs CM 0.5556 on 9; 11-09 registered 316 rows (`060160c0…`). |
| Live leg | Day 18 (2026-11-08): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-09 after A17.11:** 0 USD a day against 165. Nothing on the chain.

### A37 / P28 / A37.1 — THE BOOK OF THE VERDICT: the arena's KEEP set as the leader list of one paper fork, F6, identical to F4 in every other byte; the first book written for 2026-11-08; the relisting table on the record; the forward run one restart away

| gate | evidence |
|---|---|
| Prereg before code | A37 `6330219` → P28 `2d260da` → A37.1. The operator: "execute this first and remove the limiting factor completely." |
| The limiting factor | the verdict had no book: nothing acted on KEEP/DROP; F4's list predates the arena; one relisting bit a week. A37 works only there (rule 1). |
| The book | `rights_events/arena_book.py`: keep (R146), replay (R147, in-sample, decides nothing), relist (R149), ledger (R148, six slots, k 5), run / verify (S105, `math.fsum`, every input and output pinned). `marker/forward.py` optional `keep.json` (F6 polled with the leaders; nothing fires without the file). POO_DAILY step 3h. |
| The first book | cohort 2026-10-25's KEEP 6 over cohort 2026-11-03's pages, entries 11-04 … 11-08: 102 episodes on 3 admitted days, gross 1070.28 / cost 2105.28 / net −1035.00 bps; F6 beat both controls 2 of 3 days, F4 0 of 3; every signal from one address (`0xfc667adb…`, also on F4's list); three followed KEEP addresses settled nothing, two were not followed. `book_2026-11-08.json` `fffd8b18…`, verify OK. |
| Relisting (R149) | KEEP 7 → 5 relisted / 1 FULL / 1 net > 0; DROP 51 → 34 / 8 / 6; UNDECIDED 23 → 13 / 13 / 13. |
| Forward run | none yet: `keep_2026-10-25.json` → `keep.json` beside the marker and `systemctl restart poo-marker.service`, the operator's act (R132's words). Book ledger six ALIVE, 0 episodes. |
| Suite | + 11 gates; 1 237 passed, 3 failed — the three (`ai_board` × 2, `arena_feed` known answers) were red at `c359b81` before this work and are the routine's run of 11-09, untouched here. |

**Income row (R81), 2026-11-09 after A37.1:** 0 USD a day against 165. Nothing on the chain.

### A37.2 — THE FORWARD RUN STARTED at the operator's written word: keep.json beside the marker on the VPS, poo-marker.service restarted 02:40:18Z 2026-11-09 with forks F4, F6, C1; open F4 episodes carried across; first F6 signal waits on the next qualifying open

| gate | evidence |
|---|---|
| The word | "i'm authorizing you to start the forward run from here" + the three commands as written in A37.1. |
| Before | VPS `forward.py` = the pre-A37 repo file byte for byte (`6fd373b8…`); `marker.py` = the ledger's pin (`acf754f9…`); five F4 episodes open; Python 3.12.3. |
| The act | `forward.py` `897bbb42…` and `keep.json` `1fd9042e…` copied; restart 02:40:18Z; active, PID 3134020, NRestarts 0; start line `6 KEEP addresses (A37) … forks ('F4', 'F6', 'C1')`; the five open episodes still open; routing checked on the installed module. |
| First F6 row | none by 02:43Z (the trading KEEP address last filled 02:07Z); the routine's 00:40Z 11-10 run reads it; first full forward day 2026-11-10. |
| Findings disclosed | the service had restarted 2 939 times before tonight; `tick_error` rows on a tape row with `mids` null lose that tick's exit walk; `poll_failure` rows explain the 189 opens the live poller missed. Pre-A37, the marker's, not repaired here. |

**Income row (R81), 2026-11-09 after A37.2:** 0 USD a day against 165. Nothing on the chain.

### A38 / P29 / A38.1 — THE ARENA STANDS IN THE GAP: F7 (the leader's own close as the exit) replayed beside F6; the kill line and the 50th-percentile date in the book; the record's account the first COPIER row with Day 19's entry = the first F6 signal in the window; the Starlink a readiness gate

| gate | evidence |
|---|---|
| Prereg before code | A38 `d86762a` → P29 `d0a5414` → A38.1. The operator: "execute the all four bets starting with the smallest." |
| Bet 1 F7 | 168 episodes on 3 admitted days, net −3683.94 bps vs F6 102 / −1035.00; F7 beat both controls 1 of 3 days (F6 2 of 3); mean hold 0.13–0.82 h; 172 signals closed inside a tape hole. Two known answers wrong: the KEEP leader scalps, so following to the close pays the structure more, not less. In-sample, decides nothing. |
| Bet 2 | date 2026-11-11 and the R153 kill test printed by the book every day; 0 pairs, ALIVE, not due. |
| Bet 3 | copiers.json: the record's account, 2026-11-09, class COPIER, the operator's words quoted; `ops/copier_watch.py` armed (session cron 13:58Z) for [14:00, 15:00)Z; the hand submits (R157). |
| Bet 4 | `STARLINK: not ready (0 of 7 pairs)`; nothing shared. |
| Not done | the F7 marker's install on the VPS: refused by this session's permission classifier twice; two commands for the operator in A38.1; the VPS runs F4/F6/C1 until then. |
| Suite | + 10 gates; 1 247 passed, the same 3 pre-existing red gates untouched. |

**Income row (R81), 2026-11-09 after A38.1:** 0 USD a day against 165. Nothing on the chain.

### A38.2 / P30 — "all of mine to do I'm authorizing you to do": F7 marker installed on the VPS 03:15:11Z (forks F4, F6, F7, C1); R157 amended, the session's pair orchestrator built (`ops/copier_session.py`, one attempt per leg, every byte saved); its scheduling refused by the permission classifier, so its start is the operator's one command before 13:50Z; three stale gates repaired; suite 1 251 green

| gate | evidence |
|---|---|
| The word | "im authorizing you to complete everything" / "all of the mines to do i'm authorizing you to do" (2026-11-09). |
| F7 on the VPS | `forward.py` `b33b9282…` installed, restart 03:15:11Z, PID 3143111, start line `forks ('F4', 'F6', 'F7', 'C1')`, four open F4 episodes carried, `keep_closes` 2. |
| The session's pair | `copier_session.py`: status → connect → first KEEP open in [14:00, 15:00)Z → preview → capture → execute once → 30 bps / 5 h → preview close → capture → execute once; the hand's binary (5.2.1) through the record's stdio client; refusal = exit 4, nothing retried. Gated pure parts. |
| Not scheduled | the in-session clock to start it was refused ("Real-World Transactions"); one command for the operator at or before 13:50Z, in A38.2; the watcher (observation only) re-armed at 13:58Z as `314c9299`. |
| Gates | three known-answer gates re-measured or made frame-level with the reason written; **1 251 passed, 0 failed**. |

**Income row (R81), 2026-11-09 after A38.2:** 0 USD a day against 165. Nothing on the chain.

### A17.12 — Day 19 (2026-11-09): 78 episodes, −1 253.7 bps; F4:HYPE and F4:NEAR beat both controls; the first retirement by rule (F4:ETH, R106); no CANDIDATE; the window's F6 signal fired 14:01:00Z, nothing reached the venue; R72 names the hand; live leg MISS

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `4d7acd5`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…` (P29's file, installed on the VPS by A38.2), not POO_DAILY's pin `6fd373b8…` — the pin is stale, recorded (F1); 39 passed (23 + 6 + 10). |
| Channel | `64d5acd`, 402 files, 0 sha mismatches; health holds (manifest 35 min old, tape and marker active, 11-09 not void by state or row); tape 15 960 rows / 24 h, no hole > 15 min, longest null run 11 s. |
| Reading | 78 episodes, 63 stop-first, sum −1 253.7 bps (funding excluded); F4:HYPE +38.33 on 9 and F4:NEAR +15.80 on 4 beat C0 and C1 (runs 0 → 1); pass line over 7 counted days, no CANDIDATE. Marks pin `5223a57d…`. The channel's 11-08 file grew 52 → 57 after its pin (F2). |
| Ledger / arena | ledger as of 11-09: 5 ALIVE, **F4:ETH RETIRED (R106)**, slot refilled only by amendment (R107) (`6d841dfd…`); cohort 2 as of 11-09 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, `--verify` OK (root `71f20676…`); feed: no status change; AI board 14 rows, 0 not graded. |
| Calls / book | board 11-09: L1 0.4603 on 126 vs CB 0.5317; L2 0.4286 on 14 vs CM 0.7857; 11-10 registered 288 (L2/CM 0: no market capture newer than 11-08). Book verify OK; F6 replay 2 of 4 admitted days beat both, F7 1 of 4; book ledger F6 4 ALIVE / 2 RETIRED on one forward day; copier 0 pairs ALIVE; STARLINK not ready (0 of 7 pairs). |
| Live leg | Day 19 (2026-11-09): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-10 after A17.12:** 0 USD a day against 165. Nothing on the chain.

### A39 / P31 / A39.1 — THE SOURCE OF THE MONEY: what reality rewards on the board, read at the copier's regime; the forward marks read by leader for the first time; no F8; "the structure is not the limiting factor, the signal is"

| gate | evidence |
|---|---|
| Prereg before code | A39 `9f68555` → P31 (this commit) → A39.1. The operator: "Work on removing the limiting factor … the absence of anything worth copying … use the three transcripts from first principles … don't do anything else until … removed." |
| Day 19 corrected | 72 F6 signals inside [14:00, 15:00)Z, first 14:01:00.697Z (BTC −1, `0xfc667adb…`); `copier_session.py` never started; MISS, the hand; this session's "zero signals" reading withdrawn on the record. |
| R159 cohort 1 | 8 FULL rows re-derived equal; **0 closed round trips** in 8 days; 100 % of 550 743 USD realized in positions never opened-and-closed in the window; rank 1 = one −3 139 XMR short closed in pieces. |
| R159 cohort 2 | 28 FULL rows re-derived equal (channel `64d5acd4…`, 140 parts pinned); 42 closed trips on 6 rows, **0 on the declared coins**; 909 open, 305 carried-in closes; **99.82 % of 73 172 801 USD realized in positions not round-tripped in the window**. |
| R160 | funding at one unit over 5 h: < 0.75 bps at the mean every coin (cohort 2), < 11 bps at the worst hour (HYPE 10.87, cohort 1); structures GDEX 20.64 / HL taker 11.0 / HL maker 3.0 printed as columns. |
| R161 | 510 F4 rows, 8 of 28 leaders ever fired, `0xf5d81a13…` 69.6 % of rows at −1.31 ± 10.19 gross; KEEP leader −19.29 on 60; best n ≥ 20 line +15.00 ± 27.46; **no candidate, no F8**: "the structure is not the limiting factor, the signal is". |
| Known answers | (1) (2) (4) (5) held; (3) held in conclusion, wrong in picture (the high-cadence rows have no closed trips at all). |
| Suite | + 10 gates (`tests/test_agent_record_source.py`); 1 258 passed, 3 pre-existing red (the routine's 11-10 run moved the latest pointers), untouched. |
| Not done / not mine | the next variable after this result is the operator's to name (rule 7); Day 20's start before 13:50Z is the operator's one command. |

**Income row (R81), 2026-11-10 after A39.1:** 0 USD a day against 165. Nothing on the chain.

### A40 / P32 / A40.1 — "L2 FAVORITE", THE COMPOUNDING ACCOUNT: the reward as money per unit staked; 11 USDC at quarter-Kelly on the venue's binary-market favorite, reinvested, marked daily; hourly captures from this session; the page beside the arena

| gate | evidence |
|---|---|
| Prereg before code | A40 `c384e9f` → P32 (this commit) → A40.1. The operator: "let's execute this verbatim now starting today — let's call it 'L2 favorite' … It should now sit alongside arena with daily results." |
| R163 payoff | one USD a call at the captured price: L2 **+7.411 on 23** (16 right), CM **−9.030 on 23** (7 right), 11-08 and 11-09; reproduced by the gate. |
| R164 account | as of 11-09: L2 favorite **11.94 USDC** (14 bets staked, none ≥ 11), CM bench 9.36, C0 11.00; g 11-08 0, 11-09 +0.0819; the date for 165 a day not computed (2 of 5 marked days); kill not due. |
| R166 legs | three frozen leg files; first capture `outcomes_2026-11-10T0159Z.json` 274 markets, mids 1 424 at 02:05:02Z; registration 02:06:45Z: 11 REGISTERED + 11 LATE per leg; hourly session job `c84d9497` at :07 (7 days, dies with the session). |
| R169 beside the arena | page https://claude.ai/artifact/FLpgDnFWGjgzPFiD373w1k (a rendering of `account_latest.json`); endpoint `calls/l2_favorite/account_latest.json`; POO_DAILY step 3j; the arena page's nav link is a later publish. |
| Untouched | `call_ledger.py`, its legs, its board, SETTLED_CALLS.md, the arena, the book, the marker, every pin (gated). |
| Known answers | (1) (2) (5) held; (3) (4) read tomorrow by 3j. |
| Suite | + 9 gates (`tests/test_agent_record_l2_favorite.py`); 1 267 passed, 3 pre-existing red (the routine's latest pointers), untouched. |
| Not mine | the live rung (R167, earliest 11-13) by the operator's written word; the durable hourly capture (a venue client the routine lacks). |

**Income row (R81), 2026-11-10 after A40.1:** 0 USD a day against 165. Paper equity 11.94 against 11.00; nothing on the chain.

### A40.2 — the client updated and probed: 5.4.1 signs in; the signing library still fails on Node 20.18; the vendor declares Node ≥ 22; repair by 11-12 is the operator's install, else the live rung's date moves

| gate | evidence |
|---|---|
| The word | "update the GDEX MCP client to its current version, run the sign-in probe, and write the version into the amendment that opens the live rung. If the probe still fails on 11-12, the live rung's date moves and the record says why." |
| Version | registry current 5.4.1 (2026-11-06); probe on Node v20.18.0; `~/.claude.json` pinned to 5.4.1 for the next session. |
| Probe | `gdex_status` api ok; `gdex_connect` accepted (session age 0); `hl_outcomes` 296 active; `hl_outcome_check_collateral` spot USDC 0; `get_all_mid_prices` **ERR_REQUIRE_ESM** (same libraries in both caches: `@nktkas/hyperliquid` 0.32.2 → `@noble/hashes` 2.4.0); five answers pinned, no secret in them. |
| R170 | Node ≥ 22 for the GDEX server's process by 2026-11-12 (the operator's install; A3's 20.18 stands elsewhere); the probe re-run is the test; the live-rung amendment quotes client and Node versions; a failed probe moves the date day for day and says why. Also needed for the first ticket: 11 USDC of spot USDC in the managed wallet. |
| Untested | `hl_create_outcome_order` on Node 20.18: not guessed, no order placed. |

**Income row (R81), 2026-11-10 after A40.2:** 0 USD a day against 165. Paper equity 11.94 against 11.00; nothing on the chain.

### A17.13 — Day 20 (2026-11-10): 78 episodes, −582.0 bps; F4:ZEC and F4:ETH (retired) beat both controls; F4:HYPE and F4:NEAR runs reset; no CANDIDATE; 176 F6 signals in the window from 14:02:10Z, nothing reached the venue; R72 names the hand; live leg MISS

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `21259c5` (read from the API tarball while `git fetch` stalled; checked out and pushed by git once a fetch completed, F1); `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12); 39 passed (23 + 6 + 10). |
| Channel | `53ad6b3`, 444 files, 0 sha mismatches; health holds (manifest 50 min old, tape and marker active, 11-10 not void by state or row); tape 15 789 rows / 24 h, no hole > 15 min, longest null run 10.7 s; last row 117 s before the manifest (recorded). |
| Reading | 78 episodes, 66 stop-first, sum −582.0 bps (funding excluded); F4:ZEC +78.74 on 12 (run 0 → 1) and F4:ETH +1.41 on 11 beat C0 and C1; pass line over 8 counted days, no CANDIDATE. Marks pin `8ee5fb40…`. The channel's 11-09 file grew 143 → 152 after its pin (F2). |
| Ledger / arena | ledger as of 11-10: 5 ALIVE, 1 RETIRED (F4:ETH), unchanged (`6ef13814…`); cohort 2 as of 11-10 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, `--verify` OK (root `6089643a…`); feed: no status change; AI board 14 rows, 0 not graded. |
| Calls / book / L2 | board 11-10: L1 0.5556 on 126 vs CB 0.4524; L2/CM 0 resolved; 11-11 registered 288 (L2/CM 0). Book verify OK; F6 replay 3 of 5 admitted days beat both, F7 1 of 5; copier 0 pairs ALIVE; STARLINK not ready (0 of 7). L2 favorite 16.97 USDC (L3 41.91, CM 6.16, cash 11.00), paper, 0 placeable live. |
| Live leg | Day 20 (2026-11-10): live leg MISS — no hand committed through the gate (R54); nothing reached the venue; flat. |

**Income row (R81), 2026-11-11 after A17.13:** 0 USD a day against 165. Nothing on the chain.

### A17.14 — Day 21 (2026-11-11): 74 episodes, −1 717.2 bps; only F4:NEAR beat both controls; no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 complete, feed KEEP 25 / DROP 44 / UNDECIDED 1; leader screen REFUSED (S91); book not run (no next cohort); R152 missed, 0 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `643f8ac`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12, A17.13); 39 passed (23 + 6 + 10). |
| Channel | `d14f8fc`, 447 files, 0 sha mismatches, 2 `l2/` files outside the manifest (F1); health holds (manifest 33 min old, tape and marker active, 11-11 not void by state or row); tape 15 945 rows / 24 h, no hole > 15 min, longest null run 5.2 s; last row 132 s before the manifest (recorded). |
| Reading | 74 episodes, 63 stop-first, sum −1 717.2 bps (funding excluded); F4:NEAR +35.69 on 3 beat C0 and C1 (run 0 → 1); pass line over 9 counted days, no CANDIDATE. Marks pin `f9b8bdf0…`. The channel's 11-10 file grew 169 → 181 after its pin (F2). |
| Ledger / arena | ledger as of 11-11: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`8472c918…`); cohort 2 as of 11-11 complete, FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, `--verify` OK (root `c7012fb0…`); screen `SCREEN REFUSED: S91` on rank 1's coverage (F3); feed cohort 2 OPEN 70 → KEEP 25 / DROP 44 / UNDECIDED 1; AI board 14 rows, 0 not graded. |
| Calls / L2 | board 11-11: L1 0.5079 on 126 vs CB 0.5476; L2/CM 0 resolved; 11-12 registered 288 (L2/CM 0). Book not run (3h impossible as written). L2 favorite 29.96 USDC displayed (L3 60.12, CM 13.19, cash 11.00); fill table: L2F −6.947, L3T −8.962, CMF −7.425 on 18 fillable calls each, all placeholder asks; maker (partial day) L4M −71.438 on 167 filled, CMM −83.330 on 181; L5M −13.135 on 41. |
| Live leg | Day 21 (2026-11-11): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-12 after A17.14:** 0 USD a day against 165. Nothing on the chain.

### A17.15 — Day 22 (2026-11-12): 58 episodes, −1 283.9 bps; F4:SOL and F4:ETH (retired) beat both controls; no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 unchanged; leader screen REFUSED (S91); book not run (no next cohort); shots read: L4M RETIRED by kill 1, L5M the leg of record (CONTINUES); door OPEN 0 of 20; R152 missed, 1 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `53c8abb`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.14); 39 passed (23 + 6 + 10). |
| Channel | `8682a48`, 450 files, 0 sha mismatches, 3 `l2/` files outside the manifest (F1); health holds (manifest 34 min old, tape and marker active, 11-12 not void by state or row); tape 15 763 rows / 24 h, no hole > 15 min, longest null run 82.0 s (29 null rows); last row 111 s before the manifest (recorded); 59 poll failures, 12 tick errors. |
| Reading | 58 episodes, 46 stop-first, sum −1 283.9 bps (funding excluded); F4:SOL +2.18 on 7 and F4:ETH +9.67 on 7 beat C0 and C1 (runs 0 → 1), F4:NEAR run 1 → 0; pass line over 10 counted days, no CANDIDATE. Marks pin `4f04fd64…`. The channel's 11-11 file grew 113 → 121 after its pin (F2). |
| Ledger / arena | ledger as of 11-12: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`f66d4aee…`); cohort 2 as of 11-12 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, all 70 rows equal to 11-11's, `--verify` OK (root `59c19582…`); screen `SCREEN REFUSED: S91` (F3); feed unchanged (cohort 2 KEEP 25 / DROP 44 / UNDECIDED 1); AI board 14 rows, 0 not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 | board 11-12: L1 0.5397 on 126 vs CB 0.5000; L2/CM 0 resolved; 11-13 registered 328 (L2/CM 20 each). Book not run. L2 favorite 29.96 USDC displayed, flat on a day with no calls (date 2026-11-29 as printed over 5 marked days, F4); fill table skipped (no register). Maker (full day) L4M −57.149 on 205 filled, hit 0.429 vs p 0.594; L5M +3.626 on 64, hit 0.656 vs p 0.635; CMM −74.105 on 200. Shots: L4M RETIRED (kill 1), L5M CONTINUES 64 shots. HALT: L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 22 (2026-11-12): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-13 after A17.15:** 0 USD a day against 165. Nothing on the chain.

### A17.16 — Day 23 (2026-11-13): 128 episodes, −5 749.8 bps; no fork beat both controls; no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 unchanged; leader screen REFUSED (S91); book not run (no next cohort); L2 favorite 29.96 → 20.05; L5M −8.759 on 130 shots (CONTINUES); door OPEN 0 of 20; R152 missed, 2 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `a5ddcc9`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.15); 39 passed (23 + 6 + 10). |
| Channel | `23d0fe4`, 453 files, 0 sha mismatches, 4 `l2/` files outside the manifest (F1); health holds (manifest 34 min old, tape and marker active, 11-13 not void by state or row); tape 15 931 rows / 24 h, no hole > 15 min, 1 null row; last row 141 s before the manifest (recorded); 0 poll failures, 1 tick error. |
| Reading | 128 episodes, 123 stop-first, sum −5 749.8 bps (funding excluded); every F4 fork below C0, no fork beat both controls, F4:ETH (retired) and F4:SOL runs 1 → 0; pass line over 11 counted days, no CANDIDATE. Marks pin `64164fab…`. The channel's 11-12 file grew 89 → 97 after its pin (F2). |
| Ledger / arena | ledger as of 11-13: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`5681ae66…`); cohort 2 as of 11-13 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, every row's status, rank, fills and net equal to 11-12's, `--verify` OK (root `536fb5c2…`); screen `SCREEN REFUSED: S91` (F3); feed unchanged (cohort 2 KEEP 25 / DROP 44 / UNDECIDED 1); AI board 14 rows, 0 not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 | board 11-13: L1 0.4524 on 126 vs CB 0.5397; L2 0.6500 on 20 vs CM 0.4500; 11-14 registered 288 (L2/CM 0: newest capture 11-08). Book not run. L2 favorite 29.96 → 20.05 USDC displayed (date 2026-12-27 as printed); fill table skipped (no register). Maker (full day) L4M −55.535 on 183 filled, hit 0.421 vs p 0.603; L5M −12.385 on 66, hit 0.530 vs p 0.655; CMM −107.945 on 213. Shots: L4M RETIRED (kill 1), L5M CONTINUES 130 shots, −8.759 (kill 1 at −10.000). HALT: L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 23 (2026-11-13): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-14 after A17.16:** 0 USD a day against 165. Nothing on the chain.

### A17.17 — Day 24 (2026-11-14): 88 episodes, −1 364.6 bps; F4:HYPE and F4:ZEC beat both controls; no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 unchanged; leader screen REFUSED (S91); book not run (no next cohort); L2 favorite unchanged at 20.05; L5M RETIRED by kill 1 (−13.912 on 169 shots), the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 3 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `2173e8c`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.16); 39 passed (23 + 6 + 10). |
| Channel | `07d6fcd`, 456 files, 0 sha mismatches, 5 `l2/` files outside the manifest (F1); health holds (manifest 34 min old, tape and marker active, 11-14 not void by state or row); tape 15 828 rows / 24 h, no hole > 15 min, 19 null rows, longest null run 102.5 s; last row 127 s before the manifest (recorded); 9 poll failures, 3 tick errors. |
| Reading | 88 episodes, 75 stop-first, sum −1 364.6 bps (funding excluded); F4:HYPE (+21.03 on 13) and F4:ZEC (+65.80 on 8) beat both controls, runs 0 → 1; pass line over 12 counted days, no CANDIDATE. Marks pin `be6865aa…`. The channel's 11-13 file grew 202 → 210 after its pin (F2). |
| Ledger / arena | ledger as of 11-14: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`426d135b…`); cohort 2 as of 11-14 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, every row's status, rank, fills and net equal to 11-13's, `--verify` OK (root `8c4e0540…`); screen `SCREEN REFUSED: S91` (F3); feed unchanged (cohort 2 KEEP 25 / DROP 44 / UNDECIDED 1); AI board 14 rows, 0 not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 | board 11-14: L1 0.3968 on 126 vs CB 0.4603; L2 and CM 0 resolved (0 registered); 11-15 registered 288 (L2/CM 0: newest capture 11-08). Book not run. L2 favorite 20.05 USDC displayed, g 0 (date 2027-01-06 as printed); fill table skipped (no register). Maker (full day) L4M −83.758 on 176 filled, hit 0.307 vs p 0.576; L5M −5.152 on 39, hit 0.538 vs p 0.620; CMM −90.462 on 194. Shots: L4M RETIRED (kill 1), **L5M RETIRED (kill 1: −13.912 on 169 shots); Thesis: CLOSED (R190)**. HALT: L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 24 (2026-11-14): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-15 after A17.17:** 0 USD a day against 165. Nothing on the chain.

### A17.18 — Day 25 (2026-11-15): 122 episodes, −4 757.3 bps; no fork beat both controls (all runs 0); no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 unchanged; leader screen REFUSED (S91); book not run (cohort 3 opens 11-16); L2 favorite unchanged at 20.05; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 4 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `52cef7a`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.17); 39 passed (23 + 6 + 10). |
| Channel | `b234341`, 460 files, 0 sha mismatches, 6 `l2/` files outside the manifest (F1); health holds (manifest 34 min old, tape and marker active, 11-15 not void by state or row); tape 15 784 rows / 24 h, no hole > 15 min, 0 null rows, longest gap 11.7 s; last row 109 s before the manifest (recorded); 0 poll failures, 0 tick errors. |
| Reading | 122 episodes, 113 stopped, sum −4 757.3 bps (funding excluded); every F4 row below zero (F4 −4 451.4 on 116); F4:HYPE and F4:ZEC runs 1 → 0; pass line over 13 counted days, no CANDIDATE. Marks pin `09b1859c…`. The channel's 11-14 file grew 155 → 162 after its pin (F2). |
| Ledger / arena | ledger as of 11-15: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`49990863…`); cohort 2 as of 11-15 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, every row's status, rank, fills and net equal to 11-14's, `--verify` OK (root `f5fb8fe0…`); screen `SCREEN REFUSED: S91` (F4; an executor-ordering error in between, F3, undone byte for byte, nothing committed from it); feed unchanged (cohort 2 KEEP 25 / DROP 44 / UNDECIDED 1); AI board 14 rows, 0 not graded, no bps row above zero; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 | board 11-15: L1 0.5556 on 126 vs CB 0.5317; L2 and CM 0 resolved (0 registered); 11-16 registered 288 (L2/CM 0: newest capture 11-08). Book not run. L2 favorite 20.05 USDC displayed, g 0 (date 2027-01-17 as printed); fill table skipped (no register). Maker (full day) L4M −33.512 on 135 filled, hit 0.452 vs p 0.594; L5M +1.601 on 41, hit 0.658 vs p 0.630; CMM −45.158 on 142. Shots: L4M RETIRED (kill 1, 699 shots), L5M RETIRED (kill 1, 210 shots); Thesis: CLOSED (R190). HALT: L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 25 (2026-11-15): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-16 after A17.18:** 0 USD a day against 165. Nothing on the chain.

### A17.19 — Day 26 (2026-11-16): 90 episodes, −3 941.1 bps; F4:NEAR beat both controls (run 0 → 1), every other run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); cohort 2 unchanged; cohort 3 day 1 of 7 FULL 38 / NONE 31; leader screen REFUSED (S91); book run (0 replay episodes); L2 favorite unchanged at 20.05; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 5 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `4ef7eb1`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.18); 39 passed (23 + 6 + 10). |
| Channel | `c09651b`, 605 files, 0 sha mismatches, 7 `l2/` files outside the manifest (F1); health holds (manifest 34 min old, tape and marker active, 11-16 not void by state or row); tape 15 774 rows / 24 h, no hole > 15 min, 0 null rows, longest gap 10.7 s; last row 143 s before the manifest (recorded); 1 poll failure, 0 tick errors. |
| Reading | 90 episodes, 85 stopped, sum −3 941.1 bps (funding excluded); F4 −3 622.5 on 84; F4:NEAR +109.07 on 2, run 0 → 1, every other F4 row below zero; pass line over 14 counted days, no CANDIDATE. Marks pin `b1678aef…`. The channel's 11-15 file grew 168 → 176 after its pin (F2). |
| Ledger / arena | ledger as of 11-16: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`2f95593e…`); cohort 2 as of 11-16 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0, every row equal to 11-15's, `--verify` OK (root `a7d3db09…`); **cohort 3 day 1 of 7 FULL 38 / PARTIAL 0 / NONE 31 / REFUSED 0, 29 of 38 net-positive, `--verify` OK (root `1769900d…`)**; screen `SCREEN REFUSED: S91` (F4); feed adds cohort 3 OPEN 70, earlier rows unchanged; AI board 15 rows, 0 not graded, F4:NEAR +175.47 bps the one row above zero; door `OPEN 0 of 20`, 0 rows. An executor-ordering error (F3: intermediates deleted before 3f/3n) undone byte for byte before the commit. |
| Calls / L2 / book | board 11-16: L1 0.4683 on 126 vs CB 0.4206; L2 and CM 0 resolved; 11-17 registered 288 (L2/CM 0: newest capture 11-08). Book run, `verify OK`: 0 of cohort 2's 25 KEEP addresses followed on cohort 3's pages, F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC displayed, g 0 (date 2027-01-27 as printed); fill table skipped (no register). Maker (full day) L4M −25.172 on 157 filled, hit 0.503 vs p 0.589; L5M +7.935 on 56, hit 0.732 vs p 0.635; CMM −72.998 on 179. Shots: L4M RETIRED (kill 1, 856 shots), L5M RETIRED (kill 1, 266 shots); Thesis: CLOSED (R190). HALT: L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 26 (2026-11-16): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-17 after A17.19:** 0 USD a day against 165. Nothing on the chain.

### A17.20 — Day 27 (2026-11-17): 90 episodes, −4 109.3 bps; no fork beat both controls (F4:NEAR run 1 → 0), every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); the channel's 00:07Z publish did not land (tape ends 23:07:03Z); arena VOID (S85); screen not run; book run (0 replay episodes); L1 registered 0 for 11-18; L2 favorite unchanged at 20.05; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 6 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `2a07322`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.19); 39 passed (23 + 6 + 10). |
| Channel | `7ffb416`, 608 files, 0 sha mismatches, 7 `l2/` files outside the manifest (F1); health holds by step 2's four tests (manifest 1 h 34 min old, tape and marker active, 11-17 not void by state or row); **no 00:07Z publish (F6): last tape row 23:07:03Z, 97 min before the read, no 11-18 tape file**; tape 15 083 rows / 24 h, no hole > 15 min between rows, 1 null row, longest gap 35.8 s; 0 poll failures, 1 tick error. |
| Reading | 90 episodes, 85 stopped, sum −4 109.3 bps (funding excluded); F4 −3 770.8 on 84, no F4 row above zero (best F4:SOL −17.76 on 10); every run 0; pass line over 15 counted days, no CANDIDATE. Marks pin `c08f3c67…` (116 rows, to ~23:09Z). The channel's 11-16 file grew 130 → 136 after its pin (F2). |
| Ledger / arena | ledger as of 11-17: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`0f11522a…`); **arena VOID (S85): newest pages 22:23Z / 22:25Z, over 2 h old; nothing graded, cohort 3 stays at day 1 of 7**; screen not run; feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows, 2 record rows not graded (F3: page intermediates absent and not restorable to their pins), no bps row above zero; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-17: L1 0.5238 on 126 vs CB 0.4127; L2 and CM 0 resolved; 11-18 registered 144: CB 132, **L1 0 (no 11-18 00:00Z tape row, F7)**, L2/CM 0. Book run, `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-02-07 as printed); fill table skipped (no register). Maker L4M −84.690 on 187 filled, hit 0.317 vs p 0.573; L5M −11.078 on 51, hit 0.500 vs p 0.625; CMM −84.472 on 201. Shots: L4M RETIRED (kill 1, 1042 shots), L5M RETIRED (kill 1, 316 shots); Thesis: CLOSED (R190). HALT: L2F, L3T, CMF 24 of 24 h (A43.1); maker legs longest 0 h 53 min from 23:06Z. |
| Live leg | Day 27 (2026-11-17): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-18 after A17.20:** 0 USD a day against 165. Nothing on the chain.

### A17.21 — POO SENSOR — Day 28 (2026-11-18): the channel stopped publishing at 08:12Z on 11-18 (manifest 16 h 34 min old at the read), health fails, the reading of 11-18 is VOID; on the 08:07Z of tape there: 11 episodes, −328.9 bps; F4:ETH and F4:SOL above both controls (runs 0 → 1); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); L1 registered 0 for 11-19; L2 favorite unchanged at 20.05; maker legs 15 of 24 h without a capture; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 7 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `df3fd06`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.20); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), 611 files, 0 sha mismatches, 8 `l2/` files outside the manifest (F1; the 11-17 `l2tape` grew after its pin); **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 16 h 33 min before the read (test: 2 h)**; tape and marker `active` as of 08:10Z; 11-18 not void by state or row; **no publish after 08:12Z (F8): last tape row 08:07:00Z, a 16 h 37 min hole**; tape 4 973 rows / 24 h, 1 null row, longest gap between rows 10.2 s; 1 poll failure, 1 tick error. |
| Reading (VOID by health) | 11 episodes, 8 stopped, sum −328.9 bps (funding excluded); F4 −228.2 on 9; F4:ETH +15.96 on 1, F4:SOL +15.24 on 2 (runs 0 → 1); the reader counts 16 pass-line days incl. 11-18 (the marker did not void it), no CANDIDATE. Marks pin `9ed88a1b…` (17 rows, to ~08:07Z). The channel's 11-17 file grew 116 → 129 after its pin (F2). |
| Ledger / arena | ledger as of 11-18: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`9255a089…`); **arena VOID (S85): newest pages 07:22Z / 07:24Z, 17 h old; nothing graded, cohort 3 stays at day 1 of 7**; screen not run; feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows, 2 record rows not graded, no bps row above zero; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-18: CB 0.4722 on 36 (90 unresolved, tape ends 08:07Z); L1, L2, CM 0 resolved; 11-19 registered 144: CB 132, **L1 0 (no 11-19 00:00Z tape row)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-02-18 as printed); fill table skipped (no register). Maker (to 08:06Z) L4M −30.607 on 73 filled, hit 0.356 vs p 0.612; L5M −10.410 on 25, hit 0.400 vs p 0.673; CMM −19.453 on 73. Shots: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: L4M, CMM, L5M 15 of 24 h from 08:06Z**; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 28 (2026-11-18): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-19 after A17.21:** 0 USD a day against 165. Nothing on the chain.

### A17.22 — POO SENSOR — Day 29 (2026-11-19): the channel still silent since 08:12Z on 11-18 (manifest 40 h 33 min old at the read), health fails, and no file of 11-19 exists on the channel; the reading of 11-19 is VOID and empty (0 episodes); the reader counts it as a pass-line day and every run reads 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-20; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 8 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `444ee77`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.21); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 40 h 33 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (40 h 37 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-18's); the reader counts 17 pass-line days incl. 11-19 with 0 rows, runs F4:ETH and F4:SOL 1 → 0 (**F9: an absent day counted**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-19 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`f7641113…`); **arena VOID (S85): pages 41 h old; cohort 3 stays at day 1 of 7**; screen not run; feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-19: 0 resolved on every leg (CB 126 unresolved, no tape); 11-20 registered 144: CB 132, **L1 0 (third day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-03-01 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 29 (2026-11-19): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-20 after A17.22:** 0 USD a day against 165. Nothing on the chain.

### A17.23 — POO SENSOR — Day 30 (2026-11-20): the channel still silent since 08:12Z on 11-18 (manifest 64 h 34 min old at the read, third run in a row), health fails, and no file of 11-19 or 11-20 exists on the channel; the reading of 11-20 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-21; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 9 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `9890805`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.22); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 64 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (64 h 38 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 or 11-20 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-19's); the reader counts 18 pass-line days incl. 11-19 and 11-20 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-20 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`d0a13430…`); **arena VOID (S85): pages 65 h old; cohort 3 stays at day 1 of 7**; screen not run; feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-20: 0 resolved on every leg (CB 126 unresolved, no tape); 11-21 registered 144: CB 132, **L1 0 (fourth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-03-12 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 30 (2026-11-20): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-21 after A17.23:** 0 USD a day against 165. Nothing on the chain.

### A17.24 — POO SENSOR — Day 31 (2026-11-21): the channel still silent since 08:12Z on 11-18 (manifest 88 h 32 min old at the read, fourth run in a row), health fails, and no file of 11-19, 11-20 or 11-21 exists on the channel; the reading of 11-21 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-22; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 10 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `5049ff6`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.23); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 88 h 32 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (88 h 36 min); no tape, marks, signals, `l2tape` or arena page dated 11-19, 11-20 or 11-21 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-20's); the reader counts 19 pass-line days incl. 11-19 … 11-21 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-21 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`845a146e…`); **arena VOID (S85): pages 89 h old; cohort 3 stays at day 1 of 7, one window day left (11-22)**; screen not run; feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-21: 0 resolved on every leg (CB 126 unresolved, no tape); 11-22 registered 144: CB 132, **L1 0 (fifth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-03-24 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 31 (2026-11-21): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-22 after A17.24:** 0 USD a day against 165. Nothing on the chain.

### A17.25 — POO SENSOR — Day 32 (2026-11-22): the channel still silent since 08:12Z on 11-18 (manifest 112 h 33 min old at the read, fifth run in a row), health fails, and no file of 11-19 … 11-22 exists on the channel; the reading of 11-22 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); cohort 3's window closed with 1 of 7 days graded; screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-23; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 11 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `ec1c2b9`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.24); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 112 h 33 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (112 h 37 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-22 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-21's); the reader counts 20 pass-line days incl. 11-19 … 11-22 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-22 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`f8df0317…`); **arena VOID (S85): pages 113 h old; cohort 3's window closed 11-22 with 1 of 7 days graded**; screen not run (no pinned arena for 11-22); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-22: 0 resolved on every leg (CB 126 unresolved, no tape); 11-23 registered 144: CB 132, **L1 0 (sixth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-04-04 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 32 (2026-11-22): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-23 after A17.25:** 0 USD a day against 165. Nothing on the chain.

### A17.26 — POO SENSOR — Day 33 (2026-11-23): the channel still silent since 08:12Z on 11-18 (manifest 136 h 34 min old at the read, sixth run in a row), health fails, and no file of 11-19 … 11-23 exists on the channel; the reading of 11-23 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-24; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 12 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `deb8cd8`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.25); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 136 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (136 h 38 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-23 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-22's); the reader counts 21 pass-line days incl. 11-19 … 11-23 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-23 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`25e201e5…`); **arena VOID (S85): pages 137 h old**; screen not run (no pinned arena for 11-23); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-23: 0 resolved on every leg (CB 126 unresolved, no tape); 11-24 registered 144: CB 132, **L1 0 (seventh day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE (kill test due 11-25); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-04-16 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 33 (2026-11-23): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-24 after A17.26:** 0 USD a day against 165. Nothing on the chain.

### A17.27 — POO SENSOR — Day 34 (2026-11-24): the channel still silent since 08:12Z on 11-18 (manifest 160 h 34 min old at the read, seventh run in a row), health fails, and no file of 11-19 … 11-24 exists on the channel; the reading of 11-24 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); call board 0 resolved; L1 registered 0 for 11-25; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 13 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `bd4f533`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.26); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 160 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (160 h 38 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-24 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-23's); the reader counts 22 pass-line days incl. 11-19 … 11-24 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-24 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`34499f45…`); **arena VOID (S85): pages 161 h old**; screen not run (no pinned arena for 11-24); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-24: 0 resolved on every leg (CB 126 unresolved, no tape); 11-25 registered 144: CB 132, **L1 0 (eighth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; copier row 0 pairs ALIVE (kill test due 11-25, first read by the run of 11-26); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-04-27 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 34 (2026-11-24): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-25 after A17.27:** 0 USD a day against 165. Nothing on the chain.

### A17.28 — POO SENSOR — Day 35 (2026-11-25): the channel still silent since 08:12Z on 11-18 (manifest 184 h 35 min old at the read, eighth run in a row), health fails, and no file of 11-19 … 11-25 exists on the channel; the reading of 11-25 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); the copier row's kill test due, the row prints ALIVE on 0 pairs (F10); call board 0 resolved; L1 registered 0 for 11-26; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 14 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `b6616dc`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.27); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 184 h 35 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (184 h 39 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-25 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-24's); the reader counts 23 pass-line days incl. 11-19 … 11-25 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-25 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`6636eb51…`); **arena VOID (S85): pages 185 h old**; screen not run (no pinned arena for 11-25); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-25: 0 resolved on every leg (CB 126 unresolved, no tape); 11-26 registered 144: CB 132, **L1 0 (ninth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; **copier row: kill test due (2026-11-25), 0 pairs, status printed ALIVE (F10, the operator's)**; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-05-09 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 35 (2026-11-25): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-26 after A17.28:** 0 USD a day against 165. Nothing on the chain.

### A17.29 — POO SENSOR — Day 36 (2026-11-26): the channel still silent since 08:12Z on 11-18 (manifest 208 h 34 min old at the read, ninth run in a row), health fails, and no file of 11-19 … 11-26 exists on the channel; the reading of 11-26 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); the copier row ALIVE on 0 pairs past its kill date (F10); call board 0 resolved; L1 registered 0 for 11-27; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 15 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `b4d409d`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.28); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 208 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (208 h 38 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-26 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-25's); the reader counts 24 pass-line days incl. 11-19 … 11-26 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-26 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`5ae3c3a7…`); **arena VOID (S85): pages 209 h old**; screen not run (no pinned arena for 11-26); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-26: 0 resolved on every leg (CB 126 unresolved, no tape); 11-27 registered 144: CB 132, **L1 0 (tenth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; **copier row: kill test due since 2026-11-25, 0 pairs, status printed ALIVE (F10, the operator's)**; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-05-21 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 36 (2026-11-26): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-27 after A17.29:** 0 USD a day against 165. Nothing on the chain.

### A17.30 — POO SENSOR — Day 37 (2026-11-27): the channel still silent since 08:12Z on 11-18 (manifest 232 h 34 min old at the read, tenth run in a row), health fails, and no file of 11-19 … 11-27 exists on the channel; the reading of 11-27 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); the copier row ALIVE on 0 pairs past its kill date (F10); call board 0 resolved; L1 registered 0 for 11-28; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 16 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `5ab0f8c`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.29); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 232 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (232 h 37 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-27 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-26's); the reader counts 25 pass-line days incl. 11-19 … 11-27 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-27 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`743df318…`); **arena VOID (S85): pages 233 h old**; screen not run (no pinned arena for 11-27); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-27: 0 resolved on every leg (CB 126 unresolved, no tape); 11-28 registered 144: CB 132, **L1 0 (eleventh day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; **copier row: kill test due since 2026-11-25, 0 pairs, status printed ALIVE (F10, the operator's)**; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-06-02 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 37 (2026-11-27): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-28 after A17.30:** 0 USD a day against 165. Nothing on the chain.

### A17.31 — POO SENSOR — Day 38 (2026-11-28): the channel still silent since 08:12Z on 11-18 (manifest 256 h 34 min old at the read, eleventh run in a row), health fails, and no file of 11-19 … 11-28 exists on the channel; the reading of 11-28 is VOID and empty (0 episodes); the reader counts it as a pass-line day, every run 0 (F9); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85); screen not run; book run (0 replay episodes); the copier row ALIVE on 0 pairs past its kill date (F10); call board 0 resolved; L1 registered 0 for 11-29; L2 favorite unchanged at 20.05; fill and maker skipped; all six HALT legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 17 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `3beb399`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.30); 39 passed (23 + 6 + 10). |
| Channel | `b5e9273` (08:12:31Z on 11-18), unchanged since A17.21; 611 files, 0 sha mismatches; **health FAILS: `generated_at` 2026-11-18T08:10:29Z, 256 h 34 min before the read (test: 2 h)**; **0 tape rows in the last 24 h, last row 08:07:00Z on 11-18 (256 h 37 min); no tape, marks, signals, `l2tape` or arena page dated 11-19 … 11-28 (F8)**. |
| Reading (VOID by health) | 0 episodes, 0 signals; nothing to pin but the manifest and marker state (byte-equal to 11-27's); the reader counts 26 pass-line days incl. 11-19 … 11-28 with 0 rows, every run 0 (**F9**); the ledger counts 16 (to 11-18), F4:SOL run 1; no CANDIDATE. |
| Ledger / arena | ledger as of 11-28 = 11-18's rows: 5 ALIVE, 1 RETIRED by rule, all RETIRED BY WORD (A42) (`d47c696b…`); **arena VOID (S85): pages 257 h old**; screen not run (no pinned arena for 11-28); feed unchanged (KEEP 25 / DROP 44 / UNDECIDED 1; cohort 3 OPEN 70); AI board 13 rows unchanged, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-28: 0 resolved on every leg (CB 126 unresolved, no tape); 11-29 registered 144: CB 132, **L1 0 (twelfth day)**, L2/CM 0. Book `verify OK`: F6 / F7 replay 0 episodes; **copier row: kill test due since 2026-11-25, 0 pairs, status printed ALIVE (F10, the operator's)**; `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC, g 0 (date 2027-06-14 as printed); fill, maker and pulled skipped (no register, no `l2tape`). Shots unchanged: L4M RETIRED (kill 1, 1115), L5M RETIRED (kill 1, 341); Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 38 (2026-11-28): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-29 after A17.31:** 0 USD a day against 165. Nothing on the chain.

### A17.32 — Day 39 (2026-11-29): the channel is back (`951c36bc`, 227 commits after `b5e92733`), health holds; 75 episodes, sum −1 731.7 bps (funding excluded); F4:HYPE beat both controls (+19.58 on 15, run 0 → 1); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena graded: cohort 2 unchanged, cohort 3 over its complete window FULL 51 / NONE 18; screen REFUSED (S91) for both; feed cohort 3 KEEP 46 / DROP 24; book run (0 replay episodes); call board CB 0.4365 on 126; L1 registered 132 for 11-30; L2 favorite unchanged at 20.05; maker back (L4M −104.801 on 203 filled); HALT maker legs 0 of 24 h, taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 18 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `c9b93af`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.31); 39 passed (23 + 6 + 10). |
| Channel | `951c36b` (00:15:32Z on 11-30); 227 commits since `b5e9273`, dated hourly from 11-18 09:13Z, pushed after A17.31's read (F8 closes, cause unseen); 666 files, 0 sha mismatches; **health HOLDS: manifest 33 min old, tape and marker active, mtime 1 s**; 15 803 tape rows in 24 h, 0 null, longest gap 11 s. |
| Reading | 75 episodes, sum −1 731.7 bps; F4:HYPE +19.58 net on 15 (run 1), every other run 0; 27 pass-line days, 11-19 … 11-28 now read from the channel's marks; **F11: the channel's `marks_2026-11-18` is now the whole day (134 rows, `b555dc80…`), not A17.21's 17-row pin**; ledger 17 days (`9278c61d…`), 5 ALIVE / 1 RETIRED, all RETIRED BY WORD (A42). |
| Arena / feed | cohort 2 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0; **cohort 3 complete: FULL 51 / PARTIAL 0 / NONE 18 / REFUSED 0**; both runs OK, `--verify` OK; screen REFUSED S91 for both; feed: cohort 3 OPEN 70 → **KEEP 46 / DROP 24 / UNDECIDED 0**; AI board 15 rows, not graded 0 (cohorts 2–3 from page files not on the branch, **F12**); door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-29: CB 126 resolved, loss rate 0.4365; L1 0 (no register); 11-30 registered 292: CB 132, **L1 132 (first since 11-17)**, CM 2, L2 2. Book `verify OK`: F6 / F7 replay 0 episodes over 11-16 … 11-29; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 20.05 USDC (date 2027-06-26 as printed); fill skipped (no register); **maker back: L4M −104.801 on 203 filled (hit 0.291 vs p 0.583), CMM −96.719**; L5M −12.224 on 54; shots L4M RETIRED (1318), L5M RETIRED (395); Thesis: CLOSED (R190). HALT: maker legs 0 of 24 h; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 39 (2026-11-29): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-11-30 after A17.32:** 0 USD a day against 165. Nothing on the chain.

### A17.33 — Day 40 (2026-11-30): the channel publishes hourly (`0ddb42a1`, 24 commits after `951c36bc`), health holds; 98 episodes, sum −3 990.0 bps (funding excluded); no fork beat both controls, every run 0 (F4:HYPE 1 → 0); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena unchanged (cohort 2 FULL 28 / NONE 40, cohort 3 FULL 51 / NONE 18), screen REFUSED (S91) for both; feed unchanged; book run (0 replay episodes); call board CB 0.5000 on 126, L1 0.5159 on 126; L1 registered 132 for 12-01; L2 favorite 20.05 → 22.43; maker L4M −127.828 on 247 filled; HALT maker legs 0 of 24 h, taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 19 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `e7f7680`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.32); 39 passed (23 + 6 + 10). |
| Channel | `0ddb42a` (00:14:56Z on 12-01); 670 files, 0 sha mismatches; **health HOLDS: manifest 40 min old, tape and marker active, mtime 0 s**; 15 589 tape rows in 24 h, 0 null, longest gap 10.8 s. |
| Reading | 98 episodes, sum −3 990.0 bps; no fork above both controls, every run 0; 28 pass-line days; **F13: the channel's `marks_2026-11-29` is now 106 rows (`aac44665…`), not A17.32's 97-row pin**; ledger 18 days (`d067bbbf…`), 5 ALIVE / 1 RETIRED, all RETIRED BY WORD (A42). |
| Arena / feed | cohort 2 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0; cohort 3 FULL 51 / PARTIAL 0 / NONE 18 / REFUSED 0; both runs OK, `--verify` OK; screen REFUSED S91 for both; feed unchanged (cohort 3 KEEP 46 / DROP 24); AI board 15 rows, not graded 0 (F12); door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 11-30: CB 0.5000 on 126, **L1 0.5159 on 126 (first since 11-17)**, CM 0.5000 on 2, L2 0.0000 on 2; 12-01 registered 288: CB 132, L1 132. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. **L2 favorite 22.43 USDC (date 2027-05-26 as printed)**; fill skipped (no register); maker L4M −127.828 on 247 filled (hit 0.271 vs p 0.572), CMM −95.132; L5M −13.750 on 47; shots L4M RETIRED (1565), L5M RETIRED (442); Thesis: CLOSED (R190). HALT: maker legs 0 of 24 h; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 40 (2026-11-30): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-01 after A17.33:** 0 USD a day against 165. Nothing on the chain.

### A17.34 — Day 41 (2026-12-01): the channel publishes hourly (`9b77274f`, 24 commits after `0ddb42a1`), health holds; 74 episodes, sum −2 525.3 bps (funding excluded); F4:SOL beat both controls (run 0 → 1), every other run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); arena unchanged (cohort 2 FULL 28 / NONE 40, cohort 3 FULL 51 / NONE 18), screen REFUSED (S91) for both; feed unchanged; book run (0 replay episodes); call board CB 0.5079 on 126, L1 0.5317 on 126; L1 registered 132 for 12-02; L2 favorite unchanged 22.43; maker L4M −70.971 on 214 filled; HALT maker legs 0 of 24 h, taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; F13 recurs (11-30 133 → 141 rows); R152 missed, 20 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `74a81cc`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.33); 39 passed (23 + 6 + 10). |
| Channel | `9b77274` (00:15:17Z on 12-02); 672 files, 0 sha mismatches; **health HOLDS: manifest 35 min old, tape and marker active, mtime 5 s**; 15 835 tape rows in 24 h, 0 null, longest gap 10.7 s. |
| Reading | 74 episodes, sum −2 525.3 bps; **F4:SOL +145.7 bps on 5, above both controls, run 1**; every other run 0; 29 pass-line days; **F13 recurs: the channel's `marks_2026-11-30` is now 141 rows (`be82b94f…`), not A17.33's 133-row pin**; ledger 19 days (`ae7bcd24…`), 5 ALIVE / 1 RETIRED, all RETIRED BY WORD (A42). |
| Arena / feed | cohort 2 FULL 28 / PARTIAL 1 / NONE 40 / REFUSED 0; cohort 3 FULL 51 / PARTIAL 0 / NONE 18 / REFUSED 0; both runs OK, `--verify` OK; screen REFUSED S91 for both; feed unchanged (cohort 3 KEEP 46 / DROP 24); AI board 15 rows (F12); door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-01: CB 0.5079 on 126, **L1 0.5317 on 126**, CM and L2 0 resolved; 12-02 registered 288: CB 132, L1 132. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. **L2 favorite 22.43 USDC (date 2027-06-05 as printed)**; fill skipped (no register); maker L4M −70.971 on 214 filled (hit 0.388 vs p 0.589), CMM −126.119; L5M −13.088 on 70; shots L4M RETIRED (1779), L5M RETIRED (512); Thesis: CLOSED (R190). HALT: maker legs 0 of 24 h; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 41 (2026-12-01): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-02 after A17.34:** 0 USD a day against 165. Nothing on the chain.

### A17.35 — POO SENSOR — Day 42 (2026-12-02): the channel stopped after `07c25aac` (22:15Z on 12-02), health fails (manifest 2 h 36 min old, tape ends 22:07Z); 70 episodes, sum −2 406.6 bps (funding excluded), VOID by health; no fork beat both controls, every run 0 (F4:SOL 1 → 0); no CANDIDATE (the copy line RETIRED BY WORD, A42); arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board CB 0.4583 on 120, L1 0.4917 on 120; L1 registered 0 for 12-03; L2 favorite unchanged 22.43; maker L4M −66.880 on 206 filled; HALT maker legs 1 of 24 h (22:07Z → 24:00Z), taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; F13 recurs (12-01 106 → 112 rows); R152 missed, 21 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `aea8d0d`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.34); 39 passed (23 + 6 + 10). |
| Channel | `07c25aa` (22:15:06Z on 12-02), no publish at 23:07Z or 00:07Z; 673 files, 0 sha mismatches; **health FAILS: manifest 2 h 36 min old**; tape and marker active as of 22:11Z, mtime 5 s; 14 620 tape rows in 24 h, 0 null, **last row 22:07:03Z, 2 h 41 min before the read (R72 factor 1)**. |
| Reading | **VOID by health**: 70 episodes, sum −2 406.6 bps; no F4 fork above both controls; every run 0; 30 pass-line days as the reader counts them (F9); **F13 recurs: the channel's `marks_2026-12-01` is now 112 rows (`5f67e60c…`), not A17.34's 106-row pin**; ledger 20 days (`1ddfe1a9…`), 5 ALIVE / 1 RETIRED, all RETIRED BY WORD (A42). |
| Arena / feed | **arena VOID (S85): pages 3 h 24 min old**, nothing graded; screen not run; feed unchanged (cohort 3 KEEP 46 / DROP 24); AI board 13 rows, 2 not graded (F12); door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-02: CB 0.4583 on 120, L1 0.4917 on 120, 6 unresolved each; **12-03 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-06-15 as printed); fill skipped (no register); maker L4M −66.880 on 206 filled (hit 0.413 vs p 0.595), CMM −90.113; L5M −4.702 on 67; shots L4M RETIRED (1985), L5M RETIRED (579); Thesis: CLOSED (R190). **HALT: maker legs 1 of 24 h (22:07Z → 24:00Z)**; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 42 (2026-12-02): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-03 after A17.35:** 0 USD a day against 165. Nothing on the chain.

### A17.36 — Day 43 (2026-12-03): the channel publishes hourly (`a051432f`, 00:15:48Z on 12-04; the two publishes A17.35 missed are on the branch now), health holds (manifest 36 min old); 152 episodes, sum −2 487.2 bps (funding excluded); F4:ZEC and F4:NEAR beat both controls (reader runs ZEC 1, NEAR 2; ledger 1 and 1); F4:BTC RETIRED by rule (R106), F7:BTC in the book's ledger; no CANDIDATE (the copy line RETIRED BY WORD, A42); arena graded, both cohorts unchanged, screen REFUSED (S91); feed unchanged; book run (0 replay episodes); call board CB 0.5159 on 126, L1 0 resolved; L1 registered 132 for 12-04; L2 favorite unchanged 22.43; maker L4M −69.888 on 215 filled; HALT maker legs 0 of 24 h, taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; F13 recurs (12-02 84 → 96 rows); R152 missed, 22 days late; R72 names the hand; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.11.18; HEAD `b893d97`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.35); 39 passed (23 + 6 + 10). |
| Channel | `a051432` (00:15:48Z on 12-04), 26 commits after `07c25aa`, incl. 23:15:09Z (12-02) and 00:15:39Z (12-03) not seen at A17.35's read; 678 files, 0 sha mismatches; health holds (manifest 36 min, mtime 5 s, both services active); 15 478 tape rows in 24 h, 2 isolated null rows, longest gap 15.3 s, no hole over 15 min. |
| Reading | 152 episodes, sum −2 487.2 bps; **F4:ZEC +1 219.8 on 19 and F4:NEAR +257.1 on 12 above both controls**; reader runs NEAR 2, ZEC 1 (31 pass-line days); **F13 recurs: the channel's `marks_2026-12-02` is now 96 rows (`2be24b56…`), not A17.35's 84-row pin**; ledger 21 days (`6617d964…`), **F4:BTC RETIRED 2026-12-03 (R106)**, 4 ALIVE / 2 RETIRED, all RETIRED BY WORD (A42). |
| Arena / feed | cohort 2 FULL 28 / PARTIAL 1 / NONE 40, cohort 3 FULL 51 / NONE 18 (unchanged), both `--verify` OK; screen REFUSED (S91); feed unchanged (cohort 3 KEEP 46 / DROP 24); AI board 15 rows, 0 not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-03: CB 0.5159 on 126, L1 0 (0 registered for 12-03); **12-04 registered 288: CB 132, L1 132**. Book `verify OK`: F6 / F7 replay 0 episodes; **F7:BTC RETIRED (R106)**; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-06-25 as printed); fill skipped (no register); maker L4M −69.888 on 215 filled (hit 0.391 vs p 0.567), CMM +13.423; L5M −14.267 on 65; shots L4M RETIRED (2200), L5M RETIRED (644); Thesis: CLOSED (R190). HALT: maker legs 0 of 24 h; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 43 (2026-12-03): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-04 after A17.36:** 0 USD a day against 165. Nothing on the chain.

### A17.37 — POO SENSOR — Day 44 (2026-12-04): the channel stopped after `eb15922e` (12:14:23Z on 12-04; no 06:xx publish), health fails (manifest 12 h 36 min old, tape ends 12:07:02Z); 38 episodes, sum −882.9 bps VOID by health (funding excluded); F4:ETH, F4:SOL, F4:ZEC beat both controls on half a day (reader runs ZEC 2, ETH 1, SOL 1; NEAR 2 → 0); no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board CB 0.4333 on 60, L1 0.4667 on 60, 66 unresolved per leg; L1 registered 0 for 12-05; L2 favorite unchanged 22.43; maker L4M −27.537 on 105 filled; HALT maker legs 11 of 24 h, taker legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; F13 recurs (12-03 254 → 264 rows); R152 missed, 23 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `4354f4a`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.36); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is the last publish**, 11 commits after `a051432`, none at 06:xx; 679 files, 0 sha mismatches; **health fails: manifest 12 h 36 min old** (mtime 4 s, both services active as of 12:10:55Z); 7 630 tape rows in 24 h, 0 null rows, then **no row from 12:07:02Z: a 12 h 40 min hole**. |
| Reading | **VOID by health:** 38 episodes, sum −882.9 bps; F4:ETH +129.5 on 3, F4:SOL +32.5 on 5, F4:ZEC +35.6 on 10 above both controls; reader runs ZEC 2, ETH 1, SOL 1 (32 pass-line days, 12-04 counted by the reader); **F13 recurs: the channel's `marks_2026-12-03` is now 264 rows (`f8a7a6b0…`), not A17.36's 254-row pin**; ledger 22 days (`6d75f885…`), 4 ALIVE / 2 RETIRED, k 4, all RETIRED BY WORD (A42). |
| Arena / feed | **arena VOID (S85: pages 13 h 22 min old)**, nothing graded; screen not run; feed unchanged (cohort 3 KEEP 46 / DROP 24); AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows, cohorts 2 and 3 census not computed. |
| Calls / L2 / book | board 12-04: CB 0.4333 on 60, L1 0.4667 on 60, 66 unresolved per leg; **12-05 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-07-05 as printed); fill skipped (no register); maker L4M −27.537 on 105 filled (hit 0.433 vs p 0.586), CMM −53.804; L5M −0.743 on 53; shots L4M RETIRED (2304), L5M RETIRED (696); Thesis: CLOSED (R190). **HALT: maker legs 11 of 24 h (12:07Z → 24:00Z)**; L2F, L3T, CMF 24 of 24 h (A43.1). |
| Live leg | Day 44 (2026-12-04): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-05 after A17.37:** 0 USD a day against 165. Nothing on the chain.

### A17.38 — POO SENSOR — Day 45 (2026-12-05): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05; health fails (manifest 36 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-05 empty, every run 0 (ZEC 2 → 0); no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-05: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-06; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 24 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `8f679b6`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.37); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.37, 36 h 32 min silent**; 679 files, 0 sha mismatches, manifest byte-equal to A17.37's; **health fails: manifest 36 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-05 as an empty pass-line day, every run 0 (33 pass-line days); pooled numbers unchanged; ledger 22 days (`cf051c27…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 37 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-05: 0 resolved on every leg, CB 126 unresolved (no tape); **12-06 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-07-16 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 45 (2026-12-05): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-06 after A17.38:** 0 USD a day against 165. Nothing on the chain.

### A17.39 — POO SENSOR — Day 46 (2026-12-06): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 or 12-06; health fails (manifest 60 h 37 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-06 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-06: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-07; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 25 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `99beeac`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.38); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.38, 60 h 33 min silent, the third run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.38's; **health fails: manifest 60 h 37 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 or 12-06**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-06 as an empty pass-line day, every run 0 (34 pass-line days); pooled numbers unchanged; ledger 22 days (`a52acaca…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 61 h 23 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-06: 0 resolved on every leg, CB 126 unresolved (no tape); **12-07 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-07-26 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 46 (2026-12-06): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-07 after A17.39:** 0 USD a day against 165. Nothing on the chain.

### A17.40 — POO SENSOR — Day 47 (2026-12-07): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05, 12-06 or 12-07; health fails (manifest 84 h 35 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-07 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-07: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-08; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 26 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `31bcf16`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.39); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.39, 84 h 32 min silent, the fourth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.39's; **health fails: manifest 84 h 35 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05, 12-06 or 12-07**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-07 as an empty pass-line day, every run 0 (35 pass-line days); pooled numbers unchanged; ledger 22 days (`2d86f25a…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 85 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-07: 0 resolved on every leg, CB 126 unresolved (no tape); **12-08 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-08-05 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 47 (2026-12-07): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-08 after A17.40:** 0 USD a day against 165. Nothing on the chain.

### A17.41 — POO SENSOR — Day 48 (2026-12-08): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05, 12-06, 12-07 or 12-08; health fails (manifest 108 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-08 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-08: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-09; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 27 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `311f3d5`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.40); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.40, 108 h 33 min silent, the fifth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.40's; **health fails: manifest 108 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05, 12-06, 12-07 or 12-08**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-08 as an empty pass-line day, every run 0 (36 pass-line days); pooled numbers unchanged; ledger 22 days (`d1e0b4fb…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 109 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-08: 0 resolved on every leg, CB 126 unresolved (no tape); **12-09 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-08-16 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 48 (2026-12-08): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-09 after A17.41:** 0 USD a day against 165. Nothing on the chain.

### A17.42 — POO SENSOR — Day 49 (2026-12-09): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-09; health fails (manifest 132 h 42 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-09 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-09: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-10; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 28 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `33bc0ea`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.41); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.41, 132 h 38 min silent, the sixth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.41's; **health fails: manifest 132 h 42 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-09**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-09 as an empty pass-line day, every run 0 (37 pass-line days); pooled numbers unchanged; ledger 22 days (`e0bb3cef…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 133 h 28 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-09: 0 resolved on every leg, CB 126 unresolved (no tape); **12-10 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-08-26 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 49 (2026-12-09): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-10 after A17.42:** 0 USD a day against 165. Nothing on the chain.

### A17.43 — POO SENSOR — Day 50 (2026-12-10): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-10; health fails (manifest 156 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-10 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-10: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-11; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 29 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `377cdf4`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.42); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.42, 156 h 33 min silent, the seventh run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.42's; **health fails: manifest 156 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-10**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-10 as an empty pass-line day, every run 0 (38 pass-line days); pooled numbers unchanged; ledger 22 days (`b9c3a823…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 157 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-10: 0 resolved on every leg, CB 126 unresolved (no tape); **12-11 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-09-06 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 50 (2026-12-10): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-11 after A17.43:** 0 USD a day against 165. Nothing on the chain.

### A17.44 — POO SENSOR — Day 51 (2026-12-11): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-11; health fails (manifest 180 h 35 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-11 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-11: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-12; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 30 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `12d42da`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.43); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.43, 180 h 32 min silent, the eighth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.43's; **health fails: manifest 180 h 35 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-11**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-11 as an empty pass-line day, every run 0 (39 pass-line days); pooled numbers unchanged; ledger 22 days (`b7c17f44…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 181 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-11: 0 resolved on every leg, CB 126 unresolved (no tape); **12-12 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-09-17 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 51 (2026-12-11): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-12 after A17.44:** 0 USD a day against 165. Nothing on the chain.

### A17.45 — POO SENSOR — Day 52 (2026-12-12): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-12; health fails (manifest 204 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-12 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-12: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-13; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 31 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `e9976d5`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.44); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.44, 204 h 32 min silent, the ninth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.44's; **health fails: manifest 204 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-12**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-12 as an empty pass-line day, every run 0 (40 pass-line days); pooled numbers unchanged; ledger 22 days (`00c0584f…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 205 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-12: 0 resolved on every leg, CB 126 unresolved (no tape); **12-13 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-09-27 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 52 (2026-12-12): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-13 after A17.45:** 0 USD a day against 165. Nothing on the chain.

### A17.46 — POO SENSOR — Day 53 (2026-12-13): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-13; health fails (manifest 228 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-13 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-13: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-14; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 32 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `736395e`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.45); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.45, 228 h 32 min silent, the tenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.45's; **health fails: manifest 228 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-13**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-13 as an empty pass-line day, every run 0 (41 pass-line days); pooled numbers unchanged; ledger 22 days (`52b8bf65…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 229 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-13: 0 resolved on every leg, CB 126 unresolved (no tape); **12-14 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-10-08 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 53 (2026-12-13): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-14 after A17.46:** 0 USD a day against 165. Nothing on the chain.

### A17.47 — POO SENSOR — Day 54 (2026-12-14): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-14; health fails (manifest 252 h 38 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-14 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-14: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-15; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 33 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `7135468`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.46); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.46, 252 h 35 min silent, the eleventh run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.46's; **health fails: manifest 252 h 38 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-14**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-14 as an empty pass-line day, every run 0 (42 pass-line days); pooled numbers unchanged; ledger 22 days (`437c86b8…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 253 h 24 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-14: 0 resolved on every leg, CB 126 unresolved (no tape); **12-15 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-10-19 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 54 (2026-12-14): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-15 after A17.47:** 0 USD a day against 165. Nothing on the chain.

### A17.48 — POO SENSOR — Day 55 (2026-12-15): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-15; health fails (manifest 276 h 35 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-15 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-15: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-16; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 34 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `b6c5d2e`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.47); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.47, 276 h 32 min silent, the twelfth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.47's; **health fails: manifest 276 h 35 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-15**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-15 as an empty pass-line day, every run 0 (43 pass-line days); pooled numbers unchanged; ledger 22 days (`78f030e8…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 277 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-15: 0 resolved on every leg, CB 126 unresolved (no tape); **12-16 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-10-29 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 55 (2026-12-15): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-16 after A17.48:** 0 USD a day against 165. Nothing on the chain.

### A17.49 — POO SENSOR — Day 56 (2026-12-16): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-16; health fails (manifest 300 h 37 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-16 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-16: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-17; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 35 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `cfdded5`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.48); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.48, 300 h 33 min silent, the thirteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.48's; **health fails: manifest 300 h 37 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-16**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-16 as an empty pass-line day, every run 0 (44 pass-line days); pooled numbers unchanged; ledger 22 days (`70f64264…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 301 h 23 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-16: 0 resolved on every leg, CB 126 unresolved (no tape); **12-17 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-11-09 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 56 (2026-12-16): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-17 after A17.49:** 0 USD a day against 165. Nothing on the chain.

### A17.50 — POO SENSOR — Day 57 (2026-12-17): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-17; health fails (manifest 324 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-17 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-17: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-18; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 36 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `6bb7af0`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.49); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.49, 324 h 32 min silent, the fourteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.49's; **health fails: manifest 324 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-17**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-17 as an empty pass-line day, every run 0 (45 pass-line days); pooled numbers unchanged; ledger 22 days (`0358a3d5…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 325 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-17: 0 resolved on every leg, CB 126 unresolved (no tape); **12-18 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-11-20 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 57 (2026-12-17): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-18 after A17.50:** 0 USD a day against 165. Nothing on the chain.

### A17.51 — POO SENSOR — Day 58 (2026-12-18): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-18; health fails (manifest 348 h 36 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-18 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-18: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-19; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 37 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `eed62a0`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.50); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.50, 348 h 33 min silent, the fifteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.50's; **health fails: manifest 348 h 36 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-18**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-18 as an empty pass-line day, every run 0 (46 pass-line days); pooled numbers unchanged; ledger 22 days (`c0c8e9af…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 349 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-18: 0 resolved on every leg, CB 126 unresolved (no tape); **12-19 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-12-01 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 58 (2026-12-18): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-19 after A17.51:** 0 USD a day against 165. Nothing on the chain.

### A17.52 — POO SENSOR — Day 59 (2026-12-19): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-19; health fails (manifest 372 h 35 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-19 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-19: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-20; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 38 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `be67850`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.51); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.51, 372 h 32 min silent, the sixteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.51's; **health fails: manifest 372 h 35 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-19**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-19 as an empty pass-line day, every run 0 (47 pass-line days); pooled numbers unchanged; ledger 22 days (`0147e950…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 373 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-19: 0 resolved on every leg, CB 126 unresolved (no tape); **12-20 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-12-12 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 59 (2026-12-19): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-20 after A17.52:** 0 USD a day against 165. Nothing on the chain.

### A17.53 — POO SENSOR — Day 60 (2026-12-20): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-20; health fails (manifest 396 h 38 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-20 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-20: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-21; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 39 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `a889e76`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.52); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.52, 396 h 34 min silent, the seventeenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.52's; **health fails: manifest 396 h 38 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-20**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-20 as an empty pass-line day, every run 0 (48 pass-line days); pooled numbers unchanged; ledger 22 days (`ea91dbe1…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 397 h 24 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-20: 0 resolved on every leg, CB 126 unresolved (no tape); **12-21 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2027-12-23 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 60 (2026-12-20): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-21 after A17.52:** 0 USD a day against 165. Nothing on the chain.

### A17.54 — POO SENSOR — Day 61 (2026-12-21): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-21; health fails (manifest 420 h 35 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-21 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-21: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-22; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 40 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `3fd5ed7`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.53); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.53, 420 h 32 min silent, the eighteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.53's; **health fails: manifest 420 h 35 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-21**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-21 as an empty pass-line day, every run 0 (49 pass-line days); pooled numbers unchanged; ledger 22 days (`1f209019…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 421 h 21 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-21: 0 resolved on every leg, CB 126 unresolved (no tape); **12-22 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2028-01-03 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 61 (2026-12-21): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-22 after A17.53:** 0 USD a day against 165. Nothing on the chain.

### A17.55 — POO SENSOR — Day 62 (2026-12-22): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-22; health fails (manifest 444 h 38 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-22 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-22: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-23; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 41 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `e330130`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.54); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.54, 444 h 34 min silent, the nineteenth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.54's; **health fails: manifest 444 h 38 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-22**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-22 as an empty pass-line day, every run 0 (50 pass-line days); pooled numbers unchanged; ledger 22 days (`82740beb…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 445 h 24 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-22: 0 resolved on every leg, CB 126 unresolved (no tape); **12-23 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2028-01-14 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 62 (2026-12-22): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-23 after A17.54:** 0 USD a day against 165. Nothing on the chain.

### A17.56 — POO SENSOR — Day 63 (2026-12-23): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-23; health fails (manifest 468 h 37 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-23 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-23: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-24; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 42 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `a6a4a00`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.55); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.55, 468 h 33 min silent, the twentieth run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.55's; **health fails: manifest 468 h 37 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-23**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-23 as an empty pass-line day, every run 0 (51 pass-line days); pooled numbers unchanged; ledger 22 days (`7da84371…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 469 h 22 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-23: 0 resolved on every leg, CB 126 unresolved (no tape); **12-24 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2028-01-25 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 63 (2026-12-23): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-24 after A17.55:** 0 USD a day against 165. Nothing on the chain.

### A17.57 — POO SENSOR — Day 64 (2026-12-24): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-24; health fails (manifest 492 h 40 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-24 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-24: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-25; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 43 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `d934d6b`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.56); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.56, 492 h 36 min silent, the twenty-first run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.56's; **health fails: manifest 492 h 40 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-24**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-24 as an empty pass-line day, every run 0 (52 pass-line days); pooled numbers unchanged; ledger 22 days (`a0ea236b…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 493 h 26 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-24: 0 resolved on every leg, CB 126 unresolved (no tape); **12-25 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2028-02-05 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 64 (2026-12-24): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-25 after A17.56:** 0 USD a day against 165. Nothing on the chain.

### A17.58 — POO SENSOR — Day 65 (2026-12-25): the channel has published nothing since `eb15922e` (12:14:23Z on 12-04), no file for 12-05 … 12-25; health fails (manifest 516 h 38 min old, tape ends 12:07:02Z on 12-04); 0 episodes, VOID by health; reader counts 12-25 empty, every run 0; no CANDIDATE (the copy line RETIRED BY WORD, A42); ledger 22 days, k 4, ZEC 2, SOL 1; arena VOID (S85), screen not run; feed unchanged; book run (0 replay episodes); call board 12-25: 0 resolved, CB 126 unresolved; L1 registered 0 for 12-26; L2 favorite unchanged 22.43; fill, maker and pulled skipped; HALT all six legs 24 of 24 h; L4M and L5M stay RETIRED, the thesis CLOSED (R190); door OPEN 0 of 20; R152 missed, 44 days late; R72 names the sensor; no live leg (A42 R178)

| gate | evidence |
|---|---|
| Preflight | Python 3.13.18; HEAD `391937d`; `marker.py`, `families.json` hold; `forward.py` = `b33b9282…`, not POO_DAILY's pin `6fd373b8…` (as A17.12–A17.57); 39 passed (23 + 6 + 10). |
| Channel | **`eb15922` (12:14:23Z on 12-04) is still the last publish: 0 commits since A17.57, 516 h 34 min silent, the twenty-second run on the same head**; 679 files, 0 sha mismatches, manifest byte-equal to A17.57's; **health fails: manifest 516 h 38 min old**; **0 tape rows in the 24 h before the read; no tape, marks, signals or `l2tape` file for 12-05 … 12-25**. |
| Reading | **VOID by health: 0 episodes**; the reader counts 12-25 as an empty pass-line day, every run 0 (53 pass-line days); pooled numbers unchanged; ledger 22 days (`51ba149f…`), 4 ALIVE / 2 RETIRED, k 4, ZEC 2, SOL 1, all RETIRED BY WORD (A42); no marks or signals pinned (none exist). |
| Arena / feed | **arena VOID (S85: pages 517 h 24 min old)**, nothing graded; screen not run; feed unchanged; AI board 13 rows, 2 record rows not graded; door `OPEN 0 of 20`, 0 rows. |
| Calls / L2 / book | board 12-25: 0 resolved on every leg, CB 126 unresolved (no tape); **12-26 registered 144: CB 132, L1 0**. Book `verify OK`: F6 / F7 replay 0 episodes; copier row ALIVE on 0 pairs past its kill date (F10); `STARLINK: not ready (0 of 7 pairs)`. L2 favorite 22.43 USDC (date 2028-02-16 as printed); fill, maker, pulled skipped (no register, no `l2tape`); shots unchanged, L4M and L5M RETIRED; Thesis: CLOSED (R190). **HALT: all six legs 24 of 24 h.** |
| Live leg | Day 65 (2026-12-25): no live leg — the standing go released by the operator's word (A42 R178); flat. |

**Income row (R81), 2026-12-26 after A17.57:** 0 USD a day against 165. Nothing on the chain.
