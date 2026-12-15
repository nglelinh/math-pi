---
layout: pi_article
issue_slug: "tap7-so05"
volume: 7
issue: "5"
year: 2023
slug: "topo-so-hoc-so-nguyen-to-giong-nut-nhu-the-nao-phan-i"
section: "Đường vào Toán học"
title: "Tôpô số học: Số nguyên tố giống nút như thế nào? (Phần I)"
author: "Nguyễn Mạnh Linh"
pages: "2–7"
lang: vi
permalink: /pi/tap7-so05/topo-so-hoc-so-nguyen-to-giong-nut-nhu-the-nao-phan-i/
---

*Nguyễn Mạnh Linh (Université Paris-Saclay)*

Tôpô học là lĩnh vực nghiên cứu các không gian trừu tượng, những đối tượng liên tục. Ngược lại, số học là lĩnh vực nghiên cứu các số nguyên, những đối tượng rời rạc. Hai lĩnh vực này dường như nằm ở hai thái cực đối lập của toán học. Đấy là cho đến khoảng vài thập kỷ trở lại đây, khi các nhà toán học phát hiện ra mối liên hệ giữa hai đối tượng tưởng như chẳng liên quan ở hai bên. Người ta đang xây dựng một cầu nối, một cuốn từ điển cho phép dịch các định lý từ một bên sang bên kia và ngược lại. Lĩnh vực mới toanh này được gọi là **tôpô số học**.

## Nhóm cơ bản

Để nói về tôpô số học, tất nhiên ta phải bắt đầu với... tôpô học và số học. Các không gian tôpô là các đối tượng cho phép ta nói về lân cận của các điểm, cũng như các hàm liên tục. Sự “giống nhau” giữa các không gian tôpô được cho bởi các phép đồng phôi, các hàm liên tục $$1 - 1$$ mà hàm ngược cũng liên tục. Để đơn giản, ta sẽ chỉ quan tâm đến các không gian **liên thông đường**: hai điểm bất kỳ luôn nối được bằng một đường. Ở đây, $$I = [0, 1]$$. Một **đường** giữa hai điểm $$x, y$$ trong một không gian tôpô $$X$$ đơn giản là một hàm liên tục $$f : I \to X$$ sao cho $$f(0) = x$$ và $$f(1) = y$$.

Giả sử ta có một đường khác $$g : I \to X$$ từ $$x$$ đến $$y$$. Không gì cản chúng ta nói về khái niệm “đường giữa hai đường $$f$$ và $$g$$”, mà toán học gọi là **đồng luân**. Đó là một hàm liên tục $$H : I \times I \to X$$ sao cho $$H(t, 0) = f(t)$$, $$H(t, 1) = g(t)$$, $$H(0, s) = x$$ và $$H(1, s) = y$$. Nói cách khác, $$H$$ là một họ các đường trung gian được tham số hóa bởi $$s$$, thể hiện sự biến dạng liên tục từ đường $$f$$ (khi $$s = 0$$) đến đường $$g$$ (khi $$s = 1$$), đồng thời giữ cố định hai đầu mút $$x, y$$.

![Hình 1: Một phép đồng luân giữa hai đường f và g](/public/pi/tap7-so05/figures/fig-01-homotopy.svg)
*Hình 1: Một phép đồng luân giữa hai đường $$f$$ và $$g$$.*

Khi $$H$$ tồn tại, ta nói hai đường $$f$$ và $$g$$ đồng luân, ký hiệu bởi $$f \sim g$$. Khi hai đường bất kỳ giữa hai điểm cho trước luôn đồng luân, ta nói không gian $$X$$ **đơn liên**. Ví dụ về không gian đơn liên là không gian Euclid $$\mathbb{R}^n$$. Thật vậy, cấu trúc cộng và nhân với vô hướng trong $$\mathbb{R}^n$$ cho phép ta định nghĩa phép đồng luân $$H(t, s) = (1 - s) \cdot f(t) + s \cdot g(t)$$ giữa hai đường $$f, g$$ tùy ý. Mặt siêu cầu $$\mathbb{S}^n$$, thu được bằng cách thêm một điểm ở xa vô tận vào $$\mathbb{R}^n$$, cũng đơn liên với $$n > 1$$: hãy chọn một điểm $$P$$ tùy ý trên mặt cầu và hình dung rằng mọi đường đều có thể biến dạng liên tục thành một đường không đi qua $$P$$. Mà $$\mathbb{S}^n$$ bỏ đi $$P$$ chính là (đồng phôi với) $$\mathbb{R}^n$$, nên hai đường không đi qua $$P$$ luôn đồng luân.

