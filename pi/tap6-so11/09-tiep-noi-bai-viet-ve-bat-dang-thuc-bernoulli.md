---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "tiep-noi-bai-viet-ve-bat-dang-thuc-bernoulli"
section: "Học cùng Pi"
title: "Tiếp nối bài viết về bất đẳng thức Bernoulli"
author: "Nguyễn Tuấn Anh"
pages: "34–39"
lang: vi
permalink: /pi/tap6-so11/tiep-noi-bai-viet-ve-bat-dang-thuc-bernoulli/
---

*Nguyễn Tuấn Anh*[^1]

[^1]: THPT chuyên Nguyễn Quang Diêu, Đồng Tháp.

## Giới thiệu

Trong tạp chí Pi tháng 10 năm 2021, tác giả Trần Nam Dũng giới thiệu đến bất đẳng thức Bernoulli, ở đó tác giả có đề cập đến việc bất đẳng thức Cauchy (hay còn gọi là bất đẳng thức trung bình cộng và trung bình nhân) tương đương với bất đẳng thức Bernoulli. Bài viết này sẽ tổng hợp nhiều hơn các bất đẳng thức tương đương như vậy cũng như một số chứng minh đặc sắc có liên quan. Bài viết kết thúc với một số bài toán xuất hiện trong các kỳ thi Olympic mà ở đó bất đẳng thức Bernoulli có vai trò then chốt trong lời giải.

## 1. Một số bất đẳng thức tương đương với bất đẳng thức Bernoulli

Nhắc lại rằng bất đẳng thức Bernoulli cho số mũ thực được phát biểu như sau (xem [1, Định lý 2]): Cho số thực $$x > -1$$ và số thực $$\alpha$$. Khi đó,

1. Với $$0 < \alpha < 1$$, ta có $$(1 + x)^\alpha \le 1 + \alpha x$$.
2. Với $$\alpha > 1$$ hoặc $$\alpha < 0$$, ta có $$(1 + x)^\alpha \ge 1 + \alpha x$$.

Dấu “$$=$$” xảy ra khi và chỉ khi $$x = 0$$.

Chúng ta sẽ bắt đầu với kết quả sau đây.

**Định lý 1.** *Các mệnh đề sau là tương đương:*

*(a) Với $$x > -1$$ và $$\alpha \in (0; 1)$$, $$(1 + x)^\alpha \le 1 + \alpha x$$.*

*(b) Với mọi số thực dương $$\alpha, x, y$$, trong đó $$\alpha \in (0; 1)$$, $$x^\alpha y^{1 - \alpha} \le \alpha x + (1 - \alpha)y$$.*

*(c) Hàm số $$y = \ln x$$ là hàm lõm trên $$(0; +\infty)$$. (Ở đây, ta nói một hàm số $$f$$ trên khoảng $$I$$ là lõm nếu với mọi $$x, y \in I$$ và $$\alpha \in (0; 1)$$ thì $$f(\alpha x + (1 - \alpha)y) \ge \alpha f(x) + (1 - \alpha)f(y)$$[^2].)*

*(d) (Bất đẳng thức Young.) Với $$x, y > 0$$, $$p, q$$ là các số thực dương thỏa mãn $$\frac{1}{p} + \frac{1}{q} = 1$$ thì*

$$\frac{x^p}{p} + \frac{y^q}{q} \ge xy.$$

[^2]: Lưu ý rằng định nghĩa này khác với một số tài liệu, trong đó hàm số như vậy được gọi là lồi!

**Chứng minh.**

- *(a) $$\Rightarrow$$ (b).* Thay $$x + 1$$ bằng $$x$$ vào bất đẳng thức (a) ta có $$x^\alpha \le 1 + \alpha(x - 1)$$, hay $$x^\alpha \le (1 - \alpha) + \alpha x$$ với mọi $$x > 0, \alpha \in (0; 1)$$. Nhân cả hai vế của bất đẳng thức vừa nhận được với số thực dương $$y$$ ta được:

  $$x^\alpha y \le (1 - \alpha)y + \alpha xy.$$

  (Bất đẳng thức này đúng với mọi $$x > 0, y > 0, \alpha \in (0; 1)$$.) Thay $$x$$ bằng $$\frac{x}{y}$$ vào bất đẳng thức này, ta thu được:

  $$x^\alpha y^{1 - \alpha} \le (1 - \alpha)y + \alpha x,$$

  nghĩa là bất đẳng thức (b) là đúng.

