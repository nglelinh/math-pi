---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "truyen-dong-cac-dang"
section: "Tìm hiểu khoa học"
title: "Truyền động các đăng"
author: "Lưu Văn Tuấn"
pages: "57–60"
lang: vi
permalink: /pi/tap5-so05/truyen-dong-cac-dang/
---

*PGS. Lưu Văn Tuấn (Bộ môn Ô tô, Đại học Bách khoa Hà Nội).*

*LTS: Bạn đọc yêu toán hẳn đã quá quen thuộc với tên tuổi của Girolamo Cardano, được gắn liền với phép giải phương trình bậc ba. Có một điều ít ai biết, Cardano không chỉ là bậc thầy về toán học trong thế kỷ XVI, ông còn là một nhà bác học đa ngành người Ý, với các đóng góp rộng rãi như một nhà toán học, bác sĩ, nhà sinh vật học, nhà vật lý, nhà hóa học, nhà chiêm tinh, nhà thiên văn học, nhà triết học, nhà văn và tay cờ bạc. Phát minh của ông về cơ chế truyền động vẫn còn được sử dụng rộng rãi ngày nay, mang tên bộ truyền các đăng. Tạp chí Pi trân trọng giới thiệu bài viết của PGS. Lưu Văn Tuấn, trường Đại học Bách khoa Hà Nội về cơ chế truyền động các đăng.*

Trên ô tô sử dụng truyền động cơ khí, có một bộ truyền động mang tên nhà khoa học nổi tiếng người Italia, Gerolamo Cardano, được dùng rộng rãi. Chúng ta vẫn gọi bộ truyền đó là *bộ truyền các đăng*. Truyền động các đăng dùng để truyền chuyển động quay giữa các cụm:

- Giữa các cụm không thẳng hàng;
- Giữa các cụm đặt xa nhau;
- Giữa các cụm có sự chuyển động tương đối với nhau.

Trên ô tô thường gặp các truyền động như các trường hợp nêu trên. Đối với các đăng khác tốc, chúng ta hay gặp nhất là truyền động từ hộp số (hoặc hộp phân phối) đến các cầu chủ động. Hộp số (hoặc hộp phân phối) đặt xa cầu chủ động, hơn nữa khi vận hành hộp số (hoặc hộp phân phối) đặt cố định trên khung xe còn cầu chủ động có chuyển động tương đối so với khung xe. Truyền động từ vành vô lăng đến cơ cấu lái trong một số trường hợp cũng không thể đặt thẳng hàng và do vậy cũng cần truyền động các đăng. Ngoài ra, các truyền động đến các máy công tác như tời, cẩu,... cũng cần đến truyền động các đăng. Dạng truyền động cơ bản được gọi là *truyền động các đăng khác tốc*. Đến thế kỷ XVII, nhà bác học người Anh Robert Hooke phát minh ra cơ chế truyền động đồng tốc bằng cách kết hợp hai truyền động các đăng khác tốc.

### Kết cấu khớp các đăng khác tốc

Khớp các đăng khác tốc có đặc điểm là vận tốc của trục chủ động và bị động không bằng nhau. Trục I là trục chủ động, trục II là trục bị động. Trên trục I có nạng 1 và trên trục II có nạng 2. Nạng 1 và 2 nối với nhau bằng nạng chữ thập 3. Để quay dễ dàng, giữa trục của nạng 3 với lỗ của nạng 1 và 2 có ổ bi kim 4. Khi trục I quay, nạng 1 quay, thông qua nạng chữ thập 3 làm quay nạng 2 và trục II. Trục I và II hợp với nhau một góc $$\alpha$$.

Nhìn vào kết cấu ta thấy khớp các đăng kiểu này có cấu tạo rất đơn giản, dễ chế tạo, chăm sóc bảo quản rất dễ dàng.

### Phương trình chuyển động trong truyền động các đăng

