---
layout: pi_article
issue_slug: "tap3-so02"
volume: 3
issue: 2
year: 2019
slug: "cung-tim-loi-giai-bai-p228"
section: "Giải toán cùng bạn"
title: "Cùng tìm lời giải bài P228"
author: "Trần Nam Dũng"
pages: "17-21"
lang: vi
permalink: /pi/tap3-so02/cung-tim-loi-giai-bai-p228/
---

Để bạn đọc tiện theo dõi, chúng tôi nhắc ở đây đề bài của bài P228 (đã được đăng tải trong mục "Thách thức kỳ này" của Chuyên mục "Thách thức toán học", *Tạp chí Pi* tập 2 số tháng 10.2018, trang 27).

**P228.** Cho số nguyên $$n > 1$$. Cho $$n$$ số nguyên dương đôi một khác nhau $$a_1, a_2, \dots, a_n$$ thỏa mãn điều kiện: mọi tổng có dạng

$$\sum_{i=1}^n \varepsilon_i a_i, \quad \text{trong đó } \varepsilon_i \in \{-1; 0; 1\},\ i = 1, 2, \dots, n,$$

đôi một khác nhau. Chứng minh rằng

$$\frac{1}{a_1} + \frac{1}{a_2} + \dots + \frac{1}{a_n} < \frac{3}{2}.$$

Như với mọi bài toán khác, *để giải được bài toán trên, người giải bài không có con đường nào khác, ngoài con đường "trước hết, cần tìm hiểu, phân tích các giả thiết của đề bài; rồi từ đó, xác định cách sử dụng có hiệu quả nhất (theo khả năng của mình) các thông tin thu được".*

Ở bài toán P228 nêu trên, giả thiết chỉ vỏn vẹn "$$a_1, a_2, \dots, a_n$$ là các số nguyên dương đôi một khác nhau, và các tổng $$\sum_{i=1}^n \varepsilon_i a_i$$, $$\varepsilon_i \in \{-1; 0; 1\}$$, cũng đôi một khác nhau". Vì thế, việc chúng ta cần làm, trước hết, là tìm cách khai thác đặc thù về dạng và tính đôi một khác nhau của các tổng vừa nêu.

Một cách tự nhiên, ta có nhận xét sau:

**Nhận xét 1:** Từ dạng của các tổng được xét, dễ dàng suy ra, $$k$$ số đôi một phân biệt tùy ý $$a_{i_1}, a_{i_2}, \dots, a_{i_k}$$ trong $$n$$ số đã cho, cũng thỏa mãn điều kiện mà $$n$$ số đó thỏa mãn; nghĩa là, ta cũng có *các tổng*

$$\sum_{j=1}^k \varepsilon_{i_j} a_{i_j}, \quad \text{trong đó } \varepsilon_{i_j} \in \{-1; 0; 1\},\ j = 1, 2, \dots, k,$$

*đôi một khác nhau.* (Bạn đọc hãy tự lý giải vì sao!)

Tiếp theo, ta thấy rằng, có tất cả $$3^n$$ tổng có dạng đã nêu trong đề bài (do $$\varepsilon_i \in \{-1; 0; 1\}$$ với mọi $$i = 1, 2, \dots, n$$), mỗi tổng là một số nguyên (do $$a_1, a_2, \dots, a_n$$ là các số nguyên), tổng lớn nhất là $$\sum_{i=1}^n a_i$$ (ứng với $$\varepsilon_i = 1$$, với mọi $$i = 1, 2, \dots, n$$), và tổng bé nhất là $$-\sum_{i=1}^n a_i$$ (ứng với $$\varepsilon_i = -1$$, với mọi $$i = 1, 2, \dots, n$$). Với những nhận xét đơn giản đó, xuất phát từ giả thiết các tổng đôi một khác nhau suy ra, khi xếp các tổng $$\sum_{i=1}^n \varepsilon_i a_i$$ theo thứ tự tăng dần, ta sẽ thu được một dãy tăng thực sự, gồm $$3^n$$ số nguyên, bắt đầu từ số $$-\sum_{i=1}^n a_i$$ và kết thúc bởi số $$\sum_{i=1}^n a_i$$. Vì thế, ta có:

$$\sum_{i=1}^n a_i - \left(-\sum_{i=1}^n a_i\right) \ge 3^n - 1;$$

và do đó

$$\sum_{i=1}^n a_i \ge \frac{3^n - 1}{2}.$$

Từ đây, theo Nhận xét 1 trên đây, ta sẽ có tổng của $$k$$ số bất kỳ ($$1 \le k \le n$$) trong $$n$$ số đã cho luôn lớn hơn hoặc bằng $$\frac{3^k - 1}{2}$$. Nói riêng, chúng ta có:

**Nhận xét 2:** Nếu giả sử $$a_1 < a_2 < \dots < a_n$$ thì

$$\sum_{i=1}^k a_i \ge \frac{3^k - 1}{2},$$

với mọi $$k = 1, 2, \dots, n$$.

Theo đánh giá chủ quan của chúng tôi, khó có thể tìm được thêm những thông tin "có ích và lý thú" từ giả thiết của bài đã ra (còn bạn?). Vì thế, chúng ta dừng việc tìm hiểu, phân tích giả thiết của bài toán ở đây, và chuyển sang bước tiếp theo cần làm để giải được bài toán: Tìm cách sử dụng có hiệu quả nhất các thông tin đã thu được.

Vì thông tin thu được (xem Nhận xét 2) đề cập đánh giá cho các tổng riêng của các số hạng thuộc dãy số $$a_1, a_2, \dots, a_n$$ nên một trong những điều ta có thể nghĩ đến, khi tìm tòi cách sử dụng thông tin đó, là công thức tổng Abel (hay còn được gọi là "biến đổi Abel"). Công thức đó được phát biểu như sau:

**Công thức tổng Abel.** Cho hai dãy số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$, $$n \ge 1$$. Với mỗi $$k = 1, 2, \dots, n$$, đặt

$$A_k = a_1 + \dots + a_k.$$

Khi đó, ta có:

$$\sum_{k=1}^n a_k b_k = \sum_{k=1}^{n-1} A_k \cdot (b_k - b_{k+1}) + A_n \cdot b_n = A_1 \cdot b_1 + \sum_{k=2}^n (A_k - A_{k-1}) \cdot b_k.$$

(Bạn đọc hãy tự chứng minh công thức trên. Yêu cầu chứng minh công thức tổng Abel là một câu hỏi trong Đề thi dành cho học sinh THPT của Olympic Toán học sinh viên và học sinh năm 2018 — xem *Tạp chí Pi* tập 2, số tháng 7.2018, trang 33.)

Kết quả nêu trên thường được sử dụng khi ta cần tính hay đánh giá tổng

$$a_1 b_1 + a_2 b_2 + \dots + a_n b_n,$$

dựa trên thông tin về các tổng riêng $$A_1, A_2, \dots, A_n$$.

Trước khi bàn thảo việc sử dụng công thức tổng Abel để giải bài P228, chúng tôi muốn bạn đọc tìm hiểu lời giải của hai bài toán dưới đây, để có khái niệm cần thiết về các ứng dụng của kết quả đó.

**Bài toán 1.** Cho số nguyên dương $$n$$. Cho $$2n$$ số thực $$a_1, a_2, \dots, a_n$$ và $$b_1, b_2, \dots, b_n$$ thỏa mãn:

$$1 \ge b_1 \ge b_2 \ge \dots \ge b_n \ge 0.$$

Chứng minh rằng tồn tại số nguyên dương $$k \le n$$ sao cho

$$\lvert a_1 b_1 + a_2 b_2 + \dots + a_n b_n \rvert \le \lvert a_1 + a_2 + \dots + a_k \rvert.$$

- *Phân tích.* Ta thấy, vế trái của bất đẳng thức cần chứng minh không phụ thuộc vào $$k$$, còn vế phải của bất đẳng thức đó phụ thuộc vào $$k$$. Do đó, về thực chất, yêu cầu chứng minh của đề bài tương đương với yêu cầu chứng minh bất đẳng thức sau:

