---
layout: pi_article
issue_slug: "tap3-so03"
volume: 3
issue: 3
year: 2019
slug: "05-tim-toi-xung-quanh-mot-bai-toan-thi-olympic-brazil-2005"
section: "Diễn đàn dạy và học Toán"
title: "Tìm tòi xung quanh một bài toán thi Olympic Toán học của Brazil năm 2005"
author: "Lê Đức Hiếu"
pages: "44–47"
lang: vi
permalink: /pi/tap3-so03/05-tim-toi-xung-quanh-mot-bai-toan-thi-olympic-brazil-2005/
---

*LTS. Tạp chí Pi nhiệt liệt hoan nghênh bạn Lê Đức Hiếu, học sinh lớp 11T1, trường THPT chuyên Hà Nội – Amsterdam, Thành phố Hà Nội, đã đăng đàn để trao đổi, chia sẻ một số kết quả thu được trong quá trình học tập theo phương pháp chủ động, tích cực, sáng tạo. Do khuôn khổ của Tạp chí có hạn, chúng tôi đăng tải những chia sẻ của bạn Hiếu trong hai số Tạp chí, số này và số liền sau của số này. Dưới đây là phần đầu bài viết của bạn Lê Đức Hiếu.*

Trước hết, tôi xin phép nhắc lại, không chứng minh, một kết quả quen thuộc về số mũ trong phân tích chuẩn của số nguyên dương $$n > 1$$, sẽ được sử dụng trong bài viết này. Đó là **Bổ đề LTE** (*Lifting The Exponent Lemma*; tiếng Việt: Bổ đề nâng — BBT).

## Bổ đề LTE

Với $$n$$ là một số nguyên dương, và $$p$$ là một ước nguyên tố của $$n$$, ta kí hiệu $$v_p(n)$$ là số mũ của $$p$$ trong phân tích chuẩn của $$n$$.

1/ Cho $$a, b$$ là các số nguyên dương, $$a > b$$. Khi đó, với $$p$$ là một số nguyên tố lẻ, thỏa mãn $$p \mid a - b$$ và $$p \nmid ab$$, ta có:
$$v_p(a^n - b^n) = v_p(a - b) + v_p(n),$$
với mọi số nguyên dương $$n$$.

2/ Cho $$a, b$$ là hai số nguyên dương lẻ, $$a > b$$. Khi đó:
- Với mọi số nguyên dương chẵn $$n$$, ta có:
$$v_2(a^n - b^n) = v_2\left(\frac{a^2 - b^2}{2}\right) + v_2(n);$$
- Với mọi số nguyên dương lẻ $$n$$, ta có:
$$v_2(a^n - b^n) = v_2(a - b).$$

---

Trong phần dưới đây, tôi sẽ trình bày những tìm tòi của mình xung quanh bài toán số 6 trong Đề thi Olympic Toán học Brazil năm 2005.

## Bài toán 1 (Bài 6, Đề thi Brazil MO, 2005)

Cho $$a, c \in \mathbb{N}^*$$. Chứng minh rằng, với mọi $$b \in \mathbb{Z}$$, tồn tại $$x \in \mathbb{N}^*$$ sao cho:
$$a^x + x \equiv b \pmod{c}.$$

*(Trước Olympic Toán học năm 2005 của Brazil, bài toán trên đã được đề cập trong bài báo "An Interesting Problem in Number Theory" của tác giả Gergely Zábrádi, công bố trên Tạp chí Komal năm 1998.)*

**Lời giải.** Trong lời giải này, ta kí hiệu ước số chung lớn nhất của hai số nguyên dương $$m, n$$ bởi $$\gcd(m, n)$$. Ta chứng minh mệnh đề mạnh hơn sau đây bằng phương pháp quy nạp theo $$c \in \mathbb{N}^*$$:

**Mệnh đề.** *Với mọi $$a, c \in \mathbb{N}^*$$ và với mọi $$b \in \mathbb{Z}$$, tồn tại vô hạn số $$x \in \mathbb{N}^*$$ sao cho:*
$$a^x + x \equiv b \pmod{c}.$$

*Chứng minh.* Xét $$a \in \mathbb{N}^*$$ và $$b \in \mathbb{Z}$$ tùy ý. Ta chứng minh khẳng định đúng với mọi $$c \in \mathbb{N}^*$$ bằng quy nạp theo $$c$$.
- Với $$c = 1$$, khẳng định hiển nhiên đúng.
- Giả sử khẳng định đúng đến $$c = k - 1$$ ($$k \ge 2$$), ta chứng minh nó cũng đúng với $$c = k$$.

