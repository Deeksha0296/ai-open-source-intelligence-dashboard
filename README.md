# 🤖 AI Open Source Intelligence Dashboard : 2026

An end-to-end data analytics project analyzing 24,664 GitHub repositories across AI, ML, Agent, RAG, and LLM ecosystems to uncover which frameworks are gaining real-world adoption and which seemingly popular projects are losing momentum or becoming inactive.


## 📌 Project Overview

With AI tooling evolving rapidly in 2026, this project answers a real, current question:  
Which AI frameworks and tools are genuinely being adopted and which popular repositories are at risk of being stale or abandoned?

Using a dataset of public, non-forked GitHub repositories (data current to July 2026), I built a complete analytics pipeline from raw data to an interactive dashboard.

## 🛠️ Tools & Tech Stack

- Python (pandas) : data cleaning, transformation, and relational modeling
- SQL (MySQL) : data storage, joins, and query-based analysis
- Power BI : interactive two-page dashboard and visualization
- Excel : supplementary summary views


## 🧹 Data Cleaning Highlights

- Handled missing values (e.g. ~7.7% missing `language` entries, filled as "Unknown")
- Standardized inconsistent column naming/casing across 41 raw columns
- Removed irrelevant columns (`homepage`)
- Normalized 17 flat binary "uses_" columns (uses_langchain, uses_rag, uses_openai, etc.) into a clean relational table (`repo_frameworks`) using `pandas.melt()` — enabling proper many-to-many framework analysis instead of flat filtering

## 📊 Key Findings

1. AI/ML General and Agent categories lead in repo volume (4,643 and 4,293 repos respectively)
2. Audio/Speech and Agent repos have the highest average popularity (1,953 and 1,915 avg stars)
3. 51.67% of all tracked repos are inactive popularity does not guarantee active maintenance
4. OpenAI and RAG integrations are the most commonly adopted frameworks across the ecosystem
5. Repo creation accelerated sharply from 2023 onward, coinciding with the broader generative AI boom
6. Only 23.19% of repos are actively maintained, despite high star counts across many projects
7. 78.54% of tracked repos are still in an "Early Stage" of project maturity t : The AI open-source ecosystem is young and still evolving
