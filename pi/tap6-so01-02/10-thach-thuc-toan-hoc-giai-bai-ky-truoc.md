---
layout: pi_article
issue_slug: "tap6-so01-02"
volume: 6
issue: "1-2"
year: 2022
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P541–P550)"
pages: "25–35"
lang: vi
permalink: /pi/tap6-so01-02/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P541.** *(Mức B)* Cho $$a$$ là một số nguyên dương có tính chất: tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$ là $$2022$$. Hỏi $$a$$ có bao nhiêu chữ số?

*Lời giải.*

$$\diamond$$ **Cách 1** *(dựa theo lời giải của các bạn: Nguyễn Hùng Cường, lớp 8A4, trường THCS Nhơn Mỹ, thị xã An Nhơn, tỉnh Bình Định; Phạm Văn Đăng, lớp 9A, trường THCS Thanh Quang, huyện Thanh Hà, tỉnh Hải Dương; Thái Hoàng Yến Nhi, lớp 11CT, trường THPT Gia Định, Tp. Hồ Chí Minh).*

Gọi $$n$$ là số chữ số trong biểu diễn thập phân của $$a$$; ta có:

$$10^{n-1} \le a < 10^n.$$

Suy ra, $$10^{5n-5} \le a^5 < 10^{5n}$$.

Vì thế, số chữ số trong biểu diễn thập phân của $$a^5$$ là một số thuộc tập hợp $$\{5n-4; 5n-3; 5n-2; 5n-1; 5n\}$$. Từ đây, do tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$ là $$2022$$, suy ra

$$2022 \in \{6n-4; 6n-3; 6n-2; 6n-1; 6n\}.$$

Từ đó, vì $$2022$$ chia hết cho $$6$$ nên phải có $$2022 = 6n$$; suy ra, $$n = 337$$.

Vậy, số nguyên dương $$a$$ có $$337$$ chữ số.

$$\diamond$$ **Cách 2** *(dựa theo lời giải của các bạn Phạm Tuấn Kiệt, lớp 6C2, Archimedes Academy, Trung Yên, Tp. Hà Nội, và Vũ Minh Hoàng, lớp 8C1, trường TH, THCS & THPT Archimedes, Đông Anh, Tp. Hà Nội).*

Gọi $$m$$ và $$n$$, tương ứng, là số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$; ta có:

$$10^{m-1} \le a < 10^m,\qquad 10^{n-1} \le a^5 < 10^n.$$

Suy ra, $$10^{m+n-2} \le a^6 < 10^{m+n}$$.

Mà $$m + n = 2022$$ (theo giả thiết của bài ra), nên

$$10^{2020} \le a^6 < 10^{2022}.$$

Từ đó, do $$2020 > 2016 = 336 \cdot 6$$ và $$2022 = 337 \cdot 6$$, suy ra

$$10^{336} < a < 10^{337}.$$

Vì thế, số nguyên dương $$a$$ có $$337$$ chữ số.

*Bình luận và Nhận xét*

1. Tình huống toán học được đặt ra ở bài toán chỉ thực sự có ý nghĩa, nếu tồn tại số nguyên dương $$a$$ có tính chất được nêu ở đề bài. Các bạn *Phạm Tuấn Kiệt* và *Vũ Minh Hoàng* đã đặt ra vấn đề này, và đã chỉ ra rằng, một số $$a$$ như thế tồn tại; chẳng hạn, $$a = 9 \cdot 10^{336}$$. Có thể thấy, số $$a$$ vừa nêu không phải là số nguyên dương duy nhất có tính chất được nêu ở đề bài; chẳng hạn, $$a = 8 \cdot 10^{336}$$ hay $$a = 7 \cdot 10^{336}$$ cũng là các số có tính chất như vậy.
2. Dễ thấy, các cách giải trên đây, cũng như kết quả, của bài đã ra không thay đổi, nếu trong đề bài, thay $$2022$$ bởi số nguyên dương $$n$$ tùy ý, thỏa mãn $$2018 \le n \le 2021$$. Tuy nhiên, như đã nói ở mục 1, việc thay thế này chỉ thực sự có ý nghĩa, nếu với mỗi số nguyên dương $$n$$ thuộc đoạn $$[2018; 2021]$$, đều tồn tại số nguyên dương $$a$$, có tính chất: tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$ bằng $$n$$. Dễ dàng kiểm tra được rằng, với $$a = 10^{336}, 2 \cdot 10^{336}, 3 \cdot 10^{336}, 4 \cdot 10^{336}$$, tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$ lần lượt bằng $$2018, 2019, 2020, 2021$$.
3. Bằng Cách giải 1 trên đây, dễ dàng chứng minh được rằng, không tồn tại số nguyên dương $$a$$, sao cho tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^5$$ bằng $$2017$$. Một cách khái quát, Cách giải 1 cho ta một điều kiện cần đối với cặp số nguyên dương $$(k, n)$$, để tồn tại số nguyên dương $$a$$, có tính chất: tổng số chữ số trong biểu diễn thập phân của $$a$$ và của $$a^k$$ bằng $$n$$. Điều kiện cần này có phải là điều kiện đủ hay không, là một câu hỏi dành cho bạn đọc.
4. Tất cả các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, đều là lời giải đúng và hoàn chỉnh.

*Lê Huy*

---

**P542.** *(Mức B)* Cho các số nguyên dương $$a, b, c, d, x, y$$ thỏa mãn:

$$\frac{a}{b} > \frac{x}{y} > \frac{c}{d}\quad \text{và}\quad ad - bc = 1.$$

Chứng minh rằng $$x + y \ge a + b + c + d$$.

