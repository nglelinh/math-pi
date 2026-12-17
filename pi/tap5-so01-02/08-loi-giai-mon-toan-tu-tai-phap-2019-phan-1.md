---
layout: pi_article
issue_slug: "tap5-so01-02"
volume: 5
issue: "1-2"
year: 2021
slug: "08-loi-giai-mon-toan-tu-tai-phap-2019-phan-1"
section: "Các kỳ thi Toán"
title: "Lời giải bài thi môn Toán dành cho học sinh phân ban Khoa học trong kỳ thi Tú tài nước Pháp năm 2019 (Phần I)"
author: "Bùi Văn Biên"
pages: "54–60"
lang: vi
permalink: /pi/tap5-so01-02/08-loi-giai-mon-toan-tu-tai-phap-2019-phan-1/
---

*Bùi Văn Biên (Nice, Cộng hòa Pháp).*

## Một vài bình luận về chương trình Toán lớp 12 dành cho học sinh phân ban khoa học

Ở Pháp, các giáo viên được quyền tự do trong việc lựa chọn phương pháp, giáo trình và sách giáo khoa trong giảng dạy. Vậy nên, mỗi giáo viên phổ thông, trước ngày khai giảng đều tự chuẩn bị lộ trình giảng dạy riêng cho lớp học mà người đó phụ trách. Tuy nhiên, để tránh việc giáo viên xa rời những nội dung cần thiết trong chương trình phổ thông, hơn nữa là tránh việc học sinh bị hổng kiến thức, các giáo viên phải thiết kế các bài giảng dựa trên khung chương trình chung mà Bộ Giáo dục Pháp ấn định. Với môn Toán dành cho ban khoa học, khung chương trình chung của lớp 12 được chia thành 5 mảng chính là: Giải tích, Hình học, Xác suất thống kê, Chương trình Toán chuyên sâu và Thuật toán. Về mảng Giải tích học sinh cần nắm được các kiến thức về dãy số, giới hạn của hàm số, tính liên tục của hàm số trên một khoảng, định lý giá trị trung gian, đạo hàm, hàm số lượng giác, hàm số mũ, hàm logarit và tích phân. Về mảng Hình học, học sinh được học về số phức và hình học không gian (đường thẳng, mặt phẳng, hình học giải tích, tích vô hướng). Về mảng Xác suất thống kê, học sinh được học về xác suất có điều kiện, sự độc lập của hai biến cố, hàm mật độ (thông qua phân bố chuẩn, phân bố đều và phân bố mũ), định lý Moivre–Laplace, khoảng tin cậy và ước lượng. Đối với phần Toán chuyên sâu, học sinh được học về số học (các bài toán về mật mã RSA, Hill, Vigenère ..., định lý Bezout, định lý Gauss, số nguyên tố, đồng dư), ma trận và dãy số (các phép toán trên ma trận, ma trận nghịch đảo, lũy thừa ma trận, dạng ma trận của hệ tuyến tính, dãy ma trận, dạo chơi ngẫu nhiên, mô hình Ehrenfest ...). Cuối cùng là mảng Thuật toán, ở đó, học sinh cần nắm được các khái niệm cơ bản về biến, khai báo biến và biết cách viết một chương trình đơn giản có sử dụng các vòng lặp "for", "if", "while".

Sau đây, chúng tôi trình bày đáp án của hai bài toán đầu tiên của đề thi Toán trong kỳ thi tú tài năm 2019 của Pháp.

---

## Bài 1 (6 điểm): dành cho tất cả các thí sinh

### Phần A

Xét hàm số $$f$$ xác định trên tập số thực $$\mathbb{R}$$ bởi công thức:

$$f(x) = \frac{7}{2} - \frac{1}{2}(e^x + e^{-x}).$$

1. a) Tìm giới hạn của hàm số $$f$$ khi $$x$$ tiến tới $$+\infty$$.
   b) Chứng minh rằng hàm số $$f$$ đơn điệu giảm trong khoảng $$[0; +\infty)$$.
   c) Chứng minh rằng phương trình $$f(x) = 0$$ có một nghiệm duy nhất trên khoảng $$[0; +\infty)$$; ta sẽ ký hiệu nghiệm này là $$\alpha$$.
