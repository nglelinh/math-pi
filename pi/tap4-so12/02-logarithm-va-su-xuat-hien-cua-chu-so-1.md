---
layout: pi_article
issue_slug: "tap4-so12"
volume: 4
issue: 12
year: 2020
slug: "logarithm-va-su-xuat-hien-cua-chu-so-1"
section: "Quán Toán"
title: "Logarithm và sự xuất hiện của chữ số 1"
author: "Phùng Hồ Hải (Viện Toán học Việt Nam)"
pages: "8-10"
lang: vi
permalink: /pi/tap4-so12/logarithm-va-su-xuat-hien-cua-chu-so-1/
---

*Ghi chép tại lớp học MathCircle dành cho học sinh lớp 6–7.*

**Đề tài: Có bao nhiêu con số trên các trang báo bắt đầu bằng chữ số $$1$$?**

Thầy giáo đề nghị học sinh thống kê thử. Lớp được chia thành các nhóm $$2$$ người, mỗi nhóm được phát một tờ báo khổ to, trong nhóm một bạn đánh dấu còn bạn kia ghi số liệu.

Các em học sinh làm vượt mức yêu cầu, thống kê luôn cả các số bắt đầu bằng chữ số $$2, 3, 4$$. Kết quả nằm ngoài sự chờ đợi của mọi người. Trong số $$6$$ nhóm, $$5$$ nhóm cho kết quả: tỷ lệ các số có chữ số $$1$$ ở đầu là $$30\%$$!

– Không thể tin được! Một bạn kêu lên. Đây chắc chắn là tình cờ!

Tuy nhiên, một số khác trầm hơn. Thực tế là trên mỗi trang báo có tới năm đến bảy chục con số, $$6$$ nhóm làm song song trên $$6$$ tờ báo khác nhau. Khó mà nói rằng đó là tình cờ. Thầy giáo đề nghị các bạn tiếp tục với các con số $$2, 3, 4$$. Kết quả là tỷ lệ xuất hiện của chúng giảm dần được thể hiện rõ trong ghi chép của hầu hết các nhóm, dù vẫn có một vài ngoại lệ.

– Không thể tin được! “Phần tử nghi ngờ của lớp” lại hét lên. Tại sao? Tại sao? “Phần tử nghi ngờ” chuyển dần thành “Phần tử quá khích”.

– Thầy sẽ giải thích cho cả lớp, nhưng để hiểu chúng ta cần một số kiến thức. Hôm nay hết giờ rồi.

Suốt một tháng sau đó, vào mỗi buổi học “phần tử nghi ngờ” của lớp lại nhắc về “món nợ” đó của thầy.

## Logarithm

Hôm nay thầy sẽ giới thiệu về logarithm. Đầu tiên ta học về số mũ. Các bạn biết $$2^n$$ chứ? Cả lớp đều biết. Rất tốt.

– Vậy thì $$2^m$$ nhân $$2^n$$ bằng mấy?

– $$2^{m+n}$$! Cả lớp trả lời.

– Có bạn nào biết $$2^{\frac{1}{2}}$$ bằng mấy không?

– Căn $$2$$, sau một hồi suy nghĩ có bạn trả lời.

– Đúng vậy, vì theo quy tắc nhân lũy thừa ở trên thì

$$2^{\frac{1}{2}} \times 2^{\frac{1}{2}} = 2^{\frac{1}{2} + \frac{1}{2}} = 2^1 = 2.$$

– Ta cũng sẽ có $$2^{\frac{1}{3}}$$ bằng căn bậc $$3$$ của $$2$$, và tổng quát $$2^{\frac{1}{n}}$$ bằng căn bậc $$n$$ của $$2$$. Thế còn $$2^{\frac{m}{n}}$$ thì sao?

– ...

