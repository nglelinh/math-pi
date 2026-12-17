---
layout: pi_article
issue_slug: "tap8-so09"
section: "Học cùng Pi"
title: "Về bài toán phương trình hàm trong đề thi chọn học sinh giỏi dự thi Olympic Toán Quốc tế 2004"
author: "Nguyễn Tài Chung"
pages: "33–39"
lang: vi
permalink: /pi/tap8-so09/ve-bai-toan-phuong-trinh-ham-imo-2004/
---

**Nguyễn Tài Chung** *(THPT Chuyên Trần Phú, Hải Phòng)*

## A. Giới thiệu

Trong đề thi chọn học sinh giỏi dự thi Olympic Toán Quốc tế 2004 có bài toán phương trình hàm sau:

> **Bài toán 1 (Việt Nam TST 2004).** Tìm tất cả các giá trị của $$a$$ sao cho tồn tại duy nhất một hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn
>
> $$f\left(x^2 + y + f(y)\right) = f(x)^2 + ay, \tag{1}$$
>
> với mọi số thực $$x, y$$.

Trong bài viết này, chúng tôi trình bày lời giải cho bài toán 1 (mục B); đề xuất và giải bài toán 2; để từ đó giải được phiên bản nâng cao: *Tìm tất cả các hàm số $$f$$ thỏa mãn $$(1)$$, với $$a$$ là một số thực cho trước.* Trong mục cuối cùng (mục D), chúng tôi đề cập đến một số bài toán liên quan đến phương trình hàm $$(1)$$ khi giả thiết $$f : \mathbb{R} \to \mathbb{R}$$ được thay bởi $$f : \mathbb{R}^+ \to \mathbb{R}^+$$. Sự thay đổi đó dẫn đến những bài toán khó hơn và phương pháp giải cũng có sự khác biệt căn bản.

## B. Lời giải bài toán 1

Nhận thấy rằng nếu $$a = 0$$ thì có hai hàm số thỏa mãn $$(1)$$ là $$f(x) = 0, \forall x \in \mathbb{R}$$ và $$f(x) = 1, \forall x \in \mathbb{R}$$.

Xét $$a \ne 0$$. Thay $$x = 0$$ vào $$(1)$$ ta được

$$f\left(y + f(y)\right) = (f(0))^2 + ay,$$

với mọi $$y \in \mathbb{R}$$. Từ đó suy ra $$f$$ là toàn ánh từ $$\mathbb{R}$$ lên $$\mathbb{R}$$. Nói riêng, $$f^{-1}(\{0\})$$, nghịch ảnh của $$0$$, là khác rỗng, hay tồn tại $$b \in \mathbb{R}$$ sao cho $$f(b) = 0$$. Thế $$y = b$$ vào $$(1)$$, ta thu được

$$f(x^2 + b) = f(x)^2 + ab, \tag{2}$$

với mọi $$x \in \mathbb{R}$$. Trong $$(2)$$, thay $$x$$ bởi $$-x$$ dẫn đến $$f(x^2 + b) = (f(-x))^2 + ab$$ với mọi $$x \in \mathbb{R}$$. Kết hợp với $$(2)$$, ta được

$$f(x)^2 = f(-x)^2, \tag{3}$$

với mọi $$x \in \mathbb{R}$$. Trong $$(3)$$, chọn $$x = b$$, ta có $$f(-b) = 0$$. Trong $$(1)$$, chọn $$y = -b$$ ta được

$$f(x^2 - b) = f(x)^2 - ab, \tag{4}$$

với mọi $$x \in \mathbb{R}$$. Từ $$(4)$$ và $$(2)$$, ta suy ra

$$f(x^2 + b) - f(x^2 - b) = 2ab, \tag{5}$$

với mọi $$x \in \mathbb{R}$$. Thế $$x = 0$$ vào $$(5)$$, ta được $$f(b) - f(-b) = 2ab$$, dẫn đến $$0 = 2ab$$ và do đó $$b = 0$$. Nghĩa là, $$f^{-1}(\{0\}) = \{0\}$$, hay $$f(x) \ne 0$$ khi và chỉ khi $$x \ne 0$$. Trong $$(1)$$, chọn $$y = 0$$, ta được

