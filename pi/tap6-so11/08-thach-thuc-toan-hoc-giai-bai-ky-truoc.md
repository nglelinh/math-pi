---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "24–33"
lang: vi
permalink: /pi/tap6-so11/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P621. *(Mức B)*

Xét ba số nguyên tố có tổng bằng $$242$$. Hỏi, tích của chúng lớn nhất bằng bao nhiêu?

**Lời giải** *(dựa theo cách giải của bạn Võ Trần Tiến, lớp 8⁵, trường THCS Long Bình Điền, tỉnh Tiền Giang).*

Ta biết rằng, tổng của ba số nguyên dương là một số chẵn khi và chỉ khi trong ba số đó, có đúng một số chẵn, hoặc cả ba số đều là số chẵn. Vì thế, do $$242$$ là số chẵn và do chỉ có đúng một số nguyên tố chẵn, là $$2$$, nên trong ba số nguyên tố thỏa mãn điều kiện đề bài, phải có một số là $$2$$, và hai số còn lại là hai số lẻ. Gọi hai số lẻ này là $$a, b$$, và ký hiệu $$T$$ là tích của ba số được xét; ta có

$$a + b = 242 - 2 = 240, \tag{1}$$

và $$T = 2ab$$.

Không mất tính tổng quát, giả sử $$a \ge b$$. Khi đó, $$a + b \le 2a$$; kết hợp với $$(1)$$, suy ra, $$a \ge 120$$. Mà $$a$$ là số nguyên tố và $$120$$ không là số nguyên tố, nên ta có $$a > 120$$. Do đó, đặt $$a = 120 + m$$, ta có $$m$$ là số nguyên dương lẻ (do $$a$$ là số lẻ), và

$$b = 240 - a = 240 - (120 + m) = 120 - m.$$

Suy ra:

$$\begin{aligned}
T &= 2(120 + m)(120 - m) \\
&= 2(120^2 - m^2). \tag{2}
\end{aligned}$$

Do đó, $$T$$ lớn nhất khi $$m$$ là số nguyên dương lẻ nhỏ nhất, sao cho $$120 + m$$ và $$120 - m$$ cùng là số nguyên tố.

Với $$m = 1, 3, 5$$, ta có $$120 + m = 121, 123, 125$$, đều là hợp số (do $$121 \mathbin{\vdots} 11$$, $$123 \mathbin{\vdots} 3$$ và $$125 \mathbin{\vdots} 5$$).

Với $$m = 7$$, ta có $$120 + m = 127$$, là số nguyên tố; đồng thời, $$120 - m = 113$$, cũng là số nguyên tố.

Vì vậy, $$T$$ lớn nhất khi $$m = 7$$. Do đó, theo $$(2)$$, giá trị lớn nhất của $$T$$ bằng

$$2\left(120^2 - 7^2\right) = 28702.$$

Ta có điều phải tìm theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Có thể thấy, ngoài bộ $$(2, 113, 127)$$, còn có nhiều bộ ba số nguyên tố có tổng bằng $$242$$; chẳng hạn, các bộ $$(2, 7, 233)$$, $$(2, 11, 229)$$, $$(2, 13, 227)$$, $$(2, 17, 223), \ldots$$ Vì thế, câu hỏi đặt ra ở đề bài là có nghĩa.
2. Dựa vào một số ý đã nêu ở Lời giải trên, bạn đọc có thể dễ dàng tìm ra *tất cả* các bộ ba số nguyên tố có tổng bằng $$242$$.
3. Rất tiếc, trong số các lời giải Tạp chí nhận được từ bạn đọc, có một lời giải sai (tuy có đáp số đúng), do người giải bài đã khẳng định tích $$T$$ (theo ký hiệu ở Lời giải trên đây) lớn nhất, khi ba số nguyên tố là $$2, 113, 127$$, mà không có bất cứ lời giải thích hợp lý nào. Bên cạnh lời giải sai này, còn có một lời giải không được coi là lời giải hoàn chỉnh, do người giải bài chưa khẳng định được $$113$$ và $$127$$ là các số nguyên tố thỏa mãn điều kiện đã đặt ra ở lời giải của mình, để tích $$T$$ là lớn nhất.

*Lê Huy*

---

## P622. *(Mức B)*

Cho $$x, y, z$$ là các số thực khác $$0$$, thoả mãn

$$\frac{x^2 + y}{y^2} = \frac{y^2 + z}{z^2} = \frac{z^2 + x}{x^2} = 2.$$

Chứng minh rằng $$\frac{x}{y^2} + \frac{y}{z^2} + \frac{z}{x^2}$$ là một số nguyên.

**Lời giải** *(của người chấm bài).*

Đặt $$P = \frac{x}{y^2} + \frac{y}{z^2} + \frac{z}{x^2}$$.

Từ giả thiết của bài ra, ta có:

$$\begin{aligned}
x^2 &= y(2y - 1), \tag{1} \\
y^2 &= z(2z - 1), \tag{2} \\
z^2 &= x(2x - 1). \tag{3}
\end{aligned}$$

Tiếp theo, cũng từ giả thiết của bài ra, theo tính chất của dãy tỉ số bằng nhau, ta có:

$$\frac{(x^2 + y^2 + z^2) + (x + y + z)}{x^2 + y^2 + z^2} = 2;$$

do đó, $$x^2 + y^2 + z^2 = x + y + z$$. $$\tag{4}$$

Xét hai trường hợp sau:

- *Trường hợp 1:* Trong ba số $$x, y, z$$, có ít nhất một số bằng $$1$$.

Do $$P$$ đối xứng đối với các hoán vị vòng quanh của $$x, y, z$$, nên không mất tính tổng quát, giả sử $$x = 1$$.

Khi đó, $$z^2 = 1$$ (theo $$(3)$$); suy ra, $$z = \pm 1$$.

Nếu $$z = -1$$ thì $$y^2 = 3$$ (theo $$(2)$$); do đó, theo $$(1)$$, $$y = 5$$, mâu thuẫn với $$y^2 = 3$$.

Vì vậy, $$z = 1$$; suy ra, $$y^2 = 1$$ (theo $$(2)$$). Do đó, $$y = 1$$ (theo $$(1)$$).

Như vậy, trong trường hợp này, $$x = y = z = 1$$. Do đó, $$P = 1 + 1 + 1 = 3 \in \mathbb{Z}$$.

