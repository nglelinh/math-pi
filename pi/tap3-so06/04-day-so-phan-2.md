---
layout: pi_article
issue_slug: "tap3-so06"
volume: 3
issue: 6
year: 2019
slug: "day-so-phan-2"
section: "Học cùng Pi"
title: "Dãy số (phần II)"
author: "Phùng Hồ Hải"
pages: "31-38"
lang: vi
permalink: /pi/tap3-so06/day-so-phan-2/
---

*Phùng Hồ Hải (Viện Toán học Việt Nam)*

## Giới hạn của dãy số

Trong phần I, chúng ta đã làm quen với cấp số cộng, cấp số nhân và cũng đã làm quen với những ví dụ về giới hạn của dãy số. Nhắc lại rằng nếu $$a_n = a_1 \cdot q^{n-1}$$ là một cấp số nhân với công bội $$q$$ có giá trị tuyệt đối nhỏ hơn 1 thì tổng

$$A_n := \sum_{i=1}^n a_i = a_1 \frac{1 - q^n}{1 - q}. \tag{1}$$

Khi $$n$$ càng lớn, nếu $$\lvert q\rvert < 1$$ thì $$q^n$$ sẽ càng nhỏ và sẽ tiến tới 0. Ví dụ, bảng sau đây cho ta một số giá trị của $$q^n$$ đối với $$q = 0{,}9999$$.

| $$n$$ | $$0{,}9999^n$$ |
|---|---|
| 10 | 0,999000449880021 |
| 100 | 0,990049338691371 |
| 1.000 | 0,904832893558546 |
| 10.000 | 0,36786104643293 |
| 100.000 | 0,000045377233959 |
| 1.000.000 | 0,000000000000000 |

Vậy, khi $$n$$ tiến ra vô cùng (ta sẽ dùng ký hiệu $$n \to \infty$$) thì giá trị của $$A_n$$ ở tổng (1) sẽ dần đến giá trị

$$A = \frac{a_1}{1 - q}.$$

Trong ví dụ về các khổ giấy, nhắc lại rằng tờ giấy A0 có kích thước $$1189 \times 841\,\text{mm}^2$$. Với kích thước như vậy, khi chia đôi tờ giấy theo chiều ngang, ta được hai tờ giấy mới có kích thước tỷ lệ với tờ giấy A0 ban đầu (đồng dạng), đây là tờ A1. Cứ như thế, chúng ta nhận xét rằng tờ A0 có diện tích bằng tổng diện tích của tất cả các tờ A1, A2,... Theo công thức ở trên ta có

$$\frac{1}{2} + \frac{1}{4} + \dots + \frac{1}{2^n} + \dots = 1.$$

Trong ví dụ về dãy Fibonacci, ta có $$F_1 = 1$$, $$F_2 = 1$$, $$F_{n+2} = F_n + F_{n+1}$$ với mọi $$n = 1, 2, \dots$$

![Hình 1: Các hình vuông Fibonacci và đường xoắn ốc vàng](/public/pi/tap3-so06/figures/fig-04-fibonacci-spiral.svg)

Ở đây, chúng ta quan tâm tới hình chữ nhật với cạnh là các số Fibonacci liên tiếp. Các hình này không đồng dạng với nhau, cụ thể ta có bảng sau mô tả tỷ lệ của hai cạnh:

| $$F_{n+1}$$ | $$F_n$$ | $$F_{n+1}/F_n$$ |
|---|---|---|
| 1 | 1 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 1,5 |
| 5 | 3 | 1,666666667 |
| 8 | 5 | 1,6 |
| 13 | 8 | 1,625 |
| 21 | 13 | 1,615384615 |
| 34 | 21 | 1,619047619 |
| 55 | 34 | 1,617647059 |
| 89 | 55 | 1,618181818 |
| 144 | 89 | 1,617977528 |
| 233 | 144 | 1,618055556 |
| 377 | 233 | 1,618025751 |
| 610 | 377 | 1,618037135 |
| 987 | 610 | 1,618032787 |
| 1597 | 987 | 1,618034448 |
| 2584 | 1597 | 1,618033813 |
| 4181 | 2584 | 1,618034056 |
| 6765 | 4181 | 1,618033963 |
| 10946 | 6765 | 1,618033999 |

