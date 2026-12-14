---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "07-quan-toan"
section: "Quán Toán"
title: "Quán Toán (Hilbert học Toán, Hai biển quảng cáo cách nhau bao nhiêu?, Giải đáp bài Tù nhân)"
author: "Chủ Quán, Phan Thanh Hồng, Nguyễn Thị Nhung"
pages: "39–42"
lang: vi
permalink: /pi/tap2-so03/07-quan-toan/
---

## Hilbert học Toán (*Chủ Quán*)

Thành phố Königsberg (thuộc Phổ xưa, nay là Kaliningrad, Nga) — nơi gắn liền với bài toán "Bảy cây cầu ở Königsberg" của Euler — là quê hương của nhiều tên tuổi lớn như Kant, Hilbert, Hurwitz và Minkowski. Mùa thu năm 1880, ở tuổi 18, David Hilbert vào Đại học Königsberg — ngôi trường có truyền thống toán học xuất sắc từ thời Jacobi và Richelot (người phát hiện ra tài năng của Karl Weierstrass).

Trái với mong muốn của gia đình theo ngành Luật, Hilbert ghi danh học Toán (khi đó thuộc Khoa Triết học). Ngay học kỳ đầu ông nghe giảng về phép tính tích phân, định thức và độ cong mặt; học kỳ thứ hai ông tới Göttingen nghe giảng "ngẫu hứng" của Fuchs về phương trình vi phân tuyến tính; học kỳ tiếp theo tới Berlin gặp Weierstrass, Kummer, Kronecker, Helmholtz rồi trở về Königsberg. Tại đây, Hilbert cùng Hermann Minkowski và thầy giáo trẻ 25 tuổi Adolf Hurwitz hợp thành "bộ ba" không thể tách rời trên hành trình nghiên cứu toán học.

---

## Hai biển quảng cáo cách nhau bao nhiêu? (*Phan Thanh Hồng, Nguyễn Thị Nhung*)

Trên một con đường có các biển quảng cáo đặt cách đều nhau. Một cô bé ngồi trên ô tô chạy đều đếm số biển quảng cáo trong đúng 1 phút (bắt đầu đếm từ 1 biển và kết thúc ở một biển khác). Người bạn nói: *"Nếu lấy số biển vừa đếm nhân với 10 thì đúng bằng vận tốc (km/h) của xe ô tô chúng ta."*

Hỏi hai biển quảng cáo liên tiếp cách nhau bao nhiêu mét, dù không biết vận tốc cụ thể của xe?

**Gợi ý giải đáp:** Giả sử khoảng cách giữa hai biển liên tiếp là $$d$$ (km) và trong 1 phút xe đi qua $$n$$ khoảng (nếu đếm cả hai đầu mút hoặc tính số khoảng đi qua trong 1 phút là $$n$$). Trong 1 giờ (60 phút), xe đi được $$60n$$ khoảng, nên vận tốc của xe là $$v = 60nd\text{ (km/h)}$$. Theo giả thiết $$v = 10n$$, ta suy ra:

$$60nd = 10n \implies d = \frac{1}{6}\text{ km} \approx 166{,}7\text{ m}.$$

*(Nếu số biển đếm được là $$n+1$$ gồm cả biển đầu và biển cuối, khoảng cách vẫn được suy ra tương tự từ tỉ lệ giữa vận tốc và số khoảng đi qua mỗi phút.)*

---

## Giải đáp bài Tù nhân (*Chủ Quán*)

*(Xem đề bài tại Tạp chí Pi Tập 1, số 9 tháng 9/2017, trang 56)*

Giả sử trong nhà tù có $$n$$ tù nhân bị nhiễm bệnh (có chấm đen trên trán); mỗi người nhìn thấy chấm đen trên trán của những người khác nhưng không thấy trán mình. Ta chứng minh bằng quy nạp rằng cả $$n$$ người sẽ tự phát hiện ra và báo cáo lên trại đúng vào ngày thứ $$n$$:

- **Với $$n = 1$$:** Buổi sáng ngày thứ nhất, người nhiễm bệnh duy nhất (số 01) thấy không ai có chấm đen trên trán, trong khi trại thông báo có người bị bệnh. Anh ta hiểu ngay mình có chấm đen và báo cáo vào cuối ngày thứ nhất.
- **Với $$n = 2$$ (số 01 và 02):** Ngày thứ nhất cả hai đều thấy đúng 1 người có chấm đen nên chưa ai dám chắc mình bị bệnh. Sang ngày thứ hai, số 01 vẫn thấy số 02 còn ở đó (chưa được thả sau ngày thứ nhất), nên hiểu ngay mình cũng có chấm đen. Cả hai cùng báo cáo vào cuối ngày thứ hai.
- **Bước quy nạp:** Giả sử đúng với $$n$$ người. Nếu có $$n+1$$ người nhiễm bệnh, mỗi người trong số họ chỉ thấy đúng $$n$$ người có chấm đen. Nếu bản thân không nhiễm bệnh thì $$n$$ người kia đã được thả vào cuối ngày thứ $$n$$ (theo giả thiết quy nạp). Đến sáng ngày thứ $$n+1$$, thấy cả $$n$$ người đó vẫn còn ở lại, mọi người nhiễm bệnh đều suy ra mình cũng bị nhiễm và cùng báo cáo vào ngày thứ $$n+1$$.
