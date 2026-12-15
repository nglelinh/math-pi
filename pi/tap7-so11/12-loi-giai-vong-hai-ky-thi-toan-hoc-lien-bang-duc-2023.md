---
layout: pi_article
issue_slug: "tap7-so11"
section: "Các kỳ thi Toán"
title: "Lời giải vòng hai kỳ thi toán học liên bang Đức 2023"
author: "Nguyễn Mạnh Toàn"
pages: "42–46"
lang: vi
permalink: /pi/tap7-so11/loi-giai-vong-hai-ky-thi-toan-hoc-lien-bang-duc-2023/
---

*Nguyễn Mạnh Toàn (Khoa Toán Đại học Osnabrueck, CHLB Đức)*

Trong chuyên mục này, chúng tôi sẽ trình bày Lời giải của các bài toán trong vòng hai kỳ thi toán học liên bang Đức năm 2023, đăng trong số báo 9/2023.

## Câu 1

Tìm ước chung lớn nhất của tất cả các số có dạng $$p^6 - 7p^2 + 6$$ với $$p$$ chạy trên tập tất cả các số nguyên tố và $$p \ge 11$$.

### Lời giải

Đặt $$f(p) := p^6 - 7p^2 + 6$$. Gọi $$a$$ là ước chung lớn nhất (ƯCLN) của tất cả các $$f(p)$$ với $$p$$ nguyên tố và $$p \ge 11$$. Ta sẽ chứng minh rằng $$a = 2^5 \times 3 \times 7$$.

Thật vậy, theo định lý Fermat nhỏ thì $$7 \mid p^6 - 1$$ với mọi số nguyên $$7 \nmid p$$. Do đó, $$7 \mid p^6 - 1 - 7p^2 + 7 = f(p)$$ với mọi $$p$$ như trên và ta có $$7 \mid a$$.

Mặt khác,

$$f(p) = (p^2 - 1)(p^2 - 2)(p^2 + 3) \equiv (p^2 - 1)(p^2 - 2)p^2 \equiv 0 \pmod{3}$$

do $$p^2, p^2 - 1, p^2 - 2$$ là ba số nguyên liên tiếp. Như vậy, $$3 \mid f(p)$$ với mọi $$p$$ và ta thu được $$3 \mid a$$.

Hơn nữa, do $$p$$ nguyên tố và $$p \ge 11$$ nên $$p$$ là số lẻ. Đặt $$p = 2k + 1$$, ta có

$$\begin{aligned}
f(p) &= (p^2 - 1)(p^2 - 2)(p^2 + 3) \\
&= (4k^2 + 4k)(4k^2 + 4k - 1)(4k^2 + 4k + 4) \\
&= 16k(k+1)(4k^2 + 4k - 1)(k^2 + k + 1).
\end{aligned}$$

Vì $$2 \mid k(k+1)$$ với mọi $$k \in \mathbb{Z}$$ nên $$2 \times 16 = 32 = 2^5 \mid f(p)$$. Bởi vậy $$2^5 \mid a$$.

Do $$2^5, 3$$ và $$7$$ đôi một nguyên tố cùng nhau nên

$$2^5 \times 3 \times 7 \mid a. \qquad (1)$$

Mặt khác, vì $$f(11) = 1770720 = 2^5 \times 3 \times 5 \times 7 \times 17 \times 31$$ và $$f(13) = 4825632 = 2^5 \times 3 \times 7 \times 43 \times 167$$ nên

$$a \mid \operatorname{ƯCLN}(f(11), f(13)) = 2^5 \times 3 \times 7. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ ta thu được $$a = 2^5 \times 3 \times 7$$.

## Câu 2

