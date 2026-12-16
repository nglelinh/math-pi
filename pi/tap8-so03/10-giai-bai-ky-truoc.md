---
layout: pi_article
issue_slug: "tap8-so03"
volume: 8
issue: "3"
year: 2024
slug: "10-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P751–P760)"
pages: "29–39"
lang: vi
permalink: /pi/tap8-so03/10-giai-bai-ky-truoc/
---

## P751 *(Mức B)*

Người ta ghép khít năm hình chữ nhật bằng nhau với nhau, để được một hình dài $$27\text{ cm}$$ và rộng $$15\text{ cm}$$, như ở hình vẽ dưới đây. Biết rằng, đoạn thẳng $$AC$$ chia hình đó thành hai phần có diện tích bằng nhau. Hãy tính độ dài đoạn thẳng $$AB$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p751.svg" alt="Hình vẽ bài P751 và lời giải">
</figure>

**Lời giải** *(dựa theo cách giải của bạn Liêu Vĩ Hào, lớp 10T1, trường THPT chuyên Nguyễn Quang Diệu, tỉnh Đồng Tháp).*

Ta gọi mỗi hình chữ nhật, trong năm hình chữ nhật bằng nhau, là một hình chữ nhật con.

Gọi $$x\ (\text{cm})$$ là độ dài đoạn thẳng $$AB$$. Lấy điểm $$D$$, như ở Hình lời giải trên. Khi đó, theo hình vẽ ở bài ra,

$$CD = 15\text{ cm}, \quad \text{và} \quad AD = 27 - x\ (\text{cm}). \tag{1}$$

Từ các giả thiết của bài ra, ta có:
- Chiều rộng của mỗi hình chữ nhật con là: $$15 : 3 = 5\ (\text{cm})$$;
- Chiều dài của mỗi hình chữ nhật con là: $$27 : 3 = 9\ (\text{cm})$$.

Do đó, diện tích của mỗi hình chữ nhật con là:

$$9 \cdot 5 = 45\ (\text{cm}^2).$$

Suy ra, diện tích của tam giác vuông (tại $$D$$) $$CAD$$ là:

$$(45 \cdot 5) : 2 + 45 = 157,5\ (\text{cm}^2). \tag{2}$$

Từ $$(1)$$ và $$(2)$$, ta được:

$$\frac{15 \cdot (27 - x)}{2} = 157,5.$$

Vì vậy

$$x = 27 - \frac{157,5 \cdot 2}{15} = 6.$$

Vậy, độ dài đoạn thẳng $$AB$$ bằng $$6\text{ cm}$$.

**Bình luận và Nhận xét:** Hầu hết các lời giải Tạp chí đã nhận được từ bạn đọc là lời giải đúng; tuy không ít lời giải khá rườm rà, dài dòng.

*Hoàng Phúc*

## P752 *(Mức B)*

Cho $$x, y, z$$ là các số thực thỏa mãn:

$$x^2y + y^2z + z^2x = 1 \quad \text{và} \quad xy^2 + yz^2 + zx^2 = 2.$$

Tính giá trị của biểu thức

$$P = (x^2 + xy + y^2)(y^2 + yz + z^2)(z^2 + zx + x^2).$$

**Lời giải** *(của bạn Phan Minh Huy, lớp 9/3, trường THCS Lý Tự Trọng, Tp. Tam Kỳ, tỉnh Quảng Nam, và bạn Nguyễn Chánh Thiện, lớp 9/12, trường THCS Lê Quý Đôn, Quận 3, Tp. Hồ Chí Minh).*

Với $$a, b, c$$ là ba số thực tùy ý, ta có:

$$(a - b)(b - c)(c - a) = (ab^2 + bc^2 + ca^2) - (a^2b + b^2c + c^2a), \tag{1}$$

$$a^3 + b^3 + c^3 = (a + b + c)^3 - 3(a + b)(b + c)(c + a). \tag{2}$$

Áp dụng $$(1)$$ cho $$a = x, b = y, c = z$$, với lưu ý tới giả thiết của bài ra, ta được:

$$(x - y)(y - z)(z - x) = 2 - 1 = 1.$$

Do đó

$$\begin{aligned}
P &= (x^2 + xy + y^2)(y^2 + yz + z^2)(z^2 + zx + x^2) \\
&= (x - y)(y - z)(z - x)(x^2 + xy + y^2)(y^2 + yz + z^2)(z^2 + zx + x^2) \\
&= (x^3 - y^3)(y^3 - z^3)(z^3 - x^3).
\end{aligned}$$

Từ đó, áp dụng $$(1)$$ cho $$a = x^3, b = y^3, c = z^3$$, ta được:

$$P = (x^3y^6 + y^3z^6 + z^3x^6) - (x^6y^3 + y^6z^3 + z^6x^3). \tag{3}$$

Lần lượt, áp dụng $$(2)$$ cho $$a = xy^2, b = yz^2, c = zx^2$$, và cho $$a = x^2y, b = y^2z, c = z^2x$$, ta được:

$$x^3y^6 + y^3z^6 + z^3x^6 = (xy^2 + yz^2 + zx^2)^3 - 3xyz(xy + z^2)(yz + x^2)(zx + y^2), \tag{4}$$

$$x^6y^3 + y^6z^3 + z^6x^3 = (x^2y + y^2z + z^2x)^3 - 3xyz(x^2 + yz)(y^2 + zx)(z^2 + xy). \tag{5}$$

Từ $$(3)$$, $$(4)$$ và $$(5)$$, với lưu ý tới giả thiết của bài ra, ta có:

$$P = 2^3 - 1^3 = 7.$$

**Bình luận và Nhận xét:** Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng. Tuy nhiên, ngoài lời giải của các bạn *Phan Minh Huy* và *Nguyễn Chánh Thiện*, tất cả các lời giải còn lại đều rất dài dòng, cồng kềnh, phức tạp.

*Hoàng Phúc*

## P753 *(Mức B)*

