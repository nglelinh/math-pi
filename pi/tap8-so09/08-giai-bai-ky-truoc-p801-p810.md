---
layout: pi_article
issue_slug: "tap8-so09"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P801–P810)"
pages: "23–32"
lang: vi
permalink: /pi/tap8-so09/giai-bai-ky-truoc-p801-p810/
---

## P801 *(Mức B)*

Bác An có một mảnh đất hình chữ nhật kích thước $$25\text{ m} \times 35\text{ m}$$, trong đó có ba khu vườn trồng hoa hình tròn có đường kính $$5\text{ m}$$. Chứng minh rằng, cho dù ba khu vườn đó nằm ở vị trí nào trong mảnh đất, bác An vẫn có thể làm thêm một khu vườn hình chữ nhật có kích thước $$10\text{ m} \times 15\text{ m}$$, trên mảnh đất ấy.

**Lời giải** *(phỏng theo ý giải của bạn Trần Thị Phương Thảo, lớp 10T1, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp).*

Xét bốn mảnh đất con hình chữ nhật, kích thước $$10\text{ m} \times 15\text{ m}$$, nằm ở bốn góc của mảnh đất của bác An (xem hình dưới đây).

![Bốn mảnh đất con 10m × 15m nằm ở bốn góc của mảnh đất 25m × 35m](/public/pi/tap8-so09/figures/fig07-p801-manh-dat-25x35.svg)

Do mảnh đất của bác An có kích thước $$25\text{ m} \times 35\text{ m}$$, nên hai mảnh đất con tùy ý (trong bốn mảnh đang xét) cách nhau tối thiểu $$5\text{ m}$$. Vì thế, mỗi khu vườn hoa hình tròn đường kính $$5\text{ m}$$ chỉ có thể có phần chung với tối đa một mảnh đất con. Suy ra, ba khu vườn hoa như vậy chỉ có thể có phần chung với tối đa ba mảnh đất con. Do đó, có ít nhất một mảnh đất con không có phần chung với bất cứ vườn hoa hình tròn nào, trong số các vườn hoa hình tròn có trên mảnh đất của bác An. Từ đây, hiển nhiên ta có điều phải chứng minh theo yêu cầu đề bài.

*Bình luận và Nhận xét (Nguyễn Khắc Minh):* Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

---

## P802 *(Mức B)*

Biết rằng, phương trình $$x^4 + x - 1 = 0$$ có đúng hai nghiệm thực phân biệt. Chứng minh rằng, tổng của hai nghiệm đó là nghiệm của phương trình $$x^6 + 4x^2 - 1 = 0$$.

**Lời giải** *(của người chấm bài).*

Gọi $$a, b$$ là hai nghiệm thực phân biệt của phương trình $$x^4 + x - 1 = 0$$, ta có:

$$\begin{aligned}
a^4 + a - 1 &= 0, \tag{1} \\
b^4 + b - 1 &= 0. \tag{2}
\end{aligned}$$

Lấy $$(1)$$ trừ $$(2)$$, vế theo vế, ta được:

$$a^4 - b^4 + a - b = 0. \tag{3}$$

Ta có:

$$(3) \iff (a - b)\left((a + b)(a^2 + b^2) + 1\right) = 0 \iff (a + b)(a^2 + b^2) + 1 = 0 \quad (\text{do } a \ne b). \tag{4}$$

Từ $$(4)$$, hiển nhiên suy ra $$a + b \ne 0$$; do đó

$$a^2 + b^2 = -\frac{1}{a + b}. \tag{5}$$

Lấy $$(1)$$ cộng $$(2)$$, vế theo vế, ta được:

$$a^4 + b^4 + a + b - 2 = 0. \tag{6}$$

Ta có:

$$(6) \iff (a^2 + b^2)^2 - 2a^2 b^2 + a + b - 2 = 0 \iff \frac{1}{(a + b)^2} - 2a^2 b^2 + a + b - 2 = 0 \quad (\text{do } (5)). \tag{7}$$

Lại có:

