---
layout: pi_article
issue_slug: "tap3-so09"
volume: 3
issue: 9
year: 2019
slug: "ham-so-va-anh-xa"
section: "Học cùng Pi"
title: "Hàm số và ánh xạ"
author: "A. N. Kolmogorov (Phùng Hồ Hải dịch)"
pages: "33–40"
lang: vi
permalink: /pi/tap3-so09/ham-so-va-anh-xa/
---

*A. N. Kolmogorov*
*(Người dịch: Phùng Hồ Hải — Viện Toán học Việt Nam)*[^1]

> **Lời người dịch.** A. N. Kolmogorov (1903–1987) là một trong những nhà toán học xuất sắc nhất của thế kỷ XX. Cùng với nhà vật lý I. K. Kikoin ông đóng vai trò chính trong việc xuất bản tạp chí *Kvant*. Đây là một phần trong các hoạt động của ông nhằm hoàn thiện hệ thống giáo dục toán học Xô-viết, bao gồm việc cải cách chương trình giáo dục toán học, xây dựng các trường chuyên toán–lý cho học sinh phổ thông có đam mê về toán và vật lý, tổ chức các kỳ thi Olympic, xuất bản các chuyên san và nhiều hoạt động khác. Mục tiêu của Kolmogorov khi xuất bản tạp chí *Kvant* là *"tạo cơ hội cho các học sinh, bất kể vùng miền nào, làm quen với những kiến thức toán–lý đầy hấp dẫn, để thức tỉnh tình yêu khoa học trong các em"*.
>
> Bài viết này của A. N. Kolmogorov được đăng trong số đầu tiên của *Kvant* năm 1970. Nó không hướng đến những nghiên cứu bậc cao của Toán học mà chỉ góp ý về những gì các học sinh đang được học ở trường. Chúng tôi xin trân trọng giới thiệu bài viết này tới các em học sinh và các thầy cô giáo.

Bài viết này giải thích ý nghĩa hiện đại và khái quát của từ "hàm". Đây không phải là một bài báo để đọc giải trí: nó yêu cầu người đọc tập trung chú ý tới từng chữ, dù không yêu cầu một nội dung kiến thức đặc biệt nào, phù hợp với nội dung chương trình Trung học Phổ thông.

### 1. Giới thiệu

Với câu hỏi "Hàm số là gì?" các học sinh phổ thông thường trả lời: "Hàm số có thể được cho bằng bảng biểu, đồ thị hoặc công thức". Tất nhiên đây không phải là định nghĩa. Nhưng các em học sinh, thường bỏ qua việc phát biểu định nghĩa rõ ràng mà đi thẳng tới việc mô tả việc làm thế nào để cho một hàm số, cũng không phải hoàn toàn sai. Toán học không thể bắt đầu bằng các định nghĩa. Khi phát biểu định nghĩa của một khái niệm nào đó, chúng ta không thể tránh khỏi việc sử dụng những khái niệm khác nào đó. Chừng nào chúng ta còn chưa hiểu một số khái niệm, chúng ta chưa thể khởi động được và không thể phát biểu bất cứ định nghĩa nào. Vì thế việc trình bày mọi lý thuyết toán học bắt đầu bởi việc chấp nhận một số *khái niệm căn bản* mà không định nghĩa. Sử dụng chúng, ta đôi lúc có thể phát biểu định nghĩa của những khái niệm phát sinh sau đó.

Làm thế nào để con người giải thích cho nhau việc mình hiểu những khái niệm căn bản? Để làm điều đó không có cách nào khác hơn là giải thích thông qua các ví dụ và việc mô tả tường tận các tính chất đặc trưng của sự vật cần xác định. Những mô tả này có thể không thật chi tiết, cặn kẽ và đầy đủ. Nhưng dần dần ý nghĩa của khái niệm sẽ được mô tả với độ rõ ràng cần thiết. Và bây giờ chúng ta sẽ đi tới khái niệm *hàm số*, coi nó như một trong những khái niệm toán học căn bản, không nằm trong một định nghĩa hình thức nào.[^2]

### 2. Ví dụ về hàm số và ánh xạ

