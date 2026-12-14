---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "04-thach-thuc-toan-hoc"
section: "Thách thức Toán học"
title: "Thách thức Toán học (P151–P160 và Giải bài kỳ trước P73, P122–P129)"
author: "Nhiều tác giả"
pages: "16–33"
lang: vi
permalink: /pi/tap2-so03/04-thach-thuc-toan-hoc/
---

## Thách thức kỳ này (P151–P160)

### Dành cho cấp THCS

- **P151** (*Hà Minh Thơ sưu tầm*): Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn bán kính 1 và có $$\angle BAC = 45^\circ$$. Gọi $$E$$ và $$F$$ là chân các đường cao hạ từ $$B$$ và $$C$$. Hãy tính độ dài đoạn thẳng $$EF$$.
- **P152** (*Igor Voronovich, Belarus*): Tìm tất cả các số thực $$a$$ sao cho tồn tại ba số thực khác 0, đôi một khác nhau $$x, y, z$$ thỏa mãn:
  $$x - \frac{y}{z} - \frac{z}{y} = y - \frac{z}{x} - \frac{x}{z} = z - \frac{x}{y} - \frac{y}{x} = a.$$
- **P153** (*Nguyễn Tiến Lâm*): Tìm số nguyên dương $$k \ge 4$$ nhỏ nhất sao cho trong $$k$$ số nguyên dương tùy ý mà mỗi số đều chỉ có các ước nguyên tố không vượt quá 5, luôn tồn tại 4 số có tích là một số chính phương.
- **P154** (*Hà Thanh sưu tầm*): Trên mặt phẳng tọa độ, mỗi điểm nguyên $$(x, y)$$ với $$1 \le x \le 19$$ và $$1 \le y \le 4$$ được tô bởi một trong ba màu đỏ, tím hoặc vàng. Chứng minh rằng tồn tại một hình chữ nhật có các cạnh song song với các trục tọa độ mà cả bốn đỉnh cùng màu.

### Dành cho cấp THPT

- **P155** (*Trần Quang Hùng*): Trong mặt phẳng cho tam giác $$ABC$$ cố định và điểm $$P$$ di động không nằm trên $$CA, AB$$. Gọi $$(\omega_b)$$ là đường tròn đi qua các hình chiếu vuông góc của $$B$$ lên các cạnh $$\triangle PCA$$, và $$(\omega_c)$$ là đường tròn đi qua các hình chiếu vuông góc của $$C$$ lên các cạnh $$\triangle PAB$$. Chứng minh rằng trục đẳng phương của $$(\omega_b)$$ và $$(\omega_c)$$ luôn đi qua một điểm cố định.
- **P156** (*Võ Quốc Bá Cẩn sưu tầm*): Cho $$P(x)$$ và $$Q(x)$$ là hai đa thức hệ số thực có tính chất: với mọi $$a \in \mathbb{R}$$, $$P(a) \in \mathbb{Z} \iff Q(a) \in \mathbb{Z}$$. Chứng minh rằng ít nhất một trong hai đa thức $$P(x) + Q(x)$$ và $$P(x) - Q(x)$$ là đa thức hằng.
- **P157** (*Trần Văn Trí*): Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x^2 + f(xy)) = x f(x + y)$$ với mọi $$x, y \in \mathbb{R}$$.
- **P158** (*Lê Huy sưu tầm*): Cho dãy số nguyên $$(x_n)_{n \ge 1}$$ và dãy số nguyên dương $$(y_n)_{n \ge 1}$$ với $$x_1 = 0, x_2 = 1$$ và $$x_{n+2} = x_{n+1} y_{n+1} + x_n$$ nếu $$y_n = 1$$, $$x_{n+2} = x_{n+1} y_{n+1} - x_n$$ nếu $$y_n > 1$$. Chứng minh rằng $$\max\{x_{2018}, x_{2019}\} \ge 2018$$.
- **P159** (*Nguyễn Văn Quý*): Cho dãy số nguyên $$(a_n)_{n \ge 1}$$ thỏa $$a_1 = 2, a_2 = 7$$ và $$-\frac{1}{2} < a_{n+2} - \frac{a_{n+1}^2}{a_n} \le \frac{1}{2}$$ với mọi $$n \ge 1$$. Chứng minh rằng $$a_{2018} \equiv 7 \pmod 9$$.
- **P160** (*Hà Huy Khoái*): Cho số nguyên dương $$n$$ và $$n$$ số thực đôi một phân biệt $$a_1, a_2, \dots, a_n$$. Gọi $$K$$ là tập các số thực $$y$$ thỏa $$\lvert y - a_1 \rvert \lvert y - a_2 \rvert \cdots \lvert y - a_n \rvert < 1$$. Chứng minh rằng có thể chọn được trên trục số thực $$n$$ khoảng có tổng độ dài bằng 12 mà hợp của chúng chứa $$K$$.

