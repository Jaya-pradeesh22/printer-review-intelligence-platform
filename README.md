# PRIP: Printer Review Intelligence Platform



PRIP collects HP printer reviews from Amazon.in and HP.com, labels each review with a **sentiment** and an **issue category** using local AI models, stores everything in PostgreSQL, and shows the results in a role-based Streamlit dashboard. The dashboard includes an AI assistant that answers questions about the reviews.

Everything runs locally. No review data is sent to an external AI service.



## Features

- **Review collection:** Selenium scrapers for Amazon.in and HP.com, with a manual login or captcha step when the site asks for one.
- **AI classification:** every review gets an issue category (embedding similarity) and a sentiment (star-rating rules, with a local LLM for 3-star reviews).
- **Multilingual:** category matching uses a multilingual embedding model, so reviews in languages other than English can be classified.
- **Executive Dashboard:** KPI cards, issue chart by category, sentiment donut, per-product feedback cards, trending issues, and drill-down tables with filters.
- **QA and Topic Insights:** on-demand analysis of complaint areas and strengths for each category, written by a local LLM.
- **AI Review Assistant:** chat over the reviews with suggested questions, streamed answers, follow-up memory, and a list of the source reviews used.
- **Admin Console:** launch the scrape and classify steps, add new printer models, edit or delete reviews, bulk re-classify, hide models from regular users, and view an audit log.
- **Roles:** an Admin role with all tools and a User role with read-only dashboards.

## How it works

```mermaid
flowchart TD
    S["Amazon.in and HP.com"] --> SC["Scrapers (Selenium)"]
    PJ["products.json"] --> SC
    SC --> J["Raw scraped JSON"]
    J --> CP["Classify and post scripts"]
    CP <--> OL["Ollama (phi3)"]
    CP --> API["FastAPI backend"]
    API <--> DB[("PostgreSQL")]
    API <--> UI["Streamlit dashboard"]
    OL --> UI
```

1. An admin adds a printer model (name and reviews-page URL) in the Admin Console. It is saved to `scraper/products.json`.
2. **Step 1, scrape:** the scraper collects reviews into a JSON file.
3. **Step 2, classify and post:** each review is classified and sent to the backend, which stores it in PostgreSQL. Reviews are de-duplicated on `(source, review_id)`.
4. The dashboard reads the data from the API and refreshes its cache every 30 seconds.

### Classification

| Part | Method |
|------|--------|
| Category | The review text is embedded with `paraphrase-multilingual-MiniLM-L12-v2` and compared with anchor keywords for each category. |
| Fallback | If no category scores at least 0.35, the review becomes **General / No Issue** (1-2 or 4-5 stars) or **Others / Unclear** (2 words or fewer, or 3 stars). |
| Sentiment | 4-5 stars is positive and 1-2 stars is negative. 3-star reviews are read by `phi3` through Ollama, with a safe fallback if Ollama is not running. |

Categories: Connectivity, Print Quality, Reliability, Setup & Install, App & Software, Ink & Cost, Speed, Support.

## Tech stack

| Layer | Technology |
|-------|------------|
| Dashboard | Streamlit, Plotly, pandas |
| Backend | FastAPI, Uvicorn, SQLAlchemy |
| Database | PostgreSQL |
| Scraping | Selenium, Chrome WebDriver |
| Category AI | sentence-transformers |
| Language AI | Ollama with `phi3` |

## Project structure

```
printer-review-intelligence-platform/
├── backend/
│   ├── app/
│   │   ├── api/            REST routers (reviews, highlights, admin, analytics, insights)
│   │   ├── database/       engine, Base, SessionLocal
│   │   ├── models/         SQLAlchemy models (raw_review, audit_log, ...)
│   │   ├── schemas/        request and response schemas
│   │   ├── services/       ai_classifier.py, ollama_client.py, other services
│   │   └── main.py         app entry point, router registration
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── dashboard.py        Streamlit app (all tabs)
│   └── model_visibility.json
└── scraper/
    ├── products.json       product list used by the scrapers and the Admin Console
    ├── amazon_reviews_scraper.py   → amazon_reviews_to_highlights.py
    ├── hp_reviews_scraper.py       → hp_reviews_to_highlights.py
    └── ai_classifier.py, ollama_client.py
```

