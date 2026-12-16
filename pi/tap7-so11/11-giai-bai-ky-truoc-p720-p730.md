---
layout: pi_article
issue_slug: "tap7-so11"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P720–P730)"
pages: "30–40"
lang: vi
permalink: /pi/tap7-so11/giai-bai-ky-truoc-p720-p730/
---

## P720. (Mức A)

Một thành phố có $$1332$$ căn nhà. Mỗi dịp Noel, Ông già Noel sẽ đến thăm các căn nhà đó theo thứ tự tùy ý. Chứng minh rằng, có thể tìm được $$12$$ căn nhà trong thành phố đó, sao cho trong ba năm liên tiếp, có ít nhất hai năm mà Ông già Noel đến thăm $$12$$ căn nhà đó theo cùng một thứ tự.

### Lời giải *(dựa theo Đáp án của bài toán)*

Trước hết, ta nhắc lại kết quả nổi tiếng sau:

**Định lý Erdős–Szekeres.** Cho các số nguyên dương $$p, q > 1$$. Khi đó, mỗi dãy $$(p-1)(q-1) + 1$$ số thực đôi một phân biệt sẽ chứa một dãy con tăng có $$p$$ số hạng, hoặc chứa một dãy con giảm có $$q$$ số hạng.

*Chứng minh.* Đặt $$N = (p-1)(q-1) + 1$$. Xét dãy số thực $$x_1, x_2, \dots, x_N$$ tùy ý thỏa mãn $$x_i \neq x_j$$ với mọi $$i, j \in \{1; 2; \dots; N\}$$ và $$i \neq j$$.

Với mỗi $$i \in \{1; 2; \dots; N\}$$, ký hiệu $$d_i$$ là số các số hạng của dãy con tăng có nhiều số hạng nhất và có $$x_i$$ là số hạng có giá trị lớn nhất; ký hiệu $$n_i$$ là số các số hạng của dãy con giảm có nhiều số hạng nhất và có $$x_i$$ là số hạng có giá trị bé nhất.

Xét các cặp số $$(d_i, n_i)$$, $$i = 1, 2, \dots, N$$. Dễ thấy, với $$1 \le i < j \le N$$, ta có $$d_i < d_j$$ nếu $$x_i < x_j$$, và $$n_i < n_j$$ nếu $$x_i > x_j$$.

Vì vậy, $$N$$ cặp $$(d_i, n_i)$$, $$i = 1, 2, \dots, N$$, đôi một khác nhau. $$\qquad (1)$$

Nhận thấy, nếu với mọi $$i \in \{1; 2; \dots; N\}$$, $$1 \le d_i \le p-1$$ và $$1 \le n_i \le q-1$$, thì trong $$N$$ cặp $$(d_i, n_i)$$, $$i = 1, 2, \dots, N$$, chỉ có tối đa $$(p-1)(q-1)$$ cặp đôi một khác nhau, mâu thuẫn với $$(1)$$ (do $$(p-1)(q-1) < N$$). Vì vậy, phải tồn tại $$i \in \{1; 2; \dots; N\}$$ sao cho $$d_i \ge p$$, hoặc tồn tại $$j \in \{1; 2; \dots; N\}$$ sao cho $$n_j \ge q$$. Từ đây, hiển nhiên ta có điều phải chứng minh theo yêu cầu của định lý.

**Trở lại bài toán.** Xét ba năm liên tiếp tùy ý.

Ở năm thứ nhất, theo chân Ông già Noel, ta lần lượt đánh số các căn nhà mà Ông tới thăm bằng các số $$1, 2, \dots, 1332$$. Ta sẽ gọi căn nhà được đánh số $$i$$ là căn nhà $$i$$.

Khi đó, ở năm thứ hai, nếu ta liệt kê các căn nhà theo thứ tự mà Ông già Noel lần lượt tới thăm, ta sẽ thu được một hoán vị của dãy $$1, 2, \dots, 1332$$:

$$a_1, a_2, \dots, a_{1332}. \qquad (2)$$

Dễ thấy, nếu trong dãy $$(2)$$ tồn tại một dãy con tăng có $$12$$ số hạng thì $$12$$ số hạng của dãy con đó sẽ là $$12$$ số hạng nằm theo cùng một thứ tự trong dãy $$1, 2, \dots, 1332$$ và trong dãy $$(2)$$. Vì thế, ta có $$12$$ căn nhà mà Ông già Noel tới thăm ở năm thứ nhất và năm thứ hai theo cùng một thứ tự.

Xét trường hợp ngược lại, trong dãy $$(2)$$ không tồn tại một dãy con tăng có $$12$$ số hạng. Khi đó, do

$$1332 = (12 - 1)(122 - 1) + 1,$$

nên theo định lý Erdős–Szekeres, trong dãy $$(2)$$ phải tồn tại một dãy con giảm có $$122$$ số hạng. Giả sử dãy con đó là

$$a_{i_1}, a_{i_2}, \dots, a_{i_{122}}. \qquad (3)$$

Xét năm thứ ba. Giả sử trong năm này, Ông già Noel tới thăm các căn nhà thuộc dãy $$(3)$$ theo thứ tự:

$$a_{j_1}, a_{j_2}, \dots, a_{j_{122}}. \qquad (4)$$

Dễ thấy, nếu trong dãy $$(4)$$ tồn tại một dãy con tăng có $$12$$ số hạng thì $$12$$ số hạng của dãy con đó sẽ là $$12$$ số hạng nằm trong dãy $$1, 2, \dots, 1332$$ và dãy $$(4)$$ theo cùng một thứ tự. Vì thế, ta có $$12$$ căn nhà mà Ông già Noel tới thăm ở năm thứ nhất và năm thứ ba theo cùng một thứ tự.

Xét trường hợp ngược lại, trong dãy $$(4)$$ không tồn tại một dãy con tăng có $$12$$ số hạng. Khi đó, do

$$122 = (12 - 1)(12 - 1) + 1,$$

nên theo định lý Erdős–Szekeres, trong dãy $$(4)$$ phải tồn tại một dãy con giảm có $$12$$ số hạng; ký hiệu dãy con này là $$(5)$$. Do tất cả $$12$$ số hạng của dãy $$(5)$$ đều là số hạng của dãy $$(3)$$, và do cả hai dãy $$(3)$$, $$(5)$$ đều là dãy giảm, nên tất cả $$12$$ số hạng của dãy $$(5)$$ nằm trong dãy $$(3)$$ và dãy $$(4)$$ theo cùng một thứ tự. Vì thế, ta có $$12$$ căn nhà mà Ông già Noel tới thăm ở năm thứ hai và năm thứ ba theo cùng một thứ tự.

Kết quả xét các trường hợp có thể xảy ra trên đây cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

