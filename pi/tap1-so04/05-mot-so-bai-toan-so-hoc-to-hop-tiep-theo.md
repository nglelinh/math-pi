---
layout: pi_article
issue_slug: "tap1-so04"
volume: 1
issue: 4
year: 2017
slug: "05-mot-so-bai-toan-so-hoc-to-hop-tiep-theo"
section: "Giải toán cùng bạn"
title: "Một số bài toán Số học - Tổ hợp (tiếp theo)"
author: "Hà Huy Khoái"
pages: "16–19"
lang: vi
permalink: /pi/tap1-so04/05-mot-so-bai-toan-so-hoc-to-hop-tiep-theo/
---

### 3. Tính chia hết

Ta bắt đầu với bài toán đơn giản sau.

**Bài toán 6.** *Cho số nguyên $$n > 2016$$. Tìm tất cả các bộ số nguyên $$A = (a_1, a_2, \dots, a_n)$$ có các tính chất sau:*
1. $$2017 \in A$$;
2. *Mỗi nhóm tùy ý gồm 2016 số thuộc $$A$$ đều có thể chia thành 4 nhóm con có số số bằng nhau và tổng của các số trong mỗi nhóm con đều bằng nhau.*

**Phân tích - Lời giải.**

Tính chất 2 của $$A$$ cho ta thấy rằng, tổng của 2016 số tùy ý thuộc $$A$$ là một số chia hết cho 4.

Vì vậy, với một nhóm tùy ý gồm 2016 số thuộc $$A$$, tính chất chia hết cho 4 của tổng các số trong nhóm không hề thay đổi, khi thay một số bất kỳ trong nhóm bởi một số tùy ý thuộc $$A$$ nhưng không thuộc nhóm đó. Suy ra, mọi số thuộc $$A$$ đều đồng dư với nhau theo modulo 4.

Hơn thế, còn có thể thấy tính chất 2 là một ràng buộc rất mạnh đối với các số thuộc $$A$$. Nó dẫn ta đến dự đoán rằng mọi số thuộc $$A$$ đều bằng nhau.

Để kiểm chứng dự đoán nêu trên, ta xét bộ số $$B = (a_1 - a, a_2 - a, \dots, a_n - a)$$, trong đó $$a$$ là số nhỏ nhất của $$A$$. Rõ ràng, bộ số $$B$$ cũng có tính chất 2 như bộ số $$A$$. Do đó, mọi số thuộc $$B$$ cũng đồng dư với nhau theo modulo 4, và vì $$0 \in B$$ nên suy ra mọi số của $$B$$ đều chia hết cho 4. Điều này cho thấy bộ số $$B'$$, nhận được từ $$B$$ bằng cách thay mỗi $$b \in B$$ bởi $$b/4$$, cũng có những tính chất như bộ số $$B$$, xét theo modulo 4. Cụ thể, ta cũng có $$0 \in B'$$ và mọi số thuộc $$B'$$ đều chia hết cho 4. Vì thế, bằng suy luận “quy nạp lùi” quen thuộc, dễ thấy mọi số thuộc $$B$$ đều bằng 0 (vì nếu ngược lại, sẽ phải có $$0 \equiv 1 \pmod 4$$).

Dựa vào các phân tích trên đây, bạn đọc tự trình bày lời giải cho bài toán.

**Bài toán 7.** Với mỗi số nguyên dương $$d$$, kí hiệu $$f(d)$$ là số nguyên dương nhỏ nhất có đúng $$d$$ ước số dương. Chứng minh rằng với mọi $$k \ge 0$$, $$f(2^{k+1})$$ chia hết cho $$f(2^k)$$.

**Phân tích - Lời giải.**

Để giải bài này, rõ ràng ta cần biết những số nào sẽ có $$2^k$$ ước dương, sau đó mới tìm số nhỏ nhất trong những số như vậy. Lẽ tự nhiên là ta nghĩ ngay đến việc phân tích một số nguyên dương $$n$$ ra thừa số nguyên tố. Vì cần có công thức cho $$n$$ tổng quát (khi chưa có thông tin gì về các ước nguyên tố của nó), ta viết

$$n = \prod_p p^{\alpha(p)},$$

