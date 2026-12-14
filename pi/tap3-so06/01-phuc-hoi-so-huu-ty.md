---
layout: pi_article
issue_slug: "tap3-so06"
volume: 3
issue: 6
year: 2019
slug: "phuc-hoi-so-huu-ty"
section: "Đường vào Toán học"
title: "Thuật toán phục hồi số hữu tỷ"
author: "Nguyễn Hùng Sơn"
pages: "1-6"
lang: vi
permalink: /pi/tap3-so06/phuc-hoi-so-huu-ty/
---

*Nguyễn Hùng Sơn (ĐHTH Warsaw, Ba Lan)*

## 1. Mở đầu

Cách đây không lâu tôi có đố các bạn trẻ một bài toán nhỏ, nhưng mang tính thực tế, như sau:

Một vị giáo sư toán-tin rất cẩn thận nhưng đãng trí. Cách đây vài hôm, ngân hàng gửi ông một bức thư thông báo mật khẩu của thẻ tín dụng. Mật khẩu là một số có sáu chữ số: $$\overline{abcdef}$$. Ông không muốn giữ lại bức thư vì sợ nó có thể lọt vào tay kẻ gian. Vì vậy, ông đã dùng một chiếc máy tính bỏ túi loại đơn giản nhất (gồm 4 phép $$+, -, \times, :$$ và 10 chữ số) để tính tỷ lệ $$\frac{\overline{abc}}{\overline{def}}$$, và ông đã nhận được kết quả gần đúng là $$0{,}195323246$$. Ông đã ghi lại kết quả này lên một tờ giấy và hủy bức thư cùng mật khẩu mà ngân hàng gửi cho ông.

Hôm nay, vị giáo sư muốn sử dụng thẻ tín dụng, nhưng loay hoay mãi chưa tìm lại được mật khẩu. Bạn hãy giúp vị giáo sư tìm lại được mật khẩu trong thời gian ngắn nhất nếu ông chỉ có trong tay chiếc máy tính bỏ túi, và theo bạn mật khẩu cần tìm là gì?

Thực ra, bài toán này liên quan đến một số ứng dụng của thuật toán Euclid và lý thuyết về phân số chuỗi trong số học. Sau đây, chúng ta sẽ lần lượt tìm hiểu các lý thuyết liên quan, lời giải của bài toán trên, và thử làm các bài tập tương tự.

## 2. Thuật toán Euclid

Đây là một trong các phương pháp tìm ước số chung lớn nhất $$\text{ƯCLN}(a, b)$$ của hai số tự nhiên. Khoảng 300 năm trước Công Nguyên, Euclid — nhà toán học cổ người Hy Lạp — đã mô tả thuật toán này trong cuốn *Cơ sở* (*Elements*). Ý tưởng chính của thuật toán này là:

Nếu $$k, r$$ là hai số nguyên sao cho $$a = kb + r$$ thì

$$\text{ƯCLN}(a, b) = \text{ƯCLN}(r, b).$$

Trong thuật toán Euclid, ta sẽ chọn $$k$$ là thương của phép chia $$a$$ cho $$b$$ ($$k = \lfloor a/b \rfloor$$), còn $$r$$ là phần dư khi chia $$a$$ cho $$b$$ ($$r = a - \lfloor a/b \rfloor \cdot b$$).

Thuật toán này được mô tả dưới dạng biểu đồ ở Hình 1. Ví dụ nếu muốn tìm $$\text{ƯCLN}$$ của hai số $$324$$ và $$918$$ thì các bước của thuật toán sẽ như sau:

| STT | $$a$$ | $$b$$ | $$\lfloor a/b \rfloor$$ | $$r = a \bmod b$$ | $$d$$ |
|---|---|---|---|---|---|
| 1 | 324 | 918 | 0 | 324 | — |
| 2 | 918 | 324 | 2 | 270 | — |
| 3 | 324 | 270 | 1 | 54 | — |
| 4 | 270 | 54 | 5 | 0 | — |
| 5 | 54 | 0 | — | — | 54 |

![Hình 1: Thuật toán Euclid tìm ƯCLN(a, b)](/public/pi/tap3-so06/figures/fig-01-euclid.svg)

## 3. Liên phân số

Liên phân số hữu hạn là một biểu thức có dạng

$$a_0 + \cfrac{1}{a_1 + \cfrac{1}{a_2 + \cfrac{1}{\ddots + \cfrac{1}{a_n}}}}$$

