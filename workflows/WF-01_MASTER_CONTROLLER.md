# WF-01 — MASTER CONTROLLER

> **Workflow ID:** WF-01_MASTER_CONTROLLER
> **Purpose:** Central safety and control gate. Decides whether downstream workflows are allowed to run.
> **Phase:** Phase 1
> **Trigger:** Scheduled (every 4 hours, configurable via SYSTEM_CONFIG)
> **Does NOT:** Generate content, call media APIs, or publish anything.

---

## 1. Responsibility

The Master Controller is the heartbeat of the entire system.

It runs on a schedule and performs a series of safety checks against the Google Sheets `SYSTEM_CONFIG` tab. If all checks pass, downstream workflows are permitted to proceed. If any check fails, the system halts and (where configured) sends a Telegram alert.

This workflow is the **only** place where the global on/off decision is made.

---

## 2. Trigger

- **Type:** Schedule Trigger
- **Default frequency:** Every 4 hours
- **Configurable via:** `Monitoring Interval` field in `SYSTEM_CONFIG`

> Note: In Phase 1, the schedule is fixed in the n8n trigger node.
> In a future phase, the interval can be read dynamically from SYSTEM_CONFIG.

---

## 3. Node-by-Node Flow

```
[1] SCHEDULE TRIGGER
        │
        ▼
[2] READ SYSTEM_CONFIG
        │
        ├── Record not found? → [ERR-A] SAFE FAILURE
        │
        ▼
[3] CHECK: Automation Enabled?
        │
        ├── FALSE → [STOP-1] Log + Optional Alert + End
        │
        ▼
[4] CHECK: Kill Switch Active?
        │
        ├── TRUE → [STOP-2] Log + Telegram Alert + End
        │
        ▼
[5] CHECK: Daily Video Limit Reached?
        │
        ├── TRUE → [STOP-3] Log + Optional Alert + End
        │
        ▼
[6] CHECK: Daily Budget Exceeded?
        │
        ├── TRUE → [STOP-4] Log + Optional Alert + End
        │
        ▼
[7] CHECK: Too Many Recent Failures?
        │
        ├── TRUE → [STOP-5] Log + Telegram Alert + End
        │
        ▼
[8] UPDATE: Last Controller Run timestamp in SYSTEM_CONFIG
        │
        ▼
[9] CONTINUE — downstream workflows may proceed
        │
        ▼
[10] END
```

---

## 4. Node Specifications

### Node 1 — Schedule Trigger
- **Type:** n8n Schedule Trigger
- **Interval:** Every 4 hours
- **Purpose:** Starts the controller run automatically

---

### Node 2 — Read SYSTEM_CONFIG (Airtable)
- **Type:** Airtable node — Search Records
- **Table:** `SYSTEM_CONFIG`
- **Filter:** Retrieve the first (and only) active config record
- **Fields to read:**
  - `Automation Enabled`
  - `Kill Switch`
  - `Daily Video Limit`
  - `Daily Generation Budget`
  - `Publishing Enabled`
  - `Alert Enabled`
  - `Current Environment`
  - `Last Controller Run`
  - `Maximum Regeneration Attempts`

**Error handling:**
- If no record is found → branch to **ERR-A** (Safe Failure)
- If Airtable API call fails → retry up to 2 times, then branch to **ERR-A**

---

### Node 3 — Check: Automation Enabled
- **Type:** n8n IF node
- **Condition:** `Automation Enabled` = TRUE
- **TRUE branch:** Continue to Node 4
- **FALSE branch:** Branch to **STOP-1**

---

### Node 4 — Check: Kill Switch
- **Type:** n8n IF node
- **Condition:** `Kill Switch` = FALSE
- **FALSE branch (Kill Switch is OFF):** Continue to Node 5
- **TRUE branch (Kill Switch is ON):** Branch to **STOP-2** (always alerts)

---

### Node 5 — Check: Daily Video Limit
- **Type:** n8n Code node
- **Logic:**
  ```
  Count CONTENT_JOBS records where:
    - Production Status IN [APPROVED, PUBLISHING, PUBLISHED]
    - Created At = today (UTC)

  If count >= Daily Video Limit → STOP
  ```
- **Requires:** Airtable query on `CONTENT_JOBS` table
- **TRUE (limit reached):** Branch to **STOP-3**
- **FALSE (under limit):** Continue to Node 6

> In Phase 1 this check can use a simplified count.
> The CONTENT_JOBS table will be empty during Phase 1 testing so this check will always pass.

---

### Node 6 — Check: Daily Budget
- **Type:** n8n Code node
- **Logic:**
  ```
  Sum Actual Cost from CONTENT_JOBS where:
    - Created At = today (UTC)

  If sum >= Daily Generation Budget → STOP
  ```
- **TRUE (budget exceeded):** Branch to **STOP-4**
- **FALSE (budget available):** Continue to Node 7

> In Phase 1 this will always pass since no generation costs exist yet.

---

