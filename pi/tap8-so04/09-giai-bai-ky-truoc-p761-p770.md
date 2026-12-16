---
layout: pi_article
issue_slug: "tap8-so04"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P761–P770)"
pages: "26–35"
lang: vi
permalink: /pi/tap8-so04/giai-bai-ky-truoc-p761-p770/
---

## P761. (Mức B)

Mỗi bạn An, Bình, Huệ, Nga đều có một khoản tiền tiết kiệm. Biết rằng, tiền tiết kiệm của tất cả các nhóm hai bạn, có thể lập được từ bốn bạn đó, là $$1,9$$ triệu đồng, $$2,07$$ triệu đồng, $$2,11$$ triệu đồng, $$2,33$$ triệu đồng, $$2,5$$ triệu đồng, và $$x$$ triệu đồng. Hãy tìm $$x$$. *(Tiền tiết kiệm của một nhóm hai bạn là tổng tiền tiết kiệm của hai bạn đó.)*

### Lời giải *(dựa theo ý giải của bạn Lê Nguyễn Hoàng Nhật Đình, lớp 9C, trường THCS Nguyễn Thái Bình, Tp. Cà Mau, tỉnh Cà Mau)*

Gọi $$a, b, c, d$$ (triệu đồng), tương ứng, là số tiền tiết kiệm của các bạn An, Bình, Huệ, Nga. Theo giả thiết của bài ra, ta có:

$$\{a + b; a + c; a + d; b + c; b + d; c + d\} = \{1,9; 2,07; 2,11; 2,33; 2,5; x\}. \qquad (1)$$

Dễ thấy, có thể phân chia sáu số $$a+b, a+c, a+d, b+c, b+d, c+d$$ thành ba nhóm, mỗi nhóm hai số, sao cho các tổng hai số cùng nhóm bằng nhau (và cùng bằng $$a+b+c+d$$). Vì thế, theo $$(1)$$, có thể phân chia sáu số $$1,9; 2,07; 2,11; 2,33; 2,5; x$$ thành ba nhóm, mỗi nhóm hai số, sao cho các tổng hai số cùng nhóm bằng nhau. $$\qquad (2)$$

Suy ra, trong năm số $$1,9; 2,07; 2,11; 2,33; 2,5$$ phải có bốn số có tính chất: Có thể phân chia bốn số đó thành hai nhóm, mỗi nhóm hai số, sao cho các tổng hai số cùng nhóm bằng nhau. $$\qquad (3)$$

Từ năm số nêu trên, có thể lập được năm nhóm bốn số. Bằng cách kiểm tra trực tiếp từng nhóm, trong năm nhóm đó, ta thấy chỉ có duy nhất nhóm bốn số $$1,9; 2,07; 2,33; 2,5$$ có tính chất nêu ở $$(3)$$; cụ thể, ta có:

$$1,9 + 2,5 = 2,07 + 2,33 = 4,4.$$

Vì nhóm bốn số nói trên là nhóm duy nhất có tính chất nêu ở $$(3)$$, nên từ đây và $$(2)$$ suy ra, phải có

$$2,11 + x = 4,4.$$

Vì thế, $$x = 4,4 - 2,11 = 2,29$$. Ta có điều cần tìm theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, chỉ có hai lời giải đúng. Các lời giải còn lại là lời giải sai, do người giải bài đã *ngộ nhận* rằng, với các ký hiệu ở Lời giải trên và với giả sử $$a + b = x$$, ta có

$$(1) \Leftrightarrow \begin{cases} c + d \in \{1,9; 2,07; 2,11; 2,33; 2,5\} \\ x + c + d = \dfrac{1,9 + 2,07 + 2,11 + 2,33 + 2,5 + x}{3}. \end{cases}$$

*Nguyễn Khắc Minh*

## P762. (Mức B)

Cho tam giác $$ABC$$ với trọng tâm $$G$$. Dựng ra phía ngoài tam giác đó các tam giác $$ABM$$ và $$ACN$$, sao cho

$$\angle BAM = 45^\circ, \quad AB = 3\sqrt{2}\,AM, \quad \angle NAC = 90^\circ, \quad \text{và} \quad AC = 3AN.$$

Chứng minh rằng, $$\angle GMN = 90^\circ$$.

### Lời giải *(phỏng theo đa số lời giải Tạp chí đã nhận được từ bạn đọc)*

![Hình vẽ bài P762](/public/pi/tap8-so04/figures/fig04-p762-tam-giac-trong-tam.svg)

Dựng ra phía ngoài tam giác $$ABC$$, tam giác $$ABE$$ vuông cân tại $$E$$, và tam giác $$ACF$$ vuông cân tại $$A$$. Gọi $$I$$ là trung điểm của $$BC$$; dựng hình bình hành $$ABDC$$.

Từ việc dựng nêu trên và các giả thiết của bài ra, ta có:

- *(i)* $$M$$ thuộc tia $$AE$$, và $$\sqrt{2}\,AE = AB = 3\sqrt{2}\,AM$$;
- *(ii)* $$N$$ thuộc tia $$AF$$, và $$AF = AC = 3AN$$;
- *(iii)* $$G$$ thuộc tia $$AD$$, và $$AG = \frac{2}{3}AI = \frac{2}{3}\cdot\left(\frac{1}{2}AD\right) = \frac{1}{3}AD$$;
- *(iv)* $$BD = AC = AF$$;
- *(v)* $$\angle EBD = 45^\circ + \angle ABD = 45^\circ + (180^\circ - \angle CAB) = 225^\circ - \angle CAB = \left(360^\circ - (45^\circ + 90^\circ)\right) - \angle CAB = 360^\circ - (45^\circ + \angle CAB + 90^\circ) = \angle EAF$$.

Từ *(i)* và *(ii)* suy ra, $$M$$ thuộc tia $$AE$$, $$N$$ thuộc tia $$AF$$, và $$\frac{AM}{AE} = \frac{AN}{AF}$$. Vì thế, theo định lý Thales,

$$MN \parallel EF. \qquad (1)$$

Từ *(i)* và *(iii)* suy ra, $$M$$ thuộc tia $$AE$$, $$G$$ thuộc tia $$AD$$, và $$\frac{AM}{AE} = \frac{AG}{AD}$$. Vì thế, theo định lý Thales,

$$MG \parallel ED. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ suy ra, hai góc $$GMN$$ và $$DEF$$ hoặc bằng nhau, hoặc bù nhau. $$\qquad (3)$$

Tiếp theo, do tam giác $$ABE$$ cân tại $$E$$ nên $$BE = AE$$. Từ đây và *(iv)*, *(v)*, suy ra $$\triangle EBD = \triangle EAF$$. Do đó, $$\angle BED = \angle AEF$$. Vì thế

$$\angle DEF = \angle BEF - \angle BED = (\angle BEA + \angle AEF) - \angle BED = \angle BEA = 90^\circ. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, suy ra $$\angle GMN = 90^\circ$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

*Hạ Vũ Anh*

## P763. (Mức B)

Cho một đa giác đều có $$2024$$ đỉnh; tại mỗi đỉnh, người ta viết một số nguyên dương không vượt quá $$1011$$. Chứng minh rằng, tồn tại bốn đỉnh $$A, B, C, D$$ của đa giác đó, sao cho $$ABCD$$ là một hình chữ nhật, và $$a + b = c + d$$; trong đó, $$a, b, c, d$$, tương ứng, là số được viết tại các đỉnh $$A, B, C, D$$.

### Lời giải *(dựa theo ý giải của bạn Lê Nguyễn Hoàng Nhật Đình, lớp 9C, trường THCS Nguyễn Thái Bình, Tp. Cà Mau, tỉnh Cà Mau)*

Ký hiệu $$(H)$$ là đa giác đều đã cho trong đề bài. Vì $$(H)$$ là đa giác đều, nên nó có đường tròn ngoại tiếp; ký hiệu đường tròn này là $$(O)$$.

Vì đa giác đều $$(H)$$ có $$2024$$ đỉnh nên $$(O)$$ có $$1012$$ ($$= 2024 : 2$$) đường kính đôi một khác nhau, mà mỗi đường kính đều có cả hai đầu mút là đỉnh của $$(H)$$. Vì vậy, $$(O)$$ có $$1012$$ đường kính, mà ở mỗi đầu mút của mỗi đường kính đều có ghi một số nguyên dương không vượt quá $$1011$$.

Xét $$1012$$ đường kính vừa nêu trên. Gán cho mỗi đường kính một số, bằng trị tuyệt đối của hiệu của hai số được ghi ở hai đầu mút của đường kính ấy. Khi đó, do số được ghi ở mỗi đầu mút của mỗi đường kính là một số nguyên dương không vượt quá $$1011$$, nên mỗi đường kính được gán một số tự nhiên không vượt quá $$1010$$ ($$= 1011 - 1$$).

Từ đó, do trong phạm vi từ $$0$$ đến $$1010$$ chỉ có $$1011$$ số tự nhiên đôi một khác nhau, và $$1012 > 1011$$, nên trong các số đã gán cho $$1012$$ đường kính phải có ít nhất hai số bằng nhau. Nói cách khác, trong số $$1012$$ đường kính phải có hai đường kính được gán cùng một số; gọi hai đường kính này là $$(I), (II)$$.

Ký hiệu $$a, c$$, với $$a \ge c$$, là hai số được ghi ở hai đầu mút của $$(I)$$; và gọi $$A$$ là đầu mút được ghi số $$a$$, $$C$$ là đầu mút được ghi số $$c$$. Ký hiệu $$b, d$$, với $$d \ge b$$, là hai số được ghi ở hai đầu mút của $$(II)$$; và gọi $$B$$ là đầu mút được ghi số $$b$$, $$D$$ là đầu mút được ghi số $$d$$. Khi đó:

- Vì tất cả các đầu mút của $$(I)$$ và $$(II)$$ đều là đỉnh của $$(H)$$, và vì $$(I), (II)$$ là hai đường kính khác nhau của cùng một đường tròn, nên $$A, B, C, D$$ là bốn đỉnh của $$(H)$$ và tứ giác $$ABCD$$ là một hình chữ nhật;
- $$\lvert a - c \rvert$$ và $$\lvert b - d \rvert$$, tương ứng, là số được gán cho đường kính $$AC$$ và đường kính $$BD$$. Do đó

$$a - c = \lvert a - c \rvert = \lvert b - d \rvert = d - b.$$

Suy ra, $$a + b = c + d$$. Vì vậy, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả các bạn đọc đã gửi lời giải tới Tạp chí đều có ý tưởng giải đúng. Tuy nhiên, ngoại trừ bạn *Lê Nguyễn Hoàng Nhật Đình*, tất cả các bạn còn lại đều diễn đạt rất chưa ổn quá trình triển khai thực hiện ý tưởng giải của mình. Chẳng hạn, có bạn đã viết: *Ở hai đầu của đường kính có ghi hai số $$x, y$$, nên đường kính có độ dài là $$\lvert x - y \rvert$$; ...*

*Nguyễn Khắc Minh*

## P764. (Mức B)

Tìm tất cả các bộ ba số thực $$(x, y, z)$$ thỏa mãn: $$x, y, z \in \left(0; \frac{1}{2}\right)$$ và

$$\begin{cases}
(3x^2 + y^2)\sqrt{1 - 4z^2} \ge z \\
(3y^2 + z^2)\sqrt{1 - 4x^2} \ge x \\
(3z^2 + x^2)\sqrt{1 - 4y^2} \ge y.
\end{cases}$$

### Lời giải *(dựa theo Đáp án của BBT Tạp chí)*

- Giả sử $$(x, y, z)$$ là bộ ba số thực thỏa mãn các yêu cầu của đề bài.

Do $$x, y, z \in \left(0; \frac{1}{2}\right)$$ nên từ bất đẳng thức thứ nhất của hệ đã cho trong đề bài, ta có:

$$\frac{z^2}{3x^2 + y^2} \le z\sqrt{1 - 4z^2} = \frac{1}{2} \cdot 2z \cdot \sqrt{1 - 4z^2} \le \frac{1}{2} \cdot \frac{1}{2}\left(4z^2 + (1 - 4z^2)\right) = \frac{1}{4}.$$

Suy ra

$$3x^2 + y^2 \ge 4z^2, \qquad (1)$$

dấu "$$=$$" xảy ra khi và chỉ khi

$$\begin{cases} 3x^2 + y^2 = \dfrac{1}{2} \\ z = \dfrac{\sqrt{2}}{4}. \end{cases}$$

Bằng cách hoàn toàn tương tự, từ bất đẳng thức thứ hai và bất đẳng thức thứ ba của hệ đã cho trong đề bài, ta được:

$$3y^2 + z^2 \ge 4x^2, \qquad (2)$$

dấu "$$=$$" xảy ra khi và chỉ khi $$3y^2 + z^2 = \frac{1}{2}$$ và $$x = \frac{\sqrt{2}}{4}$$;

$$3z^2 + x^2 \ge 4y^2, \qquad (3)$$

dấu "$$=$$" xảy ra khi và chỉ khi $$3z^2 + x^2 = \frac{1}{2}$$ và $$y = \frac{\sqrt{2}}{4}$$.

Cộng ba bất đẳng thức $$(1), (2), (3)$$, vế theo vế, ta được:

$$4(x^2 + y^2 + z^2) \ge 4(x^2 + y^2 + z^2), \qquad (4)$$

dấu "$$=$$" xảy ra khi và chỉ khi dấu "$$=$$" xảy ra đồng thời ở $$(1), (2)$$ và $$(3)$$. Từ đó, do ở $$(4)$$ xảy ra dấu "$$=$$" nên ở $$(1), (2), (3)$$ phải đồng thời xảy ra dấu "$$=$$". Từ các điều kiện cần và đủ để xảy ra dấu "$$=$$" ở mỗi bất đẳng thức $$(1), (2), (3)$$, ta có

$$x = y = z = \frac{\sqrt{2}}{4}.$$

Như vậy, nếu $$(x, y, z)$$ thỏa mãn đề bài thì

$$(x, y, z) = \left(\frac{\sqrt{2}}{4}, \frac{\sqrt{2}}{4}, \frac{\sqrt{2}}{4}\right). \qquad (5)$$

- Ngược lại, bằng cách kiểm tra trực tiếp, dễ thấy bộ ba số thực $$(x, y, z)$$ được nêu ở $$(5)$$ thỏa mãn các yêu cầu của đề bài.

Vậy, có duy nhất bộ ba số thực cần tìm theo yêu cầu đề bài: bộ $$(x, y, z)$$ được nêu ở $$(5)$$.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, đều là lời giải sai, do người giải bài đã *ngộ nhận* rằng, không mất tính tổng quát, có thể giả sử $$x \le y \le z$$.

*Nguyễn Khắc Minh*

## P765. (Mức B)

