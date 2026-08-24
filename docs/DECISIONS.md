# DECISIONS — Architecture Decision Records

> This file records every significant technical and design decision made during this project.
> Each entry explains: what was decided, why, and what alternatives were considered and rejected.
> Read this before changing any foundational aspect of the system.

---

## Format

Each decision follows this format:

```
### ADR-NNN — Decision Title
Status: Accepted | Superseded | Deprecated
Date: YYYY-MM-DD
Phase: Phase number when this was decided

Context: Why did this decision need to be made?
Decision: What was decided?
Reasoning: Why was this the right choice?
Alternatives Rejected: What else was considered and why was it rejected?
Consequences: What does this decision affect going forward?
```

---

## ADR-001 — Use Airtable as the State and Control Layer

**Status:** Accepted
**Phase:** Phase 0

**Context:**
The system needs a persistent state layer to store configuration, job tracking, content records, and control signals (like kill switch and daily limits). The options were a traditional database, a file-based system, or a hosted solution.

**Decision:**
Use Airtable as the primary state and control layer.

**Reasoning:**
- Airtable provides a human-readable, instantly editable interface — the kill switch, daily limits, and configuration can be changed by hand without touching code or redeploying anything
- n8n has a native Airtable integration node — no custom connectors required
- All operational state (jobs, opportunities, analytics) is visible in one place without needing a separate admin dashboard
- No database infrastructure to manage or maintain
- Fits the low-code philosophy of this project

**Alternatives Rejected:**
- **PostgreSQL**: Requires a running server, connection management, and schema migrations. Adds infrastructure complexity that is not justified at this stage.
- **Redis**: Appropriate for caching, not for persistent structured state with human-readable control.
- **n8n workflow variables**: Not persistent across workflow restarts. Not suitable for operational control data.
- **JSON files on disk**: Not queryable, not collaborative, not resilient.

**Consequences:**
- Airtable rate limits apply (5 API requests/second on standard plan). Workflows must be designed to stay within limits.
- As data volume grows significantly (thousands of analytics records), a future migration to a real database may become necessary. This is acceptable and anticipated.

---

## ADR-002 — Use n8n as the Orchestration Layer

**Status:** Accepted
**Phase:** Phase 0

**Context:**
The system requires scheduled triggers, workflow chaining, API calls to multiple external services, retry logic, and error handling. The architecture needed an orchestration tool.

**Decision:**
Use n8n as the sole orchestration layer.

**Reasoning:**
- n8n is already installed and running locally via Docker
- Provides visual workflow design, making the system auditable and understandable without reading code
- Native integrations for Airtable, HTTP requests, Telegram, and common APIs
- n8n Code nodes allow custom JavaScript when needed for validation, scoring, or transformation logic
- Self-hosted — no vendor lock-in for the orchestration itself
- Supports webhook triggers, scheduled triggers, and manual triggers out of the box

**Alternatives Rejected:**
- **Custom Node.js backend**: Adds significant infrastructure and maintenance burden. Against the project's low-code philosophy.
- **Zapier/Make**: Less powerful for complex conditional logic. Cost scales with operations. Less control over execution.
- **AWS Step Functions / Temporal**: Overkill for current scale. Requires significant infrastructure and engineering investment.

**Consequences:**
- All workflow logic must be expressible in n8n's node system or Code nodes
- Complex data transformations should use Code nodes, not gigantic expression strings
- Workflow exports should be version-controlled in `workflows/` directory

---

## ADR-003 — Publishing Must Start Disabled

**Status:** Accepted
**Phase:** Phase 0

**Context:**
The system will eventually publish content automatically to Instagram, Facebook, and TikTok. Building and testing automated publishing without a safety gate is extremely risky — accidental mass publishing, policy violations, or publishing unreviewed content could cause irreversible platform damage.

**Decision:**
`Publishing Enabled` in `SYSTEM_CONFIG` must be set to `FALSE` by default and must remain FALSE until all upstream workflows (content generation, QC, compliance) are fully tested and verified.

**Reasoning:**
- No content should be published before quality and compliance checks are proven to work correctly
- A false positive in the QC workflow could publish harmful or policy-violating content
- Human review is appropriate during development, even if the long-term goal is automation
- It is always easier to turn publishing ON than to undo content that should never have been published

**Alternatives Rejected:**
- **Enable publishing from the start with manual review**: Too easy to accidentally bypass. The system must enforce this at the configuration level.
- **Hardcode publishing as disabled in the workflow**: Configuration should be in Airtable, not the workflow, so it can be changed without editing workflows.

**Consequences:**
- Every publishing workflow must check `Publishing Enabled` from SYSTEM_CONFIG before executing any publishing action
- This is a non-negotiable rule that should be enforced by code review on every publishing-related workflow

