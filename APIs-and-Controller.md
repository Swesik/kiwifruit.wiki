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

### 5. Recommendations (skeleton)

#### Get personalized recommendations

```
GET /recommendations?limit=8
```

**Query parameters**

- `limit` (optional): number of books to return; default **8**, maximum **20**.

**Requires authentication**: Yes (`Authorization: Bearer <token>`).

**403**: Missing or invalid token.

**200**: JSON array of book objects (snake_case keys; iOS decodes with `keyDecodingStrategy: .convertFromSnakeCase`):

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

**Behavior (skeleton):** Candidates come from the server `catalog_books` table. Titles the user has already completed (in `session_history`) are excluded. Remaining books are ranked with a simple genre boost derived from past sessions.

---

## iOS Client Implementation

### APIClient Protocol

The iOS app uses a protocol-based architecture for API communication:

```swift
protocol APIClientProtocol {
    func fetchPosts(page: Int, pageSize: Int) async throws -> [Post]
    func createPost(authorId: String, imageData: Data?, caption: String?) async throws -> Post
    func createSession(username: String, password: String) async throws -> (token: String, user: User)
    func likePost(_ postId: String) async throws -> Int
    func unlikePost(_ postId: String) async throws -> Int
    func fetchComments(postId: String) async throws -> [Comment]
    func createComment(postId: String, text: String) async throws -> Void
    func deleteComment(commentId: String) async throws -> Void
}
```

### Two Implementations

1. **MockAPIClient**: Returns fake data for testing and UI development
2. **RESTAPIClient**: Makes real HTTP requests to Flask backend

### Switching Between Mock and Real API

In `APIClient.swift`:

```swift
// Use Mock (no backend needed)
static var shared: APIClientProtocol = MockAPIClient()

// Use Real Backend
static var shared: APIClientProtocol = RESTAPIClient(
    baseURL: URL(string: "http://localhost:5001")!
)
```

---

## Data Flow Example

### Creating a Post

```
User selects photo and taps "Post"
    ↓
CreatePostView
    ↓ postsStore.createPost(imageData, caption)
PostsStore
    ↓ apiClient.createPost(authorId, imageData, caption)
RESTAPIClient
    ↓ HTTP POST /posts (multipart/form-data)
Flask Backend
    ↓ Save image, insert into database
    ↓ Return Post JSON
RESTAPIClient
    ↓ Decode JSON → Post struct
PostsStore
    ↓ Add post to feed array
    ↓ Publish update
FeedView
    ↓ Auto re-render
User sees new post at top of feed
```

---

## Error Handling

### HTTP Status Codes

- `200 OK`: Successful request
- `201 Created`: Resource created successfully
- `400 Bad Request`: Invalid request parameters
- `401 Unauthorized`: Missing or invalid authentication token
- `404 Not Found`: Resource not found
- `500 Internal Server Error`: Server error

### iOS Error Handling

The iOS app handles errors at multiple levels:

1. **Network Level**: `URLSession` throws `URLError`
2. **API Level**: Custom error types for specific API failures
3. **UI Level**: Display user-friendly error messages

---

## Future API Enhancements

Planned additions:

1. **User Profiles**: `GET /users/{username}`
2. **Follow System**: `POST /users/{username}/follow`, `GET /users/{username}/followers`
3. **Search**: `GET /posts/search?q={query}`
4. **Notifications**: `GET /notifications`
5. **Challenges**: `GET /challenges`, `POST /challenges/{id}/join`

---

*Last Updated: April 20, 2026*
