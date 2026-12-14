---
layout: pi_article
issue_slug: "tap5-so11"
section: "Học cùng Pi"
title: "Làm quen với khái niệm đồ thị"
author: "Nguyễn Chu Gia Vượng"
pages: "32-37"
lang: vi
permalink: /pi/tap5-so11/lam-quen-voi-khai-niem-do-thi/
---

**Nguyễn Chu Gia Vượng**[^1]

Lý thuyết đồ thị là một trong những chuyên ngành được nghiên cứu từ khá sớm và vẫn đang là một trong những lĩnh vực khá sôi động. Ở bậc phổ thông, đây cũng là một chủ đề gần gũi với các bạn học sinh chuyên toán. Bài viết này, được trình bày dựa theo một bài giảng nhập môn của tác giả cho các bạn học sinh mới bước vào lớp 10, hướng tới độc giả là các bạn học sinh (chuyên toán hay không) cuối cấp THCS cho tới THPT.

## 1. Vài ví dụ khởi động

Trước khi nói tới một số định nghĩa và tính chất của đồ thị, bạn đọc hãy thử sức mình với hai bài toán nhỏ sau đây.

**Bài toán 1.** *Chín hành tinh trong hệ mặt trời được kết nối với nhau bằng các tuyến tàu vũ trụ hai chiều, gồm có: Trái Đất – Sao Thủy, Sao Diêm Vương – Sao Kim, Trái Đất – Sao Diêm Vương, Sao Diêm Vương – Sao Thủy, Sao Thủy – Sao Kim, Sao Thiên Vương – Sao Hải Vương, Sao Hải Vương – Sao Thổ, Sao Thổ – Sao Mộc, Sao Thổ – Sao Thiên Vương, Sao Mộc – Sao Hỏa, Sao Mộc – Sao Thiên Vương, và Sao Hỏa – Sao Thiên Vương.*

*Hỏi có thể bay từ Trái Đất tới Sao Hỏa hay không?*

**Bài toán 2.** *Vương quốc Chữ Số có chín thành phố: Thành phố 1, Thành phố 2, ..., Thành phố 9. Người ta thấy rằng cứ hai thành phố có một đường bay kết nối chúng khi và chỉ khi số có hai chữ số được tạo thành từ tên của hai thành phố đó là một số chia hết cho 3.*

*Hỏi du khách có thể di chuyển bằng máy bay từ Thành phố 1 đến Thành phố 9 hay không?*

Để giải các bài toán trên, một phương pháp khá tự nhiên là diễn đạt lại chúng thông qua các sơ đồ. Chẳng hạn, đối với bài toán 1, ta có thể mô tả các hành tinh và các tuyến tàu vũ trụ như sau:

![Hình 1](/public/pi/tap5-so11/figures/fig25-hinh1-hanh-tinh.svg)

*Hình 1. Các hành tinh trong hệ mặt trời và các tuyến tàu vũ trụ.*

Câu trả lời cho bài toán 1 bây giờ là khá hiển nhiên. Thật vậy, từ sơ đồ trên ta thấy rõ ràng là không thể đi được từ Trái Đất đến Sao Hỏa.

Đối với bài toán 2, ta cũng có thể tiến hành một cách tương tự. Ta biểu diễn “bản đồ” của Vương quốc Chữ số như sau:

![Hình 2](/public/pi/tap5-so11/figures/fig26-hinh2-vuong-quoc-chu-so.svg)

*Hình 2. Bản đồ của Vương quốc Chữ Số.*

Một lần nữa, bằng cách quan sát “bản đồ” này, ta có thể dễ dàng nhận thấy rằng không thể bay được từ Thành phố 1 đến Thành phố 9.

## 2. Khái niệm đồ thị

Các *sơ đồ* trong lời giải của các bài toán 1, 2 trên đây được gọi là **đồ thị**. Một cách trừu tượng, ta có định nghĩa sau đây:

**Định nghĩa 1.** *Một đồ thị vô hướng là một cặp $$G = (V, E)$$ được tạo thành từ*
- *một tập hợp $$V$$ được gọi là tập các đỉnh;*
- *một họ $$E$$ (không nhất thiết là một tập hợp) các cặp đỉnh không sắp thứ tự $$\{A, B\}$$ ($$A \in V, B \in V$$, $$A$$ không nhất thiết khác $$B$$) được gọi là các cạnh.*

Trong định nghĩa trên, nếu ta thay thế “không sắp thứ tự” bằng “sắp thứ tự” thì ta nhận được khái niệm đồ thị có hướng (các cạnh có hướng).

Với $$A, B$$ là hai đỉnh, ta gọi $$(A, B)$$ (hay $$AB$$) là cạnh nối $$A$$ và $$B$$ nếu $$\{A, B\} \in E$$. Ta nói $$A, B$$ là các đầu mút của cạnh $$(A, B)$$. Để mô tả một đồ thị ta có thể biểu diễn nó một cách hình học:
- mỗi đỉnh bằng một điểm của mặt phẳng;
- mỗi cạnh bằng một đường kẻ liên tục nối hai đỉnh (là các đầu mút của nó).

Đồ thị được gọi là *đơn* nếu:
- không có *khuyên* (nghĩa là cạnh nối một đỉnh nào đó với chính nó);
- không có *cạnh bội* (nhiều cạnh nối hai đỉnh nào đó với nhau).

Chẳng hạn, một đồ thị đơn sẽ không được có các cạnh có các dạng như sau:

![Khuyên và cạnh bội ba](/public/pi/tap5-so11/figures/fig27-khuyen-canh-boi.svg)

Các đồ thị mà chúng ta thường gặp nhất là các đồ thị đơn, vô hướng và hữu hạn (tập hợp các đỉnh là hữu hạn). Trong bài viết này, chúng ta sẽ chỉ nói đến những đồ thị như vậy.

**Ví dụ 1.**
- Đồ thị trong bài tập 1: tập đỉnh là tập các hành tinh trong hệ Mặt Trời và tập cạnh là các tuyến tàu vũ trụ kết nối các hành tinh. Cụ thể, $$G_1 = (V_1, E_1)$$, trong đó

$$V_1 = \{\text{Trái Đất}, \text{Sao Diêm Vương}, \text{Sao Thiên Vương}, \text{Sao Hải Vương}, \text{Sao Hỏa}, \text{Sao Kim}, \text{Sao Mộc}, \text{Sao Thổ}, \text{Sao Thủy}\},$$

$$E_1 = \{\text{Trái Đất – Sao Thủy}, \text{Sao Diêm Vương – Sao Kim}, \text{Trái Đất – Sao Diêm Vương}, \text{Sao Diêm Vương – Sao Thủy}, \text{Sao Thủy – Sao Kim}, \text{Sao Thiên Vương – Sao Hải Vương}, \text{Sao Hải Vương – Sao Thổ}, \text{Sao Thổ – Sao Mộc}, \text{Sao Thổ – Sao Thiên Vương}, \text{Sao Mộc – Sao Hỏa}, \text{Sao Mộc – Sao Thiên Vương}, \text{Sao Hỏa – Sao Thiên Vương}\}.$$

Một biểu diễn hình học của đồ thị $$G_1 = (V_1, E_1)$$ được cho trong hình 1.

- Đồ thị trong bài tập 2: tập đỉnh là chín thành phố của Vương quốc Chữ Số, tập cạnh là các đường bay kết nối các thành phố. Cụ thể, $$G_2 = (V_2, E_2)$$, trong đó:

$$V_2 = \{1, 2, 3, \ldots, 9\},$$

$$E_2 = \{12, 15, 18, 24, 27, 36, 39, 45, 48, 57, 69, 78\}.$$

*Lưu ý rằng, như đã nói, ta không phân biệt cạnh 12 với cạnh 21 (vì chúng chỉ là hai ký hiệu cho cùng một cạnh, nối các đỉnh 1 và 2, của đồ thị!)*

