# Model and Engine

This document describes the KiwiFruit application architecture, system components, data flow, and the implementation of every non-UI feature. Each section explains what the component does, how it is implemented at the algorithm level, and links directly to the corresponding source code inline.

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

The system is composed of a **native iOS client** (SwiftUI, MVVM) and a **Flask backend** (Python, SQLite). The iOS client never accesses the database directly; all data flows through REST API calls handled by [`APIClient.swift`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift). State management on the client side is split across `@Observable` ViewModels and Stores, each injected via SwiftUI's `@Environment`. The backend is a single [`app.py`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py) Flask application with SQLite persistence, OpenAI integration for AI-generated content, and open-meteo for weather data.

**Per-request data flow**: An iOS View triggers a user action -> the corresponding `@Observable` ViewModel calls a method on the injected `APIClientProtocol` -> [`RESTAPIClient`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift) constructs the HTTP request with Bearer token from [`SessionStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/SessionStore.swift) -> Flask endpoint receives the request, queries SQLite (and optionally calls OpenAI or open-meteo) -> returns JSON -> `RESTAPIClient` decodes the response using `JSONDecoder` with `.convertFromSnakeCase` key strategy -> ViewModel updates its `@Observable` properties -> SwiftUI automatically re-renders the affected views.

---

## Authentication and User Management

The authentication system uses token-based sessions. When the user [logs in via `POST /sessions`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L551-L616), the server verifies the password against a salted SHA-512 hash stored in the `users` table, generates a UUID session token, inserts it into the `sessions` table, and returns the token alongside the user object. The iOS [`SessionStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/SessionStore.swift) persists the token in `UserDefaults` and sets it on `RESTAPIClient.authToken`, which injects it as a `Bearer` header on every subsequent request. On app launch, [`GET /users/me`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L521-L550) validates the stored token against the server. A [guest mode](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/SessionStore.swift) allows unauthenticated browsing with restricted feature access (no challenges, no recommendations, no profile).

---

## Reading Sessions

The reading session system manages the full lifecycle of a focus-reading session. When the user [creates a session via `POST /reading-sessions`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1428-L1465), the server records the book title and a `started_at` timestamp. Elapsed time is accumulated entirely server-side using SQLite's `julianday` arithmetic on [pause](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1526-L1563) and [resume](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1565-L1598) boundaries so the client never needs to trust its own clock. On [completion](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1466-L1525), the server writes a row into `session_history` containing the total `duration_seconds`, optional `pages_read`, and optional `mood` -- this history table is the primary data source feeding challenges, streaks, adaptive intelligence, and mood trend detection.

