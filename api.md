# API Reference

### app.adaptive_challenges()

Return a single adaptive challenge based on the user’s mood trends and
engagement signals. Returns `available=false` only when the user has no
session history at all (nothing to base a recommendation on).

**GET** `/adaptive-challenges`

* **Returns:**
  JSON with `available` bool and optional `challenge` object.
* **Status 200:**
  Response returned.
* **Status 403:**
  Not authenticated.

### app.add_completed_book()

Mark a book as fully completed by the authenticated user.

**POST** `/completed-books`

* **Json string book_title:**
  Title of the completed book (required).
* **Returns:**
  JSON object with the new record id and book_title.
* **Status 201:**
  Book recorded.
* **Status 400:**
  Missing or empty book_title.
* **Status 403:**
  Not authenticated.

### app.capture_book_scan()

Receive a camera-derived book scan payload for later processing.

**POST** `/books/scan`

Accepts JSON containing either:
- `barcode`: detected EAN-13 string
- `ocrText`: OCR-extracted candidate title/author text

At least one payload field must be present.

* **Json string barcode:**
  Detected EAN-13 barcode value (optional).
* **Json string ocrText:**
  OCR candidate text payload (optional).
* **Returns:**
  JSON echoing the accepted payload.
* **Status 200:**
  Payload accepted.
* **Status 400:**
  Missing both barcode and OCR text.

### app.close_connection(exception)

Close the database connection at the end of the app context.

Registered with Flask’s teardown mechanism so it runs automatically
after each request or when the app context is popped.

* **Parameters:**
  **exception** – Any exception that triggered the teardown, or `None`.

### app.comments_handler()

Create or delete a comment.

**POST** `/comments`

Dispatches on the `operation` form field:

- `create`: Adds a new comment. Requires `text` and `postid` form fields.
- `delete`: Removes a comment. Requires `commentid` form field.
  Only the comment owner may delete it.

Requires authentication for all operations.

* **Returns:**
  JSON `{"status": "ok"}` on success.
* **Status 200:**
  Operation completed.
* **Status 400:**
  Missing required fields or unknown operation.
* **Status 403:**
  Not authenticated, or attempting to delete another user’s comment.

### app.complete_reading_session(session_id)

End a reading session (host only). Elapsed time is calculated server-side.

**POST** `/reading-sessions/<session_id>/complete`

* **Json string status:**
  Must be `"completed"`.
* **Json int pages_read:**
  Pages read this session (optional).
* **Json string mood:**
  Post-session mood (optional). One of `focused`, `inspired`, `tired`.
* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Session completed.
* **Status 403:**
  Not authenticated or not the session host.
* **Status 404:**
  Session not found.

### app.create_reading_session()

Start a new reading session.

**POST** `/reading-sessions`

* **Json string book_title:**
  Title of the book being read (required).
* **Returns:**
  JSON `ReadingSession` object.
* **Status 201:**
  Session created.
* **Status 400:**
  Missing `book_title`.
* **Status 403:**
  Not authenticated.

### app.create_reflection()

Save a reflection after a reading session.

**POST** `/reflections`

* **Json string book_title:**
  Title of the book.
* **Json string title:**
  Optional reflection title; if omitted the server generates one.
* **Json string prompt:**
  The reflection prompt shown to the user.
* **Json string response:**
  The user’s written reflection.
* **Json string mood:**
  Post-session mood (optional).
* **Json int duration_minutes:**
  Session duration in minutes (optional).
* **Json string visibility:**
  One of `private`, `friends_only`, `public` (default `private`).
* **Returns:**
  JSON with the created reflection.
* **Status 201:**
  Reflection created.
* **Status 400:**
  Missing required fields.
* **Status 403:**
  Not authenticated.

### app.create_session()

Create a new session (login).

**POST** `/sessions`

Accepts a JSON body with `username` and `password`. Verifies the
password against the stored salted SHA-512 hash, generates a session
token, and returns it along with the authenticated user object.
Also sets an `httponly` session cookie for browser clients.

* **Json string username:**
  Account username.
* **Json string password:**
  Account password (plaintext, hashed server-side).
* **Returns:**
  JSON with `token` (str) and `user` object.
* **Status 200:**
  Login successful.
* **Status 400:**
  Missing `username` or `password`.
* **Status 403:**
  Invalid credentials.

### app.create_user()

Create a new user account.

**POST** `/users`

