---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "10-goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic (OC49–OC51 & OC58–OC60)"
author: "Ban biên tập"
pages: "42–43"
lang: vi
permalink: /pi/tap7-so12/10-goc-toan-olympic/
---

## Phần I: Lời giải Kỳ thi Toán Durer lần thứ XVI (Hungary) — Số 9/2023

### OC49
**Đề bài.** Cho $$\triangle ABC$$ cân tại $$A$$ có cạnh đáy $$BC = 1\text{ cm}$$, cạnh bên $$AB = AC = 2\text{ cm}$$. Gọi $$F, G$$ lần lượt là trung điểm của $$AB, AC$$ và $$(k)$$ là đường tròn tiếp xúc với $$AB, AC$$ tại $$F, G$$. Chứng minh giao điểm $$I$$ của $$CF$$ và $$BG$$ thuộc đường tròn $$(k)$$.

![Minh họa bài OC49: Trọng tâm I nằm trên đường tròn (k)](/public/pi/tap7-so12/figures/goc-olympic-oc49.svg)

*Lời giải.* Gọi $$H$$ là trung điểm $$BC$$. Khi đó $$I$$ là trọng tâm $$\triangle ABC$$ nên $$A, I, H$$ thẳng hàng và $$AH \perp BC$$. Tâm $$O$$ của $$(k)$$ nằm trên phân giác góc $$A$$ tức nằm trên $$AH$$.

Vì $$CG = \frac{1}{2} AC = 1 = BC$$ nên $$\triangle BCG$$ cân tại $$C$$. Đặt $$\angle CGB = \angle CBG = \alpha$$. Do $$(k)$$ tiếp xúc với $$AC$$ tại $$G$$ nên $$OG \perp CG \implies \angle OGI = 90^\circ - \alpha$$. Mặt khác:

$$\angle OIG = \angle BIH = 90^\circ - \angle CBG = 90^\circ - \alpha.$$

Suy ra $$\angle OGI = \angle OIG \implies OG = OI$$, tức là $$I \in (k)$$. $$\blacksquare$$

---

### OC50
**Đề bài.** Trên bảng có sẵn hai số $$3$$ và $$24$$. Mỗi bước, từ hai số $$k, n$$ trên bảng (không nhất thiết khác nhau), Andris có thể viết thêm số $$kn + k + n$$. Hỏi Andris có thể viết được các số sau không: a) $$9999999$$; b) $$99999999$$; c) $$48999999$$?

*Lời giải.* Nhận thấy $$kn + k + n + 1 = (k + 1)(n + 1)$$. Hai số ban đầu là $$3 = 2^2 - 1$$ và $$24 = 5^2 - 1$$ đều có dạng $$m^2 - 1$$ và $$m$$ chỉ có ước nguyên tố $$2$$ hoặc $$5$$. Tính chất này bảo toàn sau mọi bước vì $$(m^2 - 1)(n^2 - 1) + (m^2 - 1) + (n^2 - 1) = (mn)^2 - 1$$.

- **a) Không thể:** $$9999999 + 1 = 10^7$$ không phải số chính phương.
- **b) Có thể:** $$3 \cdot 24 + 3 + 24 = 99$$; tiếp $$99 \cdot 99 + 99 + 99 = 9999$$; cuối cùng $$9999 \cdot 9999 + 9999 + 9999 = 99999999$$.
- **c) Không thể:** $$48999999 + 1 = 49\,000\,000$$ chia hết cho $$7$$ (khác $$2$$ và $$5$$).

---

### OC51
**Đề bài.** Hai người luân phiên điền một trong các số $$1, 2, 3$$ vào bảng $$3 \times 3$$ sao cho mỗi hàng và mỗi cột không có hai số giống nhau. Nếu điền kín cả $$9$$ ô thì người đi trước thắng; nếu trước đó bị bế tắc thì người đi sau thắng. Ai có chiến lược thắng?

*Lời giải.* **Người đi trước luôn thắng.** Gọi *bộ ba chiến thắng* là bộ $$3$$ ô ở $$3$$ hàng và $$3$$ cột đôi một khác nhau chứa $$3$$ số phân biệt $$1, 2, 3$$ (khi đã có bộ ba này, mọi ô trống còn lại đều có duy nhất một cách điền hợp lệ nên bảng chắc chắn điền kín).
- Nước 1: Người đi trước điền $$1$$ vào ô trung tâm.
- Nếu người đi sau điền $$2$$ hoặc $$3$$ vào một ô góc, người đi trước lập tức điền số còn lại vào ô phù hợp để hoàn tất bộ ba chiến thắng.
- Nếu người đi sau điền $$1$$ vào ô góc, người đi trước điền tiếp $$1$$ vào góc đối diện (tạo đường chéo toàn số $$1$$); từ đó sau bất kỳ nước đi nào của đối thủ, người đi trước luôn tạo được bộ ba chiến thắng.
- Nếu người đi sau điền vào ô cạnh (không phải góc), người đi trước hoàn thành một hàng/cột gồm đủ $$1, 2, 3$$ rồi ở nước tiếp theo luôn tạo được bộ ba chiến thắng.

---

## Phần II: Đề ra kỳ này — Olympic Toán học Quốc gia Israel năm 2023

**OC58.** Có $$2000$$ người ngồi quanh một chiếc bàn tròn. Mỗi người là người thật thà (luôn nói thật) hoặc kẻ dối trá (luôn nói dối). Biết rằng mỗi người đều nói: *"Ít nhất hai trong số ba người ngồi ngay sát bên phải của tôi là những kẻ dối trá."* Hỏi có bao nhiêu người thật thà ngồi quanh bàn?

**OC59.** Biết rằng các số nguyên không âm $$x, y$$ thỏa mãn

$$\sqrt{x} + \sqrt{x + 60} = \sqrt{y}.$$

Tìm giá trị lớn nhất có thể của $$x$$.

**OC60.** Liệu có tồn tại một tập hợp $$S$$ gồm $$5783$$ số thực phân biệt thỏa mãn điều kiện sau hay không: với mọi $$a, b \in S$$ (không nhất thiết phân biệt), đều tồn tại hai số $$c \neq d$$ thuộc $$S$$ sao cho $$a \times b = c + d$$?