Cho đường tròn $$(O)$$ với đường kính $$AB = 2R$$. Gọi $$C$$ là trung điểm của $$OA$$. $$M$$ là một điểm nằm trên $$(O)$$. Đường thẳng $$MC$$ cắt $$(O)$$ tại điểm thứ hai $$D$$. Đường thẳng qua $$D$$ và vuông góc với $$AB$$ cắt $$(O)$$ tại điểm thứ hai $$E$$. Đường thẳng $$ME$$ cắt đường thẳng $$AB$$ tại điểm $$F$$. Tìm vị trí của điểm $$M$$ sao cho tổng $$EF + MC$$ có giá trị nhỏ nhất.

**Lời giải** *(của người chấm bài).*

- Trước hết, dễ thấy, nếu $$M$$ trùng $$A$$, hoặc trùng $$B$$, hoặc là giao điểm của đường tròn $$(O)$$ và đường trung trực $$d$$ của $$AO$$, thì tổng $$EF + MC$$ không tồn tại, do không thể xác định được điểm $$F$$. Vì vậy, các vị trí vừa nêu trên của $$M$$ không phải là các vị trí cần tìm theo yêu cầu đề bài.
- Xét điểm $$M$$ tùy ý nằm trên $$(O)$$, *không* trùng $$A$$, *không* trùng $$B$$, và đồng thời, *không* là giao điểm của $$d$$ và $$(O)$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p753-h1.svg" alt="Hình 1 bài P753">
  <figcaption>Hình 1.</figcaption>
</figure>

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p753-h2.svg" alt="Hình 2 bài P753">
  <figcaption>Hình 2.</figcaption>
</figure>

Do $$AB$$ là đường kính của $$(O)$$ và $$DE \perp AB$$, nên $$D$$ và $$E$$ đối xứng với nhau qua $$AB$$. Do đó, $$A$$ và $$B$$, tương ứng, là điểm chính giữa của cung $$EAD$$ và của cung $$EBD$$. $$\tag{1}$$

Lại do $$AB$$ là đường kính của $$(O)$$, nên

$$\angle AMB = 90^\circ \quad \text{hay} \quad MA \perp MB. \tag{2}$$

Từ $$(1)$$ và $$(2)$$ suy ra, $$MA$$ và $$MB$$, tương ứng, là phân giác trong và phân giác ngoài của góc $$FMC$$. Do đó

$$\frac{AC}{AF} = \frac{BC}{BF} = \frac{MC}{MF}; \tag{3}$$

suy ra,

$$\frac{BF}{AF} = \frac{BC}{AC}. \tag{4}$$

Vì $$O$$ là trung điểm $$AB$$, $$C$$ là trung điểm $$OA$$, và $$AB = 2R$$, nên

$$AC = \frac{R}{2} \quad \text{và} \quad BC = \frac{3R}{2}. \tag{5}$$

Từ $$(4)$$ và $$(5)$$, suy ra $$BF = 3AF$$. $$\tag{6}$$

Vì $$M, D$$ nằm khác phía với $$AB$$, và $$E$$ đối xứng với $$D$$ qua $$AB$$ (chứng minh trên), nên $$M$$ và $$E$$ nằm cùng phía đối với $$AB$$. Mà $$ME$$ và $$AB$$ là hai dây cung không song song của $$(O)$$, nên đường thẳng $$ME$$ cắt đường thẳng $$AB$$ tại điểm $$F$$, nằm ngoài đoạn thẳng $$AB$$. Từ đây và $$(6)$$, suy ra, $$F$$ nằm trên tia đối của tia $$AB$$, và

$$2R = AB = FB - FA = 2FA.$$

Vì vậy, $$FA = R$$ và $$FB = 3R$$. $$\tag{7}$$

Từ $$(3)$$, $$(5)$$, $$(7)$$, suy ra $$MC = \dfrac{1}{2} MF$$. $$\tag{8}$$

Có thể xảy ra hai trường hợp sau, đối với vị trí tương đối giữa $$M$$ và $$O$$:
- Trường hợp 1: $$M$$ nằm cùng phía với $$O$$, đối với $$d$$. (Xem Hình 1.)
- Trường hợp 2: $$M$$ nằm khác phía với $$O$$, đối với $$d$$. (Xem Hình 2.)

Vì $$F$$ nằm trên tia đối của tia $$AB$$ (chứng minh trên), nên $$F$$ nằm khác phía với $$O$$, đối với $$d$$. Từ định nghĩa của $$E$$, dễ thấy, $$E$$ và $$M$$ nằm khác phía nhau, đối với $$d$$.

Vì thế, ở trường hợp 1, $$F$$ và $$E$$ cùng nằm khác phía với $$M$$, đối với $$d$$; ở trường hợp 2, $$F$$ và $$M$$ cùng nằm khác phía với $$E$$, đối với $$d$$.

Suy ra, ở trường hợp 1, $$E$$ nằm giữa $$F$$ và $$M$$; ở trường hợp 2, $$M$$ nằm giữa $$F$$ và $$E$$.

Do đó:
- Với trường hợp 1, xét hai tam giác $$FAE$$ và $$FMB$$, ta có:
  $$\angle EFA = \angle BFM, \qquad \angle FAE = \angle FMB \quad (\text{vì cùng bù với } \angle EAB).$$
  Vì thế, $$\triangle FAE \sim \triangle FMB$$.
- Với trường hợp 2, xét hai tam giác $$FAM$$ và $$FEB$$, ta có:
  $$\angle MFA = \angle BFE, \qquad \angle FAM = \angle FEB \quad (\text{vì cùng bù với } \angle MAB).$$
  Vì thế, $$\triangle FAM \sim \triangle FEB$$.

Do vậy, trong cả hai trường hợp, ta đều có

$$\frac{FA}{FE} = \frac{FM}{FB}. \tag{9}$$

Từ $$(8)$$, $$(9)$$, $$(7)$$, suy ra

$$EF \cdot MC = FE \cdot \left(\frac{1}{2} FM\right) = \frac{1}{2}(FA \cdot FB) = \frac{3R^2}{2}.$$

Do đó, theo bất đẳng thức trung bình cộng – trung bình nhân, ta có:

$$EF + MC \ge 2\sqrt{EF \cdot MC} = \sqrt{6}R;$$

đẳng thức xảy ra khi và chỉ khi $$MC = \dfrac{\sqrt{6}R}{2}$$.

