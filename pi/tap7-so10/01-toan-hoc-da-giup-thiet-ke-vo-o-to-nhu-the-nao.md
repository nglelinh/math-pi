---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "toan-hoc-da-giup-thiet-ke-vo-o-to-nhu-the-nao"
section: "Toán học và Cuộc sống"
title: "Toán học đã giúp thiết kế vỏ ô tô như thế nào?"
author: "Nguyễn Hoàng Vũ"
pages: "2–10"
lang: vi
permalink: /pi/tap7-so10/toan-hoc-da-giup-thiet-ke-vo-o-to-nhu-the-nao/
---

*Nguyễn Hoàng Vũ (Hà Nội)*

Có những đường cong tưởng chừng rất xa lạ nhưng lại xuất hiện ở mọi nơi trong đời sống, cả thực lẫn ảo, mà ít người ý thức được sự tồn tại của chúng. Trong bài viết này, chúng ta hãy cùng tìm hiểu về một đường cong như vậy, với tên gọi đường cong Bézier.

## 1. Bézier, De Casteljau và Bernstein

Vào những năm 1950, với sự phục hồi của nền kinh tế sau chiến tranh thế giới thứ 2, các hãng xe hơi của Pháp bắt đầu nghiên cứu cho ra các sản phẩm mới mang tính thẩm mỹ cao hơn. Tuy nhiên, phương thức tạo khuôn từ mô hình vật lý ban đầu vẫn không khác giai đoạn trước. Sau khi các nhà thiết kế mỹ thuật tạo ra mô hình nhỏ cho một mẫu xe mới, các bề mặt cong sẽ được phóng đại thủ công bằng cách đo đạc các tọa độ từ mô hình này để vẽ lên các bảng thiết kế kích thước thực. Quy trình tạo khuôn yêu cầu quá trình tỉ mỉ và chi tiết đòi hỏi kinh nghiệm cao từ các kỹ sư thực hiện công đoạn này. Sự thiếu rõ ràng và khả năng xảy ra lỗi cao làm cho việc thiết lập mô hình trong sản xuất có thể lặp đi lặp lại nhiều lần dẫn đến việc tăng chi phí và thời gian.

Mặt khác, cũng vào giai đoạn này, với sự tài trợ của chính phủ Pháp, các máy tính dạng analog bắt đầu xuất hiện trong nhiều ngành công nghiệp. Chúng được nối trực tiếp với các máy thao tác kim loại trong nhà máy. Các thiết bị này sử dụng đầu vào là những tấm bìa đục lỗ để điều chỉnh đường đi cũng như độ sâu của công cụ cắt. Các đường thẳng, đường tròn, parabola và các hình hình học thông thường đều có thể được đưa vào cho máy thao tác một cách chính xác. Tuy nhiên, với các dạng đường cong phức tạp hơn, vẫn chưa có một phương thức phù hợp với công nghệ mới này.

*Pierre Bézier (1910 – 1999).*

Vào đầu những năm 1960, Pierre Bézier, một kỹ sư tại hãng xe Renault tiến hành tìm phương pháp toán học để giải quyết vấn đề trên. Thay vì dựa vào các kinh nghiệm từ quan sát và thực hành cũng như trí tưởng tượng, việc sản xuất cần được chính xác hóa một cách định lượng. Kết quả từ những nghiên cứu của ông đã cho ra cách xấp xỉ đường cong mà ngày nay được biết đến với tên đường cong Bézier.

![Hình 1: Đường cong Bézier được xác định nhờ đường gấp khúc](/public/pi/tap7-so10/figures/fig-01-bezier-def.svg)
*Hình 1: Đường cong Bézier được xác định nhờ đường gấp khúc.*

Về mặt ý tưởng, đường cong Bézier cho phép ta xấp xỉ một đường cong khác dựa trên một đường gấp khúc. Đồng thời khi điều chỉnh đường gấp khúc này ta cũng có thể thay đổi đường cong được mô tả.

