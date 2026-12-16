---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "chiec-taxi-va-tong-hai-so-lap-phuong"
section: "Đường vào Toán học"
title: "Chiếc taxi và tổng hai số lập phương"
author: "Joseph H. Silverman (Người dịch: Nguyễn Xuân Thọ, Đại học Bách Khoa Hà Nội)"
pages: "10-18"
lang: vi
permalink: /pi/tap4-so11/chiec-taxi-va-tong-hai-so-lap-phuong/
---

*Dịch từ Taxicabs and sums of two cubes, Amer. Math. Monthly, Vol. 100 (1993), no. 4, 331–340.*

Câu chuyện của chúng ta bắt đầu vào năm 1913 khi nhà toán học lỗi lạc người Anh G. H. Hardy nhận được một bì thư dày cộp gồm rất nhiều phương trình trải dài từ trang này tới trang khác. Các nhà toán học nổi tiếng thường nhận được thư từ những kẻ lập dị khẳng định đã chứng minh được các kết quả tuyệt vời nhất. Đôi khi, chúng là những chứng minh sai hay thiếu chặt chẽ. Đôi khi, người gửi lại mong muốn nhận được phần thưởng cho việc hé lộ những khám phá của họ. Lần này bức thư được gửi tới Hardy từ một viên thư ký nghèo có tên Ramanujan ở Madras, tất cả các công thức đều không kèm theo chứng minh. Một số công thức đã được biết từ lâu, đơn thuần chỉ là các bài tập, trong khi nhiều công thức lại có vẻ rất vô lý dưới con mắt tinh tường của Hardy.

Ai có thể trách Hardy nếu ông gửi trả lại bức thư này mà chẳng cần đọc nó? Và trên thực tế, trước đó Ramanujan đã gửi các kết quả của mình tới hai nhà toán người Anh và họ đã làm như vậy. Thay vì làm vậy, Hardy đã dành thời gian để suy nghĩ về *“những định lý điên rồ. Những định lý mà ông chưa từng thấy trước đây hoặc thậm chí chưa từng mường tượng tới.”*[^1] Rồi, cùng với J. E. Littlewood, một nhà toán học lỗi lạc khác mà Hardy thường làm việc cùng, ông chứng minh được một số công thức kỳ diệu của Ramanujan. Khi đó, Hardy nhận ra rằng bức thư này đến từ một thiên tài toán học thực sự và ông quyết tâm đưa Ramanujan đến Anh để theo đuổi các nghiên cứu toán học. Bằng số tiền trợ giúp đến từ ngôi trường mà Hardy đang làm việc, Ramanujan đã tới Anh vào năm 1914. Trong các năm sau đó, Ramanujan đã công bố nhiều kết quả nghiên cứu độc đáo, và ông cũng hợp tác với Hardy trong một số bài báo xuất sắc.

Vào năm 1918, ở tuổi 30 Ramanujan được bầu vào Royal Society[^2] và Trinity College, cả hai vinh dự mà ông đều vô cùng xứng đáng được nhận. Thật trớ trêu, do khí hậu lạnh ở Anh, ông đã mắc bệnh lao phổi. Ông trở về quê nhà Madras và mất năm 1920 ở độ tuổi 32.

Trong suốt cuộc đời mình, Ramanujan coi các con số như những người bạn thân thiết. Để minh chứng điều này, Hardy kể lại câu chuyện về một lần ông tới thăm Ramanujan tại bệnh viện. Do không biết nói gì, Hardy đã nói rằng ông tới bệnh viện trên một chiếc taxi có biển số $$1729$$. “Với tôi”, ông nói tiếp, “có vẻ như đó là một con số vô nghĩa”. Ramanujan trả lời: “Ồ không, Hardy. Đó là một con số rất thú vị. Đó là số nguyên dương nhỏ nhất có thể biểu diễn dưới dạng tổng của hai lập phương theo hai cách khác nhau:”[^3]

$$1729 = 1^3 + 12^3 = 9^3 + 10^3.$$

Sau đó Hardy hỏi về số nguyên dương nhỏ nhất có thể biểu diễn dưới dạng tổng của hai lũy thừa bậc *bốn* theo hai cách khác nhau, nhưng dường như Ramanujan không biết câu trả lời cho câu hỏi này.[^4]

Thay vì tìm hiểu về các lũy thừa bậc cao hơn, chúng ta sẽ nghiên cứu một câu hỏi mà Hardy cũng đã có thể dễ dàng hỏi: tìm số nguyên dương nhỏ nhất có thể biểu diễn dưới dạng tổng của hai lập phương theo ba (hoặc nhiều hơn) cách khác nhau. Trong trường hợp này, câu trả lời được đưa ra trong [3]:

$$\begin{aligned}
87539319 &= 436^3 + 167^3 = 423^3 + 228^3 \\
&= 414^3 + 255^3,
\end{aligned}$$

và nếu cho phép số âm trong biểu diễn tổng, ta có một đáp án nhỏ hơn rất nhiều:

$$\begin{aligned}
4104 &= 16^3 + 2^3 = 15^3 + 9^3 \\
&= (-12)^3 + 18^3.
\end{aligned}$$

