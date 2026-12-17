---
layout: pi_article
issue_slug: "tap8-so10"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P811–P819)"
pages: "27–36"
lang: vi
permalink: /pi/tap8-so10/giai-bai-ky-truoc-p811-p819/
---

## P811. *(Mức B)*

Trên bảng có $$23$$ số nguyên dương liên tiếp. Bạn Pi xóa đi một số, và nhận thấy, tổng các số còn lại bằng $$2024$$. Hỏi bạn Pi đã xóa đi số nào?

### Lời giải

Giả sử $$23$$ số nguyên dương liên tiếp có trên bảng là $$n, n + 1, \dots, n + 22$$, với $$n$$ là một số nguyên dương.

Gọi $$S$$ là tổng của $$23$$ số nêu trên; ta có

$$S = 23n + (1 + 2 + \cdots + 22) = 23n + 253. \qquad (1)$$

Tiếp theo, có thể giải bài toán theo hai cách sau:

- **Cách 1** *(của bạn Vũ Hoàng Sơn, lớp 8A, trường THCS Văn Lang, Tp. Việt Trì, tỉnh Phú Thọ).*

Giả sử $$n + a$$, với $$a$$ là một số tự nhiên thuộc tập hợp $$\{0; 1; \dots; 22\}$$, là số Pi đã xóa.

Khi đó, theo $$(1)$$ và giả thiết của bài ra, ta có:

$$2024 = S - (n + a) = 22n + 253 - a.$$

Suy ra, $$a + 1771 = 22n$$. $$\qquad (2)$$

Từ đó, vì $$22n$$ là một số chẵn, chia hết cho $$11$$, nên $$a + 1771$$ là một số chẵn, chia hết cho $$11$$. Mà $$1771$$ là số lẻ, chia hết cho $$11$$, nên $$a$$ là số lẻ, chia hết cho $$11$$. Từ đây, do $$a \in \{0; 1; \dots; 22\}$$, suy ra $$a = 11$$. Thế giá trị này của $$a$$ vào $$(2)$$, ta tìm được $$n = 81$$. Do đó

$$n + a = 81 + 11 = 92.$$

Vậy, số Pi đã xóa là $$92$$.

- **Cách 2** *(của bạn Đỗ Hoàng Yến Phương, lớp 11T2, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp).*

Theo giả thiết, $$2024$$ là tổng của $$22$$ số nào đó, trong $$23$$ số nêu trên. Vì thế

$$S - (n + 22) \le 2024 \le S - n. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta được:

$$22n + 231 \le 2024 \le 22n + 253;$$

suy ra, $$80,5 \le n \le 81,5$$. Từ đây, do $$n$$ là số nguyên dương, nên $$n = 81$$.

Vì thế, $$S = 23 \cdot 81 + 253 = 2116$$.

Do đó, số Pi đã xóa là: $$2116 - 2024 = 92$$.

### Bình luận và Nhận xét

1. Hai cách giải trên đây thể hiện hai cách tiếp cận tự nhiên, khi tìm lời giải cho bài đã ra. *Một câu hỏi dành cho bạn đọc: Ý tưởng của hai cách tiếp cận đó là gì?*
2. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có hai lời giải sai, do người giải bài đã mắc một trong các lỗi sau:
   - Mới giải được bài toán trong một trường hợp riêng, do người giải bài đưa ra;
   - Thực hiện sai một số tính toán.

Cùng với hai lời giải sai nêu trên, còn có một lời giải không hoàn chỉnh, do người giải bài chưa chứng minh một khẳng định quan trọng trong lời giải.

*Nguyễn Khắc Minh*

---

## P812. *(Mức B)*

Tìm các số nguyên $$m$$, để

$$m^3 + 3m^2 + 2m$$

là một số chính phương.

### Lời giải *(dựa theo cách giải của một bạn học sinh cấp THCS)*

Đặt $$A = m^3 + 3m^2 + 2m$$.

Theo bài ra, ta cần tìm tất cả các số nguyên $$m$$, sao cho $$A$$ là một số chính phương.

Ta có:

$$A = m(m^2 + 3m + 2) = m(m + 1)(m + 2). \qquad (*)$$

Từ đó suy ra, nếu $$m \in \{-2; -1; 0\}$$, thì $$A = 0$$, là một số chính phương.

Xét $$m \notin \{-2; -1; 0\}$$.

Khi đó, $$m, m + 1, m + 2$$ là ba số nguyên khác $$0$$ liên tiếp. Vì thế, ba số đó là ba số nguyên cùng dấu (do với $$a, b$$ là hai số nguyên trái dấu tùy ý, $$\lvert a - b \rvert \ge 2$$).

Do đó, nếu $$m$$ là số nguyên âm thì $$m + 1, m + 2$$ cũng là các số nguyên âm. Kết hợp điều này với $$(*)$$, suy ra $$A$$ là một số nguyên âm. Vì thế, $$A$$ không là số chính phương.

Với $$m$$ là số nguyên dương, do $$m + 1, m + 2$$ cũng là các số nguyên dương, và do

$$(m + 1, m(m + 2)) = (m + 1, (m + 1)^2 - 1) = (m + 1, 1) = 1,$$

nên từ $$(*)$$ suy ra, $$A$$ là số chính phương chỉ khi $$m(m + 2)$$ là số chính phương. Tuy nhiên, điều này không thể có, do