$$\lvert a_1 b_1 + a_2 b_2 + \dots + a_n b_n \rvert \le A,$$

với $$A$$ là số lớn nhất trong các số $$\lvert a_1 \rvert, \lvert a_1 + a_2 \rvert, \dots, \lvert a_1 + \dots + a_n \rvert$$ (hay còn có thể viết vắn tắt, bằng ký hiệu, như sau: $$A = \max_{1 \le k \le n} \lvert a_1 + \dots + a_k \rvert$$).

Từ đó, ta nghĩ đến việc sử dụng công thức tổng Abel, để tạo ra sự kết nối giữa tổng $$a_1 b_1 + a_2 b_2 + \dots + a_n b_n$$ và các tổng riêng $$a_1, a_1 + a_2, \dots, a_1 + \dots + a_n$$.

- *Lời giải.* Với mỗi $$k = 1, 2, \dots, n$$, đặt $$A_k = a_1 + \dots + a_k$$. Ký hiệu $$A = \max_{1 \le k \le n} \lvert a_1 + \dots + a_k \rvert$$. Theo công thức tổng Abel, ta có:

$$a_1 b_1 + a_2 b_2 + \dots + a_n b_n = A_1(b_1 - b_2) + A_2(b_2 - b_3) + \dots + A_{n-1}(b_{n-1} - b_n) + A_n b_n.$$

Từ đó, áp dụng bất đẳng thức giá trị tuyệt đối, và lưu ý tới giả thiết $$1 \ge b_1 \ge b_2 \ge \dots \ge b_n \ge 0$$, ta được:

$$\begin{aligned}
\lvert a_1 b_1 + a_2 b_2 + \dots + a_n b_n \rvert &\le \lvert A_1 \rvert (b_1 - b_2) + \lvert A_2 \rvert (b_2 - b_3) + \dots + \lvert A_{n-1} \rvert (b_{n-1} - b_n) + \lvert A_n \rvert b_n \\
&\le A \cdot ((b_1 - b_2) + (b_2 - b_3) + \dots + (b_{n-1} - b_n) + b_n) = A \cdot b_1 \le A.
\end{aligned}$$

Bất đẳng thức vừa thu được, hiển nhiên, cho ta điều cần chứng minh theo yêu cầu của đề bài.

**Bài toán 2.** Cho số nguyên dương $$n$$. Cho $$n$$ số thực dương $$x_1, x_2, \dots, x_n$$ thỏa mãn điều kiện:

$$x_1 + \dots + x_k \ge \sqrt{k}, \quad \text{với mọi } k = 1, 2, \dots, n.$$

Chứng minh rằng

$$x_1^2 + x_2^2 + \dots + x_n^2 > \frac{1}{4}\left(1 + \frac{1}{2} + \dots + \frac{1}{n}\right).$$

- *Phân tích.* Để ý rằng $$x_1^2 + x_2^2 + \dots + x_n^2$$ chính là tổng có dạng $$a_1 b_1 + a_2 b_2 + \dots + a_n b_n$$ với $$a_i = b_i = x_i$$, $$i = 1, 2, \dots, n$$. Do đó, yêu cầu chứng minh đặt ra ở bài toán thuộc dạng yêu cầu chứng minh một đánh giá cho tổng $$a_1 b_1 + a_2 b_2 + \dots + a_n b_n$$ dựa trên thông tin về các tổng riêng $$A_k = a_1 + \dots + a_k = x_1 + \dots + x_k$$, $$k = 1, 2, \dots, n$$. Nhận xét trên gợi ý cho ta sử dụng công thức tổng Abel để biểu diễn tổng $$x_1^2 + x_2^2 + \dots + x_n^2$$ qua các tổng riêng $$A_k$$; từ đó, hy vọng có thể tìm ra cách sử dụng giả thiết để dẫn tới đánh giá đề bài yêu cầu.

Theo công thức tổng Abel, ta có:

$$x_1^2 + x_2^2 + \dots + x_n^2 = A_1(x_1 - x_2) + A_2(x_2 - x_3) + \dots + A_{n-1}(x_{n-1} - x_n) + A_n x_n.$$

