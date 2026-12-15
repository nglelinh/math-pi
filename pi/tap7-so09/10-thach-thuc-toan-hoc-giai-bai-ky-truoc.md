---
layout: pi_article
issue_slug: "tap7-so09"
volume: 7
issue: "9"
year: 2023
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P678, P701–P710)"
pages: "36–48"
lang: vi
permalink: /pi/tap7-so09/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P678

**Đề bài.** Trong mặt phẳng, cho hai điểm $$I, J$$ cố định thoả mãn $$IJ = 8$$. Gọi $$(S)$$ là tập hợp các điểm $$M$$ sao cho ít nhất một trong hai đoạn thẳng $$MI, MJ$$ có độ dài không vượt quá $$7$$. Với $$A, B, C$$ là ba điểm không thẳng hàng thuộc $$(S)$$, chu vi tam giác $$ABC$$ lớn nhất là bao nhiêu?

*Bài toán P678 được thầy Trần Quốc Luật, trường THPT chuyên Lê Hồng Phong, Tp. Hồ Chí Minh, đề xuất trong số báo 1–2 năm 2023. Đây là một bài toán khó và thực tế là Tạp chí chỉ nhận được duy nhất một lời giải từ phía bạn đọc. Trong số này, chúng tôi giới thiệu với bạn đọc hai lời giải với hai hướng tiếp cận khác nhau.*

### Lời giải 1

Trước tiên ta có các nhận xét sau:

- *Nhận xét 1.* Tập hợp $$(S)$$ là tập hợp các điểm nằm trong hoặc nằm trên một trong hai đường tròn $$(I; 7)$$ hoặc $$(J; 7)$$. Gọi $$M, N$$ là giao điểm của hai đường tròn này. Khi đó, biên $$\partial S$$ của $$S$$ là hợp của $$\partial S_1$$ và $$\partial S_2$$, trong đó $$\partial S_1$$ là cung lớn $$MN$$ của $$(I)$$ và $$\partial S_2$$ là cung lớn $$MN$$ của $$(J)$$. Ký hiệu $$P_{XYZ}$$ là chu vi tam giác $$XYZ$$.
- *Nhận xét 2.* Đối với tam giác $$ABC$$ bất kỳ, nếu $$A'$$ nằm trên tia $$BA$$ và nằm ngoài đoạn $$BA$$ thì $$P_{A'BC} > P_{ABC}$$.

Trước tiên ta rút gọn về trường hợp tam giác có ba đỉnh nằm trên biên của $$S$$. Xét tam giác $$ABC$$ với $$A, B, C$$ là ba điểm thuộc $$(S)$$. Giả sử tam giác $$ABC$$ có một đỉnh nằm hoàn toàn bên trong $$S$$, chẳng hạn $$A \in S \setminus \partial S$$. Tia $$BA$$ cắt $$\partial S$$ tại không quá $$4$$ điểm (thực ra là $$3$$); gọi $$A'$$ là giao điểm có khoảng cách tới $$B$$ là lớn nhất (nếu có nhiều hơn $$1$$ giao điểm). Ta có $$A'$$ nằm ngoài đoạn thẳng $$BA$$, vì thế theo nhận xét 2 thì $$P_{A'BC} > P_{ABC}$$. Tiếp tục lập luận như vậy với $$B$$ nếu $$B \notin \partial S$$ (cho tam giác $$A'BC$$), rồi với $$C$$ nếu $$C \notin \partial S$$. Các suy luận trên cho thấy nếu một trong $$3$$ đỉnh $$A, B, C$$ không nằm trên biên của $$S$$ thì ta có thể tìm được một tam giác mới (có các đỉnh thuộc $$\partial S$$) có chu vi lớn hơn chu vi tam giác $$ABC$$.

Bây giờ, xét trường hợp tam giác $$ABC$$ có các đỉnh thuộc $$\partial S$$. Do $$\partial S = \partial S_1 \cup \partial S_2$$ nên có $$2$$ trường hợp xảy ra:

**Trường hợp 1.** Có $$2$$ đỉnh nằm trên một cung và đỉnh thứ $$3$$ nằm trên cung còn lại. Không giảm tổng quát, giả sử $$A$$ thuộc $$\partial S_1$$ và $$B, C$$ thuộc $$\partial S_2$$.

Đặt $$2\alpha = (\overrightarrow{JC}, \overrightarrow{JB})$$, $$2\beta = (\overrightarrow{JA}, \overrightarrow{JC})$$, $$2\gamma = (\overrightarrow{JB}, \overrightarrow{JA})$$. Như vậy, $$2\alpha + 2\beta + 2\gamma \equiv 0 \pmod{2\pi}$$, hay $$\alpha + \beta + \gamma \equiv 0 \pmod{\pi}$$. Đặt $$t = AJ$$. Như vậy, $$t > 0$$ và

$$t \le AI + JI = 15.$$

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig25-p678-sol1.svg" alt="Hai đường tròn (I;7), (J;7) và tam giác ABC trong lời giải 1 bài P678" />
</figure>

Theo định lý cosin (hoặc đơn giản sử dụng véc tơ: $$AB^2 = (\overrightarrow{JA} - \overrightarrow{JB})^2$$), ta có

$$AB^2 = t^2 + 7^2 - 14t\cos 2\gamma, \qquad AC^2 = t^2 + 7^2 - 14t\cos 2\beta.$$

Suy ra

$$\begin{aligned}
AB^2 + AC^2 &= 2t^2 + 98 - 14t(\cos 2\gamma + \cos 2\beta) \\
&= 2t^2 + 98 - 28t\cos(\beta + \gamma)\cos(\beta - \gamma) \\
&= 2t^2 + 98 \pm 28t\cos\alpha\cos(\beta - \gamma) \\
&\le 2 \cdot 15^2 + 98 + 28 \cdot 15\lvert\cos\alpha\rvert \\
&= 548 + 420\lvert\cos\alpha\rvert.
\end{aligned}$$

Từ đó, theo bất đẳng thức Cauchy–Schwarz,

$$AB + AC \le \sqrt{2(AB^2 + AC^2)} = 2\sqrt{274 + 210\lvert\cos\alpha\rvert}.$$

Lại có, vẫn theo định lý cosin,

$$BC^2 = 7^2 + 7^2 - 2 \cdot 7 \cdot 7\cos 2\alpha = 2 \cdot 7^2 - 2 \cdot 7^2(1 - 2\sin^2\alpha) = 4 \cdot 7^2 \cdot \sin^2\alpha.$$

