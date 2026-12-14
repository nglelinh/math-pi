---
layout: pi_article
issue_slug: "tap6-so04"
section: "Diễn đàn Dạy và Học toán"
title: "Về các định lý Fermat, Euler và Wilson"
pages: "38-45"
lang: vi
permalink: /pi/tap6-so04/ve-cac-dinh-ly-fermat-euler-va-wilson/
---

**TRẦN MINH HIỀN**[^1]

*Lời tòa soạn. Như bạn đọc đã biết, vừa qua, Tạp chí Pi, với sự phối hợp của Khoa Toán–Tin học, trường Đại học KHTN, ĐHQG Tp Hồ Chí Minh và Trung tâm Quốc tế Đào tạo và Nghiên cứu Toán học, Viện Toán học, đã tổ chức thành công kỳ thi “Bài giảng và bài viết về Toán học, mang tên Hoàng Tụy, năm 2021”. Tạp chí Pi xin trân trọng giới thiệu với bạn đọc bài viết được trao giải Nhất của kỳ thi.*

### 1. Mở đầu

Trong lý thuyết số, có những định lý phát biểu rất đơn giản, nhưng lại có những ứng dụng sâu sắc. Từ việc có nhiều cách chứng minh cho một định lý, đến việc chúng là những nhịp cầu để chứng minh các định lý quan trọng khác, hay sự linh hoạt trong vận dụng chúng để giải các bài toán số học cũng đủ nói lên tầm quan trọng của một định lý. Trong bài viết này tác giả muốn trao đổi một số vấn đề qua chùm ba định lý được coi là quan trọng nhất trong số học ở bậc phổ thông: định lý Fermat nhỏ, định lý Euler và định lý Wilson. Các định lý này có nhiều phương pháp chứng minh khác nhau, nhưng trong bài viết này chúng tôi chỉ đề cập đến phương pháp dùng hệ thặng dư cũng như giới thiệu thêm cách chứng minh bằng phương pháp tổ hợp để chúng ta nhìn thấy được hai chiều: nhiều bài toán phát biểu tổ hợp nhưng công cụ giải là số học và ngược lại, nhiều kết quả số học, đại số được suy từ một bài toán đếm trong tổ hợp. Từ các kết quả định lý này, bằng việc làm trên các tình huống cụ thể chúng ta cũng đã thu được những kết quả khả quan. Cuối cùng, bài viết nêu lên một số định hướng thường được sử dụng trong giải quyết các bài tập vận dụng ba định lý trên.

### 2. Các kiến thức cơ sở cần nắm

Để hiểu được tư tưởng chứng minh của ba định lý này, ta cần nhắc lại một số kiến thức về hệ thặng dư.

Cho số nguyên dương $$m$$. Một **hệ thặng dư đầy đủ modulo $$m$$** là một tập hợp gồm các số nguyên sao cho mỗi số nguyên tùy ý đều đồng dư modulo $$m$$ với đúng một số của tập hợp đó. Mỗi hệ thặng dư đầy đủ đều gồm $$m$$ phần tử.

Ta có tính chất thường dùng sau đây: Giả sử $$r_1, r_2, \dots, r_m$$ là hệ thặng dư đầy đủ theo modulo $$m$$, $$a$$ là số nguyên dương và $$(a, m) = 1$$. Khi đó

$$ar_1 + b, ar_2 + b, \dots, ar_m + b$$

cũng là một hệ thặng dư đầy đủ modulo $$m$$.

**Hệ thặng dư thu gọn modulo $$n$$** là tập hợp gồm $$\varphi(n)$$ các số nguyên sao cho mỗi phần tử của tập hợp đều nguyên tố cùng nhau với $$n$$ và không có hai phần tử khác nhau nào của tập đó đồng dư modulo $$n$$. Nhắc lại rằng $$\varphi$$ là hàm số Euler quen thuộc, định nghĩa như sau: với mỗi số nguyên dương $$n$$, $$\varphi(n)$$ là số các số nguyên dương không vượt quá $$n$$ và nguyên tố cùng nhau với $$n$$.

### 3. Các định lý Fermat, Euler, Wilson và chứng minh dựa vào hệ thặng dư

**Định lý Fermat nhỏ.** *Cho số nguyên dương $$a$$ và $$p$$ là số nguyên tố, $$(a, p) = 1$$. Khi đó*

$$a^{p-1} \equiv 1 \pmod{p}.$$

*Chứng minh.* Vì $$\{1, 2, \dots, p - 1\}$$ lập thành một hệ thặng dư thu gọn theo modulo $$p$$ và $$(a, p) = 1$$ nên $$\{a, 2a, \dots, (p - 1)a\}$$ cũng lập thành một hệ thặng dư thu gọn theo modulo $$p$$. Do đó

$$\begin{aligned}
a \cdot 2a \cdot 3a \cdots (p - 1)a &\equiv 1 \cdot 2 \cdot 3 \cdots (p - 1) \pmod{p} \\
\Rightarrow a^{p-1} \cdot (p - 1)! &\equiv (p - 1)! \pmod{p} \\
\Rightarrow a^{p-1} &\equiv 1 \pmod{p}
\end{aligned}$$

(vì $$(p, (p - 1)!) = 1$$ do $$p$$ nguyên tố). Định lý được chứng minh.

