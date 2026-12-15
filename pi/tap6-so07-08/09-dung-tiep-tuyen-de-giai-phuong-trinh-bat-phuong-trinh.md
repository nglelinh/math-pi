---
layout: pi_article
issue_slug: "tap6-so07-08"
volume: 6
issue: "7-8"
year: 2022
slug: "dung-tiep-tuyen-de-giai-phuong-trinh-bat-phuong-trinh"
section: "Học cùng Pi"
title: "Dùng tiếp tuyến để giải phương trình, bất phương trình"
author: "Trần Văn Lâm"
pages: "34–37"
lang: vi
permalink: /pi/tap6-so07-08/dung-tiep-tuyen-de-giai-phuong-trinh-bat-phuong-trinh/
---

*Thái Nguyên.*

Trong bài viết này, tác giả xin giới thiệu với bạn đọc phương pháp sử dụng tiếp tuyến để giải một số bài toán về phương trình, bất phương trình thông qua tính lồi, lõm của hàm số.

### 1. Khái niệm về tính lồi, lõm và điểm uốn của đồ thị

Xét đồ thị $$ACB$$ của hàm số $$y = f(x)$$ biểu diễn trong hình dưới đây. Ta giả thiết rằng tại mọi điểm của nó, đồ thị đã cho đều có tiếp tuyến. Tại mọi điểm của cung $$AC$$ tiếp tuyến luôn luôn ở *phía trên* của $$AC$$, ta nói $$AC$$ là một *cung lồi*. Nếu $$a$$ là hoành độ của $$A$$ và $$c$$ là hoành độ của $$C$$ thì khoảng $$(a; c)$$ được gọi là một khoảng lồi của đồ thị. Tại mỗi điểm của cung $$CB$$ tiếp tuyến luôn luôn ở *phía dưới* của $$CB$$. Ta nói $$CB$$ là một *cung lõm*. Nếu $$c$$ là hoành độ của $$C$$, $$b$$ là hoành độ của $$B$$ thì khoảng $$(c; b)$$ được gọi là một khoảng lõm của đồ thị.

![Đồ thị hàm số có cung lồi AC, điểm uốn C và cung lõm CB](/public/pi/tap6-so07-08/figures/fig-09-convex-concave.svg)

Điểm phân cách giữa cung lồi và cung lõm được gọi là *điểm uốn*. Điểm $$C$$ của đồ thị trong hình là điểm uốn.

Nói cách khác thì: Nếu hàm số $$y = f(x)$$ có đạo hàm trên khoảng $$I$$ ta nói rằng

*a)* Đồ thị $$(C)$$ của hàm số $$y = f(x)$$ *lồi* trên khoảng $$I$$ nếu tiếp tuyến của $$(C)$$ tại mỗi điểm của nó đều nằm phía trên đồ thị.

*b)* Đồ thị $$(C)$$ của hàm số $$y = f(x)$$ *lõm* trên khoảng $$I$$ nếu tiếp tuyến của nó tại mỗi điểm của nó đều nằm phía dưới đồ thị.

**Nhận xét:** Một hàm được gọi là lồi (tương ứng, lõm) nếu đồ thị của nó là lồi (tương ứng, lõm). Đồ thị hàm lồi có hình dạng giống như một cái mũ $$\cap$$ còn của hàm lõm thì có hình dạng giống như một cái cốc $$\cup$$.

### 2. Dấu hiệu lồi, lõm và điểm uốn của đồ thị

Ta thừa nhận dấu hiệu lồi, lõm sau đây:

**Định lý:** Cho hàm số $$y = f(x)$$ có đạo hàm đến cấp hai trên khoảng $$I$$.

1) Nếu $$f''(x) < 0$$ với mọi $$x \in I$$ thì đồ thị của hàm số *lồi* trên khoảng đó.

2) Nếu $$f''(x) > 0$$ với mọi $$x \in I$$ thì đồ thị của hàm số *lõm* trên khoảng đó.

**Định lý:** Giả sử hàm số $$y = f(x)$$ có đạo hàm cấp hai trên một khoảng $$I$$ chứa điểm $$x_0$$. Nếu $$f''(x_0) = 0$$ và $$f''(x)$$ đổi dấu khi $$x$$ qua điểm $$x_0$$ thì $$U(x_0; f(x_0))$$ là một điểm uốn của đồ thị hàm số $$y = f(x)$$.

Tại điểm uốn tiếp tuyến đi xuyên qua đồ thị.

### 3. Điều kiện để hai đường cong tiếp xúc nhau

Điều kiện để hai đường cong $$y = f(x)$$ và $$y = g(x)$$ tiếp xúc nhau là hệ phương trình sau có nghiệm và nghiệm của hệ là hoành độ giao điểm của hai đường cong đó

