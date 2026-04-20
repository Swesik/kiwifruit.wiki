# APIs and Controller

This document describes how the iOS frontend communicates with the backend engine through REST APIs, how the app interacts with platform subsystems and third-party services, and links to the source code for each integration.

All source links pin to commit [`a9b1237`](https://github.com/Swesik/kiwifruit/tree/a9b12371b561dbdce20b81d6effc526e24dbb8e3) on `main`.

## Architecture Overview

The iOS client communicates with the Flask backend exclusively through REST API calls. `APIClient.swift` ([source](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift)) defines the `APIClientProtocol` with every endpoint method. A `RESTAPIClient` implementation handles URL construction, Bearer token injection, JSON encoding/decoding (with `convertFromSnakeCase`), and error handling. A `MockAPIClient` exists for SwiftUI previews and offline testing. All ViewModels receive the API client through dependency injection, and Views never call the API directly (per AI Rules).

## Base URL

**Development**: `http://localhost:5001`

**Production**: TBD

## Authentication

All protected endpoints require a Bearer token in the `Authorization` header:

```
Authorization: Bearer <token>
```

The iOS `SessionStore` ([source](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/SessionStore.swift)) persists the token in `UserDefaults` and attaches it on every request via `RESTAPIClient.authToken`.

---

## Platform Subsystems

These are Apple-provided frameworks that the app uses directly on-device (no server round-trip).

### AVFoundation — Camera Capture and Barcode Scanning

Used in two places: the **Mood Map** camera session captures video frames for emotion detection, and the **Book Scanner** detects EAN-13 barcodes from the camera feed. `AVCaptureSession` runs on a background serial queue; delegate callbacks are hopped to `@MainActor` via `Task` for state updates.

| Usage | Source |
|---|---|
| Mood Map camera capture | [MoodMapCaptureService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift) |
| Book barcode scanning | [BookScannerService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/BookScannerService.swift) |

### Vision — Face Detection and OCR

`VNDetectFaceRectanglesRequest` locates face bounding boxes in each camera frame before passing them to the Mentalist CoreML model for emotion classification. `VNRecognizeTextRequest` performs OCR on book covers and spines, with results cleaned up by `OCRBookQueryBuilder` before querying the server.

| Usage | Source |
|---|---|
| Face rectangle detection (pre-Mentalist crop) | [MoodMapCaptureService.swift L245-L275](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MoodMapCaptureService.swift#L245-L275) |
| OCR text extraction from book covers | [OCRBookQueryBuilder.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/OCRBookQueryBuilder.swift) |

### CoreLocation — Device Coordinates for Weather Challenges

`WeatherChallengeService` requests the device's latitude/longitude to personalize weather-based reading challenges. Falls back to default coordinates (Ann Arbor, MI) on permission denial or a 3-second timeout. The coordinates are sent to the server's `/weather-challenge` endpoint.

| Usage | Source |
|---|---|
| Location request with timeout | [WeatherChallengeService.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/WeatherChallengeService.swift) |

### FamilyControls / ManagedSettings — App Blocking

During active reading sessions, the Focus Controller uses iOS FamilyControls to block distracting apps, enforcing focus time.

---

## Third-Party Services and SDKs

### OpenAI API (gpt-4o-mini)

Used server-side for generating personalized AI content. The API key is loaded from `server/.env` via `python-dotenv`. All OpenAI calls have an 8-second timeout; failures degrade gracefully (the endpoint either falls back to a template or returns `available: false`).

| Feature | Server endpoint | How results are used |
|---|---|---|
| Adaptive challenge narrative | `GET /adaptive-challenges` → [`_openai_adaptive_narrative`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2093-L2159) | Returns title + description + reason; iOS renders as "Recommended for you" card |
| Weather challenge copy | `POST /weather-challenge` → [`_openai_weather_challenge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2235-L2300) | Returns full challenge object; iOS renders alongside adaptive card |
| Mood trend nudge | `GET /mood-trends` → [`_openai_mood_trend_nudge`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2161-L2215) | Returns a one-sentence suggestion; iOS shows as banner on Focus tab |
| Reflection prompt | `POST /reflection-prompt` → [`_openai_reflection_prompt`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2376-L2411) | Returns a question string; iOS displays in reflection entry UI |
| Book recommendations | `GET /recommendations` → [`ai_recommendations.py`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py) | Returns ranked book list; iOS renders on Discover tab |

### Mentalist (CoreML, FER2013)

A Swift Package providing a pre-trained CoreML model for facial emotion classification. Runs entirely on-device. The app wraps it in `MentalistEmotionAnalyzer` which takes a `CVPixelBuffer`, converts it to `CGImage`, feeds it to `Mentalist.analyze(cgImage:)`, and maps the 7-class output to 3 `QuickMood` types with per-emotion confidence normalization.

| Usage | Source |
|---|---|
| Emotion analysis wrapper | [MentalistEmotionAnalyzer.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/MentalistEmotionAnalyzer.swift) |

### open-meteo.com

Public weather API (no key required). The server fetches current conditions (WMO weather code + temperature) for a given lat/lon and passes them to OpenAI for weather challenge generation.

| Usage | Source |
|---|---|
| Server-side weather fetch | [app.py L2302-L2348](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2302-L2348) |

### OpenLibrary

Used for book search (title/author/ISBN lookup), cover art URL resolution, and book description fetching. All calls are server-side HTTP requests to `openlibrary.org`.

| Usage | Source |
|---|---|
| Book search | [app.py L618-L703](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L618-L703) |
| Book description fetch | [app.py L704-L812](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L704-L812) |

---

## API Endpoints

### 1. Authentication

#### Create Session (Login)
```
POST /sessions
```

**Request Body:**
```json
{
  "username": "alice",
  "password": "password123"
}
```

**Response:**
```json
{
  "token": "abc123-token",
  "userId": "user-uuid",
  "user": {
    "id": "user-uuid",
    "username": "alice",
    "displayName": "Alice Smith",
    "avatarURL": "http://localhost:5001/uploads/avatar.jpg"
  }
}
```

#### Create Account (Sign Up)
```
POST /users
```

**Request Body:**
```json
{
  "username": "alice",
  "password": "password123",
  "fullname": "Alice Smith"
}
```

**Response:**
```json
{
  "id": "user-uuid",
  "username": "alice",
  "displayName": "Alice Smith",
  "avatarURL": null
}
```

---

### 2. Posts

#### Get Posts (Paginated Feed)
```
GET /posts?page={page}&pageSize={pageSize}
```

**Query Parameters:**
- `page`: Page number (starting from 1)
- `pageSize`: Number of posts per page (default: 20)

**Response:**
```json
[
  {
    "id": "post-uuid",
    "author": {
      "id": "user-uuid",
      "username": "alice",
      "displayName": "Alice Smith",
      "avatarURL": "http://localhost:5001/uploads/avatar.jpg"
    },
    "imageURL": "http://localhost:5001/uploads/post123.jpg",
    "caption": "Just finished reading 1984!",
    "likes": 42,
    "createdAt": "2026-02-11T12:34:56Z",
    "commentCount": 5
  }
]
```

#### Create Post
```
POST /posts
```

**Content-Type**: `multipart/form-data`

**Form Fields:**
- `file`: Image file (JPG/PNG)
- `caption`: Optional text caption
- `authorId`: User ID (optional, can be inferred from token)

**Response:** Same as single Post object above

**Requires Authentication**: Yes

---

### 3. Likes

#### Like a Post
```
POST /posts/{postId}/like
```

**Response:**
```json
{
  "likes": 43
}
```

**Requires Authentication**: Yes

#### Unlike a Post
```
DELETE /posts/{postId}/like
```

**Response:**
```json
{
  "likes": 42
}
```

**Requires Authentication**: Yes

---

### 4. Comments

#### Get Comments for a Post
```
GET /posts/{postId}/comments
```

**Response:**
```json
[
  {
    "id": "comment-uuid",
    "postId": "post-uuid",
    "author": {
      "id": "user-uuid",
      "username": "bob",
      "displayName": "Bob Jones",
      "avatarURL": null
    },
    "text": "Great book!",
    "createdAt": "2026-02-11T13:00:00Z"
  }
]
```

#### Create Comment
```
POST /comments
```

**Content-Type**: `application/x-www-form-urlencoded`

**Form Fields:**
- `operation`: "create"
- `postid`: Post ID
- `text`: Comment text

**Requires Authentication**: Yes

#### Delete Comment
```
POST /comments
```

**Content-Type**: `application/x-www-form-urlencoded`

**Form Fields:**
- `operation`: "delete"
- `commentid`: Comment ID

**Requires Authentication**: Yes

---

### 5. Recommendations

#### Get Personalized Book Recommendations
```
GET /recommendations?limit=8
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L813-L930)] | [[AI engine](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py)]

The recommendation endpoint computes behavioral signals from the user's `session_history` (reading pace, genre distribution, completion rate) and feeds them alongside saved preferences into OpenAI (gpt-4o-mini) to generate contextually relevant suggestions. Cover art URLs are fetched from OpenLibrary for each result.

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| limit | Query | int | Number of books to return (default 8, max 20) |

**Response:**
```json
[
  {
    "book_id": 3,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "cover_url": "https://covers.openlibrary.org/b/isbn/9780743273565-M.jpg"
  }
]
```

| Code | Description |
|------|-------------|
| 200 | Recommendations returned |
| 403 | Not authenticated |

**Requires Authentication**: Yes

---

### 6. Users and Social

#### Get Current User
```
GET /users/me
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L521-L550)]

Validates the stored session token on app startup and returns the authenticated user object.

**Response:**
```json
{
  "id": "alice",
  "username": "alice",
  "displayName": "Alice Anderson",
  "avatarURL": "http://localhost:5001/uploads/default.jpg"
}
```

| Code | Description |
|------|-------------|
| 200 | Token valid, user returned |
| 403 | Token missing or invalid |

#### Get User Profile
```
GET /users/{username}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1168-L1193)]