![Hình 2: Phép chiếu lập thể](/public/pi/tap7-so05/figures/fig-01-stereographic.svg)
*Hình 2: Qua phép chiếu lập thể, mặt cầu $$\mathbb{S}^2$$ bỏ đi điểm cực bắc $$N$$ trở thành mặt phẳng $$\mathbb{R}^2$$. Ta có thể xem $$N$$ như “điểm ở xa vô tận” của mặt phẳng.*

Các đường cho ta bất biến đại số đầu tiên cho phép phân biệt các không gian tôpô (cho biết khi nào chúng không đồng phôi), được gọi là **nhóm cơ bản**, định nghĩa bởi Henri Poincaré năm 1895. Ta hãy cố định một điểm $$x \in X$$ và xét các đường từ $$x$$ đến chính nó, được gọi là các **khuyên**. Ta xây dựng một phép toán trên chúng: cho $$f$$ và $$g$$ là hai khuyên tại $$x$$, ta định nghĩa $$g * f : I \to X$$ là khuyên thu được bằng cách đi theo $$f$$ với vận tốc gấp đôi rồi đi theo $$g$$ với vận tốc gấp đôi. Bằng công thức,

$$(g * f)(t) = \begin{cases} f(2t) & \text{nếu } 0 \le t \le \frac{1}{2}, \\ g(2t - 1) & \text{nếu } \frac{1}{2} \le t \le 1. \end{cases}$$

Như một thủ tục, ta cần kiểm tra các tiên đề của nhóm. Đầu tiên là tính kết hợp. Bằng tính toán trực tiếp, ta thấy ngay $$h * (g * f) \neq (h * g) * f$$. Tuy nhiên, hai đường này đồng luân. Điều này gợi ý rằng ta cần xem hai đường là như nhau nếu chúng đồng luân.

![Hình 3: Tính kết hợp đồng luân](/public/pi/tap7-so05/figures/fig-01-assoc.svg)
$$H(t, s) = \begin{cases} f\left(\frac{4t}{2 - s}\right) & \text{nếu } 0 \le t \le \frac{2 - s}{4}, \\ g(4t - 2 + s) & \text{nếu } \frac{2 - s}{4} \le t \le \frac{3 - s}{4}, \\ h\left(\frac{4t - 3 + s}{1 + s}\right) & \text{nếu } \frac{3 - s}{4} \le t \le 1. \end{cases}$$
*Hình 3: $$h * (g * f) \sim (h * g) * f$$.*

Thứ hai, ta cần chỉ ra phần tử trung lập. Một cách trực giác, ta thấy nó phải là đường hằng $$c$$, cho bởi “đứng yên tại $$x$$”, hay $$c(t) = x$$.

![Hình 4: Phần tử trung lập](/public/pi/tap7-so05/figures/fig-01-identity.svg)
$$H(t, s) = \begin{cases} f\left(\frac{2t}{1 + s}\right) & \text{nếu } 0 \le t \le \frac{1 + s}{2}, \\ x & \text{nếu } \frac{1 + s}{2} \le t \le 1. \end{cases}$$
$$H(t, s) = \begin{cases} x & \text{nếu } 0 \le t \le \frac{1 - s}{2}, \\ f\left(\frac{2t - 1 + s}{1 + s}\right) & \text{nếu } \frac{1 - s}{2} \le t \le 1. \end{cases}$$
*Hình 4: $$f * c \sim f$$ và $$c * f \sim f$$.*

Cuối cùng, ta cần tìm nghịch đảo của một đường $$f$$ cho trước. Đó là đường $$f'$$ cho bởi “đi ngược với $$f$$”, hay $$f'(t) = f(1 - t)$$.