- *Trường hợp 2:* Cả ba số $$x, y, z$$ đều khác $$1$$.

Do $$x, y, z \ne 0$$ nên

$$\begin{aligned}
P &= \frac{x^2}{xy^2} + \frac{y^2}{yz^2} + \frac{z^2}{zx^2} \\
&= \frac{2y - 1}{xy} + \frac{2z - 1}{yz} + \frac{2x - 1}{zx} \\
&= \frac{2(xy + yz + zx) - (x + y + z)}{xyz}. \tag{5}
\end{aligned}$$

Nhân $$(1)$$, $$(2)$$, $$(3)$$ với nhau, vế theo vế, với lưu ý $$xyz \ne 0$$, ta được:

$$xyz = (2y - 1)(2z - 1)(2x - 1).$$

Do đó

$$7xyz = 4(xy + yz + zx) - 2(x + y + z) + 1. \tag{6}$$

Mặt khác, ta có:

$$\begin{aligned}
(1) &\Leftrightarrow x^2 - 1 = 2y^2 - y - 1 \\
&\Leftrightarrow (x - 1)(x + 1) = (y - 1)(2y + 1). \tag{7}
\end{aligned}$$

Một cách hoàn toàn tương tự, ta cũng có:

$$\begin{aligned}
(2) &\Leftrightarrow (y - 1)(y + 1) = (z - 1)(2z + 1), \tag{8} \\
(3) &\Leftrightarrow (z - 1)(z + 1) = (x - 1)(2x + 1). \tag{9}
\end{aligned}$$

Nhân $$(7)$$, $$(8)$$, $$(9)$$ với nhau, vế theo vế, với lưu ý $$x, y, z \ne 1$$, ta được:

$$(x + 1)(y + 1)(z + 1) = (2y + 1)(2z + 1)(2x + 1).$$

Do đó

$$7xyz = -3(xy + yz + zx) - (x + y + z). \tag{10}$$

Từ $$(6)$$ và $$(10)$$, suy ra

$$x + y + z = 7(xy + yz + zx) + 1. \tag{11}$$

Do đó

$$\begin{aligned}
x^2 + y^2 + z^2 &= (x + y + z)^2 - 2(xy + yz + zx) \\
&= (7(xy + yz + zx) + 1)^2 - 2(xy + yz + zx) \\
&= 49(xy + yz + zx)^2 + 12(xy + yz + zx) + 1. \tag{12}
\end{aligned}$$

Từ $$(4)$$, $$(11)$$ và $$(12)$$, suy ra

$$49(xy + yz + zx)^2 + 12(xy + yz + zx) + 1 = 7(xy + yz + zx) + 1;$$

do đó

$$(xy + yz + zx)\bigl(49(xy + yz + zx) + 5\bigr) = 0.$$

Vì thế, có thể xảy ra hai trường hợp sau:

– *Trường hợp 2.1:* $$xy + yz + zx = 0$$.

Khi đó, $$x + y + z = 1$$ (theo $$(11)$$); suy ra, $$xyz = -\frac{1}{7}$$ (theo $$(10)$$).

Do đó, theo $$(5)$$, $$P = 7 \in \mathbb{Z}$$.

– *Trường hợp 2.2:* $$xy + yz + zx = -\frac{5}{49}$$.

Khi đó, $$x + y + z = \frac{2}{7}$$ (theo $$(11)$$); suy ra, $$xyz = \frac{1}{343}$$ (theo $$(10)$$).

Do đó, theo $$(5)$$, $$P = -168 \in \mathbb{Z}$$.

- Từ kết quả xét các trường hợp nêu trên, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Bằng cách sử dụng các phần mềm tính toán khoa học, chẳng hạn như Maple, bạn đọc có thể kiểm tra được rằng các trường hợp 2.1 và 2.2 thực sự có thể xảy ra.
2. Rất tiếc, tất cả các lời giải, mà Tạp chí nhận được từ bạn đọc, đều không đúng, do người giải bài đã mắc một trong các lỗi sau:
   - Ngộ nhận rằng, các số thực $$x, y, z$$ thỏa mãn điều kiện đề bài khi và chỉ khi $$x = y = z = 1$$;
   - Ngộ nhận rằng, với $$a, b, c, x, y, z, t$$ là các số thực mà $$\frac{a}{x} = \frac{b}{y} = \frac{c}{z} = t$$, thì $$a = tx, b = ty, c = tz$$ sẽ dẫn tới $$a = b = c$$ hoặc các đánh giá sai về dấu của $$x, y, z$$.

*Lê Huy*

---

## P623. *(Mức B)*

Cho bảng ô vuông kích thước $$2023 \times 2023$$, mà ở mỗi ô vuông con của nó có ghi một số $$1$$. Cho phép thay đổi các số trong bảng, theo quy tắc: Mỗi lần, chọn ba ô vuông con tùy ý nằm trong cùng một hàng, hoặc một cột, rồi tăng số đang có ở mỗi ô, trong ba ô đó, lên $$1$$.

Hỏi, sau một số hữu hạn lần thực hiện liên tiếp phép thay đổi số nói trên đối với bảng đã cho, ta có thể nhận được bảng $$2023 \times 2023$$, mà số ở mỗi ô vuông con của nó đều là số chẵn hay không? Vì sao?

**Lời giải** *(của người đề xuất bài toán).*

Xét một hàng tùy ý của bảng đã cho. Lần lượt, từ trái qua phải, đánh số thứ tự các ô vuông con của hàng này, bởi $$1, 2, \ldots, 2023$$. Ta gọi ô vuông con có số thứ tự $$i$$ là ô $$i$$.

Thực hiện phép thay đổi số đối với các ô vuông con của hàng nêu trên, như sau:

– Với mỗi $$k = 1, 2, \ldots, 673$$, ở lần thực hiện thứ $$k$$, thay đổi số, theo quy tắc của đề bài, ở ba ô $$3k - 2, 3k - 1, 3k$$;

– Ở lần thực hiện thứ $$674$$, thay đổi số ở ba ô $$2019, 2020, 2021$$;

– Ở lần thực hiện thứ $$675$$, thay đổi số ở ba ô $$2019, 2022, 2023$$.

