---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "meo-dem-hinh-dem-tam-giac-phan-i"
section: "Toán của Bi"
title: "“Mẹo” đếm hình: Đếm tam giác (Phần I)"
author: "Nguyễn Thị Nhung (Đại học Thăng Long)"
pages: "12-15"
lang: vi
permalink: /pi/tap4-so10/meo-dem-hinh-dem-tam-giac-phan-i/
---

Nhiều bạn nhỏ chúng ta khi tham gia các cuộc thi Toán hẳn đã không ít lần gặp khó khăn với những bài toán đếm hình. Khi số lượng hình lớn, đôi khi ta đếm xong rồi vẫn không chắc là mình đếm đã đủ chưa, có đếm lặp hình nào không? Trong bài viết này, chúng ta sẽ cùng nhau tìm hiểu về một số dạng bài toán đếm tam giác, rút ra những “mẹo” đếm để không rơi vào tình cảnh “đếm vài lần, mỗi lần một kết quả” nhé.

Trước hết, chúng ta giới thiệu một vài tên gọi sẽ dùng chung trong các phần dưới đây.

- **Tam giác đơn**: tam giác không chứa tam giác nào bên trong;
- **Tam giác đôi**: tam giác tạo ra từ $$2$$ tam giác đơn;
- **Tam giác ba**: tam giác tạo ra từ $$3$$ tam giác đơn;
- ...
- **Tam giác $$n$$**: tam giác tạo ra từ $$n$$ tam giác đơn.

Bây giờ, chúng ta bắt đầu với một nhiệm vụ đếm tam giác đầu tiên. Nhiệm vụ này khá cơ bản mà chắc bất kỳ bạn nhỏ nào cũng đã từng hoàn thành rồi.

## Bài toán 1. Đếm số tam giác khi tam giác bị chia thành nhiều phần từ một đỉnh

**Ví dụ 1.** *Hãy đếm số tam giác trong các hình sau.*

![Hình 1, Hình 2, Hình 3](/public/pi/tap4-so10/figures/fig16-tri-ex1.svg)

**Lời giải.** Đây là một yêu cầu đếm tam giác khá đơn giản. Phương pháp phổ biến mà các bạn nhỏ thường làm là đánh số các tam giác đơn, sau đó liệt kê từng cách kết hợp hình theo quy tắc từ ít tam giác đơn nhất đến nhiều tam giác đơn nhất. Tiếp đến là đếm số lượng từng loại và cuối cùng cộng các kết quả lại với nhau. Để cho gọn, ta trình bày các bước làm trên theo Bảng 1.

| Loại tam giác | Hình 1 (Liệt kê) | Hình 1 (Số lượng) | Hình 2 (Liệt kê) | Hình 2 (Số lượng) | Hình 3 (Liệt kê) | Hình 3 (Số lượng) |
| :--- | :--- | :---: | :--- | :---: | :--- | :---: |
| Tam giác đơn | $$(1)$$ | $$1$$ | $$(1), (2)$$ | $$2$$ | $$(1), (2), (3)$$ | $$3$$ |
| Tam giác đôi | | | $$(1+2)$$ | $$1$$ | $$(1+2), (2+3)$$ | $$2$$ |
| Tam giác ba | | | | | $$(1+2+3)$$ | $$1$$ |
| **Tổng** | | $$1$$ | | $$3 = 2 + 1$$ | | $$6 = 3 + 2 + 1$$ |

*Bảng 1.*

Như ta đã nói ở trên, việc đếm số tam giác trong các hình ở Ví dụ 1 là khá đơn giản. Tuy nhiên, việc đếm sẽ trở nên khó khăn, mất thời gian và đặc biệt là dễ nhầm lẫn hơn khi tam giác bị chia thành nhiều phần hơn, chẳng hạn thành $$4$$, $$5$$ hay nhiều phần hơn nữa. Do đó, chúng ta cần phải tìm ra những “mẹo” đếm hình hay những “câu thần chú”, mà khi gặp một tam giác bất kỳ kiểu này, ta chỉ cần đọc “câu thần chú” này lên là lập tức có kết quả chuẩn luôn.

