---
layout: pi_article
issue_slug: "tap3-so12"
volume: 3
issue: 12
year: 2019
slug: "day-truy-hoi-tuyen-tinh-cap-mot-phan-ii"
section: "Học cùng Pi"
title: "Dãy truy hồi tuyến tính cấp một (Một mô hình toán học đơn giản của nhiều bài toán thực tế, phần II)"
author: "Lê Đại Hải, Mai Công Mãn, Tạ Duy Phượng"
pages: "16-22"
lang: vi
permalink: /pi/tap3-so12/day-truy-hoi-tuyen-tinh-cap-mot-phan-ii/
---

## 2. Mô hình toán học

Tất cả các dạng toán thực tế trình bày trong Mục 1 (xem phần I của bài báo này trong Tạp chí Pi, số tháng 11 năm 2019) đều dẫn đến một mô hình toán học đơn giản là *Dãy truy hồi tuyến tính cấp một*.

### 2.1. Khái niệm

*Dãy truy hồi tuyến tính cấp một* là dãy cho bởi hệ thức

$$x_{n+1} = q x_n + d_n, \quad n = 0, 1, 2, \dots \quad (1)$$

Ở đó, $$q$$ là một hằng số cho trước.

Nếu $$q = 1, d_n \equiv d$$, với $$d$$ là một hằng số, thì $$x_{n+1} = x_n + d$$. Đây chính là *cấp số cộng* (số hạng sau bằng số hạng liền trước cộng với một số $$d$$ không đổi).

Nếu $$d_n \equiv 0$$ thì $$x_{n+1} = q x_n$$. Đây chính là *cấp số nhân* (số hạng sau bằng số hạng liền trước nhân với một số $$q$$ không đổi).

Dãy $$x_{n+1} = q x_n$$ còn được gọi là *dãy truy hồi tuyến tính cấp một thuần nhất với hệ số hằng*.

Như vậy, dãy truy hồi tuyến tính cấp một có thể được coi như là một khái niệm mở rộng của cả cấp số cộng và cấp số nhân.

Nếu $$d_n \not\equiv 0$$ thì dãy (1) được gọi là *dãy truy hồi tuyến tính cấp một không thuần nhất*.

Bằng quy nạp ta dễ dàng tính được số hạng tổng quát của (1):

$$x_n = q^n x_0 + q^{n-1} d_0 + q^{n-2} d_1 + \dots + q d_{n-2} + d_{n-1}$$

hay

$$x_n = q^n x_0 + \sum_{k=0}^{n-1} q^{n-1-k} d_k. \quad (2)$$

**Nhận xét 2.1.1.** Tuy nhiên, trong thực tế, công thức (2) thường không phải là công thức thuận tiện để tính giá trị của $$x_n$$. Trong đoạn sau, ta sẽ đưa ra một phương pháp khác, khá thông dụng, để tính số hạng tổng quát của $$x_n$$.

### 2.2. Số hạng tổng quát của dãy truy hồi tuyến tính không thuần nhất

Trong phần này, ta sẽ giới thiệu một phương pháp khá hiệu quả để xác định số hạng tổng quát của một dãy truy hồi tuyến tính cấp một.

Một dãy $$\{\bar{x}_n\}$$ bất kỳ thỏa mãn hệ thức (1) được gọi là *nghiệm riêng* của (1).

Ta gọi hệ thức

$$x_{n+1} = q x_n$$

là *hệ thức thuần nhất liên kết với* (1). Như đã thấy, các dãy thỏa mãn hệ thức thuần nhất liên kết với (1) chính là các cấp số nhân với công bội bằng $$q$$, nói cách khác, các dãy $$\{y_n\}$$ có số hạng tổng quát $$y_n = C q^n$$ với $$C$$ là một hằng số.

**Mệnh đề 2.2.1.** *Một dãy truy hồi tuyến tính không thuần nhất (1) luôn có thể được biểu diễn thành tổng của một nghiệm riêng (1) với một dãy truy hồi tuyến tính thuần nhất liên kết với (1). Tức là, nếu $$\{x_n\}$$ thỏa mãn (1) thì*

$$x_n = y_n + \bar{x}_n,$$

*trong đó $$\{\bar{x}_n\}$$ là một nghiệm riêng của (1) và $$y_{n+1} = q y_n$$ với mọi $$n = 0, 1, \dots$$*