$$m^2 < m(m + 2) < (m + 1)^2,$$

với mọi $$m \in \mathbb{N}^*$$.

Vì vậy, với mọi $$m \in \mathbb{N}^*$$, $$A$$ không là số chính phương.

Vậy, tất cả các số nguyên $$m$$ thỏa mãn yêu cầu đề bài là: $$m = -2, m = -1$$ và $$m = 0$$.

### Bình luận và Nhận xét

1. Ở Lời giải trên, ta đã sử dụng kết quả rất cơ bản dưới đây, liên quan đến số chính phương (kết quả này đã từng được đề cập ở Mục Giải bài kì trước của Tạp chí Pi, các số trước đây):

> **Kết quả 1.** *Với $$a, b$$ là hai số nguyên dương nguyên tố cùng nhau, tích $$ab$$ là số chính phương khi và chỉ khi cả $$a$$ và $$b$$ đều là số chính phương.*

Có thể dễ dàng chứng minh kết quả trên, bằng cách sử dụng phân tích chuẩn của một số nguyên dương. Vì vậy, với các bạn đọc chưa biết kết quả trên, các bạn hãy tự chứng minh kết quả đó, xem như một bài tập về nhà.

Kết quả 1\* dưới đây là một khái quát hiển nhiên của Kết quả 1:

> **Kết quả 1\*.** *Cho $$n$$ là số nguyên tùy ý lớn hơn $$1$$; và cho $$a_1, a_2, \dots, a_n$$ là $$n$$ số nguyên dương tùy ý, đôi một nguyên tố cùng nhau. Khi đó, tích $$a_1 a_2 \dots a_n$$ là số chính phương khi và chỉ khi $$a_i$$ là số chính phương, với mọi $$i = 1, 2, \dots, n$$.*

Một hệ quả đơn giản của Kết quả 1 là kết quả sau:

> **Kết quả 2.** *Tích của ba số nguyên khác $$0$$ liên tiếp tùy ý là một số không chính phương.*

Kết quả 2 là một kết quả quen thuộc đối với các học sinh khá, giỏi Toán, được học phần Số học một cách căn cơ, bài bản, ở cấp THCS.

2. Lời giải trên đây cho thấy, có thể coi bài đã ra là một dạng phát biểu khác của Kết quả 2 nêu trên.
3. Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có bốn lời giải sai, do người giải bài đã mắc một trong các lỗi sau:
   - Các lập luận trong lời giải vừa thừa, vừa thiếu, không có tính kết nối logic để dẫn đến các khẳng định mang tính then chốt trong lời giải;
   - *Quan niệm sai* rằng, $$0$$ không phải là số chính phương;
   - *Ngộ nhận* rằng, nếu tích $$ab$$ là số nguyên và $$a$$ là số nguyên, thì $$b$$ cũng là số nguyên;
   - *Ngộ nhận* rằng, nếu $$a, b, c$$ là các số nguyên phân biệt, có ước chung lớn nhất bằng $$1$$, thì tích $$abc$$ là số chính phương khi và chỉ khi tích đó bằng $$0$$. ($$a = 1, b = 3$$ và $$c = 27$$ là một phản ví dụ cho khẳng định vừa nêu trên.)

*Lưu Thị Thanh Hà*

---

## P813. *(Mức B)*

Có $$9$$ bạn học sinh đứng thành một vòng tròn. Cô giáo muốn phát cho mỗi bạn một lá cờ, màu xanh hoặc màu đỏ, sao cho không có hai bạn liên tiếp nào cùng cầm cờ đỏ, và không có ba bạn liên tiếp nào cùng cầm cờ xanh. Hỏi cô giáo có bao nhiêu cách phát cờ cho các bạn? *(Hai cách phát cờ được coi là khác nhau, nếu tồn tại một bạn học sinh cầm cờ màu khác nhau ở hai cách đó.)*

### Lời giải *(phỏng theo ý giải của bạn Võ Hải Yến, lớp 12H, trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp)*

Bắt đầu từ một bạn học sinh tùy ý, lần lượt theo chiều kim đồng hồ, ký hiệu $$9$$ bạn học sinh bởi $$A_1, A_2, \dots, A_9$$.

Ký hiệu mỗi bạn học sinh cầm cờ xanh bởi X, và mỗi bạn học sinh cầm cờ đỏ bởi Đ.

Ta gọi một nhóm các bạn đứng liên tiếp nhau theo vòng tròn là một *"cụm"*; thứ tự của các bạn trong một cụm được tính theo chiều quay của kim đồng hồ.

Để mô tả một cụm, ta sẽ liệt kê liên tiếp các bạn thuộc cụm, lần lượt từ bạn đầu tiên đến bạn cuối cùng. Chẳng hạn, để mô tả cụm gồm các bạn $$A_2, A_3$$ ta viết $$A_2A_3$$, hay để mô tả cụm gồm ba bạn, bạn đầu tiên cầm cờ đỏ, bạn thứ hai cầm cờ xanh, và bạn cuối cùng cầm cờ đỏ, ta viết ĐXĐ, ...

Hai cụm được gọi là *rời nhau*, nếu không có học sinh nào thuộc đồng thời hai cụm đó.

Dưới đây, để tránh phải diễn đạt dài dòng, ta gọi mỗi cách phát cờ của cô giáo cho $$9$$ bạn học sinh, đảm bảo thỏa mãn các yêu cầu của đề bài, là một *lượt phát cờ*.