**Ví dụ 1.** Chúng ta sẽ dùng các chữ cái $$x$$ và $$y$$ để ký hiệu các số thực. Dấu $$\sqrt{\phantom{x}}$$ ký hiệu phép tính khai căn bậc hai số học. Đẳng thức

$$y = \sqrt{1 - x^2} \qquad (1)$$

biểu thị các điều kiện sau được thỏa mãn

$$x^2 \le 1, \quad y \ge 0, \quad x^2 + y^2 = 1. \qquad (2)$$

Các điểm trên mặt phẳng tọa độ với tọa độ thỏa mãn các điều kiện này lập thành một nửa đường tròn, biểu thị bởi đường liền nét trong Hình 1.

![Nửa đường tròn đơn vị trên](/public/pi/tap3-so09/figures/p34-hinh1-nua-duong-tron.svg)

*Hình 1*

![Đồ thị hàm giá trị tuyệt đối](/public/pi/tap3-so09/figures/p34-hinh2-gia-tri-tuyet-doi.svg)

*Hình 2*

Hình 1 cho ta những ấn tượng sau, mà các bạn có thể chứng minh chúng bằng phương pháp đại số thuần túy:

1) công thức (1) cho phép với mọi $$x$$, thỏa mãn điều kiện

$$-1 \le x \le 1, \qquad (3)$$

tính giá trị tương ứng của $$y$$, giá trị này thỏa mãn điều kiện

$$0 \le y \le 1; \qquad (4)$$

2) với mỗi $$y$$ thỏa mãn bất đẳng thức (4), tồn tại ít nhất một giá trị $$x$$ sao cho khi lắp vào công thức (1) sẽ cho ta $$y$$.

Người nói công thức (1) xác định một *ánh xạ* từ tập các số $$x$$, thỏa mãn bất đẳng thức (3), lên tập các số $$y$$, thỏa mãn bất đẳng thức (4). Trong toán học người ta thường sử dụng mũi tên để ký hiệu ánh xạ. Ánh xạ mà ta đang nói đến có thể được biểu diễn như sau:

$$x \longmapsto \sqrt{1 - x^2}. \qquad (5)$$

Chẳng hạn,

$$\left.\begin{aligned}
-1 &\longrightarrow \sqrt{1 - (-1)^2} = 0, \\
-\frac{4}{5} &\longrightarrow \sqrt{1 - \left(-\frac{4}{5}\right)^2} = \frac{3}{5}, \\
\frac{3}{5} &\longrightarrow \sqrt{1 - \left(\frac{3}{5}\right)^2} = \frac{4}{5}, \\
0 &\longrightarrow \sqrt{1 - 0^2} = 1.
\end{aligned}\right\} \qquad (6)$$

Các bạn có thể nhận thấy rằng: ánh xạ được xác định hoàn toàn nếu:

a) cho trước tập $$E$$ mà từ đó có ánh xạ;

b) với mỗi phần tử $$x$$ của tập $$E$$ xác định được phần tử $$y$$ ứng với $$x$$.

Tập hợp tất cả các giá trị của $$y$$ được ký hiệu là $$M$$. Trong Ví dụ 1, $$E$$ là tập các số thỏa mãn điều kiện (3), còn $$M$$ là tập các số thỏa mãn điều kiện (4).[^3]

**Ví dụ 2.** Quy tắc

a) $$x \longmapsto \sqrt{x^2}$$,

b) $$x \longmapsto \begin{cases} x, & \text{nếu } x \ge 0, \\ -x, & \text{nếu } x < 0 \end{cases}$$

xác định cùng một ánh xạ

$$x \longmapsto \lvert x \rvert \qquad (7)$$

từ các số thực $$x$$ tới giá trị tuyệt đối của chúng. Ánh xạ (7) biến tập các số thực

$$\mathbb{R} = (-\infty, \infty)$$

vào tập hợp

$$\mathbb{R}_+ = [0, \infty)$$

các số không âm.

Các ánh xạ trên tập số cũng được gọi là *hàm số*. Ta sẽ viết ánh xạ (5) như thế này:

$$f(x) = \sqrt{1 - x^2}, \qquad (8)$$

còn ánh xạ (7) có dạng

$$f(x) = \lvert x \rvert. \qquad (9)$$

