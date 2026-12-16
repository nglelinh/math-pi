---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "02-to-hop-dem-thcs-phan-2"
section: "Toán của Bi"
title: "Một số bài toán về tổ hợp đếm trong các kỳ thi học sinh giỏi cấp THCS (Phần II)"
author: "Ngô Văn Minh"
pages: "5–8"
lang: vi
permalink: /pi/tap7-so07-08/02-to-hop-dem-thcs-phan-2/
---

Tiếp theo Phần I, bài viết giới thiệu một loạt bài toán tổ hợp đếm chọn lọc từ các kỳ thi học sinh giỏi THCS và kỳ thi Toán – Khoa học Quốc tế (IMSO), tập trung vào kỹ năng đếm hình học, đếm có xét phép quay (đối xứng không gian) và phân loại trường hợp trên bảng ô vuông.

![Minh họa bài toán tô màu hình lập phương và đặt mảnh chữ L trên bảng 5×5](/public/pi/tap7-so07-08/figures/to-hop-dem-thcs-p2.svg)

## 1. Các bài toán đếm số tam giác

**Bài 6.1.** Cho tam giác $$ABC$$. Trên cạnh $$BC$$ lấy $$n$$ điểm phân biệt khác $$B$$ và $$C$$, nối đỉnh $$A$$ với từng điểm đó. Hỏi có bao nhiêu tam giác tạo thành?

*Lời giải.* Mỗi tam giác đều có đỉnh $$A$$ và cạnh đáy nằm trên $$BC$$, ứng với một cách chọn $$2$$ điểm phân biệt trong $$n+2$$ điểm trên đoạn $$BC$$ (gồm $$B, C$$ và $$n$$ điểm mới). Vậy số tam giác là:

$$\binom{n+2}{2} = \frac{(n+2)(n+1)}{2}.$$

**Bài 6.2.** Mở rộng bài 6.1 khi vẽ thêm $$m$$ đường thẳng song song với cạnh $$BC$$ cắt các cạnh $$AB, AC$$ (không đi qua $$A$$ và không trùng $$BC$$).

*Lời giải.* Có tất cả $$m+1$$ đoạn song song với $$BC$$ có thể làm cạnh đáy của tam giác có đỉnh $$A$$. Ứng với mỗi cạnh đáy lại có $$\binom{n+2}{2}$$ cách chọn hai cạnh bên xuất phát từ $$A$$. Do đó tổng số tam giác là:

$$(m+1)\binom{n+2}{2} = \frac{(m+1)(n+2)(n+1)}{2}.$$

**Bài 6.3.** Cho tam giác $$ABC$$. Trên cạnh $$BC$$ lấy $$m$$ điểm, trên cạnh $$AC$$ lấy $$n$$ điểm (đều khác các đỉnh). Nối $$A$$ với $$m$$ điểm trên $$BC$$ và nối $$B$$ với $$n$$ điểm trên $$AC$$. Hỏi có bao nhiêu tam giác được tạo thành?

*Lời giải.* Ta phân loại tam giác theo các đỉnh $$A, B$$:
- Tam giác có cả hai đỉnh $$A$$ và $$B$$: đỉnh thứ ba là giao điểm của một tia từ $$A$$ và một tia từ $$B$$, có $$(m+1)(n+1)$$ tam giác.
- Tam giác có đỉnh $$A$$ nhưng không có đỉnh $$B$$: hai cạnh xuất phát từ $$A$$ chọn từ $$m+2$$ tia (kể cả $$AB, AC$$), cạnh đối diện nằm trên một trong $$n$$ đoạn từ $$B$$ cắt $$AC$$ (trừ đường $$BC$$), chú ý loại bỏ các bộ không tạo thành tam giác, ta được $$(n+1)\binom{m+1}{2}$$ tam giác có một cạnh trên tia từ $$B$$ và đỉnh $$A$$.
- Tương tự, số tam giác có đỉnh $$B$$ nhưng không có đỉnh $$A$$ là $$(m+1)\binom{n+1}{2}$$.

Cộng các trường hợp rời nhau (cẩn thận không đếm trùng tam giác $$ABC$$) cho ta kết quả tổng quát:

$$(m+1)(n+1) + (n+1)\binom{m+1}{2} + (m+1)\binom{n+1}{2} = \frac{(m+1)(n+1)(m+n+2)}{2}.$$

## 2. Đếm có xét phép quay hình lập phương

**Bài 7.** Có bao nhiêu cách tô $$6$$ mặt của một hình lập phương bằng $$6$$ màu khác nhau (mỗi mặt một màu), biết rằng hai cách tô được xem là giống nhau nếu có thể xoay hình lập phương để cách này trùng với cách kia?