$$f(x^2) = f(x)^2, \tag{6}$$

với mọi $$x \in \mathbb{R}$$. Nói riêng, với $$x = 1$$ thì $$f(1) = f(1)^2$$, chứng tỏ $$f(1) = 1$$ (do $$f(1) \ne 0$$).

Trong $$(1)$$, thế $$y = 1$$ ta được:

$$f(x^2 + 2) = f(x)^2 + a = f(x^2) + a, \tag{7}$$

với mọi $$x \in \mathbb{R}$$. Thay $$x = 0$$ vào $$(7)$$ ta được $$a = f(2)$$. Do vậy

$$a^2 = f(2)^2 = f(2^2) = f(4) = f\left((\sqrt{2})^2 + 2\right) = f(2) + a = 2a$$

và do đó $$a = 2$$ (bởi vì $$a \ne 0$$). Lúc này, $$(1)$$ trở thành

$$f\left(x^2 + y + f(y)\right) = f(x)^2 + 2y, \tag{8}$$

với mọi $$x, y \in \mathbb{R}$$. Trong $$(8)$$, thế $$y = -\frac{f(x)^2}{2}$$ ta được $$f\left(x^2 - \frac{f(x)^2}{2} + f\left(-\frac{f(x)^2}{2}\right)\right) = 0$$, nên $$x^2 - \frac{f(x)^2}{2} + f\left(-\frac{f(x)^2}{2}\right) = 0$$ (vì $$f^{-1}(\{0\}) = \{0\}$$), hay

$$f\left(-\frac{f(x)^2}{2}\right) = -x^2 + \frac{f(x)^2}{2}, \tag{9}$$

với mọi $$x \in \mathbb{R}$$. Trong $$(8)$$, thay $$y$$ bởi $$-\frac{f(y)^2}{2}$$ ta được

$$f\left(x^2 - \frac{f(y)^2}{2} + f\left(-\frac{f(y)^2}{2}\right)\right) = f(x)^2 - f(y)^2, \tag{10}$$

với mọi $$x, y \in \mathbb{R}$$. Từ $$(10)$$, bằng cách sử dụng $$(9)$$ ta được

$$f\left(x^2 - \frac{f(y)^2}{2} - y^2 + \frac{f(y)^2}{2}\right) = f(x)^2 - f(y)^2,$$

hay $$f(x^2 - y^2) = f(x)^2 - f(y)^2$$, với mọi $$x, y \in \mathbb{R}$$. Kết hợp với $$(6)$$, ta được $$f(x^2 - y^2) = f(x^2) - f(y^2)$$ với mọi $$x, y \in \mathbb{R}$$. Điều này chứng tỏ

$$f(x - y) = f(x) - f(y), \tag{11}$$

với mọi $$x \ge 0, y \ge 0$$. Trong $$(11)$$, thế $$x = 0$$ ta được $$f(-y) = -f(y)$$, hay

$$f(-y) + f(y) = 0, \tag{12}$$

với mọi $$y \ge 0$$. Dĩ nhiên, khi này $$(12)$$ cũng đúng với mọi $$y \le 0$$, nghĩa là đúng với mọi $$y \in \mathbb{R}$$, hay $$f$$ là hàm số lẻ. Từ đây, kết hợp với $$(11)$$, ta được

$$f(x + y) = f(x) + f(y), \tag{13}$$

với mọi $$x \ge 0, y \le 0$$. Bằng cách sử dụng tính lẻ của $$f$$ và $$(11)$$, ta chỉ ra $$(13)$$ đúng với mọi $$x, y \in \mathbb{R}$$, hay $$f$$ là hàm cộng tính: với $$x \ge 0, y \ge 0$$ ta có theo $$(11)$$, $$f(x) = f(x + y - y) = f(x + y) - f(y)$$, chứng tỏ $$f(x + y) = f(x) + f(y)$$; cuối cùng, nếu $$x \le 0$$ thì kết hợp tính lẻ của $$f$$ và việc $$(13)$$ đúng với $$-x \ge 0$$, ta có $$f(x + y) = -f(-x - y) = -(f(-x) + f(-y)) = -f(-x) - f(-y) = f(x) + f(y)$$.

