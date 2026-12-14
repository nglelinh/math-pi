---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "toan-hoc-va-nghe-thuat-tung-hung"
section: "Đường vào Toán học"
title: "Toán học và nghệ thuật tung hứng"
author: "Nguyễn Hùng Sơn"
pages: "10–14"
lang: vi
permalink: /pi/tap3-so04/toan-hoc-va-nghe-thuat-tung-hung/
---

*ĐHTH Warszawa, Ba Lan*

Từ những năm 80 của thế kỷ XX, các nhà toán học tại ĐH California (Santa Cruz), Caltech và ĐH Cambridge đã xây dựng mô hình toán học cho nghệ thuật tung hứng — gọi là **phương pháp dãy hoán đổi** (*siteswap model*).

Giả sử thời gian là rời rạc $$1, 2, 3, \dots$$ và hai tay thay nhau tung–hứng ở các thời điểm chẵn và lẻ. Nếu tại thời điểm $$i$$ tung bóng theo kiểu $$t \in \mathbb{N}$$, quả bóng sẽ rơi vào tay ở thời điểm $$i + t$$ ($$t = 0$$ nghĩa là tay không có bóng). Ví dụ, kiểu *thác nước* 3 quả bóng tương ứng với dãy tuần hoàn $$\langle 3, 3, 3, \dots \rangle$$.

## Dãy tung hứng và định lý giá trị trung bình

**Định nghĩa.** Cho $$\mathbf{P} = (t_0, \dots, t_{k-1})$$ là dãy độ dài $$k$$. Dãy $$\mathbf{P}$$ là **dãy tung hứng** khi và chỉ khi ánh xạ

$$\sigma : \{0, \dots, k - 1\} \to \{0, \dots, k - 1\}, \qquad \sigma(i) = (i + t_i) \bmod k$$

là một **hoán vị** của tập $$\{0, \dots, k - 1\}$$.

**Bổ đề về giá trị trung bình.** *Trong mọi dãy tung hứng tuần hoàn $$\mathbf{a} = (a_0, a_1, \dots, a_{d-1})$$ độ dài $$d$$, giá trị trung bình*

$$\bar{\mathbf{a}} = \frac{a_0 + a_1 + \dots + a_{d-1}}{d}$$

*là một số tự nhiên và bằng đúng số quả bóng được dùng để tung hứng.*

Ví dụ: dãy $$(5, 2, 1)$$ có trung bình $$\frac{8}{3} \notin \mathbb{N}$$ nên không phải dãy tung hứng; dãy $$(3, 2, 1)$$ có trung bình bằng $$2$$ nhưng $$\sigma(1) = \sigma(2) = \sigma(3) = 0$$ nên cũng không phải; các dãy $$(4, 4, 1)$$, $$(5, 3, 1)$$, $$(4, 4, 1, 3)$$, $$(5, 5, 5, 0, 0)$$ là dãy tung hứng cho 3 quả bóng.

![Dãy tung hứng tuần hoàn (4, 4, 1, 3)](/public/pi/tap3-so04/figures/tung-hung-4413.svg)

**Định lý về tái cơ cấu (Benoît Guerville).** *Nếu dãy số tự nhiên có giá trị trung bình là số nguyên thì ta có thể hoán vị dãy đó thành một dãy tung hứng.*

**Định lý tổng quát về giá trị trung bình.** *Nếu $$\mathbf{a} = \langle a_0, a_1, a_2, \dots \rangle$$ là một dãy tung hứng có độ cao hữu hạn thì giới hạn*

$$\lim_{\lvert I \rvert \to \infty} \frac{\sum_{i \in I} a_i}{\lvert I \rvert}$$

*hội tụ và bằng số quả bóng (với $$I = \{b, b+1, \dots, c\} \subset \mathbb{Z}$$ và $$\lvert I \rvert = c - b + 1$$).*

## Cấu hình và biểu đồ chuyển dịch

Tại mỗi thời điểm, **cấu hình** là dãy $$s_0 s_1 s_2 \dots$$ gồm các ký hiệu $$\times$$ (có bóng ở vị trí $$k$$) và $$-$$ (trống). Nếu $$s_0 = -$$, cấu hình tiếp theo là $$s_1 s_2 \dots s_{d-1}-$$ (cạnh trọng số $$0$$). Nếu $$s_0 = \times$$ và tung bóng lên vị trí trống $$h$$, ta đổi $$s_h$$ thành $$\times$$, xóa $$s_0$$ và nối bằng cạnh có trọng số $$h$$. Mọi dãy tung hứng tuần hoàn tương ứng với một **chu trình** trên đồ thị có hướng có trọng số này.

![Biểu đồ chuyển dịch giữa các cấu hình](/public/pi/tap3-so04/figures/tung-hung-bieu-do-chuyen-dich.svg)

Các nghiên cứu về siteswap còn liên hệ sâu sắc với lý thuyết tổ hợp hiện đại như chuỗi Poincaré cho nhóm affine của Weyl $$A_{d-1}$$ hay định lý về số $$q$$-Stirling.

## Bài tập

1. Hãy kiểm tra xem các dãy tuần hoàn sau đây có phải là dãy tung hứng hay không; nếu phải thì cần bao nhiêu quả bóng?
   - Dãy $$(5, 3, 1)$$;
   - Dãy $$(7, 1)$$;
   - Dãy $$(1, 2, 3, 4)$$.
2. Chứng minh rằng dãy tuần hoàn $$(1, 2, 3, \dots, p)$$ là dãy tung hứng khi và chỉ khi $$p$$ là số lẻ.
3. Chứng minh rằng có đúng $$(b + 1)^p$$ dãy tung hứng có chu kỳ là $$p$$ và dùng nhiều nhất là $$b$$ quả bóng. Từ đó hãy tính: có bao nhiêu dãy tung hứng có độ dài bằng $$3$$ và dùng đúng $$3$$ quả bóng?