Trong bài báo này chúng ta sẽ có một cuộc dạo chơi cùng số học để tìm hiểu bài toán biểu diễn một số nguyên thành tổng của hai lập phương, đặc biệt là việc tìm các số có nhiều cách biểu diễn khác nhau như vậy. Cho dù sẽ mất chút thời gian trước khi chúng ta quay trở lại với bài toán ban đầu nhưng trên hành trình đó, chúng ta sẽ nhìn thấy nhiều thứ toán học đẹp đẽ mô tả các mối liên kết giữa hình học, đại số, và số học.

Như vậy, chúng ta sẽ nghiên cứu nghiệm của phương trình

$$X^3 + Y^3 = A.$$

Ta có thể nói gì về những nghiệm này? Trước hết, ta có một kết quả sơ cấp rằng nếu $$A$$ là số nguyên khác không, thì chỉ có một số hữu hạn các nghiệm mà $$X, Y$$ là các số nguyên. Nếu $$X, Y$$ là các số nguyên dương, thì điều này là hiển nhiên. Nhưng trong mọi trường hợp ta có thể sử dụng phân tích

$$A = X^3 + Y^3 = (X + Y)(X^2 - XY + Y^2)$$

để thấy $$A$$ cần được viết dưới dạng $$A = BC$$ sao cho

$$B = X + Y \text{ và } C = X^2 - XY + Y^2.$$

Bây giờ $$A$$ chỉ có một số hữu hạn cách viết $$A = BC$$, và với mỗi một cách viết như vậy ta thế từ phương trình thứ nhất ($$Y = B - X$$) vào phương trình thứ hai để được

$$X^2 - X(B - X) + (B - X)^2 = C.$$

Do đó mỗi phân tích của $$A$$ cho ta nhiều nhất $$2$$ giá trị của $$X$$, mỗi giá trị của $$X$$ cho một giá trị duy nhất $$Y = B - X$$. Vậy chỉ có một số hữu hạn nghiệm nguyên $$(X, Y)$$.[^5]

**Ngoài lề:** Cách chứng minh trên phụ thuộc vào việc phân tích của đa thức $$X^3 + Y^3$$. Điều tương tự cũng đúng, nhưng khá khó để chứng minh, rằng phương trình $$X^3 + 2Y^3 = A$$ chỉ có một số hữu hạn nghiệm nguyên. Điều này được chứng minh lần đầu tiên bởi A. Thue vào năm 1909 [11]. Lưu ý rằng, điều này tương phản với việc phương trình $$x^2 - 2y^2 = 1$$ lại có vô số nghiệm nguyên.

Thông thường trong toán học, khi bạn muốn giải một bài toán khó, cách gần như tốt nhất là thử giải một bài toán liên quan, nhưng dễ hơn. Rồi từng bước một, bạn tiến gần hơn tới bài toán ban đầu. Trong trường hợp của chúng ta, ta gặp phải phương trình

$$X^3 + Y^3 = A,$$

và một câu hỏi tự nhiên đầu tiên sẽ là về các nghiệm thực của nó. Nói cách khác, đồ thị của đường cong này sẽ nhìn như thế nào? Vì $$dY/dX = -(X/Y)^2$$,[^6] đồ thị của hàm số luôn đi xuống. Hơn nữa, đồ thị đối xứng qua đường thẳng $$Y = X$$ và có tiệm cận xiên $$Y = -X$$. Với những thông tin này, ta có thể dễ dàng vẽ đồ thị của hàm số, như trong Hình 1. Ta ký hiệu đường cong này bởi $$C$$.

![Đường cong C: X^3 + Y^3 = A](/public/pi/tap4-so11/figures/fig03-cubic-curve-c.svg)

*Hình 1: Đường cong $$C: X^3 + Y^3 = A$$.*

Nếu $$(X, Y)$$ là một điểm trên đường cong $$C$$ thì $$(Y, X)$$ cũng là một điểm trên $$C$$. Nhưng có một cách khác để tạo ra một điểm mới trên $$C$$, và điều này rất quan trọng trong phần tiếp theo của bài báo. Giả sử $$P$$ và $$Q$$ là hai điểm khác nhau trên $$C$$, và $$L$$ là đường thẳng đi qua hai điểm $$P$$ và $$Q$$. Khi đó $$L$$ sẽ *thường* cắt $$C$$ tại đúng một điểm nữa. Để làm rõ điều này, giả sử $$L$$ có phương trình đường thẳng $$Y = mX + b$$. Thay phương trình của $$L$$ vào phương trình của $$C$$ cho ta phương trình bậc ba

$$X^3 + (mX + b)^3 = A.$$

