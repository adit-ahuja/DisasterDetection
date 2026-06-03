# Disaster Detection System 🛰️

A full-stack web application that classifies satellite imagery into disaster types — **flood**, **wildfire**, **landslide**, or **normal** — using the Google Cloud Vision API. Analysis results are persisted in a local SQLite database, enabling historical trend analysis and regional risk reporting across multiple sessions.

Built with Flask (Python backend) and a vanilla JS / HTML / CSS frontend. No framework dependencies on either side.

---

## Features

### Image Analysis
- **Upload & auto-analyse** — select any satellite image (PNG, JPG, GIF, up to 10 MB); upload and classification run back-to-back in the browser without a second click
- **Google Cloud Vision classification** — sends the image to the Vision API requesting label detection (50 labels), image properties, safe-search, and web detection (20 entities); all signals are combined into a single disaster score
- **Filename-aware scoring** — disaster keywords found in the filename apply a +0.30 boost to that disaster's score before normalisation
- **Confidence adjustment** — results with ≥ 4 keyword matches get a 10% confidence boost; results with 0 matches are penalised by 30%; non-normal predictions below 50% confidence fall back to normal
- **Heuristic fallback** — if the Vision API is unavailable (no key, network error), a filename-keyword-based classifier runs instead and is clearly marked as `heuristic-v2.0`
- **4-level risk classification** — Critical (≥ 85%), High (70–84%), Medium (50–69%), Low (< 50%)
- **5-level severity assessment** — Catastrophic (≥ 90%), Major (≥ 80%), Moderate (≥ 65%), Minor (< 65%), None (normal)
- **Structured analysis report** — every result includes a formatted text report with executive summary, impact analysis (infrastructure / environment / human safety), visual evidence explainability (top labels, matching keywords), and a 4-step tactical response plan specific to the detected disaster type
- **Critical alert banner** — results classified as Critical or High display a prominent alert header before the body of the report

### Dashboard
- Live stats: total images analysed, disasters detected, recent analyses count, average confidence across all results
- Recent detections list (last 5, colour-coded by disaster type)
- Disaster type breakdown with count badges

### Historical Analysis
- Create a report for any region + date range + optional disaster type filter — queries the `disaster_results` table and generates a structured regional risk report
- Risk scoring algorithm: starts at 0.50 base; +0.35 for ≥ 10 detections, +0.20 for ≥ 5 detections; +0.10 if average confidence > 80%; +0.15 per critical-level detection; capped at 0.95
- Generated report includes: executive summary, aggregated risk level and score, risk factor breakdown, disaster type frequency distribution (ASCII bar chart), AI confidence reliability breakdown (high/medium/low counts), and risk-tiered strategic recommendations
- All historical reports are persisted to the `historical_analyses` table and are retrievable by ID or as a full list

### Persistence
- SQLite database (`disaster_detection.db`) created automatically on first run — no setup required
- All uploaded images stored as Base64 in `satellite_images`; all analysis results stored in `disaster_results` with foreign key links; all historical reports stored in `historical_analyses`
- Data survives server restarts; the database file can be copied, queried with any SQLite client, or exported

---

## Tech Stack

| Layer | Tech |
|---|---|
| Backend | Python 3, Flask, Flask-CORS |
| Classification | Google Cloud Vision API v1 (Label, Properties, SafeSearch, WebDetection) |
| Database | SQLite 3 (stdlib — no server needed) |
| Image processing | Pillow (image validation on upload) |
| HTTP | requests (Vision API calls) |
| Frontend | Vanilla HTML5 / CSS3 / JavaScript (no framework) |

---

## Project Structure

```
DisasterDetection/
├── disaster_detection.py      # Flask app — classifier, DB, report generation, API routes
├── disaster_detection.db      # SQLite database (auto-created on first run)
├── static/
│   ├── index.html             # Single-page frontend (3-tab layout)
│   ├── app.js                 # Frontend logic — upload, analysis, dashboard, historical
│   └── styles.css             # Stylesheet
├── uploads/                   # Directory created at startup (images no longer written here — stored in DB)
└── data/                      # Reserved data directory
```

> **Note:** Images are stored as Base64 in the SQLite database, not as files in `uploads/`. The `uploads/` directory is created at startup but is not used for storage in the current version.

---

## Prerequisites

