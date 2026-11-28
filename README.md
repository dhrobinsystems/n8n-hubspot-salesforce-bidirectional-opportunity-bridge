# n8n-hubspot-salesforce-bidirectional-opportunity-bridge

**Conflict-aware bidirectional sync engine in n8n bridging HubSpot marketing/SDR qualification and Salesforce enterprise opportunities—enforcing field-ownership precedence, HMAC-signed loop-prevention tokens, and strict stage-mapping validation.**

```
+-----------------------+       +-----------------------------------+       +-----------------------+
|  HubSpot Deals & SDR  | ----> |  n8n Bidirectional Bridge         | ----> |  Salesforce Enterprise|
|  Qualification        |       |  1. Auth & HMAC Loop-Echo Guard   |       |  Opportunities        |
|  (MQL, SDR Qualified, | <---- |  2. Stage-Mapping Validator       | <---- |  (Stage, Amount,      |
|   Deal Stage)         |       |  3. Field-Ownership Precedence    |       |   CloseDate)          |
+-----------------------+       +-----------------+-----------------+       +-----------------------+
                                                  |
                                                  v
                                    +---------------------------+
                                    |  Slack RevOps Alerting      |
                                    |  (Conflicts & API Errors) |
                                    +---------------------------+
```

---

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Bidirectional integrations between HubSpot and Salesforce frequently break in enterprise revenue operations when both CRMs write to overlapping deal and opportunity fields without explicit ownership rules. A marketing automation update in HubSpot can overwrite a rep's negotiated deal amount in Salesforce, or a Salesforce stage change can bounce back to HubSpot and trigger an infinite webhook loop.

| Operational Problem | Naive Sync Failure Mode | Architectural Solution in This Bridge |
| :--- | :--- | :--- |
| **Infinite Sync Loops** | HubSpot updates Salesforce, which fires a workflow back to HubSpot, repeating until API quotas fail. | Signs every outbound payload with an HMAC-SHA256 `bridge_sync_token` and inspects inbound tokens via constant-time comparison (`crypto.timingSafeEqual`) to suppress self-originated echo events immediately. |
| **Field Overwrites & Clobbering** | Last-write-wins blindly overwrites Salesforce `Amount` or `CloseDate` from HubSpot, or clobbers HubSpot MQL/SDR qualification data from Salesforce. | Enforces explicit field-ownership precedence: HubSpot owns SDR/MQL qualification properties (`hs_sdr_qualified`, `hubspot_score`, qualification notes) while Salesforce owns commercial opportunity fields (`Amount`, `CloseDate`, `StageName`). |
| **Invalid Stage Transitions** | Unmapped or custom pipeline stage strings cause downstream API `400`/`422` errors or corrupt funnel reporting. | Validates incoming stages against a deterministic bidirectional stage map before any write occurs, rejecting unmapped stages when `STRICT_STAGE_VALIDATION=true`. |
| **Conflict Blindness** | Conflicting updates between systems disappear silently or overwrite data without visibility. | Records structured conflict entries in `ownership_resolution.conflicts` and optionally alerts RevOps on Slack when `ENABLE_SLACK_ALERTS=true`. |
| **Accidental Live Mutations** | Testing webhooks against production HubSpot or Salesforce instances creates or modifies live revenue records. | Defaults to `SANDBOX_MODE=true` so incoming events are validated, mapped, and simulated in dry-run mode until explicitly promoted. |

---

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### Visual Flow Diagram (Mermaid)

```mermaid
flowchart TD
    A["Inbound CRM Event Webhook (POST)"] --> B["Normalize Event & Enforce Loop Guard"]
    B --> C{"Gate: Valid Non-Loop Event?"}
    C -- "No (Auth / Loop / Invalid)" --> D["Build Ingress Disposition"]
    D --> E["Respond Ingress Disposition"]
    C -- "Yes" --> F["Validate Stage & Resolve Precedence"]
    F --> G{"Gate: Stage & Sync Policy Passed?"}
    G -- "No" --> H["Build Stage/Policy Rejection"]
    H --> I["Respond Policy Gate Rejection"]
    G -- "Yes" --> J{"Gate: SANDBOX_MODE Active?"}
    J -- "True (Default)" --> K["Simulate Target CRM Sync (Sandbox)"]
    J -- "False (Live)" --> L{"Route: Target Is Salesforce?"}
    L -- "Salesforce" --> M["Upsert Salesforce Opportunity"]
    L -- "HubSpot" --> N["Upsert HubSpot Deal"]
    K --> O["Finalize Sync & Alert State"]
    M --> O
    N --> O
    O --> P{"Gate: Emit Slack Alert?"}
    P -- "Yes" --> Q["Notify RevOps Channel (Slack)"]
    P -- "No" --> R["Respond Sync Outcome"]
    Q --> R
```

