# Mood Map Design and API

## Overview

Mood Map is triggered from within a reading session. Once a reading session is active, the user can start a mood session — the camera captures frames, a CoreML model detects facial expressions per-frame, and on stop the result is aggregated into one of three outcomes: **Focused / Inspired / Tired**.

---

## Emotion Detection

Uses **Mentalist** (a third-party CoreML model trained on the FER2013 dataset) for on-device emotion classification. Apple Vision's `VNDetectFaceRectanglesRequest` is used first for fast face detection; once a face rectangle is found, the cropped region is passed to Mentalist which classifies it into one of 7 emotions (happy / angry / disgust / fear / sad / surprise / neutral). These are then mapped to the app's 3 `QuickMood` types.

| Item | Detail |
|------|--------|
| Face detection | `VNDetectFaceRectanglesRequest` (Apple Vision, on-device) |
| Emotion classification | Mentalist CoreML model (FER2013 dataset) |
| Emotion mapping | happy/surprise -> Inspired, neutral -> Focused, sad/angry/fear/disgust -> Tired |
| Input | `CVPixelBuffer` from `AVCaptureSession`, rate-limited to ~6-7 fps |
| Confidence normalization | Per-emotion boost factors to compensate for FER2013 class imbalance |
| Vision docs | https://developer.apple.com/documentation/vision |

---

## Code Locations

| File | Responsibility |
|------|---------------|
| `Services/MentalistEmotionAnalyzer.swift` | Wraps Mentalist: pixel buffer -> CGImage -> emotion -> QuickMood + normalized confidence |
| `Services/MoodMapCaptureService.swift` | Camera (`AVCaptureSession`) + Vision face detection + Mentalist classification, voting system (60% majority for stable mood) |
| `Stores/MoodSessionStore.swift` | Mood session state, sample collection, persistence (`UserDefaults`) |
| `Views/FocusView.swift` (mood camera sheet) | Live camera preview with per-frame mood display and end-session controls |

---

## Data Flow

1. User starts a reading session -> "mood session" button becomes available
2. User taps "mood session" -> `MoodSessionStore.startMoodMap()` -> camera opens
3. `MoodMapCaptureService` receives frames on a background serial queue -> `VNDetectFaceRectanglesRequest` detects face -> `MentalistEmotionAnalyzer.analyze` classifies emotion -> result hopped to MainActor via `Task { @MainActor }` -> `ingestFace(mood:confidence:)` updates live display + accumulates votes
4. Live mood shown per-frame (`liveMood` / `liveConfidence`); stable mood requires 60% vote majority (`detectedMood`)
5. User taps "End & choose mood" -> `snapshotSuggestion()` picks the session-wide dominant mood (with tired<=30% -> focused override) -> mood picker sheet pre-selects it
6. User confirms or changes mood -> `MoodSessionStore.saveSession(...)` -> optional reflection prompt (AI-generated via OpenAI if mood session)

---

*Last Updated: April 2026*
