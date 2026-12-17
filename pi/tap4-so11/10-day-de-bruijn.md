---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "day-de-bruijn"
section: "Học cùng Pi"
title: "Dãy De Bruijn"
author: "J. H. van Lint và J. M. Wilson (Người dịch: Nguyễn Xuân Thọ, Đại học Bách khoa Hà Nội)"
pages: "39-41"
lang: vi
permalink: /pi/tap4-so11/day-de-bruijn/
---

*Dựa theo “A course in combinatorics”.*

*LTS. Bài viết sau đây giới thiệu một số kết quả về các dãy De Bruijn nhằm bổ sung cho bài viết “Toán học và ảo thuật”.*

Ta xét bài toán sau:

*Xếp các số $$0$$ và $$1$$ trên hình tròn theo chiều kim đồng hồ sao cho mỗi dãy nhị phân có độ dài $$4$$ xuất hiện đúng một lần.*

Chú ý rằng có tất cả $$16$$ dãy nhị phân có độ dài $$4$$. Liệu một cách xếp thỏa mãn yêu cầu trên có tồn tại, và nếu tồn tại thì có bao nhiêu cách xếp như vậy?

![Hình 1: Một lời giải của bài toán nêu ở đầu bài viết](/public/pi/tap4-so11/figures/fig22-de-bruijn-ring16.svg)

*Hình 1: Một lời giải của bài toán nêu ở đầu bài viết.*

Hình 1 cho ta một cách xếp. Cả hai câu hỏi trên được giải quyết bởi nhà toán học De Bruijn vào năm 1946 [1]. Đó là lý do vì sao những đồ thị và dãy nhị phân mà ta xét dưới đây được gọi là *đồ thị De Bruijn* và *dãy De Bruijn*.

Xét đồ thị có hướng sau (gọi là $$G_4$$), với các đỉnh là tất cả các dãy nhị phân có độ dài $$3$$ và các cạnh (có hướng) đi từ đỉnh $$x_1 x_2 x_3$$ tới các đỉnh $$x_2 x_3 0$$ và $$x_2 x_3 1$$.

![Đồ thị G_4](/public/pi/tap4-so11/figures/fig23-de-bruijn-g4.svg)

*Đồ thị $$G_4$$.*

Cạnh $$(x_1 x_2 x_3, x_2 x_3 x_4)$$ được đánh số $$e_j$$ nếu $$x_1 x_2 x_3 x_4$$ là biểu diễn nhị phân của số nguyên $$j$$. Đồ thị có khuyên tại các đỉnh $$000$$ và $$111$$. Như ta thấy, đồ thị $$G_4$$ có một chu trình Euler vì liên thông và mỗi đỉnh có hai cạnh đi vào và hai cạnh đi ra. Mỗi chu trình Euler như vậy sẽ cho ta một dãy nhị phân độ dài $$16$$ thỏa mãn yêu cầu của bài toán. Mỗi dãy nhị phân như vậy được gọi là một dãy De Bruijn. Ví dụ, chu trình $$000 \to 000 \to 001 \to 011 \to 111 \to 111 \to 110 \to 100 \to 001 \to 010 \to 101 \to 011 \to 110 \to 101 \to 010 \to 100 \to 000$$ tương ứng với dãy $$0000111100101101$$ (đọc theo vòng tròn).

Cho số nguyên dương $$n \ge 4$$. Ta xây dựng đồ thị có hướng $$G_n$$ với đỉnh là các dãy nhị phân độ dài $$n - 1$$ theo cách tương tự (do đó $$G_n$$ sẽ có $$2^n$$ cạnh).[^1] Đồ thị $$G_4$$ được biểu diễn trong Hình 2.

Gọi $$\phi(G)$$ là số chu trình Euler của đồ thị $$G$$. Khi đó, số dãy De Bruijn ứng với số nguyên dương $$n$$ là $$\phi(G_n)$$.

Với mỗi đồ thị có hướng $$G$$ thỏa mãn mỗi đỉnh có hai cạnh đi vào và hai cạnh đi ra, ta xây dựng đồ thị $$G^*$$ như sau:

(i) mỗi cạnh của $$G$$ ứng với một đỉnh của $$G^*$$,