Dễ thấy, khi $$MC = \dfrac{\sqrt{6}R}{2}$$ thì $$M$$ không trùng $$A$$, không trùng $$B$$, và đồng thời, không là giao điểm của $$d$$ và $$(O)$$.

Vì vậy, tổng $$EF + MC$$ có giá trị nhỏ nhất khi và chỉ khi $$M$$ là giao điểm của $$(O)$$ và đường tròn tâm $$C$$, bán kính $$\dfrac{\sqrt{6}R}{2}$$.

Ta có điều cần tìm theo yêu cầu đề bài.

**Bình luận và Nhận xét:**
1. Rất tiếc, tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải chưa đúng, do người giải bài hoặc chưa xét hết các cấu hình có thể, hoặc tuy xét hết nhưng xét sai một trong các cấu hình đó.
2. Bài toán dưới đây là một bài toán, mà người chấm bài khai thác được từ bài đã ra. Mời các bạn đọc có quan tâm cùng xem xét.

> **Bài toán đề xuất.** *Cho đường tròn $$(O)$$ đường kính $$AB$$. Gọi $$C$$ là trung điểm của $$OA$$. $$M$$ là một điểm di động trên $$(O)$$, sao cho $$M$$ không trùng với $$A, B$$, và giao điểm của $$(O)$$ với đường thẳng vuông góc với $$AB$$ tại $$C$$. Đường thẳng $$MC$$ cắt $$(O)$$ tại điểm thứ hai $$D$$. Gọi $$E$$ là điểm đối xứng với $$D$$ qua $$AB$$. Các đường thẳng $$AE, BM$$ cắt nhau tại $$F$$; các đường thẳng $$AM, BE$$ cắt nhau tại $$G$$. Chứng minh rằng, đường thẳng $$FG$$ đi qua một điểm cố định.*

*Hạ Vũ Anh*

## P754 *(Mức B)*

Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng

$$\frac{b + c}{\sqrt{a^2 + bc} + \sqrt{a(b + c)}} + \frac{c + a}{\sqrt{b^2 + ca} + \sqrt{b(c + a)}} + \frac{a + b}{\sqrt{c^2 + ab} + \sqrt{c(a + b)}} \ge \frac{3}{\sqrt{2}}.$$

