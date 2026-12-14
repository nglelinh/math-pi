---
layout: pi_article
issue_slug: "tap5-so09"
volume: 5
issue: "9"
year: 2021
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P501–P510)"
pages: "30-39"
lang: vi
permalink: /pi/tap5-so09/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P501

**(Mức B)** Bạn Uyên đánh dấu $$100$$ điểm cùng nằm trên một đường tròn. Tại mỗi điểm, bạn Uyên ghi một số $$2$$, hoặc một số $$3$$. Biết rằng, số $$2$$ được ghi tại $$45$$ điểm, số $$3$$ được ghi tại $$55$$ điểm, và các số được ghi tại ba điểm liên tiếp bất kỳ không đồng thời bằng nhau. Hãy tính tổng của tất cả các tích ba số được ghi tại ba điểm liên tiếp.

### Lời giải *(dựa theo đa số lời giải Tòa soạn nhận được từ bạn đọc)*

Dưới đây, tích của ba số, ghi tại ba điểm liên tiếp, được gọi tắt là *“tích”*.

Do $$100$$ điểm nằm trên một đường tròn nên sẽ có $$100$$ bộ ba điểm liên tiếp, và mỗi điểm thuộc đúng ba bộ trong số các bộ đó. Vì thế, có $$100$$ tích và mỗi số được ghi đều thuộc đúng ba tích. Từ đây, do có tất cả $$45$$ số $$2$$ được ghi và ba số được ghi tại ba điểm liên tiếp bất kỳ không đồng thời bằng nhau, suy ra:

– Có tất cả $$45 \times 3 = 135$$ số $$2$$ có mặt trong $$100$$ tích đó;

– Mỗi tích (trong $$100$$ tích) hoặc là $$2 \times 3^2$$ (gọi là tích *loại 1*), hoặc là $$2^2 \times 3$$ (gọi là tích *loại 2*).

Từ đó, gọi $$x$$ là số tích loại 1, với lưu ý trong mỗi tích loại 1 có đúng một số $$2$$ và trong mỗi tích loại 2 có đúng hai số $$2$$, ta có:

$$1 \cdot x + 2 \cdot (100 - x) = 135.$$

Suy ra, $$x = 200 - 135 = 65$$. Do đó, tổng của tất cả $$100$$ tích là:

$$(2 \cdot 3^2) \cdot 65 + (2^2 \cdot 3) \cdot (100 - 65) = 1590.$$

### Bình luận và Nhận xét

Tất cả các lời giải cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

**Hà Thanh**

---

## P502

**(Mức B)** Chứng minh rằng, với mọi số tự nhiên $$n$$, số chữ số trong biểu diễn thập phân của số $$2022^n$$ và của số $$2022^n + 2^n$$ bằng nhau.

### Lời giải *(phỏng theo cách giải của bạn Trần Văn Quân, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên)*

Ta sẽ chứng minh khẳng định của bài ra bằng phương pháp phản chứng.

Giả sử ngược lại, tồn tại số tự nhiên $$n$$, sao cho số chữ số trong biểu diễn thập phân của số $$2022^n$$ và của số $$2022^n + 2^n$$ khác nhau.

Khi đó, do $$2022^n + 2^n > 2022^n$$ nên số chữ số trong biểu diễn thập phân của $$2022^n + 2^n$$ lớn hơn số chữ số trong biểu diễn thập phân của $$2022^n$$. $$(1)$$

Do $$2022^0$$ và $$2022^0 + 2^0$$ có số chữ số trong biểu diễn thập phân bằng nhau (cùng bằng $$1$$), nên $$n > 0$$.

Tiếp theo, do

$$2022^n + 2^n = 2^n \cdot (1011^n + 1),$$

mà $$(2^n, 5) = 1$$ và $$(1011^n + 1)$$ không chia hết cho $$5$$, nên $$2022^n + 2^n$$ không chia hết cho $$5$$. Suy ra, số đó không chia hết cho $$10$$. Vì thế, $$2022^n + 2^n$$ không là một lũy thừa của $$10$$. $$(2)$$

Gọi $$k$$ là số chữ số trong biểu diễn thập phân của $$2022^n + 2^n$$, ta có $$k \in \mathbb{N}^*$$, $$k > 1$$ (do $$n > 0$$).

Từ $$(1)$$ và $$(2)$$, với lưu ý $$10^{k-1}$$ là số nhỏ nhất có $$k$$ chữ số, suy ra

$$2022^n < 10^{k-1} < 2022^n + 2^n. \qquad (3)$$

Do đó

$$1011^n < \frac{10^{k-1}}{2^n} < 1011^n + 1. \qquad (4)$$

Mặt khác, do

$$10^{k-1} > 2022^n > 10^n$$

nên $$k - 1 > n$$. Suy ra

$$\frac{10^{k-1}}{2^n} = 2^{k-1-n} \cdot 5^{k-1}$$

là một số nguyên dương, *mâu thuẫn* với $$(4)$$ (do $$1011^n$$ và $$(1011^n + 1)$$ là hai số nguyên dương liên tiếp).

Mâu thuẫn nhận được chứng tỏ giả sử phản chứng là sai. Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tòa soạn đã nhận được bốn lời giải cho bài đã ra, từ bạn đọc. Rất tiếc, trong bốn lời giải đó, có hai lời giải sai, gồm:

– Một lời giải do người giải bài đã ngộ nhận rằng, *“với $$a, b$$ là hai số nguyên dương, nếu $$0 < \frac{a}{b} < 10$$ thì số chữ số trong biểu diễn thập phân của $$a$$ và của $$b$$ bằng nhau”*. *(Bạn đọc dễ dàng tìm được các phản ví dụ cho khẳng định sai nêu trên!)*

– Một lời giải do người giải bài chưa hiểu khái niệm giới hạn.

**Lưu Thị Thanh Hà**

---

## P503

**(Mức B)** Tồn tại hay không các số nguyên dương $$a, b, c$$ thỏa mãn: các số $$a^2 + 2b$$, $$b^2 + 3c$$ và $$c^2 + 4a$$ đều là số chính phương?

### Lời giải *(dựa theo lời giải của bạn Trần Văn Quân, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên)*

