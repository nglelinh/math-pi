---
layout: pi_article
issue_slug: "tap8-so03"
volume: 8
issue: "3"
year: 2024
slug: "11-ve-ky-thi-hoc-sinh-gioi-quoc-gia-mon-toan-2023-2024"
section: "Các kỳ thi Toán"
title: "Về kỳ thi học sinh giỏi quốc gia môn Toán năm học 2023–2024"
author: "Trần Nam Dũng"
pages: "40–44"
lang: vi
permalink: /pi/tap8-so03/11-ve-ky-thi-hoc-sinh-gioi-quoc-gia-mon-toan-2023-2024/
---

*Trần Nam Dũng*[^1]

Kỳ thi chọn học sinh giỏi quốc gia năm học 2023–2024 đã diễn ra trong hai ngày 5, 6/1/2024. Bài viết giới thiệu đề thi môn Toán của kỳ thi năm nay cùng một số bình luận và nhận định của tác giả bài viết về đề thi này.

Đề thi năm nay có ưu điểm là đặt các vấn đề thú vị, không theo lối mòn, đặc biệt là không đi theo một mô-típ cũ suốt hơn mười năm nay là đề thi lúc nào cũng có hai bài hình. Điều này sẽ giúp cho việc dạy và học đều hơn, hướng đến cơ bản hơn, tránh bắt tủ. Tuy vậy, đề thi cũng có những nhược điểm về cấu trúc, diễn đạt và sắp xếp làm giảm đi đáng kể những điểm tích cực. Trước khi đi đến những đánh giá chung, chúng ta đi chi tiết vào từng bài toán thi.

## Đề thi và nhận xét sơ bộ

**Bài 1.** Với mỗi số thực $$x$$, ta gọi $$\lfloor x \rfloor$$ là số nguyên lớn nhất không vượt quá $$x$$.

Cho dãy số $$\{a_n\}_{n=1}^\infty$$ xác định bởi: $$a_n = \dfrac{1}{4^{\lfloor -\log_4 n \rfloor}}, \ \forall n \ge 1$$. Đặt $$b_n = \dfrac{1}{n^2}\left(\sum_{k=1}^n a_k - \dfrac{1}{a_1 + a_2}\right), \ \forall n \ge 1$$.

*a)* Tìm một đa thức $$P(x)$$ với hệ số thực sao cho $$b_n = P\!\left(\dfrac{a_n}{n}\right), \ \forall n \ge 1$$.

*b)* Chứng minh rằng tồn tại một dãy số nguyên dương $$\{n_k\}_{k=1}^\infty$$ tăng thực sự sao cho

$$\lim_{k \to \infty} b_{n_k} = \frac{2024}{2025}.$$

Bài toán này có định dạng khá lạ so với các bài toán dãy số trong các kỳ thi năm trước, một dãy số dưới dạng tổng đòi hỏi phần xử lý đại số trước. Mặc dù đã có hướng dẫn trước để đi đến công thức mấu chốt

$$b_n = -\frac{1}{5}\left(\frac{a_n}{n}\right)^2 + \frac{a_n}{n}$$

nhưng đây vẫn là một ý không hề hiển nhiên. Ý thứ hai thì không khó đối với một học sinh (hoặc sinh viên) được học bài bản về giới hạn và về tập số thực, nhưng với các em học sinh chỉ vừa làm quen với giải tích thì quả là quá tầm.

**Bài 2.** Tìm tất cả các đa thức $$P(x), Q(x)$$ với hệ số thực sao cho với mỗi số thực $$a$$ thì $$P(a)$$ là nghiệm của phương trình:

$$x^{2023} + Q(a)\cdot x^2 + (a^{2024} + a)x + a^3 + 2025a = 0.$$

Đây là một bài phương trình hàm đa thức nhẹ nhàng, chủ yếu dựa vào sự chia hết, đồng dư đa thức.

**Bài 3.** Cho $$ABC$$ là tam giác nhọn với tâm đường tròn ngoại tiếp $$O$$. Gọi $$A'$$ là tâm của đường tròn đi qua $$C$$ và tiếp xúc $$AB$$ tại $$A$$, gọi $$B'$$ là tâm của đường tròn đi qua $$A$$ và tiếp xúc $$BC$$ tại $$B$$, gọi $$C'$$ là tâm của đường tròn đi qua $$B$$ và tiếp xúc $$CA$$ tại $$C$$.

