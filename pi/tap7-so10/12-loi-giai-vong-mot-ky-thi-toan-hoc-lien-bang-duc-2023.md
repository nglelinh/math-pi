---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "12-loi-giai-vong-mot-ky-thi-toan-hoc-lien-bang-duc-2023"
section: "Các kỳ thi Toán"
title: "Lời giải vòng một kỳ thi toán học liên bang Đức 2023"
author: "Nguyễn Mạnh Toàn"
pages: "50-54"
lang: vi
permalink: /pi/tap7-so10/12-loi-giai-vong-mot-ky-thi-toan-hoc-lien-bang-duc-2023/
---

*Nguyễn Mạnh Toàn*[^1]

[^1]: Khoa Toán Đại học Osnabrueck, CHLB Đức.

Trong chuyên mục này, chúng tôi sẽ trình bày Lời giải của các bài toán trong vòng một kỳ thi toán học liên bang Đức năm $$2023$$, đăng trong số báo $$9/2023$$.

### Câu 1

Ba bạn Tick, Trick và Track có $$20, 23$$ và $$25$$ vé để đi vòng quay ngựa gỗ tại hội chợ hàng năm. Họ thống nhất rằng sẽ chỉ đi vòng quay nếu cả ba cùng đi và mỗi người nộp một vé của mình. Ngoài ra, trước mỗi lần đi, nếu muốn, họ có thể chia lại vé cho nhau bao nhiêu lần tùy thích theo quy tắc sau: Người nào có số vé chẵn thì có thể chia một nửa số vé của mình cho một trong hai người còn lại. Hỏi có thể xảy ra rằng sau một lần đi nào đó:

- Đúng một người hết vé.
- Đúng hai người hết vé.
- Cả ba cùng hết vé.

*Lời giải.* Để đơn giản ta sẽ biểu diễn phân bố vé bằng bộ ba số nguyên không âm, chẳng hạn ban đầu Tick, Trick và Track có $$(20, 23, 25)$$ vé.

*a.* Có thể xảy ra trường hợp đúng một người hết vé. Chẳng hạn, nếu không bạn nào đưa vé cho bạn khác thì sau $$20$$ lượt đi Tick hết vé, Trick còn $$3$$ vé và Track còn $$5$$ vé.

*b.* Có thể xảy ra trường hợp đúng hai bạn hết vé. Chẳng hạn, sau $$17$$ lần đi thì số vé còn lại sẽ là $$(3, 6, 8)$$. Khi đó, Trick sẽ đưa một nửa số vé của mình, tức $$3$$ vé, cho Track và phân bố vé trở thành $$(3, 3, 11)$$. Sau $$3$$ lần đi tiếp thì Tick và Trick cùng hết vé còn Track còn $$8$$ vé.

*c.* Không thể xảy ra trường hợp cả ba bạn hết vé đồng thời. Sau khi chuyển vé cho nhau thì tổng số vé của Tick, Trick và Track vẫn không đổi; tổng này chỉ giảm nếu cả ba đi cùng nhau và giảm đúng $$3$$ vé. Do vậy, để ba bạn cùng hết vé thì tổng số vé ban đầu phải là bội số của $$3$$. Tuy nhiên $$20 + 23 + 25 = 68$$ không chia hết cho $$3$$.

### Câu 2

Tìm tất cả các bộ ba số nguyên $$(x, y, z)$$ thỏa mãn phương trình

$$x^2 + y^2 + z^2 - xy - yz - zx = 3. \tag{1}$$

*Lời giải.* Nếu $$(x, y, z)$$ thỏa mãn phương trình $$(1)$$ thì mọi hoán vị của bộ ba này cũng vậy. Do đó ta chỉ cần xét trường hợp $$x \ge y \ge z$$. Ta có

