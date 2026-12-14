---
layout: pi_article
issue_slug: "tap3-so02"
volume: 3
issue: 2
year: 2019
slug: "tong-abel"
section: "Diễn đàn dạy và học Toán"
title: "Tổng Abel"
author: "Vũ Hà Văn"
pages: "42"
lang: vi
permalink: /pi/tap3-so02/tong-abel/
---

*LTS. Trong bài viết "Cùng tìm lời giải cho bài P228" (xem tại trang 17–21, số Tạp chí này), tác giả Trần Nam Dũng đã trao đổi với bạn đọc về các cách sử dụng công thức tổng Abel để đánh giá một số dạng tổng. Dưới đây, chúng tôi giới thiệu với bạn đọc một chia sẻ của GS. Vũ Hà Văn về cách tìm ra công thức ấy. Từ góc nhìn của GS. Vũ Hà Văn đối với công thức tổng Abel, chúng ta có thể thu được những điều thú vị gì? Đó chính là điều mà Tạp chí Pi mong muốn bạn đọc cùng tham gia trao đổi, tại Diễn đàn này.*

Thời Trung học phổ thông (ngày tôi học, gọi là Cấp 3), tôi (và chắc nhiều bạn nữa) từng học công thức tổng Abel:

$$\sum_{k=1}^n a_k b_k = \sum_{k=1}^{n-1} A_k \cdot (b_k - b_{k+1}) + A_n \cdot b_n,$$

với $$A_k = a_1 + \dots + a_k$$, $$k = 1, 2, \dots, n$$.

Công thức này rất hay, và chứng minh không khó, một khi bạn biết nó. Nhưng mà gần đây, tôi mới để ý, ta có thể suy ra nó như thế nào?

Nếu bạn muốn tính tổng

$$f(1) + f(2) + \dots + f(n),$$

ta có thể dùng xấp xỉ $$\int_1^n f(x)\,dx$$.

Trong trường hợp $$f(i) = a(i) \cdot b(i)$$, ta có:

$$\int_1^n a(x)b(x)\,dx.$$

Nếu dùng công thức tính tích phân từng phần, bạn có thể có:

$$\int_1^n a(x)b(x)\,dx = A(x) \cdot b(x)\Big|_1^n - \int_1^n A(x)b'(x)\,dx,$$

với $$A'(x) = a(x)$$.

Trong trường hợp đang có, tất nhiên ta chỉ có các số rời rạc, mà không có một hàm số nào. Vậy tìm $$A(x)$$ thế nào? Suy nghĩ hợp lý là theo định lý giá trị trung bình, ta có thể viết

$$F(x) - F(x - 1) \approx F'(x).$$

Vậy, cách logic để chọn $$A(k)$$ là viết

$$A(k) = a_1 + a_2 + \dots + a_k.$$

Một cách tương tự, ta có

$$b'(k) = b_{k+1} - b_k.$$

Những điều vừa trình bày trên đây dẫn tới dạng của đẳng thức Abel ở trên.

Một lần nữa, xin lưu ý rằng, ở đây, tôi bàn tới cách tìm ra công thức tổng Abel (tức, tại sao ta lại nghĩ đến dạng đẳng thức trên), chứ không phải là chứng minh đẳng thức ấy.

**Bài tập.** Hãy dùng công thức tổng Abel để tính tổng các số nguyên tố, trong phạm vi từ $$1$$ đến $$n$$.
