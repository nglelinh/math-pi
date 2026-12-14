---
layout: pi_article
issue_slug: "tap3-so05"
volume: 3
issue: 5
year: 2019
slug: "thuat-toan-pagerank-cua-google"
section: "Toán học và đời sống"
title: "Thuật toán Pagerank của Google"
author: "Bùi Văn Biên"
pages: "3–11"
lang: vi
permalink: /pi/tap3-so05/thuat-toan-pagerank-cua-google/
---

*Bùi Văn Biên (Nimes, Cộng hòa Pháp)*

Từ hơn một thập kỷ nay, Google đang thống trị thị trường về các công cụ tìm kiếm mạng. Điểm mạnh của Google là sắp xếp một cách thông minh các kết quả tìm kiếm được theo thứ tự các mức độ liên quan. Vậy Google đã làm thế nào? Điểm mấu chốt ở đây — và là chìa khóa để dẫn tới thành công của Google trên phương diện tìm kiếm mạng là dựa trên một mô hình toán học đúng đắn.

Một cơ sở dữ liệu có cấu trúc được xác định trước cho phép ta khai thác những thông tin, ví dụ như số nhà, tên phố, mã vùng, số điện thoại... nhưng mạng Internet thì ngược lại, đó là một bộ sưu tập khổng lồ những mẩu văn bản đa dạng mà không có cấu trúc thực sự rõ ràng. Tất cả mọi tham vọng phân loại tất cả các thông tin đó đều đi tới thất bại. Để tìm được một thông tin trong đó, với mỗi từ khóa cho trước thì ta có hàng ngàn trang tương ứng với nó và người dùng thường chỉ xem không quá 30 trang tìm thấy đầu tiên. Vậy thì làm thế nào có thể giúp người dùng xác định được vị trí của những trang quan trọng nhất, gần với tìm kiếm của họ nhất?

Vào cuối năm 1995, Sergey Brin và Lawrence Page đã gặp nhau để thảo luận về những vấn đề xoay quanh công cụ tìm kiếm.

**Một công cụ tìm kiếm phải làm những gì?**

Câu trả lời là thông thường một công cụ tìm kiếm giống như của Google phải làm ba việc sau đây:

- Lướt Web và định vị những trang web có cổng vào công khai.
- Lập bảng tra cứu những dữ liệu web ở phía trên để những dữ liệu đó được tìm thấy một cách hiệu quả bằng việc tìm kiếm bằng từ khóa hoặc bằng những nhóm từ có ý nghĩa.
- Sắp xếp các trang web theo tầm quan trọng của nó trong cơ sở dữ liệu sao cho những trang quan trọng nhất được tìm thấy đầu tiên.

Từ đó thuật toán PageRank đã ra đời nhằm giải quyết bài toán phân loại đã nêu ở phía trên và bài viết này nhằm mục đích giải thích làm thế nào mà ta có thể phân loại trang web dựa trên thuật toán PageRank.

## Web là một đồ thị định hướng

Internet không chỉ là một bộ sưu tập khổng lồ các mẫu văn bản độc lập, đa dạng mà ở đó các trang web còn trích dẫn lẫn nhau. Để có thể phân tích những cấu trúc này, ta sẽ bỏ qua nội dung của từng trang web và chỉ quan tâm tới những đường liên kết dẫn giữa chúng với nhau. Chính vì vậy, tập hợp các trang web có thể được mô hình hóa bởi một đồ thị định hướng: mỗi trang web được biểu diễn bởi một điểm mà ta gọi là đỉnh của đồ thị. Nếu trang $$A$$ có chứa một hoặc thậm chí nhiều đường dẫn tới trang $$B$$, thì ta thể hiện điều này bằng cách vẽ một mũi tên từ đỉnh $$A$$ tới đỉnh $$B$$, một mũi tên như thế được gọi là một cạnh của đồ thị.

Hình vẽ dưới đây là một ví dụ mô phỏng cấu trúc đồ thị với số lượng các trang web rất nhỏ so với thực tế. Xuyên suốt bài viết, ta sẽ sử dụng ví dụ này để minh họa cho các mô hình khác nhau.

![Web là một đồ thị định hướng](/public/pi/tap3-so05/figures/p04-do-thi-web.svg)

*Web là một đồ thị định hướng.*

Nếu như Web là một đồ thị định hướng thì câu hỏi được đưa ra một cách tự nhiên là: khai thác đồ thị đó như thế nào? Chú ý rằng những đường dẫn giữa các trang web với nhau không phải là ngẫu nhiên mà do nhà thiết kế website thêm vào. Vậy thì, một đồ thị như thế sẽ cho chúng ta những thông tin gì?

Để trả lời những câu hỏi đã đưa ra, ta cùng nhau phân tích ví dụ phía trên.

Ta ký hiệu những trang web bởi $$P_1, P_2, P_3, \dots$$ và nếu trang web $$P_j$$ trích dẫn trang web $$P_i$$ thì ta ký hiệu: $$j \to i$$. Ví dụ như trong đồ thị phía trên chúng ta có đường dẫn $$1 \to 5$$, nghĩa là trang web $$P_1$$ trích dẫn trang web $$P_5$$. Một đường dẫn $$j \to i$$ là một gợi ý từ trang web $$P_j$$ để người xem đi tới trang $$P_i$$. Đó cũng được xem như một phiếu bầu của trang web $$P_j$$ dành cho trang $$P_i$$.