*Nguyễn Khắc Minh*

## P721. (Mức B)

Trên mỗi cạnh của một hình vuông, bạn An viết một số nguyên dương. Sau đó, tại mỗi đỉnh của hình vuông đó, bạn An viết một số bằng tích của hai số đã được viết ở hai cạnh đi qua đỉnh đó. Biết rằng, tổng các số ở các đỉnh của hình vuông bằng $$1333$$. Hỏi, tổng các số được viết ở các cạnh của hình vuông đó có thể bằng bao nhiêu?

### Lời giải *(dựa theo ý giải của một bạn học sinh cấp THCS)*

Giả sử các số nguyên dương được viết ở các cạnh của hình vuông, tính theo chiều kim đồng hồ, lần lượt là $$a, b, c, d$$. Khi đó, các số được viết ở bốn đỉnh của hình vuông đó sẽ là $$ab, bc, cd$$ và $$da$$.

Theo giả thiết của bài ra, ta có:

$$31 \cdot 43 = 1333 = ab + bc + cd + da = (a+c)(b+d). \qquad (*)$$

Do $$a+c, b+d$$ là các số nguyên dương lớn hơn $$1$$ (vì $$a, b, c, d \in \mathbb{N}^*$$) và $$31, 43$$ là các số nguyên tố, nên

$$(*) \Leftrightarrow (a+c, b+d) \in \{(31, 43); (43, 31)\}.$$

Vì vậy $$a + b + c + d = 31 + 43 = 74$$.

Vậy, tổng các số được viết ở các cạnh của hình vuông bằng $$74$$.

**Bình luận và Nhận xét**

Tuy bài đã ra là một bài toán đơn giản, nhưng rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có một số lời giải thiếu chặt chẽ, thiếu chính xác, do người giải bài đã mắc một trong các lỗi chuyên môn sau:

- Bỏ sót phân tích $$1333 = 1 \cdot 1333$$, khi xét các phân tích số $$1333$$ thành tích của hai số nguyên dương;
- Thiếu khẳng định $$1333$$ chỉ có đúng hai cách phân tích thành tích của hai số nguyên dương, là $$1333 = 1 \cdot 1333$$ và $$1333 = 31 \cdot 43$$.

*Hà Thanh*

## P722. (Mức B)

Cho $$a, b, c$$ là các số thực khác $$0$$, thỏa mãn:

$$a + b + c = \frac{1}{a} + \frac{1}{b} + \frac{1}{c} \quad \text{và} \quad a^3 + b^3 + c^3 = \frac{1}{a^3} + \frac{1}{b^3} + \frac{1}{c^3}.$$

Chứng minh rằng,

$$a^{2023} + b^{2023} + c^{2023} = \frac{1}{a^{2023}} + \frac{1}{b^{2023}} + \frac{1}{c^{2023}}.$$

### Lời giải *(của người chấm bài)*

Đặt $$x = a - \frac{1}{a}$$, $$y = b - \frac{1}{b}$$, $$z = c - \frac{1}{c}$$.

Theo giả thiết của bài ra, ta có:

$$x + y + z = (a + b + c) - \left(\frac{1}{a} + \frac{1}{b} + \frac{1}{c}\right) = 0, \qquad (1)$$

$$x^3 + y^3 + z^3 = \left(a^3 + b^3 + c^3\right) - \left(\frac{1}{a^3} + \frac{1}{b^3} + \frac{1}{c^3}\right) - 3(x + y + z) = 0. \qquad (2)$$

Từ $$(1)$$ suy ra $$x + y = -z$$. Do đó, từ $$(2)$$ ta được:

$$0 = x^3 + y^3 + z^3 = (x+y)^3 - 3xy(x+y) + z^3 = (-z)^3 + 3xyz + z^3 = 3xyz.$$

Vì vậy, $$x = 0$$, hoặc $$y = 0$$, hoặc $$z = 0$$. Điều này cho thấy, trong ba số $$a, b, c$$, có ít nhất một số bằng nghịch đảo của nó.

Do vai trò của $$a, b, c$$ trong bài toán hoàn toàn như nhau, nên không mất tính tổng quát, giả sử

$$a = \frac{1}{a}. \qquad (3)$$

Khi đó, từ giả thiết $$a + b + c = \frac{1}{a} + \frac{1}{b} + \frac{1}{c}$$, suy ra

$$b + c = \frac{1}{b} + \frac{1}{c} = \frac{b + c}{bc}.$$

Do đó, $$b + c = 0$$ hoặc $$bc = 1$$.

- Nếu $$b + c = 0$$ thì $$b = -c$$. Từ đây và $$(3)$$, suy ra

$$a^{2023} + b^{2023} + c^{2023} = \frac{1}{a^{2023}} + (-c)^{2023} + c^{2023} = \frac{1}{a^{2023}} = \frac{1}{a^{2023}} + \frac{1}{(-c)^{2023}} + \frac{1}{c^{2023}} = \frac{1}{a^{2023}} + \frac{1}{b^{2023}} + \frac{1}{c^{2023}}.$$

- Nếu $$bc = 1$$ thì

$$\frac{1}{a^{2023}} + \frac{1}{b^{2023}} + \frac{1}{c^{2023}} = a^{2023} + \frac{b^{2023} + c^{2023}}{(bc)^{2023}} = a^{2023} + b^{2023} + c^{2023} \quad \text{(do (3))}.$$

Vì vậy, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Ở bài đã ra, nếu thay giả thiết $$a^3 + b^3 + c^3 = \frac{1}{a^3} + \frac{1}{b^3} + \frac{1}{c^3}$$ bởi giả thiết $$\lvert abc \rvert = 1$$, ta có thể dễ dàng chứng minh được rằng

$$a^n + b^n + c^n = \frac{1}{a^n} + \frac{1}{b^n} + \frac{1}{c^n},$$

với mọi số nguyên dương $$n > 1$$.

2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có ba lời giải sai, do người giải bài đã mắc ít nhất một trong các lỗi chuyên môn sau:
   - Chưa xét hết các trường hợp có thể xảy ra đối với $$a, b, c$$;
   - Nhầm lẫn giữa "hoặc" và "đồng thời".

*Hà Thanh*

## P723. (Mức B)

Cho số nguyên dương $$k$$ và cho $$A$$ là số tự nhiên gồm $$k$$ chữ số $$9$$. Gọi $$m, n, p$$ tương ứng là tổng các chữ số của $$A, A^2, A^3$$. Chứng minh rằng $$p = 2m = 2n$$.

### Lời giải *(dựa theo lời giải của bạn Nguyễn Chánh Thiện, lớp 9/12, trường THCS Lê Quý Đôn, Quận 3, Tp. Hồ Chí Minh)*

