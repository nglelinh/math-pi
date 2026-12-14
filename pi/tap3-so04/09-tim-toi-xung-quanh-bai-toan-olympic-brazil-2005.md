---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "tim-toi-xung-quanh-bai-toan-olympic-brazil-2005"
section: "Diễn đàn Dạy và Học Toán"
title: "Tìm tòi xung quanh một bài toán thi Olympic toán học Brazil năm 2005"
author: "Lê Đức Hiếu"
pages: "40-41"
lang: vi
permalink: /pi/tap3-so04/tim-toi-xung-quanh-bai-toan-olympic-brazil-2005/
---

*(Tiếp theo kì trước. Xem Tạp chí Pi tập 3, số 3, tháng 3.2019.)*

*Lê Đức Hiếu (Học sinh lớp 11T1, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội)*

---

Bằng cách sử dụng ý tưởng và phương pháp chứng minh, được thể hiện trong lời giải Bài toán 3 (xem Tạp chí Pi tập 3, số 3, tháng 3.2019, trang 44–47), ta có thể chứng minh được kết quả tổng quát hơn sau đây:

**Kết quả 2.** Cho $$a, b, k, x, y$$ là các số nguyên dương thỏa mãn đồng thời các điều kiện sau:

1) $$k > 1, \gcd(x, y) = 1$$;

2) Với mọi số nguyên dương $$n$$, tích $$(a^n + n)^x (b^n + n)^y$$ là một lũy thừa bậc $$k$$.

Chứng minh rằng $$a = b$$ và $$k \mid (x + y)$$.

Từ việc tìm hiểu, phân tích lời giải các bài toán 1, 2, 3 ở phần trước, tôi đã tìm ra và chứng minh được một kết quả mới dưới đây.

**Bài toán 4.** *Cho $$a, b, c$$ là các số nguyên dương, $$a > 1$$. Chứng minh rằng, với mỗi số nguyên dương $$x$$, tồn tại vô hạn số nguyên dương $$n$$ sao cho*

$$\left\lfloor \frac{a^n}{bn} \right\rfloor \equiv x \pmod{c}.$$

**Lời giải.** Cố định $$x$$ và một số nguyên dương $$s$$ thỏa mãn $$s > 1$$ và $$s \equiv 1 \pmod{ac}$$.

Đặt $$d = sx$$ thì ta có $$d \equiv x \pmod{c}$$.

Đầu tiên, ta sẽ chứng minh nhận xét sau:

*Nhận xét.* Tồn tại vô hạn cặp số nguyên dương $$(k; t)$$ thỏa mãn: $$\left\lfloor \dfrac{a^t}{bk} \right\rfloor = d$$ và $$v_q(a^t) - v_q(bk) > c$$ với mọi $$q$$ nguyên tố, $$q \mid \gcd(a^t, bk)$$.

*Chứng minh nhận xét:*

Do $$\left\lfloor \dfrac{a^n}{b} \right\rfloor$$ nhận hữu hạn số dư khi chia cho $$d$$ với $$n$$ chạy trên $$\mathbb{N}^*$$, nên tồn tại $$r \in \mathbb{N}^*$$, $$r < d$$ sao cho tồn tại dãy vô hạn các số nguyên dương $$\{t_i\}_{i \ge 1}$$ và $$\{k_i\}_{i \ge 1}$$ tăng ngặt sao cho:

$$a^{t_i} = (dk_i + r)b + r_i \quad \forall i \ge 1 \; (r_i \in \mathbb{N}, r_i < b) \quad (1)$$

$$\text{và } k_1 > b(r + 1).$$

Ta chọn $$k = k_i$$. Khi đó, $$\left\lfloor \dfrac{a^{t_i}}{bk_i} \right\rfloor = d$$ với mọi $$i \ge 1$$ (do $$k_i \ge k_1 > b(r + 1) > r_i + br$$).

Nếu $$\exists i \in \mathbb{N}^*$$ sao cho $$br + r_i = 0$$ thì khi đó $$r = r_i = 0$$.

Từ (1) suy ra $$a^{t_i} = dk_i b$$ nên $$d \mid a^{t_i} \Rightarrow s \mid a^{t_i}$$ mà $$s \equiv 1 \pmod{ac}$$ nên $$\gcd(s, a) = 1$$, là điều vô lý. Vì thế, $$b(r + 1) > br + r_i > 0$$ với mọi $$i \ge 1$$, nên với mọi số nguyên tố $$q$$ mà $$q \mid \gcd(a^{t_i}, k_i b)$$ thì tồn tại một số tự nhiên $$n_q$$ mà $$v_q(br + r_i) \le n_q$$ với mọi $$i \ge 1$$.

