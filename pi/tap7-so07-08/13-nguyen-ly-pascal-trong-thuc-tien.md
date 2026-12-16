---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "13-nguyen-ly-pascal-trong-thuc-tien"
section: "Tìm hiểu Khoa học"
title: "Nguyên lý Pascal trong thực tiễn"
author: "Nguyễn Hoàng Vũ"
pages: "56–62"
lang: vi
permalink: /pi/tap7-so07-08/13-nguyen-ly-pascal-trong-thuc-tien/
---

Tiếp nối bài viết ở số trước về quá trình Blaise Pascal khám phá ra nguyên lý truyền áp suất trong chất lỏng, bài viết này giới thiệu những ứng dụng sinh động của **nguyên lý Pascal** và **bình thông nhau** từ tự nhiên, xây dựng, y học cho tới kỹ thuật thủy lực hiện đại.

![Minh họa ống chữ U đo áp suất khí và máy ép thủy lực theo nguyên lý Pascal](/public/pi/tap7-so07-08/figures/nguyen-ly-pascal-thuy-luc.svg)

## 1. Ứng dụng của bình thông nhau

- **Tháp nước và giếng phun tự nhiên:** Nước được bơm lên bể chứa đặt ở đỉnh tháp cao. Áp suất thủy tĩnh của cột nước trên tháp truyền qua mạng lưới ống dẫn tới từng vòi nước nhà dân (nhánh còn lại của bình thông nhau); tầng nhà càng cao thì chênh lệch độ cao so với tháp càng nhỏ nên áp suất nước càng yếu. Trong tự nhiên, các **giếng phun (artesian well)** hoạt động y hệt khi khoan chạm mạch nước ngầm có mực áp suất cao hơn mặt đất.
- **Ống thăng bằng trong xây dựng và đo huyết áp:** Thợ xây dùng một ống nhựa trong suốt chứa nước để gióng hàng ngang chính xác nhờ mực nước ở hai đầu ống luôn nằm trên cùng một mặt phẳng ngang. Tương tự, khi bác sĩ đo huyết áp cho bệnh nhân, vị trí băng quấn đo phải đặt **ngang bằng với tim** để loại bỏ sai số áp suất thủy tĩnh của cột máu.
- **Ống chữ U đo áp suất khí (áp kế):** Khi một nhánh ống chữ U thông với khí quyển và nhánh kia nối với bình chứa khí, chênh lệch áp suất giữa khối khí và khí quyển được xác định theo độ chênh mực chất lỏng $$\Delta h$$:
  $$\Delta P = \rho g \Delta h,$$
  trong đó $$\rho$$ là khối lượng riêng của chất lỏng trong ống. Để đo chênh lệch áp suất nhỏ chính xác hơn, người ta làm một nhánh dạng **giếng** tiết diện lớn $$S_1$$ và nhánh kia tiết diện nhỏ $$S_2$$ (hoặc đặt nghiêng một góc $$\alpha$$ so với phương ngang).
- **Âu tàu vận chuyển qua đập nước:** Để đưa tàu thuyền vượt qua hai mực nước chênh lệch (như ở kênh đào Panama hay các âu tàu xây từ thời nhà Tống ở Trung Quốc thế kỷ X), người ta đóng hai cửa chặn tạo khoang trung gian rồi mở van thông nước với phía tàu muốn đi tới; mực nước tự động cân bằng theo nguyên tắc bình thông nhau.

### Bài tập thực hành (Ống chữ U dạng giếng)
1. Cho ống chữ U có nhánh giếng tiết diện $$S_1$$, nhánh nhỏ tiết diện $$S_2$$. Khi có chênh lệch áp suất ứng với độ chênh mực chất lỏng $$\Delta h$$, mực chất lỏng bên giếng hạ xuống $$h_1$$ còn bên nhánh nhỏ dâng lên $$h_2$$:
   - a) Viết phương trình liên hệ giữa $$\Delta h, h_1, h_2$$ ($$\Delta h = h_1 + h_2$$).
   - b) Viết phương trình bảo toàn thể tích liên hệ $$h_1, h_2, S_1, S_2$$ ($$S_1 h_1 = S_2 h_2$$).
   - c) Thiết lập biểu thức $$h_2$$ theo $$\Delta h$$ ($$h_2 = \dfrac{\Delta h}{1 + S_2/S_1}$$) và đề xuất cách chia vạch đọc trực tiếp $$\Delta h$$ bên nhánh nhỏ.
