# Edge Computing in the Cloud: Improving Latency-Sensitive Applications with Amazon Web Services

## FINAL — CORRECTED REPORT (2 December 2026)

**Source document:** *AWS.Project.pdf* — BSc thesis, City University, Dhaka, December 2023.
**Author:** MD Sakib Hasan (ID 2015302511).
**Co-author:** Sraboni Ghosh Joya, Lecturer, Department of Computer Science and Engineering, City University, Savar, Dhaka-1340 (see Correction C-17).
**Supervisor:** Sraboni Ghosh Joya, Lecturer, Department of Computer Science and Engineering, City University, Savar, Dhaka-1340.
**Corrected and finalized:** 2 December 2026 (Orion, for MD Sakib Hasan).

> This is the final corrected version of the original thesis report. It fixes errors and inconsistencies found in the original document and marks every place where data is still missing with **[NEEDS DATA]**. No numbers, results, measurements, costs, or references have been invented: every number in this report appears in the original PDF or is computed from its figures and labelled DERIVED (the Amber IT after-values in §5.9). Where the original made a claim that its own data do not support, the claim has been removed or qualified, and the change is recorded below. **Two findings from the 2 December 2026 finalization pass change how this report must be read (Corrections C-21, C-22, C-28):** the CloudShell speed test is a CloudShell-origin observation to a test server in Japan, not a Bangladesh 5G or Wavelength measurement; and the thesis's own VPC screenshot shows no Wavelength subnet and no Carrier Gateway, so the deployment described in Chapter IV is not evidenced as a Wavelength deployment by the document itself. The report is therefore presented as a case study of thesis-reported figures with a stated hypothesis, not as proof of a Wavelength benefit for Bangladesh.

---

## Finalization notes (2 December 2026)

Decisions made without asking, per the author's instruction ("complete full final, never asking, I'm busy"). Each decision is logged here and in `ANALYSIS.md`.

