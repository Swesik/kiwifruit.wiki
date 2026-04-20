# Model and Engine

This document describes the KiwiFruit application architecture and design.

---

## Storymap

<table>
<tr>
<td width="50%">

![Storymap Stage 1](storymap_stage1.png)

</td>
<td width="50%">

![Storymap Stage 2](storymap_stage2.png)

</td>
</tr>
<tr>
<td width="50%">

![Storymap Stage 3](storymap_stage3.png)

</td>
<td width="50%">

![Storymap Stage 4](storymap_stage4.png)

</td>
</tr>
</table>

---

## Engine Architecture

![Engine Architecture](engine.jpg)

---

## Model Engine

Model Engine in KiwiFruit is a multimodal recommendation module that generates personalized book suggestions for the Home Feed. It consumes heterogeneous signals produced by reading sessions, social activity, scanning behavior, and optional computer-vision mood summaries, then converts them into a unified feature representation for ranking. The goal is to provide recommendations that feel socially grounded and context aware, while keeping the computation lightweight enough for a student project.

The engine ingests signals through a dedicated Signals interface and storage. Session-related inputs include bookId, session duration, completion flags, interruptions, and timestamps. Social inputs include friend graph edges, friends' recent reads, likes and comments, and feed impressions. Scan inputs include ISBN codes, OCR title queries, source type, and confidence scores. Mood inputs come from the CV pipeline attached to a session and are represented as aggregated features such as average valence, volatility, and dominant emotion. These signals are stored as typed events, then periodically aggregated into a FeatureBundle keyed by userId.

At inference time, the Model Engine retrieves the latest FeatureBundle and produces a ranked list of candidate books. Candidates are drawn from a small pool composed of friends' books, books similar to the user's library, and books surfaced by recent scan intent. Ranking uses a transparent scoring function where each modality contributes a weighted term, with normalization to keep any single source from dominating. The output is a list of recommendedBooks containing bookId, score, and reasonTags that explain the main drivers such as friends_reading, similar_genre, recent_scan_intent, and high_focus_sessions.

The engine interfaces with the app through a single recommendation API, typically GET /recommendations, and optionally a background refresh path that writes cached results for fast Home loads.

---

## Adaptive Intelligence

Beyond book recommendations, KiwiFruit has a second intelligence layer that responds to **how the user reads** — their mood patterns, session duration trends, and engagement signals. This layer runs server-side with OpenAI (gpt-4o-mini) for narrative generation and falls back gracefully when the API is unavailable.

### Adaptive Challenges (`GET /adaptive-challenges`)

Personalizes reading goals based on the user's recent session history. The server examines up to 14 days of `session_history` and picks one of four goal shapes:

| Branch | Trigger | Goal adjustment |
|---|---|---|
| **Sustained tired** | Last 3 sessions all mood = `tired` | Duration x 0.6 (lighter) |
| **Declining engagement** | Duration trend < -25% across ≥ 4 sessions | Duration x 0.75 |
| **Improving momentum** | Duration trend > +25% across ≥ 4 sessions | Duration x 1.3 (push higher) |
| **Stable** | Default | Page-based goal from daily average |

Once the branch and numeric goal are computed, OpenAI generates a personalized **title**, **description**, and **reason** grounded in the user's actual numbers (average minutes, pages, trend %, mood distribution). The iOS client shows this as a tappable "Recommended for you" card on the Challenges tab, with a "Why this?" rationale displayed in the detail view. The recommendation is cached per-session and gated so that only one adaptive challenge can be in-flight at a time — a new recommendation is suppressed until the user completes the accepted one.

### Weather Challenges (`POST /weather-challenge`)

Takes the device's latitude/longitude, fetches current conditions from open-meteo.com (public, no API key), and asks OpenAI to compose a weather-inspired reading challenge (title, description, reason, goal, reward XP). Displayed alongside the adaptive challenge in "Recommended for you". Capped to one per calendar day and persisted in UserDefaults so the same card survives app relaunches without re-rolling.

### Mood Trend Detection (`GET /mood-trends`)

Analyzes the same session history window and classifies the user's overall trajectory as `declining`, `improving`, or `stable`. When declining (sustained tired streak or >25% duration drop), OpenAI writes a one-sentence "gentle nudge" grounded in at least one real number from the stats. The iOS client shows this as a dismissable banner at the top of the Focus tab, and only re-fetches when a new session completes (not on every tab switch) to limit OpenAI spend.

### Mood-Aware Reflection Prompts (`POST /reflection-prompt`)

After a reading session, the server generates a reflection question tailored to what the user just experienced. Inputs: book title, duration, pages read, and post-session mood. OpenAI produces a short open-ended question (under 25 words) that references the specific session context. Falls back to per-mood template banks (tired / focused / inspired) if OpenAI is unavailable. The prompt is surfaced in both the post-mood-session reflection step and the Share composer's "New Reflection" mode (when a session is attached).

### Session Summaries (`POST /session-summary`)

Produces a shareable, structured summary text from session stats:

```
Just read The Great Gatsby for 30 minutes
25 pages
Feeling inspired
Session #12 and counting
```

Exposed via a "Share this session" button on the session completion view. The summary is template-formatted (not AI-generated) — clean and predictable for social sharing. Also embedded with a date line into reflection posts when the user attaches a session in the Share composer.

### Reflection Visibility (`POST/GET/PUT /reflections`)

Reflections are stored with a `visibility` field (`private`, `friends_only`, `public`). The Share composer exposes a Private / Friends / Public picker. The `GET /reflections` endpoint enforces access control: users see all their own reflections plus followed users' `friends_only` and `public` reflections. Non-followers see nothing.

---

## Emotion Detection (Mood Map)

Uses **Mentalist** (a third-party CoreML model trained on the FER2013 dataset) for on-device emotion classification during reading sessions. Apple Vision's `VNDetectFaceRectanglesRequest` detects the face rectangle; the cropped region is then passed to Mentalist which classifies it into one of 7 emotions. These are mapped to the app's 3 `QuickMood` types:

- happy / surprise → **Inspired**
- neutral → **Focused**
- sad / angry / fear / disgust → **Tired**

Per-frame confidence values are normalized with per-emotion boost factors to compensate for FER2013's class imbalance. A voting system requires 60% majority before committing to a stable mood. The live per-frame mood is displayed immediately during the camera preview; the stable mood is used for the post-session mood picker suggestion. See [MoodMap API and Links](MoodMap-API-and-Links) for code-level details.

---

## Database Migrations

On startup, `run_migrations()` applies lightweight, idempotent schema patches (e.g., adding `reflections.title` or `session_history.mood`) so that stale dev/demo databases heal themselves without needing to be wiped. This runs alongside `init_db()` every time the server starts.

---

*Last Updated: April 20, 2026*
*Team: Team Kiwifruit*
