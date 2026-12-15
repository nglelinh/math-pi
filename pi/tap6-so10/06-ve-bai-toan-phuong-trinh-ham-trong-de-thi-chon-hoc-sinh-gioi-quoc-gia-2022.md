---
layout: pi_article
issue_slug: "tap6-so10"
volume: 6
issue: "10"
year: 2022
slug: "ve-bai-toan-phuong-trinh-ham-trong-de-thi-chon-hoc-sinh-gioi-quoc-gia-2022"
section: "Học cùng Pi"
title: "Về bài toán phương trình hàm trong đề thi chọn học sinh giỏi quốc gia 2022"
author: "Nguyễn Tài Chung"
pages: "41–45"
lang: vi
permalink: /pi/tap6-so10/ve-bai-toan-phuong-trinh-ham-trong-de-thi-chon-hoc-sinh-gioi-quoc-gia-2022/
---

*Nguyễn Tài Chung (Trường THPT chuyên Trần Phú, Hải Phòng).*

## A. Giới thiệu

Trong đề thi chọn học sinh giỏi quốc gia (VMO) năm 2022 có bài toán phương trình hàm sau:

**Bài toán 1 (VMO 2022).** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f\left(\frac{x}{f(x)} + y\right) = 1 + f(y)$$

với mọi số thực dương $$x, y$$.

## B. Lời giải Bài toán 1

Từ phương trình đã cho suy ra

$$f\left(\frac{x}{f(x)} + y\right) = 1 + f(y) = f\left(\frac{z}{f(z)} + y\right) \implies \frac{x}{f(x)} = \frac{z}{f(z)}$$

nếu $$f$$ là đơn ánh, dẫn đến $$f(x) = cx$$. Nếu $$f$$ không đơn ánh, giả sử $$f(a) = f(b)$$ với $$a \ne b$$; khi đó $$f$$ tuần hoàn với chu kỳ $$T = \left\lvert \frac{a}{f(a)} - \frac{b}{f(b)} \right\rvert > 0$$.

Cho $$x = 1$$ và đặt $$\alpha = \frac{1}{f(1)} > 0$$, ta có $$f(y + n\alpha) = f(y) + n$$ với mọi $$y > 0, n \in \mathbb{N}^*$$. Chọn $$n$$ đủ lớn sao cho $$n > f(x)$$, rồi chọn $$k$$ đủ lớn sao cho $$kT > n\alpha$$, ta thu được

$$f(x) = f(x + kT) = f(x + kT - n\alpha) + n > n > f(x),$$

mâu thuẫn! Do đó $$f$$ phải là đơn ánh, suy ra $$f(x) = cx$$, thay lại vào phương trình được $$c = 1$$. Vậy $$f(x) = x$$ với mọi $$x > 0$$.

## C. Bài toán tổng quát

**Bài toán 2.** Cho các hàm số $$f, g, h : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn

$$f(g(x) + y) = h(x) + f(y)$$

với mọi $$x, y \in \mathbb{R}^+$$. Chứng minh rằng hàm $$\dfrac{h(x)}{g(x)}$$ là hàm hằng trên $$\mathbb{R}^+$$.

**Ý tưởng chứng minh:** Từ $$f(y + q g(x)) = f(y) + q h(x)$$ và $$f(y - p g(x)) = f(y) - p h(x)$$ (khi $$y > p g(x)$$), nếu tồn tại $$x, y > 0$$ sao cho $$\frac{h(x)}{g(x)} > \frac{h(y)}{g(y)}$$ thì có thể chọn $$p, q \in \mathbb{Z}^+$$ sao cho $$p g(x) - q g(y) > 0$$ mà $$p h(x) - q h(y) < 0$$. Khi đó thay $$(p, q)$$ bởi $$(kp, kq)$$ với $$k$$ đủ lớn sẽ dẫn đến $$f(z + k(p g(x) - q g(y))) = f(z) + k(p h(x) - q h(y)) < 0$$, mâu thuẫn với $$f(t) > 0$$!

## D. Ứng dụng và mở rộng

Áp dụng trực tiếp Bài toán 2, ta giải nhanh gọn nhiều bài toán phương trình hàm khó trên $$\mathbb{R}^+$$:
- **Bài toán 1 (VMO 2022):** Chọn $$g(x) = \frac{x}{f(x)}$$, $$h(x) = 1 \implies \frac{1}{x/f(x)} = c \implies f(x) = x$$.
- **Bài toán 3 (IMO Shortlist 2019 / tương tự):** Tìm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa $$f(x + y + f(x)) = f(x) + 2y$$, cho nghiệm duy nhất $$f(x) = x$$.
- **Bài toán 4 (BMO 2021):** Tìm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa $$f(x + f(x) + f(y)) = 2f(x) + y$$, cho nghiệm duy nhất $$f(x) = x$$.
- **Các bài toán tự luyện (Bài toán 5–10):** Bao gồm các đề thi Gặp gỡ Toán học 2019, chọn đội tuyển 2014 và phương trình tổng quát $$f(x^n + f(y)) = f(x)^n + y$$.
