---
layout: pi_article
issue_slug: "tap8-so10"
section: "Học cùng Pi"
title: "Về một bài toán thi chọn đội tuyển Olympic Toán Trung Quốc năm 2014"
author: "Nguyễn Xuân Thọ"
pages: "38–42"
lang: vi
permalink: /pi/tap8-so10/ve-mot-bai-toan-thi-chon-doi-tuyen-olympic-toan-trung-quoc-nam-2014/
---

*Nguyễn Xuân Thọ (Đại học Bách Khoa Hà Nội)*

Bài toán sau đây xuất hiện trong kỳ thi chọn đội tuyển Olympic Toán Trung Quốc tham dự kỳ thi Toán quốc tế năm 2014:

> **Bài toán 1 (TST 3 – Ngày 1 – Bài 3).** *Tìm các cặp số nguyên dương $$(x, y)$$ thoả mãn*
>
> $$(x + 1)(x + 2)\cdots(x + 2014) = (y + 1)(y + 2)\cdots(y + 4028).$$

Bài toán 1 là trường hợp đặc biệt của một kết quả được Saradha và Shorey chứng minh vào năm 1990:

> **Định lý 1 (Saradha–Shorey [3]).** *Với mọi số nguyên dương $$n \ge 2$$, không tồn tại các số nguyên dương $$x, y$$ thoả mãn*
>
> $$(x + 1)(x + 2)\cdots(x + n) = (y + 1)(y + 2)\cdots(y + 2n). \qquad (1)$$

Tuy nhiên, chứng minh được đưa ra bởi Saradha và Shorey khá phức tạp, bài báo này trình bày một chứng minh đơn giản hơn cho Định lý 1 trong trường hợp $$n \ge 6$$. Bài báo có tham khảo các tài liệu [1] và [2].

## 1. Một số kết quả cơ bản

Với mỗi số nguyên tố $$p$$ và số nguyên dương $$n$$, ta ký hiệu $$v_p(n)$$ số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của số nguyên dương $$n$$.

> **Bổ đề 1.** *Với mọi số nguyên dương $$n$$ thì*
>
> $$v_2((n + 1)\cdots(2n)) = n.$$

*Chứng minh.* Đặt $$A_n = (n + 1)(n + 2)\cdots(2n)$$. Khi đó $$v_2(A_1) = 1, v_2(A_2) = 2, v_2(A_3) = 3$$ nên kết luận đúng với $$n = 1, 2, 3$$. Giả sử $$v_2(A_n) = n$$ với $$n$$ là một số nguyên dương. Do

$$\begin{aligned}
A_{n+1} &= (n + 2)(n + 3)\cdots(n + 1 + n + 1) \\
&= 2(n + 1)(n + 2)\cdots(2n)(2n + 1) \\
&= 2(2n + 1)A_n,
\end{aligned}$$

nên $$v_2(A_{n+1}) = 1 + v_2(A_n) = n + 1$$. Theo nguyên lý quy nạp thì kết luận đúng với mọi số nguyên dương $$n$$.

> **Bổ đề 2 ([2]).** *Cho các số thực $$x_1, x_2, \dots, x_n$$ thuộc khoảng $$(0, 1/2)$$. Đặt $$x = (x_1 + x_2 + \cdots + x_n)/n$$ và $$y = \max\{x_1^2, x_2^2, \dots, x_n^2\}$$. Khi đó*
>
> $$1 - x \ge \sqrt[n]{(1 - x_1)(1 - x_2)\cdots(1 - x_n)} > 1 - x - 2y. \qquad (2)$$
>
> *Dấu “$$=$$” xảy ra ở bất đẳng thức bên trái của $$(2)$$ khi và chỉ khi $$x_1 = x_2 = \cdots = x_n$$.*

*Chứng minh.* Sử dụng bất đẳng thức AM–GM ta có

$$\sqrt[n]{(1 - x_1)(1 - x_2)\cdots(1 - x_n)} \le \frac{1 - x_1 + 1 - x_2 + \cdots + 1 - x_n}{n} = 1 - x;$$

