---
layout: pi_article
issue_slug: "tap4-so12"
volume: 4
issue: 12
year: 2020
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
author: "Ban Biên tập Tạp chí Pi"
pages: "24-35"
lang: vi
permalink: /pi/tap4-so12/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P431.** *(Mức B)* Nhân dịp khai giảng, bác trưởng ban phụ huynh lớp 7A trích ra một số tiền để mua $$36$$ suất quà tặng cho các bạn trong lớp. Không may, trên đường về, bác đánh mất hóa đơn. Tuy nhiên, bác vẫn nhớ rằng, tổng số tiền phải chi là một số có sáu chữ số; trong đó, bốn chữ số ở giữa là $$9, 9, 9, 9$$, và chữ số hàng đơn vị là chữ số bé nhất trong các chữ số. Biết rằng, giá của các suất quà là như nhau, và là các số nguyên. Hãy giúp bác tìm lại số tiền đã tiêu.

**Lời giải** *(dựa theo cách giải của các bạn: Phạm Văn Đăng, lớp 8A, trường THCS Thanh Quang, Thanh Hà, Hải Dương; Nguyễn Hoàng Mai Anh, lớp 10 Toán, trường THPT chuyên Thăng Long, Lâm Đồng; Nguyễn Đại Dương, lớp 11T2, trường THPT chuyên Lam Sơn, Thanh Hóa).*

Gọi $$x$$ (đồng) là số tiền mà bác phụ huynh đã chi để mua quà; theo bài ra, ta có $$x = \overline{a9999b}$$.

Vì số suất quà đã mua là $$36$$, và giá thành của các suất quà là các số nguyên bằng nhau, nên $$\overline{a9999b}$$ chia hết cho $$36$$. Điều này tương đương với $$\overline{a9999b}$$ đồng thời chia hết cho $$4$$ và cho $$9$$ (do $$36 = 4 \cdot 9$$ và $$4, 9$$ nguyên tố cùng nhau). Do đó, theo dấu hiệu chia hết cho $$4$$, và cho $$9$$, ta có:

$$\overline{9b} \mathrel{\vdots} 4, \tag{1}$$

và

$$(a + b) \mathrel{\vdots} 9. \tag{2}$$

Vì

$$\overline{9b} = 90 + b = 92 + (b - 2),$$

và $$92 \mathrel{\vdots} 4$$, nên

$$(1) \iff (b - 2) \mathrel{\vdots} 4. \tag{3}$$

Do

$$0 \le b < a \le 9 \text{ (theo giả thiết của bài ra)}, \tag{4}$$

nên $$0 < a + b < 18$$. Do đó, từ $$(2)$$, ta được:

$$a + b = 9. \tag{5}$$

Từ $$(4)$$ và $$(5)$$, suy ra, $$0 \le b \le 4$$. Do đó, từ $$(3)$$, ta được $$b = 2$$; và vì thế, từ $$(5)$$, suy ra, $$a = 7$$.

Vậy, số tiền mà bác phụ huynh đã chi để mua quà là $$799992$$ (đồng).

**Bình luận và Nhận xét**

1. Nếu sử dụng khái niệm đồng dư và một vài kết quả cơ bản của phép đồng dư, bạn có thể trình bày lời giải trên đây một cách ngắn gọn, ít câu chữ hơn. Tuy nhiên, để các bạn học sinh chưa được học về phép đồng dư cũng có thể hiểu lời giải, chúng tôi đã không chọn cách trình bày vừa nêu.

2. Tòa soạn đã nhận được tổng cộng $$12$$ lời giải cho bài toán, từ bạn đọc. Đáng tiếc, trong số đó, chỉ có $$5$$ lời giải đúng; các lời giải còn lại không chính xác, do lập luận sai, hoặc có thiếu sót đáng kể trong lập luận.

*Lê Huy*

---

**P432.** *(Mức B)* Tồn tại hay không số tự nhiên có ba chữ số $$\overline{abc}$$, sao cho tổng

$$\overline{abc} + \overline{acb} + \overline{bac} + \overline{bca} + \overline{cab} + \overline{cba}$$

là một số chính phương?

**Lời giải** *(dựa theo lời giải của các bạn: Lê Ngọc Tùng, lớp 10T1, trường THPT chuyên Nguyễn Huệ, Hà Nội; Nguyễn Đại Dương, lớp 11T2, trường THPT chuyên Lam Sơn, Thanh Hóa; Đỗ Trần Minh Anh, lớp 12A1 Toán, trường THPT chuyên Khoa học tự nhiên, ĐHKHTN – ĐHQG Hà Nội).*

Giả sử tồn tại số tự nhiên có ba chữ số $$\overline{abc}$$, sao cho tổng

$$S = \overline{abc} + \overline{acb} + \overline{bac} + \overline{bca} + \overline{cab} + \overline{cba}$$

là một số chính phương.

Do với $$\overline{xyz}$$ là số tự nhiên có ba chữ số, ta có

$$\overline{xyz} = 100x + 10y + z,$$

nên

$$\begin{aligned}
S &= 222(a + b + c) \\
&= 2 \cdot 3 \cdot 37 \cdot (a + b + c).
\end{aligned} \tag{1}$$

Do đó, $$S \mathrel{\vdots} 37$$; mà $$S$$ là số chính phương, và $$37$$ là số nguyên tố, nên $$S \mathrel{\vdots} 37^2$$. Vì thế, từ $$(1)$$, suy ra

$$(a + b + c) \mathrel{\vdots} 37.$$

Do đó, với lưu ý $$a \ge 1$$, ta có

$$a + b + c \ge 37. \tag{2}$$

Mặt khác, do $$a, b, c \in \{0; 1; 2; \dots; 9\}$$, nên

$$a + b + c \le 27,$$

mâu thuẫn với $$(2)$$.

Mâu thuẫn nhận được cho thấy, giả sử ở trên là sai; nghĩa là, *không tồn tại* số tự nhiên có ba chữ số thỏa mãn điều kiện đã nêu trong đề bài.

**Bình luận và Nhận xét**

1. Trong lời giải trên, có sử dụng (không chứng minh) kết quả sau:

*“Với $$a$$ là một số chính phương, và $$p$$ là một số nguyên tố, nếu $$a \mathrel{\vdots} p$$ thì $$a \mathrel{\vdots} p^2$$.”*

Đây là một kết quả cơ bản trong Số học, và đã được đề cập nhiều lần trên Tạp chí Pi.

2. Tòa soạn đã nhận được $$11$$ lời giải cho bài toán, từ bạn đọc. Rất đáng tiếc, trong số đó, chỉ có $$4$$ lời giải đúng; các lời giải còn lại đều mắc thiếu sót đáng kể trong lập luận dẫn đến $$37$$ là một ước của $$a + b + c$$.

*Lưu Thị Thanh Hà*

---

**P433.** *(Mức B)* Cho hai đường thẳng $$d_1, d_2$$ không song song, và cho một điểm $$P$$ cố định, không nằm trên $$d_1$$ và $$d_2$$. Một đường thẳng thay đổi, nhưng luôn đi qua $$P$$, lần lượt cắt $$d_1, d_2$$ tại $$A, B$$. Gọi $$H, K$$ lần lượt là hình chiếu vuông góc của $$A$$ trên $$d_2$$, của $$B$$ trên $$d_1$$. Chứng minh rằng, $$HK$$ đi qua một điểm cố định.

**Lời giải** *(của người chấm bài).*