$$\begin{cases} f(x) = g(x) \\ f'(x) = g'(x) \end{cases} \qquad (*)$$

Vậy, đồ thị của $$f$$ và $$g$$ tiếp xúc nhau tại $$x_0$$ khi và chỉ khi $$x_0$$ là nghiệm của hệ $$(*)$$.

Thêm vào đó, nếu hai đường cong $$y = f(x)$$ và $$y = g(x)$$ có tính lồi lõm trái ngược nhau, ngoài ra có chung nhau tiếp tuyến thì khi đó phương trình $$f(x) = g(x)$$ có nghiệm duy nhất.

![Hai đường cong tiếp xúc nhau tại M0](/public/pi/tap6-so07-08/figures/fig-09-tangent-curves.svg)

Cần phải chú ý rằng nhiều tài liệu trong và ngoài nước hiện nay định nghĩa về tính lồi (convex), lõm (concave) của đồ thị hàm số khác như đã nêu ở trên. Cụ thể là hàm lồi trong bài viết này được gọi là hàm lõm trong một số tài liệu, còn hàm lõm trong bài viết này thì lại được họ gọi là hàm lồi.

*Ta sẽ vận dụng những tính chất và nhận xét trên để ứng dụng trong việc giải một số bài toán về phương trình, bất phương trình, đây cũng chính là cơ sở của phương pháp tiếp tuyến trên.*

### 4. Các ví dụ

Trong bài viết này chúng ta viết tắt VT cho vế trái, VP cho vế phải. Việc kiểm tra dấu hiệu lồi, lõm của hàm số bằng cách tính đạo hàm cấp hai trong một số ví dụ sẽ được dành cho bạn đọc.

**Ví dụ 1.** Giải phương trình

$$x^2 - 2x + 5 = \sqrt{x + 3} + \sqrt{5 - x}.$$

*Lời giải.* Điều kiện $$-3 \le x \le 5$$. Vế trái là hàm lõm còn vế phải là hàm lồi (bạn đọc tự kiểm tra), chúng có chung tiếp tuyến tại $$(1; 4)$$. Vậy $$x = 1$$ là nghiệm duy nhất của phương trình.

**Nhận xét:** Bài tập kiểu như trên rất quen thuộc với nhiều bạn đọc, phương pháp thường dùng là đánh giá bất đẳng thức. Ở đây, chúng ta sử dụng tiếp cận khác thông qua tiếp tuyến.

Ta sẽ đến với những ví dụ khác, đòi hỏi đến cả kỹ năng nhẩm nghiệm.

**Ví dụ 2.** Giải phương trình

$$\sqrt[6]{6x - 5} = \frac{x^7}{8x^2 - 10x + 3}.$$

*Lời giải.* Điều kiện $$x \ge \frac{5}{6}$$. Với $$x \ge \frac{5}{6}$$ thì $$VT$$ là hàm lồi, liên tục, vì vậy đồ thị hàm số nằm dưới tiếp tuyến của nó tại điểm $$x = 1$$ là $$y = x + 1$$. Với $$x \ge \frac{5}{6}$$ thì $$VP$$ là hàm lõm, liên tục, vì vậy đồ thị hàm số nằm trên tiếp tuyến của nó tại điểm $$x = 1$$ là $$y = x + 1$$.

Vậy $$x = 1$$ là nghiệm duy nhất của phương trình.

**Ví dụ 3.** Cho hai hàm số $$f(x)$$ và $$g(x)$$ được xác định như sau:

$$f(x) = \sqrt{13x^2 - 6x + 10} + \sqrt{5x^2 - 13x + \frac{17}{2}} + \sqrt{17x^2 - 48x + 36}$$

và $$g(x) = \frac{1}{2}(36x - 8x^2 - 21)$$.

Giải phương trình $$f(x) = g(x)$$.

*Lời giải.* Điều kiện $$x \in \mathbb{R}$$. Đặt $$h(x) = f(x) - g(x)$$.

Không khó để chỉ ra $$h(x)$$ là hàm lõm, liên tục. Nhận thấy $$h\left(\frac{3}{2}\right) = 0$$ và $$h'\left(\frac{3}{2}\right) = 0$$, do đó đồ thị hàm số tiếp xúc với trục hoành tại điểm $$x = \frac{3}{2}$$.

Vậy $$x = \frac{3}{2}$$ là nghiệm duy nhất của phương trình của bài toán.

**Ví dụ 4.** Giải phương trình

$$x\sqrt{x^2 + 6} + (x + 1)\sqrt{x^2 + 2x + 7} = \frac{13}{5}(2x + 1).$$

*Lời giải.* Điều kiện $$x \in \mathbb{R}$$. Đặt $$g(x) = x\sqrt{x^2 + 6}$$ và $$f(x) = g(x + 1) + g(x)$$.

