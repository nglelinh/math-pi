---
layout: pi_article
issue_slug: "tap2-so09"
volume: 2
issue: 9
year: 2018
slug: "dinh-ly-erdos-ginzburg-ziv"
section: "Toán học và đời sống"
title: "Định lý Erdos - Ginzburg - Ziv"
author: "Trần Nam Dũng"
pages: "14–18"
lang: vi
permalink: /pi/tap2-so09/dinh-ly-erdos-ginzburg-ziv/
---

Hẳn nhiều bạn đọc, từ thời còn ngồi trên ghế nhà trường phổ thông, đã quen biết với Định lý Erdos – Ginzburg – Ziv. Định lý được phát biểu một cách đơn giản như sau:

**Định lý Erdos – Ginzburg – Ziv.** *Với $$n$$ là số nguyên dương lớn hơn 1, từ $$2n - 1$$ số nguyên bất kỳ, luôn tìm được $$n$$ số có tổng chia hết cho $$n$$.*

Định lý trên có nhiều cách chứng minh khác nhau, từ cách chứng minh chỉ sử dụng các công cụ sơ cấp đến các cách chứng minh hiện đại.

Bài viết này sẽ kể lại những câu chuyện về định lý Erdos – Ginzburg – Ziv, về các cách chứng minh của nó, cùng các câu chuyện thú vị và gợi mở về các mở rộng của định lý tuyệt vời này.

*Tác giả bài viết trân trọng cảm ơn GS. Lê Tự Quốc Thắng, Học viện Công nghệ Georgia – Hoa Kỳ, đã gợi ý chủ đề, thảo luận một số nội dung và cung cấp phép chứng minh sơ cấp cho định lý Erdos – Ginzburg – Ziv mà ông đã tìm ra, khi còn là một học sinh phổ thông.*

Để thuận tiện cho việc trình bày, dưới đây ta sẽ ký hiệu định lý Erdos – Ginzburg – Ziv bởi $$\text{EGZ}(n)$$.

## 1. Các kết quả đơn giản đầu tiên

Ta có kết quả đơn giản đầu tiên sau:

**Bổ đề 1.** *Với $$m, n$$ là các số nguyên dương lớn hơn 1, nếu $$\text{EGZ}(m)$$ và $$\text{EGZ}(n)$$ là các mệnh đề đúng thì $$\text{EGZ}(mn)$$ cũng là mệnh đề đúng.*

Bổ đề này khá hiển nhiên, và chúng tôi dành việc chứng minh cho bạn đọc, như một bài tập.

Do bổ đề 1, muốn chứng minh $$\text{EGZ}(n)$$ đúng với mọi $$n$$ nguyên dương lớn hơn 1, ta chỉ cần chứng minh $$\text{EGZ}(n)$$ đúng với mọi $$n$$ là số nguyên tố.

Với $$n = 2, 3$$, điều cần chứng minh là khá hiển nhiên. Dưới đây, chúng tôi trình bày một cách chứng minh sơ cấp cho $$\text{EGZ}(5)$$.

**Bài toán.** *Từ chín số nguyên bất kỳ, luôn tìm được năm số có tổng chia hết cho 5.*

*Cách giải.*

Chắc các bạn đều biết kết quả quen thuộc sau:

**Bổ đề 2.** *Với $$n$$ là số nguyên dương, từ $$n$$ số nguyên bất kỳ luôn tìm được một số chia hết cho $$n$$ hoặc một số số có tổng chia hết cho $$n$$.*

Kết quả đẹp đẽ và có nhiều ứng dụng này có cách chứng minh hết sức đơn giản và đẹp, như sau:

Kết luận của bổ đề hiển nhiên đúng khi $$n = 1$$.

Xét $$n > 1$$. Giả sử các số là $$a_1, a_2, \dots, a_n$$. Xét các số:

$$a_1, \quad a_1 + a_2, \quad \dots, \quad a_1 + a_2 + \dots + a_n.$$

Nếu có một trong các số trên chia hết cho $$n$$ thì ta có điều cần chứng minh. Trong trường hợp ngược lại, phải có hai số có cùng số dư khi chia cho $$n$$; giả sử là