Nhận thấy, sau một lượt phát cờ tùy ý của cô giáo, trên vòng tròn sẽ hình thành các cụm ĐXX, hoặc ĐX, đôi một rời nhau.

Do $$9$$ và $$3$$ không chia hết cho $$2$$, nên sau một lượt phát cờ tùy ý của cô giáo, chỉ có thể xảy ra một trong hai bố cục sau:

- Bố cục 1: Trên vòng tròn có ba cụm ĐXX đôi một rời nhau;
- Bố cục 2: Trên vòng tròn có một cụm ĐXX và ba cụm ĐX, đôi một rời nhau.

Như vậy, ứng với một cách phát cờ của cô giáo, ta sẽ có một cách phân chia $$9$$ bạn thành ba cụm đôi một rời nhau, mỗi cụm có ba bạn, hoặc thành bốn cụm đôi một rời nhau, gồm một cụm ba bạn và ba cụm hai bạn. Ngược lại, ứng với mỗi cách phân chia vừa nêu, ta sẽ có một cách phát cờ của cô giáo.

Do đó, số cách phát cờ của cô giáo chính bằng số cách phân chia nói trên. $$\qquad (1)$$

Nhận thấy, có ba cách phân chia $$9$$ bạn thành ba cụm đôi một rời nhau, mỗi cụm có ba bạn; đó là:

- Cách 1: $$A_1A_2A_3, A_4A_5A_6, A_7A_8A_9$$;
- Cách 2: $$A_2A_3A_4, A_5A_6A_7, A_8A_9A_1$$;
- Cách 3: $$A_3A_4A_5, A_6A_7A_8, A_9A_1A_2$$.

Tiếp theo, để phân chia $$9$$ bạn thành bốn cụm đôi một rời nhau, gồm một cụm ba bạn và ba cụm hai bạn, ta thực hiện liên tiếp hai bước sau:

- Bước 1: Tạo ra một cụm ba bạn;
- Bước 2: Bắt đầu từ bạn đứng ngay bên trái bạn cuối cùng của cụm ba bạn nêu trên, lần lượt, theo chiều quay của kim đồng hồ, tạo ra các cụm hai bạn, đôi một rời nhau. (Ta quy ước tất cả các bạn đều đứng quay mặt vào tâm của vòng tròn.)

Rõ ràng, ứng với một cách thực hiện bước 1, ta có đúng một cách thực hiện bước 2. Do vậy, số cách thực hiện liên tiếp hai bước nêu trên chính bằng số cách thực hiện bước 1. $$\qquad (2)$$

Hiển nhiên, số cách thực hiện bước 1 chính bằng số cách chọn bạn đầu tiên của cụm ba bạn. Vì thế, do có $$9$$ bạn, và bạn nào cũng có thể được chọn làm bạn đầu tiên của cụm ba bạn, nên có $$9$$ cách thực hiện bước 1. $$\qquad (3)$$

Từ $$(2)$$ và $$(3)$$ suy ra, có tất cả $$9$$ cách phân chia $$9$$ bạn thành bốn cụm đôi một rời nhau, gồm một cụm ba bạn và ba cụm hai bạn.

Như vậy, có tất cả $$3 + 9 = 12$$ cách phân chia $$9$$ bạn thành ba cụm đôi một rời nhau, mỗi cụm có ba bạn, hoặc thành bốn cụm đôi một rời nhau, gồm một cụm ba bạn và ba cụm hai bạn.

Vì vậy, theo $$(1)$$, cô giáo có tất cả $$12$$ cách phát cờ cho $$9$$ bạn.

### Bình luận và Nhận xét

1. Để tạo điều kiện thuận lợi cho việc theo dõi lời giải của đông đảo đối tượng bạn đọc, đồng thời nhằm giúp các bạn học sinh THCS hình thành, củng cố tư duy "đếm" và phương pháp suy luận trong việc "đếm", Lời giải trên đây đã được trình bày tỉ mỉ, chi tiết hơn mức cần thiết.
2. Trong số các bạn đã gửi lời giải cho bài toán tới Tạp chí, có một bạn đã giải bài ra bằng cách liệt kê tất cả các cách phát cờ của cô giáo. Do trong lời giải vừa nêu, các cách phát cờ được mô tả một cách rất thiếu rõ ràng, nên lời giải đó không được coi là lời giải đúng.

*Nguyễn Khắc Minh*

---

## P814. *(Mức B)*

Cho $$a, b, c$$ là các số thực dương, thỏa mãn $$ab + bc + ca = 1$$. Chứng minh rằng

$$\frac{1}{2}(a^2 + b^2 + c^2 + 1) \ge \frac{1}{\left(a + \sqrt{a^2 + 1}\right)^2} + \frac{1}{\left(b + \sqrt{b^2 + 1}\right)^2} + \frac{1}{\left(c + \sqrt{c^2 + 1}\right)^2} \ge 1.$$

### Lời giải *(dựa theo ý giải của hầu hết các lời giải Tạp chí đã nhận được từ bạn đọc)*

Dễ thấy, $$\sqrt{a^2 + 1} \neq a$$ do đó

$$\frac{1}{a + \sqrt{a^2 + 1}} = \frac{\sqrt{a^2 + 1} - a}{\left(\sqrt{a^2 + 1} + a\right)\left(\sqrt{a^2 + 1} - a\right)} = \sqrt{a^2 + 1} - a;$$