Ta dễ kiểm tra thấy rằng:

*a)* $$g(x)$$ là hàm lẻ và $$g''(x)$$ cũng là hàm lẻ; hơn nữa ta cũng có $$f\left(-\frac{1}{2}\right) = f''\left(-\frac{1}{2}\right) = 0$$.

*b)* $$g(x)$$ và $$g''(x)$$ là hàm đồng biến, suy ra $$f(x)$$ và $$f''(x)$$ cũng là hàm đồng biến.

*c)* Tiếp tuyến với đồ thị của hàm số $$f(x)$$ tại $$x = -\frac{1}{2}$$ là $$y = \frac{13}{5}(2x + 1)$$.

Vậy đồ thị hàm số $$f(x)$$ nằm dưới tiếp tuyến của nó khi $$x < -\frac{1}{2}$$ và đồ thị hàm số $$f(x)$$ nằm trên tiếp tuyến của nó khi $$x > -\frac{1}{2}$$.

Vậy $$x = -\frac{1}{2}$$ là nghiệm duy nhất của phương trình.

**Chú ý:** Ở ví dụ này nghiệm của phương trình chính là hoành độ điểm uốn của đồ thị.

**Ví dụ 5.** Giải phương trình

$$3\left(x^3 + \frac{x}{\sqrt{(1 + x^2)^3}}\right) + 2 = \sqrt{(1 + x)^3} + \sqrt{(1 - x)^3}.$$

*Lời giải.* Điều kiện xác định $$x \in [-1; 1]$$. Nhận xét rằng $$x = 0$$ là một nghiệm của phương trình. Đặt $$f(x) = x + (1 + x)^{-\frac{3}{2}}$$ và

$$g(x) = \frac{(1 + x)^{\frac{3}{2}} + (1 - x)^{\frac{3}{2}} - 2}{x}.$$

Giả sử $$x \ne 0$$. Phương trình đã cho có thể được viết lại thành $$3f(x^2) = g(x)$$.

Chú ý rằng:

Một mặt, $$g(x)$$ là hàm lẻ, nhận giá trị âm trên $$[-1; 0)$$ và dương trên $$(0, 1]$$ và đồng biến trên mỗi khoảng này (bạn đọc tự kiểm tra), nên $$g(x) \le g(1) = 2\sqrt{2} - 1 < 1$$ với mọi $$0 \ne x \in [-1, 1]$$.

Mặt khác, $$f(x)$$ là hàm lõm trên $$[0, 1]$$ (bạn đọc tự kiểm tra), vì vậy đồ thị hàm số nằm trên tiếp tuyến của nó tại điểm $$x = 0$$: $$f(x) \ge 1 - \frac{x}{2} \ge \frac{1}{2}$$.

Vậy $$f(x^2) \ge \frac{1}{2}$$, suy ra $$3f(x^2) \ge \frac{3}{2} > 1 \ge g(x)$$, do đó phương trình không còn nghiệm nào nữa.

Vậy $$x = 0$$ là nghiệm duy nhất của phương trình đã cho.

**Ví dụ 6.** Cho số lẻ $$n > 1$$. Giải phương trình

$$n^{x^n - 1} + n^{\frac{1}{x}} = n + 1.$$

*Lời giải.* Điều kiện xác định: $$x \ne 0$$. Nếu $$x < 0$$ thì $$\text{VT} < 2 < \text{VP}$$ nên trường hợp này phương trình vô nghiệm.

Xét trường hợp $$x > 0$$. Xét hàm số $$f(x): \mathbb{R}^+ \to \mathbb{R}$$ xác định bởi:

$$f(x) = n^{x^n - 1} + n^{\frac{1}{x}} - n - 1.$$

Ta lần lượt có:

$$f'(x) = n(\ln n) x^{n-1} n^{x^n - 1} - \frac{\ln n}{x^2} n^{\frac{1}{x}}.$$

$$f''(x) = n(\ln n)\left(n(\ln n) x^{2n-2} + (n - 1) x^{n-2}\right) n^{x^n - 1} + \ln n \left(\frac{\ln n}{x^4} + \frac{2}{x^3}\right) n^{\frac{1}{x}}.$$

Nhận thấy rằng $$f(1) = f'(1) = 0$$, do đó tiếp tuyến của hàm số $$f(x)$$ tại điểm $$x = 1$$ là trục hoành.

Vì $$f(x)$$ là hàm lõm và liên tục ($$f''(x) > 0$$) do đó $$x = 1$$ là nghiệm duy nhất của phương trình.

**Ví dụ 7.** Giải bất phương trình

