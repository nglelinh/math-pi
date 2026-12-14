---
layout: pi_article
issue_slug: "tap4-so05"
volume: 4
issue: 5
year: 2020
slug: "dao-ham-phan-ii"
section: "Học cùng Pi"
title: "Đạo hàm (Phần II)"
author: "Phùng Hồ Hải, Nguyễn Hiệp"
pages: "34-45"
lang: vi
permalink: /pi/tap4-so05/dao-ham-phan-ii/
---

## 2. Khảo sát một hàm số bằng đạo hàm

Hàm số là công cụ toán học để mô tả sự biến thiên của các đại lượng. Trong cuộc sống cũng như trong khoa học có vô vàn các đại lượng. Nhiệt độ, độ ẩm, giá cả thị trường, mức lãi suất ngân hàng, chỉ số chứng khoán, ... là những đại lượng quen thuộc nhất quanh ta. Rất nhiều các đại lượng phụ thuộc vào thời gian. Tuy nhiên có những đại lượng khác, ví dụ nhiệt độ sôi của một chất lỏng, hay trọng lượng riêng của một vật thì lại phụ thuộc vào không gian, v.v.

Câu hỏi mà chúng ta quan tâm nhất là, các đại lượng đó thay đổi thế nào. Chính xác thì câu hỏi là: *Một đại lượng A phụ thuộc vào đại lượng B như thế nào?*

Cách giải quyết của các nhà toán học là thiết lập một công thức toán học để mô tả sự phụ thuộc nói trên và sử dụng các công cụ toán học để tìm hiểu sự phụ thuộc đó. Một công thức toán học cho ta một hàm số, mà ta thường biểu diễn ở dạng

$$y = f(x)$$

trong đó $$x$$ và $$y$$ là hai đại lượng, $$y$$ phụ thuộc vào $$x$$, và $$f$$ đại diện cho công thức toán học dùng để mô tả sự phụ thuộc này. Tất nhiên một đại lượng có thể phụ thuộc vào nhiều đại lượng khác. Tuy nhiên, trong khuôn khổ bài viết này, chúng ta chỉ xem trường hợp đơn giản nhất.

Thông thường các đại lượng có đơn vị đi kèm. Khi thiết lập công thức người ta phải thống nhất các đơn vị và sau đó lược bỏ chúng trong các tính toán. Tuy nhiên khi kết luận thì nhất thiết phải sử dụng các đơn vị đã được lược bỏ trước đó, các con số trong Toán học là vô nghĩa đối với cuộc sống nếu không có đơn vị.

> Ngày 23/9/1999 Cơ quan Hàng không và Vũ trụ Hoa Kỳ đã mất liên lạc với chiếc Tàu quỹ đạo Khí hậu Sao Hỏa, khi chiếc tàu này bắt đầu vào quỹ đạo quanh Sao Hỏa. Người ta chỉ có thể phỏng đoán rằng chiếc tàu hoặc đã bị phá hủy trong bầu khí quyển của Sao Hỏa do hạ xuống quá thấp, hoặc đã bay ra khỏi khí quyển và chuyển động trong một quỹ đạo quanh Mặt Trời. Lý do của tai nạn là phần mềm máy tính trên mặt đất đã sử dụng sai đơn vị. Thay vì sử dụng đơn vị cho động lượng theo hệ chuẩn quốc tế SI là newton–giây ($$\mathrm{N}\cdot\mathrm{s}$$) – như đã được thống nhất trong hợp đồng giữa NASA và hãng Lockheed – phần mềm lại được cài đặt sử dụng hệ đơn vị Anh, tính động lượng theo đơn vị pound–lực giây ($$\mathrm{lbf}\cdot\mathrm{s}$$).

Để nghiên cứu sự thay đổi của một hàm số (trong Toán học thường gọi là sự biến thiên của hàm số) người ta tìm hiểu những thay đổi nhỏ nhất của nó tại mỗi điểm. Hóa ra, nếu ta biết những thay đổi nhỏ của hàm số tại mỗi điểm, thì ta có thể mô tả được cả quá trình thay đổi của hàm số đó. Công cụ để nghiên cứu sự thay đổi của hàm số tại mỗi điểm chính là đạo hàm của nó.

### 2.1. Đạo hàm mô tả khuynh hướng thay đổi tức thời của hàm số

Đạo hàm là công cụ hữu hiệu nhất để khảo sát sự biến thiên của hàm số tại lân cận của một điểm cũng như trên một khoảng nào đó. Chẳng hạn, xét hàm số $$f(x) = x^2 - 3x + 2$$. Ta có $$f'(x) = 2x - 3$$. Mối liên hệ giữa dấu của $$f'(x)$$ và sự biến thiên của $$f(x)$$ được mô tả trong bảng sau:

| $$x$$ | $$-\infty$$ | | $$3/2$$ | | $$+\infty$$ |
|---|---|---|---|---|---|
| $$f'(x)$$ | | $$-$$ | $$0$$ | $$+$$ | |
| $$f(x)$$ | $$+\infty$$ | $$\searrow$$ | $$-1/4$$ | $$\nearrow$$ | $$+\infty$$ |

Mục tiêu của bài viết này là giải thích tại sao lại có thể dùng đạo hàm để khảo sát sự biến thiên của hàm số – như đã đề cập ở Phần I.

> *Trong toán học, thay vì tìm hiểu điều gì là đúng, bạn tìm hiểu lý do gì khiến nó đúng.*

Nhắc lại rằng đạo hàm tại $$x = x_0$$ của hàm số $$y = f(x)$$ là giới hạn

$$\lim_{\Delta x \to 0} \frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x},$$

và được ký hiệu là $$f'(x_0)$$. Như vậy ta có một công thức xấp xỉ

$$f(x_0 + \Delta x) - f(x_0) \approx f'(x_0) \cdot \Delta x,$$

khi mà $$\Delta x$$ rất bé. Biểu thức ở vế trái được gọi là số gia của đại lượng $$y = f(x)$$ tương ứng với số gia $$\Delta x$$ của đại lượng $$x$$ tại $$x_0$$, và được ký hiệu là $$\Delta y$$ hoặc $$\Delta f$$. Ta viết

$$\Delta y \approx f'(x_0) \cdot \Delta x. \qquad (1)$$

Sự khác biệt giữa hai vế ở mức nào? Ta hãy lấy một ví dụ, chẳng hạn $$y = x^2$$. Khi đó ta tính được chính xác

$$\Delta y = (x_0 + \Delta x)^2 - x_0^2 = 2x_0 \cdot \Delta x + \Delta x^2.$$

