---
layout: pi_article
issue_slug: "tap7-so11"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "47–48"
lang: vi
permalink: /pi/tap7-so11/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày với các bạn lời giải các bài toán trong kỳ thi Olympic toán Tuymaada năm 2022 của nước cộng hòa Sakha (Yakutia), thuộc Liên bang Nga đăng trong số tháng 5/2023.

## Lời giải các bài toán kỳ trước (OC46–OC48)

### OC46

Arnim và Brentano có một chiếc bình nhỏ đựng $$1500$$ viên kẹo trên bàn và một túi lớn đựng kẹo dự phòng dưới gầm bàn. Họ thay phiên nhau chơi một trò chơi với Arnim bắt đầu trước. Ở mỗi lượt đi, người chơi có thể ăn $$7$$ viên kẹo trong bình hoặc lấy $$6$$ viên kẹo từ túi bên dưới và thêm chúng vào bình. Người chơi không được lấy kẹo trong túi dưới gầm bàn hai lần liên tiếp. Người chơi được tuyên bố là người chiến thắng nếu làm cho chiếc bình rỗng sau lượt chơi của mình. Trong mọi trường hợp khác, nếu một người chơi không thể thực hiện được nước đi trong lượt của mình, trò chơi được tuyên bố là hòa. Liệu người nào có chiến lược để luôn chiến thắng?

**Lời giải.** Ban đầu trong bình có $$1500$$ viên kẹo. Brentano có chiến lược để luôn thắng bằng cách đảm bảo rằng nếu trước lượt đi của Arnim trong bình có $$15k$$ viên kẹo, thì sau khi mỗi người đi $$2$$ lượt, trong bình sẽ còn lại $$15(k-1)$$ viên kẹo.

Cụ thể là nếu trong lượt đi thứ nhất của mình Arnim thêm $$6$$ viên kẹo vào bình thì ở lượt đi sau anh ta phải ăn $$7$$ viên. Do đó Brentano sẽ ăn $$7$$ viên kẹo trong cả $$2$$ lượt đi của mình và số kẹo trong bình sau đó là $$15k + 6 - 7 - 7 - 7 = 15(k - 1)$$.

Nếu trong lượt đi thứ nhất của mình Arnim ăn $$7$$ viên thì Brentano cũng ăn $$7$$ viên trong lượt thứ nhất. Đến lượt đi thứ $$2$$ nếu Arnim ăn $$7$$ viên thì sau đó Brentano thêm vào $$6$$ viên và số kẹo trong bình còn lại là $$15k - 7 - 7 - 7 + 6 = 15(k - 1)$$. Còn nếu đến lượt thứ $$2$$ Arnim thêm vào $$6$$ viên thì sau đó Brentano sẽ ăn $$7$$ viên và số kẹo trong bình còn lại là $$15k - 7 - 7 + 6 - 7 = 15(k - 1)$$.

Như vậy sau khi mỗi người đi $$200$$ lượt thì Brentano là người chiến thắng.

### OC47

Cho $$M$$ là trung điểm của cạnh $$AB$$ trong tam giác đều $$ABC$$. Điểm $$D$$ thuộc cạnh $$BC$$ sao cho $$BD : DC = 3 : 1$$. Giả sử $$T$$ là điểm trên đường thẳng đi qua $$C$$ và song song với $$MD$$ sao cho $$\angle CTA = 150^\circ$$. Tìm số đo $$\angle MTD$$.

![Hình vẽ bài OC47](/public/pi/tap7-so11/figures/fig27-oc47-tam-giac-deu.svg)

**Lời giải.** Gọi $$\ell$$ là đường thẳng đi qua $$C$$ song song với $$MD$$. Giả sử đường tròn đường kính $$AB$$ cắt $$BC$$ tại $$R$$ và cắt $$\ell$$ tại $$R'$$. Ta sẽ chứng minh $$R'$$ trùng với $$T$$.

Dễ thấy tam giác cân $$MBR$$ có góc $$\angle MBR = 60^\circ$$ nên nó là tam giác đều. Do đó $$R$$ là trung điểm $$BC$$ và $$D$$ là trung điểm $$RC$$. Trong tam giác $$CRR'$$, $$MD$$ đi qua trung điểm của $$CR$$ và song song $$CR'$$ nên nó phải đi qua trung điểm của $$RR'$$. Do $$MD$$ là đường kính, ta suy ra $$MD \perp RR'$$. Do $$CR'$$ song song với $$MD$$, ta suy ra $$\angle CR'R = 90^\circ$$.

