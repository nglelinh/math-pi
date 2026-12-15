---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "khu-rung-chua-duoc-bao-nhieu-co2"
section: "Toán học và Cuộc sống"
title: "Khu rừng chứa được bao nhiêu CO₂? Định luật Kleiber và hình học fractal"
author: "Nguyễn Hoàng Vũ"
pages: "2–8"
lang: vi
permalink: /pi/tap6-so06/khu-rung-chua-duoc-bao-nhieu-co2/
---

*Nguyễn Hoàng Vũ*[^1]

Việc đánh giá lượng khí nhà kính mà một khu rừng có thể hấp thụ có vai trò quan trọng trong các mô hình khí hậu, quy hoạch và quản lý lâm nghiệp cũng như hoạt động trao đổi định mức khí thải giữa các quốc gia. Trong bài viết này, chúng ta hãy tìm hiểu xem bài toán này có liên quan thế nào đến một lĩnh vực của toán học: hình học fractal.

### 1. Định luật Kleiber

Năm 1789, Antoine Lavoisier, cha đẻ của hóa học hiện đại, đã tiến hành các thí nghiệm về quá trình hô hấp ở người. Những thí nghiệm này đã đưa đến một kết luận: quá trình hô hấp ở người cũng lấy ô-xy khỏi không khí giống như khi ta đốt cháy ngọn nến. Lavoisier đã đưa ra nhận định rằng sự chuyển hóa ở người là một quá trình nội tại đốt các khí cần thiết cho sự sống và thải ra các khí khác. Nghiên cứu này của ông đánh dấu sự ra đời lĩnh vực nghiên cứu về sự chuyển hóa của sinh vật.

Gần một thế kỷ sau đó, năm 1883, nhà sinh vật học Max Rubner (1854 – 1932) tiến hành các thí nghiệm về mối liên hệ giữa tốc độ chuyển hóa và khối lượng cơ thể ở loài chó. Rubner cũng đưa ra một mô hình theo đó tốc độ chuyển hóa của các sinh vật sẽ tỷ lệ với $$M^{\frac{2}{3}}$$ với $$M$$ là khối lượng của sinh vật. Lập luận của Rubner dựa trên hình học và mô hình về sự truyền nhiệt của Fourier. Để cho đơn giản, ta giả sử sinh vật có dạng hình cầu. Khi đó diện tích bề mặt da của sinh vật sẽ tỷ lệ với thể tích theo dạng: $$A \sim V^{\frac{2}{3}}$$. Mà nhiệt lượng tỏa ra tỷ lệ với diện tích bề mặt tiếp xúc còn khối lượng tỷ lệ với thể tích nên ta có: $$B \sim M^{\frac{2}{3}}$$ với $$B$$ là tốc độ chuyển hóa còn $$M$$ là khối lượng của sinh vật.

Đến năm 1932, dựa trên số liệu thí nghiệm từ nhiều loài sinh vật khác nhau, nhà sinh vật học người Thụy Sĩ, Max Kleiber đã đưa ra công thức tỷ lệ khác dưới dạng:

$$B = B_0 M^{\frac{3}{4}}$$

với $$B$$ là giá trị trung bình của năng lượng được sử dụng bởi sinh vật để thực hiện các chức năng cơ bản của cơ thể ở trạng thái nghỉ trong một đơn vị thời gian còn $$B_0$$ là một hằng số. Công thức này được biết đến với tên định luật Kleiber. Việc lý giải sự xuất hiện của số mũ $$\frac{3}{4}$$ trong công thức của Kleiber vẫn luôn là một đề tài nóng bỏng cho đến ngày nay. Chúng ta hãy cùng tìm hiểu một mô hình toán học cho điều này trong phần tiếp theo.

### 2. Hình học fractal và mô hình WBE

Năm 1997, ba nhà khoa học Geoffrey West, James Brown và Brian Enquist đã đề xuất mô hình giải thích định luật Kleiber với các giả thuyết như sau (West, Brown, & Enquist, 1997):

