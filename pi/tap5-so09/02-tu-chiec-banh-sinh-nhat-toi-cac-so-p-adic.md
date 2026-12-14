---
layout: pi_article
issue_slug: "tap5-so09"
volume: 5
issue: "9"
year: 2021
slug: "tu-chiec-banh-sinh-nhat-toi-cac-so-p-adic"
section: "Đường vào Toán học"
title: "Từ chiếc bánh sinh nhật tới các số p-adic"
author: "Nguyễn Chu Gia Vượng"
pages: "8-15"
lang: vi
permalink: /pi/tap5-so09/tu-chiec-banh-sinh-nhat-toi-cac-so-p-adic/
---

*Nguyễn Chu Gia Vượng* (Viện Toán học)

## 1. Giới thiệu bài toán

Trong một bữa tiệc sinh nhật, bạn được tặng một chiếc bánh sinh nhật hình vuông và bạn muốn chia đều chiếc bánh cho tất cả mọi người khách thì việc đó chắc hẳn không có gì khó khăn. Thế nhưng, nếu bạn muốn rằng mỗi phần bánh đều có hình **tam giác** thì liệu có phải lúc nào cũng chia được hay không?

Ta hãy phát biểu lại bài toán dưới ngôn ngữ toán học.

**Câu hỏi:** *Cho trước một số nguyên dương $$n$$, liệu có thể cắt một mảnh bìa hình vuông thành $$n$$ tam giác có diện tích bằng nhau hay không?*

Với phát biểu như trên, có vẻ như đây là một bài toán cổ điển. Có lẽ đa số bạn đọc hình dung là câu hỏi này hẳn đã được nghiên cứu và giải quyết từ thời Euclid. Thế nhưng, khi Fred Richman và John Thomas phổ biến bài toán này vào những năm 60 của thế kỷ trước thì thật bất ngờ là không một ai biết câu trả lời tổng quát!

Để có một ý tưởng rõ nét hơn, chúng ta hãy bắt đầu bằng cách khảo sát bài toán với một số giá trị đặc biệt của $$n$$.

Với $$n = 2$$, câu hỏi trở thành: Có thể cắt một mảnh bìa hình vuông thành $$2$$ tam giác có diện tích bằng nhau hay không? Bạn đọc sẽ nhanh chóng tìm ra câu trả lời là: **Có thể!**

Bây giờ, ta hãy xét trường hợp $$n = 3$$: Có thể cắt một mảnh bìa hình vuông thành $$3$$ tam giác có diện tích bằng nhau hay không? Câu trả lời là **Không thể!** Bạn đọc hãy thử chứng minh điều này!

Xét trường hợp $$n = 4$$. Một lần nữa, bạn đọc có thể nhanh chóng tìm ra câu trả lời: **Có thể!**

Tuy nhiên, với $$n = 6$$ thì câu trả lời (xem Hình 4 bên dưới) một lần nữa là: **Có thể!**

![Các cách chia hình vuông thành 2, 4, 6 và số chẵn tam giác bằng nhau](/public/pi/tap5-so09/figures/fig01-chia-hinh-vuong.svg)

*Hình 2–5. Chia một hình vuông thành 2, 4, 6 và một số chẵn tam giác có diện tích bằng nhau.*

Thậm chí, với một chút suy nghĩ, ta nhận thấy rằng phương pháp tương tự với $$n = 6$$ cho ta khẳng định tổng quát:

*Với mọi số nguyên dương chẵn $$n$$, luôn có thể chia một hình vuông thành $$n$$ tam giác có diện tích bằng nhau.*

Ta hãy tiếp tục xét các trường hợp tiếp theo nhé. Ta nhắc lại câu hỏi với $$n = 5$$: Có thể cắt một mảnh bìa hình vuông thành $$5$$ tam giác có diện tích bằng nhau hay không? Bây giờ, việc xác định được câu trả lời là điều không hề dễ dàng.

