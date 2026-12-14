---
layout: pi_article
issue_slug: "tap5-so10"
volume: 5
issue: "10"
year: 2021
slug: "bat-dang-thuc-bernoulli"
section: "Học cùng Pi"
title: "Bất đẳng thức Bernoulli"
author: "Trần Nam Dũng"
pages: "38–43"
lang: vi
permalink: /pi/tap5-so10/bat-dang-thuc-bernoulli/
---

*(Tác giả: Trường Phổ thông Năng khiếu, Đại học Quốc gia Tp Hồ Chí Minh.)*

## 1. Bất đẳng thức Bernoulli cổ điển

Bất đẳng thức Bernoulli được gọi theo tên nhà toán học Jacob Bernoulli, người đã phát biểu và sử dụng nó nhiều lần trong tác phẩm *“Positiones Arithmeticae de Seriebus Infinitis”* (Basel, 1689). Theo Joseph E. Hofmann, *Über die Exercitatio Geometrica de M. A. Ricci* (1963), trang 177, bất đẳng thức này thực ra thuộc về Sluse trong tác phẩm *Mesolabum* (xuất bản năm 1668), chương IV “De maximis & minimis”.

*(Jacob Bernoulli (1655 – 1705), nhà toán học người Thụy Sỹ.)*

Bất đẳng thức này được phát biểu khá đơn giản như sau.

**Định lý 1 (Bất đẳng thức Bernoulli).** *Nếu $$x \ge -1$$ và $$n$$ là số nguyên dương thì*

$$(1 + x)^n \ge 1 + nx.$$

*Dấu “$$=$$” xảy ra khi và chỉ khi $$x = 0$$ hoặc $$n = 1$$.*

Về mặt hình học, bất đẳng thức này nói rằng trên miền $$[-1, +\infty)$$ thì đồ thị của hàm số $$(1 + x)^n$$ luôn nằm bên trên đường thẳng $$1 + nx$$, ngoại trừ tại điểm $$x = 0$$ hoặc khi $$n = 1$$. Hình vẽ sau đây minh họa trường hợp $$n = 3$$, trong đó đường cong màu xanh là đồ thị của hàm số $$(1 + x)^3$$ và đường thẳng màu đỏ là đồ thị của hàm số $$1 + 3x$$.

![Đồ thị hàm số (1+x)^3 và đường thẳng 1+3x](/public/pi/tap5-so10/figures/bernoulli-cubic-tangent.svg)

Chứng minh bất đẳng thức này rất đơn giản. Cách nhanh nhất và đẹp nhất là dùng quy nạp.

*Chứng minh.* Cố định một số thực $$x \ge -1$$. Với $$n = 1$$ thì bất đẳng thức trở thành đẳng thức. Giả sử bất đẳng thức đã đúng đến $$n = k$$, tức là

$$(1 + x)^k \ge 1 + kx.$$

Khi đó, do $$1 + x \ge 0$$ nên nhân hai vế bất đẳng thức trên với $$1 + x$$ thì

$$\begin{aligned}
(1 + x)^{k+1} &\ge (1 + x)(1 + kx) \\
&= 1 + (k + 1)x + kx^2 \\
&\ge 1 + (k + 1)x.
\end{aligned}$$

(Ở bất đẳng thức cuối dấu bằng chỉ xảy ra khi $$x = 0$$).

Chú ý rằng, trong trường hợp $$x \ge 0$$, ta có thể chứng minh bất đẳng thức Bernoulli bằng cách sử dụng nhị thức Newton:

$$(1 + x)^n = 1 + nx + \frac{n(n - 1)}{2}x^2 + \frac{n(n - 1)(n - 2)}{3!}x^3 + \dots$$

Do $$x \ge 0$$ nên tất cả các số hạng phía sau đều không âm và do đó ta có $$(1 + x)^n \ge 1 + nx$$.