![Hình 5: Phần tử nghịch đảo](/public/pi/tap7-so05/figures/fig-01-inverse.svg)
$$H(t, s) = \begin{cases} f\left(\frac{2t}{1 - s}\right) & \text{nếu } 0 \le t \le \frac{1 - s}{2}, \\ x & \text{nếu } \frac{1 - s}{2} \le t \le \frac{1 + s}{2}, \\ f\left(\frac{1 + s - 2t}{1 - s}\right) & \text{nếu } \frac{1 + s}{2} \le t \le 1. \end{cases}$$
*Hình 5: $$f * f' \sim c$$. Tất nhiên, vì $$f'' = f$$ nên $$f' * f \sim c$$.*

Vậy các khuyên tại $$x$$ (sai khác đồng luân) tạo thành một nhóm, nó được gọi là nhóm cơ bản của $$X$$, ký hiệu bởi $$\pi_1(X)$$.

![Hình 6: Nhóm cơ bản của đường tròn](/public/pi/tap7-so05/figures/fig-01-pi1-s1.svg)
*Hình 6: Nhóm cơ bản của đường tròn.*

Một không gian là đơn liên khi và chỉ khi nhóm cơ bản của nó tầm thường (mọi khuyên đều biến dạng liên tục được về một điểm). Chẳng hạn $$\pi_1(\mathbb{R}^n) = 1$$ và $$\pi_1(\mathbb{S}^n) = 1$$ với $$n > 1$$. Ví dụ không tầm thường đầu tiên là đường tròn $$\mathbb{S}^1$$, có thể xem như tập các số phức với môđun bằng $$1$$. Nhóm cơ bản của nó là (đẳng cấu với) $$\mathbb{Z}$$. Cụ thể, với mỗi số nguyên $$n$$, ta xét khuyên $$f_n$$ cho bởi $$f_n(t) = \cos(2n\pi t) + i \cdot \sin(2n\pi t)$$, đó là phép cuộn đoạn thẳng thành $$\lvert n \rvert$$ lần đường tròn (theo chiều dương nếu $$n > 0$$, theo chiều âm nếu $$n < 0$$). Một khuyên $$f$$ tùy ý đồng luân với $$f_n$$ khi và chỉ khi $$f$$ quay quanh đường tròn đúng $$\lvert n \rvert$$ lần với chiều tương ứng với dấu của $$n$$.

Cuối cùng, $$f_n * f_m \sim f_{n+m}$$, phép hợp thành của đường tương thích với phép cộng số nguyên, nghĩa là ta có đẳng cấu nhóm $$\pi_1(\mathbb{S}^1) = \mathbb{Z}$$.

## Không gian phủ

Khái niệm gắn liền với nhóm cơ bản là **không gian phủ**. Chẳng hạn, cho số nguyên dương $$n$$ và xét hàm liên tục $$p_n : \mathbb{S}^1 \to \mathbb{S}^1$$ cho bởi $$p_n(z) = z^n$$. Với mỗi điểm $$w \in \mathbb{S}^1$$, các điểm được $$p_n$$ biến thành $$w$$ (các căn bậc $$n$$ của $$w$$) tạo thành **thớ** của $$p_n$$ tại $$w$$. Thớ này gồm $$n$$ điểm rời rạc. Hơn nữa, nếu ta chọn một lân cận $$U$$ đủ nhỏ quanh $$w$$ thì thớ của $$U$$ gồm $$n$$ thành phần liên thông rời nhau, mỗi thành phần này là một bản sao của $$U$$ (cụ thể là $$p_n$$ cảm sinh một phép đồng phôi từ mỗi thành phần này lên $$U$$). Ta gọi một bản đồ như vậy là một **phủ $$n$$–tờ** hay **phủ bậc $$n$$**.

![Hình 7: Đường tròn là một phủ 4-tờ của chính nó](/public/pi/tap7-so05/figures/fig-01-cover-4.svg)
*Hình 7: Đường tròn là một phủ $$4$$-tờ của chính nó.*

Tổng quát, một phủ của không gian tôpô $$X$$ được cho bởi một không gian tôpô $$Y$$ cùng một hàm liên tục $$p : Y \to X$$ (ta coi $$X$$ là **không gian nền** nằm dưới, $$Y$$ là **không gian toàn phần** nằm trên), sao cho mỗi điểm của $$X$$ đều có một lân cận mà thớ được tạo thành từ một số (có thể vô hạn) bản sao rời rạc. Đây là một điều kiện hoàn toàn địa phương và từ nó không suy ra rằng bản thân $$Y$$ gồm các bản sao rời rạc của $$X$$.