$$a_1 + a_2 + \dots + a_i \quad \text{và} \quad a_1 + a_2 + \dots + a_j,$$

với $$1 \le i < j \le n$$.

Khi đó, hiển nhiên có

$$a_{i+1} + \dots + a_j$$

chia hết cho $$n$$.

Bổ đề được chứng minh.

Tiếp theo, ta có Nhận xét sau:

**Nhận xét 1.1.** *Nếu trong chín số nguyên có ít nhất ba số chia hết cho 5 thì kết luận của bài toán đúng.*

Thật vậy, kí hiệu $$a_1, a_2, \dots, a_9$$ là chín số nguyên thỏa mãn giả thiết của Nhận xét 1.1; và gọi $$k$$ là số số chia hết cho 5 ($$3 \le k \le 9$$) trong chín số đó, ta có:

- Nếu $$5 \le k \le 9$$ thì kết luận của Nhận xét là hiển nhiên.
- Xét $$k = 4$$. Không mất tổng quát, giả sử bốn số chia hết cho 5 là $$a_1, a_2, a_3, a_4$$. Khi đó, vì trong năm số còn lại không có số nào chia hết cho 5 nên theo bổ đề 2, tồn tại $$m$$ số, $$2 \le m \le 5$$, có tổng chia hết cho 5. Do $$0 \le 5 - m \le 3$$ nên bổ sung vào $$m$$ số đó $$5 - m$$ số đôi một khác nhau tùy ý trong các số $$a_1, a_2, a_3, a_4$$ ta sẽ có năm số có tổng chia hết cho 5.
- Với $$k = 3$$, bằng cách lấy ra năm số tùy ý trong sáu số không chia hết cho 5, rồi áp dụng các lập luận tương tự như ở trường hợp $$k = 4$$, ta cũng sẽ thu được năm số có tổng chia hết cho 5.

Quay trở lại bài toán.

Giả sử có chín số nguyên $$a_1, a_2, \dots, a_9$$.

Ta xét số dư của chín số trên khi chia cho 5. Nếu trong các số dư đó có đầy đủ các số dư có thể trong phép chia cho 5 (là $$0, 1, 2, 3, 4$$) thì bằng cách với mỗi $$r \in \{0; 1; 2; 3; 4\}$$, chọn ra một số có số dư là $$r$$ trong phép chia cho 5, sẽ được năm số có tổng chia hết cho 5. Trường hợp ngược lại (tức, trong chín số dư không có ít nhất một số dư nào đó trong các số dư $$0, 1, 2, 3, 4$$), sẽ phải có ít nhất ba số (trong chín số $$a_i$$) có cùng số dư trong phép chia cho 5. Kết hợp điều này với Nhận xét 1.1 và Nhận xét hiển nhiên sau, các bạn sẽ thấy kết luận của bài toán là một khẳng định đúng:

**Nhận xét 1.2.** *Với $$a$$ là một hằng số nguyên tùy ý, nếu kết luận của bài toán đúng cho chín số nguyên $$a_1 - a, a_2 - a, \dots, a_9 - a$$ thì nó cũng đúng cho chín số nguyên $$a_1, a_2, \dots, a_9$$.*

Bằng cách tương tự trên, ta có thể đi tiếp với $$n = 7$$, thậm chí $$n = 11$$. Tuy nhiên, không thể xử lý kiểu như vậy trong trường hợp tổng quát.

## 2. Hai cách chứng minh cho $$\text{EGZ}(p)$$

### Cách chứng minh thứ nhất

Nếu trong $$2p - 1$$ số có $$p$$ số có cùng số dư trong phép chia cho $$p$$ thì kết luận của định lý là hiển nhiên.

Giả sử không có $$p$$ số như nêu trên. Ta dễ dàng chứng minh được Nhận xét sau:

**Nhận xét 2.1.** *Có thể xếp $$2p - 1$$ số thành dãy $$a_1, a_2, b_2, a_3, b_3, \dots, a_p, b_p$$ sao cho*

$$a_i \not\equiv b_i \pmod p,$$

*với mọi $$i = 2, 3, \dots, p$$.*

Tiếp theo, đặt $$b_1 = a_1$$, ta có Nhận xét sau:

**Nhận xét 2.2.** *Với mỗi $$k = 1, 2, \dots, p$$ có thể tìm được $$k$$ tổng, mỗi tổng có dạng*

$$\sum_{i=1}^k c_i, \quad c_i \in \{a_i; b_i\} \text{ với mọi } i = 1, 2, \dots, k,$$

*sao cho $$k$$ tổng này có số dư đôi một khác nhau trong phép chia cho $$p$$.*

Ta chứng minh Nhận xét trên bằng quy nạp theo $$k$$.

- Kết luận của Nhận xét hiển nhiên đúng, khi $$k = 1$$.
- Giả sử kết luận của Nhận xét đã đúng với mọi $$1 \le k < p$$, và giả sử $$S_1, S_2, \dots, S_k$$ là $$k$$ tổng như vậy.
- Xét $$2k$$ tổng

$$S'_i = S_i + a_{k+1} \quad \text{và} \quad S''_i = S_i + b_{k+1}, \quad \text{với } i = 1, 2, \dots, k.$$

Từ giả thiết quy nạp suy ra, xét theo modulo $$p$$ thì $$k$$ tổng đầu đôi một khác nhau và $$k$$ tổng cuối đôi một khác nhau. Hơn nữa, $$k$$ tổng cuối không thể là hoán vị của $$k$$ tổng đầu, vì nếu trái lại thì

$$\sum_{i=1}^k S'_i \equiv \sum_{i=1}^k S''_i \pmod p,$$

dẫn tới $$k a_{k+1} \equiv k b_{k+1} \pmod p$$; suy ra, $$a_{k+1} \equiv b_{k+1} \pmod p$$, mâu thuẫn với giả thiết của Nhận xét.

Vì vậy, trong các số $$S''_i$$ có một số, chẳng hạn $$S''_j$$ không đồng dư với bất cứ một $$S'_i$$ nào, theo modulo $$p$$. Do đó, ta có $$k + 1$$ tổng $$S_1, S_2, \dots, S_k, S''_j$$ thỏa mãn yêu cầu của Nhận xét.

Theo nguyên lý quy nạp, Nhận xét 2.2 được chứng minh.

Nhận xét 2.2 với $$k = p$$ cho thấy tồn tại một tổng của $$p$$ số chia hết cho $$p$$.

$$\text{EGZ}(n)$$ được chứng minh.

*Một câu hỏi dành cho bạn đọc:* Trong toàn bộ chứng minh trên, tính nguyên tố của $$p$$ đã được sử dụng ở những chỗ nào?

### Cách chứng minh thứ hai

Giả sử ngược lại, tồn tại $$2p - 1$$ số nguyên $$a_1, a_2, \dots, a_{2p-1}$$, sao cho mọi tổng $$p$$ số đôi một phân biệt trong $$2p - 1$$ số đó đều không chia hết cho $$p$$. Khi đó, theo định lý Fermat nhỏ, ta có

$$(a_{i_1} + a_{i_2} + \dots + a_{i_p})^{p-1} \equiv 1 \pmod p,$$

với mọi $$1 \le i_1 < i_2 < \dots < i_p \le 2p - 1$$.

Suy ra

$$\sum_{1 \le i_1 < i_2 < \dots \le 2p-1} (a_{i_1} + a_{i_2} + \dots + a_{i_p})^{p-1} \equiv C_{2p-1}^p \pmod p. \qquad (1)$$

Dễ thấy $$C_{2p-1}^p$$ không chia hết cho $$p$$. Vì thế, ta sẽ thu được mâu thuẫn, nếu chứng minh được vế trái của đồng dư thức trên chia hết cho $$p$$.

Đặt $$T_{i_1 i_2 \dots i_p} = (a_{i_1} + a_{i_2} + \dots + a_{i_p})^{p-1}$$, ta có

$$T_{i_1 i_2 \dots i_p} = \sum_{(t_1, t_2, \dots, t_p)} \frac{(p - 1)!}{t_1! t_2! \dots t_p!} a_{i_1}^{t_1} a_{i_2}^{t_2} \dots a_{i_p}^{t_p}, \qquad (2)$$