2. Với chú ý rằng, với mọi số thực $$x$$ ta có $$f(x) = f(-x)$$, hãy chứng minh rằng phương trình $$f(x) = 0$$ có đúng hai nghiệm thực và hai nghiệm đó đối nhau.

### Phần B

Các nhà kính kiểu đường hầm thường được sử dụng trong nông nghiệp nhằm hạn chế những ảnh hưởng xấu của thời tiết cũng như sự thay đổi nhiệt độ đột ngột với cây trồng, đặc biệt là với những loại cây yếu. Chúng được xây dựng từ các vòm kim loại giống hệt nhau, được cố định vào nền đất và được trùm lên trên bởi một lớp bạt nhựa.

Mặt phẳng được trang bị hệ trục toạ độ Đề-các vuông góc mà mỗi một đơn vị biểu diễn $$1\text{ m}$$. Hàm số $$f$$ và số thực $$\alpha$$ đã được định nghĩa trong phần **A**. Ta biểu diễn các vòm kim loại của nhà kính bởi đường cong $$\mathcal{C}$$ của hàm số $$f$$ trên khoảng $$[-\alpha; \alpha]$$. Dưới đây là biểu diễn của đường cong $$\mathcal{C}$$ trên khoảng $$[-\alpha; \alpha]$$.

![Đường cong C biểu diễn vòm kim loại trên khoảng [-alpha; alpha]](/public/pi/tap5-so01-02/figures/bac2019-arch.svg)

Chúng ta sẽ chấp nhận mà không cần chứng minh rằng đường cong $$\mathcal{C}$$ có trục tung là trục đối xứng.

1. Tính chiều cao của vòm kim loại.
2. a) Trong câu hỏi này, chúng ta muốn tính giá trị chính xác của độ dài của đường cong $$\mathcal{C}$$ trên khoảng $$[0; \alpha]$$. Biết rằng độ dài đó, theo đơn vị mét, được cho bởi tích phân:

$$I = \int_0^\alpha \sqrt{1 + \big(f'(x)\big)^2}\,dx.$$

Chứng minh rằng, với mọi số thực $$x$$, ta có:

$$1 + \big(f'(x)\big)^2 = \frac{1}{4}(e^x + e^{-x})^2.$$

   b) Từ đó suy ra giá trị của tích phân $$I$$ theo $$\alpha$$. Chứng minh rằng độ dài của mỗi vòm bằng $$e^\alpha - e^{-\alpha}$$ mét.

### Phần C

Giả sử chúng ta muốn xây dựng một nhà kính kiểu đường hầm. Chúng ta cố định trên nền đất $$4$$ vòm kim loại (được miêu tả ở trên) cách đều nhau $$1{,}5\text{ m}$$ như hình dưới đây.

![Nhà kính kiểu đường hầm gồm 4 vòm kim loại](/public/pi/tap5-so01-02/figures/bac2019-greenhouse.svg)

Ở mặt phía Nam, người ta dự định có một cửa ra vào, mô phỏng trên hình bằng hình chữ nhật $$ABCD$$, rộng $$1\text{ m}$$ và dài $$2\text{ m}$$. Chúng ta muốn biết lượng bạt (tính theo $$\text{m}^2$$) cần dùng để xây dựng nhà kính này. Phần bạt này gồm ba phần: một phần che mặt tiền phía bắc, một phần che mặt tiền phía nam (trừ cửa hình chữ nhật), phần còn lại có dạng hình chữ nhật dùng để che phần nóc của nhà kính.

1. Chứng minh rằng lượng bạt cần thiết để che kín hai mặt tiền phía nam và phía bắc, tính theo $$\text{m}^2$$, được cho bởi:

$$\mathcal{A} = 4 \int_0^\alpha f(x)\,dx - 2.$$

2. Giả sử giá trị xấp xỉ của $$\alpha$$ là $$1{,}92$$. Hãy tính tổng lượng bạt cần thiết, làm tròn tới $$\text{m}^2$$, để làm nhà kính này.

### Lời giải Bài 1

**Phần A**

1. (a). Từ những giới hạn cơ bản $$\lim_{x\to+\infty} e^x = +\infty$$ và $$\lim_{x\to+\infty} e^{-x} = 0$$, áp dụng quy tắc tính giới hạn ở vô cùng và giới hạn vô hạn cho một tổng ta được:

   $$\lim_{x\to+\infty} (e^x + e^{-x}) = +\infty.$$

   Tiếp tục áp dụng quy tắc trên cho tổng và tích ta được:

   $$\lim_{x\to+\infty} f(x) = -\infty.$$

   (b). Vì các hàm số $$x \mapsto e^x$$ và $$x \mapsto e^{-x}$$ có đạo hàm trong khoảng $$[0; +\infty)$$, nên bằng cách áp dụng tính chất đạo hàm của tổng và tích, ta khẳng định rằng hàm số $$f$$ cũng có đạo hàm trong khoảng $$[0; +\infty)$$ và với mọi $$x \in [0; +\infty)$$:

   $$f'(x) = -\frac{1}{2}\big(e^x + (-e^{-x})\big) = \frac{1}{2}(e^{-x} - e^x) = \frac{1}{2}e^{-x}(1 - e^{2x}).$$

   Vì với mỗi $$x > 0$$, ta có $$e^{2x} > 1$$, nên $$1 - e^{2x} < 0$$. Từ đó suy ra $$\forall x \in [0; +\infty), f'(x) < 0$$. Hơn nữa, $$f(x)$$ xác định khi $$x = 0$$. Ta kết luận rằng hàm số $$f$$ giảm nghiêm ngặt trong khoảng $$[0; +\infty)$$.

   (c). Theo kết quả của ý 1.a, $$\lim_{x\to+\infty} f(x) = -\infty$$, ta suy ra tồn tại $$M > 0$$ sao cho $$f(M) < 0$$. Hơn nữa, $$f(0) = \frac{7}{2} - \frac{1}{2}(e^0 + e^{-0}) = \frac{5}{2} > 0$$ và hàm số $$f$$ liên tục trên đoạn $$[0, M]$$. Theo định lý giá trị trung gian, tồn tại $$\alpha \in [0, M]$$ sao cho: $$f(\alpha) = 0$$. Nói cách khác, phương trình $$f(x) = 0$$ có nghiệm $$\alpha$$ trên khoảng $$[0; +\infty)$$. Nghiệm này là duy nhất vì hàm $$f$$ giảm nghiêm ngặt trên khoảng $$[0; +\infty)$$ (xem ý 1.b).

2. Theo ý 1.c, ta biết rằng phương trình $$f(x) = 0$$ có nghiệm duy nhất $$x = \alpha$$ trên khoảng $$[0; +\infty)$$. Lưu ý rằng:

   $$\forall x \in \mathbb{R}, \quad f(-x) = \frac{7}{2} - \frac{1}{2}\big(e^{-x} + e^{-(-x)}\big) = \frac{7}{2} - \frac{1}{2}(e^x + e^{-x}) = f(x).$$

   Nói cách khác, hàm số $$f$$ là hàm số chẵn. Do đó, một giá trị $$x \in (-\infty, 0)$$ là nghiệm của phương trình $$f(x) = 0$$ khi và chỉ khi $$f(-x) = 0$$. Hơn nữa, với mỗi giá trị $$x \in (-\infty, 0)$$ ta có $$-x \in [0, +\infty)$$, do vậy $$f(-x) = 0$$ khi và chỉ khi $$-x = \alpha \Leftrightarrow x = -\alpha$$. Như vậy trên khoảng $$(-\infty, 0)$$, phương trình $$f(x) = 0$$ có nghiệm duy nhất $$x = -\alpha$$. Từ đó ta kết luận rằng với mọi số thực $$x$$, phương trình $$f(x) = 0$$ có đúng hai nghiệm thực đối nhau.

**Phần B**

1. Vì $$f$$ là hàm chẵn, ta suy ra trục đối xứng của đường cong $$\mathcal{C}$$ chính là trục tung $$(Oy)$$. Vì chiều cao của vòm kim loại không được định nghĩa một cách cụ thể ở đề bài nên ta có thể định nghĩa theo hai cách như sau: hoặc là giá trị của hàm số $$f$$ tại $$x = 0$$, hoặc là khoảng cách giữa giá trị lớn nhất và giá trị nhỏ nhất của hàm số $$f$$ trên khoảng $$[-\alpha; \alpha]$$.

   Theo cách định nghĩa thứ nhất, chiều cao của mỗi vòm kim loại được tính bởi:

   $$h = f(0) = \frac{7}{2} - \frac{1}{2}(e^0 + e^{-0}) = \frac{5}{2} = 2{,}5\text{ m}.$$

   Theo cách định nghĩa thứ hai, vì hàm số $$f$$ giảm nghiêm ngặt trên khoảng $$[0; \alpha]$$ và $$f$$ là hàm chẵn trên khoảng $$[-\alpha; \alpha]$$, ta suy ra $$f$$ tăng nghiêm ngặt trên khoảng $$[-\alpha; 0]$$. Từ đó suy ra hàm số $$f$$ đạt giá trị lớn nhất tại $$0$$ và đạt giá trị nhỏ nhất tại $$-\alpha$$ và $$\alpha$$ (vì $$f(-\alpha) = f(\alpha) = 0$$). Chiều cao của vòm kim loại, do đó được tính bởi:

   $$h = f(0) - f(\alpha) = \frac{7}{2} - \frac{1}{2}(e^0 + e^{-0}) - 0 = \frac{5}{2} = 2{,}5\text{ m}.$$

2. (a). Lập luận tương tự như phần **A**, ý 1.b, ta chứng minh được rằng hàm số $$f$$ có đạo hàm trên $$\mathbb{R}$$, và đạo hàm của $$f$$ được cho bởi:

   $$\forall x \in \mathbb{R}, \quad f'(x) = \frac{1}{2}(e^{-x} - e^x).$$

   Sử dụng công thức trên, ta được:

   $$\begin{aligned}
   1 + \big(f'(x)\big)^2 &= 1 + \frac{1}{4}(e^{-x} - e^x)^2 \\
   &= \frac{4 + e^{-2x} + e^{2x} - 2e^{-x}e^x}{4} \\
   &= \frac{e^{-2x} + 2 + e^{2x}}{4} = \frac{1}{4}(e^{-x} + e^x)^2.
   \end{aligned}$$

   (b). Theo ý 2.a,

   $$\forall x \in \mathbb{R}, \quad \sqrt{1 + \big(f'(x)\big)^2} = \sqrt{\frac{1}{4}(e^{-x} + e^x)^2} = \frac{1}{2}\lvert e^{-x} + e^x \rvert = \frac{1}{2}(e^{-x} + e^x).$$

   Từ đó suy ra:

   $$\begin{aligned}
   I &= \int_0^\alpha \sqrt{1 + \big(f'(x)\big)^2}\,dx = \frac{1}{2}\int_0^\alpha (e^{-x} + e^x)\,dx \\
   &= \frac{1}{2}\int_0^\alpha (e^x - e^{-x})'\,dx \\
   &= \frac{1}{2}(e^\alpha - e^{-\alpha}) - \frac{1}{2}(e^0 - e^{-0}) \\
   &= \frac{1}{2}(e^\alpha - e^{-\alpha}).
   \end{aligned}$$

   Vì hàm số $$f$$ là chẵn nên chiều dài của đường cong $$\mathcal{C}$$ trên đoạn $$[-\alpha; 0]$$ bằng chiều dài trên đoạn $$[0; \alpha]$$ và bằng $$I$$. Do vậy chiều dài của mỗi vòm bằng $$2I$$, tức $$e^\alpha - e^{-\alpha}$$, đơn vị độ dài ở đây là mét.

**Phần C**

1. Lượng bạt cần thiết để che kín mặt tiền phía bắc $$A_B$$ chính là diện tích được giới hạn bởi vòm kim loại và mặt đất, hay nói cách khác, đó chính là phần diện tích giới hạn bởi đường cong của hàm số $$f$$, các đường thẳng $$x = -\alpha$$ và $$x = \alpha$$ và trục hoành. Do đó,

   $$A_B = \int_{-\alpha}^\alpha f(x)\,dx.$$

   Mặt khác, theo lập luận ở phần **A**, ý 2, ta có hàm số $$f$$ là hàm chẵn, vì vậy:

   $$A_B = 2\int_0^\alpha f(x)\,dx.$$

   Lập luận tương tự, lượng bạt cần thiết để che kín mặt tiền phía nam, khi chưa bỏ đi phần diện tích cửa hình chữ nhật, được tính bởi:

   $$A_N = 2\int_0^\alpha f(x)\,dx.$$

   Do diện tích của phần cửa hình chữ nhật là $$2 \times 1 = 2\text{ m}^2$$, nên lượng bạt cần thiết để che kín hai mặt tiền phía nam và phía bắc (bỏ đi phần cửa hình chữ nhật) được tính bởi:

   $$\mathcal{A} = A_B + A_N - 2 = 4\int_0^\alpha f(x)\,dx - 2.$$

2. Theo kết quả của ý 1, ta có:

   $$\begin{aligned}
   \mathcal{A} &= 4\int_0^\alpha f(x)\,dx - 2 \\
   &= 4\int_0^\alpha \left(\frac{7}{2} - \frac{1}{2}(e^x + e^{-x})\right)\,dx - 2 \\
   &= 4\int_0^\alpha \left(\frac{7}{2}x - \frac{1}{2}(e^x - e^{-x})\right)'\,dx - 2 \\
   &= 4\left(\frac{7}{2}\alpha - \frac{1}{2}(e^\alpha - e^{-\alpha})\right) - 4\left(-\frac{1}{2}(e^0 - e^{-0})\right) - 2 \\
   &= 14\alpha - 2(e^\alpha - e^{-\alpha}) - 2.
   \end{aligned}$$

   Mặt khác, khoảng cách giữa vòm kim loại đầu tiên và vòm kim loại cuối cùng là $$3 \times 1{,}5 = 4{,}5\text{ m}$$ và chiều dài của mỗi vòm kim loại, theo kết quả phần **B**, ý 2.b được tính bởi $$2I = e^\alpha - e^{-\alpha}$$. Diện tích phần bạt dùng để che nóc nhà kính chính là diện tích hình chữ nhật với các cạnh có độ dài tương ứng là $$2I$$ và $$4{,}5\text{ m}$$ và được cho bởi: $$4{,}5 \times 2I = 4{,}5(e^\alpha - e^{-\alpha})$$.

   Do vậy, với giá trị xấp xỉ của $$\alpha$$ là $$1{,}92$$, tổng lượng bạt cần thiết để làm nhà kính là:

   $$\mathcal{A} + 4{,}5 \times 2I = 14\alpha + 2{,}5(e^\alpha - e^{-\alpha}) - 2 \approx 42\text{ m}^2.$$

---

## Bài 2 (5 điểm): dành cho tất cả các thí sinh

### Phần A

Một công ty phần mềm sản xuất hai loại trò chơi điện tử: trò chơi điện tử loại $$A$$ và trò chơi điện tử loại $$B$$.

Thời gian của mỗi ván của trò chơi điện tử loại $$A$$ và loại $$B$$, tính theo phút, có thể được mô hình hóa bằng hai biến ngẫu nhiên $$X_A$$ và $$X_B$$.

Biến ngẫu nhiên $$X_A$$ tuân theo luật phân phối đều trên khoảng $$[9; 25]$$.

Biến ngẫu nhiên $$X_B$$ tuân theo luật phân phối chuẩn (hay phân phối Gauss) với giá trị trung bình $$\mu$$ và độ lệch chuẩn $$3$$. Đồ thị của hàm mật độ của luật phân phối chuẩn và trục đối xứng của nó được cho bởi hình dưới đây.

![Đồ thị hàm mật độ của phân phối chuẩn X_B](/public/pi/tap5-so01-02/figures/bac2019-normal.svg)

1. a) Hãy tính thời gian trung bình của một ván chơi của trò chơi điện tử $$A$$.
   b) Xác định (nhờ vào đồ thị) thời gian trung bình của một ván chơi của trò chơi điện tử $$B$$.
2. Chúng ta chọn ngẫu nhiên một trò chơi điện tử, với xác suất chọn như nhau. Hãy tính xác suất để thời gian của một ván chơi nhỏ hơn $$20$$ phút. (Kết quả được làm tròn tới hàng phần trăm).

### Phần B

Giả sử rằng, ngay khi một người chơi hoàn thành một ván chơi, người đó được gợi ý chơi tiếp một ván mới theo mô hình dưới đây:
- Nếu người chơi kết thúc một ván của trò chơi $$A$$, người đó được gợi ý chơi tiếp một ván mới của trò chơi $$A$$ với xác suất là $$0{,}8$$;
- Nếu người chơi kết thúc một ván của trò chơi $$B$$, người đó được gợi ý chơi tiếp một ván mới của trò chơi $$B$$ với xác suất là $$0{,}7$$.

Với mọi số nguyên $$n \ge 1$$, ký hiệu $$A_n$$ và $$B_n$$ là các biến cố sau:
- $$A_n$$: "ván thứ $$n$$ là trò chơi $$A$$".
- $$B_n$$: "ván thứ $$n$$ là trò chơi $$B$$".

Với mọi số nguyên $$n \ge 1$$, ký hiệu $$a_n$$ là xác suất của biến cố $$A_n$$.

1. a) Điền vào các chỗ trống trong sơ đồ xác suất hình cây sau:

![Sơ đồ xác suất hình cây chưa điền đủ](/public/pi/tap5-so01-02/figures/bac2019-tree.svg)

   b) Chứng minh rằng, với mọi $$n \ge 1$$, ta có

$$a_{n+1} = 0{,}5 a_n + 0{,}3.$$

Trong phần tiếp theo của bài toán, ký hiệu $$a$$ (với $$a$$ là số thực trong khoảng $$[0; 1]$$) là xác suất mà người chơi chơi trò chơi $$A$$ ở ván đầu tiên. Như vậy, dãy số $$(a_n)$$ được xác định bởi: $$a_1 = a$$ và với mọi số nguyên $$n \ge 1$$, $$a_{n+1} = 0{,}5 a_n + 0{,}3$$.

2. *Nghiên cứu một trường hợp cụ thể.* Trong câu này, ta giả sử $$a = 0{,}5$$.
   a) Chứng minh bằng quy nạp rằng với mọi số nguyên $$n \ge 1$$, ta có $$0 \le a_n \le 0{,}6$$.
   b) Chứng minh rằng dãy $$(a_n)$$ tăng.
   c) Chứng minh rằng dãy $$(a_n)$$ hội tụ và xác định giới hạn của nó.
