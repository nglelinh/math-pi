---
layout: pi_article
issue_slug: "tap2-so08"
volume: 2
issue: 8
year: 2018
slug: "hoc-lap-trinh-scratch-bai-14-con-gi-an-gi"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 14: Con gì ăn gì?"
author: "Bùi Việt Hà"
pages: "59-64"
lang: vi
permalink: /pi/tap2-so08/hoc-lap-trinh-scratch-bai-14-con-gi-an-gi/
---

**Mục tiêu bài học:** Hiểu dạng *câu hỏi cặp đôi* trong kiểm tra kiến thức, mô hình kéo thả chuột trong Scratch và hoàn thiện chương trình trò chơi *Con gì ăn gì?*.

## 1. Câu hỏi cặp đôi trong kiểm tra kiến thức

Câu hỏi cặp đôi gồm hai dãy thông tin (chữ, số hoặc hình ảnh) cần ghép nối tương ứng, chẳng hạn ghép từ tiếng Anh với nghĩa tiếng Việt bằng thao tác kéo thả chuột:

![Mô hình bài tập câu hỏi cặp đôi bằng kéo thả chuột](/public/pi/tap2-so08/figures/scratch-cap-doi.svg)

## 2. Thiết kế nhân vật và sân khấu

- **Nhân vật**: Tạo 6 nhân vật gồm **Mèo**, **Khỉ**, **Ngựa** (xếp cột trái) và **Táo**, **Chuối**, **Cỏ** (xếp ngẫu nhiên ở cột phải).
- **Sân khấu**: Gồm 2 phông nền: `backdrop1` (trống, dùng khi làm bài) và `backdrop2` (màn hình khởi động với dòng chữ *“Game: What is eating My Animal? — Press Space or Click mouse to begin”*).

## 3. Kịch bản chương trình

1. Khi bắt đầu, hiển thị `backdrop2`. Người chơi nhấn phím **Space** hoặc nháy chuột lên sân khấu để chuyển sang `backdrop1` và bắt đầu trò chơi.
2. Người chơi kéo thả từng con vật sang thức ăn đúng theo quy tắc:
   - **Mèo** $$\to$$ **Táo**; **Khỉ** $$\to$$ **Chuối**; **Ngựa** $$\to$$ **Cỏ**.
3. Nếu kéo thả sai, con vật kêu *“ối”* và trượt (`glide`) về vị trí ban đầu. Nếu đúng, con vật dính vào thức ăn, kêu *“ngon quá”* và thức ăn biến mất sau 2 giây.

## 4. Điều khiển kéo thả bằng biến `drag`

Tạo biến nhớ `drag` (bằng `1` khi giữ chuột trái, `0` khi nhả chuột) được cập nhật liên tục trong Sân khấu:
- `when green flag clicked` $$\to$$ `forever`: `if <mouse down?> then set drag to 1`, `if <not <mouse down?>> then set drag to 0`.

## 5. Lập trình chi tiết

- **Sân khấu**: Khi bấm cờ xanh, đặt `drag = 0`, chuyển sang `backdrop2`. Khi `when [space] key pressed` hoặc `when Stage clicked`, phát thông điệp `broadcast [Bắt đầu]`. Khi nhận `Bắt đầu`, chuyển sang `backdrop1`.
- **Nhân vật Mèo** (tương tự cho Khỉ, Ngựa):
  - Khi bấm cờ xanh: `hide` và `go to x: -192 y: -121`.
  - Khi nhận `Bắt đầu`: `show`.
  - Khi `when this sprite clicked`: nếu `drag = 1`, thực hiện `repeat until <drag = 0> { go to [mouse-pointer] }`. Sau khi nhả chuột, kiểm tra `if <distance to [Táo] < 30> then`: `go to [Táo]`, `play sound [Ngon] until done`, `broadcast [Ăn táo]`; ngược lại (`else`): `play sound [Ối]`, `glide 1 secs to x: -192 y: -121`.
- **Nhân vật Táo** (tương tự cho Chuối, Cỏ): Khi nhận `Ăn táo`, thực hiện `wait 2 secs` rồi `hide`.