$$(4) \iff (a + b)\left((a + b)^2 - 2ab\right) + 1 = 0 \iff ab = \frac{(a + b)^3 + 1}{2(a + b)} \quad (\text{do } a + b \ne 0). \tag{8}$$

Thế $$(8)$$ vào $$(7)$$, ta được:

$$\frac{1}{(a + b)^2} - \frac{\left((a + b)^3 + 1\right)^2}{2(a + b)^2} + a + b - 2 = 0. \tag{9}$$

Ta có:

$$(9) \iff 2 - \left((a + b)^3 + 1\right)^2 + 2(a + b)^3 - 4(a + b)^2 = 0 \iff (a + b)^6 + 4(a + b)^2 - 1 = 0.$$

Vì thế, $$a + b$$ là nghiệm của phương trình $$x^6 + 4x^2 - 1 = 0$$.

*Bình luận và Nhận xét (Nguyễn Khắc Minh):* Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

---

## P803 *(Mức B)*

Cho tam giác nhọn, không cân $$ABC$$, với đường cao $$AD$$ và trực tâm $$H$$. Gọi $$N$$ là trung điểm của $$AH$$. Qua các điểm $$B, D$$, vẽ một đường tròn tiếp xúc ngoài với đường tròn đường kính $$AH$$, tại điểm $$T$$. Chứng minh $$BT$$ vuông góc với $$CN$$.

**Lời giải** *(dựa theo lời giải của bạn Huỳnh Trần Gia Huy, lớp 10T1, trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên).*

Phát biểu lại bài đã ra, dưới dạng tương đương sau:

> **Bài toán tương đương.** Cho tam giác nhọn, không cân $$ABC$$, với đường cao $$AD$$ và trực tâm $$H$$. Gọi $$N$$ là trung điểm của $$AH$$; gọi $$K$$ là hình chiếu vuông góc của $$B$$ trên $$CN$$; và gọi $$T$$ là giao điểm của đoạn thẳng $$BK$$ với đường tròn đường kính $$AH$$. Chứng minh rằng, đường tròn $$(BDT)$$ tiếp xúc với đường tròn đường kính $$AH$$.

![Hình vẽ chứng minh bài toán tương đương P803](/public/pi/tap8-so09/figures/fig08-p803-duong-tron-tiep-xuc.svg)

Gọi $$E$$ là giao điểm của $$BH$$ và $$AC$$. Do $$H$$ là trực tâm của tam giác $$ABC$$, nên $$BE \perp AC$$. Suy ra

$$\angle BEC = 90^\circ = \angle BKC.$$

Vì thế, $$BKEC$$ là tứ giác nội tiếp. $$(1)$$

Lại có $$\angle BDN = \angle BKN = 90^\circ$$, nên $$BDKN$$ là tứ giác nội tiếp. $$(2)$$

Từ $$(1)$$ và $$(2)$$, suy ra

$$\angle AEK = \angle KBC = \angle KBD = \angle KND.$$

Do đó $$\angle AEK + \angle ANK = \angle KND + \angle ANK = 180^\circ$$. Vì thế, $$AEKN$$ là tứ giác nội tiếp. $$(3)$$

Vì tam giác $$AEH$$ vuông tại $$E$$ và $$N$$ là trung điểm $$AH$$, nên tam giác $$ANE$$ cân tại $$N$$. $$(4)$$

Từ $$(3)$$ và $$(4)$$, ta có:

$$\angle NKA = \angle NEA = \angle NAE = \angle NAC.$$

Suy ra $$\triangle ANK \sim \triangle CNA$$; vì thế $$\frac{NK}{NA} = \frac{NA}{NC}$$, suy ra $$NK \cdot NC = NA^2 = NT^2$$. Mà $$TK \perp NC$$ nên $$NT \perp TC$$. Do đó, $$CT$$ là tiếp tuyến tại $$T$$ của đường tròn đường kính $$AH$$. $$(5)$$

Suy ra $$\angle NTC = 90^\circ = \angle NDC$$. Vì thế, $$NTDC$$ là tứ giác nội tiếp. Từ đây và $$(2)$$, ta có:

$$\angle DTC = \angle DNC = \angle DNK = \angle DBK = \angle DBT.$$

Suy ra, $$CT$$ là tiếp tuyến tại $$T$$ của đường tròn $$(BDT)$$. $$(6)$$

Từ $$(5)$$ và $$(6)$$, suy ra đường tròn đường kính $$AH$$ và đường tròn $$(BDT)$$ tiếp xúc với nhau tại $$T$$. Bài toán tương đương được giải; và vì thế, ta có điều phải chứng minh.

*Bình luận và Nhận xét (Hạ Vũ Anh):* Kết luận của bài đã ra vẫn đúng trong trường hợp đường tròn đi qua hai điểm $$B, D$$ tiếp xúc trong với đường tròn đường kính $$AH$$. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

---

## P804 *(Mức B)*

Cho $$a, b$$ là các số thực không âm. Chứng minh rằng

$$a^3 + b^3 + 4ab + 2 \ge 3(a + b).$$

**Lời giải** *(của bạn Trương Anh Dũng, lớp 10A1, trường THPT chuyên Vĩnh Phúc, tỉnh Vĩnh Phúc, và bạn Trần Khánh Hưng, lớp 10T1, trường THPT chuyên Hùng Vương, tỉnh Bình Dương).*

Ta có:

$$a^3 + b^3 + 4ab + 2 - 3(a + b) = a(a - 1)^2 + b(b - 1)^2 + 2(a + b - 1)^2 \ge 0 \quad (\text{do } a, b \ge 0).$$

Vì vậy $$a^3 + b^3 + 4ab + 2 \ge 3(a + b)$$.

*Bình luận và Nhận xét (Nguyễn Khắc Minh):* Dấu bằng xảy ra khi và chỉ khi $$a = 1, b = 0$$ hoặc $$a = 0, b = 1$$. Tạp chí nhận được bốn lời giải, trong đó hai lời giải đúng và hai lời giải sai do biến đổi tương đương sai bất đẳng thức hoặc mắc lỗi cơ bản khi khảo sát hàm hai biến.

---

## P805 *(Mức B)*

Cho các số nguyên dương $$a, d$$. Chứng minh rằng, tồn tại số nguyên dương $$k$$, sao cho số $$a + kd$$ có bốn chữ số đầu tiên, tính từ trái sang phải, lần lượt là $$2, 0, 2, 4$$.

**Lời giải** *(dựa theo Đáp án do BBT cung cấp).*

Lấy số nguyên dương $$N$$ tùy ý, lớn hơn số chữ số trong biểu diễn thập phân của số $$a + d$$. Khi đó ta có:

$$a + d < 2024 \cdot 10^N \quad \text{và} \quad d < 10^N. \tag{*}$$

Gọi $$M$$ là số nguyên dương *lớn nhất*, trong số các số nguyên dương $$m$$, mà $$a + md < 2024 \cdot 10^N$$. Đặt $$k = M + 1$$; từ định nghĩa của $$M$$ và $$(*)$$, ta có:

$$2024 \cdot 10^N \le a + kd = (a + Md) + d < 2024 \cdot 10^N + 10^N = 2025 \cdot 10^N.$$

Vì thế, số $$a + kd$$ có bốn chữ số đầu tiên, kể từ trái sang phải, lần lượt là $$2, 0, 2, 4$$.

*Bình luận và Nhận xét (Lưu Thị Thanh Hà):* Tạp chí nhận được đúng một lời giải nhưng rất tiếc là lời giải sai cho một bài toán khác (khi chỉ cho trước $$d$$ và tìm $$a, k$$).

---

## P806 *(Mức B)*

Cho bảng ô vuông kích thước $$8 \times 8$$. Tìm số nguyên dương $$n \ge 4$$ nhỏ nhất, có tính chất: khi tô màu $$n$$ ô vuông bất kỳ của bảng, luôn tồn tại một hình bình hành, có bốn đỉnh là tâm của bốn ô vuông được tô màu.

