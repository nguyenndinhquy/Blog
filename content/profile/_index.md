---
title: "Profile"
type: "single"
description: "Data Engineer — pipelines, data modeling, PostgreSQL/PostGIS"
draft: false
toc: false
hideTitle: true
---

<div class="profile-hero">
  {{< img src="images/avatar.png" alt="Nguyen Dinh Quy" class="profile-hero-avatar" width="120" height="120" >}}
  <h1 class="profile-hero-name">Nguyen Dinh Quy</h1>
  <p class="profile-hero-tagline">Data Engineer — pipelines, modeling, data quality</p>
  <div class="profile-social-links">
    <a href="https://github.com/nguyenndinhquy" target="_blank" rel="noopener noreferrer" class="profile-social-btn" aria-label="GitHub">
      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.531 1.032 1.531 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0 1 12 6.844a9.59 9.59 0 0 1 2.504.337c1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.02 10.02 0 0 0 22 12.017C22 6.484 17.522 2 12 2z"/></svg>
      GitHub
    </a>
    <a href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295" target="_blank" rel="noopener noreferrer" class="profile-social-btn" aria-label="LinkedIn">
      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
      LinkedIn
    </a>
    <a href="mailto:quynbk2k4@gmail.com" class="profile-social-btn" aria-label="Email">
      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/></svg>
      Email
    </a>
    <a href="https://hutech.edu.vn" target="_blank" rel="noopener noreferrer" class="profile-social-btn" aria-label="HUTECH">
      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg>
      HUTECH
    </a>
  </div>
</div>

<div class="profile-section">
  <h2>About</h2>
  <p class="profile-focus">I turn messy operational data into a clean source that people can query and trust.</p>
  <p>4th-year Information Systems student at HUTECH. Backend and SQL are the foundation. The direction is Data Engineering: ingest, model, serve, quality.</p>
  <p>The thesis — <a href='{{< relref "/projects/nautilus" >}}'>Nautilus (FVMMS)</a> — is the main proof: vessel signals → ETL → PostgreSQL/PostGIS → dashboard and mobile.</p>
</div>

<div class="profile-section">
  <h2>Capabilities</h2>
  <p>Each item is tied to work on a project, not a technology list.</p>
  <div class="capability-list">
    <article class="capability">
      <h3>SQL &amp; data modeling</h3>
      <p>Freeze grain, keys, geometry types, btree/GIST indexes, and split operational tables from stats tables.</p>
      <p class="capability-proof">Proof: <a href='{{< relref "/projects/fvmms-schema" >}}'>PostGIS schema</a></p>
      <div class="skill-badges">
        <span class="skill-badge">PostgreSQL</span>
        <span class="skill-badge">PostGIS</span>
        <span class="skill-badge">SQL</span>
        <span class="skill-badge">Data modeling</span>
      </div>
    </article>
    <article class="capability">
      <h3>Pipelines &amp; ingest</h3>
      <p>Take dirty device signals (UDP/NMEA), clean them, write replayably — parsing does not live in the API.</p>
      <p class="capability-proof">Proof: <a href='{{< relref "/projects/nautilus" >}}'>Nautilus</a></p>
      <div class="skill-badges">
        <span class="skill-badge">Python</span>
        <span class="skill-badge">ETL / ELT</span>
        <span class="skill-badge">NMEA / VMS</span>
      </div>
    </article>
    <article class="capability">
      <h3>Serving data</h3>
      <p>APIs read cleaned data, run spatial queries, and feed a dashboard and mobile client.</p>
      <p class="capability-proof">Proof: <a href='{{< relref "/projects/nautilus" >}}'>Nautilus</a></p>
      <div class="skill-badges">
        <span class="skill-badge">Node.js</span>
        <span class="skill-badge">REST API</span>
        <span class="skill-badge">Docker</span>
        <span class="skill-badge">Git</span>
      </div>
    </article>
    <article class="capability">
      <h3>Data product</h3>
      <p>Split dimension / append-only events / schedule snapshot — the same grain discipline on a small product.</p>
      <p class="capability-proof">Proof: <a href='{{< relref "/projects/lexinus" >}}'>Lexinus</a></p>
    </article>
  </div>
</div>