Tuy nhiên với $$n$$ lẻ, có vẻ như bài toán là không đơn giản chút nào. Và có cơ sở để tin rằng câu trả lời là: **Không thể!** Cuối cùng, vào năm 1970, nhà toán học Paul Monsky, đã xác thực điều đó và đưa ra lời giải trọn vẹn cho bài toán ban đầu như sau:

**Định lý (Monsky).** *Với **mọi số nguyên dương lẻ** $$n$$, không thể chia một hình vuông thành $$n$$ tam giác có diện tích bằng nhau.*

Chứng minh kỳ diệu của Monsky được làm nên từ hai nguyên liệu chính, đến từ hai lĩnh vực khác nhau của toán học: giá trị tuyệt đối $$2$$–adic trên trường các số thực, một khái niệm đến từ số học, mà sự tồn tại của nó được đảm bảo bởi Tiên đề Chọn *(bạn đọc quan tâm đến Tiên đề Chọn có thể tìm đọc Một điều điên rồ toán học, Pi số 7–8/2021)*, và một kết quả trong tổ hợp được biết đến dưới tên gọi *bổ đề Sperner*. Đặc biệt là, cho đến nay, sau 50 năm, không một chứng minh nào khác được tìm thấy!

## 2. Giá trị tuyệt đối $$p$$–adic

Các độc giả của tạp chí Pi chắc hẳn đã quen thuộc với khái niệm **giá trị tuyệt đối**. Nhắc lại rằng, giá trị tuyệt đối của một số thực $$x$$, ký hiệu là $$\lvert x\rvert$$ được định nghĩa như sau:

$$\lvert x\rvert = \begin{cases} x & \text{nếu } x \ge 0, \\ -x & \text{nếu } x < 0. \end{cases}$$

Các tính chất đặc trưng của giá trị tuyệt đối là:

$$i)\; \lvert x\rvert \ge 0 \text{ và } \lvert x\rvert = 0 \text{ khi và chỉ khi } x = 0,$$

$$ii)\; \lvert xy\rvert = \lvert x\rvert \lvert y\rvert,$$

$$iii)\; \lvert x + y\rvert \le \lvert x\rvert + \lvert y\rvert.$$

Tính chất $$iii)$$ thường được biết đến dưới tên gọi *bất đẳng thức tam giác* do sự tương đồng của nó với tính chất hình học cơ bản sau: trong một tam giác, độ dài của một cạnh nhỏ hơn tổng độ dài của hai cạnh còn lại.

Vào khoảng đầu thế kỷ 20, Ostrowski, nhà toán học người Đức và Thụy Sỹ gốc Ucraina, đã phát hiện ra rằng ngoài giá trị tuyệt đối đã định nghĩa ở trên, còn có các hàm số khác, định nghĩa trên tập các số hữu tỷ và lấy giá trị trên tập các số thực không âm, cũng thỏa mãn các tính chất $$i)$$, $$ii)$$, $$iii)$$ trên đây.

**Giá trị tuyệt đối $$p$$–adic.** Trước hết, ta hãy cố định một số nguyên tố $$p$$, (bạn đọc có thể lấy $$p = 2$$ chẳng hạn). Khi đó mọi số hữu tỷ $$x \neq 0$$ đều có thể viết được một cách duy nhất dưới dạng

$$x = p^k \frac{a}{b},$$

trong đó $$a, b$$ là các số nguyên khác $$0$$ không chia hết cho $$p$$, $$b > 0$$ và $$k$$ là một số nguyên. Ta định nghĩa giá trị tuyệt đối $$p$$–adic của $$x$$ bằng công thức

$$\lvert x\rvert_p = p^{-k}.$$

Với $$x = 0$$, ta đặt $$\lvert 0\rvert_p = 0$$. Chẳng hạn, với $$p = 2$$ và $$x = \frac{28}{15}$$, ta có $$x = 2^2 \frac{7}{15}$$, vì thế $$\lvert \frac{28}{15}\rvert_2 = 2^{-2} = \frac{1}{4}$$.