**Lời giải** *(dựa theo đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Ký hiệu $$P$$ là biểu thức ở vế trái của bất đẳng thức cần chứng minh theo yêu cầu đề bài.

Theo bất đẳng thức Cauchy–Schwarz, ta có:

$$\sqrt{a^2 + bc} + \sqrt{a(b + c)} \le \sqrt{(1 + 1)(a^2 + bc + a(b + c))} = \sqrt{2(a + b)(a + c)}.$$

Bằng cách hoàn toàn tương tự, ta thu được các bất đẳng thức sau:

$$\sqrt{b^2 + ca} + \sqrt{b(c + a)} \le \sqrt{2(b + c)(b + a)},$$

$$\sqrt{c^2 + ab} + \sqrt{c(a + b)} \le \sqrt{2(c + a)(c + b)}.$$

Từ đó, do $$a, b, c > 0$$, suy ra

$$\begin{aligned}
P &\ge \frac{b + c}{\sqrt{2(a + b)(a + c)}} + \frac{c + a}{\sqrt{2(b + c)(b + a)}} + \frac{a + b}{\sqrt{2(c + a)(c + b)}} \\
&\ge \frac{3}{\sqrt{2}} \cdot \sqrt[3]{\frac{b + c}{\sqrt{(a + b)(a + c)}} \cdot \frac{c + a}{\sqrt{(b + c)(b + a)}} \cdot \frac{a + b}{\sqrt{(c + a)(c + b)}}} = \frac{3}{\sqrt{2}}.
\end{aligned}$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét:**
1. Từ lời giải trên, dễ thấy, dấu “$$=$$” ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c$$.
2. Tất cả các lời giải Tạp chí đã nhận được, từ bạn đọc, đều là lời giải đúng.

*Võ Quốc Bá Cẩn*

## P755 *(Mức B)*

Trong một hình chữ nhật có kích thước $$10 \times 5$$, lấy 1351 điểm đôi một phân biệt tùy ý. Chứng minh rằng, tồn tại một hình tròn bán kính bằng $$\dfrac{1}{4}$$ chứa ít nhất 4 điểm trong số các điểm đã lấy.

**Lời giải** *(dựa theo đa số lời giải Tạp chí nhận được từ bạn đọc).*

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p755.svg" alt="Hình vẽ chia hình chữ nhật bài P755">
</figure>

Gọi $$A, B, C, D$$ là bốn đỉnh của hình chữ nhật cho trong đề bài (xem Hình vẽ).

Kẻ 14 đoạn thẳng song song, cách đều nhau, và cùng song song với $$AD, BC$$; mỗi đoạn thẳng đều có một đầu mút nằm trên cạnh $$AB$$, và đầu mút còn lại nằm trên cạnh $$CD$$.

Tiếp theo, kẻ 29 đoạn thẳng song song, cách đều nhau, và cùng song song với $$AB, DC$$; mỗi đoạn thẳng đều có một đầu mút nằm trên cạnh $$BC$$, và đầu mút còn lại nằm trên cạnh $$AD$$.

Các đoạn thẳng kẻ được đã biến hình chữ nhật $$ABCD$$ thành một bảng ô vuông, gồm 15 hàng và 30 cột, mà mỗi hàng, mỗi cột, đều có độ rộng bằng $$\dfrac{1}{3}$$ (vì $$AB = 5, BC = 10$$ theo giả thiết, và $$5 : 15 = 10 : 30 = \dfrac{1}{3}$$).

Do đó, 1351 điểm đã lấy thuộc $$15 \cdot 30 = 450$$ hình vuông cạnh $$\dfrac{1}{3}$$.

Theo nguyên lý Dirichlet, trong số các điểm đó, tồn tại ít nhất

$$\left\lfloor \frac{1351}{450} \right\rfloor + 1 = 4$$

điểm cùng thuộc một hình vuông, gọi là $$H$$, trong số các hình vuông ấy. $$\tag{*}$$

Gọi $$r$$ là bán kính đường tròn ngoại tiếp hình vuông $$H$$, ta có:

$$r = \frac{1}{2} \cdot \sqrt{\left(\frac{1}{3}\right)^2 + \left(\frac{1}{3}\right)^2} = \frac{\sqrt{2}}{6} < \frac{1}{4}.$$

Vì thế, hình tròn có tâm là tâm của $$H$$ và có bán kính bằng $$\dfrac{1}{4}$$ sẽ phủ kín $$H$$. Mà $$H$$ chứa ít nhất bốn điểm trong số các điểm đã lấy (theo $$(*)$$), nên hình tròn này chứa ít nhất bốn điểm trong số các điểm đã lấy. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét:**
1. Trong số tất cả lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có hai lời giải sai, do người giải bài đã *ngộ nhận* rằng, có thể phân chia hình chữ nhật đã cho thành 400 hình vuông cạnh $$\dfrac{\sqrt{2}}{4}$$, hoặc thành 450 hình vuông cạnh $$\dfrac{1}{9}$$.
2. Trong số các bạn đọc đã gửi lời giải tới Tạp chí, có một vài bạn sử dụng thuật ngữ chưa đúng, trong các lập luận của mình; chẳng hạn, “điểm được phủ trong hình” *(diễn đạt đúng phải là: “điểm được phủ bởi hình”)*, ...

*Nguyễn Khắc Minh*

## P756 *(Mức B)*

Ta gọi số nguyên dương $$n$$ là “số đẹp”, nếu trong 22 số: $$5, n + 5, 2n + 5, \dots, 21n + 5$$, tồn tại một số có cùng số dư với tích tất cả các số đó, trong phép chia cho 23. Hãy tìm tất cả các số đẹp.

**Lời giải** *(dựa theo ý giải của các bạn: Đỗ Viết Hoàng Long, lớp 11A, trường THPT chuyên Quang Trung, tỉnh Bình Phước; và Đỗ Duy Quang, lớp 12T1, trường THPT chuyên Nguyễn Quang Diệu, tỉnh Đồng Tháp).*

Với mỗi số nguyên dương $$n$$, ký hiệu $$T_n$$ là tích tất cả các số $$5, n + 5, 2n + 5, \dots, 21n + 5$$.

Khi đó, theo đề bài, $$n$$ là số đẹp, nếu trong 22 số $$kn + 5, k = 0, 1, 2, \dots, 21$$, có ít nhất một số có cùng số dư với $$T_n$$, trong phép chia cho 23.

Xét các trường hợp sau:

- **Trường hợp 1:** $$n \equiv 0 \pmod{23}$$.
  Khi đó,
  $$kn + 5 \equiv 5 \pmod{23}, \quad \forall k = \overline{0, 21}. \tag{1}$$
  Vì vậy, $$T_n \equiv 5^{22} \pmod{23}$$. $$\tag{2}$$
  Do 23 là số nguyên tố, và $$(5, 23) = 1$$, nên
  $$5^{22} \equiv 1 \pmod{23} \tag{3}$$
  (theo Định lý Fermat nhỏ). Từ $$(2)$$ và $$(3)$$, suy ra $$T_n \equiv 1 \pmod{23}$$. $$\tag{4}$$
  Vì $$5 \not\equiv 1 \pmod{23}$$, nên $$(1)$$ và $$(4)$$ cho thấy số $$n$$ trong trường hợp này *không* là số đẹp.

- **Trường hợp 2:** $$n \not\equiv 0 \pmod{23}$$.
  Khi đó, do 23 là số nguyên tố, nên $$(n, 23) = 1$$.
  Vì vậy, với $$i, j \in \{0; 1; 2; \dots; 21\}$$ và $$i \ne j$$, ta có:
  $$in + 5 \equiv jn + 5 \pmod{23} \iff (i - j)n \equiv 0 \pmod{23} \iff i \equiv j \pmod{23} \iff i = j.$$
  Do đó, tập hợp $$S$$ các số dư, nhận được khi chia lần lượt 22 số $$5, n + 5, 2n + 5, \dots, 21n + 5$$ cho 23, sẽ là tập hợp gồm 22 số tự nhiên đôi một khác nhau, trong phạm vi từ 0 đến 22. $$\tag{5}$$
  - Nếu $$n$$ là số sao cho $$0 \in S$$ thì hiển nhiên $$n$$ là số đẹp, vì khi đó, $$T_n \equiv 0 \pmod{23}$$.
  - Xét $$n$$ là số sao cho $$0 \notin S$$. Khi đó, theo $$(5)$$, $$S$$ là tập hợp gồm 22 số nguyên dương đầu tiên. Vì thế, với lưu ý 23 là số nguyên tố, theo định lý Wilson, ta có:
    $$T_n \equiv 22! \equiv -1 \equiv 22 \pmod{23}. \tag{6}$$
    Vì $$22 \in S$$ nên $$(6)$$ cho thấy $$n$$ là một số đẹp.

Vậy, tóm lại, tất cả các số đẹp là tất cả các số nguyên dương không chia hết cho 23.

**Bình luận và Nhận xét:**
1. Định lý Wilson được nhắc tới trong Lời giải trên là kết quả sau:
   **Định lý Wilson.** *Nếu $$p$$ là số nguyên tố thì $$(p - 1)! \equiv -1 \pmod{p}$$.*
2. Nếu chưa biết định lý Wilson, bạn đọc có thể chứng minh $$(6)$$ bằng cách tính cụ thể $$22!$$.
3. Tất cả lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

*Lưu Thị Thanh Hà*

## P757 *(Mức A)*

Với mỗi số nguyên dương $$n$$, ký hiệu $$a_n$$ là nghiệm thực lớn nhất của phương trình

$$x^{2023} - nx^{2022} - nx^{2021} - \dots - nx + 1 = 0.$$

Xác định tất cả các số thực $$C$$, để

$$a_1 + a_2 + \dots + a_n > C \cdot n^2$$

với mọi số nguyên dương $$n$$.

**Lời giải** *(dựa theo Đáp án của BBT Tạp chí).*

Xét số nguyên dương $$n$$ tùy ý. Với mỗi số nguyên dương $$k > 1$$, đặt

$$P_k(x) = x^k - nx^{k-1} - nx^{k-2} - \dots - nx + 1.$$

Khi đó, phương trình đã nêu trong đề bài được viết thành

$$P_{2023}(x) = 0. \tag{1}$$

Với $$x \ge n + 1$$, ta có:

$$P_k(x) = x^{k-1}(x - n) - nx^{k-2} - \dots - nx + 1 \ge x^{k-1} - nx^{k-2} - \dots - nx + 1 = P_{k-1}(x),$$

với mọi số nguyên dương $$k > 2$$.

Do đó, với $$x \ge n + 1$$, ta có:

$$P_{2023}(x) \ge P_{2022}(x) \ge P_{2021}(x) \ge \dots \ge P_2(x) = x^2 - nx + 1 = x(x - n) + 1 \ge x + 1 > 0.$$

Lại có:

$$P_{2023}(n) = n^{2023} - n^{2023} - n^{2022} - \dots - n^2 + 1 < 0.$$

Vì thế, phương trình $$(1)$$ có nghiệm trong khoảng $$(n, n + 1)$$ và vô nghiệm trong $$[n + 1, +\infty)$$.

Do đó, vì là nghiệm thực lớn nhất của phương trình $$(1)$$, nên $$a_n \in (n, n + 1)$$.

Từ đây, do tính tùy ý của $$n$$, ta có

$$a_n \in (n, n + 1), \quad \forall n \in \mathbb{N}^*. \tag{2}$$

Với mỗi $$n \in \mathbb{N}^*$$, đặt

$$s_n = \frac{a_1 + a_2 + \dots + a_n}{n^2}.$$

Theo bài ra, ta cần tìm tất cả các số thực $$C$$, sao cho

$$s_n > C, \quad \forall n \in \mathbb{N}^*. \tag{3}$$

Từ $$(2)$$, suy ra

$$\frac{1}{n^2} \cdot \sum_{i=1}^n i < s_n < \frac{1}{n^2} \cdot \sum_{i=1}^n (i + 1), \quad \forall n \in \mathbb{N}^*. \tag{4}$$

Ta có:

$$(4) \iff \frac{n(n + 1)}{2n^2} < s_n < \frac{1}{n^2}\left(\frac{(n + 1)(n + 2)}{2} - 1\right), \ \forall n \in \mathbb{N}^* \iff \frac{1}{2} + \frac{1}{2n} < s_n < \frac{1}{2} + \frac{3}{2n}, \ \forall n \in \mathbb{N}^*. \tag{5}$$

Dễ thấy, $$\left(\dfrac{1}{2} + \dfrac{1}{2n}\right)_{n \ge 1}$$, $$\left(\dfrac{1}{2} + \dfrac{3}{2n}\right)_{n \ge 1}$$ là các dãy hội tụ, và

$$\lim_{n \to +\infty}\left(\frac{1}{2} + \frac{1}{2n}\right) = \lim_{n \to +\infty}\left(\frac{1}{2} + \frac{3}{2n}\right) = \frac{1}{2}.$$

Vì vậy, từ $$(5)$$, theo định lý kẹp, suy ra $$(s_n)_{n \ge 1}$$ là dãy hội tụ, và

$$\lim_{n \to +\infty} s_n = \frac{1}{2}. \tag{6}$$

- Giả sử $$C$$ là một số thực thỏa mãn $$(3)$$. Khi đó, do $$(6)$$ nên $$C \le \dfrac{1}{2}$$.
- Ngược lại, giả sử $$C$$ là một số thực không vượt quá $$\dfrac{1}{2}$$. Khi đó, theo $$(5)$$, ta có:
  $$s_n > \frac{1}{2} + \frac{1}{2n} > \frac{1}{2} \ge C, \quad \forall n \in \mathbb{N}^*.$$
  Do đó, $$C$$ là số thực thỏa mãn $$(3)$$.
- Vậy, tất cả các số thực $$C$$ thỏa mãn yêu cầu đề bài là: $$C \le \dfrac{1}{2}$$.

**Bình luận và Nhận xét:** Cho tới thời điểm bản thảo vào Nhà in, Tạp chí mới chỉ nhận được đúng một lời giải từ bạn đọc. Rất tiếc, lời giải này là một lời giải không đạt yêu cầu, do có một số khẳng định mang tính cốt yếu được nêu ra một cách cảm tính, không có bất cứ lý giải hay chứng minh nào.

*Nguyễn Khắc Minh*

## P758 *(Mức A)*

Tìm số thực $$k$$ lớn nhất, sao cho

$$a + b + c - 3 \ge k(a - b)(b - c)(c - a)$$

với mọi số thực không âm $$a, b, c$$, thỏa mãn $$ab + bc + ca = 3$$.

**Lời giải** *(của người chấm bài).*

Trong phần trình bày dưới đây, $$\mathbb{R}^+$$ ký hiệu tập các số thực không âm.

Giả sử $$k$$ là số thực thỏa mãn yêu cầu đề bài; nghĩa là, với mọi $$a, b, c \in \mathbb{R}^+$$ thỏa mãn

$$ab + bc + ca = 3, \tag{1}$$

đều có

$$a + b + c - 3 \ge k(a - b)(b - c)(c - a). \tag{2}$$

Bằng kiểm tra trực tiếp, ta thấy, các giá trị $$a = 1, b = 3, c = 0$$ là các số thực không âm, thỏa mãn $$(1)$$. Vì vậy, theo $$(2)$$, ta có:

$$1 + 3 + 0 - 3 \ge k(1 - 3)(3 - 0)(0 - 1);$$

suy ra, $$k \le \dfrac{1}{6}$$. $$\tag{3}$$

Tiếp theo, ta sẽ chứng minh $$k = \dfrac{1}{6}$$ thỏa mãn yêu cầu đề bài; nghĩa là, ta sẽ chứng minh

$$a + b + c - 3 \ge \frac{1}{6}(a - b)(b - c)(c - a), \tag{4}$$

với mọi $$a, b, c \in \mathbb{R}^+$$ thỏa mãn $$(1)$$.

Thật vậy, do $$a, b, c \in \mathbb{R}^+$$ thỏa mãn $$(1)$$, nên $$a + b + c > 0$$. Vì thế, với lưu ý tới $$(1)$$, ta có:

$$\begin{aligned}
(4) &\iff (a + b + c)^2 - 9 \ge \frac{(b - a)(b - c)(a - c)(a + b + c + 3)}{6} \\
&\iff (a + b + c)^2 - 3(ab + bc + ca) \ge (b - a)(b - c)(a - c) \cdot \frac{a + b + c + \sqrt{3(ab + bc + ca)}}{2(ab + bc + ca)} \\
&\iff (b - a)^2 + (b - c)^2 + (a - c)^2 \ge (b - a)(b - c)(a - c) \cdot \frac{a + b + c + \sqrt{3(ab + bc + ca)}}{ab + bc + ca}. \tag{5}
\end{aligned}$$

Do tính đối xứng vòng quanh, nên không mất tính tổng quát, giả sử $$c = \min\{a, b, c\}$$.

- Nếu $$a \ge b$$, hoặc $$a = c$$, thì $$(5)$$ hiển nhiên là một bất đẳng thức đúng.
- Xét $$b > a > c \ge 0$$.

Đặt $$x = b - c$$ và $$y = a - c$$; ta có $$x > y > 0$$, và do đó

$$\begin{aligned}
\frac{a + b + c}{ab + bc + ca} &= \frac{(a + b)^2 + ac + bc}{(a + b)(ab + bc + ca)} \\
&= \frac{a^2 + ab + b^2}{(a + b)(ab + bc + ca)} + \frac{1}{a + b} \\
&\le \frac{a^2 + ab + b^2}{(a + b)ab} + \frac{1}{a + b} = \frac{1}{a} + \frac{1}{b} \\
&\le \frac{1}{a - c} + \frac{1}{b - c} = \frac{1}{x} + \frac{1}{y}, \tag{6}
\end{aligned}$$

$$\frac{\sqrt{3(ab + bc + ca)}}{ab + bc + ca} = \sqrt{\frac{3}{ab + bc + ca}} \le \sqrt{\frac{3}{ab}} \le \sqrt{\frac{3}{(a - c)(b - c)}} = \sqrt{\frac{3}{xy}}. \tag{7}$$

Ký hiệu $$P, Q$$, tương ứng, là biểu thức ở vế phải và biểu thức ở vế trái của $$(5)$$.

Do $$(6)$$ và $$(7)$$, với lưu ý $$b - a = x - y$$, ta có:

$$\begin{aligned}
P &\le xy(x - y)\left(\frac{1}{x} + \frac{1}{y} + \sqrt{\frac{3}{xy}}\right) \\
&= (x - y)\left(x + y + \sqrt{3xy}\right) \\
&= x^2 - y^2 + \frac{(2\sqrt{xy})(\sqrt{3}(x - y))}{2} \\
&\le x^2 - y^2 + \frac{4xy + 3(x - y)^2}{4} \\
&= \frac{7x^2 - 2xy - y^2}{4} \\
&= x^2 + y^2 + (x - y)^2 - \frac{(x - 3y)^2}{4} \\
&\le x^2 + y^2 + (x - y)^2 = Q.
\end{aligned}$$

Bất đẳng thức $$(5)$$ được chứng minh, và vì thế, $$(4)$$ được chứng minh. Từ đây và $$(3)$$ suy ra, số thực $$k$$ lớn nhất thỏa mãn yêu cầu đề bài là $$k = \dfrac{1}{6}$$.

**Bình luận và Nhận xét:**
1. Chứng minh bất đẳng thức $$(4)$$ với ràng buộc $$(1)$$ (theo ký hiệu ở Lời giải trên) là một bài toán khó. Vì thế, bài đã ra là một bài toán rất khó.
2. Tất cả các lời giải người chấm bài đã nhận được từ Ban biên tập Tạp chí đều là lời giải đúng; tuy nhiên, phần chứng minh bất đẳng thức $$(4)$$ có quá nhiều các tính toán cồng kềnh, với độ phức tạp rất cao. Có cảm giác, người giải bài đã phải thực hiện các tính toán đó với sự trợ giúp của các phần mềm tính toán.

*Võ Quốc Bá Cẩn*

## P759 *(Mức A)*

Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, có các đường cao $$BE, CF$$ cắt nhau tại $$H$$. Gọi $$M, N$$ tương ứng là trung điểm của $$AH, EF$$. Gọi $$P$$ là điểm đối xứng với $$N$$ qua $$BC$$. Chứng minh rằng

$$\angle BMP = \angle NMC.$$

**Lời giải** *(của người chấm bài).*

Theo phát biểu của đề bài, ta hiểu $$E$$ và $$F$$ là hai điểm không trùng nhau. Vì thế, ta hiểu, tam giác $$ABC$$ cho trong đề bài *không* vuông tại $$A$$. Phần trình bày dưới đây là lời giải cho bài ra với giả thiết đó.

Xét hai trường hợp sau:

- **Trường hợp 1:** *Tam giác $$ABC$$ cân tại $$A$$.*
  Trong trường hợp này, $$AH$$ là đường trung trực của $$BC$$, và tất cả các điểm $$M, N, P$$ đều thuộc $$AH$$ (xem Hình 1). Vì thế, kết luận của bài ra hiển nhiên đúng.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p759-h1.svg" alt="Hình 1 bài P759">
  <figcaption>Hình 1.</figcaption>
</figure>

- **Trường hợp 2:** *Tam giác $$ABC$$ không cân tại $$A$$.*
  Giả sử $$AB < AC$$; trường hợp $$AB > AC$$ được xét tương tự. Xảy ra hai trường hợp nhỏ sau:
  - **Trường hợp 2.1:** $$AH \parallel EF$$. (Xem Hình 2.)

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p759-h2.svg" alt="Hình 2 bài P759">
  <figcaption>Hình 2.</figcaption>
</figure>

    Trong trường hợp này, các điểm $$M$$ và $$N$$ cùng thuộc $$BC$$; do đó, $$P \equiv N$$. Vì thế

    $$\angle BMP = \angle NMC = 0^\circ.$$

    Kết luận của đề bài được chứng minh.

  - **Trường hợp 2.2:** $$AH$$ không song song $$EF$$. (Xem Hình 3.)

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-10-p759-h3.svg" alt="Hình 3 bài P759">
  <figcaption>Hình 3.</figcaption>
</figure>

    Gọi $$I$$ là trung điểm của $$BC$$; gọi $$S, Q$$ lần lượt là giao điểm của các đường thẳng $$BC, AH$$ với đường thẳng $$EF$$.

    Theo tính chất của tứ giác toàn phần, ta có $$M, N, I$$ thẳng hàng, và

    $$(SQ, EF) = -1.$$

    Từ đó, do $$N$$ là trung điểm của $$EF$$, nên

    $$\overline{SQ} \cdot \overline{SN} = \overline{SE} \cdot \overline{SF}. \tag{1}$$

    Từ định nghĩa các điểm $$E, F$$ suy ra, bốn điểm $$B, C, E, F$$ cùng thuộc đường tròn đường kính $$BC$$. Do đó

    $$\overline{SB} \cdot \overline{SC} = \overline{SE} \cdot \overline{SF}. \tag{2}$$

    Từ $$(1)$$ và $$(2)$$ suy ra, bốn điểm $$B, C, N, Q$$ cùng thuộc một đường tròn. $$\tag{3}$$

    Từ định nghĩa điểm $$H$$, ta có $$HE \perp EA$$ và $$HF \perp FA$$. Do đó, bốn điểm $$A, H, E, F$$ cùng thuộc đường tròn tâm $$M$$, đường kính $$AH$$. Vì thế, theo định lý Brokard, $$M$$ là trực tâm tam giác $$BCQ$$; và do đó, $$Q$$ là trực tâm tam giác $$BCM$$. Từ đây và $$(3)$$, do tính đối xứng, ta được:

    $$(MC; MB) \equiv (QB; QC) \equiv (NB; NC) \equiv (PC; PB) \pmod{\pi}.$$

    Do đó, bốn điểm $$B, C, M, P$$ cùng thuộc một đường tròn. $$\tag{4}$$

    Dễ thấy, $$\triangle BHA \sim \triangle BFE$$; mà $$M, N$$ tương ứng là trung điểm của $$HA, FE$$, nên $$\triangle BMA \sim \triangle BNE$$. Suy ra

    $$\frac{BN}{BM} = \frac{BE}{BA}. \tag{5}$$

    Một cách tương tự, ta cũng chứng minh được

    $$\frac{CN}{CM} = \frac{CF}{CA}. \tag{6}$$

    Lại có $$\triangle ABE \sim \triangle ACF$$ (dễ thấy), nên

    $$\frac{BE}{BA} = \frac{CF}{CA}. \tag{7}$$

    Do $$N$$ và $$P$$ đối xứng với nhau qua $$BC$$, nên $$CP = CN$$ và $$BP = BN$$. $$\tag{8}$$

    Từ $$(5)$$, $$(6)$$, $$(7)$$, $$(8)$$, suy ra

    $$\frac{CP}{CM} = \frac{BP}{BM}. \tag{9}$$

    Từ $$(4)$$ và $$(9)$$ suy ra, $$BMCP$$ là một tứ giác điều hòa. Mà $$MI$$ là đường trung tuyến và $$MP$$ là đường đối trung của tam giác $$MBC$$, nên

    $$\angle BMP = \angle IMC = \angle NMC.$$

    Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét:**
1. Lời giải trên cho thấy, giả thiết tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ là một giả thiết không cần thiết.
2. Rất tiếc, tất cả các bạn đã gửi lời giải đến Tạp chí đều chỉ giải bài đã ra trong trường hợp tam giác $$ABC$$ không cân tại $$A$$, và đồng thời $$AH$$ không song song $$EF$$.

*Hạ Vũ Anh*

## P760 *(Mức A)*

Cho dãy số $$(x_n)$$ xác định bởi $$x_1 = 4$$ và

$$x_{n+1} = 45x_n + \sqrt{2024x_n^2 + 16}$$

với mọi số nguyên dương $$n$$.

Tìm tất cả các số nguyên $$a$$, sao cho

$$a^n\left(\frac{x_{2n}}{x_n} + 2\right)$$

là số chính phương, với mọi số nguyên dương $$n$$.

**Lời giải** *(dựa theo Đáp án của BBT Tạp chí).*

Từ hệ thức xác định dãy $$(x_n)$$ suy ra dãy đó là dãy tăng thực sự, $$x_2 = 360$$ và

$$x_n^2 - 90x_{n+1}x_n + x_{n+1}^2 - 16 = 0, \tag{1}$$

với mọi $$n \ge 1$$.

Trong $$(1)$$, thay $$n$$ bởi $$n + 1$$, ta được:

$$x_{n+2}^2 - 90x_{n+1}x_{n+2} + x_{n+1}^2 - 16 = 0, \tag{2}$$

với mọi $$n \ge 1$$.

Vì $$(x_n)$$ là dãy tăng thực sự (chứng minh trên), nên $$x_n \ne x_{n+2}$$, với mọi $$n \ge 1$$. Do đó, từ $$(1)$$ và $$(2)$$ suy ra, với mọi $$n \ge 1$$, $$x_n$$ và $$x_{n+2}$$ là hai nghiệm của phương trình (ẩn $$x$$) sau:

$$x^2 - 90x_{n+1}x + x_{n+1}^2 - 16 = 0.$$

Vì thế, theo định lý Vi-et, ta có:

$$x_{n+2} = 90x_{n+1} - x_n, \tag{3}$$

với mọi $$n \ge 1$$.

Từ $$x_1 = 4, x_2 = 360$$ và $$(3)$$, theo công thức xác định số hạng tổng quát của dãy số được cho bởi hệ thức truy hồi tuyến tính cấp 2, ta được:

$$x_n = \frac{(45 + 2\sqrt{506})^n - (45 - 2\sqrt{506})^n}{\sqrt{506}},$$

với mọi $$n \ge 1$$.

Suy ra, $$x_n > 0$$ và

$$\frac{x_{2n}}{x_n} = (45 + 2\sqrt{506})^n + (45 - 2\sqrt{506})^n,$$

với mọi $$n \ge 1$$.

Nhận thấy

$$23^n\left(\frac{x_{2n}}{x_n} + 2\right) = \left((23 + \sqrt{506})^n + (23 - \sqrt{506})^n\right)^2,$$

với mọi $$n \ge 1$$.

Với mỗi $$n \in \mathbb{N}^*$$ đặt

$$y_n = (23 + \sqrt{506})^n + (23 - \sqrt{506})^n.$$

Dễ thấy, ta có $$y_1 = 46, y_2 = 2070$$, và

$$y_{n+2} = 46y_{n+1} - 23y_n, \quad \forall n \ge 1.$$

Suy ra, $$y_n \in \mathbb{Z}$$ với mọi $$n \ge 1$$. Do đó, $$23^n\left(\dfrac{x_{2n}}{x_n} + 2\right)$$ là một số chính phương, với mọi $$n \ge 1$$. $$\tag{4}$$

Vì thế, với $$a$$ là số nguyên tùy ý thỏa mãn yêu cầu đề bài, do với mọi $$n \ge 1$$,

$$\frac{a^n}{23^n} = \frac{a^n\left(\dfrac{x_{2n}}{x_n} + 2\right)}{23^n\left(\dfrac{x_{2n}}{x_n} + 2\right)} \qquad (\text{vì } x_n > 0 \ \forall n \ge 1)$$

nên $$\dfrac{a^n}{23^n}$$ là bình phương của một số hữu tỷ, với mọi $$n \ge 1$$.

Suy ra, $$\dfrac{a}{23}$$ là bình phương của một số hữu tỷ. Do đó, $$a \in \mathbb{N}$$ và tồn tại $$q, p \in \mathbb{N}, p \ne 0$$ và $$(q, p) = 1$$, sao cho

$$\frac{a}{23} = \frac{q^2}{p^2}, \quad \text{hay} \quad ap^2 = 23q^2. \tag{5}$$

Suy ra, $$a = 0$$, hoặc $$a$$ là số nguyên dương lớn hơn 1, mà số mũ của số nguyên tố 23 trong phân tích chuẩn của $$a$$ là một số lẻ. Do đó, $$a = 0$$, hoặc $$a$$ là một số nguyên dương chia hết cho 23. Vì vậy, $$a$$ là số tự nhiên có dạng $$a = 23m$$, với $$m$$ là số tự nhiên. Từ đây và $$(5)$$, suy ra

$$mp^2 = q^2.$$

Từ đó, do $$(q, p) = 1$$, dễ dàng suy ra $$p = 1$$, và vì thế, $$m = q^2$$.

Như vậy, nếu số nguyên $$a$$ thỏa mãn yêu cầu đề bài thì $$a$$ có dạng $$a = 23q^2, \ q \in \mathbb{N}$$.

Ngược lại, với $$a = 23q^2, \ q \in \mathbb{N}$$, ta có:

$$a^n\left(\frac{x_{2n}}{x_n} + 2\right) = 23^n\left(\frac{x_{2n}}{x_n} + 2\right) \cdot q^{2n},$$

với mọi $$n \ge 1$$.

Mà $$q^{2n}$$ là số chính phương và $$23^n\left(\dfrac{x_{2n}}{x_n} + 2\right)$$ là số chính phương với mọi $$n \ge 1$$ (theo $$(4)$$), nên $$a^n\left(\dfrac{x_{2n}}{x_n} + 2\right)$$ là số chính phương với mọi $$n \ge 1$$.

Vậy, tất cả các số tự nhiên có dạng $$23q^2, \ q \in \mathbb{N}$$, là tất cả các số $$a$$ thỏa mãn yêu cầu đề bài.

**Bình luận và Nhận xét:** Rất tiếc, đến thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

*Lưu Thị Thanh Hà*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

### Khối THCS

- **Trường THCS Nguyễn Thái Bình**, Tp. Cà Mau, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P751, P754, P755).
- **Trường TH&THCS Archimedes Đông Anh**, Tp. Hà Nội: *Ngô Minh Chấn* (lớp 9A3; P754, P755).
- **Trường THCS Lê Quý Đôn**, Quận 3, Tp. Hồ Chí Minh: *Nguyễn Chánh Thiện* (lớp 9/12; P751, P752, P754).
- **Trường THCS Mỹ Hưng**, Tp. Nam Định, tỉnh Nam Định: *Trần Tiến Dũng* (lớp 9A1; P754).
- **Trường THCS Hồ Xuân Hương**, huyện Quỳnh Lưu, tỉnh Nghệ An: *Phạm Quang Thắng* (lớp 7C; P754, P755).
- **Trường THCS Lý Tự Trọng**, Tp. Tam Kỳ, tỉnh Quảng Nam: *Phan Minh Huy* (lớp 9/3; P752, P754).