suy ra

$$\frac{1}{\left(a + \sqrt{a^2 + 1}\right)^2} = \left(\sqrt{a^2 + 1} - a\right)^2. \qquad (1)$$

Do $$ab + bc + ca = 1$$, nên

$$\sqrt{a^2 + 1} = \sqrt{a^2 + ab + bc + ca} = \sqrt{(a + b)(a + c)}.$$

Vì thế, với lưu ý $$a, b, c > 0$$, theo bất đẳng thức Cauchy–Schwarz và bất đẳng thức trung bình cộng – trung bình nhân, ta có:

$$a + \sqrt{bc} \le \sqrt{a^2 + 1} \le \frac{(a + b) + (a + c)}{2} = a + \frac{b + c}{2};$$

suy ra

$$0 < \sqrt{bc} \le \sqrt{a^2 + 1} - a \le \frac{b + c}{2}.$$

Do đó

$$bc \le \left(\sqrt{a^2 + 1} - a\right)^2 \le \frac{(b + c)^2}{4}. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, suy ra

$$bc \le \frac{1}{\left(a + \sqrt{a^2 + 1}\right)^2} \le \frac{(b + c)^2}{4}. \qquad (3)$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được:

$$ca \le \frac{1}{\left(b + \sqrt{b^2 + 1}\right)^2} \le \frac{(c + a)^2}{4}, \qquad (4)$$

$$ab \le \frac{1}{\left(c + \sqrt{c^2 + 1}\right)^2} \le \frac{(a + b)^2}{4}. \qquad (5)$$

Cộng các bất đẳng thức kép $$(3), (4), (5)$$, vế theo vế, và sử dụng giả thiết $$ab + bc + ca = 1$$, ta thu được bất đẳng thức kép cần chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Bài đã ra là một bài toán rất cơ bản của phần Bất đẳng thức.
2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều là lời giải đúng.

*Võ Quốc Bá Cẩn*

---

## P815. *(Mức B)*

Cho hai đường tròn $$(O_1)$$ và $$(O_2)$$ cắt nhau tại $$A, B$$. Qua $$B$$, kẻ một đường thẳng $$d$$ bất kỳ, cắt $$(O_1)$$ và $$(O_2)$$, tương ứng, tại các điểm $$M$$ và $$N$$ ($$d$$ không trùng với $$AB$$, và $$M, N$$ khác $$B$$). Đường thẳng, đi qua $$A$$ và trung điểm của $$MN$$, cắt đường tròn ngoại tiếp tam giác $$AMN$$ tại điểm thứ hai $$X$$, khác $$A$$. Chứng minh rằng, khi $$d$$ thay đổi, nhưng luôn đi qua $$B$$ và không trùng với $$AB$$, thì $$\dfrac{XM}{XN}$$ không đổi.

### Lời giải *(dựa theo Đáp án do BBT Tạp chí cung cấp)*

![Hình 1 bài P815](/public/pi/tap8-so10/figures/fig12-p815-hinh1.svg)

*Hình 1.*

![Hình 2 bài P815](/public/pi/tap8-so10/figures/fig13-p815-hinh2.svg)

*Hình 2.*

Do $$(O_1)$$ và $$(O_2)$$ cắt nhau tại $$A, B$$, nên $$O_1O_2$$ là trung trực của $$AB$$. Do đó:

- Nếu điểm $$B$$ nằm giữa hai điểm $$M, N$$ (xem Hình 1), thì

$$\angle AMN = \angle AMB = \frac{1}{2}\angle AO_1B = \angle AO_1O_2;$$

$$\angle ANM = \angle ANB = \frac{1}{2}\angle AO_2B = \angle AO_2O_1.$$

- Nếu điểm $$M$$ nằm giữa hai điểm $$N, B$$ (xem Hình 2), thì

$$\angle AMN = 180^\circ - \angle AMB = \frac{1}{2}\angle AO_1B = \angle AO_1O_2;$$

$$\angle ANM = \angle ANB = \frac{1}{2}\angle AO_2B = \angle AO_2O_1.$$

![Hình 3 bài P815](/public/pi/tap8-so10/figures/fig14-p815-hinh3.svg)

*Hình 3.*

- Nếu điểm $$N$$ nằm giữa hai điểm $$B, M$$ (xem Hình 3), thì

$$\angle AMN = \angle AMB = \frac{1}{2}\angle AO_1B = \angle AO_1O_2;$$

$$\angle ANM = 180^\circ - \angle ANB = \frac{1}{2}\angle AO_2B = \angle AO_2O_1.$$

Vì vậy, với mọi vị trí của đường thẳng $$d$$, thỏa mãn yêu cầu đề bài, ta luôn có:

$$\triangle AMN \sim \triangle AO_1O_2 \text{ (g.g.)};$$

suy ra,

$$\frac{AN}{AM} = \frac{AO_2}{AO_1}. \qquad (1)$$

Gọi $$I$$ là giao điểm của $$AX$$ và $$MN$$; theo giả thiết, $$I$$ là trung điểm của $$MN$$.

Vì $$AMXN$$ là tứ giác nội tiếp, có hai đường chéo cắt nhau tại $$I$$, nên

$$\angle XMI = \angle XMN = \angle XAN = \angle NAI,$$

$$\angle MXI = \angle MXA = \angle MNA = \angle ANI.$$

