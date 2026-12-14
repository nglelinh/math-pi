---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "mot-vai-tinh-chat-so-hoc-cua-cac-he-so-to-hop"
section: "Học cùng Pi"
title: "Một vài tính chất số học của hệ số tổ hợp"
author: "Nguyễn Chu Gia Vượng"
pages: "43-49"
lang: vi
permalink: /pi/tap5-so06/mot-vai-tinh-chat-so-hoc-cua-cac-he-so-to-hop/
---

*¹ Viện Toán học Việt Nam.*

Các hệ số nhị thức là một khái niệm toán học quen thuộc, xuất hiện một cách tự nhiên trong đại số, số học và tổ hợp. Bài viết này giới thiệu một vài tính chất số học của chúng.

## 1. Hệ số tổ hợp

Các hệ số tổ hợp đến từ bài toán đếm cơ bản sau đây. Cho trước một tập hợp có $$n$$ phần tử và một số tự nhiên $$k$$. Hỏi có bao nhiêu tập con có $$k$$ phần tử? Câu trả lời cho bài toán tự nhiên này là $$C_n^k$$. Nói cách khác, người ta định nghĩa $$C_n^k$$ là số các tập con $$k$$ phần tử của một tập hợp có $$n$$ phần tử cho trước. Cũng chính vì lý do này mà ta thường gọi $$C_n^k$$ là tổ hợp chập $$k$$ của $$n$$ phần tử.

Như vậy, $$C_n^k$$ là một khái niệm tổ hợp. Đặc biệt, do $$C_n^k$$ là đáp số của một bài toán đếm nên $$C_n^k$$ luôn là một số tự nhiên. Hơn nữa $$C_n^k = 0$$ khi (và chỉ khi) $$k > n$$.

Các hệ số $$C_n^k$$, với $$0 \le k \le n$$, có thể được tính dựa vào công thức đại số quen biết sau đây:

$$C_n^k = \frac{n!}{k!(n-k)!} = \frac{n(n-1)\cdots(n-k+1)}{k!}, \qquad (1)$$

trong đó $$k!$$ ký hiệu tích các số nguyên dương không vượt quá $$k$$. (Ta quy ước $$0! = 1$$.)

Mối liên hệ của các hệ số tổ hợp với đại số là sâu sắc hơn nhiều so với công thức trên. Chẳng hạn, các hệ số tổ hợp cũng xuất hiện một cách tự nhiên trong khai triển của đa thức, như trong công thức nhị thức Newton:

$$(x+y)^n = \sum_{k=0}^n C_n^k x^{n-k} y^k.$$

Điều này cũng giải thích vì sao các hệ số tổ hợp còn được gọi là hệ số nhị thức.

Trong bài viết này, chúng ta sẽ cùng tìm hiểu một vài khía cạnh số học của các hệ số nhị thức. Cụ thể hơn, chúng ta sẽ trình bày một số kết quả cơ bản về đồng dư modulo một số nguyên tố và số mũ của một số nguyên tố trong phân tích ra thừa số nguyên tố của các hệ số nhị thức. Đa số các kết quả mà chúng ta sẽ đề cập đến, ngoài việc bản thân chúng là các kết quả cổ điển đẹp đẽ, ngày nay đã trở thành những hành trang không thể thiếu đối với các bạn học sinh chuyên toán.

Ta ký hiệu $$v_p(a)$$ cho số mũ của số nguyên tố $$p$$ trong phân tích ra thừa số nguyên tố của một số nguyên $$a \neq 0$$. Như vậy, nếu $$a = p^e a'$$, trong đó $$a'$$ nguyên tố cùng nhau với $$p$$ thì theo định nghĩa $$v_p(a) = e$$. Để thuận tiện, ta quy ước $$v_p(0) = +\infty$$. Ta nhắc lại một số tính chất đơn giản:

- $$v_p(a) \ge 0$$ với mọi số nguyên $$a$$. Đặc biệt $$v_p(a) = 0$$ khi và chỉ khi $$a$$ không chia hết cho $$p$$;
- $$v_p(ab) = v_p(a) + v_p(b)$$ với mọi số nguyên $$a, b$$;
- $$v_p(a/b) = v_p(a) - v_p(b)$$ với mọi số nguyên $$a, b$$ (mà $$b \mid a$$).

