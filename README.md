# SteamNoodles – Automated Restaurant Feedback (Jupyter Edition)

**Name:** Samadhi Talagala  
**University:** University of Moratuwa  
**Year:** 3rd Year

## Summary of Approach

This project implements two Jupyter notebook agents to automate restaurant feedback management using Google Gemini AI:

**Agent 1 — Customer Feedback Response (Notebook)**: Takes one review, classifies sentiment (positive/neutral/negative), and generates a short, polite, brand-aware reply.

**Agent 2 — Sentiment Visualization (Notebook)**: Takes a natural-language date range (e.g., "last 90 days", "2024-06 to 2024-10") and plots daily/monthly counts by sentiment (auto-detected).

I'm planning to implement this as a production-ready implementation.

## Instructions to Test Both Agents

## 1) Setup

### Prerequisites

- Python 3.10+
- Google Gemini API key (AI Studio)

### Create a Python environment

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### Install dependencies
```bash
pip install -U pip
pip install -r requirements.txt
```

**Minimal requirements.txt**
```
langchain>=0.2.6
langchain-google-genai>=2.1.0
google-generativeai>=0.8.0
python-dotenv>=1.0.1
pandas>=2.2.2
matplotlib>=3.9.0
```

### Configure secrets

Create `.env` in the project root:
```
GEMINI_API_KEY=your_gemini_api_key_here
```

## 2) Data

**Data Source:** [European Restaurant Reviews](https://www.kaggle.com/datasets/gorororororo23/european-restaurant-reviews) from Kaggle

For this demo, the original dataset was preprocessed by:
- Dropping the `Country` and `Restaurant Name` columns to create a generic restaurant feedback dataset
- Retaining the core review data for sentiment analysis and visualization

**Required Columns (case-sensitive):**
- `Sentiment`: positive / negative (and optionally neutral)
- `Review Date`: parseable date (daily like 2025-08-17 or monthly like 2025-08)
- `Review`: free-text (optional for plotting; helpful for Agent 1 demo)

If your path/name differs, update the `CSV_PATH` (or the load cell) inside the notebook.

## 3) Run notebooks ("Run All", then give your input)

Launch Jupyter:
```bash
jupyter lab
# or
jupyter notebook
```

You'll see two notebooks in `notebooks/`:

### 01_feedback_agent.ipynb (Agent 1)

**Steps:**
1. Open the notebook → Run All.
2. In the input cell near the bottom, paste a review (plain text) and run that cell.
3. **Output:** A strict JSON dict with sentiment and reply.

**Tip:** The reply mentions your brand name once and is <= ~100 words.

### 02_sentiment_viz_agent.ipynb (Agent 2)

**Steps:**
1. Open the notebook → confirm `CSV_PATH="../dataset/cleaned/European_Restaurant_Reviews_Cleaned.csv"` (or change it) → Run All.
2. In the input cell near the bottom, type a date prompt (e.g., "last 90 days") and run that cell.
3. **Output:** A saved plot image in `outputs/` and a small preview table of counts.

## 4) Sample prompts & expected outputs

### Agent 1 — Customer Feedback Response (input → JSON)

**Demo inputs**

*Positive:*
```
Absolutely loved the ramen! Friendly staff and super quick service.
```

*Neutral/mixed:*
```
Portion was generous, but the soup was a bit too salty for me.
```

*Negative:*
```
The noodles were cold and we waited 30 minutes.
```

**Expected JSON (example)**
```json
{
  "sentiment": "negative",
  "reply": "We're sorry about your experience at SteamNoodles. Thank you for telling us about the cold noodles—this isn't our standard. Please DM us so we can make it right.",
}
```

### Agent 2 — Sentiment Visualization (input → image + preview)

**Demo inputs**
- `2024-06 to 2024-10`
- `Show me the sentiment analysis from 2014 to 2020`

**Expected behavior**
- Saves a figure like: `outputs/sentiment_2025-06-01_to_2025-08-31.png`

*(If your dataset is monthly-only, the x-axis will be monthly buckets.)*
