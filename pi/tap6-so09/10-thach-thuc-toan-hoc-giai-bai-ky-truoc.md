---
layout: pi_article
issue_slug: "tap6-so09"
section: "Thách thức Toán học"
title: "Thách thức Toán học — Giải bài kỳ trước (P601–P610)"
pages: "24–36"
lang: vi
permalink: /pi/tap6-so09/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P601.** *(Mức B)* Cho bảng $$3 \times 3$$, trong đó có điền các số $$1, 6, 12$$, như ở hình dưới đây. Em hãy điền nốt vào mỗi ô chưa có số của bảng một số dương, sao cho tích ba số trong mỗi hàng, mỗi cột và mỗi đường chéo của bảng đều bằng nhau. Hãy giải thích, em đã tìm ra các số để điền như thế nào?

![Bảng đề bài P601](/public/pi/tap6-so09/figures/fig16-p601-bang-de.svg)

*Lời giải (dựa theo ý giải của tất cả lời giải Tạp chí đã nhận được từ bạn đọc).*

Ký hiệu $$x, a, b, c, d, e$$ là các số dương được điền vào các ô chưa có số của bảng đã cho, như ở hình dưới đây:

![Bảng ẩn số và đáp án P601](/public/pi/tap6-so09/figures/fig17-p601-bang-loi-giai.svg)

Khi đó, tích các số ở mỗi hàng, mỗi cột, mỗi đường chéo chính của bảng đều bằng $$12 \cdot 6 \cdot x = 72x$$. Do đó

$$a = 72x : (12 \cdot 1) = 6x;$$

suy ra

$$d = 72x : (a \cdot 6) = 72x : (6x \cdot 6) = 2.$$

Do đó, $$e = 72x : (d \cdot x) = 72x : (2 \cdot x) = 36$$. Vì thế, từ việc xét cột thứ hai của bảng, ta được: tích các số ở mỗi hàng, mỗi cột, mỗi đường chéo chính của bảng đều bằng $$1 \cdot 6 \cdot 36 = 216$$. Suy ra

$$x = 216 : 72 = 3; \quad a = 6x = 6 \cdot 3 = 18;$$

$$c = 216 : (a \cdot x) = 216 : (18 \cdot 3) = 4;$$

$$b = 216 : (12 \cdot d) = 216 : (12 \cdot 2) = 9.$$

Vậy, các số dương được dùng để điền vào bảng, sao cho yêu cầu của đề bài được thỏa mãn, là $$18, 9, 4, 2, 36, 3$$, và chúng được điền như ở bảng bên phải.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán nhẹ nhàng, ở mức bài "Đố vui" dành cho học sinh khá, giỏi Toán lớp cuối cấp Tiểu học.
2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

*Lê Huy*

---

**P602.** *(Mức B)* Các số tự nhiên từ $$1$$ đến $$2022$$ được viết liền nhau tạo thành số $$A$$ dưới đây

$$A = 1234567891011\ldots 20212022.$$

Nhân chữ số đầu tiên của $$A$$ với $$2$$, rồi cộng với chữ số thứ hai; nhân kết quả thu được với $$2$$, rồi cộng với chữ số thứ ba; tiếp theo, nhân kết quả thu được với $$2$$, rồi cộng với chữ số thứ tư; ...; cứ tiếp tục như thế cho đến chữ số cuối cùng của $$A$$. Với số mới thu được, lại làm như thế; và cứ tiếp tục làm như vậy cho đến khi thu được số có một chữ số. Hỏi, số có một chữ số thu được là số nào?

*Lời giải (dựa theo Đáp án của bài toán do Tạp chí cung cấp).*

Để tiện cho việc diễn đạt, ta gọi toàn bộ quá trình "nhân chữ số đầu tiên của một số tự nhiên, có ít nhất hai chữ số, với $$2$$, rồi cộng với chữ số thứ hai; tiếp theo, nhân kết quả thu được với $$2$$, rồi cộng với chữ số thứ ba; ...; cứ tiếp tục như thế cho đến chữ số cuối cùng của số ấy" là *phép nhân – cộng*.

Ta có Nhận xét sau:

**Nhận xét.** Sau khi thực hiện phép nhân – cộng đối với số $$N = \overline{a_n a_{n-1}\ldots a_1 a_0}$$ ($$n \in \mathbb{N}^*, n \ge 2, a_n \neq 0$$) tùy ý, ta sẽ thu được số

$$N' = a_n \cdot 2^n + a_{n-1} \cdot 2^{n-1} + \dots + a_1 \cdot 2^1 + a_0 \cdot 2^0.$$

Có thể dễ dàng chứng minh Nhận xét trên, bằng phương pháp quy nạp theo $$n \ge 2$$ (chứng minh cụ thể xin dành cho bạn đọc).

Do

$$a_n \cdot 2^n + a_{n-1} \cdot 2^{n-1} + \dots + a_1 \cdot 2^1 + a_0 \cdot 2^0 < a_n \cdot 10^n + a_{n-1} \cdot 10^{n-1} + \dots + a_1 \cdot 10^1 + a_0 \cdot 10^0,$$

nên từ Nhận xét suy ra, nếu $$N'$$ là số nguyên dương, nhận được từ số nguyên dương $$N$$ nhờ phép nhân – cộng, thì

$$N > N' > 0.$$

Vì thế, trong quá trình thực hiện liên tiếp phép nhân – cộng đối với số $$A$$, ta sẽ lần lượt nhận được các số nguyên dương $$A_1, A_2, \ldots$$ thỏa mãn:

$$A > A_1 > A_2 > \dots > 0.$$

Từ đây, do chỉ có hữu hạn số nguyên dương thuộc nửa khoảng $$(0; A]$$, suy ra, quá trình thực hiện liên tiếp phép nhân – cộng đối với số $$A$$ chỉ có thể gồm hữu hạn lần thực hiện phép đó. Nói một cách khác, tồn tại số nguyên dương $$k$$, sao cho sau $$k$$ lần thực hiện liên tiếp phép nhân – cộng đối với số $$A$$, sẽ thu được một số tự nhiên, mà đối với nó, không thể thực hiện phép nhân – cộng; ký hiệu số này là $$A_k$$.

Từ định nghĩa phép nhân – cộng, hiển nhiên thấy, ta không thể thực hiện phép đó đối với một số tự nhiên khi và chỉ khi số tự nhiên ấy là số có một chữ số. Do đó, $$A_k$$ là số có một chữ số.

Như vậy, bằng cách thực hiện liên tiếp phép nhân – cộng đối với số $$A$$, ta chắc chắn thu được một số tự nhiên có một chữ số.

Tiếp theo, do

$$\left(a_n \cdot 10^n + a_{n-1} \cdot 10^{n-1} + \dots + a_1 \cdot 10^1 + a_0 \cdot 10^0\right) - \left(a_n \cdot 2^n + a_{n-1} \cdot 2^{n-1} + \dots + a_1 \cdot 2^1 + a_0 \cdot 2^0\right) = a_n \cdot (10^n - 2^n) + a_{n-1} \cdot (10^{n-1} - 2^{n-1}) + \dots + a_1 \cdot (10^1 - 2^1) \equiv 0 \pmod{8},$$