Ta sẽ quan tâm đến các câu hỏi sau đây: *Với mỗi số nguyên tố $$p$$ và các số tự nhiên $$m$$ và $$n$$, khi nào thì $$C_m^n$$ chia hết cho $$p$$? Nếu $$C_m^n$$ chia hết cho $$p$$ thì số mũ của $$p$$ trong $$C_m^n$$ bằng bao nhiêu? Nếu $$C_m^n$$ không chia hết cho $$p$$ thì số dư của $$C_m^n$$ khi chia cho $$p$$ có thể được tính toán như thế nào?*

## 2. Công thức Legendre

Theo công thức đại số $$(1)$$, các hệ số tổ hợp có thể được mô tả qua các hàm giai thừa. Vì thế, để trả lời các câu hỏi đặt ra ở trên, trước tiên ta cần xác định số mũ của số nguyên tố $$p$$ trong $$n!$$, với $$n$$ là một số tự nhiên. Điều này được cho bởi kết quả sau đây.

**Định lý 1.** *Cho số nguyên tố $$p$$ và số tự nhiên $$n$$. Số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của $$n!$$ được cho bởi công thức:*

$$v_p(n!) = \sum_{k \ge 1} \left\lfloor \frac{n}{p^k} \right\rfloor, \qquad (2)$$

*trong đó $$\lfloor x \rfloor$$ ký hiệu phần nguyên của số thực $$x$$, tức là số nguyên lớn nhất không vượt quá $$x$$.*

Lưu ý rằng, về hình thức, vế phải của công thức trên đây là một tổng vô hạn, nhưng thực chất là một tổng hữu hạn do hầu hết các hạng tử của nó bằng $$0$$. Cụ thể, với mọi $$k \ge k_0$$, trong đó $$k_0$$ là số tự nhiên mà $$p^{k_0 - 1} \le n < p^{k_0}$$, thì $$\left\lfloor \frac{n}{p^k} \right\rfloor = 0$$.

*Chứng minh.* Ta viết

$$n! = 1 \cdot 2 \cdot 3 \cdots n.$$

Trong các số $$1, 2, \dots, n$$, số các số chia hết cho $$p$$ là $$\left\lfloor \frac{n}{p} \right\rfloor$$. Mỗi số như vậy đóng góp $$1$$ vào số mũ của $$p$$ trong $$n!$$. Tuy nhiên, có một số số đóng góp nhiều hơn $$1$$ vào số mũ của $$p$$, đó là các số chia hết cho $$p^2$$. Số các số như vậy là $$\left\lfloor \frac{n}{p^2} \right\rfloor$$. Tương tự, trong số các số chia hết cho $$p^2$$ có một số số đóng góp nhiều hơn $$2$$ đơn vị vào số mũ của $$p$$ trong $$n!$$, đó là các số chia hết cho $$p^3$$, ... Lập luận đó cho thấy vế phải của $$(2)$$ đếm số mũ của $$p$$ trong $$n!$$, nghĩa là bằng với vế trái. Cụ thể hơn, mỗi số chia hết cho $$p^k$$ nhưng không chia hết cho $$p^{k+1}$$ đóng góp đúng $$k$$ đơn vị vào số mũ của $$p$$ trong $$n!$$, bao gồm:

- $$1$$ đơn vị trong hạng tử $$\left\lfloor \frac{n}{p} \right\rfloor$$ đến từ việc đếm các bội số của $$p$$;
- $$1$$ đơn vị trong hạng tử $$\left\lfloor \frac{n}{p^2} \right\rfloor$$ đến từ việc đếm các bội số của $$p^2$$;
- ...;
- $$1$$ đơn vị trong hạng tử $$\left\lfloor \frac{n}{p^k} \right\rfloor$$ đến từ việc đếm các bội số của $$p^k$$;
- $$0$$ đơn vị trong mỗi hạng tử $$\left\lfloor \frac{n}{p^i} \right\rfloor$$, với $$i \ge k + 1$$.