Suy ra, $$\triangle XMI \sim \triangle NAI \text{ (g.g.)}$$; do đó,

$$\frac{XM}{NA} = \frac{MI}{AI}. \qquad (2)$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được $$\triangle XNI \sim \triangle MAI$$; và do đó,

$$\frac{MA}{XN} = \frac{AI}{NI}. \qquad (3)$$

Từ $$(2)$$ và $$(3)$$, với lưu ý $$I$$ là trung điểm $$MN$$, ta có

$$\frac{XM}{NA} \cdot \frac{MA}{XN} = \frac{MI}{AI} \cdot \frac{AI}{NI} = 1$$

suy ra,

$$\frac{XM}{XN} = \frac{AN}{AM}. \qquad (4)$$

Từ $$(1)$$ và $$(4)$$, ta có $$\dfrac{XM}{XN} = \dfrac{AO_2}{AO_1}$$.

Từ đó, do $$A, O_1, O_2$$ là các điểm cố định, suy ra tỷ số $$\dfrac{XM}{XN}$$ là một hằng số, khi đường thẳng $$d$$ quay quanh điểm $$B$$ và không trùng với $$AB$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Có thể chứng minh tam giác $$AMN$$ và tam giác $$AO_1O_2$$ đồng dạng cùng hướng một cách ngắn gọn, nhờ sử dụng góc định hướng. Tuy nhiên, nhằm tạo điều kiện thuận lợi cho việc theo dõi của đông đảo đối tượng bạn đọc, ở Lời giải trên, chúng tôi không trình bày cách chứng minh vừa nêu.
2. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

*Hạ Vũ Anh*

---

## P816. *(Mức B)*

Cho $$m, n$$ là các số nguyên dương, sao cho $$n$$ chia hết cho $$m$$. Chứng minh rằng, với mỗi số nguyên $$a$$, ta có:

$$(a, m) = ((a, n), m).$$

*($$(x, y)$$ ký hiệu ước chung lớn nhất của hai số nguyên $$x, y$$.)*

### Lời giải *(của bạn Nguyễn Thanh Tuấn, lớp 10, trường THPT chuyên Nguyễn Bỉnh Khiêm, tỉnh Quảng Nam)*

Nhắc lại rằng, với $$x, y, z$$ là ba số nguyên, $$(x, y, z)$$ ký hiệu ước chung lớn nhất của ba số đó.

Vì $$m$$ là số nguyên dương, và $$n$$ chia hết cho $$m$$, nên $$(n, m) = m$$.

Do đó, với mỗi số nguyên $$a$$, ta có:

$$((a, n), m) = (a, n, m) = (a, (n, m)) = (a, m).$$

Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Ở Lời giải trên, ta đã sử dụng (không chứng minh) tính chất rất cơ bản và rất đơn giản dưới đây của ước chung lớn nhất:
   *"Cho $$n$$ là một số nguyên tùy ý, lớn hơn $$2$$, và cho $$a_1, a_2, \dots, a_n$$ là $$n$$ số nguyên tùy ý. Khi đó*
   $$(a_1, a_2, \dots, a_{n-2}, a_{n-1}, a_n) = (a_1, a_2, \dots, a_{n-2}, (a_{n-1}, a_n)).$$*"*

   Với các bạn đọc chưa biết tính chất nêu trên, các bạn hãy tự chứng minh tính chất đó, xem như một bài tập về nhà. *(Gợi ý: Sử dụng định nghĩa ước chung lớn nhất của các số nguyên.)*
2. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

*Nguyễn Khắc Minh*

---

*Lời Tòa soạn.* Do sơ suất kỹ thuật, trong đề bài của bài **P817**, đã in ở Mục Thách thức kỳ này của Tạp chí Pi, số 6.2024 (trang 27), đa thức $$P(x) = x^3 + ax^2 + bx - 1$$ đã bị *in nhầm* thành

$$P(x) = x^3 + ax + bx - 1.$$

Tạp chí chân thành cáo lỗi cùng tất cả bạn đọc!

Bài P817, như đã in nhầm, là một bài toán giải được, và không tầm thường. Tạp chí đã nhận được các lời giải của bạn đọc cho bài P817 đã in. Cùng với đó, Tạp chí cũng đã nhận được các lời giải của bạn đọc cho phương án nguyên bản của bài P817.

Vì những điều nêu trên, Ban biên tập Tạp chí quyết định:

- Công bố lời giải của cả hai bài toán, bài P817 như đã in và bài P817 sau sửa lỗi in ấn (P817\*).
- Công nhận các lời giải của bạn đọc cho bài P817\* là lời giải hợp lệ.

## P817. *(Mức A)*

Tìm tất cả các số nguyên dương $$d$$, sao cho tồn tại các số nguyên $$a, b$$, để $$1 + \sqrt{d}$$ là nghiệm của đa thức

$$P(x) = x^3 + ax + bx - 1.$$

### Lời giải *(của người chấm bài)*

Vì mỗi số nguyên đều có thể viết dưới dạng tổng của hai số nguyên, nên bài đã ra có thể được phát biểu dưới dạng *tương đương* sau:

*"Tìm tất cả các số nguyên dương $$d$$, sao cho tồn tại số nguyên $$m$$, để $$1 + \sqrt{d}$$ là nghiệm của đa thức*

$$P(x) = x^3 + mx - 1.$$*"*

