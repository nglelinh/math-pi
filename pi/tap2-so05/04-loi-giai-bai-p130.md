---
layout: pi_article
issue_slug: "tap2-so05"
volume: 2
issue: 5
year: 2018
slug: "loi-giai-bai-p130"
section: "Giải toán cùng bạn"
title: "Lời giải bài P130"
author: "Vũ Thế Khôi"
pages: "15–17"
lang: vi
permalink: /pi/tap2-so05/loi-giai-bai-p130/
---

Trong bài viết này, chúng tôi sẽ trao đổi cùng bạn đọc về một trong những cách tiếp cận có thể, để tìm ra lời giải cho bài P130 của *Tạp chí Pi* (xem *Tạp chí Pi* Tập 1, số tháng 12.2017, trang 19 và *Tạp chí Pi* Tập 2, số tháng 3.2018, trang 32). Bài toán đó như sau:

**P130.** *Trong một Hội thi giáo viên dạy giỏi, có $$n \ge 3$$ giáo viên tham dự. Sau mỗi tiết dạy thi của mỗi giáo viên, mỗi giáo viên trong số $$n - 1$$ giáo viên còn lại đều cho điểm người vừa dạy bằng một số thực thuộc đoạn $$[0; 10]$$. Chứng minh rằng, sau khi biết điểm mà mỗi giáo viên đã cho từng giáo viên trong số $$n - 1$$ giáo viên còn lại, ta có thể phân chia $$n$$ giáo viên thành 3 nhóm, sao cho mỗi nhóm có ít nhất một người và tổng điểm mà mỗi giáo viên nhận được từ những người cùng nhóm với mình không vượt quá $$\frac{2}{3}$$ tổng điểm mà giáo viên đó đã nhận được.*

Có thể thấy, một trong những điểm khó của bài toán trên là ta không có thông tin gì về điểm số mà mỗi giáo viên đã cho từng giáo viên trong số $$n - 1$$ giáo viên còn lại, làm "điểm tựa" cho việc tìm cách phân chia $$n$$ giáo viên thành 3 nhóm thỏa mãn yêu cầu đề bài. Trong những trường hợp như thế này, một trong những cách tiếp cận mà người ta hay nghĩ đến là "đặc biệt hóa" bài đã ra và sử dụng lời giải của bài toán đã được "đặc biệt hóa" đó làm gợi ý cho việc tìm ra lời giải của bài toán ta cần giải. Bạn đọc có thể tham khảo thêm về cách tiếp cận này qua các bài viết đã được đăng tải trên *Tạp chí Pi* các số trước, như bài *"Con kiến mà leo cành đa"* của GS. Hà Huy Khoái (xem *Tạp chí Pi* Tập 1, số tháng 7.2017, trang 16) hay bài *"Một bài toán của Henry Cartan"*, cũng của GS. Hà Huy Khoái (xem *Tạp chí Pi* Tập 2, số tháng 2.2018, trang 19),... Từ những điều thu được qua những bài viết vừa nêu, bạn đọc có thể thấy, ta có thể "đặc biệt hóa" bài P130 bằng cách hạn chế số người mà mỗi giáo viên cho điểm. Cụ thể, ta xét bài toán sau, gọi là bài EP130 (Easy Problem):

**EP130.** *Trong một Hội thi giáo viên dạy giỏi có $$n \ge 3$$ giáo viên tham dự. Sau khi tất cả $$n$$ giáo viên đã hoàn thành tiết dạy thi của mình, mỗi giáo viên đều bỏ phiếu bầu chọn cho đúng một người và không có ai bầu cho chính mình. Chứng minh rằng, nếu biết mỗi giáo viên bầu cho ai trong số $$n - 1$$ giáo viên còn lại, ta có thể phân chia $$n$$ giáo viên thành 3 nhóm, sao cho mỗi nhóm có ít nhất một người và không có ai bầu chọn cho người trong cùng nhóm với mình.*

Khi đọc bài toán trên, chắc hẳn nhiều bạn đọc nghĩ đến việc mô hình hóa bài toán bằng một đồ thị có hướng gồm $$n$$ đỉnh, mỗi đỉnh biểu diễn một giáo viên và đỉnh $$A$$ kề với đỉnh $$B$$ nếu giáo viên được biểu diễn bởi đỉnh $$A$$ bầu cho giáo viên được biểu diễn bởi đỉnh $$B$$. Khi đó, ta sẽ có bài toán tô các đỉnh của đồ thị bằng ba màu, sao cho không có hai đỉnh nào cùng màu kề nhau.

![Đồ thị có hướng minh họa bài toán EP130 với n = 11](/public/pi/tap2-so05/figures/p130-do-thi-ep130.svg)

Cùng với cách trên, chắc hẳn cũng có rất nhiều bạn đọc nghĩ đến việc giải bài toán EP130 bằng phương pháp quy nạp theo $$n$$.