### Stage-by-Stage Node Breakdown

1. **Triggers, Config & Loop-Prevention Normalization**
   - **`Inbound CRM Event Webhook`**: Receives `POST` events at `/webhook/hs-sf-opp-bridge` from HubSpot workflows, Salesforce flows/outbound webhooks, or an integration gateway.
   - **`Normalize Event & Enforce Loop Guard`**: Reads runtime flags from `$env`, verifies `X-Bridge-Secret` using `crypto.timingSafeEqual`, computes the expected HMAC-SHA256 loop token for `bridge_sync_token` / `X-Bridge-Origin-Token`, identifies `source_system` (`hubspot` or `salesforce`) and `target_system`, and normalizes stage, amount, close date, qualification flags, and timestamps.
   - **`Gate: Valid Non-Loop Event?`**: Routes unauthorized requests (`401`), malformed payloads (`400`), and suppressed loop echoes (`200`) to **`Build Ingress Disposition`** and **`Respond Ingress Disposition`**.

2. **Stage-Mapping Validation & Field-Ownership Precedence**
   - **`Validate Stage & Resolve Precedence`**:
     - Maps HubSpot deal stages to Salesforce Opportunity stages (`hsToSfStageMap`) and Salesforce Opportunity stages to HubSpot deal stages (`sfToHsStageMap`).
     - Enforces `STRICT_STAGE_VALIDATION` so unmapped stages fail cleanly instead of writing invalid stage names.
     - Resolves field ownership and timestamp precedence (`source_ts >= target_ts`), flagging non-authoritative overwrites in `ownership_resolution.conflicts`.
     - Generates a fresh HMAC-SHA256 `bridge_sync_token` for the target system to prevent echo loops on the return leg.
   - **`Gate: Stage & Sync Policy Passed?`**: Rejects policy or stage failures (`422`) via **`Build Stage/Policy Rejection`** and **`Respond Policy Gate Rejection`**.

3. **Rate Limits, Retries, Target CRM Writes & Reporting**
   - **`Gate: SANDBOX_MODE Active?`**: When `true`, routes to **`Simulate Target CRM Sync (Sandbox)`** without touching HubSpot or Salesforce.
   - **`Route: Target Is Salesforce?`**: Dispatches live writes either to **`Upsert Salesforce Opportunity`** (`PATCH` by external key `External_Opp_Key__c`) or **`Upsert HubSpot Deal`** (`POST /crm/v3/objects/deals/batch/upsert`). Both HTTP nodes use `continueOnFail: true` and timeout guards (`15000ms`) so transient CRM errors do not crash the bridge.
   - **`Finalize Sync & Alert State` & `Notify RevOps Channel (Slack)`**: Consolidates sync status and detected conflicts, optionally posts a RevOps alert to `YOUR_SLACK_CHANNEL_NAME` when `ENABLE_SLACK_ALERTS=true`, and returns a structured JSON summary via **`Respond Sync Outcome`**.

---

## Prerequisites & Required Scopes / Credentials

### Runtime & n8n Requirements
- **n8n Version:** `v1.40.0` or later (self-hosted or n8n Cloud with `crypto` available in Code nodes).
- **Pre-Run Checklist:**
  - Confirm `SANDBOX_MODE=true` on initial import.
  - Set a strong `BRIDGE_LOOP_SECRET` and `BRIDGE_SHARED_SECRET`.
  - Confirm custom external-key and bridge-token fields exist in both HubSpot and Salesforce before enabling live writes.