![Hình 8: Phủ phổ dụng của đường tròn](/public/pi/tap7-so05/figures/fig-01-universal-cover.svg)
*Hình 8: Phủ phổ dụng của đường tròn, cho bởi phép chiếu đường helix trong không gian $$3$$-chiều lên mặt phẳng. Mỗi điểm trên đường tròn đều có một lân cận mà thớ được tạo thành từ các bản sao rời rạc của chính lân cận đó.*

Một ví dụ về phủ vô hạn tờ là $$p : \mathbb{R} \to \mathbb{S}^1$$ cho bởi $$p(x) = \cos(2\pi x) + i \cdot \sin(2\pi x)$$. Phủ này được gọi là **phủ phổ dụng** của $$\mathbb{S}^1$$. Tại sao? Vì thông tin của nhóm cơ bản được thể hiện hoàn toàn trên nó. Một tính chất cơ bản của không gian phủ là tính nâng đường: cho một điểm $$z \in \mathbb{S}^1$$ và một điểm $$x$$ trên thớ của $$z$$, tức là $$p(x) = z$$. Với một đường bất kỳ $$f : I \to \mathbb{S}^1$$ xuất phát từ $$z$$, ta có thể **nâng** nó thành một đường *duy nhất* $$g : I \to \mathbb{R}$$ xuất phát từ $$x$$, nghĩa là $$p(g(t)) = f(t)$$ và $$g(0) = x$$. Chẳng hạn khi $$f$$ là một khuyên tại $$z$$ (hay $$f(0) = f(1) = z$$) thì $$g(1)$$ cũng nằm trên thớ của $$z$$, điều này tương đương với việc $$g(1) - g(0)$$ là một số nguyên. Chênh lệch này hóa ra chính là số vòng quay của khuyên $$f$$ quanh đường tròn! Đây được gọi là **tác động đơn đạo** của nhóm cơ bản $$\pi_1(\mathbb{S}^1)$$ lên phủ phổ dụng.

![Hình 9: Tác động đơn đạo của nhóm cơ bản](/public/pi/tap7-so05/figures/fig-01-monodromy.svg)
*Hình 9: Tác động đơn đạo của nhóm cơ bản: khuyên $$f_2(z) = z^2$$ trên đường tròn được nâng thành phép tịnh tiến $$g(x) = x + 2$$ trên phủ phổ dụng.*

Như vậy, số vòng quay, vốn là một thông tin bị che mất nếu ta chỉ đơn thuần nhìn vào vết của đường trên không gian nền, đã được phục hồi khi ta nhìn vào không gian phủ.

Định lý cơ bản của lý thuyết không gian phủ nói rằng có một tương ứng $$1 - 1$$ giữa các phủ (sai khác tương đương theo một nghĩa nào đó) với các nhóm con của nhóm cơ bản. Trong trường hợp đường tròn, các nhóm con của $$\pi_1(\mathbb{S}^1) = \mathbb{Z}$$ gồm $$n\mathbb{Z}$$ với $$n$$ nguyên dương (nhóm con các số nguyên chia hết cho $$n$$), cùng với $$\{0\}$$. Nhóm $$n\mathbb{Z}$$ có chỉ số $$n$$ trong $$\mathbb{Z}$$ (có $$n$$ lớp đồng dư modulo $$n\mathbb{Z}$$), nó ứng với phủ $$n$$–tờ $$p_n : \mathbb{S}^1 \to \mathbb{S}^1$$ cho bởi $$p_n(z) = z^n$$. Nhóm $$\{0\}$$ ứng với phủ phổ dụng $$p : \mathbb{R} \to \mathbb{S}^1$$, một phủ vô hạn tờ (và $$\{0\}$$ cũng có chỉ số vô hạn trong $$\mathbb{Z}$$). Và đó là tất cả. Nói riêng, với mỗi $$n$$, vì $$\mathbb{Z}$$ chỉ có đúng một nhóm con với chỉ số $$n$$ nên $$\mathbb{S}^1$$ chỉ có đúng một phủ $$n$$–tờ (sai khác tương đương).