Chúng ta thấy rằng các giá trị này "nhảy qua nhảy lại" và ngày càng gần tới giá trị

$$\varphi = \frac{\sqrt{5}+1}{2} \approx 1{,}618033988749895,$$

gọi là *tỷ lệ vàng*. Chúng ta có thể nói rằng các hình chữ nhật tạo bởi hai số Fibonacci liên tiếp "ngày càng đồng dạng với nhau".

Trên đây là hai ví dụ cho khái niệm *giới hạn*. Có vô vàn ví dụ như thế. Nếu ta mô tả các số hạng trong một dãy số như các điểm trên hệ tọa độ ở Hình 2, ta có thể hình dung dễ dàng hơn về giới hạn.

![Hình 2: Biểu diễn các dãy số hội tụ về 1](/public/pi/tap3-so06/figures/fig-04-fibonacci-ratio.svg)

Ở đồ thị thứ nhất, ta thấy các số hạng của dãy số giảm dần tới giới hạn 1, còn ở đồ thị thứ hai, các số "nhảy qua nhảy lại" giới hạn 1. Điểm căn bản là khi chỉ số $$n$$ càng tăng thì khoảng cách của mỗi điểm tới đường thẳng $$y = 1$$ càng giảm.

Khi một dãy số có giới hạn, ta cũng nói dãy số *tiến tới* hoặc *hội tụ tới* giới hạn đó. Trong trường hợp ngược lại, khi dãy không có giới hạn, ta nói nó *phân kỳ*. Có một trường hợp đặc biệt, khi các số hạng trong dãy có giá trị tuyệt đối ngày càng lớn và không bị chặn bởi số nào cả, ta nói dãy số tiến tới hoặc hội tụ tới vô cùng (ký hiệu là $$\infty$$). Như vậy, với cách nói này "vô cùng" cũng được hiểu là một số. Thực ra có tới hai "số" vô cùng, *dương vô cùng* ký hiệu là $$+\infty$$ và *âm vô cùng* ký hiệu là $$-\infty$$.

## Định nghĩa của giới hạn

Mặc dù chúng ta đã có một số ví dụ minh họa về giới hạn, nhưng chúng ta vẫn chưa có một định nghĩa chính xác toán học về giới hạn. Làm thế nào để phát biểu một cách chính xác khái niệm "tiến tới" hay "càng ngày càng gần tới" đối với các số hạng của một dãy số tới một giới hạn nào đó? Chẳng hạn, hãy xét dãy tổng riêng điều hòa $$a_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$$. Người ta chứng minh được rằng dãy này tiến ra vô cùng (xem Pi, tập 3 – số 4, 2019). Hơn thế nữa người ta còn chứng minh được rằng giá trị của $$a_n$$ xấp xỉ $$\ln n$$. Ví dụ, với $$n = 1.000.000$$ thì

$$a_{1.000.000} \sim \ln(1.000.000) = 13{,}81.$$

Như vậy, dãy này mặc dù có giới hạn bằng vô cùng nhưng nó tiến tới vô cùng rất chậm.

Ta thấy, mặc dù trong thực tế *một triệu* là một con số khá lớn, nó cũng chỉ là một con số hữu hạn, và khi nói về giới hạn (như trong ví dụ trên) thì nó có thể vẫn còn quá bé (để số hạng thứ một triệu có giá trị tương đối lớn). Vậy thì làm thế nào để diễn đạt khái niệm "rất lớn" hay "rất nhỏ" hoặc "rất gần" khi nói về giới hạn? Cách tiếp cận của các nhà toán học là thay vì "rất lớn" hay "rất bé" họ nói "lớn tùy ý" hoặc "bé tùy ý". Ta hãy quay về ví dụ dãy hội tụ trong Hình 2, hình dung các chấm trên đồ thị như là những con cá đang bơi về phía giới hạn của dãy. Nếu ta để một cái giỏ ở chỗ giới hạn thì các con cá sẽ dần dần chui hết vào đó. Ta sẽ hình dung cái giỏ như một cái ống hay trên mặt phẳng tọa độ thì nó giống như một dải băng ở hai bên của đường thẳng $$y = 1$$.