nên từ Nhận xét suy ra, nếu $$N'$$ là số nguyên dương, nhận được từ số nguyên dương $$N$$ nhờ phép nhân – cộng, thì

$$N \equiv N' \pmod{8}.$$

Vì thế, ta có

$$A \equiv A_1 \equiv A_2 \equiv \dots \equiv A_k \pmod{8}.$$

Từ đó, vì

$$A = 1234567891011\ldots 20212 \cdot 10^3 + 22 \equiv 22 \equiv 6 \pmod{8},$$

nên $$A_k \equiv 6 \pmod{8}$$. Mà $$A_k$$ là số có một chữ số, nên $$A_k = 6$$.

Vậy, bằng cách thực hiện liên tiếp phép nhân – cộng đối với số $$A$$, ta sẽ thu được một số tự nhiên có một chữ số; và số đó là $$6$$.

**Bình luận và Nhận xét**

1. Trong đề bài, câu *"cứ tiếp tục làm như vậy cho đến khi thu được số có một chữ số"* chỉ thể hiện trạng thái, mà nếu gặp nó, ta sẽ kết thúc quá trình thực hiện liên tiếp phép nhân – cộng, chứ không thể hiện trạng thái, mà ta chắc chắn sẽ thu được, sau một số hữu hạn lần thực hiện liên tiếp phép đó đối với số $$A$$. Hơn nữa, việc sẽ thu được hay không thể thu được một trạng thái như thế không là điều hiển nhiên, hoặc dễ thấy. Vì thế, trong lời giải của bài toán, bắt buộc phải trình bày các lập luận, khẳng định thu được hay không thể thu được số có một chữ số, nhờ việc thực hiện liên tiếp phép nhân – cộng đối với số $$A$$.
2. Tạp chí đã nhận được 05 (năm) lời giải, từ bạn đọc; ở tất cả các lời giải này, đều thiếu phần lập luận vừa nêu trên.

*Nguyễn Khắc Minh*

---

**P603.** *(Mức B)* Lấy $$n$$ điểm tuỳ ý ($$n \in \mathbb{N}^*, n \ge 2$$) nằm bên trong một hình chữ nhật kích thước $$3 \times 6$$.

*a)* Với $$n = 5$$, chứng minh rằng trong các điểm đã lấy, tồn tại hai điểm mà khoảng cách giữa chúng không lớn hơn $$\sqrt{10}$$.

*b)* Khẳng định ở câu *a)* còn đúng không, nếu $$n = 4$$?

*Lời giải (của người chấm bài).*

*a)* Trước hết, ta nhắc lại kết quả cơ bản, quen thuộc sau:

**Bổ đề.** Khoảng cách giữa hai điểm tùy ý, thuộc cùng một hình chữ nhật, không vượt quá độ dài đường chéo của hình chữ nhật ấy.

*Trở lại bài toán.*

Chia hình chữ nhật đã cho thành hai hình vuông kích thước $$3 \times 3$$, hình vuông màu xanh và hình vuông màu trắng, như ở Hình 1. Khi đó, theo nguyên lý Dirichlet, trong 5 điểm đã lấy, tồn tại 3 điểm cùng thuộc một hình vuông. Không mất tổng quát, giả sử 3 điểm đó cùng thuộc hình vuông màu trắng. Chia hình vuông này thành các hình vuông đơn vị (xem Hình 2). Khi đó, ta sẽ có một bảng ô vuông kích thước $$3 \times 3$$ (bảng có 3 hàng và 3 cột).

![Hình 1 và Hình 2 bài P603](/public/pi/tap6-so09/figures/fig18-p603-hinh1-hinh2.svg)

Xảy ra một trong hai trường hợp sau:

- *Trường hợp 1:* Trong ba điểm, tồn tại hai điểm thuộc cùng một hàng, hoặc cùng một cột. Khi đó, hai điểm này sẽ thuộc một hình chữ nhật kích thước $$1 \times 3$$, hoặc $$3 \times 1$$. Do đó, theo Bổ đề, khoảng cách giữa chúng không vượt quá $$\sqrt{3^2 + 1^2} = \sqrt{10}$$.
- *Trường hợp 2:* Trong ba điểm, không có hai điểm nào thuộc cùng một hàng, hoặc cùng một cột. Khi đó, ở mỗi hàng, cũng như ở mỗi cột, đều có đúng một điểm.

Xét điểm thuộc cột 1 và điểm thuộc cột 2 (thứ tự của các cột được tính từ trái qua phải).

– Nếu hai điểm này thuộc hai hàng kề nhau thì chúng sẽ cùng thuộc hoặc hình vuông $$2 \times 2$$ màu hồng ở Hình 3, hoặc hình vuông $$2 \times 2$$ màu hồng ở Hình 4. Bất luận thuộc hình vuông nào, khoảng cách giữa chúng, theo Bổ đề, không vượt quá

$$\sqrt{2^2 + 2^2} = \sqrt{8} < \sqrt{10}.$$

– Nếu điểm thuộc cột 1 và điểm thuộc cột 2 thuộc hai hàng không kề nhau thì một điểm sẽ thuộc hàng 1 và một điểm thuộc hàng 3 (thứ tự của các hàng được tính từ trên xuống dưới). Do đó, điểm còn lại, trong ba điểm, sẽ thuộc ô vuông con nằm ở giao của hàng 2 và cột 3. Vì thế, điểm này và điểm thuộc cột 2 cùng thuộc hoặc hình vuông $$2 \times 2$$ màu hồng ở Hình 5, hoặc hình vuông $$2 \times 2$$ màu hồng ở Hình 6. Bất luận thuộc hình vuông nào, khoảng cách giữa chúng, theo Bổ đề, không vượt quá

$$\sqrt{2^2 + 2^2} = \sqrt{8} < \sqrt{10}.$$

![Hình 3, 4, 5, 6 bài P603](/public/pi/tap6-so09/figures/fig19-p603-hinh3-hinh6.svg)

Kết quả xét hai trường hợp nêu trên cho thấy, trong ba điểm thuộc hình vuông $$3 \times 3$$ màu trắng, tồn tại hai điểm có khoảng cách không vượt quá $$\sqrt{10}$$. Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

*b)* Xét hình chữ nhật kích thước $$2{,}97 \times 5{,}94$$ nằm trong hình chữ nhật đã cho. Chia hình chữ nhật đó thành các hình vuông kích thước $$0{,}99 \times 0{,}99$$, và lấy bốn điểm $$A, B, C, D$$, như ở Hình 7. Bốn điểm này, hiển nhiên, nằm bên trong hình chữ nhật đã cho.

![Hình 7 bài P603](/public/pi/tap6-so09/figures/fig20-p603-hinh7.svg)

Ta có:

$$AB = CD = 0{,}99 \cdot 4 = 3{,}96 > \sqrt{10}.$$

$$AD = DB = BC = \sqrt{(0{,}99 \cdot 2)^2 + (0{,}99 \cdot 3)^2} = 0{,}99 \cdot \sqrt{13} > \sqrt{10}.$$

$$AC = \sqrt{2{,}97^2 + 5{,}94^2} = 2{,}97 \cdot \sqrt{5} > \sqrt{10}.$$

Như vậy, khoảng cách giữa hai điểm bất kỳ, trong bốn điểm $$A, B, C, D$$, đều lớn hơn $$\sqrt{10}$$. Vì thế, khẳng định ở câu *a)* *không* còn đúng, nếu $$n = 4$$.

