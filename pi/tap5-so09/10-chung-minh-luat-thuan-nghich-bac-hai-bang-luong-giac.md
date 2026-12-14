---
layout: pi_article
issue_slug: "tap5-so09"
volume: 5
issue: "9"
year: 2021
slug: "chung-minh-luat-thuan-nghich-bac-hai-bang-luong-giac"
section: "Học cùng Pi"
title: "Chứng minh luật thuận nghịch bậc hai bằng lượng giác"
author: "Trần Nam Dũng"
pages: "40–43"
lang: vi
permalink: /pi/tap5-so09/chung-minh-luat-thuan-nghich-bac-hai-bang-luong-giac/
---

*Trần Nam Dũng[^1]*

[^1]: Trường PTNK, Đại học Quốc gia Tp Hồ Chí Minh.

Trong lý thuyết thặng dư bậc hai, luật thuận nghịch bậc hai là một trong những kết quả then chốt giúp chúng ta xây dựng được thuật toán tính ký hiệu Legendre và tổng quát hơn là ký hiệu Jacobi.

Để bạn đọc tiện theo dõi, chúng ta nhắc lại một số khái niệm và ký hiệu. Cho số nguyên tố lẻ $$p$$. Một số nguyên $$a$$ được gọi là *thặng dư bậc hai modulo $$p$$* nếu $$(a,p)=1$$ (nghĩa là $$a$$ không chia hết cho $$p$$) và tồn tại số nguyên $$x$$ sao cho $$a \equiv x^2$$. Trong trường hợp $$(a,p)=1$$ và không tồn tại số nguyên $$x$$ như vậy, ta nói $$a$$ là *không thặng dư bậc hai modulo $$p$$*.

Với $$a$$ là số nguyên và $$p$$ là số nguyên tố lẻ, *ký hiệu Legendre* $$\left(\dfrac{a}{p}\right)$$ được định nghĩa như sau.

Nếu $$a$$ chia hết cho $$p$$ thì $$\left(\dfrac{a}{p}\right)=0$$, nếu $$a$$ là thặng dư bậc hai modulo $$p$$ thì $$\left(\dfrac{a}{p}\right)=1$$ và nếu $$a$$ là không thặng dư bậc hai modulo $$p$$ thì $$\left(\dfrac{a}{p}\right)=-1$$.

Theo định nghĩa trên, rõ ràng nếu $$a \equiv b \pmod{p}$$ thì $$\left(\dfrac{a}{p}\right)=\left(\dfrac{b}{p}\right)$$. Tính chất đơn giản này sẽ giúp chúng ta tính ký hiệu Legendre một cách dễ dàng hơn. Ta có tiêu chuẩn quan trọng sau đây (tiêu chuẩn này đôi khi được dùng để định nghĩa ký hiệu Legendre).

**Định lý 1 (Tiêu chuẩn Euler).** *Cho $$p$$ là số nguyên tố lẻ và $$a$$ là số nguyên không chia hết cho $$p$$. Khi đó*

$$\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod{p}.$$

Định lý này có chứng minh khá đơn giản.

*Chứng minh.* Nếu $$a$$ là thặng dư bình phương thì vế trái bằng $$1$$, còn vế phải, do $$a \equiv x^2$$ nên $$a^{\frac{p-1}{2}} \equiv (x^2)^{\frac{p-1}{2}} = x^{p-1} \equiv 1 \pmod{p}$$ theo định lý nhỏ Fermat.

Nếu $$a$$ là không thặng dư bình phương thì vế trái bằng $$-1$$. Ta chứng minh vế phải cũng bằng $$-1$$. Đặt $$X = \{1, 2, \dots, p-1\}$$. Với mỗi $$x \in X$$, tồn tại duy nhất $$x' \in X$$ sao cho $$xx' \equiv a \pmod{p}$$. Do $$a$$ là không thặng dư bình phương nên $$x'$$ khác $$x$$. Như vậy tập hợp $$X$$ có thể được chia thành các cặp số có tích bằng $$a$$. Vì $$\lvert X\rvert = p-1$$ nên có tất cả $$(p-1)/2$$ cặp như vậy. Từ lập luận trên suy ra tích của tất cả các số thuộc $$X$$ sẽ đồng dư với $$a^{\frac{p-1}{2}}$$ modulo $$p$$. Nói cách khác,