*Lời giải.*
- Chọn một màu cố định (chẳng hạn màu Đỏ) và xoay hình lập phương sao cho mặt màu Đỏ luôn nằm ở đáy dưới.
- Có $$5$$ cách chọn màu cho mặt đối diện (mặt trên cùng).
- Còn lại $$4$$ mặt xung quanh được tô bằng $$4$$ màu còn lại theo một vòng tròn. Nếu xoay hình lập phương quanh trục đứng đi qua tâm hai mặt đáy, mỗi cách tô $$4$$ mặt bên trùng với đúng $$4$$ vị trí quay. Vậy số cách tô $$4$$ mặt bên là $$\frac{4!}{4} = 3! = 6$$.

Theo quy tắc nhân, số cách tô màu hình lập phương là:

$$5 \times 6 = 30 \text{ (cách)}.$$

*(Cách khác: Tổng số hoán vị màu trên $$6$$ mặt cố định là $$6! = 720$$. Nhóm phép quay của hình lập phương có đúng $$6 \times 4 = 24$$ phép quay, nên số cách tô phân biệt là $$\frac{720}{24} = 30$$.)*

**Bài 8 (IMSO).** Có bao nhiêu cách vừa tô $$6$$ mặt của một hình lập phương bằng $$6$$ màu khác nhau, vừa đánh số các mặt từ $$1$$ đến $$6$$ sao cho tổng hai số trên hai mặt đối diện luôn bằng $$7$$? (Hai cách được coi là như nhau nếu phép quay hình lập phương biến cách này thành cách kia.)

*Lời giải.*
- Bước 1: Tô $$6$$ màu lên $$6$$ mặt của hình lập phương (không kể phép quay): có $$30$$ cách (theo Bài 7).
- Bước 2: Với một hình lập phương đã cố định màu ở $$6$$ mặt (lúc này các mặt đã phân biệt hoàn toàn nhau, không còn chia cho phép quay nữa), ta điền các cặp số đối diện $$\{1, 6\}, \{2, 5\}, \{3, 4\}$$ lên $$3$$ cặp mặt đối diện:
  - Có $$3! = 6$$ cách phân phối $$3$$ cặp số vào $$3$$ cặp mặt đối diện.
  - Ở mỗi cặp mặt đối diện, có $$2$$ cách đặt hai số trong cặp (ví dụ $$1$$ ở mặt này, $$6$$ ở mặt kia hoặc ngược lại). Do có $$3$$ cặp nên có $$2^3 = 8$$ cách.
  - Vậy số cách đánh số trên một hình lập phương đã cố định màu là $$6 \times 8 = 48$$ cách.

Tổng số cách thực hiện là:

$$30 \times 48 = 1440 \text{ (cách)}.$$

## 3. Đếm cấu hình trên bảng ô vuông

**Bài 9 (IMSO).** Có bao nhiêu cách đặt một mảnh ghép hình chữ L gồm $$4$$ ô vuông đơn vị (kích thước khung bao $$2 \times 3$$ hoặc $$3 \times 2$$) lên một bảng ô vuông $$5 \times 5$$ sao cho mảnh ghép nằm trọn trong bảng và trùng khít các ô lưới?

*Lời giải.*
- Xét một hình chữ nhật kích thước $$2 \times 3$$ (nằm ngang): số vị trí đặt khung $$2 \times 3$$ trên bảng $$5 \times 5$$ là $$(5 - 2 + 1)(5 - 3 + 1) = 4 \times 3 = 12$$ vị trí. Trong mỗi khung $$2 \times 3$$, có $$4$$ cách đặt mảnh chữ L khác nhau (tùy vào góc nhô ra ở 4 góc khung).
- Tương tự, có $$12$$ vị trí đặt khung $$3 \times 2$$ (thẳng đứng), mỗi khung cũng cho $$4$$ cách đặt mảnh chữ L.
- Tổng cộng có $$8$$ hướng xoay/lật của mảnh chữ L, mỗi hướng có $$12$$ vị trí đặt, nên tổng số cách đặt là:

$$8 \times 12 = 96 \text{ (cách)}.$$

**Bài 10 (IMSO).** Trên một bảng ô vuông gồm các ô cho trước (dạng bảng $$4 \times 4$$ hoặc lưới hình chữ thập/hình vuông khuyết theo đề bài), có bao nhiêu cách đặt một hình tròn và một hình tam giác vào hai ô phân biệt sao cho chúng không nằm trên cùng một hàng và không nằm trên cùng một cột?

*Lời giải.* Ta chọn ô đặt hình tròn trước, rồi đếm số ô hợp lệ (khác hàng và khác cột với ô vừa chọn) để đặt hình tam giác. Chia các ô trên bảng thành các nhóm có cùng số lượng ô chung hàng/cột, rồi áp dụng quy tắc cộng và quy tắc nhân, ta thu được tổng số cách đặt là $$108$$ cách.
