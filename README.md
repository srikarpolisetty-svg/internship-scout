# Internship Scout
### AI-powered internship discovery & evaluation with n8n

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-Data%20Processing-F7DF1E)
![Status](https://img.shields.io/badge/Status-Working%20prototype-2E8B57)

Finding internships means repeatedly searching job boards, reading descriptions, comparing requirements with a resume, and tracking opportunities. I built Internship Scout to automate that first stage of the application process and deliver a personalized shortlist directly to my inbox.

## Live Demo

[▶ Watch Internship Scout in Action](https://www.loom.com/share/35500e769e724364a28acf54957592d9)


## What it does

- Retrieves recent US internship listings through the JSearch API on RapidAPI.
- Normalizes job fields, strips HTML, and applies configurable keyword filters using JavaScript.
- Removes duplicates within a run and checks Google Sheets for previously tracked opportunities.
- Uses Google Gemini to evaluate each new listing against a candidate's resume and preferences.
- Routes results into **Ready to Apply**, **Needs Review**, or **Skipped – Low Fit**.
- Stores evaluations in Google Sheets and emails a ranked HTML report with application links, qualification matches and gaps.

## Architecture

```mermaid
flowchart TD
    A[Daily schedule or manual trigger] --> B[Search preferences]
    B --> C[JSearch API]
    C --> D[Normalize and filter listings]
    D --> E[Deduplicate against tracker]
    E --> F[Cap and loop over new jobs]
    F --> G[Gemini structured evaluation]
    G --> H{Fit and eligibility}
    H --> I[Ready to Apply]
    H --> J[Needs Review]
    H --> K[Skipped]
    I --> L[Google Sheets upsert]
    J --> L
    K --> L
    G -->|Evaluation failure| M[Error Log]
    L --> N[Rate-limit pause]
    M --> N
    N --> F
    F -->|Loop complete| O[Rank today's results]
    O --> P[Gmail HTML digest]
```

## Technical design

| Component | Implementation |
| --- | --- |
| Orchestration | n8n; 29 functional nodes and 6 documentation notes |
| Discovery | HTTP request to JSearch, recent internship filters |
| Data processing | JavaScript, expressions, field normalization |
| Deduplication | Normalized company/title key and historical tracker comparison |
| AI evaluation | Gemini LLM chain with a structured JSON output parser |
| Decision logic | Switch node with configurable thresholds |
| Persistence | Google Sheets append-or-update by job ID |
| Reporting | JavaScript ranking and HTML email via Gmail |
| Reliability | Retries on selected integrations, AI failure logging, four-second pause between evaluations |

### AI evaluation and routing

Gemini returns a score from 0–100, eligibility, justification, matched qualifications and gaps. The prompt instructs the model to use only resume evidence and not invent qualifications.

| Status | Default rule |
| --- | --- |
| Ready to Apply | Score ≥75 and eligible |
| Needs Review | Score ≥50 and not explicitly ineligible, unless already routed as Ready to Apply |
| Skipped – Low Fit | Remaining results |

Scores are recommendations, not independently verified hiring decisions.

## Setup

1. Import `workflow.json` into n8n.
2. Configure credentials for JSearch (RapidAPI), Google Gemini, Google Sheets and Gmail.
3. Create a Google spreadsheet with tabs named `Opportunities` and `Error Log`. Use the header rows in `opportunities.csv` and `error_log.csv`.
4. Select your spreadsheet in every Google Sheets node.
5. Edit **Search Preferences** with your target field, location, keywords, resume text and report email. Remove personal contact details from resume text before sending it to an AI provider.
6. Run **Manual Test Run** and inspect the execution, spreadsheet and email.
7. Confirm the workflow timezone and publish/activate it for scheduled 8 AM execution.

The exported configuration caps evaluations at one new job per run for initial testing; increase `max_jobs_per_run` as appropriate for API quotas. The report can include up to ten qualifying results evaluated that day.

## Validation and current status

The prototype has completed a live run and delivered internship recommendations to my inbox. Quantitative time savings, scoring accuracy and multi-day reliability have not yet been benchmarked.

Suggested next tests: repeated listings across runs, multiple jobs per batch, empty results, malformed AI responses and API failures.

## Scope and limitations

This is a discovery and decision-support workflow, not an automatic application submission tool. It uses one job API, does not independently verify every listing, and may omit distinct jobs with the same company and title. The current flow may not send a digest when no new relevant jobs reach the evaluation loop. Pagination is not implemented in the HTTP request. The AI failure branch logs evaluation errors; other integration failures can still halt execution.

## Repository contents

| File | Purpose |
| --- | --- |
| `workflow.json` | Sanitized, importable n8n workflow |
| `opportunities.csv` | Tracker header template |
| `error_log.csv` | Error log header template |
| `README.md` | Architecture, setup and limitations |

## Next steps

Benchmark time saved versus manual searching, improve job identity and empty-result handling, and expand to application preparation only after the discovery pipeline is reliable.
