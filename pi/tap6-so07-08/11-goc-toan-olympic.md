---
layout: pi_article
issue_slug: "tap6-so07-08"
volume: 6
issue: "7-8"
year: 2022
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "42–43"
lang: vi
permalink: /pi/tap6-so07-08/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong cuộc thi Olympic toán Maclaurin năm 2021 tại Vương quốc Anh đăng trong số báo 4/2022.

**OC7.** Cho tam giác $$ABC$$ như trong hình vẽ. Một đường tròn, đi qua điểm $$C$$ và tiếp xúc với $$AB$$ tại $$B$$, cắt đường thẳng $$AC$$ tại $$P$$. Đường tròn thứ hai, đi qua điểm $$B$$ và tiếp xúc với $$AC$$ tại $$C$$, cắt đường thẳng $$AB$$ tại $$Q$$. Chứng minh rằng

$$\frac{AP}{AQ} = \left(\frac{AB}{AC}\right)^3.$$

![Hình minh họa bài OC7](/public/pi/tap6-so07-08/figures/fig-11-oc7.svg)

*Lời giải.* Ta nối $$PB$$ và $$QC$$ và khai thác tính chất: góc tạo bởi tiếp tuyến và dây cung bằng góc nội tiếp chắn cung đó. Ta nhận được

$$\angle BPC = \angle ABC = \angle QCA.$$

Như vậy các tam giác $$ACQ$$, $$ABC$$ và $$APB$$ đồng dạng vì có hai góc bằng nhau. Do đó,

$$\frac{AQ}{AC} = \frac{AC}{AB} = \frac{AB}{AP}.$$

Từ đây, ta nhận được $$AP = \frac{AB^2}{AC}$$ và $$AQ = \frac{AC^2}{AB}$$ và suy ra đẳng thức cần chứng minh.

---

**OC8.** Một dãy số nguyên $$a_1, a_2, a_3, \dots$$ được xác định bởi:

$$a_1 = k, \quad a_{n+1} = a_n + 8n$$

với mọi số nguyên $$n \ge 1$$.

Tìm tất cả các giá trị của $$k$$ sao cho mọi số hạng trong dãy đều là số chính phương.

*Lời giải.* Từ giả thiết ta có $$a_1 = k$$ và $$a_2 = k + 8$$ là các số chính phương, giả sử $$k = m^2$$. Do chênh lệch giữa 2 số chính phương $$(m+3)^2$$ và $$m^2$$ là

$$(m+3)^2 - m^2 = m^2 + 6m + 9 - m^2 = 6m + 9 > 8$$

nên $$k + 8$$ chỉ có thể bằng $$(m+1)^2$$ hoặc $$(m+2)^2$$. Tuy nhiên, nếu $$k + 8 = (m+1)^2$$ thì vô lý vì khi đó $$8 = (m+1)^2 - m^2 = 2m + 1$$ là số lẻ.

Như vậy, chỉ còn lại khả năng duy nhất là $$k + 8 = (m+2)^2$$. Ta suy ra $$8 = (m+2)^2 - m^2 = 4m + 4$$, tức là $$m = 1$$, hay $$k = 1$$.

Ta kiểm tra lại rằng $$k = 1$$ thỏa mãn đầu bài. Thật vậy, khi đó, ta dễ dàng tính được

$$a_n = 1 + 8(1 + 2 + \dots + (n - 1)) = 1 + 4n(n - 1) = (2n - 1)^2,$$

luôn là số chính phương.

Như vậy $$k = 1$$ là giá trị duy nhất thỏa mãn đầu bài.

---

**OC9.** Một con mèo và một con chuột lần lượt ở tại các ô trên cùng bên phải và dưới cùng bên trái của một bảng ô vuông kích thước $$m \times n$$, trong đó $$m, n > 1$$. Mỗi giây cả hai đều di chuyển chéo một ô (sang một trong các ô có chung đúng 1 đỉnh với ô hiện tại).

Với những cặp $$(m, n)$$ nào thì mèo và chuột có thể đồng thời đi đến cùng một ô?

![Bảng ô vuông m x n với mèo và chuột](/public/pi/tap6-so07-08/figures/fig-11-oc9-grid.svg)

*Lời giải.* Ta tô màu các ô vuông đen, trắng như bàn cờ vua.

![Tô màu bàn cờ vua đen trắng](/public/pi/tap6-so07-08/figures/fig-11-oc9-bw.svg)

Khi $$m + n$$ lẻ, ô xuất phát của mèo và chuột có màu khác nhau. Do đó, tại bất kỳ thời điểm nào, mèo và chuột luôn ở những ô khác màu và chúng không thể đến cùng một ô.

Khi $$m + n$$ chẵn, ta tô màu xanh, đỏ luân phiên những ô trên đường đi của mèo và chuột như trên hình vẽ.

Trước tiên ta xét trường hợp cả $$m$$ và $$n$$ đều chẵn.

![Trường hợp m và n đều chẵn](/public/pi/tap6-so07-08/figures/fig-11-oc9-rb1.svg)

Như vậy, ban đầu chuột ở ô đỏ, mèo ở ô xanh và mỗi bước chúng đều di chuyển đến những ô khác màu với ô hiện tại. Do đó mèo và chuột luôn ở những ô khác màu và không bao giờ có thể đến cùng một ô.

Còn lại trường hợp cả $$m$$ và $$n$$ đều lẻ. Có cách như sau để mèo và chuột đến được cùng một ô: chuột chỉ đi tới, lui giữa ô đỏ (đánh số 1) và ô xanh (đánh số 2) ở góc như trong hình bên dưới, còn mèo tiến dần về phía chuột.

![Trường hợp m và n đều lẻ](/public/pi/tap6-so07-08/figures/fig-11-oc9-rb2.svg)

Chú ý rằng, ban đầu mèo và chuột xuất phát từ các ô cùng màu nên tại mọi thời điểm chúng luôn ở những ô cùng màu. Do đó khi mèo đi đến ô xanh số 2 thì chuột cũng phải ở một ô xanh, tức là chuột cũng ở chính ô này.

Như vậy mèo và chuột có thể đến được cùng một ô khi và chỉ khi cả $$m$$ và $$n$$ đều lẻ.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học trẻ của Ba Lan năm 2022. Các bài toán này phù hợp với trình độ học sinh khối lớp 6 – 8.

**OC16.** Trong lớp của Marek có 17 học sinh và tất cả đều làm một bài kiểm tra. Biết rằng điểm của Marek cao hơn 17 điểm so với điểm trung bình của các học sinh còn lại trong lớp. Hỏi điểm của Marek cao hơn điểm trung bình của cả lớp là bao nhiêu?

**OC17.** Giả sử mỗi ô vuông trong bảng dưới đây được điền một số nguyên dương từ 1 đến 17 sao cho:

- Các số được điền đôi một phân biệt;
- Tổng của các số trong mỗi cột đều bằng nhau và tổng các số ở hàng trên cùng gấp đôi tổng các số ở hàng dưới cùng.

Hỏi trong các số từ 1 đến 17, số nào không được điền vào bảng? Vì sao?

![Bảng 2x8 cho bài OC17](/public/pi/tap6-so07-08/figures/fig-11-oc17-grid.svg)

**OC18.** Các điểm $$K, L, M$$ lần lượt nằm trên các cạnh $$BC, CA, AB$$ của tam giác đều $$ABC$$ và thỏa mãn các điều kiện sau:

$$KM = LM, \quad \angle KML = 90^\circ \quad \text{và} \quad AM = BK.$$

Chứng minh rằng $$\angle CKL = 90^\circ$$.