$$a^{\frac{p-1}{2}} \equiv (p-1)! \pmod{p}.$$

Lại có, theo định lý Wilson,

$$(p-1)! \equiv -1 \pmod{p}.$$

Vì thế $$a^{\frac{p-1}{2}} \equiv -1 \pmod{p}$$. Định lý được chứng minh.

Từ tiêu chuẩn này, ta suy ra tính nhân tính của ký hiệu Legendre:

**Hệ quả 1.** *Ta có, với mọi số nguyên $$a, b$$ và số nguyên tố $$p$$,*

$$\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right).$$

Đây là tính chất quan trọng giúp chúng ta tính ký hiệu Legendre. Tuy nhiên, tính chất này cũng chỉ giúp ta quy về tính một ký hiệu Legendre dựa vào một số ký hiệu Legendre khác. Chẳng hạn,

$$\left(\frac{30}{37}\right) = \left(\frac{2}{37}\right)\left(\frac{3}{37}\right)\left(\frac{5}{37}\right).$$

Nhưng còn làm sao tính được các ký hiệu Legendre kia (như các ký hiệu ở vế phải của đẳng thức trên) thì, nếu áp dụng tiêu chuẩn Euler ở trên, ta lại phải thực hiện các tính toán cồng kềnh. Như là một ví dụ, để tính toán ký hiệu Legendre $$\left(\dfrac{5}{37}\right)$$ bằng công thức Euler, ta cần phải tính giá trị của $$5^{18}$$ modulo $$37$$! Với số nguyên tố $$p$$ lớn (điều này thường dẫn đến giá trị $$a$$ lớn) thì việc này khá là vất vả. **Luật thuận nghịch bậc hai** dưới đây là giải pháp tuyệt hảo cho vấn đề này.

**Định lý 2 (Luật thuận nghịch bậc hai).** *Cho $$p, q$$ là các số nguyên tố lẻ phân biệt. Khi đó ta có*

