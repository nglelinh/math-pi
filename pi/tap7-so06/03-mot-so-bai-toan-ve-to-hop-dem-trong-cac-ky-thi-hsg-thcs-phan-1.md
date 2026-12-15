---
layout: pi_article
issue_slug: "tap7-so06"
section: "Toán của Bi"
title: "Một số bài toán về tổ hợp đếm trong các kỳ thi học sinh giỏi cấp THCS (Phần I)"
author: "Ngô Văn Minh"
pages: "12–15"
lang: vi
permalink: /pi/tap7-so06/mot-so-bai-toan-ve-to-hop-dem-trong-cac-ky-thi-hsg-thcs-phan-1/
---

Trong chương trình phổ thông của Việt Nam, toán tổ hợp đếm được giới thiệu ở cấp THPT. Tuy nhiên trong một số cuộc thi học sinh giỏi dành cho cấp tiểu học và đầu cấp THCS thì phần tổ hợp đếm đã được đưa vào nội dung bài thi khá nhiều, ví dụ như một số cuộc thi khá phổ biến ở Việt Nam hiện nay như IMAS (International Mathematics Assessment), APMOPS (The Asia Pacific Mathematical Olympiad for Primary Schools), IMSO (The International Mathematics and Science Olympiad)...

Trong bài viết này chúng ta cùng làm quen với một số bài toán về đếm tổ hợp trong một số cuộc thi học sinh giỏi cấp tiểu học và lớp 6 THCS.

Trước hết chúng ta làm quen với một số khái niệm cơ bản trong phần toán tổ hợp đếm.

**Quy tắc cộng, quy tắc nhân:** Quy tắc cộng và quy tắc nhân là hai quy tắc đếm cơ bản, có nội dung có thể được mô tả như sau:

Có hai công việc gọi là Job 1 và Job 2 (có thể mở rộng ra nhiều hơn $$2$$ công việc) được thực hiện một cách độc lập nhau. Có $$m$$ cách thực hiện Job 1 và $$n$$ cách thực hiện Job 2, khi đó hai quy tắc đếm cơ bản được phát biểu như sau:

- **Quy tắc cộng:** Có $$m + n$$ cách để thực hiện Job 1 hoặc Job 2.

![Quy tắc cộng trong tam giác Pascal](/public/pi/tap7-so06/figures/fig10-tam-giac-pascal.svg)

*Quy tắc cộng trong tam giác Pascal.*

- **Quy tắc nhân:** Có $$m \times n$$ cách để thực hiện lần lượt Job 1 và Job 2 (thực hiện cả hai công việc).

![Quy tắc nhân trong bài toán đếm đường đi](/public/pi/tap7-so06/figures/fig11-quy-tac-nhan-duong-di.svg)

*Quy tắc nhân trong bài toán đếm đường đi.*

**Giai thừa:** của $$n$$ là số cách sắp xếp thứ tự của $$n$$ phần tử trong một tập hợp, được ký hiệu là $$n!$$ và có công thức là: $$n! = 1 \times 2 \times 3 \times \dots \times n$$.

Ghi chú: $$0! = 1$$.

**Hoán vị:** Có $$n$$ người và chỉ có $$k$$ cái ghế trên một hàng ($$k \le n$$), ta cần xếp đủ $$k$$ người từ nhóm $$n$$ người vào $$k$$ cái ghế. Khi đó số cách xếp gọi là hoán vị và ký hiệu là:

$$P(n, k) = n \times (n - 1) \times (n - 2) \times \dots \times (n - k + 1) = \frac{n!}{(n - k)!}.$$

Trong trường hợp có $$n$$ người và có đúng $$n$$ cái ghế khi đó ta có số cách sắp xếp $$n$$ người này chính là định nghĩa của $$n!$$ (số cách sắp xếp các phần tử của một tập hợp $$n$$ phần tử): $$P(n, n) = n!$$.

**Hoán vị vòng tròn:** Xung quanh một bàn tròn có $$n$$ người ngồi. Hai hoán vị được coi là như nhau nếu chúng có thể chồng khít vào nhau bằng phép xoay. Số cách sắp xếp $$n$$ người xung quanh một cái bàn tròn cố định là (cố định: có nghĩa là ta không thể nhấc nó ra để lật ngược lại được):

$$P_n = (n - 1)!$$