![Hình 3: Định nghĩa giới hạn dãy số bằng dải ε](/public/pi/tap3-so06/figures/fig-04-epsilon-tube.svg)

Ta sẽ nói rằng dãy số $$(a_n)$$ hội tụ tới giá trị 1 nếu *với mọi* cái ống ở xung quanh 1 như Hình 3b), bắt đầu từ một chỉ số nào đó, *toàn bộ* các điểm của dãy sẽ nằm trong ống. Điểm mấu chốt ở đây là hai từ *với mọi* và *toàn bộ* (bắt đầu từ một vị trí nào đó). *Với mọi* thể hiện tính tùy ý mà ta đã nói ở trên. Cách tiếp cận nói đến ở đây đối với khái niệm giới hạn thường được nhắc đến như "ngôn ngữ epsilon-delta". Bạn đọc có thể hình dung một cách đơn giản về tính hội tụ là: *cho dù cái rọ có nhỏ tới đâu, từ một lúc nào đó tất cả các con cá đều chui vào rọ.*

Định nghĩa chính xác toán học về khái niệm hội tụ như sau:

**Định nghĩa.** Dãy số thực $$(a_n)_{n \ge 1}$$ được gọi là hội tụ tới giá trị $$a$$ nếu *với mọi* số thực $$\varepsilon > 0$$ *luôn tồn tại* một số dương $$N$$, *phụ thuộc* vào $$\varepsilon$$, sao cho

$$\lvert a_n - a\rvert < \varepsilon, \quad \text{với mọi } n > N.$$

Nếu dãy $$(a_n)$$ hội tụ tới $$a$$, ta viết

$$\lim_{n \to \infty} a_n = a.$$

Bạn đọc cần chú ý đặc biệt vào các từ "với mọi", "tồn tại" và "phụ thuộc" xuất hiện trong định nghĩa trên. Chúng chính là cách mà toán học diễn giải câu nói "cho dù cái rọ có nhỏ tới đâu, từ một lúc nào đó tất cả các con cá đều chui vào rọ".

## Sự phát triển khái niệm giới hạn

Các nhà bác học Hy Lạp cổ đại như Leucippus, Democritos, Antiphon, Eudoxus và Archimedes đã có đóng góp quan trọng vào sự hình thành khái niệm giới hạn. Họ phát triển phương pháp vét cạn (method of exhaustion), dùng chuỗi các xấp xỉ để xác định một diện tích hay thể tích. Archimedes là người đầu tiên tính tổng (vô hạn) của một cấp số nhân.

Nhà toán học Hy Lạp Zeno (thế kỷ V TCN) đã đưa ra nghịch lý (paradox) nổi tiếng ngày nay mang tên ông.

### Nghịch lý Zeno "Achilles không đuổi kịp rùa"

Achilles là anh hùng Hy Lạp, là người chạy nhanh nhất Hy Lạp. Tuy nhiên, Zeno đã đưa ra một phép *ngụy biện* để chứng minh rằng Achilles không thể đuổi kịp được con rùa nếu như chấp rùa chạy trước, dù chỉ một đoạn. Nghịch lý của Zeno có thể được trình bày như sau:

Giả sử Achilles chấp rùa chạy trước 1 mét, rồi mới bắt đầu thục mạng đuổi theo.
- Khi Achilles chạy tới chỗ mà con rùa vừa đứng vào thời điểm mà Achilles bắt đầu chạy, thì con rùa đã kịp bò đi được 10 xăng-ti-mét.
- Khi Achilles chạy tới chỗ con rùa vừa đứng, thì rùa đã kịp chạy được thêm một xăng-ti-mét nữa. Achilles lại xả hết tốc lực...

