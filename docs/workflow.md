# Workflow Design

## Workflow Table (required deliverable)

| Component | Module (Make.com)                   | Purpose                                | Inputs                                           | Outputs                                                        |
| --------- | ----------------------------------- | -------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------- |
| Trigger   | **Gmail → Watch emails**            | Start on new inbound email             | query: `in:inbox -label:AI/Processed` (optional) | messageId, threadId, from, subject, snippet, body              |
| AI Agent  | **Make AI Agents → Run an agent**   | Summarize + decide what to do next     | email metadata + short body                      | `gmail_label`, `notion_create`, `slack_notify`, `summary`, ... |
| Router    | **Router + filters**                | Branch by agent decision               | agent output                                     | route selection                                                |
| Action A  | **Gmail → Modify labels**           | Apply label based on agent             | messageId + label                                | updated labels                                                 |
| Action B  | **Notion → Create a database item** | Create a task if needed                | mapped fields                                    | notion page                                                    |
| Action C  | **Slack → Post a message**          | Notify channel if needed               | slack_message                                    | posted message                                                 |
| Fallback  | **Error handler + Slack/Gmail**     | If agent fails, route to manual review | error + email info                               | alert + `AI/Error` label                                       |

---

## Diagram (Mermaid)

```mermaid
flowchart LR
  A[Gmail: Watch emails] --> B[AI Agent: Run an agent]
  B --> C{Router: gmail_label / flags}
  C -->|Urgent| D[Gmail: Label AI/Urgent]
  D --> E[Notion: Create Task]
  E --> F[Slack: Post Alert]

  C -->|Newsletter| G[Gmail: Label AI/Newsletter]
  G --> H[Notion: Create Reading Item (optional)]

  C -->|Review| I[Gmail: Label AI/Review]

  B -. error handler .-> J[Gmail: Label AI/Error]
  B -. error handler .-> K[Slack: Post to #ai-agent-errors]
```

---

## Build Guide (step-by-step)

### Step 0 — Create agent (recommended)

1. In Make.com: **AI by Make → AI Agents configuration**
2. Create agent name: **Inbox Triage Copilot**
3. Paste **System Prompt** from `prompts/agent_prompt.md`
4. (Optional) Add a short **context file**: your company rules / triage policy.

> Why: agent is reusable across scenarios and you can test it in Make's “Testing & training” UI.

### Step 1 — Trigger

Add module:

- **Gmail → Watch emails**

Settings:

- Folder / label: `INBOX` (or query)
- Choose: include `Subject`, `From`, `Snippet`, and plain text body if possible.

Tip: Keep body short (truncate to first ~4000 chars). Long email bodies blow up token usage.

### Step 2 — AI Agent module

Add:

- **Make AI Agents → Run an agent**

Configure:

- Agent: _Inbox Triage Copilot_
- Thread ID: map Gmail `threadId` (keeps memory per email thread) or leave empty for stateless.
- Messages: provide a single **user** message built from the template in `prompts/agent_prompt.md`.
- Output Schema: choose **Make schema** and paste the schema structure from `prompts/agent_prompt.md`.

### Step 3 — Router + branches

Add a **Router** after the agent.

Filters (case-insensitive):

- **Urgent branch:** `gmail_label` equals `URGENT` (or `AI/Urgent`) OR `slack_notify` is true
- **Newsletter branch:** `gmail_label` equals `NEWSLETTER`
- **Default branch:** everything else → manual review label

### Step 4 — Actions

**Urgent branch:**

1. Gmail → Modify labels

   - Add label: `AI/Urgent`

2. Notion → Create a database item

   - Database: Tasks
   - Map fields from agent output (title, due date, summary) + Gmail metadata.

3. Slack → Post a message
   - Channel: `#inbox-triage`
   - Text: `slack_message`

**Newsletter branch:**

1. Gmail → Modify labels → `AI/Newsletter`
2. Notion → Create a database item (optional) as reading list

**Default / Review:**

1. Gmail → Modify labels → `AI/Review`

### Step 5 — Error handling (required)

On the **AI Agent** module:

- add an **Error handler** route:
  - Gmail → Modify labels → `AI/Error`
  - Slack → Post to `#ai-agent-errors` with the email subject + link + error text.

### Step 6 — First successful run + screenshots

Run once, send yourself 2–3 test emails from `samples/test_emails.md`.

Capture:

- scenario canvas screenshot
- successful execution log screenshot
- AI Agent output screenshot (showing structured fields)

### Step 7 — Export blueprint

In scenario editor: three dots (⋮) → **Export blueprint** → save JSON into `make/blueprint.json`.
