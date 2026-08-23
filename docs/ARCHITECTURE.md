# ARCHITECTURE — AI Influencer Automation System

> This document describes the technical architecture of the system.
> It shows how all components connect, what each workflow does, and how data flows through the system.

---

## 1. Two-Layer Architecture

The system is built on two layers:

```
┌─────────────────────────────────────────────────────┐
│                 LAYER 1 — ORCHESTRATION             │
│                         n8n                         │
│                                                     │
│  Schedules · Triggers · Workflow control            │
│  API calls · Data routing · Retries · Alerts        │
└─────────────────────┬───────────────────────────────┘
                      │
                      │ reads / writes
                      │
┌─────────────────────▼───────────────────────────────┐
│                 LAYER 2 — STATE & CONTROL           │
│                       Airtable                      │
│                                                     │
│  SYSTEM_CONFIG · REFERENCE_CREATORS                 │
│  SOURCE_CONTENT · CONTENT_OPPORTUNITIES             │
│  CONTENT_JOBS                                       │
└─────────────────────────────────────────────────────┘
                      │
                      │ calls
                      │
┌─────────────────────▼───────────────────────────────┐
│              LAYER 3 — EXTERNAL SERVICES            │
│                                                     │
│  Apify · OpenAI · Kling · ElevenLabs                │
│  HeyGen · Creatomate · Cloudinary                   │
│  Meta APIs · TikTok API · Telegram                  │
└─────────────────────────────────────────────────────┘
```

---

## 2. Data Flow — Full Content Pipeline

```
REFERENCE CREATORS (Instagram / TikTok / Facebook)
              │
              │  WF-02_CREATOR_MONITOR (Apify)
              ▼
       SOURCE_CONTENT (Airtable)
              │
              │  WF-03_CONTENT_ANALYZER (OpenAI)
              ▼
   Principles extracted (NOT content copied)
              │
              │  WF-04_ORIGINALITY_FIREWALL
              │  WF-05_COMPLIANCE_ENGINE
              ▼
    CONTENT_OPPORTUNITIES (Airtable)
              │
              │  WF-06_OPPORTUNITY_ENGINE (scoring)
              │  WF-07_CREATIVE_STRATEGY (OpenAI)
              │  WF-08_REACH_OPTIMIZER
              ▼
       CONTENT_JOBS (Airtable)
              │
              │  WF-09_PRODUCTION_PLANNER
              │  WF-10_IMAGE_GENERATOR (fal/Replicate)
              │  WF-11_VIDEO_GENERATOR (Kling)
              │  WF-12_VOICE_GENERATOR (ElevenLabs)
              │  WF-13_VIDEO_RENDERER (Creatomate)
              ▼
        Assets in Cloudinary
              │
              │  WF-14_QUALITY_CONTROL
              ▼
        QC PASSED
              │
              │  WF-15_PLATFORM_ADAPTER
              │  WF-16_PUBLISHER (Meta/TikTok APIs)
              ▼
     PUBLISHED_CONTENT (future table)
              │
              │  WF-17_ANALYTICS_COLLECTOR
              ▼
     ANALYTICS (future table)
              │
              │  WF-18_LEARNING_ENGINE
              │  WF-19_EXPERIMENT_ENGINE
              ▼
     Updated SYSTEM_CONFIG / strategy
              │
              └── feeds back into future content cycles
```

---

## 3. Airtable Base Structure

**Base name:** `AI Influencer System`

### Tables (Phase 0 — current)

| Table | Role |
|:---|:---|
| `SYSTEM_CONFIG` | Global control settings and safety switches |
| `REFERENCE_CREATORS` | List of monitored real creators |
| `SOURCE_CONTENT` | Raw retrieved content from reference creators |
| `CONTENT_OPPORTUNITIES` | Analyzed and scored content ideas |
| `CONTENT_JOBS` | Active production and publishing jobs |

### Tables (future phases — not created yet)

| Table | Phase | Role |
|:---|:---|:---|
| `CHARACTERS` | Phase 4 | AI influencer character definitions |
| `ASSETS` | Phase 4 | Generated images, videos, audio |
| `PUBLISHED_CONTENT` | Phase 7 | Published posts with platform post IDs |
| `ANALYTICS` | Phase 8 | Performance metrics per published post |
| `EXPERIMENTS` | Phase 8 | A/B test records |

---

## 4. Workflow Registry

| ID | Name | Phase | Status |
|:---|:---|:---|:---|
| WF-01 | MASTER_CONTROLLER | Phase 1 | 🔄 In Progress |
| WF-02 | CREATOR_MONITOR | Phase 2 | ⏳ Not started |
| WF-03 | CONTENT_ANALYZER | Phase 3 | ⏳ Not started |
| WF-04 | ORIGINALITY_FIREWALL | Phase 3 | ⏳ Not started |
| WF-05 | COMPLIANCE_ENGINE | Phase 3 | ⏳ Not started |
| WF-06 | OPPORTUNITY_ENGINE | Phase 3 | ⏳ Not started |
| WF-07 | CREATIVE_STRATEGY | Phase 4 | ⏳ Not started |
| WF-08 | REACH_OPTIMIZER | Phase 4 | ⏳ Not started |
| WF-09 | PRODUCTION_PLANNER | Phase 4 | ⏳ Not started |
| WF-10 | IMAGE_GENERATOR | Phase 5 | ⏳ Not started |
| WF-11 | VIDEO_GENERATOR | Phase 5 | ⏳ Not started |
| WF-12 | VOICE_GENERATOR | Phase 5 | ⏳ Not started |
| WF-13 | VIDEO_RENDERER | Phase 6 | ⏳ Not started |
| WF-14 | QUALITY_CONTROL | Phase 6 | ⏳ Not started |
| WF-15 | PLATFORM_ADAPTER | Phase 7 | ⏳ Not started |
| WF-16 | PUBLISHER | Phase 7 | ⏳ Not started |
| WF-17 | ANALYTICS_COLLECTOR | Phase 8 | ⏳ Not started |
| WF-18 | LEARNING_ENGINE | Phase 8 | ⏳ Not started |
| WF-19 | EXPERIMENT_ENGINE | Phase 8 | ⏳ Not started |