Từ $$(6)$$ ta có $$(f(x + y))^2 = f((x + y)^2)$$; kết hợp điều này với tính cộng của $$f$$, ta có $$(f(x) + f(y))^2 = f(x^2 + 2xy + y^2)$$, hay $$f(x)^2 + 2f(x)f(y) + f(y)^2 = f(x^2) + f(2xy) + f(y^2)$$, dẫn đến (vẫn theo $$(6)$$),

$$f(xy) = f(x)f(y) \tag{14}$$

với mọi $$x, y \in \mathbb{R}$$, hay $$f$$ là hàm nhân tính. Từ $$(13), (14)$$ và để ý rằng $$f(1) = 1$$ ta suy ra $$f(x) = x$$ với mọi $$x$$. Dễ kiểm tra được hàm số này thỏa mãn phương trình hàm. Vậy giá trị duy nhất thỏa mãn bài toán là $$a = 2$$.

*Chú ý 1.*
- Các hàm số duy nhất $$f : \mathbb{R} \to \mathbb{R}$$ đồng thời cộng tính và nhân tính là $$f \equiv 0$$ và $$f(x) = x$$.
- Lời giải trên cũng giải quyết luôn bài toán trên tạp chí *American Mathematical Monthly* năm 2001 và đề thi chọn đội tuyển IMO 2003 của Hungary: *Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn $$f(x^2 + y + f(y)) = 2y + f(x)^2, \forall x, y \in \mathbb{R}$$.*

## C. Trường hợp $$a = 0$$

Lời giải trên đây của Bài toán 1 cho thấy rằng khi $$a = 0$$ thì phương trình hàm $$(1)$$ có ít nhất $$2$$ nghiệm là các hàm hằng $$f = 0$$ và $$f = 1$$. Ta khảo sát sâu hơn trường hợp này.

> **Bài toán 2.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ sao cho với mọi $$x, y \in \mathbb{R}$$ thì
>
> $$f\left(x^2 + y + f(y)\right) = f(x)^2. \tag{15}$$

*Lời giải.* Dễ thấy, các hàm hằng duy nhất thỏa mãn là $$f = 0$$ và $$f = 1$$. Xét trường hợp $$f$$ khác hằng. Giả sử tồn tại số thực $$u$$ sao cho $$f(u) < 0$$. Khi đó, trong $$(15)$$, thế $$x = \sqrt{-f(u)}$$, $$y = u$$ ta thu được $$f(u) = f\left(\sqrt{-f(u)}\right)^2 \ge 0$$, mâu thuẫn. Do đó

$$f(x) \ge 0, \quad \forall x \in \mathbb{R}. \tag{16}$$

Trong $$(15)$$, thay $$x$$ bởi $$-x$$ rồi so sánh với $$(15)$$ ta được $$f(x)^2 = f(-x)^2, \forall x \in \mathbb{R}$$ $$(17)$$. Từ $$(16)$$ và $$(17)$$, ta suy ra

$$f(x) = f(-x), \quad \forall x \in \mathbb{R} \tag{18}$$

hay $$f$$ là hàm số chẵn. Trong $$(15)$$, thay $$y$$ bởi $$-y$$, và chú ý đến $$(18)$$, ta được

$$f\left(x^2 + f(y) - y\right) = f(x)^2, \quad \forall x, y \in \mathbb{R}. \tag{19}$$

Do $$f$$ không phải là hàm hằng và do $$(16)$$ nên tồn tại các số thực $$r \ne s$$ sao cho $$f(r) > f(s) \ge 0$$. Đặt $$y_0 = \frac{r^2 - s^2}{2}$$. Khi đó $$r^2 + f(y_0) - y_0 = s^2 + f(-y_0) - (-y_0)$$, dẫn đến $$f(r^2 + f(y_0) - y_0) = f(s^2 + f(-y_0) - (-y_0))$$, vì thế theo $$(19)$$ thì $$f(r)^2 = f(s)^2$$ và do đó $$f(r) = f(s)$$, mâu thuẫn. Vậy các hàm số thỏa mãn yêu cầu đề bài là các hàm hằng $$f = 0$$ và $$f = 1$$.

