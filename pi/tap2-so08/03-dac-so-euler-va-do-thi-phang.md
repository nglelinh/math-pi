---
layout: pi_article
issue_slug: "tap2-so08"
volume: 2
issue: 8
year: 2018
slug: "dac-so-euler-va-do-thi-phang"
section: "Toán học từ cổ điển đến hiện đại"
title: "Đặc số Euler và đồ thị phẳng"
author: "Ngô Bảo Châu"
pages: "10-15"
lang: vi
permalink: /pi/tap2-so08/dac-so-euler-va-do-thi-phang/
---

Bài viết giới thiệu một số khái niệm sơ khởi của Tôpô đại số, xoay quanh bất biến tôpô đơn giản nhất là **đặc số Euler** và ứng dụng vào bài toán đồ thị phẳng.

## 1. Bề mặt của đa diện lồi và đặc số Euler có giá compact

Với một đa diện lồi có $$n_0$$ đỉnh, $$n_1$$ cạnh và $$n_2$$ mặt, ta có công thức Euler:

$$n_0 - n_1 + n_2 = 2.$$

Đối với biên của một đa giác trong mặt phẳng, $$n_0 - n_1 = 0$$. Đặc số Euler $$\chi(X)$$ là một **bất biến tôpô**: nếu $$X$$ và $$Y$$ đồng phôi thì $$\chi(X) = \chi(Y)$$. Với không gian $$\mathbb{R}^n$$, $$\chi(\mathbb{R}^n) = 1$$.

Bên cạnh đặc số Euler thông thường, ta xét **đặc số Euler có giá compact** $$\chi_c(X)$$, với $$\chi_c(\mathbb{R}^n) = (-1)^n$$. Ưu điểm lớn của $$\chi_c$$ là **tính cộng tính**: nếu $$U$$ là tập mở trong $$X$$ với phần bù đóng $$Y = X \setminus U$$ thì

$$\chi_c(X) = \chi_c(U) + \chi_c(Y).$$

Nhờ tính cộng tính và phép chiếu stereographic, ta tính được:
- Đường tròn $$S^1$$ (Hình 3): $$S^1 \setminus \{M\} \cong \mathbb{R}$$, nên $$\chi_c(S^1) = 1 + \chi_c(\mathbb{R}) = 1 - 1 = 0$$.

![Hình 3: Phép chiếu đường tròn S^1 từ tâm M lên tiếp tuyến d](/public/pi/tap2-so08/figures/euler-h3.svg)

- Mặt cầu $$S^2$$ (Hình 4): $$S^2 \setminus \{N\} \cong \mathbb{R}^2$$, nên $$\chi_c(S^2) = 1 + \chi_c(\mathbb{R}^2) = 1 + (-1)^2 = 2$$.

![Hình 4: Phép chiếu stereographic mặt cầu S^2 từ cực N lên mặt phẳng tiếp xúc](/public/pi/tap2-so08/figures/euler-h4.svg)

## 2. Đồ thị phẳng

Đồ thị $$G = (X, V)$$ gồm tập đỉnh $$X$$ và tập cạnh $$V \subset X^2$$. Đồ thị được gọi là *liên thông* nếu từ một đỉnh bất kỳ có thể đi tới mọi đỉnh khác qua các cạnh, và gọi là *đồ thị phẳng* nếu vẽ được trên mặt phẳng (hoặc nhúng được vào mặt cầu $$S^2$$) sao cho các cạnh đôi một không cắt nhau tại điểm trong.

Khi nhúng đồ thị phẳng liên thông $$G$$ (có $$n_0 > 0$$ đỉnh, $$n_1$$ cạnh) vào $$S^2$$ và phần bù chia thành $$n_2$$ miền liên thông đồng phôi với $$\mathbb{R}^2$$, tính cộng tính của $$\chi_c$$ cho ta:

$$\chi_c(S^2) = n_0 - n_1 + n_2 \implies n_0 - n_1 + n_2 = 2.$$

## 3. Đường cong Jordan

*Mỗi đường gấp khúc khép kín trên mặt cầu chia mặt cầu thành hai miền liên thông, mỗi miền đồng phôi với $$\mathbb{R}^2$$.*

