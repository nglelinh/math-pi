---
layout: pi_article
issue_slug: "tap1-so02"
volume: 1
issue: 2
year: 2017
slug: "04-ban-ve-mot-phuong-phap-tang-hinh"
section: "Toán học và Đời sống"
title: "Bàn về một phương pháp tàng hình"
author: "Nguyễn Hoài Minh"
pages: "12-14"
lang: vi
permalink: /pi/tap1-so02/04-ban-ve-mot-phuong-phap-tang-hinh/
---

*Bài viết ngắn này bàn về bản chất toán học của phương pháp tàng hình dựa trên phép đổi biến. Nguyên lý của phương pháp này khá đơn giản, nó dựa vào việc một số phương trình toán lý là bất biến đối với một phép đổi biến. Tuy thế, phương pháp tàng hình này mới chỉ được khám phá gần đây, vào năm 2006, bởi Leonhardt, Pendry, Schurig, và Smith. Một trong những điểm mấu chốt là có một định nghĩa toán học rõ ràng cho khái niệm tàng hình.*

Khái niệm tàng hình phụ thuộc vào tập hợp các phép đo của người quan sát. Một miền không gian có thể là tàng hình với tập hợp các phép đo này, mà không tàng hình với tập các phép đo khác.

**Định nghĩa:** *Một miền không gian, hoặc vật thể được giấu trong miền này, được coi là tàng hình đối với một tập các phép đo, nếu người quan sát, chỉ với tập những phép đo này, không thể phát hiện ra vật được giấu cũng như những dụng cụ dùng để giấu nó.*

Một chi tiết cần lưu ý trong định nghĩa này là người quan sát không thể phát hiện ra dụng cụ dùng để che giấu và do đó, không thể xác định được một miền không gian hay vật được giấu trong đó. Điểm này rất khác với phương pháp thông thường giấu đi một vật bằng cách đặt vật đó vào trong một cái hộp kín, vì khi đó, người quan sát có thể ý thức rằng có thể có cái gì đó được giấu ở trong hộp.

Bài viết này hạn chế ở tập những phép đo dựa vào sóng âm thanh ở trạng thái tĩnh trong không gian hai chiều. Để miêu tả nó, trước hết, ta cần một vài kí hiệu. Cho $$x = (x_1, x_2) \in \mathbb{R}^2$$, đặt $$\lvert x \rvert = \sqrt{x_1^2 + x_2^2}$$. Ta ký hiệu

$$B_r = \{x \in \mathbb{R}^2 : \lvert x \rvert < r\}, \qquad \partial B_r = \{x \in \mathbb{R}^2 : \lvert x \rvert = r\} \quad \text{cho } r > 0,$$

và

$$\mathbb{M}_{2\times 2} = \{\text{ma trận thực } 2 \times 2\}.$$

Cho $$R > 0$$ và

$$A = (A_{kl})_{1 \le k, l \le 2} : B_R \to \mathbb{M}_{2\times 2}$$

có tính chất sau đối với một vài hằng số $$\Lambda \ge 1$$:

$$\frac{1}{\Lambda} \le A(x)\xi \cdot \xi \le \Lambda \quad \text{với mọi } \xi \in \mathbb{R}^2 \text{ sao cho } \lvert \xi \rvert = 1. \tag{1}$$

Cho trước một hàm số $$f$$ xác định trên $$B_R$$, ta quan tâm đến nghiệm $$u$$ của hệ phương trình (sự tồn tại duy nhất của $$u$$ được đảm bảo bởi tính chất (1))

$$\begin{cases} -\operatorname{div}(A(x)\nabla u(x)) = f(x), & x \in B_R, \\ u(x) = 0, & x \in \partial B_R. \end{cases} \tag{2}$$

Ở đây ta hiểu

$$\operatorname{div}(A(x)\nabla u(x)) = \sum_{k=1}^{2} \frac{\partial}{\partial x_k}\left(\sum_{l=1}^{2} A_{kl} \frac{\partial u}{\partial x_l}\right),$$

với $$\frac{\partial}{\partial x_i}$$ biểu thị đạo hàm riêng theo biến $$x_i$$ cho $$i = 1, 2$$; khi $$A(x) = I$$ (ma trận đơn vị) trong $$B_R$$, ta sẽ ký hiệu $$\operatorname{div}(A(x)\nabla u(x))$$ bởi $$\Delta u(x)$$.

Hệ (2) miêu tả tính chất truyền sóng (trong trạng thái tĩnh) trong quả cầu $$B_R$$, $$A$$ miêu tả tính chất của môi trường truyền sóng, $$f$$ là nguồn sóng, và $$u$$ là sóng tạo ra bởi nguồn sóng $$f$$. Người quan sát có thể tạo ra nguồn sóng $$f$$ và sau đó đo được sóng $$u$$ tạo bởi nguồn sóng $$f$$. Dưới góc nhìn toán học, kết quả của phép đo là giá trị của hàm $$u$$ ở vị trí quan sát.

