---
layout: pi_article
issue_slug: "tap4-so01-02"
volume: 4
issue: "1-2"
year: 2020
slug: "da-thuc-thuan-nhat-va-mot-bai-toan-trong-ky-thi-hsg-quoc-gia-2019"
section: "Học cùng Pi"
title: "Đa thức thuần nhất và một bài toán trong kỳ thi học sinh giỏi quốc gia năm 2019"
author: "Nguyễn Xuân Thọ"
pages: "36–41"
lang: vi
permalink: /pi/tap4-so01-02/da-thuc-thuan-nhat-va-mot-bai-toan-trong-ky-thi-hsg-quoc-gia-2019/
---

*Bài viết này trình bày lời giải Bài 5 trong Kỳ thi chọn học sinh giỏi quốc gia THPT môn Toán năm 2019 và một hướng phát triển của nó (Định lý 3) cho đa thức nhiều biến.*

## Một bài thi học sinh giỏi quốc gia năm 2019

Trong Kỳ thi chọn học sinh giỏi quốc gia THPT môn Toán năm 2019, có một bài toán khá thú vị về đa thức.

**Bài toán 1 (Bài 5, VMO 2019).** Xét đa thức $$f(x) = x^2 - \alpha x + 1$$ ($$\alpha \in \mathbb{R}$$).

a) Khi $$\alpha = \frac{\sqrt{15}}{2}$$, hãy viết $$f(x)$$ thành thương của hai đa thức có hệ số không âm.

b) Tìm tất cả các giá trị của $$\alpha$$ để $$f(x)$$ viết được thành thương của hai đa thức với các hệ số không âm.

Thí sinh có thể giải Bài toán 1 không mấy khó khăn nếu biết kết quả sau.

**Định lý 1 (Dự tuyển IMO 1997).** *Cho $$P(x)$$ là một đa thức với hệ số thực thỏa mãn $$P(x) > 0$$, với mọi $$x \ge 0$$. Khi đó với mọi số nguyên dương $$k$$ đủ lớn, các hệ số của đa thức $$(x + 1)^k P(x)$$ là không âm.*

Thật vậy, Định lý 1 giúp ta giải Bài toán 1 như sau:

Nếu $$f(x)$$ có thể viết được thành thương của hai đa thức có hệ số không âm thì $$f(1) > 0$$. Do đó $$\alpha < 2$$.

Với $$\alpha < 2$$ thì

$$f(x) = (x - 1)^2 + (2 - \alpha)x > 0, \quad \forall x \ge 0.$$

Ta chứng minh Định lý 1 cho trường hợp $$P(x) = x^2 - \alpha x + 1$$ với $$\alpha < 2$$ như sau (chứng minh trong trường hợp tổng quát tương tự, hoặc xem chứng minh Định lý 3):

Ta chỉ cần xét $$\alpha \in (0, 2)$$. Khi đó

$$(x^2 - \alpha x + 1)(x + 1)^k = (x^2 - \alpha x + 1)\left(\sum_{j=0}^k \binom{k}{j} x^j\right) = \sum_{j=0}^{k+2} a_j x^j,$$

trong đó

$$a_j = \binom{k}{j-2} - \alpha\binom{k}{j-1} + \binom{k}{j},$$

với mọi $$j = 0, \dots, k+2$$. Chú ý rằng, theo quy ước, $$\binom{k}{j} = 0$$ nếu $$j < 0$$ hoặc $$j > k$$.

Với mọi $$2 \le j \le k$$, ta có

$$\begin{aligned}
a_j &= \frac{k!}{(j-2)!(k-j+2)!} - \alpha \frac{k!}{(j-1)!(k-j+1)!} + \frac{k!}{j!(k-j)!} \\
&= \frac{k!}{j!(k-j+2)!}\bigl(j(j-1) - \alpha j(k-j+2) + (k-j+1)(k-j+2)\bigr).
\end{aligned}$$

Suy ra với mọi $$2 \le j \le k$$,

$$\frac{j!(k+2-j)! a_j}{k!} = (2 + \alpha)j^2 - (2 + \alpha)(k + 2)j + (k + 1)(k + 2). \quad (1)$$