Giả sử tồn tại các số nguyên dương $$a, b, c$$ thỏa mãn yêu cầu đề bài.

Khi đó, do $$a^2 + 2b$$, $$c^2 + 4a$$ là các số chính phương, và $$a^2 + 2b > a^2$$, $$c^2 + 4a > c^2$$, nên tồn tại các số nguyên dương $$m, n$$ sao cho

$$\begin{aligned}
a^2 + 2b &= (a + m)^2, \qquad (1) \\
c^2 + 4a &= (c + n)^2. \qquad (2)
\end{aligned}$$

Ta có:

$$\begin{aligned}
(1) &\Leftrightarrow 2b = 2am + m^2; \qquad (3) \\
(2) &\Leftrightarrow 4a = 2cn + n^2. \qquad (4)
\end{aligned}$$

Do đó, $$m^2, n^2$$ là các số chẵn; suy ra, $$m, n$$ là các số chẵn. Vì thế, $$m \ge 2$$ và $$n \ge 2$$. Do đó, từ $$(3)$$ và $$(4)$$, ta có:

$$2b \ge 4a + 4, \quad 4a \ge 4c + 4;$$

suy ra

$$b \ge 2a + 2 \ge 2(c + 1) + 2 = 2(c + 2). \qquad (5)$$

Do $$b^2 + 3c$$ là số chính phương và $$b^2 + 3c > b^2$$ nên

$$b^2 + 3c \ge (b + 1)^2 = b^2 + 2b + 1;$$

suy ra, $$c \ge \frac{2b}{3} + \frac{1}{3}$$. Kết hợp với $$(5)$$, ta được:

$$b \ge 2\left(\frac{2b}{3} + \frac{1}{3} + 2\right) = \frac{4b}{3} + \frac{14}{3};$$

suy ra, $$b \le -14$$, là điều vô lý. Điều vô lý này cho thấy, giả sử ở trên là sai. Vì vậy, *không tồn tại* các số nguyên dương $$a, b, c$$ thỏa mãn yêu cầu đề bài.

### Bình luận và Nhận xét

Tòa soạn đã nhận được ba lời giải cho bài đã ra, từ bạn đọc, và cả ba lời giải này đều là lời giải đúng.

**Lưu Thị Thanh Hà**

---

## P504

**(Mức B)** Cho hình bình hành $$ABCD$$. Giả sử có điểm $$M$$ thuộc cạnh $$BC$$ và điểm $$N$$ thuộc cạnh $$CD$$, sao cho $$M, N$$ không trùng với các đỉnh của hình bình hành, và $$BM \cdot BC = DN \cdot DC$$. Gọi $$K$$ là giao điểm của $$MD$$ và $$NB$$. Chứng minh rằng, $$\angle DAK = \angle CAB$$.

### Lời giải *(dựa theo lời giải của bạn Nguyễn Tấn Phúc, lớp 8/1, trường THCS Nguyễn Trãi, thành phố Vĩnh Long, tỉnh Vĩnh Long)*

![Hình minh họa P504](/public/pi/tap5-so09/figures/fig13-p504.svg)

Gọi $$L$$ là giao điểm của $$AK$$ và $$CD$$, $$P$$ là giao điểm của $$DM$$ và $$AB$$.

Do $$ABCD$$ là hình bình hành nên

$$\begin{aligned}
BA &= DC, \qquad (1) \\
DL \parallel AP &\text{ và } BM \parallel AD. \qquad (2)
\end{aligned}$$

Từ $$(1)$$ và giả thiết $$BM \cdot BC = DN \cdot DC$$ suy ra

$$\frac{BC}{BA} = \frac{BC}{DC} = \frac{DN}{BM}. \qquad (3)$$

Từ $$(2)$$, theo định lý Thales, ta có:

$$\frac{DN}{DL} = \frac{PB}{PA} = \frac{BM}{AD};$$

suy ra, $$\frac{DN}{BM} = \frac{DL}{DA}$$. Kết hợp với $$(3)$$, ta được:

$$\frac{DL}{DA} = \frac{BC}{BA};$$

mà $$\angle LDA = \angle CBA$$ (do tứ giác $$ABCD$$ là hình bình hành), nên suy ra, $$\triangle LDA \sim \triangle CBA$$. Vì thế

$$\angle DAK = \angle LDA = \angle CAB.$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tất cả các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

**Hạ Vũ Anh**

---

## P505

**(Mức B)** Giải phương trình:

$$\sqrt{x + \sqrt{x^2 - 1}} = \frac{9\sqrt{2}}{4}(x - 1)\sqrt{x - 1}.$$

### Lời giải *(dựa theo cách giải của các bạn Phan Đình Minh, lớp 10CT, trường THPT Gia Định, Tp. Hồ Chí Minh, và Nguyễn Huy Hoàng, lớp 12T, trường THPT chuyên Lê Quý Đôn, Bình Định)*

Điều kiện xác định của phương trình:

$$x \ge 1. \qquad (1)$$

Với điều kiện đó, ký hiệu $$(2)$$ là phương trình đã cho, ta có:

$$\begin{aligned}
(2) &\Leftrightarrow \sqrt{2x + 2\sqrt{x^2 - 1}} = \frac{9}{2}(x - 1)\sqrt{x - 1} \\
&\Leftrightarrow \sqrt{\left(\sqrt{x + 1} + \sqrt{x - 1}\right)^2} = \frac{9}{2}(x - 1)\sqrt{x - 1} \\
&\Leftrightarrow 2\left(\sqrt{x + 1} + \sqrt{x - 1}\right) = 9(x - 1)\sqrt{x - 1} \\
&\Leftrightarrow 2\left(\sqrt{x + 1} - 2\sqrt{x - 1}\right) = 3(3x - 5)\sqrt{x - 1}. \qquad (3)
\end{aligned}$$

Vì $$\sqrt{x + 1} + 2\sqrt{x - 1} \neq 0$$ với mọi $$x \ge 1$$, nên

