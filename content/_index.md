---
title: "Nguyen Dinh Quy — Data Engineer"
description: "Data Engineer portfolio: pipelines, data modeling, PostgreSQL/PostGIS, and data quality."
type: "home"
hideTitle: true
---

<div class="home-hero">
  {{< img src="images/avatar.png" alt="Nguyen Dinh Quy" class="home-hero-avatar" width="96" height="96" >}}
  <p class="home-hero-kicker">Data Engineer · Open to internship &amp; junior roles</p>
  <h1 class="home-hero-title">Nguyen Dinh Quy</h1>
  <p class="home-hero-lead">I build data pipelines that take raw device signals, clean them, and land them in PostgreSQL/PostGIS where people can query, monitor, and decide.</p>
  <p class="home-hero-sub">Information Systems at HUTECH · Graduating January 2027</p>
  <ul class="hero-stack" aria-label="Core stack">
    <li>SQL</li>
    <li>Python</li>
    <li>PostgreSQL / PostGIS</li>
    <li>ETL</li>
    <li>Docker</li>
  </ul>
  <div class="home-cta">
    <a class="btn-primary" href='{{< relref "/projects" >}}'>View projects</a>
    <a class="btn-secondary" href='{{< relref "/cv" >}}'>View CV</a>
    <a class="btn-secondary" href="mailto:quynbk2k4@gmail.com">Email me</a>
  </div>
</div>

<div class="home-section">
  <h2>Projects</h2>
  <p>Three case studies built around my thesis system: a fishing-vessel monitoring pipeline, the PostGIS model behind it, and an event-driven learning product.</p>
  <div class="project-cards">
    <article class="project-card">
      <p class="project-card-tag">Pipeline · PostGIS</p>
      <h3 class="project-card-title">Nautilus — vessel monitoring</h3>
      <p class="project-card-desc">VMS signals (UDP/NMEA) through ETL into PostgreSQL/PostGIS, then served to a dashboard and mobile app.</p>
      <p class="project-card-role"><strong>Role:</strong> Data design, ETL, backend</p>
      <a class="project-card-link" href='{{< relref "/projects/nautilus" >}}'>Read case study</a>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Data modeling</p>
      <h3 class="project-card-title">PostGIS schema for telemetry</h3>
      <p class="project-card-desc">Vessel-position grain, restricted zones, spatial indexes, and splitting operational data from analytics.</p>
      <p class="project-card-role"><strong>Role:</strong> Data modeling, SQL</p>
      <a class="project-card-link" href='{{< relref "/projects/fvmms-schema" >}}'>Read case study</a>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Data product</p>
      <h3 class="project-card-title">Lexinus — spaced repetition</h3>
      <p class="project-card-desc">Cards, append-only review events, and scheduling — a product built on a clean event model.</p>
      <p class="project-card-role"><strong>Role:</strong> Data model, full product</p>
      <a class="project-card-link" href='{{< relref "/projects/lexinus" >}}'>Read case study</a>
    </article>
  </div>
</div>

<div class="home-section">
  <h2>What I focus on</h2>
  <div class="home-pillars">
    <div class="home-pillar">
      <h3>Pipelines</h3>
      <p>Take data from devices or APIs, clean it, and write it to storage. Runs are replayable and never double-write.</p>
    </div>
    <div class="home-pillar">
      <h3>Modeling &amp; SQL</h3>
      <p>Choose grain, keys, indexes, and types — especially for time-series and spatial data on PostgreSQL/PostGIS.</p>
    </div>
    <div class="home-pillar">
      <h3>Quality</h3>
      <p>Catch late points, bad coordinates, and missing fields before a dashboard goes wrong. If you cannot observe it, you cannot trust it.</p>
    </div>
  </div>
</div>

<div class="home-section">
  <h2>Growth path</h2>
  <p>Strong foundations first, then scale: SQL and pipelines, then a warehouse and orchestration.</p>
  <ul class="roadmap-list">
    <li><span class="roadmap-step">Foundation</span><span><strong>SQL + modeling</strong> — grain, keys, SCD, query plans, indexes. Practised on the Nautilus PostgreSQL/PostGIS database.</span></li>
    <li><span class="roadmap-step">Processing</span><span><strong>Python ETL</strong> — idempotent loads, backfills, schema-drift checks, practised in the FVMMS-ETL layer.</span></li>
    <li><span class="roadmap-step">Warehouse</span><span><strong>Analytics layer</strong> — fleet-stats marts kept apart from OLTP, ready for a cloud warehouse.</span></li>
    <li><span class="roadmap-step">Next</span><span><strong>Orchestration &amp; quality</strong> — dbt, Airflow, data tests, and pipeline observability.</span></li>
  </ul>
</div>

<div class="home-section home-cta-band">
  <h2>Let's talk</h2>
  <p>I am looking for a Data Engineer internship or junior role — graduating January 2027.</p>
  <div class="home-cta">
    <a class="btn-primary" href="mailto:quynbk2k4@gmail.com">Email</a>
    <a class="btn-secondary" href='{{< relref "/cv" >}}'>View CV</a>
    <a class="btn-secondary" href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295" target="_blank" rel="noopener noreferrer">LinkedIn</a>
  </div>
</div>