Đồ thị trên có thể được chia thành ba nhóm có cấu trúc gần giống nhau như sau: Nhóm 1 gồm những trang $$(P_1, P_2, P_3, P_4)$$, nhóm 2 gồm những trang $$(P_5, P_6, P_7, P_8)$$, nhóm 3 gồm những trang còn lại. Giữa những trang thuộc nhóm 1, thì trang web $$P_1$$ là trích dẫn chung của các trang khác trong nhóm và nó có vẻ quan trọng, có thể là nơi khởi đầu tốt cho việc tìm kiếm thông tin, bởi vì trang $$P_1$$ được trích dẫn nhiều nhất (3 lần) trong nhóm 1. Giữa những trang thuộc nhóm 3 thì trang web $$P_9$$ được trích dẫn nhiều nhất (3 lần) và có vẻ chiếm tầm quan trọng hơn cả. Nhóm 2 cũng có cấu trúc giống những nhóm còn lại. Ở đó, trang $$P_5$$ và trang $$P_7$$ được trích dẫn nhiều nhất. Như vậy, những trang $$P_1$$ và $$P_9$$ được xem là quan trọng. Tuy nhiên, nếu để ý thì ta thấy hai trang này đều có đường dẫn tới trang $$P_5$$. Từ đó, trang web số 5 có thể chứa những thông tin thiết yếu cho toàn thể những trang khác. Chính vì thế, ta có thể sẽ nghĩ rằng trang $$P_5$$ là trang hiệu quả nhất cho việc tìm kiếm thông tin.

## Mô hình đếm ngây thơ

Theo như phân tích ở trên, nếu một trang web được xem là quan trọng thì có nhiều đường dẫn tới nó và một cách ngây thơ, ta sẽ xem như điều ngược lại cũng đúng, nghĩa là nếu một trang web nhận được nhiều đường dẫn tới nó thì trang đó là quan trọng. Dựa trên suy luận đó, ta đưa ra mô hình đếm ngây thơ như sau: Ta định nghĩa trọng lượng $$\mu_i$$ của trang web $$P_i$$ là tổng số đường dẫn $$j \to i$$, nói cách khác, $$\mu_i$$ chính là tổng số phiếu bầu dành cho trang $$P_i$$ mà ở đó mỗi phiếu bầu có giá trị là 1. Ta có thể viết công thức tính trọng lượng $$\mu_i$$ của trang $$P_i$$ bởi:

$$\mu_i = \sum_{j \to i} 1. \qquad (1)$$

Áp dụng công thức này cho ví dụ phía trên, ta thu được kết quả:

$$(\mu_1, \mu_2, \mu_3, \mu_4, \mu_5, \mu_6, \mu_7, \mu_8, \mu_9, \mu_{10}, \mu_{11}, \mu_{12}) = (4, 2, 2, 2, 3, 1, 3, 1, 4, 2, 2, 2).$$

Việc tính toán trọng lượng của một trang web theo mô hình đếm ngây thơ được thực hiện rất dễ dàng thông qua việc đếm tổng số các đường dẫn tới trang cần tính trọng lượng. Tuy nhiên, mô hình này có một số điểm bất lợi như sau:

- Không tương thích với tầm quan trọng được cảm nhận bởi người sử dụng: theo như phân tích phía trên, lẽ ra trang web $$P_5$$ phải có tầm quan trọng cao hơn các trang $$P_1$$ và $$P_9$$. Nhưng theo mô hình này thì các trọng lượng $$\mu_1 = \mu_9 = 4$$, trong khi đó $$\mu_5 = 3$$.
- Rất dễ gian lận bằng cách thêm vào những trang có nội dung không quan trọng nhằm trích dẫn một trang nào đó.

## Mô hình đếm có trọng số

Việc định nghĩa trọng lượng theo mô hình đếm ngây thơ không cho kết quả như mong muốn. Ngoài những bất lợi đã kể ở phía trên, thì còn một thực tế nữa là các trang web đều có cùng tầm quan trọng trong việc đếm. Tuy nhiên, nếu để ý thì ta thấy có những trang web phát ra một số lượng đáng kể các liên kết tới những trang khác, chẳng hạn như trang web $$P_1$$ và $$P_9$$ được nhắc đến ở ví dụ trên, mỗi trang có 4 liên kết dẫn tới các trang khác. Những trang như thế có vẻ ít đặc thù hơn đối với các từ khóa được xem xét. Do đó mà trọng lượng của nó sẽ phải yếu hơn. Chính vì vậy, để tính trọng lượng của một trang một cách chính xác hơn thì ta cần phải xem xét cả số lượng liên kết được phát ra từ trang đó. Dựa trên phân tích đó, ta xây dựng mô hình đếm có trọng số như sau: chia đều tất cả các phiếu bầu của trang $$P_j$$ thành $$l_j$$ phần bằng nhau, với $$l_j$$ là tổng số liên kết phát ra từ trang $$P_j$$, ta được một định nghĩa mịn hơn cho trọng lượng của một trang. Do đó, công thức tính trọng lượng $$\mu_i$$ của trang $$P_i$$ theo mô hình đếm có trọng số được viết thành:

