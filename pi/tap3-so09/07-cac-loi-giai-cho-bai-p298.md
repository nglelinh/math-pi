---
layout: pi_article
issue_slug: "tap3-so09"
volume: 3
issue: 9
year: 2019
slug: "cac-loi-giai-cho-bai-p298"
section: "Học cùng Pi"
title: "Các lời giải cho bài P298"
author: "Trần Nam Dũng"
pages: "41–42"
lang: vi
permalink: /pi/tap3-so09/cac-loi-giai-cho-bai-p298/
---

*Trần Nam Dũng*

**Bài P298.** Với các bộ các số nguyên dương $$x = (x_1, x_2, \dots, x_n)$$, $$y = (y_1, y_2, \dots, y_n)$$ ta đặt

$$(x, y) = \sum_{\substack{1 \le i \le n \\ 1 \le j \le n}} \min(x_i, y_j).$$

Chứng minh rằng với hai bộ $$x, y$$ bất kỳ ta có bất đẳng thức

$$(x, y)^2 \le (x, x) \cdot (y, y). \qquad (1)$$

### Giải

**Cách 1.** Do tính đối xứng của bất đẳng thức, ta có thể giả sử $$x_1 \le x_2 \le \dots \le x_n$$; $$y_1 \le y_2 \le \dots \le y_n$$. Không mất tính tổng quát, có thể giả sử $$x_n \le y_n$$. Ta nhận thấy rằng, nếu ta thay tất cả các $$y_i$$ với $$y_i \ge x_n$$ bởi $$x_n$$ thì vế trái không đổi còn vế phải sẽ không tăng. Như vậy nếu ở bộ số mới bất đẳng thức đúng thì ở bộ số ban đầu bất đẳng thức cũng đúng. Ta sẽ chứng minh bất đẳng thức đúng trong trường hợp $$x_n = y_n$$. Giả sử trong các $$x_i$$ có $$a$$ số bằng với $$x_n$$ và trong các $$y_i$$, có $$b$$ số bằng với $$y_n$$. Ta gọi các số này là các số lớn nhất của các bộ $$x, y$$. Ta giảm các số lớn nhất này, mỗi số xuống 1 đơn vị để được bộ số mới $$(x', y')$$. Vì các $$\min(x_i, x_j)$$, $$\min(y_i, y_j)$$, $$\min(x_i, y_j)$$ chỉ thay đổi nếu các cặp số trong đó đều là những số bị giảm nói trên, nên ta có

$$(x', x') = (x, x) - a^2, \quad (y', y') = (y, y) - b^2, \quad (x', y') = (x, y) - ab.$$

Ta chứng minh rằng nếu bất đẳng thức đề bài đúng cho các bộ $$x', y'$$ thì nó cũng sẽ đúng cho các bộ $$x, y$$.

Thật vậy, giả sử ta có $$(x', y')^2 \le (x', x') \cdot (y', y')$$ thì áp dụng các đẳng thức ở trên và bất đẳng thức CBS ta có

$$\begin{aligned}
(x, x) \cdot (y, y) &= \bigl((x', x') + a^2\bigr)\bigl((y', y') + b^2\bigr) \\
&\ge \left(\sqrt{(x', x')(y', y')} + ab\right)^2 \\
&\ge \bigl((x', y') + ab\bigr)^2 = (x, y)^2.
\end{aligned}$$

Lại tiếp tục quá trình biến đổi trên cho bộ $$(x', y')$$, tức là giảm các số lớn nhất của các bộ $$x', y'$$ xuống 1 đơn vị, ta được bộ $$(x'', y'')$$ với tính chất: nếu bất đẳng thức (1) đúng với bộ $$x'', y''$$ thì nó cũng đúng với bộ $$x', y'$$. Cứ tiếp tục như vậy, ta đi đến bộ số $$x^f, y^f$$ gồm $$2n$$ số bằng nhau (và bằng $$\min(x_1, y_1)$$). Do bất đẳng thức (1) hiển nhiên đúng với các bộ $$x^f, y^f$$ gồm $$2n$$ số bằng nhau nên theo lập luận ở trên, nó cũng đúng với bộ $$(x, y)$$ ban đầu. Và ta có điều phải chứng minh.

