---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "ly-thuyet-nut-va-da-thuc-jones"
section: "Toán học từ cổ điển đến hiện đại"
title: "Lý thuyết nút và đa thức Jones (tiếp theo)"
author: "Lê Tự Quốc Thắng"
pages: "14-18"
lang: vi
permalink: /pi/tap2-so02/ly-thuyet-nut-va-da-thuc-jones/
---

## III. Nút: Lý thuyết cơ bản

Với mục đích hướng tới độc giả là học sinh phổ thông, trong bài này ta sẽ chỉ dùng kiến thức hình học sơ cấp trong không gian 3 chiều. Bài đọc có nhiều bài tập, và nhiều chứng minh được chuyển thành bài tập (những bài có dấu `*` khó hơn).

### 3.1. Không gian Euclid

Ký hiệu $$\mathbb{R}$$ là tập số thực và $$\mathbb{R}^3$$ là không gian Euclid 3 chiều. Giả sử $$x = (x_1, x_2, x_3) \in \mathbb{R}^3$$ và $$y = (y_1, y_2, y_3) \in \mathbb{R}^3$$. Khoảng cách $$d(x, y)$$ được định nghĩa bởi:

$$d(x, y) = \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2 + (x_3 - y_3)^2}.$$

Đoạn thẳng nối $$x$$ và $$y$$ được ký hiệu $$[x, y]$$, và $$x, y$$ được gọi là điểm biên của đoạn $$[x, y]$$. Cho một dãy các điểm $$M_1, M_2, \ldots, M_n$$ trong $$\mathbb{R}^3$$, ký hiệu:

$$[M_1, M_2, \ldots, M_n] = \bigcup_{i=1}^{n} [M_i, M_{i+1}],$$

với quy ước $$n + 1 = 1$$. Ta gọi $$[M_1, M_2, \ldots, M_n]$$ là một đường gấp khúc khép kín.

### 3.2. Nút và kết

**Định nghĩa 3.1.** Tập hợp $$K \subset \mathbb{R}^3$$ được gọi là một **nút** nếu tồn tại các điểm khác nhau $$M_1, M_2, \ldots, M_n$$ với $$n \ge 3$$ sao cho $$K = [M_1, M_2, \ldots, M_n]$$, hơn nữa các đoạn thẳng $$[M_1, M_2], [M_2, M_3], \ldots, [M_{n-1}, M_n]$$ và $$[M_n, M_1]$$ không cắt nhau, trừ $$[M_i, M_{i+1}] \cap [M_{i+1}, M_{i+2}] = \{M_{i+1}\}$$ với $$i = 1, 2, \ldots, n$$ (quy ước $$n + 1 = 1$$).

![Nút số 8, nút ba lá và hình chiếu](/public/pi/tap2-so02/figures/nut-hinh-01-hinh-chieu.svg)

Nếu $$n$$ là số nhỏ nhất sao cho nút $$K = [M_1, \ldots, M_n]$$ thì ta gọi $$M_1, M_2, \ldots, M_n$$ là các **đỉnh** của $$K$$ và $$[M_1, M_2], \ldots, [M_n, M_1]$$ là các **cạnh** của $$K$$.

**Bài tập 3.2.** Giả sử $$K$$ là một nút. Chứng minh rằng $$[X, Y] \subset K$$ là một cạnh của $$K$$ nếu và chỉ nếu $$[X, Y]$$ là một đoạn thẳng cực đại của $$K$$. Chứng minh rằng $$M \in K$$ là một đỉnh của $$K$$ nếu và chỉ nếu nó là điểm biên của đúng 2 cạnh.

**Định nghĩa 3.3.** **Kết** là một tập hợp có dạng $$L = \bigcup_{i=1}^k K_i$$, trong đó mỗi $$K_i$$ là một nút (gọi là một *thành phần* của $$L$$) sao cho 2 nút bất kỳ không giao nhau.

![Phép biến đổi Delta](/public/pi/tap2-so02/figures/nut-hinh-02-bien-doi-delta.svg)

