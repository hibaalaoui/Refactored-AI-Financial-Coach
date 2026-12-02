# AI Financial Coach Agent — Refactored Edition 💰

> A hardened, production-oriented fork of the original [AI Financial Coach Agent](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/advanced_ai_agents/multi_agent_apps/ai_financial_coach_agent) built with Google's ADK (Agent Development Kit). All credit for the original architecture and tutorial goes to the [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) project — this fork focuses on making the multi-agent pipeline safer, more reliable, and closer to production-ready.

### 🎓 Original tutorial
This project started from the free step-by-step tutorial: [Build a Multi-Agent Personal Finance Coach](https://www.theunwindai.com/p/build-a-multi-agent-personal-finance-coach).

---

## What this is

The **AI Financial Coach** is a personalized financial advisor powered by a sequential multi-agent pipeline. It analyzes income, expenses, and debts, and returns a full budget breakdown, a savings strategy, and a debt payoff plan.

## Features

- **Multi-Agent Financial Analysis System**
  - Budget Analysis Agent: analyzes spending patterns and recommends optimizations
  - Savings Strategy Agent: creates personalized savings plans and emergency fund strategies
  - Debt Reduction Agent: develops optimized debt payoff strategies using avalanche and snowball methods — **only runs when the user actually reports debts** (see Early Stopping below)

- **Expense Analysis**
  - CSV upload or manual expense entry
  - CSV transaction analysis with date, category, and amount tracking
  - Visual breakdown of spending by category

- **Savings Recommendations**
  - Emergency fund sizing and building strategies
  - Custom savings allocations across different goals
  - Practical automation techniques for consistent saving

- **Debt Management**
  - Multiple debt handling with interest rate optimization
  - Comparison between avalanche and snowball methods
  - Visual debt payoff timeline and interest savings analysis

- **Interactive Visualizations**
  - Pie charts for expense breakdown
  - Bar charts for income vs. expenses
  - Debt comparison graphs

---

## 🔧 What changed — 7 production-readiness improvements

The original prototype ran every agent unconditionally, trusted all input blindly, and left no trace of what happened once a session ended. This fork adds seven targeted improvements, each addressing a specific failure mode:

| # | Improvement | What it fixes |
|---|---|---|
| 1 | **Pydantic input validation** | Raw form/CSV data is now validated (`FinancialInput`, `DebtInput`) before it ever reaches an agent — invalid data (negative amounts, missing fields) is rejected instantly instead of silently producing bad advice |
| 2 | **Strict JSON output contract** | Every agent's prompt now explicitly enforces a JSON-only response with exact field names, preventing malformed output and field-name drift between agents |
| 3 | **Model provider switch** | Agents now run on a provider-agnostic `LiteLlm` wrapper with `temperature=0.2` instead of being hard-wired to Gemini — swap models without touching agent logic |
| 4 | **Early stopping** | The Debt Reduction agent is only added to the pipeline when the user actually reports debts, cutting cost, latency, and the risk of hallucinated advice on empty data |
| 5 | **Retry with exponential backoff** | Transient server errors from the model provider are retried automatically (up to 4 attempts, 5s–30s backoff) instead of crashing the whole analysis |
| 6 | **Execution tracing** | Every agent event is logged (which agent, final or not, a content preview), making a bad result debuggable instead of a black box |
| 7 | **Local history persistence** | Each completed analysis is saved to a lightweight SQLite database (`finance_history.db`), laying the groundwork for trend tracking and audit — wrapped so a database failure never blocks the user's result |

> **Known limitation:** the app still validates the presence of `GOOGLE_API_KEY` at startup (a leftover from the original Gemini-only setup), even though the agents now run on `IFM_API_KEY` via LiteLlm. Both variables are currently required — cleaning this up is on the list.

---

## How to run

1. **Get your API keys**
   Create a `.env` file in the project root with: