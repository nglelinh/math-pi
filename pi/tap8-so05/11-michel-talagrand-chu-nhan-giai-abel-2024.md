---
layout: pi_article
issue_slug: "tap8-so05"
section: "Đời sống Toán học"
title: "Michel Talagrand, chủ nhân giải Abel 2024"
author: "Người dịch: Cấn Văn Hảo"
pages: "40–43"
lang: vi
permalink: /pi/tap8-so05/michel-talagrand-chu-nhan-giai-abel-2024/
---

*Năm 2024, nhà toán học người Pháp **Michel Talagrand** đã được trao **giải thưởng Abel** — một trong những vinh dự cao quý nhất của toán học — vì những đóng góp đột phá cho lý thuyết xác suất và giải tích hàm, với những ứng dụng sâu rộng trong vật lý toán và thống kê.*

## Một cuộc đời như chuyển động Brown

Michel Talagrand tự ví hành trình của mình giống như **chuyển động Brown** với nhiều ngã rẽ bất ngờ. Từ nhỏ, việc học của ông bị gián đoạn bởi chứng bong võng mạc: năm 15 tuổi, ông phải nằm viện một tháng để cứu mắt trái sau khi mắt phải đã hỏng trước đó. Để xua tan nỗi lo bị mù, cha ông — một giáo viên toán — đã giúp trí óc ông luôn bận rộn với toán học. *"Đó là cách tôi học được sức mạnh của sự trừu tượng"*, ông hồi tưởng.

Tốt nghiệp đại học năm 1974, ông vào làm việc tại Trung tâm Nghiên cứu Khoa học Quốc gia Pháp (CNRS) cho tới khi nghỉ hưu năm 2017. Trong thập niên đầu, ông nghiên cứu về hình học các không gian nhiều chiều (không gian Banach), rồi dần chuyển sang lý thuyết xác suất — nơi lăng kính hình học nhiều chiều đã mang lại cho ông những bước ngoặt học thuật lớn nhất.

## Ba trụ cột đột phá của Michel Talagrand

### 1. Cực trị của quá trình Gauss và kỹ thuật chuỗi tổng quát (Generic Chaining)
Một quá trình Gauss $$(X_t)_{t \in T}$$ với kỳ vọng $$0$$ có phân phối hoàn toàn xác định bởi hiệp phương sai, cảm sinh hàm khoảng cách trên tập chỉ số $$T$$:

$$d(s, t) = \left(\mathbb{E}\left[(X_s - X_t)^2\right]\right)^{1/2}.$$

Bài toán cốt lõi là ước lượng cực đại $$S_T = \sup_{t \in T} X_t$$ và kỳ vọng $$\mathbb{E}(S_T)$$ — bài toán có ứng dụng trực tiếp từ dự báo mực nước lũ cực đại đến phân tích dữ liệu nhiều chiều. Talagrand phát triển kỹ thuật **generic chaining** bằng cách xấp xỉ $$T$$ qua một dãy tập con hữu hạn $$T_0 = \{t_0\} \subset T_1 \subset \dots \subset T_m \subset T$$ với kích thước tăng trưởng $$\lvert T_i \rvert \le 2^{2^i}$$ và phép chiếu $$\pi_i : T \to T_i$$ thỏa mãn $$d(t, \pi_i(t)) = d(t, T_i)$$. Qua phân tích telescoping

$$X_t - X_{t_0} = \sum_{i \ge 1} \left(X_{\pi_i(t)} - X_{\pi_{i-1}(t)}\right),$$

ông thiết lập chặn trên sắc nét

$$\mathbb{E}(S_T) \le C \sup_{t \in T} \sum_{i \ge 0} 2^{i/2} d(t, T_i)$$

và đồng thời chứng minh chặn dưới tương ứng (định lý *Talagrand majorizing measure theorem*), hoàn thiện lời giải trọn vẹn cho bài toán cỡ của cực đại quá trình Gauss.

### 2. Bất đẳng thức tập trung độ đo (Concentration of Measure)
Khi tung một đồng xu cân bằng $$10$$ lần, xác suất nhận được $$4, 5$$ hoặc $$6$$ mặt ngửa là $$66\%$$; khi tăng lên $$1\,000$$ lần, xác suất số mặt ngửa nằm trong đoạn $$[450, 550]$$ lên tới $$99{,}7\%$$. Tổng quát hơn, xác suất tập trung quanh giá trị trung bình lớn hơn $$1 - \exp(-cn)$$ theo tốc độ mũ.

Talagrand đã thiết lập một hệ thống các **bất đẳng thức tập trung** mạnh mẽ, chứng minh rằng nhiều hàm của vô số biến ngẫu nhiên độc lập vẫn tập trung rất chặt quanh trung vị của chúng. Những bất đẳng thức này trở thành công cụ nền tảng trong tối ưu tổ hợp (như bài toán xếp thùng *bin packing*), khoa học máy tính lý thuyết và thống kê hiện đại.

### 3. Chứng minh công thức Parisi cho thủy tinh spin (Spin Glasses)
Trong vật lý thống kê, mô hình **thủy tinh spin** mô tả những hệ tương tác hỗn loạn cực kỳ phức tạp. Nhà vật lý Giorgio Parisi (giải Nobel Vật lý 2021) đã đưa ra một công thức trực giác cho năng lượng tự do của mô hình này (công thức Parisi), nhưng ngay cả ông từng nghĩ nó khó đến mức không thể chứng minh chặt chẽ. Kết hợp với chặn trên của Francesco Guerra, Talagrand đã dành hơn 5 năm xây dựng chặn dưới và hoàn tất chứng minh toán học trọn vẹn cho công thức Parisi.

Ở tuổi 72, Michel Talagrand vẫn giữ phương châm giản dị: kiên nhẫn hiểu thật sâu những điều cơ bản nhất để biến lý thuyết khó thành công cụ trong sáng cho thế hệ sau. Ông còn trích tiền từ các giải thưởng của mình để lập giải thưởng khuyến khích các nhà nghiên cứu trẻ trong lĩnh vực xác suất và giải tích.
