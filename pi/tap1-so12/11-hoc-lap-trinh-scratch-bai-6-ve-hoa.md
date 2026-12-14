---
layout: pi_article
issue_slug: "tap1-so12"
volume: 1
issue: 12
year: 2017
slug: "hoc-lap-trinh-scratch-bai-6-ve-hoa"
section: "Toán của Bi"
title: "Học lập trình Scratch — Bài 6: Vẽ hoa"
author: "Bùi Việt Hà"
pages: "46-51"
lang: vi
permalink: /pi/tap1-so12/hoc-lap-trinh-scratch-bai-6-ve-hoa/
---

**Mục tiêu:**
- Hiểu cách biến nhân vật trong Scratch thành bút vẽ trên màn hình.
- Nắm vững các lệnh điều khiển bút vẽ cơ bản.
- Vẽ được hình đa giác đều và hình tròn.
- Thiết kế được chương trình vẽ các bông hoa nhiều cánh.

## 1. Nhân vật và bút vẽ

Trong Scratch, mọi nhân vật đều có thể trở thành bút vẽ. Khi chạy đoạn lệnh:

```text
when [green flag] clicked
pen down
point in direction (pick random 1 to 180)
forever
    move (10) steps
    if on edge, bounce
```

ta rút ra hai kết luận:
- Chế độ vẽ được khởi động bằng lệnh `pen down` (hạ bút).
- Sau khi hạ bút, nhân vật sẽ tự vẽ đường đi theo mọi dịch chuyển của mình trên sân khấu.

## 2. Một số lệnh cơ bản trong chế độ vẽ

| Lệnh Scratch | Ý nghĩa |
|---|---|
| `pen down` | Thiết lập chế độ vẽ (hạ bút). Nhân vật sẽ vẽ trong khi di chuyển. |
| `pen up` | Dừng chế độ vẽ (nâng bút). |
| `clear` | Xóa tất cả hình vẽ trên màn hình. |
| `set pen color to [màu]` | Thiết lập màu bút vẽ bằng cách nháy chuột vào ô màu. |
| `set pen size to (1)` | Thiết lập kích thước nét bút (tính theo độ dài bước đi). |

**Ví dụ vẽ hình chữ nhật** kích thước $$200 \times 150$$:

```text
pen down
repeat (2)
    move (200) steps
    turn left (90) degrees
    move (150) steps
    turn left (90) degrees
```

## 3. Vẽ hình đa giác đều

Quan sát góc quay ngoài khi vẽ tam giác đều ($$120^\circ$$), hình vuông ($$90^\circ$$) và ngũ giác đều ($$72^\circ$$):

![Góc quay ngoài của tam giác đều, hình vuông, ngũ giác đều](/public/pi/tap1-so12/figures/scratch-da-giac-deu.svg)

Với tam giác đều, nhân vật lặp lại 3 lần: đi thẳng $$d$$ bước và quay trái $$120^\circ$$. Tương tự:
- **Tam giác đều:** `repeat (3)` — `move (100) steps` — `turn left (120) degrees`.
- **Hình vuông:** `repeat (4)` — `move (100) steps` — `turn left (90) degrees`.
- **Ngũ giác đều:** `repeat (5)` — `move (100) steps` — `turn left (72) degrees`.

## 4. Vẽ hình tròn

Trong mọi chương trình vẽ đa giác đều ở trên, tích $$\text{số bước lặp} \times \text{góc quay} = 360^\circ$$. Do đó, thuật toán vẽ đa giác đều $$n$$ cạnh (độ dài cạnh $$d$$) là:

- Lặp $$n$$ lần:
  - Đi về phía trước $$d$$ bước.
  - Quay trái một góc $$\frac{360^\circ}{n}$$.

Hình tròn có thể xem là một đa giác đều có số đỉnh rất lớn (ví dụ $$n = 45, 90, 180, 360$$). Với cặp `(số lần lặp, góc quay)` lần lượt là `45-8`, `90-4`, `180-2`, `360-1`, độ dài mỗi bước `move (...) steps` quyết định kích thước hình tròn lớn hay nhỏ trên màn hình.

## 5. Vẽ hoa nhiều cánh

Các bông hoa 4 cánh, 6 cánh, 7 cánh có dạng gồm nhiều cành xuất phát từ tâm và một vòng tròn gắn ở đầu mỗi cành:

![Hoa 4 cánh, 6 cánh, 7 cánh](/public/pi/tap1-so12/figures/scratch-hoa-nhieu-canh.svg)

Để vẽ bông hoa 4 cánh, ta tách thành 2 bước trong cùng một vòng lặp 4 lần:
- **Bước 1:** Đi tới $$d$$ bước để vẽ cành hoa.
- **Bước 2:** Vẽ vòng tròn ở cuối cành hoa (xoay phải $$90^\circ$$ trước khi vẽ vòng tròn và xoay trái $$90^\circ$$ sau khi vẽ xong để vòng tròn gắn vuông góc đối xứng với cành hoa), rồi lùi lại $$d$$ bước về gốc và xoay trái $$90^\circ$$.

Chương trình hoàn chỉnh vẽ bông hoa 4 cánh:

```text
pen down
repeat (4)
    move (100) steps
    turn right (90) degrees
    repeat (90)
        move (2) steps
        turn left (4) degrees
    turn left (90) degrees
    move (-100) steps
    turn left (90) degrees
```

**Tổng quát cho bông hoa $$k$$ cánh** (ví dụ $$k = 7$$): giữ nguyên toàn bộ cấu trúc trên, chỉ thay vòng lặp ngoài thành `repeat (7)` và lệnh xoay trái cuối cùng thành `turn left (360 / 7) degrees`.