Ta có thể kiểm tra rằng $$(1)$$ cũng đúng với $$j = 0, 1, k+1$$ hoặc $$k+2$$.

Đa thức $$(2 + \alpha)x^2 - (2 + \alpha)(k + 2)x + (k + 1)(k + 2)$$ có biệt thức

$$\Delta = (k + 2)(\alpha + 2)\bigl[2\alpha - k(2 - \alpha)\bigr].$$

Ta muốn biệt thức này âm. Vì $$0 < \alpha < 2$$, nên điều này xảy ra khi $$k > \frac{2\alpha}{2 - \alpha}$$. Vậy với mọi $$k > \frac{2\alpha}{2 - \alpha}$$, các hệ số của đa thức $$(x + 1)^k P(x)$$ là không âm.

**Chú ý 1.** Với $$\alpha = \frac{\sqrt{15}}{2}$$ thì $$k = 61$$ là số nguyên dương nhỏ nhất thỏa mãn $$k > \frac{2\alpha}{2 - \alpha}$$. Khi đó $$f(x)$$ là thương của hai đa thức có hệ số không âm là $$(x + 1)^{61}\left(x^2 - \frac{\sqrt{15}}{2}x + 1\right)$$ và $$(x + 1)^{61}$$.

## Đa thức thuần nhất và một mở rộng của Định lý 1

Một câu hỏi tự nhiên là có thể mở rộng Định lý 1 cho trường hợp nhiều biến số hay không. Câu trả lời là có, nhưng trước hết ta hãy nói về khái niệm đa thức thuần nhất.

**Định nghĩa 1.** *Một đa thức $$n$$ biến $$P(x_1, x_2, \dots, x_n)$$, khác đa thức $$0$$, với hệ số thực được gọi là thuần nhất bậc $$d > 0$$ nếu*

$$P(\lambda x_1, \lambda x_2, \dots, \lambda x_n) = \lambda^d P(x_1, x_2, \dots, x_n), \quad \forall \lambda \in \mathbb{R}.$$

Bạn đọc có thể chứng minh rằng một đa thức thuần nhất bậc $$d$$ là tổng của các đơn thức bậc $$d$$. Nói cách khác, $$P$$ là tổng của các hạng tử dạng $$\alpha x_1^{a_1} \cdots x_n^{a_n}$$, trong đó $$\alpha \in \mathbb{R}^*$$ và $$a_1, a_2, \dots, a_n$$ là các số nguyên không âm có tổng bằng $$d$$.

**Ví dụ 1.** $$x^3 + 3x^2 y + y^3$$ là một đa thức thuần nhất hai biến bậc ba nhưng $$x^3 + 3xy + y^3$$ không phải là một đa thức thuần nhất.

Mỗi đa thức một biến $$f(x) = a_0 + a_1 x + \dots + a_d x^d$$ (khác $$0$$) cho ta một đa thức thuần nhất hai biến $$F(x, y) = a_0 y^d + a_1 x y^{d-1} + \dots + a_d x^d$$. Ngược lại, với mỗi đa thức thuần nhất hai biến $$F(x, y)$$ cho ta một đa thức một biến $$f(x) = F(x, 1)$$. Nói cách khác, $$F(x, y) = y^d f(x/y)$$, trong đó $$d$$ là bậc của đa thức thuần nhất $$F$$.

**Ví dụ 2.** $$F(x, y) = x^3 + 3x^2 y + y^3$$ cho ta $$f(x) = x^3 + 3x^2 + 1$$ và ngược lại.

Bây giờ ta có thể phát biểu lại Bài toán 1 và Định lý 1 dưới dạng đa thức thuần nhất như sau:

**Bài toán 2.** Xét đa thức $$F(x, y) = x^2 - \alpha xy + y^2$$ với $$\alpha \in \mathbb{R}$$.

a) Khi $$\alpha = \frac{\sqrt{15}}{2}$$, hãy viết $$F$$ thành thương của hai đa thức với hệ số không âm.

b) Tìm tất cả các giá trị của $$\alpha$$ để $$F(x, y)$$ có thể viết thành thương của hai đa thức với hệ số không âm.

**Định lý 2.** *Cho $$F(x, y)$$ là đa thức thuần nhất hai biến với hệ số thực thỏa mãn*