Do đó $$BC = 14\lvert\sin\alpha\rvert$$. Vậy,

$$P_{ABC} \le 14\lvert\sin\alpha\rvert + 2\sqrt{274 + 210\lvert\cos\alpha\rvert}.$$

Đặt $$r = \lvert\cos\alpha\rvert$$ thì $$P_{ABC} \le g(r)$$, trong đó

$$g(r) = 14\sqrt{1 - r^2} + 2\sqrt{274 + 210r}.$$

Ta sẽ tìm giá trị lớn nhất của hàm số $$g(r)$$ trên $$[0; 1]$$. Đây là một hàm số liên tục, có đạo hàm trên $$(0, 1)$$. Ta có

$$g'(r) = -\frac{14r}{\sqrt{1 - r^2}} + \frac{210}{\sqrt{274 + 210r}}.$$

Từ đó, $$g'(r) = 0$$ khi và chỉ khi $$14r\sqrt{274 + 210r} = 210\sqrt{1 - r^2}$$, hay tương đương $$r\sqrt{274 + 210r} = 15\sqrt{1 - r^2}$$. Bình phương hai vế và chuyển vế, ta thu được

$$210r^3 + 499r^2 - 225 = 0 \iff (5r - 3)(6r + 5)(7r + 15) = 0.$$

Điều này có nghĩa là $$r_0 = \frac{3}{5}$$ là điểm duy nhất trong khoảng $$(0, 1)$$ mà ở đó đạo hàm của $$g$$ triệt tiêu. Cuối cùng, nhận xét rằng $$g(0) = 14 + 2\sqrt{274}$$, $$g\!\left(\frac{3}{5}\right) = \frac{256}{5}$$, $$g(1) = 44$$ nên giá trị lớn nhất của $$g$$ trên $$[0; 1]$$ bằng $$\frac{256}{5}$$, đạt được tại $$r = \frac{3}{5}$$.

Từ đó suy ra $$P_{ABC} \le \frac{256}{5}$$. Dấu "$$=$$" đạt được khi $$ABC$$ là tam giác cân, với $$A$$ là giao điểm của $$IJ$$ và $$(I)$$ sao cho $$I$$ nằm giữa $$A$$ và $$J$$; và $$B, C$$ là các giao điểm với $$(J)$$ của đường tròn tâm $$A$$, bán kính $$\sqrt{274 + 210 \cdot \frac{3}{5}} = 20$$.

**Trường hợp 2.** Cả ba điểm $$A, B, C$$ cùng nằm trên một đường tròn, chẳng hạn là đường tròn $$(I; 7)$$. Lúc này,

$$P_{ABC} = 2 \cdot 7 \cdot (\sin A + \sin B + \sin C) \le 6 \cdot 7 = 42 < \frac{256}{5}.$$

Từ các lập luận trên, ta suy ra tam giác $$ABC$$ có chu vi lớn nhất là $$\frac{256}{5}$$.

### Lời giải 2 *(của bạn Trần Minh Hoàng, học sinh lớp 10, trường THPT chuyên Hà Tĩnh)*

Ta sử dụng hai bổ đề sau:

**Bổ đề 1.** Cho elíp $$(E)$$ có hai tiêu điểm $$F_1, F_2$$. Lấy điểm $$M$$ bất kỳ nằm trên $$(E)$$ và điểm $$N$$ bất kỳ nằm ngoài elíp này. Khi đó $$MF_1 + MF_2 < NF_1 + NF_2$$.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig26-p678-lemma1.svg" alt="Bổ đề 1 về điểm nằm ngoài elíp (E)" />
</figure>

*Chứng minh.* Đoạn thẳng $$NF_1$$ có một đầu mút nằm bên trong và một đầu mút nằm bên ngoài elíp, do đó cắt $$(E)$$ tại một điểm nào đó, ký hiệu là $$U$$. Rõ ràng $$N$$ không thể thuộc đoạn thẳng $$UF_2$$. Do đó, ta có

$$MF_1 + MF_2 = UF_1 + UF_2 < UF_1 + UN + NF_2 = NF_1 + NF_2.$$

**Bổ đề 2.** Cho elíp $$(E)$$ có hai tiêu điểm $$F_1, F_2$$ và điểm $$M$$ bất kỳ thuộc $$(E)$$. Khi đó phân giác ngoài của $$\angle F_1MF_2$$ tiếp xúc với $$(E)$$.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig27-p678-lemma2.svg" alt="Bổ đề 2 về tiếp tuyến của elíp (E)" />
</figure>

*Chứng minh.* Giả sử phân giác ngoài của $$\angle F_1MF_2$$ cắt $$(E)$$ tại điểm $$N$$ khác $$M$$. Lấy $$F_3$$ đối xứng với $$F_1$$ qua $$MN$$. Thế thì $$F_3, M, F_2$$ thẳng hàng. Do $$N \not\equiv M$$ nên $$N \notin F_2F_3$$, theo bất đẳng thức tam giác ta có:

$$NF_1 + NF_2 = NF_3 + NF_2 > F_3F_2 = MF_3 + MF_2 = MF_1 + MF_2.$$

Điều này là vô lý do $$M, N$$ đều thuộc $$(E)$$. Do đó giả sử trên là sai, hay ta có phân giác ngoài của $$\angle F_1MF_2$$ tiếp xúc với $$(E)$$.

*Quay trở lại bài toán:*

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig28-p678-sol2.svg" alt="Vị trí cực đại của tam giác ABC trong lời giải 2 bài P678" />
</figure>

Dễ thấy $$(S)$$ là hợp của hai hình tròn $$(I; 7)$$ và $$(J; 7)$$ (bao gồm cả phần bên trong lẫn biên, là đường tròn tương ứng; để cho tiện ta sẽ ký hiệu $$(I)$$ cho cả hình tròn và đường tròn tâm $$I$$ bán kính $$7$$). Vì chu vi tam giác $$ABC$$ luôn không vượt quá $$3$$ lần khoảng cách lớn nhất giữa hai điểm thuộc $$(S)$$, đồng thời hàm số $$P(X, Y, Z)$$ (chu vi tam giác $$XYZ$$) liên tục trên tập đóng và bị chặn $$(S) \times (S) \times (S)$$, nên tồn tại ba điểm $$A, B, C \in (S)$$ sao cho chu vi tam giác $$ABC$$ lớn nhất.