**Bình luận và Nhận xét**

1. Từ lời giải trên, dễ thấy, ở câu *a)*, với giả thiết *"năm điểm được lấy nằm bên trong hình chữ nhật $$3 \times 6$$"*, ta có thể chứng minh được khẳng định mạnh hơn khẳng định của đề bài. Đó là, trong năm điểm ấy, tồn tại hai điểm có khoảng cách *nhỏ hơn* $$\sqrt{10}$$.
2. Rất tiếc, tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều có lời giải câu *b)* hoặc sai (do bốn điểm được lấy nằm trên biên của hình chữ nhật $$3 \times 6$$, trong khi đề bài yêu cầu các điểm được lấy phải nằm bên trong hình chữ nhật đó), hoặc "lơ mơ" (do người giải bài chỉ mô tả các điểm được lấy, mà không có bất cứ chứng cứ nào cho thấy, khoảng cách giữa hai điểm tùy ý trong các điểm ấy lớn hơn $$\sqrt{10}$$).

*Hà Thanh*

---

**P604.** *(Mức B)* Cho $$a, b, c$$ là các số thực không âm thỏa mãn $$ab + bc + ca = 1$$. Chứng minh rằng

$$a\sqrt{b^2 + bc + c^2} + b\sqrt{c^2 + ca + a^2} + c\sqrt{a^2 + ab + b^2} \le a + b + c.$$

Dấu "=" xảy ra khi nào?

*Lời giải (phỏng theo lời giải của các bạn Trần Đình Nam, lớp 10T2, trường THPT chuyên Lê Hồng Phong, tỉnh Nam Định, và Nguyễn Chí Việt Khang, lớp 11T1, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp).*

Áp dụng bất đẳng thức trung bình cộng – trung bình nhân cho hai số thực không âm $$\sqrt{b^2 + bc + c^2}$$ và $$1$$, với lưu ý tới giả thiết của đề bài, ta được:

$$\sqrt{b^2 + bc + c^2} \le \frac{(b^2 + bc + c^2) + 1}{2} = \frac{(b^2 + bc + c^2) + (ab + bc + ca)}{2} = \frac{(b + c)(a + b + c)}{2}.$$

Suy ra

$$a\sqrt{b^2 + bc + c^2} \le \frac{a(b + c)(a + b + c)}{2} \quad (\text{do } a \ge 0). \qquad (1)$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được:

$$b\sqrt{c^2 + ca + a^2} \le \frac{b(c + a)(a + b + c)}{2}, \qquad (2)$$

$$c\sqrt{a^2 + ab + b^2} \le \frac{c(a + b)(a + b + c)}{2}. \qquad (3)$$

Cộng các bất đẳng thức (1), (2), (3), vế theo vế, ta được:

$$a\sqrt{b^2 + bc + c^2} + b\sqrt{c^2 + ca + a^2} + c\sqrt{a^2 + ab + b^2} \le (ab + bc + ca)(a + b + c) = a + b + c \qquad (4)$$

(do $$ab + bc + ca = 1$$). Ta có điều phải chứng minh theo yêu cầu đề bài.

Đẳng thức ở (4) xảy ra khi và chỉ khi đẳng thức xảy ra đồng thời ở (1), (2) và (3). (5)

Với $$ab + bc + ca = 1$$, ta có:

– Đẳng thức ở (1) xảy ra khi và chỉ khi $$a = 0$$, hoặc $$b^2 + bc + c^2 = 1$$.

– Đẳng thức ở (2) xảy ra khi và chỉ khi $$b = 0$$, hoặc $$c^2 + ca + a^2 = 1$$.

– Đẳng thức ở (3) xảy ra khi và chỉ khi $$c = 0$$, hoặc $$a^2 + ab + b^2 = 1$$.

Vì $$ab + bc + ca = 1$$ nên trong ba số $$a, b, c$$ chỉ có thể có tối đa một số bằng $$0$$. Do đó, từ (5) và các điều kiện xảy ra đẳng thức ở (1), (2), (3), ta được: đẳng thức ở (4) xảy ra khi và chỉ khi ta có một trong các điều kiện $$(I), (II), (III), (IV)$$ sau:

$$(I) \begin{cases} a, b, c \ge 0 \\ ab + bc + ca = 1 \\ a = 0 \\ c^2 + ca + a^2 = a^2 + ab + b^2 = 1. \end{cases}$$

$$(II) \begin{cases} a, b, c \ge 0 \\ ab + bc + ca = 1 \\ b = 0 \\ b^2 + bc + c^2 = a^2 + ab + b^2 = 1. \end{cases}$$

$$(III) \begin{cases} a, b, c \ge 0 \\ ab + bc + ca = 1 \\ c = 0 \\ b^2 + bc + c^2 = c^2 + ca + a^2 = 1. \end{cases}$$

$$(IV) \begin{cases} a, b, c \ge 0 \\ ab + bc + ca = 1 \\ abc \neq 0 \\ b^2 + bc + c^2 = c^2 + ca + a^2 = a^2 + ab + b^2 = 1. \end{cases}$$

Dễ thấy:

$$(I) \Leftrightarrow a = 0 \text{ và } b = c = 1;$$

$$(II) \Leftrightarrow b = 0 \text{ và } c = a = 1;$$

$$(III) \Leftrightarrow c = 0 \text{ và } a = b = 1;$$

$$(IV) \Leftrightarrow a = b = c = \frac{1}{\sqrt{3}}.$$

Vậy, dấu "=" ở bất đẳng thức của đề bài xảy ra khi và chỉ khi một trong ba số $$a, b, c$$ bằng $$0$$ và hai số còn lại bằng $$1$$, hoặc cả ba số đó cùng bằng $$\frac{1}{\sqrt{3}}$$.

**Bình luận và Nhận xét**

Tạp chí đã nhận được 10 lời giải, từ bạn đọc. Rất tiếc, trong số này, có một lời giải sai, do người giải bài đã biến đổi sai một số biểu thức; đa phần các lời giải còn lại đều sai phần xét khả năng xảy ra đẳng thức ở bất đẳng thức của đề bài, do người giải bài xử lý không đúng điều kiện xảy ra đẳng thức ở bất đẳng thức Cauchy – Bunyakovsky – Schwarz.

*Lưu Thị Thanh Hà*

---

**P605.** *(Mức B)* Cho tam giác $$ABC$$ cân tại $$A$$, có đường cao $$AD$$. Gọi $$E$$ là trung điểm $$AD$$; $$F, G$$ là hình chiếu vuông góc của $$D$$ trên $$AC, BE$$. Đường thẳng $$GC$$ cắt các đường thẳng $$DF$$ và $$BF$$ tương ứng tại $$H$$ và $$I$$. Chứng minh rằng $$\angle GAH + \angle GIF = 180^\circ$$.

*Lời giải (của người chấm bài).*

![Hình bài P605](/public/pi/tap6-so09/figures/fig21-p605-hinh-hoc.svg)

Gọi $$K$$ là giao điểm của $$AH$$ và $$BF$$. Ta sẽ chứng minh $$AGIK$$ là tứ giác nội tiếp.

Do $$DG \perp BE$$ và $$AD \perp BC$$ (giả thiết), nên

