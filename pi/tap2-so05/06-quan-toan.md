---
layout: pi_article
issue_slug: "tap2-so05"
volume: 2
issue: 5
year: 2018
slug: "quan-toan"
section: "Quán Toán"
title: "Quán Toán: Gauss giải phương trình"
author: "Chủ Quán"
pages: "36–38"
lang: vi
permalink: /pi/tap2-so05/quan-toan/
---

## Gauss giải phương trình

Chắc bạn, cũng như tôi, là người rất ngại tính toán? Thế nhưng những nhà toán học lớn trong lịch sử lại thường là những người tính toán thiên tài. Nhiều khi, những ý tưởng lớn xuất hiện khi làm những con tính.

Các bạn hãy xem ảnh chụp trang sổ tay của K. F. Gauss, một trong những nhà toán học vĩ đại nhất mọi thời đại. Có vẻ như nó được lấy từ cuốn sổ của cậu học trò cần mẫn nào đó?

Không, đó là một trang trong "sổ tay" của K. F. Gauss. Nhìn kỹ hơn, chắc bạn đã đoán ra: Gauss đang tìm *nghiệm gần đúng* của phương trình đa thức bậc 5:

$$x^5 + x + 1 = 0.$$

Nhưng tại sao Gauss lại làm công việc nhọc nhằn đó? Chắc chắn Gauss đã biết rằng phương trình đại số tổng quát bậc 5 không giải được bằng căn thức, và ông thử tính nghiệm gần đúng cho phương trình bậc 5 "nhỏ nhất" nêu trên. Chắc các bạn cũng đồng ý rằng, nhiều khi nghiệm gần đúng quan trọng hơn cả nghiệm "chính xác" (có thể tham khảo thêm bài *Tư duy thuật toán, tại sao không*, *Tạp chí Pi*, tập 1, số 9, tháng 9.2017).

Trước tiên, không hiểu sao Gauss lại đoán ra nghiệm thực gần đúng của phương trình trên:

$$x = -0{,}7548777.$$

Thế mới là thiên tài! (Chắc bạn vẫn nhớ là Gauss tính được tổng các số tự nhiên liên tiếp từ 1 đến 100 khi còn chưa đi học).

Để tìm nghiệm phức, Gauss viết:

$$z := r\cos\varphi + ir\sin\varphi.$$

Từ đó ông cố gắng dự đoán giá trị góc $$\varphi$$ và tính $$r$$ và lựa chọn sao cho phần ảo của đa thức bằng 0. Sau đó, ông xấp xỉ giá trị của góc $$\varphi$$ và tính toán $$r$$ nhờ bảng logarit sao cho phần thực của đa thức cũng gần bằng 0.

Dựa vào phần thực khá nhỏ thu được, ông lại dự đoán giá trị mới xấp xỉ để phần thực nhỏ hơn nữa, và cứ thế tiếp tục.

Qua ví dụ nhỏ này, có thể thấy một chân lý xưa như trái đất: thiên tài là lòng kiên nhẫn.

Mà người ta chỉ có thể đủ kiên nhẫn khi quyết tâm đi tìm chân lý, dù chỉ là chân lý với *phương trình bậc 5 nhỏ nhất*.

---

## Giải đáp bài Cần bao nhiêu cano

*(Xem Tạp chí Pi, Tập 1, Số 4.2017, trang 55)*

*Phan Thanh Hồng và Nguyễn Thị Nhung*

Các bạn trẻ đã tính chỉ cần ba chiếc cano là đủ để đi được một vòng quanh hồ. Dưới đây là cách mà các bạn ấy đã đưa ra.

Nhóm bạn trẻ mượn ba chiếc cano, chẳng hạn là A, B và C. Tất cả các bạn trẻ cùng ngồi lên cano A, còn cano B và C dùng để tiếp nhiên liệu. Ba chiếc cano xuất phát cùng nhau và đi về cùng một hướng. Sau $$1/8$$ quãng đường (1), C chuyển $$1/4$$ bình nhiên liệu cho A và $$1/4$$ bình cho B. Khi đó C còn $$1/4$$ bình, vừa đủ để quay về làng. Cano A và B tiếp tục đi $$1/8$$ quãng đường (2), sau đó B chuyển $$1/4$$ bình cho A và B bây giờ còn $$1/2$$ bình, đủ để quay về làng.