Chữ thập 3 được gắn kết từ hai trục vuông góc nhau mà ta sẽ mô tả bởi hai véc tơ $$\hat{x}_1$$ và $$\hat{x}_2$$ dưới đây. Như vậy hai véc tơ này luôn vuông góc với nhau, đồng thời, chúng chuyển động trên hai mặt phẳng tạo với nhau một góc $$\alpha$$ (là các mặt phẳng tương ứng vuông góc với trục I và II). Ở Hình 5 chúng được mô tả tương ứng với các màu cam và xanh.

![Hình 5. Chuyển động các đăng](/public/pi/tap5-so05/figures/fig14-cardan-vectors.svg)

Khi trục I quay được góc $$\phi_1$$, trục II sẽ quay góc $$\phi_2$$ tương ứng. Ở Hình 5, từ điều kiện các véc tơ $$\hat{x}_1$$ và $$\hat{x}_2$$ luôn vuông góc với nhau trong khi vẫn nằm trong hai mặt phẳng tạo với nhau một góc $$\alpha$$, ta rút ra hệ thức:

$$\tan \phi_1 = \tan \phi_2 \cos \alpha. \tag{1}$$

Trong đó góc $$\phi_1$$ được tính bắt đầu khi nạng 1 nằm trong mặt phẳng thẳng đứng. Các vận tốc góc $$\omega_1, \omega_2$$ của hai trục I và II là đạo hàm theo thời gian của các đại lượng $$\phi_1$$ và $$\phi_2$$. Do đó, đạo hàm biểu thức (1) và biến đổi đi ta thu được hệ thức:

$$\frac{\omega_2}{\omega_1} = \frac{\cos \alpha}{1 - \cos^2 \phi_1 \sin^2 \alpha}. \tag{2}$$

Như vậy ta thấy vận tốc góc của hai trục nói chung không bằng nhau. Nếu trục chủ động quay đều, trục bị động sẽ quay không đều. Trong trường hợp trục quay với vận tốc lớn, mô men quán tính khối lượng trên trục bị động lớn thì trục bị động sẽ chịu tải trọng mô men quán tính lớn. Quan hệ giữa góc quay trục I và trục II được thể hiện trên đồ thị Hình 6.

![Hình 6. Mối quan hệ giữa phi 1 và phi 2](/public/pi/tap5-so05/figures/fig14-phi-graph.svg)

Nhìn trên đồ thị ta thấy sau $$90^\circ$$ hai nạng lại có góc quay bằng nhau. Tức là tại vị trí nạng 1 nằm trong mặt phẳng thẳng đứng và mặt phẳng nằm ngang thì góc quay của hai trục bằng nhau.

### Khớp các đăng kép khác tốc

Như đã nói ở trên nhược điểm của khớp các đăng khác tốc là vận tốc của trục chủ động và bị động không bằng nhau. Để khắc phục nhược điểm này người ta dùng *khớp các đăng kép*, tức là lắp nối tiếp 2 khớp các đăng (sơ đồ Hình 7). Khớp kép này bao gồm 2 khớp các đăng khác tốc $$K_1$$ và $$K_2$$ ghép nối tiếp nhau. Trục I chủ động, trục II bị động và trục III là trục trung gian. Tại khớp $$K_1$$, trục I chủ động, trục III bị động; tại khớp $$K_2$$ trục III chủ động, trục II bị động. Trục I hợp với trục III góc $$\alpha_1$$ và trục III hợp với trục II góc $$\alpha_2$$.

![Hình 7. Sơ đồ khớp các đăng kép](/public/pi/tap5-so05/figures/fig14-double-cardan.svg)

Giả sử 2 nạng trên trục III cùng nằm trên 1 mặt phẳng. Từ biểu thức (1) ta có:

- Tại khớp $$K_1$$ (nạng trên trục I nằm trong mặt phẳng thẳng đứng):

  $$\tan \phi_1 = \tan \phi_3 \cos \alpha_1. \tag{3}$$