Khi đó, do ban đầu, ở mỗi ô của hàng đang xét có một số $$1$$, nên sau $$673$$ lần thực hiện đầu tiên, ở mỗi ô, từ ô $$1$$ đến ô $$2019$$, có một số $$2$$, và ở mỗi ô $$2020, 2021, 2022, 2023$$ có một số $$1$$. Do đó, sau lần thực hiện thứ $$674$$, ở ô $$2019$$ có một số $$3$$, ở mỗi ô $$2022, 2023$$ có một số $$1$$, và ở mỗi ô còn lại của hàng có một số $$2$$. Vì vậy, sau lần thực hiện thứ $$675$$, ở ô $$2019$$ có một số $$4$$, và ở mỗi ô còn lại có một số $$2$$.

Như vậy, với quy trình thực hiện nêu trên, sau $$675$$ lần thực hiện liên tiếp phép thay đổi số của đề bài, ta có thể làm cho tất cả các số ở tất cả các ô của một hàng tùy ý đều là số chẵn. Vì thế, nhờ việc thực hiện liên tiếp một số hữu hạn lần phép thay đổi số của đề bài đối với bảng đã cho, ta có thể nhận được bảng $$2023 \times 2023$$, mà số ở mỗi ô vuông con của nó đều là số chẵn.

**Bình luận và Nhận xét**

1. Từ lời giải trên dễ thấy, câu trả lời cho câu hỏi của bài đã ra không thay đổi, nếu thay bảng $$2023 \times 2023$$ bởi bảng $$(3n + 1) \times (3n + 1)$$, với $$n$$ là một số nguyên dương tùy ý lớn hơn $$1$$.
2. Từ điều vừa nêu trên, hiển nhiên xuất hiện câu hỏi: Nếu ở bài đã ra, thay bảng $$2023 \times 2023$$ bởi bảng $$4 \times 4$$, thì câu trả lời cho câu hỏi đặt ra ở bài toán là gì? Mời bạn đọc tìm câu trả lời cho câu hỏi vừa nêu.
3. Rất tiếc, cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được một lời giải nào, từ bạn đọc.

*Nguyễn Khắc Minh*

---

## P624. *(Mức B)*

Cho tam giác nhọn $$ABC$$, nội tiếp đường tròn $$(O)$$. Các đường cao xuất phát từ các đỉnh $$B, C$$ của tam giác, tương ứng, cắt $$(O)$$ tại các điểm thứ hai $$P, Q$$. Gọi $$M$$ là trung điểm của cạnh $$BC$$, và gọi $$K, L$$ tương ứng là hình chiếu vuông góc của $$M$$ trên $$AC, AB$$. Các đường thẳng $$QL, PK$$ cắt đường thẳng $$BC$$ tương ứng tại $$R, S$$. Chứng minh rằng, bốn điểm $$P, Q, R, S$$ cùng nằm trên một đường tròn.

**Lời giải** *(dựa theo đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Do tam giác $$ABC$$ nhọn, nên $$P$$ thuộc cung $$AC$$ không chứa $$B$$, và $$Q$$ thuộc cung $$AB$$ không chứa $$C$$, của $$(O)$$. Do đó, $$A, P, Q$$ nằm cùng phía đối với đường thẳng $$BC$$. $$\tag{1}$$

Gọi $$E$$ và $$F$$ tương ứng là chân đường cao kẻ từ $$B$$ và $$C$$ của tam giác $$ABC$$.

Vì cùng vuông góc với $$AC$$ nên $$MK \parallel BE$$, và vì cùng vuông góc với $$AB$$ nên $$ML \parallel CF$$. Mà $$M$$ là trung điểm của $$BC$$ (giả thiết), nên suy ra, $$K, L$$ tương ứng là trung điểm của $$CE, BF$$. $$\tag{2}$$

Từ $$(1)$$ và $$(2)$$ suy ra, các điểm $$R, S$$ nằm giữa $$B$$ và $$C$$. $$\tag{3}$$

Do $$(1)$$ nên từ việc xét đường tròn $$(O)$$, ta có:

$$\angle BQF = \angle BQC = \angle BAC = \angle BPC = \angle CPE.$$

Vì thế, tam giác vuông $$BFQ$$ đồng dạng với tam giác vuông $$CEP$$. Kết hợp với $$(2)$$, suy ra

$$\frac{FQ}{EP} = \frac{FB}{EC} = \frac{FL}{EK}.$$

Do đó, tam giác vuông $$LFQ$$ đồng dạng với tam giác vuông $$KEP$$. Suy ra

$$\angle CQR = \angle FQL = \angle EPK = \angle BPS. \tag{4}$$

Do $$BCPQ$$ là tứ giác nội tiếp nên với lưu ý tới $$(3)$$, ta có:

$$\angle RCQ = \angle BCQ = \angle BPQ. \tag{5}$$

Từ $$(4)$$ và $$(5)$$, với lưu ý tới $$(3)$$, suy ra

$$\angle BRQ = \angle CQR + \angle RCQ = \angle BPS + \angle BPQ = \angle SPQ.$$

Do đó, $$RSPQ$$ là tứ giác nội tiếp, hay bốn điểm $$P, Q, R, S$$ cùng nằm trên một đường tròn.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Hạ Vũ Anh*

---

## P625. *(Mức B)*

Cho các số thực dương $$a, b, c$$. Chứng minh rằng

$$\left(\frac{b}{a + c}\right)^2 + \left(\frac{c}{a + b}\right)^2 \ge \frac{b^2 - bc + c^2}{a^2 + bc}.$$

**Lời giải** *(của người chấm bài).*

Do $$a, b, c > 0$$ nên theo bất đẳng thức Cauchy – Schwarz, ta có:

$$(a + c)^2 = \left(a \cdot 1 + \sqrt{bc} \cdot \frac{\sqrt{c}}{\sqrt{b}}\right)^2 \le (a^2 + bc)\left(\frac{c}{b} + 1\right) = \frac{(a^2 + bc)(b + c)}{b}.$$

Suy ra

$$\frac{b^2}{(a + c)^2} \ge \frac{b^3}{(a^2 + bc)(b + c)}. \tag{1}$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được:

$$\frac{c^2}{(a + b)^2} \ge \frac{c^3}{(a^2 + bc)(b + c)}. \tag{2}$$

Cộng $$(1)$$ với $$(2)$$, vế theo vế, ta được:

$$\left(\frac{b}{a + c}\right)^2 + \left(\frac{c}{a + b}\right)^2 \ge \frac{b^3 + c^3}{(a^2 + bc)(b + c)} = \frac{b^2 - bc + c^2}{a^2 + bc}.$$

Bất đẳng thức của đề bài được chứng minh.

**Bình luận và Nhận xét**

1. Dễ thấy, dấu đẳng thức ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c$$.
2. Bằng phương pháp của lời giải trên, ta có thể chứng minh được kết quả sau:

   *“Với $$a, b, c$$ là các số thực dương, ta có:*

   $$i)\ \frac{1}{(a + b)^2} + \frac{1}{(a + c)^2} \ge \frac{1}{a^2 + bc};$$

   $$ii)\ \frac{1}{a + b} + \frac{1}{b + c} + \frac{1}{c + a} \ge \frac{a}{a^2 + bc} + \frac{b}{b^2 + ca} + \frac{c}{c^2 + ab}.”$$

