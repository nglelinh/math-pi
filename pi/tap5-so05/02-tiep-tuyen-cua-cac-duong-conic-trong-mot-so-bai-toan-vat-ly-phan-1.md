---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "tiep-tuyen-cua-cac-duong-conic-trong-mot-so-bai-toan-vat-ly-phan-1"
section: "Toán học và Cuộc sống"
title: "Tiếp tuyến của các đường conic trong một số bài toán vật lý (Phần 1)"
author: "Nguyễn Hoàng Vũ"
pages: "5–9"
lang: vi
permalink: /pi/tap5-so05/tiep-tuyen-cua-cac-duong-conic-trong-mot-so-bai-toan-vat-ly-phan-1/
---

*LTS: Trong số tháng 4/2021, chúng ta đã tìm hiểu một số bài toán về dựng hình và quỹ tích liên quan đến các đường conic. Trong các bài này, Pi sẽ giới thiệu với các bạn về tiếp tuyến của các đường conic và ứng dụng của chúng trong các bài toán thực tế.*

### 1. Tiếp tuyến của parabol

Để tìm hiểu một tính chất thú vị của tiếp tuyến của đường parabol, ta hãy xuất phát từ định nghĩa hình học của parabol, tức là tập hợp tất cả các điểm cách đều một tiêu điểm $$F$$ cho trước và một đường thẳng cho trước $$d$$ (gọi là đường *directrix*). Không mất tính tổng quát, hãy xét parabol $$y = ax^2$$. Parabol này có tiêu điểm $$F\left(0, \frac{1}{4a}\right)$$ và đường directrix $$y = -\frac{1}{4a}$$. Thật vậy, xét điểm $$A$$ có tọa độ $$(x_0, y_0)$$ trên parabol, lấy $$B$$ là hình chiếu của $$A$$ trên đường directrix. Rõ ràng $$B$$ có tọa độ $$\left(x_0, -\frac{1}{4a}\right)$$. Ta có thể dễ dàng kiểm chứng $$AF = AB$$. Thật vậy:

$$AF = \sqrt{(x_A - x_F)^2 + (y_A - y_F)^2} = \sqrt{x_0^2 + \left(y_0 - \frac{1}{4a}\right)^2} = \sqrt{x_0^2 + y_0^2 - \frac{1}{2a}y_0 + \frac{1}{16a^2}},$$

$$AB = \sqrt{(x_A - x_B)^2 + (y_A - y_B)^2} = \sqrt{0 + \left(y_0 + \frac{1}{4a}\right)^2} = \sqrt{y_0^2 + \frac{1}{2a}y_0 + \frac{1}{16a^2}}.$$

Mà $$x_0^2 = \frac{y_0}{a}$$ nên cả hai biểu thức trên có giá trị bằng nhau và $$AB = AF$$.

Xét tiếp tuyến của parabol tại $$A$$. Tiếp tuyến này có hệ số góc $$y'(x_0) = 2ax_0$$ và vector chỉ phương của nó sẽ là $$\vec{u} = (1, 2ax_0)$$ (do hệ số góc chính là $$\tan$$ của góc mà đường thẳng tạo với trục $$Ox$$).

Mặt khác:

$$\overrightarrow{FB} = (x_B - x_F, y_B - y_F) = \left(x_0, -\frac{1}{4a} - \frac{1}{4a}\right) = \left(x_0, -\frac{1}{2a}\right).$$

Tính tích vô hướng, ta có:

$$\overrightarrow{FB} \cdot \vec{u} = (1, 2ax_0) \cdot \left(x_0, -\frac{1}{2a}\right) = 1 \cdot x_0 + 2ax_0 \cdot \left(-\frac{1}{2a}\right) = x_0 - x_0 = 0.$$

![Hình 1. Tiếp tuyến của đường parabol](/public/pi/tap5-so05/figures/fig02-parabol-tangent.svg)

Do đó, tiếp tuyến tại $$A$$ của parabol vuông góc với $$FB$$. Mà tam giác $$FAB$$ cân nên tiếp tuyến này cũng là đường phân giác của góc $$\angle FAB$$ (Hình 1). Đây là một tính chất quan trọng của tiếp tuyến của parabol.

### 2. Gương paraboloid

Giả sử có một tấm gương với bề mặt là một hình parabol (Hình 2). Xét một tia sáng song song với trục chính của parabol và gặp parabol ở điểm $$A$$. Tia tới và tia phản xạ sẽ tuân theo định luật phản xạ ánh sáng với phương pháp tuyến vuông góc với tiếp tuyến tại $$A$$. Có thể dễ dàng thấy tia tới và tia $$AF$$ tạo với phương pháp tuyến này những góc bằng nhau. Do đó, tia $$AF$$ chính là tia phản xạ (theo định luật phản xạ ánh sáng).

![Hình 2. Tia sáng song song với trục chính bị phản xạ trên mặt parabol](/public/pi/tap5-so05/figures/fig02-parabol-reflection.svg)

