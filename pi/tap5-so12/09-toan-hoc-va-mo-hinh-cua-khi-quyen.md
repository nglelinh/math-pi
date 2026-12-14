---
layout: pi_article
issue_slug: "tap5-so12"
volume: 5
issue: "12"
year: 2021
slug: "toan-hoc-va-mo-hinh-cua-khi-quyen"
section: "Tìm hiểu Khoa học"
title: "Toán học và mô hình của khí quyển"
author: "Nguyễn Hoàng Vũ"
pages: "54–61"
lang: vi
permalink: /pi/tap5-so12/toan-hoc-va-mo-hinh-cua-khi-quyen/
---

*Nguyễn Hoàng Vũ (Viện Sinh thái và Môi trường Đông Dương)*

Việc Giải thưởng Nobel Vật lý năm 2021 được trao cho các nhà khoa học nghiên cứu mô hình khí hậu đã thu hút sự chú ý lớn của công chúng. Bài viết này điểm lại lịch sử ra đời cũng như nền tảng toán học của các mô hình khí quyển.

## 1. Arrhenius và mô hình hiệu ứng nhà kính

Đầu thế kỷ 19, nhà toán học Pháp Joseph Fourier (1768–1830) khi nghiên cứu sự truyền nhiệt đã hình dung mô hình Trái Đất nhận năng lượng từ bức xạ Mặt Trời và phát ra bức xạ hồng ngoại vào vũ trụ để đạt trạng thái cân bằng. Tuy nhiên, phải đến giữa và cuối thế kỷ 19, sau các thí nghiệm hấp thụ bức xạ của John Tyndall và Claude Pouillet cùng các nghiên cứu của Boltzmann và Planck, vấn đề mới được định lượng rõ ràng.

Năm 1896, nhà khoa học Thụy Điển **Svante Arrhenius** (1859–1921, Giải Nobel Hóa học 1903) đã tính toán lượng bức xạ hồng ngoại bị $$\text{CO}_2$$ và hơi nước trong khí quyển hấp thụ. Ông chỉ ra vòng phản hồi dương: khi $$\text{CO}_2$$ tăng, bề mặt nóng lên khiến lượng hơi nước bốc hơi tăng, mà hơi nước lại tiếp tục hấp thụ thêm bức xạ hồng ngoại làm nhiệt độ tăng thêm nữa. Arrhenius đưa ra công thức định lượng biến thiên thông lượng năng lượng $$\Delta F$$ (đo bằng $$\text{W/m}^2$$):

$$\Delta F = \alpha \ln\!\left(\frac{C}{C_0}\right),$$

trong đó $$C_0$$ và $$C$$ là nồng độ $$\text{CO}_2$$ trong khí quyển trước và sau. Đồng nghiệp của ông là Nils Gustaf Ekholm đã gọi hiện tượng này là *“hiệu ứng nhà kính”* (greenhouse effect).

## 2. Lewis Fry Richardson và “nhà máy dự đoán” cho khí quyển

Đầu thế kỷ 20, nhà khí tượng người Na Uy Vilhelm Bjerknes đề xuất sử dụng các phương trình cơ học chất lưu và nhiệt động lực học để tính toán thời tiết. Năm 1922, nhà khí tượng người Anh **Lewis Fry Richardson** (1881–1953) công bố cuốn sách kinh điển *“Dự báo thời tiết dùng quy trình số”* (*Weather Prediction by Numerical Process*). Trong thời gian phục vụ lái xe cứu thương tình nguyện tại Pháp ở Thế chiến I (1916–1919), ông đã tự tay tính toán sự thay đổi áp suất và gió tại hai địa điểm ở châu Âu chỉ bằng giấy bút. Tuy sai số dữ liệu đầu vào làm kết quả lệch thực tế, phương pháp của ông đã khai sinh ra ngành mô phỏng số các hiện tượng tự nhiên.

Richardson đề xuất chia bề mặt Trái Đất thành lưới kích thước $$200\,\text{km}$$ và tưởng tượng một “nhà máy dự báo thời tiết” khổng lồ với $$64\,000$$ nhân viên tính toán (“computer”) ngồi trong một hội trường lớn, mỗi người tính cho một cột không khí dưới sự điều phối từ trung tâm. Ý tưởng tưởng chừng viễn vông ở thập niên 1920 ấy đã trở thành hiện thực ngay khi máy tính điện tử ra đời.

## 3. Kỷ nguyên máy tính điện tử và các mô hình khí quyển hiện đại

Năm 1946, khi hệ thống máy tính điện tử đầu tiên ENIAC ra đời, John von Neumann đã đề xuất dùng nó cho dự báo thời tiết, và Jule Charney thực hiện thí nghiệm mô phỏng số đầu tiên vào năm 1950. Ngày nay, các mô hình khí quyển được chia thành hai nhóm chính:

- **Mô hình tuần hoàn toàn cầu (GCM – Global Circulation Model):** lưới phủ toàn bộ Trái Đất (như lưới cầu lập phương, lưới tam giác cầu, lưới Fibonacci), dùng để nghiên cứu khí hậu trong dài hạn (nhiều năm đến nhiều thế kỷ), thường liên kết với mô hình hải dương.
- **Mô hình khu vực (Regional Model):** bao phủ diện tích nhỏ hơn với độ phân giải cao (tới cỡ trăm mét, trong khi GCM cỡ chục km), dùng để dự báo thời tiết ngắn hạn hoặc quỹ đạo bão.

Bên cạnh việc giải hệ phương trình vi phân trên các siêu máy tính song song, hướng tiếp cận mới hiện nay là dùng **học máy (Machine Learning)** và dữ liệu lớn lịch sử để dự báo thời tiết nhanh chóng với chi phí vận hành thấp.

