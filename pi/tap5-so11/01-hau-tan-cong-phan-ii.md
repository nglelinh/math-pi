---
layout: pi_article
issue_slug: "tap5-so11"
section: "Đường vào Toán học"
title: "Hậu, tấn công (Phần II)"
author: "T. M. Brown (Người dịch: Đinh Thị Diệu Linh)"
pages: "2-7"
lang: vi
permalink: /pi/tap5-so11/hau-tan-cong-phan-ii/
---

**T. M. Brown**[^1]  
*(Người dịch: Đinh Thị Diệu Linh)*

## Ma trận luân hoàn

Mặc dù các nhà nghiên cứu đã tìm ra các lời giải $$n$$–hậu sử dụng các kỹ thuật khác nhau, họ thường chỉ tìm thấy một lời giải cho mỗi lớp đồng dư (xem ví dụ của Pauls [27, 28], Hoffman, Loessi và Moore [17], và Falkowski và Schimitz [13]). Tuy nhiên, một số phương pháp tạo ra các tập lời giải tổng quát. Với $$n$$ nguyên tố, Sforza [35] đưa ra một tập gồm $$n(n-3)$$ các lời giải, mặc dù ông lưu ý rằng nó chưa thực sự chứa đủ tất cả lời giải. Gần đây, Erbas, Tanik và Aliyazicioglu [12] đã sử dụng các đồng dư tuyến tính để tạo ra nhiều lời giải cho mỗi lớp đồng dư khác không theo modulo $$6$$. Một phương pháp khác được sử dụng bởi Erbas và Tanik [11] là tạo ra nhiều lời giải sử dụng các ma trận luân hoàn mà ta sẽ bàn luận rõ hơn sau đây.

Sử dụng cách này, Erbas và Tanik nhóm các lời giải theo các lớp tương đương modulo $$6$$ của chiều dài bàn cờ và mô tả các lời giải dưới dạng hai ma trận chồng lên nhau. Với tất cả các bàn cờ có chiều dài $$n$$ chẵn, hàng đầu tiên của ma trận bên trên được đánh số với các giá trị $$1, 2, \ldots, n$$, và các hàng còn lại được đánh số bằng cách hoán vị vòng quanh hàng này dịch về bên phải $$2$$ vị trí, tạo ra một ma trận $$\frac{n}{2} \times n$$ sao cho mỗi hàng được đánh số khác nhau. Ma trận bên dưới có thể được đánh số theo nhiều cách tùy theo lớp tương đương và một tham số $$d$$, nhưng hàng trên cùng của nó phải được đánh số với một hoán vị vòng quanh nào đó của $$1, 2, \ldots, n$$. Sau khi hàng đầu tiên được chọn, nó lại được hoán vị vòng quanh dịch đi $$2$$ vị trí để đánh số $$\frac{n}{2} - 1$$ hàng còn lại. Hai ma trận được đặt chồng lên nhau để tạo thành một ma trận $$n \times n$$. Một tập $$S \subset \{1, \ldots, n\}$$ nào đó được tính ra, và một lời giải $$n$$–hậu có thể thu được với mỗi $$s \in S$$ bằng cách đặt một quân hậu lên một ô vuông được đánh số $$s$$. Ví dụ, với $$n$$ là bội của $$6$$, hàng đầu tiên được đánh số với $$2, 3, \ldots, n, 1$$ và sau đó được hoán vị vòng quanh. Lời giải $$n$$–hậu trong trường hợp này có thể nhận được bằng cách đặt một quân hậu lên mỗi ô số $$2$$ của ma trận, như Hình 5. Các lời giải đối với bàn cờ có chiều dài lẻ được tìm thấy bằng cách mở rộng các lời giải cho $$n$$ chẵn dưới một số điều kiện nhất định.

