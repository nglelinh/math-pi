---
layout: pi_article
issue_slug: "tap4-so03"
volume: 4
issue: 3
year: 2020
slug: "giai-dap-bai-chia-vuon-trong-hoa"
section: "Quán Toán"
title: "Giải đáp bài chia vườn trồng hoa (số tháng 11/2018)"
pages: "62"
lang: vi
permalink: /pi/tap4-so03/giai-dap-bai-chia-vuon-trong-hoa/
---

*(Xem Tạp chí Pi tập 2 số 11 tháng 11 năm 2018, trang 56)*

![Sơ đồ khu vườn trồng hoa và lối đi xung quanh](/public/pi/tap4-so03/figures/chia-vuon-1.svg)

Ở một khu phố nọ, một ngày bác Trưởng khu phát động phong trào "Nhà nhà trồng hoa" làm đẹp không gian sống. Mỗi gia đình trong khu đều có một mảnh vườn nhỏ hình chữ nhật trước nhà nhưng kích thước có thể không giống nhau. Để cho đồng bộ, bác Trưởng khu đề nghị mỗi gia đình sẽ trồng hoa theo thiết kế như trong sơ đồ sau, trong đó phần dành để trồng hoa chiếm đúng một nửa diện tích của khu vườn và được bao quanh bởi một lối đi có bề rộng như nhau ở mọi phía để rải lên những viên sỏi trắng. Ý tưởng của bác Trưởng khu phố nhanh chóng được người dân trong khu hưởng ứng liệt nhiệt.

Vấn đề bây giờ là làm sao có thể hướng dẫn cho tất cả các gia đình cách đo đạc để chia vườn cho chính xác mà chỉ dùng đến dụng cụ đo đạc đơn giản là một cuộn dây đủ dài, chứ lôi thôi rắc rối thì khó mà thực hiện được. Bác Trưởng khu đang đau đầu tìm cách. Bạn đọc của *Pi* ơi, hãy giúp bác Trưởng khu với nhé để bác có thể thực hiện được một mong muốn rất đẹp của mình.

## Lời giải đáp

May quá! Trong lúc đang không biết làm cách gì thì cháu trai của bác Trưởng khu đã giải giúp cho ông của mình. Bạn ấy đã làm như sau.

Gọi $$a, b$$ là chiều dài và chiều rộng của mảnh vườn hình chữ nhật. Gọi $$x$$ là độ rộng của lối đi xung quanh. Khi đó, ta có phương trình:

$$ab = 2(a - 2x)(b - 2x).$$

Giải phương trình bậc 2 trên với chú ý $$2x < a$$ và $$2x < b$$, ta được:

$$x = \frac{a + b - \sqrt{a^2 + b^2}}{4}.$$

Như vậy, ta chỉ cần dùng một chiếc thước dây, đo đạc kích thước trên mảnh vườn mà tạo ra được một đoạn có kích thước là:

$$x = \frac{a + b - \sqrt{a^2 + b^2}}{4}.$$

Từ những tính toán trên, cháu bác Trưởng khu hướng dẫn ông mình chỉ cách cho mọi người chia như sau:

![Cách dựng đoạn AG có độ dài bằng bề rộng lối đi](/public/pi/tap4-so03/figures/chia-vuon-2.svg)

Đánh số 3 đỉnh của mảnh vườn hình chữ nhật là $$A$$, $$B$$ và $$C$$ như hình vẽ.

Lấy điểm $$D$$ nằm trên $$AB$$ sao cho $$AD = \frac{1}{4} AB$$. Tiếp theo, lấy $$F$$ và $$E$$ sao cho

$$DE = AF = \frac{1}{4} BC.$$

Chọn $$G$$ nằm giữa $$A$$ và $$E$$ sao cho $$EG = DF$$.

Dễ thấy, nếu $$AB = a$$, $$BC = b$$ thì $$AD = \frac{1}{4}a$$, $$AF = DE = \frac{1}{4}b$$, $$DF = EG = \frac{1}{4}\sqrt{a^2 + b^2}$$. Do đó

$$AG = AE - EG = \frac{a + b - \sqrt{a^2 + b^2}}{4}.$$

Như vậy, $$AG$$ chính là độ rộng của lối đi cần tìm. Từ đó, mọi người trong khu có thể tạo ra được mảnh đất trồng hoa như mong muốn.