- *(b) $$\Rightarrow$$ (c).* Sử dụng định nghĩa của hàm lõm.

- *(c) $$\Rightarrow$$ (d).* Vì $$y = \ln x$$ là hàm lõm nên:

  $$\ln\left(\frac{1}{p}x^p + \frac{1}{q}y^q\right) \ge \frac{1}{p}\ln x^p + \frac{1}{q}\ln x^q,$$

  *(tức $$\frac{1}{p}\ln x^p + \frac{1}{q}\ln y^q$$)*, do đó

  $$\frac{x^p}{p} + \frac{y^q}{q} \ge xy,$$

  hay nói cách khác, (d) đúng.

- *(d) $$\Rightarrow$$ (a).* Xét $$\alpha \in (0; 1)$$. Khi đó tồn tại số thực $$p > 1$$ sao cho $$\frac{1}{p} = \alpha$$. Đặt $$1 - \alpha = \frac{1}{q}$$ (như vậy $$q > 1$$). Thay $$x, y$$ tương ứng bởi $$x^\alpha, y^{1 - \alpha}$$ (tức thay $$x^p, y^q$$) vào bất đẳng thức Young ta nhận được

  $$x^\alpha y^{1 - \alpha} \le \alpha x + (1 - \alpha)y.$$

  Bất đẳng thức này đúng với mọi số thực $$x, y > 0, \alpha \in (0; 1)$$. Đặc biệt, với $$y = 1$$ ta được:

  $$x^\alpha \le \alpha x + (1 - \alpha),$$

  với mọi $$x > 0, \alpha \in (0; 1)$$, hay nói cách khác:

  $$x^\alpha \le 1 + \alpha(x - 1).$$

  Thay $$x$$ bằng $$x + 1$$, ta thu được:

  $$(x + 1)^\alpha \le 1 + \alpha x$$

  với mọi $$x > -1, \alpha \in (0; 1)$$. Vậy (a) đúng.

Tóm lại $$(a) \Leftrightarrow (b) \Leftrightarrow (c) \Leftrightarrow (d)$$.

Tiếp theo, tác giả xin trình bày một mạch tương đương dài hơn giữa nhiều bất đẳng thức quen thuộc với bất đẳng thức Bernoulli.

**Định lý 2.** *Các mệnh đề sau là tương đương:*

$$(T_1)$$: Với $$x > -1, \alpha \ge 1$$ thì $$(1 + x)^\alpha \ge 1 + \alpha x$$.

$$(T_2)$$: Với $$x > -1, \alpha \le 0$$ thì $$(1 + x)^\alpha \ge 1 + \alpha x$$.

$$(T_3)$$: Với $$x > -1, 0 \le \alpha \le 1$$ thì $$(1 + x)^\alpha \le 1 + \alpha x$$.

$$(T_4)$$: Với mọi số nguyên dương $$n$$ và các số thực $$a_i, q_i > 0\ (1 \le i \le n)$$, $$\alpha \ge 1$$ thỏa mãn $$\sum_{i=1}^n q_i = 1$$ thì

$$\sum_{i=1}^n q_i a_i^\alpha \ge \left(\sum_{i=1}^n q_i a_i\right)^\alpha$$

*(lưu ý: trong bản in tại $$(T_4)$$ ghi $$\le$$ và $$(T_5)$$ ghi $$\ge$$; thực chất với $$\alpha \ge 1$$ hàm $$t^\alpha$$ lồi nên dấu đúng là $$\ge$$, còn với $$0 < \alpha < 1$$ dấu là $$\le$$).*

$$(T_5)$$: Với mọi số nguyên dương $$n$$ và các số thực $$a_i, q_i > 0\ (1 \le i \le n)$$, $$\alpha \ge 1$$ thỏa mãn $$\sum_{i=1}^n q_i = 1$$ thì

$$\sum_{i=1}^n q_i a_i^\alpha \ge \left(\sum_{i=1}^n q_i a_i\right)^\alpha.$$

