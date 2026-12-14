---
layout: pi_article
issue_slug: "tap3-so10"
volume: 3
issue: 10
year: 2019
slug: "dinh-ly-turan"
section: "Học cùng Pi"
title: "Định lý Turan"
author: "Trần Minh Hiền"
pages: "26-36"
lang: vi
permalink: /pi/tap3-so10/dinh-ly-turan/
---

## 1. Mở đầu về đồ thị

Trước tiên, ta hãy nhắc lại một số khái niệm cơ bản về đồ thị.

**Định nghĩa 1.1.** Một đồ thị $$G$$ là một cặp thứ tự $$(V, E)$$ gồm:
- $$V$$ là một tập hợp khác rỗng. Các phần tử của nó được gọi là *đỉnh* của $$G$$.
- $$E = \{(u, v) \mid u, v \in V\}$$ là một tập hợp gồm các cặp không sắp thứ tự của hai đỉnh. Cạnh $$(u, v) \in E$$ đôi khi được ký hiệu đơn giản hơn là $$uv$$.

Khi có một cạnh $$(u, v) \in E$$ thì hai đỉnh $$u$$ và $$v$$ gọi là hai *đỉnh kề nhau*. Trong bài viết này, ta sẽ chỉ quan tâm đến các đồ thị hữu hạn, đơn và vô hướng (tập đỉnh hữu hạn, giữa hai đỉnh phân biệt có không quá một cạnh, và một đỉnh không kề với chính nó).

*Bậc* của một đỉnh $$u$$, ký hiệu là $$d(u)$$, là số đỉnh trong $$V$$ kề với $$u$$:

$$d(u) = \lvert \{v \in V \mid (u, v) \in E\} \rvert.$$

Ta sẽ đề cập đến một số đồ thị đặc biệt sau đây:
1. *Đồ thị đầy đủ.* Một đồ thị được gọi là đầy đủ nếu hai đỉnh bất kỳ của nó đều kề nhau. Kí hiệu $$K_n$$ là đồ thị đầy đủ trên $$n$$ đỉnh. Như vậy, $$K_n$$ có $$\dfrac{n(n - 1)}{2}$$ cạnh.
2. *Đồ thị lưỡng phân.* Một đồ thị $$G$$ được gọi là lưỡng phân nếu tồn tại một phân hoạch tập đỉnh $$V = A \sqcup B$$ sao cho mỗi cạnh của $$G$$ đều nối một đỉnh thuộc $$A$$ với một đỉnh thuộc $$B$$.
3. *Đồ thị lưỡng phân đầy đủ* $$K_{p,q}$$ là đồ thị lưỡng phân trên tập đỉnh $$A \sqcup B$$ với $$\lvert A \rvert = p$$, $$\lvert B \rvert = q$$ sao cho mọi đỉnh của $$A$$ đều kề với mọi đỉnh của $$B$$. Như vậy, $$K_{p,q}$$ có $$pq$$ cạnh.

**Định lý 1.2 (Bổ đề bắt tay).** *Cho đồ thị $$G = (V, E)$$, khi đó*

$$\sum_{v \in V} d(v) = 2\lvert E \rvert.$$

*Chứng minh.* Xét một cạnh $$uv \in E$$. Cạnh $$uv$$ được tính một lần trong $$d(u)$$ và một lần trong $$d(v)$$. Vậy mỗi cạnh được đếm đúng hai lần trong tổng bậc của tất cả các đỉnh.

Với cùng ý tưởng chứng minh trên đây, ta có kết quả sau đây.

**Định lý 1.3.** *Cho đồ thị $$G = (V, E)$$. Khi đó*

$$\sum_{xy \in E} (d(x) + d(y)) = \sum_{x \in V} (d(x))^2.$$

