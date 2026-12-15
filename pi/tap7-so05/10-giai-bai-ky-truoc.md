---
layout: pi_article
issue_slug: "tap7-so05"
volume: 7
issue: "5"
year: 2023
slug: "giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "21–33"
lang: vi
permalink: /pi/tap7-so05/giai-bai-ky-truoc/
---

**P671.** *(Mức $$B$$)* Một hình chữ nhật được chia thành $$9$$ hình chữ nhật con như hình vẽ. Số ghi ở giữa mỗi hình chữ nhật con bằng chu vi của hình chữ nhật ấy. Biết rằng $$c$$ là một số nguyên khác $$2, 3, 4, 5$$; hãy tìm $$a, b, c, d, e$$.

| $$a$$ | $$4$$ | $$b$$ |
| :---: | :---: | :---: |
| $$2$$ | $$c$$ | $$3$$ |
| $$d$$ | $$5$$ | $$e$$ |

**Lời giải** *(dựa theo lời giải của bạn Hà Mạnh Hùng, lớp 8A, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội).*

Trước hết, ta có Nhận xét đơn giản sau:

*Nhận xét.* Nếu một hình chữ nhật được phân chia thành bốn hình chữ nhật $$\mathrm{I, II, III, IV}$$ như ở hình dưới đây, thì tổng chu vi của hai hình chữ nhật $$\mathrm{I}$$ và $$\mathrm{IV}$$ bằng tổng chu vi của hai hình chữ nhật $$\mathrm{II}$$ và $$\mathrm{III}$$.

| $$\mathrm{I}$$ | $$\mathrm{II}$$ |
| :---: | :---: |
| $$\mathrm{III}$$ | $$\mathrm{IV}$$ |

Theo Nhận xét trên, từ các giả thiết của bài ra về chu vi của $$9$$ hình chữ nhật con, ta có:

$$\begin{cases} a + c = 4 + 2 = 6 & (1) \\ b + c = 4 + 3 = 7 & (2) \\ c + e = 3 + 5 = 8 & (3) \\ c + d = 2 + 5 = 7. & (4) \end{cases}$$

Từ $$(1)$$, do $$a > 0$$, suy ra $$0 < c < 6$$. Mà $$c$$ là một số nguyên, khác $$2, 3, 4, 5$$ (giả thiết), nên $$c = 1$$. Từ đây và $$(1), (2), (3), (4)$$, lần lượt suy ra $$a = 6 - 1 = 5$$, $$b = 7 - 1 = 6$$, $$e = 8 - 1 = 7$$, $$d = 7 - 1 = 6$$.

Vậy, $$a = 5$$, $$b = 6$$, $$c = 1$$, $$d = 6$$, $$e = 7$$.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được, rất tiếc, có một lời giải không được coi là lời giải hoàn chỉnh, do người giải bài vẫn đang dang dở trong các lập luận lý giải cho kết quả tìm được.

*Lê Huy*

---

**P672.** *(Mức $$B$$)* Cho $$x$$ và $$y$$ là các số nguyên dương phân biệt thoả mãn

$$2023x^{2023} + 999y^{2023}$$

chia hết cho $$x + y$$. Chứng minh rằng $$x + y$$ là hợp số.

**Lời giải** *(phỏng theo Đáp án của bài toán).*

Ta có:

$$2023x^{2023} + 999y^{2023} = 999\left(x^{2023} + y^{2023}\right) + 2^{10} \cdot x^{2023}. \tag{1}$$

Do $$2023$$ là số lẻ, nên $$(x^{2023} + y^{2023}) \vdots (x + y)$$. Vì thế, từ giả thiết của bài toán và $$(1)$$, suy ra

$$2^{10} \cdot x^{2023} \vdots (x + y). \tag{2}$$

Vì $$x, y$$ là hai số nguyên dương phân biệt, nên $$x + y \ge 3 > 1$$. Do đó, $$x + y$$ hoặc là số nguyên tố lẻ, hoặc là hợp số. $$\tag{3}$$

Nếu $$x + y$$ là số nguyên tố lẻ thì $$(2^{10}, x + y) = 1$$. Vì thế, từ $$(2)$$ ta có

$$x^{2023} \vdots (x + y).$$

Mà $$x + y$$ là số nguyên tố nên $$x \vdots (x + y)$$. Suy ra, $$x \ge x + y$$ (do $$x, x + y \in \mathbb{N}^*$$), là điều vô lý (do $$y > 0$$). Vì vậy, $$x + y$$ không thể là số nguyên tố lẻ. Từ đây và $$(3)$$ suy ra, $$x + y$$ là hợp số.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Trong lời giải trên, ta đã sử dụng kết quả rất quen biết sau: “Với mọi $$n \in \mathbb{N}$$, với mọi $$a, b \in \mathbb{Z}$$, mà $$a + b \neq 0, \pm 1$$, luôn có $$(a^{2n+1} + b^{2n+1}) \vdots (a + b)$$.” Các bạn đọc chưa biết kết quả trên có thể dễ dàng chứng minh được kết quả đó, bằng cách sử dụng phân tích của $$a^{2n+1} + b^{2n+1}$$ thành thừa số.
2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều mắc *lỗi logic* sau: Khẳng định, với $$a \in \mathbb{N}^*$$, nếu $$a$$ không là số nguyên tố thì $$a$$ là hợp số. Lưu ý rằng, $$1$$ *không phải là số nguyên tố, và cũng không phải là hợp số*! Vì thế, để từ “$$a \in \mathbb{N}^*$$ và $$a$$ không là số nguyên tố” có thể suy ra “$$a$$ là hợp số”, cần có thêm điều kiện $$a > 1$$. Người chấm bài đã châm chước lỗi trên, khi đánh giá tính đúng và tính hoàn chỉnh của lời giải.
3. Với sự châm chước nêu trên, trong số các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, vẫn có một số lời giải không được chấp nhận là lời giải hoàn chỉnh, do người giải bài không có các giải thích cần thiết cho một số sự kiện thiết yếu của lời giải.

*Lưu Thị Thanh Hà*

---

**P673.** *(Mức $$B$$)* Chứng minh rằng,

$$A = \sqrt[3]{1^3 + 1} + \sqrt[3]{2^3 + 1} + \cdots + \sqrt[3]{2023^3 + 1}$$

không phải là số nguyên.

**Lời giải** *(dựa theo lời giải của bạn Hà Mạnh Hùng, lớp 8A, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội).*

Đặt $$A = \sqrt[3]{1^3 + 1} + \sqrt[3]{2^3 + 1} + \cdots + \sqrt[3]{2023^3 + 1}$$, và $$B = 1 + 2 + \cdots + 2023$$.

Vì với mọi $$n \in \mathbb{N}^*$$, $$\sqrt[3]{n^3 + 1} > \sqrt[3]{n^3} = n$$, nên

$$A > B. \tag{1}$$