Qua các cách chứng minh, chúng ta có thể thấy rằng bất đẳng thức Bernoulli rất đơn giản và có vẻ không được chặt cho lắm. Nó chỉ cho ước lượng tốt khi $$x$$ rất nhỏ (để phần đuôi mà ta bỏ đi là nhỏ). Tuy nhiên, như ta sẽ thấy ở dưới đây, tầm áp dụng của bất đẳng thức Bernoulli rất rộng và ta có thể chỉ ra rằng nó tương đương với một số bất đẳng thức mạnh.

## 2. Những áp dụng đầu tiên trong giải tích

Trong mục này, chúng ta sẽ trình bày một số áp dụng đầu tiên của bất đẳng thức Bernoulli thông qua một số bài toán.

**Bài toán 1.** Cho số thực $$q$$ sao cho $$\lvert q \rvert < 1$$. Chứng minh rằng $$\lim_{n \to \infty} q^n = 0$$.

*Giải.* Với $$q = 0$$ thì kết luận của bài toán là hiển nhiên. Giả sử $$q \neq 0$$. Đặt $$\frac{1}{\lvert q \rvert} = 1 + a$$ với $$a > 0$$. Khi đó $$\frac{1}{\lvert q \rvert^n} = (1 + a)^n > 1 + na$$. Do đó $$0 < \lvert q \rvert^n < \frac{1}{1 + na}$$. Do $$\lim_{n \to \infty} \frac{1}{1 + na} = 0$$ nên theo định lý kẹp ta suy ra điều phải chứng minh.

**Bài toán 2.** Xét các dãy số $$(x_n)$$ và $$(y_n)$$ xác định như sau: $$x_n = \left(1 + \frac{1}{n}\right)^n$$, $$y_n = \left(1 + \frac{1}{n}\right)^{n+1}$$ với mọi số nguyên dương $$n$$. Chứng minh $$(x_n)$$ là dãy số tăng và $$(y_n)$$ là dãy số giảm.

*Giải.* Với dãy số $$(x_n)$$, ta cần chứng minh bất đẳng thức $$\left(1 + \frac{1}{n}\right)^n < \left(1 + \frac{1}{n+1}\right)^{n+1}$$ đúng với mọi số nguyên dương $$n$$. Bằng cách quy đồng mẫu số, bất đẳng thức này có thể được viết lại thành:

$$\left(\frac{(n + 1)^2}{n(n + 2)}\right)^n < \frac{n + 2}{n + 1}.$$

Để sử dụng bất đẳng thức Bernoulli, ta đảo bất đẳng thức về dạng

$$\left(\frac{n(n + 2)}{(n + 1)^2}\right)^n > \frac{n + 1}{n + 2}.$$

Áp dụng bất đẳng thức Bernoulli, ta có

$$\begin{aligned}
\left(\frac{n(n + 2)}{(n + 1)^2}\right)^n &= \left(1 - \frac{1}{(n + 1)^2}\right)^n \\
&> 1 - \frac{n}{(n + 1)^2} \\
&> 1 - \frac{n}{n(n + 2)} = \frac{n + 1}{n + 2}.
\end{aligned}$$

Đây chính là điều cần chứng minh.

Kết luận về dãy $$(y_n)$$ được chứng minh một cách tương tự. Ta cần chứng minh $$\left(1 + \frac{1}{n}\right)^{n+1} > \left(1 + \frac{1}{n+1}\right)^{n+2}$$ đúng với mọi số nguyên dương $$n$$. Bằng cách quy đồng mẫu số, bất đẳng thức này tương đương với

$$\left(\frac{(n + 1)^2}{n(n + 2)}\right)^{n+1} > \frac{n + 2}{n + 1}.$$

Áp dụng bất đẳng thức Bernoulli ta có

$$\begin{aligned}
\left(\frac{(n + 1)^2}{n(n + 2)}\right)^{n+1} &= \left(1 + \frac{1}{n(n + 2)}\right)^{n+1} \\
&> 1 + \frac{n + 1}{n(n + 2)} \\
&> 1 + \frac{n + 1}{(n + 1)^2} = \frac{n + 2}{n + 1},
\end{aligned}$$

