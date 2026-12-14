---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P481–P490)"
pages: "34-42"
lang: vi
permalink: /pi/tap5-so06/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P481.** *(Mức B)* Hãy so sánh hai số:

$$A = 2021^{987} \quad \text{và} \quad B = 43 \cdot 2019^{987}.$$

*Lời giải (theo lời giải của tác giả bài toán).*

Trước hết, dễ thấy, với mọi số nguyên dương $$n$$, ta luôn có:

$$\frac{n+4}{n+2} < \frac{n+2}{n}.$$

Do đó

$$\begin{aligned}
\left(\frac{2021}{2019}\right)^{987} &< \frac{2021}{2019} \cdot \left(\frac{2019}{2017}\right)^{986} \\
&< \frac{2021}{2019} \cdot \frac{2019}{2017} \cdot \left(\frac{2017}{2015}\right)^{985} \\
&< \dots < \frac{2021}{2019} \cdot \frac{2019}{2017} \cdot \frac{2017}{2015} \cdots \frac{51}{49} \cdot \frac{49}{47} = \frac{2021}{47} = 43.
\end{aligned}$$

Suy ra, $$A = 2021^{987} < 43 \cdot 2019^{987} = B$$.

*Bình luận và Nhận xét.*

1. Trong số các lời giải cho bài toán, mà Tòa soạn nhận được từ bạn đọc, chỉ có hai lời đúng. Các lời giải còn lại sai, vì người giải đã mắc một trong các lỗi sau đây:
   - Khẳng định $$A > B$$ (và không giải thích vì sao);
   - Lời giải, về thực chất, chỉ là phát biểu lại bài đã ra dưới dạng tương đương;
   - Chứng minh sai kết quả sau: “Cho $$a, b$$ là hai số nguyên dương, với $$a < b$$. Khi đó, với mọi số nguyên dương $$n$$, ta có: $$\frac{a}{b} > \frac{a-2n}{b-2n}$$.”
2. Cả hai bạn có lời giải đúng đều sử dụng các công cụ quá mạnh để giải bài toán (công thức nhị thức Newton, định lí Lagrange cho hàm số liên tục và khả vi trên một đoạn).

*Lê Huy*

---

**P482.** *(Mức B)* Cho $$n$$ là một số nguyên và là tích của ba số nguyên tố phân biệt. Biết rằng, tổng tất cả các ước nguyên dương của $$n$$ bằng $$2n + 12$$. Chứng minh rằng, $$n$$ chia hết cho $$6$$.

*Lời giải (dựa theo đa số lời giải Tòa soạn nhận được).*

Theo giả thiết, $$n = pqr$$, trong đó, $$p, q, r$$ là ba số nguyên tố đôi một phân biệt, sao cho

$$1 + p + q + r + pq + qr + rp + pqr = 2pqr + 12. \qquad (1)$$

Ta có:

$$(1) \iff (p+1)(q+1)(r+1) = 2(n+6). \qquad (2)$$

Vì $$p, q, r$$ là ba số nguyên tố phân biệt nên trong chúng, phải có ít nhất hai số lẻ. Do đó, trong ba số $$p+1, q+1$$ và $$r+1$$, có ít nhất hai số chẵn. Suy ra, $$(p+1)(q+1)(r+1)$$ chia hết cho $$4$$. Vì thế, từ $$(2)$$, ta có $$n+6$$ chia hết cho $$2$$; suy ra, $$n$$ chia hết cho $$2$$. $$(3)$$

Từ $$(3)$$ suy ra, trong ba số $$p, q, r$$ phải có một số bằng $$2$$; do đó, trong ba số $$p+1, q+1$$ và $$r+1$$, có một số bằng $$3$$. Suy ra, $$(p+1)(q+1)(r+1)$$ chia hết cho $$3$$. Vì thế, từ $$(2)$$, ta có $$n+6$$ chia hết cho $$3$$; suy ra, $$n$$ chia hết cho $$3$$.

Từ đây và $$(3)$$, do $$2$$ và $$3$$ nguyên tố cùng nhau, hiển nhiên suy ra $$n$$ chia hết cho $$6$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

Tòa soạn đã nhận được rất nhiều lời giải cho bài toán, từ bạn đọc. Trong số các lời giải này, chỉ có một lời giải không được chấp nhận là lời giải hoàn chỉnh, do người giải bài chỉ nêu ra, mà không chứng minh, $$n$$ chia hết cho $$2$$.

*Lưu Thị Thanh Hà*

---

**P483.** *(Mức B)* Xét bảy số thực $$a_1, a_2, \dots, a_6, a_7$$ thỏa mãn

$$a_{n+1} = \lvert a_n \rvert - \lvert a_n - 2 \rvert,$$

với mọi $$n = 1, 2, \dots, 6$$. Biết rằng, $$a_7 = 1$$ và $$a_1 = \frac{p}{q}$$, với $$p, q$$ là hai số nguyên dương, nguyên tố cùng nhau. Hãy tìm $$a_1$$.

