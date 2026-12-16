---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "10-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "30-39"
lang: vi
permalink: /pi/tap7-so10/10-giai-bai-ky-truoc/
---

### P711. *(Mức B)*

Bác An có $$6$$ tấm thẻ $$A, B, C, D, E, F$$. Bác ghi các số nguyên dương $$1, 2, 3, 4, 5, 6$$ lên mỗi tấm thẻ, sao cho mỗi thẻ được ghi một số và không có hai thẻ nào có số giống nhau. Biết rằng tổng các số ghi ở các tấm thẻ $$A, B, C$$ bằng $$14$$ và tổng các số được ghi ở các tấm thẻ $$A, D, E$$ là $$12$$. Hỏi bác An có bao nhiêu cách ghi số như vậy?

**Lời giải** *(dựa theo lời giải của bạn Phạm Văn Đăng, lớp 11A, trường THPT Hà Đông, tỉnh Hải Dương)*.

Xét một cách ghi số tùy ý, thỏa mãn yêu cầu đề bài.

Ký hiệu $$a, b, c, d, e, f$$, tương ứng, là các số được ghi trên các tấm thẻ $$A, B, C, D, E, F$$.

Theo bài ra, ta có:

$$\{a; b; c; d; e; f\} = \{1; 2; 3; 4; 5; 6\}, \tag{1}$$

và

$$\begin{cases} a + b + c = 14 \\ a + d + e = 12. \end{cases} \tag{2}$$

Do đó

$$\begin{aligned} 14 + 12 &= (a + b + c) + (a + d + e) \\ &= a + (a + b + c + d + e) \\ &= a + ((1 + 2 + 3 + 4 + 5 + 6) - f) \quad (\text{do } (1)) \\ &= a - f + 21. \end{aligned}$$

Vì vậy,

$$a - f = 5. \tag{3}$$

Suy ra, $$a = 6$$ và $$f = 1$$, vì nếu ngược lại, $$a \neq 6$$ hoặc $$f \neq 1$$, thì từ $$(1)$$ ta có $$a \le 5$$ hoặc $$f \ge 2$$; dẫn tới

$$a - f \le 5 - 1 = 4 \quad (\text{do } f \ge 1 \text{ theo } (1)),$$

hoặc

$$a - f \le 6 - 2 = 4 \quad (\text{do } a \le 6 \text{ theo } (1)),$$

mâu thuẫn với $$(3)$$.

Vì $$a = 6$$ và $$f = 1$$, nên từ $$(1)$$ và $$(2)$$ ta có:

$$b, c, d, e \in \{2; 3; 4; 5\}; \tag{4}$$

$$\begin{cases} b + c = 8 \\ d + e = 6. \end{cases} \tag{5}$$

Từ $$(5)$$, do $$8, 6$$ là các số chẵn, suy ra $$b, c$$ có cùng tính chẵn – lẻ, và $$d, e$$ cũng có cùng tính chẵn – lẻ. $$(6)$$

Từ $$(4)$$, $$(5)$$ và $$(6)$$, suy ra $$b, c \in \{3; 5\}$$ và $$d, e \in \{2; 4\}$$.

Ngược lại, dễ thấy, ghi số $$6$$ lên thẻ $$A$$, các số $$3, 5$$, theo thứ tự tùy ý, lên các thẻ $$B, C$$, các số $$2, 4$$, theo thứ tự tùy ý, lên các thẻ $$D, E$$, số $$1$$ lên thẻ $$F$$ là một cách ghi thỏa mãn yêu cầu đề bài.

Vì vậy, tất cả các cách ghi số lên thẻ, thỏa mãn yêu cầu đề bài, là:

- $$A: 6, B: 3, C: 5, D: 2, E: 4, F: 1$$;
- $$A: 6, B: 3, C: 5, D: 4, E: 2, F: 1$$;
- $$A: 6, B: 5, C: 3, D: 2, E: 4, F: 1$$;
- $$A: 6, B: 5, C: 3, D: 4, E: 2, F: 1$$.

Vậy, bác An có tất cả bốn cách ghi số thỏa mãn yêu cầu đề bài.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có:

- Hai lời giải sai, gồm một lời giải có kết quả sai (do người giải bài “quên” điều kiện các số trên $$6$$ tấm thẻ phải đôi một khác nhau) và một lời giải tuy có kết quả đúng, nhưng cách tìm ra kết quả đó là sai (cụ thể, người giải bài đã lập luận rằng, vì có một cách ghi số lên hai thẻ $$A, F$$, hai cách ghi số lên hai thẻ $$B, C$$, và hai cách ghi số lên hai thẻ $$D, E$$, nên theo quy tắc cộng, số cách ghi số lên sáu tấm thẻ là $$2 + 2 = 4$$);
- Hai lời giải chưa hoàn chỉnh, gồm một lời giải được trình bày quá tắt (chỉ nêu các kết quả mà không trình bày các lập luận dẫn đến các kết quả đó), và một lời giải thiếu chính xác về logic.

*Hà Thanh*

---

### P712. *(Mức B)*

Tìm tất cả các số nguyên $$a$$ sao cho $$a^2 + a + 1$$ chỉ có ước nguyên tố không vượt quá $$5$$.

**Lời giải** *(dựa theo cách giải của đa số lời giải Tạp chí đã nhận được từ bạn đọc)*.

Xét số nguyên $$a$$ tùy ý. Đặt $$A = a^2 + a + 1$$; ta có $$A > 0$$.

Do $$A = a(a + 1) + 1$$ và $$a(a + 1)$$ chia hết cho $$2$$, nên $$A$$ không chia hết cho $$2$$. $$(1)$$

Tiếp theo, ta có:

$$4A = (2a + 1)^2 + 3. \tag{2}$$

