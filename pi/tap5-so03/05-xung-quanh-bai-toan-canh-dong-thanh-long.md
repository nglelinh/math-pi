---
layout: pi_article
issue_slug: "tap5-so03"
volume: 5
issue: "3"
year: 2021
slug: "05-xung-quanh-bai-toan-canh-dong-thanh-long"
section: "Học cùng Pi"
title: "Xung quanh bài toán Cánh đồng Thanh long"
author: "Nguyễn Quang Minh"
pages: "34–40"
lang: vi
permalink: /pi/tap5-so03/05-xung-quanh-bai-toan-canh-dong-thanh-long/
---

*Nguyễn Quang Minh (Hwa Chong Institution, Singapore)*

Bài viết này là một số tìm tòi xung quanh bài toán P84, đăng trong *Tạp chí Pi* tập 1, số 8. Cụ thể, bài viết mở đầu với bảng ô vuông, tiếp đến là mặt phẳng lát bởi các tam giác đều, và cuối cùng là hình hộp vuông.

Bài toán gốc được phát biểu như sau:

> **P84.** *Một cánh đồng thanh long có dạng một bảng ô vuông kích thước $$2017 \times 2018$$ (tức gồm $$2017 \times 2018$$ ô vuông đơn vị). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Để chiếu sáng cánh đồng thanh long về ban đêm, người ta cắm những cái que ở các nút (ở mỗi nút cắm tối đa một que), ở đầu mỗi que có treo một bóng điện. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng toàn bộ các ô vuông đơn vị có chung nút mà ở đó có cắm que treo bóng đèn ấy. Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?*

Lời giải cho bài toán, kể cả trong trường hợp tổng quát $$p \times q$$ ô vuông, đã được thầy Nguyễn Khắc Minh đăng trên *Tạp chí Pi* tập 1 số 12 và tập 2 số 1. Bài viết này nhằm mở rộng lời giải ấy sang một vài trường hợp khác.

## 1. Trường hợp bảng ô vuông

**Giả thiết 1:** Cho các số nguyên dương $$p$$ và $$q$$. Xét một bảng ô vuông kích thước $$p \times q$$ (tức $$p$$ hàng và $$q$$ cột). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Người ta lắp một số bóng đèn ở các nút. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng bốn ô vuông đơn vị có đỉnh lắp bóng đèn đó.

Để đảm bảo toàn bộ bảng được thắp sáng, giả sử phần phủ của bóng điện là một hình tròn bán kính $$\sqrt{2}$$ (nhằm giảm tối thiểu phần giao nhau giữa các hình tròn). Kí hiệu $$(i, j)$$ là ô vuông ở hàng thứ $$i$$ và cột thứ $$j$$ trong bảng.

**Bài toán 1.1:** Cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ bảng?

*Lời giải.* Tô mỗi ô vuông đơn vị màu đen nếu cả hai tọa độ của nó đều lẻ.

![Tô đen các ô (lẻ, lẻ) và đặt bóng đèn tại đỉnh dưới-phải của mỗi ô đen](/public/pi/tap5-so03/figures/dragon-fruit-grid.svg)

Để ý rằng mỗi bóng điện chỉ có thể thắp sáng nhiều nhất một ô vuông đen, nên số bóng điện cần tìm không ít hơn số ô vuông đen. Bằng cách lắp một bóng đèn vào nút dưới cùng bên phải của mỗi ô vuông đen, ta thấy được số bóng đèn tối thiểu bằng tổng số ô vuông đen và bằng:

$$S_0 = \left\lceil \frac{p}{2} \right\rceil \cdot \left\lceil \frac{q}{2} \right\rceil.$$

Tỉ lệ diện tích $$P$$ giữa tổng những phần được phủ hai lần so với cả bảng ô vuông tiến tới $$\frac{\pi}{2} - 1 \approx 0{,}571$$ khi $$p$$ và $$q$$ tiến tới vô cùng.

**Bài toán 1.2:** Cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ bảng, kể cả trong trường hợp không may có một bóng điện cháy?

Theo lời giải của thầy Nguyễn Khắc Minh trên *Tạp chí Pi* tập 1 số 12 và tập 2 số 1, kết quả là:

$$S_1 = \begin{cases} \dfrac{(p+1)(q+1)}{2} & \text{nếu ít nhất một trong hai số } p, q \text{ lẻ}, \\[6pt] \dfrac{1}{2}\big(pq + \min\{p, q\}\big) & \text{nếu } p, q \text{ đều chẵn}. \end{cases}$$

**Bài toán 1.3:** Cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ bảng, kể cả trong trường hợp không may có *hai* bóng điện cháy?

*Lời giải.* Ta xét ba trường hợp:
- *Trường hợp 1: Cả $$p$$ và $$q$$ đều lẻ.* Tô đen một ô vuông nếu nó có cả hai tọa độ đều lẻ. Do mỗi ô đen cần $$3$$ bóng điện, số bóng điện tối thiểu là:

  $$S_2 = \frac{3}{4}(p + 1)(q + 1).$$

  Điều này xảy ra khi ta đặt ở mỗi đỉnh của các ô vuông đen một bóng điện, ngoại trừ đỉnh trên cùng bên trái.
- *Trường hợp 2: Đúng một trong hai kích thước là số chẵn.* Giả sử $$p$$ chẵn và $$q$$ lẻ. Tô đen một ô vuông đơn vị nếu (1) cả hai tọa độ nó đều lẻ, hoặc (2) nó là giao của hàng cuối cùng và một cột có số thứ tự lẻ. Do mỗi ô đen cần $$3$$ bóng điện và mỗi domino $$2 \times 1$$ đen cần $$4$$, số bóng điện tối thiểu là:

  $$S_2 = 3a + 4b = 3 \cdot \frac{(p-2)(q+1)}{4} + 4 \cdot \frac{q+1}{2} = \frac{(3p+2)(q+1)}{4}.$$

- *Trường hợp 3: Cả $$p$$ và $$q$$ đều chẵn.* Phân hoạch bảng thành hai hình chữ nhật kích thước $$p \times (q - 3)$$ và $$p \times 3$$. Theo Trường hợp 2, hình chữ nhật $$p \times (q - 3)$$ cần $$\frac{(3p+2)(q-2)}{4}$$ bóng điện. Mặt khác, hình chữ nhật $$p \times 3$$ cần ít nhất $$2p + 1$$ bóng điện. Vậy tổng số bóng điện là:

  $$S_2 = \frac{(3p+2)(q-2)}{4} + (2p + 1) = \frac{3pq + 2p + 2q}{4}.$$

Cuối cùng, trong trường hợp có $$3$$ bóng đèn hỏng thì mỗi ô vuông cần cả $$4$$ bóng điện ở $$4$$ nút, nghĩa là số bóng điện bằng số nút của bảng và bằng $$S_3 = (p + 1)(q + 1)$$.

## 2. Trường hợp lưới tam giác đều

Lưu ý rằng lưới lục giác đều và lưới tam giác đều có quan hệ mật thiết với nhau — nối tâm của mỗi hình lục giác đều lại với nhau trên một lưới lục giác thì ta thu được lưới tam giác đều và ngược lại.

**Giả thiết 2:** Xét một lưới tam giác đều gồm $$q$$ lớp hình thang (mỗi lớp là một hình thang có độ dài hai đáy là $$p$$ và $$p - 1$$, lớp trên cùng có đáy lớn nằm trên đáy nhỏ). Giả sử mỗi bóng điện chỉ có thể ở các nút của lưới và thắp sáng các tam giác đơn vị có chung nút với nó (tối đa $$6$$ tam giác đơn vị xung quanh).

**Bài toán 2.1:** Cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ lưới?

*Lời giải.* Gọi $$n$$ là số bóng điện cần tìm.
- *Trường hợp 1: $$q$$ lẻ.* Với $$p \equiv i \pmod 3$$ ($$i = 0, 1, 2$$), tô màu các tam giác rời đỉnh sao cho mỗi bóng đèn thắp sáng nhiều nhất một tam giác được tô màu:

  $$n = \left\lceil \frac{2p - 1}{3} \right\rceil \cdot \frac{q + 1}{2}.$$

- *Trường hợp 2: $$q$$ chẵn.* Tô màu tương ứng ở $$q - 2$$ lớp đầu và tô màu $$p$$ ô tam giác ở hai lớp cuối cùng:

  $$n = \left\lceil \frac{2p - 1}{3} \right\rceil \cdot \frac{q - 2}{2} + p.$$

