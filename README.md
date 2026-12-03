# Product-Recommendation-Engine

Product-Recommendation-Engine is a Flask-based product recommendation web app that combines collaborative filtering, content-based similarity, and popularity fallback in one project.

It includes:
- Personalized recommendations for known users.
- Cold-start recommendations for guest users based on selected products.
- Similar product lookup.
- Model evaluation endpoint using a temporal split.
- Single-page UI for exploring all flows.

## Features

- `SVD` matrix factorization recommender.
- `User-Based CF` recommender using user-user cosine similarity.
- `Item-Based CF` recommender using item-item cosine similarity.
- `Hybrid` recommender that blends SVD and Item-CF scores.
- `Content-Based` similar-item lookup using category, brand, and normalized price.
- `Trending` model using weighted interactions from recent 90-day activity.
- Guest cold-start recommendations from a product basket plus interaction intent.
- Evaluation pipeline with Precision@5 on a temporal 80/20 split.

## Tech Stack

- Python
- Flask
- pandas
- numpy
- scikit-learn
- scipy
- HTML/CSS/Vanilla JavaScript

## How It Works

1. Load and clean interaction data.
2. Build engagement score per interaction.
3. Aggregate to a user-item matrix.
4. Train all recommendation models.
5. Serve predictions through Flask APIs.

Engagement score formula used in `recommender.py`:

```text
engagement_score = interaction_score
                 + 0.5 * rating
                 + 0.3 * (purchase * scroll_depth_pct / 100)
                 - 1.5 * returned
```

Interaction weights:
- `view`: 1
- `wishlist`: 2
- `add_to_cart`: 3
- `purchase`: 5

## Setup

### 1. Clone and enter project

```bash
git clone https://github.com/Mark007-R/Product-Recommendation-Engine.git
cd Product-Recommendation-Engine
```

### 2. Create and activate virtual environment (recommended)

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify dataset path

Make sure this file exists:

```text
data/product_recommendation_dataset_v2.csv
```

### 5. Run the app

```bash
python app.py
```

Open:

```text
http://localhost:5000
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/recommend?user_id=U00192&algo=hybrid&top_n=6` | Recommendations for a known user; `algo` is `hybrid`, `svd`, `user_cf` or `item_cf` |
| GET | `/api/similar?product_id=P101&top_n=5` | Content-based similar products |
| GET | `/api/trending?top_n=6` | Trending products (last 90 days) |
| POST | `/api/guest_recommend` | Cold-start picks from a basket: `{"products": [{"product_id": "P101", "interaction": "add_to_cart"}], "top_n": 6}` |
| GET | `/api/history/<user_id>` | A user's recent interactions |
| GET | `/api/catalogue` | Product catalogue |
| GET | `/api/stats` | Dataset statistics |
| GET | `/api/evaluate` | Precision@5 per model on the temporal 80/20 split |