Từ đó, do số dư trong phép chia một số chính phương cho $$5$$ chỉ có thể là $$0$$, hoặc $$1$$, hoặc $$4$$, suy ra $$4A$$ không chia hết cho $$5$$. Do đó, $$A$$ không chia hết cho $$5$$. $$(3)$$

Vì tất cả các số nguyên tố không vượt quá $$5$$ là $$2, 3, 5$$, nên từ $$(1)$$ và $$(3)$$ suy ra, nếu $$A$$ chỉ có ước nguyên tố không vượt quá $$5$$ thì $$A$$ chỉ chia hết cho $$3$$; nghĩa là, $$A$$ có dạng

$$A = 3^n, \tag{4}$$

với $$n$$ là một số nguyên dương.

Khi đó, $$4A$$ chia hết cho $$3$$. Vì thế, $$(2a + 1)^2$$ chia hết cho $$3$$ (do $$(2)$$). Mà $$3$$ là số nguyên tố nên $$2a + 1$$ chia hết cho $$3$$. Do đó, $$(2a + 1)^2$$ chia hết cho $$9$$. Từ đây và $$(2)$$ suy ra, $$4A$$ không chia hết cho $$9$$. Vì thế, $$A$$ không chia hết cho $$9$$. Suy ra, $$A = 3$$ (do $$(4)$$).

Ngược lại, với $$A = 3$$, ta có $$A$$ là số chỉ có ước nguyên tố không vượt quá $$5$$.

Như vậy, $$A$$ chỉ có ước nguyên tố không vượt quá $$5$$ khi và chỉ khi $$A = 3$$. Ta có:

$$\begin{aligned} A = 3 &\Leftrightarrow a^2 + a + 1 = 3 \\ &\Leftrightarrow (a - 1)(a + 2) = 0 \\ &\Leftrightarrow a \in \{-2; 1\}. \end{aligned}$$

Vậy, tất cả các số nguyên $$a$$ cần tìm, theo yêu cầu của đề bài, là: $$a = -2$$ và $$a = 1$$.

**Bình luận và Nhận xét**

Trong số tất cả lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã mắc một số nhầm lẫn trong các tính toán.

*Lưu Thị Thanh Hà*

---

### P713. *(Mức B)*

Xác định tất cả các cặp số thực $$(a; b)$$ sao cho $$a + b$$ là số nguyên và $$a^3 + b^3 = 2$$.

**Lời giải** *(phỏng theo ý giải của bạn Phạm Quang Thắng, lớp 7C, trường THCS Hồ Xuân Hương, huyện Quỳnh Lưu, tỉnh Nghệ An)*.

- Giả sử $$(a, b)$$ là cặp số thực thỏa mãn các điều kiện của đề bài. Ta có:

$$0 < 2 = a^3 + b^3 = (a + b)(a^2 - ab + b^2) = (a + b)\left(\left(a - \frac{b}{2}\right)^2 + \frac{3b^2}{4}\right).$$

Từ đó, do $$\left(a - \frac{b}{2}\right)^2 + \frac{3b^2}{4} \ge 0$$, suy ra

$$a + b > 0. \tag{1}$$

Vì thế, do $$ab \le \left(\frac{a + b}{2}\right)^2$$, nên $$ab(a + b) \le \frac{1}{4}(a + b)^3$$. Do đó

$$2 = a^3 + b^3 = (a + b)^3 - 3ab(a + b) \ge (a + b)^3 - \frac{3}{4}(a + b)^3 = \frac{1}{4}(a + b)^3.$$

Suy ra, $$(a + b)^3 \le 8$$. Từ đây và $$(1)$$, ta được $$0 < a + b \le 2$$.

Mà $$a + b$$ là số nguyên, nên

$$a + b \in \{1; 2\}. \tag{2}$$

Như vậy, nếu $$(a, b)$$ là cặp số thực thỏa mãn các điều kiện của đề bài thì $$a, b$$ thỏa mãn $$(2)$$ và $$a^3 + b^3 = 2$$.

- Ngược lại, nếu cặp số thực $$(a, b)$$ thỏa mãn $$(2)$$ và $$a^3 + b^3 = 2$$, thì nó là cặp số thỏa mãn các điều kiện của đề bài.
- Vì vậy, $$(a, b)$$ là cặp số thực thỏa mãn các điều kiện của đề bài khi và chỉ khi $$a, b$$ thỏa mãn một trong các hệ sau:

$$\begin{cases} a + b = 1 \\ a^3 + b^3 = 2 \end{cases} \quad \text{và} \quad \begin{cases} a + b = 2 \\ a^3 + b^3 = 2. \end{cases}$$

Ta có:

$$\begin{cases} a + b = 1 \\ a^3 + b^3 = 2 \end{cases} \Leftrightarrow \begin{cases} a + b = 1 \\ (a + b)^3 - 3ab(a + b) = 2 \end{cases} \Leftrightarrow \begin{cases} a + b = 1 \\ 1^3 - 3ab \cdot 1 = 2 \end{cases} \Leftrightarrow \begin{cases} a + b = 1 \\ ab = -\frac{1}{3}. \end{cases} \tag{I}$$

Bằng cách hoàn toàn tương tự, ta cũng có:

$$\begin{cases} a + b = 2 \\ a^3 + b^3 = 2 \end{cases} \Leftrightarrow \begin{cases} a + b = 2 \\ ab = 1. \end{cases} \tag{II}$$

Theo định lý Vi-ét (thuận và đảo) cho phương trình bậc hai, ta có:

- $$a, b$$ thỏa mãn hệ (I) khi và chỉ khi chúng là hai nghiệm của phương trình

$$x^2 - x - \frac{1}{3} = 0; \tag{3}$$

- $$a, b$$ thỏa mãn hệ (II) khi và chỉ khi chúng là hai nghiệm của phương trình

