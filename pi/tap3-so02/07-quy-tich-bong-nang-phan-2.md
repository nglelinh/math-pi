---
layout: pi_article
issue_slug: "tap3-so02"
volume: 3
issue: 2
year: 2019
slug: "quy-tich-bong-nang-phan-2"
section: "Trạm Thiên văn"
title: "Quỹ tích bóng nắng (Phần 2)"
author: "Phạm Vũ Lộc"
pages: "47-49"
lang: vi
permalink: /pi/tap3-so02/quy-tich-bong-nang-phan-2/
---

Ở số trước, ta đã lập được phương trình đường conic là quỹ tích của đầu bóng cọc thẳng đứng trong ngày tại một nơi trên mặt đất. Lần này, ta khảo sát các trường hợp áp dụng cụ thể phương trình đó theo hai tham số là vĩ độ địa điểm $$\phi$$ và xích vĩ Mặt Trời $$\delta$$. Trong bài này, ta chỉ xét cho bán cầu Bắc ($$\phi > 0$$) vì bán cầu Nam thì bài toán cũng tương tự, đối xứng qua Xích đạo.

Ta nhắc lại hai phương trình tương đương của quỹ tích đầu bóng cọc đã lập được ở kỳ trước:

$$(\cos^2 \phi - \sin^2 \delta) x^2 - \sin^2 \delta y^2 - 2l \tan\phi \cos^2 \phi x + l^2(\sin^2 \phi - \sin^2 \delta) = 0. \quad (1)$$

$$\frac{\left(x - \dfrac{l\sin\phi \cos\phi}{\cos^2 \phi - \sin^2 \delta}\right)^2}{\dfrac{l^2 \sin^2 \delta \cos^2 \delta}{(\cos^2 \phi - \sin^2 \delta)^2}} - \frac{y^2}{\dfrac{l^2 \cos^2 \delta}{\cos^2 \phi - \sin^2 \delta}} = 1. \quad (2)$$

## 1. Vào hai ngày Phân ($$\delta = 0$$)

Ở mọi nơi trên Trái Đất, phương trình (1) trở thành:

$$\cos^2 \phi x^2 - 2l \sin\phi \cos\phi x + l^2 \sin^2 \phi = 0 \Rightarrow (\cos\phi x - l\sin\phi)^2 = 0 \Rightarrow x = l\tan\phi.$$

Quỹ tích bóng là một đường thẳng theo phương Đông–Tây. Người ta có thể vận dụng nó để xác định chính xác phương Đông Tây vào ngày này. Riêng ở hai cực vĩ độ $$\phi = 90^\circ$$ thì đường thẳng này không xác định vì Mặt Trời cả ngày chạy vòng quanh chân trời.

## 2. Ở hai cực ($$\phi = 90^\circ$$)

Phương trình (2) thành:

$$\frac{x^2 \sin^4 \delta}{l^2 \sin^2 \delta \cos^2 \delta} + \frac{y^2}{l^2 \cot^2 \delta} = 1 \iff x^2 + y^2 = l^2 \cot^2 \delta.$$

Tức là nếu dựng cọc ở đúng hai địa cực, bóng nắng của nó trong nửa năm (hiện tượng đêm trắng) là một đường tròn có bán kính $$l\cot\delta$$ (*Hình 1*).

![Quỹ tích bóng nắng ở Cực Bắc](/public/pi/tap3-so02/figures/bong-nang-hinh-1-cuc-bac.svg)

*Hình 1.*

## 3. Ở vùng hàn đới

Trong hai vòng cực, vĩ độ $$\phi \ge 90^\circ - 23{,}5^\circ$$ còn xích vĩ Mặt Trời trong năm thì luôn dao động trong khoảng $$-23{,}5^\circ \le \delta \le +23{,}5^\circ$$ nên có thời điểm trong năm $$\delta \ge 90^\circ - \phi$$ hay $$\sin\delta \ge \sin(90^\circ - \phi) = \cos\phi$$ và do đó $$\cos^2 \phi - \sin^2 \delta \le 0$$.

Khi $$\cos^2 \phi - \sin^2 \delta < 0$$: Dấu của đơn thức chứa $$y^2$$ trong phương trình (2) sẽ dương, tức là đầu bóng cọc chạy thành đường elip với trục lớn theo phương Bắc–Nam, hay là Mặt Trời không lặn trong ngày hôm đó. Đó là hiện tượng đêm trắng ở vùng hàn đới, kéo dài tùy vào địa điểm (theo $$\phi$$) và thời điểm (theo $$\delta$$) trong năm.