Như vậy, qua việc giải các bài toán 1 và 2 chúng ta đã giải được bài toán sau:

> **Bài toán 3.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn, với mọi số thực $$x, y$$ thì $$f(x^2 + y + f(y)) = (f(x))^2 + ay$$, trong đó $$a$$ là một số thực cho trước.

Cụ thể, chúng ta thu được kết quả sau đây:
- Nếu $$a = 2$$ thì có duy nhất một hàm số thỏa mãn yêu cầu đề bài là $$f(x) = x, \forall x \in \mathbb{R}$$.
- Nếu $$a = 0$$ thì các hàm số thỏa mãn yêu cầu đề bài là các hàm hằng $$f = 0$$ và $$f = 1$$.
- Nếu $$a \in \mathbb{R} \setminus \{0, 2\}$$ thì không tồn tại hàm số nào thỏa mãn yêu cầu đề bài.

## D. Trường hợp hàm $$f : \mathbb{R}^+ \to \mathbb{R}^+$$

Bây giờ chúng ta sẽ đề cập đến một số bài toán phương trình hàm dạng $$(1)$$ khi hàm số $$f$$ đi từ tập các số thực dương vào tập các số thực dương. Trước tiên, ta khảo sát trường hợp $$a = 0$$.

> **Bài toán 4.** Ký hiệu $$\mathbb{R}^+$$ là tập các số thực dương. Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ sao cho
>
> $$f\left(x^2 + y + f(y)\right) = f(x)^2, \quad \forall x, y \in \mathbb{R}^+. \tag{20}$$

*Lời giải.* Dễ thấy hàm hằng duy nhất thỏa mãn là $$f = 1$$. Bây giờ ta giả sử $$f$$ khác hằng. Trước hết, nhận xét rằng tồn tại hai số dương phân biệt $$z_1, z_2$$ sao cho $$f(z_1) + z_1 > f(z_2) + z_2$$ (vì nếu không, tồn tại hằng số $$c$$ sao cho $$f(x) + x = c$$ với mọi $$x \in \mathbb{R}^+$$; điều này là không thể nếu $$x > c$$). Ta có

$$f\left(x^2 + f(z_1) + z_1\right) = f(x)^2 = f\left(x^2 + f(z_2) + z_2\right),$$

với mọi số thực dương $$x$$. Thay $$x$$ bởi $$\sqrt{x}$$ ta được

$$f\left(x + f(z_1) + z_1\right) = f\left(x + f(z_2) + z_2\right), \tag{21}$$

với mọi số thực dương $$x$$. Trong $$(21)$$ thay $$x$$ bởi $$x - f(z_2) - z_2$$ ta được

$$f(x + d) = f(x), \tag{22}$$

với mọi $$x > M = f(z_2) + z_2 > 0$$; và $$d = f(z_1) + z_1 - f(z_2) - z_2 > 0$$. Từ $$(22)$$, bằng quy nạp theo $$n$$ ta được

$$f(x + nd) = f(x), \tag{23}$$

với mọi $$x > M$$, $$n = 1, 2, \dots$$. Trong $$(20)$$, cho $$y = 1$$ ta được

$$f\left(x^2 + f(1) + 1\right) = f(x)^2, \tag{24}$$

với mọi số thực dương $$x$$. Trong $$(20)$$, thay $$y$$ bởi $$y^2 + f(1) + 1$$ và chú ý đến $$(24)$$ ta được

$$f\left(x^2 + y^2 + f(1) + 1 + f(y)^2\right) = f(x)^2, \tag{25}$$

với mọi số thực dương $$x, y$$. Trong $$(25)$$, thay $$y$$ bởi $$y + d$$ và chú ý đến $$(22)$$ ta được

