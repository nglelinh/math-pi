---
layout: pi_article
issue_slug: "tap1-so03"
volume: 1
issue: 3
year: 2017
slug: "04-mot-so-bai-toan-so-hoc-to-hop"
section: "Giải toán cùng bạn"
title: "Một số bài toán Số học - Tổ hợp"
author: "Hà Huy Khoái"
pages: "15–18"
lang: vi
permalink: /pi/tap1-so03/04-mot-so-bai-toan-so-hoc-to-hop/
---

Bài viết này nhằm mục tiêu giới thiệu một số bài toán có thể gọi là thuộc loại “số học - tổ hợp”. Thực ra không có một “định nghĩa” nào cho loại bài toán này. Vì thế, bài viết chỉ giới hạn ở việc đưa ra một số ví dụ về một loại bài toán thường gặp trong các kỳ thi học sinh giỏi Toán, mà việc giải chúng đòi hỏi những phương pháp của Số học và Tổ hợp.

Khi trình bày các lời giải, trong chừng mực có thể, chúng tôi cố gắng mô tả quá trình hình thành nên lời giải, hơn là đưa ra một lời giải ngắn gọn.

Để tiện cho việc theo dõi, bài viết được chia thành 5 phần nhỏ: Tỷ số vàng, Dãy nhị phân, Tính chia hết, Biểu diễn số và Trò chơi.

## 1. Tỷ số vàng

Chúng ta đều biết “tỷ số vàng” sau đây thường xuất hiện trong khoa học, nghệ thuật và đời sống:

$$\frac{1 + \sqrt{5}}{2}.$$

Chúng ta cũng thường bắt gặp tỷ số vàng đó trong lời giải của những bài toán số học - tổ hợp. Ta xét bài toán sau.

### Bài toán 1

Giả sử $$\gamma, \delta$$ là những số vô tỷ dương, thỏa mãn điều kiện

$$\frac{1}{\gamma} + \frac{1}{\delta} = 1.$$

Chứng minh rằng nếu đặt $$a_n = [n\gamma]$$, $$b_n = [n\delta]$$ thì mỗi số nguyên dương xuất hiện đúng một lần trong một trong hai dãy $$a_n, b_n$$.

Rõ ràng yêu cầu của bài toán tương đương với việc chứng minh rằng, các số nguyên trong mỗi đoạn hữu hạn tùy ý $$[1; N]$$ có mặt ở một trong hai dãy và mỗi số có mặt đúng một lần. Như vậy, vấn đề chỉ còn là đếm xem trong $$N - 1$$ số nguyên dương nhỏ hơn $$N$$, có bao nhiêu số thuộc một trong hai dãy nói trên.

Xét mọi số nguyên dương $$n$$ thỏa mãn $$[n\gamma] < N$$, tức là $$n < \frac{N}{\gamma}$$. Dễ thấy, các số $$n$$ thỏa mãn là

$$1, 2, \ldots, \left[\frac{N}{\gamma}\right].$$

Tương tự, các số nguyên dương $$m$$ sao cho $$[m\delta] < N$$ là

$$m = 1, 2, \ldots, \left[\frac{N}{\delta}\right].$$

Như vậy, trong các số nguyên dương nhỏ hơn $$N$$, số các số thuộc một trong hai dãy $$(a_n), (b_n)$$ là

$$\left[\frac{N}{\gamma}\right] + \left[\frac{N}{\delta}\right].$$

Do $$\gamma, \delta$$ là các số vô tỷ nên $$\frac{N}{\gamma}, \frac{N}{\delta} \notin \mathbb{Z}$$. Do đó, ta có:

$$\frac{N}{\gamma} - 1 < \left[\frac{N}{\gamma}\right] < \frac{N}{\gamma},$$

$$\frac{N}{\delta} - 1 < \left[\frac{N}{\delta}\right] < \frac{N}{\delta},$$

suy ra

$$N\left(\frac{1}{\gamma} + \frac{1}{\delta}\right) - 2 = N - 2 < \left[\frac{N}{\gamma}\right] + \left[\frac{N}{\delta}\right] < N\left(\frac{1}{\gamma} + \frac{1}{\delta}\right) = N.$$

Do đó:

$$\left[\frac{N}{\gamma}\right] + \left[\frac{N}{\delta}\right] = N - 1.$$

Như vậy trong $$N - 1$$ số nhỏ hơn $$N$$ có đúng $$N - 1$$ số thuộc một trong hai dãy đang xét. Từ đây, hiển nhiên ta có điều phải chứng minh.