trong đó $$a_0 \in \mathbb{Z}$$, $$a_1, \dots, a_n$$ là các số nguyên dương và $$a_n > 1$$. Liên phân số trên được ký hiệu là $$[a_0; a_1, a_2, \dots, a_n]$$, trong đó $$n$$ chính là độ dài của liên phân số.

Như ta đã biết, mọi số hữu tỉ đều có thể được viết dưới dạng $$\frac{a}{b}$$, trong đó $$a \in \mathbb{Z}$$ là số nguyên còn $$b \in \mathbb{N} \setminus \{0\}$$ là số nguyên dương. Một phân số có thể chuyển thành liên phân số theo phương pháp lặp đi lặp lại hai bước (1) và (2) sau đây: (1) tách ra phần nguyên, (2) nghịch đảo phần phân số. Ví dụ phân số $$\frac{1517}{1073}$$ có thể chuyển thành liên phân số như sau:

$$\frac{1517}{1073} = 1 + \frac{444}{1073} = 1 + \cfrac{1}{\cfrac{1073}{444}} = 1 + \cfrac{1}{2 + \cfrac{185}{444}} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{74}{185}}} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2 + \cfrac{1}{2}}}}.$$

Như vậy, ta đã chuyển phân số $$\frac{1517}{1073}$$ thành liên phân số $$[1; 2, 2, 2, 2]$$.

Bạn đọc tinh ý có thể thấy nhiều điểm tương tự giữa phương pháp tìm liên phân số và thuật toán Euclid. Thực vậy nếu ta áp dụng thuật toán Euclid cho hai số $$1517$$ và $$1073$$ thì quá trình tính toán sẽ như sau:

| STT | $$a$$ | $$b$$ | $$\lfloor a/b \rfloor$$ | $$r = a \bmod b$$ | $$d$$ |
|---|---|---|---|---|---|
| 1 | 1517 | 1073 | 1 | 444 | — |
| 2 | 1073 | 444 | 2 | 185 | — |
| 3 | 444 | 185 | 2 | 74 | — |
| 4 | 185 | 74 | 2 | 37 | — |
| 5 | 74 | 37 | 2 | 0 | — |
| 6 | 37 | 0 | — | — | 37 |

Dễ dàng nhận ra sự trùng hợp giữa liên phân số $$[1; 2, 2, 2, 2]$$ và cột $$\lfloor a/b \rfloor$$ của thuật toán Euclid. Như vậy nếu áp dụng thuật toán Euclid cho $$a$$ và $$b$$, nhưng trong mỗi bước ta viết ra giá trị của $$\lfloor a/b \rfloor$$ thì ta sẽ được khai triển của phân số $$\frac{a}{b}$$ thành dạng liên phân số. Thuật toán trên được mô tả ở Hình 2 (trái).

![Hình 2: Thuật toán Euclid tìm liên phân số cho phân số a/b và số thực x](/public/pi/tap3-so06/figures/fig-01-continued-fraction.svg)

Dựa vào thuật toán đó, ta có thể chứng minh định lý sau:

**Định lý 1.** *Mọi số hữu tỉ đều có thể khai triển dưới dạng một liên phân số hữu hạn $$[a_0; a_1, \dots, a_n]$$, ở đây $$a_0$$ là phần nguyên của số hữu tỉ đã cho. Liên phân số của các số vô tỉ đều vô hạn.*

Liên phân số đã được các nhà toán học như Rafael Bombelli (1572), Pietro Cataldi (1613), Daniel Schwenter (1625), Wallis (1695) hoặc nhà thiên văn học Christiaan Huygens (1698) biết đến từ thế kỷ XVI và XVII. Tuy nhiên phải đến thế kỷ XVIII, nhà toán học Leonhard Euler (1707–1783) mới bắt đầu nghiên cứu một cách hệ thống liên phân số. Euler không chỉ đưa ra thuật toán mà còn tìm ra rất nhiều liên phân số.

Thực ra thuật toán của Euler là trường hợp tổng quát của thuật toán chuyển số hữu tỉ thành liên phân số. Nó có thể áp dụng cho một số thực $$x$$ bất kỳ (xem Hình 2 (phải)). Áp dụng thuật toán này cho $$x = \sqrt{2}$$, ta sẽ có:

$$\sqrt{2} = 1 + \sqrt{2} - 1 = 1 + \frac{1}{\sqrt{2} + 1} = 1 + \cfrac{1}{2 + \sqrt{2} - 1} = 1 + \cfrac{1}{2 + \cfrac{1}{2 + \sqrt{2} - 1}} = \dots$$