chính là điều cần chứng minh.

Chú ý rằng từ kết quả Bài toán trên ta suy ra $$(x_n)$$ là dãy số tăng và bị chặn trên và dãy số $$(y_n)$$ giảm và bị chặn dưới. Hơn nữa, $$y_n = x_n(1 + 1/n)$$ nên ta suy ra hai dãy số này đều có giới hạn hữu hạn và giới hạn của chúng bằng nhau. Ta gọi chung giới hạn này là $$e$$. Từ đây ta cũng có một bất đẳng thức quan trọng: với mọi số nguyên dương $$n$$,

$$\left(1 + \frac{1}{n}\right)^n < e < \left(1 + \frac{1}{n}\right)^{n+1}.$$

Cố định một số nguyên dương $$N$$. Cho $$n$$ chạy từ $$1$$ đến $$N$$ rồi nhân các bất đẳng thức trên lại với nhau, ta suy ra

$$\frac{(N + 1)^N}{N!} < e^N < \frac{(N + 1)^{N+1}}{N!}.$$

Hay

$$\left(\frac{N + 1}{e}\right)^N < N! < (N + 1)\left(\frac{N + 1}{e}\right)^N.$$

Đây là một ước lượng tốt cho $$N!$$.

Ngoài ra, lấy logarit hai vế của bất đẳng thức $$\left(1 + \frac{1}{n}\right)^n < e < \left(1 + \frac{1}{n}\right)^{n+1}$$ ta được một đánh giá quan trọng khác là

$$\frac{1}{n + 1} < \ln\left(1 + \frac{1}{n}\right) < \frac{1}{n}.$$

**Bài toán 3.** Chứng minh rằng $$\lim_{n \to \infty} \sqrt[n]{n} = 1$$.

*Giải.* Đặt $$\sqrt[n]{n} = 1 + a_n$$. Thế thì với $$n \ge 2$$, $$a_n > 0$$ và áp dụng công thức nhị thức Newton ta có

$$n = (1 + a_n)^n = 1 + na_n + \frac{n(n - 1)}{2}a_n^2 + \dots > \frac{n(n - 1)}{2}a_n^2.$$

Suy ra $$0 < a_n < \sqrt{\frac{2}{n - 1}}$$. Sử dụng định lý kẹp ta suy ra điều phải chứng minh.

## 3. Mở rộng của bất đẳng thức Bernoulli cho số mũ thực

Ý nghĩa của bất đẳng thức Bernoulli là tính xấp xỉ lũy thừa của $$(1 + x)^n$$ với $$x$$ nhỏ. Với $$n$$ nguyên dương thì xấp xỉ này là khá hiển nhiên. Thế nhưng bất đẳng thức Bernoulli còn đúng trong cả trường hợp $$n$$ được thay bằng số hữu tỷ và hơn nữa là số thực. Và ở dưới dạng tổng quát này, bất đẳng thức Bernoulli trở nên mạnh và vô cùng lợi hại trong việc đánh giá các biểu thức liên quan đến lũy thừa.

**Định lý 2 (Dạng tổng quát của bất đẳng thức Bernoulli).** *Cho số thực $$x > -1$$ và số thực $$\alpha$$. Khi đó,*

*(1) Với $$0 < \alpha < 1$$, ta có $$(1 + x)^\alpha \le 1 + \alpha x$$.*

*(2) Với $$\alpha > 1$$ hoặc $$\alpha < 0$$, ta có $$(1 + x)^\alpha \ge 1 + \alpha x$$.*

*Dấu “$$=$$” xảy ra khi và chỉ khi $$x = 0$$.*

Có thể chứng minh bất đẳng thức Bernoulli dạng tổng quát bằng nhiều cách.