3. *Nghiên cứu trường hợp tổng quát.* Trong câu này, $$a$$ là một số thực trong khoảng $$[0; 1]$$. Giả sử dãy số $$u_n$$ với mọi số nguyên dương $$n \ge 1$$ cho bởi: $$u_n = a_n - 0{,}6$$.
   a) Chứng minh rằng dãy $$(u_n)$$ là một cấp số nhân.
   b) Từ đó suy ra rằng với mọi số nguyên $$n \ge 1$$, ta có: $$a_n = (a - 0{,}6) \times 0{,}5^{n-1} + 0{,}6$$.
   c) Xác định giới hạn của dãy $$(a_n)$$. Giới hạn này có phụ thuộc vào giá trị của $$a$$ không?
   d) Công ty này có đăng một quảng cáo ở đầu mỗi ván của trò chơi $$A$$ và một quảng cáo khác ở đầu mỗi ván của trò chơi $$B$$. Quảng cáo nào sẽ được xem nhiều nhất bởi một người chơi thích chơi liên tục?

### Lời giải Bài 2

**Phần A**

1. (a). Thời gian trung bình của một ván chơi của trò chơi điện tử $$A$$ chính là kỳ vọng của biến ngẫu nhiên $$X_A$$, vì biến ngẫu nhiên này tuân theo luật phân phối đều trên khoảng $$[9; 25]$$, nên kỳ vọng của nó là:

   $$E(X_A) = \frac{25 + 9}{2} = 17.$$

   Như vậy, thời gian trung bình của một ván chơi của trò chơi điện tử $$A$$ là $$17$$ phút.

   (b). Biến ngẫu nhiên $$X_B$$ tuân theo luật phân phối chuẩn, nên kỳ vọng của nó chính là hoành độ của đỉnh đồ thị của hàm mật độ. Nhờ vào đồ thị, ta có: $$E(X_B) = 17$$. Do đó, thời gian trung bình của một ván chơi của trò chơi điện tử $$B$$ cũng là $$17$$ phút.

