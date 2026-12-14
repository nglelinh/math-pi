---
layout: pi_article
issue_slug: "tap5-so04"
volume: 5
issue: "4"
year: 2021
slug: "mo-hinh-sir-ve-su-lan-truyen-cua-dich-benh"
section: "Toán học và Cuộc sống"
title: "Mô hình SIR về sự lan truyền của dịch bệnh"
author: "Nguyễn Hoàng Thạch (Viện Toán học Việt Nam)"
pages: "2-5"
lang: vi
permalink: /pi/tap5-so04/mo-hinh-sir-ve-su-lan-truyen-cua-dich-benh/
---

Trong các số trước, chúng ta đã tìm hiểu vai trò của thống kê trong nghiên cứu dịch tả (*Pi*, tập 4, số 4 và 5, năm 2020) và việc dùng Toán học chứng minh hiệu quả của chủng ngừa (*Pi*, tập 5, số 1–2, năm 2021). Trong bài viết này, chúng ta tìm hiểu một trong những mô hình toán học kinh điển và phổ biến nhất dùng để mô phỏng sự lan truyền của bệnh truyền nhiễm: **mô hình SIR**.

### Giới thiệu

Cùng với thiên tai và chiến tranh, dịch bệnh luôn để lại những dấu ấn sâu sắc trong lịch sử nhân loại — từ đại dịch hạch thế kỷ 14 cướp đi khoảng $$40\%$$ đến $$60\%$$ dân số châu Âu, đến các bệnh truyền nhiễm góp phần làm suy tàn đế chế Aztec và Inca, hay các dịch bệnh thế kỷ 21 như SARS, Ebola, cúm gia cầm và đặc biệt là đại dịch toàn cầu COVID-19.

Để ứng phó với dịch bệnh, bên cạnh việc hiểu cơ chế lây lan, ta cần trả lời các câu hỏi định lượng: Sẽ có bao nhiêu người mắc bệnh? Tại mỗi thời điểm có bao nhiêu ca cần điều trị? Dịch kéo dài bao lâu? Biện pháp cách ly – phong tỏa hiệu quả ra sao? Vì không thể làm thí nghiệm lặp đi lặp lại trên con người, các mô hình toán học đóng vai trò thiết yếu để mô phỏng và dự báo.

### Mô hình SIR: ý tưởng

Mô hình SIR được đề xuất bởi William Ogilvy Kermack và Anderson Gray McKendrick trong bài báo kinh điển năm 1927 [4], dùng để nghiên cứu bệnh truyền nhiễm lây từ người sang người và tạo miễn dịch sau khi khỏi bệnh (suốt đời hoặc đủ lâu cho đến khi dịch kết thúc). Toàn bộ dân số được chia làm ba "khoang":
- $$S$$ (*susceptible*): những người khỏe mạnh, có thể mắc bệnh;
- $$I$$ (*infective*): những người đang bị bệnh, có khả năng lây cho người khác;
- $$R$$ (*recovered* hoặc *removed*): những người đã khỏi bệnh và không còn khả năng mắc bệnh lại.

![Sơ đồ chuyển trạng thái giữa các khoang S, I, R](/public/pi/tap5-so04/figures/fig01-sir-diagram.svg)

Với bệnh không tạo miễn dịch, người khỏi bệnh chuyển thẳng về $$S$$ (mô hình SIS); với bệnh miễn dịch tạm thời ta có mô hình SIRS; ngoài ra các mô hình như SEIR, SEIS còn thêm trạng thái $$E$$ (*exposed*) biểu diễn thời gian phơi nhiễm trước khi có khả năng lây bệnh.

Tại thời điểm $$t$$, trạng thái hệ được xác định bởi các hàm thực khả vi $$S(t)$$, $$I(t)$$, $$R(t)$$ (khi dân số đủ lớn để xấp xỉ rời rạc bằng liên tục).

### Những giả định về cơ chế lây lan