> *Fermat (1607 – 1665) là nhà toán học nghiệp dư người Pháp. Ông có nhiều đóng góp trong lĩnh vực xác suất, giải tích, hình học giải tích, lý thuyết số.*

**Định lý Euler.** *Cho số nguyên dương $$a, n$$ và $$(a, n) = 1$$. Khi đó*

$$a^{\varphi(n)} \equiv 1 \pmod{n}.$$

*Chứng minh.* Như ta đã biết, khi $$x$$ chạy qua hệ thặng dư thu gọn không âm nhỏ nhất modulo $$n$$: $$\{r_1, r_2, \dots, r_{\varphi(n)}\}$$ thì $$ax$$ cũng chạy qua một hệ thặng dư thu gọn modulo $$n$$. Giả sử $$\{s_1, s_2, \dots, s_{\varphi(n)}\}$$ là hệ thặng dư không âm nhỏ nhất cùng lớp với $$ar_1, ar_2, \dots, ar_{\varphi(n)}$$. Ta có

$$\begin{aligned}
ar_1 &\equiv s_1 \pmod{n} \\
ar_2 &\equiv s_2 \pmod{n} \\
&\dots \\
ar_{\varphi(n)} &\equiv s_{\varphi(n)} \pmod{n}.
\end{aligned}$$

Nhân từng vế các đồng dư thức ta được

$$a^{\varphi(n)} r_1 r_2 \dots r_{\varphi(n)} \equiv s_1 s_2 \dots s_{\varphi(n)} \pmod{n}.$$

Vì $$\{r_1, r_2, \dots, r_{\varphi(n)}\}$$ và $$\{s_1, s_2, \dots, s_{\varphi(n)}\}$$ cùng là hệ thặng dư thu gọn không âm nhỏ nhất nên chúng chỉ *khác nhau về thứ tự*. Đồng thời mỗi số trong đó đều nguyên tố với $$n$$. Do đó

$$a^{\varphi(n)} \equiv 1 \pmod{n}.$$

> *Euler (1707 – 1783) là nhà toán học, vật lý học, thiên văn học,... nổi tiếng người Thụy Sĩ. Ông có nhiều đóng góp trong nhiều ngành toán học: lý thuyết đồ thị, vi tích phân, lý thuyết số giải tích.*

**Định lý Wilson.** *Cho $$p$$ là số nguyên tố. Khi đó*

$$(p - 1)! \equiv -1 \pmod{p}.$$

*Chứng minh.*
- Nếu $$p = 2$$ thì $$(2 - 1)! \equiv -1 \pmod{2}$$ và nếu $$p = 3$$ thì $$(3 - 1)! = 2 \equiv -1 \pmod{3}$$. Tức định lý đúng với $$p = 2, p = 3$$.
- Xét số nguyên tố $$p \ge 5$$. Vì $$p - 1 \equiv -1 \pmod{p}$$ nên ta chỉ cần chứng minh

$$(p - 2)! \equiv 1 \pmod{p}.$$

- Với mỗi số $$j$$ mà $$1 \le j \le p - 1$$, tồn tại số $$k$$ sao cho $$1 \le k \le p - 1$$ mà $$jk \equiv 1 \pmod{p}$$ (vì $$j \in \{1, 2, \dots, p - 1\}$$ nên $$(j, p) = 1$$. Do đó $$\{j, 2j, 3j, \dots, (p - 1)j\}$$ lập thành hệ thặng dư thu gọn đầy đủ modulo $$p$$. Do đó số $$k$$ ở trên tồn tại).
- Nếu $$k = j$$, tức là $$j^2 \equiv 1 \pmod{p}$$. Do đó $$j = 1$$ hoặc $$j = p - 1$$. Vì vậy, nếu với $$2 \le j \le p - 2$$ thì tồn tại số nguyên $$k$$ (sao cho $$k \neq j$$) và $$2 \le k \le p - 2$$ để

$$jk \equiv 1 \pmod{p}.$$

*(số $$k$$ như trên gọi là **nghịch đảo của $$j$$ theo modulo $$p$$**. Rõ ràng hai số $$j_1 \neq j_2$$ thì hai nghịch đảo modulo $$p$$ của chúng cũng khác nhau).*

- Do có $$\frac{p - 3}{2}$$ cặp như vậy, nhân tất cả chúng với nhau suy ra $$(p - 2)! \equiv 1 \pmod{p}$$.

> *Wilson (1741 – 1793) là nhà toán học người Anh. Ông là học trò nhà toán học Edward Waring.*

### 4. Chứng minh tổ hợp cho định lý Fermat và Wilson

Định lý Fermat nhỏ được suy từ bài toán đếm sau đây.

**Bài toán.** *Cho số nguyên dương $$a$$ và số nguyên tố $$p$$. Chia đường tròn thành $$p$$ cung bằng nhau. Hỏi có bao nhiêu cách tô màu các cung trên khác nhau bởi một trong $$a$$ màu (hai cách tô màu được gọi là giống nhau nếu chúng có thể nhận được từ nhau qua một phép quay)?*

*Giải.* Vì mỗi cung có $$a$$ cách tô màu, có $$p$$ cung nên có tất cả $$a^p$$ cách tô màu các cung. Có $$a$$ cách tô màu, mà tất cả các cung đều được tô bằng một màu. Với cách tô một màu các cung này, các phép quay đều không tạo ra cách tô mới.