- Chất dinh dưỡng được phân phối trong cơ thể động vật theo một mạng lưới gồm nhiều tầng có phân nhánh (mạch máu ở động vật, mạch vận chuyển nhựa cây ở thực vật).
- Các nhánh ở tầng cuối cùng, gọi là các mao mạch, có kích thước không phụ thuộc vào khối lượng cơ thể.
- Chọn lọc tự nhiên hướng đến một mạng truyền dẫn tối ưu với cực tiểu về năng lượng.

Mô hình này còn được gọi là mô hình WBE theo tên của ba tác giả.

> Một mạng phân nhánh dạng này còn được gọi là một cấu trúc fractal, những hình có đặc tính tự đồng dạng giữa các cấp độ. Với những độc giả muốn tìm hiểu sâu hơn, Pi đã có một số bài giới thiệu về fractal trong các số đầu năm 2018.

Mạng truyền dẫn dạng fractal trong mô hình WBE được minh họa trong Hình 2. Từ một nhánh chính ban đầu, mạng tiến hành phân nhánh theo từng tầng. Ở mỗi tầng, mỗi một nhánh lại tách thành $$n$$ nhánh ở tầng tiếp theo (với $$n$$ cố định), theo quan hệ dạng cấp số nhân. Đây cũng là đặc tính tự đồng dạng của mạng này.

![Hình 2. Mạng truyền dẫn dinh dưỡng có phân nhánh](/public/pi/tap6-so06/figures/fig01-wbe-phan-nhanh.svg)

*Hình 2. Mạng truyền dẫn dinh dưỡng có phân nhánh.*

Sử dụng một số công thức vật lý cùng các biến đổi toán học không quá phức tạp (chi tiết trong phần phụ lục), mô hình WBE cho ta một quan hệ:

$$B \propto M^{\frac{3}{4}}$$

với ký hiệu $$\propto$$ biểu diễn quan hệ "tỷ lệ thuận với". Kết quả này giống với công thức của định luật Kleiber.

Mô hình WBE còn khẳng định tính phổ quát của nó bằng cách liên hệ định luật Kleiber với các quan hệ tỷ lệ khác trong cơ thể sinh vật. Do bản thân khối lượng tỷ lệ thuận với thể tích và do đó phụ thuộc vào $$3$$ chiều không gian nên từ mô hình WBE, nhiều đặc điểm khác trong cơ thể cũng tỷ lệ thuận theo hàm số mũ của khối lượng với các số mũ có liên quan đến $$\frac{1}{4}$$. Một số giá trị cho các số mũ này cùng kết quả thực nghiệm được biểu diễn trong Bảng 1 (Ribeiro & William, 2022). Phần lớn các giá trị thực nghiệm đều gần với kết quả được dự đoán nhờ mô hình WBE.

