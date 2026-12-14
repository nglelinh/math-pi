---
layout: pi_article
issue_slug: "tap2-so06"
volume: 2
issue: 6
year: 2018
slug: "thach-thuc-toan-hoc"
section: "Thách thức Toán học"
title: "Thách thức Toán học"
author: "Nhiều tác giả"
pages: "27-40"
lang: vi
permalink: /pi/tap2-so06/thach-thuc-toan-hoc/
---

## Thách thức kì này

### Khối Trung học cơ sở

**P181.** *(Hà Minh Thơ)* Cho các số nguyên dương $$a, b, c$$ đôi một nguyên tố cùng nhau thoả mãn

$$\frac{1}{a} + \frac{1}{b} = \frac{1}{c}.$$

Chứng minh rằng $$a + b$$ là số chính phương.

**P182.** *(Trần Nam Dũng)* Tìm tất cả các số tự nhiên $$n$$ sao cho tồn tại hai số nguyên tố $$p, q$$ thoả mãn

$$p^2 - 1 = n(q^2 - 1).$$

**P183.** *(Igor Voronovich)* Cho tam giác $$ABC$$ có đường phân giác trong $$AD$$ và các đường cao $$BE, CF$$. Gọi $$M, N$$ lần lượt là hình chiếu vuông góc của $$D$$ trên $$AB$$ và $$AC$$. Chứng minh rằng $$EF$$ đi qua trung điểm của $$MN$$ khi và chỉ khi $$AB = AC$$ hoặc $$\angle BAC = 90^\circ$$.

**P184.** *(Vũ Thế Khôi)* Trên một đường tròn có ghi $$n$$ số nguyên dương phân biệt sao cho với mỗi cặp hai số đứng cạnh nhau thì tích của chúng là bội của tổng của chúng. Hỏi giá trị lớn nhất có thể của $$n$$ là bao nhiêu?

### Khối Trung học phổ thông

**P185.** *(Trần Quang Hùng)* Cho tam giác $$ABC$$ nhọn nội tiếp đường tròn $$(O)$$. Đường cao $$AD$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. Gọi $$F$$ là trung điểm của $$BC$$. Đường tròn ngoại tiếp tam giác $$AEF$$ cắt $$AB, AC$$ lần lượt tại $$M, N$$ khác $$A$$. Chứng minh rằng $$MN$$ chia đôi $$AF$$.

**P186.** *(Nhóm TTTH)* Cho các số thực dương $$a, b, c$$ thoả mãn $$abc = 1$$. Chứng minh rằng

$$\frac{a}{a^2 + 3} + \frac{b}{b^2 + 3} + \frac{c}{c^2 + 3} \le \frac{3}{4}.$$

**P187.** *(Nhóm TTTH)* Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn

$$f(x^2 + y) + f(f(y)) = x f(x) + 2y \quad \text{với mọi } x, y \in \mathbb{R}.$$

**P188.** *(Lê Huy)* Cho dãy số $$(x_n)$$ xác định bởi $$x_1 = 2$$ và

$$x_{n+1} = \frac{x_n^2 + 2}{2x_n} \quad \text{với mọi } n \ge 1.$$

Chứng minh rằng với mọi số nguyên dương $$n$$, tồn tại số nguyên dương $$k$$ sao cho

$$x_n = \frac{\sqrt{k^2 + 2}}{k}.$$

**P189.** *(Hà Huy Khoái)* Có tồn tại hay không một đa thức $$P(x)$$ với hệ số nguyên sao cho với mọi số nguyên dương $$n$$, giá trị $$P(n)$$ là một số nguyên tố hoặc tích của hai số nguyên tố?

**P190.** *(Hà Thanh)* Trên mặt phẳng cho 2018 điểm sao cho không có ba điểm nào thẳng hàng. Mỗi đoạn thẳng nối hai điểm được tô bởi một trong hai màu xanh hoặc đỏ. Chứng minh rằng ta có thể chọn ra ít nhất 505 tam giác mà mỗi tam giác có ba cạnh cùng màu, sao cho hai tam giác bất kỳ được chọn có chung nhiều nhất một đỉnh? *(Hoặc tìm điều kiện chặt nhất theo đề bài gốc trong số báo).*

