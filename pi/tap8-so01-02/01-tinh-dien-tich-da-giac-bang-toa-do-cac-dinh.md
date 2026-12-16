---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "tinh-dien-tich-da-giac-bang-toa-do-cac-dinh"
section: "Toán học và Cuộc sống"
title: "Tính diện tích đa giác bằng tọa độ các đỉnh"
author: "Nguyễn Hoàng Vũ"
pages: "2–9"
lang: vi
permalink: /pi/tap8-so01-02/tinh-dien-tich-da-giac-bang-toa-do-cac-dinh/
---

*Nguyễn Hoàng Vũ*[^1]

[^1]: Hà Nội.

Việc tính diện tích các miền có dạng đa giác là một hoạt động thường thấy trong đời sống và sản xuất, đặc biệt là với ngành trắc địa. Trong bài viết này, chúng ta hãy cùng tìm hiểu một phương pháp giải bài toán trên dựa vào "công thức dây giày" cùng một số ứng dụng thú vị khác của công thức này.

## 1. Trắc địa sử dụng bàn mặt phẳng

Trước khi đi sâu vào phương pháp toán học cụ thể để tính diện tích đa giác khi biết tọa độ các đỉnh, chúng ta hãy cùng tìm hiểu cách để thu được vị trí tọa độ các đỉnh của một mảnh đất hình đa giác. Với các công cụ trắc địa hiện đại ngày nay, có nhiều cách thức khác nhau để làm việc này. Tuy nhiên, phần này sẽ trình bày về một công cụ trắc địa có lịch sử tương đối lâu đời: *bàn mặt phẳng* (plane table).

Bàn mặt phẳng bao gồm một mặt bàn phẳng, được đỡ bởi ba chân bàn có thể điều chỉnh được. Kết nối giữa mặt bàn và các chân được thiết kế sao cho mặt bàn có thể quay tự do trong mặt phẳng ngang, đồng thời mặt bàn cũng có thể được điều chỉnh cho song song với mặt đất dựa vào một thiết bị căn chỉnh nào đó, ví dụ một ống bọt nước. Việc chỉnh cho bàn song song với đất là rất quan trọng để đảm bảo tính chính xác của các đo đạc tiếp theo.

Trên mặt bàn người ta cố định một tờ giấy phẳng. Khi tiến hành đo đạc, mỗi điểm đo đạc trên thực địa sẽ ứng với vị trí tương ứng trên tờ giấy. Để đảm bảo sự tương ứng này khi sử dụng, một kẹp chữ U có buộc dây dọi được gá vào bàn để cho điểm ở trên tờ giấy thẳng hàng đúng với điểm ở trên mặt đất. Tại mỗi một vị trí, người ta sử dụng một thước ngắm để gióng hàng giữa vị trí hiện tại và cọc cắm vị trí được xác định trước đó. Khi đã gióng hàng xong, một đường thẳng tương ứng cũng được kẻ trên tờ giấy ở mặt bàn theo đúng phương đã được gióng. Khoảng cách giữa điểm đo mới và điểm đo cũ sẽ bằng đúng khoảng cách thực địa nhân với tỷ lệ xích. Khi sử dụng ống ngắm có vạch đánh dấu (vạch *stadia*) để quan sát các cọc tiêu có kẻ vạch, người ta có thể dựa vào khoảng cách quan sát được giữa hai vạch trên cọc để xác định khoảng cách từ mắt đến cọc thông qua công thức tỷ lệ từ tam giác đồng dạng.

Nhờ cơ chế trên mà bàn mặt phẳng có thể giúp nhân viên trắc địa lập được một bản đồ sơ bộ theo đúng tỷ lệ xích về vị trí giữa các điểm so với nhau. Việc khảo sát có thể được tiến hành theo nhiều phương pháp khác nhau:

- **Phương pháp tỏa:** người sử dụng bàn mặt phẳng đứng ở một vị trí cố định và xác định vị trí tương đối của các cọc tiêu khác nhau so với vị trí này.
- **Phương pháp giao điểm:** trong trường hợp có một số điểm không đến được, vị trí của một điểm trên bản đồ được xác định bằng giao của hai đường thẳng từ hai điểm khác đến điểm này (thường dùng la bàn để đo độ lệch so với hướng Bắc).
- **Phương pháp dịch chuyển:** ở mỗi lần đo, bàn mặt phẳng được dịch chuyển đến một vị trí mới, đo khoảng cách và hướng tới vị trí cũ; cứ mỗi lần như vậy ta lại xác định được một cạnh của miền đa giác.