Stores a salted SHA-512 password hash. Returns 409 if the username is
already taken.

* **Json string username:**
  Desired username (required).
* **Json string password:**
  Account password in plaintext (required, hashed server-side).
* **Json string fullname:**
  Display name (optional, defaults to username).
* **Json string email:**
  Email address (optional, defaults to `<username>@example.com`).
* **Returns:**
  JSON user object with `id`, `username`, `displayName`,
  and `avatarURL`.
* **Status 201:**
  User created successfully.
* **Status 400:**
  Missing `username` or `password`.
* **Status 409:**
  Username already exists.

### app.delete_reflection(reflection_id)

Delete a reflection.

**DELETE** `/reflections/<reflection_id>`

* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Deleted.
* **Status 403:**
  Not authenticated or not the owner.
* **Status 404:**
  Reflection not found.

### app.epub_chapter_text(epub_id, chapter_num)

Return the plaintext content of a single chapter.

**GET** `/epub/<epub_id>/chapter/<chapter_num>/text`

Requires authentication. Only the owner may access. The epub must be
in PARSED status.

* **Parameters:**
  * **epub_id** – ID of the epub.
  * **chapter_num** – 1-based chapter number.
* **Returns:**
  JSON with `text` field containing the chapter plaintext.
* **Status 200:**
  Text returned.
* **Status 403:**
  Not authenticated or not the owner.
* **Status 404:**
  Epub or chapter not found.
* **Status 409:**
  Epub is still LOADING or FAILED.

### app.epub_chapters(epub_id)

Retrieve all chapters for an epub.

**GET** `/epub/<epub_id>/chapters`

Requires authentication. Only the owner may access. Returns 409 if the
epub is still being parsed or parsing failed.

* **Parameters:**
  **epub_id** – ID of the epub.
* **Returns:**
  JSON list of chapter objects ordered by chapter number.
* **Status 200:**
  Chapters returned.
* **Status 403:**
  Not authenticated or not the owner.
* **Status 404:**
  Epub not found.
* **Status 409:**
  Epub is still LOADING or FAILED.

### app.epub_detail(epub_id)

Retrieve epub metadata and parsing status.

**GET** `/epub/<epub_id>`

Requires authentication. Only the owner may access their epub.

* **Parameters:**
  **epub_id** – ID of the epub.
* **Returns:**
  JSON epub object including status and chapter count.
* **Status 200:**
  Epub returned.
* **Status 403:**
  Not authenticated or not the owner.
* **Status 404:**
  Epub not found.

### app.epub_list()

List all epubs belonging to the authenticated user.

**GET** `epubs`

* **Returns:**
  JSON list of epub metadata objects (no chapter data).
* **Status 200:**
  List returned.
* **Status 403:**
  Not authenticated.

### app.epub_upload()

Upload an epub file for background parsing.

**POST** `/epub`

Accepts a multipart form with a `file` field containing an `.epub` file.
Saves the file, creates an epub record with LOADING status, and starts
a background thread to parse chapters.

* **Returns:**
  JSON epub object with `id`, `title`, `author`, `status`,
  `originalFilename`, and `createdAt`.
* **Status 201:**
  Epub accepted and parsing started.
* **Status 400:**
  Missing file, empty filename, or not an .epub file.
* **Status 403:**
  Not authenticated.

### app.follow_user(username)

Follow or unfollow a user.

**POST** `/users/<username>/follow` — Follow the specified user.
Silently succeeds if the relationship already exists.

**DELETE** `/users/<username>/follow` — Unfollow the specified user.

Requires authentication. A user cannot follow themselves.

* **Parameters:**
  **username** (*str*) – The username of the user to follow or unfollow.
* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Operation completed.
* **Status 400:**
  Attempting to follow yourself.
* **Status 403:**
  Not authenticated.
* **Status 404:**
  Target user not found.

### app.generate_reflection_prompt()

Generate a mood-aware reflection prompt for the user’s recent session.

**POST** `/reflection-prompt`

* **Json string book_title:**
  Title of the book just read.
* **Json int duration_minutes:**
  Session length in minutes.
* **Json int pages_read:**
  Pages read this session (optional).
* **Json string mood:**
  Post-session mood (focused/inspired/tired).
* **Returns:**
  JSON with `prompt` string and `source` (“openai” or “template”).
* **Status 200:**
  Prompt generated.
* **Status 403:**
  Not authenticated.

### app.generate_session_summary()