Mặt khác ta có:

$$br + r_i = a^{t_i} - dk_i b,$$

nên $$n_q \ge v_q(br + r_i) = v_q(a^{t_i} - dk_i b)$$.

Ta lại có

$$n_q \ge v_q(a^{t_i} - dk_i b) \ge \min\{v_q(a^{t_i}), v_q(dk_i b)\}.$$

Khi cho $$i \to +\infty$$ thì $$v_q(a^{t_i}) \to +\infty$$, mà tập số nguyên tố $$q$$ là hữu hạn (thực chất là tập con của tập các ước nguyên tố của $$a$$, là một tập hữu hạn) nên tập các số $$n_q$$ là hữu hạn. Suy ra $$v_q(dk_i b)$$ sẽ bị chặn bởi một số tự nhiên $$m_q$$, có nghĩa là

$$v_q(k_i b) \le v_q(dk_i b) \le m_q \quad \forall i \ge 1$$

với một số $$q$$ cố định.

Nên $$\lim_{i \to +\infty} (v_q(a^{t_i}) - v_q(k_i b)) = +\infty$$ với một $$q$$ cố định tùy ý là ước của $$a$$.

Suy ra $$\exists i_0 \in \mathbb{N}^*$$ sao cho $$\forall i \ge i_0$$ và $$\forall q$$ là ước của $$a$$ thì $$v_q(a^{t_i}) - v_q(k_i b) > c$$.

Nhận xét được chứng minh.

Quay trở lại bài toán, từ nhận xét ta đã có cặp số nguyên dương $$(s, t)$$ mà $$\left\lfloor \dfrac{a^t}{bs} \right\rfloor = d$$ và $$v_q(a^t) > v_q(bs) + c$$ với mọi $$q$$ nguyên tố, $$q \mid \gcd(a^t, bs)$$. $$\quad (2)$$

Từ Kết quả 1, ta có: tồn tại vô hạn $$k \in \mathbb{N}^*$$ sao cho:

$$sa^k - k \equiv t \pmod{\varphi(bs) \cdot \varphi(c^{bs+c})};$$

suy ra:

$$sa^k = u \cdot \varphi(bs) \cdot \varphi(c^{bs+c}) + t + k \quad (u \in \mathbb{N}^*).$$

Chọn $$n = a^k s$$ ta có:

$$\left\lfloor \frac{a^n}{bn} \right\rfloor = \left\lfloor \frac{a^{a^k s - k}}{bs} \right\rfloor = \left\lfloor \frac{\left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right) a^t + a^t}{bs} \right\rfloor.$$

Gọi $$p$$ là một ước nguyên tố bất kì của $$c$$.

Từ (2) suy ra:

$$\text{nếu } p \mid a \text{ thì } v_p(a^t) - v_p(bs) > c. \quad (3)$$

Còn nếu $$p \nmid a$$ thì theo định lý Euler ta có:

$$p^{bs+c} \mid \left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right).$$

Do đó

$$v_p\left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right) \ge bs + c \ge v_p(bs) + v_p(c);$$

suy ra

$$v_p\left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right) - v_p(bs) \ge v_p(c). \quad (4)$$

Và từ (2) cùng với định lý Euler, ta có

$$\frac{\left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right) a^t}{bs} = A$$

là một số nguyên dương.

Kết hợp với (3) và (4) thì ta có $$v_p(A) \ge v_p(c)$$ với mọi $$p$$ là một ước nguyên tố của $$c$$, nên $$c \mid A$$.

$$\left\lfloor \frac{a^n}{bn} \right\rfloor = \left\lfloor \frac{\left(a^{u \cdot \varphi(bs) \cdot \varphi(c^{bs+c})} - 1\right) a^t + a^t}{bs} \right\rfloor = A + \left\lfloor \frac{a^t}{bs} \right\rfloor = A + d.$$

Ta có $$A + d \equiv 0 + x \equiv x \pmod{c}$$ nên

$$\left\lfloor \frac{a^n}{bn} \right\rfloor \equiv x \pmod{c}.$$

Do có vô hạn $$n$$ như vậy, theo Kết quả 1, nên bài toán được chứng minh.

Trong Bài toán 4, lấy $$b = 1, x = 1$$, và $$c = 2$$, ta thu được bài N4 trong IMO 2014 Short List.

**Tài liệu tham khảo:**

1. The Art of Problem Solving. https://artofproblemsolving.com
2. The IMO Compendium. https://www.imomath.com
3. *Number Theory: Concepts and Problems* by Titu Andreescu, Gabriel Dospinescu and Oleg Mushkarov.
4. Komal Magazine.