*a)* Chứng minh rằng diện tích tam giác $$A'B'C'$$ lớn hơn hoặc bằng diện tích tam giác $$ABC$$.

*b)* Gọi $$X, Y, Z$$ lần lượt là hình chiếu vuông góc của $$O$$ lên các đường thẳng $$A'B', B'C', C'A'$$. Biết rằng đường tròn ngoại tiếp tam giác $$XYZ$$ lần lượt cắt lại các đường thẳng $$A'B', B'C', C'A'$$ tại các điểm $$X', Y', Z'$$ ($$X' \ne X, Y' \ne Y, Z' \ne Z$$). Chứng minh rằng các đường thẳng $$AX', BY', CZ'$$ đồng quy.

Bài toán hình học này khai thác một cấu hình khá thú vị, lời giải chủ yếu sử dụng phép biến đổi góc, tam giác đồng dạng. Bài này có hai ý khá độc lập nhưng đều có thể sử dụng chung phép đồng dạng (vị tự quay) biến $$ABC$$ thành $$A'B'C'$$. Đây là năm thứ hai xuất hiện bất đẳng thức hình học và nội dung này vẫn tiếp tục gây khó khăn cho các thí sinh.

**Bài 4.** Người ta xếp $$k$$ viên bi vào các ô của một bảng $$2024 \times 2024$$ ô vuông sao cho hai điều kiện sau được thỏa mãn: mỗi ô không có quá một viên bi và không có hai viên bi nào được xếp ở hai ô kề nhau (hai ô được gọi là kề nhau nếu chúng có chung một cạnh).

*a)* Cho $$k = 2024$$. Hãy chỉ ra một cách xếp thỏa mãn cả hai điều kiện trên mà khi chuyển bất kỳ viên bi đã được xếp nào sang một ô tùy ý kề với nó thì cách xếp mới không còn thỏa mãn cả hai điều kiện nêu trên.

*b)* Tìm giá trị $$k$$ lớn nhất sao cho với mọi cách xếp $$k$$ viên bi thỏa mãn hai điều kiện trên ta có thể chuyển một trong số các viên bi đã được xếp sang một ô kề với nó mà cách xếp mới vẫn không có hai viên bi nào được xếp ở hai ô kề nhau.

Bài 4 là một bài cực trị tổ hợp có câu *a* khá nhẹ nhàng, nhưng câu *b* là một ý khó, dù không sử dụng kiến thức gì cao siêu nhưng tìm được $$k$$ đã khó, chứng minh lại càng khó hơn (một cách tiếp cận tự nhiên cho các bài toán kiểu thế này là thay 2024 bằng một số nhỏ hơn để khảo sát).

**Bài 5.** Với mỗi đa thức $$P(x)$$, ta đặt

$$\begin{aligned}
P_1(x) &= P(x), \quad \forall x \in \mathbb{R}; \\
P_2(x) &= P(P_1(x)), \quad \forall x \in \mathbb{R}; \\
&\;\,\vdots \\
P_{2024}(x) &= P(P_{2023}(x)), \quad \forall x \in \mathbb{R}.
\end{aligned}$$

Cho $$a$$ là số thực lớn hơn 2. Tồn tại hay không một đa thức $$P(x)$$ với hệ số thực thỏa mãn điều kiện: với mỗi $$t \in (-a; a)$$, phương trình $$P_{2024}(x) = t$$ có đúng $$2^{2024}$$ nghiệm thực phân biệt?

Bài toán này khai thác một chủ đề truyền thống về nghiệm của đa thức. Bài này là bài nhẹ nhàng nhất của ngày 2, chỉ cần bình tĩnh một chút sẽ thấy số 2024 không có ý nghĩa gì ở đây, có thể thay bằng $$n$$ và từ đó thì sẽ nghĩ đến quy nạp. Với $$n = 1$$, một cách tự nhiên sẽ dẫn đến đa thức có dạng $$x^2 - c$$, với $$c$$ là hằng số dương. Bài này khai thác một ý không mới, nhưng phù hợp để đặt ở vị trí Bài 5.

**Bài 6.** Với mỗi số nguyên dương $$n$$, gọi $$\tau(n)$$ là số các ước nguyên dương của $$n$$.

*a)* Giải phương trình nghiệm nguyên dương $$\tau(n) + 2023 = n$$ với $$n$$ là ẩn số.

*b)* Chứng minh rằng tồn tại vô số số nguyên dương $$k$$ sao cho có đúng hai số nguyên dương $$n$$ thỏa mãn phương trình $$\tau(kn) + 2023 = n$$.

