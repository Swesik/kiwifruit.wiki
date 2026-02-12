# Model and Engine

This document describes the KiwiFruit application architecture and design.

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

---

## Model Engine Overview

### Purpose

The **Model Engine** in KiwiFruit is a multimodal recommendation module that generates personalized book suggestions for the Home Feed. It consumes heterogeneous signals produced by reading sessions, social activity, scanning behavior, and optional computer-vision mood summaries, then converts them into a unified feature representation for ranking. The goal is to provide recommendations that feel socially grounded and context aware, while keeping the computation lightweight enough for a student project.

---

### Signal Ingestion

The engine ingests signals through a dedicated **Signals interface** and storage system.

#### Input Signal Types

**1. Session-Related Inputs**
- `bookId` - Identifier of the book being read
- Session duration
- Completion flags
- Interruptions count
- Timestamps (start, end, pauses)

**2. Social Inputs**
- Friend graph edges
- Friends' recent reads
- Likes and comments
- Feed impressions and interactions

**3. Scan Inputs**
- ISBN codes
- OCR title queries
- Source type (camera, manual entry)
- Confidence scores

**4. Mood Inputs**
- Computer vision pipeline attached to sessions
- Aggregated features:
  - Average valence
  - Volatility
  - Dominant emotion

#### Storage

Signals are stored as **typed events**, then periodically aggregated into a **FeatureBundle** keyed by `userId`.

---

### Inference Pipeline

At inference time, the Model Engine:

1. **Retrieves** the latest `FeatureBundle` for the user
2. **Generates** candidate books from:
   - Friends' books
   - Books similar to user's library
   - Books surfaced by recent scan intent
3. **Ranks** candidates using a transparent scoring function

#### Ranking Algorithm

Each modality contributes a **weighted term** to the final score:

```
score = w1·friends_reading + w2·similar_genre + w3·recent_scan + w4·focus_sessions
```

Normalization ensures no single source dominates the recommendations.

#### Output Format

The engine produces a ranked list of `recommendedBooks`:

```json
{
  "bookId": "string",
  "score": "float",
  "reasonTags": [
    "friends_reading",
    "similar_genre", 
    "recent_scan_intent",
    "high_focus_sessions"
  ]
}
```

**Reason Tags** explain the main drivers behind each recommendation.

---

### API Interface

#### Primary Endpoint

```
GET /recommendations
```

Returns personalized book recommendations for the authenticated user.

#### Background Refresh

Optional background path that writes **cached results** for fast Home Feed loads.

---

### Monitoring & Metrics

The engine is monitored at both **client and server boundaries**:

#### Request Metrics
- Latency (p50, p95, p99)
- Error rate
- Request volume

#### Feature Health
- **Feature freshness** - Age of latest FeatureBundle
- Signal coverage per user
- Missing data rates

#### Engagement Metrics
- **Impressions** - How many recommendations shown
- **Clicks** - User engagement with recommendations
- **Conversion** - Books added to library from recommendations

These metrics validate:
- Pipeline is producing stable outputs
- Each modality is contributing useful signal
- Recommendations drive meaningful engagement

---

*Last Updated: February 12, 2026*  
*Team: Team Kiwifruit*
