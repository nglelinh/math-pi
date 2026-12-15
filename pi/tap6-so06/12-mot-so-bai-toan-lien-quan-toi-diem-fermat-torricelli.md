---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "mot-so-bai-toan-lien-quan-toi-diem-fermat-torricelli"
section: "Các kỳ thi Toán"
title: "Một số bài toán liên quan tới điểm Fermat - Torricelli"
author: "Trần Quang Hùng"
pages: "48–57"
lang: vi
permalink: /pi/tap6-so06/mot-so-bai-toan-lien-quan-toi-diem-fermat-torricelli/
---

*Trần Quang Hùng*[^1]

[^1]: Trường THPT chuyên Khoa học Tự nhiên, Đại học KHTN, Đại học Quốc Gia Hà Nội.

*LTS.* Trong Kỳ thi Olympic Toán học sinh viên và học sinh năm 2022, diễn ra vào các ngày 23 và 24 tháng 4 vừa qua, đề thi dành cho học sinh phổ thông gồm hai bài thi về các chủ đề hình học và số học. Tạp chí Pi giới thiệu với bạn đọc một bài viết thảo luận về các bài toán trong bài thi về chủ đề hình học tại kỳ thi này.

## 1. Mở đầu

Fermat (1607 – 1665) nổi tiếng nhất với công trình nghiên cứu lý thuyết số. Hầu hết chúng ta sẽ biết đến tên của ông nhờ định lý cuối cùng nổi tiếng của ông mà chứng minh của nó thách thức các nhà toán học trong hơn 350 năm. Cuối cùng, mãi cho đến năm 1995, chứng minh hoàn chỉnh của nó mới được nhà toán học Anh Andrew Wiles tìm ra. Cuộc sống của Fermat khá bí ẩn. Ông được đào tạo về luật tại Đại học Toulouse của Pháp. Không ai biết ông đã học toán ở đâu. Sau đó, ông chuyển sang Đại học Bordeaux, nơi ông đã làm việc như một luật sư. Ở đó ông bắt đầu tương tác với những bộ óc hàng đầu khi đó như Pascal, Descartes, Galileo, Newton và Torricelli. Fermat thường đặt ra vấn đề và thảo luận với những nhà toán học trên để tìm lời giải. Fermat thường được coi là nhà toán học nghiệp dư vĩ đại cuối cùng. Trong khi nhiều người đã tìm hiểu sâu về cuộc đời của Fermat và định lý cuối cùng nổi tiếng của ông, chúng ta sẽ xem xét kỹ hơn một trong những khám phá ít được biết đến của ông, điểm Fermat. Trong một bức thư riêng gửi Evangelista Torricelli khoảng năm 1640, Fermat đã đề ra vấn đề sau:

**Bài toán Fermat.** *Cho một tam giác bất kỳ. Hãy tìm một điểm sao cho tổng khoảng cách từ điểm đó tới ba đỉnh của tam giác là nhỏ nhất?*

Ít lâu sau đó, Torricelli đã đưa ra lời giải mang tính hình học cho bài toán này (xem [1]). Vì thế nên điểm thỏa mãn tính chất cực trị này trong tam giác thường mang tên hai ông, *điểm Fermat–Torricelli*.

Evangelista Torricelli (1608 – 1647) sinh ra ở Faenza, Romagna, Ý, vào năm 1608. Ông là con cả trong một gia đình có ba người con trai. Khi cha mẹ ông nhận ra tài năng giải quyết vấn đề của ông, họ đã gửi ông cho người bác của ông để ông có một nền “giáo dục tốt”. Bác của Torricelli là một mục sư người Camaldolese, Ý. Ông gửi Torricelli đến một trường dòng để ông học toán và triết học. Sau khi tốt nghiệp, Torricelli mong muốn được học cao hơn nữa. Torricelli được giảng dạy về toán học, cơ học, thủy lực học và thiên văn học cổ điển. Ông say mê các tác phẩm của Galileo và sớm bắt đầu trao đổi thư từ với nhà thiên văn học nổi tiếng này. Torricelli trở nên rất quan tâm đến thiên văn học nhưng vào năm 1633, ông chuyển sang nghiên cứu toán học. Torricelli cuối cùng chuyển đến Arcetri để sống và làm trợ lý cho Galileo. Tuy nhiên, ông chỉ ở đó trong một thời gian rất ngắn ngủi. Về sau, khi Galileo bị xét xử và truy tố vì những công trình thiên văn nổi tiếng của mình về việc Trái Đất quay quanh Mặt Trời thì Torricelli tiếp tục kế vị Galileo nghiên cứu toán và thiên văn (xem [1]).

Mặc dù ít được biết tới (so với định lý lớn Fermat), bài toán về điểm Fermat–Torricelli đóng một vai trò vô cùng quan trọng trong hình học của tam giác.

Nếu các góc của tam giác $$ABC$$ đều nhỏ hơn $$120^\circ$$ thì điểm Fermat–Torricelli $$T$$ nằm trong tam giác $$ABC$$ và nhìn các cạnh $$BC, CA, AB$$ dưới góc $$120^\circ$$. Để dựng được điểm $$T$$ của tam giác $$ABC$$ như vậy, ta có thể dựng ra ngoài tam giác $$ABC$$ các tam giác đều $$BCD, CAE, ABF$$ khi đó đường tròn ngoại tiếp các tam giác đều này sẽ đi qua $$T$$.

![Hình 1. Các đường tròn ngoại tiếp tam giác đều đi qua điểm Fermat-Torricelli](/public/pi/tap6-so06/figures/fig28-fermat-hinh1.svg)

## 2. Một số mở rộng đối với tam giác

