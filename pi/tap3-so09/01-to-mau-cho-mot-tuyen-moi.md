---
layout: pi_article
issue_slug: "tap3-so09"
volume: 3
issue: 9
year: 2019
slug: "to-mau-cho-mot-tuyen-moi"
section: "Toán học và đời sống"
title: "Tô màu cho một tuyến mới. Tối đa hóa sự tương phản màu sắc trên bản đồ tàu điện ngầm"
author: "Simone F. Griffioen và Arthemy V. Kiselev (Hà Trung dịch)"
pages: "1–8"
lang: vi
permalink: /pi/tap3-so09/to-mau-cho-mot-tuyen-moi/
---

*Simone F. Griffioen và Arthemy V. Kiselev*
*(Người dịch: Hà Trung — Trường THPT Chuyên Lê Hồng Phong, Nam Định)*

> **LTS.** Trên bản đồ, mỗi một tuyến tàu hay một tuyến xe điện đều có màu sắc và tên gọi riêng. Khi người ta cần xây dựng một tuyến mới, vấn đề sẽ nảy sinh: Làm thế nào để màu sắc của tuyến mới trên bản đồ dễ phân biệt nhất với những tuyến đã có sẵn. Bài báo của hai tác giả Griffioen và Kiselev[^1] giới thiệu các phương pháp toán học mà họ đã thực hiện để giải quyết bài toán này. Tòa soạn *Pi* biên tập lại một số nội dung bản dịch để bạn đọc dễ theo dõi bài viết hơn.

Mỗi tuyến tàu điện ngầm có tên gọi và màu riêng của mình. Hiển nhiên là các màu sắc cần phải khác nhau tối đa. Giả sử rằng có một vài tuyến mới được xây dựng. Chúng tôi sẽ giải thích một phương pháp chọn màu cho các tuyến mới đó, sao cho các màu mới này khác nhau rõ rệt và cũng phân biệt rõ rệt với các màu đã có. Chúng ta sẽ sử dụng sơ đồ tàu điện ngầm ở Matx-cơ-va để minh họa.

- *"Bạn đã thấy ga cuối của tuyến xanh chưa?"*
- *"Tuyến đỏ sáng nào cũng quá tải vào thời điểm này."*
- *"Tôi sống ở tận cuối tuyến cam, vẫn ổn thôi, tôi có thể đi thang cuốn vào thẳng văn phòng làm việc."*
- *"Tớ phải chuyển sang tuyến tím đây. Mai gặp nhé!"*

Đó là những câu chuyện thường gặp ở những tuyến tàu điện, tuyến xe điện ngầm hay những tuyến đi đường sắt dưới lòng đất. Làm thế nào để màu sắc của tuyến mới trên bản đồ phải dễ phân biệt nhất với những tuyến đã có sẵn. Trong một số trường hợp, vấn đề còn trở nên phức tạp hơn khi ta phải thêm cùng một lúc hai hay nhiều tuyến mới. Lúc này, màu sắc của những tuyến mới không chỉ cần khác biệt với những tuyến sẵn có mà giữa chúng còn phải khác biệt nhất có thể.

Hệ thống tàu điện ngầm Matx-cơ-va mở từ năm 1935 với tổng chiều dài các tuyến 11 km và 13 ga. Cho đến nay hệ thống tàu điện ngầm của Matx-cơ-va đã có 196 ga và tổng chiều dài các tuyến lên tới hơn 327,5 km. Với mục đích của bài báo này thì đây là một bản đồ lý tưởng. Chúng ta có 14 tuyến tàu sẵn có và vài tuyến mới chuẩn bị được xây dựng. Chúng ta sẽ sử dụng bản đồ này để minh họa phương pháp của mình.

### Đo sự khác biệt giữa các màu

Để tối đa sự khác biệt giữa các màu trên một bản đồ, ta cần một phương pháp để mô tả và đo sự khác biệt giữa các màu sắc một cách khách quan. Với mục đích này, ta có thể coi mỗi màu như một điểm trong một *không gian của các màu*. Một ví dụ rất phổ biến là không gian RGB. Trong không gian này, mỗi màu sắc được đặc trưng bởi 3 thành phần R (red), G (green) và B (blue). Tuy nhiên, trong không gian RGB khoảng cách thông thường lại không tương ứng với sự phân biệt hay nhận thức về màu sắc của mắt người (không có tính chất *đồng nhận thức*).

