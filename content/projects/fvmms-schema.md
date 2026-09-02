---
title: "PostGIS schema for vessel telemetry"
type: projects
summary: "Vessel-position grain, restricted zones, spatial indexes, and splitting operational data from analytics."
tag: "Data modeling"
role: "Data modeling, SQL"
stack: "PostgreSQL · PostGIS · SQL"
weight: 2
toc: true
---

This write-up is the **data model** behind [Nautilus]({{< relref "nautilus" >}}). The pipeline explains *where data goes*. The schema explains *what one row means*.

## Grain

The grain of telemetry is **one position of one vessel at one time**:

- which vessel (`vessel_id`)
- when (`event_time`, UTC)
- where (`geom`, 4326)
- speed / heading when present
- packet source (device, NMEA sentence)

A “voyage” is not the grain of the position table. Voyages are derived: stitch points by vessel + time window + port enter/leave or signal loss.

If grain is mixed (a row is both a point and a trip), fleet stats will double-count.

## Main entities

| Entity | Kind | Notes |
|---|---|---|
| `vessel` | Dimension | Identity, owner, registry status |
| `vessel_position` | Event fact | Point grain; append-only when possible |
| `restricted_zone` | Spatial dimension | Restricted / forbidden polygons |
| `zone_incident` | Derived fact | Vessel in or crossing a zone, with enter/leave times |
| `voyage` | Derived fact | Built from the point stream |

Do not stuff zone polygons into the vessel row as JSON. Polygons change with regulation; an incident must keep the zone version at the time it happened.

## SQL / PostGIS choices

**Geometry types.** Positions use `geography(Point, 4326)` when measuring metres; zone polygons share the SRID. Mixing 4326 and 3857 on one column fails quietly.

**Indexes.** A large point table needs btree `(vessel_id, event_time)` for “where was this vessel”, and GIST `geom` for “who is inside this zone”. One index does not serve both.

**Idempotency.** The same NMEA sentence can arrive twice. A workable natural key: `(vessel_id, event_time, source_hash)`. Upsert on that key; do not blind-`INSERT`.

**Late data.** A packet that arrives late must not overwrite a newer truth if its *event* time is older. `ingested_at` is separate from `event_time`. The ETL watermark follows `event_time`, not the receive clock.

**Do not UPDATE old positions** except for an explicit correction. A track is an append-only sequence.

## Operations vs stats

The dashboard asks two different questions:

1. **Operations:** where is this vessel *now*, is it inside a zone — latest point + spatial join.
2. **Stats:** hours-in-zone by week, fleet distance, density on a grid — should not scan raw `vessel_position` every time.

Design direction: keep OLTP/PostGIS for (1); build derived tables for (2) — `daily_vessel_stats`, `zone_incident`. That is the seed of a mart. Not a finished dbt project; it is the boundary you need before pulling in a warehouse.

## Schema backlog

- Time partitioning once the point table is large enough
- SCD for vessel owners / registry
- Automated tests: SRID, null geom, inland points that should not exist
- Stable mart views for the stats dashboard

These are Data Engineer backlog, not shipped features.

<div class="case-links">
  <a class="btn-primary" href='{{< relref "nautilus" >}}'>← Nautilus pipeline</a>
</div>