đẳng thức xảy ra khi và chỉ khi $$x_1 = x_2 = \cdots = x_n$$. Sử dụng bất đẳng thức AM–GM một lần nữa ta có

$$\frac{\dfrac{1}{1 - x_1} + \dfrac{1}{1 - x_2} + \cdots + \dfrac{1}{1 - x_n}}{n} \ge \frac{1}{\sqrt[n]{(1 - x_1)(1 - x_2)\cdots(1 - x_n)}}. \qquad (3)$$

Chú ý với mọi $$x \in (0, 1/2)$$ thì

$$\frac{1}{1 - x} = 1 + x + \frac{x^2}{1 - x} < 1 + x + 2x^2. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$ ta có

$$\begin{aligned}
\sqrt[n]{(1 - x_1)(1 - x_2)\cdots(1 - x_n)} &\ge \frac{n}{\dfrac{1}{1 - x_1} + \dfrac{1}{1 - x_2} + \cdots + \dfrac{1}{1 - x_n}} \\
&> \frac{n}{(1 + x_1 + 2x_1^2) + (1 + x_2 + 2x_2^2) + \cdots + (1 + x_n + 2x_n^2)} \\
&= \frac{1}{1 + x + \dfrac{2(x_1^2 + \cdots + x_n^2)}{n}} \\
&\ge \frac{1}{1 + x + 2y} \\
&> 1 - x - 2y.
\end{aligned}$$

> **Bổ đề 3.** *Cho số nguyên dương lẻ $$m$$ và các số nguyên dương đôi một phân biệt $$a_1, a_2, \dots, a_m$$ sao cho $$a_1 + a_2 + \cdots + a_m = mz$$, trong đó $$z$$ là một số nguyên dương. Khi đó*
>
> $$a_1 a_2 \dots a_m \le z \prod_{i=1}^{\frac{m-1}{2}} (z^2 - i^2).$$
>
> *Hơn nữa, dấu “$$=$$” đạt được với duy nhất bộ $$m$$ số nguyên liên tiếp $$z - \frac{m-1}{2}, \dots, z + \frac{m-1}{2}$$ (và các hoán vị của nó).*

*Chứng minh.* Nhận xét rằng, với $$z$$ và $$m$$ cố định, chỉ tồn tại hữu hạn các bộ số nguyên dương $$(a_1, a_2, \dots, a_m)$$ với $$a_1, a_2, \dots, a_m$$ đôi một phân biệt và thoả mãn

$$a_1 + a_2 + \cdots + a_m = mz.$$

Hơn nữa, theo giả thiết thì tập như vậy khác rỗng. Suy ra tồn tại một bộ $$(x_1, x_2, \dots, x_m)$$ sao cho $$x_1 x_2 \dots x_m$$ đạt giá trị lớn nhất. Không giảm tổng quát, giả sử $$x_1 < x_2 < \dots < x_m$$.

*Nhận xét:* $$x_{i+1} - x_i = 1$$ với mọi $$i = 1, 2, \dots, m - 1$$.

Nếu $$x_{i+1} - x_i \ge 2$$, xét bộ $$(y_1, y_2, \dots, y_m)$$ với $$y_j = x_j$$ nếu $$j \notin \{i, i + 1\}$$, $$y_i = x_i + 1$$ và $$y_{i+1} = x_{i+1} - 1$$. Khi đó

$$y_i y_{i+1} = x_i x_{i+1} + x_{i+1} - x_i - 1 \ge x_i x_{i+1} + 1 > x_i x_{i+1}.$$

Suy ra

$$y_1 y_2 \cdots y_m > x_1 x_2 \cdots x_m,$$

mà hiển nhiên $$y_1 < y_2 < \cdots < y_m$$ nên ta có điều mâu thuẫn. Nhận xét được chứng minh.

Từ nhận xét trên, ta suy ra $$x_1, x_2, \dots, x_m$$ là các số nguyên dương liên tiếp. Từ đó, do $$x_1 + x_2 + \cdots + x_m = mz$$ và $$m$$ là số lẻ nên chúng phải có dạng