*Cách 1.* Trước hết, xét trường hợp $$\alpha = r$$ là một số hữu tỷ. Đặt $$r = m/n$$ với $$m < n$$ là các số nguyên dương. Áp dụng bất đẳng thức Cauchy cho $$m$$ số $$1 + x$$ và $$n - m$$ số $$1$$ ta có

$$\frac{m(1 + x) + n - m}{n} \ge \sqrt[n]{(1 + x)^m \cdot 1^{n-m}},$$

hay

$$(1 + x)^{\frac{m}{n}} \le 1 + \frac{m}{n}x.$$

Tức là $$(1 + x)^r \le 1 + rx$$.

Bây giờ xét trường hợp tổng quát khi $$\alpha$$ là số thực bất kỳ sao cho $$0 < \alpha < 1$$. Xét một dãy các số hữu tỷ $$r_1, r_2, \dots, r_n, \dots$$, trong đó $$0 < r_n < 1$$ với mọi $$n$$, có giới hạn là $$\alpha$$. Từ bất đẳng thức

$$(1 + x)^{r_n} \le 1 + r_n x$$

nhận được ở trên đối với số hữu tỷ $$r_n$$, bằng cách chuyển qua giới hạn, ta nhận được $$(1 + x)^\alpha \le 1 + \alpha x$$. Vậy (1) được chứng minh.

Để chứng minh phần (2), ta để ý rằng nếu $$1 + \alpha x < 0$$ thì bất đẳng thức hiển nhiên đúng. Ta sẽ giả sử $$1 + \alpha x \ge 0$$. Xét từng trường hợp $$\alpha > 1$$ và $$\alpha < 0$$.

Nếu $$\alpha > 1$$ thì $$0 < 1/\alpha < 1$$ nên ta có thể áp dụng phần (1) để có $$(1 + \alpha x)^{\frac{1}{\alpha}} \le 1 + \frac{1}{\alpha}\alpha x = 1 + x$$. Nâng lũy thừa $$\alpha$$ cả hai vế ta được $$1 + \alpha x \le (1 + x)^\alpha$$.

Giả sử $$\alpha < 0$$. Chọn số nguyên dương $$n$$ đủ lớn sao cho $$0 < -\frac{\alpha}{n} < 1$$. Lại áp dụng phần (1), ta có

$$(1 + x)^{-\frac{\alpha}{n}} \le 1 - \frac{\alpha}{n}x.$$

Suy ra $$(1 + x)^{\frac{\alpha}{n}} \ge \frac{1}{1 - \frac{\alpha}{n}x} \ge \frac{1 - \left(\frac{\alpha}{n}x\right)^2}{1 - \frac{\alpha}{n}x} = 1 + \frac{\alpha}{n}x$$. Nâng lên lũy thừa $$n$$ cả hai vế ta được

$$(1 + x)^\alpha \ge \left(1 + \frac{\alpha}{n}x\right)^n \ge 1 + n\frac{\alpha}{n}x = 1 + \alpha x.$$

*Cách 2.* Ta sẽ khảo sát hàm số $$f(x) = (1 + x)^\alpha - 1 - \alpha x$$, với $$\alpha \neq 1$$, trên miền $$(-1, +\infty)$$. Ta có $$f'(x) = \alpha\left[(1 + x)^{\alpha - 1} - 1\right]$$. Rõ ràng $$f'(x) = 0$$ khi và chỉ khi $$x = 0$$. Tiếp theo, đạo hàm bậc $$2$$ của $$f$$ được cho bởi công thức $$f''(x) = \alpha(\alpha - 1)(1 + x)^{\alpha - 2}$$. Do đó $$f''(0) > 0$$ khi $$\alpha < 0$$ hoặc $$\alpha > 1$$. Vì thế, trong các trường hợp này, $$0$$ là điểm cực tiểu và ta có $$f(x) \ge f(0) = 0$$ với mọi $$x$$. Trong trường hợp $$0 < \alpha < 1$$ thì $$f''(0) < 0$$. Dẫn đến $$0$$ là điểm cực đại, chứng tỏ $$f(x) \le 0$$ với mọi $$x$$. Ta có điều phải chứng minh.

