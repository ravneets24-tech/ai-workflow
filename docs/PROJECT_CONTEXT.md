# PROJECT CONTEXT — AI Influencer Automation System

> This document is the permanent master reference for this project.
> Every workflow, prompt, and Airtable table decision is governed by the rules here.
> Read this file first before making any changes to the system.

---

## 1. What We Are Building

An **autonomous AI-assisted virtual influencer content system**.

The system creates and publishes original AI-generated content for a **fictional adult AI-generated female influencer** across:

- Instagram
- Facebook
- TikTok

This is **NOT** a simple video generator.

It is an autonomous content operating system that will eventually:

1. Monitor selected real content creators (reference creators)
2. Detect their new content
3. Analyze WHY their content may perform well
4. Extract reusable content principles and ideas (NOT copy their content)
5. Generate ORIGINAL concepts for our own AI influencer character
6. Generate scripts and scene plans
7. Generate AI images, video, and voice
8. Assemble finished videos
9. Perform automated quality, originality, and policy checks
10. Automatically publish to social platforms
11. Collect performance analytics
12. Learn from performance data
13. Improve future content strategy automatically

---

## 2. The Most Important Design Principle

We monitor reference creators to understand:

- Content formats
- Hooks and attention mechanisms
- Audience desires
- Storytelling structures
- Trends and timing
- Pacing and rhythm
- Visual patterns and concepts
- Engagement and emotional triggers

**We DO NOT copy their content.**

The reference creator is a **CONTENT REFERENCE** — not the identity of our AI influencer.

The system must always distinguish between:

```
SOURCE CONTENT (what we observe)
        ↓
ABSTRACTED PRINCIPLES (what we learn)
        ↓
ORIGINAL EXECUTION (what we create)
```

The AI content generation engine must produce content that is **substantially different** from the source material in:

- Dialogue and narration
- Scene sequence and structure
- Visual composition and style
- Character identity
- Story execution

---

## 3. What Is STRICTLY FORBIDDEN

The system must NEVER:

- Copy exact dialogue from a reference creator
- Reproduce their exact scene sequence
- Reproduce their exact visual composition
- Clone a creator's face or likeness
- Clone a creator's voice
- Impersonate a real creator
- Pretend to be a real creator
- Make deceptive identity claims
- Make misleading endorsements
- Publish harmful or deceptive content
- Use fake engagement (fake likes, fake comments, bots)
- Use follow/unfollow automation
- Participate in engagement pods or spam
- Use artificial reach manipulation
- Bypass compliance or quality gates

---

## 4. Compliance Philosophy

Compliance is a **first-class system requirement**, not an afterthought.

Every piece of content must pass through automated gates before publishing:

```
CONTENT
   ↓
COMPLIANCE CHECK
   ↓
ORIGINALITY CHECK
   ↓
QUALITY CHECK
   ↓
PUBLISH
```

No content bypasses these gates.

AI-generated content must be appropriately disclosed where required by platform policy.

---

## 5. Reach Optimization Philosophy

We optimize for genuine content quality, NOT algorithm manipulation.

We target:

- Strong opening hook (first 1–3 seconds)
- High viewer retention
- Curiosity and storytelling
- Visual quality and originality
- Rewatch potential
- Shareability and save value
- Audience relevance
- Appropriate video length
- Platform-specific formatting
- Consistent character identity

The system should learn which characteristics perform well for **our** audience — not blindly replicate another creator's results.

---

## 6. Tool Stack