$$F(x, y) > 0, \quad \forall x, y \ge 0 : x + y > 0.$$

*Khi đó với mọi số nguyên dương $$k$$ đủ lớn, các hệ số của đa thức $$(x + y)^k F(x, y)$$ là không âm.*

Ta có một mở rộng của Định lý 2 cho $$n$$ biến số. Đây là một kết quả trong tập sách về bài tập giải tích của Polya và Szegő [2]. Lời giải trong sách dựa trên những kiến thức cao cấp về giải tích và khá phức tạp. Ở đây, tác giả xin giới thiệu một lời giải sơ cấp (mặc dù vẫn phải chứng minh lại một kết quả trong giải tích nhưng hoàn toàn dùng kiến thức toán học phổ thông).

**Định lý 3 (Polya and Szegő [2]).** *Cho $$F(x_1, x_2, \dots, x_n)$$ là một đa thức thuần nhất $$n$$ biến với hệ số thực. Giả sử rằng*

$$F(x_1, x_2, \dots, x_n) > 0,$$

*với mọi*

$$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n > 0.$$

*Khi đó với mọi số nguyên dương $$k$$ đủ lớn, các hệ số của đa thức*

$$(x_1 + \dots + x_n)^k F(x_1, \dots, x_n)$$

*là không âm.*

Ta sẽ chứng minh Định lý 3 thông qua một số bổ đề sau:

**Bổ đề 1.** *Xét một dãy vô hạn $$\{X_k\}_{k \ge 1}$$, trong đó mỗi $$X_k$$ là một bộ $$n$$ số thực: $$X_k = (x_{k,1}, x_{k,2}, \dots, x_{k,n}), x_{k,i} \in [0, 1], \forall i = 1, 2, \dots, n$$. Khi đó sẽ tồn tại một dãy con $$\{k_m\}_{m \ge 1}$$ của dãy các số nguyên dương $$\{k\}_{k \ge 1}$$ và một bộ $$n$$ số thực $$\alpha = (\alpha_1, \alpha_2, \dots, \alpha_n)$$ sao cho $$\alpha_i \in [0, 1], \forall i = 1, 2, \dots, n$$ và $$\lim_{m \to \infty} x_{k_m, i} = \alpha_i, \forall i = 1, 2, \dots, n$$.*

*Chứng minh.* Ta sẽ xây dựng một dãy các tập hợp $$\{A_m\}_{m \ge 1}$$:

$$A_m = [a_{m,1}, b_{m,1}] \times [a_{m,2}, b_{m,2}] \times \dots \times [a_{m,n}, b_{m,n}]$$

thỏa mãn những tính chất sau:

- Mỗi tập $$A_m$$ chứa vô hạn các phần tử của dãy $$\{X_k\}_{k \ge 1}$$, nói cách khác, với mọi $$i = 1, 2, \dots, n$$, đoạn $$[a_{m,i}, b_{m,i}]$$ chứa vô hạn các số hạng của dãy $$\{x_{k,i}\}_{k \ge 1}$$.
- $$A_{m+1} \subset A_m$$, nói cách khác, với mọi $$i = 1, 2, \dots, n$$, $$[a_{m+1,i}, b_{m+1,i}] \subset [a_{m,i}, b_{m,i}]$$, và ta yêu cầu thêm điều kiện

$$b_{m+1,i} - a_{m+1,i} = \frac{1}{2}(b_{m,i} - a_{m,i}).$$

Giả sử ta có một dãy $$\{A_m\}_{m \ge 1}$$ với các tính chất như trên. Với mọi $$i = 1, 2, \dots, n$$, dãy $$\{a_{m,i}\}_{m \ge 1}$$ tăng, dãy $$\{b_{m,i}\}_{m \ge 1}$$ giảm. Hơn nữa $$0 \le a_{m,i} \le b_{m,i} \le 1$$ và $$b_{m+1,i} - a_{m+1,i} = \frac{1}{2}(b_{m,i} - a_{m,i})$$, với mọi $$m > 0$$. Do đó với mọi $$i = 1, 2, \dots, n$$, tồn tại duy nhất $$\alpha_i \in [0, 1]$$ sao cho