Ta hãy xét một đường gấp khúc có các đỉnh $$P_0, P_1, P_2, P_3$$ với các vector tọa độ tương ứng là $$\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2, \mathbf{p}_3$$. Các vector của các đoạn gấp khúc sẽ là:

$$\mathbf{a}_1 = \mathbf{p}_1 - \mathbf{p}_0, \quad \mathbf{a}_2 = \mathbf{p}_2 - \mathbf{p}_1, \quad \mathbf{a}_3 = \mathbf{p}_3 - \mathbf{p}_2.$$

Vector của mỗi điểm trên đường cong sẽ được biểu diễn theo dạng tham số như sau:

$$\mathbf{r}(t) = \mathbf{a}_0 + f_1(t)\mathbf{a}_1 + f_2(t)\mathbf{a}_2 + f_3(t)\mathbf{a}_3$$

với $$\mathbf{a}_0 = \mathbf{p}_0$$ và $$f_i$$ là các hàm số của $$t$$ trong khoảng $$[0, 1]$$.

Ta muốn đường cong tham số của ta có hai đầu trùng với đường cong thực tế, tức là:

$$\mathbf{r}(0) = \mathbf{p}_0, \quad \mathbf{r}(1) = \mathbf{p}_3.$$

Thay vào biểu thức của $$\mathbf{r}(t)$$, ta được:

$$f_1(0) = f_2(0) = f_3(0) = 0 \quad \text{và} \quad f_1(1) = f_2(1) = f_3(1) = 1.$$

Tiếp theo, ta muốn rằng tiếp tuyến tại $$P_0$$ và $$P_3$$ sẽ cùng phương và chiều với các vector $$\mathbf{a}_1$$ và $$\mathbf{a}_3$$. Lấy đạo hàm của $$\mathbf{r}(t)$$ theo $$t$$ ta có:

$$\mathbf{r}'(t) = f_1'(t)\mathbf{a}_1 + f_2'(t)\mathbf{a}_2 + f_3'(t)\mathbf{a}_3.$$

Điều kiện về tiếp tuyến sẽ cho ta:

$$\mathbf{r}'(0) = f_1'(0)\mathbf{a}_1 + f_2'(0)\mathbf{a}_2 + f_3'(0)\mathbf{a}_3 = k\mathbf{a}_1,$$
$$\mathbf{r}'(1) = f_1'(1)\mathbf{a}_1 + f_2'(1)\mathbf{a}_2 + f_3'(1)\mathbf{a}_3 = k\mathbf{a}_3,$$

tương đương với $$f_2'(0) = f_3'(0) = f_1'(1) = f_2'(1) = 0$$.

Ta cũng muốn rằng đạo hàm cấp hai $$\mathbf{r}''(t) = f_1''(t)\mathbf{a}_1 + f_2''(t)\mathbf{a}_2 + f_3''(t)\mathbf{a}_3$$ chỉ phụ thuộc vào $$\mathbf{a}_1, \mathbf{a}_2$$ tại $$P_0$$ và $$\mathbf{a}_2, \mathbf{a}_3$$ tại $$P_3$$. Để thỏa mãn điều kiện này $$f_3''(0) = f_1''(1) = 0$$.

Bézier chọn các hàm $$f$$ là các hàm đa thức bậc $$3$$:

$$f_i(t) = \alpha_i t^3 + \beta_i t^2 + \gamma_i t + \delta_i, \quad 1 \le i \le 3.$$

Thay vào các điều kiện ở trên và giải hệ phương trình tuyến tính ta được:

$$f_1(t) = t^3 - 3t^2 + 3t, \quad f_2(t) = -2t^3 + 3t^2, \quad f_3(t) = t^3.$$

Khi đó:

$$\mathbf{r}(t) = \mathbf{a}_0 + (t^3 - 3t^2 + 3t)\mathbf{a}_1 + (-2t^3 + 3t^2)\mathbf{a}_2 + t^3\mathbf{a}_3, \quad 0 \le t \le 1.$$