Cho số nguyên dương $$n$$. Gọi $$A$$ là tích tất cả các số nguyên dương không vượt quá $$2n + 1$$, $$B$$ là tích tất cả các số nguyên dương lẻ không vượt quá $$2n + 1$$, và $$C$$ là tích tất cả các số nguyên dương chẵn không vượt quá $$2n$$. Chứng minh rằng,

$$4A + (B - C - 1)^2$$

không là số chính phương.

### Lời giải *(dựa theo ý giải của bạn Đỗ Duy Quang, lớp 12T1, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp)*

Đặt $$S = 4A + (B - C - 1)^2$$. Do $$A, B, C \in \mathbb{N}^*$$ (vì mỗi số đều là tích của các số nguyên dương), nên $$S$$ là một số nguyên dương.

Từ giả thiết của bài ra, hiển nhiên có $$A = BC$$. Do đó

$$\begin{aligned}
S &= 4BC + (B - C - 1)^2 \\
&= (B + C)^2 - 2(B - C) + 1 \qquad (1) \\
&= (B + C)^2 - 2(B + C) + 1 + 4C \\
&> (B + C - 1)^2 \quad (\text{do } C > 0). \qquad (2)
\end{aligned}$$

Theo giả thiết của bài ra, ta có:

$$B = 3 \cdot 5 \cdots (2n + 1) > 2 \cdot 4 \cdots 2n = C.$$

Từ đó, do $$B, C \in \mathbb{N}^*$$ nên $$B - C \ge 1$$. Vì vậy, từ $$(1)$$ ta được:

$$S \le (B + C)^2 - 2 \cdot 1 + 1 < (B + C)^2. \qquad (3)$$

$$(2)$$ và $$(3)$$ cho thấy, số nguyên dương $$S$$ nằm giữa hai số chính phương liên tiếp. Vì thế, $$S$$ không là số chính phương. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Lời giải trên cho thấy, bài đã ra là một trường hợp đặc biệt của kết quả sau: *"Nếu $$x, y$$ là các số nguyên dương, thỏa mãn $$x > y$$, thì $$4xy + (x - y - 1)^2$$ không là số chính phương."*
2. Lời giải của bạn *Đỗ Duy Quang* là lời giải duy nhất Tạp chí đã nhận được từ bạn đọc.

*Lưu Thị Thanh Hà*

## P766. (Mức B)

Cho $$a, b, c$$ là các số dương. Chứng minh rằng

$$\frac{a^2}{a^2 + 3ab + 2b^2} + \frac{b^2}{b^2 + 3bc + 2c^2} + \frac{c^2}{c^2 + 3ca + 2a^2} \ge \frac{1}{2}.$$

### Lời giải *(của người chấm bài)*

Ký hiệu $$A$$ là vế trái của bất đẳng thức cần chứng minh theo yêu cầu đề bài. Đặt

$$B = \frac{a}{a + 2b} + \frac{b}{b + 2c} + \frac{c}{c + 2a}.$$

Do $$a, b, c \neq 0$$ (theo giả thiết) nên theo bất đẳng thức Cauchy–Schwarz:

$$B = \frac{a^2}{a^2 + 2ab} + \frac{b^2}{b^2 + 2bc} + \frac{c^2}{c^2 + 2ca} \ge \frac{(a + b + c)^2}{a^2 + b^2 + c^2 + 2(ab + bc + ca)} = 1.$$

Do $$a, b, c > 0$$ (giả thiết), nên

$$\begin{aligned}
A &= \frac{a^2}{(a + b)(a + 2b)} + \frac{b^2}{(b + c)(b + 2c)} + \frac{c^2}{(c + a)(c + 2a)} \\
&= \frac{\left(\frac{a}{a + 2b}\right)^2}{\frac{a + b}{a + 2b}} + \frac{\left(\frac{b}{b + 2c}\right)^2}{\frac{b + c}{b + 2c}} + \frac{\left(\frac{c}{c + 2a}\right)^2}{\frac{c + a}{c + 2a}} \\
&\ge \frac{B^2}{\frac{a + b}{a + 2b} + \frac{b + c}{b + 2c} + \frac{c + a}{c + 2a}} \quad \text{(theo bất đẳng thức Cauchy–Schwarz)} \\
&= \frac{2B^2}{B + 3} \ge \frac{2B^2}{4B} = \frac{1}{2} \quad (\text{do } B \ge 1).
\end{aligned}$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Từ lời giải trên, dễ thấy, dấu "$$=$$" ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c$$.
2. Có nhiều hướng tiếp cận để chứng minh bất đẳng thức của đề bài. Các hướng được sử dụng nhiều trong các lời giải Tạp chí đã nhận được từ bạn đọc, là:
   - Đưa về bất đẳng thức $$\frac{x^2}{x^2 + 3x + 2} + \frac{y^2}{y^2 + 3y + 2} + \frac{z^2}{z^2 + 3z + 2} \ge \frac{1}{2}$$ bằng cách đặt $$x = \frac{a}{b}, y = \frac{b}{c}, z = \frac{c}{a}$$;
   - Sử dụng các bất đẳng thức $$\frac{a^2}{a^2 + ab + b^2} + \frac{b^2}{b^2 + bc + c^2} + \frac{c^2}{c^2 + ca + a^2} \ge 1$$ ($$\forall a, b, c > 0$$) và $$\frac{x^2}{x^2 + 3xy + 2y^2} \ge \frac{7}{12} \cdot \frac{x^2}{x^2 + xy + y^2} - \frac{1}{36}$$ ($$\forall x, y > 0$$).
3. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã mắc lỗi sai kiến thức cơ bản về bất đẳng thức.
4. **Kết quả khái quát.** Với mọi số thực dương $$a, b, c$$ và với mọi số thực không âm $$k$$, ta có:

   $$\frac{a^2}{a^2 + kab + 2b^2} + \frac{b^2}{b^2 + kbc + 2c^2} + \frac{c^2}{c^2 + kca + 2a^2} \ge \frac{3}{k + 3}.$$

   Bạn đọc có thể chứng minh kết quả trên bằng cách sử dụng kết quả sau của Vasile Cirtoaje: *"Với mọi số thực $$a, b, c$$, ta đều có $$3(a^3b + b^3c + c^3a) \le (a^2 + b^2 + c^2)^2$$."*

*Võ Quốc Bá Cẩn*

## P767. (Mức A)

Cho $$x, y, z$$ là các số thực không âm, thỏa mãn $$x^2 + y^2 + z^2 = 3$$. Chứng minh rằng

$$3(x + y + z + xyz) \ge 4\sqrt{(x^2 + yz)(y^2 + zx)(z^2 + xy)}.$$

### Lời giải *(của người chấm bài)*

Trong phần trình bày dưới đây, cụm từ "trung bình cộng – trung bình nhân" được viết tắt là "tbc – tbn".

Không mất tính tổng quát, giả sử $$x \ge y \ge z$$. Khi đó, $$(y - z)(y - x) \le 0$$; do đó $$y^2 + zx \le y(z + x)$$. Suy ra

$$(x^2 + yz)(z^2 + xy) = zx(y^2 + zx) + y(z^3 + x^3) \le zxy(z + x) + y(z^3 + x^3) = y(z + x)(z^2 + x^2).$$

Vì thế

$$\begin{aligned}
4\sqrt{(x^2 + yz)(y^2 + zx)(z^2 + xy)} &\le 4\sqrt{(y^2 + zx)(x + z) \cdot y(x^2 + z^2)} \\
&\le 2\left((y^2 + zx)(x + z) + y(x^2 + z^2)\right) \quad \text{(theo bất đẳng thức tbc – tbn)} \\
&= 2\left(x^2(y + z) + y^2(z + x) + z^2(x + y)\right) \\
&\le \left(x^3 + y^3 + z^3 + 3xyz\right) + \left(x^2(y + z) + y^2(z + x) + z^2(x + y)\right) \\
&\quad \text{(theo bất đẳng thức Schur bậc ba)} \\
&= (x + y + z)(x^2 + y^2 + z^2) + 3xyz \\
&= 3(x + y + z + xyz) \quad (\text{do giả thiết } x^2 + y^2 + z^2 = 3).
\end{aligned}$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Trong Lời giải trên, ta đã sử dụng bất đẳng thức Schur bậc ba ở dạng: $$x^2(y + z) + y^2(z + x) + z^2(x + y) \le x^3 + y^3 + z^3 + 3xyz$$.
2. Dễ thấy, dấu "$$=$$" ở bất đẳng thức của đề bài xảy ra khi và chỉ khi hai trong ba số $$x, y, z$$ bằng $$\frac{\sqrt{6}}{2}$$, và số còn lại bằng $$0$$.
3. Ngoài cách đã trình bày ở Lời giải trên, còn có thể chứng minh bất đẳng thức $$4\sqrt{(x^2 + yz)(y^2 + zx)(z^2 + xy)} \le 2\left((y^2 + zx)(x + z) + y(x^2 + z^2)\right)$$ bằng cách sử dụng đồng nhất thức $$(x^2 + yz)(y^2 + zx)(z^2 + xy) = (x^2y + y^2z + z^2x)(xy^2 + yz^2 + zx^2) - x^2y^2z^2$$ và bất đẳng thức trung bình cộng – trung bình nhân.
4. Bài đã ra là một bài toán khó. Hầu hết các lời giải Tạp chí đã nhận được từ bạn đọc đều khá cồng kềnh, có nhiều tính toán phức tạp.
5. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã mắc lỗi sai kiến thức cơ bản về bất đẳng thức.

*Võ Quốc Bá Cẩn*

## P768. (Mức A)

Cho $$a$$ là một số nguyên dương lẻ và không là số chính phương. Chứng minh rằng

$$[m(a + \sqrt{a})] \neq [n(a - \sqrt{a})]$$

với mọi số nguyên dương $$m, n$$.

### Lời giải *(dựa theo Đáp án của BBT Tạp chí)*