*Lời giải (dựa theo lời giải của các bạn Lê Nhật Khôi, lớp 10T1, trường THPT chuyên Nguyễn Quang Diệu, tỉnh Đồng Tháp, và Bùi Huy Tài, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Ta biết rằng, với $$a, b$$ là hai số thực tùy ý, luôn có:

$$\lvert a - b \rvert \ge \lvert a \rvert - \lvert b \rvert.$$

Do đó, với mọi $$n = 1, 2, \dots, 6$$, ta có:

$$a_{n+1} = \lvert a_n \rvert - \lvert a_n - 2 \rvert \le \lvert a_n \rvert - \lvert a_n \rvert + 2 = 2.$$

Nhận thấy, nếu tồn tại $$k \in \{1; 2; \dots; 6\}$$ sao cho $$a_k < 0$$ thì

$$a_{k+1} = \lvert a_k \rvert - \lvert a_k - 2 \rvert = -a_k + a_k - 2 = -2 < 0.$$

Do đó, nếu tồn tại $$k \in \{1; 2; \dots; 6\}$$ sao cho $$a_k < 0$$ thì $$a_7 < 0$$, mâu thuẫn với giả thiết $$a_7 = 1$$. Vì thế, ta có $$a_n \ge 0$$ với mọi $$n = 1, 2, \dots, 6$$.

Như vậy, $$0 \le a_n \le 2$$ với mọi $$n = 1, 2, \dots, 6$$. Do đó

$$a_{n+1} = \lvert a_n \rvert - \lvert a_n - 2 \rvert = a_n + a_n - 2 = 2a_n - 2,$$

với mọi $$n = 1, 2, \dots, 6$$. Vì thế

$$a_{n+1} - 2 = 2(a_n - 2),$$

với mọi $$n = 1, 2, \dots, 6$$. Suy ra

$$a_{n+1} - 2 = 2^n(a_1 - 2),$$

với mọi $$n = 1, 2, \dots, 6$$. Do đó, ta có:

$$a_7 - 2 = 2^6(a_1 - 2);$$

suy ra

$$a_1 = \frac{a_7 - 2}{2^6} + 2 = \frac{1 - 2}{2^6} + 2 = \frac{127}{64}.$$

Ta có điều phải tìm theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Từ lời giải trên, hiển nhiên thấy:
   - Giả thiết về $$a_1$$, đã nêu trong đề bài, là một giả thiết thừa.
   - Có thể thay số $$7$$ trong bài ra bởi một số nguyên dương $$m$$ tùy ý; khi đó, để tìm được giá trị của $$a_1$$, cần cho biết giá trị của $$a_m$$.
2. Tất cả các lời giải cho bài toán, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

*Nguyễn Khắc Minh*

---

**P484.** *(Mức B)* Cho $$x, y, z$$ là các số thực dương thỏa mãn

$$x + y + z = \frac{x}{y} + \frac{y}{z} + \frac{z}{x}.$$

Chứng minh rằng

$$x^3 + y^3 + z^3 \ge x^2 + y^2 + z^2.$$

*Lời giải 1 (của các bạn Nguyễn Cung Thành, lớp 9A3, trường THCS Đại Kim, Hà Nội, và Lê Đình Minh Quân, lớp 10CT, trường THPT Gia Định, Tp. Hồ Chí Minh).*

Từ giả thiết, và theo bất đẳng thức Cauchy, ta có:

$$x + y + z = \frac{x}{y} + \frac{y}{z} + \frac{z}{x} \ge 3\sqrt[3]{\frac{x}{y} \cdot \frac{y}{z} \cdot \frac{z}{x}} = 3. \qquad (*)$$

Tiếp theo, ta có:

$$x^3 - x^2 - x + 1 = (x-1)^2(x+1) \ge 0;$$

suy ra, $$x^3 - x^2 \ge x - 1$$.

Bằng cách hoàn toàn tương tự, ta cũng có:

$$y^3 - y^2 \ge y - 1 \quad \text{và} \quad z^3 - z^2 \ge z - 1.$$

Từ đó, ta được:

$$(x^3 + y^3 + z^3) - (x^2 + y^2 + z^2) \ge (x + y + z) - 3 \ge 0 \quad (\text{do } (*)).$$

Vì thế, $$x^3 + y^3 + z^3 \ge x^2 + y^2 + z^2$$.

Dễ thấy, dấu đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$.

*Lời giải 2 (của bạn Nguyễn Thân Hiển, lớp 10 Toán 1, trường THPT chuyên Lương Văn Chánh, Phú Yên).*

Từ giả thiết, và theo bất đẳng thức Bunhiacôpxki, ta có:

$$x + y + z = \frac{x^2}{xy} + \frac{y^2}{yz} + \frac{z^2}{zx} \ge \frac{(x+y+z)^2}{xy + yz + zx}.$$

Từ đó, do $$x, y, z > 0$$, suy ra

$$xy + yz + zx \ge x + y + z;$$

mà

$$x^2 + y^2 + z^2 \ge xy + yz + zx,$$

nên

$$x^2 + y^2 + z^2 \ge x + y + z.$$

Từ đó, áp dụng bất đẳng thức Bunhiacôpxki cho hai bộ ba số, $$(\sqrt{x^3}, \sqrt{y^3}, \sqrt{z^3})$$ và $$(\sqrt{x}, \sqrt{y}, \sqrt{z})$$, ta được:

$$(x^3 + y^3 + z^3)(x + y + z) \ge (x^2 + y^2 + z^2)^2 \ge (x^2 + y^2 + z^2)(x + y + z).$$

Do đó, $$x^3 + y^3 + z^3 \ge x^2 + y^2 + z^2$$.

*Bình luận và Nhận xét.*

Tòa soạn đã nhận được rất nhiều lời giải cho bài toán, từ bạn đọc. Tất cả các lời giải đó đều là lời giải đúng.

*Lê Huy*

---

**P485.** *(Mức B)* Xét $$200$$ viên bi, mà mỗi viên bi có một màu và tổng số màu của tất cả $$200$$ viên bằng $$20$$. Một viên bi được gọi là đặc biệt, nếu trong $$199$$ viên bi còn lại, có không quá $$4$$ viên cùng màu với nó. Hỏi, trong số $$200$$ viên bi, có thể có tối đa bao nhiêu viên đặc biệt?

*Lời giải (theo đại đa số lời giải Tòa soạn nhận được).*

Ta gọi một màu là màu “cá biệt” nếu có ít nhất một viên bi đặc biệt có màu đó.

Từ định nghĩa “viên bi đặc biệt”, hiển nhiên thấy, tất cả các viên bi có cùng một màu cá biệt đều là viên đặc biệt; do đó, mỗi màu cá biệt có không quá $$5$$ viên. Vì thế, nếu tất cả $$20$$ màu của $$200$$ viên bi đều là màu cá biệt thì tổng số viên bi không vượt quá $$5 \cdot 20 = 100$$ viên, trái với giả thiết. Suy ra, trong $$20$$ màu của $$200$$ viên bi, chỉ có thể có tối đa $$19$$ màu cá biệt; dẫn tới, tổng số viên bi đặc biệt không vượt quá $$5 \cdot 19 = 95$$ viên.

Xét $$200$$ viên bi có tổng số màu bằng $$20$$, và trong $$20$$ màu đó, có $$19$$ màu mà mỗi màu có đúng $$5$$ viên, màu còn lại có $$105$$ viên. Rõ ràng, trong $$200$$ viên bi này, có $$95$$ viên đặc biệt.

Vậy trong số $$200$$ viên bi có tổng số màu bằng $$20$$, có thể có tối đa $$95$$ viên đặc biệt.

*Bình luận và Nhận xét.*

Tòa soạn đã nhận được nhiều lời giải cho bài toán, từ bạn đọc. Trong số các lời giải đó, có một số lời giải chưa đúng, do người giải bài hoặc chưa chứng minh số viên bi đặc biệt không vượt quá $$95$$, hoặc chưa chỉ ra $$200$$ viên bi mà trong đó có $$95$$ viên đặc biệt.

*Nguyễn Khắc Minh*

---

**P486.** *(Mức B)* Cho hình vuông $$ABCD$$. Gọi $$E$$ là điểm đối xứng với $$C$$ qua $$B$$; $$F$$ là điểm đối xứng với $$C$$ qua $$D$$. Gọi $$H$$ là hình chiếu vuông góc của $$B$$ trên $$DE$$. Chứng minh $$FH$$ tiếp xúc với đường tròn nội tiếp hình vuông $$ABCD$$.

*Lời giải (dựa theo lời giải của bạn Tạ Ngọc Hiếu, lớp 8C1, Archimedes Academy, Cầu Giấy, Hà Nội).*

![Hình vẽ bài P486](/public/pi/tap5-so06/figures/fig22-p486.svg)

Gọi $$O$$ là tâm đường tròn nội tiếp hình vuông $$ABCD$$; dưới đây, ta kí hiệu $$(O)$$ là đường tròn vừa nêu.

Dựng hình vuông $$CEGF$$. Gọi $$N$$ là trung điểm của $$GF$$, và gọi $$I$$ là giao điểm của $$CN$$ và $$DE$$.

Để chứng minh khẳng định của bài ra, ta sẽ chứng minh khoảng cách từ $$O$$ đến đường thẳng $$FH$$ bằng bán kính của $$(O)$$.

Do $$(O)$$ nội tiếp hình vuông $$ABCD$$ nên bán kính của nó bằng khoảng cách từ $$O$$ đến $$FC$$. Vì thế, để chứng minh điều vừa nêu trên, ta sẽ chứng minh $$O$$ cách đều $$FC$$ và $$FH$$. $$(1)$$

Từ các giả thiết của bài toán, và do $$CEGF$$ là hình vuông, suy ra, $$BE = DC$$, $$EG = CE$$, và

$$\angle BEG = \angle DCE = 90^\circ;$$

do đó, $$\triangle BEG = \triangle DCE$$ (c.g.c.). Suy ra

$$\angle GBE = \angle EDC = 90^\circ - \angle CED;$$

vì thế, $$\angle GBE + \angle CED = 90^\circ$$. Suy ra, $$BG \perp DE$$; do đó, ba điểm $$B, G, H$$ thẳng hàng.

Do $$CEGF$$ là hình vuông và $$B, N$$ tương ứng là trung điểm của $$CE, GF$$, nên $$BC \parallel GN$$ và $$BC = GN$$. Do đó, $$BCGN$$ là một hình bình hành; suy ra, $$BG \parallel CN$$. Mà $$BG \perp DE$$ nên $$CN \perp DE$$. $$(2)$$

Do $$\angle BCD = \angle BHD = 90^\circ$$ nên tứ giác $$BHDC$$ nội tiếp đường tròn đường kính $$BD$$. $$(3)$$

Suy ra

$$\angle CHI = \angle CHD = \angle CBD = 45^\circ.$$

Mà $$\angle HIC = 90^\circ$$ (theo $$(2)$$) nên tam giác $$HIC$$ vuông cân tại $$I$$; suy ra, $$IH = IC$$. $$(4)$$

Do $$\angle NFD = \angle NID = 90^\circ$$ nên $$DINF$$ là tứ giác nội tiếp. Từ đây, với lưu ý $$ANFD$$ là hình vuông, ta có:

$$\angle FIN = \angle FDN = 45^\circ,$$

$$\angle FID = \angle FND = 45^\circ.$$

Do đó

$$\angle FIH = 180^\circ - \angle FID = 180^\circ - 45^\circ = 180^\circ - \angle FIN = \angle FIC. \qquad (5)$$

Từ $$(4)$$ và $$(5)$$ suy ra, $$\triangle FIH = \triangle FIC$$ (c.g.c.). Vì thế, $$FH = FC$$ và $$\angle HFI = \angle CFI$$. Do đó, $$HFC$$ là tam giác cân tại $$F$$ và $$FI$$ là phân giác trong của $$\angle HFC$$; suy ra, $$FI$$ cũng là đường trung trực của $$HC$$. Mà $$OH = OC$$ (do $$(3)$$) nên $$O$$ thuộc $$FI$$; bởi thế, $$FO$$ là phân giác trong của $$\angle HFC$$. Suy ra, $$O$$ cách đều $$FC$$ và $$FH$$.

$$(1)$$ được chứng minh, và do đó, ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Từ lời giải của mình, bạn *Nguyễn Huy Hoàng* (lớp 11T, trường THPT chuyên Lê Quí Đôn, Bình Định) đã đề xuất phiên bản “tối giản” của bài đã ra, như sau:
   *Bài toán.* Gọi $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ có $$AB = 3, AC = 4$$ và $$BC = 5$$. Đường tròn tâm $$I$$ bán kính $$IA$$ cắt cạnh $$BC$$ tại $$D$$ và $$E$$ ($$E$$ nằm giữa $$D$$ và $$C$$). Chứng minh rằng, $$E$$ là trung điểm của $$CD$$, và $$AOEC$$ là tứ giác nội tiếp.
   Theo người chấm bài này, đề xuất nêu trên là một đề xuất hay.
2. Tất cả các lời giải cho bài toán, mà Tòa soạn đã nhận được từ bạn đọc, đều là lời giải đúng.

*Hạ Vũ Anh*

---

**P487.** *(Mức A)* Kí hiệu $$S$$ là tập hợp tất cả các số thực lớn hơn $$1$$. Cho hàm số $$f: S \to \mathbb{R}$$ thỏa mãn: Với mọi $$x, y \in S$$, nếu $$\lvert x - y \rvert \le \frac{1}{2021}$$ thì $$\lvert f(x) - f(y) \rvert \le 2021$$. Chứng minh rằng, tồn tại số thực dương $$c$$, sao cho $$\lvert f(x) \rvert \le cx$$ với mọi $$x \in S$$.

*Lời giải (phỏng theo cách giải của bạn Trần Văn Quân, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Xét $$u, v \in S$$ thỏa mãn $$u < v \le 2$$. Đặt $$d = v - u$$. Hiển nhiên có $$d < 1$$, và do đó, $$\frac{d}{2021} < \frac{1}{2021}$$. Vì thế, theo giả thiết của bài ra, ta có:

$$\begin{aligned}
\lvert f(u) - f(v) \rvert &\le \left\lvert f(u) - f\left(u + \frac{d}{2021}\right)\right\rvert + \left\lvert f\left(u + \frac{d}{2021}\right) - f\left(u + \frac{2d}{2021}\right)\right\rvert + \dots \\
&\quad + \left\lvert f\left(u + \frac{2020d}{2021}\right) - f(v)\right\rvert \\
&\le 2021 + \dots + 2021 = 2021^2.
\end{aligned}$$

Suy ra, với mọi $$x \in (1; 2]$$, ta có:

$$\lvert f(x) \rvert \le \lvert f(2) \rvert + 2021^2.$$

Do đó, $$\frac{\lvert f(x) \rvert}{x} < \lvert f(2) \rvert + 2021^2$$, với mọi $$x \in (1; 2]$$.

Đặt $$c_0 = \max\{\lvert f(2) \rvert + 2021^2, 2021^2\}$$. Theo điều vừa nêu trên, ta có

$$\lvert f(x) \rvert < c_0 x, \quad \text{với mọi } x \in (1; 2]. \qquad (1)$$

Tiếp theo, xét $$x$$ tùy ý thuộc $$(2; +\infty)$$. Đặt $$[x] = a$$, và viết $$\{x\}$$ dưới dạng $$\{x\} = \frac{b}{2021} + \varepsilon$$, với $$b \in \mathbb{N}$$, $$b \le 2020$$, và $$0 \le \varepsilon < \frac{1}{2021}$$.

Do $$x \in (2; +\infty)$$ nên $$a \ge 2$$. Vì thế, ta có:

$$\begin{aligned}
\lvert f(x) \rvert &\le \lvert f(x) - f(x - \varepsilon)\rvert + \left\lvert f(x - \varepsilon) - f\left(x - \varepsilon - \frac{1}{2021}\right)\right\rvert + \dots \\
&\quad + \left\lvert f\left(x - \varepsilon - \frac{b-1}{2021}\right) - f(a)\right\rvert + \left\lvert f(a) - f\left(a - \frac{1}{2021}\right)\right\rvert \\
&\quad + \left\lvert f\left(a - \frac{1}{2021}\right) - f\left(a - \frac{2}{2021}\right)\right\rvert + \dots + \left\lvert f\left(2 + \frac{1}{2021}\right) - f(2)\right\rvert + \lvert f(2)\rvert \\
&\le 2021 + b \cdot 2021 + (a - 2) \cdot 2021^2 + \lvert f(2) \rvert \\
&= 2021^2 \left(\frac{b+1}{2021} + a - 2\right) + \lvert f(2) \rvert \\
&< c_0\left(\frac{b+1}{2021} + a - 2\right) + 2c_0 \\
&= c_0\left(\frac{b+1}{2021} + a\right) < c_0\left(\frac{2b}{2021} + 2\varepsilon + 2a\right) = 2c_0 x.
\end{aligned}$$

Do $$x$$ tùy ý nên ta có:

$$\lvert f(x) \rvert < 2c_0 x, \quad \text{với mọi } x \in (2; +\infty). \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, hiển nhiên suy ra điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Bài đã ra là một bài toán cơ bản và đẹp.
2. Tòa soạn đã nhận được hai lời giải cho bài toán, từ bạn đọc. Trong hai lời giải này, chỉ có lời giải của bạn *Trần Văn Quân* có thể chấp nhận là lời giải đúng, nếu bỏ qua một số sai sót nhỏ. Lời giải còn lại là một lời giải sai, do người giải bài đã sử dụng một khẳng định sai, như sau:
   *“Với mọi số thực $$x_0 > 1$$, luôn chọn được số thực $$y > 1$$ sao cho hai điều kiện sau được đồng thời thỏa mãn:*
   $$\lvert y - 2 \rvert \le \frac{1}{2021} \quad \text{và} \quad \lvert y - x_0 \rvert \le \frac{1}{2021}.$$*”*
   *(Do ta có $$\lvert x_0 - 2 \rvert \le \lvert x_0 - y \rvert + \lvert y - 2 \rvert$$ nên với $$x_0$$ đủ lớn (chẳng hạn, $$x_0 = 3$$), sẽ không thể tồn tại $$y$$ thỏa mãn đồng thời hai điều kiện nêu ở khẳng định trên.)*

*Trần Nam Dũng*

---

**P488.** *(Mức A)* Tìm tất cả các số nguyên tố $$p$$ có tính chất:

$$1^2 \cdot 2^4 \cdot 3^6 \cdots (p-1)^{2(p-1)} \equiv 1 \pmod{p}.$$

*Lời giải (dựa theo đa số lời giải Tòa soạn nhận được).*

Dễ thấy, số nguyên tố $$p = 2$$ thỏa mãn yêu cầu đề bài.

Xét số nguyên tố $$p > 2$$.

Do $$p$$ là số lẻ và với mọi số nguyên $$a$$, luôn có $$a \equiv -(p-a) \pmod{p}$$, nên

$$\begin{aligned}
\prod_{i=1}^{p-1} i^{2i} &\equiv \left(\prod_{i=1}^{\frac{p-1}{2}} i^{2i}\right)\left(\prod_{i=\frac{p+1}{2}}^{p-1} (p-i)^{2i}\right) \\
&\equiv \left(\prod_{i=1}^{\frac{p-1}{2}} i^{2i}\right)\left(\prod_{i=1}^{\frac{p-1}{2}} i^{2(p-i)}\right) \\
&\equiv \prod_{i=1}^{\frac{p-1}{2}} i^{2p} \equiv \left(\prod_{i=1}^{\frac{p-1}{2}} i\right)^{2p} \pmod{p}. \qquad (1)
\end{aligned}$$

Do $$p$$ là số nguyên tố nên theo định lí Wilson, ta có:

$$\begin{aligned}
\left(\prod_{i=1}^{\frac{p-1}{2}} i\right)^2 &\equiv \left(\prod_{i=1}^{\frac{p-1}{2}} i\right)\left(\prod_{i=1}^{\frac{p-1}{2}} (-1)(p-i)\right) \\
&\equiv (-1)^{\frac{p-1}{2}} (p-1)! \\
&\equiv (-1)^{\frac{p+1}{2}} \pmod{p}. \qquad (2)
\end{aligned}$$

Từ $$(1)$$ và $$(2)$$, suy ra

$$\prod_{i=1}^{p-1} i^{2i} \equiv (-1)^{\frac{p(p+1)}{2}} \pmod{p}.$$

Vì thế, số nguyên tố $$p > 2$$ thỏa mãn yêu cầu đề bài khi và chỉ khi

$$(-1)^{\frac{p(p+1)}{2}} \equiv 1 \pmod{p}. \qquad (3)$$

Hiển nhiên, ta có $$(3)$$ khi và chỉ khi $$\frac{p(p+1)}{2}$$ là một số chẵn. Do $$p$$ là số lẻ nên ta có điều vừa nêu khi và chỉ khi $$p$$ có dạng $$p = 4k + 3$$, $$k \in \mathbb{N}$$.

Vậy, tóm lại, tất cả các số nguyên tố $$p$$ cần tìm, theo yêu cầu đề bài, là: $$2$$ và tất cả các số nguyên tố có dạng $$4k + 3$$, $$k \in \mathbb{N}$$.

*Bình luận và Nhận xét.*

Rất tiếc, trong số các lời giải cho bài toán, mà Tòa soạn nhận được từ bạn đọc, có hai lời giải chưa đúng, do người giải bài hoặc chưa tìm ra dạng tường minh của $$p$$, hoặc mới chỉ xét điều kiện đủ đối với $$p$$.

*Lưu Thị Thanh Hà*

---

**P489.** *(Mức A)* Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, với $$AB < AC$$. Một đường tròn tâm $$K$$, đi qua hai điểm $$B, C$$, cắt các cạnh $$AC, AB$$ lần lượt tại $$E, F$$ ($$E, F$$ không trùng với đỉnh tam giác). Gọi $$H$$ là giao điểm của $$BE$$ và $$CF$$; $$S$$ là giao điểm của $$EF$$ và $$BC$$. $$G$$ là hình chiếu vuông góc của $$S$$ trên đường thẳng $$OH$$. Đường thẳng $$AK$$ cắt $$(O)$$ tại điểm thứ hai $$D$$. Chứng minh rằng, bốn điểm $$A, G, D, S$$ cùng thuộc một đường tròn.

*Lời giải (theo ý tưởng giải của các bạn Ngô Văn Thông, lớp 11T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh, và Tô Gia Bảo, lớp 11 Toán, trường THPT chuyên Thăng Long, tỉnh Lâm Đồng).*

![Hình 1 bài P489](/public/pi/tap5-so06/figures/fig23-p489-hinh1.svg)

*Hình 1.*

Gọi $$M$$ là giao điểm thứ hai của đường tròn $$(AEF)$$ và đường tròn $$(O)$$ (xem Hình 1). Ta có, $$M$$ là điểm Miquel của tứ giác toàn phần $$ABHECF$$, và ba điểm $$A, M, S$$ thẳng hàng. Hơn nữa, theo tính chất của điểm Miquel, ba điểm $$K, H, M$$ thẳng hàng và $$KH \perp SA$$. $$(1)$$

Kẻ đường kính $$AA'$$ của $$(O)$$. Gọi $$I$$ là điểm đối xứng với $$H$$ qua $$O$$. Ta có, tứ giác $$AHA'I$$ là một hình bình hành. Do đó, $$IA \parallel KH$$. Kết hợp với $$(1)$$, suy ra, $$SA \perp AI$$. Vì thế, đường tròn $$(ASG)$$ là đường tròn đường kính $$SI$$. $$(2)$$

![Hình 2 bài P489](/public/pi/tap5-so06/figures/fig24-p489-hinh2.svg)

*Hình 2.*

Gọi $$J$$ là điểm đối xứng với $$D$$ qua $$O$$, và gọi $$N$$ là giao điểm của $$SH$$ và $$DJ$$ (xem Hình 2). Ta có, $$DJ$$ là đường kính của $$(O)$$; vì thế, $$JA \perp AD$$. $$(3)$$

Áp dụng định lý Brokard cho tứ giác $$BCEF$$, nội tiếp đường tròn tâm $$K$$, ta được $$K$$ là trực tâm của tam giác $$SAH$$. Do đó, $$AK \perp SH$$, hay $$AD \perp SN$$. Kết hợp với $$(3)$$, suy ra, $$SN \parallel AJ$$.

Do đó, với lưu ý $$JAMD$$ là tứ giác nội tiếp, ta có:

$$\angle SND = \angle AJD = \angle SMD.$$

Suy ra, $$SMND$$ là tứ giác nội tiếp. Vì thế, gọi $$L$$ là giao điểm thứ hai của đường tròn $$(SMH)$$ và đường tròn $$(O)$$ (xem Hình 2), ta có:

$$\angle MLH = \angle MSH = \angle MSN = \angle MDN = \angle MDJ = \angle MLJ.$$

Suy ra, ba điểm $$L, H, J$$ thẳng hàng. Mà $$LS \perp LH$$ và $$LD \perp LJ$$ nên ba điểm $$S, L, D$$ thẳng hàng, và $$JH \perp SD$$. $$(4)$$

Từ cách xác định điểm $$J$$, ta có tứ giác $$DIJH$$ là một hình bình hành. Vì thế, $$ID \parallel JH$$. Kết hợp với $$(4)$$, suy ra, $$ID \perp SD$$. Do đó, $$D$$ thuộc đường tròn đường kính $$SI$$. $$(5)$$

Từ $$(2)$$ và $$(5)$$, ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Định lí Miquel và định lí Brokard là các kết quả quen thuộc đối với học sinh chuyên Toán. Bạn đọc có thể tìm thấy các định lí đó trong nhiều tài liệu; chẳng hạn, trong *Tài liệu chuyên Toán - Hình học 10*.
2. Tất cả các lời giải cho bài toán, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

*Hạ Vũ Anh*

---

**P490.** *(Mức A)* Cho $$P, Q$$ là hai tập hợp khác rỗng, rời nhau, và mỗi tập đều gồm các tài khoản facebook đôi một không phải là bạn bè. Một thao tác chỉnh sửa là một lần xóa bạn bè, hoặc một lần kết bạn giữa hai tài khoản. Một nhà quản lí các tài khoản trên muốn thực hiện một số lượng ít nhất các thao tác chỉnh sửa, để thay đổi tập $$P \cup Q$$ thành tập $$T \cup I$$ thỏa mãn: $$T$$ gồm những tài khoản đôi một là bạn bè, $$I$$ gồm những tài khoản đôi một không phải bạn bè, cũng như không có bất cứ mối quan hệ bạn bè nào với các tài khoản thuộc $$T$$. Giả sử trong $$T$$ có $$p$$ tài khoản thuộc $$P$$ và $$q$$ tài khoản thuộc $$Q$$, với $$p \ge q$$. Chứng minh rằng

a) $$p = q$$ hoặc $$p = q + 1$$.

b) Tồn tại một cách chỉnh sửa các tài khoản thuộc $$P \cup Q$$ bởi ít thao tác nhất để tạo thành tập $$T \cup I$$ như mong muốn. Hơn nữa, nếu ta xét thời điểm trước khi nhà quản lí thực hiện chỉnh sửa, thì mỗi tài khoản thuộc $$T \cap P$$ đều có quan hệ bạn bè với tất cả tài khoản thuộc $$T \cap Q$$, và $$\lvert T \cap P \rvert = \lvert T \cap Q \rvert$$.