Các giá trị cụ thể của hàm số (8) biểu diễn trong các công thức ở (6), được viết ở dạng:

$$f(-1) = 0, \quad f\left(-\frac{4}{5}\right) = \frac{3}{5}, \quad f\left(\frac{3}{5}\right) = \frac{4}{5}, \quad f(0) = 1.$$

Tập các số thực là miền xác định của hàm (9). Tập các số thực không âm $$\mathbb{R}_+$$ là miền giá trị hàm này.

**Ví dụ 3.** Petya, Kolya, Sasha, Volodya sống trong một phòng của ký túc xá. Vào tháng Hai, các bạn đó thực hiện đồ thị trực nhật như sau:

| Ngày | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | ... | 28 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Petya** | | x | | | x | | | | | | | | | | |
| **Kolya** | x | | | | | | x | | | | | | | | |
| **Sasha** | | | | x | | | | x | | | | | | | x |
| **Volodya** | | | x | | | x | | | x | | | | | | |

Có thể nhận ra ngay điểm tương đồng của bảng này với đồ thị của hàm số đã được học ở trường. Mối liên quan ở đây có ý nghĩa logic gì không? Liệu có phải các bạn học sinh đã thiết lập một ánh xạ từ một tập hợp sang tập hợp khác, nghĩa là xác định một hàm số nào đó? Liệu có phải các bạn ấy đã vẽ đồ thị của một hàm số?

### 3. Khái niệm khái quát về ánh xạ

Chúng ta gọi phép tương ứng các phần tử từ tập $$E$$ vào các phần tử của tập $$M$$, trong đó, mỗi phần tử của $$E$$ được cho tương ứng với duy nhất một phần tử của $$M$$, là một *ánh xạ* từ $$E$$ vào $$M$$. Tập $$E$$ được gọi là *miền xác định* còn tập $$M$$ được gọi là *miền giá trị* của ánh xạ.

Chúng ta sẽ phân biệt ánh xạ từ $$E$$ *vào* $$M$$ với ánh xạ từ $$E$$ *lên* $$M$$. Nếu chúng ta chỉ biết rằng giá trị của $$f$$ luôn nằm trong $$M$$, nhưng không khẳng định được rằng mọi phần tử của tập này là giá trị của $$f$$, thì người ta nói rằng hàm $$f$$ ánh xạ miền xác định $$E$$ của mình *vào* tập $$M$$, hoặc là, ánh xạ $$f$$ là ánh xạ từ tập $$E$$ *vào* tập $$M$$.

Khi nói về ánh xạ $$f$$ từ tập $$E$$ *lên* tập $$M$$ chúng ta luôn hiểu rằng mỗi phần tử $$y$$ từ tập $$M$$ là giá trị của $$f$$ tại ít nhất một giá trị của biến $$x$$.

![Ánh xạ từ E lên M và ánh xạ từ E vào M](/public/pi/tap3-so09/figures/p36-anh-xa-len-vao.svg)

Như vậy, cần phân biệt rõ ràng ý nghĩa của hai khẳng định "ánh xạ lên tập $$M$$" và "ánh xạ vào tập $$M$$".[^4] Ví dụ, ánh xạ

$$x \longmapsto \lvert x \rvert$$

có thể được gọi là ánh xạ từ $$\mathbb{R}$$ vào $$\mathbb{R}$$, nhưng không thể nói là ánh xạ "từ $$\mathbb{R}$$ lên $$\mathbb{R}$$".

Không khó để nhận ra rằng trong Ví dụ 3 trong mỗi ngày của tháng Hai có một người được phân công trực nhật. Nói cách khác, các ngày của tháng Hai đã được gắn vào các bạn học sinh thông qua việc phân công nhau trực nhật. Có thể giả thiết rằng chữ cái $$x$$ ký hiệu một ngày bất kỳ trong tháng Hai còn $$y$$ là bạn trực nhật trong ngày $$x$$. Không có lý do gì để phản đối việc gọi ánh xạ

$$\text{ngày } x \longrightarrow y = \text{bạn trực nhật trong ngày } x$$

là một hàm và viết nó dưới dạng

$$y = f(x).$$