Mỗi ma trận trong số hai ma trận cỡ $$\frac{n}{2} \times n$$ tạo thành bàn cờ trong Hình 5 là ma trận $$2$$–luân hoàn, vì được dịch đi $$2$$ vị trí. Tổng quát hơn, một ma trận $$d$$–luân hoàn có mỗi hàng nhận được từ hàng phía trên nó bằng cách hoán vị vòng quanh $$d$$ vị trí về bên phải. Giống như bài toán $$n$$–hậu, ma trận luân hoàn có một lịch sử lâu đời trong toán học. Ví dụ, từ những năm 1500, các nhà mật mã học đã sử dụng ma trận $$1$$–luân hoàn cỡ $$26 \times 26$$ để thực hiện cái mà ngày nay gọi là mật mã Vigenère [18], một phương pháp mã hóa các thông điệp bằng chữ cái. Các ma trận luân hoàn vẫn được sử dụng trong mật mã hiện đại, lý thuyết số và xử lý tín hiệu kỹ thuật số và các ngành khác. (Xem Gupta và Ray [16], Bueno [6], và Manjunath và Anand [23] để biết các ví dụ gần đây về các ứng dụng đó.)

![Hình 5](/public/pi/tap5-so11/figures/fig01-hinh5-12-hau.svg)

*Hình 5. Một lời giải $$12$$–hậu đầu tiên được đưa ra bởi Scheid [33], và sau đó bởi Hoffman, Loessi, và Moore [17], Erbas và Tanik [11], và Erbas, Tanik và Aliyazicioglu [12].*

Mỗi ma trận luân hoàn là một ví dụ về cái gọi là hình chữ nhật Latinh, tức là hình chữ nhật cỡ $$m \times n$$ có các ô vuông được gắn nhãn với các giá trị từ tập hợp $$\{1, \ldots, n\}$$ sao cho không có giá trị nào lặp lại trong bất kỳ hàng hoặc cột nào. Hình vuông Latinh cũng có thể xuất hiện trong nhiều ngữ cảnh ngoài các bài toán về bàn cờ. Chúng ta thấy các hình vuông hoặc hình chữ nhật Latinh trong các trò chơi khác, chẳng hạn như trò chơi phổ biến sudoku và chúng có thể được tìm thấy trong thiết kế thống kê và mã sửa lỗi. (Xem chẳng hạn Namba và Lombardi [24] và Ai et al. [1].)

Trước khi ta bắt đầu tìm các lời giải $$n$$–hậu sử dụng các ma trận luân hoàn, ta sẽ xét một sự kiện lịch sử thú vị. Ta đã biết rằng nhiều tập lời giải được nhóm theo lớp đồng dư, và thường là đồng dư theo modulo của một bội của sáu. Các trường hợp bàn cờ có độ dài đồng dư với $$0$$ modulo $$6$$ đều đặc biệt thú vị, mặc dù đã có khá nhiều lời giải tổng quát được tìm ra, khi hạn chế xuống trường hợp $$n \equiv 0 \pmod{6}$$, tất cả các lời giải này đều tương đương, sai khác một số phép phản xạ và phép quay. Ví dụ, xét một lời giải cho $$n = 12$$ bởi Erbas và Tanik [11] được biểu diễn trong Hình 5. Lời giải này nhận được, qua phép phản xạ, từ lời giải ban đầu của Pauls và được công bố lần đầu bởi Scheid [33] vào năm 1960, và sau đó bởi Hoffman, Loessi và Moore [17], và tiếp theo bởi Erbas, Tanik và Aliyazicioglu [12]. Các tác giả đưa ra các lời giải khác nhau cho $$n$$ bất kỳ, nhưng khi $$n$$ chia hết cho $$6$$, các lời giải này đều trùng nhau. Ta cũng lưu ý rằng đây là trường hợp duy nhất mà phương pháp đồng dư tuyến tính của Erbas, Tanik và Aliyazicioglu không thể tạo ra nhiều lời giải. Điều kỳ lạ hơn là mặc dù đã có rất nhiều bài báo được xuất bản trong hơn 150 năm kể từ lời giải tổng quát của Nauck, không có lời giải mới nào được công bố cho đến bài viết năm 2014 của tác giả được đăng [4]. Mục tiêu của chúng tôi trong bài báo đó là tìm thêm các lời giải tổng quát trong trường hợp này.