Generate a shareable session summary for the user’s reading session.

**POST** `/session-summary`

* **Json string book_title:**
  Title of the book.
* **Json int duration_minutes:**
  Session length in minutes.
* **Json int pages_read:**
  Pages read (optional).
* **Json string mood:**
  Post-session mood (optional).
* **Returns:**
  JSON with `summary` string.
* **Status 200:**
  Summary generated.
* **Status 403:**
  Not authenticated.

### app.get_book_description()

Fetch book description from cache or OpenLibrary (two-step process).

**GET** /books/description?title=<title>&author=<author>

Returns description, title, and author from cache or OpenLibrary search.
Two-step process:
1. Search by title + author to get Work ID
2. Fetch Work JSON to get description

### app.get_completed_books()

Return books the authenticated user has marked as completed.

**GET** `/completed-books`

* **Returns:**
  JSON list ordered by most recent completion first.
* **Status 200:**
  List returned (may be empty).
* **Status 403:**
  Not authenticated.

### app.get_current_session()

Return the authenticated user for the current token.

**GET** `/users/me`

Used by the iOS client to validate a stored session token on startup.
Unlike `GET /users/<username>`, this endpoint requires a valid token
and will return 403 if the token is missing or not in the sessions table.

* **Returns:**
  JSON user object.
* **Status 200:**
  Token is valid; user returned.
* **Status 403:**
  Token missing or invalid.

### app.get_db()

Return the SQLite database connection for the current app context.

Creates a new connection if one does not already exist, storing it on
Flask’s `g` object so it is reused within the same request.
Rows are returned as `sqlite3.Row` objects for dict-style access.

* **Returns:**
  Active SQLite database connection.
* **Return type:**
  sqlite3.Connection

### app.get_followers(username)

Retrieve the list of users following the specified user.

**GET** `/users/<username>/followers`

* **Parameters:**
  **username** (*str*) – The username whose followers to retrieve.
* **Returns:**
  JSON list of user objects, ordered by most-recently-followed first.
* **Status 200:**
  Followers returned.
* **Status 404:**
  User not found.

### app.get_following(username)

Retrieve the list of users that the specified user is following.

**GET** `/users/<username>/following`

* **Parameters:**
  **username** (*str*) – The username whose following list to retrieve.
* **Returns:**
  JSON list of user objects, ordered by most-recently-followed first.
* **Status 200:**
  Following list returned.
* **Status 404:**
  User not found.

### app.get_friend_reading_sessions()

Return active reading sessions of users the current user follows.

**GET** `/reading-sessions/friends`

* **Returns:**
  JSON list of `ActiveFriendSession` objects, each containing a
  `session` (ReadingSession) and `host_elapsed_seconds` (int).
* **Status 200:**
  List returned (may be empty).
* **Status 403:**
  Not authenticated.

### app.get_preferences()

Return the authenticated user’s reading preferences.

**GET** `/preferences`

* **Returns:**
  JSON object with `default_session_length_minutes` and `daily_goal_minutes`.
* **Status 200:**
  Preferences returned (defaults used if not yet set).
* **Status 403:**
  Not authenticated.

### app.get_recommendations()

Return personalized book recommendations for the authenticated user.

**GET** `/recommendations`

Query params: `limit` (default 8, max 20).

Uses AI to generate personalized book recommendations based on user’s 
reading history and preferences. Fetches cover URLs from OpenLibrary.

### app.get_reflections_feed()

Return reflections visible to the authenticated user: own reflections
plus friends’ reflections with `friends_only` or `public` visibility.

**GET** `/reflections`

* **Returns:**
  JSON list of reflection objects, most recent first.
* **Status 200:**
  List returned.
* **Status 403:**
  Not authenticated.

### app.get_session_history()

Return completed reading sessions for the authenticated user.

**GET** `/session-history`

Used by the iOS client to calculate challenge progress (minutes read,
books completed, pages read) over rolling time windows.

* **Returns:**
  JSON list of session history objects ordered by most recent first.
* **Status 200:**
  List returned (may be empty).
* **Status 403:**
  Not authenticated.

### app.get_speed_reading_progress(epub_id)

Return the user’s saved reading position in an epub.

**GET** `/speed-reading/progress/<epub_id>`

* **Parameters:**
  **epub_id** – ID of the epub.
* **Returns:**
  JSON with `chapterNumber` and `wordIndex`.
