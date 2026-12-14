---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P411–P420)"
pages: "22-31"
lang: vi
permalink: /pi/tap4-so10/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## Bài P411

**Đề bài.** Có bốn đội bóng tham gia giải bóng đá Pi – Cup. Mỗi đội đá với tất cả các đội còn lại đúng một trận. Mỗi đội sẽ được $$3$$ điểm cho một trận thắng, $$1$$ điểm cho một trận hòa, và $$0$$ điểm cho một trận thua. Kết thúc giải đấu, số điểm của bốn đội lần lượt là $$1, 5, 6, x$$. Hỏi $$x$$ bằng bao nhiêu?

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Anh Thư, lớp 7A1, trường THCS Kế An, Huyện Kế Sách, Tỉnh Sóc Trăng)*.

Gọi $$A$$ là đội được $$1$$ điểm, $$B$$ là đội được $$5$$ điểm, $$C$$ là đội được $$6$$ điểm, và $$D$$ là đội được $$x$$ điểm.

Do mỗi đội đều thi đấu đúng ba trận, nên từ cách cho điểm các trận đấu, và số điểm của mỗi đội, dễ dàng suy ra:

- Đội $$A$$ hòa một trận và thua hai trận; $$(1)$$
- Đội $$B$$ thắng một trận và hòa hai trận; $$(2)$$
- Đội $$C$$ thắng hai trận và thua một trận. $$(3)$$

Vì đội $$C$$ không hòa với đội nào (theo $$(3)$$), nên $$C$$ hoặc thắng, hoặc thua, trong trận gặp đội $$B$$. Mà đội $$B$$ không thua đội nào (theo $$(2)$$), nên suy ra $$C$$ thua $$B$$. Từ đây và $$(2)$$, $$(3)$$, hiển nhiên ta có:

- Đội $$B$$ hòa với hai đội $$A, D$$; $$(4)$$
- Đội $$C$$ thắng đội $$D$$.

Từ $$(4)$$ và $$(1)$$ suy ra, đội $$A$$ thua đội $$D$$.

Như vậy, đội $$D$$ thắng một trận, hòa một trận, và thua một trận. Vì thế, số điểm của đội $$D$$ là:

$$3 + 1 + 0 = 4\text{ (điểm)};$$

nghĩa là, $$x = 4$$.

**Bình luận và Nhận xét.** Tòa soạn đã nhận được ba lời giải cho bài ra, đều là lời giải đúng từ bạn đọc. *(Hà Thanh)*

---

## Bài P412

**Đề bài.** Một nhóm học sinh tham gia làm một bài kiểm tra, với số điểm tối đa của bài kiểm tra ấy là $$100$$ điểm. Biết rằng:

- Số điểm của mỗi bạn không nhỏ hơn $$60$$;
- Có đúng năm bạn đạt $$100$$ điểm;
- Điểm trung bình của tất cả các bạn là $$76$$ điểm.

Hỏi, nhóm học sinh đó có ít nhất bao nhiêu bạn?

**Lời giải** *(theo ý tưởng giải của các lời giải Tòa soạn nhận được)*.

Gọi $$n$$ là số học sinh của nhóm; từ các giả thiết thứ hai và thứ ba của bài ra, ta có $$n > 5$$.

Gọi $$s$$ là tổng số điểm cả $$n$$ bạn đạt được. Từ giả thiết thứ ba, ta có: $$s = 76n$$. $$(1)$$

Mặt khác, từ các giả thiết thứ nhất và thứ hai, ta lại có:

$$s \ge 100 \cdot 5 + 60(n - 5) = 60n + 200. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta được:

$$76n \ge 60n + 200;$$

suy ra, $$n \ge 12{,}5$$. Mà $$n$$ là số nguyên dương, nên từ đó ta được $$n \ge 13$$.

Dễ thấy, nhóm có $$13$$ học sinh, mà trong đó có $$5$$ bạn đạt $$100$$ điểm và $$8$$ bạn còn lại, mỗi bạn đạt $$61$$ điểm, là một nhóm thỏa mãn đầy đủ các giả thiết của đề bài.

Vậy, nhóm học sinh nói trong đề bài có ít nhất $$13$$ bạn.

**Bình luận và Nhận xét.** Tòa soạn đã nhận được ba lời giải cho bài ra. Rất tiếc, trong ba lời giải, có hai lời giải chưa hoàn chỉnh do người giải bài chưa chỉ ra nhóm có $$13$$ học sinh, thỏa mãn các giả thiết của đề bài (nghĩa là, mới chỉ chứng minh được $$n \ge 13$$). *(Lưu Thị Thanh Hà)*

---

## Bài P413

**Đề bài.** Cho $$a, b$$ là các số nguyên dương, nguyên tố cùng nhau. Giả sử $$m$$ và $$n$$ là các số nguyên thỏa mãn $$ma + nb$$ chia hết cho $$a^2 + b^2$$. Chứng minh rằng, $$mb - na$$ cũng chia hết cho $$a^2 + b^2$$.

**Lời giải** *(dựa theo lời giải của các bạn Đặng Hoàng Duy, lớp 11T1, THPT chuyên Võ Nguyên Giáp, Quảng Bình, và Đỗ Trần Minh Anh, lớp 11 A1 Toán, trường THPT chuyên Khoa học Tự nhiên, Đại học KHTN – ĐHQG Hà Nội)*.

Vì $$(ma + nb) \mathrel{\vdots} (a^2 + b^2)$$ (theo giả thiết), nên suy ra

$$(ma^2 + nab) \mathrel{\vdots} (a^2 + b^2);$$

hay

$$\left(m(a^2 + b^2) - b(mb - na)\right) \mathrel{\vdots} (a^2 + b^2).$$

Do đó

$$b(mb - na) \mathrel{\vdots} (a^2 + b^2). \qquad (1)$$

Vì $$(a, b) = 1$$ (theo giả thiết), nên suy ra

$$(b, a^2 + b^2) = 1. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta được điều phải chứng minh theo yêu cầu đề bài:

$$(mb - na) \mathrel{\vdots} (a^2 + b^2).$$

**Bình luận và Nhận xét.**