Nói cách khác, ánh xạ cũng giống như các hàm số, chỉ có điều miền giá trị và miền xác định của chúng có thể không phải là các tập số.

Từ góc nhìn thuần túy logic, trường hợp miền xác định là một tập hữu hạn là trường hợp đơn giản nhất. Rõ ràng ánh xạ mà miền xác định của nó chỉ bao gồm $$n$$ phần tử không thể nhận nhiều hơn $$n$$ giá trị khác nhau. Như vậy, ánh xạ xác định trên một tập hữu hạn có thể coi như ánh xạ từ một tập hữu hạn lên (vào) một tập hữu hạn khác. Các ánh xạ như vậy là một trong các đối tượng nghiên cứu của một lĩnh vực quan trọng của toán học – lĩnh vực tổ hợp (xem các bài toán 8, 11, 18, 19).

**Ví dụ 4.** Xét ánh xạ với miền xác định là tập hợp

$$M = \{A, B\}$$

gồm hai chữ cái $$A$$ và $$B$$ với giá trị cũng nằm trong tập hợp này, nghĩa là ánh xạ tập hợp $$M$$ vào chính nó.

Có cả thảy bốn ánh xạ như vậy. Chúng ta mô tả chúng bằng bảng sau:

| $$x$$ | $$f_1(x)$$ | $$f_2(x)$$ | $$f_3(x)$$ | $$f_4(x)$$ |
| --- | --- | --- | --- | --- |
| $$A$$ | $$A$$ | $$B$$ | $$A$$ | $$B$$ |
| $$B$$ | $$A$$ | $$B$$ | $$B$$ | $$A$$ |

Ánh xạ $$f_1, f_2$$ được gọi là các *ánh xạ hằng*, nghĩa là nó không thay đổi giá trị: tập hợp giá trị của mỗi ánh xạ chỉ bao gồm một phần tử duy nhất. Các ánh xạ $$f_3$$ và $$f_4$$ là ánh xạ *lên*. Ánh xạ $$f_3$$ có thể được cho bởi công thức

$$f(x) = x.$$

Đây là một *ánh xạ đồng nhất*: mỗi phần tử của tập $$M$$ được ánh xạ vào chính mình.

Để kết thúc việc giải thích ý nghĩa của khái niệm hàm và ánh xạ cần nhấn mạnh rằng sự lựa chọn chữ cái để ký hiệu "biến độc lập", nghĩa là phần tử bất kỳ trong miền xác định của hàm, và "biến phụ thuộc", nghĩa là phần tử bất kỳ trong miền giá trị, hoàn toàn không quan trọng. Các cách viết

$$\begin{aligned}
x &\longmapsto y = \sqrt{x}, & t &\longmapsto s = \sqrt{t}, & \xi &\longmapsto \eta = \sqrt{\xi},[^5] \\
f(x) &= y = \sqrt{x}, & f(t) &= s = \sqrt{t}, & f(\xi) &= \eta = \sqrt{\xi}, \\
f(x) &= \sqrt{x}
\end{aligned}$$

xác định cùng một ánh xạ $$f$$, là hàm biến một số không âm vào căn bậc hai số học của nó. Sử dụng bất kỳ cách viết nào ở trên ta cũng có

$$f(9) = 3, \quad \text{v.v.}$$

### 4. Ánh xạ ngược, hàm ngược

Ánh xạ $$f : E \to M$$ được gọi là *khả nghịch* nếu nó nhận mỗi giá trị chỉ một lần duy nhất. Các ánh xạ $$f_3(x), f_4(x)$$ ở Ví dụ 4 là những ánh xạ như vậy. Các ánh xạ $$f_1(x), f_2(x)$$ ở Ví dụ 4 và các ánh xạ ở Ví dụ 1, 2, 3 không khả nghịch.

Để chứng minh một ánh xạ nào đó không khả nghịch, chỉ cần đưa ra ví dụ của hai giá trị của biến $$x_1 \neq x_2$$ (miền xác định $$E$$) sao cho

$$f(x_1) = f(x_2),$$