* **Status 200:**
  Progress returned (defaults to chapter 1, word 0 if none saved).
* **Status 403:**
  Not authenticated or not the epub owner.
* **Status 404:**
  Epub not found.

### app.get_user(username)

Retrieve a user’s public profile.

**GET** `/users/<username>`

* **Parameters:**
  **username** (*str*) – The username to look up.
* **Returns:**
  JSON user object with `id`, `username`, `displayName`,
  and `avatarURL`.
* **Status 200:**
  User found and returned.
* **Status 404:**
  User not found.

### app.get_username_from_token(req)

Resolve the authenticated username from a request’s session token.

Checks the `Authorization: Bearer <token>` header first, then falls back
to the `session` cookie. Looks the token up in the `sessions` table.

* **Parameters:**
  **req** (*flask.Request*) – The current Flask request object.
* **Returns:**
  The username associated with the token, or `None` if the token
  is missing or invalid.
* **Return type:**
  str or None

### app.handle_exception(e)

Return a JSON 500 response for any unhandled exception.

Logs the full traceback and returns a generic error message to the client
so internal details are not exposed.

* **Parameters:**
  **e** – The unhandled exception.
* **Returns:**
  JSON `{"error": "internal_server_error", "message": ...}` with status 500.

### app.handle_http_exception(e: HTTPException)

Return a JSON error body for all HTTP exceptions.

Converts Werkzeug `HTTPException` errors
(e.g. 400, 403, 404) into a consistent JSON response instead of HTML.

* **Parameters:**
  **e** – The HTTP exception raised.
* **Returns:**
  JSON `{"message": ..., "status_code": ...}` with the matching status code.

### app.init_db()

Initialize the database by executing `schema.sql`.

Reads `schema.sql` from the same directory as this file and runs it
against the database inside an app context. Intended to be called once
on first run when no database file exists yet.

### app.join_reading_session(session_id)

Join a friend’s active reading session.

**POST** `/reading-sessions/<session_id>/participants`

* **Returns:**
  JSON `ReadingSession` with updated participants list.
* **Status 200:**
  Joined successfully.
* **Status 403:**
  Not authenticated.
* **Status 404:**
  Session not found or not active/paused.

### app.leave_reading_session(session_id)

Leave a reading session the current user previously joined.

**DELETE** `/reading-sessions/<session_id>/participants`

Does not end the host’s session.

* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Left successfully.
* **Status 403:**
  Not authenticated.

### app.mood_trends()

Aggregated mood trends and engagement signals for the authenticated user.

**GET** `/mood-trends`

* **Query int days:**
  Look-back window in days (default 14, max 90).
* **Returns:**
  JSON with mood distribution, engagement metrics, and recommendations.
* **Status 200:**
  Trends returned.
* **Status 403:**
  Not authenticated.

### app.pause_reading_session(session_id)

Pause an active reading session (host only).

Accumulates elapsed time server-side using `julianday` and sets
the session status to `'paused'`.

**POST** `/reading-sessions/<session_id>/pause`

* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Session paused.
* **Status 403:**
  Not authenticated or not the session host.
* **Status 404:**
  Session not found or not currently active.

### app.post_comments(post_id)

Retrieve all comments for a post, ordered oldest first.

**GET** `/posts/<post_id>/comments`

* **Parameters:**
  **post_id** (*str*) – ID of the post whose comments to fetch.
* **Returns:**
  JSON list of comment objects, each containing `id`, `author`,
  `text`, and `createdAt` (ISO 8601).
* **Status 200:**
  Comments returned successfully.

### app.post_detail(post_id)

Retrieve or delete a single post.

**GET** `/posts/<post_id>` — Returns the post object. No authentication required.

**DELETE** `/posts/<post_id>` — Deletes the post and its associated image file.
Requires authentication; only the post owner may delete it.

* **Parameters:**
  **post_id** (*str*) – ID of the post.
* **Returns:**
  JSON post object (GET) or `{"status": "ok"}` (DELETE).
* **Status 200:**
  Success.
* **Status 403:**
  Not authenticated or not the post owner (DELETE).
* **Status 404:**
  Post not found.

### app.post_like(post_id)

Like or unlike a post.

**POST** `/posts/<post_id>/like` — Adds a like for the authenticated user.
If already liked, returns the current count without inserting a duplicate.

**DELETE** `/posts/<post_id>/like` — Removes the authenticated user’s like.

* **Parameters:**
  **post_id** (*str*) – ID of the post to like or unlike.