Chúng ta hãy kiểm tra rằng hàm số $$\lvert \cdot \rvert_p : \mathbb{Q} \to \mathbb{R}_{\ge 0}$$ định nghĩa như trên có các tính chất $$i)$$, $$ii)$$, $$iii)$$. Các tính chất $$i)$$ và $$ii)$$ là hiển nhiên. Đối với tính chất $$iii)$$, ta hãy chỉ ra rằng $$\lvert \cdot \rvert_p$$ thỏa mãn một điều kiện mạnh hơn sau đây, được gọi là *bất đẳng thức siêu khoảng cách*,

$$iii')\; \lvert x + y\rvert_p \le \max\{\lvert x\rvert_p, \lvert y\rvert_p\}.$$

Thật vậy, giả sử $$x \neq 0, y \neq 0$$ và biểu diễn chúng dưới dạng $$x = p^k \frac{a}{b}, y = p^m \frac{c}{d}$$ ($$a, b, c, d$$ là các số nguyên không chia hết cho $$p$$ với $$b, d$$ dương và $$k, m$$ là các số nguyên). Giả sử $$k \ge m$$. Như vậy, $$\lvert x\rvert_p = p^{-k} \le \lvert y\rvert_p = p^{-m}$$. Suy ra

$$\begin{aligned}
\lvert x + y\rvert_p &= \left\lvert p^k \frac{a}{b} + p^m \frac{c}{d}\right\rvert_p = \left\lvert p^m \left(p^{k-m}\frac{a}{b} + \frac{c}{d}\right)\right\rvert_p \\
&= p^{-m}\left\lvert \frac{p^{k-m}ad + bc}{bd}\right\rvert_p \le p^{-m} \\
&= \max\{\lvert x\rvert_p, \lvert y\rvert_p\},
\end{aligned}$$

do mẫu số $$bd$$ nguyên tố cùng nhau với $$p$$ còn số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của tử số $$p^{k-m}ad + bc$$ lớn hơn hoặc bằng $$0$$.

Trong chứng minh định lý Monsky chúng ta cần dùng một **mở rộng** giá trị tuyệt đối $$p$$–adic lên toàn bộ đường thẳng thực. Ta có khẳng định sau: tồn tại một hàm số $$\lvert \cdot \rvert_p : \mathbb{R} \to \mathbb{R}_{\ge 0}$$ sao cho với mọi số hữu tỷ $$r = p^k \frac{a}{b}$$, với $$a, b, k \in \mathbb{Z}, a, b$$ không chia hết cho $$p$$ thì $$\lvert r\rvert_p = p^{-k}$$ và với mọi $$x, y \in \mathbb{R}$$, ta có

$$i)\; \lvert x\rvert_p = 0 \text{ khi và chỉ khi } x = 0,$$

$$ii)\; \lvert xy\rvert_p = \lvert x\rvert_p \lvert y\rvert_p,$$

$$iii')\; \lvert x + y\rvert_p \le \max\{\lvert x\rvert_p, \lvert y\rvert_p\}.$$

Khẳng định trên có vẻ tự nhiên và hợp lý về mặt trực giác, tuy nhiên chứng minh của nó không hề đơn giản mà phải sử dụng nhiều kiến thức toán học cao cấp bao gồm cả Tiên đề Chọn! Một phác thảo các bước chứng minh được trình bày ở cuối bài báo dành cho những bạn đọc quan tâm.

Tính chất siêu khoảng cách của giá trị tuyệt đối $$p$$–adic dẫn đến một tính chất lạ lùng sau: nếu $$\lvert x\rvert_p \neq \lvert y\rvert_p$$ thì

$$\lvert x + y\rvert_p = \max\{\lvert x\rvert_p, \lvert y\rvert_p\} \qquad (*)$$

Thật vậy, giả sử $$\lvert x\rvert_p > \lvert y\rvert_p$$. Trước hết, theo tính chất siêu khoảng cách, ta có $$\lvert x + y\rvert_p \le \max\{\lvert x\rvert_p, \lvert y\rvert_p\} = \lvert x\rvert_p$$. Mặt khác, cũng vẫn theo bất đẳng thức siêu khoảng cách, ta có