Theo giả thiết, phương trình này có hai nghiệm $$X_1$$ và $$X_2$$ vì $$P$$ và $$Q$$ nằm trong giao $$C \cap L$$, do đó phương trình bậc ba này có một nghiệm nữa. (Chúng ta sẽ gặp phải vấn đề nếu $$m = -1$$, nhưng ta sẽ giải quyết vấn đề này ở sau.) Bằng cách cho $$Y_3 = mX_3 + b$$, ta có một điểm mới $$R = (X_3, Y_3)$$ trên $$C$$. Hơn nữa, nếu $$P = Q$$, cách làm trên vẫn sẽ cho ta một điểm mới miễn là ta chọn $$L$$ là tiếp tuyến của $$C$$ tại $$P$$. Do vậy, với bất kỳ hai điểm $$P$$ và $$Q$$ nào trên $$C$$, ta vẫn có một điểm thứ ba $$R$$. Cuối cùng, ta quy định “phép cộng” trên $$C$$ bằng cách đặt

$$P + Q = (\text{điểm đối xứng với } R \text{ qua đường thẳng } Y = X).$$

Nói cách khác, nếu $$R = (X_3, Y_3)$$ thì $$P + Q = (Y_3, X_3)$$. (Xem Hình 2.) Lý do vì sao ta định nghĩa $$P + Q$$ theo cách lấy đối xứng như vậy sẽ sớm trở nên rõ ràng nhưng trước tiên chúng ta cần giải quyết vấn đề là đôi khi cách làm trên không cho ta một điểm thứ ba.

![Phép cộng trên đường cong C: X^3 + Y^3 = A](/public/pi/tap4-so11/figures/fig04-cubic-curve-addition.svg)

*Hình 2: Phép cộng trên đường cong $$C: X^3 + Y^3 = A$$.*

Vấn đề xảy ra khi đường thẳng đi qua $$P$$ và $$Q$$ có hệ số góc $$-1$$, và do đó song song với đường tiệm cận xiên $$Y = -X$$. Ta giải quyết vấn đề này như sau: trên thực tế không có giao điểm thứ ba trong trường hợp này nên ta quyết định bổ sung thêm một điểm nữa. Chính xác hơn, ta xét mặt phẳng tọa độ $$OXY$$ và một điểm ở vô cùng, ký hiệu là $$\mathcal{O}$$. Điểm này có tính chất là các đường thẳng đi qua $$\mathcal{O}$$ chính là các đường thẳng có hệ số góc $$-1$$. Hơn nữa, nếu $$P$$ là một điểm bất kỳ trên mặt phẳng $$XY$$ thì đường thẳng đi qua $$P$$ và $$\mathcal{O}$$ chính là đường thẳng đi qua $$P$$ với hệ số góc $$-1$$. Bây giờ, ta có thể vui vẻ khẳng định rằng với hai điểm bất kỳ $$P$$ và $$Q$$ trên $$C$$, quy tắc nêu trên sẽ cho ta một điểm thứ ba duy nhất (điểm này nằm trên $$C$$ hoặc là $$\mathcal{O}$$), do đó có thể định nghĩa $$P + Q$$ cho hai điểm bất kỳ $$P$$ và $$Q$$. (Ta định nghĩa $$\mathcal{O} + \mathcal{O} = \mathcal{O}$$.)

**Ngoài lề:** Một số bạn đọc có thể nhận ra cách ta thêm điểm $$\mathcal{O}$$ chính là bước đầu xây dựng mặt phẳng xạ ảnh thực. Mặt phẳng xạ ảnh là mặt phẳng a-phin $$XY$$ thông thường cùng với các điểm được thêm vào cho mỗi hướng. Trong trường hợp của chúng ta chỉ cần tới và do đó chỉ thêm một điểm tương ứng với hướng có hệ số góc $$-1$$. Mặt phẳng xạ ảnh có tính chất là hai đường thẳng bất kỳ, cho dù là “song song”, sẽ giao nhau tại một điểm duy nhất. Điều này bởi vì hai đường thẳng song song sẽ giao nhau tại điểm tương ứng với hướng chung của chúng.

Lý do chúng ta sử dụng ký hiệu “$$+$$” là vì:

*Phép cộng $$P + Q$$ miêu tả ở trên biến các điểm trên $$C$$ cùng với điểm $$\mathcal{O}$$ thành một nhóm giao hoán.*[^7]

Chính xác hơn, nếu $$P = (X, Y)$$ là một điểm trên $$C$$, ta định nghĩa phần tử đối của $$P$$ bởi điểm đối xứng với nó, $$-P = (Y, X)$$. Khi đó với mọi $$P$$ và $$Q$$ trên $$C$$, ta có

$$\begin{aligned}
P + \mathcal{O} &= \mathcal{O} + P = P \quad (\text{phần tử không}), \\
P + (-P) &= \mathcal{O} \quad (\text{phần tử nghịch đảo}), \\
P + Q &= Q + P \quad (\text{tính giao hoán}), \\
(P + Q) + R &= P + (Q + R) \quad (\text{tính kết hợp}).
\end{aligned}$$

Các tính chất trên đều có thể dễ dàng được kiểm tra trừ tính chất kết hợp, và ta sẽ nói về điều này tiếp theo.

Chú ý rằng, ta có thể trực tiếp viết công thức chung cho tổng của hai điểm trừ một số trường hợp đặc biệt. Ví dụ, nếu $$P = (X, Y)$$ thì

$$2P := P + P = \left(\frac{Y(X^3 + A)}{Y^3 - X^3}, \frac{X(Y^3 + A)}{X^3 - Y^3}\right).$$

