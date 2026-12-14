---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "tat-ca-cac-con-bo-trong-mot-dan-bo-deu-beo-nhu-nhau"
section: "Quán Toán"
title: "Tất cả các con bò trong một đàn bò đều béo như nhau"
author: "Phùng Hồ Hải"
pages: "47-48"
lang: vi
permalink: /pi/tap3-so04/tat-ca-cac-con-bo-trong-mot-dan-bo-deu-beo-nhu-nhau/
---

*Tác giả: Phùng Hồ Hải (Viện Toán học Việt Nam)*

---

Bài viết trình bày một ngụy biện nổi tiếng nhằm minh họa tầm quan trọng của việc kiểm tra chặt chẽ các điều kiện khi áp dụng phương pháp **Quy nạp Toán học**.

## Nhắc lại phương pháp Quy nạp Toán học

Khi một mệnh đề phụ thuộc vào tham số tự nhiên $$n \in \{1, 2, 3, \dots\}$$, phép chứng minh quy nạp gồm hai bước:

- **Bước 1 (bước xuất phát):** Kiểm tra khẳng định đúng khi $$n = 1$$.
- **Bước 2 (bước quy nạp):** Giả sử khẳng định đã đúng với các giá trị $$1, 2, \dots, n$$, ta chứng minh khẳng định cũng đúng với $$n + 1$$.

## Ngụy biện “mọi con bò đều béo như nhau”

**Khẳng định:** *Tất cả mọi con bò trong một đàn bò đều béo như nhau.*

**Chứng minh (có lỗi ngụy biện):** Ta chứng minh bằng quy nạp rằng trong một tập hợp bất kỳ gồm $$n$$ con bò, tất cả chúng đều béo như nhau.

- **Bước 1 ($$n = 1$$):** Hiển nhiên, vì trong tập hợp gồm chỉ một con bò thì “tất cả chúng đều béo như nhau”.
- **Bước 2:** Giả sử khẳng định đã đúng tới $$n$$, ta xét một tập hợp gồm $$n + 1$$ con bò xếp thành một hàng dọc. Theo giả thiết quy nạp, $$n$$ con bò đầu tiên béo như nhau; cũng theo giả thiết quy nạp, $$n$$ con bò cuối cùng béo như nhau. Do đó, tất cả $$n + 1$$ con bò đều béo như nhau!

**Lời Chủ quán & Câu hỏi dành cho bạn:** Ai cũng biết trong thực tế mọi con bò không thể béo như nhau — đây là một câu chuyện vui nhưng cũng là lời “cảnh giác” về việc vận dụng quy nạp toán học. Hãy chỉ ra điều ngụy biện logic trong chứng minh trên!

*(Gợi ý suy ngẫm: Bước chuyển từ $$n = 1$$ sang $$n + 1 = 2$$ có phần giao giữa “$$n$$ con bò đầu tiên” và “$$n$$ con bò cuối cùng” hay không?)*
