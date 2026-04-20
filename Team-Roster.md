# Team Roster

## Team Members

### Team Name: Team Kiwifruit

---

## Team Overview

| Name | Role | Focus Area |
| :--- | :--- | :--- |
| Anurag Krosuru | Backend, Full-Stack | Reading Sessions, Timer, Backend |
| Savannah Brown | Backend, Full-Stack | Vision-based book recognition |
| Zixiao Ma | Frontend, UI/UX | App Blocking Timer |
| Tingrui Zhang | Computer Vision | Vision-based concentration/mood monitor |
| Shawn Dong | UI/UX | UI Design, Mood extraction support |
| Swesik Ramineni | Infrastructure, Backend | Speed reading, Home page UI |
| Bonnie Huynh | UI/UX, Full-Stack | Book Recommendations, Rec Engine |
| Varun Talluri | ML, Database Mgmt | Reading updates, Challenges, Streaks |

---

## Sprint Progress

### Sprint 1 (Feb 13 - Feb 24)
Skeletal feature scaffolding — initial project structure, auth flow, basic UI shells.

- Repo setup, gitignore, venv cleanup (#1, #2, #4, #5)
- Code guidelines and AI rules (#6, #10)
- Sphinx docs and wiki setup (#7, #8, #9, #11, #12)
- Seed DB with mock users and login (#13)

### Sprint 2 (Feb 24 - Mar 17)
Core feature build — session management, feed/post system, initial recommendation engine, challenge data model.

- Hand-drawn UI design for Focus, Profile, Discover (#20)
- Custom tab bar (#22)
- Manual book search on Discover tab (#14)
- Camera information fetch for book scanning (#21)
- Basic reading session on Focus tab (#16)
- ePub endpoints (#17)
- User preferences model and store (#18)
- Mood map feature initial (#19)
- ChallengesView, StreakTrackerView, ChallengeDetailView (#24, #27)
- SpeedReadingView (#28)
- RecentUpdateCard extraction (#25)

### Sprint 3 (Mar 17 - Apr 7)
Feature integration — mood map, book scanning, challenges, recommendations, speed reading, streaks.

- Challenge system: data model, create/accept/abandon, progress wiring (#31, #34, #35, #40, #41)
- Recommendation engine: rule-based ranking, genre preferences (#38, #43, #45, #46, #47, #53)
- Mood map improvements (#44, #52, #55)
- Reading session logic: timer, pages tracking, session history (#30, #49)
- Scan-to-search flow and OCR (#23, #69)
- Speed reading feature and epub upload (#48, #66, #68)
- User preferences and Settings UI (#37)
- Manual search fix (#65)
- AI rules compliance fixes (#42, #51, #54, #56, #57, #58, #59)
- Streak UI improvements (#36)
- Recommendation catalog refactor (#61, #62, #63)

### Sprint 4 (Apr 7 - Apr 20) — MVP Complete
Polish, AI integration, and acceptance-criteria completion.

- Adaptive challenge difficulty with AI-generated goals (#71)
- Mood trend detection and AI-generated gentle nudge (#71)
- AI reflection prompts via OpenAI (#71)
- Shareable session summaries (#71)
- Reflection visibility: private / friends / public (#71)
- Weather-based challenges with AI generation (#71)
- MVVM refactor: networking out of Views into ViewModels (#71)
- Share composer redesign with session attachment (#71)
- Mentalist CoreML emotion detection replacing Vision stub (#77)
- Mood map summary view (#73)
- Streak calendar update (#72, #75)
- AI-powered book recommendations with OpenAI (#74, #82)
- Guest view mode (#76)
- Swift 6 strict concurrency fixes (#60, #79, #80, #81)
- ProfileView AsyncImage spinner fix (#84)
- DB auto-migration for stale schemas (#71)
- 90 server-side tests (#71)
- README and wiki final updates (#83)

---

## Feature Contributions by Member

### Swesik Ramineni (@Swesik)
#1, #2, #4, #5, #6, #8, #9, #12, #17, #32, #43, #48, #57, #58, #60, #66, #68, #76, #81, #83

- Speed reading feature and epub upload
- Guest view mode
- Home page UI, tab bar, genre preference recommendations
- AI rules compliance and synchronicity fixes
- Project infrastructure, Sphinx docs, README

### Savannah Brown (@savvyBrown)
#14, #21, #23, #69

- Manual book search on Discover tab
- Camera information fetch for barcode/OCR scanning
- OCR-based book search from camera input
- Scan-to-search flow fixes

### Zixiao Ma (@zixiaoma2005)
#16, #30, #49, #73

- Basic reading session functionality on Focus tab
- Session logic: timer, pages tracking, session history backend
- Mood map summary view and session-end data capture

### Tingrui Zhang (@TingruiZh)
#19, #44, #52, #67, #72, #75, #77

- Mood map feature: Vision face detection + Mentalist CoreML emotion classification
- Streak calendar view and back button UI
- MoodMap accuracy improvements with FER2013 model

### Shawn Dong (@Shawn-Dong / @dyst123)
#10, #11, #15, #18, #20, #22, #24, #25, #27, #28, #35, #37, #40, #41, #42, #51, #54, #56, #59, #71, #80, #84

- Challenge system: custom challenges, progress wiring, weather challenges, streak tracking
- Adaptive challenges with AI-generated goals and "Why this?" rationale
- Mood trend detection and AI-generated gentle nudge
- AI reflection prompts with OpenAI integration
- Shareable session summaries with completion-view entry point
- Reflection visibility (private / friends / public)
- MVVM refactor: networking moved into dedicated ViewModels
- Share composer redesign with session attachment flow
- Hand-drawn UI design for Focus, Profile, Discover views
- User preferences model and Settings UI
- Swift 6 concurrency fixes for MentalistEmotionAnalyzer
- ProfileView AsyncImage fix
- Wiki and documentation maintenance

### Bonnie Huynh (@sillypop200)
#36, #38, #45, #46, #47, #53, #61, #62, #63, #79

- Recommendation engine: rule-based ranking and catalog
- Streak tracking UI
- Genre additions and catalog refactoring
- ZStack and MainActor compliance cleanup

### Varun Talluri (@VarunPTalluri)
#13, #31, #33, #34, #65

- Seed DB with mock users
- Challenge data model and create-challenge UI
- Manual book search fix

### Anurag Krosuru (@Anuragkrosuru)
#38, #55, #74, #78, #82

- Recommendation engine backend (rule-based + AI-powered)
- AI recommendations with OpenAI integration
- Seed database tooling and fixes
- Documentation for OpenAI API key setup

---

*Last Updated: April 20, 2026*
*Team: Team Kiwifruit (8 members)*
