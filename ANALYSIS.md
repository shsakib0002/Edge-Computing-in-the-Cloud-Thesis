# ANALYSIS — Edge Computing Thesis Publication Package (2 Dec 2026)

Analyst: Orion (finalization pass). Source data: `DATA-INVENTORY.md` (figure
values extracted from `AWS.Project.pdf`, pp. 43–52) and the thesis text.
Method: every percentage in Fig. 5.4 was recomputed from Figs. 5.1 + 5.2;
every gaming value in Fig. 5.7 was recomputed from its own columns; summary
means were computed from the extracted tables. Nothing was measured anew —
Sakib has no AWS access, so no new Wavelength experiments exist. All
"computed" values below are arithmetic on the thesis's own numbers.

## 1. Summary statistics (computed from the thesis figures)

### 1.1 Before Wavelength — Fig. 5.1 (10 ISPs)

| Metric | Mean | Range |
|---|---|---|
| Upload (Mbps) | 19.43 | 14.3 – 25.6 |
| Download (Mbps) | 26.02 | 20.9 – 32.4 |
| Jitter (ms) | 3.00 | 2.1 – 3.9 |
| Latency (ms) | 17.70 | 12.3 – 23.1 |
| Packet loss (%) | 0.65 | 0.2 – 1.1 |

### 1.2 Before Wavelength — same 5 ISPs that appear in the after-table

| Metric | Mean |
|---|---|
| Upload (Mbps) | 22.36 |
| Download (Mbps) | 28.94 |
| Jitter (ms) | 2.50 |
| Latency (ms) | 14.70 |
| Packet loss (%) | 0.40 |

### 1.3 After Wavelength — Fig. 5.2 (5 ISPs)

| Metric | Mean | Range |
|---|---|---|
| Upload (Mbps) | 33.56 | 29.7 – 38.4 |
| Download (Mbps) | 43.42 | 39.6 – 48.6 |
| Jitter (ms) | 1.56 | 1.3 – 1.8 |
| Latency (ms) | 8.82 | 7.4 – 10.3 |
| Packet loss (%) | 0.24 | 0.1 – 0.4 |

### 1.4 Mean change, before → after (5 ISPs, computed from the means above)

| Metric | Mean change |
|---|---|
| Upload | +50.1% |
| Download | +50.0% |
| Jitter | −37.6% |
| Latency | −40.0% |
| Packet loss | −40.0% |

These mean changes agree with the Fig. 5.4 per-ISP ranges (speeds +50%;
jitter −35.5 to −39.1%; latency −39.8 to −40.3%; packet loss −33.3 to −50%).

### 1.5 Gaming — Fig. 5.7 (8 games)

Benefit range 34.7–48.6%; mean benefit 40.8%. Mean average ping 69.0 ms;
mean ping after Wavelength 40.8 ms. Every row verified: benefit % × average
ping = ping after Wavelength (e.g. PUBG Mobile 62 × (1 − 38.4%) = 38.2 ms).

### 1.6 Other computed checks (CORRECTED 2 Dec 2026 — see §9, audit items A1–A2)

- CloudShell speed test (§4.13): the thesis prose reports upload **112.04
  Mbps**, but the Fig. 4.7 screenshot itself shows **Upload: 115.12 Mbit/s**.
  The screenshot is the primary evidence; **115.12 Mbps is used everywhere
  in the finals** and the prose value 112.04 is recorded as a transcription
  error (correction C-21). Download/upload ratio with the corrected value:
  317.99 / 115.12 = **2.76** (previously computed as 2.84 from the erroneous
  112.04).
- The after-Wavelength latency range (7.4–10.3 ms) is arithmetically 6.1× to
  8.5× lower than the CloudShell ping of 63.227 ms (63.227/10.3 = 6.1;
  63.227/7.4 = 8.5). **This comparison is withdrawn from the finals as
  analytically meaningless**: the CloudShell value is a CloudShell-origin
  observation to a Japan speed-test server (see §9, A1), not a baseline
  measurement of the ISP paths, so it cannot serve as a "before" for the
  ISP "after" values. The IEEE draft §V.F made this comparison; the final
  paper does not.
- After-Wavelength download range (39.6–48.6 Mbps) exceeds the fastest
  baseline download (32.4 Mbps, Link3) — arithmetic check only; it does not
  by itself prove a Wavelength effect (no controlled comparison exists).

## 2. Verification of Fig. 5.4 (recomputed from Figs. 5.1 + 5.2)

