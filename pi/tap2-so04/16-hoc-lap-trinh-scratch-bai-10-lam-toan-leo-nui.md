---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "hoc-lap-trinh-scratch-bai-10-lam-toan-leo-nui"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 10: Làm toán leo núi"
author: "Bùi Việt Hà"
pages: "56-62"
lang: vi
permalink: /pi/tap2-so04/hoc-lap-trinh-scratch-bai-10-lam-toan-leo-nui/
---

**Mục tiêu bài học:** Hiểu khái niệm và vai trò của *thông điệp* (message) trong Scratch, cách các nhân vật tương tác qua thông điệp hoặc qua *biến nhớ* kết hợp thông điệp, cách tính điểm và thiết kế trò chơi học toán hoàn chỉnh.

## 1. Thông điệp là gì?

Trong Scratch, mỗi nhân vật và Sân khấu có cửa sổ lập trình riêng và không thể ra lệnh trực tiếp cho nhau. **Thông điệp** là công cụ giúp các nhân vật kết nối tức thời: khi một nhân vật gửi thông điệp, tất cả các nhân vật khác (và Sân khấu) đều nhận được và có thể xử lý.

![Cơ chế gửi và xử lý thông điệp trong Scratch](/public/pi/tap2-so04/figures/scratch-thong-diep.svg)

Một số lưu ý: nhiều nhân vật có thể gửi cùng một thông điệp, và nhân vật vừa gửi thông điệp cũng có thể tự xử lý thông điệp đó.

## 2. Các lệnh làm việc với thông điệp

Trong nhóm **Sự kiện (Event)** có hai lệnh chính:
- `broadcast [message1]`: Gửi một thông điệp (có thể chọn `new message...` để đặt tên mới).
- `when I receive [message1]`: Khởi chạy kịch bản khi nhận được thông điệp tương ứng.

Ví dụ: Khi nháy chuột vào Quả bóng (`when this sprite clicked`), Quả bóng thực hiện `broadcast [Click bóng]`; bên Con Mèo, khối `when I receive [Click bóng]` sẽ thực hiện `play sound [meow]`.

## 3. Lập trình hội thoại giữa Hùng, Bình và Lan

Để mô tả đoạn hội thoại tuần tự và đồng thanh giữa ba bạn Hùng, Bình, Lan, ta dùng chuỗi thông điệp `Hello1`, `Hello2`, `Lan1`, `Hello3`, `Lan2`, `Hello4` để đồng bộ lời thoại giữa ba nhân vật.

## 4. Thể hiện biến nhớ trên màn hình

Trong mục **Data**, đánh dấu ô vuông bên cạnh biến nhớ (ví dụ `time`) để hiện/ẩn biến trên sân khấu. Nháy chuột phải lên biến trên màn hình để chọn 1 trong 3 kiểu hiển thị:
- *Normal readout*: Hiện tên biến nhớ và giá trị.
- *Large readout*: Chỉ hiện giá trị cỡ lớn.
- *Slide*: Thanh trượt cho phép điều chỉnh trực tiếp giá trị biến nhớ.

## 5. Tương tác giữa các nhân vật qua biến nhớ

Các nhân vật có thể tương tác thông qua biến nhớ dùng chung (ví dụ Học sinh tăng biến `score` khi làm đúng, còn Mèo dùng vòng lặp `forever` kiểm tra `if score = 10 then move 10 steps`). Tuy nhiên, cách này không đạt độ chính xác tuyệt đối về thời gian như thông điệp.

## 6. Thiết kế chương trình *Làm toán leo núi*

Chương trình gồm hai nhân vật (**Thầy giáo**, **Mèo con**) và **Sân khấu** (vẽ ngọn núi dốc từ góc trái dưới lên góc phải trên):

![Sơ đồ hoạt động của các nhân vật trong trò chơi Làm toán leo núi](/public/pi/tap2-so04/figures/scratch-so-do-hoat-dong.svg)

- **Thầy giáo**: Khi bấm cờ xanh (`when green flag clicked`), hiện ra giới thiệu cuộc thi, gửi `broadcast [Start]` rồi ẩn (`hide`). Khi nhận `Finish`, hiện ra chúc mừng chiến thắng và `stop all`.
- **Sân khấu**: Khi nhận `Start`, đặt `Score = 0`, lặp vô hạn (`forever`) sinh hai số ngẫu nhiên $$m, n \in [1, 20]$$, hỏi tổng $$m + n$$ (`ask ... and wait`), nếu trả lời đúng thì `change Score by 1`. Khi nhận `Finish`, thực hiện `stop other scripts in stage`.
- **Mèo con**: Khởi đầu tại `go to x: -190 y: -120`. Dùng thêm biến `Max` (khởi tạo `0`) để ghi nhận mốc điểm gần nhất đã leo núi. Trong vòng lặp `forever`, kiểm tra điều kiện:

$$\text{Score} > \text{Max} + 4$$

Mỗi khi đạt mốc 5, 10, 15... điểm, Mèo kêu `meow`, cập nhật `set Max to Score` và tiến chéo lên theo sườn núi (`change x by 30`, `change y by 30 * 360 / 480`). Khi lên tới đỉnh (kiểm tra tọa độ hoặc số mốc), Mèo hô *“Ura thắng rồi.”* và gửi `broadcast [Finish]` để kết thúc trò chơi.
