---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "tim-toi-tu-mot-bai-toan-bat-phuong-trinh-ham"
section: "Học cùng Pi"
title: "Tìm tòi từ một bài toán bất phương trình hàm"
author: "Trần Quốc Luật (GV Trường THPT Chuyên Lê Hồng Phong, Tp. HCM)"
pages: "32-36"
lang: vi
permalink: /pi/tap4-so10/tim-toi-tu-mot-bai-toan-bat-phuong-trinh-ham/
---

Trong Đề thi Trường đông Bắc Trung Bộ năm 2017 có bài toán như sau:

**Bài toán 1.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x + y) - f(x) - f(y) \rvert \le 1$$

với mọi $$x, y \in \mathbb{R}$$. Chứng minh tồn tại hàm cộng tính $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x) - g(x) \rvert \le 1 \quad \text{với mọi } x \in \mathbb{R}.$$

Sau khi tìm hiểu bài toán trên, tôi có một số ý tưởng mở rộng, phát triển và thu được một số kết quả thú vị xin được trao đổi với bạn đọc. Trước hết, xin giới thiệu và chứng minh tiêu chuẩn Cauchy để một dãy số thực có giới hạn hữu hạn. Nhắc lại rằng, một dãy số thực $$(x_n)_{n \ge 0}$$ được gọi là *dãy Cauchy* nếu với mọi $$\varepsilon > 0$$, tồn tại $$N \in \mathbb{N}$$ sao cho

$$\lvert x_m - x_n \rvert < \varepsilon$$

với mọi $$m, n \ge N$$. Kết quả nền tảng sau đây được biết đến dưới tên gọi *tiêu chuẩn Cauchy*.

**Định lý.** *Mọi dãy (số thực) Cauchy đều có giới hạn hữu hạn.*

**Chứng minh.** Với $$\varepsilon = 1$$, tồn tại $$N_0 \in \mathbb{N}$$ sao cho

$$\lvert x_n - x_{N_0} \rvert < 1$$

với mọi $$n \ge N_0$$. Suy ra

$$\lvert x_n \rvert < 1 + \lvert x_{N_0} \rvert$$

với mọi $$n \ge N_0$$. Do đó

$$\lvert x_n \rvert < 1 + \lvert x_{N_0} \rvert + \lvert x_{N_0 - 1} \rvert + \dots + \lvert x_1 \rvert$$

với mọi $$n \ge 1$$.

Suy ra dãy $$(x_n)$$ bị chặn. Với $$\varepsilon = 2^{-1}$$, tồn tại $$N_1 \in \mathbb{N}, N_1 > N_0$$ sao cho

$$x_{N_1} - 2^{-1} < x_n < x_{N_1} + 2^{-1}$$

với mọi $$n \ge N_1$$. Tiếp tục như vậy, ta được dãy tăng ngặt các số tự nhiên $$(N_k)$$ sao cho

$$x_{N_k} - 2^{-k} \le x_n \le x_{N_k} + 2^{-k}$$

với mọi $$n \ge N_k$$. Với mỗi $$k \in \mathbb{N}$$, đặt $$a_k = x_{N_k} - 2^{-k+1}$$, $$b_k = x_{N_k} + 2^{-k+1}$$. Ta có $$\lim_{k \to +\infty}(b_k - a_k) = 0$$.

Ta có dãy $$(a_k)$$ đơn điệu tăng, bị chặn trên bởi $$b_1$$ và dãy $$(b_k)$$ đơn điệu giảm, bị chặn dưới bởi $$a_1$$ nên chúng đều có giới hạn hữu hạn. Đặt $$\lim_{k \to +\infty} a_k = A$$, $$\lim_{k \to +\infty} b_k = B$$ thì $$A = B$$. Do $$a_k \le x_n \le b_k$$ với mọi $$n \ge N_k$$ nên theo nguyên lý kẹp ta có điều phải chứng minh.

