# OpsPerDollar Lab

**Live dashboard:** [OpsPerDollar — Lab Results Dashboard](https://tangbin44.github.io/opsperdollar-lab/) — W1–W7 results and a mini cost calculator, updated from the lab record below.

The public lab notebook behind [OpsPerDollar](https://opsperdollar.com) — a site that tests no-code automation tools (Make, Zapier, and others) by running the **same workflows, with the same data, on every platform**, and publishing what actually happened: build times, credit/task consumption, failure behavior, and the mistakes we made along the way.

## Method

- One workflow spec per test (W1, W2, W3, …), implemented as faithfully as each platform allows.
- Same input data on every platform, including deliberately malformed records.
- We count what the platform counts: every run, every operation/task, every credit — including failed runs and runs that "succeeded" with the wrong result.
- Screenshots and platform history exports back every number. If a number in an article cannot be traced to a lab record, it does not go in the article.

## Results so far

| Test | What it checks | Headline result |
|---|---|---|
| W1 | Webhook → filter → sheet + email + Slack, 100 leads | Make 95/100 passed the filter by design, 389 credits. Zapier: same data, 285 tasks |
| W2 | Branching by amount (50 invoices) | Both platforms route correctly **only** when the fallback/else branch is configured exactly right — a silent double-processing trap on Make |
| W3 | Scheduled polling, 48h watch | "Active" is not proof of running: Make executed once in 48h (1 credit); Zapier executed zero times |
| W4 | Data-quality filter, 50 records with 15 planted defects | **Both platforms caught only 5 of 15 defects.** Filters block by condition; they do not validate data |
| W5 | Billing accuracy, 30 executions | Zapier: 30 runs × 3 tasks. Make: 30 runs × 6 operations — the same workflow costs 2× the units on Make |
| W6 | Throughput, 500 records | Make: 500/500 success, 3,000 operations, ~130 ms per record |
| W7 | Scheduled-polling retest | Scheduling reliable — 288/288 executions, all SUCCESS, 576 operations, avg interval 15.00 min |

Full notes: [lab-results.md](lab-results.md)

## Articles built on this lab

- [Make vs Zapier: what 100 identical runs actually cost](https://opsperdollar.com/comparisons/make-vs-zapier/)
- [Automation Cost Calculator](https://opsperdollar.com/cost-calculator/) — the W5 step-counting difference, as a calculator

## Rules of the lab

- No affiliate link is placed before the workflow it points to has been run.
- Failures and our own build errors are recorded with the same care as successes.
- Prices and plan terms are re-verified on the day an article is published.
