# Pickedn – System Architecture

Pickedn is built as a lightweight, scalable web application designed to query, analyze, and track brand visibility across multiple LLM providers.

## Tech Stack
* **Frontend & Hosting:** Next.js / React deployed on Vercel
* **Backend & Database:** Supabase (PostgreSQL, Auth, Edge Functions)
* **AI Orchestration & Development:** Built using Claude Code; integrates multiple LLM APIs for visibility sampling
* **Data Processing:** Automated prompt execution and response parsing pipelines

## How It Works (High-Level)
1. **Prompt Generation:** Based on a brand's niche and product catalog, the system generates realistic buyer-intent queries.
2. **Multi-Model Sampling:** Queries are executed across major AI assistants to capture current recommendation patterns.
3. **Entity & Sentiment Extraction:** Responses are parsed to detect brand mentions, competitor positioning, and recommendation context.
4. **Actionable Reporting:** Results are aggregated in Supabase and presented in a clean dashboard with concrete steps to improve AI visibility.

## Security & Privacy
* The core codebase remains private to protect proprietary scoring algorithms and prompt pipelines.
* User data and API keys are isolated and encrypted via Supabase Row-Level Security (RLS).
