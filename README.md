# n8n Job Scraper Workflows

A multi-stage AI pipeline built in n8n that ingests job postings, evaluates them against a candidate profile, and surfaces the best matches.

## Pipeline Overview

```
Intake (webhook)
  └─> [0] Entry Point — extract structured data, deduplicate
        └─> [1] Check against applicant config — hard/soft filters
              └─> [2] Evaluate against job archetypes — Gemini 2.5 Flash scoring
                    └─> [3] Evaluate against professional profile — OpenAI + PGVector deep match
```

## Workflows

| File                                                                | Workflow                    | Description                                                                                     |
| ------------------------------------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------- |
| `intake.json`                                                       | Intake                      | Webhook receiver for job post sources (e.g. Dice.com). Normalizes and hands off to the pipeline |
| `job-scraper-0entry-point.json`                                     | [Job Scraper] 0:Entry Point | Extracts structured data from raw job posts, deduplicates, kicks off evaluation chain           |
| `job-scraper-1check-job-posts-against-applicant-config.json`        | [Job Scraper] 1             | Runs hard and soft filter checks against applicant config in PostgreSQL                         |
| `job-post-2evaluate-job-post-against-applicant-job-archetypes.json` | [Job Post] 2                | Uses Gemini 2.5 Flash to score job posts against target role archetypes                         |
| `job-scraper-3evaluate-job-fit-from-professional-profile.json`      | [Job Scraper] 3             | Deep fit evaluation against a vectorized professional profile via OpenAI + PGVector             |
| `job-scraper-vectorize-professional-profile.json`                   | Vectorize Profile           | Ingests a professional profile document, chunks and embeds it into PGVector                     |
| `restarters.json`                                                   | Restarters                  | Re-queues orphaned job posts that stalled mid-pipeline                                          |
| `error-handler.json`                                                | Error Handler               | Shared sub-workflow — logs failures to a `workflow_error` table in PostgreSQL                   |
| `evaluate-job-posts-against-applicant-filters.json`                 | Evaluate Filters            | Sub-workflow: loads applicant config and returns filter criteria                                |

**Stack:** PostgreSQL + PGVector · OpenAI (embeddings + chat) · Google Gemini 2.5 Flash · n8n sub-workflow chaining

## Setup

These workflows are exported from a self-hosted n8n instance. To import:

1. In n8n, go to **Workflows → Import from file**
2. Import each `.json` file from the `workflows/` directory
3. Update credentials and environment-specific values (placeholders: `YOUR_NAS_IP`, `YOUR_N8N_HOST`, `your-email@example.com`)

### Dependencies

- **PostgreSQL** with the `pgvector` extension for embedding storage
- **OpenAI** API key (embeddings + GPT models)
- **Google Gemini** API key (Gemini 2.5 Flash)

## Notes

- Applicant ID is hard-coded in `Intake` and `Restarters` — update before running
- `Restarters` is a manual recovery tool, not intended for scheduled use
- `Intake` expects a specific webhook payload shape from Dice.com — see sticky notes inside the workflow for the schema
- Import all workflows before activating any — they reference each other by name via sub-workflow nodes