| ISP | Recomputed (Up / Down / Jitter / Latency / Loss %) | Fig. 5.4 as printed | Match |
|---|---|---|---|
| Link3 | +50.0 / +50.0 / −38.1 / −39.8 / −50.0 | +50 / +50 / −38.1 / −39.8 / −50 | Yes |
| ICC | +50.0 / +50.0 / −39.1 / −40.0 / −33.3 | +50 / +50 / −39.1 / −40 / −33.3 | Yes |
| DOT | **+50.2** / +50.0 / −36.0 / −40.1 / −50.0 | +50 / +50 / −36 / −40.1 / −50 | Rounding only |
| KS | **+50.2 / +50.2** / −37.0 / −40.3 / −40.0 | +50 / +50 / −37 / −40.3 / −40 | Rounding only |
| Triangle | +50.0 / +50.0 / −37.9 / −39.8 / −33.3 | +50 / +50 / −37.9 / −39.8 / −33.3 | Yes |
| Amber IT | (no after-table; Fig. 5.4 only) | +50 / +50 / −35.5 / −39.9 / −42.9 | n/a |

Note: Fig. 5.4 prints whole-number percentages; DOT upload (+50.2%) and KS
upload/download (+50.2%) round to +50% as printed. No conflict.

## 3. Verification of Amber IT derived after-values

Computed as baseline (Fig. 5.1) × (1 + Fig. 5.4 change):

| Metric | Baseline | Change | Derived | Shown in drafts |
|---|---|---|---|---|
| Upload (Mbps) | 18.7 | +50% | 28.05 | 28.1 |
| Download (Mbps) | 25.3 | +50% | 37.95 | 38.0 |
| Jitter (ms) | 3.1 | −35.5% | 2.00 | 2.0 |
| Latency (ms) | 18.3 | −39.9% | 11.00 | 11.0 |
| Packet loss (%) | 0.7 | −42.9% | 0.40 | 0.4 |

Rounding note: 18.7 × 1.5 = 28.05, shown as 28.1 (round half up, the usual
convention in printed tables). Python's round-half-even gives 28.0; the
drafts' 28.1 is the standard half-up rounding and is kept. All derived values
stay labelled DERIVED — they are computed, not measured.

## 4. Fig. 5.6 vs Fig. 5.7 gaming baseline disagreement

| Game | Fig. 5.6 baseline (ms) | Fig. 5.7 baseline (ms) | Difference |
|---|---|---|---|
| PUBG Mobile | 60 | 62 | −2 |
| Call of Duty Mobile | 65 | 64 | +1 |
| Mobile Legends | 70 | 66 | +4 |
| PUBG PC | 80 | 68 | +12 |
| CoD: Modern Warfare II/III/Warzone | 90 | 70 | +20 |
| Fortnite | 100 | 72 | +28 |
| League of Legends | 110 | 74 | +36 |
| Minecraft | 120 | 76 | +44 |

Observation: every Fig. 5.6 value is a multiple of 5 (60, 65, 70, 80, 90,
100, 110, 120), while Fig. 5.7 values are specific (62–76). Fig. 5.6 looks
like rounded estimates; Fig. 5.7 is the detailed table and is used as
primary in both documents. The disagreement is unresolved and is listed as a
remaining limitation. No method is documented in the thesis for how the
gaming benefit percentages were measured.

## 5. Verification of the drafts against the inventory

Claims checked in `CORRECTED-REPORT.md` and `IEEE-PAPER-DRAFT.md`:

| Claim | Check | Result |
|---|---|---|
| CloudShell 317.99 Mbps down, **115.12 Mbps up** (screenshot; prose says 112.04 — transcription error, C-21), ping 63.227 ms | §4.13 / Fig. 4.7 (re-read 2 Dec 2026 from the audit package crop) | **Corrected** — upload is 115.12, not 112.04; relabelled as a CloudShell-origin observation (Seoul region → Tokoname City, Japan), not a Bangladesh 5G or Wavelength measurement (§9, A1) |
| VPC resource map (Fig. 4.6): VPC "wlz-vpc" 172.31.0.0/16; 4 subnets in ap-northeast-2a/b/c/d (subnet-0745dfee37b4ae341 172.31.0.0/20; subnet-04f42fd0e831c8b 172.31.16.0/20; subnet-05baf1b657f971959 172.31.32.0/20; subnet-067e202a211e82e0c 172.31.48.0/20); route table rtb-0b346efd7f4db3b1b; IGW igw-01ea3287f43c27af5; "Internet routes to 4 public subnets, 0 private subnets route to the Internet" | Fig. 4.6 (re-read 2 Dec 2026 from the audit package crop) | **Verified from the figure** — NO Wavelength subnet and NO Carrier Gateway are shown; all four subnets are Availability Zone subnets and all four are public. The prose (§4.13.1) names different IDs (rtb-03b46e7f4d7a3b1fb; igw-01ea3828fa74c57a5) and describes public + private subnets — contradicted by its own figure (§9, A2) |
| After-Wavelength ranges (up 29.7–38.4, down 39.6–48.6, jitter 1.3–1.8, latency 7.4–10.3, loss 0.1–0.4%) | Fig. 5.2 | Match |
| Before-table values (10 ISPs) | Fig. 5.1 | Match |
| Comparison ranges (speeds +50%; jitter −35.5 to −39.1%; latency −39.8 to −40.3%; loss −33.3 to −50%) | Fig. 5.4 + §2 above | Match |
| Link3 fastest before (25.6 up / 32.4 down) and best after (38.4 up / 48.6 down; 1.3 ms jitter; 7.4 ms latency; 0.1% loss) | Figs. 5.1, 5.2 | Match |
| Triangle lowest after (29.7 up / 39.6 down; 1.8 ms; 10.3 ms; 0.4%) | Fig. 5.2 | Match |
| Carnival Internet baseline-only (not in Fig. 5.2) | Figs. 5.1, 5.2 | Match |
| Six ISPs in the comparison (incl. Amber IT) | Fig. 5.4 | Match |
| Gaming values and benefit range 34.7–48.6% | Fig. 5.7 + §1.5 | Match |
| Seoul ap-northeast-2 is the zone used for the ISP measurements; Mumbai (1,670 km) for gaming | §4.6, Fig. 5.7 | Match (2023 thesis) |
| No cost-efficiency claim anywhere | Full-text check | Confirmed — the only "cost efficiency" mentions are negations or summaries of cited papers |
| No Bangladesh Wavelength Zone claimed | Full-text check | Confirmed |
| Student ID 2015302511; title-page 20105302511 recorded as typo | Author-confirmed 2 Dec 2026 | Match |
| 18 references | Reference list count | Match (refs [1]–[18]) |