$$\lim_{m \to \infty} a_{m,i} = \lim_{m \to \infty} b_{m,i} = \alpha_i. \quad (2)$$

Đặt $$\alpha = (\alpha_1, \alpha_2, \dots, \alpha_n)$$.

Với mọi $$m > 0$$, tập $$A_m$$ chứa vô hạn các phần tử của dãy $$\{X_k\}_{k \ge 1}$$ và $$A_{m+1} \subset A_m$$, suy ra tồn tại một dãy con $$\{k_m\}_{m \ge 1}$$ của dãy $$\{k\}_{k \ge 1}$$ sao cho

$$X_{k_m} \in A_m, \quad \forall m > 0.$$

Khi đó

$$a_{m,i} \le x_{k_m, i} \le b_{m,i}, \quad \forall i = 1, 2, \dots, n, \; \forall m > 0. \quad (3)$$

Từ $$(2)$$ và $$(3)$$, ta có

$$\lim_{m \to \infty} x_{k_m, i} = \alpha_i, \quad \forall i = 1, 2, \dots, n.$$

Bây giờ ta sẽ xây dựng dãy $$\{A_m\}_{m \ge 1}$$. Đặt

$$A_1 = [0, 1]^n.$$

Giả sử ta đã xây dựng được $$A_m = [a_{m,1}, b_{m,1}] \times \dots \times [a_{m,n}, b_{m,n}]$$. Đặt $$c_i = \frac{a_{m,i} + b_{m,i}}{2}$$, $$\forall i = 1, 2, \dots, n$$. Ta xét $$2^n$$ tập con của $$A_m$$ có dạng

$$S_1 \times S_2 \times \dots \times S_n$$

trong đó $$S_i = [a_{m,i}, c_i]$$ hoặc $$S_i = [c_i, b_{m,i}]$$, với mọi $$i = 1, 2, \dots, n$$. Vì $$A_m$$ là hợp của $$2^n$$ tập này và $$A_m$$ chứa vô hạn các phần tử của dãy $$\{X_k\}_{k \ge 1}$$, một trong số $$2^n$$ tập này phải chứa vô hạn các phần tử của dãy $$\{X_k\}_{k \ge 1}$$. Ta chọn $$A_{m+1}$$ là một tập như vậy. Từ cách xây dựng dãy $$\{A_m\}_{m \ge 1}$$, ta thấy dãy này thỏa mãn những tính chất đã nêu ở trên.

**Bổ đề 2.** *Cho $$F(x_1, x_2, \dots, x_n)$$ là một đa thức thuần nhất $$n$$ biến với hệ số thực thỏa mãn*

$$F(x_1, x_2, \dots, x_n) > 0,$$

*với mọi*

$$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n > 0.$$

*Khi đó tồn tại số thực $$c > 0$$ thỏa mãn*

$$F(x_1, x_2, \dots, x_n) \ge c,$$

*với mọi*

$$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n = 1.$$

*Chứng minh.* Ta chứng minh bằng phản chứng. Giả sử không tồn tại $$c > 0$$ có tính chất như trên. Khi đó với mọi số nguyên dương $$k$$, tồn tại một bộ $$n$$ số thực không âm $$(x_{k,1}, x_{k,2}, \dots, x_{k,n})$$ thỏa mãn

$$x_{k,1} + x_{k,2} + \dots + x_{k,n} = 1,$$

và

$$F(x_{k,1}, x_{k,2}, \dots, x_{k,n}) \le \frac{1}{k}.$$

Xét dãy số $$\{X_k\}_{k \ge 1}$$:

$$X_k = (x_{k,1}, x_{k,2}, \dots, x_{k,n}).$$

Theo Bổ đề 1, tồn tại một dãy con $$\{k_m\}_{m \ge 1}$$ của dãy $$\{k\}_{k \ge 1}$$ và một bộ $$n$$ số thực $$\alpha = (\alpha_1, \alpha_2, \dots, \alpha_n) \in [0, 1]^n$$ thỏa mãn

$$\lim_{m \to \infty} x_{k_m, i} = \alpha_i, \quad \forall i = 1, 2, \dots, n.$$