Trong cách dựng điểm Fermat–Torricelli $$T$$ của tam giác $$ABC$$ như trên, ta có thể dễ chỉ ra các đường thẳng $$AD, BE, CF$$ cùng đi qua $$T$$. Nếu một cách hình thức, khi $$ABC$$ là một tam giác bất kỳ, dựng ra ngoài tam giác $$ABC$$ các tam giác đều $$BCD, CAE, ABF$$ thì các đường thẳng $$AD, BE, CF$$ vẫn đồng quy; ta gọi điểm đồng quy này là *điểm Fermat–Torricelli thứ nhất* của tam giác, ký hiệu là $$F^+$$. Để có *điểm Fermat–Torricelli thứ hai* của tam giác, ký hiệu là $$F^-$$, ta dựng vào trong tam giác $$ABC$$ các tam giác đều $$BCD, CAE, ABF$$, khi đó các đường thẳng $$AD, BE, CF$$ đồng quy tại $$F^-$$.

![Hình 2. Các đường thẳng AD, BE, CF đồng quy tại điểm Fermat-Torricelli T](/public/pi/tap6-so06/figures/fig29-fermat-hinh2.svg)

Như vậy nếu mở rộng hơn theo cách dựng các tam giác đều ra ngoài hoặc vào trong, mỗi tam giác sẽ có hai điểm Fermat. Tuy nhiên, điểm Fermat mang tính chất cực trị ứng với các tam giác đều dựng ra ngoài tam giác.

Một trong những kết quả đẹp và kinh điển của hình học tam giác liên quan tới cả hai điểm Fermat là kết quả sau đây, được Giáo sư Toán học người Canada June Lester công bố trong [2].

**Định lý Lester.** *Trong một tam giác, hai điểm Fermat, tâm đường tròn ngoại tiếp và tâm đường tròn chín điểm cùng nằm trên một đường tròn.*

Trong đó, đường tròn chín điểm, hay còn gọi là đường tròn Euler của tam giác, là đường tròn đi qua trung điểm của ba cạnh, chân của ba đường cao và trung điểm của ba đoạn thẳng nối trực tâm và các đỉnh tam giác đó. Một lời giải sơ cấp cho định lý Lester có thể tìm thấy trong [4].

![Hình 3. Minh họa cho định lý Lester](/public/pi/tap6-so06/figures/fig30-fermat-hinh3-lester.svg)

Điểm Fermat thu được từ việc dựng ra ngoài tam giác $$ABC$$ ba tam giác đều liên quan mật thiết tới định lý Napoleon sau:

**Định lý Napoleon.** *Tâm của ba tam giác đều dựng ra ngoài một tam giác bất kỳ tạo thành một tam giác đều. Tam giác đều này được gọi là tam giác Napoleon của tam giác đã cho.*

Napoleon (1769 – 1821) là hoàng đế nổi tiếng của nước Pháp. Theo một giai thoại thì ông tìm ra kết quả này trên đường đi chinh chiến. Tuy nhiên, bạn đọc có thể tham khảo một tài liệu nghiên cứu sâu hơn về lịch sử toán học [3] để biết rõ hơn về điều này.

Cũng giống như điểm Fermat, khi ta dựng vào trong tam giác ban đầu ba tam giác đều thì tâm của ba tam giác này cũng tạo thành một tam giác đều, vậy ta có thể coi đây là tam giác Napoleon thứ hai; còn tam giác trên là tam giác Napoleon thứ nhất. Các đường thẳng nối các đỉnh của tam giác $$ABC$$ và hai tam giác Napoleon của nó cũng đồng quy.

Mở rộng hơn kết quả đồng quy của hai điểm Fermat và hai tam giác Napoleon, ta có định lý sau đây.

**Định lý Kiepert.** *Cho tam giác $$ABC$$. Dựng ra ngoài tam giác $$ABC$$ ba tam giác đồng dạng $$DBC, ECA, FAB$$ tương ứng cân tại $$D, E, F$$. Khi đó $$AD, BE, CF$$ đồng quy.*

![Hình 4. Minh họa cho định lý Kiepert](/public/pi/tap6-so06/figures/fig31-fermat-hinh4-kiepert.svg)

Ludwig Kiepert (1846 – 1934) là một nhà toán học người Đức, là giáo sư toán học tại Hannover Technische Hochschule, Đức. Ông có các nghiên cứu về hình học và giải tích. Trong đó định lý trên của Kiepert dẫn đến những nghiên cứu sâu hơn trong hình học tam giác.

Vì tính chất quan trọng của định lý Kiepert, chúng tôi xin giới thiệu một chứng minh dựa trên định lý Ceva về ba đường đồng quy.

![Hình 5. Minh họa cho chứng minh của định lý Kiepert](/public/pi/tap6-so06/figures/fig32-fermat-hinh5-ceva.svg)

*Chứng minh định lý Kiepert.* Do các tam giác $$DBC, ECA, FAB$$ cân tại $$D, E, F$$ và đồng dạng. Ta đặt

$$\angle DBC = \angle DCB = \angle ECA = \angle EAC = \angle FAB = \angle FBA = \theta.$$

Đặt $$BC = a$$, $$CA = b$$, $$AB = c$$. Gọi giao điểm của $$AD, BE, CF$$ với các cạnh $$BC, CA, AB$$ theo thứ tự là $$X, Y, Z$$. Ký hiệu $$[UVW]$$ là diện tích tam giác $$UVW$$, ta có

$$\frac{XB}{XC} = \frac{[ABD]}{[ACD]} = \frac{\frac{1}{2} BA \cdot BD \sin\angle ABD}{\frac{1}{2} CA \cdot CD \sin\angle ACD} = \frac{c \sin(\theta + \angle B)}{b \sin(\theta + \angle C)}. \qquad (1)$$

