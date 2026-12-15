---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P581–P590)"
pages: "32–41"
lang: vi
permalink: /pi/tap6-so06/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P581.** *(Mức B)* Xét năm số nguyên khác nhau $$a, b, c, d, e$$, sao cho tổng của ba số bất kỳ trong chúng lớn hơn tổng của hai số còn lại. Tìm giá trị nhỏ nhất của tổng

$$S = abcd + abce + abde + acde + bcde.$$

*Lời giải (phỏng theo ý tưởng giải của tất cả các bạn đã gửi lời giải tới Tạp chí).*

Do vai trò của năm số $$a, b, c, d, e$$ trong bài toán là như nhau, nên không mất tính tổng quát, giả sử

$$a > b > c > d > e. \qquad (1)$$

Khi đó, do các số nêu trên là các số nguyên nên

$$a - c \ge 2 \quad \text{và} \quad b - d \ge 2. \qquad (2)$$

Theo giả thiết, ta có:

$$c + d + e > a + b;$$

do đó

$$e > (a - c) + (b - d). \qquad (3)$$

Từ (2) và (3), suy ra $$e \ge 4$$. Vì thế, từ (1), với lưu ý $$a, b, c, d$$ là các số nguyên, ta được: $$d \ge 5$$, $$c \ge 6$$, $$b \ge 7$$ và $$a \ge 8$$. Do đó

$$\begin{aligned}
S &\ge 8 \cdot 7 \cdot 6 \cdot 5 + 8 \cdot 7 \cdot 6 \cdot 4 + 8 \cdot 7 \cdot 5 \cdot 4 \\
&\quad + 8 \cdot 6 \cdot 5 \cdot 4 + 7 \cdot 6 \cdot 5 \cdot 4 = 11274.
\end{aligned}$$

Dấu bằng đạt được khi $$a = 8$$, $$b = 7$$, $$c = 6$$, $$d = 5$$ và $$e = 4$$.

Hơn nữa, dễ thấy, bộ năm số nguyên vừa nêu trên thỏa mãn tất cả các yêu cầu của đề bài. Vì vậy, giá trị nhỏ nhất của tổng $$S$$ bằng $$11274$$.

**Bình luận và Nhận xét**

Rất tiếc, tuy tất cả các lời giải Tạp chí nhận được đều có ý giải đúng và có đáp số đúng, nhưng không được coi là lời giải hoàn chỉnh, do người giải bài không đề cập việc kiểm tra bộ năm số nguyên, mà ứng với nó, $$S$$ nhận giá trị $$11274$$, có thỏa mãn các yêu cầu của đề bài hay không.

*Lê Huy*

---

**P582.** *(Mức B)* Bạn Tâm nghĩ trong đầu một số nguyên lớn hơn $$2$$ và nhỏ hơn $$26$$. Bạn An hỏi bạn Tâm ba câu hỏi sau về số mà bạn Tâm nghĩ:

– Số đó có phải là số chính phương không?

– Số đó có phải là số nguyên tố không?

– Số đó có chia hết cho $$n$$ không?,

trong đó $$n$$ là một số tự nhiên chẵn có một chữ số, do An tự chọn.

Biết rằng, căn cứ câu trả lời của Tâm cho ba câu hỏi trên, An đã đoán được chính xác số Tâm nghĩ trong đầu. Hỏi, An đã chọn số $$n$$ nào, và số Tâm nghĩ là số nào?

*Lời giải (của người chấm bài).*

Gọi $$k$$ là số Tâm nghĩ trong đầu; theo giả thiết, $$k \in \mathbb{Z}$$ và $$2 < k < 26$$.

Ký hiệu $$S$$ là tập hợp các số nguyên lớn hơn $$2$$ và nhỏ hơn $$26$$; và ký hiệu $$S_1, S_2, S_3$$ tương ứng là tập hợp các số chính phương thuộc $$S$$, tập hợp các số nguyên tố thuộc $$S$$, tập hợp các số đồng thời không chính phương, không nguyên tố thuộc $$S$$. Ta có:

$$\begin{aligned}
S_1 &= \{4; 9; 16; 25\}, \\
S_2 &= \{3; 5; 7; 11; 13; 17; 19; 23\}, \\
S_3 &= \{6; 8; 10; 12; 14; 15; 18; 20; 21; 22; 24\}.
\end{aligned}$$

Rõ ràng, $$k$$ thuộc đúng một trong ba tập $$S_1, S_2, S_3$$.

Dễ thấy, các câu trả lời cho hai câu hỏi đầu tiên (theo thứ tự liệt kê trong đề bài) giúp An xác định chính xác $$k$$ thuộc tập nào trong ba tập $$S_1, S_2, S_3$$, và câu trả lời cho câu hỏi thứ ba giúp An có đúng một phương án cho việc đoán số $$k$$.

Vì thế, từ định nghĩa số $$n$$ và giả thiết “An đoán chính xác số $$k$$”, suy ra, tập $$S_i$$ ($$i \in \{1; 2; 3\}$$) chứa $$k$$ là tập, mà có thể chọn được số $$n \in \{2; 4; 6; 8\}$$, sao cho trong tập ấy có duy nhất số có tính chất “chia hết cho $$n$$”, hoặc có tính chất “không chia hết cho $$n$$”, và $$k$$ chính là số duy nhất này.

Nhận thấy, với mọi $$n \in \{2; 4; 6; 8\}$$, tất cả các số thuộc tập $$S_2$$ đều không chia hết cho $$n$$, và trong tập $$S_3$$ luôn có ít nhất hai số chia hết cho $$n$$, cũng như luôn có ít nhất hai số không chia hết cho $$n$$. Vì thế, $$k \notin S_2$$ và $$k \notin S_3$$. Suy ra, $$k \in S_1$$.

