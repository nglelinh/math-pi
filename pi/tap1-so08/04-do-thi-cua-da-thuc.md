---
layout: pi_article
issue_slug: "tap1-so08"
volume: 1
issue: 8
year: 2017
slug: "do-thi-cua-da-thuc"
section: "Giải toán cùng bạn"
title: "Đồ thị của đa thức"
author: "Phùng Hồ Hải"
pages: "15-18"
lang: vi
permalink: /pi/tap1-so08/do-thi-cua-da-thuc/
---

Trong kỳ thi Olympic toàn Liên bang Nga năm học 2014–2015 có bài toán sau:

> **Bài toán 1.** Một tập hữu hạn điểm trên mặt phẳng tọa độ được gọi là *thích hợp* nếu chúng có hoành độ khác nhau và mỗi điểm được tô một trong hai màu xanh hoặc đỏ. Ta nói đồ thị của một đa thức *phân tách* tập điểm đó nếu ở phần mặt phẳng phía trên của đồ thị chỉ có các điểm cùng một màu và ở phần mặt phẳng phía dưới của đồ thị chỉ có các điểm màu còn lại (ngay trên bản thân đồ thị có thể có các điểm của cả hai màu). Với mỗi số tự nhiên $$n > 1$$ hãy tìm số $$k$$ nhỏ nhất với tính chất: với mọi bộ $$n$$ điểm thích hợp, luôn tồn tại đa thức bậc không quá $$k$$ mà đồ thị của nó phân tách tập điểm này.

Mục đích của bài viết này là phân tích một số tính chất của đồ thị đa thức được phản ánh trong bài toán này và một vài bài toán khác.

Hàm số là công cụ quan trọng để mô tả sự phụ thuộc giữa các đại lượng trong thực tế (như vận tốc, quãng đường, nhiệt độ, độ ẩm theo thời gian). Đa thức là lớp hàm số đặc biệt mà việc mô tả sự phụ thuộc của $$y$$ vào $$x$$ chỉ dùng các phép cộng, trừ và nhân. Tính *hữu hạn* là đặc trưng nổi bật của đa thức: một đa thức bậc $$n$$ được xác định duy nhất bởi không quá $$n + 1$$ "đơn vị thông tin" (chẳng hạn $$n + 1$$ hệ số, hoặc giá trị tại $$n + 1$$ điểm phân biệt, hoặc hệ số cao nhất và $$n$$ nghiệm kể cả bội).

![Tốc độ tăng của một số hàm số](/public/pi/tap1-so08/figures/toc-do-tang-ham-so.svg)

*Tốc độ tăng của một số hàm số*

Đối với đồ thị của đa thức, có hai cách nhìn: nhìn "hữu hạn" và nhìn "vô hạn".

![Đồ thị theo các tỷ lệ xích khác nhau](/public/pi/tap1-so08/figures/do-thi-ty-le-xich-khac-nhau.svg)

*Đồ thị theo các tỷ lệ xích khác nhau. Ở hình bên trái ta thấy đồ thị của 3 hàm số. Ở hình bên phải, khi nhìn rộng hơn, đồ thị của $$y = x$$ gần như trùng hoàn toàn với trục hoành. Đồ thị của $$2^x$$ sau một thời gian ở dưới đồ thị của $$x^4$$ đã vượt lên khi vượt qua giá trị 16.*

## Cách nhìn "vô hạn"

Cách nhìn vô hạn đối với đồ thị của một đa thức được hiểu là "dáng điệu tiệm cận" của đồ thị đa thức. Nếu coi đa thức

$$P(x) = a_0 x^n + a_1 x^{n-1} + \dots + a_n$$

như một hàm số theo $$x$$, thì khi $$x$$ đủ lớn, tỷ số

$$\frac{P(x)}{a_0 x^n}$$

