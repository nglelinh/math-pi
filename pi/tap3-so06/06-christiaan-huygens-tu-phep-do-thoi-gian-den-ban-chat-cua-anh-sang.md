---
layout: pi_article
issue_slug: "tap3-so06"
volume: 3
issue: 6
year: 2019
slug: "christiaan-huygens-tu-phep-do-thoi-gian-den-ban-chat-cua-anh-sang"
section: "Tìm hiểu khoa học"
title: "Christiaan Huygens — Từ phép đo thời gian đến bản chất của ánh sáng"
author: "Nguyễn Hoàng Vũ"
pages: "44-49"
lang: vi
permalink: /pi/tap3-so06/christiaan-huygens-tu-phep-do-thoi-gian-den-ban-chat-cua-anh-sang/
---

*(Phần I. Bài toán đường đẳng thời và con lắc cycloid)*

*Nguyễn Hoàng Vũ*

**Tóm tắt:** Trong SGK lớp 12 môn Vật lý, các bạn đã được học rằng khi con lắc đơn dao động với biên độ nhỏ thì dao động của con lắc gần như là một dao động điều hòa, có chu kỳ không đổi — tỷ lệ thuận với căn bậc hai của độ dài con lắc. Điều gì sẽ xảy ra nếu biên độ của dao động không nhỏ? Có cách nào để chế tạo một con lắc mà chu kỳ của nó hoàn toàn không phụ thuộc vào biên độ? Nhà toán học Hà Lan Christiaan Huygens đã tìm hiểu bài toán này từ giữa thế kỷ XVII. Những kết quả nghiên cứu của ông vẫn còn được ứng dụng tới ngày nay trong kỹ thuật.

## 1. Giới thiệu

Con lắc đơn là một thiết bị không hề xa lạ với chúng ta, cả trong chương trình phổ thông lẫn trong đời sống (như đồng hồ quả lắc). Khoảng năm 1602, Galileo Galilei đã tiến hành thí nghiệm và đi đến kết luận rằng thời gian một lần đung đưa của con lắc là một hằng số (theo tiêu chuẩn đo lường cho thiên văn đầu thế kỷ 17). Ông nhận thấy thời gian hoàn thành một lần đung đưa của con lắc đơn không bị ảnh hưởng bởi kích thước hoặc vật liệu của con lắc (trong một khoảng sai số tương đối lớn) nếu thanh hoặc sợi dây treo con lắc có cùng độ dài. Galileo cũng xác định được rằng thời gian một chu kì của con lắc tỉ lệ thuận với căn bậc hai của độ dài con lắc, nghĩa là chu kì này là không đổi cho mọi biên độ và đề xuất sử dụng con lắc đơn làm dụng cụ đo thời gian cũng như để xác định kinh độ.

Ý tưởng như sau: Giả sử, một người trên tàu có thể sử dụng một đồng hồ để biết được thời gian chính xác nơi con tàu xuất phát. Khi tàu cập bến một nơi, so đồng hồ này với đồng hồ ở nơi này, khoảng chênh lệch thời gian của hai đồng hồ có thể được dùng để tìm kinh độ của nơi tàu đến. Do một vòng trái đất là 24 tiếng, hai kinh tuyến đối nhau sẽ bị lệch 12 tiếng, tức là một nửa vòng tròn. Vì vậy, khoảng cách theo kinh độ giữa hai điểm có thể được tính bằng cách lấy độ lệch thời gian của hai đồng hồ chia cho 12 và nhân với 180 độ.

Bài toán xác định kinh độ có ý nghĩa rất lớn thời bấy giờ, nó giúp cho các con tàu vượt đại dương có thể xác định được tọa độ để có thể định vị đường đi và tránh nguy hiểm. Vương quốc Tây Ban Nha cũng như chính phủ Hà Lan thế kỷ 17 đều treo những giải thưởng lớn cho ai có thể giải quyết được bài toán này. Trước khi mất năm 1641, Galileo đã có ý tưởng thiết kế một chiếc đồng hồ quả lắc trong đầu (khi đó ông bị mù). Tuy nhiên, người con trai Vincenzio của ông đã không thực hiện được điều này sau khi ông mất (1649). Nhà toán học người Pháp, Marin Mersenne (1588 – 1648) đã dịch những công trình về con lắc của Galileo ra tiếng Pháp và tiến hành thí nghiệm khẳng định lại rằng chu kỳ của con lắc đơn tỉ lệ thuận với căn của chiều dài con lắc. Năm 1646, ông nhận được thư của một sinh viên 17 tuổi tên là Christiaan Huygens hỏi về Galileo.

