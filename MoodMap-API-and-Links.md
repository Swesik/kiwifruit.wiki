# Mood Map Design and API

## Overview

Mood Map is triggered from within a reading session. Once a reading session is active, the user can start a mood session — the camera captures frames, Vision detects facial expressions, and on stop the result is aggregated into one of three outcomes: **Focused / Inspired / Tired**.

---

## Emotion Detection

Uses **Mentalist** (a third-party CoreML model trained on the FER2013 dataset) for on-device emotion classification. Apple Vision's `VNDetectFaceRectanglesRequest` detects the face rectangle; the cropped region is passed to Mentalist which classifies it into one of 7 emotions mapped to 3 `QuickMood` types.

| Item | Detail |
|------|--------|
| Face detection | `VNDetectFaceRectanglesRequest` (Apple Vision) |
| Emotion classification | Mentalist CoreML model (FER2013 dataset) |
| Input | `CVPixelBuffer` from `AVCaptureSession`, rate-limited to ~6-7 fps |
| Vision docs | https://developer.apple.com/documentation/vision |

---

## Code Locations

| File | Responsibility |
|------|---------------|
| `Models/MoodMapModels.swift` | `QuickMood`, `MoodSample`, `MoodMapSession`, emotion mapping + aggregation |
| `Stores/MoodSessionStore.swift` | Mood session state, sample collection, persistence (`UserDefaults`) |
| `Services/MoodMapCaptureService.swift` | Camera (`AVCaptureSession`) + Vision, throttled sampling |
| `Views/MoodMapCameraView.swift` | Full-screen camera UI, "Stop Mood Map" button |

---

## Data Flow

1. User starts a reading session → "mood session" button becomes available
2. User taps "mood session" → `MoodSessionStore.startMoodMap()` → full-screen camera opens
3. `MoodMapCaptureService` samples frames every ~2s → `appendCvSample(_:)` per result
4. User taps "Stop Mood Map" → `MoodSessionStore.endMoodMap()` → `aggregateSamplesToQuickMood(currentCvSamples)` → result saved
5. Sheet shows **Focused / Inspired / Tired** (read-only) → user taps OK → `clearLastRecognizedMood()`

---

*Last Updated: April 20, 2026*