2. Gọi $$X$$ là biến ngẫu nhiên tương ứng với cách chọn loại trò chơi điện tử. $$X$$ có thể nhận giá trị $$A$$ hoặc $$B$$ với cùng xác suất là $$0{,}5$$. Gọi $$T$$ là biến ngẫu nhiên tương ứng với thời gian trung bình của một ván chơi. Ta cần tính xác suất $$P(T < 20)$$.

   Theo công thức xác suất toàn phần, ta có:

   $$\begin{aligned}
   P(T < 20) &= P(T < 20; X = A) + P(T < 20; X = B) \\
   &= P(X = A) P(T < 20 \mid X = A) + P(X = B) P(T < 20 \mid X = B) \\
   &= 0{,}5 P(X_A < 20) + 0{,}5 P(X_B < 20).
   \end{aligned}$$

   Vì biến ngẫu nhiên $$X_A$$ tuân theo luật phân phối đều trên khoảng $$[9; 25]$$, nên:

   $$P(X_A < 20) = \frac{20 - 9}{25 - 9} = 0{,}6875.$$

   Vì biến ngẫu nhiên $$X_B$$ tuân theo phân phối chuẩn với trung bình $$\mu = 17$$ và độ lệch chuẩn $$\sigma = 3$$, nên nhờ vào máy tính bỏ túi, ta tính được $$P(X_B < 20) = 0{,}8413$$.

   Từ đó ta kết luận rằng xác suất để thời gian trung bình của mỗi hiệp nhỏ hơn $$20$$ phút là: $$P(T < 20) = 0{,}5(0{,}6875 + 0{,}8413) \approx 0{,}76$$.