(ii) với mọi cặp đỉnh $$a$$ và $$b$$ của $$G^*$$, có một cạnh từ $$a$$ tới $$b$$ (trong $$G^*$$) nếu và chỉ nếu trong $$G$$, cạnh tương ứng với $$a$$ có điểm cuối là điểm đầu của cạnh tương ứng với $$b$$.

Khi đó $$G_n^* = G_{n+1}$$.[^2]

Công thức tổng quát cho $$\phi(G_n)$$ là một hệ quả của định lý sau [1].

**Định lý 1.** *Cho $$G$$ là một đồ thị có hướng thỏa mãn mỗi đỉnh có hai cạnh đi vào và hai cạnh đi ra. Nếu $$G$$ có $$m$$ đỉnh thì $$\phi(G^*) = 2^{m-1} \phi(G)$$.*

*Chứng minh.* Ta chứng minh bằng quy nạp theo $$m$$.

Nếu $$m = 1$$ thì $$G$$ chỉ có một đỉnh $$p$$ và $$2$$ khuyên từ $$p$$ đến $$p$$ và $$G^* = G_2$$. Khi đó, $$\phi(G) = \phi(G^*) = 1$$. Vậy khẳng định đúng với $$m = 1$$.

Giả sử khẳng định đã đúng đến $$m - 1$$. Xét $$G$$ là một đồ thị có hướng gồm $$m$$ đỉnh, thỏa mãn mỗi đỉnh có hai cạnh đi vào và hai cạnh đi ra, và có $$\phi(G)$$ chu trình Euler.

Ta chỉ xét trường hợp đồ thị $$G$$ liên thông. Trường hợp $$G$$ không liên thông được dành lại cho bạn đọc.[^3]

*(a)* Nếu ở mọi đỉnh của $$G$$ đều có một khuyên, thì $$G$$ gồm một chu trình $$p_1 \to p_2 \to \dots \to p_m \to p_1$$ và một khuyên ở mỗi đỉnh $$p_i$$. Đặc biệt, $$\phi(G) = 1$$.

Gọi $$a_i$$ là cạnh khuyên tại $$p_i$$ và $$b_i$$ là cạnh $$p_i \to p_{i+1}$$. Khi đó, $$G^*$$ gồm các đỉnh $$a_i, b_i$$; các cạnh $$a_i \to b_i$$, $$b_i \to a_{i+1}$$, $$b_i \to b_{i+1}$$ và các khuyên tại $$a_i$$. Hình 3 mô tả một phần của $$G^*$$.

![Hình 3: Minh họa chứng minh của Định lý 1, trường hợp (a)](/public/pi/tap4-so11/figures/fig24-thm1-case-a.svg)

*Hình 3: Minh họa chứng minh của Định lý 1, trường hợp (a).*

Một chu trình trong $$G^*$$ có hai cách để đi từ $$b_i$$ đến $$b_{i+1}$$. Do đó $$\phi(G^*) = 2^{m-1}$$, khẳng định đúng.

*(b)* Giả sử $$G$$ có một đỉnh $$x$$ mà tại đó không có khuyên. Gọi $$p, q, r, s$$ là các cạnh kề của $$x$$ (Hình 4, có thể một vài đỉnh trong các đỉnh $$a, b, c, d$$ trùng nhau).

![Hình 4: Minh họa chứng minh của Định lý 1, trường hợp (b)](/public/pi/tap4-so11/figures/fig25-thm1-case-b.svg)

*Hình 4: Minh họa chứng minh của Định lý 1, trường hợp (b).*

Từ đồ thị $$G$$, ta xây dựng một đồ thị mới $$G_1$$ bằng cách xóa đi đỉnh $$x$$ và đồng nhất $$p$$ với $$r$$, $$q$$ với $$s$$. Tương tự, $$G_2$$ được tạo từ $$G$$ bằng cách xóa $$x$$ và đồng nhất $$p$$ với $$s$$, $$q$$ với $$r$$. Khi đó, ta có thể đồng nhất mỗi chu trình Euler trong $$G$$ trong đó $$r$$ (tương ứng: $$s$$) là cạnh liền sau $$p$$ với một chu trình Euler trong $$G_1$$ (tương ứng: $$G_2$$). Từ đó:

$$\phi(G) = \phi(G_1) + \phi(G_2). \qquad (1)$$

