# Company Analysis Agent

An AI-powered, **evidence-backed company research agent** and reusable **Antigravity Agent Skill (`SKILL.md`)** that evaluates prospective employers before you apply or interview — covering **business stability, work environment & culture, salary ranges, annual salary hike/appraisal cycles, GCC/UAE benefits, and red flags**.

> Built to demonstrate practical **agentic skill authoring**: reusable `SKILL.md` packaging, compliant public-source research, anti-hallucination data integrity rules, structured report templating, and risk-driven interview prep.

---

## Architecture

```mermaid
flowchart LR
    A["Input<br/>(Company Name, Role, Location)"] --> B["Compliant Public Sources<br/>(Official Sites, Glassdoor, Indeed,<br/>AmbitionBox, News, Reddit)"]
    B --> C["Agent Research & Verification<br/>- Profile & stability<br/>- Culture & ratings<br/>- Salary & annual hike %<br/>- Scam & red flag checks"]
    C --> D["Structured Company Brief<br/>(Ratings, Pros/Cons, Sources,<br/>Data Confidence)"]
    D --> E["Interview Prep<br/>(3-5 Tailored Questions)"]
```

---

## What This Project Demonstrates

1. **Reusable Agent Skill Design** — Packaged in [`.agents/skills/company-analysis/SKILL.md`](.agents/skills/company-analysis/SKILL.md) with structured YAML frontmatter so an agent automatically activates it whenever asked to research an employer.
2. **Evidence-Based Honesty** — Never fabricates ratings, salary bands, or annual hike percentages. Missing data is explicitly labeled `Not publicly reported` or `Insufficient public data`, with sample sizes and recency noted.
3. **Compliance-First Sourcing** — Relies solely on public, search-indexed sources and official disclosures (never bypassing logins, paywalls, CAPTCHAs, or anti-scraping controls).
4. **Regional & GCC Depth** — Evaluates local compensation components such as housing, transport, annual flight tickets, medical insurance, gratuity/end-of-service terms, visa/relocation coverage, and *Emiratization* context.
5. **Red Flag & Legitimacy Detection** — Checks for delayed salaries, high turnover, sudden restructurings/layoffs, illegal visa/passport/recruitment fee complaints, toxic culture, hike freezes, and unverified recruiter domains.

---

## Repository Structure

```text
.
├── README.md                                  # Project overview, architecture & showcase
├── company_analysis_agent.md                  # Full research playbook & brief template
├── .agents/
│   └── skills/
│       └── company-analysis/
│           └── SKILL.md                       # Packaged reusable Agent Skill definition
└── .gitignore                                 # Ignores credentials & local artifacts
```

---

## Output Brief Sections

Every run produces a standardized markdown report containing:

1. **Quick Snapshot** — Parent group, HQ & local offices, size, founded year, ownership type, recent stability news, official site.
2. **Work Environment & Culture** — Employee ratings (Glassdoor / Indeed / AmbitionBox), work mode & hours, management/growth, common pros & cons.
3. **Salary, Benefits & Hike Details** — Role salary range, annual appraisal cycle timing, reported hike %, promotion bump, variable pay, and GCC allowances.
4. **Red Flags & Risks** — Verified risks or `"No major public red flags found"`.
5. **Questions to Ask in the Interview** — 3–5 tailored questions targeting identified gaps or risks.
6. **Sources & Data Confidence** — High / Medium / Low confidence rating with clickable citations.

---

## How to Use

- **Single company:**
  > *"Analyze `<Company Name>` for `<Role>` in `<Location>`."*
- **Batch from a job tracker:**
  > *"Analyze the top companies from my job sheet CSV and compare their work environment and salary hike details."*

### Companion Project
Pairs seamlessly with **[`uae-it-job-search-agent`](https://github.com/amaldevsofficial/uae-it-job-search-agent)** for end-to-end IT job discovery and employer vetting.