$$x^2 - 2x + 1 = 0. \tag{4}$$

Giải phương trình $$(3)$$, ta được hai nghiệm của nó là:

$$x_1 = \frac{3 - \sqrt{21}}{6} \quad \text{và} \quad x_2 = \frac{3 + \sqrt{21}}{6}.$$

Giải phương trình $$(4)$$, ta được hai nghiệm của nó là: $$x_1 = x_2 = 1$$.

Vì vậy, tất cả các cặp số thực $$(a, b)$$ thỏa mãn các điều kiện của đề bài là:

$$(a, b) = \left(\frac{3 - \sqrt{21}}{6}, \frac{3 + \sqrt{21}}{6}\right), \quad (a, b) = \left(\frac{3 + \sqrt{21}}{6}, \frac{3 - \sqrt{21}}{6}\right) \quad \text{và} \quad (a, b) = (1, 1).$$

**Bình luận và Nhận xét**

Tất cả các lời giải, mà Tạp chí nhận được từ bạn đọc, đều có kết quả đúng. Tuy nhiên, một số lời giải chưa đạt yêu cầu về logic, do người giải bài đã “quên” bước thử lại các cặp số $$(a, b)$$, tìm được nhờ phép suy luận “suy ra”.

*Lê Huy*

---

### P714. *(Mức B)*

Cho $$2023$$ số nguyên dương $$a_1, a_2, \dots, a_{2023}$$ thỏa mãn

$$\frac{1}{a_1^2} + \frac{1}{a_2^2} + \cdots + \frac{1}{a_{2023}^2} \ge 33.$$

Chứng minh rằng, trong $$2023$$ số đó, luôn tìm được ít nhất $$21$$ số bằng nhau.

**Lời giải** *(dựa theo cách giải của bạn Lê Nguyễn Hoàng Nhật Đình, lớp 8C, trường THCS Nguyễn Thái Bình, tỉnh Cà Mau)*.

Do tính bình đẳng của $$a_1, a_2, \dots, a_{2023}$$ trong giả thiết của bài toán, nên không mất tính tổng quát, có thể giả sử

$$a_1 \le a_2 \le \cdots \le a_{2021} \le a_{2022} \le a_{2023}. \tag{1}$$

Tiếp theo, ta sẽ chứng minh khẳng định của bài ra bằng phương pháp phản chứng.

Giả sử, ngược lại, trong $$2023$$ số đã cho, chỉ có thể tìm được không quá $$20$$ số bằng nhau. $$(2)$$

Khi đó, do $$(1)$$ và do $$a_1, a_2, \dots, a_{2023}$$ là các số nguyên dương, ta có:

$$a_{1 + k\cdot 20}, a_{2 + k\cdot 20}, \dots, a_{20 + k\cdot 20} \ge k + 1,$$

với mỗi $$k = 0, 1, 2, \dots, 100$$; và $$a_{2021}, a_{2022}, a_{2023} \ge 102$$. Do đó

$$\begin{aligned} \frac{1}{a_1^2} + \frac{1}{a_2^2} + \cdots + \frac{1}{a_{2023}^2} &\le 20\left(\frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \frac{1}{4^2} + \cdots + \frac{1}{101^2}\right) + \frac{3}{102^2} \\ &< 20\left(\frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \frac{1}{4^2} + \cdots + \frac{1}{102^2}\right). \end{aligned} \tag{3}$$

Do với mỗi số nguyên dương $$n$$ ta có

$$\frac{1}{n^2} = \frac{4}{4n^2} < \frac{4}{4n^2 - 1} = 2\left(\frac{1}{2n - 1} - \frac{1}{2n + 1}\right),$$

nên

$$\begin{aligned} \frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \frac{1}{4^2} + \cdots + \frac{1}{102^2} &< 1 + \frac{1}{4} + 2\left(\left(\frac{1}{5} - \frac{1}{7}\right) + \left(\frac{1}{7} - \frac{1}{9}\right) + \cdots + \left(\frac{1}{203} - \frac{1}{205}\right)\right) \\ &= \frac{5}{4} + 2\left(\frac{1}{5} - \frac{1}{205}\right) < \frac{5}{4} + \frac{2}{5} = \frac{33}{20}. \end{aligned} \tag{4}$$

Từ $$(3)$$ và $$(4)$$, suy ra

$$\frac{1}{a_1^2} + \frac{1}{a_2^2} + \cdots + \frac{1}{a_{2023}^2} < 33,$$

mâu thuẫn với giả thiết của đề bài. Mâu thuẫn nhận được cho thấy giả sử $$(2)$$ là sai. Vì vậy, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Theo người chấm bài, bài đã ra là một bài toán thú vị và không dễ, tuy định hướng giải bài rất rõ ràng và tự nhiên. Một trong những điểm khó trong việc giải bài toán, theo định hướng phản chứng, là biết sử dụng giả thiết phản chứng để nhìn ra đánh giá $$(3)$$, trong Lời giải trên.
2. Với $$n$$ là một số nguyên dương lớn hơn $$1$$, một trong các đánh giá quen thuộc cho $$\frac{1}{n^2}$$ thường được sử dụng trong giải toán, là

$$\frac{1}{n^2} < \frac{1}{n(n - 1)} = \frac{1}{n} - \frac{1}{n - 1} \quad \text{(tức } \frac{1}{n - 1} - \frac{1}{n}\text{)}.$$

Tuy nhiên, sử dụng đánh giá này để đánh giá tổng ở vế phải của $$(3)$$ (trong Lời giải trên) sẽ không thu được kết quả mong muốn.

3. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai.

*Võ Quốc Bá Cẩn*

---

### P715. *(Mức B)*

