---
layout: pi_article
issue_slug: "tap7-so04"
volume: 7
issue: "4"
year: 2023
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P661–P670)"
pages: "29-38"
lang: vi
permalink: /pi/tap7-so04/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

### P661. (Mức $$B$$)

Một xấp tiền giấy có $$120$$ tờ tiền, gồm các tờ tiền với mệnh giá $$10.000$$ đồng, $$50.000$$ đồng, và $$100.000$$ đồng. Số tờ tiền mệnh giá $$50.000$$ đồng là một số lớn hơn $$5$$ và chia hết cho $$5$$. Hỏi mỗi loại mệnh giá có bao nhiêu tờ tiền? Biết rằng, tổng mệnh giá của cả xấp tiền là $$8.600.000$$ đồng.

**Lời giải** *(dựa theo lời giải của tác giả bài toán).*

Giả sử $$x, y, z$$ tương ứng là số tờ tiền mệnh giá $$10.000$$ đồng, $$50.000$$ đồng, $$100.000$$ đồng. Theo các giả thiết của bài ra, ta có:

$$x, y, z \in \mathbb{N}^*, \; y > 5, \; y \text{ chia hết cho } 5, \text{ và}$$

$$\begin{cases} x + y + z = 120 & (1) \\ (x + 5y + 10z) \cdot 10^4 = 860 \cdot 10^4. & (2) \end{cases}$$

Từ $$(2)$$, ta được:

$$x + 5y + 10z = 860. \tag{3}$$

Từ $$(1)$$ và $$(3)$$, suy ra

$$4y + 9z = 740;$$

do đó, $$4(185 - y) = 9z$$. $$(4)$$

Vì $$z$$ là số nguyên và $$(4, 9) = 1$$ nên từ $$(4)$$ suy ra, $$185 - y$$ chia hết cho $$9$$. Mà $$185$$ chia $$9$$ dư $$5$$, nên $$y$$ chia $$9$$ dư $$5$$. Do đó

$$y = 9t + 5, \tag{5}$$

với $$t$$ là một số nguyên dương (vì $$y > 5$$).

Vì $$y$$ chia hết cho $$5$$ nên từ $$(5)$$ suy ra, $$9t$$ chia hết cho $$5$$.

Mà $$(9, 5) = 1$$ nên $$t$$ chia hết cho $$5$$. $$(6)$$

Thay $$(5)$$ vào $$(4)$$, ta được:

$$36(20 - t) = 9z;$$

suy ra, $$z = 80 - 4t$$. $$(7)$$

Thay $$(5)$$ và $$(7)$$ vào $$(3)$$, ta được:

$$x + 5t + 825 = 860;$$

suy ra, $$x = 5(7 - t)$$. $$(8)$$

Vì $$x > 0$$ nên từ $$(8)$$ và $$(6)$$, với lưu ý $$t \in \mathbb{N}^*$$, suy ra $$t = 5$$. Vì vậy, từ $$(8)$$, $$(5)$$ và $$(7)$$, ta được

$$x = 10, \; y = 50, \; z = 60.$$

Ngược lại, với $$x, y, z$$ là các số vừa nêu trên, ta có $$y$$ lớn hơn $$5$$, chia hết cho $$5$$, và

$$\begin{cases} x + y + z = 120 \\ (x + 5y + 10z) \cdot 10^4 = 860 \cdot 10^4. \end{cases}$$

Vậy, số tờ tiền mệnh giá $$10.000$$ đồng, $$50.000$$ đồng, $$100.000$$ đồng, tương ứng, là $$10$$ tờ, $$50$$ tờ, $$60$$ tờ.

**Bình luận và Nhận xét**

1. Để thuận tiện cho việc theo dõi lời giải của đông đảo đối tượng bạn đọc, trong lời giải trên, chúng tôi đã không sử dụng các ký hiệu của phép chia hết và phép đồng dư.
2. Trong số các bạn đọc đã gửi lời giải tới Tạp chí, một số bạn cho kết quả sai, do *không lưu ý* tới giả thiết “số tờ tiền mệnh giá $$50.000$$ đồng là một số lớn hơn $$5$$”.

*Lê Huy*

---

### P662. (Mức $$B$$)

Với mỗi số thực $$x$$, đặt $$f(x) = \sqrt[3]{x^3 - x}$$. Cho các số thực đôi một phân biệt $$a, b, c$$ thoả mãn

$$af(b) + bf(c) + cf(a) = af(c) + bf(a) + cf(b) = 0.$$

Chứng minh rằng $$a + b + c = 0$$.

**Lời giải** *(dựa theo đa số lời giải Tạp chí nhận được từ bạn đọc).*

Trước hết, ta nhắc lại (không chứng minh) kết quả rất quen thuộc sau:

*Nhận xét.* Với $$x, y, z$$ là ba số thực: Nếu $$x + y + z = 0$$ thì $$x^3 + y^3 + z^3 = 3xyz$$.

Theo Nhận xét trên, vì $$af(b) + bf(c) + cf(a) = 0$$ nên

$$a^3(f(b))^3 + b^3(f(c))^3 + c^3(f(a))^3 = abc \cdot f(a)f(b)f(c);$$

và vì $$af(c) + bf(a) + cf(b) = 0$$ nên

$$a^3(f(c))^3 + b^3(f(a))^3 + c^3(f(b))^3 = abc \cdot f(a)f(b)f(c).$$

Suy ra

$$a^3(f(b))^3 + b^3(f(c))^3 + c^3(f(a))^3 = a^3(f(c))^3 + b^3(f(a))^3 + c^3(f(b))^3. \tag{*}$$

Ta có:

$$\begin{aligned}
(*) &\iff a^3(b^3 - b) + b^3(c^3 - c) + c^3(a^3 - a) = a^3(c^3 - c) + b^3(a^3 - a) + c^3(b^3 - b) \\
&\iff a^3c - c^3a + c^3b - a^3b + b^3a - b^3c = 0 \\
&\iff ac(a^2 - c^2) - b(a^3 - c^3) + b^3(a - c) = 0 \\
&\iff (a - c)(a^2c + ac^2 - a^2b - abc - bc^2 + b^3) = 0 \\
&\iff (a - c)(a^2(c - b) + ac(c - b) - b(c^2 - b^2)) = 0 \\
&\iff (a - c)(c - b)(a^2 + ac - bc - b^2) = 0 \\
&\iff (a - c)(c - b)(a - b)(a + b + c) = 0 \\
&\iff a + b + c = 0 \quad (\text{do } a, b, c \text{ đôi một phân biệt}).
\end{aligned}$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có hai lời giải sai, do người giải bài đã *ngộ nhận* rằng, với giả thiết $$a + b + c \ne 0$$, ta có:

$$f(a) + f(b) + f(c) = \frac{a}{a+b+c}f(a) + \frac{b}{a+b+c}f(b) + \frac{c}{a+b+c}f(c)$$

$$\iff \frac{a}{a+b+c} = \frac{b}{a+b+c} = \frac{c}{a+b+c} = 1.$$

*Lưu Thị Thanh Hà*

---

### P663. (Mức $$B$$)

Cho hai đường tròn đồng tâm $$(C_1)$$ và $$(C_2)$$, có bán kính, tương ứng, là $$14$$ và $$50$$. Tìm số nguyên dương $$k$$ nhỏ nhất có tính chất: Nếu qua một điểm tuỳ ý nằm trên $$(C_1)$$, kẻ $$k$$ dây cung tuỳ ý của $$(C_2)$$ thì chắc chắn có một dây cung có độ dài không nguyên.

**Lời giải** *(dựa theo lời giải của bạn Trần Minh Hoàng, lớp 10T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh).*

Gọi $$O$$ là tâm chung của hai đường tròn $$(C_1)$$ và $$(C_2)$$.

Xét điểm $$M$$ tùy ý nằm trên $$(C_1)$$; và xét dây $$AB$$ tùy ý của $$(C_2)$$, đi qua $$M$$. Xảy ra các trường hợp sau:

- *Trường hợp 1:* $$AB$$ tiếp xúc với $$(C_1)$$ tại $$M$$ (xem Hình 1).

![Hình 1 bài P663](/public/pi/tap7-so04/figures/fig17-p663-hinh1.svg)

*Hình 1*

Khi đó, $$OM \perp AB$$ và do đó, $$M$$ là trung điểm của $$AB$$. Vì thế

$$AB = 2AM = 2\sqrt{OA^2 - OM^2} = 2\sqrt{50^2 - 14^2} = 96 \in \mathbb{Z}.$$

- *Trường hợp 2:* $$AB$$ cắt $$(C_1)$$ và đi qua $$O$$.

Trong trường hợp này, $$AB$$ là đường kính của $$(C_2)$$. Do đó

$$AB = 2 \cdot 50 = 100 \in \mathbb{Z}.$$

- *Trường hợp 3:* $$AB$$ cắt $$(C_1)$$ và không đi qua $$O$$ (xem Hình 2).

![Hình 2 bài P663](/public/pi/tap7-so04/figures/fig18-p663-hinh2.svg)

*Hình 2*

Gọi $$H$$ là trung điểm của $$AB$$; ta có, $$OH \perp AB$$. Do đó, $$AB$$ tiếp xúc với đường tròn tâm $$O$$, bán kính $$OH$$, và

$$AB = 2AM = 2\sqrt{OA^2 - OH^2}. \tag{1}$$

Do $$0 < OH < OM$$, từ $$(1)$$ suy ra

$$96 = 2\sqrt{OA^2 - OM^2} < AB < 2\sqrt{OA^2} = 2\sqrt{50^2} = 100.$$

Vì thế, độ dài $$AB$$ là số nguyên khi và chỉ khi $$AB \in \{97; 98; 99\}$$.

Từ $$(1)$$ ta có:

- $$AB = 97 \iff OH = \frac{\sqrt{591}}{2}$$;
- $$AB = 98 \iff OH = 3\sqrt{11}$$;
- $$AB = 99 \iff OH = \frac{\sqrt{199}}{2}$$.

Vì vậy, trong trường hợp này, độ dài dây $$AB$$ là số nguyên khi và chỉ khi dây $$AB$$ đi qua $$M$$ và tiếp xúc với một trong các đường tròn

$$\left(O, \frac{\sqrt{591}}{2}\right), \; \left(O, 3\sqrt{11}\right), \; \left(O, \frac{\sqrt{199}}{2}\right). \tag{2}$$

Dễ thấy, $$\frac{\sqrt{591}}{2}, 3\sqrt{11}, \frac{\sqrt{199}}{2} < 14 = OM$$; do đó, $$M$$ nằm ngoài cả ba đường tròn vừa nêu trên. Vì thế, với mỗi đường tròn, trong ba đường tròn đó, sẽ có đúng hai dây của $$(C_2)$$ đi qua $$M$$ và tiếp xúc đường tròn ấy. $$(3)$$

Vì ba đường tròn được nêu ở $$(2)$$ đồng tâm, nên không có hai đường tròn nào trong chúng có tiếp tuyến chung. Do đó, từ $$(2)$$ và $$(3)$$ suy ra, có $$2 \cdot 3 = 6$$ dây của $$(C_2)$$ đi qua $$M$$ và có độ dài nguyên.

Từ kết quả xét ba trường hợp trên, suy ra, với mỗi điểm $$M$$ nằm trên $$(C_1)$$ có đúng $$1 + 1 + 6 = 8$$ dây của $$(C_2)$$ đi qua $$M$$ và có độ dài nguyên. Vì thế, số nguyên dương $$k$$ nhỏ nhất, thỏa mãn yêu cầu đề bài, bằng $$9$$.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, lời giải của bạn *Trần Minh Hoàng* là lời giải duy nhất đúng và hoàn chỉnh. Trong số các lời giải còn lại:

