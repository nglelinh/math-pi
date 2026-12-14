---
layout: pi_article
issue_slug: "tap4-so01-02"
volume: 4
issue: "1-2"
year: 2020
slug: "doi-xung-ly-thuyet-nhom-va-ly-thuyet-dac-trung"
section: "Đường vào Toán học"
title: "Đối xứng, Lý thuyết nhóm và Lý thuyết đặc trưng"
author: "Nguyễn Ngọc Hưng"
pages: "2–8"
lang: vi
permalink: /pi/tap4-so01-02/doi-xung-ly-thuyet-nhom-va-ly-thuyet-dac-trung/
---

*Bài viết này thảo luận về đối xứng và ý nghĩa của nó trong thế giới xung quanh chúng ta cũng như trong khoa học, mối liên hệ giữa đối xứng và nhóm, và phương pháp nghiên cứu cấu trúc nhóm bằng các đặc trưng.*

## 1. Lời giới thiệu: Nhóm và đối xứng

Đối xứng xuất hiện hầu như ở khắp mọi nơi xung quanh chúng ta. Chúng ta thường dùng các từ *tròn trịa*, *hài hòa*, hay *cân đối* để nói về vẻ đẹp của một vật thể nào đó. Đấy là ta đang nói về tính đối xứng của vật thể đó. Nhiều nghiên cứu thống kê đã chỉ ra rằng những người có khuôn mặt cân đối thì đẹp và hấp dẫn hơn trong mắt mọi người.

Đối xứng cũng xuất hiện nhiều và có ý nghĩa đặc biệt quan trọng trong khoa học tự nhiên nói riêng và khoa học nói chung. Trong Vật lý, nguyên lý đối xứng là nền tảng của các định luật bảo toàn năng lượng và bảo toàn mô men [4]. Trong Hóa học, các phép biến đổi đối xứng được sử dụng để nghiên cứu cấu trúc các phân tử và quỹ đạo chuyển động của chúng [1]. Trong Sinh học, đối xứng được dùng để mô phỏng quá trình tiến hóa của gene và thông tin di truyền trong các cấu trúc DNA/RNA của vi khuẩn và vi rút [8]. Trong Toán học, từ quan sát tính đối xứng của tập hợp các nghiệm của một đa thức, Galois đã chứng minh được rằng các đa thức tổng quát bậc lớn hơn hoặc bằng 5 không thể giải được bằng căn thức [7].

Làm thế nào để nghiên cứu đối xứng một cách có hệ thống?

Nhà toán học thiên tài người Pháp, Évariste Galois (1811–1832), trong cuộc đời ngắn ngủi của mình, đã giải được bài toán 350 tuổi về tính giải được hay không giải được của các đa thức. Một đa thức được gọi là giải được bằng căn thức nếu các nghiệm của chúng có thể được viết ra bằng các số nguyên, các căn thức và các phép toán đại số thông thường như cộng, trừ, nhân, và chia. Xuất phát từ một đa thức bất kỳ, Galois đã xây dựng được một nhóm các phép đối xứng của nó, ngày nay gọi là *nhóm Galois*, và liên hệ được cấu trúc của nhóm này với tính giải được bằng căn thức của đa thức ban đầu.

Ý tưởng ban đầu của Galois về mối liên hệ giữa đối xứng và nhóm được phát triển rộng và sâu thành một nhánh rất quan trọng của Toán học hiện đại, gọi là *Lý thuyết nhóm*. Lý thuyết nhóm là công cụ hữu hiệu nhất để nghiên cứu đối xứng trong hầu hết các ngành khoa học cơ bản ngày nay, như người ta thường nói *Lý thuyết nhóm là ngôn ngữ toán học của đối xứng*.

Vậy chính xác thế nào là một nhóm?

