---
layout: pi_article
issue_slug: "tap5-so01-02"
volume: 5
issue: "1-2"
year: 2021
slug: "07-bai-toan-hinh-vuong-don-vi"
section: "Học cùng Pi"
title: "Bài toán hình vuông đơn vị"
author: "Lê Khánh Huy, Nguyễn Xuân Thọ"
pages: "50–53"
lang: vi
permalink: /pi/tap5-so01-02/07-bai-toan-hinh-vuong-don-vi/
---

*Lê Khánh Huy (Sinh viên trường Đại học Sư phạm Tp Hồ Chí Minh), Nguyễn Xuân Thọ (Đại học Bách khoa Hà Nội).*

Bài toán hình vuông đơn vị được phát biểu như sau:

*Không tồn tại một điểm trong mặt phẳng mà khoảng cách đến mỗi đỉnh của một hình vuông đơn vị cho trước là các số hữu tỉ.*

Theo hiểu biết của chúng tôi, đây vẫn là một bài toán mở (xem Guy [1, D19, trang 283 – 287]). Tuy nhiên, một số trường hợp đặc biệt của bài toán này lại có lời giải rất sơ cấp. Trong bài viết nhỏ này, chúng tôi sẽ trình bày một vài trường hợp như vậy.

**Mệnh đề 1.** *Trong mặt phẳng cho một hình vuông có cạnh bằng $$1$$. Không tồn tại một điểm nằm trên một đường thẳng chứa một cạnh của hình vuông đơn vị sao cho khoảng cách từ điểm đó đến mỗi đỉnh của hình vuông đã cho là một số hữu tỉ.*

Ta bắt đầu với kết quả sau đây.

**Bổ đề 1.** *Hệ phương trình sau không có nghiệm nguyên dương:*

$$\begin{cases} x^2 - y^2 = 2ab, \\ xy = a^2 + b^2. \end{cases} \tag{1}$$

*Chứng minh.* Giả sử hệ $$(1)$$ có nghiệm nguyên dương. Trong các nghiệm này, ta chọn nghiệm $$(x, y, a, b)$$ sao cho $$x$$ nhỏ nhất. Khi đó hiển nhiên $$\gcd(x, y, a, b) = 1$$. Một mặt, phương trình đầu tiên cho thấy $$x, y$$ có cùng tính chẵn lẻ. Mặt khác, nếu $$x, y$$ là các số chẵn thì phương trình thứ hai cho thấy $$a^2 + b^2$$ chia hết cho $$4$$. Mà mỗi số $$a^2, b^2$$ chia hết cho $$4$$ hoặc chia $$4$$ dư $$1$$ tùy thuộc vào tính chẵn lẻ của chúng nên ta phải có $$a, b$$ là các số chẵn. Điều này mâu thuẫn với việc các số $$x, y, a, b$$ nguyên tố cùng nhau.

Suy ra $$x, y$$ là các số lẻ. Phương trình hai cho thấy $$a^2 + b^2$$ là một số lẻ, vì thế $$a, b$$ khác tính chẵn lẻ. Do vai trò của $$a, b$$ là như nhau, ta sẽ giả sử $$a$$ chẵn còn $$b$$ lẻ.

Vì $$x, y$$ là các số lẻ, ta có thể tìm được các số nguyên $$X, Y$$ dương để $$x = X + Y$$ và $$y = X - Y$$. Khi đó

$$\begin{cases} 2XY = ab, \\ X^2 - Y^2 = a^2 + b^2. \end{cases}$$

Do $$a$$ là số chẵn, phương trình đầu có thể được viết lại thành $$XY = \frac{a}{2} \cdot b$$. Ta suy ra tồn tại $$m, n, p, q \in \mathbb{Z}^+$$ thỏa mãn

$$X = mp, \quad Y = nq,$$

$$a = 2mn, \quad b = pq.$$

(Chẳng hạn, ta có thể chọn $$m = \gcd\left(\frac{a}{2}, X\right)$$, $$n = \frac{a}{2m}$$, $$p = \frac{X}{m}$$, khi đó $$n \mid Y$$ và $$p \mid b$$ do đó ta có thể đặt $$q = \frac{Y}{n} = \frac{b}{p}$$.) Vì $$X^2 - Y^2 = a^2 + b^2$$ nên

$$m^2 p^2 - n^2 q^2 = 4m^2 n^2 + p^2 q^2,$$

hay

$$m^2(p^2 - 4n^2) = q^2(p^2 + n^2).$$

