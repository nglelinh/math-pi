---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "mot-bai-toan-cua-henri-cartan"
section: "Giải toán cùng bạn"
title: "Một bài toán của Henri Cartan"
author: "Hà Huy Khoái"
pages: "19-21"
lang: vi
permalink: /pi/tap2-so02/mot-bai-toan-cua-henri-cartan/
---

Tôi từng mang bài toán sơ cấp sau đây ra "đố", và chưa thấy bạn nào giải được. Có lần tôi cũng đố một chuyên gia nước ngoài, người nhiều năm là thành viên của Ban biên soạn Short List cho các kỳ IMO, và năm sau gặp lại, ông ấy xin tôi lời giải! Nói thế để thấy bài toán không hề dễ. Vậy nhưng khi cho lời giải thì ai cũng thấy không cần quá 5 phút để hiểu nó! Đúng là "quả trứng của Colomb".

**Bài toán.** Giả sử $$n$$ là số nguyên dương tuỳ ý, $$P_1, P_2, \ldots, P_n$$ là $$n$$ điểm tuỳ ý trên mặt phẳng. Chứng minh rằng có thể chọn được không quá $$n$$ hình tròn, có tổng các bán kính nhỏ hơn $$6$$, sao cho hợp của chúng chứa tất cả các điểm $$M$$ trên mặt phẳng mà tích các khoảng cách $$M P_i$$, $$i = 1, 2, \ldots, n$$, nhỏ hơn $$1$$.

Cái khó của bài toán chính là ở chỗ các điểm $$P_i$$ có thể chọn tuỳ ý, vậy mà tập hợp các điểm $$M$$ thoả mãn bài ra lại luôn chứa trong hợp của không quá $$n$$ hình tròn có tổng bán kính nhỏ hơn $$6$$ — một số cố định không phụ thuộc $$n$$.

## Phân tích các trường hợp đơn giản

Rõ ràng, nếu các điểm đã cho "đứng chụm vào một chỗ" thì rất dễ xử lý: nếu tồn tại đường tròn $$C_1$$ bán kính $$r < 3$$ sao cho mọi điểm $$P_i$$ đều nằm bên trong đường tròn, thì ta chỉ việc xét đường tròn $$C$$ đồng tâm với $$C_1$$ và có bán kính bằng $$6$$. Khi đó mọi điểm $$M$$ thoả mãn bài ra đều nằm trọn bên trong $$C$$. Thật vậy, nếu điểm $$M$$ nằm ngoài $$C$$, thì với mỗi $$i = 1, 2, \ldots, n$$, ta đều có:

$$M P_i \ge M C_0 - C_0 P_i > 6 - r > 3,$$

nên tích các $$M P_i$$ lớn hơn $$1$$.

![Hình tròn C chứa n điểm](/public/pi/tap2-so02/figures/cartan-hinh-01-hinh-tron.svg)

Tiếp theo, giả sử có hình tròn $$C$$ bán kính $$3 \cdot \frac{n-1}{n}$$ chứa $$n - 1$$ điểm $$P_i$$, điểm còn lại được chứa trong đường tròn $$C'$$ bán kính $$3 \cdot \frac{1}{n}$$. Khi đó chỉ cần lấy đường tròn $$C_1$$ đồng tâm với $$C$$ bán kính $$6 \cdot \frac{n-1}{n}$$ và $$C_2$$ đồng tâm với $$C'$$ bán kính $$6 \cdot \frac{1}{n}$$. Nếu $$M$$ nằm ngoài cả $$C_1$$ và $$C_2$$ thì tích các khoảng cách từ $$M$$ đến các điểm $$P_i$$ sẽ lớn hơn:

$$\left(\frac{3}{n}\right) \cdot \left(3 \cdot \frac{n-1}{n}\right)^{n-1} = \left(\frac{3}{n}\right)^n (n - 1)^{n-1} > 1$$

với mọi số nguyên $$n \ge 2$$ (dễ chứng minh bằng quy nạp).

![Hai hình tròn C1 và C2](/public/pi/tap2-so02/figures/cartan-hinh-02-hai-hinh-tron.svg)

## Trường hợp tổng quát

Nếu không tồn tại hình tròn nào bán kính $$3 \cdot \frac{n-1}{n}$$ chứa được $$n - 1$$ điểm đã cho, ta xây dựng các hình tròn như sau:

- Gọi $$\lambda_1$$ là số nguyên lớn nhất sao cho tồn tại hình tròn $$C_1$$ bán kính $$r_1 = 3 \frac{\lambda_1}{n}$$ chứa $$\lambda_1$$ điểm đã cho.
- Gọi $$\lambda_2$$ là số nguyên lớn nhất sao cho tồn tại hình tròn $$C_2$$ bán kính $$r_2 = 3 \frac{\lambda_2}{n}$$ chứa $$\lambda_2$$ điểm trong số $$n - \lambda_1$$ điểm còn lại, và không chứa điểm nào thuộc $$C_1$$.
- Tiếp tục quá trình, ta nhận được các hình tròn $$C_1, C_2, \ldots, C_a$$ với bán kính tương ứng $$r_1 \ge r_2 \ge \cdots \ge r_a$$, sao cho mỗi điểm $$P_i$$ thuộc đúng một hình tròn, và:

$$a \le n, \qquad \sum_{i=1}^{a} r_i = \frac{3}{n} \sum_{i=1}^{a} \lambda_i = 3.$$

Xét các hình tròn $$K_1, K_2, \ldots, K_a$$ trong đó $$K_i$$ đồng tâm với $$C_i$$ và có bán kính $$2 r_i$$. Tổng các bán kính của các hình tròn $$K_i$$ bằng $$6$$. (Chú ý: để tổng bán kính thực sự *nhỏ hơn* $$6$$, có thể lấy bán kính của $$K_i$$ nhỏ hơn một chút hoặc giảm nhẹ hệ số $$3$$ thành $$3 - \varepsilon$$; về mặt cấu trúc chứng minh hoàn toàn tương tự).

Ta cần chứng minh rằng nếu $$M$$ nằm ngoài tất cả các hình tròn $$K_i$$ thì:

$$M P_1 \cdot M P_2 \cdots M P_n > 1.$$

**Nhận xét 1.** Giả sử với số nguyên dương $$\lambda < n$$ nào đó, tồn tại hình tròn $$S$$ bán kính $$3 \frac{\lambda}{n}$$ chứa $$k \ge \lambda$$ điểm đã cho, thì ít nhất một trong các điểm đó phải thuộc một hình tròn $$C_i$$ nào đó với bán kính $$r_i \ge 3 \frac{\lambda}{n}$$.

**Nhận xét 2.** Giả sử $$\lambda$$ là số nguyên dương, $$\lambda \le n$$, $$M$$ là một điểm nằm ngoài tất cả các hình tròn $$K_i$$. Gọi $$S_\lambda$$ là hình tròn tâm tại $$M$$, bán kính $$R = 3 \frac{\lambda}{n}$$. Khi đó $$S_\lambda$$ chứa bên trong nó không quá $$\lambda - 1$$ điểm đã cho.

*Chứng minh Nhận xét 2.* Giả sử điểm $$P_j$$ nằm bên trong $$S_\lambda$$ và đồng thời thuộc hình tròn $$C_i$$. Khi đó $$S_\lambda$$ và $$C_i$$ giao nhau, nên khoảng cách $$d$$ giữa hai tâm thỏa mãn $$d < R + r_i$$. Vì $$M$$ nằm ngoài $$K_i$$ nên $$2 r_i \le d$$, suy ra $$r_i < R = 3 \frac{\lambda}{n}$$. Theo Nhận xét 1, $$S_\lambda$$ không thể chứa bên trong nó nhiều hơn $$\lambda - 1$$ điểm trong số các điểm $$P_i$$.

Áp dụng Nhận xét 2:
- Không có điểm $$P_i$$ nào nằm trong $$S_1$$ (bán kính $$\frac{3}{n}$$).
- Có không quá $$1$$ điểm nằm trong $$S_2$$ (bán kính $$\frac{6}{n}$$).
- Có không quá $$\lambda - 1$$ điểm nằm trong $$S_\lambda$$ (bán kính $$\frac{3\lambda}{n}$$).

Như vậy, nếu sắp xếp các điểm theo khoảng cách tăng dần đến $$M$$, tích các khoảng cách từ $$M$$ đến các điểm $$P_1, P_2, \ldots, P_n$$ không nhỏ hơn:

$$\frac{3}{n} \cdot \frac{6}{n} \cdot \frac{9}{n} \cdots \frac{3n}{n} = \frac{n! \, 3^n}{n^n}.$$

**Nhận xét 3.** Với mọi số nguyên dương $$k$$, ta có:

$$\frac{k! \, 3^k}{k^k} > 1.$$

*Chứng minh.* Với $$k = 1$$, bất đẳng thức đúng ($$3 > 1$$). Giả sử đúng với $$k$$, ta có:

$$\frac{(k+1)! \, 3^{k+1}}{(k+1)^{k+1}} = \frac{k! \, 3^k}{k^k} \cdot \frac{3}{\left(1 + \frac{1}{k}\right)^k} > 1 \cdot \frac{3}{e} > 1,$$

vì $$\left(1 + \frac{1}{k}\right)^k < e < 3$$ với mọi số nguyên dương $$k$$.

Như vậy, bài toán đặt ra đã được giải quyết trọn vẹn.

---

Trên đây là một bài toán mà lời giải hoàn toàn sơ cấp, nhưng lại là phần quan trọng nhất trong bài báo kinh điển của **Henri Cartan** (1904–2008): *Sur un théorème d'André Bloch*, *Comptes Rendus de l'Académie des Sciences de Paris* **186**, 624–626 (1928). Kết quả này được ứng dụng để đưa đến những định lý nổi tiếng trong giải tích phức về sự xác định các hàm và ánh xạ phân hình qua ảnh ngược của chúng. Phiên bản 3 chiều của bài toán cũng được dùng để nghiên cứu các điện tích.