Bài số học này khai thác một số tính chất cơ bản của hàm $$\tau(n)$$ – số các ước số của số nguyên dương $$n$$. Bài này về ý tưởng thì nhẹ nhàng, phù hợp với một bài toán thi Olympic, nhưng tính toán và xét trường hợp hơi phức tạp, nhất là trong bối cảnh thí sinh không được sử dụng máy tính cầm tay.

**Bài 7.** Trong không gian, cho đa diện lồi $$D$$ sao cho tại mỗi đỉnh của $$D$$ có đúng một số chẵn các cạnh chứa đỉnh đó. Chọn ra một mặt $$F$$ của $$D$$. Giả sử ta gán cho mỗi cạnh của $$D$$ một số nguyên dương sao cho điều kiện sau được thỏa mãn: với mỗi mặt (khác mặt $$F$$) của $$D$$, tổng các số được gán với các cạnh của mặt đó là một số nguyên dương chia hết cho 2024. Chứng minh rằng tổng các số được gán với các cạnh của mặt $$F$$ cũng là một số nguyên dương chia hết cho 2024.

Đây là bài tổ hợp có mô hình lý thuyết đồ thị. Với các thí sinh được học bài bản về lý thuyết đồ thị (đến mức có thể chuyển bài toán đề bài về bài toán đồ thị phẳng) thì Bài 7 này còn nhẹ nhàng hơn Bài 4. Nhưng ngược lại, nếu không được trang bị tốt thì chắc là cắn bút, nhất là trong áp lực của phòng thi.

## Hướng giải chi tiết các bài toán

Để bạn đọc cảm nhận được rõ hơn về đề thi cùng hướng giải, chúng tôi sẽ đi chi tiết hơn vào các bước giải cho các bài toán thi.

**Ở bài 1,** sau một lúc để định thần ta sẽ thấy dãy $$a_n$$ sẽ bắt đầu bởi 1 số 1, rồi 3 số 4, rồi 12 số 16 ... do $$a_n = \dfrac{1}{4^{\lfloor -\log_4 n \rfloor}}$$ nên một cách tự nhiên, ta chọn $$s$$ sao cho $$4^s < n \le 4^{s+1}$$ thì $$a_n = 4^{s+1}$$. Từ đó sẽ tính được tổng

$$\begin{aligned}
\sum_{i=1}^n a_i &= 1 + (4 - 1)4 + (16 - 4)4^2 + \dots + (n - 4^s)4^{s+1} \\
&= 1 + 12 \cdot (4^0 + 4^2 + \dots + 4^{2s-2}) + (n - 4^s)4^{s+1} \\
&= 1 + \frac{3(4^{2s} - 1)}{5} + (n - 4^s)4^{s+1}.
\end{aligned}$$

Thay $$4^s$$ bởi $$\dfrac{a_n}{4}$$ vào và chú ý là $$\dfrac{1}{a_1 + a_2} = \dfrac{1}{5}$$ ta sẽ biến đổi về được $$b_n = -\dfrac{1}{5}\left(\dfrac{a_n}{n}\right)^2 + \dfrac{a_n}{n}$$. Ở ý *b)*, ta chỉ cần gọi $$\alpha$$ là nghiệm dương của phương trình $$-\dfrac{x^2}{5} + x = \dfrac{2024}{2025}$$ và chứng minh tồn tại dãy con của dãy $$\dfrac{a_n}{n}$$ dần về $$\alpha$$. Với ý sau, chỉ cần dùng tính chất cơ bản sau đây về xấp xỉ: $$\lim \dfrac{\lfloor 4^n \alpha \rfloor}{4^n} = \alpha$$.

**Ở bài 2,** từ điều kiện đề bài ta suy ra $$P(x)(P(x)^{2022} + Q(x)P(x) + x^{2024} + x) = -x(x^2 + 2025)$$. Từ đây $$P(x)$$ là ước của $$x(x^2 + 2025)$$. Nếu $$P(x)$$ chia hết cho $$x$$ thì vế trái chia hết cho $$x^2$$, còn vế phải thì không, mâu thuẫn. Nếu $$P(x) = k(x^2 + 2025)$$ thì thay vào, ta suy ra $$k(x^{2024} + x) + x$$ chia hết cho $$x^2 + 2025$$. Sử dụng sự kiện $$x^{2024} \equiv 2025^{1012} \pmod{x^2 + 2025}$$ ta sẽ suy ra ngay mâu thuẫn. Vậy chỉ còn lại trường hợp $$P(x) = k$$ với $$k$$ là hằng số, thay vào tính được $$Q(x)$$ tương ứng.