Chứng minh tương tự, ta có

$$\frac{YC}{YA} = \frac{a \sin(\theta + \angle C)}{c \sin(\theta + \angle A)} \qquad (2)$$

và

$$\frac{ZA}{ZB} = \frac{b \sin(\theta + \angle A)}{a \sin(\theta + \angle B)}. \qquad (3)$$

Từ (1), (2), (3), ta suy ra

$$\frac{XB}{XC} \cdot \frac{YC}{YA} \cdot \frac{ZA}{ZB} = \frac{c \sin(\theta + \angle B)}{b \sin(\theta + \angle C)} \cdot \frac{a \sin(\theta + \angle C)}{c \sin(\theta + \angle A)} \cdot \frac{b \sin(\theta + \angle A)}{a \sin(\theta + \angle B)} = 1.$$

Vậy theo định lý Ceva đảo thì $$AX, BY, CZ$$ đồng quy hay $$AD, BE, CF$$ đồng quy. Ta hoàn tất chứng minh. $$\blacksquare$$

## 3. Lời giải và các mở rộng của bài toán Fermat

Trong suốt quá trình lịch sử từ khi bài toán được đặt ra thì bài toán Fermat được nhiều người quan tâm và giải quyết cũng như mở rộng, phát triển, tổng quát nó. Kể từ lời giải sớm nhất của Torricelli mang tính hình học (xem [6]), thì đã có một lượng lớn các lời giải khác nhau ra đời với nhiều phương pháp tiếp cận như dùng phép quay các tam giác đều, dùng tọa độ Descartes, dùng giải tích, dùng tích vô hướng v.v. (xem [7]).

Bài toán Fermat cũng có nhiều mở rộng tổng quát như chúng ta thay tam giác thành đa giác, thay vì tìm vị trí một điểm mà tổng khoảng cách là nhỏ nhất thì ta có thể tìm vị trí nhiều điểm để tổng khoảng cách bé nhất. Cách mở rộng này là của Jakob Steiner và đưa tới những nghiên cứu sâu hơn trong lý thuyết đồ thị, xem [8].

Mặt khác, cũng có nhiều mở rộng bài toán Fermat trên tam giác như thêm trọng số (cả trọng số dương và trọng số âm) [9, 11], mở rộng với số mũ [10], mở rộng trên đa tạp và không gian nhiều chiều [12].

## 4. Trong hình học của tam giác và trong các kỳ thi toán

Đối với hình học của tam giác, hai điểm Fermat đóng một vai trò quan trọng [13, 14]. Như đã nói ở trên, định lý Lester, liên quan tới cả hai điểm Fermat, cũng có ý nghĩa lớn trong hình học của tam giác. Vì điều đặc biệt đó mà ngoài ý nghĩa của bài toán cực trị (bài toán Fermat) thì điểm Fermat cũng được khai thác dưới góc độ hình học của tam giác với nhiều khai thác và phát triển, rất nhiều kết quả được chỉ ra và chứng minh trong [15, 16, 17, 18, 19].

Gần đây, trong kỳ thi Olympic Toán học sinh viên và học sinh năm 2022, do Hội Toán học Việt Nam (VMS) tổ chức, đề thi dành cho học sinh về chủ đề hình học cũng khai thác chuỗi gồm 8 bài toán liên quan tới điểm Fermat–Torricelli của tam giác. Chúng tôi xin giới thiệu với bạn đọc các bài toán của kỳ thi kể trên.

**Bài toán 1** *(điểm Fermat–Torricelli).* Chứng minh rằng tồn tại duy nhất một điểm $$T$$ nằm trong tam giác $$ABC$$ (với các góc nhỏ hơn $$120^\circ$$) sao cho $$\angle BTC = \angle CTA = \angle ATB = 120^\circ$$. Điểm $$T$$ xác định như vậy được gọi là điểm Fermat–Torricelli của tam giác $$ABC$$.

*Chứng minh.* Dựng $$2$$ cung chứa góc $$120^\circ$$ trên các cạnh $$BC, CA$$ nằm trong tam giác. Gọi $$T$$ là giao điểm thứ $$2$$ (khác $$C$$) của $$2$$ cung trên. Do tính chất của tam giác $$ABC$$, dễ thấy $$T$$ tồn tại và duy nhất. Mặt khác, từ cách dựng $$T$$, ta có $$\angle BTC = \angle CTA = \angle ATB = 120^\circ$$.

*Bình luận.* Bài toán nêu yêu cầu rõ ràng là chứng minh tồn tại và duy nhất. Vậy thì cách dựng cung chứa góc cắt nhau đã chỉ ra là luôn tồn tại (vì cung chứa góc luôn tồn tại, đồng thời chúng luôn cắt nhau). Còn tính duy nhất vì giao điểm thứ hai thì hiển nhiên là duy nhất.

**Bài toán 2** *(Cách dựng khác cho điểm Fermat–Torricelli).* Dựng ra ngoài tam giác $$ABC$$ ba tam giác đều $$BCD, CAE, ABF$$. Chứng minh rằng $$AD, BE, CF$$ đồng quy tại $$T$$.

*Chứng minh.* Theo định nghĩa $$\angle BTC = \angle CTA = \angle ATB = 120^\circ$$ nên các tứ giác $$ATCE, BTCD, BTAF$$ nội tiếp. Từ đó $$\angle ATF = \angle ABF = 60^\circ$$, $$\angle FTB = \angle FAB = 60^\circ$$, và $$\angle BTD = \angle BCD = 60^\circ$$. Vậy $$\angle ATD = 180^\circ$$ hay $$A, T, D$$ thẳng hàng. Chứng minh tương tự, $$BE, CF$$ đi qua $$T$$.

