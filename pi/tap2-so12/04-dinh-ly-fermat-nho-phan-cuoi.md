---
layout: pi_article
issue_slug: "tap2-so12"
volume: 2
issue: 12
year: 2018
slug: "dinh-ly-fermat-nho-phan-cuoi"
section: "Giải toán cùng bạn"
title: "Định lý Fermat nhỏ (Phần cuối)"
author: "V. Senderov, A. Spivak"
pages: "13–20"
lang: vi
permalink: /pi/tap2-so12/dinh-ly-fermat-nho-phan-cuoi/
---

*(Lê Huy phỏng dịch từ nguyên bản tiếng Nga, trong Tạp chí Kvant số 4 năm 2000)*

## 11. Căn nguyên thủy

### 11.1. Căn nguyên thủy là gì?

Số nguyên $$g$$ được gọi là **căn nguyên thủy theo modulo nguyên tố $$p$$**, nếu các số $$g, g^2, \dots, g^{p-1}$$ cho các số dư khác $$0$$ và đôi một khác nhau trong phép chia cho $$p$$.

**Định nghĩa 1.** Số nguyên $$g$$ được gọi là *căn nguyên thủy theo modulo nguyên tố $$p$$*, nếu với số nguyên $$a$$ tùy ý, không chia hết cho $$p$$, tồn tại số nguyên dương $$s$$ sao cho

$$g^s \equiv a \pmod{p}.$$

**Định nghĩa 2.** Số nguyên $$g$$ được gọi là *căn nguyên thủy theo modulo $$n$$* nguyên dương lớn hơn $$1$$, nếu với số nguyên $$a$$ tùy ý, nguyên tố cùng nhau với $$n$$, tồn tại số nguyên dương $$s$$ sao cho

$$g^s \equiv a \pmod{n}.$$

Ví dụ: $$2$$ là căn nguyên thủy theo modulo $$11$$; $$3$$ là căn nguyên thủy theo modulo $$17$$; nhưng $$2$$ không phải căn nguyên thủy theo modulo $$17$$. Với $$p = 23$$, ta có $$2^{11} \equiv 1 \equiv 3^{11} \pmod{23}$$, nên $$2$$ và $$3$$ không phải là căn nguyên thủy theo modulo $$23$$.

Hai căn nguyên thủy $$g$$ và $$g'$$ theo modulo $$n$$ được coi là khác nhau khi và chỉ khi $$g \not\equiv g' \pmod{n}$$. Khi đã biết một căn nguyên thủy $$g$$ theo modulo $$n$$, để tìm tất cả các căn nguyên thủy khác theo modulo $$n$$, ta chỉ cần xét các lũy thừa $$g^2, g^3, \dots, g^{n-1}$$.

#### Các bài tập

- **83.** Hỏi, những số nào trong các số $$1, 2, 3, 4$$ là căn nguyên thủy theo modulo $$5$$?
- **84.** Hỏi, những số nguyên nào là căn nguyên thủy theo modulo $$7$$?
- **85.** Chứng minh rằng $$-2$$ và $$-3$$ là các căn nguyên thủy theo modulo $$23$$.
- **86.** Chứng minh rằng, với mọi số nguyên dương $$n$$, số $$1719^n - 3$$ không chia hết cho $$17$$.
- **87.** Chứng minh rằng, trong các số có dạng $$2^n - 3$$, có vô số số chia hết cho $$5$$, cũng như có vô số số chia hết cho $$13$$, nhưng không có một số nào chia hết cho $$65$$ ($$= 5 \cdot 13$$).
- **88.** Tìm số nguyên tố $$p$$ nhỏ nhất, sao cho tồn tại số nguyên $$a$$ không đồng dư theo modulo $$p$$ với bất kỳ số nào trong các số $$-1, 0, 1$$, và đồng thời, cả $$a$$ và $$-a$$ đều không phải là căn nguyên thủy theo modulo $$p$$.

### 11.2. Căn nguyên thủy theo modulo 11

Vì $$2$$ là căn nguyên thủy theo modulo $$11$$, ta xét $$2^2, 2^3, \dots, 2^{10}$$. Ta loại ngay $$(2^2)^5 \equiv 1$$, $$(2^4)^5 \equiv 1$$, $$(2^5)^2 \equiv 1$$, $$(2^6)^5 \equiv 1$$, $$(2^8)^5 \equiv 1 \pmod{11}$$. Các số còn lại $$2^3 \equiv 8$$, $$2^7 \equiv 7$$, $$2^9 \equiv 6$$ đều là căn nguyên thủy theo modulo $$11$$.

Nói chung: *nếu $$g$$ là căn nguyên thủy theo modulo nguyên tố $$p$$ thì $$g^s$$ cũng là căn nguyên thủy khi và chỉ khi $$s$$ và $$p - 1$$ nguyên tố cùng nhau.*