Năm 1931, Ủy ban quốc tế về chiếu sáng (CIE) đã đo thị giác của hàng trăm người. Từ dữ liệu này, một số không gian màu sắc đã được tạo ra để việc trao đổi và chia sẻ thông tin về các màu sắc trở nên rõ ràng và dễ dàng hơn. Năm 1976, CIE đề nghị sử dụng 2 không gian xấp xỉ đồng nhận thức và hai công thức để đo sự khác biệt giữa các màu sắc. Hai không gian này được biết tới với tên viết tắt là **CIELAB** và **CIELUV**.

Trong không gian CIELAB, mỗi màu sắc được mô tả bởi ba tọa độ: $$L$$ (độ sáng), $$a$$ (thang mức độ đỏ–xanh lá cây) và $$b$$ (thang mức độ vàng–xanh nước biển). Khoảng giá trị của $$L$$ từ $$0$$ đến $$100$$; các chỉ số $$a, b$$ thường có giá trị từ $$-150$$ đến $$150$$. Không gian CIELAB không bị chặn, tuy nhiên trong thực tế ta chỉ quan tâm đến một phần của nó (ví dụ như những màu sắc các máy in có thể in hoặc những màu sắc mắt người có thể nhìn được). Mỗi một tập những màu sắc như vậy gọi là một *gam màu* (*color gamut*). Ví dụ trong không gian CIELAB, gam màu của Adobe 98 được mô tả như hình dưới đây.

![Gam màu của Adobe 98 trong không gian CIELAB](/public/pi/tap3-so09/figures/p03-gam-mau-cielab.svg)

*Hình 2. Gam màu của Adobe 98 trong không gian CIELAB. Ta xấp xỉ gam màu này bằng một đa diện với các đỉnh gần với các điểm $$A, \dots, H$$ như trong hình.*

Lúc đầu người ta cho rằng không gian màu CIELAB là gần như đồng nhận thức nên khoảng cách thông thường được dùng để đo sự khác biệt giữa 2 màu được mô tả bởi bộ ba tọa độ $$(L_1, a_1, b_1)$$ và $$(L_2, a_2, b_2)$$ là (công thức CIE76):

$$\Delta E_{ab} = \sqrt{(L_1 - L_2)^2 + (a_1 - a_2)^2 + (b_1 - b_2)^2}.$$

Chúng ta sẽ sử dụng không gian này để mô tả các màu sắc trong bản đồ tàu điện của Matx-cơ-va dưới dạng các tọa độ. Tọa độ của các màu này được trình bày trong bảng dưới đây:

| STT | Tên màu | $$L$$ | $$a$$ | $$b$$ | $$\min \Delta E_{ab}$$ |
| --- | --- | --- | --- | --- | --- |
| 1 | Red | 52 | 74 | 53 | 29,1 |
| 2 | Ocean green | 56 | -45 | 26 | 21,7 |
| 3 | Cobalt | 35 | 7 | -43 | 19,4 |
| 4 | Sky blue | 61 | -16 | -42 | 6,3 |
| 5 | Olive brown | 41 | 6 | 27 | 20,4 |
| 6 | Peach | 76 | 24 | 67 | 14,5 |
| 7 | Pinkish purple | 43 | 64 | -24 | 28,3 |
| 8 | Light mustard | 86 | 4 | 85 | 14,5 |
| 9 | Light grey | 71 | 0 | -2 | 9,4 |
| 10 | Greenish yellow | 80 | -26 | 68 | 17,8 |
| 11 | Turquoise blue | 56 | -21 | -29 | 6,3 |
| Water | Pale blue | 93 | -8 | -9 | 11,3 |
| Background | White | 100 | 0 | 0 | 9,4 |
| Text | Black | 13 | 2 | 0 | 20,4 |

*Bảng 1. Tọa độ các màu trong bản đồ tàu điện ngầm của Matx-cơ-va.*

Trên thực tế, không gian CIELAB là không hoàn toàn đồng nhận thức. Khi tọa độ của hai màu $$a, b$$ nhận những giá trị lớn, công thức CIE76 trở nên quá đơn giản và không thể phân biệt được sự khác nhau giữa các màu sắc như ở mắt người. Do đó một số công thức để phân biệt màu sắc mới được đưa ra. Công thức mới nhất mang tên **CIEDE2000** hoặc $$\Delta E_{00}$$.