Bài toán trên đây là một “thành phần” của rất nhiều bài toán tổ hợp. Trong bài viết này, chúng ta sẽ xem xét hai bài toán thuộc loại đó.

### Bài toán 2

Tìm các dãy tăng các số nguyên dương $$(a_n)$$, $$(b_m)$$ và thỏa mãn đồng thời các điều kiện sau:

1/ $$a_1 = 1$$;

2/ Với mọi $$n \ge 1, b_n = a_n + n$$;

3/ $$a_n$$ là số nguyên dương nhỏ nhất không thuộc tập hợp $$\{a_1, a_2, \ldots, a_{n-1}, b_1, b_2, \ldots, b_{n-1}\}$$.

Rõ ràng ba điều kiện nói trên xác định một cách duy nhất các dãy $$(a_n), (b_n)$$. Hơn nữa, đối với hai dãy tăng, việc thỏa mãn các điều kiện 1/, 2/, 3/ tương đương với việc thỏa mãn các điều kiện 1/, 2/ và 3’/ sau đây:

3’/ Mỗi số nguyên dương đều thuộc một và chỉ một dãy, trong hai dãy đang xét.

Do tính xác định duy nhất của các dãy thỏa mãn 1/, 2/, 3’/, ta có thể tìm ra các dãy đó bằng cách xây dựng cụ thể. Bài toán 1 cho ta cách tìm hai dãy thỏa mãn điều kiện 3’/: đó chính là các dãy $$a_n = [n\gamma]$$, $$b_n = [n\delta]$$, trong đó $$\gamma, \delta$$ là những số vô tỷ dương, thỏa mãn điều kiện

$$\frac{1}{\gamma} + \frac{1}{\delta} = 1.$$

Vấn đề bây giờ chỉ là tìm $$\gamma$$ để các điều kiện 1/ và 2/ được thỏa mãn. Để ý rằng

$$n = n + [n\gamma] - [n\gamma] = [n + n\gamma] - [n\gamma] = [(1 + \gamma)n] - [n\gamma].$$

Như vậy, chỉ cần chọn $$\gamma$$ vô tỷ, thỏa mãn:

$$\frac{1}{\gamma} + \frac{1}{\gamma + 1} = 1.$$

Nghiệm của phương trình trên là “tỷ số vàng” $$\frac{1 + \sqrt{5}}{2}$$. Như vậy, các dãy $$(a_n), (b_n)$$ cần tìm là:

$$a_n = \left[\frac{1 + \sqrt{5}}{2}n\right]; \quad b_n = \left[\frac{1 + 3\sqrt{5}}{2}n\right].$$

*(Lưu ý: với $$\delta = \gamma + 1 = \frac{3 + \sqrt{5}}{2}$$, ta có $$b_n = a_n + n = \left[\frac{3 + \sqrt{5}}{2}n\right]$$.)*

Dựa vào phân tích trên đây, độc giả tự trình bày lời giải cho bài toán.

Bài toán 1 và Bài toán 2 lại có thể làm “thành phần” cho bài toán phức tạp hơn sau đây.

### Bài toán 3

Lập dãy số theo cách sau: Lấy $$x_1 = 1$$, với mỗi $$i \ge 2$$, số $$x_i$$ nhận được từ $$x_{i-1}$$ bằng cách đổi (trong biểu diễn thập phân của số $$x_{i-1}$$) số $$1$$ thành $$01$$, số $$0$$ thành $$1$$. Làm như vậy, ta nhận được dãy số: $$1, 01, 101, 01101, \ldots$$ Trong dãy này, gọi $$a_n$$ là vị trí của chữ số $$1$$ thứ $$n$$, $$b_n$$ là vị trí của chữ số $$0$$ thứ $$n$$ (như vậy, $$a_1 = 1, a_2 = 3, a_3 = 4, b_1 = 2, b_2 = 5, \ldots$$). Tìm công thức xác định $$a_n$$ và $$b_n$$.

**Phân tích - Lời giải.**

Trước tiên, ta cần tìm một công thức xác định mối liên hệ giữa $$a_n$$ và $$b_n$$. Gọi $$k_n$$ là số chữ số $$0$$ đứng trước chữ số $$1$$ thứ $$n$$. Theo định nghĩa hai dãy đang xét, ta có

$$a_n = n + k_n.$$

