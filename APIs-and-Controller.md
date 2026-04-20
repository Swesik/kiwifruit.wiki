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

`GET /recommendations?limit=8` — AI-generated personalized book suggestions. Returns ranked book list with cover URLs from OpenLibrary. Requires auth.

Source: [app.py L813-L930](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L813-L930) | [ai_recommendations.py](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/ai_recommendations.py)

---

### 6. Users and Social

| Endpoint | Method | Description |
|---|---|---|
| `/users/me` | GET | Validate stored token, return current user |
| `/users/<username>` | GET | Public profile |
| `/users/<username>` | PUT | Update own profile (fullname, email) |
| `/users/<username>/follow` | POST | Follow a user |
| `/users/<username>/follow` | DELETE | Unfollow a user |
| `/users/<username>/followers` | GET | List followers |
| `/users/<username>/following` | GET | List following |

All require auth except `GET /users/<username>`.

Source: [app.py L521-L1370](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L521-L1370)

---

### 7. Book Scanning and Search

| Endpoint | Method | Description |
|---|---|---|
| `/books/search?q=<query>` | GET | Search books by title/author/ISBN via OpenLibrary |
| `/books/description?title=<t>&author=<a>` | GET | Fetch book description from OpenLibrary Works API |
| `/books/scan` | POST | Receive barcode or OCR text payload from camera |

Source: [app.py L618-L1427](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L618-L1427)

---

### 8. Reading Sessions

| Endpoint | Method | Description |
|---|---|---|
| `/reading-sessions` | POST | Start a new session (book_title required) |
| `/reading-sessions/<id>/complete` | POST | End session (elapsed time computed server-side) |
| `/reading-sessions/<id>/pause` | POST | Pause (accumulate elapsed via julianday) |
| `/reading-sessions/<id>/resume` | POST | Resume paused session |
| `/reading-sessions/friends` | GET | Active sessions of followed users |
| `/reading-sessions/<id>/participants` | POST | Join a friend's session |
| `/reading-sessions/<id>/participants` | DELETE | Leave a session |

All require auth.

Source: [app.py L1428-L1709](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1428-L1709)

---

### 9. Session History and Completed Books

| Endpoint | Method | Description |
|---|---|---|
| `/session-history` | GET | Completed sessions (duration, pages, mood, date) |
| `/completed-books` | POST | Mark a book as finished |
| `/completed-books` | GET | List user's completed books |

Used by ChallengeViewModel to calculate progress. Requires auth.

Source: [app.py L1709-L1795](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1709-L1795)

---

### 10. User Preferences

| Endpoint | Method | Description |
|---|---|---|
| `/preferences` | GET | Return daily_goal_minutes, preferred_genres |
| `/preferences` | PUT | Update preferences |

Feeds into the recommendation engine. Requires auth.

Source: [app.py L1796-L1868](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1796-L1868)

---

### 11. Adaptive Intelligence

| Endpoint | Method | Description |
|---|---|---|
| `/mood-trends?days=14` | GET | Mood distribution + trend detection (declining/improving/stable) + AI nudge |
| `/adaptive-challenges` | GET | AI-generated personalized challenge from session history |
| `/weather-challenge` | POST | AI-generated weather-inspired challenge (takes lat/lon) |
| `/reflection-prompt` | POST | AI-generated reflection question (takes book/duration/pages/mood) |
| `/session-summary` | POST | Structured shareable summary text |

All require auth. OpenAI features return `available: false` or fall back to templates on API failure.

Source: [app.py L1870-L2491](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L1870-L2491)

---

### 12. Reflections

| Endpoint | Method | Description |
|---|---|---|
| `/reflections` | POST | Create reflection (with visibility: private/friends_only/public) |
| `/reflections` | GET | Feed: own reflections + followed users' non-private ones |
| `/reflections/<id>` | PUT | Update visibility or response text |
| `/reflections/<id>` | DELETE | Delete own reflection |

Visibility enforced server-side via follower table. Requires auth.

Source: [app.py L2493-L2697](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2493-L2697)

---

### 13. Speed Reading / Epub

| Endpoint | Method | Description |
|---|---|---|
| `/epub` | POST | Upload epub file (background parsing) |
| `/epub/<id>` | GET | Epub metadata + parsing status |
| `/epub/<id>/chapters` | GET | List chapters |
| `/epub/<id>/chapter/<num>/text` | GET | Chapter plaintext |
| `/epubs` | GET | List user's epubs |
| `/speed-reading/progress/<id>` | GET | Saved reading position |
| `/speed-reading/progress/<id>` | PUT | Update reading position |

All require auth; owner-only access.

Source: [app.py L2699-L3040](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L2699-L3040)

---

### 14. Static Files

`GET /uploads/<filename>` — Serve uploaded images. Requires auth.

Source: [app.py L498-L520](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L498-L520)

---

## iOS Client Implementation

### APIClient Protocol

The iOS app uses a protocol-based architecture. `APIClientProtocol` defines every endpoint method; `RESTAPIClient` implements them with real HTTP calls; `MockAPIClient` returns fake data for previews/tests. All ViewModels receive the client through dependency injection.

Source: [APIClient.swift](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Services/APIClient.swift)

---

## Error Handling

All Flask endpoints return JSON error bodies via global exception handlers. HTTP status codes: `200/201` success, `400` bad request, `403` not authenticated, `404` not found, `500` internal error. On the iOS side, `RESTAPIClient` checks status codes and throws `URLError(.badServerResponse)` on non-2xx responses. ViewModels catch errors and either surface them to the UI or degrade gracefully (e.g., adaptive challenge returns `available: false`).

Source: [app.py error handlers](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/server/app.py#L264-L292)

---

*Last Updated: April 20, 2026*
