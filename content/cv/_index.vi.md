---
title: "CV"
type: "cv"
description: "Nguyễn Đình Quý — CV Data Engineer"
toc: false
---

<header class="cv-header">
  {{< img src="images/avatar.png" alt="Nguyễn Đình Quý" class="cv-avatar" width="96" height="96" >}}
  <div>
    <h1 class="cv-name">Nguyễn Đình Quý</h1>
    <p class="cv-role">Data Engineer (Thực tập / Junior)</p>
    <ul class="cv-contact">
      <li><a href="mailto:quynbk2k4@gmail.com">quynbk2k4@gmail.com</a></li>
      <li><a href="https://www.linkedin.com/in/nguyen-dinh-quy-3135aa295">linkedin.com/in/nguyen-dinh-quy-3135aa295</a></li>
      <li><a href="https://github.com/nguyenndinhquy">github.com/nguyenndinhquy</a></li>
      <li><a href="https://nguyenndinhquy.github.io/Blog/">nguyenndinhquy.github.io/Blog</a></li>
    </ul>
  </div>
</header>

<section class="cv-section">
  <h2>Tóm tắt</h2>
  <p>Sinh viên năm cuối ngành Hệ thống Thông tin (tốt nghiệp tháng 1/2027), định hướng Data Engineering. Tôi xây dựng pipeline thu nhận tín hiệu thô từ thiết bị, làm sạch và lưu vào PostgreSQL/PostGIS để phục vụ dashboard và ứng dụng. Thế mạnh: SQL, mô hình hóa dữ liệu, thiết kế luồng thu nhận idempotent và có thể chạy lại.</p>
</section>

<section class="cv-section">
  <h2>Kỹ năng</h2>
  <dl class="skill-table">
    <div><dt>Ngôn ngữ</dt><dd>SQL, Python, JavaScript (Node.js)</dd></div>
    <div><dt>Dữ liệu</dt><dd>PostgreSQL, PostGIS, mô hình hóa dữ liệu, ETL / ELT, dữ liệu hành trình NMEA / VMS</dd></div>
    <div><dt>Backend</dt><dd>REST APIs, WebSocket, Node.js</dd></div>
    <div><dt>Công cụ</dt><dd>Docker, Git, GitHub Actions</dd></div>
    <div><dt>Đang học</dt><dd>dbt, Airflow, kiểm thử chất lượng dữ liệu, tối ưu query plan</dd></div>
  </dl>
</section>

<section class="cv-section">
  <h2>Dự án</h2>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Nautilus — Hệ thống giám sát hành trình tàu cá (khóa luận)</h3>
      <span class="cv-item-meta">Thiết kế dữ liệu · ETL · Backend</span>
    </div>
    <ul>
      <li>Thiết kế tầng thu nhận: parse tín hiệu VMS (NMEA qua UDP), lọc, chuẩn hóa và nạp vào PostgreSQL/PostGIS.</li>
      <li>Tách ETL khỏi API để có thể chạy lại và backfill dữ liệu mà không ảnh hưởng tầng phục vụ.</li>
      <li>Xây dựng API REST/Socket bằng Node.js với truy vấn không gian cho bản đồ hành trình và cảnh báo vùng cấm, cấp dữ liệu cho web dashboard và ứng dụng di động.</li>
      <li>Đóng gói môi trường PostgreSQL/PostGIS bằng Docker và GitHub Actions để dựng lại được ở mọi nơi.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/nautilus" >}}'>Chi tiết dự án</a> · <a href="https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System">GitHub</a></p>
  </article>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Schema PostGIS cho dữ liệu hành trình tàu</h3>
      <span class="cv-item-meta">Mô hình dữ liệu · SQL</span>
    </div>
    <ul>
      <li>Xác định grain vị trí (một tàu, một điểm, một thời điểm) và tách dimension, event fact và derived fact.</li>
      <li>Kết hợp index btree <code>(vessel_id, event_time)</code> và GIST <code>geom</code> cho truy vấn hành trình và điểm trong vùng.</li>
      <li>Thiết kế upsert idempotent theo khóa tự nhiên và xử lý dữ liệu đến trễ dựa trên <code>event_time</code> so với <code>ingested_at</code>.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/fvmms-schema" >}}'>Chi tiết dự án</a></p>
  </article>

  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Lexinus — ứng dụng học từ vựng lặp lại ngắt quãng</h3>
      <span class="cv-item-meta">Mô hình dữ liệu · Toàn bộ sản phẩm</span>
    </div>
    <ul>
      <li>Mô hình hóa thẻ từ là dimension, lượt ôn là event fact append-only, lịch ôn là snapshot trạng thái hiện tại.</li>
      <li>Xây dựng vòng thu nhận → biến đổi → phục vụ: sự kiện ôn tập cập nhật khoảng cách ôn và điều khiển hàng đợi thẻ đến hạn.</li>
    </ul>
    <p class="cv-item-link"><a href='{{< relref "/projects/lexinus" >}}'>Chi tiết dự án</a></p>
  </article>
</section>

<section class="cv-section">
  <h2>Học vấn</h2>
  <article class="cv-item">
    <div class="cv-item-head">
      <h3>Trường Đại học Công nghệ TP.HCM (HUTECH)</h3>
      <span class="cv-item-meta">Dự kiến tốt nghiệp: tháng 1/2027</span>
    </div>
    <p>Ngành Hệ thống Thông tin · Khoa Công nghệ Thông tin</p>
    <p>Khóa luận: Hệ thống giám sát hành trình tàu cá Nautilus (FVMMS) — thiết kế dữ liệu, ETL, PostGIS.</p>
  </article>
</section>

<section class="cv-section">
  <h2>Chứng chỉ &amp; ngoại ngữ</h2>
  <ul>
    <li>Networking Basics · JavaScript Essentials 1 · JavaScript Essentials 2</li>
    <li>Tiếng Anh (B1) · Tiếng Việt (bản ngữ)</li>
  </ul>
</section>