The iOS [`ReadingSessionStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/ReadingSessionStore.swift) manages the client-side state machine (idle -> running -> paused -> completed) and exposes `completedSeconds`, `completedPagesRead`, and `bookTitle` for the completion view. Friends can [join active sessions](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1641-L1675) and [leave](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1676-L1708); the server maintains a `session_participants` join table. The [`/reading-sessions/friends`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1600-L1640) endpoint returns active sessions of followed users so the Focus tab can display a "Join" section.

---

## Social Feed

The [feed system](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L931-L1010) enables social interaction around reading. Users create posts with images (multipart upload) or text-only captions. The server [paginates the feed](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L953-L967) by creation date descending, joining each post with its author's profile and aggregating like counts. Users can [like/unlike posts](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1012-L1049) (deduplicated per user) and [comment](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1121-L1166) on them. A [follow/unfollow system](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1194-L1236) determines whose content appears in the user's social context and also gates reflection visibility (friends_only reflections are only visible to followers). The iOS [`PostsStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/PostsStore.swift) manages the local feed array and [`FeedViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/FeedViewModel.swift) handles pagination state.

---

## Book Scanning and Search

Books can be added to the user's library through three paths. The first is **barcode scanning**: [`BookScannerService`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/BookScannerService.swift) opens the back camera via `AVCaptureSession` and uses `AVCaptureMetadataOutput` to detect EAN-13 barcodes in real time. The second is **OCR-based title extraction**: the same camera feed is passed through Apple Vision's `VNRecognizeTextRequest` to extract text from book covers and spines. Raw OCR output is noisy, so [`OCRBookQueryBuilder`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/OCRBookQueryBuilder.swift) cleans up the recognized strings (trimming publisher boilerplate, filtering low-confidence lines) and [`CroppedTitleQueryBuilder`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/CroppedTitleQueryBuilder.swift) handles cropped-region text. The third is **manual text search**: the user types a query, and [`BookSearchViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/BookSearchViewModel.swift) sends it to the server's [`/books/search`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L618-L703) endpoint, which queries OpenLibrary by title/author/ISBN and returns structured results. A separate [`/books/description`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L704-L812) endpoint fetches full book descriptions from OpenLibrary's Works API with server-side caching. Matched books are stored locally in [`UserBooksStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/UserBooksStore.swift) with ISBN-based deduplication.

---

## Book Recommendations

The recommendation engine generates personalized book suggestions for the Discover tab. The server's [`ai_recommendations.py`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py) module first [computes behavioral signals](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py) from the user's `session_history` (reading pace as pages/minute, genre distribution from completed books, session frequency, average duration) and their saved preferences (daily goal, preferred genres from `GET /preferences`). These signals are combined into a user-context string and sent to OpenAI (gpt-4o-mini) which returns a ranked list of book suggestions with reasoning. The [`/recommendations`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L813-L930) endpoint then fetches cover art URLs from OpenLibrary for each suggestion and returns the final payload. On the iOS side, [`RecommendationsStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/RecommendationsStore.swift) caches results and the Discover view renders them as a horizontal scroll of book cards with title and author.

---

## Challenge System

The challenge system gives users goal-oriented structure around their reading. Challenges come from three sources: a [static bank bundled as `ChallengeBank.json`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Assets/ChallengeBank.json) (loaded at runtime via `Bundle.main` with a `fatalError` on parse failure), user-created custom challenges, and AI-generated adaptive recommendations. The [`Challenge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/Challenge.swift) struct has a `goalUnit` (e.g., `minutes/week`, `pages/month`, `books/month`), `goalCount`, time window (week or month derived from the unit string), `rewardXP`, and runtime fields (`progress`, `state`, `joinedAt`, `isAdaptive`, `isWeather`, `reason`). The struct uses a [custom `init(from: Decoder)`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/Challenge.swift#L71-L84) with `decodeIfPresent` for runtime-only fields so that `ChallengeBank.json` (which only carries the catalog shape) doesn't need to include `progress` or `state`.

[`ChallengeViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift) orchestrates the full lifecycle. The [`accept`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L38-L49) method enforces a maximum of 3 active challenges, sets `state = .accepted` and `joinedAt = Date()`. Progress is calculated in [`refreshSessionData`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L119-L140) by fetching `session_history` and `completed_books` from the server, then [`applyProgress`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L182-L214) iterates over each active challenge's time window, sums the matching metric (total minutes for minute-based goals, page count for page goals, completed book count for book goals), and computes `progress` as a 0-1 fraction. Challenges at `progress >= 1.0` are [promoted to completed](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L224-L235) with their XP. Expired challenges (past their time window with `progress < 1.0`) are [removed](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L216-L222). All state is persisted via [`ChallengeStorage`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/ChallengeStorage.swift) (UserDefaults-backed `JSONEncoder`/`Decoder`), which also caches the weather challenge with a fetch timestamp to enforce the daily cap.

---

## Adaptive Intelligence

Beyond book recommendations, KiwiFruit has a second intelligence layer that responds to **how the user reads**. This layer runs server-side with OpenAI (gpt-4o-mini) for narrative generation.

### Adaptive Challenges

