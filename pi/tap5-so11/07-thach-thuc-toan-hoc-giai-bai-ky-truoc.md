---
layout: pi_article
issue_slug: "tap5-so11"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P521–P530)"
pages: "18-30"
lang: vi
permalink: /pi/tap5-so11/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P521.** *(Mức B)* Xét các số nguyên $$a, b$$ thỏa mãn $$ab \neq 0$$ và $$a + b = 6$$. Tìm giá trị nhỏ nhất của biểu thức

$$M = \frac{1}{a} + \frac{1}{b}.$$

*Lời giải (dựa theo cách giải của một số bạn học sinh cấp THCS).*

Vì $$a + b = 6$$ và $$ab \neq 0$$, nên $$b = 6 - a$$ và $$a, b \notin \{0; 6\}$$. Do đó

$$M = \frac{1}{a} + \frac{1}{b} = \frac{a + b}{ab} = \frac{6}{a(6 - a)}.$$

Vì thế, với $$0 < a < 6$$, ta có $$M > 0$$. (1)

Xét $$a$$ nguyên, không thuộc khoảng $$(0; 6)$$. Khi đó, do $$a \notin \{0; 6\}$$ nên $$a \le -1$$, hoặc $$a \ge 7$$. Vì thế

$$(a + 1)(7 - a) \le 0.$$

Suy ra

$$a(6 - a) = (a + 1)(7 - a) - 7 \le -7.$$

Do đó

$$M = \frac{6}{a(6 - a)} \ge -\frac{6}{7}. \qquad (2)$$

Từ (1) và (2), suy ra, $$M \ge -\frac{6}{7}$$ với mọi $$a, b$$ thỏa mãn các điều kiện của đề bài.

Hơn nữa, với $$a = -1$$ và $$b = 7$$, ta có $$a, b$$ là các số nguyên, $$ab \neq 0$$, $$a + b = 6$$ và

$$M = \frac{1}{a} + \frac{1}{b} = \frac{1}{-1} + \frac{1}{7} = -\frac{6}{7}.$$

Vì vậy, giá trị nhỏ nhất của biểu thức $$M$$ bằng $$-\frac{6}{7}$$.

*Bình luận và Nhận xét.*

1. Trong số bạn đọc đã gửi lời giải cho bài ra tới Tòa soạn, có một số bạn học sinh cấp THCS có ý tưởng giải tương tự ý tưởng của lời giải trên đây. Tuy nhiên, rất tiếc, lời giải của các bạn đó lại mắc một lỗi logic cơ bản. Đó là, các bạn đã vội khẳng định $$-\frac{6}{7}$$ là giá trị nhỏ nhất của biểu thức $$M$$, ngay sau khi mới chỉ chứng minh được $$M \ge -\frac{6}{7}$$, mà chưa khẳng định được $$-\frac{6}{7}$$ là một giá trị của $$M$$.

*(Lưu ý rằng, **chỉ có thể** kết luận số $$m$$ là giá trị nhỏ nhất của biểu thức $$P$$, sau khi đã khẳng định được hai điều sau: $$P \ge m$$ (nghĩa là, bất kỳ giá trị nào của biểu thức $$P$$ cũng không nhỏ hơn $$m$$); $$m$$ là một giá trị của biểu thức $$P$$. Trong lời giải trên đây, toàn bộ phần xét $$a = -1$$ và $$b = 7$$ là các lập luận để khẳng định $$-\frac{6}{7}$$ là một giá trị của biểu thức $$M$$.)*

2. Trong số các lời giải cho bài ra, mà Tòa soạn đã nhận được từ bạn đọc, có một số lời giải sai, do người giải bài đã mắc một trong các lỗi sau:
- Chỉ xét trường hợp $$a, b$$ là các số nguyên dương.
- *Ngộ nhận* rằng, với $$x, y \neq 0$$, nếu $$x \le y$$ thì $$\frac{1}{x} \ge \frac{1}{y}$$. *(Lưu ý rằng, điều vừa nêu trên chỉ đúng khi $$xy > 0$$ (tức, $$x$$ và $$y$$ là hai số cùng dấu). Với $$xy < 0$$ (tức, $$x$$ và $$y$$ là hai số khác dấu), nếu $$x < 0 < y$$ thì $$\frac{1}{x} < \frac{1}{y}$$.)*
- *Ngộ nhận* rằng, với $$a > 0$$ và $$x, y \neq 0$$, giá trị của biểu thức $$\frac{a}{xy}$$ nhỏ nhất khi và chỉ khi $$xy$$ có giá trị lớn nhất. *(Lưu ý rằng, điều vừa nêu trên **chỉ đúng khi** $$x, y$$ là hai số cùng dấu.)*
- Chưa chứng minh được, một cách đầy đủ, chặt chẽ, bất đẳng thức $$M \ge -\frac{6}{7}$$.

*Lê Huy*

---

**P522.** *(Mức B)* Một Công ti kinh doanh gạo mỗi ngày đều nhập $$1$$ tấn gạo vào kho, và ngay sau đó, xuất đi $$\frac{2}{3}$$ tổng lượng gạo có trong kho. Biết rằng, ban đầu trong kho của Công ti có $$x\text{ kg}$$ gạo, với $$x$$ là một số nguyên dương, và mỗi ngày sau đó, số kg gạo trong kho luôn là một số nguyên. Hãy tìm tất cả các giá trị có thể của $$x$$.

