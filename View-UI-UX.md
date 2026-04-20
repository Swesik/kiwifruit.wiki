# View UI/UX

This document describes each screen in the KiwiFruit app — what it does, the design decisions behind it, and links to the SwiftUI source code. Screenshots show the current implementation.

All source links pin to commit [`a9b1237`](https://github.com/Swesik/kiwifruit/tree/a9b12371b561dbdce20b81d6effc526e24dbb8e3) on `main`.

---

## Design System

The app uses a hand-drawn "sketch" aesthetic with consistent colors (kiwi green `#A3C985`, dark text `#2D3748`, teal accent `#88C0D0`), rounded rectangles with 2px borders, and offset shadows via a reusable [`.sketchShadow()` modifier](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/SketchStyle.swift). Each view file defines a private `Design` enum with its own color constants to stay consistent while allowing per-screen tuning. Navigation uses [`NavigationStack`](https://developer.apple.com/documentation/swiftui/navigationstack) exclusively (no `NavigationView`) and a [custom tab bar](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/CustomTabBar.swift) with 5 tabs: Profile, Discover, Home, Challenges, Focus.

---

## Authentication

### User Login & Sign Up

<img src="login.png" width="280">

The [`LoginView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/LoginView.swift) presents username/password fields with a "Sign In" button. A "Join as Guest" button at the bottom allows unauthenticated browsing with restricted features (no challenges, no recommendations, no profile). Sign-up is handled by [`SignUpView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/SignUpView.swift) presented as a sheet. The login screen is shown as a `fullScreenCover` from [`ContentView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ContentView.swift) whenever `session.isValidSession` is false — it cannot be dismissed without logging in or entering guest mode.

---

## Focus / Reading Session

### Starting a New Reading Session & Selecting a Book

<img src="start-session.png" width="280"> <img src="choosing-book.png" width="280">

The [`FocusView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/FocusView.swift) is the largest view in the app (~1280 lines), managing four states: idle (start session button + join friends), running (timer + pause/stop), paused, and completed (summary + share). The idle view shows a large circular "Start session" button, a "launch speed reading" shortcut, and a "Join" section listing friends' active sessions fetched via `/reading-sessions/friends`. A mood-trends "gentle nudge" banner from [`MoodTrendsViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodTrendsViewModel.swift) appears at the top when the server detects a declining reading trend. Book selection triggers a sheet with title and starting-page inputs validated before enabling the "Start" button.

### Active Reading Session Timer & Post-Session Mood Evaluation

<img src="session-ongoing.png" width="280"> <img src="post-session-mood-evaluation.png" width="280">

During an active session, FocusView shows an elapsed-time counter, the book title, and pause/stop controls. Stopping a mood session opens the end-page sheet, then presents [`MoodCaptureSheet`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/MoodCaptureSheet.swift) as a `fullScreenCover`. This sheet shows the camera-detected mood (if face detection succeeded) with confidence %, or a manual picker with three options (Focused / Inspired / Tired). Each option displays an SF Symbol icon and a short description. After mood confirmation, the view transitions into an inline reflection step where [`MoodCaptureViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/MoodCaptureViewModel.swift) fetches an AI-generated prompt and the user can write a reflection. For non-mood sessions, [`ReflectionCaptureSheet`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ReflectionCaptureSheet.swift) offers the same experience in a separate sheet with the same kiwi-themed sketch styling, driven by [`ReflectionCaptureViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ReflectionCaptureViewModel.swift).

The completion view shows a circular reading-time summary, a "Share this session" button (driven by [`SessionShareViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/SessionShareViewModel.swift) which calls `/session-summary`), and a challenge progress section listing active challenge bars.

---

## Challenges

### Adaptive Challenges with AI-Generated Goals & Challenge Detail ("Why this?")

<img src="challenges.png" width="280"> <img src="challenge-detail.png" width="280">

[`ChallengesView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ChallengesView.swift) is organized into three sections. "Recommended for you" shows AI-generated adaptive and weather challenges as tappable cards — tapping navigates to [`ChallengeDetailView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ChallengeDetailView.swift) which displays the full description, a "Why this?" rationale block (only for adaptive/weather challenges that carry a `reason` field), time window, progress bar, and a "Join challenge" / "Abandon challenge" action button. "Your challenges" shows accepted challenges with progress bars and `view ->` navigation links. "Discover more" lists the static challenge bank filtered to exclude already-accepted or completed ones. A `+` button in the header opens [`CreateChallengeSheet`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/CreateChallengeSheet.swift) for user-defined custom challenges with title, description, goal unit picker, goal count, and reward XP. The view uses `.onAppear` + `.refreshable` (pull-to-refresh) to keep data fresh, while adaptive/weather challenges are cached to avoid redundant OpenAI calls on tab switches.

---

## Streak & Mood History

### Reading Streak Calendar & Daily Mood Session History

<img src="streak.png" width="280"> <img src="past-mood-history.png" width="280">

[`StreakTrackerView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/StreakTrackerView.swift) renders a monthly calendar grid where days with at least one completed session are highlighted in kiwi green. The current streak count (consecutive days) is shown prominently. The view receives pre-computed `activeDays`, `hasSessionToday`, and `firstSessionMonth` from `ChallengeViewModel` so it doesn't need to do any computation itself. [`MoodHistoryView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/MoodHistoryView.swift) groups mood sessions by calendar day, showing the dominant mood per day, session count, and total minutes. Individual sessions list their timestamp, duration, and mood tag. [`MoodMapStatsView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/MoodMapStatsView.swift) provides aggregate statistics — overview cards showing counts and percentages for each mood type plus a recent-sessions list.

---

## Share & Reflect

### Guided Reflection Post with AI Prompt & Session Attachment

<img src="guided-reflection.png" width="280">

[`ShareComposerSheet`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ShareComposerSheet.swift) is a modal sheet opened from the Feed's `+` button. It has three tabs — Book rec, Reflection, Question — styled as a horizontal pill picker. The Reflection tab has two sub-modes: **New** (write a fresh reflection) and **Past** (select from previously saved reflections). In New mode, an "Attach a session (optional)" button opens a [`sessionPickerSheet`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ShareComposerSheet.swift) listing past reading sessions with metadata (duration, pages, mood). When a session is attached, the book title auto-fills and the AI prompt regenerates using the session's real mood/duration/pages via [`ShareComposerViewModel.loadPromptIfNeeded`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift#L127-L154). A Private / Friends / Public visibility picker controls the reflection's access level. The AI prompt is displayed in a teal-tinted card. All networking is delegated to [`ShareComposerViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/ViewModels/ShareComposerViewModel.swift) following MVVM — the View contains zero business logic. A fixed-bottom "SHARE" button (uppercase, letter-spaced) is disabled until required fields are filled.

---

## Discover

### Personalized Book Recommendations

<img src="discover-books.png" width="280">

[`DiscoverView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/DiscoverView.swift) has three sections. A search bar with a "SEARCH" button triggers [`BookSearchViewModel`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Models/BookSearchViewModel.swift) to query `/books/search`. Below it, a "Search by barcode / title" button opens [`CameraPickerView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/CameraPickerView.swift) which uses AVFoundation for barcode scanning and Vision for OCR. The "Recommendations" section renders AI-generated book suggestions from [`RecommendationsStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/RecommendationsStore.swift) as a horizontal scroll of cover-art cards with title and author, tapping into [`RecommendationDetailView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/RecommendationDetailView.swift) for the full book description. Guest users see the search and scan sections but the recommendations section is hidden.

---

## Social Feed

[`FeedView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/FeedView.swift) displays a scrollable list of posts loaded from [`PostsStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/PostsStore.swift). Each post is rendered by [`PostRow`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/PostRow.swift) showing the author avatar, image, caption, like count, and comment count. Tapping a post navigates to [`PostDetailView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/PostDetailView.swift) with the full image and [`CommentsView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/CommentsView.swift) thread. The `+` toolbar button opens the Share composer.

---

## Profile & Settings

### User Profile Page & Reading Preferences Settings

<img src="profile-page.png" width="280"> <img src="setting.png" width="280">

[`ProfileView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/ProfileView.swift) shows the user's avatar, display name, bio, and an "Edit" button. Below it: a "Mood Session History" navigation link to [`MoodHistoryView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/MoodHistoryView.swift), a "Recent Updates" section that loads reflections from `GET /reflections` and displays them as cards (with a static placeholder icon when no image is attached — fixed from the original `AsyncImage(url: nil)` spinner bug), and a "My Library" section showing saved books from [`UserBooksStore`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Stores/UserBooksStore.swift). Guest users see a "Please sign in to see profile" placeholder with a Sign In CTA instead.

[`SettingsView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/SettingsView.swift) is a Form-based sheet with daily reading goal (stepper), genre preference toggles, and a "Sign Out" button with a confirmation dialog. Preferences are saved via `PUT /preferences`.

---

## Speed Reading

[`SpeedReadingView`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/SpeedReadingView.swift) presents epub chapters word-by-word at a configurable words-per-minute rate. The view fetches chapter text from the server and steps through words using a timer. Reading position (chapter + word index) is persisted server-side so the user can resume across app launches.

---

## App Entry Point

[`kiwifruitApp`](https://github.com/Swesik/kiwifruit/blob/a9b12371b561dbdce20b81d6effc526e24dbb8e3/kiwifruit/kiwifruit/Views/kiwifruitApp.swift) is the `@main` entry point. It initializes all `@Observable` stores and view models, injects them into the environment, and presents `ContentView` which manages the tab bar and login gate.

---

*Last Updated: April 20, 2026*
*Team: Team Kiwifruit*