Giả sử $$d$$ là số nguyên dương thỏa mãn yêu cầu vừa nêu trên.

Khi đó, sẽ có số nguyên $$m$$, sao cho

$$(1 + \sqrt{d})^3 + m(1 + \sqrt{d}) - 1 = 0. \qquad (1)$$

Ta có:

$$(1) \Leftrightarrow (d + m + 3)\sqrt{d} + 3d + m = 0. \qquad (2)$$

Do $$d$$ là số nguyên dương, nên $$\sqrt{d}$$ hoặc là số nguyên dương, hoặc là số vô tỷ.

Nếu $$\sqrt{d}$$ là số nguyên dương, thì $$1 + \sqrt{d}$$ cũng là số nguyên dương. Vì thế, do $$m$$ là số nguyên, nên từ $$(1)$$ suy ra $$1 + \sqrt{d}$$ là một ước dương của $$1$$. Do đó, $$1 + \sqrt{d} = 1$$; suy ra, $$d = 0$$, là điều vô lý (vì $$d$$ là số dương). Điều vô lý này cho thấy, $$\sqrt{d}$$ là số vô tỷ.

Do $$\sqrt{d}$$ là số vô tỷ, và $$m, d$$ là các số nguyên, nên từ $$(2)$$ suy ra

$$d + m + 3 = 3d + m = 0.$$

Dẫn tới, $$d = \dfrac{3}{2}$$ là điều vô lý (do $$d$$ là số nguyên). Điều vô lý này cho thấy, không có số nguyên dương $$d$$ thỏa mãn yêu cầu đề bài.

## P817\*. *(Mức A)*

Tìm tất cả các số nguyên dương $$d$$, sao cho tồn tại các số nguyên $$a, b$$, để $$1 + \sqrt{d}$$ là nghiệm của đa thức

$$P(x) = x^3 + ax^2 + bx - 1.$$

### Lời giải *(của người chấm bài)*

- Giả sử $$d$$ là số nguyên dương thỏa mãn yêu cầu đề bài.

Khi đó, sẽ có các số nguyên $$a, b$$, sao cho

$$(1 + \sqrt{d})^3 + a(1 + \sqrt{d})^2 + b(1 + \sqrt{d}) - 1 = 0. \qquad (1^*)$$

Ta có:

$$(1^*) \Leftrightarrow (d + 2a + b + 3)\sqrt{d} + (a + 3)d + a + b = 0. \qquad (2^*)$$

Do $$d$$ là số nguyên dương, nên $$\sqrt{d}$$ hoặc là số nguyên dương, hoặc là số vô tỷ.

Nếu $$\sqrt{d}$$ là số nguyên dương, thì $$1 + \sqrt{d}$$ cũng là số nguyên dương. Vì thế, do $$a, b$$ là số nguyên, nên từ $$(1^*)$$ suy ra $$1 + \sqrt{d}$$ là một ước dương của $$1$$. Do đó, $$1 + \sqrt{d} = 1$$ suy ra, $$d = 0$$, là điều vô lý (vì $$d$$ là số dương). Điều vô lý này cho thấy, $$\sqrt{d}$$ là số vô tỷ.

Do $$\sqrt{d}$$ là số vô tỷ, và $$a, b, d$$ là các số nguyên, nên từ $$(2^*)$$ suy ra

$$d + 2a + b + 3 = (a + 3)d + a + b = 0.$$

Dẫn tới

$$(a + 2)d - a - 3 = 0, \quad \text{hay} \quad (a + 2)d = a + 3. \qquad (3^*)$$

Từ $$(3^*)$$, hiển nhiên suy ra, $$a \neq -2$$ (vì nếu $$a = -2$$ thì sẽ có $$0 = 1$$, là điều vô lý). Vì vậy, từ $$(3^*)$$ ta có:

$$d = \frac{a + 3}{a + 2} = 1 + \frac{1}{a + 2}.$$

Từ đó, do $$d$$ là số nguyên dương và $$a$$ là số nguyên, suy ra, $$a + 2$$ là ước của $$1$$ và $$\dfrac{1}{a + 2} \neq -1$$. Do đó, $$a + 2 = 1$$; suy ra, $$d = 2$$.

- Ngược lại, với $$d = 2$$, dễ thấy, bộ ba số $$d = 2, a = -1, b = -3$$ thỏa mãn $$(2^*)$$; và do đó, bộ ba số này thỏa mãn $$(1^*)$$. Vì vậy, $$1 + \sqrt{2}$$ là nghiệm của đa thức

$$P(x) = x^3 - x^2 - 3x - 1.$$

- Vậy, $$d = 2$$ là số nguyên dương duy nhất thỏa mãn yêu cầu đề bài.

### Bình luận và Nhận xét

1. Trong các lời giải trên, ta đã sử dụng (không chứng minh) kết quả rất cơ bản và quen biết sau:
   *"Với $$n$$ là số nguyên dương, $$\sqrt{n}$$ hoặc là số nguyên dương, hoặc là số vô tỷ."*
   Với các bạn đọc chưa biết kết quả nêu trên, các bạn hãy tự chứng minh kết quả đó, xem như một bài tập về nhà. *(Gợi ý: Sử dụng phương pháp phản chứng.)*