Một số nghiên cứu sinh học cho thấy loài kiến sa mạc (*Cataglyphis fortis*) cũng định vị bằng một cách tương tự như trên: chúng có thể xác định được hướng và khoảng cách giữa một số mốc cố định để không bị lạc đường trong sa mạc. Bàn mặt phẳng xuất hiện từ giai đoạn cuối thế kỷ 16, đầu thế kỷ 17 và nhờ đặc tính đơn giản, thuận tiện vẫn được sử dụng trong nhiều trường hợp thực tế.

## 2. Công thức dây giày: tính diện tích đa giác từ tọa độ đỉnh

Nếu đã biết tọa độ của tất cả các đỉnh trong một hệ trục tọa độ Descartes, ta có thể tính diện tích đa giác theo công thức sau:

$$S = \frac{1}{2} \left( \begin{vmatrix} x_1 & x_2 \\ y_1 & y_2 \end{vmatrix} + \dots + \begin{vmatrix} x_{n-1} & x_n \\ y_{n-1} & y_n \end{vmatrix} + \begin{vmatrix} x_n & x_1 \\ y_n & y_1 \end{vmatrix} \right)$$

với $$(x_i, y_i)$$ là tọa độ của đỉnh $$A_i$$ của đa giác $$A_1 A_2 A_3 \dots A_n$$ (liệt kê theo thứ tự ngược chiều kim đồng hồ). Ở đây, các định thức $$2 \times 2$$ được tính bởi:

$$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc.$$

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig01-shoelace-matrix.svg" alt="Minh họa công thức dây giày" />
  <figcaption>Minh họa cách nhân chéo của công thức dây giày (công thức diện tích của Gauss).</figcaption>
</figure>

Đây còn gọi là **công thức dây giày** (shoelace formula) vì cách thức nhân chéo giống với cách buộc dây giày, và còn được gọi là công thức tính diện tích của Gauss.

### Chứng minh bằng diện tích có dấu của hai véc tơ

Xét hai véc tơ $$u = (a, b)$$ và $$v = (c, d)$$. Góc $$\theta$$ khi quay từ $$u$$ đến $$v$$ sẽ dương khi chiều quay ngược kim đồng hồ và âm khi cùng chiều kim đồng hồ. Ta có:

$$\sin\theta = \sin(\theta_2 - \theta_1) = \sin\theta_2\cos\theta_1 - \sin\theta_1\cos\theta_2 = \frac{d}{\lVert v\rVert}\frac{a}{\lVert u\rVert} - \frac{b}{\lVert u\rVert}\frac{c}{\lVert v\rVert} = \frac{ad - bc}{\lVert u\rVert\,\lVert v\rVert}.$$

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig02-vectors-angle.svg" alt="Góc giữa hai véc tơ u và v và hình bình hành tạo bởi chúng" />
  <figcaption>Góc giữa mỗi véc tơ với trục Ox và góc giữa hai véc tơ.</figcaption>
</figure>

Diện tích có dấu của hình bình hành tạo bởi hai véc tơ $$u$$ và $$v$$ là $$\lVert u\rVert\,\lVert v\rVert\sin\theta = ad - bc$$. Do diện tích tam giác bằng một nửa diện tích hình bình hành chung hai cạnh, diện tích có dấu của tam giác tạo bởi hai véc tơ $$(x_1, y_1)$$ và $$(x_2, y_2)$$ là

$$\frac{1}{2}(x_1 y_2 - x_2 y_1).$$

Với một đa giác lồi có gốc tọa độ ở miền trong và các đỉnh $$A_1(x_1, y_1), \dots, A_n(x_n, y_n)$$ theo thứ tự ngược chiều kim đồng hồ, diện tích đa giác bằng tổng diện tích có dấu của các tam giác $$OA_i A_{i+1}$$:

$$S = \frac{1}{2}\left(x_1 y_2 - x_2 y_1 + x_2 y_3 - x_3 y_2 + \dots + x_{n-1} y_n - x_n y_{n-1} + x_n y_1 - x_1 y_n\right).$$

Nếu điểm $$O$$ bất kỳ nằm trong đa giác không trùng gốc tọa độ, đặt $$v_1, \dots, v_n$$ là các véc tơ từ $$O$$ đến các đỉnh và $$w$$ là véc tơ từ gốc tọa độ đến $$O$$. Sử dụng tính chất $$a \times b = -b \times a$$ của tích có hướng (thành phần theo trục $$z$$), ta có:

$$\begin{aligned}
&(v_1 + w) \times (v_2 + w) + (v_2 + w) \times (v_3 + w) + \dots + (v_n + w) \times (v_1 + w) \\
&= (v_1 \times v_2 + v_2 \times v_3 + \dots + v_n \times v_1) + (v_1 + \dots + v_n) \times w + w \times (v_1 + \dots + v_n) \\
&= v_1 \times v_2 + v_2 \times v_3 + \dots + v_n \times v_1.
\end{aligned}$$

Biểu thức trên chứng tỏ dù gốc tọa độ không nằm trong đa giác thì công thức dây giày vẫn cho đúng diện tích của đa giác.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig03-convex-origin.svg" alt="Ví dụ ngũ giác lồi có tọa độ đỉnh (3,0), (2,2), (-1,2), (-2,-1), (1,-2)" />
  <figcaption>Một ví dụ tính diện tích sử dụng công thức dây giày (diện tích bằng 14).</figcaption>
</figure>

Trong trường hợp đa giác không lồi, các tam giác liệt kê cùng chiều kim đồng hồ sẽ có diện tích âm và tự bù trừ với phần dương, nên công thức dây giày vẫn đúng.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig04-nonconvex-polygon.svg" alt="Minh họa công thức dây giày cho đa giác không lồi" />
  <figcaption>Minh họa sự bù trừ diện tích có dấu trong trường hợp đa giác không lồi.</figcaption>
</figure>

### Chứng minh bằng diện tích hình thang

Xét hai đỉnh liên tiếp $$(x_i, y_i)$$ và $$(x_{i+1}, y_{i+1})$$ của một đa giác nằm hoàn toàn phía trên trục $$Ox$$. Biểu thức $$\frac{1}{2}(x_{i+1} - x_i)(y_i + y_{i+1})$$ là diện tích có dấu của hình thang giới hạn bởi cạnh đa giác, hai đoạn vuông góc hạ xuống trục $$Ox$$ và hình chiếu trên trục $$Ox$$ (dương khi đi từ trái sang phải, âm khi đi ngược lại).

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig05-trapezoid-proof.svg" alt="Chứng minh công thức dây giày dựa vào diện tích có dấu hình thang" />
  <figcaption>Chứng minh công thức dây giày dựa vào diện tích có dấu các hình thang.</figcaption>
</figure>

Cộng tổng diện tích các hình thang (với quy ước $$x_{n+1} = x_1, y_{n+1} = y_1$$):

$$\frac{1}{2}\sum_{i=1}^{n} (x_{i+1} - x_i)(y_{i+1} + y_i) = \frac{1}{2}\sum_{i=1}^{n} (x_{i+1} y_{i+1} + x_{i+1} y_i - x_i y_{i+1} - x_i y_i) = \frac{1}{2}\left(\sum_{i=1}^{n} x_{i+1} y_i - \sum_{i=1}^{n} x_i y_{i+1}\right).$$

Công thức này ngược dấu so với công thức ban đầu do các đỉnh được liệt kê theo chiều kim đồng hồ. Nếu tịnh tiến đa giác dọc theo trục $$Oy$$ thêm một hằng số $$C$$, giá trị tổng không đổi vì

$$\frac{1}{2}\sum_{i=1}^{n}(x_{i+1} - x_i)(y_{i+1} + y_i + 2C) = \frac{1}{2}\sum_{i=1}^{n}(x_{i+1} - x_i)(y_{i+1} + y_i) + C\sum_{i=1}^{n}(x_{i+1} - x_i),$$

và $$\sum_{i=1}^{n}(x_{i+1} - x_i) = 0$$.

### Ứng dụng: Chứng minh định lý Pythagoras

Xét tam giác vuông $$OAB$$ với $$O(0, 0)$$, $$A(a, 0)$$, $$B(0, b)$$. Hình vuông $$ABCD$$ dựng trên cạnh huyền $$AB$$ có các đỉnh $$C(b, a + b)$$ và $$D(a + b, a)$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig06-pythagoras-shoelace.svg" alt="Chứng minh định lý Pythagoras bằng công thức dây giày" />
  <figcaption>Sử dụng công thức dây giày để chứng minh định lý Pythagoras.</figcaption>
</figure>

Áp dụng công thức dây giày theo thứ tự $$A, D, C, B$$:

$$S_{ABCD} = \frac{1}{2}\left[a \cdot a - 0 \cdot (a + b) + (a + b)(a + b) - a \cdot b + b \cdot b - (a + b) \cdot 0 + 0 \cdot 0 - a \cdot b\right] = a^2 + b^2.$$

Mặt khác $$S_{ABCD} = c^2$$ với $$c = AB$$, nên $$c^2 = a^2 + b^2$$.

### Bài tập

1. Dùng công thức dây giày, tính diện tích của các đa giác với các đỉnh có tọa độ như sau:
   - *a)* $$(1, 1), (2, 4), (0, 6)$$.
   - *b)* $$(1, 3), (-1, 2), (-3, -6), (0, -1)$$.
   - *c)* $$(2, 2), (-2, 2), (-4, -4), (0, -2), (4, -4)$$.
2. Liên hệ giữa định thức và diện tích hình bình hành cũng có thể được chứng minh bằng cách cắt ghép trực quan. Hình dưới đây mô tả cách làm này cho trường hợp $$0 < b < d$$, $$0 < c < a$$. Bạn đọc hãy liệt kê các trường hợp còn lại và tiến hành chứng minh dùng cắt ghép cho các trường hợp này.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig07-cut-paste-det.svg" alt="Chứng minh trực quan định thức bằng cắt ghép hình bình hành" />
</figure>

## 3. Diện tích của miền bao bởi đường cong kín

Một đường cong kín có thể được biểu diễn dưới dạng tham số $$(x(t), y(t))$$ với $$t \in [a, b]$$ (ví dụ đường tròn $$(R\cos t, R\sin t)$$ hay đường ellipse $$(a\cos t, b\sin t)$$ với $$t \in [0, 2\pi]$$). Xét phân hoạch $$a = t_0 < t_1 < \dots < t_n = b$$ sao cho khi $$t$$ tăng, điểm $$C(t)$$ đi dọc đường cong theo chiều dương (ngược chiều kim đồng hồ).

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig08-closed-curve.svg" alt="Xấp xỉ miền bao bởi đường cong kín bằng đa giác" />
  <figcaption>Miền bao bởi đường cong kín xấp xỉ bởi đa giác qua các điểm C(t_i).</figcaption>
</figure>

Khi khoảng cách giữa các $$t_i$$ tiến tới $$0$$, tổng dây giày tiến tới tích phân:

$$S = \frac{1}{2} \int_a^b \left[x(t)y'(t) - y(t)x'(t)\right] dt.$$

Đây là một hệ quả trực tiếp của định lý Green cho tích phân đường. Ví dụ, với đường ellipse $$(a\cos t, b\sin t)$$, $$t \in [0, 2\pi]$$:

$$S = \frac{1}{2}\int_0^{2\pi} \left[(a\cos t)(b\cos t) - (b\sin t)(-a\sin t)\right] dt = \frac{1}{2}ab\int_0^{2\pi} dt = \pi ab.$$

**Bài tập:** Sử dụng công thức tích phân trên để tính diện tích bao bởi các đường cong kín sau:
- *a)* $$(\sin 2t, \sin t)$$, $$0 \le t \le \pi$$.
- *b)* $$(5\cos t - \cos 5t, 5\sin t - \sin 5t)$$, $$0 \le t \le 2\pi$$.
- *c)* $$(\cos^3 t, \sin^3 t)$$, $$0 \le t \le 2\pi$$.

## 4. Lời kết

Bài toán tính diện tích đa giác cũng như diện tích miền bao bởi đường cong kín là một đề tài thú vị khi giảng dạy về ứng dụng toán học cho học sinh phổ thông, kết hợp được với thực hành đo đạc trắc địa và giúp học sinh làm quen với một số kiến thức giải tích bậc đại học.

### Tài liệu tham khảo
1. Braden, B. (1986). *The Surveyor's Area Formula*. College Mathematics Journal, 17(4), 326–337.
2. Lee, Y., & Lim, W. (2017). *Shoelace Formula: Connecting the Area of a Polygon and the Vector Cross Product*. The Mathematics Teacher, 110(8), 631–636.
3. Leise, T. (2007). *As the Planimeter's Wheel Turns: Planimeter Proofs for Calculus Class*. The College Mathematics Journal, 38(1), 24–31.
4. Stewart, J. (2019). *Calculus: Concepts and Contexts*. Boston, MA, USA: Cengage.