*Chứng minh.* Lấy một đỉnh $$x \in V$$ tùy ý và gọi $$v_1, v_2, \dots, v_n$$ ($$n = d(x)$$) là các đỉnh kề với $$x$$. Với mỗi cạnh $$xv_i \in E$$, vế trái chứa một số hạng $$d(x) + d(v_i)$$. Do đó tại đỉnh $$x$$, đại lượng $$d(x)$$ xuất hiện đúng $$d(x)$$ lần trong vế trái, đóng góp $$d(x) \cdot d(x) = (d(x))^2$$. Cộng theo mọi đỉnh $$x \in V$$ ta có điều phải chứng minh.

---

## 2. Định lý Turan

Ta hãy bắt đầu với phiên bản đặc biệt sau đây của định lý Turan.

**Định lý 2.1 (Mantel).** *Giả sử $$G$$ là một đồ thị gồm $$n$$ đỉnh mà không chứa tam giác ($$K_3$$). Khi đó số cạnh lớn nhất của $$G$$ là $$\left\lfloor \dfrac{n^2}{4} \right\rfloor$$. Hơn nữa, dấu bằng đạt được khi và chỉ khi $$G$$ là đồ thị lưỡng phân đầy đủ $$K_{\lfloor n/2 \rfloor, n - \lfloor n/2 \rfloor}$$.*

Dưới đây là ba cách chứng minh cho Định lý Mantel.

*Cách 1.* Giả sử $$xy \in E$$ là một cạnh của đồ thị $$G$$.

![Chứng minh định lý Mantel theo cách 1](/public/pi/tap3-so10/figures/turan-mantel-c1.svg)

Do $$G$$ không chứa $$K_3$$ nên không có đỉnh nào cùng kề với cả $$x$$ và $$y$$, suy ra

$$(d(x) - 1) + (d(y) - 1) \le n - 2 \implies d(x) + d(y) \le n.$$

Lấy tổng theo tất cả các cạnh của $$G$$, kết hợp Định lý 1.3 và bất đẳng thức Cauchy–Schwarz với Bổ đề bắt tay:

$$\lvert E \rvert \cdot n \ge \sum_{xy \in E} (d(x) + d(y)) = \sum_{v \in V} d^2(v) \ge \frac{1}{\lvert V \rvert}\left(\sum_{v \in V} d(v)\right)^2 = \frac{4\lvert E \rvert^2}{n}.$$

Suy ra $$\lvert E \rvert \le \dfrac{n^2}{4}$$, và do $$\lvert E \rvert$$ là số nguyên nên $$\lvert E \rvert \le \left\lfloor \dfrac{n^2}{4} \right\rfloor$$.

*Cách 2.* Chứng minh bằng quy nạp theo $$n$$. Với $$n = 1, 2$$ bài toán hiển nhiên đúng. Giả sử kết luận đúng đến $$n - 2$$. Xét đồ thị $$G$$ có $$n$$ đỉnh và lấy $$x, y$$ là hai đỉnh kề nhau trong $$G$$. Gọi $$H$$ là phần bù của $$\{x, y\}$$ trong $$G$$.

![Chứng minh định lý Mantel theo cách 2](/public/pi/tap3-so10/figures/turan-mantel-c2.svg)

Trong $$G$$ có:
- Cạnh $$xy$$ ($$1$$ cạnh).
- Các cạnh của $$H$$: vì $$H$$ có $$n - 2$$ đỉnh và không chứa $$K_3$$, theo giả thiết quy nạp $$H$$ có không quá $$\dfrac{(n - 2)^2}{4}$$ cạnh.
- Các cạnh nối $$\{x, y\}$$ với $$H$$: mỗi đỉnh $$v \in H$$ nối với nhiều nhất một trong hai đỉnh $$x, y$$ (nếu nối cả hai sẽ tạo tam giác $$xyv$$), nên có không quá $$n - 2$$ cạnh loại này.

Vậy $$G$$ chứa không quá $$\dfrac{(n - 2)^2}{4} + (n - 2) + 1 = \dfrac{n^2}{4}$$ cạnh.

