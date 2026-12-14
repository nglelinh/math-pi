---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "tu-mot-vai-bai-toan-so-cap-den-van-de-can-bang"
section: "Toán học từ cổ điển đến hiện đại"
title: "Từ một vài bài toán sơ cấp đến vấn đề cân bằng"
author: "Lê Dũng Mưu"
pages: "10-13"
lang: vi
permalink: /pi/tap2-so04/tu-mot-vai-bai-toan-so-cap-den-van-de-can-bang/
---

Khi giải một bài toán, ta thường quan tâm đến nguồn gốc, mối liên hệ với các bài toán khác, khả năng phát biểu chung, cách tổng quát hóa và ứng dụng thực tiễn của nó. Bài viết này minh họa con đường phát triển từ bốn bài toán sơ cấp đến *bài toán cân bằng* — một hướng nghiên cứu đang được quan tâm hiện nay.

## Bốn bài toán sơ cấp

**Bài 1.** Cho tam giác có các đỉnh $$A, B, C$$. Hãy tìm một điểm trong tam giác sao cho tổng khoảng cách từ điểm đó đến các đỉnh $$A, B, C$$ là nhỏ nhất.

![Minh họa Bài 1](/public/pi/tap2-so04/figures/can-bang-bai-1.svg)

*Minh họa Bài 1.*

**Bài 2.** Cho hai hàm số hai biến

$$f_1(x, y) := x(5 - 0{,}1(x + y)) - 0{,}2x,$$

$$f_2(x, y) := y(5 - 0{,}1(x + y)) - 0{,}2y.$$

Hãy tìm $$x^* \ge 0, y^* \ge 0$$ sao cho

$$f_1(x^*, y^*) \ge f_1(x, y^*) \quad \forall x \ge 0, \qquad (1)$$

$$f_2(x^*, y^*) \ge f_2(x^*, y) \quad \forall y \ge 0. \qquad (2)$$

Về mặt hình học, nếu với mỗi $$y \ge 0$$ ta đặt $$x(y)$$ là điểm duy nhất thỏa mãn

$$x(y) \ge 0,\quad f_1(x(y), y) \ge f_1(x, y)\; \forall x \ge 0, \qquad (3)$$

và với mỗi $$x \ge 0$$ đặt $$y(x)$$ là điểm duy nhất thỏa mãn

$$y(x) \ge 0,\quad f_2(x, y(x)) \ge f_2(x, y)\; \forall y \ge 0, \qquad (4)$$

thì $$(x^*, y^*)$$ là giao điểm của hai đường tạo bởi $$x(y)$$ và $$y(x)$$.

![Minh họa Bài 2](/public/pi/tap2-so04/figures/can-bang-bai-2.svg)

*Minh họa Bài 2.*

**Bài 3.** Một công ty sản xuất lượng hàng hóa $$x \in [a, b]$$ với giá bán đơn vị $$c(x) := 100 - 0{,}1x$$ và chi phí $$h(x)$$ (ví dụ $$h(x) = 0{,}2x$$), lợi nhuận $$u(x) := c(x)x - h(x)$$. Bài toán xác định sản lượng $$x^* \ge 0$$ để đạt lợi nhuận tối ưu theo giá ứng với lượng hàng được mô tả bởi *bất đẳng thức biến phân hỗn hợp*:

$$\text{Tìm } x^* \ge 0 \text{ sao cho } -c(x^*)(x - x^*) + h(x) - h(x^*) \ge 0 \quad \forall x \in [a, b]. \quad \text{(VIP)}$$

Khi $$c(x) \equiv c$$ không đổi, (VIP) trở về bài toán tìm cực đại của $$cx - h(x)$$ trên $$[a, b]$$.

**Bài 4.** Cho hàm số liên tục $$g : [a, b] \to [a, b]$$. Chứng minh tồn tại điểm bất động $$x_* \in [a, b]$$ thỏa mãn $$g(x_*) = x_*$$ (có thể giải bằng cách xét $$h(x) := g(x) - x$$ và dùng tính liên tục).

## Dạng phát biểu chung và mở rộng

Cả bốn bài toán trên đều có thể quy về cùng một dạng: cho tập $$K$$ và hàm số $$f : K \times K \to \mathbb{R}$$,