## Getting started

### Prerequisites

- Python 3.12
- PostgreSQL, running locally
- [Ollama](https://ollama.com) with the `phi3` model
- Google Chrome (the scrapers use Selenium)

### 1. Clone

```bash
git clone https://github.com/Jaya-pradeesh22/printer-review-intelligence-platform.git
cd printer-review-intelligence-platform
```

### 2. Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Windows. On macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in the values it lists (database connection and similar settings). Then start the API:

```bash
uvicorn app.main:app --reload
```

The API runs on http://localhost:8000 and creates its tables on first start. Interactive docs are at http://localhost:8000/docs.

The first classification downloads the multilingual embedding model, which can take a few minutes.

### 3. Ollama

```bash
ollama pull phi3
ollama serve
```

Ollama listens on http://localhost:11434. It is needed for 3-star sentiment, QA insights and the AI assistant. The dashboard charts only need the backend and the database.

### 4. Dashboard

```bash
cd frontend
python -m venv venv
venv\Scripts\activate
pip install streamlit pandas plotly requests
streamlit run dashboard.py
```

Open http://localhost:8501.

### 5. Scrapers

The scrapers use their own environment:

```bash
cd scraper
python -m venv venv
venv\Scripts\activate
pip install selenium requests sentence-transformers
```

Install any other package the scraper scripts import. You normally start the scrapers from the **Admin Console** tab, which opens each one in a new terminal window. That launcher currently targets Windows.

## Usage

### Sign in

The dashboard has two roles, **admin** and **user**. The credentials are defined in `frontend/dashboard.py`. Change them before sharing the app with anyone else.

### Add a new printer model

1. Open **Admin Console** → **Add a New Product**. Choose the source, enter the exact model name, and paste the reviews-page URL.
2. Pick the model in the pipeline for that source and launch **Step 1: Scrape**. Complete any login or captcha in the terminal window that opens, then press Enter.
3. When the scrape finishes, launch **Step 2: Classify & Post**.
4. Click **Refresh Data** in the sidebar and select the model in the dashboard filter.

> **Amazon URLs:** use the dedicated reviews page, `https://www.amazon.in/product-reviews/<ASIN>`. A normal product page (`/dp/<ASIN>`) lays reviews out differently and the scraper returns empty review text.
>
> **HP.com URLs:** use the product page URL that ends in `#review-section`.

### Fix or re-run classification

In the sidebar, **Manage / Edit Reviews** changes a single review's category or sentiment, and **Bulk Re-classify** re-runs the classifier for one model or for all models. Every admin action is recorded in the **Audit Log**.

## API overview

| Method and path | Purpose |
|-----------------|---------|
| `GET, POST /raw-reviews` | Read or add reviews |
| `GET /raw-reviews/summary` | Review summary |
| `PATCH, DELETE /raw-reviews/{id}` | Edit or delete a review (admin) |
| `POST /raw-reviews/bulk-reclassify` | Re-run classification on a list of review ids (admin) |
| `GET /audit-log` | Recent admin actions |
| `GET, POST /highlights` | Aggregated mention counts per model and category |

## Known limitations

- Reviews written in non-Latin scripts can arrive as `?` characters, so they cannot be classified yet.
- The classifier lives in two copies (`scraper/` and `backend/app/services/`) and the copies must be kept in sync.
- The AI assistant finds reviews by keyword match, so it can miss synonyms.
- Each review gets a single category, so a review that mentions several problems is labelled with only one.
- Dashboard login credentials are stored in the source file.
- Ollama runs on CPU by default, so answers can take a while on modest hardware.

## Roadmap

- Chart showing the number of negative reviews per category, with a percentage toggle and plain-language category explanations
- Semantic search for the AI assistant and multi-label categories
- One shared classifier module for the scraper and the backend
- Fully automated scraping for handoff: product URLs in the database, backend-triggered scraping, headless browser and a single background job

## Responsible use

This project reads public review pages for internal analysis. Check and follow the terms of use of each site you scrape.

## Author

Built by [JP](https://github.com/Jaya-pradeesh22).
