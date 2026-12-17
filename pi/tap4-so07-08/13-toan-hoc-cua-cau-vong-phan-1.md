---
layout: pi_article
issue_slug: "tap4-so07-08"
volume: 4
issue: "7-8"
year: 2020
slug: "toan-hoc-cua-cau-vong-phan-1"
section: "Tìm hiểu Khoa học"
title: "Toán học của cầu vồng — Phần I: Hình dạng và màu sắc của cầu vồng"
author: "Nguyễn Hoàng Vũ"
pages: "57–61"
lang: vi
permalink: /pi/tap4-so07-08/toan-hoc-cua-cau-vong-phan-1/
---

*Viện Sinh học và Môi trường Đông Dương.*

## 1. Giới thiệu

Cầu vồng là một hiện tượng đẹp và quen thuộc trong đời sống, xuất hiện nhiều trong thần thoại (như cây cầu Bifrost trong thần thoại Viking). Tuy nhiên, việc giải thích một cách khoa học các chi tiết về hình dạng, màu sắc và vị trí của cầu vồng trên bầu trời đòi hỏi các công cụ của hình học, giải tích và các định luật vật lý.

## 2. Tại sao ta trông thấy cầu vồng

René Descartes, trong cuốn sách *Discours sur la méthode* (*Bản về phương pháp*), là người đầu tiên sử dụng toán học để nghiên cứu hiện tượng cầu vồng. Khi một tia sáng đi tới giọt nước hình cầu, nó bị khúc xạ vào trong giọt nước, phản xạ bên trong một hoặc nhiều lần rồi ló ra ngoài theo định luật khúc xạ ánh sáng:

$$\sin i = n \sin r,$$

với $$i$$ là góc tới, $$r$$ là góc khúc xạ và $$n$$ là chiết suất của môi trường (lấy $$n = 4/3$$ cho nước đối với không khí).

Xét trường hợp tia sáng phản xạ **một lần** bên trong giọt nước mưa. Độ lệch $$D$$ của tia ló so với tia ban đầu (tính theo radian) là:

$$D = 2\pi + 2i - 4r = 2\pi + 2i - 4\arcsin\left(\frac{\sin i}{n}\right).$$

*(Tính bằng độ: tổng góc lệch là $$(i - r) + (180^\circ - 2r) + (i - r)$$.)*

![Đường đi tia sáng qua giọt nước và đồ thị độ lệch D theo góc tới i](/public/pi/tap4-so07-08/figures/fig14_rainbow_refraction.svg)

Lấy đạo hàm $$D'(i)$$ với $$(\arcsin x)' = \frac{1}{\sqrt{1 - x^2}}$$, ta chứng minh được hàm số $$D(i)$$ có duy nhất một cực tiểu ứng với:

$$\cos i = \sqrt{\frac{n^2 - 1}{3}}.$$

Với $$n = 4/3$$, góc tới cực tiểu là $$i_m \approx 60^\circ$$ (chính xác hơn đối với ánh sáng đỏ là $$i_m = 59{,}58^\circ$$, cho góc lệch cực tiểu $$D_m = 137{,}48^\circ$$). Chùm tia song song từ mặt trời chiếu vào giọt nước sẽ tập trung dày đặc nhất quanh hướng của tia ứng với cực tiểu $$i_m$$ (khoảng biến thiên $$J_1$$ của $$D$$ quanh $$i_m$$ nhỏ hơn nhiều so với khoảng $$J_2$$ xa hơn), tạo nên hiện tượng tụ quang (*caustic*) mà Huygens đã nghiên cứu.

## 3. Màu của cầu vồng

Descartes tính được góc xuất hiện của cầu vồng nhưng chưa giải thích được màu sắc. Đến năm 1666, Isaac Newton thực hiện thí nghiệm tán sắc ánh sáng qua lăng kính và chỉ ra rằng chiết suất của nước phụ thuộc vào bước sóng ánh sáng (ánh sáng đỏ bị khúc xạ ít nhất, ánh sáng tím bị khúc xạ nhiều nhất; phổ màu là liên tục chứ không chỉ có 7 màu):

| Bước sóng (nm) | Chiết suất trong nước | Màu sắc |
| :---: | :---: | :--- |
| 400 | 1.34451 | Tím |
| 425 | 1.34235 | Chàm – Tím |
| 450 | 1.34055 | Lam |
| 475 | 1.33903 | Lam – Lục |
| 500 | 1.33772 | Lục |
| 525 | 1.33659 | Lục |
| 550 | 1.33560 | Lục – Vàng |
| 575 | 1.33472 | Vàng |
| 600 | 1.33393 | Cam |
| 625 | 1.33322 | Cam – Đỏ |
| 650 | 1.33257 | Đỏ |
| 675 | 1.33197 | Đỏ |
| 700 | 1.33141 | Đỏ |

## 4. Chiếc cầu trên bầu trời và cầu vồng thứ cấp

Đối với ánh sáng đỏ, tia ló ở góc lệch cực tiểu $$D_m = 137{,}48^\circ$$ tạo với tia $$L$$ (tia qua mắt người quan sát và song song với tia sáng mặt trời ban đầu) một góc:

$$r_f = 180^\circ - 137{,}48^\circ = 42{,}52^\circ.$$

Tập hợp tất cả các tia đi tới mắt tạo với $$L$$ một góc $$42{,}52^\circ$$ lập thành một **mặt hình nón** có đỉnh là mắt người quan sát. Khi nhìn từ đỉnh nón, ta thấy một cung tròn (phần dưới bị mặt đất che khuất).

![Hình nón quan sát cầu vồng chính và so sánh cầu vồng thứ cấp](/public/pi/tap4-so07-08/figures/fig15_rainbow_cone.svg)

Một số hệ quả thú vị từ mô hình hình nón:
- Người quan sát chỉ thấy cầu vồng khi **quay lưng về phía mặt trời**.
- Phần bên trong hình nón bao giờ cũng **sáng hơn** phần bên ngoài (do có thêm ánh sáng từ các giọt nước nằm trong hình nón chiếu tới mắt).
- Hai người đứng cạnh nhau nhìn thấy hai cầu vồng tạo bởi hai tập hợp giọt nước khác nhau.

**Cầu vồng thứ cấp** (cầu vồng phụ nằm bên ngoài cầu vồng chính) được tạo ra bởi các tia bị phản xạ **hai lần** trong giọt nước mưa. Góc quan sát lớn hơn (khoảng $$51^\circ$$ đối với tia màu đỏ), và thứ tự màu sắc bị **đảo ngược** (đỏ ở trong, tím ở ngoài). Khoảng tối nằm giữa cầu vồng chính và cầu vồng phụ được gọi là **vành Alexander**.

## Bài tập

1. Chứng minh $$(\arcsin x)' = \frac{1}{\sqrt{1 - x^2}}$$. *(Gợi ý: viết lại thành $$\cos y = x$$ và dùng quy tắc đạo hàm của hàm hợp.)*
2. Biết $$D = 2\pi + 2i - 4r = 2\pi + 2i - 4\arcsin(\sin i / n)$$. Hãy chứng minh $$D' = 0$$ có một nghiệm ứng với $$\cos i = \sqrt{(n^2 - 1)/3}$$.
3. Tương tự cho trường hợp phản xạ một lần, hãy tính góc tới để có góc lệch cực tiểu cho trường hợp phản xạ hai lần và chứng minh khi đó góc ở đỉnh hình nón quan sát là $$51^\circ$$ với tia màu đỏ (dùng giá trị chiết suất theo bảng trong bài).