$$\begin{aligned} &x^2 + y^2 + z^2 - xy - yz - zx = 3 \\ \Leftrightarrow\;& 2x^2 + 2y^2 + 2z^2 - 2xy - 2yz - 2zx = 6 \\ \Leftrightarrow\;& (x - y)^2 + (y - z)^2 + (x - z)^2 = 6. \end{aligned} \tag{2}$$

Với ba số nguyên không âm $$a \ge b \ge c \ge 0$$, phương trình $$a^2 + b^2 + c^2 = 6$$ có nghiệm khi và chỉ khi $$a = 2, b = c = 1$$. Từ giả sử ban đầu rằng $$x \ge y \ge z$$ ta có

$$\Leftrightarrow \begin{cases} x - y = 1 \\ y - z = 1 \\ x - z = 2 \end{cases} \Leftrightarrow \begin{cases} y = z + 1 \\ x = z + 2. \end{cases}$$

Do vậy, các bộ ba số nguyên liền nhau $$(x, y, z) = (k + 2, k + 1, k)$$ và các hoán vị của chúng, với $$k \in \mathbb{Z}$$, là tất cả nghiệm nguyên của phương trình $$(1)$$.

### Câu 3

Cho hai hình bình hành $$ABCD$$ và $$AECF$$ có chung đường chéo $$AC$$, trong đó $$E$$ và $$F$$ nằm bên trong $$ABCD$$. Chứng minh rằng đường tròn ngoại tiếp của các tam giác $$AEB, BFC, CED$$ và $$DFA$$ giao nhau tại một điểm.

*Chứng minh.* Gọi đường tròn ngoại tiếp các tam giác $$AEB, BFC, CED$$ và $$DFA$$ lần lượt là $$k_1, k_2, k_3$$ và $$k_4$$. Hai đường tròn $$k_1$$ và $$k_3$$ giao nhau tại $$E$$. Gọi giao điểm còn lại là $$G$$. Ta sẽ chứng minh rằng $$G \in k_2$$ và $$G \in k_4$$.

Gọi $$S$$ là trung điểm của đường chéo chung $$AC$$. Vì các hình bình hành đối xứng qua trung điểm của các đường chéo, điều kiện của bài toán có thể được mô tả đầy đủ thông qua các điểm $$A, B, E$$ và $$S$$.

Giả sử có một đỉnh nào đó của $$ABCD$$ thuộc ba trong bốn đường tròn đã cho, chẳng hạn $$B$$ thuộc $$k_1, k_2$$ và $$k_3$$. Khi đó $$G = B$$. Vì $$B$$ nằm trên đường tròn $$CED$$ nên từ tính đối xứng tâm qua $$S$$ thì $$D$$ thuộc đường tròn $$AFB$$. Nói cách khác, $$B \in k_4$$ và bốn đường tròn $$k_1, k_2, k_3, k_4$$ đều đi qua $$B$$. Bởi vậy trong phần chứng minh dưới đây ta có thể giả sử rằng $$G$$ không trùng với đỉnh nào của $$ABCD$$.

**Trường hợp 1:** $$G$$ nằm ở phần trong hình bình hành $$ABCD$$. Khi đó $$G$$ và $$E$$ nằm cùng một phía với đường thẳng $$AB$$ cũng như cùng một phía với đường thẳng $$CD$$. Đặt

$$\begin{aligned} \alpha &:= \angle AEB = \angle CFD, \\ \beta &:= \angle BEC = \angle DFA, \\ \gamma &:= \angle CED = \angle AFB, \\ \delta &:= \angle DEA = \angle BFC. \end{aligned}$$

Do $$E$$ và $$F$$ nằm trong $$ABCD$$ nên $$\alpha + \beta + \gamma + \delta = 360^\circ$$.

