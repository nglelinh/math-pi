---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "02-ly-thuyet-nut-va-da-thuc-jones"
section: "Toán học từ cổ điển đến hiện đại"
title: "Lý thuyết nút và đa thức Jones (tiếp theo và hết)"
author: "Lê Tự Quốc Thắng"
pages: "8–12"
lang: vi
permalink: /pi/tap2-so03/02-ly-thuyet-nut-va-da-thuc-jones/
---

## IV. Một số bất biến kết

### 4.1. Chỉ số kết

Giả sử $$D$$ là một lược đồ kết định hướng và $$c$$ là một điểm kép của $$D$$. Ta định nghĩa dấu $$\mathrm{sign}(c) \in \{1, -1\}$$ bằng cách xoay đoạn trên tại $$c$$ ngược chiều kim đồng hồ cho đến khi trùng với đoạn dưới: nếu hướng của chúng trùng nhau thì $$\mathrm{sign}(c) = 1$$, ngược lại $$\mathrm{sign}(c) = -1$$.

![Dấu điểm kép và kết Hopf](/public/pi/tap2-so03/figures/knot-linking-sign.svg)

Giả sử $$D$$ có đúng 2 thành phần $$D_1$$ và $$D_2$$. Định nghĩa **chỉ số kết** (linking number):

$$\mathrm{lk}(D) = \frac{1}{2} \sum_{c \in D_1 \cap D_2} \mathrm{sign}(c).$$

**Định lý 4.3.** *Nếu $$L$$ là kết định hướng có 2 thành phần với lược đồ $$D$$, thì $$\mathrm{lk}(L) = \mathrm{lk}(D)$$ là một bất biến của $$L$$ (luôn là số nguyên).*

- **Ví dụ:** Với không-kết 2 thành phần $$U_2$$, ta có $$\mathrm{lk}(U_2) = 0$$. Với kết định hướng Hopf $$H$$, $$\mathrm{lk}(H) = 1 \neq 0$$, suy ra $$H$$ không thể tách rời thành $$U_2$$. Tuy nhiên, kết Whitehead $$W$$ có $$\mathrm{lk}(W) = 0$$ dù trực giác cho thấy $$W$$ không tương đương với $$U_2$$; do đó ta cần bất biến mạnh hơn.

### 4.2. Đa thức Kauffman của lược đồ kết

Ký hiệu $$\mathbb{Z}[q^{\pm 1}]$$ là tập các đa thức Laurent biến $$q$$ với hệ số nguyên, đặt $$\delta = -q^2 - q^{-2}$$. Với lược đồ kết không định hướng $$D$$, đa thức Kauffman $$\langle D \rangle \in \mathbb{Z}[q^{\pm 1}]$$ được xác định duy nhất bởi:

$$\langle D \rangle = q\langle D_{c,+} \rangle + q^{-1}\langle D_{c,-} \rangle, \qquad \langle U_n \rangle = \delta^n = (-q^2 - q^{-2})^n$$

trong đó $$D_{c,+}$$ và $$D_{c,-}$$ lần lượt là *giải kỳ dị dương* và *giải kỳ dị âm* tại điểm kép $$c$$, còn $$U_n$$ là lược đồ gồm $$n$$ thành phần rời nhau không có điểm kép.

![Phép giải kỳ dị dương và âm của đa thức Kauffman](/public/pi/tap2-so03/figures/knot-skein-kauffman.svg)

Khai triển qua tất cả các điểm kép $$C$$ của $$D$$ cho công thức tổng quát:

$$\langle D \rangle = \sum_{\varepsilon : C \to \{1, -1\}} q^{\sum_{c \in C} \varepsilon(c)} (-q^2 - q^{-2})^{\#(D_\varepsilon)}.$$

**Mệnh đề 4.7.** *Đa thức $$\langle D \rangle$$ bất biến dưới các phép biến đổi Reidemeister $$R_0, R_2, R_3$$. Dưới $$R_1$$, việc thêm một vòng xoắn dương hoặc âm nhân $$\langle D \rangle$$ với $$-q^3$$ hoặc $$-q^{-3}$$.*

### 4.3. Đa thức Jones

Với lược đồ kết có hướng $$D$$, đặt tổng dấu (writhe):

$$w(D) = \sum_{c \in C} \mathrm{sign}(c), \qquad J(D) = (-q^3)^{-w(D)} \langle D \rangle.$$

**Định lý 4.8.** *$$J(D)$$ bất biến dưới mọi phép biến đổi $$\vec{R}_i$$ ($$i = 0,1,2,3,4$$), nên xác định một bất biến $$J(L)$$ của kết có hướng $$L$$, gọi là **đa thức Jones**.*

- **Ví dụ 4.10:** Nút ba lá phải $$T$$ và nút ba lá trái $$T^*$$ (ảnh đối xứng gương của $$T$$) có đa thức Jones khác nhau và khác không-nút $$U$$:

$$J(T) = (q^2 + q^{-2})(q^{-16} - q^{-12} - q^{-4}), \qquad J(T^*) = (q^2 + q^{-2})(q^{16} - q^{12} - q^4).$$

### 4.4. Đối xứng gương và 4.5. Quan hệ skein

Nếu $$L^*$$ là ảnh đối xứng gương của $$L$$, thì $$J(L^*)(q) = J(L)(q^{-1})$$. Do đó $$L$$ là **bất đối** (chiral) nếu $$J(L)(q) \neq J(L)(q^{-1})$$. Đa thức Jones phát hiện được tất cả các nút bất đối có số điểm kép nhỏ hơn 9.

**Định lý 4.14 (Quan hệ skein).** *Tồn tại duy nhất một bất biến kết định hướng $$J$$ thỏa mãn:*

$$q^4 J(D_+) - q^{-4} J(D_-) = (q^{-2} - q^2) J(D_0), \qquad J(U) = -q^2 - q^{-2}.$$

Đa thức Jones phân biệt được kết Milnor (năm 1957) với không-kết, và cho tới nay giả thuyết nổi tiếng *"Đa thức Jones phân biệt được không-nút"* vẫn là một bài toán mở lớn của tôpô học hiện đại.