## 6. What could NOT be verified (remains unresolvable from the material on hand)

- Number of measurement runs, test dates/times, mean and standard deviation
  for any metric — not recorded anywhere in the thesis or repository.
- EC2 instance type(s) in the Wavelength Zone and public subnets.
- Any AWS cost data — no cost figures exist in the thesis; the cost comparison
  is future work.
- Raw measurement logs and the benchmark tool source code — the repository
  contains only the PDF and README.
- How the gaming benefit percentages were measured, and the Fig. 5.6 vs
  Fig. 5.7 baseline disagreement.
- Whether a Wavelength deployment existed at all: the thesis's own VPC
  screenshot (Fig. 4.6) shows only Availability Zone subnets, an Internet
  Gateway, and no Wavelength subnet or Carrier Gateway (§9, A2). No
  dated console/API evidence, Carrier IP, or route-table evidence for a
  Wavelength subnet was available.
- Current availability of the Seoul (ap-northeast-2) and Mumbai (ap-south-1)
  Wavelength Zones: neither is on the official AWS list as of 2 Dec 2026
  (§7.1); both are historical candidates only. The Dec 2020 AWS announcement
  documents a historical Seoul/SK Telecom launch, which does not establish
  current availability.
- Whether Tables 2.1/2.2/2.4 rows that repeat identical text are accurate
  against the cited papers (checked only where a row plainly contradicts the
  cited work — see C-30 in the corrected report; the rest remain
  thesis-reported summaries).

**Resolved since the first analysis pass (moved out of this list):** VPC
subnet names and IP ranges — recovered from Fig. 4.6 (see §5, new row);
CloudShell upload value — corrected to 115.12 from the Fig. 4.7 screenshot;
thesis bibliography — rebuilt from publisher/DOI records (§10), with one
entry ([7]) substituted after two failed verification searches (see §10).

## 7. Public reference data verified 2 Dec 2026 (NOT thesis measurements)

Checked on official AWS pages on 2 Dec 2026; labelled as public reference
data wherever used, never as the author's measurements.

### 7.1 AWS Wavelength Zones — current list (official)

Source: AWS Wavelength Developer Guide, "Available Wavelength Zones"
(https://docs.aws.amazon.com/wavelength/latest/developerguide/available-wavelength-zones.html,
accessed 2 Dec 2026). The page lists exactly five zones:

| Location | Carrier | Zone name |
|---|---|---|
| Tokyo | KDDI | ap-northeast-1-wl1-nrt-wlz-1 |
| Osaka | KDDI | ap-northeast-1-wl1-kix-wlz-1 |
| Manchester | British Telecom (BT) | eu-west-2-wl2-man-wlz-1 |
| Casablanca | Orange | eu-west-3-cmn-wlz-1a |
| Dakar | Sonatel | eu-west-3-dss-wlz-1a |

**Finding: as of 2 Dec 2026, the official list contains NO Seoul
(ap-northeast-2) Wavelength Zone and NO Mumbai (ap-south-1) Wavelength Zone.**
The thesis used Seoul in 2023 (SK Telecom) and cites Mumbai for gaming;
both were real zones at the time, but they are not on the current official
list. The nearest currently listed Wavelength Zone to Bangladesh is Tokyo
(ap-northeast-1). Consequence for the paper: the 2023 measurements are a
historical baseline; any re-measurement must first confirm which zones exist
now. The paper states this explicitly in the "Current context" section.

### 7.2 EC2 on-demand pricing reference (official)

Source: Amazon EC2 T3 Instances page (aws.amazon.com/ec2/instance-types/t3/,
accessed 2 Dec 2026). t3.medium (2 vCPU, 4 GiB): **$0.0418/hr on-demand,
Linux, US East (N. Virginia)**. This is a public list price for a typical
general-purpose instance type, given for cost DISCUSSION only — it is not a
measurement and not the cost of the thesis deployment.

### 7.3 Wavelength pricing — not published as a price list

No official AWS page with a simple per-zone Wavelength price list was found
on 2 Dec 2026. AWS states (builder.aws.com, AWS's own builder site) that
EC2, EBS and data transfer in a Wavelength Zone are priced at a premium
compared with a standard AWS Region, and third-party guides consistently
estimate that premium at roughly 15–40% over the parent Region's on-demand
rate (techoral.com, awsnegotiations.com, 5g6gacademy.com — third-party
estimates, not official figures). The exact premium is therefore marked
**not verified** and no specific premium figure is used in the paper's cost
discussion; the discussion states only the verified facts (t3.medium list
price above; Wavelength rates are zone-specific and higher than the parent
Region) plus the clearly-labelled third-party estimate range.

## 8. Decisions made without asking (finalization, 2 Dec 2026)

Logged here and in the "Finalization notes" sections of both final documents.

1. **Means added** (§1.1–§1.4 above): computed from the thesis figures and
   added to the corrected report (§5.11) and the IEEE paper (§V.D). They are
   descriptive statistics of the published figure values, not new
   measurements; the text says so.
2. **Amber IT upload 28.1 kept** (28.05, round half up) with the rounding
   convention noted here (§3).
3. **Fig. 5.7 used as primary** for gaming; Fig. 5.6 disagreement kept as a
   remaining limitation (could not be resolved from the material on hand).
4. **Current-context section added** to both documents with the verified
   Dec 2026 zone list (§7.1) and pricing reference (§7.2–§7.3), clearly
   labelled as public reference data, not measurements.
5. **Author block finalized**: Sakib — MSc in IT System Security, Bangladesh
   University of Professionals, Dhaka, Bangladesh, sakib.hasan.x0x@gmail.com
   (given by Sakib); co-author Sraboni Ghosh Joya, Lecturer, Dept. of CSE,
   City University, Savar, Dhaka-1340, Bangladesh; her email
   sraboni.joya06@gmail.com, taken from her published co-authored preprint
   (Research Square, 2 September 2026, DOI 10.21203/rs.3.rs-10564365/v1).
6. **IEEE paper trimmed to fit the 6-page limit** (body reduced; related-work
   and discussion condensed; open-items checklist removed from the PDF —
   limitations stay in §VI). No content was removed that changes a result.
7. **No new measurements, no cost claim, no invented statistics.** Where the
   thesis has no data, the documents say so.
8. **Manus audit incorporated (2 Dec 2026, second pass — see §9).** Every
   audit finding was checked against the primary evidence (the thesis PDF
   figure crops in the audit package, publisher/DOI records, official AWS
   pages) before being adopted; where the audit itself was wrong, the
   correction is recorded in §9 (notably the audit's "SoftBank BB in Tokyo"
   description of the CloudShell test server — the screenshot reads
   "Handa-Mobile LLC (Tokoname City)").
9. **CloudShell upload corrected to 115.12 Mbps** (screenshot = primary
   evidence; thesis prose 112.04 is a transcription error) and the numbers
   relabelled everywhere as a CloudShell-origin observation.
10. **Central claim reframed as a hypothesis/case study** in both finals
    (audit P0–P5): the paper no longer presents the ISP before/after figures
    as proof of a Wavelength benefit for Bangladesh. The figures stay as
    thesis-reported, internally consistent numbers; the causal claim stays
    unproven without raw logs.
11. **Bibliography rebuilt from publisher/DOI records** (§10): 17 of 18
    entries verified and corrected; thesis ref [7] could not be verified in
    any index after two targeted searches and was replaced by the nearest
    verified survey (Carvalho et al., Computing, 2021), with the substitution
    disclosed in both documents.
12. **VPC/CloudShell figure values resolved from the figures** (§5): subnet
    IDs, CIDRs, AZs, route table and IGW IDs are now recorded; the prose's
    differing IDs are flagged as contradictions with the thesis's own figure.

## 9. Manus audit reconciliation (2 Dec 2026)

Source: `ieee-prep-package/Publication Readiness Audit.md` and `Author
Evidence Checklist for a Defensible Revision.md` (Manus AI audit package,
received 2 Dec 2026). Each finding below was checked against the primary
evidence before adoption. "Verified" means Orion confirmed it independently
(figure crop, publisher/DOI record, or official AWS page).

| # | Audit finding | Verified? | What changed in the finals |
|---|---|---|---|
| A1 | CloudShell (Fig. 4.7): region ap-northeast-2; test server in Japan; numbers are a CloudShell-origin observation, NOT a Bangladesh 5G measurement and NOT a Wavelength measurement. | **Yes, with one correction.** Orion re-read the crop: the server reads "Hosted by Handa-Mobile LLC (Tokoname City) [952.31 km]", NOT "SoftBank BB in Tokyo" as the audit text states. Tokoname City is in Japan; the audit's country conclusion (Japan) is right, its server name is wrong. Also confirmed from the crop: `speedtest-cli` command, "Testing from Amazon.com (43.203.138.114)", Download 317.99, **Upload 115.12** (prose says 112.04 — transcription error). | All CloudShell numbers relabelled everywhere as "thesis-reported CloudShell-origin observation (Seoul region → Tokoname City, Japan, 952.31 km)". Upload corrected to 115.12. The "5G connection" interpretation and the §V.F comparison of ISP latency against the 63.227 ms ping are removed. |
| A2 | VPC resource map (Fig. 4.6): 4 subnets all in ap-northeast-2a/b/c/d + Internet Gateway; NO Wavelength subnet and NO Carrier Gateway shown. The thesis's own screenshot does not evidence a Wavelength deployment. | **Yes.** Re-read the crop: VPC "wlz-vpc" 172.31.0.0/16; subnets subnet-0745dfee37b4ae341 (172.31.0.0/20, 2a), subnet-04f42fd0e831c8b (172.31.16.0/20, 2b), subnet-05baf1b657f971959 (172.31.32.0/20, 2c), subnet-067e202a211e82e0c (172.31.48.0/20, 2d); route table rtb-0b346efd7f4db3b1b; IGW igw-01ea3287f43c27af5; "Internet routes to 4 public subnets, 0 private subnets route to the Internet". **Additional finding (Orion):** the prose (§4.13.1) names different IDs — rtb-03b46e7f4d7a3b1fb and igw-01ea3828fa74c57a5 — and describes public + private subnets, contradicted by its own figure. The 172.31.0.0/16 CIDR with /20 subnets matches the AWS default VPC layout. | Stated plainly in both documents: the deployment is NOT evidenced as a Wavelength deployment. §4.13.1 rewritten with the figure's values; the prose's IDs flagged as contradicting the figure. Subnet names/IP ranges moved from "unresolvable" to "resolved from figure". Architecture sections (§4.4–§4.11) qualified accordingly. |
| A3 | Bibliography materially misidentified; rebuild from authoritative records; [1] Scoca CLOSER 2018, [2] Czentye GLOBECOM 2019, [4] Hu APSys 2016, [5] Pelle IEEE IoT J. 2021, [9] Ahmad CoNEXT 2022, [16] IDC white paper, [18] 2021 journal article; [6] and [7] unresolved. | **Yes — all seven confirmed, and the check was extended to all 18 entries.** [6] was RESOLVED by Orion (Asim et al., IEEE Trans. Emerg. Topics Comput. Intell., vol. 4, no. 6, pp. 742–763, 2020, DOI 10.1109/TETCI.2020.3007905 — authors correct, venue wrong). [7] remains UNRESOLVED after two targeted searches (see §10). Further errors the audit did not name were also found and corrected: [3] wrong co-author, [8] wrong authors/venue, [10] wrong authors/venue (real paper is Ahmad et al., Neutrino, IEEE/ACM Trans. Netw. 2023), [11] wrong authors/venue, [12] wrong authors/venue, [13] wrong authors/venue/year, [14] wrong authors/venue/year, [15] wrong authors/venue/year, [17] wrong authors/venue/year. | Bibliography rebuilt in both documents (§10 table). Every in-text author name corrected. Thesis ref [7] replaced by Carvalho et al. (Computing, 2021) with the substitution disclosed. Reference count stays 18. |
| A4 | Seoul availability: current public list (reviewed 2 Dec 2026) did NOT list Seoul/ap-northeast-2; Dec 2020 announcement documents a historical Seoul/SK Telecom launch. | **Yes — independently verified in §7.1.** The official list on 2 Dec 2026 contains exactly five zones (Tokyo, Osaka, Manchester, Casablanca, Dakar); no Seoul, no Mumbai. | Availability stated as uncertain/historical in both documents. "Nearest zone" claims qualified (A5). Re-measurement must first confirm current zones. |
| A5 | "Nearest zone" claim: straight-line proximity does not establish RTT or a usable path for Bangladeshi users. Seoul (historical) and Mumbai (named in the gaming table) are candidates, not measured-best. | **Yes** (follows from A4 + the absence of any route/RTT evidence in the thesis). | "Nearest" qualified everywhere: straight-line distance only; no RTT or path measured. Mumbai described as the zone named in the gaming figure, not a verified current zone (it is also absent from the Dec 2026 official list). |
| A6 | Topology/service placement: a Wavelength subnet is associated with a Wavelength Zone (not an ordinary AZ subnet); Lambda/EFS/Aurora are parent-Region services unless deployment evidence shows otherwise; EFS mount targets live in AZs; Carrier Gateway routing is carrier-network specific, not general public-Internet access. The thesis §4.13.1 itself says the four subnets are in Availability Zones. | **Yes.** Consistent with AWS documentation cited by the audit (Wavelength Developer Guide: carrier gateways; subnets in Wavelength; EFS mount targets) and with Fig. 4.6 (A2). | §4.5 (Carrier Gateway), §4.7 (NAT Gateway/IGW), §4.9–§4.11 (EFS, EFS mount, Aurora) and §III of the IEEE paper rewritten with the qualifications. No service is described as Wavelength-local without evidence. |
| A7 | speedtest-cli ambiguity (PyPI package vs Ookla CLI); the PyPI tool's latency is not an ICMP-style RTT — the 63.227 ms "ping" is not a validated RTT measure. | **Yes.** The Fig. 4.7 screenshot shows the command `speedtest-cli` (the PyPI package's command name; Ookla's official CLI binary is `speedtest`). The PyPI project documentation warns its latency result is not an ICMP-style latency measure. | Noted in both documents: the 63.227 ms figure is the tool's reported value, not a validated RTT; it is not compared with the ISP latency figures. |
| A8 | Framing (P0–P5): the final paper must be a DEFENSIBLE manuscript — central claim reframed as a hypothesis/case study with stated provenance limits, not established proof. ISP tables stay as thesis-reported figures (internally consistent — verified by recomputation in §2) but the causal claim stays unproven without raw logs. Cost/security/consistency claims stay removed unless evidenced. | **Yes — adopted as the framing of both finals.** P0 (decide whether a verifiable Wavelength case study exists): answered — no; the deployment is not evidenced (A2), so the paper is framed as a case study of thesis-reported figures with a hypothesis, not as a Wavelength experiment. P1 (reconcile claims): done in §§1–5. P2 (architecture + literature): done (A3, A6). P3 (re-run a controlled evaluation): cannot be run — Sakib has no AWS access; stated as the necessary next step, not implied as done. P4 (cost/governance, venue): cost stays unclaimed; venue is IEEE Cloud Summit 2027 (6 pp); authorship/consent remain open items. P5 (edit/format after the study is stable): the finals are formatted now, with the stability limits stated on the cover. | Title, abstract, introduction, discussion and conclusion of the IEEE paper rewritten around the research question: "For a specified Bangladesh access network, how would measured performance to an accessible Wavelength endpoint compare with a matched parent-Region endpoint — if that service and route are available?" The corrected report's abstract, §5.1, §5.8, §5.10 and Ch. VI carry the same framing. |

## 10. Bibliography rebuild — verification table (2 Dec 2026)

Every thesis reference was checked against its publisher/DOI record
(IEEE Xplore, ACM Digital Library, DOI/Crossref/OpenAlex, institutional
repositories). "Thesis as printed" is the entry in `AWS.Project.pdf` as
reproduced in `CORRECTED-REPORT.md`. The pattern is systematic: 14 of the
18 entries carry the pasted author block "Y. Wang, Y. Wang, Z. Liu, and
B. Li" (or "Z. Liu, B. Li, and B. Li"), which belongs to no paper cited
here; the correct records were recovered by title.

| # | Thesis as printed (authors / venue) | Verified record (authors / venue / DOI) | Status |
|---|---|---|---|
| [1] | Z. Liu, B. Li, B. Li / IEEE Trans. Parallel Distrib. Syst., vol. 31, no. 11, pp. 2649–2663, 2020 | V. Scoca, A. Aral, I. Brandic, R. De Nicola, R. B. Uriarte, "Scheduling Latency-Sensitive Applications in Edge Computing," Proc. 8th Int. Conf. Cloud Comput. Services Sci. (CLOSER 2018), Funchal, Madeira, Portugal, pp. 158–168, 2018. DOI 10.5220/0006706201580168 | **Corrected** — authors, venue, year, pages all wrong |
| [2] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. ICDCS 2019, pp. 1330–1340 | J. Czentye, I. Pelle, A. Kern, B. P. Gerő, L. Toka, B. Sonkoly, "Optimizing Latency Sensitive Applications for Amazon's Public Cloud Platform," Proc. 2019 IEEE Global Commun. Conf. (GLOBECOM), Waikoloa, HI, USA, 2019. DOI 10.1109/GLOBECOM38437.2019.9013988 (pages not stated on the publisher record consulted; omitted rather than guessed) | **Corrected** — authors and venue wrong |
| [3] | S. Yi, C. Li, Q. Li / Proc. HotWeb 2015, pp. 73–78 | S. Yi, Z. Hao, Z. Qin, Q. Li, "Fog Computing: Platform and Applications," Proc. 2015 Third IEEE Workshop Hot Topics Web Syst. Technol. (HotWeb), Washington, DC, USA, pp. 73–78, Nov. 2015. DOI 10.1109/HotWeb.2015.22 | **Corrected** — 2nd author wrong (C. Li belongs to the authors' Mobidata 2015 survey, not this paper); venue/pages correct |
| [4] | M. Chen, S. Mao, Y. Zhang, V. C. Leung / IEEE Access, vol. 7, pp. 18696–18708, 2019 | W. Hu, Y. Gao, K. Ha, J. Wang, B. Amos, Z. Chen, P. Pillai, M. Satyanarayanan, "Quantifying the Impact of Edge Computing on Mobile Applications," Proc. 7th ACM SIGOPS Asia-Pacific Workshop Syst. (APSys '16), Hong Kong, China, pp. 1–8, Aug. 2016. DOI 10.1145/2967360.2967369 | **Corrected** — authors, venue, year wrong |
| [5] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. ICDCS 2020, pp. 1–11 | I. Pelle, J. Czentye, J. Dóka, A. Kern, B. P. Gerő, B. Sonkoly, "Operating Latency Sensitive Applications on Public Serverless Edge Cloud Platforms," IEEE Internet Things J., vol. 8, no. 10, pp. 7954–7972, May 2021. DOI 10.1109/JIOT.2020.3042428 | **Corrected** — authors, venue, year wrong (audit confirmed; IEEE record 9279315 is this article's Xplore number) |
| [6] | M. Asim, Y. Wang, K. Wang, P.-Q. Huang / IEEE Access, vol. 8, pp. 21909–21925, 2020 | M. Asim, Y. Wang, K. Wang, P.-Q. Huang, "A Review on Computational Intelligence Techniques in Cloud and Edge Computing," IEEE Trans. Emerg. Topics Comput. Intell., vol. 4, no. 6, pp. 742–763, Dec. 2020. DOI 10.1109/TETCI.2020.3007905 | **Corrected** — authors correct; venue and pages wrong (audit listed as unresolved; resolved here) |
| [7] | M. Ahmad, M. A. Nawazish, M. T. Tariq, M. B. I. Awan, M. T. Raza, Z. A. Qazi / IEEE Access, vol. 10, pp. 1130–1154, 2022 ("Edge computing: A survey of current research and future directions") | **No matching publication found.** Two targeted searches (2 Dec 2026) against the exact title, the stated venue/pages, and the stated authors returned no record in IEEE Xplore, ACM DL, Crossref or OpenAlex. The stated authors are the CoNEXT 2022 author list (ref [9]) pasted onto a survey title. Nearest verified survey with a matching title/topic: G. Carvalho, B. Cabral, V. Pereira, J. Bernardino, "Edge computing: current trends, research challenges and future directions," Computing, vol. 103, pp. 993–1023, May 2021. DOI 10.1007/s00607-020-00896-5 | **Substituted (disclosed)** — Carvalho et al. 2021 replaces the unverifiable entry so the survey discussion stays sourced; the substitution is recorded in both documents and must be confirmed by the supervisor |
| [8] | Z. Liu, B. Li, B. Li / IEEE Trans. Ind. Informat., vol. 15, no. 9, pp. 4957–4966, 2019 | Q. Qi, F. Tao, "A Smart Manufacturing Service System Based on Edge Computing, Fog Computing, and Cloud Computing," IEEE Access, vol. 7, pp. 86769–86777, 2019. DOI 10.1109/ACCESS.2019.2923610 | **Corrected** — authors and venue wrong |
| [9] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. ICC Workshops 2020, pp. 1–6 | M. Ahmad, M. A. Nawazish, M. T. Tariq, M. B. I. Awan, M. T. Raza, Z. A. Qazi, "Enabling emerging edge applications through a 5G control plane intervention," Proc. 18th Int. Conf. Emerg. Netw. Exp. Technol. (CoNEXT '22), Rome, Italy, pp. 386–400, Dec. 2022. DOI 10.1145/3555050.3569130 | **Corrected** — authors, venue, year wrong |
| [10] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. ICDCS 2020, pp. 1–11 ("Neutrino…") | M. Ahmad, S. M. N. Ali, M. T. Tariq, S. U. Jafri, A. Abbas, S. M. A. Zaidi, M. B. I. Awan, Z. A. Uzmi, Z. A. Qazi, "Neutrino: A Fast and Consistent Edge-Based Cellular Control Plane," IEEE/ACM Trans. Netw., vol. 31, no. 2, pp. 754–769, 2023 (published online 9 Sep. 2022). DOI 10.1109/TNET.2022.3202496. Conference version: M. Ahmad et al., "A Low Latency and Consistent Cellular Control Plane," Proc. ACM SIGCOMM 2020, pp. 648–661 | **Corrected** — authors and venue wrong |
| [11] | Z. Liu, B. Li, B. Li / Proc. ICPADS 2019, pp. 1–8 | A. Aral, I. Brandic, R. B. Uriarte, R. De Nicola, V. Scoca, "Addressing Application Latency Requirements through Edge Scheduling," J. Grid Comput., vol. 17, pp. 677–698, Dec. 2019. DOI 10.1007/s10723-019-09493-z. (Journal extension of the same group's CLOSER 2018 paper, ref [1] — the two entries describe one line of work, not two independent studies.) | **Corrected** — authors and venue wrong |
| [12] | Z. Liu, B. Li, B. Li / IEEE Trans. Mobile Comput., vol. 19, no. 12, pp. 2761–2774, 2020 | I. Pelle, M. Szalay, J. Czentye, B. Sonkoly, L. Toka, "Cost and Latency Optimized Edge Computing Platform," Electronics, vol. 11, no. 4, article 561, Feb. 2022. DOI 10.3390/electronics11040561 | **Corrected** — authors, venue, year wrong |
| [13] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. CloudCom 2020, pp. 1–10 | I. Pelle, J. Czentye, J. Dóka, B. Sonkoly, "Towards Latency Sensitive Cloud Native Applications: A Performance Study on AWS," Proc. 2019 IEEE 12th Int. Conf. Cloud Comput. (CLOUD), Milan, Italy, pp. 272–280, Jul. 2019. DOI 10.1109/CLOUD.2019.00054 | **Corrected** — authors, venue, year wrong |
| [14] | Y. Zhang, M. Chen, S. Mao / Proc. ICC 2018, pp. 1–6 | S. Singh, "Optimize Cloud Computations Using Edge Computing," Proc. 2017 Int. Conf. Big Data, IoT Data Sci. (BID), Pune, India, pp. 49–53, Dec. 2017. DOI 10.1109/BID.2017.8336572 | **Corrected** — authors, venue, year wrong |
| [15] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. HPCC/SmartCity/DSS 2019, pp. 1–8 | A. da Silva Veith, M. Dias de Assunção, L. Lefèvre, "Latency-Aware Strategies for Deploying Data Stream Processing Applications on Large Cloud-Edge Infrastructure," IEEE Trans. Cloud Comput., vol. 11, no. 1, pp. 445–456, Jan.–Mar. 2023. DOI 10.1109/TCC.2021.3097879 | **Corrected** — authors, venue, year wrong |
| [16] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. IC2E 2020, pp. 1–11 | D. McCarthy, "AWS at the Edge: A Cloud Without Boundaries," IDC White Paper, International Data Corporation, Dec. 2020, 13 pp. (sponsored by AWS). https://d1.awsstatic.com/IoT/IDC-AWS-at-the-Edge-White-Paper.pdf | **Corrected** — not a peer-reviewed conference paper at all; a vendor-sponsored white paper |
| [17] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. CloudCom 2019, pp. 1–10 | F. Palumbo, G. Aceto, A. Botta, D. Ciuonzo, V. Persico, A. Pescapé, "Characterization and analysis of cloud-to-user latency: The case of Azure and AWS," Comput. Netw., vol. 184, article 107693, Jan. 2021. DOI 10.1016/j.comnet.2020.107693 | **Corrected** — authors, venue, year wrong |
| [18] | Y. Wang, Y. Wang, Z. Liu, B. Li / Proc. MASS 2020, pp. 1–10 | V. Premkumar, V. Bhandari, "Ultra-low latency video streaming using Verizon 5G and AWS Wavelength," Int. J. Manage. IT Eng. (IJMIE), vol. 11, no. 5, pp. 29–33, 2021 (online 25 Aug. 2021). A concept paper on live music/dance jam sessions over 5G/Wavelength; it reports no measurements. | **Corrected** — authors and venue wrong; also a different kind of source (concept paper, not a measurement study) |

**Result: 17 of 18 entries verified and corrected; 1 entry ([7]) substituted
with disclosure.** No reference in either final document is taken from the
thesis bibliography as printed. In-text citations were remapped to the
verified records: author names in the prose now match the bibliography, and
the "18 papers" count is corrected to 17 verified references plus the one
substituted survey. The thesis's inconsistent counts ("18" vs "19" papers)
are resolved: the reference list contains 18 entries.
