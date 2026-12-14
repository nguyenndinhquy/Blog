---
title: "CV"
type: "cv"
description: "Nguyen Dinh Quy — Data Engineer CV"
toc: false
---

<header class="cv-header">
  {{< img src="images/avatar.png" alt="Nguyen Dinh Quy" class="cv-avatar" width="96" height="96" >}}
  <div>
    <h1 class="cv-name">Nguyen Dinh Quy</h1>
    <p class="cv-role">Data Engineer (Intern / Junior)</p>
    <ul class="cv-contact">
      <li><a href="mailto:quynbk2k4@gmail.com">quynbk2k4@gmail.com</a></li>
      <li><a href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295">linkedin.com/in/nguyen-dinh-quy-3135aa295</a></li>
      <li><a href="https://github.com/nguyenndinhquy">github.com/nguyenndinhquy</a></li>
      <li><a href="https://nguyenndinhquy.github.io/Blog/">nguyenndinhquy.github.io/Blog</a></li>
    </ul>
  </div>
</header>

<section class="cv-section">
  <h2>Summary</h2>
  <p>Final-year Information Systems student (graduating January 2027) focused on Data Engineering. I build pipelines that ingest raw device signals, clean them, and store them in PostgreSQL/PostGIS for dashboards and apps. Strong in SQL, data modeling, and designing idempotent, replayable ingest.</p>
</section>

<section class="cv-section">
  <h2>Skills</h2>
  <dl class="skill-table">
    <div><dt>Languages</dt><dd>SQL, Python, JavaScript (Node.js)</dd></div>
    <div><dt>Data</dt><dd>PostgreSQL, PostGIS, data modeling, ETL / ELT, NMEA / VMS telemetry</dd></div>
    <div><dt>Backend</dt><dd>REST APIs, WebSocket, Node.js</dd></div>
    <div><dt>Tooling</dt><dd>Docker, Git, GitHub Actions</dd></div>
    <div><dt>Learning</dt><dd>dbt, Airflow, data-quality testing, query-plan tuning</dd></div>
  </dl>
</section>

<section class="cv-section">
  <h2>Projects</h2>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Nautilus — Fisheries Vessel Monitoring System (thesis)</h3>
      <span class="cv-item-meta">Data design · ETL · Backend</span>
    </div>
    <ul>
      <li>Designed an ingest layer that parses VMS signals (NMEA over UDP), filters and normalizes them, and loads them into PostgreSQL/PostGIS.</li>
      <li>Kept ETL separate from the API so ingest can be replayed and backfilled without touching the serving layer.</li>
      <li>Built Node.js REST/Socket APIs with spatial queries for voyage maps and restricted-zone alerts, feeding a web dashboard and a mobile app.</li>
      <li>Made the PostgreSQL/PostGIS environment reproducible with Docker and GitHub Actions.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/nautilus" >}}'>Case study</a> · <a href="https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System">GitHub</a></p>
  </article>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>PostGIS schema for vessel telemetry</h3>
      <span class="cv-item-meta">Data modeling · SQL</span>
    </div>
    <ul>
      <li>Defined the position grain (one vessel, one point, one time) and separated dimensions, event facts, and derived facts.</li>
      <li>Combined btree <code>(vessel_id, event_time)</code> and GIST <code>geom</code> indexes for track and point-in-zone queries.</li>
      <li>Designed idempotent upserts on a natural key and late-data handling based on <code>event_time</code> versus <code>ingested_at</code>.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/fvmms-schema" >}}'>Case study</a></p>
  </article>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Lexinus — spaced-repetition vocabulary app</h3>
      <span class="cv-item-meta">Data model · Full product</span>
    </div>
    <ul>
      <li>Modeled cards as a dimension, reviews as an append-only event fact, and scheduling as a current-state snapshot.</li>
      <li>Built the ingest → transform → serve loop: review events update intervals and drive the due-card queue.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/lexinus" >}}'>Case study</a></p>
  </article>
</section>

<section class="cv-section">
  <h2>Education</h2>
  <article class="cv-item">
    <div class="cv-item-head">
      <h3>HUTECH University of Technology</h3>
      <span class="cv-item-meta">Expected graduation: January 2027</span>
    </div>
    <p>Information Systems · Faculty of Information Technology</p>
    <p>Thesis: Nautilus fishing-vessel monitoring system (FVMMS) — data design, ETL, PostGIS.</p>
  </article>
</section>

<section class="cv-section">
  <h2>Certificates &amp; languages</h2>
  <ul>
    <li>Networking Basics · JavaScript Essentials 1 · JavaScript Essentials 2</li>
    <li>English (B1) · Vietnamese (native)</li>
  </ul>
</section>
