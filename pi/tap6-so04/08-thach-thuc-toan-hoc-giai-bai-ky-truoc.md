---
layout: pi_article
issue_slug: "tap6-so04"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P561–P570)"
pages: "23–33"
lang: vi
permalink: /pi/tap6-so04/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

# Giải bài kỳ trước (P561–P570)

**P561.** *(Mức B)* Một lớp học có $$40$$ học sinh; trong đó, có $$25$$ bạn thích môn Toán, $$20$$ bạn thích môn Ngoại ngữ, và số bạn không thích môn nào trong hai môn đó bằng một nửa số bạn thích cả hai môn. Hỏi lớp đó có bao nhiêu bạn thích môn Toán, nhưng không thích môn Ngoại ngữ?

*Lời giải (dựa theo lời giải của các bạn: Trần Việt Anh, lớp 8C1, trường TH, THCS & THPT Archimedes Đông Anh, Tp. Hà Nội; Nguyễn Văn Đức Quảng, lớp 8K, trường THCS Trần Mai Ninh, Tp. Thanh Hóa, Tỉnh Thanh Hóa; Nguyễn Khang, lớp 10A1, trường THPT Thốt Nốt, Tp. Cần Thơ; Nguyễn Trần Gia Bảo, lớp 10T1, trường THPT chuyên Nguyễn Quang Diêu, Tỉnh Đồng Tháp; Thái Hoàng Yến Nhi, lớp 11CT, trường THPT Gia Định, Tp. Hồ Chí Minh; Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, Tỉnh Hưng Yên).*

Theo các giả thiết của bài ra, ta có sơ đồ sau:

![Sơ đồ bài P561](/public/pi/tap6-so04/figures/fig22-p561-so-do.svg)

Gọi $$x$$ là số học sinh thích đồng thời cả môn Toán và môn Ngoại ngữ. Khi đó, từ các giả thiết của bài ra, ta có:

- Số học sinh *chỉ* thích môn Toán là: $$25 - x$$ (bạn);
- Số học sinh *chỉ* thích môn Ngoại ngữ là: $$20 - x$$ (bạn);
- Số học sinh *không* thích cả môn Toán và môn Ngoại ngữ (tức, không thích môn nào trong hai môn, Toán và Ngoại ngữ) là: $$\frac{x}{2}$$ (bạn).

Từ đó, theo sơ đồ trên, và do cả lớp có $$40$$ học sinh, ta có:

$$(25 - x) + x + (20 - x) + \frac{x}{2} = 40.$$

Do đó, $$x = 10$$. Vì vậy, số học sinh thích môn Toán, nhưng không thích môn Ngoại ngữ (tức, chỉ thích môn Toán) là:

$$25 - 10 = 15\text{ (bạn)}.$$

### Bình luận và Nhận xét

1. Lời giải trên cho thấy, bài đã ra có thể sử dụng trong việc bồi dưỡng học sinh khá, giỏi Toán các lớp cuối cấp Tiểu học.
2. Rất tiếc, trong số các lời giải Tạp chí nhận được từ bạn đọc, có một lời giải không đúng, do một số lập luận trong lời giải đó thiếu chặt chẽ, thiếu logic (kết luận được rút ra không liên quan đến các chứng cứ được nêu ra, nhằm dẫn tới kết luận đó).

*Hà Thanh*

---

**P562.** *(Mức B)* Cho $$a, b, c, d, e$$ là các số nguyên, thỏa mãn:

$$a^3 + b^3 + c^3 + d^3 + e^3 = 0.$$

Chứng minh rằng, $$abcde$$ chia hết cho $$42$$.

*Lời giải (phỏng theo ý giải của hai bạn học sinh cấp THCS).*

- Từ giả thiết

$$a^3 + b^3 + c^3 + d^3 + e^3 = 0, \qquad (1)$$

do $$0$$ là số chẵn, suy ra, trong năm số $$a^3, b^3, c^3, d^3, e^3$$, phải có ít nhất một số là số chẵn (vì nếu ngược lại, cả năm số đó đều là số lẻ, thì tổng ở vế trái của (1) là một số lẻ). Vì thế, trong năm số $$a, b, c, d, e$$, có ít nhất một số là số chẵn. Do đó, $$abcde \equiv 0 \pmod{2}$$. $$(2)$$

- Ta biết rằng, với mọi số nguyên $$x$$, nếu $$x \not\equiv 0 \pmod{3}$$ thì $$x^3 \equiv \pm 1 \pmod{9}$$. Từ đây, với lưu ý rằng, nếu $$x_1, x_2, x_3, x_4, x_5 \in \{-1; 1\}$$ thì

$$-5 \le x_1 + x_2 + x_3 + x_4 + x_5 \le 5 \qquad (3)$$

và

$$x_1 + x_2 + x_3 + x_4 + x_5 \ne 0 \qquad (4)$$

(do tổng của năm số lẻ không thể là một số chẵn), suy ra: Nếu cả năm số $$a, b, c, d, e$$ đều không chia hết cho $$3$$ thì

$$a^3 + b^3 + c^3 + d^3 + e^3 \not\equiv 0 \pmod{9},$$

mâu thuẫn với (1) (do $$0$$ chia hết cho $$9$$).

Vì thế, trong năm số $$a, b, c, d, e$$, có ít nhất một số chia hết cho $$3$$. Do đó, $$abcde \equiv 0 \pmod{3}$$. $$(5)$$

- Tiếp theo, giả sử cả năm số $$a, b, c, d, e$$ đều không chia hết cho $$7$$. Khi đó, do $$7$$ là số nguyên tố nên

$$(a, 7) = (b, 7) = (c, 7) = (d, 7) = (e, 7) = 1.$$

Do đó, theo định lý Fermat nhỏ, ta có:

$$a^6 \equiv b^6 \equiv c^6 \equiv d^6 \equiv e^6 \equiv 1 \pmod{7};$$

suy ra, $$a^3 \equiv \pm 1 \pmod{7}$$, $$b^3 \equiv \pm 1 \pmod{7}$$, $$c^3 \equiv \pm 1 \pmod{7}$$, $$d^3 \equiv \pm 1 \pmod{7}$$, và $$e^3 \equiv \pm 1 \pmod{7}$$. Từ đây, theo lưu ý (3)–(4) nêu trên, ta có:

$$a^3 + b^3 + c^3 + d^3 + e^3 \not\equiv 0 \pmod{7},$$