Trong Bảng 1 ta thấy giá trị trung bình của các khoảng cách ngắn nhất là $$16{,}3$$. Chú ý rằng khoảng cách ngắn nhất đến các màu khác của một số màu là như nhau. Điều này xảy ra khi điểm màu gần nhất với $$A$$ là $$B$$ và ngược lại điểm màu gần nhất với $$B$$ lại là $$A$$.

### Mô hình toán học của vấn đề

Trong không gian các màu CIELAB ta sẽ cố định một gam màu $$\Gamma$$ – đó là tập hợp các màu mà mắt thường nhận biết được và phù hợp với việc sử dụng để tô màu các tuyến đường. Gam màu được xác định như một khối đa diện trong không gian CIELAB. Các màu đã được tô tất nhiên nằm trong gam màu này. Mỗi màu được biểu diễn bằng ba tọa độ của không gian CIELAB (xem Bảng 1). Như đã nói ở trên, hai màu được phân biệt tốt bằng mắt thường nếu khoảng cách của chúng trong không gian CIELAB là lớn, khoảng cách càng lớn thì hai màu càng dễ phân biệt. Do đó, việc gắn màu cho một tuyến đường mới được xây dựng sẽ dẫn đến bài toán sau:

Tìm màu $$x$$ thuộc gam màu $$\Gamma$$ sao cho khoảng cách từ $$x$$ đến tất cả các màu đã có sẵn trên bản đồ mà ta gọi là $$P$$ là lớn nhất có thể.

Phát biểu toán học của vấn đề này được gọi là bài toán *minimax*.

**Bài toán 1** *(Thêm một màu mới).* Tìm màu $$x$$ thuộc gam màu $$\Gamma$$ sao cho

$$\min_{p_i \in P} \lVert x - p_i \rVert \longrightarrow \max_{x \in \Gamma}.$$

Trong tình huống phức tạp hơn khi ta cần hai hoặc nhiều tuyến mới, bài toán sẽ được mô tả như sau:

**Bài toán 2** *(Thêm nhiều màu mới).* Tìm tập hợp $$X = \{x_1, \dots, x_m\}$$ gồm $$m$$ màu thuộc gam màu $$\Gamma$$ sao cho

$$\min_{x_i, x_j \in X;\, i \neq j;\, p_k \in P} \bigl\{ \lVert x_i - x_j \rVert, \lVert x_i - p_k \rVert \bigr\} \longrightarrow \max_{X \subset \Gamma}.$$

Trong biểu thức trên, ta muốn tối đa khoảng cách nhỏ nhất giữa các màu mới và khoảng cách nhỏ nhất giữa chúng với những màu đã sẵn có trên bản đồ. Chúng ta cũng có thể giải Bài toán 2 bằng cách làm từng bước, mỗi bước thêm một màu và đưa bài toán về việc giải Bài toán 1. Tuy nhiên, bạn đọc có thể tự suy luận rằng cách tiếp cận này sẽ không cho ta kết quả tối ưu (chẳng hạn việc chọn màu đầu tiên quá tối ưu có thể sẽ khiến cho ta không chọn thêm được các màu tiếp theo đủ phân biệt với các màu đã có).

### Phương pháp lược đồ Voronoi

Vì không gian CIELAB có vô hạn điểm nên không thể thử tất cả các màu để tìm ra phương án tối ưu. Thay vào đó, ta thử một số hữu hạn các màu (gọi là *tập các màu được đề xuất*). Ta có thể tìm tập các màu được đề xuất thông qua phương pháp lược đồ Voronoi.

Lược đồ Voronoi được đặt theo tên nhà toán học người Nga Georgy Feodosevich Voronoi (28/4/1868 – 20/11/1908). Trong một không gian mà giữa hai điểm luôn xác định một khoảng cách, ta cho trước một tập hợp rời rạc các điểm. Lược đồ Voronoi là một cách phân hoạch không gian này căn cứ trên khoảng cách giữa các điểm của không gian tới tập hợp các điểm đã cho – những *điểm Voronoi*. Không gian sẽ được phân hoạch thành các đa diện gọi là các *ô Voronoi*, mỗi ô chứa tất cả các điểm gần điểm Voronoi tương ứng hơn các điểm Voronoi khác. Các mặt của lược đồ Voronoi là tập hợp các điểm có cùng khoảng cách tới hai điểm Voronoi gần nhất.

![Một lược đồ Voronoi hai chiều](/public/pi/tap3-so09/figures/p05-luoc-do-voronoi.svg)