- **89.** Hãy chứng minh khẳng định vừa nêu trên.
- **90.** Chứng minh rằng, số nguyên $$a$$ là căn nguyên thủy theo modulo nguyên tố $$p$$ khi và chỉ khi $$a$$ không chia hết cho $$p$$, và với mọi ước nguyên tố $$q$$ của $$p - 1$$, số $$a^{\frac{p-1}{q}} - 1$$ không chia hết cho $$p$$.
- **91.** Hãy tìm số nguyên dương nhỏ nhất là căn nguyên thủy theo modulo: a) $$23$$; b) $$41$$; c) $$257$$.
- **92.** Chứng minh rằng $$2$$ không phải là căn nguyên thủy theo modulo $$263$$, nhưng $$-2$$ là căn nguyên thủy theo modulo đó.
- **93.** Giả sử $$a^3 - a$$ không chia hết cho $$83$$. Chứng minh rằng, đúng một trong hai số $$a$$ và $$-a$$ là căn nguyên thủy theo modulo $$83$$.
- **94.** Giả sử $$p$$ là số nguyên tố mà $$p \equiv 1 \pmod{4}$$. Chứng minh rằng, số $$-a$$ là căn nguyên thủy theo modulo $$p$$ khi và chỉ khi chính số $$a$$ là căn nguyên thủy theo modulo $$p$$.
- **95.** Giả sử $$p$$ là số nguyên tố mà $$p \equiv 3 \pmod{4}$$. Chứng minh rằng, số $$-a$$ là căn nguyên thủy theo modulo $$p$$ khi và chỉ khi cấp của số $$-a$$ theo modulo $$p$$ bằng $$\frac{p-1}{2}$$.

### 11.3. Sắp xếp các số trên đường tròn

Với $$p$$ nguyên tố và $$g$$ là căn nguyên thủy theo modulo $$p$$, viết lần lượt theo chiều kim đồng hồ các số dư của $$g, g^2, \dots, g^{p-1}$$ khi chia cho $$p$$ lên đường tròn. Với ba số liên tiếp $$a \equiv g^i$$, $$b \equiv g^{i+1}$$, $$c \equiv g^{i+2} \pmod{p}$$, ta có $$(g^{i+1})^2 = g^i \cdot g^{i+2}$$, suy ra $$b^2 - ac \equiv 0 \pmod{p}$$.

![Sắp xếp các số trên đường tròn với p = 7 và p = 11](/public/pi/tap2-so12/figures/sap-xep-duong-tron-p7-p11.svg)

- **96.** Cho $$n$$ là một hợp số. Hỏi, có thể hay không thể sắp xếp các số $$1, 2, \dots, n - 1$$ trên một đường tròn, sao cho với mọi nhóm ba số $$a, b, c$$, nằm liên tiếp nhau theo thứ tự đó, hiệu $$b^2 - ac$$ chia hết cho $$n$$?

### 11.4. Cấp của các lớp thặng dư

Xét cấp $$k$$ theo modulo $$11$$ của các số dư khác $$0$$ (Bảng 13 và Bảng 14):

| $$a$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $$k$$ | 1 | 10 | 5 | 5 | 5 | 10 | 10 | 10 | 5 | 2 |

| Cấp | 1 | 2 | 5 | 10 |
|---|---|---|---|---|
| Số lần lặp | 1 | 1 | 4 | 4 |

Tương tự với modulo $$13$$ (Bảng 15 và Bảng 16):

| $$a$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$k$$ | 1 | 12 | 3 | 6 | 4 | 12 | 12 | 4 | 3 | 6 | 12 | 2 |

| Cấp | 1 | 2 | 3 | 4 | 6 | 12 |
|---|---|---|---|---|---|---|
| Số lần lặp | 1 | 1 | 2 | 2 | 2 | 4 |

Các số lần lặp chính là các giá trị của hàm Euler: $$\varphi(1) = 1$$, $$\varphi(2) = 1$$, $$\varphi(3) = 2$$, $$\varphi(4) = 2$$, $$\varphi(5) = 4$$, $$\varphi(10) = 4$$, $$\varphi(12) = 4$$.

**Định lý 11.** *Trong số $$p - 1$$ lớp thặng dư khác $$0$$ modulo nguyên tố $$p$$, số lớp có cấp $$k$$, với $$k$$ là một ước dương của $$p - 1$$, bằng $$\varphi(k)$$.* (Nói riêng, luôn tồn tại $$\varphi(p-1)$$ căn nguyên thủy theo modulo $$p$$.)

### 11.5. Định lý Bezout