mâu thuẫn với (1) (do $$0$$ chia hết cho $$7$$).

Vì thế, trong năm số $$a, b, c, d, e$$, có ít nhất một số chia hết cho $$7$$. Do đó, $$abcde \equiv 0 \pmod{7}$$. $$(6)$$

- Từ (2), (5) và (6), do $$2, 3, 7$$ đôi một nguyên tố cùng nhau, và $$2 \cdot 3 \cdot 7 = 42$$, suy ra

$$abcde \equiv 0 \pmod{42}.$$

Ta có điều phải chứng minh, theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Có thể chứng minh khẳng định *“Nếu số nguyên $$x$$ không chia hết cho $$3$$ thì $$x^3 \equiv \pm 1 \pmod{9}$$”* một cách đơn giản như sau:

Vì $$x \not\equiv 0 \pmod{3}$$ nên $$x$$ có dạng $$x = 3k \pm 1, k \in \mathbb{Z}$$. Do đó

$$x^3 = (3k \pm 1)^3 = 27k^3 \pm 27k^2 + 9k \pm 1 \equiv \pm 1 \pmod{9}.$$

2. Tạp chí đã nhận được nhiều lời giải từ bạn đọc, nhưng rất tiếc, trong số đó, chỉ có ba lời giải đúng; các lời giải còn lại là lời giải sai, do người giải bài đã mắc ít nhất một trong các **lỗi suy luận** dưới đây:

- Với $$x$$ là số nguyên, nếu $$x \equiv 1 \pmod{3}$$ thì $$x$$ là số lẻ. *(Một phản ví dụ đơn giản cho khẳng định nêu trên: $$4 \equiv 1 \pmod{3}$$.)*
- Với $$x, y, z, u, v$$ là năm số nguyên, từ $$x + y + z + u + v \equiv 0 \pmod{3}$$, suy ra, trong năm số đó, có ít nhất một số chia hết cho $$3$$. *(Bạn đọc có thể dễ dàng tìm được phản ví dụ cho khẳng định vừa nêu trên. Chẳng hạn, lấy năm số nguyên $$x, y, z, u, v$$, thỏa mãn: $$x \equiv y \equiv z \equiv u \equiv 1 \pmod{3}$$ và $$v \equiv -1 \pmod{3}$$. Chính vì khẳng định vừa nêu trên là một khẳng định sai, nên để chứng minh trong năm số $$a, b, c, d, e$$, có ít nhất một số chia hết cho $$3$$, ta đã không thể xét tổng lập phương của chúng theo modulo $$3$$, mà phải xét tổng đó theo modulo $$9$$.)*
- Nếu trong năm số nguyên $$x, y, z, u, v$$ không có số nào chia hết cho $$3$$ thì $$x^3 + y^3 + z^3 + u^3 + v^3 \equiv \pm 1 \pmod{3}$$. *(Một phản ví dụ đơn giản cho khẳng định nêu trên: Lấy năm số nguyên $$x, y, z, u, v$$, thỏa mãn $$x \equiv y \equiv z \equiv u \equiv v \equiv 1 \pmod{3}$$.)*
- Nếu trong năm số nguyên $$x, y, z, u, v$$ không có số nào chia hết cho $$3$$ thì $$x^3 \equiv y^3 \equiv z^3 \equiv u^3 \equiv v^3 \equiv \pm 1 \pmod{3}$$.
- Với $$x, y, z, u, v$$ là năm số nguyên, từ $$x^6 \equiv y^6 \equiv z^6 \equiv u^6 \equiv v^6 \equiv 1 \pmod{7}$$, suy ra $$x^3 \equiv y^3 \equiv z^3 \equiv u^3 \equiv v^3 \equiv \pm 1 \pmod{7}$$. *(Lưu ý: Với $$x, y$$ là các số nguyên, và $$n$$ là số nguyên dương lớn hơn $$1$$, đồng dư thức $$x \equiv \pm y \pmod{n}$$ là cách viết tắt của nội dung sau: $$x \equiv y \pmod{n}$$ hoặc $$x \equiv -y \pmod{n}$$. Vì thế, với $$x, y, u$$ là các số nguyên ($$u \ne 0$$), và $$n$$ là số nguyên dương lớn hơn $$1$$, từ $$x \equiv \pm u \pmod{n}$$ và $$y \equiv \pm u \pmod{n}$$, **không thể** suy ra $$x \equiv y \pmod{n}$$, vì với giả thiết đó, có thể xảy ra trường hợp $$x \equiv u \pmod{n}, y \equiv -u \pmod{n}$$.)*

*Lưu Thị Thanh Hà*

---

**P563.** *(Mức B)* Các số $$1, 2, 3, 4, 5, 6, 7, 8$$ được đặt tại các đỉnh và các trung điểm các cạnh của một hình vuông, sao cho các tổng của các số trên cùng một cạnh bằng nhau và nhỏ nhất có thể. Tìm tổng của bốn số được đặt tại bốn đỉnh của hình vuông đó.

*Lời giải (của người chấm bài).*

Ký hiệu $$a, b, c, d, e, f, g, h$$ là các số được đặt tại các đỉnh và các trung điểm các cạnh của hình vuông, như ở Hình 1 dưới đây:

![Hình 1 bài P563](/public/pi/tap6-so04/figures/fig23-p563-hinh1.svg)

Xét một cách đặt số tùy ý, sao cho các tổng của các số trên cùng một cạnh bằng nhau, và gọi $$x$$ là tổng các số được đặt trên cùng một cạnh, ở cách đặt này. Ta có:

$$\begin{aligned}
4x &= (a + b + c) + (c + d + e) + (e + f + g) + (g + h + a) \\
&= (a + c + e + g) + (a + b + c + d + e + f + g + h) \\
&= (a + c + e + g) + (1 + 2 + 3 + 4 + 5 + 6 + 7 + 8) \\
&= (a + c + e + g) + 36. \qquad (1)
\end{aligned}$$

Suy ra, $$(a + c + e + g) \vdots 4$$. $$(2)$$

Hơn nữa, hiển nhiên có:

$$a + c + e + g \ge 1 + 2 + 3 + 4 = 10. \qquad (3)$$

Từ (2) và (3), ta được:

$$a + c + e + g \ge 12. \qquad (4)$$

Từ (1) và (4), suy ra $$x \ge 12$$. $$(5)$$

Xét cách đặt số, như ở Hình 2 dưới đây:

![Hình 2 bài P563](/public/pi/tap6-so04/figures/fig24-p563-hinh2.svg)

Dễ thấy (bằng kiểm tra trực tiếp), cách đặt số ở Hình 2 đảm bảo các tổng của các số trên cùng một cạnh bằng nhau, và ở cách đặt này, $$x = 12$$. Từ đây và (5) suy ra, ở cách đặt số thỏa mãn tất cả các yêu cầu của đề bài, tổng các số trên cùng một cạnh bằng $$12$$. Do đó, theo (1), ở cách đặt số thỏa mãn tất cả các yêu cầu của đề bài, tổng của bốn số được đặt tại bốn đỉnh của hình vuông là:

$$4 \cdot 12 - 36 = 12.$$

### Bình luận và Nhận xét

Rất tiếc, tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải không đúng, vì ít nhất một trong các lý do chính sau:

- Người giải bài không thực hiện đúng yêu cầu “tìm” của đề bài.
- Người giải bài đã đặt ra một bài toán khác để giải, nhưng không lý giải sự liên quan giữa bài toán đó và bài toán đã ra. *(Theo đánh giá của người chấm bài, hai bài toán đó không có mối liên quan nào.)*
- Người giải bài mới chỉ chứng minh được rằng, với cách đặt số thỏa mãn các điều kiện đề bài, tổng bốn số được đặt tại bốn đỉnh của hình vuông không nhỏ hơn $$12$$.
- Người giải bài đã tính tổng bốn số được đặt tại bốn đỉnh của hình vuông ở một cách đặt cụ thể, thỏa mãn các yêu cầu đề bài.

*Nguyễn Khắc Minh*

---

**P564.** *(Mức B)* Cho tam giác không cân $$ABC$$, có đường tròn ngoại tiếp $$(O)$$ và đường tròn nội tiếp $$(I)$$. Qua $$A$$, kẻ đường thẳng song song với $$BC$$, cắt $$(O)$$ tại điểm thứ hai $$E$$ (khác $$A$$). Gọi $$M$$ là tâm đường tròn ngoại tiếp tam giác $$BCI$$; $$J$$ là tâm đường tròn ngoại tiếp tam giác $$IMO$$. Gọi $$N$$ là điểm đối xứng với $$M$$ qua $$OI$$. Chứng minh $$JN = JE$$.

*Lời giải (của người chấm bài).*

Do $$E$$ thuộc $$(O)$$ và $$AE \parallel BC$$ nên $$ABCE$$ là một hình thang cân, với hai đáy là $$AE$$ và $$BC$$. $$(1)$$

Vì $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ và $$M$$ là tâm đường tròn ngoại tiếp tam giác $$BIC$$ nên $$M$$ là điểm chính giữa cung $$BC$$ không chứa $$A$$ của $$(O)$$. Do đó, $$OM$$ là trung trực của $$BC$$. $$(2)$$

![Hình vẽ bài P564](/public/pi/tap6-so04/figures/fig25-p564.svg)

Từ (1) và (2) suy ra, $$OM$$ là trung trực của $$AE$$. $$(3)$$

Vì $$J$$ là tâm đường tròn ngoại tiếp tam giác $$IMO$$ nên

$$\angle IOJ = \frac{1}{2}(180^\circ - \angle IJO) = 90^\circ - \frac{1}{2}\angle IJO = 90^\circ - \angle IMO = 90^\circ - \angle AMO = \angle EAM \quad (\text{do } (3)). \qquad (4)$$

Vì $$M$$ thuộc $$(O)$$ và $$N$$ đối xứng với $$M$$ qua $$OI$$ nên $$N$$ thuộc $$(O)$$. Do đó

$$\angle EAM = 180^\circ - \angle ENM. \qquad (5)$$

Từ (4) và (5), suy ra

$$\angle IOJ = 180^\circ - \angle ENM. \qquad (6)$$

Gọi $$K$$ là giao điểm của $$MN$$ và $$OI$$; ta có

$$\angle OKN = 90^\circ. \qquad (7)$$

Gọi $$L$$ là giao điểm của $$JO$$ và $$EN$$; từ (6) suy ra, $$OKNL$$ là tứ giác nội tiếp. Từ đây và (7), suy ra

$$\angle OLN = 90^\circ;$$

do đó, $$JO \perp EN$$. Mà $$OE = ON$$, nên $$JO$$ là trung trực của $$EN$$. Vì thế, $$JN = JE$$.

Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Hầu hết các lời giải cho bài toán, mà Tạp chí đã nhận được từ bạn đọc, đều là lời giải đúng.

*Hạ Vũ Anh*

---

**P565.** *(Mức B)* Tìm tất cả các số tự nhiên $$x, y$$ thỏa mãn:

$$\lvert x^2 - 2022x + 2021\rvert + \lvert x^2 - 2021x + 2020\rvert = 3(2^y - x).$$

*Lời giải (dựa theo lời giải của bạn Trần Việt Anh, lớp 8C1, trường TH, THCS & THPT Archimedes Đông Anh, Tp. Hà Nội).*

Giả sử $$x, y$$ là các số tự nhiên thỏa mãn điều kiện đề bài; ta có:

$$\lvert x^2 - 2022x + 2021\rvert + \lvert x^2 - 2021x + 2020\rvert + 3x = 3 \cdot 2^y. \qquad (*)$$

Ta biết rằng, với mọi số nguyên $$a$$, $$\lvert a\rvert$$ và $$a$$ có cùng tính chẵn lẻ. Do đó, với $$a, b, c$$ là các số nguyên tùy ý, ta có $$(\lvert a\rvert + \lvert b\rvert + c)$$ và $$(a + b + c)$$ có cùng tính chẵn lẻ. Vì thế, do

$$(x^2 - 2022x + 2021) + (x^2 - 2021x + 2020) + 3x = 2x^2 - 4040x + 4041 \not\equiv 0 \pmod{2},$$

nên từ $$(*)$$ suy ra, $$3 \cdot 2^y$$ là một số lẻ. Do đó, $$y = 0$$.

Với $$y = 0$$, từ $$(*)$$ ta có:

$$\lvert x^2 - 2022x + 2021\rvert + \lvert x^2 - 2021x + 2020\rvert + 3x = 3.$$

Suy ra, $$3x \le 3$$; do đó, $$x \in \{0; 1\}$$ (do $$x \in \mathbb{N}$$).