Tiếp theo, ta hãy trình bày lời giải bài toán 1 dựa vào tiêu chuẩn Cauchy.

**Lời giải bài toán 1.** Trong đề bài, cho $$x = y$$ ta được

$$\lvert f(2x) - 2f(x) \rvert \le 1 \quad \text{với mọi } x \in \mathbb{R}$$

hay

$$\left\lvert \frac{1}{2}f(2x) - f(x) \right\rvert \le \frac{1}{2} \quad \text{với mọi } x \in \mathbb{R}.$$

Thay $$x$$ bởi $$2x$$ ta được

$$\left\lvert \frac{1}{2}f(2^2 x) - f(2x) \right\rvert \le \frac{1}{2} \quad \text{với mọi } x \in \mathbb{R}$$

hay

$$\left\lvert \frac{1}{4}f(2^2 x) - \frac{1}{2}f(2x) \right\rvert \le \frac{1}{2^2} \quad \text{với mọi } x \in \mathbb{R}.$$

Suy ra

$$\left\lvert \frac{1}{4}f(2^2 x) - f(x) \right\rvert \le \left\lvert \frac{1}{4}f(2^2 x) - \frac{1}{2}f(2x) \right\rvert + \left\lvert \frac{1}{2}f(2x) - f(x) \right\rvert \le \frac{1}{2^2} + \frac{1}{2} = 1 - 2^{-2}$$

với mọi $$x \in \mathbb{R}$$.

Như vậy, bằng phương pháp quy nạp theo $$l \in \mathbb{N}$$ ta chứng minh được

$$\left\lvert \frac{1}{2^l}f(2^l x) - f(x) \right\rvert \le 1 - 2^{-l} \qquad (*)$$

với mọi $$x \in \mathbb{R}, l \in \mathbb{N}$$ và

$$\left\lvert \frac{1}{2^{l+m}}f(2^{l+m} x) - \frac{1}{2^m}f(2^m x) \right\rvert \le \frac{1 - 2^{-l}}{2^m}$$

với mọi $$x \in \mathbb{R}; m, l \in \mathbb{N}$$. Suy ra dãy $$\left(\frac{1}{2^l}f(2^l x)\right)$$ là dãy Cauchy với mọi $$x \in \mathbb{R}$$.

Đặt $$g(x) = \lim_{l \to +\infty}\frac{1}{2^l}f(2^l x)$$ với mọi $$x \in \mathbb{R}$$. Cho $$l \to +\infty$$ trong $$(*)$$ ta được

$$\lvert f(x) - g(x) \rvert \le 1 \quad \text{với mọi } x \in \mathbb{R}.$$

Ta có

$$\left\lvert \frac{1}{2^n}f(2^n(x + y)) - \frac{1}{2^n}f(2^n x) - \frac{1}{2^n}f(2^n y) \right\rvert \le \frac{1}{2^n}$$

với mọi $$x, y \in \mathbb{R}$$. Cho $$n \to +\infty$$ ta được $$g(x + y) = g(x) + g(y)$$ với mọi $$x, y \in \mathbb{R}$$, tức $$g$$ cộng tính. Phép chứng minh hoàn tất. $$\square$$

**Nhận xét 1.** *Ta còn có thể chứng minh hàm $$g$$ thoả mãn yêu cầu bài toán là duy nhất. Thật vậy, giả sử $$h : \mathbb{R} \to \mathbb{R}$$ cũng là một hàm cộng tính thoả mãn $$\lvert h(x) - f(x) \rvert \le 1$$ với mọi $$x \in \mathbb{R}$$. Ta sẽ chứng minh $$h = g$$. Thật vậy, vì $$h$$ cộng tính nên $$h(2^n x) = 2^n h(x)$$ với mọi $$x \in \mathbb{R}, n \in \mathbb{N}$$. Từ đây suy ra với mọi $$x \in \mathbb{R}, n \in \mathbb{N}$$ thì*