Phương trình đường cong theo tham số này cho phép ta điều chỉnh hình dạng của đường cong bằng cách thay đổi các vector $$\mathbf{a}_0, \mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3$$. Đường cong Bézier cũng có thể được mở rộng bằng cách sử dụng các đa thức với bậc lớn hơn $$3$$ nhưng trong thực tế việc này là không cần thiết. Thậm chí trong một số trường hợp đơn giản hơn, người ta chỉ dùng đường cong Bézier bậc $$2$$:

$$\mathbf{r}(t) = \mathbf{a}_0 + (-t^2 + 2t)\mathbf{a}_1 + t^2\mathbf{a}_2.$$

Bézier đã phát triển phương pháp mô tả đường cong trên của mình thành hệ thống UNISURF phục vụ cho công việc sản xuất ô tô. Thay vì những mô tả phức tạp, với mỗi đoạn cong, ta chỉ cần lưu tọa độ của $$4$$ điểm mà thôi, giúp cho việc số hóa đường cong trở nên đơn giản hơn rất nhiều. Tuy nhiên phải đến năm 1966, khi Renault ký thỏa thuận hợp tác với một hãng xe nổi tiếng khác là Peugeot, phần mềm này mới bắt đầu được các kỹ sư sử dụng. Năm 1968 đánh dấu sự ra đời của mẫu xe Peugeot 204, chiếc xe đầu tiên có toàn bộ vỏ xe được xây dựng sử dụng phần mềm máy tính. Sự kiện này có ý nghĩa quan trọng là cột mốc bắt đầu vai trò của CAD (*Computer Aided Design* – thiết kế có máy tính hỗ trợ) trong các ngành công nghiệp.

*Hình 2: Mẫu xe Peugeot 204 ra đời năm 1968.*

> Bézier từng kể lại rằng, một nhân tố giúp ông thuyết phục thành công mọi người sử dụng phương pháp của mình là việc gán các kết quả toán học cho giáo sư Onésimer Durand, một nhân vật giả tưởng ông tự bịa ra. Điều này giúp mọi người cảm thấy tin tưởng nhiều hơn vào các kết quả của Bézier. Nhiều thập kỷ sau, Bézier khi đi giảng bài vẫn được hỏi rằng giáo sư Durand là ai và giảng dạy ở đâu!

Về mặt lịch sử, đường cong Bézier đã được khám phá trước đó không lâu bởi De Casteljau, một kỹ sư ở hãng xe Citroën cũng của Pháp. Công trình này được ông công bố nội bộ năm 1963. Tuy nhiên, do hãng coi đây là một bí mật công nghiệp, nó đã không được công bố ra bên ngoài cho đến tận năm 1975.

Thay vì sử dụng các vector như Bézier, De Casteljau xấp xỉ các đường cong dựa trên các điểm cực. Giả sử một đường cong có hai đầu ở $$P_0$$ và $$P_2$$. Một điểm $$P_1$$ được sử dụng để làm điểm điều khiển. Trên $$P_0 P_1$$ lấy điểm $$Q_0$$ sao cho $$\frac{P_0 Q_0}{P_0 P_1} = k$$. Tương tự, trên $$P_1 P_2$$ lấy điểm $$Q_1$$ sao cho $$\frac{P_1 Q_1}{P_1 P_2}$$ cũng bằng $$k$$. Trên $$Q_0 Q_1$$ ta lại lấy điểm $$R$$ sao cho $$\frac{Q_0 R}{Q_0 Q_1} = k$$. Từ tọa độ của $$P_0, P_1, P_2$$ có thể dễ dàng tính được tọa độ của $$Q_0, Q_1$$ và $$R$$ bằng các công thức hình học giải tích. $$R$$ sẽ là một điểm nằm trên đường cong ta cần mô tả. Tiếp đó, các bộ ba điểm $$P_0, Q_0, R$$ và $$R, Q_1, P_2$$ lại cho ta $$2$$ điểm tiếp theo thuộc đường cong. Lặp lại quá trình này cho đến khi được số lượng điểm nằm trên đường cong đủ dày đặc, ta có thể nối chúng bằng các đoạn thẳng để xấp xỉ đường cong. Bạn đọc có thể tự chứng minh để thấy rằng các điểm được xác định bằng thuật toán trên nằm trên một đường cong Bézier bậc $$2$$. Khi ta di chuyển các điểm $$P_0, P_1$$ và $$P_2$$, ta có thể thay đổi được hình dạng của đường cong theo ý muốn.

