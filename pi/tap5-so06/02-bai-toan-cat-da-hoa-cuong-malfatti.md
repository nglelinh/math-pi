---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "bai-toan-cat-da-hoa-cuong-malfatti"
section: "Đường vào Toán học"
title: "Bài toán cắt đá hoa cương Malfatti"
author: "Hoàng Minh Quân, Tạ Duy Phượng, Đàm Thị Phương Thúy"
pages: "8-14"
lang: vi
permalink: /pi/tap5-so06/bai-toan-cat-da-hoa-cuong-malfatti/
---

*¹ Giáo viên trường Trung học Phổ thông chuyên Nguyễn Huệ, Hà Đông, Hà Nội.*  
*² Cộng tác viên Viện Toán học.*  
*³ Giáo viên trường Trung học Phổ thông Bắc Sơn, Hòa Bình.*

## 1. Lịch sử bài toán cắt đá hoa cương Malfatti

Năm 1803, Giovanni Francesco Giuseppe Malfatti — một nhà toán học người Ý (26.09.1731 – 09.10.1807) — đã phát biểu bài toán sau đây: *Cho một khối đá hoa cương hình lăng trụ tam giác, hãy cắt từ khối đá đó ba hình trụ không chườm lên nhau có cùng chiều cao bằng chiều cao khối đá và có tổng thể tích lớn nhất có thể.* Bài toán này dẫn đến một bài toán hình học phẳng như sau: *Hãy cắt từ một tam giác đã cho ba hình tròn không chườm lên nhau và có tổng diện tích lớn nhất.* Bài toán này được gọi là *bài toán cắt đá hoa cương Malfatti* (xem [8]).

![Hình 2. Minh họa bài toán cắt đá hoa cương Malfatti và phiên bản hình học phẳng](/public/pi/tap5-so06/figures/fig07-malfatti-3d-2d.svg)

*Hình 2. Minh họa bài toán cắt đá hoa cương Malfatti và phiên bản hình học phẳng.*

Malfatti và nhiều người khác cho rằng lời giải của bài toán phải là ba hình tròn tiếp xúc nhau từng đôi một và mỗi hình tròn phải tiếp xúc với hai cạnh của tam giác. Các hình tròn thỏa mãn tính chất trên sau này được gọi là *hình tròn Malfatti*. Như vậy, thay vì giải bài toán gốc, Malfatti đã giải bài toán: *Dựng ba hình tròn sao cho mỗi hình tròn tiếp xúc với hai hình tròn còn lại và tiếp xúc với hai cạnh của tam giác.*

Trường hợp tam giác cân đã được nhà toán học người Thụy Sĩ Jacob Bernoulli xem xét từ trước. Năm 1826 nhà toán học người Thụy Sĩ Jakob Steiner đã tìm ra một cách dựng “tinh tế” hơn đối với một tam giác cho trước. Nhiều nhà toán học khác như Julius Plücker, Eugène Charles Catalan, Arthur Cayley và Rudolf Friedrich Alfred Clebsch cũng quan tâm nghiên cứu giải bài toán Malfatti. Nhưng tất cả đều cùng suy nghĩ như Malfatti, đều cho rằng mỗi đường tròn tiếp xúc với hai cạnh của tam giác. Trong một thời gian dài không ai nghi ngờ lời giải của Malfatti. Đến năm 1930, H. Lob và H. W. Richmond đã phát hiện ra rằng: *Các hình tròn Malfatti không phải là lời giải của bài toán Malfatti.* Trong [6], Lob và Richmond nhận xét rằng trong trường hợp tam giác đều thì hình tròn nội tiếp tam giác cùng với hai hình tròn nhỏ nằm trong các góc có tổng diện tích lớn hơn các đường tròn Malfatti. Cụ thể, Lob và Richmond xây dựng ba hình tròn, trong đó hình tròn lớn nhất nội tiếp tam giác và tiếp xúc với hai hình tròn còn lại, hai hình tròn nhỏ nội tiếp trong hai góc của tam giác đều và tiếp xúc với hình tròn lớn (xem Hình 3, phải). Tỷ lệ phủ của các hình tròn trong lời giải của Lob–Richmond là