Lời giải trên đây được đưa ra bởi một thành viên đội tuyển dự IMO 2019 của Việt Nam. Ta gọi phương pháp được trình bày ở trên là phương pháp các phép biến đổi nhỏ, một phương pháp thường được sử dụng trong các bài toán cực trị rời rạc. Lời giải trên được đưa ra sau khi những cố gắng chứng minh bằng quy nạp cổ điển không thành công. Chẳng hạn nếu $$x' = (x_2, \dots, x_n)$$, $$y' = (y_2, \dots, y_n)$$ thì ta có

$$(x, x) = (2n - 1)x_1 + (x', x'), \quad (y, y) = (2n - 1)y_1 + (y', y'),$$

và

$$(x, y) = (x', y') + \sum_{j=1}^n \min(x_1, y_j) + \sum_{i=1}^n \min(x_i, y_1).$$

Nhưng những hệ thức này không giúp chúng ta thực hiện được bước quy nạp.

Cách giải trên đây, mặt khác gợi ý cho chúng ta một cách tiếp cận quy nạp khác, không phải là quy nạp theo số biến số (tức là theo $$n$$), mà quy nạp theo "biên độ" của hai dãy $$x, y$$, tức là theo $$d = \max\{x_n, y_n\} - \min\{x_1, y_1\}$$. Rõ ràng với $$d = 0$$ thì bất đẳng thức (1) đúng và tiếp theo ta dùng lý luận ở trên để đưa trường hợp hai dãy có biên độ $$d$$ về hai dãy có biên độ $$d - 1$$.

Chúng ta cũng có thể dùng nguyên lý cực hạn và phương pháp phản ví dụ nhỏ nhất để chứng minh bài toán. Cụ thể là giả sử bất đẳng thức (1) không đúng, khi đó ta sẽ tìm được các phản ví dụ cho nó. Xét phản ví dụ có tổng $$x_1 + \dots + x_n + y_1 + \dots + y_n$$ nhỏ nhất thì theo lập luận ở trên, khi biến đổi từ các bộ $$x, y$$ về các bộ $$x', y'$$ với tổng như trên nhỏ hơn, bất đẳng thức (1) phải đúng với các bộ $$x', y'$$, và do đó đúng với các bộ $$x, y$$, mâu thuẫn.

Tuy nhiên các lời giải trên chỉ khác nhau về hình thức, điểm mấu chốt trong cả ba lời giải này là bước biến đổi giảm các số lớn nhất của cả hai dãy (sau khi đã cho hai giá trị lớn nhất bằng nhau) xuống một đơn vị. Ở đây, ta đã không xét các thay đổi khi thêm vào một cặp số mới (tức là từ $$n - 1$$ lên $$n$$) như thông thường, mà xét sự thay đổi của cả bộ số với chủ đích làm giảm biên độ $$d$$. Thành công của chúng ta là đã chọn đúng một tham số để tiến hành bước quy nạp.

Nếu cách giải 1 rất thú vị và bổ ích về mặt phương pháp, thì cách giải 2 dưới đây lại cho chúng ta thấy sức mạnh của một khái niệm tốt, cụ thể ở đây là khái niệm hàm đặc trưng của một đoạn.

**Cách 2.** Gọi $$N$$ là số lớn nhất trong các số $$x_1, \dots, x_n, y_1, \dots, y_n$$. Ta ký hiệu dãy số $$I_i(t)$$ là dãy số bằng $$1$$ khi $$i \le t$$ và bằng $$0$$ khi $$i > t$$. Khi đó

$$\min(x_i, y_j) = \sum_{k=1}^N I_k(x_i) I_k(y_j).$$