![Hình 3: Thuật toán De Casteljau](/public/pi/tap7-so10/figures/fig-01-decasteljau.svg)
*Hình 3: Thuật toán De Casteljau.*

Do De Casteljau phát hiện ra trước nhưng không được đặt tên cho đường cong, người ta đã bù đắp bằng cách đặt tên thuật toán tách đường cong trên là thuật toán De Casteljau. Thuật toán De Casteljau với $$k = 0{,}5$$ có thể được cài đặt hiệu quả trên các máy tính điện tử do việc chia một số cho $$2$$ là rất dễ dàng với hệ cơ số nhị phân.

Đường cong Bézier còn có thể được mở rộng cho không gian $$3$$ chiều. Khi đó ta sẽ có mặt cong Bézier.

*Hình 4: Mặt cong Bézier trong không gian 3 chiều.*

> **Đường cong Bézier và font chữ máy tính**
>
> Việc hiển thị các font chữ khi soạn thảo văn bản trên máy tính cũng như khi in ấn từ máy tính là một vấn đề tưởng đơn giản nhưng lại phức tạp. Vào thời ban đầu của máy tính, các font được lưu dưới dạng bitmap, với các kích cỡ font khác nhau, ta cần các bitmap với độ phân giải khác nhau, rất tốn kém và không hiệu quả.
>
> Đến năm 1985, John Warnock, người sáng lập ra công ty Adobe, đã đưa ra một giải pháp mới. Ông đã phát triển một ngôn ngữ lập trình với tên gọi PostScript để có thể xây dựng trang văn bản dựa trên các cấu trúc toán học. Trong đó, các font chữ được lưu dưới dạng font vector, dạng font mà sau này cả Apple lẫn Microsoft đều sử dụng cho các thế hệ font chữ sau này. Với những thành phần của font chữ là dạng đường cong, đường cong Bézier bậc $$3$$ được sử dụng để lưu trữ chúng trong máy tính. Ví dụ như với chữ O, với mỗi đoạn cong giữa hai điểm được đánh dấu liên tiếp, người ta cần lưu $$4$$ tọa độ gồm tọa độ của hai điểm được đánh dấu và tọa độ của hai điểm còn lại để biểu diễn đoạn cong này dưới dạng đường cong Bézier.
>
> Đường cong Bézier cũng trở thành công cụ chính trong Illustrator, một phần mềm khác của Adobe. Thay vì các thao tác phức tạp, những người thiết kế đồ họa chỉ cần nhấn chuột vài lần để tạo một đường cong trong phần mềm. Việc này đã thay đổi hoàn toàn ngành công nghiệp thiết kế đồ họa.

## 2. Sơ lược về đa thức Bernstein

Nếu viết đường cong Bézier bậc $$3$$ theo tọa độ của các điểm xác định nó (thay vì các vector $$\mathbf{a}_i$$), ta được phương trình:

$$\mathbf{r}(t) = (1 - t)^3 \mathbf{p}_0 + 3t(1 - t)^2 \mathbf{p}_1 + 3t^2(1 - t)\mathbf{p}_2 + t^3 \mathbf{p}_3.$$

Các đa thức $$(1 - t)^3, 3t(1 - t)^2, 3t^2(1 - t)$$ và $$t^3$$ có thể được coi là trọng số ứng với tọa độ của mỗi điểm trong biểu diễn của đường cong. Bạn đọc với trực giác toán học tốt sẽ nhận ngay thấy chúng là các đa thức thành phần khi ta tiến hành khai triển $$(t + (1 - t))^3$$.