Do $$\gcd(x, y, m, n) = 1$$ nên $$\gcd(m, q) = \gcd(n, p) = 1$$. Suy ra tồn tại $$k \in \mathbb{Z}$$ sao cho

$$p^2 - 4n^2 = kq^2,$$

$$p^2 + n^2 = km^2.$$

Do đó $$k = 1$$ hoặc $$k = 5$$. Ta sẽ xét từng trường hợp một.

**Trường hợp 1:** $$k = 1$$. Khi đó

$$p^2 - 4n^2 = q^2,$$

$$p^2 + n^2 = m^2.$$

Nếu $$2 \mid p$$ thì $$2 \mid q$$. Suy ra $$2 \mid \gcd(X, Y, a, b)$$, mâu thuẫn. Vậy $$2 \nmid p$$. Suy ra $$2 \mid n$$. Do đó tồn tại $$A, B, C, D \in \mathbb{Z}^+$$ sao cho

$$p = A^2 - B^2, \quad n = 2AB, \quad m = A^2 + B^2,$$

$$p = C^2 + D^2, \quad 2n = 2CD, \quad q = C^2 - D^2.$$

Suy ra

$$A^2 - B^2 = C^2 + D^2,$$

$$2AB = CD.$$

Đặt $$x_1 = A + B$$, $$y_1 = A - B$$, $$a_1 = C$$, $$b_1 = D$$. Thì

$$x_1 y_1 = a_1^2 + b_1^2,$$

$$x_1^2 - y_1^2 = 2a_1 b_1.$$

Suy ra $$(x_1, y_1, a_1, b_1)$$ là một nghiệm nguyên dương khác của $$(1)$$. Mặt khác

$$0 < x_1 = A + B \le A^2 + B^2 = m < mn + pq = x.$$

Nên ta có điều mâu thuẫn.

**Trường hợp 2:** $$k = 5$$. Thì

$$p^2 - 4n^2 = 5q^2,$$

$$p^2 + n^2 = 5m^2.$$

Suy ra

$$n^2 = m^2 - q^2,$$

$$p^2 = 4m^2 + q^2.$$

Nếu $$2 \mid q$$ thì $$2 \mid p$$. Suy ra $$2 \mid \gcd(X, Y, a, b)$$, mâu thuẫn. Vậy $$2 \nmid q$$. Suy ra $$2 \nmid p$$. Ta có

$$4m^2 = p^2 - q^2 \equiv 0 \pmod{8}.$$

Suy ra $$2 \mid m$$. Do đó

$$n^2 + q^2 = m^2 \equiv 0 \pmod{4}.$$

Suy ra

$$n \equiv q \equiv 0 \pmod{2},$$

một điều mâu thuẫn. Vậy Bổ đề 1 được chứng minh.

*Chứng minh mệnh đề 1.* Giả sử tồn tại một điểm nằm trên đường thẳng chứa cạnh của hình vuông đơn vị có khoảng cách hữu tỷ đến mỗi đỉnh của hình vuông. Không mất tổng quát, ta xét hình vẽ sau:

![Hình minh họa Mệnh đề 1: Điểm E trên đường thẳng AB](/public/pi/tap5-so01-02/figures/unit-square-prop1.svg)

Hình vuông $$ABCD$$ có độ dài cạnh $$1$$, và $$E$$ là một điểm nằm trên đường thẳng $$AB$$ với $$AE = \lvert x \rvert$$, $$x \in \mathbb{Q}$$. Lưu ý rằng $$x$$ có thể nhận giá trị âm hoặc dương. Khi đó hệ

$$\begin{cases} x^2 + 1 = r^2, \\ (1 - x)^2 + 1 = s^2, \end{cases} \tag{2}$$

có nghiệm hữu tỷ $$(x, r, s)$$. Suy ra

$$\frac{x^2 - 2x + 2}{x^2 + 1} = t^2,$$

với $$t = \frac{r}{s}$$. Suy ra

$$(t^2 - 1)x^2 + 2x + t^2 - 2 = 0.$$

Vì $$x$$ là số hữu tỷ, nên $$1 - (t^2 - 1)(t^2 - 2)$$ là bình phương của một số hữu tỉ. Đặt

$$1 - (t^2 - 1)(t^2 - 2) = u^2,$$

với $$u \in \mathbb{Q}$$. Thì

$$-t^4 + 3t^2 - 1 = u^2.$$

Dễ thấy $$t \ne 0$$. Đặt $$\lvert t \rvert = \frac{X}{Y}$$, $$Z = \lvert u \rvert Y^2$$, với $$X, Y \in \mathbb{Z}^+$$. Thì