$$\left(\frac{p}{q}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \left(\frac{q}{p}\right).$$

Trước khi đi chứng minh luật thuận nghịch bậc hai. Ta sẽ dùng luật này cùng với các tính chất của ký hiệu Legendre để kiểm tra xem, chẳng hạn $$105$$ có phải là thặng dư bậc hai modulo $$2017$$ hay không. Lưu ý rằng $$2017$$ là một số nguyên tố và $$105 = 3 \cdot 5 \cdot 7$$ nên theo tính nhân của ký hiệu Legendre ta có:

$$\left(\frac{105}{2017}\right) = \left(\frac{3}{2017}\right)\left(\frac{5}{2017}\right)\left(\frac{7}{2017}\right).$$

Áp dụng luật thuận nghịch bậc hai, ta có

$$\begin{aligned}
\left(\frac{3}{2017}\right) &= \left(\frac{2017}{3}\right) = \left(\frac{1}{3}\right) = 1 && (\text{do } 2017 \equiv 1 \pmod{3}), \\
\left(\frac{5}{2017}\right) &= \left(\frac{2017}{5}\right) = \left(\frac{2}{5}\right) = -1 && (\text{do } 2017 \equiv 2 \pmod{5}), \\
\left(\frac{7}{2017}\right) &= \left(\frac{2017}{7}\right) = \left(\frac{1}{7}\right) = 1 && (\text{do } 2017 \equiv 1 \pmod{7}).
\end{aligned}$$

Suy ra $$\left(\dfrac{105}{2017}\right) = 1 \cdot (-1) \cdot 1 = -1$$. Điều này cho thấy $$105$$ là không thặng dư bình phương modulo $$2017$$.

Trong các tài liệu về lý thuyết số, luật thuận nghịch bậc hai thường được chứng minh thông qua bổ đề Gauss và đánh giá tổng $$T(a, p) = \sum_{j=1}^{\frac{p-1}{2}} \left[\frac{ja}{p}\right]$$ (xem [2], [3]). Trong bài viết này, chúng ta sẽ giới thiệu một cách chứng minh khác, được đề xuất bởi G. Eisenstein vào năm 1845 và đăng trong *tạp chí Crelle số 29*. Chứng minh này được trích từ cuốn sách [1] của J. P. Serre.

Với mỗi số nguyên tố $$p$$, chúng ta ký hiệu $$\mathbb{Z}_p$$ là tập hợp các lớp đồng dư modulo $$p$$. Như vậy, một phần tử của $$\mathbb{Z}_p$$ có dạng $$[a] = \{b \in \mathbb{Z};\, b \equiv a \pmod{p}\}$$ – tập hợp tất cả các số nguyên đồng dư $$a \bmod p$$, với $$a$$ là một số nguyên. Tập hợp $$\mathbb{Z}_p$$ là một *vành* với các phép toán được cảm sinh từ phép cộng và phép nhân trên $$\mathbb{Z}$$:

$$\begin{aligned}
[a] + [b] &= [a+b], \\
[a] \cdot [b] &= [a \cdot b].
\end{aligned}$$

Ký hiệu $$\mathbb{Z}_p^* = \mathbb{Z}_p \setminus [0]$$ là tập hợp các lớp thặng dư khả nghịch của $$\mathbb{Z}_p$$. Đây là một *nhóm* đối với phép nhân. (Về cơ bản, đây là một cách diễn đạt khác của sự kiện mà ta đã đề cập ở trên: với mọi số nguyên $$a$$ không chia hết cho $$p$$, luôn tồn tại một số nguyên $$b$$ để $$ab \equiv 1 \pmod{p}$$).

Chúng ta cũng bắt đầu bằng bổ đề Gauss. Giả sử $$p$$ là số nguyên tố lẻ. Xét $$S = \left\{1, 2, \dots, \frac{p-1}{2}\right\}$$. Khi đó $$\mathbb{Z}_p^* = S \cup -S$$, trong đó $$-S$$ ký hiệu tập hợp các phần tử có dạng $$-s$$, trong đó $$s \in S$$. Với mỗi $$s \in S$$ và $$a \in \mathbb{Z}_p^*$$ ta viết $$as$$ dưới dạng $$as = e_s(a) s_a$$ với $$e_s(a) = \pm 1$$ và $$s_a \in S$$.

**Bổ đề 1 (Gauss).** *Với mọi số nguyên $$a$$ không chia hết cho $$p$$, ta có đẳng thức*

$$\left(\frac{a}{p}\right) = \prod_{s \in S} e_s(a).$$

*Chứng minh.* Đầu tiên chú ý rằng nếu $$s$$ và $$s'$$ là hai phần tử phân biệt thuộc $$S$$ thì $$s_a \neq s'_a$$. Thật vậy, trong trường hợp ngược lại, ta sẽ có $$s = \pm s'$$, trái với cách chọn $$S$$. Điều này chứng tỏ rằng $$s \mapsto s_a$$ là song ánh từ $$S$$ vào chính nó. Nhân các đẳng thức $$as = e_s(a)s_a$$ với $$s$$ chạy trên $$S$$, ta thu được đẳng thức sau đây trong $$\mathbb{Z}_p$$:

$$a^{\frac{p-1}{2}} \prod_{s \in S} s = \left(\prod_{s \in S} e_s(a)\right) \prod_{s \in S} s_a = \left(\prod_{s \in S} e_s(a)\right) \prod_{s \in S} s.$$

Do đó $$a^{\frac{p-1}{2}} = \left(\prod_{s \in S} e_s(a)\right)$$. Bổ đề được chứng minh vì $$\left(\dfrac{a}{p}\right) = a^{\frac{p-1}{2}}$$ trong $$\mathbb{Z}_p$$.

Ta hãy xét ví dụ với $$a=2$$. Ta có $$e_s(2) = 1$$ nếu $$2s \le \frac{p-1}{2}$$ và $$e_s(2) = -1$$ trong trường hợp ngược lại. Từ đây ta suy ra $$\left(\dfrac{2}{p}\right) = (-1)^{n(p)}$$, trong đó $$n(p)$$ là số các số nguyên $$s$$ sao cho $$\frac{p-1}{4} < s \le \frac{p-1}{2}$$. Dễ thấy nếu $$p$$ có dạng $$4k \pm 1$$ thì $$n(p) = k$$. Từ đó ta suy ra kết quả sau.

**Hệ quả 2.** *Với mọi số nguyên tố lẻ $$p$$,*

$$\left(\frac{2}{p}\right) = \begin{cases} 1 & \text{nếu } p \equiv \pm 1 \pmod{8}, \\ -1 & \text{nếu } p \equiv \pm 3 \pmod{8}. \end{cases}$$

Hệ quả này sẽ giúp chúng ta tính giá trị $$\left(\dfrac{2}{p}\right)$$ vì luật thuận nghịch bậc hai chỉ áp dụng cho các số nguyên tố lẻ.

Tiếp theo, ta có bổ đề sau đây về đa thức lượng giác, thoạt nhìn có vẻ không liên quan gì đến số học.

**Bổ đề 2.** *Cho $$m$$ là số nguyên dương lẻ. Ta có*

$$\frac{\sin mx}{\sin x} = (-4)^{\frac{m-1}{2}} \prod_{1 \le j \le (m-1)/2} \left(\sin^2 x - \sin^2 \frac{2\pi j}{m}\right).$$

*Chứng minh.* Bổ đề này có thể chứng minh khá sơ cấp như sau. Trước hết, ta chỉ ra $$\frac{\sin mx}{\sin x}$$ là một đa thức bậc $$\frac{m-1}{2}$$ của $$\sin^2 x$$ và có hệ số cao nhất bằng $$(-4)^{\frac{m-1}{2}}$$. Theo công thức De Moivre

$$\begin{aligned}
\cos mx + i \sin mx &= (\cos x + i \sin x)^m \\
&= \sum_{j=0}^{(m-1)/2} (-1)^j C_m^{2j} \cos^{m-2j} x \cdot \sin^{2j} x + i \sum_{j=0}^{(m-1)/2} (-1)^j C_m^{2j+1} \cos^{m-2j-1} x \cdot \sin^{2j+1} x.
\end{aligned}$$

So sánh phần thực và phần ảo, suy ra

$$\begin{aligned}
\frac{\sin mx}{\sin x} &= \sum_{j=0}^{(m-1)/2} (-1)^j C_m^{2j+1} \cos^{m-2j-1} x \cdot \sin^{2j} x \\
&= \sum_{j=0}^{(m-1)/2} (-1)^j C_m^{2j+1} (1 - \sin^2 x)^{\frac{m-2j-1}{2}} \cdot \sin^{2j} x.
\end{aligned}$$

Đây rõ ràng là một đa thức của $$\sin^2 x$$. Hơn nữa, hệ số của $$\sin^{m-1} x = (\sin^2 x)^{\frac{m-1}{2}}$$ ở đa thức vế trái bằng

$$\sum_{j=0}^{(m-1)/2} (-1)^j (-1)^{\frac{m-2j-1}{2}} C_m^{2j+1} = (-1)^{\frac{m-1}{2}} \sum_{j=0}^{(m-1)/2} C_m^{2j+1} = (-1)^{\frac{m-1}{2}} 2^{m-1} = (-4)^{\frac{m-1}{2}}.$$

Trong lập luận trên, ta đã sử dụng các hệ thức quen thuộc $$\sum_{j=0}^{(m-1)/2} C_m^{2j+1} = \sum_{j=0}^{(m-1)/2} C_m^{2j} = 2^{m-1}$$.

Như vậy, $$\frac{\sin mx}{\sin x}$$ với $$m$$ lẻ là một đa thức bậc $$\frac{m-1}{2}$$ với hệ số cao nhất bằng $$(-4)^{\frac{m-1}{2}}$$ của $$\sin^2 x$$. Hơn nữa, dễ thấy đa thức này có các nghiệm là $$\sin^2 \frac{2\pi j}{m}$$ với $$j = 1, 2, \dots, (m-1)/2$$. Từ đó ta có điều phải chứng minh.

Bây giờ ta sẽ trình bày phép chứng minh Định lý 2. Xét $$p, q$$ là hai số nguyên tố lẻ khác nhau. Tương tự như ở trên, đặt $$S = \left\{1, 2, \dots, \frac{p-1}{2}\right\}$$. Theo bổ đề Gauss, ta có

$$\left(\frac{q}{p}\right) = \prod_{s \in S} e_s(q).$$

Đẳng thức $$qs = e_s(q)s_q$$ trong $$\mathbb{Z}_p$$ chứng tỏ rằng

$$\sin \frac{2\pi}{p} qs = e_s(q) \sin \frac{2\pi}{p} s_q.$$

Nhân các đẳng thức này lại với nhau, với $$s$$ chạy trên tập hợp $$S$$, và chú ý rằng $$s \mapsto s_q$$ là song ánh, ta được

$$\left(\frac{q}{p}\right) = \prod_{s \in S} e_s(q) = \prod_{s \in S} \sin \frac{2\pi qs}{p} \Big/ \sin \frac{2\pi s}{p}.$$

Áp dụng bổ đề 2 với $$m = q$$, ta có thể viết lại đẳng thức này như sau

$$\left(\frac{q}{p}\right) = \prod_{s \in S} (-4)^{\frac{q-1}{2}} \prod_{t \in T} \left(\sin^2 \frac{2\pi s}{p} - \sin^2 \frac{2\pi t}{q}\right) = (-4)^{\frac{(p-1)(q-1)}{4}} \prod_{s \in S, t \in T} \left(\sin^2 \frac{2\pi s}{p} - \sin^2 \frac{2\pi t}{q}\right)$$

trong đó $$T = \left\{1, 2, \dots, \frac{q-1}{2}\right\}$$.

Thay đổi vai trò của $$p$$ và $$q$$, ta thu được đẳng thức tương tự:

$$\left(\frac{p}{q}\right) = (-4)^{\frac{(p-1)(q-1)}{4}} \prod_{s \in S, t \in T} \left(\sin^2 \frac{2\pi t}{q} - \sin^2 \frac{2\pi s}{p}\right).$$

Các thừa số tạo nên $$\left(\dfrac{q}{p}\right)$$ và $$\left(\dfrac{p}{q}\right)$$ ở hai công thức nhận được ở trên chỉ khác nhau về dấu. Có tất cả $$\frac{(p-1)(q-1)}{4}$$ thừa số như vậy. Vì thế ta có

$$\left(\frac{q}{p}\right) = \left(\frac{p}{q}\right) (-1)^{\frac{(p-1)(q-1)}{4}}.$$

Đây chính là công thức cần tìm.

Thật là một chứng minh kỳ lạ, đúng không các bạn?

**Tài liệu tham khảo**

[1]. J. P. Serre, *A Course in Arithmetic*, Springer 1996.

[2]. Hà Huy Khoái, *Số học và thuật toán*, NXB ĐHQG Hà Nội 2003.

[3]. Viktor Shoup, *A Computational Introduction to Number Theory and Algebra*, ebook.