---

## ADR-004 — Kill Switch Must Live in Airtable, Not in n8n

**Status:** Accepted
**Phase:** Phase 0

**Context:**
The system needs an emergency stop mechanism. If something goes wrong — unexpected costs, API failures, content policy issues — we need to stop all automation immediately without requiring access to n8n itself.

**Decision:**
The Kill Switch is a field in Airtable `SYSTEM_CONFIG`. All major workflows check this field before performing expensive or irreversible operations.

**Reasoning:**
- Airtable can be accessed from a mobile phone, another computer, or by a non-technical person
- Setting Kill Switch = TRUE in Airtable is a single field edit — no n8n access required
- The Kill Switch propagates naturally as workflows check it at the start of each run
- Future automation can also set the Kill Switch automatically when abnormal conditions are detected

**Alternatives Rejected:**
- **Kill switch inside n8n as a workflow variable**: Not accessible without n8n access. Not persistent across restarts.
- **Kill switch as a hardcoded config file**: Requires file access and workflow restart.
- **Deactivating workflows in n8n directly**: Requires n8n access and must be done one workflow at a time. Slower in an emergency.

**Consequences:**
- Every major workflow must read SYSTEM_CONFIG from Airtable as its first step
- A workflow that skips the Kill Switch check is a bug — every new workflow must include this check

---

## ADR-005 — Originality Firewall Must Be a Separate Workflow

**Status:** Accepted
**Phase:** Phase 0 (design) / Phase 3 (implementation)

**Context:**
The system monitors reference creators and extracts content principles. There is a significant risk that the content analysis step could produce ideas that are too similar to the source material — effectively producing near-copies rather than original content.

**Decision:**
A dedicated workflow (`WF-04_ORIGINALITY_FIREWALL`) must exist as a separate, mandatory gate between content analysis and content opportunity scoring. It must independently evaluate whether a proposed content idea is sufficiently original before it is allowed to proceed.

**Reasoning:**
- If originality checking is embedded in the content analysis workflow, it can be accidentally bypassed or weakened
- A separate firewall workflow makes compliance auditable — we can see exactly which ideas were rejected for originality reasons
- The originality check is conceptually separate from content analysis — they have different inputs and different outputs
- The minimum originality score (`Minimum Originality Score` in SYSTEM_CONFIG) must be respected here

**Alternatives Rejected:**
- **Include originality check inside content analysis**: Too easy to bypass. Hard to audit. Mixes concerns.
- **Use a single combined compliance workflow**: Originality and compliance are different checks with different logic. Separating them makes each easier to test and improve independently.

**Consequences:**
- Every content idea MUST pass through WF-04 before reaching CONTENT_OPPORTUNITIES
- The Compliance Engine (WF-05) is a separate gate after the Originality Firewall — both must pass
- The `Originality Potential` and `Compliance Status` fields in CONTENT_OPPORTUNITIES are set by these respective workflows

---

## ADR-006 — Each Workflow Should Have One Clear Responsibility

**Status:** Accepted
**Phase:** Phase 0

**Context:**
It is tempting to build one large n8n workflow that handles monitoring, analysis, generation, and publishing. This is the fastest way to get something working but produces an unmaintainable system.

**Decision:**
Each n8n workflow has one primary responsibility. Workflows communicate through Airtable records, not by directly calling each other.

**Reasoning:**
- Single-responsibility workflows are individually testable
- A failure in one workflow does not cascade into all functionality
- Workflows can be updated, replaced, or retried independently
- The system is easier to understand — each workflow has a clear name, clear inputs, and clear outputs
- Airtable as the communication layer means the state is always visible and auditable

**Alternatives Rejected:**
- **One giant workflow**: Impossible to test. Impossible to debug. A single node failure breaks everything. Cannot be extended without touching working code.
- **Workflows calling other workflows directly via n8n sub-workflow calls**: Creates tight coupling. A workflow failure in the middle breaks the chain with no persistent record of where it stopped.

**Consequences:**
- Every workflow reads its input from Airtable and writes its output to Airtable
- Workflow handoffs happen through Airtable record status fields (e.g., `Analysis Status = ANALYZED`)
- The schedule of each workflow must be designed so it picks up records in the correct state

---

## ADR-007 — No Fake Engagement or Algorithm Manipulation

**Status:** Accepted
**Phase:** Phase 0

**Context:**
It is technically possible to build automation that uses fake likes, fake comments, follow/unfollow loops, or engagement pods to artificially boost content performance. This may produce short-term metrics but violates platform terms of service and ultimately undermines genuine audience growth.

**Decision:**
The system will never implement any form of artificial engagement manipulation. Reach optimization is achieved exclusively through content quality.