Khi đó có $$a^p - a$$ cách tô màu $$p$$ cung, mà mỗi cách tô màu sử dụng ít nhất hai màu. Với mỗi cách tô màu này, khi ta sử dụng các góc quay $$\frac{2\pi}{p}, \frac{4\pi}{p}, \dots, \frac{2(p - 1)\pi}{p}$$ thì tạo ra $$p - 1$$ cách tô màu giống cách tô màu ban đầu (hình vẽ dưới đây minh họa với hình có hai màu, từ hình 1 khi quay những góc ở trên tạo ra bốn hình giống nhau theo điều kiện bài toán).

![Minh họa phép quay 5 cung trên đường tròn](/public/pi/tap6-so04/figures/fig29-fermat-rotation.svg)

Như vậy số cách tô màu khác nhau với loại này là $$\frac{a^p - a}{p}$$.

Vậy tổng số có $$a + \frac{a^p - a}{p}$$ cách tô màu khác nhau. Nhưng số cách tô màu này là số nguyên dương, dẫn đến $$a^p - a$$ chia hết cho $$p$$ hay $$a^p \equiv a \pmod{p}$$. Do đó khi $$(a, p) = 1$$ thì $$a^{p-1} \equiv 1 \pmod{p}$$.

Kết quả định lý Wilson được suy ra từ bài toán đếm sau đây.

**Bài toán.** *Cho số nguyên tố lẻ $$p$$. Trên đường tròn lấy $$p$$ điểm chia đường tròn thành $$p$$ cung bằng nhau. Hỏi có bao nhiêu đa giác $$p$$ đỉnh khác nhau, có các cạnh là các đoạn thẳng nối các cặp điểm trong $$p$$ điểm đã cho (các cạnh của đa giác này có thể cắt nhau) mà không phải là đa giác đều. Hai đa giác được xem là trùng nhau nếu chúng là ảnh của nhau qua một phép quay.*

*Giải.* Để có một đa giác $$p$$ đỉnh, ta lần lượt chọn các đỉnh của nó. Chọn đỉnh đầu tiên của đa giác; như vậy có $$p$$ cách chọn. Từ đỉnh này, có $$p - 1$$ cách chọn đỉnh thứ hai để nối với đỉnh đầu tiên để có cạnh đầu tiên của đa giác. Từ đỉnh thứ 2, có $$p - 2$$ cách chọn đỉnh thứ 3 để nối với đỉnh thứ hai cho cạnh thứ hai của đa giác. Cứ tiếp tục như vậy ta có $$p!$$ đa giác, dĩ nhiên một đa giác đã được đếm lặp nhiều lần. Cụ thể, một đa giác được đếm lặp $$2p$$ lần, vì với cách chọn một đỉnh đầu tiên trong $$p$$ đỉnh và từ đỉnh này ta có hai lựa chọn đỉnh để vẽ cạnh đầu tiên của đa giác. Do đó ta có $$\frac{p!}{2p}$$ các đa giác $$p$$ đỉnh khác nhau (chưa tính chúng trùng nhau qua phép quay). Hình dưới đây mô tả cho trường hợp $$p = 5$$.

![Các đa giác 5 đỉnh minh họa chứng minh tổ hợp định lý Wilson](/public/pi/tap6-so04/figures/fig30-wilson-polygons.svg)

Trong $$\frac{p!}{2p}$$ đa giác này, có đúng $$\frac{p - 1}{2}$$ đa giác, mỗi góc ở đỉnh của nó có số đo $$\frac{(2k + 1)\pi}{p}$$ (với $$0 \le k < \frac{p - 1}{2}$$) (như hình vẽ trên là hai đa giác ở hàng thứ 3) mà khi quay các góc là bội của $$\frac{2\pi}{p}$$ thì không tạo ra đa giác mới.

Xét $$\frac{p!}{2p} - \frac{p - 1}{2}$$ đa giác còn lại. Rõ ràng, mỗi đa giác trong số này, khi quay liên tiếp, mỗi lần với góc quay là $$\frac{2\pi}{p}$$, chúng ta thu được những đa giác khác, nhưng những đa giác này được coi là giống nhau (do là ảnh của nhau qua một phép quay) (ở hình vẽ trên, một đa giác ở hàng 1 và hàng 2, khi thực hiện các phép quay khác nhau cho ta 5 đa giác, và chúng được xem là giống nhau). Vì vậy số đa giác cần tìm là

$$\frac{\frac{p!}{2p} - \frac{p - 1}{2}}{p} = \frac{(p - 1)! - (p - 1)}{p}.$$

Vì kết quả của phép đếm là số nguyên dương, do đó $$(p - 1)! - (p - 1)$$ chia hết cho $$p$$, hay $$(p - 1)! \equiv -1 \pmod{p}$$.

### 5. Một số hệ quả đơn giản của các định lý Fermat, Euler và Wilson

Bằng việc áp dụng ba định lý trên trong những tình huống đơn giản, ta có thể thu được những kết quả thú vị.

**Hệ quả 1.** *Với các số nguyên tố $$p, q$$ phân biệt, ta có*

$$q^{p-1} + p^{q-1} \equiv 1 \pmod{pq}.$$