Như vậy, số $$\sqrt{2}$$ có thể biểu diễn dưới dạng liên phân số vô hạn tuần hoàn $$\sqrt{2} = [1; 2, 2, 2, \dots] = [1; \overline{2}]$$.

Euler đã phát hiện ra rằng nếu một số có thể biểu diễn dưới dạng liên phân số vô hạn tuần hoàn (từ một vị trí nào đó) thì số đó phải có dạng $$a + b\sqrt{c}$$, $$a, b, c \in \mathbb{Q}$$ (hay còn gọi là số đại số bậc hai). Ví dụ tỉ lệ vàng $$\frac{\sqrt{5}-1}{2}$$ có thể biểu diễn ở dạng liên phân số gồm toàn số $$1$$ (xem bài tập 2).

Hoặc nếu $$x = [2; 2, 2, 2, \dots] = [\overline{2}]$$, thì ta có $$x = 2 + \frac{1}{x}$$, từ đó suy ra $$x = 1 + \sqrt{2}$$. Nhưng phải 20 năm sau, định lý đảo mới được chứng minh bởi Lagrange (1768):

**Định lý 2.** *Mọi số đại số bậc 2 đều có thể khai triển thành liên phân số tuần hoàn (bắt đầu từ một vị trí nào đó).*

Chúng ta vừa nhận ra rằng khai triển liên phân số của các số hữu tỉ và cả các số vô tỉ trông có vẻ như tiện lợi hơn khai triển thập phân. Một câu hỏi có tính triết lý và lịch sử được đặt ra là: "Tại sao trong trường phổ thông, chúng ta sử dụng số thập phân nhưng lại không dùng liên phân số?". Câu trả lời có lẽ là do phép cộng và nhân các liên phân số không hề dễ dàng gì. Mà cũng có thể thiếu các phương pháp (thiếu các thuật toán hữu hiệu) là do các nhà toán học (tin học) chưa tìm kĩ. Ta chỉ có thể kết luận rằng hình ảnh của toán học ngày nay không phải là duy nhất, và nó hoàn toàn đã có thể chuyển sang hướng khác.

## 4. Phục hồi số hữu tỉ

### 4.1. Ví dụ minh họa

Chúng ta hãy quay lại bài toán ban đầu. Vị giáo sư có thể kiểm tra tất cả các phân số dạng $$\frac{\overline{abc}}{\overline{def}}$$ cho đến khi tìm được phân số có giá trị như yêu cầu. Tuy nhiên, phương pháp này không hiệu quả vì mất quá nhiều thời gian.

Trước hết, chúng ta có thể chú ý rằng nếu $$\frac{p}{q}$$ và $$\frac{r}{s}$$ là hai phân số có tử số và mẫu số đều là các số có ba chữ số và hai phân số đó giống nhau ít nhất là đến chữ số thứ sáu sau dấu phẩy thì $$\left\lvert \frac{p}{q} - \frac{r}{s} \right\rvert < 10^{-6}$$. Từ đó suy ra

$$\lvert ps - qr\rvert < qs \cdot 10^{-6} < 10^3 \cdot 10^3 \cdot 10^{-6} = 1.$$

Vì $$p, s, q, r$$ là các số nguyên nên $$ps - qr = 0$$. Điều này tương đương với $$\frac{p}{q} = \frac{r}{s}$$.

Phương pháp hiệu quả hơn chính là khai triển số $$x = 0{,}195323246$$ thành dạng liên phân số $$x = [a_0; a_1, a_2, \dots]$$. Nếu đặt $$x_n = [a_0; a_1, \dots, a_n]$$ là liên phân số dùng $$n$$ số hạng đầu tiên của liên phân số $$x = [a_0; a_1, a_2, \dots]$$, ta sẽ thấy $$x_n$$ là xấp xỉ của $$x$$, và $$n$$ càng lớn thì $$x_n$$ càng có giá trị gần $$x$$. Vì vậy, ta sẽ sử dụng thuật toán trên cho đến khi được một liên phân số gần giống với phân số cần tìm. Sử dụng thuật toán ở Hình 2 (phải), ta lần lượt có:

- $$a_0 = 0, \quad r = 0{,}195323246$$
- $$a_1 = 5, \quad r = 0{,}119718315$$
- $$a_2 = 8, \quad r = 0{,}352940538$$
- $$a_3 = 2, \quad r = 0{,}833338858$$
- $$a_4 = 1, \quad r = 0{,}199992062$$
- $$a_5 = 5, \quad r = 0{,}0001984506$$

