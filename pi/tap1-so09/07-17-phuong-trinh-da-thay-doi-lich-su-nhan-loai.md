---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: "17-phuong-trinh-da-thay-doi-lich-su-nhan-loai"
section: "Lịch sử Toán học"
title: "17 phương trình đã thay đổi lịch sử nhân loại"
author: "Andy Kiersz (Người dịch: Hiên Thúy)"
pages: "39–44"
lang: vi
permalink: /pi/tap1-so09/17-phuong-trinh-da-thay-doi-lich-su-nhan-loai/
---

Toán học ở khắp nơi xung quanh chúng ta và nó đã định hình hiểu biết của chúng ta về thế giới theo vô số cách khác nhau.

Năm 2013, nhà toán học kiêm tác giả khoa học Ian Stewart đã xuất bản cuốn sách “17 phương trình làm thay đổi thế giới”. Gần đây chúng tôi thấy bảng tóm tắt trên tài khoản Twitter của TS. Paul Coxon, blogger Larry Phillips tổng kết lại các phương trình này (phần giải thích của các công thức nằm ở phía dưới).

| STT | Tên phương trình | Công thức | Tác giả, năm |
| --- | --- | --- | --- |
| 1 | Định lý Pythagoras | $$a^2 = b^2 + c^2$$ | Pythagoras, Năm 530 trước Công nguyên |
| 2 | Logarit | $$\log xy = \log x + \log y$$ | John Napier, 1610 |
| 3 | Phép tính vi tích phân | $$\frac{df}{dt} = \lim_{h \to 0} \frac{f(t+h) - f(t)}{h}$$ | Newton, 1668 |
| 4 | Định luật hấp dẫn | $$F = G \frac{m_1 \cdot m_2}{r^2}$$ | Newton, 1687 |
| 5 | Căn bậc hai của $$-1$$ | $$i^2 = -1$$ | Euler, 1750 |
| 6 | Công thức đa diện của Euler | $$V - E + F = 2$$ | Euler, 1751 |
| 7 | Phân phối chuẩn | $$\Phi(x) = \frac{1}{\sqrt{2\pi}\rho} e^{-\frac{(x-\mu)^2}{2\rho^2}}$$ | C.F. Gauss, 1810 |
| 8 | Phương trình sóng | $$\frac{\partial^2 u}{\partial t^2} = c^2 \frac{\partial^2 u}{\partial x^2}$$ | J. d'Alembert, 1746 |
| 9 | Biến đổi Fourier | $$f(\omega) = \int_{-\infty}^{+\infty} f(x) e^{2\pi i \omega x} dx$$ | J. Fourier, 1822 |
| 10 | Phương trình Navier - Stokes | $$\rho \left(\frac{\partial v}{\partial t} + v \cdot \nabla v\right) = -\nabla p + \nabla \cdot T + f$$ | C. Navier, G. Stokes, 1845 |
| 11 | Phương trình Maxwell | $$\nabla \cdot \mathbf{E} = \frac{\rho}{\varepsilon_0}, \quad \nabla \cdot \mathbf{H} = 0, \quad \nabla \times \mathbf{E} = -\frac{1}{c}\frac{\partial \mathbf{H}}{\partial t}, \quad \nabla \times \mathbf{H} = \frac{1}{c}\frac{\partial \mathbf{E}}{\partial t}$$ | J.C. Maxwell, 1865 |
| 12 | Định luật thứ 2 về Nhiệt động lực học | $$dS \ge 0$$ | L. Boltzmann, 1874 |
| 13 | Thuyết tương đối | $$E = mc^2$$ | Einstein, 1905 |
| 14 | Phương trình Schrödinger | $$i\hbar \frac{\partial}{\partial t}\Psi = \hat{H}\Psi$$ | E. Schrödinger, 1927 |
| 15 | Lý thuyết thông tin | $$H = -\sum p(x) \log p(x)$$ | C. Shannon, 1949 |
| 16 | Lý thuyết hỗn loạn | $$x_{t+1} = k x_t (1 - x_t)$$ | Robert May, 1975 |
| 17 | Phương trình Black - Scholes | $$\frac{1}{2}\sigma^2 S^2 \frac{\partial^2 V}{\partial S^2} + rS \frac{\partial V}{\partial S} + \frac{\partial V}{\partial t} - rV = 0$$ | F. Black, M. Scholes, 1990 |

