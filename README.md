# n8n 2027 API Sunset Self-Auditor & Persist-First Webhook DLQ (Free Open-Source Templates)

> **Diagnostic-First Positioning (Free Scanner -> Paid Complete Remediation):** This open-source repository and the 1-click Apify preview diagnose and flag your 2027 API sunset risks in seconds. For complete production remediation — **full 201-rule offline DB, automated batch patch-diff CLI, n8n/Make migration playbooks ($29)**, or **48h Done-For-You async migration ($149–$249, zero calls)** — upgrade via [itch.io ($29 Pro Pack)](https://jintaoauto.itch.io/api-sunset-2027-migration-pack?utm_source=github&utm_medium=readme&utm_campaign=diagnostic_paywall) or [Contra ($149–$249 Async)](https://contra.com/w/w_wa_m1lqs6cs?utm_source=github&utm_medium=readme&utm_campaign=diagnostic_paywall).


[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-jintao818-n8n-2027-api-sunset-auditor-2e0ea764/badge.svg)](https://www.tensorblock.co/mcp/servers/github-jintao818-n8n-2027-api-sunset-auditor-2e0ea764)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![MCP Server](https://img.shields.io/badge/MCP-Streamable%20HTTP-blue.svg)](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
[![Apify Store](https://img.shields.io/badge/Apify%20Store-Try%20Pre--Filled%20Demo-00A88F.svg)](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
[![Pricing](https://img.shields.io/badge/Pricing-%240.005%E2%80%93%240.01%2Fcall%20PPE-orange.svg)](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
[![itch.io Offline Pack](https://img.shields.io/badge/Offline%20Pack-201%20Rules%20%2429-FA5C5C.svg)](https://jintaoauto.itch.io/api-sunset-2027-migration-pack)

Two drop-in, zero-upload n8n workflow templates + a 40-rule sample deprecation dataset built for teams preparing production automations before the **Jan–Feb 2027 OpenAI, Meta Graph API v21.0, and Google Workspace MCP shutdown wave**.

> **1-Click Pre-Filled Cloud Tryout (Zero Setup):** Click **[Try for Free on Apify Store](https://apify.com/jintao/api-sunset-2027-auditor-mcp)** and hit **Start** — a pre-filled sample payload scans all 201 rules across 27 providers in ~3 seconds. Pay-Per-Event only (`$0.005–$0.01/call`, no monthly subscription).


## Zero-Config 1-Click Cloud Demo & Fast-Track Upgrade Ladder

| Option | Setup Time | What You Get | Cost | Direct Link |
| :--- | :---: | :--- | :---: | :--- |
| **1-Click Cloud Demo (Apify Store)** | **0 sec (Pre-filled)** | Field #1 pre-filled with 4 live 2027 sunsetting APIs (`gpt-4o`, `whisper-1`, `tts-1`, `graph.facebook.com/v21.0`) — just click **Start** | **~$0.03/run** (covered ~160x by Apify's free `$5/mo` credit) | [Run 1-Click Demo on Apify](https://apify.com/jintao/api-sunset-2027-auditor-mcp?utm_source=github&utm_medium=readme&utm_campaign=zero_config_sync) |
| **Offline Pro Migration Pack + Browser Scanner** | **60 sec (Zero Upload)** | Free in-browser local scanner + full **201-rule 2027 DB**, auto-patch diff CLI, n8n/Make migration playbooks | **$29 one-time** | [Open Scanner & $29 Pack on itch.io](https://jintaoauto.itch.io/api-sunset-2027-migration-pack?utm_source=github&utm_medium=readme&utm_campaign=zero_config_sync) |
| **Done-For-You 48h Async Migration** | **Zero calls** | Full workflow diffing, replacement model patching & regression test report delivered via Contra escrow | **$249 fixed** | [Book 48h Async Migration on Contra](https://contra.com/w/w_wa_m1lqs6cs?utm_source=github&utm_medium=readme&utm_campaign=zero_config_sync) |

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

## Live Cloud MCP Server (Cursor, Claude Desktop & n8n · Pay-Per-Event)

Want automated CI/CD or AI-agent audits across **all 201 rules / 27 providers** (`OpenAI`, `Meta Graph API`, `Anthropic`, `Gemini`, `Google Workspace MCP`, `Stripe`, `Shopify`, `n8n`, `Make`, `AWS Bedrock`, `Azure OpenAI`, etc.) without maintaining local datasets?

- **Apify Store (Live · Pay-Per-Event Active):** [2027 AI API & SaaS Sunset Auditor Cloud MCP](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
- **Standby Streamable HTTP `/mcp` Endpoint:** `https://jintao--api-sunset-2027-auditor-mcp.apify.actor/mcp`
- **Transparent Usage Pricing (No Subscription):** `$0.02` Standard Actor start (not charged on Standby `/mcp` calls), `$0.01` per `audit_2027_api_sunsets` scan, `$0.005` per `lookup_api_deprecation` or `list_upcoming_sunsets` lookup. Invalid inputs never charged.

### Connect in Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "api-sunset-2027-auditor": {
      "url": "https://jintao--api-sunset-2027-auditor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_APIFY_TOKEN>"
      }
    }
  }
}
```

### Connect in n8n (`MCP Client Tool` Node)

1. Set **Endpoint** to `https://jintao--api-sunset-2027-auditor-mcp.apify.actor/mcp`.
2. Add **Header Auth**: `Authorization: Bearer <YOUR_APIFY_TOKEN>`.
3. Call `audit_2027_api_sunsets` weekly with your exported workflow JSON, model list, or public GitHub repo URL to alert Slack/Email before Jan–Feb 2027 breaking cutoffs.

## Free Open-Source Edition vs. Cloud MCP vs. Offline Pack & Managed Rescue

| Capability | Free Open-Source Repo (Here) | Cloud MCP on Apify (`$0.005–$0.01`/call) | Full Offline Pack (`$29` One-Time) | Done-For-You 48h Rescue (`$249` Flat) |
| :--- | :---: | :---: | :---: | :---: |
| n8n Self-Auditor & Webhook DLQ JSONs | Included (MIT) | — | Included | Installed & Tested on Your Workflows |
| Sunset & Pricing Rules Coverage | Top 40 Sample Rules | **Full 201 Rules / 27 Providers** | **Full 201 Rules / 27 Providers (JSON/CSV/SQLite)** | Full Multi-Vendor Audit |
| AI Agent / CI Automation (`/mcp`) | — | **Standby Streamable HTTP `/mcp` + GitHub Repo Scan** | Offline Browser Scanner + Python CLI Auto-Patch | Executed for Up to 10 Production Workflows |
| Meta Graph v21 -> v22 WhatsApp Checklist | — | Returned in Findings | **Included** | Migrated + Verified End-to-End |
| Delivery Mode | Self-Serve GitHub | Instant Cloud API/MCP | Instant Offline Download | **100% Async Text + Demo Verification (Zero Calls)** |

## Links & Next Steps

- **Run Live Cloud MCP / Apify Actor (`$0.005–$0.01` Pay-Per-Event):** [https://apify.com/jintao/api-sunset-2027-auditor-mcp](https://apify.com/jintao/api-sunset-2027-auditor-mcp)
- **Try the Zero-Upload Browser Scanner & Full 201-Rule Offline Pack (`$29` One-Time):** [2027 AI API & SaaS Sunset Migration Pack on itch.io](https://jintaoauto.itch.io/api-sunset-2027-migration-pack)
- **Want Us to Audit & Migrate Up to 10 n8n Workflows in 48h (`$249` Flat, 0% Escrow Fee, Zero Meetings):** [n8n 2027 API Sunset & Webhook Rescue Sprint on Contra](https://contra.com/s/E2NXgvQ3-n8n-2027-api-sunset-and-webhook-rescue-sprint-48h-async?r=w_wa_m1lqs6cs)
