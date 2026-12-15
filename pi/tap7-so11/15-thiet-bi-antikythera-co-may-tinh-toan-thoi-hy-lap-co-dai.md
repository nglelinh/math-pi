---
layout: pi_article
issue_slug: "tap7-so11"
section: "Lịch sử Toán học"
title: "Thiết bị Antikythera: Cỗ máy tính toán thời Hy Lạp cổ đại"
author: "Hoàng Văn Long"
pages: "55–61"
lang: vi
permalink: /pi/tap7-so11/thiet-bi-antikythera-co-may-tinh-toan-thoi-hy-lap-co-dai/
---

*Hoàng Văn Long (Hà Nội)*

Bộ phim *Indiana Jones and the Dial of Destiny* (2023) xoay quanh một thiết bị cổ đại được hư cấu là do Archimedes chế tạo để tìm đứt gãy thời gian. Trên thực tế, nguồn cảm hứng của bộ phim chính là **thiết bị Antikythera** — một hiện vật cơ khí có thật được phát hiện đầu thế kỷ XX tại Hy Lạp, mang theo câu chuyện khoa học và toán học kỳ thú không kém phim ảnh.

## 1. Quá trình phát hiện và những nghiên cứu ban đầu

Năm 1900, các thợ lặn mò bọt biển gần đảo Antikythera (Hy Lạp) phát hiện một con tàu đắm thời Hy Lạp cổ đại. Trong số hiện vật được trục vớt có một khối đồng cỡ một quyển từ điển lớn; vài tháng sau, khối này vỡ ra để lộ nhiều bánh răng cơ khí tinh xảo cỡ đồng xu. Tổng cộng có $$82$$ mảnh vỡ đang được lưu giữ tại bảo tàng Athens, và đến nay việc ghép nối trọn vẹn chúng vẫn là câu hỏi lớn.

Giai đoạn 1905–1906, nhà nghiên cứu ngôn ngữ cổ đại Albert Rehm tìm thấy trên cùng một mảnh vỡ ba con số thiên văn đặc biệt: $$19$$, $$76$$ và $$223$$:

- **Chu kỳ Meton ($$19$$ năm):** bằng $$235$$ chu kỳ giao hội của Mặt Trăng (xấp xỉ $$27,32166$$ ngày cho mỗi chu kỳ thiên văn). Sau $$19$$ năm, pha tròn/khuyết của Mặt Trăng lặp lại đúng ngày cố định trong dương lịch.
- **Chu kỳ Callippus ($$76$$ năm):** gấp $$4$$ lần chu kỳ Meton để bù sai số của năm dương lịch gần $$365\frac{1}{4}$$ ngày.
- **Chu kỳ Saros ($$223$$ tháng):** chu kỳ lặp lại của nguyệt thực và nhật thực do người Babylon cổ đại phát hiện.

Từ đó, Rehm đề xuất thiết bị Antikythera là một máy tính thiên văn, dù mô hình ban đầu của ông còn thiếu dữ liệu.

Vào những năm 1950, nhà vật lý và sử học khoa học Derek de Solla Price đã chụp X-quang 2 chiều các mảnh vỡ và nhận ra bên trong có ít nhất $$27$$ bánh răng (ngày nay biết là hơn $$30$$). Ông phát hiện bánh răng $$127$$ răng liên quan tới chu kỳ Meton $$19$$ năm ($$19$$ năm có $$254 = 2 \times 127$$ chu kỳ lặp lại vị trí Mặt Trăng trên bầu trời), nối với bánh răng $$38 = 19 \times 2$$ răng qua các bánh răng trung gian. Sau 16 năm nghiên cứu, Price công bố cuốn *Các bánh răng từ người Hy Lạp* (1974), khẳng định thiết bị có các mặt số trước–sau vận hành bằng tay quay để tính vị trí Mặt Trời, Mặt Trăng và các hành tinh cho bất kỳ ngày nào.

Sau Price, nhà nghiên cứu Michael Wright (Bảo tàng Khoa học London) cùng nhà sử học máy tính Allan Bromley chụp X-quang lại, chỉ ra các điểm chưa chính xác trong mô hình Price và tự chế tạo thành công bản phục dựng bằng đồng thau với các bánh răng dày chỉ $$1$$–$$2\text{ mm}$$, chứng minh kỹ nghệ cổ đại hoàn toàn có thể chế tạo được cỗ máy như vậy.