**Định lý 12 (Định lý Bezout).** *Số $$a$$ là nghiệm của đa thức $$f(x)$$ khi và chỉ khi $$f(x)$$ chia hết cho $$x - a$$, nghĩa là $$f(x) = (x - a)g(x)$$ với $$g$$ là một đa thức nào đó.*

### 11.6. Một dạng phát biểu khác của định lý Fermat nhỏ

Áp dụng định lý Bezout cho đa thức $$x^{p-1} - 1$$, ta có đồng dư thức đa thức:

$$x^{p-1} - 1 \equiv (x - 1)(x - 2)\cdots(x - p + 1).$$

- **97.** Bằng cách thay $$x = 0$$ vào đồng dư thức trên đây, hãy chứng minh định lý Wilson: $$(p - 1)! \equiv -1 \pmod{p}$$ với mọi số nguyên tố $$p$$.

### 11.7. Đồng dư $$x^k \equiv 1 \pmod{p}$$

**Định lý 13.** *Nếu $$p$$ là số nguyên tố, $$k$$ là ước dương của số $$p - 1$$, thì có đúng $$k$$ lớp thặng dư modulo $$p$$ thỏa mãn đồng dư $$x^k \equiv 1 \pmod{p}$$.*

- **98.** Giải các phương trình đồng dư: a) $$x^4 \equiv 1 \pmod{13}$$; b) $$x^{1604} \equiv 1 \pmod{17}$$. *(Gợi ý: $$2$$ và $$3$$ tương ứng là căn nguyên thủy theo modulo $$13$$ và $$17$$.)*
- **99.** Biết rằng $$2$$ là căn nguyên thủy theo modulo $$29$$, hãy giải phương trình đồng dư $$x^6 + x^5 + x^4 + x^3 + x^2 + x + 1 \equiv 0 \pmod{29}$$.
- **100.** Cho $$p$$ là một số nguyên tố. Hỏi, với những giá trị nào của $$k$$ thì tổng $$1^k + 2^k + \dots + (p - 1)^k$$ chia hết cho $$p$$?
- **101.** a) Hỏi có tất cả bao nhiêu cặp số nguyên dương $$(x, y)$$, mà $$x, y \le 1717$$, và $$x^8 + y^8$$ chia hết cho $$17$$? b) Hỏi có tất cả bao nhiêu bộ ba số nguyên dương $$(x, y, z)$$, mà $$x, y, z \le 289$$, và $$x^{100} + y^{300} + z^{900}$$ chia hết cho $$17$$?

### 11.8. Tổng các giá trị của hàm Euler

**Định lý 14.** *Với mỗi số nguyên dương $$n$$, ta có*

$$\sum_{d \mid n} \varphi(d) = n.$$

- **102.** Chứng minh rằng, nếu $$d$$ là một ước dương của số $$n$$ thì tồn tại đúng $$\varphi(n/d)$$ số nguyên dương $$k$$ mà $$k \le n$$ và $$(k, n) = d$$.
- **103.** Cho số nguyên dương $$n > 1$$. Hãy tìm tổng của tất cả các phân số tối giản nhỏ hơn hoặc bằng $$1$$, và có mẫu số bằng $$n$$.

### 11.9. Chứng minh định lý 11

Chứng minh bằng quy nạp theo $$k$$: theo Định lý 13, có đúng $$k$$ lớp thặng dư thỏa mãn $$x^k \equiv 1 \pmod{p}$$. Mặt khác, $$x$$ là nghiệm khi và chỉ khi cấp của $$x$$ là ước dương của $$k$$. Theo giả thiết quy nạp, $$\sum_{d \mid k,\, d < k} \varphi(d) + s_k = k$$. Kết hợp Định lý 14 suy ra $$s_k = \varphi(k)$$.

- **104.** Cho $$p$$ là một số nguyên tố, $$p > 3$$. Hãy tìm số dư trong phép chia cho $$p$$ của tích các căn nguyên thủy theo modulo $$p$$, nằm trong số các số $$1, 2, \dots, p - 1$$.
- **105.** Cho các số nguyên dương $$x, y$$ có cấp theo modulo $$p$$ tương ứng bằng $$m, n$$. a) Chứng minh rằng cấp của tích $$xy$$ là một ước dương của $$[x, y]$$ (tức $$[m, n]$$); b) Chứng minh rằng $$\operatorname{ord}_p(xy) = mn$$ nếu $$(m, n) = 1$$, và $$\operatorname{ord}_p(xy)$$ không nhất thiết phải bằng $$[m, n]$$ nếu $$(m, n) > 1$$.
- **106.** Cho $$p$$ là một số nguyên tố, $$p > 2$$, với $$p - 1 = q_1^{a_1} q_2^{a_2} \dots q_s^{a_s}$$. Giả sử $$g_1, g_2, \dots, g_s$$ là các số nguyên dương không chia hết cho $$p$$ và $$g_i^{(p-1)/q_i} \not\equiv 1 \pmod{p}$$ với mọi $$i = 1, \dots, s$$. Chứng minh rằng $$g = g_1^{(p-1)/q_1^{a_1}} g_2^{(p-1)/q_2^{a_2}} \dots g_s^{(p-1)/q_s^{a_s}}$$ là một căn nguyên thủy theo modulo $$p$$.
- **107.** Chứng minh rằng với mỗi số nguyên dương $$n$$, tồn tại số nguyên $$a$$, nguyên tố cùng nhau với $$n$$, và có cấp theo modulo $$n$$ bằng $$\lambda(n)$$.
- **108.** Cho $$p$$ là một số nguyên tố lẻ, và $$m$$ là một số nguyên dương. Chứng minh rằng, nếu $$n = 2, 4, p^m$$ hoặc $$2p^m$$ thì tồn tại căn nguyên thủy theo modulo $$n$$.