Một biểu diễn hình học của đồ thị $$G_2 = (V_2, E_2)$$ được cho trong hình 2.

Khái niệm đồ thị và biểu diễn hình học cho chúng ta một công cụ tiện lợi để mô hình hóa một số bài toán một cách trực quan và từ đó tìm ra lời giải. Để minh họa cho điều đó, ta xét bài toán sau.

**Bài toán 3.** *Trên bàn cờ vua cỡ $$3 \times 3$$ có hai quân mã trắng và hai quân mã đen xếp như hình vẽ bên trái. Hỏi chúng có thể di chuyển, với cách đi quen thuộc của quân mã, tới các vị trí như trong hình vẽ bên phải hay không?*

![Bài toán 3](/public/pi/tap5-so11/figures/fig28-ma-3x3.svg)

*Ta nhắc lại cách đi của quân mã cờ vua: quân mã của cờ vua có thể đi từ một ô góc của một hình $$2 \times 3$$ (hoặc $$3 \times 2$$) tới ô góc đối diện.*

Ta có thể giải bài toán 3 bằng các lập luận thuần túy, tuy nhiên khá vất vả. Thay vào đó, bạn đọc sẽ thấy rằng lời giải dựa vào “sơ đồ” (hay đồ thị) sẽ dễ dàng hơn nhiều.

Ta ký hiệu các ô bàn cờ một cách quen thuộc: các hàng bởi $$a, b, c$$ và các cột bởi $$1, 2, 3$$, chẳng hạn ô $$b3$$ là ô nằm trên cột $$b$$ và hàng $$3$$. Ta sẽ nối $$2$$ ô với nhau nếu có thể di chuyển được từ ô này sang ô kia bởi một nước đi của quân mã.

Ta nhận được một biểu diễn hình học của đồ thị mô tả cách đi của quân mã trên bàn cờ $$3 \times 3$$. Cụ thể, đồ thị $$G_3 = (V_3, E_3)$$ của chúng ta có tập đỉnh là tập hợp các ô của bàn cờ $$3 \times 3$$ và hai đỉnh được nối với nhau bằng một cạnh nếu quân mã có thể đi được từ ô này sang ô kia:

$$V_3 = \{a1, a2, a3, b1, b2, b3, c1, c2, c3\},$$

$$E_3 = \{a1b3, a1c2, a2c1, a2c3, a3b1, a3c2, b1c3, b3c1\}.$$

![Hình 3](/public/pi/tap5-so11/figures/fig29-hinh3-do-thi-ma.svg)

*Hình 3. Đồ thị đường đi của quân mã trên bàn cờ $$3 \times 3$$.*

Một đồ thị có nhiều cách biểu diễn khác nhau về mặt hình học. Trong bài toán này, chúng ta có thể biểu diễn lại đồ thị của đường đi của quân mã bớt rối rắm hơn như sau:

![Hình 4](/public/pi/tap5-so11/figures/fig30-hinh4-octogon-ma.svg)

*Hình 4. Một biểu diễn hình học khác của đồ thị đường đi của quân mã trên bàn cờ $$3 \times 3$$.*

Câu hỏi của bài toán có thể được diễn đạt lại như sau: từ đồ thị quân mã trên bàn cờ $$3 \times 3$$ và các vị trí quân mã ban đầu như hình ở bên trái dưới đây, liệu có thể di chuyển các quân mã để nhận được một đồ thị với các vị trí quân mã ban đầu như hình ở bên phải sau đây không?

![Di chuyển quân mã trên đồ thị](/public/pi/tap5-so11/figures/fig31-di-chuyen-ma.svg)

Ta dễ dàng tìm được câu trả lời. Thật vậy, nhận xét rằng *thứ tự của các quân mã trên đồ thị không thay đổi*. Do đó, ta không thể di chuyển các quân mã đến vị trí sau cùng (bên phải) được.

