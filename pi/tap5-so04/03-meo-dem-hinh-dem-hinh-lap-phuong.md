---
layout: pi_article
issue_slug: "tap5-so04"
volume: 5
issue: "4"
year: 2021
slug: "meo-dem-hinh-dem-hinh-lap-phuong"
section: "Toán của Bi"
title: "“Mẹo” đếm hình, đếm hình lập phương"
author: "Nguyễn Thị Nhung (Đại học Thăng Long)"
pages: "8-12"
lang: vi
permalink: /pi/tap5-so04/meo-dem-hinh-dem-hinh-lap-phuong/
---

Sau các bài toán đếm hình phẳng ở những số trước, hôm nay chúng ta cùng "bay lên không gian" để giải quyết các bài toán **đếm hình khối lập phương**. Dù trong không gian có nhiều phần bị che khuất, hai "bảo bối" quen thuộc vẫn phát huy tác dụng: **quan sát để rút ra quy luật** và **tách hình phức tạp thành những hình đơn giản đã biết cách đếm**.

Trước hết, hãy làm quen với ba hình khối cơ bản:
- **Hình A:** khối lập phương đơn vị (cạnh $$1$$).
- **Hình B:** khối lập phương cạnh $$2$$ (gồm $$4$$ khối đơn vị phía trước và $$4$$ khối phía sau).
- **Hình C:** khối hộp chữ nhật kích thước $$4 \times 3 \times 2$$ (chiều cao $$4$$, chiều ngang $$3$$, chiều sâu $$2$$), gồm $$12$$ khối đơn vị phía trước và $$12$$ khối phía sau.

![Hình A, Hình B và Hình C](/public/pi/tap5-so04/figures/fig02-hinh-a-b-c.svg)

### 1. Đếm số khối lập phương trong khối hộp chữ nhật

**Ví dụ 1.** Có bao nhiêu hình lập phương đơn vị trong các hình dưới đây?

![Hình 1, Hình 2 và Hình 3](/public/pi/tap5-so04/figures/fig03-vi-du-1.svg)

**Lời giải.** Để nhìn thấy các khối bị khuất, ta tưởng tượng tách hình theo từng lớp có chiều cao $$1$$:
- **Hình 1** (kích thước $$3 \times 2 \times 1$$): tách thành $$2$$ lớp theo chiều sâu, mỗi lớp có $$3$$ khối đơn vị, nên tổng cộng có $$3 \times 2 \times 1 = 6$$ khối lập phương đơn vị.
- **Hình 2** (kích thước $$2 \times 2 \times 2$$): tách thành $$2$$ lớp theo chiều cao, mỗi lớp kích thước $$2 \times 2 \times 1$$ có $$4$$ khối, nên có $$2 \times 2 \times 2 = 8$$ khối lập phương đơn vị.
- **Hình 3** (kích thước $$4 \times 2 \times 2$$): tách thành $$2$$ lớp kích thước $$4 \times 2 \times 1$$, thu được $$4 \times 2 \times 2 = 16$$ khối lập phương đơn vị.

**Quy tắc 1.** *Số khối lập phương đơn vị trong một hình hộp chữ nhật kích thước $$m \times n \times p$$ bằng $$m \times n \times p$$. Đặc biệt, số khối lập phương đơn vị trong một khối lập phương cạnh $$n$$ là $$n \times n \times n$$.*

---

**Ví dụ 2.** Những hình sau đây có bao nhiêu khối lập phương (tính tất cả mọi kích thước)?

![Hình 4, Hình 5 và cách tách lớp 3x3x2](/public/pi/tap5-so04/figures/fig04-vi-du-2.svg)

**Lời giải.**
- **Hình 4** (khối lập phương cạnh $$2$$): gồm $$8$$ khối cạnh $$1$$ và $$1$$ khối cạnh $$2$$, tổng cộng $$8 + 1 = 9 = (1 + 2) \times (1 + 2)$$ khối lập phương.
- **Hình 5** (khối lập phương cạnh $$3$$):
  - Khối cạnh $$1$$: $$3 \times 3 \times 3 = 27$$ khối.
  - Khối cạnh $$2$$: mỗi khối cạnh $$2$$ được tạo bởi $$2$$ lớp liên tiếp, có $$2$$ cách chọn cặp lớp kích thước $$3 \times 3 \times 2$$; mỗi khối $$3 \times 3 \times 2$$ lại tách thành $$2$$ khối $$3 \times 2 \times 2$$, mỗi khối này chứa $$2$$ khối cạnh $$2$$. Vậy có $$2 \times 2 \times 2 = 8$$ khối cạnh $$2$$.
  - Khối cạnh $$3$$: $$1$$ khối.

Tổng số khối lập phương trong Hình 5 là:

$$3 \times 3 \times 3 + 2 \times 2 \times 2 + 1 \times 1 \times 1 = 36 = (1 + 2 + 3) \times (1 + 2 + 3).$$

**Quy tắc 2.** *Tổng số khối lập phương trong một khối lập phương cạnh $$n$$ là:*

$$(1 + 2 + \dots + n) \times (1 + 2 + \dots + n).$$

**Bài tập 1.** Các hình sau có bao nhiêu khối lập phương?

![Bài tập 1: Đếm số khối lập phương](/public/pi/tap5-so04/figures/fig05-bai-tap-1.svg)

---

### 2. Đếm số khối lập phương trong khối dạng bậc thang

**Ví dụ 3.** Đếm xem các hình sau có bao nhiêu khối lập phương đơn vị.

![Hình 6 và Hình 7](/public/pi/tap5-so04/figures/fig06-vi-du-3-bac-thang.svg)

**Lời giải.** Ta tách hình theo các cột thẳng đứng:
- **Hình 6** (bậc thang $$3$$ bậc): có $$1$$ cột cao $$3$$, $$2$$ cột cao $$2$$ và $$3$$ cột cao $$1$$. Tổng số khối đơn vị là:

$$3 \times 1 + 2 \times 2 + 1 \times 3 = 3 + 4 + 3 = 10.$$

- **Hình 7** (bậc thang $$4$$ bậc): có $$1$$ cột cao $$4$$, $$2$$ cột cao $$3$$, $$3$$ cột cao $$2$$ và $$4$$ cột cao $$1$$. Tổng số khối đơn vị là:

$$4 \times 1 + 3 \times 2 + 2 \times 3 + 1 \times 4 = 20.$$

**Quy tắc 3.** *Số khối lập phương đơn vị trong một hình bậc thang $$n$$ bậc là:*

$$n \times 1 + (n - 1) \times 2 + \dots + 1 \times n.$$

**Bài tập 2.** Các hình sau có bao nhiêu khối lập phương đơn vị?

![Bài tập 2: Đếm khối lập phương đơn vị dạng bậc thang](/public/pi/tap5-so04/figures/fig07-bai-tap-2-bac-thang.svg)
