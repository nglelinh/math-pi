---
layout: pi_article
issue_slug: "tap1-so01"
volume: 1
issue: 1
year: 2017
slug: phep-bien-hinh-trong-mat-phang
section: "Toán học từ cổ điển đến hiện đại"
title: "Phép biến hình trong mặt phẳng"
author: "Ngô Bảo Châu"
pages: "5–9"
lang: vi
permalink: /pi/tap1-so01/phep-bien-hinh-trong-mat-phang/
---

*Đối tượng của hình học Euclid là điểm, đường thẳng, đường tròn trên mặt phẳng và vị trí tương đối của chúng. Vào cuối thế kỷ 19, hình học trải qua một cuộc lột xác sâu sắc cả về hình thức lẫn nội dung dưới ảnh hưởng của tư tưởng cách mạng của F. Klein, B. Riemann, H. Poincaré... Đối tượng của hình học không còn là điểm và đường nữa mà là nhóm các phép biến hình và những đại lượng bất biến của nó.*

*Trong giáo trình toán cao cấp, người ta thường bỏ qua mối liên hệ giữa những bài toán quen thuộc về đường thẳng, đường tròn trong hình học Euclid và những bài toán về các phép biến hình. Mục đích của bài viết này là giải thích mối liên hệ đó.*

*Để hiểu bài viết này, bạn đọc cần được trang bị một số khái niệm cơ sở của đại số tuyến tính và biết định nghĩa của nhóm.*

## 1. Phép biến hình affine

Mặt phẳng của hình học Euclid sẽ được mô hình như không gian vector hai chiều $$\mathbb{R}^2$$ trên trường các số thực. Mỗi điểm $$P$$ của mặt phẳng được xác định bởi tọa độ $$(x, y)$$ của nó với $$x, y$$ là hai số thực. Gốc tọa độ sẽ được ký hiệu là $$O$$. Đường thẳng tương ứng với tập con của $$\mathbb{R}^2$$, xác định bởi một phương trình có dạng $$ax + by = c$$, với $$a, b, c$$ là các số thực nào đó. Đường thẳng có phương trình $$ax + by = c$$ chạy qua gốc tọa độ khi và chỉ khi $$c = 0$$.

Phép biến hình mà chúng ta quan tâm sẽ là một song ánh $$f \colon \mathbb{R}^2 \to \mathbb{R}^2$$ biến đường thẳng thành đường thẳng. Các phép biến hình lập thành một nhóm vì ta có hợp thành $$f \circ g$$ của hai phép biến hình $$f$$ và $$g$$ cho trước.

Theo định nghĩa, hai đường thẳng song song thì không cắt nhau, vì vậy ảnh của chúng qua một phép biến hình vẫn là hai đường thẳng song song. Cũng vì vậy mà mọi phép biến hình sẽ biến một hình bình hành thành một hình bình hành khác. Nếu $$f$$ cố định gốc tọa độ nghĩa là $$f(O) = O$$, $$f$$ sẽ phải là một biến đổi tuyến tính của $$\mathbb{R}^2$$. Biến đổi tuyến tính của $$\mathbb{R}^2$$ có dạng:

$$\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} ax + by \\ cx + dy \end{pmatrix}$$

với $$a, b, c, d$$ là các số thực thỏa mãn $$ad - bc \neq 0$$.

Tập các ma trận vuông cỡ $$2 \times 2$$ với hệ số $$a, b, c, d \in \mathbb{R}$$ như ở trên lập thành nhóm $$\mathrm{GL}_2(\mathbb{R})$$. Hợp thành của hai phép biến hình tương ứng với tích của hai ma trận.

Một phép biến hình $$f \colon \mathbb{R}^2 \to \mathbb{R}^2$$, không nhất thiết cố định gốc tọa độ, sẽ là hợp thành của một ánh xạ tuyến tính với một ma trận vuông $$a, b, c, d$$ như ở trên và một phép tịnh tiến theo vector $$(e, f) \in \mathbb{R}^2$$ nào đó:

$$\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} ax + by \\ cx + dy \end{pmatrix} + \begin{pmatrix} e \\ f \end{pmatrix}$$

![Minh họa các phép biến hình affine trong mặt phẳng](/public/pi/tap1-so01/figures/affine-transform-examples.svg)