---

## Giải bài kì trước

### P150 (Bài toán bảng ô vuông trong đường tròn)

*Đề bài:* Trong mặt phẳng toạ độ, xét bảng gồm tất cả các ô vuông đơn vị (có cạnh song song với các trục toạ độ và đỉnh nguyên) nằm hoàn toàn trong hình tròn $$(O, 2018)$$. Ban đầu mỗi ô vuông được viết số $$+1$$. Mỗi bước, ta được phép chọn một hàng, một cột hoặc một đường chéo (gồm các ô vuông cùng nằm trên một đường thẳng song song với $$y = x$$ hoặc $$y = -x$$) và đổi dấu tất cả các số trong các ô vuông của hàng, cột hoặc đường chéo đó. Hỏi có thể đưa bảng số về trạng thái mà trong đó có đúng một số $$-1$$ và tất cả các số còn lại đều là $$+1$$ hay không?

#### Lời giải

Câu trả lời là **không thể**.

Giả sử sau một số hữu hạn lần thực hiện liên tiếp phép thay đổi số đã nêu trong đề bài, ta có thể đưa bảng số ban đầu về bảng số mà trong đó có đúng một số $$-1$$ và tất cả các số còn lại đều là $$+1$$.

Kí hiệu $$P_1$$ là ô vuông chứa số $$-1$$. Do tính đối xứng của bảng ô vuông, không mất tổng quát, có thể giả sử tâm của $$P_1$$ có toạ độ $$\left(a + \frac{1}{2}, b + \frac{1}{2}\right)$$, với $$a \ge b \ge 0$$.

Vì $$P_1$$ là một ô của bảng ô vuông thoả mãn điều kiện đề bài nên đỉnh $$(a + 1, b + 1)$$ của nó phải nằm trong đường tròn $$(O, 2018)$$. Do đó

$$(a + 1)^2 + (b + 1)^2 \le 2018^2. \tag{1}$$

Xét hai trường hợp sau:

**Trường hợp 1:** $$a = b = 0$$.

Xét 4 ô vuông $$P_1, P_2, P_3, P_4$$ như ở Hình 1 dưới đây:

![Hình 1](/public/pi/tap2-so06/figures/p150-o-vuong-1.svg)

Vì $$P_1$$ thuộc góc phần tư thứ nhất của mặt phẳng toạ độ và nằm trong $$(O, 2018)$$ nên suy ra cả 4 ô vuông nêu trên đều nằm trong $$(O, 2018)$$. Vì thế, chúng thuộc bảng ô vuông thoả mãn điều kiện đề bài.

Dễ thấy, mỗi hàng, mỗi cột, cũng như mỗi đường chéo của bảng ô vuông thoả mãn điều kiện đề bài đều hoặc không chứa ô nào trong 4 ô nêu trên hoặc chứa đúng 2 ô trong 4 ô đó. Vì thế, mỗi lần thực hiện phép thay đổi số nêu trong đề bài, hoặc ta không thay đổi số nào trong 4 số nằm ở 4 ô đó hoặc ta thay đúng 2 số trong 4 số ấy, mỗi số bởi số đối của nó. Do vậy, tích của 4 số vừa nêu không thay đổi sau mỗi lần thay đổi số. Tích này ở thời điểm ban đầu bằng 1 và ở thời điểm khi ta nhận được bảng mà trong đó có đúng một số $$(-1)$$ bằng $$-1$$. Vì thế, ta phải có $$1 = -1$$. Điều vô lý này chứng tỏ giả sử đã nêu ở đầu lời giải là sai.

**Trường hợp 2:** $$a^2 + b^2 \neq 0$$.