### Node 7 — Check: Recent Failures
- **Type:** n8n Code node
- **Logic:**
  ```
  Count CONTENT_JOBS records where:
    - Production Status = FAILED
    - Created At = within last 24 hours

  If count >= Maximum Regeneration Attempts × 3 → STOP
  ```
- **TRUE (too many failures):** Branch to **STOP-5**
- **FALSE (acceptable):** Continue to Node 8

> Threshold is configurable. Default: if 6+ jobs have failed in 24h, halt.
> In Phase 1 this will always pass since no jobs exist yet.

---

### Node 8 — Update: Last Controller Run
- **Type:** Airtable node — Update Record
- **Table:** `SYSTEM_CONFIG`
- **Field:** `Last Controller Run` = current UTC timestamp
- **Purpose:** Records that the controller ran successfully, enabling future monitoring

---

### Node 9 — Continue
- **Type:** n8n Set node or No-Op
- **Purpose:** Marks a clean CONTINUE state
- **Output:** `{ "controller_status": "CONTINUE", "timestamp": "...", "environment": "..." }`
- **Future use:** This output can be used to trigger downstream workflows via n8n sub-workflow calls

---

## 5. Stop & Alert Nodes

### STOP-1 — Automation Disabled
- **Action:** Log stop reason
- **Alert:** Only if `Alert Enabled = TRUE`
- **Message:** `"[WF-01] Automation is disabled in SYSTEM_CONFIG. Controller stopped."`

### STOP-2 — Kill Switch Active
- **Action:** Log stop reason
- **Alert:** Always send Telegram alert (regardless of `Alert Enabled`)
- **Message:** `"[WF-01] 🚨 KILL SWITCH is active. All automation halted."`

### STOP-3 — Daily Video Limit Reached
- **Action:** Log stop reason
- **Alert:** Only if `Alert Enabled = TRUE`
- **Message:** `"[WF-01] Daily video limit reached. Production paused until tomorrow."`

### STOP-4 — Daily Budget Exceeded
- **Action:** Log stop reason
- **Alert:** Only if `Alert Enabled = TRUE`
- **Message:** `"[WF-01] Daily generation budget exceeded. Production paused until tomorrow."`

### STOP-5 — Too Many Recent Failures
- **Action:** Log stop reason + set Kill Switch = TRUE in SYSTEM_CONFIG (automatic kill)
- **Alert:** Always send Telegram alert
- **Message:** `"[WF-01] 🚨 Too many job failures detected in last 24h. Automation paused automatically."`

### ERR-A — Safe Failure (Config Not Found)
- **Action:** Log error
- **Alert:** Always send Telegram alert
- **Message:** `"[WF-01] 🚨 SYSTEM_CONFIG not found or Airtable unreachable. Controller cannot run."`

---

## 6. Telegram Alert Format

All alerts use this format:

```
🤖 AI Influencer System
━━━━━━━━━━━━━━━━━━━━
Workflow: WF-01_MASTER_CONTROLLER
Status: [STOP / ALERT / ERROR]
Reason: [reason text]
Time: [UTC timestamp]
Environment: [DEVELOPMENT / PRODUCTION]
━━━━━━━━━━━━━━━━━━━━
```

---

## 7. n8n Credentials Required

| Credential | Type | Used In |
|:---|:---|:---|
| `Airtable - AI Influencer System` | Airtable API | Nodes 2, 5, 6, 7, 8 |
| `Telegram - Alert Bot` | Telegram API | All STOP and ERR nodes |

---

## 8. Test Scenarios

The workflow is not considered complete until all 6 tests pass.

| Test | Setup | Expected Outcome |
|:---|:---|:---|
| Test 1 | Automation Enabled = TRUE, Kill Switch = FALSE, limits not reached | Node 9 reached — CONTINUE |
| Test 2 | Automation Enabled = FALSE | STOP-1 reached — halted |
| Test 3 | Kill Switch = TRUE | STOP-2 reached — Telegram alert sent |
| Test 4 | CONTENT_JOBS count ≥ Daily Video Limit | STOP-3 reached — halted |
| Test 5 | Airtable SYSTEM_CONFIG record deleted | ERR-A reached — Telegram alert sent |
| Test 6 | Kill Switch = FALSE → manually re-enable → re-run | Node 9 reached — CONTINUE |

---

## 9. Idempotency

Running WF-01 multiple times in the same hour is safe:
- It reads from Airtable but only writes `Last Controller Run` timestamp
- It does not create records
- It does not trigger irreversible actions
- Running it twice produces the same result as running it once

---

## 10. Future Extensions

These are NOT implemented in Phase 1 but are designed for:

- Triggering WF-02_CREATOR_MONITOR directly after a CONTINUE result
- Reading `Monitoring Interval` dynamically from SYSTEM_CONFIG and adjusting the schedule
- Publishing Enabled check to block WF-16_PUBLISHER specifically while allowing generation to continue

---

*Last Updated: Phase 1 — Specification complete, not yet built in n8n*
