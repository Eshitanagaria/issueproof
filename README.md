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

## Nebius integration
A model on Nebius Token Factory takes the issue text and Tavily results, then
returns stated facts, missing details, related links, a suggested label and a
draft reply. The code is in app.py. Until credits are available, the app shows
a clearly labelled mock response.
