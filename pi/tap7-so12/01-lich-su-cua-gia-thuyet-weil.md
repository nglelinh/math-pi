---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "01-lich-su-cua-gia-thuyet-weil"
section: "Đường vào Toán học"
title: "Lịch sử của giả thuyết Weil"
author: "J. A. Dieudonné (Người dịch: Phạm Khoa Bằng)"
pages: "2–9"
lang: vi
permalink: /pi/tap7-so12/01-lich-su-cua-gia-thuyet-weil/
---

Câu chuyện về **"các giả thuyết Weil"** là một trong những biểu hiện rực rỡ nhất của trí tưởng tượng toán học và sự thống nhất sâu sắc giữa Số học, Hình học Đại số và Tôpô Đại số. Trong vòng nửa thế kỷ (1923–1973), sáu nhà toán học lỗi lạc — **E. Artin, F. K. Schmidt, H. Hasse, A. Weil, A. Grothendieck** và **P. Deligne** — đã lần lượt kiến tạo và hoàn tất chứng minh của chúng.

## 1. Số nghiệm của phương trình đồng dư

Mọi chuyện bắt đầu từ **C. F. Gauss**. Khi nghiên cứu luật thuận nghịch bình phương, Gauss đưa ra **tổng Gauss** $$\sum_{x=0}^{p-1} \exp(2\pi i x^m / p)$$ và cần đếm số nghiệm của các phương trình đồng dư modulo nguyên tố $$p$$ như:

$$a x^3 - b y^3 \equiv 1 \pmod{p}, \qquad a x^4 - b y^4 \equiv 1 \pmod{p}.$$

Sau Gauss, Jacobi, Hardy–Littlewood, Davenport (1931), Mordell (1933), và năm 1949 là Hua–Vandiver cùng A. Weil đã đánh giá số nghiệm $$N$$ của phương trình đồng dư tổng quát $$a_0 x_0^{n_0} + \dots + a_r x_r^{n_r} = 0$$ trên trường hữu hạn $$\mathbb{F}_q$$ ($$q = p^f$$):

$$N = q^r + O\bigl(q^{(r+1)/2}\bigr).$$

## 2. Hàm zêta từ Riemann, Dedekind đến Emil Artin

Hàm zêta Riemann $$\zeta(s) = \sum_{n=1}^{\infty} n^{-s} = \prod_p (1 - p^{-s})^{-1}$$ thác triển phân hình trên $$\mathbb{C}$$ với cực duy nhất tại $$s = 1$$, thỏa mãn phương trình hàm đối xứng qua $$\operatorname{Re}(s) = \frac{1}{2}$$ và gắn liền với Giả thuyết Riemann nổi tiếng. Dedekind mở rộng sang trường số $$K$$ qua vành số nguyên $$\mathcal{O}$$ với $$\zeta_K(s) = \prod_{\mathfrak{p}} (1 - (N\mathfrak{p})^{-s})^{-1}$$.

Năm 1923, **Emil Artin** nhận ra rằng nếu thay trường số bằng mở rộng toàn phương $$K = \mathbb{F}_q(T)[y]$$ với $$y^2 = P(T)$$ ($$P$$ không có nghiệm bội), ta vẫn có một hàm zêta hữu tỷ theo biến $$u = q^{-s}$$ là $$Z(u)$$, thỏa mãn phương trình hàm và "Giả thuyết Riemann" rằng mọi không điểm của $$Z(u)$$ nằm trên đường tròn $$\lvert u \rvert = q^{-1/2}$$. Giả thuyết này lập tức kéo theo đánh giá sắc bén cho số nghiệm $$N_1$$ của $$y^2 = P(x)$$ trên $$\mathbb{F}_q$$:

$$\lvert N_1 - q \rvert \le c \cdot q^{1/2}.$$

## 3. Bước vào Hình học Đại số

Cho đa tạp xạ ảnh không kỳ dị $$V$$ định nghĩa trên $$\mathbb{F}_q$$. Gọi $$N_n$$ là số điểm của $$V$$ trong mở rộng trường $$\mathbb{F}_{q^n}$$. Hàm zêta của $$V$$ được định nghĩa bởi:

$$Z_V(u) = \exp\left(\sum_{n=1}^{\infty} N_n \frac{u^n}{n}\right).$$

Năm 1931, **F. K. Schmidt** đưa ngôn ngữ Hình học Đại số (giống $$g$$, định lý Riemann–Roch) vào lý thuyết hàm zêta của đường cong xạ ảnh không kỳ dị $$C$$ trên $$\mathbb{F}_q$$ và chứng minh:

$$Z_C(u) = \frac{P_{2g}(u)}{(1 - u)(1 - qu)}, \qquad Z_C\left(\frac{1}{qu}\right) = (q u^2)^{1-g} Z_C(u),$$