Tiếp theo, với mọi $$n \in \mathbb{N}^*$$, do $$n^2 + n < 3n^2$$, nên

$$n^3 + 1 < n^3 + \frac{3n^2}{n(n+1)} < \left(n + \frac{1}{n(n+1)}\right)^3.$$

Suy ra

$$\sqrt[3]{n^3 + 1} < n + \frac{1}{n(n+1)} = n + \left(\frac{1}{n} - \frac{1}{n+1}\right),$$

với mọi $$n \in \mathbb{N}^*$$.

Vì thế

$$A < B + \left(\left(\frac{1}{1} - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \cdots + \left(\frac{1}{2023} - \frac{1}{2024}\right)\right) = B + \left(1 - \frac{1}{2024}\right) < B + 1. \tag{2}$$

Từ $$(1)$$ và $$(2)$$, ta có $$B < A < B + 1$$. Mà $$B$$ là số nguyên, nên $$A$$ không là số nguyên.

Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Ngoài cách đã nêu ở Lời giải trên, còn có thể chứng minh $$A < B + 1$$ (theo ký hiệu ở Lời giải) bằng cách sử dụng đánh giá sau: $$\sqrt[3]{n^3 + 1} < n + \frac{1}{3n^2}$$, với mọi $$n \in \mathbb{N}^*$$.
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc có một lời giải sai (do người giải bài đã tính sai tổng các số tự nhiên từ $$2$$ đến $$2024$$) và một lời giải *không* được chấp nhận là đầy đủ và chính xác (do người giải bài đã bỏ qua quá nhiều các tính toán cụ thể cần thiết).

*Lê Huy*

---

**P674.** *(Mức $$B$$)* Ở mỗi ô vuông con của bảng ô vuông $$8 \times 8$$ được điền một số $$+1$$, hoặc một số $$-1$$, sao cho tổng của bốn số ở một bảng con $$2 \times 2$$ tuỳ ý bằng $$2$$, hoặc $$-2$$. Chứng minh rằng, trong bảng số thu được có hai hàng giống nhau.

**Lời giải** *(của người chấm bài).*

Ở lời giải này:
- $$(x_1, x_2, \ldots, x_8)$$ ký hiệu hàng, mà các ô vuông con của nó, lần lượt từ trái qua phải, được điền các số $$x_1, x_2, \ldots, x_8$$.
- $$\begin{pmatrix} x & u \\ y & v \end{pmatrix}$$ ký hiệu bảng $$2 \times 2$$, mà các ô vuông con của nó, lần lượt từ trên xuống dưới, từ trái qua phải, được điền các số $$x, y, u, v$$.
- Cặp gồm hàng thứ $$m$$ và hàng thứ $$n$$ sẽ được gọi vắn tắt là *cặp $$m - n$$*.

Ta có các Nhận xét sau:

*Nhận xét 1.* Giả sử các ô vuông con của một bảng con $$2 \times 2$$ tùy ý của bảng $$8 \times 8$$ đã cho, theo thứ tự từ trên xuống dưới, từ trái qua phải, lần lượt được điền các số $$a, b, c, d$$ (xem Hình 1).

| $$a$$ | $$c$$ |
| :---: | :---: |
| $$b$$ | $$d$$ |

*Hình 1.*

Khi đó:
- Nếu $$a = b$$ thì $$c = -d$$;
- Nếu $$a = -b$$ thì $$c = d$$.

*Chứng minh.* Theo giả thiết của bài ra, $$a, b, c, d \in \{+1; -1\}$$ và $$(a + b + c + d) \in \{2; -2\}$$. Suy ra, trong bốn số $$a, b, c, d$$, hoặc có ba số bằng $$1$$ và số còn lại bằng $$-1$$, hoặc có ba số bằng $$-1$$ và số còn lại bằng $$1$$. Do đó, $$abcd = -1$$. Vì vậy:
- Nếu $$a = b$$ thì $$cd = -1$$ (do $$ab = a^2 = 1$$); suy ra, $$c = -d$$.
- Nếu $$a = -b$$ thì $$cd = 1$$ (do $$ab = -a^2 = -1$$); suy ra, $$c = d$$.

Nhận xét 1 được chứng minh.

*Nhận xét 2.* Giả sử $$(x_1, x_2, \ldots, x_8)$$ và $$(y_1, y_2, \ldots, y_8)$$ là hai hàng liên tiếp của bảng $$8 \times 8$$ đã cho (xem Hình 2).

| $$x_1$$ | $$x_2$$ | $$x_3$$ | $$x_4$$ | $$x_5$$ | $$x_6$$ | $$x_7$$ | $$x_8$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$y_1$$ | $$y_2$$ | $$y_3$$ | $$y_4$$ | $$y_5$$ | $$y_6$$ | $$y_7$$ | $$y_8$$ |

*Hình 2.*

Khi đó:
- Nếu $$x_1 = y_1$$ thì $$x_i = y_i$$ với mọi $$i \in \{1; 3; 5; 7\}$$, và $$x_i = -y_i$$ với mọi $$i \in \{2; 4; 6; 8\}$$;
- Nếu $$x_1 = -y_1$$ thì $$x_i = y_i$$ với mọi $$i \in \{2; 4; 6; 8\}$$, và $$x_i = -y_i$$ với mọi $$i \in \{1; 3; 5; 7\}$$.

*Chứng minh.*
- Giả sử $$x_1 = y_1$$. Khi đó, áp dụng Nhận xét 1, lần lượt, cho $$\begin{pmatrix} x_1 & x_2 \\ y_1 & y_2 \end{pmatrix}$$, $$\begin{pmatrix} x_2 & x_3 \\ y_2 & y_3 \end{pmatrix}$$, $$\begin{pmatrix} x_3 & x_4 \\ y_3 & y_4 \end{pmatrix}$$, $$\begin{pmatrix} x_4 & x_5 \\ y_4 & y_5 \end{pmatrix}$$, $$\begin{pmatrix} x_5 & x_6 \\ y_5 & y_6 \end{pmatrix}$$, $$\begin{pmatrix} x_6 & x_7 \\ y_6 & y_7 \end{pmatrix}$$, $$\begin{pmatrix} x_7 & x_8 \\ y_7 & y_8 \end{pmatrix}$$, ta được:

$$x_2 = -y_2, x_3 = y_3, x_4 = -y_4, x_5 = y_5, x_6 = -y_6, x_7 = y_7, x_8 = -y_8.$$

- Giả sử $$x_1 = -y_1$$. Khi đó, áp dụng Nhận xét 1, lần lượt, cho bảy bảng con $$2 \times 2$$ vừa nêu trên, ta được:

$$x_2 = y_2, x_3 = -y_3, x_4 = y_4, x_5 = -y_5, x_6 = y_6, x_7 = -y_7, x_8 = y_8.$$

Nhận xét 2 được chứng minh.

Ta gọi cặp gồm hai hàng liên tiếp, $$(x_1, x_2, \ldots, x_8)$$ và $$(y_1, y_2, \ldots, y_8)$$, là một *cặp xanh*, nếu $$x_1 = y_1$$; và gọi cặp gồm hai hàng đó là một *cặp đỏ*, nếu $$x_1 = -y_1$$.

Trong phần trình bày dưới đây, thứ tự của các hàng được tính từ trên xuống dưới.

Với bảng $$8 \times 8$$ đã cho, xảy ra đúng một trong hai trường hợp sau:

*Trường hợp 1:* Tồn tại ba hàng liên tiếp mà cặp $$1 - 2$$ và cặp $$2 - 3$$ là hai cặp cùng màu.

Giả sử $$(a_1, a_2, \ldots, a_8)$$ là hàng thứ nhất trong ba hàng đó. Khi đó, theo Nhận xét 2, ba hàng này sẽ hoặc là ba hàng ở Hình 3, hoặc là ba hàng ở Hình 4.

| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$a_1$$ | $$-a_2$$ | $$a_3$$ | $$-a_4$$ | $$a_5$$ | $$-a_6$$ | $$a_7$$ | $$-a_8$$ |
| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |

*Hình 3. Cặp $$1 - 2$$ và cặp $$2 - 3$$ cùng là cặp xanh.*

| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$-a_1$$ | $$a_2$$ | $$-a_3$$ | $$a_4$$ | $$-a_5$$ | $$a_6$$ | $$-a_7$$ | $$a_8$$ |
| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |

*Hình 4. Cặp $$1 - 2$$ và cặp $$2 - 3$$ cùng là cặp đỏ.*

Nhận thấy, hàng thứ nhất và hàng thứ ba ở mỗi hình (trong hai hình 3 và 4) là hai hàng giống nhau. Điều này cho thấy, trong bảng $$8 \times 8$$ đã cho có hai hàng giống nhau.

*Trường hợp 2:* Với ba hàng liên tiếp bất kỳ, cặp $$1 - 2$$ và cặp $$2 - 3$$ là hai cặp khác màu.

Xét năm hàng đầu tiên của bảng $$8 \times 8$$ đã cho. Giả sử $$(a_1, a_2, \ldots, a_8)$$ là hàng thứ nhất trong năm hàng đó.

Xảy ra một trong hai khả năng sau:

- *Khả năng 1:* Cặp $$1 - 2$$ là cặp xanh, và cặp $$2 - 3$$ là cặp đỏ.

Khi đó, từ giả thiết “khác màu” suy ra, cặp $$3 - 4$$ là cặp xanh, và cặp $$4 - 5$$ là cặp đỏ.

Vì thế, ở khả năng này, theo Nhận xét 2, năm hàng đầu tiên của bảng $$8 \times 8$$ đã cho là năm hàng dưới đây (xem Hình 5):

| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$a_1$$ | $$-a_2$$ | $$a_3$$ | $$-a_4$$ | $$a_5$$ | $$-a_6$$ | $$a_7$$ | $$-a_8$$ |
| $$-a_1$$ | $$-a_2$$ | $$-a_3$$ | $$-a_4$$ | $$-a_5$$ | $$-a_6$$ | $$-a_7$$ | $$-a_8$$ |
| $$-a_1$$ | $$a_2$$ | $$-a_3$$ | $$a_4$$ | $$-a_5$$ | $$a_6$$ | $$-a_7$$ | $$a_8$$ |
| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |

*Hình 5.*

- *Khả năng 2:* Cặp $$1 - 2$$ là cặp đỏ, và cặp $$2 - 3$$ là cặp xanh.

Khi đó, từ giả thiết “khác màu” suy ra, cặp $$3 - 4$$ là cặp đỏ, và cặp $$4 - 5$$ là cặp xanh.

Vì thế, ở khả năng này, theo Nhận xét 2, năm hàng đầu tiên của bảng $$8 \times 8$$ đã cho là năm hàng dưới đây (xem Hình 6):

| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$-a_1$$ | $$a_2$$ | $$-a_3$$ | $$a_4$$ | $$-a_5$$ | $$a_6$$ | $$-a_7$$ | $$a_8$$ |
| $$-a_1$$ | $$-a_2$$ | $$-a_3$$ | $$-a_4$$ | $$-a_5$$ | $$-a_6$$ | $$-a_7$$ | $$-a_8$$ |
| $$a_1$$ | $$-a_2$$ | $$a_3$$ | $$-a_4$$ | $$a_5$$ | $$-a_6$$ | $$a_7$$ | $$-a_8$$ |
| $$a_1$$ | $$a_2$$ | $$a_3$$ | $$a_4$$ | $$a_5$$ | $$a_6$$ | $$a_7$$ | $$a_8$$ |

*Hình 6.*

Nhận thấy, hàng thứ nhất và hàng thứ năm ở mỗi hình, trong hai hình 5 và 6, là hai hàng giống nhau. Điều này cho thấy, dù khả năng nào xảy ra, trong bảng $$8 \times 8$$ đã cho đều có hai hàng giống nhau.

Kết quả xét hai trường hợp trên đây cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Lời giải trên được trình bày theo tinh thần giúp bạn đọc cảm nhận, hình dung được cách tiếp cận để tìm ra lời giải cho bài đã ra.
2. Lời giải trên cho thấy, kết quả của bài đã ra không thay đổi, khi thay bảng $$8 \times 8$$ bởi bảng $$m \times n$$, với $$m, n$$ là các số nguyên dương tùy ý, thỏa mãn $$m \ge 5$$ và $$n \ge 2$$.
3. Rất tiếc, cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào, từ bạn đọc.

*Nguyễn Khắc Minh*

---

**P675.** *(Mức $$B$$)* Cho hình thang $$ABCD$$ vuông tại $$A$$ và $$D$$. Trên tia $$AD$$ lấy điểm $$F$$ sao cho $$AF \cdot AD = AB \cdot CD$$. Gọi $$E$$ là hình chiếu vuông góc của $$A$$ trên $$BD$$. Chứng minh rằng $$\angle CEF = 90^\circ$$.

**Lời giải** *(của người chấm bài).*

Từ các giả thiết của bài toán suy ra, $$F \not\equiv A$$ và $$E$$ nằm giữa $$B$$ và $$D$$.

Vì $$DA \perp AB$$ và $$AE \perp BD$$ (giả thiết), nên

$$\angle ABD = \angle EAD$$

(hai góc nhọn có cạnh tương ứng vuông góc).

![Hình 1 bài P675](/public/pi/tap7-so05/figures/fig-10-p675-1.svg)
*Hình 1.*

Do đó, tam giác vuông (tại $$A$$) $$ABD$$ đồng dạng với tam giác vuông (tại $$E$$) $$EAD$$. Vì vậy

$$\frac{AB}{AD} = \frac{EA}{ED}. \tag{1}$$

Từ giả thiết về vị trí của điểm $$F$$ trên tia $$AD$$, ta có:

$$\frac{AF}{CD} = \frac{AB}{AD}. \tag{2}$$

Từ $$(1)$$ và $$(2)$$, suy ra $$\frac{EA}{ED} = \frac{AF}{CD}$$; do đó

$$\frac{AE}{AF} = \frac{DE}{DC}. \tag{3}$$

Vì $$AF \perp DC$$ và $$AE \perp DE$$ (giả thiết), nên

$$\angle EAF = \angle EDC \tag{4}$$

(hai góc nhọn có cạnh tương ứng vuông góc).

Từ $$(3)$$ và $$(4)$$, suy ra $$\triangle EAF \sim \triangle EDC$$. Do vậy

$$\angle AEF = \angle CED. \tag{5}$$

Xảy ra hai trường hợp sau:

*Trường hợp 1:* $$AC \perp BD$$ (xem Hình 2).

![Hình 2 bài P675](/public/pi/tap7-so05/figures/fig-10-p675-2.svg)
*Hình 2.*

Khi đó, ba điểm $$A, E, C$$ thẳng hàng, và $$\angle CED = 90^\circ$$. Do đó, theo $$(5)$$, ta có:

$$\angle AEF = 90^\circ = \angle AED;$$

suy ra, $$F$$ thuộc đường thẳng $$ED$$. Mà theo giả thiết, $$F$$ thuộc tia $$AD$$, nên $$F$$ là giao điểm của $$ED$$ và tia $$AD$$. Vì vậy, $$F \equiv D$$. Do đó, $$\angle CEF = \angle CED = 90^\circ$$.

*Trường hợp 2:* $$AC$$ không vuông góc $$BD$$.

Khi đó, $$F \not\equiv D$$. Do đó, hoặc $$F$$ nằm giữa $$A$$ và $$D$$ (xem Hình 1), hoặc $$F$$ nằm trên tia đối của tia $$DA$$ (xem Hình 3).

![Hình 3 bài P675](/public/pi/tap7-so05/figures/fig-10-p675-3.svg)
*Hình 3.*

- Nếu $$F$$ nằm giữa $$A$$ và $$D$$ thì tia $$ED$$ nằm giữa hai tia $$EF$$ và $$EC$$. Do đó

$$\angle CEF = \angle CED + \angle DEF = \angle AEF + \angle DEF \text{ (do (5))} = \angle AED = 90^\circ.$$

- Nếu $$F$$ nằm trên tia đối của tia $$DA$$ thì tia $$EF$$ nằm giữa hai tia $$ED$$ và $$EC$$. Do đó

$$\angle CEF = \angle CED - \angle DEF = \angle AEF - \angle DEF \text{ (do (5))} = \angle AED = 90^\circ.$$

Kết quả xét hai trường hợp trên đây cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Ngoài cách “tính góc”, được trình bày ở Lời giải trên, còn có thể giải bài đã ra bằng cách “sử dụng tứ giác nội tiếp”; tóm tắt như sau:
   - Chứng minh $$BF \perp AC$$. Từ đó, gọi $$K$$ là giao điểm của $$BF$$ và $$AC$$, ta có $$D, F, K, C$$ là bốn điểm cùng nằm trên đường tròn đường kính $$CF$$. $$\tag{*}$$
   - Chứng minh $$BK \cdot BF = BE \cdot BD$$. $$\tag{**}$$
   - Từ đó suy ra, bốn điểm $$K, F, D, E$$ cùng nằm trên một đường tròn. $$\tag{***}$$
   - Từ $$(*)$$ và $$(***)$$ suy ra điều phải chứng minh theo yêu cầu đề bài.

   Lưu ý rằng, từ $$(**)$$ có thể suy ra $$(***)$$ khi và chỉ khi hai đường thẳng $$KF$$ và $$ED$$ cắt nhau tại $$B$$. Do đó, điều “suy ra” vừa nêu *chỉ đúng* trong trường hợp $$AC$$ *không* vuông góc $$BD$$. Vì vậy, lời giải theo cách nêu trên, mà *không* xét trường hợp $$AC \perp BD$$ ($$\Leftrightarrow F \equiv D$$) *không* thể được coi là lời giải đúng.

2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, đều chỉ đúng cho trường hợp $$F$$ nằm giữa $$A$$ và $$D$$.

*Hạ Vũ Anh*

---

**P676.** *(Mức $$B$$)* Cho $$a, b, c$$ là các số thực dương. Chứng minh rằng

$$\sqrt{\frac{a}{b+c}} + \sqrt{\frac{b}{c+a}} + \sqrt{\frac{c}{a+b}} \le \sqrt{\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + \frac{3}{2}}.$$

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Thị Bảo Tiên, lớp 11 Toán 1, trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên).*