*Lời giải (của tác giả bài toán).*

Ta xem các tài khoản facebook như các điểm trên mặt phẳng. Nếu $$2$$ điểm $$u, v$$ tương ứng với $$2$$ tài khoản có quan hệ bạn bè thì ta nối chúng lại. Như vậy ta được mô hình của đồ thị hai phía $$G = (P \cup Q, E)$$. Một thao tác chỉnh sửa được định nghĩa trong giả thiết là một thao tác xóa cạnh hoặc thêm cạnh giữa $$2$$ đỉnh. Nhà quản lý đã thực hiện một lượng ít nhất các thao tác để biến đổi $$G$$ thành $$G' = (V', E')$$ sao cho $$G'$$ bao gồm một đồ thị con đầy đủ với tập đỉnh $$T$$ và một tập các đỉnh cô lập $$I$$.

*Bổ đề:* Gọi $$G[T], \overline{G}[T]$$ lần lượt là đồ thị con của $$G, \overline{G}$$ cảm sinh bởi tập đỉnh $$T$$ (trong đó $$\overline{G}$$ là đồ thị bù của $$G$$). Với mỗi $$v \in T$$ ta gọi $$E_v(G[T])$$ và $$E_v(\overline{G}[T])$$ lần lượt là tập các cạnh liên thuộc của $$v$$ trong $$G[T]$$ và $$\overline{G}[T]$$. Khi đó $$\lvert E_v(G[T]) \rvert \ge \lvert E_v(\overline{G}[T]) \rvert$$.

