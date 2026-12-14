---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: cung-tim-loi-giai-bai-p50
section: "Giải toán cùng bạn"
title: "Cùng tìm lời giải bài P50"
author: "Trần Nam Dũng - Nguyễn Khắc Minh"
pages: "16–20"
lang: vi
permalink: /pi/tap1-so09/cung-tim-loi-giai-bai-p50/
---

Để tiện cho việc theo dõi của bạn đọc, trước hết, xin nhắc lại bài toán **P50**, đã được đăng tải trong mục Thách thức kì này của Tạp chí Pi tập 1, số 4, tháng 4.2017:

**P50.** *Hai số nguyên dương $$a, b$$ được gọi là bạn bè nếu $$\frac{a}{b} \in \left\{2;\, 3;\, 5;\, \frac{1}{2};\, \frac{1}{3};\, \frac{1}{5}\right\}$$. Hỏi trong $$1000$$ số nguyên dương đôi một phân biệt có nhiều nhất bao nhiêu cặp bạn bè.*

Để ý rằng, $$\frac{1}{2} = 2^{-1}$$, $$\frac{1}{3} = 3^{-1}$$, $$\frac{1}{5} = 5^{-1}$$, có thể thấy, để thuận lợi cho việc khảo sát quan hệ "bạn bè", nên xét các số nguyên dương dưới dạng

$$2^\alpha \cdot 3^\beta \cdot 5^\gamma \cdot m; \tag{*}$$

trong đó, $$\alpha, \beta, \gamma$$ là các số tự nhiên, $$m$$ là số nguyên dương nguyên tố cùng nhau với $$2, 3$$ và $$5$$.

Bạn băn khoăn, liệu mỗi số nguyên dương có thể được biểu diễn một cách duy nhất dưới dạng (*), để ta có thể xét các số nguyên dương theo dạng đó? Băn khoăn của bạn là đúng và bạn có thể dễ dàng chứng minh được rằng mỗi số nguyên dương có duy nhất biểu diễn dưới dạng (*). Vì thế, chúng ta sẽ cùng nhau tìm hiểu việc thực hiện ý tưởng đã nêu trên.

Xét $$1000$$ số nguyên dương đôi một phân biệt và mỗi số đều được viết dưới dạng (*). Khi đó, dễ thấy, hai số nguyên dương phân biệt là bạn bè chỉ khi chúng có "phần" $$m$$ như nhau. Vì vậy, để tiện lợi cho việc đếm số cặp bạn bè trong các số đang xét, ta chia chúng thành các nhóm sao cho hai số thuộc cùng một nhóm khi và chỉ khi chúng có "phần" $$m$$ như nhau. Giả sử thu được $$k$$ nhóm ($$k \ge 1$$), gọi là $$1, 2, \dots, k$$, và với mỗi $$i = \overline{1, k}$$, tất cả các số thuộc nhóm $$i$$ có "phần" $$m$$ bằng $$m_i$$. Do hai số thuộc hai nhóm khác nhau không thể là bạn bè nên số cặp bạn bè trong $$1000$$ số đang xét không lớn hơn số cặp bạn bè trong $$1000$$ số thu được từ $$1000$$ số đó bằng cách: Với mỗi $$i = \overline{1, k}$$, chia mỗi số của nhóm $$i$$ cho $$m_i$$, rồi nhân tất cả các số nhận được (ở nhóm $$i$$) với $$2^{\alpha_i}$$, trong đó $$\alpha_i$$ là hằng số tự nhiên, được chọn sao cho hai số tùy ý thuộc hai nhóm khác nhau là khác nhau. Hiển nhiên, $$1000$$ số mới thu được là đôi một phân biệt và vì thế để giải bài đã ra, ta chỉ cần xét $$1000$$ số đôi một phân biệt, mà mỗi số đều có dạng

$$2^\alpha \cdot 3^\beta \cdot 5^\gamma.$$

Khi đó, rõ ràng ta có thể mô tả mỗi số bởi một bộ (có thứ tự) ba số nguyên không âm $$(\alpha, \beta, \gamma)$$; hai số là bạn bè khi và chỉ khi hai bộ ba số nguyên không âm tương ứng, $$(\alpha_1, \beta_1, \gamma_1)$$ và $$(\alpha_2, \beta_2, \gamma_2)$$, thỏa mãn đúng một trong ba điều sau:

- $$\lvert \alpha_1 - \alpha_2\rvert = 1$$, $$\beta_1 = \beta_2$$ và $$\gamma_1 = \gamma_2$$;
- $$\alpha_1 = \alpha_2$$, $$\lvert \beta_1 - \beta_2\rvert = 1$$ và $$\gamma_1 = \gamma_2$$;
- $$\alpha_1 = \alpha_2$$, $$\beta_1 = \beta_2$$ và $$\lvert \gamma_1 - \gamma_2\rvert = 1$$.

Nhận xét nêu trên dẫn ta đến ý tưởng mô tả mỗi số bởi một điểm có tọa độ nguyên không âm (gọi tắt là *điểm nguyên không âm*) trong không gian tọa độ $$Oxyz$$ (còn gọi là *không gian 3 chiều*), để có những quan sát trực giác trong quá trình tìm tòi lời giải cho bài toán. Khi đó, hai số là bạn bè khi và chỉ khi hai điểm mô tả chúng là hai đầu mút của một đoạn thẳng có độ dài đơn vị (dưới đây, ta sẽ gọi hai điểm như vậy là *hai điểm kề nhau*). Bằng cách này, ta quy bài **P50** về bài toán sau:

**Bài toán 1:** *Trong không gian tọa độ $$Oxyz$$, xét tập $$S$$ gồm $$1000$$ điểm nguyên không âm, đôi một phân biệt. Hỏi trong tập $$S$$ có nhiều nhất bao nhiêu cặp điểm kề nhau?*

Để thuận tiện cho việc diễn đạt, ta sẽ gọi hai điểm kề nhau cùng nằm trên một đường thẳng song song với trục $$Ox$$ là hai điểm kề nhau theo chiều $$x$$. Tương tự như thế đối với hai điểm kề nhau theo chiều $$y$$ và theo chiều $$z$$.

Ta sẽ "mầy mò" đi tìm lời giải của Bài toán 1 bằng cách xét các phiên bản ít chiều hơn của nó. Ta bắt đầu bằng phiên bản một chiều (các điểm được xét nằm trên một trục tọa độ):

**Bài toán 1.1:** *Trên trục $$Ox$$, xét $$n$$ điểm nguyên không âm đôi một phân biệt. Hỏi có nhiều nhất bao nhiêu cặp điểm kề nhau?*

Dễ thấy, câu trả lời cho câu hỏi đặt ra trong Bài toán 1.1 là $$n - 1$$ và giá trị này đạt được khi $$n$$ điểm được xét là $$n$$ điểm nguyên không âm liên tiếp.

Ta chuyển sang xét phiên bản hai chiều (các điểm được xét nằm trong một mặt phẳng tọa độ). Để ý rằng $$1000 = 10^3$$, ta sẽ xét phiên bản hai chiều với số điểm là $$10^2$$.

**Bài toán 1.2:** *Trong mặt phẳng tọa độ $$Oxy$$, xét tập $$S$$ gồm $$100$$ điểm nguyên không âm đôi một phân biệt. Hỏi trong tập $$S$$ có nhiều nhất bao nhiêu cặp điểm kề nhau?*

Rõ ràng, sẽ tiện lợi nếu chúng ta đánh giá số cặp điểm kề nhau riêng lẻ theo từng chiều.

Theo kết quả của bài toán 1.1, nếu trên một đường thẳng song song với trục $$Ox$$ có $$u$$ điểm thuộc $$S$$ thì số cặp điểm kề nhau nằm trên đường thẳng này không vượt quá $$u - 1$$. Do đó, giả sử có tất cả $$p$$ đường thẳng song song với $$Ox$$, gọi là $$d_1, d_2, \dots, d_p$$, mà mỗi đường thẳng đều chứa ít nhất một điểm thuộc $$S$$ và với mỗi $$i = \overline{1, p}$$, kí hiệu $$n_i$$ là số điểm thuộc $$S$$ nằm trên $$d_i$$ thì số cặp điểm kề nhau theo chiều $$x$$ không vượt quá

$$(n_1 - 1) + (n_2 - 1) + \dots + (n_p - 1) = 100 - p$$

(do $$n_1 + n_2 + \dots + n_p = \lvert S\rvert = 100$$).

Tương tự, giả sử có tất cả $$q$$ đường thẳng song song với $$Oy$$, mà mỗi đường thẳng đều chứa ít nhất một điểm thuộc $$S$$, thì số cặp điểm kề nhau theo chiều $$y$$ không vượt quá $$100 - q$$.

Vì vậy, kí hiệu $$s$$ là tổng số cặp điểm kề nhau, ta có $$s \le 200 - (p + q)$$.