Giả sử, ngược lại, tồn tại các số nguyên dương $$m, n$$, sao cho

$$[m(a + \sqrt{a})] = [n(a - \sqrt{a})]. \qquad (1)$$

Đặt $$N = [m(a + \sqrt{a})]$$. Do $$a$$ là số nguyên dương không chính phương (giả thiết), nên $$m(a + \sqrt{a})$$ và $$n(a - \sqrt{a})$$ là các số vô tỷ. Vì thế

$$N < m(a + \sqrt{a}) < N + 1;$$

và do $$(1)$$ nên

$$N < n(a - \sqrt{a}) < N + 1.$$

Suy ra

$$\frac{N}{a + \sqrt{a}} < m < \frac{N + 1}{a + \sqrt{a}}, \qquad (2)$$

$$\frac{N}{a - \sqrt{a}} < n < \frac{N + 1}{a - \sqrt{a}}. \qquad (3)$$

Cộng các bất đẳng thức kép $$(2)$$ và $$(3)$$, vế theo vế, ta được:

$$\frac{2N}{a - 1} < m + n < \frac{2(N + 1)}{a - 1};$$

suy ra

$$N < \frac{a - 1}{2} \cdot (m + n) < N + 1,$$

là điều vô lý, do với $$a$$ là số nguyên dương lẻ không chính phương, $$\frac{a - 1}{2} \cdot (m + n)$$ là một số nguyên dương. Điều vô lý nhận được ở trên cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Bài đã ra là một trường hợp đặc biệt của kết quả kinh điển sau: *"Nếu $$\alpha, \beta$$ là các số vô tỷ dương, có tổng nghịch đảo bằng $$1$$ (tức $$\frac{1}{\alpha} + \frac{1}{\beta} = 1$$), thì với mọi $$m, n \in \mathbb{N}^*$$, $$[m\alpha] \neq [n\beta]$$."* Cụ thể, chọn $$\alpha = \frac{2\sqrt{a}}{\sqrt{a} - 1}$$ và $$\beta = \frac{2\sqrt{a}}{\sqrt{a} + 1}$$ với $$a$$ là số nguyên dương lẻ không chính phương.
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã *ngộ nhận* rằng, với $$x, y$$ là các số vô tỷ dương, nếu $$[x] = [y]$$ thì $$x = y$$.

*Lưu Thị Thanh Hà*

## P769. (Mức A)

Cho tam giác không cân $$ABC$$ nội tiếp đường tròn $$(O)$$. Trên tiếp tuyến tại $$A$$ của $$(O)$$, lấy điểm $$K$$ tùy ý, khác $$A$$. Một đường thẳng $$\Delta$$, đi qua $$K$$, cắt các đường thẳng $$BC, CA, AB$$, tương ứng, tại $$D, E, F$$. Chứng minh rằng, tâm đẳng phương của đường tròn đường kính $$EF$$, đường tròn đường kính $$DK$$ và đường tròn $$(O)$$ nằm trên đường thẳng $$\Delta$$.

### Lời giải *(dựa theo lời giải của bạn Vương Khánh Toàn, lớp 11A1 Toán, trường THPT chuyên Tự nhiên, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội)*

Gọi $$I, J$$, tương ứng, là trung điểm của $$EF, DK$$; ta có $$I, J$$ tương ứng là tâm đường tròn đường kính $$EF$$ và đường tròn đường kính $$DK$$. Ký hiệu $$(I), (J)$$ tương ứng là đường tròn đường kính $$EF$$, đường tròn đường kính $$DK$$. Theo bài ra, ta phải chứng minh tâm đẳng phương của ba đường tròn $$(I), (J), (O)$$ thuộc đường thẳng $$\Delta$$.

Vì bài ra đề cập đường tròn đường kính $$EF$$, nên ta hiểu $$E, F$$ phải là hai điểm phân biệt. Do đó, đường thẳng $$\Delta$$ phải không trùng với tiếp tuyến $$AK$$ của $$(O)$$. Vì vậy, chỉ có thể xảy ra hai trường hợp sau đối với vị trí của $$\Delta$$:

- **Trường hợp 1:** $$\Delta$$ đi qua tâm $$O$$ của $$(O)$$ (xem Hình 1).

![Hình 1 bài P769](/public/pi/tap8-so04/figures/fig05-p769-hinh1.svg)

*Hình 1.*

Trong trường hợp này, hiển nhiên, ba điểm $$I, J, O$$ thẳng hàng. Vì thế, ba đường tròn $$(I), (J), (O)$$ không có tâm đẳng phương.

- **Trường hợp 2:** $$\Delta$$ không đi qua $$O$$ và không trùng với $$AK$$.

Gọi $$M$$ là giao điểm thứ hai, khác $$A$$, của $$(O)$$ và đường tròn $$(AEF)$$.

![Hình 2 bài P769](/public/pi/tap8-so04/figures/fig06-p769-hinh2.svg)

*Hình 2.*

Ta có, $$M$$ là điểm Miquel của tứ giác toàn phần $$BCEFAD$$. Do đó, $$M$$ thuộc đường tròn $$(CDE)$$. Vì vậy