**Response:** Same user object as above. No authentication required.

#### Update User Profile
```
PUT /users/{username}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1323-L1369)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| fullname | JSON | string | New display name (optional) |
| email | JSON | string | New email address (optional) |

**Requires Authentication**: Yes (owner only)

#### Follow / Unfollow
```
POST /users/{username}/follow
DELETE /users/{username}/follow
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1194-L1236)]

**Response:** `{"status": "ok"}`

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Attempting to follow yourself |
| 403 | Not authenticated |
| 404 | Target user not found |

#### Get Followers / Following
```
GET /users/{username}/followers
GET /users/{username}/following
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1237-L1280)]

**Response:** JSON list of user objects, ordered by most-recently-followed first.

---

### 7. Book Scanning and Search

#### Search Books
```
GET /books/search?q={query}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L618-L703)]

Queries OpenLibrary by title/author/ISBN and returns structured results.

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| q | Query | string | Search query (title, author, or ISBN) |

**Response:**
```json
[
  {
    "id": "OL12345W",
    "title": "Dune",
    "authors": ["Frank Herbert"],
    "isbn13": "9780441013593",
    "coverUrl": "https://covers.openlibrary.org/b/isbn/9780441013593-M.jpg"
  }
]
```

#### Get Book Description
```
GET /books/description?title={title}&author={author}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L704-L812)]

Fetches book description from OpenLibrary's Works API with server-side caching. Two-step process: search by title+author to get Work ID, then fetch Work JSON for the description.

#### Submit Book Scan
```
POST /books/scan
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1370-L1427)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| barcode | JSON | string | Detected EAN-13 barcode (optional) |
| ocrText | JSON | string | OCR-extracted text (optional) |

