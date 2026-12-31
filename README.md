# IssueProof
Evidence-backed triage for open-source issues.

## What works
- Fetches a GitHub issue
- Checks for missing details (keyword rules)
- Searches for related pages with Tavily
- Writes a draft reply for the maintainer to edit

## In progress
- AI analysis with Nebius (waiting for credits)

## Run
pip install -r requirements.txt
Add TAVILY_API_KEY, NEBIUS_API_KEY and NEBIUS_MODEL to a .env file
python -m streamlit run app.py

## Limits
Nothing is reproduced or verified. No code from issues is run.