Với $$n = 2$$, hoặc $$n = 4$$, trong tập $$S_1$$ luôn có đúng hai số chia hết cho $$n$$, và có đúng hai số không chia hết cho $$n$$.

Với $$n = 6$$, cả bốn số thuộc $$S_1$$ cùng không chia hết cho $$n$$.

Với $$n = 8$$, trong tập $$S_1$$ có duy nhất số $$16$$ chia hết cho $$n$$, và ba số còn lại không chia hết cho $$n$$.

Từ ba nhận xét vừa nêu trên, hiển nhiên suy ra, số $$n$$ An chọn là $$8$$, và số Tâm nghĩ trong đầu là $$16$$.

**Bình luận và Nhận xét**

1. Ngoài cách suy diễn đã nêu trong lời giải trên, còn có thể tìm ra câu trả lời cho câu hỏi của bài toán nhờ các cách suy diễn khác; ví dụ, thông qua việc xét các khả năng có thể xảy ra đối với bộ ba câu trả lời cho bộ ba câu hỏi đã nêu trong đề bài.
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có một số lời giải đã mắc những sai sót rất đáng tiếc trong quá trình lập luận. Chẳng hạn, có bạn đã lập luận sai rằng, “với $$n = 2$$, trong tập hợp $$\{6; 8; 10; 12; 14; 15; 18; 20; 21; 22; 24\}$$ có duy nhất số $$15$$ không chia hết cho $$2$$”; hay có bạn đã lập luận sai rằng, “nếu số Tâm nghĩ trong đầu là số nguyên tố thì với $$n$$ là số tự nhiên chẵn có một chữ số, cả ba câu hỏi đã nêu trong đề bài đều có câu trả lời là “không”; ...
3. Cùng với các lời giải mắc lỗi nêu trên, có một lời giải khác không được chấp nhận là lời giải hoàn chỉnh, do các lập luận trong lời giải đó thiếu chặt chẽ, và thiếu các chứng minh cần thiết cho những khẳng định mang tính then chốt được nêu ra.

*Hà Thanh*

---

**P583.** *(Mức B)* Giả sử $$a, b$$ là các số dương, sao cho $$a + b + \dfrac{1}{a} + \dfrac{1}{b}$$ và $$a^3 + b^3 + \dfrac{1}{a^3} + \dfrac{1}{b^3}$$ đều là các số hữu tỷ. Chứng minh rằng

$$a^2 + b^2 + \frac{1}{a^2} + \frac{1}{b^2}$$

cũng là một số hữu tỷ.

*Lời giải (dựa theo cách giải của bạn Trần Đình Nam, lớp 10T2, trường THPT chuyên Lê Hồng Phong, tỉnh Nam Định).*

Đặt $$x = a + \dfrac{1}{a}$$, $$y = b + \dfrac{1}{b}$$, $$u = a^3 + \dfrac{1}{a^3}$$ và $$v = b^3 + \dfrac{1}{b^3}$$. Ta có:

$$\begin{aligned}
u + v &= (x^3 - 3x) + (y^3 - 3y) \\
&= (x + y)(x^2 - xy + y^2 - 3) \\
&= (x + y)\big((x + y)^2 - 3xy - 3\big). \qquad (1)
\end{aligned}$$

$$\begin{aligned}
a^2 + b^2 + \frac{1}{a^2} + \frac{1}{b^2} &= x^2 + y^2 - 4 = (x + y)^2 - 2xy - 4. \qquad (2)
\end{aligned}$$

Theo giả thiết, $$u + v \in \mathbb{Q}$$ và $$x + y \in \mathbb{Q}$$. Do đó, với lưu ý $$x + y \ne 0$$ (do $$a, b > 0$$), từ (1) suy ra $$xy \in \mathbb{Q}$$.

Vì $$x + y \in \mathbb{Q}$$ và $$xy \in \mathbb{Q}$$ nên từ (2) suy ra

$$a^2 + b^2 + \frac{1}{a^2} + \frac{1}{b^2} \in \mathbb{Q}.$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

*Lưu Thị Thanh Hà*

---

**P584.** *(Mức B)* Cho tam giác $$ABC$$ cân tại $$A$$ có $$I$$ là tâm đường tròn nội tiếp. Các đường thẳng $$BI$$ và $$AC$$ cắt nhau tại $$D$$. Gọi $$E$$ là điểm đối xứng của $$I$$ qua $$D$$; $$O$$ là tâm đường tròn ngoại tiếp tam giác $$BCE$$. Chứng minh rằng $$OD \perp AC$$.

*Lời giải (dựa theo Đáp án do BBT Tạp chí cung cấp).*

![Hình minh họa bài P584](/public/pi/tap6-so06/figures/fig14-p584.svg)

Gọi $$F$$ là giao điểm thứ hai của $$AC$$ và đường tròn $$(BCE)$$.

Do $$BCEF$$ là tứ giác nội tiếp, nên

$$\angle EFC = \angle EBC. \qquad (1)$$

Do $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ cân tại $$A$$, nên $$BIC$$ là tam giác cân tại $$I$$, và $$CI$$ là phân giác trong của $$\angle BCA$$. Do đó

$$\angle EBC = \angle IBC = \angle ICB, \qquad (2)$$

$$\angle ICB = \angle ICA = \angle ICF. \qquad (3)$$

Từ (1), (2) và (3), suy ra $$\angle EFC = \angle ICF$$. Do đó, $$IC \parallel FE$$. Suy ra

$$\angle DIC = \angle DEF. \qquad (4)$$