2. Các lời giải trên đây cho thấy, cả hai bài toán, P817 và P817\*, đều là các bài tập ở mức cơ bản, rất phù hợp cho việc bồi dưỡng học sinh khá, giỏi Toán các lớp cuối cấp THCS.
3. Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc (cho bài P817, cũng như cho bài P817\*) đều là lời giải đúng. Tuy nhiên, hầu hết các lời giải trong số này đều dài dòng, cồng kềnh, khá phức tạp.

*Nguyễn Khắc Minh*

---

## P818. *(Mức A)*

Cho các số thực không âm $$a, b, c$$, thỏa mãn $$a^2 + b^2 + c^2 = 3$$. Chứng minh rằng

$$\sqrt{a + b} + \sqrt{b + c} + \sqrt{c + a} \ge 2\sqrt{a + b + c}.$$

### Lời giải *(dựa theo lời giải của bạn Vũ Hoàng Sơn, lớp 8A, trường THCS Văn Lang, Tp. Việt Trì, tỉnh Phú Thọ, và bạn Đỗ Viết Hoàng Long, lớp 11A, trường THPT chuyên Quang Trung, tỉnh Bình Phước)*

Vì $$a, b, c \ge 0$$, nên

$$a + b + c \ge 0, \qquad (1)$$

$$(a + b)(b + c) \ge 0, \qquad (2)$$

$$ab + bc + ca \ge 0. \qquad (3)$$

Từ $$(3)$$, suy ra

$$(a + b)(b + c) = b^2 + ab + bc + ca \ge b^2. \qquad (4)$$

Từ $$(2)$$ và $$(4)$$, với lưu ý $$b \ge 0$$, suy ra

$$\sqrt{(a + b)(b + c)} \ge b.$$

Bằng cách hoàn toàn tương tự, ta cũng chứng minh được:

$$\sqrt{(b + c)(c + a)} \ge c \quad \text{và} \quad \sqrt{(c + a)(a + b)} \ge a.$$

Do đó

$$\begin{aligned}
(\sqrt{a + b} + \sqrt{b + c} + \sqrt{c + a})^2 &= 2\left(a + b + c + \sqrt{(a + b)(b + c)} + \sqrt{(b + c)(c + a)} + \sqrt{(c + a)(a + b)}\right) \\
&\ge 2(a + b + c + b + c + a) \\
&= 4(a + b + c). \qquad (5)
\end{aligned}$$

Từ $$(1)$$ và $$(5)$$, suy ra

$$\sqrt{a + b} + \sqrt{b + c} + \sqrt{c + a} \ge 2\sqrt{a + b + c}.$$

Vì bất đẳng thức vừa nêu trên đúng với mọi $$a, b, c \ge 0$$, nên nó cũng đúng với mọi $$a, b, c \ge 0$$, thỏa mãn $$a^2 + b^2 + c^2 = 3$$.

Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Cho tới thời điểm bản thảo vào Nhà in, Tạp chí mới chỉ nhận được bốn lời giải, từ bạn đọc; mặc dù bài đã ra là một bài toán rất cơ bản, rất đơn giản, và thuộc loại "khoái khẩu" của tuyệt đại đa số các bạn học sinh phổ thông ham học Toán. Phải chăng, sự hiện diện của giả thiết thừa "tổng bình phương của $$a, b, c$$ bằng $$3$$" đã làm các bạn "bối rối", trong quá trình giải bài?
2. Nếu bỏ qua lỗi "chính tả" ở dòng cuối của một số lời giải, thì tất cả bốn lời giải nêu trên đều là lời giải đúng.

*Nguyễn Khắc Minh*

---

## P819. *(Mức A)*

Tìm tất cả các hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thỏa mãn:

$$\phi(m) + f(n) \mid f(\phi(m)) + n,$$

với mọi số nguyên dương $$m, n$$. *($$\phi(m)$$ là số các số nguyên dương không vượt quá $$m$$, và nguyên tố cùng nhau với $$m$$.)*

### Lời giải *(dựa theo ý giải của hầu hết các lời giải Tạp chí đã nhận được từ bạn đọc)*

- Giả sử $$f : \mathbb{N}^* \to \mathbb{N}^*$$ là một hàm số thỏa mãn yêu cầu đề bài; nghĩa là, ta có:

$$\phi(m) + f(n) \mid f(\phi(m)) + n, \qquad (1)$$

với mọi $$m, n \in \mathbb{N}^*$$.

Xét số nguyên tố $$p$$ tùy ý.

Do $$\phi(p) = p - 1$$, nên thế $$m = p$$ và $$n = 1$$ vào $$(1)$$, ta được:

$$p - 1 + f(1) \mid f(p - 1) + 1. \qquad (2)$$

Do $$\phi(1) = 1$$, nên thế $$m = 1$$ và $$n = p - 1$$ vào $$(1)$$, ta được:

$$f(p - 1) + 1 \mid p - 1 + f(1). \qquad (3)$$

Từ $$(2)$$ và $$(3)$$, suy ra

$$f(p - 1) + 1 = p - 1 + f(1). \qquad (4)$$

Đặt $$c = f(1) - 1$$; do $$f(1) \in \mathbb{N}^*$$ nên $$c$$ là một hằng số tự nhiên.

Khi đó, từ $$(4)$$ ta có:

$$f(p - 1) = p - 1 + c. \qquad (5)$$

Thế $$m = p$$ vào $$(1)$$, do $$(5)$$ và do tính tùy ý của $$p$$, ta được:

$$f(n) + p - 1 \mid n + p - 1 + c,$$

với mọi $$n \in \mathbb{N}^*$$ và với mọi $$p$$ nguyên tố.

Từ đó, do

$$(f(n) + p - 1) - (n + p - 1 + c) = f(n) - n - c,$$

suy ra

$$f(n) - n - c \mid n + p - 1 + c, \qquad (6)$$

với mọi $$n \in \mathbb{N}^*$$ và với mọi $$p$$ nguyên tố.

Do có vô hạn số nguyên tố, nên với mỗi $$n \in \mathbb{N}^*$$ đều tồn tại số nguyên tố $$p_n$$, sao cho

$$n + p_n - 1 + c > \lvert f(n) - n - c \rvert.$$

Vì thế, ta có $$(6)$$ với mọi $$n \in \mathbb{N}^*$$ và với mọi $$p$$ nguyên tố, chỉ khi

$$f(n) - n - c = 0, \quad \text{hay} \quad f(n) = n + c,$$

với mọi $$n \in \mathbb{N}^*$$.

- Ngược lại, bằng cách thử trực tiếp, dễ thấy, hàm số $$f$$ vừa nêu trên thỏa mãn tất cả các yêu cầu của đề bài.
- Vậy, tất cả các hàm số $$f$$ cần tìm theo yêu cầu đề bài là:

$$f(n) = n + c, \quad n \in \mathbb{N}^*;$$

trong đó, $$c$$ là một hằng số tự nhiên tùy ý.

### Bình luận và Nhận xét

1. Nghĩ tới phép thế $$m = p$$, với $$p$$ là một số nguyên tố, là một hướng nghĩ tự nhiên, hợp lý. Vì thế, có thể nói, tuy có hình thức "khủng bố", nhưng bài đã ra là một bài toán ở mức cơ bản, trong Chủ đề "Phương trình hàm số học".
2. Rất tiếc, trong số các lời giải Tạp chí đã nhận được từ bạn đọc, có một lời giải không thể coi là đúng, do người giải bài đã mắc lỗi trong việc suy ra "$$f(n) = n + c$$" từ $$(6)$$ (theo ký hiệu trong Lời giải trên).

*Lưu Thị Thanh Hà*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

### Khối THCS

- **Trường THCS Nguyễn Thái Bình, Tp. Cà Mau, tỉnh Cà Mau:** Lê Nguyễn Hoàng Nhật Đình (lớp 9C; P811, P812, P814, P816, P817, P818).
- **Trường THCS Thanh Xuân, Quận Thanh Xuân, Tp. Hà Nội:** Nguyễn Đức Huy (lớp 6A2; P816).
- **Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội:** Đặng Ngọc Anh Thơ (lớp 7C; P812).
- **Trường THCS Ngô Quyền, Quận Lê Chân, Tp. Hải Phòng:** Bùi Hoàng Nam (lớp 9A10; P814).
- **Trường THCS Quỳnh Trang, thị xã Hoàng Mai, tỉnh Nghệ An:** Nguyễn Văn Đức Thắng (lớp 9A; P812, P814).
- **Trường THCS Văn Lang, Tp. Việt Trì, tỉnh Phú Thọ:** Vũ Hoàng Sơn (lớp 8A; P811, P812, P814, P815, P817, P818).
- **Trường Quốc tế song ngữ cấp 2,3 GIBS, Tp. Graz, Cộng hòa Áo:** Lê Bạch Hải Đăng (lớp 1B (tương đương lớp 6 của Việt Nam); P811, P816).

### Khối THPT

- **Trường THPT chuyên Hùng Vương, tỉnh Bình Dương:** Trần Khánh Hưng (lớp 10T1; P811).
- **Trường THPT chuyên Quang Trung, tỉnh Bình Phước:** Đỗ Viết Hoàng Long (lớp 11A; P811, P812, P813, P814, P815, P816, P817, P818).
- **Trường THPT chuyên Lê Quý Đôn, tỉnh Điện Biên:** Nguyễn Ngọc Diệp (lớp 10A1; P811).
- **Trường THPT chuyên Nguyễn Quang Diêu, tỉnh Đồng Tháp:** Nguyễn Đức Phát (lớp 10T1; P811, P812), Đỗ Hoàng Yến Phương (lớp 11T2; P811), Trần Thị Phương Thảo (lớp 10T1; P811), Võ Hải Yến (lớp 12H; P811, P813).
- **Trường THCS – THPT Newton Grammar School, Tp. Hà Nội:** Nguyễn Phúc Nguyên (lớp 10G0; P819).
- **Trường THPT chuyên Lê Hồng Phong, tỉnh Nam Định:** Lê Đức Phát (lớp 12 Toán 2; P819).
- **Trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên:** Nguyễn Tấn Nguyên Chương (lớp 11T1; P817, P819), Huỳnh Trần Gia Huy (lớp 10 Toán 1; P812, P814, P815, P816, P817, P819).
- **Trường THPT chuyên Nguyễn Bỉnh Khiêm, tỉnh Quảng Nam:** Nguyễn Văn Nhân Hậu (lớp TK23; P811), Nguyễn Thanh Tuấn (lớp 10; P811, P812, P815, P816, P818).
- **Trường THPT chuyên Vĩnh Phúc, tỉnh Vĩnh Phúc:** Trương Anh Dũng (lớp 10A1; P811, P814).