## 2. Vấn đề của chu kỳ con lắc

Từ những chỉ dẫn của Mersenne, Huygens tiếp tục nghiên cứu về con lắc đơn. Ông đã thiết kế và cùng Salomon Coster chế tạo chiếc đồng hồ quả lắc đầu tiên năm 1657, khi mới 28 tuổi. Năm 1658, ông xuất bản cuốn sách *Horologium* bàn về việc đo thời gian. Trong cuốn sách này, ông đã nhận thấy một vấn đề lớn của việc sử dụng con lắc: *chu kỳ của con lắc thay đổi theo biên độ*.

### Phương trình toán học của con lắc đơn

Xét một con lắc đơn có độ dài dây treo $$l$$ như hình vẽ (Hình 2). Nó gồm một quả lắc hình cầu gắn vào một dây treo không dãn độ dài $$l$$. Góc hợp bởi dây treo với phương thẳng đứng là $$\theta$$. Trọng lực có thể được phân tích thành hai thành phần theo hai phương: dọc theo dây treo và vuông góc với dây treo.

![Hình 2: Phân tích lực tác dụng lên con lắc đơn](/public/pi/tap3-so06/figures/fig-06-pendulum-force.svg)

Do thành phần dọc theo dây của trọng lực bị cân bằng bởi lực căng dây, con lắc sẽ chuyển động dưới tác dụng của thành phần tiếp tuyến (vuông góc với dây treo) của trọng lực (thành phần này chính là hình chiếu của trọng lực lên phương tiếp tuyến và có độ lớn bằng $$mg\sin\theta$$). Áp dụng định luật hai của Newton "lực tác động bằng tích của khối lượng và gia tốc", ta có

$$ma = -mg\sin\theta$$

với $$a$$ là gia tốc của quả lắc (dấu $$-$$ do thành phần tiếp tuyến kéo quả lắc về vị trí cân bằng) và $$g$$ là gia tốc trọng trường. Theo định nghĩa, gia tốc là đạo hàm bậc hai của quãng đường $$s = l\theta$$:

$$a = \frac{d^2 s}{dt^2} = \frac{d^2(l\theta)}{dt^2} = l\frac{d^2\theta}{dt^2},$$

nên ta rút ra phương trình chuyển động sau đây của con lắc đơn:

$$\frac{d^2\theta}{dt^2} = -\frac{g}{l}\sin\theta. \tag{1}$$

Cần chú ý rằng tất cả các đại lượng liên quan đến chuyển động: quãng đường (dây cung), vận tốc, gia tốc đều biến thiên theo thời gian nên trong các phương trình, ta đều lấy đạo hàm của các đại lượng theo thời gian.

### Sự phụ thuộc của chu kỳ vào biên độ dao động

Trong trường hợp góc $$\theta$$ nhỏ, ta có thể xấp xỉ hàm $$\sin\theta$$ bằng chính giá trị của góc $$\theta$$ và được phương trình:

$$\frac{d^2\theta}{dt^2} = -\frac{g}{l}\theta. \tag{2}$$

Với phương trình dạng (2) này, con lắc chuyển động với chu kỳ không đổi

$$T_0 = 2\pi\sqrt{\frac{l}{g}}.$$

Tuy nhiên, với những góc $$\theta$$ lớn ($$> 10^\circ$$), ta không thể dùng công thức này. Một nghiệm chính xác của phương trình (1) sẽ cho ta chu kỳ:

$$T = 2\pi\sqrt{\frac{l}{g}}\left(1 + \frac{1}{16}A^2 + \frac{11}{3072}A^4 + \dots\right).$$

Có thể tính gần đúng chu kỳ này thành:

$$T \approx T_0\left(1 + \frac{A^2}{16}\right),$$

với $$A$$ ở đây là biên độ dao động của con lắc (giá trị lớn nhất của góc $$\theta$$). Khi biên độ dao động tăng, sai số giữa chu kỳ thật với chu kỳ lý tưởng sẽ càng lớn. Chẳng hạn, với góc $$45^\circ$$ sai số là $$\frac{T}{T_0} \approx 1{,}0386$$.

## 3. Bài toán đường đẳng thời (Tautochrone)

