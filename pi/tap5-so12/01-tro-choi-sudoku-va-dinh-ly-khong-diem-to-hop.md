---
layout: pi_article
issue_slug: "tap5-so12"
volume: 5
issue: "12"
year: 2021
slug: "tro-choi-sudoku-va-dinh-ly-khong-diem-to-hop"
section: "Đường vào Toán học"
title: "Trò chơi Sudoku và Định lý không điểm tổ hợp"
author: "Đỗ Việt Cường"
pages: "2–7"
lang: vi
permalink: /pi/tap5-so12/tro-choi-sudoku-va-dinh-ly-khong-diem-to-hop/
---

*Đỗ Việt Cường (Trường Đại học Khoa học Tự nhiên, Đại học Quốc gia Hà Nội)*

## 1. Trò chơi Sudoku

Sudoku là một trò chơi logic rất thú vị. Chúng ta có một bảng vuông $$9 \times 9$$ được chia thành $$9$$ bảng vuông $$3 \times 3$$ nhỏ (được gọi là các *khối*); một số ô đã được điền trước các số thuộc tập $$[9] := \{1, 2, \dots, 9\}$$. Mục tiêu của chúng ta là phải điền hết các ô trống còn lại với các số thuộc tập $$[9]$$ tuân theo các quy luật:

1. Các số trên cùng một hàng phải khác nhau;
2. Các số trên cùng một cột phải khác nhau;
3. Các số trên cùng một khối phải khác nhau.

Nếu ta có thể thực hiện việc điền các số thỏa mãn các luật trên thì ta nói bảng Sudoku cho trước đó có lời giải. Ta sẽ gọi một bảng Sudoku đã được điền trước một vài ô là *bảng có điều kiện* (hoặc *bảng có ràng buộc*).

![Bảng Sudoku 9×9 và cấu trúc hàng, cột, khối 3×3](/public/pi/tap5-so12/figures/hinh-01-sudoku-grid.svg)

Trong bài viết này chúng ta sẽ dùng các công cụ toán học để đưa ra một tiêu chuẩn cần và đủ cho một bảng Sudoku có điều kiện cho trước là giải được (tương đương với việc đưa ra một tiêu chuẩn cần và đủ cho một bảng Sudoku có điều kiện cho trước là không có lời giải). Nói một cách chính xác hơn, ta sẽ dùng lý thuyết đồ thị để mô hình hóa điều kiện giải được của một bảng Sudoku có điều kiện và sau đó dùng Định lý không điểm tổ hợp để giải bài toán đã được mô hình hóa đó. Bài báo tổng hợp và trình bày lại các kết quả đã biết trong các tài liệu [1, 2, 3].

## 2. Bài toán tô màu đồ thị

Một *đồ thị* (đơn, hữu hạn) là một cặp $$G = (V, E)$$, trong đó $$V$$ là một tập hợp (hữu hạn) mà các phần tử của nó được gọi là *đỉnh* và $$E$$ là một tập con của tập hợp chứa tất cả các cặp đỉnh phân biệt (không tính thứ tự) của $$G$$. Các phần tử của $$E$$ được gọi là *cạnh* của đồ thị. Để thuận tiện chúng ta sẽ đánh số các đỉnh của đồ thị bằng các số $$1, 2, \dots, n$$, hay nói cách khác ta đồng nhất $$V$$ với tập hợp $$[n] := \{1, 2, \dots, n\}$$.

Chúng ta sẽ gán cho mỗi đỉnh $$i$$ của đồ thị một *nhãn* (hay một *biến*) $$x_i$$. Giá trị của $$x_i$$ có thể là một số, một màu hoặc là một thông tin nào đó mà chúng ta quan tâm. Ta định nghĩa *đa thức của đồ thị* $$G$$ như sau:

$$g_G(x_1, \dots, x_n) = \prod_{i < j,\ \{i, j\} \in E} (x_i - x_j).$$