**Chứng minh.** Giả sử $$\{x_n\}$$ thỏa mãn (1) và $$\{\bar{x}_n\}$$ là một nghiệm riêng của (1). Đặt $$y_n = x_n - \bar{x}_n$$. Khi đó $$x_n = y_n + \bar{x}_n$$. Như vậy, ta chỉ cần chỉ ra rằng $$\{y_n\}$$ thỏa mãn hệ thức thuần nhất liên kết với (1). Ta có, theo định nghĩa của $$\{x_n\}$$ và $$\{\bar{x}_{n+1}\}$$,

$$\begin{aligned}
y_{n+1} &= x_{n+1} - \bar{x}_{n+1} \\
&= q x_n + d_n - (q \bar{x}_n + d_n) \\
&= q x_n - q \bar{x}_n = q (x_n - \bar{x}_n) = q y_n.
\end{aligned}$$

Nghĩa là, $$\{y_n\}$$ thỏa mãn hệ thức thuần nhất liên kết với (1).

Như vậy, Mệnh đề 2.2.1 cho thấy số hạng tổng quát của (1) được cho bởi công thức

$$x_n = C q^n + \bar{x}_n,$$

trong đó $$\bar{x}_n$$ một nghiệm riêng bất kỳ của (1) và $$C$$ là một hằng số nào đó.

Để xác định hằng $$C$$, ta có thể so sánh hai vế của đẳng thức trên đây tại một giá trị $$n$$ đặc biệt. Chẳng hạn, với $$n = 0$$, ta thấy rằng số hạng tổng quát của (1) ứng với giá trị ban đầu $$x_0$$ có dạng

$$x_n = q^n (x_0 - \bar{x}_0) + \bar{x}_n.$$

### 2.3. Tìm nghiệm riêng trong một số trường hợp đặc biệt

Theo Mệnh đề 2.2.1, để tìm số hạng tổng quát của dãy (1), ta phải tìm một nghiệm riêng của (1). Dưới đây ta sẽ tìm nghiệm riêng của (1) trong một số trường hợp đặc biệt, nhưng khá phổ biến trong các ví dụ.

**Mệnh đề 2.3.1.** *Giả sử $$d_n = P_k(n)$$ là một đa thức bậc $$k$$ của $$n$$. Khi đó một nghiệm riêng $$\{\bar{x}_n\}$$ của (1) có thể được tìm thấy dưới dạng*
- *Nếu $$q \neq 1$$, $$\bar{x}_n = Q_k(n)$$, với $$Q_k$$ là đa thức bậc $$k$$.*
- *Nếu $$q = 1$$, $$\bar{x}_n = n Q_k(n)$$, với $$Q_k$$ là một đa thức bậc $$k$$.*

**Chứng minh.** Ta chứng minh cho trường hợp $$k = 2$$. Giả sử $$d_n$$ là một đa thức bậc hai của $$n$$, tức là $$d_n = P_2(n) = a_0 n^2 + a_1 n + a_2$$.

*Trường hợp 1:* $$q \neq 1$$. Ta tìm nghiệm riêng của (1) dưới dạng $$\bar{x}_n = Q_2(n) = C_0 n^2 + C_1 n + C_2$$.

Dãy $$\{\bar{x}_n\}$$ là một nghiệm riêng của (1) nếu đẳng thức sau đúng với mọi $$n$$:

$$C_0 (n+1)^2 + C_1 (n+1) + C_2 = q(C_0 n^2 + C_1 n + C_2) + a_0 n^2 + a_1 n + a_2.$$

So sánh hệ số hai vế ta được:

$$(1 - q) C_0 = a_0,$$
$$2 C_0 + C_1 = q C_1 + a_1,$$
$$C_0 + C_1 + C_2 = q C_2 + a_2.$$

Suy ra $$C_0 = \frac{a_0}{1 - q}$$. Từ đây dễ dàng tìm được $$C_1$$ và $$C_2$$.

*Trường hợp 2:* $$q = 1$$. Ta tìm nghiệm riêng của (1) dưới dạng $$\bar{x}_n = n Q_2(n) = n(C_0 n^2 + C_1 n + C_2)$$.

Thay vào (1) được đẳng thức đúng với mọi $$n$$:

$$(n+1)(C_0 (n+1)^2 + C_1 (n+1) + C_2) = n(C_0 n^2 + C_1 n + C_2) + a_0 n^2 + a_1 n + a_2.$$

Mở ngoặc và so sánh hệ số hai vế ta tìm được $$C_0, C_1, C_2$$. Cụ thể hơn, xem các ví dụ dưới.

Bạn đọc tự chứng minh trường hợp $$k$$ bất kỳ hoặc xem, ví dụ, [6], trang 12; [7], trang 47.

**Ví dụ 2.3.1.** Xét dãy truy hồi tuyến tính

$$x_{n+1} = x_n + n, \quad n = 0, 1, 2, \dots \quad (3)$$

Số hạng tổng quát của dãy thuần nhất liên kết với (3), nói cách khác, dãy $$x_{n+1} = x_n$$ là $$x_n = C$$.

Do ở đây $$d_n = n$$ là một đa thức bậc nhất của $$n$$, ta sẽ tìm một nghiệm riêng của dãy (3) dưới dạng đa thức bậc hai của $$n$$: $$\bar{x}_n = n(C_0 n + C_1)$$. Thay vào (3) được đẳng thức đúng với mọi $$n$$:

$$(n+1)(C_0 (n+1) + C_1) = n(C_0 n + C_1) + n.$$

So sánh hệ số của hai vế ta được $$C_0 = \frac{1}{2}$$, $$C_1 = -\frac{1}{2}$$. Như vậy,

$$\bar{x}_n = n\left(\frac{1}{2}n - \frac{1}{2}\right).$$

Vậy số hạng tổng quát của (3) có dạng

$$x_n = C + \frac{n(n-1)}{2}.$$

Nếu cho trước $$x_0$$ thì số hạng tổng quát của (3) là

$$x_n = x_0 + \frac{n(n-1)}{2}.$$

Đặc biệt, nếu $$x_0 = 0$$ thì số hạng tổng quát của (3) là

$$x_n = \frac{n(n-1)}{2}.$$

**Nhận xét 2.3.1.** Nếu $$x_0 = 0$$ thì

$$x_{n+1} = x_n + n = x_{n-1} + (n-1) + n = \dots = 1 + 2 + \dots + n.$$

Như vậy, $$x_{n+1}$$ chính là tổng $$S_n$$ của $$n$$ số tự nhiên khác $$0$$ đầu tiên và $$x_{n+1} = x_n + n = \frac{n(n+1)}{2}$$.

Ta cũng đã biết cách tính $$S_n = 1 + 2 + \dots + n$$ như sau. Viết lại tổng trên dưới dạng

$$S_n = n + (n-1) + \dots + 2 + 1.$$

Cộng hai đẳng thức trên ta được

$$2S = (1 + 2 + \dots + n) + (n + (n-1) + \dots + 1) = \underbrace{(n+1) + \dots + (n+1)}_{n} = n(n+1).$$

Vậy $$S_n = \frac{n(n+1)}{2}$$.

**Nhận xét 2.3.2.** Mệnh đề 2.2.1 cũng đúng cho dãy cho bởi hệ thức sau, là dãy tổng quát của (1):

$$a x_{n+1} + b x_n = d_n, \quad n = 1, 2, \dots$$

trong đó $$a, b$$ là các hằng số và $$a \neq 0$$.

**Ví dụ 2.3.2.** Tìm số hạng tổng quát của dãy

$$3 x_{n+1} - 2 x_n = n + 1, \quad x_0 = 1. \quad (4)$$

**Giải.** Số hạng tổng quát của dãy cho bởi hệ thức thuần nhất

$$3 x_{n+1} - 2 x_n = 0 \quad \text{hay là} \quad x_{n+1} = \frac{2}{3} x_n,$$

được cho bởi

$$x_n = C\left(-\frac{b}{a}\right)^n = C\left(\frac{2}{3}\right)^n, \quad n = 0, 1, 2, \dots$$

Vì $$q = \frac{2}{3} \neq 1$$ và $$d_n = n + 1$$ là một đa thức bậc nhất của $$n$$ nên ta tìm nghiệm riêng của (4) dưới dạng đa thức bậc nhất $$\bar{x}_n = C_0 n + C_1$$.

Thay vào (4) ta được

$$3[C_0(n+1) + C_1] - 2(C_0 n + C_1) = n + 1$$