$$\angle DBG = \angle EDG \qquad (1)$$

(hai góc nhọn có cạnh tương ứng vuông góc). Do đó, tam giác vuông $$BDG$$ đồng dạng với tam giác vuông $$DEG$$. Từ đây, vì $$E$$ là trung điểm của $$AD$$, và $$D$$ là trung điểm của $$BC$$ (do tam giác $$ABC$$ cân tại $$A$$), suy ra

$$\frac{BC}{BG} = \frac{2BD}{BG} = \frac{2DE}{DG} = \frac{DA}{DG}. \qquad (2)$$

Từ (1) và (2) suy ra,

$$\triangle GBC \sim \triangle GDA \text{ (c.g.c).} \qquad (3)$$

Do đó

$$\angle DGA = \angle BGC, \qquad (4)$$

$$\angle DCG = \angle BCG = \angle DAG. \qquad (5)$$

Từ (4) suy ra

$$\angle IGA = \angle CGA = \angle DGA - \angle DGC = \angle BGC - \angle DGC = \angle BGD = 90^\circ. \qquad (6)$$

Từ (5), do $$A$$ và $$C$$ nằm cùng phía đối với $$GD$$, suy ra, $$AGDC$$ là tứ giác nội tiếp. Do đó, với lưu ý tới (4), ta có:

$$\angle EGH = 180^\circ - \angle BGC = 180^\circ - \angle DGA = \angle DCA. \qquad (7)$$

Do $$ED \perp DC$$ và $$DH \perp CA$$ (giả thiết), nên

$$\angle EDH = \angle DCA \qquad (8)$$

(hai góc nhọn có cạnh tương ứng vuông góc). Từ (7) và (8) suy ra, $$\angle EGH = \angle EDH$$; do đó, $$EGDH$$ là tứ giác nội tiếp. Suy ra

$$\angle DHE = 180^\circ - \angle EGD = 180^\circ - 90^\circ = 90^\circ.$$

Vì thế, $$EH \perp DF$$; suy ra, $$EH \parallel AF$$. Mà $$E$$ là trung điểm của $$AD$$, nên $$H$$ là trung điểm của $$DF$$. Suy ra

$$DF = 2DH. \qquad (9)$$

Từ (7) suy ra, tam giác vuông $$DFA$$ đồng dạng với tam giác vuông $$CFD$$. Do đó, với lưu ý tới (9), ta có:

$$\frac{DA}{DH} = \frac{2DA}{DF} = \frac{2CD}{CF} = \frac{CB}{CF}.$$

Từ đây và (8) suy ra, $$\triangle BCF \sim \triangle ADH$$. Do đó

$$\angle DBK = \angle CBF = \angle DAH = \angle DAK.$$

Mà $$A, B$$ nằm cùng phía đối với $$DK$$, nên $$ABDK$$ là tứ giác nội tiếp. Vì thế

$$\angle AKI = \angle AKB = \angle ADB = 90^\circ. \qquad (10)$$

Từ (6) và (10) suy ra, $$AGIK$$ là tứ giác nội tiếp. Từ đây, hiển nhiên ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán thú vị, rất hữu ích cho các bạn học sinh khá, giỏi toán cấp THCS, cũng như cấp THPT, trong việc rèn luyện tư duy hình học và kỹ năng giải toán hình học.
2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Hạ Vũ Anh*

---

**P606.** *(Mức B)* Giải hệ phương trình

$$\begin{cases} \dfrac{x}{y} + \sqrt{x} = y + \sqrt{\dfrac{y}{x}}, \\ xy + x + y = 3. \end{cases}$$

*Lời giải 1 (phỏng theo ý giải của một bạn học sinh cấp THCS).*

Điều kiện xác định của hệ phương trình: $$x, y > 0$$.

- Dễ thấy, nếu $$(x; y)$$ là cặp số thực dương, mà $$x \ge 3$$, hoặc $$y \ge 3$$, thì $$xy + x + y > 3$$. Vì thế, trong các cặp số thực dương như vậy, không có cặp số nào là nghiệm của hệ phương trình đã cho.
- Xét các cặp số thực dương $$(x; y)$$, mà $$0 < x, y < 3$$.

Từ phương trình thứ hai của hệ đã cho, suy ra

$$x = \frac{3 - y}{y + 1} > 0 \quad (\text{do } 0 < y < 3). \qquad (1.1)$$

Thế (1.1) vào phương trình thứ nhất của hệ đã cho, ta được:

$$\frac{3 - y}{y(y + 1)} + \sqrt{\frac{3 - y}{y + 1}} = y + \sqrt{\frac{y(y + 1)}{3 - y}}. \qquad (1.2)$$

Vì $$y \in (0; 3)$$ nên

$$(1.2) \Leftrightarrow \left(\frac{3 - y}{y^2 + y} - y\right) + \left(\sqrt{\frac{(3 - y)y}{y^2 + y}} - \sqrt{\frac{y^2 + y}{3 - y}}\right) = 0$$

$$\Leftrightarrow \frac{3 - y - y^2 - y^3}{y^2 + y} + \frac{\sqrt{y}(3 - \sqrt{y} - y - y\sqrt{y})}{\sqrt{y^2 + y} \cdot \sqrt{3 - y}} = 0$$

$$\Leftrightarrow \frac{(1 - y)(3 + 2y + y^2)}{y^2 + y} + \frac{\sqrt{y}(1 - \sqrt{y})(3 + 2\sqrt{y} + y)}{\sqrt{y^2 + y} \cdot \sqrt{3 - y}} = 0$$

$$\Leftrightarrow (1 - \sqrt{y})\left(\frac{(1 + \sqrt{y})(3 + 2y + y^2)}{y^2 + y} + \frac{\sqrt{y}(3 + 2\sqrt{y} + y)}{\sqrt{y^2 + y} \cdot \sqrt{3 - y}}\right) = 0. \qquad (1.3)$$

Do

$$\frac{(1 + \sqrt{y})(3 + 2y + y^2)}{y^2 + y} + \frac{\sqrt{y}(3 + 2\sqrt{y} + y)}{\sqrt{y^2 + y} \cdot \sqrt{3 - y}} > 0 \quad \forall y \in (0; 3),$$

nên: $$(1.3) \Leftrightarrow 1 - \sqrt{y} = 0 \Leftrightarrow y = 1$$. (1.4)

Thế (1.4) vào (1.1), ta được $$x = 1$$.

Vì cặp số $$(x; y) = (1; 1)$$ nằm trong số các cặp số đang xét, và thỏa mãn điều kiện xác định, nên nó là nghiệm của hệ phương trình đã cho.

- Vậy, hệ đã cho có duy nhất nghiệm $$(x; y) = (1; 1)$$.

*Lời giải 2 (của người chấm bài).*

Điều kiện xác định của hệ phương trình: $$x, y > 0$$.

- Giả sử $$(x_0; y_0)$$ là một nghiệm của hệ đã cho. Khi đó, ta có $$x_0, y_0 > 0$$ và

$$\begin{cases} \dfrac{x_0}{y_0} + \sqrt{x_0} = y_0 + \sqrt{\dfrac{y_0}{x_0}} \qquad (2.1) \\ x_0 y_0 + x_0 + y_0 = 3. \qquad (2.2) \end{cases}$$