$$\mu_i = \sum_{j \to i} \frac{1}{l_j}. \qquad (2)$$

Áp dụng công thức này cho ví dụ phía trên, ta thu được kết quả:

$$\mu_1 = \mu_9 = \frac{1}{2} + \frac{1}{2} + \frac{1}{2} + \frac{1}{2} = 2;$$

$$\mu_2 = \mu_3 = \mu_4 = \mu_{10} = \mu_{11} = \mu_{12} = \frac{1}{4} + \frac{1}{2} = \frac{3}{4};$$

$$\mu_5 = \frac{1}{2} + \frac{1}{2} + \frac{1}{2} = \frac{3}{2};$$

$$\mu_6 = \mu_8 = \frac{1}{2};$$

$$\mu_7 = \frac{1}{3} + \frac{1}{2} + \frac{1}{2} = \frac{4}{3}.$$

Cũng giống như mô hình ngây thơ, việc tính toán theo mô hình có trọng số được thực hiện một cách dễ dàng, thông qua việc đếm các liên kết. Tuy nhiên, mô hình này vẫn có những khuyết điểm giống như đã nêu trong mô hình đếm ngây thơ: không tương thích so với dự đoán. Trong ví dụ trên, trọng lượng của các trang $$P_1$$ và $$P_9$$ vẫn lớn hơn trọng lượng của trang $$P_5$$.

## Mô hình hồi quy

Trong các mô hình đếm được định nghĩa ở trên, một tham số chưa được tính đến là: Trọng lượng của các trang trích dẫn đang được xem xét. Một cách trực giác, ta thấy rằng, một trang là quan trọng nếu như nó được trích dẫn bởi những trang trước đó đã được xem là quan trọng.

Dựa trên ý tưởng đó, bằng cách xem xét tham số nêu ra ở trên, ta định nghĩa trọng lượng của một trang bằng công thức hồi quy sau:

$$\mu_i = \sum_{j \to i} \frac{\mu_j}{l_j}. \qquad (3)$$

Áp dụng mô hình hồi quy để tính trọng lượng của những trang web trong ví dụ đã nêu trên, ta nhận được một hệ tuyến tính gồm 12 phương trình, 12 ẩn:

$$\begin{cases} \mu_1 = \dfrac{1}{2}\mu_2 + \dfrac{1}{2}\mu_3 + \dfrac{1}{2}\mu_4 + \dfrac{1}{2}\mu_6 \\ \mu_2 = \dfrac{1}{4}\mu_1 + \dfrac{1}{2}\mu_4 \\ \mu_3 = \dfrac{1}{4}\mu_1 + \dfrac{1}{2}\mu_2 \\ \mu_4 = \dfrac{1}{4}\mu_1 + \dfrac{1}{2}\mu_3 \\ \mu_5 = \dfrac{1}{4}\mu_1 + \mu_7 + \dfrac{1}{4}\mu_9 \\ \mu_6 = \dfrac{1}{3}\mu_5 \\ \mu_7 = \dfrac{1}{3}\mu_5 + \dfrac{1}{2}\mu_6 + \dfrac{1}{2}\mu_8 \\ \mu_8 = \dfrac{1}{3}\mu_5 \\ \mu_9 = \dfrac{1}{2}\mu_8 + \dfrac{1}{2}\mu_{10} + \dfrac{1}{2}\mu_{11} + \dfrac{1}{2}\mu_{12} \\ \mu_{10} = \dfrac{1}{4}\mu_9 + \dfrac{1}{2}\mu_{12} \\ \mu_{11} = \dfrac{1}{4}\mu_9 + \dfrac{1}{2}\mu_{10} \\ \mu_{12} = \dfrac{1}{4}\mu_9 + \dfrac{1}{2}\mu_{11} \end{cases}$$

Dễ dàng kiểm tra rằng hệ phương trình tuyến tính trên có nghiệm là:

$$(\mu_1, \mu_2, \mu_3, \mu_4, \mu_5, \mu_6, \mu_7, \mu_8, \mu_9, \mu_{10}, \mu_{11}, \mu_{12}) = (2, 1, 1, 1, 3, 1, 2, 1, 2, 1, 1, 1).$$

Khác với những mô hình đã được định nghĩa trước đó, theo tính toán của mô hình hồi quy thì trang web $$P_5$$ có trọng lượng cao nhất. Điều đó chứng tỏ nó là trang quan trọng nhất so với những trang khác. Ngoài ra, các trang $$P_1$$ và $$P_9$$ cũng quan trọng, đúng như những phân tích dự đoán ban đầu.

Tuy nhiên ở đây, ta cần lưu ý rằng, hệ phương trình tuyến tính được định nghĩa bởi công thức (3) gồm $$n$$ phương trình và $$n$$ biến. Ở trong ví dụ thì với $$n = 12$$, việc giải bằng tay một hệ phương trình như vậy không hề dễ dàng, song ta có thể tìm ra nghiệm của nó nhờ sự trợ giúp của máy tính. Vấn đề đặt ra là khi số lượng phương trình rất lớn, ta thử tưởng tượng cùng một bài toán nhưng với 30000 tỷ trang trên Google thì việc giải một hệ phương trình tuyến tính như thế là không thể, ngay cả với máy tính. Chính vì thế, chúng ta sẽ phải cần những phương pháp đặc biệt để giải hệ phương trình trên, ví dụ như phương pháp sử dụng xác suất, sử dụng bước ngẫu nhiên (*random walk*) mà ta sẽ làm quen ở những mục sau.