Mô hình SIR cơ bản dựa trên bốn giả định [1, Chương 9.2]:
1. *(i)* Dân số $$N = S(t) + I(t) + R(t)$$ không đổi theo thời gian $$t$$ (hợp lý khi thời gian dịch diễn ra tương đối ngắn).
2. *(ii)* Sự tiếp xúc giữa các cá thể trong toàn dân số là đồng đều: xác suất hai người bất kỳ tiếp xúc nhau là $$\dfrac{1}{N^2}$$ (hay một cá thể tiếp xúc ngẫu nhiên đồng đều với dân số).
3. *(iii)* Mỗi người đang bị bệnh có $$\beta$$ tiếp xúc có khả năng lây bệnh trong một đơn vị thời gian.
4. *(iv)* Số người khỏi bệnh tại thời điểm $$t$$ tỷ lệ thuận với số người đang bệnh: có $$\alpha I(t)$$ người chuyển từ $$I$$ sang $$R$$ mỗi đơn vị thời gian.

Lưu ý rằng ngoài giả định *(i)*, các giả định *(ii)–(iv)* đều là lý tưởng hóa (coi cá thể đồng nhất như phân tử hóa học, thời gian mắc bệnh tuân theo phân phối mũ), nhưng chúng giúp bài toán giải tích trở nên tường minh và nắm bắt đúng bản chất định tính của dịch.

### Hệ phương trình vi phân SIR

Từ giả định *(iii)*, tổng số tiếp xúc có thể lây bệnh từ nhóm $$I$$ là $$\beta I$$. Một tiếp xúc chỉ tạo ca nhiễm mới nếu xảy ra giữa một người nhóm $$I$$ và một người nhóm $$S$$, với tỷ lệ người nhóm $$S$$ trong dân số là $$\dfrac{S}{N}$$. Vậy số ca lây nhiễm mới mỗi đơn vị thời gian là $$\beta I \dfrac{S}{N}$$. Kết hợp với giả định *(iv)*, ta có phương trình cho $$I$$:

$$\dot{I} = \beta\frac{SI}{N} - \alpha I. \tag{1}$$

Với khoang $$S$$, chỉ có dòng chuyển sang $$I$$:

$$\dot{S} = -\beta\frac{SI}{N}. \tag{2}$$

Cuối cùng, do $$\dot{R} = -\dot{S} - \dot{I}$$:

$$\dot{R} = \alpha I. \tag{3}$$

Vì $$R$$ hoàn toàn xác định qua $$S$$ và $$I$$, hệ động lực rút gọn về hai phương trình:

$$\begin{cases} \dot{S} = -\beta\dfrac{SI}{N}, \\ \dot{I} = \beta\dfrac{SI}{N} - \alpha I, \end{cases} \tag{4}$$

với điều kiện ban đầu tại $$t = 0$$ là $$S(0) = S_0$$, $$I(0) = I_0$$, $$R(0) = 0$$ và $$S_0 + I_0 = N$$.

### Giới hạn khi $$t \to \infty$$

Trong mô hình SIR, $$S(t)$$ giảm đơn điệu và $$R(t)$$ tăng đơn điệu, đều bị chặn giữa $$0$$ và $$N$$, nên chúng hội tụ khi $$t \to \infty$$. Suy ra $$\dot{R} \to 0$$, và từ $$(3)$$ ta có $$I \to 0$$: trong một hệ đóng, dịch bệnh luôn chấm dứt. Để tìm tổng số người từng mắc bệnh $$R_\infty = \lim_{t\to\infty} R(t)$$, từ $$(3)$$ thay $$I = \dfrac{\dot{R}}{\alpha}$$ vào $$(2)$$:

$$\dot{S} + \frac{\beta}{N\alpha}\dot{R}S = 0 \iff \frac{d}{dt}\left(S \exp\!\left(\frac{\beta}{N\alpha}R\right)\right) = 0.$$

Lấy tích phân và dùng $$R_0 = 0$$ suy ra hằng số tích phân $$C = S_0$$:

$$S \exp\!\left(\frac{\beta}{N\alpha}R\right) = S_0. \tag{5}$$

Cho $$t \to \infty$$ và thay $$S_\infty = N - R_\infty$$ vào $$(5)$$:

$$(N - R_\infty)\exp\!\left(\frac{\beta}{N\alpha}R_\infty\right) = S_0. \tag{6}$$

