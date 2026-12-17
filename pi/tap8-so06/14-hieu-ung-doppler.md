---
layout: pi_article
issue_slug: "tap8-so06"
section: "Tìm hiểu Khoa học"
title: "Hiệu ứng Doppler"
author: "Nguyễn Hoàng Vũ"
pages: "53–59"
lang: vi
permalink: /pi/tap8-so06/hieu-ung-doppler/
---

*Nguyễn Hoàng Vũ (Hà Nội).*

Hiệu ứng Doppler xuất hiện trong nhiều hiện tượng tự nhiên và đời sống nhưng thường chỉ được các tài liệu nhắc đến tương đối sơ lược. Trong bài viết này, chúng ta hãy cùng tìm hiểu đôi nét về quá trình khám phá cũng như một số ứng dụng liên quan đến hiện tượng này.

## 1. Christian Doppler

Christian Andreas Doppler (1803–1853) sinh ngày 29 tháng 11 năm 1803 tại Salzburg, Áo. Ông theo học toán học và cơ học tại Viện Polytechnique ở Wien và trở thành giáo sư toán tại Prague vào năm 1841.

Năm 1842, ông công bố bài báo đề xuất rằng chuyển động của nguồn sáng và người quan sát có thể làm thay đổi tần số sóng ánh sáng quan sát được. Năm 1845, Buys Ballot — với mục đích ban đầu là phản bác Doppler — đã thực hiện *"thí nghiệm nhà ga tàu hỏa"* nổi tiếng tại Utrecht (Hà Lan): một đoàn tàu chở các nhạc công thổi kèn trumpet chạy qua lại trước các nhạc công nghe dưới sân ga. Kết quả khẳng định âm thanh cao hơn khi tàu lại gần và thấp hơn khi tàu ra xa — trở thành bằng chứng thực nghiệm đầu tiên xác nhận hiệu ứng Doppler cho sóng âm.

Sáu năm sau Doppler, nhà vật lý người Pháp Hippolyte Fizeau cũng phát hiện độc lập hiệu ứng này cho sóng điện từ (nên đôi khi còn gọi là hiệu ứng Fizeau–Doppler).

## 2. Thiết lập công thức hiệu ứng Doppler cho sóng âm

Xét nguồn âm cố định phát tần số $$f$$ (chu kỳ $$T = \frac{1}{f}$$) trong không khí với vận tốc truyền âm $$v$$. Khoảng cách giữa hai mặt sóng liên tiếp bằng bước sóng $$\lambda = \frac{v}{f} = vT$$.

- **Nguồn âm chuyển động ra xa** người quan sát với vận tốc $$v_s$$: sau mỗi chu kỳ $$T$$, khoảng cách giữa hai mặt sóng liên tiếp tăng lên thành $$\lambda' = \lambda + v_s T = \frac{v + v_s}{f}$$. Tần số người quan sát nghe được giảm xuống:

$$f' = \frac{v}{\lambda'} = f\left(\frac{v}{v + v_s}\right).$$

- **Nguồn âm chuyển động lại gần** người quan sát với vận tốc $$v_s$$: bước sóng bị nén còn $$\lambda' = \lambda - v_s T$$, tần số nghe được tăng lên:

$$f' = f\left(\frac{v}{v - v_s}\right).$$

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig16-doppler-waves.svg" alt="So sánh mặt sóng của nguồn âm đứng yên và nguồn âm chuyển động" loading="lazy"/>
  <figcaption>Mặt sóng âm khi nguồn đứng yên (trái) và khi nguồn chuyển động sang phải với vận tốc \(v_s\) (phải).</figcaption>
</figure>

- **Nguồn đứng yên, người quan sát chuyển động** lại gần nguồn với vận tốc $$v_o$$: thời gian giữa hai mặt sóng liên tiếp đến tai là $$T' = \frac{\lambda}{v + v_o} = \frac{vT}{v + v_o}$$, nên tần số nghe được là $$f' = f\left(\frac{v + v_o}{v}\right)$$. Khi đi ra xa nguồn, $$f' = f\left(\frac{v - v_o}{v}\right)$$.

- **Công thức tổng quát** khi cả nguồn và người quan sát chuyển động dọc theo đường nối giữa chúng:

$$f' = f\left(\frac{v + v_o}{v + v_s}\right),$$

với quy ước $$v_o > 0$$ khi người quan sát chuyển động hướng về nguồn và $$v_s > 0$$ khi nguồn chuyển động ra xa người quan sát. *(Với sóng điện từ và ánh sáng, công thức chính xác đòi hỏi thuyết tương đối hẹp của Einstein.)*