*Lời giải (phỏng theo cách giải của bạn Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Với mỗi số nguyên dương $$n$$, ký hiệu $$x_n$$ là lượng gạo (tính theo đơn vị kg) có trong kho, sau khi nhập – xuất gạo ở ngày thứ $$n$$.

Đặt $$x_0 = x$$.

Theo giả thiết của đề bài, và với lưu ý $$1\text{ tấn} = 1000\text{ kg}$$, ta có:

$$x_n = x_{n-1} + 1000 - \frac{2}{3}(x_{n-1} + 1000) = \frac{1}{3}(x_{n-1} + 1000),$$

với mọi số nguyên dương $$n$$. Suy ra

$$x_n - 500 = \frac{1}{3}(x_{n-1} - 500), \qquad (1)$$

với mọi số nguyên dương $$n$$.

Với mỗi số tự nhiên $$n$$, đặt $$y_n = x_n - 500$$. Khi đó, theo (1), ta có:

$$y_n = \frac{1}{3}y_{n-1},$$

với mọi số nguyên dương $$n$$. Suy ra, với $$n$$ là số nguyên dương tùy ý, ta có:

$$y_n = \frac{1}{3}y_{n-1} = \frac{1}{3^2}y_{n-2} = \cdots = \frac{1}{3^n}y_0. \qquad (2)$$

Theo giả thiết của bài ra, với mọi số tự nhiên $$n$$, $$x_n$$ là một số nguyên. Do đó, với mọi số tự nhiên $$n$$, $$y_n$$ là một số nguyên. Vì thế, từ (2) suy ra, $$y_0$$ chia hết cho $$3^n$$, với mọi số nguyên dương $$n$$. Bởi vậy, phải có $$y_0 = 0$$, hay $$x_0 - 500 = 0$$. Suy ra

$$x = x_0 = 500.$$

*Bình luận và Nhận xét.*

1. Trong số bạn đọc đã gửi lời giải cho bài ra tới Tòa soạn, có không ít bạn tuy đã tìm được công thức (2) trong lời giải trên, nhưng rất tiếc, không xử lý đúng sự kiện “$$y_0$$ chia hết cho $$3^n$$, với mọi số nguyên dương $$n$$”. Vì thế, các bạn đã cho kết quả sai.

*(Dễ thấy, nếu $$y_0$$ là một **hằng số** nguyên khác $$0$$ thì luôn tồn tại số nguyên dương $$k$$, sao cho $$3^k > y_0$$. Vì thế, nếu $$y_0$$ là một hằng số nguyên khác $$0$$ thì nó không thể chia hết cho $$3^n$$, với mọi số nguyên dương $$n$$.)*

2. Theo đánh giá của người chấm bài, bài đã ra là một bài toán khó đối với các bạn học sinh cấp THCS. Phải chăng vì thế, trong số tám lời giải Tòa soạn nhận được từ bạn đọc, chỉ có hai lời giải đúng?

*Hà Thanh*

---

**P523.** *(Mức B)* Tìm tất cả các số tự nhiên $$n$$, để $$2^n$$ có thể biểu diễn được dưới dạng $$x^2 + xy + y^2$$, trong đó, $$x, y$$ là các số hữu tỷ.

*Lời giải (phỏng theo cách giải của các bạn Vũ Minh Hoàng, lớp 8C1, và bạn Nguyễn Duy Hiếu, lớp 9A1, trường TH, THCS & THPT Archimedes Đông Anh, Thành phố Hà Nội).*

- Giả sử $$n$$ là số tự nhiên thỏa mãn yêu cầu đề bài. Khi đó, tồn tại các số hữu tỷ $$x, y$$, sao cho

$$x^2 + xy + y^2 = 2^n.$$

Nhận thấy, *nếu $$n$$ là số lẻ*, tức $$n = 2k + 1$$, $$k \in \mathbb{N}$$, thì từ hệ thức trên, ta có:

$$\left(\frac{x}{2^k}\right)^2 + \left(\frac{x}{2^k}\right)\left(\frac{y}{2^k}\right) + \left(\frac{y}{2^k}\right)^2 = 2. \qquad (1)$$

Vì $$x, y$$ là các số hữu tỷ, nên $$\frac{x}{2^k}$$ và $$\frac{y}{2^k}$$ cũng là các số hữu tỷ. Do đó, tồn tại các số nguyên $$a, b, c$$, với $$c \neq 0$$, $$(a, b, c) = 1$$, sao cho $$\frac{x}{2^k} = \frac{a}{c}$$ và $$\frac{y}{2^k} = \frac{b}{c}$$. Hơn nữa, theo (1), ta có:

$$\left(\frac{a}{c}\right)^2 + \frac{a}{c} \cdot \frac{b}{c} + \left(\frac{b}{c}\right)^2 = 2;$$

suy ra

$$a^2 + ab + b^2 = 2c^2. \qquad (2)$$

Vì $$2c^2$$ là số chẵn nên từ (2) suy ra $$a, b$$ không thể cùng là số lẻ, cũng như, không thể khác tính chẵn lẻ (do trong các trường hợp này, vế trái của (2) là một số lẻ). Do đó, $$a, b$$ cùng là số chẵn; suy ra, vế trái của (2) là một số chia hết cho $$4$$. Vì thế, $$2c^2$$ chia hết cho $$4$$; suy ra, $$c$$ là số chẵn. Do đó, $$(a, b, c) \ge 2$$, là điều vô lý (do $$(a, b, c) = 1$$). Điều vô lý này cho thấy, $$n$$ không thể là số lẻ.

Như vậy, nếu $$n$$ là số tự nhiên thỏa mãn yêu cầu đề bài thì $$n$$ là một số chẵn.

- Ngược lại, với $$n$$ là số chẵn, chọn $$x = 2^{\frac{n}{2}}$$ và $$y = 0$$, ta có $$x, y$$ là các số hữu tỷ, và

$$2^n = x^2 + xy + y^2.$$

- Vậy, tất cả các số tự nhiên $$n$$ cần tìm là tất cả các số tự nhiên chẵn.

*Bình luận và Nhận xét.* Tất cả các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

*Lưu Thị Thanh Hà*

---

**P524.** *(Mức B)* Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ và có các góc $$B, C$$ là góc nhọn. Trên cạnh $$BC$$, lấy điểm $$M$$ sao cho: đường trung trực của $$BM$$ cắt cạnh $$AB$$, và gọi $$N$$ là giao điểm; đường trung trực của $$CM$$ cắt cạnh $$AC$$, và gọi $$P$$ là giao điểm. Chứng minh rằng, bốn điểm $$A, O, N, P$$ cùng nằm trên một đường tròn.

*Lời giải (của người chấm bài).*

Có thể xảy ra ba trường hợp sau, đối với vị trí của điểm $$M$$:

- *Trường hợp 1:* $$M$$ là chân đường cao hạ từ $$A$$ xuống cạnh $$BC$$ (xem Hình 1).

![Hình 1 bài P524](/public/pi/tap5-so11/figures/fig21-p524-hinh1.svg)

*Hình 1.*

Trong trường hợp này, $$N$$ và $$P$$ tương ứng là trung điểm của $$AB$$ và $$AC$$. Do đó

$$\angle ANO = \angle APO = 90^\circ.$$

Vì thế, bốn điểm $$A, O, N, P$$ cùng nằm trên đường tròn đường kính $$AO$$.

- *Trường hợp 2:* $$M$$ đối xứng với $$B$$, hoặc với $$C$$, qua chân đường cao hạ từ $$A$$ xuống cạnh $$BC$$.

Trong trường hợp này, $$N$$, hoặc $$P$$, trùng với $$A$$. Vì thế, bốn điểm $$A, O, N, P$$ cùng nằm trên một đường tròn.

- *Trường hợp 3:* $$M$$ **không** là chân đường cao hạ từ $$A$$ xuống cạnh $$BC$$, đồng thời, không đối xứng với $$B$$, cũng như với $$C$$, qua chân đường cao đó (xem Hình 2).

![Hình 2 bài P524](/public/pi/tap5-so11/figures/fig22-p524-hinh2.svg)

*Hình 2.*

Trong trường hợp này, $$N$$ nằm trong cạnh $$AB$$ và không là trung điểm của $$AB$$; $$P$$ nằm trong cạnh $$AC$$ và không là trung điểm của $$AC$$. (1)

Gọi $$Q$$ là điểm đối xứng với $$M$$ qua $$NP$$.

Do (1) nên $$Q$$ không trùng với $$A$$, và nằm cùng phía với $$A$$ đối với đường thẳng $$NP$$. (2)

Từ định nghĩa của các điểm $$N, P$$, suy ra

$$\angle NBM = \angle NMB \quad \text{và} \quad \angle PMC = \angle PCM.$$

Do đó, từ định nghĩa điểm $$Q$$, với lưu ý tới (1), ta có:

$$\begin{aligned}
\angle NQP &= \angle NMP \\
&= 180^\circ - (\angle NMB + \angle PMC) \\
&= 180^\circ - (\angle NBM + \angle PCM) \\
&= \angle NAP. \qquad (3)
\end{aligned}$$

Từ (2) và (3) suy ra, $$NAQP$$ là tứ giác nội tiếp. (4)

Từ định nghĩa của các điểm $$N, Q$$, suy ra

$$NB = NM = NQ. \qquad (5)$$

Do đó, $$N$$ là tâm đường tròn đi qua ba điểm $$B, M, Q$$. Vì thế

$$\angle BQM = \frac{1}{2}\angle BNM = 90^\circ - \angle ABC.$$

Xét tương tự đối với điểm $$Q$$, ta cũng chứng minh được:

$$\angle CQM = 90^\circ - \angle ACB.$$

Do đó

$$\angle BQC = \angle BQM + \angle CQM = 180^\circ - (\angle ABC + \angle ACB) = \angle BAC.$$

Suy ra, $$Q$$ thuộc đường tròn $$(O)$$. Vì thế

$$\angle AOQ = 2\angle ABQ. \qquad (6)$$

Từ (5) suy ra, tam giác $$BNQ$$ cân tại $$N$$. Do đó

$$\angle ANQ = \angle NBQ + \angle NQB = 2\angle NBQ = 2\angle ABQ. \qquad (7)$$

Từ (6) và (7), suy ra

$$\angle AOQ = \angle ANQ;$$

mà $$A, Q$$ nằm về cùng một phía đối với đường thẳng $$NO$$ (dễ thấy), nên $$NAQO$$ là tứ giác nội tiếp. Từ đây và (4) suy ra, bốn điểm $$A, O, N, P$$ cùng nằm trên một đường tròn. Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Có thể thấy, giả thiết “các góc $$B, C$$ là góc nhọn” chỉ để đảm bảo đường trung trực của $$BM$$ cắt cạnh $$AB$$ và đường trung trực của $$CM$$ cắt cạnh $$AC$$. Vì thế, khi khái quát bài đã ra, theo hướng “cởi bỏ” yêu cầu vừa nêu đối với đường trung trực của $$BM$$ và đường trung trực của $$CM$$, thì giả thiết đó sẽ không còn cần thiết. Dưới đây là một bài toán khái quát từ bài đã ra, do thầy *Trần Quang Hùng*, giáo viên trường THPT chuyên Khoa học Tự nhiên, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội, đề xuất:

*Bài toán khái quát.* Cho tam giác $$ABC$$. Trên đường thẳng $$BC$$, lấy điểm $$M$$ tùy ý, sao cho $$M$$ không trùng với $$B, C$$. Gọi $$N$$ là giao điểm của đường trung trực của đoạn thẳng $$BM$$ với đường thẳng $$AB$$; gọi $$P$$ là giao điểm của đường trung trực của đoạn thẳng $$CM$$ với đường thẳng $$AC$$. Hỏi, đường tròn ngoại tiếp tam giác $$ANP$$ có đi qua tâm đường tròn ngoại tiếp tam giác $$ABC$$ hay không?

2. Tất cả các lời giải cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, đều chỉ là lời giải đúng cho thế hình được đề cập ở trường hợp 3, trong Lời giải trên đây. Vì thế, tất cả các lời giải đó, rất tiếc, đều không thể được coi là lời giải hoàn chỉnh.

*Hạ Vũ Anh*

---

**P525.** *(Mức B)* Cho hai số thực dương $$a, b$$. Chứng minh rằng

$$\frac{a}{\sqrt{a^2 + 3b^2}} + \frac{b}{\sqrt{b^2 + 3a^2}} \ge 1.$$

*Lời giải.*

- **Cách 1** *(dựa theo lời giải của các bạn: Nguyễn Hùng Cường, lớp 7A4, trường THCS Nhơn Mỹ, Thị xã An Nhơn, tỉnh Bình Định; Vũ Minh Hoàng, lớp 8C1, trường TH, THCS & THPT Archimedes Đông Anh, Tp. Hà Nội; Nguyễn Hoàng Ngọc, lớp 11 Toán, trường THPT chuyên Quốc học Huế, tỉnh Thừa Thiên – Huế; Tô Gia Bảo, lớp 12, trường THPT chuyên Thăng Long, tỉnh Lâm Đồng; Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Vì $$a, b > 0$$ nên có thể viết lại bất đẳng thức của đề bài dưới dạng tương đương sau:

$$\frac{1}{\sqrt{1 + 3\left(\frac{b}{a}\right)^2}} + \frac{1}{\sqrt{1 + 3\left(\frac{a}{b}\right)^2}} \ge 1. \qquad (1)$$

Đặt $$x = \frac{b}{a}$$ và $$y = \frac{a}{b}$$; khi đó, bất đẳng thức (1) được viết dưới dạng:

$$\frac{1}{\sqrt{1 + 3x^2}} + \frac{1}{\sqrt{1 + 3y^2}} \ge 1. \qquad (2)$$

Vì $$a, b > 0$$ nên $$x, y > 0$$; hơn nữa, dễ thấy, $$xy = 1$$. Vì thế

$$\begin{aligned}
(2) &\Leftrightarrow \sqrt{1 + 3y^2} + \sqrt{1 + 3x^2} \ge \sqrt{1 + 3x^2}\cdot\sqrt{1 + 3y^2} \\
&\Leftrightarrow 3(x^2 + y^2) + 2 + 2\sqrt{1 + 3x^2}\cdot\sqrt{1 + 3y^2} \ge (1 + 3x^2)(1 + 3y^2) \\
&\Leftrightarrow 2\sqrt{3(x^2 + y^2) + 9x^2y^2 + 1} \ge 9x^2y^2 - 1 \\
&\Leftrightarrow 3(x^2 + y^2) + 10 \ge 4^2 \quad (\text{do } xy = 1) \\
&\Leftrightarrow 3(x - y)^2 \ge 0 \quad (\text{do } xy = 1).
\end{aligned}$$

Vì các biến đổi trên đây là biến đổi tương đương và bất đẳng thức cuối cùng là bất đẳng thức đúng, nên (2) được chứng minh. Vì thế, bất đẳng thức của đề bài được chứng minh.

- **Cách 2** *(dựa theo lời giải của bạn Nguyễn Minh Thành, lớp 11T1, trường THPT chuyên Hùng Vương, tỉnh Bình Dương).*

Áp dụng bất đẳng thức Holder cho hai bộ số thực dương $$\left(\left(\frac{a}{\sqrt{a^2 + 3b^2}}\right)^{\frac{2}{3}}, \left(\frac{b}{\sqrt{b^2 + 3a^2}}\right)^{\frac{2}{3}}\right)$$, $$\left(\left(a(a^2 + 3b^2)\right)^{\frac{1}{3}}, \left(b(b^2 + 3a^2)\right)^{\frac{1}{3}}\right)$$, và cho hai số hữu tỷ dương $$\frac{3}{2}, 3$$, ta được:

$$\left(\frac{a}{\sqrt{a^2 + 3b^2}} + \frac{b}{\sqrt{b^2 + 3a^2}}\right)^{\frac{2}{3}} \times \left(a(a^2 + 3b^2) + b(b^2 + 3a^2)\right)^{\frac{1}{3}} \ge a + b.$$

Suy ra

$$\left(\frac{a}{\sqrt{a^2 + 3b^2}} + \frac{b}{\sqrt{b^2 + 3a^2}}\right)^2 \times \left(a(a^2 + 3b^2) + b(b^2 + 3a^2)\right) \ge (a + b)^3 = a(a^2 + 3b^2) + b(b^2 + 3a^2).$$

Do đó

$$\left(\frac{a}{\sqrt{a^2 + 3b^2}} + \frac{b}{\sqrt{b^2 + 3a^2}}\right)^2 \ge 1;$$

suy ra

$$\frac{a}{\sqrt{a^2 + 3b^2}} + \frac{b}{\sqrt{b^2 + 3a^2}} \ge 1.$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Để tiện cho việc theo dõi của bạn đọc, chúng tôi nhắc lại dưới đây bất đẳng thức Holder:

**Bất đẳng thức Holder.** *Cho số nguyên dương $$n$$, và cho hai bộ $$n$$ số thực không âm $$(a_1, a_2, \ldots, a_n)$$ và $$(b_1, b_2, \ldots, b_n)$$. Cho $$p$$ và $$q$$ là hai số hữu tỷ dương, thỏa mãn $$\frac{1}{p} + \frac{1}{q} = 1$$. Khi đó, ta có bất đẳng thức sau:*

$$(a_1^p + a_2^p + \cdots + a_n^p)^{\frac{1}{p}} \cdot (b_1^q + b_2^q + \cdots + b_n^q)^{\frac{1}{q}} \ge a_1 b_1 + a_2 b_2 + \cdots + a_n b_n.$$

2. Phương pháp chứng minh ở Cách 1, trong phần Lời giải trên đây, là phương pháp sử dụng phép biến đổi tương đương. Phép đặt $$x, y$$ ở cách đó chỉ là một thao tác kĩ thuật, nhằm tránh sự cồng kềnh của các biểu thức, trong quá trình biến đổi.

3. Cách 2, trong phần Lời giải trên đây, cho thấy, bất đẳng thức của đề bài chính là bất đẳng thức Holder, trong một trường hợp cụ thể.

4. Tòa soạn đã nhận được nhiều lời giải cho bài đã ra, từ bạn đọc. Rất tiếc, có tới $$28\%$$ tổng số lời giải Tòa soạn nhận được là lời giải sai, do người giải bài đã mắc phải một trong các lỗi sau:
- *Nhầm lẫn “chiều” của bất đẳng thức*, trong các đánh giá trung gian;
- *Nhầm lẫn trong tính toán*, khi thực hiện các biến đổi;
- *Ngộ nhận* rằng, đối với các bất đẳng thức đối xứng, có thể thực hiện phép chuẩn hóa các biến, (chẳng hạn, có bạn cho rằng, do bất đẳng thức của đề bài đối xứng với hai biến $$a, b$$, nên có thể coi $$a + b = 1$$).

*Nguyễn Khắc Minh*

---

**P526.** *(Mức B)* Cho số nguyên dương $$n$$, và cho $$n$$ số thực $$a_1, a_2, \ldots, a_n$$. Chứng minh rằng, tồn tại số thực $$x$$ sao cho tất cả $$n$$ số $$x + a_1, x + a_2, \ldots, x + a_n$$ đều là số vô tỷ.

*Lời giải 1 (dựa theo tất cả lời giải hoàn chỉnh mà Tòa soạn nhận được từ bạn đọc).*

Ta sẽ chứng minh khẳng định của đề bài bằng phương pháp phản chứng.

Giả sử với mọi số thực $$x$$, trong $$n$$ số $$x + a_1, x + a_2, \ldots, x + a_n$$ luôn tồn tại một số hữu tỷ.

Xét số vô tỷ $$t$$ tùy ý.

Sắp xếp tất cả $$n(n + 1)$$ số có dạng $$it + a_j$$, $$i \in \{1; 2; \ldots; n + 1\}$$, $$j \in \{1; 2; \ldots; n\}$$, thành một bảng hình chữ nhật kích thước $$(n + 1) \times n$$ (bảng gồm $$n + 1$$ hàng và $$n$$ cột), như sau:
- Với mỗi $$i \in \{1; 2; \ldots; n + 1\}$$, các số ở hàng thứ $$i$$, lần lượt từ trái qua phải, là: $$it + a_1, it + a_2, \ldots, it + a_n$$;
- Với mỗi $$j \in \{1; 2; \ldots; n\}$$, các số ở cột thứ $$j$$, lần lượt từ trên xuống dưới, là: $$t + a_j, 2t + a_j, \ldots, (n + 1)t + a_j$$.

(Các hàng được tính thứ tự từ trên xuống dưới; các cột được tính thứ tự từ trái qua phải.)

$$\begin{array}{cccc}
t + a_1 & t + a_2 & \cdots & t + a_n \\
2t + a_1 & 2t + a_2 & \cdots & 2t + a_n \\
\vdots & \vdots & \ddots & \vdots \\
(n + 1)t + a_1 & (n + 1)t + a_2 & \cdots & (n + 1)t + a_n
\end{array}$$

*Bảng sắp xếp các số.*

Theo giả sử phản chứng, ở mỗi hàng của bảng đều có ít nhất một số hữu tỷ. Do đó, trong toàn bảng sẽ có ít nhất $$n + 1$$ số hữu tỷ. Vì bảng có $$n$$ cột nên các số hữu tỷ đó sẽ nằm ở tối đa $$n$$ cột. Vì thế, theo nguyên lý Dirichlet, phải tồn tại một cột mà ở đó có ít nhất hai số hữu tỷ. Nghĩa là, tồn tại các số nguyên dương $$k, r, s$$, với $$1 \le k \le n$$, $$1 \le r, s \le n + 1$$, $$r \neq s$$, sao cho $$rt + a_k$$ và $$st + a_k$$ là các số hữu tỷ. Từ đây, do hiệu của hai số hữu tỷ là một số hữu tỷ, nên ta có

$$q = (rt + a_k) - (st + a_k) = (r - s)t$$

là một số hữu tỷ, là điều vô lý (do $$r - s$$ là số nguyên khác $$0$$, và $$t$$ là số vô tỷ). Điều vô lý này chứng tỏ giả sử phản chứng là sai. Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

*Lời giải 2 (phỏng theo ý tưởng giải của một số bạn học sinh cấp THCS).*

Trước hết, dễ thấy, nếu $$p$$ là số nguyên tố thì $$\sqrt{p}$$ là một số vô tỷ.

Xét tập hợp

$$P = \{ \sqrt{p} \mid p \text{ là số nguyên tố} \}.$$

Với mỗi $$i \in \{1; 2; \ldots; n\}$$, ký hiệu

$$S_i = \{ s \in P \mid (s + a_i) \in \mathbb{Q} \}.$$

Gọi $$S$$ là hợp của $$n$$ tập $$S_1, S_2, \ldots, S_n$$, ta có:

$$S = \{ s \in P \mid \exists i \in \{1; 2; \ldots; n\} : (s + a_i) \in \mathbb{Q} \}.$$

Do đó, $$P \setminus S$$ là tập hợp gồm tất cả các số $$t \in P$$ mà $$t + a_i$$ là số vô tỷ, với mọi $$i \in \{1; 2; \ldots; n\}$$.

Ta có nhận xét sau:

*Nhận xét.* Với mỗi $$i \in \{1; 2; \ldots; n\}$$, $$S_i$$ có không quá một phần tử.

*Chứng minh.* Giả sử ngược lại, tồn tại $$i \in \{1; 2; \ldots; n\}$$, sao cho $$S_i$$ có ít nhất hai phần tử.

Khi đó, sẽ tồn tại các số nguyên tố $$p_1, p_2$$, với $$p_1 < p_2$$, sao cho $$\sqrt{p_1} + a_i$$ và $$\sqrt{p_2} + a_i$$ là các số hữu tỷ. Từ đây, do hiệu của hai số hữu tỷ là một số hữu tỷ, nên

$$q = (\sqrt{p_2} + a_i) - (\sqrt{p_1} + a_i) = \sqrt{p_2} - \sqrt{p_1} \qquad (*)$$

là một số hữu tỷ dương (do $$p_1 < p_2$$).

Từ $$(*)$$, ta có $$\sqrt{p_2} = \sqrt{p_1} + q$$. Suy ra

$$p_2 = p_1 + 2q\sqrt{p_1} + q^2.$$

Do đó

$$\sqrt{p_1} = \frac{p_2 - p_1 - q^2}{2q},$$

là điều vô lý (do $$\sqrt{p_1}$$ là số vô tỷ, trong khi $$\frac{p_2 - p_1 - q^2}{2q}$$ là số hữu tỷ). Điều vô lý này chứng tỏ giả sử phản chứng là sai. Vì thế, Nhận xét được chứng minh.

Từ Nhận xét suy ra, với mỗi $$i \in \{1; 2; \ldots; n\}$$, $$S_i$$ là tập hữu hạn. Do đó, $$S$$ là tập hữu hạn; mà $$P$$ là tập vô hạn (do có vô hạn số nguyên tố), nên $$P \setminus S \neq \emptyset$$. Điều này chứng tỏ, tồn tại $$t \in P$$ sao cho $$t + a_i$$ là số vô tỷ, với mọi $$i \in \{1; 2; \ldots; n\}$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Do tập $$P \setminus S$$, ở Lời giải 2, là tập vô hạn nên với Lời giải này, ta đã thu được một kết quả mạnh hơn nhiều, so với khẳng định của bài ra. Đó là, *“có vô số số thực $$x$$, mà $$x + a_i$$ là số vô tỷ, với mọi $$i \in \{1; 2; \ldots; n\}$$”*.

2. Rất tiếc, trong số các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, có ba lời giải không được coi là hoàn chỉnh, do trong các lời giải đó có những lập luận không chính xác, thiếu chặt chẽ.

*Lưu Thị Thanh Hà*

---

**P527.** *(Mức A)* Chứng minh rằng, với mọi số dương $$\varepsilon$$ luôn tồn tại các số nguyên dương $$a, b, c, d$$ đôi một khác nhau, sao cho

$$\left\lvert \frac{a}{b} - \frac{b}{c} \right\rvert + \left\lvert \frac{c}{d} - \frac{d}{a} \right\rvert < \varepsilon.$$

*Lời giải (theo ý tưởng của bạn Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Xét số tự nhiên $$n > 1$$ tùy ý. (1)

Đặt $$a = n$$, $$b = n^4$$, $$c = n^5$$ và $$d = n^3$$. (2)

Do (1) nên $$a, b, c, d$$ là các số nguyên dương đôi một khác nhau.

Từ (2), ta có:

$$\left\lvert \frac{a}{b} - \frac{b}{c} \right\rvert + \left\lvert \frac{c}{d} - \frac{d}{a} \right\rvert = \left\lvert \frac{n}{n^4} - \frac{n^4}{n^5} \right\rvert + \left\lvert \frac{n^5}{n^3} - \frac{n^3}{n} \right\rvert = \frac{1}{n} - \frac{1}{n^3} < \frac{1}{n}.$$

Do đó, với mọi $$\varepsilon > 0$$, chọn $$n = \max\left\{2, \left[\frac{1}{\varepsilon}\right] + 1\right\}$$, thì các số $$a, b, c, d$$, được xác định theo (2), sẽ là các số nguyên dương đôi một khác nhau, và

$$\left\lvert \frac{a}{b} - \frac{b}{c} \right\rvert + \left\lvert \frac{c}{d} - \frac{d}{a} \right\rvert < \varepsilon.$$

Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.* Tất cả các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng và hoàn chỉnh.

*Lê Huy*

---

**P528.** *(Mức A)* Cho số thực không âm $$\varepsilon$$ và cho hàm số $$f: \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$\lvert f(x + y + xy) - f(x) - f(y) - f(xy)\rvert \le \varepsilon,$$

với mọi $$x, y \in \mathbb{R}$$.

Chứng minh rằng, tồn tại duy nhất hàm số cộng tính $$g: \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$\lvert f(x) - g(x)\rvert \le 9\varepsilon,$$

với mọi $$x \in \mathbb{R}$$.

*(Hàm số $$h: \mathbb{R} \to \mathbb{R}$$ được gọi là **hàm cộng tính**, nếu $$h(x + y) = h(x) + h(y)$$, với mọi $$x, y \in \mathbb{R}$$.)*

*Lời giải (phỏng theo lời giải của các bạn Hà Vinh Quang và Trần Văn Quân, lớp 12 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Vì hàm $$f$$ thỏa mãn điều kiện

$$\lvert f(x + y + xy) - f(x) - f(y) - f(xy)\rvert \le \varepsilon, \qquad (1)$$

với mọi $$x, y \in \mathbb{R}$$, nên trong (1) thay $$y = 1$$ ta có:

$$\lvert f(2x + 1) - 2f(x) - f(1)\rvert \le \varepsilon, \qquad (2)$$

với mọi $$x \in \mathbb{R}$$.

Trong (2), thay $$x$$ bởi $$x + y + xy$$, ta được:

$$\lvert f(2x + 2y + 2xy + 1) - 2f(x + y + xy) - f(1)\rvert \le \varepsilon, \qquad (3)$$

với mọi $$x, y \in \mathbb{R}$$.

Trong (1), thay $$x$$ bởi $$2x + 1$$, ta được:

$$\lvert f(2x + 2y + 2xy + 1) - f(2x + 1) - f(y) - f(2xy + y)\rvert \le \varepsilon, \qquad (4)$$

với mọi $$x, y \in \mathbb{R}$$.

Từ (1), (2), (3) và (4), suy ra

$$\begin{aligned}
5\varepsilon &\ge 2\lvert f(x + y + xy) - f(x) - f(y) - f(xy)\rvert + \lvert -f(2x + 1) + 2f(x) + f(1)\rvert \\
&\quad + \lvert f(2x + 2y + 2xy + 1) - 2f(x + y + xy) - f(1)\rvert \\
&\quad + \lvert -f(2x + 2y + 2xy + 1) + f(2x + 1) + f(y) + f(2xy + y)\rvert \\
&\ge \lvert f(2xy + y) - f(y) - 2f(xy)\rvert. \qquad (5)
\end{aligned}$$

Trong (5), thay $$x$$ bởi $$\frac{x}{y}$$, $$y \neq 0$$, ta được:

$$\lvert f(2x + y) - f(y) - 2f(x)\rvert \le 5\varepsilon, \qquad (6)$$

với mọi $$x$$ và với mọi $$y \neq 0$$.

Suy ra (với $$y = x \neq 0$$)

$$\lvert f(3x) - 3f(x)\rvert \le 5\varepsilon,$$

với mọi $$x \neq 0$$.

Trong (1), thay $$x = y = 0$$, ta được:

$$\lvert f(3 \cdot 0) - 3f(0)\rvert \le \varepsilon. \qquad (7)$$

Vì thế, ta có

$$\lvert f(3x) - 3f(x)\rvert \le 5\varepsilon, \qquad (8)$$

với mọi $$x \in \mathbb{R}$$.

Trong (8), thay $$x$$ bởi $$3^n x$$, $$n \in \mathbb{N}$$ ta được:

$$\lvert f(3^{n+1} x) - 3f(3^n x)\rvert \le 5\varepsilon,$$

với mọi $$x \in \mathbb{R}$$. Suy ra

$$\left\lvert \frac{f(3^{n+1} x)}{3^{n+1}} - \frac{f(3^n x)}{3^n} \right\rvert \le \frac{5\varepsilon}{3^{n+1}}, \qquad (9)$$

với mọi $$x \in \mathbb{R}$$.

Với mỗi $$x \in \mathbb{R}$$, xét dãy $$(u_n(x))_{n \ge 0}$$, xác định bởi:

$$u_n(x) = \frac{f(3^n x)}{3^n} \quad \text{với mọi } n \in \mathbb{N}.$$

Khi đó, với mỗi $$x \in \mathbb{R}$$, theo (9), ta có:

$$\lvert u_{n+1}(x) - u_n(x)\rvert \le \frac{5\varepsilon}{3^{n+1}}, \quad \text{với mọi } n \in \mathbb{N}. \qquad (10)$$

Tiếp theo, ta sẽ chứng minh, với mỗi $$x \in \mathbb{R}$$, $$(u_n(x))_{n \ge 0}$$ là dãy có giới hạn hữu hạn khi $$n \to +\infty$$.

Thật vậy, xét $$x$$ tùy ý thuộc $$\mathbb{R}$$. Với hai số tự nhiên $$k, m$$, $$k < m$$, tùy ý, theo (10), ta có:

$$\begin{aligned}
\lvert u_m(x) - u_k(x)\rvert &= \sum_{i=0}^{m-k-1} \lvert u_{m-i}(x) - u_{m-i-1}(x)\rvert \\
&\le 5\varepsilon \cdot \sum_{i=0}^{m-k-1} \frac{1}{3^{m-i}} = \frac{5\varepsilon}{2}\left(\frac{1}{3^k} - \frac{1}{3^m}\right) \\
&< \frac{5\varepsilon}{2} \cdot \frac{1}{3^k}. \qquad (11)
\end{aligned}$$

Suy ra, với mọi $$\alpha > 0$$, chọn $$N = \left[\log_3 \frac{5\varepsilon}{2\alpha}\right] + 1$$, ta sẽ có

$$\lvert u_m(x) - u_k(x)\rvert < \alpha,$$

với mọi số tự nhiên $$m, k \ge N$$.

Vì thế, theo tiêu chuẩn Cauchy, $$(u_n(x))_{n \ge 0}$$ là dãy có giới hạn hữu hạn khi $$n \to +\infty$$. Do $$x$$ là số thực tùy ý nên ta có điều vừa nêu với mọi $$x \in \mathbb{R}$$.

Xét hàm số $$g: \mathbb{R} \to \mathbb{R}$$, xác định bởi

$$g(x) = \lim_{n \to +\infty} u_n(x), \quad \text{với mọi } x \in \mathbb{R}.$$

Ta sẽ chứng minh hàm $$g$$ thỏa mãn các yêu cầu của bài ra.

$$\diamond$$ *Chứng minh $$g$$ là hàm cộng tính.*

Thế $$y = -2x$$, $$x \neq 0$$, vào (6), ta được:

$$\lvert f(0) - f(-2x) - 2f(x)\rvert \le 5\varepsilon, \qquad (12)$$

với mọi $$x \neq 0$$.

Trong (1), thay $$x, y$$ tương ứng bởi $$2x, -2x$$, $$x \neq 0$$, ta được:

$$\lvert f(2x) + f(-2x)\rvert \le \varepsilon, \qquad (13)$$

với mọi $$x \neq 0$$.

Từ (12) và (13), với lưu ý tới (7), suy ra

$$\begin{aligned}
\lvert f(2x) - 2f(x)\rvert &= \lvert (f(0) - f(-2x) - 2f(x)) + (f(2x) + f(-2x)) - f(0)\rvert \\
&\le \lvert f(0) - f(-2x) - 2f(x)\rvert + \lvert f(2x) + f(-2x)\rvert + \lvert f(0)\rvert \\
&\le 5\varepsilon + \varepsilon + \frac{\varepsilon}{2} = \frac{13}{2}\varepsilon, \qquad (14)
\end{aligned}$$

với mọi $$x \neq 0$$.

Từ (6) và (14), ta có:

$$\begin{aligned}
\lvert f(2x + y) - f(2x) - f(y)\rvert &= \lvert (f(2x + y) - 2f(x) - f(y)) + (2f(x) - f(2x))\rvert \\
&\le \lvert f(2x + y) - 2f(x) - f(y)\rvert + \lvert 2f(x) - f(2x)\rvert \\
&\le 5\varepsilon + \frac{13}{2}\varepsilon = \frac{23}{2}\varepsilon, \qquad (15)
\end{aligned}$$

với mọi $$x, y \neq 0$$.

Trong (15), thay $$x$$ bởi $$\frac{x}{2}$$, ta được:

$$\lvert f(x + y) - f(x) - f(y)\rvert \le \frac{23}{2}\varepsilon, \qquad (16)$$

với mọi $$x, y \neq 0$$.

Thế $$y = 0$$ vào (1), ta được:

$$\lvert f(x + 0) - f(x) - 2f(0)\rvert \le \varepsilon, \qquad (17)$$

với mọi $$x \in \mathbb{R}$$.

Từ (17) và (7), suy ra

$$\begin{aligned}
\lvert f(x + 0) - f(x) - f(0)\rvert &= \lvert (f(x + 0) - f(x) - 2f(0)) + f(0)\rvert \\
&\le \lvert f(x + 0) - f(x) - 2f(0)\rvert + \lvert f(0)\rvert \\
&\le \varepsilon + \frac{\varepsilon}{2} = \frac{3}{2}\varepsilon < \frac{23}{2}\varepsilon,
\end{aligned}$$

với mọi $$x \in \mathbb{R}$$.

Do đó, ta có (16) với mọi $$x, y \in \mathbb{R}$$.

Trong (16), thay $$x, y$$ tương ứng bởi $$3^n x, 3^n y$$, $$n \in \mathbb{N}$$, ta được:

$$\lvert f(3^n(x + y)) - f(3^n x) - f(3^n y)\rvert \le \frac{23}{2}\varepsilon,$$

với mọi $$x, y \in \mathbb{R}$$. Suy ra

$$\lvert u_n(x + y) - u_n(x) - u_n(y)\rvert \le \frac{23}{2}\varepsilon \cdot \frac{1}{3^n},$$

với mọi $$x, y \in \mathbb{R}$$ và mọi $$n \in \mathbb{N}$$. Từ đó, cho $$n \to +\infty$$, ta được:

$$\lvert g(x + y) - g(x) - g(y)\rvert \le 0,$$

với mọi $$x, y \in \mathbb{R}$$. Suy ra

$$g(x + y) = g(x) + g(y),$$

với mọi $$x, y \in \mathbb{R}$$. Vì thế, $$g$$ là hàm cộng tính.

$$\diamond$$ *Chứng minh $$\lvert f(x) - g(x)\rvert \le 9\varepsilon$$ với mọi $$x \in \mathbb{R}$$.* (18)

Theo (11), ta có:

$$\lvert f(x) - u_n(x)\rvert = \left\lvert \frac{f(3^0 x)}{3^0} - u_n(x) \right\rvert = \lvert u_0(x) - u_n(x)\rvert \le \frac{5\varepsilon}{2}\left(1 - \frac{1}{3^n}\right),$$

với mọi $$x \in \mathbb{R}$$, với mọi $$n \in \mathbb{N}$$. Từ đó, cho $$n \to +\infty$$, ta được:

$$\lvert f(x) - g(x)\rvert \le \frac{5\varepsilon}{2} < 9\varepsilon,$$

với mọi $$x \in \mathbb{R}$$. (18) được chứng minh.

$$\diamond$$ *Chứng minh tính duy nhất của hàm $$g$$.*

Giả sử, tồn tại hàm cộng tính $$h: \mathbb{R} \to \mathbb{R}$$, khác hàm $$g$$, và thỏa mãn

$$\lvert f(x) - h(x)\rvert \le 9\varepsilon,$$

với mọi $$x \in \mathbb{R}$$. Khi đó, ta có:

$$\lvert g(x) - h(x)\rvert = \lvert (g(x) - f(x)) + (f(x) - h(x))\rvert \le \lvert g(x) - f(x)\rvert + \lvert f(x) - h(x)\rvert \le 9\varepsilon + 9\varepsilon = 18\varepsilon,$$

với mọi $$x \in \mathbb{R}$$.

Với mỗi $$x \in \mathbb{R}$$, đặt $$\varphi(x) = g(x) - h(x)$$; ta có:

$$\lvert \varphi(x)\rvert \le 18\varepsilon \quad \text{với mọi } x \in \mathbb{R}. \qquad (19)$$

Do $$g, h$$ là các hàm cộng tính, nên

$$\varphi(x + y) = g(x + y) - h(x + y) = g(x) + g(y) - h(x) - h(y) = (g(x) - h(x)) + (g(y) - h(y)) = \varphi(x) + \varphi(y),$$

với mọi $$x, y \in \mathbb{R}$$. Vì thế, $$\varphi$$ là một hàm cộng tính trên $$\mathbb{R}$$. Suy ra

$$\varphi(nx) = n\varphi(x), \qquad (20)$$

với mọi $$n \in \mathbb{N}^*$$ và với mọi $$x \in \mathbb{R}$$.

Do $$g \not\equiv h$$ nên tồn tại $$x_0$$ sao cho $$\varphi(x_0) \neq 0$$.

Chọn $$n = \left[\frac{18\varepsilon}{\lvert \varphi(x_0)\rvert}\right] + 1$$, theo (19) và (20), ta có:

$$18\varepsilon \ge \lvert \varphi(nx_0)\rvert = n\lvert \varphi(x_0)\rvert > \frac{18\varepsilon}{\lvert \varphi(x_0)\rvert}\cdot\lvert \varphi(x_0)\rvert = 18\varepsilon,$$

là điều vô lý. Điều vô lý này cho thấy, giả sử ở trên là sai. Vì thế, tính duy nhất của hàm $$g$$ được chứng minh.

*Bình luận và Nhận xét.*

1. Tiêu chuẩn Cauchy được nhắc tới trong lời giải trên là một điều kiện cần và đủ để một dãy vô hạn số thực là dãy hội tụ. Tiêu chuẩn đó được phát biểu như sau:

**Tiêu chuẩn Cauchy.** *Dãy số $$(x_n)_{n \ge 0}$$ là dãy hội tụ khi và chỉ khi với mọi số $$\varepsilon > 0$$ cho trước, luôn tồn tại số tự nhiên $$N$$ sao cho với mọi số tự nhiên $$m, n \ge N$$, ta có $$\lvert u_m - u_n\rvert < \varepsilon$$.*

*(Các bạn có thể dễ dàng chứng minh Tiêu chuẩn trên, bằng cách sử dụng định nghĩa giới hạn của dãy số.)*

2. Trong lời giải của mình, sử dụng Tiêu chuẩn Cauchy, tác giả bài toán đã chứng minh được rằng, với mỗi $$x \in \mathbb{R}$$, dãy $$\left(\frac{f(2^n x)}{2^n}\right)_{n \ge 0}$$ là một dãy hội tụ, và hàm số $$g: \mathbb{R} \to \mathbb{R}$$, xác định bởi $$g(x) = \lim_{n \to +\infty} u_n(x)$$, với mọi $$x \in \mathbb{R}$$, là hàm số thỏa mãn các yêu cầu của đề bài. Vì thế, do tính duy nhất của hàm số $$g$$, từ lời giải của tác giả bài toán và lời giải trên đây, có thể rút ra khẳng định sau: *“Với $$f$$ là hàm số thỏa mãn giả thiết của bài ra, ta có $$\left(\frac{f(2^n x)}{2^n}\right)_{n \ge 0}$$ và $$\left(\frac{f(3^n x)}{3^n}\right)_{n \ge 0}$$ là các dãy hội tụ, và có cùng giới hạn.”*

3. Bài đã ra là một ví dụ cho việc sử dụng giới hạn của dãy số để giải quyết các bài toán phương trình, bất phương trình hàm, và là một thách thức lớn đối với học sinh phổ thông.

4. Tòa soạn đã nhận được ba lời giải cho bài đã ra, từ bạn đọc. Trong ba lời giải đó, chỉ có hai lời giải, của các bạn *Hà Vinh Quang, Trần Văn Quân*, là lời giải đúng; lời giải còn lại, rất tiếc, không phải là lời giải đúng, tuy người giải bài đã giải bài ra bằng hai cách, do lời giải đó đã mắc các lỗi sau đây:
- Ở cả hai cách giải, *chưa chứng minh hàm $$g$$ được chỉ ra là hàm cộng tính*;
- Ở cách giải 1, người giải bài *ngộ nhận* rằng, với mọi số thực $$a, b$$, luôn tồn tại các số thực $$x, y$$ sao cho

$$\begin{cases} x + y + xy = a \\ x - y - xy = b. \end{cases}$$

*(Để thấy khẳng định vừa nêu trên là sai, bạn hãy xét, chẳng hạn, trường hợp $$a = -4, b = 2$$.)*
- Ở cách giải 2, người giải bài *ngộ nhận* rằng, với mọi số thực $$a, b$$, luôn tồn tại các số thực $$x, y$$ sao cho $$xy + y = a$$ và $$x = b$$. *(Để thấy khẳng định vừa nêu trên là sai, bạn hãy xét, chẳng hạn, trường hợp $$a = 1, b = -1$$.)*

*Trần Nam Dũng*

---

**P529.** *(Mức A)* Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$P$$ là một điểm nằm trong tam giác, và không nằm trên phân giác trong nào của nó. Các đường thẳng $$PB, PC$$ tương ứng cắt $$(O)$$ tại các điểm thứ hai $$E$$ (khác $$B$$), $$F$$ (khác $$C$$). Trên đoạn thẳng $$CA$$ lấy điểm $$S$$, và trên đoạn thẳng $$AB$$ lấy điểm $$T$$, sao cho $$ST$$ song song với $$BC$$. Các đường thẳng $$ES, FT$$ tương ứng cắt $$(O)$$ tại các điểm thứ hai $$M$$ (khác $$E$$), $$N$$ (khác $$F$$). Gọi $$R$$ là giao điểm của $$BM$$ và $$CN$$. Chứng minh rằng, $$\angle PAB = \angle RAC$$.

*Lời giải (dựa theo lời giải của bạn Nguyễn Quang Huy, lớp 12 Toán 1, trường THPT chuyên Quốc học Huế, tỉnh Thừa Thiên – Huế).*

Trước hết, ta nhắc lại (không chứng minh) kết quả quen biết sau:

**Bổ đề.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$P$$ là một điểm nằm trong tam giác. Các đường thẳng $$PB, PC$$ tương ứng cắt $$(O)$$ tại các giao điểm thứ hai $$X$$ (khác $$B$$), $$Y$$ (khác $$C$$). Đường thẳng qua $$P$$, song song với $$BC$$, cắt $$AC, AB$$ tương ứng tại $$U, V$$. Khi đó, các đường thẳng $$XU, YV$$ sẽ cắt nhau tại một điểm, gọi là $$I$$, thuộc đường tròn $$(O)$$ và $$\angle PAB = \angle IAC$$.*

Trở lại bài toán.

![Hình bài P529](/public/pi/tap5-so11/figures/fig23-p529.svg)

Qua $$P$$, kẻ đường thẳng song song với $$BC$$, cắt các cạnh $$CA, CB$$ tương ứng tại $$U, V$$ ($$V$$ nằm trên $$AB$$).

Theo Bổ đề, các đường thẳng $$EU, FV$$ cắt nhau tại một điểm, gọi là $$I$$, thuộc đường tròn $$(O)$$ và $$\angle PAB = \angle IAC$$. (1)

Do phép chiếu xuyên tâm bảo toàn tỷ số kép, nên ta có:

$$\begin{aligned}
B(ARIC) &= B(AMIC) = (AMIC) = E(AMIC) \\
&= E(ASUC) = (ASUC) \\
&= (STVB) \quad (\text{do } UV \parallel ST \parallel BC) \\
&= F(ATVB) = F(ANIB) \\
&= C(ANIB) = C(ARIB).
\end{aligned}$$

Suy ra, ba điểm $$A, R, I$$ thẳng hàng. Mà $$R$$ nằm trong đường tròn $$(O)$$ và $$A, I$$ nằm trên đường tròn đó, nên $$R$$ nằm giữa $$A$$ và $$I$$. Do đó,

$$\angle RAC = \angle IAC. \qquad (2)$$

Từ (1) và (2), ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Tất cả các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng và hoàn chỉnh.

2. Với việc coi hai đường thẳng song song là hai đường thẳng cắt nhau tại “vô cực”, bạn *Nguyễn Huy Hoàng* (lớp 12T, trường THPT chuyên Lê Quý Đôn, tỉnh Bình Định) đã đề xuất và giải đúng bài toán dưới đây, một khái quát từ bài đã ra.

*Bài toán khái quát.* Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$; $$X$$ và $$Y$$ là hai điểm phân biệt nằm trên đường tròn đó ($$X, Y$$ không trùng với các đỉnh của tam giác). Lấy điểm $$P$$ trên $$AX$$, và điểm $$R$$ trên $$AY$$. Các đường thẳng $$BP, BR$$ cắt lại $$(O)$$ tương ứng ở $$E, M$$. Các đường thẳng $$CP, CR$$ cắt lại $$(O)$$ tương ứng ở $$F, N$$. Gọi $$S$$ là giao điểm của $$EM$$ và $$CA$$; gọi $$T$$ là giao điểm của $$FN$$ và $$AB$$. Chứng minh rằng các đường thẳng $$BC, XY, ST$$ đồng quy, hoặc đôi một song song.

*Hạ Vũ Anh*

---

**P530.** *(Mức A)* Cho hai số nguyên tố phân biệt $$p, q$$. Cho bảng ô vuông kích thước $$m \times n$$ (bảng gồm $$m$$ hàng và $$n$$ cột), với $$m, n$$ là các số nguyên dương không nhỏ hơn $$\max\{p, q\}$$. Chứng minh rằng

a) Ta có thể tô mỗi ô vuông con của bảng đã cho bởi một trong hai màu xanh, đỏ, sao cho trong mỗi bảng con $$p \times q$$, cũng như trong mỗi bảng con $$q \times p$$, đều có đúng $$p$$ ô vuông con được tô màu đỏ.

b) Nếu $$m > pq$$ và $$n$$ là bội của $$pq$$, thì mọi cách tô màu, thỏa mãn các điều kiện được nêu ở câu a), đều có số ô vuông con được tô màu đỏ như nhau.

*Lời giải (dựa theo lời giải của tác giả bài toán).*

Lần lượt, từ trên xuống dưới, đánh số thứ tự các hàng của bảng $$m \times n$$ bởi $$1, 2, \ldots, m$$; và lần lượt, từ trái qua phải, đánh số thứ tự các cột của bảng đó bởi $$1, 2, \ldots, n$$.

Với mỗi $$i \in \{1; 2; \ldots; m\}$$ và với mỗi $$j \in \{1; 2; \ldots; n\}$$, ký hiệu $$(i, j)$$ là ô vuông con nằm ở giao của hàng thứ $$i$$ và cột thứ $$j$$.

a) Xét cách tô màu sau: Tô ô $$(i, j)$$ bởi màu đỏ, nếu $$\lvert i - j\rvert$$ chia hết cho $$q$$; và tô bởi màu xanh, trong trường hợp ngược lại.