đúng với mọi $$n$$. Suy ra $$C_0 = 1, C_1 = -2$$.

Vậy $$\bar{x}_n = n - 2$$ và nghiệm tổng quát của (4) là $$x_n = C\left(\frac{2}{3}\right)^n + n - 2$$.

Vì $$x_0 = 1$$ nên $$1 = C - 2$$ hay $$C = 3$$. Vậy số hạng tổng quát của (4) ứng với điều kiện ban đầu $$x_0 = 1$$ là $$x_n = 3\left(\frac{2}{3}\right)^n + n - 2$$.

#### 2.3.1. Trường hợp đặc biệt $$d_n \equiv d$$

Nếu $$d_n \equiv d$$, với $$d$$ là một hằng số, thì hệ thức truy hồi (1) có dạng

$$x_{n+1} = q x_n + d. \quad (5)$$

Nếu $$q \neq 1$$ thì ta có thể tìm một nghiệm riêng dạng $$\bar{x}_n = C_0$$, với $$C_0$$ là một hằng số. Thay vào (5) ta được $$C_0 = q C_0 + d$$, suy ra $$C_0 = \frac{d}{1 - q}$$. Vậy số hạng tổng quát của (5) là

$$x_n = C q^n + \frac{d}{1 - q},$$

trong đó $$C$$ là một hằng số. Ta có thể xác định giá trị của $$C$$ nếu biết $$x_0$$. Thật vậy, $$C = x_0 - \frac{d}{1 - q}$$. Có nghĩa là, số hạng tổng quát của (5) với số hạng ban đầu $$x_0$$ được cho bởi

$$x_n = q^n x_0 + \frac{d(1 - q^n)}{1 - q}. \quad (6)$$

**Nhận xét 2.3.3.** Trực tiếp, từ công thức (1), khi $$q \neq 1$$, ta cũng có:

$$\begin{aligned}
x_n &= q x_{n-1} + d = q(q x_{n-2} + d) + d \\
&= q^2 x_{n-2} + qd + d = \dots \\
&= q^n x_0 + (q^{n-1} + q^{n-2} + \dots + q + 1) d \\
&= q^n x_0 + \frac{q^n - 1}{q - 1} d.
\end{aligned}$$

Khi $$q = 1$$ và $$d_n \equiv d$$ thì (1) trở thành

$$x_{n+1} = x_n + d.$$

Số hạng tổng quát của dãy thuần nhất liên kết với nó là $$x_n \equiv C$$, với $$C$$ là một hằng số. Một nghiệm riêng có thể được tìm dưới dạng $$x_n = C_0 n$$. Thay vào phương trình $$x_{n+1} = x_n + d$$ ta được $$C_0(n+1) = C_0 n + d$$. Suy ra $$C_0 = d$$.

Vậy số hạng tổng quát của dãy $$x_{n+1} = x_n + d$$ (cấp số cộng) là $$x_n = C + nd$$.

Nếu $$x_0$$ cho trước thì

$$x_n = x_0 + nd. \quad (7)$$

Đây chính là công thức tính số hạng tổng quát của cấp số cộng khi biết số hạng đầu tiên và công sai $$d$$.

Công thức này cũng dễ dàng chứng minh trực tiếp như sau:

$$x_n = x_{n-1} + d = (x_{n-2} + d) + d = \dots = x_0 + nd.$$

Tổng $$n$$ số hạng đầu của cấp số cộng là:

$$S_n = x_0 + x_1 + \dots + x_{n-1} = x_0 + (x_0 + d) + \dots + (x_0 + (n-1)d) = n x_0 + \frac{n(n-1)}{2} d.$$

#### 2.3.2. Trường hợp đặc biệt $$d_n \equiv 0$$

Nếu $$d_n \equiv 0$$ thì từ công thức (6) ta lại có công thức số hạng tổng quát của cấp số nhân $$x_{n+1} = q x_n$$ là $$x_n = q^n x_0$$.

Tổng $$n$$ số hạng đầu của cấp số nhân $$S_n$$ là:

$$S_n = x_0 + x_1 + \dots + x_{n-1} = x_0 + q x_0 + q^2 x_0 + \dots + q^{n-1} x_0 = (1 + q + \dots + q^{n-1}) x_0 = \frac{1 - q^n}{1 - q} x_0.$$