Công thức cho tổng của hai điểm phân biệt $$P_1 = (X_1, Y_1)$$ và $$P_2 = (X_2, Y_2)$$ phức tạp hơn một chút:

$$P_1 + P_2 = \left(\frac{A(Y_1 - Y_2) - X_1 X_2 (Y_1 X_2 - Y_2 X_1)}{X_1 X_2 (X_1 - X_2) + Y_1 Y_2 (Y_1 - Y_2)}, \frac{A(X_1 - X_2) - Y_1 Y_2 (X_1 Y_2 - X_2 Y_1)}{X_1 X_2 (X_1 - X_2) + Y_1 Y_2 (Y_1 - Y_2)}\right).$$

Ta có thể trực tiếp kiểm tra tính chất kết hợp dựa vào hai công thức tổng trên nhưng việc này khá mất thời gian và tẻ nhạt.

Bây giờ ta hãy xem xét một số ví dụ. Một ví dụ tốt là phương trình

$$X^3 + Y^3 = 1729$$

của Ramanujan. Chúng ta có hai điểm trên đường cong này:

$$P = (1, 12) \text{ và } Q = (9, 10).$$

Sử dụng quy tắc cộng, ta có thể tính thêm một số điểm:[^8]

$$\begin{aligned}
P + Q &= \left(\frac{46}{3}, \frac{-37}{3}\right), \\
P - Q &= \left(\frac{453}{56}, \frac{-397}{56}\right), \\
2P &= \left(\frac{20760}{1727}, \frac{-3457}{1727}\right), \\
2Q &= \left(\frac{24580}{271}, \frac{-24561}{271}\right), \\
3P &= \left(\frac{-5150812031}{107557668}, \frac{5177701439}{107557668}\right).
\end{aligned}$$

Bạn đọc tinh tế sẽ nhận thấy các con số này tăng nhanh một cách đáng sợ. Nhưng điều quan trọng hơn là cho dù ta không tạo ra nghiệm nguyên nào nhưng chí ít là tất cả các nghiệm mới đều là nghiệm hữu tỷ.

Đây là hệ quả của phép cộng trên $$C$$ được cho bởi các hàm hữu tỷ. Điều này nghĩa là các tọa độ của $$P + Q$$ là các thương của các đa thức với biến là các tọa độ của $$P$$ và $$Q$$. Do đó nếu tọa độ của $$P$$ và $$Q$$ là các số hữu tỷ thì tọa độ của $$P + Q$$ cũng là các số hữu tỷ. (Nếu điều này không rõ, bạn đọc hãy xem công thức của $$2P$$ ở trên. Khi $$A, X$$, và $$Y$$ là các số hữu tỷ thì từ công thức của $$2P$$ ta thấy tọa độ của $$2P$$ cũng là các số hữu tỷ.) Ta định nghĩa

$$C(\mathbf{Q}) = \{(X, Y) : X \text{ và } Y \text{ là các số hữu tỷ thỏa mãn } X^3 + Y^3 = A\} \cup \mathcal{O}.$$

Ở đây $$\mathbf{Q}$$ ký hiệu tập hợp tất cả các số hữu tỷ. Các lập luận ở trên cho ta một chứng minh của khẳng định sau, được nhận ra lần đầu tiên bởi Poincaré vào khoảng 1900 [6]:

*Tập hợp $$C(\mathbf{Q})$$ là một nhóm con của $$C$$. Nói cách khác, tập $$C(\mathbf{Q})$$ cùng với quy tắc cộng từ $$C$$ là một nhóm giao hoán.*

Chúng ta đã đi một chặng đường dài trong việc tìm hiểu về nghiệm của phương trình $$X^3 + Y^3 = A$$. Điều ta tìm ra là tập hợp các nghiệm hữu tỷ của phương trình này (và một điểm thêm vào) tạo thành một nhóm giao hoán. Như vậy, nếu ta có thể nói điều gì đặc sắc về nhóm này, thì ít nhất ta cũng có cảm giác đã hiểu một chút về tập hợp các nghiệm hữu tỷ. Câu trả lời cho câu hỏi này là một trong những định lý nổi tiếng nhất của thế kỷ hai mươi. Ngoài việc bản thân đó là một kết quả toán học có ý nghĩa riêng, nó còn là sự khởi đầu cho các nghiên cứu về phương trình Diophantine trong suốt 70 năm qua. Định lý, mà chúng ta phát biểu sau đây, được chứng minh lần đầu tiên bởi Mordell vào năm 1922, và sau đó được A. Weil mở rộng trong luận văn của ông vào năm 1928, và vì vậy thường có tên gọi Định lý Mordell–Weil:

*Tồn tại một tập hữu hạn các điểm $$P_1, P_2, \dots, P_r$$ trong $$C(\mathbf{Q})$$ sao cho mọi điểm $$P$$ trong $$C(\mathbf{Q})$$ có thể được tạo ra từ $$P_1, P_2, \dots, P_r$$ chỉ với phép cộng và phép trừ. Theo ngôn ngữ cao hơn, nhóm $$C(\mathbf{Q})$$ là một nhóm hữu hạn sinh. Các điểm $$P_1, P_2, \dots, P_r$$ được gọi là các phần tử sinh của $$C(\mathbf{Q})$$.*

