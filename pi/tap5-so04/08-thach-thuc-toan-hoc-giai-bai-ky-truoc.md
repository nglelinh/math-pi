---
layout: pi_article
issue_slug: "tap5-so04"
volume: 5
issue: "4"
year: 2021
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P461–P470)"
pages: "19-29"
lang: vi
permalink: /pi/tap5-so04/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P461

**(Mức B)** Betty vẽ một số tia, xuất phát từ cùng một điểm và cùng nằm trên một nửa mặt phẳng. Sau đó, bạn nhận thấy rằng, trong số các góc được tạo ra, có hai góc có số đo bằng $$110^\circ$$, hai góc có số đo bằng $$75^\circ$$, và hai góc có số đo bằng $$40^\circ$$. Hỏi Betty đã vẽ ít nhất bao nhiêu tia?

### Lời giải *(phỏng theo cách giải của bạn Bùi Thị Quỳnh Hương, lớp 10 Toán, trường THPT chuyên Thăng Long, Lâm Đồng)*

Do tất cả các tia Betty vẽ có cùng điểm gốc, nên bất kì hai tia nào cũng tạo thành một góc. Do đó, gọi $$n$$ là số tia Betty đã vẽ, thì số góc được tạo ra bằng $$\frac{n(n-1)}{2}$$.

Từ giả thiết về số đo của các góc được tạo ra, suy ra số góc được tạo ra ít nhất là $$6$$. Vì thế, ta có

$$\frac{n(n-1)}{2} \ge 6.$$

Suy ra

$$(n-4)(n+3) \ge 0;$$

do đó, $$n \ge 4$$.

Nếu $$n = 4$$ thì số góc được tạo ra bằng $$6$$ ($$= \frac{4 \cdot (4-1)}{2}$$). Do đó sáu góc có số đo được đề cập trong đề bài là toàn bộ các góc được tạo ra. Suy ra trong các góc được tạo ra, có hai góc có số đo lớn nhất ($$110^\circ$$), là điều vô lý, vì với bốn tia được vẽ trong cùng một nửa mặt phẳng (cho trước), trong các góc được tạo ra chỉ có đúng một góc có số đo lớn nhất. Điều vô lý vừa nêu chứng tỏ $$n \neq 4$$. Vì thế, ta có $$n \ge 5$$.

![Cách vẽ 5 tia thỏa mãn P461](/public/pi/tap5-so04/figures/fig11-p461.svg)

*($$\angle xOy = \angle tOu = 40^\circ$$, $$\angle xOz = \angle zOu = 75^\circ$$, $$\angle xOt = \angle yOu = 110^\circ$$)*

Hình trên cho thấy một cách vẽ $$5$$ tia, thỏa mãn đầy đủ các yêu cầu của đề bài. Vì vậy, số tia Betty đã vẽ ít nhất phải bằng $$5$$.

### Bình luận và Nhận xét

Tất cả các lời giải Tòa soạn nhận được, từ bạn đọc, cho bài đã ra, đều là lời giải đúng.

**Hà Thanh**

---

## P462

**(Mức B)** Cho bảng số có hình tam giác (xem hình ngay dưới đây). Các hàng của bảng được đánh số thứ tự từ trên xuống dưới, bởi $$0, 1, 2, \dots$$. Ở mỗi hàng, hai số ngoài cùng đều là $$1$$, và kể từ hàng thứ hai, mỗi số nằm ở trong bằng tổng của hai số nằm ngay phía trên nó.

$$\begin{array}{ccccccccccc}
n=0 & & & & & 1 & & & & & \\
n=1 & & & & 1 & & 1 & & & & \\
n=2 & & & 1 & & 2 & & 1 & & & \\
n=3 & & 1 & & 3 & & 3 & & 1 & & \\
n=4 & 1 & & 4 & & 6 & & 4 & & 1 & \\
n=5 & 1 & 5 & & 10 & & 10 & & 5 & & 1 \\
n=\dots & 1 & \dots & & \dots & & \dots & & \dots & & 1
\end{array}$$

Bảng số trên được gọi là *tam giác Pascal*.

Một ngày nọ, trong lúc học về phần này, bạn Hương đã lập tam giác Pascal đến hàng thứ $$20$$. Tuy nhiên, ở hàng thứ $$9$$, bạn đã tính nhầm một trong hai số nằm ở giữa hàng; cụ thể, một trong hai số đó bị giảm đi $$1$$, so với giá trị đúng. Sau đó, bạn ấy tiếp tục viết các hàng tiếp theo, mà không hề hay biết về sự nhầm lẫn nêu trên. Gọi $$P$$ là tổng các số bạn Hương đã viết ở hàng thứ $$20$$. Chứng minh rằng, $$P + 1$$ là một số chính phương.

*(Cho biết: Trong tam giác Pascal, với mỗi $$n = 0, 1, 2, \dots$$, tổng các số ở hàng thứ $$n$$ bằng $$2^n$$.)*

### Lời giải *(phỏng theo ý giải của bạn Trần Anh Đức, lớp 6C2, trường Phổ thông Dân lập Archimedes Đông Anh, Tp. Hà Nội)*

Từ quy tắc xây dựng tam giác Pascal, ta có các Nhận xét hiển nhiên sau:

- *Nhận xét 1:* Với mỗi $$n = 2, 3, \dots$$, nếu ở hàng thứ $$n$$ có đúng $$m$$ số ($$m \in \mathbb{N}^*$$, $$1 \le m \le n - 1$$) nằm liên tiếp bên trong hàng bị sai giá trị thì ở hàng thứ $$n + 1$$ sẽ có đúng $$m + 1$$ số nằm liên tiếp bên trong hàng bị sai giá trị. Hơn nữa, lần lượt từ trái qua phải, ký hiệu $$a_1, \dots, a_m$$ là $$m$$ số bị sai giá trị ở hàng thứ $$n$$, và $$b_1, b_2, \dots, b_{m+1}$$ là $$m + 1$$ số bị sai giá trị ở hàng thứ $$n + 1$$, ta có vị trí nằm của các số đó, ở hai hàng vừa nêu, như ở hình dưới đây:

$$\begin{array}{ccccccc}
 & a_1 & a_2 & \dots & a_{m-1} & a_m & \\
b_1 & b_2 & \dots & \dots & b_m & b_{m+1} &
\end{array}$$

- *Nhận xét 2:* Với $$a_1, \dots, a_m, b_1, b_2, \dots, b_{m+1}$$ là các số được đề cập ở Nhận xét 1, giả sử với mỗi $$i = 1, \dots, m$$, $$a_i$$ nhỏ hơn giá trị đúng $$k_i$$ đơn vị. Khi đó, $$b_1$$ sẽ nhỏ hơn giá trị đúng $$k_1$$ đơn vị, $$b_{m+1}$$ sẽ nhỏ hơn giá trị đúng $$k_m$$ đơn vị, và với mỗi $$i = 2, \dots, m$$, $$b_i$$ sẽ nhỏ hơn giá trị đúng $$(k_{i-1} + k_i)$$ đơn vị.

Ký hiệu $$x$$ là số đã bị ghi sai ở hàng thứ $$9$$ của tam giác Pascal do bạn Hương lập.

