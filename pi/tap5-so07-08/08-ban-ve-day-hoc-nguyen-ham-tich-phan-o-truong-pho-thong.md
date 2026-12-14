---
layout: pi_article
issue_slug: "tap5-so07-08"
volume: 5
issue: "7-8"
year: 2021
slug: "08-ban-ve-day-hoc-nguyen-ham-tich-phan-o-truong-pho-thong"
section: "Diễn đàn Dạy và Học Toán"
title: "Bàn về dạy học nguyên hàm, tích phân ở trường phổ thông"
author: "Trần Cường – Lưu Bá Thắng"
pages: "55–60"
lang: vi
permalink: /pi/tap5-so07-08/08-ban-ve-day-hoc-nguyen-ham-tich-phan-o-truong-pho-thong/
---

*Trần Cường (Khoa Toán – Tin, ĐHSP Hà Nội) — Lưu Bá Thắng (Khoa Toán, THPT chuyên ĐHSP Hà Nội).*

## 1. Tích phân là gì?

Các danh từ, thuật ngữ toán học chúng ta dùng ngày nay nói riêng, các danh từ khoa học nói chung, phần lớn là do học giả Hoàng Xuân Hãn đặt ra trong [3]. Các thuật ngữ khoa học mà giáo sư đặt ra hầu hết xuất phát từ tiếng Pháp, theo một trong ba phương sách: dùng tiếng thông thường, dùng tiếng phiên âm và phương sách gốc Nho, tức là chữ Trung Hoa mà đọc theo lối ta.

Từ chữ *analyse* trong tiếng Pháp có ý chia, nhưng dùng ra có nhiều nghĩa gần nhau. Nghĩa triết học: luận lý đi từ kết quả đến nguyên nhân được dùng chữ *phân giải*. Nghĩa thứ hai là chia rẽ ra từng phần, đặt tên là *phân tích*. Nghĩa thứ ba thuộc về toán học bao hàm hết cả các môn khảo cứu về biến số và hàm số. Từ ba nghĩa ấy, GS Hoàng Xuân Hãn chuyển ngữ thành **giải tích**.

Từ chữ *primitive* có hàm ý đầu, trước, nguyên nên được đặt là **nguyên hàm**, ý chỉ hàm nguyên thủy. Còn chữ *intégral* được dịch là **tích phân**: chữ *tích* nằm trong từ *tích lũy*, còn chữ *phân* có nghĩa các phần được phân chia. Như vậy tích phân có thể hiểu đơn giản là *gộp lại những phần được chia nhỏ*.

Tích phân ngày nay là một danh từ, trong toán phổ thông, vừa chỉ một phương pháp vừa chỉ một khái niệm.

### Khái niệm tích phân

Tích phân nhận giá trị là một số thực: cũng như một địa chỉ phải đủ đường, ngõ, số nhà, ta cần biết hàm số, cận dưới, cận trên mới xác định được tích phân, đọc là tích phân từ $$a$$ đến $$b$$ của hàm $$f$$:

$$I = \int_a^b f(x)\,dx.$$

Những ký hiệu *"rắc rối"* của tích phân có nghĩa gì? Thực ra như mọi danh từ khoa học bắt nguồn từ ngôn ngữ tự nhiên, các ký hiệu cũng không hề vô nghĩa, chúng phản ánh nhiều thông tin thú vị:

- Dấu tích phân $$\int$$ mà Leibniz giới thiệu chính là chữ S trong *summa*, tiếng Latin nghĩa là *"tổng"*;
- Cứ lấy một điểm trong đoạn $$[a, b]$$, dóng thẳng tới đồ thị thì được chiều cao $$f(x)$$;
- Một đoạn thẳng dài $$dx$$ chứa điểm vừa nói mà ta lấy làm đáy thì sẽ cùng với chiều cao tạo thành một hình chữ nhật;
- Như vậy tích $$f(x)\,dx$$ ám chỉ diện tích một hình chữ nhật. Vẽ đủ một số các hình chữ nhật ta có cả một *"dàn giáo"* dựng trên $$Ox$$, chống đỡ đường cong $$y = f(x)$$.

![Mô tả trực quan tích phân và phương pháp Cavalieri](/public/pi/tap5-so07-08/figures/integral-riemann-cavalieri.svg)

Nếu được giải thích đúng cách hoặc, tốt hơn, được tham gia *"thiết kế dàn giáo"* nói trên, có thể tin rằng hầu hết học sinh phổ thông, không cần có tư chất gì đặc biệt, đều có thể hiểu tích phân cho tới mức (5) dưới đây:

1. Ký hiệu tích phân loằng ngoằng kia thực ra ám chỉ **tổng diện tích các hình chữ nhật** *"tựa trên"* trục hoành và *"chống đỡ"* đường cong;
2. Tổng này cho giá trị gần đúng của diện tích hình thang cong;
3. Muốn tăng độ chính xác, phải làm cho các hình chữ nhật *"mỏng lại"* theo bề ngang;
4. Cách làm này tuy hiệu quả trong thực tiễn nhưng không bao giờ cho phép tìm được giá trị đúng tuyệt đối của diện tích hình thang *"bực sự"* cong;
5. Muốn có giá trị chính xác và/hoặc một công thức cho phép sử dụng trong những tình huống tương tự, chỉ có cách phải học giải tích toán cho cẩn thận cặn kẽ.

Chỉ rất ít trong số những học sinh này — những người sẽ trở thành kỹ sư xây dựng, chuyên gia phân tích rủi ro, giáo viên toán, hay nhà toán học tương lai — cần đạt tới mức độ (6):

6. Cụ thể, phải tính thông thạo nguyên hàm, tích phân bằng các phương pháp khác nhau, hiểu bản chất của tích phân để nhận ra tích phân trong những tình huống có thể gặp trong kỹ thuật, kinh tế, đời sống.

### Phương pháp tích phân

Hiểu tích phân là một phương pháp tư duy và ứng dụng ý tưởng phục vụ cuộc sống thường ngày sau này, thì phương pháp tích phân của toán cực kỳ trong sáng, giản dị, tự nhiên và hữu ích: *cái to không thể ước lượng, đánh giá trực tiếp thì ta chia nó thành nhiều cái nhỏ đã biết hoặc dễ làm hơn, rồi gộp cả lại là xong*.

> *"Chúa trời không quan tâm tới khó khăn của các nhà toán học, Người tính tích phân một cách thực nghiệm."* — Albert Einstein (1942).

Hiểu theo cách này, có thể tự hào cho rằng Trạng Lường Lương Thế Vinh (1441–1496) của chúng ta cũng đã dùng phương pháp tính tích phân để cân voi trong cuộc thách đố với sứ Tàu gian xảo [4, tr. 37].

Về mặt đảm bảo mục tiêu dạy học tích phân, các thầy cô giáo hoàn toàn có thể yên tâm nếu học sinh có thể:
- *(i)* Hiểu được tích phân là tích lũy các phần đã được chia nhỏ;
- *(ii)* Làm được việc tính diện tích một số hình phức tạp bằng cách chia nhỏ nó ra thành các hình đơn giản rồi gộp lại;
- *(iii)* Hiểu được rằng, làm như vậy đã đủ dùng trong thực tiễn nhưng chưa làm *"vừa lòng"* các nhà toán học khó tính. Các nhà toán học muốn tính chính xác tích phân, họ chỉ còn cách chuyển tổng tích phân qua giới hạn.

## 2. Lịch sử hình thành phép tính tích phân

Theo [5], mầm mống của môn giải tích xuất hiện sớm nhất từ các nghịch lý của Zeno. Để giải quyết những nghịch lý này, người Hy Lạp cổ đại phát triển phương pháp vét kiệt (*method of exhaustion*), đỉnh cao là Archimedes (khoảng 287–212 TCN). Ông đã tính được diện tích hình tròn bằng cách kẹp giữa đa giác đều nội tiếp và ngoại tiếp tới 96 cạnh.

Phương pháp của Cavalieri (1598–1647) đề cập tới việc tính diện tích, thể tích các hình bằng cách xem chúng như hợp của một số rất lớn (tới vô hạn) những lát cắt rất mỏng, rồi sắp xếp theo một thứ tự khác để đưa về hình đã biết cách đo: chẳng hạn so sánh thể tích khối bán cầu với hiệu thể tích khối trụ và khối nón ($$V_{\text{bán cầu}} = V_{\text{khối trụ}} - V_{\text{khối nón}}$$).

Vi phân và đạo hàm được sử dụng khi nghiên cứu tiếp tuyến của đường cong phẳng bởi Fermat (1607–1665), Descartes (1596–1650) cũng như khi tính toán các đại lượng tức thời bởi Newton (1643–1727), Leibniz (1646–1716), Bernoulli J. (1667–1748). Tuy nhiên Newton–Leibniz đã dùng đạo hàm, vô cùng bé một cách khá *"vô tư"* khi phép tính giới hạn chưa được định nghĩa chính xác. Phải đến Cauchy (1789–1857), Bolzano (1781–1848), Weierstrass (1815–1897) và cuối cùng là Dedekind (1831–1916) với lát cắt số thực, nền tảng giải tích cổ điển mới thực sự chặt chẽ.

Như vậy, trong lịch sử phát triển, người ta tính tích phân rồi đạo hàm, vi phân một cách thực nghiệm trước, rồi mới phát minh ra giới hạn và định nghĩa chặt chẽ số thực. Ngày nay trong những giáo trình hiện đại, do ảnh hưởng của Bourbaki và *Toán học mới*, trình tự bị đảo ngược: lớp 7 học số thực, lớp 11 học giới hạn rồi đạo hàm, lớp 12 học nguyên hàm rồi mới đến tích phân qua công thức Newton–Leibniz.