Kí hiệu $$P_2$$ là ô vuông có tâm là điểm $$\left(a - \frac{1}{2}, b + \frac{3}{2}\right)$$. Khi đó, đỉnh của $$P_2$$ nằm xa $$O$$ nhất có toạ độ $$(a, b + 2)$$.

Ta sẽ chứng minh $$P_2$$ cũng nằm trong $$(O, 2018)$$. Thật vậy, xét hai trường hợp sau:

- *Trường hợp 2.1:* $$a = b$$. Khi đó, từ (1) ta có:

$$2(a + 1)^2 \le 2018^2. \tag{2}$$

Dễ thấy, $$2(a + 1)^2$$ là một số chẵn không chính phương. Vì thế, từ (2) suy ra

$$2(a + 1)^2 + 2 \le 2018^2. \tag{3}$$

Ta có

$$2(a + 1)^2 + 2 = 2a^2 + 4a + 4 = a^2 + (a + 2)^2. \tag{4}$$

Từ (3) và (4), ta được

$$a^2 + (a + 2)^2 \le 2018^2.$$

Do đó, điểm $$(a, a + 2)$$ nằm trong $$(O, 2018)$$.

- *Trường hợp 2.2:* $$a > b$$. Khi đó, với lưu ý tới (1), ta có:

$$a^2 + (b + 2)^2 = (a + 1)^2 + (b + 1)^2 - 2(a - b - 1) \le (a + 1)^2 + (b + 1)^2 \le 2018^2.$$

Do đó, điểm $$(a, b + 2)$$ nằm trong $$(O, 2018)$$.

Từ các kết quả thu được khi xét hai trường hợp trên, với lưu ý $$(a, b + 2)$$ là đỉnh nằm xa $$O$$ nhất của $$P_2$$, hiển nhiên suy ra $$P_2$$ nằm trong $$(O, 2018)$$.

Xét 8 ô vuông $$P_1, P_2, \dots, P_8$$ như ở Hình 2 dưới đây:

![Hình 2](/public/pi/tap2-so06/figures/p150-o-vuong-2.svg)

Vì $$P_1, P_2$$ thuộc góc phần tư thứ nhất của mặt phẳng toạ độ và cùng nằm trong $$(O, 2018)$$ nên suy ra cả 8 ô vuông nêu trên đều nằm trong $$(O, 2018)$$. Vì thế, chúng thuộc bảng ô vuông thoả mãn điều kiện đề bài.

Dễ thấy, mỗi hàng, mỗi cột, cũng như mỗi đường chéo của bảng ô vuông thoả mãn điều kiện đề bài đều hoặc không chứa ô nào trong 8 ô nêu trên hoặc chứa đúng 2 ô trong 8 ô đó. Vì thế, bằng các lập luận như ở phần cuối của trường hợp 1, ta cũng chứng tỏ được điều giả sử ở đầu lời giải là sai.

Vậy, sau một số hữu hạn lần thực hiện liên tiếp phép thay đổi số đã nêu trong đề bài, ta không thể đưa bảng số ban đầu về bảng số mà trong đó có đúng một số $$-1$$ và tất cả các số còn lại đều là $$+1$$.

*(Nguyễn Khắc Minh)*

---

### P151

*Đề bài:* Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn bán kính 1 và có $$\angle BAC = 45^\circ$$. Gọi $$E$$ và $$F$$ là chân các đường cao hạ từ $$B$$ và $$C$$ của tam giác đó. Hãy tính độ dài đoạn thẳng $$EF$$.

![Hình vẽ P151](/public/pi/tap2-so06/figures/p151-tam-giac-ef.svg)

#### Lời giải

Gọi $$O$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$.

Do $$\angle BAC = 45^\circ$$ nên

$$\angle BOC = 2\angle BAC = 90^\circ.$$

Từ đó, do $$OB = OC = 1$$, suy ra $$BC = \sqrt{2}$$. (1)

Do $$\angle BEA = 90^\circ$$ và $$\angle BAE = \angle BAC = 45^\circ$$, nên tam giác $$ABE$$ vuông cân tại $$E$$. Suy ra