Vì $$I$$ và $$E$$ đối xứng với nhau qua $$D$$, nên

$$DI = DE. \qquad (5)$$

Lại có

$$\angle IDC = \angle EDF \quad \text{(hai góc đối đỉnh)}. \qquad (6)$$

Từ (4), (5) và (6), suy ra $$\triangle IDC = \triangle EDF$$ (g.c.g). Vì thế $$DC = DF$$, hay $$D$$ là trung điểm của $$CF$$. Từ đây, do $$O$$ là tâm đường tròn đi qua $$C, F$$, và $$O \ne D$$ suy ra $$OD \perp CF$$, hay $$OD \perp AC$$.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

*Hạ Vũ Anh*

---

**P585.** *(Mức B)* Tìm tất cả các số tự nhiên $$x, y, z$$ thỏa mãn

$$(y - z)^4 + 1 = 2^x \cdot yz.$$

*Lời giải (dựa theo cách giải của một bạn học sinh cấp THCS).*

- Giả sử $$x, y, z$$ là các số tự nhiên thỏa mãn yêu cầu đề bài; nghĩa là, ta có:

$$(y - z)^4 + 1 = 2^x \cdot yz. \qquad (1)$$

Nhận thấy, nếu $$x \ge 1$$ thì vế phải của (1) là một số chẵn; suy ra $$y - z$$ là một số lẻ. Do đó $$y$$ và $$z$$ khác tính chẵn lẻ. Vì thế $$yz$$ là một số chẵn; suy ra vế phải của (1) là một số chia hết cho $$4$$. Do đó

$$(y - z)^4 + 1 \mathrel{\vdots} 4. \qquad (2)$$

Vì $$y - z$$ là số lẻ nên

$$(y - z)^4 - 1 = \big((y - z) - 1\big)\big((y - z) + 1\big)\big((y - z)^2 + 1\big) \mathrel{\vdots} 4. \qquad (3)$$

Từ (2) và (3) suy ra

$$2 = \big((y - z)^4 + 1\big) - \big((y - z)^4 - 1\big) \mathrel{\vdots} 4,$$

là điều vô lý. Vì vậy $$x \not\ge 1$$. Do đó $$x = 0$$.

Vì $$x = 0$$ nên từ (1) ta được:

$$(y - z)^4 + 1 = yz. \qquad (4)$$

Đặt $$a = y - z$$; khi đó (4) được viết lại dưới dạng:

$$a^4 + 1 = yz. \qquad (5)$$

Ta có:

$$\begin{aligned}
(5) &\iff 4a^4 + 4 = 4yz \\
&\iff 4a^4 + 4 = (y + z)^2 - a^2 \\
&\iff 4a^4 + a^2 + 4 = (y + z)^2.
\end{aligned}$$

Do đó $$4a^4 + a^2 + 4$$ là một số chính phương. (6)

Hơn nữa, ta có:

$$(2a^2)^2 < 4a^4 + a^2 + 4 \le (2a^2 + 2)^2. \qquad (7)$$

Từ (6) và (7) suy ra

$$4a^4 + a^2 + 4 = (2a^2 + 1)^2, \qquad (8)$$

hoặc

$$4a^4 + a^2 + 4 = (2a^2 + 2)^2. \qquad (9)$$

Ta có:

$$\begin{aligned}
(8) &\iff 4a^4 + a^2 + 4 = 4a^4 + 4a^2 + 1 \iff a = \pm 1, \\
(9) &\iff 4a^4 + a^2 + 4 = 4a^4 + 8a^2 + 4 \iff a = 0.
\end{aligned}$$

Với $$a = \pm 1$$, từ (5) ta có $$yz = 2$$; vì thế, với $$a = 1$$, ta có

$$\begin{cases} y - z = 1, \\ yz = 2, \end{cases} \qquad (10)$$

và với $$a = -1$$ ta có

$$\begin{cases} y - z = -1, \\ yz = 2. \end{cases} \qquad (11)$$

Với $$a = 0$$, từ (5) ta có $$yz = 1$$; vì thế, với $$a = 0$$, ta có

$$\begin{cases} y - z = 0, \\ yz = 1. \end{cases} \qquad (12)$$

Từ (10) ta được $$y = 2, z = 1$$; từ (11) ta được $$y = 1, z = 2$$; và từ (12) ta được $$y = z = 1$$.

Như vậy, nếu $$x, y, z$$ là các số tự nhiên thỏa mãn yêu cầu đề bài thì: $$x = 0, y = 2, z = 1$$; $$x = 0, y = 1, z = 2$$; $$x = 0, y = 1, z = 1$$.

- Ngược lại, bằng phép thử trực tiếp, dễ thấy các bộ ba số vừa nêu trên thỏa mãn các yêu cầu đề bài. Vì vậy, chúng là tất cả các bộ số tự nhiên cần tìm.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí nhận được từ bạn đọc chỉ có 4 lời giải đúng và hoàn chỉnh.

*Lưu Thị Thanh Hà*

---

**P586.** *(Mức B)* Cho $$a, b, c$$ là các số thực dương có tổng bằng $$3$$. Chứng minh rằng

$$2\left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) \ge a^2 + b^2 + c^2 + 3.$$

*Lời giải (của người chấm bài).*

Do $$a + b + c = 3$$ nên

$$a^2 + b^2 + c^2 = (a + b + c)^2 - 2(ab + bc + ca) = 9 - 2(ab + bc + ca).$$

Vì thế bất đẳng thức cần chứng minh theo yêu cầu đề bài được viết lại thành:

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} \ge 6 - (ab + bc + ca),$$

hay

$$\frac{1}{a} + \frac{1}{b} + \frac{1}{c} + (ab + bc + ca) \ge 6. \qquad (1)$$