Như vậy, nếu xấp xỉ như cách ở trên, cụ thể $$\Delta y \approx 2x_0 \cdot \Delta x$$ thì sai số giữa hai vế là $$\Delta x^2$$. Chú ý rằng khi nói về số gia $$\Delta x$$, ta coi rằng giá trị tuyệt đối của nó rất bé (ít nhất là bé hơn rất nhiều so với đơn vị) và vì thế bình phương của nó lại càng bé. Đây là điểm mấu chốt. Nguyên tắc của việc xấp xỉ là ta sẽ bỏ qua những đại lượng bé đến nỗi nó không ảnh hưởng đến bản chất của sự việc.

> *Tuy được gọi là số gia nhưng $$\Delta x$$ có thể nhận giá trị dương lẫn âm (nhưng luôn khác 0).*

Như vậy, trong phép xấp xỉ ở $$(1)$$, sai khác ở hai vế là rất nhỏ so với $$\lvert \Delta x\rvert$$ và ta có thể bỏ qua – nghĩa là ta sẽ coi số gia $$\Delta y$$ bằng $$f'(x_0) \cdot \Delta x$$ trong các khảo sát tiếp theo của chúng ta. Điều này là đúng trong đa số trường hợp, ngoại trừ duy nhất một trường hợp, khi

$$f'(x_0) = 0!$$

Trường hợp đặc biệt này sẽ gây cho chúng ta rất nhiều rắc rối nhưng cũng làm cho Toán học trở nên vô cùng thú vị. Hình dung cuộc sống sẽ tẻ nhạt làm sao nếu mỗi ngày chúng ta đều đến trường, về nhà học bài rồi hôm sau lại đến trường. Nhưng cuộc sống không như vậy, có những ngày đặc biệt hơn những ngày khác, chẳng hạn, những ngày nghỉ – bạn sẽ chẳng biết hết được bạn sẽ làm gì trong những ngày nghỉ! Trong Toán học, cụ thể là đối với hàm số, đó chính là những lúc mà đạo hàm của hàm số bằng 0!

Chúng ta sẽ để dành trường hợp $$f'(x_0) = 0$$ cho phần sau. Trước mắt ta sẽ giả sử $$f'(x_0) \neq 0$$. Như vậy có hai khả năng, hoặc $$f'(x_0) > 0$$ hoặc $$f'(x_0) < 0$$.[^4]

Giả sử $$f'(x_0) > 0$$, nghĩa là

$$\lim_{\Delta x \to 0} \frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x} = f'(x_0) > 0.$$

Theo định nghĩa của giới hạn, tồn tại một số $$\varepsilon > 0$$ ($$\varepsilon$$ đọc là epsilon) sao cho khi $$\lvert \Delta x\rvert < \varepsilon$$, ta có

$$\frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x} > 0.$$

Hay nói cách khác, với mọi $$x_1 \in (x_0 - \varepsilon, x_0 + \varepsilon)$$ ta có

$$\frac{f(x_1) - f(x_0)}{x_1 - x_0} > 0,$$

nghĩa là

$$\begin{cases}
f(x_1) < f(x_0), & x_0 - \varepsilon < x_1 < x_0; \\
f(x_0) < f(x_1), & x_0 < x_1 < x_0 + \varepsilon.
\end{cases} \qquad (2)$$

Như vậy, nếu đạo hàm tại một điểm $$x_0$$ là dương thì hàm số có khuynh hướng tăng tại điểm đó. Tương tự, nếu đạo hàm tại $$x_0$$ âm thì hàm số có khuynh hướng giảm tại $$x_0$$.

Liệu ta có thể “gắn” từng “mẩu” nhỏ – những lân cận xung quanh từng điểm $$x_0$$ để đưa ra một kết luận trên toàn bộ khoảng $$(a; b)$$ không? Câu trả lời là có, nhưng không đơn giản. Trong mục 2.5, chúng ta sẽ tìm hiểu kỹ hơn về điều này. Bài tập 1 sẽ là một thách thức cho các bạn học sinh giỏi, những người nắm chắc khái niệm về giới hạn.

### 2.2. Mô tả hình học của đạo hàm

Đồ thị là một trong những công cụ quan trọng nhất để nghiên cứu hàm số. Khi học toán, có hai phương pháp tư duy. Tư duy đại số–giải tích cho chúng ta sự chính xác mà Toán học yêu cầu. Tư duy hình học không đảm bảo được yếu tố chính xác, nhưng rất quan trọng trong việc giúp chúng ta định hướng được các bước đi cũng như kiểm soát được sai lầm trong những bước đi đó. Chúng ta có thể hình dung tư duy đại số–giải tích như một anh chàng rất khỏe nhưng mắt kém còn tư duy hình học giống một cô gái có đôi mắt tinh tường nhưng chân lại yếu không đi được xa. Nếu anh chàng cõng cô gái thì hai người sẽ đi được rất xa.

Đồ thị của hàm số là một minh họa điển hình cho nhận xét ở trên. Nhưng cũng cần phải nhấn mạnh thêm rằng đồ thị không chỉ đóng vai trò hỗ trợ việc nghiên cứu hàm số. Đồ thị còn là công cụ quan trọng để thông qua đó hàm số được ứng dụng vào khoa học và cuộc sống. Rất nhiều những yếu tố hình học trong cuộc sống và khoa học, kỹ thuật[^5], đều được mô tả thông qua đồ thị hàm số để tìm hiểu, nghiên cứu hay thiết kế, xây dựng.

Cho một hàm số $$y = f(x)$$, xác định trên một khoảng $$(a; b)$$. Đồ thị của hàm số được xây dựng bằng cách chấm những điểm có tọa độ $$(x; f(x))$$ với $$x \in (a; b)$$ trên mặt phẳng tọa độ $$Oxy$$. Ta hiểu rằng việc “chấm” tất cả những điểm như vậy là bất khả thi, thay vào đó ta thường chọn một số điểm tiêu biểu, và đủ nhiều để rồi từ đó nối chúng lại “một cách hợp lý”, tạo nên một đường cong mà ta hình dung là đồ thị của hàm số. Rõ ràng, cách làm như thế này chỉ cho ta một kết quả gần đúng. Để tăng độ chính xác thì ta hoặc cần tăng số điểm hoặc cần có thông tin “đại số–giải tích” nhiều hơn về hàm số.

**Ví dụ 1.** Vẽ đồ thị hàm số $$y = x^2 - 3x + 2$$ trên khoảng $$(0; 4)$$. Nếu không nghiên cứu gì về hàm số $$f(x) = x^2 - 3x + 2$$ ta sẽ cần khoảng 10 điểm có hoành độ cách đều nhau để có thể vẽ đồ thị. Nếu đã biết hình dạng tương đối của một parabola ta chỉ cần xác định tọa độ đỉnh của nó và thêm hai, ba điểm nữa là vẽ được đồ thị.