*Chứng minh bổ đề:* Gọi $$v$$ là đỉnh bất kỳ thuộc $$T$$. Trước khi chỉnh sửa thì số đỉnh trong $$T \setminus \{v\}$$ mà kề với $$v$$ chính là $$\lvert E_v(G[T]) \rvert$$, số đỉnh trong $$T \setminus \{v\}$$ mà không kề với $$v$$ chính là $$\lvert E_v(\overline{G}[T]) \rvert$$.

Theo giả thiết, sau khi chỉnh sửa thì $$T$$ là tập gồm các đỉnh đôi một kề nhau, do đó việc chỉnh sửa này bao gồm tất cả các thao tác nối $$v$$ với bất kỳ đỉnh nào không kề với nó trong $$T$$. Giả sử rằng $$\lvert E_v(G[T]) \rvert < \lvert E_v(\overline{G}[T]) \rvert$$ khi đó việc xóa đi tất cả các cạnh nối từ $$v$$ đến các đỉnh còn lại trong $$T$$ sẽ ít thao tác hơn là việc nối $$v$$ với các đỉnh còn lại không kề với nó trong $$T$$. Điều này là mâu thuẫn với giả thiết (số thao tác chỉnh sửa là ít nhất để tạo thành đồ thị như mong muốn đó là một đồ thị đầy đủ và tập các đỉnh cô lập).