Tiếp theo, ta sẽ chứng minh (1).

Do $$a, b, c$$ có vai trò như nhau trong bài toán, nên không mất tổng quát giả sử $$a \ge b \ge c > 0$$. Khi đó ta có

$$ab \ge \frac{b}{a} \quad \text{và} \quad \frac{1}{b} \ge \frac{1}{a}.$$

Vì thế

$$\frac{1}{c} + c(a + b) = \frac{1}{c} + c(3 - c) = \frac{1 + 3c^2 - c^3}{c} \ge \frac{3}{c}. \qquad (2)$$

(Thực tế: xét $$\frac{1}{c} + c(3 - c) - \left(3 - \dots\right)$$, ở đây trên báo in là $$\frac{1}{c} + c(a+b) = \frac{1}{c} + c(3-c) = \frac{1 + 3c^2 - c^3}{c} \ge \dots$$ — kiểm tra nhanh: $$ab \ge 0$$ và $$a+b = 3-c$$; theo bất đẳng thức Cauchy cho ba số: $$\frac{1}{a} + \frac{1}{b} + ab \ge 3\sqrt[3]{\frac{1}{a}\cdot\frac{1}{b}\cdot ab} = 3$$, còn $$\frac{1}{c} + c(3-c) \ge 3 \iff c^3 - 3c^2 + 3c - 1 \le 0 \iff (c-1)^3 \le 0$$, đúng vì $$c \le 1$$ do $$a \ge b \ge c$$ và $$a+b+c=3$$!)

Do $$a, b > 0$$ nên theo bất đẳng thức Cauchy ta có:

$$\frac{1}{a} + \frac{1}{b} + ab \ge 3\sqrt[3]{\frac{1}{a} \cdot \frac{1}{b} \cdot ab} = 3. \qquad (3)$$

Cộng (2) và (3) theo vế ta thu được (1) (vì với $$c \le 1$$ thì $$\frac{1}{c} + c(3-c) - 3 = \frac{(1-c)^3}{c} \ge 0$$ nên $$\frac{1}{c} + c(a+b) \ge 3$$). Bất đẳng thức (1) được chứng minh; do đó bất đẳng thức của đề bài được chứng minh.

**Bình luận và Nhận xét**

1. Qua lời giải trên dễ thấy dấu đẳng thức của bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c = 1$$.
2. Bài đã ra cũng chính là một bài toán trong Đề thi của Kỳ thi *Euler Mathematical Olympiad* (EMO) năm 2021. Phát biểu gốc của bài toán đó là:
   “Với $$a, b, c$$ là các số thực dương thoả mãn $$a + b + c = 3$$, tìm giá trị nhỏ nhất của biểu thức

   $$P = \frac{1}{a} + \frac{1}{b} + \frac{1}{c} + ab + bc + ca.”$$
3. Tạp chí đã nhận được nhiều lời giải từ bạn đọc. Trong số các lời giải đó, có một số lời giải sai đáng tiếc, do người giải bài chưa nắm vững các kiến thức cơ bản về bất đẳng thức.

*Võ Quốc Bá Cẩn*

---

**P587.** *(Mức A)* Cho $$a, b, c, d, e, f$$ là sáu số hạng liên tiếp trong dãy Fibonacci. Trong mặt phẳng tọa độ, lấy các điểm $$A(a, b)$$, $$B(c, d)$$, $$C(e, f)$$. Tính diện tích của tam giác $$ABC$$.

(Dãy Fibonacci $$(F_n)$$ được xác định như sau: $$F_0 = 0$$, $$F_1 = 1$$ và $$F_{n+2} = F_{n+1} + F_n$$, với mọi $$n \ge 0$$)

*Lời giải (dựa theo cách giải của bạn Nguyễn Gia Khánh, lớp 10 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên).*

Ký hiệu $$S_{ABC}$$ là diện tích tam giác $$ABC$$, ta có:

$$\begin{aligned}
S_{ABC} &= \frac{1}{2} AB \cdot AC \cdot \sin\angle BAC \\
&= \frac{1}{2} \left\lvert\overrightarrow{AB}\right\rvert \cdot \left\lvert\overrightarrow{AC}\right\rvert \sqrt{1 - \cos^2\angle BAC} \\
&= \frac{1}{2} \sqrt{\left(\left\lvert\overrightarrow{AB}\right\rvert \left\lvert\overrightarrow{AC}\right\rvert\right)^2 - \left(\overrightarrow{AB} \cdot \overrightarrow{AC}\right)^2}. \qquad (1)
\end{aligned}$$

Do $$a, b, c, d, e, f$$ là sáu số hạng liên tiếp trong dãy Fibonacci, nên

$$c = a + b, \quad d = a + 2b, \quad e = 2a + 3b, \quad \text{và} \quad f = 3a + 5b.$$

Do đó

$$\overrightarrow{AB} = (c - a, d - b) = (b, a + b)$$

và

$$\overrightarrow{AC} = (e - a, f - b) = (a + 3b, 3a + 4b).$$

Suy ra

$$\left\lvert\overrightarrow{AB}\right\rvert = \sqrt{b^2 + (a + b)^2}, \qquad \left\lvert\overrightarrow{AC}\right\rvert = \sqrt{(a + 3b)^2 + (3a + 4b)^2}$$

và

$$\overrightarrow{AB} \cdot \overrightarrow{AC} = b(a + 3b) + (a + b)(3a + 4b).$$

Vì thế

$$\left(\left\lvert\overrightarrow{AB}\right\rvert \left\lvert\overrightarrow{AC}\right\rvert\right)^2 - \left(\overrightarrow{AB} \cdot \overrightarrow{AC}\right)^2 = \big(b(3a + 4b) - (a + b)(a + 3b)\big)^2. \qquad (2)$$

