# Supply Chain Analytics: Demand Forecasting, Inventory Optimization & Agentic AI

*An end-to-end retail analytics case study combining demand forecasting, operations research and Agentic AI for inventory decision support.*

**Author:** Vanessa Donato  
**Data:** 180,519 order lines · 53 original columns  
**Tools:** Python · Google Colab · Pandas · NumPy · Statsmodels · PuLP · MLflow · Matplotlib · Seaborn · LangChain · LangGraph · Gemini API · LangSmith  
**Methods:** EDA · Demand Forecasting · Walk-Forward Validation · Integer Linear Programming · Monte Carlo Simulation · RFM Segmentation · Profitability Analysis · LLM Response Evaluation · Tool Calling · Agent Orchestration · Dynamic What-if Analysis · Agent Evaluation · LLM Observability

**[AI Agent Notebook](notebooks/supply_chain_ai_agent.ipynb)** · **[Original Analysis: Available Upon Request](notebooks/NOTEBOOK_ACCESS.md)**  
🇧🇷 **[Leia este projeto em português](README_PT.md)**

---

## Key Results

| Area | Result | Business relevance |
|---|---|---|
| Demand Forecasting | **7.4% WAPE** | Selected product-level forecasts compared with a **9.9%** Naive benchmark |
| Inventory Optimization | **50.2% potential savings** | Simulated replenishment cost reduced from **$6,538.60** to **$3,253.50** |
| Inventory Allocation | **120 transfers + 65 purchases** | Proposed response to **185 shortage units** in a simulated scenario |
| Demand Risk | **91.3%** | Share of Monte Carlo scenarios with at least one shortage |
| Customer Retention | **77.1% of revenue** | Revenue contributed by Champions and At-Risk High Value customers |
| Financial Leakage | **$1.26M in gross losses** | Negative profit across **18.6%** of completed-order lines |
| Agentic AI | **4 analytical tools** | Natural language access to forecasts, stock balances, optimization and risk simulation |
| Agent Evaluation | **5/5 tests passed** | Each automated check: tool selection, parameters and execution handling |

*Important: Inventory quantities, replenishment costs, savings, and risk scenarios are simulated. Customer and profitability findings describe historical transactions. The selected forecasting approach was assessed on the same 20-week period used for model selection, so its reported accuracy may be optimistic.*

---

## Business Context

Retail supply chains must balance demand, product availability, transportation costs, and replenishment decisions across markets. Purchasing more inventory can solve local shortages, but it may also create unnecessary costs when other locations hold excess stock.

Using the DataCo Smart Supply Chain dataset, this project examines how analytical methods can support these decisions. **Inventory optimization is the main business problem**; customer retention and profitability are complementary areas of investigation.

The AI agent extends the inventory planning workflow by enabling natural language queries and dynamic scenario analysis using the existing analytical models.

### Three Business Questions

1. **Inventory Planning:** How can we redistribute available stock and reduce the cost of meeting forecast demand?
2. **Customer Retention:** Which customers should be prioritized for loyalty and re-engagement initiatives?
3. **Financial Leakage:** Where are negative-profit transactions concentrated, and what should be investigated first?

### Business Problem Overview

![Business Problem Overview](images/business_problem_overview.png)

*Historical observations show 57.3% late-delivery order lines, 55.3% one-time buyers among customers with completed orders, and 18.6% negative-profit completed-order lines. The forecasting benchmark and inventory imbalance are modeling inputs, not observed warehouse performance.*

---

## Dataset & Analytical Scope

The source dataset contains **180,519 order lines** and **53 original columns**, covering transactional information about products, customers, orders, sales, profitability, and shipping.

The analysis uses these records for historical business diagnosis. For inventory planning, **warehouse stock balances, supplier purchase prices, and regional transfer costs are not available**. Those inputs are therefore defined as explicit hypothetical assumptions rather than presented as actual DataCo operations.

The forecasting stage focuses on **five products**, while the inventory optimization POC allocates a share of the resulting forecasts to **four selected regions**. The RFM and financial analyses use **COMPLETE** orders to focus on confirmed completed transactions.

