# Awesome InfoSec Jobs, Live Feeds & 2027 Salary / Cert ROI Benchmarks

Curated directory of live cybersecurity job feeds (RSS 2.0, JSON Feed 1.1, OPML 2.0, XML, REST API, and MCP), interactive salary and certification ROI calculators, and primary-source 2027 compensation benchmarks measured directly from **7,457 open security postings** across **2,170 employers** (snapshot: **2026-12-26**).

Maintained by [CyberJobs.cc](https://cyberjobs.cc/?utm_source=github-awesome-infosec-jobs) and licensed under **CC BY 4.0**. Every salary and certification figure comes straight from employer applicant tracking systems (read every 3 hours), never self-reported surveys.

---

## Live Cybersecurity Job Feeds (RSS 2.0, JSON Feed 1.1 & OPML 2.0)

[Compare remote security work by hours, pay and location](https://github.com/founden-bot/Cybersecurity-Jobs-US-Europe/blob/main/subscriptions/remote-security-work.md). See which roles fit around a shift schedule, which require full-time availability and how to follow openings with an application link.

[Follow new openings by country and specialty](https://github.com/founden-bot/Cybersecurity-Jobs-US-Europe/tree/main/subscriptions) for security engineering, security operations or governance, risk and compliance. Copy an RSS link or import the three feeds together.

Import all specialty feeds at once with [`feeds.opml`](./feeds.opml) (or live from [https://cyberjobs.cc/feeds/opml.xml](https://cyberjobs.cc/feeds/opml.xml?source=github-awesome-infosec-jobs)) into **Feedly, Inoreader, Miniflux, FreshRSS, or NetNewsWire**.

| Feed | RSS 2.0 | JSON Feed 1.1 | Complete XML |
|---|---|---|---|
| All Cybersecurity Jobs | [rss.xml](https://cyberjobs.cc/feeds/rss.xml?source=github-awesome-infosec-jobs) | [jobs.json](https://cyberjobs.cc/feeds/jobs.json?source=github-awesome-infosec-jobs) | [jobs.xml](https://cyberjobs.cc/feeds/jobs.xml?source=github-awesome-infosec-jobs&page=1) |
| Remote Cybersecurity Jobs | [rss.xml?workplace=remote](https://cyberjobs.cc/feeds/rss.xml?workplace=remote&source=github-awesome-infosec-jobs) | [jobs.json?workplace=remote](https://cyberjobs.cc/feeds/jobs.json?workplace=remote&source=github-awesome-infosec-jobs) | [jobs.xml?workplace=remote](https://cyberjobs.cc/feeds/jobs.xml?workplace=remote&source=github-awesome-infosec-jobs&page=1) |
| US Cybersecurity Jobs | [rss.xml?country=us](https://cyberjobs.cc/feeds/rss.xml?country=us&source=github-awesome-infosec-jobs) | [jobs.json?country=us](https://cyberjobs.cc/feeds/jobs.json?country=us&source=github-awesome-infosec-jobs) | [jobs.xml?country=us](https://cyberjobs.cc/feeds/jobs.xml?country=us&source=github-awesome-infosec-jobs&page=1) |
| UK Cybersecurity Jobs | [rss.xml?country=gb](https://cyberjobs.cc/feeds/rss.xml?country=gb&source=github-awesome-infosec-jobs) | [jobs.json?country=gb](https://cyberjobs.cc/feeds/jobs.json?country=gb&source=github-awesome-infosec-jobs) | [jobs.xml?country=gb](https://cyberjobs.cc/feeds/jobs.xml?country=gb&source=github-awesome-infosec-jobs&page=1) |

### Slack, Discord, and CLI Usage

- **Slack:** Install the official RSS app and run:
  `/feed subscribe https://cyberjobs.cc/feeds/rss.xml?specialty=cloud-security&workplace=remote&source=slack`
- **Discord:** Point MonitoRSS (or any RSS bot) at any specialty RSS feed below.
- **CLI (`curl` + `jq`):**
  ```bash
  curl -s "https://cyberjobs.cc/feeds/jobs.json?specialty=security-operations&country=us&source=cli" | jq -r ".items[:10][] | \"\(.title) | \(.url)\""
  ```
- **MCP Server (Claude, Cursor, Windsurf, ChatGPT):** Connect streamable HTTP at `https://cyberjobs.cc/api/mcp` (no API key required; tools for live job search, salaries, certification demand, ROI, and practice questions).

---

## 2027 Cybersecurity Salaries & Feeds by Specialty

Board-wide employer-stated median base salary: **$172,000/yr** (7,457 open roles, 408 avg new roles/week).

| Specialty | Open Roles | Median Base Pay | Typical Band (P25 to P90) | Stated Samples | Live Feeds |
|---|---:|---:|---:|---:|---|
| [Security Operations & Incident Response](https://cyberjobs.cc/roles/security-operations?utm_source=github-awesome-infosec-jobs) | 1,114 | $146,000 | $118,000 to $269,000 | 454 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=security-operations&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=security-operations&source=github-awesome-infosec-jobs) |
| [Security Engineering](https://cyberjobs.cc/roles/security-engineering?utm_source=github-awesome-infosec-jobs) | 1,854 | $178,000 | $144,000 to $306,000 | 987 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=security-engineering&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=security-engineering&source=github-awesome-infosec-jobs) |
| [Cloud Security](https://cyberjobs.cc/roles/cloud-security?utm_source=github-awesome-infosec-jobs) | 281 | $176,000 | $150,000 to $297,000 | 142 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=cloud-security&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=cloud-security&source=github-awesome-infosec-jobs) |
| [Application & Product Security](https://cyberjobs.cc/roles/application-security?utm_source=github-awesome-infosec-jobs) | 743 | $180,000 | $147,000 to $312,000 | 361 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=application-security&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=application-security&source=github-awesome-infosec-jobs) |
| [Identity & Access Management](https://cyberjobs.cc/roles/identity-access?utm_source=github-awesome-infosec-jobs) | 368 | $159,000 | $138,000 to $277,000 | 158 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=identity-access&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=identity-access&source=github-awesome-infosec-jobs) |
| [Penetration Testing & Red Team](https://cyberjobs.cc/roles/offensive-security?utm_source=github-awesome-infosec-jobs) | 397 | $166,000 | $140,000 to $299,000 | 171 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=offensive-security&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=offensive-security&source=github-awesome-infosec-jobs) |
| [Threat Intelligence & Security Research](https://cyberjobs.cc/roles/threat-intelligence?utm_source=github-awesome-infosec-jobs) | 174 | $156,000 | $129,000 to $278,000 | 71 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=threat-intelligence&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=threat-intelligence&source=github-awesome-infosec-jobs) |
| [Governance, Risk & Compliance (GRC)](https://cyberjobs.cc/roles/governance-risk-compliance?utm_source=github-awesome-infosec-jobs) | 949 | $150,000 | $120,000 to $264,000 | 459 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=governance-risk-compliance&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=governance-risk-compliance&source=github-awesome-infosec-jobs) |
| [Security Architecture & Consulting](https://cyberjobs.cc/roles/security-architecture?utm_source=github-awesome-infosec-jobs) | 673 | $192,000 | $154,000 to $307,000 | 219 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=security-architecture&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=security-architecture&source=github-awesome-infosec-jobs) |
| [Security Leadership](https://cyberjobs.cc/roles/security-leadership?utm_source=github-awesome-infosec-jobs) | 904 | $211,000 | $173,000 to $350,000 | 443 | [RSS](https://cyberjobs.cc/feeds/rss.xml?specialty=security-leadership&source=github-awesome-infosec-jobs) / [JSON](https://cyberjobs.cc/feeds/jobs.json?specialty=security-leadership&source=github-awesome-infosec-jobs) |

Interactive calculators & Q1 2027 practitioner tools:
- [Q1 2027 SOC, Cloud Security & Cleared Hiring Benchmark](https://cyberjobs.cc/q1-2027-cybersecurity-hiring-benchmark?utm_source=github-awesome-infosec-jobs)
- [2027 Cybersecurity Salary Calculator](https://cyberjobs.cc/cybersecurity-salary-calculator?utm_source=github-awesome-infosec-jobs)
- [2027 Cybersecurity Certification ROI Calculator](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?utm_source=github-awesome-infosec-jobs)
- [Free Hands-On Security Skills Tests (SOC Triage, Cloud IAM, Code Review, Firewall)](https://cyberjobs.cc/cybersecurity-skills-test?utm_source=github-awesome-infosec-jobs)
- [ISACA 2027 CPE Rule Changes (CISA, CISM, CRISC) & Free Renewal Tracker](https://cyberjobs.cc/cybersecurity-certification-renewal/isaca-2027?utm_source=github-awesome-infosec-jobs)
- [Cybersecurity Certification Renewal Calculator & CPE Log](https://cyberjobs.cc/cybersecurity-certification-renewal?utm_source=github-awesome-infosec-jobs)
- [Hourly Security Evaluation & AI Red-Teaming Roles for Bug Bounty Hunters](https://cyberjobs.cc/bug-bounty-hunters?utm_source=github-awesome-infosec-jobs)
- [Cybersecurity Resume Writer (First Resume Free)](https://cyberjobs.cc/cybersecurity-resume-writer?utm_source=github-awesome-infosec-jobs)
- [Full 2027 Compensation & Certification Dataset (CC BY 4.0)](https://cyberjobs.cc/datasets/2027-cybersecurity-compensation-and-certifications?utm_source=github-awesome-infosec-jobs)

---

## 2027 AI Security & LLM Red-Teaming Compensation

- **Open AI Security & Red-Teaming Roles:** 699 (220 remote, 149 at frontier AI labs)
- **Median Base Salary:** $198,000/yr (typical band $161,000 to $325,000, 351 employer-stated ranges)
- **Hubs:** [AI Security Jobs](https://cyberjobs.cc/ai-security-jobs?utm_source=github-awesome-infosec-jobs) | [AI Red-Teaming Contracts](https://cyberjobs.cc/cybersecurity-jobs-by-industry/ai-red-teaming?utm_source=github-awesome-infosec-jobs) | [Bug Bounty Hunters Hourly Security Roles](https://cyberjobs.cc/bug-bounty-hunters?utm_source=github-awesome-infosec-jobs)

---

## Top Cybersecurity Certifications by Employer Demand (2027)

3,076 of 7,456 open postings (41.3%) explicitly name a security certification (337 reference DoD 8140 / 8570).

| Certification | Open Postings (% Share) | Median Base Pay | Typical Band (P25 to P90) | 2027 Exam Fee |
|---|---:|---:|---:|---:|
| [CISSP](https://cyberjobs.cc/cybersecurity-certifications/cissp?utm_source=github-awesome-infosec-jobs) | 2,029 (27.2%) | $165,000 | $139,000 to $275,000 | $749 |
| [GIAC certifications (GSEC, GCIH, GPEN and others)](https://cyberjobs.cc/cybersecurity-certifications/giac?utm_source=github-awesome-infosec-jobs) | 1,237 (16.6%) | $156,000 | $133,000 to $267,000 | Varies |
| [CISM](https://cyberjobs.cc/cybersecurity-certifications/cism?utm_source=github-awesome-infosec-jobs) | 929 (12.5%) | $166,000 | $140,000 to $290,000 | $575 |
| [CompTIA Security+](https://cyberjobs.cc/cybersecurity-certifications/security-plus?utm_source=github-awesome-infosec-jobs) | 746 (10%) | $140,000 | $115,000 to $244,000 | $404 |
| [OSCP](https://cyberjobs.cc/cybersecurity-certifications/oscp?utm_source=github-awesome-infosec-jobs) | 530 (7.1%) | $171,000 | $141,000 to $294,000 | $1,749 |
| [CCSP](https://cyberjobs.cc/cybersecurity-certifications/ccsp?utm_source=github-awesome-infosec-jobs) | 493 (6.6%) | $169,000 | $145,000 to $268,000 | $599 |
| [CISA (Certified Information Systems Auditor)](https://cyberjobs.cc/cybersecurity-certifications/cisa?utm_source=github-awesome-infosec-jobs) | 458 (6.1%) | $158,000 | $134,000 to $290,000 | $575 |
| [CEH (Certified Ethical Hacker)](https://cyberjobs.cc/cybersecurity-certifications/ceh?utm_source=github-awesome-infosec-jobs) | 327 (4.4%) | $155,000 | $129,000 to $269,000 | Varies |
| [CRISC](https://cyberjobs.cc/cybersecurity-certifications/crisc?utm_source=github-awesome-infosec-jobs) | 302 (4.1%) | $174,000 | $149,000 to $293,000 | $575 |
| [AWS certifications](https://cyberjobs.cc/cybersecurity-certifications/aws-security?utm_source=github-awesome-infosec-jobs) | 297 (4%) | $168,000 | $142,000 to $256,000 | $300 |
| [OffSec advanced certifications (OSEP, OSWE, OSED, OSCE3)](https://cyberjobs.cc/cybersecurity-certifications/offsec-advanced?utm_source=github-awesome-infosec-jobs) | 245 (3.3%) | $169,000 | $140,000 to $294,000 | Varies |
| [CompTIA CySA+](https://cyberjobs.cc/cybersecurity-certifications/cysa?utm_source=github-awesome-infosec-jobs) | 242 (3.2%) | $136,000 | $115,000 to $225,000 | $404 |
| [Microsoft security certifications (SC-200, SC-300, SC-100, SC-500 and the retired AZ-500)](https://cyberjobs.cc/cybersecurity-certifications/azure-security?utm_source=github-awesome-infosec-jobs) | 199 (2.7%) | $140,000 | $120,000 to $220,000 | $165 |
| [Cisco CCNA or CCNP](https://cyberjobs.cc/cybersecurity-certifications/ccna?utm_source=github-awesome-infosec-jobs) | 166 (2.2%) | $156,000 | $134,000 to $251,000 | Varies |

### 2027 Certification ROI & Study Time

| Certification Track | Open Postings | Median Base Pay | Exam Fee | Typical Study Time | Interactive ROI |
|---|---:|---:|---:|---:|---|
| [ISC2 CISSP](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cissp&utm_source=github-awesome-infosec-jobs) | 2,029 | $165,000 | $749 | 130 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cissp&utm_source=github-awesome-infosec-jobs) |
| [OffSec OSCP (PEN-200)](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=oscp&utm_source=github-awesome-infosec-jobs) | 530 | $171,000 | $1,749 | 220 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=oscp&utm_source=github-awesome-infosec-jobs) |
| [ISACA CISM](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cism&utm_source=github-awesome-infosec-jobs) | 929 | $166,000 | $575 | 95 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cism&utm_source=github-awesome-infosec-jobs) |
| [Cloud Security (AWS SCS-C03 / CCSP / SC-200 / CKS)](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cloudsec&utm_source=github-awesome-infosec-jobs) | 1,122 | $176,000 | $300 | 85 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cloudsec&utm_source=github-awesome-infosec-jobs) |
| [AI Red-Teaming & LLM Security](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=ai-red-teaming&utm_source=github-awesome-infosec-jobs) | 699 | $198,000 | $999 | 110 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=ai-red-teaming&utm_source=github-awesome-infosec-jobs) |
| [CompTIA Security+ (SY0-701 / SY0-801)](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=security-plus&utm_source=github-awesome-infosec-jobs) | 746 | $140,000 | $404 | 75 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=security-plus&utm_source=github-awesome-infosec-jobs) |
| [CompTIA CySA+ (CS0-004)](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cysa&utm_source=github-awesome-infosec-jobs) | 242 | $136,000 | $404 | 80 hrs | [Calculate ROI](https://cyberjobs.cc/cybersecurity-certification-roi-calculator?track=cysa&utm_source=github-awesome-infosec-jobs) |

---

## US Cleared Cybersecurity Pay (Secret, Top Secret, TS/SCI)

| Clearance Tier | Open Postings | Median Base Pay | Typical Band (P25 to P90) |
|---|---:|---:|---:|
| [TS/SCI with polygraph](https://cyberjobs.cc/cleared-cybersecurity-jobs/ts-sci-poly?utm_source=github-awesome-infosec-jobs) | 200 | $160,000 | $141,000 to $277,000 |
| [TS/SCI](https://cyberjobs.cc/cleared-cybersecurity-jobs/ts-sci?utm_source=github-awesome-infosec-jobs) | 392 | $153,000 | $126,000 to $262,000 |
| [Top Secret](https://cyberjobs.cc/cleared-cybersecurity-jobs/top-secret?utm_source=github-awesome-infosec-jobs) | 153 | $150,000 | $126,000 to $241,000 |
| [Secret](https://cyberjobs.cc/cleared-cybersecurity-jobs/secret?utm_source=github-awesome-infosec-jobs) | 227 | $141,000 | $122,000 to $225,000 |
| [Public Trust](https://cyberjobs.cc/cleared-cybersecurity-jobs/public-trust?utm_source=github-awesome-infosec-jobs) | 61 | $125,000 | $109,000 to $255,000 |
| [Clearance named, level not stated](https://cyberjobs.cc/cleared-cybersecurity-jobs?utm_source=github-awesome-infosec-jobs) | 311 | $158,000 | $135,000 to $263,000 |

---

## Regional Hubs & Country Feeds

| Market | Open Roles | RSS 2.0 | JSON Feed 1.1 |
|---|---:|---|---|
| [United States](https://cyberjobs.cc/countries/united-states?utm_source=github-awesome-infosec-jobs) | 4,673 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=us&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=us&source=github-awesome-infosec-jobs) |
| [United Kingdom](https://cyberjobs.cc/countries/united-kingdom?utm_source=github-awesome-infosec-jobs) | 749 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=gb&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=gb&source=github-awesome-infosec-jobs) |
| [Canada](https://cyberjobs.cc/countries/canada?utm_source=github-awesome-infosec-jobs) | 476 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=ca&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=ca&source=github-awesome-infosec-jobs) |
| [Germany](https://cyberjobs.cc/countries/germany?utm_source=github-awesome-infosec-jobs) | 293 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=de&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=de&source=github-awesome-infosec-jobs) |
| [France](https://cyberjobs.cc/countries/france?utm_source=github-awesome-infosec-jobs) | 381 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=fr&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=fr&source=github-awesome-infosec-jobs) |
| [Ireland](https://cyberjobs.cc/countries/ireland?utm_source=github-awesome-infosec-jobs) | 261 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=ie&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=ie&source=github-awesome-infosec-jobs) |
| [Netherlands](https://cyberjobs.cc/countries/netherlands?utm_source=github-awesome-infosec-jobs) | 215 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=nl&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=nl&source=github-awesome-infosec-jobs) |
| [Switzerland](https://cyberjobs.cc/countries/switzerland?utm_source=github-awesome-infosec-jobs) | 173 | [RSS](https://cyberjobs.cc/feeds/rss.xml?country=ch&source=github-awesome-infosec-jobs) | [JSON Feed](https://cyberjobs.cc/feeds/jobs.json?country=ch&source=github-awesome-infosec-jobs) |

---

## Open Data & Citation

Live JSON and CSV endpoints (updated every 3 hours, CC BY 4.0):
- `https://cyberjobs.cc/2027-compensation.json` & `https://cyberjobs.cc/2027-compensation.csv`
- `https://cyberjobs.cc/certifications.json` & `https://cyberjobs.cc/certifications.csv`
- `https://cyberjobs.cc/api/v1/jobs` ([OpenAPI spec](https://cyberjobs.cc/openapi.json))
- Local snapshots in [`data/2027-compensation.json`](./data/2027-compensation.json) and [`data/certifications.json`](./data/certifications.json)

Citation:
> CyberJobs.cc. 2027 Cybersecurity Compensation & Certification-Demand Dataset. Measured from live employer ATS postings on 2026-12-26. https://cyberjobs.cc/datasets/2027-cybersecurity-compensation-and-certifications

---

## IT Support & Sysadmin to Cybersecurity (Live Transition Matcher)

Moving from help desk, IT support, systems administration, or network administration into a first security role?

- [IT-to-Security Role Matcher](https://cyberjobs.cc/cybersecurity-jobs-for-it-professionals?utm_source=github&utm_medium=repo&utm_campaign=it-to-security): tick what you already do in IT (Active Directory / Entra ID, Microsoft 365, endpoint patching, ticket triage, firewalls) to see open security postings that accept your experience today and the single missing skill that opens the most more.
- [Twice-daily updated IT-to-Security job tracker (GitLab mirror)](https://gitlab.com/cyberjobs-cc/it-support-to-cybersecurity-jobs) and [GitHub tracker](https://github.com/founden-bot/IT-Support-to-Cybersecurity-Jobs).