Từ (1) và (2) ta được:

$$S_{ABC} = \frac{1}{2}\lvert b(3a + 4b) - (a + b)(a + 3b)\rvert = \frac{1}{2}\lvert b^2 - ab - a^2\rvert. \qquad (3)$$

Tiếp theo, với mọi $$k \in \mathbb{N}^*$$ ta có:

$$\begin{aligned}
\lvert F_{k+1}^2 - F_k F_{k+1} - F_k^2\rvert &= \lvert F_{k+1}^2 - (F_{k+1} - F_{k-1})F_{k+1} - F_k^2\rvert \\
&= \lvert F_k^2 - F_{k-1} F_{k+1}\rvert.
\end{aligned}$$

Suy ra

$$\lvert F_{k+1}^2 - F_k F_{k+1} - F_k^2\rvert = \lvert F_k^2 - F_{k-1}F_{k+1}\rvert = \cdots = \lvert F_1^2 - F_0 F_2\rvert = 1, \qquad (4)$$

với mọi $$k \in \mathbb{N}^*$$.

Do $$a, b$$ là hai số hạng liên tiếp trong dãy Fibonacci, nên từ (3) và (4), ta được:

$$S_{ABC} = \frac{1}{2} \cdot 1 = \frac{1}{2}.$$

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán cơ bản liên quan đến tính chất của dãy Fibonacci, được khéo léo ẩn sau công thức tính diện tích tam giác.
2. Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có năm lời giải sai, do người giải bài đã mắc một trong các sai sót sau:
   - Sai kiến thức cơ bản. Chẳng hạn, có hai bạn học sinh lớp 8 THCS đã viết “$$S_{ABC} = \frac{1}{2}\lvert\overrightarrow{AB} \cdot \overrightarrow{AC}\rvert$$”. (Lưu ý rằng không có khái niệm tích có hướng đối với các vectơ trong mặt phẳng. Ở bài toán đã ra, các điểm $$A, B$$ được cho trong mặt phẳng tọa độ; vì thế, không có tích có hướng $$\left\lvert\overrightarrow{AB} \cdot \overrightarrow{AC}\right\rvert$$.)
   - Thực hiện sai các biến đổi. Chẳng hạn, có bạn đã biến đổi như sau: “$$b - (3a + 5b) = -2a - 5b$$”.
   - Kết thúc lời giải khi chưa tính được diện tích tam giác $$ABC$$. Chẳng hạn, có bạn đã kết thúc lời giải khi mới chỉ chứng minh được $$S_{ABC} = \frac{1}{2}\lvert b^2 - ab - a^2\rvert$$.
3. Nhân sai sót về kiến thức cơ bản nêu trên, người chấm bài này cho rằng, rất nên tránh việc trang bị quá sớm cho học sinh các kiến thức của lớp trên. Vì việc trang bị như thế có thể vừa tạo ra những lỗ hổng trong kiến thức, vừa làm mất đi quá trình kiến tạo kiến thức của học sinh.

*Trần Nam Dũng*

---

**P588.** *(Mức A)* Xét các số thực $$x, y, z$$ thỏa mãn

$$(x - 1)^2 + (y + 2)^2 + (z - 1)^2 = 300.$$

Tìm giá trị lớn nhất và giá trị nhỏ nhất của biểu thức

$$P = [x^2] + [y^2] + [z^2].$$

*Lời giải (dựa theo cách giải của bạn Nguyễn Hùng Cường, số nhà 297 Nguyễn Thị Minh Khai, Tp. Qui Nhơn, Tỉnh Bình Định).*

Đặt $$a = x - 1$$, $$b = y + 2$$ và $$c = z - 1$$; theo giả thiết ta có:

$$a^2 + b^2 + c^2 = 300, \qquad (1)$$

và

$$P = [(a + 1)^2] + [(b - 2)^2] + [(c + 1)^2].$$

Vì với mọi số thực $$x$$, $$x - 1 < [x] \le x$$, nên

$$(a + 1)^2 + (b - 2)^2 + (c + 1)^2 - 3 < P \le (a + 1)^2 + (b - 2)^2 + (c + 1)^2. \qquad (2)$$

Vì

$$(a + 1)^2 + (b - 2)^2 + (c + 1)^2 = (a^2 + b^2 + c^2) + 2(a - 2b + c) + 6,$$

nên từ (1) và (2), ta được:

$$303 + 2(a - 2b + c) < P \le 306 + 2(a - 2b + c). \qquad (3)$$

Áp dụng bất đẳng thức Bunhiacopski cho hai bộ ba số thực $$(a, b, c)$$, $$(1, -2, 1)$$, và sử dụng (1), ta có:

$$(a - 2b + c)^2 \le \big(1^2 + (-2)^2 + 1^2\big)(a^2 + b^2 + c^2) = 6 \cdot 300 = 1800.$$

Do đó

$$-30\sqrt{2} \le a - 2b + c \le 30\sqrt{2}. \qquad (4)$$

Từ (3) và (4), suy ra

$$303 - 60\sqrt{2} < P \le 306 + 60\sqrt{2}. \qquad (5)$$

Vì $$\sqrt{2} < \frac{17}{12}$$ nên từ (5) suy ra $$218 < P < 391$$. Từ đây, do $$P$$ là số nguyên, ta có:

$$219 \le P \le 390.$$

Hơn nữa, với $$x = z = -5{,}8$$, $$y = -2 + \sqrt{207{,}52}$$ ta có