*Chứng minh.* Thật vậy, theo định lý Fermat nhỏ thì $$q^{p-1} + p^{q-1} \equiv 1 \pmod{q}$$. Tương tự thì $$q^{p-1} + p^{q-1} \equiv 1 \pmod{p}$$. Vì $$(p, q) = 1$$ nên ta suy ra $$q^{p-1} + p^{q-1} \equiv 1 \pmod{pq}$$.

**Hệ quả 2.** *Với mọi số nguyên tố $$p$$, ta có $$(p - 1)! \equiv p - 1 \pmod{p(p - 1)}$$.*

*Chứng minh.* Theo định lý Wilson, $$(p - 1)! \equiv -1 \equiv p - 1 \pmod{p}$$, hay $$(p - 1)! - (p - 1) \;\vdots\; p$$. Hiển nhiên $$(p - 1)! - (p - 1) \;\vdots\; p - 1$$. Vì $$(p, p - 1) = 1$$ nên ta suy ra $$(p - 1)! \equiv p - 1 \pmod{p(p - 1)}$$.

**Hệ quả 3.** *Với mọi số nguyên dương $$p$$ và số nguyên $$a$$ sao cho $$(a, p) = 1$$, đồng dư $$a^{p-1} + (p - 1)! \equiv 0 \pmod{p}$$ xảy ra khi và chỉ khi $$p$$ là số nguyên tố.*

*Chứng minh.* Kết hợp cả định lý Fermat và Wilson ta có $$a^{p-1} + (p - 1)! \equiv 1 + (-1) = 0 \pmod{p}$$. Bạn đọc dễ dàng kiểm tra điều ngược lại cũng đúng.

**Hệ quả 4.** *Với $$a, b$$ là hai số nguyên nguyên tố cùng nhau, ta có $$b^{\varphi(a)} + a^{\varphi(b)} \equiv 1 \pmod{ab}$$.*

*Chứng minh.* Theo định lý Euler thì $$a^{\varphi(b)} \equiv 1 \pmod{b}$$ nên $$b^{\varphi(a)} + a^{\varphi(b)} \equiv 1 \pmod{b}$$. Tương tự thì $$b^{\varphi(a)} + a^{\varphi(b)} \equiv 1 \pmod{b}$$ (tương tự theo $$\pmod{a}$$). Do $$(a, b) = 1$$ nên ta suy ra điều phải chứng minh.

*Nhận xét.* Bằng cách lấy $$k$$ là bội của $$\varphi(a)$$ và $$l$$ là bội của $$\varphi(b)$$, ta có ngay được một kết quả không tầm thường: Tồn tại vô hạn số nguyên dương $$k, l$$ sao cho $$a^k + b^l \equiv 1 \pmod{ab}$$.

**Hệ quả 5.** *Với số nguyên $$a$$ và số nguyên tố lẻ $$p$$ tùy ý, tồn tại vô hạn số nguyên dương $$n$$ sao cho $$n \cdot 2^n \equiv a \pmod{p}$$.*

*Chứng minh.* Theo định lý Fermat nhỏ, ta có $$2^{p-1} \equiv 1 \pmod{p}$$. Do đó, nếu $$n$$ là bội của $$p - 1$$ thì $$2^n \equiv 1 \pmod{p}$$. Bây giờ lại lấy $$n \equiv a \pmod{p}$$ thì ta được $$n \cdot 2^n \equiv a \pmod{p}$$. (Cụ thể, $$n = (p - 1)(kp + a)$$, với $$k$$ là một số nguyên dương tùy ý.) Kết hợp hai điều này lại, ta suy ra tồn tại vô hạn số nguyên dương $$n$$ sao cho $$n \cdot 2^n \equiv a \pmod{p}$$.

**Hệ quả 6.** *Với $$a, n$$ là hai số nguyên dương, $$(a, n) = 1$$, luôn tồn tại số nguyên dương $$h$$ nhỏ nhất sao cho $$a^h \equiv 1 \pmod{n}$$.*

*Chứng minh.* Theo định lý Euler, $$a^{\varphi(n)} \equiv 1 \pmod{n}$$. Như vậy, tập hợp $$S = \{k \in \mathbb{Z}^+ \mid a^k \equiv 1 \pmod{n}\}$$ là một tập các số nguyên dương khác rỗng (vì $$\varphi(n) \in S$$). Theo nguyên lý cực hạn, $$S$$ có phần tử nhỏ nhất $$h$$, nghĩa là số nguyên dương $$h$$ nhỏ nhất sao cho $$a^h \equiv 1 \pmod{n}$$.

*Nhận xét.* Số $$h$$ này được gọi là cấp của $$a$$ theo modulo $$n$$. Không khó để chỉ ra rằng $$h \mid \varphi(n)$$.

Qua việc suy ra sáu hệ quả đơn giản trên, có thể thấy rằng từ những kiến thức đã học, nếu có phương pháp học tập tích cực, chúng ta cũng có thể thu được nhiều kết quả rất thú vị cũng như liên kết các kiến thức số học một cách rất tự nhiên.

### 6. Một số định hướng vận dụng các định lý trong thực hành

Định lý Fermat nhỏ cho kết quả đồng dư với $$1$$ theo modulo $$n$$, do đó nó thực sự trở nên “lợi hại” và “phổ biến” nhất khi kết hợp với kết quả đồng dư dạng lũy thừa sau đây (mà việc kiểm tra được để lại như bài tập):