**Lời giải** *(dựa theo ý giải của một bạn học sinh cấp THPT).*

Ta quy ước hàng $$i$$ tính từ trên xuống dưới, cột $$j$$ tính từ trái qua phải. Nhận thấy, nếu tất cả các ô được tô màu đều nằm hết ở hàng $$1$$ và cột $$1$$, thì sẽ không có một hình bình hành nào có bốn đỉnh là tâm của bốn ô được tô màu. Do hàng $$1$$ và cột $$1$$ có tất cả $$15$$ ô, nên suy ra nếu $$n$$ thỏa mãn đề bài thì $$n \ge 16$$. $$(1)$$

Xét một cách tô màu tùy ý $$16$$ ô của bảng. Do bảng có $$8$$ hàng, mỗi hàng có đúng $$8$$ ô, nên tồn tại ít nhất hai hàng mà mỗi hàng có ít nhất hai ô được tô màu (nếu không, tổng số ô được tô màu không vượt quá $$8 + 1 \cdot (8 - 1) = 15 < 16$$).

Xét một hàng tùy ý có ít nhất hai ô được tô màu. Gọi $$k$$ là số ô được tô màu của hàng này, nằm ở các cột $$c_1 < c_2 < \dots < c_k$$ ($$1 \le c_1 < \dots < c_k \le 8$$). Lập các hiệu $$c_i - c_1$$ với $$i = \overline{2, k}$$. $$(2)$$

Giả sử có $$m$$ hàng ($$2 \le m \le 8$$) có ít nhất hai ô được tô màu, và gọi $$s$$ là tổng số ô được tô màu ở $$m$$ hàng này. Do có $$8 - m$$ hàng mà mỗi hàng có tối đa một ô được tô màu, nên

$$s \ge 16 - (8 - m) = 8 + m. \tag{3}$$

Gọi $$S$$ là tổng số hiệu lập được từ $$m$$ hàng đó theo $$(2)$$. Số hiệu lập được ở mỗi hàng bằng số ô được tô màu ở hàng ấy trừ đi $$1$$; do đó

$$S = s - m \ge (8 + m) - m = 8. \tag{4}$$

Từ $$(2)$$, giá trị của mỗi hiệu đều thuộc tập hợp gồm $$7$$ số nguyên dương đầu tiên $$\{1, 2, \dots, 7\}$$. $$(5)$$

Theo nguyên lý Dirichlet, từ $$(4)$$ và $$(5)$$ suy ra có ít nhất hai hiệu bằng nhau. Hai hiệu này không thể thuộc cùng một hàng (vì các hiệu cùng hàng đôi một khác nhau). Do đó tồn tại hai hàng $$i \ne j$$ sao cho hàng $$i$$ có hai ô được tô màu ở cột $$x < y$$, hàng $$j$$ có hai ô được tô màu ở cột $$u < v$$ thỏa mãn $$y - x = v - u$$. Bốn tâm của bốn ô này là bốn đỉnh của một hình bình hành. Vậy $$n = 16$$ là số nguyên dương nhỏ nhất thỏa mãn yêu cầu đề bài.

*Bình luận và Nhận xét (Nguyễn Khắc Minh):* Tạp chí mới nhận được một lời giải (có ý đúng nhưng chưa chứng minh được $$S \ge 8$$).

---

## P807 *(Mức A)*

Giả sử $$P(x)$$ là đa thức hệ số thực, thỏa mãn:

$$P(x)^{2024} - P(2x - 1)^{2023} = P\left(x^{2024} + x - 1\right),$$

với mọi $$x \in \mathbb{R}$$. Chứng minh rằng, $$P(x)$$ là đa thức hằng.

**Lời giải** *(dựa theo tất cả lời giải Tạp chí đã nhận được từ bạn đọc).*

Giả sử ngược lại, tồn tại đa thức hệ số thực $$P(x)$$ khác hằng ($$\deg P \ge 1$$) thỏa mãn:

$$P(x)^{2024} - P(2x - 1)^{2023} = P\left(x^{2024} + x - 1\right), \quad \forall x \in \mathbb{R}. \tag{1}$$

Đặt $$P(1) = a$$. Do $$P(x) - a$$ chia hết cho $$x - 1$$ nên $$P(x)$$ có dạng $$P(x) = (x - 1)^n \cdot Q(x) + a$$, trong đó $$n \in \mathbb{N}^*$$, $$Q(x) \in \mathbb{R}[x]$$ và $$Q(1) \ne 0$$. Thế vào $$(1)$$, ta có:

$$\left((x - 1)^n Q(x) + a\right)^{2024} - \left((2x - 2)^n Q(2x - 1) + a\right)^{2023} = \left(x^{2024} + x - 2\right)^n Q\left(x^{2024} + x - 1\right) + a.$$

Do đó, tồn tại đa thức $$R(x) \in \mathbb{R}[x]$$ sao cho:

$$\begin{aligned}
&(x - 1)^{2n} R(x) + 2024(x - 1)^n Q(x) a^{2023} + a^{2024} - 2023 \cdot 2^n (x - 1)^n Q(2x - 1) a^{2022} - a^{2023} \\
&= (x - 1)^n \left(x^{2023} + x^{2022} + \dots + x + 2\right)^n Q\left(x^{2024} + x - 1\right) + a. \tag{2}
\end{aligned}$$

Ở $$(1)$$, cho $$x = 1$$ ta được:

$$a^{2024} - a^{2023} = a. \tag{3}$$

Từ $$(2)$$ và $$(3)$$, chia hai vế cho $$(x - 1)^n$$, ta được:

$$(x - 1)^n R(x) + 2024 Q(x) a^{2023} - 2023 \cdot 2^n Q(2x - 1) a^{2022} = \left(x^{2023} + x^{2022} + \dots + x + 2\right)^n Q\left(x^{2024} + x - 1\right). \tag{4}$$

Cho $$x = 1$$ trong $$(4)$$ và chia cho $$Q(1) \ne 0$$, ta thu được:

$$2024 \cdot a^{2023} - 2023 \cdot 2^n \cdot a^{2022} = 2025^n. \tag{5}$$

Suy ra $$a \ne 0$$. Vì vậy từ $$(3)$$ ta có $$a^{2023} = a^{2022} + 1$$. $$(6)$$

Thế $$(6)$$ vào $$(5)$$ ta được:

$$2024 + a^{2022}(2024 - 2023 \cdot 2^n) = 2025^n. \tag{7}$$

Vì $$n \ge 1$$ nên $$2024 < 2023 \cdot 2^n$$; do đó từ $$(7)$$ suy ra $$2024 > 2025^n \ge 2025$$, vô lý. Vậy $$P(x)$$ là đa thức hằng.

*Bình luận và Nhận xét (Lưu Thị Thanh Hà):* Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

---

## P808 *(Mức A)*

Ta gọi một đa thức một biến là *đa thức đẹp*, nếu mỗi hệ số của nó là $$0$$ hoặc $$1$$, và tổng các hệ số bằng $$2024$$. Chứng minh rằng:

a) Với mỗi số tự nhiên $$k$$, nếu $$P(x)$$ là một đa thức đẹp thì đa thức $$P(x)^2$$ có không quá $$2024 - 2k$$ hệ số bằng $$2k + 1$$.

b) Với mỗi $$k \in \{1; 2; \dots; 1012\}$$, tồn tại một đa thức đẹp $$P(x)$$, sao cho đa thức $$P(x)^2$$ có đúng $$2024 - 2k$$ hệ số bằng $$2k + 1$$.

**Lời giải** *(dựa theo ý giải của Đáp án do BBT cung cấp).*

a) Xét số tự nhiên $$k$$ và đa thức đẹp $$P(x)$$ tùy ý. Vì là đa thức đẹp, $$P(x)$$ có dạng

$$P(x) = x^{d_1} + x^{d_2} + \dots + x^{d_{2024}},$$