- Có *hai lời giải không được chấp nhận là lời giải hoàn chỉnh*, do người giải bài chỉ liệt kê các khẳng định mang tính mấu chốt, mà không có bất kỳ sự giải thích nào cho tính đúng của các khẳng định đó;
- Có *ba lời giải sai*, do người giải bài đã mắc một trong các lỗi sau:
  + Nhầm lẫn một điều kiện cần thành điều kiện cần và đủ;
  + Giải một bài toán hoàn toàn khác, không liên quan một chút nào với bài đã ra.

*Hà Thanh*

---

### P664. (Mức $$B$$)

Giải hệ phương trình

$$\begin{cases}
x^{23} = 3y^{21} - 2z^{19} \\
y^{23} = 3z^{21} - 2x^{19} \\
z^{23} = 3x^{21} - 2y^{19}.
\end{cases}$$

**Lời giải** *(dựa theo đa số lời giải Tạp chí nhận được từ bạn đọc).*

- Giả sử $$(x, y, z)$$ là một nghiệm của hệ phương trình đã cho.

Vì tính đối xứng vòng quanh của hệ đã cho đối với $$x, y, z$$, nên không mất tính tổng quát, có thể giả sử $$x = \max\{x, y, z\}$$ (tức, giả sử $$x \ge y$$ và $$x \ge z$$).

Khi đó, ta có $$x^{23} \ge z^{23}$$; vì thế, từ phương trình thứ nhất và phương trình thứ ba của hệ đã cho, ta được:

$$3y^{21} - 2z^{19} \ge 3x^{21} - 2y^{19}.$$

Do đó

$$2y^{19} - 2z^{19} \ge 3x^{21} - 3y^{21} \ge 0 \quad (\text{do từ } x \ge y \text{ suy ra } x^{21} \ge y^{21});$$

suy ra, $$y \ge z$$. Do đó, $$y^{23} \ge z^{23}$$; vì thế, từ phương trình thứ hai và phương trình thứ ba của hệ đã cho, ta được:

$$3z^{21} - 2x^{19} \ge 3x^{21} - 2y^{19}.$$

Do đó

$$2y^{19} - 2x^{19} \ge 3x^{21} - 3z^{21} \ge 0 \quad (\text{do từ } x \ge z \text{ suy ra } x^{21} \ge z^{21}); \tag{1}$$

suy ra, $$y \ge x$$. Mà $$x \ge y$$ nên $$x = y$$. $$(2)$$

Vì thế, từ $$(1)$$ ta có:

$$0 \ge 3x^{21} - 3z^{21} \ge 0;$$

suy ra, $$3x^{21} - 3z^{21} = 0$$; do đó, $$x = z$$. $$(3)$$

Từ $$(2)$$ và $$(3)$$ suy ra, $$x = y = z$$.

Thế $$y = x$$ và $$z = x$$ vào phương trình thứ nhất của hệ đã cho, ta được:

$$x^{23} = 3x^{21} - 2x^{19}. \tag{4}$$

Ta có:

$$\begin{aligned}
(4) &\iff x^{19}(x^4 - 3x^2 + 2) = 0 \\
&\iff x^{19}(x^2 - 1)(x^2 - 2) = 0 \\
&\iff x = 0, \; x = \pm 1, \; x = \pm\sqrt{2}.
\end{aligned}$$

Như vậy, nếu $$(x, y, z)$$ là nghiệm của hệ đã cho thì

$$(x, y, z) \in \{(-\sqrt{2}, -\sqrt{2}, -\sqrt{2}), (-1, -1, -1), (0, 0, 0), (1, 1, 1), (\sqrt{2}, \sqrt{2}, \sqrt{2})\}. \tag{5}$$

- Ngược lại, dễ thấy, nếu bộ số $$(x, y, z)$$ có $$x = y = z$$, và $$x$$ là nghiệm của phương trình $$(4)$$, thì bộ số đó là nghiệm của hệ đã cho.

Vì vậy, tất cả các bộ số $$(x, y, z)$$ được nêu ở $$(5)$$ là tất cả các nghiệm của hệ đã cho.

**Bình luận và Nhận xét**

Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, *có ba lời giải sai*, do người giải bài đã mắc một trong các lỗi sau:

- *Nhận thức sai* rằng, hệ đã cho là hệ đối xứng đối với $$x, y, z$$; vì thế, *làm mất tính tổng quát*, khi giả sử $$x \ge y \ge z$$.
- *Khẳng định sai* rằng, “với mọi $$n \in \mathbb{N}^*$$, với mọi $$a, b \in \mathbb{R}$$, từ $$a < b$$ suy ra $$a^n < b^n$$”.
- Giải sai phương trình $$(4)$$ (theo ký hiệu ở lời giải trên).

*Lưu Thị Thanh Hà*

---

### P665. (Mức $$B$$)

Cho số thực $$k \ge 1$$, và cho tam giác đều $$ABC$$ cạnh $$a$$. Một điểm $$M$$ di động trên đường tròn ngoại tiếp của tam giác đó. Hãy tìm giá trị nhỏ nhất và lớn nhất của biểu thức $$S = kMA + MB + MC$$.

**Lời giải** *(của người chấm bài).*

Trước hết, ta nhắc lại (không chứng minh) kết quả quen thuộc sau:

**Bổ đề.** Cho tam giác đều $$ABC$$, và cho điểm $$M$$ tùy ý, nằm trên đường tròn ngoại tiếp của tam giác đó. Khi đó, trong ba đoạn thẳng $$MA, MB, MC$$, có một đoạn có độ dài bằng tổng độ dài của hai đoạn còn lại.

*Trở lại bài toán.*

Gọi $$O$$ là tâm đường tròn ngoại tiếp tam giác đều $$ABC$$. Xảy ra các trường hợp sau:

- *Trường hợp 1:* $$M$$ thuộc cung nhỏ $$BC$$ của đường tròn $$(O)$$. (Xem Hình 1.)

![Hình 1 bài P665](/public/pi/tap7-so04/figures/fig19-p665-hinh1.svg)

*Hình 1*

Khi đó, do các cung nhỏ $$AB, BC, CA$$ bằng nhau (vì $$ABC$$ là tam giác đều), nên cả hai cung nhỏ $$MB, MC$$ đều không vượt quá cung nhỏ $$MA$$. Do đó, $$MB, MC \le MA$$. Vì thế, theo Bổ đề, $$MA = MB + MC$$; suy ra

$$S = (k + 1)MA. \tag{1}$$

Do cung nhỏ $$AB$$ không vượt quá cung nhỏ $$AM$$ nên $$MA \ge AB = a$$. $$(2)$$

Do ngoại tiếp tam giác đều cạnh $$a$$, nên $$(O)$$ có đường kính bằng $$\frac{2\sqrt{3}a}{3}$$; do đó,

$$MA \le \frac{2\sqrt{3}a}{3}. \tag{3}$$

Từ $$(1)$$, $$(2)$$ và $$(3)$$, với lưu ý $$k + 1 > 0$$, suy ra

$$(k + 1)a \le S \le \frac{2\sqrt{3}(k + 1)a}{3}. \tag{4}$$

- *Trường hợp 2:* $$M$$ thuộc cung lớn $$BC$$ của $$(O)$$. (Xem Hình 2.)

![Hình 2 bài P665](/public/pi/tap7-so04/figures/fig20-p665-hinh2.svg)

*Hình 2*

Trong trường hợp này, vì $$B$$ và $$C$$ đối xứng với nhau qua đường thẳng $$AO$$ (do $$ABC$$ là tam giác đều), nên không mất tính tổng quát, có thể giả sử $$M$$ thuộc cung nhỏ $$AB$$.

Khi đó, cả hai cung nhỏ $$MA, MB$$ đều không vượt quá cung nhỏ $$MC$$. Do đó, $$MA, MB \le MC$$. Vì thế, theo Bổ đề,

$$MC = MA + MB. \tag{5}$$

Do cung nhỏ $$AC$$ không vượt quá cung nhỏ $$MC$$, nên $$MC \ge AC = a$$. $$(6)$$

Từ $$(5)$$ và $$(6)$$, với lưu ý $$k - 1 \ge 0$$, suy ra

$$S = (k - 1)MA + (MA + MB) + MC = (k - 1)MA + 2MC \ge 2a. \tag{7}$$

Tiếp theo, do đường kính đường tròn $$(O)$$ bằng $$\frac{2\sqrt{3}a}{3}$$, nên $$MC \le \frac{2\sqrt{3}a}{3}$$. $$(8)$$

Từ $$(5)$$ và $$(8)$$, với lưu ý $$k + 1 > 0$$ và $$MB \le kMB$$ (do $$k \ge 1$$), suy ra

$$S \le k(MA + MB) + MC = (k + 1)MC \le \frac{2\sqrt{3}(k + 1)a}{3}. \tag{9}$$

Từ $$(7)$$ và $$(9)$$, ta được:

$$2a \le S \le \frac{2\sqrt{3}(k + 1)a}{3}. \tag{10}$$

- Từ $$(4)$$ và $$(10)$$, với lưu ý $$2a \le (k + 1)a$$ (do $$k \ge 1$$), suy ra, với mọi vị trí của $$M$$ trên $$(O)$$, luôn có:

$$2a \le S \le \frac{2\sqrt{3}(k + 1)a}{3}.$$

Hơn nữa, dễ thấy, $$S = 2a$$ khi $$M \equiv A$$, và $$S = \frac{2\sqrt{3}(k + 1)a}{3}$$ khi $$M$$ đối xứng với $$A$$ qua $$O$$.

Vậy, giá trị nhỏ nhất và giá trị lớn nhất của $$S$$, tương ứng, bằng $$2a$$ và $$\frac{2\sqrt{3}(k + 1)a}{3}$$.

**Bình luận và Nhận xét**

1. Bổ đề ở Lời giải trên là một kết quả đã được đề cập trong Sách Bài tập Toán 9 Tập 2 (NXB Giáo dục), dưới dạng một bài tập (bài 20, trang 102).
2. Rất tiếc, tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải không đúng, do người giải bài đã mắc một trong các lỗi sau:
   - Ngộ nhận rằng, chỉ cần khảo sát các giá trị của biểu thức $$S$$, với giả thiết $$M$$ di động trên cung nhỏ $$BC$$;
   - Đưa ra các kết luận về giá trị nhỏ nhất và giá trị lớn nhất của $$S$$ ngay sau khi mới chỉ chứng minh được các đánh giá cho $$S$$, mà chưa kiểm tra khả năng xảy ra dấu “$$=$$” ở các đánh giá đó;
   - Đưa ra lời giải cho một bài toán, khác bài đã ra.

*Hạ Vũ Anh*

---

### P666. (Mức $$B$$)

Cho số nguyên $$n \ge 13$$. Chia hình vuông cạnh $$n$$ thành năm hình chữ nhật, như ở hình dưới đây. Hỏi, độ dài các cạnh của năm hình chữ nhật đó có thể là $$1, 2, 3, 4, 5, 6, 7, 8, 9, 10$$ hay không? Vì sao?

![Hình đề bài P666](/public/pi/tap7-so04/figures/fig21-p666-hinh0.svg)

**Lời giải** *(dựa theo lời giải của bạn Phùng Việt Cường, lớp 11 Toán 2, trường THPT chuyên Lê Hồng Phong, tỉnh Nam Định).*

Giả sử có thể phân chia hình vuông cạnh $$n$$ thành năm hình chữ nhật, thỏa mãn các yêu cầu của đề bài.