Trong bài viết này, các bạn nhỏ sẽ thấy những “câu thần chú” không phải có ông tiên nào hiện lên cho ta hay “mẹo” đếm hình không phải là từ trên trời rơi xuống, mà là do ta tự tìm ra đấy. Kết quả này xuất phát từ việc ta đếm trên những hình với số lượng nhỏ các tam giác, rồi quan sát, nhận xét và từ đó rút ra quy luật để áp dụng cho những hình phức tạp hơn. Những quy luật này chính là những “câu thần chú” giúp ta đếm hình không những chính xác mà còn rất nhanh nữa.

Quay lại Ví dụ 1, từ bảng liệt kê số kiểu tam giác, ta thấy:

- Hình 1: Tam giác bị chia thành $$1$$ phần: có $$1$$ tam giác;
- Hình 2: Tam giác bị chia thành $$2$$ phần: có $$1 + 2 = 3$$ tam giác;
- Hình 3: Tam giác bị chia thành $$3$$ phần: có $$1 + 2 + 3 = 6$$ tam giác.

Từ đây, chắc các bạn nhỏ đã rút ra được “câu thần chú” rồi đúng không? “Câu thần chú” đầu tiên của chúng ta là:

> **Quy tắc 1.** *Nếu một tam giác bị chia làm $$n$$ phần từ $$1$$ đỉnh thì số tam giác là:*
>
> $$1 + 2 + \dots + n = \frac{n(n + 1)}{2}.$$

Thật là đơn giản đúng không các bạn. Chúng ta hãy dùng “câu thần chú” vừa tìm được vừa rồi để làm bài tập sau nhé.

**Bài tập 1.** *Tìm số tam giác trong Hình 4 và Hình 5 dưới đây.*

![Hình 4 và Hình 5](/public/pi/tap4-so10/figures/fig17-tri-ex1-bt.svg)

Một số bạn nhỏ có thể thắc mắc: Liệu những quy tắc như trên có đúng cho mọi $$n$$ hay không? Ta mới làm có vài trường hợp của $$n$$ thôi mà. Nếu bạn nhỏ nào đưa ra thắc mắc này thì rất có “tố chất” của nhà toán học đấy! Các bạn hãy yên tâm dùng những “câu thần chú” trong bài viết này nhé. Sau này khi học lên lớp cao hơn, chúng ta có thể dùng phương pháp quy nạp toán học để chứng minh chặt chẽ những quy tắc như trên.

Chúng ta cùng tiếp tục với nhiệm vụ thứ hai về đếm tam giác.

## Bài toán 2. Đếm số tam giác khi tam giác bị chia bởi nhiều phần từ một đỉnh và các đoạn thẳng nằm ngang

**Ví dụ 2.** *Hãy đếm số tam giác trong các hình sau.*

![Hình 6, Hình 7, Hình 8](/public/pi/tap4-so10/figures/fig18-tri-ex2.svg)

**Lời giải.** Nhận thấy mỗi đường nằm ngang tạo ra một kiểu tam giác và số tam giác cần tìm bằng tổng số tam giác tạo ra theo mỗi đường nằm ngang này. Mặt khác, ta cũng thấy mỗi kiểu tam giác tạo bởi một đường nằm ngang là những tam giác đã đưa ra trong Bài toán 1.

Theo Quy tắc 1, ta có Bảng 2.

| Đường nằm ngang | Hình 6 | Hình 7 | Hình 8 |
| :--- | :---: | :---: | :---: |
| Thứ 1 | $$1$$ | $$1 + 2$$ | $$1 + 2 + 3 + 4$$ |
| Thứ 2 | $$1$$ | $$1 + 2$$ | $$1 + 2 + 3 + 4$$ |
| Thứ 3 | | | $$1 + 2 + 3 + 4$$ |
| **Tổng** | $$2 \times 1$$ | $$2(1 + 2) = 6$$ | $$3(1 + 2 + 3 + 4) = 30$$ |