## Ma trận ngẫu nhiên

Trước khi đi tìm ý tưởng cho việc giải hệ phương trình tuyến tính được định nghĩa trong công thức (3), ta sẽ viết lại công thức đó dưới dạng ma trận. Giả sử ta cần tính trọng lượng của $$n$$ trang web, ta ký hiệu véc tơ trọng lượng bởi véc tơ cột:

$$\mu = \begin{pmatrix} \mu_1 \\ \mu_2 \\ \vdots \\ \mu_n \end{pmatrix}.$$

Ta định nghĩa ma trận liên kết $$M$$ được tạo bởi những liên kết của các trang web như sau: phần tử hàng $$i$$ cột $$j$$ của ma trận $$M$$, ký hiệu bởi $$m_{ij}$$ và được tính bởi công thức: $$m_{ij} = 1/l_j$$ nếu như trang web $$P_j$$ trích dẫn trang web $$P_i$$, trong đó $$l_j$$ là tổng số liên kết phát ra từ trang $$P_j$$ và $$m_{ij} = 0$$ nếu $$P_j$$ không trích dẫn trang web $$P_i$$. Khi đó, công thức (3) được viết lại một cách ngắn gọn dưới dạng ma trận như sau:

$$\mu = M\mu. \qquad (4)$$

Đối với ví dụ, véc tơ trọng lượng $$\mu$$ và ma trận liên kết $$M$$ được viết bởi:

$$\mu = \begin{pmatrix} \mu_1 \\ \mu_2 \\ \vdots \\ \mu_{12} \end{pmatrix},$$

$$M = \begin{pmatrix}
0 & 1/2 & 1/2 & 1/2 & 0 & 1/2 & 0 & 0 & 0 & 0 & 0 & 0 \\
1/4 & 0 & 0 & 1/2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1/4 & 1/2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1/4 & 0 & 1/2 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
1/4 & 0 & 0 & 0 & 0 & 0 & 1 & 0 & 1/4 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1/3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1/3 & 1/2 & 0 & 1/2 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 1/3 & 0 & 0 & 0 & 0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 1/2 & 0 & 1/2 & 1/2 & 1/2 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1/4 & 0 & 0 & 1/2 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1/4 & 1/2 & 0 & 0 \\
0 & 0 & 0 & 0 & 0 & 0 & 0 & 0 & 1/4 & 0 & 1/2 & 0
\end{pmatrix}.$$

Dễ thấy rằng ma trận liên kết $$M$$ có tính chất là: tất cả các hệ số đều không âm, đều nhỏ hơn hoặc bằng 1 và tổng các hệ số trên mỗi cột bằng 1. Những ma trận như thế được gọi là *ma trận ngẫu nhiên*. Như vậy, để tính trọng lượng của một trang web, ta đi xem xét hệ phương trình viết dưới dạng ma trận: $$\mu = M\mu$$, ở đó $$M$$ là một ma trận ngẫu nhiên.

## Bước ngẫu nhiên – Random Walk

Trước khi đi giải bài toán tính véc tơ trọng lượng được nêu ở trên, ta sẽ phân tích véc tơ này theo hướng xác suất như sau: Ta tưởng tượng rằng một người “lướt web” đang đi dạo trên các trang web bằng cách chọn mà không cần nhìn, chọn một cách ngẫu nhiên, một đường dẫn bất kỳ xuất hiện trong một trang web nào đó. Câu hỏi đặt ra là: vị trí của người “lướt web” sẽ tiến triển như thế nào theo thời gian?

Ta sẽ minh họa cho câu trả lời của câu hỏi trên bằng cách dẫn lại ví dụ đã đưa ra ngay từ đầu bài viết. Giả sử rằng người “lướt web” xuất phát từ trang $$P_7$$ tại thời điểm $$t = 0$$. Từ đây, chỉ có một đường dẫn duy nhất dẫn tới trang $$P_5$$, tức là người “lướt web” chỉ có duy nhất một lựa chọn, nói cách khác ở thời điểm $$t = 1$$, người “lướt web” sẽ ở trang $$P_5$$ với xác suất là 1. Từ trang $$P_5$$, thì người “lướt web” có ba lựa chọn, chính vì thế ở thời điểm $$t = 2$$, người này có thể sẽ ở một trong ba trang $$P_6, P_7, P_8$$ với xác suất bằng nhau và bằng $$\frac{1}{3}$$. Người đọc có thể tìm thấy trong bảng dưới đây, những vị trí có thể cũng như xác suất tương ứng của người “lướt web” cho tới thời điểm $$t = 30$$, trong trường hợp người “lướt web” xuất phát từ trang $$P_7$$.