Ký hiệu $$a_1, a_2, \dots, a_{10}$$ là độ dài các cạnh của năm hình chữ nhật trong phân chia nói trên, như ở Hình 1 dưới đây.

![Hình 1 bài P666](/public/pi/tap7-so04/figures/fig22-p666-hinh1.svg)

*Hình 1*

Ta có $$\{a_1; a_2; \dots; a_{10}\} = \{1; 2; \dots; 10\}$$, và

$$n = a_1 + a_2 = a_3 + a_4 = a_5 + a_6 = a_7 + a_8.$$

Do đó

$$4n = a_1 + a_2 + a_3 + a_4 + a_5 + a_6 + a_7 + a_8 \le 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10 = 52;$$

suy ra, $$n \le 13$$. Mà theo giả thiết, $$n \ge 13$$, nên $$n = 13$$.

Như vậy, với $$n \ge 13$$, ta có thể phân chia hình vuông cạnh $$n$$ thành năm hình chữ nhật thỏa mãn các yêu cầu của đề bài, chỉ khi $$n = 13$$.

Với $$n = 13$$, phân chia được thể hiện ở Hình 2 dưới đây thỏa mãn các yêu cầu của đề bài.

![Hình 2 bài P666](/public/pi/tap7-so04/figures/fig23-p666-hinh2.svg)

*Hình 2*

Vậy, nếu $$n = 13$$ thì câu trả lời cho câu hỏi đặt ra ở bài toán là “*có thể*”; nếu $$n > 13$$ thì câu trả lời là “*không thể*”.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, có một lời giải sai (do người giải bài đã mắc khá nhiều lỗi logic trong các lập luận) và một lời giải không được chấp nhận là lời giải hoàn chỉnh, do có câu trả lời không chính xác cho câu hỏi của bài toán và mắc một số lỗi “chính tả” trong các diễn đạt toán học.

*Lê Huy*

---

### P667. (Mức $$A$$)

Chứng minh rằng

$$8(x + y - 1)^2 - 9xy(x + y - 1) + xy \ge 0$$

với mọi $$x, y \in [0; 1]$$.

**Lời giải** *(của người chấm bài).*

Đặt $$a = \frac{x+y}{2}$$; khi đó, bất đẳng thức của đề bài trở thành

$$4(2a - 1)^2 + xy(5 - 9a) \ge 0. \tag{1}$$

Vì $$x, y \in [0; 1]$$ nên $$a \in [0; 1]$$.

Nếu $$0 \le a \le \frac{5}{9}$$ thì bất đẳng thức $$(1)$$ hiển nhiên đúng.

Xét $$\frac{5}{9} < a \le 1$$.

Khi đó, $$5 - 9a < 0$$. $$(2)$$

Theo bất đẳng thức trung bình cộng – trung bình nhân, ta có:

$$a^2 = \left(\frac{x+y}{2}\right)^2 \ge xy. \tag{3}$$

Từ $$(2)$$ và $$(3)$$, suy ra

$$\begin{aligned}
4(2a - 1)^2 + xy(5 - 9a) &\ge 4(2a - 1)^2 + a^2(5 - 9a) \\
&= 4 - 16a + 21a^2 - 9a^3 \\
&= (1 - a)(2 - 3a)^2 \ge 0 \quad (\text{do } a \le 1).
\end{aligned}$$

Bất đẳng thức $$(1)$$ được chứng minh; và vì thế, bất đẳng thức của bài ra được chứng minh.

**Bình luận và Nhận xét**

1. Dễ dàng chứng minh được rằng, dấu “$$=$$” ở bất đẳng thức của đề bài xảy ra khi và chỉ khi

$$(x, y) \in \left\{(0, 1), (1, 0), (1, 1), \left(\frac{2}{3}, \frac{2}{3}\right)\right\}.$$

2. Bằng cách đặt $$z = 2 - x - y$$, có thể biến đổi bất đẳng thức của đề bài về bất đẳng thức Schur bậc ba

$$xyz \ge (x + y - z)(y + z - x)(z + x - y).$$

Vì thế, có thể nói, bất đẳng thức của bài ra là một trường hợp đặc biệt của bất đẳng thức vừa nêu trên, khi $$z = 2 - x - y$$.

3. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một số lời giải sai, do người giải bài đã nhầm lẫn chiều của các bất đẳng thức, hoặc thực hiện sai một số tính toán.

*Võ Quốc Bá Cẩn*

---

### P668. (Mức $$A$$)

Cho số nguyên $$n \ge 2$$. Có $$n$$ con ếch nằm trên một trục số, tại $$n$$ điểm tuỳ ý, thuộc tập $$2n$$ điểm $$1, 2, \dots, 2n$$. Vào cùng một thời điểm, mỗi con ếch đều nhảy đến một trong số $$n$$ điểm còn lại, thuộc tập $$2n$$ điểm vừa nêu, sao cho không có hai con nào cùng nhảy tới một điểm. Chứng minh rằng

a) Tổng khoảng cách $$n$$ con ếch đã nhảy không vượt quá $$n^2$$.

b) Tồn tại một phương án nhảy của $$n$$ con ếch, sao cho tổng khoảng cách chúng đã nhảy đúng bằng $$n^2$$.

**Lời giải** *(dựa theo lời giải của tác giả bài toán).*

Lần lượt, theo thứ tự từ bé đến lớn, ký hiệu $$a_1, a_2, \dots, a_n$$ là các điểm mà $$n$$ con ếch nằm ở thời điểm ban đầu.

Với mỗi $$i = 1, 2, \dots, n$$, gọi con ếch nằm ở điểm $$a_i$$ là con ếch thứ $$i$$.

Với mỗi $$i = 1, 2, \dots, n$$, ký hiệu $$b_i$$ là điểm con ếch thứ $$i$$ nhảy đến.

Theo giả thiết của bài ra,