Gọi $$d$$ là đường thẳng thay đổi, luôn đi qua $$P$$ và cắt các đường thẳng $$d_1, d_2$$ tại hai điểm phân biệt $$A, B$$ ($$A \in d_1$$ và $$B \in d_2$$).

Gọi $$F, E$$ lần lượt là chân đường vuông góc hạ từ $$P$$ xuống $$d_1, d_2$$. Vì $$d_1$$ và $$d_2$$ là hai đường thẳng cố định, và $$P$$ là điểm cố định, nên $$E, F$$ là các điểm cố định.

Xét hai trường hợp sau:

- *Trường hợp 1:* $$d_1$$ và $$d_2$$ vuông góc với nhau.

Trong trường hợp này, khi $$d$$ thay đổi, hai điểm $$H$$ và $$K$$ luôn trùng nhau tại giao điểm của $$d_1$$ và $$d_2$$. Do $$d_1$$ và $$d_2$$ là hai đường thẳng cố định nên giao điểm của chúng là một điểm cố định. Vì thế, với việc coi đường thẳng $$HK$$ là một đường thẳng tùy ý đi qua hai điểm trùng nhau $$H, K$$, ta có điều phải chứng minh theo yêu cầu đề bài.

- *Trường hợp 2:* $$d_1$$ và $$d_2$$ không vuông góc với nhau.

Trong trường hợp này, khi $$d$$ thay đổi, $$H$$ và $$K$$ luôn là hai điểm phân biệt, và không có điểm nào trùng với giao điểm của $$d_1$$ và $$d_2$$.

Xảy ra ba trường hợp sau đối với vị trí của đường thẳng $$d$$.

$$\diamond$$ *Trường hợp 2.1:* $$d$$ vuông góc với $$d_1$$.

Vì $$d \perp d_1$$ nên $$A$$ và $$K$$ cùng trùng với $$F$$; do đó, $$KH \perp d_1$$. Suy ra, $$KH \parallel PE$$. (1)

Vì $$d \perp d_1$$, và $$d_1$$ không song song với $$d_2$$, nên $$d$$ không vuông góc với $$d_2$$; vì thế, $$H, E, B$$ là ba điểm đôi một phân biệt.

![Trường hợp 2.1](/public/pi/tap4-so12/figures/fig24-p433-h1.svg)

Gọi $$I$$ là trung điểm của $$FE$$; và gọi $$Q$$ là giao điểm của hai đường thẳng $$PI$$ và $$KH$$.

Từ $$(1)$$, với lưu ý $$F \equiv K$$, theo định lý Thales, ta có:

$$\frac{FQ}{PE} = \frac{IE}{IF};$$

suy ra, $$FQ = PE$$ (do $$IE = IF$$). Mà $$FQ \parallel PE$$ (do $$F, Q \in KH$$), nên tứ giác $$EPFQ$$ là hình bình hành; suy ra, $$IP = IQ$$ (do $$I$$ là trung điểm của $$FE$$). Điều này cho thấy, $$HK$$ đi qua điểm đối xứng với $$P$$ qua trung điểm của $$FE$$.

$$\diamond$$ *Trường hợp 2.2:* $$d$$ vuông góc với $$d_2$$.

Vì $$d \perp d_2$$ nên $$B$$ và $$H$$ cùng trùng với $$E$$; do đó, $$HK \perp d_1$$. Suy ra, $$HK \parallel PF$$.

Vì $$d \perp d_2$$, và $$d_2$$ không song song với $$d_1$$, nên $$d$$ không vuông góc với $$d_1$$; vì thế, $$K, F, A$$ là ba điểm đôi một phân biệt.

![Trường hợp 2.2](/public/pi/tap4-so12/figures/fig25-p433-h2.svg)

Tiếp theo, bằng cách hoàn toàn tương tự như ở trường hợp 2.1, ta cũng chứng minh được rằng, $$HK$$ đi qua điểm đối xứng với $$P$$ qua trung điểm của $$FE$$.

$$\diamond$$ *Trường hợp 2.3:* $$d$$ không vuông góc với $$d_1, d_2$$.

Trong trường hợp này, căn cứ việc xét hai trường hợp 2.1, 2.2, ta có $$(K, F, A)$$ và $$(H, E, B)$$ là các bộ ba điểm đôi một phân biệt.

![Trường hợp 2.3](/public/pi/tap4-so12/figures/fig26-p433-h3.svg)

Qua $$F$$, kẻ đường thẳng vuông góc với $$d_2$$. Do $$F \not\equiv A$$ nên đường thẳng này cắt $$KH$$ tại một điểm khác $$H$$; gọi giao điểm là $$L$$.

Vì $$K, F, A$$ là ba điểm đôi một phân biệt, và $$E \not\equiv H$$, nên:

– từ $$FL \perp d_2$$, $$AH \perp d_2$$, suy ra $$FL \parallel AH$$; (2)

– từ $$PE \perp d_2$$, $$AH \perp d_2$$, suy ra $$PE \parallel AH$$; (3)

– từ $$PF \perp d_1$$, $$BK \perp d_1$$, suy ra $$PF \parallel BK$$.

Vì thế, với lưu ý $$E \not\equiv B$$ theo định lý Thales, ta có:

$$\frac{KL}{LH} = \frac{KF}{FA} = \frac{PB}{PA} = \frac{EB}{EH};$$

suy ra, $$EL \parallel BK$$ (theo định lý Thales đảo). Do đó, $$EL \perp d_1$$; và vì thế, $$EL \parallel PF$$. (4)

Từ $$(2)$$ và $$(3)$$ suy ra, $$FL \parallel PE$$. (5)

Từ $$(4)$$ và $$(5)$$ suy ra, tứ giác $$EPFL$$ là hình bình hành. Do đó, $$L$$ đối xứng với $$P$$ qua trung điểm của $$FE$$. Điều này chứng tỏ, $$HK$$ đi qua điểm đối xứng với $$P$$ qua trung điểm của $$FE$$.

Tóm lại, kết quả xét các trường hợp 2.1, 2.2 và 2.3 cho thấy, khi đường thẳng $$d$$ di động, đường thẳng $$HK$$ luôn đi qua điểm đối xứng với $$P$$ qua trung điểm của $$FE$$. Vì $$P, F, E$$ là các điểm cố định nên “điểm đối xứng” vừa nêu cũng là một điểm cố định. Do vậy, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Từ lời giải trên, có thể thấy, việc xét các vị trí đặc biệt của đường thẳng di động (các trường hợp 2.1, 2.2) là một gợi ý mạnh cho việc xét các vị trí không đặc biệt của đường thẳng đó (trường hợp 2.3).

2. Một bạn đọc có nhận xét đúng rằng, nhằm tránh việc phải hiểu “suy rộng” về đường thẳng $$HK$$, cần bổ sung vào bài ra giả thiết “các đường thẳng $$d_1, d_2$$ không vuông góc với nhau”; đồng thời, để đảm bảo tính chuẩn xác của điều phải chứng minh, trong phát biểu của bài ra nên nêu rõ $$A, B$$ là hai điểm phân biệt.

3. Tòa soạn đã nhận được bốn lời giải cho bài ra, từ bạn đọc. Rất tiếc rằng, dù đã không tính việc xét trường hợp hai đường thẳng $$d_1, d_2$$ vuông góc với nhau, tất cả bốn lời giải đó vẫn là các lời giải chưa đúng, do các lập luận của người giải bài chỉ đúng cho trường hợp đường thẳng di động không vuông góc với $$d_1, d_2$$.