trong đó $$\alpha(p)$$ là các số nguyên không âm, đồng thời chỉ có hữu hạn số khác 0.

Nếu gọi $$d(n)$$ là số ước dương của $$n$$ thì

$$d(n) = \prod_p (\alpha(p) + 1).$$

Như vậy, $$d(n)$$ là một lũy thừa của 2 khi và chỉ khi với mọi $$p$$, tồn tại $$b(p) \ge 0$$ sao cho

$$\alpha(p) = 2^{b(p)} - 1.$$

Để có thể nhìn rõ hơn “cấu trúc” của $$n$$, ta viết số mũ thành tổng (và khi đó sẽ có biểu diễn của $$n$$ dưới dạng tích):

$$\alpha(p) = 2^{b(p)} - 1 = 1 + 2 + 2^2 + \dots + 2^{b(p)-1},$$

$$n = \prod_p \prod_{i=0}^{b(p)-1} p^{2^i}.$$

Khi đó

$$d(n) = 2^k \text{ với } k = \sum_p b(p).$$

Như vậy các số $$n$$ cần tìm là tích của những số nào đó có dạng $$p^{2^r}$$ với $$p$$ là số nguyên tố và $$r$$ là số nguyên không âm.

Từ phân tích trên đây, ta thấy rằng nếu số $$p^{2^r}$$ có mặt trong biểu diễn $$n$$ dưới dạng tích, thì những số $$p^{2^m}$$ với $$m < r$$, cũng có mặt trong tích đó. Nghĩa là, nếu một số nào đó có mặt trong biểu diễn dưới dạng tích của $$n$$ thì mọi ước số của nó cũng đều tham gia trong biểu diễn ấy. Do đó, ta có kết luận sau đây: *nếu gọi $$S$$ là tập hợp các số dạng $$p^{2^r}$$, với $$p$$ là số nguyên tố và $$r$$ là số nguyên không âm, thì $$d(n)$$ là một lũy thừa của 2 khi và chỉ khi $$n$$ là tích các phần tử thuộc một tập con hữu hạn $$T$$ của $$S$$ có tính chất sau: với mọi $$t \in T$$, nếu $$s \in S$$ và $$s \mid t$$ thì $$s \in T$$. Hơn nữa, nếu $$d(n) = 2^k$$ thì tập hợp $$T$$ gồm $$k$$ phần tử.*

Dễ thấy rằng, với mọi $$k$$ nguyên dương, tập hợp $$T_k$$ gồm $$k$$ phần tử nhỏ nhất của $$S$$ thỏa mãn tính chất trên, suy ra $$f(2^k)$$ chính là tích các phần tử thuộc $$T_k$$. Từ đó suy ra ngay kết luận của bài toán.

**Nhận xét:** Có thể thấy

$$S = \{2, 3, 4, 5, 7, 9, 11, 13, 16, 17, \dots\}$$

suy ra

$$f(2) = 2; \quad f(2^2) = 2 \cdot 3 = 6;$$

$$f(2^3) = 2 \cdot 3 \cdot 4 = 24;$$

$$f(2^4) = 2 \cdot 3 \cdot 4 \cdot 5 = 120;$$

$$f(2^5) = 2 \cdot 3 \cdot 4 \cdot 5 \cdot 7 = 840; \dots$$

### Biểu diễn số

Có rất nhiều bài toán liên quan đến việc biểu diễn số nguyên (dương) dưới một dạng nào đó. Nhìn chung, lời giải thường xuất phát từ việc xem xét kỹ những trường hợp riêng rẽ, đặc biệt là khi các số đang xét tương đối nhỏ.

Ta xét ví dụ sau đây.

**Bài toán 8.** *Tìm số nguyên dương $$k$$ lớn nhất có tính chất sau: tập hợp các số nguyên dương phân hoạch được thành $$k$$ tập con $$A_1, A_2, \dots, A_k$$ sao cho với mọi $$n \ge 15$$, với mỗi $$i \in \{1; 2; \dots; k\}$$, tồn tại hai phần tử khác nhau của $$A_i$$ có tổng bằng $$n$$.*

**Phân tích - Lời giải.**