Gọi $$(E_a)$$ là elíp đi qua $$A$$ và nhận $$B, C$$ làm hai tiêu điểm. Các elíp $$(E_b), (E_c)$$ được định nghĩa tương tự. Ta chứng minh rằng mỗi elíp trong $$(E_a), (E_b), (E_c)$$ tiếp xúc với một trong hai đường tròn $$(I), (J)$$.

Xét điểm $$A$$. Không giảm tổng quát, giả sử $$A \in (I)$$. Nếu $$(E_a)$$ không tiếp xúc với $$(I)$$, kẻ tiếp tuyến $$d$$ của $$(E_a)$$ tại $$A$$; khi đó $$d$$ cắt $$(I)$$ tại ít nhất một điểm $$A'$$ khác $$A$$. Vì mọi điểm khác tiếp điểm trên tiếp tuyến đều nằm ngoài elíp, theo bổ đề 1 ta có $$A'B + A'C > AB + AC$$, suy ra $$P_{A'BC} > P_{ABC}$$, vô lý. Nói riêng, mỗi đỉnh của tam giác $$ABC$$ phải nằm trên biên của $$(S)$$.

Theo nguyên lý Dirichlet, hai trong ba đỉnh của tam giác $$ABC$$ nằm trên biên của cùng một đường tròn; giả sử $$A, B \in (I)$$. Khi đó $$(I)$$ tiếp xúc với $$(E_a)$$ và $$(E_b)$$ tương ứng tại $$A, B$$. Theo bổ đề 2, $$AI, BI$$ lần lượt là phân giác của $$\angle BAC, \angle CBA$$, suy ra $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$ và $$CI$$ là phân giác $$\angle ACB$$. Mà $$\angle IAB = \angle IBA$$ nên $$\angle CAB = \angle CBA$$, hay tam giác $$ABC$$ cân tại $$C$$.

Xét $$2$$ trường hợp:

- **Trường hợp 1:** $$C$$ nằm trên đường tròn $$(J)$$. Khi đó $$(E_c)$$ tiếp xúc với $$(J)$$ nên $$CJ$$ là phân giác $$\angle ACB$$, tức là $$C$$ nằm trên đường thẳng $$JI$$. Vì $$C$$ nằm trên biên của $$(S)$$ nên $$C$$ nằm trên tia đối của tia $$JI$$. Gọi $$H$$ là giao điểm của $$CI$$ và $$AB$$, đặt $$x = IH > 0$$. Ta có $$CI = CJ + IJ = 15$$ nên $$CH = 15 + x$$. Suy ra

  $$AH^2 = AI^2 - IH^2 = 49 - x^2, \qquad AC^2 = AH^2 + CH^2 = 49 - x^2 + (15 + x)^2 = 274 + 30x.$$

  Mặt khác, vì $$AI$$ là phân giác $$\angle BAC$$ nên $$\frac{AH}{AC} = \frac{IH}{IC}$$, dẫn đến

  $$\frac{49 - x^2}{274 + 30x} = \frac{x^2}{225} \iff 30x^3 + 499x^2 - 11025 = 0 \iff (6x + 35)(5x - 21)(x + 15) = 0,$$

  dẫn đến $$x = \frac{21}{5}$$. Từ đây tính được $$AH^2 = 49 - x^2 = \frac{784}{25} \implies AB = 2AH = \frac{56}{5}$$ và $$AC^2 = 274 + 30 \cdot \frac{21}{5} = 400 \implies AC = BC = 20$$. Do đó

  $$P_{ABC} = \frac{56}{5} + 20 + 20 = \frac{256}{5}.$$

- **Trường hợp 2:** $$C$$ nằm trên đường tròn $$(I)$$. Khi đó $$ABC$$ nội tiếp $$(I; 7)$$ nên

  $$BC + CA + AB \le 3\sqrt{3} \cdot 7 = 21\sqrt{3} < \frac{256}{5}.$$

So sánh hai trường hợp, chu vi tam giác $$ABC$$ lớn nhất bằng $$\frac{256}{5}$$, đạt được trong trường hợp 1.

**Bình luận.** Ở lời giải đầu tiên, ta cũng có thể tránh lượng giác: giả sử $$B, C \in (I)$$ và $$A \in (J)$$, gọi $$M$$ là trung điểm $$BC$$ và đặt $$x = IM \in [0, 7]$$. Theo công thức đường trung tuyến,

$$2(AB^2 + AC^2) = 4(AM^2 + BM^2) \le 4\left((IM + JI + AJ)^2 + BM^2\right) = 4\left((x + 15)^2 + 7^2 - x^2\right) = 4(30x + 274).$$

Suy ra $$BC + CA + AB \le BC + \sqrt{2(AB^2 + AC^2)} = 2\left(\sqrt{49 - x^2} + \sqrt{30x + 274}\right)$$. Khảo sát hàm $$f(x)$$ trên $$[0, 7]$$ thu được giá trị lớn nhất là $$f\!\left(\frac{21}{5}\right) = \frac{256}{5}$$.

*Nhóm TTTH*

---

## P701 *(Mức $$B$$)*

**Đề bài.** Một chiếc hộp đựng một số viên bi, gồm bi xanh và bi đỏ. Biết rằng, số bi đỏ ít hơn số bi xanh; tổng của số bi xanh và hai lần số bi đỏ lớn hơn $$24$$; tổng của số bi đỏ và hai lần số bi xanh nhỏ hơn $$28$$. Hỏi, trong hộp có bao nhiêu viên bi xanh và bao nhiêu viên bi đỏ?

**Lời giải** *(của người chấm bài)*. Gọi $$x$$ và $$y$$, tương ứng, là số bi xanh và số bi đỏ có trong hộp. Theo giả thiết, $$x, y \in \mathbb{N}^*$$ thỏa mãn đồng thời:

$$y < x, \qquad (1)$$
$$x + 2y > 24, \qquad (2)$$
$$2x + y < 28. \qquad (3)$$

Từ $$(1)$$ và $$(2)$$, ta có $$24 < x + 2y < x + 2x = 3x$$, suy ra $$x > 8$$. Mà $$x \in \mathbb{N}^*$$ nên $$x \ge 9$$ $$(4)$$.

Từ $$(2)$$ và $$(3)$$, ta có

$$12 - \frac{x}{2} < y < 28 - 2x, \qquad (5)$$