$$(T_6)$$: Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i, p_i\ (1 \le i \le n)$$, định nghĩa $$M_r\ (r > 0)$$ như sau:

$$M_r = \begin{cases} \left(\dfrac{p_1 a_1^r + p_2 a_2^r + \dots + p_n a_n^r}{p_1 + p_2 + \dots + p_n}\right)^{\frac{1}{r}}, & r \ne 0, \\ (a_1^{p_1} a_2^{p_2} \cdots a_n^{p_n})^{\frac{1}{p_1 + p_2 + \dots + p_n}}, & r = 0. \end{cases}$$

Khi đó, với mọi $$r < s$$ thì

$$M_r \le M_s.$$

$$(T_7)$$: *(Bất đẳng thức Hölder.)* Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i, b_i\ (1 \le i \le n)$$, $$p, q$$ thỏa mãn $$\frac{1}{p} + \frac{1}{q} = 1$$. Khi đó:

$$\sum_{i=1}^n a_i b_i \le \left(\sum_{i=1}^n a_i^p\right)^{\frac{1}{p}} \left(\sum_{i=1}^n b_i^q\right)^{\frac{1}{q}}.$$

$$(T_8)$$: *(Bất đẳng thức Cauchy–Schwarz.)* Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i, b_i\ (1 \le i \le n)$$ thì

$$\left(\sum_{i=1}^n a_i b_i\right)^2 \le \left(\sum_{i=1}^n a_i^2\right) \left(\sum_{i=1}^n b_i^2\right).$$

$$(T_9)$$: Với mọi số thực dương $$a, b$$,

$$\frac{1}{2}\ln a + \frac{1}{2}\ln b \le \ln\left(\frac{a + b}{2}\right).$$

$$(T_{10})$$: Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i, p_i\ (1 \le i \le n)$$ thì

$$\frac{\sum_{i=1}^n p_i \ln a_i}{\sum_{i=1}^n p_i} \le \ln\left(\frac{\sum_{i=1}^n p_i a_i}{\sum_{i=1}^n p_i}\right).$$

$$(T_{11})$$: Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i, p_i\ (1 \le i \le n)$$ thì

$$\prod_{i=1}^n a_i^{\frac{p_i}{\sum_{k=1}^n p_k}} \le \frac{\sum_{i=1}^n p_i a_i}{\sum_{k=1}^n p_k}.$$

$$(T_{12})$$: Với mọi số nguyên dương $$m, n$$ và các số thực dương $$\alpha_j, \beta_i\ (1 \le i \le m, 1 \le j \le n)$$ thỏa mãn $$\sum_{j=1}^n \alpha_j = \sum_{i=1}^m \beta_i = 1$$, định nghĩa

$$G_i = a_{i,1}^{\alpha_1} a_{i,2}^{\alpha_2} \cdots a_{i,n}^{\alpha_n} \quad \text{và} \quad A_j = \beta_1 a_{1,j} + \beta_2 a_{2,j} + \dots + \beta_m a_{m,j},$$

(với $$i = 1, 2, \ldots, m;\ j = 1, 2, \ldots, n$$ và $$a_{k,l} > 0$$). Khi đó:

$$\sum_{i=1}^m \beta_i G_i \le \prod_{j=1}^n A_j^{\alpha_j}.$$

$$(T_{13})$$: Với mọi số nguyên dương $$m, n$$ và $$a_{i,j}\ (1 \le i \le m, 1 \le j \le n)$$, $$\alpha_k\ (1 \le k \le n)$$ là các số thực dương thỏa mãn $$\sum_{i=1}^n \alpha_i = 1$$, ta có

$$\sum_{i=1}^m a_{i,1}^{\alpha_1} a_{i,2}^{\alpha_2} \cdots a_{i,n}^{\alpha_n} \le \prod_{j=1}^n (a_{1,j} + a_{2,j} + \dots + a_{m,j})^{\alpha_j}.$$

$$(T_{14})$$: Với mọi số nguyên $$m, n \ge 2$$ và các số thực dương $$a_{i,j}\ (1 \le i \le m, 1 \le j \le n)$$, đặt

$$A_j = \frac{1}{m}\sum_{i=1}^m a_{i,j}, \quad G_i = \left(\prod_{j=1}^n a_{i,j}\right)^{\frac{1}{n}} \quad (1 \le j \le n,\ 1 \le i \le m).$$