Cho tam giác không cân $$ABC$$ nội tiếp đường tròn $$(O)$$, có $$M$$ là trung điểm $$BC$$. Đường tròn ngoại tiếp tam giác $$AMO$$ cắt đường tròn $$(O)$$ tại điểm thứ hai $$D$$. Đường thẳng $$AM$$ cắt $$(O)$$ tại điểm thứ hai $$E$$. Chứng minh rằng $$DE \parallel BC$$.

**Lời giải** *(dựa theo cách giải của bạn Nguyễn Tuấn Kiệt, lớp 11T1, trường THPT chuyên Nguyễn Bỉnh Khiêm, tỉnh Vĩnh Long)*.

Do tồn tại tam giác $$AMO$$ (theo giả thiết của bài toán) nên $$M$$ không trùng $$O$$. Vì thế, từ giả thiết $$M$$ là trung điểm của $$BC$$ suy ra

$$OM \perp BC,$$

và tam giác $$ABC$$ không vuông tại $$A$$. $$(1)$$

Xét hai trường hợp sau:

- **Trường hợp 1:** góc $$BAC$$ là góc nhọn (xem Hình 1).

![Hình 1 bài P715](/public/pi/tap7-so10/figures/fig-10-p715-h1.svg)

Dễ thấy, trong trường hợp này, tứ giác $$AOMD$$ là một tứ giác lồi. Vì thế, từ tính nội tiếp của tứ giác đó, ta có:

$$\angle DOM = \angle DAM = \angle DAE = \frac{1}{2}\angle DOE.$$

Suy ra, $$OM$$ là phân giác trong của góc $$DOE$$. Mà tam giác $$DOE$$ cân tại $$O$$ nên $$OM$$ cũng là đường cao của tam giác đó. Vì vậy,

$$OM \perp DE. \tag{2}$$

Từ $$(1)$$ và $$(2)$$, suy ra $$DE \parallel BC$$.

- **Trường hợp 2:** góc $$BAC$$ là góc tù (xem Hình 2).

![Hình 2 bài P715](/public/pi/tap7-so10/figures/fig-10-p715-h2.svg)

Trong trường hợp này, tứ giác $$AMOD$$ là một tứ giác lồi.

Do đó, gọi $$F$$ là giao điểm của đường thẳng $$MO$$ và $$DE$$, từ tính nội tiếp của tứ giác $$AMOD$$, ta có:

$$\angle DOF = 180^\circ - \angle DOM = \angle DAM = \angle DAE = \frac{1}{2}\angle DOE.$$

Suy ra, $$OF$$ là phân giác trong của góc $$DOE$$. Mà tam giác $$DOE$$ cân tại $$O$$ nên $$OF$$ cũng là đường cao của tam giác đó. Vì vậy,

$$OM \perp DE. \tag{3}$$

Từ $$(1)$$ và $$(3)$$, suy ra $$DE \parallel BC$$.

Kết quả xét hai trường hợp nêu trên cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, chỉ có năm lời giải đúng và hoàn chỉnh; các lời giải còn lại đều mắc các sai sót, như nhầm lẫn giữa đường tròn $$(O)$$ và đường tròn $$(AMO)$$, hoặc chỉ xét trường hợp góc $$BAC$$ là góc nhọn,...

*Hạ Vũ Anh*

---

### P716. *(Mức B)*

Trong một lớp học có $$33$$ học sinh. Mỗi bạn viết lên bảng số người trong lớp có cùng tên với mình và số người có cùng họ với mình (không tính bản thân người đó). Sau khi tất cả học sinh hoàn thành việc viết số, thì trên bảng mỗi số $$0, 1, 2, \dots, 10$$ đều xuất hiện ít nhất một lần. Hỏi số $$6$$ xuất hiện bao nhiêu lần?

**Lời giải** *(dựa theo lời giải của các bạn: Nguyễn Tuấn Kiệt, lớp 11T1, trường THPT chuyên Nguyễn Bỉnh Khiêm, tỉnh Vĩnh Long, và Phạm Hồng Thanh Thảo, lớp 11T1, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp)*.

Ký hiệu $$s_n$$ là số lần xuất hiện trên bảng của số tự nhiên $$n$$.

Theo giả thiết của bài ra, số tự nhiên $$n$$ được viết lên bảng chỉ khi có ít nhất một nhóm gồm đúng $$n + 1$$ học sinh có cùng tên, hoặc có cùng họ; và khi đó, mỗi học sinh trong mỗi nhóm như vậy đều viết lên bảng một số $$n$$. Do vậy, với mỗi số $$n$$ được viết lên bảng, ta đều có:

$$s_n \ge n + 1.$$

Từ đó, do lớp có $$33$$ học sinh, mỗi học sinh đều viết lên bảng hai số tự nhiên, và do trong các số có mặt trên bảng có đầy đủ các số tự nhiên từ $$0$$ đến $$10$$, nên ta có:

$$\begin{aligned} 2 \cdot 33 &\ge s_0 + s_1 + s_2 + \cdots + s_{10} \\ &\ge (0 + 1) + (1 + 1) + (2 + 1) + \cdots + (10 + 1) \\ &= 1 + 2 + 3 + \cdots + 11 = 66. \end{aligned}$$

Suy ra, ở các bất đẳng thức vừa nêu trên đều phải xảy ra dấu “$$=$$”.

Như vậy, ở trên bảng chỉ có các số tự nhiên $$0, 1, 2, \dots, 10$$, và với mỗi $$n \in \{0; 1; 2; \dots; 10\}$$, đều có

$$s_n = n + 1.$$

Suy ra, $$s_6 = 7$$; nghĩa là, số $$6$$ xuất hiện $$7$$ lần trên bảng.

**Bình luận và Nhận xét**

