# HB-4020X efficiency — December 2026 follow-up, issue #625

OmniBattery v2.0.1. The experimental mixed-input efficiency sensor is a separate diagnostic patch, with 30-minute matching/publication. It does not replace the stock charge/discharge efficiency sensor or drive arbitrage.

## December 14: low-power PV charging

The 26 rows of `dec14_low_pv_counter_aligned_intervals.csv` are the earlier native-counter-aligned analysis, covering 09:00–12:05 local time. Each power channel was integrated over the indicated interval; aggregate ratios use sums of energy, not averages of individual interval ratios. Column names include units. No independent AC reference is included in this file. AC input is reported by Hoymiles; zero telemetry is not proof of zero physical AC input. The first intervals have very low and variable apparent efficiency; no windows are cherry-picked for the aggregate.

Totals (Wh): PV 458.508; reported AC input 31.374; reported battery power 490.051; integrated V×I 322.897; native charge counter increase 328.000. Native/reported battery = 66.93%; V×I/reported battery = 65.89%. Average PV ≈149 W. This V×I ratio includes PV and is an offline calculation, **not** the stock PV-gated AC charging efficiency. The post-10:30 subwindow has PV 323.870 Wh, reported AC 31.374 Wh, reported battery 355.430 Wh, native 282 Wh, V×I 270.983 Wh (79.34% and 76.24% against reported battery); this documents stronger sun later in the session.

## December 23–24: night-time AC-only charging

Test conditions: zero PV by operating condition (PV telemetry not included in this export), continuous grid charging at ~800 W, 44.6% to 70.4% SOC, 22:54:57–00:36:06 local Europe/Paris. Exported from HA, 10,148 rows; sensor identifiers have been replaced with descriptive labels, native kWh values converted to Wh, numeric precision preserved to source resolution, timestamps retain local UTC offset. SOC has a brief erroneous zero at midnight and is not used for energy accounting.

Files:
- `dec23_ac_only_anonymized_history.csv`: event-driven HA history for seven sensors. AC and independent 3CT signed positive for export; reported battery power positive for charge. Voltage/current sampled sparsely. Raw transitions and midnight reset retained.
- `dec23_ac_only_counter_aligned_intervals.csv`: energies reconstructed by holding last recorded sensor state over each interval, with explicit inclusion flags. V×I is approximate when samples span a charging transition; use stable_comparison for definitive V×I comparison. The midnight reset interval has no known native increment; do not treat it as zero or subtract across reset. patch_matching_reconstruction selects the intervals whose sums reproduce the before/after patch counter increments.
- `dec23_efficiency_sensor_snapshots.csv`: actual user-recorded sensor attributes. Blank cells mean unavailable, not zero. Stock charge efficiency was null before the night charge; small pre-existing charging counters are not precisely known. Stock discharge counters are lifetime, not a discharge test of this session. The diagnostic patch snapshots have small discharge deltas outside the matched charge leg; no discharge efficiency is inferred for this specific session.

Full active charge (22:54:57–00:36:06): AC port import 1,342.53 Wh; independent branch clamp import 1,333.55 Wh. No exposed PV contribution was intended. Before/after standby is not counted in these totals.

Matched patch intervals, 23:00:00.607–23:55:00.602 and 00:05:01.620–00:40:00.601: reported battery 1,143.103765 Wh, native charge 1,096 Wh, AC port 1,142.616848 Wh, 3CT 1,135.121674 Wh. The actual patch deltas are 1,096 Wh / 1,143.11 Wh = 95.88%; against AC port 95.92%, against 3CT 96.55%.

Stable comparison intervals omit end transition: 23:00:00.607–23:55:00.602 and 00:05:01.620–00:34:59.600. Native 1,083 Wh; AC port 1,129.627496 Wh; V×I 1,038.584382 Wh; 3CT 1,121.899264 Wh. Against the same AC port: 95.87% native, 91.94% V×I. Stock reported charge efficiency 93.49%, with 1.284 kWh AC, 1.2003 kWh DC. The offline result is not an exact replay of coordinator sampling. Both measured charge legs exceed the requested 1 kWh threshold.

## Earlier reference

November 28 evidence remains in the previous follow-up folder. 343.84 Wh PV + 13.64 Wh reported AC (12.76 Wh independent AC), 357.45 Wh reported battery, 315 Wh native: 88.12% or 88.33% using solar plus 3CT. The AC input may be auxiliary consumption rather than cell charging. No isolated PV conversion efficiency or internal inverter topology can be established solely from these measurements. The three experiments demonstrate apparent efficiencies in their respective operating conditions; they do not isolate the effect of power from the effect of the input path.

No round-trip efficiency is inferred for any individual charge-only experiment.
