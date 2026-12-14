---
layout: pi_article
issue_slug: "tap1-so07"
volume: 1
issue: 7
year: 2017
slug: "02-doi-xung-hon-hinh-cau"
section: "Toán học từ cổ điển đến hiện đại"
title: "Đối xứng hơn hình cầu (tiếp theo)"
author: "Barry Mazur"
pages: "5–10"
lang: vi
permalink: /pi/tap1-so07/02-doi-xung-hon-hinh-cau/
---

*(Dịch từ nguyên bản tiếng Pháp. Người dịch: Nguyễn Hoàng Thạch.)*

## Các bề mặt hình học rất đối xứng

Ba loại mặt cổ điển có tính đối xứng cao là **mặt phẳng Euclid**, **mặt cầu** và **mặt hyperbolic** (còn gọi là mặt phẳng Bolyai–Lobatchevsky). Cả ba đều thỏa mãn các tiên đề của hình học Euclid trừ tiên đề thứ năm về đường thẳng song song đi qua một điểm $$P$$ nằm ngoài đường thẳng $$L$$:

- Trong **hình học Euclid**, có duy nhất một đường thẳng đi qua $$P$$ và song song với $$L$$.
- Trong **hình học cầu**, các "đường thẳng" là các đường tròn lớn nên đôi một cắt nhau, không có đường thẳng nào song song với $$L$$.
- Trong **hình học hyperbolic**, qua $$P$$ có vô số đường thẳng song song với $$L$$.

Cả ba dạng mặt đều có nhóm đối xứng liên tục được tham số hóa bởi **ba tham số** độc lập:

- Mặt phẳng Euclid: tịnh tiến Đông–Tây, tịnh tiến Bắc–Nam và phép quay.
- Mặt cầu: chọn trục đường kính (2 tham số) và góc quay quanh trục đó (1 tham số).

![Ba tham số đối xứng trong mặt phẳng Euclid và trên mặt cầu](/public/pi/tap1-so07/figures/euclid-symmetries.svg)

## Ba biểu diễn của mặt hyperbolic

Khác với mặt phẳng Euclid và mặt cầu (đều nhúng trọn vẹn được vào không gian Euclid 3 chiều), mặt hyperbolic không thể biểu diễn toàn bộ một cách đẳng cự trong $$\mathbb{R}^3$$. Do đó người ta sử dụng các mô hình chuẩn:

1. **Mô hình A (Nửa mặt phẳng trên Poincaré):** Gồm các số phức $$z = x + iy$$ với $$y > 0$$. Các đường trắc địa ("đường thẳng") là các nửa đường thẳng đứng hoặc các nửa đường tròn vuông góc với trục thực. Nhóm đối xứng là các biến đổi Möbius:
   $$z \mapsto \frac{az + b}{cz + d}$$
   với $$a, b, c, d \in \mathbb{R}$$ và $$ad - bc = 1$$ (tạo thành họ 3 tham số liên tục). Chẳng hạn, ánh xạ $$z \mapsto -1/z$$ cố định điểm $$i$$ và quay mặt hyperbolic quanh $$i$$ một góc $$\pi$$. Mô hình A bảo toàn góc nhưng làm biến dạng độ dài.
2. **Mô hình B (Đĩa Poincaré):** Gồm các số phức $$z = x + iy$$ thỏa mãn $$x^2 + y^2 < 1$$. Các "đường thẳng" là các đường kính hoặc cung tròn vuông góc với đường tròn đơn vị biên. Mô hình này cũng bảo toàn góc nhưng biến dạng độ dài.
3. **Mô hình C (Nhúng cục bộ vào $$\mathbb{R}^3$$):** Bảo toàn cả góc lẫn độ dài của tam giác và đường tròn, nhưng chỉ biểu diễn được một phần hữu hạn của mặt hyperbolic (trông như chiếc lá xà lách uốn lượn) và không trực quan hóa được các đối xứng.