| $$t$$ | $$P_1$$ | $$P_2$$ | $$P_3$$ | $$P_4$$ | $$P_5$$ | $$P_6$$ | $$P_7$$ | $$P_8$$ | $$P_9$$ | $$P_{10}$$ | $$P_{11}$$ | $$P_{12}$$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$t=0$$ | .000 | .000 | .000 | .000 | .000 | .000 | 1.00 | .000 | .000 | .000 | .000 | .000 |
| $$t=1$$ | .000 | .000 | .000 | .000 | 1.00 | .000 | .000 | .000 | .000 | .000 | .000 | .000 |
| $$t=2$$ | .000 | .000 | .000 | .000 | .000 | .333 | .333 | .333 | .000 | .000 | .000 | .000 |
| $$t=3$$ | .167 | .000 | .000 | .000 | .333 | .000 | .333 | .000 | .167 | .000 | .000 | .000 |
| $$t=4$$ | .000 | .042 | .042 | .042 | .417 | .111 | .111 | .111 | .000 | .042 | .042 | .042 |
| $$t=5$$ | .118 | .021 | .021 | .021 | .111 | .139 | .250 | .139 | .118 | .021 | .021 | .021 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| $$t=29$$ | .117 | .059 | .059 | .059 | .177 | .059 | .177 | .059 | .177 | .059 | .059 | .059 |
| $$t=30$$ | .117 | .059 | .059 | .059 | .177 | .059 | .177 | .059 | .177 | .059 | .059 | .059 |

Ta quan sát thấy rằng, trong trường hợp này, phân bố xác suất tương ứng với vị trí của người “lướt web” hội tụ khá nhanh, kể từ thời điểm $$t = 29$$, tới phân bố dừng $$\bar{\mu}$$ thỏa mãn $$\bar{\mu} = M\bar{\mu}$$:

$$\bar{\mu} = \begin{pmatrix} 0.117 \\ 0.059 \\ 0.059 \\ 0.059 \\ 0.177 \\ 0.059 \\ 0.117 \\ 0.059 \\ 0.117 \\ 0.059 \\ 0.059 \\ 0.059 \end{pmatrix}.$$

Nếu như người “lướt web” xuất phát từ một trang khác, ví dụ như trang $$P_1$$, thì ta có bảng phân bố xác suất như sau:

| $$t$$ | $$P_1$$ | $$P_2$$ | $$P_3$$ | $$P_4$$ | $$P_5$$ | $$P_6$$ | $$P_7$$ | $$P_8$$ | $$P_9$$ | $$P_{10}$$ | $$P_{11}$$ | $$P_{12}$$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$t=0$$ | 1.00 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 |
| $$t=1$$ | .000 | .025 | .025 | .025 | .025 | .000 | .000 | .000 | .000 | .000 | .000 | .000 |
| $$t=2$$ | .375 | .125 | .125 | .125 | .000 | .083 | .083 | .083 | .000 | .000 | .000 | .000 |
| $$t=3$$ | .229 | .156 | .156 | .156 | .177 | .000 | .083 | .000 | .042 | .000 | .000 | .000 |
| $$t=4$$ | .234 | .135 | .135 | .135 | .151 | .059 | .059 | .059 | .000 | .010 | .010 | .010 |
| $$t=5$$ | .233 | .126 | .126 | .126 | .118 | .050 | .109 | .050 | .045 | .005 | .005 | .005 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| $$t=69$$ | .117 | .059 | .059 | .059 | .177 | .059 | .177 | .059 | .177 | .059 | .059 | .059 |
| $$t=70$$ | .117 | .059 | .059 | .059 | .177 | .059 | .177 | .059 | .177 | .059 | .059 | .059 |

Trong trường hợp này, mặc dù tốc độ hội tụ chậm hơn so với trường hợp trước đó, song phân bố xác suất vẫn hội tụ tới cùng phân bố dừng $$\bar{\mu}$$.

Đến đây, một câu hỏi được đặt ra một cách tự nhiên rằng: giữa véc tơ trọng lượng $$\mu$$ đã được tìm thấy ở phía trên và phân bố dừng $$\bar{\mu}$$ có mối liên hệ như thế nào? Câu trả lời nằm ở việc chuẩn hóa véc tơ trọng lượng theo hướng sao cho tổng các hệ số bằng 1. Khi đó, ta sẽ nhận được phân bố dừng $$\bar{\mu}$$. Cụ thể hơn, trong ví dụ ta có $$\mu = (2, 1, 1, 1, 3, 1, 2, 1, 2, 1, 1, 1)$$, bằng cách chia tất cả các hệ số cho $$2+1+1+1+3+1+2+1+2+1+1+1 = 17$$, ta được phân bố dừng $$\bar{\mu}$$. Những phân tích phía trên cho ta một phương pháp khác để tìm véc tơ trọng lượng. Đó là phương pháp dựa trên phương diện xác suất: việc tìm véc tơ trọng lượng được quy về việc tìm phân bố dừng của bước ngẫu nhiên (*random walk*).