### HubSpot Credential & Schema Requirements
- **Credential Type:** HubSpot Private App / OAuth (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`).
- **Required Scopes:** `crm.objects.deals.read`, `crm.objects.deals.write`, `crm.schemas.deals.read`.
- **Recommended Custom Deal Properties:** `bridge_opportunity_key`, `bridge_origin_system`, `bridge_sync_token`, `bridge_last_synced_at`, `hs_sdr_qualified`, `hubspot_score`.

### Salesforce & Slack Credential Requirements
- **Salesforce Credential:** Salesforce OAuth2 API (`YOUR_SALESFORCE_CREDENTIAL` / `YOUR_SALESFORCE_CREDENTIAL_ID`) with API access (`api`, `refresh_token`/`offline_access`) and read/edit permissions on `Opportunity` plus external ID field `External_Opp_Key__c`.
- **Slack Credential (Optional):** Slack Bot token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) with `chat:write` scope for `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Configure Environment Variables
Copy `.env.example` to `.env` in your n8n runtime environment and set `BRIDGE_SHARED_SECRET` and `BRIDGE_LOOP_SECRET` while keeping `SANDBOX_MODE=true`.

### Step 2: Import Workflow & Bind Credentials
1. In n8n, select **Workflows → Import from File** and import `workflow.json`.
2. Attach `YOUR_HUBSPOT_CREDENTIAL`, `YOUR_SALESFORCE_CREDENTIAL`, and (if enabled) `YOUR_SLACK_CREDENTIAL`.
3. Keep `SANDBOX_MODE=true` and activate the workflow.

### Step 3: Run Sandbox Dry-Run Test
Send a synthetic HubSpot-to-Salesforce test payload (`zzz_TEST_` prefix and `.invalid` email):

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hs-sf-opp-bridge" \
  -H "Content-Type: application/json" \
  -H "X-Bridge-Secret: YOUR_BRIDGE_SHARED_SECRET" \
  -d '{
    "source_system": "hubspot",
    "opportunity_key": "zzz_TEST_OPP_1001",
    "record": {
      "email": "zzz_TEST_buyer@example.invalid",
      "dealstage": "presentationscheduled",
      "amount": 45000,
      "close_date": "2026-12-20",
      "updated_at": "2026-11-28T16:00:00.000Z",
      "sdr_qualified": true,
      "mql_score": 88,
      "qualification_notes": "Synthetic test discovery call completed with technical lead."
    },
    "target_snapshot": {
      "StageName": "Qualification",
      "Amount": 50000,
      "CloseDate": "2026-12-31",
      "updated_at": "2026-11-28T15:00:00.000Z"
    }
  }'