Vì

$$F(x_{k,1}, x_{k,2}, \dots, x_{k,n}) \le \frac{1}{k}, \quad \forall k > 0,$$

ta có

$$F(x_{k_m, 1}, x_{k_m, 2}, \dots, x_{k_m, n}) \le \frac{1}{k_m}, \quad \forall m > 0. \quad (4)$$

Chú ý rằng do $$F$$ là một đa thức $$n$$ biến, nên khi lấy giới hạn $$m \to \infty$$ trong $$(4)$$ ta có

$$F(\alpha_1, \alpha_2, \dots, \alpha_n) \le 0.$$

Nhưng điều này không thể xảy ra vì

$$\alpha_1 + \dots + \alpha_n = \lim_{m \to \infty} (x_{k_m, 1} + x_{k_m, 2} + \dots + x_{k_m, n}) = 1,$$

và $$\alpha_1, \alpha_2, \dots, \alpha_n \ge 0$$.

Do đó tồn tại một $$c > 0$$ sao cho

$$F(x_1, x_2, \dots, x_n) \ge c,$$

với mọi $$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n = 1$$.

**Bổ đề 3.** *Cho $$F(x_1, x_2, \dots, x_n)$$ là một đa thức thuần nhất $$n$$ biến bậc $$d > 0$$ với hệ số thực thỏa mãn*

$$F(x_1, x_2, \dots, x_n) > 0,$$

*với mọi*

$$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n > 0.$$

*Khi đó với mọi $$A > 0$$, tồn tại $$M > 0$$ sao cho*

$$F(x_1, x_2, \dots, x_n) - A(x_1 + \dots + x_n)^{d-1} > 0,$$

*với mọi*

$$x_1, x_2, \dots, x_n \ge 0 : x_1 + x_2 + \dots + x_n > M.$$

*Chứng minh.* Gọi $$c$$ là hằng số dương như trong Bổ đề 2. Khi đó với mọi $$\alpha_1, \alpha_2, \dots, \alpha_n \ge 0$$ thỏa mãn $$\alpha_1 + \alpha_2 + \dots + \alpha_n = 1$$, ta có

$$F(\alpha_1, \alpha_2, \dots, \alpha_n) \ge c.$$

Do đó với mọi $$x_1, x_2, \dots, x_n \ge 0$$ thỏa mãn $$x_1 + x_2 + \dots + x_n > \frac{A}{c}$$, ta có

$$\begin{aligned}
F(x_1, x_2, \dots, x_n) - A(x_1 + x_2 + \dots + x_n)^{d-1} &= (x_1 + x_2 + \dots + x_n)^d F(\alpha_1, \alpha_2, \dots, \alpha_n) - A(x_1 + x_2 + \dots + x_n)^{d-1} \\
&\ge c(x_1 + x_2 + \dots + x_n)^d - A(x_1 + x_2 + \dots + x_n)^{d-1} \\
&> 0,
\end{aligned}$$

ở đây $$\alpha_i = \frac{x_i}{x_1 + x_2 + \dots + x_n}$$, $$\forall i = 1, 2, \dots, n$$.

Bây giờ, ta sẽ chứng minh Định lý 3.

*Chứng minh.* Giả sử $$F$$ có bậc $$d > 0$$ và

$$F(x_1, x_2, \dots, x_n) = \sum_{\substack{\alpha_1, \alpha_2, \dots, \alpha_n \ge 0 : \\ \alpha_1 + \alpha_2 + \dots + \alpha_n = d}} C(\alpha_1, \alpha_2, \dots, \alpha_n) x_1^{\alpha_1} x_2^{\alpha_2} \cdots x_n^{\alpha_n},$$

trong đó $$C(\alpha_1, \alpha_2, \dots, \alpha_n)$$ là hệ số của $$x_1^{\alpha_1} \cdots x_n^{\alpha_n}$$. Với mỗi số nguyên dương $$k$$, đặt

$$P_k(x_1, x_2, \dots, x_n) = (x_1 + x_2 + \dots + x_n)^k F(x_1, x_2, \dots, x_n).$$