trong đó, tổng lấy theo tất cả các bộ có thứ tự các số tự nhiên $$(t_1, t_2, \dots, t_p)$$ thỏa mãn

$$t_1 + t_2 + \dots + t_p = p - 1.$$

Dễ thấy, mỗi số hạng trong tổng (2) sẽ xuất hiện trong $$C_{2p-1-r}^{p-r}$$ tổng $$T_{i_1 i_2 \dots i_p}$$, với $$r$$ là số số khác 0 trong bộ $$(t_1, t_2, \dots, t_p)$$ ứng với số hạng đó.

Vì thế, vế trái của đồng dư thức (1) là một tổng của các số hạng có dạng

$$C_{2p-1-r}^{p-r} \frac{(p - 1)!}{t_1! t_2! \dots t_p!} a_{i_1}^{t_1} a_{i_2}^{t_2} \dots a_{i_p}^{t_p}.$$

Mà $$C_{2p-1-r}^{p-r} \frac{(p - 1)!}{t_1! t_2! \dots t_p!}$$ chia hết cho $$p$$ (do $$1 \le r \le p - 1$$), nên suy ra vế trái của (1) chia hết cho $$p$$.

Ta nhận được mâu thuẫn, và do đó, định lý được chứng minh.

## 3. Đôi dòng lịch sử

$$\text{EGZ}(n)$$ được phát biểu và chứng minh lần đầu tiên vào năm 1961, với cách chứng minh thứ nhất. Đây cũng chính là cách chứng minh mà GS. Lê Tự Quốc Thắng đã tìm ra một cách độc lập, khi còn là một học sinh lớp 11 (với một số gợi ý từ một bài toán khác). Cách chứng minh thứ hai thuộc về N. Zimmerman, được Alon và Dubiner nhắc đến trong một bài viết rất hay về nhiều kết quả liên quan đến $$\text{EGZ}(n)$$.

Alon và Dubiner đã đưa ra năm cách chứng minh cho $$\text{EGZ}(n)$$, trong đó có hai cách chứng minh nêu trên. Cách chứng minh thứ ba, thuộc về Alon, được dựa trên định lý Chevalley – Warning về đa thức trên trường hữu hạn.

## 4. Mở rộng định lý Erdos – Ginzburg – Ziv và lời kết

Để thuận tiện cho việc trình bày các kết quả trong phần dưới đây, ta gọi $$s(k, n)$$ là số nguyên dương nhỏ nhất sao cho từ $$s(k, n)$$ điểm bất kỳ trong $$\mathbb{Z}^k$$, luôn tìm được $$n$$ điểm có tổng các tọa độ chia hết cho $$n$$.

Mở rộng bậc hai của $$\text{EGZ}(n)$$ được đưa ra bởi Kemnitz, vào năm 1981:

**Giả thuyết 1.** *Từ $$4n - 3$$ điểm nguyên bất kỳ trong mặt phẳng, luôn tìm được $$n$$ điểm có tổng các tọa độ chia hết cho $$n$$.*

Kemnitz chứng minh được rằng, nếu giả thuyết đúng cho $$m$$ và $$n$$ thì nó cũng sẽ đúng cho $$m \cdot n$$; từ đó quy việc kiểm tra Giả thuyết 1 về trường hợp $$n = p$$, với $$p$$ là một số nguyên tố. Ông cũng chứng minh được rằng, giả thuyết đúng khi $$p = 2, 3, 5$$ và $$7$$.

Bằng cách sử dụng định lý Chevalley–Warning, Alon và Dubiner chứng minh được rằng Giả thuyết 1 đúng nếu thay $$4p - 3$$ bởi $$6p - 5$$, và với $$p$$ đủ lớn thì bởi $$5p - 2$$. Ronyai đã đi gần đến đích, khi chứng minh được Giả thuyết 1 đúng cho $$4p - 2$$, thay vì $$4p - 3$$. *Cuối cùng, vào tháng 10 năm 2003, Reiher, một sinh viên đại học đã đưa ra một chứng minh đơn giản và đẹp đẽ cho Giả thuyết 1, bằng cách sử dụng một cách thông minh định lý Chevalley–Warning. Theo Savchev và Chen thì cùng thời gian này, C. di Fiore, một học sinh phổ thông, cũng tìm ra một cách chứng minh tương tự.*