1. Đánh giá cho $$s_n$$, được nêu ở Lời giải trên, là một đánh giá khá thô. Dùng đánh giá đó, bạn đọc sẽ không thể giải được, chẳng hạn, bài toán “cùng kiểu” (với bài đã ra) dưới đây:

> **Bài toán “cùng kiểu”.** *Một lớp học có $$37$$ học sinh. Mỗi bạn đều viết lên bảng số người trong lớp có cùng tên với mình và số người trong lớp có cùng họ với mình (không tính bản thân người đó). Sau khi tất cả học sinh hoàn thành việc viết như vậy, người ta thấy, tất cả các số tự nhiên có mặt trên bảng là: $$0, 1, 2, \dots, 10$$. Hỏi số $$8$$ có mặt bao nhiêu lần?*

Để giải được bài toán vừa nêu trên, bạn đọc cần tới một đánh giá cho $$s_n$$, tinh hơn đánh giá đã nêu ở Lời giải trên. Mời các bạn đọc có quan tâm cùng thử sức.

2. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Nguyễn Khắc Minh*

---

### P717. *(Mức A)*

Chứng minh rằng, với mọi bộ ba số thực $$(a; b; c)$$ thỏa mãn $$ac \neq 0$$ và $$b^2 \ge 4ac$$, ta có

$$(a - b)^4 + (b - c)^4 + (c - a)^4 \ge \frac{81}{128}c^4.$$

**Lời giải** *(của người chấm bài)*.

Do $$ac \neq 0$$, nên $$c \neq 0$$. Vì vậy, bất đẳng thức cần chứng minh theo yêu cầu đề bài tương đương với bất đẳng thức:

$$\left(\frac{a}{c} - \frac{b}{c}\right)^4 + \left(\frac{b}{c} - 1\right)^4 + \left(1 - \frac{a}{c}\right)^4 \ge \frac{81}{128}. \tag{1}$$

Đặt $$x = \frac{b}{c}$$ và $$y = \frac{a}{c}$$; khi đó, bất đẳng thức $$(1)$$ trở thành:

$$(y - x)^4 + (x - 1)^4 + (1 - y)^4 \ge \frac{81}{128}. \tag{2}$$

Lại có: $$ac \neq 0 \Leftrightarrow y \neq 0$$, và $$b^2 \ge 4ac \Leftrightarrow x^2 \ge 4y$$.

Vì vậy, theo bài ra, ta cần chứng minh bất đẳng thức $$(2)$$, với $$x, y$$ là các số thực thỏa mãn:

$$y \neq 0 \quad \text{và} \quad 4y \le x^2. \tag{3}$$

Xét các số thực $$x, y$$ thỏa mãn $$(3)$$. Xảy ra hai trường hợp sau:

- **Trường hợp 1:** Trong hai số $$x, y$$, có ít nhất một số không thuộc khoảng $$(0; 2)$$.

Khi đó, hiển nhiên có

$$(x - 1)^4 + (1 - y)^4 \ge 1 > \frac{81}{128}.$$

Do đó, $$(2)$$ là một bất đẳng thức đúng, trong trường hợp này.

- **Trường hợp 2:** $$x, y \in (0; 2)$$.

Khi đó, ta có:

$$0 < 4y \le x^2 < 2x < 2(x + 1); \tag{4}$$

suy ra, $$0 < y < \frac{x + 1}{2}$$.

Xét số thực $$x$$ tùy ý thuộc khoảng $$(0; 2)$$. Xét hàm số

$$f(y) = (y - x)^4 + (1 - y)^4 + (x - 1)^4,$$

xác định trên khoảng $$\left(0; \frac{x + 1}{2}\right)$$. Ta có:

$$\begin{aligned} f'(y) &= 4(y - x)^3 - 4(1 - y)^3 \\ &= 4(2y - x - 1)\left((y - x)^2 + (y - x)(1 - y) + (1 - y)^2\right) \\ &= 8\left(y - \frac{x + 1}{2}\right)\left(\left((y - x) + \frac{1}{2}(1 - y)\right)^2 + \frac{3}{4}(1 - y)^2\right) \le 0, \end{aligned}$$

với mọi $$y \in \left(0; \frac{x + 1}{2}\right)$$.

Do đó, hàm số $$f(y)$$ nghịch biến trên $$\left(0; \frac{x + 1}{2}\right)$$. Vì thế, từ $$0 < \frac{x^2}{4} < \frac{x + 1}{2}$$ (theo $$(4)$$), suy ra $$f(y) \ge f\left(\frac{x^2}{4}\right)$$ với mọi $$y$$ thỏa mãn $$0 < 4y \le x^2$$; nghĩa là, ta có:

$$(y - x)^4 + (1 - y)^4 + (x - 1)^4 \ge \left(\frac{x^2}{4} - x\right)^4 + \left(1 - \frac{x^2}{4}\right)^4 + (x - 1)^4, \tag{5}$$

với mọi $$y$$ mà $$0 < 4y \le x^2$$.

Do số thực $$x$$ được xét là số tùy ý thuộc $$(0; 2)$$ nên ta có $$(5)$$ với mọi $$x, y \in (0; 2)$$, mà $$0 < 4y \le x^2$$ (tức, với mọi $$x, y$$ thỏa mãn $$(3)$$ và thuộc $$(0; 2)$$).

Tiếp theo, ta sẽ chứng minh

$$\left(\frac{x^2}{4} - x\right)^4 + \left(1 - \frac{x^2}{4}\right)^4 + (x - 1)^4 \ge \frac{81}{128}, \tag{6}$$

với mọi $$x \in (0; 2)$$.

Trước hết, nhận thấy

$$\left(\frac{x^2}{4} - x\right) + \left(1 - \frac{x^2}{4}\right) + (x - 1) = 0.$$

Do đó, theo một hằng đẳng thức quen thuộc, ta có:

$$\left(\frac{x^2}{4} - x\right)^4 + \left(1 - \frac{x^2}{4}\right)^4 + (x - 1)^4 = \frac{1}{2}\left(\left(\frac{x^2}{4} - x\right)^2 + \left(1 - \frac{x^2}{4}\right)^2 + (x - 1)^2\right)^2.$$

Vì vậy

$$(6) \Leftrightarrow \left(\frac{x^2}{4} - x\right)^2 + \left(1 - \frac{x^2}{4}\right)^2 + (x - 1)^2 \ge \frac{9}{8}. \tag{7}$$

Ta có:

$$\begin{aligned} (7) &\Leftrightarrow \left(\frac{x^2}{4} - x\right)^2 - \frac{9}{16} + \left(1 - \frac{x^2}{4}\right)^2 - \frac{9}{16} + (x - 1)^2 \ge 0 \\ &\Leftrightarrow \left(\frac{x^2}{4} - x - \frac{3}{4}\right)\left(\frac{x^2}{4} - x + \frac{3}{4}\right) + \left(1 - \frac{x^2}{4} - \frac{3}{4}\right)\left(1 - \frac{x^2}{4} + \frac{3}{4}\right) + (x - 1)^2 \ge 0 \\ &\Leftrightarrow \frac{1}{16}(x^2 - 4x - 3)(x^2 - 4x + 3) + \frac{1}{16}(1 - x^2)(7 - x^2) + (x - 1)^2 \ge 0 \\ &\Leftrightarrow \frac{1}{16}(x - 1)\left((x^2 - 4x - 3)(x - 3) + (x + 1)(x^2 - 7)\right) + (x - 1)^2 \ge 0 \\ &\Leftrightarrow \frac{1}{8}(x - 1)(x^3 - 3x^2 + x + 1) + (x - 1)^2 \ge 0 \\ &\Leftrightarrow \frac{1}{8}(x - 1)^2(x^2 - 2x - 1) + (x - 1)^2 \ge 0 \\ &\Leftrightarrow (x - 1)^2(x^2 - 2x + 7) \ge 0. \end{aligned} \tag{8}$$

Hiển nhiên, $$(8)$$ là một bất đẳng thức đúng với mọi $$x \in (0; 2)$$; do đó, $$(7)$$ là một bất đẳng thức đúng với mọi $$x \in (0; 2)$$. Vì vậy, $$(6)$$ là một bất đẳng thức đúng với mọi $$x \in (0; 2)$$. Từ $$(5)$$ và $$(6)$$ suy ra, $$(2)$$ là một bất đẳng thức đúng với mọi $$x, y$$ thỏa mãn $$(3)$$ và thuộc $$(0; 2)$$.

Kết quả xét hai trường hợp nêu trên cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Ngoài phương pháp đại số đã trình bày ở Lời giải trên, còn có thể chứng minh bất đẳng thức $$(7)$$ bằng phương pháp giải tích (khảo sát hàm số).
2. Theo ý kiến chủ quan của người chấm bài, bài đã ra là một bài toán đẹp, một ví dụ hay về việc vận dụng linh hoạt phương pháp đại số và phương pháp giải tích trong chứng minh bất đẳng thức.
3. Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có một lời giải không hoàn chỉnh, do người giải bài đã bỏ qua, không trình bày chứng minh của một bất đẳng thức then chốt được sử dụng trong lời giải.
4. Bài đã ra khiến người chấm bài liên tưởng đến một kết quả rất đẹp khác, đã được sử dụng làm một bài toán thi, trong Đề thi chọn Đội tuyển học sinh Việt Nam tham dự Olympic Toán học Quốc tế năm $$1996$$ (IMO 1996). Bài toán đó như sau:

> **Bài 3 Đề thi chọn Đội tuyển học sinh VN tham dự IMO 1996.** *Xét các số thực $$a, b, c$$. Tìm giá trị nhỏ nhất của biểu thức:*
>
> $$f(a, b, c) = (a + b)^4 + (b + c)^4 + (c + a)^4 - \frac{4}{7}(a^4 + b^4 + c^4).$$

Theo Đáp án của Đề thi, để giải bài toán trên, ta chứng minh bất đẳng thức

$$(a + b)^4 + (b + c)^4 + (c + a)^4 \ge \frac{4}{7}(a^4 + b^4 + c^4).$$

Bất đẳng thức trên được chứng minh bằng cách chuẩn hóa, rồi dồn biến, đưa bất đẳng thức đó về một bất đẳng thức một biến; sau đó, chứng minh bất đẳng thức một biến thu được bằng phương pháp giải tích (khảo sát hàm số). Bên cạnh cách chứng minh này, bất đẳng thức trên còn có một cách chứng minh thuần túy đại số rất đẹp; tóm tắt như sau:

“Ta sẽ chứng minh bất đẳng thức mạnh hơn sau

$$(a + b)^4 + (b + c)^4 + (c + a)^4 \ge \frac{4}{7}\left(a^4 + b^4 + c^4 + (a + b + c)^4\right). \tag{*}$$

Đặt $$x = a + b, y = b + c, z = c + a$$; viết lại bất đẳng thức $$(*)$$ dưới dạng một bất đẳng thức của các biến $$x, y, z$$, gọi là bất đẳng thức $$(**)$$. Sau đó, sử dụng các phép biến đổi đại số, biến đổi tương đương bất đẳng thức $$(**)$$ về bất đẳng thức

$$x^4 + y^4 + z^4 \ge x^2y^2 + y^2z^2 + z^2x^2.$$

Bất đẳng thức vừa nêu trên hiển nhiên đúng; do đó, bất đẳng thức $$(*)$$ được chứng minh.”