Có ba loại chu trình Euler khác nhau trong $$G^*$$, phụ thuộc vào hai đường đi rời $$r$$ và quay lại $$p$$ và $$q$$: hoặc cả hai cùng đi đến $$p$$, hoặc cả hai cùng đến $$q$$, hoặc một tới $$p$$ và một tới $$q$$. Ta chỉ xét một trường hợp ở đây, hai trường hợp còn lại được để lại cho bạn đọc.[^4]

Trong Hình 5, ta xét trường hợp đường đi $$1$$ đi từ $$r$$ tới $$p$$, đường đi $$2$$ đi từ $$s$$ tới $$q$$, đường đi $$3$$ đi từ $$s$$ tới $$p$$, đường $$4$$ đi từ $$r$$ tới $$q$$.

![Hình 5 và Hình 6: Minh họa chứng minh của Định lý 1, trường hợp (b)](/public/pi/tap4-so11/figures/fig26-thm1-euler-cycles.svg)

Kết hợp với $$4$$ cạnh từ $$p, q$$ tới $$r, s$$, ta được $$4$$ chu trình Euler trong $$G^*$$:

```text
1, pr, 4, qs, 3, ps, 2, qr
1, ps, 2, qr, 4, qs, 3, pr
1, ps, 3, pr, 4, qs, 2, qr
1, ps, 2, qs, 3, pr, 4, qr.
```

Cũng các đường đi $$1, 2, 3, 4$$ này tạo thành $$2$$ chu trình Euler trong $$G_1^*$$ và $$G_2^*$$, xem Hình 6.

Trong hai trường hợp còn lại, ta cũng tìm được $$2$$ chu trình Euler trong $$G_1^*$$ và $$G_2^*$$, tương ứng với $$4$$ chu trình Euler trong $$G^*$$. Suy ra:

$$\phi(G^*) = 2\big(\phi(G_1^*) + \phi(G_2^*)\big). \qquad (2)$$

Từ $$(1)$$, $$(2)$$ và giả thiết quy nạp đối với $$G_1$$ và $$G_2$$, ta có $$\phi(G^*) = 2^{m-1}\phi(G)$$.

Bây giờ ta có thể trả lời câu hỏi có bao nhiêu chu trình Euler trong một đồ thị De Bruijn.

**Định lý 2.** *Đồ thị $$G_n$$ có chính xác $$2^{2^{n-1} - n}$$ chu trình Euler.*

*Chứng minh.* Định lý 2 đúng với $$n = 2$$. Do $$G_n^* = G_{n+1}$$, Định lý 2 được suy ra theo quy nạp từ Định lý 1.

## Bài tập

**Bài 1:** Chứng minh các khẳng định $$G_n$$ có $$2^n$$ cạnh và $$G_n^* = G_{n+1}$$.

**Bài 2:** Hoàn thành chứng minh của Định lý 1 trong các trường hợp còn lại.

**Bài 3:** *(Thuật toán xây dựng dãy De Bruijn)* Cho $$m = 2^n - 1$$. Chứng minh thuật toán sau cho phép ta xây dựng một dãy De Bruijn $$a_0, a_1, \dots, a_m$$. Ta bắt đầu với $$a_0 = a_1 = \dots = a_{n-1} = 0$$. Với mỗi $$k > n$$, gọi $$a_k$$ là giá trị lớn nhất trong $$\{0, 1\}$$ sao cho dãy $$(a_{k-n+1}, \dots, a_{k-1}, a_k)$$ chưa hề xuất hiện như một dãy con trong dãy $$(a_0, a_1, \dots, a_{k-1})$$. Dãy số được xây dựng như trên được gọi là một dãy *Ford*. Chứng minh thuật toán ở trên cho ta một dãy De Bruijn.

### Tài liệu

1. N. D. Bruijn, *A combinatoric problem*, Proc. Koninklijke Nederlandse Akademie V. Wetenschappen. **49** (1946): 758–764.
2. J. H. van Lint and R. M. Wilson, *A Course in Combinatorics*, 2nd ed, Cambridge University Press (2001).

[^1]: Xem Bài tập 1.
[^2]: Xem Bài tập 1.
[^3]: Xem Bài tập 2.
[^4]: Xem Bài tập 2.
