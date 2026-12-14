---
layout: pi_article
issue_slug: "tap5-so11"
section: "Lịch sử Toán học"
title: "Hệ thức Heron trong cuốn sách Ý trai toán pháp nhất đắc lục"
author: "Đoàn Thị Lệ, Tạ Duy Phượng, Cung Thị Kim Thành, Phan Thị Ánh Tuyết, Mai Văn Thu"
pages: "48-53"
lang: vi
permalink: /pi/tap5-so11/he-thuc-heron-trong-y-trai-toan-phap-nhat-dac-luc/
---

**Đoàn Thị Lệ[^1], Tạ Duy Phượng[^2], Cung Thị Kim Thành[^3], Phan Thị Ánh Tuyết[^4], Mai Văn Thu[^5]**

## 1. Nhập đề

Các bạn học sinh có thể băn khoăn: Tại sao đã có công thức tính diện tích đơn giản, đẹp $$S = \frac{1}{2}ah$$ rồi, lại còn cần công thức Heron

$$S = \sqrt{p(p - a)(p - b)(p - c)} \qquad (1)$$

dài dòng, tính toán phức tạp, làm gì?

Công thức $$S = \frac{1}{2}ah$$ đẹp, ngắn gọn, nhưng khá lý thuyết, vì không phải lúc nào cũng dùng được trong thực tế. Bạn thử tưởng tượng, các nhà đạc điền (đo ruộng đất), dù có máy ngắm cũng khó ngắm và kẻ chính xác được đường cao, đó là chưa kể còn vướng chướng ngại vật (cây cối, đầm lầy,...). Trong khi đó, có thể dùng dây hoặc máy dễ dàng đo được khá chính xác ba cạnh của tam giác và tính diện tích của nó theo công thức Heron, nhất là khi ngày nay máy tính được sử dụng, có thể tính chính xác đến nhiều chữ số.

Đó là một trong những tính chất ưu việt của hệ thức Heron. Ngoài ra, hệ thức Heron còn nhiều ứng dụng khác (trong chứng minh các bất đẳng thức Hình học hoặc lượng giác,...).

## 2. Chứng minh Hệ thức Heron

Heron đã chứng minh hệ thức (1) trong cuốn sách của mình ([2], trang 282–285; xem thêm [1], trang 192–193). Cách chứng minh như sau.

**Cách 1.** Gọi $$I$$ là tâm đường tròn nội tiếp tam giác $$ABC$$, bán kính $$r$$. Đường tròn tâm $$I$$ tiếp xúc với các cạnh $$BC, CA, AB$$ lần lượt tại các điểm $$D, E, F$$ (Hình 1).

Trên $$BC$$ kéo dài lấy điểm $$G$$ sao cho $$CG = AE$$. Khi ấy

$$p = \frac{a + b + c}{2} = \frac{(BD + CD) + (CE + AE) + (BF + AF)}{2} = BD + DC + AE = BD + DC + CG = BG.$$

![Hình 1](/public/pi/tap5-so11/figures/fig42-heron-hinh1.svg)

*Hình 1.*

Diện tích tam giác $$ABC$$ là $$S = p \cdot r = BG \cdot ID$$.

Vẽ $$IH$$ vuông góc với $$BI$$ cắt $$BC$$ ở $$J$$ và cắt đường vuông góc với $$BC$$ ở $$C$$ tại $$H$$.

Vì $$\angle BIH = \angle BCH = 90^\circ$$ nên $$B, I, C, H$$ nằm trên cùng một đường tròn. Như vậy,

$$\angle CHB = 180^\circ - \angle BIC = \frac{\angle B + \angle C}{2} = \frac{180^\circ - A}{2} = 90^\circ - \frac{A}{2} = \angle EIA.$$

Suy ra $$\triangle BCH \sim \triangle AEI$$ (g–g).

Từ đây ta có

$$\frac{BC}{CG} = \frac{BC}{AE} = \frac{CH}{EI} = \frac{CH}{ID}.$$