$$\lvert g(x) - h(x) \rvert = \frac{1}{2^n}\lvert g(2^n x) - h(2^n x) \rvert \le \frac{1}{2^n}\left(\lvert g(2^n x) - f(2^n x) \rvert + \lvert h(2^n x) - f(2^n x) \rvert\right) \le \frac{1}{2^n}(1 + 1) = \frac{1}{2^{n-1}}.$$

*Cho $$n \to +\infty$$, ta có $$g(x) = h(x)$$ với mọi $$x \in \mathbb{R}$$. Điều này chứng tỏ hàm số $$g$$ xác định duy nhất.*

**Nhận xét 2.** *Một câu hỏi khá tự nhiên là có thể thay điều kiện $$\lvert f(x) - g(x) \rvert \le 1$$ bởi $$\lvert f(x) - g(x) \rvert \le c$$ với $$c \in (0; 1)$$ được không? Câu trả lời là không. Chẳng hạn ta xét hàm số $$f(x) = x + d$$ với $$d \in (0; 1)$$ và $$c < d$$. Khi đó rõ ràng $$f(x + y) - f(x) - f(y) = -d$$ nên hàm số này thỏa mãn điều kiện đề bài. Ngoài ra, giả sử tồn tại hàm cộng tính $$g$$ để $$\lvert f(x) - g(x) \rvert \le c < d$$ thì ta có $$\lvert x + d - g(x) \rvert < d$$. Cho $$x = 0$$ ta được $$\lvert d - g(0) \rvert < d$$. Điều này vô lý vì mọi hàm $$g$$ cộng tính đều có $$g(0) = 0$$.*

Tiếp theo, chúng ta khảo sát vế phải của điều kiện trong bài toán gốc. Rõ ràng nó là hằng số (ở đây là $$1$$) nên việc xử lý khá đơn giản. Tuy nhiên, nếu đổi thành các hàm số (bị chặn) theo $$x, y$$ thì sao? Chẳng hạn ta xét bài toán sau.

**Bài toán 2.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x + y) - f(x) - f(y) \rvert \le \frac{\lvert x \rvert}{x^2 + 1} + \frac{\lvert y \rvert}{y^2 + 1}$$

với mọi $$x, y \in \mathbb{R}$$. Chứng minh tồn tại duy nhất một hàm cộng tính $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x) - g(x) \rvert \le 1$$

với mọi $$x \in \mathbb{R}$$.

**Lời giải.** Cho $$x = y = 0$$ ta được $$f(0) = 0$$. Từ giả thiết suy ra

$$\lvert f(x + y) - f(x) - f(y) \rvert \le 1$$

với mọi $$x, y \in \mathbb{R}$$. Áp dụng Bài toán 1 ta suy ra tồn tại hàm cộng tính $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$\lvert f(x) - g(x) \rvert \le 1$$ với mọi $$x \in \mathbb{R}$$. Giả sử tồn tại hàm cộng tính $$g'(x)$$ thỏa mãn $$\lvert f(x) - g'(x) \rvert \le 1$$ với mọi $$x \in \mathbb{R}$$. Khi đó với mọi $$x \in \mathbb{R}, l \in \mathbb{N}$$ thì

$$\lvert g(x) - g'(x) \rvert = \left\lvert \frac{1}{2^l}g(2^l x) - \frac{1}{2^l}g'(2^l x) \right\rvert \le \frac{1}{2^l}\lvert g(2^l x) - f(2^l x) \rvert + \frac{1}{2^l}\lvert f(2^l x) - g'(2^l x) \rvert \le 2^{1-l}.$$

Cho $$l \to +\infty$$ ta được $$g'(x) = g(x)$$ với mọi $$x \in \mathbb{R}$$. Phép chứng minh hoàn tất. $$\square$$

