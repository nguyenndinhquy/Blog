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

Lexinus is a vocabulary web app using **spaced repetition**. It belongs in a data portfolio because the product runs on *review events* and *schedule state*, not just vocabulary CRUD.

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
- The scope is deliberately small, so the model could be finished end to end.

## Scope

Lexinus is a personal product, so it runs without an orchestrator or a warehouse. The focus is the **event model**: because events are append-only, the same table can later feed an analytics layer without changes to the app.

Nautilus is the main Data Engineering project; Lexinus shows the same grain and event thinking in a different domain.

<div class="case-links">
  <a class="btn-secondary" href='{{< relref "nautilus" >}}'>Nautilus — main thread →</a>
</div>
