
# Week 5 - Token Economics: Cost and Rate-Limit Budgeting

## Objective
To estimate LLM token consumption, API costs, rate limits, and budget feasibility before building an LLM feature.

## Technologies Used
- Python 3
- python-dotenv
- unittest
- Environment variables (.env)

## Project Files
- budget.py - Token usage and cost calculations
- test_budget.py - Automated unit tests
- .env - Configuration values (not committed)
- .gitignore - Excludes sensitive and unnecessary files
- requirements.txt - Python dependencies

## Key Formulas
- Input tokens/day = Requests/day × Average input tokens
- Output tokens/day = Requests/day × Average output tokens
- Total tokens/day = Input tokens/day + Output tokens/day
- Daily cost = (Input tokens × Input price + Output tokens × Output price) / 1,000,000
- Monthly cost = Daily cost × 30
- Peak RPM and TPM are calculated with a safety margin.

## Original Configuration Results
- Input tokens/day: 2,400,000
- Output tokens/day: 600,000
- Total tokens/day: 3,000,000
- Daily estimated cost: $1.44
- Monthly estimated cost: $43.20
- Peak RPM with margin: 36
- Peak TPM with margin: 54,000

## Automated Testing
Four unit tests were executed successfully:
1. Cost estimation
2. Capacity passes
3. RPM limit failure
4. Monthly budget failure

Result: 4 tests passed.

## What-If Analysis
1. Doubled daily requests: costs doubled.
2. Increased input context: input token usage and cost increased.
3. Increased output length: output usage, cost, and TPM increased.
4. Traffic spike: RPM and TPM limits were exceeded.
5. Increased model pricing: daily and monthly costs doubled.
6. Reduced prompt size: costs and token consumption decreased, and all four checks passed.

## Final Observation
Token economics helps evaluate whether an LLM feature is financially and technically feasible before implementation. Prompt optimization and traffic planning can reduce cost and prevent rate-limit violations.

## Disclaimer
The token prices and provider limits used in this experiment are illustrative assumptions.