Các đa thức dạng này còn được gọi là các đa thức Bernstein:

$$B_i^n(t) = \binom{n}{i} t^i (1 - t)^{n - i}, \quad 0 \le i \le n, \; 0 \le t \le 1.$$

Các đa thức Bernstein được suy ra từ biến đổi sau:

$$1 = 1^n = (t + (1 - t))^n = \sum_{i=0}^{n} \binom{n}{i} t^i (1 - t)^{n - i} = \sum_{i=0}^{n} B_i^n(t).$$

Chúng được đặt tên theo nhà toán học Liên Xô Sergei Bernstein. Ông là một nhà toán học có nhiều đóng góp về vấn đề xấp xỉ hàm số. Ta luôn có thể biểu diễn một đa thức bất kỳ dưới dạng tổ hợp tuyến tính của các đa thức Bernstein. Theo thuật ngữ trong đại số tuyến tính, các đa thức này tạo thành một cơ sở của không gian vector các đa thức.

*Sergei Natanovich Bernstein (1880 – 1968).*

Bernstein đã sử dụng các đa thức mang tên mình để chứng minh định lý xấp xỉ Weierstrass: “các đa thức với bậc đủ cao có thể xấp xỉ bất cứ hàm số liên tục nào trên một khoảng hữu hạn”. Ông đã chứng minh rằng:

$$\lim_{n \to \infty} B_n(f, t) = f(t)$$

với $$B_n(f, t) = \sum_{i=0}^{n} f\left(\frac{i}{n}\right) B_i^n(t)$$ trên khoảng $$[0, 1]$$ (chứng minh này được trình bày ở phần phụ lục). Do biến đổi $$t \to \frac{t - a}{b - a}$$ cũng biến đổi $$[a, b] \to [0, 1]$$ nên định lý được chứng minh.

Tuy rằng tốc độ hội tụ của hàm đa thức $$B_n$$ rất chậm, trong thực tế các đa thức Bernstein bậc $$2$$ hoặc bậc $$3$$ thường đã đủ để thỏa mãn các nhu cầu ứng dụng, ví dụ như trường hợp đường cong Bézier. Bản thân De Casteljau cũng đã tiến hành xây dựng nghiên cứu của mình dựa trên lý thuyết về đa thức Bernstein. Có thể thấy rằng những nghiên cứu toán học tưởng như trừu tượng lại nhiều lúc tạo cơ sở cho những ứng dụng thực tiễn đầy thú vị.

> **Hàm spline**
>
> Trước kia, người ta dùng thuật ngữ *spline* để gọi tên thanh gỗ được uốn cong bằng cách kẹp cố định một số điểm. Cách làm này giúp tạo ra đường cong được uốn tự nhiên trong quá trình đóng tàu. Trong toán học, các hàm số có dạng đa thức trên từng đoạn được gọi là các hàm spline. Những đường cong dùng để xấp xỉ sử dụng những hàm spline được gọi là các đường cong spline, bao gồm đường cong Bézier và những đường cong được phát triển sau này dựa trên nó như B-spline, NURB,... Những đường cong này hiện nay được ứng dụng rộng rãi trong các lĩnh vực công nghiệp như sản xuất máy bay, ô tô, thời trang,... cũng như trong các lĩnh vực đồ họa máy tính và kiến trúc.

## 3. Vẽ đường cong Bézier bằng quỹ tích trong GeoGebra

Ta có thể vẽ đường cong Bézier bằng cách nhập phương trình tham số một cách trực tiếp. Tuy nhiên, việc vẽ bằng quỹ tích sẽ mang tính trực quan hơn. Để vẽ đường cong này theo quỹ tích, ta sử dụng cách mô tả của De Casteljau và cho hệ số $$k$$ thay đổi trong khoảng $$[0, 1]$$. Khi $$k = 0$$, $$R$$ trùng với $$P_0$$, còn khi $$k = 1$$, $$R$$ trùng với $$P_2$$. Quỹ tích của $$R$$ chính là đường cong Bézier.