Khi đó,

$$\sqrt[n]{A_1 A_2 \cdots A_n} \ge \frac{G_1 + G_2 + \dots + G_m}{m}.$$

$$(T_{15})$$: *(Bất đẳng thức trung bình cộng và trung bình nhân.)* Với mọi số nguyên dương $$n$$ và các số thực dương $$a_i\ (1 \le i \le n)$$, ta có:

$$A_n = \frac{a_1 + a_2 + \dots + a_n}{n} \ge \sqrt[n]{a_1 a_2 \cdots a_n} = G_n.$$

$$(T_{16})$$: Với mọi số thực dương $$a, b$$ và số hữu tỷ $$r \in (0; 1)$$, ta có:

$$a^r b^{1 - r} \le ra + (1 - r)b.$$

$$(T_{17})$$: Với mọi số thực $$x \ge 0$$ và số nguyên dương $$n$$,

$$x - 1 \ge n\left(x^{\frac{1}{n}} - 1\right).$$

**Chứng minh.** Sơ đồ chứng minh:

![Sơ đồ chứng minh các bất đẳng thức tương đương](/public/pi/tap6-so11/figures/fig31-bernoulli-so-do.svg)

*(Các mệnh đề $$T_i$$ được tô màu xanh là các bất đẳng thức cổ điển, thường được sử dụng.)*

Bạn đọc có thể thử sức mình bằng cách tự chứng minh các mũi tên $$(T_i) \Rightarrow (T_j)$$ trong sơ đồ trên hoặc tham khảo bài viết [2]. (Bạn đọc sẽ tìm thấy trong tài liệu đã dẫn một mạch dài hơn của các bất đẳng thức tương đương với bất đẳng thức Bernoulli.) Dưới đây, để minh họa, người viết chỉ điểm qua chứng minh mũi tên $$(T_{17}) \Rightarrow (T_1)$$. Xét số nguyên dương $$n$$ và số thực $$x > 0$$. Ta có:

$$\begin{aligned}
\frac{x^{n+1} - 1}{n + 1} - \frac{x^n - 1}{n}
&= \frac{x - 1}{n(n + 1)}\left(nx^n - x^{n-1} - x^{n-2} - \dots - 1\right) \\
&= \frac{(x - 1)^2}{n(n + 1)}\left[x^{n-1} + (x^{n-1} + x^{n-2}) + \dots + (x^{n-1} + x^{n-2} + \dots + 1)\right].
\end{aligned}$$

Hệ thức trên đây, kết hợp với lập luận bằng quy nạp, dẫn đến

$$\frac{x^m - 1}{m} \ge \frac{x^n - 1}{n},$$

với mọi số nguyên dương $$m \ge n$$. Thay $$x^n$$ bằng $$x$$ và $$r = \frac{m}{n}$$ vào bất đẳng thức vừa thu được, ta có

$$x^r - 1 \ge r(x - 1).$$

Bất đẳng thức này đúng với mọi số hữu tỷ $$r \ge 1$$ và số thực $$x > 0$$. Lại vì tập các số hữu tỷ lớn hơn hoặc bằng $$1$$ trù mật trong tập các số thực lớn hơn hoặc bằng $$1$$ nên ta có thể kết luận rằng

$$x^\alpha - 1 \ge \alpha(x - 1)$$

với mọi số thực $$\alpha \ge 1, x > 0$$. Thay $$x$$ bởi $$x + 1$$ ta có bất đẳng thức $$(T_1)$$.

## 2. Nét đẹp qua phép chứng minh

Một lời giải hay, đáng học hỏi chưa hẳn là một lời giải ngắn gọn. Bởi vì điểm hay có thể đến từ ý tưởng hoặc từ kỹ thuật xử lý bài toán (kéo theo là lời giải có thể tương đối dài hoặc không đơn giản). Trong mục này, mời bạn đọc đến với những lời giải như vậy.

**Ví dụ 1.** Ta nhắc lại hai bất đẳng thức sau:

- **(AM – GM)** Với mọi số thực dương $$a_1, a_2, \ldots, a_n$$, ta có

  $$\frac{a_1 + a_2 + \dots + a_n}{n} \ge \sqrt[n]{a_1 a_2 \cdots a_n}.$$