$$f\left(x^2 + (y + d)^2 + f(1) + 1 + f(y)^2\right) = f(x)^2, \tag{26}$$

với mọi $$x > 0, y > M$$. Do đó, sử dụng $$(25)$$ và $$(26)$$, ta có

$$f\left(x^2 + (y + d)^2 + f(1) + 1 + f(y)^2\right) = f\left(x^2 + y^2 + f(1) + 1 + f(y)^2\right). \tag{27}$$

Từ $$(27)$$ thay $$x$$ bởi $$\sqrt{x}$$ ta được

$$f\left(x + (y + d)^2 + f(1) + 1 + f(y)^2\right) = f\left(x + y^2 + f(1) + 1 + f(y)^2\right), \tag{28}$$

với mọi $$x > 0, y > M$$. Trong $$(28)$$ thay $$x$$ bởi $$x - 1 - f(1) - y^2 - f(y)^2$$ ta được $$f\left(x + (y + d)^2 - y^2\right) = f(x)$$, hay

$$f\left(x + 2dy + d^2\right) = f(x), \tag{29}$$

với mọi $$y > M, x > 1 + f(1) + y^2 + f(y)^2$$. Ta cố định hai số $$x > M, y > M$$. Khi đó, tồn tại số nguyên dương $$n$$ sao cho $$x + nd > 1 + f(1) + y^2 + f(y)^2$$. Khi đó, chú ý đến $$(23), (29)$$, ta có

$$f(x + 2dy + d^2) = f((x + nd) + 2dy + d^2) = f(x + nd) = f(x).$$

Như vậy $$(29)$$ đúng với mọi $$x > M, y > M$$. Tiếp theo, trong $$(29)$$ thay $$y$$ bởi $$\frac{y - d^2}{2d}$$ (để cho $$2dy + d^2 = y$$) ta được

$$f(x + y) = f(x), \tag{30}$$

với mọi $$x, y > M' = \max\{M, 2dM + d^2\}$$. Trong $$(30)$$, cho $$x = 2M'$$, và đặt $$C = f(2M')$$, ta được $$f(y + 2M') = C$$ với mọi $$y > M'$$, chứng tỏ

$$f(x) = C, \tag{31}$$

với mọi $$x > 3M'$$. Với mỗi $$x > 0$$, bằng cách chọn $$y > 3M'$$ rồi thay vào $$(20)$$ và để ý $$(31)$$ ta suy ra $$C = f(x)^2$$, dẫn đến $$f$$ là hàm hằng, mâu thuẫn. Vậy bài toán có nghiệm hàm duy nhất là hàm hằng $$f = 1$$.

Cuối cùng, ta khảo sát trường hợp $$a = 2$$.

> **Bài toán 5.** Tìm tất cả các hàm số $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn
>
> $$f\left(x^2 + y + f(y)\right) = 2y + f(x)^2, \tag{32}$$
>
> với mọi $$x, y > 0$$.

*Lời giải.* Trong $$(32)$$ thay $$y$$ bởi $$y^2 + z + f(z)$$ ta được

$$f\left(x^2 + f(y)^2 + 2z + y^2 + f(z) + z\right) = f(x)^2 + 2y^2 + 2f(z) + 2z, \tag{33}$$

với mọi số thực dương $$x, y, z$$. Trong $$(32)$$, thay $$x$$ bởi $$\sqrt{x^2 + f(y)^2 + 2z + y^2}$$ và $$y$$ bởi $$z$$ ta được

$$f\left(x^2 + f(y)^2 + 2z + y^2 + f(z) + z\right) = f\left(\sqrt{x^2 + f(y)^2 + 2z + y^2}\right)^2 + 2z. \tag{34}$$

Từ $$(33)$$ và $$(34)$$, ta suy ra

$$f\left(\sqrt{x^2 + f(y)^2 + 2z + y^2}\right)^2 = f(x)^2 + 2y^2 + 2f(z), \tag{35}$$

với mọi số thực dương $$x, y, z$$. Trong $$(35)$$ thay $$z$$ bởi $$\frac{z^2}{2}$$, sau đó hoán đổi $$x$$ và $$z$$ ta lần lượt được