Số là $$(n - 1)!$$ thay vì $$n!$$ vì có $$n$$ cách xoay bàn và $$n$$ hoán vị do xoay bàn từ $$1$$ vị trí là như nhau.

![Hoán vị vòng tròn 4 người](/public/pi/tap7-so06/figures/fig12-hoan-vi-vong-tron.svg)

*Hoán vị vòng tròn 4 người ngồi xung quanh một cái bàn hình tròn.*

**Tổ hợp:** Đếm số cách để chọn $$k$$ người từ một nhóm $$n$$ người là một trong những bài toán tổ hợp đếm cơ bản, và nó được gọi bằng một cái tên đặc biệt: TỔ HỢP và được ký hiệu $$C(n, k); C_n^k$$ và có công thức là:

$$C_n^k = C(n, k) = \frac{P(n, k)}{k!} = \frac{n \times (n - 1) \times (n - 2) \times \dots \times (n - k + 1)}{k!} = \frac{n!}{k! \times (n - k)!}.$$

---

**Bài toán số 1: (IMAS)** Sơ đồ dưới đây gồm nhiều tam giác vuông cân. Có bao nhiêu cách một con kiến có thể đi từ $$A$$ đến $$C$$ nếu nó chỉ được phép di chuyển lên trên, sang phải hay theo đường chéo?

![Sơ đồ lưới tam giác IMAS](/public/pi/tap7-so06/figures/fig13-imas-luoi-tam-giac.svg)

*Phân tích bài toán:* Tại mỗi điểm nút trên hình vẽ, số cách đi từ $$A$$ đến nó sẽ bằng tổng số cách đi từ $$A$$ đến các điểm nút ngay đằng trước nó theo chiều mũi tên được phép đi (phải, lên trên và đi chéo).

Vậy nên ta có để điền mũi tên hướng đi và áp dụng quy tắc cộng để giải quyết các bài toán dạng này.

*Lời giải.* Theo quy tắc cộng thể hiện trên hình vẽ bên dưới ta có tổng số cách đi từ $$A$$ đến $$C$$ là $$42$$.

![Lời giải đếm đường đi IMAS](/public/pi/tap7-so06/figures/fig14-imas-loi-giai.svg)

---

**Bài toán số 2: (IMAS)** $$8$$ ký tự $$2, 0, 1, 5, I, M, A, S$$ được xếp trên $$1$$ hàng. Hỏi có bao nhiêu cách xếp sao cho các chữ số đứng đằng trước các chữ cái, chữ số $$0$$ không đứng đầu tiên.

*Lời giải.* Có $$8$$ vị trí để xếp $$8$$ ký tự, các chữ số đứng đằng trước các chữ cái nên $$4$$ vị trí đầu tiên là các chữ số và $$4$$ vị trí sau cùng. Ta thực hiện $$2$$ công việc là xếp chữ số và xếp chữ cái:
- Có $$3 \times 3 \times 2 \times 1 = 18$$ cách xếp các chữ số (chữ số $$0$$ không đứng ở đầu nên vị trí đầu chỉ có $$3$$ cách chọn chữ số).
- Có $$4 \times 3 \times 2 \times 1 = 4! = 24$$ cách xếp $$4$$ chữ cái.

Theo quy tắc nhân (hai quy tắc cơ bản trong đếm tổ hợp là quy tắc cộng và quy tắc nhân) ta có số cách xếp $$8$$ ký tự là: $$18 \times 24 = 432$$.

(Ta có thể lập luận: ta thực hiện $$3$$ công việc theo thứ tự là Job 1 là viết chữ số đầu tiên, Job 2 là viết $$3$$ chữ số tiếp theo, Job 3 là viết $$4$$ chữ cái, và theo quy tắc nhân ta có kết quả là: $$P(3, 1) \times P(3, 3) \times P(4, 4) = 3 \times 3! \times 4! = 432$$.)

Mở rộng bài toán số 2, các bạn thử sức với bài toán số 3 nhé.

**Bài toán số 3:** $$8$$ ký tự $$2, 0, 1, 5, I, M, A, S$$ được xếp trên $$1$$ hàng. Hỏi có bao nhiêu cách xếp thỏa mãn một trong các điều kiện sau:
- *a)* Không có hai chữ cái nào đứng cạnh nhau.
- *b)* Chữ số $$0$$ nằm giữa hai chữ cái $$I$$ và $$S$$.
- *c)* Chữ số $$0$$ và chữ số $$1$$ không đứng cạnh nhau.
- *d)* $$4$$ chữ cái luôn đứng cạnh nhau.

