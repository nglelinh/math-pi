---
layout: pi_article
issue_slug: "tap4-so03"
volume: 4
issue: 3
year: 2020
slug: "ung-dung-toan-hoc-an-chua-trong-nganh-nang-luong-mat-troi"
section: "Toán học và Cuộc sống"
title: "Ứng dụng toán học ẩn chứa trong ngành năng lượng mặt trời"
author: "Mai Văn Trung"
pages: "4-6"
lang: vi
permalink: /pi/tap4-so03/ung-dung-toan-hoc-an-chua-trong-nganh-nang-luong-mat-troi/
---

Tôi gắn bó với ngành điện mặt trời được hơn 6 năm và vẫn còn nguyên niềm đam mê "nóng bỏng" với ngành. Trong công việc hằng ngày của tôi, các ứng dụng toán học xuất hiện thường xuyên (ngày mai cường độ nắng ở một địa điểm lắp đặt có cao như dự đoán, sản lượng điện tạo ra hằng năm với xác suất P90 là bao nhiêu, khả năng trời mưa kéo dài trên 3 ngày là bao nhiêu, thống kê điện năng tiêu thụ trung bình, v.v.). Nhiều chỉ số đo lường được tạo ra từ phần mềm mô phỏng (P50, P75 hay P90), biểu đồ phụ tải (*load profile*) của một tòa nhà, nhà máy hay khách sạn, biểu đồ công suất phát điện của một hệ thống điện mặt trời có dạng hình chuông (*bell curve*) như trong Hình 1, v.v. Trong bài viết ngắn này, tôi mong muốn chia sẻ cùng bạn đọc tạp chí *Pi* những ứng dụng toán học ẩn chứa trong công việc hằng ngày của tôi và hy vọng nhận được các chia sẻ như vậy từ các chuyên ngành hay công việc khác.

![Biểu đồ công suất phát điện hình chuông và số giờ nắng đỉnh của hệ thống điện mặt trời](/public/pi/tap4-so03/figures/solar-curve.svg)

Đối với một người phụ trách đưa ra các đề xuất cho hội đồng đầu tư như tôi, thì con số mà tôi quan tâm nhất là tổng điện năng (kWh hay chúng ta vẫn thường gọi là số điện) mà hệ thống có thể tạo ra trong 1 năm, ký hiệu là $$S$$. Từ cơ sở này, các phân tích về dòng tiền, chỉ số kinh tế và tài chính được thực hiện để dẫn đến một quyết định đầu tư, đây cũng là một quá trình dày đặc các ứng dụng toán học.

Việc ước lượng được $$S$$ gồm nhiều bước phức tạp (là công việc của các công ty phát triển phần mềm mô phỏng như Helios hay PVSyst: mô hình hóa hệ thống điện mặt trời với thông số kỹ thuật từ nhà sản xuất tấm pin mặt trời, thiết bị nghịch lưu (*inverter*), giàn khung đỡ tấm pin mặt trời, dây cáp điện; vị trí lắp đặt, hướng, góc nghiêng của các tấm pin mặt trời; các suy hao do nhiệt độ, phản xạ, tán xạ, v.v.). Các công ty phát triển phần mềm mô phỏng có các đội ngũ chuyên gia gồm các nhà toán học, vật lý và kỹ sư, nghiên cứu các mô hình toán học để có thể ước lượng $$S$$ ngày càng chính xác hơn.

Chúng ta hãy thử ước lượng $$S$$ theo đồ thị đường cong hình chuông và so sánh với ước lượng của phần mềm PVSyst.

Nhìn vào đồ thị đường cong công suất phát điện mặt trời, bạn đọc dễ dàng nhận ra công suất điện mặt trời bắt đầu xuất hiện khi mặt trời lên (6 AM), đạt giá trị đỉnh lúc giữa trưa (12 PM) và tắt lúc mặt trời lặn (6 PM). Tùy vào tình hình thời tiết mỗi ngày mà đồ thị công suất phát của hệ thống điện mặt trời có các giá trị khác nhau nhưng cơ bản thì vẫn tuân theo dạng hình chuông. Năng lượng (công suất theo thời gian) tạo ra trong ngày được tính bằng diện tích dưới đường cong hình chuông. Để tính được diện tích này cần có biểu diễn hàm số của công suất điện mặt trời theo thời gian. Một đường cong hình chuông có biểu diễn hàm số như sau:

$$P(t) = A \times e^{-\frac{(t-\mu)^2}{2\sigma^2}}. \qquad (1)$$

Trong đó, $$A$$ là công suất phát lớn nhất của hệ thống điện mặt trời, tính theo đơn vị $$1000\text{ kW}$$; $$\mu$$ là mốc thời gian 12 giờ trưa, $$\sigma$$ là độ lệch chuẩn. Quan sát kỹ hơn, bạn đọc sẽ thấy năng lượng mặt trời phát ra chủ yếu tập trung từ khoảng 10 AM đến 2 PM, tức độ lệch chuẩn $$\sigma = 1 \div 2$$. Để có ước lượng ban đầu, ta chọn $$\sigma = 1.5$$.

Sử dụng công thức tích phân Gauss, ta có:

$$\begin{aligned}
E(t) &= \int_{-\infty}^{+\infty} P(t)\,dt \\
&= \int_{-\infty}^{+\infty} 1000 e^{-(t-12)^2 / (2 \times (1.5)^2)}\,dt \\
&= 1000 \times 1.5 \times \sqrt{2 \times \pi} \approx 3760\text{ (kWh)}.
\end{aligned}$$

Nếu đây là sản lượng điện trung bình trong một ngày mà hệ thống điện mặt trời phát ra thì một năm hệ thống này có thể tạo ra:

$$S = 3760 \times 365 = 1{,}372{,}400\text{ (kWh)}.$$

Để đánh giá độ lệch chuẩn cho công thức (1), chúng ta đã nhận xét năng lượng mặt trời chủ yếu phát ra trong khoảng thời gian từ 10 AM – 2 PM (4 giờ). Từ đây, có một nguyên tắc tính nhanh sản lượng điện tạo ra trong năm gọi là quy tắc số giờ nắng (*peak sun hours*).

Diện tích của hình chữ nhật màu vàng (có chiều rộng là 4 giờ và chiều cao là $$1000\text{ kW}$$, biểu diễn khái niệm số giờ nắng) là một cách ước lượng khác của sản lượng điện tạo ra trong một ngày:

$$4 \times 1000 = 4000\text{ (kWh)}.$$

Kết quả là một năm hệ thống điện mặt trời có thể phát ra:

$$S = 4000 \times 365 = 1{,}460{,}000\text{ (kWh)}.$$

Bản thân giá trị $$S = 1{,}433{,}293\text{ (kWh)}$$ cho bởi phần mềm PVSyst cũng có sai số, nên việc dùng giá trị ước lượng nào cho bài toán đầu tư phụ thuộc vào các dữ liệu về hiệu suất của những hệ thống tương tự trong quá khứ mà nhà đầu tư có hoặc mua từ các nguồn độc lập.

Mong rằng thông qua bài viết ngắn này, bạn đọc tạp chí *Pi* thấy rằng ứng dụng toán học ẩn chứa trong công việc hàng ngày của chúng ta rất nhiều và việc nắm bắt các khái niệm, ứng dụng của toán học cho phép bạn ngày càng yêu công việc của mình hơn và trên hết là yêu toán hơn.

---
*Tác giả: Mai Văn Trung — Giám đốc hoạt động, Nam Energy.*