Một *phép tô màu* của đồ thị $$G = (V, E)$$ là một ánh xạ $$c : V \to C$$, trong đó $$C$$ là tập hợp các màu mà chúng ta dùng để tô. Một phép tô màu của đồ thị $$G = (V, E)$$ được gọi là *thực sự* nếu hai đỉnh được nối với nhau không được tô bởi chung một màu, hay $$c(i) \neq c(j)$$ khi mà $$\{i, j\} \in E$$. Ta nói rằng một đồ thị $$G$$ là *tô được bởi $$k$$ màu* nếu có một cách tô màu thực sự cho $$G$$ mà dùng không quá $$k$$ màu.

Ta định nghĩa *đồ thị Sudoku* $$S$$ (đồ thị dùng để giải bài toán Sudoku) như sau:

- Mỗi một ô trong bảng $$9 \times 9$$, ta cho tương ứng với một đỉnh trên đồ thị;
- Hai đỉnh của đồ thị được nối với nhau bởi một cạnh nếu hai ô tương ứng của chúng nằm trên cùng một hàng, hoặc trên cùng một cột, hoặc trên cùng một khối của bảng $$9 \times 9$$.

Bằng cách này chúng ta nhận được một đồ thị có $$81$$ đỉnh, và mỗi hàng, mỗi cột, mỗi khối của bảng Sudoku được đại diện bởi một đồ thị con đầy đủ (một đồ thị được gọi là đầy đủ nếu hai đỉnh bất kỳ của nó đều được nối với nhau bởi một cạnh) có $$9$$ đỉnh. Ta có thể dễ dàng thấy được đồ thị này có tất cả $$27$$ đồ thị con đầy đủ (tương ứng với $$9$$ hàng, $$9$$ cột và $$9$$ khối của bảng Sudoku). Ta sẽ đặt tên cho các đồ thị con đầy đủ $$9$$ đỉnh của đồ thị Sudoku là $$H_i$$ với $$i \in [27]$$.

Một bảng Sudoku có điều kiện cho trước sẽ tương ứng với một cách tô màu một phần (sử dụng các màu trong tập $$[9]$$) của $$S$$: ô được điền trước một số $$k \in [9]$$ sẽ tương ứng với phép gán màu $$k$$ cho đỉnh tương ứng với ô đó trên đồ thị $$S$$. Giả sử ta ký hiệu $$S_R$$ là đồ thị nhận được từ $$S$$ bằng cách tô màu một phần theo ràng buộc $$R$$ của bảng Sudoku cho trước. Khi đó bảng Sudoku với ràng buộc $$R$$ có lời giải khi và chỉ khi $$S_R$$ là đồ thị tô được bởi $$9$$ màu.

Để đưa ra một tiêu chuẩn kiểm tra xem khi nào thì một bảng Sudoku với ràng buộc $$R$$ sẽ có lời giải, ứng với mỗi đồ thị $$S_R$$ ta sẽ gán cho nó một đa thức mà tính chất tô được bởi $$9$$ màu của $$S_R$$ sẽ được kiểm soát bởi tính chất của đa thức đó. Cụ thể như sau:

- Với mỗi đỉnh $$i$$ trong đồ thị $$S$$ ta gán cho một biến $$x_i$$.
- Với mỗi $$i \in [27]$$, ta đặt $$g_i$$ là đa thức của đồ thị con đầy đủ $$9$$ đỉnh $$H_i$$.
- Để kiểm soát các điều kiện ràng buộc của đồ thị, ứng với mỗi đồ thị con đầy đủ $$H_i$$ ta liên kết với một đa thức $$f_i$$ được định nghĩa như sau. Với mỗi $$i \in [27]$$, nếu tất cả các đỉnh của đồ thị $$H_i$$ chưa được tô màu trước bởi điều kiện ràng buộc $$R$$ thì ta cho $$f_i = g_i$$. Nếu trong đồ thị $$H_i$$ có các đỉnh $$v_1, \dots, v_r$$ đã được tô bởi các màu (tương ứng) $$k_1, \dots, k_r \in [9]$$ và các đỉnh khác vẫn chưa được tô màu (bởi điều kiện ràng buộc $$R$$), thì đa thức $$f_i$$ là đa thức nhận được từ đa thức $$g_i$$ bằng cách thay giá trị $$e^{\frac{2\pi i (k_j - 1)}{9}}$$ vào biến $$x_{v_j}$$ (với $$j = 1, \dots, r$$). Lý do ta chọn giá trị $$e^{\frac{2\pi i (k_j - 1)}{9}}$$ vì ta sẽ đồng nhất $$9$$ màu thuộc tập $$[9]$$ với $$9$$ màu thuộc tập các căn bậc $$9$$ của $$1$$ qua song ánh $$k \mapsto e^{\frac{2\pi i (k - 1)}{9}}$$; điều này giúp cho việc chọn đa thức trong chứng minh của Định lý 3.3 ở dưới trở nên đơn giản hơn rất nhiều.
- Đa thức ta gán cho đồ thị $$S_R$$ là đa thức:

$$F_R = \prod_{i=1}^{27} f_i.$$

## 3. Định lý không điểm tổ hợp

Ta ký hiệu $$\mathbb{C}[x_1, \dots, x_n]$$ là tập hợp các đa thức $$n$$ biến với hệ số là các số phức. Với mỗi đa thức $$0 \neq f \in \mathbb{C}[x_1, \dots, x_n]$$, ta định nghĩa *bậc* của $$f$$ là số lớn nhất trong các bậc của các đơn thức có hệ số khác $$0$$ xuất hiện trong $$f$$, trong đó bậc của đơn thức $$x_1^{k_1} \cdots x_n^{k_n}$$ là $$\sum_{i=1}^n k_i$$, và quy ước rằng bậc của đa thức $$0$$ là $$-\infty$$. Ký hiệu bậc của đa thức $$f$$ là $$\deg(f)$$. Ta cũng có thể xem $$f$$ như một đa thức một biến với từng biến $$x_i$$ và hệ số lấy trên tập các đa thức $$n - 1$$ biến còn lại; khi đó ta ký hiệu $$\deg_{x_i}(f)$$ cho bậc của đa thức $$f$$ theo biến $$x_i$$.

Định lý không điểm tổ hợp được phát biểu và chứng minh bởi Noga Alon năm 1999 là định lý sau đây:

**Định lý 3.1 (Định lý không điểm tổ hợp).** *Cho $$f = f(x_1, \dots, x_n) \in \mathbb{C}[x_1, \dots, x_n]$$ là một đa thức $$n$$ biến với hệ số phức. Cho $$S_1, \dots, S_n$$ là các tập con khác rỗng có hữu hạn phần tử của $$\mathbb{C}$$ và định nghĩa $$g_i(x_i) = \prod_{s \in S_i} (x_i - s)$$ với mọi $$i \in [n]$$ (chú ý rằng $$g_i$$ là đa thức một biến với biến là $$x_i$$, nhưng ta cũng có thể coi nó là một đa thức $$n$$ biến trong đó hệ số liên quan đến các đơn thức có xuất hiện biến $$x_j \neq x_i$$ thì đều bằng $$0$$). Khi đó nếu $$f(s_1, \dots, s_n) = 0$$ với mọi $$(s_1, \dots, s_n) \in S_1 \times \dots \times S_n$$ (hay nói cách khác, $$f$$ triệt tiêu trên tập hợp tất cả các nghiệm chung của các đa thức $$g_1, \dots, g_n$$ khi xem các đa thức này là đa thức $$n$$ biến $$(x_1, \dots, x_n)$$) thì luôn tồn tại các đa thức $$h_1, \dots, h_n \in \mathbb{C}[x_1, \dots, x_n]$$ sao cho*

$$f = \sum_{i=1}^n h_i g_i.$$

Để chứng minh định lý này, chúng ta cần chứng minh bổ đề sau, có thể coi như một mở rộng của định lý Bézout cho đa thức nhiều biến.

**Bổ đề 3.2.** *Cho $$f \in \mathbb{C}[x_1, \dots, x_n]$$ là một đa thức $$n$$ biến thỏa mãn $$\deg_{x_i}(f) \le t_i$$ với mọi $$i \in [n]$$. Với mỗi $$i \in [n]$$, ta xét các tập con $$S_i \subset \mathbb{C}$$ có $$\lvert S_i \rvert = t_i + 1$$ phần tử phân biệt. Khi đó nếu $$f(s_1, \dots, s_n) = 0$$ với mọi $$(s_1, \dots, s_n) \in S_1 \times \dots \times S_n$$ thì $$f$$ là đa thức $$0$$.*

