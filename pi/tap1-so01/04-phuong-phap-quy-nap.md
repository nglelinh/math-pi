---
layout: pi_article
issue_slug: "tap1-so01"
volume: 1
issue: 1
year: 2017
slug: phuong-phap-quy-nap
section: "Giải toán cùng bạn"
title: "Phương pháp quy nạp: Làm ăn lớn cần vay nợ nhiều!"
author: "Hà Huy Khoái"
pages: "15–16"
lang: vi
permalink: /pi/tap1-so01/phuong-phap-quy-nap/
---

Ta thử làm bài toán sau đây:

*Chứng minh rằng, với mọi $$n$$ nguyên dương, tồn tại số hữu tỷ $$r$$ không biểu diễn được dưới dạng sau:*

$$r = b + \sum_{i=1}^{n} \frac{1}{a_i}$$

*trong đó $$b$$ là số nguyên, $$a_i$$ là các số nguyên khác $$0$$.*

Với mọi $$n$$. Thế thì chắc là dùng quy nạp sẽ ổn?

Với $$n = 1$$: cứ lấy số hữu tỷ nằm giữa $$1/2$$ và $$1/3$$ là được. Giả sử kết luận đúng với $$n$$, cần chứng minh đúng với $$n+1$$. Nhưng xem ra chưa có cách gì rõ ràng để đi từ $$n$$ sang $$n+1$$. Làm sao đây?

Mấu chốt của phương pháp quy nạp là ở chỗ: bạn giả sử kết luận đúng với $$n$$ (hoặc với các số không quá $$n$$), chứng minh đúng với $$n+1$$. Như vậy, bạn đã "vay kết luận với $$n$$" để hy vọng thu được "lãi" là kết luận với $$n+1$$.

Đến đây thì một "chân lý" trong kinh doanh có thể có ích: làm ăn lớn, cần vay nợ nhiều!

Nếu ở bài trên đây, mình chỉ vay cái kết luận "tồn tại số hữu tỷ..." thì ít quá! Xem lại trường hợp $$n = 1$$: rõ ràng *mọi* số hữu tỷ trong khoảng $$(1/3, 1/2)$$ đều thỏa mãn. Điều này gợi ý cho ta vay nhiều hơn, cụ thể là ta chứng minh khẳng định sau đây (mạnh hơn nhiều so với bài ra):

*Chứng minh rằng, với mọi $$n$$ nguyên dương, tồn tại các số $$p_n < q_n$$ sao cho mọi số hữu tỷ $$r$$ trong khoảng $$(p_n, q_n)$$ đều không biểu diễn được dưới dạng sau:*

$$r = b + \sum_{i=1}^{n} \frac{1}{a_i},$$

*trong đó $$b$$ là số nguyên, $$a_i$$ là các số nguyên khác $$0$$.*

Rõ ràng kết luận đúng với $$n = 1$$. Giả sử kết luận đúng với $$n$$, cần chứng minh đúng với $$n+1$$. Khi bài toán "mạnh" lên, thì giả thiết quy nạp cũng mạnh lên theo. Nói cách khác, ta vay vốn nhiều hơn trước. Hy vọng sẽ có lãi to hơn! Như vậy, giả sử đã có $$p_n < q_n$$ sao cho mọi số hữu tỷ $$r$$ trong khoảng $$(p_n, q_n)$$ đều không biểu diễn được dưới dạng:

$$r = b + \sum_{i=1}^{n} \frac{1}{a_i},$$

trong đó $$b$$ là số nguyên, $$a_i$$ là các số nguyên khác $$0$$.

Ta hy vọng nếu thu hẹp đoạn này chút nữa thì trong đó mọi số hữu tỷ đều không biểu diễn được dạng đã nêu, với $$n$$ thay bởi $$n + 1$$. Hơn nữa, nếu tìm được khoảng $$(p_{n+1}, q_{n+1})$$ mà trong đó chỉ có hữu hạn điểm hữu tỷ biểu diễn được dạng trên, thì dễ thu hẹp khoảng đó hơn nữa để *không* tồn tại số hữu tỷ nào có dạng đã nêu được chứa trong khoảng.

Ta thử thu hẹp khoảng $$(p_n, q_n)$$ một cách đơn giản bằng cách đặt:

$$d = q_n - p_n, \quad p_{n+1} = p_n + \frac{d}{3}, \quad q_{n+1} = q_n - \frac{d}{3}.$$

Cần chứng minh trong khoảng $$(p_{n+1}, q_{n+1})$$ chỉ có hữu hạn số hữu tỷ $$r$$ có thể biểu diễn dạng:

$$r = b + \sum_{i=1}^{n+1} \frac{1}{a_i},$$

trong đó $$b$$ là số nguyên, $$a_i$$, $$i = 1, 2, \dots, n+1$$, là các số nguyên khác $$0$$.

Giả sử $$r$$ là một số có dạng như trên. Để sử dụng giả thiết quy nạp, rõ ràng cần bớt đi một số hạng dạng $$\frac{1}{a_i}$$ ở vế phải. Giả sử $$l$$ là số nguyên tùy ý, $$1 \le l \le n+1$$. Xét số:

$$r - \frac{1}{a_l} = b + \sum_{i=1,\, i \neq l}^{n+1} \frac{1}{a_i}.$$

Theo giả thiết quy nạp, số $$r - \frac{1}{a_l}$$ không thuộc khoảng $$(p_n, q_n)$$. Tất nhiên có thể xem $$p_n, q_n$$ vô tỷ, và ta có một trong hai trường hợp sau:

$$r - \frac{1}{a_l} > q_n \quad \text{hoặc} \quad r - \frac{1}{a_l} < p_n.$$

Trước tiên, giả sử $$r - \frac{1}{a_l} > q_n$$. Do cách xây dựng $$q_{n+1}$$, ta có:

$$\frac{1}{a_l} < r - q_n < \left(q_n - \frac{d}{3}\right) - q_n = -\frac{d}{3}.$$

Như vậy, $$-a_l$$ là số nguyên dương không vượt quá $$\frac{3}{d}$$, tức là $$a_l$$ chỉ có thể nhận hữu hạn giá trị. Lý luận tương tự cho trường hợp $$r - \frac{1}{a_l} < p_n$$, ta thấy rằng, với mỗi $$l$$, $$1 \le l \le n+1$$, chỉ tồn tại hữu hạn số hữu tỷ có dạng đã nêu và thuộc khoảng $$(p_{n+1}, q_{n+1})$$. Như vậy, chỉ tồn tại hữu hạn số hữu tỷ $$r$$ trong khoảng $$(p_{n+1}, q_{n+1})$$ có dạng:

$$r = b + \sum_{i=1}^{n+1} \frac{1}{a_i},$$

trong đó $$b$$ là số nguyên và $$a_i$$ là các số nguyên khác $$0$$.
