---
layout: pi_article
issue_slug: "tap3-so08"
volume: 3
issue: 8
year: 2019
slug: "cac-cach-tiep-can-khac-nhau-cho-mot-bai-toan-ve-da-thuc"
section: "Học cùng Pi"
title: "Các cách tiếp cận khác nhau cho một bài toán về đa thức"
author: "Lưu Bá Thắng"
pages: "53-56"
lang: vi
permalink: /pi/tap3-so08/cac-cach-tiep-can-khac-nhau-cho-mot-bai-toan-ve-da-thuc/
---

*Tác giả: Lưu Bá Thắng (Khoa Toán – Tin, Đại học Sư Phạm Hà Nội)*

---

## Bài toán 1 (Bài toán P67, Pi Tập 1 – Số 9, năm 2017)

**Bài toán 1.** *Tồn tại hay không một đa thức với hệ số thực, khác đa thức hằng và nhận giá trị hữu tỷ tại mọi điểm vô tỷ?*

Ngoài phương pháp quy nạp theo bậc, ta có thể giải bằng **công thức nội suy Lagrange**:

**Lời giải.** Dễ thấy không có đa thức bậc nhất thỏa mãn đề bài. Giả sử tồn tại đa thức $$P(x)$$ hệ số thực, bậc $$n \ge 2$$ thỏa mãn yêu cầu, với hệ số bậc cao nhất là $$a_n \ne 0$$.

1. Khai triển $$P(x)$$ theo công thức nội suy Lagrange tại $$n + 1$$ điểm phân biệt $$x_i = \sqrt[n+1]{2}\, i$$ ($$i = 1, 2, \dots, n + 1$$):

$$a_n = \sum_{i=1}^{n+1} P(x_i) \prod_{k=1, k \ne i}^{n+1} \frac{1}{x_i - x_k} = \frac{1}{(\sqrt[n+1]{2})^n} \sum_{i=1}^{n+1} P(x_i) \prod_{k=1, k \ne i}^{n+1} \frac{1}{i - k}.$$

Vì $$x_i$$ vô tỷ nên $$P(x_i) \in \mathbb{Q}$$, do đó tổng phía sau là số hữu tỷ khác $$0$$, còn $$\frac{1}{(\sqrt[n+1]{2})^n}$$ vô tỷ, suy ra $$a_n$$ là số vô tỷ (1).

2. Lại khai triển $$P(x)$$ tại $$n + 1$$ điểm $$y_i = \sqrt[n]{2}\, i$$ ($$i = 1, 2, \dots, n + 1$$):

$$a_n = \frac{1}{(\sqrt[n]{2})^n} \sum_{i=1}^{n+1} P(y_i) \prod_{k=1, k \ne i}^{n+1} \frac{1}{i - k} = \frac{1}{2} \sum_{i=1}^{n+1} P(y_i) \prod_{k=1, k \ne i}^{n+1} \frac{1}{i - k}.$$

Do $$P(y_i) \in \mathbb{Q}$$ nên $$a_n$$ là số hữu tỷ (2). Từ (1) và (2) suy ra mâu thuẫn. Vậy **không tồn tại** đa thức thỏa mãn.

---

## Bài toán 2 và bốn cách tiếp cận cho Bài toán 3

**Bài toán 2.** *Tìm tất cả các đa thức $$P(x)$$ với hệ số thực sao cho $$P(x)$$ nhận giá trị hữu tỷ khi và chỉ khi $$x$$ hữu tỷ.*

Dùng nội suy Lagrange tại $$0, 1, \dots, n$$ suy ra $$P(x)$$ có hệ số hữu tỷ; nhân với mẫu số chung đưa về hệ số nguyên rồi nhân thêm $$a_0^{n-1}$$ và đặt $$y = a_0 x$$, bài toán quy về:

**Bài toán 3.** *Tìm tất cả các đa thức với hệ số nguyên $$Q(x)$$ có hệ số bậc cao nhất bằng $$1$$, khác đa thức hằng sao cho $$Q(x)$$ nhận giá trị nguyên khi và chỉ khi $$x$$ nguyên.*