Theo bất đẳng thức Cauchy – Schwarz, ta có:

$$\left(\sqrt{\frac{a}{b+c}} + \sqrt{\frac{b}{c+a}} + \sqrt{\frac{c}{a+b}}\right)^2 \le (a+b+c)\left(\frac{1}{b+c} + \frac{1}{c+a} + \frac{1}{a+b}\right) = \frac{a}{b+c} + \frac{b}{c+a} + \frac{c}{a+b} + 3. \tag{1}$$

Tiếp theo, ta sẽ chứng minh

$$\frac{a}{b+c} + \frac{b}{c+a} + \frac{c}{a+b} + \frac{3}{2} \le \frac{a}{b} + \frac{b}{c} + \frac{c}{a}. \tag{2}$$

Thật vậy, ta có:

$$(2) \Leftrightarrow \frac{a}{b} - \frac{a}{b+c} + \frac{b}{c} - \frac{b}{c+a} + \frac{c}{a} - \frac{c}{a+b} \ge \frac{3}{2} \Leftrightarrow \frac{ca}{b(b+c)} + \frac{ab}{c(c+a)} + \frac{bc}{a(a+b)} \ge \frac{3}{2}. \tag{3}$$

Theo bất đẳng thức Cauchy – Schwarz và bất đẳng thức rất quen biết

