# What-If Analysis – Token Economics

## Baseline Configuration

- Requests per day: 2,000
- Average input tokens: 1,200
- Average output tokens: 300
- Peak requests per minute: 30
- Input price per million tokens: $0.30
- Output price per million tokens: $1.20
- Safety margin: 20%

## Scenario 1 – Double Daily Requests

Requests per day increased from 2,000 to 4,000.

- Input tokens/day: 4,800,000
- Output tokens/day: 1,200,000
- Total tokens/day: 6,000,000
- Daily cost: $2.88
- Monthly cost: $86.40
- RPM with margin: 36
- TPM with margin: 54,000
- Result: RPM and TPM PASS; daily and monthly budgets REVIEW.

## Scenario 2 – Increase Input Context

Average input tokens increased from 1,200 to 2,400, with 4,000 requests/day.

- Input tokens/day: 9,600,000
- Output tokens/day: 1,200,000
- Total tokens/day: 10,800,000
- Daily cost: $4.32
- Monthly cost: $129.60
- RPM with margin: 36
- TPM with margin: 97,200
- Result: RPM and TPM PASS; daily and monthly budgets REVIEW.

## Scenario 3 – Increase Output Length

Average output tokens increased from 300 to 600.

- Input tokens/day: 9,600,000
- Output tokens/day: 2,400,000
- Total tokens/day: 12,000,000
- Daily cost: $5.76
- Monthly cost: $172.80
- RPM with margin: 36
- TPM with margin: 108,000
- Result: RPM PASS; TPM and both budgets REVIEW.

## Scenario 4 – Increase Peak Traffic

Peak requests per minute increased from 30 to 60.

- Daily cost: $5.76
- Monthly cost: $172.80
- RPM with margin: 72
- TPM with margin: 216,000
- Result: RPM, TPM, daily budget and monthly budget REVIEW.

## Scenario 5 – Increase Model Pricing

Input price increased from $0.30 to $0.60 and output price from $1.20 to $2.40 per million tokens.

- Input tokens/day: 9,600,000
- Output tokens/day: 2,400,000
- Total tokens/day: 12,000,000
- Daily cost: $11.52
- Monthly cost: $345.60
- RPM with margin: 72
- TPM with margin: 216,000
- Result: RPM, TPM, daily budget and monthly budget REVIEW.

## Scenario 6 – Optimize Prompt Size

Restored baseline requests and prices, then reduced average input tokens from 1,200 to 600.

- Input tokens/day: 1,200,000
- Output tokens/day: 600,000
- Total tokens/day: 1,800,000
- Daily cost: $1.08
- Monthly cost: $32.40
- RPM with margin: 36
- TPM with margin: 32,400
- Result: All four checks PASS.

## Conclusion

Increasing requests, prompt length, output length, traffic, or model pricing can increase token consumption, cost, and the risk of exceeding provider limits.

Reducing prompt size through optimization can lower token consumption and cost. In this experiment, the optimized scenario passed all four configured checks.

Note: Prices and provider limits are illustrative assumptions used for this lab.