## 3. Hiệu ứng Doppler trong tự nhiên và đời sống

### 3.1. Định vị bằng sóng âm ở động vật

Nhiều loài dơi (như dơi móng ngựa) phát ra sóng âm đơn tần và cảm nhận độ dịch chuyển tần số do hiệu ứng Doppler để xác định chính xác tốc độ chuyển động của con mồi trong không gian mở.

### 3.2. Ứng dụng với sóng âm

- **Sonar và hàng hải:** xác định vận tốc tàu ngầm và vật thể chuyển động dưới nước.
- **Siêu âm Doppler trong y học:** đo vận tốc dòng máu chảy trong mạch máu và buồng tim một cách không xâm lấn, hỗ trợ chẩn đoán tim mạch.

### 3.3. Ứng dụng với sóng điện từ

- **Thiên văn học:** độ dịch chuyển đỏ/xanh của quang phổ chứng minh các thiên hà đang lùi xa nhau và vũ trụ đang giãn nở. Hiệu ứng Doppler còn giúp phát hiện hơn $$4\,000$$ ngoại hành tinh nhờ dao động nhỏ của ngôi sao mẹ.
- **Radar thời tiết và hàng không:** đo vận tốc gió, cấu trúc bão và phát hiện thời tiết xấu phía trước máy bay.
- **Đo nhiệt độ plasma** trong thí nghiệm phản ứng nhiệt hạch thông qua độ mở rộng phổ Doppler.
- **Súng bắn tốc độ giao thông:** phát sóng radio và đo độ lệch tần số $$\Delta f$$ của sóng phản xạ; vận tốc xe được tính bởi:

$$v = \frac{\Delta f}{f} \cdot \frac{c}{2},$$

trong đó $$c$$ là vận tốc ánh sáng và hệ số $$2$$ xuất hiện do tần số bị dịch chuyển hai lần (từ nguồn tới xe và từ xe phản xạ về máy thu).

## 4. Nhanh hơn vận tốc âm thanh

Khi máy bay bay chậm hơn tốc độ âm thanh ($$v < c$$), các mặt sóng âm lan truyền đi trước máy bay. Tại tốc độ **Mach 1** ($$v = c$$), các mặt sóng chồng khít ngay tại mũi máy bay. Khi bay siêu thanh ($$v > c$$), mũi máy bay vượt trước sóng âm, tạo thành **sóng xung kích dạng mặt nón** gây tiếng nổ siêu thanh khi chạm mặt đất.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig17-mach-cone.svg" alt="Mặt sóng âm trong ba chế độ cận âm, Mach 1 và siêu thanh" loading="lazy"/>
  <figcaption>Ba chế độ chuyển động của nguồn âm: cận âm (\(v < c\)), Mach 1 (\(v = c\)) và siêu thanh (\(v > c\)).</figcaption>
</figure>

Số Mach $$M = \frac{v}{c}$$ (đặt theo nhà vật lý Ernst Mach) liên hệ với nửa góc ở đỉnh $$\alpha$$ của mặt nón sóng xung kích qua công thức:

$$\sin\alpha = \frac{1}{M}.$$

Hiện tượng tương tự với ánh sáng là **bức xạ Cherenkov** (phát hiện năm 1934): khi các hạt mang điện năng lượng cao di chuyển trong nước nhanh hơn vận tốc ánh sáng *trong nước*, chúng tạo ra mặt nón ánh sáng màu xanh lam đặc trưng thường thấy trong các lò phản ứng hạt nhân.

## 5. Lời kết

Năm 1850, Doppler trở thành giám đốc đầu tiên của Viện Vật lý Wien và qua đời năm 1853. Hiệu ứng mang tên ông đã trở thành một trong những công cụ vật lý quan trọng bậc nhất từ y học, khí tượng cho đến thiên văn học hiện đại.

## Tài liệu tham khảo

1. Coman, I. *Christian Andreas Doppler: The Man and His Legacy*. European Journal of Echocardiography, 6(1), 7–10 (2005).
2. Eden, A. *The Search for Christian Doppler*. Springer (2012).
3. Toman, K. *Christian Doppler and the Doppler Effect*. Eos, 65(48), 1193 (1984).
4. White, D. N. *Johann Christian Doppler and His Effect — a Brief History*. Ultrasound in Medicine & Biology, 8(6), 583–591 (1982).