$$\frac{11\sqrt{3}}{81}\pi \approx 73{,}9\%.$$

Trong khi đó, tỷ lệ phủ của lời giải của Malfatti trong tam giác đều là

$$\left(\sqrt{3} - \frac{3}{2}\right)\pi \approx 72{,}9\%.$$

Tỷ lệ phủ chỉ tăng $$1\%$$ nhưng phát hiện của Lob và Richmond thật ấn tượng!

![Hình 3. Lời giải của Malfatti (trái) và Lob–Richmond (phải) trong trường hợp tam giác đều](/public/pi/tap5-so06/figures/fig08-malfatti-vs-lob-richmond.svg)

*Hình 3. Lời giải của Malfatti (trái) và Lob–Richmond (phải) trong trường hợp tam giác đều.*

Năm 1965, nhà toán học người Mỹ Howard Whitley Eves tìm ra điều ấn tượng hơn: Nếu tam giác vuông đã cho dài và hẹp, bằng mắt thường cũng có thể thấy lời giải của Malfatti là không đúng. Các hình tròn kề nhau (như trong Hình 4) có tổng diện tích xấp xỉ $$50\%$$, một tỷ lệ lớn hơn so với lời giải của Malfatti (như trong Hình 5, có độ phủ vào khoảng $$35\%$$).

![Hình 4 và Hình 5. Lời giải của Eves và của Malfatti trong trường hợp tam giác vuông](/public/pi/tap5-so06/figures/fig09-eves-vs-malfatti-vuong.svg)

*Hình 4 và Hình 5. Lời giải của Eves và của Malfatti trong trường hợp tam giác vuông.*

Như vậy, các đường tròn Malfatti không phải là lời giải tối ưu của bài toán Malfatti. Năm 1967, Michael Goldberg đã khẳng định trong [5] rằng lời giải của Malfatti không đúng với bất kể hình dạng của tam giác nào được chọn! Đó thực sự là *một tiếng sét giữa trời quang!* Lời giải đúng luôn sử dụng đường tròn nội tiếp của tam giác ban đầu như một trong ba đường tròn, cụ thể là một trong các đường tròn sẽ luôn tiếp xúc với tất cả các cạnh của tam giác. Cấu hình như vậy được minh họa trong Hình 6. Một chứng minh toán học hoàn chỉnh cho tính tối ưu của các cấu hình này được đưa ra lần đầu tiên bởi Victor Abramovich Zalgaller và G. A. Loss trong [7] năm 1994.

![Hình 6. Cấu hình lời giải tối ưu cho bài toán Malfatti](/public/pi/tap5-so06/figures/fig10-cau-hinh-toi-uu.svg)

*Hình 6. Cấu hình lời giải tối ưu cho bài toán Malfatti.*

Năm 2016, nhà toán học Mông Cổ Rentsen Enkhbat đã sử dụng phương pháp tối ưu toàn cục xây dựng thuật toán hội tụ giải bài toán Malfatti cho ba hình tròn (xem [2]) và cùng với đồng nghiệp giải bài toán Malfatti suy rộng với bốn hình tròn (xem [3]). Sau đó, ông tiếp tục mở rộng bài toán Malfatti cho $$n$$ hình tròn trên mặt phẳng và cho $$n$$ hình cầu trong không gian (xem [4]).

## 2. Lời giải của Malfatti

Cho rằng lời giải của bài toán cắt đá hoa cương Malfatti phải là ba hình tròn đôi một tiếp xúc nhau và mỗi hình tròn trong đó phải tiếp xúc với hai cạnh của tam giác, Malfatti đã đề xuất phương pháp đại số kết hợp hình học để dựng ba hình tròn như vậy. Mục này tóm lược lời giải của Malfatti được trình bày trong [8] *(vì lý do lịch sử, chúng tôi giữ nguyên các ký hiệu và hình vẽ trong công trình gốc của Malfatti)*.

