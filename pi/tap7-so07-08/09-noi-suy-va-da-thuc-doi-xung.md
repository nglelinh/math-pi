---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "09-noi-suy-va-da-thuc-doi-xung"
section: "Học cùng Pi"
title: "Nội suy và đa thức đối xứng"
author: "Phùng Hồ Hải"
pages: "29–37"
lang: vi
permalink: /pi/tap7-so07-08/09-noi-suy-va-da-thuc-doi-xung/
---

Chuyên đề **Nội suy và đa thức đối xứng** của GS. Phùng Hồ Hải dẫn dắt người học đi từ khái niệm cơ bản giữa đa thức và hàm đa thức đến công thức nội suy Lagrange, hàm sinh, các họ đa thức đối xứng cơ bản ($$e_k, h_k, p_r$$), hệ thức Newton và ứng dụng vào dãy truy hồi tuyến tính.

## 1. Đa thức và hàm đa thức

Một đa thức bậc $$n$$ với hệ số thực (hoặc phức) có dạng

$$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \quad (a_n \neq 0).$$

Mỗi đa thức xác định duy nhất một hàm đa thức $$x \mapsto P(x)$$. Nhờ định lý cơ bản rằng một đa thức khác không bậc $$n$$ có tối đa $$n$$ nghiệm, ta có kết quả nền tảng: nếu hai đa thức bậc không quá $$n$$ nhận cùng giá trị tại $$n+1$$ điểm phân biệt thì chúng **đồng nhất bằng nhau** (mọi hệ số tương ứng bằng nhau).

## 2. Công thức nội suy Lagrange

Cho $$n+1$$ điểm phân biệt $$x_0, x_1, \dots, x_n$$ và $$n+1$$ giá trị tùy ý $$y_0, y_1, \dots, y_n$$. Tồn tại duy nhất một đa thức $$P(x)$$ có bậc không quá $$n$$ thỏa mãn $$P(x_i) = y_i$$ với mọi $$i = 0, 1, \dots, n$$, được cho bởi **công thức nội suy Lagrange**:

$$P(x) = \sum_{i=0}^{n} y_i \prod_{\substack{0 \le j \le n \\ j \neq i}} \frac{x - x_j}{x_i - x_j}.$$

Đặt $$L(x) = \prod_{j=0}^{n} (x - x_j)$$. Khi đó $$L'(x_i) = \prod_{j \neq i} (x_i - x_j)$$, nên công thức nội suy có thể viết gọn dưới dạng:

$$P(x) = \sum_{i=0}^{n} y_i \frac{L(x)}{(x - x_i) L'(x_i)}.$$

**Hệ quả quan trọng (Đồng nhất thức Euler–Lagrange):** So sánh hệ số bậc $$n$$ của hai vế với $$P(x) = x^k$$ ($$0 \le k \le n$$), ta thu được:

$$\sum_{i=0}^{n} \frac{x_i^k}{L'(x_i)} = \begin{cases} 0 & \text{nếu } 0 \le k < n, \\ 1 & \text{nếu } k = n. \end{cases}$$

Các bài tập **2.1–2.8** trong bài viết vận dụng trực tiếp công thức nội suy Lagrange và đồng nhất thức trên để tính tổng phân thức đối xứng, chứng minh đa thức nhận giá trị nguyên và đánh giá cực trị hệ số cao nhất (bài toán kiểu Chebyshev).

## 3. Hàm sinh (Generating Functions)

Cho dãy số $$(a_k)_{k \ge 0}$$, chuỗi lũy thừa hình thức

$$A(t) = \sum_{k=0}^{\infty} a_k t^k$$

được gọi là **hàm sinh** của dãy số. Công cụ hàm sinh biến các quan hệ truy hồi hoặc tổng chập tổ hợp thành các phép toán đại số đơn giản trên phân thức hữu tỷ. Chẳng hạn:

$$\frac{1}{1 - \alpha t} = \sum_{k=0}^{\infty} \alpha^k t^k, \qquad \frac{1}{(1 - \alpha t)^m} = \sum_{k=0}^{\infty} \binom{k + m - 1}{m - 1} \alpha^k t^k.$$

*Bài tập 3.1–3.2* khai thác kỹ thuật phân tích thành phân thức đơn giản của hàm sinh hữu tỷ gắn với đa thức $$Q(t) = \prod_{i=1}^{n} (1 - x_i t)$$.

## 4. Đa thức đối xứng và hệ thức Newton

Với $$n$$ biến $$x_1, x_2, \dots, x_n$$, ta xét ba họ đa thức đối xứng kinh điển:

1. **Đa thức đối xứng sơ cấp (elementary symmetric polynomials):**
   $$e_k = \sum_{1 \le i_1 < i_2 < \dots < i_k \le n} x_{i_1} x_{i_2} \cdots x_{i_k} \quad (1 \le k \le n), \qquad e_0 = 1.$$
   Hàm sinh của $$(e_k)$$ là:
   $$E(t) = \sum_{k=0}^{n} e_k t^k = \prod_{i=1}^{n} (1 + x_i t).$$

2. **Đa thức đối xứng thuần nhất đầy đủ (complete homogeneous symmetric polynomials):**
   $$h_k = \sum_{1 \le i_1 \le i_2 \le \dots \le i_k \le n} x_{i_1} x_{i_2} \cdots x_{i_k} \quad (k \ge 1), \qquad h_0 = 1.$$
   Hàm sinh của $$(h_k)$$ là:
   $$H(t) = \sum_{k=0}^{\infty} h_k t^k = \prod_{i=1}^{n} \frac{1}{1 - x_i t} = \frac{1}{E(-t)}.$$
   Từ $$H(t) E(-t) = 1$$ ta rút ra hệ thức truy hồi giữa $$h_k$$ và $$e_k$$:
   $$\sum_{j=0}^{k} (-1)^j e_j h_{k-j} = 0 \quad (\forall k \ge 1).$$

3. **Tổng lũy thừa (power sums):**
   $$p_r = x_1^r + x_2^r + \dots + x_n^r \quad (r \ge 1).$$
   Lấy đạo hàm logarit hàm sinh $$E(-t) = \prod_{i=1}^{n} (1 - x_i t)$$, ta thu được **Hệ thức Newton**:
   $$p_k - e_1 p_{k-1} + e_2 p_{k-2} - \dots + (-1)^{k-1} e_{k-1} p_1 + (-1)^k k e_k = 0 \quad (1 \le k \le n),$$
   và với $$k > n$$:
   $$p_k - e_1 p_{k-1} + e_2 p_{k-2} - \dots + (-1)^n e_n p_{k-n} = 0.$$

Đặc biệt, kết nối giữa nội suy Lagrange và đa thức đối xứng thuần nhất đầy đủ thể hiện qua đẳng thức tuyệt đẹp:

$$\sum_{i=1}^{n} \frac{x_i^{n - 1 + k}}{\prod_{j \neq i} (x_i - x_j)} = h_k(x_1, x_2, \dots, x_n) \quad (\forall k \ge 0).$$

*Bài tập 4.1–4.3* rèn luyện cách chuyển đổi linh hoạt giữa $$e_k, h_k, p_r$$ để tính tổng phân thức và giải hệ phương trình đối xứng.

## 5. Dãy truy hồi tuyến tính

Xét dãy số $$(u_m)_{m \ge 0}$$ thỏa mãn hệ thức truy hồi tuyến tính thuần nhất bậc $$n$$ với hệ số hằng:

$$u_{m+n} = c_1 u_{m+n-1} + c_2 u_{m+n-2} + \dots + c_n u_m.$$

Phương trình đặc trưng của dãy là

$$\lambda^n - c_1 \lambda^{n-1} - c_2 \lambda^{n-2} - \dots - c_n = 0.$$

Nếu phương trình đặc trưng có $$n$$ nghiệm phân biệt $$\lambda_1, \lambda_2, \dots, \lambda_n$$ thì mọi nghiệm của hệ thức truy hồi đều có dạng

$$u_m = A_1 \lambda_1^m + A_2 \lambda_2^m + \dots + A_n \lambda_n^m.$$

Hàm sinh của dãy là phân thức hữu tỷ

$$\sum_{m=0}^{\infty} u_m t^m = \frac{R(t)}{1 - c_1 t - c_2 t^2 - \dots - c_n t^n},$$

trong đó $$\deg R < n$$ được xác định duy nhất từ $$n$$ giá trị đầu $$u_0, u_1, \dots, u_{n-1}$$. Khi phân tích mẫu thức thành nhân tử $$\prod_{i=1}^{n} (1 - \lambda_i t)$$, các hệ số $$A_i$$ lại được tính trực tiếp nhờ công thức nội suy Lagrange!

## 6. Lời giải và gợi ý

Phần cuối bài viết trình bày hướng dẫn chi tiết cho toàn bộ hệ thống bài tập từ 2.1–2.8, 3.1–3.2, 4.1–4.3 và 5.1–5.4, nhấn mạnh vai trò thống nhất của tư duy hàm sinh và nội suy Lagrange trong đại số sơ cấp lẫn toán học cao cấp.
