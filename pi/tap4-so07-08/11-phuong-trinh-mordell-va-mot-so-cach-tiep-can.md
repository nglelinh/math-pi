---
layout: pi_article
issue_slug: "tap4-so07-08"
volume: 4
issue: "7-8"
year: 2020
slug: "phuong-trinh-mordell-va-mot-so-cach-tiep-can"
section: "Đường vào Toán học"
title: "Phương trình Mordell và một số cách tiếp cận"
author: "Đào Phương Bắc"
pages: "45–51"
lang: vi
permalink: /pi/tap4-so07-08/phuong-trinh-mordell-va-mot-so-cach-tiep-can/
---

*Khoa Toán – Cơ – Tin học, Đại học Khoa học Tự nhiên – ĐHQG Hà Nội.*

## 1. Giới thiệu

Trong bài viết này chúng ta cùng thảo luận một số phương pháp tiếp cận về một lớp phương trình Diophantine dạng **Mordell**:

$$y^2 = x^3 + k,$$

với $$k$$ là một số nguyên khác $$0$$. Louis Joel Mordell (1888–1972) là một trong số những người đầu tiên quan tâm đến các phương trình kiểu này và chỉ ra rằng phương trình chỉ có hữu hạn nghiệm. Nhiều phương trình Mordell có việc tìm tất cả nghiệm không hề dễ dàng; chẳng hạn phương trình $$y^2 = x^3 + 24$$ chỉ có các nghiệm: $$(-2, \pm 4)$$, $$(1, \pm 5)$$, $$(10, \pm 32)$$, và $$(8158, \pm 736844)$$.

## 2. Một số phương trình đơn giản

**Ví dụ 1 (Olympic Ý, 1994).** Giải phương trình nghiệm nguyên $$y^2 = x^3 + 16$$.