Cho tam giác $$ABV$$ và $$L, I, M$$ là tiếp điểm của đường tròn tâm $$C$$ nội tiếp tam giác trên $$AV, AB, BV$$. Đặt $$AI = s$$, $$BI = t$$, $$VL = u$$ và $$r$$ là bán kính của hình tròn nội tiếp tam giác $$ABV$$. Gọi $$P$$ và $$Q$$ là hai điểm nằm trên đoạn $$AB$$, các đường thẳng qua $$P$$ và $$Q$$ vuông góc với $$AB$$ cắt đường phân giác của góc $$A$$ và góc $$B$$ lần lượt tại $$K$$ và $$O$$. Giả sử các đường tròn tâm $$O$$ và $$K$$ có bán kính lần lượt là $$OQ$$ và $$KP$$ tiếp xúc nhau. Đặt $$AP = m$$, $$BQ = n$$, $$KP = x$$, $$OQ = y$$. Ta xét trường hợp $$x > y$$ như mô tả trên Hình 7 (trường hợp $$x < y$$ tương tự). Gọi $$N$$ là giao điểm với $$KP$$ của đường thẳng qua $$O$$ song song với $$AB$$. Khi đó, áp dụng định lý Pythagoras cho tam giác vuông $$KNO$$ ta có

$$NO = \sqrt{KO^2 - NK^2} = \sqrt{(x+y)^2 - (x-y)^2} = 2\sqrt{xy}.$$

![Hình 7. Hình dựng trong chứng minh của Malfatti](/public/pi/tap5-so06/figures/fig11-malfatti-dung-hinh.svg)

*Hình 7. Hình dựng trong chứng minh của Malfatti.*

Mà $$NO = PQ = AB - AP - BQ = s + t - m - n$$, nên ta có

$$2\sqrt{xy} = s + t - m - n. \qquad (1)$$

Tương tự với cặp đường tròn có tâm là $$K$$ và $$S$$ cùng cặp đường tròn có tâm $$S$$ và $$O$$, ta có

$$2\sqrt{xz} = s + u - m - p, \qquad 2\sqrt{zy} = t + u - n - p, \qquad (2)$$

trong đó $$p = VR$$, $$z = RS$$. Từ sự đồng dạng của tam giác $$AIC$$ với tam giác $$APK$$, ta nhận được

$$x = \frac{rm}{s}. \qquad (3)$$

Chứng minh tương tự ta có

$$y = \frac{rn}{t}, \qquad z = \frac{rp}{u}. \qquad (4)$$

Thay các biểu thức tìm được cho $$x, y, z$$ trong phương trình $$(3), (4)$$ vào $$(1), (2)$$ ta thu được một hệ phương trình theo các ẩn số $$m, n, p$$. Malfatti đã chỉ ra rằng hệ phương trình này có nghiệm tường minh như sau:

$$\begin{cases} m = \dfrac{1}{2}\left(s + t + u - r + \sqrt{r^2 + s^2} - \sqrt{r^2 + t^2} - \sqrt{r^2 + u^2}\right) \\ n = \dfrac{1}{2}\left(s + t + u - r + \sqrt{r^2 + t^2} - \sqrt{r^2 + s^2} - \sqrt{r^2 + u^2}\right) \\ p = \dfrac{1}{2}\left(s + t + u - r + \sqrt{r^2 + u^2} - \sqrt{r^2 + t^2} - \sqrt{r^2 + s^2}\right) \end{cases} \qquad (I)$$

Thật vậy, do vai trò của các tham số là như nhau, ta chỉ cần chứng minh rằng giá trị của $$m$$ và $$n$$ xác định theo $$(I)$$ thỏa mãn $$(1)$$, tức là cần chỉ ra rằng

$$2\sqrt{xy} = r - u + \sqrt{r^2 + u^2}.$$