> *"Nếu như Newton và Leibniz biết rằng các hàm liên tục không nhất thiết phải có đạo hàm thì phép tính vi phân sẽ không bao giờ được sáng tạo nên."* — Émile Picard (1905).

## 3. Tính tích phân nhờ công cụ tính toán

Nếu như trước đây học sinh lớp 12 bắt buộc phải làm hàng trăm bài tập tính tích phân với đủ mọi kỹ thuật biến đổi vi phân, đổi biến hay tích phân từng phần (như mẹo tính $$\int_0^{\pi/2} \frac{\sin x}{\sin x + \cos x}\,dx$$ bằng phép đổi biến $$t = \frac{\pi}{2} - x$$), thì ngày nay với máy tính bỏ túi, ứng dụng PhotoMath trên điện thoại hay các hệ thống CAS trực tuyến như Symbolab, WolframAlpha, hầu như mọi tích phân xác định hay nguyên hàm thông thường đều có thể tính ra chỉ trong tích tắc.

Điều này đặt ra câu hỏi lớn: liệu việc luyện tính hàng trăm tích phân, thuộc nhớ hàng chục công thức chỉ để đối phó với các kỳ thi dẫn đến *"ghét"* toán có còn phù hợp?

## 4. Dạy Nguyên hàm – Tích phân để làm gì?

Là người trong nghề, các tác giả thảo luận và thống nhất rằng: sẽ hài lòng nếu học sinh — khi sau này không làm các nghề trực tiếp liên quan tới toán — học tích phân đạt được đến các mức (1)–(5), thế là đã có chút *"văn hóa toán"* khi học tích phân rồi.

Về kỹ năng, trong khuôn khổ trường lớp, học trò nên:
- **(a)** Nhận biết được nguyên hàm chính là hàm diện tích nhờ hoạt động trải nghiệm với sự hỗ trợ của phần mềm chuyên dụng;
- **(b)** Trải nghiệm được các tính chất với hàng loạt ví dụ được tính toán bằng phần mềm;
- **(c)** Nhận ra liên hệ giữa tính chất của hàm với tính chất hình học của đồ thị;
- **(d)** Biết dùng phần mềm (máy tính bỏ túi) để đối chiếu kết quả;
- **(e)** Trả lời được những câu hỏi định tính cần hiểu bản chất hơn là tính toán phức tạp;
- **(f)** Tính được một số tích phân đơn giản bằng công thức Newton–Leibniz để tính diện tích, thể tích một số hình đơn giản.

Luyện tập vừa đủ các dạng đơn giản và tăng cường bài tập liên môn, thực tiễn sẽ giúp học sinh phát triển tư duy thuật toán, tư duy hàm, khả năng suy đoán, tưởng tượng và các năng lực toán học cốt lõi.

## 5. Thay lời kết

Dạy học phát triển năng lực, tiêu chí quan trọng nhất để đánh giá là: *khi học, học sinh được làm gì; học xong thì học sinh làm được gì và trở thành người như thế nào?* Chúng tôi đề xuất một chuỗi hoạt động dạy Nguyên hàm – Tích phân theo thứ tự:

1. Tiếp cận khái niệm tích phân bằng hoạt động trải nghiệm đo đạc diện tích một hình phẳng;
2. Dạy kiến thiết khái niệm nguyên hàm bằng cách giao nhiệm vụ cho học sinh tự xây dựng nên họ nguyên hàm thông qua công thức $$S(x)$$ của hàm diện tích rồi kiểm nghiệm $$S'(x) = f(x)$$;
3. Dạy công thức Newton–Leibniz như một giải pháp cho vấn đề tìm diện tích chính xác;
4. Dạy ứng dụng của tích phân.

## Tài liệu tham khảo

1. David Bressoud, Imène Ghedamsi, Victor Martinez-Luaces and Günter Toerner, *Teaching and Learning of Calculus*, ICME-13 Topical Surveys, Springer, 2016.
2. Nguyễn Tiến Dũng, *Học toán và dạy toán như thế nào*, Tủ sách Sputnik, sách điện tử SE002, 2015.
3. Hoàng Xuân Hãn, *Danh từ khoa học*, NXB Trường Thi, Sài Gòn, 1946.
4. Lê Hải Châu, *Lương Thế Vinh — Trạng Lường*, NXB Giáo dục, 1996.
5. Nguyễn Thủy Thanh, *Lịch sử giải tích giản yếu*, NXB Giáo dục, 2008.
6. S. Rasslan and D. Tall, "Definitions and images for the definite integral concept," *Proceedings of the 26th Conference of the International Group for the Psychology of Mathematics Education*, Norwich, UK, 2002.
