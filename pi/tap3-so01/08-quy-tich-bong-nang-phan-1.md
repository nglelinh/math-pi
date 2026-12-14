---
layout: pi_article
issue_slug: "tap3-so01"
volume: 3
issue: 1
year: 2019
slug: "quy-tich-bong-nang-phan-1"
section: "Trạm Thiên văn"
title: "Quỹ tích bóng nắng (Phần 1)"
author: "Phạm Vũ Lộc"
pages: "49–51"
lang: vi
permalink: /pi/tap3-so01/quy-tich-bong-nang-phan-1/
---

*Phạm Vũ Lộc*

Trong các số trước, các loại đồng hồ mặt trời cùng nguyên lý hoạt động của chúng đã được giới thiệu. Ở số này, ta thử đi sâu hơn: đi tìm quỹ tích bóng nắng của đầu một cọc thẳng đứng trên mặt đất có dạng đường gì?

Ở số *Pi* đầu tiên tháng 1/2017, vấn đề này đã được đề cập sơ bộ dưới dạng một bài tập trong kỳ thi Vật lý thiên văn và Thiên văn học quốc tế IOAA 2016. Cụ thể, Mặt Trời mỗi ngày quay một vòng quanh thiên trục theo nhật động. Đồng thời, trong năm, xích vĩ của nó thay đổi lên xuống phía Bắc và Nam so với Xích đạo trời và tương ứng xa nhất vào hai ngày Hạ chí và Đông chí. Vì thế, đường tròn nhật động hàng ngày của nó cũng xê dịch lên xuống và luôn song song với Xích đạo trời. Nếu coi đầu cọc là một điểm trong không gian, thì tia nắng Mặt Trời chiếu tới nó trong ngày sẽ vẽ thành một mặt nón. Tùy vào vĩ độ mà thiên trục (cũng là trục của mặt nón) hướng xuống mặt đất với các góc khác nhau. Nói cách khác, mặt đất như một cát diện cắt mặt nón tạo thành các đường conic khác nhau tùy theo vĩ độ, đó cũng là quỹ tích bóng nắng của đầu cọc in trên mặt đất (Hình 1).

![Mặt nón tia nắng và quỹ tích bóng nắng trên mặt đất](/public/pi/tap3-so01/figures/p49-hinh1.svg)

*Hình 1*

![Tam giác thiên văn PZS cho thiên thể S](/public/pi/tap3-so01/figures/p49-hinh2.svg)

*Hình 2*

Xét tam giác thiên văn $$PZS$$ cho thiên thể $$S$$ trong Hình 2, với $$\phi$$ là vĩ độ địa phương, $$\delta$$ là xích vĩ Mặt Trời, $$h$$ là cao độ Mặt Trời và $$A$$ là phương vị Mặt Trời tính từ hướng Nam quay theo chiều hướng sang Tây. Theo định lý hàm số cos, ta có:

$$\cos(90^\circ - h) = \cos(90^\circ - \phi)\cos(90^\circ - \delta) + \sin(90^\circ - \phi)\sin(90^\circ - \delta)\cos P$$

$$\sin h = \sin\phi \sin\delta + \cos\phi \cos\delta \cos P$$

$$\cos\phi \cos\delta \cos P = \sin h - \sin\phi \sin\delta \qquad (1)$$

và

$$\sin(90^\circ - h)\cos Z = \cos(90^\circ - \delta)\sin(90^\circ - \phi) - \sin(90^\circ - \delta)\cos(90^\circ - \phi)\cos P$$

$$\cos h \cdot \cos Z = \sin\delta \cdot \cos\phi - \cos\delta \cdot \sin\phi \cdot \cos P$$

$$\cos\delta \cdot \sin\phi \cdot \cos P = \sin\delta \cdot \cos\phi - \cos h \cdot \cos Z \qquad (2)$$

Chia $$(2)$$ cho $$(1)$$:

$$\tan\phi = \frac{\sin\delta \cdot \cos\phi - \cos h \cdot \cos Z}{\sin h - \sin\phi \cdot \sin\delta} \qquad (3)$$

Nếu gọi $$l$$ là độ dài cọc và $$r$$ là khoảng cách từ chân tới đầu bóng cọc, ta có:

$$\frac{l}{r} = \tan h = \frac{\sin h}{\sqrt{1 - \sin^2 h}} \Rightarrow l^2 - l^2 \sin^2 h = r^2 \sin^2 h \Rightarrow \sin h = \frac{l}{\sqrt{l^2 + r^2}}.$$

Tương tự:

$$\frac{l}{r} = \tan h = \frac{\sqrt{1 - \cos^2 h}}{\cos h} \Rightarrow \cos h = \frac{r}{\sqrt{l^2 + r^2}}.$$

$$\sin h, \cos h \ge 0$$ vì chỉ có bóng nắng khi Mặt Trời ở trên chân trời, nên cao độ $$h$$ dương. Thay vào $$(3)$$:

$$\tan\phi = \frac{\sin\delta \cdot \cos\phi - \dfrac{r}{\sqrt{l^2 + r^2}} \cdot \cos Z}{\dfrac{l}{\sqrt{l^2 + r^2}} - \sin\phi \cdot \sin\delta}.$$

Nếu xây dựng một hệ trục tọa độ với $$Ox$$ hướng Bắc và $$Oy$$ hướng Tây[^1], thì tọa độ cực của đầu bóng cọc sẽ là $$(r, \theta)$$. Dễ dàng nhận thấy trong Hình 2, $$A = 180^\circ - \widehat{Z}$$ và $$\theta = -A$$ nên $$\cos\theta = -\cos Z$$. Ta có phương trình theo tọa độ cực của đầu bóng:

$$\tan\phi = \frac{\sin\delta \cdot \cos\phi + \dfrac{r}{\sqrt{l^2 + r^2}} \cdot \cos\theta}{\dfrac{l}{\sqrt{l^2 + r^2}} - \sin\phi \sin\delta}.$$

Để chuyển qua tọa độ Đề-các, ta đặt: $$x = r\cos\theta$$, $$y = r\sin\theta$$ và có $$x^2 + y^2 = r^2$$. Thay vào, ta được:

$$\tan\phi = \frac{\sin\delta \cdot \cos\phi + \dfrac{\sqrt{x^2 + y^2}}{\sqrt{l^2 + x^2 + y^2}} \cdot \dfrac{x}{\sqrt{x^2 + y^2}}}{\dfrac{l}{\sqrt{l^2 + x^2 + y^2}} - \sin\phi \cdot \sin\delta}.$$

$$\frac{l\tan\phi}{\sqrt{l^2 + x^2 + y^2}} - \sin\delta \frac{\sin^2\phi}{\cos\phi} = \sin\delta \cdot \cos\phi + \frac{x}{\sqrt{l^2 + x^2 + y^2}}.$$

$$\frac{l\tan\phi - x}{\sqrt{l^2 + x^2 + y^2}} = \sin\delta \left(\frac{\sin^2\phi}{\cos\phi} + \cos\phi\right) = \frac{\sin\delta}{\cos\phi}.$$

$$l^2 \tan^2\phi - 2l\tan\phi x + x^2 = (l^2 + x^2 + y^2)\frac{\sin^2\delta}{\cos^2\phi}.$$

$$\left(1 - \frac{\sin^2\delta}{\cos^2\phi}\right)x^2 - \frac{\sin^2\delta}{\cos^2\phi}y^2 - 2l\tan\phi x + l^2\left(\tan^2\phi - \frac{\sin^2\delta}{\cos^2\phi}\right) = 0$$

$$\Leftrightarrow (\cos^2\phi - \sin^2\delta)x^2 - \sin^2\delta y^2 - 2l\tan\phi \cos^2\phi x + l^2(\sin^2\phi - \sin^2\delta) = 0. \qquad (4)$$