Trên một hòn đảo địa hình đồi núi có $$2023$$ điểm quan sát. Từ mỗi điểm quan sát có thể nhìn thấy ít nhất $$42$$ điểm quan sát khác. Với hai điểm quan sát bất kỳ $$X$$ và $$Y$$, luôn tồn tại một số nguyên dương $$n$$ và các điểm quan sát $$A_1, A_2, \dots, A_{n+1}$$ sao cho $$A_1 = X$$, $$A_{n+1} = Y$$ và mỗi cặp điểm liền kề $$A_i$$ với $$A_{i+1}$$ có thể quan sát được lẫn nhau với $$i = 1, 2, \dots, n$$. Số $$n$$ nhỏ nhất như vậy được gọi là khoảng cách quan sát (Sichtabstand). Xác định khoảng cách quan sát lớn nhất có thể có giữa hai cặp điểm quan sát thỏa mãn những điều kiện ở trên.

### Lời giải

Ta sẽ chứng minh rằng khoảng cách quan sát lớn nhất có thể là $$140$$.

Với hai điểm quan sát $$X, Y$$ trong bài, ta nói $$A_1, \dots, A_{n+1}$$ là các điểm thuộc *chuỗi quan sát* độ dài $$n$$ nối $$X$$ và $$Y$$. Để tìm một chuỗi quan sát có độ dài nhỏ nhất, ta chỉ cần xét trường hợp mỗi điểm quan sát trong chuỗi xuất hiện đúng một lần. Vì chỉ có hữu hạn điểm quan sát nên độ dài các chuỗi quan sát là hữu hạn (bị chặn trên bởi $$2022$$). Như vậy giữa tất cả các chuỗi quan sát nối $$X$$ và $$Y$$ luôn tồn tại chuỗi quan sát có độ dài ngắn nhất, và độ dài này chính là khoảng cách quan sát được định nghĩa ở trên. Do chỉ có hữu hạn các cặp điểm quan sát, tồn tại một cặp điểm có khoảng cách quan sát lớn nhất.

Cho trước một hệ thống tùy ý $$M$$ gồm $$2023$$ điểm quan sát thỏa mãn yêu cầu của bài toán. Chọn $$X \in M$$ bất kỳ và gọi $$M_i$$ tập các điểm quan sát có khoảng cách quan sát $$i$$ tới $$X$$. Ta cũng sẽ đặt $$M_0 = \{X\}$$. Do với bất kỳ $$Y \in M$$ luôn tồn tại một chuỗi quan sát nối $$X$$ và $$Y$$ nên các tập $$M_i$$ lập nên một phân hoạch của $$M$$. Nói cách khác, $$M = \bigcup_i M_i$$ và $$M_i \cap M_j = \emptyset$$ nếu $$i \neq j$$.

Gọi $$n(X)$$ là chỉ số sao cho $$M_{n(X)} \neq \emptyset$$ và $$M_i = \emptyset$$ với mọi $$i > n(X)$$. Bằng định nghĩa, với mỗi $$Y \in M_{n(X)}$$ luôn tồn tại chuỗi quan sát ngắn nhất $$A_1, \dots, A_{n(X)+1}$$ với $$A_1 = X$$ và $$A_{n(X)+1} = Y$$. Rõ ràng $$A_i, A_{i+1}, \dots, A_j$$ cũng là chuỗi quan sát ngắn nhất giữa $$A_i$$ và $$A_j$$ với mọi $$1 \le i < j \le n(X) + 1$$. Nói riêng, $$A_i \in M_{i-1}$$ và ta có $$M_i \neq \emptyset$$ với mọi $$i \le n(X)$$.

Hơn nữa, từ mỗi điểm trong $$M_i$$ chỉ có thể quan sát được các điểm trong $$M_{i-1}, M_i$$ và $$M_{i+1}$$. Thật vậy, nếu từ $$V \in M_i$$ quan sát được $$W \in M_j$$ với $$j \le i - 2$$ thì $$V \in M_{j+1}$$. Do đó, $$V \in M_i \cap M_{j+1}$$. Điều này vô lý vì $$M_i \cap M_{j+1} = \emptyset$$ do $$j + 1 \neq i$$. Tương tự, từ $$V \in M_i$$ quan sát được $$W \in M_j$$ với $$j \ge i + 2$$ cũng dẫn đến mâu thuẫn. Vì từ mỗi $$V \in M_i$$ có thể quan sát được ít nhất $$42$$ điểm khác và các điểm này nằm trong $$M_{i-1}, M_i, M_{i+1}$$ nên