*Bình luận.* Bài toán này có thể coi là ta chứng minh định lý Kiepert, khi dựng ra ngoài ba tam giác đều $$BCD, CAE, ABF$$ thì các đường thẳng $$AD, BE, CF$$ đồng quy. Đây là cách chứng minh thuần túy hình học, không dùng định lý Ceva.

**Bài toán 3** *(Bài toán Fermat).* Xét một điểm $$P$$ nằm trong mặt phẳng chứa tam giác $$ABC$$ (với các góc nhỏ hơn $$120^\circ$$). Gọi $$T$$ là điểm Fermat–Torricelli của tam giác $$ABC$$. Chứng minh rằng

a) $$\dfrac{\overrightarrow{TA}}{TA} + \dfrac{\overrightarrow{TB}}{TB} + \dfrac{\overrightarrow{TC}}{TC} = \overrightarrow{0}$$.

b) $$PA + PB + PC \ge \dfrac{\overrightarrow{PA}\cdot\overrightarrow{TA}}{TA} + \dfrac{\overrightarrow{PB}\cdot\overrightarrow{TB}}{TB} + \dfrac{\overrightarrow{PC}\cdot\overrightarrow{TC}}{TC}$$.

c) $$PA + PB + PC \ge TA + TB + TC$$ và đẳng thức xảy ra khi và chỉ khi $$P$$ trùng với $$T$$.

*Lời giải.* a) Do các vector $$\dfrac{\overrightarrow{TA}}{TA}, \dfrac{\overrightarrow{TB}}{TB}, \dfrac{\overrightarrow{TC}}{TC}$$ có độ dài bằng nhau (bằng $$1$$) và đặt lệch nhau các góc $$120^\circ$$ nên

$$\frac{\overrightarrow{TA}}{TA} + \frac{\overrightarrow{TB}}{TB} + \frac{\overrightarrow{TC}}{TC} = \overrightarrow{0}.$$

b), c) Sử dụng bất đẳng thức với tích vô hướng và các tính chất của tích vô hướng, với mọi $$P$$, ta có

$$\begin{aligned}
PA + PB + PC &= \frac{PA \cdot TA}{TA} + \frac{PB \cdot TB}{TB} + \frac{PC \cdot TC}{TC} \\
&\ge \frac{\overrightarrow{PA}\cdot\overrightarrow{TA}}{TA} + \frac{\overrightarrow{PB}\cdot\overrightarrow{TB}}{TB} + \frac{\overrightarrow{PC}\cdot\overrightarrow{TC}}{TC} \\
&= \frac{\left(\overrightarrow{PT} + \overrightarrow{TA}\right)\cdot\overrightarrow{TA}}{TA} + \frac{\left(\overrightarrow{PT} + \overrightarrow{TB}\right)\cdot\overrightarrow{TB}}{TB} + \frac{\left(\overrightarrow{PT} + \overrightarrow{TC}\right)\cdot\overrightarrow{TC}}{TC} \\
&= \overrightarrow{PT}\cdot\left(\frac{\overrightarrow{TA}}{TA} + \frac{\overrightarrow{TB}}{TB} + \frac{\overrightarrow{TC}}{TC}\right) + TA + TB + TC \\
&= TA + TB + TC.
\end{aligned}$$

Đẳng thức xảy ra khi và chỉ khi $$P$$ trùng $$T$$.

*Bình luận.* Từ tính chất điểm Fermat–Torricelli ta thấy $$T$$ nhìn các cạnh của tam giác dưới góc $$120^\circ$$ dẫn tới xuất hiện vector-không $$\frac{\overrightarrow{TA}}{TA} + \frac{\overrightarrow{TB}}{TB} + \frac{\overrightarrow{TC}}{TC} = \overrightarrow{0}$$. Để từ đó dùng được tính chất tích vô hướng là một cách giải rất quan trọng cho bài toán Fermat. Nhờ đó ta có thể giải quyết được bài toán Steiner hoặc ta có thể giải quyết được bài toán với trọng số [11] hoặc một số mở rộng của nó lên không gian nhiều chiều hơn [12].

**Bài toán 4** *(Thêm trọng số cho bài toán Fermat).* Giả sử tam giác $$ABC$$ nhọn. Đặt $$a = BC, b = CA, c = AB$$.

a) Ký hiệu $$H$$ là trực tâm của tam giác $$ABC$$. Chứng minh rằng

$$a \cdot \frac{\overrightarrow{HA}}{HA} + b \cdot \frac{\overrightarrow{HB}}{HB} + c \cdot \frac{\overrightarrow{HC}}{HC} = \overrightarrow{0}.$$

b) Xét một điểm $$P$$ nằm trong mặt phẳng. Chứng minh rằng tổng

$$a PA + b PB + c PC$$

đạt giá trị nhỏ nhất khi và chỉ khi $$P$$ trùng với $$H$$.

*Chứng minh.* a) *Cách 1:* Hệ quả trực tiếp của định lí con nhím.

*Cách 2:* Đặt $$\overrightarrow{u} = a \cdot \dfrac{\overrightarrow{HA}}{HA} + b \cdot \dfrac{\overrightarrow{HB}}{HB} + c \cdot \dfrac{\overrightarrow{HC}}{HC}$$. Dễ dàng kiểm tra $$\overrightarrow{u}\cdot\overrightarrow{AB} = \overrightarrow{u}\cdot\overrightarrow{BC} = 0$$. Từ đây suy ra $$\overrightarrow{u} = \overrightarrow{0}$$.