## 4. Mặt xuyến

Mặt xuyến $$T^2 = \mathbb{R}^2/\mathbb{Z}^2$$ thu được bằng cách dán các cạnh đối diện của hình vuông $$[0, 1]^2$$, tạo thành hai đường tròn cắt nhau tại một điểm $$X^0$$ (Hình 5).

![Hình 5: Mặt xuyến T^2 với hai đường tròn sinh](/public/pi/tap2-so08/figures/euler-h5.svg)

Phân hoạch $$T^2 = X^0 \cup X_1^1 \cup X_2^1 \cup X^2$$ (với $$X^0 \cong \mathbb{R}^0$$, $$X_1^1, X_2^1 \cong \mathbb{R}^1$$, $$X^2 \cong \mathbb{R}^2$$) cho:

$$\chi_c(T^2) = 1 + (-1) + (-1) + 1 = 0.$$

Tổng quát, với diện Riemann compact giống $$g \ge 1$$, đồ thị nhúng chia mặt thành $$n_2$$ miền đồng phôi $$\mathbb{R}^2$$ thỏa mãn:

$$n_0 - n_1 + n_2 = 2 - 2g.$$

Chẳng hạn mặt xuyến 3 lỗ ($$g = 3$$) có đặc số Euler $$2 - 2\cdot 3 = -4$$. Tương tự có thể xét các mặt không định hướng như chai của Klein (Hình 6).

![Hình 6: Chai của Klein](/public/pi/tap2-so08/figures/euler-h6.svg)

## 5. Bài toán ba trạm tiện ích

Có thể nối 3 ngôi nhà $$\{a, b, c\}$$ với 3 trạm điện, khí đốt, nước $$\{1, 2, 3\}$$ bằng 9 đường đôi một không cắt nhau không? Đồ thị tương ứng là đồ thị hai phe đầy đủ $$K_{3,3}$$ ($$n_0 = 6$$ đỉnh, $$n_1 = 9$$ cạnh). Hình 7 minh họa việc nối được tối đa 8 cạnh chia mặt cầu thành 4 miền tứ giác ($$6 - 8 + 4 = 2$$).

![Hình 7: Nhúng 8 cạnh của K_{3,3} không cắt nhau trên mặt cầu](/public/pi/tap2-so08/figures/euler-h7.svg)

Nếu $$K_{3,3}$$ nhúng được vào $$S^2$$, xét $$C_3^2 \cdot C_3^2 = 9$$ đồ thị con $$K_{2,2}$$. Mỗi $$K_{2,2}$$ tạo thành đường khép kín $$K$$ chia $$S^2$$ thành hai miền; hai đỉnh còn lại của $$K_{3,3}$$ phải nằm cùng một miền (vì chúng nối với nhau), nên miền kia không chứa đỉnh/cạnh nào của $$K_{3,3}$$. Suy ra phần bù có ít nhất 9 miền liên thông ($$n_2 \ge 9$$), dẫn tới:

$$n_0 - n_1 + n_2 \ge 6 - 9 + 9 = 6$$

mâu thuẫn với $$n_0 - n_1 + n_2 = 2$$. Vậy $$K_{3,3}$$ không phẳng.

## 6. Đồ thị $$K_5$$

Tương tự, với đồ thị đầy đủ $$K_5$$ ($$n_0 = 5$$, $$n_1 = 10$$), có $$C_5^3 = 10$$ đồ thị con $$K_3$$. Mỗi $$K_3$$ chia $$S^2$$ thành hai miền và hai đỉnh còn lại nằm cùng một miền, suy ra $$n_2 \ge 10$$ và:

$$n_0 - n_1 + n_2 \ge 5 - 10 + 10 = 5$$

mâu thuẫn với định lý Euler. Do đó $$K_5$$ cũng không thể nhúng vào mặt cầu.

## 7. Kết luận

Đặc số Euler là bất biến tôpô sơ cấp nhất, mở đường cho các bất biến tinh tế hơn trong tôpô đại số như nhóm đồng điều, nhóm cơ bản và nhóm đồng luân cấp cao.
