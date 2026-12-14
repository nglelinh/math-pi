---
layout: pi_article
issue_slug: "tap1-so01"
volume: 1
issue: 1
year: 2017
slug: dinh-ly-khong-diem-to-hop
section: "Giải toán cùng bạn"
title: "Định lý không điểm tổ hợp và ứng dụng"
author: "Vũ Thế Khôi"
pages: "19–23"
lang: vi
permalink: /pi/tap1-so01/dinh-ly-khong-diem-to-hop/
---

## 1. Định lí không điểm tổ hợp

Phương pháp Đại số đã được sử dụng thành công trong việc nghiên cứu nhiều bài toán tổ hợp liên quan đến cấu trúc số học hoặc hình học. Định lý Không điểm Tổ hợp (KĐTH) là một ví dụ điển hình về ứng dụng của các đa thức nhiều biến trong tổ hợp.

Trong khuôn khổ bài viết này, chúng tôi trình bày về định lý KĐTH và một số ứng dụng trong việc chứng minh các bài tập sơ cấp cũng như các định lý quan trọng trong Tổ hợp. Bài viết không chứa kết quả nào mới mà chỉ tổng hợp và trình bày lại các kết quả trong các tài liệu tham khảo [1–5].

Chúng ta xét các đa thức với hệ số trong trường $$\mathbb{K} = \mathbb{R}$$ — các số thực hoặc $$\mathbb{K} = \mathbb{Z}_p = \{0, 1, \dots, p - 1\}$$ — hệ thặng dư modulo một số nguyên tố $$p > 2$$. Ký hiệu $$\mathbb{K}[x_1, \dots, x_n]$$ là tập các đa thức $$n$$ biến với hệ số trong $$\mathbb{K}$$. Với một đa thức $$f \in \mathbb{K}[x_1, \dots, x_n]$$ ta định nghĩa *bậc* của $$f$$ là bậc lớn nhất của một đơn thức trong $$f$$, trong đó bậc của một đơn thức $$x_1^{k_1} x_2^{k_2} \cdots x_n^{k_n}$$ bằng $$(k_1 + k_2 + \dots + k_n)$$.

Ký hiệu bậc của đa thức $$f$$ là $$\deg(f)$$. Ta cũng có thể xét bậc của đa thức theo từng biến, ký hiệu là $$\deg_{x_i}(f)$$. Chú ý rằng ta quy ước là bậc của đa thức $$0$$ bằng $$-\infty$$.

Giả sử $$I = \{f_1, f_2, \dots, f_k\}$$ là tập các đa thức. Ta gọi tập nghiệm của hệ phương trình $$\{f_1(x_1, \dots, x_n) = 0, \dots, f_k(x_1, \dots, x_n) = 0\}$$ là *tập không điểm* của $$I$$ và ký hiệu bởi $$Z(I)$$. Các định lý Không điểm nói chung chỉ ra mối liên hệ:

$$\text{Tính chất hình học của } Z(I) \longleftrightarrow \text{tính chất đại số của tập } I.$$

Với các ứng dụng trong tổ hợp, chúng ta xét mối liên hệ trong trường hợp đơn giản nhất.

$$\text{Lực lượng của } Z(I) \longleftrightarrow \text{bậc của các đa thức trong } I.$$

Trong trường hợp đa thức một biến chúng ta đã biết kết quả quen thuộc sau:

**Định lí 1.** *Một đa thức bậc $$n$$ trong $$\mathbb{K}[x]$$ có không quá $$n$$ nghiệm (tính cả bội) trong $$\mathbb{K}$$.*

*Chứng minh.* Ta quy nạp theo bậc $$n$$. Trường hợp $$n = 1$$ hiển nhiên đúng. Giả sử kết luận đúng với mọi đa thức bậc nhỏ hơn $$n$$. Với một đa thức $$f$$ có bậc $$n > 1$$, giả sử $$f$$ có nhiều hơn $$n$$ nghiệm. Chọn 1 nghiệm $$x = a$$, dùng thuật toán chia Euclid cho các đa thức ta có thể viết $$f(x) = (x - a)g(x)$$. Khi đó đa thức $$g(x)$$ có bậc $$(n - 1)$$ nhưng lại có nhiều hơn $$(n - 1)$$ nghiệm, trái với giả thiết quy nạp.