– Ta lại dùng quy tắc nhân ở trên và thấy rằng $$2^{\frac{m}{n}}$$ hoặc là bằng căn bậc $$m$$ của $$2^n$$ hoặc là bằng lũy thừa cấp $$n$$ của $$2^{\frac{1}{m}}$$. Thầy giáo nói. *(Lưu ý: theo quy tắc vừa nêu thì $$2^{\frac{m}{n}}$$ bằng căn bậc $$n$$ của $$2^m$$ hoặc lũy thừa bậc $$m$$ của $$2^{\frac{1}{n}}$$.)*

Như vậy chúng ta có thể nâng $$2$$ lên lũy thừa cấp là một số hữu tỷ. Thế còn lũy thừa với số mũ là một số bất kỳ thì sao? Chẳng hạn số $$\pi$$? Cái này rất khó, thực ra là không thể làm được. Chúng ta chỉ có thể tính được xấp xỉ nó thôi. Chẳng hạn nếu $$\pi$$ được xấp xỉ là $$3{,}1415$$ thì ta có thể xấp xỉ $$2^\pi$$ là

$$2^3 \times 2^{\frac{1}{10}} \times 2^{\frac{4}{100}} \times 2^{\frac{1}{1000}} \times 2^{\frac{5}{10000}}.$$

– Các bạn có thấy rằng $$2$$ nâng lên lũy thừa một số rất bé thì sẽ được kết quả rất gần $$1$$ không?

– Ồ, tại sao vậy?

– Cái này thì phải thử bằng máy tính thôi.

Một bạn có máy tính hiện đại và sau khi thử thì thấy quả đúng như vậy $$2^{0{,}000000000000001} = 1$$ – máy tính trả lời.

– Cái này là vì máy tính có sai số! Một bạn nói.

– Đúng vậy. Thầy giáo đồng tình. Chúng ta thấy rằng số $$2^\pi$$ tồn tại nhưng không tính chính xác được nó, và nói chung đối với mọi số $$x$$ thì ta đều chỉ tính được một cách gần đúng số $$2^x$$.

– Bây giờ giả sử $$2^x = a$$. Khi đó ta sẽ viết

$$\log_2(a) = x,$$

và đọc là “logarithm (lô–ga–rít) cơ số $$2$$ của $$a$$ bằng $$x$$”. Bài toán thế này nhé.

*Nếu $$\log_2(a) = x$$ và $$\log_2(b) = y$$ thì $$\log_2(ab)$$ bằng mấy?*

Lớp chia thành hai phe. Một phe bảo bằng “$$x + y$$” và một phe bảo bằng “$$xy$$”. Tất nhiên phe “tổng” thắng. Một bạn lên bảng trình bày lời giải chi tiết:

Nếu $$\log_2(a) = x$$ thì $$2^x = a$$, nếu $$\log_2(b) = y$$ thì $$2^y = b$$. Vậy $$ab = 2^{x+y}$$. Từ đó $$\log_2(ab) = x + y$$.

Tuy nhiên sau hưng phấn ban đầu với một khái niệm mới, có một “Kẻ bi quan” đặt câu hỏi: nhưng mà logarithm dùng để làm gì? (Đây là câu hỏi mà thầy giáo thích nhất). Thầy trả lời:

– Logarithm được người ta đưa ra để làm phép nhân cho nhanh. Chẳng hạn muốn tính $$a$$ nhân $$b$$ người ta tính $$\log_2(a)$$ và $$\log_2(b)$$ sau đó cộng lại, từ đó tính ngược ra được $$ab$$. Ngày trước người ta in những tập sách dày trong đó toàn các bảng tra logarithm, thường là theo cơ số $$10$$ hoặc cơ số $$e$$, ($$e = 2{,}71\dots$$). Ngoài ra người ta còn phát minh ra một dụng cụ gọi là thước logarithm dùng để nhân. Bây giờ thì không còn ai dùng nữa vì đã có máy tính.

Câu trả lời không thuyết phục được “Kẻ bi quan”, một lát sau bạn lại thắc mắc “nhưng mà logarithm dùng để làm gì?”