*Lời giải.* Viết lại $$(y - 4)(y + 4) = x^3$$.
- Nếu $$y$$ lẻ thì $$\text{ƯCLN}(y - 4, y + 4) = 1$$, nên $$y - 4$$ và $$y + 4$$ đều là lập phương (sai khác dấu $$\pm$$). Tính toán trực tiếp thấy trường hợp này không xảy ra.
- Nếu $$y$$ chẵn thì $$x$$ chẵn. Đặt $$x = 2x_1, y = 2y_1$$ được $$(y_1 - 2)(y_1 + 2) = 2x_1^3$$. Suy ra $$y_1 = 2u, x_1 = 2v$$, kéo theo $$(u - 1)(u + 1) = 4v^3$$. Lại đặt $$u - 1 = 2u'$$ được $$u'(u' + 1) = v^3$$. Vì $$\text{ƯCLN}(u', u' + 1) = 1$$ nên mỗi thừa số là lập phương, suy ra $$u' = 0$$ hoặc $$u' = -1$$, dẫn đến tất cả các nghiệm là $$(x, y) = (0, \pm 4)$$.

**Ví dụ 2.** Chứng minh rằng phương trình $$y^2 = x^3 - 5$$ không có nghiệm nguyên.

*Lời giải.* Xét đồng dư modulo $$4$$: $$y^2 \equiv x^3 - 1 \pmod 4$$, suy ra $$y$$ chẵn và $$x \equiv 1 \pmod 4$$. Viết lại phương trình:

$$y^2 + 4 = x^3 - 1 = (x - 1)(x^2 + x + 1).$$

Vì $$x \equiv 1 \pmod 4$$ nên $$3 \le x^2 + x + 1 \equiv 3 \pmod 4$$, suy ra $$x^2 + x + 1$$ có ước nguyên tố dạng $$p \equiv 3 \pmod 4$$. Do đó $$p \mid y^2 + 4$$ với $$p \equiv 3 \pmod 4$$, mâu thuẫn với bổ đề quen biết: nếu số nguyên tố lẻ $$p \mid a^2 + b^2$$ thì hoặc $$p \mid a, b$$ hoặc $$p \equiv 1 \pmod 4$$.

**Bài tập 3.** Chứng minh rằng phương trình $$y^2 = x^3 + 7$$ không có nghiệm nguyên.

## 3. Tính chất phân tích duy nhất của vành số nguyên Gauss và áp dụng

### 3.1. Một số khái niệm cơ bản

Tập trung vào các vành con $$R \subset \mathbb{C}$$ (chứa $$1$$, khép kín với phép cộng, trừ và nhân).

- **Định nghĩa 1.** Vành $$R$$ là một *miền Euclid* nếu tồn tại hàm $$\lambda : R \setminus \{0\} \to \mathbb{N}$$ sao cho với mọi $$a, b \in R, b \ne 0$$, tồn tại $$c, d \in R$$ thỏa $$a = cb + d$$ với $$d = 0$$ hoặc $$\lambda(d) < \lambda(b)$$. (Ví dụ 4: $$\mathbb{Z}$$ là vành Euclid với $$\lambda(x) = \lvert x\rvert$$.)
- **Định nghĩa 2.** Phần tử $$u \in R$$ là *khả nghịch* nếu tồn tại $$v \in R$$ sao cho $$uv = 1$$. Hai phần tử $$a, b$$ *liên kết* nếu $$b = au$$ với $$u$$ khả nghịch. Phần tử $$p$$ *bất khả quy* nếu không khả nghịch và từ $$p = ab$$ suy ra $$p$$ liên kết với $$a$$ hoặc $$b$$.
- **Định lý 1.** Nếu $$R$$ là một vành Euclid thì mọi phần tử $$a \in R$$ đều phân tích được thành tích $$a = u p_1^{r_1} \cdots p_k^{r_k}$$ (với $$u$$ khả nghịch, $$p_i$$ bất khả quy đôi một không liên kết), và phân tích này là duy nhất sai khác thứ tự và các phần tử liên kết.

### 3.2. Vành các số nguyên Gauss

Ký hiệu $$\mathbb{Z}[i] = \{a + bi \mid a, b \in \mathbb{Z}\}$$.

- **Định nghĩa 3.** Chuẩn của $$\alpha = a + bi \in \mathbb{Z}[i]$$ là $$N(\alpha) = (a + bi)(a - bi) = a^2 + b^2$$.
- **Mệnh đề 2.** Các phần tử khả nghịch của $$\mathbb{Z}[i]$$ là $$\pm 1, \pm i$$ (chính là các phần tử có chuẩn bằng $$1$$).
- **Định lý 3.** Vành các số nguyên Gauss $$\mathbb{Z}[i]$$ là một vành Euclid (với $$\lambda(\alpha) = N(\alpha)$$), do đó có tính chất phân tích duy nhất.

**Ví dụ 6.** Nghiệm nguyên duy nhất của phương trình $$y^2 = x^3 - 1$$ là $$(1, 0)$$.

*Lời giải.* Trong $$\mathbb{Z}[i]$$, phân tích $$(y + i)(y - i) = x^3$$. Gọi $$d = \text{ƯCLN}(y + i, y - i)$$. Ta có $$d \mid 2i = (1 + i)^2$$, mà $$1 + i$$ bất khả quy. Nếu $$y$$ lẻ thì $$x^3 \equiv 2 \pmod 4$$ (vô lý), nên $$y$$ chẵn, suy ra $$1 + i \nmid y + i$$, do đó $$\text{ƯCLN}(y + i, y - i) = 1$$. Vì các phần tử khả nghịch $$\{\pm 1, \pm i\}$$ đều là lập phương trong $$\mathbb{Z}[i]$$, tồn tại $$\alpha = a + bi \in \mathbb{Z}[i]$$ sao cho $$y + i = \alpha^3$$. Suy ra:

$$x = a(a^2 - 3b^2), \qquad 1 = b(3a^2 - b^2),$$

dẫn đến $$b = \pm 1$$ và $$(x, y) = (1, 0)$$.

**Định lý 4 (V.–A. Lebesgue).** *Với $$p \ge 3$$ là một số nguyên tố, phương trình $$y^2 = x^p - 1$$ chỉ có nghiệm nguyên $$(1, 0)$$.* (Đây là trường hợp riêng của giả thuyết Catalan (1844) do P. Mihăilescu chứng minh năm 2004.)

**Ví dụ 7.** Giải phương trình $$y^2 = x^3 - 4$$.

*Lời giải.*
- *Trường hợp 1: $$y$$ lẻ.* Trong $$\mathbb{Z}[i]$$, $$(2 + iy)(2 - iy) = x^3$$. Đặt $$z = \text{ƯCLN}(2 + iy, 2 - iy) = c + di$$. Ta có $$z \mid 4 \Rightarrow N(z) = c^2 + d^2 \mid 16$$, và $$z \mid 2 + iy \Rightarrow c^2 + d^2 \mid 4 + y^2$$. Vì $$y$$ lẻ nên $$c^2 + d^2 = 1$$, tức $$z$$ khả nghịch. Suy ra $$2 + iy = (a + ib)^3$$, tức $$a(a^2 - 3b^2) = 2$$ và $$3a^2b - b^3 = y$$. Giải được $$a = \pm 1$$ hoặc $$a = \pm 2$$, dẫn đến $$x = 5, y = \pm 11$$.
- *Trường hợp 2: $$y$$ chẵn.* Đặt $$y = 2u, x = 2v$$ được $$u^2 + 1 = 2v^3$$, hay $$(u + i)(u - i) = 2v^3$$. Vì $$\text{ƯCLN}(u - i, u + i) = 1$$ và $$2 = (1 + i)(1 - i)$$, ta có $$u + i = (1 + i)(a + bi)^3$$. Đồng nhất phần thực và phần ảo:

$$\begin{cases} a^3 - 3a^2b - 3ab^2 + b^3 = u, \\ a^3 + 3a^2b - 3b^2 - b^3 = 1. \end{cases}$$

*(Lưu ý: phương trình thứ hai phân tích thành $$(a - b)(a^2 + 4ab + b^2) = 1$$.)* Xét $$a - b = 1$$ cho nghiệm $$(a, b) = (1, 0)$$ hoặc $$(0, -1)$$, dẫn đến $$(x, y) \in \{(2, 2), (2, -2)\}$$; hệ $$a - b = -1, a^2 + 4ab + b^2 = -1$$ vô nghiệm modulo $$3$$.

Vậy đáp số là $$(x, y) \in \{(5, \pm 11), (2, \pm 2)\}$$.

## 4. Các số nguyên đại số và tính phân tích duy nhất của các idêan

Xét $$\mathbb{Q}(\sqrt{d}) := \{a + b\sqrt{d} \mid a, b \in \mathbb{Q}\}$$ với $$d \in \mathbb{Z}$$ không có ước chính phương, và ánh xạ chuẩn $$N(a + b\sqrt{d}) = a^2 - db^2$$ (có tính nhân tính $$N(xy) = N(x)N(y)$$).

- **Định nghĩa 4.** $$\alpha \in \mathbb{Q}(\sqrt{d})$$ là một *phần tử nguyên* nếu $$\alpha$$ là nghiệm của một đa thức hệ số nguyên với hệ số cao nhất bằng $$1$$.
- **Định lý 5.** Vành các phần tử nguyên trong $$\mathbb{Q}(\sqrt{d})$$ là:

$$\mathcal{O}_{\mathbb{Q}(\sqrt{d})} = \begin{cases} \mathbb{Z}[\sqrt{d}] = \{a + b\sqrt{d} \mid a, b \in \mathbb{Z}\} & \text{nếu } d \equiv 2, 3 \pmod 4, \\ \mathbb{Z}\left[\frac{1 + \sqrt{d}}{2}\right] = \left\{\frac{a + b\sqrt{d}}{2} \mid a, b \in \mathbb{Z}, \, a \equiv b \pmod 2\right\} & \text{nếu } d \equiv 1 \pmod 4. \end{cases}$$

- **Định lý 7 (K. Heegner 1952, H. Stark, A. Baker 1966).** Với $$d < 0$$ không có ước chính phương, vành nguyên của $$\mathbb{Q}(\sqrt{d})$$ có tính chất phân tích duy nhất khi và chỉ khi:

$$d \in \{-1, -2, -3, -7, -11, -19, -43, -67, -163\}.$$

**Ví dụ 9.** Phương trình $$y^2 + 2 = x^3$$ chỉ có các nghiệm nguyên $$(3, \pm 5)$$. *(Trong $$\mathbb{Z}[\sqrt{-2}]$$, phân tích $$(y + \sqrt{-2})(y - \sqrt{-2}) = x^3$$ và kiểm tra các thừa số nguyên tố cùng nhau cho $$y + \sqrt{-2} = (a + b\sqrt{-2})^3$$, suy ra $$1 = b(3a^2 - 2b^2)$$, từ đó $$b = \pm 1, a = \pm 1$$ và $$(x, y) = (3, \pm 5)$$.)*

**Định lý 8 (Mordell).** *Nếu phương trình $$y^2 = x^3 + k$$ (với $$k$$ không chứa lũy thừa bậc $$6$$ của một số nguyên) có một nghiệm hữu tỷ $$(x, y)$$ với $$xy \ne 0$$, thì phương trình có vô hạn nghiệm hữu tỷ, miễn là $$k \ne 1, -432$$.*

**Bài tập 10.** Chứng minh rằng phương trình nghiệm nguyên $$y^2 + 8 = x^3$$ chỉ có nghiệm $$(2, 0)$$.

Khi vành các số nguyên không có tính phân tích duy nhất theo phần tử, ta thay thế bằng sự phân tích thành **idêan**:

- **Định lý 9.** *Mọi idêan thực sự khác $$0$$ của $$\mathcal{O}_{\mathbb{Q}(\sqrt{d})}$$ đều có phân tích duy nhất dưới dạng $$I = P_1^{r_1} P_2^{r_2} \cdots P_n^{r_n}$$, trong đó $$P_1, \dots, P_n$$ là các idêan nguyên tố phân biệt và $$r_i \ge 0$$ xác định duy nhất.*

Nhờ định lý này, ta giải quyết được thêm nhiều phương trình Mordell (Ví dụ 11: $$y^2 = x^3 + 13$$ chỉ có nghiệm $$(17, \pm 70)$$; Ví dụ 12: $$y^2 = x^3 + 193$$ chỉ có nghiệm $$(257, \pm 4120)$$).

## 5. Một số chú thích về lịch sử

Quá trình mở rộng từ số nguyên sang phần tử bất khả quy rồi đến idêan gắn liền với Định lý cuối cùng của Fermat ($$x^n + y^n = z^n$$). Năm 1847, G. Lamé công bố một chứng minh dựa trên phân tích $$z^p - y^p = \prod_{k=0}^{p-1}(z - \zeta^k y)$$ trong $$\mathbb{Z}[\zeta_p]$$, nhưng J. Liouville chỉ ra lỗ hổng là $$\mathbb{Z}[\zeta_p]$$ nói chung không có tính nhân tử hóa duy nhất (ví dụ A. Cauchy tìm ra $$\mathbb{Z}[\zeta_{23}]$$ không nhân tử hóa duy nhất). Sau đó, E. Kummer xây dựng khái niệm *số lý tưởng* (ideal numbers) để chứng minh Bài toán Fermat cho các số nguyên tố *chính quy* (được R. Dedekind chính xác hóa thành khái niệm *idêan*), mang lại cho Kummer Huy chương Vàng của Viện Hàn lâm Khoa học Pháp năm 1857.

## Tài liệu

- [1] S. Alaca; Kenneth S. Williams: *Introductory algebraic number theory*. Cambridge University Press, 2004.
- [2] Titu Andreescu; Dorin Andrica; Ion Cucurezeanu: *An Introduction to Diophantine equations. A problem-based approach*. Birkhäuser Verlag, 2010.
- [5] K. Conrad: *The Gaussian integers*, `https://kconrad.math.uconn.edu/blurbs/ugradnumthy/Zinotes.pdf`
- [6] K. Conrad: *Examples of Mordell's equations*, `https://kconrad.math.uconn.edu/blurbs/gradnumthy/mordelleqn1.pdf`
- [10] L. J. Mordell: *The infinity of rational solutions of $$y^2 = x^3 + k$$*. J. London Math. Soc. 41 (1966), 523–525.
- [11] J. S. Milne (2017), *Algebraic Number Theory*, `http://jmilne.org`