<div class="profile-section">
  <h2>Featured projects</h2>
  <div class="project-cards">
    <article class="project-card">
      <p class="project-card-tag">Pipeline · PostGIS</p>
      <h3 class="project-card-title">Nautilus — vessel monitoring</h3>
      <p class="project-card-desc">Thesis system: simulated VMS signals through ETL into PostGIS, then voyage monitoring and restricted-zone alerts.</p>
      <p class="project-card-role"><strong>Role:</strong> Data design, ETL, backend</p>
      <div class="project-card-links">
        <a href='{{< relref "/projects/nautilus" >}}' class="project-card-link">Case study</a>
        <a href="https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System" target="_blank" rel="noopener noreferrer" class="project-card-link">GitHub</a>
      </div>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Data modeling</p>
      <h3 class="project-card-title">PostGIS schema for telemetry</h3>
      <p class="project-card-desc">Vessel-position grain, restricted zones, spatial indexes, and the line between operational data and stats.</p>
      <p class="project-card-role"><strong>Role:</strong> Data modeling, SQL</p>
      <a href='{{< relref "/projects/fvmms-schema" >}}' class="project-card-link">Case study</a>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Data product</p>
      <h3 class="project-card-title">Lexinus</h3>
      <p class="project-card-desc">Spaced-repetition vocabulary product: cards, review events, scheduling.</p>
      <p class="project-card-role"><strong>Role:</strong> Data model, full product</p>
      <a href='{{< relref "/projects/lexinus" >}}' class="project-card-link">Case study</a>
    </article>
  </div>
</div>

<div class="profile-section">
  <h2>Education</h2>
  <div class="edu-item">
    <p class="edu-place">HUTECH University of Technology</p>
    <p>Information Systems · Faculty of IT · 4th year</p>
    <p>Thesis: Nautilus fishing-vessel monitoring (FVMMS) — data design, ETL, PostGIS.</p>
  </div>
</div>

<div class="profile-section">
  <h2>Learning next</h2>
  <p>Current stack: PostgreSQL/PostGIS, Python ETL, Node.js, Docker. Next — not claimed as production skills yet:</p>
  <ul class="learning-list">
    <li>Query plans: explain indexes, joins, and grain</li>
    <li>Idempotent Python pipelines with backfill and schema checks</li>
    <li>An analytics layer separate from OLTP before a cloud warehouse</li>
    <li>dbt / Airflow and data-quality tests</li>
  </ul>
</div>

<div class="profile-section">
  <h2>Certificates</h2>
  <p>English B1. The certificates below are networking and JavaScript foundations — not Data Engineer credentials.</p>
  <div class="certificate-container">
    <div class="certificate-item">
      {{< img src="images/CertifyNetworkingBasic.png" alt="Network Basic certificate" class="certificate-image" width="320" height="240" loading="lazy" decoding="async" tabindex="0" >}}
      <p class="certificate-title">Network Basic</p>
    </div>
    <div class="certificate-item">
      {{< img src="images/CertifyJavascriptEssensial1.png" alt="Javascript Essential 1 certificate" class="certificate-image" width="320" height="240" loading="lazy" decoding="async" tabindex="0" >}}
      <p class="certificate-title">Javascript Essential 1</p>
    </div>
    <div class="certificate-item">
      {{< img src="images/CertifyJavascriptEssensial2.png" alt="Javascript Essential 2 certificate" class="certificate-image" width="320" height="240" loading="lazy" decoding="async" tabindex="0" >}}
      <p class="certificate-title">Javascript Essential 2</p>
    </div>
  </div>
</div>

<div class="profile-section">
  <h2>Contact</h2>
  <p>Looking for a junior / intern Data Engineer role. Full write-ups live under <a href='{{< relref "/projects" >}}'>Projects</a>.</p>
  <div class="home-cta" style="justify-content: flex-start; margin-top: 0.75rem;">
    <a class="btn-primary" href="mailto:quynbk2k4@gmail.com">Email</a>
    <a class="btn-secondary" href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295" target="_blank" rel="noopener noreferrer">LinkedIn</a>
    <a class="btn-secondary" href="https://github.com/nguyenndinhquy" target="_blank" rel="noopener noreferrer">GitHub</a>
  </div>
</div>

<div id="myModal" class="modal" role="dialog" aria-modal="true" aria-label="View certificate">
  <button type="button" class="modal-close" aria-label="Close">&times;</button>
  <img class="modal-content" id="img01" alt="" />
</div>
