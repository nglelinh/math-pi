---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "cac-nha-chan-nuoi-vui-tinh"
section: "Toán của Bi"
title: "Các nhà chăn nuôi vui tính"
author: "Gia Dương"
pages: "24"
lang: vi
permalink: /pi/tap8-so01-02/cac-nha-chan-nuoi-vui-tinh/
---

*Gia Dương*

Xuân Phong cải trang thành một nhà buôn để điều tra về tình hình tài chính có nhiều biểu hiện nghi vấn của một Hiệp hội các nhà chăn nuôi gia súc. Thám tử được mời đến dự buổi liên hoan cuối năm của Hiệp hội, được tổ chức tại một Tửu quán danh tiếng tại chân núi ngoại thành, xung quanh bao bọc bởi một rừng thông xanh tươi và đồng cỏ bát ngát mịn như nhung.

Tửu quán được trang trí bởi vô vàn ngọn nến sáng trưng với mùi thức ăn thơm nức lan tỏa, có $$25$$ người đến từ hai Trang trại khác nhau là *Cừu Béo* và *Bò Mập* đang ngồi xung quanh một chiếc bàn tròn to và rộng. Xuân Phong chọn cho mình một chỗ ngồi xa bàn tròn để tiện quan sát. Thám tử cũng biết rằng người của Trang trại Cừu Béo luôn nói thật, còn những người của Trang trại Bò Mập lại luôn nói dối. Đến giờ nâng cốc cạn ly, mỗi người trong số $$25$$ người bọn họ đều lần lượt hồ hởi đứng dậy và tuyên bố một câu giống nhau như sau:

> "Hai người ngồi bên cạnh tôi đây đều đến từ cùng một trang trại."

Xuân Phong thầm nghĩ: "Không thể thế được!" Hóa ra, trong số họ có *hai người* ở trang trại Bò Mập, do vui quá nên nhầm lẫn và đã vô tình nói thật. "Thế chứ!" Xuân Phong phấn khích: "Giờ thì mình biết bao nhiêu người đến từ trang trại hay nói dối rồi!"

Vậy trong buổi liên hoan đó có bao nhiêu người đến từ trang trại Bò Mập nhỉ? Em hãy cùng thám tử lập luận để tìm ra câu trả lời nhé.

---

## Lời giải, Đáp án *(trích trang 15)*

Ta nhận xét rằng không có hai người nào cùng đến từ trang trại Cừu Béo (viết tắt là $$C$$) lại ngồi cạnh nhau, có nghĩa là bên cạnh mỗi người Cừu Béo luôn phải có hai người Bò Mập (viết tắt là $$B$$). Thật vậy, xét một chuỗi những người Cừu Béo ngồi cạnh nhau, vây xung quanh bởi những người Bò Mập: người Cừu Béo ngồi ở rìa ngoài cùng sẽ có hai người ngồi cạnh gồm một $$C$$ và một $$B$$ — điều này không thể xảy ra vì người Cừu Béo luôn nói thật. Như vậy không có hai người $$C$$ ngồi cạnh nhau, và bên cạnh mỗi người $$C$$ đều là hai người $$B$$.

Gọi những người Bò Mập không bị nhầm lẫn là *Bò Mập chân chính*. Theo điều kiện, hai người ngồi cạnh mỗi người Bò Mập chân chính phải đến từ các trang trại khác nhau (một $$C$$ và một $$B$$). Điều này có nghĩa là chuỗi

$$\text{BCBBCB}\dots\text{BCB}$$

sẽ lặp đi lặp lại cho đến khi gặp một người *Bò Mập không chân chính*. Nếu trước người Bò Mập không chân chính này (theo chiều kim đồng hồ) có một người $$C$$, thì sau anh ta cũng phải là một người $$C$$; còn nếu trước anh ta là một người $$B$$, thì sau anh ta cũng là một người $$B$$. Suy ra cách xếp chỗ có chứa những người Bò Mập không chân chính nhận được từ chuỗi $$\text{BCBBCB}\dots\text{BCB}$$ bằng cách:
- Hoặc chèn thêm một người Bò Mập không chân chính vào giữa hai người $$B$$ (khiến số dư khi chia cho $$3$$ của tổng số người tăng thêm $$1$$);
- Hoặc cho một người Bò Mập chân chính đứng dậy rời bàn — khi đó người $$B$$ ngồi cạnh anh ta trở thành Bò Mập không chân chính (khiến số dư khi chia cho $$3$$ của tổng số người giảm đi $$1$$).

Vì trong cách xếp chuẩn $$\text{BCBBCB}\dots\text{BCB}$$ tổng số người chia hết cho $$3$$, còn $$25 \equiv 1 \pmod{3}$$, với đúng $$2$$ người Bò Mập không chân chính ta phải thực hiện hai lần cách thứ hai: bỏ đi $$2$$ người Bò Mập trong cách xếp gồm $$27$$ ghế theo quy luật chuẩn.

Do đó, số người đến từ trang trại Bò Mập bằng

$$\frac{2}{3} \cdot 27 - 2 = 16.$$

**Đáp số:** Quanh bàn có $$16$$ người đến từ trang trại Bò Mập.
