# Oscar Legal Practitioners: AI Virtual Legal Practice Assistant

[![n8n](https://img.shields.io/badge/orchestration-n8n-EA4B71)](https://n8n.io)
[![OpenAI](https://img.shields.io/badge/reasoning-GPT--4o-17275C)](#tech-stack)
[![Gemini](https://img.shields.io/badge/vision-Gemini-4285F4)](#tech-stack)
[![Pinecone](https://img.shields.io/badge/memory-Pinecone-C5A35C)](#tech-stack)
[![Claude](https://img.shields.io/badge/CRM-Claude--native-C5A35C)](crm-relationship-manager)
[![License](https://img.shields.io/badge/license-Apache%202.0-17275C)](LICENSE)

A Nigeria-first AI assistant for a law practice, built on n8n. It takes a lawyer's raw input (a typed instruction, a voice note, a scanned court document or a PDF), files it under the right matter, researches Nigerian law, drafts the work product, and sends it back to the lawyer for **APPROVE, REVISE or REJECT**. Nothing reaches a client without the lawyer's approval.

The repository also contains **Relationship Ledger**, a Claude-native personal CRM that plans follow-ups with professional contacts and sends the lawyer a weekly WhatsApp digest.

> **Status:** working prototype (MVP). Four of the seven planned workflows are built and included. See [Roadmap](#roadmap).

---

## At a glance

| | |
|---|---|
| **Problem** | Lawyers lose hours turning voice notes, scans and messages into organised matters, research notes and first drafts. |
| **What it does** | Transcribes and reads documents, assigns a matter ID, recalls similar past matters, researches with LawPavilion and the web, drafts the document plus a client cover email, and runs an approval loop over WhatsApp, Telegram or email. |
| **Who decides** | The lawyer. Every output waits up to 48 hours for an APPROVE, REVISE or REJECT reply. |
| **What it learns** | When the lawyer sends back a revised file, the revision is embedded in Pinecone as a learning point for future matters. |
| **Stack** | n8n · OpenAI GPT-4o and Whisper · Google Gemini · Pinecone · Airtable · Google Drive and Docs · Twilio WhatsApp · Telegram · Tavily · LawPavilion |

## How it works

```mermaid
flowchart TD
    IN["Lawyer input<br/>text, voice note, image, PDF"] --> W1
    subgraph W1["WF-01 Unified Intake"]
      R["Content router"] --> T["Whisper transcription"]
      R --> V["Gemini vision OCR"]
      R --> P["PDF / Word extraction"]
      T & V & P --> N["Normalise and aggregate"]
      N --> S["Name masking"]
    end
    W1 --> W2
    subgraph W2["WF-02 Matter Memory"]
      SIM["Similarity check in Pinecone"] -->|new| ID["Matter ID LP/YYYY/NNN<br/>Airtable record + Drive folder"]
      SIM -->|existing| UP["Update matter"]
    end
    W2 --> W3
    subgraph W3["WF-03 Master Legal Agent (GPT-4o)"]
      A["Research + drafting + client cover email"] --- M["Tool: internal memory"]
      A --- L["Tool: LawPavilion"]
      A --- WS["Tool: Tavily web search"]
    end
    W3 -->|"Google Doc + Airtable log"| W7
    subgraph W7["WF-07 Approval and Delivery"]
      Q["Review request on the same channel<br/>WhatsApp / Telegram / email"] --> D{"Lawyer decision"}
      D -->|APPROVE| F["Remove DRAFT, file in matter folder,<br/>ingest to memory"]
      D -->|REVISE| RV["Embed revision as a learning point"]
      D -->|REJECT| RJ["Delete draft, retry"]
    end
```

### Workflow files

| File | Workflow | What it does |
|---|---|---|
| [`WF-01_Unified_Intake.json`](workflows/WF-01_Unified_Intake.json) | Unified Intake | Routes input by type (audio, image, PDF or Word), transcribes with Whisper, reads images with Gemini, extracts documents, waits for bursts of messages to arrive together, masks names, and passes a clean intake package to WF-02. |
| [`WF-02_Matter_Memory.json`](workflows/WF-02_Matter_Memory.json) | Matter Memory | Embeds the intake, checks Pinecone for a similar existing matter, and either creates a new matter (ID `LP/YYYY/NNN`, Airtable record, Google Drive folder) or updates the existing one. Also ingests files dropped into the matters folder. Calls WF-03 with the context it assembled. |
| [`WF-03_Master_Agent.json`](workflows/WF-03_Master_Agent.json) | Master Legal Agent | One GPT-4o agent that researches (past matters in Pinecone, LawPavilion, Tavily), drafts the document, writes a client cover email and a short LinkedIn post that respects the Nigerian Rules of Professional Conduct. Restores masked names, creates a Google Doc and logs to Airtable. |
| [`WF-07_Approval_Delivery.json`](workflows/WF-07_Approval_Delivery.json) | Approval and Delivery | Sends the draft for review on the channel it came from, waits up to 48 hours, reads the reply with Gemini, then files the approved document, learns from a revision or deletes a rejected draft and retries. |

### Design decisions

| Decision | Why |
|---|---|
| **Lawyer approval gate on the input channel** | The lawyer reviews where they already work (WhatsApp, Telegram or email), so approval is quick and never skipped. |
| **Matter memory before reasoning** | The agent sees similar past matters and the firm's own precedents, not just the new instruction. |
| **One master agent with tools** | Research, drafting and client communication share one context, instead of three agents passing partial notes. |
| **Learning from revisions** | The lawyer's corrections are stored as embeddings, so later drafts can follow the firm's preferences. |
| **Draft labelling and audit trail** | Drafts carry a DRAFT prefix until approved, and agent actions are logged in Airtable. |

### Privacy and security

- API keys live in n8n's credentials vault, never in workflow nodes. Webhooks between workflows use header authentication.
- Before the reasoning model sees a matter, WF-01 replaces titled names (for example "Mr Ade Bello" or "Chief Okoro") with tokens such as `[PARTY_1]`, and WF-03 restores them in the final draft.
- **Current limits:** transcription and OCR receive the original file, and the masking does not yet catch untitled names, phone numbers, addresses or account numbers. Use test data, or extend the scrubber, before running real client matters.

## Relationship Ledger (Claude-native CRM)

[`crm-relationship-manager/`](crm-relationship-manager) is a personal CRM where **Claude is the runtime**: there is no server. Claude reads and writes `data/contacts.json`, creates birthday and follow-up events in Google Calendar, republishes a dashboard Artifact, and sends the lawyer (never the contacts) a Sunday WhatsApp digest through CallMeBot.

- Follow-up cadence is rule-based (`scripts/cadence.py`), set by priority, how busy the contact is and the type of relationship. No paid AI calls.
- Log a conversation by telling Claude about it in chat; `scripts/log_interaction.py` records it and schedules the next follow-up.
- Import an existing contact list from a spreadsheet with `scripts/import_sheet.py`.

The sample data uses fictional contacts. See its [README](crm-relationship-manager/README.md) and [setup guide](crm-relationship-manager/docs/setup_guide.md).

## Repository structure

```
.
├── workflows/                  # n8n workflow exports (WF-01, 02, 03, 07)
├── schemas/                    # Airtable base and Pinecone index set-up
├── docs/                       # credentials checklist, setup guide, testing guide
├── crm-relationship-manager/   # Relationship Ledger: scripts, data, dashboard, docs
└── LICENSE
```

## Quick start

1. Set up the accounts in [`docs/credentials_checklist.md`](docs/credentials_checklist.md).
2. Create the Airtable base from [`schemas/airtable_schema.md`](schemas/airtable_schema.md) and the Pinecone index from [`schemas/pinecone_config.md`](schemas/pinecone_config.md).
3. Import and activate the workflows with [`docs/setup_guide.md`](docs/setup_guide.md) (WF-07 first, WF-01 last).
4. Replace the placeholders `<AIRTABLE_BASE_ID>`, `<AIRTABLE_MATTERS_TABLE_ID>` and `<MATTERS_DRIVE_FOLDER_ID>` with your own, or re-select the resources in each node.
5. Run the scenarios in [`docs/testing_guide.md`](docs/testing_guide.md).

## Roadmap

- [ ] Stronger PII masking (untitled names, phone numbers, addresses, account numbers) before any model call
- [ ] Separate Research (WF-04), Drafting (WF-05) and CRM newsletter (WF-06) agents
- [ ] WhatsApp and Telegram intake (currently a web form)
- [ ] Multi-lawyer, role-based access
- [ ] Conflict of interest checker
- [ ] NigeriaLII integration and a matter analytics dashboard

## About the author

Built by **Oscar Ogbodo**, a Nigeria-qualified lawyer who builds AI agents and automations with n8n and Claude. More of my work: [Claude skills and plugins portfolio](https://github.com/ogbodoscar-cell/Claude-skills-portfolio) · [DealHQ Workflows](https://github.com/ogbodoscar-cell/DealHQ-Workflows).

## License

[Apache License 2.0](LICENSE). Outputs are drafts for review by a qualified legal practitioner and are not legal advice.