*Đào Mạnh Thắng – Nguyễn Khắc Minh*

---

**P434.** *(Mức B)* Cho ba số dương $$a, b, c$$, và cho $$(x, y, z)$$ là một hoán vị của $$a, b, c$$. Chứng minh rằng

$$\frac{x^3}{a(b^2 + c^2)} + \frac{y^3}{b(c^2 + a^2)} + \frac{z^3}{c(a^2 + b^2)} \ge \frac{3}{2}.$$

*(Một cách sắp xếp ba số $$a, b, c$$ theo một thứ tự nào đó được gọi là một hoán vị của ba số ấy. Chẳng hạn, $$(a, b, c)$$ là một hoán vị của ba số $$a, b, c$$; hay, $$(b, a, c)$$ cũng là một hoán vị của ba số $$a, b, c$$; ...)*

**Lời giải** *(dựa theo lời giải của tác giả bài toán).*

Áp dụng bất đẳng thức trung bình cộng – trung bình nhân lần lượt cho các bộ ba số thực dương $$(a^3, b^3, b^3)$$ và $$(a^3, c^3, c^3)$$, ta được:

$$\begin{aligned}
a^3 + b^3 + b^3 &\ge 3\sqrt[3]{a^3 b^3 b^3} = 3ab^2, \\
a^3 + c^3 + c^3 &\ge 3\sqrt[3]{a^3 c^3 c^3} = 3ac^2.
\end{aligned}$$

Cộng hai bất đẳng thức trên, vế theo vế, ta được:

$$2(a^3 + b^3 + c^3) \ge 3a(b^2 + c^2);$$

suy ra

$$a(b^2 + c^2) \le \frac{2}{3}(a^3 + b^3 + c^3).$$

Do đó, với lưu ý $$x > 0$$, ta có

$$\frac{x^3}{a(b^2 + c^2)} \ge \frac{3}{2} \cdot \frac{x^3}{a^3 + b^3 + c^3}. \tag{1}$$

Bằng cách hoàn toàn tương tự trên, ta cũng chứng minh được:

$$\begin{aligned}
\frac{y^3}{b(c^2 + a^2)} &\ge \frac{3}{2} \cdot \frac{y^3}{a^3 + b^3 + c^3}, \tag{2} \\
\frac{z^3}{c(a^2 + b^2)} &\ge \frac{3}{2} \cdot \frac{z^3}{a^3 + b^3 + c^3}. \tag{3}
\end{aligned}$$

Cộng ba bất đẳng thức $$(1)$$, $$(2)$$ và $$(3)$$, vế theo vế, ta được:

$$\frac{x^3}{a(b^2 + c^2)} + \frac{y^3}{b(c^2 + a^2)} + \frac{z^3}{c(a^2 + b^2)} \ge \frac{3}{2} \cdot \frac{x^3 + y^3 + z^3}{a^3 + b^3 + c^3}. \tag{4}$$

Vì $$(x, y, z)$$ là một hoán vị của $$a, b, c$$ nên

$$x^3 + y^3 + z^3 = a^3 + b^3 + c^3.$$

Do đó, từ $$(4)$$, ta được:

$$\frac{x^3}{a(b^2 + c^2)} + \frac{y^3}{b(c^2 + a^2)} + \frac{z^3}{c(a^2 + b^2)} \ge \frac{3}{2}.$$

Bất đẳng thức của bài ra được chứng minh.

Dễ thấy, đẳng thức xảy ra khi và chỉ khi $$a = b = c$$.

**Bình luận và Nhận xét**

1. Ngoài cách nêu trên, ta còn có thể chứng minh bất đẳng thức của bài ra bằng các cách khác; chẳng hạn như, sử dụng bất đẳng thức Cauchy – Schwarz, ...

2. Mặc dù bài đã ra là một bài toán đơn giản, Tòa soạn cũng chỉ nhận được ba lời giải, từ bạn đọc; và cả ba lời giải đó đều là lời giải đúng.

*Võ Quốc Bá Cẩn*

---

**P435.** *(Mức B)* Tìm tất cả các bộ ba số nguyên dương $$(a, b, c)$$ thỏa mãn:

$$\begin{aligned}
a &= \text{ƯCLN}(b^2 + 1, c^2 + 1), \\
b &= \text{ƯCLN}(c^2 + 1, a^2 + 1), \\
\text{và} \quad c &= \text{ƯCLN}(a^2 + 1, b^2 + 1).
\end{aligned}$$

**Lời giải** *(phỏng theo cách giải của bạn Đỗ Trần Minh Anh, lớp 12A1 Toán, trường THPT chuyên Khoa học tự nhiên, ĐHKHTN – ĐHQG Hà Nội).*

- Giả sử $$(a, b, c)$$ là bộ ba số nguyên dương thỏa mãn yêu cầu đề bài; nghĩa là, ta có:

$$\begin{aligned}
a &= \text{ƯCLN}(b^2 + 1, c^2 + 1), \\
b &= \text{ƯCLN}(c^2 + 1, a^2 + 1), \tag{1} \\
c &= \text{ƯCLN}(a^2 + 1, b^2 + 1). \tag{2}
\end{aligned}$$

Dễ thấy, $$\text{ƯCLN}(a, b) = 1$$.

Thật vậy, đặt $$\text{ƯCLN}(a, b) = d$$, ta có $$d$$ là ước của $$a^2 + 1$$ (do $$b$$ là ước của $$a^2 + 1$$, theo $$(1)$$). Suy ra, $$d$$ là ước dương của $$1$$ (do $$d$$ là ước của $$a$$); vì thế, $$d = 1$$.

Từ đó, do $$a, b, c$$ có vai trò như nhau, ta được:

$$\text{ƯCLN}(a, b) = \text{ƯCLN}(b, c) = \text{ƯCLN}(c, a) = 1. \tag{3}$$

Cũng do $$a, b, c$$ có vai trò như nhau, nên không mất tính tổng quát, giả sử

$$a \le b \le c. \tag{4}$$

Xét hai trường hợp sau:

$$\diamond$$ *Trường hợp 1:* $$a = 1$$.

Khi đó, theo $$(1)$$, ta có:

$$b = \text{ƯCLN}(c^2 + 1, 2);$$

suy ra, $$b \in \{1; 2\}$$. Do đó, theo $$(2)$$:

– Nếu $$b = 1$$ thì $$c = \text{ƯCLN}(2, 2) = 2$$.

– Nếu $$b = 2$$ thì $$c = \text{ƯCLN}(2, 5) = 1$$, là điều vô lý (do phải có $$b \le c$$).

Như thế, trong trường hợp này, ta được:

$$(a, b, c) = (1, 1, 2).$$

$$\diamond$$ *Trường hợp 2:* $$a > 1$$.

Khi đó, từ $$(3)$$, với lưu ý tới $$(4)$$, suy ra

$$c \ge a + 1 \text{ và } b \ge a + 1. \tag{5}$$

Từ $$(1)$$ và $$(2)$$, suy ra, $$b$$ và $$c$$ cùng là ước của $$a^2 + 1$$. Mà $$b, c$$ nguyên tố cùng nhau (theo $$(3)$$), nên $$bc$$ cũng là ước của $$a^2 + 1$$. Vì thế, với lưu ý tới $$(5)$$, ta có:

$$a^2 + 1 \ge bc \ge (a + 1)^2 > a^2 + 1,$$

là điều vô lý.

