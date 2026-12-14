---
layout: pi_article
issue_slug: "tap3-so08"
volume: 3
issue: 8
year: 2019
slug: "hinh-hoc-tinh-va-dong"
section: "Diễn đàn Dạy và Học Toán"
title: "Hình học tĩnh và động"
author: "Lê Bá Khánh Trình"
pages: "1-8"
lang: vi
permalink: /pi/tap3-so08/hinh-hoc-tinh-va-dong/
---

*Tác giả: Lê Bá Khánh Trình (Đại học KHTN Tp. HCM)*

---

## 1. Hình học tĩnh hay động

Khi tiếp cận hình học sơ cấp, bên cạnh góc nhìn giải toán quen thuộc (xem xét, phân loại, tìm mối liên hệ với các bài toán đã biết), còn có góc nhìn của người tìm tòi, sáng tác các bài toán mới. Theo tác giả, ngay cả trong những bài toán “tĩnh” (điểm, đường thẳng, đường tròn đều cố định), tư duy hình học vẫn luôn cần sự **vận động** — quan sát các yếu tố như đang biến động, tương tác để nắm bắt trọn vẹn bản chất hình học.

---

## 2. Động trong biến hình

Phép biến hình (đặc biệt là phép quay và phép vị tự quay) là công cụ hàng đầu để tạo nên sự vận động đó. Dưới đây là những mệnh đề nền tảng giúp học sinh vận dụng hiệu quả phép quay:

### 2.1. Sự tồn tại của phép quay

**Mệnh đề 1.** *Cho hai đoạn thẳng $$AB$$ và $$A'B'$$ sao cho $$AB = A'B'$$ và $$\overrightarrow{AB} \ne \overrightarrow{A'B'}$$. Lúc đó, tồn tại duy nhất một phép quay $$R$$ biến tương ứng $$AB$$ thành $$A'B'$$.*

**Mệnh đề 2 (Mệnh đề 1 bổ sung).** *Phép quay $$R$$ có góc quay $$\alpha = (\overrightarrow{AB}, \overrightarrow{A'B'})$$ và tâm $$O$$ đồng thời nằm trên các trung trực của $$AA', BB'$$ cũng như các cung tròn (đơn) chứa các điểm nhìn các đoạn $$AA', BB'$$ dưới một góc có hướng bằng $$\alpha$$.*

**Mệnh đề 3.** *Giữ nguyên các giả thiết như trong các mệnh đề 1 và 2:*
1. *Giả sử các đường thẳng $$AB$$ và $$A'B'$$ cắt nhau tại điểm $$P$$. Khi đó, các tứ giác $$AA'OP$$ và $$BB'OP$$ nội tiếp.*
2. *Giả sử các đường thẳng $$AA'$$ và $$BB'$$ cắt nhau tại điểm $$Q$$. Khi đó, các tứ giác $$ABQO$$ và $$A'B'QO$$ nội tiếp.*

![Minh họa Mệnh đề 1, 2, 3 về phép quay](/public/pi/tap3-so08/figures/hinh-hoc-tinh-dong-menh-de-1.svg)

**Ví dụ 1.** *Cho tam giác $$ABC$$ cân tại $$A$$. Trên cạnh $$AB$$ và $$AC$$ lần lượt lấy các điểm $$M, N$$ sao cho $$AM = CN$$. Chứng minh đường tròn ngoại tiếp tam giác $$AMN$$ luôn đi qua một điểm cố định khác $$A$$.*

![Minh họa Ví dụ 1](/public/pi/tap3-so08/figures/hinh-hoc-tinh-dong-vi-du-1.svg)

*Lời giải.* Xét phép quay $$R$$ biến đoạn thẳng $$AM$$ tương ứng thành đoạn thẳng $$CN$$. Theo Mệnh đề 2, tâm quay $$O$$ là giao điểm của trung trực $$AC$$ và cung tròn quỹ tích các điểm $$K$$ sao cho $$(\overrightarrow{KA}, \overrightarrow{KC}) = (\overrightarrow{AM}, \overrightarrow{CN})$$, nên tâm quay $$O$$ cố định. Do $$AM$$ và $$CN$$ cắt nhau tại $$A$$ nên theo Mệnh đề 3, tứ giác $$MNAO$$ nội tiếp. Vậy đường tròn ngoại tiếp tam giác $$AMN$$ luôn đi qua điểm $$O$$ cố định.