Cứ thế, mặc dù Achilles là anh hùng chạy nhanh nhất Hy Lạp, nhưng cũng không thể chạy mãi được, rồi sẽ mệt, và vì thế không bao giờ đuổi kịp con rùa!

Lập luận này đã thách thức các nhà toán học thời đó trong một thời gian dài. Vận dụng khái niệm về giới hạn, cụ thể là tổng của cấp số nhân, Archimedes đã đưa ra giải thích hợp lý cho nghịch lý Zeno: thời gian chạy của Achilles và rùa trong lập luận của Zeno là một tổng của cấp số nhân

$$1 + \frac{1}{10} + \frac{1}{100} + \dots + \frac{1}{10^n} + \dots$$

Tổng này tiến tới $$\frac{10}{9}$$ khi $$n$$ tiến ra vô cùng. Như vậy nếu vận tốc của rùa là $$10\,\text{cm/s}$$ còn của Achilles là $$1\,\text{m/s}$$ thì Achilles sẽ đuổi kịp rùa sau $$1 \times \frac{10}{9} = \frac{10}{9}\,\text{s}$$.

Định nghĩa hiện đại về giới hạn (ngôn ngữ epsilon-delta) được Bernhard Bolzano trình bày trong tác phẩm *Rein analytischer Beweis* / *Der binomische Lehrsatz* in năm 1816 tại Praha và sau đó được sử dụng rộng rãi bởi Karl Weierstrass trong các nghiên cứu những năm 1870.

## Bài toán lãi suất ngân hàng và số $$e$$

Cho vay lấy lãi là một hoạt động đã được thực hiện từ xa xưa. Tại vùng Trung Đông người ta biết việc cho nhau vay tiền dưới dạng thức ăn được thực hiện từ 5000 năm trước Công nguyên. Những minh chứng đầu tiên trên văn bản có niên đại khoảng 2400 năm trước Công nguyên. Lãi suất thời đó vào khoảng 20% một năm. Tuy nhiên, trong suốt nhiều thế kỷ sau đó, khi tiền bạc xuất hiện, việc cho vay lấy lãi bị coi là xấu xa bởi nhiều xã hội cũng như các tôn giáo như đạo Do Thái, đạo Thiên Chúa và đạo Hồi. Mãi tới thời kỳ Phục hưng (thế kỷ XV) khi mà sản xuất và thương nghiệp phát triển, việc cho vay tiền không chỉ cho mục đích sử dụng mà còn cho mục đích phát triển sản xuất hay buôn bán, thì vay lãi được nhìn nhận khác đi. Cuối thế kỷ XIX, người ta bắt đầu tìm cách kiểm soát lãi suất thông qua việc điều khiển nguồn tiền từ các ngân hàng.

Cấp số nhân có một ứng dụng quan trọng trong cuộc sống ngày nay. Đó là việc tính toán lãi suất ngân hàng. Khi thực hiện giao dịch mượn thường có hai loại lãi suất: *lãi đơn* và *lãi kép*. Ví dụ nếu vay với lãi suất 1%/tháng thì sau một năm người vay phải trả 12% tổng số tiền mà anh ta vay lúc ban đầu. Tuy nhiên, nếu vay với lãi kép, thì sau mỗi tháng, số tiền lãi của tháng đó, vì không được trả cho người cho vay nên sẽ được cộng vào tổng tiền cho vay để tính lãi.

Ví dụ, vay một triệu đồng và cho vay với lãi đơn là 1%/tháng. Như vậy sau mỗi tháng, bạn sẽ nợ thêm $$1.000.000 \times \frac{1}{100} = 10.000$$ đồng. Số tiền nợ của bạn sẽ tăng lên theo một cấp số cộng:

| Tháng thứ | 1 | 2 | ... | 12 |
|---|---|---|---|---|
| Nợ (lãi đơn) | 1.010.000 | 1.020.000 | ... | 1.120.000 |