Từ định lý về góc nội tiếp cho đường tròn $$k_1$$ với cung $$AB$$ ta có $$\angle AGB = \angle AEB = \alpha$$. Tương tự với đường tròn $$k_3$$ và cung $$CD$$ ta có $$\angle CGD = \angle CED = \gamma$$. Ta sẽ chứng minh rằng $$\angle BGC = \delta = \angle BFC$$. Vì $$\alpha + \beta + \gamma + \delta = \angle AGB + \angle DGA + \angle CGD + \angle BGC = 360^\circ$$ nên từ đó suy ra $$\angle DGA = \beta = \angle DFA$$. Từ định lý về góc nội tiếp đường tròn $$k_2$$ với cung $$BC$$ và $$k_4$$ với cung $$DA$$ ta thu được $$G \in k_2$$ và $$G \in k_4$$.

Xét ba trường hợp con có thể xảy ra:

*Trường hợp 1a:* Các điểm $$A, G, E, B$$ khác nhau đôi một và nằm trên đường tròn $$k_1$$ theo thứ tự kể trên. Khi đó, các điểm $$D, G, E, C$$ cũng nằm trên đường tròn $$k_3$$ theo thứ tự này và đoạn thẳng $$GE$$ nằm trong góc $$\angle DEA$$. Do đó, $$\angle GED + \angle GEA = \angle DEA = \delta$$.

![Hình 1: Trường hợp 1a](/public/pi/tap7-so10/figures/fig-12-c3-1a.svg)

Từ định lý góc nội tiếp cho đường tròn $$k_1$$ với cung $$AG$$ và $$k_3$$ với cung $$DG$$ ta có $$\angle GEA = \angle GBA$$ và $$\angle GED = \angle GCD$$. Do đó, $$\angle GCD + \angle GBA = \delta$$.

Vì $$ABCD$$ là hình bình hành nên $$\angle GCB + \angle GCD + \angle GBA + \angle GBC = \angle DCB + \angle ABC = 180^\circ$$. Do đó $$\angle GCB + \angle GBC = 180^\circ - (\angle GCD + \angle GBA) = 180^\circ - \delta$$.

Mặt khác, vì $$BGC$$ là tam giác nên $$\angle BGC + \angle GCB + \angle GBC = 180^\circ$$. Do đó $$\angle BGC = 180^\circ - (\angle GCB + \angle GBC) = 180^\circ - (180^\circ - \delta) = \delta$$ và ta có điều phải chứng minh.

*Trường hợp 1b:* Các điểm $$A, E, G, B$$ khác nhau đôi một và nằm trên đường tròn $$k_1$$ theo đúng thứ tự kể trên. Khi đó lặp lại lý luận trong trường hợp 1a nhưng hoán đổi vị trí $$A$$ với $$B$$, $$C$$ với $$D$$ (do đó hoán đổi $$\beta$$ với $$\delta$$, $$k_2$$ với $$k_4$$, v.v...) ta thu được kết quả tương tự.

![Hình 2: Trường hợp 1b](/public/pi/tap7-so10/figures/fig-12-c3-1b.svg)

*Trường hợp 1c:* $$E = G$$. Khi đó hai đường tròn $$k_1$$ và $$k_3$$ sẽ tiếp xúc tại $$G$$. Đường tiếp tuyến chung của $$k_1$$ và $$k_3$$ đi qua $$G$$ sẽ chia góc $$BGC$$ thành hai phần, ký hiệu là $$\beta_1$$ và $$\beta_2$$ như trong hình. Ta có $$\beta_1 + \beta_2 = \beta = \angle BGC$$.

![Hình 3: Trường hợp 1c](/public/pi/tap7-so10/figures/fig-12-c3-1c.svg)

Bằng định lý về góc tạo bởi tia tiếp tuyến và dây cung ta có $$\beta_1 = \angle EDC$$ và $$\beta_2 = \angle EAB$$. Do $$\angle EDC + \angle EAD + \angle EAB + \angle EDA = \angle CDA + \angle DAB = 180^\circ$$ nên $$\angle EDA + \angle EAD = 180^\circ - (\angle EDC + \angle EAB) = 180^\circ - (\beta_1 + \beta_2) = 180^\circ - \beta$$.