Trong GeoGebra, trước hết ta chọn các điểm $$P_0, P_1$$ và $$P_2$$ trong mặt phẳng rồi nối các đoạn thẳng $$P_0 P_1$$ và $$P_1 P_2$$:

```
d1 = segment(P0, P1)
d2 = segment(P1, P2)
```

Ta cho tham số $$k$$ chạy từ $$0$$ đến $$1$$:

```
k = slider(0, 1)
```

Để xác định các điểm $$Q_0$$ và $$Q_1$$, thay vì dùng công thức dạng vector, ta có thể sử dụng giao điểm của đường tròn và đoạn thẳng:

```
Q0 = intersect(circle(P0, d1 * k), d1)
Q1 = intersect(circle(P1, d2 * k), d2)
```

Điểm $$R$$ cũng được xác định tương tự:

```
d3 = segment(Q0, Q1)
R = intersect(circle(Q0, d3 * k), d3)
```

Ta ấn chuột phải vào điểm $$R$$ và chọn “Show trace”. Khi đó, cho thanh trượt của $$k$$ di chuyển từ $$0$$ đến $$1$$, quỹ tích của $$R$$ sẽ cho ta đường cong Bézier bậc $$2$$ (bạn đọc có thể thử chứng minh bằng hình học giải tích rằng nó chính là đường cong này).

Với đường cong Bézier bậc $$3$$, ta sẽ có $$4$$ điểm $$P_0, P_1, P_2$$ và $$P_3$$. Để tiến hành dựng đường cong, ta xác định các điểm $$Q_0, Q_1$$ và $$Q_2$$ sao cho $$\frac{P_0 Q_0}{P_0 P_1} = \frac{P_1 Q_1}{P_1 P_2} = \frac{P_2 Q_2}{P_2 P_3} = k$$. Từ $$3$$ điểm này, ta lại tiếp tục tìm các điểm $$R_1, R_2$$ và $$S$$ sao cho $$\frac{Q_0 R_1}{Q_0 Q_1} = \frac{Q_1 R_2}{Q_1 Q_2} = \frac{R_1 S}{R_1 R_2} = k$$. Quỹ tích của $$S$$ chính là đường cong cần dựng.

![Hình 7: Đường cong Bézier bậc 3 dưới dạng quỹ tích trong GeoGebra](/public/pi/tap7-so10/figures/fig-01-geogebra-cubic.svg)
*Hình 7: Đường cong Bézier bậc 3 dưới dạng quỹ tích trong GeoGebra.*

Với các đường cong Bézier bậc cao hơn, quá trình cũng tương tự, ở mỗi bước ta giảm đi một điểm cho đến khi chỉ còn lại điểm cuối cùng và tìm quỹ tích của điểm này.

Cho trường hợp đường cong Bézier bậc $$3$$, ta có thể thay đổi vị trí các điểm $$P_i$$ để được các dạng đường cong khác nhau (đường cong có điểm uốn, đường cong có vòng, đường cong có điểm đỉnh). Có thể thấy, chỉ với tọa độ của vài điểm trong không gian, ta đã có thể xấp xỉ những đường cong phức tạp. Do tính dễ điều chỉnh này mà đường cong Bézier còn được sử dụng để tạo hình động trong đồ họa máy tính. Ta chỉ cần yêu cầu phần mềm thay đổi tọa độ của các điểm điều khiển và toàn bộ đường cong sẽ được di chuyển theo mà không phải đưa ra yêu cầu phức tạp nào khác.

## 4. Lời kết

Đường cong Bézier cho thấy ngay cả trong các ngành sản xuất phục vụ đời sống, toán học cũng có thể có những đóng góp quan trọng giúp cải tiến và nâng cao hiệu quả công việc. Toán học được ứng dụng rất phổ biến trong các ngành công nghiệp nhưng vai trò này của nó lại ít được các tài liệu nhắc đến. Việc trình bày về những ứng dụng này cho học sinh sẽ giúp các em có hứng thú hơn với các lĩnh vực khoa học và công nghệ khi định hướng tương lai cho bản thân. Những đường cong hình học còn có nhiều ứng dụng thú vị khác mà Pi sẽ trình bày trong các số sau này với độc giả.