$$\begin{aligned}
(x - 1)^2 + (y + 2)^2 + (z - 1)^2 &= (-6{,}8)^2 + \left(\sqrt{207{,}52}\right)^2 + (-6{,}8)^2 = 300, \\
P &= [(-5{,}8)^2] + \left[\left(-2 + \sqrt{207{,}52}\right)^2\right] + [(-5{,}8)^2] \\
&= [33{,}64] + \left[211{,}52 - 4\sqrt{207{,}52}\right] + [33{,}64] \\
&= 33 + 153 + 33 = 219;
\end{aligned}$$

và với $$x = z = 8$$, $$y = -2 - \sqrt{202}$$, ta có

$$\begin{aligned}
(x - 1)^2 + (y + 2)^2 + (z - 1)^2 &= 7^2 + \left(\sqrt{202}\right)^2 + 7^2 = 300, \\
P &= [8^2] + \left[\left(-2 - \sqrt{202}\right)^2\right] + [8^2] \\
&= 64 + 262 + 64 = 390.
\end{aligned}$$

Vì vậy, giá trị nhỏ nhất và giá trị lớn nhất của $$P$$, tương ứng, bằng $$219$$ và $$390$$.

**Bình luận và Nhận xét**

Lời giải của bạn *Nguyễn Hùng Cường* là lời giải duy nhất Tạp chí nhận được từ bạn đọc.

*Lê Huy*

---

**P589.** *(Mức A)* Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$, có trực tâm $$H$$, và $$M$$ là trung điểm $$BC$$. Qua $$H$$, kẻ đường thẳng $$d$$, lần lượt cắt các cạnh $$AB, AC$$ tại $$F, E$$. Gọi $$K$$ là tâm đường tròn ngoại tiếp tam giác $$AEF$$, và $$J$$ là trung điểm $$EF$$. Các đường thẳng $$AK, AJ$$ tương ứng cắt $$(O)$$ tại các điểm thứ hai $$L, G$$. Chứng minh rằng $$\angle MLG = 90^\circ$$.

*Lời giải (dựa theo cách giải của bạn Hồ Trần Khánh Linh, lớp 11 Toán 2, trường THPT chuyên Sư phạm, ĐH Sư phạm Hà Nội).*

Trước hết, ta nhắc lại (không chứng minh) kết quả cơ bản sau:

**Bổ đề.** Cho hai đường tròn $$(O_1), (O_2)$$ cắt nhau tại hai điểm phân biệt $$A, B$$. Một đường thẳng, đi qua $$B$$, cắt lại $$(O_1), (O_2)$$, tương ứng, tại $$M, N$$ ($$M \ne A, B$$; $$N \ne A, B$$). Khi đó, tam giác $$AMN$$ và tam giác $$AO_1O_2$$ đồng dạng cùng hướng.

*Trở lại bài toán.*

Ký hiệu $$(K)$$ là đường tròn ngoại tiếp tam giác $$AEF$$.

Xét hai trường hợp sau:

- *Trường hợp 1:* $$d \parallel BC$$. (Xem Hình 1)

![Trường hợp 1 bài P589](/public/pi/tap6-so06/figures/fig15-p589-th1.svg)

Trong trường hợp này, hai đường tròn, $$(O)$$ và $$(K)$$, tiếp xúc trong với nhau tại $$A$$. Do đó, tồn tại phép vị tự $$f$$ tâm $$A$$, biến đường tròn $$(K)$$ thành đường tròn $$(O)$$. Qua $$f$$, $$F \mapsto B$$, $$E \mapsto C$$ và $$K \mapsto O$$.

Vì $$F \mapsto B$$, $$E \mapsto C$$, nên $$f$$ biến trung điểm $$J$$ của $$FE$$ thành trung điểm $$M$$ của $$BC$$. Mà $$A, J, L$$ thẳng hàng, nên $$A, M, L$$ thẳng hàng. Vì thế,

$$\angle MLG = \angle ALG. \qquad (1)$$

Vì qua $$f$$, $$K \mapsto O$$ mà $$A, K, G$$ thẳng hàng, nên $$A, O, G$$ thẳng hàng. Do đó, $$AG$$ là đường kính của $$(O)$$. Từ đây và (1), suy ra

$$\angle MLG = 90^\circ.$$

- *Trường hợp 2:* $$d$$ không song song với $$BC$$. (Xem Hình 2)

![Trường hợp 2 bài P589](/public/pi/tap6-so06/figures/fig16-p589-th2.svg)

Trong trường hợp này, hai đường tròn, $$(O)$$ và $$(K)$$, cắt nhau tại hai điểm phân biệt, và một trong hai giao điểm là $$A$$. Gọi $$P$$ là giao điểm còn lại.

Áp dụng Bổ đề cho hai đường tròn $$(O)$$ và $$(K)$$, ta được: tam giác $$PFB$$ và tam giác $$PKO$$ đồng dạng cùng hướng; tam giác $$PEC$$ và tam giác $$PKO$$ đồng dạng cùng hướng. Suy ra, tam giác $$PFB$$ và tam giác $$PEC$$ đồng dạng cùng hướng. Do đó, tồn tại phép vị tự quay $$g$$ tâm $$P$$, biến tam giác $$PFE$$ thành tam giác $$PBC$$. Mà $$J, M$$ tương ứng là trung điểm của $$FE, BC$$, và $$K, O$$ tương ứng là tâm đường tròn ngoại tiếp tam giác $$PFE$$, tam giác $$PBC$$ nên $$g$$ biến $$J$$ thành $$M$$, và $$K$$ thành $$O$$. Do đó, tam giác $$PJM$$ đồng dạng cùng hướng với tam giác $$PKO$$. Suy ra tam giác $$PJM$$ đồng dạng cùng hướng với tam giác $$PFB$$.