1. Trong lời giải trên, việc chứng minh $$(2)$$ đã được dành lại cho bạn đọc, như một bài tập nhỏ, đơn giản, giúp bạn đọc ôn lại các kiến thức cơ bản về ước số chung và ước số chung lớn nhất của hai số nguyên.
2. Tòa soạn đã nhận được ba lời giải cho bài đã ra. Rất tiếc trong số đó có một lời giải là sai một lời giải sai, do người giải bài đã ngộ nhận rằng, “với $$a, b, n$$ là các số nguyên, nếu $$ab \mathrel{\vdots} n$$ và $$a \mathrel{\not\vdots} n$$, thì $$b \mathrel{\vdots} n$$”. Bạn đọc có thể thấy khẳng định vừa nêu là sai, chẳng hạn, với $$a = 3, b = 4$$ và $$n = 6$$. *(Lưu ý: Khẳng định nêu trên là đúng nếu $$n$$ là số nguyên tố.)* *(Lưu Thị Thanh Hà)*

---

## Bài P414

**Đề bài.** Cho $$a, b$$ là các số thực thay đổi, sao cho hai phương trình $$x^2 + ax + 4 = 0$$ và $$x^2 + 2bx + 3 = 0$$ có nghiệm chung. Tìm giá trị nhỏ nhất của $$\lvert a - b \rvert$$.

**Lời giải.**

**Cách 1** *(dựa theo cách giải của tác giả bài toán)*.

Dễ thấy, cả hai phương trình được xét trong đề bài đều không nhận $$x = 0$$ làm nghiệm. Vì thế, từ hai phương trình đó có nghiệm chung, suy ra, tồn tại số thực $$x_0 \neq 0$$ sao cho:

$$x_0^2 + ax_0 + 4 = 0 \qquad (1)$$

và

$$x_0^2 + 2bx_0 + 3 = 0. \qquad (2)$$

Do $$x_0 \neq 0$$ nên

$$(1) \iff a = -x_0 - \frac{4}{x_0}$$

và

$$(2) \iff b = -\frac{x_0}{2} - \frac{3}{2x_0}.$$

Do đó

$$\begin{aligned}
\lvert a - b \rvert &= \left\lvert -\frac{x_0}{2} - \frac{5}{2x_0} \right\rvert = \frac{1}{2}\left\lvert x_0 + \frac{5}{x_0} \right\rvert \\
&= \frac{1}{2}\left(\lvert x_0 \rvert + \left\lvert \frac{5}{x_0} \right\rvert\right) \quad (\text{do } x_0 \text{ và } \frac{5}{x_0} \text{ cùng dấu}) \\
&\ge \frac{1}{2} \cdot 2\sqrt{\lvert x_0 \rvert \cdot \left\lvert \frac{5}{x_0} \right\rvert} = \sqrt{5}.
\end{aligned}$$

Dấu đẳng thức (ở bất đẳng thức) xảy ra, chẳng hạn, khi $$x_0 = -\sqrt{5}$$; nghĩa là, ta sẽ có $$\lvert a - b \rvert = \sqrt{5}$$ khi hai phương trình được xét ở đề bài có nghiệm chung $$x = -\sqrt{5}$$. Rõ ràng, hai phương trình đó sẽ có nghiệm chung $$x = -\sqrt{5}$$ khi

$$a = \sqrt{5} + \frac{4}{\sqrt{5}} = \frac{9\sqrt{5}}{5}, \qquad b = \frac{\sqrt{5}}{2} + \frac{3}{2\sqrt{5}} = \frac{4\sqrt{5}}{5}.$$

Từ các lập luận trên đây ta được, giá trị nhỏ nhất của $$\lvert a - b \rvert$$ bằng $$\sqrt{5}$$.

**Cách 2** *(dựa theo cách giải của bạn Nguyễn Anh Thư, lớp 7A1, trường THCS Kế An, Huyện Kế Sách, Tỉnh Sóc Trăng)*.

Vì cả hai phương trình được xét trong đề bài có nghiệm chung, nên tồn tại số thực $$x_0$$ thỏa mãn:

$$\begin{cases}
x_0^2 + ax_0 + 4 = 0 \\
x_0^2 + 2bx_0 + 3 = 0.
\end{cases}$$

Do đó, ta có:

$$0 = 2(x_0^2 + ax_0 + 4) - (x_0^2 + 2bx_0 + 3) = x_0^2 + 2(a - b)x_0 + 5.$$

Điều này cho thấy, phương trình bậc hai

$$x^2 + 2(a - b)x + 5 = 0 \qquad (*)$$

có nghiệm thực. Vì thế, ta có:

$$\Delta' = (a - b)^2 - 5 \ge 0;$$

suy ra, $$\lvert a - b \rvert \ge \sqrt{5}$$.

Dễ dàng kiểm tra được rằng, với $$a = \frac{9\sqrt{5}}{5}$$ và $$b = \frac{4\sqrt{5}}{5}$$ thì $$\lvert a - b \rvert = \sqrt{5}$$, và đồng thời, hai phương trình tương ứng của đề bài có nghiệm chung $$x = -\sqrt{5}$$.

Vì vậy, giá trị nhỏ nhất của $$\lvert a - b \rvert$$ bằng $$\sqrt{5}$$.

**Bình luận và Nhận xét.**

1. Trong hai cách giải trên đây, Cách 1 thể hiện hướng xử lí chung cho các bài toán cùng kiểu; Cách 2 là một cách giải hay, tận dụng được một cách triệt để đặc thù của các dữ liệu đã cho trong đề bài.
2. Nghiệm của phương trình $$(*)$$ (trong lời giải Cách 2) là căn cứ để tìm ra các giá trị $$a, b$$ thỏa mãn yêu cầu đề bài, và đồng thời, đảm bảo $$\lvert a - b \rvert$$ nhận một giá trị nào đó theo mong muốn.
3. Ngoài lời giải của bạn *Nguyễn Anh Thư*, Tòa soạn còn nhận được một lời giải nữa cho bài đã ra, từ bạn đọc, và đó là một lời giải đúng. *(Lê Huy)*

---

## Bài P415