- **(Bất đẳng thức Bernoulli cơ bản)** Với mọi số tự nhiên $$n$$ và số thực dương $$x$$, ta có

  $$x^n \ge 1 + n(x - 1).$$

a) *Sử dụng bất đẳng thức AM – GM, hãy chứng minh bất đẳng thức Bernoulli cơ bản.*

b) *Sử dụng bất đẳng thức Bernoulli cơ bản, hãy chứng minh bất đẳng thức AM – GM.*

**Lời giải.** a) Với $$n = 0, 1$$ thì bất đẳng thức Bernoulli cơ bản là hiển nhiên vì nó trở thành đẳng thức. Giả sử $$n \ge 2$$. Ta xét hai trường hợp

- Với $$0 < x \le 1 - \frac{1}{n}$$ thì bất đẳng thức là hiển nhiên do vế trái dương trong khi vế phải không dương.
- Với $$x > 1 - \frac{1}{n}$$, áp dụng bất đẳng thức AM – GM, ta có

  $$x^n = \left\{\frac{[1 + n(x - 1)] + \overbrace{1 + \dots + 1}^{n - 1}}{n}\right\}^n \ge [1 + n(x - 1)] \cdot 1 \cdot \dots \cdot 1 = 1 + n(x - 1).$$

Ta chứng minh xong bất đẳng thức Bernoulli cơ bản.

b) Đặt

$$A_n = \frac{a_1 + a_2 + \dots + a_n}{n},$$

trong đó $$a_1, a_2, \ldots$$ là các số thực dương. Trước hết, với $$n = 1$$ thì bất đẳng thức cần chứng minh là tầm thường. Xét trường hợp $$n \ge 2$$. Áp dụng bất đẳng thức Bernoulli, ta có

$$\left(\frac{A_n}{A_{n-1}}\right)^n \ge 1 + n\left(\frac{A_n}{A_{n-1}} - 1\right) = \frac{A_{n-1} + nA_n - nA_{n-1}}{A_{n-1}} = \frac{nA_n - (n - 1)A_{n-1}}{A_{n-1}} = \frac{a_n}{A_{n-1}}.$$

Hay nói cách khác,

$$A_n^n \ge a_n \cdot A_{n-1}^{n-1}.$$

Áp dụng liên tục các bất đẳng thức như vậy, ta thu được

$$A_n^n \ge a_n \cdot A_{n-1}^{n-1} \ge a_n \cdot a_{n-1} \cdot A_{n-2}^{n-2} \ge \dots \ge a_n \cdot a_{n-1} \cdots a_3 \cdot A_2^2 \ge a_n \cdot a_{n-1} \cdots a_3 \cdot a_2 \cdot a_1.$$

Thế nhưng bất đẳng thức $$A_n^n \ge a_1 a_2 \cdots a_n$$ tương đương với $$\frac{a_1 + a_2 + \dots + a_n}{n} \ge \sqrt[n]{a_1 a_2 \cdots a_n}$$ nên bất đẳng thức AM – GM được chứng minh.

**Ví dụ 2.** Cho số thực $$x > -1$$ và số nguyên $$k$$. Chứng minh rằng $$(1 + x)^k \ge 1 + kx$$.

*(Lưu ý: trong ví dụ trên, số nguyên $$k$$ có thể là số âm!)*

**Lời giải.** Với mỗi $$x > -1$$ cố định, ta xét hàm $$g$$ sau đây:

$$g: \mathbb{Z} \to \mathbb{R}, \quad k \mapsto (1 + x)^{-k}(1 + kx).$$

Có thể thấy rằng $$g(0) = g(1) = 1$$. Ta sẽ chứng minh $$1$$ cũng chính là giá trị lớn nhất của $$g$$, từ đó ta thu được kết luận của bài toán. Ta có

$$\begin{aligned}
g(k) - g(k - 1)
&= \frac{1 + kx}{(1 + x)^k} - \frac{1 + (k - 1)x}{(1 + x)^{k-1}} \\
&= \frac{1 + kx - [1 + (k - 1)x](1 + x)}{(1 + x)^k} \\
&= \frac{-(k - 1)x^2}{(1 + x)^k}.
\end{aligned}$$

