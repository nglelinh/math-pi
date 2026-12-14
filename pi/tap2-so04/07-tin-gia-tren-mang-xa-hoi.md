---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "tin-gia-tren-mang-xa-hoi"
section: "Quán Toán"
title: "Tin giả trên mạng xã hội"
author: "Nguyễn Hoàng Thạch"
pages: "35-37"
lang: vi
permalink: /pi/tap2-so04/tin-gia-tren-mang-xa-hoi/
---

## 1. Vấn đề tin giả

Sự phát triển mạnh mẽ của mạng xã hội (*Facebook*, *Twitter*, diễn đàn...) và thiết bị di động giúp thông tin lan truyền nhanh, rẻ và đa chiều hơn báo chí truyền thống. Tuy nhiên, áp lực về tốc độ và số lượng khiến nhiều thông tin không được kiểm chứng trước khi đăng tải, tạo môi trường thuận lợi cho **tin giả** (*fake news*) bùng nổ, đặc biệt được chú ý rộng rãi sau cuộc bầu cử tổng thống Mỹ năm 2016 [1].

Mạng xã hội đóng vai trò như những “hộp cộng hưởng”, khiến tin giả lan truyền nhanh chóng trong các cộng đồng lớn. Bài toán phát hiện tin giả bằng thuật toán đòi hỏi tốc độ xử lý dữ liệu khổng lồ, độ chính xác cao và sự kết hợp nhiều lĩnh vực như khai phá dữ liệu, lý thuyết đồ thị và tâm lý học.

## 2. Đặc trưng của tin giả

Các nghiên cứu đều thống nhất rằng “giả” nghĩa là sai sự thật và có thể kiểm chứng cái sai đó, nhưng vẫn có sự khác biệt về tiêu chí chủ đích (ví dụ: bản tin trào phúng có được tính là tin giả hay không [4]).

Tin giả thường được tạo ra bởi chương trình máy tính tự động (*bot*), người chuyên làm tin giả hoặc người *troll*. Tài khoản phát tán thường thiếu thông tin rõ ràng, ít bạn bè. Nội dung tin giả hay dùng tiêu đề giật gân, hình ảnh chỉnh sửa không liên quan và các mẫu lặp lại về dùng từ, dấu câu, lỗi ngữ pháp.

Trên mạng xã hội, người dùng có xu hướng kết nối với những người cùng quan điểm, tạo nên các cộng đồng có hệ số co cụm (*clustering coefficient*) lớn. Kết hợp với thuật toán gợi ý nội dung tương tự, người dùng dễ rơi vào “bong bóng” thông tin một chiều, tin tưởng chia sẻ lại mà không kiểm chứng.

## 3. Phát hiện tin giả

Có hai hướng tiếp cận chính để phát hiện tin giả:

### 3.1. Phân tích nội dung

Đây là bài toán quen thuộc trong học máy. Quy trình xây dựng “bộ lọc tin giả” gồm 4 bước:
1. Xử lý dữ liệu thô.
2. Rút ra các đặc điểm (*feature extraction*).
3. Huấn luyện bộ lọc với dữ liệu mẫu.
4. Chạy bộ lọc trên dữ liệu thật.

Các đặc điểm được chia thành hai nhóm: **văn bản** (khai thác bằng xử lý ngôn ngữ tự nhiên) và **hình ảnh/video** (phát hiện chỉnh sửa bằng xử lý ảnh) [2, 3].

### 3.2. Phân tích nguồn tin

Thay vì lọc ở “cuối nguồn”, hướng tiếp cận đồ thị mạng xem sự lan truyền tin giả tương tự quá trình lây nhiễm dịch bệnh, với hai câu hỏi nghiên cứu mở:
1. Ở một trạng thái nào đó của mạng, có thể tìm ra nguồn phát tán thông tin (dịch bệnh) hay không?
2. Có thể cô lập một số đỉnh của đồ thị để dừng sự lan truyền thông tin hay dịch bệnh không?

Ngoài ra, có thể phân loại tài khoản dựa trên hành vi (ví dụ tài khoản cập nhật bất thường hơn 50 lần/ngày), dù việc tiếp cận dữ liệu đầy đủ thường bị ràng buộc bởi quyền riêng tư nên chủ yếu do các công ty mạng xã hội thực hiện.

## 4. Lời kết

Tin giả là một mặt trái của công nghệ, và các giải pháp kỹ thuật dù hiệu quả đến đâu cũng không thể hoàn hảo khi tin giả luôn “tiến hóa”. Bên cạnh việc rèn luyện tư duy phản biện để tự phân biệt đúng sai, có một giải pháp phi công nghệ rất đơn giản: thỉnh thoảng hãy rời khỏi màn hình, tắt kết nối và bước ra ngoài trời!

### Tài liệu tham khảo

- [1] Facebook's report. `https://fbnewsroomus.files.wordpress.com/2017/04/facebook-and-information-operations-v1.pdf`. Accessed: 2018-03-01.
- [2] Zhiwei Jin, Juan Cao, Yongdong Zhang, Jianshe Zhou, and Qi Tian. Novel visual and statistical image features for microblogs news verification. *Trans. Multi.*, 19(3):598–608, March 2017.
- [3] Cédric Maigrot, Ewa Kijak, and Vincent Claveau. Détection de fausses informations dans les réseaux sociaux : l'utilité des fusions de connaissances. *CORIA 2017*, Marseille, France, pp. 107–122, 2017.
- [4] Kai Shu, Amy Sliva, Suhang Wang, Jiliang Tang, and Huan Liu. Fake news detection on social media: A data mining perspective. *SIGKDD Explor. Newsl.*, 19(1):22–36, September 2017.