Do $$x$$ nằm bên trong hàng và là số duy nhất bị ghi sai ở hàng đó nên theo Nhận xét 1, trong tam giác Pascal mà Hương lập: ở hàng thứ $$10$$ có đúng hai số bị ghi sai và chúng nằm liên tiếp nhau, ở hàng thứ $$11$$ có đúng ba số bị ghi sai và chúng nằm liên tiếp nhau, ..., ở hàng thứ $$20$$ có đúng $$12$$ số bị ghi sai và chúng nằm liên tiếp nhau; tất cả các số bị ghi sai này (kể cả $$x$$) tạo thành một bảng số có hình tam giác, với đỉnh nằm tại $$x$$. Hơn thế, nếu ở bảng đó, thay mỗi số bởi lượng hao hụt của nó so với giá trị đúng, thì theo Nhận xét 2, và do $$x$$ bị hao hụt $$1$$ đơn vị, ta sẽ nhận được bảng số hình tam giác có $$11$$ ($$= 20 - 9 + 1$$) hàng, mà hàng thứ $$0$$ (tính từ trên xuống dưới) gồm một số $$1$$, hàng thứ $$1$$ gồm hai số $$1$$, và kể từ hàng thứ $$2$$, mỗi hàng đều có hai số ngoài cùng là $$1$$, đồng thời, mỗi số ở trong hàng đều bằng tổng của hai số nằm ngay phía trên nó:

$$\begin{array}{ccccccccccc}
 & & & & & 1 & & & & & \\
 & & & & 1 & & 1 & & & & \\
 & & & 1 & & 2 & & 1 & & & \\
 & & 1 & & 3 & & 3 & & 1 & & \\
 & 1 & & 4 & & 6 & & 4 & & 1 & \\
\dots & & \dots & & \dots & & \dots & & \dots & & \dots
\end{array}$$

Vì thế, bằng cách làm như vừa nêu trên, ta được một tam giác Pascal có $$11$$ hàng, và tổng các số ở hàng thứ $$11$$ chính bằng lượng bị hao hụt, so với giá trị đúng, của tổng các số nằm ở hàng thứ $$20$$ của tam giác Pascal (sai) mà Hương đã lập. Do đó, theo tính chất “với mỗi $$n \in \mathbb{N}$$, tổng các số ở hàng thứ $$n$$ bằng $$2^n$$”, mà đề bài cho biết, ta có:

$$P = 2^{20} - 2^{11}.$$

Suy ra, $$P + 1 = 2^{20} - 2^{11} + 1 = (2^{10} - 1)^2$$, là một số chính phương (điều phải chứng minh theo yêu cầu đề bài).

### Bình luận và Nhận xét

Tòa soạn đã nhận được năm lời giải, từ bạn đọc, cho bài đã ra. Trong năm lời giải này, rất tiếc, có một lời giải sai, do người giải bài đã ngộ nhận hai điều sau đây:

– *Ngộ nhận 1:* Với mỗi $$n = 9, 10, 11, \dots$$, số các số bị viết sai ở hàng thứ $$n + 1$$ gấp đôi số các số bị viết sai ở hàng thứ $$n$$;

– *Ngộ nhận 2:* Giá trị của mỗi số bị viết sai đều nhỏ hơn giá trị đúng $$1$$ đơn vị.

Trong số bốn lời giải còn lại, chỉ duy nhất lời giải của bạn *Trần Anh Đức* là lời giải hoàn chỉnh; ba lời giải còn lại không được coi là hoàn chỉnh, do hoặc có nhầm lẫn trong tính toán, hoặc sử dụng các kết quả không được cho trong giả thiết của đề bài, mà không chứng minh. *(Lưu ý rằng, trong đề bài chỉ nêu định nghĩa tam giác Pascal và cho biết tổng các số nằm ở hàng thứ $$n$$ ($$n \in \mathbb{N}$$) của tam giác đó. Vì thế, với bài đã ra, nếu muốn dùng bất cứ tính chất nào khác của tam giác Pascal thì người giải bài cần chứng minh tính chất đó.)*

**Lê Huy**

---

## P463

**(Mức B)** Cho một đống sỏi có $$2021$$ viên. Hai bạn, Thu và Đông, chơi trò chơi sau: Hai bạn luân phiên nhau, mỗi người, ở lượt chơi của mình, bốc một số viên sỏi ra khỏi đống, sao cho số viên sỏi được bốc ra là một ước dương của số viên sỏi hiện có trong đống, khi người ấy bốc. Người bốc viên sỏi cuối cùng của đống là người thua cuộc, và người kia là người thắng cuộc. Biết rằng, Thu là người thực hiện việc bốc sỏi đầu tiên. Hỏi ai, Thu hay Đông, là người có cách chơi đảm bảo chắc chắn thắng, dù người kia có chơi thế nào chăng nữa? Vì sao?

### Lời giải *(phỏng theo ý giải của bạn Trần Văn Quân, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên)*

Trước hết, ta có hai Nhận xét đơn giản và hiển nhiên sau:

*Nhận xét 1:* Do $$1$$ là ước dương của mọi số nguyên nên: Nếu ở lượt chơi của người $$X$$, số viên sỏi có trong đống là một số nguyên dương chẵn, thì $$X$$ sẽ tránh được việc phải bốc viên sỏi cuối cùng của đống, bằng cách bốc ra khỏi đống $$1$$ viên sỏi. Từ đó suy ra, người chơi buộc phải bốc viên sỏi cuối cùng của đống chỉ khi số viên sỏi có trong đống, ở lượt chơi của người ấy, là một số nguyên dương lẻ.

*Nhận xét 2:* Do số nguyên dương lẻ chỉ có các ước dương lẻ, và do hiệu của hai số lẻ là một số chẵn, nên: Nếu ở lượt chơi của người $$X$$, số viên sỏi có trong đống là một số lẻ, thì sau khi $$X$$ bốc sỏi ra khỏi đống (theo quy tắc của đề bài), số viên sỏi còn lại trong đống sẽ là một số chẵn.

Do $$2021$$ là một số lẻ và Thu là người bốc sỏi đầu tiên nên từ Nhận xét 2 suy ra, bằng cách bốc ra khỏi đống đúng $$1$$ viên sỏi ở mỗi lượt chơi của mình (một khi trong đống còn sỏi), Đông sẽ buộc Thu là người duy nhất phải thực hiện tất cả các lượt chơi của mình trong trạng thái “số viên sỏi có trong đống là một số lẻ”. $$(1)$$

Do số viên sỏi có trong đống giảm đi thực sự, sau mỗi lần người chơi bốc sỏi, nên phải có một thời điểm, mà số viên sỏi có trong đống bằng $$0$$. $$(2)$$

Từ $$(1)$$, $$(2)$$ và Nhận xét 1, suy ra, với cách chơi nêu trên của Đông, Thu sẽ buộc phải bốc viên sỏi cuối cùng của đống, ở một lượt chơi nào đó của mình. Nói một cách khác, Đông là người có cách chơi đảm bảo chắc chắn thắng.

### Bình luận và Nhận xét