Ta cũng có thể phát biểu Định lý 1 theo một số dạng tương đương mà từ đó dễ mở rộng kết quả cho các đa thức nhiều biến.

**Định lý 1'.** *Giả sử $$S \subset \mathbb{K}$$ là một tập với $$\lvert S\rvert = t + 1$$ và $$f$$ là đa thức bậc $$n \le t$$ trong $$\mathbb{K}[x]$$ sao cho $$f(a) = 0$$ với mọi $$a \in S$$. Khi đó $$f \equiv 0$$.*

**Định lý 1''.** *Giả sử $$S \subset \mathbb{K}$$ là một tập với $$\lvert S\rvert = t + 1$$ và $$f$$ là đa thức bậc $$t$$ trong $$\mathbb{K}[x]$$. Khi đó luôn tồn tại $$a \in S$$, sao cho $$f(a) \neq 0$$.*

Định lý 1' có thể mở rộng một cách tự nhiên cho các đa thức nhiều biến như sau.

**Định lý 2.** *Cho $$f \in \mathbb{K}[x_1, x_2, \dots, x_n]$$ là một đa thức $$n$$ biến thỏa mãn $$\deg_{x_i}(f) \le d_i$$ với mọi $$i = 1, 2, \dots, n$$. Cho $$S_i \subset \mathbb{K}$$, $$i = 1, 2, \dots, n$$, là các tập với $$\lvert S_i\rvert = d_i + 1$$. Khi đó nếu $$f(a_1, \dots, a_n) = 0$$ với mọi $$(a_1, \dots, a_n) \in \prod_{i=1}^{n} S_i$$ thì $$f \equiv 0$$.*

*Chứng minh.* Quy nạp theo số biến $$n$$. Trường hợp $$n = 1$$ chính là Định lý 1'. Ta viết

$$f(x_1, \dots, x_n) = \sum_{j=0}^{d_n} f_j(x_1, \dots, x_{n-1}) x_n^j$$

trong đó mỗi $$f_j$$ là một đa thức theo $$x_1, \dots, x_{n-1}$$ và $$\deg_{x_i}(f_j) \le d_i$$ với $$i = 1, \dots, n - 1$$ và $$j = 0, 1, \dots, d_n$$.

Với mỗi $$(a_1, \dots, a_{n-1}) \in \prod_{i=1}^{n-1} S_i$$ cố định thì đa thức theo biến $$x_n$$, $$f(a_1, \dots, a_{n-1}, x_n)$$ có $$d_n + 1$$ nghiệm do đó phải đồng nhất bằng $$0$$. Ta có $$f_j(a_1, \dots, a_{n-1}) = 0$$ với mọi $$j = 0, \dots, d_n$$ và $$(a_1, \dots, a_{n-1}) \in \prod_{i=1}^{n-1} S_i$$. Theo giả thiết quy nạp với $$(n - 1)$$ biến, ta có $$f_j \equiv 0$$ với mọi $$j = 0, \dots, d_n$$. Vậy $$f \equiv 0$$.

Một mở rộng của Định lý 1'' sang trường hợp đa thức nhiều biến được đưa ra bởi Alon (1999) và được gọi là định lý Không điểm Tổ hợp.

**Định lý KĐTH.** *Cho $$f \in \mathbb{K}[x_1, x_2, \dots, x_n]$$ là một đa thức với $$\deg(f) = d$$. Giả sử $$f$$ chứa một đơn thức $$x_1^{t_1} x_2^{t_2} \cdots x_n^{t_n}$$ với hệ số khác $$0$$ và $$\sum_{i=1}^{n} t_i = d$$. Cho $$S_i \subset \mathbb{K}$$, $$i = 1, 2, \dots, n$$ là các tập với $$\lvert S_i\rvert \ge t_i + 1$$. Khi đó tồn tại $$(a_1, \dots, a_n) \in \prod_{i=1}^{n} S_i$$ sao cho $$f(a_1, \dots, a_n) \neq 0$$.*