## Analytical Workflow

```text
Data preparation and validation
    → Business diagnosis and EDA
    → Product-level demand forecasting
    → Regional demand allocation
    → Inventory optimization and cost comparison
    → Monte Carlo risk analysis
    → RFM customer segmentation and profitability analysis
    → Business recommendations and reusable outputs
    → AI agent: Tool Calling, LangGraph, scenario analysis and evaluation
    → LangSmith execution tracing
```

---

## 1. Business Diagnosis & Exploratory Analysis

Historical analysis identified several operational and financial challenges:

- **57.3% of order lines** were associated with late delivery. Monthly late-delivery rates were relatively stable, suggesting the issue was not explained by a single seasonal peak.
- **55.3% of customers with completed orders** purchased only once during the observed period.
- **18.6% of completed-order lines** reported negative profit.

Late delivery is an observed shipping outcome, but the data does **not** establish that inventory shortages caused these delays. The subsequent inventory model is a separate, simulated planning exercise.

---

## 2. Demand Forecasting

Five high-volume products were modeled using **143 complete weeks** of sales history, after excluding two incomplete boundary weeks. The last **20 weeks** were reserved for one-week-ahead walk-forward evaluation.

### Historical Product Demand

![Weekly Product Demand](images/weekly_product_demand.png)

*Weekly sales histories were aggregated at product level to avoid treating uneven regional coverage as changes in demand.*

### Forecasting Model Comparison

| Forecasting method | Overall WAPE |
|---|---:|
| Naive | 9.9% |
| 4-week Moving Average (MA4) | 8.2% |
| Simple Exponential Smoothing (SES) | 7.5% |
| **Selected method per product** | **7.4%** |

SES performed best for four products, while MA4 performed best for O'Brien Life Vest. The selected approach combined the best-performing method for each product.

![Actual vs Forecast Demand](images/actual_vs_forecast.png)

*Actual and predicted weekly demand during the 20-week evaluation window. Sudden fluctuations remain challenging even when the overall error is relatively low.*

The final one-week forecast totaled **1,796 units** across all recorded sales regions. Historical product-region sales shares were then used to allocate **818 units** to the four regions selected for inventory planning. This regional allocation is an assumption, **not an independently validated regional forecast**.

**Validation caveat:** The 7.4% WAPE uses the same test period for model selection and evaluation. It is a useful model-comparison result, but an independent holdout period would be needed for an unbiased estimate of future performance.

---

## 3. Inventory Optimization & Replenishment POC

### Simulated Planning Scenario

Forecast-based regional demand was compared with hypothetical inventory availability:

| Inventory indicator | Units |
|---|---:|
| Forecast demand across four regions | 818 |
| Simulated available stock | 753 |
| Gross shortage | **185** |
| Gross surplus | **120** |
| Minimum new purchases after feasible redistribution | **65** |

An **Integer Linear Programming** model built with PuLP minimizes incremental purchasing and transfer costs while meeting demand for every product and region. Purchase costs and transfer routes are simulated; eligible transfers must fit the one-week planning horizon.

### Purchasing Only vs. Optimized Replenishment

| Strategy | Transfers | Purchases | Simulated cost |
|---|---:|---:|---:|
| Purchasing only | 0 | 185 | **$6,538.60** |
| Optimized plan | **120** | **65** | **$3,253.50** |

**Potential savings: $3,285.10 (50.2%)** under the modeled assumptions.

The optimized transfer plan recommends **62 units from South America to Central America** and **58 units from Northern Europe to Western Europe**. These quantities and costs are illustrative, not real warehouse instructions or realized financial savings.

### Reusable Optimization POC

The original optimization was packaged into a reusable function accepting inventory, purchase-cost, and transfer-route inputs. Its validation reproduced the original optimal solution, including the **$3,253.50** total cost, **120 transfers**, and **65 purchases**.

The POC exports six CSV deliverables: `inventory_scenario.csv`, `purchase_costs.csv`, `transfer_routes.csv`, `transfer_plan.csv`, `purchase_plan.csv`, and `cost_summary.csv`.