Theo bài ra, chữ số $$0$$ thứ $$n$$ được “sinh ra” từ chữ số $$1$$ thứ $$n$$. Mặt khác, chữ số $$1$$ “biến thành” hai chữ số $$01$$, chữ số $$0$$ biến thành một chữ số $$1$$. Trước chữ số $$1$$ thứ $$n$$ có $$k_n$$ chữ số $$0$$, và “biến thành” $$k_n$$ chữ số; còn $$n$$ chữ số $$1$$ “biến thành” $$2n$$ chữ số. Từ đó suy ra:

$$b_n = k_n + 2n.$$

Từ hai công thức trên đây, ta có

$$b_n = a_n + n.$$

Vì $$a_n$$ và $$b_n$$ đều là các “số thứ tự” nên hai dãy là dãy tăng, đồng thời mỗi số nguyên dương xuất hiện đúng một lần trong đúng một trong hai dãy.

Bài toán 1 và Bài toán 2 cho ta đáp số:

$$a_n = \left[\frac{1 + \sqrt{5}}{2}n\right]; \quad b_n = \left[\frac{3 + \sqrt{5}}{2}n\right].$$

Ta sẽ gặp lại “tỷ số vàng” trong phần các bài toán về trò chơi.

## 2. Các dãy nhị phân

Trong rất nhiều bài toán tổ hợp, đặc biệt là các bài toán “đếm”, ta thường gặp những tình huống mà tại đó có hai khả năng xảy ra; ví dụ như: được tô bởi hai màu, đường đi chỉ được phép sang phải hoặc đi lên, học sinh nam hay nữ, số chẵn hoặc lẻ,... Về thực chất, những bài toán như vậy luôn luôn có thể đưa về cùng một dạng phát biểu, trong đó thông thường nhất là dùng các dãy nhị phân (các dãy gồm hai chữ số $$0$$ và $$1$$).

Để hiểu rõ hơn điều vừa nêu, ta xét bài toán sau.

### Bài toán 4

Sau giờ học, các em học sinh xếp hàng để nhận xe đạp ở nhà gửi xe. Giá tiền gửi mỗi xe là 1000 đồng. Giả sử có $$k$$ em học sinh có tờ 1000 đồng, $$m$$ em có tờ 2000 đồng. Hỏi có bao nhiêu cách xếp hàng lấy xe sao cho không em nào phải chờ để lấy tiền trả lại? (Với giả thiết người giữ xe không có đồng tiền lẻ nào).

**Phân tích - Lời giải**

Đây là một bài toán thuộc loại “hai khả năng”: mỗi em học sinh hoặc có tờ 1000 đồng, hoặc có tờ 2000 đồng. Như vậy, để dễ thấy bản chất bài toán, ta có thể lập tương ứng mỗi hàng học sinh với một dãy gồm hai chữ số $$0, 1$$.

Giả sử ứng với mỗi học sinh có tờ 1000 đồng trong hàng, ta viết số $$0$$; ứng với học sinh có tờ 2000 đồng, ta viết số $$1$$. Như vậy, mỗi hàng học sinh tương ứng một dãy gồm $$k$$ chữ số $$0$$, $$m$$ chữ số $$1$$. Để tồn tại cách xếp mà không có em nào phải chờ lấy tiền trả lại, điều kiện cần là $$k \ge m$$. Cũng tương tự như trong nhiều bài toán tổ hợp khác, khi việc đếm số phần tử thỏa mãn điều kiện bài ra là khó, ta đếm “phần bù” của nó, tức là đếm những phần tử không thỏa mãn điều kiện bài ra. Bằng cách đó, ở đây ta sẽ xét xem có bao nhiêu hàng mà có học sinh nào đó đến lượt mình phải chờ lấy tiền trả lại.

Theo cách tương ứng của chúng ta, một hàng như vậy sẽ tương ứng một - một với một dãy gồm $$k$$ số $$0$$, $$m$$ số $$1$$, trong đó tồn tại vị trí $$2s + 1$$ sao cho tại đó có số $$1$$, đồng thời ở $$2s$$ vị trí đầu, số chữ số $$0$$ và số chữ số $$1$$ là như nhau. Ta gọi một hàng như vậy là “hàng xấu”.