3. Sử dụng bất đẳng thức $$i)$$ trên đây, ta có thể giải được bài toán bất đẳng thức trong Đề thi chọn đội tuyển Trung Quốc dự thi IMO năm 2004. Bài toán đó như sau:

   *“Cho các số thực dương $$x, y, z$$ thỏa mãn $$xyz = 1$$. Chứng minh rằng*

   $$\frac{1}{(1 + x)^2} + \frac{1}{(1 + y)^2} + \frac{1}{(1 + z)^2} + \frac{2}{(1 + x)(1 + y)(1 + z)} \ge 1.”$$

4. Số lời giải Tạp chí nhận được từ bạn đọc không nhiều. Trong số này, rất tiếc, chỉ có hai lời giải đúng; các lời giải còn lại bị sai do người giải bài đã mắc một trong các lỗi cơ bản dưới đây:
   – Áp dụng phép chuẩn hóa cho bất đẳng thức không thuần nhất;
   – Từ $$0 < x < y$$ suy ra $$\frac{1}{x} < \frac{1}{y}$$.

*Võ Quốc Bá Cẩn*

---

## P626. *(Mức B)*

Hỏi, có bao nhiêu tam giác vuông, mà mỗi tam giác có độ dài các cạnh là các số nguyên dương và một trong các cạnh góc vuông có độ dài là $$2021^{22}$$?

**Lời giải** *(của người chấm bài).*

Trong phần trình bày dưới đây, $$\lvert X \rvert$$ ký hiệu số phần tử của tập hữu hạn $$X$$.

Ký hiệu $$x$$ là độ dài cạnh huyền và $$y$$ là độ dài cạnh góc vuông còn lại của tam giác vuông thỏa mãn điều kiện đề bài. Khi đó, $$x, y$$ là các số nguyên dương, và

$$(2021^{22})^2 + y^2 = x^2. \tag{1}$$

Hiển nhiên, số tam giác thỏa mãn điều kiện đề bài chính bằng số cặp số nguyên dương $$(x, y)$$ thỏa mãn $$(1)$$. $$\tag{2}$$

Ta có

$$(1) \Leftrightarrow (x - y)(x + y) = 2021^{44}. \tag{3}$$

Do đó, số cặp số nguyên dương $$(x, y)$$ thỏa mãn $$(1)$$ bằng số cặp số nguyên dương $$(x, y)$$ thỏa mãn $$(3)$$. $$\tag{4}$$

Dưới đây, ta sẽ gọi cặp số nguyên dương thỏa mãn các điều kiện vừa nêu trên là *cặp số thuận*.

Dễ thấy $$x > y > 0$$. Vì thế nên $$0 < x - y < x + y$$. Do đó

$$(x - y)(x + y) > (x - y)^2;$$

kết hợp với $$(3)$$, suy ra $$x - y < 2021^{22}$$ và từ $$(3)$$ ta có $$x - y$$ là một ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$. Do đó, phép đặt tương ứng

$$\text{cặp số thuận } (x, y) \mapsto d = x - y$$

sẽ xác lập một ánh xạ gọi là $$f$$, từ tập $$T$$ tất cả các cặp số thuận đến tập $$S$$ gồm tất cả các ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$.

Với $$(x_1, y_1), (x_2, y_2)$$ tùy ý thuộc $$T$$, mà $$(x_1, y_1) \ne (x_2, y_2)$$; dễ thấy, ta có $$x_1 - y_1 \ne x_2 - y_2$$ (vì nếu ngược lại, $$x_1 - y_1 = x_2 - y_2$$, thì theo $$(3)$$, sẽ có $$x_1 + y_1 = x_2 + y_2$$; dẫn đến, $$x_1 = x_2$$ và $$y_1 = y_2$$, mâu thuẫn với giả thiết $$(x_1, y_1) \ne (x_2, y_2)$$). Do đó, $$f$$ là một đơn ánh từ $$T$$ đến $$S$$. $$\tag{5}$$

Với $$d$$ tùy ý thuộc $$S$$, xét cặp số $$(x, y)$$, xác định bởi:

$$x = \frac{1}{2}\left(d + \frac{2021^{44}}{d}\right), \quad y = \frac{1}{2}\left(\frac{2021^{44}}{d} - d\right).$$

Ta có

$$(x - y)(x + y) = d \cdot \frac{2021^{44}}{d} = 2021^{44}. \tag{6}$$

Vì $$d \in S$$ và $$2021^{44}$$ là một số lẻ nên $$x, y \in \mathbb{N}^*$$. Từ đây và $$(6)$$, suy ra $$(x, y) \in T$$.

Do $$x - y = d$$ nên $$d$$ là ảnh của $$(x, y)$$ qua $$f$$. Vì thế, $$f$$ là một toàn ánh từ $$T$$ đến $$S$$. $$\tag{7}$$

Từ $$(5)$$ và $$(7)$$ suy ra, $$f$$ là một song ánh từ $$T$$ đến $$S$$. Do đó, $$\lvert T \rvert = \lvert S \rvert$$.

Vì ứng với mỗi ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$ có đúng một ước dương lớn hơn $$2021^{22}$$ của $$2021^{44}$$, ứng với mỗi ước dương lớn hơn $$2021^{22}$$ của $$2021^{44}$$ có đúng một ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$, và $$2021^{22}$$ là một ước dương của $$2021^{44}$$, nên

$$\lvert S \rvert = \frac{N - 1}{2},$$

trong đó, $$N$$ là số ước dương của $$2021^{44}$$.

Vì $$2021^{44} = 43^{44} \cdot 47^{44}$$ là phân tích chuẩn của $$2021^{44}$$, nên