*Cách 3.* Gọi $$A$$ là một tập độc lập có lực lượng lớn nhất trong $$G$$. Với mọi đỉnh $$x$$, tập $$V(x)$$ các đỉnh kề với $$x$$ là một tập độc lập (nếu có cạnh $$x_1x_2$$ trong $$V(x)$$ thì có tam giác $$xx_1x_2$$). Do tính cực đại của $$A$$, ta có $$d(x) = \lvert V(x) \rvert \le \lvert A \rvert$$.

![Chứng minh định lý Mantel theo cách 3](/public/pi/tap3-so10/figures/turan-mantel-c3.svg)

Gọi $$B = V \setminus A$$. Vì $$A$$ là tập độc lập, mỗi cạnh của $$G$$ đều có ít nhất một đầu mút thuộc $$B$$. Do đó:

$$\lvert E \rvert \le \sum_{x \in B} d(x) \le \sum_{x \in B} \lvert A \rvert = \lvert B \rvert \cdot \lvert A \rvert \le \left(\frac{\lvert A \rvert + \lvert B \rvert}{2}\right)^2 = \frac{n^2}{4}.$$

Khi $$n$$ chẵn, dấu bằng xảy ra khi và chỉ khi $$\lvert A \rvert = \lvert B \rvert = \dfrac{n}{2}$$, $$d(x) = \lvert A \rvert$$ với mọi $$x \in B$$ và $$B$$ không chứa cạnh nào, nghĩa là $$G = K_{n/2, n/2}$$. Tương tự khi $$n$$ lẻ.

---

Kết quả sau đây là mở rộng tự nhiên của Định lý Mantel.

**Định lý 2.2 (Turan).** *Một đồ thị $$G$$ có $$n$$ đỉnh và không chứa đồ thị con đầy đủ $$K_k$$ ($$k$$ đỉnh đôi một kề nhau) có không quá $$\dfrac{k - 2}{k - 1} \cdot \dfrac{n^2}{2}$$ cạnh.*

*Chứng minh.* Chứng minh bằng quy nạp theo $$n$$. Rõ ràng định lý đúng với $$n = 1, 2, \dots, k - 1$$. Giả sử định lý đúng cho mọi đồ thị có ít hơn $$n$$ đỉnh. Xét $$G$$ là đồ thị $$n$$ đỉnh không chứa $$K_k$$ có số cạnh lớn nhất có thể.

Tính cực đại của $$G$$ dẫn đến $$G$$ phải chứa $$K_{k-1}$$ (vì nếu không, thêm bất kỳ một cạnh nào vào $$G$$ cũng không thể tạo ra $$K_k$$, trái giả thiết cực đại). Lấy một đồ thị con $$A = K_{k-1}$$ trong $$G$$ và gọi $$B = V \setminus A$$ là phần bù của nó.

![Chứng minh định lý Turan](/public/pi/tap3-so10/figures/turan-thm.svg)

- Số cạnh của $$G$$ có cả $$2$$ đỉnh thuộc $$A$$ là $$\lvert E_A \rvert = \dfrac{(k - 1)(k - 2)}{2}$$.
- Vì $$B$$ có $$n - k + 1$$ đỉnh và không chứa $$K_k$$, theo giả thiết quy nạp:

$$\lvert E_B \rvert \le \frac{k - 2}{k - 1} \cdot \frac{(n - k + 1)^2}{2}.$$

- Mỗi đỉnh $$y \in B$$ nối nhiều nhất với $$k - 2$$ đỉnh trong $$A$$ (nếu nối cả $$k - 1$$ đỉnh thì $$A \cup \{y\} = K_k$$). Do đó số cạnh nối giữa $$A$$ và $$B$$ thỏa mãn:

$$\lvert E_{AB} \rvert \le (n - k + 1)(k - 2).$$

Cộng ba bất đẳng thức lại, số cạnh của $$G$$ không vượt quá:

$$\frac{(k - 1)(k - 2)}{2} + \frac{k - 2}{k - 1}\cdot\frac{(n - k + 1)^2}{2} + (n - k + 1)(k - 2) = \frac{k - 2}{k - 1}\cdot\frac{n^2}{2}.$$

---

## 3. Một số ứng dụng trực tiếp của Định lý Turan

**Bài toán 1.** *Giả sử $$x_1, x_2, \dots, x_n$$ là các số thực. Chứng minh rằng có không quá $$\dfrac{n^2}{4}$$ cặp $$(i, j) \in \{1, \dots, n\}^2$$ sao cho $$i < j$$ và $$1 < \lvert x_i - x_j \rvert < 2$$.*

*Phân tích và giải.* Xét đồ thị $$G$$ trên tập đỉnh $$\{1, 2, \dots, n\}$$, trong đó $$i$$ kề $$j$$ khi $$1 < \lvert x_i - x_j \rvert < 2$$. Nếu $$G$$ chứa tam giác $$ijk$$ với $$x_i < x_j < x_k$$ thì $$x_j - x_i > 1$$ và $$x_k - x_j > 1$$ dẫn đến $$x_k - x_i > 2$$, mâu thuẫn. Vậy $$G$$ không chứa tam giác, theo Định lý Mantel $$G$$ có không quá $$\dfrac{n^2}{4}$$ cạnh.

**Bài toán 2 (IMO 2003).** *Cho $$A$$ là một tập con chứa $$101$$ phần tử của tập $$S = \{1, 2, \dots, 1000000\}$$. Chứng minh rằng tồn tại các số $$t_1, \dots, t_{100}$$ trong $$S$$ sao cho các tập hợp $$A_j = \{x + t_j \mid x \in A\}$$ rời nhau đôi một.*

*Phân tích và giải.* Đặt $$A = \{a_1, \dots, a_{101}\}$$. Xét đồ thị $$G$$ với tập đỉnh $$S$$ ($$10^6$$ đỉnh), hai đỉnh $$i, j$$ kề nhau khi $$\{a_1 + i, \dots, a_{101} + i\} \cap \{a_1 + j, \dots, a_{101} + j\} = \emptyset$$. Ta cần chứng minh $$G$$ chứa $$K_{100}$$.

Đỉnh $$j$$ không kề với $$i$$ khi và chỉ khi $$j = i + a_k - a_l$$ với một cặp $$1 \le k, l \le 101$$ nào đó. Với $$i$$ cố định, biểu thức $$i + a_k - a_l$$ nhận nhiều nhất $$101 \times 101$$ giá trị, nên số đỉnh $$j$$ kề với $$i$$ ít nhất là $$10^6 - 101 \times 101$$ (chính xác hơn, vì $$a_k - a_k = 0$$ ứng với $$j = i$$, nên mọi đỉnh có bậc ít nhất $$10^6 - 1 - (101^2 - 101)$$; theo ước lượng trong bài báo, bậc ít nhất $$10^6 - 101^2$$). Theo bổ đề bắt tay:

$$\lvert E(G) \rvert \ge \frac{10^6(10^6 - 101 \times 101)}{2} > \frac{98}{99} \cdot \frac{10^{12}}{2}.$$

Theo Định lý Turan (với $$k = 100$$), $$G$$ chứa $$K_{100}$$, tức tồn tại $$100$$ tập $$A_{t_j}$$ rời nhau đôi một.

**Bài toán 3 (Trung Quốc TST 1987).** *Giả sử đồ thị đơn, vô hướng $$G$$ có $$2n$$ đỉnh ($$n \ge 2$$) và có $$n^2 + 1$$ cạnh. Chứng minh rằng $$G$$ sẽ chứa hai tam giác có chung nhau một cạnh.*

*Phân tích và giải.* Chứng minh bằng quy nạp theo $$n$$. Với $$n = 2$$, $$G$$ có $$4$$ đỉnh và $$5$$ cạnh, tức là $$K_4$$ bỏ đi $$1$$ cạnh; khi đó luôn có hai tam giác chung đường chéo còn lại.