**Ví dụ 2.** *Trên hai tia $$Ox$$ và $$Oy$$ của góc $$Oxy$$, cho hai điểm $$A, B$$. Gọi $$M, N$$ là hai điểm thay đổi trên $$Ox, Oy$$ sao cho $$AM = BN$$ ($$M$$ khác phía $$O$$ đối với điểm $$A$$, còn $$N$$ cùng phía $$O$$ đối với điểm $$B$$). Chứng minh rằng đường tròn ngoại tiếp tam giác $$OMN$$ luôn đi qua một điểm cố định khác $$O$$.*

**Bài toán 1.** *Cho tứ giác $$ABCD$$ có $$AB = CD$$ và các điểm $$M, N$$ trên $$AB, CD$$ sao cho $$AM = DN$$. Giả sử đường thẳng $$MN$$ cắt $$AD$$ và $$BC$$ lần lượt tại $$P, Q$$. Chứng minh rằng tồn tại một điểm $$O$$ có cùng phương tích với tất cả bốn đường tròn ngoại tiếp các tam giác $$PAM, PDN, QBM, QCN$$.*

*Lời giải.* Gọi $$O$$ là tâm của phép quay $$R$$ biến $$AB$$ tương ứng thành $$DC$$ và $$M$$ thành $$N$$. Theo Mệnh đề 3 (tính chất 2), các tứ giác $$AMOP, DNOP, BMOQ, CNOQ$$ đều nội tiếp. Vậy $$O$$ nằm trên bốn đường tròn ngoại tiếp các tam giác $$PAM, PDN, QBM, QCN$$ nên $$O$$ có cùng phương tích đối với các đường tròn này.

### 2.2. Tích của hai phép quay

**Mệnh đề 4.** *Cho hai phép quay $$R(O_1; \alpha_1)$$, $$R(O_2; \alpha_2)$$. Nếu $$\alpha_1 + \alpha_2 \ne 2k\pi$$ thì tích $$R = R_2 \circ R_1$$ cũng là một phép quay với góc quay $$\alpha = \alpha_1 + \alpha_2$$. Tâm $$O$$ của phép quay này được xác định từ điều kiện:*

$$(\overrightarrow{O_1O}, \overrightarrow{O_1O_2}) = \frac{\alpha_1}{2} \quad \text{và} \quad (\overrightarrow{O_2O_1}, \overrightarrow{O_2O}) = \frac{\alpha_2}{2}.$$

**Ví dụ 3.** *Bên ngoài tam giác $$ABC$$ và trên các cạnh dựng các tam giác $$BCA_1, CAB_1, ABC_1$$ cân lần lượt tại $$A_1, B_1, C_1$$ với $$\angle BA_1C = 160^\circ$$ và $$\angle CB_1A = \angle AC_1B = 100^\circ$$. Tính góc $$\angle B_1A_1C_1$$.*

*Lời giải.* Nhận xét rằng $$R(A_1; -160^\circ) = R(B_1; 100^\circ) \circ R(C_1; 100^\circ)$$. Theo tính chất tâm của tích hai phép quay thì $$\angle B_1A_1C_1 = 80^\circ$$.

**Bài toán 2.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$ có $$B, C$$ cố định, còn $$A$$ thay đổi trên $$(O)$$. Bên ngoài tam giác, trên các cạnh $$AB, AC$$ dựng các tam giác $$ABC_1, ACB_1$$ lần lượt cân tại $$C_1, B_1$$ với $$\angle AC_1B = \angle AB_1C = 100^\circ$$. Chứng minh rằng trung trực của $$B_1C_1$$ luôn đi qua một điểm cố định.* (Điểm cố định chính là điểm $$A_1$$ ở Ví dụ 3 đã được “giấu” đi.)

### 2.3. Về các phép dời hình khác

Phân loại các phép dời hình thành *thuận* (bảo toàn định hướng) và *nghịch* (thay đổi định hướng):

- **Mệnh đề 5.** *Một phép dời hình thuận chỉ có thể là một phép tịnh tiến hoặc một phép quay.*
- **Mệnh đề 6.** *Một phép dời hình nghịch có thể được biểu diễn như là tích một phép tịnh tiến với một phép đối xứng trục (phép đối xứng trượt).*

