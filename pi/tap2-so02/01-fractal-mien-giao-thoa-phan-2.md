---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "fractal-mien-giao-thoa-phan-2"
section: "Toán học và đời sống"
title: "Fractal - miền giao thoa của Toán học, Nghệ thuật và Quy luật tự nhiên (Phần 2)"
author: "Phạm Huy Điển"
pages: "4-13"
lang: vi
permalink: /pi/tap2-so02/fractal-mien-giao-thoa-phan-2/
---

*Phần I. Khái niệm Fractal (tiếp theo kỳ trước)*

## 4. Các quá trình lặp với các hình hình học đơn giản

### Bông tuyết Koch

Một trong những hình dạng fractal đơn giản là bông tuyết von Koch. Phương pháp để tạo ra hình này là liên tục thay thế mỗi đoạn thẳng bằng mẫu lặp gồm 4 đoạn gấp khúc như sau (*Hình 14–15*).

![Đường cong Koch và bông tuyết Koch](/public/pi/tap2-so02/figures/fractal-koch-snowflake.svg)

Quá trình này bắt đầu chỉ với một đoạn thẳng và nếu tiếp tục mãi mãi thì sẽ mang lại một hình trong họ hàng nhà fractal. Chỉ sau 4 bước lặp ta đã thấy được một quy tắc sinh rất đơn giản cho mẫu lặp này có thể tạo ra những đặc tính khác thường. Không giống như các hình dạng Euclid thông thường, đối tượng này có chi tiết ở tất cả các cấp độ. Nếu phóng đại một hình dạng Euclid như một khúc chu vi của một vòng tròn thì nó trở thành một hình dạng khác, cụ thể là một đường thẳng. Còn nếu chúng ta phóng to fractal này thì nhiều chi tiết hơn được khám phá, thể hiện sự **tự đồng dạng** hoàn toàn chính xác: bất kỳ phần nào được phóng đại cũng giống hệt với mọi phần được phóng đại khác.

Tại mỗi lần lặp, độ dài của "đường cong" tăng theo tỉ số $$4/3$$. Do đó, đường cong giới hạn có chiều dài là vô hạn, và thực ra chiều dài giữa hai điểm bất kỳ trên đường cong cũng là vô hạn. Đường cong này có thể nén một chiều dài vô hạn vào một khu vực hữu hạn của mặt phẳng mà không tự cắt chính nó. Với các đường cong Euclid 1 chiều thì để xác định một điểm trên đó người ta chỉ cần tới một tham số (như độ dài cung từ một điểm gốc ấn định trước), nhưng với đường cong Koch thì không thể làm như vậy vì độ dài đó luôn là vô cùng. Mặc dù phương pháp tạo đường cong này đơn giản, không có công thức đại số sơ cấp nào mô tả các điểm trên đường cong.

Để tạo ra **bông tuyết Koch** (*Koch Snowflake*), ta bắt đầu bằng một tam giác đều cạnh $$s$$, rồi áp dụng phép lặp nêu trên lên mỗi cạnh.

#### Chu vi của bông tuyết Koch

Sau mỗi bước lặp thì số cạnh của bông tuyết tăng gấp 4 lần, còn độ dài mỗi cạnh nhỏ đi 3 lần. Cho nên, sau $$n$$ bước lặp thì chu vi của "bông tuyết" tạo thành là:

$$P_n = 3s \left(\frac{4}{3}\right)^n,$$

trong đó $$s$$ là độ dài cạnh của tam giác đều ban đầu. Điều này cho thấy bông tuyết Koch có chu vi là vô cùng vì $$\lim_{n\to\infty} P_n = \infty$$.

#### Diện tích của bông tuyết Koch

Vì mỗi bước lặp cộng thêm một tam giác nhỏ lên mỗi cạnh tạo ra trong bước lặp trước, số lượng các tam giác nhỏ được cộng thêm trong bước thứ $$n$$ là:

$$T_n = 3 \cdot 4^{n-1}.$$

Diện tích mỗi tam giác nhỏ thêm vào ở mỗi bước bằng $$\frac{1}{9}$$ diện tích của tam giác thêm vào ở bước trước đó, nên $$a_n = \frac{S_0}{9^n}$$, trong đó $$S_0 = \frac{\sqrt{3}}{4}s^2$$ là diện tích tam giác ban đầu. Như vậy tổng diện tích được thêm vào trong bước thứ $$n$$ là:

$$b_n = T_n \cdot a_n = 3 \cdot 4^{n-1} \cdot \frac{S_0}{9^n} = \frac{3}{4}\left(\frac{4}{9}\right)^n S_0.$$

Từ đây ta có diện tích của bông tuyết xấp xỉ tại bước lặp thứ $$n$$:

$$S_n = S_0 + \sum_{k=1}^{n} b_k = S_0 + \frac{3}{4} S_0 \sum_{k=1}^{n} \left(\frac{4}{9}\right)^k = S_0 \left(1 + \frac{1}{3} \cdot \frac{1 - (4/9)^n}{1 - 4/9}\right) = S_0 \left(\frac{8}{5} - \frac{3}{5}\left(\frac{4}{9}\right)^n\right).$$

Cho $$n \to \infty$$, ta có diện tích của bông tuyết Koch là:

$$S = \lim_{n\to\infty} S_n = \frac{8}{5} S_0.$$

Biểu diễn trực tiếp qua cạnh $$s$$ của tam giác ban đầu:

$$S = \frac{2\sqrt{3}}{5} s^2.$$

Một trong những tính chất thú vị của đường cong bông tuyết Koch là liên tục nhưng không khả vi tại bất kỳ điểm nào.

### Tam giác Sierpinski

Quy trình lặp ở đây là lấy một tam giác đều và khoét đi một tam giác con ở giữa có các đỉnh là trung điểm của các cạnh. Khi các bước lặp được lặp lại vô hạn lần thì ta có được **tam giác Sierpinski** (*Hình 17*). Điều thú vị là những hình dạng tương tự như thế này xuất hiện như họa tiết trang trí trong nhà thờ từ thế kỷ thứ 13 (trước Sierpinski tới 7 thế kỷ).

![Tam giác Sierpinski và đường cong mũi tên Sierpinski](/public/pi/tap2-so02/figures/fractal-sierpinski-triangle.svg)

Vì phần diện tích còn lại sau mỗi lần khoét bằng $$\frac{3}{4}$$ diện tích trước đó, diện tích của tam giác Sierpinski bằng $$0$$. Nếu tăng gấp $$2$$ độ dài cạnh của tam giác ban đầu thì ta sẽ có được $$3$$ tam giác Sierpinski giống hệt với cái nhận được từ tam giác ban đầu.

Với các hình dạng Euclid truyền thống, mối quan hệ giữa số chiều $$D$$, tỷ lệ tăng giảm kích thước tuyến tính $$K$$ và hệ số tăng giảm số đo đặc trưng $$H$$ được biểu diễn tổng quát là $$H = K^D$$, hay:

$$D = \frac{\log(H)}{\log(K)}.$$

Mở rộng khái niệm số chiều này cho tam giác Sierpinski với $$K = 2$$ và $$H = 3$$, ta có số chiều fractal của hình này là:

$$D = \frac{\log(3)}{\log(2)} \approx 1{,}585.$$

Điều này cho thấy số chiều của fractal có thể là số không nguyên. Một cách khác để tạo tam giác Sierpinski là thông qua **đường cong đầu mũi tên Sierpinski** (*Hình 18*): bắt đầu từ một đoạn thẳng, thay thế mỗi đoạn bằng 3 đoạn ngắn hơn tạo góc $$120^\circ$$ tại mỗi điểm nối, giới hạn thu được cũng chính là tam giác Sierpinski.

### Tấm thảm Sierpinski

Thay tam giác đều bằng hình vuông, chia thành 9 hình vuông nhỏ đều nhau và khoét đi ô chính giữa, rồi lặp lại vô hạn lần lên 8 hình vuông còn lại, ta thu được **tấm thảm Sierpinski** (*Hình 19*).

![Tấm thảm Sierpinski](/public/pi/tap2-so02/figures/fractal-sierpinski-carpet.svg)

Diện tích của tấm thảm Sierpinski bằng $$0$$ (mỗi bước còn $$\frac{8}{9}$$ diện tích bước trước). Nếu tăng độ dài cạnh hình vuông ban đầu lên $$K = 3$$ lần thì ta thu được $$H = 8$$ tấm thảm Sierpinski giống hệt ban đầu. Do đó số chiều của tấm thảm Sierpinski là:

$$D = \frac{\log(8)}{\log(3)} \approx 1{,}8928.$$

## 5. Các hệ hàm lặp

### Hệ L (L-System)