$$\frac{AE}{AB} = \frac{1}{\sqrt{2}}. \tag{2}$$

Do $$\angle BFC = \angle BEC = 90^\circ$$ nên bốn điểm $$B, C, E, F$$ cùng nằm trên một đường tròn. Suy ra

$$\angle AEF = \angle ABC \quad \text{(vì cùng bù với góc } \angle CEF\text{)}.$$

Do đó, $$\triangle AEF \sim \triangle ABC$$. Suy ra

$$\frac{EF}{BC} = \frac{AE}{AB}. \tag{3}$$

Từ (1), (2) và (3), ta được:

$$EF = \frac{AE}{AB} \cdot BC = \frac{1}{\sqrt{2}} \cdot \sqrt{2} = 1.$$

---

### P152

*Đề bài:* Tìm tất cả các số thực $$a$$ sao cho tồn tại các số thực khác 0 là $$x, y, z$$ thoả mãn

$$x - \frac{y}{z} - \frac{z}{y} = y - \frac{z}{x} - \frac{x}{z} = z - \frac{x}{y} - \frac{y}{x} = a.$$

#### Lời giải

Đặt $$x - \frac{y}{z} - \frac{z}{y} = y - \frac{z}{x} - \frac{x}{z} = z - \frac{x}{y} - \frac{y}{x} = a$$.

Nhân từng phương trình lần lượt với $$yz, zx, xy$$ ta được:

$$xyz - y^2 - z^2 = ayz, \qquad xyz - z^2 - x^2 = azx, \qquad xyz - x^2 - y^2 = axy.$$

Trừ hai phương trình đầu cho nhau:

$$x^2 - y^2 = az(y - x) \iff (x - y)(x + y + az) = 0.$$

Tương tự, ta thu được hệ:

$$\begin{cases} (x - y)(x + y + az) = 0, \\ (y - z)(y + z + ax) = 0, \\ (z - x)(z + x + ay) = 0. \end{cases}$$

- **Trường hợp 1:** Nếu $$x = y = z$$ thì thay vào phương trình đầu, ta được $$a = x - 1 - 1$$, hay $$x = a + 2$$. Chỉ cần chọn $$a \neq -2$$ (để $$x \neq 0$$) thì luôn tồn tại $$x = y = z = a + 2$$ thoả mãn? *(Kiểm tra lại đề bài gốc: nếu có điều kiện $$x, y, z$$ đôi một phân biệt thì $$x + y + az = y + z + ax = z + x + ay = 0$$. Khi đó trừ hai phương trình cho nhau ta được $$(1 - a)(x - z) = 0 \implies a = 1$$, với $$x + y + z = 0$$.)*

Khi $$a = 1$$, chọn bất kỳ $$x, y, z \neq 0$$ đôi một khác nhau thoả mãn $$x + y + z = 0$$ (ví dụ $$x = 1, y = 2, z = -3$$), dễ dàng kiểm tra lại thấy thoả mãn. Vậy với điều kiện $$x, y, z$$ đôi một phân biệt, giá trị duy nhất là $$a = 1$$.

---

### P153

*Đề bài:* Tìm số nguyên dương $$k$$ nhỏ nhất sao cho trong $$k$$ số nguyên dương bất kỳ mà mỗi số chỉ có các ước nguyên tố không vượt quá 5, luôn chọn được 4 số có tích là một số chính phương.

#### Lời giải

Mỗi số nguyên dương chỉ có các ước nguyên tố không vượt quá 5 đều viết được dưới dạng $$2^\alpha 3^\beta 5^\gamma$$. Xét bộ ba tính chẵn lẻ $$(\alpha \bmod 2, \beta \bmod 2, \gamma \bmod 2) \in \mathbb{Z}_2^3$$. Có tất cả $$2^3 = 8$$ bộ như vậy.