## 3. Công thức bậc

Mối liên hệ giữa các cạnh và đỉnh trong một đồ thị được thể hiện thông qua khái niệm quan trọng sau đây.

**Định nghĩa 2.** *Cho một đồ thị $$G = (V, E)$$. Bậc của một đỉnh $$A \in V$$, ký hiệu $$\deg(A)$$, là số cạnh của đồ thị nhận $$A$$ là đầu mút.*

**Ví dụ 2.**
- Trong đồ thị $$G_1$$, bậc của các đỉnh là: $$\deg(\text{Trái Đất}) = 2$$, $$\deg(\text{Diêm Vương}) = 3$$, $$\deg(\text{Thiên Vương}) = 4$$, $$\deg(\text{Hải Vương}) = 2$$, $$\deg(\text{Kim}) = 2$$, $$\deg(\text{Mộc}) = 3$$, $$\deg(\text{Thủy}) = 3$$, $$\deg(\text{Hỏa}) = 2$$, $$\deg(\text{Thổ}) = 3$$.
- Trong đồ thị $$G_2$$, ta có: $$\deg(1) = \deg(2) = \deg(4) = \deg(5) = \deg(7) = \deg(8) = 3$$, $$\deg(3) = \deg(6) = \deg(9) = 2$$.
- Trong đồ thị $$G_3$$ ta có: $$\deg(a1) = \deg(a2) = \deg(a3) = \deg(b1) = \deg(b3) = \deg(c1) = \deg(c2) = \deg(c3) = 2$$, $$\deg(b2) = 0$$.

Ta có một số nhận xét sau. Giả sử $$G = (V, E)$$ là một đồ thị đơn, vô hướng. Gọi $$n$$ và $$e$$ tương ứng là số các đỉnh và cạnh của $$G$$. Với mọi đỉnh $$A$$ của đồ thị, ta có

$$(1)\; \deg(A) = 0 \text{ khi và chỉ khi không có cạnh nào nối } A \text{ với bất kỳ một đỉnh nào khác. Ta nói } A \text{ là một đỉnh cô lập.}$$

$$(2)\; \deg(A) \le n - 1. \text{ Dấu “}=\text{” xảy ra khi và chỉ khi } A \text{ nối với mọi đỉnh khác.}$$

$$(3)\; e \le \frac{n(n - 1)}{2}. \text{ Dấu “}=\text{” xảy ra khi và chỉ khi giữa hai đỉnh bất kỳ có một cạnh nối chúng. Một đồ thị như vậy được gọi là đồ thị đầy đủ.}$$

![Hình 5](/public/pi/tap5-so11/figures/fig32-hinh5-do-thi-day-du.svg)

*Hình 5. Các đồ thị đầy đủ trên 3, 4 và 5 đỉnh.*

**Mệnh đề 1.** *Trong mọi đồ thị với $$n$$ đỉnh, $$n \ge 2$$, có ít nhất hai đỉnh có cùng bậc.*

*Chứng minh.* Bậc của mỗi đỉnh nằm trong tập $$\{0, \ldots, n - 1\}$$. Tuy nhiên không thể có hai đỉnh $$A, B$$ sao cho $$\deg(A) = 0$$ và $$\deg(B) = n - 1$$ được. Nói cách khác, bậc các đỉnh nằm hoặc nằm trong $$\{0, \ldots, n - 2\}$$ hoặc nằm trong $$\{1, \ldots, n - 1\}$$. Từ đó, theo nguyên lý Dirichlet phải có hai đỉnh có cùng bậc.

Kết quả đơn giản sau đây là một trong các công cụ hiệu quả nhất trong đồ thị.

**Định lý 2 (Công thức bậc).** *Cho một đồ thị $$G = (V, E)$$. Thế thì*

$$\sum_{A \in V} \deg(A) = 2\lvert E\rvert.$$

*(Trong đó $$\lvert X\rvert$$ ký hiệu lực lượng tập hợp $$X$$.)*