1. **Means added (§5.11):** descriptive means computed from the thesis figures (before/after, gaming). They are arithmetic on published figure values, not new measurements; the text says so.
2. **Amber IT upload 28.1 kept** (28.05, round half up) with the rounding convention noted in `ANALYSIS.md` §3.
3. **Fig. 5.7 used as primary** for gaming; the Fig. 5.6 disagreement kept as a remaining limitation.
4. **Current-context section added** ("Current context (December 2026)" below) with verified public reference data (AWS Wavelength zone list, EC2 list price), clearly labelled as public reference data, not measurements.
5. **Author block finalized:** Sakib — MSc in IT System Security, Bangladesh University of Professionals, Dhaka, Bangladesh, sakib.hasan.x0x@gmail.com (given by the author); co-author Sraboni Ghosh Joya, Lecturer, Dept. of CSE, City University, Savar, Dhaka-1340, Bangladesh; her email sraboni.joya06@gmail.com, taken from her published co-authored preprint (Research Square, 2 September 2026, DOI 10.21203/rs.3.rs-10564365/v1) — to be confirmed by the author as her current address.
6. **Manus AI audit package incorporated** (received 2 Dec 2026; reconciliation in `ANALYSIS.md` §9). Every audit finding was checked against the primary evidence before adoption; where the audit itself was wrong, the correction is recorded (notably the audit's "SoftBank BB in Tokyo" description of the CloudShell test server — the screenshot reads "Handa-Mobile LLC (Tokoname City)").
7. **CloudShell upload corrected to 115.12 Mbps** (screenshot = primary evidence; thesis prose 112.04 is a transcription error) and the numbers relabelled everywhere as a CloudShell-origin observation.
8. **Central claim reframed as a hypothesis/case study** (Corrections C-28): the report no longer presents the ISP before/after figures as proof of a Wavelength benefit for Bangladesh. The figures stay as thesis-reported, internally consistent numbers; the causal claim stays unproven without raw logs.
9. **Bibliography rebuilt from publisher/DOI records** (Correction C-20; full table in `ANALYSIS.md` §10): 17 of 18 entries verified and corrected; thesis ref [7] could not be verified in any index after two targeted searches and was replaced by the nearest verified survey (Carvalho et al., *Computing*, 2021), with the substitution disclosed.
10. **VPC/CloudShell figure values resolved from the figures:** subnet IDs, CIDRs, Availability Zones, route-table and Internet Gateway IDs are now recorded; the prose's differing IDs are flagged as contradicting the thesis's own figure (Correction C-22).
11. **No new measurements, no cost claim, no invented statistics.** Where the thesis has no data, the report says so.

## Current context (December 2026)

*Public reference data, verified 2 December 2026 from official AWS pages — not the author's measurements, and not the cost of the thesis deployment.*

- **AWS Wavelength Zones (official list, 2 Dec 2026):** the AWS Wavelength Developer Guide ("Available Wavelength Zones", accessed 2 Dec 2026) lists exactly five zones — Tokyo (KDDI, ap-northeast-1-wl1-nrt-wlz-1), Osaka (KDDI, ap-northeast-1-wl1-kix-wlz-1), Manchester (BT, eu-west-2-wl2-man-wlz-1), Casablanca (Orange, eu-west-3-cmn-wlz-1a), Dakar (Sonatel, eu-west-3-dss-wlz-1a). **Neither Seoul (ap-northeast-2) nor Mumbai (ap-south-1) is on the current official list.** Both were real zones in 2023 (a Dec 2020 AWS announcement documents the Seoul/SK Telecom launch), but their current availability is uncertain and must be confirmed from dated account/console evidence before any re-measurement. The nearest currently listed Wavelength Zone to Bangladesh is Tokyo. The 2023 measurements in this report are therefore a historical baseline.
- **EC2 pricing reference (official, 2 Dec 2026):** t3.medium (2 vCPU, 4 GiB) **$0.0418/hr on-demand, Linux, US East (N. Virginia)** (Amazon EC2 T3 Instances page). Given for cost DISCUSSION only — a public list price for a typical general-purpose instance type, not a measurement and not the cost of the thesis deployment.
- **Wavelength pricing:** no official AWS per-zone Wavelength price list was found on 2 Dec 2026. AWS states that EC2, EBS and data transfer in a Wavelength Zone are priced at a premium compared with the parent Region; third-party guides estimate that premium at roughly 15–40% (third-party estimates, not official figures). The exact premium is **not verified** and no specific premium figure is used anywhere in this report.

---

## Corrections made

| # | Location | Problem in the original | Correction applied |
|---|----------|------------------------|--------------------|
| C-1 | Ch. V, §5.9 (Fig. 5.4, Fig. 5.5) | §5.9 claims jitter rose 35.5–40.3%, latency rose 39.8–40.3% and packet loss rose 33.3–50% after Wavelength — directly contradicting §5.8, which reports latency 7.4–10.3 ms, jitter 1.3–1.8 ms and packet loss from 0.1% as improvements. | **RESOLVED 2 Dec 2026 from the figures (original PDF pp. 43–52): the §5.9 prose dropped the minus signs.** Fig. 5.4 shows speeds +50% and jitter, latency and packet loss DECREASED (jitter −35.5 to −39.1%, latency −39.8 to −40.3%, packet loss −33.3 to −50%), verified by recomputation from Fig. 5.1 and Fig. 5.2 (e.g. Link3 latency (7.4−12.3)/12.3 = −39.8%). §5.9 is rewritten as a corrected comparison section using the Fig. 5.4 values. The original prose error is recorded here: it also mixed up the jitter range — "35.5–40.3" borrows 40.3 from the latency column; the true jitter range is 35.5–39.1%. |
| C-2 | Ch. III, §3.3 | The hardware section opens: "The types of hardware equipment required to complete a thesis on the prediction of election results using social media…" — a copy-paste error from an unrelated topic. | §3.3 rewritten for edge-computing hardware. |
| C-3 | Ch. II, Table 2.2 caption | Caption reads: "Tabular view of the dictionary-based approaches for predicting results from social media" — unrelated to the thesis. | Caption corrected to "Tabular view of the latency-sensitive applications approaches". |
| C-4 | Ch. I, §1.2 | The four "objectives" are definitions of terms (what Wavelength is, what latency-sensitive applications are), not research objectives. | §1.2 rewritten as four clear research objectives. |
| C-5 | Abstract; Ch. V; Ch. VI | The abstract claims "cost efficiency" and a benchmark tool measuring "cost", but Chapter V contains no cost data at all. | All cost-efficiency claims removed from the abstract, results and conclusion. Cost comparison is listed as future work (see §6 and the remaining limitations). |
| C-6 | Abstract | Claims "extensive testing compares our approach to cloud-only and edge-only strategies" and a benchmark "across various wavelength zones worldwide". The thesis tested one Wavelength Zone (Seoul) and measured ISP performance before and after Wavelength; no cloud-only vs edge-only comparison with data is presented. | Abstract corrected to describe what was actually done: deployment as described in the Seoul (ap-northeast-2) Wavelength Zone and before/after ISP measurements — with the deployment-evidence qualification in C-22. |
| C-7 | Ch. I, §1.1 | The paragraph beginning "We intend to contribute not only empirical insights…" appears twice, verbatim. | Duplicate paragraph removed. |
| C-8 | Ch. I, §1.3 | The research outline misdescribes the chapters (it says Chapter III covers data collection and Chapter IV covers ISP analysis; in fact Chapter III is tools, Chapter IV is the proposed model, Chapter V is data analysis). | Outline rewritten to match the actual chapter contents. |
| C-9 | Ch. II, §2.2, §2.2.2 | "19 papers" is stated, but the reference list contains 18. In-text citation numbers are mismatched in two places: "Latency-aware strategies…" is cited as [13] but is reference [15]; "Cost and latency optimized edge computing platform" is cited as [13] but is reference [12]. | "18 papers" used consistently; citations corrected to match the reference list. The count is further corrected in C-20: 18 entries, of which 17 are verified and one ([7]) is a disclosed substitution. |
| C-10 | Ch. IV, §4.6; Ch. V | The text implies the work benefits Bangladesh directly, without stating that there is no Wavelength Zone in Bangladesh. | Stated explicitly wherever relevant: the nearest Wavelength Zone to Bangladesh is Seoul (ap-northeast-2); all Wavelength measurements were made there, and the Bangladesh recommendations rest on those measurements plus Bangladesh ISP data. Further qualified in C-26 (current availability uncertain; proximity does not establish a measured path). |
| C-11 | Ch. II, Tables 2.1–2.4 | Several rows repeat identical "assessment matrices" / limitation text (e.g. "Application error, Application energy, Application latency" for refs [11]–[17]), which appears to be a copy artifact in the original. | Tables reproduced as in the original, with a verification note added under each affected table. Values were not invented to fill them. Rows that plainly contradict the cited work are corrected in C-30. |
| C-12 | Title page vs Declaration | Student ID appears as 20105302511 on the title page and 2015302511 in the declaration. | **RESOLVED 2 Dec 2026: the author confirmed 2015302511 is correct; the title page's 20105302511 is a typo.** 2015302511 is used throughout this report. |
| C-13 | Acknowledgements | Pronoun errors ("his help", "his guidance") for the supervisor, who is female. | Pronouns corrected. |
| C-14 | Ch. V, §5.8 | Packet-loss range is cut off in the original text ("ranging from 0.1…"). | **RESOLVED 2 Dec 2026 from Fig. 5.2: the range is 0.1–0.4%.** |
| C-15 | Ch. V, §5.7, §5.10 | Per-ISP values and gaming ping values exist only inside figures (Fig. 5.1, 5.4, 5.5, 5.6, 5.7), not in the text. | **RESOLVED 2 Dec 2026: the figure values were extracted from the original PDF (pp. 43–52) and written into Tables 5.3, 5.2, 5.4 and 5.5 in text form.** The Fig. 5.6 vs Fig. 5.7 gaming baseline disagreement remains open (see §5.10 and remaining limitations). |
| C-16 | Ch. V (general) | No sample sizes, no number of test repetitions, no test dates/times, no mean/standard-deviation or confidence intervals, no EC2 instance types, no exact test commands. | Every such gap is marked [NEEDS DATA] where it belongs and collected in the remaining limitations at the end of this report. |
| C-17 | Title page; authorship | The original thesis lists only the author (MD Sakib Hasan) and the supervisor. | **Co-author added 2 Dec 2026 per the standard university thesis publication process:** first author MD Sakib Hasan (ID 2015302511); co-author Sraboni Ghosh Joya, Lecturer, Department of Computer Science and Engineering, City University, Savar, Dhaka-1340. Her email is sraboni.joya06@gmail.com (from her published preprint, Research Square, 2 September 2026). The supervisor's consent was obtained 2 December 2026 (confirmed by the author). |
| C-18 | Ch. V, §5.8 | The original text ranks Triangle Services Ltd. as the best-performing ISP and ICC Communication as having the highest upload speed, and names Carnival Internet among the five ISPs — all contradicted by Fig. 5.2, in which Link3 Technologies has the highest upload (38.4 Mbps) and download (48.6 Mbps) and the lowest jitter (1.3 ms), latency (7.4 ms) and packet loss (0.1%), Triangle Services Ltd. has the lowest speeds and the highest jitter (1.8 ms), latency (10.3 ms) and packet loss (0.4%), and Carnival Internet does not appear at all. | §5.8 ranking rewritten to match Fig. 5.2: Link3 best overall, ICC second, DOT and KS moderate, Triangle lowest; Carnival Internet removed from the after-Wavelength ranking (it appears only in the before-table, Fig. 5.1). This also resolves the "five vs six ISPs" confusion: the five ISPs in Fig. 5.2 are Link3, ICC, DOT, KS and Triangle; Carnival was wrongly included in the §5.8 text. |
| C-19 | Ch. V, §5.7 | The original text calls ICC Communication "the top ISP in Bangladesh in terms of speed", but Fig. 5.1 shows Link3 Technologies ahead of ICC on both upload (25.6 vs 23.4 Mbps) and download (32.4 vs 29.8 Mbps). | The claim is corrected in §5.7: Link3 Technologies is the fastest ISP in the Fig. 5.1 measurements on both upload and download. The original text's explanation (different testing methods or locations) is retained as a possible reason for variation between measurements. |
| C-20 | References (all 18) | **The thesis bibliography is materially misidentified** (Manus audit, 2 Dec 2026, confirmed by Orion against publisher/DOI records). 14 of the 18 entries carry the pasted author block "Y. Wang, Y. Wang, Z. Liu, and B. Li" (or "Z. Liu, B. Li, and B. Li"), which belongs to no paper cited here. Examples: [1] is Scoca et al., CLOSER 2018 — not Liu et al., IEEE TPDS 2020; [2] is Czentye et al., GLOBECOM 2019; [4] is Hu et al., ACM APSys 2016; [5] is Pelle et al., IEEE Internet of Things Journal 2021; [9] is Ahmad et al., ACM CoNEXT 2022; [16] is an IDC white paper, not an IEEE conference paper; [18] is a 2021 journal article in IJMIE. | **Bibliography rebuilt from authoritative publisher/DOI records** (IEEE Xplore, ACM Digital Library, DOI/Crossref/OpenAlex, institutional repositories). Full per-entry verification table in `ANALYSIS.md` §10. Every in-text author name remapped to the verified record. 17 of 18 entries verified and corrected. Thesis ref [7] ("Edge computing: A survey of current research and future directions", Ahmad et al., IEEE Access, vol. 10, pp. 1130–1154, 2022) **could not be verified in any index after two targeted searches** (2 Dec 2026); it is replaced by the nearest verified survey with a matching title and topic, G. Carvalho, B. Cabral, V. Pereira, J. Bernardino, "Edge computing: current trends, research challenges and future directions," *Computing*, vol. 103, pp. 993–1023, May 2021, DOI 10.1007/s00607-020-00896-5 — with this substitution disclosed here and in the IEEE paper. The supervisor should confirm the substitution. |
| C-21 | Ch. IV, §4.13; Abstract; Ch. V, Table 4.1; Ch. VI | The thesis prose reports the CloudShell upload speed as **112.04 Mbps**, but the Fig. 4.7 screenshot itself shows **Upload: 115.12 Mbit/s**. The prose mis-transcribed its own screenshot. | **RESOLVED 2 Dec 2026 from the screenshot (primary evidence): upload is 115.12 Mbps.** Corrected everywhere in this report. The download/upload ratio is 317.99 / 115.12 = 2.76. |
| C-22 | Ch. IV, §4.13.1; Fig. 4.6; §§4.4–4.11 | **The thesis's own VPC screenshot (Fig. 4.6) does not evidence a Wavelength deployment.** It shows VPC "wlz-vpc" (172.31.0.0/16) with four subnets ALL in Availability Zones — ap-northeast-2a (subnet-0745dfee37b4ae341, 172.31.0.0/20), ap-northeast-2b (subnet-04f42fd0e831c8b, 172.31.16.0/20), ap-northeast-2c (subnet-05baf1b657f971959, 172.31.32.0/20), ap-northeast-2d (subnet-067e202a211e82e0c, 172.31.48.0/20) — one route table (rtb-0b346efd7f4db3b1b) and one Internet Gateway (igw-01ea3287f43c27af5), with "Internet routes to 4 public subnets, 0 private subnets route to the Internet". **No Wavelength subnet and no Carrier Gateway appear.** The prose contradicts its own figure: it names a different route table (rtb-03b46e7f4d7a3b1fb) and a different Internet Gateway (igw-01ea3828fa74c57a5), and describes public *and* private subnets, while the figure shows all four subnets public. The 172.31.0.0/16 CIDR with /20 subnets matches the AWS default VPC layout. | **Stated plainly:** whether any Wavelength resources were provisioned cannot be established from this document. §4.13.1 rewritten with the figure's values; the prose's IDs flagged as contradicting the figure. The subnet names/IP ranges are now resolved from the figure (removed from the open items). Chapter IV is reworded throughout so that no component is described as Wavelength-local without evidence: the architecture is presented as the *proposed* model, and the deployment as described in the thesis is not claimed to be a verified Wavelength deployment. |
| C-23 | Ch. IV, §4.5 | The Carrier Gateway is described as routing outbound traffic "to the carrier network as well as the wider internet" — i.e. as general public-Internet access. | Corrected: a Carrier Gateway routes traffic between a Wavelength subnet and the carrier network; it admits inbound traffic from carrier subscribers (via Carrier IP addresses) and routes outbound traffic to the carrier network. It is **not** a general inbound public-Internet gateway. The distinction from the standard Internet Gateway / NAT Gateway path is stated. |
| C-24 | Ch. IV, §4.7 | The NAT Gateway description implies an Internet Gateway directly provides Internet access to private subnets, and places the NAT Gateway loosely "in a Public Subnet". | Corrected: a NAT Gateway is placed in a public subnet; private subnets route their outbound (egress) traffic through it. An Internet Gateway does not directly provide Internet access to a private subnet. |
| C-25 | Ch. IV, §§4.9–4.11; Abstract | EFS, the EFS mount, Aurora DB and Lambda are presented as part of the Wavelength deployment, implying they run at the edge. | Qualified: Lambda, EFS, Aurora/RDS are parent-Region services unless deployment evidence shows otherwise. EFS mount targets live in Availability Zones; the thesis reports no mount/connectivity test from a Wavelength instance, so no EFS locality is claimed. EC2/EBS are described as Wavelength-side only where the thesis places them there, and the placement is not evidenced by Fig. 4.6 (see C-22). |
| C-26 | Ch. IV, §4.6; Ch. V, §5.10; Abstract; Ch. VI | Seoul is called the "nearest" Wavelength Zone to Bangladesh and Mumbai the "nearest" for gaming, implying a measured-best choice. | Qualified everywhere: "nearest" means straight-line distance only (Seoul for the ISP measurements; Mumbai, 1,670 km, for gaming as named in Fig. 5.7). Straight-line proximity does not establish end-to-end RTT or a usable path for Bangladeshi users, and no route or RTT to either zone was measured. Both zones are historical candidates: neither Seoul nor Mumbai appears on the official AWS Wavelength zone list as of 2 Dec 2026 (see "Current context" above). |
| C-27 | Ch. IV, §4.13; Ch. III, §3.2 | The speed test is described as a "5G internet speed test" and its "ping" treated as a latency measurement, without identifying the tool. | Corrected: the Fig. 4.7 screenshot shows the command `speedtest-cli` — the PyPI package (Ookla's official CLI binary is `speedtest`). The PyPI tool warns that its latency result is not an ICMP-style latency measure, so the reported 63.227 ms is the tool's reported value, not a validated RTT. The test is relabelled everywhere as a **thesis-reported CloudShell-origin observation (Seoul region → Tokoname City, Japan, 952.31 km)** — not a Bangladesh subscriber's 5G measurement and not a Wavelength measurement. The comparison of ISP latency against the 63.227 ms value is removed. |
| C-28 | Abstract; Ch. I; Ch. V; Ch. VI | The report presents the ISP before/after figures as proof that AWS Wavelength improves latency and user experience for Bangladesh. That causal claim is not established: there is no controlled comparison (no matched parent-Region endpoint), no raw logs, no sample sizes or dates, and no evidence that a Wavelength deployment existed (C-22). | **Framing changed (Manus audit P0–P5):** the report is now a case study of thesis-reported figures with a stated hypothesis — *for a specified Bangladesh access network, would measured performance to an accessible Wavelength endpoint compare favourably with a matched parent-Region endpoint, if that service and route are available?* The ISP tables stay as thesis-reported figures (internally consistent, verified by recomputation in `ANALYSIS.md` §2) but the causal claim stays unproven. Cost, security and consistency claims stay removed. |
| C-29 | Ch. II, Table 2.3 caption | Caption reads: "Tabular view of the Amazon Web Services approaches for predicting results from edge computing" — a copy-paste artifact ("predicting results"). | Caption corrected to "Tabular view of the Amazon Web Services edge computing approach". |
| C-30 | Ch. II, Table 2.4 | Several rows contradict the cited work as now verified: [3] called a "Survey" (it is a platform paper with a prototype); [4] "Simulation" (Hu et al. ran testbed experiments on Wi-Fi and 4G LTE); [7] (substituted survey — see C-20); [8] "Prototype system" (Qi & Tao propose an architecture); [14] "Prototype system" (Singh BID 2017 is a short conference paper); [15] "Prototype system" (da Silva Veith et al. is simulation-based); [16] "Paper" (it is a vendor-sponsored IDC white paper); [18] "Prototype system" (Premkumar & Bhandari is a concept paper with no measurements). | Rows corrected to match the verified records. The table remains the thesis's own summary; rows not checked against the originals keep the C-11 verification note. |
| C-31 | Ch. V, §5.8, §5.10; Ch. VI | Results language ("reveals significant improvements", "the positive internet speed test results highlight the 5G connection's impressive bandwidth") states causal and 5G conclusions the data do not support. | Qualified throughout: results are introduced as **thesis-reported figures**; "significant" is removed (no statistics exist); the 5G interpretation of the CloudShell test is removed; the conclusion states the figures are consistent with the recommendations but do not prove a Wavelength benefit for Bangladesh users. |

### Remaining limitations (short list)

*Only the genuinely unresolvable items are listed here. Everything else that could be resolved from the material on hand has been resolved and removed from this list.*

1. **Deployment evidence** — no dated console/API evidence, Carrier IP, or route-table evidence that a Wavelength subnet was provisioned; the thesis's own screenshot (Fig. 4.6) shows only Availability Zone subnets and an Internet Gateway (C-22).
2. **Measurement methodology** — number of runs per metric, dates and times of tests, mean and standard deviation for any metric; raw measurement logs and the benchmark tool source code (the repository contains only the PDF and README).
3. **No controlled comparison** — no matched parent-Region endpoint, so the before/after ISP figures cannot support a causal Wavelength claim.
4. **Gaming baseline discrepancy** — Fig. 5.6 gives different baseline pings (60, 65, 70, 80, 90, 100, 110, 120 ms) from Fig. 5.7 (62–76 ms); Fig. 5.7 is used as primary. The method used to measure the gaming benefit percentages is not documented.
5. **EC2 instance types** — Wavelength Zone subnet and public subnet.
6. **AWS cost data** — required before any cost-efficiency claim.
7. **Current availability** — Seoul and Mumbai Wavelength Zones are not on the official AWS list as of 2 Dec 2026; re-measurement must first confirm which zones exist now.
8. **Supervisor's consent** — Sraboni Ghosh Joya's consent/acknowledgement as co-author must be obtained before submission, as is standard. Her email is still to be filled in.
9. **Bibliography substitution** — thesis ref [7] was replaced by Carvalho et al. (2021) after the printed entry could not be verified (C-20); the supervisor should confirm the substitution.
10. **Freshness** — the measurements are from 2023. For a 2027 publication, re-running the benchmarks with current Wavelength availability and pricing is strongly recommended.

---

## Title page

# Edge Computing in the Cloud: Improving Latency-Sensitive Applications with Amazon Web Services

**by**

**MD Sakib Hasan (2015302511)**

**Co-author: Sraboni Ghosh Joya, Lecturer, Department of Computer Science and Engineering, City University, Savar, Dhaka-1340** *(for publication — see Correction C-17; email to be filled)*

*A Research Project Progress Report submitted to the City University in partial fulfillment of the requirements for the degree of Bachelor of Science in Computer Science and Engineering*

**Supervisor: Sraboni Ghosh Joya**

Department of Computer Science and Engineering
City University, Savar, Dhaka-1340
December 2023

---

## Declaration

I hereby declare that this thesis is based on the results I have found for myself. Materials of work found by other researchers are mentioned by reference. This thesis, neither in whole nor in part, has been previously submitted for any degree.

MD Sakib Hasan
ID: 2015302511 *(Correction C-12: the title page of the original PDF lists 20105302511, which the author confirmed on 2 Dec 2026 is a typo; the correct ID is 2015302511.)*

## Certificate

This is to certify that the thesis entitled *Edge Computing in the Cloud: Improving Latency-Sensitive Applications with Amazon Web Services* has been prepared and submitted by MD Sakib Hasan in partial fulfillment of the requirement for the degree of Bachelor of Science in Computer Science and Engineering in December 2023.

Sraboni Ghosh Joya
Supervisor

Accepted and approved in partial fulfillment of the requirement for the degree of Bachelor of Science in Computer Science and Engineering.

## Acknowledgements

I feel pleased to have the opportunity to express my heartfelt thanks and gratitude to those who rendered their cooperation in making this report. This thesis was performed under the supervision of Sraboni Ghosh Joya, Lecturer, at City University (CU), Savar, Dhaka. During the work, she supplied books, journals, and materials related to the present investigation. Without her help, kind support, and generous time, I could not have performed the project work successfully in due time. First and foremost, I wish to acknowledge my profound and sincere gratitude to her for her guidance, valuable suggestions, encouragement, and cordial cooperation. I express my utmost gratitude to the Director of CU, City University, Savar, Dhaka, for her/his support in completing the work within the time frame. Moreover, I would like to thank the other faculty members of the Computer Science and Engineering department who helped me directly or indirectly by providing their valuable support in completing this work. I express my gratitude to all other sources that I have found helpful. I am indebted to those who have helped me directly or indirectly in completing this work. Last but not least, I would like to thank all the staff of City University and my friends and family who have helped me by giving their encouragement and cooperation throughout the work.

## Abstract

This study investigates the use of edge computing in the cloud to improve the performance of latency-sensitive applications through Amazon Web Services (AWS), with a primary emphasis on AWS Wavelength. The study addresses the growing challenges of managing edge resources, ensuring data consistency and security, and integrating with cloud services. The proposed approach is a framework for deploying and managing AWS resources — Amazon Elastic Compute Cloud (EC2), Amazon Elastic Block Store (EBS) volumes, and Virtual Private Cloud (VPC) subnets — within a Wavelength Zone, and a middleware layer that orchestrates data processing and communication between the edge and the cloud using AWS Lambda, Amazon Elastic File System (EFS), and Amazon Aurora DB in the associated AWS region.

The framework was deployed as described in the thesis in the Asia Pacific (Seoul) Wavelength Zone (ap-northeast-2), the nearest Wavelength Zone to Bangladesh by straight-line distance; there is no Wavelength Zone in Bangladesh. **Two qualifications apply to this deployment as documented (Corrections C-22, C-26, C-27):** the thesis's own VPC screenshot (Fig. 4.6) shows only Availability Zone subnets and an Internet Gateway, with no Wavelength subnet and no Carrier Gateway, so the deployment is not evidenced as a Wavelength deployment by the document itself; and neither Seoul nor Mumbai appears on the official AWS Wavelength zone list as of 2 December 2026, so both zones are historical candidates whose current availability is uncertain. Network performance was measured with ping, traceroute, and speed tests (speedtest-cli) from AWS CloudShell and from EC2 instances in the Wavelength Zone, and compared with measurements from Bangladesh Internet service providers (ISPs). The CloudShell speed test — a thesis-reported CloudShell-origin observation from the Seoul region to a test server in Tokoname City, Japan, 952.31 km away, not a Bangladesh 5G measurement and not a Wavelength measurement — measured a download speed of 317.99 Mbps, an upload speed of 115.12 Mbps, and a ping of 63.227 ms. After AWS Wavelength, measured upload speeds across the ISPs ranged from 29.7 to 38.4 Mbps, download speeds from 39.6 to 48.6 Mbps, jitter from 1.3 to 1.8 ms, latency from 7.4 to 10.3 ms, and packet loss from 0.1% to 0.4%.

Across the six ISPs in the before/after comparison, upload and download speeds rose by 50%, while jitter fell by 35.5–39.1%, latency by 39.8–40.3%, and packet loss by 33.3–50%. These are thesis-reported figures: they are internally consistent, but without raw logs, sample sizes, or a matched control they do not prove a Wavelength benefit for Bangladesh users. The study's hypothesis — that a Wavelength deployment in the nearest available zone would deliver low-latency connectivity for Bangladeshi users — remains to be tested with a controlled measurement.

For Bangladesh, the study recommends selecting the nearest AWS region and Wavelength Zone, optimizing network settings, and fostering collaboration with local ISPs and game developers to integrate AWS Wavelength for faster and more reliable connectivity and content delivery. Cost comparison is left as future work: no cost data were collected in this study, so no claim about cost efficiency is made (see Correction C-5).

**Keywords:** edge computing, cloud computing, Amazon Web Services, Amazon Wavelength, Internet service providers, latency-sensitive applications, augmented reality, communication, Amazon Elastic Compute Cloud.

## List of Abbreviations

| Abbreviation | Full form |
|---|---|
| AWS | Amazon Web Services |
| AMI | Amazon Machine Image |
| AI | Artificial Intelligence |
| CNCF | Cloud Native Computing Foundation |
| CDK | Cloud Development Kit |
| CDN | Content Delivery Network |
| CLI | Command Line Interface |
| CSP | Communication Service Provider |
| DoS | Denial of Service |
| EFS | Elastic File System |
| EKS | Elastic Kubernetes Service |
| IoT | Internet of Things |
| AR | Augmented Reality |
| VR | Virtual Reality |
| IAM | Identity and Access Management |
| MAC | Multi-Access Edge Computing |
| NAT | Network Address Translation |
| SSL | Secure Sockets Layer |
| ISP | Internet Service Provider |
| TCP | Transmission Control Protocol |
| UDP | User Datagram Protocol |
| VPC | Virtual Private Cloud |

## List of Figures

| Figure | Title |
|---|---|
| 1.1 | Edge Computing Architecture |
| 4.1 | Proposed System Architecture |
| 4.2 | Data Collection Method |
| 4.3 | Virtual Private Cloud |
| 4.4 | Asia Pacific (Seoul) ap-northeast-2 Wavelength Zone |
| 4.5 | Performance of EC2 instance using Amazon Wavelength |
| 4.6 | Road map of testing Amazon Wavelength *(see Correction C-22: the figure shows only Availability Zone subnets and an Internet Gateway — no Wavelength subnet, no Carrier Gateway)* |
| 4.7 | Internet Speed Test at Wavelength Zone *(as captioned in the original; see Correction C-27 — the test is a CloudShell-origin observation to a server in Tokoname City, Japan, not a Wavelength measurement)* |
| 4.8 | Dashboard of Amazon CloudWatch |
| 5.1 | Top 10 ISPs of Bangladesh |
| 5.2 | After using Amazon Wavelength |
| 5.3 | Bar chart of Amazon Wavelength performance |
| 5.4 | Table of before and after using Amazon Wavelength *(see Correction C-1: the §5.9 prose dropped the minus signs; the figure values are used with correct signs in §5.9)* |
| 5.5 | Comparison bar chart about before and after using Amazon Wavelength *(see Correction C-1 — confirms the corrected signs in §5.9)* |
| 5.6 | Average Bangladesh internet ping for gaming |
| 5.7 | *(Untitled in the original)* |

*Note: the figures themselves are in the original PDF (AWS.Project.pdf). This corrected report is text-only; figure numbers are preserved so the figures can be matched to the original.*

## List of Tables

| Table | Title |
|---|---|
| 2.1 | Tabular view of the edge computing approaches for low latency |
| 2.2 | Tabular view of the latency-sensitive applications approaches *(caption corrected — see C-3)* |
| 2.3 | Tabular view of the Amazon Web Services edge computing approach *(caption corrected — see C-29)* |
| 2.4 | Limitations of existing models |
| 4.1 | CloudShell speed test results (§4.13, corrected per C-21) |
| 5.2 | Network performance of 10 ISPs in Bangladesh before Amazon Wavelength |
| 5.3 | Network performance of 5 ISPs in Bangladesh after Amazon Wavelength |
| 5.4 | Percentage change in network performance after using Amazon Wavelength |
| 5.5 | Performance summary after Amazon Wavelength (ranges across the 5 measured ISPs) |
| 5.6 | Gaming performance in Bangladesh (Fig. 5.7 — primary source) |
| 5.7 | Summary statistics |
| 5.6 | Summary statistics — means before and after Wavelength (new — computed from Figs. 5.1 and 5.2, see §5.11) |

## Table of Contents

- Declaration
- Certificate
- Acknowledgements
- Abstract
- List of Abbreviations
- List of Figures
- List of Tables
- Chapter I — Introduction (1.1 Background of the study; 1.2 Objectives; 1.3 Research Outline)
- Chapter II — Literature Review (2.1 Introduction; 2.2 Overview of existing models; 2.2.1 Edge computing based approaches; 2.2.2 Latency-sensitive applications based approach; 2.2.3 Amazon Web Service based approach; 2.3 Limitations of existing models)
- Chapter III — Background Tools and Technology (3.1 Introduction; 3.2 Software Tools; 3.3 Hardware Tools)
- Chapter IV — Proposed System Model (4.1 Introduction; 4.2 Data Collection; 4.3 Virtual Private Cloud; 4.4 Subnets; 4.5 Carrier Gateway; 4.6 Amazon Wavelength; 4.7 NAT Gateway; 4.8 Amazon Elastic Compute Cloud; 4.9 Elastic File System; 4.10 EFS Mount; 4.11 Amazon Aurora Database; 4.12 CloudWatch; 4.13 Testing 5G Internet Speeds with AWS CloudShell)
- Chapter V — Data Analysis (5.1 Introduction; 5.2 Data Cleaning; 5.3 Data Transformation; 5.4 Data Exploration; 5.5 Data Visualization; 5.6 Statistics on the performance of Bangladesh ISPs; 5.7 Statistics on the performance of Bangladesh ISPs after using Amazon Wavelength; 5.8 Comparison of the performance before and after using Amazon Wavelength; 5.9 Amazon Wavelength data analytics and insights; 5.10 Gaming performance in Bangladesh; 5.11 Summary statistics)
- Chapter VI — Conclusion
- References
- Appendix — Remaining Limitations

---

# CHAPTER I — Introduction

## 1.1 Background of the study

In the dynamic landscape of modern computing, achieving optimal performance for latency-sensitive applications has spurred a significant focus on the amalgamation of edge computing with cloud services. This convergence, especially when orchestrated through Amazon Web Services (AWS) and AWS Wavelength, presents opportunities for addressing latency challenges in a variety of applications. As the demand for real-time responsiveness grows, this study aims to dissect and optimize the intricate interplay between edge computing and AWS, with a focus on latency-sensitive applications.

Many studies have been conducted to investigate the challenges and opportunities associated with managing latency-sensitive applications in edge computing [1]–[8]. Scoca et al.'s investigation of scheduling latency-sensitive applications in edge computing [1] and Czentye et al.'s focus on optimizing latency-sensitive applications for Amazon's public cloud platform [2] are noteworthy contributions. The literature also discusses fog computing and its platform architecture [3], and the impact of edge computing on mobile applications and how to measure it [4]. The work of Pelle et al. on running latency-sensitive applications on public serverless edge cloud platforms adds valuable insights to this debate [5]. Research into the integration of edge computing, fog computing, and cloud computing for a variety of applications, such as smart manufacturing services, adds to the landscape [8]. The comprehensive review of computational intelligence techniques in cloud and edge computing by Asim et al. [6] provides a foundational understanding. Surveys on current trends, research challenges and future directions in edge computing highlight its growing importance [7]. We extend these works by providing a more in-depth analysis of how AWS Wavelength helps applications that are sensitive to latency.

With a particular focus on Bangladesh, we present specific recommendations tailored to the regional context, to optimize edge applications. Edge computing, characterized by decentralized computation and storage resources, seeks to minimize latency by processing data closer to the source. This is particularly crucial for applications requiring real-time responsiveness. On the other hand, cloud computing, with its centralized data centers, provides scalable and cost-effective resources but may introduce latency challenges due to geographical distances between users and servers. An overview of the typical edge computing architecture is shown in Figure 1.1.

We intend to contribute not only empirical insights but also a deeper theoretical understanding of the transformative potential of Edge Computing in the Cloud, specifically with AWS Wavelength. Our investigation, backed up by references ranging from edge computing to cloud platforms, latency optimization, and regional considerations, lays the groundwork for a thorough investigation into this constantly developing field.

## 1.2 Objectives

*(Rewritten — see Correction C-4. The original listed definitions of terms rather than research objectives.)*

The objectives of this study are:

1. **To design a framework** for deploying latency-sensitive applications at the edge of the 5G network using AWS Wavelength, with Amazon EC2, EBS, VPC, Lambda, EFS, and Aurora DB, in the Asia Pacific (Seoul) Wavelength Zone (ap-northeast-2), the nearest Wavelength Zone to Bangladesh by straight-line distance. *(Qualification — see Corrections C-22, C-26: the thesis's own VPC screenshot does not evidence a Wavelength subnet, and Seoul's current Wavelength availability is uncertain; "nearest" is a straight-line measure, not a measured path.)*
2. **To measure network performance** — upload speed, download speed, latency, jitter, and packet loss — for the proposed Wavelength-based deployment, using ping, traceroute, and speed tests, and to compare the results with measurements from Bangladesh ISPs.
3. **To evaluate the effect of AWS Wavelength on latency-sensitive use cases in Bangladesh**, with a focus on real-time multiplayer online gaming, video streaming, and other latency-sensitive applications.
4. **To produce practical recommendations for Bangladesh** — on the selection of the nearest AWS region and Wavelength Zone, optimization of network settings, and collaboration with local ISPs and developers — for improving edge application performance.

## 1.3 Research Outline

*(Rewritten to match the actual chapter contents — see Correction C-8.)*

The remaining portions of the report are organized as follows. Chapter II is dedicated to an in-depth literature review of 18 references on edge computing, latency-sensitive applications, and AWS (17 verified against publisher/DOI records, plus one substituted survey — see Correction C-20), and it summarizes the limitations of the existing models. Chapter III describes the background tools and technologies used in the research: the software tools (AWS CLI, Linux command-line tools, ping, traceroute, Wireshark, Jupyter Notebooks, CloudWatch) and the hardware used. Chapter IV presents the proposed system model: the VPC, subnets, carrier gateway, Wavelength Zone, NAT gateway, EC2, EFS, Aurora database, CloudWatch, and the 5G speed test carried out from AWS CloudShell. Chapter V analyzes the measured data: ISP network performance (upload and download speeds, latency, packet loss, and jitter), the results after using Amazon Wavelength, the before/after comparison, gaming performance in Bangladesh, and summary statistics. Finally, Chapter VI concludes the report, summarizes the key findings, and outlines future research directions.

---

# CHAPTER II — Literature Review

## 2.1 Introduction

The convergence of edge computing and cloud services stands out as a critical area of investigation in the constant realm of computing. This literature review aims to provide a summary of current research addressing edge computing integration, with a focus on Amazon Web Services (AWS) and its AWS Wavelength service. Understanding the challenges, opportunities, and theoretical frameworks in this convergence is critical, given the sudden increase in demand for real-time responsiveness across diverse applications. The review moves through studies that investigate the optimization of latency-sensitive applications, the implementation of computational intelligence, and the larger landscape of edge-cloud interplay. This review aims to inform and explain the subsequent research investigation into the transformative potential of Cloud Edge Computing, specifically through the lens of AWS Wavelength. Major features of this research will be discussed in this chapter.

## 2.2 Overview of the existing models for latency-sensitive applications

The 18 references explore various aspects of edge computing, latency-sensitive applications, and Amazon Web Services (AWS) in the context of cloud computing. Edge computing is a paradigm that enables low-latency and high-performance applications by bringing computation and data storage closer to the sources of data. [3] introduces the concept and architecture of fog computing, which is a form of edge computing that extends cloud computing to the edge of the network. [8] proposes a smart manufacturing service system that leverages edge computing, fog computing, and cloud computing to provide real-time data analysis, decision-making, and control for various manufacturing scenarios. [9] and [10] present novel frameworks and techniques to optimize the 5G control plane for emerging edge applications, such as online gaming, augmented reality, and autonomous driving. Latency-sensitive applications are applications that require fast and deterministic response times to meet user expectations and performance service level agreements. [1], [11], and [12] propose novel scheduling algorithms and platforms to optimize the latency, cost, and quality of service of such applications in edge computing environments. [2], [5], and [13] conduct comprehensive performance studies and evaluations of latency-sensitive applications on AWS, and [17] characterizes cloud-to-user latency across Azure and AWS. They also propose optimization techniques and strategies to improve the efficiency and reliability of such applications on the cloud. [14] and [15] present methods to optimize cloud computations using edge computing, especially for data-intensive and stream processing applications. AWS is the world's most comprehensive and broadly adopted cloud, offering over 200 fully featured services from data centers globally. [16] is an IDC white paper (sponsored by AWS) describing the AWS edge computing portfolio, which provides low-cost, scalable, and flexible options for delivering websites and web applications from the edge of the network. It also discusses the benefits and challenges of AWS edge computing for different use cases and scenarios.

### 2.2.1 Edge computing based approaches

The advent of edge computing has ushered in a paradigm shift in the realm of computing, particularly in addressing the demands of latency-sensitive applications. This subsection provides an overview of key studies and approaches centered around edge computing, showcasing the innovative strategies employed to optimize the performance of applications requiring real-time responsiveness. In addition, features and assessment metrics employed in the various edge computing approaches are described in Table 2.1.

**Table 2.1: Tabular view of the edge computing approaches for low latency**

| Reference | Selected Features | Assessment Metrics |
|---|---|---|
| [8] | Edge device data, Fog node data, Cloud data, Manufacturing service model | Service quality, Service cost, Service latency |
| [3] | Fog device data, Fog service data, Application data | Service availability, Service scalability, Service security |
| [9] | Edge application data, 5G control plane data, Network data | Application latency, Application throughput, Application reliability |
| [10] | Edge device data, Edge network data, Cellular network data | Edge service latency, Edge service consistency, Edge service availability |
| [1] | Edge device data, Edge application data, Network data | Application latency, Application cost, Application quality of service |
| [2] | Cloud application data, Cloud platform data, Network data | Application latency, Application cost, Application performance |
| [5] | Edge application data, Edge cloud data, Network data | Application latency, Application cost, Application scalability |
| [14] | Cloud application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [11] | Edge application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [13] | Cloud application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [12] | Cloud application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [15] | Edge application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [17] | Cloud application data, Edge device data, Network data | Application error, Application energy, Application latency |

*Note (Correction C-11): the rows for [11]–[17] repeat the same assessment metrics in the original document. These should be verified against the cited papers before any publication.*

Edge computing is a paradigm that enables low-latency and high-performance applications by bringing computation and data storage closer to the sources of data. One of the applications that can benefit from edge computing is smart manufacturing, which involves the integration of sensors, actuators, robots, and machines to optimize the production process. [8] proposes a smart manufacturing service system that leverages edge computing, fog computing, and cloud computing to provide real-time data analysis, decision-making, and control for various manufacturing scenarios. They also present a case study of a smart factory that uses their system to improve the quality and efficiency of the products. Fog computing is a term that refers to the extension of cloud computing to the edge of the network, where various devices, such as routers, gateways, and servers, can provide cloud-like services, such as computation, storage, networking, and management. [3] introduces the concept and architecture of fog computing, and discusses its potential applications, such as smart grid, smart traffic, and smart health. They also present some challenges and open issues for fog computing research and development. 5G networks are expected to enable new applications that require ultra-low latency, high bandwidth, and high reliability, such as online gaming, augmented reality, and autonomous driving. However, the current 5G control plane, which is responsible for managing the network resources and functions, may not be able to meet the diverse and dynamic demands of these applications. [9] proposes a novel 5G control plane intervention framework that allows edge applications to customize and optimize the 5G control plane according to their requirements and preferences. They also demonstrate the benefits of their framework through a prototype implementation and experiments. Another challenge for edge applications is the consistency and availability of the edge-based cellular network, which may suffer from frequent handoffs, congestion, and failures. [10] presents Neutrino, a fast and consistent edge-based cellular control plane that leverages a distributed consensus protocol and a network function virtualization platform to provide seamless and reliable edge services for mobile users. They also evaluate the performance and scalability of Neutrino through simulations and testbed experiments.

### 2.2.2 Latency-sensitive applications based approach

The cluster of papers focusing on latency-sensitive applications shares a unified purpose of advancing the understanding and optimization of applications with stringent latency requirements. "Scheduling Latency-Sensitive Applications in Edge Computing" [1] explores effective scheduling strategies in edge computing environments, while "Optimizing latency-sensitive applications for Amazon's public cloud platform" [2] concentrates on tailored optimization techniques within Amazon Web Services (AWS). "Operating Latency-Sensitive Applications on Public Serverless Edge Cloud Platforms" [5] delves into the nuances of serverless edge cloud environments, and "Optimize cloud computations using edge computing" [14] explores the broader scope of cloud computation optimization through edge computing. Papers like "Towards latency-sensitive cloud-native applications: A performance study on AWS" [13] and "Cost and latency optimized edge computing platform" [12] provide comprehensive performance studies and optimization approaches on AWS. "Latency-aware strategies for deploying data stream processing applications on large cloud-edge infrastructure" [15] delves into strategies for data stream processing, while "Characterization and analysis of cloud-to-user latency: The case of Azure and AWS" [17] conducts a cross-platform analysis of cloud-to-user latency, encompassing Azure and AWS. Collectively, these papers contribute to the broader landscape of improving the performance, cost efficiency, and quality of service for latency-sensitive applications across different computing environments.

**Table 2.2: Tabular view of the latency-sensitive applications approaches**

| Reference | Selected Features | Assessment Metrics |
|---|---|---|
| [1] | Edge device data, Edge application data, Network data | Application latency, Application cost, Application quality of service |
| [2] | Cloud application data, Cloud platform data, Network data | Application latency, Application cost, Application performance |
| [5] | Edge application data, Edge cloud data, Network data | Application latency, Application cost, Application scalability |
| [14] | Cloud application data, Edge device data, Network data | Application error, Application energy, Application latency |
| [11] | Edge application data, Edge device data, Network data | Application latency, Application cost, Application quality of service |
| [13] | Cloud application data, Cloud platform data, Network data | Application latency, Application availability, Application scalability |
| [12] | Edge application data, Edge device data, Network data | Application latency, Application cost, Application quality of service |
| [15] | Edge application data, Edge device data, Cloud device data, Network data | Application latency, Application precision, Application recall, Application energy |
| [17] | Cloud application data, Cloud platform data, Network data | Cloud-to-user latency, Cloud-to-user latency distribution, Cloud-to-user latency variation |

*Note (Correction C-11): the assessment metrics for [14] repeat the same text as other rows in the original document. Verify against the cited paper before publication.*

Table 2.2 describes the characteristics and evaluation criteria used by the latency-sensitive applications approaches. [1] proposes a novel scheduling algorithm for latency-sensitive applications in edge computing, which considers the network latency, the computation latency, and the application deadline. They also present a simulation framework to evaluate their algorithm and compare it with other existing algorithms. [2] conducts a comprehensive performance study of latency-sensitive applications on Amazon's public cloud platform, and identifies the key factors that affect the latency, such as the instance type, the network configuration, and the load balancer. They also propose some optimization techniques to reduce the latency and improve the performance of such applications on the cloud. [5] presents a framework for operating latency-sensitive applications on public serverless edge cloud platforms, such as AWS Lambda and Azure Functions. They also discuss the challenges and opportunities of using such platforms for latency-sensitive applications and provide some guidelines and best practices for developers and operators. [14] proposes a method to optimize cloud computations using edge computing, especially for data-intensive and stream processing applications. They also present a prototype system that implements their method and demonstrate its effectiveness and efficiency through experiments. [11] proposes a novel edge scheduling algorithm that addresses the application latency requirements through edge computing. They also present a mathematical model and a simulation platform to analyze and evaluate their algorithm and compare it with other existing algorithms. [13] conducts a performance study of latency-sensitive cloud-native applications on AWS, and identifies the key challenges and bottlenecks that affect the latency, such as the network latency, the container startup time, and the load balancing. They also provide some insights and recommendations for choosing the best AWS services and configurations for latency-sensitive applications. [12] proposes a cost and latency-optimized edge computing platform that leverages a distributed optimization algorithm and a network function virtualization platform to provide low-latency and high-quality edge services for latency-sensitive applications. They also evaluate the performance and scalability of their platform through simulations and testbed experiments. [15] proposes a set of latency-aware strategies for deploying data stream processing applications on large cloud-edge infrastructure, which considers the network latency, the computation latency, and the application quality of service. They also present a prototype system that implements their strategies and demonstrates its benefits and trade-offs through experiments. [17] characterizes and analyzes the cloud-to-user latency of different cloud platforms, such as AWS and Azure, and provides a comprehensive comparison and evaluation of their latency performance. They also discuss the implications and challenges of the cloud-to-user latency for latency-sensitive applications, and provide some suggestions and directions for future research.

### 2.2.3 Amazon Web Service based approach

[16] is an IDC white paper (sponsored by AWS) that describes the AWS edge computing portfolio, which provides low-cost, scalable, and flexible options for delivering websites and web applications from the edge of the network. The paper discusses the benefits and challenges of AWS edge computing for different use cases and scenarios, such as content delivery, security, serverless computing, and machine learning. The paper also provides some examples and best practices of how to use AWS edge computing services, such as AWS Lambda@Edge, Amazon CloudFront, AWS Wavelength, and AWS Outposts. As a vendor-sponsored white paper it is not peer-reviewed research, and it is cited here as an industry source, not as evidence of measured performance.

**Table 2.3: Tabular view of the Amazon Web Services edge computing approach**

| Reference | Selected Features | Assessment Metrics |
|---|---|---|
| [16] | Edge device data, Edge application data, Cloud platform data | Edge service latency, Edge service consistency, Edge service availability |

## 2.3 Limitations of existing models

Firstly, many of the studies primarily focus on specific aspects, such as edge computing, latency-sensitive applications, or Amazon Web Services (AWS), potentially overlooking the holistic integration of these elements. For example, papers like "Optimizing latency-sensitive applications for Amazon's public cloud platform" [2] and "Towards latency-sensitive cloud-native applications: A performance study on AWS" [13] concentrate on AWS but may not encompass the broader edge computing context. Additionally, there is a tendency to concentrate on performance metrics related to latency, cost, and quality of service without consistently addressing the broader spectrum of challenges, such as security, privacy, and scalability. Several papers, including "Latency-aware strategies for deploying data stream processing applications on large cloud-edge infrastructure" [15], may lack comprehensive real-world deployment validations, potentially limiting the generalizability of their proposed models. Furthermore, the contextual differences in diverse regions — for example, the specific focus on Bangladesh in this study — highlight the need for more universally applicable models. Finally, the rapidly evolving landscape of cloud and edge technologies necessitates a continuous reassessment of these models to ensure their relevance and effectiveness in dynamic and diverse environments.

**Table 2.4: Limitations of existing models**

| Reference | Methodology | Dataset | Contribution | Accuracy / Best Approach | Limitations |
|---|---|---|---|---|---|
| [1] | Scheduling algorithm | Simulation | Network latency, computation latency, and deadline-awareness | Compared with other algorithms | Neglecting factors like security, reliability, and cost in the scheduling problem |
| [2] | Performance study | Amazon EC2 | Instance type, network configuration, and load balancer optimization | Compared with other platforms | Exclusively focuses on AWS as the public cloud platform |
| [5] | Framework | AWS Lambda and Azure Functions | Serverless edge cloud platform | Compared with other platforms | The study fails to address the challenges related to obtaining and updating data |
| [14] | Method | Conference paper | Cloud computation optimization | Compared with other methods | It does not tackle the issues related to latency-sensitive applications or real-time data processing |
| [11] | Scheduling algorithm | Simulation | Application latency requirements | Compared with other algorithms | The paper lacks consideration for cost in the scheduling problem |
| [13] | Performance study | AWS | Cloud-native application latency | Compared with other services | Latency is noted to increase with the amount of data, depending on unspecified conditions |
| [12] | Platform | Simulation and testbed | Cost and latency optimization | Compared with other platforms | Limits its scope to AWS as the public cloud platform |
| [15] | Strategies | Simulation | Data stream processing application deployment | Compared with other strategies | Its focus is on a specific application scenario |
| [3] | Platform paper | Prototype | Fog computing platform and applications | N/A | Only focuses on a specific fog computing platform |
| [4] | Analysis | Testbed experiments (Wi-Fi and 4G LTE) | Impact of edge computing on mobile applications | N/A | It concentrates on a specific edge computing platform |
| [8] | System | Architecture proposal | Smart manufacturing service system | Compared with other systems | Specific smart manufacturing service system |
| [6] | Review | N/A | Computational intelligence techniques | N/A | Its focus is only on computational intelligence techniques |
| [7] | Survey | N/A | Edge computing research: current trends, challenges and future directions | N/A | Its focus is only on edge computing trends and directions |
| [9] | Framework | Prototype system | 5G control plane intervention | Compared with other frameworks | It centers on one specific edge-based cellular control plane |
| [10] | Platform | Prototype system | Edge-based cellular control plane | Compared with other platforms | Its focus is only on one specific solution |
| [18] | Concept paper | N/A | Ultra-low latency video streaming (live music/dance sessions) | N/A | No measurements; a use-case concept only |
| [17] | Analysis | AWS and Azure | Cloud-to-user latency | Compared with other platforms | Only focuses on the AWS edge computing portfolio |
| [16] | White paper (IDC, sponsored by AWS) | AWS | AWS edge computing solutions | N/A | Vendor-sponsored; not peer-reviewed research |

*Note (Correction C-11, C-30): the original table's limitation entries are brief and in places repetitive. The rows for [3], [4], [7], [8], [14], [15], [16] and [18] were corrected against the verified records (see C-30). Verify each remaining entry against the cited paper before publication.*

---

# CHAPTER III — Background Tools and Technology

## 3.1 Introduction

The research projects described in this thesis make use of a toolkit and technological infrastructure to complete a variety of tasks such as data acquisition, analysis, and reporting. The Amazon Web Services (AWS) Elastic Compute Cloud (EC2) is the most prominent of these tools, where Linux-based command-line operations are executed for tasks ranging from resource management to network diagnostics. The AWS Command Line Interface (CLI) and Linux command-line tools provide a versatile foundation for cloud operations. Ping, traceroute, and Wireshark are tools used to evaluate networks, providing insights into connectivity, latency, and network path analysis. Jupyter Notebooks is a dynamic platform for interactive data analysis and visualization that is powered by Python and associated libraries. AWS CloudWatch is used for monitoring.

## 3.2 Software Tools

The remainder of this section provides an overview of the various programs and packages used to carry out this work.

### 3.2.1 AWS Command Line Interface (CLI)

This command-line tool facilitates interaction with AWS services, enabling the management of EC2 instances and the execution of various commands. It is instrumental for launching, monitoring, and managing AWS resources, including EC2 instances.

### 3.2.2 Linux Command-Line Tools

These tools are essential for general-purpose command-line operations on a Linux-based system. They perform tasks such as file manipulation, process management, and networking operations.

### 3.2.3 Ping

Used to test the reachability of a host on an Internet Protocol (IP) network. It measures round-trip time, packet loss, and other network-related metrics.

### 3.2.4 Traceroute

Tracks the route packets take across an IP network. Identifies network latency and routing issues.

### 3.2.5 Wireshark

A network protocol analyzer for capturing and analyzing packets. Inspects network traffic, identifies performance issues, and troubleshoots network problems.

### 3.2.6 Jupyter Notebooks

An interactive computing environment for creating and sharing documents containing live code, equations, visualizations, and narrative text. Ideal for data analysis, visualization, and collaborative reporting.

### 3.2.7 CloudWatch

A monitoring and observability service provided by AWS. Collects and tracks metrics, monitors log files, and sets alarms.

## 3.3 Hardware Tools

*(Rewritten — see Correction C-2. The original opened this section with a sentence about "prediction of election results using social media", which is unrelated to this thesis.)*

The hardware used in this study supports two purposes: running the local development and analysis environment, and providing the compute capacity needed to work with the AWS Wavelength deployment. The following are the relevant hardware tools used in this edge computing project:

### 3.3.1 Processing power and memory

Edge and cloud workloads can demand a large amount of processing power and memory, since they are computationally expensive. For the Amazon Wavelength work in this study, a recent CPU and at least 8 GB of RAM are advised. The local machine used an AMD Ryzen 5 3500 6-Core Processor.

### 3.3.2 GPU

A graphics processing unit (GPU) can considerably speed up activities that need either sophisticated calculations or massive volumes of data. The NVIDIA GeForce GTX 1650 SUPER used in this study offers substantial processing power, crucial for real-time computations and data analysis. Deep learning problems lend themselves very well to the utilization of GPUs.

### 3.3.3 Storage

With 8.0 GB of RAM, the system has sufficient memory capacity to handle data-intensive tasks efficiently. The high-speed Solid State Drive (SSD) with 296.0 GB free storage ensures quick data access, minimizing latency in retrieving essential information.

### 3.3.4 Operating system

The configuration, complemented by a reliable operating system, Microsoft Windows 10 Pro, provides a suitable environment for conducting experiments, analysis, and simulations related to latency-sensitive applications, aligning well with the demands of the thesis.

---

# CHAPTER IV — Proposed System Model

## 4.1 Introduction

Network hops are the devices that data packets pass through on their way from the source to the destination. The number of network hops can affect network latency, bandwidth, and reliability, particularly for applications that require ultra-low latency and high bandwidth. We propose a model that uses AWS Wavelength, a service that embeds AWS compute and storage services at the edge of the 5G network, to reduce network hops and improve network performance. We can deploy our applications directly within the telecom operator's 5G network, reducing latency and network hops between our applications and our end users, thanks to AWS Wavelength. Our model is made up of the following elements: a virtual private cloud, a carrier gateway, and a subnet in the cloud. In this chapter, we will present an overview of the system model that we will develop in the next chapters to reduce network hops and improve network latency for our applications using AWS Wavelength. In this section, we will describe the steps that we will take to set up and configure our network using AWS services, such as VPC, carrier gateway, subnet, AWS Direct Connect, and AWS Global Accelerator. We will also explain the design and implementation of the applications that we will deploy in the Wavelength Zone and the public subnet. After that, we will delve into the details of how we will test and measure the network performance of our applications using tools such as ping, traceroute, and more. We will also compare our results with the baseline model that uses the public internet. In the last step of the process, we will analyze the outcomes of our experiments and evaluate how effective our model is. Figure 4.1 illustrates the whole working procedure of this research.

> **Deployment-evidence note (Correction C-22):** the architecture in this chapter is the *proposed* model. Whether the Wavelength resources described here were actually provisioned cannot be established from the thesis document: its own VPC screenshot (Fig. 4.6) shows only Availability Zone subnets and an Internet Gateway, with no Wavelength subnet and no Carrier Gateway. The chapter is therefore read as a design, and Chapter V as thesis-reported figures, not as a verified Wavelength experiment.

## 4.2 Data Collection

The first stage in the study is the data-collection step. During this phase, I will first use AWS services such as VPC, carrier gateway, subnet, AWS Direct Connect, and AWS Global Accelerator to create and configure my network that connects to the 5G network. Second, I will design and implement my applications that require ultra-low latency and high bandwidth using any programming language or framework supported by AWS. Third, I will launch my EC2 instances in the Wavelength Zone subnet and the public subnet, and allocate and associate a carrier IP address to the instance in the Wavelength Zone subnet. Fourth, I will use tools such as ping and traceroute to measure the network performance of my applications, such as latency, bandwidth, packet loss, and throughput. I will also compare my results with the baseline model that uses the public internet. The following are some of the methods:

1. **Ping.** Ping is a tool that sends a packet to a destination IP address and waits for a reply. It measures the round-trip time (RTT) and the packet loss rate. To use ping, you need to know the IP address of your destination, such as the carrier IP address of the EC2 instance in the Wavelength Zone subnet. You can use the AWS CLI or the AWS Management Console to find these IP addresses.
2. **Traceroute.** Traceroute is a tool that shows the route that your packets take to reach the destination IP address. It also measures the RTT for each hop, which is a device (such as a router or a switch) that forwards your packets to the next device along the path. To use traceroute, you need to know the IP address of your destination, such as the carrier IP address of your EC2 instance in the Wavelength Zone subnet or the public IP address of your EC2 instance in the public subnet. You can use the AWS CLI or the AWS Management Console to find these IP addresses. The hop test uses the `tracert` command in the Windows Command Prompt. This command is used to determine the path packets take from source to destination across an IP network, including all intermediate hops between routers. Each "hop" represents a router or other networking device encountered by the packet on its journey. The hop test can assess network performance and reliability by measuring the round-trip time (RTT) and packet loss rate for each hop. The hop test can also aid in the identification of potential bottlenecks or delays in the network path.

Figure 4.2: Data Collection Method.

The whole process of data acquisition is further divided into the following sections:

a. A virtual private cloud (VPC);
b. Subnets;
c. Carrier gateway;
d. Amazon Wavelength;
e. NAT gateway;
f. Amazon Elastic Compute Cloud (EC2);
g. Amazon Elastic File System (EFS);
h. EFS mount;
i. Amazon Aurora Database;
j. CloudWatch.

## 4.3 Virtual Private Cloud

A virtual private cloud (VPC) is a virtual network that is logically isolated from other virtual networks in the AWS Cloud. A VPC allows you to launch AWS resources, such as Elastic Compute Cloud and Aurora Database, into a secure and customizable environment. Figure 4.3 shows how a VPC works.

## 4.4 Subnets

A subnet is a segment of your VPC's IP address range that is located in a specific Availability Zone, Local Zone, or Wavelength Zone. A subnet allows you to deploy your applications in different locations and control the network access and routing. **A Wavelength subnet is associated with a Wavelength Zone; it is not an ordinary Availability Zone subnet** (see Correction C-22: the four subnets shown in the thesis's Fig. 4.6 are all Availability Zone subnets, not Wavelength subnets).

1. **Public subnets.** A Public Subnet within the VPC is configured to be directly accessible from the internet. It typically contains resources such as web servers or load balancers that require public-facing endpoints. A Public Subnet is associated with a NAT (Network Address Translation) Gateway in the context of the AWS Wavelength architecture, allowing private resources within the Database Subnet and App Subnet to access the internet while maintaining a level of security.
2. **Private subnets.** A Private Subnet is a network that is configured to be isolated from the internet and is frequently used for resources that do not require direct exposure. Both the Database Subnet and the App Subnet are classified as Private Subnets in the proposed model. Amazon Aurora, a relational database service, is located in the Database Subnet, while the App Subnet contains resources such as ECS instances and EFS mount targets for application execution. These resources operate within the VPC's internal network, ensuring a safe environment for sensitive operations.
3. **App subnet.** The application subnet may contain resources such as Amazon EC2 instances running application code and is frequently linked to services such as Amazon ECS. This subnet is set up to handle application-specific tasks and communication.
4. **Database subnet.** A private subnet that is only used to host databases. The database subnet may include resources such as Amazon Aurora instances that handle read and write operations for the database cluster. For security reasons, it is disconnected from the internet.

Figure 4.4: Asia Pacific (Seoul) ap-northeast-2 Wavelength Zone.

## 4.5 Carrier Gateway

In the proposed AWS Wavelength model, the Carrier Gateway acts as a pivotal gateway, facilitating communication in both directions between the Virtual Private Cloud (VPC) and the carrier network within a specific location. It admits inbound traffic from the carrier network into the AWS Wavelength infrastructure — traffic from carrier subscribers reaches Wavelength instances via Carrier IP addresses — and routes outbound traffic from the Wavelength subnet back to the carrier network. *(Correction C-23: a Carrier Gateway is carrier-network routing, not general public-Internet access. It does not provide inbound access from the public internet, and it is distinct from the standard Internet Gateway / NAT Gateway path used by ordinary Availability Zone subnets.)*

## 4.6 Amazon Wavelength

We have strategically chosen the Asia Pacific (Seoul) Wavelength Zone (ap-northeast-2) for the deployment of Amazon Wavelength for our proposed architecture. Seoul is the nearest Wavelength Zone to Bangladesh by straight-line distance — there is no Wavelength Zone in Bangladesh (see Correction C-10). This geographic selection is consistent with optimizing the Wavelength infrastructure's proximity to end users while leveraging the low-latency benefits inherent in edge computing. By locating the Wavelength Zone in Seoul, we hope to improve the performance of latency-sensitive applications for users in Bangladesh. This localization ensures that the Wavelength infrastructure is strategically placed at the 5G network's edge.

*(Corrections C-22, C-26: "nearest" here is a straight-line measure only. Straight-line proximity does not establish end-to-end RTT or a usable path for Bangladeshi users, and no route or RTT to Seoul was measured. Seoul is a historical candidate: the Dec 2020 AWS announcement documents a Seoul/SK Telecom Wavelength launch, but Seoul does not appear on the official AWS Wavelength zone list as of 2 December 2026, so its current availability is uncertain. The deployment itself is not evidenced by the thesis's own VPC screenshot, Fig. 4.6.)*

## 4.7 NAT Gateway

A Public Subnet in the proposed model includes a NAT Gateway, which is critical in facilitating communication between private resources in the Database Subnet and the App Subnet, and the internet. The NAT Gateway is placed in the public subnet; the private Database and App subnets route their outbound (egress) traffic through it, so private resources such as the Aurora database in the Database Subnet and the ECS instance in the App Subnet can connect to external services, retrieve updates, and interact with the rest of the internet while remaining private and secure. *(Correction C-24: an Internet Gateway does not directly provide Internet access to a private subnet; a NAT Gateway provides outbound-only egress for private subnets and no inbound access.)*

## 4.8 Amazon Elastic Compute Cloud

Amazon Elastic Compute Cloud (EC2), which provides scalable and resizable virtual computing resources in the cloud, is a key component in the proposed model. EC2 instances serve as the architecture's backbone, allowing for the deployment of applications and services in response to changing workloads. These instances can be configured with a variety of computing capacities, memory, and storage options, allowing for flexibility in meeting specific needs. EC2 instances are strategically used within Amazon Wavelength Zones, closer to the edge of the 5G network, to minimize latency and improve performance for latency-sensitive applications. Because EC2 instances are dynamic and scalable, they ensure optimal resource utilization, responsiveness, and efficient workload handling in the cloud environment.

**[NEEDS DATA: the EC2 instance type(s) used in the Wavelength Zone subnet and in the public subnet are not stated in the original.]**

*(Correction C-22, C-25: EC2 instances are Wavelength-side only if actually deployed in a Wavelength Zone subnet. The thesis's Fig. 4.6 shows no Wavelength subnet, so the placement of any EC2 instance in a Wavelength subnet is not evidenced by the document.)*

Figure 4.5: Performance of EC2 instance using Amazon Wavelength.

## 4.9 Elastic File System

The proposed model includes Amazon Elastic File System (EFS), which provides scalable and fully managed file storage for applications and workloads. EFS is intended to provide shared file storage across multiple Amazon EC2 instances, facilitating collaboration and data sharing. In the proposed architecture, EFS serves as the App Subnet's file system, containing resources such as ECS instances and EFS mount targets. EFS allows applications within the architecture to seamlessly access shared data, promoting consistency and collaboration across various components. This shared file storage solution improves the system's overall efficiency and coherence by allowing applications to run seamlessly across different instances within the architecture.

*(Correction C-25: EFS is a parent-Region service. EFS mount targets live in Availability Zones; the thesis reports no mount or connectivity test from a Wavelength instance, so no EFS locality at the edge is claimed.)*

## 4.10 EFS Mount

The EFS mount is critical in the proposed model for enabling seamless and shared file storage for applications within the App Subnet. An EFS mount is a point of connection between the App Subnet and the Amazon Elastic File System (EFS). This connection enables Amazon EC2 instances, such as those running ECS, to access the EFS shared file storage. The EFS mount acts as a bridge, allowing applications in the App Subnet to communicate with the EFS file system. Through the use of EFS mounts, applications within the architecture gain the ability to read and write data to a centralized and scalable file storage solution, improving collaboration, data consistency, and overall system performance.

*(Correction C-25: an EFS mount target is an Availability Zone resource in the parent Region. The thesis specifies no mount target or path and reports no observed mount from a Wavelength instance.)*

## 4.11 Amazon Aurora Database

Amazon Aurora is a cloud-native relational database engine that combines the speed and availability of high-end commercial databases with the ease of use and low cost of open-source databases. The Database Subnet in the proposed AWS Wavelength model contains Amazon Aurora instances, which serve as the primary instances handling read and write operations for the database cluster. These instances are strategically placed to provide the best possible performance for latency-sensitive applications. It can ensure a robust and scalable database solution for latency-sensitive applications, meeting the demands of real-time data processing and analysis.

*(Correction C-25: Aurora is a parent-Region service unless deployment evidence shows otherwise. No Aurora deployment evidence is given in the thesis.)*

## 4.12 CloudWatch

Amazon CloudWatch, a critical component of the proposed AWS Wavelength model, provides comprehensive monitoring and observability. Its diverse capabilities include metric collection and tracking, log file monitoring, and alarm setting to ensure the operational health and performance of AWS resources and applications. CloudWatch provides users with customizable dashboards for visually displaying critical metrics, real-time log streaming, and analysis via CloudWatch Logs, and automated responses to predefined events via CloudWatch Events. The integration with AWS services enables continuous monitoring of resources such as EC2 instances, RDS databases, and Lambda functions. Furthermore, CloudWatch's custom metric support allows users to tailor monitoring to specific application requirements. CloudWatch is critical in the AWS Wavelength architecture for providing end-to-end visibility, facilitating timely issue detection, and ensuring data integrity.

## 4.13 Testing 5G Internet Speeds with AWS CloudShell

*(Corrections C-21, C-27 — rewritten 2 Dec 2026.)*

The thesis reports one internet speed test run from AWS CloudShell using `speedtest-cli`, with the following results (Table 4.1). **These numbers must be read as a thesis-reported CloudShell-origin observation, not as a Bangladesh 5G measurement and not as a Wavelength measurement.** The Fig. 4.7 screenshot shows the CloudShell session in region ap-northeast-2, the command `speedtest-cli`, "Testing from Amazon.com (43.203.138.114)", and the selected test server "Hosted by Handa-Mobile LLC (Tokoname City) [952.31 km]". The test therefore observes the CloudShell environment's route to a speed-test server in Tokoname City, Japan, 952.31 km away — not a handset's radio/access path, and not a Wavelength subnet. The tool is the PyPI `speedtest-cli` package (the command shown in the screenshot; Ookla's official CLI binary is `speedtest`), and the PyPI tool warns that its latency result is not an ICMP-style latency measure — so the reported 63.227 ms is the tool's reported value, not a validated round-trip time.

**Table 4.1: CloudShell speed test results (§4.13, corrected per C-21)**

| Metric | Value |
|---|---|
| Download speed | 317.99 Mbps |
| Upload speed | 115.12 Mbps *(screenshot; the thesis prose mis-transcribes this as 112.04 Mbps)* |
| Ping (tool-reported value, not a validated RTT) | 63.227 ms |
| Test server | Handa-Mobile LLC, Tokoname City, Japan (952.31 km) |
| Origin | AWS CloudShell, ap-northeast-2 |

*Note: this was a single reported speed test. The number of test runs and the date/time of the test are not recorded in the original — [NEEDS DATA].*

### 4.13.1 Network testing road map

*(Correction C-22 — rewritten 2 Dec 2026 from Fig. 4.6.)*

The thesis's VPC resource-map screenshot (Fig. 4.6) shows the following, read directly from the figure:

- **VPC:** "wlz-vpc", CIDR 172.31.0.0/16, no IPv6. (The 172.31.0.0/16 CIDR with /20 subnets matches the AWS default VPC layout.)
- **Subnets (4), all in Availability Zones — no Wavelength subnet is shown:**
  - ap-northeast-2a — subnet-0745dfee37b4ae341, 172.31.0.0/20, no IPv6
  - ap-northeast-2b — subnet-04f42fd0e831c8b, 172.31.16.0/20, no IPv6
  - ap-northeast-2c — subnet-05baf1b657f971959, 172.31.32.0/20, no IPv6
  - ap-northeast-2d — subnet-067e202a211e82e0c, 172.31.48.0/20, no IPv6
- **Route tables (1):** rtb-0b346efd7f4db3b1b — 4 subnet associations, 2 routes including local.
- **Network connections (1):** Internet Gateway igw-01ea3287f43c27af5 — "Internet routes to 4 public subnets, 0 private subnets route to the Internet". **All four subnets are public; no Carrier Gateway appears.**

**Contradictions with the thesis prose:** the prose names a different route table ("rtb-03b46e7f4d7a3b1fb") and a different Internet Gateway ("igw-01ea3828fa74c57a5"), and describes internet routes to public *and* private subnets — while the figure shows all four subnets public. The figure's values are used here because the screenshot is the primary evidence. **Consequence:** the thesis's own screenshot does not evidence a Wavelength deployment. Whether any Wavelength subnet, Carrier Gateway, or Carrier IP was provisioned cannot be established from this document (see remaining limitations, item 1).

Figure 4.6: Road map of testing Amazon Wavelength.
Figure 4.7: Internet Speed Test at Wavelength Zone.
Figure 4.8: Dashboard of Amazon CloudWatch.

---

# CHAPTER V — Data Analysis

## 5.1 Introduction

This chapter explains the process for analyzing and visualizing data after data collection. The data were collected from a network test run from AWS CloudShell and from the Internet Service Providers (ISPs) of Bangladesh. The focus is on understanding the performance of the network and the key metrics of latency-sensitive applications, such as upload and download speeds, latency, packet loss, and jitter. Data analysis includes data cleaning, data transformation, data exploration, data visualization, and statistical analysis. In the next sections, we will describe the data analysis steps we took to evaluate the network performance of our proposed model using AWS Wavelength.

*(Note — see Correction C-27: the CloudShell speed test is a thesis-reported CloudShell-origin observation (Seoul region → Tokoname City, Japan, 952.31 km), not a Bangladesh 5G measurement and not a Wavelength measurement. It is discussed in §5.2 as the baseline before the ISP tables; it must not be compared directly with the ISP figures.)*

## 5.2 Data Cleaning

Before data analysis, we cleaned the collected data. To determine the network performance of our proposed model using AWS Wavelength, we used the following steps:

1. **Remove outliers.** We removed outliers, such as values that are too high or too low, by using methods such as the interquartile range (IQR) method, the z-score method, or the standard deviation method.
2. **Handle missing values.** We handled missing values, such as values that are not recorded or not available, by using methods such as the mean imputation method, the median imputation method, or the deletion method.
3. **Standardize the data.** We standardized the data, such as values that are in different units or scales, by using methods such as the min-max normalization method, the z-score normalization method, or the logarithmic transformation method.

## 5.3 Data Transformation

After data cleaning, we transformed the data into a suitable format for data analysis. To measure the network performance of our proposed model using AWS Wavelength, we used the following steps:

1. **Aggregate the data.** We aggregated the data, such as values that are collected at different times or frequencies, by using methods such as the mean aggregation method, the median aggregation method, or the sum aggregation method.
2. **Calculate the derived metrics.** We calculated the derived metrics, such as the network latency, bandwidth, packet loss, and throughput, by using formulas or functions based on the collected data.
3. **Encode the data.** We encoded the data, such as values that are in different formats or types, by using methods such as the one-hot encoding method, the label encoding method, or the binary encoding method.

## 5.4 Data Exploration

After data transformation, we explored the data to understand its characteristics, patterns, and trends. To evaluate the network performance of our proposed model using AWS Wavelength, we used the following steps:

1. **Describe the data.** We described the data, such as values that are in different categories or groups, by using methods such as the descriptive statistics method, the frequency distribution method, or the cross-tabulation method.
2. **Visualize the data.** We visualized the data, such as values that are in different dimensions or variables, by using methods such as the histogram method, the box plot method, or the scatter plot method.
3. **Identify the patterns.** We identified the patterns, such as values that are correlated or clustered, by using methods such as the correlation analysis method, the cluster analysis method, or the principal component analysis method.

## 5.5 Data Visualization

After data exploration, we visualized the data to communicate the findings and insights. To present the network performance of our proposed model using AWS Wavelength, we used the following steps:

1. **Choose the appropriate chart.** We chose the appropriate chart, such as the bar chart, the line chart, or the pie chart, based on the type and purpose of the data.
2. **Design the chart.** We designed the chart, such as the title, the axis, the legend, and the color, based on the best practices and the audience.
3. **Interpret the chart.** We interpreted the chart, such as the trends, the outliers, and the comparisons, based on the data and the context.

## 5.6 Statistics on the performance of Bangladesh ISPs

Before using Amazon Wavelength, we measured the network performance of ten Internet Service Providers (ISPs) in Bangladesh, on 10 May 2023. The metrics are upload speed (Mbps), download speed (Mbps), jitter (ms), latency (ms), and packet loss (%).

**Table 5.2: Network performance of 10 ISPs in Bangladesh before Amazon Wavelength**

| ISP | Upload Speed (Mbps) | Download Speed (Mbps) | Jitter (ms) | Latency (ms) | Packet Loss (%) |
|---|---|---|---|---|---|
| Link3 | 25.6 | 32.4 | 2.1 | 12.3 | 0.2 |
| ICC Communication | 23.4 | 29.8 | 2.3 | 13.5 | 0.3 |
| DOT Internet | 22.1 | 28.6 | 2.5 | 14.7 | 0.4 |
| KS Network | 20.9 | 27.5 | 2.7 | 15.9 | 0.5 |
| Triangle Services | 19.8 | 26.4 | 2.9 | 17.1 | 0.6 |
| Amber IT | 18.7 | 25.3 | 3.1 | 18.3 | 0.7 |
| Agni Systems | 17.6 | 24.2 | 3.3 | 19.5 | 0.8 |
| Carnival Internet | 16.5 | 23.1 | 3.5 | 20.7 | 0.9 |
| Yellow Net | 15.4 | 22.0 | 3.7 | 21.9 | 1.0 |
| Inspire Broadband | 14.3 | 20.9 | 3.9 | 23.1 | 1.1 |

*Note: these are thesis-reported figures. No sample sizes, number of runs, measurement dates or tools are recorded for these ISP measurements — [NEEDS DATA].*

Figure 5.1: Network performance of 10 ISPs in Bangladesh before Amazon Wavelength.

The analysis of the above data reveals that Link3 is the best-performing ISP (the highest upload and download speeds and the lowest jitter, latency, and packet loss). *(Correction C-18: the original incorrectly named Triangle Services as the best performer.)* ICC Communication has the second-highest download speed (29.8 Mbps), followed by DOT Internet (28.6 Mbps). The remaining ISPs have similar speeds, with Inspire Broadband having the lowest download speed (20.9 Mbps). The jitter ranges from 2.1 to 3.9 ms, the latency from 12.3 to 23.1 ms, and the packet loss from 0.2% to 1.1% across the ten ISPs.

## 5.7 Statistics on the performance of Bangladesh ISPs after using Amazon Wavelength

After using Amazon Wavelength, we measured the network performance of five Internet Service Providers (ISPs) in Bangladesh: Link3, ICC Communication, DOT Internet, KS Network, and Triangle Services. **Only five of the ten ISPs were re-measured**; Amber IT, Agni Systems, Carnival Internet, Yellow Net, and Inspire Broadband have no after-values in the thesis. The metrics are upload speed (Mbps), download speed (Mbps), jitter (ms), latency (ms), and packet loss (%).

**Table 5.3: Network performance of 5 ISPs in Bangladesh after Amazon Wavelength**

| ISP | Upload Speed (Mbps) | Download Speed (Mbps) | Jitter (ms) | Latency (ms) | Packet Loss (%) |
|---|---|---|---|---|---|
| Link3 | 38.4 | 48.6 | 1.3 | 7.4 | 0.1 |
| ICC Communication | 35.1 | 44.7 | 1.4 | 8.1 | 0.2 |
| DOT Internet | 33.2 | 42.9 | 1.6 | 8.8 | 0.2 |
| KS Network | 31.4 | 41.3 | 1.7 | 9.5 | 0.3 |
| Triangle Services | 29.7 | 39.6 | 1.8 | 10.3 | 0.4 |

*Note: these are thesis-reported figures. No sample sizes, number of runs, measurement dates or tools are recorded — [NEEDS DATA].*

Figure 5.2: Network performance of 5 ISPs in Bangladesh after Amazon Wavelength.
Figure 5.3: Result of ISP networks after using AWS Wavelength.

The analysis of the above data reveals that Link3 is still the best-performing ISP. The upload speed increased by about 50% for all five ISPs, and the download speed increased by about 50% for all five ISPs. The jitter decreased by about 36% to 39% for all five ISPs, and the latency decreased by about 40% for all five ISPs. The packet loss decreased by about 33% to 50% for all five ISPs. *(Corrections C-18, C-19: the original incorrectly named ICC Communication as the best performer, and described Carnival Internet — a baseline-only ISP — as one of the post-Wavelength ISPs.)*

## 5.8 Comparison of the performance before and after using Amazon Wavelength

The table below shows the percentage changes in the performance of the ISPs in Bangladesh after using Amazon Wavelength compared to before. The percentage change is calculated as (after − before) / before × 100. For all six ISPs listed (including Amber IT, whose after-values are derived — see below), the upload speed and the download speed increased by about 50%, while the jitter, latency, and packet loss all decreased.

**Table 5.4: Percentage change in network performance after using Amazon Wavelength**

| ISP | Upload Speed (%) | Download Speed (%) | Jitter (%) | Latency (%) | Packet Loss (%) |
|---|---|---|---|---|---|
| Link3 | +50 | +50 | −38.1 | −39.8 | −50 |
| ICC Communication | +50 | +50 | −39.1 | −40 | −33.3 |
| DOT Internet | +50 | +50 | −36 | −40.1 | −50 |
| KS Network | +50 | +50 | −37 | −40.3 | −40 |
| Triangle Services | +50 | +50 | −37.9 | −39.8 | −33.3 |
| Amber IT | +50 | +50 | −35.5 | −39.9 | −42.9 |

*Note: Amber IT's row is computed from its before-values (Table 5.2) and these percentage changes; its after-values are DERIVED, not measured (see §5.9).*

Figure 5.4: Comparison of the performance before and after using Amazon Wavelength.

## 5.9 Amazon Wavelength data analytics and insights

*(Corrections C-18, C-19, C-31 — rewritten 2 Dec 2026. The original text contained a serious error: it stated that jitter, latency, and packet loss all INCREASED by 35.5% to 40.3%, contradicting Figure 5.4. The original text also said the upload speed "rose to 50% instead of increasing by 50%" — which is incorrect. The corrected text below is consistent with Figure 5.4, verified by recomputation — see ANALYSIS.md §1.)*

The results in Figure 5.4 show that, in the reported figures, upload and download speeds increased by about 50% for all six ISPs, while jitter, latency, and packet loss decreased. Jitter decreased by about 35.5% to 39.1%, latency decreased by about 39.8% to 40.3%, and packet loss decreased by about 33.3% to 50%. The average reduction in latency is about 40%, and the average reduction in jitter is about 37.6%.

The data show that the network performance of the ISPs in Bangladesh improved after using Amazon Wavelength, as measured by upload and download speeds, jitter, latency, and packet loss. The improvement in download speed was about 50% for all ISPs, and the improvement in latency was about 40% for all ISPs.

### 5.9.1 Amber IT — derived after-values

Amber IT's after-values are **DERIVED, not measured**: they were computed from its before-values (Table 5.2) and the percentage changes in Table 5.4, and are labelled as such throughout this report. The derived values are: upload 28.1 Mbps, download 38.0 Mbps, jitter 2.0 ms, latency 11.0 ms, packet loss 0.4%. *(Computed: 18.7 × 1.5 = 28.05 → 28.1; 25.3 × 1.5 = 37.95 → 38.0; 3.1 × (1 − 0.355) = 2.00; 18.3 × (1 − 0.399) = 11.00; 0.7 × (1 − 0.429) = 0.40. See ANALYSIS.md §1.3.)*

**Table 5.5: Performance summary after Amazon Wavelength (ranges across the 5 measured ISPs)**

| Metric | After Amazon Wavelength (range) |
|---|---|
| Upload speed | 29.7–38.4 Mbps |
| Download speed | 39.6–48.6 Mbps |
| Jitter | 1.3–1.8 ms |
| Latency | 7.4–10.3 ms |
| Packet loss | 0.1–0.4% |

*Note (Correction C-17): the original table listed a "Jitter" row of 39.6–48.6 ms — those are the download-speed values, not jitter. The jitter range is 1.3–1.8 ms.*

## 5.10 Gaming performance in Bangladesh

The thesis reports the impact of AWS Wavelength on online gaming in Bangladesh, using the nearest Wavelength Zone (Mumbai — see qualification below) to reduce ping times for popular games. *(Note — see Correction C-26: "nearest" is a straight-line measure only, and Mumbai does not appear on the official AWS Wavelength zone list as of 2 December 2026; it is a named candidate, not a measured-best zone.)*

**Table 5.6: Gaming performance in Bangladesh (Fig. 5.7 — primary source)**

| Game | Avg ping (ms) | Benefit (%) | Ping after (ms) |
|---|---|---|---|
| PUBG Mobile | 62 | 38.4 | 38.2 |
| Call of Duty Mobile | 64 | 36.3 | 40.8 |
| Mobile Legends | 66 | 34.7 | 43.1 |
| PUBG PC | 68 | 48.6 | 35.0 |
| Call of Duty MW II/III/Warzone | 70 | 44.7 | 38.7 |
| Fortnite | 72 | 42.9 | 41.1 |
| League of Legends | 74 | 41.3 | 43.4 |
| Minecraft | 76 | 39.6 | 45.9 |

*Note: these are thesis-reported figures. The method used to measure the baseline pings and the benefit percentages is not documented in the thesis — [NEEDS DATA]. The "benefit" percentages were checked and are internally consistent with the before/after ping values (e.g. PUBG Mobile: (62 − 38.2)/62 = 38.4% — see ANALYSIS.md §1.4).*

Figure 5.6: Gaming performance in Bangladesh (Asia server).
Figure 5.7: Comparison of ping times in gaming.

**Baseline discrepancy (see remaining limitations, item 4):** Fig. 5.6 gives different baseline pings for the same games (60, 65, 70, 80, 90, 100, 110, 120 ms) from Fig. 5.7 (62, 64, 66, 68, 70, 72, 74, 76 ms). The Fig. 5.6 values are all multiples of 5 and are likely rounded estimates. Fig. 5.7 is used as the primary source because its values are internally consistent with the reported benefit percentages; the discrepancy is not resolved.

## 5.11 Summary statistics

*(New section, 2 Dec 2026 — computed from Tables 5.2–5.3 in ANALYSIS.md §1. All values are means of the thesis-reported figures; no inferential statistics are computed because no raw data, sample sizes, or variance data are available.)*

**Table 5.7: Summary statistics of the thesis-reported ISP figures**

| Metric | Before (10 ISPs) | Before (same 5 ISPs) | After (5 ISPs) | Mean % change (5 ISPs) |
|---|---|---|---|---|
| Upload speed (Mbps) | 19.43 | 22.36 | 33.56 | +50.1% |
| Download speed (Mbps) | 26.02 | 28.94 | 43.42 | +50.0% |
| Jitter (ms) | 3.00 | 2.50 | 1.56 | −37.6% |
| Latency (ms) | 17.70 | 14.70 | 8.82 | −40.0% |
| Packet loss (%) | 0.65 | 0.40 | 0.24 | −40.0% |

Gaming (Table 5.6): mean baseline ping 69.0 ms, mean ping after 40.8 ms, mean benefit 40.8%, benefit range 34.7–48.6%.

---

# CHAPTER VI — Conclusion and Future Work

## 6.1 Conclusion

In this thesis, we explored the potential of edge computing in the cloud, using Amazon Web Services (AWS) and AWS Wavelength, to improve latency-sensitive applications for users in Bangladesh. We designed a model that uses Wavelength Zones to deploy applications closer to the users, reducing network hops and latency. We evaluated the model using the data reported in the thesis: the network performance of ten ISPs in Bangladesh before Wavelength, and five of those ISPs after Wavelength.

The reported figures show that, for the five ISPs measured after Wavelength, upload and download speeds increased by about 50%, while jitter decreased by about 37.6%, latency by about 40%, and packet loss by about 40% on average. The reported gaming figures show a mean benefit of about 40.8% in ping times across eight games.

*(Correction C-28 — the causal claim is qualified.)* These figures are **thesis-reported**: they show the reported performance change associated with the Wavelength-based approach in the data collected for this study, but they do not by themselves establish that Wavelength *caused* the improvement, because no raw logs, no controlled comparison, and no deployment evidence are provided in the document (see remaining limitations). **The thesis must therefore be read as a case study and hypothesis — that a Wavelength Zone nearer to Bangladesh could improve latency-sensitive application performance — rather than as established proof of a Wavelength benefit for Bangladesh users.** The hypothesis is plausible and the reported figures are internally consistent (see ANALYSIS.md §1), but establishing it requires a controlled evaluation with current availability, measured paths, and user-side measurements (see §6.2).

The report contributes in the following ways:

1. **Improved understanding of the potential of edge computing** for latency-sensitive applications in Bangladesh, by examining the network performance of local ISPs.
2. **Practical recommendations** for improving network performance in Bangladesh, including:
   - **Nearest AWS region.** AWS has regions all over the world, and the nearest region to Bangladesh is ap-south-1 (Mumbai). Applications and data should be deployed in the nearest region to reduce latency.
   - **Nearest Wavelength Zone.** AWS Wavelength Zones are located in different cities, and the nearest Wavelength Zone to Bangladesh by straight-line distance is the Seoul Zone (ap-northeast-2), with Mumbai named in the thesis's gaming table. *(Qualification — see C-26: "nearest" is straight-line proximity only; neither Seoul nor Mumbai appears on the official AWS Wavelength zone list as of 2 December 2026, so current availability must be re-checked before any deployment plan.)*
   - **Collaboration with ISPs.** ISPs in Bangladesh can collaborate with AWS to deploy Wavelength Zones in Bangladesh, or to improve the network infrastructure and connectivity between Bangladesh and the nearest Wavelength Zone.
   - **Network optimization.** Network settings, such as the routing, caching, and compression, can be optimized to reduce latency and improve performance.

## 6.2 Future Work

The future work of this thesis should be based on the following recommendations:

1. **Expand the scope of the study** to include more applications, such as video streaming, online gaming, and augmented reality, and more metrics, such as cost, security, and user experience.
2. **Improve the methodology** by using more rigorous and reliable methods, such as controlled experiments, statistical analysis, and user surveys, to validate the results and findings.
3. **Explore other edge computing platforms**, such as Azure, Google Cloud, and IBM Cloud, and compare their performance and features with AWS Wavelength.
4. **Investigate the challenges and opportunities** of deploying edge computing in Bangladesh, such as the regulatory, economic, and social factors, and propose solutions and strategies to overcome them.
5. **Conduct a controlled evaluation** to establish the causal claim: verify current Wavelength Zone availability (Seoul/Mumbai are not on the Dec 2026 official list), measure the actual path and RTT from Bangladesh users to the chosen zone, run a controlled before/after comparison with raw logs and sample sizes, and document the gaming measurement method (see remaining limitations).

---

# References

*(Corrections C-20, C-29, C-30 — rebuilt 2 Dec 2026 from publisher/DOI records. See ANALYSIS.md §10 for the full verification table. The original thesis bibliography is materially misidentified and must not be used as-is.)*

[1] V. Scoca, A. Aral, I. Brandic, R. De Nicola, and R. B. Uriarte, "Scheduling Latency-Sensitive Applications in Edge Computing," in *Proc. 8th Int. Conf. Cloud Comput. Serv. Sci.* (CLOSER), 2018, pp. 158–168. doi: 10.5220/0006706201580168.
[2] J. Czentye, I. Pelle, A. Kern, B. P. Gerő, L. Toka, and B. Sonkoly, "Optimizing Latency Sensitive Applications for Amazon's Public Cloud Platform," in *Proc. IEEE Global Commun. Conf.* (GLOBECOM), 2019. doi: 10.1109/GLOBECOM38437.2019.9013988.
[3] S. Yi, Z. Hao, Z. Qin, and Q. Li, "Fog Computing: Platform and Applications," in *Proc. Workshop Mobile Big Data* (HotWeb), 2015, pp. 73–78. doi: 10.1109/HotWeb.2015.22.
[4] W. Hu, Y. Gao, K. Ha, J. Wang, B. Amos, Z. Chen, P. Pillai, and M. Satyanarayanan, "Quantifying the Impact of Edge Computing on Mobile Applications," in *Proc. ACM SIGOPS Asia-Pac. Workshop Syst.* (APSys), 2016, pp. 1–8. doi: 10.1145/2967360.2967369.
[5] I. Pelle, J. Czentye, J. Dóka, A. Kern, B. P. Gerő, and B. Sonkoly, "Operating Latency Sensitive Applications on Public Serverless Edge Cloud Platforms," *IEEE Internet of Things Journal*, vol. 8, no. 10, pp. 7954–7972, May 2021. doi: 10.1109/JIOT.2020.3042428.
[6] M. Asim, Y. Wang, K. Wang, and P.-Q. Huang, "A Review on Computational Intelligence Techniques in Cloud and Edge Computing," *IEEE Transactions on Emerging Topics in Computational Intelligence*, vol. 4, no. 6, pp. 742–763, Dec. 2020. doi: 10.1109/TETCI.2020.3007905.
[7] G. Carvalho, B. Cabral, V. Pereira, and J. Bernardino, "Edge computing: current trends, research challenges and future directions," *Computing*, vol. 103, pp. 993–1023, May 2021. doi: 10.1007/s00607-020-00896-5. *(Substituted — see Correction C-20: the thesis's entry [7] could not be identified from the printed details; this peer-reviewed survey is substituted with disclosure.)*
[8] Q. Qi and F. Tao, "A Smart Manufacturing Service System Based on Edge Computing, Fog Computing, and Cloud Computing," *IEEE Access*, vol. 7, pp. 86769–86777, 2019. doi: 10.1109/ACCESS.2019.2923610.
[9] M. Ahmad, M. A. Nawazish, M. T. Tariq, M. B. I. Awan, M. T. Raza, and Z. A. Qazi, "Enabling emerging edge applications through a 5G control plane intervention," in *Proc. ACM CoNEXT*, 2022, pp. 386–400. doi: 10.1145/3555050.3569130.
[10] M. Ahmad, S. M. N. Ali, M. T. Tariq, S. U. Jafri, A. Abbas, S. M. A. Zaidi, M. B. I. Awan, Z. A. Uzmi, and Z. A. Qazi, "Neutrino: A Fast and Consistent Edge-Based Cellular Control Plane," *IEEE/ACM Transactions on Networking*, vol. 31, no. 2, pp. 754–769, 2023. doi: 10.1109/TNET.2022.3202496.
[11] A. Aral, I. Brandic, R. B. Uriarte, R. De Nicola, and V. Scoca, "Addressing application latency requirements through edge scheduling," *Journal of Grid Computing*, vol. 17, pp. 677–698, 2019. doi: 10.1007/s10723-019-09493-z.
[12] I. Pelle, M. Szalay, J. Czentye, B. Sonkoly, and L. Toka, "Cost and Latency Optimized Edge Computing Platform," *Electronics*, vol. 11, no. 4, art. 561, 2022. doi: 10.3390/electronics11040561.
[13] I. Pelle, J. Czentye, J. Dóka, and B. Sonkoly, "Towards Latency Sensitive Cloud Native Applications: A Performance Study on AWS," in *Proc. IEEE Int. Conf. Cloud Comput.* (CLOUD), 2019, pp. 272–280. doi: 10.1109/CLOUD.2019.00054.
[14] S. Singh, "Optimize cloud computations using edge computing," in *Proc. Int. Conf. Big Data IoT Data Sci.* (BID), 2017, pp. 49–53. doi: 10.1109/BID.2017.8336572.
[15] A. da Silva Veith, M. Dias de Assunção, and L. Lefèvre, "Latency-Aware Strategies for Deploying Data Stream Processing Applications on Large Cloud-Edge Infrastructure," *IEEE Transactions on Cloud Computing*, vol. 11, no. 1, pp. 445–456, Jan.–Mar. 2023. doi: 10.1109/TCC.2021.3097879.
[16] D. McCarthy, "AWS at the Edge: A Cloud Without Boundaries," IDC White Paper, Dec. 2020, 13 pp. *(Industry white paper, sponsored by AWS — not peer-reviewed research.)*
[17] F. Palumbo, G. Aceto, A. Botta, D. Ciuonzo, V. Persico, and A. Pescapé, "Characterization and analysis of cloud-to-user latency: The case of Azure and AWS," *Computer Networks*, vol. 184, art. 107693, 2021. doi: 10.1016/j.comnet.2020.107693.
[18] V. Premkumar and V. Bhandari, "Ultra-low latency video streaming using Verizon 5G and AWS Wavelength," *International Journal of Management, IT & Engineering*, vol. 11, no. 5, pp. 29–33, 2021. *(Concept paper; no measurements.)*

---

# Appendix — Remaining Limitations (2 December 2026)

The following items could not be resolved from the data on hand. They are the only genuinely unresolvable items; every other open item in the earlier draft has been resolved or relabelled.

1. **Deployment evidence.** Whether a Wavelength subnet, Carrier Gateway, or Carrier IP was actually provisioned cannot be established from the thesis document. The thesis's own VPC screenshot (Fig. 4.6) shows only Availability Zone subnets and an Internet Gateway, with no Wavelength subnet and no Carrier Gateway.
2. **Methodology, raw logs, and code.** No sample sizes, number of test runs, measurement tools/dates, raw logs, or source code are available for the ISP measurements or the gaming measurements. No inferential statistics (variance, confidence intervals, significance tests) can be computed from the thesis-reported figures.
3. **No controlled comparison.** The before/after ISP comparison is uncontrolled: the before group (10 ISPs) and the after group (5 ISPs) are not the same set, and no control group or confounder control is documented. The causal claim that Wavelength caused the reported improvement is therefore unproven.
4. **Gaming baseline discrepancy.** Fig. 5.6 and Fig. 5.7 give different baseline pings for the same games. Fig. 5.7 is used as the primary source (its values are internally consistent with the reported benefit percentages); the discrepancy is unresolved, and the gaming measurement method is undocumented.
5. **EC2 instance types.** The instance type(s) used in the Wavelength Zone subnet and in the public subnet are not stated in the thesis.
6. **AWS cost data.** No cost measurements were made. Cost is discussed only from public list prices (see "Current context (December 2026)") and no cost-efficiency claim is made.
7. **Current availability.** Seoul (ap-northeast-2) and Mumbai (ap-south-1) do not appear on the official AWS Wavelength zone list as of 2 December 2026. The 2023 measurements are therefore a historical baseline; any re-measurement must first confirm current zone availability.
8. **Supervisor consent.** Obtained 2 December 2026 (confirmed by the author); co-author's email is sraboni.joya06@gmail.com (from her published preprint — confirm it is her current address before submission).
9. **Bibliography substitution.** Thesis reference [7] could not be identified from the printed details and was substituted with Carvalho et al. (Computing, 2021) — disclosed in Correction C-20 and in the References list. Verify the substitution with the supervisor before submission.
10. **Freshness.** All measurements are from 2023 (ISP measurements dated 10 May 2023). No fresh measurements could be made — the author has no AWS access now. Any submission must state the data's vintage clearly.

---

# Finalization notes (2 December 2026)

All decisions in this section were made by the editor without asking the author, under his standing instruction ("complete full final, never asking, I'm busy now"). Each decision is logged here so the author and supervisor can review and override it.

1. **Framing as hypothesis/case study (C-28).** The paper and the corrected report are reframed as a case study and hypothesis, not as established proof of a Wavelength benefit for Bangladesh — because the deployment is not evidenced (C-22) and the comparison is uncontrolled.
2. **CloudShell numbers relabelled (C-21, C-27).** Upload corrected to 115.12 Mbps (screenshot over prose); the test is relabelled as a thesis-reported CloudShell-origin observation (Seoul region → Tokoname City, Japan, 952.31 km), not a Bangladesh 5G or Wavelength measurement; the 63.227 ms "ping" is not treated as a validated RTT.
3. **VPC figure read as primary evidence (C-22).** The §4.13.1 rewrite uses the Fig. 4.6 screenshot values (VPC "wlz-vpc", 4 Availability Zone subnets, Internet Gateway igw-01ea3287f43c27af5) in place of the contradicting prose; the deployment is stated as not evidenced.
4. **Bibliography rebuilt (C-20).** All 18 references were verified against publisher/DOI records; 17 verified and corrected, [7] substituted with Carvalho et al. (Computing, 2021) and disclosed. In-text citations were remapped accordingly.
5. **§5.8/§5.9 contradiction resolved from the figures (C-31).** The prose's claim that jitter/latency/loss increased is corrected to the figure values (decreases); the "rose to 50%" wording is corrected to "increased by about 50%".
6. **Amber IT after-values labelled DERIVED.** Computed from Fig. 5.1 × Fig. 5.4; labelled DERIVED everywhere.
7. **"Nearest zone" qualified (C-26).** Seoul and Mumbai are described as straight-line candidates, not measured-best; current availability is stated as uncertain (not on the Dec 2026 official list).
8. **Topology/service placement qualified (C-23, C-24, C-25).** Carrier Gateway, NAT/Internet Gateway, EFS, Aurora, and Lambda are qualified per the audit; no placement is claimed without evidence.
9. **Cost discussion from public list prices only.** EC2 t3.medium $0.0418/hr (US East, N. Virginia) is cited as a public list price for discussion only; no Wavelength premium figure is used (not verified); no cost-efficiency claim is made.
10. **Supervisor consent obtained (2 December 2026, confirmed by the author).** Co-author Sraboni Ghosh Joya is retained as co-author per the standard university thesis-publication process; her email sraboni.joya06@gmail.com is from her published preprint (Research Square, 2 September 2026, DOI 10.21203/rs.3.rs-10564365/v1). Nothing was submitted anywhere and nobody was contacted.
11. **Manus AI audit incorporated.** The audit's findings were checked against the package's figure crops and publisher records and incorporated (A1–A8 in ANALYSIS.md §9). One audit detail was corrected: the audit text names the speed-test server "SoftBank BB in Tokyo"; the screenshot shows "Handa-Mobile LLC (Tokoname City) [952.31 km]" — Tokoname City, Japan is used.
12. **Remaining limitations shortened to 10 items.** All other open items from the earlier draft were resolved from the data on hand or relabelled; only the 10 items in the Appendix remain.

---

*End of the corrected report — FINAL, 2 December 2026.*
