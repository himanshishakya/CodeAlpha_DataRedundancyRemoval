# CodeAlpha_DataRedundancyRemoval

**CodeAlpha Cloud Computing Internship — Task 1: Data Redundancy Removal System**

A cloud-ready validation gate built with **FastAPI**, **SHA-256 content fingerprinting**, and **fuzzy similarity scoring** that classifies incoming records as `UNIQUE`, `DUPLICATE`, or `FALSE_POSITIVE` before appending verified entries to a cloud database.

## Features
- **Exact Duplicate Prevention (`O(1)` Indexed Hash Lookup):** Normalizes incoming fields (whitespace, casing) and computes a deterministic `SHA-256` content hash checked against a unique-indexed `content_hash` column.
- **False Positive Detection:** Uses `difflib.SequenceMatcher` (threshold `0.85`) plus distinguishing-ID checks to flag near-similar records (e.g., two people with the same name but different emails/external IDs) for confirmation instead of silently dropping or duplicating them.
- **Audit Logging & Efficiency Metrics:** Tracks total submissions, unique records stored, duplicates blocked, false positives flagged, and redundancy prevented (%).
- **Cloud Database Ready:** Runs on local SQLite out of the box and switches seamlessly to Cloud PostgreSQL (AWS RDS, Supabase, Neon, or Render) via `DATABASE_URL`.
- **Interactive Dashboard:** Built-in web UI at `/` for live testing and LinkedIn demo recording.

## Project Structure
```text
CodeAlpha_DataRedundancyRemoval/
├── app/
│   ├── __init__.py
│   ├── main.py         # FastAPI endpoints & static UI serving
│   ├── database.py     # Dual SQLite / Cloud PostgreSQL connector
│   ├── validator.py    # SHA-256 + fuzzy false-positive classification engine
│   └── models.py       # Pydantic request/response schemas
├── static/
│   └── index.html      # Interactive dashboard UI
├── tests/
│   └── test_validator.py
├── Dockerfile
├── requirements.txt
└── .env.example
```

## Quick Start (Local)
```bash
python -m venv venv
source venv/bin/activate        # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open `http://127.0.0.1:8000` in your browser (or `http://127.0.0.1:8000/docs` for Swagger API docs).

## Run Automated Tests
```bash
python -m unittest discover -s tests -v
```

## Cloud Deployment (Render / AWS / GCP Cloud Run)
1. Provision a free PostgreSQL database (e.g., Supabase, Neon, or AWS RDS).
2. Set the environment variable `DATABASE_URL=postgresql://user:pass@host:5432/db`.
3. Deploy using the included `Dockerfile` or start command `uvicorn app.main:app --host 0.0.0.0 --port $PORT`.