Ta sẽ chứng minh cách tô màu nêu trên thỏa mãn tất cả các yêu cầu của đề bài.

Thật vậy, trước hết, dễ thấy, cách tô màu đó đảm bảo mỗi ô vuông con chỉ được tô bởi đúng một trong hai màu, xanh và đỏ.

Tiếp theo, xét một bảng con $$p \times q$$ tùy ý của bảng đã cho. Gọi bảng con này là $$C$$, và giả sử nó được tạo thành từ các hàng thứ $$i_0, i_0 + 1, \ldots, i_0 + p - 1$$ và các cột thứ $$j_0, j_0 + 1, \ldots, j_0 + q - 1$$, với $$i_0, j_0$$ là các số tự nhiên, thỏa mãn: $$1 \le i_0 \le m - p + 1$$, $$1 \le j_0 \le n - q + 1$$.

Xét một hàng tùy ý của bảng con $$C$$. Giả sử hàng này là hàng thứ $$k$$, tính từ trên xuống dưới. Khi đó, tất cả các ô vuông con của hàng được xét sẽ là:

$$(i_0 + k - 1, j_0),\; (i_0 + k - 1, j_0 + 1),\; \ldots,\; (i_0 + k - 1, j_0 + q - 1).$$

Dễ thấy,

$$\lvert (i_0 + k - 1) - j_0\rvert,\; \lvert (i_0 + k - 1) - (j_0 + 1)\rvert,\; \ldots,\; \lvert (i_0 + k - 1) - (j_0 + q - 1)\rvert$$

