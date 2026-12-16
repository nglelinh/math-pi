---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "04-tim-ra-nguoi-dac-biet"
section: "Toán của Bi"
title: "Tìm ra người đặc biệt"
author: "Gia Dương"
pages: "16, 12, 64"
lang: vi
permalink: /pi/tap7-so12/04-tim-ra-nguoi-dac-biet/
---

## Đề bài

Thám tử Xuân Phong cải trang thành nhà báo tham dự một buổi họp gồm $$n$$ nhân viên chủ chốt của một công ty nước giải khát vừa bị rò rỉ công thức pha chế. Trong số $$n$$ người này có duy nhất một nhân viên đặc biệt mang bí danh **$$Z$$**: **$$Z$$ biết toàn bộ $$n - 1$$ nhân viên còn lại, nhưng không một ai trong số $$n - 1$$ người kia biết $$Z$$**.

Mỗi lần, Xuân Phong có thể hỏi một người $$A$$ bất kỳ câu hỏi: *"Anh có biết $$B$$ không?"* ($$A \neq B$$). Tất cả các nhân viên đều nói thật.

a) Hỏi Xuân Phong có thể xác định được ai là $$Z$$ sau khi đưa ra ít hơn $$n$$ câu hỏi được không?  
b) Tìm số câu hỏi ít nhất đủ để Xuân Phong luôn tìm được nhân viên $$Z$$. Chứng minh rằng không thể hỏi ít hơn số câu hỏi như vậy.

---

## Lời giải *(tr. 12 & tr. 64)*

**Đáp số:** Số câu hỏi ít nhất là **$$n - 1$$** câu hỏi.

### a) Chỉ ra cách tìm $$Z$$ trong đúng $$n - 1$$ câu hỏi (ít hơn $$n$$ câu)
Mỗi lần, Xuân Phong chọn hai người chưa bị loại $$A$$ và $$B$$ rồi hỏi $$A$$: *"Anh có biết $$B$$ không?"*
- Nếu $$A$$ trả lời **"Có"**: vì không ai biết $$Z$$ nên **$$B$$ chắc chắn không phải là $$Z$$** (loại $$B$$).
- Nếu $$A$$ trả lời **"Không"**: vì $$Z$$ biết tất cả mọi người nên **$$A$$ chắc chắn không phải là $$Z$$** (loại $$A$$).

Như vậy, sau mỗi câu hỏi, đúng $$1$$ người bị loại khỏi danh sách ứng viên. Sau đúng $$n - 1$$ câu hỏi, ta loại đi $$n - 1$$ người, và **người duy nhất còn lại chắc chắn là $$Z$$**!

### b) Chứng minh không thể hỏi ít hơn $$n - 1$$ câu hỏi
Giả sử Xuân Phong chỉ hỏi tối đa $$n - 2$$ câu hỏi. Mỗi khi hỏi $$A$$ có biết $$B$$ không:
- Nếu câu trả lời là **"Có"**, ta đánh dấu $$B$$ ($$B \neq Z$$).
- Nếu câu trả lời là **"Không"**, ta đánh dấu $$A$$ ($$A \neq Z$$).

Mỗi câu hỏi chỉ đánh dấu tối đa $$1$$ người. Sau tối đa $$n - 2$$ câu hỏi, số người được đánh dấu nhiều nhất là $$n - 2$$, nên còn lại **ít nhất $$2$$ người chưa bị đánh dấu**.

Lấy bất kỳ người $$X$$ nào trong số các người chưa bị đánh dấu đó. Ta luôn có thể xây dựng lại quan hệ quen biết cho toàn công ty sao cho:
- Tất cả các câu trả lời đã nhận trước đó vẫn giữ nguyên (không mâu thuẫn vì chưa từng có câu trả lời nào cho thấy ai biết $$X$$ hay $$X$$ không biết ai);
- $$X$$ biết tất cả $$n - 1$$ người còn lại, còn mọi cặp quan hệ chưa hỏi khác đều coi là không biết nhau.

Khi đó $$X$$ hoàn toàn thỏa mãn vai trò của nhân viên $$Z$$. Vì có ít nhất $$2$$ người chưa bị đánh dấu đều có thể đóng vai $$Z$$, nên với ít hơn $$n - 1$$ câu hỏi Xuân Phong không thể khẳng định chắc chắn ai là $$Z$$. $$\blacksquare$$