### Khối THPT

- **Trường THPT chuyên Quang Trung**, tỉnh Bình Phước: *Đỗ Viết Hoàng Long* (lớp 11A; P756).
- **Trường THPT chuyên Nguyễn Quang Diệu**, tỉnh Đồng Tháp: *Phạm Tiến Đạt* (lớp 10T1; P754, P755), *Liêu Vĩ Hào* (lớp 10T1; P751, P754), *Huỳnh Phúc Vĩnh Nguyên* (lớp 10T1; P754), *Đỗ Duy Quang* (lớp 12T1; P751, P752, P754, P755, P756), *Trần Thị Phương Thảo* (lớp 10T1; P751, P755), *Võ Hải Yến* (lớp 11H; P751, P754).
- **Trường THPT chuyên Lương Văn Chánh**, tỉnh Phú Yên: *Nguyễn Tấn Nguyên Chương* (lớp 11 Toán 1; P754), *Huỳnh Trần Gia Huy* (lớp 10 Toán 1; P758), *Đặng Kỳ Nam* (lớp 10 Toán 1; P751, P754).
- **Trường THPT chuyên Lê Thánh Tông**, tỉnh Quảng Nam: *Nguyễn Hữu Hoàng Nhật* (lớp 11/1; P754).
- **Trường THPT chuyên Tiền Giang**, tỉnh Tiền Giang: *Nguyễn Nhật Minh* (lớp 10 Toán 1; P751).