Dễ thấy $$q \ge \max\{n_1, n_2, \dots, n_p\}$$; do đó

$$p \times q \ge p \cdot \max\{n_1, n_2, \dots, n_p\} \ge n_1 + n_2 + \dots + n_p = 100.$$

Vì thế, $$p + q \ge 2\sqrt{pq} \ge 20$$.

Suy ra $$s \le 200 - 20 = 180$$.

Dễ thấy, $$s = 180$$ chẳng hạn khi $$S$$ là tập các điểm nguyên không âm $$(x, y)$$, với $$0 \le x, y \le 9$$.

Vì vậy, $$\max s = 180$$.

Bài toán 1.2 được giải quyết.

Trong Lời giải gửi tới Tòa soạn Tạp chí Pi, bạn *Trịnh Khánh Hiệp* (lớp 11 Toán, trường THPT chuyên Trần Phú, Thành phố Hải Phòng) đã tìm cách giải quyết bài toán 1.2 trong trường hợp tổng quát, khi thay $$100$$ bởi số nguyên dương $$n$$ tùy ý.

Bạn Hiệp đã chứng minh được rằng, *nếu $$S$$ là tập gồm $$n$$ điểm nguyên không âm ($$n \ge 2$$), đôi một phân biệt, thì trong $$S$$ có không quá $$2(n - \sqrt{n})$$ cặp điểm kề nhau*. Chứng minh của bạn Hiệp như sau:

Giả sử có tất cả $$p$$ đường thẳng song song với trục $$Ox$$, mà mỗi đường thẳng đều chứa ít nhất một điểm thuộc $$S$$. Kí hiệu các đường thẳng đó, theo thứ tự từ dưới lên trên, lần lượt bởi $$d_1, d_2, \dots, d_p$$; với mỗi $$i = \overline{1, p}$$, gọi $$n_i$$ là số điểm thuộc $$S$$ nằm trên $$d_i$$.

Dễ thấy, nếu hai điểm kề nhau nằm trên hai đường thẳng khác nhau, trong số $$p$$ đường thẳng nói trên, thì chúng chỉ có thể nằm trên hai đường thẳng dạng $$d_i, d_{i+1}$$, với $$i \in \{1; 2; \dots; p - 1\}$$. Hơn nữa, hiển nhiên, số cặp điểm kề nhau, mà một điểm nằm trên $$d_i$$ và điểm còn lại nằm trên $$d_{i+1}$$, không vượt quá $$\min\{n_i, n_{i+1}\}$$. Từ đó, gọi $$s$$ là tổng số cặp điểm kề nhau trong $$S$$, theo kết quả của bài toán 1.1, ta có:

$$s \le \sum_{i=1}^p (n_i - 1) + \sum_{i=1}^{p-1} \min\{n_i, n_{i+1}\}. \tag{1}$$

Đặt $$t = \max\{n_1, n_2, \dots, n_p\}$$, ta có

$$\sum_{i=1}^{p-1} \min\{n_i, n_{i+1}\} \le \sum_{i=1}^p n_i - t. \tag{2}$$

Từ (1) và (2), suy ra

$$s \le 2\sum_{i=1}^p n_i - p - t = 2n - p - t.$$

Mà $$p + t \ge 2\sqrt{pt} \ge 2\sqrt{n}$$ nên $$s \le 2(n - \sqrt{n})$$.

Rõ ràng, trong trường hợp $$n$$ không là số chính phương, ta không thể chỉ ra tình huống xảy ra dấu bằng trong đánh giá vừa nêu trên. Vì thế, quãng đường còn lại (theo cách trên) trong việc giải bài toán 1.2 trong trường hợp tổng quát, khi thay $$100$$ bởi số nguyên $$n \ge 2$$ tùy ý, không hẳn là đơn giản, dễ đi. Kết quả sau đây có thể được xem như một minh chứng cho điều đó:

*"Trong bài toán 1.2, thay $$100$$ bởi số nguyên $$n \ge 2$$ tùy ý. Kí hiệu $$f(n)$$ là số cặp điểm kề nhau lớn nhất có thể, trong $$S$$. Khi đó, đặt $$k = [\sqrt{n}]$$ và $$q = n - k^2$$, ta có*

$$f(n) = \begin{cases} 2n - 2k, & \text{nếu } q = 0 \\ 2n - 2k - 1, & \text{nếu } 1 \le q \le k \\ 2n - 2k - 2, & \text{nếu } k < q \le 2k. \end{cases}$$"