Cho $$m$$ là số nguyên dương và $$a, b$$ là hai số nguyên dương sao cho $$(a, m) = (b, m) = 1$$. Nếu $$x, y$$ là các số nguyên dương thỏa mãn $$a^x \equiv b^x \pmod{m}, a^y \equiv b^y \pmod{m}$$ thì

$$a^{(x, y)} \equiv b^{(x, y)} \pmod{m}.$$

Trong thực hành, thông thường một trong hai đồng dư đến từ định lý Fermat nhỏ, còn đồng dư còn lại khai thác từ giả thiết bài toán. Và vì định lý Fermat nhỏ liên quan đến số nguyên tố, nên ta thường phải làm việc trên một ước nguyên tố, thường là ước nguyên tố nhỏ nhất $$p$$ của $$n$$, nếu bài toán liên quan đến quan hệ chia hết của $$n$$.

Các bài toán 1 – 4 dưới đây minh họa cho ý tưởng trên.

**Ví dụ 1.** *Cho $$p$$ là số nguyên tố có dạng $$3k + 2$$ và là ước của $$a^2 + ab + b^2$$. Chứng minh rằng $$a$$ và $$b$$ đều chia hết cho $$p$$.*

*Giải.* Giả sử $$a$$ không chia hết cho $$p$$. Vì $$p \mid a^2 + ab + b^2$$ nên suy ra $$b$$ cũng không chia hết cho $$p$$. Do

$$a^2 + ab + b^2 \equiv 0 \pmod{p} \Rightarrow a^3 - b^3 \equiv 0 \pmod{p} \Rightarrow a^3 \equiv b^3 \pmod{p}.$$

Nâng lũy thừa $$k$$ cả hai vế ta được

$$a^{3k} \equiv b^{3k} \pmod{p}.$$

Mặt khác theo định lý Fermat thì

$$\begin{cases} a^{p-1} \equiv 1 \pmod{p} \\ b^{p-1} \equiv 1 \pmod{p} \end{cases} \Rightarrow \begin{cases} a^{3k+1} \equiv 1 \pmod{p} \\ b^{3k+1} \equiv 1 \pmod{p} \end{cases} \Rightarrow a^{3k+1} \equiv b^{3k+1} \pmod{p}.$$

Từ đây, ta có

$$a^{(3k+1, 3k)} \equiv b^{(3k+1, 3k)} \pmod{p} \Rightarrow a \equiv b \pmod{p}.$$

Từ đó suy ra

$$3a^2 \equiv a^2 + ab + b^2 \equiv 0 \pmod{p} \Rightarrow a \equiv 0 \pmod{p}, \quad (\text{do } (3, p) = 1)$$

vô lý. Vậy cả $$a$$ và $$b$$ đều phải chia hết cho $$p$$.

**Ví dụ 2.** *Tìm tất cả các số nguyên dương lẻ $$n$$ sao cho $$n$$ là ước của $$3^n + 1$$.*

*Giải.* Câu trả lời là $$n = 1$$. Giả sử $$n > 1$$ là một nghiệm của bài toán và gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$. Do $$n$$ lẻ nên $$p$$ lẻ. Khi đó

$$p \mid n \mid 3^n + 1 \mid 3^{2n} - 1.$$

Mặt khác, theo định lý Fermat nhỏ thì $$p \mid 3^{p-1} - 1$$, nên

$$p \mid \left(3^{2n} - 1, 3^{p-1} - 1\right) = 3^{(2n, p-1)} - 1 = 3^2 - 1 = 8,$$

mâu thuẫn với việc $$p$$ lẻ.

**Ví dụ 3.** *Tìm tất cả các cặp số tự nhiên $$(a, n)$$ sao cho $$\frac{(a + 1)^n - a^n}{n}$$ là số nguyên.*

*Giải.* Nếu $$n = 1$$ thì bài toán đúng cho với mọi số tự nhiên $$a$$. Xét $$n > 1$$. Gọi $$p$$ là ước nguyên tố nhỏ nhất của $$n$$. Khi đó
- Ta có $$(a, n) = 1$$ (thật vậy, gọi $$d = (a, n)$$ và nếu $$d > 1$$ thì gọi $$q$$ là một ước nguyên tố của $$d$$. Khi đó $$q \mid d \mid n$$. Do $$q \mid n \mid (a + 1)^n - a^n$$ nên $$q \mid (a + 1)^n - a^n$$. Vì $$q \mid a$$ nên suy ra $$q \mid (a + 1)^n$$. Do $$q$$ nguyên tố nên $$q \mid a + 1$$. Chứng tỏ $$q \mid (a, a + 1) = 1$$, vô lý. Vậy $$d = 1$$). Vì $$p \mid n$$ nên $$(a, p) = 1$$.
- Ngoài ra ta cũng có $$(a + 1, p) = 1$$. Thật vậy vì $$p \mid n \mid (a + 1)^n - a^n$$ nên nếu $$p \mid a + 1$$ thì ta suy ra $$p \mid a$$, mâu thuẫn.

Theo điều kiện bài toán thì

$$(a + 1)^n \equiv a^n \pmod{n} \Rightarrow (a + 1)^n \equiv a^n \pmod{p}. \quad (3)$$

Hơn nữa, theo định lý Fermat nhỏ thì

$$(a + 1)^{p-1} \equiv a^{p-1} \pmod{p} \quad (4)$$