$$(x+y+z)^2 \ge 3(xy+yz+zx) \quad \forall x, y, z \in \mathbb{R},$$

với lưu ý $$a, b, c > 0$$, ta có:

$$\frac{ca}{b(b+c)} + \frac{ab}{c(c+a)} + \frac{bc}{a(a+b)} = \frac{(ca)^2}{abc(b+c)} + \frac{(ab)^2}{abc(c+a)} + \frac{(bc)^2}{abc(a+b)} \ge \frac{(ca+ab+bc)^2}{2abc(a+b+c)} \ge \frac{3abc(a+b+c)}{2abc(a+b+c)} = \frac{3}{2}.$$

Bất đẳng thức $$(3)$$ được chứng minh; do đó, $$(2)$$ được chứng minh.

Từ $$(1)$$ và $$(2)$$ hiển nhiên suy ra bất đẳng thức cần chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Dễ dàng chứng minh được rằng, dấu “$$=$$” ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c$$.
2. Một cách vận dụng khác bất đẳng thức Cauchy – Schwarz đối với biểu thức ở vế trái của bất đẳng thức cần chứng minh theo yêu cầu đề bài:

$$\left(\sqrt{\frac{a}{b+c}} + \sqrt{\frac{b}{c+a}} + \sqrt{\frac{c}{a+b}}\right)^2 = \left(\sqrt{\frac{a}{b} + \frac{1}{2}} \cdot \sqrt{\frac{2ab}{(2a+b)(b+c)}} + \sqrt{\frac{b}{c} + \frac{1}{2}} \cdot \sqrt{\frac{2bc}{(2b+c)(c+a)}} + \sqrt{\frac{c}{a} + \frac{1}{2}} \cdot \sqrt{\frac{2ca}{(2c+a)(a+b)}}\right)^2$$

