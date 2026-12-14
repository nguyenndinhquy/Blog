---
title: "Schema PostGIS cho dữ liệu hành trình tàu"
type: projects
summary: "Grain của vị trí tàu, vùng cấm, spatial index, và tách dữ liệu vận hành khỏi dữ liệu thống kê."
tag: "Mô hình dữ liệu"
role: "Mô hình dữ liệu, SQL"
stack: "PostgreSQL · PostGIS · SQL"
weight: 2
toc: true
---

Bài này là **mô hình dữ liệu** phía sau [Nautilus]({{< relref "nautilus" >}}). Pipeline giải thích *dữ liệu đi đâu*. Schema giải thích *một dòng dữ liệu có nghĩa là gì*.

## Grain

Grain của dữ liệu hành trình là **một vị trí của một tàu tại một thời điểm**:

- tàu nào (`vessel_id`)
- khi nào (`event_time`, UTC)
- ở đâu (`geom`, 4326)
- tốc độ / hướng nếu có
- nguồn gói tin (thiết bị, câu NMEA)

“Chuyến đi” không phải grain của bảng vị trí. Chuyến đi là dữ liệu dẫn xuất: ghép các điểm theo tàu + khoảng thời gian + vào/rời cảng hoặc mất tín hiệu.

Nếu trộn grain (một dòng vừa là điểm vừa là chuyến), thống kê đội tàu sẽ bị đếm trùng.

## Thực thể chính

| Thực thể | Loại | Ghi chú |
|---|---|---|
| `vessel` | Dimension | Định danh, chủ tàu, trạng thái đăng ký |
| `vessel_position` | Event fact | Grain theo điểm; append-only khi có thể |
| `restricted_zone` | Spatial dimension | Đa giác vùng hạn chế / vùng cấm |
| `zone_incident` | Derived fact | Tàu ở trong hoặc cắt qua vùng, kèm thời điểm vào/ra |
| `voyage` | Derived fact | Dựng từ chuỗi điểm |

Không nhét đa giác vùng vào dòng của tàu dưới dạng JSON. Đa giác thay đổi theo quy định; một sự cố phải giữ phiên bản vùng tại thời điểm nó xảy ra.

## Lựa chọn SQL / PostGIS

**Kiểu geometry.** Vị trí dùng `geography(Point, 4326)` khi cần đo theo mét; đa giác vùng dùng cùng SRID. Trộn 4326 và 3857 trên một cột sẽ sai mà không báo lỗi.

**Index.** Bảng điểm lớn cần btree `(vessel_id, event_time)` cho câu hỏi “tàu này đã ở đâu”, và GIST `geom` cho câu hỏi “tàu nào đang trong vùng này”. Một index không phục vụ được cả hai.

**Idempotency.** Cùng một câu NMEA có thể đến hai lần. Khóa tự nhiên khả thi: `(vessel_id, event_time, source_hash)`. Upsert theo khóa đó; không `INSERT` mù.

**Dữ liệu đến trễ.** Gói tin đến trễ không được ghi đè dữ liệu mới hơn nếu thời điểm *sự kiện* của nó cũ hơn. `ingested_at` tách khỏi `event_time`. Watermark của ETL theo `event_time`, không theo đồng hồ nhận.

**Không UPDATE vị trí cũ**, trừ khi là một lần hiệu chỉnh có chủ đích. Một hành trình là chuỗi append-only.

## Vận hành và thống kê

Dashboard đặt ra hai loại câu hỏi khác nhau:

1. **Vận hành:** tàu này *đang* ở đâu, có trong vùng cấm không — điểm mới nhất + spatial join.
2. **Thống kê:** số giờ trong vùng theo tuần, quãng đường của đội tàu, mật độ trên lưới — không nên quét bảng `vessel_position` thô mỗi lần.

Thiết kế: giữ OLTP/PostGIS cho (1); xây bảng dẫn xuất cho (2) — `daily_vessel_stats`, `zone_incident`. Đó là hạt giống của một mart, và là ranh giới giúp việc thêm tầng dbt hay cloud warehouse sau này chỉ là bổ sung, không phải viết lại.

## Bước tiếp theo

- Partition theo thời gian khi bảng điểm đủ lớn
- SCD cho chủ tàu / thông tin đăng ký
- Kiểm thử tự động: SRID, geom null, điểm nằm trong đất liền
- View mart ổn định cho dashboard thống kê

<div class="case-links">
  <a class="btn-primary" href='{{< relref "nautilus" >}}'>← Pipeline Nautilus</a>
</div>