(vì cùng $$\equiv 1 \pmod{p}$$).

Từ $$(3)$$ và $$(4)$$ suy ra, với chú ý $$(n, p - 1) = 1$$, ta có

$$(a + 1)^{(n, p-1)} \equiv a^{(n, p-1)} \pmod{p} \Rightarrow a + 1 \equiv a \pmod{p} \Rightarrow p = 1,$$

mâu thuẫn. Vậy không tồn tại cặp $$(a, n)$$ khi $$n > 1$$. Do đó $$(a, 1)$$ với $$a$$ là số tự nhiên là tất cả các nghiệm của bài toán.

Trong quá trình giải các bài toán số học, khi cần tìm hiểu tính chất của số nguyên dương, chúng ta có thể dựa vào các ước nguyên tố của nó. Và để tìm hiểu tính chất của một số nguyên tố $$p$$, nếu chúng ta đã có kết quả đồng dư có dạng $$a^x \equiv 1 \pmod{p}$$, ta thường xem xét cấp của $$a$$ theo modulo $$p$$, sau đó sử dụng tính chất trong Hệ quả 6. Dưới đây là một số ví dụ minh họa ý tưởng này.

**Ví dụ 4.** *Chứng minh rằng mọi ước nguyên tố của số Fermat $$F_n = 2^{2^n} + 1$$ có số dư bằng $$1$$ khi chia cho $$2^{n+1}$$.*

*Chứng minh.* Gọi $$p$$ là một ước nguyên tố của $$F_n$$. Khi đó

$$2^{2^n} \equiv -1 \pmod{p} \Rightarrow 2^{2^{n+1}} \equiv 1 \pmod{p}. \quad (5)$$

Gọi $$h$$ là cấp của $$2$$ theo modulo $$p$$, tức là $$h$$ là số nguyên dương nhỏ nhất thỏa mãn

$$2^h \equiv 1 \pmod{p}.$$

Khi đó từ $$(5)$$, theo tính chất của cấp thì

$$h \mid 2^{n+1},$$

tức là $$h$$ có dạng $$h = 2^k$$. Nếu $$k \le n$$ thì

$$2^n \;\vdots\; 2^k \Rightarrow 2^{2^n} - 1 \;\vdots\; 2^{2^k} - 1 = 2^h - 1 \;\vdots\; p \Rightarrow 2^{2^n} \equiv 1 \pmod{p}$$

mâu thuẫn với giả thiết $$2^{2^n} \equiv -1 \pmod{p}$$. Vậy $$h = 2^{n+1}$$. Bây giờ theo định lý Fermat nhỏ (do $$p$$ lẻ, vì $$F_n$$ lẻ, nên $$(2, p) = 1$$) thì

$$2^{p-1} \equiv 1 \pmod{p}.$$

Lại theo định nghĩa của $$h$$ thì $$h \mid p - 1$$ hay $$p - 1 \;\vdots\; h = 2^{n+1}$$ và đó chính là điều phải chứng minh.

**Ví dụ 5.** *Chứng minh rằng với mọi số nguyên $$k > 1$$ thì $$2^{k-1} + 1 \not\vdots\; k$$.*

*Chứng minh.* Giả sử ngược lại, tồn tại một số nguyên dương $$k > 1$$ sao cho

$$2^{k-1} + 1 \;\vdots\; k.$$

Khi đó $$k$$ lẻ. Gọi $$p$$ là một ước nguyên tố bất kỳ của $$k$$ thì $$p$$ cũng lẻ. Đặt $$k - 1 = 2^\alpha \cdot \beta$$, $$(\beta, 2) = 1$$. Khi đó

$$2^{2^\alpha \cdot \beta} + 1 \;\vdots\; k \Rightarrow \left(2^\beta\right)^{2^{\alpha+1}} \equiv 1 \pmod{p}.$$

Gọi $$d = \operatorname{ord}_p(2^\beta)$$ thì $$d = 2^{\alpha+1}$$ (vì $$\left(2^\beta\right)^{2^\alpha} \equiv -1 \pmod{p}$$). Mặt khác theo định lý Fermat thì

$$2^{p-1} \equiv 1 \pmod{p}.$$

Theo định nghĩa của cấp thì

$$p - 1 \;\vdots\; 2^{\alpha+1} \Rightarrow p \equiv 1 \pmod{2^{\alpha+1}}.$$

Vì mọi ước nguyên tố $$p$$ của $$k$$ đều đồng dư $$1 \pmod{2^{\alpha+1}}$$ nên suy ra

$$k \equiv 1 \pmod{2^{\alpha+1}} \Rightarrow k - 1 \;\vdots\; 2^{\alpha+1} \Rightarrow 2^\alpha \cdot \beta \;\vdots\; 2^{\alpha+1} \Rightarrow \beta \;\vdots\; 2$$

(vô lý). Vậy ta có kết luận của bài toán.