Tóm lại, từ kết quả xét hai trường hợp nêu trên, ta được, nếu $$(a, b, c)$$ là bộ ba số nguyên dương thỏa mãn yêu cầu đề bài, và $$a \le b \le c$$, thì

$$(a, b, c) = (1, 1, 2).$$

Từ đây, do vai trò bình đẳng của $$a, b, c$$, suy ra, nếu bộ ba số nguyên dương $$(a, b, c)$$ thỏa mãn yêu cầu đề bài thì bộ ba số đó là một hoán vị của ba số $$1, 1, 2$$.

- Ngược lại, bằng cách kiểm tra trực tiếp, dễ thấy, tất cả các hoán vị của ba số $$1, 1, 2$$ đều thỏa mãn yêu cầu đề bài.

- Vậy, tất cả các hoán vị của ba số $$1, 1, 2$$ là tất cả các bộ ba số nguyên dương cần tìm.

**Bình luận và Nhận xét**

1. Theo đánh giá chủ quan của người chấm bài, bài đã ra là một bài toán đơn giản, nhằm giúp các bạn học sinh cấp THCS ôn tập các tính chất cơ bản của phép chia hết.

2. Tòa soạn đã nhận được bốn lời giải cho bài đã ra, và rất tiếc, trong bốn lời giải này, có một lời giải sai, do người giải bài đã khẳng định $$(1, 1, 1)$$ là một bộ ba số nguyên dương thỏa mãn yêu cầu đề bài.

*Lưu Thị Thanh Hà*

---

**P436.** *(Mức B)* Có $$60$$ học sinh tham gia kỳ thi học sinh giỏi Toán ở một trường cấp 2. Biết rằng, số điểm của mỗi học sinh là một số nguyên thuộc đoạn $$[0; 10]$$. Ký hiệu $$a_1, a_2, \dots, a_{60}$$ là số điểm của $$60$$ học sinh dự thi. Với mỗi $$k = 0, 1, 2, \dots, 10$$, gọi $$b_k$$ là số học sinh có điểm thi lớn hơn hoặc bằng $$k$$. Chứng minh rằng

$$a_1 + a_2 + \dots + a_{60} = b_1 + b_2 + \dots + b_{10}.$$

**Lời giải** *(dựa theo đa số lời giải Tòa soạn nhận được).*

Với mỗi $$k = 0, 1, 2, \dots, 10$$, gọi $$c_k$$ là số học sinh có điểm thi bằng $$k$$.

Đặt $$b_{11} = 0$$. Khi đó, từ định nghĩa của các số $$b_k$$, $$k = 0, 1, 2, \dots, 11$$, ta có:

$$c_k = b_k - b_{k+1},$$

với mọi $$k = 0, 1, 2, \dots, 10$$.

Vì thế, gọi $$S$$ là tổng điểm thi của tất cả $$60$$ học sinh dự thi, ta có:

$$\begin{aligned}
a_1 + a_2 + \dots + a_{60} &= S \\
&= 0 \cdot c_0 + 1 \cdot c_1 + 2 \cdot c_2 + \dots + 9 \cdot c_9 + 10 \cdot c_{10} \\
&= 1 \cdot c_1 + 2 \cdot c_2 + \dots + 9 \cdot c_9 + 10 \cdot c_{10} \\
&= 1 \cdot (b_1 - b_2) + 2 \cdot (b_2 - b_3) + \dots + 9 \cdot (b_9 - b_{10}) + 10 \cdot (b_{10} - b_{11}) \\
&= b_1 + b_2 + \dots + b_{10}.
\end{aligned}$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Các bạn đọc đã biết khái niệm ánh xạ có thể thấy, bài đã ra là một tình huống cụ thể của bài toán khái quát sau:

**Bài toán khái quát.** *Cho các số nguyên dương $$m$$ và $$n$$. Cho tập hợp $$X$$ có $$n$$ phần tử:*

$$X = \{x_1, x_2, \dots, x_n\}.$$

*Ký hiệu $$Y$$ là tập hợp $$m + 1$$ số tự nhiên đầu tiên. Cho $$f$$ là một ánh xạ từ $$X$$ đến $$Y$$. Với mỗi $$k = 0, 1, 2, \dots, m$$, gọi $$s_k$$ là số phần tử thuộc $$X$$, mà ảnh của mỗi phần tử ấy qua $$f$$ là một số lớn hơn hoặc bằng $$k$$. Chứng minh rằng*

$$f(x_1) + f(x_2) + \dots + f(x_n) = s_1 + s_2 + \dots + s_m.$$

*($$f(x_i)$$ ký hiệu ảnh của phần tử $$x_i$$ qua ánh xạ $$f$$.)*

2. Với bài toán khái quát nêu trên, ngoài cách giải đã trình bày trên đây, ta còn có thể giải bằng phương pháp quy nạp theo $$n$$.

3. Tòa soạn đã nhận được bảy lời giải của bạn đọc cho bài đã ra, và cả bảy lời giải này đều là lời giải đúng.

*Nguyễn Khắc Minh*

---

**P437.** *(Mức A)* Giải hệ phương trình

$$\begin{cases}
2x = y^3 + y^2 \\
2y = z^3 + z^2 \\
2z = x^3 + x^2.
\end{cases}$$

**Lời giải** *(dựa theo cách giải của các bạn: Nguyễn Huy Hoàng, lớp 11T, trường THPT chuyên Lê Quý Đôn, Bình Định; Nguyễn Thiên Lý, lớp 11T1, trường THPT chuyên Nguyễn Quang Diêu, Đồng Tháp).*

Ký hiệu (I) là hệ phương trình đã cho.

Điều kiện xác định của hệ (I): $$x, y, z \in \mathbb{R}$$.

Với điều kiện đó, ta có:

$$\text{(I)} \iff \begin{cases}
2x + 2y = f(y) \\
2y + 2z = f(z) \\
2z + 2x = f(x)
\end{cases} \tag{II}$$

trong đó, $$f$$ là hàm số xác định trên $$\mathbb{R}$$ và

$$f(t) = t^3 + t^2 + 2t, \text{ với mọi } t \in \mathbb{R}.$$

Giả sử $$(x, y, z)$$ là một nghiệm của hệ (I). Khi đó, hiển nhiên, $$(x, y, z)$$ cũng là một nghiệm của hệ (II).

Do hệ (II) đối xứng đối với với hoán vị vòng quanh của $$x, y, z$$, nên không mất tính tổng quát, có thể giả sử $$x = \max\{x, y, z\}$$. Khi đó, $$x \ge y$$ và $$x \ge z$$.

Xét hàm số $$f$$. Ta có:

$$f'(t) = 3t^2 + 2t + 2 > 0, \text{ với mọi } t \in \mathbb{R}.$$

Do đó, hàm số $$f$$ đồng biến trên $$\mathbb{R}$$. Vì thế, với lưu ý tới các phương trình của hệ (II), ta có:

$$\begin{aligned}
x \ge y &\implies f(x) \ge f(y) \\
&\implies 2z + 2x \ge 2x + 2y \implies z \ge y \\
&\implies f(z) \ge f(y) \implies 2y + 2z \ge 2x + 2y \\
&\implies z \ge x.
\end{aligned} \tag{1}$$

Từ $$(1)$$ và $$x \ge z$$, suy ra, $$x = z$$.

Thế $$z = x$$ vào phương trình thứ hai của hệ (II), ta được:

$$2y + 2x = f(x). \tag{2}$$

