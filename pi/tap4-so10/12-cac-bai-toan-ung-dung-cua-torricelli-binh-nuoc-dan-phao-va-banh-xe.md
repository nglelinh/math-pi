---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "cac-bai-toan-ung-dung-cua-torricelli-binh-nuoc-dan-phao-va-banh-xe"
section: "Lịch sử Toán học"
title: "Các bài toán ứng dụng của Torricelli: Bình nước, đạn pháo và bánh xe"
author: "Nguyễn Hoàng Vũ (Viện Sinh học và Môi trường Đông Dương)"
pages: "48-53"
lang: vi
permalink: /pi/tap4-so10/cac-bai-toan-ung-dung-cua-torricelli-binh-nuoc-dan-phao-va-banh-xe/
---

*LTS. Học sinh phổ thông yêu Toán hẳn đã quen với điểm Torricelli (điểm trong tam giác có tổng khoảng cách tới ba đỉnh là nhỏ nhất) và thí nghiệm Torricelli đo áp suất khí quyển trong Vật lý. Cả hai đều gắn với Evangelista Torricelli. Bài viết giới thiệu một số đóng góp ứng dụng tiêu biểu của ông.*

## 1. Giới thiệu

Evangelista Torricelli (1608 – 1647) là nhà toán học và vật lý học người Ý, học trò của Galileo Galilei. Xuất thân trong một gia đình nghèo khó có cha làm thợ dệt, ông vẫn được tạo điều kiện theo học tại Rome dưới sự hướng dẫn của Benedetto Castelli và Bonaventura Cavalieri. Cuối năm 1641, ông đến làm việc cùng Galileo trong ba tháng cuối đời của thầy (Galileo mất tháng 1/1642), rồi kế nhiệm Galileo giữ chức trưởng Khoa Toán tại Đại học Pisa.

## 2. Bài toán bình nước

Năm 1643, khi nghiên cứu nguyên nhân giới hạn chiều cao bơm nước từ giếng, Torricelli thực hiện thí nghiệm kinh điển dùng cột thủy ngân trong chậu thủy tinh để đo áp suất khí quyển (độ cao cột thủy ngân khoảng $$76\text{ cm}$$), qua đó lần đầu tiên tạo ra chân không trong phòng thí nghiệm và đặt nền móng cho khái niệm áp suất khí quyển.

Từ nghiên cứu này, ông rút ra **định luật Torricelli**: vận tốc tia nước phun ra từ một lỗ nhỏ ở độ sâu $$h$$ dưới mặt thoáng bằng vận tốc vật rơi tự do từ độ cao $$h$$:

$$v = \sqrt{2gh}.$$

Có thể giải thích định luật này bằng bảo toàn năng lượng: khi một khối nước nhỏ $$\Delta m$$ thoát ra với vận tốc $$v$$, thế năng giảm đi $$\Delta mgh$$ chuyển hóa thành động năng $$\frac{\Delta m v^2}{2}$$, suy ra $$\frac{\Delta m v^2}{2} = \Delta mgh \implies v = \sqrt{2gh}$$. Theo động lực học, áp suất thủy tĩnh $$\rho gh$$ tác dụng lên tiết diện lỗ $$S$$ trong thời gian $$\Delta t$$ tạo xung lượng $$\rho gh S \Delta t = \Delta m v$$ với $$\Delta m = \rho v S \Delta t$$, cũng cho $$v = \sqrt{2gh}$$.

![Hình 3: Định luật Torricelli](/public/pi/tap4-so10/figures/fig40-torricelli-law.svg)

![Hình 4: Hình bao của các tia nước](/public/pi/tap4-so10/figures/fig41-torricelli-envelope.svg)

Mỗi tia nước chuyển động như vật ném ngang theo quỹ đạo parabol. Chọn gốc tọa độ tại mặt thoáng, trục đứng hướng xuống dưới, phương trình tham số là $$x = \sqrt{2gh}\,t$$ và $$y = h + \frac{1}{2}gt^2$$. Khử $$t$$ được:

$$y = h + \frac{x^2}{4h} \iff h^2 - yh + \frac{x^2}{4} = 0.$$

Điều kiện có nghiệm theo $$h$$ là $$\Delta = y^2 - x^2 \ge 0$$. Vì tia nước chỉ phun về một phía ($$x \ge 0$$), miền phủ bởi các tia nước bị giới hạn bởi đường thẳng nghiêng $$45^\circ$$ là $$y = x$$, trục $$x = 0$$ và mặt đất. Hơn nữa, đường thẳng $$y = x$$ tiếp xúc với từng parabol $$y = h + \frac{x^2}{4h}$$ tại mỗi độ sâu $$h$$.

## 3. Quỹ đạo của đạn pháo và bài toán vùng an toàn