suy ra $$3x < 32$$. Mà $$x \in \mathbb{N}^*$$ nên $$x \le 10$$ $$(6)$$.

Từ $$(4)$$ và $$(6)$$, ta được $$x \in \{9; 10\}$$.
- Với $$x = 9$$, từ $$(5)$$ được $$7{,}5 < y < 10$$. Do $$y \in \mathbb{N}^*$$ và $$y < x = 9$$ nên $$y = 8$$.
- Với $$x = 10$$, từ $$(5)$$ được $$7 < y < 8$$, vô lý (do $$y \in \mathbb{N}^*$$).

Ngược lại, bằng kiểm tra trực tiếp, cặp $$x = 9, y = 8$$ thỏa mãn tất cả các điều kiện $$(1), (2), (3)$$. Vậy, trong hộp có $$9$$ viên bi xanh và $$8$$ viên bi đỏ.

**Bình luận và Nhận xét.** Bài đã ra là một bài toán đơn giản. Tuy nhiên, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc có một lời giải sai do nhầm lẫn sơ đẳng trong tính toán; một số lời giải khác không được chấp nhận là hoàn chỉnh do không thử lại các giá trị $$x, y$$ mặc dù phép suy luận chỉ là phép "suy ra".

*Lê Huy*

---

## P702 *(Mức $$B$$)*

**Đề bài.** Xét các số nguyên dương $$a, b, n$$, với $$a < n$$. Chứng minh rằng, nếu $$\frac{an^2 + 1}{bn + 1}$$ là một số nguyên thì $$b = an$$.

**Lời giải** *(dựa theo lời giải của bạn Lương Hữu Bách, lớp 9A1, trường THCS Nguyễn Trãi, Tp. Sơn La, tỉnh Sơn La)*.

Giả sử $$\frac{an^2 + 1}{bn + 1}$$ là một số nguyên. Khi đó $$bn + 1 \mid an^2 + 1$$; do đó

$$bn + 1 \mid b(an^2 + 1) = an(bn + 1) - (an - b)$$

và

$$bn + 1 \mid b^2(an^2 + 1) = a(b^2n^2 - 1) + (a + b^2).$$

Suy ra

$$bn + 1 \mid an - b \qquad (1)$$

và

$$bn + 1 \mid a + b^2. \qquad (2)$$

Do $$a, n \in \mathbb{N}^*$$ và $$a < n$$ nên $$n \ge a + 1$$. Với lưu ý $$a + b^2 > 0$$, từ $$(2)$$ ta có:

$$a + b^2 \ge bn + 1 \ge b(a + 1) + 1 > ab + b.$$

Suy ra $$a - ab + b^2 - b > 0$$, hay $$(b - 1)(b - a) > 0$$. Do $$b \ge 1$$ nên $$b > 1$$, suy ra $$a < b$$. Vì vậy

$$-(bn + 1) < -b < an - b < bn + 1. \qquad (3)$$

Từ $$(1)$$ và $$(3)$$, suy ra $$an - b = 0$$, hay $$an = b$$, là điều phải chứng minh.

**Bình luận và Nhận xét.** Tất cả các lời giải mà Tạp chí đã nhận được từ bạn đọc đều là lời giải hoàn chỉnh.

*Lưu Thị Thanh Hà*

---

## P703 *(Mức $$B$$)*

**Đề bài.** Cho hình vuông $$ABCD$$ có tâm là $$O$$. Gọi $$E$$ là trung điểm của $$BC$$ và $$I$$ là hình chiếu vuông góc của $$B$$ trên $$AE$$. Chứng minh rằng, phân giác của góc $$IDC$$ đi qua trung điểm của $$OC$$.

**Lời giải** *(của người chấm bài)*.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig29-p703-square.svg" alt="Hình vuông ABCD trong lời giải bài P703" />
</figure>

Gọi $$F$$ là giao điểm của đường thẳng $$BI$$ và cạnh $$CD$$; $$J$$ là trung điểm của $$OC$$. Xét hai tam giác vuông $$ABE$$ và $$BCF$$, ta có $$AB = BC$$ và $$\angle BAE = 90^\circ - \angle BEA = \angle CBF$$ (do $$BI \perp AE$$). Do đó $$\triangle ABE = \triangle BCF$$, suy ra

$$CF = BE = \frac{1}{2}BC = \frac{1}{2}CD.$$

Vì thế $$F$$ là trung điểm cạnh $$CD$$, suy ra tứ giác $$OECF$$ là một hình vuông. Do đó

$$\angle EIF = 90^\circ = \angle EOF = \angle ECF.$$

Vì vậy năm điểm $$E, I, O, F, C$$ cùng nằm trên đường tròn đường kính $$EF$$, hay đường tròn đường kính $$OC$$ (do $$OC = EF$$). Suy ra $$J$$ thuộc trung trực của $$IC$$ $$(1)$$.

Tiếp theo, do $$ABCD$$ là hình vuông và $$E$$ là trung điểm $$BC$$ nên tam giác $$AED$$ cân tại $$E$$ $$(2)$$, suy ra

$$\angle EAD = \angle ADE. \qquad (3)$$

Do tam giác $$ABE$$ vuông tại $$B$$ và $$BI \perp AE$$ nên $$AD^2 = AB^2 = AI \cdot AE$$, tức là

$$\frac{AI}{AD} = \frac{AD}{AE}. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, suy ra $$\triangle ADI \sim \triangle AED$$. Vì thế $$\frac{DA}{DI} = \frac{EA}{ED} = 1$$ (do $$(2)$$), suy ra $$DI = DA = DC$$. Do đó $$IDC$$ là tam giác cân tại $$D$$. Từ đây và $$(1)$$, suy ra $$DJ$$ là trung trực của $$IC$$, và vì thế $$DJ$$ cũng là phân giác của góc $$IDC$$. Ta có điều phải chứng minh.

**Bình luận và Nhận xét.** Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc có một lời giải tuy có ý giải đúng nhưng không hoàn chỉnh do xét phép quay nhưng không nêu chiều quay.

*Hạ Vũ Anh*

---

## P704 *(Mức $$B$$)*

**Đề bài.** Điền vào mỗi ô vuông con của bảng ô vuông kích thước $$20 \times 22$$ một số nguyên dương không vượt quá $$10$$, sao cho hai số được điền ở hai ô có đỉnh chung nguyên tố cùng nhau. Chứng minh rằng, có ít nhất $$74$$ ô vuông con được điền số như nhau.

