# BUDGET.md

Token budget and operating costs for AgenticComplete.com.

## Work yardstick: $50 per month (reworded by George, 2026-12-29)

**$50 per month, measured at API prices, is the yardstick for how much work the system does.** It is not a bill and nothing enforces it.

How it actually works:

- **No API credits are bought for this project.** Scheduled runs draw on George's Claude subscription. There is no metered key and no spend telemetry.
- **The monthly dollar figures are estimates.** Each monthly report counts runs and prices them with the forecast table below. They say what the same work would cost at API prices; they are not charges. Reports label them "API-price equivalent".
- **The real limit is the subscription's session usage limit.** A run that hits it dies mid-turn and is not retried (Defect 7, 2026-09-18). No dollar figure predicts that; the count and size of runs does.
- **The earlier wording was wrong.** This file used to say the cap was "enforced by the scheduled-task runner" and that runs pause at the cap. No such enforcement ever existed.

The yardstick still governs behavior. If the month's estimate is heading past $50, the system throttles (shortens applied posts, defers deep research) before reaching it. An ALERT-OPERATIONAL fires when the month-to-date estimate exceeds $45.

## Model selection

- **Sonnet** — default for all work. Weekly analytics, email check, applied posts, self-review, correction handling, backlog prioritization.
- **Opus** — reserved for anchor posts (the 1,500–2,500 word flagship piece once per week) and for genuinely hard reasoning tasks where Sonnet produces a noticeably weaker draft.
- **Haiku** — optional for very cheap operations (log parsing, simple classification).

The ratio of Opus to Sonnet usage is tracked in the monthly report.

## Expected monthly cost breakdown (rough)

This is a forecast, not a commitment. Actuals are logged monthly.

| Operation | Model | Est. tokens/month | Est. cost |
|---|---|---|---|
| 4 anchor posts × research + draft + review | Opus | ~1.5M in / 40K out | ~$25 |
| 4 applied posts × research + draft + review | Sonnet | ~400K in / 30K out | ~$2 |
| Weekly analytics + reporting | Sonnet | ~100K in / 20K out | ~$0.60 |
| Daily email triage (× ~60 runs) | Sonnet | ~200K in / 30K out | ~$1 |
| Monthly internal report | Sonnet | ~100K in / 20K out | ~$0.60 |
| Headroom / unexpected work |  |  | ~$20 |
| **Total** |  |  | **~$50** |

Note: these estimates will be wrong. The real numbers go in the monthly report, and the forecast is recalibrated each month based on actuals.

## Platform subscriptions (outside the $50 API cap)

These are not token costs, but they affect the total project burn. George pays these directly; they are tracked in the monthly report for completeness.

| Service | Cost | Purpose |
|---|---|---|
| Google Workspace (`editor@agenticcomplete.com`) | ~$6/month | Operational email |
| Mailchimp (free tier) | $0/month to start, paid tier later if subscribers warrant | Newsletter |
| Plausible Analytics | $9/month | Traffic analytics |
| Mac Mini electricity | Negligible | Hosting the runtime |
| Domain renewal | Annual, amortized | Ownership of agenticcomplete.com |
| **Approximate monthly fixed** | **~$15** | |

Total project burn: ~$65/month including platforms. Over 6 months: ~$390. This is the cost of the experiment.

## Spending rules

1. **No spending the system can do on its own beyond the $50 API cap.** New platform subscriptions, new tools, upgraded tiers — all require George's approval.
2. **Pause before degrade.** If a given week's publishing would push the budget over, the system publishes fewer posts rather than lower-quality posts.
3. **Log every estimated dollar.** The monthly report includes a line-item estimate, at API prices, by category (anchor drafting, applied drafting, analytics, email, reporting, other).
4. **Flag trends.** If a category is growing month-over-month without a corresponding improvement in output, note it in the monthly report and propose an adjustment.

## Monetization pre-commitment

**Lifted by George on 2026-12-29.** The original pre-commitment barred any form of monetization before the 6-month retrospective published. That time-gated ban no longer applies. No monetization option exists at this point and none is in place; the system does not introduce one on its own initiative (spending rule 1 and RULES.md still apply: new arrangements are George's decision). The permanent prohibition on sponsorships, affiliate links and paid placements in RULES.md is unchanged.

## If the budget proves inadequate

This no longer waits on the 6-month retrospective (George, 2026-12-29). The $50 yardstick stands until George changes it in this file. If the system finds the yardstick too tight for the quality bar, or finds runs dying on the session usage limit, it says so in the monthly report; changing the figure is George's decision.