**Đề bài.** Trên đường tròn $$(O)$$, cố định một điểm $$A$$. Một đường thẳng $$(d)$$ thay đổi, vuông góc với $$OA$$, và luôn cắt đường tròn $$(O)$$ tại hai điểm phân biệt, gọi là $$B, C$$. Gọi $$D$$ là điểm trên $$(O)$$, sao cho $$AD = \frac{3}{4}AB$$. Gọi $$E$$ là giao điểm của hai đường thẳng $$AD$$ và $$BC$$. Chứng minh rằng, $$E$$ luôn thuộc một đường tròn cố định.

**Lời giải** *(dựa theo lời giải của tác giả bài toán)*.

![Hình vẽ bài P415](/public/pi/tap4-so10/figures/fig27-p415.svg)

Từ các giả thiết của bài toán dễ dàng suy ra, điểm $$D$$ hoặc nằm trên $$\widehat{AC}$$ không chứa $$B$$, hoặc nằm trên $$\widehat{AB}$$ không chứa $$C$$, của đường tròn $$(O)$$. Do tính đối xứng, ta chỉ cần chứng minh kết luận của bài toán cho trường hợp điểm $$D$$ nằm trên $$\widehat{AC}$$ không chứa $$B$$. Trong trường hợp này, điểm $$E$$ nằm trên tia đối của tia $$CB$$.

Do $$AO \perp BC$$ nên $$AO$$ là trung trực của dây cung $$BC$$; vì thế, $$A$$ là điểm chính giữa của $$\widehat{BC}$$. Suy ra

$$\angle ACD = \frac{1}{2}\text{sđ}\widehat{AD} = \frac{1}{2}\text{sđ}\widehat{AC} - \frac{1}{2}\text{sđ}\widehat{DC} = \frac{1}{2}\text{sđ}\widehat{AB} - \frac{1}{2}\text{sđ}\widehat{DC} = \angle AEB = \angle AEC.$$

Từ đó, vì $$\angle DAC = \angle CAE$$ nên $$\triangle ACD \sim \triangle AEC$$. Do đó

$$\frac{AB}{AE} = \frac{AC}{AE} = \frac{AD}{AC} = \frac{AD}{AB} = \frac{3}{4};$$

suy ra, $$AE = \frac{4}{3}AB = \frac{16}{9}AD$$. $$(1)$$

Trên tia $$AO$$, lấy điểm $$O'$$ sao cho $$AO' = \frac{16}{9}AO$$; vì $$A, O$$ cố định nên $$O'$$ là điểm cố định. Hơn nữa, ta có:

$$\frac{AO'}{AO} = \frac{16}{9} = \frac{AE}{AD} \quad (\text{theo } (1)).$$

Do đó, theo định lý Ta-lét đảo, $$O'E \parallel OD$$; vì thế, theo định lý Ta-lét thuận, ta có:

$$\frac{O'E}{OD} = \frac{AO'}{AO} = \frac{16}{9}.$$

Từ đó, kí hiệu $$R$$ là bán kính đường tròn $$(O)$$, ta được:

$$O'E = \frac{16}{9}OD = \frac{16}{9}R. \qquad (2)$$

Vì $$O'$$ cố định nên từ $$(2)$$ suy ra, điểm $$E$$ luôn thuộc đường tròn cố định, tâm $$O'$$ và có bán kính bằng $$\frac{16}{9}R$$.

**Bình luận và Nhận xét.**

1. Lời giải trên đây được trình bày nhằm đảm bảo phù hợp với kiến thức hình học của các bạn học sinh cấp THCS. Với các bạn học sinh đã được học về phép biến hình ở cấp THPT, sau khi thu được $$(1)$$ (trong Lời giải trên), có thể lập luận tiếp như sau: “Từ đó suy ra, $$E$$ là ảnh của $$D$$ qua phép vị tự tâm $$A$$, tỉ số $$\frac{16}{9}$$. Từ đây, do $$A$$ cố định và do $$D$$ thuộc đường tròn $$(O)$$ cố định, nên $$E$$ thuộc đường tròn cố định, là ảnh của đường tròn $$(O)$$ qua phép vị tự vừa nêu.”
2. Từ lời giải trên đây dễ thấy, kết luận của bài ra không thay đổi, khi trong bài toán đó, thay $$\frac{3}{4}$$ bởi một hằng số thực dương $$k$$ tùy ý.
3. Tới thời điểm bản thảo lên trang, Tòa soạn mới chỉ nhận được đúng một lời giải cho bài toán, từ bạn đọc, và đó là một lời giải đúng. *(Hạ Vũ Anh)*

---

## Bài P416

**Đề bài.** Ta gán mỗi điểm trong mặt phẳng với một số thực, thỏa mãn: với mỗi tam giác trong mặt phẳng, số được gán với tâm đường tròn ngoại tiếp tam giác là trung bình cộng của ba số được gán với ba đỉnh của tam giác đó. Chứng minh rằng, tất cả các điểm trong mặt phẳng đều được gán với cùng một số.

**Lời giải** *(của người chấm bài)*.

Để chứng minh kết luận của bài đã ra, ta sẽ chứng minh rằng, hai điểm phân biệt tùy ý được gán với cùng một số.

Xét hai điểm phân biệt $$A, B$$ tùy ý. Giả sử, điểm $$A$$ được gán với số $$a$$, và điểm $$B$$ được gán với số $$b$$.

Vẽ một đường tròn tùy ý, đi qua hai điểm $$A, B$$; gọi $$O$$ là tâm của đường tròn vẽ được. Trên đường tròn $$(O)$$, lấy hai điểm phân biệt $$C, D$$ sao cho cả $$C$$ và $$D$$ đều không trùng với $$A, B$$ (xem hình dưới đây).

![Hình vẽ bài P416](/public/pi/tap4-so10/figures/fig28-p416.svg)

Gọi $$x, c, d$$ tương ứng là các số được gán với các điểm $$O, C, D$$. Khi đó, lần lượt áp dụng giả thiết của bài ra cho các tam giác $$ACD$$ và $$BCD$$, ta được:

$$a + c + d = 3x = b + c + d.$$

Vì thế, $$a = b$$; nghĩa là, hai điểm phân biệt $$A, B$$ tùy ý được gán với cùng một số. Do đó, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét.** Tòa soạn đã nhận được ba lời giải cho bài đã ra, từ bạn đọc; cả ba lời giải đó đều là lời giải đúng. *(Nguyễn Khắc Minh)*

---

## Bài P417

**Đề bài.** Giải hệ phương trình sau:

$$\begin{cases}
(x + y + z)xyz = 3 \\
\sqrt{x} + \sqrt{y} + \sqrt{z} = \sqrt[3]{x} + \sqrt[3]{y} + \sqrt[3]{z}.
\end{cases}$$

**Lời giải** *(dựa theo lời giải của bạn Đỗ Trần Minh Anh, lớp 11 A1 Toán, trường THPT chuyên Khoa học Tự nhiên, Đại học KHTN – ĐHQG Hà Nội)*.

Điều kiện xác định của hệ phương trình: $$x, y, z \ge 0$$.

- Giả sử $$(x, y, z)$$ là một nghiệm của hệ đã cho; nghĩa là, ta có đồng thời:

$$(x + y + z)xyz = 3 \qquad (1)$$

và

$$\sqrt{x} + \sqrt{y} + \sqrt{z} = \sqrt[3]{x} + \sqrt[3]{y} + \sqrt[3]{z}. \qquad (2)$$

Từ $$(1)$$ và điều kiện xác định của phương trình, suy ra

$$x + y + z > 0. \qquad (3)$$

Theo bất đẳng thức trung bình cộng – trung bình nhân cho ba số thực không âm, ta có:

$$2\sqrt{x} + 1 = \sqrt{x} + \sqrt{x} + 1 \ge 3\sqrt[3]{x};$$

dấu đẳng thức xảy ra khi và chỉ khi $$x = 1$$.

Bằng cách chứng minh hoàn toàn tương tự, ta sẽ được:

$$2\sqrt{y} + 1 \ge 3\sqrt[3]{y} \quad \text{và} \quad 2\sqrt{z} + 1 \ge 3\sqrt[3]{z};$$

dấu đẳng thức ở các bất đẳng thức trên xảy ra khi và chỉ khi $$y = 1$$ và $$z = 1$$.

Từ đó, ta được:

$$2\left(\sqrt{x} + \sqrt{y} + \sqrt{z}\right) + 3 \ge 3\left(\sqrt[3]{x} + \sqrt[3]{y} + \sqrt[3]{z}\right) = 3\left(\sqrt{x} + \sqrt{y} + \sqrt{z}\right) \quad (\text{theo } (2)).$$

Do đó

$$\sqrt{x} + \sqrt{y} + \sqrt{z} \le 3, \qquad (4)$$

dấu đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$.

Từ $$(4)$$, sử dụng bất đẳng thức trung bình cộng – trung bình nhân cho ba số thực không âm, ta được:

$$3 \ge \sqrt{x} + \sqrt{y} + \sqrt{z} \ge 3\sqrt[3]{\sqrt{x} \cdot \sqrt{y} \cdot \sqrt{z}} = 3\sqrt[6]{xyz}.$$

Do đó

$$1 \ge xyz = \frac{3}{x + y + z} \quad (\text{theo } (1));$$

kết hợp với $$(3)$$, suy ra

$$x + y + z \ge 3, \qquad (5)$$

dấu đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$.

Từ $$(5)$$, $$(1)$$, và theo bất đẳng thức trung bình cộng – trung bình nhân cho bốn số thực không âm, ta được:

$$\begin{aligned}
\left(\sqrt{x} + \sqrt{y} + \sqrt{z}\right)^2 &= x + y + z + 2\left(\sqrt{xy} + \sqrt{yz} + \sqrt{zx}\right) \\
&= \frac{x + y + z}{3} + \frac{2}{3}\left((x + y + z) + 2\left(\sqrt{xy} + \sqrt{yz} + \sqrt{zx}\right)\right) \\
&\ge 1 + \frac{2}{3} \cdot 4\sqrt[4]{3^3 \cdot (x + y + z)xyz} = 1 + \frac{2}{3} \cdot 4 \cdot 3 = 9;
\end{aligned}$$

suy ra

$$\sqrt{x} + \sqrt{y} + \sqrt{z} \ge 3. \qquad (6)$$

Dấu đẳng thức xảy ra khi và chỉ khi $$x = y = z = 1$$.

Từ $$(4)$$ và $$(6)$$, suy ra

$$\sqrt{x} + \sqrt{y} + \sqrt{z} = 3;$$

nghĩa là, ở $$(4)$$ và $$(6)$$ phải xảy ra đẳng thức. Vì thế, ta có: $$x = y = z = 1$$.

- Ngược lại, dễ thấy, bộ số $$(x, y, z) = (1, 1, 1)$$ là nghiệm của hệ phương trình đã cho.
- Vậy, hệ đã cho có duy nhất nghiệm $$(x, y, z) = (1, 1, 1)$$.

**Bình luận và Nhận xét.**

1. Vì hệ phương trình đã cho là một hệ ba ẩn, nhưng chỉ có hai phương trình, nên việc nghĩ tới phương pháp sử dụng bất đẳng thức (hay nói chính xác hơn, sử dụng điều kiện xảy ra đẳng thức ở các bất đẳng thức) là một điều hoàn toàn tự nhiên.
2. Ngoài lời giải của bạn *Đỗ Trần Minh Anh*, Tòa soạn còn nhận được ba lời giải nữa cho bài ra, từ bạn đọc. Trong ba lời giải đó, có hai lời giải đúng, và một lời giải sai, do người giải bài đã có nhầm lẫn trong các đánh giá. *(Trần Nam Dũng)*

---

## Bài P418

**Đề bài.** Cho số nguyên dương $$n$$ và cho $$n$$ tam thức bậc hai với hệ số nguyên $$f_1(x), \dots, f_n(x)$$. Chứng minh rằng, tồn tại vô số số nguyên dương $$k$$, sao cho tất cả các phương trình $$f_1(x) = k, \dots, f_n(x) = k$$ đều không có nghiệm nguyên.

**Lời giải** *(phỏng theo cách giải của bạn Nguyễn Hoàng Long, lớp 11 Toán 1, trường THPT Chu Văn An, Hà Nội)*.

Trước hết, ta nhắc lại (không chứng minh) kết quả quen thuộc sau:

**Bổ đề.** Với $$a, b, c$$ là các số nguyên, và $$a \neq 0$$, nếu phương trình $$ax^2 + bx + c = 0$$ có nghiệm nguyên thì $$\Delta = b^2 - 4ac$$ là một số chính phương.

*Trở lại bài toán.*

Vì $$f_1(x), \dots, f_n(x)$$ là các tam thức bậc hai với hệ số nguyên, nên với mỗi $$i = 1, 2, \dots, n$$, $$f_i(x)$$ có dạng

$$f_i(x) = a_ix^2 + b_ix + c_i,$$

trong đó, $$a_i, b_i, c_i$$ là các số nguyên, và $$a_i \neq 0$$.

Khi đó, với $$k$$ là một số tùy ý, ta có:

$$f_i(x) = k \iff a_ix^2 + b_ix + (c_i - k) = 0,$$

với mọi $$i = 1, 2, \dots, n$$.

Do đó, theo bài ra, ta phải chứng minh tồn tại vô số số nguyên dương $$k$$, sao cho với mỗi $$k$$, tất cả các phương trình

$$a_ix^2 + b_ix + (c_i - k) = 0, \quad i = 1, 2, \dots, n,$$

đều không có nghiệm nguyên.

Theo Bổ đề, để thực hiện điều vừa nêu trên, ta sẽ chứng minh tồn tại vô số số nguyên dương $$k$$, sao cho với mỗi $$k$$, tất cả các số

$$\Delta_i = b_i^2 - 4a_i(c_i - k), \quad i = 1, 2, \dots, n,$$

đều là số không chính phương.

Do tập các số nguyên tố là vô hạn, nên ta chọn được $$n$$ số nguyên tố $$p_1, p_2, \dots, p_n$$, thỏa mãn:

$$\max\{4\lvert a_1 \rvert, 4\lvert a_2 \rvert, \dots, 4\lvert a_n \rvert\} < p_1 < p_2 < \dots < p_n.$$

Xét số $$i$$ tùy ý, thuộc tập hợp $$\{1; 2; \dots; n\}$$. Do

$$\max\{4\lvert a_1 \rvert, 4\lvert a_2 \rvert, \dots, 4\lvert a_n \rvert\} < p_i$$

nên $$(4a_i, p_i^2) = 1$$; suy ra, $$p_i^2$$ số $$4a_im - 1$$, $$m = 1, 2, \dots, p_i^2$$, sẽ cho $$p_i^2$$ số dư đôi một khác nhau, trong phép chia cho $$p_i^2$$. Vì thế, tồn tại số $$d_i \in \{1; 2; \dots; p_i^2\}$$ mà

$$4a_id_i \equiv 1 \pmod{p_i^2}. \qquad (1)$$

Xét hệ phương trình

$$\begin{cases}
x \equiv (4a_1c_1 - b_1^2 + p_1)d_1 \pmod{p_1^2} \\
x \equiv (4a_2c_2 - b_2^2 + p_2)d_2 \pmod{p_2^2} \\
\vdots \\
x \equiv (4a_nc_n - b_n^2 + p_n)d_n \pmod{p_n^2}.
\end{cases}$$

Gọi $$k$$ là một nghiệm nguyên dương của hệ, ta có:

$$k \equiv (4a_ic_i - b_i^2 + p_i)d_i \pmod{p_i^2}, \qquad (2)$$

với mọi $$i = 1, 2, \dots, n$$.

Từ $$(1)$$ và $$(2)$$, ta được:

$$4a_ik \equiv 4a_id_i(4a_ic_i - b_i^2 + p_i) \equiv 4a_ic_i - b_i^2 + p_i \pmod{p_i^2},$$

với mọi $$i = 1, 2, \dots, n$$.

Suy ra

$$\Delta_i = b_i^2 - 4a_ic_i + 4a_ik \equiv p_i \pmod{p_i^2},$$

với mọi $$i = 1, 2, \dots, n$$.

Do đó, với mọi $$i = 1, 2, \dots, n$$, $$\Delta_i$$ chia hết cho $$p_i$$, nhưng không chia hết cho $$p_i^2$$. Vì vậy, $$\Delta_i$$ không là số chính phương, với mọi $$i = 1, 2, \dots, n$$.

Như thế, với $$k$$ là một nghiệm nguyên dương của hệ phương trình nêu trên, tất cả các phương trình

$$a_ix^2 + b_ix + c_i = k, \quad i = 1, 2, \dots, n,$$

đều không có nghiệm nguyên. Mà hệ phương trình trên, theo định lý phần dư Trung Hoa, có vô số nghiệm nguyên dương, nên ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét.**

1. Để việc theo dõi của bạn đọc được tiện lợi, chúng tôi nhắc lại, dưới đây, phát biểu của Định lý phần dư Trung Hoa.

**Định lý phần dư Trung Hoa.** Với $$r_1, r_2, \dots, r_n$$ là $$n$$ số nguyên tùy ý, và $$m_1, m_2, \dots, m_n$$ là $$n$$ số nguyên dương đôi một nguyên tố cùng nhau, hệ phương trình đồng dư

$$\begin{cases}
x \equiv r_1 \pmod{m_1} \\
x \equiv r_2 \pmod{m_2} \\
\vdots \\
x \equiv r_n \pmod{m_n}
\end{cases}$$

luôn có nghiệm nguyên. Hơn nữa, nếu $$x_0$$ là một nghiệm của hệ thì $$x_0 + (m_1m_2\dots m_n)t$$ cũng là nghiệm của hệ, với mọi số nguyên $$t$$.

2. Ngoài lời giải của bạn *Nguyễn Hoàng Long*, Tòa soạn còn nhận được hai lời giải nữa cho bài đã ra, từ bạn đọc. Rất tiếc, cả hai lời giải đó đều là lời giải sai; một lời giải bị sai do người giải bài đã có nhầm lẫn trong việc tính các “delta”, lời giải còn lại bị sai do người giải bài hiểu sai yêu cầu đề bài thành “chứng minh, với mỗi $$i = 1, 2, \dots, n$$, tồn tại vô số số nguyên dương $$k$$, sao cho phương trình $$f_i(x) = k$$ không có nghiệm nguyên” (!). *(Hà Duy Hưng)*

---

## Bài P419

**Đề bài.** Chứng minh rằng, với mỗi đa giác lồi, luôn tồn tại ba đỉnh liên tiếp $$A, B, C$$ sao cho hình tròn ngoại tiếp tam giác $$ABC$$ phủ cả đa giác lồi đó.

**Lời giải** *(của người chấm bài)*.

Trong lời giải này, $$R_{XYZ}$$ kí hiệu bán kính của đường tròn đi qua ba điểm $$X, Y, Z$$.

- Với đa giác lồi là một tam giác, điều cần chứng minh theo yêu cầu đề bài là hiển nhiên.
- Xét một $$n$$-giác lồi tùy ý, gọi là $$\mathcal{H}$$, với $$n$$ là số nguyên dương tùy ý, lớn hơn $$3$$.

Xét tất cả các đường tròn ngoại tiếp các tam giác có cả ba đỉnh là đỉnh của $$\mathcal{H}$$; và gọi $$(C)$$ là đường tròn có bán kính lớn nhất, trong chúng. Ta sẽ chứng minh hình tròn $$(C)$$ phủ đa giác $$\mathcal{H}$$.

Để thực hiện điều vừa nêu trên, do $$\mathcal{H}$$ là một đa giác lồi, ta cần chứng minh mọi đỉnh của $$\mathcal{H}$$ đều thuộc hình tròn $$(C)$$; nghĩa là, đều nằm trên, hoặc bên trong, đường tròn $$(C)$$. Giả sử đường tròn $$(C)$$ đi qua ba đỉnh $$A, B, C$$ của $$\mathcal{H}$$.

Xét đỉnh $$D$$ tùy ý, khác $$A, B, C$$, của $$\mathcal{H}$$, và giả sử $$D$$ nằm ngoài đường tròn $$(C)$$. Do $$\mathcal{H}$$ là đa giác lồi, nên ta có thể đặt tên các đỉnh $$A, B, C$$ sao cho $$ABCD$$ là một tứ giác lồi (xem Hình 1).

![Hình 1](/public/pi/tap4-so10/figures/fig29-p419-h1.svg)

Vì $$\angle BAC$$ và $$\angle ACB$$ là hai góc của tam giác $$ABC$$, nên trong hai góc đó, phải có ít nhất một góc có số đo không vượt quá $$90^\circ$$. Không mất tính tổng quát, giả sử $$\angle BAC \le 90^\circ$$ (trường hợp $$\angle ACB \le 90^\circ$$ được xét hoàn toàn tương tự). Khi đó, ta có:

$$\angle BDC < \angle BAC \le 90^\circ;$$

do đó

$$0 < \sin\angle BDC < \sin\angle BAC.$$

Suy ra

$$R_{(DBC)} = \frac{BC}{2\sin\angle BDC} > \frac{BC}{2\sin\angle BAC} = R_{(ABC)}$$

mâu thuẫn với định nghĩa đường tròn $$(ABC)$$ (tức, đường tròn $$(C)$$). Mâu thuẫn nhận được chứng tỏ, đỉnh $$D$$ phải nằm trên, hoặc bên trong, đường tròn $$(C)$$. Từ đây, do $$D$$ là đỉnh tùy ý, khác $$A, B, C$$, của $$\mathcal{H}$$, suy ra, hình tròn $$(C)$$ phủ đa giác $$\mathcal{H}$$. $$(1)$$

Tiếp theo, ta có Nhận xét sau:

**Nhận xét.** Giả sử ba đỉnh $$X, Y, Z$$ của $$\mathcal{H}$$ nằm trên đường tròn $$(C)$$, và $$\angle XYZ \le 90^\circ$$. Khi đó, với $$T$$ là một đỉnh tùy ý, khác $$X, Y, Z$$, của $$\mathcal{H}$$, nếu $$T$$ nằm trong $$\angle XYZ$$ thì $$T$$ phải nằm trên $$\widehat{XZ}$$ không chứa $$Y$$ của đường tròn $$(C)$$.

*Chứng minh.* Giả sử $$T$$ là một đỉnh tùy ý, khác $$X, Y, Z$$, của $$\mathcal{H}$$, mà $$T$$ nằm trong $$\angle XYZ$$. Khi đó, do $$\mathcal{H}$$ là đa giác lồi, và do hình tròn $$(C)$$ phủ đa giác $$\mathcal{H}$$, nên $$XYZT$$ là một tứ giác lồi, và $$T$$ nằm bên trong đường tròn $$(C)$$, hoặc nằm trên $$\widehat{XZ}$$ không chứa $$Y$$ của đường tròn đó.

Giả sử $$T$$ nằm bên trong đường tròn $$(C)$$ (xem Hình 2).

![Hình 2](/public/pi/tap4-so10/figures/fig30-p419-h2.svg)

Khi đó, ta có:

$$\angle XYZ + \angle XTZ > 180^\circ.$$

Từ đó, vì $$\angle XYZ \le 90^\circ$$, suy ra

$$\angle XTZ > 180^\circ - \angle XYZ \ge 90^\circ;$$

do đó

$$0 < \sin\angle XTZ < \sin(180^\circ - \angle XYZ) = \sin\angle XYZ.$$

Suy ra

$$R_{(XTZ)} = \frac{XZ}{2\sin\angle XTZ} > \frac{XZ}{2\sin\angle XYZ} = R_{(XYZ)}$$

mâu thuẫn với định nghĩa đường tròn $$(C)$$. Mâu thuẫn nhận được chứng tỏ, đỉnh $$T$$ phải nằm trên $$\widehat{XZ}$$ không chứa $$Y$$.

Nhận xét được chứng minh.

Xét hai trường hợp sau:

*Trường hợp 1. Đường tròn $$(C)$$ đi qua đúng ba đỉnh của đa giác $$\mathcal{H}$$.*

Gọi ba đỉnh đó, lần lượt theo chiều kim đồng hồ, là $$A_1, A_2, A_3$$.

Ta biết rằng, trong ba góc của tam giác $$A_1A_2A_3$$, phải có hai góc nhọn cùng kề một cạnh. Không mất tổng quát, giả sử hai góc cùng kề cạnh $$A_1A_3$$ là hai góc nhọn (xem Hình 3).

![Hình 3](/public/pi/tap4-so10/figures/fig31-p419-h3.svg)

Khi đó, do trên $$\widehat{A_2A_3}$$ không chứa $$A_1$$, cũng như trên $$\widehat{A_1A_2}$$ không chứa $$A_3$$, đều không có đỉnh nào của $$\mathcal{H}$$, nên theo Nhận xét trên, trong $$\angle A_2A_1A_3$$, cũng như trong $$\angle A_2A_3A_1$$, đều không có đỉnh nào của $$\mathcal{H}$$. Vì thế, $$A_1, A_2, A_3$$ là ba đỉnh liên tiếp của $$\mathcal{H}$$.

*Trường hợp 2. Đường tròn $$(C)$$ đi qua $$k$$ đỉnh của đa giác $$\mathcal{H}$$, với $$4 \le k \le n$$.*

Gọi $$k$$ đỉnh đó, lần lượt theo chiều kim đồng hồ, là $$A_1, A_2, \dots, A_k$$.

Xét góc có số đo lớn nhất trong tất cả các góc $$\angle A_iA_{i+1}A_{i+1}$$, $$i = 1, 2, \dots, k$$, với qui ước, $$A_{k+1} = A_1$$ và $$A_{k+2} = A_2$$. Không mất tổng quát, giả sử góc đó là $$\angle A_1A_2A_3$$ (xem Hình 3).

Do $$\mathcal{H}$$ là đa giác lồi, nên $$A_1A_2\dots A_k$$ cũng là một đa giác lồi. Vì thế, ta có

$$\angle A_1A_2A_3 \ge 90^\circ, \qquad (2)$$

do nếu ngược lại, $$\angle A_1A_2A_3 < 90^\circ$$ thì

$$\angle A_1A_2A_3 + \angle A_2A_3A_4 + \dots + \angle A_kA_1A_2 < k \cdot 90^\circ \le (k - 2) \cdot 180^\circ \quad (\text{do } k \ge 4),$$

là điều vô lí.

Từ $$(2)$$ suy ra, tam giác $$A_1A_2A_3$$ có $$\angle A_2A_1A_3$$ và $$\angle A_2A_3A_1$$ là các góc nhọn. Vì thế, bằng cách lập luận như đối với tam giác $$A_1A_2A_3$$ ở trường hợp 1, ta cũng chứng minh được $$A_1, A_2, A_3$$ là ba đỉnh liên tiếp của $$\mathcal{H}$$.

Kết quả xét hai trường hợp trên đây cho thấy, đường tròn $$(C)$$ đi qua ba đỉnh liên tiếp của $$\mathcal{H}$$. $$(3)$$

Từ $$(1)$$ và $$(3)$$, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét.**

1. Vì bài đã ra không hẳn là một bài toán dễ, nên lời giải trên đây đã được trình bày tỉ mỉ, chi tiết hơn mức cần thiết, nhằm giúp bạn đọc cảm nhận được cách tiếp cận, cách suy xét, dẫn đến lời giải cho bài toán.
2. Hướng tiếp cận qui nạp cũng là một hướng tiếp cận tự nhiên, để tìm lời giải cho bài toán. Bạn *Nguyễn Huy Hoàng* (lớp 11T, trường THPT chuyên Lê Quí Đôn, Bình Định) đã tiếp cận bài ra theo hướng vừa nêu, và cho lời giải đúng. Lời giải của bạn *Nguyễn Huy Hoàng* cũng là lời giải duy nhất cho bài đã ra, mà Tòa soạn nhận được từ bạn đọc, tính đến thời điểm bản thảo vào Nhà in. *(Nguyễn Khắc Minh)*

---

## Bài P420

**Đề bài.** Cho tam giác nhọn, không cân $$ABC$$ nội tiếp đường tròn $$(O)$$, và có trực tâm $$H$$. Gọi $$M$$ là trung điểm cạnh $$BC$$, $$D$$ là giao điểm của $$AH$$ và $$BC$$. Đường tròn $$(\omega)$$, tâm $$A$$ và đi qua $$D$$, cắt $$(O)$$ tại hai điểm $$P, Q$$. Gọi $$G$$ là giao điểm của $$PQ$$ và $$AD$$; $$E$$ là giao điểm của $$AO$$ và $$BC$$. Chứng minh rằng, các đường thẳng $$HM, GE$$ và $$OD$$ đồng qui.

**Lời giải** *(dựa theo lời giải của tác giả bài toán)*.

![Hình vẽ bài P420](/public/pi/tap4-so10/figures/fig32-p420.svg)

Vì tam giác $$ABC$$ là tam giác nhọn, không cân, nên $$O, H$$ nằm trong tam giác, $$O$$ không thuộc đường thẳng $$AH$$, và $$AB \neq AC$$. Không mất tổng quát, giả sử $$AB < AC$$. Khi đó, vị trí tương đối của các điểm đã cho trong đề bài sẽ như ở hình trên.

Gọi $$F$$ là giao điểm thứ hai của $$AO$$ và đường tròn $$(O)$$; ta có, $$AF$$ là đường kính của $$(O)$$. Do đó, $$AQF$$ là tam giác vuông tại $$Q$$.

Vì $$A$$ là tâm của $$(\omega)$$ và $$P, Q$$ là các giao điểm của $$(\omega)$$ và $$(O)$$, nên $$AO \perp PQ$$, hay $$AF \perp PQ$$ (do $$A, O, F$$ thẳng hàng). Vì thế, gọi $$N$$ là giao điểm của $$AF$$ và $$PQ$$, ta có $$QN$$ là đường cao ứng với cạnh huyền của tam giác vuông $$AQF$$. Do đó

$$AN \cdot AF = AQ^2 = AD^2;$$

suy ra, $$\frac{AD}{AN} = \frac{AF}{AD}$$. $$(1)$$

Vì $$H$$ là trực tâm tam giác $$ABC$$, và $$D$$ là giao điểm của $$AH$$ và $$BC$$, nên $$AD \perp BC$$. Do đó

$$\angle GDE = 90^\circ = \angle GNE;$$

suy ra, $$GDEN$$ là tứ giác nội tiếp. Vì thế, ta có:

$$AG \cdot AD = AN \cdot AE;$$

suy ra, $$\frac{AD}{AN} = \frac{AE}{AG}$$. $$(2)$$

Từ $$(1)$$ và $$(2)$$, ta được: $$\frac{AF}{AD} = \frac{AE}{AG}$$; suy ra

$$\frac{AG}{AD} = \frac{AE}{AF}.$$

Do đó, $$GE \parallel DF$$ (theo định lý Ta-lét đảo).

Gọi $$I$$ là giao điểm của $$HM$$ và $$GE$$. Theo yêu cầu của bài ra, ta cần chứng minh $$O, I, D$$ thẳng hàng.

Vì $$I$$ thuộc $$GE$$ nên $$IE \parallel DF$$. Do đó, theo định lý Ta-lét, ta có:

$$\frac{IE}{DF} = \frac{ME}{MD}. \qquad (3)$$

Vì $$O$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$ và $$M$$ là trung điểm của $$BC$$, nên $$OM \perp BC$$. Do đó, $$OM \parallel AD$$; suy ra

$$\frac{ME}{MD} = \frac{OE}{OA} \quad (\text{theo định lý Ta-lét}). \qquad (4)$$

Từ $$(3)$$ và $$(4)$$, ta được:

$$\frac{IE}{DF} = \frac{OE}{OA} = \frac{OE}{OF};$$

suy ra, $$\frac{IE}{OE} = \frac{DF}{OF}$$. Hơn nữa, lại có

$$\angle IEO = \angle DFO \quad (\text{do } IE \parallel DF).$$

Vì thế, $$\triangle IEO \sim \triangle DFO$$; suy ra

$$\angle EOI = \angle FOD = \angle EOD.$$

Bởi thế, $$O, I, D$$ thẳng hàng, và do đó, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét.**

1. Với cấu hình đã cho ở bài đã ra, ta còn có thể chứng minh được các tính chất sau:
   - Gọi $$X, Y$$, theo thứ tự, là giao điểm của $$PQ$$ với $$AB, AC$$. Khi đó, $$X, Y$$, theo thứ tự, là hình chiếu vuông góc của $$D$$ trên $$AB, AC$$.
   - Gọi $$K, L$$, theo thứ tự, là chân các đường cao kẻ từ $$B, C$$, của tam giác $$ABC$$. Khi đó, $$KL \parallel PQ$$.
2. Từ bài đã ra, bạn *Nguyễn Huy Hoàng* (lớp 11T, trường THPT chuyên Lê Quí Đôn, Bình Định) đã đề xuất bài toán sau:

   **Bài toán đề xuất.** Cho tứ giác nội tiếp $$AXHY$$. Các đường thẳng $$AX, HY$$ cắt nhau tại $$B$$; các đường thẳng $$AY, HX$$ cắt nhau tại $$C$$. Gọi $$O$$ là điểm liên hợp đẳng giác của $$H$$ đối với tam giác $$ABC$$. Gọi $$D, E$$, theo thứ tự, là giao điểm của $$BC$$ với các đường thẳng $$AH, AO$$. Trên $$AB, AC$$, tương ứng lấy các điểm $$U, V$$ sao cho $$DU \parallel HC, DV \parallel HB$$. Gọi $$G$$ là giao điểm của $$UV$$ và $$AD$$.
   a) Chứng minh rằng, $$GD^2 = GA \cdot GH$$.
   b) Gọi $$T$$ là giao điểm thứ hai (khác $$A$$) của $$AO$$ với đường tròn ngoại tiếp tam giác $$ABC$$. Chứng minh rằng, các đường thẳng $$EG, DO$$ và $$TH$$ đồng quy.

   *Các bạn đọc có quan tâm hãy kiểm tra tính đúng của bài toán đề xuất nêu trên.*