**Nhận xét 3.** *Với ý tưởng đó, ta có thể thay vế phải bởi các hàm khác tương tự như $$\frac{\sin^2 x + \sin^2 y}{2}$$ hay $$\frac{\ln(x^2 + y^2 + 1)}{x^2 + y^2}$$.*

Tiếp theo, ta xét trường hợp vế phải là một hàm số theo cặp biến $$x, y$$.

**Bài toán 3.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x + y) - f(x) - f(y) \rvert \le x^2 y^2 \quad \text{với mọi } x, y \in \mathbb{R}.$$

Chứng minh rằng tồn tại duy nhất hàm cộng tính $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn điều kiện

$$\lvert f(x) - g(x) \rvert \le \frac{x^4}{14} \quad \text{với mọi } x \in \mathbb{R}.$$

**Lời giải.** Tương tự như trên, bằng phương pháp quy nạp theo $$l$$ ta chứng minh được

$$\left\lvert 2^l f(2^{-l} x) - f(x) \right\rvert \le (1 - 8^{-l})\frac{x^4}{14}$$

với mọi $$x \in \mathbb{R}, l \in \mathbb{N}^*$$.

Từ đó ta suy ra

$$\left\lvert 2^{l+m} f(2^{-(l+m)} x) - 2^m f(2^{-m} x) \right\rvert \le 8^{-m}(1 - 8^{-l})\frac{x^4}{14} \quad \text{với mọi } x \in \mathbb{R}; l, m \in \mathbb{N}^*.$$

Điều này chứng tỏ với mỗi $$x \in \mathbb{R}$$ thì $$(2^n f(2^{-n} x))$$ là dãy Cauchy nên nó có giới hạn hữu hạn. Đặt $$g(x) = \lim_{l \to +\infty} 2^l f(2^{-l} x)$$ với mọi $$x \in \mathbb{R}$$ thì ta chứng minh được $$g$$ chính là hàm số duy nhất thỏa mãn điều kiện đề bài. $$\square$$

Bằng cách tương tự, ta có thể giải quyết bài toán sau (trường hợp $$x, y$$ bất đối xứng).

**Bài toán 4.** Cho hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x + 2y) - f(x) - 2f(y) \rvert \le \lvert x \rvert^3 + 4\lvert y \rvert^3$$

với mọi $$x, y \in \mathbb{R}$$.

Chứng minh tồn tại duy nhất một hàm cộng tính $$g : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$\lvert f(x) - g(x) \rvert \le \frac{\lvert x \rvert^3}{3} \quad \text{với mọi } x \in \mathbb{R}.$$

Tiếp theo, ta xét một bài toán được khai thác theo hướng thêm biến.

**Bài toán 5.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời các điều kiện

i) Tồn tại $$a \in \mathbb{R}$$ sao cho $$\lvert f(a) \rvert > \frac{5 + \sqrt{5}}{2}$$;

ii) $$\lvert f(x + y + zw) - f(x) - f(y) - f(z)f(w) \rvert \le 1$$ với mọi $$x, y, z, w \in \mathbb{R}$$.

**Lời giải.** Đầu tiên, trong (ii), thay $$x = y = z = w = 0$$, ta đánh giá được

$$\frac{-1 - \sqrt{5}}{2} \le f(0) \le \frac{-1 + \sqrt{5}}{2}.$$

Cho $$z = w = 0$$ ta được $$\lvert f(x + y) - f(x) - f(y) - (f(0))^2 \rvert \le 1$$ với mọi $$x, y \in \mathbb{R}$$. Suy ra

$$\lvert f(x + y) - f(x) - f(y) \rvert \le 1 + (f(0))^2$$

với mọi $$x, y \in \mathbb{R}$$.

Bằng cách tương tự các bài toán trước, ta chứng minh được $$\left(\frac{1}{2^l}f(2^l x)\right)$$ là dãy Cauchy với mọi $$x \in \mathbb{R}$$ và hàm số $$g$$ thoả mãn $$g(x) = \lim_{l \to +\infty}\frac{1}{2^l}f(2^l x)$$ với mọi $$x \in \mathbb{R}$$ cũng là một hàm cộng tính. Đồng thời ta cũng có $$\lvert f(x) - g(x) \rvert \le 1 + (f(0))^2$$ với mọi $$x \in \mathbb{R}$$.