Vì $$\triangle PFB \sim \triangle PKO$$ nên

$$\angle POK = \angle PBF = \angle PBA = \angle PGA = \angle PGK.$$

Do đó, $$PKOG$$ là tứ giác nội tiếp; suy ra

$$\angle OGK = \angle OPK = \angle BPF. \qquad (2)$$

Một cách tương tự, từ $$\triangle PFB \sim \triangle PJM$$ suy ra, $$PJML$$ là tứ giác nội tiếp; và do đó,

$$\angle MLJ = \angle BPF. \qquad (3)$$

Từ (2) và (3) ta có $$\angle OGK = \angle MLJ$$, hay $$\angle OGA = \angle MLA$$. Suy ra, $$GO$$ và $$LM$$ cắt nhau tại một điểm $$X$$ thuộc $$(O)$$. Vì thế

$$\angle MLG = \angle XLG = 90^\circ$$

(do $$XG$$ là đường kính của $$(O)$$.)

**Bình luận và Nhận xét**

1. Bạn *Hồ Trần Khánh Linh* nhận xét đúng, rằng, lời giải trên vẫn giữ nguyên tính đúng, khi $$d$$ là đường thẳng tùy ý, cắt đồng thời hai cạnh $$AB, AC$$ tương ứng tại các điểm $$F, E$$, với $$F \ne A, B$$ và $$E \ne A, C$$. Vì thế, giả thiết $$d$$ đi qua trực tâm $$H$$ của tam giác $$ABC$$ là một giả thiết thừa.
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, chỉ có ba lời giải đúng; tất cả các lời giải còn lại đều thiếu xét trường hợp $$d \parallel BC$$.

*Hạ Vũ Anh*

---

**P590.** *(Mức A)* Cho biết, $$\{1; 2; 3; 4; 5; 6; 7; 8; 9\}$$ là tập hợp tất cả các hệ số của ba tam thức bậc hai $$f(x), g(x), h(x)$$. Hỏi, có thể xảy ra hay không, trường hợp ba tam thức đó có nghiệm hữu tỷ chung?

*Lời giải (dựa theo cách giải của Đáp án do BBT Tạp chí cung cấp).*

Xét tam thức bậc hai với hệ số nguyên dương

$$Q(x) = ax^2 + bx + c.$$

Ta có các Nhận xét đơn giản và dễ thấy sau:

- **Nhận xét 1.** Nếu tam thức $$Q(x)$$ có nghiệm thực thì $$b \ge 1$$, và tất cả các nghiệm của nó đều là số âm.
- **Nhận xét 2.** Nếu tam thức $$Q(x)$$ có nghiệm hữu tỷ $$x = \alpha$$ thì tam thức $$Q^*(x) = cx^2 + bx + a$$ có nghiệm hữu tỷ $$x = 1/\alpha$$.
- **Nhận xét 3.** Nếu $$a = 1$$ và tam thức $$Q(x)$$ có nghiệm hữu tỷ thì tất cả các nghiệm của nó đều là số nguyên.
- **Nhận xét 4.** Nếu tam thức $$Q(x)$$ có nghiệm nguyên lẻ thì tổng $$a + b + c$$ là một số nguyên dương chẵn.

*Trở lại bài toán.*

Giả sử tồn tại ba tam thức bậc hai thỏa mãn điều kiện bài toán, và đồng thời, có nghiệm hữu tỷ chung. Khi đó, theo các Nhận xét 1 và 2, sẽ tồn tại ba tam thức bậc hai

$$\begin{aligned}
f(x) &= a_1 x^2 + b_1 x + c_1, \\
g(x) &= a_2 x^2 + b_2 x + c_2, \\
h(x) &= a_3 x^2 + b_3 x + c_3
\end{aligned}$$

thỏa mãn điều kiện bài toán (tức, có tập hợp các hệ số của cả ba tam thức là tập 9 số nguyên dương đầu tiên), và một trong ba hệ số $$a_1, a_2, a_3$$ bằng $$1$$; đồng thời, cả ba tam thức đó có nghiệm hữu tỷ chung. Ký hiệu nghiệm này là $$x_0$$.

Vì vai trò của ba tam thức $$f(x), g(x), h(x)$$ là như nhau, nên không mất tính tổng quát, có thể giả sử $$a_1 = 1$$. Khi đó, vì $$x_0$$ là nghiệm hữu tỷ của $$f(x)$$ nên theo các Nhận xét 1 và 3, $$x_0$$ là một số nguyên âm.

Nhận thấy, nếu $$x_0$$ là số nguyên âm lẻ thì theo Nhận xét 4, với mọi $$i \in \{1; 2; 3\}$$, tổng $$a_i + b_i + c_i$$ là một số nguyên dương chẵn. Dẫn tới

$$\sum_{i=1}^3 (a_i + b_i + c_i) = \sum_{k=1}^9 k = 45$$

là một số nguyên dương chẵn. Điều vô lý! Do đó $$x_0$$ không thể là số nguyên âm lẻ. Vì vậy $$x_0$$ là một số nguyên âm chẵn. (1)

Tiếp theo, do $$x_0$$ là nghiệm nguyên chung của $$f(x), g(x), h(x)$$ nên $$\lvert x_0\rvert$$ là ước chung của $$c_1, c_2, c_3$$. Từ đây, do $$\{c_1; c_2; c_3\}$$ là tập con của tập 9 số nguyên dương đầu tiên suy ra $$\lvert x_0\rvert < 4$$, hay $$x_0 > -4$$ (vì nếu ngược lại $$\lvert x_0\rvert \ge 4$$, thì trong tập 9 số nguyên dương đầu tiên có ít nhất ba số khác nhau cùng chia hết cho một số nguyên dương lớn hơn hoặc bằng $$4$$, là điều vô lý). (2)

