---
layout: pi_article
issue_slug: "tap1-so11"
volume: 1
issue: 11
year: 2017
slug: "02-so-chieu-cua-khong-gian"
section: "Toán học từ cổ điển đến hiện đại"
title: "Số chiều của không gian"
author: "Ngô Bảo Châu"
pages: "4–8"
lang: vi
permalink: /pi/tap1-so11/02-so-chieu-cua-khong-gian/
---

Khái niệm cơ bản và quan trọng bậc nhất trong hình học là **số chiều**. Ở bài viết này, ta xét các **không gian vector** và định lý nền tảng của đại số tuyến tính: *"mọi không gian vector hữu hạn sinh đều có số chiều"*, cùng các ứng dụng vào đa thức, dãy Fibonacci và phương trình vi phân.

![Sự tăng số chiều từ không gian 0 chiều đến 4 chiều](/public/pi/tap1-so11/figures/dimension-progression.svg)

## Không gian vector, hệ sinh và cơ sở

Cho trường vô hướng $$k$$ (như trường số thực $$\mathbb{R}$$ hoặc số phức $$\mathbb{C}$$). Không gian vector $$V$$ trên $$k$$ được trang bị phép cộng vector và phép nhân vô hướng thỏa mãn tính kết hợp và phân phối. Không gian mẫu $$k^n$$ gồm các bộ $$(x_1, \dots, x_n)$$ là ví dụ cơ bản nhất.

Một tập con hữu hạn $$\{v_1, \dots, v_n\} \subset V$$ xác định ánh xạ tuyến tính $$k^n \to V$$:
$$(\alpha_1, \dots, \alpha_n) \mapsto \alpha_1 v_1 + \dots + \alpha_n v_n.$$
- Tập $$\{v_1, \dots, v_n\}$$ là **hệ sinh** của $$V$$ khi ánh xạ trên là toàn ánh;
- Là **độc lập tuyến tính** khi ánh xạ trên là đơn ánh;
- Là **cơ sở** của $$V$$ khi ánh xạ trên là song ánh (tức mọi $$v \in V$$ biểu diễn duy nhất dưới dạng tổ hợp tuyến tính của $$v_1, \dots, v_n$$).

**Định lý cơ bản của đại số tuyến tính:** Mọi cơ sở của một không gian vector hữu hạn sinh đều có cùng số phần tử, gọi là **số chiều** $$\dim(V)$$. Hệ sinh có số phần tử bằng $$\dim(V)$$ là cơ sở; hệ độc lập tuyến tính có số phần tử bằng $$\dim(V)$$ cũng là cơ sở.

## Ảnh và hạch của ánh xạ tuyến tính

Với ánh xạ $$k$$-tuyến tính $$f: V \to W$$, **ảnh** $$\operatorname{im}(f) \subset W$$ và **hạch** $$\ker(f) = \{v \in V : f(v) = 0\} \subset V$$ đều là các không gian vector con. Khi $$V$$ hữu hạn sinh, ta có công thức số chiều:
$$\dim(V) = \dim(\ker(f)) + \dim(\operatorname{im}(f)).$$

![Ảnh và hạch của ánh xạ tuyến tính f: V → W](/public/pi/tap1-so11/figures/linear-map-ker-im.svg)

## Ba ứng dụng tiêu biểu của khái niệm số chiều

### 1. Bậc của đa thức và vành thương $$k[x]/(a)$$
Trong vành đa thức $$A = k[x]$$, xét $$a \in A$$ có bậc $$\deg(a) = n > 0$$. Theo định lý chia có dư Euclid, mọi đa thức $$b \in A$$ đều viết duy nhất dưới dạng $$b = aq + r$$ với $$\deg(r) < n$$. Do đó không gian các đa thức bậc nhỏ hơn $$n$$ (cơ sở $$1, x, \dots, x^{n-1}$$) đẳng cấu với $$A/(a)$$, suy ra:
$$\dim(A/(a)) = n = \deg(a).$$