hoặc đưa ra ví dụ của một phần tử $$y$$ trong miền giá trị $$M$$ mà không ứng với giá trị nào của $$x$$ từ miền xác định $$E$$. Trong Ví dụ 3 chỉ cần nhận xét rằng Petya trực nhật cả vào ngày 2 và ngày 5 tháng Hai. Vì thế ánh xạ trong Ví dụ 3 không khả nghịch.

**Ví dụ 5.** Hàm $$f$$

$$x \longmapsto y = -\sqrt{x}$$

(cho ta một ánh xạ) khả nghịch. Nó xác định trên tập $$\mathbb{R}_+$$ các số không âm. Tập giá trị của nó là tập hợp

$$\mathbb{R}_- = (-\infty, 0]$$

các số không dương. Cho một giá trị $$y$$ từ tập $$\mathbb{R}_-$$ có thể xác định được giá trị $$x$$ tương ứng, bằng công thức $$x = y^2$$. Hàm $$g$$

$$y \longmapsto x = y^2, \quad \text{với } y \le 0$$

là *hàm ngược* (hoặc *hàm nghịch đảo*) của hàm $$f$$. Nó ánh xạ tập $$\mathbb{R}_-$$ lên tập $$\mathbb{R}_+$$. Như đã nói, việc lựa chọn chữ cái để ký hiệu các biến độc lập và biến phụ thuộc không hề quan trọng. Các hàm $$f$$ và $$g$$ có thể viết ở dạng

$$f(x) = -\sqrt{x}, \text{ với } x \ge 0, \qquad g(x) = x^2, \text{ với } x \le 0.$$

Trên Hình 3 mô tả đồ thị của hai hàm ngược của nhau $$f$$ và $$g$$ trong các Ví dụ 5 và 6.

![Đồ thị hai hàm ngược nhau](/public/pi/tap3-so09/figures/p37-hinh3-ham-nguoc.svg)

*Hình 3*

**Ví dụ 6.** Ánh xạ $$f$$ cho bởi bảng

| $$x$$ | $$A$$ | $$B$$ | $$C$$ | $$D$$ | $$E$$ |
| --- | --- | --- | --- | --- | --- |
| $$y = f(x)$$ | 3 | 1 | 2 | 5 | 4 |

xác định trên tập hợp năm chữ cái đầu tiên, còn tập giá trị của nó là tập năm số nguyên dương đầu tiên. Ánh xạ ngược $$g$$ được cho bởi bảng

| $$x$$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $$g(x)$$ | $$B$$ | $$C$$ | $$A$$ | $$E$$ | $$D$$ |

Trên Hình 4 mô tả đồ thị của các ánh xạ này.

![Đồ thị rời rạc của ánh xạ và ánh xạ ngược](/public/pi/tap3-so09/figures/p37-hinh4-do-thi-roi-rac.svg)

*Hình 4*

Bây giờ chúng ta sẽ đưa ra định nghĩa chính xác. Cho một ánh xạ $$f$$ từ tập $$E$$ *lên* tập $$M$$. Nếu đối với mọi phần tử $$y$$ từ tập $$M$$, tồn tại duy nhất phần tử

$$x = g(y)$$

trong tập $$E$$, sao cho

$$f(x) = y,$$

thì ánh xạ $$f$$ được gọi là *khả nghịch*, còn

$$y \longmapsto x$$

được gọi là *ánh xạ ngược* (hoặc *ánh xạ nghịch đảo*) của ánh xạ $$f$$.

Như vậy, tính khả nghịch của ánh xạ $$f$$ có nghĩa là nó có ánh xạ ngược. Ánh xạ ngược của ánh xạ $$f$$ thường được ký hiệu là $$f^{-1}$$. Ví dụ, nếu

$$f(x) = x^3,$$

thì

$$f^{-1}(x) = \sqrt[3]{x}.$$

Ta cũng sẽ sử dụng thuật ngữ "hàm ngược" tương tự như khái niệm "ánh xạ ngược". Các bạn hãy tự luyện tập phát biểu các nội dung ở trên, trong đó sử dụng từ "hàm" thay cho "ánh xạ".

Rõ ràng miền xác định của hàm ngược $$f^{-1}$$ là miền giá trị của hàm $$f$$, còn miền giá trị của $$f^{-1}$$ là miền xác định của hàm $$f$$.

