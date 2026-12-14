---
layout: pi_article
issue_slug: "tap4-so09"
volume: 4
issue: 9
year: 2020
slug: "toan-hoc-cua-cau-vong-phan-2"
section: "Tìm hiểu Khoa học"
title: "Toán học của cầu vồng (Phần II: Cầu vồng và tích phân)"
author: "Nguyễn Hoàng Vũ"
pages: "42–47"
lang: vi
permalink: /pi/tap4-so09/toan-hoc-cua-cau-vong-phan-2/
---

*Ở Phần I, quang hình học đã giải thích góc tạo bởi cầu vồng chính và cầu vồng phụ. Phần II đi sâu vào lý thuyết sóng ánh sáng của George B. Airy để lý giải những cung màu tím nhạt xen kẽ xanh nhạt (vành phụ) bên trong vành tím của cầu vồng.*

## 1. Hàm số Airy

Khi nhìn kỹ vào phía trong vành tím của cầu vồng, ta thường thấy các cung màu tím nhạt xen kẽ xanh nhạt — hiện tượng giao thoa sóng mà quang hình học không giải thích được.

Dựa trên nguyên lý Huygens–Fresnel, nhà toán học – thiên văn học người Anh **George B. Airy** xét một **mặt sóng hiệu dụng** (cho các tia ló giống với các tia ra khỏi giọt nước mưa) có phương trình:

$$y = -cx^3 \quad (c > 0)$$

trong hệ trục tọa độ có trục hoành trùng với tia tụ quang.

![Mặt sóng hiệu dụng của Airy và góc lệch theta](/public/pi/tap4-so09/figures/airy-wavefront-rainbow.svg)

Xét hiệu quang trình $$\delta_x$$ của tia xuất phát từ $$(x, y)$$ so với tia tụ quang tại gốc $$(0, 0)$$ dưới góc lệch $$\theta$$:

$$\delta_x = x\sin\theta + y\cos\theta.$$

Tổng hợp tất cả các sóng ánh sáng xuất phát từ mặt sóng, biên độ sóng tổng hợp tại góc lệch nhỏ $$\theta$$ tỉ lệ với:

$$\int_{0}^{\infty} \cos 2\pi\left(\frac{-cx^3\cos\theta + x\theta}{\lambda}\right)\,dx.$$

Đổi biến số, ta thu được công thức tích phân của Airy:

$$C \int_{0}^{\infty} \cos\frac{\pi}{2}\left(s^3 - ms\right)\,ds,$$

trong đó $$m$$ tỉ lệ với góc lệch $$\theta$$, còn hằng số $$C$$ phụ thuộc bước sóng $$\lambda$$, kích thước giọt mưa và cường độ ánh sáng mặt trời. Từ đó định nghĩa **hàm số Airy**:

$$\mathrm{Ai}(m) = \int_{0}^{\infty} \cos\frac{\pi}{2}\left(x^3 - mx\right)\,dx.$$

Mỗi nghiệm $$\mathrm{Ai}(x) = 0$$ tương ứng với một vạch tối do giao thoa triệt tiêu, còn các cực đại của $$\mathrm{Ai}^2(x)$$ tạo nên các vành sáng phụ (đã được W. H. Miller kiểm chứng bằng thực nghiệm năm 1841).

## 2. Tính giá trị hàm số Airy và chuỗi De Morgan

Ở thời đại chưa có máy tính điện tử, Airy đã tính $$41$$ giá trị của $$\mathrm{Ai}(x)$$ trên đoạn $$[-4{,}0;\, 5{,}6]$$ bằng cách chia tích phân tại $$u = 2$$: phần trên $$[0, 2]$$ dùng công thức xấp xỉ bậc $$4$$ (tính $$5166$$ giá trị bằng bảng lượng giác của D'Alembert), phần đuôi từ $$2$$ đến $$\infty$$ dùng tích phân từng phần cho chuỗi tiệm cận.

Nhà toán học **Augustus De Morgan** đề xuất biểu diễn hàm Airy bằng chuỗi lũy thừa (chuỗi Taylor):

$$\mathrm{Ai}(m) = \mathrm{Ai}(0)\left(1 + \frac{m^3}{3!} + \frac{1\cdot 4\, m^6}{6!} + \frac{1\cdot 4\cdot 7\, m^9}{9!} + \dots\right) + \mathrm{Ai}'(0)\left(m + \frac{2\, m^4}{4!} + \frac{2\cdot 5\, m^7}{7!} + \dots\right),$$

với $$\mathrm{Ai}(0)$$ và $$\mathrm{Ai}'(0)$$ biểu diễn qua hàm Gamma $$\Gamma$$:

$$\mathrm{Ai}(0) = \frac{1}{3^{2/3}\Gamma(2/3)}, \qquad \mathrm{Ai}'(0) = -\frac{1}{3^{1/3}\Gamma(1/3)}.$$

## 3. Xấp xỉ tiệm cận của Stokes

Chuỗi Taylor chỉ thuận tiện khi $$\lvert m \rvert$$ nhỏ; với $$\lvert m \rvert$$ lớn, các số hạng phình to và triệt tiêu lẫn nhau gây sai số lớn. **George Gabriel Stokes** đã tìm ra các **chuỗi tiệm cận** rất chính xác cho hai miền:
- Với $$m > 0$$: chuỗi biểu diễn $$\mathrm{Ai}(m)$$ qua dao động điều hòa tắt dần (giải thích các vành phụ giao thoa bên trong cầu vồng).
- Với $$m < 0$$: chuỗi giảm nhanh theo hàm mũ (giải thích vùng tối Alexander bên ngoài tia tụ quang).

Nghiên cứu hàm Airy đã mở ra nhiều khái niệm quan trọng cho giải tích phức (như hiện tượng Stokes) — một minh chứng tuyệt đẹp cho sự tương hỗ giữa Toán học và Vật lý.