These outputs allow the assumptions and resulting decisions to be inspected without relying only on the notebook's printed results.

---

## 4. Monte Carlo Risk Analysis

The optimized replenishment plan was stress-tested under uncertain demand using **1,000 simulated scenarios**, informed by historical forecast errors.

- **91.3%** of scenarios contained at least one stock shortage.
- Average shortage was **27.4 units**; the 90th percentile was **56 units**.
- Average hypothetical emergency replenishment cost was **$1,252.91**.

The result highlights why a low-cost plan based on point forecasts should also be evaluated for risk. The simulation uses simplified assumptions and does not imply that these shortages or expenses occurred in DataCo's real operations.

---

## 5. Customer Retention Analysis

RFM segmentation used **21,716 completed orders** from **12,523 customers**, based on recency, purchasing frequency, and monetary value.

- **44.7%** of these customers had at least two completed orders.
- **Champions:** 18.9% of customers, generating **36.0%** of completed-order revenue.
- **At-Risk High Value:** 27.3% of customers, generating **41.1%** of completed-order revenue.
- Together, the two segments contributed **77.1%** of revenue.

![RFM Customer Segmentation](images/rfm_segments.png)

*Customer share versus revenue share by RFM segment. The "At-Risk" label describes historical recency, not verified churn.*

The findings suggest prioritizing re-engagement of historically valuable customers, strengthening loyalty among Champions, and encouraging second purchases among recent one-time buyers.

---

## 6. Financial Leakage Analysis

Among **59,491 completed-order lines**, **11,079 (18.6%)** generated negative profit, totaling **$1,264,213.06** in gross losses. These losses offset **48.9%** of gross positive profit.

The five categories with the highest losses accounted for **60.9%** of total gross losses. Fishing contributed the largest individual category amount (**$235,616.63**).

Higher discount bands were associated with slightly higher negative-profit rates and lower margins, but the differences were modest. This is a **descriptive association, not evidence that discounts caused the losses**. Gross losses also should not be interpreted as amounts that can necessarily be recovered.

---

## 7. AI-Powered Decision Support Agent

The original forecasting, inventory optimization and risk models were extended into a functional **AI agent using LangChain, LangGraph and the Gemini API (gemini-3.1-flash-lite)**. Business users can ask questions in natural language and evaluate alternative replenishment scenarios without manually changing the analytical code.

[Explore the AI agent notebook](notebooks/supply_chain_ai_agent.ipynb).

### Agent Architecture and Tool Calling

```text
Business question
    → LLM (Gemini API + LangChain)
    → Conditional routing (LangGraph)
        → Analytical tools (Python)
        → Return structured results to the LLM
        → Repeat if additional tools are needed
    → Grounded business response

LangSmith: execution tracing and latency analysis
```

LangGraph manages message state, nodes and conditional routing. The LLM selects tools and their parameters, while numerical calculations remain in Python.

| Analytical tool | Capability |
|---|---|
| `get_demand_forecast` | Retrieve product forecasts and regional demand allocations |
| `get_inventory_status` | Calculate simulated shortages and surpluses |
| `optimize_replenishment` | Re-execute the PuLP model under alternative demand assumptions |
| `assess_inventory_risk` | Reoptimize replenishment and simulate demand uncertainty using Monte Carlo |

### Dynamic What-if Analysis

A hypothetical 15% increase in demand in Western Europe was evaluated while holding initial inventory, purchase costs and eligible transfer routes constant. The results below cover **all four planning regions**, not Western Europe alone.

| Indicator | Baseline | Western Europe +15% |
|---|---:|---:|
| Demand (units) | 818 | 858 |
| Transfers (units) | 120 | 120 |
| Purchases (units) | 65 | 105 |
| Purchasing-only cost | $6,538.60 | $7,954.30 |
| Optimized replenishment cost | $3,253.50 | $4,669.20 |
| Potential savings vs. purchasing only | 50.24% | 41.30% |
| Simulations with shortages | 91.3% | 91.3% |
| Average shortage (units) | 27.35 | 28.70 |
| Average emergency purchasing cost | $1,252.91 | $1,315.90 |
| Average total cost exposure | $4,506.41 | $5,985.10 |