Theo $$(3)$$ và $$(4)$$, đẳng thức này tương đương với

$$4mn\frac{r^2}{st} = \left(r - u + \sqrt{r^2 + u^2}\right)^2,$$

hay

$$mn = \frac{st(u^2 + r^2 - ur)}{2r^2} + \frac{st(r - u)}{2r^2}\sqrt{r^2 + u^2}.$$

Đẳng thức này nhận được bằng cách nhân tương ứng các vế của hai đẳng thức đầu tiên trong $$(I)$$ và sử dụng các kết quả sau để rút gọn vế phải:

$$(i)\; s + t + u = \frac{stu}{r^2}.$$

$$(ii)\; \sqrt{r^2 + t^2}\sqrt{r^2 + s^2} = \frac{(st - r^2)\sqrt{r^2 + u^2}}{r}.$$

Để chứng minh $$(i)$$, ta chú ý rằng

$$\frac{u}{r} = \frac{VL}{OL} = \cot(V/2) = \tan\frac{A+B}{2} = \frac{\tan(A/2) + \tan(B/2)}{1 - \tan(A/2)\tan(B/2)} = \frac{\frac{r}{s} + \frac{r}{t}}{1 - \frac{r}{s}\frac{r}{t}} = \frac{r(s+t)}{st - r^2}.$$

Như vậy ta nhận được

$$u = \frac{r^2(s+t)}{st - r^2}. \qquad (5)$$

Từ đây suy ra $$r^2(s+t) = stu - r^2u$$ và đẳng thức này tương đương với $$(i)$$. Để chứng minh $$(ii)$$, bình phương hai vế $$(5)$$ rồi cộng hai vế với $$r^2$$ ta được

$$r^2 + u^2 = r^2\left(1 + \frac{r^2(s+t)^2}{(st - r^2)^2}\right) = \frac{r^2(r^2 + s^2)(r^2 + t^2)}{(st - r^2)^2}.$$

Đẳng thức này tương đương với $$(ii)$$.

Dựa theo $$(I)$$ Malfatti dựng các đoạn $$AP, BQ, VR$$, và từ đó dựng ba đường tròn Malfatti như sau. Ta có

$$2AP = 2m = s + t + u - r + \sqrt{r^2 + s^2} - \sqrt{r^2 + t^2} - \sqrt{r^2 + u^2},$$

trong đó $$s + t + u$$ chính là nửa chu vi của tam giác $$ABV$$. Gọi $$X$$ là giao điểm của đường tròn nội tiếp tam giác $$ABV$$ với đường phân giác $$AC$$. Khi đó $$AX = AC - r = \sqrt{r^2 + s^2} - r$$. Trên đường thẳng $$AB$$ kéo dài về phía $$B$$ lấy một điểm $$a$$ sao cho $$Ba = u$$. Khi ấy ta có

$$Aa = AI + IB + Ba = s + t + u.$$

Sau đó trên đường thẳng ấy lấy tiếp điểm $$b$$ sao cho $$ab = AX$$. Khi ấy ta có

$$Ab = Aa + ab = s + t + u + \sqrt{r^2 + s^2}.$$

Vì độ dài $$BC$$ và $$VC$$ tương ứng bằng $$\sqrt{r^2 + t^2}$$ và $$\sqrt{r^2 + u^2}$$, nên từ điểm $$b$$ dựng liên tiếp hai đoạn bằng $$BC$$ và $$VC$$ ngược hướng $$Ab$$ ta được điểm $$E$$. Từ kết quả này, suy ra $$AE = 2m$$. Đường thẳng qua trung điểm $$P$$ của $$AE$$ cắt đường phân giác $$AC$$ của góc $$A$$ tại $$K$$. Khi đó $$K$$ là tâm của một trong ba hình tròn đang tìm với bán kính là $$PK$$. Hai hình tròn còn lại dựng tương tự.