The [`/adaptive-challenges`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1979-L2091) endpoint personalizes reading goals from the user's recent session history. The server [queries up to 14 days of `session_history`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2007-L2016) (falling back to all available if 14 days yields nothing) and computes three signals:

1. **Sustained tired streak**: the [last 3 sessions' mood values](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2018-L2019) are checked; if all three are `"tired"`, the user is burning out.
2. **Duration trend**: the session window is [split into first and second halves](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2027-L2033) and the average `duration_seconds` of each half is compared. A drop > 25% signals declining engagement; a rise > 25% signals improving momentum. This requires >= 4 sessions (so each half has >= 2 data points).
3. **Average pages/duration**: used to set the numeric goal.

The four branches produce different goal multipliers: sustained-tired uses **0.6x** the average duration (lighter), declining uses **0.75x**, improving uses **1.3x** (push higher), and stable falls through to a page-based goal at the user's actual daily page average x 7. Once the branch and goal are determined, [`_openai_adaptive_narrative`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2093-L2159) sends the full stat bundle (average minutes, average pages, trend %, session count, mood distribution, branch context hint) to OpenAI with `response_format=json_object` to get a structured `{description, reason}` response. The prompt explicitly requires the model to cite at least one real number from the stats. If OpenAI fails, the endpoint returns `available: false` (no template fallback).

On the iOS side, [`refreshAdaptiveRecommendation`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L142-L167) fetches the recommendation and caches it in memory. A [`hasActiveAdaptiveChallenge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L171-L173) gate suppresses new recommendations while the user has an accepted adaptive challenge still in-progress -- a new one is only generated after the previous one is completed. Pull-to-refresh bypasses the cache for an explicit re-roll.

### Weather Challenges

[`WeatherChallengeService`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/WeatherChallengeService.swift) requests the device's latitude/longitude via `CLLocationManager` with a [3-second hard timeout](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/WeatherChallengeService.swift#L80-L86) guarded by `Mutex` -- if the location permission dialog never resolves (common in the simulator), the timeout fires and the service falls back to default coordinates (Ann Arbor, MI: 42.28, -83.74). The coordinates are sent to the server's [`/weather-challenge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2302-L2348) endpoint, which fetches current conditions from [open-meteo.com](https://open-meteo.com) (WMO weather code + temperature in Celsius), maps the weather code to a [human-readable condition label](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2217-L2233), and passes it to [`_openai_weather_challenge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2235-L2300) which asks OpenAI to compose a weather-inspired challenge with title, description, reason, goalUnit, goalCount, and rewardXP (clamped 20-50 based on weather severity). The result is cached in [`ChallengeStorage`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/ChallengeStorage.swift) with a fetch timestamp and [`refreshWeather`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ChallengeViewModel.swift#L95-L117) checks `Calendar.isDate(inSameDayAs:)` before calling the server, so each device rolls at most one weather challenge per calendar day.

### Mood Trend Detection

The [`/mood-trends`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1870-L1977) endpoint analyzes the same 14-day session window and classifies the user's trajectory. The trend logic mirrors adaptive challenges: sustained-tired (3 consecutive tired moods) or duration drop > 25% yields `"declining"`; duration rise > 25% yields `"improving"`; everything else is `"stable"`. When declining, [`_openai_mood_trend_nudge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2161-L2215) generates a one-sentence compassionate nudge. The prompt requires embedding at least one specific number (average minutes, pages, trend %, or tired count) and uses `temperature=0.8` for variety. On the iOS side, [`MoodTrendsViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodTrendsViewModel.swift) tracks the last-seen `sessionHistory.count` and [only re-fetches when it changes](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodTrendsViewModel.swift#L35-L47) (i.e., a new session landed), preventing redundant OpenAI calls on tab switches. Dismissing the banner is transient (in-memory flag); the next new session resets it so the user gets a fresh assessment.

### Mood-Aware Reflection Prompts

After a reading session, the [`/reflection-prompt`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2413-L2444) endpoint generates a tailored reflection question. The server receives `book_title`, `duration_minutes`, `pages_read`, and `mood` and passes them to [`_openai_reflection_prompt`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2376-L2411), which asks OpenAI for a short open-ended question (under 25 words) that references the specific session context. If OpenAI is unavailable, [`_fallback_reflection_prompt`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2350-L2375) selects a random template from mood-specific banks (3 templates per mood: tired, focused, inspired) that embed the book title and duration. On the iOS side, the prompt is requested by [`MoodCaptureViewModel.loadPrompt`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodCaptureViewModel.swift#L21-L37) (after a mood session) and by [`ShareComposerViewModel.loadPromptIfNeeded`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L127-L154) (when the user attaches a session in the Share composer -- using the attached session's real mood/duration/pages rather than hardcoded defaults).

### Session Summaries and Sharing

The [`/session-summary`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2446-L2491) endpoint produces a structured, copy-to-social-ready text block from session stats. It concatenates the book title with duration, optionally adds pages and a mood label (`"Feeling focused"` / `"Feeling inspired"` / `"Winding down"`), queries `session_history` for the user's total session count, and appends `"Session #N and counting"` when N > 1. This is deliberately template-formatted (not AI-generated) for clean, predictable social sharing. On the iOS side, [`SessionShareViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/SessionShareViewModel.swift) calls the endpoint and the completion view presents a "Share this session" button. The Share composer can also [embed the summary with a date line](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L284-L303) into reflection posts when the user attaches a session.

### Reflection Visibility

Reflections are stored in the [`reflections` table](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql#L123-L135) with a `visibility` column constrained to `CHECK (visibility IN ('private', 'friends_only', 'public'))`. The [`POST /reflections`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2493-L2572) endpoint validates this value on creation. The [`GET /reflections`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2574-L2629) endpoint enforces access control: it returns all of the authenticated user's own reflections (all visibilities) plus followed users' reflections where `visibility IN ('friends_only', 'public')`. Non-followers see nothing. The [`PUT /reflections/<id>`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2631-L2672) endpoint allows the owner to change visibility after creation (used by the Share composer's Past-reflection mode). On the iOS side, the [`ReflectionVisibility` enum](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L22-L43) maps the three options to their API values and the Share composer renders a Private / Friends / Public picker.

---

## Emotion Detection (Mood Map)

The Mood Map feature uses on-device computer vision to detect the user's facial expression during reading sessions and classify it into one of three moods. The pipeline has two stages. First, each camera frame (captured by `AVCaptureSession` on a [background serial `DispatchQueue`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L48) -- required by the AVFoundation API) is passed to Apple Vision's `VNDetectFaceRectanglesRequest` which [locates the face bounding box](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L245-L275) without performing any expression analysis. Second, the cropped face region is passed to [`MentalistEmotionAnalyzer.analyze`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MentalistEmotionAnalyzer.swift#L31-L57), which converts the `CVPixelBuffer` to a `CGImage`, feeds it to the **Mentalist** CoreML model (a third-party Swift Package trained on the FER2013 dataset of ~35,000 labeled 48x48 facial images), and receives a probability distribution over 7 emotions: happy, angry, disgust, fear, sad, surprise, neutral.

The dominant emotion (highest probability) is then [mapped to one of the app's 3 `QuickMood` types](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MentalistEmotionAnalyzer.swift#L68-L77): happy/surprise -> **Inspired**, neutral -> **Focused**, sad/angry/fear/disgust -> **Tired**. Because the FER2013 model's raw probabilities are skewed across classes (happy often scores near 0.9 while disgust/fear rarely clear 0.3 even when dominant), the confidence is [normalized with per-emotion boost factors](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MentalistEmotionAnalyzer.swift#L96-L111) (e.g., happy: 0.85, fear: 0.60) divided by a reference baseline of 0.57 and clamped to a maximum of 0.95 to avoid over-promising certainty. These boost values were tuned empirically against labeled test frames.

The per-frame result is stored in [`MoodMapCaptureService`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift) which maintains two layers of output. The **live mood** (`liveMood`, `liveConfidence`) updates every frame for immediate UI feedback. The **stable mood** (`detectedMood`) uses a [voting system](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L190-L218): each frame's mood is tallied in `moodVotes`; only when one mood reaches >= 60% of total votes does it become the committed detected mood. Additionally, a tired-suppression rule overrides the result: if tired votes are [<= 30% of total frames](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L200-L206), the system favors focused instead, since brief tired classifications during reading are common (e.g., looking down at a page). Frames are [rate-limited to ~6-7 fps](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L232-L239) (0.15s minimum gap, enforced atomically via `Mutex<TimeInterval>`) to balance detection responsiveness against CPU/battery cost. Session results are persisted by [`MoodSessionStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/MoodSessionStore.swift) in `UserDefaults`.

---

## Speed Reading

The speed reading feature parses uploaded epub files into chapters on the server, then presents them word-by-word on the client. On [epub upload (`POST /epub`)](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2699-L2770), the server saves the file, extracts Dublin Core metadata (title, author) using the `ebooklib` Python library, creates a database record with `LOADING` status, and spawns a [background thread](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2753-L2770) to parse chapters. Each chapter's HTML content is stripped to plaintext via BeautifulSoup and stored in the `epub_chapters` table. Reading position (chapter number + word index) is [persisted server-side](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2959-L3040) via `GET/PUT /speed-reading/progress/<epub_id>` so users can resume across devices.

---

## User Preferences

User reading preferences (daily goal minutes, preferred genres) are stored server-side in the `user_preferences` table and exposed via [`GET/PUT /preferences`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1796-L1868). These values feed directly into the recommendation engine (genre preferences influence book selection) and are displayed in the iOS Settings view.

---

## Database and Migrations

The backend uses SQLite with a schema defined in [`schema.sql`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/schema.sql) (11 tables: users, sessions, posts, likes, comments, following, reading_sessions, session_participants, session_history, completed_books, reflections, user_preferences, epubs, epub_chapters). On startup, [`run_migrations()`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L295-L319) checks `PRAGMA table_info` and applies idempotent `ALTER TABLE ADD COLUMN` patches for columns that shipped after the initial schema (e.g., `reflections.title`, `session_history.mood`). This allows stale dev/demo databases to heal without being wiped and re-seeded.

---

## Third-Party Services and Platform Subsystems Summary

| Service / Subsystem | Used For | Integration Point |
|---|---|---|
| **OpenAI** (gpt-4o-mini) | Adaptive challenge narrative, weather challenge copy, mood nudge, reflection prompts, book recommendations | Server-side via `openai` Python SDK; 8s timeout; `response_format=json_object` for structured outputs |
| **open-meteo.com** | Current weather conditions (WMO code + temperature) | Server-side `urllib.request` fetch; no API key required |
| **OpenLibrary** | Book search, cover art URLs, book descriptions | Server-side HTTP fetch with local caching for descriptions |
| **Mentalist** (CoreML, FER2013) | On-device 7-class emotion classification from camera frames | iOS Swift Package; inference in `MentalistEmotionAnalyzer`; ~35K training images at 48x48 resolution |
| **Apple Vision** | Face rectangle detection + OCR text recognition | iOS `VNDetectFaceRectanglesRequest` (pre-Mentalist crop) + `VNRecognizeTextRequest` (book scanning) |
| **AVFoundation** | Camera capture for mood map + barcode scanning | iOS `AVCaptureSession` on serial `DispatchQueue` (AVFoundation API requirement) |
| **CoreLocation** | Device coordinates for weather challenges | iOS `CLLocationManager` with 3s `Mutex`-guarded timeout fallback |
| **FamilyControls / ManagedSettings** | Block distracting apps during reading sessions | iOS native framework |

---

*Last Updated: April 20, 2026*
*Team: Team Kiwifruit*