Tiếp theo, trong (ii), ta cho $$x = y = 0$$ thì được

$$\lvert f(zw) - f(z)f(w) \rvert \le 1 + 2\lvert f(0) \rvert$$

với mọi $$z, w \in \mathbb{R}$$.

Đến đây, ta sẽ chứng minh $$g(x)$$ định nghĩa như trên cũng nhân tính. Thật vậy, ta có

$$\left\lvert \frac{1}{2^l}f(2^l zw) - \frac{1}{2^l}f(2^l z)f(w) \right\rvert \le \frac{1}{2^l}(1 + 2\lvert f(0) \rvert) \quad \text{với mọi } z, w \in \mathbb{R};\, l \in \mathbb{N}.$$

Cho $$l \to +\infty$$ ta được $$g(zw) = g(z)f(w)$$ với mọi $$z, w \in \mathbb{R}$$ hay

$$g(2^l zw) = g(z)f(2^l w)$$

với mọi $$z, w \in \mathbb{R};\, l \in \mathbb{N}$$.

Suy ra $$g(zw) = g(z)\frac{1}{2^l}f(2^l w)$$ với mọi $$z, w \in \mathbb{R};\, l \in \mathbb{N}$$. Cuối cùng, cho $$l \to +\infty$$ ta được

$$g(zw) = g(z)g(w) \quad \text{với mọi } z, w \in \mathbb{R}.$$

Do $$g$$ cộng tính và nhân tính trên $$\mathbb{R}$$ nên ta suy ra được $$g(x) = 0$$ với mọi $$x \in \mathbb{R}$$ hoặc $$g(x) = x$$ với mọi $$x \in \mathbb{R}$$.

1. Nếu $$g(x) = 0$$ với mọi $$x \in \mathbb{R}$$ thì $$\lvert f(x) \rvert \le 1 + (f(0))^2 \le \frac{5 + \sqrt{5}}{2}$$ với mọi $$x \in \mathbb{R}$$, mâu thuẫn với (i).
2. Nếu $$g(x) = x$$ với mọi $$x \in \mathbb{R}$$ thì từ kết quả $$g(wz) = g(z)f(w)$$ với mọi $$z, w \in \mathbb{R}$$ ở trên, ta dễ dàng suy ra $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$.

Thử lại thấy hàm số $$f(x) = x$$ tìm được thỏa mãn yêu cầu bài toán. $$\square$$

Từ đó, tương tự như cách chúng ta đã sử dụng bài toán 1 để giải quyết bài toán 2, ta có thể giải quyết bài toán sau:

**Bài toán 6.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn đồng thời các điều kiện

i) Tồn tại số thực $$a$$ để $$\lvert f(a) \rvert > a^2$$;

ii) $$\lvert f(x + y + zw) - f(x) - f(y) - f(z)f(w) \rvert \le x^2 + y^2 + (zw)^2$$ với mọi $$x, y, z, w \in \mathbb{R}$$.

**Lời giải.** Đầu tiên, thay $$x = y = z = 0$$, ta được

$$f(0) + f(0)f(w) = 0 \quad \text{với mọi } w \in \mathbb{R}.$$

Nếu $$f(0) \neq 0$$ thì ta có ngay $$f(x) = -1$$ với mọi $$x \in \mathbb{R}$$. Dễ thấy hàm số thỏa mãn điều kiện (i) (chọn $$a = 0$$) và cũng thỏa mãn (ii) vì khi đó, vế trái luôn bằng $$0$$.

Từ nay, giả sử $$f(0) = 0$$. Bằng quy nạp ta chứng minh được