$$(MA; MD) \equiv (MA; MC) + (MC; MD) \equiv (AK; AC) + (EC; ED) \equiv (AK; ED) \equiv (KA; KD) \pmod{\pi}.$$

Suy ra, bốn điểm $$A, K, D, M$$ cùng thuộc một đường tròn. Xảy ra hai trường hợp sau:

- *Trường hợp 2.1:* $$AM \parallel \Delta$$ (xem Hình 3).

![Hình 3 bài P769](/public/pi/tap8-so04/figures/fig07-p769-hinh3.svg)

*Hình 3.*

Trong trường hợp này, do $$AMDK$$ và $$AMEF$$ là các tứ giác nội tiếp, nên chúng là các hình thang cân. Do đó, $$I, J$$ cùng thuộc đường trung trực của $$AM$$; suy ra, $$I \equiv J$$ và $$OI \perp \Delta$$. Vì thế, ba đường tròn $$(I), (J), (O)$$ không có tâm đẳng phương.

- *Trường hợp 2.2:* $$AM$$ cắt $$\Delta$$ (xem Hình 2).

Gọi $$T$$ là giao điểm của $$AM$$ và $$\Delta$$. Xét phương tích của $$T$$ đối với các đường tròn, ta có:

$$P_{T/(I)} = \overline{TE} \cdot \overline{TF} = P_{T/(AEF)} = \overline{TA} \cdot \overline{TM} = P_{T/(O)} = P_{T/(ADMK)} = \overline{TD} \cdot \overline{TK} = P_{T/(J)}.$$

Do đó, $$T$$ là tâm đẳng phương của ba đường tròn $$(I), (J), (O)$$. Từ đây, do $$T$$ thuộc $$\Delta$$ nên ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Lời giải trên cho thấy, để đảm bảo tính chuẩn xác của một bài toán, kết luận của bài ra nên được phát biểu là: *Chứng minh rằng, nếu đường tròn đường kính $$EF$$, đường tròn đường kính $$DK$$ và đường tròn $$(O)$$ có tâm đẳng phương thì tâm ấy nằm trên đường thẳng $$\Delta$$.*
2. Lời giải của bạn *Vương Khánh Toàn* là lời giải duy nhất, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, đề cập đầy đủ các trường hợp có thể xảy ra đối với vị trí của đường thẳng $$\Delta$$.

*Hạ Vũ Anh*

## P770. (Mức A)

Cho phép thực hiện việc đổi chỗ các số hạng trong một hoán vị, theo quy tắc: Mỗi lần, lấy ra khỏi hoán vị tám số hạng tùy ý của nó, rồi lại xếp tám số hạng đó vào tám vị trí mà chúng đã nằm, nhưng theo thứ tự ngược lại.

Hỏi, nhờ việc thực hiện liên tiếp một số hữu hạn lần phép đổi chỗ nói trên đối với hoán vị $$(1, 2, \dots, 2023)$$ của $$2023$$ số nguyên dương đầu tiên, ta có thể nhận được hoán vị $$(2023, 2022, \dots, 1)$$ hay không?

### Lời giải *(dựa theo ý giải của bạn Trần Minh Hoàng, lớp 11T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh)*

Gọi $$f$$ là phép đổi chỗ đã cho trong đề bài. Giả sử $$n$$ là một số nguyên dương lớn hơn $$1$$, và $$a = (a_1, a_2, \dots, a_n)$$ là một hoán vị của $$n$$ số thực đôi một khác nhau. Ta gọi cặp số hạng $$(a_i, a_j)$$ là một *nghịch thế* của hoán vị $$a$$, nếu $$i < j$$ và $$a_i > a_j$$.

Với $$i, j$$ là hai số khác nhau thuộc tập hợp $$\{1; 2; \dots; n\}$$, $$(a_i \leftrightarrow a_j)$$ ký hiệu việc hoán đổi vị trí của $$a_i, a_j$$ cho nhau trong hoán vị $$a$$.

Xét $$n \ge 8$$ và xét việc thực hiện phép đổi chỗ $$f$$. Giả sử $$a^*$$ là hoán vị nhận được ngay sau khi thực hiện phép đổi chỗ $$f$$ đối với hoán vị $$a$$; và giả sử ở lần thực hiện này, tám số hạng bị thay đổi vị trí là $$a_{i_1}, a_{i_2}, \dots, a_{i_8}$$, $$1 \le i_1 < i_2 < \dots < i_8 \le n$$. Khi đó, có thể coi $$a^*$$ là hoán vị nhận được từ $$a$$ bằng cách thực hiện liên tiếp, lần lượt bốn phép đổi chỗ sau đối với $$a$$:

$$(a_{i_1} \leftrightarrow a_{i_8}), \quad (a_{i_2} \leftrightarrow a_{i_7}), \quad (a_{i_3} \leftrightarrow a_{i_6}), \quad (a_{i_4} \leftrightarrow a_{i_5}). \qquad (1)$$