Dễ thấy, từ đẳng thức trên, bằng cách sử dụng "thô" giả thiết $$A_k \ge \sqrt{k}$$, $$k = 1, 2, \dots, n$$, ta sẽ có

$$x_1^2 + x_2^2 + \dots + x_n^2 \ge \sqrt{1} \cdot (x_1 - x_2) + \sqrt{2} \cdot (x_2 - x_3) + \dots + \sqrt{n-1} \cdot (x_{n-1} - x_n) + \sqrt{n} \cdot x_n$$

*nếu như* ta có $$x_1 \ge x_2 \ge \dots \ge x_n$$. Tuy nhiên, điều "nếu như" này lại không có trong đề bài. Ta có thể "không mất tính tổng quát, giả sử có điều ấy" được chăng? Để trả lời câu hỏi này, chúng ta cần hiểu "không mất tính tổng quát" nghĩa là gì? Trong trường hợp này, "không mất tính tổng quát" có nghĩa là: ta có "đặt tên" cho $$n$$ số đã cho như thế nào đi chăng nữa (tức, có gọi số nào là $$x_1$$, số nào là $$x_2$$, ..., số nào là $$x_n$$ đi chăng nữa), cũng không ảnh hưởng gì tới giả thiết và kết luận của bài toán. Với việc hiểu như thế, chúng ta thấy ngay câu trả lời cho câu hỏi đặt ra ở trên là "không được", do giá trị của tổng $$A_k$$ phụ thuộc vào "tên gọi" của các số đã cho, và giả thiết $$A_k \ge \sqrt{k}$$ chỉ có đối với "tên gọi" ban đầu của các số ấy. Phải chăng, cần tìm cách khác để kết nối tổng $$x_1^2 + x_2^2 + \dots + x_n^2$$ với các tổng riêng $$A_k$$?

Theo chúng tôi, trước khi chuyển hướng, ta nên suy nghĩ đôi chút về cách vượt qua "chướng ngại vật" nói trên; bởi, đâu phải con đường nào cũng bằng phẳng. Như ta đã thấy, một trong những "cái gồ ghề" trên con đường ta muốn đi chính là sự phụ thuộc của tổng $$A_k$$ vào "tên gọi" của các số đã cho. Giá như ... giá như ... thay cho giả thiết $$A_k \ge \sqrt{k}$$ là giả thiết tổng của $$k$$ số lớn nhất trong $$n$$ số đã cho lớn hơn hoặc bằng $$\sqrt{k}$$ nhỉ? Vì khi đó, ta sẽ có quyền giả sử có cái "nếu như" ở trên. A ... a ..., "ơn Giời, cậu đây rồi"! Từ giả thiết của bài toán, đương nhiên ta có giả thiết mong muốn, vì hiển nhiên $$A_k$$ không thể vượt quá tổng của $$k$$ số lớn nhất trong $$n$$ số đã cho! Thế mà, nãy giờ ...

- *Lời giải.* Sắp xếp $$n$$ số dương đã cho theo thứ tự từ lớn đến bé (hay nói một cách khác, sắp xếp $$n$$ số dương đã cho thành một dãy không tăng), rồi lần lượt, từ trái qua phải, gọi các số đó là $$y_1, y_2, \dots, y_n$$; khi đó, ta có

$$y_1 \ge y_2 \ge \dots \ge y_n > 0, \quad (1)$$

và

$$y_1^2 + y_2^2 + \dots + y_n^2 = x_1^2 + x_2^2 + \dots + x_n^2. \quad (2)$$

(Nếu đã quen thuộc với khái niệm hoán vị, bạn có thể diễn đạt điều nêu trên theo một cách khác, như sau: Xét hoán vị $$y_1, y_2, \dots, y_n$$ của $$n$$ số dương đã cho thỏa mãn điều kiện (1). Khi đó, hiển nhiên ta có (2).)