Cụ thể hơn, ta sẽ quy ước rằng người quan sát trong một miền không gian $$D \subset B_R$$ chỉ có thể đo được bằng những phép đo $$u$$ trong $$D$$ và những phép đo này chỉ thu được từ $$f$$ với $$f(x) = 0$$ đối với $$x \in B_R \setminus D$$ (người quan sát không thể tạo được nguồn sóng khác 0 ở ngoài miền quan sát).

Bổ đề sau đây khẳng định tính bất biến của hệ phương trình (2) đối với một phép đổi biến.

**Bổ đề.** Cho $$T : B_R \to B_R$$ là một song ánh sao cho $$T$$ và $$T^{-1}$$ là Lipschitz trong $$B_R$$. Đặt $$U = u \circ T^{-1}$$. Khi đó $$u$$ thỏa phương trình

$$-\operatorname{div}(A(x)\nabla u(x)) = f(x), \quad x \in B_R \tag{3}$$

nếu và chỉ nếu

$$-\operatorname{div}(T * A(y)\nabla U(y)) = T * f(y), \quad y \in B_R. \tag{4}$$

Ở đây

$$T * A(y) = \frac{\nabla T(x) A(x) \nabla T^T(x)}{\lvert \det \nabla T(x) \rvert}$$

với $$\nabla T^T(x)$$ là ma trận chuyển vị của $$\nabla T(x)$$ và

$$T * f(y) = \frac{f(x)}{\lvert \det \nabla T(x) \rvert} \quad \text{với } x = T^{-1}(y).$$

Giả sử $$R > 2$$ và $$T$$ có thêm tính chất $$T(x) = x$$ trong $$B_R \setminus B_2$$. Khi đó, theo bổ đề,

$$U(x) = u(x) \quad \text{trong } B_R \setminus B_2.$$

Nói một cách khác, hai môi trường khác nhau $$A$$ và $$T * A$$ cho cùng một tập các phép đo đối với người quan sát bên ngoài $$B_2$$. Đây là điểm mấu chốt đối với phương pháp tàng hình dựa trên phép đổi biến.

Ta sẽ minh họa hiện tượng tàng hình bằng ví dụ cụ thể sau. Giả sử ta muốn làm tàng hình một vật thể bên trong quả cầu đơn vị $$B_1$$, thuộc môi trường được miêu tả bởi ma trận $$a$$, đặt trong môi trường thuần nhất được miêu tả bởi ma trận đơn vị $$I$$. Chúng ta sẽ xác định ma trận $$a_c$$ trong miền $$B_2 \setminus B_1$$ dùng để che giấu ma trận $$a$$ trong $$B_1$$.

Môi trường lúc này được miêu tả bởi ma trận

$$A_c(x) = \begin{cases} I, & x \in B_R \setminus B_2, \\ a_c(x), & x \in B_2 \setminus B_1, \\ a(x), & x \in B_1. \end{cases}$$

Ma trận $$a_c$$ được chọn sao cho có hiện tượng tàng hình đối với người quan sát bên ngoài $$B_2$$. Như vậy với phép đo được sử dụng, ta muốn rằng $$u_c = u$$ trong $$B_R \setminus B_2$$ với mọi $$f$$ sao cho $$f = 0$$ trong $$B_2$$. Ở đây $$u_c$$ và $$u$$ là nghiệm của hệ

$$\begin{cases} -\operatorname{div}(A_c(x)\nabla u_c(x)) = f(x), & x \in B_R, \\ u_c(x) = 0, & x \in \partial B_R, \end{cases}$$

và

$$\begin{cases} -\Delta u(x) = f(x), & x \in B_R, \\ u(x) = 0, & x \in \partial B_R. \end{cases}$$

Ta sẽ xây dựng $$a_c$$ như sau. Gọi $$T_\varepsilon : B_R \to B_R$$ ($$0 < \varepsilon < 1$$) là ánh xạ xác định bởi

$$T_\varepsilon(x) = \begin{cases} x, & x \in B_R \setminus B_2, \\ \left(\frac{1}{2-\varepsilon} + \frac{1-2\varepsilon}{2-\varepsilon}\lvert x \rvert\right)\frac{x}{\lvert x \rvert}, & x \in B_2 \setminus B_\varepsilon, \\ \frac{x}{\varepsilon}, & x \in B_\varepsilon. \end{cases}$$

và đặt

$$A_{c,\varepsilon}(x) = \begin{cases} I, & x \in B_R \setminus B_2, \\ T_\varepsilon * I(x), & x \in B_2 \setminus B_1, \\ a(x), & x \in B_1, \end{cases}$$