Theo giả thiết của bài ra,

$$A = \underbrace{99\dots 9}_{k \text{ c/s } 9}. \qquad (1)$$

Vì vậy, $$m = 9k$$. $$\qquad (2)$$

Từ $$(1)$$, ta có:

$$A^2 = (10^k - 1)^2 = 10^{2k} - 2 \cdot 10^k + 1 = 1\underbrace{0\dots 0}_{2k \text{ c/s } 0} - 2\underbrace{0\dots 0}_{k \text{ c/s } 0} + 1 = \underbrace{9\dots 9}_{k-1 \text{ c/s } 9}8\underbrace{0\dots 0}_{k-1 \text{ c/s } 0}1.$$

$$\begin{aligned}
A^3 &= (10^k - 1)^3 = 10^{3k} - 3 \cdot 10^{2k} + 3 \cdot 10^k - 1 \\
&= 10^{2k+1}\left(10^{k-1} - 1\right) + 7 \cdot 10^{2k} + 2 \cdot 10^k + 10^k - 1 \\
&= \underbrace{9\dots 9}_{k-1 \text{ c/s } 9} \cdot 10^{2k+1} + 7 \cdot 10^{2k} + 2 \cdot 10^k + 10^k - 1 \\
&= \underbrace{9\dots 9}_{k-1 \text{ c/s } 9}\underbrace{0\dots 0}_{2k+1 \text{ c/s } 0} + 7\underbrace{0\dots 0}_{2k \text{ c/s } 0} + 2\underbrace{0\dots 0}_{k \text{ c/s } 0} + \underbrace{9\dots 9}_{k \text{ c/s } 9} \\
&= \underbrace{9\dots 9}_{k-1 \text{ c/s } 9}7\underbrace{0\dots 0}_{k-1 \text{ c/s } 0}2\underbrace{9\dots 9}_{k \text{ c/s } 9}.
\end{aligned}$$

Vì vậy

$$n = 9(k - 1) + 8 + 1 = 9k, \qquad (3)$$

$$p = 9(k - 1) + 7 + 2 + 9k = 18k. \qquad (4)$$

Từ $$(2)$$, $$(3)$$ và $$(4)$$, suy ra $$p = 2m = 2n$$, là điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Lưu Thị Thanh Hà*

## P724. (Mức B)

Cho tam giác $$ABC$$. Trên các cạnh $$BC, CA, AB$$, tương ứng, lấy các điểm $$D, E, F$$, sao cho $$AEDF$$ là hình bình hành ($$D, E, F$$ không trùng với các đỉnh của tam giác). Gọi $$Y$$ là điểm đối xứng với $$B$$ qua $$DF$$; $$Z$$ là điểm đối xứng với $$C$$ qua $$DE$$. Chứng minh rằng, đường tròn ngoại tiếp tam giác $$AYZ$$ đi qua trực tâm của tam giác $$ABC$$.

### Lời giải *(dựa theo Đáp án của BBT Tạp chí)*

Gọi $$H$$ là trực tâm của tam giác $$ABC$$. Xét hai trường hợp sau:

- **Trường hợp 1:** $$D$$ không là trung điểm của $$BC$$.

![Hình vẽ bài P724](/public/pi/tap7-so11/figures/fig19-p724-hinh-binh-hanh.svg)

Gọi $$d$$ là đường thẳng vuông góc với $$BC$$ tại $$D$$. Gọi $$A', B', C'$$ tương ứng là điểm đối xứng với $$A, B, C$$ qua $$d$$. Gọi $$K$$ là giao điểm của $$C'Z$$ và $$AA'$$.

Do $$Z$$ đối xứng với $$C$$ qua $$DE$$ (giả thiết) nên $$DE$$ là đường trung trực của $$CZ$$. Từ đây và định nghĩa điểm $$C'$$, suy ra $$DZ = DC = DC'$$. Do đó

$$\angle C'ZC = 90^\circ; \qquad (1)$$

suy ra, $$C'Z \parallel DE$$ (vì cùng vuông góc với $$CZ$$). Mà $$DE \parallel BA$$ (do tứ giác $$AEDF$$ là hình bình hành), nên

$$C'Z \parallel BA. \qquad (2)$$

Xét các điểm $$Y, B, B'$$ một cách hoàn toàn tương tự, ta cũng chứng minh được

$$\angle B'YB = 90^\circ; \qquad (3)$$

$$\text{và } B'Y \parallel CA. \qquad (4)$$

Từ $$(1)$$ và $$(2)$$ suy ra $$CZ \perp BA$$; mà $$CH$$ cũng vuông góc $$BA$$ (do $$H$$ là trực tâm tam giác $$ABC$$), nên ba điểm $$C, H, Z$$ thẳng hàng. Do đó, theo $$(1)$$, ta có $$\angle HZC' = 90^\circ$$; suy ra

$$\angle HZK = 90^\circ. \qquad (5)$$

Một cách hoàn toàn tương tự, từ $$(3)$$ và $$(4)$$ suy ra

$$\angle HYB' = 90^\circ. \qquad (6)$$

Do cùng vuông góc với $$d$$ nên

$$AK \parallel BC'. \qquad (7)$$

Từ $$(2)$$ và $$(7)$$ suy ra tứ giác $$AKC'B$$ là một hình bình hành. Do đó,

$$AB = KC'. \qquad (8)$$

Do phép đối xứng trục bảo toàn khoảng cách, nên $$AB = A'B'$$. Kết hợp với $$(8)$$, ta được $$KC' = A'B'$$. Mà $$KA' \parallel C'B'$$ (vì cùng vuông góc với $$d$$), nên $$KA'B'C'$$ là một hình thang cân. Suy ra

$$\angle KB'C' = \angle A'C'B'. \qquad (9)$$

Do phép đối xứng trục bảo toàn góc, nên $$\angle A'C'B' = \angle ACB$$. Kết hợp với $$(9)$$, ta được

$$\angle KB'C' = \angle ACB.$$

Do đó, $$B'K \parallel CA$$. Kết hợp với $$(4)$$, suy ra ba điểm $$B', Y, K$$ thẳng hàng. Vì thế, từ $$(6)$$ suy ra

$$\angle HYK = 90^\circ. \qquad (10)$$

Do $$AK \parallel BC$$ (vì cùng vuông góc với $$d$$) và $$AH \perp BC$$ (vì $$H$$ là trực tâm tam giác $$ABC$$), nên

$$\angle HAK = 90^\circ. \qquad (11)$$

Từ $$(5)$$, $$(10)$$ và $$(11)$$ suy ra, các điểm $$A, Y, Z, H, K$$ cùng nằm trên đường tròn đường kính $$HK$$.

