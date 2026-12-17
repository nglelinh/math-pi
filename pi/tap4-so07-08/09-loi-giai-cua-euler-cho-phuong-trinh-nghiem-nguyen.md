---
layout: pi_article
issue_slug: "tap4-so07-08"
volume: 4
issue: "7-8"
year: 2020
slug: "loi-giai-cua-euler-cho-phuong-trinh-nghiem-nguyen"
section: "Học cùng Pi"
title: "Lời giải của Euler cho phương trình nghiệm nguyên y² = x³ + 1"
author: "Nguyễn Chu Gia Vượng"
pages: "40–43"
lang: vi
permalink: /pi/tap4-so07-08/loi-giai-cua-euler-cho-phuong-trinh-nghiem-nguyen/
---

*Viện Toán học Việt Nam.*

Để bổ sung cho bài viết [1], chúng tôi giới thiệu với độc giả định lý sau đây của Euler:

> **Theorema.** *Nullus cubus, ne quidem numeris fractis exceptis, unitate auctus quadratum efficere potest praeter unicum casum, quo cubus est 8.*
> *(Không có số lập phương nào cộng với một, ngay cả các lập phương của các số hữu tỷ, có thể tạo ra một số chính phương, ngoại trừ một trường hợp khi số lập phương là 8.)*

Ta có thể diễn giải lại kết quả trên dưới ngôn ngữ hiện đại như sau:

**Định lý 1 (Euler, 1738).** *Phương trình*

$$y^2 = x^3 + 1$$

*chỉ có các nghiệm hữu tỷ là $$(x, y) \in \{(0, \pm 1), (-1, 0), (2, \pm 3)\}$$.*

## Chứng minh bằng phương pháp xuống thang

Giả sử $$(x, y)$$ là một nghiệm hữu tỷ của phương trình đã cho. Đặt $$x' = x + 1$$. Thế thì $$x' \ge 0$$ và dấu bằng xảy ra khi và chỉ khi $$x = -1$$, trong trường hợp đó $$y = 0$$. Giả sử $$x' > 0$$ và đặt $$x' = \frac{a}{b}$$, với $$a, b$$ là các số nguyên dương, nguyên tố cùng nhau. Quy đồng mẫu số đẳng thức $$y^2 = \left(\frac{a}{b} - 1\right)^3 + 1$$, ta dễ dàng suy ra $$ab(a^2 - 3ab + 3b^2)$$ là một số chính phương.

Chú ý rằng nếu $$a = b$$ (tức $$(a, b) = (1, 1)$$) thì $$ab(a^2 - 3ab + 3b^2) = a^4$$ là số chính phương, ứng với nghiệm $$(x, y) = (0, \pm 1)$$. Tương tự, nếu $$a = 3b$$ (tức $$(a, b) = (3, 1)$$) thì $$ab(a^2 - 3ab + 3b^2) = (3b)^2$$ là số chính phương, ứng với nghiệm $$(x, y) = (2, \pm 3)$$. Ta chỉ cần chứng minh kết quả sau:

**Định lý 2.** *Cho $$a, b$$ là các số nguyên khác $$0$$ sao cho $$ab(a^2 - 3ab + 3b^2)$$ là một số chính phương. Khi đó $$a = b$$ hoặc $$a = 3b$$.*

*Chứng minh.* Giả sử $$(a, b)$$ là một cặp số nguyên khác $$0$$, $$a \ne b$$, $$a \ne 3b$$ sao cho $$ab(a^2 - 3ab + 3b^2)$$ là số chính phương. Không mất tổng quát, giả sử $$a > 0, b > 0$$ và $$\text{ƯCLN}(a, b) = 1$$. Nhận thấy $$\text{ƯCLN}(b, a^2 - 3ab + 3b^2) = 1$$ và $$\text{ƯCLN}(a, a^2 - 3ab + 3b^2) = \text{ƯCLN}(a, 3)$$ bằng $$1$$ hoặc $$3$$. Nếu $$3 \mid a$$ thì lấy $$(a', b') = \left(b, \frac{a}{3}\right)$$, ta được cặp nguyên dương nguyên tố cùng nhau thỏa mãn điều kiện tương tự và $$3 \nmid a'$$. Do đó có thể giả sử $$3 \nmid a$$. Tóm lại, ta chứng minh: nếu $$a, b \in \mathbb{N}^*$$, $$\text{ƯCLN}(a, b) = 1$$, $$3 \nmid a$$ và $$ab(a^2 - 3ab + 3b^2)$$ là số chính phương thì $$a = b = 1$$.

Giả sử $$(a, b) \ne (1, 1)$$. Ta xây dựng cặp $$(a', b')$$ thỏa mãn các điều kiện tương tự sao cho $$(a', b') < (a, b)$$ theo nghĩa $$\max(\lvert a'\rvert, \lvert b'\rvert) < \max(\lvert a\rvert, \lvert b\rvert)$$.

Do $$3 \nmid a$$ nên $$a, b, a^2 - 3ab + 3b^2$$ đôi một nguyên tố cùng nhau, vì thế cả ba đều là số chính phương. Đặt $$a^2 - 3ab + 3b^2 = u^2$$ ($$u > 0$$). Gọi $$m, n \in \mathbb{N}^*$$ nguyên tố cùng nhau sao cho $$\frac{m}{n} = \frac{a + u}{b}$$. Khi đó $$u = \frac{m}{n}b - a$$, thay vào $$a^2 - 3ab + 3b^2 = u^2$$ dẫn đến:

$$\frac{b}{a} = \frac{3n^2 - 2mn}{3n^2 - m^2}. \qquad (1)$$