Mặt khác, do $$\angle DEA + \angle EDA + \angle EAD = 180^\circ$$ nên $$\delta = \angle DEA = 180^\circ - (\angle EDA + \angle EAD) = 180^\circ - (180^\circ - \beta) = \beta$$. Như vậy $$\angle BGC = \beta = \delta$$ và ta có điều phải chứng minh.

**Trường hợp 2:** $$G$$ nằm ngoài $$ABCD$$. Có thể thấy rằng $$G$$ không nằm trong vùng tạo bởi hai đường thẳng $$AB$$ và $$CD$$, cũng như không nằm trong vùng tạo bởi hai đường thẳng $$AD$$ và $$BC$$. Không mất tính tổng quát ta có thể giả sử $$G$$ nằm gần $$B$$ như trong hình. Gọi $$H$$ là điểm đối xứng với $$G$$ qua tâm $$S$$. Khi đó hai hình bình hành $$AGCH$$ và $$ABCD$$ có chung đường chéo $$AC$$ với $$B, D$$ nằm bên trong $$AGCH$$. Hơn nữa, đường tròn ngoại tiếp của $$GBA$$ và $$GDC$$ giao nhau tại điểm $$E$$ nằm phần trong của $$AGCH$$.

![Hình 4: Trường hợp 2](/public/pi/tap7-so10/figures/fig-12-c3-2.svg)

Sử dụng kết quả của trường hợp 1 với $$AGCH$$ thay cho $$ABCD$$, $$ABCD$$ cho $$AECF$$, $$GBA$$ cho $$k_1$$, $$GDC$$ cho $$k_3$$ ta chứng minh được rằng $$E$$ thuộc đường tròn $$CBH$$ và $$HDA$$. Do tính đối xứng tâm qua $$S$$ nên $$F$$ thuộc đường tròn $$DAG$$ và $$GBC$$. Do đó, $$G$$ cũng thuộc đường tròn $$DFA$$ và $$BCF$$. Nói cách khác, bốn đường tròn $$AEB, BFC, CED$$ và $$DFA$$ giao nhau tại $$G$$.

### Câu 4

Cho số thực $$\alpha$$ với biểu diễn thập phân $$\alpha = 0,a_1a_2a_3\dots$$ trong đó mỗi chữ số $$a_i$$ là một số nguyên tố. Các chữ số sau dấu phẩy được sắp xếp dọc theo đường được tạo ra bởi các mũi tên như trong hình dưới, được tưởng tượng là tiếp tục vô tận về bên phải và xuống dưới.

![Hình 5–6: Hàng và cột trong biểu diễn thập phân của alpha](/public/pi/tap7-so10/figures/fig-12-c4-grid.svg)

Với mỗi $$m \ge 1$$, biểu diễn thập phân của số thực $$z_m$$ được cho bằng cách viết chữ số $$0$$ trước dấu phẩy và sau dấu phẩy là các chữ số của dòng thứ $$m$$ (tính từ trên xuống) theo thứ tự từ trái sang phải. Tương tự, với mọi $$n \ge 1$$, số thực $$s_n$$ được thiết lập với các chữ số của cột thứ $$n$$ (tính từ bên trái sang) theo thứ tự từ trên xuống dưới. Chẳng hạn $$z_3 = 0,a_5a_6a_7a_{12}a_{23}a_{28}\dots$$ và $$s_2 = 0,a_2a_3a_6a_{15}a_{18}a_{35}\dots$$. Chứng minh rằng:

- *(a)* Nếu $$\alpha$$ là số hữu tỷ, thì tất cả các số $$z_m$$ và $$s_n$$ đều hữu tỷ.
- *(b)* Chiều ngược lại của khẳng định *(a)* là sai.