Do $$\varphi(k) < k$$ nên theo giả thiết quy nạp, tồn tại $$x_0 \in \mathbb{N}^*$$ sao cho:
$$a^{x_0} + x_0 \equiv b \pmod{\varphi(k)}, \qquad (1)$$
và
$$x_0 > \max_{p \mid \gcd(a, k)} v_p(k). \qquad (2)$$
Do (2), với mọi ước nguyên tố $$p$$ của $$\gcd(a, k)$$, ta có $$v_p(k) \le v_p(a^{x_0})$$. Mặt khác, theo định lý Euler, với $$d$$ là ước bất kì của $$k$$ mà $$\gcd(a, d) = 1$$, ta có $$d \mid (a^{\varphi(k)} - 1)^m$$ với mọi $$m \in \mathbb{N}^*$$. Suy ra $$k \mid a^{x_0}(a^{m\varphi(k)} - 1)$$, hay:
$$a^{m\varphi(k) + x_0} \equiv a^{x_0} \pmod{k} \quad \forall m \in \mathbb{N}^*.$$
Từ (1) suy ra tồn tại số nguyên $$N$$ sao cho:
$$a^{x_0} + x_0 - b = N \cdot \varphi(k). \qquad (3)$$
Với mỗi $$n > N$$, đặt $$x_n = x_0 + (nk - N)\varphi(k)$$. Khi đó từ (3) ta có:
$$a^{x_n} + x_n = a^{x_n} + x_0 + (nk - N)\varphi(k) \equiv a^{x_0} + x_0 - N\varphi(k) \equiv b \pmod{k}.$$
Hơn nữa $$x_n < x_{n+1}$$ với mọi $$n > N$$, nên tồn tại vô hạn số $$x \in \mathbb{N}^*$$ thỏa mãn $$a^x + x \equiv b \pmod{k}$$. Theo nguyên lý quy nạp, mệnh đề được chứng minh. $$\square$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được kết quả mở rộng sau:

**Kết quả 1.** *Cho $$s, a, c$$ là các số nguyên dương. Khi đó, với mọi số nguyên dương $$b$$, tồn tại vô hạn số $$x \in \mathbb{N}^*$$ sao cho:*
$$s a^x + x \equiv b \pmod{c}.$$

---

## Bài toán 2 (IMO 2005 Shortlist)

Cho $$a, b$$ là các số nguyên dương thỏa mãn
$$(a^n + n) \mid (b^n + n)$$
với mọi số nguyên dương $$n$$. Chứng minh rằng $$a = b$$.

**Lời giải.** Từ giả thiết hiển nhiên suy ra $$b \ge a$$. Giả sử phản chứng $$b > a$$.

Áp dụng giả thiết cho $$n = 1$$, ta được $$(a + 1) \mid (b + 1)$$, suy ra:
$$(a + 1) \mid (b - a). \qquad (1)$$
Xét một ước nguyên tố $$p$$ của $$a + 1$$ (tồn tại vì $$a + 1 \ge 2$$). Rõ ràng $$p \nmid a$$, và từ (1) ta có $$p \mid (b - a)$$ (2). Theo Bài toán 1, tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho:
$$p^{v_p(b - a) + 1} \mid (a^{n_0} + n_0). \qquad (3)$$
Do $$p \nmid a$$ nên $$p \nmid n_0$$. Áp dụng giả thiết cho $$n = n_0$$ ta có $$(a^{n_0} + n_0) \mid (b^{n_0} + n_0)$$ (4). Từ (3) và (4) suy ra:
$$p^{v_p(b - a) + 1} \mid (b^{n_0} - a^{n_0}) \implies v_p(b^{n_0} - a^{n_0}) \ge v_p(b - a) + 1. \qquad (5)$$
Vì $$p \mid (a + 1)$$ và $$(a + 1) \mid (b + 1)$$ nên $$p \mid (b + 1)$$, suy ra $$p \nmid b$$, tức $$p \nmid ab$$ (6). Từ (2) và (6), theo Bổ đề LTE (cả khi $$p$$ lẻ lẫn khi $$p = 2$$ vì $$p \nmid n_0$$ nên $$n_0$$ lẻ nếu $$p = 2$$):
$$v_p(b^{n_0} - a^{n_0}) = v_p(b - a) + v_p(n_0) = v_p(b - a),$$
mâu thuẫn với (5). Vậy $$a = b$$. $$\square$$

---

## Bài toán 3

Cho $$a, b, k$$ là các số nguyên dương thỏa mãn đồng thời các điều kiện sau:
1) $$k > 1$$;
2) Với mọi số nguyên dương $$n$$, tích $$(a^n + n)(b^n + n)$$ là một lũy thừa bậc $$k$$.

Chứng minh rằng $$a = b$$ và $$k = 2$$.

**Lời giải.** Xét hai trường hợp:

- **Trường hợp 1:** $$\gcd(a + 1, b + 1) = 1$$.
Áp dụng giả thiết cho $$n = 1$$, $$(a + 1)(b + 1)$$ là một lũy thừa bậc $$k$$. Do $$\gcd(a + 1, b + 1) = 1$$ nên tồn tại các số nguyên dương $$x, y > 1$$ nguyên tố cùng nhau sao cho $$a + 1 = x^k$$ và $$b + 1 = y^k$$, tức là $$a = x^k - 1$$ và $$b = y^k - 1$$. Theo giả thiết, với mọi $$n \in \mathbb{N}^*$$ tồn tại $$z_n \in \mathbb{N}^*$$ sao cho:
$$\bigl((x^k - 1)^n + n\bigr)\bigl((y^k - 1)^n + n\bigr) = z_n^k.$$
Giả sử $$x$$ có ước nguyên tố $$p > 2$$. Vì $$p \mid x$$ nên $$p^k \mid x^k$$, do đó $$x^k - 1 \equiv -1 \pmod{p^k}$$. Chọn $$n = 2p^{k-1} + 1$$, ta có:
$$(x^k - 1)^{2p^{k-1} + 1} + 2p^{k-1} + 1 \equiv -1 + 2p^{k-1} + 1 = 2p^{k-1} \pmod{p^k}.$$
Vì $$p > 2$$ nên $$v_p\bigl((x^k - 1)^{2p^{k-1} + 1} + 2p^{k-1} + 1\bigr) = k - 1$$. Do tích là lũy thừa bậc $$k$$ nên $$p \mid (y^k - 1)^{2p^{k-1} + 1} + 2p^{k-1} + 1$$, suy ra:
$$(y^k - 1)^{2p^{k-1} + 1} + 1 \equiv 0 \pmod{p}. \qquad (2)$$
Tương tự, với $$n = p^{k-1} + 1$$ (hoặc đổi vai trò / xét hiệu hai lũy thừa) ta thu được $$(y^k - 1)^{p^{k-1} + 1} + 1 \equiv 0 \pmod{p}$$. Suy ra $$(y^k - 1)^{p^{k-1}} \equiv 1 \pmod{p}$$, kết hợp với (2) cho $$y^k - 2 \equiv 0 \pmod{p}$$, tức $$y^k - 1 \equiv 1 \pmod{p}$$. Đối chiếu lại với (2) cho $$1 + 1 \equiv 0 \pmod{p}$$, vô lý vì $$p > 2$$.

Vậy $$x = 2^s$$ và tương tự $$y = 2^t$$ với $$s, t \in \mathbb{N}^*$$, mâu thuẫn với $$\gcd(x, y) = 1$$. Trường hợp 1 không thể xảy ra.

- **Trường hợp 2:** $$\gcd(a + 1, b + 1) > 1$$.
Xét một ước nguyên tố $$p$$ của $$\gcd(a + 1, b + 1)$$. Dễ thấy $$p \nmid a$$, $$p \nmid b$$ và $$p \mid (b - a)$$. Giả sử phản chứng $$a \neq b$$; không mất tính tổng quát giả sử $$a > b$$. Theo Bài toán 1, tồn tại $$n_0 \in \mathbb{N}^*$$ sao cho:
$$a^{n_0} + n_0 \equiv p^{(k-1)v_p(a - b) + 1} \pmod{p^{(k-1)v_p(a - b) + 2}}.$$
Suy ra:
$$v_p(a^{n_0} + n_0) = (k - 1)v_p(a - b) + 1. \qquad (5)$$
Do $$p \mid (a^{n_0} + n_0)$$ và $$p \nmid a^{n_0}$$ nên $$p \nmid n_0$$. Áp dụng Bổ đề LTE suy ra:
$$v_p\bigl((a^{n_0} + n_0) - (b^{n_0} + n_0)\bigr) = v_p(a^{n_0} - b^{n_0}) = v_p(a - b).$$
Kết hợp với (5) (vì $$k > 1$$ nên $$(k - 1)v_p(a - b) + 1 > v_p(a - b)$$), ta được:
$$v_p(b^{n_0} + n_0) = v_p(a - b).$$
Do đó:
$$v_p\bigl((a^{n_0} + n_0)(b^{n_0} + n_0)\bigr) = k v_p(a - b) + 1 \not\equiv 0 \pmod{k},$$
mâu thuẫn với giả thiết. Vậy $$a = b$$.

Cuối cùng, với $$a = b$$, xét số nguyên tố $$p$$ tùy ý. Theo Bài toán 1, tồn tại $$n_1 \in \mathbb{N}^*$$ sao cho $$a^{n_1} + n_1 \equiv p \pmod{p^2}$$, suy ra $$v_p(a^{n_1} + n_1) = 1$$. Khi đó $$c = (a^{n_1} + n_1)^2$$ là một lũy thừa bậc $$k$$, nên $$k \mid v_p(c) = 2$$. Vì $$k > 1$$ nên $$k = 2$$.

Vậy $$a = b$$ và $$k = 2$$. Bài toán 3 được giải trọn vẹn.

*(Còn tiếp)*
