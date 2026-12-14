---
layout: pi_article
issue_slug: "tap4-so09"
volume: 4
issue: 9
year: 2020
slug: "mo-rong-bat-dang-thuc-tam-giac-don-hinh"
section: "Học cùng Pi"
title: "Mở rộng một bất đẳng thức cho tam giác và một bài toán mở cho đơn hình"
author: "Phạm Huy Tùng"
pages: "33–35"
lang: vi
permalink: /pi/tap4-so09/mo-rong-bat-dang-thuc-tam-giac-don-hinh/
---

*Bài viết trình bày một bất đẳng thức mở rộng trong tam giác khi tác giả còn là học sinh Khối chuyên Toán A0 (Đại học Khoa học Tự nhiên, ĐHQG Hà Nội), cùng bài toán mở tương ứng cho đơn hình trong không gian $$n$$ chiều.*

## Hai bài toán quen thuộc

- **Bài toán 1.** Cho tam giác $$ABC$$, $$M$$ là một điểm trong tam giác $$ABC$$. Kéo dài $$AM, BM, CM$$ cắt các cạnh $$BC, CA, AB$$ tương ứng tại $$D, E, F$$. Chứng minh rằng $$S(DEF) \le \frac{1}{4} S(ABC)$$.
- **Bài toán 2.** Cho tam giác nhọn $$ABC$$ và $$M$$ là một điểm trong tam giác $$ABC$$. Gọi $$D, E, F$$ tương ứng là chân đường vuông góc hạ từ $$M$$ xuống các cạnh $$BC, CA, AB$$. Chứng minh rằng $$S(DEF) \le \frac{1}{4} S(ABC)$$.

Cả hai bài toán đều đạt dấu bằng khi $$D, E, F$$ là trung điểm ba cạnh của tam giác $$ABC$$, và trong Bài toán 2 các đường vuông góc hạ từ $$M$$ song song với các đường cao đi qua trực tâm. Điều này dẫn tới bài toán tổng quát sau.

## Bài toán 3 (Mở rộng cho tam giác)

**Đề bài.** Cho tam giác $$ABC$$ và hai điểm $$M, N$$ nằm trong tam giác. Gọi $$D, E, F$$ là các điểm nằm trên cạnh $$BC, CA, AB$$ tương ứng sao cho $$MD \parallel NA$$, $$ME \parallel NB$$ và $$MF \parallel NC$$. Chứng minh rằng:

$$S(DEF) \le \frac{1}{4} S(ABC).$$

![Hình vẽ Bài toán 3](/public/pi/tap4-so09/figures/simplex-triangle-mn.svg)

**Lời giải.** Kí hiệu:

$$S(NBC) = a, \quad S(NCA) = b, \quad S(NAB) = c,$$

$$S(MBC) = x, \quad S(MCA) = y, \quad S(NAB\text{ với }M) \text{ là } S(MAB) = z, \quad S(ABC) = s.$$

Ta có $$a + b + c = x + y + z = s$$. Vì $$ME \parallel BN$$ và $$MD \parallel AN$$ nên:

$$\frac{S(MDE)}{S(ABN)} = \frac{\lvert MD \rvert}{\lvert AN \rvert} \times \frac{\lvert ME \rvert}{\lvert BN \rvert} = \frac{S(BMC)}{S(NAB)+S(NCA)} \times \frac{S(MCA)}{S(NAB)+S(NBC)} = \frac{xy}{(a+c)(b+c)}.$$

Tương tự:

$$\frac{S(MEF)}{S(NBC)} = \frac{yz}{(a+b)(a+c)}, \qquad \frac{S(MFD)}{S(NCA)} = \frac{zx}{(b+c)(b+a)}.$$

Cộng ba đẳng thức lại, ta thu được:

$$S(DEF) = \frac{ayz}{(a+b)(a+c)} + \frac{bzx}{(b+c)(b+a)} + \frac{cxy}{(c+a)(c+b)}.$$

Ta cần chứng minh biểu thức này không vượt quá $$\frac{a+b+c}{4}$$, tương đương với:

$$4\big[a(b+c)yz + b(c+a)zx + c(a+b)xy\big] \le (a+b)(b+c)(c+a)(a+b+c).$$

Viết lại vế trái thành $$4\big[abz(x+y) + bcx(y+z) + cay(z+x)\big]$$ và áp dụng bất đẳng thức $$4XY \le (X+Y)^2$$:

$$4abz(x+y) = 4ab(z+c)(x+y) - 4abc(x+y) \le ab(x+y+z+c)^2 - 4abc(x+y) = ab(s+c)^2 - 4abc(x+y).$$

Tương tự cho hai số hạng còn lại rồi cộng vế theo vế:

$$4\big[a(b+c)yz + b(c+a)zx + c(a+b)xy\big] \le ab(s+c)^2 + bc(s+a)^2 + ca(s+b)^2 - 8abcs$$

$$= (ab+bc+ca)s^2 + 6abcs + abc(a+b+c) - 8abcs = (ab+bc+ca)s^2 - abcs = s(a+b)(b+c)(c+a).$$

Bất đẳng thức được chứng minh. Dấu bằng xảy ra khi $$z = \frac{a+b}{2}, y = \frac{c+a}{2}, x = \frac{b+c}{2}$$, tức về mặt hình học là khi $$M, N, G$$ thẳng hàng và $$\lvert NG \rvert = 2\lvert MG \rvert$$ (với $$G$$ là trọng tâm $$\triangle ABC$$).

## Bài toán cực trị và Bài toán mở cho đơn hình

- **Bài toán cực trị.** Cho trước $$A, B, C$$ là ba số thực không âm; với $$x, y, z \ge 0$$ thỏa mãn $$x + y + z = 1$$, tìm giá trị lớn nhất của $$Ayz + Bzx + Cxy$$.
- **Bài toán mở (trong không gian $$n$$ chiều).** Cho $$2n$$ số dương $$a_1, \dots, a_n$$ và $$x_1, \dots, x_n$$ sao cho $$\sum_{i=1}^n a_i = \sum_{i=1}^n x_i$$. Chứng minh rằng:

$$\sum_{i=1}^{n} \frac{a_i \prod_{j=1,\, j\neq i}^{n} x_j}{\prod_{j=1}^{n} \left(\sum_{k=1,\, k\neq j}^{n} a_k\right)} \le \frac{\sum_{i=1}^n a_i}{(n-1)^{n-1}}.$$