**Ở bài 3,** ở câu *a)* ta có thể chứng minh $$\triangle CA'O \sim \triangle CAB$$, suy ra $$\dfrac{S_{COA'}}{S_{CAB}} = \left(\dfrac{CO}{CB}\right)^2 = \dfrac{R^2}{a^2}$$, từ đó $$S_{C'OA'} = S_{COA'} = \dfrac{R^2}{a^2} \cdot S_{ABC}$$. Cùng các hệ thức tương tự, suy ra $$S_{A'B'C'} = S_{C'OA'} + S_{A'OB'} + S_{B'OC'} = S_{ABC} \cdot R^2\left(\dfrac{1}{a^2} + \dfrac{1}{b^2} + \dfrac{1}{c^2}\right)$$. Cuối cùng, sử dụng bất đẳng thức quen thuộc $$a^2 + b^2 + c^2 \le 9R^2$$ là hoàn tất chứng minh. Ở câu *b)*, ta chứng minh hai tam giác $$ABC$$ và $$X'Y'Z'$$ có các cạnh tương ứng song song bằng cách chẳng hạn $$AB$$ và $$X'Y'$$ cùng vuông góc với $$OB'$$. Khi đó $$AX', BY', CZ'$$ đồng quy tại tâm vị tự.

**Với bài 4,** ta gọi một cách xếp $$k$$ viên bi là *tốt* nếu nó thỏa mãn hai điều kiện đề bài và một cách xếp là *cứng* nếu nó tốt nhưng nếu di chuyển bất kỳ một viên bi nào sang ô kề với nó thì cách xếp không còn tốt. Ý *a)* là quá đơn giản vì ví dụ về đường chéo là rất hiển nhiên. Ở ý *b)* điểm khó của bài toán nằm ở chỗ nếu có cách xếp cứng với $$k$$ viên bi thì chưa chắc đã có cách xếp cứng với $$k + 1$$ viên bi. Ta cần tìm $$k_0$$ nhỏ nhất sao cho từ $$k_0$$ trở đi tồn tại cách xếp cứng. Được gợi ý bởi ý tưởng đường chéo, ta đưa ra thuật toán xây dựng cách xếp cứng cho mọi $$k \ge 4046$$ như sau. Đánh số các đường chéo song song với đường chéo chính là $$D_1, D_2, \dots, D_{4047}$$. Đầu tiên ta đặt đầy bi vào hai đường chéo $$D_{2022}$$ và $$D_{2026}$$, cùng với hai viên bi ở đầu của đường chéo $$D_{2024}$$. Đây là một cách xếp cứng với $$k = 4046$$. Sau đó ta sẽ dùng các ô trên đường chéo chính $$D_{2024}$$ để tăng số bi dần dần (hành lang tạo bởi $$D_{2022}$$ và $$D_{2026}$$ sẽ đảm bảo tính cứng của cách xếp), khi đầy $$D_{2024}$$ rồi thì lại lấy bớt đi và thay bằng nguyên một đường chéo bên dưới (hay trên, cách 1) đường chéo có bi. Như thế ta sẽ xây dựng được các cách xếp cứng cho mọi $$k$$ từ 4046 cho đến $$2024^2 / 2$$. Với $$k > 2024^2 / 2$$ thì dễ dàng chứng minh sẽ phải có 2 ô kề nhau, tức là không có cách xếp tốt. Để chứng minh $$k = 4045$$ là giá trị lớn nhất cần tìm gọi các ta tô màu các ô của hình vuông bằng hai màu đen trắng xen kẽ nhau. Ta lần lượt chứng minh các sự kiện sau: *i)* một cách xếp cứng sẽ chỉ có các viên bi trên các ô cùng một màu; *ii)* Nếu một cách xếp cứng có ít nhất 4045 viên bi thì nó có ít nhất 4046 viên bi. Ở ý *i)* ta dùng phản chứng và nguyên lý cực hạn (xét hai đường chéo đen, trắng chứa bi gần nhau nhất), khi đó bi đứng đầu hàng của đường chéo ngắn hơn sẽ di chuyển được. Ở ý *ii)*, ta cũng sử dụng nguyên lý cực hạn, chọn ra đường chéo có chỉ số nhỏ nhất và lớn nhất có bi rồi chứng minh rằng toàn bộ các ô của 2 đường chéo này đều có bi. Tiếp theo, ta phải cố gắng xử lý kỹ thuật, “tránh” trường hợp toàn bộ đường chéo đều có bi ở câu *a)*. Câu *a)* là một gợi ý quan trọng cho việc “tránh” này.