$$X^4 - 3X^2 Y^2 + Y^4 + Z^2 = 0,$$

Do $$X, Y \in \mathbb{Z}$$ nên $$Z^2 \in \mathbb{Z}$$. Suy ra $$Z \in \mathbb{Z}$$. Do vậy $$X, Y, Z \in \mathbb{Z}^+$$. Bây giờ

$$(X^2 - Y^2)^2 + Z^2 = (XY)^2. \tag{3}$$

Trong $$(3)$$, ta có thể giả sử $$X \ge Y$$ và $$\gcd(X, Y) = 1$$. Suy ra $$\gcd(X, Y, Z) = 1$$. Nếu $$2 \mid X$$ thì

$$0 \equiv Y^4 + Z^2 \pmod{4}.$$

Suy ra $$2 \mid Y$$ và $$2 \mid Z$$, nên $$2 \mid \gcd(X, Y)$$, trái với giả thiết của chúng ta. Vậy $$2 \nmid X$$. Tương tự, $$2 \nmid Y$$. Suy ra $$4 \mid X^2 - Y^2$$. Do đó $$(3)$$ có nghiệm

$$X^2 - Y^2 = 2mn, \quad Z = m^2 - n^2, \quad XY = m^2 + n^2,$$

trong đó $$m, n \in \mathbb{Z}^+$$ và $$\gcd(m, n) = 1$$. Suy ra $$(X, Y, m, n)$$ là một nghiệm nguyên dương của hệ $$(1)$$, mâu thuẫn với Bổ đề 1. Suy ra hệ $$(2)$$ không có nghiệm hữu tỷ. Phép chứng minh hoàn tất.

---

**Mệnh đề 2.** *Không tồn tại một điểm nằm trên một trục đối xứng của hình vuông đơn vị có khoảng cách hữu tỷ đến mỗi đỉnh của hình vuông.*

Một hình vuông có bốn trục đối xứng bao gồm hai đường chéo chính, một trục đối xứng ngang, và một trục đối xứng đứng. Đường chéo chính của hình vuông đơn vị có độ dài là $$\sqrt{2}$$, một số vô tỷ, nên một điểm bất kỳ nằm trên đường thẳng chứa đường chéo chính không thể có khoảng cách hữu tỷ tới bốn đỉnh của hình vuông. Do đó ta chỉ cần xét bài toán với trục đối xứng ngang hoặc đứng. Không mất tổng quát, ta xét trục đối xứng đứng.

Ta có bổ đề Fermat quen thuộc sau đây:

**Bổ đề 2.** *Giả sử $$x, y, z$$ là các số hữu tỷ sao cho*

$$x^4 - y^4 = z^2 \tag{4}$$

*thì $$xyz = 0$$.*

*Chứng minh.* Giả sử $$x, y, z$$ là các số hữu tỷ thỏa mãn $$(4)$$. Đặt $$x = \frac{x_1}{d}$$, $$y = \frac{y_1}{d}$$, $$z_1 = d^2 z$$, trong đó $$x_1, y_1, d \in \mathbb{Z}$$. Khi đó

$$x_1^4 - y_1^4 = z_1^2.$$

Do $$x_1, y_1 \in \mathbb{Z}$$, ta có $$z_1^2 \in \mathbb{Z}$$, suy ra $$z_1 \in \mathbb{Z}$$. Vậy $$(x_1, y_1, z_1)$$ là một nghiệm nguyên của $$(4)$$. Rõ ràng $$x_1 y_1 z_1 = 0$$ suy ra $$xyz = 0$$. Nên ta chỉ cần chứng minh Bổ đề 2 trong trường hợp $$x, y, z$$ là các số nguyên. Nếu $$xyz \ne 0$$, thì ta có thể giả sử $$x, y, z \in \mathbb{Z}^+$$. Trong các nghiệm nguyên dương của $$(4)$$, ta chọn nghiệm $$(X, Y, Z)$$ với $$X$$ nhỏ nhất. Vì $$X^4 = Y^4 + Z^2$$ và $$X$$ là nhỏ nhất, ta có $$\gcd(X, Y, Z) = 1$$. Do đó $$2 \nmid X$$. Suy ra

$$X^2 = a^2 + b^2, \quad Y^2 = a^2 - b^2, \quad Z = 2ab \tag{5}$$

hoặc

$$X^2 = a^2 + b^2, \quad Y^2 = 2ab, \quad Z = a^2 - b^2 \tag{6}$$

trong đó $$a, b \in \mathbb{Z}^+$$ thỏa mãn $$\gcd(a, b) = 1$$. Từ $$(5)$$, ta lại có