Chúng ta dường như đã khá thỏa mãn với kết quả này. Dù phương trình có thể có vô hạn nghiệm hữu tỷ, nhưng ta vẫn có thể bắt đầu với một tập hợp hữu hạn các nghiệm và áp dụng một quy trình hoàn toàn máy móc.[^9] Ví dụ, trên đường cong

$$X^3 + Y^3 = 7,$$

mọi điểm hữu tỷ đều là một bội số của điểm $$(2, -1)$$.[^10] Tương tự, nhiều khả năng là mọi điểm hữu tỷ trên đường cong Ramanujan $$X^3 + Y^3 = 1729$$ đều có dạng $$mP + nQ$$ với $$P = (1, 12)$$ và $$Q = (9, 10)$$, và $$m$$ và $$n$$ là các số nguyên, cho dù theo tôi biết thì chưa ai kiểm tra khẳng định (nhiều khả năng là chính xác) này.

Bạn đọc có thể ngạc nhiên khi biết rằng Định lý Mordell–Weil không hoàn toàn tuyệt vời như bạn nghĩ. Lý do là vì định lý này không *hiệu quả*. Điều này nghĩa là hiện tại vẫn chưa có một thuật toán nào có thể xác định tập hợp các phần tử sinh $$P_1, P_2, \dots, P_r$$ cho tất cả các phần tử của $$A$$. Thật vậy, thậm chí không có cách nào để xác định số lượng các phần tử sinh, mặc dù ta có thể đưa ra một chặn khá thô cho số lượng các phần tử sinh. Bài toán Mordell–Weil hiệu quả là một bài toán nổi tiếng trong lĩnh vực này.

Một bài toán mở khác là về số lượng các phần tử sinh cần có. Như nói ở trên, đường cong $$X^3 + Y^3 = 7$$ chỉ cần một phần tử sinh nhưng đường cong Ramanujan $$X^3 + Y^3 = 1729$$ cần ít nhất hai. Câu hỏi là liệu tồn tại đường cong với số lượng lớn các phần tử sinh. Chính xác hơn, liệu có đúng rằng với mọi số nguyên dương $$r$$ tồn tại $$A$$ sao cho tập các điểm hữu tỷ trên $$X^3 + Y^3 = A$$ cần ít nhất $$r$$ phần tử sinh?

Bây giờ ta sẽ quay lại với bài toán ban đầu, nghiên cứu các nghiệm nguyên của phương trình $$X^3 + Y^3 = A$$. Đặc biệt, ta tìm các giá trị của $$A$$ để phương trình này có nhiều nghiệm nguyên. Ta đã biết phương trình

$$X^3 + Y^3 = 7$$

có nghiệm $$P = (2, -1)$$, bằng cách tính các bội của $$P$$ ta có một dãy các điểm:

$$\begin{aligned}
P &= (2, -1), \quad 2P = \left(\frac{5}{3}, \frac{4}{3}\right), \\
3P &= \left(\frac{-17}{38}, \frac{73}{38}\right), \\
4P &= \left(\frac{-1256}{183}, \frac{1265}{183}\right), \dots
\end{aligned}$$

Hơn nữa dãy các điểm này không bao giờ lặp lại (nhưng khá khó để chứng minh điều này).

Mỗi điểm trong dãy đều có tọa độ hữu tỷ, do đó ta có thể viết $$nP$$ dưới dạng

$$nP = \underbrace{P + P + \dots + P}_{n \text{ số hạng}} = \left(\frac{a_n}{d_n}, \frac{b_n}{d_n}\right),$$

với $$a_n, b_n$$ và $$d_n$$ là các số nguyên. Chúng ta sẽ lấy $$N$$ nghiệm hữu tỷ đầu tiên và nhân phương trình ban đầu với một số nguyên dương lớn để loại bỏ các mẫu số trong các nghiệm này. Đặt

$$B = d_1 d_2 \cdots d_N.$$

Khi đó phương trình

$$X^3 + Y^3 = NB^3 \text{ (chính xác là } 7B^3 \text{)}$$

có ít nhất $$N$$ nghiệm nguyên

$$\left(\frac{a_n B}{d_n}, \frac{b_n B}{d_n}\right), \quad 1 \le n \le N.$$

(Thật ra sẽ có $$2N$$ nghiệm vì ta có thể hoán đổi $$X$$ và $$Y$$, nhưng để đơn giản ta sẽ chỉ đếm số các cặp nghiệm $$(X, Y)$$ và $$(Y, X)$$.) Do vậy ta đã tìm được câu trả lời cho bài toán ban đầu:

*Với mọi số nguyên dương $$N$$, tồn tại một số nguyên dương $$A$$ sao cho phương trình $$X^3 + Y^3 = A$$ có ít nhất $$N$$ nghiệm nguyên.*

Dĩ nhiên, Ramanujan và Hardy có lẽ chỉ xét đến nghiệm nguyên dương; nhưng cố gắng thêm một chút, ta có thể chỉ ra rằng có vô hạn điểm trong dãy $$P, 2P, \dots$$ có tọa độ dương, và do vậy ta cũng có câu trả lời cho câu hỏi về nghiệm nguyên dương.