*Chứng minh (cách 1).* Ý tưởng chứng minh là sử dụng Định lý 2. Để làm vậy ta phải thay đổi $$f$$ thành $$\hat{f}$$ sao cho $$\deg_{x_i}(\hat{f}) \le t_i$$ và giá trị của $$f$$ và $$\hat{f}$$ trùng nhau trên tập $$\prod_{i=1}^{n} S_i$$. Chú ý rằng ta có thể giả sử $$\lvert S_i\rvert = t_i + 1$$.

Với mỗi $$i = 1, \dots, n$$, ta có đa thức $$\prod_{a \in S_i} (x_i - a) \in \mathbb{K}[x_1, \dots, x_n]$$ bằng $$0$$ trên $$\prod_{i=1}^{n} S_i$$. Ta nhận được $$x_i^{t_i + 1} = h_i$$ trên $$\prod_{i=1}^{n} S_i$$, trong đó $$h_i$$ là đa thức chỉ phụ thuộc biến $$x_i$$ và $$\deg(h_i) \le t_i$$. Do đó, trong đa thức $$f$$ ban đầu ta có thể thay thế các lũy thừa của $$x_i$$ với số mũ lớn hơn $$t_i$$ bằng đa thức có bậc nhỏ hơn mà không làm thay đổi giá trị của $$f$$ trên $$\prod_{i=1}^{n} S_i$$.

Sau khi thực hiện quá trình thay thế trên, ta nhận được một đa thức $$\hat{f}$$ mà có bậc theo mỗi biến $$x_i$$ không vượt quá $$t_i$$.

Nhận xét rằng thành phần $$C x_1^{t_1} x_2^{t_2} \cdots x_n^{t_n}$$ trong $$f$$ vẫn không thay đổi trong quá trình thay thế trên vì nó không chứa số mũ nào quá lớn cần thay thế. Hơn nữa, nếu một số hạng $$u = C x_1^{k_1} x_2^{k_2} \cdots x_n^{k_n}$$ với $$k_j > t_j$$ cần phải thay thế thì phải có một $$k_l < t_l$$ (do bậc của $$f$$ bằng $$d = \sum_{i=1}^{n} t_i$$). Vậy khi thay $$u$$ bằng đa thức có bậc nhỏ hơn thì bậc theo $$x_l$$ luôn nhỏ hơn $$t_l$$ vì quá trình thay thế không làm tăng bậc của một biến nào.

Do đó hệ số của đơn thức $$x_1^{t_1} x_2^{t_2} \cdots x_n^{t_n}$$ trong $$\hat{f}$$ vẫn không đổi và là $$C \neq 0$$.

Giả sử trái lại $$f(a_1, \dots, a_n) = 0$$ với mọi $$(a_1, \dots, a_n) \in \prod_{i=1}^{n} S_i$$. Theo cách xây dựng $$\hat{f}$$ thì $$f \equiv \hat{f}$$ trên $$\prod_{i=1}^{n} S_i$$, vì vậy ta cũng có $$\hat{f}(a_1, \dots, a_n) = 0$$ với mọi $$(a_1, \dots, a_n) \in \prod_{i=1}^{n} S_i$$.

Cũng theo cách xây dựng, $$\deg_{x_i}(\hat{f}) \le t_i$$. Áp dụng Định lý 2 cho $$\hat{f}$$, ta nhận được $$\hat{f} \equiv 0$$. Điều này mâu thuẫn với việc $$\hat{f}$$ vẫn chứa số hạng $$C x_1^{t_1} x_2^{t_2} \cdots x_n^{t_n}$$ với hệ số $$C \neq 0$$. Ta nhận được điều phải chứng minh.

Ta cũng có thể chứng minh định lý Không điểm Tổ hợp bằng quy nạp một cách ngắn gọn hơn.

*Chứng minh (cách 2).* Quy nạp theo $$d$$. Trường hợp $$d = 1$$ định lý là tầm thường. Giả sử $$d > 1$$, theo giả thiết quy nạp thì định lý đúng với mọi đa thức có bậc nhỏ hơn $$d$$. Giả sử $$f$$ thỏa mãn giả thiết của Định lý nhưng $$f(a_1, \dots, a_n) = 0$$ với mọi $$(a_1, \dots, a_n) \in \prod_{i=1}^{n} S_i$$.