2. Thực hiện tương tự cho trường hợp nhánh nhỏ đặt nghiêng một góc $$\alpha$$ so với phương ngang (quãng dịch chuyển dọc theo ống nghiêng tăng lên $$1/\sin\alpha$$ lần, giúp tăng độ nhạy đọc số đo).

## 2. Khuếch đại lực nhờ hệ thống thủy lực

Khi tác dụng lực $$F_1$$ lên piston nhỏ diện tích $$S_1$$, áp suất tăng thêm $$p = \frac{F_1}{S_1}$$ được truyền nguyên vẹn theo mọi hướng trong chất lỏng, tạo ra lực nâng $$F_2$$ lên piston lớn diện tích $$S_2$$:

$$\frac{F_2}{F_1} = \frac{S_2}{S_1}.$$

- **Kích thủy lực, thang máy và cầu nâng:** Trong kích thủy lực nâng ô tô, lực ấn tay được khuếch đại hai lần liên tiếp — lần thứ nhất qua đòn bẩy tay quay, lần thứ hai qua tỉ số diện tích hai piston. Nguyên lý này cũng dùng để nâng các nhịp cầu cho tàu lớn đi qua.
- **Máy ép thủy lực và tay máy xúc:** Đảo chiều chuyển động của piston lớn xuống dưới cho ta máy ép kim loại, máy nghiền phế liệu. Đặc biệt, nhờ chất lỏng truyền áp suất qua ống mềm uốn lượn được, hệ thống thủy lực trên **máy xúc** vừa khuếch đại lực vừa **chuyển hướng lực** linh hoạt qua các khớp gấp.
- **Hệ thống phanh thủy lực trên ô tô và máy bay:** Khi người lái đạp chân phanh với lực $$100\text{ N}$$ qua cần đòn bẩy tỉ lệ $$20\text{ cm} : 4\text{ cm}$$ (khuếch đại $$5$$ lần thành $$500\text{ N}$$), lực này ép vào xi lanh chính đường kính nhỏ (ví dụ $$0{,}5\text{ cm}$$) rồi truyền đồng thời tới các xi lanh bánh xe đường kính lớn hơn để ép má phanh. Theo định luật bảo toàn công, lợi bao nhiêu lần về lực thì thiệt bấy nhiêu lần về quãng đường dịch chuyển. Trong máy bay, hệ thống thủy lực còn điều khiển cánh tà, đuôi lái và càng hạ cánh. Các công cụ cầm tay như cờ lê thủy lực, máy cắt thủy lực cũng hoạt động theo nguyên lý này.

## 3. Đôi nét về lịch sử: Joseph Bramah và William Armstrong

- **Joseph Bramah (1748–1814):** Cuối thế kỷ XVIII, hơn một thế kỷ sau khi Pascal công bố lý thuyết, kỹ sư người Anh Joseph Bramah mới chế tạo thành công **chiếc máy ép thủy lực đầu tiên** trong lịch sử, mở ra bước ngoặt cho cuộc Cách mạng công nghiệp Anh.
- **William Armstrong (1810–1900):** Giữa thế kỷ XIX, Armstrong ứng dụng thủy lực để chế tạo cần cẩu cỡ lớn tại cảng biển (nâng hàng trăm tấn), xây cầu nâng tại Newcastle và phát minh ra **bình tích áp thủy lực** (dùng piston đè quả nặng lên cột nước) cung cấp mạng lưới áp suất thủy lực công nghiệp phổ biến khắp châu Âu tới tận thập niên 1970. Đáng chú ý, ngay từ thế kỷ XIX, Armstrong đã tiên đoán năng lượng hóa thạch như than đá cần được thay thế bởi **thủy điện** và **năng lượng mặt trời** — ngôi nhà của ông ở Newcastle là ngôi nhà đầu tiên trên thế giới dùng điện thủy điện.
