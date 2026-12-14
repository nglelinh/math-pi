---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "13-hoc-lap-trinh-scratch-bai-9"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 9: Thầy giáo và em"
author: "Bùi Việt Hà"
pages: "59–64"
lang: vi
permalink: /pi/tap2-so03/13-hoc-lap-trinh-scratch-bai-9/
---

**Mục tiêu bài học:**
- Biết cách giúp nhân vật giao tiếp hai chiều với người sử dụng thông qua lệnh `ask ... and wait` và biến hệ thống `answer`.
- Hiểu khái niệm, ý nghĩa và cách tạo **biến nhớ** (`Variable`) trong Scratch.

## 1. Tương tác với người dùng bằng `ask` và `answer`

Khác với lệnh `say` chỉ truyền thông tin một chiều, lệnh `ask [câu hỏi] and wait` (trong nhóm `Sensing`) khiến nhân vật đặt câu hỏi và hiển thị ô nhập liệu để chờ người dùng gõ từ bàn phím rồi nhấn `ENTER`. Dữ liệu vừa nhập được lưu tự động vào biến nhớ hệ thống `answer`.

- *Ví dụ:* Khi bấm cờ xanh, `ask [Chào bạn, bạn tên là gì?] and wait`, sau đó `say (join [Xin chào bạn ] (answer)) for 2 secs`.

## 2. Biến nhớ (`Variable`) là gì?

Ngoài biến hệ thống `answer`, người lập trình có thể tự tạo biến nhớ riêng để lưu trữ số hoặc chữ trong bộ nhớ:

1. Vào nhóm lệnh **Data** và nhấn **Make a Variable**.
2. Đặt tên biến (ví dụ `m`, `n`, `ch`, `Scoring`) và chọn phạm vi **For all sprites** (biến dùng chung) hoặc **For this sprite only** (biến cục bộ), rồi nhấn **OK**.

## 3. Chương trình "Thầy giáo và em" kiểm tra phép cộng

Thầy giáo lần lượt ra 10 câu hỏi tính tổng hai số ngẫu nhiên $$m, n \in [1, 20]$$, kiểm tra đáp án của học sinh và chấm điểm vào biến `Scoring`:

![Khối lệnh Scratch Bài 9 Thầy giáo và em](/public/pi/tap2-so03/figures/scratch-ask-answer-blocks.svg)

- Khởi tạo `Scoring = 0` và biến đếm câu hỏi `ch = 0`.
- Lặp `repeat 10` lần: tăng `ch` thêm 1, sinh ngẫu nhiên `m` và `n` từ 1 đến 20, hỏi học sinh tổng của `m` và `n`.
- Kiểm tra điều kiện `if <(m + n) = answer> then` tăng `Scoring` thêm `1`.
- Kết thúc vòng lặp, thầy giáo thông báo tổng điểm đạt được. Học sinh có thể nâng cấp chương trình bằng cách bổ sung phép trừ, nhân, chia, tăng độ khó dần hoặc thêm bộ đếm thời gian làm bài.
