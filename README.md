# PartnerGraph

**An AI agent that helps solo founders decide which companies to contact, and why.**

Give PartnerGraph a list of companies. It reads their websites and job posts, finds evidence of what they need, ranks them as possible customers or partners, and drafts an email for you to approve.

Built solo at the Personal Agents Hackathon (tokens&, AWS Builder Loft SF, November 2026).

## The problem

A solo founder has no sales team. Finding the right companies means reading dozens of websites, blogs and job posts, then working out who has a real need and what to say to them.

## The idea

Companies show what they need in public.

- **Customer:** the company shows a problem that your product solves.
- **Partner:** the company serves the same buyers or uses the same tools as you.

## How it works

```mermaid
flowchart LR
    A["Collect<br/>pages + job posts"] --> B["Understand<br/>Gemini"]
    B --> C["Verify<br/>quote check"]
    C --> D["Rank<br/>Python"]
    D --> E["Explain<br/>cognee graph"]
    E --> F["Draft email"]
    F --> G{"You approve"}
    G -- "yes" --> H["Send + log<br/>+ follow-up"]
    G -- "edit" --> F
```

| Step | What happens | File |
|---|---|---|
| Collect | Fetches the listed pages, plus up to 2 job posts per company from the Greenhouse or Ashby API | `crawl.py` |
| Understand | Gemini turns page text into a structured profile: problems, segments, tools and quotes | `extract.py` |
| Verify | Code drops any quote that is not on the page word for word | `extract.py` |
| Rank | Python calculates a customer score and a partner score | `score.py` |
| Explain | cognee builds a knowledge graph from each profile and explains the match, with Gemini as a fallback | `explain.py` |
| Act | A Streamlit app shows the ranking, evidence and email draft. Approving it sends the email, logs it, and schedules one automatic follow-up | `app.py`, `actions.py` |

## Design decisions

- **The LLM reads, and code decides.** Gemini extracts information. Python sets every score, so the same profiles always give the same ranking.
- **Quotes are verified.** Each signal keeps its exact quote and source link, which guards against invented evidence.
- **One shared list of problems.** Your company is read first, and its problems become the list every other company is mapped to. "ETL failures" and "pipeline reliability" can then match as the same problem.
- **A person approves the outreach.** You can edit every draft before it goes out.

## Scoring

**Customer score (0 to 100):** each matching quote earns points by source: job post 3, blog 2, product or home page 1, integrations page 1. 15 points gives a full score. Job posts count most because hiring suggests a company is spending money on the problem.

**Partner score (0 to 100):** an integration between the two companies earns 40, shared customer segments up to 30, and shared tools up to 30.

## Tech stack

Python 3.11, Gemini (litellm), cognee Cloud, Pydantic, BeautifulSoup, REST APIs, Streamlit, APScheduler, SQLite, Gmail SMTP

## Run it

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file:

```
COGNEE_SERVICE_URL=
COGNEE_API_KEY=
GEMINI_API_KEY=
EXTRACT_MODEL=gemini/gemini-3.5-flash
MY_COMPANY_KEY=partnergraph
GMAIL_USER=
GMAIL_APP_PASSWORD=
# all emails go to this inbox, so you can try it safely
DEMO_TO_EMAIL=
```

Create `data/seeds.json` with your company and the companies to research. Your company's key must match `MY_COMPANY_KEY`. `greenhouse` and `ashby` are optional job board names.

```json
{
  "partnergraph": {
    "name": "PartnerGraph",
    "home": "https://your-site.example",
    "urls": ["https://your-site.example", "https://your-site.example/product"]
  },
  "target": {
    "name": "Target Company",
    "home": "https://target.example",
    "urls": ["https://target.example", "https://target.example/blog"],
    "greenhouse": "target-board-name"
  }
}
```

Then run:

```bash
python crawl.py
python run_pipeline.py --refresh
streamlit run app.py
```

## Roadmap

- LangGraph research agent that chooses which pages to read
- Second LLM check that separates customers from competitors
- Evaluation on a hand-labeled set of companies
- One shared graph across companies to find partners through common customers

## Author

[Vaibhavi Phalle](https://github.com/VaibhaviPhalle), backend engineer