Nếu như định lý Fermat nhỏ thường hay được sử dụng trong các tình huống xuất hiện đồng dư lũy thừa và thường được sử dụng cùng với khái niệm cấp thì định lý Euler lại được sử dụng khá thường xuyên trong những bài toán liên quan đến xây dựng một dãy số thỏa mãn tính chất chia hết, nguyên tố cùng nhau,... Trong tình huống đó, chúng ta thường hay viết số nguyên dương $$n$$ ở dạng chuẩn tắc $$n = 2^k \cdot l$$, với $$(l, 2) = 1$$, rồi dùng định lý Euler thiết lập quan hệ chia hết theo modulo $$2^k$$ và theo modulo $$l$$. Hoặc trong trường hợp cần xây dựng một dãy số bằng quy nạp, chúng ta cần phải đến định lý Euler để đảm bảo được quan hệ chia hết. Các bài toán dưới đây minh họa cho ý tưởng này.

**Ví dụ 6.** *Cho dãy số $$(a_n)$$ được xác định bởi*

$$a_1 = a, \quad a_{n+1} = 2^{a_n}, \forall n = 1, 2, \dots$$

*Chứng minh rằng với mọi số nguyên dương $$m$$ mà $$m \le n$$ thì $$a_n \equiv a_{n-1} \pmod{m}$$.*

*Chứng minh.* Ta chứng minh bài toán bằng quy nạp theo $$n$$. Với $$n = 2$$, dễ kiểm tra thấy bài toán đúng. Giả sử bài toán đúng với mọi số nguyên dương $$k : k < n$$. Ta sẽ phải chứng minh $$a_n \equiv a_{n-1} \pmod{m}, \forall m \le n$$ nghĩa là

$$2^{a_{n-1}} \equiv 2^{a_{n-2}} \pmod{m}, \forall m \le n.$$

Viết $$m$$ dưới dạng chính tắc $$m = 2^s(2r + 1)$$, với $$r, s$$ là các số nguyên không âm. Khi đó, theo định lý Euler, ta có

$$2^{\varphi(2r+1)} \equiv 1 \pmod{2r + 1}.$$

Do $$\varphi(2r + 1) \le 2r + 1 \le m \le n$$, nên theo giả thiết quy nạp, ta có

$$a_{n-1} \equiv a_{n-2} \pmod{\varphi(2r + 1)}$$

suy ra

$$2^{a_{n-1}} \equiv 2^{a_{n-2}} \pmod{2r + 1}.$$

Với $$n \ge 4$$, dễ thấy $$n \le a_{n-2}$$ và $$2^s \le m \le n \le a_{n-2}$$ nên

$$2^s \mid 2^{a_{n-1}}, \quad 2^s \mid 2^{a_{n-2}} \Rightarrow 2^{a_{n-1}} \equiv 2^{a_{n-2}} \pmod{2^s}.$$

Nhưng $$(2r + 1, 2^s) = 1$$ nên $$2^{a_{n-1}} \equiv 2^{a_{n-2}} \pmod{m}$$. Bài toán được chứng minh.

**Ví dụ 7.** *Chứng minh rằng dãy số $$2^n - 3$$ ($$n > 1$$) chứa một dãy con vô hạn gồm các số đôi một nguyên tố cùng nhau.*

*Chứng minh.* Ta xây dựng dãy con có tính chất yêu cầu bằng quy nạp. Giả sử ta đã xây dựng được dãy các số

$$a_1 = 2^{n_1} - 3, a_2 = 2^{n_2} - 3, \dots, a_k = 2^{n_k} - 3,$$

ở đó $$2 = n_1 < n_2 < \dots < n_k$$ mà các phần tử đó đôi một nguyên tố cùng nhau. Ta sẽ xây dựng $$a_{k+1} = 2^{n_{k+1}} - 3$$ như sau: Đặt $$s = a_1 a_2 \dots a_k$$ ta có $$s$$ là số lẻ (do các số $$a_1, a_2, \dots, a_k$$ lẻ) nên theo định lý Euler ta có

$$s \mid 2^{\varphi(s)} - 1,$$

suy ra

$$2^{\varphi(s)} - 1 = qs, \quad q \in \mathbb{N}.$$