![Hình 3. a) Mặt parabol hội tụ chùm sáng song song tại tiêu điểm. b) Vành tròn không thể hội tụ được chùm sáng song song vào cùng một điểm](/public/pi/tap5-so05/figures/fig02-parabol-vs-circle.svg)

Nhờ đó, bề mặt dạng parabol sẽ làm cho chùm tia song song với trục chính hội tụ tại tiêu điểm của nó. Trong khi đó, nếu ta chiếu chùm sáng lên một vành phản xạ dạng cung tròn, chùm tia phản xạ sẽ không hội tụ tại một điểm (các bán kính của vành tròn đóng vai trò pháp tuyến trong trường hợp này).

Ngược lại, khi có một nguồn sáng đặt tại $$F$$ thì các tia tới từ nguồn này sẽ phản xạ trên mặt gương và cho chùm tia ló là chùm song song (chính là tính thuận nghịch của đường truyền ánh sáng). Cũng vì lí do này mà trong đèn pha ô tô, người ta đặt đèn phát sáng ở tiêu điểm của một mặt paraboloid (mặt tròn xoay thu được khi đem một đường parabol quay quanh trục chính của nó). Cách bố trí này làm cho chùm sáng của đèn không bị tản ra, giúp tập trung ánh sáng cho đoạn đường phía trước cần chiếu rọi.

Ta cũng có thể gặp những gương paraboloid này trong các loại đèn quân sự, đèn trên trực thăng tìm kiếm cứu hộ, đèn tạo chùm sáng nghệ thuật. Cũng do đặc điểm hội tụ của gương parabol mà các thiết bị thu phát sóng như radar, kính viễn vọng radio, các tấm gương hội tụ ánh sáng mặt trời để phát điện đều là các chảo paraboloid hoặc các máng parabol (như kính viễn vọng radio đường kính $$500\text{ m}$$ tại Quý Châu, Trung Quốc).

### 3. Đường parabol tạo thành từ chuyển động quay

Ta hãy xét một bài toán cơ học thú vị như sau: Một lượng chất lỏng được chứa trong một hình trụ. Hình trụ được quay quanh trục chính của nó với vận tốc góc $$\omega$$. Khi đó bề mặt chất lỏng sẽ là một mặt cong có dạng như thế nào?

Xét một chất điểm nằm trên mặt chất lỏng khi hình trụ quay. Nó sẽ chịu tác dụng của hai lực là trọng lực $$\vec{P}$$ và phản lực $$\vec{N}$$ của mặt chất lỏng. Hợp lực của hai lực này đóng vai trò lực hướng tâm có phương nằm ngang và độ lớn $$F_{ht} = m\omega^2 r$$ với $$r$$ là khoảng cách từ chất điểm đến trục quay. Do $$\vec{N}$$ có phương vuông góc với tiếp tuyến của mặt chất lỏng nên góc $$\alpha$$ do tiếp tuyến của mặt chất lỏng tạo với phương ngang có thể được tính như sau:

$$\tan\alpha = \frac{F_{ht}}{mg} = \frac{\omega^2 r}{g}.$$

![Hình 7. Một chất điểm trên mặt chất lỏng quay](/public/pi/tap5-so05/figures/fig02-rotating-liquid.svg)

Nếu coi mặt chất lỏng là một hàm số $$y(x)$$, từ biểu thức trên ta có:

$$y' = \frac{\omega^2}{g} x.$$

Do đó:

$$y = \frac{\omega^2}{2g} x^2 + C.$$

Như vậy, mặt cắt chất lỏng khi hình trụ quay sẽ là một đường parabol. Nếu bình chứa có hình trụ, bề mặt chất lỏng sẽ là một mặt paraboloid.

Bài toán này cho ta nhiều ứng dụng thực tế thú vị. Hiện tượng mặt chất lỏng chuyển thành mặt paraboloid khi quay được sử dụng để chế tạo các bề mặt thủy tinh dạng paraboloid (ví dụ gương paraboloid). Thủy tinh được làm nóng chảy trong các lò nung quay để định hình. Sản phẩm tạo ra sẽ ít bị mài dũa hơn để đạt được hình dạng mong muốn so với cách chế tạo thông thường, giúp tránh lãng phí vật liệu. Đặc biệt, một lò nung quay cỡ lớn đã được lắp đặt tại đại học Arizona, Mỹ để tiến hành chế tạo các gương parabol có đường kính lên đến $$8{,}4\text{ m}$$ nhằm phục vụ cho kính thiên văn Magellan tại Chile.

Người ta cũng có thể tạo được một kính thiên văn hoàn toàn làm từ chất lỏng bằng cách này. Khi quay bình chứa thủy ngân hoặc một loại chất lỏng khác, bề mặt chất lỏng sẽ tạo thành một gương paraboloid với hình dạng có thể điều chỉnh bằng tốc độ quay. Một kính thiên văn như vậy có chi phí thấp hơn rất nhiều lần (chỉ còn khoảng vài phần trăm) so với các kính thiên văn quang học.