*Lời giải (của bạn Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Do $$a, b, c, d, x, y > 0$$ nên từ giả thiết về sự so sánh giữa các phân số suy ra

$$ay > bx\quad \text{và}\quad dx > cy. \tag{1}$$

Do $$ay, bx, dx, cy$$ là các số nguyên (vì $$a, b, c, d, x, y$$ là các số nguyên), nên từ $$(1)$$ ta có:

$$ay \ge bx + 1\quad \text{và}\quad dx \ge cy + 1. \tag{2}$$

Vì $$a, b, c, d > 0$$ nên từ $$(2)$$ suy ra

$$acy \ge bcx + c,\quad adx \ge acy + a,\quad ady \ge bdx + d,\quad bdx \ge bcy + b.$$

Cộng bốn bất đẳng thức vừa nêu trên, vế theo vế, ta được:

$$ad(x+y) \ge bc(x+y) + a + b + c + d.$$

Suy ra

$$(ad - bc)(x + y) \ge a + b + c + d;$$

mà $$ad - bc = 1$$ (theo giả thiết) nên ta có bất đẳng thức phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét*

1. Tất cả các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, đều là lời giải đúng, tuy đa phần là các lời giải dài dòng, phức tạp.
2. Trong số các lời giải nêu ở mục 1 trên đây, có một lời giải, mà người giải bài, *ngay sau khi* chứng minh được $$x \ge a + c$$, đã viết: “Tương tự, $$y \ge b + d$$”. Phép “tương tự” được dùng như thế là không chấp nhận được, do vai trò của $$x$$ và $$y$$ hoàn toàn khác nhau. Vì thế, lời giải này không được coi là lời giải hoàn chỉnh.  
*(Để áp dụng được phép “tương tự”, trong tình huống này, trước hết, cần biến đổi giả thiết “$$\frac{a}{b} > \frac{x}{y} > \frac{c}{d}$$” về đánh giá*

$$\frac{d}{c} > \frac{y}{x} > \frac{b}{a}; \tag{*}$$

*sau đó, áp dụng phép “tương tự” cho $$(*)$$, với giả thiết $$da - cb = 1$$.)*

*Hà Thanh*

---

**P543.** *(Mức B)* Cho $$a, b$$ là hai số dương thỏa mãn:

$$\frac{1}{\sqrt{a+1}} + \frac{1}{\sqrt{b+1}} = \sqrt{2}.$$

Tính $$S = \sqrt{(a+1)(b+1)} - \sqrt{\lvert ab - 2\rvert}$$.

*Lời giải (dựa theo lời giải của các bạn Nguyễn Hùng Cường, lớp 8A4, trường THCS Nhơn Mỹ, thị xã An Nhơn, tỉnh Bình Định, và Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Đặt $$x = \sqrt{a+1}$$ và $$y = \sqrt{b+1}$$; theo giả thiết, ta có $$x, y > 0$$ và

$$\frac{1}{x} + \frac{1}{y} = \sqrt{2}. \tag{1}$$

Vì $$x, y > 0$$ nên

$$(1) \iff x + y = \sqrt{2}xy \iff x^2 + y^2 = 2x^2y^2 - 2xy. \tag{2}$$

Tiếp theo, ta có:

$$\begin{aligned}
ab - 2 &= (a+1)(b+1) - (a+1) - (b+1) - 1 \\
&= x^2y^2 - x^2 - y^2 - 1 \\
&= x^2y^2 - 2x^2y^2 + 2xy - 1 \quad (\text{theo } (2)) \\
&= -(xy - 1)^2.
\end{aligned}$$

Vì $$a, b > 0$$ nên $$x, y > 1$$; suy ra, $$xy > 1$$. Do đó

$$S = \sqrt{(a+1)(b+1)} - \sqrt{\lvert ab - 2\rvert} = xy - \sqrt{\lvert -(xy - 1)^2\rvert} = xy - \sqrt{(xy - 1)^2} = xy - (xy - 1) = 1.$$

*Bình luận và Nhận xét*

Tạp chí đã nhận được nhiều lời giải cho bài ra, từ bạn đọc. Rất tiếc, trong số các lời giải đó, có hai lời giải sai, gồm một lời giải sai do người giải bài đã không loại trừ được khả năng $$S = -1$$, và một lời giải sai do người giải bài đã ngộ nhận rằng, với $$x, y$$ là các số được nêu trong Lời giải trên, từ hệ thức $$x^2y^2 - 2Sxy + S^2 = x^2y^2 - 2xy + 1\ (*)$$, suy ra $$S = 1$$ và $$S^2 = 1$$. Điểm sai cơ bản, trong suy luận vừa nêu, nằm ở chỗ, vế trái của hệ thức $$(*)$$ không phải là một đa thức của $$xy$$, do $$S$$ là một biểu thức của các biến $$x, y$$.

*Lưu Thị Thanh Hà*

---

**P544.** *(Mức B)* Giải hệ phương trình

$$\begin{cases}
(xy)^3 + 3xy^3 + 1 = 5y^2 \\
3xy^3 = 2y^2 + 1.
\end{cases}$$

*Lời giải (phỏng theo cách giải của bạn Phạm Văn Đăng, lớp 9A, trường THCS Thanh Quang, huyện Thanh Hà, tỉnh Hải Dương).*

Dễ thấy, nếu $$(x, y)$$ là nghiệm của hệ phương trình đã cho thì $$y \neq 0$$. Vì thế, hệ phương trình đã cho tương đương với hệ phương trình:

$$\begin{cases}
x^3 + 3x + \dfrac{1}{y^3} = \dfrac{5}{y} & (1) \\[6pt]
3x = \dfrac{2}{y} + \dfrac{1}{y^3}. & (2)
\end{cases}$$

Ta có:

$$(2) \iff 6x = \frac{4}{y} + \frac{2}{y^3}. \tag{3}$$

Cộng $$(1)$$ với $$(3)$$, vế theo vế, ta được:

$$x^3 + 9x = \frac{9}{y} + \frac{1}{y^3}. \tag{4}$$

Ta có:

$$(4) \iff \left(x - \frac{1}{y}\right)\left(x^2 + \frac{x}{y} + \frac{1}{y^2}\right) + 9\left(x - \frac{1}{y}\right) = 0 \iff \left(x - \frac{1}{y}\right)\left(x^2 + \frac{x}{y} + \frac{1}{y^2} + 9\right) = 0. \tag{5}$$

Vì

$$x^2 + \frac{x}{y} + \frac{1}{y^2} + 9 = \left(x + \frac{1}{2y}\right)^2 + \frac{3}{4y^2} + 9 > 0,$$

nên

$$(5) \iff x - \frac{1}{y} = 0 \iff x = \frac{1}{y}. \tag{6}$$

Thế $$(6)$$ vào phương trình thứ hai của hệ ban đầu (tức, hệ được cho trong đề bài), ta được:

$$3y^2 = 2y^2 + 1.$$

Từ đây, dễ dàng tìm được $$y = 1$$ và $$y = -1$$; kéo theo, $$x = 1$$ và $$x = -1$$, tương ứng.

Vậy, hệ phương trình đã cho có tất cả hai nghiệm, là:

$$(x, y) = (1, 1)\quad \text{và}\quad (x, y) = (-1, -1).$$

*Bình luận và Nhận xét*

1. Bằng phép đặt ẩn số phụ $$u = xy, v = y^2$$ các bạn *Trần Việt Anh, Vũ Minh Hoàng* (lớp 8C1, trường TH, THCS & THPT Archimedes, Đông Anh, Tp. Hà Nội), và *Phạm Minh Anh* (lớp 8V1, trường TH và THCS Victoria Thăng Long, Thanh Oai, Tp. Hà Nội) đã giải bài ra một cách tương đối ngắn gọn và đơn giản. Một số bạn khác cũng sử dụng phép đặt ẩn số phụ nêu trên, nhưng cho lời giải khá dài dòng, do không để ý rằng từ phương trình thứ hai của hệ đối với các ẩn $$u, v$$, hiển nhiên suy ra được $$u > 0$$.
2. Tất cả các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, đều là lời giải đúng và hoàn chỉnh.

*Lưu Thị Thanh Hà*

---

**P545.** *(Mức B)* Cho tam giác $$ABC$$ vuông tại $$A$$. Gọi $$(T)$$ là đường tròn đi qua các điểm $$A, B$$, và tiếp xúc với $$BC$$. Trên cung lớn $$AB$$ của $$(T)$$, lấy điểm $$M$$. Gọi $$D$$ là điểm đối xứng với $$B$$ qua $$M$$. Đường thẳng $$BC$$ cắt đường tròn ngoại tiếp tam giác $$ABD$$ tại điểm thứ hai $$E$$ (khác $$B$$). Gọi $$F$$ là giao điểm của $$CD$$ và $$AM$$. Chứng minh rằng, các điểm $$A, C, E, F$$ cùng thuộc một đường tròn.

*Lời giải (dựa theo Đáp án của bài toán).*

![Hình minh họa lời giải bài P545](/public/pi/tap6-so01-02/figures/fig12-p545.svg)

Vì $$ABED$$ là tứ giác nội tiếp, nên

$$\angle MDA = \angle BEA. \tag{1}$$

Vì $$BC$$ tiếp xúc đường tròn $$(T)$$, nên $$\angle BMA = \angle ABC$$; do đó,

$$\angle AMD = \angle ABE. \tag{2}$$

Từ $$(1)$$ và $$(2)$$, suy ra $$\triangle AMD \sim \triangle ABE$$ (g.g.). Do đó

$$\frac{AM}{AB} = \frac{MD}{BE}, \tag{3}$$

$$\angle MAD = \angle BAE. \tag{4}$$

Từ $$(3)$$, do $$DM = BM$$ (giả thiết), suy ra

$$\frac{AM}{AB} = \frac{BM}{BE}. \tag{5}$$

Từ $$(4)$$, ta có:

$$\angle MAB = \angle DAB - \angle MAD = \angle DAB - \angle BAE = \angle DAE.$$

Mà $$\angle DAE = \angle DBE$$ (do $$ABED$$ là tứ giác nội tiếp), nên

$$\angle MAB = \angle DBE = \angle MBE. \tag{6}$$

Từ $$(5)$$ và $$(6)$$, suy ra $$\triangle AMB \sim \triangle BME$$ (c.g.c.). Do đó, $$\angle BMA = \angle EMB$$. (7)

Gọi $$N$$ là trung điểm của $$BC$$. Do tam giác $$ABC$$ vuông tại $$A$$, nên $$NAB$$ là tam giác cân tại $$N$$. Suy ra

$$\angle ANC = 2\angle ABN. \tag{8}$$

Vì $$BC$$ tiếp xúc với $$(T)$$ tại $$B$$, nên $$\angle ABN = \angle BMA$$. Do đó, theo $$(8)$$ và $$(7)$$, ta có:

$$\angle ANC = 2\angle BMA = \angle EMB + \angle BMA = \angle EMA.$$

Suy ra $$180^\circ = \angle ENA + \angle ANC = \angle ENA + \angle EMA$$. Vì thế, $$EMAN$$ là tứ giác nội tiếp; do đó

$$\angle EAF = \angle EAM = \angle ENM. \tag{9}$$

Từ định nghĩa các điểm $$M, N$$, ta có $$MN$$ là đường trung bình của tam giác $$DBC$$. Vì thế, $$MN \parallel BC$$. Suy ra

$$\angle ECF = \angle ECD = \angle ENM. \tag{10}$$

Từ $$(9)$$ và $$(10)$$, ta được: $$\angle EAF = \angle ECF$$. Do đó, $$ECAF$$ là tứ giác nội tiếp, hay, bốn điểm $$A, C, E, F$$ cùng thuộc một đường tròn. Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét*

1. Trong số các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, có một số lời giải không được chấp nhận, do người giải bài đã dùng một số khái niệm “mới” mà không định nghĩa, chẳng hạn như khái niệm “điểm humpty”, ...
2. Một số bạn đọc đã giải bài ra bằng cách dùng tứ giác điều hòa, hàng điểm điều hòa, cho lời giải khá nặng nề.

*Trần Quang Hùng*

---

**P546.** *(Mức B)* Chứng minh rằng, với mọi số nguyên $$n > 1$$, có thể phân chia $$5n$$ số nguyên dương đầu tiên thành năm nhóm, sao cho mỗi nhóm có đúng $$n$$ số, và các tổng các số trong mỗi nhóm đều bằng nhau.

*Lời giải (phỏng theo lời giải của bạn Nguyễn Hùng Cường, lớp 8A4, trường THCS Nhơn Mỹ, thị xã An Nhơn, tỉnh Bình Định).*

Ta sẽ chứng minh khẳng định của bài ra bằng phương pháp quy nạp theo $$n \ge 2$$.

Với $$n = 2$$, ta có thể phân chia $$10\ (= 5 \cdot 2)$$ số nguyên dương đầu tiên thành 5 nhóm, thỏa mãn các yêu cầu của đề bài như sau: $$\{1; 10\}, \{2; 9\}, \{3; 8\}, \{4; 7\}, \{5; 6\}$$.

Với $$n = 3$$, ta có thể phân chia $$15\ (= 5 \cdot 3)$$ số nguyên dương đầu tiên thành 5 nhóm, thỏa mãn các yêu cầu của đề bài như sau: $$\{1; 9; 14\}, \{2; 10; 12\}, \{3; 8; 13\}, \{4; 5; 15\}, \{6; 7; 11\}$$.

Như thế, khẳng định của bài ra đúng với $$n = 2, 3$$.

Giả sử khẳng định của bài ra đã đúng với $$n = k, k \ge 2$$; nghĩa là, ta có thể phân chia $$5k$$ số nguyên dương đầu tiên thành 5 nhóm, mỗi nhóm có đúng $$k$$ số, và các tổng các số trong cùng nhóm đều bằng nhau. Ta sẽ chứng minh khẳng định của bài ra cũng đúng với $$n = k + 2$$.

Thật vậy, theo giả thiết quy nạp, ta phân chia được $$5k$$ số nguyên dương đầu tiên thành 5 nhóm, gọi là $$N_1, N_2, N_3, N_4, N_5$$, thỏa mãn các yêu cầu của đề bài. Tiếp theo, với mỗi $$i = 1, 2, 3, 4, 5$$, bổ sung vào nhóm $$N_i$$ hai số $$5k + i$$ và $$5k + (11 - i)$$. Khi đó, do các nhóm $$N_i$$ thỏa mãn các yêu cầu của đề bài và

$$(5k + 1) + (5k + 10) = (5k + 2) + (5k + 9) = (5k + 3) + (5k + 8) = (5k + 4) + (5k + 7) = (5k + 5) + (5k + 6),$$

ta có một phân chia $$5k + 10\ (= 5 \cdot (k+2))$$ số nguyên dương đầu tiên thành 5 nhóm, mỗi nhóm có đúng $$k + 2$$ số, và các tổng các số trong cùng nhóm đều bằng nhau. Điều này cho thấy, khẳng định của bài ra đúng với $$n = k + 2$$.

Vậy, theo nguyên lý quy nạp, khẳng định của bài ra được chứng minh.

*Bình luận và Nhận xét*

1. Phương pháp quy nạp, được thể hiện trong Lời giải trên, có tên gọi là “quy nạp nhảy bước 2”. Một cách khái quát, *“quy nạp nhảy bước $$m$$”* ($$m$$ là một hằng số nguyên dương) là một phương pháp chứng minh, mà để chứng minh mệnh đề $$A(n)$$ là một mệnh đề đúng, với mọi số nguyên dương $$n \ge n_0$$ ($$n_0$$ là một hằng số nguyên dương), người ta thực hiện các bước sau:
   - Bước 1: Chứng minh $$A(n)$$ là một mệnh đề đúng, với mỗi số nguyên dương $$n = n_0 + i$$, $$i = 0, 1, \dots, m - 1$$.
   - Bước 2: Phát biểu giả thiết quy nạp: “Giả sử $$A(n)$$ là một mệnh đề đúng, khi $$n = k, k \ge n_0$$.”
   - Bước 3: Chứng minh $$A(n)$$ là một mệnh đề đúng, khi $$n = k + m$$.
   - Bước 4: Kết luận $$A(n)$$ là một mệnh đề đúng, với mọi số nguyên dương $$n \ge n_0$$.
2. Trong số các bạn đã gửi lời giải cho bài ra tới Tạp chí, có một số bạn tuy có ý giải đúng, nhưng một số lập luận trong lời giải khá mơ hồ, hoặc không đúng.
3. Bạn *Tô Gia Bảo* (lớp 12 Toán, trường THPT chuyên Thăng Long, tỉnh Lâm Đồng) có nhận xét (và chứng minh) đúng rằng, *với mọi số nguyên dương $$n$$, có thể phân chia $$5n$$ số nguyên dương đầu tiên thành năm nhóm, sao cho mỗi nhóm có đúng $$n$$ số, và các tổng các số trong cùng nhóm, theo một thứ tự nào đó, lập thành một cấp số cộng có công sai bằng $$1$$.*

*Nguyễn Khắc Minh*

---

**P547.** *(Mức A)* Hỏi có tồn tại hay không một dãy số không tuần hoàn $$(a_n)$$, mà với mọi số nguyên dương $$k$$, dãy số $$a_k, a_{k+2021}, a_{k+2\cdot 2021}, a_{k+3\cdot 2021}, a_{k+4\cdot 2021}, \dots$$ là một dãy tuần hoàn?

(Dãy số $$(x_n)$$ được gọi là dãy tuần hoàn, nếu tồn tại các số nguyên dương $$n_0$$ và $$T$$, sao cho $$x_n = x_{n+T}$$, với mọi số nguyên dương $$n \ge n_0$$.)

*Lời giải (phỏng theo ý tưởng của tất cả các lời giải, mà Tạp chí đã nhận được từ bạn đọc).*

Giả sử $$(a_n)_{n \ge 1}$$ là dãy số, mà với mỗi số nguyên dương $$k$$, dãy số $$a_k, a_{k+2021}, a_{k+2\cdot 2021}, a_{k+3\cdot 2021}, \dots$$ là một dãy tuần hoàn.

Khi đó, tất cả $$2021$$ dãy con $$(a_{k+n\cdot 2021})_{n \ge 0}$$, $$k = 1, 2, \dots, 2021$$, đều là dãy tuần hoàn. Do đó, với mỗi $$k \in \{1; 2; \dots; 2021\}$$, tồn tại số tự nhiên $$n_k$$ và số nguyên dương $$T_k$$, sao cho

$$a_{k+n\cdot 2021} = a_{k+(n+T_k)\cdot 2021}, \tag{1}$$

với mọi $$n \ge n_k$$.

Gọi $$T$$ là bội số chung nhỏ nhất của $$2021$$ số $$T_1, T_2, \dots, T_{2021}$$; và đặt $$N = \max\{n_1, n_2, \dots, n_{2021}\}$$.

Khi đó, với mỗi $$k \in \{1; 2; \dots; 2021\}$$, tồn tại số nguyên dương $$m_k$$ sao cho $$T = m_k \cdot T_k$$.

Do đó, với mọi $$k \in \{1; 2; \dots; 2021\}$$ và với mọi $$n \ge N$$, theo $$(1)$$, ta có:

$$a_{k+n\cdot 2021} = a_{k+(n+m_k\cdot T_k)\cdot 2021} = a_{k+(n+T)\cdot 2021}. \tag{2}$$

Xét số nguyên dương $$m \ge 2021 \cdot N + 1$$ tùy ý.

Do $$\{1; 2; \dots; 2021\}$$ là một hệ thặng dư đầy đủ modulo $$2021$$, nên tồn tại duy nhất số $$s \in \{1; 2; \dots; 2021\}$$, sao cho $$m \equiv s \pmod{2021}$$. Từ đây, do $$m \ge 2021 \cdot N + 1$$, nên

$$m = 2021 \cdot q + s,$$

với $$q$$ là số nguyên dương không nhỏ hơn $$N$$. Do đó, theo $$(2)$$, ta có:

$$a_m = a_{s+q\cdot 2021} = a_{s+(q+T)\cdot 2021} = a_{(s+q\cdot 2021) + T\cdot 2021} = a_{m+2021T}. \tag{3}$$

Vì $$m$$ tùy ý, nên ta có $$(3)$$ với mọi số nguyên dương $$m \ge 2021 \cdot N + 1$$. Vì thế, $$(a_n)_{n \ge 1}$$ là dãy tuần hoàn, với chu kỳ $$2021T$$. Điều này cho thấy, *không tồn tại dãy số không tuần hoàn $$(a_n)_{n \ge 1}$$, thỏa mãn điều kiện đã nêu trong đề bài.*

*Bình luận và Nhận xét*

Tạp chí đã nhận được hai lời giải cho bài ra, từ bạn đọc. Rất tiếc, cả hai lời giải này đều không đúng (tuy có ý tưởng giải đúng), do người giải bài mới chỉ xét trường hợp tất cả $$2021$$ dãy con $$(a_{k+n\cdot 2021})_{n \ge 0}, k = 1, 2, \dots, 2021$$, đều là dãy *tuần hoàn, kể từ số hạng đầu tiên*.

*Lê Huy*

---

**P548.** *(Mức A)* Cho các số thực dương phân biệt $$a, b, c$$. Chứng minh rằng

$$\frac{a^4+1}{a(a-b)(a-c)} + \frac{b^4+1}{b(b-c)(b-a)} + \frac{c^4+1}{c(c-a)(c-b)} \ge 4.$$

*Lời giải.*

Với $$f(x, y, z)$$ là biểu thức của ba biến $$x, y, z$$, và với $$a, b, c$$ là ba số thực cho trước, ký hiệu $$\sum f(a, b, c)$$ là tổng của $$f(a, b, c), f(b, c, a)$$ và $$f(c, a, b)$$.

Xét biểu thức

$$f(x, y, z) = \frac{x^4 + 1}{x(x-y)(x-z)}.$$

Theo bài ra, ta cần chứng minh bất đẳng thức sau

$$\sum f(a, b, c) \ge 4.$$

Có thể chứng minh bất đẳng thức trên, theo các cách sau:

$$\diamond$$ **Cách 1** *(dựa theo đa số lời giải mà Tạp chí nhận được từ bạn đọc).*

Xét các biểu thức:

$$g(x, y, z) = \frac{x^3}{(x-y)(x-z)}\quad \text{và}\quad h(x, y, z) = \frac{1}{x(x-y)(x-z)}.$$

Ta có: $$f(x, y, z) = g(x, y, z) + h(x, y, z)$$. Do đó

$$\sum f(a, b, c) = \sum g(a, b, c) + \sum h(a, b, c).$$

Mà

$$\begin{aligned}
\sum g(a, b, c) &= \sum \frac{a^3}{(a-b)(a-c)} = \sum \frac{-a^3(b-c)}{(a-b)(b-c)(c-a)} \\
&= -\frac{1}{(a-b)(b-c)(c-a)} \cdot \sum a^3(b-c) \\
&= \frac{1}{(a-b)(b-c)(c-a)} \times (a-b)(b-c)(c-a)(a+b+c) = a + b + c;
\end{aligned}$$

$$\begin{aligned}
\sum h(a, b, c) &= \sum \frac{1}{a(a-b)(a-c)} = \sum \frac{-bc(b-c)}{abc(a-b)(b-c)(c-a)} \\
&= -\frac{1}{abc(a-b)(b-c)(c-a)} \times (bc(b-c) + ca(c-a) + ab(a-b)) \\
&= \frac{1}{abc(a-b)(b-c)(c-a)} \times (a-b)(b-c)(c-a) = \frac{1}{abc}.
\end{aligned}$$

Nên

$$\sum f(a, b, c) = a + b + c + \frac{1}{abc} > 4\sqrt[4]{a \cdot b \cdot c \cdot \frac{1}{abc}} = 4$$

(do $$a, b, c > 0$$ và $$a \neq b \neq c \neq a$$).

Ta có điều phải chứng minh theo yêu cầu đề bài.

$$\diamond$$ **Cách 2** *(dựa theo Đáp án của bài toán).*

Do bất đẳng thức cần chứng minh là bất đẳng thức đối xứng toàn cục đối với $$a, b, c$$, và $$a, b, c$$ là ba số dương đôi một phân biệt, nên không mất tổng quát, có thể giả sử $$0 < a < b < c$$.

Xét các hàm số

$$g(x) = x^3 + \frac{1}{x}$$

và

$$h(x) = g(x) - \frac{x-b}{a-b} \cdot \frac{x-c}{a-c} \cdot g(a) - \frac{x-c}{b-c} \cdot \frac{x-a}{b-a} \cdot g(b) - \frac{x-a}{c-a} \cdot \frac{x-b}{c-b} \cdot g(c),$$

cùng xác định trên khoảng $$(0; +\infty)$$.

Dễ thấy, $$h(a) = h(b) = h(c)$$ (vì cùng bằng $$0$$). Mà hàm số $$h(x)$$ liên tục trên mỗi đoạn $$[a; b], [b; c]$$, và có đạo hàm trên mỗi khoảng $$(a; b), (b; c)$$ (do $$0 < a < b < c$$, và $$h(x)$$ liên tục, có đạo hàm trên $$(0; +\infty)$$), nên theo định lý Rolle, tồn tại các số thực $$u, v$$, với $$0 < u < v$$, sao cho $$h'(u) = h'(v) = 0$$. (1)

Với mọi $$x \in (0; +\infty)$$, ta có:

$$h'(x) = g'(x) - \frac{g(a)}{(a-b)(a-c)}(2x - (b+c)) - \frac{g(b)}{(b-c)(b-a)}(2x - (c+a)) - \frac{g(c)}{(c-a)(c-b)}(2x - (a+b)). \tag{2}$$

Do đó, hàm số $$h'(x)$$ liên tục và có đạo hàm trên $$(0; +\infty)$$. Vì thế, từ $$(1)$$, theo định lý Rolle, suy ra, tồn tại số thực $$\alpha > 0$$ sao cho $$h''(\alpha) = 0$$. (3)

Từ $$(2)$$, ta có:

$$h''(x) = g''(x) - 2\left(\frac{g(a)}{(a-b)(a-c)} + \frac{g(b)}{(b-c)(b-a)} + \frac{g(c)}{(c-a)(c-b)}\right) = 2\left(3x + \frac{1}{x^3} - \sum f(a, b, c)\right). \tag{4}$$

Từ $$(3)$$ và $$(4)$$, suy ra

$$\sum f(a, b, c) = 3\alpha + \frac{1}{\alpha^3} = \alpha + \alpha + \alpha + \frac{1}{\alpha^3} \ge 4\sqrt[4]{\alpha \cdot \alpha \cdot \alpha \cdot \frac{1}{\alpha^3}} = 4\ (\text{do } \alpha > 0).$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét*

1. Lời giải Cách 1 cho thấy, *dấu bằng ở bất đẳng thức của đề bài không thể xảy ra.*
2. So với Lời giải Cách 2, Lời giải Cách 1 tự nhiên hơn hẳn và phải thực hiện các biến đổi cồng kềnh hơn.
3. Ưu điểm nổi bật của Lời giải Cách 2 nằm ở chỗ, nó cho ta một cách ứng dụng định lý Rolle vào việc tìm tòi, phát hiện các bất đẳng thức. Chẳng hạn, theo hướng tiếp cận này, ta có thể tìm được bất đẳng thức sau:  
*“Với $$a, b, c, d$$ là các số thực dương, đôi một phân biệt, ta có:*

$$\frac{a^4 + 4\ln a}{(a-b)(a-c)(a-d)} + \frac{b^4 + 4\ln b}{(b-c)(b-d)(b-a)} + \frac{c^4 + 4\ln c}{(c-d)(c-a)(c-b)} + \frac{d^4 + 4\ln d}{(d-a)(d-b)(d-c)} \ge \frac{16}{3}.$$”
4. Tất cả các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, đều là lời giải đúng và hoàn chỉnh.

*Võ Quốc Bá Cẩn*

---

**P549.** *(Mức A)* Cho tam giác $$ABC$$. Đường tròn $$(I)$$ nội tiếp tam giác $$ABC$$, và tiếp xúc với các cạnh $$BC, CA, AB$$, tương ứng, tại các điểm $$D, E, F$$. Dựng hình bình hành $$ABPC$$. Gọi $$H$$ là hình chiếu vuông góc của $$P$$ trên $$EF$$. Chứng minh rằng, các đường thẳng $$DP, DH$$ đối xứng với nhau qua phân giác của góc $$EDF$$.

*Lời giải (chi tiết hóa và chính xác hóa lời giải của một bạn đọc).*

![Hình minh họa lời giải bài P549](/public/pi/tap6-so01-02/figures/fig13-p549.svg)

Gọi $$Q, R$$, tương ứng, là giao điểm của $$EF$$ với $$PB, PC$$.

Vì $$ABPC$$ là hình bình hành, nên $$AC \parallel QP$$ và $$AB \parallel RP$$. Do đó

$$\angle AEF = \angle PQR = \angle CER, \tag{1}$$

$$\angle AFE = \angle PRQ = \angle BFQ. \tag{2}$$

Vì $$AE, AF$$ tiếp xúc với $$(I)$$, tương ứng, tại $$E, F$$, nên $$AEF$$ là tam giác cân tại $$A$$. Do đó

$$\angle AEF = \angle AFE. \tag{3}$$

Từ $$(1), (2)$$ và $$(3)$$, suy ra

$$\angle CRE = \angle PRQ = \angle PQR = \angle CER, \qquad \angle BQF = \angle PQR = \angle PRQ = \angle BFQ.$$

Do đó:
- Tam giác $$PQR$$ cân tại $$P$$; (4)
- Tam giác $$CER$$ cân tại $$C$$; (5)
- Tam giác $$BQF$$ cân tại $$B$$. (6)

Từ $$(4)$$ suy ra, $$H$$ là trung điểm của $$QR$$. Vì thế, $$DH$$ là đường trung tuyến của tam giác $$DQR$$. (7)

Vì $$CE, CD$$ tiếp xúc với $$(I)$$, tương ứng, tại $$E, D$$, nên $$CE = CD$$. Kết hợp với $$(5)$$ suy ra $$C$$ là tâm đường tròn ngoại tiếp tam giác $$DER$$. Do đó

$$\angle CDR = \angle CRD, \tag{8}$$

$$\angle EDR = \frac{1}{2}\angle ECR, \tag{9}$$

$$\angle QRD = \angle ERD = \frac{1}{2}\angle ECD. \tag{10}$$

Vì $$BF, BD$$ tiếp xúc với $$(I)$$, tương ứng, tại $$F, D$$, nên $$BF = BD$$. Kết hợp với $$(6)$$ suy ra $$B$$ là tâm đường tròn ngoại tiếp tam giác $$DQF$$. Do đó

$$\angle BDQ = \angle BQD, \tag{11}$$

$$\angle FDQ = \frac{1}{2}\angle FBQ, \tag{12}$$

$$\angle RQD = \angle FQD = \frac{1}{2}\angle FBD. \tag{13}$$

Vì $$EC \parallel BP$$ nên $$\angle ECD = \angle DBP$$. (14)  
Vì $$FB \parallel CP$$ nên $$\angle FBD = \angle DCP$$. (15)  
Từ $$(10), (14)$$ và $$(11)$$, suy ra $$\angle QRD = \angle BQD$$.  
Từ $$(13), (15)$$ và $$(8)$$, suy ra $$\angle RQD = \angle CRD$$.  
Vì vậy, $$BQ$$ và $$CR$$ là các tiếp tuyến của đường tròn $$(DQR)$$. Như thế, $$P$$ là giao điểm của tiếp tuyến tại $$Q$$ và tiếp tuyến tại $$R$$, của đường tròn ngoại tiếp tam giác $$DQR$$. Suy ra, $$DP$$ là đường đối trung kẻ từ $$D$$ của tam giác $$DQR$$. (16)

Do $$RC \parallel AB$$ và $$QB \parallel AC$$, nên

$$\angle ECR = \angle CAB = \angle FBQ. \tag{17}$$

Từ $$(9), (12)$$ và $$(17)$$, suy ra $$\angle EDR = \angle FDQ$$. Do đó, phân giác trong của $$\angle RDQ$$ cũng đồng thời là phân giác trong của $$\angle EDF$$. (18)

Từ $$(7), (16)$$ và $$(18)$$ suy ra, $$DH$$ và $$DP$$ đối xứng với nhau qua phân giác trong của $$\angle EDF$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét*

1. Trong lời giải trên, ta đã sử dụng tính chất sau của đường đối trung:  
*“Giả sử tiếp tuyến tại $$Y$$ và tiếp tuyến tại $$Z$$, của đường tròn ngoại tiếp tam giác $$XYZ$$, cắt nhau tại $$T$$. Khi đó, đường thẳng $$TX$$ là đường đối trung, kẻ từ $$X$$, của tam giác $$XYZ$$.”*  
Bạn đọc có thể tìm hiểu các tính chất của đường đối trung, qua nhiều tài liệu hình học thông dụng; chẳng hạn, qua cuốn sách “Hình học của tam giác” của các tác giả Nguyễn Văn Ban, Hoàng Chúng (NXB Giáo dục, 1997), ...
2. Tất cả các lời giải cho bài ra, mà Tạp chí nhận được từ bạn đọc, đều là lời giải đúng. Trong số này, có những lời giải có ý tưởng tốt, nhưng được người giải bài trình bày quá vắn tắt, chỉ như một bản gợi ý – hướng dẫn giải. Rất tiếc, những lời giải như thế không thể được chấp nhận là lời giải hoàn chỉnh.

*Hạ Vũ Anh*

---

**P550.** *(Mức A)* Tại một ngôi làng của những người Hobbit, bảy chú lùn cùng tham gia vào một trò chơi, do pháp sư Gandalf tổ chức. Theo đó, bảy chú lùn sẽ xếp thành một hàng ngang, và pháp sư Gandalf sẽ lần lượt đội lên đầu mỗi người một chiếc mũ, có màu là một trong bảy màu đỏ, vàng, cam, lục, lam, chàm, tím (màu mũ của bảy chú lùn không nhất thiết đôi một khác nhau). Mỗi chú lùn đều không biết màu mũ mình đội, và đều biết màu mũ của sáu chú lùn còn lại. Sau khi pháp sư Gandalf đội mũ cho bảy chú lùn xong, mỗi chú lùn phải viết ra một tờ giấy riêng suy đoán về màu mũ mình đội. Họ không được phép trao đổi với nhau về bất cứ điều gì. Bảy chú lùn sẽ được công nhận là *“thắng”* trong trò chơi này, nếu có ít nhất một chú đoán đúng màu mũ của mình.

Hãy chỉ ra một cách suy đoán của bảy chú lùn, để bảy chú thắng trong trò chơi nói trên.

*Lời giải (dựa theo Đáp án của bài toán).*

Lần lượt, ký hiệu các màu đỏ, vàng, cam, lục, lam, chàm, tím bởi $$1, 2, 3, 4, 5, 6, 7$$. Với mỗi $$i = 1, 2, \dots, 7$$, màu được ký hiệu bởi số $$i$$ sẽ được gọi là màu $$i$$.

Vì các chú lùn ngồi thành một hàng ngang, nên có thể lần lượt, từ trái qua phải, đánh số thứ tự của các chú bởi $$1, 2, 3, 4, 5, 6, 7$$. Với mỗi $$i = 1, 2, \dots, 7$$, chú lùn có số thứ tự $$i$$ sẽ được gọi là chú lùn $$i$$.

Với mỗi $$i = 1, 2, \dots, 7$$, giả sử $$m_i$$ là màu của chiếc mũ mà pháp sư Gandalf đội lên đầu chú lùn $$i$$ (các số $$m_i$$ không nhất thiết đôi một khác nhau).

Theo giả thiết của bài ra, mỗi chú lùn $$i, i = 1, 2, \dots, 7$$, đều biết $$m_j$$, với mọi $$j \neq i$$. (\*)

Theo yêu cầu của bài ra, mỗi chú lùn $$i, i = 1, 2, \dots, 7$$, phải chọn một số, gọi là $$s_i$$, trong bảy số $$1, 2, \dots, 7$$, sao cho tồn tại $$k \in \{1; 2; \dots; 7\}$$ thỏa mãn $$s_k = m_k$$.

Ta sẽ chứng minh, cách chọn số sau đây của bảy chú lùn đáp ứng yêu cầu vừa nêu trên:

Với mỗi $$i = 1, 2, \dots, 7$$, chú lùn $$i$$ chọn số $$s_i \in \{1; 2; \dots; 7\}$$ mà

$$s_i \equiv i - \sum_{j \neq i} m_j \pmod{7}.$$

(Cách chọn số nêu trên của bảy chú lùn là khả thi, do giả thiết (\*) và do mỗi chú đều biết số thứ tự của mình.)

Với cách chọn số như thế, ta có:

$$s_i - m_i \equiv i - \sum_{j=1}^7 m_j \pmod{7},$$

với mọi $$i = 1, 2, \dots, 7$$.

Từ đây, do $$\{i\}_{i=1}^7$$ là một hệ thặng dư đầy đủ modulo $$7$$, nên $$\{s_i - m_i\}_{i=1}^7$$ cũng là một hệ thặng dư đầy đủ modulo $$7$$. Mà $$s_i, m_i \in \{1; 2; \dots; 7\}$$ với mọi $$i = 1, 2, \dots, 7$$, nên tồn tại (và duy nhất!) số $$k \in \{1; 2; \dots; 7\}$$ sao cho $$s_k - m_k = 0$$, hay $$s_k = m_k$$. Ta có điều muốn chứng minh; và vì thế, yêu cầu của bài toán được giải quyết hoàn toàn.

*Bình luận và Nhận xét*

Bài đã ra là một bài toán nhẹ nhàng, thú vị. Việc “số hóa” các chú lùn và các màu là một hướng tiếp cận rất tự nhiên, nhằm nâng cao khả năng khai thác các giả thiết của bài toán. Giải pháp và kỹ thuật xử lý các tình huống nảy sinh trong quá trình suy xét, tìm lời giải cho bài toán là những giải pháp và kỹ thuật quen thuộc với các bạn học sinh giỏi Toán cấp THPT. Vì thế, rất đáng tiếc, khi tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được một lời giải nào cho bài ra, từ bạn đọc.

*Nguyễn Khắc Minh*

---

### Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **THCS Nhơn Mỹ**, thị xã An Nhơn, tỉnh Bình Định: *Nguyễn Hùng Cường* (lớp 8A4; P541, P543, P544, P546).
- Trường **THCS Archimedes Trung Yên**, Tp. Hà Nội: *Phạm Tuấn Kiệt* (lớp 6C2; P541, P543).
- Trường **TH, THCS & THPT Archimedes Đông Anh**, Tp. Hà Nội: *Nguyễn Quốc Anh* (lớp 8A1; P544), *Trần Việt Anh* (lớp 8C1; P543, P544), *Vũ Minh Hoàng* (lớp 8C1; P541, P542, P543, P544, P548).
- Trường **THCS Thanh Quang**, huyện Thanh Hà, tỉnh Hải Dương: *Phạm Văn Đăng* (lớp 9A; P541, P544).
- Trường **TH, THCS Victoria Thăng Long**, huyện Thanh Oai, Tp. Hà Nội: *Phạm Minh Anh* (lớp 8V1; P542, P544).

**KHỐI THPT**

- Trường **THPT chuyên Bắc Giang**, tỉnh Bắc Giang: *Nguyễn Viết Tuấn Kiệt* (lớp 12 Toán; P549).
- Trường **THPT Thốt Nốt**, Tp. Cần Thơ: *Nguyễn Khang* (lớp 10A1; P544, P548).
- Trường **THPT chuyên Lê Quý Đôn**, Tp. Đà Nẵng: *Lê Trí Đức* (lớp 10A1; P549).
- Trường **THPT chuyên Nguyễn Huệ**, Tp. Hà Nội: *Lê Ngọc Tùng* (lớp 12T1; P542, P543, P544, P548).
- Trường **THPT Gia Định**, Tp. Hồ Chí Minh: *Thái Hoàng Yến Nhi* (lớp 11CT; P541, P542, P543, P544).
- Trường **THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Hà Vinh Quang* (lớp 12 Toán 1; P548, P549), *Trần Văn Quân* (lớp 12 Toán 1; P541, P542, P543, P544, P545, P548, P549).
- Trường **THPT chuyên Thăng Long**, tỉnh Lâm Đồng: *Tô Gia Bảo* (lớp 12 Toán; P546, P548, P549), *Phạm Quốc Thắng* (lớp 11 Toán; P545).
- Trường **THPT Phan Kế Sách**, tỉnh Sóc Trăng: *Lê Hồ Trọng Tín* (lớp 10T; P545).
- Trường **THPT chuyên Quốc học**, tỉnh Thừa Thiên – Huế: *Võ Minh Hiển* (lớp 10T; P545), *Đỗ Đại Phong* (lớp 10T; P545, P549).
- Trường **THPT chuyên Khoa học tự nhiên**, ĐH Khoa học tự nhiên – ĐHQG Hà Nội: *Nguyễn Hữu Đức* (lớp 10A2 Toán; P544, P545, P548, P549).
- 145 Hoàng Văn Thụ, Quận Ninh Kiều, Tp. Cần Thơ: *Phùng Nguyễn* (P543, P544, P545).