*Hình 5. Một lược đồ Voronoi hai chiều. Chú ý rằng tất cả các cạnh của đa diện Voronoi đều là một phần của các (mặt) trung trực của các đoạn thẳng nối 2 điểm trong lược đồ.*

**Định nghĩa.** Cho $$P = \{p_1, \dots, p_k\} \subset \mathbb{R}^3$$ là một tập hữu hạn (ví dụ như những màu đã có sẵn trên bản đồ) sao cho $$p_i \neq p_j$$ với mọi $$i \neq j$$. Đa diện Voronoi của điểm $$p_i$$ được định nghĩa là miền

$$V(p_i) := \bigl\{ x \in \mathbb{R}^3 : \lVert x - p_i \rVert \le \lVert x - p_j \rVert \text{ với mọi } j \neq i \bigr\}.$$

Tập $$\mathcal{V}(P) = \{V(p_1), \dots, V(p_k)\}$$ gọi là *lược đồ Voronoi* (ba chiều) sinh bởi các điểm trong $$P$$.

Ta có thể dễ dàng chứng minh rằng điểm $$x$$ cần tìm trong Bài toán 1 thuộc vào giao các miền ở một trong 4 trường hợp sau:

1. Giao của ba mặt Voronoi (mặt của các đa diện Voronoi).
2. Giao của hai mặt Voronoi và một mặt biên của gam màu $$\Gamma$$.
3. Giao của một mặt Voronoi và hai mặt biên của gam màu $$\Gamma$$.
4. Giao của ba mặt biên của gam màu $$\Gamma$$.

Điều này nghĩa là sau khi tính toán được tập các màu được đề xuất ta chỉ cần đo độ khác biệt của từng màu được đề xuất với các màu trong tập $$P$$ và so sánh để tìm ra tập các màu thỏa mãn điều kiện. Trên thực tế, tập thỏa mãn là hữu hạn và thường khá nhỏ. Đây là phương pháp **CIE76 Voronoi** để giải quyết Bài toán 1. Trong Bảng 2 chúng tôi liệt kê 5 màu thu được khi sử dụng phương pháp này cho bản đồ tàu điện ngầm của thủ đô Matx-cơ-va. Thông tin về 5 màu này cũng có thể bổ sung vào Bảng 1.

Về nguyên tắc, phương pháp Voronoi sẽ cho ta lời giải tối ưu toàn cục đối với Bài toán 1 nếu chúng ta có một không gian đồng nhận thức. Tuy nhiên cho tới nay vẫn chưa có một không gian như vậy, vì thế chúng ta sẽ tìm cách có những đánh giá tốt hơn.

Vì khoảng cách CIEDE2000 chính xác hơn nhiều so với khoảng cách thông thường (trong việc phân biệt màu), chúng ta có thể hoàn thiện phương pháp của mình bằng cách tìm điểm tối ưu thông qua khoảng cách $$\Delta E_{00}$$ thay vì dùng khoảng cách thông thường. Phương pháp mới này được gọi là phương pháp phối hợp **CIE76–CIEDE2000 Voronoi**. Trong Bảng 3 là danh sách năm màu thu được khi áp dụng phương pháp này cho bản đồ tàu điện ngầm của Matx-cơ-va. Ta có thể thấy, kết quả nhận được tốt hơn hẳn phương pháp CIE76 Voronoi. Tất nhiên ta cũng nhận thấy các giá trị ở cột về khoảng cách $$\Delta E_{00}$$ trong Bảng 3 giảm chậm hơn nhiều so với trong Bảng 2.

| Color | $$\min \Delta E_{ab}$$ | $$\min \Delta E_{00}$$ | $$L$$ | $$a$$ | $$b$$ |
| --- | --- | --- | --- | --- | --- |
| Bright green | 114,4 | 22,0 | 83 | -138 | 91 |
| Blue | 87,0 | 19,8 | 33 | 80 | -109 |
| Sea green | 67,7 | 13,1 | 85 | -106 | 31 |
| Cyan | 65,3 | 21,9 | 87 | -78 | -21 |
| Bright pink | 56,1 | 14,4 | 60 | 100 | -64 |

*Bảng 2. Năm màu đầu tiên được chọn khi áp dụng phương pháp CIE76 Voronoi cho bản đồ tàu điện ngầm Matx-cơ-va.*

| Color | $$\min \Delta E_{00}$$ | $$L$$ | $$a$$ | $$b$$ |
| --- | --- | --- | --- | --- |
| Cyan | 23,9 | 87 | -78 | -21 |
| Bright green | 22,0 | 83 | -138 | 91 |
| Blue | 19,8 | 33 | 80 | -109 |
| Pale lavender | 19,7 | 86 | 23 | -22 |
| Rose pink | 19,8 | 78 | 59 | 12 |