$$(XY)^2 = a^4 - b^4.$$

Ta có $$X^2 = a^2 + b^2$$ nên $$a \le X$$. Mặt khác, $$b \ne 0$$ nên $$a < X$$, mâu thuẫn với tính nhỏ nhất của $$X$$.

Từ $$(6)$$, tồn tại $$p, q \in \mathbb{Z}^+$$ sao cho

$$Y = 2pq, \quad a = 2p^2, \quad b = q^2.$$

Suy ra

$$X^2 = 4p^4 + q^4.$$

Do đó

$$(X^2 - q^2)(X^2 + q^2) = 4p^4.$$

Vì $$\gcd(X, Y) = 1$$, ta có $$\gcd(a, b) = 1$$. Suy ra $$\gcd(2p, q) = 1$$. Nên $$X, q$$ lẻ. Vì vậy

$$X^2 - q^2 = 2u^4, \quad X^2 + q^2 = 2v^4,$$

trong đó $$u, v \in \mathbb{Z}^+$$. Suy ra

$$X^2 = u^4 + v^4, \quad q^2 = v^4 - u^4.$$

Vậy

$$(Xq)^2 = (v^2)^4 - (u^2)^4.$$

Chú ý rằng $$2v^2 \le 2v^4 = X^2 + q^2 < 2X^2$$. Suy ra $$v < X$$, mâu thuẫn với tính nhỏ nhất của $$X$$. Vậy $$xyz = 0$$.

*Chứng minh Mệnh đề 2.* Thay vì xét hình vuông đơn vị, ta xét hình vuông có cạnh là $$2$$ (điều này không làm ảnh hưởng đến kết luận của bài toán). Ta xét hình vẽ sau đây:

![Hình minh họa Mệnh đề 2: Điểm G trên trục đối xứng EF](/public/pi/tap5-so01-02/figures/unit-square-prop2.svg)

Hình vuông $$ABCD$$ có cạnh là $$2$$, $$G$$ là một điểm nằm trên đường thẳng $$EF$$, với $$EG = \lvert x \rvert$$, $$AE = BF = 1$$, $$x \in \mathbb{Q}$$. Giả sử $$GA, GB$$ là các số hữu tỷ. Khi đó hệ

$$\begin{cases} x^2 + 1 = u^2, \\ (2 - x)^2 + 1 = v^2 \end{cases} \tag{7}$$

có nghiệm hữu tỷ $$(x, u, v)$$. Suy ra

$$\frac{x^2 - 4x + 5}{x^2 + 1} = t^2, \tag{8}$$

với $$t = \frac{v}{u} \in \mathbb{Q}$$. Nên

$$(t^2 - 1)x^2 + 4x + t^2 - 5 = 0.$$

Vì $$x$$ là một số hữu tỷ nên $$4 - (t^2 - 1)(t^2 - 5)$$ là bình phương một số hữu tỷ. Đặt $$4 - (t^2 - 1)(t^2 - 5) = s^2$$, với $$s \in \mathbb{Q}$$. Thì

$$-(t^4 - 6t^2 + 1) = s^2. \tag{9}$$

Chú ý đẳng thức sau:

$$(t^4 - 6t^2 + 1)^2 + \big(4t(t^2 - 1)\big)^2 = (t^2 + 1)^4.$$

Suy ra

$$(t^2 + 1)^4 - s^4 = \big(4t(t^2 - 1)\big)^2.$$

Do đó $$\big(t^2 + 1, s, 4t(t^2 - 1)\big)$$ là một nghiệm hữu tỷ của $$(4)$$. Suy ra $$s = 0$$ hoặc $$t = 0$$ hoặc $$t^2 - 1 = 0$$. Nếu $$s = 0$$ thì $$(9)$$ cho ta $$t^4 - 6t^2 + 1 = 0$$, không xảy ra vì $$t \in \mathbb{Q}$$. Nếu $$t = 0$$, thì $$(8)$$ cho ta $$s^2 = -1$$, không xảy ra. Nếu $$t^2 = 1$$ thì $$(8)$$ cho ta $$x = 1$$. Suy ra $$(7)$$ cho ta $$u^2 = 2$$, không xảy ra vì $$u \in \mathbb{Q}$$. Suy ra hệ $$(7)$$ không có nghiệm hữu tỷ, mâu thuẫn. Phép chứng minh hoàn tất.

**Tài liệu**
- [1] R. K. Guy, *Unsolved Problems in Number Theory*, 3rd ed, Springer–Verlag (2004).