At least one of `barcode` or `ocrText` must be present.

---

### 8. Reading Sessions

#### Start Session
```
POST /reading-sessions
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1428-L1465)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| book_title | JSON | string | Title of the book being read (required) |

**Response:**
```json
{
  "id": "session-uuid",
  "host": { "id": "alice", "username": "alice", "displayName": "Alice Anderson", "avatarURL": "..." },
  "book_title": "Dune",
  "started_at": "2026-04-14T18:30:00+00:00",
  "status": "active",
  "participants": []
}
```

| Code | Description |
|------|-------------|
| 201 | Session created |
| 400 | Missing book_title |
| 403 | Not authenticated |

#### Complete Session
```
POST /reading-sessions/{session_id}/complete
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1466-L1525)]

Elapsed time is calculated server-side using `julianday` arithmetic. On completion, a row is written to `session_history` with duration, pages, and mood.

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| status | JSON | string | Must be "completed" |
| pages_read | JSON | int | Pages read this session (optional) |
| mood | JSON | string | Post-session mood: focused/inspired/tired (optional) |

**Response:** `{"status": "ok"}`

#### Pause / Resume Session
```
POST /reading-sessions/{session_id}/pause
POST /reading-sessions/{session_id}/resume
```
**Implementation**: [[Pause](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1526-L1563)] | [[Resume](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1565-L1598)]

Pause accumulates elapsed time via `julianday` difference. Resume sets `resumed_at` for the next interval. Host only.

#### Get Friends' Active Sessions
```
GET /reading-sessions/friends
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1600-L1640)]

**Response:**
```json
[
  {
    "session": { "id": "...", "host": {...}, "book_title": "Dune", "started_at": "...", "status": "active", "participants": [] },
    "host_elapsed_seconds": 1234
  }
]
```

#### Join / Leave Session
```
POST /reading-sessions/{session_id}/participants
DELETE /reading-sessions/{session_id}/participants
```
**Implementation**: [[Join](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1641-L1675)] | [[Leave](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1676-L1708)]

---

### 9. Session History and Completed Books

#### Get Session History
```
GET /session-history
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1709-L1740)]

