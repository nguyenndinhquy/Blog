---
title: "Lexinus — spaced repetition"
type: projects
summary: "Cards, review events, and scheduling — a small product with a clear data lifecycle."
tag: "Data product"
role: "Data model, full product"
stack: "Web app · event log · scheduling"
weight: 3
toc: true
---

Lexinus is a vocabulary web app using **spaced repetition**. It is not a warehouse. It still belongs here because the product turns on *review events* and *schedule state*, not just vocabulary CRUD.

## The data problem

Learners do not “have a word list”. They produce a stream of **reviews**: right / wrong, when, next interval. If you only store “this word is level 3”, you lose history, cannot explain why the schedule jumped, and cannot change the algorithm later.

Split:

- **card** (word) — dimension
- **review event** — append-only fact
- **schedule state** (interval, ease, due_at) — current snapshot

## Grain

One event row = **one answer by one user on one card**.

Schedule state is a separate table, updated after each event. Do not overwrite old events. “How many cards did this user review yesterday” counts the fact table, not the snapshot.

## Why it is in a Data Engineer portfolio

- There is an ingest (user behavior) → transform (interval update) → serve (due-card queue) loop.
- Grain and append-only are the same discipline as vessel telemetry, different domain.
- The product is small enough to finish. It does not pretend to be a lakehouse.

## Limits — stated plainly

Lexinus is a learning product, not a company-scale pipeline. No orchestrator, no warehouse, no SLA. GitHub modules may still be private. The value is the **event model**, not the stack.

Nautilus is the Data Engineer spine. Lexinus shows the same grain/event thinking on a data product.

<div class="case-links">
  <a class="btn-secondary" href='{{< relref "nautilus" >}}'>Nautilus — main thread →</a>
</div>