The optimized cost increased by **43.51%**, while potential savings remained at $3,285.10. Available transfers were already fully utilized in the baseline, so the additional 40 units required new purchases. Shortage frequency remained unchanged in the simulations, but shortage severity increased.

### Agent Evaluation

Five independent test cases covered forecast retrieval, inventory diagnosis, dynamic optimization, multi-tool analysis and an out-of-scope request for actual warehouse stock. Automated checks compared tool calls and parameters with reference calls and verified expected result or error handling.

- **5/5 test cases passed** each of the three automated checks: tool selection, parameter accuracy and execution handling.
- The AI-assisted qualitative assessment scored accuracy and groundedness at **4.6/5** each, clarity at 5.0/5, limitations at 4.5/5 and actionability at 4.0/5 (one applicable case).
- The multi-tool response incorrectly labeled total replenishment cost as purchasing cost and did not clearly communicate the aggregate geographical scope. These findings distinguish correct analytical execution from correct interpretation.

![Agent evaluation results](images/ai_agent/agent_evaluation_results.png)

*Automated execution checks and AI-assisted response quality scores. The five-case evaluation is exploratory; scores apply to the preserved responses, not to future generations.*

### LLM Observability with LangSmith

LangSmith captured the agent's execution, including LLM calls, tool parameters, outputs and latency. In one traced multi-tool scenario, total execution took **16.01 seconds**. The optimization and risk tools took 0.06 and 0.11 seconds, respectively, while final response generation took 15.11 seconds.

![LangSmith execution trace](images/ai_agent/langsmith_execution_trace.png)

*Actual execution trace showing agent orchestration, LLM calls, analytical tool execution, scenario parameters and latency. Timings describe a single execution rather than a systematic benchmark.*

The agent is an experimental decision-support POC. It does not access live warehouse systems or execute operational transactions.

---

## Project Results Overview

![Project Results Dashboard](images/project_results_dashboard.png)

*Executive visual summary of the original analytical results: forecast accuracy, simulated replenishment savings, inventory redistribution, demand uncertainty, customer revenue concentration, and observed profitability losses.*

---

## Prioritized Business Recommendations

**1. Test regional inventory redistribution before purchasing more stock.** Use demand forecasts and product-specific stock balances to identify transfers that are feasible and less costly than new purchases. Validate the simulated cost assumptions before operational use.

**2. Incorporate uncertainty into replenishment planning.** Evaluate safety-stock or contingency policies alongside optimized point-forecast plans, especially where emergency purchasing could be expensive. Validate forecasting performance on an independent period.

**3. Protect high-value customers and investigate financial leakage.** Prioritize retention experiments for Champions and At-Risk High Value segments, and review recurring loss-making products, pricing, discounts, and cost assumptions before changing commercial policies.

---

## Technical Implementation & Additional Deliverables

### MLflow Experiment Tracking

Four forecasting approaches (**Naive, MA4, SES, and Selected Models**) were logged in MLflow with evaluation settings and MAE/WAPE metrics. The summary is available in `outputs/mlflow_forecast_results.csv`; the local experiment database was also backed up separately.

### Inventory Optimization POC

The reusable PuLP function reproduces the optimization result and generates six auditable CSV inputs and outputs in `outputs/inventory_poc/`. It is a **decision-support proof of concept**, not a production inventory system.

### LLM Response Evaluation

A supplementary case compared **Claude and ChatGPT** responses to the same business recommendation prompt using five criteria: accuracy, groundedness, clarity, actionability, and limitations. The qualitative scores were **23/25** and **24/25**, respectively, for this single prompt. The evaluation is not a general model benchmark or a fully blinded study.

See [LLM Evaluation Case](llm_evaluation/llm_evaluation_case.md) for the prompt, original responses, scoring, and feedback.

---

## Limitations

