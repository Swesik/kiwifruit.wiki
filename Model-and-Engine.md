# Model and Engine

This document describes the KiwiFruit application architecture, system components, data flow, and the implementation of every non-UI feature. Each section explains what the component does, how it is implemented, and links directly to the corresponding source code.

All source links pin to commit [`a9b1237`](https://github.com/Swesik/kiwifruit/tree/a9b12371b561dbdce20b81d6effc526e24dbb8e3) on `main`.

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

The system is composed of a **native iOS client** (SwiftUI, MVVM) and a **Flask backend** (Python, SQLite). The iOS client never accesses the database directly; all data flows through REST API calls handled by `APIClient.swift`. State management on the client side is split across `@Observable` ViewModels and Stores, each injected via SwiftUI's `@Environment`. The backend is a single `app.py` Flask application with SQLite persistence, OpenAI integration for AI-generated content, and open-meteo for weather data.

**Data flow**: iOS View -> ViewModel/Store -> APIClient -> Flask endpoint -> SQLite + optional OpenAI/open-meteo -> JSON response -> APIClient decodes -> ViewModel updates -> SwiftUI re-renders.

---

## Authentication and User Management

The authentication system uses token-based sessions. On login, the server verifies a salted SHA-512 password hash, generates a UUID session token, and returns it to the client. The iOS `SessionStore` persists the token in `UserDefaults` and attaches it as a Bearer header on every subsequent API call. A guest mode allows unauthenticated browsing with restricted feature access.

| Component | Source |
|---|---|
| Server: login, signup, user CRUD | [app.py L521-L1370](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L521-L1370) |
| iOS: SessionStore (token persistence, guest mode) | [SessionStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/SessionStore.swift) |
| iOS: APIClient (Bearer token injection) | [APIClient.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift) |

---

## Reading Sessions

The reading session system manages the lifecycle of a focus-reading session: start, pause, resume, and complete. When the user starts a session, the server creates a record with the book title and a `started_at` timestamp. Elapsed time is accumulated server-side using `julianday` arithmetic on pause/resume boundaries, so the client never needs to trust its own clock. On completion, the server writes a row into `session_history` with the total duration, pages read, and optional mood — this history feeds into challenges, streaks, and the adaptive intelligence layer. Friends can join active sessions; the server maintains a participant list per session.

| Component | Source |
|---|---|
| Server: create / complete / pause / resume / friends / join / leave | [app.py L1428-L1709](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1428-L1709) |
| Server: session history + completed books | [app.py L1709-L1795](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1709-L1795) |
| iOS: ReadingSessionStore (session state machine) | [ReadingSessionStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/ReadingSessionStore.swift) |
| DB schema: reading_sessions + session_history tables | [schema.sql](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql) |

---

## Social Feed

The feed system enables social interaction around reading. Users create posts (with images or text), like/unlike posts, and comment on them. The server paginates the feed by creation date and returns author metadata, like counts, and comment threads. A follow/unfollow system determines whose content appears in the user's social context and also gates reflection visibility (friends_only reflections are only visible to followers).

| Component | Source |
|---|---|
| Server: posts CRUD, likes, comments, follows | [app.py L931-L1370](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L931-L1370) |
| iOS: PostsStore | [PostsStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/PostsStore.swift) |
| iOS: FeedViewModel | [FeedViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/FeedViewModel.swift) |

---

## Book Scanning and Search

Books can be added to the user's library through three paths: barcode scanning via AVFoundation, OCR-based title extraction via the Vision framework, or manual text search against the server's OpenLibrary-backed endpoint. The `BookScannerService` manages the camera session and routes detected barcodes or OCR text through `OCRBookQueryBuilder` and `CroppedTitleQueryBuilder` to clean up noisy input before querying the server. The server's `/books/search` endpoint queries OpenLibrary by title/author/ISBN and returns structured results. A separate `/books/description` endpoint fetches book descriptions from OpenLibrary's Works API with local caching.

**Platform subsystems used**: `AVFoundation` (camera capture, barcode detection), `Vision` (OCR text recognition).

| Component | Source |
|---|---|
| Server: book search + description endpoints | [app.py L618-L812](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L618-L812) |
| Server: scan payload receiver | [app.py L1370-L1427](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1370-L1427) |
| iOS: BookScannerService (AVFoundation camera + Vision OCR) | [BookScannerService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/BookScannerService.swift) |
| iOS: OCRBookQueryBuilder | [OCRBookQueryBuilder.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/OCRBookQueryBuilder.swift) |
| iOS: CroppedTitleQueryBuilder | [CroppedTitleQueryBuilder.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/CroppedTitleQueryBuilder.swift) |
| iOS: BookScanViewModel | [BookScanViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/BookScanViewModel.swift) |
| iOS: UserBooksStore | [UserBooksStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/UserBooksStore.swift) |

---

## Book Recommendations

The recommendation engine generates personalized book suggestions for the Discover tab. It uses a hybrid approach: the server's `ai_recommendations.py` module computes behavioral signals from the user's session history (reading pace, genre distribution, completion rate) and feeds them alongside user preferences into OpenAI to produce contextually relevant suggestions. Cover art URLs are fetched from OpenLibrary. The iOS `RecommendationsStore` caches results and the Discover view renders them as a horizontal scroll of book cards.

**Third-party services used**: OpenAI API (gpt-4o-mini) for recommendation generation, OpenLibrary API for cover art.

| Component | Source |
|---|---|
| Server: /recommendations endpoint | [app.py L813-L930](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L813-L930) |
| Server: AI recommendation engine | [ai_recommendations.py](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py) |
| iOS: RecommendationsStore | [RecommendationsStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/RecommendationsStore.swift) |

---

## Challenge System

The challenge system gives users goal-oriented structure around their reading. Challenges come from three sources: a static bank bundled as `ChallengeBank.json`, user-created custom challenges, and AI-generated adaptive recommendations. Each challenge has a goal unit (minutes/week, pages/month, books/month), a goal count, a time window, and XP reward. `ChallengeViewModel` orchestrates progress calculation by fetching session history and completed books from the server, computing how much of each active challenge's goal has been met, and detecting expiry. Users can accept up to 3 challenges simultaneously, and completed challenges are promoted to a separate list with their XP recorded.

Challenge state is persisted locally via `ChallengeStorage` (UserDefaults-backed) so progress survives app restarts without a server round-trip for the challenge itself.

| Component | Source |
|---|---|
| iOS: Challenge data model (goal, expiry, progress, adaptive/weather flags) | [Challenge.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/Challenge.swift) |
| iOS: ChallengeViewModel (accept, abandon, progress, streak, adaptive gate) | [ChallengeViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift) |
| iOS: ChallengeStorage (UserDefaults persistence + weather cache) | [ChallengeStorage.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/ChallengeStorage.swift) |
| Static challenge bank | [ChallengeBank.json](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Assets/ChallengeBank.json) |

---

## Adaptive Intelligence

Beyond book recommendations, KiwiFruit has a second intelligence layer that responds to **how the user reads** — their mood patterns, session duration trends, and engagement signals. This layer runs server-side with OpenAI (gpt-4o-mini) for narrative generation and falls back gracefully when the API is unavailable.

### Adaptive Challenges

Personalizes reading goals based on the user's recent session history. The server examines up to 14 days of `session_history` and picks one of four goal shapes:

| Branch | Trigger | Goal adjustment |
|---|---|---|
| **Sustained tired** | Last 3 sessions all mood = `tired` | Duration x 0.6 (lighter) |
| **Declining engagement** | Duration trend < -25% across >= 4 sessions | Duration x 0.75 |
| **Improving momentum** | Duration trend > +25% across >= 4 sessions | Duration x 1.3 (push higher) |
| **Stable** | Default | Page-based goal from daily average |

Once the branch and numeric goal are computed, OpenAI generates a personalized title, description, and reason grounded in the user's actual numbers. The recommendation is cached per-session and gated so that only one adaptive challenge can be in-flight at a time.

| Component | Source |
|---|---|
| Server: /adaptive-challenges endpoint + branch logic | [app.py L1979-L2091](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1979-L2091) |
| Server: OpenAI narrative generation | [app.py L2093-L2159](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2093-L2159) |
| iOS: refreshAdaptiveRecommendation (fetch + cache + gate) | [ChallengeViewModel.swift L142-L167](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L142-L167) |

### Weather Challenges

Takes the device's latitude/longitude via CoreLocation, fetches current conditions from open-meteo.com (public API, no key required), and asks OpenAI to compose a weather-inspired reading challenge. Capped to one per calendar day and persisted in UserDefaults so the same card survives app relaunches.

**Platform subsystems used**: `CoreLocation` (device coordinates). **Third-party services**: open-meteo.com (weather data), OpenAI (challenge narrative).

| Component | Source |
|---|---|
| Server: /weather-challenge endpoint | [app.py L2302-L2348](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2302-L2348) |
| Server: OpenAI weather challenge generation | [app.py L2235-L2300](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2235-L2300) |
| iOS: WeatherChallengeService (CoreLocation + API call) | [WeatherChallengeService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/WeatherChallengeService.swift) |
| iOS: daily cache in ChallengeStorage | [ChallengeStorage.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/ChallengeStorage.swift) |

### Mood Trend Detection

Analyzes the session history window and classifies the user's overall trajectory as `declining`, `improving`, or `stable`. When declining, OpenAI writes a one-sentence nudge grounded in at least one real number from the stats. The iOS client shows this as a dismissable banner on the Focus tab and only re-fetches when a new session completes to limit OpenAI spend.

| Component | Source |
|---|---|
| Server: /mood-trends endpoint | [app.py L1870-L1977](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1870-L1977) |
| Server: OpenAI nudge generation | [app.py L2161-L2215](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2161-L2215) |
| iOS: MoodTrendsViewModel | [MoodTrendsViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodTrendsViewModel.swift) |

### Mood-Aware Reflection Prompts

After a reading session, the server generates a reflection question tailored to what the user just experienced. Inputs: book title, duration, pages read, and post-session mood. OpenAI produces a short open-ended question referencing the specific session context. Falls back to per-mood template banks if OpenAI is unavailable.

**Third-party service**: OpenAI API (gpt-4o-mini).

| Component | Source |
|---|---|
| Server: /reflection-prompt endpoint | [app.py L2413-L2444](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2413-L2444) |
| Server: OpenAI prompt + template fallback | [app.py L2350-L2411](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2350-L2411) |
| iOS: MoodCaptureViewModel (mood session path) | [MoodCaptureViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodCaptureViewModel.swift) |
| iOS: ShareComposerViewModel (share composer path) | [ShareComposerViewModel.swift L127-L154](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L127-L154) |

### Session Summaries and Sharing

Produces a shareable, structured summary from session stats (book, duration, pages, mood, streak count). Exposed via a "Share this session" button on the session completion view. The summary is template-formatted for clean social sharing. The Share composer also embeds summaries into reflection posts when the user attaches a session.

| Component | Source |
|---|---|
| Server: /session-summary endpoint | [app.py L2446-L2491](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2446-L2491) |
| iOS: SessionShareViewModel | [SessionShareViewModel.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/SessionShareViewModel.swift) |
| iOS: ShareComposerViewModel (caption building) | [ShareComposerViewModel.swift L284-L303](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L284-L303) |

### Reflection Visibility

Reflections are stored with a `visibility` field (`private`, `friends_only`, `public`). The `GET /reflections` endpoint enforces access control: users see all their own reflections plus followed users' non-private reflections. Non-followers see nothing.

| Component | Source |
|---|---|
| Server: reflections CRUD with visibility enforcement | [app.py L2493-L2697](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2493-L2697) |
| DB: reflections table with visibility CHECK constraint | [schema.sql L123-L135](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql#L123-L135) |
| iOS: ShareComposerViewModel (visibility picker logic) | [ShareComposerViewModel.swift L22-L43](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L22-L43) |

---

## Emotion Detection (Mood Map)

Uses **Mentalist** (a third-party CoreML model trained on the FER2013 dataset) for on-device emotion classification during reading sessions. Apple Vision's `VNDetectFaceRectanglesRequest` detects the face rectangle; the cropped region is passed to Mentalist which classifies it into one of 7 emotions mapped to 3 `QuickMood` types: happy/surprise to Inspired, neutral to Focused, sad/angry/fear/disgust to Tired.

Per-frame confidence values are normalized with per-emotion boost factors to compensate for FER2013's class imbalance. A voting system requires 60% majority before committing to a stable mood. The live per-frame mood is displayed immediately during the camera preview; the stable mood is used for the post-session mood picker suggestion.

**Platform subsystems used**: `AVFoundation` (camera capture), `Vision` (face rectangle detection). **Third-party SDK**: Mentalist (CoreML emotion model, FER2013).

| Component | Source |
|---|---|
| iOS: MentalistEmotionAnalyzer (pixel buffer to mood) | [MentalistEmotionAnalyzer.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MentalistEmotionAnalyzer.swift) |
| iOS: MoodMapCaptureService (camera + Vision + voting) | [MoodMapCaptureService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift) |
| iOS: MoodSessionStore (session state + persistence) | [MoodSessionStore.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/MoodSessionStore.swift) |

---

## Speed Reading

The speed reading feature parses uploaded epub files into chapters on the server, then presents them word-by-word on the client with a configurable words-per-minute rate. The server handles epub upload, metadata extraction (Dublin Core), and background chapter parsing via threading. Reading position (chapter + word index) is persisted server-side so users can resume across devices.

| Component | Source |
|---|---|
| Server: epub upload, detail, chapters, chapter text, position | [app.py L2699-L3040](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2699-L3040) |
| DB: epubs + epub_chapters tables | [schema.sql](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql) |

---

## User Preferences

User reading preferences (daily goal minutes, preferred genres) are stored server-side and used to personalize the recommendation engine. The iOS Settings view lets users adjust these values, which are saved via `PUT /preferences` and loaded on app launch.

| Component | Source |
|---|---|
| Server: preferences GET/PUT | [app.py L1796-L1868](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1796-L1868) |

---

## Database and Migrations

The backend uses SQLite with a schema defined in `schema.sql`. On startup, `run_migrations()` applies lightweight, idempotent schema patches (e.g., adding `reflections.title` or `session_history.mood`) so that stale dev/demo databases heal themselves without needing to be wiped. This runs alongside `init_db()` every time the server starts.

| Component | Source |
|---|---|
| Schema definition | [schema.sql](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql) |
| Server: run_migrations() | [app.py L295-L319](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L295-L319) |

---

## Third-Party Services and Platform Subsystems Summary

| Service / Subsystem | Used For | Integration Point |
|---|---|---|
| **OpenAI** (gpt-4o-mini) | Adaptive challenge narrative, weather challenge copy, mood nudge, reflection prompts, book recommendations | Server-side via `openai` Python SDK |
| **open-meteo.com** | Current weather conditions for weather challenges | Server-side HTTP fetch (no API key) |
| **OpenLibrary** | Book search results + cover art URLs + descriptions | Server-side HTTP fetch |
| **Mentalist** (CoreML, FER2013) | On-device emotion classification from camera frames | iOS via Swift Package, runs in `MentalistEmotionAnalyzer` |
| **Apple Vision** | Face rectangle detection (pre-Mentalist crop) + OCR text recognition | iOS `VNDetectFaceRectanglesRequest` + `VNRecognizeTextRequest` |
| **AVFoundation** | Camera capture for mood map + barcode scanning | iOS `AVCaptureSession` + `AVCaptureVideoDataOutput` |
| **CoreLocation** | Device coordinates for weather challenges | iOS `CLLocationManager` in `WeatherChallengeService` |
| **FamilyControls / ManagedSettings** | Block distracting apps during reading sessions | iOS native framework |

---

*Last Updated: April 20, 2026*
*Team: Team Kiwifruit*