![Đồ thị y = x^2 - 3x + 2](/public/pi/tap4-so05/figures/daoham-vi-du-1.svg)

Đạo hàm cho phép mô tả đồ thị của hàm số tại mỗi điểm một cách chính xác hơn. Rộng hơn, độ lớn của đạo hàm và cả sự biến thiên của đạo hàm cho ta nhiều thông tin hữu ích về đồ thị và qua đó về sự biến thiên của hàm.

Trong định nghĩa đạo hàm của hàm số $$f(x)$$

$$f'(x_0) = \lim_{\Delta x \to 0} \frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x},$$

nhận xét rằng biểu thức nằm trong giới hạn ở vế phải,

$$\frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x},$$

chính là tỷ lệ giữa hai cạnh góc vuông của tam giác vuông với ba đỉnh là $$A(x_0; f(x_0))$$, $$B(x_0 + \Delta x; f(x_0 + \Delta x))$$ và $$C(x_0 + \Delta x; f(x_0))$$. Nói cách khác, nó là $$\tan\alpha$$, với $$\alpha$$ là góc có hướng giữa hai tia $$AC$$ và $$AB$$.

![Ý nghĩa hình học của đạo hàm](/public/pi/tap4-so05/figures/daoham-tiep-tuyen.svg)

Từ góc độ hình học ta cũng thấy ngay, độ lớn và dấu của $$\alpha$$ thể hiện độ biến thiên (tăng hoặc giảm) của hàm $$f(x)$$ khi $$x$$ thay đổi từ $$x_0$$ sang $$x_0 + \Delta x$$. Mặt khác ta cũng để ý rằng, đường thẳng đi qua hai điểm $$A(x_0; f(x_0))$$ và $$B(x_0 + \Delta x; f(x_0 + \Delta x))$$ có véc tơ chỉ phương là

$$(\Delta x; f(x_0 + \Delta x) - f(x_0))$$

và do đó có hệ số góc bằng

$$\frac{f(x_0 + \Delta x) - f(x_0)}{\Delta x}.$$

> *Hệ số góc của đường thẳng $$(AB)$$ chính là $$\tan\alpha$$.*

Như chúng ta đã biết trong Hình học, khi $$\Delta x$$ tiến dần tới 0, điểm $$B$$ tiến dần tới điểm $$A$$ còn đường thẳng $$AB$$ tiến dần tới tiếp tuyến $$(d)$$ tới đồ thị tại $$A(x_0; f(x_0))$$. Ta kết luận rằng

> *Đạo hàm $$f'(x_0)$$ chính là hệ số góc của tiếp tuyến tới đồ thị hàm số $$y = f(x)$$ tại điểm $$(x_0; f(x_0))$$.*

Từ đó ta cũng xác định được phương trình của tiếp tuyến với đồ thị $$y = f(x)$$ tại điểm $$A(x_0; f(x_0))$$:

$$y - f(x_0) = f'(x_0)(x - x_0).$$

Hay là

$$y = f(x_0) + f'(x_0)(x - x_0). \qquad (3)$$

**Ví dụ 2.** Xét parabola $$y = x^2$$. Từ điểm $$A(2; 3)$$ hãy xác định phương trình của tiếp tuyến tới đường parabola này.

*Lời giải.* Ta tìm các điểm $$(x_0; x_0^2)$$ trên parabola sao cho tiếp tuyến tại đó đi qua điểm $$A(2; 3)$$. Bài toán đưa đến việc giải một phương trình: xác định $$x_0$$ để tiếp tuyến tới parabola tại điểm $$(x_0; x_0^2)$$ đi qua điểm $$A(2; 3)$$.

![Tiếp tuyến tới y = x^2 từ A(2; 3)](/public/pi/tap4-so05/figures/daoham-vi-du-2.svg)

Theo công thức $$(3)$$, phương trình của tiếp tuyến là

$$y = 2x_0 \cdot x - x_0^2.$$

Để đường thẳng này đi qua $$A(2; 3)$$, các giá trị $$x = 2$$ và $$y = 3$$ phải nghiệm đúng phương trình trên. Vậy $$x_0$$ cần thỏa mãn điều kiện:

$$3 = 4x_0 - x_0^2.$$

Nghĩa là, $$x_0$$ là nghiệm của phương trình $$t^2 - 4t + 3 = 0$$. Kết luận $$x_0 = 1$$ hoặc $$x_0 = 3$$. Như vậy, từ điểm $$A(2; 3)$$ có thể kẻ được 2 tiếp tuyến của parabola $$y = x^2$$, cụ thể là

$$\begin{cases}
y = 2x - 1, & \text{tiếp xúc tại } (1, 1) \text{ và} \\
y = 6x - 9, & \text{tiếp xúc tại } (3, 9).
\end{cases}$$

**Độ dốc.** Ta hãy hình dung một đoạn đường dốc chạy lên núi. Giả sử đường bằng phẳng. Khi đó độ dốc của đoạn đường được định nghĩa là tỷ lệ giữa độ cao của dốc (tức là chênh lệch về độ cao giữa hai đầu đoạn đường) và độ dài đoạn đường *tính theo phương nằm ngang*. Độ dốc thường được ghi ở dạng phần trăm.

Ví dụ, nếu một đoạn dốc dài khoảng 1 km, tính theo phương nằm ngang, và chênh lệch độ cao giữa hai đầu dốc là 100 m, giả sử đoạn đường này bằng phẳng. Khi đó độ dốc của đoạn đường là 10%. Đây là độ dốc tương đối lớn, đặc biệt đối với các đoạn đường xe ô tô với độ dài từ vài trăm mét trở lên. Người ta thường đặt biển báo ở những đoạn như vậy để cảnh báo.

Khi đoạn dốc không bằng phẳng, người ta vẫn tính được độ dốc của nó tại mỗi vị trí bằng cách chia nhỏ đoạn đường ra. Nếu phát biểu theo ngôn ngữ toán học, ta có thể xét hàm số $$f(x)$$ mô tả cao độ của con đường tại vị trí $$x$$ tính theo phương nằm ngang (đơn vị của $$x$$ và $$f(x)$$ là mét). Ta có

$$f'(x) = \lim_{s \to 0} \frac{f(x + s) - f(x)}{s}$$

là độ dốc của con đường tại vị trí $$x$$.