Khi dấu bằng xảy ra, phương trình (1) trở thành:

$$\sin^2 \delta y^2 + 2l\sin\phi \cos\phi x - l^2(\sin^2 \phi - \sin^2 \delta) = 0.$$

Vì $$\sin\delta = \cos\phi$$ nên:

$$y^2 + 2l\tan\phi x - l^2(\tan^2 \phi - 1) = 0 \iff y^2 = -2(l\tan\phi)\left[x - \frac{l(\tan^2 \phi - 1)}{2\tan\phi}\right].$$

Đây là phương trình của đường parabol quay bề lõm về phía cực. Đó là quỹ tích đầu bóng vào hai ngày bắt đầu và kết thúc của chuỗi đêm trắng, Mặt Trời lặn và mọc lại ngay vào lúc nửa đêm ở vùng hàn đới (*Hình 2*). Đỉnh parabol cách chân cọc một khoảng bằng $$l(\tan^2 \phi - 1)/(2\tan\phi)$$. Ngoài khoảng đêm trắng, quỹ tích bóng sẽ là hình hyperbol như sẽ trình bày dưới đây.

![Quỹ tích bóng nắng ở vùng hàn đới](/public/pi/tap3-so02/figures/bong-nang-hinh-2-han-doi.svg)

*Hình 2.*

## 4. Ở vòng cực ($$\phi = \pm(90^\circ - 23{,}5^\circ)$$)

Dấu bằng ở trên chỉ xảy ra một lần trong năm (vòng cực Bắc thì vào Hạ chí, vòng cực Nam thì vào Đông chí, $$\delta = \pm 23{,}5^\circ$$). Cũng cần lưu ý rằng số ngày có đêm trắng ở một nơi trong vùng hàn đới cũng bằng số ngày có ngày tối (Mặt Trời không mọc) trong năm và đối xứng qua hai ngày Phân (*Hình 3*).

![Quỹ tích bóng nắng ở Vòng cực Bắc](/public/pi/tap3-so02/figures/bong-nang-hinh-3-vong-cuc.svg)

*Hình 3.*

## 5. Ở ngoài vòng cực

(Và ở vùng hàn đới ngoài những ngày bị đêm trắng, ngày tối như vừa nói), Mặt Trời luôn mọc lặn hàng ngày. Khi đó, $$\delta < 90^\circ - \phi$$, đơn thức chứa $$y^2$$ trong phương trình (1) sẽ âm, tức là có dạng một hyperbol có tiêu điểm nằm trên trục Bắc–Nam. Để tìm tọa độ đỉnh hyperbol (vị trí đầu bóng vào giữa trưa), ta cho $$y = 0$$:

$$[x(\cos^2 \phi - \sin^2 \delta) - l\sin\phi \cos\phi]^2 = l^2 \sin^2 \delta \cos^2 \delta$$

$$x = \frac{\pm l\sin\delta \cos\delta + l\sin\phi \cos\phi}{\cos^2 \phi - \sin^2 \delta} = \frac{l\sin\phi \cos\phi}{\cos^2 \phi - \sin^2 \delta} \pm \frac{l\sin\delta \cos\delta}{\cos^2 \phi - \sin^2 \delta}. \quad (3)$$

Ta thấy các biểu thức chứa $$\delta$$ đều bị bình phương, tức là phép tính cho mùa hè và mùa đông đối xứng nhau. Nhưng trong thực tế, bóng nắng vào mùa hè sẽ gần chân cọc hơn vào mùa đông (vì Mặt Trời mùa hè vào giữa trưa có cao độ lớn hơn, *Hình 4*). Nên thực tế, vào mùa hè ta thấy nhánh hyperbol phía Nam trong khi mùa đông ta thấy nhánh phía Bắc. Mùa đông thì $$\delta < 0$$ nên $$\sin 2\delta < -\sin 2\delta$$. Vì vậy biểu thức bên phải trong (3) có giá trị lớn hơn nếu có dấu âm:

$$\frac{l\sin\delta \cos\delta}{\cos^2 \phi - \sin^2 \delta} = \frac{\frac{l}{2}\sin 2\delta}{\cos^2 \phi - \sin^2 \delta} < -\frac{\frac{l}{2}\sin 2\delta}{\cos^2 \phi - \sin^2 \delta} = -\frac{l\sin\delta \cos\delta}{\cos^2 \phi - \sin^2 \delta}.$$

![Sơ đồ góc chiếu bóng nắng các mùa](/public/pi/tap3-so02/figures/bong-nang-hinh-4-chieu-bong.svg)

*Hình 4.*

Vì bóng mùa đông ở bán cầu Bắc dài hơn bóng mùa hè nên ta chọn dấu âm trong (3) cho đỉnh của nhánh hyperbol thực tế:

$$x = \frac{l(\sin\phi \cos\phi - \sin\delta \cos\delta)}{\cos^2 \phi - \sin^2 \delta}.$$

Ta thấy $$x < 0$$ khi $$\sin\phi \cos\phi < \sin\delta \cos\delta$$ hay $$\frac{1}{2}\sin 2\phi < \frac{1}{2}\sin 2\delta$$ hay $$\phi < \delta$$, tức là ở vùng nhiệt đới, nơi mà xích vĩ Mặt Trời có thể vượt qua vĩ độ. Ví dụ ở bán cầu Bắc, Mặt Trời có thể vượt qua đỉnh đầu vào giữa trưa về phía Bắc. Khi đó, bóng sẽ đổ về phía Nam ($$x < 0$$).

Tương tự, $$x > 0$$ thì đỉnh hyperbol nằm về phía Bắc cọc khi $$\phi > \delta$$ ở các vĩ độ ngoại chí tuyến và ở vùng nhiệt đới trong một thời gian dài ngắn tùy theo vĩ độ.

*Hình 5* là một mặt đồng hồ Mặt Trời cho thấy các đường hyperbol quỹ tích dựng cho Hà Nội ở vĩ độ $$21^\circ\text{B}$$. Vì Hà Nội ở gần chí tuyến Bắc nên các nhánh hyperbol có đỉnh nằm về phía Nam cọc chỉ có rất ít so với các nhánh có đỉnh ở phía Bắc.

![Mặt đồng hồ Mặt Trời tại Hà Nội](/public/pi/tap3-so02/figures/bong-nang-hinh-5-ha-noi.svg)

*Hình 5.*

## 6. Ở vùng nhiệt đới

Có hai ngày trong năm (và ở chí tuyến Bắc thì chỉ vào ngày Hạ chí, ở chí tuyến Nam chỉ vào ngày Đông chí), $$\phi = \delta$$ và hệ số tự do ở phương trình (1) bằng 0, dẫn đến $$y = 0$$ thì $$x = 0$$. Tức là vào ngày đó, Mặt Trời nằm đúng trên thiên đỉnh vào giữa trưa, cọc không có bóng. *Hình 6* cho thấy quỹ tích bóng ở chí tuyến Bắc và Xích đạo.

![Quỹ tích bóng ở Xích đạo và Chí tuyến Bắc](/public/pi/tap3-so02/figures/bong-nang-hinh-6-chi-tuyen-xich-dao.svg)

*Hình 6.*

Ngoài ra, có thể nói tóm tắt hơn nếu xét độ lệch tâm của đường conic trong phương trình (1), đang có dạng thức một hyperbol:

$$a^2 = \frac{l^2 \sin^2 \delta \cos^2 \delta}{(\cos^2 \phi - \sin^2 \delta)^2}, \qquad b^2 = \frac{l^2 \cos^2 \delta}{\cos^2 \phi - \sin^2 \delta},$$

$$e = \sqrt{1 + \frac{b^2}{a^2}} = \sqrt{1 + \frac{\cos^2 \phi - \sin^2 \delta}{\sin^2 \delta}} = \frac{\cos\phi}{\sin\delta}.$$

- Nếu $$\phi < 90^\circ - \delta$$ thì $$e > 1$$, quỹ tích bóng là một **hyperbol**.
- Nếu $$\phi = 90^\circ - \delta$$ thì $$e = 1$$, quỹ tích bóng là một **parabol**.
- Nếu $$\phi > 90^\circ - \delta$$ thì $$e < 1$$, quỹ tích bóng là một **elip**.
- Nếu $$\phi = 90^\circ$$ thì $$e = 0$$, quỹ tích bóng là một **đường tròn**.