$$\begin{aligned}
(3) &\Leftrightarrow \frac{2(5 - 3x)}{\sqrt{x + 1} + 2\sqrt{x - 1}} = 3(3x - 5)\sqrt{x - 1} \\
&\Leftrightarrow (3x - 5)\left(\frac{2}{\sqrt{x + 1} + 2\sqrt{x - 1}} + 3\sqrt{x - 1}\right) = 0. \qquad (4)
\end{aligned}$$

Vì $$\frac{2}{\sqrt{x + 1} + 2\sqrt{x - 1}} + 3\sqrt{x - 1} \neq 0$$ với mọi $$x \ge 1$$, nên

$$(4) \Leftrightarrow 3x - 5 = 0 \Leftrightarrow x = \frac{5}{3}.$$

Giá trị $$x$$ vừa tìm được thỏa mãn $$(1)$$.

Vậy, phương trình đã cho có duy nhất nghiệm $$x = \frac{5}{3}$$.

### Bình luận và Nhận xét

Tòa soạn đã nhận được nhiều lời giải cho bài đã ra, từ bạn đọc. Tất cả các lời giải đó đều là lời giải đúng.

**Lê Huy**

---

## P506

**(Mức B)** Xét số nguyên $$n \ge 9$$ và bảng ô vuông kích thước $$3 \times 3$$. Điền vào mỗi ô vuông con của bảng một số nguyên dương, trong phạm vi từ $$1$$ đến $$n$$, sao cho ô chính giữa của bảng được điền số $$n$$, và không có hai ô nào được điền số giống nhau (xem bảng ở hình dưới đây).

$$\begin{array}{|c|c|c|}
\hline
a_1 & b_1 & c_1 \\
\hline
a_2 & n & c_2 \\
\hline
a_3 & b_3 & c_3 \\
\hline
\end{array}$$

Xét sáu phương trình bậc hai sau đây:

$$\begin{aligned}
a_1 x^2 + b_1 x + c_1 &= 0; \\
a_2 x^2 + n x + c_2 &= 0; \\
a_3 x^2 + b_3 x + c_3 &= 0; \\
a_1 x^2 + a_2 x + a_3 &= 0; \\
b_1 x^2 + n x + b_3 &= 0; \\
c_1 x^2 + c_2 x + c_3 &= 0.
\end{aligned}$$

Tìm số $$n$$ bé nhất, sao cho tồn tại một cách điền số, đảm bảo cả sáu phương trình nêu trên đều có nghiệm thực.

### Lời giải *(dựa theo cách giải của bạn Trần Nguyễn Nam Hưng, lớp 12 Toán, trường Phổ thông Năng khiếu, ĐHQG Tp. Hồ Chí Minh)*

- Giả sử cách điền số, được thể hiện ở Hình 1, thỏa mãn yêu cầu đề bài:

$$\begin{array}{|c|c|c|}
\hline
a_1 & b_1 & c_1 \\
\hline
a_2 & n & c_2 \\
\hline
a_3 & b_3 & c_3 \\
\hline
\end{array}$$

Khi đó, do phương trình bậc hai $$a_1 x^2 + b_1 x + c_1 = 0$$ có nghiệm thực nên

$$b_1^2 \ge 4a_1 c_1 \ge 8 \quad (\text{do } a_1, c_1 \in \mathbb{N}^* \text{ và } a_1 \neq c_1);$$

suy ra, $$b_1 \ge 3$$ (do $$b_1 \in \mathbb{N}^*$$).

Lập luận hoàn toàn tương tự đối với các phương trình bậc hai $$c_1 x^2 + c_2 x + c_3 = 0$$, $$a_3 x^2 + b_3 x + c_3 = 0$$, $$a_1 x^2 + a_2 x + a_3 = 0$$, ta cũng chứng minh được $$c_2, b_3, a_2 \ge 3$$.

Như vậy, $$b_1, c_2, b_3, a_2 \ge 3$$. $$(1)$$

Tiếp theo, do các phương trình bậc hai

$$\begin{aligned}
a_2 x^2 + n x + c_2 &= 0 \\
b_1 x^2 + n x + b_3 &= 0 \\
a_1 x^2 + a_2 x + a_3 &= 0 \\
c_1 x^2 + c_2 x + c_3 &= 0
\end{aligned}$$

đều có nghiệm thực, nên

$$\begin{aligned}
n^2 \ge 4a_2 c_2,\quad & n^2 \ge 4b_1 b_3 \qquad (2) \\
a_2^2 \ge 4a_1 a_3,\quad & \text{và } c_2^2 \ge 4c_1 c_3.
\end{aligned}$$

Suy ra

$$\begin{aligned}
n^4 &\ge 16 a_2 c_2 b_1 b_3 \\
&> 16 \sqrt{a_2 c_2 b_1 b_3} \cdot \sqrt{a_2 c_2} \\
&\ge 16 \sqrt{a_2 c_2 b_1 b_3} \cdot 4\sqrt{a_1 a_3 c_1 c_3} \\
&= 64\sqrt{a_1 a_2 a_3 b_1 b_3 c_1 c_2 c_3}. \qquad (3)
\end{aligned}$$

Do $$a_1, a_2, a_3, b_1, b_3, c_1, c_2, c_3$$ là $$8$$ số nguyên dương đôi một khác nhau, nên

$$a_1 a_2 a_3 b_1 b_3 c_1 c_2 c_3 \ge 8! = 40320. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, suy ra

$$n^4 > 64\sqrt{40320} > 64\sqrt{40000} = 64 \cdot 200 > 10^4.$$

Do đó, $$n > 10$$; mà $$n$$ là số nguyên, nên $$n \ge 11$$.

- Xét $$n = 11$$.

Giả sử tồn tại một cách điền số thỏa mãn yêu cầu đề bài, và cách điền số này được thể hiện ở Hình 1.

Khi đó, từ $$(2)$$, ta có

$$a_2 c_2 \le \frac{11^2}{4} \quad \text{và} \quad b_1 b_3 \le \frac{11^2}{4};$$

suy ra

$$\begin{aligned}
a_2 c_2 &\le 30 \quad (\text{do } a_2, c_2 \in \mathbb{N}^*), \qquad (5) \\
b_1 b_3 &\le 30 \quad (\text{do } b_1, b_3 \in \mathbb{N}^*). \qquad (6)
\end{aligned}$$

