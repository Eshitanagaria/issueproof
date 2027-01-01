# IssueProof
Evidence-backed triage for open-source issues.
Built for Hack the New Year 2027, Challenge 3: "Works on My Machine".

**Live app:** [Click here](https://issueproof.streamlit.app/)

## Features
- Paste a GitHub issue link to load the report
- Checklist of details detected or not detected (keyword rules)
- Editable draft reply for bug reports and feature requests
- Similar issues from GitHub search
- Related web pages from Tavily
- Draft pull requests: the repo fills in from the link, pick a file, edit it,
  review the diff and open a draft PR (password protected)

## Nebius integration
Written to use a model on Nebius Token Factory to analyze the issue with the
Tavily results and to suggest a code fix for human review. Not yet tested with
live credits. Without a key, the app shows a clearly labelled mock.

## Run locally
    pip install -r requirements.txt
    python -m streamlit run app.py

Settings in `.env`:

    TAVILY_API_KEY=
    GITHUB_TOKEN=      # Contents and Pull requests: read and write
    PR_PASSWORD=
    NEBIUS_API_KEY=    # optional
    NEBIUS_MODEL=      # optional

## Limits
Checks and searches can be wrong or miss things. No code from issues is run.
Draft pull requests are not tested and are never merged by the app.