Bây giờ, ta sẽ đi trả lời cho câu hỏi đưa ra ngay từ đầu là: vị trí của người “lướt web” sẽ tiến triển như thế nào theo thời gian? Một cách tổng quát, nếu người “lướt web” đang ở trang $$P_i$$ thì người này sẽ có $$l_i$$ lựa chọn di chuyển tới trang $$P_j$$, trong đó $$l_i$$ là tổng số liên kết phát ra từ trang $$P_i$$. Như vậy nếu trang $$P_j$$ được trang $$P_i$$ trích dẫn, thì xác suất để người “lướt web” đi từ trang $$i$$ tới trang $$j$$ là $$1/l_i$$, và xác suất này bằng 0 nếu không có một đường dẫn nào từ trang $$i$$ tới trang $$j$$. Chú ý rằng, những hệ số này trùng với hệ số của ma trận liên kết $$M$$ đã được định nghĩa ở trên.

Ta giả sử rằng ở thời điểm $$t$$, người “lướt web” ngẫu nhiên đang ở trang $$P_j$$ với xác suất là $$p_j$$. Vậy thì xác suất để người đó, từ trang $$P_j$$, đi theo đường dẫn $$j \to i$$ được tính bởi $$\frac{1}{l_j}p_j$$. Từ đó, ở thời điểm $$t+1$$, xác suất để người đó đi đến trang $$P_i$$ là:

$$p_i' = \sum_{j \to i} \frac{1}{l_j} p_j. \qquad (5)$$