```

Verify that the response returns `"ok": true`, `"sandbox_mode": true`, `"mapped_stage": "Proposal/Price Quote"`, and records the `SALESFORCE_OWNS_AMOUNT` conflict without writing to live CRM records.

### Step 4: Controlled Live Cutover
1. Verify `External_Opp_Key__c` on Salesforce `Opportunity` and `bridge_opportunity_key` on HubSpot `Deal`.
2. Set `SANDBOX_MODE=false` in `.env` and restart n8n.
3. Run one synthetic smoke test (`zzz_TEST_OPP_SMOKE`) and confirm the target record updates and carries `bridge_sync_token`, then clean up the synthetic test record.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | Boolean | `true` | Yes | Skips live HubSpot and Salesforce writes when `true` and returns a simulated sync result. |
| `STRICT_STAGE_VALIDATION` | Boolean | `true` | Yes | Rejects events with unmapped stage names (`422`) when `true`; allows partial field sync when `false`. |
| `BRIDGE_SHARED_SECRET` | String | — | Recommended | Expected `X-Bridge-Secret` header value; verified via `crypto.timingSafeEqual`. |
| `BRIDGE_LOOP_SECRET` | String | `YOUR_LOOP_SECRET_PLACEHOLDER` | Yes | HMAC-SHA256 key used to sign and detect loop-prevention tokens across bidirectional hops. |
| `SALESFORCE_API_VERSION` | String | `v61.0` | No | Salesforce REST API version path segment used by `Upsert Salesforce Opportunity`. |
| `ENABLE_SLACK_ALERTS` | Boolean | `false` | No | Sends RevOps alerts to `YOUR_SLACK_CHANNEL_NAME` when target writes fail or conflicts occur. |

---

## Data / Payload / Field / Assertion Reference

### Bidirectional Stage Mapping Table

| HubSpot Deal Stage (Normalized) | Salesforce Opportunity `StageName` |
| :--- | :--- |
| `qualifiedtobuy` | `Qualification` |
| `presentationscheduled` | `Proposal/Price Quote` |
| `decisionmakerboughtin` | `Negotiation/Review` |
| `contractsent` | `Negotiation/Review` |
| `closedwon` | `Closed Won` |
| `closedlost` | `Closed Lost` |

### Field-Ownership Precedence Matrix

| Domain / Field Group | Authoritative System | Conflict Handling Rule |
| :--- | :--- | :--- |
| SDR / MQL Qualification (`sdr_qualified`, `mql_score`, `qualification_notes`) | **HubSpot** | If Salesforce inbound payload attempts to alter a differing existing HubSpot qualification snapshot, flag `HUBSPOT_OWNS_SDR_QUALIFICATION` or `HUBSPOT_OWNS_MQL_SCORE` and preserve HubSpot authority. |
| Deal Commercials (`Amount`, `CloseDate`) | **Salesforce** | Populate on target if unset; if HubSpot sends a conflicting non-zero `Amount` or differing `CloseDate` against an existing Salesforce value, flag conflict and keep Salesforce authoritative. |
| Pipeline Stage (`dealstage` <-> `StageName`) | **Mapped / Timestamp-Gated** | Maps stages via lookup table; if target snapshot has a newer `updated_at` timestamp than the source event, flags `TARGET_TIMESTAMP_NEWER_HELD`. |
| Loop Metadata (`bridge_sync_token`, `bridge_origin_system`) | **Bridge Engine** | Computed via HMAC-SHA256 (`target_system:opportunity_key`) on every outbound sync payload. |

---

## Error Handling, Rate Limits & Edge Cases

- **Loop Echo Suppression:** If an incoming payload presents a valid HMAC-SHA256 `bridge_sync_token` matching `${target_system}:${opportunity_key}` (or if the target CRM echoes back the token it just received), the bridge returns `200` with `"disposition": "LOOP_ECHO_SUPPRESSED"` and halts before calling the opposite CRM.
- **Unmapped Stages & Missing Keys:** Missing `opportunity_key` or unknown `source_system` returns HTTP `400`; unmapped stage values with `STRICT_STAGE_VALIDATION=true` return HTTP `422` (`REJECTED_BY_STAGE_OR_POLICY_GATE`).
- **Target API Timeouts & Failures:** Both `Upsert Salesforce Opportunity` and `Upsert HubSpot Deal` have `timeout: 15000` and `continueOnFail: true`, normalizing errors into `LIVE_WRITE_FAILED` and optionally alerting Slack rather than failing silently.
- **Batch & Burst Rate Limits:** HubSpot deal upserts use `/crm/v3/objects/deals/batch/upsert`; if upstream systems send high-burst traffic, queue or batch events upstream and space retries with exponential backoff.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Response returns `"disposition": "LOOP_ECHO_SUPPRESSED"` | The event carried a valid `bridge_sync_token` generated for this direction. | Confirm whether this is a legitimate round-trip echo; if testing manually, omit `bridge_sync_token` and `X-Bridge-Origin-Token`. |
| Response returns HTTP `401` (`UNAUTHORIZED_BRIDGE_SECRET`) | `X-Bridge-Secret` header is missing or does not match `BRIDGE_SHARED_SECRET`. | Send the exact `BRIDGE_SHARED_SECRET` value in the `X-Bridge-Secret` header. |
| Response returns HTTP `422` (`UNMAPPED_HUBSPOT_STAGE` / `UNMAPPED_SALESFORCE_STAGE`) | Incoming stage string is not in `hsToSfStageMap` or `sfToHsStageMap`. | Add the stage mapping in `Validate Stage & Resolve Precedence` or set `STRICT_STAGE_VALIDATION=false` for testing. |
| No live changes appear in HubSpot or Salesforce | `SANDBOX_MODE` is still set to `true`. | Verify dry-run output first, then set `SANDBOX_MODE=false` and reload n8n. |
| Salesforce upsert returns `404` or `INVALID_FIELD` | `External_Opp_Key__c` external ID field does not exist or lacks field-level security permissions. | Create `External_Opp_Key__c` as an External ID on `Opportunity` and grant access to the connected Salesforce profile. |

---

## Repository Layout

```text
n8n-hubspot-salesforce-bidirectional-opportunity-bridge/
├── workflow.json                 # Importable n8n bidirectional bridge workflow with loop guard & stage/ownership gates
├── README.md                     # Full architectural documentation, stage/ownership matrices & setup runbook
├── DISCLAIMER.md                 # Standalone liability limitation & CRM automation risk disclaimer
├── LICENSE                       # MIT License (© 2026 dhRobin Systems)
├── CHANGELOG.md                  # Semantic changelog starting at v1.0.0
├── .env.example                  # Sanitized environment configuration template
├── .gitignore                    # Ignores local secrets, .env files, test artifacts & OS files
└── examples/
    └── sample-output.md          # Sanitized sample inbound payload, conflict/stage resolution & sync output
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-salesforce-bidirectional-opportunity-bridge`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Salesforce, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