Như vậy, nếu cặp số tự nhiên $$(x, y)$$ thỏa mãn điều kiện đề bài thì $$(x, y) = (0, 0)$$ hoặc $$(x, y) = (1, 0)$$.

Ngược lại, bằng cách thử trực tiếp, ta thấy, trong hai cặp số vừa nêu trên, chỉ có cặp $$(1, 0)$$ thỏa mãn điều kiện đề bài.

Vậy, tất cả các số tự nhiên $$x, y$$ cần tìm theo yêu cầu đề bài là: $$x = 1, y = 0$$.

### Bình luận và Nhận xét

1. Nếu không để ý tận dụng tính chất đơn giản *“với mọi số nguyên $$a$$, $$\lvert a\rvert$$ và $$a$$ có cùng tính chẵn lẻ”*, người giải bài sẽ mất không ít thời gian và sức lực để xét tính chẵn lẻ của số nằm ở vế trái của $$(*)$$ (trong lời giải trên), do khi đó, sẽ phải gỡ các dấu giá trị tuyệt đối bằng cách xét dấu các biểu thức nằm trong các dấu đó. Theo người chấm bài, đây là điều thú vị ở bài toán này.
2. Từ lời giải trên, dễ thấy, có thể sử dụng lời giải đó cho việc giải bài toán khái quát sau:

*Bài toán khái quát.* Cho $$a, b, c, d$$ là các số nguyên, sao cho $$a + c$$ và $$b + d$$ đều là các số lẻ. Hãy tìm tất cả các số tự nhiên $$x, y$$ thỏa mãn:

$$\lvert x^2 + ax + b\rvert + \lvert x^2 + cx + d\rvert = 3(2^y - x).$$

3. Trong số các lời giải Tạp chí nhận được từ bạn đọc, có ba lời giải sai, do người giải bài đã mắc một trong các lỗi suy luận dưới đây:

- Với mọi số tự nhiên chẵn (lẻ) $$x$$ và với mọi số tự nhiên $$y$$, ta có $$3(2^y - x)$$ là số chẵn (lẻ). *($$y = 0$$ thì sao nhỉ?)*
- Với mọi số tự nhiên $$x, y$$, mà $$x \le 1$$, hoặc $$x \ge 2021$$, từ $$(x - 1)(2x - 4041) = 3(2^y - x)$$, suy ra

$$\begin{cases} x - 1 = 2^y - x \\ 2x - 4041 = 3. \end{cases}$$

*(Nếu $$x - 1 = 2^y - x = 0$$ thì có nhất thiết phải có $$2x - 4041 = 3$$ hay không?)*

- Với $$a, b, c$$ là các số tự nhiên, $$c \ne 0$$, ta có:

$$a \cdot b \vdots c \Leftrightarrow \left[\begin{array}{l} a \vdots c \\ b \vdots c. \end{array}\right.$$

*Lê Huy*

---

**P566.** *(Mức B)* Tìm tất cả các bộ bốn số thực không âm $$(a, b, x, y)$$, thỏa mãn đồng thời các điều kiện sau:

1) $$a \le b \le 1$$

2) $$a + b = x + y$$;

3) $$a^2 + b^2 + x^2 + y^2 = 6$$.

*Lời giải (dựa theo ý giải của hai bạn học sinh cấp THCS).*

Giả sử $$(a, b, x, y)$$ là bộ số thực không âm, thỏa mãn tất cả các điều kiện đã nêu trong đề bài.

Từ các điều kiện 1) và 2), ta có:

$$x + y = a + b \le 1 + 1 = 2. \qquad (1)$$

Từ đó, do $$x, y \ge 0$$ nên

$$x^2 + y^2 \le (x + y)^2 \le 2^2 = 4. \qquad (2)$$

Vì thế, do $$0 \le a, b \le 1$$ nên

$$a^2 + b^2 + x^2 + y^2 \le 1^2 + 1^2 + 4 = 6.$$

Do đó, từ điều kiện 3) suy ra, tất cả các dấu đẳng thức ở (1) và (2) phải đồng thời xảy ra; nghĩa là, phải có:

$$\begin{cases} a = b = 1 \\ x + y = 2 \\ xy = 0. \end{cases}$$

Từ hệ trên, dễ dàng tìm được: $$(a, b, x, y) = (1, 1, 0, 2)$$ và $$(a, b, x, y) = (1, 1, 2, 0)$$.

Ngược lại, bằng cách thử trực tiếp, ta thấy, cả hai bộ số vừa nêu trên đều thỏa mãn tất cả các điều kiện đã nêu trong đề bài. Vì vậy, chúng là tất cả các bộ số cần tìm theo yêu cầu đề bài.

### Bình luận và Nhận xét

Trong số các lời giải Tạp chí nhận được từ bạn đọc, có một lời giải sai, do người giải bài đã ngộ nhận rằng, *“với $$a, b, x, y \ge 0$$, nếu $$a, b \le 1$$ và $$a + b = x + y$$, thì $$x, y \le 1$$”*. *($$1 + 1 = 0 + 2$$ là một phản ví dụ đơn giản cho sự ngộ nhận nêu trên.)*

*Lê Huy*

---

**P567.** *(Mức A)* Cho $$a, b, c$$ là các số thực không lớn hơn $$2$$, và có tổng bằng $$3$$. Chứng minh rằng

$$\frac{1 - a}{a^2 - a + 4} + \frac{1 - b}{b^2 - b + 4} + \frac{1 - c}{c^2 - c + 4} \ge 0.$$

*Lời giải (dựa theo lời giải của bạn Nguyễn Cung Thành, lớp 10A1 Toán, trường THPT chuyên KHTN, ĐHKHTN – ĐHQG Hà Nội).*

Kí hiệu (1) là bất đẳng thức cần chứng minh của đề bài, ta có:

$$\begin{aligned}
(1) &\Leftrightarrow \frac{3 - 3a}{a^2 - a + 4} + \frac{3 - 3b}{b^2 - b + 4} + \frac{3 - 3c}{c^2 - c + 4} \ge 0 \\
&\Leftrightarrow \frac{b + c - 2a}{a^2 - a + 4} + \frac{c + a - 2b}{b^2 - b + 4} + \frac{a + b - 2c}{c^2 - c + 4} \ge 0 \quad (\text{do } a + b + c = 3) \\
&\Leftrightarrow (a - b)\left(\frac{1}{b^2 - b + 4} - \frac{1}{a^2 - a + 4}\right) + (b - c)\left(\frac{1}{c^2 - c + 4} - \frac{1}{b^2 - b + 4}\right) + (c - a)\left(\frac{1}{a^2 - a + 4} - \frac{1}{c^2 - c + 4}\right) \ge 0 \\
&\Leftrightarrow (a - b)^2 \cdot \frac{a + b - 1}{(b^2 - b + 4)(a^2 - a + 4)} + (b - c)^2 \cdot \frac{b + c - 1}{(c^2 - c + 4)(b^2 - b + 4)} + (c - a)^2 \cdot \frac{c + a - 1}{(a^2 - a + 4)(c^2 - c + 4)} \ge 0 \\
&\Leftrightarrow (a - b)^2 \cdot \frac{2 - c}{(b^2 - b + 4)(a^2 - a + 4)} + (b - c)^2 \cdot \frac{2 - a}{(c^2 - c + 4)(b^2 - b + 4)} + (c - a)^2 \cdot \frac{2 - b}{(a^2 - a + 4)(c^2 - c + 4)} \ge 0 \qquad (2)
\end{aligned}$$

(do $$a + b + c = 3$$).

Vì $$a, b, c \le 2$$ và

$$x^2 - x + 4 = \left(x - \frac{1}{2}\right)^2 + \frac{15}{4} > 0 \quad \forall x \in \mathbb{R}$$

nên (2) là bất đẳng thức đúng. Vì thế, (1) (bất đẳng thức của đề bài) được chứng minh.

### Bình luận và Nhận xét

Trong số các lời giải Tạp chí nhận được từ bạn đọc, có ba lời giải sai, do người giải bài mới chỉ chứng minh được bất đẳng thức của đề bài cho trường hợp $$a, b, c \ge 0$$.

*Nguyễn Khắc Minh*

---

**P568.** *(Mức A)* Cho các số tự nhiên $$a, b, c$$ thỏa mãn: $$a - 2b$$ là số nguyên tố, và

$$8c^2 = 2b(a + c) + ac.$$

Chứng minh rằng, $$12c + 1$$ là số chính phương.

*Lời giải (dựa theo lời giải của bạn Phạm Thị Minh Ánh, lớp 10 Toán 1, trường THPT chuyên Hưng Yên, Tỉnh Hưng Yên).*

Đặt $$p = a - 2b$$, $$x = b - c$$, và $$y = b + 2c$$. Theo giả thiết của bài ra, $$p$$ là số nguyên tố. Vì $$b, c$$ là các số tự nhiên nên $$x$$ là số nguyên và $$y$$ là số tự nhiên.

Ta có:

$$\begin{aligned}
8c^2 = 2b(a + c) + ac &\Leftrightarrow 9c^2 = (a + c)(c + 2b) \\
&\Leftrightarrow 9c^2 - (c + 2b)^2 = (c + 2b)p \\
&\Leftrightarrow -4xy = (c + 2b)p \\
&\Leftrightarrow -4xy = (x + y)p \\
&\Leftrightarrow p^2 + 4(x + y)p + 16xy = p^2 \\
&\Leftrightarrow (p + 4x)(p + 4y) = p^2.
\end{aligned}$$

Từ đó, do $$p$$ là số nguyên tố, $$p + 4x, p + 4y$$ là các số nguyên, và

$$p + 4y \ge p > 0 \quad (\text{do } y \ge 0),$$

suy ra, chỉ có thể xảy ra một trong hai trường hợp sau:

- *Trường hợp 1:* $$p + 4x = p + 4y = p$$. Khi đó, $$x = y = 0$$, hay $$b - c = b + 2c = 0$$; suy ra, $$b = c = 0$$. Do đó

$$12c + 1 = 12 \cdot 0 + 1 = 1,$$

là một số chính phương.

- *Trường hợp 2:* $$p + 4x = 1$$ và $$p + 4y = p^2$$. Khi đó, do $$3c = y - x$$ nên

$$12c + 1 = 4(y - x) + 1 = (p^2 - 1) + 1 = p^2,$$

là một số chính phương.

Như vậy, bất luận trường hợp nào xảy ra, ta cũng có $$12c + 1$$ là một số chính phương; tức, có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Dễ thấy, bằng một vài điều chỉnh nhỏ, đơn giản trong các biến đổi ở Lời giải trên, ta sẽ có một chứng minh cho khẳng định khái quát sau:

**Khẳng định.** *Nếu $$a, b, c$$ là các số tự nhiên, sao cho $$a - b$$ là số nguyên tố, và*

$$8c^2 = b(a + c) + ac,$$

*thì $$12c + 1$$ là một số chính phương.*

*(Bài đã ra là một trường hợp riêng của Khẳng định trên, khi $$b$$ là số tự nhiên chẵn.)*

2. Tạp chí đã nhận được nhiều lời giải cho bài toán, từ bạn đọc. Tiếc rằng, trong số đó, có một số lời giải sai, do người giải bài đã mắc một trong các sai sót sau:

- Không coi $$0$$ là số tự nhiên.
- Khẳng định, nếu $$x, y$$ là hai số tự nhiên nguyên tố cùng nhau thì tích $$xy$$ *không* là số chính phương. *($$x = 4, y = 9$$ là một phản ví dụ đơn giản cho khẳng định vừa nêu trên.)*

*Lưu Thị Thanh Hà*

---

**P569.** *(Mức A)* Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Một điểm $$P$$ di động trên cung $$BC$$ không chứa điểm $$A$$ của $$(O)$$. Kẻ đường kính $$PR$$ của $$(O)$$. Lấy điểm $$Q$$ thuộc dây cung $$PA$$, sao cho $$\angle PBQ = \angle PCQ$$. Chứng minh rằng, đường thẳng $$QR$$ luôn đi qua một điểm cố định.

*Lời giải (của người chấm bài).*

![Hình vẽ bài P569](/public/pi/tap6-so04/figures/fig26-p569.svg)

Gọi $$B', C'$$ tương ứng là giao điểm thứ hai của $$QB, QC$$ và $$(O)$$. Gọi $$D$$ là giao điểm thứ hai của $$RQ$$ và $$(O)$$.

Do $$\angle PBQ = \angle PCQ$$ nên $$PB' = PC'$$. Do đó, $$B'$$ và $$C'$$ đối xứng với nhau qua $$PR$$ (vì $$PR$$ là đường kính của $$(O)$$). Suy ra

$$RB' \cdot PC' = PB' \cdot RC'. \qquad (1)$$

