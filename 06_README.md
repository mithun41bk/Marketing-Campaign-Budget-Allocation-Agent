# Marketing Campaign Budget Allocation Agent

An intelligent marketing budget allocation system that analyses campaign performance, evaluates marketing requests, inspects creative assets, and recommends how to distribute advertising budgets across multiple channels.

The project is designed to support marketing budget decisions using historical campaign evidence, business constraints, and measurable outcomes rather than allocating budgets based only on clicks or impressions.

## Project Overview

Marketing teams often face a common challenge: deciding which campaigns deserve more budget.

One advertisement may generate more clicks, while another may generate more fulfilled orders or revenue. Allocating budgets based on a single metric can lead to inefficient spending.

The **Marketing Campaign Budget Allocation Agent** addresses this challenge by combining historical performance analysis, multimodal creative inspection, deterministic budget optimization, and automated evaluation.

### Project Dataset

- **30 marketing campaigns**
- **500 marketing budget review requests**
- Multiple advertising channels
- Campaign briefs and creative assets
- Historical performance data stored in SQLite databases
- Image and video assets for creative inspection

## Key Features

### 1. Historical Performance Analysis

The agent retrieves campaign performance evidence from SQLite databases.

It analyses relevant campaign metrics, including:

- Impressions
- Clicks
- Conversions
- Fulfilled orders
- Advertising spend
- Cost per outcome
- Revenue and net value

The retrieval process follows an `as_of` date cutoff.

Only records satisfying:

`reported_on <= as_of`

are considered during a budget review.

This prevents the agent from using future information when evaluating historical requests.

Unsettled outcomes are treated as pending rather than being incorrectly counted as confirmed results.

### 2. Multimodal Creative Inspection

The system supports creative asset inspection using vision-capable language models.

It can process:

- Campaign briefs
- Marketing copy
- Creative images
- Video frames

Supported model providers:

- Google Gemini
- OpenAI
- Anthropic

Creative inspection helps provide additional context about campaign materials alongside historical performance data.

A disk-based cache is used to reduce repeated processing of creative assets.

### 3. Budget Allocation Optimization

The allocation engine uses deterministic optimization logic to distribute budgets according to the selected business objective.

Supported optimization objectives:

| Objective | Purpose |
|---|---|
| `cost_per_outcome` | Prioritize campaigns based on cost efficiency |
| `net_value` | Prioritize campaigns based on net business value |
| `max_confirmed_outcomes` | Maximize confirmed campaign outcomes |

The allocation process considers:

- Campaign eligibility
- Secondary performance limits
- Budget scope restrictions
- Advertising limits
- Available budget
- Campaign constraints

If a budget cannot be allocated within the supported constraints, the remaining amount is kept unallocated instead of forcing an invalid allocation.

### 4. Budget Review and Comparison

The agent evaluates marketing budget requests and generates allocation recommendations.

It also supports:

- Comparing alternative allocation strategies
- Evaluating different optimization objectives
- Reviewing campaign-level recommendations
- Generating allocation proposals

### 5. Automated Evaluation

The project includes an evaluation framework to validate allocation decisions.

The evaluation checks:

- Historical data cutoff compliance
- Campaign eligibility
- Budget constraints
- Allocation calculations
- Budget consistency

**Current evaluation result: 500/500 test cases passed.**

Refer to `code/evaluation/evaluation.md` for the evaluation results.

### 6. Budget Review Desk

The project includes a browser-based interface for reviewing campaign budget recommendations.

Local application:

`http://127.0.0.1:8080`

The interface allows users to:

- Browse marketing budget requests
- Review campaign recommendations
- Inspect allocation results
- View associated creative assets
- Run evaluation workflows

---

## Project Architecture

```text
marketing-campaign-budget-agent/
│
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── output.csv
│
├── code/
│   ├── main.py
│   ├── server.py
│   ├── README.md
│   │
│   ├── evaluation/
│   │   ├── main.py
│   │   ├── evaluation.md
│   │   └── usage_report.md
│   │
│   ├── frontend/
│   │   ├── index.html
│   │   ├── styles.css
│   │   └── app.js
│   │
│   └── tools/
│       ├── db.py
│       ├── llm_client.py
│       └── metrics.py
│
└── dataset/
    ├── marketing_requests.csv
    ├── sample_marketing_requests.csv
    ├── sample_output.csv
    │
    ├── campaign_briefs/
    │
    └── media/
```

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Data Processing | CSV, SQLite |
| Database | SQLite |
| Language Models | Gemini, OpenAI, Anthropic |
| Creative Inspection | Vision-capable language models |
| Backend | Python HTTP server |
| Frontend | HTML, CSS, JavaScript |
| Optimization | Deterministic constraint-based allocation |
| Evaluation | Python |

## Installation and Setup

### Requirements

- Python 3.9 or above
- Git
- A modern web browser
- FFmpeg (optional, for video processing workflows)

The core application uses Python's standard library.

### 1. Clone the Repository

```bash
git clone https://github.com/mithun41bk/marketing-campaign-budget-agent.git
```

Navigate into the project:

```bash
cd marketing-campaign-budget-agent
```

### 2. Configure Environment Variables

Create a local `.env` file in the project root.

Use `.env.example` as the configuration reference.

Add your preferred model provider API key:

```env
GEMINI_API_KEY=your_gemini_api_key

# Optional providers
# OPENAI_API_KEY=your_openai_api_key
# ANTHROPIC_API_KEY=your_anthropic_api_key

# Optional model configuration
# AGENT_MODEL=gemini-3.5-flash-lite
```

Keep your actual API keys private. The `.env` file should not be committed to GitHub.

The system can also use its deterministic processing workflow without a configured model API key.

### 3. Run the Agent

From the project root:

```bash
python code/main.py
```

### 4. Run the Evaluation

```bash
python code/evaluation/main.py
```

The evaluation workflow checks the allocation results against the defined business and data constraints.

### 5. Start the Budget Review Desk

```bash
python code/server.py --port 8080
```

Open the following address in your browser:

```text
http://127.0.0.1:8080
```

---

## Project Outputs

The project generates and maintains the following outputs:

| Output | Description |
|---|---|
| `output.csv` | Budget allocation results |
| `code/evaluation/evaluation.md` | Evaluation results |
| `code/evaluation/usage_report.md` | Usage and execution report |
| Budget Review Desk | Browser-based review interface |

## Evaluation Results

The evaluation framework currently reports:

| Evaluation Metric | Result |
|---|---:|
| Total Test Cases | 500 |
| Passed | 500 |
| Failed | 0 |
| Pass Rate | 100% |

These results represent the current project's evaluation dataset and implemented validation checks.

## Design Principles

The project follows several important principles:

1. **Evidence-based decisions:** Use historical campaign performance rather than assumptions.
2. **Time-aware retrieval:** Prevent future data from influencing historical decisions.
3. **Business objective alignment:** Support different optimization objectives.
4. **Constraint-aware allocation:** Respect campaign eligibility and budget limits.
5. **Transparent recommendations:** Keep allocation decisions inspectable.
6. **Deterministic validation:** Validate budget calculations and business constraints independently of language-model output.

## Future Improvements

Potential areas for further development include:

- Integration with live advertising platforms.
- Real-time campaign performance ingestion.
- Advanced budget forecasting.
- Reinforcement learning for sequential budget optimization.
- Multi-agent collaboration for campaign research and allocation.
- Automated campaign monitoring and budget adjustment.
- Advanced ROI and customer lifetime value analysis.

## License

This project is distributed under the license included in the repository.
