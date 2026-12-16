---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "loi-giai-mot-so-bai-toan-trong-ky-thi-abitur-cua-bang-bayern-duc-nam-2019"
section: "Các kỳ thi toán"
title: "Lời giải một số bài toán trong kỳ thi Abitur của bang Bayern (Đức) năm 2019"
author: "Nguyễn Mạnh Toàn (Đại học Osnabrueck)"
pages: "42-48"
lang: vi
permalink: /pi/tap4-so11/loi-giai-mot-so-bai-toan-trong-ky-thi-abitur-cua-bang-bayern-duc-nam-2019/
---

Trong số này chúng ta sẽ cùng giải đáp một số câu hỏi trong đề thi tốt nghiệp Abitur năm 2019 của bang Bayern (nước Đức) đưa ra ở kỳ trước[^1]. Về cơ bản, đề thi tương đối nhẹ nhàng về mặt tính toán, tuy nhiên bản chất của vấn đề cùng mối liên hệ của toán học với cuộc sống được đề cao.

## Giải tích – Câu 3A

Trong hình dưới là đồ thị của hàm số $$g$$ và các đồ thị I, II, III.

![Đồ thị hàm số g và các đồ thị I, II, III](/public/pi/tap4-so11/figures/fig27-abitur-3a-graphs.svg)

*a.* Hình nào trong các hình I, II, III là đồ thị của đạo hàm bậc nhất của $$g$$? Chứng minh rằng hai đồ thị còn lại không thỏa mãn.

*b.* Cho $$F$$ là một nguyên hàm của $$g$$. Chỉ ra tính đơn điệu của $$F$$ trên đoạn $$[1; 3]$$. Chứng minh cho khẳng định của bạn.

*Nhận xét:* Đây là câu hỏi khá thú vị và có phần khá lạ lẫm với học sinh của Việt Nam. Tuy nhiên kiến thức sử dụng lại quen thuộc.

**Lời giải.** *a.* Đồ thị của $$g$$ có hai điểm cực trị $$M_1 = (-2, 1)$$, $$M_2 = (2, -1)$$ và một điểm uốn $$O = (0; 0)$$.

Điểm cực trị của đồ thị của hàm số $$g$$ là không điểm của đồ thị của đạo hàm $$g'$$.

Tại điểm uốn, đạo hàm bậc hai $$g''$$ triệt tiêu. Do đó, đồ thị của đạo hàm $$g'$$ đạt cực trị tại điểm uốn này, với tung độ bằng với độ dốc của tiếp tuyến $$(-1)$$. Do đó hình I là đồ thị của $$g'$$.

Hình II bị loại trừ vì $$g$$ có hai cực trị tại $$x = \pm 2$$ trong khi theo đồ thị trong hình II thì $$g'$$ *không* có nghiệm $$x = \pm 2$$.

Hình III bị loại trừ vì độ dốc của tiếp tuyến của $$g$$ tại điểm uốn là $$-1$$, trong khi tung độ của điểm cực tiểu của đồ thị trong hình III nhỏ hơn $$-1$$.

*b.* Trên đoạn $$[1; 3]$$ đồ thị của $$g$$ nằm dưới trục $$x$$, do đó $$F'(x) = g(x) < 0$$. Theo tiêu chuẩn đơn điệu thì hàm số $$F$$ giảm nghiêm ngặt trên đoạn đã cho.

---

## Giải tích – Câu 2B

*Hình 12: Chướng ngại vật trong khu trượt ván. Bên trái là đường vào, bên phải là đường ra.*

Trong Hình 12 là một chướng ngại vật trong một khu trượt ván. Phần giữa là bục phẳng nằm ngang; đường lên và đường xuống nằm đối xứng hai bên. Mặt trước và mặt sau chướng ngại vật vuông góc với mặt đất. Chướng ngại vật được mô hình hóa bằng hệ tọa độ hai chiều $$Oxy$$ trong đó trục $$Ox$$ trùng với mặt đất bên dưới và trục $$Oy$$ mô tả độ cao (Hình 13). Trong mô hình bục phẳng nằm trong đoạn $$-2 \le x \le 2$$, đường xuống nằm trong đoạn $$2 \le x \le 8$$ với bề mặt cho bởi đồ thị $$G_f$$ của hàm $$f: x \mapsto 2 - \ln(x - 1)$$. Một mét dài trên thực tế tương ứng với $$1$$ đơn vị trong hệ tọa độ.