---

## Giải bài kỳ trước

### P73 (Đường tròn ngoại tiếp tam giác $$OIH$$)

**Đề bài:** Gọi $$O, I, H$$ lần lượt là tâm đường tròn ngoại tiếp, tâm đường tròn nội tiếp, trực tâm của tam giác nhọn, không đều $$ABC$$. Chứng minh rằng không có đỉnh nào của $$\triangle ABC$$ nằm trên đường tròn ngoại tiếp $$\triangle OIH$$.

![Hình minh họa bài P73](/public/pi/tap2-so03/figures/p73-oih-circumcircle.svg)

**Tóm tắt lời giải:** Giả sử phản chứng đỉnh $$C$$ nằm trên $$(OIH)$$. Vì $$CI$$ là phân giác $$\angle HCO$$ và $$IHCO$$ nội tiếp nên $$\angle IHO = \angle ICO = \angle ICH = \angle HOI$$, suy ra $$IH = IO = t$$. Kẻ $$IM \perp AO$$, $$IN \perp AH$$ và lấy các điểm $$O_1, O_2 \in AO$$, $$H_1, H_2 \in AH$$ cách $$I$$ một khoảng $$t$$. Xét hai trường hợp ($$O \equiv O_1, H \equiv H_1$$ hoặc $$O \equiv O_2, H \equiv H_2$$ cho $$\triangle AIO = \triangle AIH$$ nên $$\angle BAC = 60^\circ$$; và trường hợp chéo cho $$AOIH$$ nội tiếp cũng dẫn tới $$\angle BAC = 60^\circ$$ nếu $$A \notin (OIH)$$). Tương tự với $$B$$. Vì $$A, B$$ có vai trò như nhau đối với $$C$$, cả hai đều thuộc $$(OIH)$$ hoặc cùng không thuộc $$(OIH)$$. Nếu cùng không thuộc thì $$\angle A = \angle B = 60^\circ$$ (vô lý vì $$\triangle ABC$$ không đều); nếu cùng thuộc thì $$A, B, C$$ cùng nằm trên $$(OIH)$$ chứa $$O$$, dẫn đến $$O$$ nằm trên $$(ABC)$$, vô lý.

### P122 (Bất đẳng thức bốn biến dương)

Chứng minh với mọi $$a, b, c, d > 0$$ thỏa mãn $$a + b + c + d = 4$$ thì:

$$(a^2 + bc)(b^2 + cd)(c^2 + da)(d^2 + ab) \le 16.$$

**Ý tưởng chính:** Giả sử $$a+c \le b+d$$ hoặc ghép cặp đối xứng $$(a^2+bc)(c^2+da) = (a^2c^2 + abcd) + ac(b^2+d^2)$$ kết hợp Cauchy-Schwarz / AM-GM để đưa về tích theo $$ab+cd$$ và $$ac+bd$$, suy ra tích không vượt quá $$\left(\frac{a+b+c+d}{2}\right)^4 = 16$$.

### P123 (18 số nguyên liên tiếp có 3 chữ số)

Chứng minh rằng trong 18 số nguyên dương liên tiếp có 3 chữ số luôn tồn tại ít nhất một số chia hết cho tổng các chữ số của nó.