$$\le \left(\frac{a}{b} + \frac{b}{c} + \frac{c}{a} + \frac{3}{2}\right)\left(\frac{2ab}{(2a+b)(b+c)} + \frac{2bc}{(2b+c)(c+a)} + \frac{2ca}{(2c+a)(a+b)}\right).$$

Từ đó, bằng cách chứng minh bất đẳng thức

$$\frac{2ab}{(2a+b)(b+c)} + \frac{2bc}{(2b+c)(c+a)} + \frac{2ca}{(2c+a)(a+b)} \le 1,$$

bạn sẽ thu được một lời giải cho bài đã ra.

3. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng và hoàn chỉnh.

*Võ Quốc Bá Cẩn*

---

**P677.** *(Mức $$A$$)* Cho dãy số thực $$(u_n)$$ xác định bởi

$$u_n = \frac{\mathrm{C}_{2n}^n - 2022}{n^2}, \quad n = 1, 2, 3, \ldots.$$

*a)* Chứng minh rằng $$(u_n)$$ là dãy tăng và không bị chặn trên.

*b)* Tìm tất cả các số thực $$\alpha$$, sao cho dãy số $$(x_n)$$, xác định bởi

$$x_n = \frac{n^\alpha \cdot u_n}{4^n}, \quad n = 1, 2, 3, \ldots,$$

có giới hạn hữu hạn khác $$0$$, khi $$n \to +\infty$$.

**Lời giải** *(dựa theo lời giải của bạn Trần Minh Hoàng, lớp 10T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh).*

*a)* Sử dụng công thức xác định dãy $$(u_n)$$, dễ dàng tính được $$u_1 = -2020, u_2 = -504$$. Do đó,

$$u_1 < u_2. \tag{1}$$

Với $$n \ge 3$$, ta có:

$$\frac{\mathrm{C}_{2n}^n}{\mathrm{C}_{2(n-1)}^{n-1}} = \frac{(2n)!}{(n!)^2} \cdot \frac{((n-1)!)^2}{(2n-2)!} = \frac{2(2n-1)}{n}.$$

Do đó

$$\frac{\frac{\mathrm{C}_{2n}^n}{n^2}}{\frac{\mathrm{C}_{2(n-1)}^{n-1}}{(n-1)^2}} = \frac{2(2n-1)(n-1)^2}{n^3} > 4\left(\frac{n-1}{n}\right)^3 \ge 4 \cdot \left(\frac{2}{3}\right)^3 = \frac{32}{27} > 1,$$

với mọi $$n \ge 3$$. Suy ra

$$\frac{\mathrm{C}_{2n}^n}{n^2} > \frac{\mathrm{C}_{2(n-1)}^{n-1}}{(n-1)^2} \quad \forall n \ge 3.$$

Do đó

$$u_n = \frac{\mathrm{C}_{2n}^n}{n^2} - \frac{2022}{n^2} > \frac{\mathrm{C}_{2(n-1)}^{n-1}}{(n-1)^2} - \frac{2022}{(n-1)^2} = u_{n-1} \quad \forall n \ge 3. \tag{2}$$

Từ $$(1)$$ và $$(2)$$ suy ra, $$(u_n)$$ là dãy tăng. $$\tag{3}$$

Giả sử dãy $$(u_n)$$ bị chặn trên. Khi đó, $$(u_n)$$ có giới hạn hữu hạn khi $$n \to +\infty$$.

Đặt $$\lim u_n = L$$. Do $$\lim \frac{2022}{n^2} = 0$$ nên

$$L = \lim u_n = \lim \left(\frac{\mathrm{C}_{2n}^n}{n^2} - \frac{2022}{n^2}\right) = \lim \frac{\mathrm{C}_{2n}^n}{n^2}.$$

Suy ra

$$1 = \lim \frac{\frac{\mathrm{C}_{2n}^n}{n^2}}{\frac{\mathrm{C}_{2(n-1)}^{n-1}}{(n-1)^2}} = \lim \frac{2(2n-1)(n-1)^2}{n^3} = 4,$$

là điều vô lý. Vì vậy, dãy $$(u_n)$$ không bị chặn trên. $$\tag{4}$$

$$(3)$$ và $$(4)$$ cho ta điều phải chứng minh theo yêu cầu đề bài.

*b)* Trước hết, nhắc lại rằng, với mỗi $$n \in \mathbb{N}^*$$, $$(2n-1)!!$$ ký hiệu tích của $$n$$ số nguyên dương lẻ đầu tiên và $$(2n)!!$$ ký hiệu tích của $$n$$ số nguyên dương chẵn đầu tiên.

Ta sẽ chứng minh rằng, dãy số $$(s_n)$$, xác định bởi

$$s_n = \frac{\sqrt{n}\,\mathrm{C}_{2n}^n}{4^n}, \quad n = 1, 2, \ldots,$$

có giới hạn hữu hạn khác $$0$$, khi $$n \to +\infty$$.

Thật vậy, với mọi $$n \ge 1$$, ta có $$s_n > 0$$ và

$$s_n = \frac{\sqrt{n}\,\mathrm{C}_{2n}^n}{4^n} = \sqrt{n} \cdot \frac{(2n)!}{4^n \cdot (n!)^2} = \sqrt{n} \cdot \frac{(2n-1)!!}{(2n)!!}.$$

Suy ra

$$\frac{s_{n+1}}{s_n} = \frac{\sqrt{n+1}(2n+1)}{\sqrt{n}(2n+2)} = \frac{2n+1}{2\sqrt{n(n+1)}} > 1 \quad \forall n \ge 1.$$

Do đó, $$(s_n)$$ là một dãy dương tăng.

Hơn nữa, $$(s_n)$$ là một dãy bị chặn trên, do với mọi $$n \ge 1$$, ta có

$$s_n^2 = n \cdot \frac{((2n-1)!!)^2}{((2n)!!)^2} < n \cdot \frac{(2n-1)!! \cdot (2n)!!}{(2n)!! \cdot (3 \cdot 5 \cdot \cdots \cdot (2n+1))} = \frac{n}{2n+1} < \frac{1}{2}.$$