$$f\left(\sqrt{x^2 + f(y)^2 + z^2 + y^2}\right)^2 = f(x)^2 + 2y^2 + 2f\left(\frac{z^2}{2}\right)$$

và

$$f\left(\sqrt{z^2 + f(y)^2 + x^2 + y^2}\right)^2 = f(z)^2 + 2y^2 + 2f\left(\frac{x^2}{2}\right).$$

Suy ra $$f(x)^2 + 2f\left(\frac{z^2}{2}\right) = f(z)^2 + 2f\left(\frac{x^2}{2}\right)$$ với mọi số thực dương $$x, z$$. Nghĩa là

$$f(x)^2 = 2f\left(\frac{x^2}{2}\right) + C, \tag{36}$$

với mọi $$x > 0$$, với $$C$$ là hằng số nào đó. Chúng tôi sẽ giới thiệu 2 cách để hoàn thiện lời giải.

**Cách 1.** Thay $$(36)$$ vào $$(35)$$ ta được

$$f\left(\sqrt{x^2 + f(y)^2 + 2z + y^2}\right)^2 = 2f\left(\frac{x^2}{2}\right) + C + 2y^2 + 2f(z), \tag{37}$$

với mọi số thực dương $$x, y, z$$. Trong $$(37)$$, thay $$x$$ bởi $$\sqrt{2x}$$ ta được

$$f\left(\sqrt{2x + f(y)^2 + 2z + y^2}\right)^2 = 2f(x) + C + 2y^2 + 2f(z), \tag{38}$$

với mọi số thực dương $$x, y, z$$. Trong $$(38)$$ thay $$x$$ và $$z$$ bởi $$\frac{x + z}{2}$$ ta được

$$f\left(\sqrt{2x + f(y)^2 + 2z + y^2}\right)^2 = 4f\left(\frac{x + z}{2}\right) + C + 2y^2, \tag{39}$$

với mọi số thực dương $$x, y, z$$. Từ $$(38)$$ và $$(39)$$ suy ra $$4f\left(\frac{x + z}{2}\right) = 2f(x) + 2f(z)$$, do đó

$$f\left(\frac{x + z}{2}\right) = \frac{f(x) + f(z)}{2},$$

với mọi số thực dương $$x, z$$. Đây là phương trình hàm Jensen trên $$\mathbb{R}^+ \to \mathbb{R}^+$$. Nghiệm của nó là các hàm tuyến tính $$f(x) = Ax + B$$ với mọi $$x > 0$$ (với $$A, B \ge 0, A + B > 0$$). Thay vào $$(32)$$ ta dễ dàng xác định được $$A = 1, B = 0$$, hay $$f(x) = x$$ với mọi $$x > 0$$.

**Cách 2.** Trước tiên, ta chứng minh $$f$$ đơn ánh. Giả sử tồn tại $$a > b > 0$$ sao cho $$f(a) = f(b)$$. Ta có $$f(x^2 + a + f(a)) = 2a + f(x)^2$$ và $$f(x^2 + b + f(b)) = 2b + f(x)^2$$ nên

$$f(x^2 + a + f(a)) = f(x^2 + b + f(b)) + 2(a - b).$$

Thay $$x$$ bởi $$\sqrt{x}$$, rồi thay $$x$$ bởi $$x - b - f(b)$$ ta được $$f(x + t) = f(x) + 2t$$ với mọi $$x > v = b + f(b)$$, trong đó $$t = a - b > 0$$. Trong $$(32)$$ thay $$y$$ bởi $$y + t$$ ta được

$$f(x^2 + y + f(y) + 3t) = 2y + 2t + f(x)^2 \implies f(x^2 + y + f(y)) + 6t = 2y + 2t + f(x)^2$$

với mọi $$y > v, x > 0$$. Kết hợp với $$(32)$$ ta được $$6t = 2t$$, hay $$t = 0$$, mâu thuẫn. Do đó $$f$$ là đơn ánh.