a) Trở lại bài toán, ta xét một đỉnh $$v \in P \cap T$$. Theo bổ đề ta có

$$q \ge \lvert E_v(G[T]) \rvert \ge \lvert E_v(\overline{G}[T]) \rvert \ge p - 1.$$

Từ đó suy ra $$p \ge q \ge p - 1$$ tức là $$p = q$$ hoặc $$q = p - 1$$.

b) Vì số đỉnh và số cạnh của đồ thị là hữu hạn nên tồn tại một cách chỉnh sửa $$G$$ bởi ít thao tác nhất mà tạo thành đồ thị $$G'$$ gồm đồ thị đầy đủ $$G'[T]$$ và tập đỉnh cô lập $$I$$.

Bây giờ ta sẽ chứng minh rằng mỗi đỉnh trong $$P \cap T$$ đều kề với mọi đỉnh trong $$Q \cap T$$. Thật vậy: giả sử tồn tại $$v \in P \cap T, u \in Q \cap T$$ sao cho $$u, v$$ không kề nhau (không có cạnh nối giữa chúng). Khi đó theo bổ đề thì

$$q - 1 \ge \lvert E_v(G[T]) \rvert \ge \lvert E_v(\overline{G}[T]) \rvert \ge p - 1 + 1.$$

Điều này có nghĩa là $$q - 1 \ge p$$ tức $$q > p$$ (mâu thuẫn).