Dĩ nhiên, ta cũng sẽ quan tâm đến kết quả này một cách định lượng, điều này có nghĩa là tìm cách miêu tả độ lớn của $$A$$ theo mỗi số $$N$$. Ước lượng sau được đưa ra bởi K. Mahler [4] và được cải tiến trong [8]:

*Tồn tại một hằng số $$c > 0$$ sao cho với vô hạn các số nguyên dương $$A$$, số nghiệm nguyên dương của phương trình $$X^3 + Y^3 = A$$ lớn hơn $$c\sqrt[3]{\log A}$$.*

Theo một nghĩa nào đó, chúng ta đã giải quyết xong bài toán ban đầu. Tồn tại các số nguyên có thể biểu diễn dưới dạng tổng hai lập phương của các số nguyên dương theo nhiều cách khác nhau. Nhưng vẫn còn một vấn đề. Chúng ta chưa thực sự đưa ra ví dụ với số lượng nghiệm lớn. Thay vào đó, ta chỉ loại bỏ các mẫu số của nhiều số hữu tỷ. Trong các nghiệm hữu tỷ mà chúng ta đưa ra ở trên, các tọa độ $$X$$ và $$Y$$ thường có một ước chung lớn mà lập phương của nó là ước của $$A$$. Điều gì sẽ xảy ra nếu chúng ta loại bỏ những trường hợp này? Điều đơn giản nhất chúng ta có thể làm là chỉ xét đến các số $$A$$ không có ước là lập phương của một số nguyên lớn hơn $$1$$. Đây là một điều kiện hợp lý vì nếu $$D^3$$ chia hết $$A$$ thì một nghiệm nguyên $$(X, Y)$$ của phương trình $$X^3 + Y^3 = A$$ sẽ tương ứng với một nghiệm hữu tỷ $$(X/D, Y/D)$$ của phương trình “nhỏ hơn” $$X^3 + Y^3 = A/D^3$$.

Chú ý rằng ví dụ $$1729$$ của Ramanujan không có ước lập phương:[^11]

$$1729 = 1^3 + 12^3 = 9^3 + 10^3 = 7 \cdot 13 \cdot 19,$$

nhưng ví dụ về biểu diễn thành tổng hai lập phương theo ba cách khác nhau đưa ra ở trên lại có ước lập phương:

$$\begin{aligned}
87539319 &= 436^3 + 167^3 = 423^3 + 228^3 \\
&= 414^3 + 255^3 \\
&= 3^3 \cdot 7 \cdot 31 \cdot 67 \cdot 223.
\end{aligned}$$

Theo sự hiểu biết của tôi, số nguyên nhỏ nhất được biết đến mà có thể biểu diễn thành tổng hai lập phương của các số nguyên dương theo ba cách khác nhau được P. Vojta tìm ra vào năm 1983 [12]:

$$\begin{aligned}
15170835645 &= 517^3 + 2468^3 \\
&= 709^3 + 2456^3 = 1733^3 + 2152^3 \\
&= 3^2 \cdot 5 \cdot 7 \cdot 31 \cdot 37 \cdot 199 \cdot 211.
\end{aligned}$$

Bài toán này khó đến mức ví dụ của P. Vojta vẫn đang giữ vị trí kỷ lục! Cho tới thời điểm này, vẫn chưa có ví dụ nào về số nguyên không có ước lập phương và có thể viết dưới dạng tổng hai lập phương của các số nguyên dương theo bốn hoặc năm cách khác nhau.

Chúng ta sẽ kết thúc bài báo bằng việc miêu tả mối liên hệ giữa hai bài toán mà ta vừa nghiên cứu. Bài toán đầu tiên nói về việc biểu diễn một số thành tổng hai lập phương của các số *hữu tỷ*, và trong trường hợp này ta thấy rằng tất cả các nghiệm có thể được sinh ra từ một tập hữu hạn các nghiệm, và ta cũng quan tâm về độ lớn của tập hữu hạn này. Bài toán thứ hai nói về việc biểu diễn các số nguyên không có ước lập phương thành tổng hai lập phương của các số *nguyên*, và ta thấy chỉ có một số hữu hạn nghiệm trong trường hợp này. Ta cũng hỏi về độ lớn của số lượng các nghiệm. Nó không có mối liên hệ rõ ràng nào giữa hai bài toán này ngoại trừ việc bất kỳ một nghiệm nguyên nào cũng là một nghiệm hữu tỷ. Vào năm 1974, A. Dem’janenko khẳng định rằng nếu có một số lượng lớn các nghiệm nguyên thì bất kỳ một hệ sinh nào của tập các nghiệm hữu tỷ cũng sẽ có một số lượng lớn các phần tử, nhưng chứng minh của ông là không đầy đủ. (Tham khảo [2] trang 140 cho lời bình và tổng quát hóa của Lang về giả thuyết của Dem’janenko.) Một phiên bản chính xác của giả thuyết này được chứng minh vào năm 1982 [8]:

*Với mỗi số nguyên $$A$$, ký hiệu $$N(A)$$ số nghiệm nguyên của phương trình $$X^3 + Y^3 = A$$, và $$r(A)$$ số phần tử nhỏ nhất có thể của một hệ sinh cho tập các nghiệm hữu tỷ (như trong Định lý Mordell–Weil). Tồn tại một hằng số $$c > 1$$ sao cho với mọi số nguyên $$A$$ không có ước lập phương thì*

$$N(A) \le c^{r(A)}.$$

Chú ý rằng yêu cầu $$A$$ không có ước lập phương rất quan trọng. Như đã thấy ở trên, ta có thể tùy ý làm lớn $$N(7B^3)$$ bằng cách chọn giá trị thích hợp của $$B$$. Trong khi $$r(7B^3) = r(7)$$ với mọi $$B$$, do đó bất đẳng thức $$N(A) \le c^{r(A)}$$ không thể đúng cho giá trị tùy ý của $$A$$. (Để thấy $$r(7B^3) = r(7)$$, ta để ý rằng tập các điểm hữu tỷ của $$X^3 + Y^3 = 7$$ và $$X^3 + Y^3 = 7B^3$$ là như nhau qua phép biến đổi $$(X, Y) \to (BX, BY)$$.)

**Chú ý:** Đường cong $$X^3 + Y^3 = A$$ là một ví dụ về *đường cong elliptic*. Bạn đọc muốn tìm hiểu thêm về các tính chất hình học, đại số, và số học của các đường cong elliptic có thể bắt đầu từ [9] và các tài liệu tham khảo trong đó. Đường cong elliptic và lý thuyết về tích phân elliptic thường xuất hiện trong nhiều lĩnh vực khác nhau như lý thuyết số, vật lý, khoa học máy tính, và mật mã học.

> ### Đại sảnh danh vọng của Tổng của hai lập phương
>
> Bảng sau gồm những số nhỏ nhất với tính chất yêu cầu mà tôi biết. Nó được tập hợp lại từ nhiều nguồn khác nhau, bao gồm [3] và [12]. Chú ý rằng ta coi hai cách biểu diễn $$X^3 + Y^3$$ và $$Y^3 + X^3$$ là một.
>
> **Số nguyên dương, 2 cách biểu diễn, không có ước lập phương:**
>
> $$1729 = 1^3 + 12^3 = 9^3 + 10^3 = 7 \cdot 13 \cdot 19.$$
>
> **Số nguyên, 3 cách biểu diễn, có ước lập phương:**
>
> $$\begin{aligned}
> 4104 &= 16^3 + 2^3 = 15^3 + 9^3 \\
> &= (-12)^3 + 18^3 = 2^3 \cdot 3^3 \cdot 19.
> \end{aligned}$$
>
> **Số nguyên, 3 cách biểu diễn, không có ước lập phương:**
>
> $$\begin{aligned}
> 3242197 &= 141^3 + 76^3 = 138^3 + 85^3 \\
> &= (-171)^3 + 202^3 \\
> &= 7 \cdot 31 \cdot 67 \cdot 223.
> \end{aligned}$$
>
> **Số nguyên dương, 3 cách biểu diễn, có ước lập phương:**
>
> $$\begin{aligned}
> 87539319 &= 436^3 + 167^3 = 423^3 + 228^3 \\
> &= 414^3 + 255^3 \\
> &= 3^3 \cdot 7 \cdot 31 \cdot 67 \cdot 223.
> \end{aligned}$$
>
> **Số nguyên dương, 3 cách biểu diễn, không có ước lập phương:**
>
> $$\begin{aligned}
> 15170835645 &= 517^3 + 2468^3 \\
> &= 709^3 + 2456^3 = 1733^3 + 2152^3 \\
> &= 3^2 \cdot 5 \cdot 7 \cdot 31 \cdot 37 \cdot 199 \cdot 211.
> \end{aligned}$$
>
> **Số nguyên, 4 cách biểu diễn, có ước lập phương:**
>
> $$\begin{aligned}
> 42549416 &= 348^3 + 74^3 = 282^3 + 272^3 \\
> &= (-2662)^3 + 2664^3 \\
> &= (-475)^3 + 531^3 \\
> &= 2^3 \cdot 7 \cdot 13 \cdot 211 \cdot 277.
> \end{aligned}$$
>
> **Số nguyên dương, 4 cách biểu diễn, có ước lập phương:**
>
> $$\begin{aligned}
> 26059452841000 &= 29620^3 + 4170^3 \\
> &= 28810^3 + 12900^3 = 28423^3 + 14577^3 \\
> &= 24940^3 + 21930^3 \\
> &= 2^3 \cdot 5^3 \cdot 31 \cdot 43^3 \cdot 97 \cdot 109.
> \end{aligned}$$
>
> **Số nguyên, 4 cách biểu diễn, không có ước lập phương:**
>
> Chưa có ví dụ!
>
> **Số nguyên, 5 cách biểu diễn, có ước lập phương:**
>
> $$\begin{aligned}
> 1148834232 &= 1044^3 + 222^3 \\
> &= 920^3 + 718^3 = 846^3 + 816^3 \\
> &= (-7986)^3 + 7992^3 \\
> &= (-1425)^3 + 1593^3 \\
> &= 2^3 \cdot 3^3 \cdot 7 \cdot 13 \cdot 211 \cdot 277.
> \end{aligned}$$