$$\lvert M_{i-1} \cup M_i \cup M_{i+1} \rvert \ge 43.$$

Từ $$X \in M_0$$ chỉ quan sát được các điểm trong $$M_1$$ và từ $$Y \in M_{n(X)}$$ chỉ quan sát được các điểm từ $$M_{n(X)}$$ và $$M_{n(X)-1}$$ nên

$$\lvert M_0 \cup M_1 \rvert \ge 43 \quad \text{và} \quad \lvert M_{n(X)-1} \cup M_{n(X)} \rvert \ge 43.$$

**Khẳng định 1:** *Khoảng cách quan sát lớn nhất không thể lớn hơn $$140$$.*

Thật vậy, nếu $$M_{141} \neq \emptyset$$ thì

$$\begin{aligned}
&\lvert M_0 \cup M_1 \rvert + \lvert M_2 \cup M_3 \cup M_4 \rvert + \lvert M_5 \cup M_6 \cup M_7 \rvert + \dots \\
&\quad + \lvert M_{137} \cup M_{138} \cup M_{139} \rvert + \lvert M_{140} \cup M_{141} \rvert \\
&\ge 43 + 46 \cdot 43 + 43 = 2064 > 2023
\end{aligned}$$

dẫn đến mâu thuẫn.

**Khẳng định 2:** *Tồn tại một hệ thống điểm quan sát sao cho khoảng cách quan sát lớn nhất là $$140$$.*

Thật vậy, xây dựng $$141$$ tập không rỗng $$M_i$$ với $$i = 0, \dots, 140$$ như trong Hình 1, trong đó:

![Hình 1. Hệ thống điểm quan sát với khoảng cách quan sát lớn nhất 140](/public/pi/tap7-so11/figures/fig21-duc-cau2-he-thong-quan-sat.svg)

*Hình 1. Hệ thống điểm quan sát với khoảng cách quan sát lớn nhất 140. Mỗi điểm $$A_i^\bullet$$ thuộc tập $$M_i$$ có thể quan sát được tất cả điểm trong $$M_{i-1}, M_{i+1}$$ cũng như các điểm còn lại trong $$M_i$$.*

- Mỗi tập $$M_{3k}$$ và $$M_{3k+2}$$ với $$k = 0, \dots, 46$$ chỉ chứa một điểm quan sát.
- Mỗi tập $$M_1$$ và $$M_{139}$$ có $$42$$ điểm quan sát.
- Mỗi tập $$M_{3k+1}$$ với $$k = 1, \dots, 45$$ có $$41$$ điểm quan sát.

Độc giả có thể kiểm tra rằng hệ thống này có $$2023$$ điểm quan sát và thỏa mãn điều kiện của bài toán. Ở đó, điểm quan sát duy nhất trong $$M_{140}$$ có khoảng cách quan sát $$140$$ tới điểm quan sát duy nhất trong $$M_0$$.

## Câu 3

Cho tam giác $$ABC$$ với tâm đường tròn nội tiếp $$I$$. Gọi trung điểm của các cạnh $$AC$$ và $$BC$$ lần lượt là $$M_b$$ và $$M_a$$. Gọi giao điểm của đường thẳng $$M_bI$$ với đường thẳng $$BC$$ là $$B'$$ và giao điểm của đường thẳng $$M_aI$$ với đường thẳng $$AC$$ là $$A'$$. Biết rằng hai tam giác $$ABC$$ và $$A'B'C$$ có cùng diện tích. Tìm giá trị có thể của góc $$ACB$$. *(Ghi chú của Tác giả: Trong số 09/2023 chúng tôi đã sai sót khi yêu cầu tìm giá trị lớn nhất có thể của góc $$ACB$$. Thành thật xin lỗi các độc giả của Pi.)*