## Phụ lục: Chứng minh định lý xấp xỉ Weierstrass sử dụng đa thức Bernstein

Xét

$$B_n(f, t) = \sum_{i=0}^{n} f\left(\frac{i}{n}\right) B_i^n(t) = \sum_{i=0}^{n} \binom{n}{i} (1 - t)^{n - i} t^i f\left(\frac{i}{n}\right).$$

Với $$t \in [0, 1]$$, ta có:

$$\left\lvert f(t) - B_n(f, t) \right\rvert = \left\lvert (t + (1 - t))^n f(t) - B_n(f, t) \right\rvert = \left\lvert \sum_{i=0}^{n} B_i^n(t) \left(f(t) - f\left(\frac{i}{n}\right)\right) \right\rvert$$

$$\le \sum_{i=0}^{n} \binom{n}{i} (1 - t)^{n - i} t^i \left\lvert f(t) - f\left(\frac{i}{n}\right) \right\rvert = S.$$

![Hình 9: Các đa thức Bernstein bậc 1, 2, 3](/public/pi/tap7-so10/figures/fig-01-bernstein.svg)
*Hình 9: a) Các đa thức Bernstein bậc 1. b) Các đa thức Bernstein bậc 2. c) Các đa thức Bernstein bậc 3.*

Quan sát đồ thị của các $$B_i^n(t)$$, ta nhận thấy đỉnh của chúng sẽ gần với một giá trị $$t = \frac{i}{n}$$ và phần lớn diện tích dưới đường cong sẽ phân bố xung quanh đỉnh này. Điều đó có nghĩa rằng các hàm số Bernstein có $$\frac{i}{n}$$ gần với $$t$$ hơn sẽ có đóng góp nhiều hơn cho $$B_n(f, t)$$. Do đó, ta có thể tách $$S$$ thành hai phần như sau với $$\delta > 0$$:

$$S = \sum_{\lvert \frac{i}{n} - t \rvert \ge \delta} \binom{n}{i} (1 - t)^{n - i} t^i \left\lvert f(t) - f\left(\frac{i}{n}\right) \right\rvert + \sum_{\lvert \frac{i}{n} - t \rvert < \delta} \binom{n}{i} (1 - t)^{n - i} t^i \left\lvert f(t) - f\left(\frac{i}{n}\right) \right\rvert = S_1 + S_2.$$

Tiến hành khai triển đại số và sử dụng một số công thức để biến đổi tổ hợp, ta có các công thức sau:

$$\sum_{i=0}^{n} B_i^n(t) = 1, \quad \sum_{i=0}^{n} i \cdot B_i^n(t) = nt, \quad \sum_{i=0}^{n} i(i - 1) \cdot B_i^n(t) = n(n - 1)t^2.$$

Từ ba công thức này ta có:

$$\sum_{i=0}^{n} (i - nt)^2 B_i^n(t) = \sum_{i=0}^{n} \left[i(i - 1) - (2nt - 1)i + n^2 t^2\right] B_i^n(t) = n(n - 1)t^2 - (2nt - 1)nt + n^2 t^2 = nt(1 - t) \le \frac{n}{4}.$$

Chia cả hai vế cho $$n^2$$ ta được:

$$\sum_{i=0}^{n} \left(\frac{i}{n} - t\right)^2 B_i^n(t) \le \frac{1}{4n}.$$

Do đó:

$$\sum_{\lvert \frac{i}{n} - t \rvert \ge \delta} B_i^n(t) \le \frac{1}{\delta^2} \sum_{\lvert \frac{i}{n} - t \rvert \ge \delta} \left(\frac{i}{n} - t\right)^2 B_i^n(t) \le \frac{1}{\delta^2} \cdot \frac{1}{4n}.$$