| Hệ cơ quan | Đại lượng | $$\alpha$$ (Mô hình WBE) | $$\alpha$$ (Thực nghiệm) |
| :--- | :--- | :--- | :--- |
| Hệ tuần hoàn | Bán kính động mạch chủ | $$3/8 = 0{,}375$$ | $$0{,}36$$ |
| Hệ tuần hoàn | Áp suất động mạch chủ | $$0$$ | $$0{,}032$$ |
| Hệ tuần hoàn | Vận tốc chảy của máu trong động mạch chủ | $$0$$ | $$0{,}07$$ |
| Hệ tuần hoàn | Tổng lượng máu trong cơ thể | $$1$$ | $$1{,}00$$ |
| Hệ tuần hoàn | Thời gian tuần hoàn của máu | $$1/4 = 0{,}25$$ | $$0{,}25$$ |
| Hệ tuần hoàn | Nhịp tim | $$-1/4 = -0{,}25$$ | $$-0{,}25$$ |
| Hệ tuần hoàn | Mật độ mao mạch | $$-1/12 = -0{,}083$$ | $$-0{,}095$$ |
| Hệ hô hấp | Thể tích phổi | $$1$$ | $$1{,}05$$ |
| Hệ hô hấp | Tốc độ hô hấp | $$-1/4 = -0{,}25$$ | $$-0{,}26$$ |
| Hệ hô hấp | Thể tích dòng khí vào phổi | $$3/4 = 0{,}75$$ | $$0{,}80$$ |
| Hệ hô hấp | Áp suất buồng phổi | $$0$$ | $$0{,}004$$ |
| Hệ hô hấp | Đường kính khí quản | $$3/8 = 0{,}375$$ | $$0{,}39$$ |
| Hệ hô hấp | Vận tốc khí trong khí quản | $$0$$ | $$0{,}02$$ |
| Hệ hô hấp | Đường kính phế nang | $$1/12 = 0{,}083$$ | $$0{,}13$$ |
| Hệ hô hấp | Diện tích bề mặt phổi | $$11/12 = 0{,}92$$ | $$0{,}95$$ |
| Hệ hô hấp | Tổng kháng lực đường thở | $$-3/4 = -0{,}75$$ | $$-0{,}70$$ |
| Hệ hô hấp | Tốc độ tiêu thụ ô-xi | $$3/4 = 0{,}75$$ | $$0{,}76$$ |

*Bảng 1. Số mũ $$\alpha$$ của liên hệ phụ thuộc giữa các đại lượng trong cơ thể và khối lượng (dạng $$X \propto M^{\alpha}$$).*

Mô hình WBE còn cho ta thấy một nhận định sâu sắc hơn: cấu trúc mạng phân phối dạng fractal giống với chiều thứ $$4$$ của sinh vật sống. Các cấu trúc này có mặt ở nhiều bộ phận cơ thể sinh vật: bề mặt lá cây và lục lạp ở thực vật, mang (cá), phổi, ruột, thận, hệ thống mạch máu và hô hấp ở động vật. Quá trình chọn lọc tự nhiên với những ràng buộc về hình học và năng lượng đã đưa đến dạng cấu trúc tối ưu này ở nhiều loài sinh vật khác nhau. Trong khi bản thân cơ thể sống tồn tại trong không gian ba chiều, các hoạt động sinh lý diễn ra như một quá trình bốn chiều (West, Brown & Enquist, 1999)! Điều này giải thích về mặt bản chất cho hệ số $$\frac{3}{4}$$ của ta.

### 3. Mô hình về cấu trúc rừng cây

Mô hình WBE ở phần trước có thể được sử dụng để cho ta một mối quan hệ giữa đường kính thân chính của cây và khối lượng của nó (West, Brown, & Enquist, 1999). Quan hệ tỷ lệ này có dạng (chứng minh được trình bày ở phần phụ lục):

$$M = c_1 D^{\frac{8}{3}}$$

với $$c_1$$ là một hằng số có thể thu được từ đo đạc thực nghiệm.

Biểu thức trên cho phép ta xác định khối lượng của một cây sau khi đo bán kính của nó. Vậy với cả rừng cây thì sao? Ta có cần đo bán kính của tất cả các cây trong rừng không? Dữ liệu thực nghiệm cho thấy mật độ phân bố cây tỷ lệ nghịch với bình phương đường kính:

$$f(D) = \frac{c_2}{D^2}$$

với $$f(D)$$ là số lượng cây có đường kính là $$D$$ trên một đơn vị diện tích. Theo (West, Enquist & Brown, 2009), đây là do các cây có đường kính khác nhau sẽ chiếm các độ cao khác nhau trong tán rừng (do có chiều cao khác nhau) nhưng tổng diện tích lá cây ở mỗi tầng là bảo toàn.