Hàm ngược của hàm $$f^{-1}$$ chính là hàm ban đầu:

$$(f^{-1})^{-1} = f.$$

Như vậy, các hàm $$f$$ và $$f^{-1}$$ là hàm ngược của nhau.

**Ví dụ 7.** Tồn tại các hàm là hàm ngược của chính nó. Chẳng hạn

a) $$f(x) = x$$, b) $$f(x) = \frac{1}{x}$$, c) $$f(x) = -x$$.

Các bạn hãy kiểm tra nhé. Đồ thị của các hàm này được mô tả trên Hình 5. Chú ý rằng các đồ thị này đối xứng với nhau qua đường phân giác của các góc phần tư thứ nhất và thứ ba, nghĩa là đường thẳng $$y = x$$.

![Đồ thị các hàm tự nghịch đảo](/public/pi/tap3-so09/figures/p38-hinh5-tu-nghich-dao.svg)

*Hình 5*

### Bài tập

*Các bài tập có đánh dấu $$^\circ$$ hoàn toàn đơn giản, khi trả lời chúng các bạn có thể tự kiểm tra xem mình có hiểu bài viết này không. Những bài khó hơn được đánh dấu $$^*$$. Các bạn không nhất thiết phải giải được tất cả những bài này.*

#### Mở đầu

**$$1^\circ$$.** Tìm miền xác định và miền giá trị của các hàm sau:

a) $$y = f(x) = \frac{1}{x^2}$$, b) $$y = f(x) = \sqrt{x^2 - 1}$$.

**2.** Phần nguyên của số $$x$$ là số nguyên lớn nhất không vượt quá $$x$$. Phần nguyên của $$x$$ được ký hiệu là $$[x]$$. Ví dụ

$$[0] = 0, \quad [7{,}5] = 7, \quad [-0{,}3] = -1, \quad [-\pi] = -4.$$

Hiệu $$x - [x]$$ được gọi là *phần phân* của $$x$$ và ký hiệu $$\{x\}$$. Hãy xây dựng đồ thị các hàm số sau và tìm miền xác định, miền giá trị của chúng:

a) $$f_1(x) = [x]$$, b) $$f_2(x) = \{x\}$$,

c) $$f_3(x) = \{x\} - \frac{1}{2}$$, d) $$f_4(x) = \left\lvert \{x\} - \frac{1}{2} \right\rvert$$,

e$$^*$$) $$f_5(x) = \left[\frac{1}{x}\right]$$, f$$^*$$) $$f_6(x) = \frac{1}{[x]}$$,

g$$^*$$) $$f_7(x) = \left\{\frac{1}{x}\right\}$$, h$$^*$$) $$f_8(x) = \frac{1}{\{x\}}$$.

**$$3^*$$.** Đối với mỗi số nguyên dương $$n$$ ký hiệu $$s(n)$$ là tổng các ước của $$n$$ (không kể chính số $$n$$). Ví dụ

$$s(1) = 0, \quad s(2) = 1, \quad s(6) = 6, \quad s(12) = 16, \dots$$

Chứng minh rằng $$s(n)$$ không nhận các giá trị $$2$$ và $$5$$.

#### Hàm

**$$4^\circ$$.** Hai người $$A$$ và $$B$$ có thể được xếp vào hai phòng theo bốn cách khác nhau:

![Bốn cách xếp hai người A và B vào hai phòng](/public/pi/tap3-so09/figures/p39-bt4-xep-phong.svg)

Có bao nhiêu cách sắp xếp: a) hai người vào ba phòng, b) ba người vào hai phòng, c) ba người vào hai phòng sao cho không có phòng nào để trống?

**$$5^\circ$$.** Tập hợp $$M$$ bao gồm ba phần tử còn tập $$N$$ bao gồm hai phần tử. Có bao nhiêu: a) ánh xạ từ $$M$$ *vào* $$N$$, b) ánh xạ từ $$M$$ *lên* $$N$$, c) ánh xạ từ $$N$$ *vào* $$M$$, d) ánh xạ từ $$N$$ *lên* $$M$$?

**6.** Có bao nhiêu số điện thoại có bảy chữ số? Trong số đó có bao nhiêu số chỉ bao gồm các chữ số $$0, 1, 2$$ và $$3$$?

