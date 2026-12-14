---
layout: pi_article
issue_slug: "tap2-so06"
volume: 2
issue: 6
year: 2018
slug: "hoc-lap-trinh-scratch-bai-12"
section: "Toán của Bi"
title: "Học lập trình Scratch. Bài 12: Tập chuột đánh bóng"
author: "Bùi Việt Hà"
pages: "59-64"
lang: vi
permalink: /pi/tap2-so06/hoc-lap-trinh-scratch-bai-12/
---

*Bùi Việt Hà*

## Mục tiêu

Học xong bài này em sẽ biết:
- Cách vẽ lại, điều chỉnh các hình ảnh nhân vật.
- Điều khiển điểm số và thời gian của trò chơi.
- Thiết kế trò chơi *Tập chuột đánh bóng* hoàn chỉnh.

## 1. Mô tả chương trình

Trong bài học này, chúng ta cùng thiết kế một trò chơi hoàn chỉnh có tên: **Tập chuột đánh bóng**, giúp các bạn học sinh tập luyện nháy chuột nhanh và chính xác.

Trên màn hình luôn xuất hiện ba quả bóng được đánh số **1**, **5**, **10** tương ứng. Nhiệm vụ của người chơi là nháy chuột lên các quả bóng đó để ghi điểm đúng bằng số điểm ghi trên quả bóng. Các quả bóng chỉ xuất hiện tại một vị trí trong thời gian rất ngắn (5 giây với bóng 1 điểm, 3 giây với bóng 5 điểm và 1 giây với bóng 10 điểm). Nếu nháy trúng một quả bóng thì quả này sẽ ẩn đi trong giây lát rồi xuất hiện lại ở một vị trí ngẫu nhiên khác. Trò chơi kết thúc sau đúng **60 giây**.

## 2. Cách điều khiển thời gian thực

Biến nhớ `Timer` dùng để ghi thời gian chơi. Nếu chỉ dùng vòng lặp `forever` kết hợp `change Timer by 1`, biến `Timer` sẽ tăng cực nhanh theo xung nhịp CPU. Để đếm đúng thời gian thực, ta cần thêm lệnh nghỉ `wait` hợp lý:

- `wait 1 secs` rồi `change Timer by 1`: đồng hồ đếm theo từng giây (60 lần/phút).
- `wait 0.5 secs` rồi `change Timer by 1`: đồng hồ đếm theo nửa giây (120 lần/phút).
- `wait 0.1 secs` rồi `change Timer by 1`: đồng hồ đếm theo 0,1 giây (600 lần/phút).

## 3. Thiết kế nhân vật chính cho chương trình

1. Chọn nhân vật quả bóng (`Ball`) từ kho hình ảnh Scratch, vào cửa sổ đồ họa (*Costumes*) dùng công cụ Text thêm chữ số `1` vào tâm quả bóng.
2. Nhân bản tạo thêm hai nhân vật quả bóng nữa và sửa chữ số thành `5` và `10`.
3. Tạo thêm một nhân vật mới là hình chữ nhật màu vàng có dòng chữ đỏ **Game Over** (nên chuyển sang chế độ đồ họa Vector để dễ vẽ và căn chỉnh).

## 4. Thiết lập các biến nhớ

Các biến nhớ chung được dùng trong chương trình (hiển thị `Score` và `Timer` trên màn hình):

| Tên biến | Ý nghĩa |
| :--- | :--- |
| `Score` | Điểm số hiện tại của người chơi |
| `Timer` | Thời gian chơi, tính theo giây |
| `Finished` | Trạng thái trò chơi: `0` là đang chơi, `1` là đã kết thúc |

## 5. Sơ đồ hoạt động hệ thống

![Sơ đồ hoạt động của chương trình Tập chuột đánh bóng](/public/pi/tap2-so06/figures/scratch-12-so-do-hoat-dong.svg)

## 6. Lập trình điều khiển các quả bóng

Mỗi quả bóng tự động nhảy tới các vị trí ngẫu nhiên trên sân khấu sau khi nhận được thông điệp `Start`. Với quả bóng 1 điểm:

```text
when I receive [Start v]
forever
    go to x: (pick random (-200) to (200)) y: (pick random (-150) to (150))
    show
    wait (5) secs
```

Khi người chơi nháy chuột lên quả bóng (`when this sprite clicked`), nếu trò chơi chưa kết thúc (`Finished = 0`), phát âm thanh `pop`, cộng điểm `Score` tương ứng (1, 5 hoặc 10), ẩn quả bóng trong 1 giây rồi cho hiện lại ở vị trí ngẫu nhiên mới.

## 7. Điểm số, thời gian và cách kết thúc trò chơi

Trên **Sân khấu (Stage)**, khi bấm cờ xanh:
1. Khởi tạo `Score = 0`, `Timer = 0`, `Finished = 0` và phát thông điệp `Start`.
2. Trong vòng lặp `forever`, đợi `1` giây rồi tăng `Timer` thêm `1`.
3. Kiểm tra điều kiện: nếu `Timer = 60` thì gán `Finished = 1`, phát thông điệp `Finish` và gọi lệnh `stop all`.

Nhân vật nút **Game Over** sẽ ẩn đi (`hide`) khi bắt đầu trò chơi và chỉ hiện lên (`show`) khi nhận được thông điệp `Finish`.

## 8. Nhận xét, bổ sung cuối cùng

Một điểm tinh tế rất quan trọng trong Scratch: các khối lệnh bắt đầu bằng sự kiện như `when this sprite clicked` vẫn có thể kích hoạt kể cả sau khi lệnh `stop all` đã chạy! Vì vậy, nếu không có biến trạng thái `Finished`, người chơi vẫn có thể tiếp tục bấm vào quả bóng để cộng thêm điểm sau khi hết 60 giây. Việc kiểm tra điều kiện `if <(Finished) = [0]> then ...` bên trong sự kiện nháy chuột giúp trò chơi hoạt động chính xác tuyệt đối.