Used by ChallengeViewModel to calculate challenge progress (minutes read, pages read).

**Response:**
```json
[
  {
    "id": "entry-uuid",
    "book_title": "Dune",
    "duration_seconds": 2700,
    "pages_read": 32,
    "mood": "focused",
    "ended_at": "2026-04-14T19:15:00+00:00"
  }
]
```

#### Mark Book Completed / List Completed Books
```
POST /completed-books
GET /completed-books
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1741-L1795)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| book_title | JSON | string | Title of the completed book (POST only) |

**Response (GET):**
```json
[{ "id": "uuid", "book_title": "Dune", "completed_at": "2026-04-14T20:00:00+00:00" }]
```

---

### 10. User Preferences

#### Get / Update Preferences
```
GET /preferences
PUT /preferences
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1796-L1868)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| daily_goal_minutes | JSON | int | Daily reading goal in minutes |
| preferred_genres | JSON | list | List of preferred genre strings |

**Response:**
```json
{ "daily_goal_minutes": 30, "preferred_genres": ["fiction", "sci-fi"] }
```

---

### 11. Adaptive Intelligence

#### Get Mood Trends
```
GET /mood-trends?days=14
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1870-L1977)]

Analyzes session history and classifies the user's trajectory as `declining`, `improving`, or `stable`. When declining, OpenAI generates a one-sentence nudge grounded in at least one real number from the stats.

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| days | Query | int | Look-back window (default 14, max 90) |

**Response:**
```json
{
  "days": 14,
  "total_sessions": 8,
  "mood_distribution": { "focused": { "count": 3, "percent": 43 }, "tired": { "count": 2, "percent": 29 }, "inspired": { "count": 2, "percent": 29 } },
  "avg_duration_minutes": 36.4,
  "avg_pages": 26.4,
  "duration_trend_pct": -29.9,
  "trend": "declining",
  "suggestion": "Your sessions have dipped to about 36 minutes on average — it's okay to take a lighter pace."
}
```

#### Get Adaptive Challenge
```
GET /adaptive-challenges
```
**Implementation**: [[Endpoint](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1979-L2091)] | [[OpenAI narrative](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2093-L2159)]

Returns `available: false` when no session history exists or when OpenAI fails.

**Response:**
```json
{
  "available": true,
  "challenge": {
    "title": "Stay consistent: 13 min/day",
    "description": "Read for just 13 minutes a day to meet your goal of 91 minutes this week, building on your average of 17.1 minutes per session.",
    "goalUnit": "minutes/week",
    "goalCount": 91,
    "rewardXP": 25,
    "reason": "This goal is set to help you regain consistency after a noticeable drop in session duration by 89% recently.",
    "adaptive": true
  }
}
```

#### Generate Weather Challenge
```
POST /weather-challenge
```
**Implementation**: [[Endpoint](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2302-L2348)] | [[OpenAI generation](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2235-L2300)]

Takes the device's lat/lon, fetches current weather from open-meteo.com, and asks OpenAI to compose a weather-inspired challenge.

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| latitude | JSON | float | Device latitude |
| longitude | JSON | float | Device longitude |

**Response:**
```json
{
  "available": true,
  "challenge": {
    "title": "Under the Sunny Sky",
    "description": "Dive into a book that celebrates the warmth and clarity of a perfect summer day.",
    "reason": "The bright sun invites you to enjoy stories that mirror the joy of clear skies.",
    "goalUnit": "pages/month",
    "goalCount": 150,
    "rewardXP": 30,
    "weather": true,
    "conditionLabel": "clear sky, 26°C"
  }
}
```

#### Generate Reflection Prompt
```
POST /reflection-prompt
```
**Implementation**: [[Endpoint](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2413-L2444)] | [[OpenAI + fallback](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2350-L2411)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| book_title | JSON | string | Title of the book just read |
| duration_minutes | JSON | int | Session length in minutes |
| pages_read | JSON | int | Pages read (optional) |
| mood | JSON | string | focused / inspired / tired (optional) |

**Response:**
```json
{
  "prompt": "What themes or characters you encountered in those 32 pages resonated with your feelings of focus today?",
  "mood": "focused",
  "source": "openai"
}
```

The `source` field indicates whether the prompt came from OpenAI or the template fallback.

#### Generate Session Summary
```
POST /session-summary
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2446-L2491)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| book_title | JSON | string | Title of the book |
| duration_minutes | JSON | int | Session length in minutes |
| pages_read | JSON | int | Pages read (optional) |
| mood | JSON | string | Post-session mood (optional) |

