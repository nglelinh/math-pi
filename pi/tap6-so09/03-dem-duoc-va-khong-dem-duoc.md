---
layout: pi_article
issue_slug: "tap6-so09"
section: "Quán toán"
title: "Đếm được và không đếm được"
pages: "10–11"
lang: vi
permalink: /pi/tap6-so09/dem-duoc-va-khong-dem-duoc/
---

**PHÙNG HỒ HẢI**[^1]

[^1]: Viện Toán học.

Phép quy nạp dựa trên nguyên lý đơn giản: ta có thể tuần tự đếm được tất cả các số tự nhiên, bắt đầu từ $$1$$, rồi $$2$$, $$3$$, vân vân. Mặc dù ta không thể đếm được vô hạn lần, nhưng về nguyên tắc, nếu cố định một số tự nhiên, sớm hay muộn ta cũng sẽ đếm đến nó. Ta nói, tập số tự nhiên là *đếm được*. Bạn đọc cần phân biệt giữa "đếm được" và "đếm hết được nhé". Tất nhiên chúng ta không thể đếm hết được các số tự nhiên. Đếm được là cách chúng ta kiểm soát các số tự nhiên – tuy toàn thể chúng là vô hạn, nhưng từng phần tử lại có thể đạt tới sau một quy trình hữu hạn.

Liệu tập các số hữu tỷ có đếm được không? Nếu hình dung các số hữu tỷ như là những điểm trên trục số, ta thấy chúng thật dày đặc. Chỉ trong khoảng giữa số $$0$$ và số $$1$$ thôi, đã có vô hạn số hữu tỷ rồi, làm sao đếm hết được!?

Câu trả lời hóa ra là "có" các bạn ạ. Đương nhiên, ta sẽ không đếm hết tất cả các số hữu tỷ trong khoảng $$0$$ đến $$1$$ trước rồi mới đếm tiếp các số trong khoảng $$1$$ đến $$2$$. Bởi ta không thể "đếm hết" các số trong khoảng $$0$$ đến $$1$$. Thay vào đó, ta sẽ chọn trong mỗi khoảng một vài số để đếm dần dần, vừa "sâu" vào trong từng khoảng đồng thời "rộng" sang các khoảng khác.

Đây là một "mẹo" rất thông minh, tác giả của nó có lẽ là Cantor. Ta sẽ biểu diễn số hữu tỷ dưới dạng phân số tối giản $$\frac{p}{q}$$, với $$p, q$$ là các số nguyên dương (để đơn giản ta sẽ chỉ đếm các số hữu tỷ dương, bạn đọc tự xây dựng cách đếm tất cả các số hữu tỷ nhé). Ta sẽ đếm dần theo cả tử số lẫn mẫu số. Bắt đầu là $$\frac{1}{1}$$, rồi $$\frac{2}{1}, \frac{1}{2}$$, rồi $$\frac{3}{1}, \frac{1}{3}$$, rồi $$\frac{4}{1}, \frac{3}{2}, \frac{2}{3}, \frac{1}{4}$$, rồi $$\frac{5}{1}, \frac{1}{5}, \ldots$$ cứ như thế, những phân số không tối giản (ví dụ $$\frac{2}{2}, \frac{4}{2}, \ldots$$) sẽ bị bỏ qua. Tử cùng mẫu sẽ lớn dần, tất cả các phân số tối giản sẽ được đếm, nghĩa là tất cả các số hữu tỷ (dương) sẽ được đếm.

Hình dung các số này trên trục số ta thấy, một mặt, các số trên khoảng $$(0, 1)$$ sẽ được đếm ngày càng nhiều, mặt khác, mỗi bước ta lại đếm rộng ra các số trên những khoảng khác, mỗi ngày một xa.

Câu hỏi tiếp theo tất nhiên là về các số thực. Liệu tập số thực có đếm được không?

Để có thể đếm số thực, câu hỏi đầu tiên là: số thực là gì? Có lẽ các bạn ngạc nhiên bởi câu hỏi, bởi đã là số (có) thực, lại còn hỏi nó là gì! Nhưng số thực là gì?

Ta biết ví dụ về các số thực, như các số tự nhiên $$1, 2, 3, 4, \ldots$$; hay các số hữu tỷ; rồi các số vô tỷ, như $$\pi, e, \ldots$$ Nhưng thế nào là một số thực, làm thế nào để biểu diễn một số thực?

Chúng ta sẽ thảo luận về số thực trong một bài viết sau. Để kết thúc bài viết này, tôi sẽ chỉ ra ví dụ một tập hợp không đếm được: tập các tập con của tập các số tự nhiên.

Gọi $$P_{\mathbb{N}}$$ là tập các tập con của tập các số tự nhiên. Như vậy, một phần tử của $$P_{\mathbb{N}}$$ có thể là một tập hữu hạn các số tự nhiên, hoặc cũng có thể là một tập vô hạn. Thông thường ta mô tả chúng như những dãy số – có hữu hạn hoặc vô hạn số hạng.

Ta sẽ chứng minh bằng phản chứng. Giả sử $$P_{\mathbb{N}}$$ là đếm được, như vậy ta có thể sắp các phần tử của $$P_{\mathbb{N}}$$ thành một dãy:

$$A_0, A_1, \ldots, A_k, \ldots, \quad (*)$$

trong đó mỗi phần tử $$A_k$$ là một tập con của $$P_{\mathbb{N}}$$ và mỗi tập con của $$\mathbb{N}$$ sẽ xuất hiện như một phần tử $$A_k$$ ở dãy trên.

Như vậy, với mỗi số tự nhiên $$k$$ sẽ có hai khả năng, hoặc nó là phần tử của $$A_k$$ hoặc nó không là phần tử của $$A_k$$. Gọi $$B$$ là tập hợp các số tự nhiên $$k$$ sao cho $$k$$ không là phần tử của $$A_k$$.

Theo giả thiết ở trên thì $$B$$ sẽ xuất hiện trên dãy $$(*)$$ ở một vị trí nào đó, nghĩa là $$B = A_i$$, với $$i$$ là một số tự nhiên nào đó.

Các bạn có thấy điều gì vô lý không? Như các bạn có thể đã liên hệ với nghịch lý về sự tồn tại của "tập tất cả các tập hợp", ở đây cũng xảy ra mâu thuẫn tương tự:

– $$i$$ không là phần tử của $$B = A_i$$, bởi theo giả thiết $$B$$ chỉ chứa những số $$k$$ mà $$k$$ không thuộc $$A_k$$;
– nếu $$i$$ không là phần tử của $$A_i$$ thì cũng theo giả thiết, $$i$$ thuộc $$B = A_i$$.

Mâu thuẫn chứng tỏ giả thiết phản chứng của ta là sai (bạn nào chưa hiểu thế nào là chứng minh phản chứng thì xem thêm bài viết về Quy nạp nhé). Vậy ta có điều phải chứng minh: không thể liệt kê hết được các tập hợp con của tập các số tự nhiên thành một dãy, nói cách khác, tập $$P_{\mathbb{N}}$$ các tập con của tập các số tự nhiên là không đếm được.

Bạn đọc có thể thấy rằng chứng minh ở trên có thể lặp lại đối với một tập hợp $$X$$ bất kỳ để chứng minh không tồn tại một song ánh từ $$X$$ tới $$P_X$$ – tập các tập con của $$X$$.