**Định nghĩa 3.4.**
(a) Giả sử $$L, L'$$ là kết và $$T$$ là một tam giác có 3 cạnh $$e_1, e_2, e_3$$ sao cho $$T \cap L = e_1$$ và $$L' = (L \setminus e_1) \cup e_2 \cup e_3$$ (xem *Hình 2*). Ta nói $$L'$$ nhận được từ $$L$$ bằng một phép biến đổi $$\Delta$$.
(b) Kết $$L'$$ là *tương đương* kết $$L$$, ký hiệu là $$L \sim L'$$, nếu $$L'$$ có thể nhận được từ $$L$$ bởi một dãy các phép biến đổi $$\Delta$$.
(c) Một kết là *không-kết* (hay *không-nút* nếu có 1 thành phần) nếu nó tương đương với một kết nằm trong một mặt phẳng.

**Bài tập 3.5.** Chứng minh rằng mọi không-nút tương đương với một nút là hợp của 3 cạnh của một tam giác.

**Bài tập 3.6\*.** Giả sử $$K = [M_1, M_2, \ldots, M_n]$$ là một nút. Chứng minh rằng tồn tại $$\varepsilon > 0$$ sao cho nếu $$d(M_i, M'_i) < \varepsilon$$ thì $$[M'_1, M'_2, \ldots, M'_n]$$ là một nút tương đương với $$K$$.

**Bài tập 3.7.** Giả sử $$\varphi: \mathbb{R}^3 \to \mathbb{R}^3$$ là một phép quay, tịnh tiến, hoặc vị tự và $$L$$ là một kết. Chứng minh rằng $$\varphi(L)$$ tương đương với $$L$$.

Nút trơn được định nghĩa qua hàm $$F: \mathbb{R} \to \mathbb{R}^3$$ có đạo hàm liên tục, $$(f'_1(x))^2 + (f'_2(x))^2 + (f'_3(x))^2 \ne 0$$, tuần hoàn chu kỳ $$1$$ và đơn ánh trên $$[0, 1)$$. Khi $$n$$ đủ lớn, đường gấp khúc $$K_n = [F(0), F(1/n), \ldots, F((n-1)/n)]$$ xác định một lớp tương đương duy nhất của nút.

### 3.3. Bất biến kết

Một **bất biến kết** là một hàm $$I$$ từ tập hợp các kết vào một tập $$A$$ nào đó sao cho nếu $$L \sim L'$$ thì $$I(L) = I(L')$$. Nếu $$I(L) \ne I(L')$$ thì $$L \not\sim L'$$, và ta nói bất biến $$I$$ phân biệt được $$L$$ và $$L'$$.

### 3.4. Lược đồ kết

Ký hiệu $$p: \mathbb{R}^3 \to \mathbb{R}^2$$ là phép chiếu lên mặt phẳng của 2 trục đầu tiên: $$p(x_1, x_2, x_3) = (x_1, x_2)$$. Một điểm $$X \in p(L)$$ được gọi là *đơn* nếu chỉ có đúng một điểm của $$L$$ chiếu xuống $$X$$.

**Định nghĩa 3.8.** Kết $$L$$ được gọi là **chính quy** đối với $$p$$ nếu:
- tất cả các điểm của $$p(L)$$ là đơn, ngoại trừ một số hữu hạn điểm;
- nếu $$X \in p(L)$$ là không đơn thì có đúng 2 điểm của $$L$$ chiếu xuống $$X$$ (gọi là *điểm kép*);
- ảnh của một đỉnh của $$L$$ là đơn.

![Các tình huống không xuất hiện nếu L chính quy đối với p](/public/pi/tap2-so02/figures/nut-hinh-03-hinh-chieu-cam.svg)

**Bài tập 3.9.** Chứng minh rằng $$c$$ là một điểm kép của $$D$$ nếu và chỉ nếu nó là giao điểm của 2 cạnh không liên tiếp của $$D$$.

Tại mỗi điểm kép $$c$$ của $$p(L)$$, so sánh tọa độ $$x_3$$ cho biết đoạn nào là *đoạn trên* (vẽ liền nét) và đoạn nào là *đoạn dưới* (vẽ đứt khúc nhỏ tại $$c$$). Tập hợp $$p(L)$$ cùng với thông tin trên/dưới tại mỗi điểm kép gọi là **lược đồ kết** của $$L$$ (*Hình 4*). Nếu một hình chiếu kết có $$n$$ điểm kép thì nó có $$2^n$$ lược đồ kết khác nhau.

![Điểm kép và nhánh trên dưới](/public/pi/tap2-so02/figures/nut-hinh-04-diem-kep.svg)

**Bài tập 3.10.** Chứng minh rằng trong $$2^n$$ lược đồ kết này luôn có ít nhất một không-kết.

**Mệnh đề 3.11.** Mọi kết $$L$$ đều có kết tương đương $$L'$$ chính quy đối với $$p$$.

**Bài tập 3.12.** (a\*) Tìm các vector đơn vị $$v \in S^2$$ sao cho phép chiếu $$p_v$$ làm cho 1 đỉnh và 1 cạnh trùng nhau hoặc 3 cạnh có điểm chung. (b) Chứng minh tính ổn định của tính chính quy khi nhiễu nhẹ các đỉnh.

### 3.5. Số điểm kép

**Định nghĩa 3.13.** **Số điểm kép** của kết $$L$$, ký hiệu $$\operatorname{cn}(L)$$, là số nguyên $$n$$ nhỏ nhất sao cho có một lược đồ kết tương đương với $$L$$ và có $$n$$ điểm kép.

**Bài tập 3.14.** Chứng minh rằng nếu $$K$$ là một nút không phải không-nút thì $$\operatorname{cn}(K) \ge 3$$. Với nút ba lá $$T$$, ta có $$\operatorname{cn}(T) \le 3$$, và về sau sẽ chứng minh $$\operatorname{cn}(T) = 3$$.

### 3.6. Phép biến đổi Reidemeister

![Các phép biến đổi Reidemeister](/public/pi/tap2-so02/figures/nut-hinh-05-reidemeister.svg)

Các phép biến đổi $$R_0$$ (biến đổi phẳng bảo toàn điểm kép), $$R_1$$ (thêm/bớt một vòng xoắn), $$R_2$$ (trượt hai dây qua nhau tạo/hủy 2 điểm kép), và $$R_3$$ (dịch chuyển một dây qua giao điểm của hai dây kia) đều không làm thay đổi lớp tương đương kết.

**Định lý 3.15 (Reidemeister).** Hai lược đồ kết $$D, D'$$ xác định cùng một lớp tương đương kết, tức là $$L(D) \sim L(D')$$, nếu và chỉ nếu $$D'$$ có thể nhận được từ $$D$$ bởi một số hữu hạn phép biến đổi Reidemeister $$R_0, R_1, R_2, R_3$$.