Vì thế $$g(k) - g(k - 1) \ge 0$$ nếu $$k \le 0$$ và $$g(k) - g(k - 1) \le 0$$ nếu $$k \ge 2$$. Ta suy ra giá trị lớn nhất của $$g$$ là $$1$$ và do đó chứng minh hoàn tất.

**Ví dụ 3.** *(Bất đẳng thức Bernoulli cho số mũ nằm trong khoảng $$(0; 1)$$).* Cho các số thực $$x > -1$$ và $$0 < \alpha < 1$$. Chứng minh rằng $$(1 + x)^\alpha \le 1 + \alpha x$$.

**Lời giải.** Ta xét tập hợp $$T$$ sau đây:

$$T = \{\alpha \in (0; 1) : \forall y > -1 \text{ thì } (1 + y)^\alpha \le 1 + \alpha y\}.$$

Trước tiên, ta sẽ chứng minh $$T$$ có ba tính chất sau:

1. $$\frac{1}{2} \in T$$.
2. Nếu $$\alpha \in T$$ thì $$1 - \alpha \in T$$.
3. Nếu $$\alpha, \beta \in T$$ thì $$\alpha\beta \in T$$. Hơn nữa, nếu $$\alpha + \beta < 1$$ thì $$\frac{\alpha + \beta}{2} \in T$$.

Thật vậy,

(1) Trước hết ta thấy rằng $$\left(1 + \frac{y}{2}\right)^2 = 1 + y + \frac{y^2}{4} \ge 1 + y$$ cho nên $$1 + \frac{y}{2} \ge (1 + y)^{\frac{1}{2}}$$. Hay nói cách khác $$\frac{1}{2} \in T$$.

(2) Giả sử $$\alpha \in T$$. Với mọi $$y > -1$$ ta có

$$\frac{1}{1 + y} = 1 + \frac{-y}{1 + y} > -1.$$

Từ đó ta được

$$(1 + y)^{1 - \alpha} = (1 + y)\left(\frac{1}{1 + y}\right)^\alpha \le (1 + y)\left(1 - \frac{\alpha y}{1 + y}\right) = 1 + (1 - \alpha)y.$$

Như vậy $$1 - \alpha \in T$$.

(3) Giả sử $$\alpha, \beta \in T$$ với $$0 < \alpha, \beta < 1$$. Khi đó:

$$(1 + y)^{\alpha\beta} = \left[(1 + y)^\alpha\right]^\beta \le (1 + \alpha y)^\beta \le 1 + \alpha\beta y.$$

Tức là $$\alpha\beta \in T$$. Hơn nữa,

$$\begin{aligned}
(1 + y)^{\alpha + \beta}
&= (1 + y)^\alpha (1 + y)^\beta \le (1 + \alpha y)(1 + \beta y) \\
&= 1 + (\alpha + \beta)y + (\alpha\beta)y^2 \\
&\le 1 + (\alpha + \beta)y + \left[\frac{\alpha + \beta}{2} y\right]^2 \\
&= \left(1 + \frac{\alpha + \beta}{2} y\right)^2.
\end{aligned}$$

Tức là

$$(1 + y)^{\frac{\alpha + \beta}{2}} \le 1 + \frac{\alpha + \beta}{2} y.$$

Như vậy ta được $$\frac{\alpha + \beta}{2} \in T$$.

Tiếp theo, bằng phương pháp quy nạp theo $$m$$, và sử dụng các tính chất (1) và (3), chứng minh được rằng:

$$A = \left\{\frac{m}{2^n} \;\middle|\; m, n \in \mathbb{N}, m < 2^n\right\} \subset T.$$

Cuối cùng, vì $$A$$ trù mật trong $$(0; 1)$$ nên $$T$$ cũng trù mật trong $$(0; 1)$$. Từ đây, bằng cách lập luận dựa vào tính chất liên tục, ta thu được $$T = (0, 1)$$. (Cụ thể, với một dãy số $$\alpha_k \in T$$ mà $$\lim \alpha_k = \alpha$$ thì $$\alpha \in T$$.) Suy ra với mọi số thực $$0 < \alpha < 1$$ và mọi số thực $$x > -1$$ thì

$$(1 + x)^\alpha \le 1 + \alpha x.$$