## 4. Các ứng dụng tiếp theo của bất đẳng thức Bernoulli

Trong mục này, ta sẽ trình bày một số ứng dụng khó hơn một chút của bất đẳng thức Bernoulli.

**Bài toán 4.** Cho số nguyên dương $$n$$. Chứng minh rằng nếu $$-1 < \alpha < 0$$ thì

$$\frac{(n + 1)^{\alpha + 1} - n^{\alpha + 1}}{\alpha + 1} < n^\alpha < \frac{n^{\alpha + 1} - (n - 1)^{\alpha + 1}}{\alpha + 1}.$$

*Giải.* Vì $$0 < \alpha + 1 < 1$$ nên theo bất đẳng thức Bernoulli ta có các bất đẳng thức:

$$\left(1 + \frac{1}{n}\right)^{\alpha + 1} < 1 + \frac{\alpha + 1}{n},$$

$$\left(1 - \frac{1}{n}\right)^{\alpha + 1} < 1 - \frac{\alpha + 1}{n}.$$

Nhân hai vế của các bất đẳng thức trên với $$n^{\alpha + 1}$$ ta được

$$(n + 1)^{\alpha + 1} < n^{\alpha + 1} + (\alpha + 1)n^\alpha,$$

$$(n - 1)^{\alpha + 1} < n^{\alpha + 1} - (\alpha + 1)n^\alpha.$$

Từ các bất đẳng thức này dễ dàng suy ra các bất đẳng thức cần chứng minh.

Bài toán 4 có ý nghĩa quan trọng trong việc đánh giá các tổng lũy thừa. Cụ thể, xét một số nguyên dương $$N$$. Bây giờ, cho $$n$$ chạy từ $$1$$ đến $$N$$, rồi cộng các bất đẳng thức nhận được tương ứng với $$n$$, vế theo vế, và chú ý sự rút gọn của các tổng ở vế đầu và vế cuối, ta sẽ được

$$\frac{(N + 1)^{\alpha + 1} - 1}{\alpha + 1} < 1^\alpha + 2^\alpha + \dots + N^\alpha < \frac{N^{\alpha + 1}}{\alpha + 1}.$$

Ví dụ, ta có thể áp dụng đánh giá này để tính phần nguyên của tổng sau:

$$S = \frac{1}{\sqrt[3]{4}} + \frac{1}{\sqrt[3]{5}} + \frac{1}{\sqrt[3]{6}} + \dots + \frac{1}{\sqrt[3]{1000000}}.$$

**Bài toán 5.** Cho $$x, y > 0$$. Chứng minh rằng ta có bất đẳng thức $$x^y + y^x > 1$$.

*Giải.* Nếu một trong hai số $$x, y \ge 1$$ thì bất đẳng thức cần chứng minh hiển nhiên đúng. Ta chỉ cần xét trường hợp $$0 < x, y < 1$$. Khi đó, áp dụng bất đẳng thức Bernoulli, ta có

$$\frac{1}{x^y} = \left(\frac{1}{x}\right)^y = \left(1 + \frac{1}{x} - 1\right)^y < 1 + \left(\frac{1}{x} - 1\right)y < 1 + \frac{y}{x} = \frac{x + y}{x}.$$

Suy ra $$x^y > \frac{x}{x + y}$$. Tương tự, $$y^x > \frac{y}{x + y}$$. Cộng hai bất đẳng thức lại ta được điều phải chứng minh.

**Bài toán 6.** Cho $$2014$$ số thực $$x_1, x_2, \dots, x_{2014}$$ thỏa mãn các điều kiện

*(i)* $$x_1 + x_2 + \dots + x_{2014} = 0$$,

*(ii)* $$x_1^2 + x_2^2 + \dots + x_{2014}^2 = 2014$$.

Tìm giá trị lớn nhất của biểu thức $$P = x_1 x_2 \dots x_{2014}$$.