Ta sẽ chứng minh rằng với $$k$$ đủ lớn, đa thức $$P_k(x_1, x_2, \dots, x_n)$$ chỉ có hệ số không âm. $$P_k(x_1, \dots, x_n)$$ là một đa thức thuần nhất bậc $$d + k$$. Giả sử $$B(a_1, a_2, \dots, a_n) x_1^{a_1} x_2^{a_2} \cdots x_n^{a_n}$$ là một đơn thức trong biểu diễn của $$P_k$$ với $$B(a_1, a_2, \dots, a_n) \ne 0$$. Khi đó $$a_1 + a_2 + \dots + a_n = k + d$$, và

$$B(a_1, a_2, \dots, a_n) = \sum_{\substack{0 \le \alpha_j \le a_j, \, \forall j = 1, 2, \dots, n : \\ \alpha_1 + \dots + \alpha_n = d}} \frac{k!}{(a_1 - \alpha_1)! \cdots (a_n - \alpha_n)!} C(\alpha_1, \alpha_2, \dots, \alpha_n).$$

Suy ra

$$\frac{a_1! a_2! \cdots a_n!}{k!} B(a_1, a_2, \dots, a_n) = \sum_{\substack{0 \le \alpha_j \le a_j, \, \forall j = 1, 2, \dots, n : \\ \alpha_1 + \dots + \alpha_n = d}} \prod_{1 \le i \le n} \frac{a_i!}{(a_i - \alpha_i)!} C(\alpha_1, \alpha_2, \dots, \alpha_n). \quad (5)$$

Với mỗi bộ $$n$$ số nguyên không âm $$\alpha = (\alpha_1, \alpha_2, \dots, \alpha_n)$$ thỏa mãn $$\alpha_1 + \dots + \alpha_n = d$$, xét đa thức

$$P_\alpha(x_1, x_2, \dots, x_n) = \prod_{\substack{\alpha_i \ne 0, \\ 1 \le i \le n}} x_i (x_i - 1) \cdots (x_i - \alpha_i + 1) = x_1^{\alpha_1} x_2^{\alpha_2} \cdots x_n^{\alpha_n} + Q_\alpha(x_1, x_2, \dots, x_n), \quad (6)$$

với $$Q_\alpha(x_1, \dots, x_n)$$ là một đa thức hệ số nguyên với bậc nhỏ hơn $$d$$. Khi đó với $$\alpha = (\alpha_1, \alpha_2, \dots, \alpha_n)$$ thỏa mãn $$0 \le \alpha_i \le a_i, \forall i = 1, 2, \dots, n : \alpha_1 + \alpha_2 + \dots + \alpha_n = d$$, ta có

$$P_\alpha(a_1, a_2, \dots, a_n) = \prod_{1 \le i \le n} \frac{a_i!}{(a_i - \alpha_i)!}. \quad (7)$$

Nếu $$\alpha_i > a_i$$ với $$i \in \{1, 2, \dots, n\}$$ thì

$$0 \in \{a_i, a_i - 1, \dots, a_i - \alpha_i + 1\},$$

do đó

$$P_\alpha(a_1, a_2, \dots, a_n) = 0. \quad (8)$$

Từ $$(6)$$, $$(7)$$, và $$(8)$$, ta có thể viết $$(5)$$ như sau:

$$\begin{aligned}
\frac{a_1! \cdots a_n!}{k!} B(a_1, a_2, \dots, a_n) &= \sum_{\substack{\alpha_1, \alpha_2, \dots, \alpha_n \ge 0 : \\ \alpha_1 + \dots + \alpha_n = d}} P_\alpha(a_1, a_2, \dots, a_n) C(\alpha_1, \alpha_2, \dots, \alpha_n) \\
&= \sum_{\substack{\alpha_1, \alpha_2, \dots, \alpha_n \ge 0 : \\ \alpha_1 + \dots + \alpha_n = d}} \bigl(a_1^{\alpha_1} \cdots a_n^{\alpha_n} + Q_\alpha(a_1, a_2, \dots, a_n)\bigr) C(\alpha_1, \alpha_2, \dots, a_n) \\
&= F(a_1, a_2, \dots, a_n) + R(a_1, a_2, \dots, a_n),
\end{aligned}$$

trong đó