Cano A chở các bạn trẻ, với bình nhiên liệu đầy, tiếp tục đi cho đến khi hết nhiên liệu thì cách làng $$1/4$$ quãng đường (3). Khi đó cano A sẽ gặp C đã được tiếp nhiên liệu từ làng và quay ra hồ theo chiều ngược lại. C chuyển $$1/4$$ bình cho A và cả hai trở về nhà. Hai chiếc cano đi hết nhiên liệu thì cách làng $$1/8$$ quãng đường (4), lúc này cano B được tiếp nhiên liệu quay ra theo chiều ngược lại và đưa nhiên liệu cho A và B. Ba cano bây giờ đủ nhiên liệu để quay về làng.

Minh họa cho lịch trình đi của ba cano như hình dưới đây:

![Lịch trình đi của ba cano quanh hồ](/public/pi/tap2-so05/figures/quan-toan-cano.svg)

---

## Giải đáp bài Chia tiền

*(Xem Tạp chí Pi tập 2, số 1 tháng 1.2018, trang 44)*

*Phan Thanh Hồng và Nguyễn Thị Nhung*

Gọi số dừa trên xe là $$n$$ ($$n$$ là một số tự nhiên khác 0). Vì số tiền trả cho mỗi quả dừa bằng với số dừa trên xe nên tổng số tiền Sinbad và bạn nhận được là $$n^2$$ (sequin). Khi đặt những đồng xu tiền chẵn 10 sequin lên bàn, cứ lần lượt mỗi người lấy một đồng xu cho đến hết, thì người lấy trước cũng là người cuối cùng, có nghĩa là số lần lấy là lẻ. Vậy $$n^2$$ có dạng bội lẻ của 10 cộng với một số dư. Giả sử $$n^2 = 10k + n'$$ ($$k, n' \in \mathbb{N}$$) thì $$n'^2$$ phải có phần chục là bội lẻ của 10, do đó $$n'^2$$ chỉ có thể là 4 hoặc 6. Do bình phương của hai số này có đơn vị là 6 nên số tiền lẻ là 6 đồng. Người bạn còn thiếu của Sinbad 2 đồng sequin. Vậy giấy ghi nợ có giá trị là 2 đồng sequin.

Tạp chí Pi đã nhận được nhiều lời giải của các bạn học sinh cho bài Chia tiền. Phần lớn các bạn đều có lời giải đúng. Các bạn sau có lời giải tốt:

1. Nguyễn Trung Sơn, lớp 10 Toán, Trường THPT Chuyên Huỳnh Mẫn Đạt, Kiên Giang.
2. Nguyễn Quang Minh, lớp 9/3 Trường THCS Nguyễn Bỉnh Khiêm, TP. Biên Hòa, Đồng Nai.
3. Phùng Hải Triều, lớp 9A, Trường THPT Hà Nội – Amsterdam, Hà Nội.
4. Vũ Văn Dũng, lớp 9B, THCS Lý Tự Trọng, Vị Xuyên, Hà Giang.

Có bạn mặc dù lập luận ngắn gọn, rõ ràng nhưng do nhầm giữa số tiền trên giấy ghi nợ với số tiền lẻ nên đưa ra câu trả lời không đúng.

---

## Giải đáp câu đố

*(Xem Tạp chí Pi, tập 2, Số 2.2018, trang 50)*

*Chủ Quán*

Đố các bạn biết đường cong sau đây tên gọi là gì? Phương trình của nó thế nào?

![Đường cong hypotrochoid](/public/pi/tap2-so05/figures/quan-toan-hypotrochoid.svg)

**Giải đáp:**

Đường đã đưa ra là một đường cong thuộc họ hypotrochoid.

Đường hypotrochoid được tạo thành như sau: Cho điểm $$P$$ cách tâm đường tròn $$(X)$$ bán kính $$b$$ một khoảng là $$h$$, đường tròn này tiếp xúc trong với một đường tròn $$(O)$$ cố định, bán kính $$a > b$$. Đường tròn $$(X)$$ lăn theo đường tròn $$(O)$$ kéo theo sự chuyển động của đoạn thẳng $$OP$$ và điểm $$P$$ sẽ vẽ nên một quỹ đạo, gọi là *đường hypotrochoid*.

Phương trình tham số của đường hypotrochoid là:

$$x = (a - b)\cos t + h\cos\left(\frac{a - b}{b} t\right)$$

$$y = (a - b)\sin t - h\cos\left(\frac{a - b}{b} t\right).$$

Trường hợp đặc biệt, khi $$a = 2b$$ và $$h \neq b$$, ta được đường elip.

![Cơ chế tạo đường hypotrochoid](/public/pi/tap2-so05/figures/quan-toan-hypotrochoid-co-che.svg)

Thay đổi các tham số $$a, b, h$$, ta được những hình khác nhau thuộc họ hypotrochoid.

Hình đã cho trong bài ứng với $$h = (a/b) - 1$$ (đường Hoa Hồng).