Nhận thấy, với mọi $$x, y > 0$$, nếu $$0 < x, y < 1$$ thì $$xy + x + y < 3$$, còn nếu $$x, y > 1$$ thì $$xy + x + y > 3$$. Vì thế, từ (2.2) suy ra

$$0 < x_0 < 1 \le y_0, \quad \text{hoặc} \quad x_0 \ge 1 \ge y_0 > 0.$$

Tiếp theo, dễ thấy, nếu $$0 < x_0 < 1 \le y_0$$ thì

$$\frac{x_0}{y_0} + \sqrt{x_0} < 1 + 1 = 2 < y_0 + \sqrt{\frac{y_0}{x_0}},$$

mâu thuẫn với (2.1). Vì vậy, phải có

$$x_0 \ge 1 \ge y_0 > 0. \qquad (2.3)$$

Do với mọi $$x, y$$ mà $$x \ge 1 \ge y > 0$$, ta có

$$\frac{x}{y} + \sqrt{x} \ge 1 + 1 = 2 \ge y + \sqrt{\frac{y}{x}},$$

nên từ (2.3) suy ra

$$(2.1) \Leftrightarrow \frac{x_0}{y_0} = \sqrt{x_0} = 1 = y_0 = \sqrt{\frac{y_0}{x_0}} \Leftrightarrow x_0 = y_0 = 1.$$

Như vậy, nếu $$(x_0; y_0)$$ là nghiệm của hệ đã cho thì $$x_0 = y_0 = 1$$.

- Ngược lại, bằng cách thử trực tiếp, dễ thấy cặp số $$(x; y) = (1; 1)$$ nghiệm đúng hệ đã cho.
- Vì vậy, hệ đã cho có duy nhất nghiệm $$(x; y) = (1; 1)$$.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc:

– Rất tiếc, có hai lời giải sai, gồm một lời giải sai do người giải bài đã biến đổi sai phương trình (1.2) trong Lời giải 1 trên đây, và một lời giải sai do người giải bài ngộ nhận rằng, trường hợp $$y \ge 1$$ được xét tương tự như trường hợp $$x \ge 1$$. *(Lưu ý các bạn, vai trò của $$x$$ và $$y$$ không như nhau trong hệ phương trình đã cho.)*

– Có những lời giải cho thấy, người giải bài chưa hiểu đúng về điều kiện xác định của hệ phương trình. Cụ thể, có bạn đã tìm sai điều kiện xác định của hệ phương trình, hay có bạn, sau khi nêu điều kiện xác định của hệ phương trình là "$$x, y > 0$$", để giải hệ đã xét hai trường hợp, gồm trường hợp "$$y = -1$$" và trường hợp "$$y \neq -1$$"!

– Nhiều lời giải mắc lỗi không thử lại nghiệm tìm được.

*Lưu Thị Thanh Hà*

---

**P607.** *(Mức A)* Cho một nhóm có 7 người, mà với 6 người bất kỳ của nhóm, luôn có thể xếp họ ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Chứng minh rằng, có thể xếp tất cả 7 người của nhóm ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau.