*Chứng minh.* Một số thực với biểu diễn thập phân $$\alpha = 0,a_1a_2a_3\dots$$ là hữu tỷ khi và chỉ khi biểu diễn này hữu hạn hoặc tuần hoàn, nghĩa là tồn tại các số nguyên dương $$N, p$$ sao cho với mọi $$i \ge N$$ thì $$a_{i+p} = a_i$$. Số $$p$$ nhỏ nhất thỏa mãn điều kiện trên được gọi là độ dài của chu kỳ. Mọi số $$p$$ thỏa mãn điều kiện trên đều là bội số của độ dài chu kỳ. Số $$a_i$$ với $$i \ge N$$ được gọi là nằm trong phần tuần hoàn (trong biểu diễn thập phân) của $$\alpha$$. Chẳng hạn, số $$\frac{2}{9} = 0,22222\dots$$ có độ dài chu kỳ là $$1$$ và phần tuần hoàn bắt đầu ngay sau dấu phẩy, trong khi đó $$\frac{3227}{5550} = 0,58144144144\dots$$ có độ dài chu kỳ $$2$$ *(tức $$3$$ với chu kỳ $$144$$)* và phần tuần hoàn bắt đầu từ vị trí thứ ba sau dấu phẩy. Vì $$0$$ và $$9$$ không xuất hiện trong các biểu diễn thập phân nên các số $$\alpha, z_m$$ và $$s_n$$ là vô tỷ hoặc tuần hoàn.

Gọi chỉ số của chữ số trong biểu diễn thập phân của $$\alpha$$ tại dòng $$r$$ cột $$s$$ như trong hình là $$b(r, s)$$, chẳng hạn $$b(2, 2) = 3$$ và $$b(3, 5) = 23$$. Như vậy,

$$\begin{aligned} z_m &= 0,a_{b(m,1)}a_{b(m,2)}a_{b(m,3)}a_{b(m,4)}\dots \\ s_n &= 0,a_{b(1,n)}a_{b(2,n)}a_{b(3,n)}a_{b(4,n)}\dots \end{aligned}$$

Không khó để thấy

$$b(1, s) = \begin{cases} s^2 & \text{nếu } s \text{ lẻ,} \\ (s - 1)^2 + 1 & \text{nếu } s \text{ chẵn.} \end{cases}$$

Từ đó ta có

$$b(r, s) = \begin{cases} s^2 - (r - 1) & \text{nếu } s \text{ lẻ và } s \ge r, \\ (s - 1)^2 + r & \text{nếu } s \text{ chẵn và } s \ge r. \end{cases} \tag{3}$$

Tương tự,

$$b(r, 1) = \begin{cases} (r - 1)^2 + 1 & \text{nếu } r \text{ lẻ,} \\ r^2 & \text{nếu } r \text{ chẵn} \end{cases}$$

và

$$b(r, s) = \begin{cases} (r - 1)^2 + s & \text{nếu } r \text{ lẻ và } r \ge s, \\ r^2 - (s - 1) & \text{nếu } r \text{ chẵn và } r \ge s. \end{cases} \tag{4}$$

Như vậy, nếu cố định $$r$$ thì $$b(r, s)$$ là hàm tăng chặt theo $$s$$ khi $$s \ge r$$. Tương tự, nếu $$s$$ cố định thì $$b(r, s)$$ là hàm tăng chặt theo $$r$$ khi $$r \ge s$$.

*a.* Giả sử rằng $$\alpha$$ là số hữu tỷ. Khi đó, tồn tại cặp số $$(N, p)$$ sao cho với mọi $$i \ge N$$ và $$K \in \mathbb{N}$$ ta có $$a_{i + K \cdot p} = a_i$$. Ta sẽ chứng minh rằng $$z_m$$ và $$s_n$$ là các số tuần hoàn với độ dài chu kỳ là ước số của $$2p$$.

