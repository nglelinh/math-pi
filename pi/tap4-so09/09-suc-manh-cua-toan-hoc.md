---
layout: pi_article
issue_slug: "tap4-so09"
volume: 4
issue: 9
year: 2020
slug: "suc-manh-cua-toan-hoc"
section: "Đường vào Toán học"
title: "Sức mạnh của Toán học"
author: "John Conway (Người dịch: Nguyễn Bích Vân)"
pages: "48–56"
lang: vi
permalink: /pi/tap4-so09/suc-manh-cua-toan-hoc/
---

*Bài giảng nổi tiếng của John Horton Conway về sức mạnh của những ý tưởng đơn giản trong toán học — những ý tưởng tưởng chừng hiển nhiên nhưng đôi khi nhân loại phải mất hàng thế kỷ mới nghĩ ra.*

## 1. Các hình vuông: Chứng minh hình học cho tính vô tỷ của $$\sqrt{2}$$

Câu hỏi cổ điển của trường phái Pythagore — *"$$\sqrt{2}$$ có phải là tỉ số của hai số nguyên dương hay không?"* — tương đương với việc hỏi: có tồn tại hai hình vuông cạnh nguyên dương $$n \times n$$ có tổng diện tích bằng diện tích một hình vuông cạnh nguyên dương $$m \times m$$ (tức $$m^2 = 2n^2$$) hay không?

Conway giới thiệu chứng minh hình học tuyệt đẹp của **Stanley Tennenbaum**: giả sử tồn tại cặp số nguyên dương nhỏ nhất $$(m, n)$$ thỏa mãn $$m^2 = 2n^2$$. Đặt hai hình vuông $$n \times n$$ vào hai góc đối diện bên trong hình vuông $$m \times m$$. Khi đó:
- Hai hình vuông $$n \times n$$ chồng lên nhau tại một hình vuông nhỏ ở chính giữa có cạnh $$2n - m$$.
- Phần còn trống chưa bị phủ gồm hai hình vuông bằng nhau ở hai góc còn lại, mỗi hình có cạnh $$m - n$$.

Vì tổng diện tích hai hình vuông $$n \times n$$ bằng diện tích hình vuông $$m \times m$$, diện tích phần chồng nhau phải bằng tổng diện tích hai phần trống:

$$(2n - m)^2 = 2(m - n)^2.$$

Ta thu được một cặp số nguyên dương mới $$(2n - m,\, m - n)$$ nhỏ hơn $$(m, n)$$ thỏa mãn cùng phương trình — mâu thuẫn với tính nhỏ nhất của $$(m, n)$$. Vậy $$\sqrt{2}$$ là số vô tỷ.

## 2. Các hình tam giác: Chứng minh định lý Morley

**Định lý Morley (1900):** *Chia ba mỗi góc của một tam giác bất kỳ; các cặp đường chia góc kề mỗi cạnh cắt nhau tại ba điểm tạo thành một tam giác đều.*

Thay vì xuất phát từ tam giác lớn rồi tính vào trong, Conway (cùng Peter Doyle) **dựng ngược từ tam giác đều ở giữa ra ngoài**: đặt $$\alpha = \frac{A}{3}, \beta = \frac{B}{3}, \gamma = \frac{C}{3}$$ (nên $$\alpha + \beta + \gamma = 60^\circ$$), ký hiệu $$\delta^+ = \delta + 60^\circ$$ và $$\delta^* = \delta + 120^\circ$$. Xếp quanh tam giác đều ở tâm sáu tam giác xác định hoàn toàn bởi các góc của chúng và điều chỉnh tỉ lệ để ghép khít cạnh; khi ghép lại quanh tam giác đều, các cạnh khớp nhau chính xác tạo thành tam giác $$ABC$$ ban đầu.

## 3. Lý thuyết nút thắt và phép đánh số nút

Làm thế nào để chứng minh một nút thắt (như **nút ba lá** — *trefoil knot*) không thể tháo gỡ thành một vòng dây đơn giản mà không cắt dây?

Mọi biến dạng liên tục của nút trên mặt phẳng chiếu đều quy về dãy ba **phép dịch chuyển Reidemeister** ($$R_1, R_2, R_3$$). Conway đưa ra khái niệm **đánh số các nút** (tô màu/đánh số Fox): gán cho mỗi cung liền của hình chiếu một số nguyên sao cho tại mỗi giao điểm, nếu cung nằm trên mang số $$b$$ và hai cung nằm dưới hai bên mang số $$a, c$$ thì $$a, b, c$$ lập thành cấp số cộng, tức:

$$2b = a + c \iff c = 2b - a$$

(hoặc xét theo đồng dư modulo $$3$$). Dễ kiểm tra với nút ba lá tồn tại một cách đánh số dùng cả ba giá trị phân biệt, và số lượng cách đánh số hợp lệ là **bất biến** qua cả ba phép dịch chuyển Reidemeister $$R_1, R_2, R_3$$ (vì với $$R_3$$ ta có $$2(2c-b) - (2c-a) = 2c - (2b-a)$$). Trong khi đó vòng dây đơn giản chỉ có duy nhất kiểu đánh số hằng, chứng tỏ không thể tháo gỡ nút ba lá thành vòng đơn.

## 4. Trò chơi xoắn dây (*Rational Tangles*) và số học

Xét bốn người đứng ở bốn góc cầm hai sợi dây căng giữa họ, với hai thao tác:
- **Xoắn** (*twist*, ký hiệu $$T$$): hai người bên phải đổi chỗ cho nhau (cộng $$+1$$ vào giá trị phân số $$t$$ của mớ rối: $$t \mapsto t + 1$$).
- **Xoay** (*rotate*, ký hiệu $$R$$): cả bốn người quay $$90^\circ$$ theo chiều kim đồng hồ (biến đổi giá trị $$t \mapsto -\frac{1}{t}$$).

Bắt đầu từ trạng thái dây song song gán giá trị $$t = 0$$, sau một chuỗi tùy ý các phép xoắn và xoay (ví dụ thu được $$t = \frac{13}{10}$$), ta luôn có thể dùng phép biến đổi số học của thuật toán Euclid (kết hợp $$T$$ và $$R$$) để đưa giá trị $$t$$ quay trở về $$0$$ — và một cách kỳ diệu, hai sợi dây rối tự động tháo gỡ hoàn toàn!