– Chúng ta sẽ dùng logarithm để giải thích tại sao xác suất chữ số $$1$$ đầu tiên trong các con số trên báo lại là $$30\%$$. Thầy giáo nói.

– Chúng ta ấn tượng rằng xác suất xuất hiện các chữ số $$1, 2, 3, 4, \dots$$ trong các con số phải bằng nhau, bởi vì chẳng hạn nếu giới hạn các số bé hơn một ngàn, hay một triệu, hay một tỉ,... thì tỷ lệ xuất hiện các chữ số $$1, 2, 3, 4, \dots$$ gần bằng nhau. Tuy nhiên câu hỏi đặt ra là tại sao lại giới hạn trong một ngàn, một triệu, một tỉ mà không phải là hai ngàn, hai triệu, hai tỉ, hoặc ba ngàn, ba triệu, ba tỉ. Nói cách khác, trong trường hợp này chúng ta không thể giới hạn một cách tùy tiện tập vô hạn được. Bởi vì để tính xác suất chúng ta cần xác định tập hợp các khả năng một cách khách quan, tập này thường được gọi là tập (các) mẫu. Việc ta hạn chế như trên làm mất tính khách quan. Vậy ta phải đưa ra một cách khác để mô tả tập các mẫu. Ta hãy phân tích điều kiện, chẳng hạn, khi nào thì một số được bắt đầu bằng chữ số $$5$$ (để thuận tiện, ta sẽ chỉ xét các số tự nhiên).

Một số $$a$$ bắt đầu bằng chữ số $$5$$ nếu

$$5 \times 10^k \le a < 6 \times 10^k,$$

với $$k$$ là một số nguyên nào đó.

Từ đó nếu lấy logarithm cơ số $$10$$ (viết tắt là $$\log$$) cả hai vế ta sẽ có

$$\log(5 \times 10^k) \le \log(a) < \log(6 \times 10^k),$$

hay là

$$\log(5) + k \le \log(a) < \log(6) + k.$$

Như vậy yếu tố quyết định xem chữ số đầu tiên của $$a$$ có là $$5$$ hay không chính là phần lẻ của $$\log(a)$$ có nằm giữa $$\log(5)$$ và $$\log(6)$$ hay không.

Các bạn học sinh hoàn toàn đồng ý. Và sau khi cả lớp cùng dùng máy tính để tính $$\log(1)$$, $$\log(2)$$, ... thì mọi chuyện đã rõ ràng:

$$\begin{aligned}
\log(1) &= 0 & \log(2) &= 0{,}30 \\
\log(3) &= 0{,}47 & \log(4) &= 0{,}60 \\
\log(5) &= 0{,}69 & \log(6) &= 0{,}77 \\
\log(7) &= 0{,}84 & \log(8) &= 0{,}90 \\
\log(9) &= 0{,}95.
\end{aligned}$$

Mọi người đều thấy tại sao chữ số $$1$$ lại hay xuất hiện đầu tiên trong một con số nhất.

> Người đầu tiên phát hiện ra quy luật phân bố chữ số đầu tiên trong các con số là nhà khoa học người Mỹ gốc Canada Simon Newcomb (1835–1909). Ông nhận thấy rằng trong các cuốn tra cứu logarithm, các trang đầu (chứa những số bắt đầu bằng $$1$$) bị mòn nhiều hơn các trang khác, có nghĩa là những số này được tra cứu nhiều hơn. Newcomb đề xuất định luật rằng: xác suất để một số $$N$$ xuất hiện như là những chữ số đầu tiên trong một con số bằng $$\log(N + 1) - \log N$$. Năm 1938, một kỹ sư điện và nhà vật lý người Mỹ tên là Frank Albert Benford Jr. (1883–1948) khám phá lại định luật này. Ông đã khảo sát nó với hơn $$20$$ ngàn ví dụ. Từ đó nó mang tên *Định luật Benford*.