Chúng ta thường quen thuộc với các phép toán cộng, trừ, nhân, chia trên tập các số nguyên $$\mathbb{Z}$$, số hữu tỷ $$\mathbb{Q}$$, hay rộng hơn nữa là số thực $$\mathbb{R}$$, số phức $$\mathbb{C}$$. Thực ra *nhóm toán* được hiểu theo một nghĩa rộng hơn rất nhiều, và không chỉ các tập số thông thường này mới thực hiện được các phép toán, như ta thấy trong định nghĩa tổng quát của một nhóm sau đây.

**Nhóm** là một tập hợp, ký hiệu là $$G$$, cùng với một phép toán, ký hiệu là $$\circ$$, thỏa mãn các quy luật:

- phép toán có tính kết hợp, nghĩa là $$(x \circ y) \circ z = x \circ (y \circ z)$$ với mọi $$x, y, z \in G$$;
- có một phần tử đơn vị trong nhóm, ký hiệu là $$e$$, sao cho $$e \circ x = x \circ e = x$$ với mọi $$x \in G$$;
- mọi phần tử $$x \in G$$ có một *nghịch đảo*, ký hiệu là $$x^{-1}$$, sao cho $$x \circ x^{-1} = x^{-1} \circ x = e$$.

Chúng ta dễ dàng kiểm tra rằng các tập số $$\mathbb{Z}$$, $$\mathbb{Q}$$, $$\mathbb{R}$$, và $$\mathbb{C}$$ cùng với phép cộng có cấu trúc nhóm. Tương tự, các tập số $$\mathbb{Q}\setminus\{0\}$$, $$\mathbb{R}\setminus\{0\}$$, và $$\mathbb{C}\setminus\{0\}$$ cùng với phép nhân cũng có cấu trúc nhóm. Mỗi nhóm này chứa vô hạn các phần tử nên ta gọi là *nhóm vô hạn*. Các phép toán cộng và nhân trong các nhóm này còn có một quy luật nữa: $$x \circ y = y \circ x$$ với mọi $$x, y \in G$$, gọi là tính *giao hoán* của nhóm. Trong mục tiếp theo, chúng ta sẽ biết đến một số ví dụ khác về nhóm không giao hoán, hữu hạn, và ít quen thuộc hơn.

## 2. Nhóm các phép biến đổi đối xứng

