# Reqcon

![daily-scan](https://github.com/pn-le/Reqcon/actions/workflows/scan.yml/badge.svg)

Recon for job reqs. Reqcon snapshots a configured list of job boards daily, diffs against the previous snapshot, and reports postings **added**, **removed**, and **changed**. A scheduled GitHub Actions workflow runs the scan, commits updated state, and rewrites the dashboard below — no machine required. A daily AI internship scan reads [`reports/changes-latest.json`](reports/changes-latest.json) instead of re-fetching boards.

Design principle: **APIs before scraping.** Greenhouse and Workday boards use their JSON endpoints; only boards with no structured endpoint fall back to HTML scraping via [Scrapling](https://github.com/D4Vinci/Scrapling).

## How it runs

`.github/workflows/scan.yml` runs `reqcon scan --update-readme --ci` weekdays at 11:00 UTC (~7 AM ET) and on the manual **Run workflow** button. State (`data/`) and reports (`reports/`) are committed to this repo because Actions runners are ephemeral — each run that finds changes produces exactly one commit; a no-change day produces none. Timestamps are computed in `America/New_York`.

The machine contract for downstream consumers:
`https://raw.githubusercontent.com/pn-le/Reqcon/main/reports/changes-latest.json`

## Local usage

Fully supported anywhere the repo is cloned (state merges cleanly since it's in git):

```bash
python3 -m venv .venv
.venv/bin/pip install -e ".[scrape]"   # [scrape] enables the HTML adapter (MERL, Ubicept)
.venv/bin/reqcon init                  # validate boards.yaml, dry-run every board
.venv/bin/reqcon scan                  # fetch, diff, write reports
.venv/bin/reqcon scan --update-readme  # also refresh the dashboard section below
.venv/bin/reqcon list                  # boards + last fetch state
```

Exit codes: `0` success (even with zero changes), `1` any board errored (suppressed with `--ci`), `2` config error.

## Output

- **`reports/changes-latest.json`** — machine contract, refreshed each run: `run_at`, per-board `added`/`removed`/`changed` posting lists (+ `baseline` on a board's first run), and a `summary`. Errored boards appear as `{"board_id": ..., "status": "error", ...}` and keep their previous snapshot untouched.
- **`reports/reqcon-YYYY-MM-DD.md`** — human digest, written on days with changes. `student-role`-tagged postings (intern/co-op titles) are bolded and listed first. Last 14 days kept.
- **`data/state.json`** — current snapshot per board, including each posting's `first_seen` date (last 7 daily snapshots in `data/history/`).

## Adding a board

One entry in `boards.yaml` — no code changes:

```yaml
  - id: acme                      # unique slug
    name: Acme Corp
    adapter: greenhouse           # greenhouse | workday | html
    board_token: acmecorp         # greenhouse: token from boards-api.greenhouse.io URL
```

Workday boards need `tenant`, `wd_host`, `site` (from the careers URL, e.g. `acme.wd5.myworkdayjobs.com/Acme_Careers` → tenant `acme`, site `Acme_Careers`). HTML boards need `url` + CSS selectors:

```yaml
  - id: example
    adapter: html
    url: https://example.com/careers
    item_selector: ".job-card"        # one element per posting
    title_selector: "h3"              # inside the item (default: a)
    url_selector: "a"                 # inside the item (default: a)
    location_selector: ".loc"         # optional
    stealth: true                     # optional: headless-browser fetch for bot-walled sites
```

Flags: `enabled: false` skips a board everywhere; `enabled_ci: false` skips it only in CI (status `skipped-ci`) — use when a site blocks datacenter IPs; occasional local runs cover it.

Tip: before writing selectors, check whether the site embeds Greenhouse/Workday links — STR looked like an HTML board but is Greenhouse-hosted, so it uses the API adapter.

## Behavior worth knowing

- **First run of a board** records a `baseline`, not hundreds of "new" postings.
- **Fetch errors** never look like removals: the board is marked `error` and its previous snapshot carries forward.
- **Suspicious drops**: a fetch returning 0 postings where the snapshot had >0 is treated as an error once; only a second consecutive zero run marks the postings removed.
- **Politeness**: custom User-Agent, 1 fetch per board per run, ≤2 retries with backoff, sequential fetching. No aggregators (LinkedIn, Indeed, …) — permanently out of scope.

## Troubleshooting

- **Badge/dashboard stale?** GitHub disables scheduled workflows after 60 days without repo activity. Re-enable under the **Actions** tab (daily-scan → Enable workflow). Reqcon's own commits normally count as activity, so this only happens after 60 straight no-change days.
- **An HTML board keeps failing in CI** (datacenter IP blocked): set `enabled_ci: false` on it and run `reqcon scan` locally now and then.
- Cron runs are best-effort — they can start late or occasionally skip; the dashboard just updates on the next run.

## Development

```bash
.venv/bin/pip install -e ".[scrape,dev]"
.venv/bin/pytest              # fixture-based, no network
.venv/bin/pytest -m network   # one live integration test
```

---

<!-- REQCON:START -->
**Last scan:** 2026-12-28 15:17 EST · 8 boards · 87 new · 69 removed

✅ Lila Sciences · ✅ BillionToOne · ✅ Anduril · ✅ Formlabs · ✅ STR · ✅ Draper · ✅ MERL (Mitsubishi Electric Research Labs) · ✅ Ubicept

### New this week

| Company | Role | Location | First seen |
|---|---|---|---|
| 🎓 Draper | [Contracts Closeout Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Contracts-Closeout-Intern--Summer-2027-_JR003269) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Contracts Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Contracts-Intern--Summer-2027-_JR003270) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Cyber Effects Engineering Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Cyber-Effects-Engineering-Intern--Summer-2027-_JR003189) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Electro-Mechanical Instrument Co-op (Spring 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Electro-Mechanical-Instrument-Co-op--Spring-2027-_JR002883-1) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Simulation Engineering Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Simulation-Engineering-Intern--Summer-2027-_JR003181) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Software Engineering Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Software-Engineering-Intern--Summer-2027-_JR003218-1) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Space GNC Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Houston-TX/Space-GNC-Intern--Summer-2027-_JR003127) | Houston, TX | 2026-12-28 |
| 🎓 Draper | [Systems Concepts & Design Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Systems-Concepts---Design-Intern--Summer-2027-_JR003210) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Systems Concepts and Design Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Systems-Concepts-and-Design-Intern--Summer-2027-_JR003219) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [Systems Integration & Test Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/Systems-Integration---Test-Intern--Summer-2027-_JR003156) | Cambridge, MA | 2026-12-28 |
| 🎓 Draper | [UI/UX Design Intern (Summer 2027)](https://draper.wd5.myworkdayjobs.com/en-US/Draper_Careers/job/Cambridge-MA/UI-UX-Design-Intern--Summer-2027-_JR003179-1) | Cambridge, MA | 2026-12-28 |
| 🎓 MERL (Mitsubishi Electric Research Labs) | [MS0375: Internship - Optimal Design of Carbon Capture Processes](https://www.merl.com/employment/internship-openings#MS0375) | — | 2026-12-24 |
| 🎓 MERL (Mitsubishi Electric Research Labs) | [MS0376: Internship - Modeling, Control, and Estimation for Low-Temperature Plasmas](https://www.merl.com/employment/internship-openings#MS0376) | — | 2026-12-24 |
| 🎓 Formlabs | [Talent Brand Intern (Summer 2027) ](https://careers.formlabs.com/job/8488495/apply/?gh_jid=8488495) | Somerville, MA | 2026-12-22 |
| Anduril | [Electrical Engineer, Manufacturing Test](https://boards.greenhouse.io/andurilindustries/jobs/5338823007?gh_jid=5338823007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Hardware Reliability Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5338817007?gh_jid=5338817007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Manager, Manufacturing Test Engineering, Electromagnetic Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5338845007?gh_jid=5338845007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [Manager, RF Manufacturing Test Engineering](https://boards.greenhouse.io/andurilindustries/jobs/5338870007?gh_jid=5338870007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [NPI Quality Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5338515007?gh_jid=5338515007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [RF Manufacturing Test Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5338833007?gh_jid=5338833007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior Electrical Engineer, Manufacturing Test](https://boards.greenhouse.io/andurilindustries/jobs/5338835007?gh_jid=5338835007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior Hardware Reliability Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5338816007?gh_jid=5338816007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior Manager, Hardware Test Engineering](https://boards.greenhouse.io/andurilindustries/jobs/5338866007?gh_jid=5338866007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [Senior Manager, Manufacturing Test Engineering, Electromagnetic Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5338848007?gh_jid=5338848007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [Senior Manager, Production Test, Electromagnetic Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5338858007?gh_jid=5338858007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [Senior Manager, RF Manufacturing Test Engineering](https://boards.greenhouse.io/andurilindustries/jobs/5338867007?gh_jid=5338867007) | Irvine, California, United States | 2026-12-28 |
| Anduril | [Senior Manufacturing Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5338842007?gh_jid=5338842007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior Manufacturing Test Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5338841007?gh_jid=5338841007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior NPI Quality Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5338525007?gh_jid=5338525007) | Fort Collins, Colorado, United States | 2026-12-28 |
| Anduril | [Senior Quality Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5338523007?gh_jid=5338523007) | Fort Collins, Colorado, United States | 2026-12-28 |

…and 187 more — see the [latest digest](reports/reqcon-2026-12-28.md).

<details>
<summary>All tracked postings (3548)</summary>

**Lila Sciences** (88)
- 🎓 [Co-op, Mechatronics Engineer](https://job-boards.greenhouse.io/lilasciences/jobs/4465068009) — Cambridge, MA USA
- 🎓 [Co-Op, Reaction Prediction & Benchmarking](https://job-boards.greenhouse.io/lilasciences/jobs/4465064009) — Cambridge, MA USA; San Francisco, CA USA
- [(Senior) Director, Portfolio Strategy, Life Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4258093009) — Cambridge, MA USA
- [Associate Director / Director, Customer Delivery Management, Life Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4184652009) — Cambridge, MA USA
- [Associate Director / Director, HT Assay Core](https://job-boards.greenhouse.io/lilasciences/jobs/4527763009) — Cambridge, MA USA
- [Associate Director / Director, Strategic Finance](https://job-boards.greenhouse.io/lilasciences/jobs/4353595009) — Cambridge, MA USA
- [Associate Director, Agentic Computational Platform](https://job-boards.greenhouse.io/lilasciences/jobs/4472546009) — Cambridge, MA USA; San Francisco, CA USA
- [Associate Director, Physical Science Product, Domain AI](https://job-boards.greenhouse.io/lilasciences/jobs/4562631009) — Cambridge, MA USA
- [Associate Director/Director, Frontier and AI Product Counsel](https://job-boards.greenhouse.io/lilasciences/jobs/4429017009) — Cambridge, MA USA; San Francisco, CA USA
- [Associate Director/Director, Inference Engineering](https://job-boards.greenhouse.io/lilasciences/jobs/4459902009) — Cambridge, MA USA; San Francisco, CA USA
- [Associate Engineer/Engineer I (1st shift)](https://job-boards.greenhouse.io/lilasciences/jobs/4291695009) — Cambridge, MA USA
- [Automation Engineer I/II, Sustaining Engineering & Lab Operations (2nd shift)](https://job-boards.greenhouse.io/lilasciences/jobs/4414378009) — Cambridge, MA USA
- [Contractor, Robotics Lab Technician](https://job-boards.greenhouse.io/lilasciences/jobs/4412279009) — Cambridge, MA USA
- [Director / Senior Director, AI x Lab Integration](https://job-boards.greenhouse.io/lilasciences/jobs/4465079009) — Cambridge, MA USA; San Francisco, CA USA
- [Director of Product, Life Sciences (Chemistry)](https://job-boards.greenhouse.io/lilasciences/jobs/4048370009) — Cambridge, MA USA
- [Director, Business Systems Data & Integration](https://job-boards.greenhouse.io/lilasciences/jobs/4551680009) — Cambridge, MA USA
- [Director, Chemical Synthesis](https://job-boards.greenhouse.io/lilasciences/jobs/4540516009) — Cambridge, MA USA
- [Director, Enterprise Account Management, Life Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4423498009) — Cambridge, MA USA
- [Director, Enterprise Account Management, Physical Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4423477009) — Cambridge, MA USA
- [Director, Lila Foundries](https://job-boards.greenhouse.io/lilasciences/jobs/4552349009) — Cambridge, MA USA
- [Director, Molecular Biology Core](https://job-boards.greenhouse.io/lilasciences/jobs/4529084009) — Cambridge, MA USA
- [Director/ Senior Director, Lab Platform Engineering](https://job-boards.greenhouse.io/lilasciences/jobs/4458156009) — Cambridge, MA USA
- [Engineer II/ Senior Automation Engineer, Sustaining Engineering & Lab Operations](https://job-boards.greenhouse.io/lilasciences/jobs/4414551009) — Cambridge, MA USA
- [Engineer II/ Senior Engineer, Robotics Platform Evaluation](https://job-boards.greenhouse.io/lilasciences/jobs/4404771009) — Cambridge, MA USA
- [Finance Business Partner, AI & Software](https://job-boards.greenhouse.io/lilasciences/jobs/4359832009) — Cambridge, MA USA
- [Join Our Talent Community](https://job-boards.greenhouse.io/lilasciences/jobs/4070054009) — Cambridge, MA USA; San Francisco, CA USA
- [Lab Operations Manager](https://job-boards.greenhouse.io/lilasciences/jobs/4509101009) — Cambridge, MA USA
- [Machine Learning Research Scientist, Open-Endedness](https://job-boards.greenhouse.io/lilasciences/jobs/4215959009) — San Francisco, CA USA
- [Machine Learning Scientist, BioML](https://job-boards.greenhouse.io/lilasciences/jobs/4395729009) — San Francisco, CA USA
- [Machine Learning Scientist, Protein Design](https://job-boards.greenhouse.io/lilasciences/jobs/4505107009) — San Francisco, CA USA
- [Manager / Senior Manager, AI Safety Data and Evaluation Program](https://job-boards.greenhouse.io/lilasciences/jobs/4423490009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Manager / Senior Manager, Capital Equipment Accounting](https://job-boards.greenhouse.io/lilasciences/jobs/4195640009) — Cambridge, MA USA; San Francisco, CA USA
- [Manager / Senior Manager, Multimedia ](https://job-boards.greenhouse.io/lilasciences/jobs/4157130009) — Cambridge, MA USA
- [Manager / Senior Technical Program Manager](https://job-boards.greenhouse.io/lilasciences/jobs/4455695009) — Cambridge, MA USA
- [Member of Technical Staff, AI Security](https://job-boards.greenhouse.io/lilasciences/jobs/4403714009) — Cambridge, MA USA
- [Microfabrication Scientist I/II](https://job-boards.greenhouse.io/lilasciences/jobs/4400746009) — Cambridge, MA USA
- [ML Research Engineer, Performance Optimization](https://job-boards.greenhouse.io/lilasciences/jobs/4455701009) — Cambridge, MA USA; San Francisco, CA USA
- [ML Research Scientist, Environments & Harnesses](https://job-boards.greenhouse.io/lilasciences/jobs/4462270009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [ML Research Scientist, Scientific Evaluations](https://job-boards.greenhouse.io/lilasciences/jobs/4472554009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [ML Scientist,  Multimodal Scientific Data Extraction & Understanding](https://job-boards.greenhouse.io/lilasciences/jobs/4477297009) — Cambridge, MA USA; San Francisco, CA USA
- [ML Scientist, Retrieval & RAG for Scientific Literature](https://job-boards.greenhouse.io/lilasciences/jobs/4477299009) — Cambridge, MA USA; San Francisco, CA USA
- [Principal Engineer, Software (Enterprise Platform)](https://job-boards.greenhouse.io/lilasciences/jobs/4247103009) — San Francisco, CA USA
- [Principal Machine Learning Engineer, Applied AI ](https://job-boards.greenhouse.io/lilasciences/jobs/4400744009) — Cambridge, MA USA; San Francisco, CA USA
- [Principal Software Engineer, App](https://job-boards.greenhouse.io/lilasciences/jobs/4248036009) — Cambridge, MA USA; San Francisco, CA USA
- [Principal Software Engineer, Applied AI](https://job-boards.greenhouse.io/lilasciences/jobs/4031455009) — Cambridge, MA USA; San Francisco, CA USA
- [Principal Software Engineer, Instrument Simulations](https://job-boards.greenhouse.io/lilasciences/jobs/4186530009) — Cambridge, MA USA
- [Research Engineer, Scientific Data & Workflow Infrastructure](https://job-boards.greenhouse.io/lilasciences/jobs/4286513009) — Cambridge, MA USA; San Francisco, CA USA
- [Research Scientist / Research Engineer, Automated Safety](https://job-boards.greenhouse.io/lilasciences/jobs/4423488009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Research Scientist, Computational Condensed Matter Physics](https://job-boards.greenhouse.io/lilasciences/jobs/4324886009) — Cambridge, MA USA
- [Research Scientist, Soft Matter Simulations](https://job-boards.greenhouse.io/lilasciences/jobs/4465081009) — Cambridge, MA USA; San Francisco, CA USA
- [Scientist I, Characterization](https://job-boards.greenhouse.io/lilasciences/jobs/4557326009) — Cambridge, MA USA
- [Scientist I, Translational Biology](https://job-boards.greenhouse.io/lilasciences/jobs/4548721009) — Cambridge, MA USA
- [Scientist II/Senior Characterization Scientist,  Condensed Matter](https://job-boards.greenhouse.io/lilasciences/jobs/4246305009) — Cambridge, MA USA
- [Scientist II/Senior Scientist, Solid-State Materials](https://job-boards.greenhouse.io/lilasciences/jobs/4271809009) — Cambridge, MA USA
- [Senior / Principal Chemist, AI Safety](https://job-boards.greenhouse.io/lilasciences/jobs/4423500009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Senior / Principal Computational Biologist, AI Safety](https://job-boards.greenhouse.io/lilasciences/jobs/4423494009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Senior / Principal Materials Scientist, AI Safety](https://job-boards.greenhouse.io/lilasciences/jobs/4423496009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Senior Automated Systems Engineer](https://job-boards.greenhouse.io/lilasciences/jobs/4110339009) — Cambridge, MA USA
- [Senior Director, Software Development, Test Automation](https://job-boards.greenhouse.io/lilasciences/jobs/4294875009) — San Francisco, CA USA
- [Senior II/ Staff Software Engineer, Platform Operations](https://job-boards.greenhouse.io/lilasciences/jobs/4212473009) — San Francisco, CA USA
- [Senior II/Staff Mechatronics Engineer](https://job-boards.greenhouse.io/lilasciences/jobs/4337828009) — Cambridge, MA USA
- [Senior Manager, Scientific Discovery Capacity Planning](https://job-boards.greenhouse.io/lilasciences/jobs/4359834009) — Cambridge, MA USA
- [Senior Manager, Scientific System of Record](https://job-boards.greenhouse.io/lilasciences/jobs/4378747009) — Cambridge, MA USA
- [Senior Manger / Manager, EHS](https://job-boards.greenhouse.io/lilasciences/jobs/4412082009) — Cambridge, MA USA
- [Senior Research Associate , Automated Chemistry](https://job-boards.greenhouse.io/lilasciences/jobs/4254693009) — Cambridge, MA USA
- [Senior Research Associate/ Associate Scientist, Vacuum Synthesis](https://job-boards.greenhouse.io/lilasciences/jobs/4535355009) — Cambridge, MA USA
- [Senior Research Data Engineer, Life Science](https://job-boards.greenhouse.io/lilasciences/jobs/4477310009) — San Francisco, CA USA
- [Senior Scientist, Analytical Chemistry](https://job-boards.greenhouse.io/lilasciences/jobs/4192713009) — Cambridge, MA USA
- [Senior Software Engineer, App](https://job-boards.greenhouse.io/lilasciences/jobs/4248042009) — Cambridge, MA USA; San Francisco, CA USA
- [Senior Software Engineer, Data](https://job-boards.greenhouse.io/lilasciences/jobs/4250077009) — Cambridge, MA USA; San Francisco, CA USA
- [Senior Software Engineer, Scientific System of Record](https://job-boards.greenhouse.io/lilasciences/jobs/4248049009) — Cambridge, MA USA; San Francisco, CA USA
- [Senior Systems Engineer II, Automated Chemistry](https://job-boards.greenhouse.io/lilasciences/jobs/4534787009) — Cambridge, MA USA
- [Specialist / Senior Procurement Specialist](https://job-boards.greenhouse.io/lilasciences/jobs/4420037009) — Cambridge, MA USA
- [Sr. Director, Translational Science](https://job-boards.greenhouse.io/lilasciences/jobs/4555606009) — Cambridge, MA USA
- [Sr. Manager, People Strategy](https://job-boards.greenhouse.io/lilasciences/jobs/4548664009) — Cambridge, MA USA
- [Staff / Principal Research Engineer, AI Safety Mitigations](https://job-boards.greenhouse.io/lilasciences/jobs/4423492009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Staff / Principal Security Engineer, AI Safety and Security](https://job-boards.greenhouse.io/lilasciences/jobs/4429015009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Staff Engineer, Data Platform](https://job-boards.greenhouse.io/lilasciences/jobs/4222065009) — Cambridge, MA USA; San Francisco, CA USA
- [Staff Engineer, Enterprise Externalization](https://job-boards.greenhouse.io/lilasciences/jobs/4390579009) — San Francisco, CA USA
- [Staff Forward Deployed Engineer, Life Sciences](https://job-boards.greenhouse.io/lilasciences/jobs/4031282009) — Cambridge, MA USA; San Francisco, CA USA
- [Staff Forward Deployed Engineer, Physical Sciences (Level Flexible)](https://job-boards.greenhouse.io/lilasciences/jobs/4031303009) — Cambridge, MA USA; San Francisco, CA USA
- [Staff Software Engineer, AI Safety](https://job-boards.greenhouse.io/lilasciences/jobs/4423484009) — Cambridge, MA USA; London, UK; San Francisco, CA USA
- [Staff/ Principal Software Engineer, Scientific System of Record](https://job-boards.greenhouse.io/lilasciences/jobs/4193827009) — Cambridge, MA USA; San Francisco, CA USA
- [Staff/Principal Engineer, Search & Retrieval ](https://job-boards.greenhouse.io/lilasciences/jobs/4455692009) — San Francisco, CA USA
- [Supply Chain Demand Planner](https://job-boards.greenhouse.io/lilasciences/jobs/4423502009) — Cambridge, MA USA
- [Technical Program Manager, AI Data](https://job-boards.greenhouse.io/lilasciences/jobs/4259557009) — Cambridge, MA USA; San Francisco, CA USA
- [Technical Recruiter, AI Research](https://job-boards.greenhouse.io/lilasciences/jobs/4423474009) — Cambridge, MA USA; San Francisco, CA USA
- [Vice President, Head of Program Management](https://job-boards.greenhouse.io/lilasciences/jobs/4535359009) — Cambridge, MA USA

**BillionToOne** (74)
- 🎓 [Research Associate Intern](https://job-boards.greenhouse.io/billiontoone/jobs/4747865005) — Menlo Park, CA
- [ Development Associate, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4761093005) — Menlo Park, CA
- [Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4761334005) — Jacksonville South, FL
- [Account Support Representative](https://job-boards.greenhouse.io/billiontoone/jobs/4731424005) — Maryland, Washington, D.C., Eastern Virginia
- [Automation Service Engineer I/II, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4733813005) — Menlo Park, CA
- [Automation Service Engineering Associate I/II, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4736701005) — Menlo Park, CA
- [Bioinformatics Associate, Prenatal](https://job-boards.greenhouse.io/billiontoone/jobs/4757632005) — Menlo Park, CA
- [Client Services Associate I, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4716882005) — Union City, CA
- [Client Services Associate I, Oncology (East Coast)](https://job-boards.greenhouse.io/billiontoone/jobs/4751445005) — New York, NY
- [Clinical Laboratory Associate, Prenatal and Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4743708005) — Menlo Park or Union City, CA
- [Clinical Laboratory Scientist, Oncology (PM Shift) ](https://job-boards.greenhouse.io/billiontoone/jobs/4728398005) — Menlo Park, CA
- [Clinical Laboratory Scientist, Prenatal ](https://job-boards.greenhouse.io/billiontoone/jobs/4755919005) — Union City, CA
- [Clinical Laboratory Scientist, Prenatal (contractor)](https://job-boards.greenhouse.io/billiontoone/jobs/4728402005) — Union City, CA
- [Director of IT](https://job-boards.greenhouse.io/billiontoone/jobs/4746677005) — Menlo Park, CA or Union City, CA
- [Director of Office of the CEO, Founder in Residence ](https://job-boards.greenhouse.io/billiontoone/jobs/4707633005) — Menlo Park, CA
- [General Supervisor, Prenatal](https://job-boards.greenhouse.io/billiontoone/jobs/4755918005) — Union City, CA
- [Medical Director, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4761825005) — Menlo Park, CA
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4481121005) — Remote
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4689413005) — Roanoke, VA 
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4689420005) — Rochester, MN
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707168005) — Fresno, CA
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707185005) — Milwaukee, WI
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707191005) — Omaha, NE
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707205005) — South Seattle, WA
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707206005) — Georgia South
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707207005) — Virginia Beach, VA
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4707209005) — Washington D.C., DC
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4727611005) — Asheville, NC
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4740520005) — Wilmington, NC
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4743194005) — Knoxville, TN
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4751610005) — Albuquerque, NM
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4751628005) — El Paso, TX
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4759319005) — New England South
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4760703005) — Colorado South
- [Oncology Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4761645005) — Gainesville, FL
- [Oncology Medical Science Liaison](https://job-boards.greenhouse.io/billiontoone/jobs/4767057005) — Southern California
- [Oncology Regional Sales Manager, Great Lakes East](https://job-boards.greenhouse.io/billiontoone/jobs/4761026005) — Michigan, Ohio
- [Oncology Regional Sales Manager, Gulf Coast](https://job-boards.greenhouse.io/billiontoone/jobs/4748932005) — Louisiana, Arkansas, Oklahoma, Missouri
- [Oncology Regional Sales Manager, Upper Midwest](https://job-boards.greenhouse.io/billiontoone/jobs/4667498005) — Minnesota, Wisconsin, North Dakota, South Dakota, Iowa, Nebraska, Missouri
- [Patient Billing Associate (Temporary)](https://job-boards.greenhouse.io/billiontoone/jobs/4748601005) — Remote
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4679905005) — Harrisburg, PA
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747898005) — Idaho Falls, ID
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747899005) — Albuquerque, NM
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747902005) — Portland, OR
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747905005) — Salt Lake City, UT
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747908005) — Provo, UT
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4749213005) — Yakima, WA
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4749926005) — South Pittsburgh, PA
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4752788005) — East Bay, CA
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4753771005) — South Kansas City, MO
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4759199005) — Wichita, KS
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4759251005) — Northwest Chicago, IL
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4759255005) — Northeast Houston, TX
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4762902005) — Baton Rouge, LA
- [Prenatal Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4765550005) — Lakeland, FL
- [Prenatal Account Executive ](https://job-boards.greenhouse.io/billiontoone/jobs/4749922005) — Buffalo, NY
- [Prenatal Regional Sales Manager, Denver (CO)](https://job-boards.greenhouse.io/billiontoone/jobs/4749632005) — Denver, CO
- [Prenatal Regional Sales Manager, Great Plains](https://job-boards.greenhouse.io/billiontoone/jobs/4747910005) — Minnesota, Iowa, South Dakota, North Dakota
- [Prenatal Regional Sales Manager, Northern Los Angeles](https://job-boards.greenhouse.io/billiontoone/jobs/4707253005) — Northern California
- [Prenatal Senior Account Executive](https://job-boards.greenhouse.io/billiontoone/jobs/4747894005) — Remote
- [Principal Cybersecurity Engineer](https://job-boards.greenhouse.io/billiontoone/jobs/4762189005) — Menlo Park, CA
- [Reporting Clinical Laboratory Scientist (contractor)](https://job-boards.greenhouse.io/billiontoone/jobs/4747272005) — Union City, CA
- [Research Associate](https://job-boards.greenhouse.io/billiontoone/jobs/4747864005) — Menlo Park, CA
- [Senior Accounting Manager (Team Leader)](https://job-boards.greenhouse.io/billiontoone/jobs/4753500005) — Menlo Park, CA
- [Senior Bioinformatics Engineer, Oncology ](https://job-boards.greenhouse.io/billiontoone/jobs/4765470005) — Menlo Park, CA
- [Senior Bioinformatics Scientist](https://job-boards.greenhouse.io/billiontoone/jobs/4763342005) — Menlo Park, CA
- [Senior IT Desktop Support Technician](https://job-boards.greenhouse.io/billiontoone/jobs/4720084005) — Menlo Park, CA
- [Senior Manager / Associate Director of Client Services](https://job-boards.greenhouse.io/billiontoone/jobs/4753184005) — Union City, CA
- [Senior Manager, Oncology Product Marketing](https://job-boards.greenhouse.io/billiontoone/jobs/4745804005) — Remote
- [Senior Product Manager, Oncology](https://job-boards.greenhouse.io/billiontoone/jobs/4745966005) — Menlo Park, CA
- [Senior Software Engineer](https://job-boards.greenhouse.io/billiontoone/jobs/4764908005) — Menlo Park, CA
- [Senior Stock Plan Administrator ](https://job-boards.greenhouse.io/billiontoone/jobs/4730826005) — Remote
- [Strategic Account Manager](https://job-boards.greenhouse.io/billiontoone/jobs/4766076005) — Denver, CO
- [User Research and Insights Manager](https://job-boards.greenhouse.io/billiontoone/jobs/4766710005) — Menlo Park, CA

**Anduril** (2648)
- 🎓 [2027 Brand Marketing Intern](https://boards.greenhouse.io/andurilindustries/jobs/5261731007?gh_jid=5261731007) — Costa Mesa, California, United States
- 🎓 [2027 Business Operations Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5271672007?gh_jid=5271672007) — Ashville, Ohio, United States; Costa Mesa, California, United States
- 🎓 [2027 Business Operations Intern - Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5271826007?gh_jid=5271826007) — Costa Mesa, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- 🎓 [2027 Business Systems Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5300647007?gh_jid=5300647007) — Costa Mesa, California, United States
- 🎓 [2027 Business Systems Engineer Intern - AES](https://boards.greenhouse.io/andurilindustries/jobs/5275848007?gh_jid=5275848007) — Costa Mesa, California, United States
- 🎓 [2027 Deployment Operations Intern](https://boards.greenhouse.io/andurilindustries/jobs/5296825007?gh_jid=5296825007) — Quincy, Massachusetts, United States
- 🎓 [2027 Division Operations Intern](https://boards.greenhouse.io/andurilindustries/jobs/5312278007?gh_jid=5312278007) — Costa Mesa, California, United States
- 🎓 [2027 Electrical Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5148101007?gh_jid=5148101007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- 🎓 [2027 Engineering Systems Intern](https://boards.greenhouse.io/andurilindustries/jobs/5302147007?gh_jid=5302147007) — Costa Mesa, California, United States
- 🎓 [2027 Field Test Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5268689007?gh_jid=5268689007) — Costa Mesa, California, United States; Quincy, Massachusetts, United States
- 🎓 [2027 Firmware Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5265158007?gh_jid=5265158007) — Costa Mesa, California, United States
- 🎓 [2027 Flight Test Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5257709007?gh_jid=5257709007) — Costa Mesa, California, United States
- 🎓 [2027 Guidance, Navigation, & Control Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5268736007?gh_jid=5268736007) — Costa Mesa, California, United States
- 🎓 [2027 Industrial Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5255593007?gh_jid=5255593007) — Ashville, Ohio, United States; Costa Mesa, California, United States
- 🎓 [2027 Library Science Intern](https://boards.greenhouse.io/andurilindustries/jobs/5278662007?gh_jid=5278662007) — Santa Ana, California, United States
- 🎓 [2027 Low Observables Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5268752007?gh_jid=5268752007) — Costa Mesa, California, United States
- 🎓 [2027 Machine Learning Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5274037007?gh_jid=5274037007) — Santa Ana, California, United States
- 🎓 [2027 Manufacturing Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5153218007?gh_jid=5153218007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Seattle, Washington, United States
- 🎓 [2027 Mechanical Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5153187007?gh_jid=5153187007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- 🎓 [2027 Mission Operations Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5297134007?gh_jid=5297134007) — Honolulu, Hawaii, United States; Washington, District of Columbia, United States
- 🎓 [2027 Operational Support Specialist Intern](https://boards.greenhouse.io/andurilindustries/jobs/5291693007?gh_jid=5291693007) — Quincy, Massachusetts, United States
- 🎓 [2027 Optical Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5313298007?gh_jid=5313298007) — Boulder, Colorado, United States; Waltham, Massachusetts, United States
- 🎓 [2027 Optical Payload Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5291546007?gh_jid=5291546007) — Costa Mesa, California, United States
- 🎓 [2027 Product Designer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5265097007?gh_jid=5265097007) — Costa Mesa, California, United States
- 🎓 [2027 Product Marketing Intern](https://boards.greenhouse.io/andurilindustries/jobs/5261735007?gh_jid=5261735007) — Costa Mesa, California, United States
- 🎓 [2027 Product Sourcing Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5271285007?gh_jid=5271285007) — Costa Mesa, California, United States; Irvine, California, United States; Santa Ana, California, United States
- 🎓 [2027 Product Sourcing Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5296461007?gh_jid=5296461007) — Bellevue, Washington, United States; Costa Mesa, California, United States
- 🎓 [2027 Program Manager Intern](https://boards.greenhouse.io/andurilindustries/jobs/5286702007?gh_jid=5286702007) — Honolulu, Hawaii, United States
- 🎓 [2027 Quality & Test Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5257674007?gh_jid=5257674007) — Ashville, Ohio, United States; Costa Mesa, California, United States; Irvine, California, United States; Quonset, Rhode Island, United States; Santa Ana, California, United States
- 🎓 [2027 Reliability Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5257682007?gh_jid=5257682007) — Costa Mesa, California, United States
- 🎓 [2027 Software Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5148079007?gh_jid=5148079007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- 🎓 [2027 Software Engineer Intern - Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5275839007?gh_jid=5275839007) — Washington, District of Columbia, United States
- 🎓 [2027 Supply Chain Intern](https://boards.greenhouse.io/andurilindustries/jobs/5255827007?gh_jid=5255827007) — Ashville, Ohio, United States; Atlanta, Georgia, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Quincy, Massachusetts, United States; Santa Ana, California, United States; Waltham, Massachusetts, United States
- 🎓 [2027 Systems Engineer Intern](https://boards.greenhouse.io/andurilindustries/jobs/5257690007?gh_jid=5257690007) — Boston, Massachusetts, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Reston, Virginia, United States; Seattle, Washington, United States
- 🎓 [2027 Technical Program Manager Intern](https://boards.greenhouse.io/andurilindustries/jobs/5268864007?gh_jid=5268864007) — Costa Mesa, California, United States; Honolulu, Hawaii, United States; Reston, Virginia, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- 🎓 [Fall 2027 Manufacturing Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5280611007?gh_jid=5280611007) — Ashville, Ohio, United States; Quincy, Massachusetts, United States; Santa Ana, California, United States
- 🎓 [Winter 2027 Business Operations Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5271686007?gh_jid=5271686007) — Ashville, Ohio, United States; Costa Mesa, California, United States
- 🎓 [Winter 2027 Electrical Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5236565007?gh_jid=5236565007) — Costa Mesa, California, United States; Quincy, Massachusetts, United States
- 🎓 [Winter 2027 Quality & Test Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5257571007?gh_jid=5257571007) — Ashville, Ohio, United States; Santa Ana, California, United States
- 🎓 [Winter 2027 Software Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5236563007?gh_jid=5236563007) — Quincy, Massachusetts, United States
- 🎓 [Winter 2027 Test & Evaluation Engineer Co-op](https://boards.greenhouse.io/andurilindustries/jobs/5236583007?gh_jid=5236583007) — Costa Mesa, California, United States
- [ Development Test Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5287568007?gh_jid=5287568007) — Costa Mesa, California, United States
- [ Emerging Talent Recruiter](https://boards.greenhouse.io/andurilindustries/jobs/5277422007?gh_jid=5277422007) — Boston, Massachusetts, United States
- [ FPGA Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/5147059007?gh_jid=5147059007) — Reston, Virginia, United States
- [ Head of Maintenance Repair & Overhaul](https://boards.greenhouse.io/andurilindustries/jobs/5148720007?gh_jid=5148720007) — Costa Mesa, California, United States
- [ Low Observables Engineer, RCS](https://boards.greenhouse.io/andurilindustries/jobs/4418353007?gh_jid=4418353007) — Costa Mesa, California, United States
- [ Manager, Demand & Supply Planning ](https://boards.greenhouse.io/andurilindustries/jobs/5333970007?gh_jid=5333970007) — Costa Mesa, California, United States
- [ Manager, Manufacturing Operations, Air Dominance and Strike](https://boards.greenhouse.io/andurilindustries/jobs/5328111007?gh_jid=5328111007) — Santa Ana, California, United States
- [ Manufacturing Engineer, Production, Sentry](https://boards.greenhouse.io/andurilindustries/jobs/5085941007?gh_jid=5085941007) — Irvine, California, United States
- [ Manufacturing Test Engineer, Missiles](https://boards.greenhouse.io/andurilindustries/jobs/5254383007?gh_jid=5254383007) — Costa Mesa, California, United States
- [ Manufacturing Test Engineer, Missiles](https://boards.greenhouse.io/andurilindustries/jobs/5254434007?gh_jid=5254434007) — Ashville, Ohio, United States
- [ Mechanical Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/5293515007?gh_jid=5293515007) — Santa Ana, California, United States
- [ Mechanical Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/5298926007?gh_jid=5298926007) — Reston, Virginia, United States
- [ Senior Aerodynamics Engineer, Air Vehicles](https://boards.greenhouse.io/andurilindustries/jobs/4629832007?gh_jid=4629832007) — Costa Mesa, California, United States
- [ Senior Discovery Engineer (Modeling & Simulation) ](https://boards.greenhouse.io/andurilindustries/jobs/5252658007?gh_jid=5252658007) — Waltham, Massachusetts, United States
- [ Senior FPGA Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/4591133007?gh_jid=4591133007) — Reston, Virginia, United States
- [ Senior HRIS Analyst](https://boards.greenhouse.io/andurilindustries/jobs/5320972007?gh_jid=5320972007) — Seattle, Washington, United States
- [ Senior Reliability Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/5268453007?gh_jid=5268453007) — Reston, Virginia, United States
- [ Senior Supplier Quality Engineer, Composites](https://boards.greenhouse.io/andurilindustries/jobs/5134865007?gh_jid=5134865007) — Costa Mesa, California, United States
- [ Senior Technical Recruiter, Contractor Mission Systems](https://boards.greenhouse.io/andurilindustries/jobs/5014749007?gh_jid=5014749007) — Boulder, Colorado, United States; Waltham, Massachusetts, United States
- [ Software Engineer, Discovery](https://boards.greenhouse.io/andurilindustries/jobs/5242907007?gh_jid=5242907007) — Boston, Massachusetts, United States; Costa Mesa, California, United States; Washington, District of Columbia, United States
- [ Software Engineering Manager (ArsenalOS Deployment)](https://boards.greenhouse.io/andurilindustries/jobs/5291774007?gh_jid=5291774007) — Santa Ana, California, United States
- [ VP Production, Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5173257007?gh_jid=5173257007) — Costa Mesa, California, United States
- [(PIPELINE) Advanced Effects - Buyer](https://boards.greenhouse.io/andurilindustries/jobs/5264682007?gh_jid=5264682007) — Ashville, Ohio, United States
- [2027 Early Career Associate Product Designer](https://boards.greenhouse.io/andurilindustries/jobs/5265088007?gh_jid=5265088007) — Costa Mesa, California, United States
- [2027 Early Career Business Operations Analyst - Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5271811007?gh_jid=5271811007) — Costa Mesa, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [2027 Early Career Electrical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5136925007?gh_jid=5136925007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- [2027 Early Career Electrical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5272501007?gh_jid=5272501007) — Dublin, Dublin, Ireland
- [2027 Early Career Firmware Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5246141007?gh_jid=5246141007) — Costa Mesa, California, United States
- [2027 Early Career Flight Software Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5228868007?gh_jid=5228868007) — Costa Mesa, California, United States
- [2027 Early Career Flight Test Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5246225007?gh_jid=5246225007) — Costa Mesa, California, United States
- [2027 Early Career Industrial Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5236921007?gh_jid=5236921007) — Ashville, Ohio, United States
- [2027 Early Career Manufacturing Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5136970007?gh_jid=5136970007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Seattle, Washington, United States
- [2027 Early Career Mechanical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5136984007?gh_jid=5136984007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- [2027 Early Career Mechanical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5258587007?gh_jid=5258587007) — Dublin, Dublin, Ireland
- [2027 Early Career Quality Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5262324007?gh_jid=5262324007) — Ashville, Ohio, United States; Costa Mesa, California, United States; Irvine, California, United States; Quonset, Rhode Island, United States; Santa Ana, California, United States
- [2027 Early Career Software Development in Test](https://boards.greenhouse.io/andurilindustries/jobs/5270953007?gh_jid=5270953007) — Dublin, Dublin, Ireland
- [2027 Early Career Software Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5272481007?gh_jid=5272481007) — Dublin, Dublin, Ireland
- [2027 Early Career Software Engineer ](https://boards.greenhouse.io/andurilindustries/jobs/5162263007?gh_jid=5162263007) — Atlanta, Georgia, United States; Boston, Massachusetts, United States; Broomfield, Colorado, United States; Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Fort Collins, Colorado, United States; Irvine, California, United States; Reston, Virginia, United States; Seattle, Washington, United States
- [2027 Early Career Supply Chain Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5268564007?gh_jid=5268564007) — Costa Mesa, California, United States
- [2027 Early Career Systems Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5262340007?gh_jid=5262340007) — Boston, Massachusetts, United States; Boulder, Colorado, United States; Costa Mesa, California, United States; Foothill Ranch, California, United States; Huntsville, Alabama, United States; Reston, Virginia, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [2027 Early Career Technical Program Manager](https://boards.greenhouse.io/andurilindustries/jobs/5268883007?gh_jid=5268883007) — Costa Mesa, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [2027 Early Career Test & Evaluation Operations Analyst](https://boards.greenhouse.io/andurilindustries/jobs/5296757007?gh_jid=5296757007) — Costa Mesa, California, United States
- [2027 Early Career Test & Quality Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5266291007?gh_jid=5266291007) — Dublin, Dublin, Ireland
- [2027 New Grad GNC Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5270855007?gh_jid=5270855007) — Costa Mesa, California, United States
- [2027 New Grad Low Observables Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5269789007?gh_jid=5269789007) — Costa Mesa, California, United States
- [2027 New Grad Optical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5289997007?gh_jid=5289997007) — Waltham, Massachusetts, United States
- [2027 New Grad Product Manager](https://boards.greenhouse.io/andurilindustries/jobs/5277788007?gh_jid=5277788007) — Costa Mesa, California, United States; Washington, District of Columbia, United States
- [Acceptance Test Procedure Technician, Roadrunner](https://boards.greenhouse.io/andurilindustries/jobs/5116801007?gh_jid=5116801007) — Ashville, Ohio, United States
- [Accounts Payable Specialist](https://boards.greenhouse.io/andurilindustries/jobs/5290454007?gh_jid=5290454007) — Sydney, New South Wales, Australia
- [Accounts Payable Specialist](https://boards.greenhouse.io/andurilindustries/jobs/5301127007?gh_jid=5301127007) — Dublin, Dublin, Ireland
- [Actuation and Fluid Power Systems Engineer, Aircraft](https://boards.greenhouse.io/andurilindustries/jobs/5311770007?gh_jid=5311770007) — Costa Mesa, California, United States
- [Actuation Engineer, Air Maneuver Dominance](https://boards.greenhouse.io/andurilindustries/jobs/5217256007?gh_jid=5217256007) — Costa Mesa, California, United States
- [Actuation Test Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5327668007?gh_jid=5327668007) — Costa Mesa, California, United States
- [Actuation Test Technician ](https://boards.greenhouse.io/andurilindustries/jobs/5299141007?gh_jid=5299141007) — Costa Mesa, California, United States
- [AD&S, Air Vehicle Software Systems Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5131822007?gh_jid=5131822007) — Costa Mesa, California, United States
- [Advanced Effects -Senior Buyer](https://boards.greenhouse.io/andurilindustries/jobs/5292581007?gh_jid=5292581007) — Ashville, Ohio, United States
- [Advanced Effects -Senior Buyer](https://boards.greenhouse.io/andurilindustries/jobs/5292582007?gh_jid=5292582007) — Costa Mesa, California, United States
- [Aerodynamics Engineer, Air Vehicles](https://boards.greenhouse.io/andurilindustries/jobs/5000486007?gh_jid=5000486007) — Costa Mesa, California, United States
- [Aerodynamics Engineer, Hypersonic Air Vehicles](https://boards.greenhouse.io/andurilindustries/jobs/5032351007?gh_jid=5032351007) — Costa Mesa, California, United States
- [AFSIM Operations Analyst, Mission Engineering, Air Dominance & Strike, Active Clearance](https://boards.greenhouse.io/andurilindustries/jobs/5103907007?gh_jid=5103907007) — Ashville, Ohio, United States; Costa Mesa, California, United States
- [AI Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5323334007?gh_jid=5323334007) — Costa Mesa, California, United States
- [Air Vehicle Lead, Missiles](https://boards.greenhouse.io/andurilindustries/jobs/5211965007?gh_jid=5211965007) — Costa Mesa, California, United States
- [Air Vehicle Systems Engineer, Hardware Verification, Integration & Validation](https://boards.greenhouse.io/andurilindustries/jobs/5131979007?gh_jid=5131979007) — Costa Mesa, California, United States
- [Air Vehicle Systems Verification Lead](https://boards.greenhouse.io/andurilindustries/jobs/5131984007?gh_jid=5131984007) — Costa Mesa, California, United States
- [Air-Vehicle Multidisciplinary Design Analysis and Optimization (MDAO) Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5132442007?gh_jid=5132442007) — Costa Mesa, California, United States
- [Aircraft Technician, Omen](https://boards.greenhouse.io/andurilindustries/jobs/5302803007?gh_jid=5302803007) — Costa Mesa, California, United States
- [Airworthiness Engineer, Rotary Aircraft](https://boards.greenhouse.io/andurilindustries/jobs/5235387007?gh_jid=5235387007) — Costa Mesa, California, United States
- [Algorithm Developer, Tracking Systems](https://boards.greenhouse.io/andurilindustries/jobs/5335034007?gh_jid=5335034007) — Broomfield, Colorado, United States; Fort Collins, Colorado, United States
- [Algorithm Engineer, Tracking Systems](https://boards.greenhouse.io/andurilindustries/jobs/5335036007?gh_jid=5335036007) — Broomfield, Colorado, United States; Fort Collins, Colorado, United States
- [Altius - Product Sourcing Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5223799007?gh_jid=5223799007) — Costa Mesa, California, United States
- [Altius - Senior Product Sourcing Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5205961007?gh_jid=5205961007) — Costa Mesa, California, United States
- [Analytics Engineer, Hardware Test](https://boards.greenhouse.io/andurilindustries/jobs/4768437007?gh_jid=4768437007) — Costa Mesa, California, United States
- [Antenna RF Engineer, EW](https://boards.greenhouse.io/andurilindustries/jobs/5231092007?gh_jid=5231092007) — Costa Mesa, California, United States
- [Assembly Integration and Test Engineer, Space Systems](https://boards.greenhouse.io/andurilindustries/jobs/5266880007?gh_jid=5266880007) — Costa Mesa, California, United States
- [Asset Improvement Manager, East](https://boards.greenhouse.io/andurilindustries/jobs/5293893007?gh_jid=5293893007) — Washington, District of Columbia, United States
- [Assistant Contractor Special Security Officer](https://boards.greenhouse.io/andurilindustries/jobs/5290285007?gh_jid=5290285007) — Chantilly, Virginia, United States
- [Assistant Facility Security Officer](https://boards.greenhouse.io/andurilindustries/jobs/5322260007?gh_jid=5322260007) — Reston, Virginia, United States
- [Associate Director, Business Development - Tactical Recon and Strike (International)](https://boards.greenhouse.io/andurilindustries/jobs/5298951007?gh_jid=5298951007) — Washington, District of Columbia, United States
- [Associate Director, Business Development, Federal Civilian Counter-UAS](https://boards.greenhouse.io/andurilindustries/jobs/5176542007?gh_jid=5176542007) — Washington, District of Columbia, United States
- [Associate Director, Business Development, Federal Civilian Counter-UAS](https://boards.greenhouse.io/andurilindustries/jobs/5178152007?gh_jid=5178152007) — Costa Mesa, California, United States
- [Associate Director, Government Relations](https://boards.greenhouse.io/andurilindustries/jobs/5267543007?gh_jid=5267543007) — Washington, District of Columbia, United States
- [Associate Director, Production (Missiles)](https://boards.greenhouse.io/andurilindustries/jobs/5241195007?gh_jid=5241195007) — Costa Mesa, California, United States
- [Associate Director, Production (Roadrunner)](https://boards.greenhouse.io/andurilindustries/jobs/5215053007?gh_jid=5215053007) — Ashville, Ohio, United States
- [Associate Mechanical Engineer, Actuators](https://boards.greenhouse.io/andurilindustries/jobs/5286571007?gh_jid=5286571007) — Costa Mesa, California, United States
- [Associate People Business Partner](https://boards.greenhouse.io/andurilindustries/jobs/5277479007?gh_jid=5277479007) — Ashville, Ohio, United States
- [Associate People Business Partner](https://boards.greenhouse.io/andurilindustries/jobs/5285469007?gh_jid=5285469007) — Waltham, Massachusetts, United States
- [Associate People Business Partner](https://boards.greenhouse.io/andurilindustries/jobs/5327739007?gh_jid=5327739007) — Sydney, New South Wales, Australia
- [Associate Systems Security Engineer, Program Protection](https://boards.greenhouse.io/andurilindustries/jobs/5330155007?gh_jid=5330155007) — Costa Mesa, California, United States
- [Associate Workplace Manager](https://boards.greenhouse.io/andurilindustries/jobs/5265105007?gh_jid=5265105007) — Costa Mesa, California, United States
- [Associate Workplace Manager](https://boards.greenhouse.io/andurilindustries/jobs/5314974007?gh_jid=5314974007) — Boulder, Colorado, United States; Broomfield, Colorado, United States
- [Automation & Torque Tooling Technician](https://boards.greenhouse.io/andurilindustries/jobs/5227022007?gh_jid=5227022007) — Costa Mesa, California, United States
- [Automation Engineer, Manufacturing Automation](https://boards.greenhouse.io/andurilindustries/jobs/5234628007?gh_jid=5234628007) — Costa Mesa, California, United States
- [Autonomous Flight Test Engineer, Rotorcraft](https://boards.greenhouse.io/andurilindustries/jobs/5206291007?gh_jid=5206291007) — Costa Mesa, California, United States
- [Autonomous Senior Flight Test Engineer,  Rotorcraft ](https://boards.greenhouse.io/andurilindustries/jobs/5189391007?gh_jid=5189391007) — Costa Mesa, California, United States
- [Autonomous Systems Test Engineer - Advanced Effects](https://boards.greenhouse.io/andurilindustries/jobs/5262328007?gh_jid=5262328007) — Costa Mesa, California, United States
- [Autonomous Test Engineer - Advanced Effects](https://boards.greenhouse.io/andurilindustries/jobs/5308954007?gh_jid=5308954007) — Dallas, Texas, United States
- [Aviation Maintenance Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5316440007?gh_jid=5316440007) — Costa Mesa, California, United States
- [Avionics Systems Engineer, Space ](https://boards.greenhouse.io/andurilindustries/jobs/5300687007?gh_jid=5300687007) — Costa Mesa, California, United States
- [Battery Mechanical Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5290138007?gh_jid=5290138007) — Costa Mesa, California, United States
- [Battery Modeling and Simulation Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5293550007?gh_jid=5293550007) — Costa Mesa, California, United States
- [Battery Systems Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5290158007?gh_jid=5290158007) — Costa Mesa, California, United States
- [Battery Test Technician](https://boards.greenhouse.io/andurilindustries/jobs/5130695007?gh_jid=5130695007) — Costa Mesa, California, United States
- [Battery Welding Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5293552007?gh_jid=5293552007) — Costa Mesa, California, United States
- [Benefits Specialist](https://boards.greenhouse.io/andurilindustries/jobs/5307188007?gh_jid=5307188007) — Costa Mesa, California, United States
- [BOM Analyst ](https://boards.greenhouse.io/andurilindustries/jobs/5295058007?gh_jid=5295058007) — Costa Mesa, California, United States
- [BOM Analyst ](https://boards.greenhouse.io/andurilindustries/jobs/5311919007?gh_jid=5311919007) — Quincy, Massachusetts, United States
- [BOM Analyst ](https://boards.greenhouse.io/andurilindustries/jobs/5330443007?gh_jid=5330443007) — Quonset, Rhode Island, United States
- [BOM Sourcing Engineer, Secure Communications & Space (Active Clearance)](https://boards.greenhouse.io/andurilindustries/jobs/5029722007?gh_jid=5029722007) — Costa Mesa, California, United States
- [BOM Sourcing Engineer, Supply Chain](https://boards.greenhouse.io/andurilindustries/jobs/5174509007?gh_jid=5174509007) — Costa Mesa, California, United States
- [Business Operations Associate](https://boards.greenhouse.io/andurilindustries/jobs/4951316007?gh_jid=4951316007) — Costa Mesa, California, United States
- [Business Operations Associate - Technical Projects](https://boards.greenhouse.io/andurilindustries/jobs/4951318007?gh_jid=4951318007) — Costa Mesa, California, United States
- [Business Operations Engineer, Air Dominance & Strike ](https://boards.greenhouse.io/andurilindustries/jobs/5111193007?gh_jid=5111193007) — Costa Mesa, California, United States
- [Business Operations Lead](https://boards.greenhouse.io/andurilindustries/jobs/4951325007?gh_jid=4951325007) — Costa Mesa, California, United States
- [Business Operations Lead - Technical Projects](https://boards.greenhouse.io/andurilindustries/jobs/5117374007?gh_jid=5117374007) — Costa Mesa, California, United States
- [Business Operations,  Anduril](https://boards.greenhouse.io/andurilindustries/jobs/5324605007?gh_jid=5324605007) — Costa Mesa, California, United States
- [Buyer](https://boards.greenhouse.io/andurilindustries/jobs/5330135007?gh_jid=5330135007) — Atlanta, Georgia, United States
- [Buyer ](https://boards.greenhouse.io/andurilindustries/jobs/5300640007?gh_jid=5300640007) — Hudson, New Hampshire, United States
- [Buyer - Space, Secure Communications, and Sentry ](https://boards.greenhouse.io/andurilindustries/jobs/5252055007?gh_jid=5252055007) — Costa Mesa, California, United States
- [Buyer, Advanced Effects](https://boards.greenhouse.io/andurilindustries/jobs/5219013007?gh_jid=5219013007) — Costa Mesa, California, United States
- [Buyer, Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5308901007?gh_jid=5308901007) — Costa Mesa, California, United States
- [Buyer, Connected Warfare](https://boards.greenhouse.io/andurilindustries/jobs/5308942007?gh_jid=5308942007) — Costa Mesa, California, United States
- [Buyer/Planner](https://boards.greenhouse.io/andurilindustries/jobs/5316282007?gh_jid=5316282007) — Quincy, Massachusetts, United States
- [C++ Engineer, High-Performance Systems](https://boards.greenhouse.io/andurilindustries/jobs/5335042007?gh_jid=5335042007) — Broomfield, Colorado, United States; Fort Collins, Colorado, United States
- [CAD Administrator](https://boards.greenhouse.io/andurilindustries/jobs/5256520007?gh_jid=5256520007) — Costa Mesa, California, United States
- [CAD Administrator](https://boards.greenhouse.io/andurilindustries/jobs/5256522007?gh_jid=5256522007) — Seattle, Washington, United States
- [CAD Administrator](https://boards.greenhouse.io/andurilindustries/jobs/5256524007?gh_jid=5256524007) — Mountain View, California, United States
- [CAD Drafter](https://boards.greenhouse.io/andurilindustries/jobs/5247471007?gh_jid=5247471007) — Costa Mesa, California, United States
- [CAD Systems Architect](https://boards.greenhouse.io/andurilindustries/jobs/5262845007?gh_jid=5262845007) — Costa Mesa, California, United States
- [Camera Test Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5335796007?gh_jid=5335796007) — Waltham, Massachusetts, United States
- [Capability Analyst](https://boards.greenhouse.io/andurilindustries/jobs/5327330007?gh_jid=5327330007) — Washington, District of Columbia, United States
- [Certified TEMPEST, Secure Communications](https://boards.greenhouse.io/andurilindustries/jobs/5331273007?gh_jid=5331273007) — Ashville, Ohio, United States
- [Certifying Maintenance Technician (Airframe and Engine) ](https://boards.greenhouse.io/andurilindustries/jobs/5321260007?gh_jid=5321260007) — Llanbedr, Wales, United Kingdom; London, England, United Kingdom
- [Certifying Maintenance Technician (Avionics and GCS) ](https://boards.greenhouse.io/andurilindustries/jobs/5307928007?gh_jid=5307928007) — Llanbedr, Wales, United Kingdom; London, England, United Kingdom
- [Change Enablement Program Manager](https://boards.greenhouse.io/andurilindustries/jobs/5084937007?gh_jid=5084937007) — Costa Mesa, California, United States
- [Chief Engineer - Tactical Effects](https://boards.greenhouse.io/andurilindustries/jobs/5254633007?gh_jid=5254633007) — Costa Mesa, California, United States
- [Chief Engineer, Advanced Effects (Hypersonics) ](https://boards.greenhouse.io/andurilindustries/jobs/5252457007?gh_jid=5252457007) — Costa Mesa, California, United States
- [Chief Engineer, Advanced Effects (Missiles) ](https://boards.greenhouse.io/andurilindustries/jobs/5226623007?gh_jid=5226623007) — Costa Mesa, California, United States
- [Chief Engineer, Air Defense, Middle East Programs](https://boards.greenhouse.io/andurilindustries/jobs/5248044007?gh_jid=5248044007) — Huntsville, Alabama, United States; Irvine, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [Chief Engineer, Autonomous Flight](https://boards.greenhouse.io/andurilindustries/jobs/5158222007?gh_jid=5158222007) — Costa Mesa, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [Chief Engineer, Containerized Effects](https://boards.greenhouse.io/andurilindustries/jobs/5290206007?gh_jid=5290206007) — Costa Mesa, California, United States
- [Chief Engineer, Conventional ISR](https://boards.greenhouse.io/andurilindustries/jobs/5172075007?gh_jid=5172075007) — Costa Mesa, California, United States
- [Chief Engineer, Copperhead](https://boards.greenhouse.io/andurilindustries/jobs/5251222007?gh_jid=5251222007) — Quincy, Massachusetts, United States
- [Chief Engineer, Dive-LD](https://boards.greenhouse.io/andurilindustries/jobs/5251191007?gh_jid=5251191007) — Quincy, Massachusetts, United States
- [Chief Engineer, EW](https://boards.greenhouse.io/andurilindustries/jobs/5155022007?gh_jid=5155022007) — Costa Mesa, California, United States
- [Chief Engineer, FQ-44 Fury](https://boards.greenhouse.io/andurilindustries/jobs/5081020007?gh_jid=5081020007) — Costa Mesa, California, United States
- [Chief Engineer, Fury Advanced Concepts](https://boards.greenhouse.io/andurilindustries/jobs/5218065007?gh_jid=5218065007) — Costa Mesa, California, United States
- [Chief Engineer, Fury Advanced Development & Prototyping](https://boards.greenhouse.io/andurilindustries/jobs/5060066007?gh_jid=5060066007) — Costa Mesa, California, United States
- [Chief Engineer, Intelligence Systems](https://boards.greenhouse.io/andurilindustries/jobs/5294564007?gh_jid=5294564007) — Reston, Virginia, United States
- [Chief Engineer, Launcher Systems](https://boards.greenhouse.io/andurilindustries/jobs/5307006007?gh_jid=5307006007) — Costa Mesa, California, United States
- [Chief Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5312958007?gh_jid=5312958007) — Costa Mesa, California, United States
- [Chief Engineer, Radar Systems](https://boards.greenhouse.io/andurilindustries/jobs/5327440007?gh_jid=5327440007) — Broomfield, Colorado, United States; Fort Collins, Colorado, United States
- [Chief Engineer, USMC, Air Defense](https://boards.greenhouse.io/andurilindustries/jobs/5284445007?gh_jid=5284445007) — Huntsville, Alabama, United States; Irvine, California, United States; Seattle, Washington, United States; Washington, District of Columbia, United States
- [Chief Engineers, Advanced Aircraft Programs](https://boards.greenhouse.io/andurilindustries/jobs/5087403007?gh_jid=5087403007) — Costa Mesa, California, United States
- [Chief Integration Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5287645007?gh_jid=5287645007) — McHenry, Mississippi, United States
- [Chief of Fires, Factory Operations Center](https://boards.greenhouse.io/andurilindustries/jobs/5299082007?gh_jid=5299082007) — Costa Mesa, California, United States
- [Chief Software Engineer, Space Ground Systems ](https://boards.greenhouse.io/andurilindustries/jobs/5145121007?gh_jid=5145121007) — Colorado Springs, Colorado, United States; Costa Mesa, California, United States; Washington, District of Columbia, United States
- [Classified Cloud & Platform Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5269017007?gh_jid=5269017007) — Costa Mesa, California, United States
- [Classified Cloud & Platform Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5271233007?gh_jid=5271233007) — Washington, District of Columbia, United States
- [Classified Systems Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5267122007?gh_jid=5267122007) — Costa Mesa, California, United States
- [CNC - Burn Table Technician, Maritime](https://boards.greenhouse.io/andurilindustries/jobs/5308838007?gh_jid=5308838007) — Santa Ana, California, United States
- [CNC Operator/Programmer](https://boards.greenhouse.io/andurilindustries/jobs/5272848007?gh_jid=5272848007) — Morrisville, North Carolina, United States
- [Commercial HVAC/R & Mechanical Systems Technician, Maritime](https://boards.greenhouse.io/andurilindustries/jobs/5166928007?gh_jid=5166928007) — Santa Ana, California, United States
- [Commercial Manager](https://boards.greenhouse.io/andurilindustries/jobs/5326492007?gh_jid=5326492007) — London, England, United Kingdom
- [Component Manufacturing Process Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5316251007?gh_jid=5316251007) — Costa Mesa, California, United States
- [Composite Technician, First Shift](https://boards.greenhouse.io/andurilindustries/jobs/5217340007?gh_jid=5217340007) — Morrisville, North Carolina, United States
- [Composite Technician, Second Shift](https://boards.greenhouse.io/andurilindustries/jobs/5175477007?gh_jid=5175477007) — Morrisville, North Carolina, United States
- [Compute Systems Architect - Expeditionary AI/HPC Data Centers](https://boards.greenhouse.io/andurilindustries/jobs/5183431007?gh_jid=5183431007) — Costa Mesa, California, United States
- [Compute Systems Architect - Expeditionary AI/HPC Data Centers](https://boards.greenhouse.io/andurilindustries/jobs/5285298007?gh_jid=5285298007) — Mountain View, California, United States
- [Computer Vision Engineer, Space](https://boards.greenhouse.io/andurilindustries/jobs/5016001007?gh_jid=5016001007) — Costa Mesa, California, United States
- [Computer Vision Engineer, Space](https://boards.greenhouse.io/andurilindustries/jobs/5016334007?gh_jid=5016334007) — Costa Mesa, California, United States
- [Computer Vision Engineer, Space Special Programs](https://boards.greenhouse.io/andurilindustries/jobs/5320698007?gh_jid=5320698007) — Chantilly, Virginia, United States
- [COMSEC Manager](https://boards.greenhouse.io/andurilindustries/jobs/5331655007?gh_jid=5331655007) — Victorville, California, United States
- [Configuration Design Engineer ](https://boards.greenhouse.io/andurilindustries/jobs/5208194007?gh_jid=5208194007) — Costa Mesa, California, United States
- [Configuration Management Specialist](https://boards.greenhouse.io/andurilindustries/jobs/5263876007?gh_jid=5263876007) — Sydney, New South Wales, Australia
- [Configuration Manager](https://boards.greenhouse.io/andurilindustries/jobs/5197650007?gh_jid=5197650007) — Dublin, Dublin, Ireland
- [Configuration Manager](https://boards.greenhouse.io/andurilindustries/jobs/5273057007?gh_jid=5273057007) — Hudson, New Hampshire, United States
- [Configuration Manager ](https://boards.greenhouse.io/andurilindustries/jobs/5187511007?gh_jid=5187511007) — Costa Mesa, California, United States
- [Configuration Manager ](https://boards.greenhouse.io/andurilindustries/jobs/5188290007?gh_jid=5188290007) — Ashville, Ohio, United States
- [Connectivity Engineer](https://boards.greenhouse.io/andurilindustries/jobs/5107257007?gh_jid=5107257007) — Costa Mesa, California, United States
- [Construction Project Manager](https://boards.greenhouse.io/andurilindustries/jobs/5225224007?gh_jid=5225224007) — Ashville, Ohio, United States
- [Contract Recruiter, Production (Technicians)](https://boards.greenhouse.io/andurilindustries/jobs/5236226007?gh_jid=5236226007) — Ashville, Ohio, United States
- [Contractor Special Security Officer](https://boards.greenhouse.io/andurilindustries/jobs/5262813007?gh_jid=5262813007) — Costa Mesa, California, United States
- [Contracts Manager](https://boards.greenhouse.io/andurilindustries/jobs/5185207007?gh_jid=5185207007) — Washington, District of Columbia, United States
- [Contracts Manager ](https://boards.greenhouse.io/andurilindustries/jobs/5184594007?gh_jid=5184594007) — Costa Mesa, California, United States
- [Contracts Process Lead](https://boards.greenhouse.io/andurilindustries/jobs/5319187007?gh_jid=5319187007) — Costa Mesa, California, United States
- [Controls Engineer 2nd shift, Manufacturing Automation ](https://boards.greenhouse.io/andurilindustries/jobs/5234541007?gh_jid=5234541007) — Costa Mesa, California, United States
- [Controls Engineer, Manufacturing Automation](https://boards.greenhouse.io/andurilindustries/jobs/5234565007?gh_jid=5234565007) — Ashville, Ohio, United States
- [Controls Engineer, Manufacturing Automation ](https://boards.greenhouse.io/andurilindustries/jobs/5234512007?gh_jid=5234512007) — Costa Mesa, California, United States
- [Controls Engineer, Manufacturing Automation ](https://boards.greenhouse.io/andurilindustries/jobs/5234556007?gh_jid=5234556007) — Costa Mesa, California, United States
- [Controls Engineer, Rocket Motor Systems](https://boards.greenhouse.io/andurilindustries/jobs/5234582007?gh_jid=5234582007) — McHenry, Mississippi, United States
- [Controls SCADA Engineer, Rocket Motor Systems](https://boards.greenhouse.io/andurilindustries/jobs/5234589007?gh_jid=5234589007) — McHenry, Mississippi, United States
- [Controls Technician (2nd Shift), Manufacturing Automation  ](https://boards.greenhouse.io/andurilindustries/jobs/5234683007?gh_jid=5234683007) — Costa Mesa, California, United States
- [Controls Technician, Manufacturing Automation  ](https://boards.greenhouse.io/andurilindustries/jobs/5234680007?gh_jid=5234680007) — Costa Mesa, California, United States
- [Cooler Integration Technician](https://boards.greenhouse.io/andurilindustries/jobs/5328871007?gh_jid=5328871007) — Hudson, New Hampshire, United States
- [Core Technology Operations Lead](https://boards.greenhouse.io/andurilindustries/jobs/5320914007?gh_jid=5320914007) — Costa Mesa, California, United States
- [Cost Value Engineer, Secure Communications & Space (Active Clearance)](https://boards.greenhouse.io/andurilindustries/jobs/5029726007?gh_jid=5029726007) — Costa Mesa, California, United States
- [cUAS Hardware Lead, Omen](https://boards.greenhouse.io/andurilindustries/jobs/5239420007?gh_jid=5239420007) — Costa Mesa, California, United States

_…truncated at 400 rows (3548 total)._

</details>
<!-- REQCON:END -->