![Hình vẽ đề bài Câu 3](/public/pi/tap7-so11/figures/fig22-duc-cau3-de-bai.svg)

### Lời giải

Gọi độ dài các cạnh $$AB, BC$$ và $$CA$$ lần lượt là $$c, a, b$$. Đặt $$\gamma := \angle ACB$$. Ta sẽ chứng minh rằng $$\gamma = 60^\circ$$.

Thật vậy, từ $$M_a$$ vẽ đường thẳng song song với $$AC$$ và cắt $$CI$$ tại $$P$$. Vì $$\angle CPM_a = \angle A'CI = \gamma/2$$ nên tam giác $$CM_aP$$ cân tại $$M_a$$ và ta có $$M_aP = M_aC = a/2 = M_aB$$. Như vậy $$P$$ nằm trên đường tròn tâm $$M_a$$ bán kính $$a/2$$. Từ đó suy ra tam giác $$BPC$$ vuông tại $$P$$ và ta thu được

$$CP = CB\cos(\gamma/2) = a\cos(\gamma/2).$$

![Hình vẽ lời giải Câu 3](/public/pi/tap7-so11/figures/fig23-duc-cau3-loi-giai.svg)

Gọi $$T_a$$ là điểm tiếp xúc của đường tròn nội tiếp tam giác $$ABC$$ với cạnh $$BC$$ thì $$CT_a = (a + b - c)/2$$. Do đó

$$CI = \frac{CT_a}{\cos(\gamma/2)} = \frac{a + b - c}{2\cos(\gamma/2)}$$

và ta có

$$\begin{aligned}
IP = CP - CI &= a\cos(\gamma/2) - \frac{a + b - c}{2\cos(\gamma/2)} \\
&= \frac{2a\cos^2(\gamma/2) - a - b + c}{2\cos(\gamma/2)} \\
&= \frac{a\left[2\cos^2(\gamma/2) - 1\right] - b + c}{2\cos(\gamma/2)} \\
&= \frac{a\cos(\gamma) - b + c}{2\cos(\gamma/2)}.
\end{aligned}$$

Vì $$A'C \parallel M_aP$$ nên theo định lý Thales