Chứng minh hoàn tất.

## 3. Bất đẳng thức Bernoulli qua một số bài toán Olympic

Bất đẳng thức Bernoulli khi áp dụng cũng đòi hỏi một số kỹ thuật nhất định. Mời bạn đọc khám phá chúng qua các bài toán sau.

**Bài tập 1** *(Olympic New Zealand năm 2019).* Cho $$a, b, c$$ là các số thực dương có tổng bằng $$3$$. Chứng minh rằng:

$$a^a + b^b + c^c \ge 3.$$

**Bài tập 2** *(Olympic Nhật Bản năm 2005).* Cho $$a, b, c$$ là các số thực dương có tổng bằng $$1$$. Chứng minh rằng:

$$a\sqrt[3]{1 + b - c} + b\sqrt[3]{1 + c - a} + c\sqrt[3]{1 + a - b} \le 1.$$

**Bài tập 3** *(Dự tuyển kỳ thi IMO năm 2004).* Cho $$a, b, c$$ là các số thực dương thỏa mãn $$ab + bc + ca = 1$$. Chứng minh rằng:

$$\sqrt[3]{\frac{1}{a} + 6b} + \sqrt[3]{\frac{1}{b} + 6c} + \sqrt[3]{\frac{1}{c} + 6a} \le \frac{1}{abc}.$$

**Bài tập 4** *(Olympic Bắc Trung Quốc năm 2009).* Cho $$x, y, z$$ là các số thực dương thỏa mãn $$x^2 + y^2 + z^2 = 3$$. Chứng minh rằng:

$$\frac{x^{2009} - 2008(x - 1)}{y + z} + \frac{y^{2009} - 2008(y - 1)}{x + z} + \frac{z^{2009} - 2008(z - 1)}{x + y} \ge \frac{1}{2}(x + y + z).$$

**Bài tập 5** *(Kỳ thi tuyển chọn đội tuyển Đài Loan năm 2016).* Cho $$a, b, c$$ là các số thực không âm thỏa mãn: $$(a + b)(b + c)(c + a) \ne 0$$. Tìm giá trị nhỏ nhất của biểu thức:

$$P = (a + b + c)^{2016}\left(\frac{1}{a^{2016} + b^{2016}} + \frac{1}{b^{2016} + c^{2016}} + \frac{1}{c^{2016} + a^{2016}}\right).$$

**Bài tập 6** *(Dự tuyển kỳ thi IMO năm 2001).* Cho $$\{a_n\}$$ là một dãy các số thực dương. Chứng minh rằng có vô số $$n$$ sao cho:

$$1 + a_n > a_{n-1}\sqrt[n]{2}.$$

**Bài tập 7** *(Dự tuyển kỳ thi IMO năm 2017).* Cho $$a_1, a_2, \ldots, a_n, k, M$$ là các số nguyên dương sao cho:

$$\frac{1}{a_1} + \frac{1}{a_2} + \dots + \frac{1}{a_n} = k \quad \text{và} \quad a_1 a_2 \cdots a_n = M.$$

Chứng minh rằng nếu $$M > 1$$ thì $$M(x + 1)^k < (x + a_1)(x + a_2)\cdots(x + a_n)$$ với mọi $$x > 0$$.

## Lời kết

Việc nhìn lại các bất đẳng thức và tìm ra sợi dây liên kết giữa chúng cũng là một cách học bất đẳng thức thú vị. Chắc hẳn những sợi dây như vậy sẽ còn rất nhiều, chúng đang chờ bạn đọc khám phá. Cuối cùng, người viết gửi lời cảm ơn đến tác giả Trần Nam Dũng đã có bài viết gợi mở cho bài viết này, và đến người phản biện vì những góp ý bổ ích cho bài viết.

## Tài liệu tham khảo

[1] Trần Nam Dũng, *Bất đẳng thức Bernoulli*. Tạp chí Pi, số 10 năm 2021.

[2] Yuan–Chuan Li, Cheh–Chih Yeh. *Some Equivalent Forms of Bernoulli’s Inequality: A Survey*. Applied Mathematics, 2013.

[3] Maligranda, L. *The AM–GM Inequality is Equivalent to the Bernoulli Inequality*. Math Intelligencer 34, 1–2 (2012).