Tuy nhiên, nếu vay với lãi kép 1%/tháng, thì hàng tháng số tiền lãi sẽ được bổ sung vào để tính lãi, vì thế số tiền nợ hàng tháng của bạn sẽ là một cấp số nhân với hệ số bằng $$1{,}01$$:

| Tháng thứ | 1 | 2 | ... | 12 |
|---|---|---|---|---|
| Nợ (lãi kép) | 1.010.000 | 1.020.100 | ... | 1.126.825 |

Các ngân hàng thường huy động vốn với hình thức gửi tiết kiệm có kỳ hạn. Gửi tiết kiệm có kỳ hạn thường có lãi suất cao hơn hình thức không kỳ hạn. Chú ý rằng lãi suất thường được tính theo đơn vị năm. Chẳng hạn, với kỳ hạn 1 tháng (4,5%/năm), bạn có thể hiểu rằng, nếu gửi với kỳ hạn 1 tháng, nghĩa là chỉ sau 1 tháng bạn mới được rút tiền, thì lãi suất mà bạn được hưởng là

$$4{,}5 : 12 = 0{,}375\%$$ số tiền bạn cho vay.

Giả sử mức lãi suất đó của ngân hàng không thay đổi suốt trong năm và bạn để toàn bộ số tiền cả gốc lẫn lãi trong ngân hàng, thì ngân hàng sẽ tự động gộp lãi vào gốc cho bạn, và số tiền của bạn có cũng sẽ tăng theo cấp số nhân, cụ thể, sau một năm bạn sẽ có

$$1{,}00375^{12} = 1{,}0459$$ lần số tiền bạn có ban đầu.

Như vậy, lãi suất mà bạn nhận được thực sự cao hơn 4,5%, tuy nhiên sẽ thấp hơn nhiều nếu bạn gửi với kỳ hạn là 12 tháng (6,8%). Nếu trong 5 năm liền lãi suất không thay đổi và bạn vẫn giữ nguyên phương thức cho vay đó, thì số tiền bạn có sau 5 năm (60 tháng) là

$$1{,}00375^{60} \sim 1{,}25$$ lần số tiền bạn có ban đầu.

Nghĩa là bạn có thêm khoảng 25% số tiền ban đầu. Nếu bạn cho vay với kỳ hạn 5 năm (60 tháng), lãi suất hàng năm là 6,8%, sau 5 năm bạn có thêm

$$1{,}068^5 \sim 1{,}39$$ lần số tiền bạn có ban đầu.

Như vậy có thể kết luận, cho vay có kỳ hạn dài vẫn có lợi hơn. Tuy nhiên, nhược điểm của cách gửi này là nếu rút tiền trước hạn bạn sẽ không được tính lãi.

### Lãi suất kép định kỳ và số $$e$$

Nhắc lại bài toán của mục trước. Giả sử ta sẽ cố định lãi suất năm là 6%, và các mức lãi suất định kỳ được xác định theo lãi suất năm bởi quy tắc

$$\text{lãi suất kỳ hạn} = \text{lãi suất năm} \times \frac{\text{kỳ hạn}}{360},$$

trong đó *kỳ hạn* được tính bằng đơn vị ngày, 360 là quy ước số ngày trong năm và ta cũng quy ước một tháng là 30 ngày. Ta xét các kỳ hạn gửi là: 6 tháng, 4 tháng, 3 tháng, 2 tháng, 1 tháng, 15 ngày và 3 ngày. Chẳng hạn, với kỳ hạn là 3 tháng thì sau 1 năm sẽ có 4 kỳ hạn tính lãi, trong mỗi kỳ hạn, lãi suất là $$6\% : 4 = 1{,}5\%$$, vì lãi được gộp vào gốc sau mỗi kỳ hạn nên tổng số tiền gửi tăng lên $$1{,}015^4 = 1{,}061363550625$$ lần. Ta có bảng sau (Hình 5):