b) Với mọi $$P$$ ta có

$$\begin{aligned}
a PA + b PB + c PC &= \frac{a PA \cdot HA}{HA} + \frac{b PB \cdot HB}{HB} + \frac{c PC \cdot HC}{HC} \\
&\ge \frac{a \overrightarrow{PA}\cdot\overrightarrow{HA}}{HA} + \frac{b \overrightarrow{PB}\cdot\overrightarrow{HB}}{HB} + \frac{c \overrightarrow{PC}\cdot\overrightarrow{HC}}{HC} \\
&= \frac{a\left(\overrightarrow{PH} + \overrightarrow{HA}\right)\cdot\overrightarrow{HA}}{HA} + \frac{b\left(\overrightarrow{PH} + \overrightarrow{HB}\right)\cdot\overrightarrow{HB}}{HB} + \frac{c\left(\overrightarrow{PH} + \overrightarrow{HC}\right)\cdot\overrightarrow{HC}}{HC} \\
&= \overrightarrow{PH}\cdot\left(a\cdot\frac{\overrightarrow{HA}}{HA} + b\cdot\frac{\overrightarrow{HB}}{HB} + c\cdot\frac{\overrightarrow{HC}}{HC}\right) + a HA + b HB + c HC \\
&= a HA + b HB + c HC.
\end{aligned}$$

Dễ thấy dấu bằng xảy ra khi $$P \equiv H$$, nói cách khác tổng $$a PA + b PB + c PC$$ đạt giá trị bé nhất khi $$P$$ là trực tâm tam giác $$ABC$$.

*Bình luận.* Cách làm trên sử dụng bất đẳng thức với tích vô hướng và dựa vào đẳng thức của vector-không $$a\cdot\frac{\overrightarrow{HA}}{HA} + b\cdot\frac{\overrightarrow{HB}}{HB} + c\cdot\frac{\overrightarrow{HC}}{HC} = \overrightarrow{0}$$ cũng rất giống cách làm trong bài toán Fermat gốc, bằng cách tương tự, ta có thể tổng quát bài toán này lên với bộ ba số thực dương $$x, y, z$$, xem [11].

**Bài toán 5** *(Bài toán Steiner).* Cho tứ giác $$MNPQ$$. Giả sử tồn tại hai điểm $$U$$ và $$V$$ nằm trong tứ giác thỏa mãn

$$\angle MUN = \angle MUV = \angle NUV = \angle QVU = \angle PVU = \angle PVQ.$$

Xét hai điểm $$X$$ và $$Y$$ trong mặt phẳng. Chứng minh rằng tổng

$$XM + XN + XY + YP + YQ$$

đạt giá trị nhỏ nhất khi và chỉ khi $$X = U$$ và $$Y = V$$.

![Hình 6. Minh họa cho lời giải bài toán Steiner](/public/pi/tap6-so06/figures/fig33-fermat-hinh6-steiner.svg)

*Lời giải.* (Xem Hình 6). Do

$$\angle MUN = \angle MUV = \angle NUV = \angle QVU = \angle PVU = \angle PVQ = 120^\circ,$$

nên tương tự như trong lời giải bài toán 3, ta có

$$\frac{\overrightarrow{UM}}{UM} + \frac{\overrightarrow{UN}}{UN} + \frac{\overrightarrow{UV}}{UV} = \overrightarrow{0}$$

và

$$\frac{\overrightarrow{VP}}{VP} + \frac{\overrightarrow{VQ}}{VQ} + \frac{\overrightarrow{VU}}{VU} = \overrightarrow{0}.$$

Từ đó ta có biến đổi bất đẳng thức và tích vô hướng như sau:

$$\begin{aligned}
XM + XN + XY + YP + YQ &\ge \frac{\overrightarrow{XM}\cdot\overrightarrow{UM}}{UM} + \frac{\overrightarrow{XN}\cdot\overrightarrow{UN}}{UN} + \frac{\overrightarrow{XY}\cdot\overrightarrow{UV}}{UV} + \frac{\overrightarrow{YP}\cdot\overrightarrow{VP}}{VP} + \frac{\overrightarrow{YQ}\cdot\overrightarrow{VQ}}{VQ} \\
&= \frac{\overrightarrow{XU}\cdot\overrightarrow{UM}}{UM} + \frac{\overrightarrow{XU}\cdot\overrightarrow{UN}}{UN} + \frac{\overrightarrow{XY}\cdot\overrightarrow{UV}}{UV} + \frac{\overrightarrow{YV}\cdot\overrightarrow{VP}}{VP} + \frac{\overrightarrow{YV}\cdot\overrightarrow{VQ}}{VQ} + UM + UN + VP + VQ \\
&= \frac{\left(\overrightarrow{XU} + \overrightarrow{UV} + \overrightarrow{VY}\right)\cdot\overrightarrow{UV}}{UV} - \frac{\overrightarrow{XU}\cdot\overrightarrow{UV}}{UV} - \frac{\overrightarrow{YV}\cdot\overrightarrow{VU}}{VU} + UM + UN + VP + VQ \\
&= \left(\overrightarrow{XU}\cdot\frac{\overrightarrow{UV}}{UV} + \overrightarrow{YV}\cdot\frac{\overrightarrow{VU}}{VU}\right) - \overrightarrow{XU}\cdot\frac{\overrightarrow{UV}}{UV} - \overrightarrow{YV}\cdot\frac{\overrightarrow{VU}}{VU} + UV + UM + UN + VQ + VP \\
&= UM + UN + UV + VQ + VP.
\end{aligned}$$

Dấu bằng xảy ra khi $$X = U, Y = V$$. Vậy tổng $$XM + XN + XY + YP + YQ$$ đạt giá trị bé nhất khi và chỉ khi $$X = U, Y = V$$.