## Mở rộng trường

Lý thuyết về không gian phủ có một sự tương tự kỳ lạ với lý thuyết mở rộng trường của Galois. Để thấy phiên bản số học của đường tròn $$\mathbb{S}^1$$, ta quay lại với thế giới đại số. Một **trường** là một tập hợp số mà ta có thể làm các phép toán cộng, trừ, nhân, chia. Chính xác hơn, ta có hai phép toán $$+$$ và $$\times$$ sao cho chúng thỏa mãn các tiên đề kết hợp, giao hoán, phân phối, có phần tử trung lập $$0$$, có phần tử đơn vị $$1$$, mọi “số” đều có số đối, và mọi số khác $$0$$ đều có nghịch đảo. Các ví dụ quen thuộc nhất là $$\mathbb{Q}, \mathbb{R}, \mathbb{C}$$. Trong khi đó, $$\mathbb{Z}$$ không phải một trường vì ta không thể làm phép chia $$1 \div 2$$ (sao kết quả vẫn nằm trong $$\mathbb{Z}$$).

Một thao tác ta có thể làm với các trường là **mở rộng**: ta kết nạp thêm nghiệm của một đa thức vô nghiệm trong trường ban đầu, và xét tất cả biểu thức thu được bằng cách cộng, trừ, nhân chia với phần tử mới này. Chẳng hạn, ta biết rằng đa thức $$x^2 - 2$$ không có nghiệm trong $$\mathbb{Q}$$. Khi kết nạp số thực $$\sqrt{2}$$, ta thu được tập các số $$a + b\sqrt{2}$$ với $$a, b \in \mathbb{Q}$$. Giá trị tại $$\sqrt{2}$$ của mọi đa thức hệ số hữu tỷ đều có thể viết được dưới dạng này: ta chỉ cần làm phép chia Euclid cho đa thức $$x^2 - 2$$ (dư sẽ có dạng $$a + bx$$) rồi thay $$x = \sqrt{2}$$. Để làm phép chia cho một số $$a + b\sqrt{2} \neq 0$$, ta chỉ đơn giản làm phép nhân liên hợp với $$a - b\sqrt{2}$$, vì $$(a + b\sqrt{2})(a - b\sqrt{2}) = a^2 - 2b^2$$ (tức $$\frac{1}{a + b\sqrt{2}} = \frac{a - b\sqrt{2}}{a^2 - 2b^2}$$).

Một câu hỏi mà thoạt nhìn có vẻ lẩm cẩm là “số $$\sqrt{2}$$ lấy từ đâu ra?”. Việc xây dựng số thực từ số hữu tỷ là một thao tác phức tạp và nặng tính giải tích (gần như không hề đại số chút nào). Nhưng nếu ta không quan tâm đến tất cả số thực và chỉ muốn “cái gì đó bình phương lên bằng $$2$$” thì sao? Các nhà đại số rất giỏi trong việc này, họ thêm một phần tử mới hoàn toàn hình thức và tuyên bố rằng nó là nghiệm của đa thức $$x^2 - 2$$, và ký hiệu nó bởi $$\sqrt{2}$$. Một kiểu “lý sự cùn”: tôi chẳng quan tâm $$\sqrt{2}$$ đến từ đâu, tôi chỉ cần biết nó thỏa mãn $$(\sqrt{2})^2 - 2 = 0$$ và tôi cộng trừ nhân chia với nó cứ như thể chẳng có gì xảy ra vậy! Nếu để ý, ta sẽ thấy rằng một khi ta đã gọi một nghiệm là $$\sqrt{2}$$ thì nghiệm còn lại của $$x^2 - 2$$ là $$-\sqrt{2}$$ (đa thức bậc $$2$$ nên chỉ có hai nghiệm này). Theo phong cách của các nhà đại số thì hoàn toàn không có cách nào để phân biệt giữa $$\sqrt{2}$$ và $$-\sqrt{2}$$ hết. Cứ chỗ nào có $$\sqrt{2}$$ thì thay bởi $$-\sqrt{2}$$, các tính toán vẫn không thay đổi. Để phân biệt hai số này, ta cần một thao tác mới (so với cộng, trừ, nhân, chia) là *so sánh*. Biết rằng có hai căn bậc hai của $$2$$ trong $$\mathbb{R}$$, ta sẽ tuyên bố rằng, số nào lớn hơn $$0$$ thì được gọi là $$\sqrt{2}$$. Tình trạng tương tự xảy ra khi ta kết nạp vào $$\mathbb{R}$$ số $$i$$ và tuyên bố rằng $$i^2 + 1 = 0$$, thứ mà ngày nay ta gọi là **số ảo**. Lúc này, để phân biệt $$i$$ với $$-i$$, ta không thể so sánh các số phức được nữa, giải pháp duy nhất là chọn một trong hai căn bậc hai của $$-1$$ và gọi nó là $$i$$.