$$\{a_1; a_2; \dots; a_n; b_1; b_2; \dots; b_n\} = \{1; 2; \dots; 2n\}. \tag{1}$$

Với mỗi $$i = 1, 2, \dots, n$$, khoảng cách con ếch thứ $$i$$ đã nhảy là $$\lvert a_i - b_i \rvert$$.

Ký hiệu $$S$$ là tổng khoảng cách $$n$$ con ếch đã nhảy. Do với mọi $$i = 1, 2, \dots, n$$,

$$\lvert a_i - b_i \rvert = \max\{a_i, b_i\} - \min\{a_i, b_i\},$$

nên

$$S = \sum_{i=1}^n \max\{a_i, b_i\} - \sum_{i=1}^n \min\{a_i, b_i\}. \tag{2}$$

a) Do $$(1)$$ nên

$$\sum_{i=1}^n \max\{a_i, b_i\} \le (n+1) + (n+2) + \dots + 2n = n^2 + \sum_{k=1}^n k, \tag{3}$$

$$\sum_{i=1}^n \min\{a_i, b_i\} \ge \sum_{k=1}^n k. \tag{4}$$

Từ $$(2)$$, $$(3)$$ và $$(4)$$, suy ra

$$S \le \left(n^2 + \sum_{k=1}^n k\right) - \sum_{k=1}^n k = n^2.$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

b) Lần lượt, theo thứ tự từ lớn đến bé, ký hiệu $$c_1, c_2, \dots, c_n$$ là các phần tử của tập hợp

$$\{1; 2; \dots; 2n\} \setminus \{a_1; a_2; \dots; a_n\}.$$

Xảy ra hai trường hợp sau:

- *Trường hợp 1:* $$1 \le a_1 < a_2 < \dots < a_n \le n$$.

Khi đó, $$\{c_1, c_2, \dots, c_n\} = \{n+1; n+2; \dots; 2n\}$$.

Do đó, với mọi $$i = 1, 2, \dots, n$$,

$$\max\{a_i, c_i\} = c_i \ge n+1, \quad \min\{a_i, c_i\} = a_i \le n.$$

- *Trường hợp 2:* Tồn tại $$h \in \mathbb{N}^*$$ sao cho $$1 \le a_1 < \dots < a_h \le n < a_{h+1} < \dots < a_n \le 2n$$.

Khi đó, $$c_1 > \dots > c_h \ge n+1 > c_{h+1} > \dots > c_n \ge 1$$.

Do đó, với mọi $$i = 1, 2, \dots, h$$,

$$\max\{a_i, c_i\} = c_i \ge n+1, \quad \min\{a_i, c_i\} = a_i \le n;$$

và với mọi $$i = h+1, \dots, n$$,

$$\max\{a_i, c_i\} = a_i \ge n+1, \quad \min\{a_i, c_i\} = c_i \le n.$$

Từ kết quả xét hai trường hợp trên, suy ra, ta luôn có

$$\max\{a_i, c_i\} \ge n+1, \quad \min\{a_i, c_i\} \le n, \tag{5}$$

với mọi $$i = 1, 2, \dots, n$$.

Xét phương án nhảy như sau của $$n$$ con ếch: Với mỗi $$i = 1, 2, \dots, n$$, $$b_i = c_i$$.

Khi đó, theo $$(5)$$,

$$\max\{a_i, b_i\} \ge n+1, \quad \min\{a_i, b_i\} \le n,$$

với mọi $$i = 1, 2, \dots, n$$.

Do đó, với lưu ý tới $$(1)$$, ta có:

$$\sum_{i=1}^n \max\{a_i, b_i\} = (n+1) + (n+2) + \dots + 2n = n^2 + \sum_{k=1}^n k,$$

$$\sum_{i=1}^n \min\{a_i, b_i\} = \sum_{k=1}^n k.$$

Vì thế, theo $$(2)$$, $$S = n^2$$.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tạp chí đã nhận được hai lời giải, từ bạn đọc; trong đó, rất tiếc, có một lời giải sai ở ý b), do người giải bài, khi xây dựng phương án nhảy của $$n$$ con ếch, đã áp đặt vị trí ban đầu của chúng là $$n$$ điểm $$1, 2, \dots, n$$.

*Nguyễn Khắc Minh*

---

### P669. (Mức $$A$$)

Cho tam giác nhọn $$ABC$$, với $$AB < AC$$, nội tiếp đường tròn $$(O)$$. Gọi $$M, N$$ tương ứng là trung điểm của các cung $$BC$$ lớn và cung $$BC$$ nhỏ. Trên đường thẳng $$AN$$, lấy điểm $$D$$ sao cho $$D$$ nằm trong tam giác $$ABC$$ và không trùng với tâm đường tròn nội tiếp tam giác ấy. Trên đoạn thẳng $$MD$$, lấy điểm $$T$$ sao cho $$\angle MBT = \angle DCB$$. Chứng minh rằng trực tâm của tam giác $$TND$$ nằm trên đường thẳng $$BC$$.

**Lời giải** *(của người chấm bài).*

![Hình bài P669](/public/pi/tap7-so04/figures/fig24-p669-hinh.svg)

Gọi $$K$$ là giao điểm thứ hai, khác $$M$$, của $$MD$$ và $$(O)$$.

Do $$M$$ là điểm chính giữa cung $$BAC$$ nên

$$\angle BKT = \angle BKM = \angle MKC = \angle DKC. \tag{1}$$

Do $$BKCM$$ là tứ giác nội tiếp, nên $$\angle BMK = \angle BCK$$; kết hợp với giả thiết $$\angle MBT = \angle DCB$$, suy ra

$$\angle BTK = \angle MBT + \angle BMK = \angle DCB + \angle BCK = \angle DCK. \tag{2}$$

Từ $$(1)$$ và $$(2)$$, suy ra $$\triangle BKT \sim \triangle DKC$$; do đó

