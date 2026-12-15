---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "lam-sao-cua-xe-ma-khong-bi-truot"
section: "Toán học và Cuộc sống"
title: "Làm sao cua xe mà không bị trượt"
author: "J.-M. De Koninck và F. Gourdau (Dịch: Huệ Chi)"
pages: "2–5"
lang: vi
permalink: /pi/tap6-so05/lam-sao-cua-xe-ma-khong-bi-truot/
---

*Hãy cùng khám phá đường cong clothoid — đoạn nối giữa đường thẳng và đường cua lý tưởng để tránh trượt xe.*

## Trực giác đánh lừa chúng ta

Nếu được yêu cầu thiết kế một tuyến đường sắt nối hai thành phố, rất có thể bạn sẽ chọn vẽ một tuyến đường càng thẳng càng tốt và nếu có những khúc cua, thì đó sẽ là những cung tròn, tất nhiên là tránh vẽ các khúc cua quá gắt. Đối với các thiết kế đường ô tô, có lẽ bạn cũng sẽ có tiếp cận tương tự.

Trong thực tế, một con đường được thiết kế như vậy sẽ gây ra nhiều vấn đề nghiêm trọng: kết nối giữa đoạn đường thẳng và cung tròn dù có vẻ liên tục và suôn sẻ, nhưng thực tế khi di chuyển từ đường thẳng sang cung tròn, vật chuyển động ngay lập tức chịu một gia tốc vuông góc với hướng chuyển động. Vận tốc càng lớn thì gia tốc này càng lớn, và vấn đề nằm ở chỗ gia tốc này xuất hiện **đột ngột** chứ không tăng dần theo thời gian.

## Độ cong và gia tốc

Tại mỗi điểm $$P$$ trên một đường cong đủ trơn, tồn tại một đường tròn xấp xỉ đường cong tối ưu tại lân cận điểm đó, gọi là **đường tròn mật tiếp**. Độ cong $$\kappa$$ tại $$P$$ là nghịch đảo của bán kính $$R$$ của đường tròn mật tiếp (còn gọi là bán kính cong):

$$\kappa = \frac{1}{R}.$$

Một đường thẳng có độ cong $$\kappa = 0$$ tại mọi điểm (ứng với bán kính cong vô cùng), còn một đường tròn bán kính $$R$$ có độ cong không đổi $$\kappa = \frac{1}{R}$$. Khi một vật chuyển động với vận tốc không đổi $$v$$ trên đường tròn bán kính $$R$$, gia tốc hướng tâm có độ lớn $$\frac{v^2}{R} = v^2 \kappa$$.

Nếu chuyển tiếp trực tiếp từ đường thẳng ($$\kappa = 0$$) sang cung tròn ($$\kappa = \frac{1}{R}$$), gia tốc pháp tuyến nhảy vọt ngay lập tức từ $$0$$ lên $$\frac{v^2}{R}$$. Trên một đoàn tàu cao tốc TGV, chấn động đột ngột này đủ khiến những tách cà phê bay lượn khỏi mặt bàn!

## Đường cong clothoid đến giải cứu

Để di chuyển suôn sẻ từ đường thẳng sang cung tròn, ta cần một đoạn đường cong chuyển tiếp có độ cong (và do đó gia tốc pháp tuyến) **tăng tuyến tính** theo quãng đường $$s$$ đi được dọc theo đường cong:

$$\kappa(s) = \frac{s}{a^2}.$$

![So sánh độ cong khi cua xe qua cung tròn trực tiếp và qua đường cong chuyển tiếp clothoid](/public/pi/tap6-so05/figures/hinh-01-duong-cong-clothoid.svg)

Đây chính là **đường cong clothoid** (còn gọi là *xoắn ốc Euler*, *xoắn ốc Cornu* hoặc *xoắn ốc Fresnel*). Khi tham số hóa theo độ dài cung $$s$$ (với tốc độ đơn vị), phương trình tham số của clothoid là:

$$x(t) = \int_0^t \cos\left(\frac{u^2}{2}\right) du, \qquad y(t) = \int_0^t \sin\left(\frac{u^2}{2}\right) du.$$

Khi lái ô tô dọc theo đường cong clothoid ở lối ra đường cao tốc, người lái chỉ cần xoay vô-lăng với tốc độ góc đều đặn để chuyển tiếp êm ái từ trạng thái đi thẳng sang vòng cua.

## Một đường cong với nhiều ứng dụng

- **Đường sắt và đường cao tốc**: thiết kế đoạn chuyển tiếp giữa đường thẳng và cung tròn.
- **Công viên giải trí**: thiết kế vòng lượn tàu siêu tốc (*roller coaster*) để giảm lực giật đột ngột khi xuống đáy vòng lượn ở tốc độ cao.
- **Cáp treo và thiết kế đồ họa**: tạo hình guốc đỡ dây cáp treo, thiết kế phông chữ và mô phỏng lọn tóc, dải ruy-băng đàn hồi trong đồ họa máy tính 3D.