$$\left\lvert 2^l f(2^{-l} x) - f(x) \right\rvert \le (1 - 2^{-l})x^2 \quad \text{với mọi } x \in \mathbb{R};\, l \in \mathbb{N}.$$

Suy ra

$$\left\lvert 2^{l+m} f(2^{-l-m} x) - 2^m f(2^{-m} x) \right\rvert \le 2^{-m}x^2 \quad \text{với mọi } x \in \mathbb{R};\, m, l \in \mathbb{N}.$$

Do đó $$(2^l f(2^{-l} x))$$ là dãy Cauchy với mọi $$x \in \mathbb{R}$$. Đặt $$g(x) = \lim_{l \to +\infty} 2^l f(2^{-l} x)$$ với mọi $$x \in \mathbb{R}$$. Tương tự trên, ta cũng chỉ ra được $$g$$ vừa cộng tính vừa nhân tính nên $$g(x) = 0$$ với mọi $$x \in \mathbb{R}$$ hoặc $$g(x) = x$$ với mọi $$x \in \mathbb{R}$$, đồng thời có các kết quả trung gian là

$$\lvert f(x) - g(x) \rvert \le x^2 \quad \text{với mọi } x \in \mathbb{R}$$

và

$$g(zw) = g(z)f(w) \quad \text{với mọi } z, w \in \mathbb{R}.$$

1. Nếu $$g(x) = 0$$ với mọi $$x \in \mathbb{R}$$ thì $$\lvert f(x) \rvert \le x^2$$ với mọi $$x \in \mathbb{R}$$, mâu thuẫn với (i).
2. Nếu $$g(x) = x$$ với mọi $$x \in \mathbb{R}$$ thì dễ dàng có được $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$.

Thử lại thấy hàm số tìm được ở trên thỏa mãn yêu cầu bài toán. Tóm lại có tất cả hai nghiệm hàm là $$f(x) = -1$$ với mọi $$x \in \mathbb{R}$$ và $$f(x) = x$$ với mọi $$x \in \mathbb{R}$$. $$\square$$

Cuối cùng, nếu đổi vế phải thành các hàm số bị chặn hoặc tốc độ tăng của vế phải chậm hơn vế trái thì kết quả là sẽ được hàm số $$f(x) = 0$$ với mọi $$x \in \mathbb{R}$$. Cụ thể, bạn đọc hãy thử sức mình với hai bài toán sau.

**Bài toán 7.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ liên tục trên $$\mathbb{R}$$ thỏa mãn

$$\lvert f(x + y + zw) - f(x) - f(y) - zf(w) - wf(z) \rvert \le \sqrt[3]{\lvert xy + zw \rvert}$$

với mọi $$x, y, z, w \in \mathbb{R}$$.

**Bài toán 8.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ bị chặn trên $$(0; 1)$$ thỏa mãn

$$\lvert f(x + y + zw) - f(x) - f(y) - zf(w) - wf(z) \rvert \le (xy + zw)^2$$

với mọi $$x, y, z, w \in \mathbb{R}$$.

Cuối cùng, xin kết thúc bài viết với bài toán sau đây mà ở đó miền xác định là các đa thức thay vì các số thực.

**Bài toán 9.** Tìm tất cả các ánh xạ $$\varphi : \mathbb{R}[x] \to \mathbb{R}$$ thỏa mãn $$\varphi(x) = 1$$, $$\varphi(r) = r$$ với mọi $$r \in \mathbb{R}$$ và

$$\lvert \varphi(P + Q + RS) - \varphi(P) - \varphi(Q) - \varphi(R)\varphi(S) \rvert \le 1$$

với mọi $$P, Q, R, S \in \mathbb{R}[x]$$. (Ở đây, $$\mathbb{R}[x]$$ là tập hợp các đa thức một biến $$x$$ với hệ số thực)