Đặt vế trái là $$F(R_\infty)$$. Dễ kiểm tra $$F$$ là hàm giảm trên $$[0, N]$$ với $$F(0) = N \ge S_0$$ và $$F(N) = 0 \le S_0$$, nên phương trình $$(6)$$ có nghiệm duy nhất $$R_\infty \in [0, N]$$ (tính xấp xỉ bằng phương pháp số).

### Ước lượng đỉnh dịch

Số người mắc bệnh cùng lúc lớn nhất $$I_{\max}$$ cho biết cường độ đỉnh dịch. Đặt $$\rho = \dfrac{\beta}{\alpha}$$. Từ $$(1)$$, $$I$$ giảm khi $$S < \dfrac{N}{\rho}$$ và tăng khi $$S > \dfrac{N}{\rho}$$:
- Nếu $$\rho < 1$$ (hay $$S_0 \le \dfrac{N}{\rho}$$), $$I$$ luôn giảm, dịch không bùng phát và $$I_{\max} = I_0$$.
- Nếu $$\rho > 1$$ và $$S_0 > \dfrac{N}{\rho}$$, $$I$$ tăng cho đến khi $$S = \dfrac{N}{\rho}$$ rồi giảm. Thay $$S = \dfrac{N}{\rho}$$ vào $$(5)$$:

$$\frac{N}{\rho}\exp\!\left(\frac{\rho}{N}R\right) = S_0 \implies R = \frac{N}{\rho}\ln\!\left(\frac{S_0}{N}\rho\right).$$

Sử dụng $$I = N - S - R$$ tại thời điểm đạt đỉnh, ta thu được:

$$I_{\max} = N\left[1 - \frac{1}{\rho} + \frac{1}{\rho}\ln\!\left(\frac{N}{\rho S_0}\right)\right]. \tag{7}$$

### Đôi điều về tỷ số tái tạo cơ bản

Tỷ số $$\rho = \dfrac{\beta}{\alpha}$$ được gọi là **tỷ số tái tạo cơ bản** (còn ký hiệu là $$R_0$$, tiếng Anh: *basic reproduction rate*). Đây là ngưỡng đánh dấu sự "chuyển pha": nếu $$\rho < 1$$ dịch không bùng phát; nếu $$\rho > 1$$ dịch bùng phát.

Trong lịch sử dịch tễ học, bác sĩ người Anh Ronald Ross (Nobel Y học 1902) lần đầu phát hiện khái niệm ngưỡng khi chỉ ra dịch sốt rét không thể xảy ra nếu mật độ muỗi dưới một mức tới hạn. Năm 1927, Kermack và McKendrick đưa ra công thức ngưỡng tới hạn cho mật độ dân số. Đến thập niên 1950, George Macdonald đề xuất thuật ngữ "tốc độ tái tạo cơ bản" trên các tạp chí y khoa, nhưng phải tới thập niên 1970 giới toán học mới biết rộng rãi đóng góp này cùng ký hiệu $$R_0$$ [2].

### Lời kết

Dù đơn giản, mô hình SIR là nền tảng cho các mô hình dịch tễ học hiện đại dùng để thiết kế chiến lược giãn cách, phong tỏa và kế hoạch tiêm vắc-xin trong đại dịch COVID-19, nhắc nhở chúng ta vai trò không thể thiếu của mô hình hóa toán học trước các dịch bệnh trong tương lai.

### Tài liệu
[1] F. Brauer, C. Castillo–Chavez. *Mathematical Models in Population Biology and Epidemiology*, 2nd ed., Springer–Verlag New York, 2012.  
[2] J. A. P. Heesterbeek. *A brief history of $$R_0$$ and a recipe for its calculation*. Acta Biotheoretica, 50: 189–204, 2002.  
[3] I. Z. Kiss, J. C. Miller, P. L. Simon. *Mathematics of Epidemics on Networks: From Exact to Approximate Models*. Springer, 2017.  
[4] W. O. Kermack, A. G. McKendrick. *Contributions to the mathematical theory of epidemics – I*. Proc. Royal Society, 115A: 700–721, 1927.