$$A_\varepsilon(x) = \begin{cases} I, & x \in B_R \setminus B_\varepsilon, \\ a(x/\varepsilon), & x \in B_\varepsilon. \end{cases}$$

Từ $$T_\varepsilon(x) = x$$ trong $$B_R \setminus B_2$$ và $$T_\varepsilon(x) = x/\varepsilon$$ trong $$B_\varepsilon$$, ta có thể kiểm tra dễ dàng rằng

$$T_\varepsilon * A_\varepsilon(x) = A_{c,\varepsilon}(x), \quad x \in B_R. \tag{5}$$

Cho $$\varepsilon \to 0$$, ta có một cách hình thức $$T_0 * A_0 = A_{c,0}$$ trong $$B_R$$ với

$$T_0 = \lim_{\varepsilon \to 0} T_\varepsilon, \quad A_0 = \lim_{\varepsilon \to 0} A_\varepsilon$$

và

$$A_{c,0} = \lim_{\varepsilon \to 0} A_{c,\varepsilon},$$

và như vậy theo bổ đề, hai môi trường $$A_{c,0}$$ và $$A_0$$ cho cùng kết quả đo ở vị trí quan sát bên ngoài $$B_2$$. Mặt khác, ta có $$A_0 = I$$ trong $$B_R \setminus \{0\}$$, nhưng một điểm (gốc tọa độ) không có hiệu ứng đối với phương trình, nên ta có thể xem như $$A_0 = I$$ trong $$B_R$$. Đây cũng là lý do cho việc sử dụng ánh xạ $$T_0$$: $$T_0$$ biến một điểm (gốc tọa độ) thành miền không gian cần che giấu. Do đó

$$A_{c,0} \text{ và } I \text{ cho cùng kết quả đo ở vị trí quan sát bên ngoài } B_2. \tag{6}$$

Miền không gian $$B_1$$ (với dụng cụ tàng hình trong $$B_2 \setminus B_1$$ miêu tả bởi hệ số $$a_c = T_0 * I$$) tàng hình đối với tập các phép đo của chúng ta.

Lý luận ở trên không chặt chẽ bởi vì ta không thể áp dụng bổ đề cho ánh xạ $$T_0$$. Để tìm hiểu hiện tượng này một cách chặt chẽ, ta sẽ xem xét giới hạn của các phép đo bên ngoài $$B_2$$, khi $$\varepsilon \to 0$$. Gọi $$u_{c,\varepsilon}$$ là nghiệm của hệ

$$\begin{cases} -\operatorname{div}(A_{c,\varepsilon}(x)\nabla u_{c,\varepsilon}(x)) = f(x), & x \in B_R, \\ u_{c,\varepsilon}(x) = 0, & x \in \partial B_R. \end{cases}$$

Tính chất tàng hình (6) được hiểu theo nghĩa sau.

**Định lý.** Giả sử $$f(x) = 0$$ trong $$B_2$$. Ta có

$$\lim_{\varepsilon \to 0} u_{c,\varepsilon}(x) = u(x) \quad \text{trong } B_R \setminus B_2.$$

Ý tưởng chứng minh định lý như sau. Đặt $$u_\varepsilon(x) = u_{c,\varepsilon}(T_\varepsilon(x))$$ trong $$B_R$$. Theo bổ đề, $$u_\varepsilon$$ là nghiệm của phương trình

$$-\operatorname{div}(A_\varepsilon(x)\nabla u_\varepsilon(x)) = f(x) \quad \text{trong } B_R.$$

Từ $$T_\varepsilon(x) = x$$ trong $$B_R \setminus B_2$$, ta có $$u_\varepsilon(x) = u_{c,\varepsilon}(x)$$ trong $$B_R \setminus B_2$$ và do đó $$u_\varepsilon(x) = u_{c,\varepsilon}(x) = 0$$ trên $$\partial B_R$$. Như vậy, ta chỉ cần chứng minh $$u_\varepsilon(x) \to u(x)$$ trong $$B_R \setminus B_2$$ khi $$\varepsilon \to 0$$. Điều này có thể được suy ra từ việc hệ số $$A_\varepsilon$$ của phương trình $$u_\varepsilon$$ chỉ khác hệ số $$I$$ của phương trình $$u$$ trong $$B_\varepsilon$$ (một miền nhỏ của không gian) và $$A_\varepsilon$$ bị chặn trong $$B_\varepsilon$$.

*Lời cảm ơn:* Tác giả cảm ơn Giáo sư Ngô Bảo Châu đã cho những góp ý về phần trình bày, làm cho bài viết trở nên thân thiện hơn với bạn đọc.
