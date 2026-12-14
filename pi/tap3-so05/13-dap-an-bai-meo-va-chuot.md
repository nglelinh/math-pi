---
layout: pi_article
issue_slug: "tap3-so05"
volume: 3
issue: 5
year: 2019
slug: "dap-an-bai-meo-va-chuot"
section: "Quán Toán"
title: "Đáp án bài: Mèo và Chuột"
author: "Phan Thanh Hồng và Nguyễn Thị Nhung"
pages: "52"
lang: vi
permalink: /pi/tap3-so05/dap-an-bai-meo-va-chuot/
---

*(Xem Pi tập 2, số 9)*

Bài toán của anh Nam đố bạn Tí như sau.

Cho một vòng tròn, trên đó đã ghi các số từ $$1$$ đến $$100$$ theo thứ tự tăng dần. Có $$100$$ con chuột, một con trong số đó là em ngồi vào những điểm đã ghi số trên vòng tròn đó. Anh nói với em cách là mèo sẽ ăn con chuột đứng ở vị trí có ghi số $$2$$, rồi con ở vị trí có ghi số $$4$$, ... tức là bắt đầu từ con chuột ở vị trí có số $$2$$ theo chiều kim đồng hồ anh ăn một con rồi bỏ cách một con rồi ăn con kế tiếp, cứ liên tục như vậy, hiểu chưa? Nếu em là chuột cuối cùng trên vòng tròn thì em thắng, bằng không thì tối nay rửa bát, hê hê. Nghĩ xem nên đứng chỗ nào đi nhé.

Tí chạy đi lấy giấy bút, sau một hồi gạch xóa quay ra trả lời anh:

— Em chọn vị trí có ghi số $$73$$. Em thắng phải không? Đến lượt em làm mèo, anh làm chuột cùng với $$999$$ con khác, anh giải xong trong $$5$$ phút thì anh thắng — Tí liến thoắng.

— Được thôi, một phút xong luôn! — Đại ca Nam trả lời.

Tí chọn vị trí có đúng không và đại ca Nam làm thế nào mà nhanh thế các bạn nhỉ?

### Lời giải

Chúng ta sẽ giải bài toán tổng quát với $$n$$ là số con chuột trên đường tròn.

Gọi $$f(n)$$ là số ghi ở vị trí của chú chuột còn lại cuối cùng trên vòng tròn. Ta có nhận xét sau:

- Nếu $$n$$ là số chẵn tức là $$n = 2m$$ thì sau vòng đầu tiên những con chuột ở vị trí chẵn sẽ bị mèo ăn hết, ở vòng kế tiếp $$m$$ con chuột còn lại được xem là ở các vị trí từ $$1$$ đến $$m$$ bắt đầu từ con ở vị trí kề với con chuột cuối cùng bị mèo ăn ở vòng đầu (theo chiều kim đồng hồ). Như vậy con chuột ở vị trí $$x$$ ($$1 \le x \le m$$) trong vòng $$2$$ đã ở vị trí $$2x - 1$$ trong vòng đầu. Do đó

$$f(2m) = 2f(m) - 1. \qquad (1)$$

- Trường hợp $$n$$ là số lẻ, $$n = 2m + 1$$, con chuột ở vị trí $$x$$ trong vòng $$2$$ đã ở vị trí $$2x + 1$$ trong vòng đầu nên

$$f(2m + 1) = 2f(m) + 1. \qquad (2)$$

Do đó khi $$n = 100$$, vị trí Tí chọn (số $$73$$) được tính như sau:

$$\begin{aligned}
f(100) &= 2f(50) - 1 \\
&= 2\bigl(2f(25) - 1\bigr) - 1 = 4f(25) - 3 \\
&= 4\bigl(2f(12) + 1\bigr) - 3 = 8f(12) + 1 \\
&= 8\bigl(2f(6) - 1\bigr) + 1 = 16f(6) - 7 \\
&= 16\bigl(2f(3) - 1\bigr) - 7 = 32f(3) - 23 \\
&= 32\bigl(2f(1) + 1\bigr) - 23 = 64f(1) + 9 = 73,
\end{aligned}$$

vì $$f(1) = 1$$.

Vậy Tí đã chọn vị trí số $$73$$ là đúng.

Từ $$(1)$$ và $$(2)$$ dễ dàng chứng minh bằng quy nạp rằng:

với $$n = 2^m + l$$, $$m \in \mathbb{N}$$, $$0 \le l < 2^m$$ thì

$$f(n) = 2l + 1.$$

Quay lại thử với bài toán của Tí các bạn sẽ thấy $$n = 100 = 2^6 + 36$$ nên

$$f(100) = 2 \times 36 + 1 = 73.$$

Hẳn là anh Nam đã biết cách giải trường hợp tổng quát nên mới làm nhanh như vậy. Các bạn hãy thay $$n = 1000$$ để xem anh Nam đứng ở vị trí ghi số mấy nhé!