Bạn đọc hãy tự giải bài EP130 theo hướng thứ nhất nêu trên.

Dưới đây là lời giải theo hướng thứ hai cho bài EP130.

### Lời giải quy nạp của EP130

Trường hợp $$n = 3$$ hiển nhiên đúng.

Vì có $$n$$ phiếu bầu nên chắc chắn phải có một giáo viên, gọi là $$A$$, nhận được không quá một phiếu bầu. Nếu trong số $$n - 1$$ người còn lại, có giáo viên $$B$$ bầu cho $$A$$, thì ta tạm thời đổi phiếu bầu của $$B$$ thành bầu cho một giáo viên nào đó khác với $$A$$ và $$B$$. Khi đó, ta có nhóm $$n - 1$$ giáo viên thỏa mãn giả thiết quy nạp và vì thế, có thể chia $$n - 1$$ giáo viên đó thành 3 nhóm thỏa mãn yêu cầu đề bài. Giả sử $$A$$ bầu cho $$C$$ trong số $$n - 1$$ giáo viên đó. Do trong 3 nhóm vừa nêu chắc chắn phải có một nhóm không chứa $$B$$ và cũng không chứa $$C$$ nên ta chỉ việc xếp $$A$$ vào nhóm này là nhận được cách chia $$n$$ giáo viên thành 3 nhóm thỏa mãn yêu cầu đề bài.

Bài toán P130 là mở rộng của EP130 theo hướng tăng số người được bầu từ 1 thành $$n - 1$$ và đồng thời "lượng hóa" phiếu bầu bằng điểm số. Lúc này, việc mô hình hóa bài toán bằng đồ thị không còn khả thi và sử dụng chứng minh quy nạp như trên khó có thể giải được P130. Vì thế, để đạt được mục tiêu của việc "đặc biệt hóa", ta sẽ phải tìm các lời giải khác cho bài EP130. Một trong những lời giải có thể nghĩ tới trong trường hợp này là lời giải bằng phương pháp thuật toán.

Lời giải bằng thuật toán là lời giải chỉ ra cách xây dựng tường minh đối tượng thỏa mãn yêu cầu đề bài. Chứng minh sự tồn tại bằng cách như vậy được gọi là *chứng minh xây dựng*. Chứng minh xây dựng thường dài dòng, nhưng cũng chính vì vậy mà nó chứa đựng nhiều thông tin hơn. Các thuật toán thường có ý tưởng đơn giản, phù hợp với trực giác và suy luận thông thường trong cuộc sống. Phần phức tạp trong lời giải là phải chứng tỏ rằng thuật toán, mà ta xây dựng, tạo ra được đúng đối tượng mà đề bài yêu cầu.

### Lời giải thuật toán của EP130

Ta đánh số các giáo viên từ 1 đến $$n$$ và gọi $$S$$ là tập tất cả các giáo viên. Ban đầu, ta xuất phát với nhóm $$A = S$$, và biến đổi $$A$$ đến khi không có hai người nào trong $$A$$ bầu chọn nhau.

Ý tưởng của thuật toán đơn giản chỉ là: ta lần lượt xét các giáo viên theo thứ tự $$1, 2, \dots, n$$; nếu giáo viên $$i$$ bầu giáo viên nào đó trong cùng nhóm $$A$$ thì ta bỏ người này ra khỏi nhóm, tức là đổi $$A$$ thành $$A \setminus \{i\}$$. Bằng cách đó, ta sẽ nhận được một nhóm $$A$$ mà trong đó không hai giáo viên nào bầu chọn nhau. Dễ thấy, $$A \neq \varnothing$$ vì nếu ta loại cả $$n - 1$$ người đầu tiên khỏi $$A$$ thì người thứ $$n$$ sẽ được giữ lại.

Giả sử tập $$S \setminus A$$ gồm những giáo viên xếp theo thứ tự là $$g_1 < g_2 < \dots < g_k$$. Nếu ta tiếp tục thực hiện thuật toán nêu trên thì có thể chọn từ $$S \setminus A$$ một nhóm cũng có tính chất như $$A$$; khó khăn ở đây là: *làm sao để đảm bảo phần còn lại cũng có tính chất đó?*

Ta có nhận xét rằng, vào thời điểm khi giáo viên $$g_j$$ bị xét để loại khỏi $$A$$ thì

$$A = S \setminus \{g_1; g_2; \dots; g_{j-1}\}.$$

Từ đó suy ra $$g_j$$ không bầu ai trong số $$g_1, g_2, \dots, g_{j-1}$$. Nhận xét này gợi ý cho ta cách chọn nhóm $$B$$ như sau:

Đặt $$B = \{g_1; g_2; \dots; g_k\}$$ và lần lượt xét các giáo viên theo thứ tự từ lớn tới bé $$g_k, g_{k-1}, \dots, g_1$$. Nếu giáo viên $$g_j$$ bầu giáo viên nào đó trong cùng nhóm $$B$$ thì ta bỏ giáo viên này ra khỏi nhóm; tức là, đổi $$B$$ thành $$B \setminus \{g_j\}$$. Bằng cách này, ta sẽ nhận được một nhóm $$B \neq \varnothing$$, có tính chất như nhóm $$A$$.

Lấy $$C$$ là nhóm gồm các giáo viên còn lại, được xếp theo thứ tự $$g_{i_1} < g_{i_2} < \dots < g_{i_t}$$. Theo nhận xét trên thì một giáo viên bất kỳ thuộc $$C$$ sẽ không bầu cho giáo viên xếp trước, vì đã bị loại khỏi $$A$$ và đồng thời, không bầu cho giáo viên xếp sau, vì đã bị loại khỏi $$B$$. Vì vậy, $$C$$ cũng có tính chất như nhóm $$A$$.

Đến đây, chắc hẳn nhiều bạn đọc đã nghĩ ra lời giải cho bài P130. Lời giải của P130 chỉ là một cải tiến kỹ thuật nhỏ của lời giải thuật toán ở trên.

### Lời giải của P130

Ta đánh số các giáo viên từ 1 đến $$n$$ và gọi $$S$$ là tập tất cả các giáo viên. Ban đầu, ta xuất phát với nhóm $$A = S$$, và biến đổi $$A$$ đến khi $$A$$ thỏa mãn yêu cầu trong đề bài.

Ta lần lượt xét các giáo viên theo thứ tự $$1, 2, \dots, n$$; nếu tổng điểm mà giáo viên $$i$$ nhận được từ những giáo viên trong cùng nhóm $$A$$ lớn hơn $$\frac{2}{3}$$ tổng điểm của mình thì ta bỏ giáo viên $$i$$ ra khỏi nhóm; tức là, đổi $$A$$ thành $$A \setminus \{i\}$$. Bằng cách đó, ta sẽ nhận được một nhóm $$A \neq \varnothing$$ thỏa mãn yêu cầu đề bài.

Giả sử tập $$S \setminus A$$ gồm những giáo viên xếp theo thứ tự là $$g_1 < g_2 < \dots < g_k$$. Nếu ta tiếp tục thực hiện thuật toán nêu trên thì có thể chọn từ $$S \setminus A$$ một nhóm cũng có tính chất như $$A$$; khó khăn ở đây là: *làm sao để đảm bảo phần còn lại cũng có tính chất đó?*

Ta có nhận xét rằng, vào thời điểm khi giáo viên $$g_j$$ bị xét để loại khỏi $$A$$ thì

$$A = S \setminus \{g_1; g_2; \dots; g_{j-1}\}.$$

Từ đó suy ra tổng số điểm mà các giáo viên $$g_1, g_2, \dots, g_{j-1}$$ cho $$g_j$$ không quá $$\frac{1}{3}$$ tổng điểm của $$g_j$$.

Nhận xét này gợi ý cho ta cách chọn nhóm $$B$$ như sau:

Đặt $$B = \{g_1; g_2; \dots; g_k\}$$ và lần lượt xét các giáo viên theo thứ tự từ lớn tới bé $$g_k, g_{k-1}, \dots, g_1$$. Nếu tổng số điểm giáo viên $$g_j$$ nhận được từ những giáo viên trong cùng nhóm $$B$$ lớn hơn $$\frac{2}{3}$$ tổng điểm của $$g_j$$ thì ta loại giáo viên này ra khỏi nhóm; tức là, đổi $$B$$ thành $$B \setminus \{g_j\}$$. Bằng cách này, ta sẽ nhận được một nhóm $$B \neq \varnothing$$, có tính chất như nhóm $$A$$.

Lấy $$C$$ là nhóm gồm các giáo viên còn lại, được xếp theo thứ tự $$g_{i_1} < g_{i_2} < \dots < g_{i_t}$$. Theo nhận xét trên thì với một giáo viên $$g_{i_m}$$, $$m \in \{1; 2; \dots; t\}$$, bất kỳ thuộc $$C$$, do bị loại khỏi $$A$$ nên tổng số điểm mà những giáo viên xếp trước trong $$C$$ cho $$g_{i_m}$$ không quá $$\frac{1}{3}$$ tổng điểm của giáo viên này. Hơn nữa, do $$g_{i_m}$$ cũng bị loại khỏi $$B$$ nên tổng số điểm mà những giáo viên xếp sau trong $$C$$ cho $$g_{i_m}$$ cũng không quá $$\frac{1}{3}$$ tổng điểm của giáo viên này. Suy ra, tổng điểm mà $$g_{i_m}$$ nhận được từ các giáo viên trong nhóm $$C$$ không vượt quá $$\frac{2}{3}$$ tổng điểm mà giáo viên này đã nhận được. Vì vậy, $$C$$ cũng có tính chất như nhóm $$A$$.

Bài toán được giải hoàn toàn.