$$\lvert x\rvert_p = \lvert (x + y) - y\rvert_p \le \max\{\lvert x + y\rvert_p, \lvert y\rvert_p\},$$

do đó $$\lvert x\rvert_p \le \lvert x + y\rvert_p$$ (do $$\lvert y\rvert_p < \lvert x\rvert_p$$). Từ đó ta có đẳng thức $$(*)$$.

**Nhận xét:** Đẳng thức $$(*)$$ nói rằng trong ba số $$\lvert x\rvert_p, \lvert y\rvert_p, \lvert x + y\rvert_p$$ luôn có hai số bằng nhau. Điều này có thể phát biểu như một tính chất hình học kỳ lạ: *trong không gian có siêu khoảng cách, mọi tam giác là cân.*

## 3. Chứng minh ba màu của Monsky

Trong phần này, ta sẽ sử dụng giá trị tuyệt đối $$2$$–adic. Nói cách khác, ta sẽ sử dụng các giá trị tuyệt đối $$p$$–adic cho số nguyên tố $$p = 2$$. Trước hết, ta dựa vào giá trị tuyệt đối $$2$$–adic để tô màu mỗi điểm của mặt phẳng $$\mathbb{R}^2$$ bởi một trong ba màu xanh, đỏ, vàng như sau:

$$\text{Điểm có tọa độ } (x, y) \text{ được tô màu } \begin{cases} \text{xanh} & \text{nếu } \lvert x\rvert_2 \ge \lvert y\rvert_2,\; \lvert x\rvert_2 \ge 1, \\ \text{đỏ} & \text{nếu } \lvert x\rvert_2 < \lvert y\rvert_2,\; \lvert y\rvert_2 \ge 1, \\ \text{vàng} & \text{nếu } \lvert x\rvert_2 < 1,\; \lvert y\rvert_2 < 1. \end{cases}$$

Tất nhiên, rất khó để hình dung màu sắc của toàn bộ mặt phẳng. Tuy nhiên, việc xác định màu sắc của một điểm có tọa độ là các số hữu tỷ là khá dễ dàng. Hình vẽ sau đây mô tả các điểm có tọa độ $$(x, y)$$, với $$x, y$$ là các số hữu tỷ có dạng $$\frac{p}{q}$$, $$0 \le p, q \le 6$$:

![Hình 7. Màu của các điểm có tọa độ hữu tỷ p/q](/public/pi/tap5-so09/figures/fig02-to-mau-p-adic.svg)

*Hình 7. Màu của các điểm có tọa độ $$(x, y)$$ với $$x, y$$ là các số hữu tỷ có dạng $$\frac{p}{q}, 0 \le p, q \le 6$$.*

Mặt phẳng ba màu của chúng ta, tương tự như giá trị tuyệt đối $$2$$–adic, chứa đựng một số tính chất bất ngờ. Chẳng hạn,

**Tính chất 1.** *Giả sử các điểm $$A, B, C$$ của mặt phẳng có màu phân biệt. Thế thì*

$$\lvert S_{ABC}\rvert_2 > 1,$$

*trong đó $$S_{ABC}$$ ký hiệu diện tích của tam giác $$ABC$$.*

Lưu ý rằng Tính chất 1 không khẳng định rằng diện tích tam giác $$ABC$$ là một số thực dương lớn hơn $$1$$ mà nó nói rằng giá trị tuyệt đối $$2$$–adic của nó là lớn hơn $$1$$.

Không giảm tổng quát, giả sử $$A, B, C$$ tương ứng có màu xanh, đỏ, vàng. Theo định nghĩa, gốc tọa độ $$O(0, 0)$$ có màu vàng. Tịnh tiến $$A, B, C$$ theo vectơ $$\overrightarrow{CO}$$ ta nhận được các điểm $$A', B', O$$ với các tọa độ $$(x'_a, y'_a), (x'_b, y'_b), (0, 0)$$. Để ý rằng $$x'_a = x_a - x_c$$, $$y'_a = y_a - y_c$$ và $$\lvert x_c\rvert_2 < 1, \lvert y_c\rvert_2 < 1$$ nên

