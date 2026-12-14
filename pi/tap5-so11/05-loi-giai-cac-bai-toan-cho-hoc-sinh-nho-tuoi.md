---
layout: pi_article
issue_slug: "tap5-so11"
section: "Toán của Bi"
title: "Lời giải các bài toán cho học sinh nhỏ tuổi (Số 7-8 năm 2021)"
author: "Gia Dương"
pages: "14-15"
lang: vi
permalink: /pi/tap5-so11/loi-giai-cac-bai-toan-cho-hoc-sinh-nho-tuoi/
---

1. Hai bạn nhỏ cùng đi mua sách tập đọc. Một bạn thì thiếu mất $$7$$ nghìn, còn bạn kia thì thiếu mất $$1$$ nghìn để mua một cuốn tập đọc. Giờ thì hai bạn gộp lại để mua chung một quyển, nhưng cuối cùng thì vẫn cứ thiếu tiền. Biết rằng giá tiền của một cuốn tập đọc được tính chẵn theo đơn vị nghìn đồng. Hỏi giá một cuốn tập đọc là bao nhiêu?

*Lời giải.* Gọi $$x$$ là giá tiền một cuốn sách tập đọc. Vậy hai bạn lần lượt có $$x - 7$$ và $$x - 1$$ (nghìn). Theo giả thiết $$(x - 7) + (x - 1) < x$$. Suy ra $$x < 8$$. Mặt khác, theo bài ra, một bạn thiếu mất $$7$$ nghìn nên giá một cuốn tập đọc không thể dưới $$7$$ nghìn. Vậy ta có đáp số duy nhất là $$x = 7$$. Có nghĩa rằng một bạn không có đồng nào còn một bạn có $$6$$ nghìn đồng, còn cuốn sách có giá $$7$$ nghìn đồng.

2. Có thể xếp trên các ô đen của bàn cờ vuông $$7$$ con tượng trắng sao cho chúng không thể ăn lẫn nhau được không?

Cũng câu hỏi như thế với $$8$$ con tượng (nhớ rằng con tượng trên bàn cờ vua đi và bắt quân theo đường chéo).

*Lời giải.* Với $$7$$ con tượng ta có thể xếp ví dụ như theo hình vẽ sau đây để chúng không ăn lẫn nhau.

![Bảy con tượng trắng không ăn lẫn nhau](/public/pi/tap5-so11/figures/fig16-7-con-tuong.svg)

Tuy nhiên với $$8$$ con, ta không thể xếp được chúng trên bàn cờ để các con không ăn lẫn nhau. Thật vậy, ta thấy trên bàn cờ có $$8$$ đường chéo được đánh dấu như trong hình bên dưới. Để hai con tượng không ăn nhau, chúng không thể đứng trên cùng một đường chéo. Vì vậy để xếp được $$8$$ con tượng ta phải xếp mỗi con trên một trong $$8$$ đường được đánh dấu. Vì vậy hai ô $$a1$$ và $$h8$$ đều phải có một con tượng và chúng sẽ ăn lẫn nhau theo đường chéo $$a1 - h8$$.

![Tám đường chéo trên bàn cờ](/public/pi/tap5-so11/figures/fig17-8-duong-cheo.svg)

3. Các em hãy tính nhanh

$$1 + 2 - 3 - 4 + 5 + 6 - 7 - 8 + 9 + 10 - 11 - 12 + 13 + 14 - \ldots - 300 + 301 + 302.$$

*Lời giải.* Ta nhóm như sau

$$\begin{aligned}
&1 + 2 - 3 - 4 + 5 + 6 - 7 - 8 + 9 + 10 - 11 - 12 + 13 + 14 - \ldots + 301 + 302 \\
&= 1 + (2 - 3 - 4 + 5) + (6 - 7 - 8 + 9) + \cdots + (298 - 299 - 300 + 301) + 302 \\
&= 1 + 302 = 303
\end{aligned}$$

(do mỗi nhóm triệt tiêu bằng $$0$$).

4. Hãy chia mặt một chiếc đồng hồ hình tròn như dưới đây thành $$3$$ phần sao cho tổng các số ở mỗi phần bằng đúng $$17$$.

*Lời giải.* Thấy ngay tổng $$12$$ số chỉ thời gian trên mặt đồng hồ là $$1 + 2 + 3 + \ldots + 12 = 78$$ không bằng $$17 \times 3 = 51$$, nên để chia thành $$3$$ phần như đề bài, ta phải để ý tới yêu cầu đặt ra là “tổng các số” có mặt trong từng phần chứ không phải tổng các số chỉ thời gian. Vì vậy có thể tách các số $$10, 11, 12$$ thành $$2$$ chữ số riêng biệt và thực hiện phép chia như hình dưới đây.

![Chia mặt đồng hồ thành 3 phần có tổng bằng 17](/public/pi/tap5-so11/figures/fig18-dong-ho-17.svg)

*Gia Dương, Hà Nội.*
