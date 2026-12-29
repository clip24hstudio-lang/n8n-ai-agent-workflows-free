# Free n8n AI Agent Workflows & Templates (n8n Workflow JSON, OpenAI n8n, AI Automation)

**4 free, importable n8n workflow templates for AI automation: invoice extraction, inbound lead qualification, support email triage, and meeting notes to action items. Built with native n8n AI Agent nodes, OpenAI (`gpt-4.1-mini`), Structured Output Parsers, Google Sheets, Gmail and Slack.**

[![n8n](https://img.shields.io/badge/n8n-v1.70%2B-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4.1--mini-412991?logo=openai&logoColor=white)](https://platform.openai.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Free n8n Templates](https://img.shields.io/badge/Free-4%20n8n%20Workflow%20Templates-2ea44f)](workflows/)

> ### ⭐ These 4 workflows are free samples
>
> They are starter versions, free to use under the MIT license. If you want the full production pack, **AI Agency & Business Ops OS** adds the deeper, production-ready versions plus 4 more workflows:
>
> - **8 production n8n AI Agent workflows:** AI Lead Enrichment & ICP Qualifier, AI Invoice & Receipt Auto-Extractor (with math-reconciliation check), AI Customer Support Triage & Draft-Reply Agent, 1-to-5 Content Repurposing Pipeline, AI Meeting Notes → Action Items & Follow-Up, AI Competitor Website & Pricing Change Monitor, Automated Client Onboarding Pipeline, and AI Daily Executive Briefing Agent
> - **PDF Setup Guide** (import steps, credential & OAuth scope matrix, OpenAI cost per 1,000 runs, sheet header cheatsheets, troubleshooting)
> - **System Prompts & JSON Schema Library** (`SYSTEM_PROMPTS_LIBRARY.md`) with all 8 prompts and schemas
> - **Commercial & client-use license**
>
> 🎁 **Launch promo: use code `NEWYEAR40` for 40% off, until 31 Dec 2026, 23:59 (Bangkok time, UTC+7).**
>
> - **Get the full 8-workflow pack:** [AI Agency & Business Ops OS](https://n8nopsstudio.gumroad.com/l/ai-agency-ops-n8n-os) ($39, **$23.40 with `NEWYEAR40`**)
> - **Claude Code & Cursor skills:** [AI Operator Skill OS — 12 production SKILL.md agents](https://n8nopsstudio.gumroad.com/l/ai-operator-skill-os) ($49, **$29.40 with `NEWYEAR40`**)
> - ▶️ **Watch the walkthrough:** [30-node AI lead qualification engine on YouTube](https://youtu.be/2jXPGhpMMD0)
> - 📥 **Prefer email delivery?** [Free n8n AI Agent Starter Kit (4 Workflows + Setup Guide)](https://n8nopsstudio.gumroad.com/l/free-n8n-ai-starter-kit)

If you are looking for a practical **n8n workflow** to copy instead of starting from a blank canvas, these **n8n templates** are small, readable **n8n AI agent** builds for everyday business operations. Each one is a single JSON file you can import, with color-coded setup notes on the canvas. The same operating playbooks are also available as **Claude Code skills** and **Cursor skills** in the AI Operator Skill OS (see below).

- **Importable JSON:** 4 workflows in [`workflows/`](workflows/)
- **Built-in nodes only:** no community nodes, works on n8n Cloud and self-hosted n8n v1.70+
- **Structured output:** every AI step uses a Structured Output Parser with a strict JSON Schema, so downstream nodes get typed fields instead of free text
- **Human-in-the-loop:** the support and meeting workflows save Gmail **drafts** and never send email automatically
- **No secrets included:** you connect your own credentials after import; sheet and channel IDs are placeholders such as `YOUR_GOOGLE_SHEET_ID`

## The 4 free n8n AI workflows

| # | Workflow (JSON) | What it automates | Trigger | Apps & credentials | Nodes |
| --- | --- | --- | --- | --- | --- |
| 01 | [`01-ai-invoice-pdf-extractor.json`](workflows/01-ai-invoice-pdf-extractor.json) | Reads PDF invoices from Gmail, extracts vendor, invoice number, ISO date, currency, total and category with OpenAI, appends one row per invoice to Google Sheets | Gmail Trigger | Gmail OAuth2, OpenAI API, Google Sheets OAuth2 | 10 (6 + 4 notes) |
| 02 | [`02-ai-lead-qualifier-slack.json`](workflows/02-ai-lead-qualifier-slack.json) | Takes an inbound lead from a form webhook, reads the company website, scores ICP fit 0-100 with OpenAI, logs every lead to a Google Sheets CRM, alerts Slack when the score is 75+ | Webhook (POST) | OpenAI API, Google Sheets OAuth2, Slack OAuth2 | 15 (11 + 4 notes) |
| 03 | [`03-ai-support-email-triage.json`](workflows/03-ai-support-email-triage.json) | Triages unread support email in Gmail, looks up an FAQ knowledge base in Google Sheets, classifies category, urgency and sentiment, saves a threaded Gmail draft, escalates HIGH urgency to Slack | Gmail Trigger | Gmail OAuth2, OpenAI API, Google Sheets OAuth2, Slack OAuth2 | 12 (8 + 4 notes) |
| 04 | [`04-ai-meeting-notes-action-tracker.json`](workflows/04-ai-meeting-notes-action-tracker.json) | Receives a meeting transcript (Fireflies, Fathom, tl;dv, Otter or Zapier), extracts decisions, blockers and owner-assigned action items into Google Sheets, saves a follow-up recap as a Gmail draft | Webhook (POST) | OpenAI API, Google Sheets OAuth2, Gmail OAuth2 | 12 (8 + 4 notes) |

## Import any workflow in 3 steps

1. **Import the file.** Download the JSON you want from [`workflows/`](workflows/). In n8n, open a new workflow, click the **⋯** menu (top right) → **Import from File**, and select it. You can also open the raw JSON, copy it, and paste it onto the canvas.
2. **Connect your credentials.** Open each node that shows a credential warning and select your own OpenAI API key, Google Sheets / Gmail OAuth2, or Slack OAuth2 credential, as listed in the table above. Then replace every placeholder (`YOUR_GOOGLE_SHEET_ID`, `YOUR_KB_GOOGLE_SHEET_ID`, `YOUR_SLACK_CHANNEL_ID`, `YOUR_SUPPORT_SLACK_CHANNEL_ID`) with your real IDs. The setup sticky note inside each workflow lists the exact sheet tab names and column headers.
3. **Test, then activate.** Send one sample input (a PDF invoice email, a test webhook payload, a support email, or a sample transcript), run the workflow once, check the Google Sheets row, Slack message or Gmail draft it produced, and only then activate it.

## Workflow notes

### 01 · AI Invoice PDF Extractor → Google Sheets

`Gmail PDF Trigger` polls for emails matching `has:attachment filename:pdf invoice`, `Extract PDF Text` reads the PDF text, the `AI Invoice Parser Agent` (`gpt-4.1-mini`, temperature `0.1`) extracts 6 fields enforced by `Starter JSON Parser`, and `Log to Google Sheets` appends them to a tab named `Invoices`.

Create the `Invoices` tab with this header row: `Date_Logged | Vendor | Invoice_Number | Invoice_Date | Currency | Total | Category`

- Cost is about **$0.0013 per invoice** (~$1.30 per 1,000 invoices) with `gpt-4.1-mini`.
- Scanned or photographed PDFs have no text layer and need OCR first.
- If an email can carry several PDFs, check whether the invoice is `attachment_0`.

### 02 · AI Inbound Lead Qualifier → Google Sheets CRM + Slack

`Inbound Lead Webhook` → `Normalize Lead Input` → `Fetch Company Website` → `Extract Page Text` → `Clean & Truncate Text` → `AI ICP Qualifier Agent` + `ICP Output Parser` → `Append Lead to CRM Sheet` → `IF Hot Lead (Score >= 75)` → `Send Slack Hot-Lead Alert`.

- Point your form (Typeform, Tally, Webflow, or a CRM webhook) at the Production URL with HTTP POST. Expected body fields: `name`, `email`, `role`, `website`, `message`.
- `CRM_Leads` tab columns: `Timestamp, Lead_Name, Email, Website, Company, Industry, Stage, ICP_Score, Tier, Summary, Recommended_Opener`.
- **Before production:** the webhook has no authentication in this starter. Add Header Auth on the Webhook node, and validate the `website` value before fetching it, so strangers cannot trigger OpenAI runs or make your instance fetch internal URLs.

### 03 · AI Support Email Triage → Threaded Gmail Draft + Slack

`Gmail Support Trigger` → `AI Support Triage Agent` (with the `FAQ Knowledge Base Tool` reading Google Sheets) + `Support Triage Parser` → `Switch by Urgency` → `Escalate High-Priority Ticket to Slack` / `Create Threaded Gmail Draft`.

- The trigger polls for `is:unread -from:me`; narrow it with a label such as `is:unread label:support -from:me`.
- `FAQ_KB` tab columns: `Topic, Question, Official_Answer, Escalation_Rule`. Add real policy rows before testing.
- Draft-only by design: a person reviews and sends every reply.

### 04 · AI Meeting Notes → Action Items + Follow-Up Draft

`Meeting Transcript Webhook` → `Normalize Transcript` → `AI Chief of Staff Agent` + `Meeting Output Parser` → `Split Out Action Items` → `Append Action Items to Google Sheets`, and in parallel `Create Client Recap Gmail Draft`.

- POST a JSON body with `title`, `attendees`, `attendee_emails` and `transcript` (`meeting_title` and `transcript_text` are also accepted).
- `Action_Items` tab columns: `Created_At, Meeting, Task, Owner, Due_Date, Priority, Status`.
- **Before production:** add authentication to the webhook, as with workflow 02.

## Free templates vs. the full kits

| | **This repo (free)** | **AI Agency & Business Ops OS** | **AI Operator Skill OS** |
| --- | --- | --- | --- |
| Format | 4 n8n workflow JSON files | 8 production n8n AI Agent workflows | 12 production `SKILL.md` agents for Claude Code & Cursor |
| Scope | Invoice extraction, lead qualification, support triage, meeting notes (starter versions) | Adds content repurposing, competitor monitoring, client onboarding, daily executive briefing, plus deeper versions (for example invoice math checks, `needs_human_review` flags, Slack finance alerts) | Reusable agent skills with instructions, output schemas and guardrails for Claude Code and Cursor |
| Docs | This README + sticky notes in each workflow | PDF Setup Guide + System Prompts Library | Included in the bundle |
| Price | Free (MIT) | $39 one-time, **$23.40 with code `NEWYEAR40`** (40% off until 31 Dec 2026) | $49 one-time, **$29.40 with code `NEWYEAR40`** (40% off until 31 Dec 2026) |

### Get the full kits

- **[AI Agency & Business Ops OS — 8 Production n8n AI Agent Workflows](https://n8nopsstudio.gumroad.com/l/ai-agency-ops-n8n-os)**: $39, or **$23.40 with code `NEWYEAR40`** (40% off) at checkout.
- **[The AI Operator Skill OS — 12 Production SKILL.md Agents for Claude Code & Cursor](https://n8nopsstudio.gumroad.com/l/ai-operator-skill-os)**: $49, or **$29.40 with code `NEWYEAR40`** (40% off) at checkout.

### Want more than the free samples?

The 4 workflows above are free samples. **Get the full 8-workflow pack** on Gumroad: [AI Agency & Business Ops OS](https://n8nopsstudio.gumroad.com/l/ai-agency-ops-n8n-os). Use code **`NEWYEAR40`** for **40% off until 31 Dec 2026, 23:59 (Bangkok time, UTC+7)**. The same code gives 40% off [AI Operator Skill OS](https://n8nopsstudio.gumroad.com/l/ai-operator-skill-os).

- ▶️ See the 30-node AI lead qualification engine built step by step: [YouTube walkthrough](https://youtu.be/2jXPGhpMMD0)
- 📥 Get these 4 free workflows plus a setup guide by email: [Free n8n AI Agent Starter Kit](https://n8nopsstudio.gumroad.com/l/free-n8n-ai-starter-kit)

## Keywords

n8n workflow · n8n workflows · n8n AI agent · n8n templates · n8n template JSON · AI automation · OpenAI n8n · n8n Google Sheets · n8n Gmail automation · invoice extraction · lead qualification · support email triage · meeting notes action items · Claude Code skills · Cursor skills · SKILL.md

## License

[MIT](LICENSE) © 2026 n8n Ops Studio. n8n and OpenAI are trademarks of their respective owners; this project is not affiliated with either.