$$x_i = z - \frac{m - 1}{2} + i - 1$$

với $$i = 1, 2, \dots, m$$. Suy ra

$$x_1 x_2 \cdots x_m = z \prod_{i=1}^{\frac{m-1}{2}} (z^2 - i^2).$$

Vậy, bổ đề được chứng minh.

## 2. Chứng minh cho Định lý 1 trong trường hợp $$n \ge 6$$

Giả sử tồn tại các số nguyên dương $$x, y$$ thoả mãn $$(1)$$. Gọi $$k$$ là một số nguyên dương trong tập $$\{1, 2, \dots, n\}$$ sao cho

$$v_2(x + k) = \max_{1 \le j \le n} \{v_2(x + j)\}.$$

Để ý rằng khi đó $$k$$ là duy nhất. Thật vậy, nếu tồn tại $$k' \neq k$$ sao cho $$v_2(x + k) = v_2(x + k')$$ thì bằng cách đặt $$x + k = 2^u(2a + 1), x + k' = 2^u(2a' + 1)$$, trong đó $$a, a'$$ là các số tự nhiên thì bằng cách chọn $$2a''$$ là một số chẵn bất kỳ nằm giữa $$2a + 1$$ và $$2a' + 1$$ ta nhận thấy rằng $$2^u \cdot 2a''$$ là một số nằm giữa $$x + k$$ và $$x + k'$$ có số mũ của $$2$$ trong phân tích ra thừa số lớn hơn $$u$$, mâu thuẫn.

Khi đó, với mọi $$i \neq k, 1 \le i \le n$$ thì $$v_2(x + i) < v_2(x + k)$$, dẫn đến

$$v_2(i - k) = v_2((x + i) - (x + k)) = v_2(x + i).$$

Suy ra

$$\begin{aligned}
v_2((x + 1)(x + 2)\cdots(x + n)) &= v_2(x + k) + \sum_{1 \le i \le n, i \neq k} v_2(i - k) \\
&= v_2(x + k) + v_2\left(\prod_{1 \le i \le n, i \neq k} (i - k)\right) \\
&\le v_2(x + k) + v_2((n - 1)!). \qquad (5)
\end{aligned}$$

Trong đó, ta đã sử dụng quan sát đơn giản $$\prod_{1 \le i \le n, i \neq k} (i - k) = (-1)^{k-1}(k - 1)!(n - k)! \mid (n - 1)!$$. Bất đẳng thức trên dẫn đến

$$\begin{aligned}
v_2(x + k) &\ge v_2((x + 1)(x + 2)\cdots(x + n)) - v_2((n - 1)!) \\
&= v_2((y + 1)(y + 2)\cdots(y + 2n)) - v_2((n - 1)!) \\
&\ge v_2((2n)!) - v_2((n - 1)!). \qquad (6)
\end{aligned}$$

Trong đó, ta đã sử dụng nhận xét $$(2n)! \mid (y + 1)(y + 2)\cdots(y + 2n)$$. Mặt khác từ Bổ đề 1, ta có

$$\begin{aligned}
v_2((2n)!) - v_2((n - 1)!) &= v_2((2n)!) - v_2(n!) + v_2(n) \\
&= v_2(n) + v_2((n + 1)(n + 2)\cdots(2n)) \\
&= v_2(n) + n. \qquad (7)
\end{aligned}$$

Kết hợp $$(5), (6)$$, và $$(7)$$ ta được

$$x + k \ge 2^{v_2(x+k)} \ge 2^{n + v_2(n)} \ge 2^n.$$

Do $$k \le n$$ nên điều đó chứng tỏ

$$x > 2^n - n.$$

Từ đó suy ra

$$\begin{aligned}
(y + 2n)^{2n} &> (y + 1)(y + 2)\cdots(y + 2n) \\
&= (x + 1)(x + 2)\cdots(x + n) \\
&> ((2^n - n) + 1)((2^n - n) + 2)\cdots((2^n - n) + n) \\
&> (2^n - n)^n.
\end{aligned}$$

Bất đẳng thức này dẫn đến

$$y > \sqrt{2^n - n} - 2n.$$