## 2. Giả thuyết mới về cấu tạo chi tiết và vận hành

Năm 2005, thiết bị Antikythera được chụp cắt lớp CT độ phân giải cao kết hợp thuật toán xử lý bề mặt của Hewlett–Packard (HP). Dựa trên dữ liệu mới, nhà toán học Tony Freeth (Anh) và nhà sử học thiên văn Alexander Jones (Đại học New York) đã giải mã nhiều cơ chế tinh vi:

- **Mặt sau và dự đoán nhật/nguyệt thực:** Bánh răng chính có $$223$$ răng ứng với chu kỳ Saros, dẫn động kim chỉ trên đĩa xoắn ốc $$4$$ vòng chia thành $$223$$ phần.
- **Chuyển động biến thiên của Mặt Trăng:** Bốn bánh răng nhỏ gắn lệch tâm khoảng $$1\text{ mm}$$ thông qua cơ chế chốt và rãnh (do Wright phát hiện) trên vành bánh răng $$223$$ răng, mô phỏng quỹ đạo lệch tâm theo mô hình *epicycle* (kết hợp hai chuyển động tròn) nhằm tái hiện sự biến thiên tốc độ của Mặt Trăng trên quỹ đạo ellipse quanh Trái Đất.

![Hình 5. Dạng quỹ đạo epicycle theo mô tả của Ptolemy](/public/pi/tap7-so11/figures/fig28-antikythera-epicycle.svg)

*Hình 5. Dạng quỹ đạo epicycle theo mô tả của nhà toán học Hy Lạp cổ đại Ptolemy. Một hành tinh chuyển động tròn trên một đường tròn mà tâm của nó cũng chuyển động tròn trên một quỹ đạo có tâm tại điểm đánh dấu X gần Trái Đất. Nếu nhìn từ điểm ($$\cdot$$) thì hành tinh có vận tốc góc không đổi.*

- **Mặt trước và chu kỳ các hành tinh:** Dữ liệu CT năm 2005 giúp đọc thêm nhiều văn tự khắc trên hiện vật, trong đó năm 2016 Alexander Jones phát hiện mô tả các vành với viên bi biểu diễn Mặt Trời và $$5$$ hành tinh cổ đại (sao Thủy, sao Kim, sao Hỏa, sao Mộc, sao Thổ), cùng hai con số bất ngờ là $$462$$ (cho sao Kim) và $$442$$ (cho sao Thổ).

Nhóm nghiên cứu của Freeth đã giải thích hai con số này bằng **công thức Parmenides** (nhà toán học Hy Lạp thế kỷ VI–V TCN): nếu đại lượng $$\theta$$ có hai phân số xấp xỉ là $$\frac{p}{q}$$ và $$\frac{r}{s}$$, thì các phân số xấp xỉ mới có dạng

$$\frac{p + kr}{q + ks} \qquad \text{hoặc} \qquad \frac{kp + r}{kq + s}.$$

Áp dụng cho sao Kim từ hai chu kỳ cổ đại $$(5, 8)$$ và $$(720, 1151)$$, ta thu được bảng các chu kỳ ứng viên:

![Hình 6. Các chu kỳ được sinh từ hai chu kỳ (5, 8) và (720, 1151) cho sao Kim](/public/pi/tap7-so11/figures/fig29-antikythera-chu-ky-sao-kim.svg)

*Hình 6. Các chu kỳ được sinh từ hai chu kỳ $$(5, 8)$$ và $$(720, 1151)$$ cho sao Kim. Các chu kỳ có thể phân tích thành các thừa số nguyên tố nhỏ hơn $$100$$ được tô màu.*

Để chế tạo cơ khí khả thi, chu kỳ được chọn phải vừa chính xác, vừa phân tích được thành các thừa số nguyên tố nhỏ để giảm kích thước bánh răng, đồng thời chia sẻ thừa số nguyên tố giữa các hành tinh để dùng chung bánh răng. Cụ thể:

- Với sao Kim, cặp $$(1445, 2310)$$ rút gọn chia $$5$$ thành $$(289, 462) = (17^2, \, 2 \times 3 \times 7 \times 11)$$, ứng với $$289$$ chu kỳ giao hội trong $$462$$ năm.
- Với sao Thổ, chu kỳ được chọn là $$(427, 442) = (7 \times 61, \, 2 \times 13 \times 17)$$, ứng với $$427$$ chu kỳ giao hội trong $$442$$ năm.

Thừa số chung $$17$$ (và $$2, 7$$) cho phép hai hệ bánh răng dùng chung một số bộ phận, tối ưu đáng kể kết cấu bên trong. Trong mô hình cấu tạo bên trong theo Tony Freeth, toàn bộ cỗ máy gồm $$14$$ cụm chính: từ kim chỉ Mặt Trăng và các tiết điểm Mặt Trăng, cơ chế Mặt Trời, bánh răng đầu vào gắn tay quay, bánh răng $$53$$ răng, bánh răng $$38$$ răng, bánh răng chính, bánh răng $$127$$ răng cho chuyển động trung bình của Mặt Trăng, cơ chế trục–lỗ cho chuyển động biến thiên, cho tới bánh răng $$188$$ răng (hàn vào bánh răng $$223$$ răng) điều khiển các lịch Meton, Olympiad và Saros.

## 3. Bí ẩn về nguồn gốc

Dù chưa có kết luận dứt khoát về tác giả của thiết bị Antikythera, các sử liệu cổ đại gợi ra nhiều manh mối đáng chú ý. Học giả La Mã Cicero từng ghi chép rằng **Archimedes** đã chế tạo một quả cầu mô phỏng chuyển động Mặt Trời, Mặt Trăng và các hành tinh (Wright cũng đã phục dựng mô hình quả cầu này); nhiều khả năng thiết bị Antikythera là bước phát triển tiếp theo từ truyền thống cơ khí của Archimedes.

Bên cạnh đó, Cicero cũng nhắc tới một thiết bị tương tự do nhà toán học Hy Lạp **Posidonius** chế tạo khi ông ở đảo Rhodes — đúng trên tuyến hàng hải mà con tàu chở thiết bị Antikythera gặp nạn. Hơn nữa, đảo Rhodes còn là nơi nhà thiên văn và toán học **Hipparchus** (cha đẻ của lượng giác) sinh sống vài thập kỷ trước Posidonius, nên giả thuyết liên hệ tới Hipparchus cũng được đặt ra. Nếu chưa có thêm hiện vật hay văn bản khảo cổ mới, nguồn gốc chính xác của thiết bị vẫn còn bỏ ngỏ.

## 4. Lời kết

Thiết bị Antikythera hé lộ một diện mạo hoàn toàn mới về trình độ toán học và cơ khí chính xác thời Hy Lạp cổ đại. Trước khi phát hiện này được giải mã, cơ cấu bánh răng thiên văn sớm nhất được biết đến chỉ là một đồng hồ Mặt Trời kết hợp lịch thời Byzantine từ thế kỷ VI Công nguyên — đơn giản hơn rất nhiều so với thiết bị Antikythera. Các nghiên cứu khảo cổ và khoa học trong tương lai chắc chắn sẽ tiếp tục mang lại nhiều khám phá bất ngờ về tri thức của nhân loại thời cổ đại.

## Tài liệu tham khảo

1. Freeth, T. *An Ancient Greek Astronomical Calculation Machine Reveals New Secrets.* Scientific American, 326(1), 24–33 (2022).
2. Freeth, T., Bitsakis, Y., Moussas, X., Seiradakis, J. H., Tselikas, A., Mangou, H., ... Edmunds, M. G. *Decoding the ancient Greek astronomical calculator known as the Antikythera Mechanism.* Nature, 444(7119), 587–591 (2006).
3. Freeth, T., Higgon, D., Dacanalis, A., MacDonald, L., Georgakopoulou, M., & Wojcik, A. *A Model of the Cosmos in the ancient Greek Antikythera Mechanism.* Scientific Reports, 11(1) (2021).
4. Jones, A. *A portable cosmos: revealing the Antikythera Mechanism, scientific wonder of the ancient world.* New York, NY: Oxford University Press (2017).
5. Lin, J.-L., & Yan, H.-S. *Decoding the Mechanisms of Antikythera Astronomical Device.* Springer (2015).