Sau đây là những giải thích vắn tắt về những phương trình tuyệt vời hình thành nên toán học và lịch sử nhân loại.

### 1. Định lý Pythagoras

Định lý này đặt nền tảng cho những hiểu biết của chúng ta về hình học. Nó biểu diễn mối quan hệ giữa các cạnh của một tam giác vuông trên mặt phẳng: Tổng bình phương độ dài 2 cạnh góc vuông, $$a$$ và $$b$$, bằng bình phương độ dài cạnh huyền $$c$$.

Theo một cách nào đó, mối quan hệ này phân biệt hình học Euclid với hình học phi Euclid. Ví dụ như một tam giác vuông vẽ trên mặt cầu thì không cần phải tuân theo định lý Pythagoras.

### 2. Hàm logarit

Hàm logarit là hàm ngược của hàm mũ. Logarit của 1 cơ số sẽ cho ta biết cần nâng cơ số đó lên lũy thừa bao nhiêu để được 1 số. Ví dụ: Logarit cơ số 10 của 1 là $$\log 1 = 0$$, vì $$1 = 10^0$$; $$\log 10 = 1$$, vì $$10 = 10^1$$; và $$\log 100 = 2$$, vì $$100 = 10^2$$.

Phương trình trong bảng $$\log ab = \log a + \log b$$, cho ta một ứng dụng hữu ích nhất của hàm logarit: biến tích thành tổng.

Cho đến khi có sự phát triển của máy tính điện tử, đây là một cách phổ biến nhất để nhân các con số lớn với nhau một cách nhanh chóng, giúp tăng tốc quá trình tính toán trong vật lý, thiên văn học và kỹ thuật.

### 3. Phép tính vi tích phân

Công thức đưa ra ở đây cho ta định nghĩa về đạo hàm trong giải tích. Đạo hàm sẽ đo tỷ lệ mà tại đó một đại lượng thay đổi. Ví dụ ta có thể xem vận tốc, hoặc tốc độ như đạo hàm của hàm vị trí – nếu bạn đi bộ với vận tốc 3 dặm/giờ thì sau mỗi giờ bạn đã thay đổi vị trí của mình 3 dặm.

Phần lớn khoa học đều quan tâm đến việc hiểu được mọi vật thay đổi như thế nào và phép tính đạo hàm và tích phân đóng vai trò trung tâm trong việc giúp các nhà toán học và các nhà khoa học tìm hiểu về sự thay đổi.

### 4. Định luật hấp dẫn

Định luật hấp dẫn của Newton mô tả lực hấp dẫn $$F$$ giữa hai vật thông qua một hằng số hấp dẫn $$G$$, khối lượng của hai vật $$m_1$$ và $$m_2$$ và khoảng cách giữa chúng $$r$$. Định luật Newton là một phần quan trọng trong lịch sử khoa học. Nó giải thích sự di chuyển của các hành tinh một cách hoàn hảo. Điều đáng chú ý là bản chất phổ quát của lực hấp dẫn không chỉ xuất hiện trên trái đất hay trong hệ mặt trời của chúng ta mà còn ở bất cứ đâu trong vũ trụ.

Định luật hấp dẫn của Newton đứng vững suốt 200 năm cho tới khi bị thuyết tương đối của Einstein thay thế.

### 5. Căn bậc hai của $$-1$$