Hơn nữa, trong bốn số $$b_1, c_2, b_3, a_2$$, có ít nhất một số nhỏ hơn $$5$$, vì nếu ngược lại, $$b_1, c_2, b_3, a_2 \ge 5$$ thì

$$11^4 \ge 16a_2 c_2 b_1 b_3 \ge 16 \cdot 5 \cdot 6 \cdot 7 \cdot 8 = 26880,$$

là điều vô lý.

Từ đó, với lưu ý tới $$(1)$$, suy ra, số nhỏ nhất trong bốn số $$b_1, c_2, b_3, a_2$$ phải là $$3$$ hoặc $$4$$.

Không mất tổng quát, có thể giả sử $$b_1 = \min\{b_1, c_2, b_3, a_2\}$$.

$$\diamond$$ Nếu $$b_1 = 3$$ thì $$a_1 c_1 = 2$$ (suy ra từ $$a_1 c_1 \le \frac{b_1^2}{4}$$), và $$b_3 \le 10$$ (suy ra từ $$(6)$$); kéo theo

$$a_3 c_3 \le \frac{b_3^2}{4} \le \frac{10^2}{4} = 25. \qquad (7)$$

Vì $$a_1 c_1 = 2$$ và $$a_1, c_1 \in \mathbb{N}^*$$, nên $$\{a_1, c_1\} = \{1; 2\}$$; suy ra, $$a_2, a_3, c_2, c_3 \ge 4$$.

Do đó, với lưu ý $$a_2, a_3, c_2, c_3$$ là các số nguyên dương đôi một phân biệt, ta có:

$$a_2 a_3 c_2 c_3 \ge 4 \cdot 5 \cdot 6 \cdot 7 = 840;$$

suy ra

$$a_2 c_2 \ge \frac{840}{a_3 c_3} \ge \frac{840}{25} = 33,6 \quad (\text{do } (7)),$$

mâu thuẫn với $$(5)$$.

$$\diamond$$ Nếu $$b_1 = 4$$ thì từ định nghĩa của $$b_1$$ suy ra, $$a_2, c_2, b_3 \ge 5$$. Vì thế, do $$a_2, c_2 \in \mathbb{N}^*$$ và $$a_2 \neq c_2$$, nên $$a_2 c_2 \ge 5 \cdot 6 = 30$$. Kết hợp với $$(5)$$, ta được $$a_2 c_2 = 30$$; suy ra, $$\{a_2, c_2\} = \{5; 6\}$$. Do đó

$$b_3 \ge 7. \qquad (8)$$

Mặt khác, từ $$(2)$$, ta có:

$$b_3 \le \frac{n^2}{4b_1} = \frac{11^2}{4 \cdot 4} = 7,5625;$$

suy ra, $$b_3 \le 7$$ (do $$b_3 \in \mathbb{N}^*$$). Kết hợp với $$(8)$$, ta được $$b_3 = 7$$. Như thế, $$\{b_1, c_2, b_3, a_2\} = \{4; 5; 6; 7\}$$. $$(9)$$

Suy ra, trong bốn số $$a_1, c_1, c_3, a_3$$, có ít nhất một số không nhỏ hơn $$8$$; đặt lại tên số này là $$a$$.

Vì trong bảng chỉ có tối đa một số $$1$$ nên trong hai ô góc, nằm cùng hàng hoặc cùng cột với ô được điền số $$a$$, có ít nhất một ô được điền một số lớn hơn $$1$$; đặt lại tên số này là $$b$$.

Khi đó, đặt lại tên số, nằm giữa hai số $$a$$ và $$b$$, là $$c$$, ta có $$c \in \{4; 5; 6; 7\}$$ (theo $$(9)$$). Do đó

$$c^2 \le 7^2 = 49 < 4 \cdot 2 \cdot 8 \le 4ab,$$

là điều vô lý.

Các điều vô lý nhận được trên đây cho thấy, với $$n = 11$$, không tồn tại cách điền số thỏa mãn yêu cầu đề bài.

- Với $$n = 12$$, cách điền số như ở Hình 2 thỏa mãn yêu cầu đề bài:

$$\begin{array}{|c|c|c|}
\hline
1 & 4 & 3 \\
\hline
5 & 12 & 7 \\
\hline
6 & 8 & 2 \\
\hline
\end{array}$$

- Vậy, $$n = 12$$ là số nguyên dương nhỏ nhất cần tìm, theo yêu cầu của đề bài.

### Bình luận và Nhận xét

Tất cả các lời giải cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng. Tuy nhiên, hầu hết các lời giải này đều khá dài dòng, do người giải bài bị sa đà vào việc xét các trường hợp.

**Nguyễn Khắc Minh**

---

## P507

**(Mức A)** Cho $$a, b, c$$ là các số thực dương thỏa mãn $$a^2 + b^2 + c^2 = 3$$. Chứng minh rằng

$$\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}} \ge 3.$$

### Lời giải

Có thể chứng minh bất đẳng thức của đề bài theo các cách sau:

**Cách 1** *(dựa theo lời giải của các bạn Nguyễn Hồng Ngọc và Trần Thị Anh Thư, lớp 11 Toán, trường THPT chuyên Quốc học, tỉnh Thừa Thiên – Huế)*.

Với $$x, y$$ là hai số thực dương tùy ý, ta có:

$$\begin{aligned}
\sqrt{\frac{x^3}{y}} &= \frac{x^2}{\sqrt{xy}} \ge \frac{x^2}{\frac{x + y}{2}} \\
&= \frac{2x^2}{x + y} \\
&= \frac{x^2 + y^2}{x + y} + x - y.
\end{aligned}$$

Vì thế, do $$a, b, c$$ là các số thực dương, nên

$$\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}} \ge \frac{a^2 + b^2}{a + b} + \frac{b^2 + c^2}{b + c} + \frac{c^2 + a^2}{c + a}. \qquad (1.1)$$

Lại do $$a, b, c$$ là các số thực dương, nên theo bất đẳng thức Cauchy – Buniakovxki – Schwarz, ta có:

$$\begin{aligned}
&\frac{a^2 + b^2}{a + b} + \frac{b^2 + c^2}{b + c} + \frac{c^2 + a^2}{c + a} \\
&\ge \frac{\left(\sqrt{a^2 + b^2} + \sqrt{b^2 + c^2} + \sqrt{c^2 + a^2}\right)^2}{2(a + b + c)} \\
&= \frac{2(a^2 + b^2 + c^2) + 2\left(\sqrt{a^2 + b^2} \cdot \sqrt{b^2 + c^2}\right)}{2(a + b + c)} \\
&\quad + \frac{2\left(\sqrt{b^2 + c^2} \cdot \sqrt{c^2 + a^2} + \sqrt{c^2 + a^2} \cdot \sqrt{a^2 + b^2}\right)}{2(a + b + c)} \\
&\ge \frac{2(a^2 + b^2 + c^2) + 2(b^2 + ca) + 2((c^2 + ab) + (a^2 + bc))}{2(a + b + c)} \\
&= \frac{3(a^2 + b^2 + c^2) + (a + b + c)^2}{2(a + b + c)} \\
&\ge \frac{2 \cdot \sqrt{3(a^2 + b^2 + c^2)} \cdot (a + b + c)}{2(a + b + c)} \\
&= \sqrt{3(a^2 + b^2 + c^2)} \\
&= 3 \quad (\text{do } a^2 + b^2 + c^2 = 3). \qquad (1.2)
\end{aligned}$$

Từ $$(1.1)$$ và $$(1.2)$$, hiển nhiên ta có bất đẳng thức cần chứng minh theo yêu cầu đề bài.

**Cách 2** *(dựa theo lời giải của bạn Tô Gia Bảo, lớp 11 Toán, trường THPT chuyên Thăng Long, tỉnh Lâm Đồng)*.

Ta có:

$$\begin{aligned}
\left(\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}}\right)^2 &= \frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} \\
&\quad + 2\left(\sqrt{\frac{a^3 b^2}{c}} + \sqrt{\frac{b^3 c^2}{a}} + \sqrt{\frac{c^3 a^2}{b}}\right). \qquad (2.1)
\end{aligned}$$

Do $$a, b, c$$ là các số thực dương, nên theo bất đẳng thức Cauchy – Buniakovxki – Schwarz, ta có:

$$\begin{aligned}
\sqrt{\frac{a^3 b^2}{c}} + \sqrt{\frac{b^3 c^2}{a}} + \sqrt{\frac{c^3 a^2}{b}} &= \frac{a^2 b^2}{b\sqrt{ca}} + \frac{b^2 c^2}{c\sqrt{ab}} + \frac{c^2 a^2}{a\sqrt{bc}} \\
&\ge \frac{(ab + bc + ca)^2}{a\sqrt{bc} + b\sqrt{ca} + c\sqrt{ab}} \\
&\ge \frac{(ab + bc + ca)^2}{\sqrt{3abc(a + b + c)}} \ge \frac{(ab + bc + ca)^2}{ab + bc + ca} \\
&= ab + bc + ca. \qquad (2.2)
\end{aligned}$$

Từ $$(2.1)$$ và $$(2.2)$$, suy ra

$$\left(\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}}\right)^2 \ge \frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + 2(ab + bc + ca). \qquad (2.3)$$

Tiếp theo, ta sẽ chứng minh

$$\frac{a^3}{b} + \frac{b^3}{c} + \frac{c^3}{a} + 2(ab + bc + ca) \ge 3(a^2 + b^2 + c^2). \qquad (2.4)$$

Thật vậy, ta có:

$$\begin{aligned}
(2.4) &\Leftrightarrow \frac{a^3}{b} - 2a^2 + ab + \frac{b^3}{c} - 2b^2 + bc + \frac{c^3}{a} - 2c^2 + ca \\
&\quad \ge a^2 + b^2 + c^2 - ab - bc - ca \\
&\Leftrightarrow \frac{a(a - b)^2}{b} + \frac{b(b - c)^2}{c} + \frac{c(c - a)^2}{a} \\
&\quad \ge (c - a)^2 + (b - a)(b - c). \qquad (2.5)
\end{aligned}$$

Vì bất đẳng thức $$(2.4)$$ đối xứng đối với các hoán vị vòng quanh của $$a, b, c$$, nên không mất tổng quát, có thể giả sử $$b$$ nằm giữa $$a$$ và $$c$$. Khi đó

$$(b - a)(b - c) \le 0;$$

suy ra, $$b^2 + ac \le b(a + c)$$. Do đó, với lưu ý $$a, b, c$$ là các số thực dương, ta có:

$$\begin{aligned}
\frac{a(a - b)^2}{b} + \frac{b(b - c)^2}{c} &= \frac{(a - b)^2}{\frac{b}{a}} + \frac{(b - c)^2}{\frac{c}{b}} \\
&\ge \frac{(a - c)^2}{\frac{b^2 + ac}{ab}} \ge \frac{(a - c)^2}{\frac{b(a + c)}{ab}} = \frac{a(a - c)^2}{a + c}.
\end{aligned}$$

Suy ra

$$\begin{aligned}
\frac{a(a - b)^2}{b} + \frac{b(b - c)^2}{c} + \frac{c(c - a)^2}{a} &\ge \frac{a(a - c)^2}{a + c} + \frac{c(c - a)^2}{a} \\
&\ge \left(\frac{a}{a + c} + \frac{c}{a + c}\right)(c - a)^2 \quad (\text{do } c > 0) \\
&\ge (c - a)^2 + (b - a)(b - c).
\end{aligned}$$

$$(2.5)$$ được chứng minh; do đó, $$(2.4)$$ được chứng minh.

Từ $$(2.3)$$ và $$(2.4)$$, suy ra

$$\left(\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}}\right)^2 \ge 3(a^2 + b^2 + c^2) = 3^2 \quad (\text{do } a^2 + b^2 + c^2 = 3);$$

vì thế

$$\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}} \ge 3.$$

Bất đẳng thức của đề bài được chứng minh.

### Bình luận và Nhận xét

1. Ở các lời giải trên đây, ta đã chứng minh được kết quả sau:

*“Nếu $$a, b, c$$ là các số thực dương thì*

