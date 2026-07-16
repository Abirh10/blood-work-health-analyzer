# Blood Work Health Analyzer

An LLM-powered assistant that reads a raw blood work report and turns it into a
plain-language health summary and a practical Indian diet plan.

It uses a two-stage prompt chain on top of Groq's `llama-3.1-8b-instant`:

1. **Extraction** — parses every test value out of the report and flags it as
   `HIGH`, `LOW`, or `NORMAL` against the reference range printed in the report.
2. **Summary + diet plan** — turns the flagged values into a short, non-technical
   health summary and a two-part Indian diet plan (foods to avoid / foods to eat more of).

## Contents

- [`blood_worj_analysis.ipynb`](blood_worj_analysis.ipynb) — notebook walkthrough of the
  two-stage prompt chain using the sample report below.
- [`blood_work.txt`](blood_work.txt) — a sample blood work report (CBC, lipid panel,
  metabolic panel) used as test input.
- [`streamlit-app/app.py`](streamlit-app/app.py) — a Streamlit UI where you paste in any
  report and get the health summary + diet plan side by side.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your GROQ_API_KEY
```

Get a free Groq API key at [console.groq.com](https://console.groq.com/keys).

## Usage

**Notebook**

```bash
jupyter notebook blood_worj_analysis.ipynb
```

**Streamlit app**

```bash
cd streamlit-app
streamlit run app.py
```

Paste a blood work report into the left panel and click **Analyze** — the health
summary and diet plan will stream into the panels on the right.

## Notes

- The sample report in `blood_work.txt` is synthetic data for demonstration only.
- This is an educational project, not a substitute for professional medical advice.