Do đó người ta cũng nói: đạo hàm mô tả độ dốc của hàm số tại mỗi điểm. Nếu đạo hàm dương thì đồ thị dốc lên; nếu đạo hàm âm thì đồ thị dốc xuống và nếu đạo hàm bằng 0 thì đồ thị đi ngang (tại điểm đang xét).

### 2.3. Giá trị lớn nhất và nhỏ nhất của hàm số liên tục trên một đoạn

Có hai câu hỏi căn bản liên quan tới vấn đề biến thiên của hàm số:
- Sự tăng, giảm của hàm số trên một khoảng, đoạn nào đó;
- Giá trị lớn nhất, nhỏ nhất của hàm số trên một đoạn nào đó.

Đồ thị của hàm số trông giống như một dãy núi. Tìm giá trị lớn nhất của hàm số trên một đoạn cũng giống như tìm đỉnh núi cao nhất – tất nhiên, để làm việc này người ta thường so sánh độ cao giữa các đỉnh núi với nhau.

Trong khảo sát đồ thị cũng vậy, một đỉnh núi giống như một điểm cực đại địa phương. Do đó để tìm giá trị lớn nhất ta chỉ cần so sánh các giá trị cực đại địa phương, và do bị giới hạn trên một đoạn (khoảng đóng) ta phải so sánh chúng với giá trị hàm số tại hai đầu mút.

Đạo hàm là công cụ đặc biệt hữu hiệu để xác định các điểm cực đại và cực tiểu địa phương. Trước khi tìm hiểu việc sử dụng đạo hàm để xác định giá trị lớn nhất và nhỏ nhất của hàm số trên một đoạn ta cần thảo luận về sự tồn tại của chính các giá trị này. Ở đây hai yếu tố rất quan trọng để đảm bảo sự tồn tại giá trị nhỏ nhất và lớn nhất là: hàm số được xác định trên một đoạn (khoảng đóng) và liên tục trên đoạn đó.

> **Nguyên lý cực trị:** *Một hàm số liên tục trên một đoạn sẽ nhận giá trị lớn nhất và nhỏ nhất trên đoạn đó.*

Nghĩa là nếu hàm số $$f(x)$$ liên tục trên đoạn $$[a; b]$$ thì tồn tại hai giá trị $$c, d \in [a; b]$$ sao cho với mọi $$x \in [a; b]$$ ta luôn có

$$f(c) \le f(x) \le f(d).$$

![Nguyên lý cực trị trên [a; b]](/public/pi/tap4-so05/figures/daoham-nguyen-ly-cuc-tri.svg)

Giá trị $$f(c)$$ được gọi là giá trị nhỏ nhất của hàm số $$f(x)$$ trên đoạn $$[a; b]$$ và ký hiệu là

$$\min_{[a; b]} f(x).$$

Giá trị $$f(d)$$ được gọi là giá trị lớn nhất của hàm số $$f(x)$$ trên đoạn $$[a; b]$$ và ký hiệu là

$$\max_{[a; b]} f(x).$$

Nhận xét rằng có thể tồn tại nhiều vị trí trên $$[a; b]$$ mà tại đó $$f(x)$$ nhận giá trị lớn nhất hay nhỏ nhất.

### 2.4. Cực trị của hàm số, định lý giá trị trung bình

Xét đồ thị của hàm số $$y = f(x)$$, xác định trên một khoảng $$(a; b)$$. Điểm $$c \in (a; b)$$ được gọi là điểm cực đại của hàm số nếu tồn tại một số $$\varepsilon > 0$$ sao cho với mọi $$x \in (c - \varepsilon; c + \varepsilon)$$[^6], $$x \neq c$$, ta luôn có bất đẳng thức

$$f(x) < f(c).$$

Từ những thảo luận ở Mục 2.1 ta thấy, nếu $$f(x)$$ có đạo hàm tại $$c$$ thì $$f'(c)$$ không thể nhận giá trị dương (xem $$(2)$$); và tương tự như vậy, nó cũng không thể nhận giá trị âm. Từ đó ta kết luận: Nếu hàm số $$f(x)$$ nhận giá trị cực đại tại một điểm $$c$$ và có đạo hàm tại đó thì $$f'(c) = 0$$.

Chú ý rằng ta chỉ cần bất đẳng thức không chặt, $$f(x) \le f(c)$$, là cũng đủ để suy ra $$f'(c) = 0$$.

> *Nếu hàm số $$f(x)$$ thỏa mãn $$f(x) \le f(c)$$ với mọi $$x \in (c - \varepsilon, c + \varepsilon)$$ và có đạo hàm tại $$c$$ thì $$f'(c) = 0$$.*

Ta cũng có kết luận tương tự đối với các điểm cực tiểu của hàm số. Như vậy, đạo hàm triệt tiêu là điều kiện cần để một hàm số nhận cực trị (nghĩa là cực đại hoặc cực tiểu) tại một điểm nào đó.

Tất nhiên đây không thể là điều kiện đủ.

**Ví dụ 3.** Với hàm số $$f(x) = x^3$$, ta có $$f'(x) = 3x^2$$ triệt tiêu tại $$x = 0$$ nhưng điểm $$x = 0$$ không phải là cực trị của hàm số $$f(x) = x^3$$.

Từ góc độ hình học ta thấy, tại điểm trên đồ thị nơi hàm số đạt cực trị, tiếp tuyến tương ứng song song với trục hoành (độ dốc của đồ thị bằng 0 tại điểm cực trị). Và ở xung quanh điểm cực trị đó, trong một khoảng cách đủ nhỏ, toàn bộ đồ thị sẽ nằm ở một phía của tiếp tuyến này, ở phía dưới tiếp tuyến nếu đó là điểm cực đại và ở phía trên tiếp tuyến nếu đó là điểm cực tiểu. Trường hợp xấu nhất là khi độ dốc bằng 0 nhưng đồ thị nằm ở cả hai phía của tiếp tuyến (trong một lân cận đủ nhỏ của điểm đang nói tới) – khi đó ta có một điểm “dừng”. Ví dụ điểm $$(0; 0)$$ là điểm dừng trên đồ thị của hàm số $$f(x) = x^3$$.

![Điểm dừng của y = x^3](/public/pi/tap4-so05/figures/daoham-diem-dung.svg)

Vậy để tìm cực trị của một hàm số $$f(x)$$, chúng ta phải tìm các điểm $$x$$ mà tại đó $$f'(x) = 0$$. Nhưng khi tìm được các điểm đó, ta phải kiểm tra xem chúng là điểm cực trị của hàm số, hay chỉ là điểm dừng.

