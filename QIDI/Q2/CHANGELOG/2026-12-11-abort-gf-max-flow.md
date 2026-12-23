# 2026-12-11 — abort_gf, max_flow, QMAX= and Stage 1's equilibrium limits

## Why

The strain gauge is part of the hotend, so swapping the hotend swaps the
load cell. A Phaetus Conch on a Q2 reads **180 counts/gf** (10 points, 220 to
1702 g against a scale, drift-corrected fit, R² 0.99995).

With `counts_per_gf` set right, the hardcoded 1650 gf force abort still gets
in the way. PETG at 250 °C on that hotend read ~900 gf at 5 mm³/s, ~2,100 at
15, ~3,650 at 25 and ~3,930 at 26. So 1650 gf stops Stage 1 near 11 mm³/s
(interpolated), below what that filament prints at every day, and Stage 3
measures PA at fractions of that. Nothing in the .cfg could change it.

Two further needs:
- Stage 1's search went up to 60 mm³/s, past the hotend's rated flow
  (Phaetus gives 33 mm³/s for the Conch). There was no way to cap it.
- Stage 1's equilibrium tests (force sd over 35 gf, drift never under
  6 gf/s) were tuned on the stock cell. On the Conch, a step at 25 mm³/s
  whose force had levelled off, with no skip, read an sd of 40.1 gf, which
  fails "variance" at 35.

## What changed

All new options default to the old behaviour, so a .cfg that doesn't set
them runs exactly as before.

- `abort_gf` (default 1650) in `[qidi_flow_ramp]`, `[qidi_flow_bed_search]`,
  `[qidi_pa_measure]` and `[qidi_pa_bed_measure]`: the force abort, in the
  same gf the console prints. `ABORT_COUNTS=` still overrides it for one run.
- `max_flow` (default: the search's old 60 mm³/s ceiling) in
  `[qidi_flow_ramp]` and `[qidi_flow_bed_search]`: the search never commands
  more, a larger `MAXQ=` is refused, and if nothing fails below it, it is
  taken as the limit (said so in the console).
- `max_flow` (default unset) in `[qidi_pa_envelope]`: a `QMAX` above it is
  refused.
- `QMAX=` on `QIDI_AUTO_CALIBRATE` and `QIDI_AUTO_CALIBRATE_BED`: uses a
  given max flow (e.g. from a slicer flow test) and skips Stage 1. Checked
  against `[qidi_pa_envelope]`'s `max_flow` before anything heats or moves.
  `DRY=1` now leaves out Stage 1 with `QMAX=` or `SKIP_FLOW=1`, where it used
  to list it regardless, and numbers the plan's steps without gaps. The
  opening line says "flow search, then PA" only when Stage 1 will run.
- `variance_gf` (default 35) and `settled_slope_gf_s` (default 6) in
  `[qidi_flow_ramp]` and `[qidi_flow_bed_search]`: Stage 1's "variance" and
  "no equilibrium" limits. `VARIANCE_ABORT=` still overrides the first for
  one run.
- Each Stage 1 step in `flow_ramp.json` records `t0`, its start on Klipper's
  reactor clock, so a step can be lined up with other logs from the same
  Klipper. The reports also record `counts_per_gf`, `variance_gf` and
  `settled_slope_gf_s`.
- `qidi_calibration_q2.cfg` documents all of them, commented out at their
  defaults.

`tests/test_abort_gf_max_flow.py` (new, 59 checks):
- the defaults are unchanged;
- each abort follows `abort_gf`;
- the search stops at `max_flow` and takes it as the limit;
- `QMAX` above `max_flow` is refused by the envelope and both orchestrators,
  before anything runs;
- `DRY=1` shows the plan that will really run, numbered without gaps, and
  the opening line mentions the flow search only when it runs;
- noise and drift that fail at 35 / 6 pass when the limits are raised, and
  `VARIANCE_ABORT=` still wins.

Every existing suite still passes.

## Measured with it on a Q2 + Conch

2026-12-23, Sunlu PETG at 250 °C, `counts_per_gf` 180, `abort_gf` 5000,
`max_flow` 30, `variance_gf` 45, `settled_slope_gf_s` 8, bed routine:
- **Stage 1:** limit 25, working max 21.0 mm³/s, against a slicer flow
  test's visible onset of defects at 26.9. At 26 and 27.5 the force kept
  climbing for the whole hold, and at 30 it ran away to the 5000 gf abort in
  3.4 s.
- **Stage 3** (`QMAX=22`): K 0.0554@3.3, 0.0613@5.3, 0.0524@8.5,
  0.0449@13.7, 0.0444@22, confidence 66-74.

## Not changed

`QIDI/Max4` and `QIDI/Plus5` keep the hardcoded limits. Porting is the same
change to the same functions, if anyone puts a different hotend on those.