**Lời giải** *(theo lời giải của các bạn: Trịnh Bá Hiếu, lớp 8A, trường THCS Lê Hồng Phong, huyện Hưng Nguyên, tỉnh Nghệ An; và Hoàng Nguyễn Gia Bảo, lớp 11T1, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp)*.

Xét một bảng con $$2 \times 2$$ bất kỳ của bảng đã cho. Vì bốn ô của bảng con này đôi một có đỉnh chung nên các số điền trong bốn ô đó đôi một nguyên tố cùng nhau; do vậy trong mỗi bảng con $$2 \times 2$$ có tối đa một số chẵn và tối đa một số chia hết cho $$3$$.

Do bảng $$20 \times 22$$ có thể phân chia thành $$110$$ bảng con $$2 \times 2$$, trong toàn bảng có tối đa $$110$$ ô được điền số chẵn và tối đa $$110$$ ô được điền số chia hết cho $$3$$. Vì vậy, trong bảng có ít nhất

$$20 \cdot 22 - 2 \cdot 110 = 220$$

ô vuông con được điền một số lẻ không chia hết cho $$3$$ $$(*)$$.

Trong $$10$$ số nguyên dương đầu tiên chỉ có ba số $$1, 5, 7$$ là các số lẻ không chia hết cho $$3$$. Theo $$(*)$$, có ít nhất $$220$$ ô vuông con được điền các số $$1, 5, 7$$. Theo nguyên lý Dirichlet, phải có ít nhất

$$\left\lceil \frac{220}{3} \right\rceil = 74$$

ô vuông con được điền cùng một số (trong các số $$1, 5, 7$$). Ta có điều phải chứng minh.

*Nguyễn Khắc Minh*

---

## P705 *(Mức $$B$$)*

**Đề bài.** Cho hai số nguyên dương $$m, n$$ thỏa mãn:
- $$m$$ không chia hết cho $$101$$;
- Tồn tại $$50$$ ước dương của $$n$$ mà số dư trong các phép chia $$50$$ ước này cho $$101$$ đôi một khác nhau và đều thuộc tập $$\{51, 52, \dots, 100\}$$.

Chứng minh rằng, tồn tại ước dương $$d$$ của $$n^2$$ sao cho $$m - d$$ chia hết cho $$101$$.

**Lời giải** *(dựa theo lời giải của bạn Lương Hữu Bách, lớp 9A1, trường THCS Nguyễn Trãi, Tp. Sơn La, tỉnh Sơn La)*.

Gọi $$d_1, d_2, \dots, d_{50}$$ là $$50$$ ước dương của $$n$$ mà khi chia lần lượt cho $$101$$ nhận được các số dư tương ứng là $$51, 52, \dots, 100$$. Khi đó, với mỗi $$k \in \{1; 2; \dots; 50\}$$, ta có

$$d_k d_{50} \equiv (50 + k) \cdot 100 \equiv (k - 51) \cdot (-1) \equiv 51 - k \pmod{101}.$$

Suy ra, khi lần lượt chia các số $$d_{50}d_{50}, d_{49}d_{50}, \dots, d_1d_{50}, d_1, d_2, \dots, d_{50}$$ cho $$101$$, sẽ được các số dư tương ứng là $$1, 2, \dots, 50, 51, 52, \dots, 100$$.

Do $$m$$ không chia hết cho $$101$$ nên $$m$$ có cùng số dư với một trong $$100$$ số trên khi chia cho $$101$$. Gọi số này là $$d$$; ta có $$d$$ là một ước dương của $$n^2$$ (vì cả $$100$$ số trên đều là ước dương của $$n^2$$) và $$m - d$$ chia hết cho $$101$$.

**Bình luận và Nhận xét.** Tất cả các lời giải mà Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Lưu Thị Thanh Hà*

---

## P706 *(Mức $$B$$)*

**Đề bài.** Cho $$a, b, c$$ là các số thực dương thỏa mãn $$abc = 1$$. Chứng minh rằng

$$\sqrt{\frac{a^2 + 3}{(a^3 + b^3)(a^3 + c^3)}} + \sqrt{\frac{b^2 + 3}{(b^3 + c^3)(b^3 + a^3)}} + \sqrt{\frac{c^2 + 3}{(c^3 + a^3)(c^3 + b^3)}} \le 3.$$

**Lời giải** *(dựa theo lời giải của tác giả bài toán)*. Ký hiệu $$P$$ là vế trái của bất đẳng thức cần chứng minh. Với $$x, y > 0$$ tùy ý, ta có:

$$x^2 - xy + y^2 = \frac{3}{4}(x - y)^2 + \frac{1}{4}(x + y)^2 \ge \frac{1}{4}(x + y)^2.$$

Vì thế, do $$a, b, c > 0$$ nên

$$(a^2 - ab + b^2)(a^2 - ac + c^2) \ge \frac{1}{16}(a + b)^2(a + c)^2. \qquad (1)$$

Lại theo bất đẳng thức AM–GM cho ba số dương,

$$(a + b)(a + c) = a^2 + (ab + bc + ca) \ge a^2 + 3\sqrt[3]{a^2b^2c^2} = a^2 + 3 \quad (\text{do } abc = 1). \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, suy ra

$$(a^3 + b^3)(a^3 + c^3) = (a + b)(a + c)(a^2 - ab + b^2)(a^2 - ac + c^2) \ge \frac{1}{16}(a^2 + 3)(a + b)^2(a + c)^2.$$

Do đó

$$\sqrt{\frac{a^2 + 3}{(a^3 + b^3)(a^3 + c^3)}} \le \frac{4}{(a + b)(a + c)}. \qquad (3)$$

Tương tự, ta có

$$\sqrt{\frac{b^2 + 3}{(b^3 + c^3)(b^3 + a^3)}} \le \frac{4}{(b + c)(b + a)}, \qquad (4)$$
$$\sqrt{\frac{c^2 + 3}{(c^3 + a^3)(c^3 + b^3)}} \le \frac{4}{(c + a)(c + b)}. \qquad (5)$$

Cộng $$(3), (4), (5)$$ vế theo vế:

$$P \le \frac{4}{(a+b)(a+c)} + \frac{4}{(b+c)(b+a)} + \frac{4}{(c+a)(c+b)} = \frac{8(a + b + c)}{(a + b)(b + c)(c + a)}. \qquad (6)$$