Đặt $$k = P_{Q/(O)}$$. Xét phép nghịch đảo cực $$Q$$, phương tích $$k$$, biến $$A$$ thành $$P$$, $$P$$ thành $$A$$, $$B$$ thành $$B'$$, $$B'$$ thành $$B$$, $$C$$ thành $$C'$$, $$C'$$ thành $$C$$, $$R$$ thành $$D$$, và $$D$$ thành $$R$$.

Theo tính chất của phép nghịch đảo, ta có:

$$AC = \frac{k \cdot PC'}{QP \cdot QC'}, \quad DB = \frac{k \cdot RB'}{QR \cdot QB'}, \qquad AB = \frac{k \cdot PB'}{QP \cdot QB'}, \quad DC = \frac{k \cdot RC'}{QR \cdot QC'}.$$

Do đó

$$AC \cdot DB = \frac{k^2 \cdot PC' \cdot RB'}{QP \cdot QC' \cdot QR \cdot QB'}, \qquad (2)$$

$$AB \cdot DC = \frac{k^2 \cdot PB' \cdot RC'}{QP \cdot QB' \cdot QR \cdot QC'}. \qquad (3)$$

Từ (1), (2), (3), suy ra

$$AB \cdot DC = AC \cdot DB.$$

Do đó, $$ABDC$$ là một tứ giác điều hòa. Vì vậy, $$D$$ là điểm cố định. Mà $$D$$ thuộc $$QR$$ nên ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Lưu ý rằng, *không* phải với mọi vị trí của điểm $$P$$ trên cung $$BC$$ không chứa điểm $$A$$ của $$(O)$$, đều dựng được điểm $$Q$$ trên *dây cung* $$PA$$, sao cho $$\angle PBQ = \angle PCQ$$. Tuy nhiên, với mọi vị trí của điểm $$P$$ trên cung $$BC$$ không chứa điểm $$A$$ của $$(O)$$, luôn dựng được điểm $$Q$$ trên đường thẳng $$PA$$, sao cho $$\angle PBQ = \angle PCQ$$. Lời giải trên đây là lời giải cho bài toán với giả thiết $$Q$$ thuộc đường thẳng $$PA$$.
2. Trong số các lời giải cho bài toán, mà Tạp chí nhận được từ bạn đọc, có hai lời giải không được coi là đúng, do người giải bài đã mắc lỗi trong việc mô tả phép nghịch đảo, hoặc trong các biến đổi góc định hướng.

*Hạ Vũ Anh*

---

**P570.** *(Mức A)* Tìm tất cả các số thực $$a$$, sao cho tồn tại các đa thức hai biến với hệ số thực $$P(x, y)$$ và $$Q(x, y)$$, thỏa mãn: $$P(x, y)$$ là đa thức khác hằng, và

$$Q(x, y) \cdot P(x^2 + y^2, axy) = (P(x, y))^2,$$

với mọi $$x, y \in \mathbb{R}$$.

*Lời giải (phỏng theo ý giải của Đáp án).*

- Chọn $$P(x, y) = x^2 + y^2$$ và $$Q(x, y) \equiv 1$$, ta có:

$$Q(x, y) \cdot P(x^2 + y^2, 0 \cdot xy) = 1 \cdot (x^2 + y^2)^2 = (P(x, y))^2,$$

với mọi $$x, y \in \mathbb{R}$$. Do đó, $$a = 0$$ là một số thực thỏa mãn yêu cầu đề bài.

- Xét $$a \ne 0$$.

Giả sử $$a \ne 0$$ là một số thực thỏa mãn yêu cầu đề bài; nghĩa là, tồn tại các đa thức hai biến với hệ số thực $$P(x, y)$$ và $$Q(x, y)$$, sao cho $$P(x, y)$$ là đa thức khác hằng, và

$$Q(x, y) \cdot P(x^2 + y^2, axy) = (P(x, y))^2, \qquad (1)$$

với mọi $$x, y \in \mathbb{R}$$.

Trước hết, dễ thấy, $$P(x^2 + y^2, axy)$$ và $$(P(x, y))^2$$ có bậc bằng nhau. Do đó, từ (1) suy ra, $$Q(x, y)$$ là một đa thức hằng, khác không; tức, $$Q(x, y) \equiv c \ne 0$$, với $$c$$ là một hằng số thực.

Như vậy, nếu $$a \ne 0$$ là một số thực thỏa mãn yêu cầu đề bài thì tồn tại hằng số thực $$c \ne 0$$ và đa thức với hệ số thực $$P(x, y)$$, khác hằng, sao cho

$$(P(x, y))^2 \equiv c \cdot P(x^2 + y^2, axy). \qquad (2)$$

Gọi $$d$$ là bậc của $$P(x, y)$$, ta có $$d \ge 1$$ (vì $$P(x, y)$$ khác hằng); khi đó, bậc của $$P(x^2 + y^2, axy)$$ và $$(P(x, y))^2$$ cùng bằng $$2d$$.

Ký hiệu $$R(x, y)$$ và $$T(x, y)$$, tương ứng, là các đa thức nhận được từ các đa thức $$(P(x, y))^2$$ và $$c \cdot P(x^2 + y^2, axy)$$, bằng cách bỏ đi các hạng tử có bậc bằng $$2d$$ ở hai đa thức ấy. Khi đó, từ (2), suy ra phải có

$$R(x, y) \equiv T(x, y). \qquad (3)$$

Do đó, $$P(x, y)$$ chỉ có các hạng tử bậc $$d$$. Thật vậy, giả sử ngược lại, $$P(x, y)$$ có các hạng tử bậc nhỏ hơn $$d$$. Gọi $$m$$ là số lớn nhất trong các bậc của các hạng tử như vậy. Khi đó, $$2m$$ là bậc của $$R(x, y)$$ và $$d + m$$ là bậc của $$T(x, y)$$, mâu thuẫn với (3) (vì $$2m \ne m + d$$).

Như vậy, $$P(x, y)$$ là một đa thức thuần nhất bậc $$d$$; nghĩa là, ta có:

$$P(\alpha x, \alpha y) = \alpha^d \cdot P(x, y),$$

với mọi $$\alpha, x, y \in \mathbb{R}$$.

Do đó, với mọi $$x, y \ne 0$$, ta có:

$$P(x, y) = y^d \cdot P\left(\frac{x}{y}, 1\right),$$

và

$$P(x^2 + y^2, axy) = (axy)^d \cdot P\left(\frac{x^2 + y^2}{axy}, 1\right)$$