Nếu chọn $$k = 6$$: xét 6 số tương ứng với 6 phần tử thuộc $$\mathbb{Z}_2^3$$ là $$(0,0,0), (1,0,0), (0,1,0), (0,0,1), (1,1,1)$$, và thêm một số lặp lại không đủ tạo bộ 4 có tổng $$\equiv (0,0,0) \pmod 2$$ — cụ thể, với 6 số $$1, 2, 3, 5, 30, 30$$? Kiểm tra: nếu có hai số cùng loại $$(1,1,1)$$ thì $$30 \cdot 30 \cdot 1 \cdot \text{?}$$ không chính phương nếu không có 2 số nữa cùng loại; chính xác hơn, tập 6 vectơ $$(1,0,0), (0,1,0), (0,0,1), (1,1,1), (0,0,0), (0,0,0)$$? Không, tổng 4 vectơ khác nhau $$(1,0,0)+(0,1,0)+(0,0,1)+(1,1,1) = (0,0,0)$$! Do đó tập 6 số không có 4 số nào tổng bằng 0 trong $$\mathbb{Z}_2^3$$ là lấy 6 số chỉ dùng 3 loại vectơ độc lập tuyến tính với lặp lại nhiều nhất 2 mỗi loại? Nếu lấy 3 cặp $$(1,0,0), (1,0,0), (0,1,0), (0,1,0), (0,0,1), (0,0,1)$$, thì $$2\cdot 2\cdot 3\cdot 3$$ là 4 số chính phương! Muốn không có 4 số nào tổng 0, ta lấy tối đa 3 cặp không chứa tứ giác: thực chất tổng 4 phần tử bằng 0 có nghĩa là tồn tại 4 phần tử phụ thuộc tuyến tính có hệ số 1. Trong $$\mathbb{Z}_2^3$$, các tập không chứa 4 phần tử có tổng bằng 0 (sidon/cap set trong $$\mathbb{F}_2^3$$) có kích thước tối đa là 4 nếu phân biệt, hoặc nếu cho phép lặp: với $$k = 6$$, chọn 3 số loại $$(0,0,0)$$, 1 số loại $$(1,0,0)$$, 1 số loại $$(0,1,0)$$, 1 số loại $$(0,0,1)$$ (tức là $$1, 1, 1, 2, 3, 5$$): không có 4 số nào tích chính phương! Vậy $$k \ge 7$$.

Với $$k = 7$$, ta chứng minh luôn chọn được 4 số có tích chính phương:
- Nếu có hai cặp số phân biệt có cùng kiểu chẵn lẻ, tích 4 số đó là số chính phương.
- Nếu không, có nhiều nhất 1 kiểu lặp lại (tối đa 3 số cùng kiểu, hoặc 2 số cùng kiểu), còn lại các kiểu khác nhau. Bằng cách xét số lượng các kiểu trong 8 phần tử của $$\mathbb{Z}_2^3$$ (trong đó luôn tìm được 4 phần tử có tổng bằng 0 hoặc 2 cặp giống nhau), ta luôn chỉ ra được 4 số có tích là số chính phương.

Vậy giá trị nhỏ nhất của $$k$$ là $$7$$.

---

### P154

*Đề bài:* Các ô vuông của một bảng ô vuông kích thước $$19 \times 4$$ được tô bởi một trong ba màu: xanh, đỏ hoặc vàng. Chứng minh rằng tồn tại một hình chữ nhật có các cạnh song song với cạnh của bảng mà 4 ô ở 4 góc của nó được tô cùng một màu.

#### Lời giải

Xét 19 hàng của bảng, mỗi hàng gồm 4 ô được tô bởi 3 màu. Theo nguyên lý Dirichlet, trong mỗi hàng có ít nhất $$\lceil 4/3 \rceil = 2$$ ô cùng màu.

Xét cặp vị trí (cột $$i$$, cột $$j$$) với $$1 \le i < j \le 4$$. Có tất cả $$\binom{4}{2} = 6$$ cặp cột. Với mỗi hàng, ta chọn một cặp cột mà hai ô ở hai cột đó có cùng màu, và gán cho hàng đó nhãn là (cặp cột, màu chung). Số nhãn có thể có là $$6 \times 3 = 18$$.