sẽ tiến dần tới $$1$$. Nghĩa là nếu nhìn đồ thị $$y = P(x)$$ từ rất xa ta sẽ thấy nó giống đồ thị của $$y = a_0 x^n$$. Bài toán dưới đây minh họa việc vận dụng "tốc độ tăng" của một hàm đa thức (phản ánh tất cả các hệ số chứ không chỉ hệ số cao nhất).

> **Bài toán 2.** Cho $$P$$ và $$Q$$ là hai đa thức hệ số thực thỏa mãn tính chất: với mọi giá trị $$x \in \mathbb{R}$$, $$P(x) \in \mathbb{Z}$$ khi và chỉ khi $$Q(x) \in \mathbb{Z}$$. Chứng minh rằng $$P + Q$$ hoặc $$P - Q$$ là hằng số.

**Phân tích lời giải.** Xét tập hợp các số $$x$$ sao cho $$P(x)$$ là số nguyên: hợp rời rạc của các tập

$$A_P(c) := \{ x \mid P(x) = c \}, \quad c \in \mathbb{Z}.$$

Về mặt hình học, $$A_P(c)$$ là tập hoành độ giao điểm của đồ thị $$y = P(x)$$ với đường thẳng $$y = c$$. Nếu $$P(x)$$ có bậc $$n \ge 1$$, với mỗi $$c$$ đủ lớn (giả sử hệ số cao nhất của $$P$$ dương và xét $$c \to +\infty$$ với hoành độ dương), phương trình

$$P(x) = c, \quad c \gg 0$$

có duy nhất một nghiệm dương $$x_k$$ (với $$c = k = N, N + 1, \dots$$). Khi đó, xét dãy nghiệm

$$x_k : P(x_k) = k, \quad k = N, N + 1, \dots$$

Nếu bậc của $$P$$ lớn hơn $$1$$, hiệu $$x_{k+1} - x_k$$ giảm dần tới $$0$$ khi $$k \to +\infty$$. Hơn thế nữa, tốc độ giảm của dãy gia số này xác định hoàn toàn đa thức đã cho, sai khác một hằng số. Do hai đa thức $$P$$ và $$Q$$ có cùng tập hợp nghiệm nguyên giá trị khi $$k \to +\infty$$, đa thức nào tiến ra vô cùng nhanh hơn sẽ có gia số giảm nhanh hơn; từ đó suy ra $$P + Q$$ hoặc $$P - Q$$ là hằng số. $$\square$$

> **Bài toán 3.** Giả sử dãy $$(a_n)$$ các số nguyên thỏa mãn $$(a_m - a_n) \vdots (m - n)$$ với mọi $$m > n > 0$$ và tồn tại đa thức $$P(x)$$ sao cho $$\lvert a_n \rvert < P(n)$$ với mọi $$n \in \mathbb{N}$$. Chứng minh rằng tồn tại đa thức $$Q(x)$$ sao cho $$a_n = Q(n)$$.

**Phân tích lời giải.** Nếu đa thức $$Q(x)$$ tồn tại thì bậc của nó không vượt quá $$N = \deg P(x)$$. Theo nguyên lý nội suy Lagrange, chọn đa thức $$Q(x)$$ bậc không quá $$N$$ sao cho $$Q(n) = a_n$$ với mọi $$n = 1, 2, \dots, N + 1$$ (có thể nhân dãy với một số nguyên nếu cần để giả thiết $$Q(x)$$ có các hệ số nguyên). Với mọi $$n \gg 0$$ và $$m = 1, 2, \dots, N + 1$$:

$$Q(n) - a_n = Q(n) - Q(m) - (a_n - a_m) \vdots (n - m).$$

Từ đó suy ra

$$Q(n) - a_n \vdots \operatorname{LCM}(n - 1, n - 2, \dots, n - (N + 1)), \qquad (*)$$