Phân bố số lượng theo bán kính như trên có thể được xác định bằng cách khảo sát số lượng các cây có đường kính trong một khoảng nhất định để tính giá trị của $$c_2$$. Một điều đáng chú ý khác là phân bố số lượng cây theo đường kính thân này cũng giống với phân bố của số lượng các nhánh theo bán kính trong mạng fractal ở phần 2 của ta. Nói cách khác, phân bố của các cây trong cả khu rừng cũng giống với phân bố của các nhánh cây trong một cây. Do đó, về mặt toán học, ta có thể mô hình hóa cả khu rừng như một mạng duy nhất gồm các nhánh với đường kính và độ dài khác nhau! Tổng khối lượng gỗ trong rừng có thể được tính theo công thức:

$$M_0 = \int_0^{D_m} f \cdot M \, dD = \int_0^{D_m} \frac{c_2}{D^2} \cdot c_1 D^{\frac{8}{3}} \, dD = \frac{3}{5} c_1 c_2 D_m^{\frac{5}{3}}$$

với $$D_m$$ là đường kính của cây lớn nhất trong khu rừng.

Theo mô hình trên, ta không cần đo đường kính của những cây nhỏ (số lượng rất nhiều) mà chỉ cần đo đường kính những cây đủ lớn để xác định $$c_2$$. Việc tính được khối lượng gỗ trong rừng cũng giúp ta tính được lượng $$\text{CO}_2$$ mà khu rừng đã hấp thu được từ khí quyển.

Mô hình WBE cũng giúp ta có thêm một số công thức để mô tả cấu trúc của rừng cây theo khoảng cách giữa các cây với nhau. Phân bố $$f(D)$$ cho ta thấy khoảng cách giữa hai cây có cùng đường kính tuân theo tỷ lệ sau:

$$d \propto \left(\frac{1}{f}\right)^{\frac{1}{2}} \propto D.$$

Quan hệ này cho thấy, khi đường kính thân tăng lên thì khoảng cách giữa các cây cùng đường kính cũng sẽ tăng một cách tuyến tính:

$$d = a_1 D.$$

Ta cũng có thể thu được biểu thức cho khoảng cách giữa hai tán cây. Giả sử đường kính tán cây $$D_c$$ tăng tuyến tính theo chiều cao $$h$$ của cây. Ta có $$M \propto D^{\frac{8}{3}}$$. Mặt khác $$M \propto D^2 \cdot h$$ nên $$h \propto D^{\frac{2}{3}}$$ hay $$D_c \propto D^{\frac{2}{3}}$$. Khoảng cách giữa tán của hai cây cùng đường kính sẽ có dạng:

$$\Delta d = d - D_c = a_1 D - (a_2 D)^{\frac{2}{3}}$$

với $$a_1, a_2$$ là các hằng số. Biểu thức này cho thấy tán của các cây có độ cao thấp hơn sẽ lấn vào nhau cho đến giá trị của $$D$$ mà $$\Delta d = 0$$. Với những cây có đường kính lớn hơn thì tán của chúng sẽ càng ngày càng cách xa nhau. Thống kê từ một khu rừng ở Costa Rica cho các giá trị $$a_1 = 70\text{ cm}^{\frac{1}{3}}$$ và $$a_2 = 95\text{ cm}^{\frac{1}{3}}$$ do đó các cây có đường kính lớn hơn $$30\text{ cm}$$ và độ cao trên $$20\text{ m}$$ sẽ có tán cây không chồng lấn nhau, tương đối khớp vào đo đạc trong thực tế (West, Enquist & Brown, 2009).