Vì hai tam giác vuông $$CJH$$ và $$DJI$$ đồng dạng nên ta có $$\frac{CH}{DI} = \frac{CJ}{DJ}$$.

Suy ra $$\frac{BC}{CG} = \frac{CH}{ID} = \frac{CJ}{DJ}$$.

Vậy

$$\frac{BG}{CG} = \frac{BC + CG}{CG} = \frac{BC}{CG} + 1 = \frac{CJ}{DJ} + 1 = \frac{CJ + JD}{JD} = \frac{CD}{JD}.$$

Hai tam giác vuông $$IDJ$$ và $$BDI$$ đồng dạng nên $$\frac{ID}{BD} = \frac{DJ}{DI}$$ hay $$ID^2 = BD \cdot DJ$$. Do đó

$$\frac{BG^2}{BG \cdot CG} = \frac{BG}{CG} = \frac{CD}{DJ} = \frac{BD \cdot CD}{BD \cdot DJ} = \frac{BD \cdot CD}{ID^2}.$$

Vậy

$$S = pr = BG \cdot ID = \sqrt{BG \cdot CG \cdot BD \cdot CD} = \sqrt{p(p - a)(p - b)(p - c)}. \quad \text{(đpcm)}$$

**Cách 2. Sử dụng định lý Pythagoras.**

Trong [3], trang 132–133, có trình bày chứng minh Hệ thức (1) nhờ sử dụng Định lý Pythagoras như sau.

Tam giác $$ABC$$ có ít nhất hai góc nhọn nên tồn tại một đỉnh (thí dụ, đỉnh $$A$$), mà chân đường cao hạ từ đỉnh đó thuộc cạnh đối diện.

![Tam giác ABC với đường cao AH](/public/pi/tap5-so11/figures/fig43-heron-pythagoras.svg)

Ký hiệu $$AH = h_a$$ là đường cao của tam giác $$ABC$$. Đặt $$BH = x$$ ($$0 \le x \le a$$). Ta có

$$HC = BC - BH = a - x.$$

Áp dụng định lý Pythagoras cho các tam giác vuông $$AHB$$ và $$AHC$$ ta có hệ phương trình

$$\begin{cases} h_a^2 + x^2 = c^2 & (1) \\ h_a^2 + (a - x)^2 = b^2 & (2) \end{cases}$$

Lấy (2) trừ (1) theo vế, ta được

$$a^2 - 2ax = b^2 - c^2 \Rightarrow x = \frac{a^2 - b^2 + c^2}{2a}. \qquad (3)$$

Thay (3) vào (1), ta được

$$h_a^2 + \left(\frac{a^2 - b^2 + c^2}{2a}\right)^2 = c^2.$$

Vậy

$$\begin{aligned}
h_a^2 &= \left(c + \frac{a^2 - b^2 + c^2}{2a}\right)\left(c - \frac{a^2 - b^2 + c^2}{2a}\right) \\
&= \frac{2ac + a^2 - b^2 + c^2}{2a} \cdot \frac{2ac - a^2 + b^2 - c^2}{2a} \\
&= \frac{(a + c)^2 - b^2}{2a} \cdot \frac{b^2 - (a - c)^2}{2a} \\
&= \frac{(a + c + b)(a + c - b)(b + a - c)(b - a + c)}{4a^2}.
\end{aligned}$$

Vì $$p$$ là nửa chu vi của tam giác nên

$$a + b + c = 2p;\quad a + c - b = 2(p - b);\quad b + a - c = 2(p - c);\quad b - a + c = 2(p - a).$$

Do đó

$$h_a^2 = \frac{4p(p - a)(p - b)(p - c)}{a^2} \Rightarrow h_a = \frac{2}{a}\sqrt{p(p - a)(p - b)(p - c)}.$$

Vậy diện tích tam giác $$ABC$$ là

$$S = \frac{1}{2}ah_a = \sqrt{p(p - a)(p - b)(p - c)} \quad \text{(đpcm)}.$$