### 2. Dãy Fibonacci qua chuỗi hình thức
Xét dãy Fibonacci $$f_0 = f_1 = 1$$, $$f_{n+1} = f_n + f_{n-1}$$ và vành chuỗi hình thức $$A = \mathbb{C}[[x]]$$. Không gian con $$V \subset A$$ các chuỗi thỏa mãn $$a_{n+1} = a_n + a_{n-1}$$ ($$n \ge 1$$) có $$\dim(V) = 2$$ (vì $$a_0, a_1$$ xác định duy nhất toàn bộ dãy). Hơn nữa, $$a \in V \iff (1 - x - x^2)a = c_0 + c_1 x$$, nên mọi $$a \in V$$ có dạng $$\frac{c_0 + c_1 x}{1 - x - x^2}$$. Với $$f_0 = f_1 = 1$$ ta được hàm sinh:
$$f_0 + f_1 x + f_2 x^2 + \dots = \frac{1}{1 - x - x^2}.$$
Gọi $$\alpha_1 = \frac{1 + \sqrt{5}}{2}$$, $$\alpha_2 = \frac{1 - \sqrt{5}}{2}$$ là hai nghiệm của $$1 - x - x^2$$ (tức $$\alpha_1, \alpha_2$$ là nghiệm của $$t^2 - t - 1 = 0$$). Hai chuỗi $$(1 - \alpha_1 x)^{-1} = \sum_{n \ge 0} \alpha_1^n x^n$$ và $$(1 - \alpha_2 x)^{-1} = \sum_{n \ge 0} \alpha_2^n x^n$$ độc lập tuyến tính trong $$V$$ (có $$\dim(V) = 2$$) nên lập thành cơ sở của $$V$$. Phân tích $$f = \beta_1(1 - \alpha_1 x)^{-1} + \beta_2(1 - \alpha_2 x)^{-1}$$ với $$\beta_1 = \frac{5 + \sqrt{5}}{10}$$, $$\beta_2 = \frac{5 - \sqrt{5}}{10}$$ ta thu ngay công thức Binet:
$$f_n = \beta_1 \alpha_1^n + \beta_2 \alpha_2^n.$$

### 3. Toán tử vi phân trên chuỗi hình thức
Xét toán tử vi phân tuyến tính cấp $$n$$ trên $$A = \mathbb{C}[[x]]$$:
$$D = \partial^n + g_{n-1}\partial^{n-1} + \dots + g_0,$$
trong đó $$\partial(a_0 + a_1 x + a_2 x^2 + \dots) = a_1 + 2a_2 x + \dots$$. Khai triển $$D(a) = b$$ theo từng hệ số cho thấy với mọi $$a_0, \dots, a_{n-1}$$ cho trước, các hệ số $$a_n, a_{n+1}, \dots$$ được xác định duy nhất bằng quy nạp. Vì vậy $$D: A \to A$$ là **toàn ánh** và **$$\dim(\ker(D)) = n$$**.

Đặc biệt, khi $$g_0, \dots, g_{n-1} \in \mathbb{C}$$ là hằng số và đa thức đặc trưng $$t^n + g_{n-1}t^{n-1} + \dots + g_0 = (t - \alpha_1)\cdots(t - \alpha_n)$$ có $$n$$ nghiệm phân biệt, ta có $$n$$ chuỗi độc lập tuyến tính $$e^{\alpha_1 x}, \dots, e^{\alpha_n x} \in \ker(D)$$. Vì $$\dim(\ker(D)) = n$$, chúng lập thành cơ sở của không gian nghiệm phương trình thuần nhất $$D(a) = 0$$.

*(Trong hình học phức, số chiều của không gian các dạng vi phân chỉnh hình trên một diện Riemann compact chính là **giống** của mặt đó — một bất biến tôpô quan trọng.)*
