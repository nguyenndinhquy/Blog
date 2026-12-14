---
title: "Lexinus — học từ vựng lặp lại ngắt quãng"
type: projects
summary: "Thẻ từ, sự kiện ôn tập và lịch ôn — một sản phẩm nhỏ với vòng đời dữ liệu rõ ràng."
tag: "Sản phẩm dữ liệu"
role: "Mô hình dữ liệu, toàn bộ sản phẩm"
stack: "Web app · event log · lập lịch"
weight: 3
toc: true
---

Lexinus là web app học từ vựng theo phương pháp **lặp lại ngắt quãng** (spaced repetition). Nó có mặt trong portfolio dữ liệu vì sản phẩm vận hành dựa trên *sự kiện ôn tập* và *trạng thái lịch ôn*, không chỉ là CRUD từ vựng.

## Bài toán dữ liệu

Người học không chỉ “có một danh sách từ”. Họ tạo ra một chuỗi **lượt ôn**: đúng / sai, lúc nào, khoảng cách lần ôn tới. Nếu chỉ lưu “từ này đang ở mức 3”, bạn mất lịch sử, không giải thích được vì sao lịch ôn thay đổi, và không thể đổi thuật toán sau này.

Tách thành:

- **card** (từ) — dimension
- **review event** — fact append-only
- **schedule state** (interval, ease, due_at) — snapshot hiện tại

## Grain

Một dòng sự kiện = **một câu trả lời của một người dùng trên một thẻ**.

Trạng thái lịch ôn là bảng riêng, cập nhật sau mỗi sự kiện. Không ghi đè sự kiện cũ. “Hôm qua người dùng này ôn bao nhiêu thẻ” được đếm từ bảng fact, không phải từ snapshot.

## Vì sao có trong portfolio Data Engineer

- Có vòng lặp thu nhận (hành vi người dùng) → biến đổi (cập nhật khoảng cách ôn) → phục vụ (hàng đợi thẻ đến hạn).
- Grain và append-only là cùng một nguyên tắc như dữ liệu hành trình tàu, chỉ khác lĩnh vực.
- Phạm vi được giữ nhỏ có chủ đích, để mô hình được hoàn thiện từ đầu đến cuối.

## Phạm vi

Lexinus là sản phẩm cá nhân, nên chạy không cần orchestrator hay warehouse. Trọng tâm là **mô hình sự kiện**: vì sự kiện là append-only, cùng một bảng có thể cấp dữ liệu cho tầng phân tích sau này mà không phải sửa ứng dụng.

Nautilus là dự án Data Engineering chính; Lexinus thể hiện cùng cách tư duy về grain và sự kiện ở một lĩnh vực khác.

<div class="case-links">
  <a class="btn-secondary" href='{{< relref "nautilus" >}}'>Nautilus — dự án chính →</a>
</div>