$$\sqrt{\frac{a^3}{b}} + \sqrt{\frac{b^3}{c}} + \sqrt{\frac{c^3}{a}} \ge \sqrt{3(a^2 + b^2 + c^2)}.$$”

Kết quả trên là một kết quả đẹp. Có thể thấy, việc áp thêm ràng buộc “$$a^2 + b^2 + c^2 = 3$$” không những không làm tăng thêm vẻ đẹp của kết quả đó, mà còn làm giảm đi giá trị toán học của nó.

2. Bài đã ra là một bài toán ở mức độ trung bình khó, và là một ví dụ hay, minh họa cho công dụng của các bất đẳng thức cổ điển, như bất đẳng thức trung bình cộng – trung bình nhân, bất đẳng thức Cauchy – Buniakovxki – Schwarz, ..., trong việc tìm ra đánh giá cho các biểu thức có chứa căn thức hoặc các biểu thức có dạng tổng của các phân thức.

3. Trong số các lời giải cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, có một lời giải tuy đúng, nhưng không được chấp nhận là lời giải đầy đủ, hoàn chỉnh, do học sinh giải bài đã sử dụng, không chứng minh, một bất đẳng thức quá mạnh (bất đẳng thức Vasile Cirtoaje). Trong số các lời giải còn lại, chỉ có ba lời giải là lời giải đúng và hoàn chỉnh; các lời giải khác là lời giải sai, do người giải bài đã mắc những lỗi rất sơ đẳng.

**Trần Nam Dũng**

---

## P508

**(Mức A)** Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$. Tiếp tuyến tại $$A$$ của $$(O)$$ cắt các tiếp tuyến tại $$B, C$$ của $$(O)$$ tương ứng tại $$S, T$$. Lấy $$M, N$$ tương ứng thuộc các cạnh $$AC, AB$$ sao cho $$M, O, N$$ thẳng hàng. Lấy $$P, Q$$ tương ứng thuộc các đường thẳng $$OB, OC$$ sao cho $$SP \parallel TQ \parallel BC$$. Chứng minh rằng, $$PM$$ và $$QN$$ cắt nhau tại một điểm nằm trên đường thẳng $$BC$$.

### Lời giải *(dựa theo đa số lời giải Tòa soạn nhận được)*

![Hình minh họa P508](/public/pi/tap5-so09/figures/fig14-p508.svg)

Do $$BS, CT$$ là các tiếp tuyến của $$(O)$$ nên

$$\angle SBP = \angle TCQ = 90^\circ. \qquad (1)$$

Do $$BC, SP, TQ$$ đôi một song song, $$O$$ thuộc $$BP, CQ$$, và là tâm đường tròn ngoại tiếp tam giác $$ABC$$, nên

$$\angle SPB = \angle PBC = \angle OBC = \angle OCB = \angle QCB = \angle TQC. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ suy ra, các tam giác $$SBP$$ và $$TCQ$$ đồng dạng. Do đó, với lưu ý tới định nghĩa của các điểm $$T, S$$, ta có:

$$\frac{TQ}{SP} = \frac{CT}{BS} = \frac{AT}{SA}.$$

Vì thế, theo định lý Thales, ba điểm $$P, Q, A$$ thẳng hàng.

Gọi $$I$$ là giao điểm của $$OB$$ và $$AC$$, $$J$$ là giao điểm của $$OC$$ và $$AB$$, $$L$$ là giao điểm của $$PQ$$ và $$BC$$.

Gọi $$K, K'$$ tương ứng là giao điểm của $$BC$$ và $$PM, QN$$.

Do phép chiếu xuyên tâm bảo toàn tỷ số kép nên

$$\begin{aligned}
(LKBC) &= P(LKBC) = P(AMIC) = (AMIC) \\
&= O(AMIC) = O(ANBJ) \\
&= (ANBJ) = Q(ANBJ) \\
&= Q(LK'BC) = (LK'BC).
\end{aligned}$$

Do đó, $$K \equiv K'$$; chứng tỏ $$PM$$ và $$QN$$ cắt nhau tại một điểm nằm trên đường thẳng $$BC$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tất cả các lời giải cho bài ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

**Hạ Vũ Anh**

---

## P509

**(Mức A)** Tìm tất cả các số nguyên dương $$n$$ sao cho $$n^2 + 5$$ có một ước số bằng số các số nguyên dương không vượt quá $$n$$ và nguyên tố cùng nhau với $$n$$.

### Lời giải *(phỏng theo lời giải của bạn Lê Đình Minh Quân, lớp 10 Chuyên Toán, trường THPT Gia Định, Thành phố Hồ Chí Minh)*

- Dễ thấy, $$n = 1$$ và $$n = 2$$ là các số nguyên dương thỏa mãn yêu cầu đề bài.

- Xét $$n \ge 3$$.

Ký hiệu $$\varphi(n)$$ là số các số nguyên dương không vượt quá $$n$$ và nguyên tố cùng nhau với $$n$$.

Giả sử $$n$$ là số nguyên dương thỏa mãn yêu cầu đề bài; khi đó, ta có:

$$\varphi(n) \mid n^2 + 5. \qquad (1)$$

Trước hết, dễ thấy, $$4 \nmid n^2 + 5$$. $$(2)$$

Thật vậy, giả sử ngược lại, $$4 \mid n^2 + 5$$. Khi đó, $$n$$ là số lẻ; vì thế, $$4 \mid (n - 1)(n + 1)$$ (do $$n - 1$$ và $$n + 1$$ là hai số chẵn liên tiếp). Suy ra

$$(n - 1)(n + 1) + 6 = n^2 + 5$$

không chia hết cho $$4$$ (do $$4 \nmid 6$$), mâu thuẫn với giả sử phản chứng.

Từ $$(1)$$ và $$(2)$$ suy ra, $$4 \nmid \varphi(n)$$. $$(3)$$

Tiếp theo, giả sử $$n$$ có phân tích chuẩn là:

$$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$$

$$(k \in \mathbb{N}^*; p_1, p_2, \dots, p_k \text{ là các số nguyên tố đôi một phân biệt}; \alpha_1, \alpha_2, \dots, \alpha_k \in \mathbb{N}^*).$$

