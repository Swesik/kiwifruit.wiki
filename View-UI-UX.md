# View UI/UX

## Overall UI/UX Flow

![Overall UI/UX Flow](ui-ux-flow.png)

---

## Profile Tab

![Profile Tab](profile-tab.png)

* Profile centers on reading status cards, emphasizing what the user is currently working on.
* Each status card includes a lightweight Edit affordance for quick updates.
* "Load more" progressively reveals additional history instead of overwhelming the initial view.
* Editing opens a focused modal with book title, progress options, and completion state.
* Multiple progress representations (pages, percentage, finished) support different user mental models.

---

## Discover Tab — Search & Add Books

![Discover Tab Search Results](discover-search.png)

* Users can discover new books either by manual search or by using a book-scan feature.
* Search and scan results surface key book details with a clear "Add to bookshelf" action.
* Adding a book creates a bookshelf entry with initialized progress tracking.

---

## Discover Tab — Personalized Recommendations

![Personalized Recommendations](discover-recommendations.png)

* Users can browse a recommendations feed personalized to their interests and reading behavior.
* Each recommended book card exposes title, description, and a short "why recommended" preview.

---

## Challenges — Streak

![Challenge Streak](challenge-streak.png)

* Challenges screen surfaces current active challenges first, followed by a clearly separated "Discover more" section to reduce scanning effort.
* The streak badge (1 day) is persistent in the header to reinforce habit continuity across features.
* Tapping the streak indicator navigates to a dedicated streak calendar view, keeping motivation details out of the main challenge list.
* Streak view uses a monthly grid with simple filled/empty states for fast visual comprehension.

---

## Challenges — Progression & Adaptive Feedback

![Challenge Progression and Adaptive Feedback](challenge-progression.png)

* Active challenges are visually grouped and distinguished from joinable challenges using color and section headers.
* Each challenge card exposes title + short description.
* Selecting a challenge opens a detail page with title, description, and a single progress slider.
* Progress uses a continuous slider rather than discrete steps to show partial completion.
* The progress bar will only be shown if the user has joined the challenge.
* "Adaptive AI feedback" is placed below progress to frame it as guidance.

---

## Sessions — Solo & Join Friend

![Sessions and Join Friend Sessions](sessions.png)

* Users can start a solo reading session or join a friend's live session from the same entry point.
* An active session supports pause and resume controls without losing elapsed time.
* Ending a session routes the user directly to a session summary screen rather than back to the dashboard.
* The session summary surfaces total session duration and (if enrolled) updates and displays challenge progress for that session.

---

## Sessions — Mood Mapping

![Mood Session Flow](mood-session.png)

* Users can launch a mood map directly from within an active reading session.
* Mood mapping can be started and stopped at any point during the session without ending the session itself.
* If mood mapping was used, ending the reading session routes the user to a session summary that includes mood map insights.

---

## Sessions — Speed Reading

![Speed Reading Session](speed-reading.png)

* Users can start a dedicated speed-reading session from the sessions entry flow.
* Starting a speed-reading session supports either uploading a new book or continuing from an existing book.
* The speed-reading view exposes controls to adjust text speed and display color to match reading comfort.
* Pause, resume, and stop behaviors mirror the standard reading session experience for consistency.