Không mất tổng quát, giả sử $$t_1 > 0$$, ta cố định $$\alpha_1 \in S_1$$. Coi $$f$$ như đa thức một biến theo $$x_1$$, ta có thể viết: $$f = (x_1 - \alpha_1)g + h$$ trong đó $$\deg(g) = \deg(f) - 1$$ và $$\deg_{x_1}(h) \le 0$$.

Theo giả thiết $$g$$ phải chứa đơn thức $$x_1^{t_1 - 1} x_2^{t_2} \cdots x_n^{t_n}$$ với hệ số khác $$0$$.

Ta nhận thấy $$h(\alpha_1, a_2, \dots, a_n) = 0$$, $$\forall (a_2, \dots, a_n) \in \prod_{i=2}^{n} S_i$$. Tuy nhiên do $$h$$ không phụ thuộc vào $$x_1$$ nên ta suy ra $$h(a_1, a_2, \dots, a_n) = 0$$, $$\forall (a_1, a_2, \dots, a_n) \in \prod_{i=1}^{n} S_i$$.

Từ đó kết luận rằng $$\forall (a_1, a_2, \dots, a_n) \in (S_1 \setminus \{\alpha_1\}) \times \prod_{i=2}^{n} S_i$$ ta có $$g(a_1, a_2, \dots, a_n) = 0$$. Điều này trái với giả thiết quy nạp.

## 2. Ứng dụng

Trong mục này chúng tôi trình bày một số ứng dụng của Định lý KĐTH để đưa ra lời giải ngắn gọn cho các bài tập khó, hay đưa ra chứng minh mới cho các định lý quen thuộc.

◆ **(Russian 2007)** Tại mỗi đỉnh của một đa giác đều 100 cạnh ta viết 2 số phân biệt. Chứng minh rằng tại mỗi đỉnh có thể bỏ đi một số sao cho các số còn lại không có hai số nào ở hai đỉnh kề nhau mà bằng nhau.

*Lời giải.* Gọi $$A_i$$, $$i = 1, 2, \dots, 100$$ là các tập hai số tại các đỉnh đa giác. Xét đa thức

$$P(x_1, \dots, x_{100}) = (x_1 - x_2)(x_2 - x_3) \cdots (x_{99} - x_{100})(x_{100} - x_1).$$

Ta thấy $$\deg(P) = 100$$ và $$P$$ chứa đơn thức $$x_1 x_2 \cdots x_{100}$$ với hệ số bằng $$2$$. Như vậy theo Định lý KĐTH phải tồn tại $$(c_1, c_2, \dots, c_{100}) \in A_1 \times A_2 \times \dots \times A_{100}$$ sao cho $$P(c_1, \dots, c_{100}) \neq 0$$.

◆ **(IMO 2007)** Cho $$n$$ là số nguyên dương. Xét tập

$$S = \{(x, y, z) \mid x, y, z \in \{0, 1, \dots, n\} \text{ với } (x, y, z) \neq (0, 0, 0)\}$$

gồm $$(n+1)^3 - 1$$ điểm.

Tìm số nhỏ nhất các mặt phẳng trong $$\mathbb{R}^3$$ mà hợp của chúng chứa tập $$S$$ nhưng không chứa gốc tọa độ.

*Lời giải.* Ta thấy có $$3n$$ mặt phẳng $$x = 1, \dots, n$$, $$y = 1, \dots, n$$, $$z = 1, \dots, n$$ thỏa mãn điều kiện đầu bài. Ta chứng minh $$3n$$ là số nhỏ nhất thỏa mãn đầu bài. Giả sử có $$k$$ mặt phẳng xác định bởi

$$a_i x + b_i y + c_i z - d_i = 0, \quad i = 1, \dots, k$$

cũng thỏa mãn đầu bài với $$k < 3n$$. Ta đặt

$$A(x, y, z) = \prod_{i=1}^{k} (a_i x + b_i y + c_i z - d_i)$$

$$B(x, y, z) = \prod_{i=1}^{n} (x - i) \prod_{i=1}^{n} (y - i) \prod_{i=1}^{n} (z - i).$$

Ta thấy hệ số của $$x^n y^n z^n$$ trong $$A$$ bằng $$0$$ còn trong $$B$$ bằng $$1$$. Do đó nếu

$$P(x, y, z) = A(x, y, z) - \frac{A(0, 0, 0)}{B(0, 0, 0)} B(x, y, z),$$