Vì vậy, $$(s_n)$$ có giới hạn hữu hạn khác $$0$$, khi $$n \to +\infty$$. Đặt $$\lim s_n = S, S \neq 0$$. $$\tag{5}$$

Tiếp theo, với mọi $$n \ge 1$$, ta có:

$$x_n = \frac{n^\alpha \cdot u_n}{4^n} = n^{\alpha - \frac{5}{2}} \cdot \left(n^{\frac{5}{2}} \cdot \frac{u_n}{4^n}\right) = n^{\alpha - \frac{5}{2}} \cdot \frac{\sqrt{n}\left(\mathrm{C}_{2n}^n - 2022\right)}{4^n} = n^{\alpha - \frac{5}{2}} \left(s_n - 2022 \cdot \frac{\sqrt{n}}{4^n}\right). \tag{6}$$

Dễ thấy, $$\lim \frac{\sqrt{n}}{4^n} = 0$$. Từ đây và $$(5)$$, suy ra

$$\lim \left(s_n - 2022 \cdot \frac{\sqrt{n}}{4^n}\right) = S \neq 0. \tag{7}$$

Từ $$(6)$$ và $$(7)$$, do $$\lim n^{\alpha - \frac{5}{2}} = 1$$ nếu $$\alpha = \frac{5}{2}$$, $$\lim n^{\alpha - \frac{5}{2}} = 0$$ nếu $$\alpha < \frac{5}{2}$$, và $$\lim n^{\alpha - \frac{5}{2}} = +\infty$$ nếu $$\alpha > \frac{5}{2}$$, suy ra, dãy $$(x_n)$$ có giới hạn hữu hạn khác $$0$$ khi và chỉ khi $$\alpha = \frac{5}{2}$$.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán khá cơ bản về khảo sát tính hội tụ của một dãy số.
2. Bằng các kiến thức giải tích ở bậc học cao hơn bậc phổ thông, ta chứng minh được rằng, $$\lim s_n = \frac{1}{\sqrt{\pi}}$$ ($$(s_n)$$ là dãy số được định nghĩa trong lời giải trên).
3. Vấn đề đặt ra ở câu *b)* là một vấn đề quan trọng trong Toán học: Tìm các dãy tương đương của một dãy số. Ta nói rằng, dãy $$(x_n)$$ tương đương với dãy $$(y_n)$$, và viết $$x_n \sim y_n$$, nếu $$\lim \frac{x_n}{y_n} = 1$$. Như vậy, kết quả của câu *b)* và kết quả được nêu ở mục 2 cho thấy $$u_n \sim \frac{1}{\sqrt{\pi}} \cdot 4^n \cdot n^{-\frac{5}{2}}$$.
4. Trong số các lời giải Tạp chí nhận được từ bạn đọc, có hai lời giải sai ở câu *b)*, do người giải bài đã mắc những lỗi chuyên môn cơ bản.

*Trần Nam Dũng*

---

**P679.** *(Mức $$A$$)* Có $$100$$ quả trứng, được xếp thành một vòng tròn. Gọi một quả bất kỳ, trong $$100$$ quả trứng đó, là quả thứ nhất; sau đó, theo chiều kim đồng hồ, lần lượt gọi các quả trứng tiếp theo là quả thứ $$2$$, quả thứ $$3$$, $$\ldots$$, quả thứ $$100$$. Người ta nhặt trứng theo quy tắc: đầu tiên, nhặt quả thứ hai; sau đó, theo chiều kim đồng hồ, cứ cách một quả lại nhặt một quả, cho đến khi nhặt được hết $$100$$ quả trứng. Hỏi quả trứng nhặt được ở lần cuối cùng là quả thứ mấy?

**Lời giải** *(dựa theo lời giải của các bạn Hà Mạnh Hùng, lớp 8A, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội, và Trần Minh Hoàng, lớp 10T1, trường THPT chuyên Hà Tĩnh, tỉnh Hà Tĩnh).*

Ta có Nhận xét sau:

*Nhận xét.* Với cách nhặt trứng của đề bài, nếu số quả trứng trên vòng tròn bằng $$2^n$$, $$n \in \mathbb{N}^*$$ tùy ý, thì quả trứng nhặt được ở lần cuối cùng là quả thứ nhất.

*Chứng minh.* Ta sẽ chứng minh bằng phương pháp quy nạp theo $$n$$.

Với $$n = 1$$, kết luận của Nhận xét là hiển nhiên.

Giả sử kết luận của Nhận xét đã đúng với $$n = k$$.

Xét $$n = k + 1$$.

Khi đó, sau $$2^k$$ lần nhặt đầu tiên, số quả trứng còn lại trên vòng tròn bằng

$$2^{k+1} - 2^k = 2^k \text{ (quả)},$$

và quả trứng được nhặt ở lần thứ $$2^k$$ là quả thứ $$2^{k+1}$$.

Vì vậy, bắt đầu từ lần nhặt thứ $$2^k + 1$$, ta sẽ thực hiện việc nhặt, theo quy tắc của đề bài, $$2^k$$ quả trứng, với quả thứ nhất trong $$2^k$$ quả này chính là quả thứ nhất trong $$2^{k+1}$$ quả ban đầu. Do đó, theo giả thiết quy nạp, quả trứng được nhặt ở lần cuối cùng (lần thứ $$2^{k+1}$$) là quả thứ nhất trong $$2^{k+1}$$ quả ban đầu. Điều này cho thấy, kết luận của Nhận xét đúng với $$n = k + 1$$.

Theo nguyên lý quy nạp, Nhận xét được chứng minh.

*Trở lại bài toán.*

Dễ thấy, sau $$36$$ lần nhặt trứng đầu tiên, trên vòng tròn sẽ còn lại

$$100 - 36 = 64 = 2^6$$

quả trứng, và quả trứng được nhặt ở lần thứ $$36$$ là quả thứ $$72$$.

Vì vậy, bắt đầu từ lần nhặt thứ $$37$$, ta sẽ thực hiện việc nhặt, theo quy tắc của đề bài, $$2^6$$ quả trứng, với quả thứ nhất trong $$2^6$$ quả này là quả thứ $$73$$ trong $$100$$ quả ban đầu. Do đó, áp dụng Nhận xét cho $$n = 6$$, ta được: quả trứng được nhặt ở lần cuối cùng (lần thứ $$100$$) là quả thứ $$73$$ trong $$100$$ quả ban đầu.

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có hai lời giải không được chấp nhận là lời giải hoàn chỉnh, do người giải bài chỉ nêu ra các kết quả mang tính suy đoán, mà không có bất cứ lập luận nào chứng minh các suy đoán đó là đúng.

*Nguyễn Khắc Minh*

---