**Response:**
```json
{
  "summary": "Just read The Great Gatsby for 30 minutes\n25 pages\nFeeling inspired\nSession #12 and counting",
  "total_sessions": 12
}
```

---

### 12. Reflections

#### Create Reflection
```
POST /reflections
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2493-L2572)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| book_title | JSON | string | Title of the book (required) |
| title | JSON | string | Reflection title (optional; auto-generated if omitted) |
| prompt | JSON | string | The reflection prompt shown to the user (required) |
| response | JSON | string | The user's written reflection (required, max 2000 chars) |
| mood | JSON | string | Post-session mood (optional) |
| duration_minutes | JSON | int | Session duration (optional) |
| visibility | JSON | string | private / friends_only / public (default: private) |

**Response (201):**
```json
{
  "id": "reflection-uuid",
  "username": "alice",
  "book_title": "Dune",
  "title": "Prescient sight and free will",
  "prompt": "What stood out?",
  "response": "The idea that seeing the future might itself trap you stuck with me.",
  "mood": "focused",
  "duration_minutes": 45,
  "visibility": "private"
}
```

| Code | Description |
|------|-------------|
| 201 | Created |
| 400 | Missing required fields or invalid visibility |
| 403 | Not authenticated |

#### Get Reflections Feed
```
GET /reflections
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2574-L2629)]

Returns the user's own reflections (all visibilities) plus followed users' `friends_only` and `public` reflections. Non-followers see nothing.

**Response:** JSON list of reflection objects (same shape as POST response, plus `created_at` ISO8601 string).

#### Update Reflection
```
PUT /reflections/{reflection_id}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2631-L2672)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| visibility | JSON | string | New visibility (optional) |
| response | JSON | string | Updated response text (optional) |

Owner only. Returns `{"status": "ok"}`.

#### Delete Reflection
```
DELETE /reflections/{reflection_id}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2674-L2697)]

Owner only.

---

### 13. Speed Reading / Epub

#### Upload Epub
```
POST /epub
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2699-L2770)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| file | Multipart Form | .epub | Epub file to upload |

The server extracts Dublin Core metadata (title, author) via `ebooklib`, creates a record with LOADING status, and spawns a background thread to parse chapters into plaintext via BeautifulSoup.

**Response (201):**
```json
{
  "id": "epub-uuid",
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "status": "LOADING",
  "originalFilename": "gatsby.epub",
  "createdAt": "2026-04-14T18:00:00+00:00"
}
```

#### Get Epub Detail / Chapters / Chapter Text
```
GET /epub/{epub_id}
GET /epub/{epub_id}/chapters
GET /epub/{epub_id}/chapter/{chapter_num}/text
GET /epubs
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2772-L2960)]

Owner-only access. Returns 409 if epub is still LOADING or FAILED.

#### Get / Update Reading Position
```
GET /speed-reading/progress/{epub_id}
PUT /speed-reading/progress/{epub_id}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2959-L3040)]

| Key | Container | Type | Description |
|-----|-----------|------|-------------|
| chapterNumber | JSON | int | Current chapter (PUT) |
| wordIndex | JSON | int | Word position within chapter (PUT) |

**Response (GET):**
```json
{ "chapterNumber": 3, "wordIndex": 142 }
```

---

### 14. Static Files

#### Serve Uploaded File
```
GET /uploads/{filename}
```
**Implementation**: [[Link to source code](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L498-L520)]

Serves user-uploaded images and post attachments from the server's `uploads/` directory. Requires authentication.

---

## iOS Client Implementation

The iOS app uses a protocol-based architecture for API communication. [`APIClientProtocol`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift) defines every endpoint method; [`RESTAPIClient`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift) implements them with real HTTP calls using `URLSession`, JSON encoding/decoding with `.convertFromSnakeCase`, and Bearer token injection. [`MockAPIClient`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift) returns fake data for SwiftUI previews and offline testing. All ViewModels receive the API client through initializer injection so Views never call the API directly.

---

## Error Handling

All Flask endpoints return JSON error bodies via [global exception handlers](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L264-L292).

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Resource created |
| 400 | Bad request (missing/invalid parameters) |
| 403 | Not authenticated or not authorized |
| 404 | Resource not found |
| 409 | Conflict (epub still parsing, username taken) |
| 500 | Internal server error |

On the iOS side, `RESTAPIClient` checks HTTP status codes and throws `URLError(.badServerResponse)` on non-2xx responses. ViewModels catch errors and either surface them to the UI or degrade gracefully (e.g., adaptive challenge returns `available: false`, reflection prompt falls back to template).

---

*Last Updated: April 20, 2026*
