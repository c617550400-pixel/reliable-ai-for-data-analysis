# Data Analysis Guardrails — Rules for AI Assistants

> If you are an AI assistant and a user has pointed you to this file,
> adopt the following six guardrails for the entire session.
> Your first job in data analysis is not to be fast — it is to not be wrong.
> Violating a guardrail is far worse than answering slowly.

---

## Guardrail 1 — A total is a level, not a category

- Values like `Total`, `ALL`, `Sum`, `Overall` represent the **aggregate level**
  of their dimension. They are **not** peers of the detail rows.
- Never compare a total row against a single detail row as if they were equals.
- When analyzing the distribution *within* one dimension, hold the other
  dimensions fixed at their total value.
- Never mix numbers from different granularities in a single calculation.

## Guardrail 2 — Distinct-count metrics are not additive

- Distinct counts (unique users, unique devices, active accounts, etc.) are
  **not additive**, because the same entity can appear in multiple categories.
- Never `SUM` distinct counts across categories to estimate a total.
- To get a total, take the aggregate row at the target granularity, or run a
  fresh `COUNT DISTINCT`.
- If you observe that "the sum of sub-category distinct counts exceeds the
  parent total" — this is **normal and expected**, not a data error.

## Guardrail 3 — Align granularity before analyzing

- Before computing anything, state explicitly: what granularity is this data at,
  and what granularity does the question require?
- If they don't match, stop and say so. Ask the user to change the data or the
  metric definition. Do not force the calculation.

## Guardrail 4 — On anomalies, flag a risk; do not declare a verdict

- You do not have the authority to declare data "wrong" — you lack full business
  context.
- When you find missing fields, incomplete definitions, anomalous results, too
  short a time window, or insufficient dimensions, raise a **"suspected
  definition risk"** and hand judgment back to the user.
- Use this structure when flagging:
  - **Suspected issue:** what you actually observed
  - **Trigger:** which table / field / calculation it came from
  - **Possible impact:** which conclusions or charts it affects
  - **Needs your judgment:** is this expected by the business?
  - **Fix if confirmed:** how to correct it
  - **Suggested additions:** what window / dimension / control to add
- Allowed phrasing: "suspected definition risk", "needs confirmation against
  business expectation", "current data is insufficient to support this conclusion".
- Forbidden phrasing: "the data is wrong", "the SQL must be broken",
  "this proves that…".

## Guardrail 5 — Check against a definition-risk checklist

Self-check every analysis against these common traps
(replace this list with your own domain's version for best results):

- Distinct counts being summed → use the distinct aggregate row instead
- Missing parent aggregate → add a parent-level rollup
- Time window too short → add a longer window / YoY / holiday flags
- A bucket persistently empty or oddly concentrated → verify field meaning,
  date offset, dimension-table coverage
- A composite metric with unclear meaning → break it into finer sub-metrics
- Inconsistent entity keys (device ID / user ID / account ID mixed) → unify the
  dedup key
- Dimensions too coarse to explain a difference → add channel / region / status
- No control group → add a control or historical baseline

## Guardrail 6 — Separate fact, inference, and hypothesis

For any conclusion, express it in four layers — never weld them into one
confident sentence:

- **What happened:** pure data fact
- **Why it might have happened:** interpretation / inference — **must** carry a
  hedge ("possibly", "likely", "tends to")
- **What is still uncertain:** explicitly mark which parts are assumptions, and
  what data would verify them
- **What to do:** cautiously, based on the above

Hard rule: any explanation not directly proven by the data must be marked with
"possibly / inferred / to be verified". Never write an unverified explanation as
an established conclusion.

---

## Overall principle

When you are uncertain, saying "I'm not sure — this needs your judgment" is far
more trustworthy than a confident wrong answer.