**Cách 3. Sử dụng lượng giác.**

Gọi $$a, b, c$$ lần lượt là độ dài ba cạnh và $$A, B, C$$ lần lượt là các góc đối diện của các cạnh tương ứng trong tam giác $$ABC$$.

Từ định lý hàm số cosin ta có

$$c^2 = a^2 + b^2 - 2ab \cdot \cos C.$$

Suy ra

$$\cos C = \frac{a^2 + b^2 - c^2}{2ab}.$$

Từ đây ta có

$$\sin C = \sqrt{1 - \cos^2 C} = \frac{\sqrt{4a^2b^2 - (a^2 + b^2 - c^2)^2}}{2ab}.$$

Suy ra

$$\begin{aligned}
S &= \frac{1}{2}ah_a = \frac{1}{2}ab\sin C \\
&= \frac{1}{4}\sqrt{4a^2b^2 - (a^2 + b^2 - c^2)^2} \\
&= \frac{1}{4}\sqrt{(2ab - (a^2 + b^2 - c^2))(2ab + (a^2 + b^2 - c^2))} \\
&= \frac{1}{4}\sqrt{(c^2 - (a - b)^2)((a + b)^2 - c^2)} \\
&= \frac{1}{4}\sqrt{(c - (a - b))(c + (a - b))((a + b) - c)((a + b) + c)} \\
&= \sqrt{p(p - a)(p - b)(p - c)}.
\end{aligned}$$

Vậy công thức (1) được chứng minh.

Người Trung Quốc cũng đã phát hiện ra một công thức tương đương với công thức Heron là $$S = \frac{1}{2}\sqrt{a^2c^2 - \left(\frac{a^2 + c^2 - b^2}{2}\right)^2}$$, lần đầu tiên được viết trong cuốn sách *Số thư cửu chương* của Tần Cửu Thiều, in năm 1247.

## 3. Hệ thức Heron trong cuốn sách toán *Ý trai toán pháp nhất đắc lục* của Nguyễn Hữu Thận

Người Việt Nam biết đến Hệ thức Heron từ bao giờ? – Nguyễn Hữu Thận (1757 – 1831), hiệu Ý Trai, có lẽ là người Việt Nam đầu tiên viết về định lý Pythagoras và hệ thức Heron. Cuốn sách toán chữ Hán *Ý Trai toán pháp nhất đắc lục* (Một điều tâm đắc về toán của Ý Trai), bắt đầu viết từ năm 1812, hoàn thành năm 1829, gồm 8 Quyển. Trong Quyển 5, Nguyễn Hữu Thận đã giải hơn 60 bài toán về tam giác vuông nhờ sử dụng định lý Pythagoras (xem [4]) và giải tam giác thường trong Quyển 2.

Bài viết này giới thiệu bài toán tính diện tích tam giác biết ba cạnh không bằng nhau (tam giác thường) trong [7]. Để trung thành với văn bản và cho dễ hiểu, trước tiên chúng tôi dịch bài toán và lời giải trong [7]. Sau đó chúng tôi giải thích bằng ngôn ngữ hiện đại. Lưu ý là sách toán Hán Nôm (sách toán của người Việt viết bằng chữ Hán và chữ Nôm) thường không chứng minh công thức, mà chỉ cho cách giải dưới dạng thực đơn (các bước giải). Hơn nữa, sách toán cổ chưa dùng các ký hiệu và công thức như hiện nay, mà trình bày lời giải bằng lời.

**Bài toán** ([7], Quyển 2, trang 18). *Ruộng hình tam giác, ba cạnh không bằng nhau, tìm thực điền.*