Làm thế nào để phân biệt điểm dừng với các điểm cực trị là một vấn đề tương đối phức tạp, ta sẽ xem xét ở phần sau. Bây giờ ta sẽ làm quen với định lý Rolle, một kết quả hết sức quan trọng, có nhiều ứng dụng.

> **Định lý Rolle:** *Cho hàm số $$f(x)$$ có đạo hàm trên một đoạn $$[a; b]$$ và giả sử $$f(a) = f(b)$$. Khi đó tồn tại $$c \in (a; b)$$ sao cho $$f'(c) = 0$$.*

Chú ý rằng ta giả thiết $$f(x)$$ có đạo hàm[^7] tại cả $$a$$ và $$b$$ (hoặc ít nhất liên tục tại hai điểm này).

Chứng minh định lý Rolle rất đơn giản. Theo nguyên lý cực trị, tồn tại một điểm $$c \in (a; b)$$ sao cho $$f(x)$$ nhận giá trị lớn nhất hoặc bé nhất tại $$c$$. Do đó theo trên ta có $$f'(c) = 0$$.

Nhận xét rằng tùy từng hàm số mà $$c$$ có thể là giá trị mà tại đó $$f(x)$$ nhận giá trị bé nhất hoặc lớn nhất.

**Ví dụ 4.** Với hàm số $$f(x) = x^2$$ trên đoạn $$[-1; 1]$$ thì $$f(0)$$ là giá trị bé nhất còn với hàm số $$g(x) = -x^2$$ cùng trên đoạn này thì $$g(0)$$ là giá trị lớn nhất. Với hàm số $$h(x) = x^3 - x$$ trên đoạn $$[-1; 1]$$ thì $$h'(x) = 0$$ tại hai điểm $$-\sqrt{\frac{1}{3}}$$ và $$\sqrt{\frac{1}{3}}$$ tương ứng với giá trị lớn nhất và bé nhất của hàm số.

![Đồ thị y = x^3 - x](/public/pi/tap4-so05/figures/daoham-vi-du-4.svg)

Từ định lý Rolle ta dễ dàng suy ra Định lý giá trị trung bình.

> **Định lý giá trị trung bình:** *Cho hàm số $$f(x)$$ có đạo hàm trên một đoạn $$[a; b]$$. Khi đó tồn tại $$c \in [a; b]$$ sao cho*
>
> $$f'(c) = \frac{f(b) - f(a)}{b - a}.$$

*Chứng minh.* Xét hàm số

$$g(x) := f(x) - f(a) - (f(b) - f(a))\frac{x - a}{b - a}.$$

Ta có $$g(a) = g(b) = 0$$. Do đó tồn tại $$c \in [a; b]$$ để $$g'(c) = 0$$, mà

$$g'(c) = f'(c) - \frac{f(b) - f(a)}{b - a}.$$

Ta có điều phải chứng minh.

Chú ý rằng, cũng như trong định lý Rolle, thực ra ta chỉ cần giả thiết $$f(x)$$ có đạo hàm trên khoảng $$(a, b)$$ và liên tục tại hai đầu mút, $$a$$ và $$b$$.

**Ý nghĩa hình học của định lý giá trị trung bình:** $$c$$ chính là giá trị mà tiếp tuyến tới đồ thị của $$f(x)$$ tại điểm tương ứng song song với đường thẳng nối hai điểm mút của đồ thị. Ta thấy sự tương đồng về ý nghĩa hình học giữa định lý Rolle và định lý giá trị trung bình.

![Ý nghĩa hình học định lý giá trị trung bình](/public/pi/tap4-so05/figures/daoham-dinh-ly-gt-tb.svg)

> *Định lý giá trị trung bình được chứng minh lần đầu tiên bởi J.-L. Lagrange trong cuốn sách “Lý thuyết hàm giải tích” của ông, in năm 1797. Phát biểu của định lý ở đây được đưa ra đầu tiên bởi A. L. Cauchy trong cuốn sách “Bài giảng về phép tính với các đại lượng vô cùng nhỏ” in năm 1823.*

Cauchy tiếp tục mở rộng kết quả trên cho trường hợp thương của hai hàm số. Kết quả này mang tên Định lý giá trị trung bình suy rộng (hoặc Định lý Cauchy về giá trị trung bình).

> **Định lý giá trị trung bình suy rộng (Cauchy):** *Cho hai hàm số $$f(x)$$ và $$g(x)$$ có đạo hàm trên đoạn $$[a; b]$$. Giả sử $$g(a) - g(b) \neq 0$$. Khi đó tồn tại $$c \in (a; b)$$ sao cho*
>
> $$\frac{f(a) - f(b)}{g(a) - g(b)} = \frac{f'(c)}{g'(c)}.$$

Chứng minh của Cauchy rất đơn giản nhưng khéo léo. Để áp dụng trực tiếp định lý Rolle, ta sẽ tìm số thực $$r$$ sao cho hàm số $$h(x) := f(x) - r g(x)$$ thỏa mãn $$h(a) = h(b)$$. Thay vào ta có ngay

$$f(a) - r g(a) = f(b) - r g(b),$$

suy ra

$$r = \frac{f(a) - f(b)}{g(a) - g(b)}.$$

Áp dụng định lý Rolle cho hàm số $$h(x)$$ ta tìm được $$c$$ sao cho $$h'(c) = 0$$, chính là giá trị cần tìm.

Định lý giá trị trung bình suy rộng có ý nghĩa hình học như sau. Xét một đường cong tham số, nghĩa là một đường cong mà tọa độ các điểm của nó được cho bởi một cặp hai hàm số $$x = f(t)$$ và $$y = g(t)$$ với $$t$$ chạy trong một đoạn $$[a; b]$$ nào đó. Giả sử rằng các đạo hàm của $$f(t)$$ và $$g(t)$$ tại bất kỳ một giá trị nào của $$t \in (a; b)$$ đều không đồng thời bằng 0. Khi đó tiếp tuyến tới đường cong ở một điểm $$(f(t_0), g(t_0))$$ trên đường cong có véc tơ chỉ phương là $$(f'(t_0); g'(t_0))$$. Định lý giá trị trung bình suy rộng nói rằng luôn tồn tại một giá trị $$c \in (a; b)$$ sao cho tiếp tuyến tới đường cong tại điểm tương ứng $$(f(c); g(c))$$ song song với đường thẳng nối hai đầu mút của đường cong.

![Ý nghĩa hình học định lý Cauchy](/public/pi/tap4-so05/figures/daoham-cauchy-gt-tb.svg)