### 11.10. Giả thuyết Artin

Các số chính phương không thể là căn nguyên thủy theo bất cứ modulo nguyên tố nào, còn $$-1$$ chỉ là căn nguyên thủy theo modulo $$2$$ hoặc $$3$$. Emil Artin (1898–1962) đưa ra giả thuyết: *với mọi số nguyên $$g \neq -1$$ và không là số chính phương, tồn tại vô hạn số nguyên tố $$p$$ sao cho $$g$$ là căn nguyên thủy theo modulo $$p$$.*

## 12. Các số Carmichael

Hợp số $$n$$ thỏa mãn $$a^{n-1} \equiv 1 \pmod{n}$$ với mọi số nguyên $$a$$ nguyên tố cùng nhau với $$n$$ được gọi là **số Carmichael**. Số nhỏ nhất là $$561 = 3 \cdot 11 \cdot 17$$, tiếp theo là $$1105, 1729, 2465, 2821, 6601, 8911, 10585, 15841, 29341, 41041, \dots$$ Năm 1994, Alford, Granville và Pomerance đã chứng minh tập các số Carmichael là vô hạn.

**Định lý 15.** *Hợp số $$n = p_1^{m_1} p_2^{m_2} \dots p_s^{m_s}$$ là số Carmichael khi và chỉ khi $$m_1 = m_2 = \dots = m_s = 1$$ và $$n - 1$$ chia hết cho mỗi số $$p_1 - 1, p_2 - 1, \dots, p_s - 1$$.*

**Hệ quả.** *Nếu $$n$$ là số Carmichael thì với mọi số nguyên $$a$$, ta có $$a^n \equiv a \pmod{n}$$.*

- **109.** Chứng minh rằng, nếu $$n = \frac{4^p - 1}{3}$$, trong đó $$p$$ là số nguyên tố lớn hơn $$3$$, thì $$2^{n-1} \equiv 1 \pmod{n}$$.
- **110.** Cho $$a$$ là số nguyên dương mà $$2^a - 2$$ chia hết cho $$a$$. Xét dãy số $$(x_n)_{n \ge 1}$$ xác định bởi $$x_1 = a$$ và $$x_{n+1} = 2^{x_n} - 1$$ với mọi $$n \ge 1$$. Chứng minh rằng, với mọi $$n$$ nguyên dương, $$2^{x_n} - 2$$ chia hết cho $$x_n$$.
- **111.** Chứng minh rằng, với mọi số nguyên $$a$$, số $$a^{561} - a$$ chia hết cho $$561$$.
- **112.** a) Chứng minh rằng $$2^{161038} \equiv 2 \pmod{161038}$$. b) Chứng minh rằng, với mọi số nguyên $$a \neq -1$$, tồn tại số chẵn $$n > 2$$ sao cho $$a^n \equiv a \pmod{n}$$. c)* Chứng minh rằng, với mọi số nguyên dương, tồn tại vô số số chẵn $$n$$ sao cho $$a^n \equiv a \pmod{n}$$.
- **113.** a) Giả sử $$n = 3^m - 2^m$$. Chứng minh rằng, nếu $$n - 1$$ chia hết cho $$m$$ thì $$3^{n-1} - 2^{n-1}$$ chia hết cho $$n$$. b) Hỏi có tồn tại hay không hợp số $$n$$ sao cho $$3^{n-1} - 2^{n-1}$$ chia hết cho $$n$$? c) Chứng minh rằng tồn tại vô số hợp số $$n$$ sao cho $$3^{n-1} - 2^{n-1}$$ chia hết cho $$n$$.
- **114.** Chứng minh rằng, nếu $$n$$ là hợp số, và $$1^{n-1} + 2^{n-1} + \dots + (n - 1)^{n-1} \equiv -1 \pmod{n}$$ thì $$n$$ là số Carmichael.