Trong trường hợp tam giác $$ABV$$ cân, Malfatti nhận xét rằng có hai hình tròn cần tìm bằng nhau. Đường nối tâm $$OK$$ của hai hình tròn đó song song với $$AB$$ cắt đường cao $$VI$$ tại $$L$$ là điểm chung của hai đường tròn đó. Để xác định bán kính của các hình tròn bằng nhau này, có thể dựng đường phân giác của $$\angle AIC$$ cắt đường phân giác $$AC$$ tại $$K$$. Khi đó $$K$$ là tâm hình tròn cần tìm. Gọi $$P$$ là chân đường vuông góc hạ từ $$K$$ xuống $$AB$$ thì $$KP$$ chính là bán kính của hai hình tròn bằng nhau. Đường thẳng qua $$K$$ song song với cạnh $$AB$$ cắt đường phân giác góc $$B$$ tại $$O$$. Khi đó, $$O$$ cũng là tâm của một trong các hình tròn cần tìm. Đường tròn thứ ba có thể dựng theo điều kiện tiếp xúc trước đó.

Trường hợp khi $$ABV$$ là tam giác đều, Malfatti đưa ra cách tìm tâm của ba đường tròn theo cách của Luigi Gozzi — một học trò của ông — như sau. Lấy điểm $$S$$ thuộc đường cao $$VI$$ sao cho $$AI = SI$$, với tâm $$C$$ của đường tròn nội tiếp tam giác, dựng đường tròn tâm $$C$$ bán kính $$CS$$ cắt ba đường phân giác $$CV, AC, CB$$ lần lượt tại $$S, K, O$$. Khi đó $$S, K, O$$ là tâm của ba đường tròn cần tìm. Gọi $$T, R, P, Q, M, Z$$ lần lượt là hình chiếu của các tâm lên các cạnh $$VA, AB, BV$$. Khi đó ta có $$KT = KP = OQ = OM = SZ = SR$$.

## 3. Mô hình tối ưu toàn cục cho bài toán Malfatti

Năm 2016, trong [2] Rentsen Enkhbat đã phát biểu bài toán Malfatti dưới dạng một bài toán tối ưu toàn cục và qua đó xây dựng thuật toán hội tụ giải bài toán Malfatti. Mô hình tối ưu toàn cục của Enkhbat cho bài toán Malfatti được xây dựng như sau.

Kí hiệu $$B(x, z)$$ là một hình tròn có tâm $$x \in \mathbb{R}^2$$ và bán kính $$z \in \mathbb{R}_+$$, tức là

$$B(x, z) = \{y \in \mathbb{R}^2 \mid \lVert y - x \rVert \le z\}.$$

Mỗi tam giác $$D \in \mathbb{R}^2$$ có dạng

$$D = \{x \in \mathbb{R}^2 \mid \langle a^i, x \rangle \le b_i, \; a^i \in \mathbb{R}^2, \; b_i \in \mathbb{R}, \; i = 1, 2, 3\},$$

ở đây $$\langle \cdot, \cdot \rangle$$ biểu thị cho tích vô hướng của hai vec-tơ trong $$\mathbb{R}^2$$ và $$\lVert \cdot \rVert$$ là chuẩn Ơclit, $$a^i$$ không cùng phương với $$a^j$$ khi $$i, j = 1, 2, 3, i \neq j$$. Enkhbat đã chứng minh trong [2] rằng hình tròn $$B(x, z)$$ nằm trong tam giác $$D$$ khi và chỉ khi

$$\langle a^i, x \rangle + z\lVert a^i \rVert \le b_i \qquad (i = 1, 2, 3).$$

Enkhbat đã xây dựng các điều kiện nội tiếp của ba hình tròn trong tam giác theo ba trường hợp.

- **Trường hợp 1:** Ba đường tròn đôi một tiếp xúc ngoài.
- **Trường hợp 2:** Một đường tròn tiếp xúc hai đường tròn còn lại và các tâm đường tròn này thẳng hàng.
- **Trường hợp 3:** Một trong ba đường tròn tiếp xúc hai đường tròn khác và các tâm đường tròn này không thẳng hàng, đồng thời hai đường tròn còn lại không cắt nhau.