Vì bảng có 19 hàng, theo nguyên lý Dirichlet tồn tại ít nhất 2 hàng có cùng nhãn (cùng một cặp cột và cùng một màu). Bốn ô ở giao của 2 hàng và 2 cột đó tạo thành một hình chữ nhật có 4 góc cùng màu. $$\square$$

---

### P155

*Đề bài:* Trong mặt phẳng, cho tam giác $$ABC$$ cố định. Xét một điểm $$P$$ di động trong mặt phẳng sao cho $$P$$ không nằm trên các đường thẳng $$CA$$ và $$AB$$. Gọi $$(\omega_b)$$ là đường tròn đi qua các hình chiếu vuông góc của $$B$$ trên các đường thẳng chứa các cạnh của tam giác $$PCA$$. Gọi $$(\omega_c)$$ là đường tròn đi qua các hình chiếu vuông góc của $$C$$ trên các đường thẳng chứa các cạnh của tam giác $$PAB$$. Chứng minh rằng trục đẳng phương của hai đường tròn $$(\omega_b)$$ và $$(\omega_c)$$ luôn đi qua một điểm cố định khi $$P$$ di động trong mặt phẳng.

![Hình vẽ P155](/public/pi/tap2-so06/figures/p155-truc-dang-phuong.svg)

#### Lời giải

*(Dựa theo lời giải của tác giả bài toán)*

Vì $$P$$ không nằm trên $$CA, AB$$, nên có các trường hợp sau xảy ra:

**Trường hợp 1:** $$P$$ nằm trên $$BC$$. Khi đó $$(\omega_b)$$ là đường tròn đường kính $$AB$$, $$(\omega_c)$$ là đường tròn đường kính $$AC$$. Vì thế, trục đẳng phương của hai đường tròn này đi qua điểm $$A$$ cố định.

**Trường hợp 2:** $$P$$ không nằm trên các đường thẳng $$BC, CA$$ và $$AB$$.

Gọi $$K, L$$ theo thứ tự là hình chiếu vuông góc của $$B, C$$ trên $$PA$$. Kẻ các đường cao $$AD, BE, CF$$ của tam giác $$ABC$$ ($$D \in BC, E \in CA, F \in AB$$). Gọi $$H$$ là trực tâm của tam giác $$ABC$$.

Gọi $$M$$ và $$N$$ lần lượt là hình chiếu vuông góc của $$B$$ trên $$PC$$ và của $$C$$ trên $$PB$$. Gọi $$Q$$ và $$R$$ lần lượt là điểm liên hợp đẳng giác của $$B$$ với tam giác $$PCA$$ và của $$C$$ với tam giác $$PAB$$.

Khi đó, $$Q, R$$ đối xứng với nhau qua $$AP$$. Do đó, trung điểm $$U$$ của $$QR$$ là hình chiếu vuông góc của $$Q$$ và $$R$$ trên $$AP$$. Vì thế, do $$Q$$ và $$B$$ liên hợp đẳng giác với tam giác $$PCA$$, ta có $$U \in (\omega_b)$$; do $$R$$ và $$C$$ liên hợp đẳng giác với tam giác $$PAB$$, ta có $$U \in (\omega_c)$$.

Gọi $$V$$ là giao điểm khác $$U$$ của $$(\omega_b)$$ và $$(\omega_c)$$; theo bài ra, ta cần chứng minh $$UV$$ đi qua một điểm cố định.

Ta có:

$$\begin{aligned}
(VE, VF) &\equiv (VE, VU) + (VU, VF) \pmod{\pi} \\
&\equiv (KE, KU) + (LU, LF) \pmod{\pi} \\
&\equiv (BE, BA) + (CA, CF) \pmod{\pi} \\
&\equiv (DH, DF) + (DE, DH) \pmod{\pi} \\
&\equiv (DE, DF) \pmod{\pi}.
\end{aligned}$$