**Ở bài 5,** một cách tự nhiên ta nghĩ đến quy nạp. Điểm mấu chốt ở đây là ta phải làm mạnh mệnh đề lên thành $$P_n(x)$$ có $$2^n$$ nghiệm phân biệt thuộc $$(-a, a)$$ (lúc đó mới sử dụng giả thiết quy nạp được). Với $$n = 1$$, do tính đối xứng ta sẽ chọn $$P(x) = P_1(x) = x^2 - c$$. Để phương trình $$P_1(x) = t$$ có đúng 2 nghiệm thực với mọi số thực $$t \in (-a, a)$$ ta sẽ cần có $$c > a$$ và để hai nghiệm này thuộc $$(-a, a)$$ ta cần có $$c < a^2 - a$$. Vì $$a > 2$$ nên chọn được $$c$$ như vậy. Đến đây thì mọi việc dễ dàng rồi: $$P_{k+1}(x) = 0 \iff P_k(P(x)) = 0$$. Vì phương trình $$P_k(x) = 0$$ có $$2^k$$ nghiệm phân biệt thuộc $$(-a, a)$$ và ứng với mỗi nghiệm $$x_i$$ ấy phương trình $$P(x) = x_i$$ lại có 2 nghiệm phân biệt dạng $$\pm\sqrt{x_i + c}$$ nên dễ dàng suy ra phương trình $$P_{k+1}(x)$$ có $$2^{k+1}$$ nghiệm phân biệt.

**Ở bài 6,** ý tưởng đầu tiên là sử dụng đánh giá $$\tau(n) \le 2\sqrt{n}$$ để chặn $$n$$. Bất đẳng thức này có thể chứng minh dễ dàng dựa vào nhận xét sơ đẳng: các ước số của $$n$$ chia thành các nhóm $$(a, b)$$ với $$ab = n$$. Từ đó áp dụng vào bài toán, ta suy ra được đánh giá $$n < 2115$$. Từ đây suy ra $$2025 < n < 2115$$ và như vậy $$n$$ không chính phương, suy ra $$\tau(n)$$ chẵn, suy ra $$n$$ lẻ. Dùng công thức tính $$\tau(n) = (\alpha_1 + 1)\dots(\alpha_r + 1)$$ với $$n = p_1^{\alpha_1}\dots p_r^{\alpha_r}$$ ta chứng minh được nếu $$n$$ lẻ và $$2025 < n < 2115$$ thì $$\tau(n) \le 18$$ (chú ý do $$3 \cdot 5 \cdot 7 \cdot 11 \cdot 13 > 2115$$ nên $$r \le 4$$). Từ đây tiếp tục chặn được $$n$$ chặt hơn, thử các trường hợp ta đi đến kết luận không tồn tại $$n$$ sao cho $$\tau(n) + 2023 = n$$. Với ý *b)*, ý tưởng cơ bản là chọn $$k$$ nguyên tố đủ lớn, khi đó thì $$\tau(kn) \le \tau(k)\tau(n) \le 4\sqrt{n}$$ từ đó cũng chặn được $$n \le 2211$$. Tương tự như ở trên, ta cũng đánh giá được $$\tau(n) \le 18$$. Lúc này do chọn $$k$$ nguyên tố lớn nên $$(k, n) = 1$$ và $$\tau(kn) = \tau(k)\tau(n) = 2\tau(n)$$. Vì $$n$$ không chính phương, $$\tau(n)$$ chẵn nên $$n \equiv 3 \pmod{4}$$, từ đó thử từng trường hợp $$n$$ từ 2027 đến 2059 (cách 4) ta tìm được đúng 2 nghiệm là 2027 và 2031.