Do $$(36)$$ nên $$(32)$$ trở thành $$f(x^2 + y + f(y)) = 2y + 2f\left(\frac{x^2}{2}\right) + C$$. Thay $$x$$ bởi $$\sqrt{2x}$$ ta được

$$f(2x + y + f(y)) = 2y + 2f(x) + C, \quad \forall x, y > 0.$$

Thay $$y$$ bởi $$f(y)$$ được $$f(2x + f(y) + f(f(y))) = 2f(y) + 2f(x) + C$$. Mặt khác, thay $$(x, y)$$ bởi $$(y, f(x))$$ được $$f(2y + f(x) + f(f(x))) = 2f(y) + 2f(x) + C$$. So sánh hai vế và dùng tính đơn ánh của $$f$$ suy ra

$$2x + f(y) + f(f(y)) = 2y + f(x) + f(f(x)) \implies f(f(x)) + f(x) - 2x = D, \quad \forall x > 0, \tag{40}$$

với $$D$$ là hằng số. Cố định $$x > 0$$, xây dựng dãy $$(u_n)$$ với $$u_0 = x$$ và $$u_{n+1} = f(u_n) > 0$$. Từ $$(40)$$ ta có:

$$u_{n+2} + u_{n+1} - 2u_n = D. \tag{41}$$

Đặt $$v_n = u_n - \frac{Dn}{3}$$ thì $$v_{n+2} + v_{n+1} - 2v_n = 0$$. Phương trình đặc trưng $$\lambda^2 + \lambda - 2 = 0$$ có hai nghiệm $$\lambda_1 = 1, \lambda_2 = -2$$, nên

$$u_n = A + B(-2)^n + \frac{Dn}{3}, \quad \forall n \ge 0.$$

Nếu $$B \ne 0$$ thì chọn $$n$$ lẻ (nếu $$B > 0$$) hoặc chẵn (nếu $$B < 0$$) đủ lớn sẽ cho $$u_n < 0$$, mâu thuẫn. Vậy $$B = 0$$, suy ra $$u_n = A + \frac{Dn}{3}$$. Nói riêng $$f(x) = u_1 = x + \frac{D}{3}$$ với mọi $$x > 0$$. Thay vào $$(32)$$ được $$D = 0$$. Vậy $$f(x) = x$$ với mọi $$x > 0$$.

*Chú ý 2 (Chứng minh phương trình hàm Jensen trên $$\mathbb{R}^+ \to \mathbb{R}^+$$).* Cho $$f : \mathbb{R}^+ \to \mathbb{R}^+$$ thỏa mãn $$f\left(\frac{x + y}{2}\right) = \frac{f(x) + f(y)}{2}, \forall x, y > 0$$. Với mọi $$x, y, z > 0$$ ta có:

$$f\left(\frac{x + y + z}{2}\right) = \frac{f(x) + f(y + z)}{2} = \frac{f(x) + \frac{f(2y) + f(2z)}{2}}{2} = \frac{2f(x) + f(2y) + f(2z)}{4}.$$

Hoán đổi $$x, y$$ thu được $$2f(x) + f(2y) = 2f(y) + f(2x)$$, hay $$f(2x) - 2f(x) = c$$ với mọi $$x > 0$$ ($$c$$ là hằng số). Từ đó $$f(x + y) = f(x) + f(y) + c$$. Đặt $$g(x) = f(x) + c$$ thì $$g$$ cộng tính, nên $$g(nx) = ng(x)$$ với mọi $$n \ge 1$$. Do $$f(nx) > 0$$ nên $$g(x) > \frac{c}{n}$$ với mọi $$n \ge 1$$; cho $$n \to +\infty$$ được $$g(x) \ge 0$$ với mọi $$x > 0$$. Do đó $$g$$ không giảm, từ đó theo phương trình hàm Cauchy với tính trù mật của $$\mathbb{Q}^+$$ trong $$\mathbb{R}^+$$ suy ra $$g(x) = \ell x$$ ($$\ell = g(1) \ge 0$$), vậy $$f(x) = \ell x - c$$ với $$\ell \ge 0, -c \ge 0$$ và $$\ell - c > 0$$.