Với mỗi $$k = 1, 2, \dots, n$$, đặt $$B_k = y_1 + \dots + y_k$$. Hiển nhiên, ta có $$B_k \ge x_1 + \dots + x_k$$ với mọi $$k = 1, 2, \dots, n$$. Do đó, từ giả thiết của bài toán, suy ra

$$B_k \ge \sqrt{k}, \quad \text{với mọi } k = 1, 2, \dots, n. \quad (3)$$

Từ (2) suy ra, bất đẳng thức của bài ra sẽ được chứng minh, nếu ta chứng minh được bất đẳng thức sau:

$$y_1^2 + y_2^2 + \dots + y_n^2 > \frac{1}{4}\left(1 + \frac{1}{2} + \dots + \frac{1}{n}\right). \quad (4)$$

Theo công thức tổng Abel, ta có:

$$y_1^2 + y_2^2 + \dots + y_n^2 = B_1(y_1 - y_2) + B_2(y_2 - y_3) + \dots + B_{n-1}(y_{n-1} - y_n) + B_n y_n.$$

Kết hợp với (1) và (3), ta được:

$$\begin{aligned}
y_1^2 + y_2^2 + \dots + y_n^2 &\ge \sqrt{1} \cdot (y_1 - y_2) + \sqrt{2} \cdot (y_2 - y_3) + \dots + \sqrt{n-1} \cdot (y_{n-1} - y_n) + \sqrt{n} \cdot y_n \\
&= 1 \cdot y_1 + (\sqrt{2} - 1) y_2 + \dots + (\sqrt{n} - \sqrt{n-1}) y_n \\
&= 1 \cdot B_1 + (\sqrt{2} - 1)(B_2 - B_1) + \dots + (\sqrt{n} - \sqrt{n-1})(B_n - B_{n-1}) \\
&= (1 - (\sqrt{2} - 1)) B_1 + ((\sqrt{2} - 1) - (\sqrt{3} - \sqrt{2})) B_2 + \dots \\
&\quad + ((\sqrt{n-1} - \sqrt{n-2}) - (\sqrt{n} - \sqrt{n-1})) B_{n-1} + (\sqrt{n} - \sqrt{n-1}) B_n.
\end{aligned}$$

Từ đó, do

$$(\sqrt{k} - \sqrt{k-1}) - (\sqrt{k+1} - \sqrt{k}) = \frac{1}{\sqrt{k} + \sqrt{k-1}} - \frac{1}{\sqrt{k+1} + \sqrt{k}} > 0,$$

với mọi $$k = 1, 2, \dots, n$$, nên ta có:

$$\begin{aligned}
y_1^2 + y_2^2 + \dots + y_n^2 &\ge (1 - (\sqrt{2} - 1)) \cdot 1 + ((\sqrt{2} - 1) - (\sqrt{3} - \sqrt{2})) \cdot \sqrt{2} + \dots \\
&\quad + ((\sqrt{n-1} - \sqrt{n-2}) - (\sqrt{n} - \sqrt{n-1})) \cdot \sqrt{n-1} + (\sqrt{n} - \sqrt{n-1}) \cdot \sqrt{n} \\
&= 1^2 + (\sqrt{2} - 1)^2 + \dots + (\sqrt{n} - \sqrt{n-1})^2. \quad (5)
\end{aligned}$$

Vì $$\sqrt{k} - \sqrt{k-1} = \frac{1}{\sqrt{k} + \sqrt{k-1}} > \frac{1}{2\sqrt{k}}$$ với mọi $$k = 1, 2, \dots, n$$, nên từ (5), ta được:

$$y_1^2 + y_2^2 + \dots + y_n^2 > \frac{1}{4}\left(1 + \frac{1}{2} + \dots + \frac{1}{n}\right).$$

Bất đẳng thức (4) được chứng minh, và do đó, bất đẳng thức của bài ra được chứng minh.

## Trở lại với bài P228

Như trên đã nêu, do không mất tính tổng quát, có thể giả sử

$$a_1 < a_2 < \dots < a_n, \quad (6)$$

nên xuất hiện ý tưởng giải bài đã ra bằng cách sử dụng công thức tổng Abel để tìm ra đánh giá cho tổng