**Ở bài 7,** đầu tiên ta chuyển mô hình đa diện thành mô hình đồ thị phẳng. Điều này có thể thực hiện bằng cách chiếu các đỉnh của đồ thị lên một mặt cầu nằm trong đa diện rồi dùng phép nghịch đảo có tâm $$P$$ (không trùng các đỉnh) nằm trên mặt cầu biến mặt cầu thành mặt phẳng. Sau đó ta xét đồ thị đối ngẫu của đồ thị phẳng, có đỉnh là các miền và hai miền có cạnh chung được sẽ được nối với nhau bởi một cạnh. Từ điều kiện đề bài suy ra đồ thị đối ngẫu cũng là đồ thị phẳng có các miền là các chu trình chẵn, từ đó chứng minh được mọi chu trình của nó đều chẵn, suy ra nó lưỡng phân, như vậy có thể tô màu các đỉnh bằng hai màu xanh, đỏ sao cho hai đỉnh kề nhau không cùng màu. Ngược trở lại với bài toán ban đầu, ta có thể tô màu các mặt của đa diện sao cho các mặt kề nhau không cùng màu. Đến đây thì mọi việc đơn giản. Giả sử $$F$$ được tô màu xanh. Xét $$S_1$$ là tổng các số viết trên các cạnh kề với mặt xanh khác $$F$$ và $$S_2$$ là tổng các số viết trên các cạnh kề với mặt đỏ. Vì mỗi cạnh không kề với $$F$$ sẽ xuất hiện trong cả hai tổng $$S_1$$ và $$S_2$$ đúng 1 lần còn mỗi cạnh kề $$F$$ xuất hiện trong $$S_2$$ một lần nhưng không xuất hiện trong $$S_1$$. Từ đó tổng các số viết trên các cạnh kề với $$F$$ bằng $$S_2 - S_1$$. Vì mỗi cạnh chỉ kề với đúng một mặt xanh và một mặt đỏ nên $$S_2$$ chẳng qua là tổng các số trên các mặt đỏ và $$S_1$$ là tổng các số trên các mặt xanh khác $$F$$. Từ đây suy ra điều cần chứng minh.

## Đánh giá chung

Đề thi năm nay được đánh giá là khó, có nhiều bất ngờ gây ... sốc. Ở ngày thứ nhất, với bốn bài toán và bảy ý cần có sự sắp xếp và chọn lựa phù hợp hơn. Bài số 1 nên là một bài nhẹ nhàng, chân phương thay vì những thách thức. Bài 1 luôn là bài tạo tâm lý tốt (hay xấu) cho học sinh trong cả cuộc thi. Trước đây có một số năm cũng có Bài 1 “sát thủ” (như các năm 1997, 2010) và kết quả là năm đó học sinh làm bài kém hơn thường lệ, dù tổng thể đề không khó hơn. Vì ngày thứ nhất có đến bốn bài nên cũng nên cân nhắc về độ khó của các bài toán. So sánh giữa 5 điểm của Bài 4 với 6 điểm của Bài 5 thì thấy rõ sự khác biệt.

Ngoài vấn đề về độ khó, đề thi năm nay còn có một số điểm thiếu hợp lý. Thứ nhất, đó là chọn chủ đề, hai bài toán đại số của đề thi đều thuộc chủ đề đa thức (đó là chưa kể Bài *1a* cũng sử dụng từ đa thức). Đại số là phân môn có các chủ đề đa dạng nhất (đa thức, phương trình hàm, phương trình–hệ phương trình, bất đẳng thức, tổng và tích ...) và sở trường của các thí sinh ở mỗi phần cũng khác nhau nên đề thi không nên chọn trùng lặp. Thứ hai, trong đề thi năm nay, chủ đề tổ hợp xuất hiện trong hai bài. Điều này là tốt theo ý nghĩa sẽ khuyến khích học tổ hợp thay vì lâu nay luyện hình học hơi sâu. Nhưng vì hai bài này đều đặt ở vị trí cuối cùng của mỗi ngày nên chắc là sẽ rất ít học sinh đụng tới (vì về mặt tâm lý, gặp tổ hợp học sinh đã ngại, lại là bài cuối nên bỏ luôn). Đúng ra, nên chọn một bài dễ hơn (hoặc lấy Bài 7 nhưng phát biểu chân phương hơn) để đặt lên vị trí đầu (Bài 1 hoặc Bài 5). Như năm 2012 có hai bài tổ hợp thì Bài 5 nhẹ nhàng và chân phương, mang tính khuyến khích rất cao.

*Ghi chú ảnh minh họa trang 44: Em Tạ Đức Anh, học sinh lớp 12 trường THPT chuyên Đại học Sư phạm Hà Nội, là thủ khoa của kỳ thi.*

[^1]: Trường Phổ thông Năng khiếu, ĐHQG Tp.HCM.