Từ (1) và (2) suy ra, $$x_0 = -2$$. Do đó, ta có

$$4 - 2b_1 + c_1 = 4a_2 - 2b_2 + c_2 = 4a_3 - 2b_3 + c_3 = 0. \qquad (3)$$

Suy ra, $$c_1, c_2, c_3 \in S = \{2; 4; 6; 8\}$$. (4)

Do trong tập $$S$$ chỉ có hai số không chia hết cho $$4$$, nên tồn tại $$i \in \{1; 2; 3\}$$, sao cho $$c_i$$ chia hết cho $$4$$. Khi đó, từ (3) suy ra, $$b_i$$ phải là số chẵn, tức $$b_i \in S$$. Từ đây và (4) suy ra, $$a_2$$ và $$a_3$$ là các số nguyên dương lẻ lớn hơn $$1$$. Do đó, trong hai số vừa nêu, phải có một số không nhỏ hơn $$5$$. Không mất tổng quát giả sử $$a_2 \ge 5$$. Khi đó, theo (3), ta có:

$$0 = 4a_2 - 2b_2 + c_2 > 20 - 2b_2 > 0 \quad (\text{do } b_2 \le 9),$$

là điều vô lý.

Điều vô lý vừa nhận được ở trên cho thấy không tồn tại ba tam thức bậc hai thỏa mãn điều kiện đề bài và đồng thời có nghiệm hữu tỷ chung.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán hay, thú vị. Qua lời giải trên có thể thấy, bài toán được hình thành từ việc khai thác các tính chất rất đơn giản, cơ bản của tam thức bậc hai với hệ số nguyên dương.
2. Lời giải của bạn *Nguyễn Gia Khánh* (lớp 10 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên) là lời giải duy nhất mà Tạp chí nhận được từ bạn đọc. Lời giải của bạn Khánh là một lời giải đúng và hoàn chỉnh.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- **Trường TH, THCS Victoria Thăng Long, Huyện Thanh Oai, Tp. Hà Nội:** *Phạm Minh Anh* (lớp 8V1; P586).
- **Trường TH, THCS & THPT Archimedes Đông Anh, Tp. Hà Nội:** *Nguyễn Quốc Anh* (lớp 8A1; P583, P586), *Trần Việt Anh* (lớp 8C1; P583, P584, P586), *Vũ Bảo Lân* (lớp 7C2; P583).
- **Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội:** *Hà Mạnh Hùng* (lớp 7A; P585, P587).
- **Trường THCS Trưng Vương, Quận Hoàn Kiếm, Tp. Hà Nội:** *Nguyễn Hoàng Minh* (lớp 9C1; P586).
- **Trường THCS Nguyễn Trãi, Huyện Đại Lộc, Tỉnh Quảng Nam:** *Nguyễn Châu Tuấn Kiệt* (lớp 9/7; P583, P584, P585, P586).

**KHỐI THPT**

- **Trường THPT số 2 Phù Cát, Tỉnh Bình Định:** *Nguyễn Hữu Trí* (lớp 10A1; P584, P586).
- **Trường THPT chuyên Lý Tự Trọng, Tp. Cần Thơ:** *Đặng Hoàng Khang* (lớp 10A1B; P584).
- **Trường THPT chuyên Nguyễn Quang Diêu, Tỉnh Đồng Tháp:** *Nguyễn Chí Việt Khang* (lớp 11T1; P583, P584, P585, P586, P587, P589).
- **Trường THPT Gia Định, Tp. Hồ Chí Minh:** *Lê Anh Khoa* (lớp 10CT; P586), *Nguyễn Hà Ngọc Uyên* (lớp 11CT; P584).
- **Trường THPT chuyên Hưng Yên, Tỉnh Hưng Yên:** *Nguyễn Gia Khánh* (lớp 10 Toán 1; P587, P590).
- **Trường THPT chuyên Lê Hồng Phong, Tỉnh Nam Định:** *Nguyễn Đức Khải* (lớp 10 Toán 2; P583, P584, P586), *Ninh Thị Mai Linh* (lớp 11 Toán 1; P584), *Đồng Đức Mạnh* (lớp 10 Toán 1; P584, P587), *Trần Đình Nam* (lớp 10 Toán 2; P583, P586), *Hà Thị Kim Oanh* (lớp 11 Toán 2; P583, P584).
- **Trường THPT chuyên Lương Văn Chánh, Tỉnh Phú Yên:** *Nguyễn Thị Bảo Tiên* (lớp 10 Toán 1; P584, P586).
- **Trường THPT chuyên Quốc học, Tỉnh Thừa Thiên – Huế:** *Võ Minh Hiển* (lớp 10 Toán 1; P584), *Đỗ Đại Phong* (lớp 10 Toán 1; P584), *Trần Thị Thanh Thư* (lớp 11 Toán 1; P582).
- **Trường THPT chuyên Khoa học tự nhiên, ĐH Khoa học tự nhiên – ĐHQG Hà Nội:** *Nguyễn Cung Thành* (lớp 10A1 Toán; P583, P584, P586, P587, P589).
- **Trường THPT chuyên Sư phạm, ĐH Sư phạm Hà Nội:** *Hồ Trần Khánh Linh* (lớp 11 Toán 2; P589).
- **Số nhà 297 Nguyễn Thị Minh Khai, Tp. Qui Nhơn, Tỉnh Bình Định:** *Nguyễn Hùng Cường* (P582, P583, P585, P586, P587, P588).
