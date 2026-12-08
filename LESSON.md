# n8n in one hour: an AI agent that scores Job Miner's jobs

**Goal:** an n8n workflow that pulls new jobs from your **Job Miner** app. An **AI agent** reads each posting and scores it against your profile. The workflow writes the score back to Job Miner, where it shows as an **"AI fit 7/10"** badge on the job card. You'll export the workflow and push it to GitHub.

```
Schedule / Manual trigger
 → HTTP Request   GET Job Miner /api/jobs?status=new&unscored=1&q=...&limit=5
 → Split Out      one item per job
 → Filter         drop jobs whose location clearly excludes Kenya (no LLM cost)
 → AI Agent  ── chat model: DeepSeek
 │           ── tool: HTTP Request (reads the posting)
 │           ── output parser: structured JSON
 → IF score >= 7
      ├─ true  → HTTP Request PATCH /api/jobs/:id  {fit, status: "saved"}   (shortlist)
      └─ false → HTTP Request PATCH /api/jobs/:id  {fit}
```

Job Miner must be running at http://127.0.0.1:4321 (it's open in the Browser pane).

---

## Part 0: Core ideas (5 min, read only)

| Idea | What it means |
|---|---|
| **Workflow** | A canvas of nodes joined left to right. Each node does one job. |
| **Trigger node** | Starts the workflow, e.g. **Webhook** (an HTTP call), **Schedule** (cron) or **Manual**. Every workflow has exactly one trigger as its entry point. |
| **Items** | Data passes between nodes as a list of JSON objects called *items*. A node runs once for each item. |
| **Expressions** | `{{ $json.url }}` reads a field from the item coming in. `{{ $('Webhook').item.json.body.url }}` reads from an earlier named node. You can drag a field from the left-hand INPUT panel instead of typing it. |
| **Credentials** | API keys are stored once, encrypted, and picked from a dropdown in any node. They're never pasted into a node's settings. |
| **AI Agent node** | A LangChain-style agent. It has a **Chat Model** slot (the LLM), **Tool** slots (things it may call), an optional **Memory** slot and an **Output Parser** slot. |
| **Test vs production URL** | A webhook has a *test* URL, which only listens while you click "Listen for test event". It also has a *production* URL, which works once the workflow is **Active**. |
| **Executions** | Every run is logged with the input and output of each node. This is how you debug. |

---

## Part 1: Start n8n (5 min)

n8n is installed in `~/n8n-local`. It runs in the Claude app's Browser pane as the **n8n** server. To start it yourself later, run:

```bash
~/n8n-local/node_modules/.bin/n8n start
```

1. Open http://localhost:5678.
2. Create the local owner account. This account lives only on your Mac.
3. Skip the survey.
4. Click **Create workflow** and name it **Job Fit Agent**.

## Part 2: Add the DeepSeek credential (3 min)

1. Go to **Overview → Credentials → Create credential**, search for **DeepSeek**, and paste your own DeepSeek API key yourself.
2. Save. n8n tests the key when you save.