$$R(x_1, \dots, x_n) = \sum_{\substack{\alpha_1, \alpha_2, \dots, \alpha_n \ge 0 : \\ \alpha_1 + \alpha_2 + \dots + \alpha_n = d}} C(\alpha_1, \alpha_2, \dots, \alpha_n) Q_\alpha(x_1, x_2, \dots, x_n)$$

là một đa thức hệ số thực với bậc nhỏ hơn $$d$$.

Với một đa thức $$H(x_1, x_2, \dots, x_n)$$, đặt $$\lvert H\rvert(x_1, x_2, \dots, x_n)$$ là đa thức đạt được bằng cách thay các hệ số của $$H$$ bởi giá trị tuyệt đối của chúng. Ví dụ:

$$H(x_1, x_2, \dots, x_n) = x_1 - 2x_2^2 - \dots - n x_n^n$$

thì

$$\lvert H\rvert(x_1, \dots, x_n) = x_1 + 2x_2^2 + \dots + n x_n^n.$$

Bây giờ, với mọi $$x_1, x_2, \dots, x_n \ge 0$$, ta có

$$\lvert R(x_1, x_2, \dots, x_n)\rvert \le \lvert R\rvert(x_1, x_2, \dots, x_n) \le \lvert R\rvert(S, S, \dots, S),$$

trong đó $$S = x_1 + x_2 + \dots + x_n$$. Vì bậc của $$R$$ nhỏ hơn $$d$$, nên $$\lvert R\rvert(x, x, \dots, x)$$ là một đa thức một biến có bậc nhỏ hơn $$d$$. Do đó tồn tại $$A, B > 0$$ sao cho

$$\lvert R\rvert(S, S, \dots, S) \le A S^{d-1}, \quad \forall S > B.$$

Suy ra với mọi $$a_1, a_2, \dots, a_n \ge 0$$ thỏa mãn $$a_1 + a_2 + \dots + a_n > B$$, ta có

$$F(a_1, a_2, \dots, a_n) + R(a_1, a_2, \dots, a_n) \ge F(a_1, a_2, \dots, a_n) - A(a_1 + a_2 + \dots + a_n)^{d-1}.$$

Theo Bổ đề 3, tồn tại $$M > 0$$ sao cho

$$F(x_1, x_2, \dots, x_n) - A(x_1 + x_2 + \dots + x_n)^{d-1} > 0,$$

với mọi $$x_1, x_2, \dots, x_n \ge 0$$ thỏa mãn $$x_1 + x_2 + \dots + x_n > M$$. Do đó, với $$N = \max\{M, B\}$$ thì

$$F(a_1, a_2, \dots, a_n) + R(a_1, a_2, \dots, a_n) \ge F(a_1, a_2, \dots, a_n) - A(a_1 + a_2 + \dots + a_n)^{d-1} > 0,$$

với mọi $$a_1, a_2, \dots, a_n \ge 0$$ thỏa mãn $$a_1 + a_2 + \dots + a_n > N$$. Chú ý rằng

$$k = a_1 + a_2 + \dots + a_n - d,$$

do đó nếu $$k > N - d$$, thì các hệ số của đa thức

$$(x_1 + x_2 + \dots + x_n)^k F(x_1, x_2, \dots, x_n)$$

là không âm.

**Chú ý 2.** Nếu bạn đọc học về khái niệm tập compact, Bổ đề 1 chính là tính chất compact của một tích hữu hạn các đoạn đóng. Và Bổ đề 2 có thể được chứng minh đơn giản bằng cách sử dụng tính chất sau: Một hàm số nhận giá trị thực và liên tục trên một tập compact luôn đạt giá trị nhỏ nhất và giá trị lớn nhất.

## Tài liệu

[1] D. Djukić, D. Janković, I. Matić, N. Petrović, *The IMO Compendium: A Collection of Problems Suggested for The International Mathematical Olympiads: 1959–2009*, 2nd ed, Problem Books in Mathematics, Springer, 2011.

[2] G. Polya, G. Szegő, *Problems and Theorems in Analysis II: Theory of Functions. Zeros. Polynomials. Determinants. Number Theory. Geometry*, 1998 ed, Classics in Mathematics, Springer, 2004.
