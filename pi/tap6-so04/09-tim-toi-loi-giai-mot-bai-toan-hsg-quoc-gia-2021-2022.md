---
layout: pi_article
issue_slug: "tap6-so04"
section: "Học cùng Pi"
title: "Tìm tòi lời giải một bài toán tại kỳ thi chọn học sinh giỏi Quốc gia THPT năm học 2021-2022"
pages: "34-36"
lang: vi
permalink: /pi/tap6-so04/tim-toi-loi-giai-mot-bai-toan-hsg-quoc-gia-2021-2022/
---

**PHÙNG HỒ HẢI**[^1]

Bài viết này trao đổi với các bạn học sinh giỏi toán về cách tìm tòi lời giải một bài toán khó, thông qua bài toán số 5 tại Kỳ thi chọn Học sinh giỏi Quốc gia THPT năm học 2021 – 2022, môn Toán.

**Đề bài:** *Cho $$P(x)$$ và $$Q(x)$$ là hai đa thức khác hằng, có hệ số là các số nguyên không âm, trong đó các hệ số của $$P(x)$$ đều không vượt quá $$2021$$ và $$Q(x)$$ có ít nhất một hệ số lớn hơn $$2021$$. Giả sử $$P(2022) = Q(2022)$$ và $$P(x), Q(x)$$ có nghiệm chung hữu tỷ $$p/q \neq 0$$ ($$p, q \in \mathbb{Z}$$; $$p$$ và $$q$$ nguyên tố cùng nhau). Chứng minh rằng*

$$\lvert p\rvert + \lvert q\rvert n \le Q(n) - P(n)$$

*với mọi $$n = 1, 2, \dots, 2021$$.*

Để giải bài toán, trước tiên ta cần có cảm nhận về nó, cần hiểu giả thiết và kết luận. Hiểu giả thiết nghĩa là phân tích, đánh giá các điều kiện của bài toán. Hiểu kết luận nghĩa là hình dung được ý nghĩa của nó, thấy được điều gì có thể suy ra được kết luận đó hoặc điều gì có thể là điều kiện cần của kết luận đó.

Bắt đầu với giả thiết bài toán, ta cần mô tả hai đa thức. Ta thấy rằng không có giả thiết gì về bậc của hai đa thức trong bài toán và từ các điều kiện của bài toán ta cũng không suy ra ngay được tính chất gì đó đối với bậc. Từ đó ta phải giả thiết bậc của chúng là bất kỳ.

Mặt khác, con số $$2022$$ trong bài toán không thể hiện bất cứ bản chất nào, và ta có thể thay thế nó bằng bất kỳ số tự nhiên lớn hơn $$1$$. Tiếp theo, ta nhận xét $$p/q$$ phải là một số âm vì nó khác $$0$$ và hai đa thức $$P(x)$$ và $$Q(x)$$ khác hằng có các hệ số không âm. Như vậy hai đa thức $$P(x)$$ và $$Q(x)$$ có đồ thị giao nhau tại (ít nhất) hai điểm: điểm $$(p/q; 0)$$ và điểm $$(2022; A)$$, với $$A = P(2022) = Q(2022)$$.

Bài toán yêu cầu chứng minh

$$Q(n) - P(n) \ge \lvert p\rvert + \lvert q\rvert n,$$

với mọi $$n = 1, 2, \dots, 2021$$.

Tất nhiên, nếu không có lý do gì thì ta không thể có $$Q(n) > P(n)$$. Ở đây còn một điều kiện quan trọng, đó là *hệ số của $$P(x)$$ nằm trong tập $$\{1, 2, \dots, 2021\}$$ còn $$Q(x)$$ có ít nhất một hệ số lớn hơn $$2021$$*.

Ý nghĩa của Kết luận là gì? Tại sao ta có thể suy ra điều đó?

Chúng ta thấy rằng, với các giả thiết cho $$P(x)$$ thì các hệ số của nó chính là các chữ số trong khai triển theo cơ số $$2022$$ của số $$A$$. Như vậy $$P(x)$$ được xác định duy nhất bởi $$A$$. Trong khi đó $$Q(x)$$ là một đa thức khác, cũng thỏa mãn $$Q(2022) = A$$ và các hệ số không âm. Như vậy kết luận của bài toán thể hiện tính “tối ưu” của $$P(x)$$.

Làm thế nào để suy ra kết luận của bài toán? Trước tiên ta sẽ đơn giản hóa bài toán. Thay vì xét số $$2022$$, ta sẽ thay nó bằng $$2$$. Ta không chắc chắn là lời giải cho bài toán mới sẽ cho ta lời giải cho bài toán gốc. Nhưng ta chắc chắn lời giải bài toán mới sẽ cho ta gợi ý quan trọng.