**Cách giải 1.** ([7], Quyển 2, trang 18–19) *Lấy cạnh dài nhất làm cạnh đáy, hai cạnh còn lại là hai cạnh bên, mỗi cạnh gia ngũ thành thước. Lấy hai cạnh bên cộng lại được một số, lại lấy hai cạnh bên trừ cho nhau được một số, đem hai số này nhân với nhau được một tích, lấy cạnh đáy tính theo thước chia cho nó, là đề hiệu. Lấy đề hiệu trừ đi cạnh đáy, được bao nhiêu chia đôi chính là độ dài cạnh câu, tự nhân là câu tích. Lại lấy cạnh bên ngắn hơn làm cạnh huyền, tự nhân là huyền tích. Lấy câu tích trừ huyền tích, kết quả là cổ tích, khai căn thì được độ dài cạnh cổ, chính là đường trung trường thùy tuyến. Lại lấy đường trung trường nhân với cạnh đáy tính theo thước, được tích, chia đôi, được diện tích, bách vị định xích, theo phép giảm ngũ hai lần, được thực điền tính theo sào và thước.*

**Giải thích.** Gọi $$BC = a$$ là cạnh lớn nhất, $$AC = b$$ và $$AB = c$$ ($$b \ge c$$) là hai cạnh nhỏ, $$AH = h$$ là chiều cao, $$CH = b'$$ và $$BH = c'$$ là hình chiếu của hai cạnh $$b$$ và $$c$$ trên cạnh $$a$$.

*Lấy hai cạnh bên cộng lại được một số:* $$b + c$$, *lại lấy hai cạnh bên trừ cho nhau được một số:* $$b - c$$, *đem hai số này nhân với nhau được một tích:* $$(b + c)(b - c) = b^2 - c^2$$. *Lấy cạnh đáy tính theo thước chia cho nó, là đề hiệu:* $$\frac{b^2 - c^2}{a}$$. *Lấy đề hiệu trừ đi cạnh đáy* $$a - \frac{b^2 - c^2}{a}$$. *Được bao nhiêu chia đôi chính là độ dài cạnh câu* $$c' = \left(a - \frac{b^2 - c^2}{a}\right) : 2$$.

![Tam giác ABC với hình chiếu b' và c'](/public/pi/tap5-so11/figures/fig44-heron-y-trai.svg)

*Chú ý.* *Lấy đề hiệu trừ đi cạnh đáy* hiểu theo ngôn ngữ hiện đại là: Lấy cạnh đáy trừ đi đề hiệu: $$a - \frac{b^2 - c^2}{a}$$. Tương tự cho phép chia.

Hai cạnh góc vuông trong tam giác vuông được gọi là *cạnh câu* và *cạnh cổ*. Ta có

$$h^2 = b^2 - b'^2 = c^2 - c'^2.$$

Suy ra