*(Đề thi chọn đội tuyển trường Phổ thông Năng khiếu năm học 2013 – 2014)*

*Giải.* Rõ ràng có thể chọn giá trị các biến thích hợp để $$P > 0$$ nên để tìm giá trị lớn nhất của $$P$$ thì ta chỉ xét các số $$x_1, x_2, \dots, x_{2014}$$ đều khác $$0$$ và số các số âm trong chúng là chẵn. Không mất tính tổng quát, giả sử $$x_1 \ge x_2 \ge \dots \ge x_{2m} > 0 > x_{2m+1} \ge \dots \ge x_{2014}$$. Đặt $$y_{k-2m} = -x_k > 0$$ với $$2m + 1 \le k \le 2014$$. Khi đó ta có thể viết lại

$$\begin{cases}
x_1 + x_2 + \dots + x_{2m} = y_1 + y_2 + \dots + y_{2n} = A \\
x_1^2 + x_2^2 + \dots + x_{2m}^2 + y_1^2 + y_2^2 + \dots + y_{2n}^2 = 2014
\end{cases}$$

trong đó $$m + n = 1007$$ (ngoài ra $$m, n > 0$$ vì các số đã cho không thể toàn bộ cùng dương, hoặc toàn bộ cùng âm). Theo bất đẳng thức Cauchy–Schwarz thì $$2014 \ge \frac{A^2}{2m} + \frac{A^2}{2n}$$ nên $$A^2 \le 4mn$$.

Lại theo bất đẳng thức AM–GM thì

$$\begin{aligned}
P &= (x_1 x_2 \dots x_{2m})(y_1 y_2 \dots y_{2n}) \\
&\le \left(\frac{A}{2m}\right)^{2m} \left(\frac{A}{2n}\right)^{2n} = \frac{A^{2m+2n}}{2^{2m+2n} m^{2m} n^{2n}} \\
&\le \frac{(4mn)^{2m+2n}}{2^{2m+2n} m^{2m} n^{2n}} = \left(\frac{m}{n}\right)^{n-m}.
\end{aligned}$$

Do $$m, n$$ khác tính chẵn lẻ nên với theo tính bình đẳng của $$m, n$$, nên ta có thể giả sử $$m < n$$. Khi đó, $$n - m \ge 1$$ và $$m \le 503$$. Bằng cách áp dụng bất đẳng thức Bernoulli, ta có

$$\left(\frac{n}{m}\right)^{n-m} \ge 1 + \left(\frac{n}{m} - 1\right)(n - m) = 1 + \frac{(n - m)^2}{m} \ge 1 + \frac{1}{503} = \frac{504}{503}.$$

Suy ra $$P \le \left(\frac{m}{n}\right)^{n-m} \le \frac{503}{504}$$. Đây chính là giá trị lớn nhất cần tìm; dấu bằng xảy ra khi $$m = 503, n = 504$$ và

$$x_1 = x_2 = \dots = x_{1006} = \sqrt{\frac{504}{503}},$$

$$x_{1007} = x_{1008} = \dots = -\sqrt{\frac{503}{504}}.$$

Bài toán sau đây được để lại cho bạn đọc rèn luyện.

**Bài toán 7.** Có bao nhiêu số nguyên $$y$$ sao cho tồn tại $$x \in \left(\frac{1}{3}; 4\right)$$ thỏa mãn $$27^{3x^2 + xy} = (1 + xy)27^{12x}$$?

*(Đề thi tốt nghiệp THPT năm 2021)*

## 5. Tính tương đương giữa bất đẳng thức Bernoulli và bất đẳng thức Cauchy

Trong mục này, ta sẽ chỉ ra rằng bất đẳng thức Bernoulli có thể được dùng để chứng minh một số bất đẳng thức mạnh hơn. Như là một hệ quả, ta sẽ thấy rằng các bất đẳng thức Bernoulli và Cauchy có thể suy ra lẫn nhau.