Tương tự như đối với bảng ô vuông, tỉ số diện tích $$P$$ giữa tổng những phần được phủ hai lần và diện tích cả lưới tiến tới $$\frac{2\pi - 3\sqrt{3}}{3\sqrt{3}} \approx 0{,}209$$ khi $$p, q \to \infty$$.

**Bài toán 2.2:** Để có thể chiếu sáng toàn bộ lưới, kể cả trong trường hợp không may có một bóng điện bị cháy thì số bóng điện cần lắp ít nhất là $$n_1$$ với:

$$n_1 = \begin{cases} \left\lfloor \dfrac{4p + 2}{3} \right\rfloor \cdot \dfrac{q + 1}{2} & \text{nếu } q \text{ lẻ}, \\[6pt] \left\lfloor \dfrac{4p + 2}{3} \right\rfloor \cdot \dfrac{q - 2}{2} + 2p & \text{nếu } q \text{ chẵn}. \end{cases}$$

## 3. Một phiên bản trong không gian 3 chiều

**Giả thiết 3:** Xét một khối hình hộp $$p \times q \times r$$ (gồm $$p$$ hàng, $$q$$ cột và $$r$$ lớp) gồm $$p \cdot q \cdot r$$ hình lập phương đơn vị. Một bóng điện đặt ở đỉnh của hình lập phương đơn vị thắp sáng tất cả các hình lập phương có chung đỉnh với nó.

**Bài toán 3.1:** Cần tối thiểu bao nhiêu bóng điện để thắp sáng toàn bộ hình hộp?

Quan sát các hình lập phương đơn vị mà tọa độ của nó gồm cả $$3$$ số lẻ, ta dễ thấy số bóng điện tối thiểu là:

$$S_0 = \left\lceil \frac{p}{2} \right\rceil \cdot \left\lceil \frac{q}{2} \right\rceil \cdot \left\lceil \frac{r}{2} \right\rceil.$$

**Bài toán 3.2:** Cần tối thiểu bao nhiêu bóng điện để thắp sáng toàn bộ hình hộp, kể cả trong trường hợp không may có một bóng điện bị cháy?

Gọi kết quả cần tìm là $$S_2$$.
- *Trường hợp 1: Ít nhất một trong ba số $$p, q, r$$ là số lẻ.* Khi này:

  $$S_2 = 2S_0 = 2\left\lceil \frac{p}{2} \right\rceil \left\lceil \frac{q}{2} \right\rceil \left\lceil \frac{r}{2} \right\rceil.$$

- *Trường hợp 2: $$p, q$$ và $$r$$ đều chẵn.* Không mất tổng quát, giả sử $$p \le q \le r$$. Phân hoạch khối hình hộp thành $$\frac{pq}{4}$$ khối lăng trụ ngang kích thước $$2 \times 2 \times r$$, rồi đặt $$r + 1$$ bóng điện dọc theo trục đối xứng của mỗi khối lăng trụ đó, ta thu được cận trên:

  $$S_2 \le \frac{1}{4}\big(pqr + \min\{pq, qr, pr\}\big).$$

Bằng cách tô màu các khối lăng trụ $$2 \times 2 \times r$$ theo các kiểu dịch chuyển tầng, ta chứng minh được:
- Nếu $$p + q - 4 \le r$$, thì $$S_2 = \frac{1}{4}(pqr + pq)$$.
- Nếu $$p + q - 4 > r$$, thì:

  $$S_2 \ge \frac{1}{4}(pqr + pq) - \frac{1}{8}(p + q - r)(p + q - r - 2) + 1.$$

## 4. Lời kết

Bài viết là trải nghiệm nhỏ của tác giả khi ứng dụng một phương pháp tổ hợp đơn giản vào một số tình huống khác nhau. Bài toán gốc cũng có thể được phát triển theo hướng xác suất. Chẳng hạn, nếu mỗi bóng đèn có xác suất cháy là $$p$$ thì cần tối thiểu bao nhiêu bóng đèn sao cho xác suất để toàn bộ bảng được chiếu sáng ít nhất là $$99\%$$?

## Tài liệu tham khảo

1. Nguyễn Khắc Minh, *Cần tối thiểu bao nhiêu bóng điện?*, Tạp chí Pi tập 1 số 12 (2017) và tập 2 số 1 (2018).