**Nhận xét 2.3.4.** Ở đây chỉ trình bày cách tìm số hạng tổng quát của dãy truy hồi tuyến tính cấp một trong một trường hợp đơn giản (Mệnh đề 2.3.1). Có thể tìm hiểu sâu hơn về dãy truy hồi qua các tài liệu [2]–[8].

### 2.4. Nguyên lý chồng chất nghiệm

**Mệnh đề 2.4.1.** *Giả sử $$d_n = d_n^{(1)} + d_n^{(2)}$$ và $$\bar{x}_n^{(i)}$$, $$i = 1, 2$$, tương ứng là nghiệm riêng của các hệ thức truy hồi $$x_{n+1} = q x_n + d_n^{(i)}$$, $$i = 1, 2$$. Khi ấy $$\bar{x}_n = \bar{x}_n^{(1)} + \bar{x}_n^{(2)}$$ là nghiệm riêng của hệ thức*

$$x_{n+1} = q x_n + d_n = q x_n + d_n^{(1)} + d_n^{(2)}.$$

**Chứng minh.** Vì $$\bar{x}_n^{(i)}$$, $$i = 1, 2$$, tương ứng là nghiệm của các hệ thức truy hồi $$x_{n+1} = q x_n + d_n^{(i)}$$ nên $$\bar{x}_{n+1}^{(1)} = q \bar{x}_n^{(1)} + d_n^{(1)}$$ và $$\bar{x}_{n+1}^{(2)} = q \bar{x}_n^{(2)} + d_n^{(2)}$$.

Nếu $$\bar{x}_n = \bar{x}_n^{(1)} + \bar{x}_n^{(2)}$$ thì

$$\begin{aligned}
\bar{x}_{n+1} &= q \bar{x}_n + d_n^{(1)} + d_n^{(2)} \\
&= q(\bar{x}_n^{(1)} + \bar{x}_n^{(2)}) + d_n^{(1)} + d_n^{(2)} \\
&= q \bar{x}_n^{(1)} + d_n^{(1)} + q \bar{x}_n^{(2)} + d_n^{(2)} \\
&= \bar{x}_{n+1}^{(1)} + \bar{x}_{n+1}^{(2)}.
\end{aligned}$$

Vậy $$\bar{x}_n = \bar{x}_n^{(1)} + \bar{x}_n^{(2)}$$ là nghiệm của

$$x_{n+1} = q x_n + d_n = q x_n + d_n^{(1)} + d_n^{(2)}.$$

**Nhận xét 2.4.1.** Mệnh đề 2.4.1 nói rằng, để tìm nghiệm riêng của hệ thức truy hồi

$$x_{n+1} = q x_n + d_n^{(1)} + d_n^{(2)}, \quad (8)$$

ta chỉ cần tìm nghiệm riêng của các hệ thức đơn giản hơn

$$x_{n+1} = q x_n + d_n^{(i)}, \quad i = 1, 2.$$

Mệnh đề 2.4.1 có thể mở rộng cho trường hợp

$$d_n = \sum_{i=1}^k d_n^{(i)}.$$

## 3. Ứng dụng của dãy truy hồi cấp một trong giải toán và trong các bài toán thực tế

**Nhận xét 3.1.** Các công thức nghiệm của dãy truy hồi tuyến tính cấp một trong Mục 2 (và trong Tài liệu tham khảo) rất có ích trong giải toán và trong giải các bài toán thực tế.

### 3.1. Tính tổng

Các công thức số hạng tổng quát của dãy truy hồi trong Mục 2 có thể được sử dụng để tính các tổng. Xét các ví dụ sau.

**Ví dụ 3.1.1.** Xét dãy truy hồi

$$x_{n+1} = x_n + (n+1)^2. \quad (9)$$

Nghiệm của hệ thức thuần nhất liên kết $$x_{n+1} = x_n$$ là $$x_n = C$$, với $$C$$ là một hằng số.

Vì $$q = 1$$ và $$d_n = (n+1)^2$$ là một tam thức bậc hai nên ta tìm nghiệm riêng dưới dạng

$$\bar{x}_n = n(C_0 n^2 + C_1 n + C_2).$$

Thay vào (9) được đẳng thức đúng với mọi $$n$$:

$$(n+1)(C_0 (n+1)^2 + C_1 (n+1) + C_2) = n(C_0 n^2 + C_1 n + C_2) + (n+1)^2.$$

Suy ra $$C_0 = \frac{1}{3}, C_1 = \frac{1}{2}, C_2 = \frac{1}{6}$$.

Vậy số hạng tổng quát của (9) là $$x_n = C + \frac{1}{3} n^3 + \frac{1}{2} n^2 + \frac{1}{6} n$$.

Nếu cho trước $$x_0$$ thì số hạng tổng quát là

$$x_n = x_0 + \frac{1}{3} n^3 + \frac{1}{2} n^2 + \frac{1}{6} n.$$

Nếu $$x_0 = 0$$ thì số hạng tổng quát là

$$x_n = \frac{1}{3} n^3 + \frac{1}{2} n^2 + \frac{1}{6} n.$$

**Nhận xét 3.1.2.** Nếu $$x_0 = 0$$ thì

$$x_{n+1} = x_n + (n+1)^2 = x_{n-1} + n^2 + (n+1)^2 = \dots = 1^2 + 2^2 + \dots + n^2 + (n+1)^2.$$

hay $$x_n = 1^2 + 2^2 + \dots + n^2$$.

Như vậy, trong trường hợp này, $$x_n$$ chính là tổng của $$n$$ số chính phương đầu tiên và

$$x_n = \frac{1}{3} n^3 + \frac{1}{2} n^2 + \frac{1}{6} n = \frac{n(n+1)(2n+1)}{6}.$$

Suy ra công thức tính tổng của $$n$$ số chính phương đầu tiên:

$$1^2 + 2^2 + 3^2 + \dots + n^2 = \frac{n(n+1)(2n+1)}{6}.$$

**Ví dụ 3.1.2.** Xét dãy truy hồi

$$x_{n+1} = x_n + (2n+1)^2. \quad (10)$$

Số hạng tổng quát của hệ thức thuần nhất liên kết $$x_{n+1} = x_n$$ là $$x_n = C$$.

Vì $$q = 1$$ và $$d_n = (2n+1)^2$$ là một tam thức bậc hai nên ta tìm nghiệm riêng của (10) dưới dạng đa thức bậc ba $$\bar{x}_n = n(C_0 n^2 + C_1 n + C_2)$$.

Thay vào (10) được đẳng thức đúng với mọi $$n$$:

$$(n+1)(C_0 (n+1)^2 + C_1 (n+1) + C_2) = n(C_0 n^2 + C_1 n + C_2) + (2n+1)^2.$$

Suy ra $$C_0 = \frac{4}{3}$$, $$C_1 = 0$$, $$C_2 = -\frac{1}{3}$$.

Vậy số hạng tổng quát của (10) là

$$x_n = C + \frac{4}{3} n^3 - \frac{1}{3} n.$$

Nếu cho trước $$x_0$$ thì số hạng tổng quát là

$$x_n = x_0 + \frac{4}{3} n^3 - \frac{1}{3} n.$$

Nếu $$x_0 = 0$$ thì số hạng tổng quát là

$$x_n = \frac{4}{3} n^3 - \frac{1}{3} n.$$

**Nhận xét 3.1.3.** Nếu $$x_0 = 0$$ thì

$$x_{n+1} = x_n + (2n+1)^2 = x_{n-1} + (2n-1)^2 + (2n+1)^2 = \dots = 1^2 + 3^2 + \dots + (2n+1)^2.$$

Vậy, $$x_n$$ chính là tổng của $$n$$ số chính phương lẻ đầu tiên và

$$x_n = \frac{4}{3} n^3 - \frac{1}{3} n = \frac{1}{3} n (4n^2 - 1) = \frac{1}{3} n (2n-1)(2n+1).$$

Vậy tổng bình phương của $$n$$ số lẻ đầu tiên:

$$S_n = 1^2 + 3^2 + \dots + (2n-1)^2 = \frac{1}{3} n (2n-1)(2n+1).$$