Trong tác phẩm *Opera Geometrica* (1644), Torricelli nghiên cứu chuyển động ném xiên dưới tác dụng của trọng lực. Mở rộng kết quả rơi tự do của Galileo, ông chứng minh tính chất hình học: khi vật ném xiên theo phương $$AB$$ đạt độ cao cực đại tại $$C$$, độ cao này bằng một nửa độ cao nếu vật chuyển động thẳng đều theo $$AB$$ không trọng lực trong cùng khoảng thời gian, tức là $$BH = 2CH$$ (Hình 5).

![Hình 5: Khi vật được ném xiên theo phương AB đạt độ cao cực đại tại C, BH = 2CH](/public/pi/tap4-so10/figures/fig42-torricelli-bh2ch.svg)

Từ đó, Torricelli chứng minh quỹ đạo vật ném xiên là một đường parabol (Hình 6). Gọi $$F$$ là điểm cao nhất; dựng hình chữ nhật $$AGFH$$, đặt $$I$$ là trung điểm $$HF$$, rồi lấy trung điểm $$O$$ của $$HI$$ và $$N$$ của $$IF$$. Khi chia chuyển động thành chuyển động thẳng đều theo $$AB$$ và rơi tự do thẳng đứng, thời gian rơi tự do ứng với các đoạn $$LC, ID, ME, BF$$ tỉ lệ $$1 : 2 : 3 : 4$$ nên quãng đường rơi tỉ lệ với bình phương thời gian:

$$LC : ID : ME : BF = 1 : 4 : 9 : 16,$$

kéo theo

$$NE : ID : OC : HA = 1 : 4 : 9 : 16,$$

khẳng định quỹ đạo là đường parabol.

![Hình 6: Chứng minh quỹ đạo parabol](/public/pi/tap4-so10/figures/fig43-torricelli-parabola.svg)

Torricelli cũng chỉ ra cách dựng hình học quỹ đạo parabol khi biết độ lớn vận tốc ban đầu (qua đoạn đường kính thẳng đứng $$AB$$ biểu diễn cơ năng), phương pháp xác định tầm xa cực đại đạt tại góc bắn $$45^\circ$$, và chứng minh hình học (dựa trên tiếp tuyến parabol kiểu Apollonius) rằng hình bao của họ các quỹ đạo parabol có cùng vận tốc đầu cũng là một đường parabol.

Bằng giải tích hiện đại, vật ném xiên với vận tốc đầu $$v_0$$ và góc nâng $$\alpha$$ có phương trình:

$$x = v_0 \cos\alpha \cdot t, \qquad y = v_0 \sin\alpha \cdot t - \frac{gt^2}{2}.$$

Khử $$t = \frac{x}{v_0\cos\alpha}$$ ta được phương trình parabol:

$$y = -\frac{g}{2v_0^2\cos^2\alpha}x^2 + \tan\alpha \cdot x.$$

Viết lại dưới dạng phương trình bậc hai theo ẩn $$\tan\alpha$$:

$$-\frac{gx^2}{2v_0^2}\tan^2\alpha + x\tan\alpha - \left(\frac{gx^2}{2v_0^2} - y\right) = 0.$$

Điều kiện có nghiệm $$\Delta \ge 0$$ cho đường bao ngoài cùng là một parabol. Vùng nằm ngoài parabol bao này được gọi là *miền an toàn* vì đạn pháo không thể rơi tới.

![Hình 11: Hình bao của các quỹ đạo parabol cũng là một parabol](/public/pi/tap4-so10/figures/fig44-torricelli-safety-zone.svg)

Nhờ kết quả này, Torricelli cải tiến thước pháo binh hình bán nguyệt với các vạch chia theo tầm xa thay vì theo góc bắn, và lập bảng tra cứu tầm xa – độ cao làm chuẩn mực cho pháo binh châu Âu đến thế kỷ XVIII.

## Bài tập

1. Chứng minh với bình nước hình trụ trong bài, hai tia nước xuất phát từ hai độ sâu $$h_1$$ và $$h_2$$ sẽ cắt nhau tại điểm có độ sâu $$h_1 + h_2$$.
2. Chứng minh trong Hình 6, $$NE : ID : OC : HA = 1 : 4 : 9 : 16$$.
3. Dựng quỹ đạo của vật ném xiên theo phương pháp hình học nếu không biết độ lớn vận tốc nhưng biết hướng của vận tốc và tầm xa.
4. Hoàn thiện chứng minh (cả hình học và đại số) đường bao của các quỹ đạo ném xiên cũng là parabol.
5. Chứng minh tầm xa của chuyển động ném xiên cực đại với góc ném $$45^\circ$$ bằng hai cách: hình học (như của Torricelli) và đại số.