trong đó $$P_{2g}(u) \in \mathbb{Z}[u]$$ bậc $$2g$$. "Giả thuyết Riemann" cho $$C$$ tương đương với đánh giá:

$$\lvert N_n - q^n - 1 \rvert \le 2g \cdot q^{n/2} \quad (\forall n \ge 1).$$

## 4. Mơ mộng về Tôpô Đại số và các Giả thuyết Weil (1949)

Năm 1936, **H. Hasse** nhận xét rằng các điểm của $$V$$ trên $$\mathbb{F}_{q^n}$$ chính là các **điểm bất động** của lũy thừa lần thứ $$n$$ của **cấu xạ Frobenius** $$\Phi : (x_1, \dots, x_r) \mapsto (x_1^q, \dots, x_r^q)$$.

Trong hình học phức cổ điển, với một đa tạp xạ ảnh không kỳ dị $$X$$ chiều phức $$d$$, số điểm bất động của tự cấu xạ $$f : X \to X$$ được tính bởi **công thức vết Lefschetz**:

$$N = \sum_{i=0}^{2d} (-1)^i \operatorname{Tr}\bigl(f^{(i)}\bigr),$$

trong đó $$f^{(i)}$$ là tác động cảm sinh trên nhóm đối đồng điều $$H^i(X)$$.

Nếu tồn tại một lý thuyết đối đồng điều tương tự (đối ngẫu Poincaré, công thức Künneth, định lý Lefschetz yếu & mạnh) cho đa tạp $$V$$ chiều $$d$$ trên $$\mathbb{F}_q$$, thì các giá trị riêng $$\alpha_{ij}$$ của Frobenius trên $$H^i(V)$$ cho công thức:

$$N_n = \sum_{i=0}^{2d} (-1)^i \sum_j \alpha_{ij}^n, \qquad Z_V(u) = \frac{P_1(u) P_3(u) \cdots P_{2d-1}(u)}{P_0(u) P_2(u) \cdots P_{2d}(u)},$$

với $$P_i(u) = \prod_j (1 - \alpha_{ij} u) \in \mathbb{Z}[u]$$. Năm 1949, **André Weil** phát biểu 4 giả thuyết nổi tiếng (tính hữu tỷ của $$Z_V(u)$$, phương trình hàm, Giả thuyết Riemann $$\lvert \alpha_{ij} \rvert = q^{i/2}$$, và liên hệ với số Betti của đa tạp nâng lên $$\mathbb{C}$$).

## 5. Chứng minh cho đường cong (Hasse & Weil)

Hasse chứng minh Giả thuyết Riemann cho đường cong elliptic ($$g = 1$$) bằng cách nghiên cứu vành tự đồng cấu của đường cong. Sau đó, trong cuốn *Foundations of Algebraic Geometry* và lý thuyết đa tạp Abel trên trường đặc số $$p > 0$$, **André Weil** xây dựng "phương án thay thế" thuần túy đại số cho nhóm Jacobian $$J(C)$$, lý thuyết tương ứng của Hurwitz và tính xác định dương của vết (đối ngẫu Rosati) để chứng minh trọn vẹn Giả thuyết Riemann cho mọi đường cong giống $$g$$ bất kỳ.

## 6. Đối đồng điều étale (Grothendieck) và Định lý Deligne (1973)

Để vượt qua trở ngại đặc số $$p > 0$$ (nơi các nhóm đối đồng điều cổ điển không thể tạo vết nguyên), **Alexander Grothendieck** (cùng M. Artin và J.-L. Verdier) đã kiến tạo nền móng **lý thuyết lược đồ** và **đối đồng điều étale** $$\ell$$-adic $$H^i(X_{\text{ét}}, \mathbb{Q}_\ell)$$ (với số nguyên tố $$\ell \neq p$$). Trường phái Grothendieck chứng minh được tính hữu tỷ, công thức vết Lefschetz và phương trình hàm.

Phần cuối cùng và hóc búa nhất — chứng minh $$\lvert \alpha_{ij} \rvert = q^{i/2}$$ — đã được **Pierre Deligne** hoàn tất năm 1973 nhờ kết hợp thiên tài giữa lý thuyết bó Lefschetz, đơn đạo (monodromy) và ước lượng bằng tích lũy thừa $$X^k$$ cùng công thức Künneth. Kết quả cuối cùng trả lời trọn vẹn bài toán khởi thủy của Gauss: với siêu mặt xạ ảnh không kỳ dị $$V$$ chiều $$d$$ trên $$\mathbb{F}_q$$,

$$\bigl\lvert N_1 - (1 + q + \dots + q^d) \bigr\rvert \le b \cdot q^{d/2},$$

trong đó $$b$$ chính là số Betti thứ $$d$$ của siêu mặt phức cùng bậc.
