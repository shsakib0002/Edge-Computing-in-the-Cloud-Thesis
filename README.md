# Edge Computing in the Cloud: Improving Latency-Sensitive Applications with AWS

BSc thesis (Computer Science and Engineering, City University, Dhaka, December 2023) — corrected report and IEEE conference paper, prepared December 2026.

**Author:** MD Sakib Hasan (MSc in IT System Security, Bangladesh University of Professionals, Dhaka)
**Supervisor / co-author:** Sraboni Ghosh Joya (Lecturer, Department of Computer Science and Engineering, City University, Savar, Dhaka)

## What this is

A 2023 undergraduate thesis that designed an AWS Wavelength-based deployment for Bangladesh and reported network measurements from local Internet Service Providers (ISPs). In December 2026 the thesis was corrected, verified by recomputation, and rewritten as a conference paper.

## Status

- **Corrected thesis report:** `CORRECTED-REPORT.md` — the full thesis text with copy-paste errors fixed, the §5.8/§5.9 contradiction resolved from the figures, and a rebuilt, verified bibliography.
- **IEEE paper:** `IEEE-PAPER-ICFEC2027.pdf` — "Auditing Thesis-Reported Edge-Network Performance Claims for Bangladesh: An AWS Wavelength Case Study", submitted to **ICFEC 2027** (11th IEEE International Conference on Fog and Edge Computing, Dallas, 24–27 May 2027), Submission 14, **under review** (notification expected 20 January 2027).

## Reported results (from the thesis figures, verified by recomputation)

For the five ISPs measured before and after the reported deployment: upload and download speeds rose by about 50%, while jitter fell by about 37.6%, latency by about 40%, and packet loss by about 40% on average. Reported gaming pings improved by 34.7–48.6% across eight games. Every reported figure was recomputed from the thesis figures and found internally consistent.

## Honest limits

- The thesis's own VPC screenshot shows no Wavelength subnet or Carrier Gateway, so a Wavelength deployment is not evidenced by the thesis documents.
- The reported CloudShell speed test is a Seoul-region-to-Japan observation (upload 115.12 Mbps), not a Bangladesh 5G measurement.
- The before/after comparison is uncontrolled; no raw logs, sample sizes, test dates, benchmark code, or cost data are available.
- The paper therefore frames the Wavelength benefit as a hypothesis supported by consistent reported figures, not as established proof. A current-context note (December 2026) records that neither Seoul nor Mumbai appears on the official AWS Wavelength zone list, so the 2023 data are a historical baseline.

## Repository contents

- `AWS.Project.pdf` — the original 2023 thesis as submitted (55 pages).
- `CORRECTED-REPORT.md` — corrected full thesis report (17,595 words).
- `IEEE-PAPER-ICFEC2027.pdf` — the IEEE conference paper as submitted to ICFEC 2027 (3 pages).
- `ANALYSIS.md` — recomputed statistics, verification tables, and audit reconciliation.
- `DATA-INVENTORY.md` — inventory of the existing data, what is still missing, and funding/venue notes.

## Notes

- No cost-efficiency claim is made anywhere: the thesis contains no cost data. Cost is future work.
- No benchmark code or raw measurement logs survive from 2023; none is included here. If the original project files are found, they will be added.
- Funding: none received for this work. The ICT Division research fellowship and AWS Cloud Credit for Research (up to $5,000 in credits) are noted in `DATA-INVENTORY.md` as options for re-running the benchmarks later.