*Chứng minh.* Theo định nghĩa, mỗi cạnh nối hai đỉnh của đồ thị, do đó chúng được tính đúng hai lần trong tổng ở vế trái.

**Ví dụ 3.**
- Đồ thị $$G_1$$ (Bài toán 1) có $$9$$ đỉnh và $$12$$ cạnh. Tổng các bậc của nó bằng

$$\begin{aligned}
&\deg(\text{Trái Đất}) + \deg(\text{Diêm Vương}) + \deg(\text{Thiên Vương}) + \deg(\text{Hải Vương}) \\
&+ \deg(\text{Kim}) + \deg(\text{Mộc}) + \deg(\text{Thủy}) + \deg(\text{Hỏa}) + \deg(\text{Thổ}) \\
&= 2 + 3 + 4 + 2 + 2 + 3 + 3 + 2 + 3 = 24.
\end{aligned}$$

Công thức bậc cho $$G_1$$: $$\boxed{24 = 2 \times 12}$$.

- Đồ thị $$G_2$$ (Bài toán 2) có $$9$$ đỉnh và $$12$$ cạnh. Tổng các bậc của nó bằng

$$\deg(1) + \deg(2) + \deg(3) + \deg(4) + \deg(5) + \deg(6) + \deg(7) + \deg(8) + \deg(9) = 3 + 3 + 2 + 3 + 3 + 2 + 3 + 3 + 2 = 24.$$

Công thức bậc cho $$G_2$$: $$\boxed{24 = 2 \times 12}$$.

- Đồ thị $$G_3$$ (Bài toán 3) có $$9$$ đỉnh và $$8$$ cạnh. Tổng các bậc của nó bằng:

$$\deg(a1) + \deg(a2) + \deg(a3) + \deg(b1) + \deg(b2) + \deg(b3) + \deg(c1) + \deg(c2) + \deg(c3) = 2 + 2 + 2 + 2 + 0 + 2 + 2 + 2 + 2 = 16.$$

Công thức bậc cho $$G_3$$: $$\boxed{16 = 2 \times 8}$$.

- Xét đồ thị được mô tả như sau:

![Đồ thị 7 đỉnh](/public/pi/tap5-so11/figures/fig33-do-thi-7-dinh.svg)

Đồ thị này có $$7$$ đỉnh và $$11$$ cạnh với tổng các bậc là

$$\deg(1) + \deg(2) + \deg(3) + \deg(4) + \deg(5) + \deg(6) + \deg(7) = 5 + 4 + 3 + 3 + 2 + 2 + 3 = 22.$$

Công thức bậc cho đồ thị này là $$\boxed{22 = 2 \times 11}$$.

Công thức bậc cho ta một tính chất rất hữu ích của các đồ thị:

**Hệ quả 3.** *Trong một đồ thị hữu hạn, số đỉnh bậc lẻ luôn là một số chẵn.*

*Chứng minh.* Thật vậy, theo công thức bậc, tổng các bậc của một đồ thị là một số chẵn do bằng hai lần số các cạnh. Vì thế, trong tổng này, số các số lẻ phải là một số chẵn.

Kết quả trên thường được biết đến dưới phát biểu sau đây hoặc các biến thể tương tự.

**Ví dụ 4 (Bổ đề bắt tay).** *Trong một cuộc họp $$n$$ người, mỗi người bắt tay với một số (có thể bằng $$0$$) người khác. Khi đó số người bắt tay với một số lẻ người khác là chẵn.*

Ta sẽ minh họa ứng dụng của công thức bậc (và hệ quả của nó) qua hai ví dụ. Ta bắt đầu với bài toán sau.

**Bài toán 4.** *Trong một hồ nọ có $$21$$ hòn đảo và mỗi hòn đảo có $$3, 5$$ hoặc $$7$$ cây cầu đi ra từ đó. Chứng minh rằng một trong các cây cầu đó phải bắc vào đất liền.*

