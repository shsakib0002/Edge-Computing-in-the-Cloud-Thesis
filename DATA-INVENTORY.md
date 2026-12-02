# Edge Computing Thesis — Data Inventory & Gaps (Orion, 2 Dec 2026)

Source: `AWS.Project.pdf` (BSc thesis, City University, Dec 2023, supervisor Sraboni
Ghosh Joya) + `README.md` in this repo. Repo contains ONLY these two files — the
`/src`, `/docs`, `/data`, `/results` folders named in the README do NOT exist.

## Numbers that exist in the thesis (with location)
- CloudShell speedtest (Ch 4.13): download 317.99 Mbps, upload 112.04 Mbps,
  ping 63.227 ms. (Single run — no sample size, no time/date recorded.)
- After AWS Wavelength, per ISP (Ch 5.8, Fig 5.2): upload 29.7–38.4 Mbps,
  download 39.6–48.6 Mbps, jitter 1.3–1.8 ms, latency 7.4–10.3 ms, packet loss
  from 0.1% (upper end cut off in text — read from Fig 5.2).
- Top 10 Bangladesh ISPs (Ch 5.7, Fig 5.1): ICC Communication upload 23.4 Mbps /
  download 29.8 Mbps; Link3 Technologies upload 25.6 Mbps (higher than ICC —
  thesis notes this may be different test methods/locations).
- Gaming ping (Ch 5.10, Fig 5.6/5.7): LoL Ping Test + World Ping Test — values
  are inside the figures only, not in the text.
- Comparison table (Ch 5.9, Fig 5.4/5.5): "all ISPs increased upload/download
  speeds by 50%" — baseline numbers are inside the figures only.

## CRITICAL problems to fix before any IEEE submission
1. **Contradiction Ch 5.8 vs Ch 5.9 — RESOLVED 2 Dec 2026 (from the figures):**
   Fig 5.4 (Comparison Table) shows NEGATIVE changes: jitter -35.5 to -39.1%,
   latency -39.8 to -40.3%, packet loss -33.3 to -50%; speeds +50%. The §5.9
   prose dropped the minus signs and wrote "increased". Every Fig 5.4 value was
   verified by recomputation from Fig 5.1 + Fig 5.2 (e.g. Link3 latency
   (7.4-12.3)/12.3 = -39.8%). So speeds rose ~50% and jitter/latency/packet
   loss FELL ~36–39%/~40%/~33–50%. §5.9 must be rewritten with the correct
   signs, not deleted. (Small mix-up remains: §5.9's jitter range "35.5–40.3"
   borrows 40.3 from the latency column; the true jitter range is 35.5–39.1%.)
2. **Copy-paste errors:** §3.3 says the hardware is for "prediction of election
   results using social media" (wrong topic). Table 2.2 caption says
   "dictionary-based approaches for predicting results from social media".
   Both must be rewritten.
3. **Objectives (§1.2) are garbled:** items i–iv read like definitions, not
   research objectives. Rewrite as 3–4 clear objectives.
4. **No cost data:** abstract claims "cost efficiency" but Chapter V has no cost
   numbers. Either add AWS cost data or drop the claim.
5. **No statistics:** no sample sizes, no repetitions, no mean/std-dev/confidence
   intervals, no test dates/times. IEEE reviewers expect these.
6. **Baseline unclear:** the "before" measurements and the "after" measurements
   use different setups (ISP speedtests vs Wavelength zone). State the exact
   test setup for both, or the comparison is not valid.
7. **Seoul Wavelength Zone:** the nearest zone to Bangladesh is Seoul
   (ap-northeast-2). Say this explicitly; the "for Bangladesh" claims rest on
   Seoul measurements, not a local zone.

## Data that is LACKING (must be collected — cannot be invented)
- Raw measurement logs (ping/traceroute outputs, speedtest runs with timestamps).
- The benchmark tool source code (README says /src — missing).
- Per-ISP before/after tables in text form (currently figures only).
- Number of runs per measurement, and variability (std-dev).
- AWS cost figures (EC2/Wavelength hourly cost vs public subnet).
- Reproducibility info: instance types, exact commands, dates.

## What Orion CAN do (no fabrication)
- Extract the existing numbers into clean tables (this file).
- Rewrite the paper into IEEE conference format once data is fixed.
- Research funding sources and suitable IEEE venues (in progress).
- Write the measurement plan so Sakib can re-run the tests and fill the gaps.

