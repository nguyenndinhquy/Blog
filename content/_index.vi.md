---
title: "Nguyễn Đình Quý — Data Engineer"
description: "Portfolio Data Engineer: pipeline dữ liệu, mô hình dữ liệu, PostgreSQL/PostGIS và chất lượng dữ liệu."
type: "home"
hideTitle: true
---

<div class="home-hero">
  {{< img src="images/avatar.png" alt="Nguyễn Đình Quý" class="home-hero-avatar" width="96" height="96" >}}
  <p class="home-hero-kicker">Data Engineer · Tìm vị trí thực tập &amp; junior</p>
  <h1 class="home-hero-title">Nguyễn Đình Quý</h1>
  <p class="home-hero-lead">Tôi xây dựng pipeline dữ liệu: nhận tín hiệu thô từ thiết bị, làm sạch, rồi đưa vào PostgreSQL/PostGIS để mọi người có thể truy vấn, giám sát và ra quyết định.</p>
  <p class="home-hero-sub">Hệ thống Thông tin · Đại học HUTECH · Tốt nghiệp tháng 1/2027</p>
  <ul class="hero-stack" aria-label="Công nghệ chính">
    <li>SQL</li>
    <li>Python</li>
    <li>PostgreSQL / PostGIS</li>
    <li>ETL</li>
    <li>Docker</li>
  </ul>
  <div class="home-cta">
    <a class="btn-primary" href='{{< relref "/projects" >}}'>Xem dự án</a>
    <a class="btn-secondary" href='{{< relref "/cv" >}}'>Xem CV</a>
    <a class="btn-secondary" href="mailto:quynbk2k4@gmail.com">Gửi email</a>
  </div>
</div>

<div class="home-section">
  <h2>Dự án</h2>
  <p>Ba case study xoay quanh hệ thống khóa luận của tôi: pipeline giám sát tàu cá, mô hình PostGIS phía sau nó, và một sản phẩm học từ vựng xây trên mô hình sự kiện.</p>
  <div class="project-cards">
    <article class="project-card">
      <p class="project-card-tag">Pipeline · PostGIS</p>
      <h3 class="project-card-title">Nautilus — giám sát tàu cá</h3>
      <p class="project-card-desc">Tín hiệu VMS (UDP/NMEA) đi qua ETL vào PostgreSQL/PostGIS, rồi phục vụ dashboard và ứng dụng di động.</p>
      <p class="project-card-role"><strong>Vai trò:</strong> Thiết kế dữ liệu, ETL, backend</p>
      <a class="project-card-link" href='{{< relref "/projects/nautilus" >}}'>Xem chi tiết dự án</a>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Mô hình dữ liệu</p>
      <h3 class="project-card-title">Schema PostGIS cho dữ liệu hành trình</h3>
      <p class="project-card-desc">Grain của vị trí tàu, vùng cấm, spatial index, và tách dữ liệu vận hành khỏi dữ liệu thống kê.</p>
      <p class="project-card-role"><strong>Vai trò:</strong> Mô hình dữ liệu, SQL</p>
      <a class="project-card-link" href='{{< relref "/projects/fvmms-schema" >}}'>Xem chi tiết dự án</a>
    </article>
    <article class="project-card">
      <p class="project-card-tag">Sản phẩm dữ liệu</p>
      <h3 class="project-card-title">Lexinus — học từ vựng lặp lại ngắt quãng</h3>
      <p class="project-card-desc">Thẻ từ, sự kiện ôn tập chỉ ghi thêm (append-only) và lịch ôn — một sản phẩm xây trên mô hình sự kiện rõ ràng.</p>
      <p class="project-card-role"><strong>Vai trò:</strong> Mô hình dữ liệu, toàn bộ sản phẩm</p>
      <a class="project-card-link" href='{{< relref "/projects/lexinus" >}}'>Xem chi tiết dự án</a>
    </article>
  </div>
</div>

<div class="home-section">
  <h2>Tôi tập trung vào</h2>
  <div class="home-pillars">
    <div class="home-pillar">
      <h3>Pipeline</h3>
      <p>Lấy dữ liệu từ thiết bị hoặc API, làm sạch và ghi vào kho lưu trữ. Mỗi lần chạy đều có thể chạy lại mà không ghi trùng.</p>
    </div>
    <div class="home-pillar">
      <h3>Mô hình hóa &amp; SQL</h3>
      <p>Chọn grain, khóa, index và kiểu dữ liệu — đặc biệt với dữ liệu thời gian và không gian trên PostgreSQL/PostGIS.</p>
    </div>
    <div class="home-pillar">
      <h3>Chất lượng dữ liệu</h3>
      <p>Bắt các điểm đến trễ, tọa độ sai, trường bị thiếu trước khi dashboard hiển thị sai. Không quan sát được thì không thể tin được.</p>
    </div>
  </div>
</div>

<div class="home-section">
  <h2>Lộ trình phát triển</h2>
  <p>Nền tảng vững trước, mở rộng sau: SQL và pipeline, rồi đến kho dữ liệu và orchestration.</p>
  <ul class="roadmap-list">
    <li><span class="roadmap-step">Nền tảng</span><span><strong>SQL + mô hình hóa</strong> — grain, khóa, SCD, query plan, index. Thực hành trên cơ sở dữ liệu PostgreSQL/PostGIS của Nautilus.</span></li>
    <li><span class="roadmap-step">Xử lý</span><span><strong>Python ETL</strong> — nạp dữ liệu idempotent, backfill, kiểm tra schema drift, thực hành ở tầng FVMMS-ETL.</span></li>
    <li><span class="roadmap-step">Kho dữ liệu</span><span><strong>Tầng phân tích</strong> — các mart thống kê đội tàu tách khỏi OLTP, sẵn sàng cho cloud warehouse.</span></li>
    <li><span class="roadmap-step">Tiếp theo</span><span><strong>Orchestration &amp; chất lượng</strong> — dbt, Airflow, kiểm thử dữ liệu và giám sát pipeline.</span></li>
  </ul>
</div>

<div class="home-section home-cta-band">
  <h2>Liên hệ</h2>
  <p>Tôi đang tìm vị trí thực tập hoặc junior Data Engineer — tốt nghiệp tháng 1/2027.</p>
  <div class="home-cta">
    <a class="btn-primary" href="mailto:quynbk2k4@gmail.com">Email</a>
    <a class="btn-secondary" href='{{< relref "/cv" >}}'>Xem CV</a>
    <a class="btn-secondary" href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295" target="_blank" rel="noopener noreferrer">LinkedIn</a>
  </div>
</div>
