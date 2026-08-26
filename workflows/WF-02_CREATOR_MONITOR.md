# WF-02 — CREATOR MONITOR

> **Workflow ID:** WF-02_CREATOR_MONITOR
> **Purpose:** Fetch new posts from reference Instagram creators and store them in SOURCE_CONTENT.
> **Phase:** Phase 2
> **Trigger:** Schedule — every 4 hours
> **Does NOT:** Analyze content, generate anything, or publish anything.
> **Data source:** Apify Instagram Scraper
> **State tables used:** REFERENCE_CREATORS (read + update), SOURCE_CONTENT (read + append), SYSTEM_CONFIG (read)

---

## 1. Responsibility

WF-02 monitors the Instagram accounts of reference creators.

It fetches their recent posts, checks for duplicates, and stores any new posts into the `SOURCE_CONTENT` Google Sheet with status `NEW`.

It does NOT analyze the content — that is WF-03's job.

---

## 2. Idempotency Rule

The unique identifier for a post is:

```
Platform + Source Post ID (Instagram shortCode)
```

Before adding any post to SOURCE_CONTENT:
- Search for an existing row where `Source Post ID` = `shortCode`
- If found → SKIP (do not create a duplicate)
- If not found → APPEND new row

Running WF-02 twice must never create duplicate SOURCE_CONTENT records.

---

## 3. Node-by-Node Flow

```
[1] SCHEDULE TRIGGER (every 4 hours)
          │
          ▼
[2] READ SYSTEM_CONFIG (Google Sheets)
          │
          ▼
[3] CHECK: Kill Switch?
    Kill Switch = TRUE → [STOP] End workflow
          │ FALSE (safe)
          ▼
[4] READ REFERENCE_CREATORS (Google Sheets)
    Filter: Active = TRUE
          │
          ▼
[5] LOOP: For each active creator
          │
          ▼
[6] CALL APIFY: Start Instagram Scraper
    Actor: apify/instagram-scraper
    Input: creator profile URL, last 20 posts
          │
          ▼
[7] WAIT: 90 seconds (allow Apify run to complete)
          │
          ▼
[8] GET APIFY RESULTS: Fetch dataset items
          │
          ▼
[9] SPLIT: For each post returned
          │
          ▼
[10] CHECK DUPLICATE: Search SOURCE_CONTENT for this shortCode
    Found → [SKIP] continue to next post
          │ Not found
          ▼
[11] APPEND: New row to SOURCE_CONTENT (status: NEW)
          │
          ▼
[12] UPDATE: Last Checked + Last Successful Check in REFERENCE_CREATORS
          │
          ▼
[13] END
```

---

## 4. Node Specifications

### Node 1 — Schedule Trigger
- **Type:** Schedule Trigger
- **Interval:** Every 4 hours

---

### Node 2 — Read SYSTEM_CONFIG
- **Type:** Google Sheets — Get Rows
- **Sheet:** SYSTEM_CONFIG
- **Purpose:** Read Kill Switch value before doing any external API calls

---

### Node 3 — Check: Kill Switch
- **Type:** IF
- **Condition:** `String($json['Kill Switch']).toUpperCase()` equals `FALSE`
- **FALSE branch (switch ON):** Stop workflow
- **TRUE branch (switch OFF):** Continue

---

### Node 4 — Read REFERENCE_CREATORS
- **Type:** Google Sheets — Get Rows
- **Sheet:** REFERENCE_CREATORS
- **Filter:** Returns all rows (filter Active = TRUE in next Code node)

---

### Node 5 — Filter Active Creators (Code)
- **Type:** Code node
- **Logic:**
  ```javascript
  return $input.all().filter(item => 
    String(item.json['Active']).toUpperCase() === 'TRUE'
  );
  ```

---

### Node 6 — Call Apify: Start Run
- **Type:** HTTP Request
- **Method:** POST
- **URL:**
  ```
  https://api.apify.com/v2/acts/apify~instagram-scraper/runs
  ```
- **Authentication:** Header Auth → `Apify - AI Influencer System`
- **Body (JSON):**
  ```json
  {
    "directUrls": ["https://www.instagram.com/{{ $json['Creator Name'] }}/"],
    "resultsType": "posts",
    "resultsLimit": 20,
    "addParentData": false
  }
  ```
- **Returns:** `{ "data": { "id": "runId", "defaultDatasetId": "datasetId" } }`

---

### Node 7 — Wait: 90 Seconds
- **Type:** Wait
- **Duration:** 90 seconds
- **Purpose:** Give Apify time to complete the scrape before fetching results

---

### Node 8 — Get Apify Results
- **Type:** HTTP Request
- **Method:** GET
- **URL:**
  ```
  https://api.apify.com/v2/datasets/{{ $json.data.defaultDatasetId }}/items?limit=20
  ```