Nếu $$p = q$$ thì ta có ngay điều phải chứng minh.

Nếu $$q = p - 1$$. Ta xét một đỉnh $$w$$ trong $$P \cap T$$, khi chỉnh sửa đồ thị $$G$$, thay vì việc nối $$w$$ với $$p - 1$$ đỉnh còn lại trong $$P \cap T$$ thì ta bỏ đi $$p - 1$$ cạnh nối từ $$w$$ đến các đỉnh trong $$Q \cap T$$ để $$w$$ trở thành cô lập. Và cách bỏ đi đỉnh $$w$$ này cũng là một cách chỉnh sửa $$G$$ thành $$G'$$ như mong muốn.

Như vậy ta có điều phải chứng minh.

*Bình luận và Nhận xét.*

Tòa soạn đã nhận được, từ bạn đọc, hai lời giải cho bài toán, và cả hai lời giải này đều là lời giải đúng.

*Hà Thanh*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*(Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.)*

### Khối THCS

- Trường THCS Phú Mỹ, Tỉnh Bình Dương: *Trần Hoài Bảo* (lớp 9A1; P483).
- Trường THCS Đại Kim, Tp. Hà Nội: *Nguyễn Cung Thành* (lớp 9A3; P484).
- Trường THCS Archimedes Academy, Quận Cầu Giấy, Tp. Hà Nội: *Tạ Ngọc Hiếu* (lớp 8C1; P486).
- Trường Phổ thông Dân lập Archimedes Đông Anh, Tp. Hà Nội: *Đinh Quang Dũng* (lớp 6A5; P482).
- Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội: *Phùng Trần Phúc Khánh* (lớp 8A; P482).
- Trường THCS Thanh Quang, Huyện Thanh Hà, Tỉnh Hải Dương: *Phạm Văn Đăng* (lớp 8A; P482).