## 4. Biến đổi khí hậu và dự báo cho tương lai nhân loại

Nghiên cứu mô hình khí hậu đầu tiên của Syukuro Manabe và Richard Wetherald trong thập niên 1960 dự báo nhiệt độ Trái Đất có thể tăng khoảng $$2^\circ\text{C}$$ nếu nồng độ $$\text{CO}_2$$ tăng gấp đôi. Năm 1988, Ủy ban Liên chính phủ về Biến đổi Khí hậu (**IPCC**) được thành lập để đánh giá và xây dựng các kịch bản khí hậu. Báo cáo năm 2021 của IPCC cho thấy Trái Đất hiện đã nóng hơn khoảng $$1^\circ\text{C}$$ so với thời kỳ tiền công nghiệp (1850–1900) và đến năm 2100 có thể tăng thêm từ $$1{,}5^\circ\text{C}$$ đến $$5^\circ\text{C}$$ tùy mức độ cắt giảm phát thải. Giải Nobel Vật lý năm 2021 trao cho Syukuro Manabe, Klaus Hasselmann và Giorgio Parisi tiếp tục khẳng định vai trò sống còn của mô hình hóa khí hậu đối với tương lai nhân loại.

## Phụ lục: Một mô hình đơn giản về nhiệt độ của Trái Đất

Theo định luật Stefan–Boltzmann (1879–1884), năng lượng bức xạ phát ra từ một đơn vị diện tích của vật đen tuyệt đối tỉ lệ với lũy thừa bậc bốn của nhiệt độ tuyệt đối $$T$$ (tính theo Kelvin):

$$U = \sigma T^4, \qquad \sigma = 5{,}67 \times 10^{-8}\,\text{W}\,\text{m}^{-2}\,\text{K}^{-4}.$$

Gọi $$S_0 = 1367\,\text{W/m}^2$$ là hằng số Mặt Trời và $$\alpha = 0{,}3$$ là suất phản chiếu (*albedo*) của Trái Đất. Nếu không có khí quyển, năng lượng Mặt Trời Trái Đất hấp thụ được là $$W_1 = (1 - \alpha) S_0 \pi R^2$$, cân bằng với bức xạ Trái Đất phát ra $$W_2 = 4\pi R^2 \sigma T^4$$, suy ra:

$$T = \left(\frac{(1 - \alpha) S_0}{4\sigma}\right)^{1/4} \approx 255\,\text{K} \quad (-18^\circ\text{C}).$$

Giá trị $$255\,\text{K}$$ thấp hơn nhiều so với nhiệt độ trung bình thực tế trên bề mặt Trái Đất (khoảng $$16^\circ\text{C}$$). Lý do nằm ở phổ bức xạ theo định luật Planck:

$$\frac{dP}{d\lambda} = \frac{2\pi h c^2}{\lambda^5 \left(e^{\frac{hc}{\lambda k T}} - 1\right)}.$$

Bức xạ Mặt Trời (nhiệt độ $$\approx 6000\,\text{K}$$) tập trung ở vùng ánh sáng nhìn thấy mà khí quyển gần như trong suốt, còn bức xạ Trái Đất ($$\approx 303\,\text{K}$$) tập trung ở vùng hồng ngoại xa bị khí quyển hấp thụ mạnh.

Xét mô hình hai lớp gồm bề mặt Trái Đất (nhiệt độ $$T$$) và tầng khí quyển (nhiệt độ $$T_a$$, tỉ lệ hấp thụ bức xạ hồng ngoại $$\beta$$):

![Mô hình cân bằng bức xạ hai lớp giữa Mặt đất và Khí quyển](/public/pi/tap5-so12/figures/hinh-06-can-bang-buc-xa-trai-dat.svg)

Phương trình cân bằng năng lượng cho bề mặt Trái Đất là:

$$\sigma T^4 = \frac{1}{4}(1 - \alpha) S_0 + \sigma T_a^4. \qquad (1)$$

Tại ranh giới trên của khí quyển với vũ trụ, ở trạng thái cân bằng:

$$\sigma T_a^4 + (1 - \beta)\sigma T^4 + \frac{1}{4}\alpha S_0 = \frac{1}{4} S_0 \iff \sigma T_a^4 = \frac{1}{4}(1 - \alpha)S_0 - (1 - \beta)\sigma T^4. \qquad (2)$$

Giải hệ phương trình $$(1)$$ và $$(2)$$, ta thu được:

$$\sigma T^4 = \frac{2(1 - \alpha)}{2 - \beta} \cdot \frac{S_0}{4}.$$

Với giá trị $$\beta = 0{,}844$$, ta thu được $$T = 289\,\text{K}$$ (tương đương $$15{,}85^\circ\text{C}$$), rất gần với nhiệt độ trung bình thực tế của bề mặt Trái Đất. Mô hình đơn giản này cho thấy mức độ hấp thụ bức xạ hồng ngoại của khí quyển ảnh hưởng mạnh mẽ đến nhiệt độ Trái Đất như thế nào.

## Tài liệu tham khảo

1. Berger, A., & Tricot, C. (1992). *The Greenhouse Effect*. Geophysical Surveys, 13(6).
2. Fleming, J. R. (1998). *Historical Perspectives on Climate Change*. Oxford University Press.
3. Pierrehumbert (2004). *Warming the World*. Nature, 432(677).
4. Rodhe, H., & Charlson, R. C. (1997). *Svante Arrhenius and the Greenhouse Effect*. Ambio, 26(1).