Tiếp theo, theo bất đẳng thức AM–GM, $$(a + b + c)(ab + bc + ca) \ge 9abc$$, suy ra $$abc \le \frac{(a + b + c)(ab + bc + ca)}{9}$$. Do đó

$$\begin{aligned}
(a + b)(b + c)(c + a) &= (a + b + c)(ab + bc + ca) - abc \\
&\ge \frac{8(a + b + c)(ab + bc + ca)}{9} \\
&\ge \frac{8(a + b + c) \cdot 3\sqrt[3]{a^2b^2c^2}}{9} = \frac{8(a + b + c)}{3}. \qquad (7)
\end{aligned}$$

Từ $$(6)$$ và $$(7)$$, suy ra $$P \le \frac{8(a + b + c)}{\frac{8}{3}(a + b + c)} = 3$$.

**Bình luận và Nhận xét.**
1. Dấu "$$=$$" xảy ra khi và chỉ khi $$a = b = c = 1$$.
2. Còn có thể chứng minh bất đẳng thức bằng các cách khác.
3. Tất cả lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Võ Quốc Bá Cẩn*

---

## P707 *(Mức $$A$$)*

**Đề bài.** Chứng minh rằng, với mỗi số nguyên $$a$$, tồn tại số thực $$x$$ sao cho

$$a = \left\lfloor x + \frac{1}{2} \right\rfloor + \lfloor \sqrt{2}x \rfloor.$$

**Lời giải** *(dựa theo lời giải của bạn Hồ Trần Khánh Linh, lớp 12 Toán 2, trường THPT Chuyên, ĐHSP Hà Nội)*.

Xét số nguyên $$a$$ tùy ý. Chọn $$x = \frac{a + \frac{1}{2}}{1 + \sqrt{2}}$$. Ta có:

$$a = x + \sqrt{2}x - \frac{1}{2}. \qquad (1)$$

Vì $$a \in \mathbb{Z}$$ nên $$a + \frac{1}{2}$$ là một số hữu tỷ khác $$0$$. Do đó $$x$$ là một số vô tỷ, suy ra $$x + \frac{1}{2}$$ là số vô tỷ. Vì vậy $$\left\lfloor x + \frac{1}{2} \right\rfloor < x + \frac{1}{2}$$. Suy ra

$$\left(\left(x + \frac{1}{2}\right) - 1\right) + (\sqrt{2}x - 1) < \left\lfloor x + \frac{1}{2} \right\rfloor + \lfloor \sqrt{2}x \rfloor < \left(x + \frac{1}{2}\right) + \sqrt{2}x. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta được

$$a - 1 < \left\lfloor x + \frac{1}{2} \right\rfloor + \lfloor \sqrt{2}x \rfloor < a + 1.$$

Vì vậy $$\left\lfloor x + \frac{1}{2} \right\rfloor + \lfloor \sqrt{2}x \rfloor = a$$. Ta có điều phải chứng minh.

**Bình luận và Nhận xét.** Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc có một lời giải sai do ngộ nhận rằng $$\lceil x \rceil - \lfloor x \rfloor = 1$$ với mọi số thực $$x$$ (khẳng định này chỉ đúng nếu $$x$$ không phải là số nguyên).

*Trần Nam Dũng*

---

## P708 *(Mức $$A$$)*

**Đề bài.** Tìm số thực $$M$$ lớn nhất sao cho bất đẳng thức

$$\frac{1}{a + 2} + \frac{1}{b + 2} + \frac{1}{c + 2} > M$$

luôn đúng với mọi bộ ba số thực không âm $$(a, b, c)$$ thoả mãn $$a + b + c = ab + bc + ca > 0$$.

**Lời giải** *(của người chấm bài)*. Giả sử $$M$$ là số thực thỏa mãn điều kiện bài toán. Xét số thực $$x$$ tùy ý thuộc khoảng $$\left(\frac{1}{2}; +\infty\right)$$. Chọn $$a = \frac{1}{2}$$, $$b = x$$ và $$c = \frac{x + 1}{2x - 1}$$. Bằng kiểm tra trực tiếp, dễ thấy $$a + b + c = ab + bc + ca > 0$$. Do đó

$$\frac{1}{\frac{1}{2} + 2} + \frac{1}{x + 2} + \frac{1}{\frac{x + 1}{2x - 1} + 2} > M \iff \frac{2}{5} + \frac{1}{x + 2} + \frac{2x - 1}{5x - 1} > M. \qquad (1)$$

Ở $$(1)$$, cho $$x \to \left(\frac{1}{2}\right)^+$$, ta được $$M \le \frac{4}{5}$$ $$(2)$$.

Tiếp theo, ta chứng minh

$$\frac{1}{a + 2} + \frac{1}{b + 2} + \frac{1}{c + 2} > \frac{4}{5} \qquad (3)$$

với mọi $$a, b, c \ge 0$$ thỏa mãn $$a + b + c = ab + bc + ca > 0$$ $$(4)$$.

Không mất tổng quát, giả sử $$c = \max\{a, b, c\}$$; ta có $$c > 0$$. Ký hiệu $$P$$ là vế trái của $$(3)$$. Xét hai trường hợp:

- **Trường hợp 1:** $$0 \le a + b \le 1$$. Theo bất đẳng thức Cauchy–Schwarz,

  $$P > \frac{1}{a + 2} + \frac{1}{b + 2} \ge \frac{4}{a + b + 4} \ge \frac{4}{5}.$$

- **Trường hợp 2:** $$a + b > 1$$. Đặt $$t = a + b$$; ta có $$1 < t \le 2c$$. Từ $$(4)$$, ta có:

  $$c(t - 1) = ca + cb - c = a + b - ab = t - ab < t \le 2c.$$

  Suy ra $$1 < t < 3$$ và $$0 < c < \frac{t}{t - 1}$$. Vì thế

  $$P \ge \frac{4}{a + b + 4} + \frac{1}{c + 2} > \frac{4}{t + 4} + \frac{1}{\frac{t}{t - 1} + 2} = \frac{4}{t + 4} + \frac{t - 1}{3t - 2} = \frac{4}{5} + \frac{7(t - 1)(4 - t)}{5(t + 4)(3t - 2)} > \frac{4}{5}.$$

Vậy $$(3)$$ được chứng minh. Từ $$(2)$$ và $$(3)$$, suy ra giá trị lớn nhất của $$M$$ bằng $$\frac{4}{5}$$.