### Khối THPT

- Trường THPT chuyên Lê Quý Đôn, Tỉnh Bình Định: *Nguyễn Huy Hoàng* (lớp 11T; P482, P483, P484, P485, P486, P488).
- Trường THPT chuyên Lý Tự Trọng, Tp. Cần Thơ: *Nguyễn Hoàng Khang* (lớp 12A; P486, P488), *Nguyễn Xuân Phúc* (lớp 10A1A; P481, P482, P484, P488).
- Trường THPT chuyên Nguyễn Quang Diêu, Tỉnh Đồng Tháp: *Nguyễn Trần Gia Bảo* (lớp 10T1; P482, P486), *Nguyễn Trường Duy* (lớp 10T1; P482, P486), *Lê Thạnh Đông* (lớp 10T1; P486), *Lê Nhật Khôi* (lớp 10T1; P483, P489), *Nguyễn Hữu Phúc* (lớp 10T1; P486).
- Trường THPT chuyên Hà Tĩnh, Tỉnh Hà Tĩnh: *Ngô Văn Thông* (lớp 11 Toán 1; P482, P483, P484, P485, P486, P488, P489).
- Trường THPT Gia Định, Tp. Hồ Chí Minh: *Lê Đình Minh Quân* (lớp 10CT; P482, P484).
- Trường THPT chuyên Hưng Yên, Tỉnh Hưng Yên: *Trần Tuấn Bình* (lớp 11 Toán 1; P489), *Lê Anh Quang* (lớp 11 Toán 1; P488, P489, P490), *Trần Văn Quân* (lớp 11 Toán 1; P481, P482, P483, P484, P486, P488), *Bùi Huy Tài* (lớp 11 Toán 1; P482, P483, P484).
- Trường THPT chuyên Thăng Long, Tỉnh Lâm Đồng: *Tô Gia Bảo* (lớp 11 Toán; P484, P486, P488, P489), *Phan Trọng Đính* (lớp 11 Toán; P483, P484).
- Trường THPT chuyên Lê Hồng Phong, Tỉnh Nam Định: *Nguyễn Hoàng Thùy Anh* (lớp 10T2; P484), *Nguyễn Ngọc Chi Mai* (lớp 10 Toán 2; P482, P483), *Lê Nhật Minh* (lớp 10 Toán 1; P482), *Lê Quỳnh Ngọc* (lớp 10 Toán 1; P484).
- Trường THPT chuyên Lương Văn Chánh, Tỉnh Phú Yên: *Nguyễn Thân Hiển* (lớp 10 Toán 1; P483, P484, P486).
- Trường THPT chuyên Lê Quí Đôn, Tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 11 Toán; P484, P485, P489).
- Trường THPT chuyên Quốc học Huế, Tỉnh Thừa Thiên - Huế: *Nguyễn Quang Huy* (lớp 11 Toán 1; P482, P484, P486).
- Trường Trung học thực hành, Đại học Sư phạm Tp. Hồ Chí Minh: *Đặng Cao Minh* (lớp 11CA; P482, P483, P484, P490).