**7.** Chứng minh rằng tồn tại nhiều hơn một triệu hàm số trên tập hợp hai mươi số tự nhiên đầu tiên và chỉ nhận hai giá trị $$0$$ và $$1$$.

**8.** Tập hợp $$M$$ bao gồm $$m$$ phần tử còn tập hợp $$N$$ bao gồm $$n$$ phần tử. Có bao nhiêu hàm, xác định trên $$M$$ cùng giá trị nằm trong tập $$N$$?

*Chú ý.* Các bài tập 8, 11, 18, 19 là các bài toán Tổ hợp. Chúng tôi đưa các bài này vào đây để thể hiện rằng một phần khá lớn các bài toán tổ hợp có nội dung đếm số các ánh xạ với một thuộc tính nào đó giữa hai tập hợp hữu hạn.

**9.** Có bao nhiêu cách sắp: a) hai người khách vào hai chiếc ghế, b) ba người vào ba ghế, c) sáu người vào sáu ghế?

**10.** Tập hợp $$E$$ bao gồm sáu phần tử. Chứng minh rằng tồn tại đúng $$720$$ hàm nhận $$E$$ làm miền xác định và đồng thời là miền giá trị.

**11.** Ánh xạ từ một tập hợp hữu hạn lên chính nó được gọi là một hoán vị. Số các hoán vị khác nhau của một tập hợp chỉ phụ thuộc vào số $$n$$ các phần tử của nó, và được ký hiệu là $$n!$$. Chứng minh rằng

$$1! = 1, \quad 2! = 2, \quad 3! = 6,$$

$$4! = 24, \quad 5! = 120, \quad 6! = 720.$$

Hãy chỉ ra phương pháp chung để tính $$n!$$.

#### Hàm khả nghịch

**$$12^\circ$$.** Hàm nào dưới đây khả nghịch và hàm nào không khả nghịch?

$$f_1(x) = x^3, \quad f_2(x) = x^4, \quad f_3(x) = x^{17}, \quad f_4(x) = x^{18}.$$

**13.** Trong một lớp học, mỗi bàn có không quá hai bạn ngồi. Ta xây dựng một ánh xạ bằng cách tương ứng mỗi bạn trong lớp với bạn ngồi cùng bàn, bạn ngồi một mình ứng với chính mình. Hỏi ánh xạ ngược là ánh xạ nào?

**14.** Giả thiết mỗi từ được ứng với từ với các chữ cái được viết theo thứ tự ngược lại (từ được hiểu là một dãy hữu hạn các chữ cái). Hỏi hàm này có khả nghịch không? Nếu có, thì hàm ngược là hàm nào?

**15.** Ánh xạ từ một tập hữu hạn lên chính nó luôn khả nghịch. Hãy cho ví dụ ánh xạ không khả nghịch từ tập các số tự nhiên lên chính nó.

**16.** Chín du khách được sắp xếp lên ba chiếc thuyền. Có bao nhiêu cách sắp xếp nếu yêu cầu: a) trên mỗi thuyền có ba khách, b) trên mỗi thuyền có không quá bốn nhưng không ít hơn hai khách, c) trên mỗi thuyền có ít nhất một khách? (Thuyền được đánh số N1, N2, N3).

**$$17^*$$.** Nếu trong nhà có đủ ghế thì không thể để hai người khách cùng ngồi trên một ghế: ta có một *đơn ánh* từ tập hợp các vị khách vào tập hợp các ghế. Mỗi đơn ánh như thế còn được gọi là một cách sắp xếp. Trong phòng có cả thảy sáu chiếc ghế, hỏi có bao nhiêu cách sắp xếp những người khách vào các ghế, nếu có: a) một khách, b) hai khách, c) ba khách, d) bốn khách, e) năm khách, f) sáu khách?

**$$18^*$$.** Trong tổ hợp, một đơn ánh từ một tập hợp hữu hạn $$M$$ vào một tập hữu hạn $$N$$ được gọi là một cách sắp xếp[^6] (giống như xếp những người khách vào các ghế). Số các đơn ánh như thế từ tập $$M$$ vào tập hợp $$N$$ chỉ phụ thuộc vào số $$m$$ các phần tử của $$M$$ và số $$n$$ các phần tử của $$N$$, và được ký hiệu là $$A_n^m$$.[^7]

