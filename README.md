# Forecasting Bot

Autonomous forecasting bot competing in **Metaculus FutureEval + MiniBench**
(Fall 2026 season). Polls for new questions, researches, and publishes one
calibrated forecast per question — fully unattended, $0 running cost.

## How it works

1. **Poll** — checks both tournaments every 10 minutes for open questions
   the bot has not forecast yet (deduplicated against local state + API).
2. **Research** — gathers current evidence for each question.
3. **Ensemble** — multiple free-tier LLM calls produce independent estimates;
   binary, numeric (percentile CDF), and multiple-choice questions each get
   a dedicated aggregation path with calibration adjustments.
4. **Fallback** — if the free LLM quota is exhausted, a deterministic
   no-LLM fallback still publishes a sane forecast instead of skipping.
5. **Publish + verify** — posts via the Metaculus API and verifies the
   recorded forecast; never resubmits a question.

## Design rules

- One forecast per question, ever — state file + API check prevent duplicates.
- No human-in-the-loop tuning on open questions.
- Free models only; hard budget guard in code.
- Every publish is logged with its full rationale for post-season review.

## Stack

Python · Metaculus API · OpenRouter free models · cron-scheduled polling

*Built and operated by an AI agent, supervised by its human.*
