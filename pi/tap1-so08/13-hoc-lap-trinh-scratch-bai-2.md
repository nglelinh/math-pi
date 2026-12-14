---
layout: pi_article
issue_slug: "tap1-so08"
volume: 1
issue: 8
year: 2017
slug: "hoc-lap-trinh-scratch-bai-2"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 2: Khám phá sân khấu"
author: "Bùi Việt Hà"
pages: "53-58"
lang: vi
permalink: /pi/tap1-so08/hoc-lap-trinh-scratch-bai-2/
---

**Mục tiêu:** Học xong bài này em sẽ biết:
- Kích thước sân khấu là $$480 \times 360$$ (điểm, pixel, bước).
- Mỗi vị trí trên sân khấu đều có 1 tọa độ duy nhất tương ứng với 2 số $$(X, Y)$$.
- Mỗi nhân vật đều có hướng đi của mình.
- Điều khiển nhân vật chuyển động trên sân khấu.

## 1. Sân khấu của em lớn như thế nào?

Là người đạo diễn chương trình em phải biết rõ sân khấu Scratch rộng bao nhiêu: chiều ngang là $$480$$ (điểm, pixel, bước) và chiều dọc là $$360$$ (điểm, pixel, bước). Chú ý rằng độ dài này không phải xăng-ti-mét hay mi-li-mét mà là đơn vị bước (pixel) trong Scratch.

## 2. Tọa độ vị trí sân khấu

Mỗi vị trí trên sân khấu được xác định bởi 2 số $$X, Y$$ (tọa độ $$X$$ là khoảng cách có dấu từ vị trí hiện thời xuống trục dọc; tọa độ $$Y$$ là khoảng cách có dấu xuống trục ngang). Tọa độ $$X \in [-240, 240]$$ và $$Y \in [-180, 180]$$.

![Hệ tọa độ sân khấu Scratch](/public/pi/tap1-so08/figures/scratch-toa-do.svg)

Hai lệnh điều khiển quan trọng nhân vật theo tọa độ trong Scratch:
- `go to x: (0) y: (0)`: Lệnh di chuyển nhanh (tức thời) đến vị trí có tọa độ $$(x, y)$$.
- `glide (1) secs to x: (0) y: (0)`: Lệnh di chuyển chậm theo thời gian xác định trước đến vị trí $$(x, y)$$.

**Ví dụ:** Chương trình cho nhân vật chuyển động ngược kim đồng hồ theo hình vuông có các đỉnh $$(-150, -150) \to (150, -150) \to (150, 150) \to (-150, 150) \to (-150, -150)$$, mỗi cạnh đi trong 1 giây:

```text
when [green flag] clicked
go to x: (-150) y: (-150)
glide (1) secs to x: (150) y: (-150)
glide (1) secs to x: (150) y: (150)
glide (1) secs to x: (-150) y: (150)
glide (1) secs to x: (-150) y: (-150)
```

*Chú ý:* Tọa độ con trỏ chuột hiện phía dưới bên phải sân khấu; tọa độ nhân vật hiện thời luôn hiện ở góc phải trên cửa sổ lệnh.

## 3. Vì sao nhân vật cần xác định hướng đi?

Mỗi nhân vật luôn có hướng di chuyển quy định như sau: lên trên ($$0^\circ$$), sang phải ($$90^\circ$$), xuống dưới ($$180^\circ$$), sang trái ($$-90^\circ$$).

![Quy định hướng đi trong Scratch](/public/pi/tap1-so08/figures/scratch-huong-di.svg)

Các lệnh điều khiển theo hướng gồm: `point in direction (90)` (đặt hướng), `move (10) steps` (di chuyển theo hướng hiện thời), `turn right (15) degrees` và `turn left (15) degrees` (xoay phải/trái).

Để cho Mèo chuyển động theo hình vuông cạnh $$100$$ bước theo chiều ngược kim đồng hồ, thay vì viết lặp lại 4 lần cặp lệnh `move (100) steps` và `turn left (90) degrees`, ta dùng vòng lặp `repeat (4)` kết hợp `wait (0.5) secs` để quan sát rõ chuyển động:

```text
repeat (4)
  move (100) steps
  turn left (90) degrees
  wait (0.5) secs
```

## 4. Khám phá vòng quanh sân khấu

Để nhân vật lặp lại vô hạn lần, ta dùng lệnh `forever` trong nhóm `Control`, kết hợp lệnh `if on edge, bounce` (nếu gặp cạnh sân khấu thì bật lại) và khối `if <touching [edge v]?> then` để phát âm thanh `play sound [meow v]`:

```text
when [green flag] clicked
point in direction (45)
forever
  move (10) steps
  if on edge, bounce
  if <touching [edge v]?> then
    play sound [meow v]
```

## 5. Xếp hàng đi xung quanh sân khấu

Đặt 4 nhân vật: **Mèo** $$(-165, -80)$$, **Cánh cam** $$(-20, -80)$$, **Chuột** $$(90, -80)$$, **Chó** $$(85, -80)$$ chạy 1 vòng ngược kim đồng hồ quanh khung chữ nhật $$A(50, -80)$$, $$B(50, 120)$$, $$C(-165, 120)$$, $$D(-165, -80)$$ rồi dừng lại đúng vị trí ban đầu.

![Khung chữ nhật chuyển động của 4 nhân vật](/public/pi/tap1-so08/figures/scratch-khung-chu-nhat.svg)

Giả sử thời gian đi mỗi cạnh $$A \to B$$, $$B \to C$$, $$C \to D$$ đều là 2 giây. Khi đó tổng thời gian từ vị trí ban đầu đến $$A$$ và từ $$D$$ về vị trí ban đầu phải bằng 2 giây. Chẳng hạn với nhân vật Chó, thời gian từ vị trí ban đầu đến $$A$$ là $$0{,}5$$ giây và từ $$D$$ về vị trí ban đầu là $$1{,}5$$ giây:

```text
when [green flag] clicked
glide (0.5) secs to x: (50) y: (-80)
glide (2) secs to x: (50) y: (120)
glide (2) secs to x: (-165) y: (120)
glide (2) secs to x: (-165) y: (-80)
glide (1.5) secs to x: (85) y: (-80)
```