**Lời giải.** Giả sử tồn tại ánh xạ $$\varphi : \mathbb{R}[x] \to \mathbb{R}$$ thỏa mãn yêu cầu bài toán. Thực hiện tương tự như trên, ta suy ra tồn tại ánh xạ $$h : \mathbb{R}[x] \to \mathbb{R}$$ xác định bởi

$$h(P) = \lim_{l \to +\infty}\frac{1}{2^l}\varphi(2^l P)$$

thỏa mãn $$\lvert \varphi(P) - h(P) \rvert \le 1$$ với mọi $$P \in \mathbb{R}[x]$$ và

$$\begin{cases}
h(P + Q) = h(P) + h(Q) & \text{với mọi } P, Q \in \mathbb{R}[x], \\
h(RS) = \varphi(R)h(S) & \text{với mọi } R, S \in \mathbb{R}[x], \\
h(RS) = h(R)h(S) & \text{với mọi } R, S \in \mathbb{R}[x].
\end{cases}$$

Ta cũng có $$h(x) = 1, h(r) = r$$ với mọi $$r \in \mathbb{R}$$. Do $$h$$ cộng tính và nhân tính trên $$\mathbb{R}[x]$$ nên

$$\begin{aligned}
h(P) &= h(a_0 + a_1x + a_2x^2 + \dots + a_nx^n) \\
&= h(a_0) + h(a_1x) + h(a_2x^2) + \dots + h(a_nx^n) \\
&= h(a_0) + h(a_1)h(x) + h(a_2)h(x^2) + \dots + h(a_n)h(x^n) \\
&= a_0 + a_1h(x) + a_2h^2(x) + \dots + a_nh^n(x) \\
&= P(1)
\end{aligned}$$

với mọi $$P \in \mathbb{R}[x]$$. Suy ra $$h(P) = P(1)$$ với mọi $$P \in \mathbb{R}[x]$$ nên $$\varphi(P) = P(1)$$ với mọi $$P \in \mathbb{R}[x]$$.

Thử lại thấy ánh xạ này thỏa mãn yêu cầu bài toán. Câu trả lời cho bài toán là ánh xạ đi từ tập các đa thức hệ số thực thành tổng hệ số của chính nó, quả thật rất thú vị.

---

## Lời giải, đáp án

### Đố Vui

Ta có thể đặt lần lượt từ trái qua phải các quả cân: $$1500\text{g}, 500\text{g}, 750\text{g}, 1000\text{g}$$. Lưu ý rằng các chiếc cân đều thăng bằng do:

$$1500 \times 1 = 500 \times 3;$$

$$7 \times (1500 + 500) = 14000;$$

$$4 \times 750 = 3000;$$

$$11 \times 1000 = 11000;$$

$$3000 + 11000 = 14000.$$

### Chiếc mũ kỷ niệm

Hai học trò đứng đầu hàng cùng đội mũ có cùng màu, đó là cách duy nhất mà tất cả ai cũng có thể đoán đúng.

Thật vậy, ta gọi 3 màu là A, B và C. Thám tử Xuân Phong xếp chiếc mũ theo thứ tự từ hàng dưới lên hàng trên là ABCC. Học trò ở cuối hàng nhìn thấy BCC. Và do đó cậu ta biết ngay mình đội mũ màu A, và nói to lên “A”.

Học trò tiếp theo nhìn thấy CC và nghe học trò cuối hàng nói “A” nên cũng biết mình đội mũ màu B. Cậu ta trả lời ngay là “B”.

Học trò thứ ba nghe câu trả lời của hai học trò vừa xong, biết họ đội các mũ khác màu nhau và nhìn thấy người đứng trước mình là C nên biết ngay mình đội chiếc mũ cùng màu C. Cậu ta sẽ trả lời được “C”.

Học trò đầu hàng giờ thì chả cần phải suy nghĩ gì nữa cũng biết được mình đội mũ C. Vậy là Xuân Phong đã trao được món quà động viên quý báu cho 4 trò yêu của mình như vậy.