Các nhà toán học luôn mở rộng ý tưởng về những con số thực sự là gì, đi từ số tự nhiên sang số âm, phân số, số thực. Căn bậc hai của $$-1$$, thường được viết là $$i$$, hoàn thành quá trình này, người ta đưa đến sự phát triển của số phức.

Trong toán học, số phức là một số rất đẹp. Mỗi phương trình đều có nghiệm phức. Ví dụ $$x^2 + 4 = 0$$ không có nghiệm thực nhưng lại có nghiệm phức là căn bậc hai của $$-4$$ hoặc người ta viết là $$\pm 2i$$. Các kỹ thuật vi tích phân có thể được mở rộng tới số phức, bằng cách này chúng ta có thể tìm ra sự đối xứng và tính chất đáng ngạc nhiên của những số phức. Các tính chất này làm cho số phức trở nên không thể thiếu trong điện tử và xử lý dữ liệu.

### 6. Công thức đa diện của Euler

Đa diện là dạng 3-chiều của đa giác, giống như hình lập phương. Các góc của một đa diện được gọi là đỉnh, các đoạn nối các đỉnh được gọi là cạnh, và các đa giác bao phủ nó được gọi là mặt.

Một hình lập phương có 8 đỉnh, 12 cạnh và 6 mặt. Nếu ta cộng số đỉnh với số mặt và trừ đi số cạnh, ta nhận được $$8 + 6 - 12 = 2$$.

Công thức Euler khẳng định rằng một đa diện có dáng điệu tốt, nếu bạn cộng các đỉnh và mặt với nhau sau đó trừ đi các cạnh bạn sẽ luôn nhận được kết quả là 2. Điều này sẽ đúng bất luận đa diện của bạn có 4, 8, 12, 20, hoặc bất kỳ số mặt nào.

Quan sát của Euler là một trong những ví dụ đầu tiên về cái gọi là bất biến tôpô – một số hoặc một tính chất nào đó chung cho một lớp các hình dạng tương tự nhau. Toàn bộ lớp các đa diện “đủ đẹp” đều thỏa mãn $$V + F - E = 2$$. Nhận xét trên cùng với lời giải của Euler cho bài toán những cây cầu ở Königsberg đã đặt nền móng cho việc phát triển ngành tôpô học, một hướng nghiên cứu trong toán học cần thiết trong vật lý hiện đại.

### 7. Phân phối chuẩn

Phân phối xác suất chuẩn, với đồ thị hình chuông quen thuộc rất phổ biến trong thống kê toán học.

Đường cong phân phối chuẩn được sử dụng trong vật lý, sinh học và khoa học xã hội để mô hình hóa các tính chất khác nhau. Một trong những lý do vì sao đường cong phân phối chuẩn xuất hiện thường xuyên như vậy là vì nó mô tả dáng điệu của một số lớn các quá trình độc lập.

![Đồ thị phân phối chuẩn](/public/pi/tap1-so09/figures/phan-phoi-chuan.svg)

### 8. Phương trình sóng

Đây là một phương trình vi phân, hay nói cách khác một phương trình mô tả cách thức một đặc tính biến đổi theo thời gian qua đạo hàm của nó. Phương trình sóng mô tả dáng điệu của các sóng, ví dụ như mô tả một dây đàn ghita dao động, các gợn sóng trên mặt nước sau khi ném một hòn đá xuống, hoặc ánh sáng phát ra từ một bóng đèn sợi đốt. Phương trình sóng là một phương trình vi phân xuất hiện khá sớm và các kỹ thuật để giải phương trình này cũng mở ra cánh cửa để hiểu về các phương trình vi phân khác.

### 9. Biến đổi Fourier

Biến đổi Fourier rất cần thiết để hiểu về các cấu trúc dạng sóng phức tạp hơn như tiếng nói người. Đối với một hàm sóng phức tạp, lộn xộn như bản ghi âm một người nói chuyện, biến đổi Fourier cho phép chúng ta phân chia hàm phức tạp này thành một tổ hợp của một số sóng đơn giản, giúp cho việc phân tích, tính toán trở nên dễ dàng hơn.