Chứng minh rằng

$$A_1^1 = 1, \quad A_2^1 = 2, \quad A_3^1 = 3,$$

$$A_3^2 = A_3^3 = 6, \quad A_{10}^2 = 90.$$

**$$19^*$$.** Bài toán 16c có thể được phát biểu một cách trừu tượng như sau: có bao nhiêu ánh xạ từ tập chín phần tử lên tập ba phần tử. Ký hiệu $$D_n^m$$ là số ánh xạ từ tập $$n$$ phần tử lên tập $$m$$ phần tử. Hãy kiểm tra rằng

$$D_3^2 = 6, \quad D_4^2 = 12, \quad D_4^3 = 36, \quad D_n^n = n!.$$

Hãy thử cho công thức tính $$D_n^m$$ (bài tập này hơi khó hơn các bài tập 8, 11, và 18[^8]).

**$$20^*$$.** Có bao nhiêu ánh xạ xác định trên tập hợp 28 phần tử và nhận mỗi trong bốn giá trị $$P, K, C$$ và $$V$$ sáu lần?

Đây là bài toán về cách phân công bình đẳng việc trực nhật trong tháng Hai cho các bạn Petya, Kolya, Sasha và Volodya (xem Ví dụ 3).

### Trả lời, Chỉ dẫn, Lời giải

**1.** Miền xác định là: a) $$x \neq 0$$, b) $$x \le -1$$; $$x \ge 1$$.

**4.** a) $$9$$, b) $$8$$, c) $$6$$.

**5.** a) $$8$$, b) $$6$$, c) $$9$$, d) $$0$$.

**6.** $$10^7$$; $$4^7$$.

**8.** $$n^m$$.

**12.** $$f_1$$ và $$f_3$$ khả nghịch.

**13 và 14.** Ánh xạ ngược trùng với chính nó.

**16.** a) $$1680$$, b) $$9240$$, c) $$18150 = 3^9 - 3 \cdot 2^9 + 3$$.

**18.** $$A_n^m = n(n - 1)\dots(n - m + 1)$$, nếu $$m \le n$$; $$A_n^m = 0$$ nếu $$m > n$$.

**20.** $$\frac{28!}{(7!)^4}$$.

[^1]: Theo trang web `http://www.kvant.info/`.
[^2]: Thật ra, dưới đây chúng ta sẽ trình bày rằng hàm số là ánh xạ từ một tập hợp này tới tập hợp kia (miền xác định của hàm tới miền giá trị của nó). Nhưng ở đây từ ánh xạ chẳng qua đồng nghĩa với từ hàm số. Chúng là hai tên gọi của cùng một khái niệm. Giải thích một từ bằng một từ khác cùng ý nghĩa không thể giúp chúng ta có định nghĩa của khái niệm mà chúng xác định.
[^3]: Tập hợp có thể được ký hiệu bởi chữ cái bất kỳ. Ở đây chúng ta dùng chữ $$E$$ (theo tiếng Pháp – từ *ensemble* – tập hợp) và $$M$$ (tiếng Đức – *Menge*). Nhưng điều này không nhất thiết. Trong ví dụ 2 chúng ta ký hiệu tập các số thực theo cách đã được công nhận rộng rãi bằng chữ $$\mathbb{R}$$ (theo tiếng Pháp – *réel* – thực).
[^4]: Chú ý thêm rằng, mỗi ánh xạ *lên* có thể coi như ánh xạ *vào*, nhưng không phải ngược lại.
[^5]: *ND:* $$\xi$$ và $$\eta$$ là các chữ cái Hy Lạp, đọc là *xi* và *êta*.
[^6]: *ND:* Trong tiếng Việt sử dụng thuật ngữ "chỉnh hợp".
[^7]: *ND:* $$A$$ là chữ viết tắt của từ *Arrangement* trong tiếng Anh và tiếng Pháp, nghĩa là "sự sắp xếp".
[^8]: *ND:* Đây chính là số các "chỉnh hợp lặp" (toàn ánh).