| Kỳ hạn | Lãi suất | Công thức | Lãi sau 1 năm |
|---|---|---|---|
| 6 tháng | 3% | $$1{,}03^2$$ | 1,0609 |
| 4 tháng | 2% | $$1{,}02^3$$ | 1,061208 |
| 3 tháng | 1,5% | $$1{,}015^4$$ | 1,061363550625 |
| 2 tháng | 1% | $$1{,}01^6$$ | 1,061520150601 |
| 1 tháng | 0,5% | $$1{,}005^{12}$$ | 1,0616778118645 |
| 15 ngày | 0,25% | $$1{,}0025^{24}$$ | 1,06175704426197 |
| 3 ngày | 0,05% | $$1{,}0005^{120}$$ | 1,06182062442373 |

Bây giờ, ta sẽ thực hiện một thủ thuật toán học quan trọng, đó là trừu tượng hóa bài toán. Tổng quát hóa vấn đề, ta sẽ gọi $$r$$ là lãi suất ngân hàng tính theo năm, $$n$$ là số kỳ tính lãi kép trong 1 năm. Như vậy, công thức tính lãi kép sau một năm được cho bởi

$$A = \left(1 + \frac{r}{n}\right)^n.$$

Tương tự, công thức tính lãi kép sau $$k$$ năm được cho bởi

$$A(k) = \left(1 + \frac{r}{n}\right)^{kn}.$$

Ví dụ: Nếu lãi suất là 5%/năm và kỳ tính lãi là 6 tháng một lần, thì $$r = \frac{5}{100} = 0{,}05$$, $$n = 12 : 6 = 2$$. Vậy sau 5 năm, số tiền kể cả gốc lẫn lãi (kép) sẽ gấp

$$\left(1 + \frac{0{,}05}{2}\right)^{2 \cdot 5} = 1{,}025^{10} \approx 1{,}28$$ lần tiền gốc.

Nhìn bảng ở trên ta thấy, khi thời kỳ hạn tính lãi càng ngắn (tức là đại lượng $$n$$ ở trên càng lớn) thì lãi nhận được càng tăng. Nói cách khác, khi số $$n$$ tăng, giá trị biểu thức $$\left(1 + \frac{r}{n}\right)^n$$ cũng tăng theo. Vậy nó sẽ tăng tới số nào? Trong trường hợp $$r = 1$$, số nhận được là số $$e$$, ta nói $$e$$ là *giới hạn* của dãy số

$$\left(1 + \frac{1}{n}\right)^n$$

khi $$n$$ dần ra vô cùng. Sử dụng máy tính, ta có thể tính xấp xỉ số $$e$$, chẳng hạn

$$e \approx 1{,}001^{1000} \approx 2{,}716923932235892.$$

Thông thường, người ta hay lấy xấp xỉ $$e = 2{,}71$$. Cùng với số $$\pi$$, $$e$$ là hằng số quan trọng bậc nhất của toán học cũng như vật lý. Người ta chứng minh được rằng giới hạn của $$\left(1 + \frac{r}{n}\right)^n$$ khi $$n$$ dần tới vô cùng bằng $$e^r$$ (xem bài tập 8).

## Bài tập

### Bài toán về giới hạn

**1.** Hãy kiểm tra tính hội tụ và tìm giới hạn của các dãy số sau, lập luận chặt chẽ bằng định nghĩa đã nêu trong bài viết.

a) $$a_n = \frac{1}{n}$$; $$a_n = \frac{2n + (-1)^n}{n}$$; $$a_n = \frac{3n}{n^2 + 1}$$;

b) $$a_n = \frac{n^2}{n^2 + 2n - 1}$$; $$a_n = \frac{\sin n}{n}$$;

c*) $$a_n = \sin n$$.

**2. Nguyên lý kẹp.** Cho 3 dãy số $$(a_n)$$, $$(b_n)$$ và $$(c_n)$$. Biết rằng:

a) $$\lim_{n \to \infty} a_n = a$$, $$\lim_{n \to \infty} c_n = a$$;

b) *với mọi $$n$$* (hoặc bắt đầu từ một giá trị $$N$$ nào đó của các chỉ số) $$a_n \le b_n \le c_n$$ thì ta cũng có $$\lim_{n \to \infty} b_n = a$$.