Bạn đọc hãy thử sức mình với việc chứng minh kết quả vừa nêu trên.

## Trở lại với Bài toán 1

Trước hết, ta thử sử dụng ý tưởng giải ở bài toán 1.2; nghĩa là, tìm cách đánh giá số cặp điểm kề nhau, trong $$S$$, dựa trên các đánh giá theo từng chiều.

Gọi $$s_x, s_y$$ và $$s_z$$ tương ứng là số đường thẳng song song với các trục $$Ox, Oy$$ và $$Oz$$, mà mỗi đường thẳng đều chứa ít nhất một điểm thuộc $$S$$. Gọi $$s$$ là tổng số cặp điểm kề nhau, trong $$S$$. Bằng lập luận tương tự như ở cách giải quyết bài toán 1.2, ta sẽ có

$$s \le 3000 - (s_x + s_y + s_z). \tag{3}$$

Điểm mấu chốt bây giờ là đánh giá tổng $$s_x + s_y + s_z$$ như thế nào, vì kiểu luận ở trường hợp hai chiều không còn áp dụng được để đưa ra một đánh giá thỏa đáng cho tích $$s_x \cdot s_y \cdot s_z$$.

Tới đây, sẽ là tuyệt vời, nếu bạn chợt nhớ ra một bài toán trong Đề thi IMO 1992, vì bài toán đó cho một đánh giá cho tích nêu trên.

**Bài toán 2 (bài 2, Ngày thi thứ hai, Đề thi IMO 1992).** *Cho $$S$$ là một tập hữu hạn các điểm trong không gian ba chiều $$Oxyz$$. Gọi $$S_x, S_y, S_z$$ tương ứng là tập hợp các hình chiếu vuông góc của các điểm thuộc $$S$$ trên mặt phẳng $$Oyz, Ozx, Oxy$$. Chứng minh rằng*

$$\lvert S\rvert^2 \le \lvert S_x\rvert \cdot \lvert S_y\rvert \cdot \lvert S_z\rvert,$$

*ở đây $$\lvert A\rvert$$ kí hiệu số phần tử của tập hữu hạn $$A$$.*

*(Chú ý: Hình chiếu vuông góc của một điểm trên một mặt phẳng là chân đường vuông góc hạ từ điểm đó lên mặt phẳng ấy).*

Dễ thấy, ở Bài toán 2, nếu lấy $$S$$ là tập điểm được cho ở Bài toán 1 thì

$$\lvert S_x\rvert = s_x,\; \lvert S_y\rvert = s_y \quad \text{và} \quad \lvert S_z\rvert = s_z.$$

Do đó, theo kết quả Bài toán 2, ta có

$$\begin{aligned}
s_x + s_y + s_z &\ge 3\sqrt[3]{s_x \cdot s_y \cdot s_z} \\
&\ge 3\sqrt[3]{1000^2} \ge 300.
\end{aligned} \tag{4}$$

Từ (3) và (4), suy ra $$s \le 2700$$.

Vấn đề còn lại chỉ là kiểm tra khả năng xảy ra dấu bằng trong đánh giá vừa nêu trên.

Dễ thấy, $$s = 2700$$ chẳng hạn khi $$S$$ là tập gồm tất cả các điểm $$(x, y, z)$$, với $$0 \le x, y, z \le 9$$.

Vì vậy, $$\max s = 2700$$.

Bài toán 1 được giải quyết hoàn toàn và do đó, ta đã tìm được lời giải cho bài **P50**.

Để giúp bạn đọc trình bày lời giải đầy đủ của bài **P50**, chúng tôi giới thiệu ở đây một lời giải đơn giản của Bài toán 2.

**Lời giải Bài toán 2:**

Ta sẽ chứng minh bài toán bằng phương pháp qui nạp theo số phần tử của tập $$S$$.

Với $$\lvert S\rvert = 1$$, điều cần chứng minh là hiển nhiên.

Giả sử kết luận của bài toán đã đúng khi $$\lvert S\rvert < n$$, trong đó $$n$$ là một số nguyên lớn hơn $$1$$.

Xét tập $$S$$ mà $$\lvert S\rvert = n$$.

Chọn một mặt phẳng song song với mặt phẳng $$Oxy$$, không chứa điểm nào thuộc $$S$$ và chia $$S$$ thành hai tập con khác rỗng, gọi là $$S_1$$ và $$S_2$$.