là $$q$$ số nguyên liên tiếp (về giá trị tuyệt đối hoặc theo hiệu tương ứng). Do đó, các hiệu $$(i_0 + k - 1) - (j_0 + r)$$ lập thành một hệ thặng dư đầy đủ modulo $$q$$. Suy ra, trong $$q$$ số đó, có đúng một số chia hết cho $$q$$. Điều này cho thấy, trong hàng đang xét có đúng một ô vuông con được tô màu đỏ. Từ đây, vì hàng được xét là hàng tùy ý, suy ra ở mỗi hàng của bảng con $$C$$ có đúng một ô vuông con được tô màu đỏ. Do đó, trong bảng con $$C$$ có đúng $$p$$ ô vuông con được tô màu đỏ.

Với bảng con $$q \times p$$ tùy ý của bảng đã cho, bằng cách xét tương tự trên đối với một cột tùy ý của bảng con đó, cũng được rằng, trong bảng con ấy có đúng $$p$$ ô vuông con được tô màu đỏ.

Như vậy, với cách tô màu đã nêu trên, trong mỗi bảng con $$p \times q$$, cũng như trong mỗi bảng con $$q \times p$$, đều có đúng $$p$$ ô vuông con được tô màu đỏ. Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

b) Xét một cách tô màu tùy ý, đảm bảo mỗi ô vuông con của bảng $$m \times n$$ được tô bởi đúng một màu trong hai màu xanh, đỏ, và trong mỗi bảng con $$p \times q$$, cũng như trong mỗi bảng con $$q \times p$$, đều có đúng $$p$$ ô vuông con được tô màu đỏ.