![Hai biểu diễn bảo toàn góc của mặt hyperbolic: Mô hình A và Mô hình B](/public/pi/tap1-so07/figures/hyperbolic-models.svg)

## Phép lát và đối xứng ẩn

Trong nhóm đối xứng liên tục của mỗi hình học, ta xét các **nhóm rời rạc** tạo bởi các phép lát:

- Mặt phẳng Euclid có đúng **17** nhóm phép lát đối xứng khác nhau.
- Mặt hyperbolic có **vô hạn** phép lát đa dạng và phức tạp hơn nhiều, chẳng hạn phép lát $$(2, 3, 7)$$ bằng các tam giác hyperbolic có các góc $$\pi/2$$, $$\pi/3$$, $$\pi/7$$ (tổng ba góc luôn nhỏ hơn $$\pi$$). Nhờ sự phong phú vô hạn của các phép lát, mặt hyperbolic *"đối xứng hơn hình cầu và mặt phẳng Euclid"*.

![Phép lát mặt hyperbolic trong mô hình B và mô hình A](/public/pi/tap1-so07/figures/hyperbolic-tiling-237.svg)

## Biểu diễn số nguyên bằng tổng các số chính phương và đường elliptic

Những đối xứng vô hạn của phép lát hyperbolic tạo ra khái niệm **đối xứng ẩn** trong lý thuyết số:

### 1. Tổng của $$r$$ số chính phương
Xét hàm đếm $$A_r(N)$$ là số bộ $$r$$ số nguyên $$(n_1, \dots, n_r)$$ thỏa mãn $$n_1^2 + \dots + n_r^2 = N$$. Ta gom chúng vào hàm sinh chuỗi Fourier (dạng theta) trên nửa mặt phẳng trên ($$z = x + iy$$, $$y > 0$$):
$$\Theta_r(z) = 1 + A_r(1)e^{\pi i z} + A_r(2)e^{2\pi i z} + \dots + A_r(N)e^{N\pi i z} + \dots$$
Hàm $$\Theta_r(z)$$ bất biến khi thay $$z$$ bởi $$z + 2$$ và khi $$r$$ là bội của $$4$$ còn thỏa mãn đối xứng ẩn dưới phép quay hyperbolic $$z \mapsto -1/z$$:
$$\Theta_r\left(-\frac{1}{z}\right) = (-1)^{r/4} \times z^{r/2} \Theta_r(z).$$
Nhờ kiểm soát hành vi của $$\Theta_r(z)$$ tại $$y$$ nhỏ và $$y$$ lớn qua các miếng lát ở Hình 7, Carl Jacobi thu được công thức nổi tiếng cho trường hợp $$r = 8$$: số cách biểu diễn $$N$$ thành tổng của 8 số chính phương bằng $$16 \sum_{d \mid N} (-1)^{d+N} d^3$$.

### 2. Phương trình bậc ba và đường elliptic
Tương tự, với đường cong elliptic $$(E): Y^2 = X^3 + aX + b$$ ($$a, b \in \mathbb{Z}$$, vế phải không có nghiệm kép), gọi $$N_E(p)$$ là số nghiệm của $$(E)$$ modulo $$p$$ và đặt $$A_E(p) = p - N_E(p)$$. Định lý Taniyama–Weil (do Andrew Wiles chứng minh trong trường hợp bán ổn định) khẳng định tồn tại hàm sinh modular:
$$\Theta_E(z) = 1 + A_E(1)e^{2\pi i z} + A_E(2)e^{4\pi i z} + \dots + A_E(N)e^{2N\pi i z} + \dots$$
hội tụ trên nửa mặt phẳng trên và mang các đối xứng ẩn tương tự $$\Theta_r(z)$$. Hệ quả lừng danh của tính mô-đun này (kết hợp công trình của Serre, Frey và Ribet) chính là chứng minh **Định lý lớn Fermat**.