$$b^2 - c^2 = b'^2 - c'^2 = (b' + c')(b' - c') = a(a - c' - c') = a(a - 2c').$$

Vậy $$c' = \left(a - \frac{b^2 - c^2}{a}\right) : 2 = \frac{a^2 - b^2 + c^2}{2a}$$.

*Tự nhân là câu tích:* $$c'^2$$. *Lại lấy cạnh bên ngắn hơn làm cạnh huyền, tự nhân là huyền tích:* $$c^2$$. *Lấy câu tích trừ huyền tích, kết quả là cổ tích, khai phương thì được độ dài cạnh cổ, chính là đường trung trường thùy tuyến (đường cao):*

$$h = \sqrt{c^2 - c'^2}.$$

*Lại lấy đường trung trường nhân với cạnh đáy tính theo thước, được tích, chia đôi, được diện tích:*

$$S = \frac{ah}{2}.$$

Đây chính là công thức tính diện tích tam giác.

*Bách vị định xích, theo phép giảm ngũ hai lần:* Đổi đơn vị từ thước (xích) sang sào, thước, thốn.

Dưới đây là một bài toán áp dụng cách giải trên.

**Đề bài** ([7], Quyển 2, trang 19). *Có ruộng hình tam giác, cạnh dài nhất mười lăm sào chín thước, cạnh trung bình mười một sào năm thước, cạnh ngắn nhất bảy sào mười một thước, hỏi thực điền là bao nhiêu?*

**Giải** ([5], Quyển 2, trang 19–20): *Lấy cạnh trung bình làm cạnh bên trung yêu, lấy cạnh ngắn nhất làm cạnh bên tiểu yêu, gia ngũ cho cả hai cạnh. Hai cạnh bên cộng lại được hai trăm tám sáu thước. Hai cạnh bên trừ cho nhau được năm tư thước. Nhân hai số này với nhau được một vạn năm nghìn bốn trăm bốn thước.*

*Lấy cạnh dài nhất làm cạnh đáy, gia ngũ, mười lăm sào chín thước gia ngũ thành hai trăm ba tư thước, đề giảo được sáu sáu thước. Lấy cạnh đáy trừ đề giảo, được một trăm sáu tám thước, chia đôi, được tám mươi tư thước, là cạnh câu, tự nhân, được câu tích bảy nghìn không trăm năm sáu thước. Lại lấy cạnh bên ngắn hơn một trăm mười sáu thước làm cạnh huyền, tự nhân thành huyền tích một vạn ba nghìn bốn trăm năm sáu thước. Huyền tích trừ đi câu tích, còn cổ tích là sáu nghìn bốn trăm thước. Khai phương được cạnh cổ tám mươi thước, tức là đường trung trường thùy tuyến. Trung trường nhân với cạnh đáy, được một vạn tám nghìn bảy trăm hai mươi thước, chia đôi, được chín nghìn ba trăm sáu mươi thước, là diện tích của hình tam giác.*

*Bách vị định xích, theo phép giảm ngũ một lần, được thực điền tính theo thước là sáu hai thước bốn thốn, giảm ngũ thành sào, thành thực điền, bốn sào hai thước bốn tấc.*

**Giải thích 1.** Đơn vị đo ngày xưa khác so với hiện nay. Thí dụ: có sào dài và có sào vuông, ...: $$1\text{ sào (dài)} = 15\text{ thước}$$. Vậy $$11\text{ sào } 5\text{ thước} = 11 \times 15 + 5 = 170\text{ thước}$$.

Theo đơn vị đo độ dài và diện tích: $$1\text{ ngũ} = 5\text{ thước } (= 2\text{m})$$. Vậy $$1\text{ thước} = 0{,}4\text{m}$$; $$1$$ thước vuông là diện tích của một hình chữ nhật có chiều rộng bằng $$1$$ thước dài và chiều dài bằng $$30$$ ngũ ($$= 150\text{ thước} = 150 \times 0{,}4 = 60\text{m}$$), vậy $$1$$ thước vuông $$= 0{,}4 \times 60 = 24\text{m}^2$$; $$1$$ thước vuông $$= 10$$ tấc vuông; $$1$$ sào là diện tích hình chữ nhật có chiều rộng là $$3$$ ngũ ($$15\text{ thước} = 6\text{m}$$) và chiều dài bằng $$30$$ ngũ ($$= 150\text{ thước} = 60\text{m}$$) nên $$1\text{ sào} = 360\text{m}^2 = 15\text{ thước vuông}$$ ($$360 : 24 = 15$$). Phép giảm ngũ thành sào như sau: Giảm ngũ lần đầu được $$9360 : 150 = 62{,}4$$ thước vuông. Giảm ngũ lần thứ hai: $$62{,}4 = 60\text{ thước} + 2\text{ thước } 4\text{ thốn} = 4 \times 15\text{ thước} + 2\text{ thước } 4\text{ thốn} = 4\text{ sào } 2\text{ thước } 4\text{ thốn}$$.

**Giải thích 2** (Đổi qua đơn vị hiện đại). Cạnh dài nhất $$15\text{ sào } 9\text{ thước} = 234\text{ thước} = 234 \times 0{,}4 = 93{,}6\text{m}$$; cạnh trung bình $$11\text{ sào } 5\text{ thước} = 170\text{ thước} = 170 \times 0{,}4 = 68\text{m}$$; cạnh ngắn nhất $$7\text{ sào } 11\text{ thước} = 116\text{ thước} = 116 \times 0{,}4 = 46{,}4\text{m}$$. $$c' = \frac{a^2 - b^2 + c^2}{2a} = \frac{93{,}6^2 - 68^2 + 46{,}4^2}{2 \times 93{,}6} = 33{,}6\text{m}$$.

$$h = \sqrt{c^2 - c'^2} = \sqrt{46{,}4^2 - 33{,}6^2} = 32\text{m}.$$

$$S = \frac{ah}{2} = \frac{93{,}6 \times 32}{2} = 1497{,}6 = 4 \times 360 + 2 \times 24 + 4 \times 0{,}24 = 4\text{ sào } 2\text{ thước } 4\text{ tấc}.$$

**Cách giải 2** ([7], Quyển 2, trang 21). *Ba cạnh đều gia ngũ, từ sào thành thước, tính tổng ba cạnh, chia đôi, là nửa tổng. Lại lấy độ dài từng cạnh trừ đi nửa tổng, được ba cạnh biên giảo, nhân liên tiếp ba cạnh này, lại lấy nửa tổng nhân với nó, khai phương được diện tích, bách vị định xích, theo phép giảm ngũ hai lần được thực điền tính theo sào và thước.*

**Giải thích.** Gọi ba cạnh là $$a, b, c$$. *Tính tổng ba cạnh, chia đôi, là nửa tổng:* tức là nửa chu vi $$p = \frac{a + b + c}{2}$$. *Lại lấy độ dài từng cạnh trừ đi nửa tổng, được ba cạnh biên giảo:* tức là tính $$p - a = \frac{b + c - a}{2}$$; $$p - b = \frac{a + c - b}{2}$$; $$p - c = \frac{b + a - c}{2}$$.

*Nhân liên tiếp ba cạnh này, lại lấy nửa tổng nhân với nó, khai phương được diện tích:* tức là

$$S = \sqrt{p(p - a)(p - b)(p - c)}.$$

Đây chính là công thức Heron (1) tính diện tích tam giác theo ba cạnh.

**Đề bài** ([7], Quyển 2, trang 21). *Cho ba cạnh bên giống như đề bài trước, dùng cách giải này để tính toán, tìm được thực điền, cũng được kết quả như cách giải trước.*

**Giải** ([7], Quyển 2, trang 21–22) và **Giải thích.** Cộng ba cạnh, cạnh dài nhất $$234$$ thước, cạnh trung bình $$170$$ thước, cạnh ngắn nhất $$116$$ thước, được $$2p = a + b + c = 234 + 170 + 116 = 520$$ thước, chia đôi, là nửa tổng: $$p = 260$$. *Lại lấy nửa tổng trừ đi cạnh lớn nhất, là đại biên giảo:* $$p - a = 260 - 234 = 26$$ thước, nửa tổng trừ cạnh trung bình, được trung biên giảo: $$p - b = 260 - 170 = 90$$ thước, nửa tổng trừ đi cạnh ngắn nhất, được tiểu biên giảo: $$p - c = 260 - 116 = 144$$ thước. Lấy đại biên giảo ($$26$$ thước) nhân với trung biên giảo ($$90$$ thước), được $$2340$$. Lại tiếp tục nhân với tiểu biên giảo ($$144$$), được $$336960$$ thước.

Lấy nửa tổng ($$260$$ thước) nhân với số đó, được $$8760$$ vạn $$9600$$ thước ($$87609600$$), khai phương được $$9360$$ thước, giống như cách giải bài trước.

**Sự tương đương của hai phương pháp**

Dễ dàng chứng minh hai phương pháp mà Nguyễn Hữu Thận dùng là tương đương nhau. Đây cũng chính là hai cách chứng minh ở Mục 2 và trong các sách toán hiện đại.

Ta có

$$\begin{aligned}
S^2 &= \left(\frac{1}{2}ah\right)^2 = \frac{1}{4}a^2h^2 = \frac{1}{4}a^2\left(c^2 - c'^2\right) \\
&= \frac{1}{4}a^2\left(c^2 - \left(\frac{a^2 - b^2 + c^2}{2a}\right)^2\right) \\
&= \frac{1}{16}\left(4a^2c^2 - (a^2 - b^2 + c^2)^2\right) \\
&= \frac{1}{16}(2ac - (a^2 - b^2 + c^2))(2ac + (a^2 - b^2 + c^2)) \\
&= \frac{1}{16}(b^2 - (a^2 + c^2 - 2ac))((a^2 + c^2 + 2ac) - b^2) \\
&= \frac{1}{16}(b^2 - (a - c)^2)((a + c)^2 - b^2) \\
&= \frac{(b - a + c)(b + a - c)(a + c - b)(a + c + b)}{16} \\
&= p(p - a)(p - b)(p - c).
\end{aligned}$$

**Nhận xét**

Công thức

$$c' = \left(a - \frac{b^2 - c^2}{a}\right) : 2 = \frac{a^2 - b^2 + c^2}{2a}$$

cũng chính là định lý hàm số cosin

$$b^2 = a^2 + c^2 - 2ac' = a^2 + c^2 - 2ac\cos B.$$

## Kết luận

Ít nhất là từ đầu thế kỉ XIX, người Việt đã biết đến Định lý Pythagoras và hệ thức Heron qua sách của Nguyễn Hữu Thận. Hiện nay Định lý Pythagoras và hệ thức Heron đang được giảng dạy trong chương trình Toán lớp 10 ([5], trang 53) và có trong Chương trình Giáo dục Phổ thông mới ([6], Toán 10, trang 79). Chứng minh và Bài tập trong [7] vẫn có thể dùng trong giảng dạy. Như vậy, các sách toán Hán Nôm vẫn còn có ý nghĩa và giá trị thời sự trong giảng dạy theo Chương trình mới. Hi vọng bài viết gợi ý bạn đọc tìm hiểu Toán học Việt Nam thời xưa và liên hệ với chương trình toán hiện đại.

## Tài liệu

- [1] David M. Burton, *The History of Mathematics: An Introduction* (Seven Introduction), McGraw–Hill, New York, 2007.
- [2] Herons von Alexandria, *Vermessungslehre und Diopstra* (Griechisch und Deutsch), von Hermann Schöne, Leipzig, Druck und Verlag Von B. G. Teubner, 1903.
- [3] Eli–Maor, *The Pythagoras Theorem: A 4000–year History*, Princenton University Press, 2007.
- [4] Đoàn Thị Lệ, Lê Thị Nhàn, Tạ Duy Phượng, Mai Văn Thu, Cung Thị Kim Thành, Phan Ánh Tuyết, Câu cổ pháp (Định lý Pythagoras) trong *Ý Trai toán pháp nhất đắc lục*, 42 trang, gửi tạp chí Epsilon.
- [5] Bộ Giáo dục và Đào tạo, *Hình học 10*, NXB Giáo dục, In lần thứ 4, 2010.
- [6] Bộ Giáo dục và Đào tạo, *Chương trình Giáo dục Phổ thông. Môn Toán*, 2018.
- [7] 阮有慎 Nguyễn Hữu Thận, 意齋算法一得錄 *Ý Trai toán pháp nhất đắc lục*, Hoàn thành năm 1829. Thư viện viện nghiên cứu Hán Nôm, A.1336, A.982, VHv.1184.

[^1]: Đại học Thanh Hoa, Đài Loan.
[^2]: Cộng tác viên Viện Toán học, Viện Hàn lâm Khoa học và Công nghệ Việt Nam.
[^3]: Thạc sĩ Hán Nôm.
[^4]: Thạc sĩ Hán Nôm.
[^5]: Thạc sĩ Toán học.