## What Orion CANNOT do
- Invent benchmark numbers or results (research misconduct — would kill the paper).
- Run AWS Wavelength experiments (no AWS access/credentials; Wavelength usage costs money).
- Submit to IEEE (needs his IEEE account, author details; any fee is his decision).

## Funding + venues (researched 2 Dec 2026 — verify before applying)
### Funding
- **ICT Division research fellowship** (ims.ictd.gov.bd): MSc level eligible, open
  year-round, 2026–27 call memo 28 Sep 2026. BEST FIT. Amounts for current
  cycle not verified.
- **AWS Cloud Credit for Research**: up to $5,000 in AWS credits for grad
  students, rolling, review 90–120 days. BEST FIT for re-running the Wavelength
  benchmarks with fresh data. Credits, not cash.
- **NOT eligible:** NST Fellowship (BSc CGPA 2.92 < minimum 3.2/3.4); UGC
  grants (teachers only, 2026–27 cycle closed 22 Nov 2026); BUP internal
  grants (faculty only); ICT startup grants (business, not research).
- IEEE has no publication-funding grant; its scholarships (Merwin etc.) are
  leadership awards, not research funding.

### Venues (deadlines checked 2 Dec 2026)
- **ICFEC 2027** (Dallas, 24–27 May 2027): poster track 4 pp, deadline
  20 Dec 2026. Best topical fit but very soon + USA travel.
- **IEEE Cloud Summit 2027** (Washington DC, 24–25 Jun 2027): full paper 6 pp
  / poster 4 pp, deadline 1 Feb 2027 (safe date; page shows both 1 and 16 Feb).
  Edge-Cloud Continuum track fits. Realistic target.
- **ICICIS 2027** (India): deadline 31 Mar 2027, Edge Computing track.
- **ICCIT 2027** (Bangladesh Section): CFP not announced; ~Aug 2027 estimated.
  Cheapest local option — watch iccit.org.bd.
- **ICCCBDA 2027** (Chengdu): deadline 5 Dec 2026 — too soon, skip.
- **BUP Journal of FST Vol-5 Issue-1**: reported deadline 31 Dec 2026 — NOT
  VERIFIED (CfP PDF failed to load). Verify by email journal.fst@bup.edu.bd
  before relying on it. Cheapest/fastest first-publication route if real.
- Warning: "Science Guru"/AIRCC-style conferences look IEEE-like but are NOT
  IEEE and not in IEEE Xplore — do not pay them.

### Recommended sequence
1. Verify BUP FST deadline (email journal.fst@bup.edu.bd).
2. Apply AWS Cloud Credit for Research + ICT Division fellowship (parallel).
3. Fix the data (resolve §5.8 vs §5.9; re-run benchmarks), then draft a 4–6 page
   short paper for Cloud Summit 2027 (due 1 Feb 2027), with ICFEC poster
   (20 Dec 2026) only if a draft is ready in ~2 weeks.

## Figure data extracted 2 Dec 2026 (Orion read PDF pp. 43–52 as images)

### BEFORE Wavelength — Fig 5.1 (Top 10 ISPs; Up/Down Mbps, Jitter ms, Latency ms, Loss %)
| ISP | Up | Down | Jitter | Latency | Loss |
| Link3 Technologies | 25.6 | 32.4 | 2.1 | 12.3 | 0.2 |
| ICC Communication | 23.4 | 29.8 | 2.3 | 13.5 | 0.3 |
| DOT Internet | 22.1 | 28.6 | 2.5 | 14.7 | 0.4 |
| KS Network | 20.9 | 27.5 | 2.7 | 15.9 | 0.5 |
| Triangle Services Ltd. | 19.8 | 26.4 | 2.9 | 17.1 | 0.6 |
| Amber IT | 18.7 | 25.3 | 3.1 | 18.3 | 0.7 |
| Agni Systems Limited | 17.6 | 24.2 | 3.3 | 19.5 | 0.8 |
| Carnival Internet | 16.5 | 23.1 | 3.5 | 20.7 | 0.9 |
| Yellow Net | 15.4 | 22.0 | 3.7 | 21.9 | 1.0 |
| Inspire Broadband | 14.3 | 20.9 | 3.9 | 23.1 | 1.1 |