---

## 5. Master Controller Architecture (WF-01)

The Master Controller is the **central safety gate** for the entire system.

It does NOT generate content. It only decides whether downstream workflows are allowed to run.

```
SCHEDULE TRIGGER (every N hours)
          │
          ▼
  READ SYSTEM_CONFIG (Airtable)
          │
          ▼
  ┌───────────────────────┐
  │  CHECK 1              │
  │  Automation Enabled?  │──── FALSE ──► STOP
  └───────────┬───────────┘
              │ TRUE
              ▼
  ┌───────────────────────┐
  │  CHECK 2              │
  │  Kill Switch Active?  │──── TRUE ──► STOP + ALERT
  └───────────┬───────────┘
              │ FALSE
              ▼
  ┌───────────────────────┐
  │  CHECK 3              │
  │  Daily Video Limit    │──── EXCEEDED ──► STOP
  │  Reached?             │
  └───────────┬───────────┘
              │ OK
              ▼
  ┌───────────────────────┐
  │  CHECK 4              │
  │  Daily Budget         │──── EXCEEDED ──► STOP
  │  Exceeded?            │
  └───────────┬───────────┘
              │ OK
              ▼
  ┌───────────────────────┐
  │  CHECK 5              │
  │  Too Many Recent      │──── TRUE ──► PAUSE + ALERT
  │  Failures?            │
  └───────────┬───────────┘
              │ OK
              ▼
  UPDATE Last Controller Run (Airtable)
          │
          ▼
  CONTINUE (downstream workflows may proceed)
```

---

## 6. Kill Switch Architecture

Two types of kill switch exist:

### Manual Kill Switch
- Set `Kill Switch = TRUE` in Airtable `SYSTEM_CONFIG`
- Every major workflow checks this field before any expensive or irreversible operation
- Effect: Immediate halt of all workflow execution

### Automatic Kill Switch
- Triggered by abnormal system conditions:
  - Repeated API failures
  - Repeated QC failures
  - Unexpected generation cost spike
  - Authentication failures
  - Publishing errors
  - Policy or safety violation spike
- A future workflow will automatically set `Kill Switch = TRUE` when thresholds are breached

---

## 7. Safety & Compliance Architecture

```
CONTENT IDEA
     │
     ▼
ORIGINALITY FIREWALL
(Does this idea too closely mirror the source? → REJECT)
     │
     ▼
COMPLIANCE ENGINE
(Does this content risk impersonation, harmful content, policy violation? → REJECT)
     │
     ▼
QUALITY CONTROL
(Does this content meet minimum quality standards? → REGENERATE or REJECT)
     │
     ▼
HUMAN REVIEW GATE (optional — configurable per environment)
     │
     ▼
PUBLISH
```

No piece of content bypasses these gates in production.

---

## 8. Idempotency Rules

| Event | Unique Key | Rule |
|:---|:---|:---|
| Source content retrieved | `Platform + Source Post ID` | Do NOT create duplicate `SOURCE_CONTENT` record |
| Content job created | `Opportunity ID` | Do NOT create duplicate `CONTENT_JOBS` record |
| Content published | `Job ID + Platform` | Do NOT publish the same content twice to the same platform |

---

## 9. Vendor Extensibility

All integrations are designed to be **replaceable without rebuilding the architecture**.

| Role | Current | Could Be Replaced With |
|:---|:---|:---|
| Creator Monitoring | Apify | HikerAPI, direct API |
| AI Analysis | **Gemini** (Google AI Studio) | Claude, Mistral, OpenAI |
| Image Generation | **Imagen 3** (Google AI Studio) | Midjourney, fal, Replicate |
| Video Generation | **Veo 3** (Google Flow) | Kling, Runway, Sora |
| Voice & Audio | **Veo 3 native audio + Google TTS** | ElevenLabs, PlayHT, Cartesia |
| Lip Sync | **Veo 3** (native where possible) | HeyGen, SyncLabs |
| Video Assembly | Creatomate | Shotstack, FFmpeg |
| Storage | Cloudinary | S3, Bunny.net |
| Publishing | Meta/TikTok APIs | Future platforms |
| Alerts | Telegram | Slack, email |

> **Current decision**: All AI generation uses Google services (Gemini, Veo 3, Imagen 3, Google TTS).
> User has Google Pro plan with included usage credits.
> See `DECISIONS.md` ADR-008 for rationale.

---

*Last Updated: Phase 0 — Foundation (Google-first AI stack confirmed)*