Ta bắt đầu với trường hợp $$k = 2$$. Rõ ràng có thể phân hoạch tập hợp các số nguyên dương thành hai tập con: $$A_1 = \{2n, n \ge 3\} \cup \{1, 2\}$$ có tính chất: mọi số nguyên dương lớn hơn 6 đều biểu diễn được dạng tổng hai số thuộc $$A_1$$, cũng như tổng hai số thuộc $$A_2$$. Khi $$k = 3$$, dĩ nhiên việc phân hoạch thành “chẵn, lẻ” như trên được thay bởi phân hoạch theo modulo 3, và cũng như trước, cần thêm vào mỗi lớp đồng dư modulo 3 một số số đầu tiên để bảo đảm mọi số lớn hơn hoặc bằng 15 đều biểu diễn được dưới dạng tổng hai số thuộc mỗi tập. Có thể chọn phân hoạch sau đây:

$$A_1 = \{1, 2, 3\} \cup \{3m; m \ge 4\},$$

$$A_2 = \{4, 5, 6\} \cup \{3m - 1; m \ge 4\},$$

$$A_3 = \{7, 8, 9\} \cup \{3m - 2; m \ge 4\}.$$

Dễ thử lại rằng, phân hoạch trên đây thỏa mãn bài ra. Hơn nữa, có thể nhận thấy rằng, điều kiện biểu diễn được mọi số lớn hơn hoặc bằng 15 đối với phân hoạch trên đây đã rất “chặt”, chẳng hạn số 14 không thể biểu diễn được dưới dạng tổng hai số thuộc $$A_2$$ hoặc hai số thuộc $$A_3$$. Từ đó có thể dự đoán rằng, $$k = 3$$ là giá trị lớn nhất có thể để tồn tại phân hoạch thỏa mãn bài ra.

Ta sẽ chứng minh dự đoán trên, nghĩa là, với $$k \ge 4$$ không thể phân hoạch tập các số nguyên dương thành $$k$$ tập con thỏa mãn bài ra.

Rõ ràng, nếu với $$k \ge 4$$ nào đó mà tồn tại phân hoạch thỏa mãn, thì phân hoạch như vậy cũng tồn tại với $$k = 4$$: chỉ cần lấy phân hoạch $$A_1, A_2, A_3, A_4 \cup A_5 \cup \dots \cup A_k$$ ta được phân hoạch gồm 4 tập hợp thỏa mãn bài ra. Như vậy chỉ cần chứng minh không thể tồn tại phân hoạch gồm 4 tập con thỏa mãn bài ra.

Giả sử tồn tại một phân hoạch như vậy: $$A_1, A_2, A_3, A_4$$. Như ta đã thấy trong các ví dụ khi $$k = 2, 3$$, các tập hợp $$A_i$$ phải chứa những số nào đó trong những số tự nhiên đầu tiên. Xét tập $$A = \{15, 16, \dots, 24\}$$, gồm 10 số nhỏ nhất mà mỗi số đều biểu diễn được dưới dạng tổng của hai số thuộc mỗi tập $$A_i$$.

Vì mỗi số thuộc $$A$$ chỉ có thể là tổng của hai số thuộc tập $$B = \{1, 2, \dots, 23\}$$ nên mỗi tập $$A_i$$ cần chứa ít nhất 5 số thuộc $$B$$ (do $$10 = C_5^2$$). Do bốn tập $$A_i$$ rời nhau mà $$B$$ chỉ có 23 phần tử nên phải tồn tại tập $$A_j$$ nào đó chứa đúng 5 số thuộc $$B$$, giả sử đó là các số $$x_1, x_2, x_3, x_4, x_5$$. Vì mỗi số thuộc $$A$$ đều là tổng của 2 trong 5 số vừa nêu và số phần tử của $$A$$ bằng $$C_5^2$$ nên $$A = \{x_k + x_l, k \neq l, 1 \le k, l \le 5\}$$.

Từ đó ta có

$$15 + 16 + \dots + 24 = 4(x_1 + x_2 + x_3 + x_4 + x_5)$$

vì mỗi số $$x_i$$ tham gia trong đúng 4 cặp số. Đẳng thức trên đây cho ta mâu thuẫn vì tổng ở vế trái là 195, trong khi vế phải chia hết cho 4.