**P680.** *(Mức $$A$$)* Xác định tất cả các số nguyên $$a$$ sao cho: với mỗi số nguyên dương $$k$$, tồn tại số nguyên dương $$n_k$$ thoả mãn $$2^k \mid n_k^{n_k} + a$$.

**Lời giải** *(của người chấm bài).*

*Để thuận tiện cho việc theo dõi Lời giải của đông đảo đối tượng bạn đọc, chúng tôi nhắc lại một số ký hiệu toán học, được sử dụng trong Lời giải này:*
- *Với $$p$$ là một ước nguyên tố của số nguyên dương $$n$$, $$v_p(n)$$ ký hiệu số mũ của $$p$$ trong phân tích chuẩn của $$n$$;*
- *Với $$n$$ là một số nguyên dương lớn hơn $$1$$, $$\varphi(n)$$ ký hiệu giá trị của Phi-hàm Euler tại $$n$$.*

*Trở lại bài toán.*

- Trước hết, dễ thấy $$a = 0$$ là một số nguyên thỏa mãn yêu cầu đề bài.

- Xét số nguyên chẵn $$a \neq 0$$ tùy ý.

  Giả sử $$a$$ là số thỏa mãn yêu cầu đề bài.

  Đặt $$k_0 = v_2(\lvert a \rvert)$$; do $$a$$ chẵn, khác $$0$$, nên $$k_0 \ge 1$$.

  Theo đề bài, với mỗi số nguyên dương $$k > k_0$$, tồn tại số nguyên dương $$n_k$$ sao cho

  $$2^k \mid n_k^{n_k} + a. \tag{1}$$

  Vì $$a$$ là số chẵn, nên $$n_k$$ là số nguyên dương chẵn. Do đó, $$v_2(n_k) \ge 1$$. $$\tag{2}$$

  Ký hiệu $$S$$ là tập hợp tất cả các số $$n_k^{n_k} + a$$, $$k = k_0 + 1, k_0 + 2, \ldots$$.

  Giả sử tồn tại $$k > k_0$$, sao cho $$v_2(n_k^{n_k}) \neq k_0$$. Khi đó, nếu $$n_k^{n_k} + a \neq 0$$ thì từ $$(1)$$ ta có

  $$k_0 < k \le v_2(\lvert n_k^{n_k} + a \rvert) = \min\{v_2(n_k^{n_k}), k_0\} \le k_0,$$

  là điều vô lý. Vì vậy, nếu $$k > k_0$$ và $$n_k^{n_k} + a \neq 0$$, thì

  $$k_0 = v_2(n_k^{n_k}) = n_k \cdot v_2(n_k). \tag{3}$$

  Hiển nhiên, $$(3)$$ cũng đúng khi $$k > k_0$$ và $$n_k^{n_k} + a = 0$$. Do vậy, $$(3)$$ đúng với mọi $$k > k_0$$. $$\tag{4}$$

  Từ $$(2)$$ và $$(4)$$, suy ra

  $$n_k \mid k_0 \quad \forall k > k_0.$$

  Do đó, $$S$$ là tập hữu hạn. $$\tag{5}$$

  Xét tập $$U = \{u \in \mathbb{N}^* \mid \exists s \in S : u \mid s\}$$.

  Do $$(1)$$ nên $$2^k \in U$$ với mọi $$k > k_0$$. Do đó, $$U$$ là tập vô hạn. $$\tag{6}$$

  Từ $$(5)$$ và $$(6)$$, suy ra $$0 \in S$$ (vì nếu ngược lại, $$0 \notin S$$ thì $$U$$ là tập hữu hạn); nghĩa là, tồn tại số nguyên dương $$q > k_0$$, sao cho $$n_q^{n_q} + a = 0$$, hay $$a = -n_q^{n_q}$$.

  Như vậy, nếu số nguyên chẵn $$a \neq 0$$ thỏa mãn yêu cầu đề bài thì $$a$$ có dạng $$a = -m^m$$, với $$m$$ là một số nguyên dương chẵn.

  Ngược lại, giả sử $$a$$ là số có dạng vừa nêu trên. Khi đó, với mỗi số nguyên dương $$k$$, chọn $$n_k = m$$, hiển nhiên có $$2^k \mid n_k^{n_k} + a$$.

  Vì vậy, tất cả các số nguyên $$a$$ có dạng $$a = -m^m$$, với $$m$$ là một số nguyên dương chẵn, đều thỏa mãn yêu cầu đề bài.

- Xét số nguyên lẻ $$a$$ tùy ý.

  Ta sẽ chứng minh Khẳng định sau:

  *Khẳng định.* Với mỗi số nguyên dương $$k$$, tồn tại số nguyên dương $$n_k$$ sao cho $$2^k \mid n_k^{n_k} + a$$.

  *Chứng minh.* Ta sẽ chứng minh bằng phương pháp quy nạp theo $$k$$.

  Với $$k = 1$$, do $$a$$ là số nguyên lẻ, nên chọn $$n_1$$ là một số nguyên dương lẻ bất kỳ, sẽ có

  $$2^1 \mid n_1^{n_1} + a.$$

  Như vậy, Khẳng định đúng với $$k = 1$$.

  Giả sử Khẳng định đã đúng với $$k = h$$, $$h \in \mathbb{N}^*$$; nghĩa là, tồn tại $$n_h \in \mathbb{N}^*$$ sao cho

  $$2^h \mid n_h^{n_h} + a. \tag{7}$$

  Xét $$k = h + 1$$.

  Nếu $$n_h^{n_h} + a = 0$$, chọn $$n_{h+1} = n_h$$, ta sẽ có $$n_{h+1} \in \mathbb{N}^*$$ và $$2^{h+1} \mid n_{h+1}^{n_{h+1}} + a$$.

  Giả sử $$n_h^{n_h} + a \neq 0$$. Khi đó, do $$(7)$$ nên có thể xảy ra hai trường hợp sau:

  - *Trường hợp 1:* $$v_2(\lvert n_h^{n_h} + a \rvert) \ge h + 1$$. Khi đó, chọn $$n_{h+1} = n_h$$, ta sẽ có $$n_{h+1} \in \mathbb{N}^*$$ và $$2^{h+1} \mid n_{h+1}^{n_{h+1}} + a$$.
  - *Trường hợp 2:* $$v_2(\lvert n_h^{n_h} + a \rvert) = h$$. $$\tag{8}$$

    Chọn $$n_{h+1} = n_h + 2^h$$; ta có $$n_{h+1} \in \mathbb{N}^*$$ và

    $$n_{h+1}^{n_{h+1}} + a = n_{h+1}^{n_h}\left(n_{h+1}^{2^h} - 1\right) + \left(n_{h+1}^{n_h} - n_h^{n_h}\right) + \left(n_h^{n_h} + a\right). \tag{9}$$

    Do $$a$$ là số nguyên lẻ nên từ $$(7)$$ suy ra, $$n_h$$ là số nguyên dương lẻ; do đó, $$n_{h+1}$$ cũng là số nguyên dương lẻ. Vì thế

    $$n_{h+1}^{n_h} - n_h^{n_h} = (n_{h+1} - n_h) \cdot \sum_{i=0}^{n_h - 1} n_{h+1}^{(n_h - 1) - i} \cdot n_h^i = 2^h \cdot \sum_{i=0}^{n_h - 1} n_{h+1}^{(n_h - 1) - i} \cdot n_h^i$$

    và $$\sum_{i=0}^{n_h - 1} n_{h+1}^{(n_h - 1) - i} \cdot n_h^i$$ là một số nguyên dương lẻ (do là tổng của một số lẻ các số nguyên dương lẻ).

    Do đó

    $$v_2\left(n_{h+1}^{n_h} - n_h^{n_h}\right) = v_2(n_{h+1} - n_h) = v_2(2^h) = h. \tag{10}$$

    Từ $$(8)$$ và $$(10)$$ suy ra, nếu $$n_{h+1}^{n_h} + a \neq 0$$ thì $$v_2\left(\left\lvert \left(n_{h+1}^{n_h} - n_h^{n_h}\right) + \left(n_h^{n_h} + a\right) \right\rvert\right) \ge h + 1$$. Vì vậy

    $$2^{h+1} \mid \left(n_{h+1}^{n_h} - n_h^{n_h}\right) + \left(n_h^{n_h} + a\right). \tag{11}$$

    Do $$(n_{h+1}, 2^{h+1}) = 1$$ (vì $$n_{h+1}$$ là số nguyên dương lẻ) và $$\varphi(2^{h+1}) = 2^h$$, nên theo định lý Euler,

    $$2^{h+1} \mid n_{h+1}^{2^h} - 1. \tag{12}$$

    Từ $$(9), (11)$$ và $$(12)$$, suy ra

    $$2^{h+1} \mid n_{h+1}^{n_{h+1}} + a.$$

    Kết quả xét các trường hợp trên đây cho thấy, Khẳng định đúng với $$k = h + 1$$.

  Theo nguyên lý quy nạp, Khẳng định được chứng minh.

  Do đó, tất cả các số nguyên lẻ $$a$$ đều thỏa mãn yêu cầu đề bài.