Khi đó, ta có $$2^{\varphi(s)+2} - 3 = 4qs - 1$$ là số nguyên tố cùng nhau với $$s$$ (và do đó nguyên tố cùng nhau với tất cả các số $$a_1, a_2, \dots, a_k$$, nên ta có thể chọn

$$n_{k+1} = \varphi(s) + 2.$$

Rõ ràng $$n_{k+1} > n_k$$ và dãy số $$a_1, a_2, \dots, a_k, a_{k+1}$$ đôi một nguyên tố cùng nhau.

Ý tưởng sử dụng trong cách chứng minh định lý Wilson, nếu chúng ta quan sát kỹ, là ghép cặp. Như vậy, một kỹ năng hay dùng để vận dụng thành công định lý Wilson là ghép cặp hợp lý, cụ thể hơn là ghép cặp đồng dư $$1$$ theo modulo $$n$$.

**Ví dụ 8.** *Cho $$p$$ là số nguyên tố lẻ. Chứng minh rằng*

$$1^2 \cdot 3^2 \cdots (p - 2)^2 \equiv (-1)^{\frac{p+1}{2}} \pmod{p}.$$

*Giải.* Ta có

$$\begin{aligned}
1^2 &\equiv -1 \cdot (p - 1) \pmod{p} \\
3^2 &\equiv -3 \cdot (p - 3) \pmod{p} \\
5^2 &\equiv -5 \cdot (p - 5) \pmod{p} \\
&\dots \\
(p - 2)^2 &\equiv -(p - 2) \cdot 2 \pmod{p}.
\end{aligned}$$

Nhân các đồng dư lại, kết hợp định lý Wilson, ta được

$$1^2 \cdot 3^2 \cdot 5^2 \cdots (p - 2)^2 \equiv (-1)^{\frac{p-1}{2}} (p - 1)! \equiv (-1)^{\frac{p+1}{2}} \pmod{p}.$$

Ý còn lại được chứng minh tương tự.

**Ví dụ 9.** *Cho $$p = 2q + 1$$ là số nguyên tố lẻ ($$q$$ là số nguyên dương). Chứng minh rằng $$(q!)^2 + (-1)^q \;\vdots\; p$$.*

*Giải.* Theo định lý Wilson thì

$$(p - 1)! \equiv -1 \pmod{p} \Rightarrow (2q)! \equiv -1 \pmod{p}. \quad (6)$$

Mặt khác

$$(2q)! = q! \prod_{k=1}^q (q + k).$$

Mặt khác, với mỗi $$k = 1, 2, \dots, q$$ thì

$$p - (q + k) = q + 1 - k \Rightarrow q + k \equiv -(q + 1 - k) \pmod{p}.$$

Do đó

$$\prod_{k=1}^q (q + k) \equiv (-1)^q \prod_{k=1}^q (q + 1 - k) = (-1)^q q! \pmod{p}.$$

Vậy

$$(2q)! = q! \prod_{k=1}^q (q + k) \equiv q!(-1)^q \cdot q! \pmod{p} = (-1)^q (q!)^2 \pmod{p}. \quad (7)$$

Từ $$(6)$$ và $$(7)$$ suy ra

$$\begin{aligned}
(-1)^q (q!)^2 &\equiv -1 \pmod{p} \\
\Rightarrow (-1)^{2q} \cdot (q!)^2 &\equiv -1 \cdot (-1)^q \pmod{p} \\
\Rightarrow (q!)^2 &\equiv -(-1)^q \pmod{p} \\
\Rightarrow (q!)^2 + (-1)^q &\equiv 0 \pmod{p}.
\end{aligned}$$

Bài toán được chứng minh.

Cuối cùng, như ta đã thấy trong chứng minh cả ba định lý Fermat, Euler, Wilson ta đều sử dụng tính chất cơ bản của hệ thặng dư đầy đủ. Ngược lại, nhờ các định lý này, ta cũng thu được nhiều dãy thặng dư đầy đủ theo modulo $$p$$, là cơ sở giải quyết cho nhiều bài toán.

**Ví dụ 10.** *Cho $$p$$ là số nguyên tố và $$n$$ là số nguyên dương, $$(n, p - 1) = 1$$. Khi đó $$\{1^n, 2^n, \dots, (p - 1)^n\}$$ lập thành một hệ thặng dư thu gọn theo modulo $$p$$.*

*Giải.* Thật vậy, giả sử $$a^n \equiv b^n \pmod{p}$$ với $$a, b \in \{1, 2, \dots, p - 1\}$$. Ta hoàn toàn giả sử được $$(a, b) = 1$$ (do $$p$$ không chia hết $$a, b$$). Lại theo định lý Fermat thì $$a^{p-1} \equiv b^{p-1} \pmod{p}$$. Do đó $$a^{(n, p-1)} \equiv b^{(n, p-1)} \pmod{p}$$, nhưng $$(n, p - 1) = 1$$ nên $$a \equiv b \pmod{p}$$. Vì $$a, b$$ đều nhỏ hơn $$p$$ nên $$a = b$$. Bài toán được chứng minh.

### 7. Bài tập luyện tập

Để kết thúc, tác giả mời bạn đọc thử sức với các bài toán sau.

**Bài 1.** Chứng minh rằng với mọi số nguyên dương $$n$$ lẻ thì $$n \mid 2^{n!} - 1$$.

**Bài 2.** Cho $$p$$ là số nguyên tố. Chứng minh rằng số $$2^p - 1$$ chỉ có ước nguyên tố dạng $$2pk + 1$$.

**Bài 3.** Chứng minh rằng với mọi số nguyên $$a \ge 3$$, tồn tại vô hạn số nguyên dương $$n$$ sao cho $$n \mid a^n - 1$$.

**Bài 4.** Cho $$n > 1$$ và $$a$$ là số nguyên dương thỏa mãn $$n \mid a^n + 1$$. Chứng minh rằng $$(a + 1, n) > 1$$.

**Bài 5.** Cho $$n > 1$$ là số nguyên dương lẻ, đặt $$S$$ là tập hợp các số nguyên $$x \in \{1, 2, \dots, n\}$$ sao cho $$(x, n) = (x + 1, n) = 1$$. Chứng minh $$\prod_{x \in S} x \equiv 1 \pmod{n}$$.

**Bài 6.** Chứng minh rằng với mọi số nguyên dương $$m, n$$, luôn tồn tại số nguyên dương $$k$$ sao cho $$2^k - m$$ có ít nhất $$n$$ ước nguyên tố phân biệt.

### Tài liệu tham khảo

1. Titu Andreescu, Gabriel Dospinescu, Oleg Mushkarov, *Number theory – Concepts and Problems*, XYZ Press, 2017.
2. George E. Andrews, *Number theory*, W.B. Saunders Company, 1971.

---

[^1]: Trường THPT chuyên Quang Trung, Bình Phước.
