# demo-delhi-dumpsite-monitor
Pilot demo dashboard tracking daily biomining remediation, fresh waste intake, active trommels, and safety alerts across Delhi's Okhla, Bhalswa, and Ghazipur dumpsites. Built with sample data as an independent civic-tech prototype.
# Delhi Dumpsite Daily Monitor

Pilot demo dashboard tracking daily biomining remediation, fresh waste intake, active trommels, and safety alerts across Delhi's Okhla, Bhalswa, and Ghazipur dumpsites.

> **Disclaimer:** Daily figures are **SAMPLE data**, not real operations. This is an independent civic-tech prototype, not an official MCD system.

## Live Demo
[View Dashboard](https://himanshu5698g.github.io/demo-delhi-dumpsite-monitor/)

## Features
- **All-Sites & Individual Site Views:** Switch between combined totals and Okhla, Bhalswa, or Ghazipur snapshots.
- **Historical Tracking:** Select daily snapshots (e.g., 29 Nov 2026 – 28 Dec 2026) and compare Day 1 peak vs. current waste left.
- **Key Metrics & Alerts:** Tracks legacy remediated (MT), fresh waste dumped (MT), net balance, active trommels, operating hours, pace status, and safety alerts.
- **Supervisor End-of-Day Entry:** Form to log daily metrics (saved locally in the browser only; does not sync across devices).
- **Reports & Data:** Export 30-day CSV, generate PDF daily summary, download a CSV template, or import daily CSVs.

## Data Notes
- Legacy-waste stock and target months follow MCD figures reported to Rajya Sabha on 28 Dec 2026 (*The Patriot*). The report uses "million tonnes"; this demo reads them as lakh tonnes to match earlier reporting. Verify before official use.
- Day 1 tonnage (Okhla 60, Bhalswa 80, Ghazipur 140 lakh MT, July 2019) is from the DPCC status report to the National Green Tribunal.
- Changes after 28 Dec 2026 use sample demo data.
- AQI bands follow India's National AQI categories; methane (% LEL) alert levels are placeholders to agree with site safety staff.