---

## 3. Động trong mô hình

Bằng cách vận dụng **phép biến đổi đối song** (hai đường thẳng $$d_1, d_2$$ gọi là đối song trong góc $$Oxy$$ nếu ảnh $$d'_1$$ của $$d_1$$ qua phép đối xứng qua phân giác trong của góc $$Oxy$$ cùng phương với $$d_2$$; tức với $$A, C \in Ox$$ và $$B, D \in Oy$$, $$AB$$ đối song với $$CD$$ khi và chỉ khi tứ giác $$ACBD$$ nội tiếp), ta có thể chuyển hóa các mô hình quen thuộc thành những bài toán mới.

![Điều kiện đối song và tứ giác nội tiếp](/public/pi/tap3-so08/figures/hinh-hoc-tinh-dong-doi-song.svg)

**Ví dụ 4.** *Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Ký hiệu $$N$$ là giao điểm của các tiếp tuyến tại $$B$$ và $$C$$ của $$(O)$$. Lúc đó, $$AN$$ đối xứng với trung tuyến $$AM$$ qua phân giác trong góc $$A$$ (hay $$AN$$ đối song với $$AM$$).*

Từ mô hình này, bằng phép biến đổi đối song qua đường tròn đi qua $$B, C$$ cắt $$AB, AC$$ tại $$C', B'$$, ta thu được **Bài toán 3** và dạng tổng quát hơn là **Bài toán 4**:

**Bài toán 4.** *Cho hai đường tròn $$(O)$$ và $$(O')$$ cắt nhau tại hai điểm $$B, C$$ và $$A$$ là một điểm thay đổi trên $$(O)$$. Các đường thẳng $$AB, AC$$ cắt đường tròn $$(O')$$ lần lượt tại $$C', B'$$. Gọi $$M'$$ là trung điểm $$B'C'$$. Chứng minh rằng $$AM'$$ luôn đi qua một điểm cố định* (chính là giao điểm $$N$$ của hai tiếp tuyến của $$(O)$$ tại $$B$$ và $$C$$).

---

## 4. Lời kết (Bài toán số 2 IMO 2007 tại Việt Nam)

**Bài toán 5 (IMO 2007, Bài 2).** *Cho năm điểm $$A, B, C, D, E$$ sao cho $$ABCD$$ là hình bình hành và $$BCED$$ nội tiếp. Cho $$\ell$$ là một đường thẳng đi qua $$A$$, cắt cạnh $$BC$$ và đường thẳng $$DC$$ tương ứng tại $$F$$ và $$G$$. Giả sử $$EF = EG = EC$$. Chứng minh rằng $$\ell$$ là phân giác góc $$DAB$$.*

![Minh họa hai cách giải Bài toán 2 IMO 2007](/public/pi/tap3-so08/figures/hinh-hoc-tinh-dong-imo-2007.svg)

- **Cách giải 1 (Mô hình đường thẳng Simson):** Hạ $$EI, EJ$$ vuông góc với $$CF, CG$$; $$I, J$$ là trung điểm $$FC, GC$$ nên $$IJ \parallel \ell$$ đi qua trung điểm $$K$$ của $$AC$$ (cũng là trung điểm $$BD$$). Do $$EBDG$$ nội tiếp nên $$IJ$$ là đường thẳng Simson của $$E$$ đối với $$\triangle BDC$$, suy ra $$EK \perp BD$$, nên $$\triangle EBD$$ cân tại $$E$$ và $$\triangle CFG$$ cân tại $$C$$.
- **Cách giải 2 (Phép biến hình):** Xét phép vị tự quay $$S$$ biến đoạn $$BC$$ thành đoạn $$DG$$. Do $$\frac{FB}{FC} = \frac{CD}{CA}$$ nên $$S$$ biến $$F$$ thành $$C$$, biến trung điểm $$I$$ của $$FC$$ thành trung điểm $$J$$ của $$CG$$. Tâm $$O$$ của $$S$$ thuộc hai đường tròn ngoại tiếp $$\triangle CBD$$ và $$\triangle CIJ$$ nên $$O \equiv E$$. Suy ra $$\triangle EBD \sim \triangle EIJ$$, nên $$\triangle EBD$$ cân tại $$E$$.