Thật vậy, với dòng thứ $$m$$, gọi $$s(m)$$ là chỉ số của cột nằm bên phải cột thứ $$m$$ (do đó $$s(m) \ge m$$) sao cho $$a_{b(m, s(m))}$$ nằm trong phần tuần hoàn của $$\alpha$$. Số $$s(m)$$ như vậy tồn tại bởi tính tăng chặt của hàm $$b(r, s)$$ theo $$s$$ khi $$r$$ cố định và $$s \ge r$$. Vì $$s$$ và $$s + 2p$$ có cùng tính chẵn lẻ nên từ $$(3)$$ ta có với mọi $$s \ge s(m)$$:

$$\begin{aligned} b(m, s + 2p) - b(m, s) &= \begin{cases} (s + 2p)^2 - s^2 & \text{nếu } s \text{ lẻ,} \\ (s + 2p - 1)^2 - (s - 1)^2 & \text{nếu } s \text{ chẵn.} \end{cases} \\ &= \begin{cases} 2p \cdot (2s + 2p) & \text{nếu } s \text{ lẻ,} \\ 2p \cdot (2s + 2p - 2) & \text{nếu } s \text{ chẵn.} \end{cases} \end{aligned}$$

Hiệu số này luôn dương và là bội của $$p$$, do đó $$a_{b(m, s + 2p)} = a_{b(m, s)}$$ với mọi $$s \ge s(m)$$. Vậy ta đã chứng minh rằng tồn tại cặp số nguyên dương $$(s(m), 2p)$$ sao cho $$a_{b(m, s + 2p)} = a_{b(m, s)}$$ với mọi $$s \ge s(m)$$. Nói cách khác, $$z_m$$ là số tuần hoàn với độ dài chu kỳ là ước của $$2p$$ với mọi số nguyên dương $$m$$.

Bằng lập luận tương tự, với mỗi $$n$$, tồn tại số nguyên dương $$r(n) \ge n$$ sao cho với mọi $$r \ge r(n)$$ thì hiệu số $$b(r + 2p, n) - b(r, n)$$ luôn là một bội số dương của $$2p$$. Do đó, $$a_{b(r + 2p, n)} = a_{b(r, n)}$$. Vậy $$s_n$$ là số hữu tỷ với chu kỳ tuần hoàn có độ dài là một ước của $$2p$$ với mọi số nguyên dương $$n$$.

*b.* Để chứng minh chiều ngược lại của khẳng định *(a)* là sai, ta chỉ cần chỉ ra một số vô tỷ $$\alpha$$ sao cho tất cả các số $$z_m$$ và $$s_n$$ là hữu tỷ. Thật vậy, chọn

$$\alpha = \alpha_0 = 0,22\,3\,22\,333\,22\,33333\,22\,3333333\,22\dots$$

với số $$2$$ nằm trên hàng và cột đầu tiên còn số $$3$$ nằm ở các vị trí còn lại như trong Hình 7. Nói cách khác,

$$a_i = \begin{cases} 2 & \text{khi } i = k^2, k^2 + 1, \text{ với } k \in \mathbb{N}, \\ 3 & \text{ở các vị trí còn lại.} \end{cases}$$

Dễ thấy rằng $$z_1 = s_1 = 0,222222\dots = \frac{2}{9}$$ và $$z_m = s_n = 0,233333\dots = \frac{7}{30}$$ là các số hữu tỷ với mọi $$m, n \ge 2$$. Mặt khác, nằm giữa $$a_{k^2 + 1} = 2$$ và $$a_{(k + 1)^2} = 2$$ có đúng $$2k - 1$$ số $$3$$. Vì $$k$$ có thể lớn tùy ý, không tồn tại cặp $$(N, p)$$ sao cho $$a_{i + p} = a_i$$ với mọi $$i \ge N$$. Do đó $$\alpha$$ là số vô tỷ.

![Hình 7: Biểu diễn thập phân của alpha_0](/public/pi/tap7-so10/figures/fig-12-c4-alpha0.svg)