Hãy chứng minh nguyên lý này sử dụng định nghĩa epsilon-delta và áp dụng vào việc tính giới hạn dãy số $$a_n = \sqrt[n]{n}$$.

**3.** Tìm giới hạn của dãy số $$a_n = \sqrt[n]{a^n + 1}$$, $$a > 0$$.

**4. Nguyên lý "chuyển qua giới hạn".** Đây là một phương pháp rất hiệu quả để xác định giới hạn của một dãy số *khi biết nó hội tụ*. Trong mô hình đơn giản nhất, giả sử $$(a_n)$$ và $$(b_n)$$ là hai dãy hội tụ, đồng thời các số hạng $$a_n$$ và $$b_n$$ thỏa mãn một hệ thức với hệ số là các hằng số. Ví dụ $$a_n = b_n^2 + 1$$. Khi đó, nếu $$\lim_{n \to \infty} a_n = a$$ và $$\lim_{n \to \infty} b_n = b$$, thì $$a = b^2 + 1$$. Nghĩa là ta có thể chuyển qua giới hạn ở hai vế của hệ thức.

Nguyên lý chuyển qua giới hạn đặc biệt có ích khi các số trong một dãy số thỏa mãn một hệ thức nào đó. Ví dụ, xét dãy số $$a_n = \frac{F_{n+1}}{F_n}$$, trong đó $$(F_n)$$ là dãy Fibonacci. Từ hệ thức $$F_{n+2} = F_{n+1} + F_n$$ ta suy ra

$$a_{n+1} = 1 + \frac{1}{a_n}.$$

Như vậy, nếu có thể chứng minh dãy $$(a_n)$$ hội tụ thì ta có thể tính được giới hạn của nó. Hãy thực hiện điều này.

### Bài toán về lãi suất

**5.** Ý nghĩa của việc gửi lãi suất kép có lợi hơn gửi theo lãi suất đơn có thể mô tả bằng bất đẳng thức mang tên Bernoulli

$$(1 + x)^n > 1 + nx, \quad x > 0, \, n > 1.$$

Hãy chứng minh bất đẳng thức này và giải thích mối liên quan của nó tới bài toán tính lãi suất. Hãy so sánh lãi nhận được theo hai phương pháp gửi có kỳ hạn 12 tháng, 24 tháng và 60 tháng. Bạn có nhận xét gì về sự hơn kém của lãi suất này? Nếu bạn dự định gửi tiết kiệm một khoản tiền trong thời gian 5 năm thì bạn sẽ chọn kỳ hạn nào?

**6*.** Ông An có một trăm hai mươi triệu đồng. Ông dự định sẽ tiêu hết số tiền này trong vòng hai năm, mỗi tháng sẽ tiêu một số tiền bằng nhau là năm triệu. Tuy nhiên, ông An được biết ngân hàng Thương mại đang có chương trình huy động vốn với lãi suất tiết kiệm định kỳ 1 tháng là 6%/năm (tức 0,5%/tháng). Vì vậy, ông quyết định sẽ gửi toàn bộ số tiền vào ngân hàng dưới dạng gửi định kỳ 1 tháng để tận dụng lãi suất. Hàng tháng khi đến hạn, ông An sẽ rút ra một khoản tiền để tiêu và gửi phần còn lại vào ngân hàng theo hình thức cũ. Biết rằng ông rút lượng tiền bằng nhau mỗi tháng và sau hai năm thì ông rút toàn bộ số tiền từ ngân hàng. Hỏi mỗi tháng ông An rút ra bao nhiêu tiền?

**7.** Nếu lãi suất ngân hàng là 5%/năm nhưng kỳ hạn tính lãi suất là hai năm một lần thì sau khi gửi 10 năm, lãi kép được tính thế nào?

**8.** Chứng minh rằng nếu $$k$$ là một số tự nhiên thì khi $$n$$ dần ra vô cùng, dãy số $$\left(1 + \frac{k}{n}\right)^n$$ tiến dần tới $$e^k$$.