Ta sẽ lập luận bằng phương pháp phản chứng. Giả sử không có cây cầu nào bắc vào đất liền. Như vậy, mỗi cây cầu nối một hòn đảo với một hòn đảo khác. Xét đồ thị có:
- tập đỉnh là $$21$$ hòn đảo;
- tập cạnh mô tả các cây cầu: một cây cầu nối hai hòn đảo tương ứng với một cạnh của đồ thị.

Khi đó, mỗi đỉnh của đồ thị đều có bậc lẻ, bằng $$3, 5$$ hoặc $$7$$. Ta biết rằng số đỉnh bậc lẻ của một đồ thị (ở đây là tất cả $$21$$ đỉnh) phải là số chẵn, vô lý. Điều vô lý nào cho thấy điều giả sử là sai, có nghĩa là phải có một cây cầu bắc vào đất liền.

**Bài toán 5.** *Trường hè Toán học của Tạp chí Pi có $$162$$ học sinh tham dự. Mỗi học sinh quen với ít nhất $$108$$ học sinh khác. Chứng minh rằng có ít nhất $$4$$ bạn có số người quen bằng nhau.*

Một lần nữa, ta sẽ lập luận bằng phản chứng. Theo giả thiết, số người quen của mỗi bạn học sinh nằm trong tập hợp $$\{108, 109, \ldots, 161\}$$. (Tập hợp này có $$54$$ phần tử). Giả sử ngược lại, không $$4$$ bạn có số người quen giống nhau. Nói cách khác, với mỗi $$k \in \{108, 109, \ldots, 161\}$$, có không quá $$3$$ học sinh có số người quen bằng $$k$$. Suy ra tổng số học sinh không vượt quá

$$54 \times 3 = 162.$$

Do tổng số học sinh bằng đúng $$162$$ nên trong đánh giá trên đây, dấu “$$=$$” xảy ra. Nghĩa là, với mỗi $$k \in \{108, 109, \ldots, 161\}$$, có **đúng $$3$$ học sinh có số người quen bằng $$k$$**.

Nhận xét rằng có tất cả $$27$$ số lẻ trong các số $$\{108, 109, \ldots, 161\}$$. Suy ra trong $$162$$ bạn học sinh của Trường hè, số các học sinh quen một số lẻ bạn là $$3 \times 27 = 81$$, là một số lẻ. Điều này mâu thuẫn với bổ đề bắt tay. Vậy, điều giả sử của chúng ta là sai, nghĩa là có ít nhất $$4$$ học sinh có cùng số người quen.

## Một số bài toán rèn luyện

Để kết thúc bài viết, mời bạn đọc thử sức mình với một số bài toán.

1. *(a)* Mô tả đồ thị của đường đi quân xe trên bàn cờ $$3 \times 3$$ và viết tường minh công thức bậc của nó.  
   *(b)* Cùng câu hỏi trên cho các quân vua và quân tượng.

2. Có tất cả $$n$$ hiệp sĩ, hai hiệp sĩ bất kỳ hoặc là bạn của nhau hoặc là kẻ thù của nhau. Mỗi hiệp sĩ có đúng $$3$$ kẻ thù. Ngoài ra, kẻ thù của bạn của một hiệp sĩ cũng là kẻ thù của anh ta. Xác định các giá trị có thể của $$n$$.

3. Ở thành phố Ngã Ba, mỗi giao lộ đều là ngã ba (có đúng ba con đường gặp nhau tại đó). Các con đường được tô bởi một trong ba màu xanh, đỏ, vàng sao cho ba con đường gặp nhau tại mỗi giao lộ có các màu phân biệt. Có đúng ba con đường đi ra khỏi thành phố Ngã Ba. Chứng minh rằng chúng có ba màu xanh, đỏ và vàng.

![Thành phố Ngã Ba](/public/pi/tap5-so11/figures/fig34-thanh-pho-nga-ba.svg)

[^1]: Viện Toán học.