*Chứng minh.* Ta chứng minh bằng quy nạp theo số biến $$n$$.

Trường hợp $$n = 1$$ chính là định lý Bézout. Giả sử $$x = a$$ là một nghiệm của đa thức $$f' \in \mathbb{C}[x]$$. Áp dụng phép chia Euclid cho cặp đa thức $$f'$$ và $$x - a$$ ta được $$f'(x) = (x - a)g'(x) + r(x)$$ với $$\deg(r) < \deg(x - a) = 1$$, nên $$r(x)$$ là hằng số. Thay $$x = a$$ thu được $$r(a) = 0$$, vậy $$f'(x) = (x - a)g'(x)$$. Nếu đa thức $$f \in \mathbb{C}[x]$$ có $$\deg(f) \le t$$ và có $$t + 1$$ nghiệm phân biệt $$a_1, \dots, a_{t+1}$$, áp dụng khẳng định trên nhiều lần ta tìm được $$g(x)$$ sao cho

$$f(x) = (x - a_1)\cdots(x - a_{t+1})g(x).$$

Nếu $$g(x)$$ không phải là đa thức $$0$$ thì vế phải có bậc ít nhất là $$t + 1$$ (mâu thuẫn với $$\deg(f) \le t$$). Do đó $$g(x) = 0$$, kéo theo $$f = 0$$.

Giả sử khẳng định đúng đến $$n - 1$$ với $$n \ge 2$$. Ta viết lại đa thức $$f$$ như sau:

$$f(x_1, \dots, x_n) = \sum_{j=0}^{t_n} f_j(x_1, \dots, x_{n-1}) x_n^j,$$

trong đó mỗi $$f_j$$ là một đa thức $$n - 1$$ biến $$x_1, \dots, x_{n-1}$$ và $$\deg_{x_i}(f_j) \le t_i$$ với $$i \in [n - 1]$$ và $$j \in \{0, 1, \dots, t_n\}$$. Với mỗi $$(s_1, \dots, s_{n-1}) \in S_1 \times \dots \times S_{n-1}$$ cố định thì đa thức một biến $$x_n$$ là $$f(s_1, \dots, s_{n-1}, x_n)$$ có bậc $$\le \deg_{x_n}(f) \le t_n$$ nhưng lại có $$t_n + 1$$ nghiệm phân biệt. Theo định lý Bézout, đa thức này là đa thức $$0$$, dẫn đến $$f_j(s_1, \dots, s_{n-1}) = 0$$ với mọi $$j = 0, \dots, t_n$$ và mọi $$(s_1, \dots, s_{n-1}) \in S_1 \times \dots \times S_{n-1}$$. Áp dụng giả thiết quy nạp với $$n - 1$$ biến cho các đa thức $$f_j$$, ta được $$f_j = 0$$ với mọi $$j = 0, \dots, t_n$$, suy ra $$f = 0$$. $$\blacksquare$$

*Chứng minh Định lý không điểm tổ hợp.* Đặt $$t_i = \lvert S_i \rvert - 1$$ với mỗi $$i \in [n]$$. Mỗi đa thức $$g_i$$ đều có thể viết lại dưới dạng:

$$g_i(x_i) = \prod_{s \in S_i} (x_i - s) = x_i^{t_i+1} - \sum_{j=0}^{t_i} g_{ij} x_i^j.$$

Do đó nếu $$x_i = s_i \in S_i$$ thì ta có quan hệ:

$$x_i^{t_i+1} = \sum_{j=0}^{t_i} g_{ij} x_i^j.$$

Bây giờ ta xây dựng đa thức $$\bar{f}$$ từ đa thức $$f$$ bằng cách: với mọi $$i \in [n]$$, ta sử dụng quan hệ trên để thay (một cách lặp đi lặp lại) những hạng tử có dạng $$x_i^{d_i}$$ với $$d_i > t_i$$ bởi các hạng tử có số mũ đối với biến $$x_i$$ nhỏ hơn. Mỗi phần tử bị loại bỏ đều là bội của $$g_i(x_i)$$, nên đa thức $$\bar{f}$$ nhận được từ $$f$$ bằng cách trừ đi các hạng tử có dạng $$h_i g_i$$ với mỗi $$i \in [n]$$, tức là:

$$\bar{f} = f - \sum_{i=1}^n h_i g_i.$$

Do đẳng thức thay thế đúng với mọi $$x_i = s_i \in S_i$$ nên $$\bar{f}(s_1, \dots, s_n) = f(s_1, \dots, s_n) = 0$$ với mọi $$(s_1, \dots, s_n) \in S_1 \times \dots \times S_n$$. Hơn nữa, từ cách xây dựng của $$\bar{f}$$, ta có $$\deg_{x_i}(\bar{f}) \le t_i$$ với mọi $$i \in [n]$$. Sử dụng Bổ đề 3.2 cho đa thức $$\bar{f}$$, ta được $$\bar{f}$$ là đa thức $$0$$. Vậy:

$$f = \sum_{i=1}^n h_i g_i. \quad \blacksquare$$

Bây giờ chúng ta có đủ công cụ để kiểm tra xem khi nào một bảng Sudoku cho trước có lời giải.

**Định lý 3.3 (Điều kiện cần và đủ để bảng Sudoku không có lời giải).** *Đồ thị $$S_R$$ không tô được bởi $$9$$ màu khi và chỉ khi đa thức $$F_R$$ có thể viết được dưới dạng:*

$$F_R = \sum_{i=1}^{81} h_i (x_i^9 - 1),$$

*trong đó $$h_i$$ là các đa thức trong $$\mathbb{C}[x_1, \dots, x_{81}]$$ nào đó.*

*Chứng minh.* Đầu tiên, giả sử rằng đồ thị $$S_R$$ không thể tô được bởi $$9$$ màu. Khi đó bất kỳ cách tô với $$9$$ màu (thuộc tập các căn bậc $$9$$ của đơn vị) cũng sẽ phải có hai đỉnh trùng màu được nối với nhau. Mỗi cách tô màu cho ta một giá trị của đa thức $$f_i$$ bằng cách gán giá trị màu của đỉnh cho biến tương ứng với đỉnh đó, nên một cách tô màu có $$2$$ đỉnh cùng màu được nối với nhau sẽ kéo theo giá trị của đa thức $$f_i$$ cho bởi cách tô màu đó bằng $$0$$ với một vài $$i \in [27]$$. Do đó $$F_R = 0$$ với mọi cách tô $$9$$ màu. Đặt $$A$$ là tập các căn bậc $$9$$ của $$1$$ và lấy $$S_1 = \dots = S_{81} = A$$. Ta định nghĩa $$g_i(x_i) = \prod_{s \in A} (x_i - s) = x_i^9 - 1$$ với mọi $$i \in [81]$$. Khi đó $$F_R$$ triệt tiêu trên tất cả các nghiệm chung của các đa thức $$g_i$$. Theo Định lý không điểm tổ hợp (Định lý 3.1), ta luôn tìm được các đa thức $$h_i$$ sao cho

$$F_R = \sum_{i=1}^{81} h_i (x_i^9 - 1).$$

Ngược lại, giả sử $$F_R$$ có dạng trên. Khi đó $$F_R$$ phải triệt tiêu trên tất cả các cách gán giá trị của tập căn bậc $$9$$ của $$1$$ cho biến $$x_i$$ với $$i \in [81]$$. Do đó, mọi cách tô $$S_R$$ bởi $$9$$ màu đều có một cạnh mà hai đỉnh của nó cùng màu, nói cách khác $$S_R$$ không tô được bởi $$9$$ màu. $$\blacksquare$$

