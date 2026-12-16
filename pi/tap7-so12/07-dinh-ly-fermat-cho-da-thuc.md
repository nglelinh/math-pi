---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "07-dinh-ly-fermat-cho-da-thuc"
section: "Học cùng Pi"
title: "Định lý Fermat cho đa thức"
author: "Trần Minh Đức & Lưu Bá Thắng"
pages: "26–29"
lang: vi
permalink: /pi/tap7-so12/07-dinh-ly-fermat-cho-da-thuc/
---

## 1. Giới thiệu

Định lý Fermat lớn cho số nguyên ($$a^n + b^n = c^n$$ không có nghiệm nguyên khác $$0$$ khi $$n \ge 3$$) phải mất hơn 350 năm mới được Andrew Wiles chứng minh (1995). Thú vị thay, phiên bản tương tự cho **đa thức** — không tồn tại ba đa thức $$f(x), g(x), h(x)$$ khác hằng (ít nhất một đa thức khác hằng), đôi một không có nghiệm phức chung, thỏa mãn $$f(x)^n + g(x)^n = h(x)^n$$ với $$n \ge 3$$ — lại có thể chứng minh hoàn toàn sơ cấp bằng công cụ toán phổ thông nhờ **Định lý Mason–Stothers** (chứng minh ngắn gọn của N. Snyder, năm 2000).

## 2. Định lý Mason–Stothers