$$S = \frac{1}{a_1} + \frac{1}{a_2} + \dots + \frac{1}{a_n},$$

dựa trên các đánh giá:

$$A_k = \sum_{i=1}^k a_i \ge \frac{3^k - 1}{2}, \quad \text{với mọi } k = 1, 2, \dots, n. \quad (7)$$

Rõ ràng, để thực hiện ý tưởng nêu trên, trước hết cần viết lại tổng $$S$$ dưới dạng:

$$S = a_1 \cdot \frac{1}{a_1^2} + a_2 \cdot \frac{1}{a_2^2} + \dots + a_n \cdot \frac{1}{a_n^2}.$$

Từ đó, theo công thức tổng Abel, ta sẽ có:

$$S = A_1 \cdot \left(\frac{1}{a_1^2} - \frac{1}{a_2^2}\right) + A_2 \cdot \left(\frac{1}{a_2^2} - \frac{1}{a_3^2}\right) + \dots + A_{n-1} \cdot \left(\frac{1}{a_{n-1}^2} - \frac{1}{a_n^2}\right) + A_n \cdot \frac{1}{a_n^2}.$$

Kết hợp với (6) và (7), ta được:

$$\begin{aligned}
S &\ge \left(\frac{1}{a_1^2} - \frac{1}{a_2^2}\right) \cdot \frac{3^1 - 1}{2} + \left(\frac{1}{a_2^2} - \frac{1}{a_3^2}\right) \cdot \frac{3^2 - 1}{2} + \dots + \left(\frac{1}{a_{n-1}^2} - \frac{1}{a_n^2}\right) \cdot \frac{3^{n-1} - 1}{2} + \frac{1}{a_n^2} \cdot \frac{3^n - 1}{2} \\
&= 1 \cdot \frac{1}{a_1^2} + 3 \cdot \frac{1}{a_2^2} + \dots + 3^{n-2} \cdot \frac{1}{a_{n-1}^2} + 3^{n-1} \cdot \frac{1}{a_n^2}. \quad (8)
\end{aligned}$$

Nhưng bất đẳng thức (8) thì có gì liên quan? Ta cần chứng minh $$S < \frac{3}{2}$$ cơ mà? Tình hình xem ra có vẻ không ổn rồi! Tuy nhiên, bình tĩnh suy ngẫm một chút thôi, bạn sẽ thấy có một con đường (khá quen thuộc với các fan của bất đẳng thức) có thể giúp ta thoát ra khỏi tình thế éo le này. Đó là, tìm một biểu thức $$X > 0$$ sao cho bằng cách nhân cả hai vế của (8) với $$X$$, ta sẽ có được một bất đẳng thức dạng

$$X \cdot S \ge Y \cdot S^m, \quad (9)$$

trong đó $$Y$$ là một biểu thức nhận giá trị dương, và $$m$$ là một số nguyên lớn hơn 1.

Với ý tưởng trên, quan sát biểu thức ở vế bên phải của (8), mà bạn không nghĩ tới việc chọn $$X$$ để có thể dùng bất đẳng thức Cauchy–Schwarz làm cầu nối, tạo ra bất đẳng thức dạng (9), mới là điều đáng bàn. Tóm lại là, ta sẽ làm như sau:

Từ (8), suy ra

$$\left(1 + \frac{1}{3} + \dots + \frac{1}{3^{n-2}} + \frac{1}{3^{n-1}}\right) \cdot S \ge \left(1 + \frac{1}{3} + \dots + \frac{1}{3^{n-2}} + \frac{1}{3^{n-1}}\right)\left(1 \cdot \frac{1}{a_1^2} + 3 \cdot \frac{1}{a_2^2} + \dots + 3^{n-2} \cdot \frac{1}{a_{n-1}^2} + 3^{n-1} \cdot \frac{1}{a_n^2}\right) \ge S^2.$$

Do đó, ta có:

$$S \le 1 + \frac{1}{3} + \dots + \frac{1}{3^{n-2}} + \frac{1}{3^{n-1}} = \frac{3^n - 1}{2 \cdot 3^{n-1}} < \frac{3}{2}.$$