**Bình luận và Nhận xét.**
1. Bài đã ra là một bài toán khó.
2. Cho tới thời điểm bản thảo vào Nhà in, Tạp chí mới chỉ nhận được một lời giải cho bài toán, từ bạn *Trần Việt Anh* (lớp 9A7, Archimedes Academy Trung Yên, quận Cầu Giấy, Tp. Hà Nội) và đó là một lời giải đúng, hoàn chỉnh.

*Võ Quốc Bá Cẩn*

---

## P709 *(Mức $$A$$)*

**Đề bài.** Cho tam giác không cân $$ABC$$ ngoại tiếp đường tròn $$(I)$$. Gọi $$D, E, F$$ lần lượt là tiếp điểm của $$(I)$$ với $$BC, CA, AB$$. Qua $$D$$ kẻ đường thẳng song song với $$EF$$, cắt $$(I)$$ tại điểm thứ hai $$G$$ (khác $$D$$). Đường tròn đường kính $$AG$$ cắt $$(I)$$ tại điểm thứ hai $$P$$ (khác $$G$$). Đường tròn ngoại tiếp các tam giác $$BPF$$ và $$CPE$$ cắt nhau tại $$Q$$ (khác $$P$$). Chứng minh rằng $$PQ, AG$$ cắt nhau tại một điểm nằm trên $$(I)$$.

**Lời giải** *(phỏng theo cách giải của Đáp án bài toán)*.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig30-p709-imo2019.svg" alt="Hình vẽ lời giải bài P709 (IMO 2019 Bài 6)" />
</figure>

Gọi $$L$$ là giao điểm thứ hai, khác $$G$$, của đường thẳng $$AG$$ và đường tròn $$(I)$$. Ta có $$GELF$$ là một tứ giác điều hòa; do đó $$D(GL, EF) = -1$$. Mà $$EF \parallel DG$$ nên $$DL$$ đi qua trung điểm $$M$$ của $$EF$$ $$(1)$$.

Gọi $$X, Y$$, tương ứng, là giao điểm thứ hai của đường thẳng $$EF$$ và các đường tròn $$(BPF), (CPE)$$. Ta có:

$$(QX; PQ) \equiv (FX; FP) \equiv (FE; FP) \equiv (EC; EP) \equiv (QC; QP) \pmod{\pi}$$

(do $$X \in EF$$ và $$EC$$ tiếp xúc $$(I)$$). Do đó $$C, Q, X$$ thẳng hàng $$(2)$$.

Gọi $$H$$ là giao điểm thứ hai, khác $$P$$, của đường thẳng $$AP$$ và đường tròn $$(I)$$. Ta có $$PH \perp PG$$ (do $$P$$ thuộc đường tròn đường kính $$AG$$), nên $$HG$$ là đường kính của $$(I)$$ $$(3)$$.

Vì $$(FB; FP) \equiv (EF; EP) \equiv (EX; EP) \pmod{\pi}$$ và $$(BF; BP) \equiv (XF; XP) \equiv (XE; XP) \pmod{\pi}$$ nên $$\triangle PBF \sim \triangle PXE$$, suy ra $$\frac{PF}{PE} = \frac{BF}{XE}$$. Do $$PEHF$$ là tứ giác điều hòa, ta có:

$$\frac{XE}{CE} = \frac{PE}{PF} \cdot \frac{BF}{CE} = \frac{HE}{HF} \cdot \frac{BF}{CE}. \qquad (4)$$

Do $$DGEF$$ là tứ giác nội tiếp và $$DG \parallel FE$$ nên $$DGEF$$ là hình thang cân. Do đó

$$\angle EHG = \angle EFG = \angle FED = \angle BFD, \qquad \angle FHG = \angle FEG = \angle EFD = \angle CED.$$

Áp dụng định lý sin cho tam giác $$HEF$$ và dùng $$(3)$$, ta được:

$$\frac{HE}{HF} = \frac{\sin\angle EFH}{\sin\angle HEF} = \frac{\sin\angle EGH}{\sin\angle HGF} = \frac{\cos\angle EHG}{\cos\angle FHG} = \frac{\cos\angle BFD}{\cos\angle CED} = \frac{\frac{1}{2}FD : FB}{\frac{1}{2}ED : EC} = \frac{FD \cdot EC}{ED \cdot FB}. \qquad (5)$$

Từ $$(4)$$ và $$(5)$$, suy ra

$$\frac{XE}{CE} = \frac{FD}{ED}. \qquad (6)$$

Do $$DELF$$ là tứ giác nội tiếp có hai đường chéo cắt nhau tại $$M$$ nên $$\triangle DMF \sim \triangle EML$$ và $$\triangle DME \sim \triangle FML$$. Suy ra $$\frac{FD}{MD} = \frac{LE}{ME}$$ và $$\frac{ED}{MD} = \frac{LF}{MF} = \frac{LF}{ME}$$ (do $$(1)$$). Do đó

$$LE = \frac{FD \cdot ME}{MD}, \qquad LF = \frac{ED \cdot ME}{MD} \implies \frac{LE}{LF} = \frac{FD}{ED} = \frac{EX}{EC} \quad (\text{do } (6)).$$

Mà $$\angle FLE = \angle CEX$$ (góc nội tiếp và góc tạo bởi tiếp tuyến với một dây cùng chắn một cung của $$(I)$$) nên $$\triangle LEF \sim \triangle EXC$$. Suy ra $$\angle LEF = \angle EXC$$, vì vậy $$LE \parallel XC$$ $$(7)$$.

Từ $$(2)$$ và $$(7)$$, với lưu ý $$E, F, L, P$$ đồng viên và $$B, F, P, Q, X$$ đồng viên, ta có:

$$(LP; LE) \equiv (FP; FE) \equiv (FP; FX) \equiv (QP; QX) \equiv (QP; QC) \equiv (QP; LE) \pmod{\pi}.$$

Do đó $$L, P, Q$$ thẳng hàng, chứng tỏ $$PQ$$ và $$AG$$ cắt nhau tại $$L \in (I)$$.

**Bình luận và Nhận xét.**
1. Bài đã ra là một cách phát biểu khác của Bài 6 Đề thi IMO 2019, nên là một bài toán rất khó.
2. Cho đến thời điểm bản thảo vào Nhà in, Tạp chí mới chỉ nhận được một lời giải cho bài toán, từ bạn *Nguyễn Gia Khánh* (lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên); và đó là một lời giải đúng.

