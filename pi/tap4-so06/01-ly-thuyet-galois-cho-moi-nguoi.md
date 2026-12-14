---
layout: pi_article
issue_slug: "tap4-so06"
volume: 4
issue: 6
year: 2020
slug: "ly-thuyet-galois-cho-moi-nguoi"
section: "Đường vào Toán học"
title: "Lý thuyết Galois cho mọi người"
author: "Mikael Davidsson (Phùng Hồ Hải dịch)"
pages: "2–12"
lang: vi
permalink: /pi/tap4-so06/ly-thuyet-galois-cho-moi-nguoi/
---

*Làm thế nào mà một thiếu niên phát minh ra một nhánh toán học mới để giải quyết một câu hỏi mở từ lâu về phương trình?*[^1]

Có thể bạn đã biết, để giải phương trình bậc hai $$ax^2 + bx + c = 0$$, chúng ta sử dụng công thức

$$x_{1,2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.$$

Tồn tại các công thức tương tự cho các phương trình bậc 3 và 4, nhưng chúng bị thiếu vắng một cách bí ẩn từ bậc 5 trở lên. Cụ thể hơn, dường như chúng ta không thể xây dựng các nghiệm phương trình bậc 5 hoặc cao hơn bằng cách chỉ sử dụng phép cộng, phép trừ, phép nhân, phép chia và khai căn (căn bậc hai, căn bậc ba, v.v.). Tại sao vậy, số 5 có gì đặc biệt? Đây là những câu hỏi ám ảnh chàng trai trẻ người Pháp Évariste Galois vào đầu những năm 1800, và đêm trước khi anh ta bị thương nặng trong một cuộc đấu súng, anh ta đã viết ra một lý thuyết về một đối tượng toán học mới gọi là *nhóm* để giải quyết vấn đề một cách thanh thoát đáng ngạc nhiên.

Đây là cách anh ta đã thực hiện:

Tập hợp nghiệm của các phương trình khác nhau có độ phức tạp khác nhau. Một số tập nghiệm phức tạp đến mức chúng không thể được biểu diễn bằng cách chỉ sử dụng các biểu thức đơn giản như căn thức. Nhưng làm thế nào để chúng ta đo lường độ phức tạp của các nghiệm nếu chúng ta thậm chí không thể tính được chúng, và chúng ta nên sử dụng biện pháp nào để đo độ phức tạp?

### Hoán vị các nghiệm và đối xứng

Câu trả lời nằm ở tính đối xứng của các nghiệm. Bạn sẽ hỏi, đối xứng của nghiệm thì liên quan gì? Thậm chí, nó có ý nghĩa gì? Chúng ta hãy thử xét các nghiệm của hai phương trình sau đây để xem có thể hiểu được gì về các nghiệm:

![Nghiệm của hai phương trình bậc 5 trên mặt phẳng phức](/public/pi/tap4-so06/figures/fig01_quintic_roots.svg)

Các nghiệm trên hình bên trái được cho là ít đối xứng hơn so với bên phải. Điều này có thể làm bạn ngạc nhiên, bởi vì theo nghĩa thông thường của từ này, đối xứng thường được sử dụng nếu người ta có thể phản xạ hoặc xoay đối tượng mà không thay đổi hình thức của nó. Theo nghĩa đó, hình ảnh bên trái nhìn đối xứng hơn. Ví dụ: Ngôi sao đối xứng hơn trái tim, vì ngoài việc phản chiếu nó, người ta cũng có thể xoay nó.

Nhưng ở đây, chúng ta sẽ có một cái nhìn rộng hơn về các phép đối xứng. Chúng ta sẽ không hạn chế ở các phép đối xứng và quay, bất kỳ phép biến đổi đối tượng mà không thay đổi hình thức của nó đều được chấp nhận. Trong trường hợp các nghiệm, điều này có nghĩa là bất kỳ phép đổi chỗ (hoán vị) các nghiệm theo thứ tự bất kỳ đều hợp lệ. Càng nhiều phép biến đổi nghĩa là càng đối xứng. Có thể kiểm tra, với các nghiệm ở hình bên phải, mọi hoán vị các nghiệm theo bất kỳ thứ tự nào đều được chấp nhận, số các hoán vị đó lên tới $$5! = 120$$, vì vậy nó có tính đối xứng cao. Nhưng trong hình bên trái, nếu chúng ta hoán đổi $$r_2 \leftrightarrow r_4$$ bằng cách biến đổi $$i \leftrightarrow -i$$[^2] chúng ta nhất thiết cũng hoán đổi $$r_3 \leftrightarrow r_5$$. Điều này hạn chế các phép biến đổi, và do đó không cho ta tất cả các hoán vị. Các nghiệm ở hình bên trái ít đối xứng hơn.

Một phép hoán vị các nghiệm được gọi là một "tự đẳng cấu", và nếu nhóm chúng lại với nhau, chúng ta sẽ có được cái gọi là "nhóm" (tôi sẽ còn quay lại các định nghĩa rõ hơn về tự đẳng cấu và các nhóm).

Điều này có nghĩa là nhóm biểu diễn các đối xứng của nghiệm lớn hơn và phức tạp hơn đối với các nghiệm ở hình bên phải. Trong thực tế, nhóm trong trường hợp này phức tạp đến mức các nghiệm không thể mô tả được bằng cách sử dụng căn thức.

Làm sao để biết một nhóm phức tạp đến mức nào? Để hiểu điều này cần một chút lý thuyết.

### Kích thước của phương trình bậc năm

Đầu tiên, ta hãy xem kích thước của một nhóm. Làm thế nào để biết rằng tồn tại một số phương trình bậc năm có nhóm tới 120 phần tử?

Một phương trình bậc năm thường có dạng thế này:

$$x^5 + ax^4 + bx^3 + cx^2 + dx + e = 0.$$

Nhưng nếu chúng ta quan tâm tới nghiệm của phương trình, chúng ta có thể nói nó trông như thế này:

$$\begin{aligned}
(x - r_1)(x - r_2)(x - r_3)(x - r_4)(x - r_5) &= x^5 - (r_1 + r_2 + r_3 + r_4 + r_5)x^4 \\
&\quad + (r_1r_2 + r_1r_3 + \cdots + r_4r_5)x^3 - \cdots \\
&\quad - r_1r_2r_3r_4r_5 = 0.
\end{aligned}$$

Nghĩa là, hằng số $$a, b, c, d, e$$ trong phương trình đầu tiên được thay thế bằng biểu thức đối xứng của các nghiệm:

$$\begin{aligned}
a &= -(r_1 + r_2 + r_3 + r_4 + r_5) \\
b &= r_1r_2 + r_1r_3 + \cdots + r_4r_5 \\
&\;\vdots \\
e &= -(r_1r_2r_3r_4r_5).
\end{aligned}$$

Nhìn cụ thể vào tất cả các số hạng, người ta phát hiện ra rằng việc hoán đổi các nghiệm không ảnh hưởng đến phương trình (bạn hãy thử kiểm tra điều đó với hệ số $$b$$ xem sao). Điều này đúng cho đa thức với bậc bất kỳ. Vì chúng ta có thể hoán vị tất cả các nghiệm, chúng ta có thể rút ra kết luận rằng nhóm đối xứng cho một phương trình bậc năm tổng quát như thế này thực tế bao gồm tất cả các hoán vị, còn được ký hiệu là $$S_5$$ (nhóm đối xứng của cấp 5).

### Trường và tự đẳng cấu

Bây giờ chúng ta sẽ mở rộng định nghĩa về tự đẳng cấu một chút, chúng không chỉ là các phép biến đổi các nghiệm. Để làm điều này, chúng tôi cần giới thiệu một khái niệm gọi là trường. Bạn có thể hỏi, tại sao chúng ta muốn làm điều đó? Lý do là, trong khi làm việc với nghiệm và hoán vị của chúng cũng thú vị, thì làm việc với các trường và tự đẳng cấu của chúng lại dễ dàng. Vẫn là các phép biến đổi đó, các bạn đừng lo lắng, chỉ là chúng được xem xét theo một cách khác.

Chẳng hạn, nếu phương trình là $$x^2 - 2 = 0$$, thay vì làm việc với các nghiệm $$r_1 = \sqrt{2}$$ và $$r_2 = -\sqrt{2}$$, chúng tôi sẽ giới thiệu trường $$\mathbb{Q}(\sqrt{2})$$. Đây là tập hợp gồm tất cả các số hữu tỉ $$\mathbb{Q}$$ bổ sung thêm $$\sqrt{2}$$, nó được gọi là một phần tử mở rộng trường. Cụ thể, $$\mathbb{Q}(\sqrt{2})$$ bao gồm các số có dạng $$a + b\sqrt{2}$$ với $$a, b \in \mathbb{Q}$$. Để có thể mô tả nghiệm của phương trình, chúng ta cần trường $$\mathbb{Q}(\sqrt{2})$$. Đối với mỗi một mở rộng trường (và cũng có thể đối tượng toán học khác), chúng tôi có một số những phép biến đổi $$\sigma$$, biến một số thành một số duy nhất trong cùng trường đó và thỏa mãn các điều kiện $$\sigma(a + b) = \sigma(a) + \sigma(b)$$ và $$\sigma(ab) = \sigma(a)\sigma(b)$$. $$\sigma$$ là một phép biến đổi của trường được mở rộng và không ảnh hưởng tới phần trong trường $$\mathbb{Q}$$. Các biến đổi như vậy được gọi là những tự đẳng cấu. Một cách ngẫu nhiên, chúng hoán vị các nghiệm. Điều này là do đối với một nghiệm $$r$$ của phương trình, ta có:

$$\begin{aligned}
r^5 + ar^4 + br^3 + cr^2 + dr + e &= 0 \\
\sigma(r^5 + ar^4 + br^3 + cr^2 + dr + e) &= \sigma(0) \\
\sigma(r)^5 + a\sigma(r)^4 + b\sigma(r)^3 + c\sigma(r)^2 + d\sigma(r) + e &= 0
\end{aligned}$$

(vì $$\sigma$$ không thay đổi tập $$\mathbb{Q}$$, mà $$a, b, c, d$$ và $$e$$ nằm trong $$\mathbb{Q}$$). Điều này có nghĩa là $$\sigma(r)$$ cũng là một nghiệm của phương trình. Do

$$\sigma(r_1) - \sigma(r_2) = \sigma(r_1) + \sigma(-1)\sigma(r_2) = \sigma(r_1 - r_2) \neq 0,$$

các nghiệm nhận được qua phép biến đổi cũng khác nhau, vì chúng ta có cả 5 nghiệm, nên chúng phải là 5 nghiệm ban đầu. Nghĩa là $$\sigma$$ hoán vị các nghiệm.

Tất nhiên, lập luận trên cũng đúng cho phương trình với bậc bất kỳ.

**Tóm lại:**

1. Chúng ta có phương trình.
2. Phương trình đó có một trường chứa một số phần tử là các nghiệm của phương trình.
3. Mở rộng trường đó cho ta một nhóm, bao gồm tất cả các tự đẳng cấu của trường.

### Hai ví dụ với đa thức bậc ba

**Ví dụ 1:** Phương trình: $$x^3 - x^2 - 2x + 2 = 0$$.

![Nghiệm của phương trình x^3 - x^2 - 2x + 2 = 0](/public/pi/tap4-so06/figures/fig02_cubic1_roots.svg)

Các nghiệm là $$1, \sqrt{2}$$ và $$-\sqrt{2}$$ (bạn có thể tự kiểm tra điều này bằng cách thay các giá trị vào), vì vậy trường mở rộng của phương trình là $$\mathbb{Q}(\sqrt{2})$$.

Chúng ta hãy viết ra tất cả những hoán vị khác nhau các nghiệm (ở đây $$e$$ ký hiệu hoán vị đồng nhất, nó không thay đổi nghiệm nào cả):

$$\begin{aligned}
&(e) \\
&(\sqrt{2} \leftrightarrow -\sqrt{2}) \\
&(1 \leftrightarrow \sqrt{2}) \\
&(1 \leftrightarrow -\sqrt{2}) \\
&(\sqrt{2} \leftrightarrow -\sqrt{2}) \text{ và } (1 \leftrightarrow \sqrt{2}) \\
&(\sqrt{2} \leftrightarrow -\sqrt{2}) \text{ và } (1 \leftrightarrow -\sqrt{2}).
\end{aligned}$$

Ta thử kiểm tra các tính chất của một hoán vị, chẳng hạn, xét $$(\sqrt{2} \leftrightarrow -\sqrt{2})$$, ký hiệu nó là $$\sigma_1$$:

$$\begin{aligned}
\sigma_1(\sqrt{2} + (-\sqrt{2})) &= \sigma_1(0) = 0 \\
&= \sigma_1(\sqrt{2}) + \sigma_1(-\sqrt{2}) \\
\sigma_1(\sqrt{2}(-\sqrt{2})) &= \sigma_1(-2) = -2 \\
&= \sigma_1(\sqrt{2})\sigma_1(-\sqrt{2}).
\end{aligned}$$

Các điều kiện đều được thỏa mãn. Xét một hoán vị khác, $$(1 \leftrightarrow \sqrt{2})$$, ký hiệu bởi $$\sigma_2$$:

$$\begin{aligned}
\sigma_2(\sqrt{2} + (-\sqrt{2})) &= \sigma_2(0) = 0 \\
\sigma_2(\sqrt{2}) + \sigma_2(-\sqrt{2}) &= 1 - \sqrt{2} \\
\sigma_2(\sqrt{2}(-\sqrt{2})) &= \sigma_2(-2) = -2 \\
\sigma_2(\sqrt{2})\sigma_2(-\sqrt{2}) &= -\sqrt{2}.
\end{aligned}$$

Rõ ràng $$\sigma_2$$ không phải là một tự đẳng cấu, vì vậy chúng ta phải loại bỏ nó. Hoán vị tiếp theo gặp vấn đề tương tự, vậy chỉ còn lại các hoán vị là $$e$$ và $$\sigma_1$$. Đây được gọi là nhóm cyclic $$C_2$$ vì chúng ta chỉ có thể hoán vị vòng quanh hai số.

**Ví dụ 2:** Phương trình: $$x^3 - 2 = 0$$. Các nghiệm là $$\sqrt[3]{2}, \sqrt[3]{2}e^{\frac{2\pi i}{3}}, \sqrt[3]{2}e^{\frac{4\pi i}{3}}$$.

Như vậy các mở rộng trường tương ứng là $$\mathbb{Q}(\sqrt[3]{2}, e^{\frac{\pi i}{3}})$$ hay $$\mathbb{Q}(\sqrt[3]{2}, \zeta)$$ với $$\zeta = e^{\frac{\pi i}{3}}$$. Các nghiệm được biểu diễn trên hình vẽ như sau:

![Nghiệm của phương trình x^3 - 2 = 0](/public/pi/tap4-so06/figures/fig03_cubic2_roots.svg)

Ta có thể thử các hoán vị của những nghiệm này, và sẽ nhận thấy tất cả chúng đều là tự đẳng cấu. Như vậy có $$3! = 6$$ tự đẳng cấu, đó là tất cả các hoán vị của các nghiệm, vì vậy nhóm đối xứng là $$S_3$$.

Một nhận xét thú vị khác về hình trên là nó trông giống như một tam giác đều và các tự đẳng cấu tương ứng với các phép quay và phản xạ hình tam giác. Nếu các tự đẳng cấu tương ứng với các đối xứng của một đa giác theo cách này, thì nhóm đối xứng được gọi là nhóm nhị diện (dihedral). Trong trường hợp này là $$D_3$$. Thông thường các nhóm của tất cả các hoán vị là $$S_n$$ không giống như các nhóm nhị diện $$D_n$$, nhưng trong trường hợp $$n = 3$$ chúng cùng là một nhóm.

### Nhóm

Bây giờ có lẽ là một thời điểm thích hợp để có một cuộc thảo luận kỹ hơn một chút về các nhóm. Như ta thấy, các nhóm xuất hiện như là một tập các hoán vị của các nghiệm, nhưng cũng có thể được xem như là một tập các tự đẳng cấu, hoặc các phép quay và phản xạ của các hình hình học có tính đối xứng. Bất kỳ tập hợp các biến đổi của một đối tượng mà không làm thay đổi cách nó thể hiện đều có thể được coi là một nhóm. Nhưng, chúng ta thực sự có thể nhìn vào các biến đổi mà không cần bận tâm về đối tượng đối xứng mà chúng tác động lên. Cũng giống như cách chúng ta không bận tâm về đống táo khi làm các phép tính số học, chúng ta chỉ cần tuân theo các quy tắc, hay có thể định nghĩa một số quy tắc mà các phép biến đổi của một nhóm tuân theo và sử dụng chúng.

Các quy tắc đó có thể mô tả như sau:

Nếu chúng ta lần đầu tiên thực hiện một biến đổi, và sau đó thực hiện một biến đổi nữa, chúng ta sẽ nhận được một biến đổi thứ ba vẫn ở trong nhóm. Ví dụ, nhóm $$C_4$$ là nhóm gồm tất cả các phép quay mà ta có thể thực hiện trên một hình vuông. Nếu $$a$$ là phép quay góc $$90^\circ$$, $$b$$ là phép quay góc $$180^\circ$$ và $$c$$ là phép quay góc $$270^\circ$$, thì $$a * b = c$$. Ở đây ký hiệu $$*$$ hàm ý rằng đầu tiên thực hiện $$b$$ sau đó thực hiện $$a$$, và thường được gọi là (phép) nhân vì nó tương tự với phép nhân các số. Theo quy tắc trên, $$c$$ phải nằm trong nhóm. Điều này được gọi là tính đóng của phép nhân.

Ta cũng yêu cầu sự hiện diện của phép đồng nhất $$e$$, và nó không làm gì cả. Với mỗi biến đổi cũng yêu cầu sự tồn tại của phép biến đổi ngược lại. Bây giờ, chúng ta có thể tìm hiểu các tính chất của các nhóm khác nhau mà không cần quan tâm tới nghiệm hay đa giác.

### Hình dung các nhóm

Có hai cách để hình dung các nhóm như sau:

**Bảng Cayley**

| | $$e$$ | $$r$$ | $$r^2$$ | $$f$$ | $$rf$$ | $$r^2f$$ |
|---|---|---|---|---|---|---|
| **$$e$$** | $$e$$ | $$r$$ | $$r^2$$ | $$f$$ | $$rf$$ | $$r^2f$$ |
| **$$r$$** | $$r$$ | $$r^2$$ | $$e$$ | $$rf$$ | $$r^2f$$ | $$f$$ |
| **$$r^2$$** | $$r^2$$ | $$e$$ | $$r$$ | $$r^2f$$ | $$f$$ | $$rf$$ |
| **$$f$$** | $$f$$ | $$r^2f$$ | $$rf$$ | $$e$$ | $$r^2$$ | $$r$$ |
| **$$rf$$** | $$rf$$ | $$f$$ | $$r^2f$$ | $$r$$ | $$e$$ | $$r^2$$ |
| **$$r^2f$$** | $$r^2f$$ | $$rf$$ | $$f$$ | $$r^2$$ | $$r$$ | $$e$$ |

Trên đây là bảng Cayley cho một tam giác đều (nhóm $$D_3$$). Đó là tất cả các phần tử của nhóm và những phần tử nhận được khi nhân chúng với nhau. Ví dụ, nếu ta thực hiện một phép quay $$120^\circ$$ (ký hiệu là $$r$$) và sau đó thực hiện phép quay $$r$$ một lần nữa chúng ta có được phép quay $$240^\circ$$: $$r * r = r^2$$, như có thể thấy trong bảng. Nếu chúng ta làm phép phản xạ và quay $$120^\circ$$ — $$rf$$, sau một phép quay $$r$$ thì kết quả chỉ là một phép lật (bạn đọc hãy kiểm tra). Lưu ý là các phần tử $$f$$ và $$r$$ không giao hoán với nhau. Một nhóm mà các phần tử giao hoán với nhau (trong phép nhân) được gọi là một nhóm abel.

Bảng cụ thể này vẫn còn rất đối xứng, nhưng trong trường hợp tổng quát ta không còn thấy tính đối xứng đó nữa. Bất kỳ phép nhân nào đối với các phần tử mà tuân theo các quy tắc đều hợp lệ.

**Đồ thị Cayley**

Dưới đây là đồ thị Cayley $$D_3$$. Ở đây các phần tử được trình bày nhằm thể hiện cách đi từ phần tử này tới phần tử khác, trong đó các cạnh là các thao tác. Ta cần phép quay $$120^\circ$$ — $$r$$ và phép đối xứng $$f$$, các phép toán này ($$r$$ và $$f$$) cũng được gọi là các phần tử sinh của nhóm bởi vì ta có thể tạo ra cả nhóm nhờ chúng, bắt đầu từ phần tử đơn vị.

![Đồ thị Cayley của nhóm D3](/public/pi/tap4-so06/figures/fig04_cayley_d3.svg)

### Tác dụng của nhóm

Các nhóm có ích ở bất kỳ nơi nào có sự đối xứng. Ví dụ, các nhóm đối xứng hình nền được sử dụng để mô tả các hình nền với hoa văn đối xứng. Có một số hình nền có thể được xoay $$180^\circ$$, một số hình nền có thể được phản xạ và một số có cả hai tính chất, và vân vân. Người ta phát hiện ra rằng, chỉ có 17 nhóm đối xứng hình nền và như vậy có thể phân loại được tất cả các loại hình nền đối xứng một cách chi tiết.

Các hình nền thuộc nhóm *p6m* thể hiện các đối xứng quay và phản xạ trên mặt phẳng. Đáng ngạc nhiên hơn là vai trò của các nhóm trong vật lý. Có vẻ như các quy luật tự nhiên tuân theo sự đối xứng nhất định. Ví dụ: nếu một vật chuyển động theo định luật thứ hai của Newton $$F = ma$$, thì sau 10 phút nó vẫn chuyển động như vậy. Việc các quy luật tự nhiên không hề thay đổi từ ngày này sang ngày khác dường như chỉ ra chúng đối xứng đối với biến đổi thời gian. Chúng cũng không thay đổi từ nơi này sang nơi khác, nên các biến đổi trong không gian cũng được phép. Vì các biến đổi thời gian và không gian có thể được thực hiện với độ lớn nhỏ tùy ý, các nhóm mô tả chúng là các nhóm Lie, chứa vô hạn các phần tử.

Điều thú vị là hóa ra mỗi đối xứng này đều liên quan đến một định luật bảo toàn. Đối xứng thời gian dẫn đến sự bảo toàn năng lượng, đối xứng không gian dẫn đến bảo toàn động lượng, đối xứng góc mô-men động lượng (thiên nhiên trông giống nhau từ mọi góc độ) bảo toàn động lượng góc và vân vân. Điều này đã được Emmy Noether chứng minh chỉ bằng cách kết hợp các đối xứng với nguyên lý tác động cực tiểu, một quy luật tự nhiên nói rằng thiên nhiên có xu hướng "đi theo con đường ngắn nhất".

Thật thú vị khi có thể giải thích sự phức tạp và sự hỗn loạn của tự nhiên bằng các khái niệm trực quan như "quy luật của Tự nhiên không thay đổi từ ngày này qua ngày khác" và "thiên nhiên có xu hướng đi theo con đường ngắn nhất".

### Trở lại với các trường

Kết thúc khúc dạo đầu, chúng ta đang ở đâu? Ta đã nói về phương trình $$x^3 - 2 = 0$$ cùng các nghiệm và trường của nó. Trường của phương trình này là $$\mathbb{Q}(\sqrt[3]{2}, \zeta)$$ (với $$\zeta = e^{\frac{2\pi i}{3}}$$) và sẽ rất tự nhiên khi nghĩ rằng nó bao gồm các phần tử dạng $$a + b\sqrt[3]{2} + c\zeta$$, nhưng điều đó là sai. Lý do cho điều này là vì chúng ta muốn trường này đóng đối với phép cộng và phép nhân. Cụ thể, nếu chúng ta cộng hoặc nhân hai số trong trường thì kết quả vẫn ở trong trường. Chẳng hạn $$\sqrt[3]{2}$$ và $$\zeta$$ đều thuộc trường trên nhưng $$\sqrt[3]{2}\zeta$$ thì không. Trường $$\mathbb{Q}(\sqrt[3]{2}, \zeta)$$ bao gồm các phần tử có dạng:

$$a + b\sqrt[3]{2} + c\sqrt[3]{4} + d\zeta + e\sqrt[3]{2}\zeta + f\sqrt[3]{4}\zeta$$

với $$a, b, c, d, e, f$$ nằm trong $$\mathbb{Q}$$.

### Trường con và nhóm con

Nhìn lại các ví dụ về bậc 3, ta thấy

$$\begin{aligned}
\mathbb{Q}(\sqrt{2}) &\to C_2 \\
\mathbb{Q}(\sqrt[3]{2}, \zeta) &\to S_3 \; (= D_3).
\end{aligned}$$

Có vẻ như trường và nhóm thứ hai phức tạp hơn trường và nhóm thứ nhất. Chúng ta có thể đoán điều này bằng cách chỉ đếm số các số hạng trong biểu diễn của một phần tử trong trường hoặc số lượng các tự đẳng cấu trong nhóm. Nhưng chỉ đếm thôi không thực sự thể hiện được độ phức tạp. Lấy ví dụ nhóm $$C_{12}$$. Nó có rất nhiều phần tử, nhưng nó chỉ quay tròn các nghiệm, vì vậy nó không thực sự phức tạp. Một trường tương ứng là $$\mathbb{Q}(e^{i\frac{\pi}{6}})$$. Nó chứa $$e^{i\frac{\pi}{6}}, e^{i\frac{2\pi}{6}}, \dots$$ nhưng trường này cũng không phức tạp lắm.

Tôi cần nhắc lại với bạn đọc rằng, quan tâm về độ phức tạp một nhóm sẽ là chìa khóa để hiểu tại sao một số nghiệm không thể được mô tả bởi căn thức.

Để có được một cách đánh giá tốt nhất về độ phức tạp, ta cần khái niệm trường con và nhóm con. Một trường con là khi bạn loại bỏ một số phần tử nhưng bạn vẫn có một trường đóng. Tương tự, một nhóm con là khi bạn loại bỏ một số tự đẳng cấu nhưng vẫn có một nhóm đóng.

Trong trường hợp $$\mathbb{Q}(\sqrt{2})$$, điều duy nhất người ta có thể làm là loại bỏ $$\sqrt{2}$$ trong trường và một trong hai tự đẳng cấu trong nhóm (chúng ta không thể loại bỏ phép đồng nhất mà vẫn có một nhóm).

Đối với trường hợp thứ hai $$\mathbb{Q}(\sqrt[3]{2}, \zeta)$$, tình hình phức tạp hơn một chút. Ta có thể làm một cách thủ công để có các trường/nhóm con bằng cách loại bỏ từng phần tử một và xem kết quả có phải là trường/nhóm con hay không. Ta có biểu đồ sau:

![Mạng lưới trường con của Q(cbrt(2), zeta) và nhóm con của S3](/public/pi/tap4-so06/figures/fig05_lattices_s3.svg)

Thật thú vị, cả trường và nhóm của nó đều có bốn thành phần. Ta có thể phỏng đoán rằng các nhóm con luôn chứa chính xác các tự đẳng cấu của các trường con. Thực tế không phải như vậy.

### Trường cố định

Các bạn đừng lo, vấn đề chỉ phức tạp hơn một chút, ta gần tới đích rồi. Chúng ta sẽ thử tìm hiểu vấn đề thông qua trường $$\mathbb{Q}(\sqrt[4]{2}, i)$$ và các trường con của nó.

Nhóm hoán vị của trường $$\mathbb{Q}(\sqrt[4]{2}, i)$$ là $$D_4$$. Các trường con của nó và các nhóm con của $$D_4$$ được biểu diễn như sau:

![Mạng lưới trường con của Q(2^(1/4), i) và nhóm con của D4](/public/pi/tap4-so06/figures/fig06_lattices_d4.svg)

Mạng lưới các nhóm con trong bức tranh này được đảo ngược, với $$D_4$$ ở phía dưới đáy, tôi sẽ đề cập tới điều đó ngay sau đây, trước tiên ta hãy so sánh các trường con với các nhóm con. $$\mathbb{Q}(\sqrt[4]{2}, i)$$ có 5 trường con lớn và 3 trường con nhỏ hơn, nhưng $$D_4$$ chỉ có 3 nhóm con lớn và 5 nhóm con nhỏ hơn, có vẻ như không có đủ các nhóm lớn để hoán vị 5 trường lớn. Nếu tìm hiểu kỹ các nhóm con và trường con, cuối cùng bạn sẽ đi đến kết luận là các nhóm con thực sự không hoán vị các trường con; thay vào đó, chúng hoán vị những phần tử không nằm trong trường con, nói cách khác, chúng "giữ ổn định" hoặc không "động chạm" các trường con.

Chẳng hạn nhóm $$\langle f \rangle$$ giữ ổn định $$\mathbb{Q}(\sqrt[4]{2})$$ và $$\langle r, f \rangle$$ giữ ổn định $$\mathbb{Q}$$.

Tại sao không giống như cách như chúng ta đã đoán trước đây? Tôi không có một cách trực quan nào để khám phá điều này, cách mà tôi thấy là phát hiện ra nó theo kinh nghiệm và bây giờ chúng ta có thể cố gắng chứng minh điều đó. Dưới đây là một giới thiệu sơ lược về chứng minh này.

### Phác thảo định lý cơ bản của lý thuyết Galois và sơ đồ chứng minh

Tôi muốn chỉ ra rằng nếu đảo ngược mạng lưới các nhóm con từ trên xuống dưới, chúng ta sẽ thu được một tương ứng $$1 - 1$$ với mạng lưới các trường con, trong đó các trường là trường ổn định của các nhóm.

Đầu tiên, ta cần thấy rằng đây là một quyết định hợp lý. Ở nhóm dưới cùng, chúng ta có tất cả các tự đẳng cấu, tất nhiên là chúng biến đổi mọi phần tử, trừ $$\mathbb{Q}$$ (chúng cố định $$\mathbb{Q}$$), và ở trên cùng, chúng ta chỉ có tự đẳng cấu đồng nhất, nó không thay đổi bất kỳ phần tử nào (cố định mọi thứ).

Nếu chúng ta bắt đầu ở nhóm dưới cùng và loại bỏ một vài tự đẳng cấu, các tự đẳng cấu bị loại bỏ sẽ không còn biến đổi một phần nhỏ của trường, nghĩa là chúng sẽ ổn định phần đó của trường. Khi chúng ta loại bỏ nhiều tự đẳng cấu hơn, một phần lớn hơn của trường sẽ không bị ảnh hưởng và do đó chúng ta sẽ có một trường ổn định lớn hơn.

Để chặt chẽ hơn, chúng ta sẽ cần so sánh kích thước của các nhóm và các trường. Kích thước của nhóm, tất nhiên, là số lượng tự đẳng cấu trong đó. Kích thước của trường là số lượng các thành phần. Hai giá trị này hóa ra lại giống nhau, nhưng tại sao lại như vậy?

Trước tiên, nếu ta mở rộng trường $$\mathbb{Q}$$ bởi một số đại số $$\alpha$$, trường nhận được, ký hiệu là $$\mathbb{Q}(\alpha)$$, sẽ bao gồm những phần tử dạng

$$a_0 + a_1\alpha + \cdots + a_{n-1}\alpha^{n-1},$$

với $$n$$ là bậc của đa thức bậc nhỏ nhất nhận $$\alpha$$ là nghiệm, gọi là đa thức tối thiểu của $$\alpha$$. Chẳng hạn, nếu $$\alpha = \sqrt[3]{2}$$, đa thức bậc nhỏ nhất đó là $$x^3 - 2$$, có bậc 3. Có một điều thú vị là $$\mathbb{Q}(\alpha)$$ đẳng cấu với mở rộng bởi bất kỳ nghiệm nào khác của đa thức tối thiểu của $$\alpha$$. Một nhận xét quan trọng khác là, mở rộng của $$\mathbb{Q}$$ bởi nhiều phần tử có thể nhận được chỉ thông qua việc mở rộng $$\mathbb{Q}$$ bởi một phần tử nào đó, những phần tử như vậy được gọi là phần tử nguyên thủy trong trường. Ví dụ, đối với mở rộng $$\mathbb{Q}(\sqrt[3]{2}, \zeta)$$, ta có thể chọn phần tử nguyên thủy là $$\sqrt[3]{2} + \zeta$$.

Ta hãy xét một đa thức bất khả quy với hệ số trong $$\mathbb{Q}$$ và xét mở rộng $$E$$ của $$\mathbb{Q}$$ bởi tất cả các nghiệm của đa thức đó. Gọi $$G$$ là nhóm các tự đẳng cấu của trường nhận được. Mục tiêu của chúng ta là chỉ ra tương ứng $$1 - 1$$ giữa các nhóm con của $$G$$ và các mở rộng của $$\mathbb{Q}$$ nằm trong $$E$$. Cụ thể hơn: nếu ta chọn một nhóm con $$H$$ của $$G$$ và xét trường con $$F$$ trong $$E$$ cố định bởi các phần tử của $$H$$, thì $$F$$ phải là một mở rộng thực sự của $$\mathbb{Q}$$.

Ta sẽ chứng minh điều này nhờ phần tử nguyên thủy $$\alpha$$ của $$E$$. Xét đa thức

$$\prod_{\sigma \in H} (X - \sigma(\alpha)).$$

Các hệ số của đa thức này được cố định bởi tự đẳng cấu trong $$H$$, do đó nằm trong $$F$$. Nếu $$F = \mathbb{Q}$$ thì đa thức này có hệ số hữu tỷ. Nhưng $$\alpha$$ là phần tử nguyên thủy của $$E$$, nghĩa là $$\mathbb{Q}(\alpha) = E$$, do đó $$H$$ là nhóm các tự đẳng cấu của $$E$$, điều này vô lý vì theo giả thiết $$G$$ là nhóm đẳng cấu của $$E$$. Vậy ta đã chứng minh được kết quả quan trọng nhất, nếu $$H$$ là nhóm con thực sự của $$G$$ thì trường cố định của nó thực sự lớn hơn $$\mathbb{Q}$$. Từ đó ta nhận được tương ứng $$1 - 1$$ nhưng đảo ngược thứ tự giữa các nhóm con của $$G$$ và các trường con trong $$E$$.

Đây chỉ là một phác thảo rất sơ bộ sơ đồ chứng minh. Bạn đọc có thể tìm hiểu thêm về chứng minh trong các tài liệu tham khảo.

### Nhóm thương

Bây giờ, chúng ta có thể nhìn vào mạng lưới các nhóm con của phương trình bậc năm và thấy rằng nó thực sự khá phức tạp. Nhưng để gắn kết điều này với các căn thức, chúng ta cần một cách phân tích sự phức tạp giữa nhóm và các nhóm con. Chẳng hạn, $$D_4$$ phức tạp hơn $$C_4$$ bao nhiêu? Để làm điều này, chúng tôi giới thiệu khái niệm "nhóm thương". Nhóm thương về cơ bản là kết quả phép chia các nhóm. Làm thế nào để chia?

Trong phép chia thông thường, chúng ta làm như sau: Để chia 15 quả táo cho 5 người, chúng ta nhóm các quả táo thành 5 cột bằng nhau và mỗi cột sẽ tương ứng với một người. Câu trả lời cho câu hỏi là $$\frac{15}{5} = 3$$, một người nhận một trong các cột, cột nào cũng được vì chúng đều có số lượng táo là 3.

Điều tương tự xảy ra khi chúng ta chia các nhóm. Để chia $$D_4$$ cho $$C_4$$, chúng ta nhóm 8 phần tử của $$D_4$$ thành 4 lớp giống nhau, một lớp ứng với một phần tử trong $$C_4$$. Bằng cách nào để chúng ta làm cho các lớp giống nhau? Tình huống không giống như khi chia các quả táo. Các tự đẳng cấu có thể rất khác nhau. Thực tế là không phải lúc nào cũng có thể chia được chính vì điều đó. Nhưng đôi khi một nhóm có thể được chia thành các "lớp kề". Giả sử chúng ta chia $$D_4$$ thành 4 phần bằng nhau với 2 phần tử trong mỗi phần. Nếu may mắn, chúng ta có thể có 4 nhóm các phần tử, trong đó mối quan hệ giữa hai phần tử giống nhau trong tất cả các nhóm. Để có thể làm điều này, nhóm ban đầu phải hiển thị mức độ tương tự cao giữa các phần tử. Để thấy điều này, chúng ta hãy nhìn vào biểu đồ Cayley của $$D_4$$.

![Biểu đồ Cayley của nhóm D4](/public/pi/tap4-so06/figures/fig07_cayley_d4.svg)

Như ta có thể thấy, có một mức độ tương tự cao ở đây. Các góc trên bên trái, trên bên phải, dưới bên trái và dưới bên phải đều trông giống nhau. Đây là các lớp kề của chúng ta.

Vì vậy, về cơ bản $$D_4/C_4$$ là một trong những lớp kề này, chính là nhóm $$C_2$$. Do đó:

$$D_4 / C_4 = C_2.$$

Bây giờ, với khái niệm nhóm thương, chúng ta thực sự có một khái niệm về cách xây dựng các nhóm. Cũng như 21 bao gồm 3 và 7, các nhóm cũng bao gồm các nhóm con của chúng. Và cũng giống như chúng ta có thể lấy các thành phần của một số bằng cách chia, $$21/7 = 3$$, vì vậy chúng ta có thể tạo các thành phần của một nhóm bằng cách lấy thương. Vì $$D_4/C_4 = C_2$$, điều này có nghĩa là nếu chúng ta có nhóm $$C_4$$, chúng ta phải nhân nó với $$C_2$$ để có $$D_4$$. Do sự tương ứng giữa trường và nhóm, việc xây dựng nhóm sẽ có vai trò trong việc xây dựng các trường.

### Căn thức

Trong một mạng lưới các trường, nếu ta bắt đầu từ $$\mathbb{Q}$$ và muốn có $$\mathbb{Q}(\sqrt[4]{2}, i)$$, ta sẽ phải mở rộng trường theo từng bước, mỗi bước sẽ làm cho trường trở nên phức tạp hơn. Nhưng phức tạp hơn bao nhiêu? Nhờ sự tương ứng giữa các trường con và các nhóm con, chúng ta có thể trả lời câu hỏi này. Chẳng hạn, độ phức tạp từ $$\mathbb{Q}(i)$$ sang $$\mathbb{Q}(i, \sqrt{2})$$ giống như độ phức tạp từ nhóm $$\langle r^2 \rangle$$ tới nhóm $$\langle r \rangle$$. Vì $$\langle r \rangle / \langle r^2 \rangle = C_2$$, ta có thể nói rằng độ phức tạp tăng lên là $$C_2$$.

Nhóm mở rộng trường bởi các căn thức là nhóm cyclic. Chứng minh vắn tắt như sau:

Chúng ta muốn xác định nhóm ứng với mở rộng từ $$F$$ sang $$F(\sqrt[n]{a})$$. Giả thiết rằng $$F$$ chứa tất cả các căn bậc $$n$$ của đơn vị: $$\zeta, \zeta^2, \dots$$ Mỗi tự đẳng cấu $$\sigma$$ của $$G(F(\sqrt[n]{a}), F)$$ giữ ổn định $$F$$ được xác định bởi giá trị của nó tại $$\sqrt[n]{a}$$. Chú ý rằng $$\sigma(\sqrt[n]{a})^n = \sigma(a) = a$$. Điều này chỉ có thể xảy ra khi $$\sigma(\sqrt[n]{a}) = \zeta^k \sqrt[n]{a}$$. Như vậy $$\sigma * \tau(\sqrt[n]{a}) = \zeta^{i+j}\sqrt[n]{a}$$. Nghĩa là: hai tự đẳng cấu $$\sigma$$ và $$\tau$$ chỉ tăng lũy thừa của $$\zeta$$. Vì các tự đẳng cấu như $$\sigma$$ và $$\tau$$ đẩy $$\zeta$$ vòng quanh trên đường tròn đơn vị, nhóm nhận được là một nhóm cyclic.

Điều này có nghĩa là, mỗi khi bổ sung thêm một căn thức vào một trường con, độ phức tạp chỉ tăng lên bởi một nhóm cyclic. Nói cách khác, với một mở rộng bởi căn thức, một nhóm thương chỉ có thể có dạng

$$\text{Nhóm con}_1 / \text{Nhóm con}_2 = C_n.$$

### Nhóm con của phương trình bậc năm

Ta sẽ không trình bày hình ảnh mạng lưới các nhóm con của $$S_5$$ vì nó quá lớn, nhưng tôi sẽ nói một vài điều về các nhóm con của nó. Một trong những nhóm con là $$A_5$$ (nhóm đan xen) có thể dễ dàng mô tả. Đi từ $$A_5$$ đến $$S_5$$, ta cần $$S_5 / A_5 = C_2$$. Do đó, chúng ta có thể đến đó bằng các căn thức, đó là tất cả những gì ta làm được. $$A_5$$ không được tạo thành từ các nhóm cyclic. Điều này đúng với bất kỳ $$A_n$$ với $$n \ge 5$$. Do đó, chúng ta không thể đến đó bằng căn thức và vì thế đa thức bậc 5 nói chung không thể được giải được bằng căn thức.

Đó là cách Galois, một thanh niên, đã phát minh ra khái niệm nhóm để giải quyết một câu hỏi mở từ rất lâu về tính giải được của phương trình bậc năm.[^3]

### Chia ba một góc

Một hệ quả thú vị mà ta có được từ các công cụ xung quanh lý thuyết Galois, cụ thể là quy luật về các mở rộng trường, là một chứng minh đẹp đẽ về một bài toán khiến loài người đau đầu từ thời Hy Lạp cổ đại, cụ thể là: Không thể chia ba một góc bằng thước kẻ và com-pa. Rõ ràng người Hy Lạp thích vẽ mọi thứ theo cách này và tò mò về những giới hạn của phương pháp này.

![Dựng trung điểm đoạn thẳng bằng hai đường tròn cắt nhau](/public/pi/tap4-so06/figures/fig08_midpoint_compass.svg)

Một ví dụ là tìm một điểm ở giữa hai điểm khác. Để làm điều này, đặt com-pa ở hai điểm và vẽ một đường tròn xung quanh điểm thứ nhất, và sau đó xung quanh điểm kia. Sử dụng thước kẻ vẽ một đường thẳng nối hai điểm đã cho và đường thẳng nối giao điểm các đường tròn. Chúng giao nhau tại điểm giữa phải tìm. Nhưng làm thế nào để từ cách dựng này chuyển sang lý thuyết trường? Vâng, người ta có thể thấy vấn đề trên như sau, giả sử chúng ta có một trường gồm hai điểm $$(x_1, y_1)$$ và $$(x_2, y_2)$$. Chúng ta muốn mở rộng trường để chứa điểm giữa. Để làm điều này, chúng ta tìm các giao điểm của các đường tròn $$(x - x_1)^2 + (y - y_1)^2 = r$$ và $$(x - x_2)^2 + (y - y_2)^2 = r$$.

Ta nhận được hai điểm mới $$(x_3, y_3)$$ và $$(x_4, y_4)$$. Đường thẳng giữa chúng là $$y = \frac{y_3 - y_4}{x_3 - x_4}x$$. Đường thẳng giữa hai điểm đầu tiên là $$y = \frac{y_1 - y_2}{x_1 - x_2}x$$. Giải hệ phương trình theo $$x$$ để xác định giao điểm.

Rõ ràng, dựng hình bằng thước và com-pa nghĩa là giải các phương trình bậc một và hai.

Vậy thì chia ba một góc nghĩa là gì? Công thức nhân ba một góc cho ta:

$$\cos\theta = 4\cos^3\left(\frac{\theta}{3}\right) - 3\cos\frac{\theta}{3}.$$

Cho $$\theta = 60^\circ$$, thì $$\cos\theta = \frac{1}{2}$$. Đặt $$\alpha = \cos 20^\circ$$. Thì

$$4\alpha^3 - 3\alpha - \frac{1}{2} = 0.$$

Đây là một phương trình bậc 3, do đó

$$[\mathbb{Q}(\alpha) : \mathbb{Q}] = 3.$$

Nhưng do việc dựng hình bằng thước kẻ và com-pa chỉ liên quan đến việc giải phương trình bậc một và hai, các mở rộng trường mỗi lần chỉ có thể có bậc là 2, và sử dụng các điểm mới ta chỉ có thể nhận được các lũy thừa của 2: $$4, 8, 16, \dots$$ nhưng không bao giờ nhận được 3.

### Giải phương trình bậc năm

Cần nhấn mạnh rằng, mặc dù một phương trình bậc năm tổng quát không thể giải được bằng căn thức, nhưng nó có thể giải được nhờ các hàm Theta của Jacobi.

### Tài liệu

[1] *Galois Theory for Beginners: A Historical Perspective*, Jörg Bewersdorff  
[2] `http://pi.math.cornell.edu/kbrown/6310/primitive.pdf`  
[3] `http://abstract.ups.edu/aata/section-field-automorphisms.html`  
[4] `https://kconrad.math.uconn.edu/blurbs/galoistheory/galoiscorrexamples.pdf`  
[5] `https://faculty.math.illinois.edu/~r-ash/Algebra/Chapter6.pdf`  
[6] `https://www.wolframalpha.com/`  
[7] `https://www.wikiwand.com/en/Galois_theory`  
[8] `https://www.wikiwand.com/en/%C3%89variste_Galois`  
[9] `https://www.youtube.com/watch?v=8qkfW35AqrQ`

[^1]: *Galois theory for non-mathematicians*, Towards Data Science, Dec 26, 2019.
[^2]: Ở đây, $$i = \sqrt{-1}$$.
[^3]: `https://www.youtube.com/watch?v=8qkfW35AqrQ`