Mặt khác, do $$\angle AR'R = 180^\circ - \angle ABR = 180^\circ - 60^\circ = 120^\circ$$, ta có

$$\angle AR'C = 360^\circ - \angle AR'R - \angle CR'R = 360^\circ - 120^\circ - 90^\circ = 150^\circ.$$

Như vậy $$R'$$ trùng với $$T$$. Do $$R$$ và $$R'$$ đối xứng nhau qua $$MD$$ ta có $$\angle MR'D = \angle MRD = 120^\circ$$. Như vậy $$\angle MTD = 120^\circ$$.

### OC48

Cho các số nguyên $$a, b, c$$ và số nguyên tố lẻ $$p$$. Chứng minh rằng tồn tại các số nguyên $$x$$ và $$y$$ sao cho $$p$$ là ước của $$x^2 + y^2 + ax + by + c$$.

**Lời giải.** Khi tính giá trị $$f(x) = x^2 + ax + c$$ modulo $$p$$, với $$x \in \{0, 1, \dots, p-1\}$$ ta được ít nhất $$\frac{p+1}{2}$$ số phân biệt. Thật vậy, nếu $$x_1$$ và $$x_2$$ là hai số nguyên phân biệt nằm giữa $$0$$ và $$p-1$$, và $$p$$ là ước của

$$f(x_1) - f(x_2) = x_1^2 + ax_1 + c - (x_2^2 + ax_2 + c) = (x_1 - x_2)(x_1 + x_2 + a),$$

thì $$p$$ cũng là ước của $$x_1 + x_2 + a$$, nghĩa là với mỗi $$x_1 \in \{0, 1, \dots, p-1\}$$ có nhiều nhất một $$x_2 \in \{0, 1, \dots, p-1\}$$ sao cho $$f(x_2) \equiv f(x_1) \pmod{p}$$.

Lập luận tương tự cho thấy các giá trị của đa thức $$g(y) = -y^2 - by$$ với $$y \in \{0, 1, \dots, p-1\}$$ ta cũng nhận được ít nhất $$\frac{p+1}{2}$$ số phân biệt modulo $$p$$. Như vậy, ta có hai tập các số dư modulo $$p$$, mỗi tập có nhiều hơn $$\frac{p}{2}$$ số dư, do đó hai tập này phải có ít nhất một phần tử chung. Ta suy ra $$p$$ là ước của $$f(x) - g(y)$$ với các số nguyên $$x$$ và $$y$$ nào đó. Ta được điều cần chứng minh.

## Đề bài kỳ này (OC55–OC57)

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán chọn lọc trong kỳ thi Olympic toán vùng Trung Mỹ và Caribê năm 2023. Các bài toán này phù hợp với trình độ học sinh lớp 8–10.

### OC55

Tìm tất cả các cách tô màu các số nguyên dương sao cho điều kiện sau thỏa mãn:

- Mỗi số có màu xanh hoặc đỏ;
- Tổng của hai số (không nhất thiết phân biệt) cùng màu bất kỳ có màu xanh.

### OC56

Octavio viết một số nguyên dương $$n$$ lên bảng và sau đó anh bắt đầu một quá trình trong đó, ở mỗi bước, anh xóa số nguyên $$k$$ được viết trên bảng và thay thế nó bằng một trong các số sau:

$$3k - 1, \qquad 2k + 1, \qquad \frac{k}{2},$$

với điều kiện số mới viết là số nguyên.

Chứng minh rằng với mọi số nguyên dương $$n$$, Octavio có thể viết lên bảng số $$3^{2023}$$ sau hữu hạn bước.

### OC57

Trong một cái ao có $$n$$ ($$n \ge 3$$) hòn đá xếp thành vòng tròn. Một công chúa muốn đánh số những hòn đá với các số $$1, 2, \dots, n$$ theo thứ tự nào đó rồi đặt một số con cóc lên những hòn đá. Sau khi đặt tất cả các con cóc vào vị trí, chúng bắt đầu nhảy theo quy tắc sau: khi một con cóc đến hòn đá có đánh số $$k$$, nó đợi $$k$$ phút rồi nhảy sang hòn đá liền kề theo chiều kim đồng hồ.

Hỏi số lượng cóc nhiều nhất là bao nhiêu để công chúa có thể đánh số các hòn đá và đặt các con cóc sao cho không bao giờ có hai con cóc ở trên cùng một hòn đá trong thời gian từ một phút trở lên?
