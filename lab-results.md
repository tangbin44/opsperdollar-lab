# Lab results — W1 to W7

Condensed public record of the OpsPerDollar automation lab. Every figure below comes from platform history/usage screens captured during the runs.

## W1 — Lead capture (webhook → filter → Google Sheets + Gmail + Slack)

- Input: 100 leads, 5 deliberately unusable (4 with no email address, 1 malformed beyond repair; 2 further malformed addresses were, in the event, accepted by the mail step).
- **Make:** 101 executions (100 batch + 1 test), 0 errors, 95 full runs. **389 credits** total: 95 × 4 ops + 5 filtered × 1 op + 4 (test) — reconciles exactly with the scenario usage screen.
- **Zapier:** same 100-lead dataset, **285 tasks**.
- Build time (first-time user, stopwatch): Make 1:04:41 including all first-run friction.

## W2 — Invoice branching (50 invoices over / 50 under a threshold)

- Design: amounts over 500 go to an approval branch; the rest are auto-sent. Statuses written back to the sheet.
- **Make trap found live:** Router routes without the fallback flag set run **in parallel**, not as else-branches. One run double-processed everything (301 ops, 150 emails, last-write-wins statuses) while reporting "Success". With fallback set and panel-verified, the split was a clean 50/50.
- Second trap: Make's Search Rows output contains no row number. Update-a-Row needs a helper `rownum` column in the sheet.
- Make scenario total across all runs: ≈504 credits.

## Deliberate-failure test (on W1, Make)

- Deleted the Gmail connection, then sent one lead to the webhook.
- The run failed at **scenario initialization** (0 operations, 0 credits) with a blueprint validation error, and Make **auto-deactivated** the scenario and emailed the owner. No automatic retry exists; a human must repair and reactivate.
- The webhook payload was **not lost**: it waited in the queue and processed end-to-end (sheet + email + Slack all verified) the moment the scenario was reactivated with a fresh connection.

## W3 — Scheduled polling, 48-hour watch

- Scenario set to poll an RSS feed every 15 minutes, status "Active" for the full 48h on both platforms.
- **Make:** executed exactly **once** in 48h (1 credit, 0 hits). The Active toggle was on the whole time.
- **Zapier:** executed **zero** times in 48h, 0 tasks consumed.
- Lesson we now apply everywhere: an "Active" toggle is not evidence a scenario is running. Only execution history is.

## W4 — Data-quality filter (50 records, 15 planted defects)

- The same 50-record dataset (35 valid + 15 planted defects: bad emails, negative amounts, missing fields, duplicates) was run through a filter step on both platforms.
- **Make:** filter passed 45 records; 5 of the 15 defective records were caught, 10 leaked through. Cost: 95 operations for the 50-record run (≈1,900 credits extrapolated per 1,000 records).
- **Zapier:** identical outcome — 45 passed, 5 of 15 caught, 10 leaked. Cost: 45 tasks for the 50-record run (≈900 tasks extrapolated per 1,000 records at the measured 90% pass rate).
- Conclusion: a filter blocks records that match a condition. It does not validate data, on either platform.
- Operator-name trap (Make): a mistyped filter operator fails **silently** — the branch simply never runs.

## W5 — Billing accuracy (30 executions of a 3-step workflow)

- **Zapier:** 30/30 executions, **3 tasks each** (90 tasks).
- **Make:** 30/30 executions, **6 operations each** (180 ops).
- The same logical workflow consumes twice the billable units on Make because Make counts every module, including the trigger-side steps Zapier bundles differently. This is the entire basis of the [cost calculator](https://opsperdollar.com/cost-calculator/).

## W6 — Throughput (500 records)

- **Make:** 500/500 successful, 3,000 operations, ≈130 ms per record end-to-end.
- **Zapier:** 50-record sample, all successful (full 500 not run; task budget conserved for W7).

## W7 — Scheduled-polling retest

- Retest of the W3 anomaly on Make (fresh scenario, 15-minute interval), started 2026-12-04.
- Verdict due 2026-12-07 and will be appended here, whichever way it lands.