Ý tưởng về một kính thiên văn như vậy đã được Newton nghĩ đến nhưng không có đủ điều kiện thực hiện. Một số thiết bị dạng này được chế tạo vào cuối thế kỉ 19 và đầu thế kỉ 20 nhưng không phổ biến rộng rãi. Ngày nay, với những công nghệ hiện đại hơn, những kính thiên văn loại này có thể được chế tạo với chất lượng ảnh quang học không kém so với những kính sử dụng các linh kiện thủy tinh.

Tuy có chi phí thấp, những kính thiên văn bằng chất lỏng quay bị hạn chế bởi trọng lực: chúng chỉ có thể hướng trục chính theo phương thẳng đứng, không thể quan sát các phương khác trên bầu trời. Dù vậy, trong một số trường hợp cụ thể, ví dụ quan sát các thiên hà ở xa, hạn chế này là không đáng kể. Một kính thiên văn dạng này với đường kính $$6\text{ m}$$ đã được chế tạo thành công ở đại học British Columbia, Canada. Hiện nay còn có một đề xuất chế tạo một kính thiên văn chất lỏng quay đường kính gần $$100\text{ m}$$ trên Mặt trăng. Do không có khí quyển nên mặt chất lỏng không bị gió thổi làm dao động, đồng thời vị trí trên mặt trăng có thể giúp quan sát những phần của vũ trụ mà ta không thể quan sát từ trái đất.

### 4. Lời kết

Để chứng minh tính chất của tiếp tuyến với parabol trong Hình 1, ta đã vận dụng nhiều loại kiến thức đa dạng: tính hệ số góc của tiếp tuyến bằng đạo hàm, khái niệm vector chỉ phương, chứng minh vuông góc bằng tích vô hướng, đường phân giác trong tam giác cân,... Những dạng bài tập như vậy giúp cho học sinh có thể hiểu cách vận dụng linh động các công thức đã học khi giải quyết một bài toán. Bài tập 1 và 2 ở phần bài tập có thêm một biến thể khác sử dụng thêm một số công thức như góc giữa hai vector, khoảng cách từ điểm đến đường thẳng, phương trình tiếp tuyến của đường cong. Đặc biệt, bạn đọc nên thử giải bài tập 3 và cảm nhận một bất ngờ nhỏ trong đó. Đây cũng là một bài luyện tập hay cho học sinh về các dạng toán thực tế.

Tác giả cũng hi vọng rằng việc liên hệ giữa một tính chất toán học (ở đây là của tiếp tuyến của parabol) với các bài toán vật lí cụ thể, sẽ giúp cho việc dạy và học về đường parabol trở nên thú vị hơn. Trong phần tiếp theo, chúng ta sẽ cùng tìm hiểu về tiếp tuyến của đường ellipse cùng một số bài toán vật lí có liên quan.

### Bài tập

1. Từ vector chỉ phương của tiếp tuyến trong chứng minh ở Hình 1, hãy tiếp tục chứng minh bằng cách tính $$\cos$$ của góc giữa các vector $$\overrightarrow{AF}$$ và $$\overrightarrow{AB}$$ với vector này và kết luận rằng tiếp tuyến tại $$A$$ chính là phân giác của góc $$\angle FAB$$.

2. Trong Hình 1:
   a) Hãy viết phương trình của tiếp tuyến tại $$A$$.
   b) Tính khoảng cách từ các điểm $$F$$ và $$B$$ đến tiếp tuyến tại $$A$$ sử dụng công thức tính khoảng cách từ một điểm đến một đường thẳng.
   c) Từ kết quả câu b, hãy chứng minh tiếp tuyến tại $$A$$ chính là phân giác của góc $$\angle FAB$$ (gợi ý: sử dụng thêm dữ kiện $$AF = AB$$).

3. Trong bài toán ở Hình 7, biết bình chứa hình trụ có bán kính là $$R$$ và vận tốc góc của chuyển động quay là $$\omega$$.
   a) Biết rằng độ cao của đáy mặt chất lỏng khi quay (đáy của paraboloid) là $$H$$, hãy tính thể tích chất lỏng trong bình (gợi ý: dùng công thức tích phân tính thể tích khối tròn xoay).
   b) Hãy tính độ cao của mặt chất lỏng trong bình, $$H_0$$, khi bình không quay theo $$H$$ và $$R$$.
   c) Với giá trị nào của $$H_0$$ thì $$H = 0$$ ($$R$$ không đổi).
   d) Khi $$H_0$$ nhỏ hơn giá trị ở câu c, hiện tượng gì xảy ra với mặt chất lỏng (gợi ý: $$H$$ có thể nhận giá trị âm trong thực tế không?). Hãy lập phương trình của mặt chất lỏng trong trường hợp này theo $$H_0$$ và $$R$$.
   e) Với $$H_0$$, $$\omega$$ và $$R$$ đã biết, thành bình chứa phải có độ cao tối thiểu bao nhiêu để chất lỏng không bị tràn ra ngoài?