3. Tòa soạn đã nhận được bảy lời giải cho bài đã ra, từ bạn đọc. Tất cả bảy lời giải đó đều là lời giải đúng; tuy rằng, trong số đó, có một vài lời giải quá cồng kềnh, phức tạp. *(Hạ Vũ Anh)*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

### Khối THCS

- Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội: *Nguyễn Đức Minh* (lớp 8A; P420).
- Trường THCS Thanh Quang, Huyện Thanh Hà, Tỉnh Hải Dương: *Phạm Văn Đăng* (lớp 7A; P411).
- Trường THCS Kế An, Huyện Kế Sách, Tỉnh Sóc Trăng: *Nguyễn Anh Thư* (lớp 7A1; P411, P414).

### Khối THPT

- Trường THPT chuyên Lê Quý Đôn, Bình Định: *Nguyễn Huy Hoàng* (lớp 11T; P411, P412, P414, P415, P416, P417, P419, P420).
- Trường THPT Chu Văn An, Tp. Hà Nội: *Nguyễn Hoàng Long* (lớp 11 Toán; P417, P418, P420).
- Trường THPT chuyên Lý Tự Trọng, Tp. Cần Thơ: *Phùng Nguyễn* (lớp 12A1; P420).
- Trường THPT chuyên Nguyễn Quang Diêu, Tỉnh Đồng Tháp: *Nguyễn Thiên Lý* (lớp 10T1; P420).
- Trường THPT chuyên Thăng Long, Tỉnh Lâm Đồng: *Nguyễn Phạm Ngọc Dũng* (lớp 11 Toán; P415, P416, P420).
- Trường THPT chuyên Võ Nguyên Giáp, Tỉnh Quảng Bình: *Đặng Hoàng Duy* (lớp 11T1; P413).
- Trường THPT chuyên Lê Quý Đôn, Tỉnh Quảng Trị: *Nguyễn Xuân Tiến* (lớp 10 Toán; P420).
- Trường THPT chuyên Khoa học Tự nhiên – ĐHKHTN – ĐHQG Hà Nội: *Đỗ Trần Minh Anh* (lớp 11A1 Toán; P413, P416, P417).