Tất cả các lời giải Tòa soạn nhận được, từ bạn đọc, cho bài đã ra, đều là lời giải đúng. Tuy nhiên, lập luận ở một số lời giải còn thiếu rõ ràng, mạch lạc. Thậm chí, có lời giải, mà người giải bài đã biến sỏi thành xu, rồi lại biến xu thành sỏi, trong quá trình lập luận của mình. Ở một số lời giải khác, do không để ý $$1$$ là ước dương của mọi số nguyên, người giải bài đã phải khá vất vả trong việc xây dựng cách chơi đảm bảo chắc chắn thắng của Đông.

**Nguyễn Khắc Minh**

---

## P464

**(Mức B)** Tìm tất cả các bộ bốn số nguyên dương có một chữ số $$(a, b, c, d)$$ thỏa mãn $$a < b$$ và

$$\frac{a}{b} \cdot \frac{c}{d} = \frac{\overline{ac}}{\overline{bd}}.$$

### Lời giải *(dựa theo các lời giải Tòa soạn nhận được)*

Giả sử $$(a, b, c, d)$$ là một bộ bốn số nguyên dương thỏa mãn yêu cầu bài toán.

Ta có:

$$\begin{aligned}
\frac{a}{b} \cdot \frac{c}{d} &= \frac{\overline{ac}}{\overline{bd}} \\
\Leftrightarrow \frac{ac}{bd} &= \frac{10a + c}{10b + d} \\
\Leftrightarrow 10(c - d)ab &= cd(b - a). \qquad (1)
\end{aligned}$$

Do $$a < b$$ nên từ $$(1)$$ suy ra $$d < c$$. $$(2)$$

Cũng từ $$(1)$$, ta có $$cd(b - a) \;\vdots\; 5$$. Từ đây, do $$5$$ là số nguyên tố, suy ra, ít nhất một trong ba số $$c, d, b - a$$ phải chia hết cho $$5$$.

Xét các trường hợp sau:

*Trường hợp 1:* $$c \;\vdots\; 5$$.

Khi đó, do là số có một chữ số nên $$c = 5$$; vì thế, từ $$(1)$$ ta được:

$$2(5 - d)ab = d(b - a). \qquad (3)$$

Từ đó, do $$ab > b - a$$ nên $$2(5 - d) < d$$; suy ra, $$d > \frac{10}{3}$$, hay $$d \ge 4$$ (vì $$d$$ là số nguyên). Mà $$d < c = 5$$ nên $$d = 4$$. Thay vào $$(3)$$, ta được:

$$ab = 2(b - a) < 2b;$$

suy ra, $$a < 2$$. Do đó, $$a = 1$$; kéo theo $$b = 2$$. Như vậy, trong trường hợp này, ta có $$(a, b, c, d) = (1, 2, 5, 4)$$.

*Trường hợp 2:* $$d \;\vdots\; 5$$.

Khi đó, do là số có một chữ số nên $$d = 5$$; vì thế, từ $$(1)$$ ta được:

$$2(c - 5)ab = c(b - a). \qquad (4)$$

Từ đó, do $$c \ge 6$$ (vì $$c > d = 5$$), suy ra

$$2ab \le 2(c - 5)ab = c(b - a) \le 9(b - a). \qquad (5)$$

Dễ thấy, các dấu đẳng thức ở bất đẳng thức kép $$(5)$$ không thể xảy ra đồng thời; vì thế, từ $$(5)$$ ta có:

$$2ab < 9(b - a);$$

suy ra

$$a < \frac{9b}{2b + 9} \le \frac{9b}{2b + b} = 3.$$

Do đó, $$a = 1$$ hoặc $$a = 2$$.

– Nếu $$a = 1$$, từ $$(4)$$ ta có:

$$2(c - 5)b = c(b - 1);$$

suy ra, $$(b + 1)c = 10b$$. Vì thế, $$10 \;\vdots\; b + 1$$ (do $$(b, b + 1) = 1$$). Mà

$$2 = a + 1 < b + 1 \le 10,$$

nên $$b = 4$$, hoặc $$b = 9$$; kéo theo, $$c = 8$$, hoặc $$c = 9$$, tương ứng.

– Nếu $$a = 2$$, từ $$(4)$$ ta có:

$$4(c - 5)b = c(b - 2);$$

suy ra, $$b(20 - 3c) = 2c$$. Vì thế, $$20 - 3c > 0$$; dẫn tới, $$c \le 6$$. Mà theo trên, $$c \ge 6$$, nên $$c = 6$$; kéo theo, $$b = 6$$.

Như vậy, trong trường hợp này, ta có:

$$(a, b, c, d) \in \{(1, 4, 8, 5); (1, 9, 9, 5); (2, 6, 6, 5)\}.$$

*Trường hợp 3:* $$b - a \;\vdots\; 5$$.

Khi đó, do $$1 \le b - a \le 8$$ nên $$b - a = 5$$; suy ra, $$b = a + 5$$. Do đó, $$(a, b) \in \{(1; 6); (2; 7); (3; 8); (4; 9)\}$$.

Mặt khác, do $$b - a = 5$$ nên từ $$(1)$$ ta có:

$$2(c - d)ab = cd;$$

suy ra, $$cd \;\vdots\; 2ab$$. Vì thế:

– Nếu $$(a, b) = (1, 6)$$ thì $$cd \;\vdots\; 12$$. Từ đây, với lưu ý $$9 \ge c > d \ge 1$$, suy ra

$$(c, d) \in \{(4; 3); (6; 2); (6; 4); (8; 3); (9; 4); (8; 6); (9; 8)\}.$$

– Nếu $$(a, b) = (2, 7)$$ thì $$cd \;\vdots\; 28$$; suy ra $$(c, d) \in \{(7; 4); (8; 7)\}$$.

– Nếu $$(a, b) = (3, 8)$$ thì $$cd \;\vdots\; 48$$; suy ra, $$(c, d) = (8, 6)$$.

– Nếu $$(a, b) = (4, 9)$$ thì $$cd \;\vdots\; 72$$; suy ra, $$(c, d) = (9, 8)$$.

Như vậy, trong trường hợp này, ta có:

$$\begin{aligned}
(a, b, c, d) \in \{&(1, 6, 4, 3); (1, 6, 6, 2); (1, 6, 6, 4); (1, 6, 8, 3); (1, 6, 9, 4); \\
&(1, 6, 8, 6); (1, 6, 9, 8); (2, 7, 7, 4); (2, 7, 8, 7); (3, 8, 8, 6); (4, 9, 9, 8)\}.
\end{aligned}$$

Bằng cách thử trực tiếp tất cả các bộ số thu được ở ba trường hợp nêu trên, ta được tất cả các bộ số cần tìm theo yêu cầu đề bài, là:

$$(1, 2, 5, 4); (1, 4, 8, 5); (1, 9, 9, 5); (2, 6, 6, 5); (1, 6, 4, 3); (1, 6, 6, 4); (4, 9, 9, 8).$$

### Bình luận và Nhận xét

Tất cả các lời giải Tòa soạn nhận được, từ bạn đọc, cho bài đã ra, đều là lời giải đúng.

**Lưu Thị Thanh Hà**

---

## P465