với mọi $$n \gg 0$$. Ta sử dụng bổ đề số học: khi $$n \to \infty$$, $$\operatorname{LCM}(n - 1, n - 2, \dots, n - (N + 1)) > C n^{N+1}$$ với mọi $$n$$ đủ lớn và một hằng số $$C > 0$$ nào đó. Vế trái của $$(*)$$ có tốc độ tăng không quá $$n^N$$ trong khi vế phải có tốc độ tăng $$n^{N+1}$$ khi $$n \to \infty$$. Do đó $$Q(n) = a_n$$ với mọi $$n \ge M$$ (với $$M$$ cố định).

Để chứng minh $$Q(m) = a_m$$ với mọi $$m = 1, 2, \dots, M - 1$$, ta lập luận tương tự:

$$Q(m) - a_m = Q(m) - Q(n) - (a_m - a_n) \vdots (n - m), \quad \forall n > M + N.$$

Vì $$Q(m) - a_m$$ chia hết cho vô hạn số tự nhiên nên $$Q(m) - a_m = 0$$. $$\square$$

## Cách nhìn "hữu hạn"

Phần "hữu hạn" của đồ thị đa thức là phần đồ thị khi biến số chạy trên một khoảng hữu hạn. Theo phương pháp nội suy Lagrange, qua $$n + 1$$ điểm trên mặt phẳng tọa độ (có hoành độ khác nhau), luôn vẽ được đồ thị của duy nhất một đa thức bậc không quá $$n$$; hoặc qua $$n$$ điểm có hoành độ khác nhau, tồn tại duy nhất một đa thức bậc $$n$$ với hệ số cao nhất cho trước đi qua $$n$$ điểm đó.

Hệ quả trực quan là: nếu đồ thị của đa thức cắt trục hoành tại $$n$$ điểm thì đa thức có bậc ít nhất là $$n$$ (*đồ thị càng phức tạp, cắt nhiều lần trục hoành thì bậc càng cao*). Tuy nhiên chiều ngược lại không đúng trên tập số thực, vì một đa thức bậc $$n > 0$$ có thể có ít hơn $$n$$ nghiệm thực. Để khắc phục, ta mở rộng sang hệ tọa độ phức (mặt phẳng phức): trên tập số phức, số giao điểm (tính cả bội) của đồ thị đa thức với đường thẳng luôn bằng bậc của đa thức.

Trên mặt phẳng thực, để phân biệt các đồ thị như $$y = x^2$$ và $$y = x^4$$ thông qua giao điểm, ta xét giao điểm của chúng với các đồ thị đa thức bậc cao hơn (ví dụ đa thức bậc 3): dù ở phần hữu hạn đường bậc 3 có thể cắt cả hai đồ thị tại 3 điểm, do $$y = x^4$$ dốc hơn khi tiến ra vô cùng nên nó sẽ cắt đồ thị bậc 3 tại điểm thứ tư.

Quay lại **Bài toán 1**, với các bộ có 3, 4 điểm ta dự đoán đáp số $$k = n - 2$$. Thật vậy, luôn chọn được đa thức bậc $$n - 2$$ đi qua bất kỳ $$n - 1$$ điểm nào (hoặc phân tách $$n$$ điểm thích hợp). Để chứng minh $$k > n - 3$$, cần chỉ ra một bộ $$n$$ điểm ở vị trí "tổng quát" (không nằm trên đa thức bậc quá bé, ví dụ $$A_i(i, i^n)$$ với $$i = 1, 2, \dots, n$$, tô màu xen kẽ) và chứng minh mọi đa thức phân tách chúng phải có bậc ít nhất $$n - 2$$. Một cách khác là xét $$n$$ điểm bất kỳ nằm trên đồ thị đa thức bậc $$n - 2$$ được tô màu xen kẽ theo chiều tăng hoành độ, kết hợp định lý Bolzano và bổ đề sau:

> **Bổ đề.** Giả sử đa thức $$P(x)$$ khác hằng số thỏa mãn $$P(a) \le 0$$ và $$P(b) \ge 0$$ với $$a < b$$, thì tồn tại $$c \in (a, b)$$ sao cho $$P'(c) > 0$$.

Lời giải chi tiết của Bài toán 1 dành cho bạn đọc tự thực hiện.