Bên cạnh đó, lời giải của Erbas và Tanik cũng có một khía cạnh thú vị khác. Lời giải tổng quát của họ không những cung cấp một tập vô hạn các lời giải cho mỗi lớp đồng dư modulo $$n$$, mà kích thước của các tập lời giải này cũng tăng khi $$n$$ tăng. Các tập tăng gồm các lời giải được đưa ra cho các giá trị của $$n$$ đồng dư với $$1, 2, 3, 4, 5$$ modulo $$6$$, nhưng chỉ có duy nhất một lời giải cổ điển được đưa ra khi $$n$$ là bội của $$6$$. Khi kích thước của bàn cờ đồng dư với $$2$$ hoặc $$4$$ modulo $$6$$, Erbas và Tanik đi sâu hơn. Họ mô tả một dãy tăng các lời giải $$2$$–luân hoàn sao cho vị trí của quân hậu đầu tiên trong hàng trên cùng chạy trong tập các số nguyên với một số điều kiện ràng buộc nhất định. Vì phương pháp này không áp dụng được với trường hợp $$n \equiv 0 \pmod{6}$$, ta mong muốn tìm các lời giải trong trường hợp này sử dụng cách thức tiếp cận $$2$$–luân hoàn sửa đổi để dịch chuyển các $$2$$–luân hoàn xuống từ hàng đầu tiên của ma trận.

## Ma trận luân hoàn dịch chuyển

Ta bắt đầu với việc dịch chuyển lời giải tổng quát $$2$$–luân hoàn được đưa ra bởi nhiều tác giả trong trường hợp $$n \equiv 0 \pmod{6}$$ xuống phía dưới. Với một số nguyên $$k \ge 0$$, ta dịch chuyển lời giải này xuống $$k$$ hàng, giữ nguyên các quân hậu ở các cột và xóa các hàng nằm ở dưới hàng thứ $$n$$ của ma trận. Sau đó, ta loại bỏ các quân hậu ở hàng thứ $$n - 1$$ và $$n$$. Hình 6 biểu diễn kết quả cho phương pháp này với $$k = 3$$ và $$n = 18$$.

![Hình 6](/public/pi/tap5-so11/figures/fig02-hinh6-3-dich-chuyen.svg)

*Hình 6. Các quân hậu cần thiết trong một lời giải $$3$$–dịch chuyển với $$18$$ hậu.*

Nếu ta có thể xếp quân hậu một cách hợp lý vào các hàng trống, ta gọi một lời giải như vậy là lời giải $$2$$–luân hoàn $$k$$–dịch chuyển. Ví dụ, lời giải của Erbas và Tanik trong trường hợp $$n \equiv 0 \pmod{6}$$ là lời giải $$2$$–luân hoàn $$0$$–dịch chuyển.