với $$d_1 < d_2 < \dots < d_{2024}$$ là các số tự nhiên. $$(1)$$

Do đó

$$P(x)^2 = \sum_{i=1}^{2024} x^{2d_i} + 2 \sum_{1 \le i < j \le 2024} x^{d_i + d_j}. \tag{2}$$

Kết luận hiển nhiên đúng khi $$k = 0$$. Với $$k \in \mathbb{N}^*$$, từ $$(2)$$ suy ra hệ số của $$x^p$$ trong $$P(x)^2$$ bằng $$2k + 1$$ khi và chỉ khi $$p = 2d_m$$ với $$m \in \{1, \dots, 2024\}$$, sao cho có đúng $$k$$ cặp số $$(i_1, j_1), \dots, (i_k, j_k)$$ thỏa mãn:

$$1 \le i_t < j_t \le 2024 \quad \text{và} \quad d_{i_t} + d_{j_t} = 2d_m, \quad \forall t = \overline{1, k}. \tag{3}$$

Do $$(1)$$ nên từ $$(3)$$ suy ra $$i_t < m < j_t$$ với mọi $$t = \overline{1, k}$$. Do đó $$\max\{i_1, \dots, i_k\} < m < \min\{j_1, \dots, j_k\}$$. $$(4)$$

Vì có $$k$$ chỉ số $$i_t$$ phân biệt và $$k$$ chỉ số $$j_t$$ phân biệt nên $$\max\{i_1, \dots, i_k\} \ge k$$ và $$\min\{j_1, \dots, j_k\} \le 2024 - k + 1$$. Từ $$(4)$$ suy ra $$k < m < 2024 - k + 1$$. Vậy có không quá $$2024 - 2k$$ số nguyên dương $$m$$ thỏa mãn, tức $$P(x)^2$$ có không quá $$2024 - 2k$$ hệ số bằng $$2k + 1$$.

b) Sẽ đăng tải ở Tạp chí Pi số tháng 10/2024.

*Bình luận và Nhận xét (Trần Nam Dũng):* Đến thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

---

## P809 *(Mức A)*

Cho đường tròn $$(O, R)$$ và các đường tròn $$(O_1, R_1), (O_2, R_2), (O_3, R_3)$$ cùng tiếp xúc trong với $$(O, R)$$ và đôi một tiếp xúc ngoài với nhau. Chứng minh rằng

$$R_1 + R_2 + R_3 \le 3\left(2\sqrt{3} - 3\right) R.$$

**Lời giải** *(dựa theo Đáp án do BBT cung cấp).*

Trước hết, ta chứng minh **Bổ đề:** *Cho tam giác $$ABC$$ với trọng tâm $$G$$. Đặt $$BC = a, CA = b, AB = c$$; khi đó với $$M$$ là một điểm tùy ý trong mặt phẳng tam giác đó, ta có:*

$$\frac{MA}{a} + \frac{MB}{b} + \frac{MC}{c} \ge \sqrt{3}.$$

*Chứng minh bổ đề.* Ta có:

$$\frac{MA}{a} + \frac{MB}{b} + \frac{MC}{c} = \frac{MA \cdot GA}{a \cdot GA} + \frac{MB \cdot GB}{b \cdot GB} + \frac{MC \cdot GC}{c \cdot GC} \ge \frac{MA \cdot GA + MB \cdot GB + MC \cdot GC}{\max\{a \cdot GA, b \cdot GB, c \cdot GC\}}. \tag{1}$$

Do $$\vec{u} \cdot \vec{v} \le \lvert \vec{u}\rvert \cdot \lvert \vec{v}\rvert$$ nên

$$\begin{aligned}
MA \cdot GA + MB \cdot GB + MC \cdot GC &\ge \overrightarrow{MA} \cdot \overrightarrow{GA} + \overrightarrow{MB} \cdot \overrightarrow{GB} + \overrightarrow{MC} \cdot \overrightarrow{GC} \\
&= \overrightarrow{MG} \cdot (\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC}) + GA^2 + GB^2 + GC^2 \\
&= GA^2 + GB^2 + GC^2. \tag{2}
\end{aligned}$$