- Vậy, tóm lại, tất cả các số nguyên $$a$$ thỏa mãn yêu cầu đề bài là: tất cả các số nguyên lẻ, $$0$$, và tất cả các số nguyên có dạng $$-m^m$$, với $$m$$ là một số nguyên dương chẵn.

**Bình luận và Nhận xét**

Tạp chí đã nhận được hai lời giải cho bài toán, từ bạn đọc. Rất tiếc, cả hai lời giải này đều không đúng, do người giải bài đã mắc một số lỗi, trong các lỗi sau:
- Mặc định tất cả các số $$n_k^{n_k} + a$$ đều là số nguyên dương;
- Khẳng định rằng, với $$x, y$$ là các số nguyên, từ $$x \mid y$$ suy ra $$x \le y$$;
- Không xét trường hợp $$a = 0$$.

*Lưu Thị Thanh Hà*

---

## DANH SÁCH HỌC SINH CÓ LỜI GIẢI HOÀN CHỈNH

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải hoàn chỉnh.*

### KHỐI THCS

- Trường **THCS xã Pom Lót**, huyện Điện Biên, tỉnh Điện Biên: *Nguyễn Ngọc Diệp* (lớp 9D3; P671).
- Trường **THPT chuyên Hà Nội – Amsterdam**, thành phố Hà Nội: *Hà Mạnh Hùng* (lớp 8A; P671, P672, P673, P679).
- Trường **THCS Phúc Yên**, thành phố Phúc Yên, tỉnh Vĩnh Phúc: *Vũ Bảo Lân* (lớp 8A5; P672).

### KHỐI THPT

- Trường **THPT chuyên Nguyễn Quang Diêu**, tỉnh Đồng Tháp: *Lư Gia Hưng* (lớp 11T1; P672, P673), *Đỗ Duy Quang* (lớp 11T1; P671).
- Trường **THPT Chi Lăng**, tỉnh Gia Lai: *Phan Trịnh Nguyên* (lớp 10A1; P676).
- Trường **THPT chuyên Hà Nội – Amsterdam**, thành phố Hà Nội: *Đoàn Quang Khải* (lớp 10T2; P671), *Phạm Hoàng Lâm* (lớp 10T2; P672).
- Trường **THPT chuyên Hà Tĩnh**, tỉnh Hà Tĩnh: *Trần Minh Hoàng* (lớp 10T1; P676, P677, P679).
- Trường **THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Nguyễn Đức Khải* (lớp 11 Toán 2; P672, P677).
- Trường **THPT chuyên Lương Văn Chánh**, tỉnh Phú Yên: *Nguyễn Thị Bảo Tiên* (lớp 11 Toán 1; P676).
- Trường **THPT chuyên Nguyễn Thị Minh Khai**, tỉnh Sóc Trăng: *Tiết Trọng Khiêm* (lớp 11A2; P676).
- Trường **THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Đặng Quỳnh Bảo Uyên* (lớp 11 Toán 2; P671).
- Trường **THPT chuyên Sư phạm**, ĐH Sư phạm Hà Nội: *Hồ Trần Khánh Linh* (lớp 12 Toán 2; P677, P679).

---

## MỜI BẠN ĐỌC RA ĐỀ CHO PI

Chuyên mục Thách thức Toán học trân trọng mời các thầy cô giáo, các bạn học sinh, sinh viên đóng góp các bài toán hay do mình sáng tác hoặc sưu tầm.

### Yêu cầu đối với bài toán gửi đăng

- Dành cho đối tượng là học sinh THCS hoặc THPT.
- Có ý tưởng hay độc đáo trong lời giải.
- Đề bài sáng tác hoặc sưu tầm, được gửi kèm cùng lời giải. Đề bài chưa được công bố hay gửi công bố trên các tạp chí, báo toán bằng tiếng Việt.
- Với những bài toán khó, khuyến khích tác giả gửi thêm các bài phân tích về ý tưởng, phương pháp tư duy, mối liên hệ với các bài toán khác để đăng trong chuyên mục Học cùng Pi.
- Đối với đề sưu tầm cần ghi rõ nguồn gốc (trên các sách báo, tạp chí hay trong các kỳ thi). Đối với các bài toán được phát triển từ một bài toán khác, cũng khuyến khích tác giả giới thiệu bài toán gốc.

*Các bạn học sinh, sinh viên có đề bài trên chuyên mục Thách thức Toán học sẽ nhận được giấy khen từ Tạp chí Pi.*

**Thông tin Tòa soạn:**
- Gửi bài: `bbt@pi.edu.vn`
- Giao dịch: `vanphong01.pi@gmail.com`
- Hotline: `024.3215.1407`
- Website: `www.pi.edu.vn`