- Tại khớp $$K_2$$ (nạng trên trục III nằm trong mặt phẳng ngang):

  $$\tan(\phi_3 + 90^\circ) = \tan(\phi_2 + 90^\circ)\cos \alpha_2 \Rightarrow \tan \phi_3 \cos \alpha_2 = \tan \phi_2. \tag{4}$$

Kết hợp (3) và (4):

$$\tan \phi_2 = \tan \phi_1 \frac{\cos \alpha_2}{\cos \alpha_1}. \tag{5}$$

Từ (5) ta thấy:

$$\text{khi } \lvert \alpha_1 \rvert = \lvert \alpha_2 \rvert \text{ thì } \phi_1 = \phi_2. \tag{6}$$

Như vậy ở khớp các đăng kép, vận tốc trục chủ động và bị động sẽ bằng nhau nếu hai nạng trên trục trung gian cùng nằm trên một mặt phẳng. Chính vì thế trên ô tô khi sử dụng khớp các đăng khác tốc thì phải dùng hai khớp tạo thành khớp các đăng kép như đã nói ở trên (Hình 7).

Chú ý rằng các biểu thức (5), (6) chỉ đúng khi hai nạng trên trục trung gian III nằm trên cùng một mặt phẳng. Nếu hai nạng trên trục trung gian III không nằm trên cùng một mặt phẳng thì biểu thức (5), (6) không đúng nữa, có nghĩa là khi đó $$\phi_1 \ne \phi_2$$.

Trên thực tế, trục trung gian III không phải là 1 trục liền mà là 2 nửa trục lắp với nhau bằng then hoa (để thay đổi được chiều dài khi cầu chủ động dao động). Khi chế tạo người ta đã đánh dấu, khi lắp ráp chỉ cần lắp đúng dấu là được.

Điều gì sẽ xảy ra khi ta lắp không đúng dấu? Giả sử lắp lệch đi một then, tương ứng với góc $$\Psi$$. Như vậy 2 nạng trên trục III không nằm trong một mặt phẳng mà lệch một góc $$\Psi$$, tương ứng với $$\Psi$$ là $$\xi$$ trên trục II. Ta có:

$$\tan(90^\circ + \Psi) = \tan(90^\circ + \xi) \cos \alpha_2 \Rightarrow \tan \Psi \cos \alpha_2 = \tan \xi. \tag{7}$$

Kết hợp với biểu thức (5), ta đi đến:

$$\tan \phi_2 = \frac{\tan \phi_1 \cos \phi_2 (1 + \tan^2 \Psi)}{\cos \alpha_1 - \tan \phi_1 \tan \Psi} + \cos^2 \alpha_2 \tan \Psi (\tan \phi_1 + \tan \Psi \cos \alpha_1). \tag{8}$$

Từ biểu thức (8) có thể xây dựng mối quan hệ giữa góc quay $$\phi_1$$ trục I và góc quay $$\phi_2$$ của trục II với các góc lệch $$\Psi$$ khác nhau bằng đồ thị như sau (Hình 9).

![Hình 9. Đồ thị ảnh hưởng của góc lệch Psi](/public/pi/tap5-so05/figures/fig14-psi-graph.svg)

Từ biểu thức (8) và đồ thị ở Hình 9 ta thấy nếu khi có góc lệch $$\Psi$$, tức ta đã lắp không đúng dấu then hoa trên trục trung gian III thì nếu trục I quay đều, trục II sẽ quay không đều. Trục II quay có gia tốc mà gia tốc này sẽ đổi dấu theo chu kỳ dẫn đến phát sinh mô men quán tính cũng đổi dấu theo chu kỳ. Đã có trường hợp có tiếng kêu "lách cách" ở truyền lực chính mà nguyên nhân là do lắp lệch dấu then hoa trên trục trung gian. Điều này được giải thích là cặp bánh răng côn truyền lực chính bị mòn, có khe hở giữa các răng ăn khớp; do lắp lệch dấu then hoa trên trục các đăng nên phát sinh lực quán tính đổi dấu của bánh răng chủ động truyền lực chính và gây nên tiếng kêu.