Bạn đọc tinh ý có thể nhận thấy rằng các hạng tử của vế phải trong đẳng thức trên gợi ý một mối liên quan tới biểu diễn theo cơ số $$p$$ của $$n$$. Thật vậy, hạng tử $$\left\lfloor \frac{n}{p^k} \right\rfloor$$ chính là giá trị của số nhận được từ $$n$$ bằng cách xóa đi $$k$$ chữ số cuối cùng trong cách viết theo cơ số $$p$$ của $$n$$. Nhắc lại rằng biểu diễn theo cơ số $$p$$ của số tự nhiên $$n$$ là một biểu thức

$$n = n_0 + n_1 p + \dots + n_s p^s$$

trong đó $$0 \le n_i \le p - 1$$ với mọi $$i = 1, 2, \dots, s$$. Khi đó, ta viết $$n$$ theo cơ số $$p$$ như sau: $$n = \overline{n_s n_{s-1} \dots n_0}_p$$. Để ý rằng, để thuận tiện cho việc trình bày, ta không yêu cầu $$n_s \neq 0$$. Biểu diễn cơ số $$p$$ của $$n$$ là duy nhất theo nghĩa sau: nếu $$n = n'_0 + n'_1 p + \dots + n'_t p^t$$ ($$0 \le n'_i \le p - 1$$ với mọi $$i = 0, 1, \dots, t$$) là một biểu diễn khác của $$n$$ thì hoặc $$t \ge s$$ và $$n_i = n'_i$$ với mọi $$i = 1, \dots, s$$ và $$n'_j = 0$$ với mọi $$s < j \le t$$, hoặc $$s \ge t$$ và $$n_i = n'_i$$ với mọi $$i = 1, \dots, t$$ và $$n_j = 0$$ với mọi $$t < j \le s$$. Đặt

$$\sigma_p(n) = n_0 + n_1 + \dots + n_s.$$

Nói cách khác, $$\sigma_p(n)$$ là tổng các chữ số của $$n$$ trong cách viết theo cơ số $$p$$ của nó.

Số mũ của $$p$$ trong $$n!$$ có thể được mô tả một cách gọn gàng hơn dựa vào biểu diễn cơ số $$p$$ như sau.

**Định lý 2 (Legendre).** *Số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của $$n!$$ được cho bởi công thức:*

$$v_p(n!) = \frac{n - \sigma_p(n)}{p - 1}. \qquad (3)$$

*Chứng minh.* Gọi biểu diễn của $$n$$ trong cơ số $$p$$ là $$n = n_0 + n_1 p + \dots + n_s p^s$$, $$0 \le n_i \le p - 1$$ với mọi $$i$$. Khi đó,

$$\begin{aligned}
\left\lfloor \frac{n}{p} \right\rfloor &= n_s p^{s-1} + \dots + n_1 \\
\left\lfloor \frac{n}{p^2} \right\rfloor &= n_s p^{s-2} + \dots + n_2 \\
&\dots \\
\left\lfloor \frac{n}{p^s} \right\rfloor &= n_s.
\end{aligned}$$

Cộng tất cả các đẳng thức trên lại, vế với vế, và sử dụng công thức $$(2)$$, ta thu được

$$\begin{aligned}
v_p(n!) &= \left\lfloor \frac{n}{p} \right\rfloor + \dots + \left\lfloor \frac{n}{p^s} \right\rfloor \\
&= n_s(p^{s-1} + \dots + 1) + n_{s-1}(p^{s-2} + p^{s-3} + \dots + 1) + \dots + n_1 \\
&= n_s \frac{p^s - 1}{p - 1} + \dots + n_1 \frac{p - 1}{p - 1} \\
&= \frac{n_s p^s + n_{s-1} p^{s-1} + \dots + n_1 - n_s - n_{s-1} - \dots - n_1}{p - 1} \\
&= \frac{n_s p^s + n_{s-1} p^{s-1} + \dots + n_1 + n_0 - n_s - n_{s-1} - \dots - n_1 - n_0}{p - 1} \\
&= \frac{n - (n_0 + n_1 + \dots + n_s)}{p - 1} = \frac{n - \sigma_p(n)}{p - 1}.
\end{aligned}$$

**Nhận xét 1.**