| Role | Tool | Notes |
|:---|:---|:---|
| Orchestration | n8n | Active — already installed |
| State & Control | **Google Sheets** (Google Drive) | Phase 0 — to be configured |
| Creator Monitoring | Apify | Phase 2 |
| AI Analysis & Strategy | **Gemini** (Google AI Studio) | Phase 3+ — replaces OpenAI |
| Image Generation | **Imagen 3** (Google AI Studio) | Phase 4+ — replaces fal/Replicate |
| Video Generation | **Veo 3** (Google Flow / AI Studio) | Phase 5+ — replaces Kling |
| Voice & Audio | **Veo 3 native audio + Google TTS** | Phase 5+ — replaces ElevenLabs |
| Talking Avatar / Lip Sync | **Veo 3** (handles natively where possible) | Phase 6+ — replaces HeyGen |
| Video Assembly | Creatomate (primary) / Shotstack | Phase 6+ — unchanged |
| Asset Storage | Cloudinary | Phase 4+ — unchanged |
| Publishing | Meta APIs + TikTok Content Posting API | Phase 8+ — unchanged |
| Alerts | Telegram | Phase 1 — unchanged |

**Technology philosophy:**
- n8n for all orchestration
- Airtable for lightweight persistent state
- **Google Sheets for persistent state and control** — free, already in Google Pro account, native n8n integration
- Google Pro plan provides access to Veo 3, Imagen 3, and Gemini with included usage credits
- NO custom Node.js backend
- NO PostgreSQL
- NO Redis
- NO Kubernetes
- Keep it low-code / no-code wherever practical
- n8n Code nodes are acceptable for transformations, validation, and scoring

---

## 7. Phase Roadmap

### PHASE 0 — Foundation ← CURRENT
- Create Airtable base with control tables
- Tables: SYSTEM_CONFIG, REFERENCE_CREATORS, SOURCE_CONTENT, CONTENT_OPPORTUNITIES, CONTENT_JOBS

### PHASE 1 — Master Controller ← CURRENT
- Create WF-01_MASTER_CONTROLLER in n8n
- Central safety and control mechanism
- Checks: automation status, kill switch, daily limits, budget, failure conditions

### PHASE 2 — Creator Monitoring
- WF-02_CREATOR_MONITOR
- Apify integration
- Retrieve new content from reference creators
- Store in SOURCE_CONTENT table

### PHASE 3 — Content Analysis
- WF-03_CONTENT_ANALYZER
- OpenAI analysis of source content
- Extract principles (NOT copy content)
- WF-04_ORIGINALITY_FIREWALL
- WF-05_COMPLIANCE_ENGINE
- WF-06_OPPORTUNITY_ENGINE

### PHASE 4 — Content Strategy
- WF-07_CREATIVE_STRATEGY
- WF-08_REACH_OPTIMIZER
- WF-09_PRODUCTION_PLANNER

### PHASE 5 — Media Generation
- WF-10_IMAGE_GENERATOR
- WF-11_VIDEO_GENERATOR
- WF-12_VOICE_GENERATOR

### PHASE 6 — Video Assembly
- WF-13_VIDEO_RENDERER
- WF-14_QUALITY_CONTROL

### PHASE 7 — Publishing
- WF-15_PLATFORM_ADAPTER
- WF-16_PUBLISHER

### PHASE 8 — Analytics & Learning
- WF-17_ANALYTICS_COLLECTOR
- WF-18_LEARNING_ENGINE
- WF-19_EXPERIMENT_ENGINE

---

## 8. Development Rules

- Implement ONE workflow at a time
- Test each workflow fully before moving to the next
- Never hard-code API keys, tokens, or secrets
- Use n8n Credentials for all secrets
- Every workflow must check the Kill Switch before performing expensive or irreversible operations
- Every workflow must be idempotent (running twice must NOT create duplicates)
- Use Platform + Source Post ID as unique identifiers to prevent duplicate records
- Provide Telegram alerts for all critical failures
- Never allow infinite retries — always define a maximum

---

## 9. Current Implementation Target

**PHASE 0 + PHASE 1 ONLY.**

Do NOT implement:
- Creator scraping
- Content generation
- Image generation
- Video generation
- Voice
- Lip sync
- Video rendering
- Social publishing
- Analytics
- Learning engine

---

*Last Updated: Phase 0 — Foundation*