Như thế, chúng ta đã cùng tìm ra lời giải cho bài P228. Bạn hãy trình bày lại lời giải ấy.

Xem kỹ lại lời giải của bài toán 2 và của bài P228, ta thấy có thể khái quát bước lập luận chính trong hai lời giải ấy thành mệnh đề tổng quát sau:

**Mệnh đề.** Cho hai dãy số thực $$(a_1, a_2, \dots, a_n)$$ và $$(b_1, b_2, \dots, b_n)$$ ($$n \ge 1$$) thỏa mãn các điều kiện sau:
i) $$a_1 \ge a_2 \ge \dots \ge a_n \ge 0$$;
ii) $$b_1 + \dots + b_k \ge f(k)$$ với mọi $$k = 1, 2, \dots, n$$, trong đó $$f(k)$$ là một biểu thức cho trước nào đó của $$k$$.

Khi đó, ta có bất đẳng thức:

$$a_1 b_1 + a_2 b_2 + \dots + a_n b_n \ge a_1 \cdot f(1) + a_2 \cdot (f(2) - f(1)) + \dots + a_n \cdot (f(n) - f(n - 1)).$$

Công thức tổng Abel, cùng với mệnh đề trên, là một công cụ hiệu quả để đánh giá các tổng có dạng $$a_1 b_1 + a_2 b_2 + \dots + a_n b_n$$ khi biết thông tin về các tổng riêng.

Để tìm hiểu thêm về cách áp dụng công thức tổng Abel, bạn đọc hãy tự giải một số bài toán sau:

**Bài tập 1 (Bất đẳng thức Abel).** Cho hai dãy số thực $$(a_1, a_2, \dots, a_n)$$ và $$(b_1, b_2, \dots, b_n)$$. Với mỗi $$k = 1, 2, \dots, n$$, đặt $$B_k = b_1 + \dots + b_k$$. Ký hiệu $$m = \min_{1 \le k \le n} B_k$$ và $$M = \max_{1 \le k \le n} B_k$$. Chứng minh rằng, nếu

$$a_1 \ge a_2 \ge \dots \ge a_n \ge 0$$

thì

$$a_1 \cdot m \le \sum_{k=1}^n a_k b_k \le a_1 \cdot M.$$

**Bài tập 2.** Cho các số thực $$x, y, z$$ thỏa mãn đồng thời các điều kiện sau:
i) $$0 < x < y \le z \le 1$$;
ii) $$3x + 2y + z \le 4$$.

Tìm giá trị lớn nhất của biểu thức: $$P = 3x^2 + 2y^2 + z^2$$.

**Bài tập 3 (Bất đẳng thức Karamata).** Cho $$x = (x_1, x_2, \dots, x_n)$$ và $$y = (y_1, y_2, \dots, y_n)$$ là hai dãy số thực không tăng. Ta nói, dãy $$x$$ *trội hơn* dãy $$y$$, và ký hiệu $$x \succ y$$, nếu có đồng thời các điều kiện sau:

$$\begin{aligned}
x_1 &\ge y_1 \\
x_1 + x_2 &\ge y_1 + y_2 \\
&\dots \\
x_1 + x_2 + \dots + x_{n-1} &\ge y_1 + y_2 + \dots + y_{n-1} \\
x_1 + x_2 + \dots + x_{n-1} + x_n &= y_1 + y_2 + \dots + y_{n-1} + y_n.
\end{aligned}$$

Giả sử $$f$$ là một hàm số xác định trên khoảng $$I \subset \mathbb{R}$$, nhận giá trị trong $$\mathbb{R}$$, và lồi trên khoảng $$I$$; $$a = (a_1, a_2, \dots, a_n)$$ và $$b = (b_1, b_2, \dots, b_n)$$ là hai dãy số thực không tăng, mà dãy $$a$$ trội hơn dãy $$b$$. Khi đó, ta có:

$$f(a_1) + f(a_2) + \dots + f(a_n) \ge f(b_1) + f(b_2) + \dots + f(b_n).$$