---

**Bài toán số 4: (IMAS)** Có bao nhiêu số có $$3$$ chữ số không chứa chữ số $$3$$ và chia hết cho $$3$$.

*Phân tích bài toán:* Gọi số có $$3$$ chữ số là $$\overline{abc}$$. Thử từ số nhỏ để tìm quy luật:

$$102, 105, 108, 111, 114, 117$$

$$120, 126, 129, 132, 135, 138$$

$$141, 144, 147, 150, 156, 159\dots$$

Ta nhận thấy chữ số $$c$$ lặp theo nhóm $$(2, 5, 8), (1, 4, 7), (0, 6, 9)$$ và mỗi nhóm này xuất hiện phụ thuộc vào số dư chia $$3$$ của số $$\overline{ab}$$, từ đó ta có lời giải như sau:

*Lời giải.*
- Nếu $$\overline{ab}$$ chia $$3$$ dư $$0$$ ta có $$3$$ cách chọn $$c \in \{0, 6, 9\}$$.
- Nếu $$\overline{ab}$$ chia $$3$$ dư $$1$$ ta có $$3$$ cách chọn $$c \in \{2, 5, 8\}$$.
- Nếu $$\overline{ab}$$ chia $$3$$ dư $$2$$ ta có $$3$$ cách chọn $$c \in \{1, 4, 7\}$$.

Vậy mỗi số $$\overline{ab}$$ (không chứa chữ số $$3$$) ta luôn có $$3$$ cách chọn chữ số $$c$$.

Ta có $$8 \times 9$$ cách tạo ra số $$\overline{ab}$$ (không chứa chữ số $$3$$).

Vậy số số có $$3$$ chữ số không chứa chữ số $$3$$ và chia hết cho $$3$$ là: $$8 \times 9 \times 3 = 216$$ (số).

---

**Bài toán số 5: (APMOPS)** Mỗi cạnh của hình ngũ giác có cạnh $$a, b, c, d, e$$ tương ứng được tô bằng một trong $$3$$ màu xanh, đỏ, vàng. Hỏi có bao nhiêu cách tô màu các cạnh của hình ngũ giác này sao cho không có $$2$$ cạnh nào kề nhau có cùng màu.

![Hình ngũ giác APMOPS](/public/pi/tap7-so06/figures/fig15-apmops-ngu-giac.svg)

*Phân tích bài toán:* Nếu ta tô thứ tự $$a, b, c, d, e$$ thì $$a$$ và $$b$$ có tương ứng $$3$$ và $$2$$ cách tô. Đến tô $$c$$ thông thường sẽ có $$2$$ cách tô, $$d$$ cũng $$2$$ cách tô, nhưng nếu như vậy thì $$e$$ sẽ không xác định được số cách tô vì nó phụ thuộc vào $$2$$ cạnh $$a$$ và $$d$$, bởi vậy ta cần xét đến màu cụ thể của $$c$$ cũng như của $$d$$ để tính được số cách tô màu $$c$$. Vậy ta có thể tiếp cận bài toán bằng hai cách sau đây.

*Lời giải 1.* Tô $$a$$ có $$3$$ cách tô, tô $$b$$ có $$2$$ cách tô. Tô $$c$$:
- **Trường hợp 1:** $$c$$ cùng màu với $$a$$, $$c$$ có $$1$$ cách tô, $$d$$ có $$2$$ cách tô, $$e$$ có $$1$$ cách tô, số cách tô ngũ giác là: $$3 \times 2 \times 1 \times 2 \times 1 = 12$$. (1)
- **Trường hợp 2:** $$c$$ khác màu với $$a$$, $$c$$ có $$1$$ cách tô (vì $$c$$ khác với cạnh $$b$$ kề với nó), xét $$2$$ khả năng tô $$d$$:
  - *2.1.* $$d$$ cùng màu với $$a$$, $$d$$ có $$1$$ cách tô, $$e$$ có $$2$$ cách tô. Số cách tô ngũ giác là $$3 \times 2 \times 1 \times 1 \times 2 = 12$$. (2)
  - *2.2.* $$d$$ khác màu $$a$$, $$d$$ có $$1$$ cách tô (vì $$c$$ khác màu $$a$$), $$e$$ có $$1$$ cách tô. Số cách tô ngũ giác là: $$3 \times 2 \times 1 \times 1 \times 1 = 6$$. (3)