$$\begin{aligned}
\frac{CA'}{M_aP} = \frac{CI}{IP} &= \frac{a + b - c}{a\cos(\gamma) - b + c} \\
&= \frac{a + b - c}{a\frac{a^2 + b^2 - c^2}{2ab} - b + c} \\
&= \frac{2b(a + b - c)}{a^2 + b^2 - c^2 - 2b^2 + 2bc} \\
&= \frac{2b(a + b - c)}{a^2 - b^2 - c^2 + 2bc} \\
&= \frac{2b(a + b - c)}{(a + c - b)(a + b - c)} \\
&= \frac{2b}{a + c - b}
\end{aligned}$$

và do đó

$$\frac{CA'}{CB} = \frac{CA'}{2M_aP} = \frac{b}{a + c - b}. \qquad (3)$$

Hoán đổi vai trò của $$A$$ với $$B$$ (do đó $$M_a$$ với $$M_b$$, $$a$$ với $$b$$, $$A'$$ với $$B'$$) ta thu được

$$\frac{CB'}{CA} = \frac{a}{b + c - a}. \qquad (4)$$

Từ giả thiết hai tam giác $$ABC$$ và $$A'B'C$$ có cùng diện tích ta có

$$\frac{CA'}{CB} = \frac{CA}{CB'}.$$

Kết hợp với $$(3)$$ và $$(4)$$ ta nhận được

$$\begin{aligned}
\frac{b}{a + c - b} = \frac{b + c - a}{a} &\Leftrightarrow ab = (a + c - b)(b + c - a) \\
&\Leftrightarrow ab = c^2 - (a - b)^2 \\
&\Leftrightarrow c^2 = a^2 + b^2 - ab.
\end{aligned}$$

Từ hệ thức $$c^2 = a^2 + b^2 - 2ab\cos(\gamma)$$ suy ra $$\cos(\gamma) = \frac{1}{2}$$. Do đó $$\gamma = 60^\circ$$.

## Câu 4

Cho một đa giác đều $$2n$$ cạnh. Trong các đoạn thẳng nối các đỉnh của đa giác (cạnh biên hoặc đường chéo) ta tô $$n$$ đoạn màu đỏ sao cho:

1. Các điểm cuối của các đoạn màu đỏ chính là $$2n$$ đỉnh của đa giác.
2. Không có $$2$$ đoạn màu đỏ nào có độ dài bằng nhau.

Tìm tất cả các số tự nhiên $$n \ge 2$$ sao cho tồn tại một phép tô màu thỏa mãn yêu cầu bên trên.

### Lời giải

Ta sẽ chứng minh rằng một cách tô màu như vậy tồn tại khi và chỉ khi $$n \equiv 0 \pmod{4}$$ hoặc $$n \equiv 1 \pmod{4}$$.

**"$$\Rightarrow$$":** Giả sử tồn tại cách tô màu như vậy. Gọi $$2n$$ đỉnh của đa giác là $$A_1, A_2, \dots, A_{2n}$$, được sắp xếp theo chiều kim đồng hồ. Ta định nghĩa *khoảng cách* $$d(i, j)$$ *giữa hai đỉnh* $$A_i, A_j$$ là số cạnh nằm trên đường đi ngắn nhất dọc theo các cạnh biên của đa giác nối hai đỉnh này. Khoảng cách này sẽ lấy một trong các giá trị trong tập $$\{1, 2, \dots, n\}$$. Chẳng hạn, với $$n = 4$$ như trong Hình 2 thì $$d(1, 4) = 3$$ và $$d(1, 7) = 2$$.

Dễ thấy

$$A_iA_j = 2r\sin\frac{d(i, j)\pi}{2n}$$

với $$r$$ là khoảng cách từ đỉnh đến tâm của đa giác. Do đó, $$A_iA_j > A_rA_s \Longleftrightarrow d(i, j) > d(r, s)$$. Bởi vậy ta có thể thay yêu cầu rằng không có hai đoạn màu đỏ nào có cùng độ dài bằng yêu cầu không có hai cặp đỉnh nào có cùng khoảng cách.

Biểu diễn mỗi cặp đỉnh $$(A_i, A_j)$$ bởi cặp chỉ số $$(i, j)$$. Ta có thể giả sử $$i < j$$. Bài toán đã cho tương đương với việc phân hoạch tập $$2n$$ số tự nhiên $$\{1, 2, \dots, 2n\}$$ thành $$n$$ cặp $$\{(i_k, j_k)\}_{k=1}^n$$ với $$i_k < j_k$$ sao cho tập các khoảng cách $$\{d(i_k, j_k)\}_{k=1}^n$$ là $$\{1, \dots, n\}$$. Ta có

$$d(i_k, j_k) = \begin{cases} j_k - i_k, & \text{nếu } j_k - i_k \le n \\ 2n - j_k + i_k, & \text{nếu } j_k - i_k > n. \end{cases} \qquad (5)$$

Bằng cách hoán đổi $$i_k$$ với $$j_k$$ trong trường hợp $$j_k - i_k > n$$ ta có

$$\sum_{k=1}^n j_k - \sum_{k=1}^n i_k = \sum_{k=1}^n d(i_k, j_k) + 2ns = \sum_{k=1}^n i + 2ns = \frac{n(n+1)}{2} + 2ns, \qquad (6)$$

với $$s$$ là số trường hợp $$j_k - i_k > n$$. Mặt khác,

$$\sum_{k=1}^n j_k + \sum_{k=1}^n i_k = \sum_{k=1}^{2n} i = \frac{2n(2n+1)}{2}. \qquad (7)$$

Từ các phương trình $$(6)$$ và $$(7)$$ ta thu được

$$\sum_{k=1}^n j_k = \frac{n(5n+3)}{4} + ns.$$

Vì $$\sum_{k=1}^n j_k \in \mathbb{N}$$ nên $$\frac{n(5n+3)}{4} \in \mathbb{Z}$$. Từ đó suy ra $$n \equiv 0 \pmod{4}$$ hoặc $$n \equiv 1 \pmod{4}$$.

**"$$\Leftarrow$$":**

*Trường hợp $$n \equiv 0 \pmod{4}$$.* Đặt $$n = 4k$$.

- Với $$k = 1$$ ta có thể tô màu như Hình 2.

![Hình 2. Đa giác đều 8 cạnh](/public/pi/tap7-so11/figures/fig24-duc-cau4-da-giac-8-canh.svg)

*Hình 2. Đa giác đều 8 cạnh.*

- Với $$k \ge 2$$ thì danh sách các đoạn màu đỏ cùng với khoảng cách giữa các đỉnh (phương trình $$(5)$$ với $$2n = 8k$$) được cho trong bảng dưới đây:

| Chỉ số | Cạnh | Khoảng cách |
| :--- | :--- | :--- |
| $$1 \le i \le k$$ | $$(i, 8k+1-i)$$ | $$1, 3, \dots, 2k-1$$ |
| $$i = k+1$$ | $$(k+1, 5k+1)$$ | $$4k$$ |
| $$k+2 \le i \le 2k$$ | $$(i, 8k+2-i)$$ | $$2k+2, 2k+4, \dots, 4k-2$$ |
| $$i = 2k+1$$ | $$(2k+1, 4k+1)$$ | $$2k$$ |
| $$2k+2 \le i \le 3k+1$$ | $$(i, 8k+3-i)$$ | $$4k-1, 4k-3, \dots, 2k+1$$ |
| $$3k+2 \le i \le 4k$$ | $$(i, 8k+2-i)$$ | $$2k-2, \dots, 2$$ |

![Hình 3. Đa giác đều 16 cạnh](/public/pi/tap7-so11/figures/fig25-duc-cau4-da-giac-16-canh.svg)

*Hình 3. Đa giác đều 16 cạnh.*

*Trường hợp $$n \equiv 1 \pmod{4}$$.* Đặt $$n = 4k + 1$$.

- Với $$k = 1$$ ta có thể tô màu như Hình 4.

![Hình 4. Đa giác đều 10 cạnh](/public/pi/tap7-so11/figures/fig26-duc-cau4-da-giac-10-canh.svg)

*Hình 4. Đa giác đều 10 cạnh.*

- Với $$k \ge 2$$ thì danh sách các đoạn màu đỏ cùng với khoảng cách giữa các đỉnh (phương trình $$(5)$$ với $$2n = 8k+2$$) được cho trong bảng dưới đây:

| Chỉ số | Cạnh | Khoảng cách |
| :--- | :--- | :--- |
| $$1 \le i \le k$$ | $$(i, 8k+3-i)$$ | $$1, 3, \dots, 2k-1$$ |
| $$i = k+1$$ | $$(k+1, 5k+3)$$ | $$4k$$ |
| $$k+2 \le i \le 2k$$ | $$(i, 8k+4-i)$$ | $$2k+2, 2k+4, \dots, 4k-2$$ |
| $$i = 2k+1$$ | $$(2k+1, 4k+2)$$ | $$2k+1$$ |
| $$2k+2 \le i \le 3k+1$$ | $$(i, 8k+5-i)$$ | $$4k+1, 4k-1, \dots, 2k+3$$ |
| $$3k+2 \le i \le 4k+1$$ | $$(i, 8k+4-i)$$ | $$2k, \dots, 2$$ |