Ta ký hiệu phân bố xác suất ở thời điểm $$t$$ bởi $$P(t) = (p_1, p_2, \dots, p_n)$$, phân bố xác suất tại thời điểm $$t+1$$ bởi $$P(t+1) = (p_1', p_2', \dots, p_n')$$. Khi đó, công thức (5) được viết dưới dạng ma trận như sau:

$$P(t+1) = MP(t). \qquad (6)$$

Nếu như, bằng việc cho trước phân phối ban đầu $$P(0)$$, kể từ một thời điểm nào đó dãy phân bố xác suất $$P(t)$$ hội tụ, thì giới hạn $$\mu$$ của dãy đó sẽ phải thỏa mãn công thức: $$\mu = M\mu$$. Trong trường hợp này, giới hạn $$\mu$$ chính là véc tơ trọng lượng đã được nêu ra ở dạng ma trận định nghĩa bởi công thức (4).

## Hố đen và mô hình PageRank được sử dụng bởi Google

Điều gì sẽ xảy ra nếu đồ thị của chúng ta chứa một trang hoặc một nhóm trang không có lối thoát, ta gọi chúng là những *hố đen*, ví dụ như trang $$P_{13}$$ ở hình dưới đây:

![Đồ thị có hố đen P13](/public/pi/tap3-so05/figures/p08-ho-den.svg)

Trong trường hợp này, ta dựa vào những lập luận ở phía trên, sử dụng bước ngẫu nhiên. Dễ thấy rằng, dù sớm hay muộn thì người “lướt web” ngẫu nhiên sẽ tới trang $$P_{13}$$, và kể từ thời điểm người đó ở trang này, thì phân bố xác suất sẽ hội tụ tới phân bố dừng $$\mu = (0,0,0,0,0,0,0,0,0,0,0,0,1)$$. Chính vì điều này mà những mô hình ta đã định nghĩa phía trên không còn thỏa mãn nữa.

Để khắc phục được vấn đề liên quan tới hố đen, Google sử dụng một mô hình mịn hơn là: người “lướt web” ngẫu nhiên có thể bỏ trang hiện tại $$P_j$$ với xác suất cố định $$c$$ và bắt đầu lại bằng cách chọn một trang bất kỳ trong $$n$$ trang cho trước của web, xác suất để bắt đầu lại ở mỗi trang là như nhau. Ngược lại, nếu người đó không muốn bỏ trang hiện tại $$P_j$$ thì có thể chọn một trong những đường dẫn (xác suất để chọn mỗi đường dẫn là như nhau) của trang này với xác suất $$1-c$$.

Khi đó, công thức (5) sẽ được viết lại bởi:

$$p_i' = \frac{c}{n} + \sum_{j \to i} \frac{1-c}{l_j} p_j. \qquad (7)$$

Và do đó, trọng lượng của trang, hay chính là giới hạn của dãy phân bố xác suất, sẽ được tính bởi công thức:

$$\mu_i = \frac{c}{n} + \sum_{j \to i} \frac{1-c}{l_j} \mu_j. \qquad (8)$$

Tham số $$c$$ được chọn sao cho $$0 \le c \le 1$$. Khi $$c = 0$$, ta nhận được công thức đã được định nghĩa trong mô hình trước đó. Với $$0 < c \le 1$$, thì $$\frac{1}{c}$$ chính là số trang trung bình mà người “lướt web” đã đi qua. Ví dụ việc chọn $$c = 0.15$$ tương ứng với việc người “lướt web” đã đi theo trung bình khoảng 6 liên kết.

Bây giờ, ta sẽ áp dụng mô hình PageRank để trả lời bài toán về hố đen nêu ra ở trên. Giả sử người lướt web xuất phát từ trang $$P_1$$. Khi đó, ta có bảng phân phối xác suất như sau:

| $$t$$ | $$P_1$$ | $$P_2$$ | $$P_3$$ | $$P_4$$ | $$P_5$$ | $$P_6$$ | $$P_7$$ | $$P_8$$ | $$P_9$$ | $$P_{10}$$ | $$P_{11}$$ | $$P_{12}$$ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$t=0$$ | 1.00 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 | .000 |
| $$t=1$$ | .013 | .225 | .225 | .225 | .225 | .013 | .013 | .013 | .013 | .013 | .013 | .013 |
| $$t=2$$ | .305 | .111 | .111 | .111 | .028 | .076 | .087 | .076 | .034 | .020 | .020 | .020 |
| $$t=3$$ | .186 | .124 | .124 | .124 | .158 | .021 | .085 | .021 | .071 | .028 | .028 | .028 |
| $$t=4$$ | .180 | .105 | .105 | .105 | .140 | .057 | .075 | .057 | .057 | .040 | .040 | .040 |
| $$t=5$$ | .171 | .095 | .095 | .095 | .126 | .052 | .101 | .052 | .087 | .042 | .042 | .042 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| $$t=29$$ | .120 | .066 | .066 | .066 | .150 | .055 | .102 | .055 | .120 | .066 | .066 | .066 |
| $$t=30$$ | .120 | .066 | .066 | .066 | .150 | .055 | .102 | .055 | .120 | .066 | .066 | .066 |

Các phân bố xác suất hội tụ nhanh tới một phân bố dừng. Từ đó ta thấy rằng, trang $$P_5$$ là trang có trọng lượng cao nhất $$\mu_5 = 0.15$$, sau nó là những trang $$P_1$$ và $$P_9$$ với cùng trọng lượng $$\mu_1 = \mu_9 = 0.12$$.

## Bài tập áp dụng

**Bài 1:** Một nhóm nhạc đã tạo ra một website theo mô hình dưới đây. Ở đây, các mũi tên tượng trưng cho các liên kết giữa các trang.

![Mô hình website của nhóm nhạc](/public/pi/tap3-so05/figures/p09-website-nhom-nhac.svg)

- Trang **Index** là trang chủ – trang giới thiệu của web, trang này có những đường dẫn tới những trang Shop, Mp3s và trang Contact.
- Trang **Shop** là nơi giới thiệu và bán trực tiếp các sản phẩm, trang này có đường dẫn tới những trang Index và Contact.
- Trang **Mp3s** nhằm gợi ý các bản nhạc – các bản nghe thử, trang này có đường dẫn tới những trang Index và Contact.
- Trang **Contact** nhằm mục đích gửi tin nhắn tới người tạo website, trang này gửi trực tiếp tới trang Result.
- Trang **Result** là trang xác nhận để gửi tin nhắn tới từ trang Contact. Từ trang này, ta có thể quay trở lại trang Contact hoặc đi tới trang Index.

Nhà thiết kế website mong muốn rằng các công cụ tìm kiếm trả về trang chủ trước tiên. Để làm được điều này, anh ta tính toán trọng lượng của 5 trang mạng theo từng mô hình khác nhau.

1. Hãy tính trọng lượng của mỗi trang theo từng mô hình đếm đã được đề cập ở phía trên.
2. Theo kết quả nhận được, mô hình đếm nào đáp ứng được mong muốn của nhà thiết kế website.
3. Hãy thay đổi mô hình của website để nó có thể đáp ứng được mong muốn của nhà thiết kế.

**Bài 2: Bước ngẫu nhiên trên một hình tứ diện**

Ta xét tập hợp gồm bốn trang mạng được mô hình hóa bởi đồ thị định hướng có dạng là một hình tứ diện như sau:

![Đồ thị định hướng hình tứ diện](/public/pi/tap3-so05/figures/p10-tu-dien.svg)

Lưu ý rằng, khi một người “lướt web” dạo chơi ngẫu nhiên ở một đỉnh bất kỳ của đồ thị trên, thì người này có thể đi tới một trong ba đỉnh còn lại với cùng xác suất. Giả sử rằng, ở thời điểm xuất phát $$k = 0$$, người “lướt web” đang ở đỉnh số 1, phân bố xác suất của người này tại thời điểm xuất phát được ký hiệu là $$P(0) = (1,0,0,0)$$. Ta định nghĩa ma trận $$U$$ bởi:

$$U = \begin{pmatrix} 0 & 1 & 1 & 1 \\ 1 & 0 & 1 & 1 \\ 1 & 1 & 0 & 1 \\ 1 & 1 & 1 & 0 \end{pmatrix}.$$

1. Biểu diễn ma trận liên kết $$M$$ của đồ thị trên theo ma trận $$U$$.
2. Tính $$U^2$$ và $$U^3$$.
3. Chứng minh rằng tồn tại hai dãy số $$(\alpha_k)_{k \in \mathbb{N}}$$ và $$(\beta_k)_{k \in \mathbb{N}}$$ sao cho với mọi số tự nhiên $$k$$, ta có:

$$U^k = \begin{pmatrix} \alpha_k & \beta_k & \beta_k & \beta_k \\ \beta_k & \alpha_k & \beta_k & \beta_k \\ \beta_k & \beta_k & \alpha_k & \beta_k \\ \beta_k & \beta_k & \beta_k & \alpha_k \end{pmatrix}.$$

Hơn nữa, chứng minh rằng với mọi số tự nhiên $$k$$, ta có:

$$\begin{cases} \alpha_{k+1} = 3\beta_k \\ \beta_{k+1} = \alpha_k + 2\beta_k \end{cases}.$$

4. Từ kết quả trên, hãy chỉ ra rằng:

$$\beta_{k+2} = 2\beta_{k+1} + 3\beta_k.$$

5. Dựa vào quan hệ hồi quy ở trên, hãy chứng minh rằng: $$\beta_k = \dfrac{3^k - (-1)^k}{4}$$ và $$\alpha_k = \dfrac{3^k + 3(-1)^k}{4}$$.
6. Ta ký hiệu $$P(k)$$ là phân bố xác suất của người “lướt web” ở thời điểm $$k$$. Hãy biểu diễn $$P(k)$$ theo ma trận $$U$$ và $$k$$. Từ đó chứng minh rằng dãy véc tơ $$(P(k)_{k \in \mathbb{N}})$$ hội tụ và tính giới hạn của dãy đó. Từ kết quả nhận được, hãy xác định trọng lượng của từng trang mạng phía trên.

**Bài 3: Bước ngẫu nhiên trên một hình kim tự tháp cụt – Trường hợp phân bố xác suất không hội tụ**

Ta xét tập hợp gồm tám trang mạng được mô hình hóa bởi đồ thị định hướng có dạng là một hình kim tự tháp cụt có đáy là hình vuông như sau:

![Đồ thị hình kim tự tháp cụt](/public/pi/tap3-so05/figures/p10-kim-tu-thap-cut.svg)

Lưu ý rằng, khi một người “lướt web” dạo chơi ngẫu nhiên ở một đỉnh bất kỳ của đồ thị trên, thì người này có thể đi tới một trong những đỉnh còn lại với cùng xác suất. Giả sử rằng, ở thời điểm xuất phát $$k = 0$$, người “lướt web” đang ở đỉnh số 1, phân bố xác suất của người này tại thời điểm xuất phát được ký hiệu là $$P(0) = (1,0,0,0,0,0,0,0)$$. Ta ký hiệu $$X = \{1,3,6,8\}$$ và $$Y = \{2,4,5,7\}$$.

1. Hãy tìm ma trận liên kết $$M$$ của đồ thị và tính $$(1\ 1\ 1\ 1\ 1\ 1\ 1\ 1)M$$.
2. Chứng minh rằng, nếu người “lướt web” ở một trong các đỉnh thuộc $$X$$ ở một thời điểm nào đó thì người ấy sẽ ở một trong các đỉnh thuộc $$Y$$ ở thời điểm tiếp theo.
3. Ta ký hiệu $$P(k)$$ là phân bố xác suất của người “lướt web” ở thời điểm $$k$$. Chứng minh rằng các hệ số của véc tơ phân bố xác suất $$P(k)$$ mà có chỉ số thuộc tập $$X$$ là bằng 0 nếu $$k$$ lẻ và các hệ số của véc tơ phân bố xác suất $$P(k)$$ mà có chỉ số thuộc tập $$Y$$ là bằng 0 nếu $$k$$ chẵn.
4. Chứng minh rằng dãy véc tơ xác suất $$(P(k)_{k \in \mathbb{N}})$$ không hội tụ.

**Bài 4: Hố đen – Thuật toán PageRank**

Ta xét tập hợp gồm bốn trang mạng được mô hình hóa bởi đồ thị định hướng sau:

![Đồ thị hố đen 4 trang](/public/pi/tap3-so05/figures/p11-ho-den-4-trang.svg)

1. Chuyện gì sẽ xảy ra nếu một người “lướt web” xuất phát từ trang $$P_1$$?
2. Ta biết rằng, khi người “lướt web” đang ở một trang nào đó, trong 15% các trường hợp, người này sẽ chọn một trang bất kỳ (tính cả trang hiện tại) với xác suất là như nhau. Và trong 85% các trường hợp, thì người này sẽ chọn, với xác suất như nhau, một trong những liên kết ở trang hiện tại để đi tới một trang khác. Dựa vào thuật toán Pagerank, hãy tính trọng lượng của từng trang xét ở trên.

## Tài liệu tham khảo

1. Nguồn tham khảo chính của bài viết: Michael Eisermann, *Comment Google classe les pages web*, *Images des Mathématiques*, CNRS, 2009. URL: <http://images.math.cnrs.fr/Comment-Google-classe-les-pages.html>
2. Nguồn trích dẫn cho các bài tập:
   - Bài tập 1: <http://mathematiques.ac-dijon.fr/_stages/lycee/specialite_ts/4-Pertinence_Stagiaires.pdf>
   - Bài tập 2 và Bài tập 3: CAPES Concours externe, troisième concours et CAFEP correspondants: <http://media.devenirenseignant.gouv.fr/file/capes_externe/09/7/s2017_capes_externe_math_2_761097.pdf>.
   - Bài tập 4: <http://claine.fr/fichiers/spets/tp/pertinence_page%20web_tssp%C3%A9.pdf>
3. Nguồn trích dẫn cho số liệu 30000 tỷ trang trên Google: <http://www.businessinsider.fr/us/500m-things-google-has-never-heard-of-2013-5>.
