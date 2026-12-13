# MarketMind AI — Intelligent Marketing Budget Optimization Agent

MarketMind AI is a full-stack, evidence-driven marketing budget optimization platform designed to help an agency manage and optimize advertising budgets across 30+ clients with heterogeneous business objectives, secondary metric constraints, creative variants, and regional markets.

---

## Key Features

- **Multi-Dataset Ingestion & Schema Mapper** (`CSV` / `Excel`): Upload single flat tables or separate client briefs, ad performance, and creative metadata files; automatically detect relationships, missing values, duplicates, and invalid records; interactively map differing column names.
- **Deterministic KPI & Anomaly Engine**: Computes CTR, CVR, CPC, CPA, Cost per Fulfilled Order, Return Rate, and ROAS in deterministic Python (`Pandas`/`NumPy`), flags high-click/low-conversion click traps, and isolates insufficient-evidence records.
- **Creative Intelligence**: Compares creative versions (`headline`, `copy_text`, `format`, `cta`) using two-proportion Z-tests (`p < 0.05` + minimum sample gating) and never declares a winner without statistical proof.
- **8-Tool AI Budget Optimizer (`SciPy` HiGHS LP + Optional LLM Reasoning)**:
  1. `retrieve_client_briefs`
  2. `retrieve_campaign_performance`
  3. `compare_advertisements`
  4. `inspect_creative_versions`
  5. `compare_markets`
  6. `calculate_performance_metrics`
  7. `optimize_budget_allocation`
  8. `validate_recommendations`
  - Optimizes each client's primary objective under strict budget ceilings and linearized ratio constraints (`CPA <= L`, `return_rate <= L`, `ROAS >= L`, `cost_per_fulfilled_order <= L`, etc.) with piecewise diminishing-returns caps and explicit `unallocated_budget` reserves.
  - Works seamlessly **with or without an LLM API key** (`deterministic-fallback` mode).
- **Non-Destructive What-If Simulator**: Adjust budgets, secondary guardrails, and target markets to compare scenarios against baseline without altering persisted SQLite recommendations.
- **Independent Evaluator & Pytest Suite**: Independently re-verifies data integrity, math accuracy, constraint compliance, budget conservation, unsupported-spend gating, and explanation grounding before unlocking CSV export.
- **Validated CSV Export**: Outputs agency-wide or per-client CSV files matching the required schema.

---

## Architecture

- **Frontend**: React 18, TypeScript, Tailwind CSS v4, Recharts, Lucide Icons (`frontend/`)
- **Backend**: Python, FastAPI, SQLite, Pandas, NumPy, SciPy (HiGHS LP), LangGraph/LangChain (`backend/`)

---

## Setup Instructions

### 1. Environment Configuration

Copy `.env.example` to `.env` in the repository root and optionally configure your LLM key:

```bash
cp .env.example .env
```

If `LLM_API_KEY` is left empty, MarketMind AI runs in deterministic evidence-reasoning mode.

### 2. Backend Setup (FastAPI)

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Run the automated Pytest suite:

```powershell
.\.venv\Scripts\python.exe -m pytest tests -v
```

### 3. Frontend Setup (React + Vite)

```powershell
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` in your browser. Use **Upload Dataset** to import your own CSV/Excel datasets (or click **Load 30-Client Sample Dataset** to inspect the 30-client agency benchmark), run **AI Budget Optimizer**, inspect **Evaluator**, and download the validated CSV in **Export CSV**.