Với bộ số thực dương $$x = (x_1, x_2, \dots, x_n)$$ và số thực $$\alpha$$, *trung bình lũy thừa $$\alpha$$* của $$x$$, ký hiệu là $$M_\alpha(x)$$, là đại lượng sau:

$$M_\alpha(x) = \left(\frac{x_1^\alpha + \dots + x_n^\alpha}{n}\right)^{\frac{1}{\alpha}}.$$

Các trường hợp đặc biệt của trung bình lũy thừa có các tên gọi riêng.

- $$M_{-1} = \frac{n}{\frac{1}{x_1} + \dots + \frac{1}{x_n}}$$ được gọi là trung bình điều hòa.
- $$M_0 = \lim_{\alpha \to 0} \left(\frac{x_1^\alpha + \dots + x_n^\alpha}{n}\right)^{\frac{1}{\alpha}} = \sqrt[n]{x_1 \dots x_n}$$ được gọi là trung bình nhân.
- $$M_1 = \frac{x_1 + \dots + x_n}{n}$$ được gọi là trung bình cộng.
- $$M_2 = \sqrt{\frac{x_1^2 + \dots + x_n^2}{n}}$$ được gọi là trung bình bình phương.

Các trung bình lũy thừa nói chung và các trung bình đặc biệt như ở trên đóng vai trò quan trọng trong toán học, chẳng hạn trong thống kê, xử lý tín hiệu, độ đo và tích phân.

Chú ý rằng bất đẳng thức Cauchy (hay còn gọi là bất đẳng thức trung bình cộng và trung bình nhân) nói rằng $$M_0 \le M_1$$. Ta có thể mở rộng nó qua kết quả cơ bản sau đây về so sánh các trung bình lũy thừa.

**Định lý 3.** *Nếu $$x = (x_1, x_2, \dots, x_n)$$ là một bộ số thực dương và $$r < s$$ là các số thực thì*

$$M_r(x) \le M_s(x).$$

Rất thú vị là bất đẳng thức quan trọng và rất khó này lại có thể được chứng minh mà chỉ dùng đến bất đẳng thức Bernoulli.

*Chứng minh.* Trước hết, chú ý rằng nếu $$s > 0$$ thì áp dụng bất đẳng thức Cauchy ta sẽ có

$$M_s(x) \ge \left(\sqrt[n]{x_1^s \dots x_n^s}\right)^{\frac{1}{s}} = \sqrt[n]{x_1 \dots x_n} = M_0(x).$$

Tương tự nếu $$s < 0$$ thì $$M_s(x) \le M_0(x)$$. Do đó ta chỉ cần chứng minh cho trường hợp $$0 < r < s$$ và $$r < s < 0$$. Hai trường hợp này tương tự nhau, ta xét trường hợp $$0 < r < s$$. Biểu thức $$M_r(x)$$ là thuần nhất bậc $$r$$ theo các biến $$x_1, x_2, \dots, x_n$$, nên ta chỉ cần chứng minh bất đẳng thức đã cho trong một điều kiện chuẩn hóa nào đó, chẳng hạn $$M_r(x) = 1$$. Ta cần chứng minh $$M_s(x) \ge 1$$. Điều kiện $$M_r(x) = 1$$ tương đương với $$x_1^r + \dots + x_n^r = n$$ và ta cần chứng minh $$x_1^s + \dots + x_n^s \ge n$$. Chú ý là $$s/r > 1$$ nên theo bất đẳng thức Bernoulli,

$$x_i^s = (x_i^r)^{\frac{s}{r}} = (1 + x_i^r - 1)^{\frac{s}{r}} \ge 1 + \frac{s}{r}(x_i^r - 1).$$

Cho $$i$$ chạy từ $$1$$ đến $$n$$ rồi cộng các bất đẳng thức lại, ta được

$$x_1^s + \dots + x_n^s \ge n + \frac{s}{r}(x_1^r + \dots + x_n^r - n) = n$$