Mô hình lý thuyết dựa trên mô hình WBE trên đây khi áp dụng vào thực tế cũng cần phải có một số điều chỉnh. Do những cây cổ thụ thường có một giới hạn về chiều cao, khi đến độ tuổi nhất định, chúng chỉ tăng đường kính mà không tăng chiều cao nữa nên công thức tăng trưởng khối lượng dựa trên hình học fractal không còn đúng với những cây này. Với những cây mới nảy mầm hoặc cây non, tốc độ chuyển hóa và tăng trưởng của chúng cũng khác với định luật Kleiber (nguyên nhân của việc này cũng là một chủ đề được quan tâm trong các nghiên cứu về sinh trưởng của thực vật). Mặt khác, phân phối số lượng cây tỷ lệ nghịch với bình phương đường kính thể hiện sự giảm số lượng theo tuổi do cạnh tranh giữa các cây với nhau nhưng với các cây cổ thụ đường kính lớn, số lượng cây ở nhóm này ít hơn dự đoán từ công thức do các cây tuổi cao gặp nhiều vấn đề hơn về sâu bệnh, giông bão, ... Ngoài ra, nhiều yếu tố môi trường khác cũng cần được tính đến, chúng thường được đưa vào các mô hình khác nhau thông qua kết quả thống kê từ thực nghiệm. Việc hoàn thiện các mô hình về đặc điểm sinh thái của rừng là một lĩnh vực vẫn đang được tiến hành với nhiều ứng dụng trong sinh học, lâm nghiệp, mô phỏng khí hậu, ...

![Hình 3. Minh họa về quan hệ giữa tán cây của các tầng trong rừng](/public/pi/tap6-so06/figures/fig02-tan-cay-trong-rung.svg)

*Hình 3. Minh họa về quan hệ giữa tán cây của các tầng trong rừng (West, Enquist & Brown, 2009). Sau một độ cao nhất định, các tán cây sẽ tách biệt ra.*

### 4. Kết luận

Toán học đóng một vai trò quan trọng trong việc nghiên cứu về các quy luật của tự nhiên, đặc biệt là những hiện tượng phức tạp của các cơ thể sống. Thông qua đó, con người không những hiểu sâu hơn về mặt bản chất mà còn có thể ứng dụng vào giải các bài toán trong thực tiễn. Các bài toán về sự phát triển của sinh vật còn rất nhiều vấn đề thú vị mà Pi sẽ giới thiệu với độc giả trong các số sau này.

### Phụ lục: Các chứng minh trong mô hình WBE

Ta hãy đánh số các tầng trong mạng của ta theo thứ tự, $$0, 1, 2, \dots, K$$. Khi đó, mạng của ta sẽ có $$K + 1$$ tầng. Giả sử mỗi nhánh ở một tầng sẽ có $$n$$ nhánh con ở tầng kế tiếp. Gọi $$N_k$$ là số nhánh ở tầng thứ $$k$$. Ta có công thức truy hồi:

$$N_{k+1} = n N_k.$$

Đây là một cấp số nhân. Với $$N_0 = 1$$ (khởi đầu từ một nhánh ở tầng số $$0$$), ta có:

$$N_k = n^k.$$

Ở tầng cuối cùng:

$$N_c = N_K = n^K.$$

Coi mỗi nhánh của mạng là một hình trụ. Nhánh ở tầng thứ $$k$$ sẽ có độ dài $$l_k$$ và bán kính đáy $$r_k$$. Giả sử rằng mỗi nhánh ở tầng tiếp theo ngắn hơn và nhỏ hơn nhánh sinh ra nó theo quan hệ dạng cấp số nhân:

$$l_{k+1} = \gamma l_k \quad \text{và} \quad r_{k+1} = \eta r_k$$

với $$\gamma$$ và $$\eta$$ không đổi trong toàn mạng và đều nhỏ hơn $$1$$.

Gọi $$V_k$$ là thể tích của mỗi nhánh ở tầng thứ $$k$$. Tổng khối lượng máu/nhựa cây của sinh vật có thể tính theo công thức:

$$V_b = \sum_{k=0}^K N_k V_k = \pi \sum_{k=0}^K n^k r_k^2 l_k.$$

Gọi $$r_c, l_c$$ là bán kính và độ dài của nhánh ở tầng cuối cùng. Nhánh ở tầng này sẽ có thể tích $$V_c = \pi r_c^2 l_c$$. Theo giả thuyết đã nêu của mô hình, $$r_c, l_c, V_c$$ không phụ thuộc vào khối lượng của sinh vật. Viết lại các công thức theo các đại lượng này, ta có:

$$r_k = \eta^{-(K-k)} r_c, \qquad l_k = \gamma^{-(K-k)} l_c,$$

$$V_b = V_c \left(\eta^{-2K} \gamma^{-K}\right) \sum_{k=0}^K n^k \eta^{2k} \gamma^k.$$

Sử dụng công thức tính tổng cấp số nhân:

$$V_b = V_c \left(\gamma \eta^2\right)^{-K} \left[\frac{1 - \left(n \eta^2 \gamma\right)^{K+1}}{1 - n \eta^2 \gamma}\right].$$

Do $$V_c$$ không phụ thuộc vào khối lượng của sinh vật, $$n, \eta, \gamma$$ là các hằng số, ta có công thức tỷ lệ:

$$V_b \propto \left(\gamma \eta^2\right)^{-K} \left[1 - \left(n \eta^2 \gamma\right)^{K+1}\right].$$

Ký hiệu $$\propto$$ có nghĩa là "tỷ lệ thuận với". Với giá trị $$K \gg 1$$, trong trường hợp $$n \eta^2 \gamma < 1$$, ta có:

$$V_b \propto \left(\gamma \eta^2\right)^{-K}. \qquad (1)$$

Mặt khác, gọi $$\dot{Q}_k$$ là lượng máu/nhựa cây ở trong một nhánh ở tầng thứ $$k$$, $$u_k$$ là vận tốc chảy của máu ở nhánh này (coi $$u_k$$ là không đổi trong một tầng). Lưu lượng máu/nhựa cây chảy trong nhánh ở tầng thứ $$k$$ trong một đơn vị thời gian là:

$$\dot{Q}_k = \left(\pi r_k^2\right) u_k.$$

Do lượng chất lỏng bảo toàn trong quá trình chảy nên:

$$\dot{Q}_0 = N_k \dot{Q}_k = N_c \dot{Q}_c = N_c \pi r_c^2 u_c.$$

Với $$\dot{Q}_0$$ là lượng chất lỏng đi vào mạng ở tầng thứ $$0$$ trong một đơn vị thời gian còn $$u_c$$ là vận tốc của chất lỏng ở tầng cuối cùng. Với giả thuyết $$r_c$$ và $$u_c$$ là bất biến đối với khối lượng của sinh vật, ta được:

$$\dot{Q}_0 \propto N_c.$$

Đồng thời, coi tốc độ chuyển hóa năng lượng trong cơ thể tỷ lệ với $$\dot{Q}_0$$, ta được:

$$B \propto N_c \quad \text{hay} \quad B \propto n^K.$$

Việc truyền dẫn với cực tiểu về năng lượng cho ta quan hệ $$V_b \propto M$$ (xem thêm chi tiết trong (West, Brown & Enquist, 1997)). Đo đạc từ thực tế cũng khẳng định điều này.

Giả sử $$B \propto M^\beta$$. Kết hợp với $$(1)$$, ta được:

$$n^K \propto \left(\gamma \eta^2\right)^{-\beta K}.$$

Lấy logarithm hai vế:

$$K \ln n = (-\beta K) \ln\left(\gamma \eta^2\right)$$

hay:

$$\beta = -\frac{\ln n}{\ln\left(\gamma \eta^2\right)}. \qquad (2)$$

Mặt khác, việc rẽ nhánh được tiến hành sao cho tầng cuối cùng với các mao mạch có thể phục vụ toàn bộ cơ thể. Do $$r_k \ll l_k$$ và số lượng nhánh $$N$$ trong cơ thể là lớn, tổng thể tích mà mạng phục vụ được, tính theo tầng thứ $$k$$ có thể được tính sử dụng tổng thể tích các hình cầu có đường kính $$l_k$$: $$\frac{4}{3}\pi \left(\frac{l_k}{2}\right)^3 N_k$$. Với điều kiện giá trị này giống nhau giữa các tầng ta chọn khi tính, ta có:

$$\frac{4}{3}\pi \left(\frac{l_k}{2}\right)^3 N_k \approx \frac{4}{3}\pi \left(\frac{l_{k+1}}{2}\right)^3 N_{k+1}.$$

Do đó:

$$\gamma \approx n^{-\frac{1}{3}}. \qquad (3)$$

Giả sử tốc độ dòng chảy là không đổi trong toàn mạng lưới. Khi đó, tổng diện tích thiết diện của các nhánh trong một tầng là không đổi. Ta có:

$$N_k \pi r_k^2 = N_{k+1} \pi r_{k+1}^2$$

hay

$$\eta^2 = \frac{1}{n}. \qquad (4)$$

> Một điều đáng chú ý là trước đây rất lâu, Leonardo da Vinci đã nhận định rằng: để vẽ chính xác một cái cây, cần vẽ sao cho tổng diện tích thiết diện của các nhánh con cần phải bằng diện tích thiết diện của nhánh mẹ sinh ra chúng. Sau $$500$$ năm, trí tuệ tuyệt vời của nhà bác học thiên tài vẫn là nguồn cảm hứng cho các nghiên cứu khoa học về thế giới tự nhiên.

Thay $$(3)$$ và $$(4)$$ vào $$(2)$$, ta được:

$$\beta = \frac{3}{4},$$

giống với định luật Kleiber.

Cần chú ý rằng giả sử về tốc độ dòng chảy không đổi là phù hợp với mô hình vận chuyển chất dinh dưỡng ở thực vật. Ở một số động vật, tổng diện tích thiết diện không bảo toàn và quá trình chảy của chất lỏng diễn ra theo xung nhịp (nhịp tim hay nhịp hô hấp). Sử dụng các công thức phức tạp hơn về dòng chảy dạng này, người ta cũng được kết quả cuối là $$\frac{3}{4}$$ như với trường hợp ở thực vật (chi tiết trong (West, Brown & Enquist, 1997)).

Áp dụng cho một cái cây, từ phần trên, ta có: $$r_c = \eta^K r_0$$ hay $$r_0 = r_c \eta^{-K}$$. Mà $$\eta = n^{-\frac{1}{2}}$$ nên $$r_0 \propto n^{\frac{K}{2}}$$. Mặt khác, do $$n^K \propto B \propto M^{\frac{3}{4}}$$ nên $$r_0 \propto M^{\frac{3}{8}}$$ hay $$M \propto r_0^{\frac{8}{3}}$$.

Gọi $$D$$ là đường kính thân chính của cây. Giả sử rằng nó tỷ lệ với $$r_0$$ (bán kính của nhánh dẫn nhựa cây chính). Ta có thể viết quan hệ tỷ lệ thành dạng:

$$M = c_1 D^{\frac{8}{3}}.$$

Với công thức này, ta có thể xác định khối lượng gỗ của một cây chỉ bằng đường kính thân chính của nó.

### Tài liệu tham khảo

1. Eloy, C. (2011). Leonardo's Rule, Self-Similarity and Wind-Induced Stresses in Trees. *Physical Review Letters*, 107, December.
2. Ribeiro, F. L., & William, R. L. (2022). A gentle introduction to scaling relations in biological systems. *Revista Brasileira de Ensino de Física*, 44.
3. West, G. B., Brown, J. H., & Enquist, B. J. (1997, April). A General Model for the Origin of Allometric Scaling Laws in Biology. *Science*, 276.
4. West, G. B., Brown, J. H., & Enquist, B. J. (1999, August). A general model for the structure and allometry of plant vascular systems. *Nature*, 400.
5. West, G. B., Brown, J. H., & Enquist, B. J. (1999, June). The Fourth Dimension of Life: Fractal Geometry and Allometric Scaling of Organisms. *Science*, 284.
6. West, G. B., Enquist, B. J., & Brown, J. H. (2009, April). A general quantitative theory of forest structure and dynamics. *PNAS*, 106(17).

[^1]: Viện Sinh thái và Môi trường Đông Dương.