$$N = (44 + 1)(44 + 1) = 2025.$$

Do đó

$$\lvert S \rvert = \frac{2025 - 1}{2} = 1012.$$

Vì vậy, $$\lvert T \rvert = 1012$$. Từ đây và $$(4), (2)$$, ta có số tam giác cần tìm theo yêu cầu đề bài là $$1012$$.

**Bình luận và Nhận xét**

1. Lập luận “Từ $$x - y$$ là một ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$, và với mỗi ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$ xác định được ít nhất một cặp số thuận (theo “định nghĩa” trong lời giải trên), suy ra, số cặp số thuận bằng số ước dương nhỏ hơn $$2021^{22}$$ của $$2021^{44}$$” là một lập luận sai kiến thức cơ bản; vì lập luận đó tương đương với khẳng định “nếu tồn tại một toàn ánh từ tập $$X$$ đến tập $$Y$$ thì $$\lvert X \rvert = \lvert Y \rvert$$”.
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai (do người giải bài đếm “thừa”, vì quên rằng $$2021^{22}$$ là một ước dương của $$2021^{44}$$) và một lời giải không hoàn chỉnh (do người giải bài lập luận thiếu chặt chẽ, thiếu chính xác).

*Hà Thanh*

---

## P627. *(Mức A)*

Xét $$x, y$$ là hai số thực dương thoả mãn $$xy \ge 1$$. Tìm giá trị lớn nhất của biểu thức

$$P = \frac{1}{\sqrt{x^2 + 1}} + \frac{1}{\sqrt{y^2 + 1}} - \frac{3}{4(x + y)}.$$

**Lời giải** *(dựa theo lời giải của bạn Trần Minh Hoàng, lớp 10T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh).*

Đặt $$a = \frac{1}{\sqrt{x^2 + 1}}$$ và $$b = \frac{1}{\sqrt{y^2 + 1}}$$; ta có $$a, b > 0$$, và $$P$$ được viết lại dưới dạng:

$$P = a + b - \frac{3}{4(x + y)}. \tag{1}$$

Áp dụng bất đẳng thức Cauchy – Schwarz cho hai bộ số thực $$(x, 1)$$ và $$(1, y)$$, ta được:

$$(x + y)^2 \le (x^2 + 1)(y^2 + 1);$$

suy ra

$$\frac{1}{x + y} \ge \frac{1}{\sqrt{(x^2 + 1)(y^2 + 1)}} = ab \quad (\text{do } x, y > 0). \tag{2}$$

Từ $$(1)$$ và $$(2)$$, ta có

$$P \le a + b - \frac{3}{4}ab. \tag{3}$$

Vì $$xy \ge 1$$ nên

$$\begin{aligned}
a^2 + b^2 &= \frac{1}{x^2 + 1} + \frac{1}{y^2 + 1} = \frac{x^2 + y^2 + 2}{(x^2 + 1)(y^2 + 1)} \\
&= \frac{x^2 + y^2 + 2}{(x + y)^2 + (xy - 1)^2} \\
&\le \frac{(x + y)^2}{(x + y)^2 + (xy - 1)^2} \le 1.
\end{aligned}$$

Do đó, $$(a + b)^2 \le 2ab + 1$$; suy ra

$$ab \ge \frac{1}{2}(a + b)^2 - \frac{1}{2}. \tag{4}$$

Từ $$(3)$$ và $$(4)$$, ta được:

$$P \le a + b - \frac{3}{8}(a + b)^2 + \frac{3}{8} = \frac{25}{24} - \frac{3}{8}\left(a + b - \frac{4}{3}\right)^2 \le \frac{25}{24}.$$

Hơn nữa, với $$x = \frac{9 - 4\sqrt{2}}{7}$$ và $$y = \frac{9 + 4\sqrt{2}}{7}$$, ta có $$x, y > 0, xy = 1$$, và bằng tính toán trực tiếp, dễ dàng tính được $$P = \frac{25}{24}$$.

Vì vậy, giá trị lớn nhất của $$P$$ bằng $$\frac{25}{24}$$.

**Bình luận và Nhận xét**

1. Các giá trị $$x, y$$ ở phần cuối của Lời giải trên được tìm ra từ việc xét khả năng xảy ra dấu đẳng thức ở các bất đẳng thức trong lời giải.
2. Rất tiếc, trong số các lời giải Tạp chí nhận được từ bạn đọc, có một lời giải sai, do người giải bài đã nhầm lẫn trong các đánh giá.

*Lưu Thị Thanh Hà*

---

## P628. *(Mức A)*

Cho tam giác không cân $$ABC$$ ngoại tiếp đường tròn $$(I)$$. Gọi $$A_1, B_1, C_1$$ tương ứng là tiếp điểm của $$BC, CA, AB$$ với $$(I)$$; $$A_2, B_2, C_2$$ lần lượt là điểm đối xứng của $$A_1, B_1, C_1$$ tương ứng qua các đường thẳng $$B_1C_1, C_1A_1$$ và $$A_1B_1$$. Các đường thẳng $$AA_2, BC$$ cắt nhau tại $$A_3$$; $$BB_2$$ và $$CA$$ cắt nhau tại $$B_3$$; $$CC_2$$ và $$AB$$ cắt nhau tại $$C_3$$. Chứng minh rằng, $$A_3, B_3, C_3$$ thẳng hàng.

**Lời giải** *(của người chấm bài).*

![Hình minh họa bài toán P628](/public/pi/tap6-so11/figures/fig30-p628.svg)

Gọi $$H$$ là trực tâm của tam giác $$A_1B_1C_1$$.

Vì tam giác $$ABC$$ không cân nên nó không là tam giác đều. Suy ra, $$A_1B_1C_1$$ là tam giác không đều; do đó, $$H \not\equiv I$$.

Do $$A_1H \perp B_1C_1$$ và $$A_1A_2 \perp B_1C_1$$, nên $$H$$ nằm trên đường thẳng $$A_1A_2$$.

Gọi $$L, A_4$$ tương ứng là giao điểm của đường thẳng $$AI$$ và $$B_1C_1, BC$$.

Do tam giác $$ABC$$ không cân tại $$A$$, nên $$I$$ không nằm trên đường thẳng $$AA_1$$; do đó, $$A_4 \not\equiv A_1$$. $$\tag{1}$$

Theo tính chất của hai tiếp tuyến cắt nhau của một đường tròn, $$AI \perp B_1C_1$$; suy ra:

– $$L$$ là trung điểm của $$B_1C_1$$, $$\tag{2}$$

– $$A_1A_2 \parallel A_4A$$ (do cùng vuông góc với $$B_1C_1$$ và $$(1)$$). $$\tag{3}$$

Từ $$(2)$$, do $$H, I$$ tương ứng là trực tâm, tâm đường tròn ngoại tiếp tam giác $$A_1B_1C_1$$, suy ra

$$A_1H = 2IL. \tag{4}$$

Do $$IC_1 \perp AB, IA \perp B_1C_1$$, và $$\angle IAC_1, \angle IC_1L$$ là các góc nhọn, nên $$\angle IAC_1 = \angle IC_1L$$. Do đó, tam giác vuông (tại $$C_1$$) $$AC_1I$$ đồng dạng với tam giác vuông (tại $$L$$) $$C_1LI$$. Suy ra

$$\frac{AI}{C_1I} = \frac{C_1I}{LI}. \tag{5}$$

Gọi $$M$$ là điểm đối xứng với $$A_1$$ qua $$I$$. Từ $$(5)$$ và $$(4)$$, ta có:

$$\frac{AI}{C_1I} = \frac{A_1M}{A_1H}. \tag{6}$$

Gọi $$K$$ là giao điểm của $$A_1A_2$$ và $$B_1C_1$$; gọi $$N$$ là giao điểm thứ hai (khác $$A_1$$) của $$A_1A_2$$ và đường tròn $$(I)$$.

Do $$A_1, A_2$$ đối xứng với nhau qua $$B_1C_1$$ nên $$K$$ là trung điểm $$A_1A_2$$; mặt khác, do $$H$$ là trực tâm tam giác $$A_1B_1C_1$$, và $$HN \perp B_1C_1$$ (vì $$A_1M$$ là đường kính của $$(I)$$ nên $$\angle A_1NM = 90^\circ$$), nên $$K$$ là trung điểm $$HN$$. Suy ra, $$A_1H = A_2N$$; do đó, $$A_1N = A_2H$$. $$\tag{7}$$

Từ $$(3)$$ suy ra $$\angle MA_1N = \angle A_4IA_1$$; do đó, tam giác vuông (tại $$A_1$$) $$IA_1A_4$$ đồng dạng với tam giác vuông (tại $$N$$) $$A_1NM$$. Suy ra

$$\frac{IA_1}{A_1N} = \frac{IA_4}{A_1M}. \tag{8}$$

Nhân $$(6)$$ với $$(8)$$, vế theo vế, ta được

$$\frac{AI}{A_1N} = \frac{IA_4}{A_1H};$$

suy ra, $$\frac{AI}{IA_4} = \frac{A_1N}{A_1H}$$. Kết hợp với $$(7)$$, ta được:

$$\frac{AI}{IA_4} = \frac{A_2H}{HA_1}.$$

Từ đây và $$(3)$$, theo định lý Thales, suy ra, ba điểm $$A_3, H, I$$ thẳng hàng; nói một cách khác, $$A_3$$ nằm trên đường thẳng $$HI$$.

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được, các điểm $$B_3, C_3$$ nằm trên đường thẳng $$HI$$. Vì thế, ba điểm $$A_3, B_3, C_3$$ thẳng hàng.

**Bình luận và Nhận xét**

1. Với giả thiết tam giác $$ABC$$ cân, chẳng hạn tại $$A$$, *nhưng không đều*, ta có $$A_3 \equiv A_4$$ và bốn điểm đôi một phân biệt $$A, H, I, A_1$$ thẳng hàng. Do vậy, trong trường hợp này, $$A_3$$ vẫn nằm trên đường thẳng $$HI$$. Vì thế, từ lời giải trên dễ thấy, khẳng định của bài ra vẫn đúng, khi thay giả thiết “không cân” bởi giả thiết (“nhẹ nhàng” hơn) *“không đều”*.
2. Bài đã ra (với việc thay giả thiết “không cân” bởi giả thiết “không đều”) là một kết quả hay, thú vị về đường thẳng Euler của một tam giác. Kết quả này đã được Lev Emelyanov công bố trong bài báo “On the Intercepts of the OI – Line”, đăng trên Forum Geometricorum, Vol. 4, năm 2004 (trang 81 – 84). Forum Geometricorum là một Tạp chí về Hình học Euclid cổ điển và các lĩnh vực liên quan, được ấn hành bởi Đại học Atlantic Florida. Bạn đọc có thể đọc Tạp chí này online, tại trang web `http://forumgeom.fau.edu`.
3. Tất cả lời giải Tạp chí nhận được, từ bạn đọc, đều là lời giải đúng.

*Hạ Vũ Anh*

---

## P629. *(Mức A)*

Cho $$n$$ là một số nguyên dương có tính chất: không tồn tại các số nguyên dương $$a, b, c$$ sao cho

$$\frac{4}{n} = \frac{1}{a} + \frac{1}{b} + \frac{1}{c}.$$

Chứng minh rằng, tồn tại các số nguyên không âm $$u, v$$ sao cho $$n = u^2 + v^2$$.

**Lời giải** *(phỏng theo lời giải của bạn Hồ Trần Khánh Linh, lớp 12 Toán 2, trường THPT chuyên ĐHSP, ĐHSP Hà Nội).*

Trong Lời giải này, ta quy ước gọi một số nguyên dương là *số tốt*, nếu nó biểu diễn được dưới dạng tổng bình phương của hai số nguyên không âm.

Trước hết, dễ thấy $$n = 1$$ là một số nguyên dương có tính chất đã nêu trong đề bài, vì $$\frac{4}{1} = 4$$ và với mọi $$a, b, c$$ nguyên dương, $$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \le 3$$.

Do $$1 = 0^2 + 1^2$$, nên $$n = 1$$ là một số tốt. $$\tag{1}$$

Xét $$n > 1$$. Ta có hai Nhận xét sau:

– *Nhận xét 1:* $$n$$ không thể là số chẵn, vì nếu ngược lại, $$n$$ là số chẵn, thì chọn $$a = \frac{n}{2}, b = c = n$$, ta sẽ có $$a, b, c \in \mathbb{N}^*$$ và

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} = \frac{2}{n} + \frac{1}{n} + \frac{1}{n} = \frac{4}{n}.$$