**(Mức B)** Cho tam giác nhọn $$ABC$$ và các đường cao $$AD, BE, CF$$. Gọi $$M, N$$ lần lượt là hình chiếu vuông góc của $$B, C$$ trên $$EF$$. Chứng minh rằng, $$DE + DF = MN$$.

### Lời giải *(dựa theo lời giải của các bạn Nguyễn Hữu Phúc, lớp 10T1, trường THPT chuyên Nguyễn Quang Diêu, Đồng Tháp, và Nguyễn Huy Hoàng, lớp 11T, trường THPT chuyên Lê Quý Đôn, Bình Định)*

Trước hết, ta nhắc lại hai kết quả cơ bản sau:

*Kết quả 1.* Cho tam giác nhọn $$XYZ$$, với ba đường cao $$XM, YN, ZP$$. Khi đó, $$MX, NY, PZ$$ tương ứng là phân giác trong của $$\angle PMN, \angle MNP, \angle NPM$$.

*Kết quả 2.* Giả sử đường tròn bàng tiếp góc $$X$$ của tam giác $$XYZ$$ tiếp xúc với cạnh $$YZ$$ tại $$X'$$. Khi đó:

$$YX' = \frac{YZ + ZX - XY}{2} \quad \text{và} \quad ZX' = \frac{YZ - ZX + XY}{2}.$$

*Trở lại bài toán.*

![Hình minh họa P465](/public/pi/tap5-so04/figures/fig12-p465.svg)

Theo Kết quả 1, $$DA$$ và $$FC$$ tương ứng là phân giác trong của $$\angle FDE$$ và $$\angle EFD$$. Từ đó, do $$DA \perp DB$$, $$FC \perp FB$$, nên $$DB$$ là phân giác ngoài của $$\angle FDE$$, và $$FB$$ là phân giác ngoài của $$\angle EFD$$. Suy ra, $$B$$ là tâm đường tròn bàng tiếp góc $$E$$ của tam giác $$DEF$$ (ký hiệu đường tròn này là $$(B)$$). $$(1)$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được $$C$$ là tâm đường tròn bàng tiếp góc $$F$$ của tam giác $$DEF$$ (ký hiệu đường tròn này là $$(C)$$). $$(2)$$

Gọi $$P$$ là hình chiếu vuông góc của $$B$$ trên $$FD$$, và gọi $$Q$$ là hình chiếu vuông góc của $$C$$ trên $$DE$$. Do $$BDF$$ và $$DCE$$ là các tam giác nhọn (dễ thấy), nên $$P$$ nằm trong đoạn $$FD$$, và $$Q$$ nằm trong đoạn $$DE$$. Vì thế, ta có:

$$DE + DF = DQ + EQ + DP + FP. \qquad (3)$$

Từ $$(1)$$ và $$(2)$$ suy ra, $$M$$ và $$P$$ tương ứng là tiếp điểm của $$(B)$$ với $$EF$$ và $$FD$$, $$N$$ và $$Q$$ tương ứng là tiếp điểm của $$(C)$$ với $$FE$$ và $$ED$$. Do đó, theo tính chất của hai tiếp tuyến cùng xuất phát từ một điểm, ta có $$FP = FM$$ và $$EQ = EN$$. Từ đây và $$(3)$$, ta được:

$$DE + DF = DQ + EN + DP + FM. \qquad (4)$$

Hơn nữa, theo Kết quả 2, ta có:

$$DP + DQ = \frac{EF + FD - DE}{2} + \frac{DE + EF - FD}{2} = EF. \qquad (5)$$

Từ $$(4)$$ và $$(5)$$, suy ra

$$DE + DF = EN + EF + FM = MN,$$

là điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tất cả các lời giải Tòa soạn nhận được, từ bạn đọc, cho bài đã ra, đều là lời giải đúng.

**Hạ Vũ Anh**

---

## P466

**(Mức B)** Cho các số dương $$a, b, c$$. Chứng minh rằng

$$(2a + b)\sqrt{\frac{b}{c + a}} + (2b + c)\sqrt{\frac{c}{a + b}} + (2c + a)\sqrt{\frac{a}{b + c}} > 2(a + b + c).$$

### Lời giải *(theo lời giải của tác giả bài toán)*

Theo bất đẳng thức trung bình cộng – trung bình nhân cho hai số thực dương, ta có:

$$\sqrt{b(c + a)} \le \frac{b + c + a}{2}.$$

Do đó

$$(2a + b)\sqrt{\frac{b}{c + a}} = \frac{b(2a + b)}{\sqrt{b(c + a)}} \ge \frac{2(2ab + b^2)}{a + b + c},$$

dấu đẳng thức xảy ra khi và chỉ khi $$b = c + a$$.

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được:

$$(2b + c)\sqrt{\frac{c}{a + b}} \ge \frac{2(2bc + c^2)}{a + b + c},$$

dấu đẳng thức xảy ra khi và chỉ khi $$c = a + b$$;

$$(2c + a)\sqrt{\frac{a}{b + c}} \ge \frac{2(2ca + a^2)}{a + b + c},$$

dấu đẳng thức xảy ra khi và chỉ khi $$a = b + c$$.

Từ đó, ký hiệu $$VT$$ là vế trái của bất đẳng thức cần chứng minh theo yêu cầu đề bài, ta có:

$$VT \ge \frac{2(a + b + c)^2}{a + b + c} = 2(a + b + c), \qquad (1)$$

dấu đẳng thức xảy ra khi và chỉ khi

$$\begin{cases} b = c + a \\ c = a + b \\ a = b + c. \end{cases} \qquad (2)$$

Giả sử $$(2)$$ xảy ra. Khi đó, ta có

$$a + b + c = 2(a + b + c),$$

suy ra, $$a + b + c = 0$$, là điều vô lý (do $$a, b, c > 0$$). Điều vô lý này cho thấy, $$(2)$$ không thể xảy ra. Do đó, dấu đẳng thức ở $$(1)$$ không thể xảy ra. Vì thế, ta có bất đẳng thức phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Bài đã ra là một sự tương tự hóa từ kết quả quen thuộc: *“Với mọi $$a, b, c > 0$$, ta luôn có:*

$$\sqrt{\frac{a}{b + c}} + \sqrt{\frac{b}{c + a}} + \sqrt{\frac{c}{a + b}} > 2.$$”

2. Rất tiếc, trong số các lời giải Tòa soạn đã nhận được, từ bạn đọc, cho bài đã ra, có một lời giải không đúng, do người giải bài chưa loại trừ được khả năng xảy ra dấu đẳng thức ở bất đẳng thức $$(1)$$ (trong lời giải trên đây).

**Võ Quốc Bá Cẩn**

---

## P467

**(Mức A)** Cho $$x, y$$ là các số thực thỏa mãn:

$$\left(\sqrt{x^2 + y} - y\right)\left(\sqrt{y^2 + x} + x\right) = y.$$

Chứng minh rằng, $$x = y$$.

### Lời giải *(dựa theo Đáp án do BBT cung cấp)*

Ta có:

$$\begin{aligned}
\left(\sqrt{x^2 + y} - y\right)\left(\sqrt{y^2 + x} + x\right) &= y \\
\Leftrightarrow \left(\sqrt{x^2 + y} - y\right)\left(\sqrt{y^2 + x} + x\right) &= x^2 + y - x^2 \\
\Leftrightarrow \left(\sqrt{x^2 + y} - y\right)\left(\sqrt{y^2 + x} + x - \sqrt{x^2 + y}\right) + \left(\sqrt{x^2 + y} + x\right)(x - y) &= 0. \qquad (1)
\end{aligned}$$

Xét hai trường hợp sau:

*Trường hợp 1.* $$\sqrt{y^2 + x} + \sqrt{x^2 + y} = 0$$.

Khi đó, hiển nhiên có

$$y^2 + x = x^2 + y = 0. \qquad (2)$$

Dễ dàng chứng minh được:

$$(2) \Leftrightarrow \left[\begin{array}{l} x = y = 0 \\ x = y = -1. \end{array}\right.$$

Vì thế, trong trường hợp này ta có $$x = y$$.

*Trường hợp 2.* $$\sqrt{y^2 + x} + \sqrt{x^2 + y} \neq 0$$.

Khi đó, ta có:

$$\begin{aligned}
(1) &\Leftrightarrow (x - y)\left(\frac{\left(\sqrt{x^2 + y} - y\right)(1 - x - y)}{\sqrt{y^2 + x} + \sqrt{x^2 + y}} + \left(\sqrt{x^2 + y} + x\right)\right) = 0 \\
&\Leftrightarrow \left[\begin{array}{l}
x = y \\
\dfrac{\left(\sqrt{x^2 + y} - y\right)(1 - x - y)}{\sqrt{y^2 + x} + \sqrt{x^2 + y}} + \sqrt{x^2 + y} + x = 0.
\end{array}\right.
\end{aligned}$$

Xét

$$\frac{\left(\sqrt{x^2 + y} - y\right)(1 - x - y)}{\sqrt{y^2 + x} + \sqrt{x^2 + y}} + \sqrt{x^2 + y} + x = 0. \qquad (3)$$

Ta có:

$$(3) \Leftrightarrow (1 - y)\sqrt{x^2 + y} + \sqrt{(x^2 + y)(y^2 + x)} + x\sqrt{y^2 + x} + x^2 + xy + y^2 = 0. \qquad (4)$$

Chỉ có thể xảy ra các trường hợp sau:

- *Trường hợp 2.1.* $$x \ge 0$$ và $$y \le 0$$.

Khi đó, $$1 - y \ge 1$$; vì thế, với lưu ý $$x^2 + xy + y^2 \ge 0$$ với mọi $$x, y \in \mathbb{R}$$, ta có:

$$(4) \Leftrightarrow \sqrt{x^2 + y} = \sqrt{(x^2 + y)(y^2 + x)} = x\sqrt{y^2 + x} = x^2 + xy + y^2 = 0. \qquad (5)$$

Vì $$x^2 + xy + y^2 = 0 \Leftrightarrow x = y = 0$$ nên

$$(5) \Leftrightarrow x = y = 0.$$

- *Trường hợp 2.2.* $$x \ge 0$$ và $$y \ge 0$$.

Viết lại $$(4)$$ dưới dạng tương đương

$$\sqrt{x^2 + y} + \sqrt{(x^2 + y)(y^2 + x)} - y\sqrt{x^2 + y} + x\sqrt{y^2 + x} + x^2 + xy + y^2 = 0. \qquad (6)$$

Vì $$x, y \ge 0$$ nên

$$\sqrt{(x^2 + y)(y^2 + x)} \ge y\sqrt{x^2 + y}.$$

Do đó

$$\begin{aligned}
(6) &\Leftrightarrow \sqrt{x^2 + y} = \sqrt{(x^2 + y)(y^2 + x)} - y\sqrt{x^2 + y} = x\sqrt{y^2 + x} = x^2 + xy + y^2 = 0 \\
&\Leftrightarrow x = y = 0.
\end{aligned}$$

- *Trường hợp 2.3.* $$x \le 0$$ và $$0 \le y \le 1$$.

Khi đó, ta có $$1 - y \ge 0$$ và

$$\sqrt{(x^2 + y)(y^2 + x)} \ge -x\sqrt{y^2 + x}.$$

Do đó

$$\begin{aligned}
(4) &\Leftrightarrow (1 - y)\sqrt{x^2 + y} = \sqrt{(x^2 + y)(y^2 + x)} + x\sqrt{y^2 + x} = x^2 + xy + y^2 = 0 \\
&\Leftrightarrow x = y = 0.
\end{aligned}$$

- *Trường hợp 2.4.* $$x \le 0$$ và $$y > 1$$.

Khi đó, ta có $$\sqrt{(x^2 + y)(y^2 + x)} \ge 1 > 0$$, và

$$(y - 1)\sqrt{x^2 + y} \le \frac{(y - 1)^2 + (x^2 + y)}{2} \le x^2 + xy + y^2.$$

Suy ra

$$\sqrt{(x^2 + y)(y^2 + x)} + x\sqrt{y^2 + x} + x^2 + xy + y^2 + (1 - y)\sqrt{x^2 + y} > 0,$$

mâu thuẫn với $$(4)$$.

Mâu thuẫn nhận được cho thấy, trường hợp này không xảy ra.

- *Trường hợp 2.5.* $$x \le 0$$ và $$y \le 0$$.

Trong trường hợp này, ta có $$1 - y \ge 1$$, và

$$-x\sqrt{y^2 + x} \le \frac{x^2 + (y^2 + x)}{2} \le x^2 + xy + y^2;$$

suy ra

$$x\sqrt{y^2 + x} + x^2 + xy + y^2 \ge 0.$$

Do đó

$$\begin{aligned}
(4) &\Leftrightarrow \sqrt{x^2 + y} = \sqrt{(x^2 + y)(y^2 + x)} = x\sqrt{y^2 + x} + x^2 + xy + y^2 = 0 \\
&\Leftrightarrow x = y = 0.
\end{aligned}$$

Tóm lại, kết quả xét năm trường hợp con trên đây cho thấy, trong trường hợp (lớn) 2 ta cũng có $$x = y$$.

Khẳng định của bài ra được chứng minh hoàn toàn.

### Bình luận và Nhận xét

Tòa soạn đã nhận được hai lời giải, từ bạn đọc, cho bài đã ra. Rất tiếc, trong hai lời giải đó, có một lời giải sai, do người giải bài đã *ngộ nhận* rằng “với $$a, b \in \mathbb{R}$$, từ $$ab = 0$$ suy ra *phải có* $$a = 0$$”.

**Lưu Thị Thanh Hà**

---

## P468

**(Mức A)** Cho số thực $$a > 1$$, và cho dãy số $$(x_n)$$ xác định bởi: $$x_1 = a$$, $$x_{n+1} = x_n^2$$ với mọi $$n \ge 1$$. Với mỗi số nguyên dương $$n$$, đặt

$$S_n = \sum_{k=0}^{n-1} \left(1 - \frac{k}{n}\right)\frac{x_{k+1}}{x_{k+2} - 1}.$$

Chứng minh rằng, dãy $$S_n$$ có giới hạn hữu hạn, và hãy tìm giới hạn đó.

### Lời giải *(của người chấm bài)*

Vì $$a > 1$$ nên từ hệ thức xác định dãy $$(x_n)$$ hiển nhiên có $$x_n > 1$$ với mọi $$n \ge 1$$.

Cũng từ hệ thức xác định dãy $$(x_n)$$, ta còn có

$$x_{n+1} - x_n = x_n(x_n - 1) \quad \text{với mọi } n \ge 1.$$

Suy ra

$$\begin{aligned}
\frac{x_n}{x_{n+1} - 1} &= \frac{x_n(x_n - 1)}{(x_{n+1} - 1)(x_n - 1)} \\
&= \frac{x_{n+1} - x_n}{(x_{n+1} - 1)(x_n - 1)} \\
&= \frac{1}{x_n - 1} - \frac{1}{x_{n+1} - 1},
\end{aligned}$$

với mọi $$n \ge 1$$. Do đó

$$\begin{aligned}
S_n &= \sum_{k=0}^{n-1}\left(1 - \frac{k}{n}\right)\left(\frac{1}{x_{k+1} - 1} - \frac{1}{x_{k+2} - 1}\right) \\
&= \sum_{k=0}^{n-1}\left(\frac{1}{x_{k+1} - 1} - \frac{1}{x_{k+2} - 1}\right) - \frac{1}{n}\sum_{k=0}^{n-1}\left(\frac{k}{x_{k+1} - 1} - \frac{k}{x_{k+2} - 1}\right) \\
&= \frac{1}{x_1 - 1} - \frac{1}{x_{n+1} - 1} - \frac{1}{n}\left(\frac{1}{x_2 - 1} + \dots + \frac{1}{x_n - 1} - \frac{n - 1}{x_{n+1} - 1}\right) \\
&= \frac{1}{x_1 - 1} - \frac{1}{n}\sum_{k=2}^{n+1}\frac{1}{x_k - 1}. \qquad (1)
\end{aligned}$$

Với mỗi $$n \ge 1$$, đặt $$T_n = \frac{1}{n}\sum_{k=2}^{n+1}\frac{1}{x_k - 1}$$. *(Lưu ý: ký hiệu ở bước kế tiếp theo bản in là $$T_n$$ là tổng $$\sum_{k=2}^{n+1}\frac{1}{x_k - 1}$$ để có $$\frac{T_n}{n}$$.)*

Dựa vào hệ thức xác định dãy $$(x_n)$$, bằng phương pháp quy nạp theo $$n$$, dễ dàng chứng minh được rằng, $$x_n = a^{2^{n-1}}$$ với mọi $$n \ge 1$$. Do đó, với lưu ý $$a > 1$$, theo bất đẳng thức Becnuli, ta có

$$x_n = (1 + (a - 1))^{2^{n-1}} \ge 1 + 2^{n-1} \cdot (a - 1).$$

Suy ra

$$T_n \le \frac{1}{a - 1}\left(\frac{1}{2} + \frac{1}{2^2} + \dots + \frac{1}{2^n}\right) = \frac{1}{a - 1} \cdot \frac{2^n - 2}{2^n - 1} < \frac{1}{a - 1},$$

với mọi $$n \ge 1$$. Do đó

$$0 < \frac{T_n}{n} < \frac{1}{n(a - 1)},$$

với mọi $$n \ge 1$$.

Mà

$$\lim_{n \to +\infty} 0 = \lim_{n \to +\infty} \frac{1}{n(a - 1)} = 0,$$

nên theo định lý kẹp, ta có

$$\lim_{n \to +\infty} \frac{T_n}{n} = 0, \quad \text{hay } \lim_{n \to +\infty} \frac{1}{n}\sum_{k=2}^{n+1}\frac{1}{x_k - 1} = 0. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ suy ra, dãy $$(S_n)$$ có giới hạn hữu hạn khi $$n \to +\infty$$, và

$$\lim_{n \to +\infty} S_n = \frac{1}{x_1 - 1} = \frac{1}{a - 1}.$$

### Bình luận và Nhận xét

1. Bài đã ra là một bài toán khá cơ bản về giới hạn của dãy số, mà số hạng tổng quát của nó có dạng một tổng. Để tìm giới hạn của một tổng, ta không có cách nào khác, ngoài cách phải rút gọn tổng đó. Có hai cách thông dụng để rút gọn một tổng; một là, gom nhóm, và hai là, dùng sai phân. Cách thứ hai chính là cách được sử dụng trong lời giải trên, để rút gọn tổng $$S_n$$. Ngoài cách này, còn có thể rút gọn tổng $$S_n$$ bằng cách sử dụng công thức số hạng tổng quát của dãy $$(x_n)$$, thay vào tổng đó các biểu thức của $$x_k$$, rồi thực hiện các tính toán. Làm theo cách vừa nêu, bạn sẽ phải xử lý các tính toán cồng kềnh.

2. Để khẳng định sự tồn tại và tính $$\lim_{n \to +\infty} \frac{T_n}{n}$$, ngoài cách sử dụng định lý kẹp, như ở lời giải trên, còn có thể sử dụng định lý trung bình Cesaro. Định lý được phát biểu như sau:

*Định lý trung bình Cesaro.* Nếu dãy $$(u_n)$$ là một dãy hội tụ, và $$\lim_{n \to +\infty} u_n = L$$, thì dãy $$\left(\frac{u_1 + u_2 + \dots + u_n}{n}\right)$$ cũng là một dãy hội tụ, và

$$\lim_{n \to +\infty} \frac{u_1 + u_2 + \dots + u_n}{n} = L.$$

Định lý trên có thể được chứng minh một cách đơn giản, bằng cách sử dụng định nghĩa giới hạn của một dãy số.

Việc vận dụng định lý Cesaro để khẳng định sự tồn tại và tính $$\lim_{n \to +\infty} \frac{T_n}{n}$$, xin dành cho bạn đọc.

**Trần Nam Dũng**

---

## P469

**(Mức A)** Cho lục giác $$ABCDEF$$ nội tiếp đường tròn $$(O)$$. Gọi $$K, L, N$$ tương ứng là tâm đường tròn Euler của các tam giác $$CDE, BCA, FAE$$. Gọi $$X, Y, Z$$ lần lượt là hình chiếu vuông góc của $$K, L, N$$ tương ứng trên $$AD, BE, CF$$. Chứng minh rằng, trung trực của các đoạn thẳng $$AX, EY, CZ$$ đồng quy.

### Lời giải *(dựa theo lời giải của bạn Trần Văn Quân, lớp 11 Toán 1, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên)*

Để giải bài đã ra, ta sẽ sử dụng kết quả quen thuộc sau:

*Bổ đề.* Cho tam giác $$ABC$$ với trực tâm $$H$$, nội tiếp đường tròn $$(O)$$. Gọi $$O'$$ là điểm đối xứng với $$O$$ qua $$CA$$. Khi đó $$\overrightarrow{BH} = \overrightarrow{OO'}$$.

Việc chứng minh Bổ đề trên xin dành cho bạn đọc.

*Trở lại bài toán.*

![Hình minh họa P469](/public/pi/tap5-so04/figures/fig13-p469.svg)

Gọi $$H, H_1$$ tương ứng là trực tâm của các tam giác $$AEC, ABC$$; gọi $$U$$ là tâm đường tròn Euler của tam giác $$AEC$$. Gọi $$V$$ là trung điểm của $$OU$$, và gọi $$O'$$ là điểm đối xứng với $$O$$ qua $$CA$$.

Áp dụng Bổ đề cho các tam giác $$AEC, ABC$$, ta được

$$\overrightarrow{EH} = \overrightarrow{OO'} = \overrightarrow{BH_1}.$$

Suy ra, $$\overrightarrow{EB} = \overrightarrow{HH_1}$$. $$(1)$$

Do $$L$$ và $$U$$ tương ứng là tâm đường tròn Euler của tam giác $$ABC$$ và tam giác $$AEC$$, nên $$L$$ là trung điểm của $$OH_1$$ và $$U$$ là trung điểm của $$OH$$. Vì thế

$$\overrightarrow{UL} = \frac{1}{2}\overrightarrow{HH_1} = \frac{1}{2}\overrightarrow{EB}. \qquad (2)$$

Gọi $$I, J$$ lần lượt là hình chiếu vuông góc của $$O, U$$ trên $$BE$$. Khi đó, theo $$(2)$$, ta có:

$$\overrightarrow{JY} = \overrightarrow{UL} = \frac{1}{2}\overrightarrow{EB} = \overrightarrow{EI}.$$

Suy ra $$EY$$ và $$IJ$$ có cùng trung điểm; gọi là $$T$$. Do $$T$$ là trung điểm của $$IJ$$ và $$V$$ là trung điểm của $$OU$$, nên

$$\overrightarrow{VT} = \frac{1}{2}\left(\overrightarrow{OI} + \overrightarrow{UJ}\right).$$

Từ đó, do $$OI$$ và $$UJ$$ cùng vuông góc với $$BE$$, suy ra $$VT \perp BE$$. Điều này cho thấy, trung trực của $$EY$$ đi qua trung điểm $$V$$ của $$OU$$.

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được rằng, trung trực của $$AX$$ và trung trực của $$CZ$$ cùng đi qua $$V$$. Vì vậy, ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tất cả các lời giải Tòa soạn nhận được, từ bạn đọc, cho bài đã ra, đều là lời giải đúng.

**Hạ Vũ Anh**

---

## P470

**(Mức A)** Cho số nguyên dương $$d$$, và $$d$$ số thực $$u_1, u_2, \dots, u_d$$. Với mỗi tập con khác rỗng $$T$$ của tập hợp $$\{1; 2; \dots; d\}$$, ký hiệu $$\lvert T\rvert$$ là số phần tử của tập $$T$$, và $$u_T$$ là tổng của tất cả các số $$u_i$$ mà $$i \in T$$. Chứng minh rằng

$$\sum_{\substack{T \subset \{1; 2; \dots; d\} \\ T \neq \emptyset}} (-1)^{d - \lvert T\rvert} u_T^d = d! u_1 u_2 \cdots u_d.$$

*(Tổng ở vế trái lấy qua tất cả các tập con khác rỗng $$T$$ của $$\{1; 2; \dots; d\}$$.)*

### Lời giải *(dựa theo Đáp án do BBT cung cấp)*

Trước hết, ta chứng minh kết quả sau:

*Bổ đề.* Cho số nguyên dương $$d \ge 2$$. Với mỗi tập con $$T$$ *(kể cả tập rỗng)* của tập hợp $$\{1; 2; \dots; d\}$$, ký hiệu $$\lvert T\rvert$$ là số phần tử của tập $$T$$. Khi đó, với mọi số thực $$x, u_1, u_2, \dots, u_d$$, ta luôn có:

$$\sum_{T \subset \{1; 2; \dots; d\}} (-1)^{d - \lvert T\rvert}(x + u_T)^d = d! u_1 u_2 \cdots u_d, \qquad (1)$$

trong đó, tổng ở vế trái lấy qua tất cả các tập con $$T$$ *(kể cả tập rỗng)* của $$\{1; 2; \dots; d\}$$, và $$u_T$$ là tổng của tất cả các số $$u_i$$ mà $$i \in T$$.

*Chứng minh.* Trong phần trình bày dưới đây, khi đề cập tới các tập con (của một tập hợp nào đó) mà không có lưu ý gì, ta hiểu rằng, trong số các tập con ấy có cả tập rỗng.

Ta sẽ chứng minh $$(1)$$ bằng phương pháp quy nạp theo $$d \ge 2$$.

Với mỗi số nguyên dương $$d \ge 2$$, ký hiệu $$S_d$$ là tổng ở vế trái của $$(1)$$.

Với $$d = 2$$, ta có

$$S_2 = x^2 - (x + u_1)^2 - (x + u_2)^2 + (x + u_1 + u_2)^2 = 2! u_1 u_2,$$

với mọi $$x, u_1, u_2 \in \mathbb{R}$$.

Vì thế, $$(1)$$ là đẳng thức đúng, với $$d = 2$$.

Giả sử đã có $$(1)$$ đúng với $$d = k$$, $$k \ge 2$$; nghĩa là, ta có:

$$S_k = k! u_1 u_2 \cdots u_k, \qquad (2)$$

với mọi $$x, u_1, u_2, \dots, u_k \in \mathbb{R}$$.

Xét $$d = k + 1$$; ta sẽ chứng minh

$$S_{k+1} = (k + 1)! u_1 u_2 \cdots u_{k+1}, \qquad (3)$$

với mọi $$x, u_1, u_2, \dots, u_{k+1} \in \mathbb{R}$$.

Thật vậy, do $$x, u_1, u_2, \dots, u_{k+1}$$ đôi một độc lập với nhau (nghĩa là, giá trị của mỗi số không bị ràng buộc bởi giá trị của bất cứ số nào khác, trong các số còn lại) nên có thể coi $$S_{k+1}$$ là một hàm số, xác định trên $$\mathbb{R}$$, của biến số $$u_1$$ ($$x, u_2, \dots, u_{k+1}$$ là các tham số của hàm số ấy). Để thể hiện điều này, ta ký hiệu lại $$S_{k+1}$$ bởi $$S_{k+1}(u_1)$$. Dễ thấy, hàm số $$S_{k+1}(u_1)$$ có đạo hàm tại mọi điểm thuộc $$\mathbb{R}$$, và với $$x, u_2, u_3, \dots, u_{k+1}$$ tùy ý thuộc $$\mathbb{R}$$, ta có:

$$\begin{aligned}
S'_{k+1}(u_1) &= \left(\sum_{\substack{T \subset \{1; 2; \dots; k+1\} \\ T \supset \{1\}}} (-1)^{(k+1) - \lvert T\rvert}(x + u_T)^{k+1}\right)' \\
&= (k + 1) \cdot \sum_{\substack{T \subset \{1; 2; \dots; k+1\} \\ T \supset \{1\}}} (-1)^{(k+1) - \lvert T\rvert}(x + u_T)^k, \qquad (4)
\end{aligned}$$

với mọi $$u_1 \in \mathbb{R}$$.

Với mỗi $$i = 1, 2, \dots, k$$, đặt $$v_i = u_{i+1}$$ ta có:

$$\sum_{\substack{T \subset \{1; 2; \dots; k+1\} \\ T \supset \{1\}}} (-1)^{(k+1) - \lvert T\rvert}(x + u_T)^k = \sum_{T' \subset \{1; 2; \dots; k\}} (-1)^{k - \lvert T'\rvert}(x + u_1 + v_{T'})^k, \qquad (5)$$

trong đó, $$v_{T'}$$ ký hiệu tổng của tất cả các số $$v_i$$ mà $$i \in T'$$.

Theo giả thiết quy nạp, đẳng thức $$(2)$$ đúng với mọi nhóm $$k + 1$$ số thực; do đó, áp dụng $$(2)$$ cho $$k + 1$$ số thực $$x + u_1, v_1, v_2, \dots, v_k$$, ta được:

$$\sum_{T' \subset \{1; 2; \dots; k\}} (-1)^{k - \lvert T'\rvert}(x + u_1 + v_{T'})^k = k! v_1 v_2 \cdots v_k = k! u_2 u_3 \cdots u_{k+1}. \qquad (6)$$

Từ $$(4)$$, $$(5)$$ và $$(6)$$, suy ra

$$S'_{k+1}(u_1) = (k + 1)! u_2 u_3 \cdots u_{k+1}.$$

Vì thế, với $$x, u_2, u_3, \dots, u_{k+1}$$ tùy ý thuộc $$\mathbb{R}$$, ta có:

$$S_{k+1}(u_1) = (k + 1)! u_1 u_2 u_3 \cdots u_{k+1} + C,$$

trong đó, $$C$$ là một hằng số, với mọi $$u_1 \in \mathbb{R}$$.

Trong đẳng thức vừa nêu trên, cho $$u_1 = 0$$ ta được $$C = S_{k+1}(0)$$; do đó, với $$x, u_2, u_3, \dots, u_{k+1}$$ tùy ý thuộc $$\mathbb{R}$$, ta có:

$$S_{k+1}(u_1) = (k + 1)! u_1 u_2 u_3 \cdots u_{k+1} + S_{k+1}(0),$$

với mọi $$u_1 \in \mathbb{R}$$.

Dễ thấy, có thể phân chia tất cả các tập con của tập $$\{1; 2; \dots; k+1\}$$ thành các cặp, đôi một rời nhau, sao cho hai tập con thuộc cùng một cặp khi và chỉ khi có đúng một trong hai tập ấy chứa $$1$$, và khi bỏ $$1$$ ra khỏi tập này, ta sẽ nhận được tập còn lại. $$(7)$$

Với $$X, Y$$ là hai tập con thuộc cùng một cặp, do $$\lvert X\rvert$$ và $$\lvert Y\rvert$$ hơn kém nhau $$1$$ đơn vị nên $$(-1)^{(k+1) - \lvert X\rvert}$$ và $$(-1)^{(k+1) - \lvert Y\rvert}$$ là hai số đối nhau; do đó, $$(-1)^{(k+1) - \lvert X\rvert}(x + u_X)^{k+1}$$ và $$(-1)^{(k+1) - \lvert Y\rvert}(x + u_Y)^{k+1}$$ là hai số đối nhau, khi $$u_1 = 0$$. $$(8)$$

Từ $$(7)$$ và $$(8)$$ hiển nhiên suy ra $$S_{k+1}(0) = 0$$.

Do đó

$$S_{k+1} = (k + 1)! u_1 u_2 \cdots u_{k+1},$$

với mọi $$x, u_1, u_2, \dots, u_{k+1} \in \mathbb{R}$$.

$$(3)$$ được chứng minh; và vì thế, theo nguyên lý quy nạp, Bổ đề được chứng minh.

Viết lại $$(1)$$ dưới dạng:

$$(-1)^d x^d + \sum_{\substack{T \subset \{1; 2; \dots; d\} \\ T \neq \emptyset}} (-1)^{d - \lvert T\rvert}(x + u_T)^d = d! u_1 u_2 \cdots u_d.$$

Từ đó, cho $$x = 0$$, ta được đẳng thức phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tòa soạn đã nhận được đúng một lời giải, từ bạn đọc, cho bài đã ra. Rất tiếc, lời giải đó là một lời giải sai, do người giải bài ngộ nhận rằng, chỉ cần chứng minh đẳng thức của đề bài cho trường hợp $$u_1, u_2, \dots, u_d$$ là các số nguyên dương.

**Nguyễn Khắc Minh**

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **Phổ thông Dân lập Archimedes Đông Anh**, Tp. Hà Nội: *Lại Phúc Anh* (lớp 6C2; P463), *Trần Anh Đức* (lớp 6C2; P462, P466), *Nguyễn Minh Long* (lớp 6C2; P463).
- Trường **THCS Archimedes Academy**, Tp. Hà Nội: *Bùi Minh Đức* (lớp 9C1; P466), *Tạ Ngọc Hiển* (lớp 8C1; P466), *Hoàng Anh Khôi* (lớp 8C1; P466), *Nguyễn Trần Kiên* (lớp 8C1; P466), *Nguyễn Đức Minh Phúc* (lớp 8C1; P466), *Nguyễn Đức Trung* (lớp 9C1; P466).
- Trường **THCS An Tảo**, Tp. Hưng Yên, tỉnh Hưng Yên: *Nguyễn Văn Khiêm* (lớp 9C; P466).
- Trường **THCS Trần Hưng Đạo**, Tp. Tây Ninh, tỉnh Tây Ninh: *Ngô Quốc Tài* (lớp 9A1; P466).

**KHỐI THPT**

- Trường **THPT chuyên Hùng Vương**, tỉnh Bình Dương: *Nguyễn Minh Thành* (lớp 10T1; P465, P466).
- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Bình Định: *Nguyễn Huy Hoàng* (lớp 11T; P464, P465, P468, P469).
- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Lê Nhật Khôi* (lớp 10T1; P465), *Nguyễn Hữu Phúc* (lớp 10T1; P465).
- Trường **THPT chuyên Nguyễn Huệ**, Tp. Hà Nội: *Lê Ngọc Tùng* (lớp 10T1; P465, P466).
- Trường **THCS–THPT Nguyễn Tất Thành**, Tp. Hà Nội: *Trần Văn Toàn* (lớp 12A2; P468).
- Trường **THPT Gia Định**, Tp. Hồ Chí Minh: *Nguyễn Hà Ngọc Uyên* (lớp 10CT; P465).
- Trường **THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Trần Văn Quân* (lớp 11 Toán 1; P463, P464, P465, P466, P467, P468, P469).
- Trường **THPT chuyên Thăng Long**, tỉnh Lâm Đồng: *Bùi Thị Quỳnh Hương* (lớp 10 Toán; P461, P463, P465).
- Trường **Phổ thông Duy Tân**, tỉnh Phú Yên: *Phan Vĩnh Tiến* (lớp 11QT3; P465).
- Trường **THPT chuyên Lê Quý Đôn**, tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 11 Toán; P466).
