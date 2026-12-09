# n8n 2027 API Sunset Self-Auditor & Persist-First Webhook DLQ (Free Open-Source Templates)

Two drop-in, zero-upload n8n workflow templates + a 40-rule sample deprecation dataset built for teams preparing production automations before the **Jan–Feb 2027 OpenAI, Meta Graph API v21.0, and Google Workspace MCP shutdown wave**.

## What Is Included (100% Free, MIT Licensed)

1. **`workflows/n8n_2027_sunset_self_auditor_free.json`**
   - Import directly into your own n8n instance.
   - Scans exported workflow JSONs (or your local n8n API workflow list) completely inside your instance—**zero external uploads, zero API keys leaked**.
   - Flags imminent Jan–Feb 2027 breaking IDs:
     - `2027-01-06`: OpenAI `tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`
     - `2027-01-14`: OpenAI `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`
     - `2027-01-20`: OpenAI `gpt-realtime`, `gpt-audio`
     - `2027-01-21`: Meta Graph API `v21.0` (WhatsApp / IG / Messenger nodes)
     - `2027-02-01`: Google Workspace MCP overage billing (`$0.005`/call)
     - `2027-02-26`: OpenAI `whisper-1`, `gpt-4o-transcribe`
2. **`workflows/n8n_persist_first_webhook_dlq_free.json`**
   - Production-hardened **Persist-First Webhook & Dead-Letter Queue (DLQ)** starter template.
   - Solves silent webhook drops (Stripe/Shopify/WhatsApp retries timing out when downstream LLM or HTTP nodes stall) by persisting raw payloads first, returning `200 OK` fast, and routing failures to a replayable DLQ + alert hook.
3. **`rules/sample_rules_top40.json`**
   - Curated sample of **40 high-impact 2027 sunset & billing rules** with official source references and recommended replacement IDs.

## Quick Start (2 Minutes)

1. Download or clone this repository.
2. In n8n, go to **Workflows -> Import from File** and select `workflows/n8n_2027_sunset_self_auditor_free.json`.
3. Paste your exported workflow JSON into the input node (or connect your internal n8n API node) and click **Execute Workflow**.
4. Review the structured risk table showing every affected node, sunset date, and replacement target.

## Free Open-Source Edition vs. Full 2027 Migration Pack & Managed Rescue

| Capability | Free Open-Source Repo (Here) | Full 2027 Migration Pack ($29 One-Time) | Done-For-You 48h Rescue Sprint ($249 Flat) |
| :--- | :---: | :---: | :---: |
| n8n Self-Auditor & Webhook DLQ JSONs | Included (MIT) | Included | Installed & Tested on Your Workflows |
| Sunset & Pricing Rules Coverage | Top 40 Sample Rules | **Full 201 Rules / 27 Providers (JSON/CSV/SQLite)** | Full Multi-Vendor Audit |
| Offline Browser Scanner + Python Batch CLI | — | **Included (Auto-Patch Safe Diff Generator)** | Executed for Up to 10 Production Workflows |
| Meta Graph v21 -> v22 WhatsApp Checklist | — | **Included** | Migrated + Verified End-to-End |
| Delivery Mode | Self-Serve GitHub | Instant Offline Download | **100% Async Text + Loom Verification (Zero Calls)** |

## Need Full 27-Provider Coverage, Cloud MCP, or Done-For-You Migration?

- **Try the Zero-Upload Browser Scanner & Full 201-Rule Offline Pack ($29):** [2027 AI API & SaaS Sunset Migration Pack on itch.io](https://jintaoauto.itch.io/api-sunset-2027-migration-pack)
- **Automated CI / AI Agent Checks (Apify MCP):** [Jintao Apify Cloud MCP Tools](https://apify.com/Jintao)
- **Want Us to Audit & Migrate Up to 10 n8n Workflows in 48h ($249 Flat, 0% Escrow Fee, Zero Meetings):** [n8n 2027 API Sunset & Webhook Rescue Sprint on Contra](https://contra.com/s/E2NXgvQ3-n8n-2027-api-sunset-and-webhook-rescue-sprint-48h-async?r=w_wa_m1lqs6cs)