– *Nhận xét 2:* $$n$$ không thể có ước nguyên tố dạng $$4k + 3, k \in \mathbb{N}$$, vì nếu ngược lại, $$n$$ có ước nguyên tố $$p$$ có dạng đó, thì chọn $$a = \frac{n(p + 1)}{4p}, b = c = \frac{n(p + 1)}{2}$$, ta sẽ có $$a, b, c \in \mathbb{N}^*$$ và

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} = \frac{4p}{n(p + 1)} + \frac{2}{n(p + 1)} + \frac{2}{n(p + 1)} = \frac{4(p + 1)}{n(p + 1)} = \frac{4}{n}.$$

Từ hai Nhận xét trên suy ra, $$n$$ chỉ có ước nguyên tố dạng $$4k + 1, k \in \mathbb{N}^*$$. $$\tag{2}$$

Theo định lý Fermat về tổng hai số chính phương, mọi số nguyên tố có dạng $$4k + 1, k \in \mathbb{N}^*$$ đều là số tốt. $$\tag{3}$$

Do

$$(x^2 + y^2)(z^2 + t^2) = (xz + yt)^2 + (xt - yz)^2,$$

nên tích của hai số tốt là một số tốt. $$\tag{4}$$

Từ $$(2)$$, $$(3)$$ và $$(4)$$ suy ra, mọi số $$n > 1$$ đều là số tốt. $$\tag{5}$$

Từ $$(1)$$ và $$(5)$$ hiển nhiên có: mọi số $$n$$ được cho ở đề bài đều là số tốt; nghĩa là, tồn tại các số nguyên không âm $$u, v$$ sao cho $$n = u^2 + v^2$$.

**Bình luận và Nhận xét**

1. Lời giải trên cho thấy, bài đã ra là một khai thác nhẹ nhàng, thú vị từ định lý Fermat về tổng của hai số chính phương.
2. Để tiện cho việc theo dõi của bạn đọc, xin nhắc lại định lý vừa nêu trên.

   **Định lý Fermat về tổng của hai số chính phương.** *Số nguyên tố lẻ $$p$$ biểu diễn được dưới dạng tổng của hai số chính phương khi và chỉ khi $$p \equiv 1 \pmod{4}$$.*

   Vì một số chính phương chỉ có số dư là $$0$$ hoặc $$1$$ trong phép chia cho $$4$$, nên điều kiện cần (chỉ khi) nêu trong định lý trên là hiển nhiên.

   Đối với điều kiện đủ (khi), có nhiều cách để chứng minh; một trong các cách đó, là chứng minh theo lược đồ sau (được Euler đưa ra vào năm 1749):
   – Quy ước gọi một số nguyên dương là *số tốt*, nếu nó biểu diễn được dưới dạng tổng của hai số chính phương.
   – Bằng phương pháp phản chứng, chứng minh bổ đề sau:
     *Bổ đề.* Nếu $$a, b$$ là hai số nguyên dương, nguyên tố cùng nhau, thì mọi ước dương lớn hơn $$1$$ của $$a^2 + b^2$$ đều là số tốt.
   – Xét số nguyên tố $$p$$ tùy ý có dạng $$p = 4k + 1, k \in \mathbb{N}^*$$. Theo định lý nhỏ Fermat, với mọi $$m \in \{1, 2, \ldots, 4k\}$$, $$m^{4k} \equiv 1 \pmod{p}$$. Do đó, với mỗi $$m \in \{2, \ldots, 4k\}$$, ta có:

   $$m^{4k} - (m - 1)^{4k} = \left(m^{2k} - (m - 1)^{2k}\right)\left(m^{2k} + (m - 1)^{2k}\right) \equiv 0 \pmod{p}.$$

   Từ đó, do $$p$$ là số nguyên tố, suy ra

   $$p \mid \left(m^{2k} - (m - 1)^{2k}\right), \quad \text{hoặc} \quad p \mid \left(m^{2k} + (m - 1)^{2k}\right).$$

   Dễ thấy, không thể xảy ra trường hợp $$p \mid \left(m^{2k} - (m - 1)^{2k}\right)$$ với mọi $$m \in \{2, \ldots, 4k\}$$, vì nếu như thế thì phương trình

   $$x^{2k} - 1 \equiv 0 \pmod{p}$$

   sẽ có $$4k$$ nghiệm (là $$1, 2, \ldots, 4k$$), trái với định lý Lagrange.

   Vì vậy, tồn tại $$m \in \{2, \ldots, 4k\}$$, sao cho $$p \mid \left(m^{2k} + (m - 1)^{2k}\right)$$. Từ đó, do $$(m, m - 1) = 1$$ nên theo Bổ đề trên, $$p$$ là một số tốt; nghĩa là, $$p$$ biểu diễn được dưới dạng tổng của hai số chính phương.

   *(Về định lý Lagrange, bạn đọc có thể tham khảo trong Tạp chí Pi, số 10 năm 2022, trang 39.)*

3. Một số kết quả thú vị, có liên quan gần với định lý Fermat:

   Với $$p$$ là một số nguyên tố, ta có:
   - $$p = x^2 + 2y^2 \Leftrightarrow p = 2$$ hoặc $$p \equiv 1, 3 \pmod{8}$$;
   - $$p = x^2 + 3y^2 \Leftrightarrow p = 3$$ hoặc $$p \equiv 1 \pmod{3}$$;
   - $$p = x^2 + 5y^2 \Leftrightarrow p = 5$$ hoặc $$p \equiv 1, 9 \pmod{20}$$;
   - $$p = 2x^2 + 2xy + 3y^2 \Leftrightarrow p \equiv 3, 7 \pmod{20}$$.
   *(Trong các kết quả trên, $$x, y$$ là các số tự nhiên.)*

   Các kết quả 1, 2 (theo thứ tự liệt kê) do Fermat tìm ra; các kết quả 3, 4 do Euler dự đoán, và sau đó, được Lagrange chứng minh.
4. Nếu bỏ qua các lỗi “chính tả” thì trong số các lời giải Tạp chí đã nhận được từ bạn đọc, chỉ có lời giải của bạn Hồ Trần Khánh Linh được coi là hoàn chỉnh. Tất cả các lời giải còn lại hoặc không hoàn chỉnh (do người giải bài thiếu xét trường hợp $$n = 1$$) hoặc sai (do người giải bài ngộ nhận rằng một số nguyên tố chỉ hoặc có dạng $$4k + 1$$, hoặc có dạng $$4k + 3, k \in \mathbb{N}$$).