- **Cách 1 (Tính liên tục & Định lý giá trị trung gian):** Với $$x > N$$ đủ lớn, $$Q'(x) > 0$$ nên $$Q$$ tăng ngặt trên $$(N, +\infty)$$. Lấy số nguyên $$k_1 > Q(N)$$, tồn tại $$x_1 > N$$ sao cho $$Q(x_1) = k_1 \in \mathbb{Z}$$, suy ra $$x_1 \in \mathbb{Z}$$ và $$Q(x_1 + 1) = k_2 \in \mathbb{Z}$$. Nếu $$k_2 > k_1 + 1$$ thì tồn tại $$a \in (x_1, x_1 + 1)$$ sao cho $$Q(a) = k_1 + 1 \in \mathbb{Z}$$, suy ra $$a \in \mathbb{Z}$$ (vô lý). Vậy $$Q(x_1 + n) = k_1 + n$$ với mọi $$n \ge 1$$, suy ra $$Q(x) = x + b$$ ($$b \in \mathbb{Z}$$).
- **Cách 2 (Định lý Lagrange):** Trên $$(N, +\infty)$$ tồn tại dãy vô hạn số nguyên $$x_k < x_{k+1} < \dots$$ sao cho $$Q(x_i) = i$$. Theo định lý Lagrange, tồn tại $$y_i \in (x_i, x_{i+1})$$ sao cho $$Q'(y_i) = \frac{1}{x_{i+1} - x_i} \le 1$$. Nếu $$\deg Q > 1$$ thì $$\lim_{i \to +\infty} Q'(y_i) = +\infty$$, mâu thuẫn. Vậy $$\deg Q = 1$$, $$Q(x) = x + b$$.
- **Cách 3 (Số học):** Đặt $$Q(x) = H(x) + a_n$$ với $$H(0) = 0$$. Với mọi số nguyên tố $$p > H(1)$$, tồn tại $$a > 1$$ sao cho $$H(a) = p$$, suy ra $$a \in \mathbb{Z}$$ là ước nguyên dương của $$p$$, nên $$a = p$$ hay $$H(p) = p$$ với vô hạn số nguyên tố $$p$$. Suy ra $$H(x) = x$$, $$Q(x) = x + b$$.
- **Cách 4 (Bổ đề bất khả quy & Định lý cơ bản của đại số):** Chứng minh bổ đề: *Nếu $$f(x) = x^n + a_1 x^{n-1} + \dots + a_{n-1} x \pm p$$ với $$p$$ nguyên tố thỏa mãn $$p > 1 + \lvert a_1 \rvert + \dots + \lvert a_{n-1} \rvert$$ thì $$f(x)$$ bất khả quy trên $$\mathbb{Z}[x]$$.* Áp dụng cho $$G(x) = Q(x) - Q(0) - p$$ với $$p$$ đủ lớn: $$G(x)$$ có nghiệm thực $$\alpha \in \mathbb{Z}$$, nên $$G(x) = (x - \alpha) H(x)$$, từ tính bất khả quy suy ra $$\deg G = 1$$.

**Kết luận Bài toán 2:** Chỉ có các đa thức bậc nhất $$P(x) = ax + b$$ với $$a, b \in \mathbb{Q}$$ và $$a \ne 0$$ thỏa mãn.

**Tài liệu:** [1] Tạp chí Pi, Tập 1, Số 9, năm 2017; [2] Prasolov, *Polynomials*, Springer, 2004; [3] https://artofproblemsolving.com/.

---

## Lời giải, đáp án

- **Đố vui:** Các chữ số đã biết là $$1, 4, 1, 5, 9, 2, 6, 5$$ — đây là các chữ số sau dấu phẩy của $$\pi = 3{,}14159265\dots$$, nên số cần tìm là $$3$$ (đáp án **c**).
- **Thổ ngữ châu Phi:** So sánh “KAF NAVCKI ROI” (*Lấy ba chiếc đi*), “KIR ROI PALT” (*Hãy cất ba đồng xu*) và “INOTI KAF KIR” (*Lấy mấy đồng xu ra cẩn thận nhé*), ta suy ra: `KAF` = Lấy, `ROI` = ba, `KIR` = đồng xu, `NAVCKI` = (mấy) chiếc bánh, `PAL` = Hãy cất, `INOTI` = cẩn thận (nhé). Vậy *“Hãy cất mấy chiếc bánh cẩn thận nhé”* là **“PAL NAVCKI INOTI”**.