![Mô hình chướng ngại vật và phương pháp tiếp tuyến](/public/pi/tap4-so11/figures/fig28-abitur-2b-skatepark.svg)

*a.* Giải thích ý nghĩa của $$f(2)$$ trong bối cảnh thực tế. Tìm hàm số $$g$$ sao cho đồ thị $$G_g$$ của $$g$$ trong đoạn $$-8 \le x \le -2$$ mô tả bề mặt của đường vào.

*b.* Tính vị trí $$x_m$$ trong khoảng $$(2, 8)$$ sao cho tốc độ thay đổi cục bộ của $$f$$ tại đây bằng tốc độ thay đổi trung bình trên cả khoảng này.

*c.* Thay vì tính toán, $$x_m$$ có thể được xác định một cách xấp xỉ với sự trợ giúp của Hình 13. Giải thích cách tiến hành.

*d.* Dựa vào mô hình tính góc $$\alpha$$ tạo bởi bục phẳng và đường xuống.

*e.* Một phần mặt trước của đường lên và đường xuống sẽ được dùng làm không gian quảng cáo. Không gian này gồm hai miền phẳng. Miền thứ nhất nằm giữa $$G_f$$ và trục $$x$$ trong đoạn $$2 \le x \le 6$$. Miền thứ 2 đối xứng với miền thứ nhất qua trục $$Oy$$. Biết rằng $$F: x \mapsto 3x - (x - 1)\ln(x - 1)$$ trên miền $$(1, +\infty)$$ là một nguyên hàm của $$f$$, hãy tính xem có bao nhiêu $$\text{m}^2$$ được sử dụng cho quảng cáo.

Trong câu hỏi này, những khái niệm rất cơ bản của giải tích như giá trị của hàm số, đổi biến số, đạo hàm, tích phân sẽ được vận dụng. Học sinh cũng được yêu cầu đưa ra một ước lượng xấp xỉ trong trường hợp không tính toán chính xác được.

**Lời giải.** Ta có $$f(x) = 2 - \ln(x - 1) \Rightarrow f'(x) = -\frac{1}{x - 1}$$.

*a.* $$f(2)$$ là độ cao của bục phẳng. Vì đường lên và đường xuống đối xứng qua trục $$y$$ nên hàm số $$g$$ được cho bởi $$g(x) = f(-x) = 2 - \ln(-x - 1)$$.

*b.* Độ dốc trung bình của đường xuống là

$$\frac{f(8) - f(2)}{8 - 2} = \frac{(2 - \ln 7) - (2 - \ln 1)}{6} = -\frac{\ln 7}{6}.$$

Độ dốc tại điểm $$x_m$$ là $$f'(x_m) = -\frac{1}{x_m - 1}$$. Từ $$-\frac{1}{x_m - 1} = -\frac{\ln 7}{6}$$ suy ra $$x_m = \frac{6}{\ln 7} + 1$$.

*c.* Giá trị $$x_m$$ có thể được tìm một cách xấp xỉ như sau:

1. Vẽ đường thẳng đi qua $$(2; f(2))$$ và $$(8; f(8))$$ (đường thẳng màu xanh).
2. Vẽ đường thẳng song song với đường này và tiếp xúc $$G_f$$ (đường thẳng màu đỏ).
3. Hoành độ $$x$$ của điểm tiếp xúc này chính là $$x_m$$.

*d.* Vì $$\tan\alpha = f'(2) = -\frac{1}{2 - 1} = -1$$, suy ra $$\alpha = \frac{3}{4}\pi = 135^\circ$$.

*e.* Diện tích dùng cho quảng cáo:

$$D = 2\int_2^6 f(x)\,dx = 2F(x)\Big|_2^6 = 2\big(F(6) - F(2)\big) = 24 - 10\ln 5 \approx 7{,}91.$$

---

## Giải tích – Câu 3B

Trên miền xác định $$\mathbb{R}$$ xét tập hợp các hàm $$g_k: x \mapsto kx^3 + 3(k + 1)x^2 + 9x$$ với $$k \in \mathbb{R} \setminus \{0\}$$ với đồ thị tương ứng $$G_k$$. Với mỗi $$k$$ đồ thị $$G_k$$ có duy nhất một điểm uốn $$W_k$$.

*a.* Chỉ ra dáng điệu của $$G_k$$ (phụ thuộc vào $$k$$) trên biên của miền xác định.

*b.* Xác định tung độ của điểm $$W_k$$. (Để kiểm chứng: $$x = -\frac{1}{k} - 1$$).

*c.* Xác định giá trị của $$k$$ sao cho $$W_k$$ nằm trên trục $$Oy$$. Trong trường hợp này, chứng minh rằng $$W_k$$ trùng với gốc tọa độ và tiếp tuyến của $$G_k$$ tại $$W_k$$ có độ dốc bằng $$9$$.

*d.* Hình dưới biểu diễn đồ thị $$G_k$$ và tiếp tuyến của $$G_k$$ tại $$W_k$$ với giá trị $$k$$ tìm được ở câu *c*. Ở đây hai trục được vẽ với tỷ lệ khác nhau. Hãy xác định các số bị thiếu tại các điểm được đánh dấu trên trục $$y$$ và điền các giá trị vào đó.

![Đồ thị G_{-1} và tiếp tuyến tại gốc tọa độ](/public/pi/tap4-so11/figures/fig29-abitur-3b-graph.svg)

**Lời giải.** *a.* Vì miền xác định của các hàm $$g_k$$ là đường thẳng thực $$\mathbb{R}$$ nên biên của miền xác định là $$-\infty$$ và $$+\infty$$.

Do $$k \neq 0$$ nên hệ số cao nhất của $$g_k$$ là $$kx^3$$. Ta có:

Nếu $$k < 0$$:

$$\lim_{x \to -\infty} g_k(x) = \lim_{x \to -\infty} kx^3 = +\infty \quad \text{và} \quad \lim_{x \to +\infty} g_k(x) = \lim_{x \to +\infty} kx^3 = -\infty.$$

Nếu $$k > 0$$:

$$\lim_{x \to -\infty} g_k(x) = \lim_{x \to -\infty} kx^3 = -\infty \quad \text{và} \quad \lim_{x \to +\infty} g_k(x) = \lim_{x \to +\infty} kx^3 = +\infty.$$

*b.* Điều kiện cần cho $$W_k = (x, y)$$ là điểm uốn của đồ thị $$G_k$$ là $$g_k''(x) = 0$$. Ta có

$$g_k'(x) = 3kx^2 + 6(k + 1)x + 9; \qquad g_k''(x) = 6kx + 6(k + 1).$$

Do đó,

$$g_k''(x) = 0 \Leftrightarrow 6kx + 6(k + 1) = 0 \Leftrightarrow x = -\frac{k + 1}{k} = -\frac{1}{k} - 1.$$