Khi đó, ta có:

$$\varphi(n) = p_1^{\alpha_1 - 1} p_2^{\alpha_2 - 1} \cdots p_k^{\alpha_k - 1}(p_1 - 1)(p_2 - 1) \cdots (p_k - 1). \qquad (4)$$

Từ $$(4)$$ dễ thấy, $$n$$ chỉ có tối đa một ước nguyên tố lẻ (vì nếu ngược lại, $$n$$ có ít nhất hai ước nguyên tố lẻ, thì $$4 \mid \varphi(n)$$, mâu thuẫn với $$(3)$$). $$(5)$$

Hơn nữa, dễ dàng chứng minh được $$\alpha_i = 1$$ với mọi $$i \in \{1; 2; \dots; k\}$$. $$(6)$$

Thật vậy, giả sử ngược lại, tồn tại $$i \in \{1; 2; \dots; k\}$$ sao cho $$\alpha_i \ge 2$$. Khi đó, theo $$(4)$$ và $$(1)$$, ta có $$p_i \mid n^2 + 5$$; suy ra, $$p_i \mid 5$$. Mà $$p_i$$ là số nguyên tố, nên $$p_i = 5$$; suy ra, $$4 \mid \varphi(n)$$ (do $$(4)$$), mâu thuẫn với $$(3)$$.

Từ $$(5)$$ và $$(6)$$, với lưu ý $$n \ge 3$$, suy ra, $$n$$ có dạng $$n = p$$, hoặc $$n = 2p$$, với $$p$$ là một số nguyên tố lẻ.

– Nếu $$n = p$$ thì $$p - 1 \mid p^2 + 5$$ (theo $$(4)$$ và $$(1)$$); suy ra, $$p - 1 \mid 6$$. Do đó, $$p - 1 \in \{2; 6\}$$ (do $$p - 1$$ là số chẵn); dẫn tới, $$n \in \{3; 7\}$$.

Bằng cách kiểm tra trực tiếp, dễ thấy, $$\varphi(3) \mid 3^2 + 5$$ và $$\varphi(7) \mid 7^2 + 5$$. Vì thế, $$n = 3$$ và $$n = 7$$ là các số nguyên dương thỏa mãn yêu cầu đề bài.

– Nếu $$n = 2p$$ thì $$p - 1 \mid 4p^2 + 5$$ (theo $$(4)$$ và $$(1)$$); suy ra, $$p - 1 \mid 9$$, là điều không thể xảy ra (do $$p - 1$$ là số chẵn).

- Vậy, tóm lại, tất cả các số nguyên dương $$n$$ cần tìm, theo yêu cầu đề bài, là $$n = 1, n = 2, n = 3$$, và $$n = 7$$.

### Bình luận và Nhận xét

1. Trong lời giải trên, nhận xét $$(2)$$ là một nhận xét rất quan trọng, do nhờ nó, có thể tránh được nhiều bước lập luận.

2. Rất tiếc, trong số các lời giải Tòa soạn nhận được từ bạn đọc, có một lời giải chưa đúng, do người giải bài đã bỏ sót số nguyên dương $$n = 1$$.

**Hà Duy Hưng**

---

## P510

**(Mức A)** Cho $$n$$ là một số nguyên lớn hơn $$1$$. Đặt $$n$$ viên bi vào một số điểm của một đường thẳng (có thể đặt nhiều viên bi vào cùng một điểm). Cho phép thực hiện phép toán sau: Mỗi lần, lấy hai viên bi nằm ở hai điểm, gọi là $$A, B$$, rồi chuyển cả hai viên bi đó về trung điểm của đoạn thẳng $$AB$$. Hãy tìm tất cả các giá trị của $$n$$, sao cho với mọi cách đặt bi ban đầu, ta luôn có thể chuyển tất cả $$n$$ viên bi về cùng một điểm, bằng cách thực hiện một số hữu hạn lần phép chuyển bi nói trên.

### Lời giải *(dựa theo lời giải của người đề xuất bài toán)*

Xác lập một trục tọa độ trên đường thẳng đã nêu trong đề bài.

Dưới đây, tọa độ của điểm có bi nằm sẽ được gọi là tọa độ của viên bi nằm ở điểm ấy.

Dễ thấy, sau khi thực hiện phép chuyển bi của đề bài đối với viên bi có tọa độ $$a_i$$ và viên bi có tọa độ $$a_j$$, cả hai viên bi đó sẽ đều có tọa độ là $$\frac{a_i + a_j}{2}$$. Vì thế, ta có khẳng định sau:

*Khẳng định.* Trung bình cộng của tọa độ của tất cả các viên bi không thay đổi, sau mỗi lần thực hiện phép chuyển bi của đề bài.

- Xét cách đặt bi ban đầu sau của $$n$$ viên bi: một viên bi nằm ở điểm $$1$$ và tất cả $$n - 1$$ viên bi còn lại đều nằm ở điểm $$0$$. Với cách đặt này, ở thời điểm ban đầu (tức, khi chưa thực hiện một phép chuyển bi nào), trung bình cộng của tọa độ của tất cả $$n$$ viên bi bằng $$\frac{1}{n}$$. Do đó, theo Khẳng định trên, sau mỗi lần thực hiện phép chuyển bi, trung bình cộng của tọa độ của tất cả $$n$$ viên bi luôn bằng $$\frac{1}{n}$$. $$(1)$$

Mặt khác, do ở thời điểm ban đầu, mỗi viên bi đều có tọa độ dạng $$\frac{m}{2^k}$$, với $$m, k \in \mathbb{N}$$, nên tại mọi thời điểm của quá trình thực hiện phép chuyển bi, tọa độ của mỗi viên bi đều có dạng đó. $$(2)$$

Từ $$(1)$$ và $$(2)$$ suy ra, với cách đặt bi ban đầu đang xét, ta có thể chuyển tất cả $$n$$ viên bi về một điểm chỉ khi tồn tại các số tự nhiên $$s, t$$ sao cho $$\frac{1}{n} = \frac{s}{2^t}$$, hay $$n = \frac{2^t}{s}$$. Do $$n$$ là số nguyên lớn hơn $$1$$ nên điều vừa nêu xảy ra chỉ khi $$n$$ là một lũy thừa với số mũ nguyên dương của $$2$$.