Hệ L (*Lindenmayer System*) tạo hình bằng một chuỗi ký tự ban đầu (tiền đề) và các quy tắc viết lại lặp đi lặp lại. Chẳng hạn với tiền đề `F+F+F+F` và quy tắc viết lại `F -> F+F-F-FF+F+F-F`, trong đó `F` là tiến về trước và vẽ một đoạn thẳng, `+` là rẽ trái góc $$\alpha = 90^\circ$$, `-` là rẽ phải góc $$\alpha = 90^\circ$$, sau nhiều bước lặp ta thu được một fractal tương tự bông tuyết Koch (*Hình 20*).

Nếu giữ tiền đề `F+F+F+F` với quy tắc `F -> FF+F-F+F+FF` và $$\alpha = 90^\circ$$, ta thu được mẫu hình giống tấm thảm Sierpinski (*Hình 21(a)*). Với tiền đề `FX`, góc $$\alpha = 90^\circ$$ và quy tắc `Y -> -FX-Y`, `X -> X+YF+`, ta có mẫu hình giống tập Julia (*Hình 21(b)*). Khi chọn góc $$\alpha = 22{,}5^\circ$$ cùng quy tắc phân nhánh (dùng ngoặc `[` và `]` để lưu và phục hồi trạng thái), ta thu được cấu trúc phân nhánh của cây tự nhiên (*Hình 22*).

![Cấu trúc cây sinh bởi hệ L](/public/pi/tap2-so02/figures/fractal-lsystem-tree.svg)

### Các hệ hàm lặp (IFS)

Các hệ hàm lặp (**IFS** — *Iterated Function Systems*) dựa trên các phép biến đổi đơn giản trong mặt phẳng: co dãn, tịnh tiến và xoay trục tọa độ. Một ví dụ trực quan là thay thế một hình vuông ban đầu bằng phần tử sinh gồm ba hình chữ nhật có tâm $$(c_x, c_y)$$, tỷ lệ co dãn $$(s_x, s_y)$$ và góc nghiêng $$\theta$$ (*Hình 23–24*). Đây chính là nền tảng của công nghệ **nén ảnh fractal**.

![Biến đổi co IFS và lá dương xỉ Barnsley](/public/pi/tap2-so02/figures/fractal-ifs-fern.svg)

Một hình dạng rất phổ biến được tạo bởi IFS ngẫu nhiên là **lá dương xỉ Barnsley** (*Hình 25–27*), sử dụng các phép biến đổi affine dạng:

$$x_{n+1} = a x_n + b y_n + e, \qquad y_{n+1} = c x_n + d y_n + f,$$

trong đó mỗi bộ tham số $$(a, b, c, d, e, f)$$ được chọn ngẫu nhiên theo một phân bố xác suất tối ưu. Chỉ cần thay đổi nhỏ trong bảng hệ số, hình hài chiếc lá dương xỉ đã biến đổi rõ rệt.

## 6. Những tập hút kỳ lạ trong các hệ động lực

Trong mặt phẳng, dãy điểm có thể được sinh ra từ hệ hai phương trình lặp tương quan, chẳng hạn:

$$x_{n+1} = y_n - \operatorname{sign}(x_n)\lvert b x_n - c\rvert^{1/2}, \qquad y_{n+1} = a - x_n,$$

hoặc hệ:

$$x_{n+1} = \sin(a y_n) - \cos(b x_n), \qquad y_{n+1} = \sin(c x_n) - \cos(d y_n).$$

Từ mọi điểm khởi đầu $$(x_0, y_0)$$ bất kỳ, quỹ đạo sinh ra đều hội tụ ("bị hút") về một tập hợp xác định gọi là **tập hút** (*attractor*). Đối với các hệ động lực liên tục (hệ phương trình vi phân), hai ví dụ kinh điển là **tập hút Rössler** và **tập hút Lorenz** (*Hình 29*). Quỹ đạo của chúng thể hiện sự hỗn loạn tất định, rất nhạy cảm với điều kiện ban đầu và mang cấu trúc fractal đặc trưng.

Nhìn chung, các fractal có hai đặc điểm nổi bật là **tính tự đồng dạng** (chính xác hoặc xấp xỉ) và **số chiều không nguyên**. Chính nhờ vậy, fractal trở thành công cụ toán học xuất sắc để mô tả các hình thái phức tạp của tự nhiên như đường bờ biển, tia chớp, cây lá và cảnh quan vũ trụ.

*(còn nữa)*