*Bình luận.* Rõ ràng phương pháp vector và tích vô hướng là cách tiếp cận thú vị và ngắn gọn cho bài toán này. Thoạt nhìn bài toán này trông như việc ghép nối hai bài toán trên tam giác (vì hai tam giác $$MNU$$ và $$PQV$$ lần lượt có hai điểm Fermat là $$U$$ và $$V$$). Nhưng sự xuất hiện của đại lượng $$UV$$ (hay $$XY$$) trong tổng cần tìm cực trị làm cho ta không thể dùng hai bài toán Fermat trên tam giác ghép vào được mà bắt buộc phải dùng tích vector đưa về các gốc $$U$$ và $$V$$ như trên đã làm. Bài toán cũng có thể giải được bằng cách dựng thêm các tam giác đều ra ngoài tứ giác $$MNPQ$$.

**Bài toán 6.** Gọi $$G$$ và $$T$$ lần lượt là trọng tâm và điểm Fermat–Torricelli của tam giác $$ABC$$. Chứng minh rằng $$G$$ cách đều các đường trung trực của các đoạn thẳng $$TA, TB, TC$$.

*Chứng minh.* Dựng ra ngoài các tam giác đều $$BCD, CAE, ABF$$ có tâm lần lượt là $$X, Y, Z$$. Theo bài toán 1, các tứ giác $$ATCE, BTCD, BTAF$$ nội tiếp nên $$YZ, ZX, XY$$ lần lượt là trung trực của $$TA, TB, TC$$. Dễ thấy do $$TA, TB, TC$$ lệch nhau góc $$120^\circ$$ nên tam giác $$XYZ$$ đều. Từ đó chỉ cần chứng minh $$G$$ là trọng tâm tam giác $$XYZ$$ thì hiển nhiên $$G$$ cách đều các đường thẳng $$YZ, ZX, XY$$ (cũng chính là trung trực $$TA, TB, TC$$). Xét vector

$$\overrightarrow{u} = \overrightarrow{AX} + \overrightarrow{CY} + \overrightarrow{BZ}.$$

Quay các vector $$\overrightarrow{AX}, \overrightarrow{CY}, \overrightarrow{BZ}$$ góc $$30^\circ$$ cùng chiều kim đồng hồ thì các vector nhận được lần lượt là $$\dfrac{\overrightarrow{AC}}{\sqrt{3}}, \dfrac{\overrightarrow{CB}}{\sqrt{3}}, \dfrac{\overrightarrow{BA}}{\sqrt{3}}$$. Hiển nhiên tổng

$$\frac{\overrightarrow{AC}}{\sqrt{3}} + \frac{\overrightarrow{CB}}{\sqrt{3}} + \frac{\overrightarrow{BA}}{\sqrt{3}} = \overrightarrow{0},$$

ta suy ra $$\overrightarrow{u} = \overrightarrow{0}$$. Nói cách khác, các tam giác $$ABC$$ và $$XYZ$$ có cùng trọng tâm, do đó $$G$$ là trọng tâm tam giác $$XYZ$$.

*Bình luận.* Phép quay vector là phương án rất tốt để tiếp cận bài toán này. Nếu không dùng phép quay vector, bạn đọc cũng có thể chứng minh bài toán theo cách vẽ đường phụ, dùng tính chất của trọng tâm tam giác cách mỗi đỉnh bằng $$\frac{2}{3}$$ độ dài trung tuyến ứng với đỉnh đó.

**Bài toán 7.** Gọi $$T$$ là điểm Fermat–Torricelli của tam giác không cân $$ABC$$. Gọi $$H_a, H_b, H_c$$ tương ứng là trực tâm các tam giác $$TBC, TCA, TAB$$.

a) Chứng minh rằng $$T$$ là trọng tâm của tam giác $$H_a H_b H_c$$.

b) Gọi $$D, E, F$$ tương ứng là giao điểm của $$H_b H_c$$ và cạnh $$BC$$, $$H_c H_a$$ và cạnh $$CA$$, $$H_a H_b$$ và cạnh $$AB$$. Chứng minh rằng tam giác $$DEF$$ đều.

c) Chứng minh rằng các đường thẳng đi qua $$D, E, F$$ và tương ứng vuông góc với $$BC, CA, AB$$ đồng quy tại một điểm. Ký hiệu điểm đó là $$S$$.

d) Chứng minh rằng $$TS$$ song song với đường thẳng Euler của tam giác $$ABC$$.

![Hình minh họa Bài toán 7a](/public/pi/tap6-so06/figures/fig41-bai7a.svg)

*Lời giải.* a) Gọi $$M_a, M_b, M_c$$ lần lượt là trung điểm $$BC, CA, AB$$. Gọi $$X, Y, Z$$ là tâm ngoại tiếp các tam giác $$TBC, TCA, TAB$$. Theo bài toán 6, hai tam giác $$XYZ$$ và $$ABC$$ có cùng trọng tâm. Dễ thấy hai tam giác $$ABC$$ và $$M_a M_b M_c$$ có cùng trọng tâm nên tam giác $$XYZ$$ và $$M_a M_b M_c$$ có cùng trọng tâm. Vậy

$$\overrightarrow{TH_a} + \overrightarrow{TH_b} + \overrightarrow{TH_c} = 2\left(\overrightarrow{XM_a} + \overrightarrow{YM_b} + \overrightarrow{ZM_c}\right) = \overrightarrow{0}.$$

Hay $$T$$ là trọng tâm tam giác $$H_a H_b H_c$$.

b), c) Ta có bổ đề sau:

**Bổ đề.** *Cho tam giác $$ABC$$ với hai điểm $$P, Q$$ (nằm trong tam giác) đẳng giác đối với tam giác. Gọi $$K, L$$ lần lượt là trực tâm của các tam giác $$PCA, PAB$$. Gọi $$D$$ là hình chiếu vuông góc của $$Q$$ lên $$BC$$. Khi đó ba điểm $$K, D, L$$ thẳng hàng.*

![Hình minh họa Bổ đề Bài toán 7](/public/pi/tap6-so06/figures/fig42-bai7-bode.svg)

*Chứng minh.* Gọi giao điểm của $$PK, PL$$ với $$CA, AB$$ lần lượt $$E, F$$. Ta dễ thấy các cặp tam giác đồng dạng $$\triangle PBF \sim \triangle QBD$$ và $$\triangle PCE \sim \triangle QCD$$. Ta có biến đổi tỷ số như sau

$$\frac{DB}{DC} = \frac{DB}{DQ} \cdot \frac{DQ}{DC} = \frac{BF}{FP} \cdot \frac{PE}{EC} = \frac{BF}{EC} \cdot \frac{PA}{FP} \cdot \frac{PE}{PA} = \frac{BF}{EC} \cdot \frac{BL}{BF} \cdot \frac{CE}{CK} = \frac{BL}{CK}.$$

Kết hợp với $$BL \parallel CK$$, ta suy ra ba điểm $$K, D, L$$ thẳng hàng. Kết thúc chứng minh.

![Hình minh họa Bài toán 7b và 7c](/public/pi/tap6-so06/figures/fig43-bai7bc.svg)

Gọi $$S$$ là đẳng giác của $$T$$ trong tam giác $$ABC$$. Áp dụng bổ đề thì $$D, E, F$$ lần lượt là hình chiếu của $$S$$ trên các cạnh $$BC, CA, AB$$. Từ đó, bằng cách cộng góc đơn giản dễ chỉ ra tam giác $$DEF$$ đều. Hiển nhiên các đường thẳng qua $$D, E, F$$ vuông góc $$BC, CA, AB$$ đồng quy tại $$S$$.

d) Từ tính chất điểm đẳng giác, dễ thấy $$EF, FD, DE$$ lần lượt vuông góc với $$TA, TB, TC$$. Gọi $$X, Y, Z$$ lần lượt là tâm đường tròn ngoại tiếp các tam giác $$TBC, TCA, TAB$$, ta cũng dễ thấy $$YZ, ZX, XY$$ lần lượt vuông góc với $$TA, TB, TC$$. Từ đó hai tam giác $$DEF$$ và $$XYZ$$ có cạnh tương ứng song song nên $$DX, EY, FZ$$ đồng quy tại $$P$$. Xét phép vị tự $$\mathscr{H}_P$$ tâm $$P$$ biến tam giác $$DEF$$ thành $$XYZ$$. Tâm ngoại tiếp của $$DEF$$ là trung điểm $$J$$ của $$ST$$ biến thành tâm ngoại tiếp tam giác $$XYZ$$ cũng chính là trọng tâm $$G$$ của $$ABC$$ (theo Bài 4). (1)

![Hình minh họa Bài toán 7d](/public/pi/tap6-so06/figures/fig44-bai7d.svg)

Các đường thẳng từ $$Y, Z$$ vuông góc với $$CA, AB$$, cắt nhau tại tâm ngoại tiếp $$O$$ của $$ABC$$. Các đường vuông góc từ $$E, F$$ với $$CA, AB$$, cắt nhau tại $$S$$. Dễ thấy phép vị tự $$\mathscr{H}_P$$ biến $$E \mapsto Y, F \mapsto Z$$ do đó $$S \mapsto O$$. (2)

Từ (1) và (2), ta thu được phép vị tự $$\mathscr{H}_P$$ biến $$JS$$ (hay chính là $$TS$$) thành đường thẳng Euler $$GO$$ của $$ABC$$, do đó $$ST \parallel OG$$.

*Bình luận.* Đây là bài toán khá thú vị đề cập đến cả điểm Fermat và điểm liên hợp đẳng giác của điểm Fermat (điểm Isodynamic). Các câu a), b), c) để dùng cho câu d), các ý của bài toán chặt chẽ và liên kết nhau. Như vậy ta có thể tóm gọn ý của bài toán đó là trong một tam giác, đường thẳng nối điểm Fermat và điểm liên hợp đẳng giác của nó song song với đường thẳng Euler của tam giác.

**Bài toán 8.** Cho tam giác $$ABC$$ không cân có điểm Fermat–Torricelli là $$T$$. Gọi $$(N_a)$$ là đường tròn ngoại tiếp tam giác $$TBC$$. Lấy $$X$$ trên $$(N_a)$$ sao cho $$TX \perp BC$$. Gọi giao điểm của đoạn thẳng $$BC$$ và đường tròn ngoại tiếp tam giác $$TN_a X$$ là $$D$$. Định nghĩa tương tự các điểm $$Y, Z, E, F$$. Đối xứng của đường thẳng Euler của tam giác $$ABC$$ qua $$BC, CA, AB$$ theo thứ tự cắt $$XD, YE, ZF$$ tại $$P, Q, R$$. Chứng minh rằng $$AP \perp QR$$ khi và chỉ khi $$2BC^2 = AB^2 + AC^2$$.

Đây là bài toán khó nhất của kỳ thi. Lời giải của nó dựa vào một số kết quả trung gian sau mà chứng minh được để dành cho bạn đọc.