*Lời giải (phỏng theo ý giải của đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Gọi nhóm 7 người đã cho là $$G$$.

Xét một người tùy ý, trong $$G$$; gọi người này là $$X$$.

Xét 6 người, gồm $$X$$ và 5 người tùy ý trong 6 người còn lại của $$G$$. Theo giả thiết, có thể xếp họ ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Vì thế, trong 6 người đang xét, $$X$$ quen ít nhất 2 người khác, gọi là $$X_1$$ và $$X_2$$.

Xét 6 người, mà trong đó không có $$X_2$$. Theo giả thiết, có thể xếp họ ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Vì thế, trong 6 người được xét, ngoài $$X_1$$, $$X$$ còn quen ít nhất 1 người khác nữa.

Như vậy, $$X$$ quen ít nhất 3 người khác trong $$G$$. Từ đây, do $$X$$ là người tùy ý, nên suy ra, mỗi người trong $$G$$ đều quen ít nhất 3 người khác.

Nếu mỗi người trong $$G$$ đều chỉ quen đúng 3 người khác thì số cặp quen nhau trong $$G$$ sẽ là

$$\frac{3 \cdot 7}{2} = 10{,}5 \text{ (cặp),}$$

là điều vô lý (do số cặp quen nhau phải là một số tự nhiên). Vì thế, trong $$G$$ phải có ít nhất một người quen không ít hơn 4 người khác.

Xét một người bất kỳ, trong số những người quen ít nhất 4 người khác; gọi người này là $$A$$.

Theo giả thiết, có thể xếp 6 người, mà trong đó không có $$A$$, ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Ký hiệu một người tùy ý ở cách xếp này bởi $$A_1$$, rồi xuất phát từ $$A_1$$, lần lượt theo chiều kim đồng hồ, ký hiệu những người còn lại bởi $$A_2, A_3, A_4, A_5, A_6$$. Khi đó, do $$A$$ quen ít nhất 4 người, và những người này thuộc ba cặp $$(A_1, A_2)$$, $$(A_3, A_4)$$, $$(A_5, A_6)$$, nên theo nguyên lý Dirichlet, phải tồn tại hai người trong số họ thuộc cùng một cặp. Xếp $$A$$ ngồi vào giữa hai người này, hiển nhiên ta có một cách xếp cả 7 người ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Khẳng định của bài ra được chứng minh.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán đồ thị, được phát biểu bằng ngôn ngữ đời sống. Bằng ngôn ngữ của Lý thuyết đồ thị, bài toán được phát biểu như sau:

*"Cho $$G$$ là một đồ thị đơn, vô hướng, 7 đỉnh, và có tính chất: mỗi đồ thị con 6 đỉnh của $$G$$ là một đồ thị Hamilton. Chứng minh rằng, $$G$$ là đồ thị Hamilton."*

(Trong một số tài liệu, khái niệm "đồ thị con" trong phát biểu trên được gọi là "đồ thị con cảm sinh".)

2. Lời giải trên đây sẽ trở nên ngắn gọn và đỡ "rườm rà" câu chữ hơn nhiều, nếu diễn đạt bằng ngôn ngữ của Lý thuyết đồ thị. Tuy nhiên, để tiện lợi cho tất cả các đối tượng bạn đọc trong việc theo dõi lời giải, chúng tôi đã không lựa chọn phương án diễn đạt vừa nêu.
3. Dưới đây là một trong những phương án khái quát của bài đã ra:

**Một phương án khái quát.** Cho số nguyên dương $$n$$, và cho một nhóm có $$2n + 1$$ người, mà với $$2n$$ người bất kỳ của nhóm, luôn có thể xếp họ ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau. Khi đó, ta có thể xếp tất cả $$2n + 1$$ người của nhóm ngồi quanh một chiếc bàn tròn, sao cho hai người ngồi cạnh nhau là hai người quen nhau.

*Một câu hỏi dành cho bạn đọc: Khẳng định ở phương án khái quát nêu trên đúng hay sai?*

4. Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có hai lời giải sai, gồm một lời giải sai do người giải bài chưa xét hết các trường hợp có thể xảy ra, và một lời giải sai do người giải bài đã có những ngộ nhận trong lập luận (vì những ngộ nhận này mà bạn đọc đó đã khẳng định trường hợp *"mỗi người trong nhóm 7 người quen đúng ba người khác"* có thể xảy ra, và đã chỉ ra cách xếp 7 người ngồi quanh bàn tròn, thỏa mãn yêu cầu đề bài, trong trường hợp đó). Bên cạnh hai lời giải sai vừa nêu, có một lời giải không hoàn chỉnh, do người giải bài đã sử dụng sai khái niệm chu trình Hamilton trong các lập luận.
5. Sử dụng phương pháp phản chứng để tiếp cận các bài toán với yêu cầu *"chứng minh tồn tại"* là một cách tiếp cận tự nhiên. Tuy nhiên, với bài đã ra, nếu giải bằng phương pháp phản chứng, thì giả sử phản chứng chỉ được dùng để triệt tiêu những thông tin hữu ích, giúp đi thẳng đến đích, sau khi đã khai thác được những thông tin đó chỉ từ các giả thiết của bài toán. Vì thế, lời giải bằng phương pháp phản chứng cho bài đã ra sẽ là một lời giải "vòng vo", rối rắm.

*Nguyễn Khắc Minh*

---

**P608.** *(Mức A)* Xét các số thực $$a, b, c$$ thuộc đoạn $$[0; 1]$$ và thoả mãn $$a + b + c = 2$$. Hãy xác định giá trị lớn nhất của biểu thức

$$P = a^4 + b^4 + c^4 + \frac{11}{2}abc.$$

*Lời giải (dựa theo Đáp án do Tạp chí cung cấp).*

Trước hết, ta có Nhận xét sau:

**Nhận xét.** Với mọi $$x \in [0; 1]$$, ta có:

$$x^4 \le \frac{11x^2 - 9x + 2}{4}.$$

*Chứng minh.* Do $$x \in [0; 1]$$ nên

$$(2x - 1)^2 (x - 1)(x + 2) \le 0. \qquad (1)$$

Ta có:

$$(1) \Leftrightarrow (4x^2 - 4x + 1)(x^2 + x - 2) \le 0 \Leftrightarrow 4x^4 - 11x^2 + 9x - 2 \le 0 \Leftrightarrow x^4 \le \frac{11x^2 - 9x + 2}{4}.$$

Nhận xét được chứng minh.

Do $$a, b, c \in [0; 1]$$ nên áp dụng Nhận xét lần lượt cho $$x = a, x = b, x = c$$, rồi cộng ba bất đẳng thức thu được, vế theo vế, ta được:

$$a^4 + b^4 + c^4 \le \frac{11(a^2 + b^2 + c^2) - 9(a + b + c) + 6}{4} = \frac{11}{2}(2 - (ab + bc + ca)) - 3 \quad (\text{do } a + b + c = 2) = 8 - \frac{11}{2}(ab + bc + ca).$$

Suy ra

$$P \le 8 - \frac{11}{2}(ab + bc + ca - abc). \qquad (2)$$

Tiếp theo, do $$a, b, c \in [0; 1]$$ nên

$$ab + bc + ca - abc = (1 - a)(1 - b)(1 - c) + (a + b + c) - 1 = (1 - a)(1 - b)(1 - c) + 1 \quad (\text{do } a + b + c = 2) \ge 1. \qquad (3)$$

Từ (2) và (3), suy ra

$$P \le 8 - \frac{11}{2} \cdot 1 = \frac{5}{2}.$$

Hơn nữa, với $$a = 1$$ và $$b = c = \frac{1}{2}$$ ta có $$a + b + c = 2$$ và $$P = \frac{5}{2}$$.

Vì vậy, giá trị lớn nhất của $$P$$ bằng $$\frac{5}{2}$$.

**Bình luận và Nhận xét**

1. Chìa khóa để giải bài đã ra là Nhận xét ở Lời giải trên. Theo người chấm bài, rất rất khó để nhìn ra chiếc chìa khóa đó.
2. Rất tiếc, tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải sai, do người giải bài đã mắc ít nhất một trong các lỗi sau:

– Cho rằng, $$P$$ là một hàm số của biến $$a$$, với $$b, c$$ là các tham số;

– Cho rằng, với $$a, b \in [0; 1]$$, nếu $$a + b + c = 2$$ thì $$2\sqrt[4]{\frac{a^4 + b^4}{2}} + c = 2$$; *(Phản ví dụ cho khẳng định vừa nêu trên: $$a = \frac{1}{3}, b = \frac{2}{3}$$, và $$c = 1$$.)*

– Thực hiện sai các biến đổi và đánh giá.

*Lê Huy*

---

**P609.** *(Mức A)* Cho tam giác $$ABC$$, có đường cao $$AD$$ ($$D \in BC$$). Hai điểm $$E, F$$ nằm trên cạnh $$BC$$ sao cho $$\angle BAE = \angle CAF$$. Lấy điểm $$K$$ bất kỳ trên $$AD$$. Gọi $$Y$$ và $$Z$$ tương ứng là hình chiếu vuông góc của $$A$$ trên $$KE$$ và $$KF$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$DYZ$$ tiếp xúc với đường tròn Euler của tam giác $$ABC$$.

*Lời giải (dựa theo Đáp án do Tạp chí cung cấp).*

Gọi $$O, J$$ và $$L$$ tương ứng là tâm đường tròn ngoại tiếp, tâm đường tròn Euler của tam giác $$ABC$$ và tâm đường tròn ngoại tiếp tam giác $$DYZ$$.

Gọi $$H$$ là trực tâm tam giác $$ABC$$; ta có, $$J$$ là trung điểm của $$HO$$. (1)

Gọi $$P$$ là điểm đối xứng với $$A$$ qua $$J$$; ta có, $$AHPO$$ là hình bình hành (do (1)). Suy ra, $$AH \parallel OP$$ và $$AH = OP$$. Do đó, $$OP \perp BC$$ (vì $$AH \perp BC$$) và $$OP$$ bằng hai lần khoảng cách từ $$O$$ đến $$BC$$ (vì $$AH$$ bằng hai lần khoảng cách từ $$O$$ đến $$BC$$). Vì thế, $$O$$ và $$P$$ đối xứng với nhau qua $$BC$$. (2)

![Hình bài P609](/public/pi/tap6-so09/figures/fig22-p609-hinh-hoc.svg)

Gọi $$Q$$ là điểm liên hợp đẳng giác của $$A$$ đối với tam giác $$KEF$$; ta có:

– $$L$$ là trung điểm của $$AQ$$; (3)

– $$EQ, EA$$ đẳng giác đối với $$\angle KEF$$ và $$FQ, FA$$ đẳng giác đối với $$\angle KFE$$. (4)

Gọi $$A', Q'$$ tương ứng là điểm đối xứng với $$A, Q$$ qua $$BC$$. Khi đó, với lưu ý tới (4), ta có:

$$\angle Q'EF = \angle FEQ = \angle KEA \quad \text{và} \quad \angle Q'FE = \angle EFQ = \angle KFA.$$

Suy ra, $$EQ', EK$$ đẳng giác đối với $$\angle AEF$$, và $$FQ', FK$$ đẳng giác đối với $$\angle EFA$$. Do đó, $$K, Q'$$ liên hợp đẳng giác đối với tam giác $$AEF$$. Vì thế, $$AK, AQ'$$ đẳng giác đối với $$\angle EAF$$. Mà $$AE, AF$$ đẳng giác đối với $$\angle BAC$$, nên $$AK, AQ'$$ đẳng giác đối với $$\angle BAC$$. Từ đây, do $$AH, AO$$ đẳng giác đối với $$\angle BAC$$, và $$K \in AH$$, nên $$Q' \in AO$$; nói cách khác, $$A, O, Q'$$ là ba điểm thẳng hàng. Mà $$A', P, Q$$ tương ứng đối xứng với $$A, O, Q'$$ qua $$BC$$ (theo (2) và định nghĩa các điểm $$A', Q'$$), nên ba điểm $$A', P, Q$$ thẳng hàng. Từ đây, do $$L, J, D$$ tương ứng là trung điểm của $$AQ, AP, AA'$$ (theo (3) và định nghĩa các điểm $$P, A'$$), nên $$L, J, D$$ là ba điểm thẳng hàng. Vì thế, từ $$D$$ là điểm chung của đường tròn ngoại tiếp tam giác $$DYZ$$ và đường tròn Euler của tam giác $$ABC$$, và $$L, J$$ là tâm của hai đường tròn đó, suy ra, hai đường tròn này tiếp xúc với nhau. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán thú vị, xoay quanh các tính chất của hai đường đẳng giác đối với một góc, và của cặp điểm liên hợp đẳng giác đối với một tam giác.
2. Dễ thấy, $$\overline{KD} \cdot \overline{KA} = \overline{KY} \cdot \overline{KE} = \overline{KZ} \cdot \overline{KF}$$. Vì thế, ký hiệu $$k$$ là giá trị chung của ba tích vừa nêu, ta có, phép nghịch đảo $$I_K^k$$ biến $$A$$ thành $$D$$, $$E$$ thành $$Y$$, và $$F$$ thành $$Z$$. Do đó, có thể chứng minh khẳng định của bài ra bằng cách dựa vào một đường tròn tiếp xúc với đường tròn $$(AEF)$$ tại $$A$$, mà qua phép nghịch đảo $$I_K^k$$, đường tròn này biến thành đường tròn Euler của tam giác $$ABC$$.
3. Một số lời giải, trong số các lời giải mà Tạp chí nhận được từ bạn đọc, đã mắc một trong các lỗi sau:

– Viết nhầm lẫn tên các điểm;

– Sử dụng các ký hiệu không có trong Toán học, nhưng không giải thích (ví dụ, ký hiệu $$\overline{X, Y, Z}$$, với $$X, Y, Z$$ là các điểm);

– Diễn giải sai phép nghịch đảo.

Tất cả các lời giải mắc một trong các lỗi nêu trên không được coi là lời giải hoàn chỉnh.

*Hạ Vũ Anh*

---

**P610.** *(Mức A)* Tìm tất cả các hàm số $$f: \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(xf(x) + y) = f(y) + x^2$$

với mọi $$x, y \in \mathbb{R}$$.

*Lời giải (của người chấm bài).*

- Giả sử $$f: \mathbb{R} \to \mathbb{R}$$ là một hàm số thỏa mãn yêu cầu đề bài; nghĩa là, ta có:

$$f(x \cdot f(x) + y) = f(y) + x^2, \qquad (1)$$

với mọi $$x, y \in \mathbb{R}$$.

Lần lượt thế $$y = 0$$, và $$y = -x \cdot f(x)$$ vào (1), ta được:

$$f(x \cdot f(x)) = f(0) + x^2, \qquad (2)$$

$$f(-x \cdot f(x)) = f(0) - x^2,$$

với mọi $$x \in \mathbb{R}$$. Suy ra, $$f$$ là một toàn ánh từ $$\mathbb{R}$$ đến $$\mathbb{R}$$. Do đó, tồn tại số thực $$a$$, sao cho $$f(a) = 0$$.

Thế $$x = a$$ vào (2), ta được

$$f(0) = f(0) + a^2;$$

do đó, $$a = 0$$. Như vậy, $$f(0) = 0$$; vì thế, theo (2), ta có:

$$f(x \cdot f(x)) = x^2, \qquad (3)$$

với mọi $$x \in \mathbb{R}$$.

Thế $$x = 1$$ vào (3), ta được: $$f(f(1)) = 1$$; do đó, thế $$x = f(1)$$ vào (3), ta được:

$$(f(1))^2 = f(f(1) \cdot f(f(1))) = f(f(1)) = 1.$$

Suy ra, $$f(1) = 1$$ hoặc $$f(1) = -1$$.

$$\diamond$$ *Trường hợp 1:* $$f(1) = 1$$.

Khi đó, thế $$x = 1$$ vào (1), ta được:

$$f(y + 1) = f(y) + 1,$$

với mọi $$y \in \mathbb{R}$$.

Do đó, trong (1), thay $$x$$ bởi $$x + 1$$, ta được:

$$(x + 1)^2 + f(y) = f((x + 1) \cdot f(x + 1) + y) = f((x + 1) \cdot (f(x) + 1) + y) = f(x \cdot f(x) + f(x) + x + y + 1) = f(x \cdot f(x) + f(x) + x + y) + 1, \quad \forall x, y \in \mathbb{R}. \qquad (4)$$

Trong (1), thay $$y$$ bởi $$f(x) + x + y$$, ta được:

$$f(x \cdot f(x) + f(x) + x + y) = f(f(x) + x + y) + x^2, \quad \forall x, y \in \mathbb{R}. \qquad (5)$$

Từ (4) và (5), ta có:

$$(x + 1)^2 + f(y) = f(f(x) + x + y) + x^2 + 1, \quad \forall x, y \in \mathbb{R}.$$

Suy ra

$$f(f(x) + x + y) = 2x + f(y), \qquad (6)$$

với mọi $$x, y \in \mathbb{R}$$.

Tiếp theo, giả sử $$u, v$$ là hai số thực sao cho $$f(u) = f(v)$$. Khi đó, theo (6), ta có:

$$2u + f(v) = f(f(u) + u + v) = f(f(v) + u + v) = 2v + f(u) = 2v + f(v);$$

suy ra, $$u = v$$. Vì thế, $$f: \mathbb{R} \to \mathbb{R}$$ là một đơn ánh.

Trong (6), thay $$x$$ bởi $$\frac{f(x)}{2}$$ và $$y = 0$$, với lưu ý $$f(0) = 0$$, ta được:

$$f\left(f\left(\frac{f(x)}{2}\right) + \frac{f(x)}{2}\right) = f(x), \quad \forall x \in \mathbb{R}.$$

Mà $$f$$ là đơn ánh, nên

$$f\left(\frac{f(x)}{2}\right) + \frac{f(x)}{2} = x, \quad \forall x \in \mathbb{R}.$$

Do đó, trong (6), thay $$x$$ bởi $$\frac{f(x)}{2}$$, ta được:

$$f(x + y) = f(x) + f(y), \quad \forall x, y \in \mathbb{R}.$$

Vì thế, $$f$$ là một hàm cộng tính.

Thế $$y = 0$$ vào (6), ta được:

$$f(f(x) + x) = 2x, \quad \forall x \in \mathbb{R}. \qquad (7)$$

Do đó, trong (3), thay $$x$$ bởi $$x + f(x)$$ với lưu ý $$f$$ là hàm cộng tính, ta có:

$$(x + f(x))^2 = f((x + f(x)) \cdot f(x + f(x))) = f((x + f(x)) \cdot 2x) = f(2x^2 + 2x \cdot f(x)) = 2f(x^2) + 2f(x \cdot f(x)) = 2(f(x^2) + x^2), \quad \forall x \in \mathbb{R}. \qquad (8)$$

Trong (7), thay $$x$$ bởi $$x \cdot f(x)$$ và sử dụng (3), ta có:

$$2x \cdot f(x) = f(f(x \cdot f(x)) + x \cdot f(x)) = f(x^2 + x \cdot f(x)) = f(x^2) + f(x \cdot f(x)) = f(x^2) + x^2, \quad \forall x \in \mathbb{R}. \qquad (9)$$

Từ (8) và (9), suy ra

$$(x + f(x))^2 = 4x \cdot f(x), \quad \forall x \in \mathbb{R}.$$

Do đó, $$(x - f(x))^2 = 0, \forall x \in \mathbb{R}$$. Suy ra

$$f(x) = x, \forall x \in \mathbb{R}.$$

$$\diamond$$ *Trường hợp 2:* $$f(1) = -1$$.

Thế $$x = 1$$ vào (3), ta được $$f(f(1)) = 1$$; do đó, $$f(-1) = 1$$.

Xét hàm số $$g: \mathbb{R} \to \mathbb{R}$$, xác định bởi $$g(x) = f(-x)$$, với mọi $$x \in \mathbb{R}$$. Ta có:

$$g(x \cdot g(x) + y) = f(-x \cdot f(-x) - y) = f(-y) + (-x)^2 = g(y) + x^2, \quad \forall x, y \in \mathbb{R}.$$

Như thế, $$g$$ là một hàm số thỏa mãn yêu cầu đề bài, và có $$g(1) = f(-1) = 1$$. Do đó, theo kết quả xét trường hợp 1, ta có $$g(x) = x, \forall x \in \mathbb{R}$$. Suy ra, $$f(x) = -x, \forall x \in \mathbb{R}$$.

Như vậy, nếu $$f$$ là hàm số thỏa mãn yêu cầu đề bài thì $$f(x) = x, \forall x \in \mathbb{R}$$, hoặc $$f(x) = -x, \forall x \in \mathbb{R}$$.

- Ngược lại, bằng phép thử trực tiếp, dễ thấy, hai hàm số vừa nêu trên thỏa mãn yêu cầu đề bài. Vì thế, chúng là tất cả các hàm số cần tìm theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Phải chăng, bài đã ra là một mở rộng của một bài toán trong Đề thi Olympic Toán học châu Âu dành cho học sinh nữ (EGMO) năm 2021, bằng cách thay tập $$\mathbb{Q}$$ bởi tập $$\mathbb{R}$$?

**Bài toán trong Đề thi EGMO 2021.** *Tìm tất cả các hàm số $$f: \mathbb{Q} \to \mathbb{Q}$$, thỏa mãn*

$$f(x \cdot f(x) + y) = f(y) + x^2,$$

*với mọi $$x, y \in \mathbb{Q}$$.*

2. Ở bài đã ra, nếu thay tập $$\mathbb{R}$$ bởi tập $$\mathbb{R}^+$$ (tập các số thực dương), ta sẽ thu được một bài toán cũng rất thú vị. Và từ bài toán này, ta thu được kết quả khái quát sau:

**Bài toán khái quát.** *Cho $$f, g, h: \mathbb{R}^+ \to \mathbb{R}^+$$ là các hàm số thỏa mãn*

$$f(g(x) + y) = h(x) + f(y),$$

*với mọi $$x, y \in \mathbb{R}^+$$. Chứng minh rằng, hàm số $$\frac{g(x)}{h(x)}$$ là một hàm hằng.*

3. Rất tiếc, trong các lời giải Tạp chí đã nhận được từ bạn đọc, có một lời giải sai, do người giải bài đã mắc một số lỗi chuyên môn; chẳng hạn, từ $$(f(x))^2 = x^2, \forall x \in \mathbb{R}$$, suy ra $$f(x) = x, \forall x \in \mathbb{R}$$, hoặc $$f(x) = -x, \forall x \in \mathbb{R}$$.

*Võ Quốc Bá Cẩn*

---

### Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

#### Khối THCS

- **Trường THCS xã Pom Lót**, huyện Điện Biên, tỉnh Điện Biên: *Nguyễn Ngọc Diệp* (lớp 8C3; P601).
- **Trường THPT chuyên Hà Nội – Amsterdam**, Tp. Hà Nội: *Hà Mạnh Hùng* (lớp 7A; P601, P607).
- **Trường THCS Việt Nam – Angiêri**, Tp. Hà Nội: *Vương Khánh Toàn* (lớp 9A1; P601, P605).
- **Trường THCS Nguyễn Trãi**, huyện Đại Lộc, tỉnh Quảng Nam: *Nguyễn Châu Tuấn Kiệt* (lớp 9/7; P605, P606).

#### Khối THPT

- **Trường THPT số 2 Phù Cát**, tỉnh Bình Định: *Nguyễn Hữu Trí* (lớp 10A1; P605).
- **Trường THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Hoàng Nguyễn Gia Bảo* (lớp 10T1; P601), *Nguyễn Chí Việt Khang* (lớp 11T1; P601, P604, P605), *Đỗ Duy Quang* (lớp 10T1; P601), *Phạm Hồng Thanh Thảo* (lớp 10T1; P601).
- **Trường THPT Gia Định**, Tp. Hồ Chí Minh: *Lê Anh Khoa* (lớp 10CT; P605), *Nguyễn Hà Ngọc Uyên* (lớp 11CT; P601, P605).
- **Trường THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Trần Hữu Dương* (lớp 10 Toán 1; P601, P606), *Nguyễn Gia Khánh* (lớp 10 Toán 1; P609).
- **Trường THPT chuyên Thăng Long**, tỉnh Lâm Đồng: *Thân Ngô Tuấn* (lớp 10 Toán; P601).
- **Trường THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Ngô Quang Bình* (lớp 10T1; P601), *Trần Đình Nam* (lớp 10T2; P601, P604).
- **Trường THPT chuyên Hoàng Lê Kha**, tỉnh Tây Ninh: *Thái Gia Huy* (lớp 11T; P609).
- **Trường THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Nguyễn Chính Minh* (lớp 10 Toán 1; P605, P610), *Nguyễn Đình Khải Nguyên* (lớp 11 Toán 2; P601), *Đỗ Đại Phong* (lớp 10 Toán 1; P605), *Nguyễn Thị Nhật Thảo* (lớp 11 Toán 2; P601, P605), *Trần Thị Thanh Thư* (lớp 11 Toán 1; P601), *Đặng Quỳnh Bảo Uyên* (lớp 11 Toán 2; P601).
- **Trường THPT chuyên Khoa học tự nhiên**, ĐH Khoa học tự nhiên – ĐHQG Hà Nội: *Mai Quốc Anh* (lớp 11A2 Toán; P607).
- **Trường THPT chuyên Sư phạm**, ĐH Sư phạm Hà Nội: *Hồ Trần Khánh Linh* (lớp 11 Toán 2; P607).
