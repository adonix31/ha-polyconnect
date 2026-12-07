# Hoymiles HB-4020X — 28 Nov 2026 PV-only test (cleaned counter checkpoints)

Operator conditions: AC charging disabled; device kept on-grid during steady charging. Unplugging the on-grid AC connection stopped PV charging in repeated checks; operator observed solar charging when backup/off-grid output was enabled. No separate AC port energy/voltage history accompanies this dataset, so treat PV-only as an operator-established condition, not independently proven by this CSV.

The solar-integral kWh value is the latest nearby (~1 s) sample of a Home Assistant Integral helper on the integration's reported Hoymiles Solar Power sensor. `chg_e` is the HA scaled native charging-energy counter (kWh). Local time is Europe/Paris on 2026-11-28. Entity IDs and hardware identifiers are excluded.

**Selected steady 14:40:03–15:20:04:** delta native = 4.352 − 4.037 = 0.315 kWh; delta solar = 0.457812152 − 0.113972580 = 0.343839572 kWh; observed ratio = **91.61%**. No correction for conversion boundaries or counter-lag is made. SOC was ~92% at start and ~97–98% by end.

Some earlier transitions include PV=0 when AC was unplugged and/or the off-grid port was toggled. Avoid computing an efficiency from the entire record because of transient / counter timing offsets. Full 4,830-row cleaned history export is available from the reporter separately.

```csv
local_time,native_charge_kwh,solar_integral_kwh
14:25:02,3.960000000,0.039063107
14:30:01,3.968000000,0.047464822
14:35:01,4.009000000,0.081760743
14:40:03,4.037000000,0.113972580
14:45:03,4.078000000,0.159383533
14:50:02,4.120000000,0.204199453
14:55:03,4.161000000,0.248491174
15:00:02,4.201000000,0.291806137
15:05:03,4.241000000,0.334627393
15:10:02,4.280000000,0.376400560
15:15:04,4.316000000,0.417706484
15:20:04,4.352000000,0.457812152
```