- **Bổ đề 1.** *Cho tam giác $$ABC$$ cân tại $$A$$ và điểm $$P$$ nằm trong tam giác sao cho $$\angle APB = \angle APC$$. Khi đó $$PB = PC$$.*
- **Bổ đề 2.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ với góc $$\angle A = 120^\circ$$ và phân giác ngoài $$AD$$. Đường tròn ngoại tiếp tam giác $$OAD$$ cắt $$(O)$$ tại $$E$$ khác $$A$$. Khi đó $$AE \perp BC$$.*
- **Bổ đề 3.** *Cho tam giác $$ABC$$ có điểm Fermat–Torricelli là $$T$$. Gọi $$(N_a)$$ là đường tròn ngoại tiếp tam giác $$TBC$$. Lấy $$X$$ trên $$(N_a)$$ sao cho $$TX \perp BC$$. Gọi giao điểm của đoạn thẳng $$BC$$ và đường tròn ngoại tiếp tam giác $$TN_a X$$ là $$D$$. Khi đó $$XD$$ và đường thẳng Euler của tam giác $$TBC$$ đối xứng nhau qua $$BC$$.*
- **Bổ đề 4.** *Cho tam giác $$ABC$$ có điểm Fermat–Torricelli là $$T$$. Đường thẳng Euler của tam giác $$TBC$$ đi qua trọng tâm của tam giác $$ABC$$.*
- **Bổ đề 5.** *Cho tam giác $$ABC$$ có trọng tâm $$G$$. Gọi $$P, Q, R$$ là đối xứng của $$G$$ qua $$BC, CA, AB$$. Khi đó $$AP \perp QR$$ khi và chỉ khi $$AB = AC$$ hoặc $$2BC^2 = AB^2 + AC^2$$.*

*Trở lại bài toán.* Theo các bổ đề 3 và bổ đề 4 thì $$P$$ là đối xứng của trọng tâm $$G$$ của tam giác qua $$BC$$. Tương tự $$Q, R$$ là đối xứng của $$G$$ qua $$CA, AB$$. Theo bổ đề 5, $$AP \perp QR$$ khi và chỉ khi $$AB^2 + AC^2 = 2BC^2$$ (do ta đã giả sử tam giác $$ABC$$ không cân). Đó là điều phải chứng minh.

## Tài liệu

1. P. Ransom, *Torricelli 2013*, available at [https://leransom.files.wordpress.com/2013/06/fermat-point.pdf](https://leransom.files.wordpress.com/2013/06/fermat-point.pdf).
2. J. A. Lester, *Triangles III: Complex triangle functions*, Aequationes Mathematicae, volume 53, p. 4–35, 1997.
3. B. Grünbaum, *Is Napoleon’s Theorem Really Napoleon’s Theorem?*, Amer. Math. Monthly, 119(6), p. 495–501.
4. N. I. Beluhov, *An elementary proof of Lester’s theorem*, Journal of Classical Geometry, p. 53–58.
5. P. Yiu, *The uses of homogeneous barycentric coordinates in plane euclidean geometry*, Int. J. Math. Educ. Sci. Technol., 31 (2000), p. 569–602.
6. J. Krarup and S. Vajda, *On Torricelli’s geometrical solution to a problem of Fermat*, IMA J. Math. Appl. Bus. Indust., 8 (1997), p. 215–224.
7. A. Bogomolny, *The Fermat Point and Generalizations*, from Interactive Mathematics Miscellany and Puzzles, available at [https://www.cut-the-knot.org/Generalization/fermat_point.shtml](https://www.cut-the-knot.org/Generalization/fermat_point.shtml).
8. S. Gueron and R. Tessler, *The Fermat–Steiner problem*, Amer. Math. Monthly, 109(5) (2002), p. 443–451.
9. F. Abi-Khuzam, *Geometric inequalities via a general weighted Fermat–Torricelli problem*, J. Geom., 105 (2014), p. 445–456.
10. T. Q. Hung, N. T. Dung, *Generalizations of Fermat–Torricelli Problem*, J. Geom. Graph., 25(1) (2021), p. 61–80.
11. N. M. Ha, *Extending the Fermat–Torricelli Problem*, Math. Gaz., 86(506) (2002), pp. 316–322.
12. T. V. Tan, *An Extension of the Fermat–Torricelli Problem*, Taiwanese J. Math., 14(2) (2010), pp. 735–744.
13. C. Kimberling, *Fermat Points*, available at [http://faculty.evansville.edu/ck6/tcenters/class/fermat.html](http://faculty.evansville.edu/ck6/tcenters/class/fermat.html).
14. E. W. Weisstein, *Fermat Points*, from MathWorld–A Wolfram Web Resource, available at [https://mathworld.wolfram.com/FermatPoints.html](https://mathworld.wolfram.com/FermatPoints.html).
15. P. Yiu, *On the Fermat Lines*, Forum Geom., 5 (2005), p. 73–81.
16. C. Moris, *A Note on the Fermat–Torricelli Point of a Class of Polygon*, Forum Geom., 14 (2014), p. 127–128.
17. T. Mansour and M. Shattuck, *Some Monotonicity Results Related to the Fermat Point of a Triangle*, Forum Geom., 16 (2016), p. 355–366.
18. C. Kimberling, *Encyclopedia of Triangle Centers: X(13)=1st Isogonic Center*, available at [http://faculty.evansville.edu/ck6/encyclopedia/ETC.html#X13](http://faculty.evansville.edu/ck6/encyclopedia/ETC.html#X13).
19. C. Kimberling, *Encyclopedia of Triangle Centers: X(14)=2nd Isogonic Center*, available at [http://faculty.evansville.edu/ck6/encyclopedia/ETC.html#X14](http://faculty.evansville.edu/ck6/encyclopedia/ETC.html#X14).