**Bài toán 9.** *Với mỗi số nguyên dương $$m$$, ký hiệu $$k_m$$ là số nguyên dương lớn nhất để tồn tại tập hợp $$S$$ gồm $$m$$ số nguyên sao cho mỗi số nguyên từ $$1$$ đến $$km$$ đều hoặc thuộc $$S$$, hoặc là tổng của hai số (không nhất thiết khác nhau) thuộc $$S$$. Ví dụ: $$k_3 = 8$$ do có $$S = \{1; 3; 4\}$$. Chứng minh bất đẳng thức sau đây:*

$$\frac{m(m + 6)}{4} \le k_m \le \frac{m(m + 3)}{2}.$$

**Phân tích - Lời giải.**

Điều kiện bài toán gợi cho ta thấy cần phải tính số phần tử của tập hợp $$S \cup (S + S)$$, trong đó

$$S + S = \{x + y \mid x, y \in S\}.$$

Nếu với mỗi tập hợp $$A$$, ký hiệu $$\lvert A\rvert$$ là số phần tử của nó, thì ta có bất đẳng thức hiển nhiên sau:

$$\lvert S \cup (S + S)\rvert \le \lvert S\rvert + \lvert S + S\rvert.$$

Mỗi phần tử của $$S + S$$ nhận được bằng cách lấy tổng của hai số (bằng nhau hoặc khác nhau) thuộc $$S$$ nên suy ra ta có bất đẳng thức sau:

$$\lvert S + S\rvert \le \lvert S\rvert + C_{\lvert S\rvert}^2 = \frac{1}{2}\lvert S\rvert(\lvert S\rvert + 1).$$

Trong hai bất đẳng thức cần chứng minh, bất đẳng thức bên phải tương đối dễ thấy. Theo định nghĩa, $$k_m$$ là số nguyên dương lớn nhất sao cho tồn tại tập $$S$$ gồm $$m$$ số nguyên dương thỏa mãn

$$\{1; 2; \dots; k_m\} \subset S \cup (S + S).$$

Theo chứng minh trên ta có

$$k_m \le \lvert S \cup (S + S)\rvert \le \lvert S\rvert + \frac{1}{2}\lvert S\rvert(\lvert S\rvert + 1) = \frac{1}{2}\lvert S\rvert(\lvert S\rvert + 3) = \frac{m(m + 3)}{2}.$$

Ta tìm cách chứng minh bất đẳng thức bên trái.

Trước tiên, tập hợp $$S$$ cần tìm phải chứa một số số tự nhiên liên tiếp nào đó, giả sử là $$\{1, 2, \dots, t\}$$ với $$t < m$$. Khi đó, tập $$S \cup (S + S)$$ chứa các số $$1, 2, \dots, 2t$$. Như vậy, để số tiếp theo, $$2t + 1$$, thuộc $$S \cup (S + S)$$ trong tập $$S$$ cần có thêm số $$2t + 1$$. Lúc này, tập $$S \cup (S + S)$$ sẽ chứa các số $$1, 2, \dots, 3t + 1$$. Do vậy, để số tiếp theo, $$3t + 2$$, thuộc $$S \cup (S + S)$$ trong tập $$S$$ cần có thêm số $$3t + 2, \dots$$

Lập luận trên đây chỉ ra rằng tập $$S$$ thỏa mãn yêu cầu đề bài có dạng:

$$S = \{1; 2; \dots; t\} \cup \{(k + 1)t + k; k = 1, 2, \dots, m - t\}.$$

Khi đó, dễ thấy rằng

$$\{1; 2; \dots; m + (m + 1)t - t^2\} \subset S \cup (S + S)$$

và $$m + 1 + (m + 1)t - t^2 \notin S \cup (S + S)$$.

Như vậy, $$k_m$$ chính là giá trị lớn nhất của $$m + (m + 1)t - t^2$$, với $$1 \le t < m$$. Dễ chứng minh rằng đại lượng này đạt giá trị lớn nhất khi

$$t = \left[\frac{m + 1}{2}\right] \quad \text{và giá trị đó là } \left[\frac{m(m + 6) + 1}{4}\right].$$

Từ đó ta có bất đẳng thức cần chứng minh.