Với giá trị $$M$$ thỏa mãn $$\lvert f(t) \rvert \le M$$ trên $$[0, 1]$$, ta có:

$$S_1 \le \sum_{\lvert \frac{i}{n} - t \rvert \ge \delta} \left\lvert f(t) - f\left(\frac{i}{n}\right) \right\rvert B_i^n(t) \le 2M \cdot \frac{1}{4n\delta^2} = \frac{M}{2\delta^2 n}.$$

Với một giá trị $$\varepsilon$$ cho trước, với $$\delta$$ đủ nhỏ sao cho $$\lvert f(u) - f(v) \rvert \le \frac{\varepsilon}{2}$$ khi $$\lvert u - v \rvert < \delta$$ trong khoảng $$[0, 1]$$, ta có:

$$S_2 \le \sum_{\lvert \frac{i}{n} - t \rvert < \delta} \frac{\varepsilon}{2} \cdot B_i^n(t) \le \frac{\varepsilon}{2} \sum_{i=0}^{n} B_i^n(t) = \frac{\varepsilon}{2}.$$

Tóm lại, với $$\varepsilon > 0$$ cho trước và $$\delta$$ thỏa mãn điều kiện nêu ở trên, khi $$n$$ đủ lớn để $$\frac{M}{2\delta^2 n} < \frac{\varepsilon}{2}$$, ta có:

$$\lvert f(t) - B_n(f, t) \rvert < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.$$

Thay vì biến đổi sử dụng các công thức tổ hợp, ta cũng có thể sử dụng bất đẳng thức Chebyshev trong xác suất để chứng minh $$S_1 \le \frac{M}{2\delta^2 n}$$. Bất đẳng thức Chebyshev được phát biểu như sau: Cho $$p$$ là một phân phối rời rạc với giá trị trung bình $$m$$ và độ lệch chuẩn $$\sigma$$, khi đó: $$P(\lvert x - m \rvert \ge s \cdot \sigma) \le \frac{1}{s^2}$$ (chứng minh của bất đẳng thức này không quá phức tạp và có thể được tìm thấy trong các giáo trình xác suất hoặc qua internet). Với trường hợp của ta, $$B_i^n(t)$$ là các giá trị ứng với $$p(x = i)$$ của phân phối nhị thức có trung bình là $$m = nt$$. Độ lệch chuẩn tương ứng của phân phối này sẽ là $$\sigma = \sqrt{nt(1 - t)}$$. Theo bất đẳng thức Chebyshev, chọn $$s$$ sao cho $$s \cdot \frac{\sigma}{n} = \delta$$, ta có:

$$P(\lvert x - nt \rvert \ge s \cdot \sigma) = \sum_{\lvert \frac{i}{n} - t \rvert \ge \delta} B_i^n(t) \le \frac{1}{s^2} = \frac{\sigma^2}{n^2 \delta^2} = \frac{t(1 - t)}{n\delta^2} \le \frac{1}{4n\delta^2}.$$

## Tài liệu tham khảo

- [1] Farin, Gerald. *Curves and Surfaces for Computer-Aided Geometric Design*. Elsevier, 28 June 2014.
- [2] Farin, Gerald E, et al. *Handbook of Computer Aided Geometric Design*. Amsterdam; Boston, Mass., Elsevier, 2002.
- [3] Havil, Julian. *Curves for the Mathematically Curious: An Anthology of the Unpredictable, Historical, Beautiful and Romantic*. Princeton, New Jersey; Oxford, Princeton University Press, 2019.
- [4] Levasseur, Kenneth M. “A Probabilistic Proof of the Weierstrass Approximation Theorem.” *The American Mathematical Monthly*, vol. 91, no. 4, Apr. 1984, p. 249, `https://doi.org/10.2307/2322960`. Accessed 31 Oct. 2019.
- [5] Salomon, David. *Curves and Surfaces for Computer Graphics*. New York, NY, Springer New York, 2006.