Có thể thấy, việc tìm một quỹ đạo của quả lắc sao cho chu kỳ dao động không phụ thuộc biên độ là một hướng đi hứa hẹn có thể giải quyết bài toán chế tạo đồng hồ quả lắc cho phép xác định kinh độ chính xác. Một đường cong như vậy được gọi là *đường đẳng thời* (*tautochrone*): *một vật đặt đứng yên ở bất cứ vị trí nào trên đường cong đều rơi đến đáy với thời gian như nhau dưới tác dụng của trọng lực.*

Điểm khởi đầu lời giải của Huygens bắt đầu từ quá trình tìm hiểu đường cong chuyển động rơi trên quỹ đạo dưới tác dụng của trọng lực, được mở rộng từ các nghiên cứu của Galileo. Sử dụng các chứng minh hình học phức tạp cùng các khái niệm sơ khai trước giải tích, Huygens đã chứng minh được đường đẳng thời mà ông cần tìm chính là một *đường cycloid*. Bạn đọc có thể tham khảo thêm về chứng minh (hay và khó) này trong (Yoder, 1989).

Sau này, đã có nhiều cách giải khác nhau cho bài toán đường đẳng thời. Một cách giải tương đối thú vị sử dụng kiến thức về dao động điều hòa như được học trong chương trình phổ thông lớp 12 (Hình 4 và Hình 5). Xét quỹ đạo cycloid được vạch bởi điểm $$P$$ trên bánh xe (được mô tả như một đường tròn) như trong hình vẽ. Tiếp điểm $$C$$ của bánh xe với đường ray là một tâm quay tức thời của bánh xe và do đó, trên đường cycloid, véc tơ vận tốc của $$P$$ vuông góc với bán kính quay $$CP$$ (nói cách khác, $$PC'$$ là phương tiếp tuyến của quỹ đạo chuyển động).

![Hình 4 & 5: Đường cycloid và tâm quay tức thời C](/public/pi/tap3-so06/figures/fig-06-cycloid.svg)

Để chứng minh rằng đường cycloid là đẳng thời, ta cần chỉ ra hàm quãng đường $$s$$ của chất điểm $$P$$ chuyển động do tác dụng của lực trọng trường trên cycloid thỏa mãn phương trình dạng (2). Thật vậy, gọi $$D$$ là đường kính bánh xe ($$CC' = D$$), $$\theta$$ là góc giữa véc tơ vận tốc tại $$P$$ của chất điểm và trục $$CC'$$. Vì $$CP = D\sin\theta$$, nên

$$ds = D\sin\theta\, d\theta \implies s = -D\cos\theta \quad \text{(tính từ đáy)}.$$

Mặt khác, gia tốc của chất điểm bằng với thành phần tiếp tuyến của trọng lực (phương $$PC'$$) và được cho bởi

$$a = g\cos\theta.$$

Từ đó ta có

$$a = -\frac{g}{D}s \iff \frac{d^2 s}{dt^2} = -\frac{g}{D}s.$$

Phương trình này có dạng giống với phương trình (2) (do $$a$$ là đạo hàm cấp hai của $$s$$). Do đó, vật dao động điều hòa trên quỹ đạo cycloid (không cần sử dụng xấp xỉ góc nhỏ như cho con lắc đơn thông thường) và chu kỳ sẽ không phụ thuộc vào biên độ.

## 4. Đường pháp bao (Evolute)

Sau khi giải được bài toán đường đẳng thời, Huygens đã xác định được quỹ đạo ông cần là một đường cycloid. Vậy làm sao để trong quá trình chuyển động, quả lắc lại có thể có quỹ đạo này chứ không phải là quỹ đạo tròn như trong con lắc đơn? Huygens đã đề xuất thêm hai miếng gỗ cong tại vị trí treo dây con lắc. Khi đó, quỹ đạo của quả lắc sẽ không còn tròn nữa do dây treo sẽ tiếp xúc với mặt cong của gỗ tại các vị trí khác nhau trong quá trình chuyển động. Nhờ đó, ta có thể làm cho quỹ đạo quả lắc gần giống với đường cycloid.

Bài toán đặt ra là tìm hình dạng đường cong của miếng gỗ. Trong quá trình nghiên cứu bài toán này, Huygens đã phát triển lý thuyết về *đường thân khai* (*involute*) và *đường pháp bao* (*evolute*). Các định nghĩa của Huygens ban đầu đều được diễn đạt theo cơ học.

**Đường thân khai.** Ta sẽ mô tả hai đường thân khai và pháp bao một cách hình học như sau (xem Hình 8). Giả sử ta có một đường cong ban đầu (ví dụ đường tròn trong Hình 8 được vẽ liền nét); một sợi dây có một đầu được cố định tại $$O$$ còn đầu kia có một quả bóng. Sợi dây được căng thành đoạn $$OP$$ tiếp xúc với đường cong nét liền. Khi ta cầm quả bóng và giữ dây luôn căng đồng thời cuộn nó dọc theo đường cong thì quỹ đạo của quả bóng khi dây ngắn dần lại sẽ tạo thành một đường cong nét đứt. Đường nét đứt này được gọi là *đường thân khai* (*involute*) của đường nét liền.

![Hình 8: Đường thân khai của đường tròn](/public/pi/tap3-so06/figures/fig-06-involute.svg)

Ngược lại, ta để ý rằng đường thân khai luôn vuông góc với sợi dây tại đầu mút của sợi dây (theo nguyên tắc của chuyển động tức thời mà ta đã trao đổi ở mục trên) và các đoạn thẳng tạo bởi phần căng của sợi dây chính là tiếp tuyến của đường tròn liền nét. Do đó, đường tròn liền nét có thể được xác định như là đường cong tiếp xúc với các pháp tuyến của đường cong đứt nét.

**Đường pháp bao.** *Đường pháp bao* (*evolute*) của một đường cong (trơn) là đường cong tiếp xúc với các pháp tuyến của đường cong ban đầu. Độ dài $$CP$$ bằng bán kính cong của đường cong tại $$P$$. Ta có thể hình dung rằng chuyển động tức thời tại vị trí $$P$$ của một chất điểm chạy trên đường cong là chuyển động tròn quanh điểm $$C$$ với bán kính $$CP$$. Đường tròn tâm $$C$$ bán kính $$CP$$ được gọi là *đường tròn mật tiếp* với đường cong tại $$P$$. Từ hai ví dụ trên ta thấy rằng, nếu một đường cong $$C$$ là đường thân khai của đường $$C'$$ thì $$C'$$ là đường pháp bao của $$C$$, và ngược lại, nếu $$C$$ là đường pháp bao của $$C'$$ thì $$C'$$ là đường thân khai của $$C$$.

## 5. Con lắc cycloid

Sử dụng kết quả của mình về độ dài cung cycloid, Huygens chứng minh được *đường pháp bao của một đường cycloid cũng là một đường cycloid*. Do đó, nếu ta thiết kế *hai giá đỡ hai bên cũng là những đường cycloid* thì khi con lắc chuyển động, quỹ đạo của quả lắc sẽ là đường cycloid và *chu kỳ sẽ không đổi*.

![Hình 7 & 10: Con lắc cycloid với hai má cong pháp bao](/public/pi/tap3-so06/figures/fig-06-cycloid-pendulum.svg)

Thiết kế cho đồng hồ quả lắc quỹ đạo cycloid được Huygens minh họa trong cuốn sách *Horologium Oscillatorium* (1673). Tuy nhiên, con lắc này chỉ có chu kỳ không đổi trên lý thuyết mà thôi. Do nhiều yếu tố (bản thân con lắc là vật rắn chứ không phải chất điểm, tính chất nhiệt của vật liệu...) nên những thử nghiệm thực tế của đồng hồ dạng này, đặc biệt để phục vụ đo thời gian trên biển, đều không cho kết quả đạt đến độ chính xác mong muốn.

Tuy vậy, lý thuyết về đường pháp bao và thân khai lại có nhiều ứng dụng trong cơ học sau này mà bản thân Huygens không thể hình dung được vào thời của ông. Một ví dụ tiêu biểu là hình dạng của các răng trên bánh răng. Ngày nay, các răng cưa trên bánh răng công nghiệp được thiết kế theo hình dạng đường thân khai của một đường tròn. Khi đó, tốc độ quay tương đối với nhau của các bánh răng sẽ không đổi khi hai bánh răng liên tục quay vào nhau. Nếu răng có hình dạng bất kỳ khác, tốc độ tương đối và lực sẽ tăng giảm khi các răng nối tiếp nhau chạm vào nhau, gây rung, ồn và bào mòn làm giảm tuổi thọ bánh răng.

Trong phần tiếp theo, chúng ta sẽ tìm hiểu về việc những lý thuyết trên được Huygens ứng dụng vào trong quang học như thế nào.

## Tài liệu tham khảo

- Yoder, J. G. (1989). *Unrolling Time: Christiaan Huygens and the Mathematization of Nature*. Cambridge University Press.