**Reasoning:**
- Platform terms of service violations risk permanent account bans
- Artificial engagement produces misleading performance data that corrupts the learning engine
- The long-term goal is a genuine autonomous content system — that requires real audience signals
- Ethical content creation is a project requirement, not optional

**Alternatives Rejected:**
- None. This is a firm requirement with no alternative.

**Consequences:**
- The analytics and learning engine must be designed around organic performance metrics only
- Any vendor or tool that provides fake engagement features must not be used for that purpose

---

## ADR-008 — Use Google AI Services for All AI Generation

**Status:** Accepted
**Phase:** Phase 0

**Context:**
The system requires AI services for content analysis, image generation, video generation, and voice. The original plan referenced multiple vendors (OpenAI, Kling, fal/Replicate, ElevenLabs, HeyGen). The user holds an active Google Pro plan that includes usage credits for Google AI services including Gemini, Veo 3, Imagen 3, and Google TTS.

**Decision:**
All AI generation in this system will use Google AI services:
- **Gemini** — Content analysis, strategy, and all LLM tasks (replaces OpenAI)
- **Veo 3** (via Google Flow / AI Studio) — Video generation (replaces Kling)
- **Imagen 3** (via Google AI Studio) — Image generation (replaces fal/Replicate)
- **Veo 3 native audio + Google TTS** — Voice and audio (replaces ElevenLabs)
- **Veo 3** — Talking avatar and lip sync where natively supported (replaces HeyGen)

**Reasoning:**
- User already has Google Pro plan with free usage credits — reduces immediate cost to near zero during development
- Single AI provider means single API key management, single billing account, single credential in n8n
- Veo 3 generates video with native synchronized audio — this eliminates the need for a separate voice + lip sync pipeline for many content types, simplifying Phase 5 significantly
- Gemini is competitive with GPT-4 for content analysis and strategy tasks
- Imagen 3 produces high-quality images suitable for AI influencer character visuals
- Architecture remains vendor-extensible — Google services can be replaced per ADR-002 principles if needed

**Alternatives Rejected:**
- **OpenAI + Kling + ElevenLabs + HeyGen**: Multiple billing accounts, multiple API keys, higher combined cost, more credential management in n8n. No advantage over Google stack given existing Pro plan.
- **Mixed stack (Gemini for analysis, Kling for video)**: Unnecessary complexity. User confirmed preference for all-Google.

**Consequences:**
- All n8n credentials for AI generation will be Google AI API keys
- Google AI Studio API endpoint will be used for Gemini, Imagen 3, and Veo 3
- Veo 3 video generation may reduce or eliminate HeyGen dependency for lip sync in many cases
- If Google AI services become unavailable or too expensive, individual services can be replaced per ADR-002 without rebuilding the architecture
- Google API rate limits and quota must be monitored, especially for Veo 3 video generation

---

## ADR-009 — Use Google Sheets Instead of Airtable as State Layer

**Status:** Accepted
**Phase:** Phase 0

**Context:**
Airtable was the original choice for the state and control layer (ADR-001). However, Airtable's free tier is only a 14-day trial. After that it requires a paid subscription. The user already has a Google Pro plan which includes Google Sheets at no additional cost.

**Decision:**
Replace Airtable with **Google Sheets** (via Google Drive) as the persistent state and control layer.

Each logical "table" from the original Airtable design becomes a **separate Sheet tab** within one Google Sheets spreadsheet:
- `SYSTEM_CONFIG` tab
- `REFERENCE_CREATORS` tab
- `SOURCE_CONTENT` tab
- `CONTENT_OPPORTUNITIES` tab
- `CONTENT_JOBS` tab

**Reasoning:**
- Google Sheets is free forever under the user's existing Google Pro account
- n8n has a native Google Sheets node — no custom connectors or workarounds required
- Google Sheets is easy to edit manually (kill switch, config values) without any special tools
- The data volumes for Phase 0 through Phase 3 are easily handled by Google Sheets
- Everything stays inside the user's existing Google ecosystem (Gemini, Veo 3, Imagen 3, Google Sheets, Google Drive)

**Alternatives Rejected:**
- **Airtable**: 14-day trial only, then paid. Unnecessary cost when Google Sheets covers all requirements.
- **Notion**: Free tier available but more complex to set up and query via n8n.
- **Baserow**: Open-source alternative but requires a new account and setup overhead.

**Consequences:**
- All n8n nodes that previously referenced Airtable will use Google Sheets nodes instead
- The spreadsheet will be created in Google Drive under the user's Google Pro account
- If data volume grows significantly in later phases, migration to a proper database can be done without changing workflow logic (only the data source nodes change)
- Google Sheets API rate limits apply: 300 requests per minute per project (more than sufficient for our use case)

---

*Last Updated: Phase 0 — Foundation (Google Sheets confirmed as state layer)*


