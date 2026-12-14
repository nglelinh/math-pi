---
layout: pi_article
issue_slug: "tap3-so08"
volume: 3
issue: 8
year: 2019
slug: "bai-toan-thu-ba-cua-hilbert"
section: "Toán học từ Cổ điển đến Hiện đại"
title: "Bài toán thứ ba của Hilbert"
author: "John Stillwell (dịch: Nguyễn Xuân Thọ)"
pages: "25-31"
lang: vi
permalink: /pi/tap3-so08/bai-toan-thu-ba-cua-hilbert/
---

*Tác giả: John Stillwell (Đại học San Francisco và Đại học Monash)*
*Người dịch: Nguyễn Xuân Thọ (Đại học Bách khoa Hà Nội)*

---

## Giới thiệu

Năm 1900, David Hilbert (1862–1943) đề xuất 23 bài toán lớn cho thế kỷ XX. **Bài toán thứ ba** là bài toán dễ giải nhất và được **Max Dehn** (1878–1952) giải quyết chỉ vài tháng sau đó:

> *Cho hai đa diện $$P$$ và $$Q$$ có cùng thể tích, liệu luôn luôn có thể cắt $$P$$ thành các đa diện nhỏ hơn mà sau khi ghép lại ta được đa diện $$Q$$?*

Hai đa diện (hoặc đa giác) thỏa mãn tính chất này gọi là **phân tích tương đương** (*equidecomposable*).

---

## Trường hợp 2 chiều: Mọi đa giác cùng diện tích đều phân tích tương đương

1. Hai hình bình hành có chung cạnh đáy và chiều cao là phân tích tương đương.
2. Hai hình chữ nhật có cùng diện tích là phân tích tương đương (cùng phân tích tương đương với một hình bình hành trung gian).
3. Với hai đa giác $$P, Q$$ có cùng diện tích bất kỳ: chia $$P$$ thành các tam giác nhỏ, biến đổi mỗi tam giác thành hình chữ nhật, rồi đưa mỗi hình chữ nhật về cạnh đáy $$1$$ và xếp chồng lên nhau thành hình chữ nhật $$R$$ cố định. $$Q$$ cũng phân tích tương đương với $$R$$, nên $$P$$ và $$Q$$ phân tích tương đương.

![Chia và ghép tam giác thành hình chữ nhật](/public/pi/tap3-so08/figures/hilbert-3-cat-ghep-da-giac.svg)

---

## Bài toán chia nhỏ hình chữ nhật và khái niệm ten-xơ

Nếu *không cho phép xoay* (chỉ tịnh tiến và cắt dọc/ngang), ta không thể cắt hình vuông đơn vị $$1 \otimes 1$$ để ghép thành hình chữ nhật cạnh $$\frac{1}{\sqrt{2}}$$ và $$\sqrt{2}$$.

Để chứng minh, ta gắn mỗi hình chữ nhật cạnh $$x, y$$ với ký hiệu ten-xơ $$x \otimes y$$ tuân theo tính chất song tuyến tính:

$$(a + b) \otimes \alpha = a \otimes \alpha + b \otimes \alpha, \qquad a \otimes (\alpha + \beta) = a \otimes \alpha + a \otimes \beta.$$

Sử dụng khái niệm **độc lập hữu tỉ** (*rational independence*): các số $$\alpha_1, \dots, \alpha_n$$ độc lập hữu tỉ nếu $$r_1 \alpha_1 + \dots + r_n \alpha_n = 0$$ ($$r_i \in \mathbb{Q}$$) kéo theo $$r_1 = \dots = r_n = 0$$.

**Định lý cơ bản về ten-xơ:** *Nếu $$\alpha_1, \dots, \alpha_n$$ độc lập hữu tỉ thì $$x_1 \otimes \alpha_1 + \dots + x_n \otimes \alpha_n = 0$$ khi và chỉ khi $$x_1 = \dots = x_n = 0$$.* (Chứng minh bằng cách chọn hàm cộng tính $$F$$ trên cơ sở hữu tỉ sao cho $$F(\alpha_i) = 1$$ và $$F(\alpha_j) = 0$$ với $$j \ne i$$.)

Vì $$1$$ và $$\sqrt{2}$$ độc lập hữu tỉ nên $$1 \otimes 1 \ne \frac{1}{\sqrt{2}} \otimes \sqrt{2}$$.

---

## Định lý Dehn và bất biến Jessen

Năm 1960, nhà toán học Đan Mạch Borge Jessen đơn giản hóa chứng minh của Dehn bằng cách gắn với mỗi đa diện $$P$$ một tổng ten-xơ (**phiếm hàm Jessen**):

$$J(P) = a_1 \otimes \alpha_1 + \dots + a_n \otimes \alpha_n,$$

trong đó $$a_i$$ là độ dài cạnh thứ $$i$$ và $$\alpha_i$$ là góc nhị diện giữa hai mặt kề tại cạnh đó, bổ sung quy tắc $$a \otimes \pi = 0$$. Khi ghép hai đa diện $$P_1, P_2$$ thành $$P$$, ta có tính cộng tính:

$$J(P) = J(P_1) + J(P_2).$$

Do đó, nếu $$P$$ và $$Q$$ phân tích tương đương thì $$J(P) = J(Q)$$. Với quy tắc $$a \otimes \pi = 0$$, định lý cơ bản phát biểu: *nếu $$\alpha_1, \dots, \alpha_n$$ và $$\pi$$ độc lập hữu tỉ thì $$\sum x_i \otimes \alpha_i = 0$$ khi và chỉ khi mọi $$x_i = 0$$.*

---

## Hình tứ diện đều và hình lập phương không phân tích tương đương

- **Hình lập phương đơn vị:** có $$12$$ cạnh độ dài $$1$$ và góc nhị diện $$\frac{\pi}{2}$$, nên

$$J(\text{cube}) = 12 \cdot \left(1 \otimes \frac{\pi}{2}\right) = 6 \otimes \pi = 0.$$

- **Hình tứ diện đều:** góc nhị diện $$\alpha$$ thỏa mãn $$\cos \alpha = \frac{1}{3}$$.

![Góc nhị diện của hình tứ diện đều](/public/pi/tap3-so08/figures/hilbert-3-tu-dien-deu.svg)

Ta chứng minh $$\alpha$$ không phải là bội hữu tỉ của $$\pi$$. Thật vậy, nếu $$m\alpha = n\pi$$ với $$m, n \in \mathbb{Z} \setminus \{0\}$$ thì $$\cos(m\alpha) = \pm 1$$. Từ công thức

$$\cos(m + 1)\alpha = \frac{2}{3} \cos m\alpha - \cos(m - 1)\alpha,$$

bằng quy nạp ta thấy $$\cos m\alpha = \frac{p_m}{3^m}$$ với tử số $$p_m$$ không chia hết cho $$3$$ (vì $$p_{m+1} = 2p_m - 9p_{m-1}$$). Do đó $$\cos m\alpha \ne \pm 1$$ với mọi $$m \ge 1$$.

Suy ra $$\alpha$$ và $$\pi$$ độc lập hữu tỉ, nên $$J(\text{tetrahedron}) = 6a \otimes \alpha \ne 0 = J(\text{cube})$$. Vậy **hình tứ diện đều và hình lập phương có cùng thể tích không phân tích tương đương với nhau** — giải quyết phủ định Bài toán thứ ba của Hilbert.