**Phần B**

1. (a). Dựa vào thông tin bài ra ta có sơ đồ cây hoàn thành như sau:

![Sơ đồ xác suất hình cây hoàn chỉnh](/public/pi/tap5-so01-02/figures/bac2019-tree-sol.svg)

   (b). Với mọi $$n \ge 1$$, áp dụng công thức xác suất toàn phần, ta có:

   $$P(A_{n+1}) = P(A_{n+1} \cap A_n) + P(A_{n+1} \cap B_n) = P(A_n) P(A_{n+1} \mid A_n) + P(B_n) P(A_{n+1} \mid B_n).$$

   Dựa vào thông tin trên sơ đồ cây ở ý 1.a, ta có $$P(A_{n+1} \mid A_n) = 0{,}8$$ và $$P(A_{n+1} \mid B_n) = 0{,}3$$, do đó:

   $$\forall n \ge 1, \quad P(A_{n+1}) = 0{,}8 P(A_n) + 0{,}3 P(B_n).$$

   Chuyển qua ký hiệu dãy số, ta được: $$\forall n \ge 1, a_{n+1} = 0{,}8 a_n + 0{,}3(1 - a_n) = 0{,}5 a_n + 0{,}3$$.

2. (a). Trường hợp $$a = 0{,}5$$. Với mọi số nguyên dương $$n$$, ta ký hiệu $$P_n : 0 \le a_n \le 0{,}6$$.

   Với $$n = 1$$, ta có $$a_1 = a$$ và $$0 \le a_1 \le 0{,}6$$. Do đó mệnh đề $$P_1$$ đúng.

   Giả sử rằng mệnh đề $$P_n$$ đúng với một số nguyên dương $$n$$ nào đó, nghĩa là $$0 \le a_n \le 0{,}6$$. Suy ra:

   $$0{,}3 \le 0{,}5 a_n + 0{,}3 \le 0{,}6.$$

   Mặt khác, theo kết quả đã chứng minh ở phần 1.b, ta có $$a_{n+1} = 0{,}5 a_n + 0{,}3$$. Ta kết luận rằng $$0{,}3 \le a_{n+1} \le 0{,}6$$, hay nói cách khác mệnh đề $$P_{n+1}$$ đúng. Theo nguyên lý quy nạp, ta kết luận rằng với mọi số nguyên dương $$n$$: $$0 \le a_n \le 0{,}6$$.

   (b). Với mọi $$n \ge 1$$, $$a_{n+1} - a_n = -0{,}5 a_n + 0{,}3 = -0{,}5(a_n - 0{,}6)$$. Theo kết quả của ý 2.a, với mọi $$n \ge 1$$, ta có $$a_n \le 0{,}6$$, do đó $$a_n - 0{,}6 \le 0$$. Từ đó suy ra $$a_{n+1} - a_n \ge 0$$, hay nói cách khác dãy số $$(a_n)_{n\ge 1}$$ tăng.

   (c). Theo kết quả nhận được ở 2.a và 2.b, dãy số $$(a_n)_{n\ge 1}$$ tăng và bị chặn trên bởi $$0{,}6$$. Do đó dãy số $$(a_n)_{n\ge 1}$$ hội tụ tới giới hạn $$l$$ (theo định lý quen biết về giới hạn của các dãy đơn điệu) là nghiệm của phương trình $$l = 0{,}5l + 0{,}3$$. Giải phương trình này ta được giới hạn của dãy $$(a_n)_{n\ge 1}$$ khi $$n$$ tiến tới $$+\infty$$ là $$l = 0{,}6$$.

