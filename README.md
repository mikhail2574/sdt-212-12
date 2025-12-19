# Inbox Triage Copilot (Make.com AI Agent Workflow)

**Goal:** Turn incoming Gmail messages into structured decisions using **Make AI Agents** and automatically execute the next step in real apps:

- label the email in Gmail,
- optionally create a Notion task,
- optionally notify a Slack channel.

---

## 1) Chosen Scenario (Agent Context + Use Case)

- **Agent Context:** Gmail (incoming email)
- **Use Case:** AI triage → decide **(label / create task / notify)**

Agent decisions are produced as **structured output** (Make schema), so downstream modules can branch reliably.

---

## 2) Architecture (High Level)

Trigger (Gmail: Watch emails)
→ AI Agent (Make AI Agents: Run an agent)
→ Router (branch by `gmail_label` + flags)
→ Actions:

- Gmail: Modify labels
- Notion: Create a database item
- Slack: Post a message
  → Fallback (error handler): label as NeedsReview + notify Slack

Workflow diagram and table live in: `docs/screenshots/workflow.md`.

---

See the step-by-step build guide in `docs/workflow.md`:

- required modules,
- exact field mappings,
- router filters,
- error handling.

Prompts and output schema are in `prompts/agent_prompt.md`.

---

## 3) Evidence required for grading

- screenshots: `docs/screenshots/`
- exported blueprint: make/ folder or the whole schema link in the report.pdf
- demo link (in report.pdf)

---

## License

MIT