*Chú ý:* Để kiểm tra xem đa thức $$F_R$$ có thể viết được dưới dạng như trong Định lý 3.3 hay không, ta xây dựng hàm $$\bar{F}_R$$ từ $$F_R$$ giống như trong chứng minh Định lý không điểm tổ hợp bằng cách thay lặp đi lặp lại các phần tử có dạng $$x_i^9$$ bởi $$1$$. Nếu đa thức $$\bar{F}_R$$ nhận được là đa thức $$0$$ thì $$F_R$$ có dạng như trong định lý và bảng Sudoku không giải được. Nếu đa thức $$\bar{F}_R$$ không phải là đa thức $$0$$ thì bảng Sudoku của chúng ta giải được.

## 4. Một vài thông tin bổ sung

Bảng Sudoku đầu tiên được đăng trên tạp chí *Dell Pencil Puzzles and Word Games* vào tháng 5 năm 1979 với tên gọi *"Number Place"*. Trò chơi thực sự phổ biến từ năm 1984 khi được xuất bản bởi công ty Nikoli của Nhật Bản dưới cái tên *"Sudoku"* (nghĩa là *"con số độc nhất"*). Wayne Gould, một thẩm phán về hưu, sau chuyến du lịch tới Nhật năm 1997 đã dành $$6$$ năm để viết phần mềm tự động tạo ra các bảng Sudoku giải được, góp phần đưa Sudoku trở thành trò chơi phổ biến toàn cầu.

Sudoku không chỉ là một trò chơi giải trí logic mà còn đặt ra nhiều bài toán thú vị cho các nhà toán học:

- **Số bảng Sudoku đầy đủ:** Dưới sự trợ giúp của máy tính, người ta xác định được có đúng $$6\,670\,903\,752\,021\,072\,936\,960$$ bảng Sudoku đầy đủ $$9 \times 9$$ hợp lệ. Tuy nhiên, việc xác định xem có thể có bao nhiêu bảng Sudoku có điều kiện giải được duy nhất vẫn còn là một câu hỏi mở.
- **Số ô cho trước ít nhất (Minimum number of clues):** Cần điền trước ít nhất bao nhiêu ô của bảng $$9 \times 9$$ để bảng Sudoku nhận được có lời giải duy nhất? Các nhà toán học dự đoán con số này là $$17$$. Giáo sư Gordon Royle (Đại học Western Australia) đã thu thập một danh sách gồm khoảng $$49\,151$$ bảng Sudoku chỉ với $$17$$ ô cho trước giải được duy nhất [7]. Năm 2012, Gary McGuire và các đồng nghiệp đã thực hiện một tính toán lớn trên máy tính [6] để kiểm tra toàn bộ các bảng với $$16$$ ô cho trước và không tìm thấy bảng nào có lời giải duy nhất. Một chứng minh thuần túy lý thuyết (human-readable) cho kết quả này hiện vẫn chưa có. Trong tiền ấn phẩm của Forrow và Schmitt [4], các tác giả đã dùng Định lý không điểm tổ hợp dạng tổng quát để giải bài toán tương tự cho bảng $$4 \times 4$$ (gọi là Shidoku).
- **Số ô cho trước nhiều nhất mà vẫn có nhiều hơn 1 lời giải:** Khác với bài toán tìm số ô ít nhất, bài toán tìm số lớn nhất các ô cho trước sao cho bảng Sudoku nhận được có nhiều hơn $$1$$ cách giải lại khá dễ, với đáp án là $$77$$.

## Tài liệu tham khảo

1. Yulia Alexandr, *Combinatorial Nullstellensatz: various proofs, extensions and applications*, Thesis, Wesleyan University, 2019.
2. Noga Alon, *Combinatorial Nullstellensatz*, Combinatorics, Probability and Computing, (8): 7–29, 1999.
3. Jean-Paul Delahaye, *The science behind Sudoku*, Scientific American, June 2006.
4. Aden Forrow, John R. Schmitt, *Approaching the minimum number of clues Sudoku problem via the polynomial method*.
5. Vũ Thế Khôi, *Định lý không điểm tổ hợp và ứng dụng*, Tạp chí Pi, số 1 năm 2017.
6. Gary McGuire, Bastian Tugemann, Gilles Civario, *There is no 16-clue Sudoku: solving the Sudoku Minimum Number of Clues problem*, arXiv:1201.0749v2.
7. Gordon Royle, *Minimum Sudoku*, University of Western Australia.