Từ (1), (2), (3) ta có số cách tô cần tìm là: $$12 + 12 + 6 = 30$$.

*Lời giải 2.* Tô $$a$$ có $$3$$ cách tô. Tô $$c$$, xét $$2$$ trường hợp:
- **Trường hợp 1:** $$c$$ cùng màu $$a$$, $$c$$ có $$1$$ cách tô, $$b$$ có $$2$$ cách tô, $$d$$ có $$2$$ cách tô, $$e$$ có $$1$$ cách tô. Số cách tô ngũ giác là: $$3 \times 1 \times 2 \times 2 \times 1 = 12$$. (1)
- **Trường hợp 2:** $$c$$ khác màu $$a$$, $$c$$ có $$2$$ cách tô, $$b$$ có $$1$$ cách tô. Xét $$2$$ khả năng tô $$d$$:
  - *2.1.* $$d$$ cùng màu với $$a$$, $$d$$ có $$1$$ cách tô, $$e$$ có $$2$$ cách tô. Số cách tô ngũ giác là: $$3 \times 2 \times 1 \times 1 \times 2 = 12$$. (2)
  - *2.2.* $$d$$ khác màu $$a$$, $$d$$ có $$1$$ cách tô (do $$c$$ khác màu $$a$$), $$e$$ có $$1$$ cách tô. Số cách tô ngũ giác là: $$3 \times 2 \times 1 \times 1 \times 1 = 6$$. (3)

Từ (1), (2), (3) ta có số cách tô cần tìm là: $$12 + 12 + 6 = 30$$.

---

**Bài toán số 6: (APMOPS)** $$A, B, C, D, E$$ và $$F$$ là các điểm nằm trên $$2$$ đường thẳng như hình vẽ. Có bao nhiêu tam giác được tạo bởi $$3$$ trong $$6$$ điểm đã cho.

![Hai đường thẳng APMOPS](/public/pi/tap7-so06/figures/fig16-apmops-hai-duong-thang.svg)

*Phân tích bài toán:* Trên mặt phẳng cứ $$3$$ điểm phân biệt không thẳng hàng luôn tạo ra một tam giác, còn $$3$$ điểm phân biệt thẳng hàng thì không tạo ra một tam giác thông thường mà thường được gọi là tam giác suy biến (*degenerate triangle*). Tương tự như thế, nếu có các đường thẳng đôi một cắt nhau, mà không có $$3$$ đường thẳng nào cắt nhau tại $$1$$ điểm ($$3$$ đường đồng quy) thì cứ $$3$$ đường thẳng tạo ra được $$1$$ đoạn thẳng. Cứ $$3$$ đường thẳng đồng quy thì nó tạo ra một tam giác suy biến (có $$3$$ đỉnh trùng vào nhau). Các tính chất này có thể được áp dụng để giải bài toán trên và các bài toán mở rộng ở phần dưới.

*Lời giải 1.* Xét $$2$$ trường hợp:
- Trường hợp 1: tam giác có đáy nằm ở đường thẳng phía dưới, đỉnh nằm ở đường thẳng phía trên, có $$C(3, 2)$$ cách chọn đáy và $$C(3, 1)$$ cách chọn đỉnh, theo quy tắc nhân, số tam giác đếm được là: $$C(3, 2) \times C(3, 1)$$.
- Tương tự, trường hợp 2: tam giác có đáy nằm ở đường thẳng phía trên, đỉnh nằm ở đường thẳng phía dưới, có $$C(3, 2)$$ cách chọn đáy và $$C(3, 1)$$ cách chọn đỉnh, theo quy tắc nhân, số tam giác đếm được là: $$C(3, 2) \times C(3, 1)$$.

Vậy số tam giác cần tìm là: $$2 \times C(3, 2) \times C(3, 1) = 2 \times 3 \times 3 = 18$$.

*Lời giải 2.* Số cách chọn ra $$3$$ điểm là:

$$C(6, 3) = \frac{6 \times 5 \times 4}{3!} = 20.$$

Số tam giác suy biến là: $$2 \times C(3, 3) = 2$$.

Vậy số tam giác là: $$20 - 2 = 18$$.

*(Còn nữa)*