> *Michel Rolle (1652–1719) là một nhà toán học người Pháp. Trong phiên bản gốc, định lý Rolle chỉ được chứng minh cho đa thức. Chứng minh của Rolle thuần túy đại số (với sự sử dụng định lý giá trị trung gian). Có một điều trớ trêu rằng bản thân Rolle là người không tin tưởng vào giải tích. Ông đã từng xây dựng ví dụ để chỉ ra rằng phương pháp xác định cực trị bằng đạo hàm là sai. Tất nhiên, ví dụ của ông không đúng. Nhưng định lý mang tên ông lại là một trong những kết quả căn bản nhất của giải tích.*

### 2.5. Khảo sát đồ thị hàm số bằng đạo hàm

Từ định lý giá trị trung bình ta thấy, nếu trên một khoảng $$(a; b)$$ nào đó mà giá trị của đạo hàm $$f'(x)$$ luôn dương, thì $$f(x)$$ là hàm đơn điệu tăng trên khoảng đó. Thật vậy, cho $$x_1, x_2 \in (a; b), x_1 < x_2$$, ta có

$$\frac{f(x_2) - f(x_1)}{x_2 - x_1} = f'(x_3) > 0.$$

Do đó $$f(x_2) > f(x_1)$$.

> *Nếu $$f'(x) > 0$$ trên khoảng $$(a; b)$$ thì hàm số $$f(x)$$ đơn điệu tăng trên khoảng này.*

Nhận xét rằng để $$f(x)$$ đơn điệu tăng trên một khoảng ta không nhất thiết phải có $$f'(x)$$ là dương trên toàn bộ khoảng đó, mà chỉ cần một điều kiện yếu hơn.

> *Nếu $$f'(x) \ge 0$$ trên khoảng $$(a; b)$$ và chỉ có một số giá trị rời rạc của $$x$$ trên $$(a; b)$$ mà tại đó $$f'(x)$$ triệt tiêu, thì hàm số $$f(x)$$ đơn điệu tăng trên khoảng này.*

Thật vậy, lý luận tương tự như trên, ta có $$f(x)$$ là hàm “không giảm” trên $$(a; b)$$, nghĩa là

$$f(x_1) \le f(x_2), \forall x_1, x_2 \in (a; b), x_1 < x_2.$$

Khi đó, giả sử $$f(x_1) = f(x_2)$$ thì ta phải có $$f(x)$$ là hằng số trên toàn bộ đoạn $$[x_1; x_2]$$, suy ra $$f'(x)$$ triệt tiêu trên toàn bộ khoảng $$(a; b)$$.

**Ví dụ 5.** Hàm số $$y = x^3$$ đơn điệu tăng trên toàn bộ trục số nhưng đạo hàm của nó, $$f'(x) = 3x^2$$, bằng 0 khi $$x = 0$$.

Ngược lại ta có:

> *Nếu hàm số $$f(x)$$ đơn điệu tăng trên khoảng $$(a; b)$$ thì $$f'(x) \ge 0$$ trên khoảng này.*

Tất nhiên ta cũng có kết luận tương tự với trường hợp $$f'(x) < 0$$, $$f'(x) \le 0$$, khi đó hàm số $$f(x)$$ sẽ đơn điệu giảm (trên khoảng tương ứng).

**Ví dụ 6.** Chứng minh bất đẳng thức Bernoulli:

$$(1 + x)^a > 1 + ax,$$

với mọi số thực $$a > 1, x > 0$$.

*Lời giải.* Xét hàm số $$f(x) = (1 + x)^a - ax - 1$$. Ta có $$f(0) = 0, f'(x) = a(1 + x)^{a - 1} - a > 0$$, với mọi $$x > 0$$, do $$a > 1$$. Từ đó ta kết luận $$f(x)$$ đơn điệu tăng trên $$[0; +\infty)$$. Vậy $$f(x) > f(0)$$ với mọi $$x > 0$$.

### 2.6. Chứng minh nguyên lý cực trị

Về mặt trực quan, nguyên lý cực trị khá hiển nhiên. Tuy nhiên, cố gắng chứng minh điều hiển nhiên này lại đưa ta đến một câu hỏi nền tảng của Toán học, ở đó ta thấy rõ nhất khác biệt giữa Toán học và thực tế. Trong Phần I của bài viết đã nhắc tới Nghịch lý mũi tên, khi mà không gian và thời gian được phân chia thành những điểm và khoảnh khắc. Trong Toán học ta hình dung một đường thẳng hay một đường cong được lấp đầy bởi các điểm. Trong khi với đường thẳng ta chỉ có độ dài thì với điểm ta không có một kích thước nào hết. Trong Tự nhiên, Vật lý chỉ nghiên cứu được tới những kích thước của hạt cơ bản cỡ $$10^{-14}\text{ m}$$. Với Toán học thì con số $$10^{-14}$$ chỉ là một con số hữu hạn như bao con số khác, không thể dùng để nói về kích thước của một điểm được. Vậy một điểm chỉ là một khái niệm Toán học, không tồn tại trong thực tế. Tuy nhiên, sức mạnh của Toán học nằm ở chỗ, thông qua những lý luận có vẻ xa rời thực tế đó, người ta lại giải thích được rất nhiều hiện tượng tự nhiên, mô tả được các hạt nhân nguyên tử ở mức độ chính xác nhất có thể. Nhà khoa học vĩ đại Galileo đã nói “Toán học là ngôn ngữ mà Chúa Trời dùng để viết ra vũ trụ”.

Để chứng minh sự tồn tại của các giá trị nhỏ nhất và lớn nhất, trước tiên ta cần chứng minh rằng hàm số $$f(x)$$ liên tục trên đoạn $$[a; b]$$ là bị chặn, nghĩa là tồn tại các số $$m, M$$ sao cho

$$m \le f(x) \le M, \forall x \in [a; b].$$

Ta sẽ dùng phương pháp “tăng dần” để chứng minh điều này. Sau đó ta sẽ dùng phương pháp “giảm dần” để tìm giá trị $$M_0$$ bé nhất và $$m_0$$ lớn nhất sao cho ta vẫn có

$$m_0 \le f(x) \le M_0, \forall x \in [a; b].$$

*Phương pháp tăng dần:* Tồn tại số tự nhiên $$N_1$$ sao cho $$f(a) < N_1$$. Do $$\lim_{x \to a} f(x) = f(a)$$, nên tồn tại một số $$\varepsilon > 0$$, sao cho

$$f(x) < N_1, \forall x \in [a; a + \varepsilon].$$