Tổng quát hơn, nếu $$f$$ là một đa thức bất khả quy bậc $$n > 1$$ với hệ số trong một trường $$K$$ nào đó thì $$f$$ không có nghiệm trong $$K$$ (nếu nó có nghiệm $$\alpha \in K$$ thì nó chia hết cho đa thức $$x - \alpha$$, trái với giả thiết bất khả quy). Ta tuyên bố một cách hình thức rằng $$\alpha$$ là một “nghiệm nào đó” của $$f$$ và kết nạp $$\alpha$$ vào $$K$$. Trường mới thu được, ký hiệu bởi $$K(\alpha)$$, gồm các tổng (hình thức) có dạng $$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$$, với $$a_i \in K$$. Ta cộng và trừ chúng một cách hiển nhiên. Khi làm phép nhân, ta chỉ cần chú ý rằng $$f(\alpha) = 0$$, từ đó $$\alpha^n$$ cũng có dạng $$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$$, suy rộng ra thì giá trị tại $$\alpha$$ của mọi đa thức (bậc tùy ý) với hệ số trong $$K$$ cũng có dạng này. Để làm phép chia cho một phần tử $$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1} \neq 0$$, ta xét đa thức $$g(x) = a_0 + a_1x + \cdots + a_{n-1}x^{n-1}$$. Vì $$g(\alpha) \neq 0$$ nên $$g$$ không thể chia hết cho $$f$$, hay $$g$$ và $$f$$ nguyên tố cùng nhau (giả thiết $$f$$ bất khả quy được dùng ở đây), nên thuật toán Bézout cho ta các đa thức $$u, v$$ sao cho $$fu + gv = 1$$, suy ra $$g(\alpha)v(\alpha) = 1$$, hay $$v(\alpha)$$ chính là nghịch đảo cần tìm của $$g(\alpha)$$. Mở rộng trường $$K(\alpha)/K$$ được gọi là một **mở rộng bậc $$n$$**.

## Trường hữu hạn

Nếu ta xét tập hợp $$\mathbb{Z}/n\mathbb{Z}$$ các lớp đồng dư modulo $$n$$ với $$n$$ là số nguyên dương cho trước, ta có thể làm phép cộng và phép nhân trên chúng một cách hiển nhiên. Thế thì $$\mathbb{Z}/n\mathbb{Z}$$ là một trường khi và chỉ khi $$n = p$$ là một số nguyên tố. Ta ký hiệu $$\mathbb{Z}/p\mathbb{Z}$$ bởi $$\mathbb{F}_p$$, một trường có $$p$$ phần tử. Các trường hữu hạn tìm thấy những ứng dụng quan trọng trong lý thuyết bảo mật hiện đại.

*Galois trên tem của Pháp phát hành năm 1984.*

Tạm gác lại các ứng dụng của $$\mathbb{F}_p$$ trong tin học, ta hãy xem chúng có liên hệ gì với tôpô. Ta áp dụng phép mở rộng trường cho trường $$\mathbb{F}_p$$. Một suy luận đếm bằng hàm sinh và công thức nghịch đảo Möbius đảm bảo rằng với mỗi số nguyên dương $$n$$, luôn tồn tại một đa thức $$f$$ với hệ số trong $$\mathbb{F}_p$$, bậc $$n$$, và bất khả quy. Kết nạp một nghiệm hình thức $$\alpha$$ của $$f$$ vào $$\mathbb{F}_p$$, ta thu được trường mới mà mỗi phần tử được viết duy nhất dưới dạng $$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1}$$, với $$a_i \in \mathbb{F}_p$$. Trường mới này vì thế có $$p^n$$ phần tử.