---

## Lời giải, đáp án

### Đố vui

Mỗi ký hiệu đều có một đường thẳng đối xứng theo phương thẳng đứng. Nếu ta loại bỏ phần bên phải của mỗi ký hiệu đối với đường thẳng này thì phần còn lại của mỗi ký hiệu có hình dạng là một chữ số. Như vậy, biểu thức bên trên trở thành $$2 + 6 = 8$$ và biểu thức bên dưới trở thành $$1 + 3 = ?$$ Vì thế câu trả lời phải là một ký hiệu mã hóa số $$4$$. Đó chính là ký hiệu được cho bởi A).

### Ảo thuật gia XP

Xuân Phong xếp $$6$$ chiếc cốc theo vòng tròn cho đẹp mắt và bắt đầu cách lật như sau: mỗi một lần anh ta lật $$5$$ chiếc cốc và chiếc cốc để nguyên không lật sẽ thay đổi theo từng lần chơi (ví dụ lần đầu chiếc thứ nhất không lật, lần thứ hai chiếc thứ hai để nguyên, lần thứ ba chiếc thứ ba để nguyên, v.v.). Xuân Phong sẽ thực hiện $$6$$ lần lật như vậy (để cho dễ quan sát, có thể xem chiếc cốc được để nguyên là theo chiều kim đồng hồ dọc theo vòng tròn). Sau khi kết thúc lần lật thứ $$6$$, mỗi một chiếc cốc được để nguyên đúng $$1$$ lần và bị đảo chiều úp–ngửa $$5$$ lần. Vì $$5$$ là số lẻ nên tất cả $$6$$ chiếc cốc sau lần lật thứ $$6$$ sẽ chuyển từ úp sang ngửa hết. Trường hợp $$2n$$ chiếc cốc cũng được tiến hành hệt như vậy vì $$2n - 1$$ là số lẻ.