> Nếu chưa nghĩ ra lời giải cho bài toán tổng quát, hãy bắt đầu với những trường hợp đặc biệt của nó.

Ta phát biểu bài toán mới như sau:

| | |
| :--- | :--- |
| **GT** | 1. $$P(x) = a_0 + a_1 x + \dots + a_m x^m$$, $$m > 0, a_i \in \{0, 1\}$$;<br>2. $$Q(x) = b_0 + b_1 x + \dots + b_l x^l$$, $$l > 0, b_i \in \mathbb{N}, \exists j : b_j \ge 2$$;<br>3. $$P(2) = Q(2) = A$$;<br>4. $$P(p/q) = 0, p/q \neq 0, (p, q) = 1$$. |
| **KL** | $$Q(1) - P(1) \ge \lvert p\rvert + \lvert q\rvert$$. |

Nhận xét rằng nghiệm hữu tỷ âm của $$P(x)$$ chỉ có thể là $$-1$$. Như vậy ta có thể sửa Giả thiết 4 và Kết luận thành:

| | |
| :--- | :--- |
| **GT** | 4. $$P(-1) = 0$$; |
| **KL** | $$Q(1) - P(1) \ge 2$$. |

Nói cách khác, tổng các hệ số của $$Q(x)$$ lớn hơn tổng các hệ số của $$P(x)$$, và lớn hơn ít nhất hai đơn vị.

Đến đây chúng ta thấy, bài toán này mang cả sắc thái đại số (đồ thị của hai đa thức giao nhau tại hai điểm, tính tối ưu của một trong hai đa thức) và sắc thái số học (hệ số nguyên, nghiệm là số hữu tỷ). Một trong những tính chất tiên quyết ta cần phải có là $$Q(1) \ge P(1)$$ (điều kiện cần cho kết luận của bài toán). Chúng ta có thể *phỏng đoán* rằng điều kiện đại số của bài toán sẽ suy ra $$Q(1) \ge P(1)$$ còn điều kiện số học sẽ suy ra điều phải chứng minh. Ta sẽ phát biểu phỏng đoán của mình dưới dạng một *bài toán phụ*.

> Bài toán phụ không suy ra bài toán chính, thậm chí nó có thể sai. Nhưng việc khảo sát nó có thể giúp chúng ta hiểu bài toán chính rõ hơn.

Ta đặt một bài toán phụ như sau:

| | |
| :--- | :--- |
| **GT** | 1. $$P(x) = a_0 + a_1 x + \dots + a_m x^m$$, $$m > 0, a_i \in \{0, 1\}$$;<br>2. $$Q(x) = b_0 + b_1 x + \dots + b_l x^l$$, $$l > 0, b_i \in \mathbb{N}$$;<br>3. $$P(2) = Q(2)$$. |
| **KL** | $$Q(1) \ge P(1)$$. |

Như vậy chúng ta có đẳng thức

$$a_0 + 2a_1 + \dots + 2^m a_m = b_0 + 2b_1 + \dots + 2^l b_l \quad (*)$$

với $$a_i \in \{0, 1\}, b_i \in \mathbb{N}$$ và cần suy ra

$$a_0 + \dots + a_m \le b_0 + \dots + b_l.$$

Chúng ta có thể thử quy nạp. Sau một hồi loay hoay các bạn sẽ nhận thấy rằng dấu “$$=$$” ở $$(*)$$ rất quan trọng. Khẳng định sẽ sai nếu thay nó bằng “$$>$$” hay “$$<$$”.

Từ $$(*)$$ và giả thiết đối với $$a_i, b_i$$ ta có ngay $$l \le m$$. Như vậy ta có thể giả thiết $$l = m$$ nếu cho phép $$b_l = 0$$. Ta có ngay

$$a_m \ge b_m, \quad (**)$$

vì nếu ngược lại thì không thể có dấu bằng ở $$(*)$$, do tính “tối ưu” của $$P(x)$$.

Tiếp theo chúng ta có thể tìm cách xét trường hợp để thực hiện việc quy nạp. Tuy nhiên chúng ta có một *mẹo* hay hơn (đây là lần đầu tiên một mẹo cho bài toán này được sử dụng). Ta nhận xét rằng

$$2^{m-1} a_{m-1} + 2^m a_m \ge 2^{m-1} b_{m-1} + 2^m b_m.$$

Bởi vì nếu có bất đẳng thức theo chiều ngược lại thì hiệu của $$VP - VT \ge 2^{m-1}$$ và do tính “tối ưu” của $$P(x)$$, ta không thể có đẳng thức ở $$(*)$$.

Nhận xét này chỉ là mở rộng của nhận xét để thu được $$(**)$$, nhưng nó cho ta lời giải bài toán phụ. Thật vậy, bằng lý luận tương tự ta nhận được các bất đẳng thức:

$$\begin{aligned}
a_m &\ge b_m \\
a_{m-1} + 2a_m &\ge b_{m-1} + 2b_m \\
&\dots \\
a_1 + 2a_2 + \dots + 2^{m-1} a_m &\ge b_1 + 2b_2 + \dots + 2^{m-1} b_m.
\end{aligned}$$

Cộng tất cả lại (theo vế) và trừ đi $$(*)$$ ta thu được

$$a_0 + a_1 + \dots + a_m \le b_0 + b_1 + \dots + b_m.$$

Dấu bằng chỉ xảy ra khi $$a_i = b_i$$ với mọi $$i = 0, 1, \dots, m$$.

Tuy nhiên bài toán chính yêu cầu chứng minh $$Q(1) - P(1) \ge 2$$! Để có điều này ta chỉ cần nhận xét rằng, theo Giả thiết 4, $$P(-1) = Q(-1) = 0$$. Từ đó $$P(1)$$ và $$Q(1)$$ cùng tính chẵn lẻ. Vậy nếu $$Q(1) - P(1) > 0$$ thì $$Q(1) - P(1) \ge 2$$.

Như vậy chúng ta có lời giải cho bài toán với $$2022$$ được thay bởi $$2$$. Bài toán gốc tất nhiên phức tạp hơn, nhưng chúng ta đã có đủ các ý tưởng. Ta hãy phát biểu lại bài toán:

| | |
| :--- | :--- |
| **GT** | 1. $$P(x) = a_0 + a_1 x + \dots + a_m x^m$$, $$m > 0, a_i \in \{0, 1, \dots, 2021\}$$;<br>2. $$Q(x) = b_0 + b_1 x + \dots + b_l x^l$$, $$l > 0, b_i \in \mathbb{N}, \exists j : b_j \ge 2022$$;<br>3. $$P(2022) = Q(2022) = A$$;<br>4. $$P(p/q) = 0, p/q \neq 0, (p, q) = 1$$. |
| **KL** | $$Q(n) - P(n) \ge \lvert p\rvert + \lvert q\rvert n$$, $$n = 1, 2, \dots, 2021$$. |

Tương tự như trên, ta có thể giả thiết $$l = m$$ và có các bất đẳng thức

$$\begin{aligned}
a_m &\ge b_m \\
a_{m-1} + 2022 a_m &\ge b_{m-1} + 2022 b_m \\
&\dots \\
a_1 + 2022 a_2 + \dots + 2022^{m-1} a_m &\ge b_1 + 2022 b_2 + \dots + 2022^{m-1} b_m.
\end{aligned}$$

Với mỗi $$n$$, $$1 \le n \le 2021$$, nhân bất đẳng thức thứ $$i$$ với $$(2022 - n)n^{m-i+1}$$ rồi cộng tất cả lại (theo vế) ta thu được

$$P(2022) - P(n) \ge Q(2022) - Q(n).$$

Từ đó ta có $$P(n) \le Q(n)$$, dấu bằng chỉ xảy ra khi $$P(x) = Q(x)$$.

Việc nhân theo vế với $$(2022 - n)n^{m-i+1}$$ là *mẹo thứ hai* và nó không khó nghĩ ra bằng mẹo đầu. Tuy nhiên nếu chúng ta chưa sử dụng mẹo đầu thì việc nghĩ ra mẹo thứ hai sẽ khó hơn.

Cuối cùng, do Giả thiết 4, ta có

$$\begin{aligned}
q^m(Q(n) - P(n)) &= q^m(Q(n) - Q(p/q)) - q^m(P(n) - P(p/q)) \\
&\;\vdots\; (\lvert q\rvert n + \lvert p\rvert).
\end{aligned}$$

Do $$(p, q) = 1$$ và $$p/q < 0$$, ta kết luận rằng

$$Q(n) - P(n) \;\vdots\; (\lvert q\rvert n + \lvert p\rvert).$$

Từ đó

$$Q(n) - P(n) \ge \lvert q\rvert n + \lvert p\rvert.$$

**Kết luận.** Qua việc phân tích quá trình suy nghĩ để giải bài toán ở trên bạn đọc có thể thấy rằng lời giải của một bài toán khó thường cần một vài mẹo nhỏ nào đó. Các mẹo đó có thể nghĩ ra nhờ sự thông minh hoặc nhờ kinh nghiệm được tích lũy thông qua việc giải những bài toán khác. Tuy nhiên chúng ta cũng có thể *tự tạo cơ hội* cho mình “phát minh” ra các mẹo đó bằng cách *phân tích bài toán một cách khoa học*. Khi gặp một bài toán, điều quan trọng là rút ra được kinh nghiệm từ việc giải bài toán đó để thấy được đâu là mẹo, chứ không chỉ là việc nhớ lời giải của nó.

---

[^1]: Viện Toán học.