Như vậy hàm $$f(x)$$ bị chặn trên trên đoạn $$[a; a + \varepsilon]$$. Xét tập hợp $$S$$ tất cả những giá trị $$s \in [a; b]$$ sao cho $$f(x)$$ bị chặn trên trên đoạn $$[a; s]$$. Ta thấy rằng nếu $$f(x)$$ bị chặn trên $$[a; s]$$ và $$s < b$$ thì ta có thể “nới” tính bị chặn của $$f(x)$$ lên $$[a; s + \varepsilon]$$ với $$\varepsilon > 0$$ nào đó. Ta chứng minh rằng $$S = [a; b]$$.

Thật vậy, vì tập hợp $$S$$ bị chặn bởi $$b$$ nên sẽ tồn tại giá trị $$b_1$$ nhỏ nhất sao cho $$b_1 \ge x, \forall x \in S$$. Nếu $$b_1 < b$$, thì ta có thể “nới” $$[a; b_1]$$ ra thành $$[a; b_1 + \varepsilon]$$ sao cho $$f(x)$$ vẫn bị chặn trên trên đoạn này, mâu thuẫn với việc chọn $$b_1$$. Từ đó ta kết luận $$b_1 = b$$. Vậy hàm $$f(x)$$ bị chặn trên trên đoạn $$[a; b]$$. Tương tự ta cũng có $$f(x)$$ bị chặn dưới.

*Phương pháp giảm dần:* Để xác định vị trí $$f(x)$$ nhận giá trị lớn nhất và nhỏ nhất. Vì $$f(x)$$ bị chặn trên trên $$[a; b]$$ nên tồn tại số tự nhiên $$N_0$$ nhỏ nhất, lớn hơn hoặc bằng mọi giá trị của $$f(x)$$ trên $$[a; b]$$. Như vậy tồn tại $$x_0 \in [a; b]$$ sao cho

$$N_0 - 1 < f(x_0) \le N_0.$$

Nếu dấu bằng xảy ra thì ta có điều phải chứng minh. Nếu không, thì tồn tại số thập phân với một chữ số sau dấu phẩy $$N_1$$ nhỏ nhất, lớn hơn hoặc bằng mọi giá trị của $$f(x)$$ trên $$[a; b]$$. Do đó tồn tại $$x_1 \in [a; b]$$ sao cho

$$N_1 - 0{,}1 < f(x_1) \le N_1.$$

Nếu dấu bằng xảy ra, ta có điều phải chứng minh. Nếu không ta lặp lại quá trình trên bằng cách xét số thập phân với hai chữ số sau dấu phẩy nhỏ nhất, lớn hơn mọi giá trị của $$f(x)$$... Quá trình này nếu dừng lại sau một số hữu hạn bước thì ta có ngay điều phải chứng minh. Nếu không, ta sẽ thu được hai dãy số vô hạn các số thập phân giảm dần:

$$N_0, N_1, \dots$$

và dãy vô hạn các số thực nằm trong đoạn $$[a; b]$$:

$$x_0, x_1, \dots$$

Do dãy $$N_0, N_1, \dots$$ là một dãy giảm và bị chặn dưới (bởi các giá trị của $$f(x)$$). Giá trị

$$N = \lim_{n \to \infty} N_n$$

chính là giá trị lớn nhất của $$f(x)$$ trên $$[a; b]$$. Thật vậy, dãy $$x_0, x_1, \dots$$ nằm trong khoảng đóng $$[a; b]$$ và do đó chứa một dãy con $$x_{n_0}, x_{n_1}, \dots$$ hội tụ tới một giá trị $$d$$ nào đó trong $$[a; b]$$, và do tính liên tục của hàm số $$f(x)$$, ta có $$f(d) = N$$.

Nhận xét, trong chứng minh trên ta đã thừa nhận hai khẳng định sau:

> 1. Giả sử $$S$$ là một tập bị chặn trên, khi đó tồn tại số $$M$$ nhỏ nhất thỏa mãn tính chất $$M \ge x, \forall x \in S$$;
> 2. Giả sử $$(x_n)_{n=1,2,\dots}$$ là một dãy các điểm trên đoạn $$[a; b]$$. Khi đó tồn tại một dãy con $$x_{n_1}, x_{n_2}, \dots$$ hội tụ tới điểm nào đó trong $$[a; b]$$.

Đây là một dạng phát biểu tương đương của tiên đề về tính đầy đủ của tập số thực – nghĩa là tập số thực được lấp đầy bởi các số thực, giống như đường thẳng được tạo thành từ các điểm. Tiên đề này là cơ sở để ta ứng mỗi số thực với một điểm trên trục số – cũng gọi là đường thẳng thực.

### Bài tập

1. Cho hàm số $$f(x)$$ trên khoảng $$(a; b)$$ thỏa mãn tính chất: với mọi $$x \in (a; b)$$, luôn tồn tại $$\varepsilon > 0$$ (phụ thuộc vào $$x$$), sao cho

$$\begin{cases}
f(x_1) < f(x) & \text{khi } x - \varepsilon < x_1 < x; \\
f(x) < f(x_1) & \text{khi } x < x_1 < x + \varepsilon.
\end{cases}$$

Chứng minh rằng $$f(x)$$ đồng biến trên khoảng $$(a; b)$$.

*Gợi ý.* Với mỗi $$c \in (a; b)$$ hãy xét tập $$S \subset (c; b)$$ các giá trị $$d$$ sao cho $$f(d) < f(c)$$, và chứng minh $$S = (c; b)$$ (hoặc $$S = \emptyset$$).

2. Ước lượng $$e^{0{,}01}$$ bằng cách sử dụng xấp xỉ $$f(x) \approx f(0) + f'(0)(x - 0)$$. So sánh ước lượng của bạn với giá trị thu được từ máy tính.
3. Chứng minh hàm số chẵn có đạo hàm là hàm số lẻ và ngược lại.
4. Hãy xác định những điểm trên mặt phẳng mà từ đó có thể vẽ được một, hai tiếp tuyến tới parabola $$y = x^2$$.
5. Hãy xác định những điểm trên mặt phẳng mà từ đó có thể vẽ được một, hai tiếp tuyến tới đồ thị hàm bậc ba $$y = x^3$$.
6\*. Tìm tất cả những hàm số $$f(x)$$ xác định trên toàn bộ đường thẳng thực và thỏa mãn điều kiện: số giao điểm của một đường thẳng $$(d)$$ trên mặt phẳng với đồ thị của $$f(x)$$ bằng số giao điểm của $$(d)$$ với parabola $$y = x^2$$.
7. Cho $$P(x)$$ là một đa thức. Biết rằng từ một điểm bất kỳ trên mặt phẳng đều có thể kẻ được ít nhất một tiếp tuyến tới đồ thị của $$P(x)$$. Chứng minh rằng $$P(x)$$ có bậc lẻ.
8. Từ điểm $$A(2; 1)$$ kẻ được bao nhiêu tiếp tuyến đến đồ thị hàm số $$y = x \cdot \ln x$$.
9. Xác định tham số $$m$$ sao cho parabola $$y = x^2 - mx + 1$$ cắt trục hoành tại hai điểm phân biệt và tiếp tuyến của parabola tại hai điểm đó vuông góc với nhau.
10. Xác định tham số $$m$$ sao cho đồ thị hàm số $$y = 2x^3 - 3(m + 3)x^2 + 18mx - 8$$ tiếp xúc với trục hoành.
11. Chứng minh rằng đồ thị hàm số $$y = 2x - 2\sin x$$ tiếp xúc với trục hoành.
12. Đường mòn dẫn vào một dãy núi có độ cao