Biến đổi Fourier là trái tim của các ngành phân tích, xử lý tín hiệu hiện đại và nén dữ liệu.

### 10. Phương trình Navier - Stokes

Giống như phương trình sóng, đây cũng là một phương trình vi phân. Phương trình Navier - Stokes miêu tả dáng điệu của chất lỏng – nước chảy qua một ống, luồng khí thổi trên cánh máy bay, hoặc khói thuốc lá. Mặc dù chúng ta có lời giải xấp xỉ của phương trình Navier - Stokes để mô phỏng bằng máy tính tương đối tốt chuyển động của chất lưu, thì câu hỏi liệu có thể thiết lập lời giải chính xác về mặt toán học của những phương trình vẫn còn đang bỏ ngỏ (đây là một bài toán với giải thưởng 1 triệu đô la).

### 11. Phương trình Maxwell

Đó là một hệ bao gồm bốn phương trình vi phân mô tả dáng điệu và mối liên hệ giữa cường độ điện trường ($$E$$) và cường độ từ trường ($$H$$).

Phương trình Maxwell có vai trò trong điện từ học cổ điển giống như ba định luật về chuyển động và định luật vạn vật hấp dẫn của Newton trong cơ học cổ điển – chúng là nền tảng cho việc giải thích về cách hoạt động của điện từ ở mức độ thông thường. Tuy nhiên, ta sẽ thấy rằng vật lý học hiện đại dựa vào lời giải bằng cơ học lượng tử về điện từ học và giờ đây các phương trình đẹp đẽ này chỉ là một phép xấp xỉ hoạt động tốt ở quy mô thông thường.

![Điện từ](/public/pi/tap1-so09/figures/dien-tu-maxwell.svg)

### 12. Định luật thứ 2 về nhiệt động lực học

Định luật phát biểu rằng, trong một hệ kín, entropy ($$S$$) luôn giữ nguyên hoặc tăng lên. Nói một cách khái quát, Entropy nhiệt động lực học là thước đo mức độ hỗn loạn của một hệ thống. Một hệ thống khởi đầu ở một trạng thái có thứ tự, không đồng đều, ví dụ như một vùng nóng bên cạnh một vùng lạnh, sẽ luôn có xu hướng dần trở nên cân bằng, với nhiệt chuyển từ vùng nóng sang vùng lạnh cho đến khi phân bố đều.

Định luật thứ hai của nhiệt động lực học là một trong số ít các trường hợp trong vật lý mà thời gian có ý nghĩa. Hầu hết các quá trình vật lý đều có thể đảo ngược được – chúng ta có thể thực hiện các phương trình theo chiều ngược lại mà không làm xáo trộn mọi thứ. Tuy nhiên, định luật thứ 2 chỉ diễn ra theo chiều hướng này. Nếu chúng ta cho một viên đá lạnh vào một cốc cà phê nóng thì chúng ta luôn thấy viên đá tan chảy chứ không bao giờ thấy cà phê đông lại.

### 13. Thuyết tương đối

Einstein đã thay đổi hoàn toàn hướng nghiên cứu của vật lý với lý thuyết tương đối hẹp và lý thuyết tương đối rộng. Phương trình cổ điển $$E = mc^2$$ phát biểu rằng vật chất và năng lượng tương đương với nhau. Lý thuyết tương đối hẹp đưa ra những ý tưởng như tốc độ ánh sáng là giới hạn của tốc độ phổ quát, và những người di chuyển với tốc độ khác nhau có thời gian trôi qua khác nhau.

Lý thuyết tương đối rộng miêu tả trọng lực như là sự uốn cong và cuộn của chính không gian và thời gian, là thay đổi đáng kể đầu tiên đối với hiểu biết của chúng ta về trọng lực kể từ định luật của Newton. Thuyết tương đối rộng cũng đóng vai trò quan trọng đối với hiểu biết của chúng ta về nguồn gốc, cấu trúc và kết cục của vũ trụ.