- **Trường hợp 2:** $$D$$ là trung điểm của $$BC$$.

Trong trường hợp này, $$DE$$ và $$DF$$ là các đường trung bình của tam giác $$ABC$$. Do đó, $$Y$$ là chân đường cao kẻ từ $$B$$, và $$Z$$ là chân đường cao kẻ từ $$C$$, của tam giác $$ABC$$. Vì thế, các điểm $$A, Y, Z, H$$ cùng nằm trên đường tròn đường kính $$AH$$.

Kết quả xét hai trường hợp trên đây cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Theo đánh giá chủ quan của người chấm bài, bài đã ra là một bài toán hay, và không quá khó đối với học sinh khá, giỏi toán cấp THCS.
2. Với các giả thiết của bài đã ra, có thể chứng minh được rằng, tỷ số $$AY : AZ$$ không thay đổi, khi điểm $$D$$ di động trên cạnh $$BC$$ sao cho $$D$$ không trùng với $$B, C$$ và trung điểm của $$BC$$. Mời các độc giả có quan tâm cùng chứng minh điều vừa nêu.
3. Hầu hết các lời giải Tạp chí đã nhận được từ bạn đọc đều có nhược điểm: lời giải chỉ đúng cho thế hình mà người giải bài đã vẽ. Tất cả những lời giải như vậy, hiển nhiên, không là lời giải hoàn chỉnh.

*Hạ Vũ Anh*

## P725. (Mức B)

Cho các số dương $$a, b, c$$. Chứng minh rằng

$$\frac{a^2}{b+c} + \frac{b^2}{c+a} + \frac{c^2}{a+b} \ge \frac{3}{2} \cdot \frac{a^3 + b^3 + c^3}{a^2 + b^2 + c^2}.$$

### Lời giải *(dựa theo lời giải của các bạn: Lê Nguyễn Hoàng Nhật Đình, lớp 9C, trường THCS Nguyễn Thái Bình, tỉnh Cà Mau, và Nguyễn Chánh Thiện, lớp 9/12, trường THCS Lê Quý Đôn, Quận 3, Tp. Hồ Chí Minh)*

Ký hiệu $$P$$ là biểu thức ở vế trái của bất đẳng thức cần chứng minh theo yêu cầu đề bài.

Theo bất đẳng thức Cauchy–Schwarz, ta có:

$$P = \frac{a^6}{a^4(b+c)} + \frac{b^6}{b^4(c+a)} + \frac{c^6}{c^4(a+b)} \ge \frac{(a^3 + b^3 + c^3)^2}{a^4(b+c) + b^4(c+a) + c^4(a+b)}. \qquad (1)$$

Tiếp theo, ta sẽ chứng minh

$$\frac{(a^3 + b^3 + c^3)^2}{a^4(b+c) + b^4(c+a) + c^4(a+b)} \ge \frac{3}{2} \cdot \frac{a^3 + b^3 + c^3}{a^2 + b^2 + c^2}. \qquad (2)$$

Thật vậy, ta có:

$$\begin{aligned}
(2) &\Leftrightarrow 2(a^3 + b^3 + c^3)(a^2 + b^2 + c^2) \ge 3\left(a^4(b+c) + b^4(c+a) + c^4(a+b)\right) \\
&\Leftrightarrow (a^5 - 3a^4b + 2a^3b^2 + 2a^2b^3 - 3ab^4 + b^5) \\
&\quad + (b^5 - 3b^4c + 2b^3c^2 + 2b^2c^3 - 3bc^4 + c^5) \\
&\quad + (c^5 - 3c^4a + 2c^3a^2 + 2c^2a^3 - 3ca^4 + a^5) \ge 0 \\
&\Leftrightarrow (a+b)(a-b)^4 + (b+c)(b-c)^4 + (c+a)(c-a)^4 \ge 0. \qquad (3)
\end{aligned}$$

Vì $$a, b, c > 0$$ (giả thiết), nên $$(3)$$ là bất đẳng thức đúng. Vì vậy, $$(2)$$ được chứng minh.

Từ $$(1)$$ và $$(2)$$, hiển nhiên suy ra bất đẳng thức cần chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Dễ thấy, dấu "$$=$$" ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c$$.
2. Trong số các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã ngộ nhận rằng, có thể nhân hai bất đẳng thức trái chiều, $$A \ge B > 0$$ và $$0 < C \le D$$, để suy ra bất đẳng thức $$AC \le BD$$.
3. Trong Đề thi chọn Đội tuyển học sinh Việt Nam tham dự Olympic Toán học Quốc tế năm 1982 (IMO 1982) có bài toán sau:

   *Bài toán thi chọn Đội tuyển học sinh VN tham dự IMO 1982.* Cho các số thực dương $$a, b, c$$. Chứng minh rằng

   $$\frac{a^2}{b+c} + \frac{b^2}{c+a} + \frac{c^2}{a+b} \ge \frac{a+b+c}{2}.$$

   Với $$a, b, c$$ là các số thực dương, theo bất đẳng thức hoán vị, ta có:

   $$\frac{3}{2} \cdot \frac{a^3 + b^3 + c^3}{a^2 + b^2 + c^2} \ge \frac{a+b+c}{2}.$$

   Vì thế, có thể nói, bất đẳng thức ở bài đã ra là một phương án làm chặt bất đẳng thức trong Đề thi chọn Đội tuyển học sinh VN tham dự IMO 1982.
4. Có thể dễ dàng chứng minh được rằng, $$k = 3$$ là số thực dương lớn nhất, sao cho

   $$\frac{a^2}{b+c} + \frac{b^2}{c+a} + \frac{c^2}{a+b} \ge \frac{3}{2} \cdot \frac{a^k + b^k + c^k}{a^{k-1} + b^{k-1} + c^{k-1}},$$

   với mọi $$a, b, c > 0$$.

*Trần Nam Dũng*

## P726. (Mức A)

Cho bảng ô vuông kích thước $$2023 \times 2023$$, mà ở mỗi ô vuông con được đặt ít nhất một viên bi. Cho phép thay đổi số bi trong bảng, theo quy tắc: Mỗi lần, thêm bi vào mỗi ô vuông con của một cột tùy ý, sao cho số bi ở mỗi ô của cột đó tăng lên gấp đôi; hoặc bớt một viên bi ở mỗi ô vuông con của một hàng tùy ý, mà ở tất cả các ô của hàng đó đều đang có bi. Chứng minh rằng, ta có thể thực hiện một số lần phép thay đổi bi nói trên, để trong bảng không còn viên bi nào.

### Lời giải *(của người chấm bài)*

Để thuận tiện cho việc diễn đạt, ta quy ước:

- Gọi phép thay đổi số bi ở một cột, theo quy tắc của đề bài, là phép *"nhân đôi"*;
- Gọi phép thay đổi số bi ở một hàng, theo quy tắc của đề bài, là phép *"giảm bớt"*.

Ta có Nhận xét sau:

**Nhận xét.** Nhờ việc thực hiện một số hữu hạn lần liên tiếp phép thay đổi bi đã cho trong đề bài, có thể làm cho một hàng tùy ý của bảng không còn viên bi nào.

*Chứng minh.* Xét một hàng tùy ý của bảng; gọi là hàng $$H$$. Có thể xảy ra các trường hợp sau:

- **Trường hợp 1:** Tất cả các ô của hàng $$H$$ đều có số bi như nhau.

  Giả sử tất cả các ô đều có $$k$$ viên bi. Khi đó, bằng cách thực hiện liên tiếp $$k$$ lần phép "giảm bớt" đối với hàng $$H$$, ta sẽ làm cho hàng này không còn viên bi nào.

- **Trường hợp 2:** Tất cả các ô của hàng $$H$$ không có số bi như nhau. Có thể xảy ra hai trường hợp nhỏ sau:
  - *Trường hợp 2.1:* Tồn tại ô có đúng $$1$$ viên bi.

    Xét phương án thực hiện phép thay đổi bi, gồm hai bước liên tiếp sau:
    - Bước 1: Lần lượt, thực hiện phép "nhân đôi" đối với từng cột chứa ô có $$1$$ viên bi của hàng $$H$$;
    - Bước 2: Thực hiện phép "giảm bớt" đối với hàng $$H$$.

    Ta gọi mỗi phương án nêu trên là một *"tổ hợp tăng – giảm"*. Dễ thấy:
    - Ô có đúng $$1$$ viên bi, tại thời điểm ngay trước khi thực hiện "tổ hợp tăng – giảm", vẫn sẽ có đúng $$1$$ viên bi tại thời điểm ngay sau khi thực hiện "tổ hợp tăng – giảm" đó;
    - Ô có nhiều bi nhất trong hàng, tại thời điểm ngay trước khi thực hiện "tổ hợp tăng – giảm", vẫn sẽ là ô có nhiều bi nhất trong hàng tại thời điểm ngay sau khi thực hiện "tổ hợp tăng – giảm" đó, nhưng số bi trong ô này bị giảm đi $$1$$.

    Từ đó suy ra, nếu gọi $$M$$ là số viên bi của ô có nhiều bi nhất trong hàng $$H$$ tại thời điểm ban đầu (tức, thời điểm bắt đầu "dọn" bi trong hàng đó), thì bằng cách thực hiện liên tiếp $$M - 1$$ lần "tổ hợp tăng – giảm", ta sẽ làm cho mỗi ô trong hàng đều có đúng $$1$$ viên bi. Lúc này, bằng cách thực hiện phép "giảm bớt", ta sẽ làm cho trong hàng $$H$$ không còn viên bi nào.

  - *Trường hợp 2.2:* Mỗi ô đều có ít nhất $$2$$ viên bi.

    Gọi $$m$$ là số viên bi của ô có ít bi nhất trong hàng $$H$$, tại thời điểm ban đầu; ta có $$m \ge 2$$. Dễ thấy, bằng cách thực hiện liên tiếp $$m - 1$$ lần phép "giảm bớt" đối với hàng $$H$$, ta sẽ làm cho hàng đó có những ô có đúng $$1$$ viên bi. Lúc này, trạng thái bi ở hàng $$H$$ là trường hợp 2.1. Vì thế, ta có thể làm cho trong hàng đó không còn viên bi nào.

Nhận xét được chứng minh.

Dễ thấy, khi làm cho một hàng nào đó không còn bi, theo cách đã trình bày trong chứng minh của Nhận xét trên, ta không làm xuất hiện bi ở những ô không có bi của các hàng khác. Vì vậy, theo Nhận xét trên, bằng cách lần lượt "dọn" bi ở từng hàng, ta sẽ làm cho trong bảng không còn viên bi nào.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, đều là lời giải không hoàn chỉnh, do một số lập luận trong lời giải không chặt chẽ, thiếu chính xác.

*Nguyễn Khắc Minh*

## P728. (Mức A)

Tìm tất cả các cặp số hữu tỷ $$(a, b)$$ sao cho tồn tại duy nhất hàm số $$f : \mathbb{Q} \to \mathbb{R}$$, thỏa mãn:

$$f(x + f(y)) = a \cdot f(x) + f(by) - y,$$

với mọi $$x, y \in \mathbb{Q}$$.

### Lời giải *(của người chấm bài và các bạn Bùi Hồ Quỳnh Anh (lớp 11T1), Nguyễn Giao Thiên Phúc (lớp 12T2), trường THPT chuyên Huỳnh Mẫn Đạt, tỉnh Kiên Giang)*

Giả sử $$f : \mathbb{Q} \to \mathbb{R}$$ là hàm số thỏa mãn

$$f(x + f(y)) = a \cdot f(x) + f(by) - y, \qquad (1)$$

với mọi $$x, y \in \mathbb{Q}$$; trong đó, $$a, b$$ là các hằng số hữu tỷ.

Do $$f$$ xác định trên $$\mathbb{Q}$$ và thỏa mãn $$(1)$$ với mọi $$x, y \in \mathbb{Q}$$, nên phải có $$x + f(y) \in \mathbb{Q}$$ với mọi $$x, y \in \mathbb{Q}$$. Suy ra,

$$f(x) \in \mathbb{Q} \quad \text{với mọi } x \in \mathbb{Q}. \qquad (2)$$

Trong $$(1)$$, cho $$y = 0$$, ta được:

$$f(x + f(0)) = a \cdot f(x) + f(0), \qquad (3)$$

với mọi $$x \in \mathbb{Q}$$.

Với mỗi $$x \in \mathbb{Q}$$, đặt $$g(x) = f(x) - f(0)$$; ta có $$g(0) = 0$$.

Do $$f$$ là hàm số xác định trên $$\mathbb{Q}$$ và lấy giá trị trong $$\mathbb{Q}$$ (theo $$(2)$$), nên $$g$$ là một hàm số xác định trên $$\mathbb{Q}$$ và lấy giá trị trong $$\mathbb{Q}$$. $$\qquad (4)$$

Với $$x, y$$ tùy ý thuộc $$\mathbb{Q}$$, theo $$(1)$$ và $$(3)$$, ta có:

$$\begin{aligned}
g(x + g(y)) &= f(x + f(y) - f(0)) - f(0) \\
&= a \cdot f(x - f(0)) + f(by) - y - f(0) \\
&= f(x) - f(0) + f(by) - y - f(0) \\
&= g(x) + g(by) - y.
\end{aligned}$$