$$\begin{aligned}
\lvert x'_a\rvert_2 &= \lvert x_a - x_c\rvert_2 = \lvert x_a\rvert_2, \\
\lvert y'_a\rvert_2 &= \lvert y_a - y_c\rvert_2 = \lvert y_a\rvert_2.
\end{aligned}$$

Suy ra $$A'$$ có màu xanh. Tương tự, ta suy ra $$B'$$ có màu đỏ. Vì $$A', B', O$$ tương ứng là các tịnh tiến của $$A, B, C$$ nên ta chỉ cần chỉ ra $$\lvert S_{A'B'O}\rvert_2 (= \lvert S_{ABC}\rvert_2) > 1$$. Nhắc lại rằng diện tích của tam giác $$A'B'O$$ được cho bởi công thức:

$$S_{A'B'O} = \frac{1}{2}\begin{vmatrix} x'_a & y'_a \\ x'_b & y'_b \end{vmatrix} = \frac{x'_a y'_b - x'_b y'_a}{2}.$$

Mà theo giả thiết $$\lvert x'_a\rvert_2 \ge \lvert y'_a\rvert_2$$, $$\lvert y'_b\rvert_2 > \lvert x'_b\rvert_2$$, do đó

$$\lvert S_{A'B'O}\rvert_2 = \left\lvert \frac{1}{2}\right\rvert_2 \lvert x'_a y'_b - x'_b y'_a\rvert_2 = 2\lvert x'_a y'_b\rvert_2 = 2\lvert x'_a\rvert_2 \lvert y'_b\rvert_2 \ge 2.$$

Như vậy, Tính chất 1 được chứng minh.

**Tính chất 2** (Tính hai màu của các đường thẳng). *Mọi đường thẳng có tối đa 2 màu.*

Thật vậy, nếu có một đường thẳng mà trên đó có $$3$$ điểm $$A, B, C$$ có màu khác nhau thì $$S_{ABC} = 0$$, mâu thuẫn với Tính chất 1.

Để cho gọn, ta gọi một tam giác mà các đỉnh của nó có màu đôi một phân biệt là *tam giác ba màu*. Tính chất sau đây được biết đến dưới tên gọi *bổ đề Sperner*. Ký hiệu $$MNPQ$$ là hình vuông đơn vị với các đỉnh có tọa độ $$M(0, 0), N(1, 0), P(1, 1), Q(0, 1)$$.

**Tính chất 3.** *Giả sử hình vuông đơn vị $$MNPQ$$ được phân chia thành một số hữu hạn các tam giác. Khi đó, số các tam giác ba màu là một số lẻ.*

Xét các đoạn thẳng được tạo ra bởi cách phân chia hình vuông $$MNPQ$$ thành các tam giác. Ta gọi một đoạn thẳng là đoạn thẳng *vàng–xanh* nếu một đầu mút có màu vàng còn một đầu mút có màu xanh.

Trước tiên, ta có quan sát sau:

*Giả sử đoạn thẳng $$AB$$ được chia thành một số đoạn thẳng. Thế thì trong số các đoạn thẳng này, số các đoạn thẳng vàng–xanh là lẻ hay chẵn tùy thuộc vào việc $$AB$$ là một đoạn vàng–xanh hay không.*

![Số đoạn vàng-xanh trên đoạn thẳng AB](/public/pi/tap5-so09/figures/fig03-doan-vang-xanh.svg)