Vì $$g_k'''(x) = 6k \neq 0$$ nên $$x = -\frac{1}{k} - 1$$ là hoành độ của điểm uốn $$W_k$$.

Tung độ của điểm $$W_k$$ là $$g_k\left(-\frac{1}{k} - 1\right) = \frac{2k^3 - 3k^2 - 3k + 2}{k^2}$$.

*c.* Để $$W_k = (x, y)$$ nằm trên trục $$Oy$$ thì $$x = 0 \Leftrightarrow -\frac{1}{k} - 1 = 0 \Leftrightarrow k = -1$$. Ta có

$$g_{-1}(x) = -x^3 + 3(-1 + 1)x^2 + 9x = -x^3 + 9x.$$

Khi đó, $$y = g_{-1}(0) = -0^3 + 9 \cdot 0 = 0$$. Vậy $$W_{-1} = (0; 0)$$, gốc tọa độ.

Mặt khác, $$g_{-1}'(x) = -3x^2 + 9$$ suy ra $$g_{-1}'(0) = 9$$. Vậy độ dốc của $$G_{-1}$$ tại $$W_{-1}$$ là $$m_{W_{-1}} = 9$$.

*d.* Vì $$m_{W_{-1}} = 9 = \frac{\Delta y}{\Delta x}$$ nên giao điểm của đường thẳng $$x = 1$$ với tiếp tuyến của $$G_{-1}$$ tại $$W_{-1}$$ có tọa độ $$(1; 9)$$. Như vậy vị trí đánh dấu thứ ba trên trục $$Oy$$ có giá trị $$9$$. Các giá trị còn lại được điền dựa vào tỷ lệ: $$1$$ vạch đánh dấu tương ứng với $$3$$ độ dài (Hình 16).

---

## Hình học giải tích – Câu B

Một trạm địa nhiệt tiến hành khoan một đường ống để đưa nước nóng từ một lớp địa chất lên trên mặt đất. Hình 17 là mô hình lớp địa chất trong đó mặt phẳng $$Ox_1 x_2$$ mô phỏng bề mặt của trái đất. $$1$$ đơn vị trong hệ tọa độ tương ứng với $$1\text{ km}$$ ngoài thực tế. Đường ống gồm hai đoạn thẳng $$AP$$ và $$PQ$$ với $$A = (0; 0; 0)$$, $$P = (0; 0; -1)$$, $$Q = (1; 1; -3{,}5)$$.

![Hình 17: Mô hình lớp địa chất và hai đường ống khoan](/public/pi/tap4-so11/figures/fig30-abitur-geo-b.svg)

*a.* Dựa vào mô hình hãy tính tổng độ dài của đường ống khoan theo đơn vị mét.

*b.* Khi tới giao điểm của hai phần của đường ống, hướng khoan phải thay đổi theo góc tạo bởi hai đường thẳng $$AP$$ và $$PQ$$. Tính góc này.

Trong mô hình, mặt trên của lớp địa chất nằm trong mặt phẳng $$E$$ và mặt dưới nằm trong mặt phẳng $$F$$ song song với $$E$$. Điểm $$Q$$ thuộc $$E$$ và đường thẳng $$PQ$$ vuông góc với $$E$$.

*c.* Xác định phương trình của $$E$$ với hệ số nguyên (Để đối chứng: $$E: 4x_1 + 4x_2 - 10x_3 - 43 = 0$$).

*d.* Mũi khoan đi dọc theo đường thẳng $$PQ$$ và ra khỏi lớp địa chất tại điểm $$R$$ ở độ sâu $$3600\text{ m}$$ so với mặt đất. Tính tọa độ của $$R$$ và độ dày của lớp địa chất. (Để đối chứng: Tọa độ $$x_1, x_2$$ của $$R$$ là $$1{,}04$$).

Cần khoan đường ống thứ hai để nước đã chiết xuất được làm mát và đưa trở lại lớp địa chất. Đường ống này cần thẳng, vuông góc với bề mặt trái đất và điểm đầu $$B$$ chỉ có thể nằm trên đường thẳng cho bởi $$\{(t; -t; 0) \mid t \in \mathbb{R}\}$$.

*e.* Chỉ ra bằng tính toán, rằng đường ống chạm lớp địa chất chứa nước tại điểm $$T = (t; -t; -4{,}3)$$. Giải thích xem độ dài của đường ống thứ hai (từ mặt đất đến lớp địa chất) chịu ảnh hưởng bởi vị trí khoan như thế nào.

*f.* Vì lý do năng lượng, khoảng cách giữa hai điểm nơi hai đường ống chạm lớp địa chất phải ít nhất $$1500\text{ m}$$. Dựa vào mô hình hãy quyết định xem liệu điều kiện đó có thỏa mãn với mọi phương án khoan của đường ống thứ hai.

*Nhận xét:* Đây là câu hỏi cơ bản và quen thuộc trong hình học giải tích. Tuy nhiên, thay vì các yêu cầu tính toán khô khan, bài toán đặt ra trên cơ sở một trạm địa nhiệt với các thông tin về lớp địa chất. Học sinh sẽ tính toán các vấn đề kỹ thuật thực tế với một số ràng buộc nhất định. Cần lưu ý là với các câu *c* và *d*, đề thi đã cho sẵn đáp án để học sinh đối chiếu. Yêu cầu là học sinh sử dụng lập luận toán học để đưa ra được đáp án đó.

**Lời giải.**

*a.* $$\overrightarrow{AP} = (0; 0; -1)$$, $$\overrightarrow{PQ} = (1; 1; -2{,}5)$$. Ta có $$\lvert\overrightarrow{AP}\rvert = 1$$ và $$\lvert\overrightarrow{PQ}\rvert = \sqrt{1 + 1 + 6{,}25} = \sqrt{8{,}25}$$. Độ dài đường ống là $$\lvert\overrightarrow{AP}\rvert + \lvert\overrightarrow{PQ}\rvert = 1 + \sqrt{8{,}25} \approx 3{,}872\text{ km} = 3872\text{ m}$$.

*b.* Gọi góc cần tính là $$\alpha$$. Khi đó,

$$\cos\alpha = \frac{\overrightarrow{AP} \cdot \overrightarrow{PQ}}{\lvert\overrightarrow{AP}\rvert\,\lvert\overrightarrow{PQ}\rvert} = \frac{0 \cdot 1 + 0 \cdot 1 + (-1) \cdot (-2{,}5)}{1 \cdot \sqrt{8{,}25}} = \frac{2{,}5}{\sqrt{8{,}25}}.$$

Ta được $$\alpha = \cos^{-1}\left(\frac{2{,}5}{\sqrt{8{,}25}}\right) \approx 29{,}5^\circ$$.

*c.* Vector pháp tuyến của $$E$$ là $$\overrightarrow{PQ} = (1; 1; -2{,}5)$$. Vì $$Q \in E$$, phương trình của $$E$$ là $$E: (x_1 - 1) + (x_2 - 1) - 2{,}5(x_3 + 3{,}5) = 0 \Leftrightarrow E: x_1 + x_2 - 2{,}5x_3 - 10{,}75 = 0$$. Nhân các hệ số với $$4$$ ta được phương trình với hệ số nguyên $$E: 4x_1 + 4x_2 - 10x_3 - 43 = 0$$.

*d.* Vì $$R$$ nằm trên đường thẳng $$PQ$$ nên $$\overrightarrow{R} = \overrightarrow{P} + \lambda\overrightarrow{PQ} = (0; 0; -1) + \lambda(1; 1; -2{,}5) = (\lambda; \lambda; -2{,}5\lambda - 1)$$ với $$\lambda$$ là số thực nào đó. Độ sâu của $$R$$ là $$3{,}6\text{ km}$$ nên $$-2{,}5\lambda - 1 = -3{,}6$$. Do đó, $$\lambda = 1{,}04$$ và $$R = (1{,}04; 1{,}04; -3{,}6)$$. Ta có

$$\overrightarrow{QR} = (1{,}04 - 1; 1{,}04 - 1; -3{,}6 + 3{,}5) = (0{,}04; 0{,}04; -0{,}1).$$

Vậy độ dày của lớp đá $$d = \lvert\overrightarrow{QR}\rvert = \sqrt{0{,}04^2 + 0{,}04^2 + 0{,}1^2} = \sqrt{0{,}0132} \approx 0{,}115\text{ km} = 115\text{ m}$$.

*e.* Đường thẳng $$\ell$$ tạo bởi đường ống thứ hai cho bởi các điểm $$B + \lambda(0; 0; -1) = (t; -t; -\lambda)$$ với $$\lambda \in \mathbb{R}$$. $$T$$ là giao điểm của $$\ell$$ và $$E$$. Từ $$4t - 4t - 10(-\lambda) - 43 = 0$$ suy ra $$\lambda = 4{,}3$$. Do đó $$T = (t; -t; -4{,}3)$$. Vì $$\overrightarrow{BT} = (0; 0; -4{,}3)$$, độ dài của ống thứ hai là $$\lvert\overrightarrow{BT}\rvert = 4{,}3\text{ km}$$, không phụ thuộc vào vị trí khoan ban đầu $$B$$.

*f.* $$\overrightarrow{QT} = (t - 1; -t - 1; -4{,}3 + 3{,}5) = (t - 1; -t - 1; -0{,}8)$$.

Ta có $$\lvert\overrightarrow{QT}\rvert = \sqrt{(t - 1)^2 + (-t - 1)^2 + 0{,}8^2} = \sqrt{2t^2 + 2{,}64} \ge \sqrt{2{,}64} > 1{,}5$$.

Do đó, với mọi điểm khoan ban đầu, khoảng cách giữa hai điểm $$Q$$ và $$T$$ luôn lớn hơn $$1500\text{ m}$$.

---

## Xác suất – Câu 2B

Một công ty tổ chức các chuyến du lịch trên một du thuyền có $$60$$ chỗ ngồi. Để đi du khách cần phải đặt chỗ trước (nhưng chưa phải trả tiền). Trên thực tế có một số người đặt chỗ nhưng không xuất hiện. Vì thế công ty cho $$64$$ chỗ đặt trước trong mỗi chuyến đi. Nếu nhiều hơn $$60$$ người đã đặt chỗ xuất hiện, $$60$$ người sẽ được đi, những người còn lại bị từ chối. Gọi $$X$$ là biến ngẫu nhiên để chỉ số người đặt chỗ nhưng không xuất hiện. Để đơn giản chúng ta giả sử $$X$$ là phân bố nhị thức với xác suất một người bất kỳ đặt chỗ nhưng không xuất hiện là $$p = 10\%$$. Hình 18 là bảng giá trị của hàm phân phối tích lũy $$k \mapsto \sum_{i=0}^k B(n; p; i)$$.

| $$n$$ | $$k$$ | $$p = 0{,}10$$ | $$p = 0{,}11$$ | $$p = 0{,}12$$ | $$p = 0{,}13$$ | $$p = 0{,}14$$ | $$p = 0{,}15$$ | $$p = 0{,}16$$ | $$p = 0{,}17$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$64$$ | $$0$$ | $$0{,}00118$$ | $$0{,}00058$$ | $$0{,}00028$$ | $$0{,}00013$$ | $$0{,}00006$$ | $$0{,}00003$$ | $$0{,}00001$$ | $$0{,}00001$$ |
| $$64$$ | $$1$$ | $$0{,}00956$$ | $$0{,}00514$$ | $$0{,}00272$$ | $$0{,}00142$$ | $$0{,}00073$$ | $$0{,}00037$$ | $$0{,}00019$$ | $$0{,}00009$$ |
| $$64$$ | $$2$$ | $$0{,}03891$$ | $$0{,}02290$$ | $$0{,}01321$$ | $$0{,}00748$$ | $$0{,}00417$$ | $$0{,}00228$$ | $$0{,}00123$$ | $$0{,}00065$$ |
| $$64$$ | $$3$$ | $$0{,}10629$$ | $$0{,}06827$$ | $$0{,}04277$$ | $$0{,}02620$$ | $$0{,}01572$$ | $$0{,}00924$$ | $$0{,}00533$$ | $$0{,}00302$$ |
| $$64$$ | $$4$$ | $$0{,}22047$$ | $$0{,}15377$$ | $$0{,}10425$$ | $$0{,}06886$$ | $$0{,}04439$$ | $$0{,}02797$$ | $$0{,}01725$$ | $$0{,}01043$$ |
| $$64$$ | $$5$$ | $$0{,}37271$$ | $$0{,}28059$$ | $$0{,}20485$$ | $$0{,}14534$$ | $$0{,}10040$$ | $$0{,}06763$$ | $$0{,}04450$$ | $$0{,}02863$$ |

*Hình 18: Bảng giá trị hàm phân phối tích lũy $$k \mapsto \sum_{i=0}^k B(n; p; i)$$.*

*a.* Vì sao giả định $$X$$ có phân bố nhị thức là một sự đơn giản hóa bối cảnh thực tế?

*b.* Tính xác suất để không có ai đã đặt vé nhưng bị từ chối lên thuyền.

*c.* Để giữ uy tín của mình, công ty muốn xác suất từ chối ít nhất một người lên thuyền không quá $$1\%$$. Khi đó, xác suất một người bất kỳ đặt chỗ nhưng không xuất hiện phải không nhỏ hơn một giá trị. Tìm giá trị đó (làm tròn đến phần trăm gần nhất).

Công ty triển khai thêm cổng đặt vé trực tuyến và dự đoán rằng số lượng người đặt chỗ nhưng không xuất hiện sẽ tăng lên. Để xác định xem có nên cho nhiều hơn $$64$$ chỗ đặt cho mỗi chuyến đi trong tương lai hay không, *giả thuyết không*: “Xác suất một người bất kỳ đặt chỗ nhưng không xuất hiện là không quá $$10\%$$” sẽ được kiểm định thông qua một mẫu ngẫu nhiên gồm $$200$$ người đặt chỗ với mức ý nghĩa $$5\%$$. Công ty sẽ chỉ tăng số chỗ đặt trước cho mỗi chuyến đi khi *giả thuyết không* bị bác bỏ dựa trên kết quả kiểm định.

*d.* Xác định các quy tắc kiểm định của công ty.

*e.* Với việc lựa chọn *giả thuyết không* ta chú trọng phương án còn ít chỗ trống mỗi chuyến đi hay phương án ít người bị từ chối lên tàu? Giải thích điều đó.

*f.* Mô tả sai lầm loại hai và hậu quả có thể xảy ra trong bối cảnh thực tế.

Theo đánh giá của tác giả, đây là câu hỏi khá xa lạ với học sinh của Việt Nam. Bài toán xuất phát từ một vấn đề rất thực tế xảy ra ở rất nhiều doanh nghiệp. Ở đây một công ty vận tải cần phải cân bằng giữa lợi ích kinh tế với uy tín của mình. Để làm điều đó, công ty đặt ra một giả thuyết. Số liệu thu được sẽ dùng để đánh giá độ tin cậy của giả thuyết đó. Độ tin cậy này sẽ được dùng làm cơ sở cho quyết định của công ty. Với bài toán này học sinh cần nắm được ý nghĩa của các khái niệm xác suất cơ bản để vận dụng trong bối cảnh thực tế, cũng như biết quy trình tiến hành kiểm định một giả thuyết. Đây là nội dung khá hiện đại và phù hợp với yêu cầu ngày nay ở các nước phát triển. Xác suất là nhánh chính và cơ bản của toán học với ứng dụng rộng rãi trong cuộc sống. Bên cạnh cơ hội được tìm hiểu ứng dụng toán học trong cuộc sống từ sớm thì những kiến thức cơ bản này sẽ theo học sinh tiếp trong quá trình học bậc cao, dù các em có chọn theo khoa học tự nhiên, kỹ thuật, y học hay kinh tế.

**Lời giải.**

*a.* Trên thực tế không thể giả sử sự vắng mặt của hai hay nhiều người đã đặt chỗ là độc lập với nhau. Chẳng hạn, một nhóm bạn hoặc một gia đình cùng đặt chỗ, khi một thành viên vắng mặt thì những người còn lại cũng không xuất hiện.

*b.* Biến cố $$E$$: “không có người đã đặt chỗ nhưng bị từ chối lên thuyền” đồng nhất với biến cố “có ít nhất $$4$$ người đặt chỗ nhưng vắng mặt”. Do đó,

$$P(E) = P_{0{,}1}^{64}(X \ge 4) = 1 - P_{0{,}1}^{64}(X \le 3) \overset{\text{tra bảng}}{=} 1 - 0{,}10629 = 0{,}89371 \approx 89{,}4\%.$$

*c.* Gọi $$Y$$ là biến ngẫu nhiên chỉ số người đặt chỗ nhưng bị từ chối lên thuyền. Ta có

$$P(Y \ge 1) \le 0{,}01 \Rightarrow P(Y = 0) = 1 - P(Y \ge 1) \ge 0{,}99.$$

Biến cố “Có ít nhất $$4$$ người đặt chỗ không xuất hiện” đồng nhất với biến cố “không ai bị từ chối lên thuyền”, nên $$P(X \ge 4) = P(Y = 0)$$. Do đó,

$$P_p^{64}(X \le 3) = 1 - P_p^{64}(X \ge 4) \le 1 - 0{,}99 = 0{,}01.$$

Dựa vào bảng tìm được $$p = 0{,}15 = 15\%$$. Như vậy, để xác suất phải từ chối ít nhất một người có đặt chỗ lên thuyền không quá $$1\%$$ thì xác suất một người bất kỳ đặt chỗ nhưng vắng mặt phải ít nhất $$15\%$$.

*d.* Phân tích và đọc dữ liệu:

– Giả thuyết không $$H_0: “p \le 0{,}1”$$.

– Cỡ mẫu: $$n = 200$$. Ở đây ta quan tâm đến sự kiện “người đặt vé nhưng vắng mặt”. Biến ngẫu nhiên $$X$$ có phân bố nhị thức theo $$B(200; 0{,}1)$$.

– Mức ý nghĩa: $$\alpha = 5\%$$.

Miền chấp nhận và miền bác bỏ có thể được xác định trước bởi một giới hạn $$k$$ nào đó.

– Miền chấp nhận của $$H_0$$: $$A = [0, k]$$.

– Miền bác bỏ của $$H_0$$: $$\bar{A} = [k + 1, 200]$$.

Sai lầm loại một là sai lầm loại bỏ giả thuyết $$H_0$$ trong khi $$H_0$$ đúng. Ở đây xác suất của sai lầm loại một không quá mức ý nghĩa $$5\%$$. Lúc đó giá trị của $$X$$ nằm trong khu vực loại bỏ $$(X \ge k + 1)$$. Từ $$P_{0{,}1}^{200}(X \ge k + 1) \le 0{,}05$$ suy ra $$P_{0{,}1}^{200}(X \le k) \ge 0{,}95$$. Tra bảng ta được $$k = 27$$. $$\left(P_{0{,}1}^{200}(X \le 27) = \sum_{i=0}^{27} B(200; 0{,}1; i) = 0{,}95657\right)$$.

![Hình 19: Đồ thị biểu thị xác suất B(200; 0,1; k)](/public/pi/tap4-so11/figures/fig31-abitur-prob-b.svg)

*Hình 19: Đồ thị biểu thị xác suất $$B(200; 0{,}1; k)$$.*

*e.* Xác suất bác bỏ nhầm giả thuyết không được giữ ở mức thấp ($$\le 5\%$$). Vì cho nhiều chỗ đặt hơn đồng nghĩa với phải từ chối nhiều người hơn. Do đó ta ưu tiên phương án không có thêm người bị từ chối lên thuyền.

*f.* Sai lầm loại hai là sai lầm khi công ty chấp nhận giả thuyết không trong khi giả thuyết đó sai.

Giải thích trong bối cảnh thực tế: Mặc dù xác suất một người đặt chỗ nhưng không xuất hiện tăng lên, công ty vẫn giữ nguyên số chỗ đặt.

Hệ quả: gây tổn thất tài chính cho công ty bởi sẽ có nhiều chỗ trống hơn trong mỗi chuyến đi.

[^1]: Hình trong bài được sử dụng từ Internet.