Vì $$p, q$$ là hai số nguyên tố phân biệt, nên $$(p, q) = 1$$. Do đó, $$\{0, q, 2q, \ldots, (p - 1)q\}$$ là một hệ thặng dư đầy đủ modulo $$p$$. Suy ra, tồn tại duy nhất số $$k \in \{0; 1; 2; \ldots; (p - 1)\}$$ sao cho

$$kq \equiv m \pmod{p}.$$

Đặt $$s = m - kq$$, ta có $$s > 0$$ (do $$m > pq$$ và $$k < p$$) và $$s$$ chia hết cho $$p$$.

Phân chia bảng $$m \times n$$ thành hai bảng con, gọi là $$A$$ và $$B$$, với $$A$$ là bảng kích thước $$s \times n$$, được tạo bởi $$s$$ hàng đầu tiên và $$n$$ cột, $$B$$ là bảng kích thước $$(m - s) \times n$$, được tạo bởi $$(m - s)$$ hàng tiếp theo và $$n$$ cột (xem hình minh họa dưới đây).

![Hình minh họa bài P530](/public/pi/tap5-so11/figures/fig24-p530-bang.svg)

Vì $$s$$ chia hết cho $$p$$, và $$n$$ chia hết cho $$q$$ (do $$n$$ là bội của $$pq$$), nên có thể phân chia $$A$$ thành $$\frac{sn}{pq}$$ bảng $$p \times q$$. Mà trong mỗi bảng $$p \times q$$ có đúng $$p$$ ô vuông con được tô màu đỏ, nên trong $$A$$ có đúng $$\frac{sn}{q}$$ ô vuông con được tô màu đỏ. (1)