Vì có $$k + 2$$ hàng và cột còn trống để đặt $$k + 2$$ quân hậu còn lại, có vẻ như có nhiều lời giải $$2$$–luân hoàn $$k$$–dịch chuyển. Tuy nhiên, việc chọn các ô vuông để đặt các quân hậu ở $$k$$ hàng trên cùng bị giới hạn bởi giá trị của các đường chéo tổng $$D_+$$, tổng các tọa độ hàng và tọa độ cột của một ô vuông. Trên thực tế, giá trị này phải đồng dư với $$k - 2$$ modulo $$3$$. Để biết tại sao, ta xét cặp ma trận luân hoàn được miêu tả trong lời giải $$2$$–luân hoàn dịch chuyển. Trước tiên nhìn vào các cột, ma trận luân hoàn bên trên đặt các quân hậu vào mỗi cột được đánh số chẵn, trong khi ma trận luân hoàn bên dưới đặt các quân hậu vào $$\frac{n}{2} - k - 2$$ cột được đánh số lẻ ngoài cùng bên trái. Vì thế, các cột có thể chứa một quân hậu trên $$k + 2$$ hàng còn lại là các cột được đánh số bởi tập $$S = \{n - 2k - 3, n - 2k - 1, \ldots, n - 3, n - 1\}$$. Hơn nữa, ma trận luân hoàn bên trên bắt đầu với ô vuông $$(k + 1, 2)$$ có tổng $$D_+ = k + 3$$, đồng dư với $$k$$ modulo $$3$$. Một $$2$$–luân hoàn dịch chuyển sang $$2$$ ô vuông và xuống $$1$$ ô, vì thế đường chéo tổng tăng thêm $$3$$ theo mỗi bước di chuyển. Vậy mỗi quân hậu trong ma trận $$2$$–luân hoàn bên trên nằm trong một ô vuông có đường chéo tổng đồng dư với $$k$$ modulo $$3$$. Trên thực tế, các quân hậu này nằm trên tất cả các đường chéo tổng mà $$D_+ \equiv k \pmod{3}$$, từ $$k + 3$$ tới $$k + \frac{3n}{2}$$, và chúng tấn công tất cả các ô còn trống của đường chéo này nằm trên $$k$$ hàng đầu tiên và các cột trong $$S$$. Tương tự như vậy, ma trận $$2$$–luân hoàn bên dưới bắt đầu với $$\left(\frac{n}{2} + k + 1, 1\right)$$ gồm các ô vuông sao cho $$D_+ \equiv k + 2 \pmod{3}$$, hay đồng dư với $$k - 1$$ theo modulo $$3$$. Tổng cộng, $$\frac{n}{2} - k - 2$$ đường chéo tổng này chiếm một phần ba các đường chéo tổng có giá trị từ $$\frac{n}{2} + k + 2$$ đến $$2n - 2k - 7$$. Khoảng này chứa tất cả các giá trị có thể của các tổng $$D_+ \equiv k - 1 \pmod{3}$$ trên những ô vuông từ hàng $$1$$ đến $$k$$ và các cột trong tập $$S$$.

Tiếp theo, ta trình bày một số ví dụ về các lời giải $$2$$–luân hoàn $$k$$–dịch chuyển tổng quát trong trường hợp $$n \equiv 0 \pmod{6}$$.

### Các ví dụ

Ta đã nhìn thấy các lời giải $$0$$–luân hoàn bởi Erbas và Tanik, cùng với các tác giả khác:

$$0.\; \left\{ (i, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} \right\}$$

Ngoài ra, trong [4], tác giả mô tả lời giải $$2$$–luân hoàn $$1$$–dịch chuyển:

$$1.\; \{ (1, n - 5) \} \cup \left\{ (i + 1, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 1 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 3 \right\} \cup \{ (n - 1, n - 3) \} \cup \{ (n, n - 1) \} \quad \text{với } n \ge 12.$$

Ở đây, chúng ta trình bày thêm sáu lời giải $$2$$–luân hoàn $$k$$–dịch chuyển tổng quát với $$2 \le k \le 6$$:

$$2.\; \{ (1, n - 1) \} \cup \{ (2, n - 5) \} \cup \left\{ (i + 2, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 2 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 4 \right\} \cup \{ (n - 1, n - 7) \} \cup \{ (n, n - 3) \} \quad \text{với } n \ge 12.$$

$$3.\; \{ (1, n - 9) \} \cup \{ (2, n - 1) \} \cup \{ (3, n - 5) \} \cup \left\{ (i + 3, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 3 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 5 \right\} \cup \{ (n - 1, n - 7) \} \cup \{ (n, n - 3) \} \quad \text{với } n \ge 18.$$

$$4.\; \{ (1, n - 5) \} \cup \{ (2, n - 3) \} \cup \{ (3, n - 1) \} \cup \{ (4, n - 11) \} \cup \left\{ (i + 4, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 4 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 6 \right\} \cup \{ (n - 1, n - 9) \} \cup \{ (n, n - 7) \} \quad \text{với } n \ge 24.$$

$$5.\; \{ (1, n - 13) \} \cup \{ (2, n - 5) \} \cup \{ (3, n - 3) \} \cup \{ (4, n - 1) \} \cup \{ (5, n - 11) \} \cup \left\{ (i + 5, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 5 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 7 \right\} \cup \{ (n - 1, n - 7) \} \cup \{ (n, n - 9) \} \quad \text{với } n \ge 24.$$

$$6a.\; \{ (1, n - 9) \} \cup \{ (2, n - 13) \} \cup \{ (3, n - 5) \} \cup \{ (4, n - 3) \} \cup \{ (5, n - 1) \} \cup \{ (6, n - 11) \} \cup \left\{ (i + 6, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 6 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 8 \right\} \cup \{ (n - 1, n - 15) \} \cup \{ (n, n - 7) \} \quad \text{với } n \ge 24.$$

$$6b.\; \{ (1, n - 3) \} \cup \{ (2, n - 13) \} \cup \{ (3, n - 11) \} \cup \{ (4, n - 9) \} \cup \{ (5, n - 1) \} \cup \{ (6, n - 5) \} \cup \left\{ (i + 6, 2i) \;\middle|\; 1 \le i \le \frac{n}{2} \right\} \cup \left\{ \left(i + 6 + \frac{n}{2}, 2i - 1\right) \;\middle|\; 1 \le i \le \frac{n}{2} - 8 \right\} \cup \{ (n - 1, n - 15) \} \cup \{ (n, n - 7) \} \quad \text{với } n \ge 24.$$

Các lời giải trên được biểu diễn trong Hình 7.

![Hình 7](/public/pi/tap5-so11/figures/fig03-hinh7-cac-loi-giai.svg)

*Hình 7. Các lời giải luân hoàn $$2$$ ô dịch chuyển $$k$$ hàng tổng quát với $$2 \le k \le 6$$.*

Vì hậu có thể di chuyển ngang, dọc và chéo, để chứng minh đây là các lời giải tổng quát, ta cần kiểm tra bốn điều kiện. Cụ thể là, với $$i, j \in \{1, 2, \ldots, n\}$$ và $$i \neq j$$, nếu một quân hậu xuất hiện trên một ô vuông được đánh số là $$(x_i, y_i)$$, ta kiểm tra như sau:

*i.* Không có hai quân hậu nào nằm trên cùng một hàng: $$x_i \neq x_j$$.

*ii.* Không có hai quân hậu nào nằm trên cùng một cột: $$y_i \neq y_j$$.

*iii.* Không có hai quân hậu nào nằm trên cùng một đường chéo dương: $$x_i + y_i \neq x_j + y_j$$.

*iv.* Không có hai quân hậu nào nằm trên cùng một đường chéo âm: $$y_i - x_i \neq y_j - x_j$$.

Quá trình để kiểm tra liệu một nghiệm cụ thể có thể được tổng quát hóa sử dụng phép toán đồng dư và chứng minh bằng phản chứng. Để minh họa, ta kiểm tra nghiệm 2 là lời giải đúng trong trường hợp $$n$$–hậu. Qua kiểm tra, ta có thể thấy điều kiện *i* và *ii* thỏa mãn, nghĩa là không có tọa độ thứ nhất và thứ hai nào bị trùng. Để kiểm tra điều kiện *iii*, ta tính tổng các tọa độ để thu được các biểu thức

$$n,\; n - 3,$$

$$3i + 2 \quad \text{với } 1 \le i \le \frac{n}{2},$$

$$3i + 1 + \frac{n}{2} \quad \text{với } 1 \le i \le \frac{n}{2} - 4,$$

$$2n - 8,\; 2n - 3.$$

Xét các giá trị này theo modulo $$3$$. Vì $$n \equiv 0 \pmod{6}$$, vì thế các giá trị $$n$$, $$n - 3$$, và $$2n - 3$$ cũng đều đồng dư với $$0$$ modulo $$3$$. Ngoài ra, $$3i + 2$$ đồng dư với $$2$$ modulo $$3$$ với mọi $$i$$, và $$3i + 1 + \frac{n}{2}$$ và $$2n - 8$$ đồng dư với $$1$$ modulo $$3$$.

Để một cặp số nguyên bằng nhau, số dư của chúng khi cùng chia cho một số bất kỳ phải bằng nhau. Hiển nhiên là $$n$$, $$n - 3$$ và $$2n - 3$$ không bằng nhau, vì vậy ta chỉ việc kiểm tra liệu có $$i$$ để $$3i + 1 + \frac{n}{2}$$ bằng với $$2n - 8$$. Ta giả sử phản chứng rằng tồn tại $$i$$ như vậy. Khi đó

$$3i + 1 + \frac{n}{2} = 2n - 8 \Rightarrow 3i = \frac{3n}{2} - 9 \Rightarrow i = \frac{n}{2} - 3.$$

Tuy nhiên, lời giải 2 đòi hỏi là $$1 \le i \le \frac{n}{2} - 4$$, vô lý. Tương tự, ta kiểm tra điều kiện *iv* và lấy hiệu của các cặp tọa độ để có các biểu thức

$$n - 2,\; n - 7,$$

$$i - 2 \quad \text{với } 1 \le i \le \frac{n}{2},$$

$$i - 3 - \frac{n}{2} \quad \text{với } 1 \le i \le \frac{n}{2} - 4,$$

$$-6,\; -3.$$

Với $$n$$ cố định, các giá trị hằng đều khác nhau. Biểu thức $$i - 2$$ có giá trị nguyên từ $$-1$$ đến $$\frac{n}{2} - 2$$, vì thế nó không thể bằng $$-3$$ hoặc $$-6$$, và vì $$n \ge 12$$, nó cũng không thể bằng $$n - 2$$ hay $$n - 7$$. Biểu thức $$i - 3 - \frac{n}{2}$$ lấy các giá trị nguyên từ $$-2 - \frac{n}{2}$$ đến $$-7$$. Các giá trị âm này luôn nhỏ hơn các giá trị của bất kỳ biểu thức nào trong $$5$$ biểu thức còn lại. Quá trình này cũng tương tự với các lời giải tổng quát khác, vì vậy bằng việc sử dụng các lập luận về tính chia hết, ta có thể dễ dàng kiểm tra xem liệu một lời giải có đúng là tổng quát hay không.

Cuối cùng, ta lưu ý rằng sau khi loại trừ các lời giải không tổng quát, tập gồm tám lời giải trong phần này là một danh sách hoàn chỉnh. Sử dụng máy tính, ta có thể kiểm tra rằng ta đã liệt kê tất cả các lời giải tổng quát $$2$$–luân hoàn $$k$$–dịch chuyển có thể trên bàn cờ $$n \times n$$ với $$k \le 6$$, $$n \le 24$$, và $$n$$ là bội của $$6$$.

## Các câu hỏi tiếp theo

Chúng tôi đã đưa ra một danh sách hoàn chỉnh cho các lời giải tổng quát $$2$$–luân hoàn $$k$$–dịch chuyển cho bàn cờ $$n \times n$$ với $$k \le 6$$, $$n \le 24$$. Các lời giải này góp thêm vào lượng kết quả nghiên cứu rộng lớn xung quanh vấn đề này. Tuy nhiên, khi $$n$$ tăng, có thể có thêm nhiều lời giải hơn. Bạn đọc có thể thử tiếp tục tạo ra các lời giải tổng quát cho các bàn cờ lớn hơn từ các ma trận $$2$$–luân hoàn $$k$$–dịch chuyển với $$k > 6$$ bằng cách tìm ra những lời giải cụ thể và sử dụng các lập luận về tính chia hết để kiểm tra xem lời giải đó có còn đúng trong trường hợp tổng quát. Hơn nữa, tại sao chúng ta lại không tìm các lời giải với $$m$$–luân hoàn $$k$$–dịch chuyển nhỉ? Vẫn còn rất nhiều câu hỏi khác cần được giải đáp. Erbas và Tanik đã đưa ra các tập gồm các lời giải $$2$$–luân hoàn tổng quát trong đó quân hậu đầu tiên trong ma trận luân hoàn có thể được đặt lên một ô bất kỳ trong một số ô trên bàn cờ. Vậy các lời giải $$2$$–luân hoàn $$k$$–dịch chuyển có thể thay đổi được theo hướng này không? Hơn nữa, liệu ta có thể tìm ra một đặc trưng của các lời giải $$n$$–hậu có thể tổng quát hóa được không? Nói cách khác, biết một lời giải $$n$$–hậu cụ thể, liệu ta có thể tạo ra một tập vô hạn gồm các lời giải cho mọi kích thước bàn cờ hay không? Tập các lời giải vô hạn này có thể nằm trong lớp đồng dư nào? Những khả năng này và rất nhiều khả năng khác đối với toán học bàn cờ vẫn còn đó, thôi thúc chúng ta tiếp tục tìm kiếm các lời giải $$n$$–hậu tổng quát trên bàn cờ. Vì thế, ta nói Hậu, Tấn công!

## Tài liệu tham khảo

- [1] M. Ai, K. Li, S. Liu, and D. K. J. Lin. Balanced incomplete Latin square designs. *J. Statist. Plann. Inference* 143 (2013), 1575–1582.
- [4] T. M. Brown. Nonattacking arrangements of $$n$$ queens with initial placements. *J. Recreat. Math.* 38 (2014), 23–37.
- [5] T. M. Brown. The problem of pawns. *Elec. J. Comb.* 22 : 3 (2019), article P3.21.
- [6] A. C. F. Bueno. Right circulant matrices with ratio of the elements of Fibonacci and geometric sequence. *Notes on Number Theory and Discrete Mathematics* 22 (2016), 79–83.
- [12] C. Erbas, M. Tanik, and Z. Aliyazicioglu. Linear congruence equations for the solutions of the $$N$$–queens problem. *Inform. Process. Lett.* 41 (1992), 301–306.
- [16] K. C. Gupta and I. G. Ray. Cryptographically significant MDS matrices based on circulant and circulant-like matrices for lightweight applications. *Cryptography and Communications* 7 (2015), 257–287.
- [17] E. J. Hoffmann, J. C. Loessi, and R. C. Moore. Constructions for the solution of the $$m$$ queens problem. *Math. Mag.* 42 (1969), 66–72.
- [18] D. Kahn. *The Code Breakers*. Macmillan, 1967.
- [22] J. S. Madachy. *Mathematical Recreations*. Dover, 1979.
- [23] G. Manjunath and G. V. Anand. Speech encryption using circulant transformations. *Proceedings IEEE International Conference on Multimedia and Expo, Lausanne, Switzerland* 1 (2002), 553–556.
- [31] W. Qui. The $$n$$–queens problem. *J. Math. (Wuhan)* 6 (1986), 117–130.
- [33] F. Scheid. Some packing problems. *Amer. Math. Monthly* 67 (1960), 231–235.

[^1]: Dịch từ bài báo *Queens, attack!* của T. M. Brown đăng trên *Math. Intelligencer* Vol 42, No 3, 2020.
