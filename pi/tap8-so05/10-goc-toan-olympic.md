---
layout: pi_article
issue_slug: "tap8-so05"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
author: "Ban biên tập"
pages: "38–39"
lang: vi
permalink: /pi/tap8-so05/goc-toan-olympic/
---

## Lời giải các bài toán Olympic Toán học Zhautykov 2023 (đăng số 1–2/2024)

### OC61
Có một bộ bài gồm $$1001$$ quân bài với các số $$1, 2, \dots, 1001$$ được viết trên một mặt của những quân bài đó bằng bút xanh, mỗi quân một số. Ta sắp xếp các quân bài thành một vòng tròn, với những số màu xanh ở mặt bên dưới, theo thứ tự bất kỳ. Sau đó, với mỗi quân bài $$C$$, ta đếm số $$f(C)$$ những quân bài có số màu xanh lớn hơn số màu xanh của $$C$$ trong số $$500$$ quân bài xếp ngay sau nó theo chiều kim đồng hồ. Ta viết số $$f(C)$$ ở mặt trên của $$C$$ bằng bút đỏ. Chứng minh rằng nếu nhìn thấy tất cả các số màu đỏ trên các quân bài, có thể xác định được số màu xanh trên mỗi quân bài.

**Lời giải.** Ta cố định một vị trí đầu tiên và từ đó liệt kê dãy các số trên các quân bài liên tiếp theo chiều kim đồng hồ. Để chứng minh bài toán, ta chỉ cần chứng minh rằng không có $$2$$ dãy số màu xanh khác nhau mà cho cùng một dãy số đỏ. Giả sử trái lại, ta có $$A := (a_1, a_2, \dots, a_{1001})$$ và $$B := (b_1, b_2, \dots, b_{1001})$$ là $$2$$ dãy số xanh khác nhau cho cùng một dãy số đỏ.

Đặt

$$K_A := \{a_i \mid a_i \ne b_i\}, \qquad K_B := \{b_i \mid b_i \ne a_i\}.$$

Dễ thấy $$K_A = K_B$$. Chọn số $$a$$ nhỏ nhất trong tập $$K_A = K_B$$. Bằng cách đổi vị trí đầu tiên đến chỗ số $$a$$ hoặc đổi chỗ $$2$$ dãy, không mất tổng quát ta có thể giả sử $$a = a_1 = b_j < b_1$$ với $$j \le 501$$. Khi đó số màu đỏ ở vị trí đầu tiên bằng $$500 - \lvert A_1 \rvert = 500 - \lvert B_1 \rvert$$, với

$$A_1 := \{s \mid 2 \le s \le 501,\; a_s < a_1\}, \qquad B_1 := \{s \mid 2 \le s \le 501,\; b_s < b_1\}.$$

Mặt khác, nếu $$s \in A_1$$ thì $$a_s < a_1 = a$$ nên theo cách chọn $$a$$ ta có $$b_s = a_s < a_1 < b_1$$, suy ra $$s \in B_1$$, tức là $$A_1 \subseteq B_1$$. Hơn nữa, do $$b_j = a_1 < b_1$$ nên $$j \in B_1$$, và do $$a_j \ne b_j = a_1$$ ta suy ra $$a_j > a_1$$ nên $$j \notin A_1$$. Ta nhận được $$A_1 \subsetneq B_1$$, dẫn đến mâu thuẫn $$\lvert A_1 \rvert \ne \lvert B_1 \rvert$$.

---

### OC62
Gọi $$\Omega$$ là đường tròn ngoại tiếp tam giác không cân $$ABC$$. Tiếp tuyến tại $$C$$ với $$\Omega$$ cắt đường thẳng $$AB$$ tại điểm $$D$$. Một đường thẳng đi qua $$D$$ cắt các đoạn $$AC$$ và $$BC$$ lần lượt tại $$K$$ và $$L$$. Chọn điểm $$M$$ và $$N$$ trên đoạn $$AB$$ sao cho $$AC \parallel NL$$ và $$BC \parallel KM$$. Cho $$NL$$ và $$KM$$ cắt nhau tại điểm $$P$$ bên trong tam giác $$ABC$$. Đường thẳng $$CP$$ cắt lại đường tròn ngoại tiếp $$\omega$$ của tam giác $$MNP$$ tại điểm $$Q$$ (khác $$P$$). Chứng minh rằng đường thẳng $$DQ$$ tiếp xúc với $$\omega$$.

![Minh họa bài toán OC62 Olympic Zhautykov 2023](/public/pi/tap8-so05/figures/oc62-zhautykov.svg)

**Lời giải.** Từ giả thiết $$AC \parallel NL$$ và $$BC \parallel KM$$ ta có

$$\frac{DN}{DA} = \frac{DL}{DK} = \frac{DB}{DM}.$$

Suy ra $$DM \cdot DN = DA \cdot DB$$, tức là phương tích của $$D$$ đối với đường tròn $$\Omega$$ và $$\omega$$ bằng nhau. Ký hiệu $$R$$ là giao điểm của $$CD$$ với tiếp tuyến của $$\omega$$ tại $$Q$$. Ta có các đẳng thức về góc:

$$\angle RQP = \angle QMP = \angle QMN + \angle NMP = \angle QPN + \angle DBC = \angle ACP + \angle DCA = \angle RCQ.$$

Suy ra $$RC = RQ$$, do đó phương tích của $$R$$ đối với đường tròn $$\Omega$$ và $$\omega$$ là bằng nhau. Nếu $$R$$ không trùng với $$D$$ thì $$RD$$ là trục đẳng phương của hai đường tròn $$\Omega$$ và $$\omega$$. Điều này mâu thuẫn vì $$RD$$ chứa điểm $$C$$ thuộc $$\Omega$$ nhưng không thuộc $$\omega$$. Vậy $$R$$ trùng với $$D$$, tức là $$DQ$$ tiếp xúc với $$\omega$$.

---

### OC63
Cho $$n > 2$$ số thực khác $$0$$, không nhất thiết phân biệt, có tổng bằng $$0$$. Với mỗi một trong số $$2^n - 1$$ cách chọn ra một vài số (ít nhất một) trong đó, ta tính tổng của các số đã được chọn và viết tất cả các tổng tính được thành một hàng theo thứ tự không tăng. Biết số đầu tiên trong hàng bằng $$S$$. Xác định giá trị nhỏ nhất có thể của số thứ hai trong hàng.

**Lời giải.** Ta xếp $$n$$ số theo thứ tự không tăng:

$$x_1 \ge x_2 \ge \dots \ge x_m > 0 > x_{m+1} \ge x_{m+2} \ge \dots \ge x_n.$$

Vì tất cả các số đều khác $$0$$, $$n > 2$$ và $$\sum_{i=1}^n x_i = 0$$, nên $$n > m \ge 1$$. Gọi $$S, T$$ là hai số đầu tiên trong hàng, ta có

$$S = \sum_{i=1}^m x_i \qquad \text{và} \qquad T = S - \min(\lvert x_m \rvert, \lvert x_{m+1} \rvert).$$

Ta có đánh giá $$S = \sum_{i=1}^m x_i \ge m x_m$$, như vậy $$\lvert x_m \rvert \le \frac{S}{m}$$. Mặt khác,

$$S = -x_{m+1} - x_{m+2} - \dots - x_n \ge (n - m)\lvert x_{m+1} \rvert,$$

suy ra $$\lvert x_{m+1} \rvert \le \frac{S}{n - m}$$. Vì vậy

$$\min(\lvert x_m \rvert, \lvert x_{m+1} \rvert) \le \min\left(\frac{S}{m}, \frac{S}{n - m}\right) = \frac{S}{\max(m, n - m)}.$$

Do $$\max(m, n - m) \ge \left\lceil \frac{n}{2} \right\rceil$$, ta suy ra

$$T \ge S - \frac{S}{\left\lceil \frac{n}{2} \right\rceil}.$$

Giá trị nhỏ nhất này đạt được, chẳng hạn với bộ $$n$$ số gồm $$\left\lceil \frac{n}{2} \right\rceil$$ số bằng $$\frac{S}{\left\lceil \frac{n}{2} \right\rceil}$$ và $$\left\lfloor \frac{n}{2} \right\rfloor$$ số bằng $$-\frac{S}{\left\lfloor \frac{n}{2} \right\rfloor}$$. Do đó giá trị nhỏ nhất có thể của $$T$$ là $$S - \frac{S}{\left\lceil \frac{n}{2} \right\rceil}$$.

---

## Đề bài kỳ thi Toán học chung Nam Phi – Estonia (SAFEST) 2023

### OC70
Tìm tất cả các hàm $$f : \mathbb{Z} \to \mathbb{Z}$$ sao cho $$f(1) \ne f(-1)$$ và

$$f(m + n)^2 \mid f(m) - f(n)$$

với mọi số nguyên $$m, n$$.

### OC71
Cho $$ABC$$ là một tam giác không cân có tâm đường tròn nội tiếp $$I$$ và $$AI$$ cắt $$BC$$ tại $$D$$. Cho điểm $$E$$ trên đoạn $$AC$$ sao cho $$CD = CE$$ và điểm $$F$$ trên đoạn $$AB$$ sao cho $$BF = BD$$. Giả sử đường tròn ngoại tiếp các tam giác $$CEI$$ và $$DFI$$ cắt nhau tại $$P \ne I$$. Tương tự, đường tròn ngoại tiếp các tam giác $$BFI$$ và $$DEI$$ cắt nhau tại $$Q \ne I$$. Chứng minh $$PQ$$ vuông góc với $$BC$$.

### OC72
Trong mặt phẳng, cho $$2022$$ điểm sao cho không có ba điểm nào cùng nằm trên một đường thẳng. Mỗi điểm được tô màu đỏ hoặc xanh sao cho mỗi tam giác được tạo bởi ba điểm đỏ phân biệt chứa ít nhất một điểm xanh. Hỏi số điểm đỏ lớn nhất có thể là bao nhiêu?