### Tài liệu

1. V. A. Dem’janenko, *On Tate height and the representation of a number by binary forms*, Math. USSR Isv. **8** (1974), 463–476.
2. S. Lang, *Elliptic Curves: Diophantine Analysis*, Berlin, Springer–Verlag, 1978.
3. J. Leech, *Some solutions of Diophantine equations*, Proc. Camb. Philos. Soc. **53** (1957), 778–780.
4. K. Mahler, *On the lattice points on curves of genus 1*, Proc. London Math. Soc. **39** (1935), 431–466.
5. L. J. Mordell, *On the rational solutions of the intermediate equation of the third and fourth degree*, Proc. Camb. Math. Soc. **21** (1922), 431–466.
6. H. Poincaré, *Sur les propriétés arithmétiques des courbes algébriques*, J. de Liouville **7** (1901), 161–233.
7. J. H. Silverman, *Integer points and the rank of Thue elliptic curves*, Invent. Math. **66** (1982), 395–404.
8. J. H. Silverman, *Integer points on curves of genus 1*, J. London Math. Soc. **28** (1983), 1–7.
9. J. H. Silverman, J. Tate, *Rational Points on Elliptic Curves*, New York, Springer–Verlag, 1992.
10. P. C. Snow, Lời tựa cho: *A Mathematician’s Apology*, tác giả G. H. Hardy (1940), Cambridge. Cambridge University Press, 1967.
11. A. Thue, *Über Annäherungswerte algebraischer Zahlen*, J. Reine Angew. Math. **135** (1909), 284–305.
12. P. Vojta. Trao đổi cá nhân, 1983.

**Bổ sung:** Richard Guy thông báo tác giả biết rằng Dardis và Rosentiel đã tìm ra một ví dụ không có ước lập phương

$$\begin{aligned}
6963472309248 &= 2421^3 + 19083^3 = 5436^3 + 18948^3 \\
&= 10200^3 + 18072^3 = 13322^3 + 16630^3,
\end{aligned}$$

và nó cũng là số nhỏ nhất với tính chất như vậy. Tham khảo: Bull. Inst. Math. Appl. **2** (1991), 155–157.

[^1]: [10], trang 32.
[^2]: Hội Khoa học Hoàng gia Anh.
[^3]: [10], trang 37.
[^4]: Đáp án, $$635318657 = 59^4 + 158^4 = 133^4 + 134^4$$, có lẽ được tìm ra bởi Euler. Và chúng ta vẫn không biết tồn tại hay không một số nguyên dương có thể được viết dưới dạng tổng của hai lũy thừa bậc năm theo hai cách khác nhau.
[^5]: Bài tập: Chứng minh mọi nghiệm nguyên $$(X, Y)$$ đều thỏa mãn bất đẳng thức $$\max\{\lvert X\rvert, \lvert Y\rvert\} \le 2\sqrt{\lvert A\rvert/3}$$.
[^6]: Người dịch: Ở đây tác giả coi $$Y$$ như một hàm số của $$X$$, lấy đạo hàm $$Y'(X) (= dY/dX)$$ được $$3X^2 + 3Y^2 Y'(X) = 0$$, và do đó $$Y'(X) = -(Y/X)^2$$ (chính xác là $$-(X/Y)^2$$).
[^7]: Một nhóm giao hoán là một tập hợp $$S$$ cùng với quy tắc cộng $$\oplus: S \times S \to S$$ và một phần tử không $$\mathcal{O} \in S$$ sao cho $$(a \oplus b) \oplus c = a \oplus (b \oplus c)$$, $$a \oplus b = b \oplus a$$, $$a \oplus \mathcal{O} = \mathcal{O} \oplus a$$ với mọi $$a, b, c \in S$$, và với mỗi $$a \in S$$ tồn tại duy nhất một phần tử đối, ký hiệu là $$-a$$, sao cho $$a \oplus (-a) = \mathcal{O}$$. Ví dụ $$\mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}$$ với phép cộng “$$+$$” thông thường và phần tử không $$\mathcal{O} = 0$$ là các nhóm giao hoán. Trong khi $$\mathbb{N}$$ cùng với phép cộng thông thường không phải nhóm giao hoán (tại sao?) – người dịch.
[^8]: Ở đây: $$2P = P + P$$, $$2Q = Q + Q$$, $$P - Q = P + (-Q)$$, và $$3P = P + P + P$$ – người dịch.
[^9]: Ý tác giả nói chỉ cần áp dụng phép cộng và trừ – người dịch.
[^10]: Nghĩa là mọi điểm $$P$$ trên $$X^3 + Y^3 = 7$$ đều có dạng $$P = n(2, -1) = \underbrace{P + P + \dots + P}_{n \text{ số hạng}}$$ – người dịch.
[^11]: Ta chỉ xét ước lập phương lớn hơn $$1$$ – người dịch.
