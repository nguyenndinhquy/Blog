---
title: "Nautilus — giám sát tàu cá"
type: projects
summary: "Tín hiệu VMS (UDP/NMEA) đi qua ETL vào PostgreSQL/PostGIS, rồi phục vụ dashboard và ứng dụng di động."
tag: "Pipeline · PostGIS"
role: "Thiết kế dữ liệu, ETL, backend"
stack: "PostgreSQL · PostGIS · ETL · Node.js · Docker"
weight: 1
toc: true
---

Hệ thống khóa luận: theo dõi hành trình tàu cá, cảnh báo khi vào vùng cấm, phục vụ ngư dân (mobile) và cán bộ giám sát (dashboard).

Tài liệu tổng: [Nautilus Fisheries Vessel Monitoring System](https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System).

## Bài toán dữ liệu

Tàu phát vị trí liên tục. Dữ liệu không đến dưới dạng một bảng sạch: đó là các câu NMEA qua UDP, thường đến trễ, bị trùng, thiếu trường hoặc lệch tọa độ. Nếu ghi thẳng vào API rồi vẽ bản đồ, dashboard sẽ sai mà không ai nhận ra.

Vì vậy thu nhận dữ liệu phải là một tầng riêng: nhận → làm sạch → lưu ở dạng truy vấn không gian được → rồi mới phục vụ client.

## Luồng dữ liệu

```mermaid
graph LR
    A[VMS-Virtual / tín hiệu NMEA] -->|UDP| B[FVMMS-ETL]
    B -->|dữ liệu sạch| C[(PostgreSQL / PostGIS)]
    C -->|truy vấn không gian| D[Nautilus Backend]
    D -->|REST / Socket| E[Mobile]
    D -->|REST / Socket| F[Web dashboard]
```

| Tầng | Nhiệm vụ | Công nghệ |
|---|---|---|
| Nguồn | Thiết bị VMS mô phỏng, phát NMEA | VMS-Virtual |
| Xử lý | Parse, lọc, chuẩn hóa, ghi | FVMMS-ETL |
| Lưu trữ | Vị trí, tàu, vùng cấm | PostgreSQL + PostGIS |
| Phục vụ | API, xác thực, truy vấn GIS | Node.js backend |
| Sử dụng | Giám sát, cảnh báo, thống kê đội tàu | Mobile + dashboard |

## Lựa chọn thiết kế

**PostGIS thay vì lat/lng kiểu float.** Cảnh báo vùng cấm là bài toán không gian: điểm trong đa giác, khoảng cách, quỹ đạo. `geometry`/`geography` cùng index GIST là lý do chọn PostgreSQL làm nơi lưu trữ.

**ETL nằm ngoài API.** Backend không parse UDP. Tầng thu nhận có thể chạy lại; backend chỉ đọc dữ liệu đã làm sạch. Đó là ranh giới của Data Engineering: pipeline không phải là controller.

**UDP/NMEA là hình dạng thật của nguồn dữ liệu.** VMS ngoài biển không gửi JSON qua REST. Parse câu NMEA và xử lý gói tin sai thứ tự chính là công việc. Không được giả định mỗi request là một sự kiện sạch.

**Docker và GitHub Actions.** Cơ sở dữ liệu và extension PostGIS chạy trong container, nên mọi môi trường đều dựng lại được bằng một lệnh.

## Trạng thái

Dự án khóa luận đang phát triển, hoàn thành vào tháng 1/2027.

- **Đã xây dựng:** mô hình lưu trữ, luồng ETL, API cho bản đồ và cảnh báo, tách module (tài liệu tổng / backend / mobile / dashboard).
- **Tiếp theo:** kiểm thử dữ liệu tự động, orchestration theo lịch, và các mart thống kê tách khỏi OLTP — đã thiết kế trong case study [Schema PostGIS]({{< relref "fvmms-schema" >}}).

## Bài học chính

- Cố định grain của một “điểm tàu” trước khi viết API.
- Dữ liệu thiết bị luôn bẩn. Đó là lý do pipeline tồn tại.
- Truy vấn không gian và truy vấn vận hành không dùng chung một chiến lược index.
- Tách thu nhận khỏi phục vụ từ sớm, nếu không sau này không thể backfill.

<div class="case-links">
  <a class="btn-primary" href="https://github.com/nguyenndinhquy/Nautilus-Fisheries-Vessel-Monitoring-System" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
  <a class="btn-secondary" href='{{< relref "fvmms-schema" >}}'>Schema PostGIS →</a>
</div>
