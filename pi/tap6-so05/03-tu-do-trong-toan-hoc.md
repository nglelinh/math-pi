---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "tu-do-trong-toan-hoc"
section: "Quán Toán"
title: "Tự do trong Toán học"
author: "Phùng Hồ Hải"
pages: "10–11"
lang: vi
permalink: /pi/tap6-so05/tu-do-trong-toan-hoc/
---

Georg Cantor từng viết: *"The essence of mathematics lies in its freedom"* — Bản chất của toán học nằm ở sự tự do của nó. Cantor là người đặt nền móng xây dựng khái niệm **tập hợp**, nền tảng vẫn được sử dụng trong mọi ngành toán học ngày nay.

## Tập hợp và sự tự do tưởng tượng

Tập hợp được tạo thành từ các phần tử, và sự tự do nằm ở chỗ người ta có thể hình dung phần tử là bất kỳ đối tượng nào và gom chúng lại theo bất kỳ tính chất nào. Nếu tập $$A$$ có $$n$$ phần tử, số tập con của $$A$$ là $$2^n$$; chẳng hạn với $$A = \{0, 1\}$$, tập hợp các tập con $$\mathcal{P}(A)$$ có $$4$$ phần tử là $$\emptyset, \{0\}, \{1\}, \{0, 1\}$$.

Mọi thứ ta nhìn thấy đều hữu hạn, nhưng trí tưởng tượng toán học chạm tới vô hạn. Ngay cả sự vô hạn của tập số tự nhiên $$\mathbb{N}$$ cũng chưa đủ với Cantor: ông chứng minh bằng phương pháp đường chéo rằng không thể liệt kê hết mọi tập con của $$\mathbb{N}$$, tức tập $$\mathcal{P}(\mathbb{N})$$ có lực lượng lớn hơn hẳn $$\mathbb{N}$$.

## Nghịch lý Russell và giới hạn của tự do

Không lâu sau khi Cantor xây dựng "lý thuyết tập hợp ngây thơ", các nhà toán học phát hiện ra một nghịch lý nghiêm trọng nếu ta tự do tuyệt đối khi lập tập hợp. Xét tập hợp $$Y$$ gồm tất cả các tập hợp không chứa chính nó làm phần tử:

$$Y = \{ A \mid A \notin A \}.$$

Câu hỏi đặt ra là: *$$Y$$ có phải là phần tử của $$Y$$ không?*

- Nếu $$Y \in Y$$, theo định nghĩa của $$Y$$ thì $$Y \notin Y$$.
- Nếu $$Y \notin Y$$, theo định nghĩa của $$Y$$ thì $$Y \in Y$$.

Cả hai khả năng đều dẫn đến mâu thuẫn! Như vậy, tự do trong toán học cũng cần được đặt trên một hệ tiên đề chặt chẽ để tránh những nghịch lý tự quy chiếu.