Như vậy, ta đã chứng minh được:

$$g(x + g(y)) = g(x) + g(by) - y, \qquad (5)$$

với mọi $$x, y \in \mathbb{Q}$$.

Trong $$(5)$$, cho $$x = 0$$, với lưu ý $$g(0) = 0$$ ta được:

$$g(g(y)) = g(by) - y, \qquad (6)$$

với mọi $$y \in \mathbb{Q}$$.

Từ $$(5)$$ và $$(6)$$ suy ra

$$g(x + g(y)) = g(x) + g(g(y)), \qquad (7)$$

với mọi $$x, y \in \mathbb{Q}$$.

Trong $$(5)$$, cho $$x = by - g(y)$$, ta được:

$$g(by) = g(by - g(y)) + g(by) - y,$$

với mọi $$y \in \mathbb{Q}$$. Suy ra

$$y = g(by - g(y)) \quad \forall y \in \mathbb{Q}. \qquad (8)$$

Từ $$(4)$$ và $$(8)$$ suy ra, $$g$$ là toàn ánh từ $$\mathbb{Q}$$ đến $$\mathbb{Q}$$. $$\qquad (9)$$

Xét $$x, y$$ bất kì thuộc $$\mathbb{Q}$$. Do $$(9)$$ nên tồn tại $$u \in \mathbb{Q}$$ sao cho $$g(u) = y$$. Do đó, theo $$(7)$$, ta có:

$$g(x + y) = g(x + g(u)) = g(x) + g(g(u)) = g(x) + g(y).$$

Do tính "bất kỳ" của $$x, y$$, nên

$$g(x + y) = g(x) + g(y) \quad \forall x, y \in \mathbb{Q}.$$

Sử dụng hệ thức vừa nêu trên, bằng phương pháp quy nạp theo $$n \in \mathbb{N}^*$$, dễ dàng chứng minh được

$$g(nx) = n \cdot g(x),$$

với mọi $$n \in \mathbb{N}^*$$ và với mọi $$x \in \mathbb{Q}$$. Từ đó, dễ dàng chứng minh được

$$g\left(\frac{m}{n}\right) = \frac{m}{n} \cdot g(1),$$

với mọi $$m \in \mathbb{Z}$$ và với mọi $$n \in \mathbb{N}^*$$. Vì vậy, $$g(x) = \alpha x$$, với $$\alpha$$ là một hằng số hữu tỷ. Suy ra

$$f(x) = \alpha x + \beta, \qquad (10)$$

với $$\alpha, \beta$$ là các hằng số hữu tỷ.

Ngược lại, thay $$(10)$$ vào $$(1)$$, ta được:

$$\alpha(1 - a)x + (\alpha^2 - \alpha b + 1)y + \alpha\beta - a\beta = 0,$$

với mọi $$x, y \in \mathbb{Q}$$. Điều này tương đương với

$$\begin{cases}
(1 - a)\alpha = 0 \\
\alpha^2 - b\alpha + 1 = 0 \\
(\alpha - a)\beta = 0.
\end{cases} \qquad \text{(I)}$$

Như vậy, $$f : \mathbb{Q} \to \mathbb{R}$$ là hàm số thỏa mãn $$(1)$$ khi và chỉ khi $$f$$ là hàm số được xác định bởi $$(10)$$; trong đó, $$\alpha, \beta$$ là nghiệm của hệ phương trình $$\text{(I)}$$ (ẩn $$\alpha, \beta$$).

Do đó, $$(a, b)$$ là cặp số hữu tỷ thỏa mãn yêu cầu đề bài khi và chỉ khi $$a, b$$ là các số hữu tỷ sao cho hệ phương trình $$\text{(I)}$$ (ẩn $$\alpha, \beta$$) có nghiệm duy nhất.

Do phương trình thứ hai của hệ $$\text{(I)}$$ không có nghiệm $$\alpha = 0$$ nên hệ đó có nghiệm chỉ khi phương trình thứ nhất của nó có nghiệm $$\alpha \neq 0$$. Điều vừa nêu xảy ra khi và chỉ khi $$a = 1$$.

Với $$a = 1$$, dễ thấy, hệ $$\text{(I)}$$ sẽ có vô số nghiệm, nếu phương trình thứ hai của nó có nghiệm $$\alpha = 1$$. Vì vậy, hệ phương trình $$\text{(I)}$$ có nghiệm duy nhất khi và chỉ khi $$a = 1$$ và phương trình thứ hai của hệ đó có nghiệm duy nhất, khác $$1$$. Điều vừa nêu xảy ra khi và chỉ khi

$$\begin{cases}
b^2 - 4 = 0 \\
b \neq 2.
\end{cases} \qquad \text{(II)}$$

Giải hệ $$\text{(II)}$$, ta được $$b = -2$$.

Vậy, $$(a, b) = (1, -2)$$ là cặp số hữu tỷ duy nhất thỏa mãn yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Từ Lời giải trên, hiển nhiên thấy, hàm số $$f(x) = -x$$ xác định trên $$\mathbb{Q}$$, là nghiệm hàm duy nhất của phương trình hàm đã nêu trong đề bài, ứng với $$(a, b) = (1, -2)$$.
2. Ngoài lời giải nêu trên, Tạp chí còn nhận được một lời giải khác cho bài đã ra, và rất tiếc, lời giải này là một lời giải sai, do người giải bài đã biến đổi sai một số phương trình hàm được đề cập trong lời giải.

*Trần Nam Dũng – Nguyễn Khắc Minh*

## P729. (Mức A)

Cho tam giác nhọn $$ABC$$, có $$M$$ là trung điểm $$BC$$. Trên cạnh $$AC$$, lấy một điểm $$E$$ tùy ý, khác $$A$$ và $$C$$. Gọi $$N$$ là giao điểm của các đường thẳng $$BE$$ và $$AM$$. Đường thẳng $$CN$$ cắt đường tròn $$(ACM)$$ tại điểm thứ hai $$D$$. Chứng minh rằng, đường thẳng đi qua $$D$$, vuông góc với $$CD$$, cũng đi qua tâm đường tròn ngoại tiếp tam giác $$ABE$$.

### Lời giải *(dựa theo Đáp án của BBT Tạp chí)*

![Hình vẽ bài P729](/public/pi/tap7-so11/figures/fig20-p729-tam-giac-nhon.svg)

Đường thẳng $$CN$$ cắt đường tròn $$(ABE)$$ tại hai điểm $$X, Y$$, cắt $$AB$$ tại $$F$$, cắt đường tròn $$(AEF)$$ tại điểm thứ hai $$G$$, và cắt đường tròn $$(ABC)$$ tại điểm thứ hai $$H$$.

