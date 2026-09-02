---
title: "Nautilus — vessel monitoring"
type: projects
summary: "VMS signals (UDP/NMEA) through ETL into PostgreSQL/PostGIS, then served to a dashboard and mobile app."
tag: "Pipeline · PostGIS"
role: "Data design, ETL, backend"
stack: "PostgreSQL · PostGIS · ETL · Node.js · Docker"
weight: 1
toc: true
---

Thesis system: track fishing-vessel voyages, alert on restricted zones, serve fishers (mobile) and operators (dashboard).

Docs hub: [Nautilus Fisheries Vessel Monitoring System](https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System).

## The data problem

Vessels emit positions continuously. The data does not arrive as a clean table: NMEA sentences over UDP, often late, duplicated, missing fields, or slightly wrong coordinates. If you write that straight into an API and draw a map, the dashboard is silently wrong.

Ingest has to be its own layer: receive → clean → store in a spatially queryable form → then serve clients.

## Data flow

```mermaid
graph TD
    A[VMS-Virtual / NMEA signal] -->|UDP| B[FVMMS-ETL]
    B -->|clean data| C[(PostgreSQL / PostGIS)]
    C -->|spatial query| D[Nautilus Backend]
    D -->|REST / Socket| E[Mobile]
    D -->|REST / Socket| F[Web dashboard]
```

| Layer | Job | Stack |
|---|---|---|
| Source | Simulated VMS device, NMEA out | VMS-Virtual |
| Processing | Parse, filter, normalize, write | FVMMS-ETL |
| Storage | Positions, vessels, restricted zones | PostgreSQL + PostGIS |
| Serve | API, auth, GIS queries | Node.js backend |
| Consume | Monitoring, alerts, fleet stats | Mobile + dashboard |

## Design choices

**PostGIS, not float lat/lng.** Restricted-zone alerts are spatial: point-in-polygon, distance, trajectory. `geometry`/`geography` plus a GIST index is why PostgreSQL is the store.

**ETL stays out of the API.** The backend does not parse UDP. Ingest can be replayed; the backend only reads cleaned data. That is the DE boundary: a pipeline is not a controller.

**UDP/NMEA is the real source shape.** At-sea VMS does not post REST JSON. Parsing sentences and out-of-order packets is the job. Do not assume each request is a clean event.

**Docker and GitHub Actions.** The database plus PostGIS must be reproducible. Not Kubernetes.

## What is in progress, what is not claimed

In progress: storage model, ETL flow, APIs for maps and alerts, module split (docs hub / backend / mobile / dashboard).

Not claimed as done: realtime SLAs, production volume, automated data tests, Airflow-style orchestration, stats marts separate from OLTP. Those show up in the [PostGIS schema]({{< relref "fvmms-schema" >}}) case as design direction, not as a 24/7 production system.

## What carries into Data Engineering

- Freeze the grain of a “vessel point” before writing the API.
- Device data is dirty. That is why the pipeline exists.
- Spatial queries and operational queries do not share one index story.
- Split ingest from serve early, or you cannot backfill later.

<div class="case-links">
  <a class="btn-primary" href="https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System" target="_blank" rel="noopener noreferrer">GitHub hub ↗</a>
  <a class="btn-secondary" href='{{< relref "fvmms-schema" >}}'>PostGIS schema →</a>
</div>
