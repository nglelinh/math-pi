---
layout: pi_article
issue_slug: "tap2-so08"
volume: 2
issue: 8
year: 2018
slug: "domino-va-triomino-tiep-theo"
section: "Toán của Bi"
title: "Domino và Triomino (tiếp theo)"
author: "Đào Thị Thu Hà"
pages: "56-58"
lang: vi
permalink: /pi/tap2-so08/domino-va-triomino-tiep-theo/
---

Tiếp nối phần trước (*Tạp chí Pi* tập 2, số tháng 7.2018, trang 57–59), bài viết giải đáp câu hỏi về nước đi hợp lệ của hai quân **triomino**:

![Hình 1, 2, 3: Ba cách ghép hai quân triomino không hợp lệ](/public/pi/tap2-so08/figures/triomino-h1-3.svg)

Cả ba cách ghép ở Hình 1, 2, 3 đều **không hợp lệ**:
- **Hình 1**: hai số ở hai góc tại hai đỉnh chạm nhau không bằng nhau (1 khác 4).
- **Hình 2**: không có hai đỉnh nào chạm nhau.
- **Hình 3**: không có hai cạnh nào chạm nhau.

Ta kí hiệu $$(a, b, c)$$ là quân triomino có ba số ở ba góc là $$a, b, c$$ (ví dụ Hình 4 là quân $$(0, 1, 4)$$):

![Hình 4: Quân triomino (0, 1, 4)](/public/pi/tap2-so08/figures/triomino-h4.svg)

## Câu hỏi và luật tính điểm Triomino

- **Câu hỏi 3:** *Trên bàn chơi Triomino, có thể có bao nhiêu vị trí để đặt quân triomino tiếp theo?* (A) 1, (B) 2, (C) 3, (D) 4, (E) Có thể có rất nhiều.
- **Câu hỏi 4:** *Có thể có nhiều nhất bao nhiêu quân triomino chung đỉnh?* (A) 2, (B) 3, (C) 4, (D) 5, (E) 6.

Sau mỗi nước đi hợp lệ với quân $$(a, b, c)$$, người chơi được cộng $$a + b + c$$ điểm (ví dụ đặt quân $$(1, 3, 4)$$ được $$1 + 3 + 4 = 8$$ điểm). Ngoài ra còn có **điểm thưởng đặc biệt**:
- Tạo thêm **3 cặp đỉnh** chạm nhau có số bằng nhau: thưởng thêm **40 điểm** (ví dụ đặt $$(3, 5, 5)$$ vào Hình 7 để được Hình 8 nhận $$(3+5+5)+40 = 53$$ điểm).

![Hình 8: Đặt quân (3, 5, 5) tạo 3 cặp đỉnh khớp nhau](/public/pi/tap2-so08/figures/triomino-h8.svg)

- Tạo thêm **một bộ sáu quân** triomino chung đỉnh: thưởng thêm **50 điểm** (ví dụ đặt $$(4, 5, 3)$$ nhận $$(4+5+3)+50 = 62$$ điểm).
- Tạo thêm **hai bộ sáu quân** triomino chung đỉnh: thưởng thêm **60 điểm** (ví dụ nhận $$(4+5+3)+60 = 72$$ điểm).

**Câu hỏi 5:** *Em có thể đặt thêm hay không một quân triomino vào “trận đồ” ở Hình 13 dưới đây để có được một bộ sáu quân triomino chung đỉnh?*

![Hình 13: Thử thách ghép bộ sáu quân triomino chung đỉnh](/public/pi/tap2-so08/figures/triomino-h13.svg)

*(Còn tiếp)*