(do $$a \ne 0$$). Vì thế, theo (2),

$$y^{2d} \cdot \left(P\left(\frac{x}{y}, 1\right)\right)^2 = c(axy)^d \cdot P\left(\frac{x^2 + y^2}{axy}, 1\right),$$

với mọi $$x, y \ne 0$$.

Suy ra

$$(P(x, 1))^2 = c \cdot a^d \cdot x^d \cdot P\left(\frac{x^2 + 1}{ax}, 1\right), \qquad (4)$$

với mọi $$x \ne 0$$.

Đặt $$G(x) = P(x, 1), x \in \mathbb{R}$$; ta có $$G(x)$$ là một đa thức của biến $$x$$, và có bậc không vượt quá $$d$$. Khi đó, (4) được viết lại dưới dạng:

$$(G(x))^2 = c \cdot a^d \cdot x^d \cdot G\left(\frac{x^2 + 1}{ax}\right), \qquad (5)$$

với mọi $$x \ne 0$$.

Ta sẽ chứng minh $$G(0) \ne 0$$. Thật vậy, giả sử ngược lại, $$G(0) = 0$$. Khi đó, đặt

$$G(x) = x^k \cdot H(x), \qquad (6)$$

trong đó, $$k$$ là số bé nhất trong các bậc của các hạng tử của $$G(x)$$; ta có, $$k \ge 1$$ và $$H(0) \ne 0$$.

Thế (6) vào (5), ta được:

$$x^{2k} \cdot (H(x))^2 = c \cdot a^d \cdot x^d \cdot \left(\frac{x^2 + 1}{ax}\right)^k \cdot H\left(\frac{x^2 + 1}{ax}\right), \qquad (7)$$

với mọi $$x \ne 0$$.

Gọi $$s$$ là bậc của $$G(x)$$, ta có $$1 \le k \le s \le d$$. Khi đó, theo (6), bậc của $$H(x)$$ bằng $$s - k$$. Do đó, có thể viết $$H\left(\frac{x^2 + 1}{ax}\right)$$ dưới dạng:

$$H\left(\frac{x^2 + 1}{ax}\right) = \frac{F(x)}{x^{s - k}}, \qquad (8)$$

trong đó, $$F(x)$$ là một đa thức của biến $$x$$, và $$F(0) \ne 0$$. $$(9)$$

Thế (8) vào (7), ta được:

$$x^{2k} \cdot (H(x))^2 = c \cdot a^{d - k} \cdot x^{d - s} \cdot (x^2 + 1)^k \cdot F(x), \qquad (10)$$

với mọi $$x \ne 0$$.

Do đó, cho $$x \to 0$$, với lưu ý $$H(x)$$ và $$F(x)$$ liên tục tại $$0$$, từ (10) ta được $$F(0) = 0$$, mâu thuẫn với (9). Mâu thuẫn này cho ta điều muốn chứng minh.

Tiếp theo, không mất tính tổng quát, giả sử hệ số cao nhất của $$G(x)$$ bằng $$1$$. Khi đó, có thể viết $$G(x)$$ dưới dạng:

$$G(x) = \prod_{i=1}^n (x - r_i)^{s_i}, \qquad (11)$$

trong đó, $$r_1, r_2, \ldots, r_n, r_i \ne 0$$ với mọi $$i = 1, 2, \ldots, n$$, là tất cả các nghiệm (phức) đôi một phân biệt của $$G(x)$$, và $$s_1, s_2, \ldots, s_n$$ là $$n$$ số nguyên dương có tổng bằng $$s$$.

Từ đó, ta có:

$$a^s \cdot x^s \cdot G\left(\frac{x^2 + 1}{ax}\right) = \prod_{i=1}^n (x^2 - ar_i x + 1)^{s_i}, \qquad (12)$$

với mọi $$x \ne 0$$.

Thế (12) vào (5), ta được:

$$(G(x))^2 = c \cdot a^{d - s} \cdot x^{d - s} \cdot \prod_{i=1}^n (x^2 - ar_i x + 1)^{s_i},$$

với mọi $$x \ne 0$$.

Từ đây, do $$G(x)$$ có tất cả $$n$$ nghiệm (phức) khác $$0$$, đôi một phân biệt, nên phương trình

$$\prod_{i=1}^n (x^2 - ar_i x + 1)^{s_i} = 0 \qquad (13)$$

có tất cả $$n$$ nghiệm (phức) khác $$0$$, đôi một phân biệt.

Do với mọi $$i \ne j, r_i \ne r_j$$, nên với mọi $$i \ne j$$, hai tam thức bậc hai $$x^2 - ar_i x + 1$$ và $$x^2 - ar_j x + 1$$ không có nghiệm chung. Vì thế, từ (13) suy ra, với mọi $$i = 1, 2, \ldots, n$$, tam thức bậc hai $$x^2 - ar_i x + 1$$ có nghiệm kép. Do đó

$$(ar_i)^2 - 4 = 0, \text{ với mọi } i = 1, 2, \ldots, n.$$

Suy ra

$$r_i = \pm \frac{2}{a}, \text{ với mọi } i = 1, 2, \ldots, n.$$

Mà $$r_1, r_2, \ldots, r_n$$ đôi một phân biệt, nên phải có $$n \le 2$$. Vì thế, theo (11), ta có:

$$G(x) = \left(x - \frac{2}{a}\right)^u \left(x + \frac{2}{a}\right)^v,$$

trong đó, $$u, v$$ là các số tự nhiên có tổng bằng $$s$$.

Suy ra

$$(G(x))^2 = \left(x - \frac{2}{a}\right)^{2u} \left(x + \frac{2}{a}\right)^{2v}, \text{ với mọi } x \in \mathbb{R},$$

và

$$G\left(\frac{x^2 + 1}{ax}\right) = \frac{1}{a^s x^s}(x - 1)^{2u}(x + 1)^{2v},$$

với mọi $$x \ne 0$$. Do đó, theo (5), ta có:

$$\left(x - \frac{2}{a}\right)^{2u} \left(x + \frac{2}{a}\right)^{2v} = c \cdot a^{d - s} \cdot x^{d - s} \cdot (x - 1)^{2u}(x + 1)^{2v},$$

với mọi $$x \ne 0$$. Suy ra, $$a \in \{-2; 2\}$$.