Vì $$m - s = kq$$, là một số chia hết cho $$q$$, và $$n$$ chia hết cho $$p$$ (do $$n$$ là bội của $$pq$$), nên có thể phân chia $$B$$ thành $$\frac{(m - s)n}{pq}$$ bảng $$q \times p$$. Mà trong mỗi bảng $$q \times p$$ có đúng $$p$$ ô vuông con được tô màu đỏ, nên trong $$B$$ có đúng $$\frac{(m - s)n}{q}$$ ô vuông con được tô màu đỏ. (2)

Từ (1) và (2) suy ra, tổng số ô vuông con được tô màu đỏ trong toàn bảng $$m \times n$$ là:

$$\frac{sn}{q} + \frac{(m - s)n}{q} = \frac{mn}{q} \text{ (ô)}.$$

Vì $$\frac{mn}{q}$$ là một hằng số nguyên dương (do $$m, n, q \in \mathbb{N}^*$$ và $$n$$ chia hết cho $$q$$) và cách tô màu được xét là tùy ý, nên ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét.*

1. Bài đã ra là một bài toán thú vị. Câu a) là một tình huống, nhận được từ việc “bảng hóa”, một cách đơn giản, kết quả sơ đẳng sau: *“Với mọi số nguyên $$n > 1$$, tập hợp gồm $$n$$ số nguyên liên tiếp tùy ý là một hệ thặng dư đầy đủ modulo $$n$$.”* Câu b) là một hệ quả hiển nhiên của câu a).