Chẳng hạn, với $$p = n = 2$$, đa thức bậc $$2$$ bất khả quy duy nhất trên $$\mathbb{F}_2$$ là $$x^2 + x + 1$$. Ta tuyên bố rằng $$\alpha$$ là “cái gì đó” sao cho $$\alpha^2 + \alpha + 1 = 0$$ và kết nạp nó vào $$\mathbb{F}_2$$. Khi đó ta thu được một trường với $$4$$ phần tử là $$0, 1, \alpha, 1 + \alpha$$. Hai phần tử $$\alpha$$ và $$1 + \alpha$$ là nghịch đảo của nhau vì $$\alpha(1 + \alpha) = \alpha^2 + \alpha = -1 = 1$$ (ta đang xét modulo $$2$$!), từ đó ta có thể dễ dàng cộng, trừ, nhân, chia trên $$4$$ phần tử này.

Trở lại với trường với $$p^n$$ phần tử, ta đã thấy rằng nó tồn tại. Ta muốn nó “duy nhất” theo nghĩa: hai trường có $$p^n$$ phần tử thì **đẳng cấu** với nhau; một đẳng cấu trường là một tương ứng $$1 - 1$$ tương thích với các cấu trúc của trường (các phép toán cộng, trừ, nhân, chia, số $$0$$, số $$1$$). Trước hết, bằng một suy luận đại số tuyến tính đơn giản, mỗi trường hữu hạn $$\mathbb{F}$$ đều phải có số phần tử $$q$$ là lũy thừa của một số nguyên tố, $$q = p^n$$ chẳng hạn. Lúc này, $$\mathbb{F}$$ luôn “chứa” trường $$\mathbb{F}_p$$, theo nghĩa các phần tử $$0, 1, 2 \ldots p - 1$$ trong $$\mathbb{F}$$ tạo thành một bản sao đẳng cấu với $$\mathbb{F}_p$$; ta cộng, trừ, nhân, chia chúng theo modulo $$p$$. Khi bỏ đi số $$0$$ khỏi $$\mathbb{F}$$, ta thu được một nhóm đối với phép nhân, một nhóm với $$q - 1$$ phần tử. Định lý Lagrange trong lý thuyết nhóm đảm bảo rằng $$a^{q-1} = 1$$ với mọi $$a \neq 0$$, hay $$a^q = a$$ với mọi $$a \in \mathbb{F}$$. Đây là một tổng quát hóa của định lý nhỏ Fermat trong $$\mathbb{F}_p$$ (vì thực ra cách chứng minh cũng y hệt). Vậy, mọi phần tử của $$\mathbb{F}$$ đều là nghiệm của đa thức $$x^q - x$$, hay $$\mathbb{F}$$ thu được bằng cách kết nạp tất cả nghiệm của đa thức này vào $$\mathbb{F}_p$$. Lý thuyết mở rộng trường gọi $$\mathbb{F}$$ là (một) **trường phân rã** của đa thức $$x^q - x$$, và nó đảm bảo rằng trường phân rã là duy nhất sai khác đẳng cấu. Như vậy, với mọi lũy thừa nguyên tố $$p^n$$, có duy nhất một trường với $$p^n$$ phần tử, một mở rộng bậc $$n$$ của $$\mathbb{F}_p$$.

Tổng quát hơn, nếu $$\mathbb{F}$$ là một trường hữu hạn thì với mọi số nguyên dương $$n$$, tồn tại duy nhất (sai khác đẳng cấu) một mở rộng bậc $$n$$ của $$\mathbb{F}$$. Ta đã từng nói rằng lý thuyết không gian phủ có sự tương tự với lý thuyết mở rộng trường. Hãy nghĩ về các phủ $$n$$–tờ như các mở rộng bậc $$n$$. Vậy chẳng phải trường hữu hạn $$\mathbb{F}$$ rất giống đường tròn $$\mathbb{S}^1$$ ư? Dù trông nó như một sự tình cờ, ta hãy miễn cưỡng lấy quan sát này làm mở đầu cho sự liên hệ giữa tôpô và số học ở phần dưới. Sớm thôi, ta sẽ thấy rằng nó cũng không ngẫu nhiên lắm đâu.