Nhóm các phép (biến đổi) đối xứng của một vật thể nào đó có lẽ là những ví dụ sinh động nhất về mối liên hệ giữa nhóm và đối xứng. Chúng ta hãy xem xét các phép đối xứng của một hình vuông. Một phép biến đổi được gọi là đối xứng nếu vị trí của hình vuông được giữ nguyên dưới tác động của phép biến đổi đó. Không khó lắm để ta quan sát thấy hình vuông có tám phép đối xứng: một phép giữ nguyên $$\mathrm{id}$$, ba phép xoay $$r_{90^\circ}, r_{180^\circ}, r_{270^\circ}$$ (theo chiều kim đồng hồ) theo các góc $$90^\circ, 180^\circ, 270^\circ$$, và bốn phép *lật* $$f_d, f_{d'}, f_h, f_v$$ qua hai đường chéo $$d, d'$$ và hai đường ngang $$h$$, dọc $$v$$ chia đôi hình vuông (xem Hình 1).

![Các phép đối xứng của một hình vuông](/public/pi/tap4-so01-02/figures/art01-hinh1-d8-symmetries.svg)

Các phép đối xứng của hình vuông được kết hợp với nhau theo nghĩa: hai phép biến đổi thực hiện nối tiếp nhau sẽ tương đương với một phép biến đổi khác. Lấy ví dụ, hãy lật hình vuông qua đường chéo chính rồi xoay nó một góc $$90^\circ$$, sự kết hợp này sẽ cho ta phép lật dọc: $$r_{90^\circ} \circ f_d = f_v$$ (các phép toán được thực hiện từ phải sang trái). Hình 2 minh họa rõ hơn sự kết hợp của hai phép đối xứng $$f_d$$ và $$r_{90^\circ}$$.

![Sự kết hợp của hai phép đối xứng fd và r90](/public/pi/tap4-so01-02/figures/art01-hinh2-composition.svg)

Chúng ta đã có một phép toán, chính là sự kết hợp, trên tập hợp các phép đối xứng của hình vuông. Đặc biệt hơn, phép toán kết hợp này thỏa mãn ba quy luật trong định nghĩa của nhóm. Do đó, tập các phép đối xứng của hình vuông cùng với phép toán kết hợp có cấu trúc của một nhóm, thường được ký hiệu là $$D_8$$ và gọi là nhóm dihedral cấp $$8$$, vì nó chứa đúng $$8$$ phần tử.

Nhóm $$D_8$$ nằm trong họ các nhóm dihedral $$D_{2n}$$ với $$n \ge 3$$, là nhóm các phép đối xứng của một đa giác đều $$n$$ cạnh. Khi số cạnh $$n$$ lớn dần, tính đối xứng của đa giác sẽ tăng dần, và điều này được thể hiện bằng sự tăng dần của số các phần tử trong nhóm $$D_{2n}$$. Nếu cho $$n$$ hội tụ ra vô cùng, đa giác đều $$n$$ cạnh sẽ hội tụ về một hình tròn và nhóm $$D_{2n}$$ sẽ hội tụ về một nhóm vô hạn gồm các phép xoay một góc bất kỳ quanh một điểm cố định và các phép lật qua một trục bất kỳ đi qua điểm cố định đó. Như vậy ta có thể nói tính đối xứng của hình tròn là *vô hạn*, trong khi đó tính đối xứng của một đa giác đều là *hữu hạn*.

Chúng ta vừa xem xét nhóm các phép đối xứng của một đối tượng hình học. Sau đây chúng ta sẽ tìm hiểu một ví dụ về nhóm các phép đối xứng của một đối tượng đại số, chính là nhóm Galois đã được nhắc đến ở mục trước.

Hãy xét phương trình đa thức bậc $$2$$:

$$x^2 - 6x + 4 = 0.$$

Phương trình này có hai nghiệm: $$x_1 = 3 - \sqrt{5}$$ và $$x_2 = 3 + \sqrt{5}$$. Hai nghiệm này quan hệ với nhau bằng những phương trình đại số với hệ số nguyên, tất cả được tạo ra từ hai phương trình cơ bản nhất:

$$x_1 + x_2 = 6 \quad \text{và} \quad x_1 x_2 = 4.$$

Các bạn có thấy cấu trúc của hai nghiệm $$x_1, x_2$$ và hai phương trình trên rất đối xứng không? Các phương trình này nhìn rất đối xứng vì nếu ta hoán đổi $$x_1$$ với $$x_2$$, cả hai phương trình vẫn còn thỏa mãn!

Nhóm Galois của một đa thức là nhóm các phép đối xứng của tập hợp các nghiệm của đa thức đó. Nhóm này bao gồm tất cả các phép hoán vị (hoán đổi vị trí) các nghiệm sao cho bất kỳ một phương trình với hệ số nguyên nào liên kết các nghiệm với nhau sẽ vẫn còn thỏa mãn sau khi hoán đổi. Nói ngắn gọn hơn, *cấu trúc đại số* của tập nghiệm được giữ nguyên dưới tác động của các phép hoán vị trong nhóm Galois.

Ở ví dụ trên, nhóm Galois của đa thức $$x^2 - 6x + 4$$ có hai phép hoán vị: một phép giữ nguyên và một phép hoán đổi hai nghiệm với nhau. Để hiểu rõ hơn về nhóm Galois, chúng ta xem xét thêm một phương trình đa thức với bậc lớn hơn:

$$x^4 - 16x^2 + 4 = 0.$$

Phương trình này có bốn nghiệm: $$x_1 = \sqrt{3} + \sqrt{5}$$, $$x_2 = \sqrt{3} - \sqrt{5}$$, $$x_3 = -\sqrt{3} + \sqrt{5}$$, và $$x_4 = -\sqrt{3} - \sqrt{5}$$. Các nghiệm này quan hệ với nhau bằng những phương trình đại số với hệ số nguyên như sau:

$$x_1 + x_4 = x_2 + x_3 = 0, \quad x_1 x_2 = x_3 x_4 = -2 \quad \text{và} \quad x_1 x_3 = x_2 x_4 = 2.$$

Nếu ta hoán đổi $$x_1$$ với $$x_2$$ và $$x_3$$ với $$x_4$$, tất cả các phương trình trên vẫn còn thỏa mãn. Do đó, phép hoán vị $$(x_1, x_2, x_3, x_4) \to (x_2, x_1, x_4, x_3)$$ là một phần tử trong nhóm Galois của đa thức $$x^4 - 16x^2 + 4$$. Nếu nhìn kỹ hơn nữa, ta có thể tìm ra tất cả bốn phép hoán vị trong nhóm này:

$$\begin{aligned}
(x_1, x_2, x_3, x_4) &\to (x_1, x_2, x_3, x_4) \\
(x_1, x_2, x_3, x_4) &\to (x_2, x_1, x_4, x_3) \\
(x_1, x_2, x_3, x_4) &\to (x_3, x_4, x_1, x_2) \\
(x_1, x_2, x_3, x_4) &\to (x_4, x_3, x_2, x_1)
\end{aligned}$$

Nhóm các phép hoán vị của một tập với $$n$$ phần tử gọi là nhóm đối xứng bậc $$n$$, ký hiệu là $$S_n$$. Nó có tất cả $$n!$$ phép hoán vị. Nhóm Galois của đa thức $$x^4 - 16x^2 + 4$$ thực ra là một nhóm con rất nhỏ của nhóm đối xứng bậc $$4$$ vì nó chỉ có $$4$$ phép hoán vị trong tất cả $$24$$ phép hoán vị trong $$S_4$$. Kết quả chính của Lý thuyết Galois nói rằng, một đa thức là giải được bằng căn thức nếu và chỉ nếu nhóm Galois của đa thức đó là đủ "đơn giản", theo một nghĩa nào đó. Cả hai đa thức chúng ta vừa xem xét đều giải được bằng căn thức vì các nhóm Galois của chúng tương đối đơn giản. Có những đa thức bậc $$5$$, ví dụ như $$x^5 - 10x + 2$$, với nhóm Galois là toàn bộ $$S_5$$, đủ phức tạp để làm cho các đa thức đó không thể giải được bằng căn thức!

Lý thuyết Galois cho thấy sự liên quan mật thiết giữa nhóm các phép đối xứng của tập nghiệm và khả năng viết ra các nghiệm này bằng căn thức và các phép toán thông thường. Tổng quát hơn, các tính chất và cấu trúc của một vật thể luôn có mối liên quan mật thiết với các tính chất và cấu trúc của nhóm các phép đối xứng của nó. Do đó, càng biết nhiều thông tin về nhóm các phép đối xứng của một vật thể, ta càng hiểu biết hơn về vật thể đó. Mệnh đề này, mặc dù được phát biểu không chặt chẽ lắm, tự nhiên đến mức không ai nghi ngờ tính đúng đắn của nó.

## 3. Biểu diễn và Đặc trưng

Phân tích ở mục trước cho ta thấy tầm quan trọng của việc nghiên cứu cấu trúc các nhóm. Để hiểu được cấu trúc một nhóm như thế nào, người ta thường xem xét cách nó *tác động* lên các vật thể khác nhau như thế nào. Chúng ta đã thấy nhóm dihedral $$D_8$$ tác động lên một hình vuông thông qua các phép xoay và phép lật. Liệu $$D_8$$ có tác động lên các đối tượng khác?

Tác động của $$D_8$$ lên một hình vuông thực chất là tác động hoán vị lên các đỉnh $$\{a, b, c, d\}$$ của hình vuông. Ví dụ, tác động của phép xoay $$r_{90^\circ}$$ chính là phép hoán vị từ $$(a, b, c, d)$$ sang $$(b, c, d, a)$$. Do đó ta có một ánh xạ

$$\tau: D_8 \to S_4$$

chuyển mỗi phép đối xứng của hình vuông sang phép hoán vị tương ứng trên bốn phần tử $$\{a, b, c, d\}$$. Ánh xạ này không phải là một ánh xạ tùy ý mà nó có một tính chất rất đặc biệt $$\tau(x) \circ \tau(y) = \tau(x \circ y)$$ với mọi $$x, y \in D_8$$, nghĩa là bảo toàn các phép toán trong hai nhóm $$D_8$$ và $$S_4$$. Những ánh xạ như thế từ một nhóm $$G$$ vào nhóm đối xứng $$S_n$$ được gọi là các *biểu diễn hoán vị* của $$G$$.

Georg Frobenius (1849–1917), nhà toán học lỗi lạc người Đức, là người đầu tiên quan sát thấy chúng ta có thể cô đọng thông tin của mỗi biểu diễn $$\tau: G \to S_n$$ thông qua một hàm số $$\chi_\tau: G \to \mathbb{Z}$$, được gọi là *đặc trưng hoán vị* của $$\tau$$. Với mỗi $$x \in G$$, giá trị của $$\chi_\tau(x)$$ là số các phần tử không di chuyển dưới tác động của hoán vị $$\tau(x)$$. Bảng 1 mô tả các giá trị của đặc trưng hoán vị $$\chi_\tau$$ của $$\tau: D_8 \to S_4$$ nói đến ở trên.

| $$x$$ | $$\mathrm{id}$$ | $$r_{90^\circ}$$ | $$r_{180^\circ}$$ | $$r_{270^\circ}$$ | $$f_d$$ | $$f_{d'}$$ | $$f_h$$ | $$f_v$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$\chi_\tau$$ | $$4$$ | $$0$$ | $$0$$ | $$0$$ | $$2$$ | $$2$$ | $$0$$ | $$0$$ |

*Bảng 1: Đặc trưng hoán vị của $$\tau: D_8 \to S_4$$.*

Trong Bảng 1 ta thấy giá trị của đặc trưng hoán vị $$\chi_\tau$$ được lặp lại khá nhiều. Đó là do có nhiều phần tử trong nhóm $$D_8$$ *liên hợp* với nhau. Hai phần tử $$x$$ và $$y$$ trong một nhóm $$G$$ được gọi là liên hợp với nhau nếu có một phần tử $$a \in G$$ sao cho $$y = a \circ x \circ a^{-1}$$. Các phần tử liên hợp với nhau trong một nhóm tạo thành một *lớp liên hợp*. Nhóm dihedral $$D_8$$ có năm lớp liên hợp như sau:

$$\{\mathrm{id}\}, \quad \{r_{180^\circ}\}, \quad \{r_{90^\circ}, r_{270^\circ}\}, \quad \{f_d, f_{d'}\}, \quad \{f_h, f_v\}.$$

Nhìn lại bảng giá trị của đặc trưng hoán vị $$\chi_\tau$$, ta thấy giá trị của hàm số này tại các phần tử trong cùng một lớp liên hợp là như nhau. Tìm hiểu sâu hơn, ta thấy mọi đặc trưng hoán vị của mọi nhóm đều có tính chất này. Một hàm số $$\chi: G \to \mathbb{C}$$ có tính chất này được gọi là một *hàm lớp* của $$G$$, và do đó, các đặc trưng hoán vị là ví dụ điển hình của hàm lớp. Mỗi đặc trưng hoán vị thực ra còn có thể phân rã thành tổng của các đặc trưng nhỏ hơn, gọi là *đặc trưng bất khả quy*. Các đặc trưng bất khả quy có một tính chất rất đặc biệt: chúng là các hàm lớp $$\chi: G \to \mathbb{C}$$ thỏa mãn

$$\sum_{x \in G} \chi(x)\chi(x^{-1}) = \text{số phần tử của } G.$$

Mỗi đặc trưng bất khả quy tạo ra một tác động bất khả quy của nhóm lên một đối tượng hình học hay đại số nào đó. Do đó, các đặc trưng bất khả quy sẽ cho ta biết nhiều thông tin về cấu trúc của nhóm.

Một điều đặc biệt nữa của các đặc trưng bất khả quy là số lượng của chúng đúng bằng số các lớp liên hợp. Vì thế, người ta thường mô tả các đặc trưng bất khả quy của một nhóm bằng một ma trận vuông, gọi là *bảng đặc trưng* [5], trong đó các cột được đại diện bằng các lớp liên hợp và các hàng được đại diện bằng các đặc trưng bất khả quy. Nếu $$\chi$$ là một đặc trưng bất khả quy và $$C$$ là một lớp liên hợp, số phức tương ứng với hàng $$\chi$$ và cột $$C$$ chính là giá trị của hàm số $$\chi$$ tại một phần tử bất kỳ trong $$C$$. Bảng 2 là bảng đặc trưng của nhóm dihedral $$D_8$$. Từ bảng này, ta thấy đặc trưng hoán vị $$\chi_\tau$$ sinh ra từ tác động của $$D_8$$ lên các đỉnh của hình vuông có phân rã như sau:

$$\chi_\tau = \chi_1 + \chi_4 + \chi_5.$$

| | $$\mathrm{id}$$ | $$r_{180^\circ}$$ | $$r_{90^\circ}, r_{270^\circ}$$ | $$f_d, f_{d'}$$ | $$f_h, f_v$$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| $$\chi_1$$ | $$1$$ | $$1$$ | $$1$$ | $$1$$ | $$1$$ |
| $$\chi_2$$ | $$1$$ | $$1$$ | $$1$$ | $$-1$$ | $$-1$$ |
| $$\chi_3$$ | $$1$$ | $$1$$ | $$-1$$ | $$1$$ | $$-1$$ |
| $$\chi_4$$ | $$1$$ | $$1$$ | $$-1$$ | $$-1$$ | $$1$$ |
| $$\chi_5$$ | $$2$$ | $$-2$$ | $$0$$ | $$0$$ | $$0$$ |

*Bảng 2: Bảng đặc trưng của nhóm dihedral cấp 8.*

Nghiên cứu các bảng đặc trưng nói riêng hay Lý thuyết đặc trưng nói chung có ứng dụng rất lớn trong nghiên cứu cấu trúc nhóm. Chúng ta sẽ thảo luận một số ứng dụng điển hình trong mục tới.

## 4. Ứng dụng của Lý thuyết đặc trưng

Từ khi ra đời, Lý thuyết đặc trưng cũng như Lý thuyết biểu diễn đã có nhiều ứng dụng đột phá trong nghiên cứu về nhóm, và từ đó ứng dụng sang các chuyên ngành khác trong Toán học và khoa học tự nhiên.

Cũng giống như chuyện một số tự nhiên là tích của các số nguyên tố hay một hợp chất hóa học là sự kết hợp của các nguyên tố hóa học, mỗi nhóm được tạo thành từ các *nhóm đơn*, là các nhóm mà ta không thể phân rã nhỏ hơn được nữa, theo một nghĩa nào đấy.

Cấu trúc của một nhóm bất kỳ thường là phức tạp và để hiểu nó, ta phải hiểu được các nhóm đơn tạo ra nó. Nói không quá, hầu hết những nghiên cứu về nhóm hữu hạn trong thế kỷ 19 và 20 đều có liên quan đến bài toán phân loại nhóm đơn, không nhiều thì ít. Ví dụ như, vào cuối thế kỷ 19, sau các kết quả của Hölder, Cole, và chính mình về các nhóm đơn nhỏ, William Burnside (1852–1927) — một trong những người đặt nền móng ban đầu cho Lý thuyết nhóm và Lý thuyết biểu diễn, đặt ra hai câu hỏi như sau:

(1) Liệu có nhóm đơn không giao hoán nào có số phần tử chỉ chia hết cho nhiều nhất là hai số nguyên tố?

(2) Liệu có nhóm đơn không giao hoán nào có số các phần tử là lẻ?

Cả hai câu trả lời đều là *không*. Câu hỏi thứ nhất được trả lời bởi chính Burnside vào năm 1904 bằng một chứng minh dùng Lý thuyết đặc trưng rất đẹp và ngắn gọn. Hơn 50 năm sau người ta mới tìm được một chứng minh thuần túy lý thuyết nhóm, nhưng khó và dài hơn rất nhiều.

Số phần tử trong mọi nhóm đơn không giao hoán phải là số chẵn. Đây là một định lý rất khó được chứng minh bởi Walter Feit (1930–2004) và John Thompson (1932–) vào năm 1963 trong một bài báo dài 255 trang trên tạp chí *Pacific Journal of Mathematics* [2]. Công trình này đã mang về cho Thompson giải thưởng Fields năm 1970 và rất nhiều giải thưởng khác trước và sau đó.

Tầm quan trọng của Lý thuyết đặc trưng trong chứng minh của Định lý Feit–Thompson là không thể chối cãi: gần một nửa chứng minh này phải dùng đến các đặc trưng. Sau này, mặc dù nhiều người cố gắng đơn giản hóa và ngắn gọn hóa chứng minh ban đầu, những ý tưởng chính và cấu trúc toàn cục là không thể thay đổi. Định lý Feit–Thompson cùng với những kỹ thuật chứng minh của nó là nền tảng cho lời giải bài toán phân loại nhóm đơn sau này. Định lý phân loại nhóm đơn hữu hạn, hay còn gọi là "Định lý khổng lồ" do độ dài của chứng minh và số lượng các nhà toán học đóng góp vào nó, là một trong những thành tựu lớn nhất của toán học hiện đại [6].

Mặc dù Lý thuyết nhóm, Lý thuyết biểu diễn và Lý thuyết đặc trưng là những môn học dành cho các sinh viên chuyên ngành Toán học, Vật lý, hoặc Khoa học máy tính, tôi hy vọng mình đã truyền tải được phần nào tinh thần của chúng cho các bạn độc giả là học sinh phổ thông. Để kết thúc bài viết, xin được gửi đến các bạn một bài toán mở rất dễ hiểu trong *Lý thuyết số*.

**Giả thuyết Feit–Thompson.** *Nếu $$p$$ và $$q$$ là hai số nguyên tố khác nhau thì $$\frac{p^q - 1}{p - 1}$$ không chia hết cho $$\frac{q^p - 1}{q - 1}$$.*

Giả thuyết này xuất hiện trong công trình của Feit và Thompson nhắc đến ở trên. Như đã được chú thích bởi các tác giả, nếu giải được nó, bạn sẽ rút gọn được đáng kể chứng minh của họ về tính không đơn của các nhóm có số phần tử là lẻ.

## Tài liệu

[1] D. M. Bishop, *Group theory and chemistry*, Dover Publications, 1993.

[2] W. Feit and J. G. Thompson, Solvability of groups of odd order, *Pacific J. Math.* 13 (1963), 775–1029.

[3] E. Giannelli and J. Taylor, Symmetry and characters of finite groups, *Snapshots of Modern Mathematics from Oberwolfach* 5, 2016.

[4] D. J. Gross, The role of symmetry in fundamental physics, *PNAS* 93 (1996), 14256–14259.

[5] I. M. Isaacs, *Character theory of finite groups*, AMS Chelsea Publishing, Providence, RI, 2006.

[6] R. Solomon, A brief history of the classification of the finite simple groups, *Bull. Amer. Math. Soc.* 38 (2001), 315–352.

[7] I. Stewart, *Galois theory*, CRC Press, Boca Raton, FL, 2015.

[8] P. G. Stockley and R. Twarock, *Emerging topics in physical virology*, Imperial College Press, 2010.