Vì thế

$$\begin{aligned}
(x, y) &= \sum_{\substack{1 \le i \le n \\ 1 \le j \le n}} \sum_{k=1}^N I_k(x_i) I_k(y_j) = \sum_{k=1}^N \sum_{\substack{1 \le i \le n \\ 1 \le j \le n}} I_k(x_i) I_k(y_j) \\
&= \sum_{k=1}^N \left(\sum_{1 \le i \le n} I_k(x_i)\right) \left(\sum_{1 \le j \le n} I_k(y_j)\right).
\end{aligned}$$

Áp dụng bất đẳng thức Cauchy–Schwarz, ta có

$$\begin{aligned}
(x, y)^2 &= \left(\sum_{k=1}^N \left(\sum_{1 \le i \le n} I_k(x_i)\right) \left(\sum_{1 \le j \le n} I_k(y_j)\right)\right)^2 \\
&\le \sum_{k=1}^N \left(\sum_{1 \le i \le n} I_k(x_i)\right)^2 \sum_{k=1}^N \left(\sum_{1 \le j \le n} I_k(y_j)\right)^2 \\
&= (x, x) \cdot (y, y).
\end{aligned}$$

Một chứng minh rất hiệu quả, ngắn gọn, chặt chẽ và đẹp đẽ. Và điểm mấu chốt ở đây chính là dãy số $$I_i(t)$$ và các công thức

$$x = \sum_{k=1}^N I_k(x), \qquad \min(x, y) = \sum_{k=1}^N I_k(x) I_k(y),$$

các công thức gợi cho chúng ta đến các công thức liên quan đến hàm đặc trưng của hàm số. Cách tiếp cận hiện đại này giúp chúng ta dễ dàng mở rộng bất đẳng thức (1) cho các số thực dương. Thật vậy, ta chỉ cần ký hiệu $$I_x(t)$$ là hàm số xác định trên $$[0, \infty)$$, bằng $$1$$ trên $$[0, t]$$ và bằng $$0$$ trên $$(x, \infty)$$ thì sẽ có ngay công thức

$$\min(x, y) = \int_0^\infty I_x(t) I_y(t)\, dt.$$

Và tiếp theo thì lập luận tương tự, với bất đẳng thức Cauchy–Schwarz thông thường được thay bằng bất đẳng thức tích phân. Hàm $$I_x(t)$$ chính là hàm đặc trưng của đoạn $$[0, x]$$ và dãy $$I_k(x)$$ ở trên là phiên bản rời rạc của hàm này. Cũng lưu ý rằng, từ lời giải của bài toán ban đầu, ta cũng có thể thu được kết quả mở rộng cho trường hợp các số thực dương mà không dùng bất đẳng thức tích phân như ở trên bằng chuỗi lập luận sau:

1) Bất đẳng thức (1) cũng đúng trong trường hợp $$x_i, y_i$$ là các số hữu tỷ dương. Ta chỉ cần nhân tất cả các số với cùng một số nguyên dương $$N$$ để biến chúng thành bộ số nguyên dương, áp dụng (1) rồi lại chia hai vế cho $$N$$ sẽ thu được bất đẳng thức (1) cho bộ số cũ.

2) Trường hợp $$x_i, y_i$$ là các số thực dương thì ta xấp xỉ chúng bằng các dãy số hữu tỷ, áp dụng (1) rồi chuyển qua giới hạn.

Để nắm vững hơn các ý tưởng và kỹ thuật sử dụng trong các lời giải trên, mời bạn đọc thử sức với bài toán sau:

> **Bài toán.** Cho $$x_1, x_2, \dots, x_n$$ là các số thực bất kỳ, $$t_1, t_2, \dots, t_n$$ là các số thực không âm. Chứng minh rằng ta có bất đẳng thức
>
> $$\sum_{i, j=1}^n x_i x_j \min(t_i, t_j) \ge 0.$$