Ta hãy chứng minh sự kiện nêu trên. Trước hết, nếu trên đường thẳng $$AB$$ chứa một điểm màu đỏ thì rõ ràng nó không thể đồng thời chứa các điểm vàng và xanh nữa theo tính chất 2 màu của đường thẳng (Tính chất 2), trong trường hợp này trong số các đoạn thẳng được chia ra từ $$AB$$, số đoạn vàng–xanh bằng $$0$$. Bây giờ, ta giả sử đường thẳng $$AB$$ chỉ gồm có toàn các điểm màu vàng hoặc xanh. Giả sử $$AB$$ được chia thành $$n$$ đoạn gồm $$A_0A_1, \dots, A_{n-1}A_n$$, ($$A_0 = A, A_n = B$$) và mỗi điểm $$A_0, A_1, \dots, A_n$$ có màu vàng hoặc xanh. Rõ ràng khi ta đi từ $$A_0 = A$$ tới $$A_n = B$$, tính chẵn lẻ của các lần đổi màu (vàng–xanh hay xanh–vàng) là lẻ hay chẵn chỉ phụ thuộc vào việc các đầu mút $$A, B$$ khác màu hay cùng màu. Do mỗi lần đổi màu tương ứng với một đoạn $$A_iA_{i+1}$$ là vàng–xanh hay xanh–vàng nên ta có điều cần chứng minh.

Dựa vào quan sát trên đây, ta hãy chứng minh Tính chất 3. Giả sử hình vuông $$MNPQ$$ được phân chia thành một số hữu hạn các tam giác.

![Phân chia hình vuông MNPQ thành các tam giác (Bổ đề Sperner)](/public/pi/tap5-so09/figures/fig04-sperner-tam-giac.svg)

Ta sẽ đếm số các đoạn thẳng vàng–xanh xuất hiện trên biên của tất cả các tam giác $$ABC$$ trong phân chia của hình vuông $$MNPQ$$ theo hai cách. Cách thứ nhất cho ta tổng sau đây:

$$\sigma = \sum_{\triangle ABC} f(ABC),$$

trong đó với mỗi tam giác $$ABC$$, ký hiệu $$f(ABC)$$ là số các đoạn thẳng vàng–xanh xuất hiện trên biên của nó.

Trước hết, từ quan sát ở trên, ta suy ra, với mỗi tam giác $$ABC$$,

$$f(ABC) \equiv \begin{cases} 1 \pmod 2, & \text{nếu } ABC \text{ là tam giác ba màu}, \\ 0 \pmod 2, & \text{nếu không phải}. \end{cases}$$

Từ đó suy ra $$\sigma$$ có cùng tính chẵn lẻ với số các tam giác ba màu.

Mặt khác, nếu ta đếm theo từng đoạn thẳng vàng–xanh thì mỗi đoạn nằm bên trong hình vuông $$MNPQ$$ được đếm 2 lần (vì nó nằm trên cạnh của hai tam giác) còn mỗi đoạn nằm trên biên hình vuông $$MNPQ$$ được đếm 1 lần (vì nó nằm trên cạnh của đúng một tam giác). Do đó $$\sigma$$ có cùng tính chẵn lẻ với số các đoạn thẳng vàng–xanh nằm trên biên của hình vuông $$MNPQ$$.

Bây giờ, cũng áp dụng quan sát ở trên cho mỗi cạnh của hình vuông $$MNPQ$$ cho thấy số các đoạn thẳng vàng–xanh nằm trên biên của hình vuông là một số lẻ. Từ đó suy ra số các tam giác ba màu là một số lẻ. Như vậy, Tính chất 3 được chứng minh.

Với các tính chất 1, 2 và 3 của mặt phẳng ba màu, chúng ta đã sẵn sàng cho lời giải bài toán ban đầu của Monsky.

*Chứng minh định lý Monsky.* Ta có thể giả thiết mảnh bìa hình vuông là hình vuông đơn vị $$MNPQ$$ với các tọa độ các đỉnh là $$M(0, 0), N(1, 0), P(1, 1), Q(0, 1)$$. Giả sử $$MNPQ$$ có thể được chia thành một số lẻ các tam giác có diện tích bằng nhau. Ký hiệu các tam giác là $$T_1, T_2, \dots, T_{2n+1}$$. Như vậy, diện tích của mỗi hình tam giác $$T_i$$ bằng $$\frac{1}{2n+1}$$. Suy ra giá trị tuyệt đối $$2$$–adic của diện tích mỗi hình tam giác là

