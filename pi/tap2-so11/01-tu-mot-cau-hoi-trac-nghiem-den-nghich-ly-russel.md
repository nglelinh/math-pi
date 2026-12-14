---
layout: pi_article
issue_slug: "tap2-so11"
volume: 2
issue: 11
year: 2018
slug: "01-tu-mot-cau-hoi-trac-nghiem-den-nghich-ly-russel"
section: "Toán học từ cổ điển đến hiện đại"
title: "Từ một câu hỏi trắc nghiệm đến nghịch lý Russel"
author: "Hà Huy Khoái"
pages: "4–9"
lang: vi
permalink: /pi/tap2-so11/01-tu-mot-cau-hoi-trac-nghiem-den-nghich-ly-russel/
---

Bài viết khởi đầu từ một câu hỏi trắc nghiệm lan truyền trên mạng: *"Cho tập hợp $$P$$. Tìm mệnh đề sai trong các mệnh đề sau: A. $$P \subset P$$; B. $$\varnothing \subset P$$; C. $$P \in \{P\}$$; D. $$P \in P$$."* Đằng sau phương án D tưởng chừng hiển nhiên sai ấy lại chạm tới một trong những vấn đề nền tảng sâu sắc nhất của Lý thuyết tập hợp hiện đại: **nghịch lý Russell** (*Bertrand Russell*, 1901).

## 1. Khách sạn vô hạn của Hilbert và các tập hợp tự chứa

Để minh họa sự khác biệt giữa hữu hạn và vô hạn, tác giả kể câu chuyện **Khách sạn vô hạn của Hilbert**: dù mọi phòng $$1, 2, 3, \dots$$ đều đã kín khách, ông chủ khách sạn vẫn có thể đón thêm vị khách mới bằng cách dời khách phòng $$n$$ sang phòng $$n + 1$$ để dành phòng số 1 cho người mới đến.

Trong lý thuyết tập hợp ngây thơ của Georg Cantor, nếu cho phép định nghĩa tập hợp một cách tự do bằng bất kỳ tính chất nào, ta có thể xét tập hợp các tập hợp **không tự chứa chính nó**:

$$R = \{X \mid X \notin X\}.$$

Khi đặt câu hỏi *"Liệu $$R$$ có thuộc $$R$$ hay không?"*, ta lập tức vướng vào mâu thuẫn không thể gỡ:

$$R \in R \iff R \notin R.$$

![Nghịch lý Russell về tập hợp tự chứa](/public/pi/tap2-so11/figures/russell-paradox-sets.svg)

## 2. Hệ quả đối với nền tảng Toán học

Nghịch lý Russell đã làm rung chuyển cơ sở của Toán học đầu thế kỷ XX, thúc đẩy cuộc tranh luận giữa các trường phái (Hilbert, Cantor, Kronecker, Weyl, Brouwer) và dẫn tới sự ra đời của **hệ tiên đề Zermelo–Fraenkel (ZFC)** — trong đó tiên đề chính quy (*Axiom of Regularity*) loại bỏ các tập hợp tự chứa $$P \in P$$, đặt Lý thuyết tập hợp trên nền tảng logic chặt chẽ.