Do phần dư $$r = 0{,}0001984506$$ khá nhỏ nên ta thử tính giá trị của liên phân số $$[0; 5, 8, 2, 1, 5]$$:

$$[0; 5, 8, 2, 1, 5] = \cfrac{1}{5 + \cfrac{1}{8 + \cfrac{1}{2 + \cfrac{1}{1 + \cfrac{1}{5}}}}} = \frac{142}{727}.$$

Kiểm tra lại, ta thấy rằng $$\frac{142}{727} = 0{,}195323246\dots$$ Vậy mã số vị giáo sư cần tìm là **142727**.

### 4.2. Trường hợp tổng quát

Để tổng quát hóa bài toán trên chúng ta xét vấn đề sau đây:

**Vấn đề phục hồi số hữu tỉ:** Cho hai số nguyên dương $$K, M$$, hãy tìm hai số nguyên dương $$r, v$$ sao cho:

$$0 < r, v < N \quad (N \text{ là số nguyên dương cho trước}) \tag{2}$$

$$\left\lvert \frac{r}{v} - \frac{K}{M} \right\rvert \le \frac{1}{M} \quad \text{(hai phân số } \frac{r}{v}, \frac{K}{M} \text{ gần bằng nhau).} \tag{3}$$

Paul Wang đã nghiên cứu vấn đề phục hồi số hữu tỉ trong trường hợp $$N = \sqrt{M/2}$$. Với lựa chọn này, ta có thể chứng minh rằng nếu tồn tại lời giải cho vấn đề phục hồi số hữu tỉ thì lời giải này là duy nhất. Thực vậy, giả sử tồn tại hai lời giải $$(u_1, v_1)$$ và $$(u_2, v_2)$$ thỏa mãn (2) và (3). Ta có:

$$\left\lvert \frac{u_1}{v_1} - \frac{u_2}{v_2} \right\rvert \le \left\lvert \frac{u_1}{v_1} - \frac{K}{M} \right\rvert + \left\lvert \frac{u_2}{v_2} - \frac{K}{M} \right\rvert < \frac{2}{M},$$

suy ra

$$\lvert u_1 v_2 - u_2 v_1\rvert < \frac{2 v_1 v_2}{M} < \frac{2 N^2}{M}.$$

Trong trường hợp $$N = \sqrt{M/2}$$, ta có $$\lvert u_1 v_2 - u_2 v_1\rvert < 1$$ và vì $$\lvert u_1 v_2 - u_2 v_1\rvert$$ là số nguyên, từ đó suy ra rằng $$u_1 v_2 - u_2 v_1 = 0$$, hay $$\frac{u_1}{v_1} = \frac{u_2}{v_2}$$. Hơn nữa, từ điều kiện (3) suy ra $$\lvert Mu - Kv\rvert < v < N$$ với $$r = Mu - Kv$$. Từ đó suy ra, nếu hai phân số $$\frac{u}{v}$$ và $$\frac{K}{M}$$ gần bằng nhau thì tồn tại một số nguyên $$r$$ sao cho $$\lvert r\rvert < N$$ và $$r \equiv Kv \pmod{M}$$. Lúc đó, $$K$$ được gọi là đồng dư với phân số $$r/v$$ modulo $$M$$ và được kí hiệu là $$K \equiv r/v \pmod{M}$$. Như vậy, vấn đề phục hồi số hữu tỉ có thể phát biểu một cách tương đương như sau:

**Vấn đề phục hồi số hữu tỉ (biến thể):** Cho trước hai số nguyên dương $$K, M$$, hãy tìm cặp số nguyên $$(r, v)$$ thỏa mãn hai điều kiện sau đây:

$$0 < \lvert r\rvert < \sqrt{M/2} \quad \text{và} \quad 0 < v < \sqrt{M/2}, \tag{4}$$

$$r \equiv Kv \pmod{M}. \tag{5}$$

Dễ thấy rằng nếu tồn tại cặp số $$(r, v)$$ thỏa mãn hai điều kiện (4) và (5) thì cặp số $$(u, v)$$, trong đó $$u = \frac{Kv - r}{M}$$, sẽ thỏa mãn hai điều kiện (2) và (3).

![Hình 3: Thuật toán phục hồi số hữu tỷ RATCONVERT](/public/pi/tap3-so06/figures/fig-01-ratconvert.svg)