*Bảng 3. Năm màu đầu tiên được chọn bằng phương pháp CIE76–CIEDE2000 Voronoi cho bản đồ tàu điện ngầm Matx-cơ-va.*

### Phương pháp đơn hình

Ta cũng có thể giải quyết Bài toán 2 ở góc độ khoảng cách thông thường bằng phương pháp đơn hình. Xét Bài toán 2 với trường hợp $$m = 2$$, ta muốn tìm giá trị lớn nhất của hàm số

$$M(x, y) = \min_{p_i \in P;\, x, y \in \Gamma} \bigl\{ \lVert x - p_i \rVert, \lVert y - p_i \rVert, \lVert x - y \rVert \bigr\}.$$

Khi nghiên cứu bài toán tìm cực trị của một hàm tuyến tính trên miền ràng buộc được xác định bởi tập nghiệm của một hệ phương trình hoặc bất phương trình tuyến tính. Mô tả bằng hình học thì miền ràng buộc này là một đa diện lồi (có thể không bị chặn). Nếu bài toán có nghiệm thì nghiệm đó phải là một đỉnh của đa diện này. Thuật toán đơn hình xuất phát từ một đỉnh bất kỳ của đa diện miền ràng buộc. Nếu tìm được một đỉnh lân cận mà tại đó giá trị của hàm tốt hơn so với tại đỉnh hiện tại, thì ta di chuyển tới đỉnh lân cận đó, và tiếp tục như vậy.

Ta có $$(x, y) \in \Gamma \times \Gamma \subset \mathbb{R}^6$$. Ta cũng có thể viết lại vấn đề này ở dạng sau: trước hết, ta thêm một biến mới là $$x_0$$ và xét véc-tơ $$\widetilde{x} = (x_0, x, y) \in \mathbb{R}^7$$ và tìm giá trị lớn nhất của hàm số $$M_0(\widetilde{x}) = x_0$$ trong tất cả các $$\widetilde{x} \in \mathbb{R} \times \Gamma \times \Gamma$$ thỏa mãn các điều kiện sau:

$$\lVert x - p_i \rVert - x_0 \ge 0 \text{ với mỗi } p_i \in P, \qquad (1a)$$

$$\lVert y - p_j \rVert - x_0 \ge 0 \text{ với mỗi } p_j \in P, \qquad (1b)$$

$$\lVert x - y \rVert - x_0 \ge 0. \qquad (1c)$$

Giờ ta có thể sử dụng phương pháp đơn hình để tìm giá trị lớn nhất của hàm $$M_0(\widetilde{x})$$. Chú ý rằng biên của gam màu cho ta các điều kiện tuyến tính và các điều kiện phi tuyến chỉ nằm ở ba bất đẳng thức trên.

Vì phương pháp đơn hình chỉ cho ta giá trị tối ưu có tính chất địa phương, ta sẽ áp dụng phương pháp này cho một triệu điểm ngẫu nhiên $$(x_0, x, y) \in \mathbb{R}^7$$ là các giá trị ban đầu (với $$x_0 \in [0, 20]$$ và $$(x, y) \in \Gamma \times \Gamma$$). Với mỗi giá trị ban đầu, phương pháp đơn hình sẽ cho ta tương ứng được một điểm tối ưu địa phương với khoảng cách đang sử dụng là $$\Delta E_{ab}$$.

Ở bước tiếp theo, trong những điểm tối ưu địa phương vừa tìm được, ta chọn một điểm có khoảng cách $$\Delta E_{00}$$ đến những màu sẵn có trên bản đồ lớn nhất. Với cách này, ta thu được hai màu xanh sáng $$(84, -65, -12)$$ và hồng nhạt $$(86, 35, 7)$$. Khoảng cách ngắn nhất giữa 2 màu này với các màu có sẵn trên bản đồ và giữa chúng là $$22{,}7$$. Khoảng cách này lớn hơn khoảng cách ngắn nhất thu được khi áp dụng phương pháp từng bước CIE76–CIEDE2000 Voronoi. Do đó, phương pháp đơn hình cho ta kết quả tốt hơn khi xử lý vấn đề 2. Tuy nhiên, phương pháp đơn hình thường tốn nhiều thời gian (khi số màu $$m$$ tăng, phương pháp đơn hình cần rất nhiều thời gian). Vì vậy, phương pháp Voronoi với tốc độ nhanh hơn rất nhiều là một sự lựa chọn tốt.

