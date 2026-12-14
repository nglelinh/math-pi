---
layout: pi_article
issue_slug: "tap2-so07"
volume: 2
issue: 7
year: 2018
slug: "12-hoc-lap-trinh-scratch-bai-13"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 13: Bút vẽ tự do"
author: "Bùi Việt Hà"
pages: "60–64"
lang: vi
permalink: /pi/tap2-so07/12-hoc-lap-trinh-scratch-bai-13/
---

**Mục tiêu bài học:**
- Biết cách kiểm soát thao tác kéo thả chuột (`mouse down?`, `go to mouse-pointer`).
- Thiết kế chương trình vẽ tự do (`But ve tu do.sb2`) với bảng chọn màu, nút xóa màn hình (`Clear`) và thanh trượt điều chỉnh nét vẽ ngay trên sân khấu.

## 1. Thiết kế nhân vật Bút vẽ và chế độ vẽ tự do

Nhân vật chính là chiếc Bút vẽ; khi thiết kế trang phục (Costume), cần đặt **tâm của nhân vật** nằm ngay tại **đầu ngòi bút** để nét mực xuất hiện đúng vị trí con trỏ chuột.

![Khối lệnh Scratch Bài 13 Bút vẽ tự do](/public/pi/tap2-so07/figures/scratch-free-draw-blocks.svg)

Trong vòng lặp `forever` của Bút vẽ:
- Liên tục di chuyển bút tới con trỏ chuột: `go to [mouse-pointer]`.
- Cập nhật kích thước nét vẽ theo biến `Width`: `set pen size to (Width)`.
- Nếu người dùng nhấn giữ chuột (`mouse down?`) thì hạ bút (`pen down`) để vẽ; ngược lại thì nhấc bút (`pen up`).

## 2. Thiết lập bảng màu, nút Clear và thanh trượt `Width`

- **Bảng màu:** Tạo các nhân vật nút tròn (đỏ, xanh lục, vàng, xanh lam...) bằng công cụ vẽ vector; khi bấm vào nút màu nào (`when this sprite clicked`), phát thông điệp hoặc đổi màu bút tương ứng (`set pen color to ...`).
- **Nút Clear:** Tạo nút elip có chữ `Clear`; khi nhấn vào sẽ thực hiện lệnh `clear` để xóa sạch sân khấu.
- **Điều chỉnh kích thước nét bút:** Tạo biến dùng chung `Width`, cho hiển thị trên màn hình rồi nháy chuột phải vào biến chọn chế độ **Slider** (thanh trượt) và đặt giới hạn giá trị phù hợp (ví dụ từ 1 đến 30).