### 14. Phương trình Schrödinger

Đây là phương trình chính trong cơ học lượng tử. Trong khi thuyết tương đối rộng giải thích về vũ trụ của chúng ta ở tầm vĩ mô thì phương trình này quyết định hoạt động của nguyên tử và các hạt hạ nguyên tử.

Cơ học lượng tử hiện đại và thuyết tương đối rộng là hai lý thuyết khoa học thành công nhất trong lịch sử. Tất cả các quan sát thực nghiệm mà chúng ta tiến hành cho tới nay đều hoàn toàn khớp với những dự đoán của những lý thuyết này. Cơ học lượng tử cũng cần thiết cho hầu hết các công nghệ hiện đại – công nghệ hạt nhân, các máy tính bán dẫn và lazer đều được xây dựng trên các hiện tượng lượng tử.

### 15. Lý thuyết thông tin

Phương trình 15 là phương trình entropy thông tin của Shannon. Cũng như phương trình entropy nhiệt động lực học ở trên, đây là một thước đo về tính hỗn độn. Trong trường hợp này nó đo nội dung thông tin của một thông điệp như một cuốn sách, một bức ảnh JPEG gửi qua mạng hoặc bất cứ thứ gì có thể được biểu diễn bằng biểu tượng. Entropy Shannon cho ta ước lượng về độ lớn tối thiểu của thông điệp sau khi nén để đảm bảo không bị mất nội dung.

Entropy Shannon đánh dấu khởi đầu cho việc nghiên cứu toán học về thông tin và các kết quả của ông đặc biệt quan trọng với cách thức chúng ta giao tiếp qua mạng ngày nay.

### 16. Lý thuyết hỗn loạn

Phương trình 16 là ánh xạ logistic của May. Nó mô tả một quá trình tiến hóa theo thời gian $$x_{t+1}$$, giá trị của một đại lượng $$x$$ nào đó ở thời điểm tiếp theo được cho bởi công thức ở bên vế phải của phương trình và phụ thuộc vào $$x_t$$, giá trị hiện tại của $$x$$, $$k$$ là một hằng số đã chọn. Với một giá trị nào đó của $$k$$, ánh xạ này có dáng điệu hỗn loạn nếu chúng ta bắt đầu bằng một giá trị ban đầu cụ thể nào đó của $$x$$ quá trình này sẽ tiến hóa theo một cách, nhưng nếu chúng ta bắt đầu bằng một giá trị ban đầu khác, ngay cả khi rất gần với giá trị đầu tiên, quá trình này sẽ tiến hóa theo một cách hoàn toàn khác. Chúng ta bắt gặp dáng điệu hỗn độn – dáng điệu nhạy cảm với điều kiện ban đầu – như thế trong rất nhiều lĩnh vực. Thời tiết là một ví dụ kinh điển – một thay đổi nhỏ về điều kiện khí quyển trong một ngày có thể dẫn đến các hệ thống thời tiết hoàn toàn khác trong vài ngày sau đó, điều này thường được gói gọn trong hình ảnh về một con bướm đập cánh ở lục địa này có thể gây ra một cơn bão ở một lục địa khác.

### 17. Phương trình Black - Scholes

Phương trình vi phân Black - Scholes mô tả cách các chuyên gia tài chính và các nhà giao dịch xác định giá của phái sinh. Phái sinh – các sản phẩm tài chính dựa trên các tài sản cơ sở khác, ví dụ như cổ phiếu – là một phần quan trọng của hệ thống tài chính hiện đại.

Phương trình Black - Scholes cho phép các chuyên gia tài chính tính toán giá trị của các sản phẩm tài chính dựa trên tính chất của phái sinh và tài sản cơ sở.

*(Bài đăng trên Business Insider UK, 12/3/2014)*