- **Inventory and costs:** Warehouse balances, purchase prices, transfer costs, and lead times are hypothetical; the **50.2% savings** are not realized results.
- **Forecast validation:** Product-level models were selected using the same evaluation period on which the final **7.4% WAPE** was reported; regional demand was allocated using historical shares.
- **Risk simulation:** Monte Carlo estimates depend on a limited history of forecasting errors and simplified operational assumptions.
- **Customer and financial analysis:** RFM segments do not establish churn, and profitability patterns do not establish causal drivers or recoverable savings.
- **Implementation:** The POC and MLflow logs demonstrate reproducibility and experiment organization, not a deployed production pipeline.
- **Agent evaluation:** Five test cases, AI-assisted qualitative scoring and one traced execution do not establish production reliability. LLM responses may vary and require renewed evaluation.

## Next Steps

- Replace simulated stock, acquisition costs, and logistics routes with real operational inputs.
- Validate forecasts on an independent period and assess product-region forecasting performance.
- Compare optimized replenishment, safety-stock policies, and emergency purchasing under consistent risk scenarios.
- Test customer retention initiatives and investigate product-level profitability drivers.
- Expand agent evaluation and improve financial interpretation and geographical scope validation.

---

## Repository Structure

```text
Supply_Chain_Analytics/
├── README.md
├── README_PT.md
├── notebooks/
│   ├── NOTEBOOK_ACCESS.md
│   └── supply_chain_ai_agent.ipynb
├── images/
│   ├── business_problem_overview.png
│   ├── weekly_product_demand.png
│   ├── actual_vs_forecast.png
│   ├── rfm_segments.png
│   ├── project_results_dashboard.png
│   └── ai_agent/
│       ├── agent_evaluation_results.png
│       └── langsmith_execution_trace.png
├── outputs/
│   ├── mlflow_forecast_results.csv
│   ├── inventory_poc/
│   │   ├── inventory_scenario.csv
│   │   ├── purchase_costs.csv
│   │   ├── transfer_routes.csv
│   │   ├── transfer_plan.csv
│   │   ├── purchase_plan.csv
│   │   └── cost_summary.csv
│   └── ai_agent/
│       ├── final_demand.csv
│       ├── regional_forecast.csv
│       └── relative_errors.csv
├── llm_evaluation/
│   └── llm_evaluation_case.md
├── requirements.txt
└── requirements-agent.txt
```

## Access and Reproduction

**Original analysis:** Developed in Google Colab using the DataCo Smart Supply Chain dataset. The full notebook is available upon request for professional evaluation; see [NOTEBOOK_ACCESS.md](notebooks/NOTEBOOK_ACCESS.md). Its dependencies are listed in `requirements.txt`. The inventory POC CSVs and MLflow experiment summary are available as reference deliverables.

**AI agent extension:** Open [supply_chain_ai_agent.ipynb](notebooks/supply_chain_ai_agent.ipynb) in Google Colab. It uses nine exported analytical CSVs from `outputs/inventory_poc/` and `outputs/ai_agent/`, so the original dataset and forecasting notebook do not need to be rerun.

1. Use the dependencies in `requirements-agent.txt` as a reference for the recorded agent environment. Install them in a compatible Python environment if needed.
2. Ensure the data-loading cell points to the two repository output folders or their local/Drive copies.
3. Create a Gemini API key and add it to Colab Secrets as `GOOGLE_API_KEY`, enabling notebook access.
4. For optional observability, register an agent in LangSmith (ID `supply-chain-ai-agent`, environment `local`, or adapt these values), add `LANGSMITH_API_KEY` to Colab Secrets, and use the appropriate API endpoint for your account. Skip the LangSmith section if tracing is not required.
5. Execute the notebook in order. API access, model availability and usage limits depend on the user's account. Preserved outputs and qualitative scores document the recorded tests; re-executed responses require renewed assessment.

Never publish API keys or include them directly in the notebook.

---

## Conclusion

The project connects forecasting, mathematical optimization, risk simulation, customer segmentation and profitability analysis to business decisions. The AI agent extends this analytical foundation through dynamic tool execution and natural language scenario analysis.

MLflow experiment tracking, reusable analytical outputs, structured agent evaluation and LangSmith observability illustrate practical approaches to transparency and reproducibility. The results identify potential opportunities under explicit assumptions, rather than realized operational savings or production-level agent performance.