2. Từ lời giải trên đây, hiển nhiên thấy, để có các khẳng định được nêu ở bài ra, không nhất thiết phải “bắt” $$p, q$$ là hai số nguyên tố phân biệt. Để có khẳng định được nêu ở câu a), chỉ cần đòi hỏi $$p, q$$ là hai số nguyên lớn hơn $$1$$. Để có khẳng định được nêu ở câu b), chỉ cần đòi hỏi $$p, q$$ là hai số nguyên lớn hơn $$1$$ và nguyên tố cùng nhau.

3. Tới thời điểm bản thảo lên trang, Tòa soạn mới chỉ nhận được đúng một lời giải cho bài đã ra, từ bạn đọc. Rất tiếc, lời giải đó lại là một lời giải sai, do người giải bài chưa hiểu đúng đề bài.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **THCS Nhơn Mỹ**, Thị xã An Nhơn, tỉnh Bình Định: *Nguyễn Hùng Cường* (lớp 7A4; P525, P526).
- Trường **TH, THCS & THPT Archimedes Đông Anh**, Tp. Hà Nội: *Nguyễn Duy Hiếu* (lớp 9A1; P523, P525), *Vũ Minh Hoàng* (lớp 8C1; P523, P525).
- Trường **THCS Ngô Chí Quốc**, Tp. Thủ Đức, Tp. Hồ Chí Minh: *Lê Nam Khánh* (lớp 9/7; P526).
- Trường **THCS Nguyễn Trãi**, Tp. Vĩnh Long, tỉnh Vĩnh Long: *Nguyễn Tấn Phúc* (lớp 8/1; P525).