thì $$P(x, y, z) = 0$$ với mọi $$x, y, z \in \{0, 1, \dots, n\}$$ và hệ số của $$x^n y^n z^n$$ trong $$P$$ khác $$0$$. Điều này mâu thuẫn với Định lý KĐTH.

◆ **(Định lý Cauchy–Davenport)** Với $$A, B \subset \mathbb{Z}_p$$ ký hiệu

$$A + B := \{a + b \bmod p \mid a \in A, b \in B\} \subset \mathbb{Z}_p.$$

Khi đó $$\lvert A + B\rvert \ge \min(p, \lvert A\rvert + \lvert B\rvert - 1)$$.

*Chứng minh.* Trường hợp I: $$\lvert A\rvert + \lvert B\rvert \ge p + 1$$. Khi đó, với mọi $$x \in \mathbb{Z}_p$$, tập $$x - B := \{x - b \bmod p \mid b \in B\}$$ và $$A$$ là hai tập con của $$\mathbb{Z}_p$$ thỏa mãn $$\lvert x - B\rvert + \lvert A\rvert > \lvert\mathbb{Z}_p\rvert$$. Ta suy ra $$(x - B) \cap A \neq \emptyset$$, tức là $$x = a + b$$ với $$a \in A, b \in B$$. Ta nhận được $$A + B = \mathbb{Z}_p$$, kết luận của định lý đúng.

Trường hợp II: $$\lvert A\rvert + \lvert B\rvert \le p$$. Giả sử trái với kết luận $$\lvert A + B\rvert < \lvert A\rvert + \lvert B\rvert - 1$$. Khi đó tồn tại $$C \subset \mathbb{Z}_p$$ với $$\lvert C\rvert = \lvert A\rvert + \lvert B\rvert - 2$$ và $$A + B \subset C$$. Ta đặt $$f(x, y) = \prod_{c \in C} (x + y - c) \in \mathbb{Z}_p[x, y]$$. Như vậy $$f$$ là một đa thức bậc $$\lvert A\rvert + \lvert B\rvert - 2$$ và hệ số của $$x^{\lvert A\rvert - 1} y^{\lvert B\rvert - 1}$$ bằng $$\binom{\lvert A\rvert + \lvert B\rvert - 2}{\lvert A\rvert - 1} \not\equiv 0 \bmod p$$.

Theo Định lý KĐTH thì tồn tại $$a \in A, b \in B$$ sao cho $$f(a, b) \neq 0$$. Điều này mâu thuẫn với cách xây dựng của $$f$$.

◆ **(Định lý Chevalley–Warning)** Cho $$f_1, f_2, \dots, f_m \in \mathbb{Z}_p[x_1, \dots, x_n]$$ là các đa thức thỏa mãn $$\sum_{i=1}^{m} \deg(f_i) < n$$. Khi đó nếu các đa thức này có một nghiệm chung $$(c_1, \dots, c_n)$$ thì nó phải có thêm nghiệm chung khác.

*Chứng minh.* Đặt $$A = \prod_{i=1}^{m} (f_i^{p-1} - 1)$$ và $$B = \prod_{i=1}^{n} ((x_i - c_i)^{p-1} - 1)$$.

Giả sử các đa thức $$f_i$$ chỉ có nghiệm chung duy nhất là $$(c_1, \dots, c_n)$$. Theo định lý Fermat nhỏ thì:

$$A(x_1, \dots, x_n) = B(x_1, \dots, x_n) = 0 \text{ với mọi } (x_1, \dots, x_n) \neq (c_1, \dots, c_n).$$

Hơn nữa $$A(c_1, \dots, c_n) \neq 0$$, $$B(c_1, \dots, c_n) \neq 0$$.

Ta xây dựng đa thức

$$P := A - \frac{A(c_1, \dots, c_n)}{B(c_1, \dots, c_n)} B.$$

Do $$\deg(A) < n(p - 1) = \deg(B)$$, nên $$P$$ là đa thức không đồng nhất bằng $$0$$. Tuy nhiên theo cách xây dựng thì $$P$$ bằng $$0$$ trên toàn bộ $$\mathbb{Z}_p^n$$ và điều này mâu thuẫn với Định lý KĐTH.