$$\text{Tìm } u^* \in K : f(u^*, v) \ge 0 \quad \forall v \in K. \quad (P)$$

- **Bài 1:** Đặt $$\varphi(u)$$ là tổng khoảng cách từ $$u$$ đến $$A, B, C$$, $$K = \triangle ABC$$ và $$f(u, v) := \varphi(v) - \varphi(u)$$.
- **Bài 2:** Lấy $$K = \mathbb{R}_+^2$$ và $$f(u_1, u_2, v_1, v_2) = [f_1(u_1, u_2) - f_1(v_1, u_2)] + [f_2(u_1, u_2) - f_2(u_1, v_2)]$$.
- **Bài 3:** Lấy $$K = [a, b]$$ và $$f(x, y) := -c(x)(y - x) + h(y) - h(x)$$.
- **Bài 4:** Lấy $$K = [a, b]$$ và $$f(x, y) := (x - g(x))(y - x)$$.

Khi mở rộng các bài toán trên lên nhiều điểm hoặc không gian nhiều chiều:
- **Mở rộng Bài 1 (Vấn đề định vị — Location Problem):** Cho $$N$$ điểm trong $$\mathbb{R}^n$$ và tập $$K \subset \mathbb{R}^n$$, tìm $$x \in K$$ sao cho khoảng cách từ $$x$$ đến điểm xa nhất trong $$N$$ điểm là nhỏ nhất (ứng dụng đặt trạm phát sóng viễn thông).
- **Mở rộng Bài 2 (Cân bằng Nash):** Với $$n$$ người chơi và hàm lợi ích $$f_j$$ ($$j = 1, \dots, n$$), tìm $$x^* \ge 0$$ sao cho

$$\forall j = 1, \dots, n,\quad f_j(x^*) \ge f_j(x^*[x_j]) \quad \forall x_j \ge 0. \quad \text{(NP)}$$

Điểm $$x^*$$ là điểm cân bằng Nash trong lý thuyết trò chơi: không đấu thủ nào có thể cải thiện lợi ích bằng cách đơn phương thay đổi chiến lược.
- **Mở rộng Bài 3:** Dẫn đến bài toán *bất đẳng thức biến phân* (variational inequality) với nhiều mặt hàng, nhiều công ty.
- **Mở rộng Bài 4:** Dẫn đến *định lý điểm bất động Brouwer* trong không gian nhiều chiều.

## Bài toán cân bằng (EP)

Bốn hướng mở rộng trên đều là trường hợp riêng của bài toán tổng quát: cho tập $$K$$ trong không gian $$X$$ (thường $$X = \mathbb{R}^n$$) và hàm số $$f : K \times K \to \mathbb{R}$$,

$$\text{Tìm } x^* \in K \text{ sao cho } f(x^*, y) \ge 0 \quad \forall y \in K. \quad \text{(EP)}$$

Bất đẳng thức này được Nikaido và Isoda sử dụng năm 1955 trong kinh tế toán; năm 1972 Ky Fan thiết lập điều kiện tồn tại nghiệm. Ngày nay (EP) được gọi là *bài toán cân bằng* (Equilibrium Problem).

Khác với bài toán cực trị (định lý Weierstrass cho hàm liên tục trên tập đóng bị chặn), (EP) có thể vô nghiệm ngay cả khi $$f$$ liên tục và $$K = [-1, 1]$$, chẳng hạn với $$f(x, y) := x(y - x) + x^2 - y^2$$. Vì vai trò của $$x$$ và $$y$$ trong (EP) khác nhau, cần các điều kiện thích hợp riêng cho từng biến để đảm bảo tồn tại nghiệm và xây dựng thuật toán giải.

Vấn đề cân bằng có ứng dụng rộng rãi trong viễn thông, lý thuyết trò chơi, kinh tế, tài chính (công trình của John Nash, Robert Aumann), các phương trình Toán–Lý, và mang ý nghĩa thực tiễn sâu sắc: trong thế giới hội nhập với nhiều đối tác có quyền lợi xung đột, một phương án cân bằng (như cân bằng Nash) giúp các bên cùng chấp nhận và phát triển ổn định.