Vì $$GA^2 = \left(\frac{2}{3} m_a\right)^2 = \frac{2(b^2 + c^2) - a^2}{9}$$ $$(3)$$ và tương tự cho $$GB^2, GC^2$$, nên

$$GA^2 + GB^2 + GC^2 = \frac{a^2 + b^2 + c^2}{3}. \tag{4}$$

Từ $$(2)$$ và $$(4)$$ suy ra $$MA \cdot GA + MB \cdot GB + MC \cdot GC \ge \frac{a^2 + b^2 + c^2}{3}$$. $$(5)$$

Tiếp theo, áp dụng bất đẳng thức AM–GM cho $$\frac{a^2}{3}$$ và $$GA^2$$:

$$a \cdot GA \le \sqrt{3} \cdot \frac{\frac{a^2}{3} + GA^2}{2} = \sqrt{3} \cdot \frac{\frac{a^2}{3} + \frac{2(b^2 + c^2) - a^2}{9}}{2} = \frac{a^2 + b^2 + c^2}{3\sqrt{3}}.$$

Tương tự cho $$b \cdot GB$$ và $$c \cdot GC$$, nên $$\max\{a \cdot GA, b \cdot GB, c \cdot GC\} \le \frac{a^2 + b^2 + c^2}{3\sqrt{3}}$$. $$(6)$$

Từ $$(1), (5), (6)$$ suy ra bổ đề được chứng minh.

![Ba đường tròn (O₁, R₁), (O₂, R₂), (O₃, R₃) tiếp xúc trong với (O, R) và đôi một tiếp xúc ngoài](/public/pi/tap8-so09/figures/fig09-p809-ba-duong-tron-tiep-xuc.svg)

*Trở lại bài toán.* Ta có $$O_1O_2 = R_1 + R_2$$, $$O_2O_3 = R_2 + R_3$$, $$O_3O_1 = R_3 + R_1$$ và $$OO_1 = R - R_1$$, $$OO_2 = R - R_2$$, $$OO_3 = R - R_3$$. Áp dụng Bổ đề cho tam giác $$O_1O_2O_3$$ và điểm $$O$$:

$$\frac{R - R_1}{R_2 + R_3} + \frac{R - R_2}{R_3 + R_1} + \frac{R - R_3}{R_1 + R_2} \ge \sqrt{3}.$$

Suy ra

$$\begin{aligned}
R\left(\frac{1}{R_2 + R_3} + \frac{1}{R_3 + R_1} + \frac{1}{R_1 + R_2}\right) &\ge \frac{R_1}{R_2 + R_3} + \frac{R_2}{R_3 + R_1} + \frac{R_3}{R_1 + R_2} + \sqrt{3} \\
&= (R_1 + R_2 + R_3)\left(\frac{1}{R_2 + R_3} + \frac{1}{R_3 + R_1} + \frac{1}{R_1 + R_2}\right) - (3 - \sqrt{3}). \tag{7}
\end{aligned}$$

Theo bất đẳng thức Cauchy–Schwarz:

$$\frac{1}{R_2 + R_3} + \frac{1}{R_3 + R_1} + \frac{1}{R_1 + R_2} \ge \frac{9}{2(R_1 + R_2 + R_3)}. \tag{8}$$

Từ $$(7)$$ và $$(8)$$ (lưu ý $$3 > \sqrt{3}$$), ta có:

$$R \ge (R_1 + R_2 + R_3)\left(1 - \frac{2(3 - \sqrt{3})}{9}\right) = (R_1 + R_2 + R_3) \cdot \frac{3 + 2\sqrt{3}}{9}.$$

Do đó $$R_1 + R_2 + R_3 \le \frac{9}{3 + 2\sqrt{3}} R = 3(2\sqrt{3} - 3)R$$.

*Bình luận và Nhận xét (Hạ Vũ Anh):* Rất tiếc, cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

---

## P810 *(Mức A)*