Ký hiệu $$n_0(f)$$ là số nghiệm phức phân biệt của đa thức $$f(x)$$, và $$(f, f')$$ là ước chung lớn nhất của $$f(x)$$ và đạo hàm $$f'(x)$$.

**Bổ đề 1.** *Cho $$f(x)$$ là đa thức khác hằng (hoặc khác $$0$$). Khi đó*

$$\deg(f) \le \deg(f, f') + n_0(f).$$

*Chứng minh.* Phân tích $$f(x) = a (x - \alpha_1)^{d_1} \cdots (x - \alpha_m)^{d_m}$$ với $$\alpha_1, \dots, \alpha_m$$ là $$m = n_0(f)$$ nghiệm phức phân biệt và $$d_1 + \dots + d_m = \deg(f)$$. Theo công thức đạo hàm, $$(x - \alpha_i)^{d_i - 1}$$ là ước chung của $$f$$ và $$f'$$, suy ra

$$\sum_{i=1}^{m} (d_i - 1) = \deg(f) - n_0(f) \le \deg(f, f'). \quad \blacksquare$$

**Định lý 1 (Mason–Stothers, 1981/1984).** *Cho $$a(x), b(x), c(x)$$ là các đa thức khác $$0$$ (ít nhất một đa thức khác hằng), đôi một không có nghiệm phức chung và thỏa mãn $$a(x) + b(x) = c(x)$$. Khi đó:*

$$\max\{\deg(a), \deg(b), \deg(c)\} \le n_0(abc) - 1.$$

*Chứng minh (N. Snyder, 2000).* Từ $$a + b = c$$ và đạo hàm $$a' + b' = c'$$, nhân hai phương trình thích hợp rồi trừ vế với vế ta được:

$$a' b - a b' = c' b - c b' = a' c - a c'.$$

Suy ra $$(a, a'), \; (b, b'), \; (c, c')$$ đều là ước của $$a' b - a b'$$. Vì $$a, b, c$$ đôi một nguyên tố cùng nhau nên $$(a, a')(b, b')(c, c') \mid (a' b - a b')$$. Hơn nữa $$a' b - a b' \neq 0$$ (nếu bằng $$0$$ thì $$(a/b)' = 0$$, mâu thuẫn tính nguyên tố cùng nhau và không đồng thời là hằng số). Do đó:

$$\deg(a, a') + \deg(b, b') + \deg(c, c') \le \deg(a' b - a b') \le \deg(a) + \deg(b) - 1.$$

Chuyển vế và cộng $$\deg(c)$$ vào hai vế, kết hợp Bổ đề 1 cho $$a, b, c$$:

$$\deg(c) \le \bigl[\deg(a) - \deg(a, a')\bigr] + \bigl[\deg(b) - \deg(b, b')\bigr] + \bigl[\deg(c) - \deg(c, c')\bigr] - 1 \le n_0(a) + n_0(b) + n_0(c) - 1 = n_0(abc) - 1.$$

Tương tự cho $$\deg(a)$$ và $$\deg(b)$$. $$\blacksquare$$

## 3. Định lý Davenport và Định lý Fermat cho đa thức

**Định lý 2 (Davenport, 1965).** *Cho $$f(x), g(x)$$ là các đa thức khác hằng, không có nghiệm phức chung, và $$h(x) = f(x)^3 - g(x)^2 \neq 0$$. Khi đó*

$$\deg(f) \le 2\deg(h) - 2.$$

*Chứng minh.* Áp dụng Định lý Mason–Stothers cho $$g^2 + h = f^3$$:
$$3\deg(f) \le n_0(g^2 h f^3) - 1 = n_0(ghf) - 1 \le \deg(g) + \deg(h) + \deg(f) - 1,$$
và tương tự $$2\deg(g) \le \deg(g) + \deg(h) + \deg(f) - 1$$. Cộng hai bất đẳng thức này lại cho $$2\deg(f) + \deg(g) \le \deg(f) + \deg(g) + 2\deg(h) - 2$$, rút gọn được $$\deg(f) \le 2\deg(h) - 2$$. $$\blacksquare$$

*Hệ quả 1.* Không tồn tại hai đa thức khác hằng $$f, g$$ sao cho $$f^3 - g^2$$ là đa thức hằng khác $$0$$.

**Định lý 3 (Định lý Fermat cho đa thức).** *Với mọi số nguyên $$n \ge 3$$, không tồn tại ba đa thức $$f, g, h$$ (ít nhất một đa thức khác hằng, đôi một không có nghiệm phức chung) thỏa mãn $$f^n + g^n = h^n$$.*

*Chứng minh.* Giả sử ngược lại. Áp dụng Định lý Mason–Stothers cho $$f^n + g^n = h^n$$:

$$\max\{\deg(f^n), \deg(g^n), \deg(h^n)\} \le n_0(f^n g^n h^n) - 1 = n_0(fgh) - 1 \le \deg(f) + \deg(g) + \deg(h) - 1.$$

Đặt $$d = \deg(f) + \deg(g) + \deg(h) \ge 1$$. Do $$\frac{n}{3} d = \frac{1}{3}(\deg(f^n) + \deg(g^n) + \deg(h^n)) \le \max\{\deg(f^n), \deg(g^n), \deg(h^n)\} \le d - 1$$, ta suy ra:

$$\frac{n}{3} d \le d - 1 < d \implies n < 3,$$

mâu thuẫn với $$n \ge 3$$! $$\blacksquare$$

## 4. Mở rộng phương trình $$f^m + g^n = h^p$$

**Định lý 4.** *Với các số nguyên dương $$m \le n \le p$$, phương trình $$f(x)^m + g(x)^n = h(x)^p$$ có nghiệm đa thức hệ số phức đôi một nguyên tố cùng nhau (ít nhất một đa thức khác hằng) khi và chỉ khi $$(m, n, p)$$ thuộc một trong các dạng:*

$$(1, a, b) \; (a, b \ge 1), \quad (2, 2, a) \; (a \ge 2), \quad (2, 3, 3), \quad (2, 3, 4), \quad (2, 3, 5).$$

*Ý tưởng chứng minh.* Khi $$m \ge 2$$, đặt $$a = \deg(f), b = \deg(g), c = \deg(h)$$. Định lý Mason–Stothers cho $$ma, nb, pc \le a + b + c - 1$$. Cộng lại suy ra $$m(a+b+c) \le 3(a+b+c) - 3 \implies m = 2$$. Tiếp tục rút $$a \le b + c - 1$$ và cộng tương tự suy ra $$n \in \{2, 3\}$$. Khi $$n = 3$$, suy ra $$b \le 2c - 2, \; a \le 3c - 3$$ và $$pc \le 6c - 6 \implies p \in \{3, 4, 5\}$$. Ngược lại, bài viết chỉ ra tường minh các bộ đa thức nghiệm cho từng trường hợp $$(2, 2, p), (2, 3, 3), (2, 3, 4)$$ và $$(2, 3, 5)$$.
