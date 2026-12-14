---
layout: pi_article
issue_slug: "tap2-so12"
volume: 2
issue: 12
year: 2018
slug: "ly-thuyet-tap-hop-cantor"
section: "Lịch sử Toán học"
title: "Lý thuyết tập hợp Cantor"
author: "L. A. Kaludznin"
pages: "7–12"
lang: vi
permalink: /pi/tap2-so12/ly-thuyet-tap-hop-cantor/
---

*(Bài viết được đăng tải trên Tạp chí Kvant, số tháng 12 năm 1973. Lê Huy dịch từ nguyên bản tiếng Nga.)*

> *Nếu bạn muốn một cái cây cho trái nhiều hơn bình thường thì bạn chẳng nên làm gì với cành lá của nó, mà bạn cần lật đất lên và đặt xuống dưới rễ của nó một lớp đất mới.* — **Francis Bacon**

Vào cuối Thế kỷ XIX, đối với Giải tích toán học xuất hiện nhu cầu chính xác hóa ý nghĩa của một số khái niệm cơ bản như hàm số, tính liên tục, tính hội tụ, đòi hỏi định nghĩa chặt chẽ số thực và số tự nhiên. Các công trình của K. Weierstrass (1815–1897), G. Cantor (1845–1918) và R. Dedekind (1831–1916) đã đặt nền móng cho Giải tích hiện đại.

Bất chấp sự phê phán gay gắt lúc bấy giờ (đặc biệt từ L. Kronecker), lý thuyết tập hợp của Georg Cantor ra đời và trở thành cơ sở của mọi ngành toán học. "Ngày sinh" của khoa học ấy có thể xem là **ngày 7 tháng 12 năm 1873**, khi Cantor chứng minh khẳng định không tầm thường đầu tiên về các tập hợp vô hạn — **định lý về tính không đếm được của tập hợp các số thực**.

## Tương ứng một – một và khái niệm lực lượng

Để so sánh hai tập hợp hữu hạn $$M_1$$ và $$M_2$$ mà không cần đếm, người ta ghép từng cặp một phần tử từ $$M_1$$ với một phần tử từ $$M_2$$. Nếu các phần tử hết cùng lúc, giữa $$M_1$$ và $$M_2$$ có một **tương ứng một – một** (hai tập hợp tương đương). Nếu $$M_1$$ và $$M_2$$ không tương đương và có tương ứng một – một giữa $$M_1$$ với một phần của $$M_2$$ thì $$m_1 < m_2$$. Từ đó định nghĩa được số tự nhiên và các tính chất $$n_1 = n_2$$, $$n_1 < n_2$$, $$n_1 > n_2$$.

Mở rộng sang các tập hợp vô hạn, Cantor phân chia các tập hợp thành các lớp các tập hợp **cùng lực lượng**; mỗi lớp tương ứng với một **số chỉ số lượng** (cardinal number) hay **lực lượng**.

Xét tập hợp $$\mathbb{N}$$ các số tự nhiên và tập hợp $$\mathbb{N}_2$$ các số dương chẵn. Dù $$\mathbb{N}_2 \subset \mathbb{N}$$, vẫn có tương ứng một – một $$n \leftrightarrow 2n$$ giữa $$\mathbb{N}$$ và $$\mathbb{N}_2$$. Tương tự, có tương ứng một – một giữa tập hợp các số hữu tỷ $$\mathbb{Q}$$ và tập hợp $$\mathbb{N}$$ (phương pháp liệt kê theo đường chéo).

![Phép đếm các số hữu tỷ của Cantor](/public/pi/tap2-so12/figures/cantor-dem-so-huu-ti.svg)

## Thư từ giữa Cantor và Dedekind (cuối năm 1873)

Qua các bức thư đề ngày 29/11, 2/12 và 7/12/1873 gửi Richard Dedekind, Cantor đặt câu hỏi liệu giữa tập hợp các số nguyên dương $$(n)$$ và tập hợp các số thực dương $$(x)$$ có tồn tại tương ứng một – một hay không. Dedekind chứng minh được tập hợp các số đại số tương đương với $$(n)$$, còn đến ngày 7/12/1873 Cantor gửi cho Dedekind chứng minh đầu tiên về tính không đếm được của đoạn $$[0; 1]$$, và ngay ngày 9/12 ông tìm ra chứng minh đơn giản hơn.

## Phương pháp đường chéo Cantor

Mỗi số thực $$\rho$$ với $$0 \le \rho \le 1$$ viết dưới dạng số thập phân vô hạn $$0,a_1 a_2 \dots$$ (với $$a_i \in \{0, 1, \dots, 9\}$$). Để biểu diễn là duy nhất, ta quy ước không dùng đuôi toàn chữ số $$0$$ mà thay bằng đuôi toàn chữ số $$9$$ (ví dụ $$0,35000\dots$$ viết thành $$0,34999\dots$$).

Giả sử có tương ứng một – một giữa tất cả các số thực trong đoạn $$[0; 1]$$ với $$\mathbb{N}$$, tức liệt kê được thành dãy vô hạn:

$$1 \leftrightarrow 0, a_1^1 a_2^1 a_3^1 \dots$$
$$2 \leftrightarrow 0, a_1^2 a_2^2 a_3^2 \dots$$
$$\dots$$
$$p \leftrightarrow 0, a_1^p a_2^p a_3^p \dots$$

Xây dựng số $$b = 0, b_1 b_2 \dots$$ sao cho $$b_i \neq a_i^i$$ với mọi $$i$$:

$$b_i = \begin{cases} 5 & \text{nếu } a_i^i \neq 5, \\ 9 & \text{nếu } a_i^i = 5. \end{cases}$$

Khi đó $$b$$ khác với số thứ $$n$$ ở hàng thứ $$n$$ với mọi $$n$$, nên $$b$$ không thể có mặt trong dãy trên. Do vậy $$\mathbb{N}$$ và $$\mathbb{R}$$ **không cùng lực lượng**.

Đây là lần đầu tiên người ta chứng minh được rằng trong các tập hợp vô hạn có những tập hợp không cùng lực lượng, mở ra ngành toán học mới do Cantor sáng lập: **lý thuyết tập hợp**.
