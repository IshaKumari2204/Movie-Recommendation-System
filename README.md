# Movie Recommender

A simple movie recommendation project with a Streamlit front-end and a FastAPI backend. It pairs TMDB (The Movie Database) lookups with a local TF-IDF similarity index built from a movie metadata dataset to provide "similar movie" recommendations (TF-IDF + genre-based). Useful as a demo, prototype, or teaching example for recommender engineering.

## Stack
- Language(s): Python 3
- Framework / runtime: FastAPI (backend) + Streamlit (frontend)
- Notable libraries: httpx (TMDB requests), pandas / numpy (data), scipy + scikit-learn (TF-IDF + similarity), python-dotenv (env), uvicorn (ASGI server)

## What this repository contains
Top-level files (high-level purpose)
- `main.py` — FastAPI backend. Loads local TF-IDF pickles and exposes:
  - `/home` (TMDB home feed – trending / popular / top_rated / now_playing / upcoming)
  - `/tmdb/search` (raw TMDB keyword search)
  - `/movie/id/{tmdb_id}` (movie details)
  - `/movie/search` (bundle: details + TF-IDF + genre recs)
  - `/recommend/tfidf` (local TF-IDF recommendations by title)
  - `/recommend/genre` (discover by first genre)
- `app.py` — Streamlit front-end. Provides a searchable UI, suggestions, movie detail view, and displays TF-IDF + genre recommendations. Configured to call the FastAPI backend.
- `movies.ipynb` — Exploration notebook used to prepare the dataset / inspect `movies_metadata.csv`.
- `movies_metadata.csv` — Raw TMDB metadata CSV used to build the local dataset.
- `df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl` — Precomputed artifacts used by the FastAPI app:
  - `df.pkl` — Pandas DataFrame of titles/overviews/genres used for local TF-IDF.
  - `indices.pkl` — Mapping title -> row index (used to look up vectors).
  - `tfidf_matrix.pkl` — Sparse TF-IDF matrix used for cosine similarity calculations.
  - `tfidf.pkl` — Pickled TF-IDF vectorizer (not used directly but included).
- `requirements.txt` — Python dependencies.
- `runtime.txt`, `.python-version`, `.gitignore` — environment metadata / ignore rules.

## How it's organized
Top-level project layout:
```
app.py                 # Streamlit UI
main.py                # FastAPI backend (loads pickles, TMDB wrapper, rec endpoints)
movies.ipynb           # Notebook for data exploration / preprocessing
movies_metadata.csv    # Raw TMDB dataset used to build local DF
df.pkl                 # Pickled DataFrame for TF-IDF
indices.pkl            # title -> index mapping for TF-IDF
tfidf_matrix.pkl       # TF-IDF matrix (sparse)
tfidf.pkl              # TF-IDF vectorizer
requirements.txt       # Python dependencies
runtime.txt             # python runtime (deployment hint)
```

How it fits together:
- Backend (`main.py`) is the authority for movie data and recommendations. On startup it loads the pickled dataset and TF-IDF matrix, and exposes endpoints used by the UI.
- Frontend (`app.py`) is a single-file Streamlit app that calls the backend endpoints to:
  - Search TMDB for suggestions and grid results (`/tmdb/search`)
  - Display movie details (`/movie/id/{tmdb_id}`)
  - Request a recommendation bundle (local TF-IDF + TMDB genre recommendations) via `/movie/search`
- The TF-IDF machinery is entirely local: `tfidf_matrix.pkl` + `indices.pkl` + `df.pkl` are used to compute cosine-similarity scores and then the backend enriches results with TMDB poster metadata via TMDB search.

## Requirements / prerequisites
- Python 3 (see `runtime.txt` / `.python-version` for expected version)
- TMDB API key — required. Provide this as an environment variable `TMDB_API_KEY` (recommended via a `.env` file).
- The pickled artifacts (`df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl`) must be present at the repository root (the FastAPI startup expects those exact paths).

## Quickstart — run locally
1. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate    # macOS / Linux
   # or `venv\Scripts\activate` on Windows
   pip install -r requirements.txt
   ```

2. Add your TMDB API key:
   - Create a `.env` file in the repo root:
     ```
     TMDB_API_KEY=your_tmdb_api_key_here
     ```
   - Or export it in your shell:
     ```bash
     export TMDB_API_KEY=your_tmdb_api_key_here
     ```

   Note: `main.py` raises an error at import/startup if `TMDB_API_KEY` is not set.

3. Ensure the pickles exist (these are required by the backend):
   - `df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, `tfidf.pkl`
   - If you need to rebuild them from `movies_metadata.csv`, use the notebook `movies.ipynb` as a starting point (it contains exploratory code).

4. Run the FastAPI backend:
   ```bash
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```
   The backend will load pickles on startup and expose the endpoints used by the Streamlit app.

5. In another terminal, start the Streamlit UI:
   ```bash
   streamlit run app.py
   ```
   By default the UI expects the API at `http://127.0.0.1:8000`. `app.py` also contains an `API_BASE` config that references a public URL — edit it if needed.

## Endpoints (quick reference)
- GET /health — health check
- GET /home?category=<popular|trending|top_rated|now_playing|upcoming>&limit=<n> — poster cards for home feed
- GET /tmdb/search?query=... — raw TMDB search results
- GET /movie/id/{tmdb_id} — TMDB movie details
- GET /movie/search?query=...&tfidf_top_n=12&genre_limit=12 — bundle: details + TF-IDF recs + genre recs
- GET /recommend/tfidf?title=...&top_n=10 — local TF-IDF title recommendations
- GET /recommend/genre?tmdb_id=... — TMDB genre-based recommendations (discover)

## Data / Repro notes
- The repository includes `movies_metadata.csv` and a Jupyter notebook `movies.ipynb` used to create the DF + TF-IDF artifacts. If you wish to regenerate the pickles:
  - Inspect `movies.ipynb` to see cleaning / TF-IDF vectorization steps.
  - Recompute TF-IDF over movie text fields (title + overview + tagline + genres), create the sparse matrix, and produce `indices.pkl` (title -> index) and `df.pkl` (reduced DataFrame).
  - Save vectorizer to `tfidf.pkl` and matrix to `tfidf_matrix.pkl`.

## Common tasks & tips
- If the Streamlit UI shows "Search failed" or "Could not load details", check that:
  - FastAPI server is running and reachable (default: http://127.0.0.1:8000).
  - `TMDB_API_KEY` is valid and not rate-limited.
  - The pickles loaded successfully (check backend logs; `main.py` verifies `df.pkl` has a `title` column).
- To change the number of TF-IDF recommendations shown, adjust the `tfidf_top_n` parameter when calling `/movie/search` (the Streamlit UI uses `tfidf_top_n=12` by default).

## Next steps / possible improvements
- Add a Dockerfile + docker-compose to run the backend + frontend as services.
- Add a small script to rebuild the pickles from `movies_metadata.csv` (make the preprocessing reproducible).
- Add unit tests for the TF-IDF recommendation functions (e.g., `tfidf_recommend_titles`).

## Try asking
- "Can you add a Dockerfile and docker-compose so I can run the API and Streamlit app with one command?"
- "How can I regenerate the TF-IDF pickles from movies_metadata.csv — can you add a `scripts/build_pickles.py` that the notebook shows?"
- "Can you add unit tests for `tfidf_recommend_titles` and an example of how to mock TMDB API calls in CI?"