P. Wang (1981) còn đã đề xuất một thuật toán giải quyết vấn đề phục hồi số hữu tỉ trong trường hợp lời giải tồn tại. Thuật toán này dựa vào ý tưởng của thuật toán Euclid và được mang tên **RATCONVERT** (xem Hình 3).

Bạn đọc nên lưu ý rằng trước khi đưa ra kết quả, thuật toán *RATCONVERT* có một vòng lặp phía dưới, bên trái của Hình 3. Thuật toán sẽ dừng nếu $$v_2 > \sqrt{M/2}$$ (không tồn tại lời giải) hoặc $$r_2 < \sqrt{M/2}$$. Sau khi có được cặp số $$(r, v)$$, chúng ta cần tính $$u = \frac{Kv - r}{M}$$ để được kết quả cuối cùng.

Bảng 1 minh họa thuật toán *RATCONVERT* qua ví dụ ở chương 1 với $$K = 195323246$$ và $$M = 1000000000$$. Chúng ta sẽ theo dõi giá trị của các biến $$q, r_1, r_2, v_1, v_2$$ trước mỗi lần khi thuật toán bước vào vòng lặp, tức là khi thuật toán chuẩn bị kiểm tra điều kiện $$r_2 > \sqrt{M/2}$$.

$$M = 1000000000, \quad K = 195323246, \quad \sqrt{M/2} \approx 22360{,}7.$$

| Lượt | 0 (Bắt đầu) | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| $$q$$ | — | 5 | 8 | 2 | 1 | 5 |
| $$r_1$$ | 1000000000 | 195323246 | 23383770 | 8253086 | 6877598 | 1375488 |
| $$r_2$$ | 195323246 | 23383770 | 8253086 | 6877598 | 1375488 | 148 |
| $$v_1$$ | 0 | 1 | -5 | 41 | -87 | 128 |
| $$v_2$$ | 1 | -5 | 41 | -87 | 128 | -727 |

Vì $$\lvert r_2\rvert = 148 < 22360{,}7$$ và $$\lvert v_2\rvert = 727 < 22360{,}7$$, thuật toán xuất $$(148, -727)$$ hay $$(-148, 727)$$ và dừng. Khi đó

$$u = \frac{195323246 \times 727 - (-148)}{1000000000} = 142,$$

ta thu được phân số $$\frac{142}{727}$$.

## Bài tập

1. Chứng minh rằng mọi số hữu tỉ đều có thể biểu diễn bằng đúng hai cách khác nhau dưới dạng liên phân số hữu hạn.
2. Chứng minh rằng $$[1; \overline{1}] = \frac{\sqrt{5}+1}{2}$$ (và $$[0; \overline{1}] = \frac{\sqrt{5}-1}{2}$$).
3. Với $$a$$ là số nguyên dương, hãy tìm khai triển liên phân số của số $$\sqrt{a^2 + 1}$$.
4. Hãy kiểm chứng rằng phương pháp phục hồi số hữu tỉ (cả hai phương pháp trình bày ở mục 4.1 và 4.2) vẫn hiệu quả khi ta chỉ dùng sáu chữ số sau dấu phẩy (tức là $$0{,}195323$$) nhưng nếu chỉ dùng năm chữ số ($$0{,}19532$$) thì sẽ không thể phục hồi được mã số ban đầu.
5. Áp dụng thuật toán phục hồi số hữu tỉ để tìm xấp xỉ hữu tỉ $$\frac{p}{q}$$ của $$\sqrt{2} \approx 1{,}414213562373$$ sao cho $$\left\lvert \frac{p}{q} - \sqrt{2} \right\rvert < 0{,}001$$.
6. Chứng minh rằng: $$\lvert [0; 2, 3, 4, \dots, 99] - [0; 2, 3, 4, \dots, 99, 100]\rvert < \frac{1}{99! \cdot 100!}$$.
7. Cho hai số $$a = [0; 2, 3, 4, \dots, 2019]$$ và $$b = [0; 1, 1, 3, 4, \dots, 2019]$$. Chứng minh rằng $$a + b = 1$$.

## Tài liệu

1. Leonhard Euler, *Introductio in analysin infinitorum*, 1748.
2. Paul S. Wang, *A p-adic algorithm for univariate partial fractions*, Proceedings of the fourth ACM symposium on Symbolic and algebraic computation, p. 212–217, August 05–07, 1981, Snowbird, Utah, United States.
3. Paul S. Wang, M. J. T. Guy, and J. H. Davenport. 1982. *P-adic reconstruction of rational numbers*, SIGSAM Bull. 16, 2 (May 1982), 2–3.
