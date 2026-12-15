---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "xoan-oc-euler-va-cac-ung-dung-trong-xay-dung-duong-giao-thong"
section: "Tìm hiểu Khoa học"
title: "Xoắn ốc Euler và các ứng dụng trong xây dựng đường giao thông"
author: "Nguyễn Hoàng Vũ"
pages: "54–61"
lang: vi
permalink: /pi/tap6-so05/xoan-oc-euler-va-cac-ung-dung-trong-xay-dung-duong-giao-thong/
---

Euler là một nhà toán học đã rất quen thuộc với chúng ta. Trong bài viết này, hãy cùng tìm hiểu về một đường xoắn ốc mang tên ông cùng sự xuất hiện của nó trong việc xây dựng các công trình giao thông.

## 1. Bernoulli, Euler và bài toán về thanh đàn hồi

Năm 1694, Jakob Bernoulli nêu ra bài toán vật lý về tính đàn hồi và đưa ra phương trình $$a^2 = sR$$, trong đó $$a$$ là hằng số, $$s$$ là độ dài cung và $$R$$ là bán kính cong tại điểm đang xét (độ cong $$\kappa = \frac{1}{R}$$).

Năm 1744, Euler thiết lập phương trình tham số cho đường cong này khi $$\kappa = \frac{s}{a^2}$$:

$$x(s) = \int_0^s \cos\left(\frac{u^2}{2a^2}\right) du, \qquad y(s) = \int_0^s \sin\left(\frac{u^2}{2a^2}\right) du.$$

Do bán kính cong $$R = \frac{a^2}{s}$$ giảm liên tục về $$0$$ khi $$s \to +\infty$$, đường cong cuộn xoắn ốc dần hội tụ về hai điểm giới hạn (tính qua hàm Gamma $$\Gamma\left(\frac{1}{2}\right) = \sqrt{\pi}$$):

$$\left(\pm \frac{a\sqrt{\pi}}{2}, \; \pm \frac{a\sqrt{\pi}}{2}\right).$$

![Đường xoắn ốc Euler (xoắn ốc Cornu)](/public/pi/tap6-so05/figures/hinh-06-xoan-oc-euler.svg)

## 2. Tích phân Fresnel và hiện tượng nhiễu xạ

Năm 1818, nhà vật lý Augustin-Jean Fresnel nghiên cứu nhiễu xạ ánh sáng qua khe hẹp và lập bảng cho hai tích phân:

$$C(s) = \int_0^s \cos\left(\frac{\pi t^2}{2}\right) dt, \qquad S(s) = \int_0^s \sin\left(\frac{\pi t^2}{2}\right) dt.$$

Năm 1874, Alfred Cornu đề xuất vẽ đồ thị tọa độ $$(C(s), S(s))$$ để giải bài toán nhiễu xạ bằng hình học; vì thế đường cong này còn được gọi là **xoắn ốc Cornu**. Năm 1886, Ernesto Cesàro đặt tên cho đường cong này là **clothoid** (theo tên nữ thần Clotho trong thần thoại Hy Lạp). Nhà toán học Đức Ludwig Burmester còn chế tạo bộ thước vẽ *French curve* dựa trên các đoạn của đường xoắn ốc Euler.

## 3. Ứng dụng trong xây dựng đường giao thông

Việc nối trực tiếp đoạn ray thẳng (gia tốc hướng tâm bằng $$0$$) vào đoạn ray cung tròn bán kính $$R$$ (gia tốc hướng tâm $$\frac{v^2}{R}$$) gây ra sự thay đổi gia tốc đột ngột. Năm 1880, Ellis Holbrook đề xuất sử dụng đoạn ray chuyển tiếp có độ cong thay đổi tuyến tính theo chiều dài, và năm 1890 Arthur Talbot đã tính toán chi tiết — thu được đúng xoắn ốc Euler. Ngày nay, đường clothoid được dùng rộng rãi trong:

- **Đoạn ray chuyển tiếp** của đường sắt hiện đại.
- **Các nút giao thông và đường cong chuyển làn** trên đường bộ cao tốc (tốc độ quay vô-lăng không đổi).
- **Đường ray tàu lượn siêu tốc** trong công viên giải trí.

Khi chiều dài đoạn chuyển tiếp ngắn, có thể giữ số hạng đầu trong khai triển chuỗi để dùng **đường cong đa thức bậc ba** xấp xỉ cho clothoid.

## 4. Vẽ đường xoắn ốc Euler với GeoGebra

Trong GeoGebra, tạo thanh trượt `t = Slider(-8, 8)`, xác định điểm `P = (Integral(cos(x^2/2), 0, t), Integral(sin(x^2/2), 0, t))` và vẽ quỹ tích `c = Locus(P, t)`.

## 5. Bài toán gọt vỏ quả cam

Một quả cam hình cầu bán kính $$1$$ được gọt thành một dải xoắn ốc mỏng có bề rộng không đổi $$\frac{1}{N}$$ ($$N \in \mathbb{N}^*$$) rồi trải phẳng. Tổng chiều dài dải là $$4\pi N$$ (tham số $$t \in [-2\pi N, 2\pi N]$$). Vì diện tích mặt cầu tỷ lệ tuyến tính với độ cao $$z$$ nên $$z = \frac{t}{2\pi N}$$. Sử dụng hình nón tiếp xúc với mặt cầu tại vĩ độ đang cắt, bán kính cong khi trải phẳng là

$$\rho = \sqrt{(2\pi N)^2 - t^2},$$

tức độ cong $$\kappa(t) = \frac{1}{\sqrt{(2\pi N)^2 - t^2}}$$, cho đường cong dạng tổng quát của clothoid:

$$x(t) = \int_0^t \cos\left(\int_0^u \frac{dv}{\sqrt{(2\pi N)^2 - v^2}}\right) du, \qquad y(t) = \int_0^t \sin\left(\int_0^u \frac{dv}{\sqrt{(2\pi N)^2 - v^2}}\right) du.$$

Khi $$N \to \infty$$, phần gần tâm của đường cong tiến về đúng xoắn ốc Euler.

## Phụ lục: Định lý cơ bản của các đường cong trong mặt phẳng

Xét hàm độ cong $$\kappa(s) = \frac{d\alpha}{ds}$$ theo độ dài cung $$s$$ (với $$\alpha$$ là góc nghiêng của tiếp tuyến). Từ $$x'(s) = \cos\alpha(s)$$ và $$y'(s) = \sin\alpha(s)$$, tích phân hai lần ta được:

$$x(s) = \int_0^s \cos\left(\int_0^u \kappa(t)\,dt + \alpha_0\right) du + x_0, \qquad y(s) = \int_0^s \sin\left(\int_0^u \kappa(t)\,dt + \alpha_0\right) du + y_0.$$

Như vậy, một đường cong phẳng trơn được xác định duy nhất (sai khác một phép quay và tịnh tiến) khi biết hàm độ cong $$\kappa(s)$$ theo độ dài cung $$s$$ cùng vị trí và hướng tiếp tuyến tại một điểm ban đầu.

---

### Tài liệu tham khảo

1. L. Bartholdi, A. Henriques (2012), *Orange Peels and Fresnel Integrals*, The Mathematical Intelligencer, 34(3).
2. J. Havil (2019), *Curves for the Mathematically Curious*, Princeton University Press.
3. R. Levien (2008), *The Euler Spiral: A Mathematical History*, UC Berkeley Technical Report EECS-2008-111.
