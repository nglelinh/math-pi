---
layout: pi_article
issue_slug: "tap1-so11"
volume: 1
issue: 11
year: 2017
slug: "11-hoc-lap-trinh-scratch-bai-5"
section: "Toán của Bi"
title: "Học lập trình Scratch (Bài 5: Thả bóng)"
author: "Bùi Việt Hà"
pages: "51–55"
lang: vi
permalink: /pi/tap1-so11/11-hoc-lap-trinh-scratch-bai-5/
---

Trong Bài 5 của loạt bài học lập trình Scratch, chúng ta cùng xây dựng trò chơi **Thả bóng** (`tha bong.sb2`). Trò chơi gồm hai nhân vật: quả bóng (Ball) rơi từ trên xuống và thanh đỡ (Paddle) di chuyển ngang ở phía dưới màn hình để hứng bóng.

![Giao diện khối lệnh Scratch Bài 5 Thả bóng](/public/pi/tap1-so11/figures/scratch-pong-blocks.svg)

## 1. Điều khiển thanh đỡ (Paddle) từ bàn phím

Trong Scratch có hai cách phổ biến để nhận biết phím bấm điều khiển thanh đỡ sang trái và sang phải:

- **Cách 1 (Sự kiện phím bấm — `when <key> key pressed`):**
  - Khi bấm phím mũi tên trái (`left arrow`): `change x by -10`.
  - Khi bấm phím mũi tên phải (`right arrow`): `change x by 10`.
- **Cách 2 (Cảm biến phím bấm — `key <key> pressed?` trong vòng lặp `forever`):**
  - Liên tục kiểm tra điều kiện `if <key left arrow pressed?> then change x by -10` và `if <key right arrow pressed?> then change x by 10`. Cách này giúp chuyển động của thanh đỡ mượt mà và phản hồi nhanh hơn khi giữ phím.

## 2. Lập trình chuyển động và va chạm của quả bóng (Ball)

Khi bắt đầu trò chơi (`when green flag clicked`), quả bóng được đặt ở mép trên sân khấu với hoành độ ngẫu nhiên:

- Đặt tọa độ ban đầu: `go to x: (pick random -240 to 240) y: 180`.
- Hướng di chuyển xuống dưới: `point in direction 180`.
- Trong vòng lặp `forever`:
  - Di chuyển bóng xuống với tốc độ đều (ví dụ `move 4 steps` hoặc `change y by -4`).
  - **Cảm biến va chạm với thanh đỡ (`touching Paddle?`):** Nếu bóng chạm thanh đỡ, phát âm thanh, đổi hướng nảy lên kèm một góc lệch ngẫu nhiên nhỏ trong khoảng `[-10, 10]` độ để quỹ đạo sinh động hơn, rồi tiếp tục di chuyển.
  - **Điều kiện dừng trò chơi:** Nếu bóng rơi qua thanh đỡ, tức là tung độ của bóng nhỏ hơn tung độ của thanh đỡ (`y position < y position of Paddle`), thực hiện lệnh `stop all` để kết thúc ván chơi.

## 3. Phân biệt các lệnh dừng (`stop`) trong Scratch

Nhóm lệnh điều khiển `stop` có ba lựa chọn quan trọng:

1. **`stop all`**: Dừng toàn bộ tất cả các kịch bản của mọi nhân vật trong chương trình.
2. **`stop this script`**: Chỉ dừng riêng đoạn lệnh hiện tại đang chạy.
3. **`stop other scripts in sprite`**: Dừng tất cả các đoạn lệnh khác của cùng nhân vật đó, giữ lại đoạn lệnh hiện tại.