Nếu $$\cos\phi \ne \sin\delta$$ (trường hợp dấu bằng sẽ xét ở kỳ sau):

$$x^2 - \frac{2l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}x - \frac{\sin^2\delta}{\cos^2\phi - \sin^2\delta}y^2 + \frac{l^2(\sin^2\phi - \sin^2\delta)}{\cos^2\phi - \sin^2\delta} = 0$$

$$\Leftrightarrow \left(x^2 - \frac{2l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}x + \frac{l^2 \sin^2\phi \cos^2\phi}{(\cos^2\phi - \sin^2\delta)^2}\right) - \frac{l^2 \sin^2\phi \cos^2\phi}{(\cos^2\phi - \sin^2\delta)^2} - \frac{\sin^2\delta}{\cos^2\phi - \sin^2\delta}y^2 + \frac{l^2(\sin^2\phi - \sin^2\delta)}{\cos^2\phi - \sin^2\delta} = 0$$

$$\Leftrightarrow \left(x - \frac{l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}\right)^2 - \frac{\sin^2\delta}{\cos^2\phi - \sin^2\delta}y^2 = \frac{l^2 \sin^2\phi \cos^2\phi - l^2(\sin^2\phi - \sin^2\delta)(\cos^2\phi - \sin^2\delta)}{(\cos^2\phi - \sin^2\delta)^2}.$$

Tiếp tục biến đổi vế phải:

$$\frac{l^2(\sin^2\phi \cos^2\phi - \sin^2\phi \cos^2\phi + \sin^2\delta \cos^2\phi + \sin^2\phi \sin^2\delta - \sin^4\delta)}{(\cos^2\phi - \sin^2\delta)^2}$$

$$= \frac{l^2 \sin^2\delta(\cos^2\phi + \sin^2\phi - \sin^2\delta)}{(\cos^2\phi - \sin^2\delta)^2} = \frac{l^2 \sin^2\delta \cos^2\delta}{(\cos^2\phi - \sin^2\delta)^2}.$$

Thay vào phương trình, ta được:

$$\left(x - \frac{l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}\right)^2 - \frac{\sin^2\delta}{\cos^2\phi - \sin^2\delta}y^2 = \frac{l^2 \sin^2\delta \cos^2\delta}{(\cos^2\phi - \sin^2\delta)^2}.$$

Vì $$-23{,}5^\circ \le \delta \le +23{,}5^\circ$$, nên $$\cos\delta \ne 0$$. Nếu $$\sin\delta \ne 0$$ (trường hợp dấu bằng sẽ xét ở kỳ sau), ta có:

$$\frac{\left(x - \dfrac{l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}\right)^2}{\dfrac{l^2 \sin^2\delta \cos^2\delta}{(\cos^2\phi - \sin^2\delta)^2}} - \frac{\dfrac{\sin^2\delta}{\cos^2\phi - \sin^2\delta}y^2}{\dfrac{l^2 \sin^2\delta \cos^2\delta}{(\cos^2\phi - \sin^2\delta)^2}} = 1$$

$$\Leftrightarrow \frac{\left(x - \dfrac{l\sin\phi \cos\phi}{\cos^2\phi - \sin^2\delta}\right)^2}{\dfrac{l^2 \sin^2\delta \cos^2\delta}{(\cos^2\phi - \sin^2\delta)^2}} - \frac{y^2}{\dfrac{l^2 \cos^2\delta}{\cos^2\phi - \sin^2\delta}} = 1. \qquad (5)$$

Đây là dạng phương trình của một đường conic có trục đối xứng là $$Ox$$ (trục Bắc – Nam).

*(còn tiếp)*

[^1]: Hệ tọa độ này xét cho bán cầu Bắc, với bán cầu Nam thì $$Ox$$ hướng Nam, $$Oy$$ hướng Đông. Cách làm tương tự.
