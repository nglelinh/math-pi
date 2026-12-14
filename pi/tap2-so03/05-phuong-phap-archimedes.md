---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "05-phuong-phap-archimedes"
section: "Lịch sử Toán học"
title: "Phương pháp Archimedes tính diện tích và thể tích các hình, khối quen thuộc"
author: "Đỗ Trọng Đạt, Phó Đức Tài"
pages: "34–36"
lang: vi
permalink: /pi/tap2-so03/05-phuong-phap-archimedes/
---

Archimedes (287–212 TCN) là nhà toán học, vật lý, cơ học và thiên văn học kiệt xuất của Hy Lạp cổ đại. Kết quả mà ông tâm đắc nhất — được khắc ngay trên bia mộ của mình — là tỷ lệ thể tích và diện tích giữa khối trụ ngoại tiếp và khối cầu nội tiếp luôn bằng $$3 : 2$$.

## Nguyên lý Cavalieri và thể tích khối cầu

Trước Archimedes, người Ai Cập và Hy Lạp đã biết công thức thể tích hình trụ $$V = \pi h R^2$$ và hình nón $$V = \frac{1}{3} \pi h R^2$$. Để tính thể tích khối cầu bán kính $$R$$, Archimedes sử dụng ý tưởng mà ngày nay gọi là **nguyên lý Cavalieri**: *Nếu hai khối có cùng chiều cao được đặt giữa hai mặt phẳng song song sao cho mọi mặt phẳng song song cắt hai khối theo các thiết diện có diện tích bằng nhau, thì hai khối có cùng thể tích.*

![Khối cầu nội tiếp khối trụ và hai khối nón đỉnh O1](/public/pi/tap2-so03/figures/archimedes-cylinder-sphere-cones.svg)

**Định lý 1.** *Mọi khối cầu đều có thể tích bằng $$\frac{2}{3}$$ thể tích khối trụ ngoại tiếp nó.*

**Chứng minh:** Xét khối cầu tâm $$O$$ bán kính $$R$$ nội tiếp khối trụ bán kính đáy $$R$$, chiều cao $$2R$$, và hai khối nón chung đỉnh $$O_1$$ có đáy là hai đáy của khối trụ (chiều cao $$R$$). Tại mặt phẳng ngang cách tâm $$O$$ một khoảng $$l$$:

- Mặt cắt qua hình tròn bán kính $$AC = R$$ của khối trụ có diện tích $$\pi R^2$$.
- Theo định lý Pythagoras, bán kính thiết diện khối cầu là $$AB = \sqrt{R^2 - l^2}$$, nên diện tích mặt cắt khối cầu là $$\pi (R^2 - l^2)$$.
- Hiệu diện tích giữa mặt cắt khối trụ và mặt cắt khối cầu (phần hình vành khuyên tạo bởi $$BC$$) là $$\pi R^2 - \pi (R^2 - l^2) = \pi l^2$$.
- Trong khi đó, mặt cắt qua khối nón đỉnh $$O_1$$ ở độ cao $$l$$ có bán kính $$A_1 D = l$$, nên diện tích cũng đúng bằng $$\pi l^2$$.

Suy ra thể tích phần không gian nằm giữa mặt cầu và mặt trụ bằng tổng thể tích hai khối nón, tức là $$\frac{1}{3}$$ thể tích khối trụ. Vậy thể tích khối cầu bằng $$1 - \frac{1}{3} = \frac{2}{3}$$ thể tích khối trụ:

$$V_{\text{khối cầu}} = \frac{2}{3} \cdot (2R)(\pi R^2) = \frac{4}{3} \pi R^3.$$

## Diện tích mặt cầu

**Định lý 2.** *Mọi mặt cầu đều có diện tích bằng $$\frac{2}{3}$$ diện tích toàn phần của mặt trụ ngoại tiếp nó.*

**Chứng minh:** Chia nhỏ mặt cầu thành các tam giác nhỏ (tam giác phân) rồi nối các đỉnh với tâm $$O$$ để tạo thành các khối tứ diện có chiều cao tiến tới $$R$$. Tổng thể tích các tứ diện tiến tới $$\frac{1}{3} R \cdot S_{\text{mặt cầu}}$$, suy ra:

$$S_{\text{mặt cầu}} = \frac{3 V_{\text{khối cầu}}}{R} = 3 \left(\frac{4}{3} \pi R^3\right) / R = 4\pi R^2.$$

Trong khi đó, diện tích toàn phần của hình trụ ngoại tiếp là $$S_{\text{xung quanh}} + 2 S_{\text{đáy}} = 2\pi R(2R) + 2\pi R^2 = 6\pi R^2$$, nên $$S_{\text{mặt cầu}} = \frac{2}{3} S_{\text{trụ}}$$. Đặc biệt, diện tích xung quanh của mặt trụ cũng bằng $$4\pi R^2$$ — hệ quả của phép chiếu đẳng diện (bảo toàn diện tích) từ mặt cầu lên mặt trụ dùng trong bản đồ địa lý.