Áp dụng định lý Ceva cho tam giác $$ABC$$ với ba đường đồng quy $$AM, BE, CF$$, ta được:

$$-1 = \frac{\overline{MB}}{\overline{MC}} \cdot \frac{\overline{EC}}{\overline{EA}} \cdot \frac{\overline{FA}}{\overline{FB}} = -\frac{\overline{EC}}{\overline{EA}} \cdot \frac{\overline{FA}}{\overline{FB}}$$

(do $$M$$ là trung điểm $$BC$$). Suy ra, $$\frac{\overline{EA}}{\overline{EC}} = \frac{\overline{FA}}{\overline{FB}}$$. Do đó, theo định lý Thales đảo,

$$EF \parallel BC. \qquad (1)$$

Xét phương tích của $$F$$ đối với các đường tròn $$(ABE)$$ và $$(ABC)$$, ta được:

$$\overline{FX} \cdot \overline{FY} = P_{F/(ABE)} = \overline{FA} \cdot \overline{FB} = P_{F/(ABC)} = \overline{FH} \cdot \overline{FC}.$$

Suy ra,

$$\frac{\overline{FY}}{\overline{FC}} = \frac{\overline{FH}}{\overline{FX}}. \qquad (2)$$

Ta có:

$$(2) \Leftrightarrow \frac{\overline{FY}}{\overline{FH}} = \frac{\overline{FC}}{\overline{FX}} \Leftrightarrow \frac{\overline{HY} - \overline{HF}}{\overline{FH}} = \frac{\overline{XC} - \overline{XF}}{\overline{FX}} \Leftrightarrow \frac{\overline{HY}}{\overline{FH}} = \frac{\overline{XC}}{\overline{FX}} \Leftrightarrow \frac{\overline{FH}}{\overline{FX}} = \frac{\overline{HY}}{\overline{XC}}. \qquad (3)$$

Xét phương tích của $$C$$ đối với các đường tròn $$(AEF)$$ và $$(ABE)$$, ta được:

$$\overline{CG} \cdot \overline{CF} = P_{C/(AEF)} = \overline{CE} \cdot \overline{CA} = P_{C/(ABE)} = \overline{CX} \cdot \overline{CY}.$$

Suy ra

$$\frac{\overline{XG} - \overline{XC}}{\overline{CX}} = \frac{\overline{CG}}{\overline{CX}} = \frac{\overline{CY}}{\overline{CF}} = \frac{\overline{FY} - \overline{FC}}{\overline{CF}}.$$

Do đó

$$\frac{\overline{XG}}{\overline{CX}} = \frac{\overline{FY}}{\overline{CF}} = \frac{\overline{FH}}{\overline{XF}} \quad \text{do } (2). \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, suy ra $$\overline{XG} = \overline{HY}$$. Vì vậy, $$XY$$ và $$GH$$ có cùng trung điểm. $$\qquad (5)$$

Do $$A, B, C, H$$ cùng thuộc một đường tròn, nên

$$(BH; BA) \equiv (CH; CA) \equiv (CG; CA) \pmod{\pi}. \qquad (6)$$

Do $$(1)$$ và do $$A, E, F, G$$ cùng thuộc một đường tròn, nên

$$(AH; AB) \equiv (CH; CB) \equiv (FG; FE) \equiv (AG; AE) \equiv (AG; AC) \pmod{\pi}. \qquad (7)$$

Từ $$(6)$$ và $$(7)$$, suy ra $$\triangle AHB \sim \triangle AGC$$. Do đó, $$\frac{AH}{AG} = \frac{AB}{AC}$$ và

$$(AH; AG) \equiv (AH; AB) + (AB; AC) + (AC; AG) \equiv (AB; AC) \pmod{\pi}.$$

Suy ra, $$\triangle AHG \sim \triangle ABC$$. Vì vậy, gọi $$D'$$ là trung điểm $$HG$$, ta có $$\triangle AGD' \sim \triangle ACM$$. Do đó

$$(D'A; D'C) \equiv (D'A; D'G) \equiv (MA; MC) \pmod{\pi}.$$

Suy ra, $$D'$$ thuộc đường tròn $$(AMC)$$. Mà $$C, D, D'$$ thẳng hàng và $$D$$ thuộc đường tròn $$(AMC)$$, nên $$D' \equiv D$$. Điều này cho thấy, $$D$$ là trung điểm của $$HG$$; vì thế, theo $$(5)$$, $$D$$ là trung điểm của $$XY$$. Do đó, đường thẳng vuông góc với $$CD$$ tại $$D$$ là đường trung trực của dây cung $$XY$$ của đường tròn $$(ABE)$$. Vì vậy, nó đi qua tâm của đường tròn đó. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Lời giải của bạn *Nguyễn Gia Khánh* (lớp 12 Toán, trường THPT chuyên Hưng Yên, tỉnh Hưng Yên) là lời giải duy nhất Tạp chí nhận được từ bạn đọc, và là một lời giải đúng.

*Hạ Vũ Anh*

## P730. (Mức A)

Với mỗi số nguyên $$m > 1$$, ký hiệu $$f(m), g(m)$$ tương ứng là tổng tất cả các ước nguyên tố của $$m$$, và số các ước nguyên tố của $$m$$. Cho $$n$$ là một số nguyên lẻ, lớn hơn $$1$$, và không chia hết cho $$3$$. Chứng minh rằng

$$f(2^n + 1) \ge 2f(n) + g(n) + 3.$$

### Lời giải *(của người chấm bài)*

Trong phần trình bày dưới đây, $$(a, b)$$ ký hiệu ước số chung lớn nhất của hai số nguyên dương $$a, b$$.

Giả sử $$n$$ có tất cả $$k$$ ước nguyên tố, ký hiệu là $$p_1, p_2, \dots, p_k$$. Khi đó, $$g(n) = k$$ và

$$f(n) = p_1 + p_2 + \dots + p_k. \qquad (1)$$

Do $$n$$ là số nguyên dương lẻ lớn hơn $$1$$, không chia hết cho $$3$$, nên $$k \ge 1$$ và với mọi $$i = 1, 2, \dots, k$$, ta có:

$$p_i > 3, \qquad (2)$$

$$2^{p_i} + 1 \mid 2^n + 1. \qquad (3)$$

Do $$(3)$$ nên mọi ước nguyên tố của $$2^{p_i} + 1$$, $$i = 1, 2, \dots, k$$, cũng là ước nguyên tố của $$2^n + 1$$. $$\qquad (4)$$

Xét số $$i$$ tùy ý thuộc $$\{1; 2; \dots; k\}$$. Do $$(2)$$ nên tồn tại $$s \in \mathbb{N}^*$$ và $$r \in \{1; 2\}$$, sao cho $$p_i = 3s + r$$. Do đó