Như vậy, một phép biến hình $$f$$ sẽ được xác định bởi một ma trận $$g \in \mathrm{GL}_2(\mathbb{R})$$ và một vector $$u \in \mathbb{R}^2$$ theo công thức:

$$f(v) = gv + u$$

với mọi $$v \in \mathbb{R}^2$$.

Vì vậy, tập $$A$$ các phép biến hình chỉ đơn giản là tích trực tiếp $$\mathrm{GL}_2(\mathbb{R}) \times \mathbb{R}^2$$. Chú ý rằng phép hợp thành thì phức tạp hơn chút ít: nếu $$f_1(v) = g_1 v + u_1$$ và $$f_2(v) = g_2 v + u_2$$ thì ta có

$$f_1 \circ f_2(v) = g_1 g_2(v) + u_1 + g_1 u_2.$$

Công thức trên cho thấy nhóm $$A$$ các phép biến hình affine là tích nửa trực tiếp

$$A = \mathrm{GL}_2(\mathbb{R}) \ltimes \mathbb{R}^2,$$

mà mỗi phần tử là một cặp $$(g, u)$$ với $$g \in \mathrm{GL}_2(\mathbb{R})$$ và $$u \in \mathbb{R}^2$$ và luật hợp thành cho bởi công thức $$(g_1, u_1)(g_2, u_2) = (g_1 g_2, u_1 + g_1 u_2)$$.

Các định lý trong hình học phẳng chỉ có điểm, đường thẳng, đường thẳng song song như định lý Thales, Ceva, Menelaus... có thể quy về cấu trúc của nhóm các phép biến hình affine $$A$$.

Ở trong bài này, chúng ta bỏ qua phần này để đi tiếp đến phần thú vị hơn của hình học phẳng với sự hiện diện của góc và đường tròn. Sự hiện diện của góc và đường tròn tương ứng với nhóm con của $$A$$ bao gồm các phép biến hình bảo giác.

## 2. Phép biến hình bảo giác của mặt phẳng

Hình học phẳng trở nên thực sự thú vị khi có thêm khái niệm khoảng cách. Khoảng cách từ điểm $$P = (x, y)$$ đến gốc tọa độ $$O$$ được cho bởi công thức của Pythagore:

$$OP = \sqrt{x^2 + y^2}.$$

Bên cạnh tọa độ Descartes $$P = (x, y)$$ ta còn có thể xác định một điểm $$P \neq O$$ trên mặt phẳng bằng tọa độ cực $$(r, \varphi)$$ với $$r = OP$$ và $$\varphi \in [0, 2\pi)$$ là góc định hướng từ tia $$Ox$$ đến tia $$OP$$. Để chuyển từ tọa độ cực sang tọa độ Descartes ta có công thức:

$$(x, y) = r(\cos\varphi, \sin\varphi)$$

Phép biến hình $$f \in A$$ cố định gốc tọa độ, bảo toàn khoảng cách, và góc định hướng, bắt buộc phải là phép quay quanh gốc tọa độ. Phép quay quanh gốc tọa độ $$\rho_\theta$$ với góc quay $$\theta$$ là biến đổi tuyến tính:

$$\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} x\cos\theta + y\sin\theta \\ -x\sin\theta + y\cos\theta \end{pmatrix}$$

Ta có thể suy các đẳng thức lượng giác quen thuộc:

$$\cos(\theta + \theta') = \cos\theta\cos\theta' - \sin\theta\sin\theta'$$

$$\sin(\theta + \theta') = \cos\theta\sin\theta' + \sin\theta\cos\theta'$$

từ công thức hợp thành của phép quay bằng cách thực hiện phép nhân ma trận. Nhóm các ma trận quay $$\rho_\theta$$ được ký hiệu là $$\mathrm{SO}_2(\mathbb{R})$$, đẳng cấu với nhóm $$S^1$$ các điểm trên đường tròn đơn vị.

![Hợp thành của phép quay quanh gốc tọa độ](/public/pi/tap1-so01/figures/rotation-composition.svg)

Tổng quát hơn, phép biến hình $$f \in A$$ cố định gốc tọa độ và bảo toàn góc có định hướng, sẽ là hợp thành của một phép quay $$\rho_\theta$$ và một phép vị tự với tỉ số vị tự là một số thực dương $$r \in \mathbb{R}_+$$. Ta thấy nhóm các phép biến hình bảo giác và cố định gốc tọa độ là

$$S^1 \times \mathbb{R}_+.$$

Tác động của các phép biến hình bảo giác lên mặt phẳng có thể được mô tả một cách tiện lợi nhờ vào các số phức. Ta đồng nhất mặt phẳng thực $$\mathbb{R}^2$$ với tập các số phức $$\mathbb{C}$$ bằng cách gán điểm có tọa độ $$(x, y) \in \mathbb{R}^2$$ với số phức $$z = x + iy$$. Khi đó tập các phép biến hình bảo giác và cố định gốc tọa độ là

$$S^1 \times \mathbb{R}_+ = \mathbb{C}^\times,$$

trong đó phép quay quanh gốc tọa độ $$\rho_\theta$$ với góc quay $$\theta$$ tương ứng với số phức $$e^{i\theta}$$, phép vị tự tỉ số $$r \in \mathbb{R}_+$$ tương ứng với số thực $$r \in \mathbb{C}^\times$$ và hợp thành của chúng tương ứng với số phức $$r e^{i\theta}$$. Tác động của $$\mathbb{C}^\times$$ trên $$\mathbb{C}$$ được cho bởi phép nhân số phức $$(a, z) \mapsto az$$. Ta thấy nhóm $$B$$ tất cả các phép biến hình bảo giác là nhóm

$$B = \mathbb{C}^\times \ltimes \mathbb{C}.$$

Mỗi phần tử $$g = (a, b) \in \mathbb{C}^\times \ltimes \mathbb{C}$$ tác động lên $$\mathbb{C}$$ theo công thức $$g(z) = az + b$$.

Sau khi đồng nhất mặt phẳng Euclid với tập số phức $$\mathbb{C}$$, nhóm các phép biến hình bảo giác với nhóm $$B = \mathbb{C}^\times \ltimes \mathbb{C}$$, ta có thể xem lại các tính chất cơ bản trong hình học phẳng qua lăng kính của lý thuyết bất biến.

Đại lượng bất biến cơ bản đối với tác động của $$B$$ lên $$\mathbb{C}$$ là tỉ số đơn

$$(z_1; z_2, z_3) = \frac{z_1 - z_2}{z_1 - z_3}.$$

Thật vậy, với mọi $$g \in B$$, sử dụng công thức $$g(z) = az + b$$ ta dễ thấy

$$(gz_1; gz_2, gz_3) = (z_1; z_2, z_3).$$

Các tính chất cơ bản về đường và điểm có thể biểu đạt gọn gàng nhờ vào tỉ số đơn:

- $$z_1, z_2, z_3$$ là ba điểm thẳng hàng khi và chỉ khi tỉ số đơn $$(z_1; z_2, z_3)$$ là một số thực:

$$(z_1; z_2, z_3) \in \mathbb{R}.$$

- Hai tia $$z_1 z_2$$ và $$z_1 z_3$$ tạo thành một góc vuông khi và chỉ khi tỉ số đơn $$(z_1; z_2, z_3)$$ là một số thuần ảo:

$$(z_1; z_2, z_3) \in i\mathbb{R}.$$

- Ba điểm $$z_1, z_2, z_3$$ là đỉnh của một tam giác đều sắp xếp theo chiều kim đồng hồ khi và chỉ khi

$$(z_1; z_2, z_3) = -j$$

với $$j = e^{2i\pi/3}$$ là căn bậc ba nguyên thủy của đơn vị. Dễ thấy điều này tương đương với

$$z_1 + j z_2 + j^2 z_3 = 0.$$

Ta có thể thử nghiệm ứng dụng các quan sát này để chứng minh một số định lý hình học đơn giản bằng số phức. Một ví dụ tiêu biểu là định lý về đường thẳng Euler chạy qua trực tâm, trọng tâm và tâm đường tròn ngoại tiếp của một tam giác. Sử dụng phép biến hình ta có thể giả sử ba đỉnh của tam giác là ba số phức $$z_1, z_2, z_3$$ nằm trên đường tròn đơn vị. Khi đó tâm đường tròn ngoại tiếp sẽ là số phức $$0 \in \mathbb{C}$$. Trọng tâm của tam giác sẽ là số phức $$(z_1 + z_2 + z_3)/3$$. Sử dụng tiêu chuẩn tỉ số đơn cho góc vuông, ta thấy rằng trực tâm của tam giác sẽ là số phức $$z_1 + z_2 + z_3$$. Ta nhận thấy trọng tâm, trực tâm và tâm đường tròn ngoại tiếp là ba điểm thẳng hàng, trọng tâm nằm giữa tâm đường tròn ngoại tiếp và trực tâm theo tỉ lệ $$1 : 2$$.

## 3. Tỉ số chéo

Còn quan trọng hơn tỉ số đơn là khái niệm tỉ số chéo, tức là tỉ số giữa hai tỉ số đơn:

$$(z_1, z_2; z_3, z_4) = \frac{(z_1 - z_3)(z_2 - z_4)}{(z_1 - z_4)(z_2 - z_3)} = \frac{(z_1; z_3, z_4)}{(z_2; z_3, z_4)}$$

Có thể chứng minh được rằng tỉ số chéo $$(z_1, z_2; z_3, z_4)$$ là một số thực khi và chỉ khi bốn điểm $$z_1, z_2, z_3, z_4$$ hoặc thẳng hàng, hoặc cùng nằm trên một đường tròn. Thật vậy, tùy vào $$z_1, z_2$$ nằm cùng phía hay nằm hai phía so với đường thẳng chạy qua $$z_3$$ và $$z_4$$, tiêu chuẩn tỉ số chéo tương đương với việc góc nhìn từ $$z_1$$ và $$z_2$$ xuống đoạn thẳng $$z_3 z_4$$ là hai góc bằng nhau hay là hai góc đối nhau.

Nếu hoán vị 4 điểm $$z_1, z_2, z_3, z_4$$, tỉ số chéo $$\lambda = (z_1, z_2; z_3, z_4)$$ sẽ biến thành một trong 6 số phức $$\lambda, \lambda^{-1}, 1 - \lambda, (1 - \lambda)^{-1}, 1 - \lambda^{-1}, (1 - \lambda^{-1})^{-1}$$. Rõ ràng nếu một trong sáu số này là số thực thì cả năm số còn lại cũng là những số thực. Tuy nhận xét này rất tầm thường, bạn đọc nên lưu ý rằng một mẹo khá phổ biến trong các bài toán hình học phẳng là sử dụng dấu hiệu nhận biết tứ giác nội tiếp cho các cặp góc khác nhau. Mẹo này tương ứng với việc tính tỉ số kép sau khi hoán đổi vị trí các điểm.

Tỉ số chéo bất biến đối với những phép biến hình tổng quát hơn các biến hình bảo giác của mặt phẳng, điển hình là các phép nghịch đảo trong hình học sơ cấp. Các phép nghịch đảo biến đường tròn thành đường tròn hoặc đường thẳng, và vì thế nó là một công cụ khá thú vị trong hình học sơ cấp. Một đặc thù của phép nghịch đảo là nó biến tâm của phép nghịch đảo thành điểm ở vô hạn. Ánh xạ $$z \mapsto z^{-1}$$ là một phép nghịch đảo điển hình.

Các phép nghịch đảo là phần tử của nhóm $$G$$ các phép biến hình Moebius. Nhóm này tác động lên đường thẳng xạ ảnh phức $$\mathbb{P}^1(\mathbb{C}) = \mathbb{C} \cup \{\infty\}$$. Nhóm $$G$$ chứa $$B = \mathbb{C}^\times \ltimes \mathbb{C}$$ như nhóm con các phần tử $$g \in G$$ cố định điểm $$\infty$$ trong $$\mathbb{P}^1(\mathbb{C})$$ và như vậy $$B$$ tác động lên $$\mathbb{C}$$ như chúng ta đã biết.

![Lưới phép biến hình bảo giác Moebius](/public/pi/tap1-so01/figures/mobius-transform-grid.svg)

Ta hiểu một điểm của $$\mathbb{P}^1(\mathbb{C})$$ như một không gian vector con một chiều trong không gian vector hai chiều $$\mathbb{C}^2$$ trên trường số phức. Mỗi đường thẳng phức như vậy được sinh bởi một vector $$(x, y) \in \mathbb{C}^2$$ khác không. Như vậy một điểm của $$\mathbb{P}^1(\mathbb{C})$$ có thể xem như một lớp tương đương trong các vector $$(x, y) \in \mathbb{C}^2 - \{(0, 0)\}$$ theo quan hệ tương đương: $$(x_1, y_1) \sim (x_2, y_2)$$ khi và chỉ khi tồn tại $$t \in \mathbb{C}^\times$$ sao cho $$x_2 = t x_1$$ và $$y_2 = t y_1$$. Ta ký hiệu lớp tương đương này là

$$(x : y) \in \mathbb{P}^1(\mathbb{C}).$$

Nếu tọa độ $$y \neq 0$$, ta có $$(x, y) \sim (xy^{-1}, 1)$$ và vì vậy mỗi điểm của $$\mathbb{P}^1(\mathbb{C})$$ với tọa độ $$y \neq 0$$ tương ứng với đúng một số phức $$z = xy^{-1} \in \mathbb{C}$$. Điểm còn lại là điểm với tọa độ $$y = 0$$ mà ta ký hiệu là điểm $$\infty$$.

Nhóm các biến đổi tuyến tính của $$\mathbb{C}^2$$ là nhóm các ma trận khả nghịch với hệ số phức

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{GL}_2(\mathbb{C})$$

Nhóm này tác động lên $$\mathbb{P}^1(\mathbb{C})$$ theo công thức

$$\begin{pmatrix} a & b \\ c & d \end{pmatrix} (x : y) = (ax + by : cx + dy).$$

Do các ma trận ở dạng

$$\begin{pmatrix} a & 0 \\ 0 & a \end{pmatrix}$$

với $$a \in \mathbb{C}^\times$$ tác động tầm thường trên $$\mathbb{P}^1(\mathbb{C})$$, nhóm các biến hình Moebius là nhóm

$$G = \mathrm{PGL}_2(\mathbb{C}) = \mathrm{GL}_2(\mathbb{C})/\mathbb{C}^\times.$$

Nhóm con của $$G$$ cố định điểm $$\infty$$ tương ứng với các ma trận có $$c = 0$$ và vì thế nó chính là nhóm $$B = \mathbb{C}^\times \ltimes \mathbb{C}$$. Nhóm $$G = \mathrm{PGL}_2(\mathbb{C})$$ là nhóm các biến đổi bảo giác của đường thẳng xạ ảnh phức $$\mathbb{P}^1(\mathbb{C})$$.

## 4. Kết luận

Các bài toán hình học trên mặt phẳng đều có thể phát biểu lại thành một bài toán về tỉ số đơn, đại lượng bất biến của nhóm $$B$$ các biến đổi bảo giác của đường thẳng phức $$\mathbb{C}$$, hoặc về tỉ số chéo, đại lượng bất biến của nhóm $$G$$ các biến đổi bảo giác của đường thẳng xạ ảnh phức $$\mathbb{P}^1(\mathbb{C})$$. Trên nguyên tắc mọi bài toán hình học đều có thể chuyển về một bài toán trong lý thuyết bất biến, và giải quyết được trong lý thuyết bất biến bằng thuật toán. Lời giải đôi khi đơn giản hơn, nhưng thường thì cồng kềnh hơn, ít thú vị hơn so với lời giải hình học. Thực ra có thể phiên dịch các lời giải hình học sang lý thuyết bất biến và bản dịch sẽ là một dãy những tính toán bất biến ít nhiều lắt léo. Lời giải như thế tất nhiên có thể sẽ gọn gàng hơn so với lời giải máy móc bằng thuật toán. Tuy nhiên việc tồn tại một thuật toán máy móc để giải quyết tất cả các bài toán hình học sơ cấp làm chuyên ngành này mất đi sức cuốn hút mà nó vốn có.

Hình học hiện đại nghiên cứu nhiều hơn về các nhóm Lie, như nhóm $$\mathrm{PGL}_2(\mathbb{C})$$, và các không gian thuần nhất, như đường thẳng xạ ảnh phức $$\mathbb{P}^1(\mathbb{C})$$, với tác động bắc cầu của nhóm Lie.