Từ $$(2)$$ và phương trình thứ nhất của hệ (II), suy ra, $$f(x) = f(y)$$; do đó, $$x = y$$ (vì $$f$$ đồng biến trên $$\mathbb{R}$$). Vì thế, $$x = y = z$$.

Thế $$z = x$$ vào phương trình thứ ba của hệ (II), ta được $$4x = f(x)$$, hay

$$4x = x^3 + x^2 + 2x. \tag{3}$$

Ta có:

$$(3) \iff x(x + 2)(x - 1) = 0 \iff \left[ \begin{array}{l} x = -2 \\ x = 0 \\ x = 1. \end{array} \right.$$

Như thế, nếu $$(x, y, z)$$ là nghiệm của hệ phương trình đã cho, thì

$$(x, y, z) \in T = \{(-2, -2, -2); (0, 0, 0); (1, 1, 1)\}.$$

Ngược lại, bằng cách kiểm tra trực tiếp, dễ thấy, tất cả các bộ số thuộc $$T$$ đều là nghiệm của hệ phương trình đã cho. Vì thế, $$T$$ là tập nghiệm của hệ phương trình đó.

**Bình luận và Nhận xét**

Tòa soạn đã nhận được $$10$$ lời giải của bạn đọc cho bài đã ra. Trong các lời giải đó, có hai lời giải sai, do người giải bài đã ngộ nhận về tính đối xứng của hệ phương trình đã cho. Lưu ý rằng, hệ phương trình đó chỉ đối xứng đối với các hoán vị vòng quanh của $$x, y, z$$; và vì thế, $$x, y, z$$ không có vai trò bình đẳng trong hệ phương trình.

*Hà Thanh*

---

**P438.** *(Mức A)* Cho tam giác $$ABC$$ (với $$AB < AC$$) có đường tròn nội tiếp $$(I)$$ tiếp xúc với $$BC, CA, AB$$ tương ứng tại $$D, E, F$$. $$K$$ là hình chiếu vuông góc của $$B$$ trên $$DE$$; $$L$$ là hình chiếu vuông góc của $$C$$ trên $$DF$$. $$M, N$$, theo thứ tự, là trung điểm của $$DF, DE$$. Gọi $$P$$ là trung điểm của $$EF$$. Lấy điểm $$Q$$, khác $$D$$, nằm trên $$(I)$$, sao cho $$\widehat{PQD} = 90^\circ$$. Chứng minh rằng, $$MN, KL$$ và $$QD$$ đồng quy.

![Hình minh họa bài P438](/public/pi/tap4-so12/figures/fig27-p438.svg)

**Lời giải** *(dựa theo lời giải của tác giả bài toán).*

Do $$BD, BF$$ tiếp xúc với $$(I)$$ tại $$D, F$$, và $$M$$ là trung điểm của $$DF$$, nên $$B, M, I$$ thẳng hàng, và $$BI \perp DF$$ tại $$M$$, hay $$\widehat{BMD} = 90^\circ$$. Do đó, $$BMDK$$ là tứ giác nội tiếp.

Một cách tương tự, ta cũng có $$CN \perp DE$$, và do đó, $$CNDL$$ là tứ giác nội tiếp.

Từ đó, với lưu ý $$BK \parallel CN$$ (vì cùng vuông góc với $$DE$$), ta có:

$$\widehat{KML} = \widehat{KMD} = \widehat{KBD} = \widehat{NCD} = \widehat{NLD} = \widehat{NLM}.$$

Suy ra, $$MK \parallel NL$$; do đó, tứ giác $$MKLN$$ là hình thang, có hai đáy là $$MK$$ và $$NL$$.

Gọi $$X$$ là giao điểm khác $$Q$$ của đường thẳng $$PQ$$ và $$(I)$$.

Do $$\widehat{XQD} = \widehat{PQD} = 90^\circ$$ nên $$XD$$ là đường kính của đường tròn $$(I)$$. Suy ra

$$XF \perp DL \text{ và } XE \perp DN. \tag{1}$$

Vì $$CNDL$$ và $$XFDE$$ là các tứ giác nội tiếp, nên với lưu ý $$XD \perp BC$$, ta có:

$$\widehat{FLN} = \widehat{DLN} = \widehat{DCN} = \widehat{XDE} = \widehat{XFE} = 90^\circ - \widehat{EFL}.$$

Suy ra, $$\widehat{FLN} + \widehat{EFL} = 90^\circ$$; do đó,

$$LN \perp FE. \tag{2}$$

$$(1)$$ và $$(2)$$ cho thấy, $$XFE$$ và $$DLN$$ là hai tam giác có các cạnh tương ứng vuông góc. Do đó, chúng là ảnh của nhau qua một phép vị tự quay theo góc $$90^\circ$$. Vì thế, trung tuyến $$XP$$ của tam giác $$XFE$$ vuông góc với trung tuyến kẻ từ $$D$$ của tam giác $$DLN$$. Mà $$XP \perp QD$$, nên suy ra, $$QD$$ đi qua trung điểm của $$LN$$. (3)

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được trung tuyến $$XP$$ của tam giác $$XFE$$ vuông góc với trung tuyến kẻ từ $$D$$ của tam giác $$DMK$$. Từ đây, do $$XP \perp QD$$, suy ra, $$QD$$ đi qua trung điểm của $$MK$$. (4)

Do $$NL$$ và $$MK$$ là hai đáy của hình thang $$MKLN$$ (theo chứng minh trên) nên từ $$(3)$$ và $$(4)$$ suy ra, $$QD$$ đi qua giao điểm của $$MN$$ và $$KL$$; vì thế, $$QD, MN$$ và $$KL$$ là ba đường thẳng đồng quy. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tòa soạn đã nhận được $$10$$ lời giải cho bài toán, từ bạn đọc. Trong số này, có hai lời giải không đúng. Trong hai lời giải đó, có một lời giải không đúng do người giải bài đã sử dụng sai góc định hướng; lời giải còn lại không đúng, do người giải bài đã sử dụng sai đơn vị đo của các góc.

*Hạ Vũ Anh*

---

**P439.** *(Mức A)* Cho hai số nguyên dương $$s$$ và $$t$$. Chứng minh rằng, tồn tại số nguyên dương $$n$$ và $$n$$ số nguyên dương $$a_1, a_2, \dots, a_n$$, sao cho $$a_1 + a_2 + \dots + a_n$$ là lũy thừa bậc $$s$$ của một hợp số, và $$\phi(a_1) + \phi(a_2) + \dots + \phi(a_n)$$ là lũy thừa bậc $$t$$ của một số nguyên tố.

*(Ở đây, $$\phi(x)$$ ký hiệu số các số nguyên dương không vượt quá số nguyên dương $$x$$, và nguyên tố cùng nhau với $$x$$.)*

**Lời giải** *(phỏng theo cách giải của tác giả bài toán).*

Trước hết, nhắc lại rằng, mỗi số nguyên dương $$n$$ đều có biểu diễn duy nhất trong hệ cơ số $$2$$. Nói một cách khác, mỗi số nguyên dương $$n$$ đều được biểu diễn một cách duy nhất dưới dạng:

$$n = a_k 2^k + a_{k-1} 2^{k-1} + \dots + a_1 2^1 + a_0,$$

trong đó, $$k$$ là số nguyên dương, $$a_i \in \{0; 1\}$$ với mọi $$i = 0, 1, \dots, k$$, và $$a_k \neq 0$$.

Một hệ quả hiển nhiên của kết quả trên là kết quả sau:

**Bổ đề.** *Với mỗi số nguyên dương $$n$$, tồn tại duy nhất số nguyên dương $$m$$ và duy nhất bộ $$m$$ số tự nhiên $$(k_1, k_2, \dots, k_m)$$, với $$k_1 > k_2 > \dots > k_m$$, sao cho*

$$n = 2^{k_1} + 2^{k_2} + \dots + 2^{k_m}.$$

*Trở lại bài toán.*

Xét dãy số $$(x_n)$$, xác định bởi

$$x_n = \frac{\sqrt[s]{3n^t}}{2} - \frac{\sqrt[s]{2n^t}}{2}, \text{ với mọi } n \in \mathbb{N}^*.$$

Dễ thấy, $$\lim_{n \to +\infty} x_n = +\infty$$. Vì thế, do có vô hạn số nguyên tố, nên tồn tại số nguyên tố $$p$$ sao cho $$x_p > 2$$, tức

$$\frac{\sqrt[s]{3p^t}}{2} - \frac{\sqrt[s]{2p^t}}{2} > 2.$$

Do đó, tồn tại số nguyên $$x \ge 2$$, sao cho

$$\frac{\sqrt[s]{2p^t}}{2} < x < \frac{\sqrt[s]{3p^t}}{2}$$

hay

$$2p^t < (2x)^s < 3p^t.$$

Đặt

$$a = 3p^t - (2x)^s \text{ và } b = \frac{(2x)^s - 2p^t}{2};$$

ta có, $$a$$ và $$b$$ là các số nguyên dương thỏa mãn:

$$2a + 6b = (2x)^s \text{ và } a + 2b = p^t.$$

Theo Bổ đề trên, tồn tại các số nguyên dương $$h, k$$ và các bộ số tự nhiên $$(q_1, q_2, \dots, q_h)$$, $$(r_1, r_2, \dots, r_k)$$, với

$$\begin{aligned}
q_1 > q_2 > \dots > q_h &\ge 1, \\
\text{và} \quad r_1 > r_2 > \dots > r_k &\ge 1, \text{ sao cho} \\
2a &= 2^{q_1} + 2^{q_2} + \dots + 2^{q_h}, \\
2b &= 2^{r_1} + 2^{r_2} + \dots + 2^{r_k}.
\end{aligned}$$

Với mỗi $$i = 1, 2, \dots, h$$, đặt $$a_i = 2^{q_i}$$; và với mỗi $$j = 1, 2, \dots, k$$, đặt $$a_{h+j} = 3 \cdot 2^{r_j}$$. Khi đó, đặt $$n = h + k$$, ta có:

$$\begin{aligned}
a_1 + a_2 + \dots + a_n &= 2a + 6b = (2x)^s, \\
\phi(a_1) + \phi(a_2) + \dots + \phi(a_n) &= 2^{q_1 - 1} + \dots + 2^{q_h - 1} + 2 \cdot 2^{r_1 - 1} + \dots + 2 \cdot 2^{r_k - 1} \\
&= a + 2b = p^t.
\end{aligned}$$

Vì $$2x$$ là hợp số (do $$x \ge 2$$) và $$p$$ là số nguyên tố nên ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Ngoài cách sử dụng biểu diễn nhị phân của một số nguyên dương, ta còn có thể chứng minh sự tồn tại của số nguyên dương $$m$$ và bộ $$m$$ số tự nhiên $$(k_1, k_2, \dots, k_m)$$, được nói tới ở Bổ đề trong lời giải trên, bằng phương pháp quy nạp theo $$n$$, như sau:

*“Với $$n = 1, 2$$, do $$1 = 2^0$$, $$2 = 2^1$$, nên ta có điều cần chứng minh.*

*Giả sử, điều cần chứng minh đã đúng với mọi số nguyên dương nhỏ hơn $$n$$, với $$n$$ là số nguyên dương lớn hơn $$2$$, ta sẽ chứng minh điều đó cũng đúng với $$n$$.*

*Thật vậy, gọi $$k_1$$ là số nguyên dương lớn nhất, sao cho $$2^{k_1} \le n$$.*

*Nếu $$2^{k_1} = n$$ thì ta có điều cần chứng minh.*

*Nếu $$2^{k_1} < n$$ thì $$n - 2^{k_1}$$ là số nguyên dương nhỏ hơn $$n$$. Vì thế, theo giả thiết quy nạp, tồn tại bộ số tự nhiên $$(k_2, \dots, k_m)$$, với $$k_2 > k_3 > \dots > k_m$$, sao cho*

$$n - 2^{k_1} = 2^{k_2} + 2^{k_3} + \dots + 2^{k_m}.$$

*Do đó, $$n = 2^{k_1} + 2^{k_2} + 2^{k_3} + \dots + 2^{k_m}$$.*

*Hơn nữa, từ tính lớn nhất của $$k_1$$, suy ra, $$n < 2^{k_1 + 1}$$. Vì thế, nếu $$k_1 \le k_2$$ thì*

$$n \ge 2^{k_1} + 2^{k_1} = 2^{k_1 + 1} > n,$$

*là điều vô lý. Do vậy, ta có $$k_1 > k_2 > \dots > k_m$$.*

*Theo nguyên lý quy nạp, ta có điều cần chứng minh.”*

2. Người ta đã chứng minh được rằng, với $$b$$ là một số nguyên dương tùy ý lớn hơn $$1$$, mỗi số nguyên dương $$n$$ đều có thể được biểu diễn một cách duy nhất dưới dạng:

$$n = a_k b^k + a_{k-1} b^{k-1} + \dots + a_1 b^1 + a_0, \tag{*}$$

trong đó, $$k$$ là số nguyên dương, $$a_i, i = 0, 1, \dots, k$$, là các số nguyên thỏa mãn $$0 \le a_i \le b - 1$$ và $$a_k \neq 0$$.

Bạn đọc có thể tìm thấy chứng minh của kết quả nêu trên trong bất kỳ tài liệu chuyên khảo nào về Số học, dành cho học sinh phổ thông chuyên toán; chẳng hạn, trong cuốn *“Số học (Chuyên đề bồi dưỡng học sinh giỏi toán trung học phổ thông)”* của tác giả Hà Huy Khoái, do NXBGD xuất bản và phát hành.

Biểu diễn $$(*)$$ được gọi là *biểu diễn của số nguyên dương $$n$$ trong hệ cơ số $$b$$*.

3. Một trong những điều gây khó khăn cho việc giải bài đã ra là sự có mặt của hàm Euler trong kết luận của bài toán. Do ta chỉ có thể dễ dàng xác định giá trị của hàm Euler tại các lũy thừa của số nguyên tố, nên theo quan điểm của người chấm bài này, việc tìm đến các số $$a_i$$ ở lời giải trên là hoàn toàn tự nhiên. Với định hướng như thế, hai ràng buộc trong kết luận của bài toán được chuyển thành điều kiện có nghiệm nguyên dương của một hệ phương trình bậc nhất hai ẩn.

4. Có thể có một suy nghĩ tự nhiên, khi tiếp cận bài toán, là: chọn $$a_1, a_2, \dots, a_n$$ là các số bằng nhau. Tuy nhiên, có thể dễ dàng chứng minh được rằng, định hướng đó chỉ khả thi khi $$s$$ và $$t$$ là hai số nguyên tố cùng nhau.

5. Các bài toán, với yêu cầu xây dựng một cấu trúc thỏa mãn các điều kiện cho trước, luôn là những bài toán gây khó khăn cho các bạn học sinh. Phải chăng vì thế mà đến thời điểm bản thảo lên trang, Tòa soạn vẫn chưa nhận được một lời giải nào cho bài đã ra, từ bạn đọc.

*Hà Duy Hưng*

---

**P440.** *(Mức A)* Cho $$2020$$ điểm, gồm $$4$$ điểm là $$4$$ đỉnh của một hình vuông, và $$2016$$ điểm nằm bên trong hình vuông đó, sao cho không có ba điểm nào thẳng hàng. Tìm số nguyên dương $$k$$ nhỏ nhất, sao cho với mọi cách chia hình vuông thành các tam giác, bằng cách nối các đoạn thẳng, đôi một không cắt nhau tại điểm trong của mỗi đoạn, giữa các điểm đã cho, ta luôn có thể dùng $$k$$ màu để tô màu các tam giác, đảm bảo mỗi tam giác được tô bởi một màu, và hai tam giác có cạnh chung có màu khác nhau.

**Lời giải** *(phỏng theo cách giải của Đáp án, do Ban biên tập cung cấp).*

Lần lượt, theo chiều kim đồng hồ, ký hiệu bốn đỉnh của hình vuông bởi $$A, B, C, D$$; và ký hiệu $$2016$$ điểm nằm trong hình vuông đó bởi $$A_1, A_2, \dots, A_{2016}$$.

- Xét cách chia hình vuông $$ABCD$$ thành các tam giác, thỏa mãn yêu cầu đề bài, dưới đây:

Nối $$B$$ với $$D$$; khi đó, hình vuông $$ABCD$$ được chia thành hai tam giác, $$ABD$$ và $$DBC$$; và mỗi điểm trong số $$2016$$ điểm $$A_1, A_2, \dots, A_{2016}$$ nằm trong đúng một tam giác trong hai tam giác ấy (do trong $$2020$$ điểm đã cho không có ba điểm nào thẳng hàng).

Xét điểm $$A_1$$. Không mất tổng quát, giả sử $$A_1$$ nằm trong tam giác $$ABD$$. Nối $$A_1$$ với ba điểm $$A, B, D$$. Khi đó, hình vuông $$ABCD$$ được chia thành bốn tam giác, $$ABA_1, AA_1D, DA_1B$$ và $$BCD$$; và mỗi điểm trong số $$2015$$ điểm $$A_2, A_3, \dots, A_{2016}$$ nằm trong đúng một tam giác trong bốn tam giác ấy.

Xét điểm $$A_2$$. Theo trên, $$A_2$$ nằm trong một trong bốn tam giác vừa nêu trên; nối $$A_2$$ với ba đỉnh của tam giác ấy. Khi đó, hình vuông $$ABCD$$ được chia thành sáu tam giác, và mỗi điểm trong số $$2014$$ điểm $$A_3, A_4, \dots, A_{2016}$$ nằm trong đúng một tam giác trong sáu tam giác này. (Hình 1 minh họa cho trường hợp $$A_2$$ nằm trong tam giác $$AA_1D$$.)

![Hình 1](/public/pi/tap4-so12/figures/fig28-p440-h1.svg)

*Hình 1.*

Tiếp tục xét như trên, lần lượt, với các điểm $$A_3, A_4, \dots, A_{2016}$$, ta sẽ phân chia được hình vuông $$ABCD$$ thành các tam giác thỏa mãn yêu cầu đề bài; trong các tam giác đó, có đúng ba tam giác có chung đỉnh $$A_{2016}$$ và đôi một có cạnh chung (xem Hình 2).

![Hình 2](/public/pi/tap4-so12/figures/fig29-p440-h2.svg)

*Hình 2.*

Rõ ràng, để tô màu ba tam giác này, đảm bảo đáp ứng yêu cầu đề bài, ta phải dùng ba màu. Do đó, để tô màu tất cả các tam giác của phân chia đang xét, đảm bảo đáp ứng yêu cầu đề bài, ta phải dùng ít nhất ba màu. Vì thế, $$k \ge 3$$.

- Tiếp theo, ta sẽ chứng minh rằng, với mọi cách chia hình vuông $$ABCD$$ thành các tam giác, thỏa mãn yêu cầu đề bài, ta luôn có thể dùng ba màu để tô màu các tam giác đó, đảm bảo đáp ứng yêu cầu đề bài.

Trong phần trình bày dưới đây, ta sẽ gọi hai tam giác có chung cạnh là hai tam giác *kề nhau*.

Xét một cách phân chia tùy ý hình vuông $$ABCD$$ thành các tam giác, thỏa mãn yêu cầu đề bài.

Điền số vào các tam giác của phân chia đang xét như sau:

– Điền số $$1$$ vào mỗi tam giác có ít nhất một cạnh là cạnh của hình vuông $$ABCD$$ (có tối đa bốn tam giác như vậy);

– Điền số $$2$$ vào mỗi tam giác chưa được điền số và kề với ít nhất một tam giác đã được điền số $$1$$;

...

– Điền số $$i$$ vào mỗi tam giác chưa được điền số và kề với ít nhất một tam giác đã được điền số $$i - 1$$;

...

![Hình 3](/public/pi/tap4-so12/figures/fig30-p440-h3.svg)

*Hình 3.*

Do sau mỗi bước điền số, số tam giác chưa được điền số giảm đi, và do số tam giác cần điền số là hữu hạn, nên việc điền số phải dừng, sau một bước nào đó. Giả sử việc điền số dừng lại ở bước $$m$$; nghĩa là, sau khi điền số $$m$$ vào mỗi tam giác chưa được điền số và kề với ít nhất một tam giác đã được điền số $$m - 1$$, thì không còn tam giác nào chưa được điền số. (Hình 3 minh họa quá trình điền số nêu trên, trong trường hợp số điểm cho là $$9$$, gồm $$4$$ điểm là $$4$$ đỉnh của một hình vuông và $$5$$ điểm còn lại nằm trong hình vuông đó.)

Với mỗi $$i = 1, 2, \dots, m$$, ta gọi lớp gồm tất cả các tam giác được điền số $$i$$ là *lớp $$i$$*.

Từ cách điền số nêu trên suy ra, ta có:

– *Nhận xét 1:* Các tam giác thuộc lớp $$1$$ chỉ kề với các tam giác cùng lớp, hoặc các tam giác thuộc lớp $$2$$. Hơn nữa, do có nhiều nhất hai, và ít nhất một, cạnh là cạnh hình vuông nên mỗi tam giác thuộc lớp $$1$$ sẽ kề với một hoặc hai tam giác khác, trong đó, có ít nhất một tam giác thuộc lớp $$2$$.

– *Nhận xét 2:* Với mỗi $$i = 2, 3, \dots, m - 1$$, các tam giác thuộc lớp $$i$$ có các tính chất sau:

+ Mỗi tam giác kề với ít nhất một tam giác thuộc lớp $$i - 1$$, và ngoài ra, chỉ có thể kề với các tam giác cùng lớp, hoặc các tam giác thuộc lớp $$i + 1$$.

+ Mỗi tam giác chỉ kề với tối đa hai tam giác cùng lớp, hoặc hai tam giác thuộc lớp $$i + 1$$; hơn nữa, nếu kề với hai tam giác cùng lớp thì sẽ không kề với tam giác nào thuộc lớp $$i + 1$$, và nếu kề với hai tam giác thuộc lớp $$i + 1$$ thì sẽ không kề với tam giác nào cùng lớp.

– *Nhận xét 3:* Mỗi tam giác thuộc lớp $$m$$ kề với ít nhất một tam giác thuộc lớp $$m - 1$$, và ngoài ra, chỉ có thể kề với các tam giác cùng lớp. Từ đó, mỗi tam giác thuộc lớp $$m$$ chỉ kề với tối đa hai tam giác cùng lớp.

Từ những điều trên, ta có cách dùng ba màu để tô tất cả các tam giác của phân chia đang xét, đảm bảo đáp ứng yêu cầu đề bài, như sau (trong phần trình bày dưới đây, khi nói tô màu, ta hiểu là dùng ba màu đã cho trước):

– Trước hết, tô màu các tam giác thuộc lớp $$m$$, theo cách: Chọn một tam giác tùy ý thuộc lớp đó, và tô nó bởi màu tùy ý; sau đó, theo chiều kim đồng hồ, lần lượt tô màu các tam giác còn lại trong lớp, sao cho hai tam giác kề nhau có màu khác nhau. Cách tô này khả thi vì các tam giác thuộc lớp $$m - 1$$ chưa có màu, và mỗi tam giác (thuộc lớp $$m$$) chỉ kề với tối đa hai tam giác cùng lớp (theo Nhận xét 3), mà ta có ba lựa chọn màu cho mỗi tam giác.

– Tiếp theo, lần lượt với mỗi $$i = m - 1, m - 2, \dots, 3, 2$$, tô màu các tam giác thuộc lớp $$i$$, theo cách: Chọn một tam giác tùy ý thuộc lớp đó, và tô nó bởi màu khác với màu của các tam giác thuộc lớp $$i + 1$$ kề với nó (nếu có), hoặc bởi màu tùy ý, nếu nó không kề với tam giác nào thuộc lớp $$i + 1$$. Sau đó, theo chiều kim đồng hồ, lần lượt tô màu các tam giác còn lại trong lớp, sao cho mỗi tam giác đều có màu khác với màu của tam giác cùng lớp kề nó (nếu có), và đồng thời, có màu khác với màu của các tam giác thuộc lớp $$i + 1$$ kề nó. Cách tô này khả thi do các tam giác thuộc lớp $$i - 1$$ chưa có màu, do Nhận xét 2, và do ta có ba lựa chọn màu cho mỗi tam giác.

– Cuối cùng, tô màu các tam giác thuộc lớp $$1$$, theo cách: Chọn một tam giác tùy ý thuộc lớp đó, và tô nó bởi màu khác với màu của các tam giác thuộc lớp $$2$$ kề với nó; sau đó, theo chiều kim đồng hồ, lần lượt tô màu các tam giác còn lại trong lớp, sao cho hai tam giác kề nhau có màu khác nhau. Cách tô này khả thi do Nhận xét 1 và do ta có ba lựa chọn màu cho mỗi tam giác.

Rõ ràng, cách tô màu nêu trên đáp ứng yêu cầu đề bài.

- Vậy, số nguyên dương $$k$$ nhỏ nhất cần tìm theo yêu cầu đề bài là: $$k = 3$$.

**Bình luận và Nhận xét**

1. Đối với việc giải bài đã ra, điểm khó là kiểm nghiệm khả năng dùng ba màu để tô các tam giác của một phân chia tùy ý, đáp ứng yêu cầu của bài ra. Thiết nghĩ, một trong những cách vượt qua khó khăn này là xét bài toán khái quát, nhận được từ bài đã ra bằng cách thay $$2020$$ bởi số nguyên $$n \ge 5$$ tùy ý, và đồng thời, thay $$2016$$ bởi $$n - 4$$. Bởi lẽ, việc khái quát đó sẽ giúp bạn có cơ hội “mầy mò” kiểm nghiệm từ các tình huống đơn giản đến các tình huống phức tạp hơn. Theo người chấm bài này, khi “mầy mò” kiểm nghiệm với các giá trị ban đầu của $$n$$ ($$n = 5, 6, 7$$ chẳng hạn), việc “nhìn” ra ý tưởng “bóc lớp các tam giác, từ ngoài vào trong, rồi tô màu các tam giác theo lớp, từ trong ra ngoài” là điều khá tự nhiên.

2. Với việc xét bài toán khái quát như đã nêu ở mục 1 trên đây, có thể có một ý tưởng rất tự nhiên đối với việc tìm cách dùng ba màu để tô các tam giác của một phân chia tùy ý; đó là, tô màu bằng quy nạp theo $$n \ge 5$$. Tuy nhiên, suy xét một chút, bạn sẽ thấy ý tưởng đó không khả thi. Chẳng hạn, hình 4 dưới đây minh họa cho tình huống “tồn tại cách phân chia hình vuông thành các tam giác trong trường hợp $$n = 7$$, mà từ nó, bằng cách bỏ đi một điểm thích hợp (trong số các điểm cho trước, nằm trong hình vuông), không thể nhận được cách phân chia trong trường hợp $$n = 6$$.”

![Hình 4](/public/pi/tap4-so12/figures/fig31-p440-h4.svg)

*Hình 4.*

3. Rất tiếc, cho đến thời điểm bản thảo vào nhà in, Tòa soạn vẫn chưa nhận được một lời giải nào cho bài đã ra, từ bạn đọc.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

**KHỐI THCS**

- Trường Phổ thông Dân lập Archimedes Đông Anh, Hà Nội: *Vũ Khánh Ngọc* (lớp 6C2; P436), *Đinh Mai Phương* (lớp 8C2; P435, P436).
- Trường THCS Thanh Quang, Thanh Hà, Hải Dương: *Phạm Văn Đăng* (lớp 7A; P431).

**KHỐI THPT**

- Trường THPT chuyên Lê Quý Đôn, Bình Định: *Nguyễn Huy Hoàng* (lớp 11T; P431, P432, P435, P436, P437, P438).
- Trường THPT chuyên Quang Trung, Bình Phước: *Đỗ Tiến Hải* (lớp 11A chuyên Toán; P437, P438).
- Trường THPT chuyên Nguyễn Quang Diêu, Đồng Tháp: *Nguyễn Thiên Lý* (lớp 11T1; P437).
- Trường THPT chuyên Nguyễn Huệ, Hà Nội: *Lê Ngọc Tùng* (lớp 10T1; P431, P432, P434, P437).
- Trường THPT chuyên Hưng Yên, Hưng Yên: *Trần Tuấn Bình* (lớp 11 Toán 1; P436, P437, P438).
- Trường THPT chuyên Thăng Long, Lâm Đồng: *Nguyễn Hoàng Mai Anh* (lớp 10 Toán; P431, P432, P436, P437), *Tô Gia Bảo* (lớp 11 Toán; P437, P438), *Nguyễn Phạm Ngọc Dũng* (lớp 12 Toán; P438).
- Trường THPT chuyên Lương Văn Chánh, Phú Yên: *Võ Thanh Tâm* (lớp 11 Toán 1; P434).
- Trường THPT chuyên Hoàng Lê Kha, Tây Ninh: *Nguyễn Tuấn Anh* (lớp 11T; P438).
- Trường THPT chuyên Lam Sơn, Thanh Hóa: *Nguyễn Đại Dương* (lớp 11T2; P431, P436, P438).
- Trường THPT chuyên Khoa học Tự nhiên – ĐHKHTN – ĐHQG Hà Nội: *Đỗ Trần Minh Anh* (lớp 12A1 Toán; P432, P434, P435, P436, P437, P438).