Tiếp theo, xét việc thực hiện phép đổi chỗ $$(a_i \leftrightarrow a_j)$$, $$1 \le i < j \le n$$, đối với hoán vị $$a$$. Dễ thấy, hoán vị $$a'$$ thu được chính là hoán vị nhận được từ $$a$$ bằng cách thực hiện liên tiếp, lần lượt $$2(j - i) - 1$$ phép đổi chỗ hai số hạng đứng cạnh nhau:

$$(a_i \leftrightarrow a_{i+1}), \dots, (a_i \leftrightarrow a_{j-1}), (a_i \leftrightarrow a_j), (a_j \leftrightarrow a_{j-1}), \dots, (a_j \leftrightarrow a_{i+1}).$$

Như vậy, mỗi phép đổi chỗ hai số hạng tùy ý tương đương với một số lẻ lần hoán đổi hai số hạng đứng cạnh nhau. $$\qquad (2)$$

Từ $$(1)$$ và $$(2)$$, do tổng của bốn số lẻ là một số chẵn, suy ra hoán vị thu được sau khi thực hiện phép đổi chỗ $$f$$ tương đương với một số chẵn lần hoán đổi hai số hạng đứng cạnh nhau. $$\qquad (3)$$

Dễ thấy, khi hoán đổi vị trí của hai số hạng đứng cạnh nhau, số nghịch thế của hoán vị tăng $$1$$ hoặc giảm $$1$$. Vì thế, từ $$(3)$$ suy ra sau khi thực hiện liên tiếp một số hữu hạn lần phép đổi chỗ $$f$$ đối với hoán vị $$a$$, số nghịch thế $$S'$$ của hoán vị thu được có cùng tính chẵn lẻ với số nghịch thế $$S$$ của hoán vị $$a$$:

$$S \equiv S' \pmod{2}.$$

Do hoán vị $$(1, 2, \dots, 2023)$$ và hoán vị $$(2023, 2022, \dots, 1)$$ tương ứng có số nghịch thế bằng $$0$$ và $$C_{2023}^2$$, nên nếu có thể chuyển đổi từ hoán vị này sang hoán vị kia thì phải có

$$0 \equiv C_{2023}^2 \pmod{2}. \qquad (4)$$

Tuy nhiên, $$(4)$$ là điều không thể có, do $$C_{2023}^2 = 1011 \cdot 2023 \equiv 1 \pmod{2}$$. Vì vậy, *không thể* nhận được hoán vị $$(2023, 2022, \dots, 1)$$ nhờ việc thực hiện liên tiếp một số hữu hạn lần phép đổi chỗ đã cho đối với hoán vị $$(1, 2, \dots, 2023)$$.

**Bình luận và Nhận xét**

1. Từ Lời giải trên dễ thấy, kết quả của bài ra không thay đổi nếu trong giả thiết thay đồng thời $$2023$$ bởi $$4n + 3$$ ($$n \in \mathbb{N}^*$$) và $$8$$ bởi $$2^k$$ với $$k$$ là số nguyên dương tùy ý lớn hơn $$1$$ và không vượt quá $$[\log_2(4n + 3)]$$.
2. Lời giải của bạn *Trần Minh Hoàng* là lời giải duy nhất Tạp chí nhận được từ bạn đọc.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

**KHỐI THCS**

- Trường **THCS Nguyễn Thái Bình**, Tp. Cà Mau, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P761, P763).
- Trường **THCS Phạm Văn Đồng**, Thị trấn Eatling, huyện Cư Jut, tỉnh Đăk Nông: *Nguyễn Huy Gia Bảo* (lớp 9A6; P766).
- Trường **THCS Ngô Quyền**, Tp. Hải Phòng: *Bùi Hoàng Nam* (lớp 9A10; P762, P766).
- Trường **THCS Lê Quý Đôn**, Quận 3, Tp. Hồ Chí Minh: *Nguyễn Chánh Thiện* (lớp 9/12; P766).

**KHỐI THPT**

- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Điện Biên: *Nguyễn Ngọc Diệp* (lớp 10A1; P762).
- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Phạm Tiến Đạt* (lớp 10T1; P762, P766), *Đỗ Duy Quang* (lớp 12T1; P761, P762, P765, P766).
- Trường **THPT chuyên Hà Tĩnh**, tỉnh Hà Tĩnh: *Trần Minh Hoàng* (lớp 11 Toán 1; P767, P768, P770).
- Trường **THPT Hà Đông**, tỉnh Hải Dương: *Phạm Văn Đăng* (lớp 11A; P766).
- Trường **THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Lê Đức Phát* (lớp 11T2; P762).
- Trường **THPT chuyên Lương Văn Chánh**, tỉnh Phú Yên: *Nguyễn Tấn Nguyên Chương* (lớp 11 Toán 1; P766), *Huỳnh Trần Gia Huy* (lớp 10 Toán 1; P767), *Lê Phi Truyền* (lớp 10 Toán 1; P767).
- Trường **THPT chuyên Tự nhiên**, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 11A1 Toán; P767, P769).