$$\lvert S_{T_i}\rvert_2 = \left\lvert \frac{1}{2n+1}\right\rvert_2 = 1.$$

Tô màu các điểm của mặt phẳng bằng các màu xanh, đỏ, vàng như đã trình bày ở trên. Khi đó Tính chất 3 cho thấy có một tam giác $$T_k$$ ($$1 \le k \le 2n+1$$) nào đó có các đỉnh có màu khác nhau. Mà theo Tính chất 1 thì với một tam giác như vậy, ta có

$$\lvert S_{T_k}\rvert_2 > 1,$$

mâu thuẫn.

**Một câu hỏi mở.** Một lời giải, dù tuyệt vời đến đâu, thường không đóng lại một vấn đề toán học. Trong trường hợp này cũng vậy. Sau đây là một thử thách cho bạn đọc quan tâm. Với một số nguyên dương $$n$$ và một cách phân chia hình vuông đơn vị thành $$n$$ tam giác có diện tích tương ứng là $$s_1, s_2, \dots, s_n$$, đặt

$$\Delta = \min_{1 \le i < j \le n} \lvert s_i - s_j\rvert.$$

Gọi $$f(n)$$ là giá trị nhỏ nhất có thể của $$\Delta$$ (chính xác là cận dưới), lấy trên tập hợp tất cả các cách chia hình vuông đơn vị thành $$n$$ tam giác. Ta đã thấy rằng $$f(n) = 0$$ nếu $$n$$ là chẵn. Câu hỏi đặt ra bây giờ là **xác định giá trị của $$f(n)$$** hay đưa ra các ước lượng (chặn trên và chặn dưới) của nó.

## Các bước chứng minh sự mở rộng của giá trị tuyệt đối $$p$$–adic lên trường thực

*a)* Ký hiệu $$\mathbb{Q}_p$$ là trường các số hữu tỷ $$p$$–adic, đây là một sự mở rộng của trường số hữu tỷ $$\mathbb{Q}$$. Mở rộng giá trị tuyệt đối $$p$$–adic lên $$\mathbb{Q}_p$$.

*b)* Mở rộng giá trị tuyệt đối $$p$$–adic lên bao đóng đại số $$\overline{\mathbb{Q}}_p$$ của $$\mathbb{Q}_p$$. Lưu ý rằng $$\overline{\mathbb{Q}}_p$$ với khoảng cách cho bởi giá trị tuyệt đối $$p$$–adic trên đó không phải là không gian đầy đủ, ta ký hiệu $$\mathbb{C}_p$$ là đầy đủ hóa của không gian này. Một kết quả cổ điển nói rằng $$\mathbb{C}_p$$ là trường đóng đại số.

*c)* Mở rộng giá trị tuyệt đối $$p$$–adic lên $$\mathbb{C}_p$$.

*d)* Chứng minh $$\mathbb{C}_p$$ đẳng cấu (như một trường) với trường số phức $$\mathbb{C}$$. Trong chứng minh này, ta không chỉ ra được một đẳng cấu tự nhiên mà phải chứng minh sự tồn tại của một đẳng cấu dựa vào Tiên đề Chọn.

*e)* Như vậy ta có thể mở rộng giá trị tuyệt đối $$p$$–adic lên trường số phức $$\mathbb{C}$$, bây giờ chỉ cần hạn chế xuống trường số thực $$\mathbb{R}$$, ta hoàn thành chứng minh.

## Tài liệu tham khảo

1. M. Aigner, G. Ziegler. *Proofs from The Book*. Springer–Verlag (2010).
2. F. Bruhat, S. Lal. *Lectures on Some Aspects of p–adic Analysis*. Vol. 27, Tata Institute of Fundamental Research, 1963.
3. J–P. Labbé, G. Rote, G. Ziegler. *Area Difference Bounds for Dissections of a Square into an Odd Number of Triangles*. Experimental Mathematics (2018).
4. P. Monsky. *On Dividing a Square into Triangles*. The American Mathematical Monthly. 77 (1970).