$$y = x/3 + \sin x / 10 \text{ (mét)},$$

với $$x$$ là khoảng cách theo phương ngang tính từ đầu đường.
a) Tính độ dốc của con đường tại $$x = 10$$ mét và tại $$x = 20$$ mét.
b) Đường mòn có chỗ nào xuống dốc không? Hãy phác họa hình dáng con đường.
13. Tìm giá trị lớn nhất và nhỏ nhất của hàm số $$y = -2x^3 - 6x^2 + 2020$$ trên đoạn $$[-3; 2]$$.
14. Tìm giá trị lớn nhất và nhỏ nhất của hàm số $$y = x + \cos^2 x$$ trên đoạn $$\left[0; \frac{\pi}{4}\right]$$.
15. Tìm giá trị lớn nhất và nhỏ nhất của hàm số $$y = \sqrt{x - 1} + \sqrt{9 - x}$$ trên đoạn $$[3; 6]$$.
16. Tìm giá trị lớn nhất và nhỏ nhất của hàm số $$y = \frac{x + 1}{\sqrt{x^2 + 1}}$$ trên đoạn $$[-1; 2]$$.
17. Tìm cực trị của các hàm số $$y = x^4 - 2x^2 + 2020$$ và $$y = -\frac{1}{4}x^4 + \frac{1}{3}x^3$$.
18. Cho hàm số $$y = x^3 + mx + 5$$. Xác định tham số $$m$$ để đồ thị hàm số có hai điểm cực đại và cực tiểu. Trong trường hợp đó, viết phương trình đường thẳng đi qua các điểm cực đại và cực tiểu của đồ thị hàm số. Với giá trị nào của $$m$$ thì hai điểm cực đại và cực tiểu $$A(x_1; y_1)$$ và $$B(x_2; y_2)$$ thỏa mãn $$x_1 y_2 + x_2 y_1 = 1$$.
19. Cho hàm số $$f(x) = \frac{1}{(x - 5)^2}$$. Chứng minh rằng không tồn tại $$c \in (4; 6)$$ sao cho $$f(6) - f(4) = f'(c)(6 - 4)$$. Điều này có vi phạm định lý giá trị trung bình không?
20. Cho hàm số

$$f(x) = \begin{cases}
e^x - x - 1 & \text{khi } x > 0; \\
0 & \text{khi } x \le 0.
\end{cases}$$

Chứng minh rằng $$f(x)$$ thỏa mãn định lý giá trị trung bình trên đoạn $$[-1; 1]$$. Tìm điểm trung gian $$c$$ trong định lý. Vẽ đồ thị hàm số $$y = f(x)$$ và tiếp tuyến của đồ thị tại điểm có hoành độ $$c$$.
21. Tìm độ dốc của đường cát tuyến nối các điểm biên của đồ thị hàm số $$y = x^3 - 2x + 6$$ trong $$[1; 3]$$. Từ đó tìm tất cả các điểm $$c$$ trong đoạn $$[1; 3]$$ sao cho $$f'(c) = a$$, với $$a$$ là hệ số góc của cát tuyến nói trên.
22. Cho $$0 < a < b$$ và $$n \ge 1$$. Chứng minh rằng $$n a^{n - 1}(b - a) < b^n - a^n < n b^{n - 1}(b - a)$$.
23. Chứng minh rằng $$e^x > x + 1$$ với mọi $$x > 0$$.
24. Chứng minh rằng $$\sin x < x < \tan x$$ với mọi $$x \in \left(0; \frac{\pi}{2}\right)$$.
25. Chứng minh rằng $$x - \frac{x^3}{6} < \sin x < x$$ với mọi $$x > 0$$.
26. Chứng minh rằng $$\sin x + \tan x > 2x$$ với mọi $$x \in \left(0; \frac{\pi}{2}\right)$$.
27. Cho $$0 < \alpha < \beta < \frac{\pi}{2}$$. Chứng minh rằng $$\frac{\tan\alpha}{\alpha} < \frac{\tan\beta}{\beta}$$.
28. Chứng minh rằng $$\frac{2(x - 1)}{x + 1} < \ln x < \frac{x - 1}{\sqrt{x}}$$ với mọi $$x > 1$$.
29. Chứng minh rằng phương trình $$5x - 2\sin x + 4\cos x = 2020$$ có nhiều nhất một nghiệm.
30. Chứng minh rằng phương trình $$2x + 5\cos x = 2020$$ có nhiều nhất một nghiệm.

### Tài liệu tham khảo

- Wikipedia, *Bách khoa toàn thư mở*.
- E. Robson, J. Stedall. *The Oxford handbook of the history of mathematics*. Oxford University Press, 2009.

---

[^4]: Nhắc lại rằng số 0 rất đặc biệt, nó là số có giá trị tuyệt đối nhỏ nhất. Trong khi các số khác, cho dù nhỏ đến mấy, cũng có số nhỏ hơn (về giá trị tuyệt đối).
[^5]: Chẳng hạn, quỹ đạo của một vệ tinh, mái vòm của nhiều công trình kiến trúc, ... đều là đồ thị của hàm số. Tham khảo thêm các bài viết khác trên Pi, như *Hai kiến trúc, hai khối hình* (Pi Tập 4 – Số 1–2).
[^6]: Tất nhiên ta sẽ giả thiết $$\varepsilon$$ đủ nhỏ để khoảng $$(c - \varepsilon; c + \varepsilon)$$, nằm hoàn toàn trong khoảng $$(a; b)$$.
[^7]: Ở đây ta hiểu là đạo hàm một phía, nghĩa là tại $$a$$ ta chỉ xét số gia $$\Delta x > 0$$ còn ở $$b$$ ta chỉ xét số gia $$\Delta x < 0$$.