Đặt $$x + n = a$$ và $$y + n + 1/2 = b$$. Lấy căn bậc $$n$$ hai vế của $$(1)$$ ta được

$$a\sqrt[n]{\left(1 - \frac{1}{a}\right)\left(1 - \frac{2}{a}\right)\cdots\left(1 - \frac{n}{a}\right)} = b^2 \sqrt[n]{\left(1 - \frac{1}{4b^2}\right)\left(1 - \frac{3^2}{4b^2}\right)\cdots\left(1 - \frac{(2n - 1)^2}{4b^2}\right)}. \qquad (8)$$

Gọi $$A$$ là giá trị dương chung của hai vế của $$(8)$$. Áp dụng Bổ đề 2 cho vế trái của $$(8)$$ ta được

$$a\left(1 - \frac{1}{n}\left(\frac{1}{a} + \frac{2}{a} + \cdots + \frac{n}{a}\right)\right) > A > a\left(1 - \frac{1}{n}\left(\frac{1}{a} + \frac{2}{a} + \cdots + \frac{n}{a}\right) - \frac{2}{a^2}\right).$$

Suy ra

$$a - \frac{n + 1}{2} > A > a - \frac{n + 1}{2} - \frac{2}{a}. \qquad (9)$$

Áp dụng Bổ đề 2 cho vế phải của $$(8)$$ và sử dụng đẳng thức

$$1 + 3^2 + \cdots + (2n - 1)^2 = \frac{n(2n - 1)(2n + 1)}{3}$$

ta được

$$b^2\left(1 - \frac{1}{n} \cdot \frac{n(2n - 1)(2n + 1)}{12b^2}\right) > A > b^2\left(1 - \frac{1}{n} \cdot \frac{n(2n - 1)(2n + 1)}{12b^2} - \frac{2}{4b^4}\right).$$

Suy ra

$$b^2 - \frac{4n^2 - 1}{12} > A > b^2 - \frac{4n^2 - 1}{12} - \frac{1}{2b^2}. \qquad (10)$$

Do $$n \ge 6$$ nên

$$b^2 = (y + n + 1/2)^2 > (\sqrt{2^n - n} - n + 1/2)^2 > 4. \qquad (11)$$

Chú ý là

$$\begin{aligned}
b^2 - \frac{4n^2 - 1}{12} &= \left(y + n + \frac{1}{2}\right)^2 - \frac{4n^2 - 1}{12} \\
&= (y + n)^2 + (y + n) + \frac{1 - n^2}{3}. \qquad (12)
\end{aligned}$$

Để kết thúc, ta sẽ dựa vào các bất đẳng thức thu được để ước lượng $$\{A\}$$, phần lẻ của $$A$$ theo hai cách khác nhau, từ đó suy ra điều mâu thuẫn.

**Trường hợp 1:** $$n$$ chẵn. Do $$a = x + n > n \cdot 2^n > 16$$ và $$(n + 1)/2 \notin \mathbb{Z}^+$$, nên từ $$(9)$$ ta có

$$\{A\} \in \left(\frac{1}{2} - \frac{1}{8}, \frac{1}{2}\right). \qquad (13)$$

- **Trường hợp 1.1:** $$3 \nmid n$$. Khi đó $$3 \mid 1 - n^2$$. Từ $$(10), (11)$$, và $$(12)$$ ta được

$$\{A\} \in \left(1 - \frac{1}{8}, 1\right). \qquad (14)$$

- **Trường hợp 1.2:** $$3 \mid n$$. Từ $$(10), (11)$$, và $$(12)$$ ta được

$$\{A\} \in \left(\frac{1}{3} - \frac{1}{8}, \frac{1}{3}\right). \qquad (15)$$

Cả $$(14)$$ và $$(15)$$ đều mâu thuẫn với $$(13)$$.

**Trường hợp 2:** $$n$$ lẻ. Do $$a = x + n > n \cdot 2^n > 16$$ và $$(n + 1)/2 \in \mathbb{Z}^+$$, nên từ $$(9)$$ ta suy ra