Cho số nguyên dương $$n \ge 2$$, và cho tập $$S$$ có $$n + 1$$ phần tử. Ký hiệu $$H_n$$ là tập hợp tất cả các hoán vị của $$n$$ phần tử đôi một khác nhau thuộc $$S$$. Ta gọi hai hoán vị $$(x_1, x_2, \dots, x_n)$$ và $$(y_1, y_2, \dots, y_n)$$ thuộc $$H_n$$ là hai hoán vị *“giao nhau”* nếu tồn tại $$i, k \in \{1; 2; \dots; n\}$$, $$i \ne k$$, sao cho $$x_i = y_k$$. Hỏi, có thể lấy ra từ $$H_n$$ tối đa bao nhiêu hoán vị đôi một “giao nhau”?

**Lời giải** *(của người chấm bài).*

Với mỗi $$m \ge 2$$, ký hiệu $$H_m$$ là tập các hoán vị $$m$$ phần tử đôi một khác nhau của một tập $$T$$ cho trước có $$m + 1$$ phần tử, và $$f(m)$$ là số tối đa các hoán vị đôi một “giao nhau” lấy ra từ $$H_m$$. Xét $$m \ge 3$$ và tập $$H_m^* \subset H_m$$ gồm $$f(m)$$ hoán vị đôi một “giao nhau”. Với mỗi $$t \in T$$, ta có:

$$\lvert \{(t_1, t_2, \dots, t_m) \in H_m^* \mid t_1 = t\}\rvert \le f(m - 1).$$

Vì vậy $$f(m) \le (m + 1) \cdot f(m - 1)$$. Suy ra

$$f(n) \le (n + 1) \cdot n \cdots 4 \cdot f(2). \tag{*}$$

Kiểm tra trực tiếp, dễ thấy $$f(2) = 3$$. Do đó từ $$(*)$$ ta được $$f(n) \le \frac{(n + 1)!}{2}$$.

Tiếp theo, không mất tổng quát coi $$S = \{1, 2, \dots, n + 1\}$$. Ký hiệu $$H$$ là tập tất cả các hoán vị chẵn (có số nghịch thế chẵn) của $$n + 1$$ phần tử thuộc $$S$$. Khi đó tập

$$H_n^* = \{(s_1, s_2, \dots, s_n) \in H_n \mid (s_1, s_2, \dots, s_n, s_{n+1}) \in H\}$$

gồm các hoán vị đôi một “giao nhau” thuộc $$H_n$$ và $$\lvert H_n^*\rvert = \lvert H\rvert = \frac{(n + 1)!}{2}$$. Vậy có thể lấy ra tối đa $$\frac{(n + 1)!}{2}$$ hoán vị đôi một “giao nhau”.

*Bình luận và Nhận xét (Nguyễn Khắc Minh):* Cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được các lời giải từ bạn đọc.

---

## Danh sách học sinh có lời giải đúng

**Khối THCS:**
- Trường THCS Văn Lang, Tp. Việt Trì, tỉnh Phú Thọ: *Vũ Hoàng Sơn* (lớp 8A; P802, P803).

**Khối THPT:**
- Trường THPT chuyên Hùng Vương, tỉnh Bình Dương: *Trần Khánh Hưng* (lớp 10T1; P804).
- Trường THPT chuyên Quang Trung, tỉnh Bình Phước: *Đỗ Viết Hoàng Long* (lớp 11A; P801, P803, P807).
- Trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp: *Liêu Vĩ Hào* (lớp 10T1; P801), *Phạm Tiến Đạt* (lớp 10T1; P803), *Trần Thị Phương Thảo* (lớp 10T1; P801).
- Trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên: *Huỳnh Trần Gia Huy* (lớp 10T1; P802, P803, P807).
- Trường THPT chuyên Võ Nguyên Giáp, tỉnh Quảng Bình: *Trần Đức Phát* (lớp 10T1; P803).
- Trường THPT chuyên Vĩnh Phúc, tỉnh Vĩnh Phúc: *Trương Anh Dũng* (lớp 10A1; P804).
