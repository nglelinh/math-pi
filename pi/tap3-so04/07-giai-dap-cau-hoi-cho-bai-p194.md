---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "giai-dap-cau-hoi-cho-bai-p194"
section: "Giải toán cùng bạn"
title: "Giải đáp câu hỏi cho bài P194"
author: "Đào Thị Thu Hà, Nguyễn Khắc Minh"
pages: "36"
lang: vi
permalink: /pi/tap3-so04/giai-dap-cau-hoi-cho-bai-p194/
---

**Bài toán P194** *(Tạp chí Pi tập 3, số 1, tháng 1/2019, trang 32)*: Có một đống bi gồm 35 viên. Thanh Ngoan và Huyền Anh luân phiên nhau bốc bi từ đống bi (Huyền Anh bốc đầu tiên), mỗi lượt bốc từ $$1$$ đến $$m$$ viên. Ai bốc được viên bi cuối cùng thì thắng. Tìm số $$m$$ nhỏ nhất sao cho Thanh Ngoan có cách chơi đảm bảo chắc chắn thắng.

Đáp số là $$m = 4$$ (vì $$m + 1$$ là ước của $$35$$), với chiến thuật: *"Ở mỗi lượt của mình, Thanh Ngoan bốc $$(m + 1 - a)$$ viên bi, với $$a$$ là số viên bi mà Huyền Anh vừa bốc ngay trước đó."*

**Câu hỏi đặt ra:** *Cách chơi nêu trên có phải là cách chơi duy nhất giúp Thanh Ngoan chắc chắn thắng cuộc?*

**Giải đáp:** Giả sử Thanh Ngoan không chơi theo cách trên. Xét lần đầu tiên Thanh Ngoan vi phạm quy tắc đó khi trong đống còn $$N$$ viên bi (nên $$N$$ là bội của $$m + 1$$) và Thanh Ngoan bốc $$x \neq m + 1 - a$$ viên. Có hai khả năng:

1. $$x < m + 1 - a$$, hay $$x + a < m + 1$$;
2. $$m + 1 - a < x < m + 1$$.

Ở lượt ngay sau đó, Huyền Anh bốc $$((m + 1) - (x + a))$$ viên nếu xảy ra (1), hoặc bốc $$(2(m + 1) - (x + a))$$ viên nếu xảy ra (2). Khi đó số bi còn lại sau lượt của Huyền Anh là $$N - (m + 1)$$ hoặc $$N - 2(m + 1)$$, đều là bội của $$m + 1$$. Nghĩa là Huyền Anh đã đoạt được "chìa khóa" thắng cuộc từ tay Thanh Ngoan.

Vậy để chắc chắn thắng cuộc, Thanh Ngoan **chỉ có duy nhất một cách chơi** như đã mô tả.