- Python 3.8+
- A [Google Cloud](https://console.cloud.google.com) project with the **Cloud Vision API** enabled
- A Vision API key (not a service account — this project uses the simple REST API key flow)

If no API key is configured, the system falls back to filename-based heuristic classification automatically — useful for testing without a Google Cloud account.

---

## Local Setup

### 1. Install dependencies

```bash
pip install flask flask-cors pillow numpy google-cloud-vision requests
```

### 2. Configure your API key

Open `disaster_detection.py` and replace the placeholder on line 36:

```python
GOOGLE_VISION_API_KEY = 'YOUR_API_KEY_HERE'
```

Or set it as an environment variable and read it in:

```python
GOOGLE_VISION_API_KEY = os.environ.get('GOOGLE_VISION_API_KEY', 'ENTER_API_KEY')
```

### 3. Run the server

```bash
python disaster_detection.py
```

The server starts on [http://localhost:5000](http://localhost:5000). The SQLite database is initialised automatically on first run.

---

## API Reference

All routes are prefixed with `/api`. The frontend (`static/index.html`) is served from the root `/`.

### System

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/` | Serves the frontend (`static/index.html`) |
| `GET` | `/api/` | API status — version, model, DB info, supported disaster types |

### Image Analysis

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/upload-satellite-image` | Upload a satellite image; validates with Pillow; stores Base64 in DB |
| `POST` | `/api/analyze-disaster/<image_id>` | Run classification on an uploaded image; stores result; returns detailed report |
| `GET` | `/api/disaster-results?limit=N` | List analysis results (default limit: 50), newest first |

#### `POST /api/upload-satellite-image`

Form data: `file` (image), optional `latitude` (float), `longitude` (float).

```json
{
  "status": "success",
  "image_id": "uuid",
  "filename": "flood_california.jpg",
  "size": 204800,
  "location": { "latitude": 37.77, "longitude": -122.41 }
}
```

#### `POST /api/analyze-disaster/<image_id>`

```json
{
  "status": "success",
  "result": {
    "id": "result-uuid",
    "image_id": "image-uuid",
    "disaster_type": "flood",
    "confidence": 0.87,
    "risk_level": "Critical",
    "severity": "Major",
    "location": { "latitude": 37.77, "longitude": -122.41 },
    "analysis_date": "2025-06-03T14:22:00",
    "details": {
      "predicted_class": "flood",
      "probabilities": { "flood": 0.87, "wildfire": 0.07, "landslide": 0.04, "normal": 0.02 },
      "analysis_details": {
        "model_version": "google-vision-v1",
        "labels_detected": 32,
        "top_labels": ["water", "flood", "river", ...],
        "matching_keywords": ["flood (0.95)", "water (0.91)", ...]
      }
    },
    "detailed_report": "=== INTELLIGENT SATELLITE IMAGE ANALYSIS REPORT ===\n..."
  }
}
```

### Dashboard

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/dashboard-stats` | Aggregate counts: images, disasters, analyses, avg confidence, type breakdown, high-risk count |

### Historical Analysis

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/historical-analysis` | Create and persist a regional historical report |
| `GET` | `/api/historical-analyses` | List all saved historical analyses, newest first |
| `GET` | `/api/historical-analysis/<id>` | Retrieve one historical analysis by ID |

#### `POST /api/historical-analysis`

Form data: `region` (string, required), `disaster_type` (string, default `"all"`), `start_date` (ISO date, required), `end_date` (ISO date, required).

```json
{
  "id": "analysis-uuid",
  "region": "California",
  "disaster_type": "wildfire",
  "analysis_period": { "start": "2020-01-01", "end": "2024-12-31" },
  "findings": {
    "total_detections": 45,
    "avg_confidence": 0.825,
    "high_confidence_count": 28,
    "confidence_breakdown": { "high": 28, "medium": 14, "low": 3 },
    "disaster_distribution": { "wildfire": 30, "flood": 10, "landslide": 5 },
    "most_frequent_disaster": "wildfire"
  },
  "risk_assessment": "High",
  "risk_score": 0.85,
  "risk_badge": "high",
  "ai_insights": "=== HISTORICAL REGIONAL DISASTER ANALYSIS ===\n...",
  "created_date": "2025-06-03T14:30:00"
}
```

---

## Database Schema

The database file is `disaster_detection.db` in the project root. All three tables are created with `CREATE TABLE IF NOT EXISTS` on startup.

```sql
CREATE TABLE satellite_images (
    id           TEXT PRIMARY KEY,
    filename     TEXT NOT NULL,
    image_data   TEXT NOT NULL,       -- Base64-encoded image bytes
    upload_date  TEXT NOT NULL,       -- ISO 8601 timestamp
    latitude     REAL,
    longitude    REAL,
    content_type TEXT,
    size         INTEGER
);

CREATE TABLE disaster_results (
    id               TEXT PRIMARY KEY,
    image_id         TEXT NOT NULL,
    disaster_type    TEXT NOT NULL,   -- flood | wildfire | landslide | normal
    confidence       REAL NOT NULL,   -- 0.0–1.0
    latitude         REAL,
    longitude        REAL,
    analysis_date    TEXT NOT NULL,
    risk_level       TEXT NOT NULL,   -- Critical | High | Medium | Low
    severity         TEXT NOT NULL,   -- Catastrophic | Major | Moderate | Minor | None
    analysis_details TEXT,            -- Full classification dict as JSON
    FOREIGN KEY (image_id) REFERENCES satellite_images(id)
);

CREATE TABLE historical_analyses (
    id               TEXT PRIMARY KEY,
    region           TEXT NOT NULL,
    disaster_type    TEXT NOT NULL,
    start_date       TEXT NOT NULL,
    end_date         TEXT NOT NULL,
    total_detections INTEGER,
    avg_confidence   REAL,
    risk_level       TEXT NOT NULL,   -- High | Medium | Low
    risk_score       REAL NOT NULL,   -- 0.0–1.0
    findings         TEXT,            -- Statistics dict as JSON
    ai_insights      TEXT,            -- Full formatted report string
    created_date     TEXT NOT NULL
);
```

---

## How Classification Works

### Vision API path

1. Image bytes are Base64-encoded and sent to `https://vision.googleapis.com/v1/images:annotate` with four feature types: `LABEL_DETECTION` (50 results), `IMAGE_PROPERTIES`, `SAFE_SEARCH_DETECTION`, `WEB_DETECTION` (20 entities).
2. Returned label descriptions and web entity descriptions are lowercased and matched against per-disaster keyword lists (18–20 keywords each) and negative indicator lists.
3. Each label contributes its Vision API confidence score to the matching disaster bucket; longer keywords (> 5 chars) get a 1.2× weight multiplier; negative keyword matches deduct 50% of the label's score.
4. A filename boost of +0.30 is added if any of the top-5 keywords for a disaster type appear in the filename.
5. Raw scores are normalised to probabilities. If no disaster type reaches 0.30 and normal < 0.40, probabilities are forced to `normal = 0.70`, others = 0.10 each.
6. The predicted class's confidence is boosted by 10% if it has ≥ 4 keyword matches, or penalised by 30% if it has 0 matches.
7. Risk level and severity are assigned from the final confidence value.

### Heuristic fallback path

Triggered when the Vision API returns a non-200 response or raises an exception. Scores each disaster type by counting keyword matches in the filename; assigns 0.75 + 0.05 × match_count confidence to the winner, or 0.65 confidence for "normal" if no keywords match. Clearly identified in the result as `model_version: "heuristic-v2.0"`.

---

## Deployment

### Production notes

1. **API key security** — move `GOOGLE_VISION_API_KEY` out of the source file and into an environment variable before deploying:

```python
GOOGLE_VISION_API_KEY = os.environ.get('GOOGLE_VISION_API_KEY', '')
```

2. **Debug mode** — `app.run(debug=True)` is set in `__main__`. Change to `debug=False` or use a production WSGI server:

```bash
pip install gunicorn
gunicorn disaster_detection:app --bind 0.0.0.0:5000
```

3. **Database location** — `disaster_detection.db` is written to the working directory. On platforms with ephemeral file systems (Render free tier, Heroku), mount a persistent disk or migrate to PostgreSQL.

4. **Image storage** — images are stored as Base64 in SQLite. For high-volume use, consider storing images on a cloud bucket and saving only the URL to the database.

### Render

1. Push repo to GitHub.
2. Create a **Web Service** pointing to the repo.
3. **Build command:** `pip install flask flask-cors pillow numpy requests`
4. **Start command:** `gunicorn disaster_detection:app --bind 0.0.0.0:$PORT`
5. Set environment variable `GOOGLE_VISION_API_KEY` in the Render dashboard.
6. Attach a **Persistent Disk** mounted at `/opt/render/project/src` to preserve the SQLite database across deploys.