(If DeepSeek isn't listed, choose **OpenAI** instead and set the base URL to `https://api.deepseek.com`, using the same key.)

## Part 3: Trigger and fetch jobs (8 min)

1. Add a **Manual Trigger** (the "When clicking 'Execute workflow'" node). You'll add the schedule later.
2. Add **HTTP Request**:
   - Method **GET**, URL `http://127.0.0.1:4321/api/jobs`
   - Turn on **Send Query Parameters** and add:

     | Name | Value |
     |---|---|
     | `status` | `new` |
     | `unscored` | `1` |
     | `q` | `full stack\|software engineer\|ai engineer\|developer\|automation` |
     | `limit` | `5` |
   - Type the `q` value with plain `|` between words. There's no backslash in n8n; the backslash in the table above only exists in the raw markdown.
   - Click **Execute step**. The OUTPUT shows **one** item containing a `jobs` array.
3. Add **Split Out**, with Field To Split Out `jobs`. Execute it, and you now have **up to 5 items**, one per job. This is the key n8n idea: every node after this runs once per item.

## Part 4: Filter before spending LLM calls (5 min)

1. Add **Filter**. Set one condition:
   - Value 1 (expression): `{{ ($json.location || '').toLowerCase() }}`
   - Operator: **String → does not match regex**
   - Value 2: `united states|usa|brazil|argentina|mexico|canada|europe|uk only|germany|france|portugal|india|philippines|australia`
2. Execute it. The US-only jobs drop out, and the items that remain go to the agent.

   **Interview point:** cheap deterministic checks run before expensive LLM calls.

## Part 5: The AI Agent (15 min)

1. Add **AI Agent** after the Filter.
   - **Source for prompt:** Define below.
   - **Prompt (user message):**

     ```
     Assess this job for the candidate.
     Title: {{ $json.title }}
     Organisation: {{ $json.org }}
     Location: {{ $json.location }}
     Closes: {{ $json.deadline }}
     Summary: {{ $json.summary }}
     Posting URL: {{ $json.url }}
     ```
   - **Options → System message:** paste everything from `system-prompt.txt`.
   - Turn on **Require specific output format**.
2. **Chat Model** slot: add **DeepSeek Chat Model** with your credential and model `deepseek-chat`.
3. **Tool** slot: add **HTTP Request Tool** and set:
   - Description: `Fetches a web page. Use it to read the job posting at the given URL.`
   - Method **GET**. For the URL, click ✨ so it reads *"Defined automatically by the model"*. This is tool calling: the agent decides what to fetch.
   - Optimize response **on**, with type **Text**.
4. **Output Parser** slot: add **Structured Output Parser** → **Generate from JSON example**, and paste `output-example.json`.
5. Under **Settings**, turn on **Retry On Fail**.
6. Click **Execute step**. Open the **Logs** panel to watch each job: the tool call, the page text, then the JSON result in `output`.

## Part 6: Route and write back to Job Miner (10 min)

1. Add **IF**:
   - Condition: `{{ $json.output.score }}` · **Number → is greater than or equal to** · `7`
2. On the **true** branch, add **HTTP Request** and name it `Shortlist in Job Miner`:
   - Method **PATCH**
   - URL: `http://127.0.0.1:4321/api/jobs/{{ $('Split Out').item.json.id }}`
   - **Send Body** on, Body Content Type **JSON**, Specify Body **Using JSON**:

     ```
     {{ JSON.stringify({ status: 'saved', fit: { ...$json.output, by: 'n8n' } }) }}
     ```
3. On the **false** branch, add another **HTTP Request** named `Save score in Job Miner`. Use the same settings, but this body:

   ```
   {{ JSON.stringify({ fit: { ...$json.output, by: 'n8n' } }) }}
   ```
4. Click **Execute workflow**. Then reload Job Miner in the Browser pane, open **Jobs**, and look for the **AI fit n/10** badges. Hover over a badge to see the verdict, gaps and red flags.

   **Interview point:** `$('Split Out').item` uses n8n's *paired items*, so each result is written back to the job it came from.

## Part 7: Run it on a schedule (3 min)

1. Add a **Schedule Trigger** (every day at 07:00) and connect it to the same **HTTP Request** node. Keep the Manual Trigger for testing.
2. Toggle the workflow to **Active**. Every morning it will score up to 5 new jobs.
3. Open **Executions** to see each run, with the input and output of every node.

**Error handling (the senior-level point):**
- In the agent's **Settings**, set **Retry On Fail** to 2 tries.
- Under **Workflow settings → Error workflow**, you can point to a workflow that alerts you when anything fails.
- Mention both in the interview.

## Part 8: Export and commit (5 min)

1. Open the workflow menu (⋯) and choose **Download**. Save the file as `workflow.json` in this folder.
2. Check it holds no secrets. Credentials are referenced only by **id and name**, never the key itself. Search the file for `sk-` to make sure.
3. Then tell Claude: "commit it". Claude writes the README and makes the git commit, and you push it to GitHub.

---

## Words to use in the application (all true once you've done the steps above)

> Built an n8n automation for my job-search app: on a schedule it pulls new jobs from the app's REST API, filters them, and runs an AI agent (DeepSeek, with an HTTP tool to read each posting and a structured output parser) that scores each job against my profile, then writes the score back to the app and shortlists strong matches; versioned on GitHub.

## Likely interview questions

- **n8n vs code: when would you use each?** Use n8n for integration-heavy flows that change often and that non-developers need to read. Use code (or n8n's **Code** node) for complex logic, heavy data work or strict testing needs.
- **How do you stop an agent hallucinating?** Use tools for facts (fetch the real page), a structured output parser, low temperature, and a system prompt telling it to answer "unknown" rather than guess. Evaluate against a test set; your AfyaStock evaluation suite is exactly this.
- **Where do secrets live?** In n8n credentials, which are encrypted with `N8N_ENCRYPTION_KEY`. Exported workflows reference them only by ID.
- **How would you deploy n8n?** As a Docker container on a cloud VM or Cloud Run with Postgres as the database (not SQLite), behind HTTPS, with queue mode and workers for scale.