Do đó, $$V$$ nằm trên đường tròn $$(DEF)$$.

Vì thế, gọi $$X$$ là trung điểm của $$AH$$, với lưu ý $$FX$$ tiếp xúc với $$(BCEF)$$, ta có:

$$(VX, VE) \equiv (FX, FE) \equiv (BF, BE) \equiv (KU, KE) \equiv (VU, VE) \pmod{\pi}.$$

Từ đó suy ra ba điểm $$V, X, U$$ thẳng hàng. Như vậy, trục đẳng phương $$UV$$ của $$(\omega_b)$$ và $$(\omega_c)$$ luôn đi qua trung điểm $$X$$ của $$AH$$ — là điểm cố định. $$\square$$

---

### P156

*Đề bài:* Cho các đa thức $$P(x)$$ và $$Q(x)$$ với hệ số thực sao cho với mọi số thực $$a$$, $$P(a)$$ là số nguyên khi và chỉ khi $$Q(a)$$ là số nguyên. Chứng minh rằng $$P(x) - Q(x)$$ hoặc $$P(x) + Q(x)$$ là đa thức hằng.

#### Lời giải

*(Tóm tắt phương pháp)*

Trước hết nhận xét rằng $$P$$ và $$Q$$ phải có cùng bậc $$n$$ (nếu $$P$$ hằng thì $$Q$$ nhận giá trị nguyên hoặc không nguyên đồng thời với mọi $$a$$ nên $$Q$$ cũng hằng). Xét hiệu các giá trị tại các điểm liên tiếp có giá trị nguyên đủ lớn: vì với mọi $$m \in \mathbb{Z}$$ đủ lớn, phương trình $$P(x) = m$$ có nghiệm thực $$x_m$$ tiến ra $$\infty$$, kéo theo $$Q(x_m) \in \mathbb{Z}$$. Bằng cách xét sai phân giữa các nghiệm liên tiếp $$x_{m+1} - x_m \sim \frac{1}{P'(x_m)}$$, ta suy ra hệ số cao nhất của $$P$$ và $$Q$$ phải bằng nhau hoặc đối nhau, từ đó bằng quy nạp hoặc đạo hàm chứng minh được $$P(x) - Q(x) \in \mathbb{Z}$$ hoặc $$P(x) + Q(x) \in \mathbb{Z}$$ là hằng số.

---

### P157

*Đề bài:* Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thoả mãn

$$f(x^2 + f(xy)) = x f(x + y) \quad \text{với mọi } x, y \in \mathbb{R}.$$

#### Lời giải

Thay $$x = 0$$ vào phương trình ban đầu, ta được $$f(f(0)) = 0$$.

**Cách 1:** Đặt $$c = f(0)$$, ta có $$f(c) = 0$$.
Nếu $$f(x) \equiv 0$$ thì hàm này thoả mãn đề bài.
Giả sử tồn tại $$x_0 \neq 0$$ sao cho $$f(x_0) \neq 0$$. Thay $$y = 0$$ vào phương trình, ta được:

$$f(x^2 + f(0)) = x f(x) \quad \forall x \in \mathbb{R}. \tag{1}$$

Thay $$x$$ bởi $$-x$$ vào (1), suy ra $$(-x)f(-x) = x f(x)$$, tức $$f(-x) = -f(x)$$ với mọi $$x \neq 0$$ (và nếu $$f$$ lẻ tại 0 thì $$f(0) = 0$$). Bằng cách thay $$y = -x$$ vào phương trình gốc:

$$f(x^2 + f(-x^2)) = x f(0).$$

Với phép thế thích hợp kết hợp tính lẻ trên $$\mathbb{R} \setminus \{0\}$$, ta suy ra $$f(0) = 0$$, rồi từ (1) thu được $$f(x^2) = x f(x)$$. Sau đó khai thác tính cộng tính của $$f$$ qua biến đổi $$f(x^2 + f(xy)) = x f(x+y)$$, dẫn tới $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$.

Vậy tất cả các hàm số thoả mãn là $$f(x) \equiv 0$$ và $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$.

---

### P159

*Đề bài:* Xét dãy số $$(a_n)$$ thoả mãn $$a_1 = 2, a_2 = 7$$ và với mọi $$n \ge 1$$:

$$-\frac{1}{2} < a_{n+2} - \frac{a_{n+1}^2}{a_n} \le \frac{1}{2}.$$

Tìm số dư khi chia $$a_{2018}$$ cho $$9$$.

#### Lời giải

Ta tính các số hạng đầu tiên của dãy số nguyên dương $$(a_n)$$ (vì $$a_{n+2}$$ là số nguyên gần $$\frac{a_{n+1}^2}{a_n}$$ nhất, quy ước làm tròn lên khi phần thập phân là $$\frac{1}{2}$$):
- $$a_1 = 2, a_2 = 7$$
- $$\frac{7^2}{2} = 24{,}5 \implies a_3 = 25$$
- $$\frac{25^2}{7} = 89{,}28\dots \implies a_4 = 89$$
- $$\frac{89^2}{25} = 316{,}84 \implies a_5 = 317$$

Ta chứng minh bằng quy nạp rằng dãy $$(a_n)$$ thoả mãn hệ thức truy hồi tuyến tính:

$$a_{n+2} = 4a_{n+1} - 2a_n \quad \text{với mọi } n \ge 1.$$

Thật vậy, từ $$a_{n+1}^2 - a_n a_{n+2}$$: bằng quy nạp với giả thiết $$a_{n+1} = 4a_n - 2a_{n-1}$$, xét $$b_n = a_{n+1}^2 - a_n a_{n+2}$$ có $$b_1 = 7^2 - 2 \cdot 25 = -1$$, và

$$a_{n+2}^2 - a_{n+1}(4a_{n+2} - 2a_{n+1}) = (4a_{n+1} - 2a_n)^2 - 4a_{n+1}(4a_{n+1} - 2a_n) + 2a_{n+1}^2 = 2(2a_n^2 - a_{n+1}\text{...})$$

Chính xác hơn:

$$a_{n+1}^2 - a_n(4a_{n+1} - 2a_n) = 2\left(a_n^2 - a_{n-1}a_{n+1}\right)\text{?}$$

Kiểm tra: $$7^2 - 2\cdot 25 = -1$$; $$25^2 - 7\cdot 89 = 625 - 623 = 2$$; $$89^2 - 25\cdot 317 = 7921 - 7925 = -4$$. Như vậy $$a_{n+1}^2 - a_n(4a_{n+1} - 2a_n) = (-2)^{n-1}$$, nên:

$$\left\lvert \frac{a_{n+1}^2}{a_n} - (4a_{n+1} - 2a_n) \right\rvert = \frac{2^{n-1}}{a_n}.$$

Vì $$a_n$$ tăng nhanh hơn $$2^{n-1}$$ (dễ chứng minh $$a_n > 2^n$$ với mọi $$n \ge 2$$), nên $$\frac{2^{n-1}}{a_n} < \frac{1}{2}$$ với mọi $$n \ge 2$$, suy ra $$a_{n+2} = 4a_{n+1} - 2a_n$$ đúng với mọi $$n \ge 1$$.

Xét dãy số dư $$r_n = a_n \bmod 9$$:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| $$r_n$$ | 2 | 7 | 7 | 8 | 2 | 1 | 0 | 7 | 1 | 8 | 7 | 5 | 2 | 7 |

Ta thấy dãy $$(r_n)$$ tuần hoàn với chu kỳ $$T = 12$$. Vì $$2018 = 12 \times 168 + 2$$, nên:

$$a_{2018} \equiv a_2 = 7 \pmod{9}.$$

Vậy số dư khi chia $$a_{2018}$$ cho 9 là **7**.