$$\frac{KB}{KT} = \frac{KD}{KC}. \tag{3}$$

Gọi $$H$$ là giao điểm của $$NK$$ và $$BC$$.

Từ giả thiết về vị trí của các điểm $$M, N$$, suy ra $$MN$$ là đường kính của $$(O)$$. Do đó, $$KN \perp KM$$; mà $$KM$$ là phân giác trong của góc $$BKC$$ (vì $$M$$ là điểm chính giữa cung $$BAC$$), nên $$KN$$ là phân giác ngoài của góc $$BKC$$. Suy ra, $$\angle NKC = \angle BKH$$. $$(4)$$

Vì $$BKNC$$ là tứ giác nội tiếp, nên

$$\angle KNC = \angle KBH. \tag{5}$$

Từ $$(4)$$ và $$(5)$$, suy ra $$\triangle NKC \sim \triangle BKH$$; do đó

$$\frac{KC}{KN} = \frac{KH}{KB}. \tag{6}$$

Từ $$(3)$$ và $$(6)$$, suy ra

$$\frac{KH}{KT} = \frac{KH}{KB} \cdot \frac{KB}{KT} = \frac{KC}{KN} \cdot \frac{KD}{KC} = \frac{KD}{KN}.$$

Mà $$\angle TKH = \angle NKD = 90^\circ$$ (do $$KN \perp KM$$, theo chứng minh trên), nên $$\triangle KHT \sim \triangle KDN$$. Suy ra

$$\angle THK = \angle NDK = 90^\circ - \angle KND.$$

Do đó

$$\angle THN + \angle HND = \angle THK + \angle KND = 90^\circ.$$

Suy ra, $$TH \perp ND$$. Mà $$NH \perp TD$$ (do $$KN \perp KM$$, theo chứng minh trên), nên $$H$$ là trực tâm của tam giác $$TND$$. Vì vậy, trực tâm của tam giác $$TND$$ nằm trên đường thẳng $$BC$$.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có một lời giải không được chấp nhận là lời giải đúng, do người giải bài đã sử dụng chưa đúng một dấu hiệu nhận biết trực tâm của một tam giác.

*Hạ Vũ Anh*

---

### P670. (Mức $$A$$)

Hỏi, có thể chọn được tối đa bao nhiêu điểm nguyên trong mặt phẳng toạ độ, sao cho đoạn thẳng nối hai điểm bất kỳ trong chúng chứa đúng $$2022$$ điểm nguyên? *(Trong mặt phẳng toạ độ, một điểm được gọi là điểm nguyên, nếu cả hoành độ và tung độ của nó đều là các số nguyên.)*

**Lời giải** *(của người chấm bài).*

Trong phần trình bày dưới đây, $$\gcd(a, b)$$ ký hiệu ước chung lớn nhất của hai số nguyên $$a, b$$.

Trước hết, ta nhắc lại kết quả quen biết sau:

**Bổ đề.** Trong mặt phẳng tọa độ $$Oxy$$, cho hai điểm nguyên phân biệt $$A(a, b)$$ và $$B(u, v)$$. Khi đó, số điểm nguyên thuộc đoạn thẳng $$AB$$ bằng $$\gcd(a - u, b - v) + 1$$.

*Chứng minh.*

Không mất tính tổng quát, giả sử $$b \ge v$$.

Xét phép tịnh tiến theo vectơ $$\overrightarrow{BO}$$. Qua phép tịnh tiến này, điểm $$A$$ biến thành điểm $$A'(a - u, b - v)$$, và điểm $$B$$ biến thành gốc tọa độ $$O$$. Dễ thấy, số điểm nguyên thuộc đoạn thẳng $$AB$$ bằng số điểm nguyên thuộc đoạn thẳng $$OA'$$.

Gọi $$s$$ là số điểm nguyên thuộc đoạn thẳng $$OA'$$.

Do $$b \ge v$$ nên xảy ra hai trường hợp sau:

- *Trường hợp 1:* $$b = v$$.

Khi đó, $$A'$$ là điểm nằm trên trục hoành, và có hoành độ là $$a - u$$. Vì vậy

$$s = \lvert a - u \rvert + 1 = \gcd(a - u, 0) + 1 = \gcd(a - u, b - v) + 1.$$

- *Trường hợp 2:* $$b > v$$.

Đặt $$d = \gcd(a - u, b - v)$$.

Khi đó, tồn tại $$c \in \mathbb{Z}$$ và $$k \in \mathbb{N}^*$$ nguyên tố cùng nhau, sao cho

$$a - u = cd \text{ và } b - v = kd.$$

Xảy ra hai trường hợp sau:

+ *Trường hợp 2.1:* $$a = u$$.

Khi đó, $$A'$$ là điểm nằm trên trục tung, và có tung độ là $$b - v$$. Vì thế

$$s = (b - v) + 1 = \gcd(0, b - v) + 1 = \gcd(a - u, b - v) + 1.$$

+ *Trường hợp 2.2:* $$a \ne u$$.

Khi đó, $$c \ne 0$$; do đó, đường thẳng $$OA'$$ có phương trình:

$$y = \frac{k}{c}x.$$

Vì thế, với điểm $$M(x_M, y_M)$$ tùy ý thuộc đoạn thẳng $$OA'$$, ta có $$0 \le y_M \le kd$$, và

$$y_M = \frac{k}{c}x_M.$$

Từ đó, do $$\gcd(c, k) = 1$$, suy ra, điểm $$M(x_M, y_M)$$ thuộc đoạn thẳng $$OA'$$ là điểm nguyên khi và chỉ khi $$x_M = hc$$, với $$h$$ là số tự nhiên thỏa mãn $$0 \le h \le d$$. Vì vậy

$$s = d + 1 = \gcd(a - u, b - v) + 1.$$

Kết quả xét các trường hợp nêu trên cho ta điều phải chứng minh theo yêu cầu của Bổ đề.

*Trở lại bài toán.*