Cách chứng minh thuần túy đại số này do thầy *Võ Quốc Bá Cẩn* tìm ra; và do đã gần $$30$$ năm trôi qua, người chấm bài xin phép được “bật mí”, tác giả của bài toán thi trên đây là thầy *Nguyễn Khắc Minh*.

5. Người chấm bài có linh cảm rằng, bài P717 có một lời giải đại số thuần túy. Mời các bạn đọc có quan tâm cùng tìm hiểu.

*Trần Nam Dũng*

---

### P718. *(Mức A)*

Cho tam giác $$ABC$$ và $$P$$ là một điểm cố định nằm trong tam giác đó. Một đường thẳng $$d$$ quay quanh điểm $$P$$, cắt các đường thẳng $$BC, CA, AB$$ tương ứng tại các điểm $$D, E, F$$. Gọi $$Q$$ là giao điểm thứ hai của hai đường tròn $$(ADE)$$ và $$(APF)$$. Chứng minh rằng, $$Q$$ luôn thuộc một đường tròn cố định.

**Lời giải** *(dựa theo Đáp án của bài toán)*.

Trước hết, ta nhắc lại (không chứng minh) Bổ đề sau:

**Bổ đề** *(về ba đường tròn đồng trục)*. Cho ba đường tròn đồng trục $$(O_1), (O_2), (O_3)$$. Khi đó, với mọi cặp điểm $$X, Y$$ trên đường tròn $$(O_3)$$ ta đều có

$$\frac{P_{X/(O_1)}}{P_{X/(O_2)}} = \frac{P_{Y/(O_1)}}{P_{Y/(O_2)}}.$$

*Trở lại bài toán.*

![Hình bài P718](/public/pi/tap7-so10/figures/fig-10-p718.svg)

Do $$P$$ nằm trong tam giác $$ABC$$ nên $$d$$ cắt hai trong ba đường thẳng $$BC, CA, AB$$ tại điểm trong của hai cạnh và cắt đường thẳng còn lại tại điểm nằm ngoài cạnh thứ ba của tam giác đó.

Giả sử $$E, F$$, tương ứng, nằm trong các cạnh $$CA, AB$$, và $$D$$ nằm trên tia đối của tia $$BC$$. $$(1)$$ (Các trường hợp còn lại được xét tương tự.)

Gọi $$X, Y$$, tương ứng, là giao điểm thứ hai của $$BC, CA$$ và đường tròn $$(ABQ)$$.

Do bốn điểm $$A, B, X, Y$$ cùng thuộc một đường tròn, nên

$$(BC; XY) \equiv (XB; XY) \equiv (AB; AY) \equiv (AB; AC) \pmod{\pi}.$$

Do đó, đường thẳng $$XY$$ có phương không đổi. $$(2)$$

Áp dụng định lý Menelaus cho tam giác $$CDE$$ với cát tuyến $$BFA$$, ta được:

$$\frac{BD}{BC} \cdot \frac{AC}{AE} \cdot \frac{FE}{FD} = 1;$$

suy ra,

$$\frac{FD}{FE} = \frac{DB}{EA} \cdot \frac{CA}{CB}. \tag{3}$$

Dễ thấy, hai tam giác $$CXY$$ và $$CAB$$ đồng dạng với nhau (trường hợp g.g). Do đó

$$\frac{CA}{CB} = \frac{CX}{CY}. \tag{4}$$

Từ $$(3)$$ và $$(4)$$, suy ra

$$\frac{FD}{FE} = \frac{DB}{EA} \cdot \frac{CX}{CY}. \tag{5}$$

Do ba đường tròn $$(APF), (ADE), (ABXY)$$ đồng trục, nên áp dụng Bổ đề nêu trên cho cặp điểm $$D, E$$ của đường tròn $$(ADE)$$, ta được:

$$\frac{DF \cdot DP}{DB \cdot DX} = \frac{P_{D/(APF)}}{P_{D/(ABXY)}} = \frac{P_{E/(APF)}}{P_{E/(ABXY)}} = \frac{EP \cdot EF}{EY \cdot EA}.$$

Suy ra

$$\frac{FD}{FE} = \frac{PE \cdot DB \cdot DX}{PD \cdot EY \cdot EA}. \tag{6}$$

Từ $$(5)$$ và $$(6)$$, ta được:

$$\frac{CX}{CY} = \frac{PE \cdot DX}{PD \cdot EY};$$

suy ra

$$\frac{XC}{XD} \cdot \frac{PD}{PE} \cdot \frac{YE}{YC} = 1.$$

Hơn nữa, do $$(1)$$ nên $$X$$ nằm giữa $$C$$ và $$D$$; $$P$$ nằm giữa $$E$$ và $$F$$; $$Y$$ thuộc tia đối của tia $$EC$$. Vì thế, áp dụng định lý Menelaus cho tam giác $$CDE$$, ta được $$X, P, Y$$ là ba điểm thẳng hàng. Từ đây và $$(2)$$, do $$P$$ là điểm cố định, suy ra $$X, Y$$ là các điểm cố định. Vì vậy, $$(AXY)$$ là đường tròn cố định; mà $$Q$$ thuộc $$(AXY)$$ nên ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Rất tiếc, tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải không đúng, do người giải bài mô tả không chính xác phép nghịch đảo, và chưa xét hết các trường hợp có thể xảy ra trong quan hệ tương đối giữa đường tròn $$(APE)$$ và đường thẳng $$AB$$, giữa đường tròn $$(APF)$$ và đường thẳng $$AC$$.

*Hạ Vũ Anh*

---

### P719. *(Mức A)*

