---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "44–45"
lang: vi
permalink: /pi/tap6-so11/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán học trẻ của Ba Lan năm 2022 đăng trong số báo 7–8/2022.

**OC16.** Trong lớp của Marek có $$17$$ học sinh và tất cả đều làm một bài kiểm tra. Biết rằng điểm của Marek cao hơn $$17$$ điểm so với điểm trung bình của các học sinh còn lại trong lớp. Hỏi điểm của Marek cao hơn điểm trung bình của cả lớp là bao nhiêu?

*Lời giải.* Ta gọi điểm của Marek là $$m$$. Khi đó, điểm trung bình của tất cả $$16$$ học sinh còn lại là $$m - 17$$, do đó tổng điểm của họ là $$16(m - 17)$$. Như vậy tổng điểm thu được của cả lớp bằng

$$16(m - 17) + m = 17m - 16 \times 17 = 17(m - 16).$$

Do đó ta suy ra điểm trung bình của cả lớp là $$\frac{17(m - 16)}{17} = m - 16$$. Như vậy điểm của Marek cao hơn $$16$$ điểm so với điểm trung bình của cả lớp.

Ta cũng có thể giải cách thứ hai như sau. Nếu Marek chia bớt cho mỗi bạn còn lại trong lớp $$1$$ điểm thì điểm trung bình của $$16$$ bạn còn lại sẽ tăng lên $$1$$ điểm còn điểm trung bình của cả lớp không thay đổi. Trong khi đó điểm của Marek, sau khi giảm đi $$16$$ điểm, đúng bằng điểm trung bình của $$16$$ bạn còn lại, sau khi mỗi bạn nhận thêm $$1$$ điểm. Như vậy giá trị này cũng chính là điểm trung bình của cả lớp. Tức là điểm trung bình của cả lớp kém Marek $$16$$ điểm.

**OC17.** Giả sử mỗi ô vuông trong bảng dưới đây được điền một số nguyên dương từ $$1$$ đến $$17$$ sao cho:

– Các số được điền đôi một phân biệt;
– Tổng của các số trong mỗi cột đều bằng nhau và tổng các số ở hàng trên cùng gấp đôi tổng các số ở hàng dưới cùng.

Hỏi trong các số từ $$1$$ đến $$17$$, số nào không được điền vào bảng? Vì sao?

| | | | | | | | |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |

*Lời giải.* Gọi $$n$$ là số không xuất hiện trong bảng. Khi đó tổng các số trong bảng là $$1 + 2 + \dots + 17 - n = 153 - n$$. Từ giả thiết, ta suy ra tổng các số trong bảng phải chia hết cho $$3$$ và $$8$$. Như vậy $$153 - n$$ chia hết cho $$24$$. Chỉ có duy nhất một giá trị $$n = 9$$ thỏa mãn.

Có nhiều cách để điền các số $$1 \le n \le 17, n \ne 9$$ vào bảng thỏa mãn tất cả các điều kiện trong đầu bài. Chẳng hạn, ta điền như sau:

| 17 | 16 | 3 | 14 | 13 | 12 | 11 | 10 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 2 | 15 | 4 | 5 | 6 | 7 | 8 |

**OC18.** Các điểm $$K, L, M$$ lần lượt nằm trên các cạnh $$BC, CA, AB$$ của tam giác đều $$ABC$$ và thỏa mãn các điều kiện sau:

$$KM = LM, \quad \angle KML = 90^\circ \quad \text{và} \quad AM = BK.$$

Chứng minh rằng $$\angle CKL = 90^\circ$$.

*Lời giải.*

![Hình minh họa bài toán OC18](/public/pi/tap6-so11/figures/fig33-oc18.svg)

Lấy điểm $$N$$ trên cạnh $$AC$$ sao cho $$AM = BK = CN$$ như hình bên trên. Từ đó ta có $$BM = CK = AN$$, vì vậy các tam giác $$AMN, BKM, CNK$$ bằng nhau (cạnh–góc–cạnh) và do đó tam giác $$KMN$$ đều.

Từ việc tam giác $$KMN$$ đều, kết hợp với giả thiết $$KM = LM$$ ta suy ra tam giác $$NML$$ cân tại $$M$$. Hơn nữa ta có $$\angle LMN = 90^\circ - 60^\circ = 30^\circ$$. Vì vậy, $$\angle NLM = \frac{180^\circ - 30^\circ}{2} = 75^\circ$$. Ta nhận được $$\angle CLK = \angle NLM - \angle KLM = 75^\circ - 45^\circ = 30^\circ$$. Từ đây ta suy ra $$\angle CKL = 180^\circ - 30^\circ - 60^\circ = 90^\circ$$.

*Nhận xét.* Giả thiết $$\angle KML = 90^\circ$$ có thể thay bằng điều kiện yếu hơn là $$\angle KML \ne 60^\circ$$. Thực vậy, khi đó $$L \ne N$$ và vẫn lý luận như trên ta cũng nhận được tam giác $$NML$$ cân tại $$M$$. Do đó

$$\angle CLK = \angle NLM - \angle KLM = \frac{180^\circ - \angle NML}{2} - \frac{180^\circ - \angle NML - 60^\circ}{2} = 30^\circ.$$

Như vậy ta vẫn nhận được $$\angle CKL = 90^\circ$$.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học Trẻ của Canada năm học 2022. Các bài toán này phù hợp với trình độ học sinh năm cuối cấp Trung học cơ sở.

**OC25.** Cho $$ABC$$ là tam giác nhọn nội tiếp đường tròn $$\Gamma$$. Đường thẳng qua $$A$$ vuông góc với $$BC$$ cắt $$\Gamma$$ tại $$D$$, và đường thẳng qua $$B$$ vuông góc với $$AC$$ cắt $$\Gamma$$ tại $$E$$. Chứng minh rằng nếu $$AB = DE$$, thì $$\angle ACB = 60^\circ$$.

**OC26.** Giả sử bạn có vô hạn các hình chữ $$T$$ (bao gồm bốn hình vuông cạnh $$1$$) như trong hình vẽ, và một bảng ô vuông cỡ $$n \times n$$. Bạn được phép đặt một số hình trên bảng (có thể xoay chúng), miễn là không có hai hình nào chồng lên nhau và không có hình nào vượt ra khỏi bảng.

![Hình chữ T gồm 4 ô vuông cạnh 1](/public/pi/tap6-so11/figures/fig34-oc26.svg)

Với những giá trị nào của $$n$$ thì bạn có thể phủ toàn bộ bảng?

**OC27.** Giả sử rằng các số thực $$a$$ và $$b$$ thỏa mãn

$$ab + \sqrt{ab + 1} + \sqrt{a^2 + b}\sqrt{b^2 + a} = 0.$$

Tìm giá trị của biểu thức

$$S = a\sqrt{b^2 + a} + b\sqrt{a^2 + b}.$$