Như vậy, với mọi cách đặt bi ban đầu, ta có thể chuyển tất cả $$n$$ viên bi về cùng một điểm chỉ khi $$n$$ là một lũy thừa với số mũ nguyên dương của $$2$$.

- Xét các số nguyên dương $$n$$ có dạng $$n = 2^k, k \in \mathbb{N}^*$$.

Bằng phương pháp quy nạp theo $$k$$, ta sẽ chứng minh, với mọi cách đặt bi ban đầu, ta luôn có thể chuyển tất cả các viên bi đó về cùng một điểm.

Dễ thấy, với $$k = 1$$, điều cần chứng minh là hiển nhiên.

Giả sử ta đã có điều cần chứng minh khi $$k = m$$ ($$m \in \mathbb{N}^*$$); nghĩa là, với mọi cách đặt ban đầu của $$2^m$$ viên bi, ta luôn có thể chuyển tất cả các viên bi đó về cùng một điểm.

Xét một cách đặt ban đầu tùy ý của $$2^{m+1}$$ viên bi, gọi là $$A_1, A_2, \dots, A_{2^{m+1}}$$.

Lần lượt thực hiện phép chuyển bi đối với các cặp bi $$(A_1, A_2), (A_3, A_4), \dots, (A_{2^{m+1}-1}, A_{2^{m+1}})$$.

Tiếp theo, theo giả thiết quy nạp, ta có thể chuyển $$2^m$$ viên bi $$A_1, A_3, \dots, A_{2^{m+1}-1}$$ về một điểm, gọi là $$X$$. Thực hiện đúng quy trình chuyển bi, đã thực hiện cho $$2^m$$ viên bi $$A_1, A_3, \dots, A_{2^{m+1}-1}$$, đối với $$2^m$$ viên bi $$A_2, A_4, \dots, A_{2^{m+1}}$$, hiển nhiên ta sẽ chuyển được tất cả $$2^m$$ viên bi đó về điểm $$X$$. Vì thế, ta có thể chuyển tất cả $$2^{m+1}$$ viên bi $$A_1, A_2, \dots, A_{2^{m+1}}$$ về cùng một điểm.

Theo nguyên lý quy nạp, ta có điều cần chứng minh.

- Vậy, tất cả các số nguyên dương $$n$$ có dạng một lũy thừa với số mũ nguyên dương của $$2$$ là tất cả các số cần tìm theo yêu cầu đề bài.

### Bình luận và Nhận xét

Rất tiếc, tất cả các lời giải cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải sai, do người giải bài đã ngộ nhận rằng, có thể coi tất cả các viên bi nằm ở cùng một điểm chỉ là một viên bi.

**Nguyễn Khắc Minh**

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **THCS Đại Kim**, Tp. Hà Nội: *Nguyễn Cung Thành* (lớp 9A3; P504).
- Trường **THPT chuyên Hà Nội – Amsterdam**, Tp. Hà Nội: *Nguyễn Anh Thư* (lớp 7B; P501).
- Trường **THCS An Tảo**, Tp. Hưng Yên, tỉnh Hưng Yên: *Nguyễn Văn Khiêm* (lớp 9C; P505).
- Trường **THCS Kế Sách**, huyện Kế Sách, tỉnh Sóc Trăng: *Lê Hồ Trọng Tín* (lớp 9A7; P504).
- Trường **THCS Nguyễn Trãi**, Tp. Vĩnh Long, tỉnh Vĩnh Long: *Nguyễn Tấn Phúc* (lớp 8/1; P504).

**KHỐI THPT**

- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Bình Định: *Nguyễn Huy Hoàng* (lớp 12T; P503, P504, P505, P506, P508, P509).
- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Nguyễn Trường Duy* (lớp 10T1; P501, P505), *Phạm Vĩnh Minh* (lớp 10T1; P508), *Nguyễn Hữu Phúc* (lớp 10T1; P505).
- Trường **THPT Gia Định**, Tp. Hồ Chí Minh: *Phan Đình Minh* (lớp 10CT; P505), *Lê Đình Minh Quân* (lớp 10CT; P501, P503, P504, P505, P506, P508).
- Trường **THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Trần Tuấn Bình* (lớp 11 Toán 1; P508, P509), *Hà Vinh Quang* (lớp 11 Toán 1; P506, P508), *Trần Văn Quân* (lớp 11 Toán 1; P501, P502, P503, P504, P505, P506, P508, P509), *Phạm Văn Thông* (lớp 11 Toán 1; P508).
- Trường **THPT Yên Phong Số 1**, tỉnh Hưng Yên: *Nguyễn Tất Đạt* (lớp 11A1; P508).
- Trường **THPT chuyên Thăng Long**, tỉnh Lâm Đồng: *Tô Gia Bảo* (lớp 11 Toán; P504, P505, P506, P507, P508, P509).
- Trường **THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Vũ Quỳnh Ngọc* (lớp 11T1; P505).
- Trường **THPT chuyên Lương Văn Tụy**, tỉnh Ninh Bình: *Trần Gia Định* (lớp 10T1; P501).
- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 11 Toán; P508, P509).
- Trường **THPT chuyên Quốc học**, tỉnh Thừa Thiên – Huế: *Nguyễn Hoàng Ngọc* (lớp 11 Toán; P505, P507), *Nguyễn Phương Thảo* (lớp 10T1; P505), *Trần Thị Thanh Thư* (lớp 11 Toán 1; P504, P505, P507), *Phan Thị Bảo Trâm* (lớp 11 Toán 1; P504, P505).
- Tỉnh Tiền Giang: *Lê Hoàng Bảo* (không rõ trường, lớp; P509).
- Trường **PTNK – ĐHQG Tp. Hồ Chí Minh**: *Trần Nguyễn Nam Hưng* (lớp 12 Toán; P502, P506, P509).
- Trường **Trung học Thực hành, ĐHSP Tp. Hồ Chí Minh**: *Đặng Cao Minh* (lớp 11CA; P508).
