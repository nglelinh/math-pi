---
layout: pi_article
issue_slug: "tap1-so03"
volume: 1
issue: 3
year: 2017
slug: "13-tro-choi-set-va-toan-hoc"
section: "Quán Toán"
title: "Trò chơi SET và Toán học"
author: "Phạm Nguyễn Minh Đức và Đỗ Thị Thu Thảo"
pages: "54–57"
lang: vi
permalink: /pi/tap1-so03/13-tro-choi-set-va-toan-hoc/
---

### Trò chơi SET

Trò chơi **SET** được thiết kế bởi Marsha Falco vào năm 1974 và xuất bản bởi SET Enterprises năm 1991. Một bộ bài SET gồm $$81 = 3^4$$ lá bài đôi một khác nhau, mỗi lá bài được xác định bởi 4 yếu tố cấu thành (mỗi yếu tố có 3 lựa chọn):

- **Hình vẽ:** hình thoi, hình dấu ngã, hình con nhộng;
- **Màu sắc:** xanh, đỏ, tím;
- **Họa tiết bên trong:** để rỗng, tô đặc, gạch sọc;
- **Số lượng hình vẽ:** 1, 2 hoặc 3.

Một bộ ba lá bài được gọi là một **SET** nếu ở *mỗi* yếu tố cấu thành, ba lá bài hoặc *giống nhau hết* hoặc *đôi một khác nhau*.

![Ví dụ bộ ba lá bài SET và không phải SET](/public/pi/tap1-so03/figures/set-game-examples.svg)

*Hình 2: Mỗi bộ 3 lá bài ở hàng trên là một SET, hàng dưới không là một SET.*

### Một số tính chất toán học thú vị

- **Tính chất 1:** Với hai lá bài bất kì, luôn tồn tại duy nhất một lá bài thứ ba hợp với hai lá đó thành một SET. Do đó tổng số SET trong bộ bài là $$\frac{81 \times 80}{6} = 1080$$, và xác suất chọn ngẫu nhiên 3 lá bài tạo thành một SET là $$\frac{1}{79}$$.
- **Tính chất 2:** Số lượng SET mà ba lá bài đôi một khác nhau ở đúng 3 yếu tố là nhiều nhất (432 SET, so với 216 SET khác nhau cả 4 yếu tố, 324 SET khác nhau 2 yếu tố và 108 SET khác nhau 1 yếu tố).
- **Tính chất 3:** Số lá bài tối thiểu cần bày ra bàn để đảm bảo luôn tìm được ít nhất một SET là **21** (nói cách khác, có thể chọn tối đa 20 lá bài không chứa SET nào).

### Mô hình hóa bằng $$\mathbb{F}_3^4$$ và bài toán Cap Set

Các nhà toán học mô hình hóa bộ bài SET bằng không gian bốn chiều trên trường hữu hạn $$\mathbb{F}_3 = \{0, 1, 2\}$$ (cộng, nhân theo modulo 3). Mỗi lá bài ứng với một điểm $$(x_1, x_2, x_3, x_4) \in \mathbb{F}_3^4$$. Ba điểm $$(x_1, x_2, x_3, x_4)$$, $$(y_1, y_2, y_3, y_4)$$, $$(z_1, z_2, z_3, z_4)$$ tạo thành một SET khi và chỉ khi:

$$x_i + y_i + z_i \equiv 0 \pmod{3}, \quad \forall i = 1, 2, 3, 4.$$

Nói cách khác, một SET chính là một đường thẳng trong không gian afin $$\mathbb{F}_3^4$$, và một tập các lá bài không chứa SET nào là một *tập độc lập* (*cap set*). Gọi $$r_n$$ là kích cỡ lớn nhất của một tập độc lập trong $$\mathbb{F}_3^n$$ (chẳng hạn $$r_4 = 20$$, nên cần 21 lá để chắc chắn có SET).

Lịch sử bài toán ước lượng $$r_n$$:

- **Meshulam (1995):** Dùng giải tích điều hòa chứng minh $$r_n \le \frac{c \cdot 3^n}{n}$$.
- **Bateman và Katz (2012):** Cải thiện thành $$r_n \le \frac{c \cdot 3^n}{n^{1+\varepsilon}}$$.
- **Croot, Lev và Pach (5/2016) & Ellenberg, Gijswijt (5/2016):** Đạt bước đột phá ngoạn mục chỉ với chứng minh dài 2 trang bằng đại số tuyến tính và đa thức, chứng minh được:

$$r_n = O(2{,}756^n).$$

Kỹ thuật phương pháp đa thức mới này nhanh chóng được cộng đồng toán học ứng dụng để giải quyết giả thuyết hoa hướng dương của Erdős–Szemerédi và loại bỏ một số thuật toán nhân ma trận nhanh.

### Tài liệu tham khảo

1. J. Blasiak, T. Church, H. Cohn, J. A. Grochow, E. Naslund, W. F. Sawin, C. Umans, *On cap sets and the group-theoretic approach to matrix multiplication*, arXiv:1605.06702, 2016.
2. E. Croot, V. Lev, P. Pach, *Progression-free sets in $$\mathbb{Z}_4^n$$ are exponentially small*, arXiv:1605.01506, 2016.
3. J. S. Ellenberg, D. Gijswijt, *On large subsets of $$\mathbb{F}_q^n$$ with no three-term arithmetic progression*, arXiv:1605.09223, 2016.
4. G. Kalai, *Polymath 10 Emergency Post 5: The Erdos-Szemerédi Sunflower Conjecture is Now Proven*, 2016.
5. E. Klarreich, *Simple Set Game Proof Stuns Mathematicians*, Quanta Magazine, 2016.