Gọi $$u(x_1, x_2)$$, $$v(x_4, x_5)$$, $$p(x_7, x_8)$$ là các tâm của 3 đường tròn nội tiếp một tam giác $$D$$. Gọi $$x_3, x_6, x_9$$ lần lượt là bán kính của 3 đường tròn đó. Mô hình tối ưu toàn cục cho bài toán Malfatti trong Trường hợp 1 như sau.

$$\max \quad f := \pi(x_3^2 + x_6^2 + x_9^2) \qquad (6)$$

với điều kiện

$$\begin{aligned}
\langle a^i, u \rangle + x_3\lVert a^i \rVert &\le b_i \quad (i = 1, 2, 3) && (7) \\
\langle a^i, v \rangle + x_6\lVert a^i \rVert &\le b_i \quad (i = 1, 2, 3) && (8) \\
\langle a^i, p \rangle + x_9\lVert a^i \rVert &\le b_i \quad (i = 1, 2, 3) && (9) \\
(x_4 - x_1)^2 + (x_5 - x_2)^2 &= (x_3 + x_6)^2 && (10) \\
(x_7 - x_1)^2 + (x_8 - x_2)^2 &= (x_3 + x_9)^2 && (11) \\
(x_7 - x_4)^2 + (x_8 - x_5)^2 &= (x_6 + x_9)^2 && (12) \\
x_1, x_2, x_4, x_5, x_7, x_8 &\in \mathbb{R} && (13) \\
x_3, x_6, x_9 &\in \mathbb{R}_+. && (14)
\end{aligned}$$

Hàm mục tiêu $$f$$ trong $$(6)$$ tính tổng diện tích của 3 hình tròn. Ràng buộc $$(7)\text{--}(9)$$ đặc trưng cho điều kiện nội tiếp của ba hình tròn với tam giác, trong khi các ràng buộc $$(10)\text{--}(14)$$ tương ứng với Trường hợp 1. Đối với Trường hợp 2, ta thay ràng buộc $$(12)$$ bởi

$$(x_7 - x_4)^2 + (x_8 - x_5)^2 = (x_6 + 2x_3 + x_9)^2. \qquad (15)$$

Đối với Trường hợp 3, ràng buộc $$(12)$$ được thay bởi

$$(x_7 - x_4)^2 + (x_8 - x_5)^2 \ge (x_6 + x_9)^2. \qquad (16)$$

Kí hiệu $$S_1$$ là miền khả thi của mô hình trong Trường hợp 1, tức là tập hợp tất cả các điểm $$x = (x_1, \dots, x_9) \in \mathbb{R}^9$$ thỏa mãn các ràng buộc $$(7)\text{--}(13)$$. Tương tự, ký hiệu $$S_2$$ là miền khả thi của mô hình trong Trường hợp 2, và $$S_3$$ là miền khả thi của mô hình trong Trường hợp 3. Lời giải cho bài toán Malfatti được xác định bởi nghiệm tối ưu của bài toán

$$f^* = \max\left\{\max_{x \in S_1} f(x), \; \max_{x \in S_2} f(x), \; \max_{x \in S_3} f(x)\right\}.$$

Để minh họa, chúng ta xét tam giác với các đỉnh $$A(0,0)$$, $$B(3,4)$$ và $$C(8,6)$$. Trong Trường hợp 1 ta có mô hình tối ưu toàn cục như sau cho bài toán Malfatti đối với tam giác $$ABC$$.

$$\max \quad f = \pi(x_3^2 + x_6^2 + x_9^2)$$

với điều kiện