**Tiểu kết.** Như vậy, có thể sử dụng cách tìm số hạng tổng quát của dãy truy hồi trong các ví dụ trên như *một phương pháp để tính tổng*. Phương pháp này hay hơn cách chứng minh quy nạp ở chỗ, chứng minh quy nạp thường phải *biết trước* công thức số hạng tổng quát, còn phương pháp dãy truy hồi cho cách *tìm số hạng tổng quát*. Phương pháp này cũng cho phép sáng tạo các bài tập tính tổng của các số hạng theo một quy luật nào đó. Ví dụ: tổng lập phương các số lẻ,... Có thể sử dụng dãy truy hồi (xem [2]–[8]) để tìm tổng của các biểu thức lượng giác, biểu thức chứa hàm mũ,...

### 3.2. Cuộn giấy, cuộn vải (tiếp theo Mục 1.6)

**Ví dụ 3.2.1.** Cuộn giấy quấn quanh một lõi đường kính $$d_0$$ bằng $$4\text{ cm}$$ được $$70$$ vòng. Biết bề dày của giấy là $$t = 0{,}07\text{ cm}$$. Tính chiều dài của cuộn giấy.

**Giải.** Giả sử $$x_n\text{ (cm)}$$, ($$x_0 = 0$$), là chiều dài cuộn giấy khi quấn $$n$$ vòng quanh lõi. Vì đường kính ngoài của cuộn giấy là

$$d_n = d_0 + 2tn \quad (11)$$

nên chiều dài của cuộn giấy sau $$n+1$$ vòng là

$$x_{n+1} = x_n + \pi(d_0 + 2tn). \quad (12)$$

Với $$x_0 = 0$$, theo (7), nghiệm riêng của dãy $$x_{n+1} = x_n + \pi d_0$$ là $$x_n = n \pi d_0$$. Tương tự ví dụ 2.3.1 (công thức (3)), nghiệm riêng của dãy $$x_{n+1} = x_n + 2\pi t n$$ là $$x_n = 2\pi t \times \frac{1}{2} n(n-1)$$. Theo Mệnh đề 2.4.1, số hạng tổng quát của (12) là

$$\begin{aligned}
x_n &= n \pi d_0 + 2\pi t \times \frac{1}{2} n(n-1) \\
&= n \pi d_0 + \pi t n(n-1). \quad (13)
\end{aligned}$$

Áp dụng: với $$t = 0{,}07\text{ cm}$$; $$d_0 = 4\text{ cm}$$ và $$n = 70$$ vòng thì

$$x_{70} = 4\pi \times 70 + \pi \times 0{,}07 \times 70 \times 69 \approx 1941{,}8184 \approx 1942\text{ (cm)}.$$

**Bài tập 3.2.1.**

1) Một lá nhôm mỏng được quấn quanh một ống sắt đường kính $$5\text{ cm}$$. Tổng chiều dài lá nhôm là $$10{,}25\text{ m}$$ được quấn thành $$60$$ vòng. Tính bề dày của lá nhôm.
2) Lá nhôm có bề dày $$0{,}007\text{ cm}$$ quấn quanh một ống sắt đường kính $$5\text{ cm}$$ có đường kính ngoài $$5{,}42\text{ cm}$$. Hỏi chiều dài của cuộn nhôm.

### 3.3. Tăng trưởng có điều chỉnh

Ở Mục 1.5 ta đã xét bài toán gửi tiền tiết kiệm. Bài toán này có nội dung là: ta gửi vào ngân hàng một khoản tiền (đồng) và *quên đi*, để số vốn đó tự sinh lãi, sau một thời gian ta rút tiền ra. Số tiền cả gốc lẫn lãi được tính theo công thức số hạng thứ $$n$$ của cấp số nhân là $$x_n = q^n x_0$$. Tuy nhiên, trên thực tế, ta còn gặp những bài toán phức tạp hơn: Để mua nhà, trả nợ, đóng tiền điện, tiền thuê nhà,..., ta thường hay sử dụng loại *tăng trưởng hoặc suy giảm có điều chỉnh*, tức là hàng tháng ta sẽ thường xuyên gửi vào hoặc rút ra một lượng tiền nào đó. Xét ví dụ sau.

**Ví dụ 3.3.1.** Giả sử vào ngày 01 tháng giêng ta gửi $$x_0 = 1000$$ đôla với lãi suất $$r = 0{,}5\%$$/tháng. Khi ấy, sang ngày 01 tháng hai ta có

$$1000 + 1000 \times 0{,}5\% = 1005\text{ đôla}.$$

Sang ngày 01 tháng ba ta có số tiền là