### AFTER Wavelength — Fig 5.2 (5 ISPs only)
| ISP | Up | Down | Jitter | Latency | Loss |
| Link3 Technologies | 38.4 | 48.6 | 1.3 | 7.4 | 0.1 |
| ICC Communication | 35.1 | 44.7 | 1.4 | 8.1 | 0.2 |
| DOT Internet | 33.2 | 42.9 | 1.6 | 8.8 | 0.2 |
| KS Network | 31.4 | 41.3 | 1.7 | 9.5 | 0.3 |
| Triangle Services Ltd. | 29.7 | 39.6 | 1.8 | 10.3 | 0.4 |
Packet-loss range after Wavelength: 0.1–0.4% (upper bound RESOLVED from Fig 5.2).

### COMPARISON — Fig 5.4 (% change)
| ISP | Up % | Down % | Jitter % | Latency % | Loss % |
| Link3 | +50 | +50 | -38.1 | -39.8 | -50 |
| ICC | +50 | +50 | -39.1 | -40 | -33.3 |
| DOT | +50 | +50 | -36 | -40.1 | -50 |
| KS | +50 | +50 | -37 | -40.3 | -40 |
| Triangle | +50 | +50 | -37.9 | -39.8 | -33.3 |
| Amber IT | +50 | +50 | -35.5 | -39.9 | -42.9 |
All values verified by recomputation from Fig 5.1 + Fig 5.2. Fig 5.5 bar chart
confirms the same signs visually.

### Amber IT after-values — DERIVED (computed from Fig 5.1 x Fig 5.4, not measured)
Up 28.1, Down 38.0, Jitter 2.0, Latency 11.0, Loss 0.4. Label as derived wherever used.

### GAMING — Fig 5.7 (Asia server; nearest Wavelength Zone Mumbai, 1670 km)
| Game | Avg ping (ms) | Benefit (%) | Ping after Wavelength (ms) |
| PUBG Mobile | 62 | 38.4 | 38.2 |
| Call of Duty Mobile | 64 | 36.3 | 40.8 |
| Mobile Legends | 66 | 34.7 | 43.1 |
| PUBG PC | 68 | 48.6 | 35.0 |
| CoD: Modern Warfare II/III/Warzone | 70 | 44.7 | 38.7 |
| Fortnite | 72 | 42.9 | 41.1 |
| League of Legends | 74 | 41.3 | 43.4 |
| Minecraft | 76 | 39.6 | 45.9 |
Internally consistent (benefit% x avg ping = after ping). INCONSISTENCY: Fig 5.6
gives different baseline pings for the same games (60/65/70/80/90/100/110/120).
Fig 5.7 is the detailed table — use it as primary and flag Fig 5.6. No method is
documented for how the gaming benefit % was measured — state as limitation.

## Author details confirmed 2 Dec 2026 (Sakib)
- Student ID: 2015302511 (the title page's 20105302511 was a typo).
- Co-authorship (standard university thesis publication process): first author
  MD Sakib Hasan (ID 2015302511); co-author supervisor Sraboni Ghosh Joya,
  Lecturer, Department of Computer Science and Engineering, City University,
  Savar, Dhaka-1340. Her email is still to be filled. Supervisor's
  consent/acknowledgement to be obtained before submission.

## Finalized 2 December 2026

- CORRECTED-REPORT.md completed as the final corrected thesis report (front matter, Ch I–VI, rebuilt References, 10-item Remaining limitations, Finalization notes). All corrections C-1–C-31 applied.
- IEEE-PAPER-FINAL.md completed as the final IEEE conference paper (Abstract, I–VII, Tables I–V, 18 verified references) and typeset as IEEE-PAPER-FINAL.pdf (two-column, US Letter, 5 pages — within the 6-page Cloud Summit 2027 limit).
- ANALYSIS.md holds the recomputed statistics, the verification tables, the Manus audit reconciliation (§9) and the bibliography verification table (§10).
- Key audit-driven corrections: CloudShell upload 115.12 Mbps (screenshot over prose) and relabelled as a Seoul-region → Tokoname City, Japan observation; VPC Fig. 4.6 shows no Wavelength subnet and no Carrier Gateway — deployment not evidenced; bibliography rebuilt from publisher/DOI records (17 verified, [7] substituted with Carvalho et al. 2021, disclosed); "nearest zone" qualified; paper framed as hypothesis/case study, not proof.
- Nothing was submitted anywhere and nobody was contacted. Supervisor consent (Sraboni Ghosh Joya) obtained 2 December 2026; her email sraboni.joya06@gmail.com found in her published preprint (Research Square, 2 September 2026, DOI 10.21203/rs.3.rs-10564365/v1).