Trường hợp $$k = 3$$, kết quả tốt nhất cho đến nay thuộc về Elsholtz: Với $$n$$ lẻ thì $$s(3, n) \ge 9n - 8$$.

Có nhiều dấu hiệu cho thấy giả thuyết sau là đúng:

**Giả thuyết 2.** *Với $$n$$ lẻ thì $$s(3, n) = 9n - 8$$.*

Chẳng hạn, Gao, Hou, Schmid và Thangadurai đã chứng minh được giả thuyết đúng, nếu $$n = 3^a \cdot 5^b$$; còn Bhowmik và Schlage–Puchta thì chứng minh được

$$s(3, n) \le (9 + o(1)) \cdot n,$$

khi $$n$$ dần đến vô cùng.

Khi $$n$$ chẵn thì tình hình khó khăn hơn. Chỉ có giả thuyết

$$s(3, n) = 8n - 7,$$

được kiểm chứng với một vài trường hợp: $$n = 2^a$$ và $$n = 2^a \cdot 3$$.

Với $$k = 4$$, Edel, Elsholtz, Geroldinger, Kubertin và Rackham chứng minh được rằng, *nếu $$n$$ lẻ thì*

$$s(4, n) \ge 20n - 19.$$

Ở trường hợp $$k = 5$$, Rackham và Edel, độc lập với nhau, đã xây dựng ví dụ để chứng minh được rằng, *với $$n$$ lẻ thì*

$$s(5, n) \ge 42n - 41.$$

Hơn nữa, Edel đã nâng các ví dụ của mình lên các chiều cao hơn, để có các đánh giá (cũng cho $$n$$ lẻ):

$$s(r, n) \ge c_r \cdot (n - 1) + 1,$$

trong đó, $$c_5 = 42, c_6 = 96$$ và $$c_7 = 196$$.

Như vậy, ngay cả trong trường hợp $$k = 3$$, vẫn còn quá nhiều ẩn số, nhiều câu hỏi đang chờ lời giải đáp.

Khi chứng minh được những kết quả đẹp đẽ cho trường hợp hai chiều, Reiher vừa tốt nghiệp THPT, còn Di Fiore đang là học sinh THPT! Reiher có bốn lần đoạt Huy chương Vàng IMO, và chứng minh được Giả thuyết 1 sau lần cuối cùng đoạt Huy chương Vàng. Di Fiore cũng có Huy chương Vàng IMO. Những điều này thật khích lệ cho các bạn trẻ: *những giả thuyết toán học đâu chỉ dành cho các tên tuổi đã thành danh, những nhà toán học chuyên nghiệp!*

Vì thế, bạn hãy thử tấn công trường hợp $$k \ge 3$$ chiều, nơi tất cả vẫn còn là ẩn số.

### Tài liệu tham khảo

1. N. Alon and M. Dubiner, *Zero-sum sets of prescribed size*, in Combinatorics, Paul Erdos is Eighty, Vol. 1, Bolyai Soc. Math. Stud., Janos Bolyai Math. Soc., Budapest, 1993, pp. 33 – 50.
2. P. Erdos, A. Ginzburg and A. Ziv, *Theorem in additive number theory*, Bull. Res. Council Israel 10F, 1961, 41–43.
3. A. Kemnitz, *On a lattice point problem*, Ars. Combin. 16, 1983, pp. 151 – 160.
4. L. Ronyai, *On a conjecture of Kemnitz*, Combinatorica 20, 2000, pp. 569 – 573.
5. S. Savchev and F. Chen, *Kemnitz's conjecture revisited*, Discrete Math. 297, 2005, pp. 196 – 201.
6. Christian Elsholtz, *An Alternative Proof on Four-Dimensional Zero-Sums*, RMS-Lecture Notes Series No. 23, 2016, pp. 29 – 36.
7. Y. Edel, C. Elsholtz, A. Geroldinger, S. Kubertin and L. Rackham, *Zero-sum problems in finite abelian groups and affine caps*, Quarterly J. Math., Oxford II. Ser. 58, 2007, pp. 159 – 186.