3. Trường hợp tổng quát $$a \in [0; 1)$$. Với mọi $$n \ge 1$$, ta xét dãy số $$u_n = a_n - 0{,}6$$.

   (a). Với mọi $$n \ge 1$$, ta có:

   $$\begin{aligned}
   u_{n+1} &= a_{n+1} - 0{,}6 = 0{,}5 a_n + 0{,}3 - 0{,}6 \\
   &= 0{,}5 a_n - 0{,}3 = 0{,}5(a_n - 0{,}6) \\
   &= 0{,}5 u_n.
   \end{aligned}$$

   Từ đó suy ra dãy $$(u_n)_{n\ge 1}$$ là cấp số nhân với công bội $$0{,}5$$ và số hạng đầu tiên $$u_1 = a_1 - 0{,}6 = a - 0{,}6$$.

   (b). Vì $$(u_n)_{n\ge 1}$$ là cấp số nhân với công bội $$0{,}5$$, nên số hạng tổng quát $$u_n$$ được cho bởi công thức: $$u_n = u_1 \times 0{,}5^{n-1}$$. Bằng cách thay thế $$u_n$$ bởi $$a_n - 0{,}6$$ và $$u_1$$ bởi $$a - 0{,}6$$ ta được:

   $$\forall n \ge 1, \quad a_n = (a - 0{,}6) \times 0{,}5^{n-1} + 0{,}6.$$

   (c). Vì $$-1 < 0{,}5 < 1$$, nên $$\lim_{n\to+\infty} 0{,}5^{n-1} = 0$$. Bằng cách áp dụng quy tắc tính giới hạn cho tổng và tích, giới hạn của dãy số $$(a_n)_{n\ge 1}$$ khi $$n$$ tiến tới $$+\infty$$ là $$0{,}6$$ và giới hạn này không phụ thuộc vào giá trị của $$a$$.

   (d). Nhắc lại rằng $$a_n$$ tương ứng với xác suất để ở ván chơi thứ $$n$$ người chơi chọn trò chơi $$A$$. Ký hiệu $$b_n$$ xác suất để ở ván chơi thứ $$n$$ người chơi chọn trò chơi $$B$$. Ta có $$a_n + b_n = 1$$. Theo kết quả 3.c, ta suy ra giới hạn của dãy số $$(b_n)_{n\ge 1}$$ khi $$n$$ tiến tới $$+\infty$$ là $$1 - 0{,}6 = 0{,}4$$. Như vậy, khi số ván chơi $$n$$ đủ lớn, xác suất để người chơi chọn trò chơi $$A$$ lớn hơn xác suất để người chơi chọn trò chơi $$B$$. Do vậy loại quảng cáo được xem nhiều nhất chính là loại quảng cáo ở đầu mỗi hiệp của trò chơi $$A$$.

*(Xem tiếp kỳ sau)*