Cho $$S$$ là một tập hữu hạn các số nguyên lớn hơn $$1$$ thoả mãn: với mỗi số nguyên dương $$n$$, tồn tại $$x \in S$$ sao cho hoặc $$x, n$$ nguyên tố cùng nhau, hoặc $$n$$ chia hết cho $$x$$. Chứng minh rằng, tồn tại $$x, y \in S$$ (có thể $$x = y$$) sao cho ước chung lớn nhất của $$x, y$$ là một số nguyên tố.

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Tuấn Kiệt, lớp 11T1, trường THPT chuyên Nguyễn Bỉnh Khiêm, tỉnh Vĩnh Long)*.

Trong phần trình bày dưới đây, $$(a, b)$$ ký hiệu ước chung lớn nhất của hai số nguyên $$a, b$$.

Xét hai trường hợp sau:

- **Trường hợp 1:** Tập $$S$$ có chứa số nguyên tố.

Khi đó, chọn $$x = y = p$$, với $$p$$ là một số nguyên tố thuộc $$S$$, ta sẽ có hai số $$x, y$$ thỏa mãn các điều kiện của đề bài.

- **Trường hợp 2:** Tập $$S$$ không chứa số nguyên tố.

Khi đó, do $$S$$ chỉ chứa các số nguyên lớn hơn $$1$$, nên mọi số thuộc $$S$$ đều là hợp số. $$(1)$$

Gọi $$P$$ là tập gồm và chỉ gồm các số nguyên tố, mà mỗi số đều là ước nguyên tố bé nhất của ít nhất một số thuộc $$S$$. Do $$S$$ là tập hữu hạn khác rỗng, nên $$P$$ là tập hữu hạn khác rỗng.

Dễ thấy, $$P$$ có ít nhất hai phần tử, vì nếu ngược lại, $$P$$ chỉ có đúng một phần tử, gọi là $$q$$, thì bằng cách chọn $$n = q$$, từ giả thiết của bài toán dễ dàng suy ra, $$q \in S$$, mâu thuẫn với $$(1)$$ (do $$q$$ là số nguyên tố).

Xét số nguyên dương $$m$$ bằng tích của tất cả các số thuộc $$P$$. Ta có $$m > 1$$ và $$(m, s) > 1$$ với mọi $$s \in S$$. Do đó, theo giả thiết của bài ra, tồn tại số $$x \in S$$ sao cho $$m$$ chia hết cho $$x$$.

Từ định nghĩa số $$m$$, hiển nhiên suy ra:

- Tập các ước nguyên tố của $$x$$ là một tập con của $$P$$; $$(2)$$
- Trong phân tích chuẩn của $$x$$, số mũ của mỗi ước nguyên tố đều bằng $$1$$. $$(3)$$

Do $$x$$ là hợp số, nên từ $$(3)$$ suy ra, $$x$$ có ít nhất hai ước nguyên tố. Gọi $$p$$ là ước nguyên tố lớn nhất của $$x$$. Do $$(2)$$, nên $$p \in P$$. Vì thế, tồn tại số $$y \in S$$ sao cho $$p$$ là ước nguyên tố bé nhất của $$y$$.

Vì $$p$$ là ước nguyên tố lớn nhất của $$x$$, và là ước nguyên tố bé nhất của $$y$$, nên $$p$$ là ước nguyên tố chung duy nhất của $$x$$ và $$y$$. Từ đây và $$(3)$$, suy ra $$(x, y) = p$$. Vì thế, $$x, y$$ là hai số thỏa mãn các điều kiện của đề bài.

Kết quả xét hai trường hợp trên đây cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Lời giải của bạn *Nguyễn Tuấn Kiệt* là lời giải đúng duy nhất, trong số các lời giải Tạp chí đã nhận được từ bạn đọc. Tất cả các lời giải còn lại đều là lời giải sai, do người giải bài đã khẳng định sai rằng, trong tập $$S$$ phải có ít nhất một số nguyên tố. *(Bạn đọc có thể dễ dàng kiểm chứng rằng, tập $$S = \{6; 10; 15\}$$ là một tập chỉ chứa các hợp số và thỏa mãn giả thiết của đề bài.)*

*Lưu Thị Thanh Hà*

---

### DANH SÁCH HỌC SINH CÓ LỜI GIẢI HOÀN CHỈNH

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- **Trường THCS Nguyễn Thái Bình**, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 8C; P711, P712, P713, P714, P715).
- **Trường THCS Lê Quý Đôn**, quận 3, Tp. Hồ Chí Minh: *Nguyễn Chánh Thiện* (lớp 8/14; P712).
- **Trường THCS Lê Hồng Phong**, huyện Hưng Nguyên, tỉnh Nghệ An: *Trịnh Bá Hiếu* (lớp 8A; P711, P712).
- **Trường THCS Hồ Xuân Hương**, huyện Quỳnh Lưu, tỉnh Nghệ An: *Phạm Quang Thắng* (lớp 7C; P712, P713, P714).
- **Trường THCS Phúc Yên**, Thành phố Phúc Yên, tỉnh Vĩnh Phúc: *Vũ Bảo Lân* (lớp 8A5; P715).

**KHỐI THPT**

- **Trường THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Đỗ Duy Quang* (lớp 11T1; P711, P712, P715), *Phạm Hồng Thanh Thảo* (lớp 11T1; P716).
- **Trường THPT Hà Đông**, tỉnh Hải Dương: *Phạm Văn Đăng* (lớp 11A; P711).
- **Trường THPT chuyên Lê Hồng Phong**, Tp. Hồ Chí Minh: *Hồ Hữu Trí* (lớp 10CT1; P715).
- **Trường THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Võ Minh Hiển* (lớp 11 Toán 1; P712).
- **Trường THPT chuyên Nguyễn Bỉnh Khiêm**, tỉnh Vĩnh Long: *Nguyễn Tuấn Kiệt* (lớp 11T1; P711, P712, P713, P714, P715, P716, P719).
- **Trường THPT chuyên Tự nhiên**, ĐHKHTN – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 11A1 Toán; P717).