$$1005 + 1005 \times 0{,}5\% = 1010{,}025\text{ đôla}.$$

Giả sử đầu tháng ba ta rút ra $$d_1 = 100$$ đôla (tiêu đột xuất), như vậy số tiền mà ta còn lại sẽ là

$$1010{,}025 - 100 = 910{,}025\text{ đôla}.$$

Nói chung, nếu $$x_n$$ là số tiền ta có vào đầu tháng thứ $$n$$, thì số tiền ta có do gửi tiết kiệm (với lãi suất $$r\%$$) vào đầu tháng thứ $$n+1$$ là

$$x_{n+1} = x_n + r\% x_n = (1 + r\%) x_n.$$

Nếu ta thêm vào hay bớt đi một lượng tiền $$d_n$$ vào đầu tháng thứ $$n+1$$ thì số tiền sẽ là

$$x_{n+1} = (1 + r\%) x_n \pm d_n, \quad n = 0, 1, 2, 3, \dots$$

Đây là phương trình sai phân bậc nhất tuyến tính không thuần nhất (1) xét trong Mục 2.

Khi biết giá trị các đại lượng $$d_n$$, ta có thể lần lượt tính các giá trị $$x_{n+1}$$ theo công thức truy hồi (1) hoặc công thức (2) (xem các ví dụ 2.1.1 và 2.1.2).

Nếu $$d_n$$ có dạng đặc biệt, ví dụ, $$d_n \equiv d$$ hoặc $$d_n$$ là đa thức, ta có thể sử dụng các công thức trong Mục 2 để tìm $$x_n$$.

**Bài tập 3.3.1.** Bạn gửi $$1000$$ đôla được trả lãi kép theo tháng với lãi suất $$0{,}5\%$$/tháng. Giả sử mỗi tháng ta phải rút ra $$50$$ đôla để trả tiền điện. Hỏi số tiền còn lại sau một năm.

**Thay lời kết.** Bài viết minh họa khả năng sử dụng một mô hình toán học đơn giản (dãy truy hồi tuyến tính cấp một) trong giải toán và đặc biệt, trong giải các bài toán thực tế. Nếu biết khai thác các kiến thức về dãy truy hồi (phương trình sai phân) cấp một và cấp cao, xem, ví dụ, [2]–[8] thì có thể sử dụng chúng trong giải toán và/hoặc giải quyết được những lớp bài toán thực tế phức tạp hơn. Có thể tham khảo các bài toán về dãy truy hồi trong các đề thi *Giải toán trên máy tính* trong [1] và [6].

**Lời cảm ơn.** Các tác giả chân thành cám ơn PGS TSKH Phạm Huy Điển và GS TSKH Phùng Hồ Hải đã đọc, góp ý về bài viết, giúp nâng cao đáng kể chất lượng bản thảo.

## Tài liệu

1. Trần Đỗ Minh Châu, Tạ Duy Phượng, Nguyễn Khắc Toàn, *Tuyển tập các đề thi Giải toán trên máy tính, Trung học cơ sở 2003 – 2011*, Nhà xuất bản Giáo dục Việt Nam, 2013.
2. Lê Đình Định, *Bài tập Phương trình sai phân*, Nhà xuất bản Giáo dục Việt Nam, 2011.
3. Phùng Hồ Hải, *Dãy số*, Tạp chí *Pi*, Số 5, 6, 7, Tập 3 (2019).
4. Nguyễn Văn Mậu, *Một số bài toán chọn lọc về dãy số*, Nhà xuất bản Giáo dục, 2006.
5. Nguyễn Văn Mậu (Chủ biên), Trần Nam Dũng, Nguyễn Minh Tuấn, *Chuyên đề chọn lọc Dãy số và áp dụng*, Nhà xuất bản Giáo dục, 2008.
6. Tạ Duy Phượng, Phạm Thị Hồng Lý, *Một số dạng toán thi học sinh giỏi Giải toán trên máy tính–Phương trình sai phân*, Nhà xuất bản Giáo dục, 2005, 2006, 2008.
7. Lê Đình Thịnh, Lê Đình Định, *Phương trình sai phân*, Nhà xuất bản Đại học Quốc gia Hà Nội, 2004.
8. Stephen Barnett (1998), *Discrete Mathematics*, Addison Wesley Longman.