* **Returns:**
  JSON with `likes` (int) — the updated total like count.
* **Status 200:**
  Like count returned.
* **Status 403:**
  Not authenticated.

### app.posts_handler()

Retrieve the paginated post feed or create a new post.

**GET** `/posts`

Returns posts ordered by creation date descending.
Supports `page` (0-indexed, default 0) and `pageSize` (default 10)
query parameters. Authentication is not required to read posts.

**POST** `/posts`

Creates a new post. Requires authentication. Expects a multipart form
with a `file` field (image) and an optional `caption` field.
The image is saved with a UUID-based filename to avoid collisions.

* **Returns:**
  JSON list of post objects (GET) or the created post object (POST).
* **Status 200:**
  Feed returned successfully.
* **Status 400:**
  Missing file or empty filename (POST).
* **Status 403:**
  Not authenticated (POST).

### app.resume_reading_session(session_id)

Resume a paused reading session (host only).

Sets `resumed_at` to the current time so the next pause or completion
can accurately measure the newly active interval.

**POST** `/reading-sessions/<session_id>/resume`

* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Session resumed.
* **Status 403:**
  Not authenticated or not the session host.
* **Status 404:**
  Session not found or not currently paused.

### app.run_migrations()

Apply lightweight, idempotent schema patches to an existing database.

Databases created before a column was added to `schema.sql` won’t have
that column and any query that references it will throw
`no such column`. Call this on every app startup (alongside `init_db`
if the DB is new) so stale dev/demo databases stay usable without wiping.

### app.save_preferences()

Create or update the authenticated user’s reading preferences.

**PUT** `/preferences`

Accepts JSON with `default_session_length_minutes` and/or `daily_goal_minutes`.

* **Returns:**
  JSON with the saved preferences.
* **Status 200:**
  Preferences saved.
* **Status 400:**
  Invalid or missing fields.
* **Status 403:**
  Not authenticated.

### app.search_books()

Search for books by title/author/ISBN (stub).

**GET** /books/search?q=<query>

Returns a list of mock results. Real search integration is handled in a
separate workstream.

### app.update_reflection(reflection_id)

Update a reflection’s visibility or response.

**PUT** `/reflections/<reflection_id>`

* **Json string visibility:**
  New visibility (optional).
* **Json string response:**
  Updated response text (optional).
* **Returns:**
  JSON `{"status": "ok"}`.
* **Status 200:**
  Updated.
* **Status 403:**
  Not authenticated or not the owner.
* **Status 404:**
  Reflection not found.

### app.update_speed_reading_progress(epub_id)

Update (upsert) the user’s reading position in an epub.

**PUT** `/speed-reading/progress/<epub_id>`

Expects JSON body with `chapterNumber` (int) and `wordIndex` (int).

* **Parameters:**
  **epub_id** – ID of the epub.
* **Status 200:**
  Progress updated.
* **Status 400:**
  Missing or invalid fields.
* **Status 403:**
  Not authenticated or not the epub owner.
* **Status 404:**
  Epub not found.

### app.update_user(username)

Update a user’s profile information.

**PUT** `/users/<username>`

Only the authenticated account owner may update their own profile.
Fields not present in the request body are left unchanged.

* **Parameters:**
  **username** (*str*) – The username of the account to update.
* **Json string fullname:**
  New display name (optional).
* **Json string email:**
  New email address (optional).
* **Returns:**
  JSON user object reflecting the updated profile.
* **Status 200:**
  Profile updated and returned.
* **Status 403:**
  Not authenticated or not the account owner.
* **Status 404:**
  User not found.

### app.uploaded_file(filename)

Serve an uploaded file, requiring authentication.

**GET** `/uploads/<filename>`

* **Parameters:**
  **filename** (*str*) – Path to the file inside the uploads folder.
* **Returns:**
  The requested file.
* **Status 200:**
  File returned successfully.
* **Status 403:**
  No valid session token provided.
* **Status 404:**
  File not found on disk.

### app.weather_challenge()

Generate an AI-written reading challenge inspired by the user’s local
weather. Returns `available=false` on any failure (no template fallback).

**POST** `/weather-challenge`

* **Json float latitude:**
  User’s latitude.
* **Json float longitude:**
  User’s longitude.
* **Returns:**
  JSON `{ available: bool, challenge?: {...} }` matching the
  adaptive-challenge shape for easy client reuse.
