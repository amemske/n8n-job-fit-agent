# Job Fit Agent (n8n)

An n8n workflow that uses an AI agent to screen job postings for me. It pulls new jobs from **Job Miner** (my own job-search app), reads each posting, scores how well it fits my profile, and writes the score back into the app. Strong matches go onto my shortlist.

```
Manual / Schedule trigger
 → HTTP Request   GET Job Miner /api/jobs?status=new&unscored=1&q=...&limit=30
 → Split Out      one item per job
 → Filter         drop jobs whose location clearly excludes Kenya (no LLM cost)
 → Limit          at most 5 jobs per run
 → AI Agent  ── chat model: Google Gemini (Flash Lite)
 │           ── tool: HTTP Request (the agent fetches the posting itself)
 │           ── output parser: structured JSON
 → If score >= 7
      ├─ true  → PATCH /api/jobs/:id  {status: "saved", fit}   shortlist
      └─ false → PATCH /api/jobs/:id  {fit}                    score only
```

In Job Miner, each scored job shows an **AI fit n/10** badge (hover over it to see the verdict, gaps and red flags). Tools the agent judges learnable in a day appear as a **Learn in a day** tag, and the Plan tab totals them so I can see which skill to pick up next.

## What the agent returns

```json
{
  "score": 7,
  "verdict": "Strong technical match; n8n can be learned in a day. Night hours from Nairobi.",
  "locationOk": true,
  "matches": ["React", "TypeScript", "Python"],
  "quickLearn": ["n8n", "GitHub Actions"],
  "gaps": ["AWS"],
  "redFlags": ["US business hours"]
}
```

## Design decisions

- **Cheap checks before LLM calls.** A regex Filter drops US-only and Europe-only jobs, and a Limit caps each run, so the model is called only for jobs that might fit. In the first run, 28 of 30 jobs were filtered out before any AI call.
- **The agent reads the real posting.** The prompt gives it the job's URL. The agent decides to call the HTTP tool and assesses the page text, not just the title. If a page can't be fetched, it falls back to the summary and flags "could not read posting".
- **Structured output.** A Structured Output Parser forces a fixed JSON shape, so the IF node and the write-back can rely on fields like `score`.
- **Rules tuned by checking the output.** Early runs padded `matches` with skills not in my profile ("CI/CD", "DevOps"). They also treated a job site's salary-estimate widget as the employer stating pay. The system prompt now requires exact profile terms and only the employer's own text.
- **Learnable gaps don't sink a job.** Missing skills are split into `quickLearn` (tools I can learn and use in a day, which don't lower the score) and `gaps` (degrees, years of experience, whole platforms).
- **Reliability.** The agent retries on failure (3 tries, 5 seconds apart), because the free Gemini tier returns 503 "high demand" errors at busy times.
- **Idempotent runs.** `unscored=1` means each job is scored once, so re-running doesn't spend LLM calls on jobs that are already scored.

## Files

| File | What it is |
|---|---|
| `workflow.json` | The n8n workflow export. Credentials are referenced by ID only, so no keys are stored. |
| `system-prompt.txt` | The agent's system message: candidate profile and scoring rules. |
| `output-example.json` | Example used to generate the output parser's JSON schema. |
| `LESSON.md` | Step-by-step build notes. |

## Run it

1. Start Job Miner (`npm start` in `Job-Miner/`, serves http://127.0.0.1:4321).
2. Start n8n (`n8n start`, editor at http://localhost:5678).
3. Import `workflow.json` (Workflows → Import from file) and attach your own Google Gemini credential to the chat model node.
4. Click **Execute workflow**, or add a Schedule Trigger and activate the workflow to run each morning.

## Job Miner API used

- `GET /api/jobs?status=new&unscored=1&q=word|word&limit=n`: a light list of jobs, newest first.
- `PATCH /api/jobs/:id` with `{ "fit": {...}, "status": "saved" }`: stores the score and optionally shortlists the job.

## Next

- Deploy n8n with Docker and Postgres on Google Cloud, behind HTTPS, and run on a schedule.
- Add an error workflow that alerts me when a run fails.
- Retrieval over my CVs (pgvector), so the agent matches against my full experience instead of a fixed profile.