- Ta cũng có thể chứng minh trực tiếp công thức $$(3)$$ bằng quy nạp mà không cần dựa vào công thức $$(2)$$.
- Các công thức $$(2)$$ và $$(3)$$ thường được gọi là công thức Legendre, theo tên nhà toán học người Pháp Adrien–Marie Legendre (1752 – 1833). Công thức $$(2)$$ đôi khi còn được gọi là công thức De Polignac, theo tên nhà toán học người Pháp Alphonse de Polignac. Ở bậc phổ thông, ký hiệu Legendre, khái niệm trong lý thuyết thặng dư toàn phương được đặt tên theo tên ông.

Khi $$p = 2$$, công thức $$(3)$$ trở nên đặc biệt đơn giản:

**Hệ quả 3.** *Số mũ của $$2$$ trong phân tích ra thừa số nguyên tố của $$n!$$ là $$n - \sigma_2(n)$$.*

Nhận xét rằng $$\sigma_2(n) \ge 1$$ với mọi số nguyên dương $$n$$ do trong cách viết trong cơ số $$2$$ của $$n$$ phải có ít nhất một chữ số $$1$$, cụ thể là chữ số đầu tiên! Hơn nữa, $$\sigma_2(n) = 1$$ khi và chỉ khi $$n$$ là một lũy thừa đúng của $$2$$. Chính vì thế từ hệ quả trên ta có ngay:

**Hệ quả 4.** *Với mọi số nguyên dương $$n$$ thì $$n!$$ không chia hết cho $$2^n$$. Hơn nữa, $$n!$$ chia hết cho $$2^{n-1}$$ khi và chỉ khi $$n$$ là một lũy thừa của $$2$$.*

Từ công thức $$(3)$$, ta suy ra kết quả sau đây.

**Định lý 5.** *Cho $$m \ge n$$ là hai số tự nhiên và $$p$$ là một số nguyên tố. Số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của $$C_m^n$$ được cho bởi*

$$v_p(C_m^n) = \frac{\sigma_p(n) + \sigma_p(m-n) - \sigma_p(m)}{p - 1}. \qquad (4)$$

*Chứng minh.* Thật vậy, do $$C_m^n = \frac{m!}{n!(m-n)!}$$ nên bằng cách áp dụng công thức Legendre $$(3)$$ ta có ngay

$$\begin{aligned}
v_p(C_m^n) &= v_p(m!) - v_p(n!) - v_p((m-n)!) \\
&= \frac{m - \sigma_p(m)}{p - 1} - \frac{n - \sigma_p(n)}{p - 1} - \frac{(m-n) - \sigma_p(m-n)}{p - 1} \\
&= \frac{\sigma_p(n) + \sigma_p(m-n) - \sigma_p(m)}{p - 1}.
\end{aligned}$$

Nói riêng, khi $$p = 2$$, định lý 5 nói rằng

**Hệ quả 6.** *Số mũ của $$2$$ trong phân tích ra thừa số nguyên tố của $$C_m^n$$ bằng $$\sigma_2(n) + \sigma_2(m-n) - \sigma_2(m)$$.*

Đặc biệt, khi $$m = 2n$$ thì biểu diễn cơ số $$2$$ của $$m$$ nhận được bằng cách thêm một số $$0$$ vào bên phải vào biểu diễn cơ số $$2$$ của $$n$$, do đó $$\sigma_2(2n) = \sigma_2(n)$$, dẫn đến tính chất sau đây của hệ số tổ hợp ở giữa hàng của tam giác Pascal:

**Hệ quả 7.** *Số mũ của $$2$$ trong phân tích ra thừa số nguyên tố của $$C_{2n}^n$$ bằng $$\sigma_2(n)$$. Nói riêng, $$C_{2n}^n$$ luôn là một số chẵn. Hơn nữa, $$C_{2n}^n$$ không chia hết cho $$4$$ khi và chỉ khi $$n$$ là một lũy thừa của $$2$$.*

Mặt khác, công thức $$(4)$$ cho ta một tiêu chuẩn khá đơn giản để xác định khi nào $$C_m^n$$ chia hết cho $$p$$, hay một cách tương đương, khi nào $$v_p(C_m^n) > 0$$. Thật vậy, ta nhắc lại sự kiện đơn giản sau: *tổng các chữ số của các hạng tử không nhỏ hơn tổng các chữ số của tổng* (điều này đúng cho mọi cơ số) và đẳng thức xảy ra khi và chỉ khi phép tính tổng tương ứng không có nhớ. Chẳng hạn, với $$p = 2$$ ta có ngay:

**Hệ quả 8.** *Với mọi số tự nhiên $$m \ge n$$, hệ số tổ hợp $$C_m^n$$ là một số lẻ khi và chỉ khi phép tính cộng trong hệ cơ số $$2$$: $$(m-n) + n$$ không có nhớ, hay một cách tương đương, phép tính trừ $$m - n$$ trong hệ cơ số $$2$$ không có nhớ.*

Để ý rằng nếu $$m = \overline{m_s m_{s-1} \cdots m_0}_2$$ là biểu diễn trong cơ số $$2$$ của $$m$$ thì với mọi $$n \le m$$ ta có thể viết $$n$$ dưới dạng $$n = \overline{n_s n_{s-1} \cdots n_0}_2$$. Ta có $$m_i, n_i \in \{0, 1\}$$ với mọi $$i$$ và phép trừ $$m - n = \overline{m_s m_{s-1} \cdots m_0}_2 - \overline{n_s n_{s-1} \cdots n_0}_2$$ không có nhớ khi và chỉ khi $$m_i \ge n_i$$ với mọi $$i$$. Từ đó ta có kết quả thú vị sau đây về số các số lẻ trên một hàng của tam giác Pascal.

**Định lý 9.** *Số các số lẻ trên hàng $$m$$ của tam giác Pascal bằng $$2^{\sigma_2(m)}$$, nói riêng luôn là một lũy thừa đúng của $$2$$.*

*Chứng minh.* Các hệ số trên hàng $$m$$ của tam giác Pascal là $$C_m^0, C_m^1, \dots, C_m^m$$. Ta biết rằng một hệ số $$C_m^n$$ là lẻ khi và chỉ khi $$n_i \le m_i$$ với mọi $$i = 0, 1, \dots, s$$. Điều này tương đương với việc $$n_i = 0$$ nếu $$m_i = 0$$ còn $$n_i \in \{0, 1\}$$ nếu $$m_i = 1$$. Như vậy, với mỗi $$i$$ mà $$m_i = 1$$ ta có $$2$$ sự lựa chọn cho giá trị của $$n_i$$. Vì thế, có tất cả $$2^{\sigma_2(m)}$$ giá trị $$n$$ (mỗi giá trị được chọn rõ ràng đều không vượt quá $$m$$) để $$C_m^n$$ là số lẻ.

## 3. Định lý Kummer

Hệ quả 8 và các nhận xét liền trước đó có thể được mở rộng như sau.

**Định lý 10.** *Cho $$m \ge n$$ là hai số tự nhiên và $$p$$ là một số nguyên tố. Số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của $$C_m^n$$ bằng số lần nhớ khi thực hiện phép tính cộng các số $$m - n$$ và $$n$$ trong hệ cơ số $$p$$.*

Chẳng hạn, với $$m = 50, n = 5$$ và $$p = 2$$ ta có $$50 = \overline{110010}_2$$, $$5 = \overline{101}_2$$, $$50 - 5 = 45 = \overline{101101}_2$$. Khi thực hiện phép cộng $$45 + 5 = 50$$ trong hệ cơ số $$2$$, nghĩa là $$\overline{101101}_2 + \overline{101}_2 = \overline{110010}_2$$, ta có $$3$$ lần nhớ: $$1$$ lần nhớ tại vị trí đầu tiên, $$1$$ lần nhớ tại vị trí thứ ba, và $$1$$ lần nhớ tại vị trí thứ tư (từ phải sang trái). Định lý Kummer nói rằng số mũ của $$2$$ trong phân tích ra thừa số nguyên tố của $$C_{50}^5$$ bằng $$3$$. Điều này khớp với các tính toán cụ thể: $$C_{50}^5 = 2118760 = 2^3 \times 5 \times 7^2 \times 23 \times 47$$.

*(Hình 2: Nhà toán học người Đức Ernst Kummer (1810 – 1893). Ông có nhiều đóng góp trong các chuyên ngành khác nhau của Toán học, đặc biệt là lý thuyết số.)*

