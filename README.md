# AI Email Triage Agent (n8n + Gemini)

An automated email triage system built in **n8n** that watches a Gmail inbox, uses an **AI agent (Google Gemini)** to classify each incoming email, applies the right Gmail label, logs every decision to Google Sheets, drafts a reply for urgent emails, and sends an alert if anything fails.

Built as a hands-on project to learn agentic workflow automation, AI tool-calling, and production-style error handling.

---

## What it does

1. **Watches Gmail** for new incoming emails in real time (polling trigger).
2. **Classifies each email** into one of four categories using an AI agent:
   - `urgent` — time-sensitive, requires action, flags a problem/deadline
   - `personal` — casual, from friends/family
   - `newsletters` — automated notifications, promotions, subscriptions
   - `support` — professional/business-related, non-urgent
3. **Applies the matching Gmail label** automatically.
4. **Drafts a reply** (saved as a draft, never auto-sent) if the email is classified as `urgent`.
5. **Logs every processed email** — timestamp, subject, sender, label — to a Google Sheet for auditability.
6. **Sends an email alert** if any step in the workflow fails, using a dedicated error-handling workflow.

---

## Architecture

```
Gmail Trigger
     │
     ▼
 AI Agent (Google Gemini) ── classifies email into one word
     │
     ▼
  Switch node ── routes based on classification
     │
     ├── urgent      → Add Label ("urgent") + Create Draft reply
     ├── personal    → Add Label ("personal")
     ├── newsletters → Add Label ("newsletters")
     └── support     → Add Label ("support")
     │
     ▼
Append row → Google Sheets ("Email logs")
```

A separate **Error Handler** workflow is registered as this workflow's Error Workflow in n8n Settings, so any node failure triggers an automatic email alert with the error message and a link to the failed execution.

---

## Why a Switch node instead of letting the AI call tools directly?

Initially the AI agent called Gmail's "Add Label" tool directly using dynamic tool-calling (`$fromAI`). This worked for classification but was fragile in practice — Gmail's API requires internal label IDs (not display names), and getting the AI to reliably pass a correctly-typed value through a dynamic tool call added unnecessary failure points.

Refactoring to a **deterministic Switch node** — where the AI only returns a single classification word, and fixed (non-AI) Gmail nodes handle the actual API calls — made the workflow far more reliable and easier to debug, while keeping the AI in charge of the one thing it's actually needed for: understanding the email content.

---

## Tech stack

- **[n8n](https://n8n.io)** — workflow automation platform
- **Google Gemini** (`gemini-1.5-flash`) — LLM used for classification, via n8n's LangChain AI Agent node
- **Gmail API** — trigger, labeling, drafting
- **Google Sheets API** — logging

---

## Setup

1. **Gmail Trigger** — connect a Gmail account via OAuth2, set Event = `Message Received`, polling interval as needed.
2. **AI Agent** — connect a Google Gemini Chat Model credential (free tier available via [Google AI Studio](https://aistudio.google.com)). System prompt instructs the model to return exactly one classification word.
3. **Gmail labels** — create four labels in Gmail matching the categories: `urgent`, `personal`, `newsletters`, `support`.
4. **Switch node** — one rule per category, routing to a dedicated Gmail "Add Label" node with the matching label hardcoded.
5. **Create Draft node** (urgent branch only) — drafts a reply using the original thread ID.
6. **Google Sheets node** — appends a row per processed email to a sheet with columns: `Timestamp`, `Subject`, `From`, `Label`.
7. **Error Handler workflow** — a second workflow with an Error Trigger node → email notification, registered under the main workflow's Settings → Error Workflow.

---

## Lessons learned

- Gmail's simplified trigger output uses `Subject` (capital S) and `snippet` for body preview — not `subject`/`text` as the raw API docs might suggest.
- Gmail label operations need the label's **internal ID**, not its display name — even correctly-cased names are rejected.
- AI tool-calling (`$fromAI`) is powerful but adds a layer of unpredictability; for deterministic actions (like applying one of N known labels), routing logic (Switch/IF) is more robust than letting the model call the tool directly.
- Free-tier LLM APIs have real rate limits that show up quickly during iterative testing — worth switching between two provider accounts or waiting out the quota window during development.

---

## Possible next steps

- Expand categories further (e.g. split `support` into `billing` / `technical`)
- Add a weekly summary email (emails processed per category)
- Add confidence scoring from the model and flag low-confidence classifications for manual review
- Move the Gmail label ID → name mapping into a single Set node instead of hardcoding IDs in multiple places