Ngược lại, với $$a \in \{-2; 2\}$$ chọn $$Q(x, y) \equiv 1$$ và $$P(x, y) = x^2 - y^2$$, ta có:

$$Q(x, y) \cdot P(x^2 + y^2, \pm 2xy) = (x^2 + y^2)^2 - 4x^2y^2 = (x^2 - y^2)^2 = (P(x, y))^2,$$

với mọi $$x, y \in \mathbb{R}$$.

- Vậy, tóm lại, tất cả các số thực $$a$$ cần tìm, theo yêu cầu đề bài, là: $$a = -2, a = 0$$ và $$a = 2$$.

### Bình luận và Nhận xét

1. Bài đã ra là một bài toán khá nặng về kỹ thuật xử lý các tình huống liên quan đến đa thức nhiều biến. Vì thế, đây là một bài toán khó, đối với các bạn học sinh cấp THPT (kể cả học sinh chuyên Toán).
2. Cho đến thời điểm bản thảo lên trang, Tạp chí vẫn chưa nhận được lời giải nào cho bài đã ra, từ bạn đọc.

*Trần Nam Dũng*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

### Khối THCS

- Trường **THCS Đan Phượng**, Huyện Đan Phượng, Tp. Hà Nội: *Đoàn Trí Anh* (lớp 7A; P561).
- Trường **THCS Sơn Đồng**, Huyện Hoài Đức, Tp. Hà Nội: *Nguyễn Đăng Dũng* (lớp 9A1; P562).
- Trường **TH, THCS Victoria Thăng Long**, Huyện Thanh Oai, Tp. Hà Nội: *Phạm Minh Anh* (lớp 8V1; P567, P568).
- Trường **TH, THCS & THPT Archimedes Đông Anh**, Tp. Hà Nội: *Trần Việt Anh* (lớp 8C1; P561, P565, P567, P568).
- Trường **THCS Lê Văn Tám**, Tp. Hồ Chí Minh: *Lê Khánh Linh* (lớp 7; P561).
- Trường **Trung học Thực hành Sài Gòn**, Tp. Hồ Chí Minh: *Nguyễn Hoàng Trung* (lớp 9A4; P568).
- Trường **THCS Long Bình Điền**, Tỉnh Tiền Giang: *Võ Trần Tiến* (lớp 8⁵; P561).
- Trường **THCS Trần Mai Ninh**, Tp. Thanh Hóa, Tỉnh Thanh Hóa: *Nguyễn Văn Đức Quảng* (lớp 8A; P561).
- Trường **THCS Ngoại ngữ**, ĐH Ngoại ngữ – ĐHQG Hà Nội: *Trần Quốc Khang* (lớp 7A2; P561).

### Khối THPT

- Trường **THPT Thốt Nốt**, Tp. Cần Thơ: *Nguyễn Khang* (lớp 10A1; P561, P568).
- Trường **THPT chuyên Nguyễn Quang Diêu**, Tỉnh Đồng Tháp: *Nguyễn Trần Gia Bảo* (lớp 10T1; P561, P565), *Nguyễn Hữu Phúc* (lớp 11T1; P561), *Lâm Nhật Tiến* (lớp 10T1; P564).
- Trường **THPT chuyên Nguyễn Huệ**, Tp. Hà Nội: *Lê Ngọc Tùng* (lớp 12T1; P562, P565, P566, P567, P568).
- Trường **THPT Gia Định**, Tp. Hồ Chí Minh: *Thái Hoàng Yến Nhi* (lớp 11CT; P561, P565, P566, P567, P568), *Nguyễn Hà Ngọc Uyên* (lớp 11CT; P568).
- Trường **THPT Dương Quảng Hàm**, Tỉnh Hưng Yên: *Lê Hồng Nhung* (lớp 11A8; P561).
- Trường **THPT chuyên Hưng Yên**, Tỉnh Hưng Yên: *Phạm Thị Minh Ánh* (lớp 10 Toán 1; P568), *Trần Hữu Dương* (lớp 10 Toán 1; P567), *Nguyễn Gia Khánh* (lớp 10 Toán 1; P567, P568, P569), *Nguyễn Văn Khiêm* (lớp 10 Toán 1; P568), *Hà Vinh Quang* (lớp 12 Toán 1; P567, P568), *Trần Văn Quân* (lớp 12 Toán 1; P561, P562, P564, P565, P566, P567, P568, P569), *Phạm Văn Thông* (lớp 12 Toán 1; P564, P569).
- Trường **THPT chuyên Bảo Lộc**, Tỉnh Lâm Đồng: *Lê Hoàng Vũ* (lớp 12T; P561, P565, P568, P569).
- Trường **THPT chuyên Thăng Long**, Tỉnh Lâm Đồng: *Nguyễn Anh Khoa* (lớp 10 Toán; P561, P567), *Trần Nguyễn Anh Thư* (lớp 11 Toán; P564), *Nguyễn Thị Đoan Trang* (lớp 10 Toán; P561), *Trần Tuấn Vỹ* (lớp 10 Toán; P567, P568).
- Trường **THPT chuyên Hạ Long**, Tỉnh Quảng Ninh: *Nguyễn Thu Hương* (lớp 12 Toán; P568, P569).
- Trường **THPT chuyên Lê Quý Đôn**, Tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 12 Toán; P569).
- Trường **THPT chuyên Quốc học Huế**, Tỉnh Thừa Thiên – Huế: *Từ Nguyễn Đức Anh* (lớp 11 Toán 1; P561, P564), *Văn Ngọc Bình* (lớp 11 Toán 1; P561), *Lê Cảnh Nhật Minh* (lớp 11 Toán 2; P561), *Nguyễn Kỳ Nam* (lớp 11 Toán 1; P561), *Nguyễn Hoàng Ngọc* (lớp 11 Toán 1; P561), *Nguyễn Đình Khải Nguyên* (lớp 10 Toán 2; P567), *Đỗ Đại Phong* (lớp 10 Toán 1; P569), *Nguyễn Đăng Anh Tuấn* (lớp 10 Toán 2; P567), *Trần Thị Thanh Thư* (lớp 11 Toán 1; P561, P564, P568).
- Trường **THPT chuyên Khoa học tự nhiên**, ĐH Khoa học tự nhiên – ĐHQG Hà Nội: *Nguyễn Cung Thành* (lớp 10A1 Toán; P567).
- Trường **Phổ thông Năng khiếu**, ĐHQG Tp. Hồ Chí Minh: *Lê Nam Khánh* (lớp 10; P567).