Xét số nguyên dương $$n$$, mà với nó, tồn tại $$n$$ điểm phân biệt $$A_1(x_1, y_1), A_2(x_2, y_2), \dots, A_n(x_n, y_n)$$, sao cho đoạn thẳng nối hai điểm bất kỳ trong chúng chứa đúng $$2022$$ điểm nguyên.

Khi đó, theo Bổ đề,

$$\gcd(x_i - x_j, y_i - y_j) = 2021, \tag{1}$$

với mọi $$i, j \in \{1; 2; \dots; n\}, \; i \ne j$$.

Với mỗi $$i = 1, 2, \dots, n$$, gọi $$r_i$$ và $$s_i$$ tương ứng là số dư trong phép chia $$x_i$$ và $$y_i$$ cho $$2$$.

Khi đó, do $$r_i, s_i \in \{0; 1\}$$ với mọi $$i \in \{1; 2; \dots; n\}$$, nên

$$(r_i, s_i) \in \{(0, 0); (0, 1); (1, 0); (1, 1)\}$$

với mọi $$i \in \{1; 2; \dots; n\}$$.

Vì thế, nếu $$n \ge 5$$ thì theo nguyên lý Dirichlet, tồn tại $$p \ne q, \; p, q \in \{1; 2; \dots; n\}$$, sao cho

$$(r_p, s_p) = (r_q, s_q).$$

Nghĩa là, tồn tại $$p \ne q, \; p, q \in \{1; 2; \dots; n\}$$, sao cho

$$x_p \equiv x_q \pmod{2} \text{ và } y_p \equiv y_q \pmod{2}. \tag{2}$$

Từ $$(2)$$ và $$(1)$$, suy ra

$$2 \mid \gcd(x_p - x_q, y_p - y_q) = 2021,$$

là điều vô lý. Vì vậy, $$n \le 4$$.

Hơn nữa, bằng cách sử dụng Bổ đề, dễ dàng chứng minh được rằng, đoạn thẳng nối hai điểm bất kỳ trong bốn điểm $$A(0, 0)$$, $$B(0, 2021)$$, $$C(2021, 0)$$, $$D(2021, 2021)$$, chứa đúng $$2022$$ điểm nguyên.

Vậy, có thể chọn được tối đa bốn điểm nguyên trong mặt phẳng tọa độ, sao cho đoạn thẳng nối hai điểm bất kỳ trong chúng chứa đúng $$2022$$ điểm nguyên.

**Bình luận và Nhận xét**

1. Lời giải trên cho thấy, bài đã ra là một khai thác nhẹ nhàng, thú vị đối với một kết quả cơ bản, quen biết về lưới nguyên trong mặt phẳng (Bổ đề trong lời giải trên).
2. Ở lời giải trên, thay $$2021$$ bởi $$2n - 1$$, $$2022$$ bởi $$2n$$, và $$n$$ bởi $$m$$, ta sẽ thu được một chứng minh cho khẳng định sau:

   *“Với mọi số nguyên dương $$n$$, luôn chọn được tối đa bốn điểm nguyên trong mặt phẳng tọa độ, sao cho đoạn thẳng nối hai điểm bất kỳ trong chúng chứa đúng $$2n$$ điểm nguyên.”*

3. Trong số các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, có hai lời giải không được chấp nhận là lời giải hoàn chỉnh, do trong các lời giải đó có một số lập luận không chặt chẽ, thiếu chính xác.

*Nguyễn Khắc Minh*

---

### DANH SÁCH HỌC SINH CÓ LỜI GIẢI HOÀN CHỈNH

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

**KHỐI THCS**

- Trường **THCS xã Pom Lót**, huyện Điện Biên, tỉnh Điện Biên: *Nguyễn Ngọc Diệp* (lớp 9D3; P661).

**KHỐI THPT**

- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Lư Gia Hưng* (lớp 11T1; P662), *Đỗ Duy Quang* (lớp 11T1; P662, P664).
- Trường **THPT Chi Lăng**, tỉnh Gia Lai: *Phan Trịnh Nguyên* (lớp 10A1; P661).
- Trường **THPT chuyên Hà Tĩnh**, tỉnh Hà Tĩnh: *Trần Minh Hoàng* (lớp 10T1; P662, P663, P666, P667, P670).
- Trường **THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Nguyễn Hoàng Anh* (lớp 11 Toán 2; P664), *Phùng Việt Cường* (lớp 11 Toán 2; P661, P664, P666), *Nguyễn Đức Khải* (lớp 11 Toán 2; P667), *Ninh Thị Mai Linh* (lớp 12 Toán 1; P661, P664), *Đồng Đức Mạnh* (lớp 11 Toán 1; P661), *Hà Thị Kim Oanh* (lớp 12 Toán 1; P664, P669), *Nguyễn Xuân Tiến* (lớp 11 Toán 2; P667).
- Trường **THPT chuyên Nguyễn Bỉnh Khiêm**, tỉnh Quảng Nam: *Trịnh Quốc Khánh* (lớp 11 chuyên Toán; P669).
- Trường **THPT chuyên Tiền Giang**, tỉnh Tiền Giang: *Trần Phúc Thịnh* (lớp 10 Toán; P661), *Nguyễn Hữu Trí* (lớp 10 Toán; P661).
- Trường **THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Nguyễn Thị Nhật Thảo* (lớp 11 Toán 2; P661), *Trần Thị Thanh Thư* (lớp 12 Toán 1; P661), *Đặng Quỳnh Bảo Uyên* (lớp 11 Toán 2; P661).
- Trường **THPT chuyên Khoa học tự nhiên**, ĐH Khoa học tự nhiên – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 10A1 Toán; P667, P668, P669).
- Trường **THPT chuyên Sư phạm**, ĐH Sư phạm Hà Nội: *Hồ Trần Khánh Linh* (lớp 12 Toán 2; P667, P669).