$$2^{p_i} + 1 = 2^{3s+r} + 1 = 8^s \cdot 2^r + 1 \equiv (-1)^s \cdot 2^r + 1 \not\equiv 0 \pmod{9}.$$

Mà $$2^{p_i} + 1$$ là số nguyên dương lẻ lớn hơn $$9$$ (do $$(2)$$), nên nó phải có ước nguyên tố lớn hơn $$3$$. Chọn một ước nguyên tố lớn hơn $$3$$ bất kỳ của $$2^{p_i} + 1$$, và gọi ước đó là $$q_i$$. $$\qquad (5)$$

Do $$q_i \mid 2^{p_i} + 1$$ nên $$2^{p_i} \equiv -1 \pmod{q_i}$$; suy ra

$$2^{2p_i} \equiv 1 \pmod{q_i}. \qquad (6)$$

Do tính "tùy ý" của $$i$$, nên ta có $$(6)$$ với mọi $$i = 1, 2, \dots, k$$.

Từ đó dễ dàng suy ra

$$q_i \neq q_j \quad \text{với mọi } i, j \in \{1; 2; \dots; k\}, \, i \neq j. \qquad (7)$$

Thật vậy, giả sử ngược lại, tồn tại $$i, j \in \{1; 2; \dots; k\}$$, $$i \neq j$$, sao cho $$q_i = q_j$$. Đặt $$q = q_i = q_j$$; theo $$(5)$$ và $$(6)$$, ta có $$q$$ là số nguyên tố lớn hơn $$3$$, và

$$2^{2p_i} \equiv 2^{2p_j} \equiv 1 \pmod{q}. \qquad (8)$$

Dễ thấy, $$(2, q) = 1$$ và $$(2p_i, 2p_j) = 2$$. Vì thế, từ $$(8)$$ suy ra

$$2^2 = 2^{(2p_i, 2p_j)} \equiv 1 \pmod{q},$$

là điều vô lý (do $$q > 3$$). Vì vậy, $$(7)$$ được chứng minh.

Do $$n$$ là số nguyên dương lẻ nên $$3 \mid 2^n + 1$$. Kết hợp điều này với $$(4)$$, $$(5)$$ và $$(7)$$, ta được $$3, q_1, q_2, \dots, q_k$$ là các ước nguyên tố đôi một phân biệt của $$2^n + 1$$. Vì vậy

$$f(2^n + 1) \ge q_1 + q_2 + \dots + q_k + 3. \qquad (9)$$

Tiếp theo, ta sẽ chứng minh

$$q_i \ge 2p_i + 1, \quad \text{với mọi } i = 1, 2, \dots, k. \qquad (10)$$

Thật vậy, do $$(2, q_i) = 1$$ với mọi $$i = 1, 2, \dots, k$$, nên theo định lý Fermat nhỏ, ta có:

$$2^{q_i - 1} \equiv 1 \pmod{q_i}, \qquad (11)$$

với mọi $$i = 1, 2, \dots, k$$. Lại do $$(2, q_i) = 1$$, nên từ $$(6)$$ và $$(11)$$ suy ra

$$2^{(2p_i, q_i - 1)} \equiv 1 \pmod{q_i}, \qquad (12)$$

với mọi $$i = 1, 2, \dots, k$$.

Do với mọi $$i = 1, 2, \dots, k$$, $$p_i$$ là số nguyên tố lẻ và $$q_i - 1$$ là số nguyên dương chẵn, nên $$(2p_i, q_i - 1) \in \{2; 2p_i\}$$ với mọi $$i = 1, 2, \dots, k$$.

Nếu tồn tại $$i \in \{1; 2; \dots; k\}$$ sao cho $$(2p_i, q_i - 1) = 2$$, thì

$$2^{(2p_i, q_i - 1)} = 2^2 \not\equiv 1 \pmod{q_i} \quad (\text{do } (5)),$$

mâu thuẫn với $$(12)$$. Vì vậy

$$(2p_i, q_i - 1) = 2p_i$$

với mọi $$i = 1, 2, \dots, k$$. Suy ra, $$q_i - 1 \ge 2p_i$$, hay $$q_i \ge 2p_i + 1$$, với mọi $$i = 1, 2, \dots, k$$. $$(10)$$ được chứng minh.

Từ $$(9)$$, $$(10)$$ và $$(1)$$, suy ra

$$f(2^n + 1) \ge 2(p_1 + p_2 + \dots + p_k) + k + 3 = 2f(n) + g(n) + 3.$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Trong Lời giải trên, có sử dụng (không chứng minh) kết quả quen biết sau:

   *"Cho $$p$$ là một số nguyên tố, và cho $$a, m, n$$ là các số nguyên dương, $$(a, p) = 1$$. Khi đó, nếu $$a^m \equiv a^n \equiv 1 \pmod{p}$$ thì $$a^{(m, n)} \equiv 1 \pmod{p}$$."*

   Với các bạn đọc chưa biết kết quả nêu trên, các bạn hãy tự chứng minh, xem như một "bài tập về nhà".
2. Dễ thấy, với Lời giải trên, ta đã chứng minh được bất đẳng thức chặt hơn bất đẳng thức ở bài đã ra; đó là

   $$f(2^n + 1) \ge 2\sum_{i=1}^{k} s_i p_i + \sum_{i=1}^{k} s_i + 3,$$

   trong đó: $$k = g(n)$$; $$p_1, p_2, \dots, p_k$$ là tất cả các ước nguyên tố của $$n$$; $$s_i$$, $$i = 1, 2, \dots, k$$, là số các ước nguyên tố khác $$3$$ của $$2^{p_i} + 1$$.
3. Cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

*Lưu Thị Thanh Hà*

---

## Danh sách học sinh có lời giải hoàn chỉnh

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **THCS Nguyễn Thái Bình**, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P725).
- Trường **THCS Lê Quý Đôn**, Quận 3, Tp. Hồ Chí Minh: *Nguyễn Chánh Thiện* (lớp 9/12; P723, P725).
- Trường **THCS Lý Tự Trọng**, Thành phố Tam Kỳ, tỉnh Quảng Nam: *Phan Minh Huy* (P725).

**KHỐI THPT**

- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Đỗ Duy Quang* (lớp 11T1; P722, P723, P724, P725).
- Trường **THPT chuyên Hưng Yên**, tỉnh Hưng Yên: *Nguyễn Gia Khánh* (lớp 12 Toán 1; P729).
- Trường **THPT chuyên Tiền Giang**, tỉnh Tiền Giang: *Nguyễn Hữu Trí* (lớp 11 Toán; P721).