$$45x^3 - 17x^2 - 37x + 25 \ge 4\sqrt{(x + 1)(5x - 3)^3}.$$

*Lời giải.* Bất phương trình đã cho được viết lại thành

$$(x + 1)(45x^2 - 62x + 25) \ge 4\sqrt{(x + 1)(5x - 3)^3}.$$

Nhận thấy rằng một nghiệm là $$x = -1$$; các nghiệm khác phải thỏa mãn $$x > -1$$ (trái lại thì $$\text{VT} < 0 \le \text{VP}$$), và thật ra $$x \ge \frac{3}{5}$$ (trái lại thì VP không xác định).

Khi đó (với điều kiện $$x \ge \frac{3}{5}$$) bất phương trình trở thành

$$45x^2 - 62x + 25 \ge 4(5x - 3)\sqrt{\frac{5x - 3}{x + 1}}.$$

Nhận thấy một nghiệm thứ hai là $$x = \frac{3}{5}$$. Vậy với $$x > \frac{3}{5}$$ bất phương trình trở thành

$$\frac{45x^2 - 62x + 25}{4(5x - 3)} \ge \sqrt{\frac{5x - 3}{x + 1}}.$$

VT là hàm lõm (bạn đọc tự kiểm tra) với tiếp tuyến $$y = x$$ tại $$x = 1$$, VP là hàm lồi (bạn đọc tự kiểm tra) với tiếp tuyến $$y = x$$ tại $$x = 1$$. Vậy đồ thị hàm số VT luôn nằm trên đồ thị của VP, do đó bất phương trình luôn đúng.

Vậy nghiệm của bất phương trình là: $$x \in \{-1\} \cup \left[\frac{3}{5}, +\infty\right)$$.

### 5. Bài tập đề nghị

**Bài 1.** Giải các phương trình sau trên tập số thực

*a)* $$\sqrt[4]{x} = \frac{3}{8} + 2x$$.

*b)* $$8x^2 + \sqrt{\frac{1}{x}} = \frac{5}{2}$$.

*c)* $$16x^4 + 5 = 6\sqrt[3]{4x^3 + x}$$.

*d)* $$2\sqrt[4]{\frac{x^2}{3} + 4} = 1 + \sqrt{\frac{3x}{2}}$$.

*e)* $$x^2 + 2x + 4 = 3\sqrt{x^3 + 4x}$$.

*f)* $$2^{x^2} + 3^{x^2} + 4^{x^2} + 5^{x^2} = 4^{1 - x^2}$$.

*g)* $$x^2 + x = (6x - x^2 - 2)\sqrt{x - 1}$$.

*h)* $$2x^2 - 11x + 21 - 3\sqrt[3]{4x - 4} = 0$$.

*i)* $$x^3 + x^2 - 15x + 30 = 4\sqrt[4]{27(x + 1)}$$.

*j)* $$2\sqrt[4]{27x^2 + 24x + \frac{28}{3}} = 1 + \sqrt{\frac{27x}{2} + 6}$$.

*k)* $$\sqrt{x^2 + x - 1} + \sqrt{x - x^2 + 1} = x^2 - x + 2$$.

*l)* $$x^2 - 2x + 3 = \sqrt{2x^2 - x} + \sqrt{1 + 3x - 3x^2}$$.

*m)* $$\sqrt{x^2 + x + 19} + \sqrt{7x^2 + 22x + 28} + \sqrt{13x^2 + 43x + 37} = 3\sqrt{3}(x + 3)$$.

*n)* $$\log_2 \frac{2x + 1}{4x} = \log_x \frac{2x + 1}{2}$$.

**Bài 2.** Tồn tại hay không các cặp số thực âm $$(x, y)$$ thoả mãn phương trình $$x2^y + y2^{-x} = x + y$$?

**Bài 3.** Tìm tất cả các số thực $$a$$ sao cho bất phương trình $$a^x \ge 1 + x\log_{11} 12$$ đúng với mọi số thực $$x$$.

### Tài liệu tham khảo

[1] Ngô Thúc Lanh (chủ biên), *Giải tích 12* (SGK), Nhà xuất bản Giáo Dục (2006).  
[2] Nguyễn Huy Đoan (chủ biên), *Giải tích 12 nâng cao* (SGK), Nhà xuất bản Giáo Dục (2008).  
[3] Phan Đức Chính (chủ biên), *Một số phương pháp chọn lọc giải các bài toán sơ cấp* (Tập 2), Nhà xuất bản Đại học Quốc Gia Hà Nội (2003).  
[4] Nguyễn Quang Nam, *Kỹ thuật tạo nhân tử kép*, Tạp chí Toán học và Tuổi trẻ, Nhà xuất bản Giáo Dục (Số 511, tháng 1/2020).  
[5] https://artofproblemsolving.com/community