*Chứng minh.* Kết luận của định lý 10 hiển nhiên đúng nếu $$n = 0$$ nên ta sẽ giả sử $$n > 0$$. Đặt $$k = m - n$$. Nếu cần ta có thể bổ sung một số hạng tử bằng $$0$$ nếu cần thiết nên ta có thể biểu diễn $$n = n_0 + n_1 p + \dots + n_s p^s$$, $$k = k_0 + k_1 p + \dots + k_s p^s$$ trong đó $$0 \le n_i, k_i \le p - 1$$ với mọi $$i = 0, 1, \dots, s$$ và $$n_s + k_s > 0$$.

Ta mã hóa các phép nhớ trong tổng $$n + k = m$$ trong hệ cơ số $$p$$ bằng cách định nghĩa các số $$\varepsilon_0, \dots, \varepsilon_s \in \{0, 1\}$$ như sau:

$$\begin{cases}
n_0 + k_0 = \varepsilon_0 p + m_0 \\
\varepsilon_0 + n_1 + k_1 = \varepsilon_1 p + m_1 \\
\dots \\
\varepsilon_{s-1} + n_s + k_s = \varepsilon_s p + m_s
\end{cases} \qquad (5)$$

trong đó $$0 \le m_i \le p - 1$$ với mọi $$i$$.

Một mặt, nhân hai vế của các đẳng thức $$(5)$$ tương ứng với $$1, p, \dots, p^s$$ rồi cộng lại ta được

$$n + k + \varepsilon_0 p + \varepsilon_1 p^2 + \dots + \varepsilon_{s-1} p^s = \varepsilon_0 p + \varepsilon_1 p^2 + \dots + \varepsilon_{s-1} p^s + \varepsilon_s p^{s+1} + m_0 + m_1 p + \dots + m_s p^s,$$

dẫn đến

$$n + k = m_0 + m_1 p + \dots + m_s p^s + \varepsilon_s p^{s+1}.$$

Nói riêng, biểu diễn cơ số $$p$$ của $$m$$ là $$m = m_0 + m_1 p + \dots + m_s p^s + \varepsilon_s p^{s+1}$$ và $$\sigma_p(m) = m_0 + m_1 + \dots + m_s + \varepsilon_s$$.

Mặt khác, cộng tất cả các đẳng thức $$(5)$$ lại ta nhận được

$$\sigma_p(n) + \sigma_p(k) + (\varepsilon_0 + \dots + \varepsilon_{s-1}) = (\varepsilon_0 + \dots + \varepsilon_s)p + (m_0 + m_1 + \dots + m_s),$$

dẫn đến

$$\sigma_p(n) + \sigma_p(k) + (\varepsilon_0 + \dots + \varepsilon_{s-1}) = (\varepsilon_0 + \dots + \varepsilon_s)p + \sigma_p(m) - \varepsilon_s,$$

và do đó

$$\frac{\sigma_p(n) + \sigma_p(k) - \sigma_p(m)}{p - 1} = \varepsilon_0 + \dots + \varepsilon_s. \qquad (6)$$

Kết hợp với đẳng thức $$(4)$$ ta có kết luận cần tìm.

**Nhận xét 2.** Với cùng chứng minh trên ta có thể mở rộng định lý Kummer cho các đa hệ số tổ hợp: số mũ của $$p$$ trong $$C_{n_1 + n_2 + \dots + n_r}^{n_1, n_2, \dots, n_r} = \frac{(n_1 + \dots + n_r)!}{n_1! n_2! \cdots n_r!}$$ bằng tổng số các nhớ khi thực hiện phép cộng $$n_1 + \dots + n_r$$ trong hệ cơ số $$p$$.

Ta lưu ý phát biểu tương đương và khá tiện lợi sau đây của định lý 10.

**Định lý 11 (Kummer).** *Số mũ của $$p$$ trong phân tích ra thừa số nguyên tố của $$C_m^n$$ bằng số lần nhớ khi thực hiện phép tính trừ $$m - n$$ trong hệ cơ số $$p$$.*

## 4. Định lý Lucas

Khi hệ số tổ hợp $$C_m^n$$ không chia hết cho số nguyên tố $$p$$, các kết quả trên đây, như định lý Kummer, không cho ta giá trị cụ thể của số dư của nó khi chia cho $$p$$. Điều này được giải quyết qua kết quả sau.