*Lưu Thị Thanh Hà*

---

## P630. *(Mức A)*

Bạn Pi ghi lên bảng một số $$1$$; sau đó, thực hiện việc xoá và ghi thêm số theo quy tắc: Mỗi lần, xoá một số $$N$$ tuỳ ý đang có trên bảng, rồi ghi thêm lên bảng số $$N + 1$$ hoặc số $$3N$$.

Pi thực hiện việc xoá và ghi thêm số, để trên bảng có một số chia hết cho $$47$$, và Pi dừng việc xoá-ghi thêm số ngay sau khi ghi được một số như vậy.

Mỗi lần xoá số $$N$$ và ghi số $$3N$$, Pi được nhận một viên kẹo xốp, còn nếu ghi số $$N + 1$$ thì được nhận một viên kẹo dẻo. Vì không thích kẹo dẻo, nên trong quá trình xoá-ghi thêm số, Pi luôn cố gắng để được nhận kẹo xốp. Hỏi, Pi phải nhận ít nhất bao nhiêu viên kẹo dẻo?

**Lời giải** *(dựa theo lời giải của bạn Trần Minh Hoàng, lớp 10T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh).*

Gọi mỗi lần xóa số $$N$$ và ghi số $$3N$$ là một “bước nhân”, mỗi lần xóa số $$N$$ và ghi số $$N + 1$$ là một “bước cộng”.

Mỗi quá trình thực hiện việc xóa và ghi thêm số, kể từ lúc bắt đầu thực hiện đến khi dừng lại, được gọi tắt là một *quá trình*.

Do ban đầu, ở trên bảng chỉ có một số, nên từ quy tắc xóa và ghi số suy ra, tại mọi thời điểm, ở trên bảng chỉ có đúng một số. $$\tag{1}$$

Tiếp theo, nhận thấy, $$47 \mid 3N$$ khi và chỉ khi $$47 \mid N$$ (do $$(3, 47) = 1$$). Do đó, bước cuối cùng của mọi quá trình đều phải là một bước cộng. $$\tag{2}$$

Vì vậy, gọi $$k$$ là số bước cộng của một quá trình tùy ý, ta có $$k \ge 1$$. $$\tag{3}$$

Giả sử tồn tại một quá trình có $$k = 1$$, và giả sử quá trình này gồm $$m + 1$$ bước $$(m \in \mathbb{N})$$. Khi đó, theo $$(1)$$ và $$(2)$$, số được ghi lên bảng ở bước cuối cùng của quá trình là $$3^m + 1$$. Vì thế

$$47 \mid 3^m + 1; \tag{4}$$

suy ra, $$47 \mid 3^{2m} - 1$$. Do đó, ký hiệu $$h$$ là cấp của $$3$$ modulo $$47$$, ta có $$h \mid 2m$$. $$\tag{5}$$

Do

$$3^{23} = (3^5)^4 \cdot 3^3 = 8^4 \cdot 27 = 17^2 \cdot 27 = 7 \cdot 27 \equiv 1 \pmod{47},$$

nên $$h \mid 23$$. Mà $$23$$ là số nguyên tố, và $$3^1 \not\equiv 1 \pmod{47}$$, nên $$h = 23$$. Vì thế, theo $$(5)$$, $$23 \mid 2m$$; do đó, $$23 \mid m$$ (vì $$(2, 23) = 1$$). Suy ra $$47 \mid 3^m - 1$$, kết hợp với $$(4)$$, ta được

$$2 = (3^m + 1) - (3^m - 1) \equiv 0 \pmod{47},$$

là điều vô lý!

Vậy, không tồn tại quá trình nào có $$k = 1$$. Do đó, từ $$(3)$$ suy ra, $$k \ge 2$$. $$\tag{6}$$

Xét việc thực hiện phép xóa và ghi thêm số, như sau:
– Bảy lần đầu tiên: thực hiện bước nhân;
– Lần thứ 8: thực hiện bước cộng;
– Hai lần tiếp theo: thực hiện bước nhân;
– Lần thứ 11: thực hiện bước cộng.

Do $$1 \not\equiv 0 \pmod{47}$$ và $$(3, 47) = 1$$, nên tất cả các số được ghi lên bảng ở bảy lần đầu tiên đều không chia hết cho $$47$$.

Số được ghi ở lần thứ 8 là $$3^7 + 1 \not\equiv 0 \pmod{47}$$, nên các số được ghi ở hai lần tiếp theo cũng không chia hết cho $$47$$.

Số được ghi ở lần thứ 11 là $$(3^7 + 1) \cdot 3^2 + 1 = 26 \cdot 9 + 1 = 235 \equiv 0 \pmod{47}$$.

Vì vậy, việc thực hiện phép xóa và ghi thêm số như trên cho ta một quá trình, với số bước cộng bằng $$2$$. Điều này và $$(6)$$ cho thấy, giá trị nhỏ nhất của $$k$$ bằng $$2$$. Nói một cách khác, Pi phải nhận ít nhất $$2$$ viên kẹo dẻo.

**Bình luận và Nhận xét**

Tất cả lời giải Tạp chí đã nhận được, từ bạn đọc, đều là lời giải đúng.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*(Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.)*

- **Trường THCS Long Bình Điền, tỉnh Tiền Giang:** Võ Trần Tiến (lớp 8⁵; P621).
- **Trường THPT số 2 Phù Cát, tỉnh Bình Định:** Nguyễn Hạ Vy (lớp 10A1; P624).
- **Trường THPT Gia Định, Tp. Hồ Chí Minh:** Lê Nam Khánh (lớp 11CT; P624, P628), Nguyễn Hà Ngọc Uyên (lớp 12CT; P624).
- **Trường THPT chuyên Hưng Yên, tỉnh Hưng Yên:** Trần Hải Dương (lớp 11 Toán 1; P621, P625).
- **Trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên:** Nguyễn Thị Bảo Tiên (lớp 11 Toán 1; P624).
- **Trường THPT chuyên Khoa học tự nhiên, ĐH Khoa học tự nhiên – ĐHQG Hà Nội:** Vương Khánh Toàn (lớp 10A1 Toán; P627).
- **Trường THPT chuyên Sư phạm, ĐH Sư phạm Hà Nội:** Hồ Trần Khánh Linh (lớp 12 Toán 2; P627, P628, P629, P630).