**Tóm tắt:** Trong 18 số liên tiếp luôn có một số chia hết cho 18 có dạng $$\overline{abc}$$ (với $$a \in \{1,\dots,9\}$$). Vì số này chia hết cho 9 nên tổng chữ số $$S = a + b + c \in \{9, 18, 27\}$$. Nếu $$S = 9$$ hoặc $$S = 18$$ thì số đó chia hết cho $$S$$ ngay; nếu $$S = 27$$ (tức $$\overline{abc} = 999$$) thì trong 18 số liên tiếp vẫn chứa một bội của 18 khác hoặc một số có tổng chữ số nhỏ hơn như $$990$$ (tổng 18) hoặc $$981$$ (tổng 18), đều chia hết cho tổng chữ số của chính nó.

### P124 (Trò chơi nối điểm)

Cho $$n \ge 5$$ điểm không có 3 điểm nào thẳng hàng. Hai bạn Tí và Tèo luân phiên kẻ đoạn thẳng nối 2 điểm chưa nối; ai khiến mỗi điểm đều là đầu mút của ít nhất một đoạn thẳng thì thắng. Tí đi trước có chiến lược thắng khi và chỉ khi $$n = 4k + 1$$ hoặc $$n = 4k + 2$$ ($$k \in \mathbb{N}^*$$), bởi điều kiện để Tèo buộc phải để lại đúng 3 điểm cô lập và $$\frac{(n-3)(n-4)}{2}$$ đoạn thẳng đã nối giữa $$n-3$$ điểm còn lại là số lẻ.

### P125 (Đường tròn ngoại tiếp và phép chiếu xuyên tâm)

Cho tứ giác $$ABCD$$ nội tiếp $$(O)$$, $$E = AB \cap CD$$, $$F = AD \cap BC$$. Lấy $$P \in (O)$$; $$PE, PF$$ cắt lại $$(O)$$ tại $$Q, R$$. Chứng minh $$QF$$ và $$RE$$ cắt nhau tại một điểm $$X \in (O)$$.

![Hình minh họa bài P125](/public/pi/tap2-so03/figures/p125-cyclic-quad-projective.svg)

**Tóm tắt lời giải:** Gọi $$G = AC \cap BD$$ và $$X$$ là giao điểm thứ hai của $$PG$$ với $$(O)$$. Sử dụng tỉ số kép và phép chiếu xuyên tâm từ $$X$$ và $$B$$ lên đường thẳng $$PQ$$ và đường tròn $$(O)$$, ta chứng minh được hàng điểm điều hòa dẫn đến $$Q, F, X$$ thẳng hàng và tương tự $$R, E, X$$ thẳng hàng.

### P126–P129

- **P126:** Đa thức bậc 5 $$P(x)$$ nhận các giá trị nguyên liên tiếp hoặc đối xứng trên đoạn — sử dụng tính chất sai phân bậc 5 và nghiệm của $$P(x) - P(y)$$.
- **P127:** Hai đa thức hệ số nguyên $$P(x), Q(x)$$ thỏa mãn điều kiện chia hết tại vô hạn điểm nguyên — dùng phép chia đa thức trên $$\mathbb{Q}[x]$$.
- **P128:** Phương trình hàm trên $$\mathbb{R}$$ — xác định giá trị tại 0, tính đơn ánh/toàn ánh và chứng minh $$f(x) = x$$ hoặc $$f(x) = 0$$.
- **P129:** Tìm bộ ba số nguyên dương $$(x, y, z)$$ sao cho $$\frac{n}{x} + \frac{n^2}{y} + \frac{n^3}{z} \in \mathbb{Z}$$ với mọi $$n \in \mathbb{Z}$$. Dùng định lý đa thức nhận giá trị nguyên bậc $$m$$ ($$m! P(x) \in \mathbb{Z}[x]$$), suy ra $$x, y, z \mid 6$$ và kiểm tra từng bộ nghiệm.
- **P130:** Gia hạn nhận lời giải tới ngày 15/4/2018 do đính chính kỹ thuật.