$$\begin{aligned}
-4x_1 + 3x_2 + 5x_3 &\le 0 \\
6x_1 - 8x_2 + 10x_3 &\le 0 \\
-2x_1 + 5x_2 + \sqrt{29}x_3 &\le 14 \\
-4x_4 + 3x_5 + 5x_6 &\le 0 \\
6x_4 - 8x_5 + 10x_6 &\le 0 \\
-2x_4 + 5x_5 + \sqrt{29}x_6 &\le 14 \\
-4x_7 + 3x_8 + 5x_9 &\le 0 \\
6x_7 - 8x_8 + 10x_9 &\le 0 \\
-2x_7 + 5x_8 + \sqrt{29}x_9 &\le 14 \\
(x_4 - x_1)^2 + (x_5 - x_2)^2 - (x_3 + x_6)^2 &= 0 \\
(x_7 - x_1)^2 + (x_8 - x_2)^2 - (x_3 + x_9)^2 &= 0 \\
(x_7 - x_4)^2 + (x_8 - x_5)^2 - (x_6 + x_9)^2 &= 0 \qquad (*) \\
x_1, x_2, x_4, x_5, x_7, x_8 &\in \mathbb{R} \\
x_3, x_6, x_9 &\in \mathbb{R}_+.
\end{aligned}$$

![Hình 10. Minh họa kết quả mô hình của Enkhbat](/public/pi/tap5-so06/figures/fig12-enkhbat-3-truong-hop.svg)

*Hình 10. Minh họa kết quả mô hình của Enkhbat.*

Đối với Trường hợp 2, ta thay thế biểu thức $$(*)$$ bởi

$$(x_7 - x_4)^2 + (x_8 - x_5)^2 - (x_6 + 2x_3 + x_9)^2 = 0.$$

Đối với Trường hợp 3, biểu thức $$(*)$$ được thay thế bởi

$$(x_7 - x_4)^2 + (x_8 - x_5)^2 - (x_6 + x_9)^2 \ge 0.$$

Sử dụng các công cụ giải tối ưu toàn cục trên MATLAB đối với ví dụ này, ta được kết quả như minh họa trong Hình 10. Kết quả trong Trường hợp 3 của ví dụ này cho độ phủ lớn nhất, với tổng diện tích các hình tròn là $$3{,}192$$ (so với $$2{,}796$$ trong Trường hợp 2 và $$2{,}446$$ trong Trường hợp 1). Như vậy, lời giải tối ưu cho bài toán Malfatti trong ví dụ này là cấu hình trong kết quả của Trường hợp 3.

Bạn đọc quan tâm đến bài toán mở rộng có thể tham khảo [3], [4]. Bạn đọc quan tâm đến lịch sử bài toán Malfatti có thể tìm hiểu qua [1].

### Tài liệu

[1] M. Andreata, A. Bezdek, and J. P. Boronski. The problem of Malfatti: Two centuries of debate. *The Mathematical Intelligencer*, 33(11) : 72–76, 2011.  
[2] R. Enkhbat. Global optimization approach to Malfatti's problem. *Journal of Global Optimization*, 65(1) : 33–39, 2016.  
[3] R. Enkhbat and M. Barkova. Global search method for solving Malfatti's four-circle problem. *The Bulletin of Irkutsk State University. Series Mathematics*, 15 : 38–49, 2016.  
[4] R. Enkhbat, E. A. Finkelstein, A. S. Anikin, and A. Y. Gornov. Global optimization reduction of generalized Malfatti's problem. *Numerical Algebra, Control and Optimization*, 7(2) : 211–221, 2017.  
[5] M. Goldberg. On the original Malfatti problem. *Mathematics Magazine*, 40(5) : 241–247, 1967.  
[6] H. Lob and H. W. Richmond. On the solutions of Malfatti problem for a triangle. *Proceedings of the London Mathematical Society*, 30(1) : 287–304, 1930.  
[7] V. A. Zalgaller and G. A. Loss. The solution of Malfatti's problem. *Journal of Mathematical Sciences*, 72(4) : 3163–3177, 1994.  
[8] G. F. Malfatti. Memoria sopra un problema stereotomico. *Memorie di matematica e di fisica della Società Italiana delle Scienze*, X(I) : 235–244, 1803.