*Bảng 2.*

Từ bảng này, ta cũng có ngay “câu thần chú” thứ hai như sau.

> **Quy tắc 2.** *Số tam giác trong một tam giác mà đỉnh bị chia thành $$n$$ phần và có $$m$$ đường nằm ngang là:*
>
> $$m(1 + 2 + \dots + n) = \frac{mn(n + 1)}{2}.$$

Vận dụng “câu thần chú” thứ hai, các bạn nhỏ hãy giải bài tập sau nhé.

**Bài tập 2.** *Đếm số tam giác trong hai hình dưới đây.*

![Hình 9 và Hình 10](/public/pi/tap4-so10/figures/fig19-tri-ex2-bt.svg)

Thế là chúng ta đã hoàn thành được hai nhiệm vụ rồi đấy. Các bạn nhỏ thấy việc tìm “câu thần chú” cũng đơn giản thôi đúng không? Bây giờ, ta cùng thực hiện tiếp nhiệm vụ thứ ba nhé.

## Bài toán 3. Đếm số tam giác trong hình vuông (hình chữ nhật) tạo thành từ các đường chéo và đường thẳng đi qua giao điểm của các đường chéo

**Ví dụ 3.** *Đếm số tam giác trong các hình dưới đây.*

![Hình 11, Hình 12, Hình 13, Hình 14](/public/pi/tap4-so10/figures/fig20-sq-ex3.svg)

**Lời giải.** Bằng cách liệt kê tam giác theo các cách kết hợp hình thông thường, không khó khăn lắm các bạn nhỏ có thể đếm được Hình 11 có $$8$$ tam giác, dài hơn một chút thì thấy Hình 12 có $$12$$ tam giác. Thế còn Hình 13 thì sao? Có quy luật gì cho những số tam giác trong những loại hình như thế này không?

Nếu đánh số từng tam giác đơn bên trong hình vuông ta thấy:

- Hình 11 có $$4$$ tam giác đơn: số tam giác là $$8 = 4 \times 2$$.
- Hình 12 có $$6$$ tam giác đơn: số tam giác là $$12 = 6 \times 2$$.

Như vậy, ta rút ra một “câu thần chú” đếm tam giác vô cùng đơn giản trong trường hợp này đó là:

> **Quy tắc 3.** *Nếu một hình vuông (hình chữ nhật) bị chia thành $$n$$ tam giác bởi các đường chéo và một hoặc hai đường thẳng đi qua giao điểm của chúng, trong đó chỉ có một đường thẳng cắt hai cạnh đối diện, thì số tam giác trong hình vuông (hình chữ nhật) là $$2n$$.*

Từ đó, ta có thể đếm một cách nhanh chóng Hình 13 có $$8 \times 2 = 16$$ tam giác. Việc đếm số tam giác trong Hình 14 chính là đếm số tam giác trong hai hình như Hình 13 và do vậy Hình 14 có $$8 \times 2 + 8 \times 2 = 32$$ tam giác.

Qua ba nhiệm vụ vừa rồi, các bạn nhỏ đã quen cách tự mình tìm ra “câu thần chú” rồi đúng không. Dưới đây là một bài tập tương tự như Bài toán 3 ở trên. Các bạn nhỏ hãy đếm hình và đưa ra “câu thần chú” nhé.

**Bài tập 3.** *Hãy đếm số tam giác trong các hình sau và rút ra quy luật.*

![Hình 15 và Hình 16](/public/pi/tap4-so10/figures/fig21-sq-bt3.svg)

Các bạn nhỏ thân mến, trên con đường đếm tam giác vẫn còn nhiều bài toán rất thú vị. Chúng ta đón đọc bài toán *Đếm tam giác (Phần II)* ở số sau của Tạp chí Pi nhé.