Đặt $$d = \text{ƯCLN}(3n^2 - 2mn, 3n^2 - m^2)$$. Ta có $$d \mid \text{ƯCLN}(m^2, 3)$$, nên $$d = 1$$ nếu $$3 \nmid m$$ và $$d = 3$$ nếu $$3 \mid m$$.

### Trường hợp 1: $$3 \nmid m$$

Khi đó $$d = 1$$, nên $$a = -3n^2 + m^2$$ và $$b = -3n^2 + 2mn$$ đều là số chính phương. Đặt $$a = -3n^2 + m^2 = v^2$$ với $$v \in \mathbb{Z}$$ sao cho $$3 \nmid m - v$$ và $$\lvert v\rvert < m$$. Gọi $$a', b' \in \mathbb{N}^*$$ nguyên tố cùng nhau sao cho $$\frac{a'}{b'} = \frac{m - v}{n}$$. Ta có $$3 \nmid a'$$ và từ $$m^2 - 3n^2 = \left(m - \frac{a'}{b'}n\right)^2$$ suy ra:

$$\frac{m}{n} = \frac{3b'^2 + a'^2}{2a'b'}. \qquad (2)$$

Thay vào $$b = 2mn - 3n^2$$ ta được:

$$\frac{b}{n^2} = \frac{2m}{n} - 3 = \frac{a'b'(a'^2 - 3a'b' + 3b'^2)}{a'^2 b'^2}.$$

Do $$b$$ chính phương nên $$a'b'(a'^2 - 3a'b' + 3b'^2)$$ là số chính phương. Nếu $$a' = b'$$ hoặc $$a' = 3b'$$ thì $$(2)$$ cho $$m = 2n$$, suy ra $$a = b = 1$$ (mâu thuẫn). Từ $$(2)$$ tối giản và $$n \mid b$$, suy ra $$\max(a', b') \le n \le b$$. Dấu bằng chỉ xảy ra khi $$m = 2, n = 1$$, dẫn đến $$a = b = 1$$ (mâu thuẫn). Vậy $$\max(a', b') < \max(a, b)$$.

### Trường hợp 2: $$3 \mid m$$

Đặt $$m = 3k$$ ($$k \in \mathbb{N}^*$$). Khi đó $$d = 3$$, nên $$(1)$$ trở thành:

$$\frac{b}{a} = \frac{n^2 - 2kn}{n^2 - 3k^2}, \qquad (3)$$

với hai vế tối giản, suy ra $$a = n^2 - 3k^2$$ và $$b = n^2 - 2kn$$ là các số chính phương. Đặt $$w^2 = a = n^2 - 3k^2$$ với $$\lvert w\rvert < n$$ và $$3 \nmid n - w$$. Gọi $$s, t \in \mathbb{Z}$$ nguyên tố cùng nhau sao cho $$\frac{s}{t} = \frac{n - w}{k}$$ (với $$3 \nmid s$$). Từ $$(n - \frac{s}{t}k)^2 = n^2 - 3k^2$$ suy ra:

$$\frac{n}{k} = \frac{s^2 + 3t^2}{2st}, \qquad (4)$$

và do đó

$$\frac{b}{n^2} = \frac{s^2 + 3t^2 - 4st}{s^2 + 3t^2} = \frac{(s - t)(s - 3t)(s^2 + 3t^2)}{(s^2 + 3t^2)^2}.$$

Vì $$b$$ chính phương nên $$(s - t)(s - 3t)(s^2 + 3t^2)$$ là số chính phương khác $$0$$. Đổi dấu $$(s, t)$$ nếu cần để có $$s - t > 0$$ và $$s - 3t > 0$$, rồi đặt $$a' = s - t$$, $$b' = s - 3t$$. Khi đó $$a', b' \in \mathbb{N}^*$$, $$a' \ne b'$$, $$a' \ne 3b'$$, và $$a'b'(a'^2 - 3a'b' + 3b'^2)$$ chính phương. Cuối cùng, từ $$(4)$$ và $$\text{ƯCLN}(s^2 + 3t^2, 2st) \in \{1, 2\}$$ suy ra:

$$b \ge n \ge \frac{s^2 + 3t^2}{2} > \frac{3t^2}{2} \ge 3\lvert t\rvert > \max(a', b'),$$

tức là $$\max(\lvert a'\rvert, \lvert b'\rvert) < \max(a, b)$$. Chứng minh hoàn tất theo phương pháp xuống thang.

---

## Thay cho lời kết

Trong bài báo [2], cũng bằng phương pháp xuống thang, Euler đã chứng minh một loạt định lý nổi tiếng của Pierre de Fermat:
- **Định lý 3.** Tổng của hai lũy thừa bậc bốn $$a^4 + b^4$$ không thể là một bình phương của một số nguyên, trừ phi một trong hai lũy thừa bậc bốn bằng $$0$$.
- **Định lý 4.** Hiệu của hai lũy thừa bậc bốn $$a^4 - b^4$$ không thể là một bình phương của một số nguyên, trừ phi $$b = 0$$ hoặc $$b = a$$.
- **Định lý 5.** Không có số tam giác[^1] nào, ngoài số $$1$$, có thể là lũy thừa bậc bốn của một số nguyên.

## Tài liệu

- [1] Đào Phương Bắc, *Phương trình Mordell và một số cách tiếp cận*, Tạp chí Pi, số này.
- [2] L. Euler, *Theorematum quorundam arithmeticorum demonstrationes*, Commentarii academiae scientiarum Petropolitanae, Volume 10, pp. 125–146, `https://scholarlycommons.pacific.edu/euler-works/98/`

---

[^1]: Số tam giác là một số nguyên dương có dạng $$\frac{n(n+1)}{2}$$, trong đó $$n$$ là một số nguyên dương.