**Định lý 12 (Lucas).** *Cho $$m, n$$ là hai số tự nhiên và $$p$$ là một số nguyên tố. Gọi $$m_0, a$$ và $$n_0, b$$ tương ứng là số dư và thương tương ứng của $$m, n$$ khi chia cho $$p$$. Ta có*

$$C_m^n \equiv C_a^b \cdot C_{m_0}^{n_0} \pmod{p}. \qquad (7)$$

Bằng cách biểu diễn các số $$m$$ và $$n$$ trong hệ cơ số $$p$$: $$m = m_0 + m_1 p + \dots + m_s p^s$$, $$n = n_0 + n_1 p + \dots + n_s p^s$$, khi đó định lý trên cũng có thể được phát biểu một cách tương đương như sau.

**Định lý 12 (Lucas).** *Ta có*

$$\binom{m}{n} \equiv \binom{m_s}{n_s} \cdots \binom{m_0}{n_0} \pmod{p}. \qquad (8)$$

Chẳng hạn, với $$p = 3$$, $$m = 41 = \overline{1112}_3$$, $$n = 10 = \overline{101}_3 = \overline{0101}_3$$. Khi đó, định lý Lucas nói rằng

$$C_{41}^{10} \equiv C_1^0 \cdot C_1^1 \cdot C_1^0 \cdot C_2^1 \equiv 1 \cdot 1 \cdot 1 \cdot 2 \equiv 2 \pmod{3}.$$

Điều này khớp với tính toán bằng máy tính: $$C_{41}^{10} = 1121099408 \equiv 2 \pmod{3}$$.

Có khá nhiều chứng minh định lý Lucas được biết đến, nói chung gồm hai loại: đại số và tổ hợp. Ta trình bày ở đây chứng minh đại số quen thuộc.

Trước hết, ta đưa vào khái niệm *đa thức đồng dư modulo $$p$$* sau đây. Ta nói hai đa thức hệ số nguyên $$f(x)$$ và $$g(x)$$ là đồng dư với nhau modulo $$p$$, ký hiệu là $$f(x) \equiv g(x) \pmod{p}$$, nếu các hệ số tương ứng của $$f(x)$$ và $$g(x)$$ đồng dư với nhau modulo $$p$$. Điều này tương đương với việc $$f(x) - g(x) = p h(x)$$, với $$h$$ là một đa thức hệ số nguyên nào đó. Khái niệm đa thức đồng dư modulo $$p$$ có vài tính chất sau đây mà ta rất dễ dàng kiểm tra: nếu $$f_1(x) \equiv f_2(x)$$, $$g_1(x) \equiv g_2(x)$$ thì

$$\begin{aligned}
f_1(x) \pm g_1(x) &\equiv f_2(x) \pm g_2(x) \pmod{p}, \\
f_1(x) g_1(x) &\equiv f_2(x) g_2(x) \pmod{p}.
\end{aligned}$$

*Chứng minh định lý 12.* Trước hết, theo công thức nhị thức Newton

$$(x + 1)^p = x^p + C_p^1 x^{p-1} + \dots + C_p^{p-1} x + 1.$$

Nhận xét rằng với mọi số nguyên $$1 \le k \le p - 1$$ thì $$C_p^k = \frac{p(p-1)\cdots k}{k!}$$ chia hết cho $$p$$ do tử số chia hết cho $$p$$ còn mẫu số thì không. Điều này cho thấy

$$(x + 1)^p \equiv x^p + 1 \pmod{p}.$$

Do đó

$$(x + 1)^{p^2} \equiv (x^p + 1)^p \equiv x^{p^2} + 1 \pmod{p}.$$

Một cách tổng quát, bằng cách lập luận tương tự như trên, ta thấy, với mọi số nguyên dương $$r$$,

$$(x + 1)^{p^r} \equiv x^{p^r} + 1 \pmod{p}. \qquad (9)$$

Như vậy, nếu $$m = m_0 + m_1 p + \dots + m_s p^s$$ là biểu diễn cơ số $$p$$ của $$m$$ thì, một mặt theo công thức nhị thức Newton

$$(x + 1)^m = \sum_{n=0}^m C_m^n x^n.$$

Mặt khác, theo công thức $$(9)$$,