*Hạ Vũ Anh*

---

## P710 *(Mức $$A$$)*

**Đề bài.** Cho $$a$$ là số nguyên dương không vượt quá $$7$$. Chứng minh rằng, tồn tại số nguyên $$b$$ sao cho

$$\sum_{k=0}^{n} \left\lfloor \frac{k}{a} \right\rfloor = \left\lfloor \frac{(2n + b)^2}{8a} \right\rfloor$$

với mọi số tự nhiên $$n$$.

**Lời giải** *(dựa theo Đáp án của bài toán)*. Bằng phương pháp quy nạp theo $$n \in \mathbb{N}$$, ta chứng minh với mỗi số nguyên dương $$a \le 7$$, số nguyên $$b = 2 - a$$ thỏa mãn

$$\sum_{k=0}^{n} \left\lfloor \frac{k}{a} \right\rfloor = \left\lfloor \frac{(2n + b)^2}{8a} \right\rfloor \qquad (1)$$

với mọi số tự nhiên $$n$$.

Thật vậy, xét số tự nhiên $$n < a$$ tùy ý. Khi đó

$$\sum_{k=0}^{n} \left\lfloor \frac{k}{a} \right\rfloor = 0. \qquad (2)$$

Hơn nữa, vì $$a \in \mathbb{N}^*$$ và $$a \le 7$$ nên với $$b = 2 - a$$, ta có:

$$\begin{cases} 2n + b \le 2(a - 1) + (2 - a) = a < 2\sqrt{2a}, \\ 2n + b \ge 2 - a > -2\sqrt{2a}. \end{cases}$$

Do đó $$\lvert 2n + b \rvert < 2\sqrt{2a}$$, suy ra $$0 \le \frac{(2n + b)^2}{8a} < 1$$. Vì thế

$$\left\lfloor \frac{(2n + b)^2}{8a} \right\rfloor = 0 = \sum_{k=0}^{n} \left\lfloor \frac{k}{a} \right\rfloor \quad (\text{theo } (2)).$$

Như vậy $$b = 2 - a$$ thỏa mãn $$(1)$$ với mọi số tự nhiên $$n < a$$.

Tiếp theo, giả sử $$b = 2 - a$$ thỏa mãn $$(1)$$ với mọi số tự nhiên $$n < m$$, với $$m \ge a$$. Khi đó

$$\begin{aligned}
\sum_{k=0}^{m} \left\lfloor \frac{k}{a} \right\rfloor &= \sum_{k=a}^{m} \left\lfloor \frac{k}{a} \right\rfloor = \sum_{k=0}^{m-a} \left\lfloor \frac{k + a}{a} \right\rfloor \\
&= (m - a + 1) + \sum_{k=0}^{m-a} \left\lfloor \frac{k}{a} \right\rfloor \\
&= (m - a + 1) + \left\lfloor \frac{(2(m - a) + b)^2}{8a} \right\rfloor \qquad (3)
\end{aligned}$$

(do $$0 \le m - a < m$$). Lại có

$$\frac{(2m + b)^2}{8a} - \frac{(2(m - a) + b)^2}{8a} = m - a + 1 \in \mathbb{Z},$$

nên

$$\left\lfloor \frac{(2m + b)^2}{8a} \right\rfloor - \left\lfloor \frac{(2(m - a) + b)^2}{8a} \right\rfloor = m - a + 1. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, suy ra $$\sum_{k=0}^{m} \left\lfloor \frac{k}{a} \right\rfloor = \left\lfloor \frac{(2m + b)^2}{8a} \right\rfloor$$. Theo nguyên lý quy nạp, số nguyên $$b = 2 - a$$ thỏa mãn $$(1)$$ với mọi số tự nhiên $$n$$.

**Bình luận và Nhận xét.** Rất tiếc, cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào cho bài toán từ bạn đọc.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

### Khối THCS

- **Trường THCS Nguyễn Thái Bình, tỉnh Cà Mau:** *Lê Nguyễn Hoàng Nhật Đình* (lớp 8C; P706).
- **Archimedes Academy Trung Yên, quận Cầu Giấy, Tp. Hà Nội:** *Trần Việt Anh* (lớp 9A7; P706, P708).
- **Trường THCS Lê Quý Đôn, quận 3, Tp. Hồ Chí Minh:** *Nguyễn Chánh Thiện* (lớp 8/14; P701, P706).
- **Trường THCS Lê Hồng Phong, huyện Hưng Nguyên, tỉnh Nghệ An:** *Trịnh Bá Hiếu* (lớp 8A; P704).
- **Trường THCS Nguyễn Trãi, Thành phố Sơn La, tỉnh Sơn La:** *Lương Hữu Bách* (lớp 9A1; P702, P703, P705, P706).

### Khối THPT

- **Trường THPT chuyên Bắc Ninh, tỉnh Bắc Ninh:** *Nguyễn Văn Hoàng* (lớp 11 Toán 1; P707).
- **Trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp:** *Hoàng Nguyễn Gia Bảo* (lớp 11T1; P704), *Đỗ Duy Quang* (lớp 11T1; P701), *Lâm Nhật Tiến* (lớp 11T1; P703).
- **Trường THPT Hà Đông, tỉnh Hải Dương:** *Phạm Văn Đăng* (lớp 11A; P701).
- **Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội:** *Nguyễn Thành Trung* (lớp 10 Toán 2; P702).
- **Trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh:** *Trần Minh Hoàng* (lớp 10T1; P678, P707).
- **Trường THPT chuyên Hưng Yên, tỉnh Hưng Yên:** *Nguyễn Gia Khánh* (lớp 11 Toán 1; P709).
- **Trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên:** *Nguyễn Tấn Nguyên Chương* (lớp 10 Toán 1; P706), *Đặng Kỳ Nam* (lớp 10 Toán 1; P703, P706).
- **Trường THPT chuyên Lê Thánh Tông, tỉnh Quảng Nam:** *Nguyễn Hữu Hoàng Nhật* (lớp 10/1; P701).
- **Trường THPT chuyên Nguyễn Thị Minh Khai, tỉnh Sóc Trăng:** *Tiết Trọng Khiêm* (lớp 11A2; P706).
- **Trường THPT chuyên Sư phạm, ĐH Sư phạm Hà Nội:** *Hồ Trần Khánh Linh* (lớp 12 Toán 2; P707).