- **Authentication:** Header Auth → `Apify - AI Influencer System`
- **Returns:** Array of post objects

---

### Node 9 — Split Posts
- **Type:** Split Out (or Code node to split array)
- **Purpose:** Process each post individually for duplicate checking

---

### Node 10 — Check Duplicate in SOURCE_CONTENT
- **Type:** Google Sheets — Get Rows
- **Sheet:** SOURCE_CONTENT
- **Filter:** Source Post ID = `{{ $json.shortCode }}`
- **Returns:** 0 rows (new) or 1+ rows (duplicate)

---

### Node 11 — IF: Is New Post?
- **Type:** IF
- **Condition:** Row count from Node 10 = 0 (post not found → it is new)
- **TRUE (new):** Append to SOURCE_CONTENT
- **FALSE (duplicate):** Skip

---

### Node 12 — Append to SOURCE_CONTENT
- **Type:** Google Sheets — Append Row
- **Sheet:** SOURCE_CONTENT
- **Fields mapped:**

| SOURCE_CONTENT Column | Value |
|:---|:---|
| Source ID | `SC_{{ $json.shortCode }}` |
| Creator ID | `CREATOR_001` |
| Platform | `INSTAGRAM` |
| Source Post ID | `{{ $json.shortCode }}` |
| Source URL | `{{ $json.url }}` |
| Published At | `{{ $json.timestamp }}` |
| Retrieved At | `{{ $now.toISO() }}` |
| Caption | `{{ $json.caption }}` |
| Transcript | *(blank — filled by WF-03)* |
| Duration | `{{ $json.videoDuration }}` |
| Media URL | `{{ $json.videoUrl || $json.displayUrl }}` |
| Thumbnail URL | `{{ $json.displayUrl }}` |
| Views | `{{ $json.videoViewCount }}` |
| Likes | `{{ $json.likesCount }}` |
| Comments | `{{ $json.commentsCount }}` |
| Shares | *(not available from Instagram)* |
| Saves | *(not available from Instagram)* |
| Analysis Status | `NEW` |
| Used Status | `NOT_USED` |
| Raw Data | `{{ JSON.stringify($json) }}` |
| Error | *(blank)* |
| Created At | `{{ $now.toISO() }}` |
| Updated At | `{{ $now.toISO() }}` |

---

### Node 13 — Update REFERENCE_CREATORS
- **Type:** Google Sheets — Update Row
- **Sheet:** REFERENCE_CREATORS
- **Match on:** Creator ID = `CREATOR_001`
- **Fields to update:**
  - `Last Checked` = `{{ $now.toISO() }}`
  - `Last Successful Check` = `{{ $now.toISO() }}`
  - `Monitoring Status` = `ACTIVE`

---

## 5. Apify Actor Details

| Property | Value |
|:---|:---|
| Actor | `apify/instagram-scraper` |
| Input: directUrls | Creator profile URL |
| Input: resultsType | `posts` |
| Input: resultsLimit | `20` (fetch last 20 posts) |
| Estimated cost | ~$0.002–0.01 per run (within free tier) |

---

## 6. Data Fields Returned by Apify

| Apify Field | Maps To |
|:---|:---|
| `shortCode` | Source Post ID (unique key) |
| `url` | Source URL |
| `caption` | Caption |
| `timestamp` | Published At |
| `likesCount` | Likes |
| `commentsCount` | Comments |
| `videoViewCount` | Views |
| `videoDuration` | Duration |
| `videoUrl` | Media URL |
| `displayUrl` | Thumbnail URL |

---

## 7. Error Handling

| Error | Action |
|:---|:---|
| Apify run fails | Update REFERENCE_CREATORS: Last Error = error message, Monitoring Status = ERROR |
| Apify returns 0 results | Update Last Checked, log warning, continue |
| Google Sheets write fails | Retry once. If still fails, log error and continue to next post |
| Kill Switch detected | Stop immediately — no API calls made |

---

## 8. Test Scenarios

| Test | Setup | Expected |
|:---|:---|:---|
| Test 1 | Run workflow normally | Posts appear in SOURCE_CONTENT with status NEW |
| Test 2 | Run workflow again immediately | No duplicate rows created |
| Test 3 | Set Kill Switch = TRUE | Workflow stops before calling Apify |
| Test 4 | Set Active = FALSE for creator | Workflow fetches 0 creators, ends cleanly |

---

## 9. Credentials Required

| Credential | Type | Used In |
|:---|:---|:---|
| `Google Sheets - AI Influencer System` | OAuth2 | Nodes 2, 4, 10, 12, 13 |
| `Apify - AI Influencer System` | Header Auth | Nodes 6, 8 |

---

*Last Updated: Phase 2 — Specification complete, not yet built in n8n*