### 3.7. Kết có hướng

**Định nghĩa 3.16 & 3.17.** Hướng của một đoạn thẳng là sự lựa chọn điểm đầu và điểm cuối (biểu diễn bằng mũi tên). Hướng của một kết $$L$$ là sự lựa chọn hướng trên mỗi cạnh sao cho mỗi đỉnh là điểm đầu của một cạnh và điểm cuối của cạnh khác. Mỗi nút có $$2$$ hướng khác nhau; kết có $$k$$ thành phần có $$2^k$$ hướng.

**Bài tập 3.18.** Chứng minh rằng bất kỳ 2 hướng nào của một không-kết đều cho ra 2 kết tương đương nhau.

![Các phép biến đổi Reidemeister có hướng](/public/pi/tap2-so02/figures/nut-hinh-06-reidemeister-co-huong.svg)

Mặc dù tổng cộng có $$2^0 + 2^1 + 2^2 + 2^3 = 14$$ phép biến đổi Reidemeister có hướng (tính theo hướng các nhánh trong miền giá), Polyak (2016) đã chứng minh chỉ cần 5 phép biến đổi cơ bản như trên *Hình 10* là đủ.

**Định lý 3.19 (Polyak 2016).** Hai lược đồ kết định hướng $$D, D'$$ xác định cùng một lớp kết định hướng tương đương nếu và chỉ nếu $$D'$$ có thể nhận được từ $$D$$ bằng một số hữu hạn phép biến đổi $$\vec{R}_0, \vec{R}_1$$ (hai hướng), $$\vec{R}_2, \vec{R}_3$$.

*(Còn nữa)*