Nếu bạn là người giữ xe thì bạn sẽ làm thế nào trong tình huống đó? Hiển nhiên là gọi thêm một bạn nào đó có tờ 1000 đồng lên đứng trước hàng! Phương pháp “thực tiễn” này gợi cho ta lập tương ứng mỗi hàng xấu gồm $$k$$ chữ số $$0$$, $$m$$ chữ số $$1$$ với một hàng gồm $$k + 1$$ chữ số $$0$$, $$m$$ chữ số $$1$$, với chữ số $$0$$ đứng đầu. Đồng thời, trong $$2s + 2$$ vị trí đầu tiên, số chữ số $$0$$ và số chữ số $$1$$ là như nhau.

Nếu ta đổi số $$0$$ thành số $$1$$, số $$1$$ thành số $$0$$ ở $$2s + 2$$ vị trí đầu, một hàng như trên sẽ tương ứng với một hàng gồm $$k + 1$$ chữ số $$0$$, $$m - 1$$ chữ số $$1$$, nhưng với số $$1$$ đứng đầu tiên. Lại bỏ đi số $$1$$ đầu tiên này, ta được một hàng gồm $$k + 1$$ chữ số $$0$$, $$m - 1$$ chữ số $$1$$.

Như vậy, mỗi hàng xấu gồm $$k$$ chữ số $$0$$, $$m$$ chữ số $$1$$ sẽ được tương ứng với một hàng gồm $$k + 1$$ chữ số $$0$$, $$m - 1$$ chữ số $$1$$ theo cách trên đây.

Dễ thấy rằng, tương ứng như trên là một - một. Thật vậy, xét một hàng tùy ý gồm $$k + 1$$ chữ số $$0$$, $$m - 1$$ chữ số $$1$$. Ta thêm số $$1$$ vào đầu hàng, để được hàng gồm $$k + 1$$ chữ số $$0$$, $$m$$ chữ số $$1$$. Do điều kiện $$k \ge m$$ nên trong hàng này phải tồn tại vị trí $$(2s + 2)$$ mà từ đó trở lên, số số $$0$$ bằng số số $$1$$. Ta đổi số $$0$$ thành số $$1$$ và ngược lại ở các vị trí từ đó trở lên, để được hàng gồm $$k + 1$$ chữ số $$0$$, $$m$$ chữ số $$1$$, với số $$0$$ đứng đầu. Bỏ số $$0$$ đầu tiên này, ta nhận được một hàng xấu.

Từ những tương ứng trên suy ra rằng, số các hàng xấu gồm $$k$$ chữ số $$0$$, $$m$$ chữ số $$1$$ bằng số các hàng (tùy ý) với $$k + 1$$ chữ số $$0$$, $$m - 1$$ chữ số $$1$$, tức là bằng $$C_{m+k}^{k+1}$$.

Như vậy, số cách xếp hàng sao cho không học sinh nào phải chờ lấy tiền trả lại là:

$$C_{m+k}^k - C_{m+k}^{k+1}.$$

### Bài toán 5

Có $$2k$$ học sinh có chiều cao khác nhau đôi một. Người ta muốn xếp họ thành hai hàng ngang, sao cho trong mỗi hàng, chiều cao của học sinh giảm dần, và ở mỗi vị trí, em đứng hàng trước cao hơn em đứng hàng sau. Hỏi có bao nhiêu cách xếp hàng thỏa mãn yêu cầu?

**Phân tích - Lời giải.**

Thoạt nhìn thì đây là bài toán khác hẳn với bài toán trên. Tuy nhiên, nếu ta đã nắm vững nguyên tắc “hai khả năng” thì thấy cả hai bài thuộc cùng một loại. Thật vậy, vấn đề ở đây chỉ là xếp học sinh vào một trong hai hàng.

Với quan niệm như trên, ta cho mỗi em đứng hàng trước cầm một tấm biển ghi số “0”, mỗi em hàng sau cầm tấm biển ghi số “1”.

Sau đó cho tất cả $$2k$$ em xếp lại thành một hàng dọc theo thứ tự chiều cao giảm dần. Làm như vậy, ta được một dãy gồm $$k$$ chữ số $$0$$, $$k$$ chữ số $$1$$.

Dễ thấy rằng, một cách xếp hàng thỏa mãn điều kiện bài ra chính là một cách xếp hàng sao cho tại mỗi vị trí $$2s + 1$$, số số $$0$$ từ vị trí đầu tiên đến đó phải lớn hơn hay bằng $$s + 1$$.

Theo Bài toán 4, số cách xếp hàng thỏa mãn bài ra là:

$$C_{2k}^k - C_{2k}^{k+1} = \frac{(2k)!}{k!(k+1)!}.$$

*(Còn tiếp)*