### Kết luận

Ta có thể kết luận rằng phương pháp lược đồ Voronoi (hay cải tiến của nó bằng cách sử dụng đồng thời hai công thức khoảng cách CIE76 và CIEDE2000) để thêm lần lượt từng màu một cho kết quả chấp nhận được khi so sánh với các phương pháp tối ưu không trơn để tìm hai hay nhiều màu cùng một lúc. Điều này đúng cho bản đồ tàu điện ngầm của thủ đô Matx-cơ-va trong nghiên cứu này.

Một số phương pháp khác cũng rất khả thi. Ví dụ phương pháp *Monte-Carlo*. Ta chọn ngẫu nhiên các màu được đề xuất $$x_i$$ thuộc gam màu $$\Gamma$$ và màu mới được chọn hay một tập các màu mới được chọn là tập các màu có khoảng cách xa nhất với những màu cũ trên bản đồ. Chú ý rằng phương pháp Monte-Carlo đòi hỏi số lần chọn ngẫu nhiên phải đủ lớn để có được kết quả tốt.

Một ví dụ khác là phương pháp đạn đạo (*Ballistic method*) được mô tả như sau. Trước hết, ta giả sử mỗi màu cũ $$p_i$$ trong gam màu $$\Gamma$$ và tất cả các màu mới $$x_j$$ đang cần tìm đều mang một điện tích dương (do đó chúng sẽ đẩy nhau theo định luật Coulomb). Để tránh việc các màu mới bị đẩy ra ngoài gam màu $$\Gamma$$, ta tích một điện tích dương khá nhỏ cho điểm màu $$p_i$$ gần nhất với $$x_j$$ với mọi giá trị của $$j$$ (điểm $$p_i$$ ở biên của gam màu sẽ đẩy $$x_j$$ vào trong gam màu và không cho nó vượt ra ngoài $$\Gamma$$). Bắt đầu với một điểm ở một vị trí ngẫu nhiên ban đầu $$x_j(0)$$ thuộc $$\Gamma$$, vị trí của điểm màu thay đổi theo thời gian $$t$$ đến các vị trí $$\{x_j(t)\}$$ bên trong gam màu $$\Gamma$$ do lực đẩy của các điểm mang điện tích dương khác. Giả thiết rằng $$\Gamma$$ được đổ đầy bởi một chất nhớt có khả năng làm chậm sự di chuyển của các điểm. Do đó, sớm hay muộn thì điểm ban đầu của ta cũng phải dừng lại. Người ta chỉ ra rằng vị trí điểm ban đầu của ta dừng lại gần với một giá trị cực tiểu địa phương (xem [1] để hiểu hơn chi tiết của hai phương pháp này).

Trên thực tế, việc tìm ra các màu mới không phải là đã hoàn thành công việc xây dựng một bản đồ tốt. Rõ ràng, việc đưa màu mới vào bản đồ như thế nào cũng cần tính tới. Chẳng hạn như việc chọn màu nào cho tuyến mới nào để ở tất cả các ga trung chuyển, màu sắc của các tuyến giao nhau phải khác biệt nhất.

### Tài liệu tham khảo

1. Griffioen, S. (2014). *Maximizing color difference in metro maps*.
2. Luo, M. R., Cui, G., and Rigg, B. (2001). *The development of the CIE 2000 colour-difference formula CIEDE2000*. Color Research and Application 26, 340–350.
3. Moscow Metro — Official Site: `http://engl.mosmetro.ru/`.
4. Munroe, Randall. *xkcd Color Survey Results*. `http://blog.xkcd.com/2010/05/03/color-survey-results/`.
5. Okabe, A., Boots, B., Sugihara, K., and Chiu, S. N. (2000). *Spatial Tessellations: Concepts and Applications of Voronoi Diagrams*. John Wiley and Sons, Chichester, etc.
6. Robertson, A. R. (1990). *Historical Development of CIE Recommended Color Difference Equations*. Color Research and Application 15, 167–170.
7. Rockafellar, T. (1994). *Nonsmooth Optimization*. Mathematical Programming: State of the Art, 248–258.
8. Ros Business Consulting.

[^1]: *Coloring New Lines: Maximizing Color Difference in Metro Maps*, The Mathematical Intelligencer, January 31, 2018.