$$\begin{aligned}
(x + 1)^m &= (x + 1)^{m_s p^s + \dots + m_1 p + m_0} \\
&= (x + 1)^{p^s m_s} \cdots (x + 1)^{p m_1} \cdot (x + 1)^{m_0} \\
&\equiv (x^{p^s} + 1)^{m_s} \cdots (x^p + 1)^{m_1} \cdot (x + 1)^{m_0} \pmod{p} \\
&\equiv \prod_{r=0}^s \left(\sum_{k_r = 0}^{m_r} C_{m_r}^{k_r} x^{k_r p^r}\right) \pmod{p} \\
&\equiv \sum_{(k_0, k_1, \dots, k_s); \, k_r \le m_r \, \forall r} C_{m_s}^{k_s} \cdots C_{m_1}^{k_1} C_{m_0}^{k_0} x^{k_s p^s + \dots + k_1 p + k_0} \pmod{p} \\
&\equiv \sum_{(k_0, k_1, \dots, k_s); \, k_r \le p-1 \, \forall r} C_{m_s}^{k_s} \cdots C_{m_1}^{k_1} C_{m_0}^{k_0} x^{k_s p^s + \dots + k_1 p + k_0} \pmod{p}.
\end{aligned}$$

Trong đó, đồng dư cuối cùng đến từ việc $$C_{m_r}^{k_r} = 0$$ nếu $$k_r > m_r$$. Do đó ta có

$$\sum_{n=0}^m C_m^n x^n \equiv \sum_{(k_0, k_1, \dots, k_s); \, k_r \le p-1 \, \forall r} C_{m_s}^{k_s} \cdots C_{m_1}^{k_1} C_{m_0}^{k_0} x^{k_s p^s + \dots + k_1 p + k_0} \pmod{p}.$$

Chú ý rằng hai bộ $$(k_0, k_1, \dots, k_s)$$ khác nhau tương ứng với hai đơn thức khác nhau và hệ số của $$x^k$$ trong vế phải đúng bằng $$C_{m_s}^{k_s} \cdots C_{m_1}^{k_1} C_{m_0}^{k_0}$$, trong đó $$k = k_s p^s + \dots + k_1 p + k_0$$ là biểu diễn cơ số $$p$$ của $$k$$. Từ đó, bằng cách so sánh hệ số của $$x^n$$ ở hai vế theo modulo $$p$$, ta suy điều phải chứng minh.

Nhận xét rằng hệ thức $$(9)$$ tương đương với sự kiện quen biết sau đây mà ta có thể chứng minh trực tiếp dựa vào công thức đại số hay định lý Kummer.

**Hệ quả 14.** *Với mọi số nguyên dương $$k$$. Tất cả các hệ số của hàng $$p^k$$ đều chia hết cho $$p$$, ngoại trừ hệ số đầu tiên và hệ số cuối cùng.*

Chú ý rằng $$C_b^a = 0$$ khi và chỉ khi $$a < b$$ và $$C_b^a$$ không chia hết cho $$p$$ nếu $$0 \le a, b \le p - 1$$. Vì vậy, định lý 12 dẫn đến

**Hệ quả 15.** *Hệ số tổ hợp $$C_m^n$$ chia hết cho số nguyên tố $$p$$ khi và chỉ khi tồn tại một chỉ số $$i$$ để $$m_i < n_i$$ với $$m = \overline{\dots m_1 m_0}_p$$, $$n = \overline{\dots n_1 n_0}_p$$ là các cách viết của $$m$$ và $$n$$ trong hệ cơ số $$p$$.*

Chú ý rằng hệ quả trên đây cũng có thể được suy ra từ định lý Kummer. Tương tự, ta cũng có thể sử dụng định lý Lucas để thiết lập một số kết quả đã nhận được. Chẳng hạn định lý Lucas cho chúng ta một chứng minh khác của định lý 9.

*(Hình 3: Nhà toán học người Pháp François Édouard Anatole Lucas (1842 – 1891). Dãy số Lucas, rất gần với dãy Fibonacci được đặt tên theo tên của ông. Ông cũng là người phát minh ra trò chơi Tháp Hà Nội nổi tiếng.)*

**Một câu hỏi mở dành cho bạn đọc.** Để kết thúc bài viết, nhắc lại rằng định lý Lucas có các chứng minh tổ hợp khá đẹp đẽ. Phải chăng các định lý Legendre và Kummer cũng có các chứng minh tổ hợp?
