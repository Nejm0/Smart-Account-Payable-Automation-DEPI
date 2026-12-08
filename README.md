# Smart Account Payable Automation

> **Digital Egypt Pioneers Initiative (DEPI) · Capstone Project Deliverable**  
> **End-to-End n8n Solution Architecture, Node-Level Specifications, Failure Catalogue, and Operations Manual**

![n8n Workflows](https://img.shields.io/badge/n8n_Workflows-5-orange?style=flat-square)
![Nodes Documented](https://img.shields.io/badge/Nodes_Documented-48-blue?style=flat-square)
![AI Components](https://img.shields.io/badge/AI_Components-3-purple?style=flat-square)
![Fix Guides](https://img.shields.io/badge/Fix_Guides-T--01_to_T--16-red?style=flat-square)
![Test Scenarios](https://img.shields.io/badge/Test_Scenarios-10-green?style=flat-square)

| Attribute | Details |
| :--- | :--- |
| **Project** | Smart Account Payable Automation |
| **Program / Track** | Agentic AI Course (AI and Automation Program — Advanced Level) |
| **Author** | Group B |
| **Date** | 05/12/2026 |
| **Version** | 1.0 |
| **Audience** | DEPI Evaluators (Technical and Non-Technical) |

---

## How One Invoice Travels Through the System

```mermaid
flowchart LR
    S1["1. Gmail<br/>(1-min poll)"] --> S2["2. Archive<br/>(Google Drive)"]
    S2 --> S3["3. OCR<br/>(Gemini Vision)"]
    S3 --> S4["4. Mask PII<br/>(IBAN · SWIFT)"]
    S4 --> S5["5. Extract<br/>(Gemini + Schema)"]
    S5 --> S6["6. Validate<br/>(Math · Duplicates)"]
    S6 --> S7["7. Approve<br/>(Slack HITL)"]
    S7 --> S8["8. Ledger<br/>(Google Sheets)"]
```

---

## Table of Contents

- [01 · Document Control](#01--document-control)
- [02 · Executive Summary](#02--executive-summary)
- [03 · Problem Statement and Objectives](#03--problem-statement-and-objectives)
- [04 · Scope, Assumptions, and Constraints](#04--scope-assumptions-and-constraints)
- [05 · Solution Overview and Architecture](#05--solution-overview-and-architecture)
- [06 · Detailed Workflow Walkthrough](#06--detailed-workflow-walkthrough)
  - [6.1 Stage-by-Stage Walkthrough & Branching Paths](#61-stage-by-stage-walkthrough--branching-paths)
  - [6.2 Complete Node Inventory & Failure Matrix (All 48 Nodes)](#62-complete-node-inventory--failure-matrix-all-48-nodes)
  - [6.3 Critical Node Deep-Dive Breakdowns](#63-critical-node-deep-dive-breakdowns)
  - [6.4 Shared Troubleshooting Catalogue (T-01 – T-16)](#64-shared-troubleshooting-catalogue-t-01--t-16)
- [07 · AI / Agent Design](#07--ai--agent-design)
- [08 · Integrations and Credentials Inventory](#08--integrations-and-credentials-inventory)
- [09 · Data Model](#09--data-model)
- [10 · Error Handling, Logging, and Security](#10--error-handling-logging-and-security)
- [11 · Setup and Deployment Guide](#11--setup-and-deployment-guide)
- [12 · Testing Plan and Results](#12--testing-plan-and-results)
- [13 · User Guide, Maintenance, and FAQ](#13--user-guide-maintenance-and-faq)
- [14 · Limitations and Future Enhancements](#14--limitations-and-future-enhancements)
- [15 · Appendices](#15--appendices)

---

## 01 · Document Control

[↑ Back to Contents](#table-of-contents)

| Field | Value |
| :--- | :--- |
| **Project Name** | Smart Account Payable Automation |
| **Program / Track Name** | Agentic AI Course (AI and Automation Program — Advanced Level) |
| **Author** | Group B |
| **Date** | 05/12/2026 |
| **Document Version** | 1.0 |
| **Workflow JSON Artifacts** | 5 Active n8n Workflows (`NYyVZNoHSpjuns2q`, `yRLlkjxVf0NaAUlJ`, `SCRzgYBcgWQhUkSw`, `mK1LocCMjXnX0aGq`, `9o2rzdI9Cd3vJUp1`) |
| **Target Audience** | DEPI Evaluators (Technical and Non-Technical) |

### Version History

| Version | Date | Author | Change Description |
| :--- | :--- | :--- | :--- |
| `1.0` | 05/12/2026 | Group B | Initial client-ready release generated strictly from exported n8n workflow JSON files (`01` through `05`), including full 48-node failure matrix, critical node breakdowns, and troubleshooting catalogue. |

### How to Read This Document

* **DEPI Evaluator:** Start with sections [02](#02--executive-summary), [03](#03--problem-statement-and-objectives), and [05](#05--solution-overview-and-architecture) for the big picture, then [12](#12--testing-plan-and-results) for test evidence and [14](#14--limitations-and-future-enhancements) for limitations.
* **Engineer:** Go to section [06](#06--detailed-workflow-walkthrough) for node-level specs, [07](#07--ai--agent-design) for AI design, [09](#09--data-model) for the data model, and [10](#10--error-handling-logging-and-security) for security.
* **Operator:** Use sections [11](#11--setup-and-deployment-guide) (setup) and [13](#13--user-guide-maintenance-and-faq) (daily use and FAQ). Look up any T-code in section [6.4](#64-shared-troubleshooting-catalogue-t-01--t-16).

### Legend

* **`TESTED`**: Failure mode was reproduced during testing.
* **`ANTICIPATED`**: Realistic failure based on the node configuration.
* **`T-01` – `T-16`**: Reference ID to the fix in the [Troubleshooting Catalogue (6.4)](#64-shared-troubleshooting-catalogue-t-01--t-16).
* `` `nodeName` ``: Node, setting, or value as it appears in n8n.

---

## 02 · Executive Summary

[↑ Back to Contents](#table-of-contents)

The **Smart Account Payable Automation** system is an end-to-end, AI-assisted workflow architecture implemented in **n8n** to automate the ingestion, optical character recognition (OCR), structured data extraction, mathematical verification, human-in-the-loop approval, ledger recording, and executive spend reporting of supplier invoices.

### At a Glance

| Capability | Summary |
| :--- | :--- |
| **INGEST · Capture every invoice** | Polls a dedicated Gmail label every minute for PDF and image attachments and archives the originals to Google Drive. |
| **PROTECT · Mask bank details** | IBAN, SWIFT/BIC, and account numbers are redacted before any language model sees the text. |
| **EXTRACT · Read with Gemini** | Native PDF text or Gemini Vision OCR feeds a schema-constrained extractor that returns structured financial fields. |
| **VERIFY · Check with code, not AI** | JavaScript rules verify line-item math, duplicates, unapproved suppliers, and unit-price variance above `15%`. |
| **GOVERN · Humans approve risk** | High-value, negative, new-supplier, or price-variance invoices wait for a Slack **Approve / Reject** click. |
| **REPORT · Answer and alert** | Sunday 09:00 AM spend email, a Slack Finance Assistant with thread memory, and a global error handler. |

### The Full Picture

Structured across five modular n8n workflows, the platform polls a dedicated Gmail label every minute for incoming PDF and image attachments, archives immutable originals to Google Drive, redacts sensitive supplier bank details prior to large language model (LLM) processing, and extracts structured financial fields using Google Gemini models. Deterministic JavaScript validation rules verify line-item arithmetic, prevent duplicate entries, identify unapproved suppliers, and flag unit-price variances exceeding `15%`. High-risk or high-value invoices ($\ge 50,000$ EGP for foreign currencies or $> 50,000$ EGP for local EGP, negative credit notes, new suppliers, or price-variance alerts) are escalated to Slack for interactive human approval before persistence in Google Sheets.

To support ongoing financial governance, the system includes a scheduled Sunday 09:00 AM weekly spend summary email, a conversational Slack Finance Assistant Agent backed by a deterministic JavaScript calculation sub-workflow and thread memory, and a global error-handling workflow that posts real-time failure diagnostics to Slack.

---

## 03 · Problem Statement and Objectives

[↑ Back to Contents](#table-of-contents)

### 3.1 Problem Statement

Accounts-payable teams routinely receive supplier invoices in heterogeneous formats—including native digital PDFs, scanned documents, and mobile phone photographs—across multiple currencies and languages (Arabic and English). Manual transcription into spreadsheets introduces data-entry errors, unverified arithmetic discrepancies, duplicate payments, and delayed approval routing. Additionally, querying historical liabilities requires manual filtering, while sending unredacted invoices to external AI services exposes sensitive supplier banking credentials.

* **FORMATS · Mixed documents:** Native PDFs, scans, and phone photos in Arabic and English, across currencies.
* **ACCURACY · Manual data entry:** Transcription errors and unverified arithmetic reach the spreadsheet.
* **CONTROL · Duplicates and delays:** Duplicate payments and slow approval routing.
* **VISIBILITY · Hard to query:** Historical liabilities need manual filtering.
* **PRIVACY · Exposed bank details:** Unredacted invoices sent to external AI expose supplier banking credentials.

### 3.2 Measurable Objectives and Key Performance Indicators (KPIs)

| Objective | Key Performance Indicator (KPI) | Target / System Rule Verified in JSON |
| :--- | :--- | :--- |
| **Automate Invoice Ingestion** | Email polling interval and attachment filtering | Polls Gmail label every 1 minute; filters and splits PDF and image attachments automatically. |
| **Eliminate Silent Math & Duplicate Errors** | Validation accuracy and self-correction rate | 100% of invoices checked for line-item/total math ($\pm 0.50$ tolerance) and composite key duplicates; up to 2 automated LLM corrective retries. |
| **Enforce Financial Governance** | Human-in-the-loop escalation coverage | 100% of invoices $\ge 50,000$ EGP (FX) or $> 50,000$ EGP (EGP), negative credit notes, unapproved suppliers, or $>15\%$ unit-price variances routed to Slack approval. |
| **Protect Sensitive Financial Data** | PII / Banking redaction before LLM extraction | 100% of detected IBAN, SWIFT/BIC, and bank account patterns masked as `[MASKED_BANK_DETAIL]` prior to extraction LLM call. |
| **Accelerate Finance Self-Service** | Natural-language query accuracy and zero math hallucination | Slack AI Agent delegates all aggregations to a deterministic JS tool workflow; responds in English or Arabic with Drive audit links. |
| **Automate Executive Reporting** | Scheduled spend reporting cadence | Automated HTML spend summary emailed every Sunday at 09:00 AM to the Finance Manager. |

---

## 04 · Scope, Assumptions, and Constraints

[↑ Back to Contents](#table-of-contents)

### 4.1 In-Scope Capabilities

* Automated ingestion of PDF and image invoice attachments from Gmail Label ID `Label_3844991493121420409`.
* Immutable archival of original invoice binaries into Google Drive prefixed with `YYYY-MM`.
* Dual-path text acquisition: native PDF text extraction for digital PDFs ($>30$ characters) and Gemini 2.5 Flash Vision OCR for scanned PDFs and images.
* Regex-based banking detail redaction prior to structured extraction via Gemini Flash Lite.
* Deterministic validation of required fields, ISO dates ($\ge \text{2020-01-01}$), line-item math, grand total math, composite duplicate keys, supplier master matching, and $>15\%$ unit-price variance.
* Live foreign exchange (FX) conversion to EGP via `open.er-api.com` for supported non-EGP currencies (`USD`, `EUR`, `SAR`, `AED`).
* Interactive Slack human-approval gate (`sendAndWait`) and Google Sheets ledger persistence (`Invoices`, `Line_Items`, `Accuracy_Log`).
* Weekly HTML spend report emailed via Gmail, conversational Slack Finance Assistant with window buffer memory, and global workflow error alerting.

### 4.2 Out-of-Scope Capabilities

* Automated bank payment execution or direct ERP write-back beyond Google Sheets.
* Standalone PDF file attachment generation for the weekly summary report (Workflow 02 embeds the HTML report directly in the Gmail email body).
* Automated approval of high-value, negative, new-supplier, or price-variant invoices without human sign-off.

### 4.3 Assumptions and Technical Constraints

* The target Google Sheets workbook (`Smart_AP_Google_Sheets_Template`, ID: `11FHmaYMbnfC5cU3ncXFZGtMYhDV3VaiRdsNlkInOvLo`) exists with four exact tabs: `Invoices`, `Suppliers`, `Line_Items`, and `Accuracy_Log`.
* Incoming supplier emails carry Gmail Label ID `Label_3844991493121420409`.
* Supported invoice currencies are restricted by the Structured Output Parser enum to `EGP`, `USD`, `EUR`, `SAR`, and `AED`.
* If the live FX API fails to return an EGP rate, the calculation node falls back to a default exchange rate of `50`.
* All five workflows reside on a single n8n instance (`c69176356af3a620eb978f1400cfb824a0ff19c0e147c71dfe2316fd64f6085c`) with `executionOrder` set to `v1` and `binaryMode` set to `separate`.

---

## 05 · Solution Overview and Architecture

[↑ Back to Contents](#table-of-contents)

### 5.1 Multi-Workflow System Topology

The solution is modularized into five cooperating n8n workflows that decouple transactional invoice ingestion, scheduled reporting, conversational querying, deterministic calculation, and global error monitoring:

| Workflow ID | Workflow Name | Trigger Type | Node Count | Primary Role |
| :--- | :--- | :--- | :---: | :--- |
| `NYyVZNoHSpjuns2q` | **01 - Smart AP Main Invoice Automation** | Gmail Trigger (1-min poll) | 33 | Core ingestion, Drive archival, OCR, PII masking, LLM extraction, validation, FX, Slack approval, and Sheets logging. |
| `yRLlkjxVf0NaAUlJ` | **02 - Weekly Spend Summary Report** | Schedule Trigger (Sun 9 AM) | 4 | Aggregates last 7 days of spend from `Invoices` sheet and emails an HTML KPI report to the Finance Manager. |
| `SCRzgYBcgWQhUkSw` | **03 - Slack Finance Assistant Agent** | Slack Trigger (`app_mention`) | 6 | Conversational AI agent in `#finance-ap` answering spend/invoice questions using thread memory and Sub-Workflow 05. |
| `mK1LocCMjXnX0aGq` | **04 - Global Error Handler** | Error Trigger | 2 | Captures unhandled execution failures across workflows and posts diagnostic alerts to `#n8n-alerts`. |
| `9o2rzdI9Cd3vJUp1` | **05 - Query Invoices Calculator (Tool)** | Execute Workflow Trigger | 3 | Deterministic JavaScript filtering and summation engine invoked by the Slack AI Agent. |

```mermaid
flowchart LR
    subgraph Triggers
        TR1(["Gmail Label<br/>invoices@ · every 1 min"])
        TR2(["Schedule<br/>Sunday 09:00 AM"])
        TR3(["Slack @mention<br/>#finance-ap"])
    end

    subgraph Workflows
        WF1["<b>WF 01 · Smart AP Main Invoice Automation</b><br/>(NYyVZNoHSpjuns2q · 33 nodes)<br/>Ingest → archive → OCR → mask → extract → validate → FX → HITL → ledger"]
        WF2["<b>WF 02 · Weekly Spend Summary Report</b><br/>(yRLlkjxVf0NaAUlJ · 4 nodes)<br/>Reads last 7 days of invoices, builds HTML KPI report"]
        WF3["<b>WF 03 · Slack Finance Assistant</b><br/>(SCRzgYBcgWQhUkSw · 6 nodes)<br/>AI agent · bilingual AR/EN · thread memory (10)"]
        WF5["<b>WF 05 · Invoice Calculator</b><br/>(9o2rzdI9Cd3vJUp1 · 3 nodes)<br/>Deterministic JS filter + exact totals"]
    end

    subgraph Storage["Shared Data Store: Google Sheets Ledger"]
        GS[("Invoices · Suppliers<br/>Line_Items · Accuracy_Log")]
    end

    TR1 --> WF1
    TR2 --> WF2
    TR3 --> WF3
    WF3 <--> WF5
    WF1 --> GS
    WF2 <--> GS
    WF5 <--> GS

    WF4["<b>WF 04 · Global Error Handler (mK1LocCMjXnX0aGq · 2 nodes)</b><br/>Catches unhandled failures from every workflow and posts workflow name, failed node, error message, and execution link to Slack #n8n-alerts"]
```

### 5.2 Supporting Workflows Architecture Diagrams (WF 02 – WF 05)

The detailed node-level flow of Workflow 01 is drawn stage by stage in [Section 6.1](#61-stage-by-stage-walkthrough--branching-paths). The supporting workflows 02 to 05 are shown below, and the full Mermaid source is preserved in [Appendix C](#153-appendix-c-mermaid-source-of-the-full-system-diagram).

#### Workflow 02 · Weekly Spend Summary Report
```mermaid
flowchart LR
    A(["Schedule<br/>Sun 09:00"]) --> B[("Read Invoices<br/>sheet")]
    B --> C["Build weekly<br/>HTML report"]
    C --> D["Email Finance<br/>Manager"]
```

#### Workflows 03 & 05 · Slack Finance Assistant and Calculator Tool
```mermaid
flowchart LR
    A(["Slack @mention<br/>#finance-ap"]) --> B["Finance AI Agent<br/>Gemini Flash Lite"]
    M["Thread memory<br/>window = 10"] -.-> B
    T["Query Invoices<br/>Tool"] -.-> B
    B --> C["Reply in<br/>Slack"]
    T ==> D(["WF 05 trigger<br/>called by WF 03"])
    D --> E[("Read Invoices<br/>sheet")]
    E --> F["Filter + exact<br/>totals (JS)"]
```

#### Workflow 04 · Global Error Handler
```mermaid
flowchart LR
    A(["Error Trigger<br/>any workflow"]) --> B["Slack alert<br/>#n8n-alerts"]
    B -.-> C["workflow · node · error<br/>· execution link"]
```

---

## 06 · Detailed Workflow Walkthrough

[↑ Back to Contents](#table-of-contents)

This section provides four complementary views of the system's execution mechanics:
1. **[6.1 Stage-by-Stage Walkthrough](#61-stage-by-stage-walkthrough--branching-paths):** Node-by-node walkthrough with a flow diagram per stage.
2. **[6.2 Complete 48-Node Inventory](#62-complete-node-inventory--failure-matrix-all-48-nodes):** Every node with failure mode and fix reference.
3. **[6.3 Critical Node Deep Dives](#63-critical-node-deep-dive-breakdowns):** 14 engineering cards for critical nodes.
4. **[6.4 Troubleshooting Catalogue (T-01 – T-16)](#64-shared-troubleshooting-catalogue-t-01--t-16):** Shared causes, symptoms, and fixes.

---

### 6.1 Stage-by-Stage Walkthrough & Branching Paths

Workflow 01 is documented in five stages. Each stage opens with its flow diagram, followed by the node specification.

#### STAGE A · Email Ingestion, Attachment Splitting & Drive Archival

```mermaid
flowchart LR
    A(["Gmail Trigger<br/>every 1 min"]) --> B["Split Attachments<br/>PDF + images"]
    B --> C["Loop Over<br/>Invoices"]
    C --> D["Archive Original<br/>to Drive"]
    D --> E["Preserve Binary<br/>& Drive Link"]
```

| Node | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gmail Trigger (invoices@)** | `gmailTrigger` (v1.2) | Polls Gmail inbox for labeled invoice emails. | Gmail API poll | Email metadata + binary attachments | `pollTimes`: `everyMinute`; `labelIds`: `Label_3844991493121420409`; `downloadAttachments`: `true`; `simple`: `false`. |
| **Split Attachments** | `code` (v2) | Splits multi-attachment emails into 1 item per PDF/image. | Email item with binaries | Normalized attachment items | Filters `mimeType` containing `pdf` or `image/`; initializes `retry_count=0`, `corrective_prompt=''`. |
| **Loop Over Invoices** | `splitInBatches` (v3) | Iterates sequentially through each attachment item. | Normalized attachment list | Single invoice item per batch | `retryOnFail`: `false`; `alwaysOutputData`: `false`; loops back after `Accuracy_Log`. |
| **Archive Original to Drive** | `googleDrive` (v3) | Uploads original file unmodified to Google Drive. | Binary file + metadata | Drive file ID & metadata | Name: `{{ $now.format('yyyy-MM') }}_{{ $json.file_name }}`; Folder ID: `1g5ckGW1tvrKazm13W0l1PF83ALLsjgih`. |
| **Preserve Binary & Drive Link** | `code` (v2) | Re-attaches original binary data and Drive `webViewLink`. | Drive response + Loop item | Enriched item with binary & URL | Reads `$('Loop Over Invoices').first()` to restore binary separated during Drive upload. |

#### STAGE B · Dual-Path Text Acquisition (Native PDF vs. Vision OCR) & PII Masking

```mermaid
flowchart LR
    IF1{"Is PDF?"} -- yes --> EX["Extract Text<br/>from PDF"]
    EX --> IF2{"Text over<br/>30 chars?"}
    IF2 -- yes --> MSK["Mask Bank Details<br/>(regex)"]
    IF2 -- "no (scan)" --> OCR_P["Prepare for OCR<br/>Base64"]
    IF1 -- "no (image)" --> OCR_P
    OCR_P --> OCR["Gemini Vision OCR<br/>2.5 Flash"]
    OCR --> MSK
```

| Node | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Is PDF?** | `if` (v2.2) | Routes PDFs to native parser and images to OCR. | Enriched attachment item | True (PDF) / False (Image) | Condition: `$json.is_pdf === true` (strict boolean). |
| **Extract Text from PDF** | `extractFromFile` (v1) | Extracts embedded text layer from digital PDFs. | PDF binary | JSON with extracted `text` field | `operation`: `pdf`; `keepSource`: `binary`. |
| **Has Readable Text?** | `if` (v2.2) | Detects scanned PDFs lacking selectable text. | Extracted PDF text | True ($>30$ chars) / False ($\le 30$) | Condition: `($json.text \|\| '').trim().length > 30`. |
| **Prepare Image/Scan for OCR** | `code` (v2) | Converts image or scanned PDF binary to Base64. | Binary data | JSON with `ocr_base64` & `ocr_mime` | Uses `this.helpers.getBinaryDataBuffer(0, 'data').toString('base64')`. |
| **Gemini Vision OCR (Scan/Photo)** | `httpRequest` (v4.2) | Transcribes scanned PDFs/photos via Gemini Vision API. | Base64 payload + MIME | Gemini API candidate text | `POST` to `gemini-2.5-flash:generateContent`; prompt instructs plain transcription + bank detail masking. |
| **Mask Bank Details (Regex)** | `code` (v2) | Redacts IBAN, SWIFT/BIC, and account numbers via regex. | Raw text (PDF or OCR) | Item with `masked_text` & count | Applies 3 regex patterns (incl. 29-char EG IBAN & Arabic keywords); replaces with `[MASKED_BANK_DETAIL]`. |

#### STAGE C · Structured AI Extraction & Master Data Retrieval

```mermaid
flowchart LR
    A["Gemini Invoice Extractor<br/>Flash Lite + JSON schema"] --> B[("Read<br/>Invoices")]
    B --> C[("Read<br/>Suppliers")]
    C --> D[("Read Line<br/>Items History")]
```

| Node | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Gemini Invoice Extractor** | `chainLlm` (v1.4) | Extracts structured invoice JSON from masked text. | `masked_text` + `corrective_prompt` | Structured invoice JSON | `hasOutputParser`: `true`; enforces `DD/MM/YYYY` to `YYYY-MM-DD`, Arabic text reversal fix, exact numbers. |
| **Google Gemini Chat Model** | `lmChatGoogleGemini` (v1) | LLM backend for extraction chain. | Prompt from `chainLlm` | Model completion | `modelName`: `models/gemini-flash-lite-latest`; `temperature`: `0.1`. |
| **Structured Output Parser** | `outputParserStructured` (v1.2) | Enforces strict JSON schema on LLM response. | LLM raw output | Validated JSON object | `schemaType`: `manual`; enforces required fields, `line_items` array, currency & confidence enums. |
| **Read Existing Invoices** | `googleSheets` (v4.5) | Fetches historical invoices for duplicate/status check. | Trigger signal | All rows from `Invoices` tab | `executeOnce`: `true`; `alwaysOutputData`: `true`; Sheet GID: `2138633907`. |
| **Read Suppliers** | `googleSheets` (v4.5) | Fetches approved supplier master list. | Trigger signal | All rows from `Suppliers` tab | `executeOnce`: `true`; `alwaysOutputData`: `true`; Sheet GID: `250736413`. |
| **Read Line Items History** | `googleSheets` (v4.5) | Fetches historical item unit prices for variance check. | Trigger signal | All rows from `Line_Items` tab | `executeOnce`: `true`; `alwaysOutputData`: `true`; Sheet GID: `1987152067`. |

#### STAGE D · Deterministic Validation, Routing & Self-Correction Loop

```mermaid
flowchart LR
    VAL["Validation<br/>math · duplicates · variance"] --> SW{"Route<br/>result"}
    SW -- valid --> E(["to Stage E"])
    SW -- duplicate --> DUP["Slack Duplicate<br/>Alert"]
    SW -- "manual review" --> MAN["Slack Manual<br/>Review Alert"]
    SW -- "retry (count under 2)" --> RET["Prepare Corrective<br/>Retry"]
    DUP --> LOG[("Accuracy_Log")]
    MAN --> LOG
    RET -.-> LLM(["back to Gemini<br/>Invoice Extractor"])
```

| Node | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Validation, Duplicate & Price Variance** | `code` (v2) | Executes math, required field, duplicate, supplier, and $>15\%$ variance checks. | LLM JSON + 3 Sheets datasets | Validation flags & routing status | `TOLERANCE = 0.5`; `VARIANCE_THRESHOLD = 0.15`; sets `validation_status`: `valid`, `retry`, `manual_review`, or `duplicate`. |
| **Route Validation Result** | `switch` (v3.2) | Routes item to one of 4 downstream paths. | `validation_status` | 4 named output branches | Outputs: `Duplicate`, `Retry`, `Manual Review`, `Valid`. |
| **Slack Duplicate Alert** | `slack` (v2.2) | Alerts `#n8n-alerts` when composite key exists. | Duplicate invoice item | Slack message confirmation | Channel: `C0CNKFNQP6F` (`n8n-alerts`); blocks Sheets write; forwards to `Accuracy_Log`. |
| **Prepare Corrective Retry** | `code` (v2) | Increments `retry_count` and loops back to LLM. | Failed validation item | Item with `retry_count + 1` | Loops back to `Gemini Invoice Extractor` when `retryCount < 2` with `corrective_prompt`. |
| **Slack Manual Review Alert** | `slack` (v2.2) | Escalates invoices failing validation after 2 retries. | Manual review item | Slack alert confirmation | Channel: `C0CNKFNQP6F` (`n8n-alerts`); includes error summary & Drive link; forwards to `Accuracy_Log`. |

#### STAGE E · Currency Conversion, Human Approval Gate & Sheets Logging

```mermaid
flowchart LR
    FX_IF{"Non-EGP?"} -- yes --> FX["Fetch Live<br/>FX Rate"]
    FX --> EGP1["Calculate<br/>EGP Total"]
    FX_IF -- no --> EGP2["Set EGP<br/>Rate = 1"]
    EGP1 --> APR_IF{"Needs human<br/>approval?"}
    EGP2 --> APR_IF
    APR_IF -- yes --> APR["Slack Approval<br/>Approve / Reject"]
    APR_IF -- no --> FIN["Prepare<br/>Final Record"]
    APR --> FIN
    FIN --> S1[("Append to<br/>Invoices (19 cols)")]
    S1 --> EXP["Expand<br/>Line Items"]
    EXP --> S2[("Append to<br/>Line_Items (8 cols)")]
    S2 --> S3[("Log to<br/>Accuracy_Log (8 cols)")]
    S3 -.-> NEXT(["next attachment<br/>(Loop Over Invoices)"])
```

| Node | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Needs FX Conversion?** | `if` (v2.2) | Checks if invoice currency differs from EGP. | Valid invoice item | True (Non-EGP) / False (EGP) | Condition: `$json.invoice.currency !== 'EGP'`. |
| **Fetch Live FX Rate** | `httpRequest` (v4.2) | Fetches live exchange rate for foreign currency. | Currency code | JSON rates object | `GET https://open.er-api.com/v6/latest/{{ $json.invoice.currency }}`. |
| **Calculate EGP Total** | `code` (v2) | Converts total to EGP and evaluates approval rules. | FX response + validated item | Item with `total_egp` & approval flags | Uses `fxResponse.rates?.EGP \|\| 50`; triggers approval if `totalEgp >= 50000`, `< 0`, new supplier, or variance. |
| **Set EGP Rate = 1** | `code` (v2) | Sets `exchange_rate=1` for EGP invoices and checks rules. | Validated EGP item | Item with `total_egp` & approval flags | Triggers approval if `totalEgp > 50000`, `< 0`, new supplier, or `price_variance_flag`. |
| **Needs Human Approval?** | `if` (v2.2) | Branches to Slack approval gate or auto-approval. | `needs_approval` boolean | True (Slack) / False (Direct) | Condition: `$json.needs_approval === true`. |
| **Slack Approval Wait** | `slack` (v2.2) | Pauses execution for human Approve/Reject click. | High-risk invoice details | Approval decision payload | `operation`: `sendAndWait`; Channel: `C0CNTK06L73` (`finance-ap`); `approvalType`: `double`. |
| **Prepare Final Record** | `code` (v2) | Sets final `Status`, `Approved_By`, and ISO timestamp. | Approved/rejected/auto item | Finalized invoice record | Statuses: `Unpaid (Auto-Validated)`, `Unpaid (Human Approved)`, or `Rejected`. |
| **Append to Invoices Sheet** | `googleSheets` (v4.5) | Writes header-level invoice record to `Invoices`. | Finalized invoice record | Appended row confirmation | `operation`: `append`; maps 19 columns to `Invoices` tab. |
| **Expand Line Items** | `code` (v2) | Splits `invoice.line_items` array into individual rows. | Finalized invoice record | Array of line-item objects | Maps `Invoice_Key`, `Supplier_Name`, `Invoice_Date`, `Item_Name`, `Quantity`, `Unit_Price`, `Currency`, `Line_Total`. |
| **Append to Line_Items Sheet** | `googleSheets` (v4.5) | Writes line-item rows to `Line_Items` tab. | Line-item objects | Appended rows confirmation | `operation`: `append`; maps 8 columns to `Line_Items` tab. |
| **Log to Accuracy_Log** | `googleSheets` (v4.5) | Logs audit telemetry for every processed attachment. | Validation metadata | Audit log confirmation | `executeOnce`: `true`; logs `Timestamp`, `File_Name`, `Invoice_Key`, `Outcome`, `Retries_Used`, `Bank_Fields_Masked`, `Errors_Caught`, `Drive_File_URL`. |

#### Workflows 02, 03, 04 & 05 — Reporting, Conversational Agent, Error Handler & Tool

| Node (Workflow) | Type | Purpose | Input | Output | Key Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Weekly Schedule (Sunday 9 AM)** `[WF 02]` | `scheduleTrigger` (v1.2) | Triggers weekly reporting pipeline. | Cron/interval timer | Trigger timestamp | `interval`: `weeks`, `triggerAtHour`: `9` (Sunday 09:00). |
| **Read Invoices Sheet** `[WF 02]` | `googleSheets` (v4.5) | Reads all recorded rows from `Invoices` tab. | Trigger signal | Array of invoice rows | `alwaysOutputData`: `true`; Document ID: `11FHmaYMbnfC5cU3ncXFZGtMYhDV3VaiRdsNlkInOvLo`. |
| **Build Weekly HTML Report** `[WF 02]` | `code` (v2) | Filters last 7 days (with fallback to all rows) and builds HTML. | Invoice rows | KPI metrics + `report_html` | Excludes `Rejected` from spend totals; calculates Total Spend, Unpaid Balance, Count, Variance Flags. |
| **Email Finance Manager** `[WF 02]` | `gmail` (v2.1) | Emails formatted HTML spend summary report. | `report_html` + `report_date` | Sent email confirmation | `sendTo`: `eng.moustafa.saied@gmail.com`; Subject: `Weekly AP Spend Summary - YYYY-MM-DD`. |
| **Slack Mention Trigger** `[WF 03]` | `slackTrigger` (v1) | Listens for `@bot` mentions in `#finance-ap`. | Slack `app_mention` event | Message text, channel, `ts`, `thread_ts` | `trigger`: `app_mention`; `channelId`: `C0CNTK06L73` (`finance-ap`). |
| **Finance AI Agent** `[WF 03]` | `agent` (v1.7) | Interprets user queries and orchestrates tool calls. | `$json.text` + memory | Natural-language response | System prompt enforces mandatory tool usage, bilingual replies (AR/EN), Drive links, no-approval rule. |
| **Google Gemini Chat Model1** `[WF 03]` | `lmChatGoogleGemini` (v1) | Provides LLM reasoning for the Slack agent. | Agent prompt | Tool call or final text | `modelName`: `models/gemini-flash-lite-latest`; `temperature`: `0.2`. |
| **Thread Conversation Memory** `[WF 03]` | `memoryBufferWindow` (v1.3) | Maintains multi-turn context per Slack thread. | `thread_ts \|\| ts` | Last 10 messages in thread | `sessionIdType`: `customKey`; `contextWindowLength`: `10`. |
| **Query Invoices Tool** `[WF 03]` | `toolWorkflow` (v2) | Exposes Workflow 05 as a callable LangChain tool. | Filter arguments JSON | Aggregated invoice JSON | Calls `workflowId` `9o2rzdI9Cd3vJUp1` (`05 - Query Invoices Calculator (Tool)`). |
| **Reply in Slack Thread** `[WF 03]` | `slack` (v2.2) | Posts the agent's answer back to Slack. | `$json.output` | Posted Slack message | Channel: `{{ $('Slack Mention Trigger').first().json.channel }}`; `appendAttribution`: `false`. |
| **Error Trigger** `[WF 04]` | `errorTrigger` (v1) | Catches unhandled errors from linked workflows. | n8n error event object | Workflow, node, error & URL | Global error listener. |
| **Send Error Alert to Slack** `[WF 04]` | `slack` (v2.2) | Posts immediate failure diagnostics to `#n8n-alerts`. | Error metadata | Slack alert confirmation | Channel: `C0CNKFNQP6F` (`n8n-alerts`); formats `workflow.name`, `lastNodeExecuted`, `error.message`, `execution.url`. |
| **When Executed by Another Workflow** `[WF 05]` | `executeWorkflowTrigger` (v1.1) | Receives filter parameters from Workflow 03. | `supplier_name`, `status`, `month_yyyy_mm`, `min_amount_egp` | Structured input items | Defines 4 typed `workflowInputs` parameters. |
| **Read Invoices Sheet1** `[WF 05]` | `googleSheets` (v4.5) | Retrieves live ledger records from `Invoices`. | Trigger signal | All invoice rows | `alwaysOutputData`: `true`; Sheet GID: `2138633907`. |
| **Filter & Calculate Exact Totals** `[WF 05]` | `code` (v2) | Performs exact filtering and summation in JS. | Filter args + sheet rows | `matched_count`, `total_egp`, `invoices[]` | Deterministic JS filtering by supplier substring, status, `YYYY-MM` prefix, and min EGP amount. |

#### Branching and Error Paths Explanation

* **PATH 1 · Document Format & OCR Branching:** `Is PDF?` routes image attachments directly to Base64 OCR preparation. PDF attachments pass through `Extract Text from PDF` and `Has Readable Text?`; if extracted text is $\le 30$ characters (indicating a scanned PDF), execution falls back to the Gemini Vision OCR path.
* **PATH 2 · Validation Four-Way Switch:** `Route Validation Result` evaluates `validation_status`:
  * `(a) duplicate` sends a Slack alert to `#n8n-alerts` and logs to `Accuracy_Log` without writing to `Invoices`.
  * `(b) retry` increments `retry_count` (when `retryCount < 2`) and feeds `corrective_prompt` back into `Gemini Invoice Extractor`.
  * `(c) manual_review` triggers after 2 failed retries, alerts `#n8n-alerts`, and logs to `Accuracy_Log`.
  * `(d) valid` proceeds to FX and approval checks.
* **PATH 3 · Human-in-the-Loop Approval & Rejection Path:** When `needs_approval` is `true`, `Slack Approval Wait` suspends execution until a user clicks **Approve** or **Reject** in `#finance-ap`. Rejected invoices are still written to the `Invoices` and `Line_Items` sheets with `Status = Rejected` so that future validation runs exclude them from price-variance history while maintaining an audit record.
* **PATH 4 · Global Runtime Error Path:** Any unhandled runtime crash or API failure in a linked workflow triggers `Error Trigger` in Workflow 04, posting the failed workflow name, last executed node, error message, and execution URL to `#n8n-alerts`.

---

### 6.2 Complete Node Inventory & Failure Matrix (All 48 Nodes)

Every node across Workflows 01–05 is catalogued below with its realistic failure modes (marked as `TESTED` or `ANTICIPATED`) and cross-referenced to the Troubleshooting Catalogue (`T-01` to `T-16`) in [Section 6.4](#64-shared-troubleshooting-catalogue-t-01--t-16).

#### Workflow 01 · Smart AP Main Invoice Automation (33 Nodes)

| Node | Type | Purpose | Input | Output | Possible Failure | Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Gmail Trigger (invoices@)** | `gmailTrigger` | Polls Gmail label every 1 min for invoice emails. | Gmail API poll | Email JSON + attachments | `ANTICIPATED` OAuth token expired (`T-01`) or Gmail quota limit (`T-03`). | Re-authenticate Gmail account OAuth2 credential in n8n (`T-01`, `T-03`). |
| **Split Attachments** | `code` | Splits email binaries into 1 item per PDF/image. | Email item with binaries | Normalized attachment items | `ANTICIPATED` Email contains only unsupported files (`.docx`/`.zip`) returning `[]` (`T-07`). | Verify sender attaches PDF/image; non-invoice emails safely terminate without error (`T-07`). |
| **Loop Over Invoices** | `splitInBatches` | Processes each invoice attachment sequentially. | Attachment item list | Single invoice item | `ANTICIPATED` Downstream node halts batch loop on unhandled exception (`T-15`). | Configure Workflow 04 Error Handler to alert on stalled batch runs (`T-15`). |
| **Archive Original to Drive** | `googleDrive` | Uploads original binary to Google Drive folder. | Binary data + filename | Drive file ID & metadata | `ANTICIPATED` Drive OAuth failure (`T-01`) or missing target folder ID (`T-06`). | Verify Drive credential and Folder ID `1g5ckGW1tvrKazm13W0l1PF83ALLsjgih` (`T-01`, `T-06`). |
| **Preserve Binary & Drive Link** | `code` | Restores binary payload and attaches Drive URL. | Drive JSON + Loop item | Enriched item + binary | `ANTICIPATED` Missing binary reference if Loop node context resets (`T-13`). | Ensure `binaryMode=separate` and Loop node executes prior to this node (`T-13`). |
| **Is PDF?** | `if` | Routes PDFs to text extractor and images to OCR. | Enriched attachment item | True (PDF) / False (Image) | `ANTICIPATED` Strict boolean type mismatch if `is_pdf` is string/null (`T-14`). | Ensure `Split Attachments` outputs boolean `is_pdf` (`T-14`). |
| **Extract Text from PDF** | `extractFromFile` | Extracts embedded text layer from digital PDFs. | PDF binary data | JSON with text string | `ANTICIPATED` Corrupted or password-protected PDF fails parsing (`T-09`). | Catch error via WF 04 or convert locked PDF before ingestion (`T-09`). |
| **Has Readable Text?** | `if` | Checks if extracted PDF text exceeds 30 chars. | Extracted PDF JSON | True ($>30$) / False ($\le 30$) | `TESTED` Scanned PDF yields $\le 30$ chars and routes to Vision OCR (`T-09`). | Expected behavior: automatically falls back to Gemini Vision OCR (`T-09`). |
| **Prepare Image/Scan for OCR** | `code` | Converts binary attachment to Base64 string. | Binary data | `ocr_base64` & `ocr_mime` | `ANTICIPATED` Throws `Missing binary attachment for OCR` if binary lost (`T-07`). | Verify upstream `keepSource=binary` and Preserve Binary node (`T-07`). |
| **Gemini Vision OCR (Scan/Photo)** | `httpRequest` | Calls Gemini 2.5 Flash REST API for OCR. | Base64 payload + MIME | Gemini candidate JSON | `ANTICIPATED` Gemini API key invalid (`T-02`), 429 rate limit (`T-04`), or large image timeout (`T-05`). | Check `googlePalmApi` key, retry execution, or compress oversized scans (`T-02`, `T-04`, `T-05`). |
| **Mask Bank Details (Regex)** | `code` | Masks IBAN/SWIFT/account numbers before LLM. | Raw text (PDF or OCR) | `masked_text` + count | `TESTED` Non-standard bank format bypasses regex patterns (`T-08`). | Secondary prompt rule in LLM extractor also blocks bank details (`T-08`). |
| **Gemini Invoice Extractor** | `chainLlm` | Extracts structured invoice JSON via LLM chain. | `masked_text` + retry prompt | Structured invoice JSON | `TESTED` Arithmetic mismatch or missing field on first pass (`T-11`). | Triggers automated corrective retry up to 2 attempts (`T-11`). |
| **Google Gemini Chat Model** | `lmChatGoogleGemini` | Provides `gemini-flash-lite-latest` (temp 0.1). | Chain prompt | Raw LLM completion | `ANTICIPATED` Gemini API quota exceeded (`T-04`) or auth error (`T-02`). | Verify Google Gemini(PaLM) Api account quota and key validity (`T-02`, `T-04`). |
| **Structured Output Parser** | `outputParserStructured` | Validates LLM output against strict JSON schema. | LLM text output | Parsed JSON object | `TESTED` LLM returns unsupported currency code or malformed JSON (`T-10`). | Parser throws schema error; add currency to enum or retry (`T-10`). |
| **Read Existing Invoices** | `googleSheets` | Loads `Invoices` tab for duplicate detection. | Trigger signal | All `Invoices` rows | `ANTICIPATED` Sheets OAuth expired (`T-01`) or tab GID `2138633907` missing (`T-06`). | Refresh Google Sheets OAuth2 token and verify tab name/GID (`T-01`, `T-06`). |
| **Read Suppliers** | `googleSheets` | Loads `Suppliers` master tab for vendor check. | Trigger signal | All `Suppliers` rows | `ANTICIPATED` Empty `Suppliers` tab causes all vendors to flag as new (`T-07`). | Populate `Suppliers` tab with `Supplier_Name` and `Tax_ID` (`T-07`). |
| **Read Line Items History** | `googleSheets` | Loads `Line_Items` tab for price variance check. | Trigger signal | All `Line_Items` rows | `ANTICIPATED` Sheets API 429 read quota spike on rapid batches (`T-03`). | Space out batch emails or rely on n8n retry settings (`T-03`). |
| **Validation, Duplicate & Price Variance** | `code` | Runs math, date, duplicate, vendor, and $>15\%$ checks. | LLM JSON + 3 Sheets | Flags + `validation_status` | `TESTED` Math mismatch $>0.50$ (`T-11`) or duplicate key detected (`T-16`). | Routes to Retry ($<2$), Manual Review ($\ge 2$), or Duplicate alert (`T-11`, `T-16`). |
| **Route Validation Result** | `switch` | Routes item into 4 validation outcome branches. | `validation_status` string | Duplicate/Retry/Manual/Valid | `ANTICIPATED` Unexpected `validation_status` string drops item (`T-14`). | Code node strictly outputs one of the 4 enumerated strings (`T-14`). |
| **Slack Duplicate Alert** | `slack` | Posts duplicate warning to `#n8n-alerts`. | Duplicate item metadata | Slack message response | `TESTED` Invalid Slack token or bot not in channel `C0CNKFNQP6F` (`T-02`). | Invite bot to `#n8n-alerts` and verify Slack credential (`T-02`). |
| **Prepare Corrective Retry** | `code` | Increments `retry_count` and loops back to LLM. | Failed validation item | Item with `retry_count + 1` | `TESTED` Loops infinitely if `retry_count` fails to increment (`T-11`). | Code explicitly sets `retry_count: (item.retry_count \|\| 0) + 1`; capped at $<2$ (`T-11`). |
| **Slack Manual Review Alert** | `slack` | Posts unresolved error alert to `#n8n-alerts`. | Manual review item | Slack message response | `TESTED` Slack API failure prevents alert delivery (`T-02`, `T-03`). | Record still logs to `Accuracy_Log`; check Slack credential (`T-02`, `T-03`). |
| **Needs FX Conversion?** | `if` | Checks whether invoice `currency != EGP`. | Valid invoice item | True (FX) / False (EGP) | `ANTICIPATED` Lowercase currency string bypasses check (`T-08`). | Structured Output Parser restricts currency to uppercase enum (`T-08`). |
| **Fetch Live FX Rate** | `httpRequest` | Fetches live EGP FX rate from `open.er-api.com`. | Currency code | FX rates JSON | `ANTICIPATED` External FX API timeout or HTTP 5xx outage (`T-05`). | Downstream `Calculate EGP Total` safely falls back to `rate = 50` (`T-05`). |
| **Calculate EGP Total** | `code` | Computes EGP total and evaluates approval rules. | FX JSON + invoice item | `total_egp` + `needs_approval` | `ANTICIPATED` API omits EGP rate and uses hardcoded fallback `50` (`T-05`). | Audit `Exchange_Rate` column in Sheets when FX API is degraded (`T-05`). |
| **Set EGP Rate = 1** | `code` | Sets `exchange_rate=1` and checks approval rules. | Validated EGP item | `total_egp` + `needs_approval` | `ANTICIPATED` Exact 50,000 EGP invoice auto-approves due to `>` operator (`T-14`). | Review boundary rule (`>50000` vs `>=50000`) (`T-14`). |
| **Needs Human Approval?** | `if` | Routes high-risk invoices to Slack approval gate. | `needs_approval` boolean | True (Slack) / False (Auto) | `ANTICIPATED` Non-boolean value causes strict type validation error (`T-14`). | Both upstream code nodes output strict boolean `approvalReasons.length > 0` (`T-14`). |
| **Slack Approval Wait** | `slack` | Suspends workflow until human clicks Approve/Reject. | Approval prompt message | Approval decision JSON | `TESTED` Webhook callback fails if n8n instance URL is unreachable from Slack (`T-05`). | Ensure public webhook URL/tunnel is active for Slack interactivity (`T-05`). |
| **Prepare Final Record** | `code` | Assigns final `Status`, `Approved_By`, and timestamp. | Approval/auto payload | Finalized invoice record | `ANTICIPATED` Upstream node reference error if neither FX branch ran (`T-13`). | `try/catch` block safely resolves either `Calculate EGP Total` or `Set EGP Rate = 1` (`T-13`). |
| **Append to Invoices Sheet** | `googleSheets` | Appends header invoice row to `Invoices` tab. | Finalized invoice record | Appended row metadata | `ANTICIPATED` Google Sheets write quota limit (`T-03`) or column mismatch (`T-06`). | Verify 19 exact column headers exist in `Invoices` tab (`T-03`, `T-06`). |
| **Expand Line Items** | `code` | Expands `line_items` array into individual row items. | Finalized invoice record | Array of line-item rows | `ANTICIPATED` Empty array if `line_items` missing (`T-07`). | Validation stage already enforces `line_items.length > 0` (`T-07`). |
| **Append to Line_Items Sheet** | `googleSheets` | Appends line-item rows to `Line_Items` tab. | Line-item row items | Appended rows metadata | `ANTICIPATED` Sheets API rate limit on multi-line invoices (`T-03`). | Retry workflow or check Google Cloud API quota (`T-03`). |
| **Log to Accuracy_Log** | `googleSheets` | Appends audit telemetry row to `Accuracy_Log`. | Validation node output | Audit row confirmation | `ANTICIPATED` Expression reference fails if Validation node skipped (`T-13`). | All 3 paths (Valid, Duplicate, Manual Review) pass through Validation first (`T-13`). |

#### Workflow 02 · Weekly Spend Summary Report (4 Nodes)

| Node | Type | Purpose | Input | Output | Possible Failure | Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Weekly Schedule (Sunday 9 AM)** | `scheduleTrigger` | Fires every Sunday at 09:00 AM. | Schedule timer | Trigger timestamp | `ANTICIPATED` Workflow inactive or timezone mismatch on server (`T-15`). | Verify workflow is Active and n8n `GENERIC_TIMEZONE` is set (`T-15`). |
| **Read Invoices Sheet** | `googleSheets` | Reads all rows from `Invoices` tab. | Trigger signal | Array of invoice rows | `ANTICIPATED` Empty sheet returns single empty item (`T-07`). | Code node filters `.filter(r => r.Invoice_Number)` to ignore blank rows (`T-07`). |
| **Build Weekly HTML Report** | `code` | Aggregates 7-day KPIs and generates HTML report. | Invoice rows | KPI summary + `report_html` | `ANTICIPATED` Malformed `Invoice_Date`/`Processed_At` yields `NaN` date (`T-08`). | Code checks `!isNaN(dt)` and falls back to all rows if 0 rows in last 7 days (`T-08`). |
| **Email Finance Manager** | `gmail` | Emails HTML spend report to Finance Manager. | `report_html` + `report_date` | Sent message ID | `ANTICIPATED` Gmail OAuth token expired (`T-01`) or invalid recipient address (`T-06`). | Refresh Gmail credential and verify `sendTo` email address (`T-01`, `T-06`). |

#### Workflow 03 · Slack Finance Assistant Agent (6 Nodes)

| Node | Type | Purpose | Input | Output | Possible Failure | Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Slack Mention Trigger** | `slackTrigger` | Triggers on `@bot` `app_mention` in `#finance-ap`. | Slack event webhook | Message text, channel, `ts` | `ANTICIPATED` Slack Events API webhook unreachable or bot missing from channel (`T-02`, `T-05`). | Verify Slack App Event Subscriptions URL and channel `C0CNTK06L73` membership (`T-02`, `T-05`). |
| **Finance AI Agent** | `agent` | Orchestrates tool calls and drafts bilingual replies. | User text + memory | Agent output string | `ANTICIPATED` Agent hallucinates numbers if tool call fails (`T-12`). | System prompt strictly forbids inventing numbers and mandates tool use (`T-12`). |
| **Google Gemini Chat Model1** | `lmChatGoogleGemini` | Provides `gemini-flash-lite-latest` (temp 0.2). | Agent prompt | LLM response / tool call | `ANTICIPATED` Gemini API rate limit (`T-04`) or invalid API key (`T-02`). | Verify Google Gemini(PaLM) Api account key and quota (`T-02`, `T-04`). |
| **Thread Conversation Memory** | `memoryBufferWindow` | Stores last 10 messages per Slack thread. | `thread_ts \|\| ts` | Conversation history | `ANTICIPATED` Memory lost on n8n container restart (in-memory buffer) (`T-15`). | Expected for window buffer memory; re-ask query in thread if restarted (`T-15`). |
| **Query Invoices Tool** | `toolWorkflow` | Invokes Sub-Workflow 05 with JSON filter args. | Tool call arguments | Filtered invoice totals JSON | `ANTICIPATED` Sub-workflow ID `9o2rzdI9Cd3vJUp1` mismatch after re-import (`T-06`). | Re-select `05 - Query Invoices Calculator (Tool)` in node dropdown (`T-06`). |
| **Reply in Slack Thread** | `slack` | Posts agent response to the Slack channel. | `$json.output` | Posted Slack message | `ANTICIPATED` Slack message exceeds 40,000-char limit on huge lists (`T-03`). | Filter queries by month or supplier to keep output concise (`T-03`). |

#### Workflow 04 · Global Error Handler (2 Nodes)

| Node | Type | Purpose | Input | Output | Possible Failure | Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Error Trigger** | `errorTrigger` | Captures unhandled errors across linked workflows. | n8n error payload | Error metadata JSON | `ANTICIPATED` Workflows 01–03/05 not linked to WF 04 in workflow settings (`T-15`). | Explicitly set `04 - Global Error Handler` in each workflow's Settings menu (`T-15`). |
| **Send Error Alert to Slack** | `slack` | Sends failure alert to `#n8n-alerts`. | Error metadata JSON | Slack message response | `ANTICIPATED` Slack credential failure causes silent alert drop (`T-02`). | Monitor n8n Executions tab periodically and keep Slack token valid (`T-02`). |

#### Workflow 05 · Query Invoices Calculator (Tool) (3 Nodes)

| Node | Type | Purpose | Input | Output | Possible Failure | Resolution |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **When Executed by Another Workflow** | `executeWorkflowTrigger` | Accepts 4 filter inputs from Workflow 03. | Filter arguments JSON | Normalized filter inputs | `ANTICIPATED` `min_amount_egp` passed as non-numeric string (`T-08`). | Code node coerces via `Number(args.min_amount_egp \|\| 0)` (`T-08`). |
| **Read Invoices Sheet1** | `googleSheets` | Reads `Invoices` worksheet for live querying. | Trigger signal | All `Invoices` rows | `ANTICIPATED` Google Sheets API read timeout or OAuth expiry (`T-01`, `T-05`). | Refresh Google Sheets OAuth2 credential (`T-01`, `T-05`). |
| **Filter & Calculate Exact Totals** | `code` | Filters rows and computes deterministic EGP sum. | Filter args + sheet rows | `matched_count`, `total_egp`, `list` | `ANTICIPATED` Returns 0 matches if `supplier_name` spelling differs slightly (`T-07`). | Uses case-insensitive substring `.includes()` matching; prompt user to broaden filter (`T-07`). |

---

### 6.3 Critical Node Deep-Dive Breakdowns

Below is a detailed engineering specification for each critical node category in the system—covering external APIs, AI/LLM models, deterministic JavaScript Code nodes, conditional IF/Switch routers, and Google Sheets/Slack write/approval nodes:

<details>
<summary><strong>01 · Gmail Trigger (invoices@)</strong> — <code>Workflow 01 · n8n-nodes-base.gmailTrigger (v1.2)</code></summary>

* **Purpose:** Continuously monitors the accounts-payable mailbox for incoming emails tagged with the dedicated invoices label and downloads binary attachments.
* **Key Settings:** `pollTimes`: `everyMinute`; `simple`: `false`; `filters.labelIds`: `['Label_3844991493121420409']`; `options.downloadAttachments`: `true`; Credential: `Gmail account` (`gmailOAuth2`).
* **Sample Input / Output:**
  * *Input:* Scheduled 1-minute Gmail API poll.
  * *Output:* `{ "id": "193a8f2c...", "subject": "Invoice INV-084", "from": { "text": "vendor@example.com" }, "binary": { "attachment_0": { "fileName": "inv.pdf", "mimeType": "application/pdf" } } }`
* **Failure Modes:**
  * `ANTICIPATED` **OAuth2 Token Revoked/Expired (`T-01`)** — *Cause:* Google OAuth consent screen in Testing mode expires tokens every 7 days. *Symptom:* Node fails with `401 Unauthorized`. *Fix:* Reconnect Gmail account in n8n and publish OAuth app.
  * `ANTICIPATED` **Gmail API Rate Limit (`T-03`)** — *Cause:* High volume burst exceeds user quota. *Symptom:* HTTP 429 error. *Fix:* Increase poll interval or wait for quota reset.
* **Preventive Measures:** Publish Google Cloud OAuth consent screen to Production so refresh tokens do not expire weekly; route incoming vendor invoices via an automated Gmail filter.
</details>

<details>
<summary><strong>02 · Split Attachments</strong> — <code>Workflow 01 · n8n-nodes-base.code (v2)</code></summary>

* **Purpose:** Normalizes incoming email items by iterating across all binary attachments, discarding non-invoice assets (e.g., email signature icons unless image/pdf), and emitting one independent n8n item per valid PDF or image file.
* **Key Settings:** Language: JavaScript; filters `(mime.includes('pdf') || mime.includes('image/'))`; initializes `retry_count: 0` and `corrective_prompt: ''`.
* **Sample Input / Output:**
  * *Input:* Single Gmail item with `binary.attachment_0` and `binary.attachment_1`.
  * *Output:* `[{ "json": { "email_id": "...", "email_subject": "...", "sender_email": "...", "file_name": "inv.pdf", "mime_type": "application/pdf", "is_pdf": true, "retry_count": 0, "corrective_prompt": "" }, "binary": { "data": "<binary>" } }]`
* **Failure Modes:**
  * `ANTICIPATED` **No Valid Attachments Found (`T-07`)** — *Cause:* Email contains only plain text or unsupported `.docx`/`.xlsx` files. *Symptom:* Node returns `[]` and workflow stops cleanly without error. *Fix:* Request supplier to resend as PDF or image.
* **Preventive Measures:** Standardizes binary key name to `data` across all downstream nodes so PDF extractors, Drive uploads, and Base64 OCR scripts operate on a uniform binary property.
</details>

<details>
<summary><strong>03 · Archive Original to Drive & Preserve Binary & Drive Link</strong> — <code>Workflow 01 · googleDrive (v3) + code (v2)</code></summary>

* **Purpose:** Uploads the untouched source invoice binary to Google Drive with a `YYYY-MM_` prefix for immutable audit compliance, then re-attaches the binary payload and `webViewLink` for downstream OCR.
* **Key Settings:** Drive Name: `={{ $now.format('yyyy-MM') }}_{{ $json.file_name }}`; Folder ID: `1g5ckGW1tvrKazm13W0l1PF83ALLsjgih`; Credential: `Google Drive account`. Code reads `$('Loop Over Invoices').first().binary`.
* **Sample Input / Output:**
  * *Input:* `{ "file_name": "INV-084.pdf", "binary": { "data": "..." } }`
  * *Output:* `{ ...loopItem.json, "drive_file_id": "1aBcDeF...", "drive_file_url": "https://drive.google.com/file/d/1aBcDeF.../view", "binary": { "data": "..." } }`
* **Failure Modes:**
  * `ANTICIPATED` **Missing Drive Folder or Permission Error (`T-06`)** — *Cause:* Folder ID deleted or OAuth user lacks write access. *Symptom:* `404 Not Found` / `403 Forbidden`. *Fix:* Verify Folder ID in Google Drive.
  * `ANTICIPATED` **Binary Stripped After Upload (`T-13`)** — *Cause:* Google Drive node outputs JSON metadata without binary. *Symptom:* Downstream OCR fails. *Fix:* Handled by `Preserve Binary & Drive Link` node.
* **Preventive Measures:** Archiving occurs immediately inside the batch loop prior to AI processing, guaranteeing an unaltered audit copy even if extraction or validation subsequently fails.
</details>

<details>
<summary><strong>04 · Is PDF? & Has Readable Text?</strong> — <code>Workflow 01 · n8n-nodes-base.if (v2.2)</code></summary>

* **Purpose:** Implements a two-tier document routing gate: separates native PDFs from raster images, and detects scanned PDFs lacking an embedded text layer ($\le 30$ characters).
* **Key Settings:** `Is PDF?`: `$json.is_pdf === true` (strict boolean). `Has Readable Text?`: `($json.text || '').trim().length > 30` (strict number comparison).
* **Sample Input / Output:**
  * *Input:* `{ "is_pdf": true, "text": "   " }` (scanned PDF)
  * *Output:* Routes to False branch $\rightarrow$ `Prepare Image/Scan for OCR`.
* **Failure Modes:**
  * `TESTED` **Scanned PDF Misrouted if Threshold Too Low (`T-09`)** — *Cause:* Scanned PDF contains minimal metadata/watermarks ($<30$ chars). *Symptom:* Empty text sent to LLM. *Fix:* 30-character threshold accurately diverts scans to Gemini Vision OCR.
* **Preventive Measures:** Using a 30-character minimum threshold prevents blank or watermark-only PDF text layers from bypassing optical character recognition.
</details>

<details>
<summary><strong>05 · Gemini Vision OCR (Scan/Photo)</strong> — <code>Workflow 01 · n8n-nodes-base.httpRequest (v4.2)</code></summary>

* **Purpose:** Sends Base64-encoded scanned PDFs or mobile photos to Google's Gemini 2.5 Flash multimodal endpoint to transcribe text verbatim while masking bank details inline.
* **Key Settings:** `POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent`; Auth: `googlePalmApi` (`Google Gemini(PaLM) Api account`); Body: JSON with `inline_data` (`ocr_mime`, `ocr_base64`) and privacy transcription prompt.
* **Sample Input / Output:**
  * *Input:* `{ "ocr_mime": "image/jpeg", "ocr_base64": "/9j/4AAQ..." }`
  * *Output:* `{ "candidates": [{ "content": { "parts": [{ "text": "INVOICE #102... IBAN: [MASKED_BANK_DETAIL]" }] } }] }`
* **Failure Modes:**
  * `ANTICIPATED` **API Key Invalid / Quota Exceeded (`T-02`, `T-04`)** — *Cause:* Invalid key or RPM limit hit. *Symptom:* HTTP 400/403/429. *Fix:* Verify `Google Gemini(PaLM) Api account` key and billing tier.
  * `ANTICIPATED` **Large File Request Timeout (`T-05`)** — *Cause:* High-resolution multi-page scan exceeds HTTP timeout. *Symptom:* `ETIMEDOUT`. *Fix:* Re-run execution or reduce scan DPI.
* **Preventive Measures:** Dual-layer privacy protection: bank account numbers and IBANs are masked during Vision transcription AND scrubbed again by the downstream Regex node.
</details>

<details>
<summary><strong>06 · Mask Bank Details (Regex)</strong> — <code>Workflow 01 · n8n-nodes-base.code (v2)</code></summary>

* **Purpose:** Deterministic privacy guardrail that scrubs international and Egyptian (29-character) IBANs, SWIFT/BIC codes, and English/Arabic bank account labels into `[MASKED_BANK_DETAIL]` before the structured extraction LLM sees the text.
* **Key Settings:** Applies 3 global case-insensitive regex patterns covering IBANs, `Account No` / `رقم الحساب` / `الأيبان`, and `SWIFT` / `BIC` / `سويفت`; counts replacements in `bank_fields_masked`.
* **Sample Input / Output:**
  * *Input:* `{ "text": "Pay to IBAN: EG380019000500000000263180002 SWIFT: NBEGEGCX" }`
  * *Output:* `{ "masked_text": "Pay to IBAN: [MASKED_BANK_DETAIL] [MASKED_BANK_DETAIL]", "bank_fields_masked": 2 }`
* **Failure Modes:**
  * `TESTED` **Unlabeled Numeric Account String Bypass (`T-08`)** — *Cause:* Bank account printed without `Account` or `IBAN` prefix. *Symptom:* `bank_fields_masked = 0`. *Fix:* Extraction LLM prompt includes Rule 1 prohibiting bank numbers in output.
* **Preventive Measures:** Logs `bank_fields_masked` count to `Accuracy_Log` on every run to provide auditable proof of PII redaction for DEPI ethics compliance.
</details>

<details>
<summary><strong>07 · Gemini Invoice Extractor + Chat Model + Structured Output Parser</strong> — <code>Workflow 01</code></summary>

* **Purpose:** Extracts normalized supplier, date, currency, line-item, tax, and total fields from masked invoice text into a strictly validated JSON schema, supporting iterative corrective prompts.
* **Key Settings:** Model: `models/gemini-flash-lite-latest` (`temperature: 0.1`); `hasOutputParser: true`; Schema enforces required fields, currency enum `['EGP', 'USD', 'EUR', 'SAR', 'AED']`, and `line_items` array.
* **Sample Input / Output:**
  * *Input:* `{ "masked_text": "...", "corrective_prompt": "" }`
  * *Output:* `{ "output": { "supplier_name": "Nile Paper Supplies", "invoice_number": "INV-084", "invoice_date": "2026-11-15", "currency": "USD", "line_items": [...], "subtotal": 1200, "vat_amount": 168, "total_amount": 1368, "extraction_confidence": "high" } }`
* **Failure Modes:**
  * `TESTED` **Output Parser Schema Failure (`T-10`)** — *Cause:* LLM outputs currency outside enum (e.g., `GBP`) or non-numeric total. *Symptom:* LangChain `OutputParserException`. *Fix:* Add currency to parser enum or inspect raw text.
  * `TESTED` **Verbatim Math Error Extracted (`T-11`)** — *Cause:* Source invoice has typo in line total. *Symptom:* Downstream validation catches mismatch and triggers corrective retry.
* **Preventive Measures:** Temperature `0.1` minimizes stochastic variance; explicit prompt rules fix reversed Arabic PDF character ordering and convert `DD/MM/YYYY` dates to ISO `YYYY-MM-DD`.
</details>

<details>
<summary><strong>08 · Validation, Duplicate & Price Variance + Route Validation Result</strong> — <code>Workflow 01</code></summary>

* **Purpose:** Core deterministic business-logic engine: validates required fields, ISO dates ($\ge \text{2020-01-01}$), line-item multiplication, subtotal sum, grand total math ($\pm 0.50$ tolerance), composite duplicate keys, approved supplier status, and $>15\%$ unit-price variance.
* **Key Settings:** `TOLERANCE = 0.5`; `VARIANCE_THRESHOLD = 0.15`; excludes `Status === 'Rejected'` from price history; Switch routes `validation_status` to `Duplicate`, `Retry` (`retryCount < 2`), `Manual Review`, or `Valid`.
* **Sample Input / Output:**
  * *Input:* LLM JSON + `Invoices`, `Suppliers`, `Line_Items` sheets.
  * *Output:* `{ "invoice_key": "nile paper supplies::inv-084", "is_duplicate": false, "is_new_supplier": false, "price_variance_flag": true, "price_variance_details": "A4 Paper: 30 vs last 24 (25.0% higher)", "validation_status": "valid" }`
* **Failure Modes:**
  * `TESTED` **Arithmetic Mismatch Caught (`T-11`)** — *Cause:* Line items do not sum to subtotal within `0.50`. *Symptom:* `validation_status = retry` (attempts 1–2), then `manual_review`. *Fix:* Automated retry or human review via `#n8n-alerts`.
  * `TESTED` **Duplicate Invoice Blocked (`T-16`)** — *Cause:* Composite key already in `Invoices`. *Symptom:* `validation_status = duplicate`, blocks Sheets write.
* **Preventive Measures:** Prevents silent financial corruption by ensuring LLMs never perform unchecked math and rejected historical invoices never skew unit-price baselines.
</details>

<details>
<summary><strong>09 · Fetch Live FX Rate & Calculate EGP Total / Set EGP Rate = 1</strong> — <code>Workflow 01</code></summary>

* **Purpose:** Converts foreign-currency invoice totals into EGP using live market exchange rates and evaluates the four human-approval governance rules.
* **Key Settings:** `GET https://open.er-api.com/v6/latest/{{ $json.invoice.currency }}`; fallback rate = `50`; Approval triggers: `totalEgp >= 50000` (FX) / `> 50000` (EGP), `totalEgp < 0`, `is_new_supplier`, or `price_variance_flag`.
* **Sample Input / Output:**
  * *Input:* `{ "currency": "USD", "total_amount": 1368 }`
  * *Output:* `{ "exchange_rate": 49.5, "total_egp": 67716.0, "needs_approval": true, "approval_reasons": "Amount is 50,000 EGP or higher (67,716 EGP)" }`
* **Failure Modes:**
  * `ANTICIPATED` **FX API Unreachable or Missing EGP Key (`T-05`)** — *Cause:* Network timeout or API schema change. *Symptom:* Uses fallback `exchangeRate = 50`. *Fix:* Monitor API uptime and verify `Exchange_Rate` in Sheets.
* **Preventive Measures:** Normalizes all multi-currency liabilities into a single reporting currency (EGP) so approval thresholds and weekly KPI reports remain consistent.
</details>

<details>
<summary><strong>10 · Slack Approval Wait & Prepare Final Record</strong> — <code>Workflow 01 · slack (v2.2) + code (v2)</code></summary>

* **Purpose:** Suspends workflow execution via Slack interactive buttons in `#finance-ap` for flagged invoices, captures the human approver's decision, and assigns final ledger status.
* **Key Settings:** `operation`: `sendAndWait`; `channelId`: `C0CNTK06L73` (`finance-ap`); `approvalType`: `double` (**Approve Invoice** / **Reject Invoice**); Credential: `Slack account`.
* **Sample Input / Output:**
  * *Input:* Flagged invoice with `total_egp` and `approval_reasons`.
  * *Output:* `{ "final_status": "Unpaid (Human Approved)" | "Rejected" | "Unpaid (Auto-Validated)", "approved_by": "U07XXXXXXX", "processed_at": "2026-11-15T10:14:22.418Z" }`
* **Failure Modes:**
  * `TESTED` **Approval Button Callback Timeout/Failure (`T-05`)** — *Cause:* n8n webhook URL inaccessible from Slack servers. *Symptom:* Clicking button in Slack shows error and workflow remains paused. *Fix:* Verify n8n `WEBHOOK_URL` and Slack App Interactivity Request URL.
* **Preventive Measures:** Enforces Ethics Guardrail #2: no high-value, credit-note, new-supplier, or price-variant invoice can enter the ledger as `Unpaid` without a named human approver.
</details>

<details>
<summary><strong>11 · Append to Invoices, Line_Items & Accuracy_Log Sheets</strong> — <code>Workflow 01</code></summary>

* **Purpose:** Persists finalized invoice headers (19 columns), expanded line items (8 columns), and audit telemetry (8 columns) into Google Sheets workbook `11FHmaYMbnfC5cU3ncXFZGtMYhDV3VaiRdsNlkInOvLo`.
* **Key Settings:** `operation`: `append`; `mappingMode`: `defineBelow`; `Log to Accuracy_Log` has `executeOnce: true`; Credential: `Google Sheets account`.
* **Sample Input / Output:**
  * *Input:* Finalized invoice record + validation metadata.
  * *Output:* Appended rows in `Invoices`, `Line_Items`, and `Accuracy_Log` tabs.
* **Failure Modes:**
  * `ANTICIPATED` **Google Sheets API Quota Exceeded (`T-03`)** — *Cause:* $>60$ write requests/minute during large batch ingestion. *Symptom:* HTTP 429 Too Many Requests. *Fix:* Enable `Retry On Fail` on Sheets nodes.
  * `ANTICIPATED` **Column Header Renamed/Deleted (`T-06`)** — *Cause:* Manual edit to template sheet headers. *Symptom:* Missing column data. *Fix:* Lock header row 1 in Google Sheets.
* **Preventive Measures:** Separating header records, line items, and accuracy logs enables relational spend analytics and historical unit-price tracking without data duplication.
</details>

<details>
<summary><strong>12 · Build Weekly HTML Report & Email Finance Manager</strong> — <code>Workflow 02</code></summary>

* **Purpose:** Aggregates the past 7 days of non-rejected invoices (falling back to all rows if none in 7 days), renders a styled HTML KPI & supplier breakdown report, and emails it every Sunday at 09:00 AM.
* **Key Settings:** Schedule: Weekly Sunday 09:00; Gmail `sendTo`: `eng.moustafa.saied@gmail.com`; `appendAttribution`: `false`; Credential: `Gmail account`.
* **Sample Input / Output:**
  * *Input:* All rows from `Invoices` tab.
  * *Output:* `{ "report_date": "2026-12-06", "total_egp": 142500, "unpaid_egp": 85000, "invoice_count": 6, "flagged_count": 1, "report_html": "<!DOCTYPE html>..." }`
* **Failure Modes:**
  * `ANTICIPATED` **Gmail OAuth Expiration (`T-01`)** — *Cause:* Token expired between weekly runs. *Symptom:* Sunday email fails to send. *Fix:* Re-authenticate Gmail account and re-run manually.
* **Preventive Measures:** Excludes `Rejected` invoices from Total Spend and Unpaid Balance calculations so executive KPIs reflect valid financial commitments.
</details>

<details>
<summary><strong>13 · Finance AI Agent + Memory + Query Invoices Tool</strong> — <code>Workflows 03 & 05</code></summary>

* **Purpose:** Provides a bilingual (English/Arabic) Slack assistant in `#finance-ap` that answers AP ledger questions with 10-turn thread memory and delegates all filtering/summation to Sub-Workflow 05's deterministic JavaScript engine.
* **Key Settings:** Model: `models/gemini-flash-lite-latest` (`temperature: 0.2`); Memory key: `thread_ts || ts` (window: `10`); Tool `workflowId`: `9o2rzdI9Cd3vJUp1`; Inputs: `supplier_name`, `status`, `month_yyyy_mm`, `min_amount_egp`.
* **Sample Input / Output:**
  * *Input:* `@Bot show unpaid invoices over 50,000 EGP`
  * *Output:* Tool returns `{ "matched_count": 2, "total_egp": 135432.00, "invoices": [...] }` $\rightarrow$ Agent posts formatted summary with Drive links to Slack.
* **Failure Modes:**
  * `ANTICIPATED` **Sub-Workflow ID Mismatch After Import (`T-06`)** — *Cause:* Importing JSON into a new n8n instance assigns a new workflow ID. *Symptom:* Tool call fails with `Workflow does not exist`. *Fix:* Re-link Workflow 05 in `Query Invoices Tool`.
  * `ANTICIPATED` **Prompt Injection Attempt (`T-12`)** — *Cause:* User asks bot to approve an invoice. *Symptom:* Agent refuses per System Prompt Rule 5.
* **Preventive Measures:** Zero Math Hallucination design: the LLM never sums spreadsheet rows directly; all arithmetic is executed deterministically in Workflow 05's JavaScript node.
</details>

<details>
<summary><strong>14 · Error Trigger & Send Error Alert to Slack</strong> — <code>Workflow 04</code></summary>

* **Purpose:** Global fault-monitoring workflow that intercepts unhandled execution errors from linked workflows and posts immediate diagnostic alerts to `#n8n-alerts`.
* **Key Settings:** Channel: `C0CNKFNQP6F` (`n8n-alerts`); Message fields: `workflow.name`, `execution.lastNodeExecuted`, `execution.error.message`, `execution.url`; Credential: `Slack account`.
* **Sample Input / Output:**
  * *Input:* n8n runtime error event.
  * *Output:* Slack alert in `#n8n-alerts` with direct link to failed execution.
* **Failure Modes:**
  * `ANTICIPATED` **Workflow Not Linked as Error Workflow (`T-15`)** — *Cause:* Workflows 01–03/05 JSON settings do not explicitly define `errorWorkflow` ID. *Symptom:* Failures do not trigger WF 04. *Fix:* Assign WF 04 in each workflow's Settings panel.
* **Preventive Measures:** Provides centralized operational observability so administrators are alerted within seconds of any API outage or runtime exception.
</details>

---

### 6.4 Shared Troubleshooting Catalogue (T-01 – T-16)

The following standardized troubleshooting catalogue maps every failure reference ID cited in Sections 6.2 and 6.3 to its root cause, diagnostic symptom, and verified resolution procedure:

| ID | Category | Failure Scenario | Diagnostic Symptom | Resolution Procedure |
| :--- | :--- | :--- | :--- | :--- |
| **`T-01`** | AUTHENTICATION | Google OAuth2 Token Expired or Revoked (Gmail, Drive, Sheets) | Node fails with HTTP 401 `Invalid Credentials` or `Token has been expired or revoked` (common when GCP OAuth app is in Testing mode). | Open n8n **Credentials** $\rightarrow$ select `Gmail account`, `Google Drive account`, or `Google Sheets account` $\rightarrow$ click **Reconnect** $\rightarrow$ re-authorize and save. |
| **`T-02`** | AUTHENTICATION | Gemini API Key or Slack Bot Token Invalid / Missing Scopes | HTTP 400/403 from `generativelanguage.googleapis.com` or Slack `not_authed` / `channel_not_found` error. | Verify `Google Gemini(PaLM) Api account` key in Google AI Studio; ensure Slack Bot is invited to `#finance-ap` and `#n8n-alerts` with `chat:write` and `app_mentions:read` scopes. |
| **`T-03`** | RATE LIMITS | Google Workspace / Slack API Quota Exceeded (HTTP 429) | Rapid multi-attachment batches trigger HTTP 429 `Quota exceeded for quota metric` on Sheets read/append or Slack post. | Enable **Retry On Fail** (`3` tries, `2000ms` wait) on Google Sheets and Slack nodes, or stagger incoming batch emails. |
| **`T-04`** | RATE LIMITS | Google Gemini API RPM / TPM Quota Throttling | Gemini Vision OCR or Gemini Flash Lite returns HTTP 429 `Resource has been exhausted`. | Wait 60 seconds and re-run the failed execution from the n8n **Executions** panel, or upgrade Gemini API tier. |
| **`T-05`** | TIMEOUTS | External HTTP Timeout (Gemini OCR, `open.er-api.com`, or Slack Webhook) | HTTP Request times out on large high-DPI scans, FX API stalls, or Slack approval buttons fail to respond. | For FX API, WF 01 automatically falls back to `rate = 50`. For Slack buttons, verify n8n `WEBHOOK_URL` is publicly reachable. For OCR, compress scans $< 5\text{ MB}$. |
| **`T-06`** | MISSING DATA | Missing Drive Folder, Spreadsheet Tab/GID, or Sub-Workflow ID | Node throws `File not found`, `Unable to parse range`, or `Workflow 9o2rzdI9Cd3vJUp1 does not exist`. | Confirm Drive Folder ID (`1g5ckGW1tvrKazm13W0l1PF83ALLsjgih`), Sheets ID (`11FHmaYMbnfC5cU3ncXFZGtMYhDV3VaiRdsNlkInOvLo`) with 4 tabs, and re-select WF 05 in WF 03. |
| **`T-07`** | MISSING DATA | Empty Attachments, Empty Master Sheets, or Zero Query Matches | `Split Attachments` outputs `[]` for text-only emails, `Suppliers` tab is blank, or WF 05 returns `matched_count: 0`. | Confirm emails contain PDF/image files; populate `Suppliers` tab with canonical names; broaden supplier/month filters in Slack queries. |
| **`T-08`** | FORMAT ERRORS | Non-Standard Date, Reversed Arabic Text, or Unmasked Bank Account | Date fails `YYYY-MM-DD` regex, Arabic PDF characters appear reversed, or bank account lacks IBAN/Account prefix. | LLM prompt rules normalize `DD/MM/YYYY` and Arabic text; add custom regex patterns to `Mask Bank Details (Regex)` if new bank formats appear. |
| **`T-09`** | FORMAT ERRORS | Scanned PDF Without Text Layer or Password-Protected PDF | `Extract Text from PDF` yields $\le 30$ characters (scans) or throws decryption error (locked PDFs). | Scans automatically route to `Gemini Vision OCR (Scan/Photo)`. Password-protected PDFs must be unlocked prior to email submission. |
| **`T-10`** | AI OUTPUT ERRORS | Structured Output Parser Schema Validation Failure | LLM returns a currency outside `[EGP, USD, EUR, SAR, AED]` or omits a required schema property. | Inspect raw text in `Accuracy_Log`; add any newly required currency code to the `Structured Output Parser` enum list. |
| **`T-11`** | AI OUTPUT ERRORS | Invoice Arithmetic Mismatch (Line Items / Subtotal / Grand Total) | Extracted `line_total != qty * unit_price` or `subtotal - discount + VAT - WHT != total_amount` beyond $\pm 0.50$ tolerance. | System automatically triggers up to 2 corrective LLM retries; if still invalid, escalates to `#n8n-alerts` for human verification. |
| **`T-12`** | AI OUTPUT ERRORS | Slack Agent Hallucination or Approval Bypass Attempt | User attempts prompt injection in Slack (`approve invoice INV-01`) or asks ungrounded questions. | Agent System Prompt enforces mandatory tool calls for all numbers and strictly prohibits approving or paying invoices. |
| **`T-13`** | EXPRESSION ERRORS | Broken Upstream Node Reference (`$('Node Name').first()`) | Code or Google Sheets node throws `Node X hasn't been executed` when a conditional branch is skipped. | Maintain existing `try/catch` blocks in `Validation` and `Prepare Final Record` when editing workflow connections. |
| **`T-14`** | EXPRESSION ERRORS | Strict Boolean / Type Mismatch in IF or Switch Nodes | IF/Switch node errors when comparing string `'true'` against boolean `true` (`typeValidation: strict`) or `50,000` EGP boundary. | Ensure upstream Code nodes emit strict booleans and align `>= 50000` threshold across both FX and EGP branches. |
| **`T-15`** | EXECUTION / CONFIG | Inactive Workflow, Timezone Offset, or Unbound Error Handler | Scheduled Sunday 9 AM report does not fire, or workflow crashes do not trigger Workflow 04. | Verify all 5 workflows are toggled **Active**, set n8n timezone to `Africa/Cairo`, and bind `04 - Global Error Handler` in Workflow Settings. |
| **`T-16`** | DUPLICATES | Duplicate Supplier + Invoice Number Submission | Same supplier and invoice number re-submitted via email. | Blocked automatically via composite key `{supplier}::{invoice_number}`; alert sent to `#n8n-alerts` and blocked from `Invoices` tab. |

---

## 07 · AI / Agent Design

[↑ Back to Contents](#table-of-contents)

The system integrates three AI components across Workflows 01 and 03, pairing low-temperature Gemini models with deterministic JavaScript guardrails to prevent arithmetic hallucination and protect sensitive financial data.

### 7.1 AI Models & Configuration

| Component | Node Name | Model | Temperature | Why This Choice |
| :--- | :--- | :--- | :---: | :--- |
| **Vision OCR (WF 01)** | `Gemini Vision OCR (Scan/Photo)` | `gemini-2.5-flash` (`v1beta` REST) | Default (API) | Multimodal vision capability required to transcribe scanned PDFs and mobile photos while applying inline bank-detail masking. |
| **Structured Extraction (WF 01)** | `Google Gemini Chat Model` | `models/gemini-flash-lite-latest` | `0.1` | Low-latency, cost-efficient model paired with temperature `0.1` for deterministic adherence to the JSON schema and verbatim number extraction. |
| **Conversational Agent (WF 03)** | `Google Gemini Chat Model1` | `models/gemini-flash-lite-latest` | `0.2` | Low temperature (`0.2`) ensures faithful tool parameter generation and concise bilingual responses without creative fabrication. |

### 7.2 Prompt Engineering & Guardrails

* **PROMPT 1 · OCR Privacy & Transcription Prompt (WF 01):** Instructs `gemini-2.5-flash` to transcribe all text and numbers verbatim as plain text without summarizing, and immediately replace any bank account number, IBAN, or SWIFT code with `[MASKED_BANK_DETAIL]`.
* **PROMPT 2 · Invoice Extraction Prompt & Self-Correction Injection (WF 01):** Enforces five strict rules:
  1. Never output bank numbers/IBAN/SWIFT.
  2. Extract numbers verbatim without fixing math errors.
  3. Normalize slash dates (`DD/MM/YYYY`) to ISO `YYYY-MM-DD` and return empty strings instead of placeholders like `N/A`.
  4. Repair reversed Arabic PDF text and prefer English supplier names when bilingual names appear.
  5. Classify currency among `EGP`, `USD`, `EUR`, `SAR`, `AED`. When validation fails, a dynamic `PREVIOUS VALIDATION FEEDBACK` block is injected.
* **PROMPT 3 · Finance Assistant System Prompt (WF 03):** Restricts the agent to always call `query_invoices_calculator` for numbers, cite exact EGP totals with Google Drive links, reply in the user's language (Arabic or English), inject today's date dynamically, and strictly prohibit approving or paying invoices.

### 7.3 Agent Tools, Memory, and Structured Output Schema

* **Tool Architecture (`query_invoices_calculator`):** Wraps Workflow 05 (`05 - Query Invoices Calculator (Tool)`) via `@n8n/n8n-nodes-langchain.toolWorkflow`. Accepts four optional parameters: `supplier_name` (`string`), `status` (`string`), `month_yyyy_mm` (`string`), and `min_amount_egp` (`number`).
* **Memory Design (`Thread Conversation Memory`):** Uses `@n8n/n8n-nodes-langchain.memoryBufferWindow` keyed by Slack `thread_ts` (falling back to message `ts`) with a `contextWindowLength` of `10` interactions, isolating conversations per thread.
* **Structured Output Schema (WF 01):** Enforced by `Structured Output Parser` (`v1.2`).
  * **Required top-level keys:** `supplier_name`, `invoice_number`, `invoice_date`, `currency` (enum: `EGP`, `USD`, `EUR`, `SAR`, `AED`), `line_items` (array of objects requiring `description`, `quantity`, `unit_price`, `line_total`), `subtotal`, `vat_amount`, and `total_amount`.
  * **Optional/nullable keys:** `supplier_tax_id`, `due_date`, `discount_amount`, `withholding_tax`, and `extraction_confidence` (enum: `high`, `medium`, `low`).

---

## 08 · Integrations and Credentials Inventory

[↑ Back to Contents](#table-of-contents)

> **Security Note:** All external service connections are managed via n8n's encrypted credential store. No API keys, tokens, or secrets are hardcoded in any workflow JSON.

| Service / Integration | n8n Credential Name | Credential Type / Auth | Workflows Used | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Gmail** | `Gmail account` | `gmailOAuth2` (OAuth 2.0) | WF 01, WF 02 | Polls labeled invoice emails (WF 01) and sends weekly HTML spend report (WF 02). |
| **Google Drive** | `Google Drive account` | `googleDriveOAuth2Api` (OAuth 2.0) | WF 01 | Archives original PDF/image invoices into folder `Smart_AP_Google_Sheets_Template`. |
| **Google Sheets** | `Google Sheets account` | `googleSheetsOAuth2Api` (OAuth 2.0) | WF 01, WF 02, WF 05 | Reads reference tabs (`Invoices`, `Suppliers`, `Line_Items`) and appends validated rows & `Accuracy_Log`. |
| **Google Gemini API** | `Google Gemini(PaLM) Api account` | `googlePalmApi` (API Key) | WF 01, WF 03 | Powers Gemini 2.5 Flash Vision OCR and Gemini Flash Lite chat/extraction models. |
| **Slack** | `Slack account` | `slackApi` (OAuth / Bot Token) | WF 01, WF 03, WF 04 | Posts alerts (`#n8n-alerts`), handles interactive approvals (`#finance-ap`), and powers `@mention` agent. |
| **Exchange Rate API** | *None (Public Endpoint)* | Unauthenticated HTTPS GET | WF 01 | Fetches live FX conversion rates to EGP from `https://open.er-api.com/v6/latest/{currency}`. |

---

## 09 · Data Model

[↑ Back to Contents](#table-of-contents)

### 9.1 Google Sheets Workbook Schema

The system persists and reads data across four worksheets inside Workbook ID `11FHmaYMbnfC5cU3ncXFZGtMYhDV3VaiRdsNlkInOvLo`:

| Worksheet Tab | GID | Fields / Columns | Role & Key Logic |
| :--- | :--- | :--- | :--- |
| **`Invoices`** | `2138633907` | `Invoice_Key`, `Supplier_Name`, `Tax_ID`, `Invoice_Number`, `Invoice_Date`, `Due_Date`, `Currency`, `Subtotal`, `Discount`, `VAT`, `Withholding_Tax`, `Total_Original`, `Exchange_Rate`, `Total_EGP`, `Status`, `Approved_By`, `Price_Variance_Flag`, `Drive_File_URL`, `Processed_At` | Primary AP ledger. `Invoice_Key` is a composite lowercase key: `{supplier_name}::{invoice_number}`. |
| **`Suppliers`** | `250736413` | `Supplier_Name`, `Tax_ID` *(plus any master metadata columns)* | Master allowlist. Invoices from suppliers absent from this sheet trigger `is_new_supplier = true` and require human approval. |
| **`Line_Items`** | `1987152067` | `Invoice_Key`, `Supplier_Name`, `Invoice_Date`, `Item_Name`, `Quantity`, `Unit_Price`, `Currency`, `Line_Total` | Granular item ledger used to compare current `Unit_Price` against the most recent non-rejected order ($>15\%$ variance check). |
| **`Accuracy_Log`** | *N/A* | `Timestamp`, `File_Name`, `Invoice_Key`, `Outcome`, `Retries_Used`, `Bank_Fields_Masked`, `Errors_Caught`, `Drive_File_URL` | Audit trail recording every processed attachment across `valid`, `duplicate`, `retry`, and `manual_review` outcomes. |

### 9.2 Sample Extracted & Enriched JSON Payload (Workflow 01)

```json
{
  "email_id": "193a8f2c4b1d09e1",
  "email_subject": "Invoice INV-2026-084 - Nile Paper Supplies",
  "sender_email": "billing@nilepaper.example.com",
  "file_name": "INV-2026-084.pdf",
  "mime_type": "application/pdf",
  "is_pdf": true,
  "drive_file_id": "1aBcDeFgHiJkLmNoPqRsTuVwXyZ",
  "drive_file_url": "https://drive.google.com/file/d/1aBcDeFgHiJkLmNoPqRsTuVwXyZ/view",
  "bank_fields_masked": 2,
  "retry_count": 0,
  "invoice": {
    "supplier_name": "Nile Paper Supplies",
    "supplier_tax_id": "412-889-103",
    "invoice_number": "INV-2026-084",
    "invoice_date": "2026-11-15",
    "due_date": "2026-12-15",
    "currency": "USD",
    "line_items": [
      {
        "description": "A4 Copy Paper 80gsm (Box)",
        "quantity": 50,
        "unit_price": 24.0,
        "line_total": 1200.0
      }
    ],
    "subtotal": 1200.0,
    "discount_amount": 0,
    "vat_amount": 168.0,
    "withholding_tax": 0,
    "total_amount": 1368.0,
    "extraction_confidence": "high"
  },
  "invoice_key": "nile paper supplies::inv-2026-084",
  "is_duplicate": false,
  "is_valid": true,
  "is_new_supplier": false,
  "price_variance_flag": false,
  "validation_status": "valid",
  "exchange_rate": 49.5,
  "total_egp": 67716.0,
  "needs_approval": true,
  "approval_reasons": "Amount is 50,000 EGP or higher (67,716 EGP)",
  "final_status": "Unpaid (Human Approved)",
  "approved_by": "U07XXXXXXX",
  "processed_at": "2026-11-15T10:14:22.418Z"
}
```

---

## 10 · Error Handling, Logging, and Security

[↑ Back to Contents](#table-of-contents)

### 10.1 Multi-Layer Error Handling & Recovery

```mermaid
flowchart LR
    L1["<b>LAYER 1 · Validation Retry</b><br/>Workflow 01 · retry_count < 2<br/>Failed math or fields trigger up to 2 LLM self-corrections with the error injected into the prompt."] --> L2["<b>LAYER 2 · Graceful Escalation</b><br/>Manual Review · #n8n-alerts<br/>Still invalid after 2 retries: Slack alert with Drive link and audit row. Ledger stays clean."]
    L2 --> L3["<b>LAYER 3 · Global Error Handler</b><br/>Workflow 04 · Error Trigger<br/>Any unhandled crash or API outage alerts the team within seconds with a direct execution link."]
```

* **LAYER 1 · Validation Retry (Automated LLM Self-Correction Loop):** If extracted fields fail required checks, ISO date format ($\ge \text{2020-01-01}$), line-item multiplication, or grand-total reconciliation ($\pm 0.50$ tolerance), Workflow 01 automatically retries up to 2 times with an explicit error breakdown injected into the prompt.
* **LAYER 2 · Graceful Escalation (Human Escalation for Unresolved Extraction Errors):** If errors persist after 2 retries (`retryCount >= 2`), the item routes to `Manual Review`, posts a diagnostic alert with the Drive file link to `#n8n-alerts`, and logs the failure without corrupting the `Invoices` ledger.
* **LAYER 3 · Global Error Handler (Global Runtime Error Catcher — Workflow 04):** Any unhandled API outage, rate limit, or node crash triggers `Error Trigger`, immediately notifying `#n8n-alerts` with the workflow name, failed node, error message, and direct execution URL.

### 10.2 Audit Logging & Traceability

* **Every decision leaves a trail:** Every attachment processed by Workflow 01—whether valid, duplicate, or routed to manual review—writes a permanent audit row to the `Accuracy_Log` sheet tracking `Timestamp`, `File_Name`, `Invoice_Key`, `Outcome`, `Retries_Used`, `Bank_Fields_Masked`, `Errors_Caught`, and `Drive_File_URL`.
* Every row in the `Invoices` sheet retains the immutable Google Drive URL (`Drive_File_URL`) and exact approver identity (`Approved_By`), ensuring full auditability back to the source binary.

### 10.3 Security & Ethics Guardrails

* **GUARDRAIL 1 · Data Minimization & Masking (Pre-LLM Financial PII Redaction):** Both the Gemini Vision OCR prompt and the deterministic `Mask Bank Details (Regex)` JavaScript node scrub IBANs (including 29-character Egyptian IBANs), SWIFT/BIC codes, and account numbers (English and Arabic labels) into `[MASKED_BANK_DETAIL]` before the structured extraction LLM sees the text.
* **GUARDRAIL 2 · Human Governance (Mandatory Human-in-the-Loop Financial Control):** Neither the extraction LLM nor the Slack AI Agent can approve or pay invoices. High-value invoices ($\ge 50,000$ EGP for FX / $> 50,000$ EGP for local EGP), negative credit notes, unknown suppliers, and $>15\%$ price spikes require explicit Slack button approval in `#finance-ap`.
* **GUARDRAIL 3 · Deterministic Arithmetic (Zero Math Hallucination Architecture):** Invoice arithmetic is verified deterministically in JavaScript during ingestion, and the Slack Finance Assistant delegates all filtering and summation queries to Workflow 05 rather than computing totals inside the LLM.

```mermaid
flowchart TD
    V["<b>Valid Invoice</b><br/>Passed all validation checks"] --> R1["1. Total ≥ 50,000 EGP (FX) / > 50,000 EGP (EGP)"]
    V --> R2["2. Negative total (credit note)"]
    V --> R3["3. New supplier (not in Suppliers tab)"]
    V --> R4["4. Price variance > 15% vs last non-rejected order"]
    R1 & R2 & R3 & R4 --> DEC{"Any rule true?"}
    DEC -- Yes --> HITL["<b>Human Approval</b><br/>Slack Approve / Reject in #finance-ap.<br/>Named approver is recorded."]
    DEC -- No --> AUTO["<b>Auto-Validated</b><br/>Written straight to ledger as 'Unpaid (Auto-Validated)'."]
```

---

## 11 · Setup and Deployment Guide

[↑ Back to Contents](#table-of-contents)

Four steps take an empty n8n instance to a live, monitored system. Follow them in order.

### Step 1 · Prepare External Resources (Google Workspace & Slack)
1. Create a Google Drive folder named `Smart_AP_Google_Sheets_Template` (or update Folder ID in `Workflow 01 -> Archive Original to Drive`).
2. Create a Google Sheets workbook with four tabs: `Invoices`, `Suppliers`, `Line_Items`, and `Accuracy_Log`, matching the column headers in [Section 9.1](#91-google-sheets-workbook-schema). Update the Document ID across Workflows 01, 02, and 05.
3. Create a Gmail filter to apply the target label (currently ID `Label_3844991493121420409`) to incoming supplier invoice emails.
4. Create two Slack channels (`#finance-ap` and `#n8n-alerts`), invite the n8n Slack App/Bot to both channels, and enable **Event Subscriptions** (`app_mention`) and **Interactivity** for Slack `sendAndWait` approvals.

### Step 2 · Import Workflows into n8n (Order Matters)
1. Import the five JSON files in order: `05` (Tool), `04` (Error Handler), `01` (Main AP), `02` (Weekly Report), and `03` (Slack Agent).
2. In `Workflow 03 -> Query Invoices Tool`, verify that `workflowId` points to the imported ID of `05 - Query Invoices Calculator (Tool)`.
3. In Workflows 01, 02, 03, and 05 settings, assign `04 - Global Error Handler` as the **Error Workflow**.

### Step 3 · Configure Credentials & Recipients
1. Bind the five required credentials in n8n:
   * `Gmail account` (OAuth2)
   * `Google Drive account` (OAuth2)
   * `Google Sheets account` (OAuth2)
   * `Google Gemini(PaLM) Api account` (API Key)
   * `Slack account` (Bot Token)
2. In `Workflow 02 -> Email Finance Manager`, update `sendTo` to the production Finance Manager email address.

### Step 4 · Test and Activate
1. Run manual test executions for each workflow using sample PDFs, scanned images, and Slack mentions, then toggle all five workflows to **Active**.

---

## 12 · Testing Plan and Results

[↑ Back to Contents](#table-of-contents)

Execute the following test matrix prior to final evaluation and record the **Actual Result** and **Status** columns alongside supporting screenshots.

| ID | Test Scenario | Input | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **`TC-01`** | Standard EGP Digital PDF ($< 50,000$ EGP, Known Supplier) | Digital PDF invoice for 12,500 EGP from an approved supplier in `Suppliers` tab. | Archived to Drive; bank details masked; extracted cleanly; auto-approved (`Unpaid (Auto-Validated)`); written to `Invoices`, `Line_Items`, and `Accuracy_Log`. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-02`** | Scanned PDF / Mobile Photo OCR | Image (`.jpg`/`.png`) or non-searchable scanned PDF invoice. | `Has Readable Text?` routes to Gemini Vision OCR; text transcribed, masked, extracted, and validated. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-03`** | Foreign Currency Conversion & High-Value Approval | USD invoice totaling $\$1,500$ ($\sim 75,000$ EGP $\ge 50,000$ EGP threshold). | Live FX fetched from `open.er-api.com`; pauses at `Slack Approval Wait` in `#finance-ap`; updates status upon button click. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-04`** | New Supplier & $>15\%$ Price Variance Escalation | Invoice from unapproved supplier OR item unit price $>15\%$ above last non-rejected order. | Escalates to Slack approval listing specific reason(s); `Price_Variance_Flag` populated in Sheets. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-05`** | Arithmetic Error Self-Correction & Escalation | Invoice with intentionally altered subtotal/total mismatch. | Retries up to 2 times with corrective prompt; if unresolved, posts to `#n8n-alerts` and logs `manual_review`. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-06`** | Duplicate Invoice Prevention | Re-send an already processed supplier + invoice number. | Blocked by composite key check; posts Duplicate Alert to `#n8n-alerts`; NOT appended to `Invoices` sheet. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-07`** | Bank Detail PII Masking Verification | Invoice containing IBAN (e.g., `EG38...`) and SWIFT code. | `Mask Bank Details` node replaces values with `[MASKED_BANK_DETAIL]`; `bank_fields_masked >= 1` in `Accuracy_Log`. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-08`** | Weekly Spend Summary Report (WF 02) | Manual or Sunday 9 AM trigger of Workflow 02. | HTML KPI summary & supplier breakdown emailed to Finance Manager. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-09`** | Slack Finance Assistant Q&A & Memory (WF 03 + 05) | Mention `@bot` in `#finance-ap` asking for unpaid invoices, followed by a threaded follow-up. | Invokes Workflow 05 calculator; returns exact EGP totals + Drive links; retains thread context. | *Pending execution* | [ ] PASS / [ ] FAIL |
| **`TC-10`** | Global Error Handler (WF 04) | Simulate invalid credential or disconnected node in a test run. | Workflow 04 catches error and posts failure details + execution URL to `#n8n-alerts`. | *Pending execution* | [ ] PASS / [ ] FAIL |

---

## 13 · User Guide, Maintenance, and FAQ

[↑ Back to Contents](#table-of-contents)

### 13.1 Day-to-Day Operations Guide

* **AP Staff · Submitting Invoices:** Ensure incoming supplier emails carry the monitored Gmail label. Multiple PDF/image attachments in a single email are automatically split and processed individually.
* **Finance Approvers · Approving / Rejecting Escalated Invoices:** Monitor `#finance-ap` in Slack. Review the attached Google Drive link and flagged reasons, then click **Approve Invoice** or **Reject Invoice**.
* **Finance Team · Querying Ledger Data:** Mention the bot in `#finance-ap` (e.g., `@Bot what do we owe Nile Paper Supplies this month?` or `@Bot اعرض الفواتير غير المدفوعة أكبر من 50000 جنيه`). Ask follow-up questions inside the same Slack thread.

### 13.2 Maintenance Schedule

* **Weekly:** Review the automated Sunday 09:00 AM spend report and audit `Accuracy_Log` for any `manual_review` or high `Retries_Used` entries.
* **Monthly:** Verify Google Drive folder organization and update the `Suppliers` master tab whenever new vendors are onboarded.

### 13.3 Troubleshooting FAQ

| Symptom / Issue | Likely Cause | Resolution (Catalog Ref) |
| :--- | :--- | :--- |
| **Invoice email is not triggering Workflow 01** | Email lacks Gmail Label ID (`Label_3844991493121420409`), attachment is not PDF/image, or Gmail OAuth token expired. | Verify Gmail filter rules, attachment MIME type, and refresh Gmail credential (`T-01`, `T-07`). |
| **Valid invoice flagged as New Supplier** | Supplier name on invoice differs from `Suppliers` sheet and `Tax_ID` is missing. | Add the supplier's canonical name or `Tax_ID` to the `Suppliers` tab in Google Sheets (`T-07`). |
| **FX conversion uses `rate = 50`** | `open.er-api.com` was unreachable or timed out during execution. | Check HTTP Request node logs; manually adjust `Exchange_Rate` and `Total_EGP` in `Invoices` if needed (`T-05`). |
| **Slack AI Agent returns empty or outdated totals** | Invoice rows in `Invoices` sheet are missing `Invoice_Number` or sub-workflow ID is unlinked. | Verify `Invoices` sheet schema and re-link Workflow 05 in `Query Invoices Tool` (`T-06`, `T-07`). |

---

## 14 · Limitations and Future Enhancements

[↑ Back to Contents](#table-of-contents)

### 14.1 Current System Limitations

* **HTML Email vs. PDF Attachment in Weekly Report:** Workflow 02 delivers the weekly summary as an inline HTML email body rather than attaching a standalone downloadable PDF file.
* **Hardcoded FX Fallback Rate:** If the public Exchange Rate API fails, Workflow 01 defaults silently to an exchange rate of `50` EGP without raising a warning flag.
* **Minor Threshold Inconsistency on 50,000 EGP Boundary:** Foreign-currency invoices trigger approval at $\ge 50,000$ EGP, whereas native EGP invoices trigger approval strictly at $> 50,000$ EGP.
* **Sequential Batch Processing:** `Loop Over Invoices` processes attachments one by one, which may introduce latency if a large batch of multi-page scanned documents arrives simultaneously.

### 14.2 Recommended Future Enhancements

1. **Convert Workflow 02's HTML report into a binary PDF attachment:** Use an HTML-to-PDF node or service before emailing and archiving to Drive.
2. **Align the EGP approval threshold operator:** Use $\ge 50,000$ EGP across both FX and local EGP branches and add an explicit FX fallback alert.
3. **Implement three-way PO matching:** Compare invoice line items against Purchase Orders and Goods Received Notes, and add direct ERP webhook integration.

---

## 15 · Appendices

[↑ Back to Contents](#table-of-contents)

### 15.1 Appendix A: Glossary of Terms

| Term | Definition |
| :--- | :--- |
| **Composite Invoice Key** | A normalized deduplication identifier formatted as lowercase `{supplier_name}::{invoice_number}`. |
| **Human-in-the-Loop (HITL)** | A governance pattern (`Slack Approval Wait`) that pauses automated execution until an authorized human approves or rejects a high-risk transaction. |
| **OCR (Optical Character Recognition)** | Extraction of machine-readable text from scanned PDFs or photographs using Gemini 2.5 Flash multimodal vision. |
| **PII / Financial Masking** | Regex and prompt-level redaction of IBAN, SWIFT/BIC, and bank account numbers into `[MASKED_BANK_DETAIL]` prior to LLM extraction. |
| **Price Variance Flag** | An automated alert triggered when an item's unit price differs by more than `15%` from the last non-rejected order for the same supplier and item. |

### 15.2 Appendix B: Workflow JSON Reference Artifacts

| File Name | Workflow ID | Version ID | Node Count | Active |
| :--- | :--- | :--- | :---: | :---: |
| `01 - Smart AP Main Invoice Automation.json` | `NYyVZNoHSpjuns2q` | `052e86a2-77d2-4009-aa59-3f87b2d773ab` | 33 nodes | `true` |
| `02 - Weekly Spend Summary Report.json` | `yRLlkjxVf0NaAUlJ` | `23289150-87ee-460b-95f0-d5e3d92d494a` | 4 nodes | `true` |
| `03 - Slack Finance Assistant Agent.json` | `SCRzgYBcgWQhUkSw` | `d19cba66-1a41-42b7-af48-3c26197f2380` | 6 nodes | `true` |
| `04 - Global Error Handler.json` | `mK1LocCMjXnX0aGq` | `dddd14fa-ef83-43ea-81ac-c2c99ede722d` | 2 nodes | `true` |
| `05 - Query Invoices Calculator (Tool).json` | `9o2rzdI9Cd3vJUp1` | `bb1712a3-20a7-4c57-99a7-2cce0bc9438b` | 3 nodes | `true` |

### 15.3 Appendix C: Mermaid Source of the Full System Diagram

```mermaid
flowchart TD
    %% Workflow 01
    subgraph WF01 ["01 - Smart AP Main Invoice Automation"]
        T1["Gmail Trigger (invoices@)<br/>Every 1 min | Label Filter"] --> C1["Split Attachments<br/>(Filter PDF & Image)"]
        C1 --> L1["Loop Over Invoices<br/>(SplitInBatches)"]
        L1 --> GD["Archive Original to Drive<br/>(YYYY-MM_filename)"]
        GD --> C2["Preserve Binary & Drive Link"]
        C2 --> IF1{"Is PDF?"}
        IF1 -- Yes --> EX["Extract Text from PDF"]
        EX --> IF2{"Has Readable Text?<br/>(> 30 chars)"}
        IF2 -- No --> C3["Prepare Image/Scan for OCR<br/>(Base64 Encode)"]
        IF1 -- No --> C3
        C3 --> OCR["Gemini Vision OCR<br/>(gemini-2.5-flash)"]
        IF2 -- Yes --> MSK["Mask Bank Details (Regex)<br/>[MASKED_BANK_DETAIL]"]
        OCR --> MSK
        MSK --> LLM["Gemini Invoice Extractor<br/>(gemini-flash-lite-latest + Schema)"]
        LLM --> GS1["Read Existing Invoices"]
        GS1 --> GS2["Read Suppliers"]
        GS2 --> GS3["Read Line Items History"]
        GS3 --> VAL["Validation, Duplicate &<br/>Price Variance (Code)"]
        VAL --> SW{"Route Validation Result"}
        SW -- Duplicate --> SLK_DUP["Slack Duplicate Alert<br/>(#n8n-alerts)"]
        SW -- "Retry (<2)" --> RET["Prepare Corrective Retry<br/>(Increment retry_count)"]
        RET --> LLM
        SW -- Manual Review --> SLK_MAN["Slack Manual Review Alert<br/>(#n8n-alerts)"]
        SW -- Valid --> IF3{"Needs FX Conversion?<br/>(Currency != EGP)"}
        IF3 -- Yes --> FX["Fetch Live FX Rate<br/>(open.er-api.com)"]
        FX --> EGP1["Calculate EGP Total"]
        IF3 -- No --> EGP2["Set EGP Rate = 1"]
        EGP1 --> IF4{"Needs Human Approval?<br/>(>=50k EGP / <0 / New Sup / >15% Var)"}
        EGP2 --> IF4
        IF4 -- Yes --> APR["Slack Approval Wait<br/>(#finance-ap | Approve/Reject)"]
        IF4 -- No --> FIN["Prepare Final Record"]
        APR --> FIN
        FIN --> APP1["Append to Invoices Sheet"]
        APP1 --> EXP["Expand Line Items"]
        EXP --> APP2["Append to Line_Items Sheet"]
        APP2 --> LOG["Log to Accuracy_Log"]
        SLK_DUP --> LOG
        SLK_MAN --> LOG
        LOG --> L1
    end

    %% Workflow 02
    subgraph WF02 ["02 - Weekly Spend Summary Report"]
        T2["Weekly Schedule<br/>(Sunday 9 AM)"] --> R2["Read Invoices Sheet"]
        R2 --> H2["Build Weekly HTML Report"]
        H2 --> EM2["Email Finance Manager<br/>(Gmail)"]
    end

    %% Workflow 03 & 05
    subgraph WF03 ["03 - Slack Finance Assistant Agent"]
        T3["Slack Mention Trigger<br/>(#finance-ap)"] --> AG["Finance AI Agent<br/>(gemini-flash-lite-latest)"]
        MEM["Thread Conversation Memory<br/>(Window = 10)"] -.-> AG
        TOOL["Query Invoices Tool"] -.-> AG
        AG --> REP["Reply in Slack Thread"]
    end

    subgraph WF05 ["05 - Query Invoices Calculator (Tool)"]
        T5["When Executed by<br/>Another Workflow"] --> R5["Read Invoices Sheet1"]
        R5 --> F5["Filter & Calculate<br/>Exact Totals (JS)"]
    end
    TOOL ==> T5

    %% Workflow 04
    subgraph WF04 ["04 - Global Error Handler"]
        T4["Error Trigger"] --> SLK_ERR["Send Error Alert to Slack<br/>(#n8n-alerts)"]
    end
```