Với mỗi $$i \in \{1; 2\}$$, gọi $$S_{ix}, S_{iy}$$ và $$S_{iz}$$ tương ứng là tập hợp các hình chiếu vuông góc của các điểm thuộc tập $$S_i$$ trên các mặt phẳng $$Oyz, Ozx$$ và $$Oxy$$.

Dễ thấy, ta có:

$$\lvert S\rvert = \lvert S_1\rvert + \lvert S_2\rvert;\quad \lvert S_x\rvert = \lvert S_{1x}\rvert + \lvert S_{2x}\rvert;$$
$$\lvert S_y\rvert = \lvert S_{1y}\rvert + \lvert S_{2y}\rvert;\quad \lvert S_{1z}\rvert, \lvert S_{2z}\rvert \le \lvert S_z\rvert.$$

Do $$\lvert S_1\rvert, \lvert S_2\rvert < n$$ nên theo giả thiết quy nạp, ta có:

$$\lvert S_1\rvert^2 \le \lvert S_{1x}\rvert \cdot \lvert S_{1y}\rvert \cdot \lvert S_{1z}\rvert$$

và

$$\lvert S_2\rvert^2 \le \lvert S_{2x}\rvert \cdot \lvert S_{2y}\rvert \cdot \lvert S_{2z}\rvert.$$

Từ đó

$$\begin{aligned}
\lvert S\rvert &= \lvert S_1\rvert + \lvert S_2\rvert \\
&\le \sqrt{\lvert S_{1x}\rvert \cdot \lvert S_{1y}\rvert \cdot \lvert S_{1z}\rvert} + \sqrt{\lvert S_{2x}\rvert \cdot \lvert S_{2y}\rvert \cdot \lvert S_{2z}\rvert} \\
&\le \sqrt{\lvert S_{1x}\rvert \cdot \lvert S_{1y}\rvert \cdot \lvert S_z\rvert} + \sqrt{\lvert S_{2x}\rvert \cdot \lvert S_{2y}\rvert \cdot \lvert S_z\rvert} \\
&= \sqrt{\lvert S_z\rvert}\left(\sqrt{\lvert S_{1x}\rvert \cdot \lvert S_{1y}\rvert} + \sqrt{\lvert S_{2x}\rvert \cdot \lvert S_{2y}\rvert}\right) \\
&\le \sqrt{\lvert S_z\rvert} \cdot \sqrt{(\lvert S_{1x}\rvert + \lvert S_{2x}\rvert) \cdot (\lvert S_{1y}\rvert + \lvert S_{2y}\rvert)} \\
&= \sqrt{\lvert S_z\rvert \cdot \lvert S_x\rvert \cdot \lvert S_y\rvert}.
\end{aligned}$$

Suy ra

$$\lvert S\rvert^2 \le \lvert S_x\rvert \cdot \lvert S_y\rvert \cdot \lvert S_z\rvert,$$

nghĩa là kết luận của bài toán cũng đúng khi $$\lvert S\rvert = n$$.

Theo nguyên lí quy nạp, bài toán được chứng minh.

Tới thời điểm bài viết này lên trang của Tạp chí, chúng tôi chỉ nhận được 3 lời giải của bạn đọc cho bài **P50**, do Tòa soạn Tạp chí chuyển đến. Tất cả 3 lời giải này đều có chung ý tưởng xét các số nguyên dương theo dạng (*). Tuy nhiên, chỉ có lời giải của bạn *Trịnh Khánh Hiệp* có thể được coi là đúng, nếu bỏ qua các lỗi diễn đạt sai cơ bản (chẳng hạn, bạn đã sử dụng sai khái niệm "nhiều nhất" khi xét phiên bản hai chiều của Bài toán 1). Khác với cách xử lí Bài toán 1 đã trình bày ở phần trên, bạn Hiệp đã giải Bài toán 1 bằng cách sử dụng ý tưởng xử lí và kết quả thu được ở phiên bản hai chiều của mình (xem phần trên). Cụ thể, bạn Hiệp đã chứng minh được rằng, *nếu trong giả thiết của Bài toán 1, thay $$1000$$ bởi số nguyên $$n \ge 2$$ tùy ý thì số cặp điểm kề nhau, trong $$S$$, không vượt quá $$3(n - \sqrt[3]{n^2})$$*. Từ đó, với $$n = 1000$$, ta được số cặp điểm kề nhau ở Bài toán 1 không vượt quá $$2700$$.

Bạn Hiệp đã chứng minh mệnh đề vừa nêu trên như sau:

Giả sử có tất cả $$k$$ mặt phẳng song song với mặt phẳng $$Oxy$$, mà mỗi mặt phẳng đều chứa ít nhất một điểm thuộc $$S$$. Kí hiệu các mặt phẳng đó, theo thứ tự từ dưới lên trên, lần lượt bởi $$P_1, P_2, \dots, P_k$$; với mỗi $$i = \overline{1, k}$$, gọi $$n_i$$ là số điểm thuộc $$S$$ nằm trên $$P_i$$.

Dễ thấy, nếu hai điểm kề nhau nằm trên hai mặt phẳng khác nhau, trong số $$k$$ mặt phẳng nói trên, thì chúng chỉ có thể nằm trên hai mặt phẳng dạng $$P_i, P_{i+1}$$, với $$i \in \{1; 2; \dots; k - 1\}$$. Hơn nữa, hiển nhiên, số cặp điểm kề nhau, mà một điểm nằm trên $$P_i$$ và điểm còn lại nằm trên $$P_{i+1}$$, không vượt quá $$\min\{n_i, n_{i+1}\}$$. Từ đó, gọi $$s$$ là tổng số cặp điểm kề nhau trong $$S$$, theo kết quả thu được ở phiên bản hai chiều, ta có:

$$s \le 2\sum_{i=1}^k (n_i - \sqrt{n_i}) + \sum_{i=1}^{k-1} \min\{n_i, n_{i+1}\}. \tag{5}$$

Đặt $$t = \max\{n_1, n_2, \dots, n_k\}$$, ta có

$$\sum_{i=1}^{k-1} \min\{n_i, n_{i+1}\} \le \sum_{i=1}^k n_i - t. \tag{6}$$

Từ (5) và (6), suy ra

$$s \le 3\sum_{i=1}^k n_i - 2\sum_{i=1}^k \sqrt{n_i} - t. \tag{7}$$

Do với mỗi $$i = \overline{1, k}$$, $$n_i \le t$$ nên $$\sqrt{n_i} \ge \frac{n_i}{\sqrt{t}}$$.

Suy ra $$\sum_{i=1}^k \sqrt{n_i} \ge \frac{\sum_{i=1}^k n_i}{\sqrt{t}} = \frac{n}{\sqrt{t}}$$.

Do đó

$$\begin{aligned}
2\sum_{i=1}^k \sqrt{n_i} + t &\ge \frac{2n}{\sqrt{t}} + t = \frac{n}{\sqrt{t}} + \frac{n}{\sqrt{t}} + t \\
&\ge 3\sqrt[3]{n^2}.
\end{aligned} \tag{8}$$

Từ (7) và (8), ta được

$$s \le 3(n - \sqrt[3]{n^2}).$$

Ngoài lời giải của bạn Hiệp, hai lời giải còn lại sai, do mắc một trong các lỗi sau:
- Đánh giá đúng nhưng không sát, đồng thời không cẩn thận khi kiểm tra khả năng xảy ra dấu bằng ở đánh giá tìm được.
- Đánh giá sai; cụ thể, nếu xét $$1000$$ điểm $$(x, y, z)$$, với $$0 \le x \le a - 1$$, $$0 \le y \le b - 1$$, $$0 \le z \le c - 1$$, và gọi $$s$$ là số cặp điểm kề nhau, trong $$1000$$ điểm đó, thì đánh giá
  $$s \le 3 \times 1000 - ab - bc - ca$$
  là một đánh giá sai.

Tóm lại, tới thời điểm này, chúng ta đã có được hai cách giải bài **P50**; việc trình bày lời giải chi tiết theo hai cách này xin dành cho bạn đọc.

Cuối cùng, các bạn sinh viên có thể thử sức với bài toán sau:

**Bài toán 3 (mở rộng của Bài toán 2, theo số chiều):** *Cho $$S$$ là một tập hữu hạn các điểm trong không gian $$\mathbb{R}^n$$ ($$n$$ là một số nguyên lớn hơn $$1$$, cho trước). Gọi $$S_1, S_2, \dots, S_n$$, tương ứng là tập hợp các hình chiếu của các điểm thuộc $$S$$ trên các siêu phẳng Descartes. Chứng minh rằng*

$$\lvert S\rvert^{n-1} \le \lvert S_1\rvert \cdot \lvert S_2\rvert \cdots \lvert S_n\rvert.$$

Từ đây, các bạn có thể xây dựng và giải quyết phiên bản $$n$$ chiều của bài **P50**?
