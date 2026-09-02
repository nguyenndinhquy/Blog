---
title: "Nguyen Dinh Quy — Data Engineer"
description: "Data Engineer portfolio: pipelines, data modeling, PostgreSQL/PostGIS, and data quality."
type: "home"
hideTitle: true
---

<div class="home-hero">
  <p class="home-hero-kicker">Portfolio · Data Engineer</p>
  <h1 class="home-hero-title">Turn operational data into something people can use</h1>
  <p class="home-hero-lead">I build data flows from raw sources to a place others can query, monitor, and decide from.</p>
  <p class="home-hero-sub">4th-year Information Systems student at HUTECH. This site is a portfolio: projects, skills, and work I have done — not a tutorial blog.</p>
  <div class="home-cta">
    <a class="btn-primary" href='{{< relref "/projects" >}}'>View projects</a>
    <a class="btn-secondary" href='{{< relref "/profile" >}}'>Profile</a>
  </div>
</div>

<div class="home-section">
  <h2>Projects</h2>
  <p>Three case studies from work in progress: fishing-vessel monitoring, a PostGIS model, and a small data product. This is evidence of capability — not a tutorial series.</p>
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
      <p class="project-card-desc">Cards, review events, and scheduling — a small product with a clear data lifecycle.</p>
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
      <p>Take data from devices or APIs, clean it, write it to storage. Prefer runs that are replayable and not double-written.</p>
    </div>
    <div class="home-pillar">
      <h3>Modeling &amp; SQL</h3>
      <p>Choose grain, keys, indexes, and types — especially for time and spatial data on PostgreSQL/PostGIS.</p>
    </div>
    <div class="home-pillar">
      <h3>Quality</h3>
      <p>Catch late points, bad coordinates, or missing fields before a dashboard is wrong. If you cannot observe it, you cannot trust it.</p>
    </div>
  </div>
</div>

<div class="home-section">
  <h2>Path into Data Engineering</h2>
  <p>No jump to “big data”. SQL and small pipelines first, then a warehouse and orchestration.</p>
  <ul class="roadmap-list">
    <li><span class="roadmap-step">Foundation</span><span><strong>Deep SQL + modeling</strong> — grain, keys, SCD, query plans, indexes. Practicing on Nautilus PostgreSQL/PostGIS.</span></li>
    <li><span class="roadmap-step">Processing</span><span><strong>Python ETL</strong> — idempotent loads, backfills, schema-drift checks. The FVMMS-ETL layer is the real exercise.</span></li>
    <li><span class="roadmap-step">Warehouse</span><span><strong>Analytics layer</strong> — keep OLTP apart from fleet-stats marts, then consider a cloud warehouse.</span></li>
    <li><span class="roadmap-step">Ops</span><span><strong>Orchestration &amp; quality</strong> — schedules, data tests, pipeline observability. dbt/Airflow are next, not the current stack.</span></li>
  </ul>
</div>

<div class="home-section home-cta-band">
  <h2>Contact</h2>
  <p>Looking for a junior / intern Data Engineer role. Read a case study, then email if it is a fit.</p>
  <div class="home-cta">
    <a class="btn-primary" href="mailto:quynbk2k4@gmail.com">Email</a>
    <a class="btn-secondary" href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295" target="_blank" rel="noopener noreferrer">LinkedIn</a>
  </div>
</div>