chính là điều cần chứng minh. Định lý được chứng minh hoàn toàn.

**Định lý 4.** *Các bất đẳng thức Bernoulli và Cauchy là tương đương.*

*Chứng minh.* Xét $$n \ge 2$$ số thực dương $$x_1, x_2, \dots, x_n$$. Để cho tiện, với $$1 \le k \le n$$, ta đặt $$A_k = M_1(x_1, \dots, x_k)$$, nghĩa là trung bình cộng của $$x_1, x_2, \dots, x_k$$.

Trước tiên, ta sẽ chỉ ra rằng bất đẳng thức Bernoulli suy ra bất đẳng thức Cauchy. Ta có, với mọi $$2 \le k \le n$$ thì $$\frac{A_k}{A_{k-1}} > 0$$ nên theo bất đẳng thức Bernoulli ta có

$$\left(\frac{A_k}{A_{k-1}}\right)^k = \left(1 + \left(\frac{A_k}{A_{k-1}} - 1\right)\right)^k \ge 1 + k\left(\frac{A_k}{A_{k-1}} - 1\right) = \frac{kA_k - (k - 1)A_{k-1}}{A_{k-1}} = \frac{x_k}{A_{k-1}},$$

dẫn đến $$A_k^k \ge x_k \cdot A_{k-1}^{k-1}$$. Cho $$k$$ chạy từ $$2$$ đến $$n$$, nhân tất cả các bất đẳng thức lại rồi triệt tiêu các nhân tử chung ở hai vế ta nhận được

$$A_n^n \ge x_n x_{n-1} \cdots x_2 \cdot A_1^1 = x_n x_{n-1} \cdots x_1,$$

chính là bất đẳng thức Cauchy cho các số $$x_1, \dots, x_n$$.

Đảo lại, ta sẽ chỉ ra rằng bất đẳng thức Cauchy suy ra bất đẳng thức Bernoulli, nói riêng, ta có một chứng minh khác cho Định lý 1. Giả sử $$x > -1$$ và $$n$$ là một số nguyên dương. Do với $$n = 1$$ thì bất đẳng thức Bernoulli trở nên tầm thường nên ta sẽ giả sử $$n \ge 2$$. Nếu $$x \le -\frac{1}{n}$$ thì ta có

$$(1 + x)^n > 0 \ge 1 + nx$$

nên bất đẳng thức Bernoulli đúng trong trường hợp này. Giả sử $$x > -\frac{1}{n}$$. Khi đó $$1 + nx > 0$$ nên ta có thể áp dụng bất đẳng thức Cauchy cho các số $$1 + nx, 1, 1, \dots, 1$$ ($$n - 1$$ số $$1$$), để có

$$(1 + x)^n = \left(\frac{(1 + nx) + 1 + 1 + \dots + 1}{n}\right)^n \ge (1 + nx) \cdot 1 \cdot 1 \cdots 1 = 1 + nx.$$

Do đó bất đẳng thức Bernoulli cũng đúng trong trường hợp này.

## 6. Lời kết

Cuối cùng, xin nói thêm về ý nghĩa thực tiễn khá thú vị của bất đẳng thức Bernoulli. Nếu để ý đến công thức tính lãi đơn và lãi kép, ta sẽ thấy rằng bất đẳng thức Bernoulli có thể phát biểu là “lãi kép luôn luôn lớn hơn lãi đơn”. Điều này có vẻ hiển nhiên khi lãi suất dương nhưng rõ ràng, điều này còn đúng cả trong trường hợp lãi suất âm! Đó là điều mà trực quan sẽ không thể phát hiện ra được.

## Tài liệu tham khảo

- [1] Nguyễn Tăng Vũ, Lê Phúc Lữ, Nguyễn Tiến Hoàng, *Tuyển tập đề thi môn Toán chọn đội tuyển và dự tuyển Phổ thông Năng khiếu 2009 – 2021*, Nhà xuất bản Đại học quốc gia Hà Nội 2021.