$$\{A\} \in \left(1 - \frac{1}{8}, 1\right). \qquad (16)$$

- **Trường hợp 2.1:** $$3 \mid n$$. Khi này, do $$3 \mid n$$ nên từ $$(10), (11)$$, và $$(12)$$ ta suy ra

$$\{A\} \in \left(\frac{1}{3} - \frac{1}{8}, \frac{1}{3}\right), \qquad (17)$$

mâu thuẫn với $$(16)$$.

- **Trường hợp 2.2:** $$3 \nmid n$$. Do $$n$$ lẻ nên từ $$(9)$$ ta suy ra phần nguyên của $$A$$ bằng

$$[A] = a - \frac{n + 1}{2} - 1.$$

Do $$n$$ lẻ và $$n$$ không chia hết cho $$3$$ nên từ $$(10), (11)$$ và $$(12)$$ ta lại suy ra phần nguyên của $$A$$ bằng

$$[A] = b^2 - \frac{4n^2 - 1}{12} - 1.$$

Do đó

$$a - \frac{n + 1}{2} - 1 = b^2 - \frac{4n^2 - 1}{12} - 1.$$

Suy ra

$$x + \frac{n - 1}{2} = y^2 + (2n + 1)y + \frac{(n + 1)(2n + 1)}{3}.$$

Đặt $$z = x + \dfrac{n - 1}{2}$$. Khi đó, $$y^2 + (2n + 1)y = z - \dfrac{(n + 1)(2n + 1)}{3}$$ và với mọi $$i = 1, 2, \dots, n$$, ta có

$$\begin{aligned}
(y + i)(y + 2n + 1 - i) &= y^2 + (2n + 1)y + i(2n + 1 - i) \\
&= z - \frac{(n + 1)(2n + 1)}{3} + i(2n + 1 - i).
\end{aligned}$$

Từ đó, ta có thể viết lại $$(1)$$ dưới dạng

$$\prod_{i=1}^n \left(z - \frac{n - 1}{2} + i\right) = \prod_{i=1}^n \left(z - \frac{(n + 1)(2n + 1)}{3} + i(2n + 1 - i)\right). \qquad (18)$$

Do

$$\sum_{i=1}^n \left(z - \frac{n(2n + 1)}{3} + i(2n + 1 - i)\right) = nz,$$

và các số $$z - \dfrac{(n + 1)(2n + 1)}{3} + i(2n + 1 - i)$$, với $$i = 1, 2, \dots, n$$, đôi một phân biệt, nên từ Bổ đề 3 ta có

$$\text{VP}(18) \le z \prod_{i=1}^{\frac{n-1}{2}} (z^2 - i^2) < z\left(z + \frac{n - 1}{2}\right)\left(z + \frac{n + 1}{2}\right) \prod_{i=1}^{\frac{n-3}{2}} (z^2 - i^2) = \text{VT}(18),$$

mâu thuẫn. Do vậy phương trình $$(1)$$ không có nghiệm nguyên dương với $$n \ge 6$$.

## 3. Bài tập

Để kết thúc bài báo, tác giả xin dành hai bài tập dưới đây cho bạn đọc.

**Bài 1:** Chứng minh phương trình $$(1)$$ không có nghiệm nguyên dương nếu $$n \in \{2, 3, 4, 5\}$$.

**Bài 2:** Chứng minh phương trình

$$(y(y + 2))^{253} = (x + 1)(x + 2)\cdots(x + 2024)$$

không có nghiệm nguyên dương.

### Tài liệu tham khảo

[1] AOPS, *China Team Selection Test 2014 TST 3 Day 1 Q3*. `https://artofproblemsolving.com/community/c6h582007p3439358`

[2] P. Y. Lee and B. Xiong, *Mathematical Olympiad In China (2011 – 2014): Problems And Solutions*, Mathematical Olympiad Series Book 15, World Scientific / East China Normal Univ Press, China (March 22, 2018).

[3] N. Saradha and T. N. Shorey, On the ratio of two blocks of consecutive integers, *Proc. Indian Acad. Sci. (Math. Sci.)* 100 (1990), 107–132.