## 3. Các bài toán khác

Trong phần cuối này, chúng tôi giới thiệu một số Định lý và bài tập mà người đọc có thể tự chứng minh bằng phương pháp tương tự như trong các bài toán ở mục trước. Hy vọng qua các bài toán này, người đọc cảm nhận được sức mạnh của phương pháp đa thức trong tổ hợp.

1. *(Erdős–Heilbronn)* Cho $$A$$ là tập con của $$\mathbb{Z}_p$$ — hệ thặng dư modulo một số nguyên tố $$p$$. Đặt

$$S = \{a + a' \bmod p \mid a, a' \in A, a \neq a'\}.$$

Chứng minh rằng $$\lvert S\rvert \ge \min(p, 2\lvert A\rvert - 3)$$.

2. Chứng minh một dạng tổng quát của Định lý Chevalley–Warning ở trên: Cho $$S_1, S_2, \dots, S_n \subset \mathbb{Z}_p$$. Giả sử $$f_1, f_2, \dots, f_m \in \mathbb{Z}_p[x_1, \dots, x_n]$$ là các đa thức thỏa mãn $$(p - 1) \sum_{i=1}^{m} \deg(f_i) < \sum_{i=1}^{n} (\lvert S_i\rvert - 1)$$. Khi đó các đa thức này không thể có duy nhất một nghiệm chung trong $$\prod_{i=1}^{n} S_i$$.

3. Sử dụng bài 2 để đưa ra một chứng minh ngắn gọn cho Định lý Erdős–Ginzburg–Ziv (trường hợp $$p$$ nguyên tố):

Cho $$p$$ là số nguyên tố và $$a_1, \dots, a_m$$ là một dãy các số nguyên. Chứng minh rằng nếu $$m \ge 2p - 1$$ thì tồn tại một dãy con $$a_{i_1}, a_{i_2}, \dots, a_{i_p}$$ thỏa mãn $$a_{i_1} + \dots + a_{i_p} \equiv 0 \bmod p$$.

4. *(Alon–Friedland–Kalai)* Cho $$p$$ là một số nguyên tố và $$G$$ là đồ thị có ít nhất $$2p - 1$$ đỉnh. Chứng minh rằng tồn tại một tập con $$U$$ các đỉnh sao cho số các cạnh chứa ít nhất 1 đỉnh trong $$U$$ chia hết cho $$p$$.

5. *(Alon–Furedi)* Cho $$m$$ phương trình

$$a_{i,1} x_1 + a_{i,2} x_2 + \dots + a_{i,n} x_n = b_i, \quad i = 1, 2, \dots, m,$$

với $$a_{i,j}, b_i \in \mathbb{R}$$. Giả sử mọi bộ $$(x_1, \dots, x_n) \neq (0, \dots, 0)$$ với $$x_i \in \{0, 1\}$$ đều là nghiệm của ít nhất một phương trình nào đó trong số $$m$$ phương trình trên. Chứng minh rằng $$m \ge n$$.

6. Cho $$a_1, a_2, \dots, a_k$$ là các số (không nhất thiết phân biệt) thuộc $$\mathbb{Z}_p$$. Chứng minh rằng với mọi bộ số đôi một phân biệt $$b_1, b_2, \dots, b_k$$ thuộc $$\mathbb{Z}_p$$, tồn tại một hoán vị $$\sigma$$ sao cho các số

$$a_1 + b_{\sigma(1)}, a_2 + b_{\sigma(2)}, \dots, a_k + b_{\sigma(k)}$$

đôi một phân biệt.

### Tài liệu tham khảo

1. N. Alon, *Combinatorial Nullstellensatz*, Combinatorics, Probability and Computing, (8): 7–29, 1999.
2. Evan Chen, *Combinatorial Nullstellensatz*, `http://db.tt/G4xx3fdJ`
3. Andrei Frimu and Marcel Teleuca, *Applications of Combinatorial Nullstellensatz*, Gazeta Matematica, ANUL CXVI nr. 11, 2011.
4. Michałek, Mateusz, *A short proof of Combinatorial Nullstellensatz*, The American Mathematical Monthly 117.9 (2010): 821–823.
5. Titu Andreescu and Gabriel Dospinescu, *Problems from the book*.