**KHỐI THPT**

- Trường **THPT chuyên Hùng Vương**, tỉnh Bình Dương: *Nguyễn Minh Thành* (lớp 11T1; P525).
- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Bình Định: *Nguyễn Huy Hoàng* (lớp 12T; P529).
- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Nguyễn Trường Duy* (lớp 11T1; P526).
- Trường **THPT Gia Định**, Tp. Hồ Chí Minh: *Thái Hoàng Yến Nhi* (lớp 11CT; P523, P526, P527), *Lê Đình Minh Quân* (lớp 11CT; P525, P529).
- Trường **THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Hà Vinh Quang* (lớp 11 Toán 1; P527, P528, P529), *Trần Văn Quân* (lớp 12 Toán 1; P521, P522, P523, P525, P526, P527, P528, P529).
- Trường **THPT chuyên Thăng Long**, tỉnh Lâm Đồng: *Tô Gia Bảo* (lớp 12; P525, P529).
- Trường **THPT chuyên Võ Nguyên Giáp**, tỉnh Quảng Bình: *Đặng Hoàng Duy* (lớp 11T1; P529).
- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 12 Toán; P529).
- Trường **THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Nguyễn Quang Huy* (lớp 12 Toán 1; P529), *Nguyễn Hoàng Ngọc* (lớp 11 Toán; P525).
- Trường **THPT chuyên Khoa học tự nhiên**, ĐH Khoa học tự nhiên – ĐHQG Hà Nội: *Nguyễn Cung Thành* (lớp 10A1 Toán; P522, P523, P525, P529).
- Trường **THPT chuyên Sư phạm**, Trường ĐH Sư phạm Hà Nội: *Hồ Trần Khánh Linh* (lớp 11 Toán 2; P529).