![Đồ thị K4 bỏ một cạnh](/public/pi/tap3-so10/figures/turan-p3.svg)

Giả sử bài toán đúng đến $$n = k \ge 2$$. Xét $$G$$ có $$2k + 2$$ đỉnh và $$k^2 + 2k + 2$$ cạnh. Vì $$k^2 + 2k + 2 > \dfrac{(2k + 2)^2}{4}$$, theo Định lý Mantel $$G$$ chứa một tam giác $$v_1v_2v_3$$ với $$d(v_1) \le d(v_2) \le d(v_3)$$.

Nếu có một đỉnh $$v_j$$ ($$j \ge 4$$) kề với ít nhất hai đỉnh trong $$\{v_1, v_2, v_3\}$$ thì ta có ngay hai tam giác chung cạnh. Ngược lại, mỗi đỉnh trong $$2k - 1$$ đỉnh còn lại kề với không quá một đỉnh trong $$\{v_1, v_2, v_3\}$$, nên tổng số cạnh nối $$\{v_1, v_2, v_3\}$$ với phần còn lại không quá $$2k - 1$$. Vì $$d(v_1) \le d(v_2) \le d(v_3)$$, số cạnh nối $$\{v_1, v_2\}$$ với $$2k - 1$$ đỉnh còn lại không quá $$\dfrac{2}{3}(2k - 1)$$.

Xóa $$v_1, v_2$$ khỏi $$G$$, ta được đồ thị $$G'$$ có $$2k$$ đỉnh và số cạnh thỏa mãn:

$$\lvert E(G') \rvert \ge k^2 + 2k + 2 - 3 - \frac{2}{3}(2k - 1) = k^2 + \frac{2k - 1}{3} \ge k^2 + 1.$$

Theo giả thiết quy nạp, $$G'$$ (và do đó $$G$$) chứa hai tam giác chung cạnh.

### Một số bài tập tự rèn luyện

**Bài toán 4 (Ba Lan 1997).** *Cho số nguyên $$n \ge 2$$ và $$n$$ điểm nằm trên một đường tròn đơn vị. Chứng minh rằng trong $$\dfrac{n(n - 1)}{2}$$ đoạn thẳng nối các cặp điểm trong chúng, có không quá $$\dfrac{n^2}{3}$$ đoạn thẳng có độ dài lớn hơn $$\sqrt{2}$$.*

**Bài toán 5 (Olympic 30/4/2014).** *Cho trước số nguyên $$n \ge 2$$. Trong một giải đấu cờ vua có $$2n$$ vận động viên tham gia, mỗi người đấu với người khác đúng một ván. Tại một thời điểm trong giải, người ta thấy có $$n^2 + 1$$ ván đấu đã diễn ra. Chứng minh rằng khi đó có thể chọn ra ba vận động viên sao cho hai người bất kỳ trong ba người được chọn đều đã thi đấu với nhau.*

**Bài toán 6.** *Chứng minh rằng nếu đồ thị $$G$$ có $$2n + 1$$ đỉnh và $$n^2 + n + 1$$ cạnh thì $$G$$ phải chứa một tam giác.*

**Bài toán 7 (Mỹ TST 2008).** *Với mỗi cặp điểm $$A(x_1, y_1)$$ và $$B(x_2, y_2)$$ trong mặt phẳng $$Oxy$$, ta đặt $$d(A, B) = \lvert x_1 - x_2 \rvert + \lvert y_1 - y_2 \rvert$$. Ta gọi cặp $$(A, B)$$ (không phân biệt thứ tự) là cặp điểm điều hòa nếu $$1 < d(A, B) < 2$$. Xác định số cặp điểm điều hòa lớn nhất trong số $$100$$ điểm cho trước trong mặt phẳng.*

---

## 4. Một số ứng dụng của ý tưởng chứng minh Định lý Turan

Ngoài việc áp dụng trực tiếp kết quả của định lý Turan thì ý tưởng chứng minh (phân hoạch tập đỉnh $$V(G) = A \cup B$$ và đếm cạnh trong $$A$$, trong $$B$$, và giữa $$A$$ với $$B$$) cũng rất quan trọng.

**Bài toán 8.** *Cho $$G$$ là một đồ thị đơn có $$n$$ đỉnh và $$G$$ không chứa tứ giác nào ($$C_4$$). Chứng minh rằng số cạnh của $$G$$ không vượt quá $$\dfrac{n}{4}(1 + \sqrt{4n - 3})$$.*

*Giải.* Kí hiệu $$V = \{v_1, \dots, v_n\}$$. Với mỗi đỉnh $$v_i$$, số cặp đỉnh $$\{x, y\}$$ cùng kề với $$v_i$$ là $$C_{d(v_i)}^2$$. Vì $$G$$ không chứa tứ giác nên với $$i \ne j$$, không có cặp $$\{x, y\}$$ nào cùng kề với cả $$v_i$$ và $$v_j$$. Do đó:

$$\sum_{i=1}^n C_{d(v_i)}^2 \le C_n^2.$$

Đặt $$e = \lvert E(G) \rvert$$. Dùng bất đẳng thức Cauchy–Schwarz:

$$C_n^2 \ge \sum_{i=1}^n \frac{d(v_i)(d(v_i) - 1)}{2} \ge \frac{1}{2n}\left(\sum_{i=1}^n d(v_i)\right)^2 - \frac{1}{2}\sum_{i=1}^n d(v_i) = \frac{2e^2}{n} - e.$$

Từ đó $$4e^2 - 2ne \le n^2(n - 1)$$, suy ra $$e \le \dfrac{n}{4}(1 + \sqrt{4n - 3})$$.

**Bài toán 9 (Mỹ 1995).** *Cho một đồ thị $$G$$ gồm $$n$$ đỉnh và $$k$$ cạnh. Giả sử $$G$$ không chứa tam giác. Chứng minh rằng chúng ta có thể chọn ra một đỉnh trong $$G$$ sao cho khi loại bỏ đỉnh đó cũng như tất cả các đỉnh kề nó (cùng các cạnh liên thuộc), ta thu được một đồ thị có không quá $$k\left(1 - \dfrac{4k}{n^2}\right)$$ cạnh.*

*Giải.* Với mỗi cạnh $$xy \in E$$, cạnh này bị xóa nếu ta xóa một trong các đỉnh $$x$$, $$y$$, một đỉnh $$z$$ kề với $$x$$, hoặc một đỉnh $$t$$ kề với $$y$$. Vì $$G$$ không chứa tam giác nên các tập đỉnh kề của $$x$$ và $$y$$ rời nhau. Do đó $$xy$$ bị xóa trong đúng $$d(x) + d(y)$$ phép xóa. Tính trung bình trên $$n$$ đỉnh:

$$\frac{1}{n}\sum_{xy \in E}(d(x) + d(y)) = \frac{1}{n}\sum_{x \in V} d^2(x) \ge \frac{1}{n^2}\left(\sum_{x \in V} d(x)\right)^2 = \frac{4k^2}{n^2}.$$

Vậy trung bình số cạnh còn lại không vượt quá $$k - \dfrac{4k^2}{n^2} = k\left(1 - \dfrac{4k}{n^2}\right)$$, nên tồn tại một đỉnh cho phép xóa thỏa mãn yêu cầu.

**Bài toán 10 (Rumani TST 2008).** *Một nhóm người được gọi là $$n$$-cân nếu nó thỏa mãn hai điều kiện: (i) Trong số ba người tùy ý, luôn tồn tại hai người quen biết lẫn nhau; (ii) Trong $$n$$ người bất kỳ, luôn có ít nhất hai người không quen biết nhau. Chứng minh rằng có nhiều nhất $$\dfrac{(n - 1)(n + 2)}{2}$$ người trong một nhóm $$n$$-cân.*

*Giải.* Quy nạp theo $$n$$. Với $$n = 2$$, nhóm chỉ có tối đa $$2 = \dfrac{1 \cdot 4}{2}$$ người. Giả sử đúng với $$n - 1$$. Xét một nhóm $$n$$-cân và chọn người $$P$$ bất kỳ. Gọi $$A$$ là tập những người quen $$P$$, $$B$$ là tập những người không quen $$P$$.

- Hai người bất kỳ trong $$B$$ phải quen nhau (nếu $$x, y \in B$$ không quen nhau thì bộ ba $$\{x, y, P\}$$ vi phạm (i)). Theo (ii), $$\lvert B \rvert \le n - 1$$.
- Nếu $$\lvert A \rvert \le n - 1$$ thì tổng số người không quá $$(n - 1) + 1 + (n - 1) = 2n - 1 \le \dfrac{(n - 1)(n + 2)}{2}$$. Nếu $$\lvert A \rvert \ge n$$ thì $$A$$ không chứa $$n - 1$$ người nào đôi một quen nhau (nếu có, thêm $$P$$ sẽ thành $$n$$ người đôi một quen nhau, trái (ii)). Do đó $$A$$ là nhóm $$(n - 1)$$-cân, nên theo giả thiết quy nạp $$\lvert A \rvert \le \dfrac{(n - 2)(n + 1)}{2}$$.

Tổng số người trong nhóm không quá $$\dfrac{(n - 2)(n + 1)}{2} + 1 + (n - 1) = \dfrac{(n - 1)(n + 2)}{2}$$.

**Bài toán 11.** *Cho $$P_1, P_2, \dots, P_n$$ là $$n$$ điểm trong mặt phẳng sao cho không có ba điểm nào thẳng hàng. Người ta kẻ một số đoạn thẳng nối các cặp điểm sao cho trong bốn điểm bất kì luôn có ít nhất một tam giác được kẻ. Hỏi đã có ít nhất bao nhiêu đoạn thẳng được kẻ?*

*Giải.* Nếu mọi cặp điểm đều được nối thì có $$\dfrac{n(n - 1)}{2}$$ đoạn. Ngược lại, giả sử hai điểm $$A, B$$ không được nối. Trong $$n - 2$$ điểm còn lại, số đoạn thẳng ít nhất bằng số cạnh tối thiểu cho bài toán đối với $$n - 2$$ điểm? Chính xác hơn, ta chứng minh trực tiếp số đoạn tối thiểu là $$\dfrac{(n - 1)(n - 2)}{2}$$: với mỗi điểm $$E$$ khác $$A, B$$, ít nhất một trong hai đoạn $$EA, EB$$ phải được nối (nếu không, chọn thêm một điểm $$F$$ tùy ý thì bốn điểm $$A, B, E, F$$ không tạo thành tam giác nào). Từ đó số đoạn nối giữa $$\{A, B\}$$ và $$n - 2$$ điểm còn lại ít nhất là $$n - 2$$, và trong $$n - 2$$ điểm còn lại — nếu nối đầy đủ — cũng có $$\dfrac{(n - 2)(n - 3)}{2}$$ đoạn... (Chính xác hơn: với hai điểm không nối $$A, B$$, mọi cặp điểm còn lại phải có thêm lập luận đầy đủ; trong bài báo kết luận đạt được bằng cách nối đầy đủ $$P_2, \dots, P_n$$ cho $$\dfrac{(n - 1)(n - 2)}{2}$$ đoạn và bỏ cô lập $$P_1$$.)

**Bài toán 12.** *Chứng minh rằng nếu đồ thị $$G$$ chứa $$n$$ đỉnh ($$n > 5$$) thì cả $$G$$ và đồ thị bù $$\overline{G}$$ chứa tổng cộng ít nhất $$\dfrac{1}{24}n(n - 1)(n - 5)$$ tam giác.*

*Phân tích và giải.* Một bộ ba $$\{x, y, z\}$$ không tạo thành tam giác trong cả $$G$$ lẫn $$\overline{G}$$ khi và chỉ khi nó chứa đúng $$1$$ cạnh hoặc đúng $$2$$ cạnh trong $$G$$.

![Bộ ba không tạo tam giác trong G và G bù](/public/pi/tap3-so10/figures/turan-p12.svg)

Với mỗi đỉnh $$x \in V$$ cố định, số bộ ba $$\{x, y, z\}$$ mà $$y$$ kề $$x$$ và $$z$$ không kề $$x$$ trong $$G$$ là $$d(x)(n - 1 - d(x))$$. Khi lấy tổng theo mọi $$x \in V$$, mỗi bộ ba không đơn sắc $$\{x, y, z\}$$ được đếm đúng $$2$$ lần. Do đó tổng số tam giác trong $$G$$ và $$\overline{G}$$ là:

$$C_n^3 - \frac{1}{2}\sum_{x \in V} d(x)(n - 1 - d(x)) \ge C_n^3 - \frac{1}{2}n\left(\frac{n - 1}{2}\right)^2 = \frac{1}{24}n(n - 1)(n - 5).$$

---

## 5. Một số bài tập đề xuất

**Bài toán 13.** *Một thành phố hình tròn bán kính $$6\text{ km}$$, có tất cả $$18$$ xe cảnh sát tuần tra ở đó. Họ sử dụng thiết bị không dây để liên lạc với nhau. Biết rằng thiết bị không dây này chỉ có hiệu quả trong vòng $$9\text{ km}$$. Chứng minh rằng ở bất cứ thời điểm nào, luôn tồn tại hai xe có thể liên lạc được với $$5$$ xe khác.*

**Bài toán 14.** *Có $$1999$$ người tham dự một hội nghị. Biết rằng lấy ra tùy ý $$50$$ người thì trong số họ có ít nhất hai người không quen nhau. Chứng minh rằng ta có thể chọn được ít nhất $$41$$ người mà mỗi người quen biết ít nhất $$1958$$ người khác.*

**Bài toán 15.** *Hai trường đại học $$X$$ và $$Y$$, mỗi trường có $$n$$ sinh viên. Biết rằng mỗi sinh viên trong trường $$X$$ đều khiêu vũ với một số (không khiêu vũ với toàn bộ) sinh viên của trường $$Y$$ và mọi sinh viên trường $$Y$$ đều khiêu vũ với ít nhất một sinh viên của trường $$X$$. Chứng minh rằng có thể tìm được hai sinh viên $$x, x'$$ của trường $$X$$ và hai sinh viên $$y, y'$$ của trường $$Y$$ sao cho $$x$$ khiêu vũ với $$y$$ và không khiêu vũ với $$y'$$, trong khi $$x'$$ khiêu vũ với $$y'$$ và không khiêu vũ với $$y$$.*

**Bài toán 16 (Rumani TST 2004).** *Giả sử $$A_1, A_2, \dots, A_{101}$$ là các tập con khác nhau của tập $$\{1, 2, \dots, n\}$$. Biết rằng hợp của bất kỳ $$50$$ tập hợp nào trong $$101$$ tập hợp trên đều có nhiều hơn $$\dfrac{50}{51}n$$ phần tử. Chứng minh rằng tồn tại ba tập hợp trong số các tập con trên mà giao của hai tập bất kỳ trong chúng đều khác rỗng.*

**Bài toán 17 (Châu Á Thái Bình Dương 1989).** *Chứng minh rằng nếu đồ thị $$G$$ gồm $$n$$ đỉnh và $$k$$ cạnh thì nó chứa ít nhất $$\dfrac{k}{3n}(4k - n^2)$$ tam giác.*
