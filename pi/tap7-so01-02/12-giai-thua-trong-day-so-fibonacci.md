---
layout: pi_article
issue_slug: "tap7-so01-02"
section: "Học cùng Pi"
title: "Giai thừa trong dãy số Fibonacci"
author: "Nguyễn Xuân Thọ (Đại học Bách Khoa Hà Nội)"
pages: "48–50"
lang: vi
permalink: /pi/tap7-so01-02/giai-thua-trong-day-so-fibonacci/
---

Dãy số Fibonacci, đặt theo tên nhà toán học người Ý Fibonacci (1170 – 1250), được xác định bởi $$F_0 = 0, F_1 = 1, F_{n+1} = F_n + F_{n-1}$$ với mọi $$n \ge 1$$. Đây là một trong những dãy số nổi tiếng nhất trong toán học. Tạp chí toán học Fibonacci Quarterly [3] của Canada chỉ xuất bản những nghiên cứu liên quan đến dãy Fibonacci. Vào năm 1964, nhà toán học người Anh John H. E. Cohen chứng minh có đúng ba số chính phương trong dãy Fibonacci, đó là $$0, 1$$, và $$144$$ [2]. Một câu hỏi tự nhiên là liệu ta có thể tìm tất cả các giai thừa trong dãy Fibonacci. Câu hỏi này được giải quyết bởi Rajagopal và Griffiths [5]. Họ chỉ ra $$1!$$ và $$2!$$ là hai số giai thừa duy nhất trong dãy Fibonacci. Nói cách khác, ta có định lý sau.

**Định lý 1.** *Phương trình*

$$F_n = m! \qquad (1)$$

*không có nghiệm nguyên dương với $$n \ge 4$$, trong đó $$F_n$$ là số Fibonacci thứ $$n$$.*

Tuy nhiên, chứng minh của Rajagopal và Griffiths sử dụng định lý Carmichael về ước số nguyên thủy [1], một kết quả không tầm thường. Trong bài báo này, tác giả trình bày một chứng minh khác cho Định lý 1. Với mỗi số nguyên dương $$m$$, ta ký hiệu $$v_2(m)$$ là số mũ cao nhất của $$2$$ chia hết $$m$$. Chú ý rằng với mọi $$n > 0$$ thì

$$F_n = \frac{u^n - v^n}{u - v} > \frac{u^n - 1}{\sqrt{5}},$$

trong đó $$u = (1 + \sqrt{5})/2$$ và $$v = (1 - \sqrt{5})/2$$.

Ta cần một số bổ đề.

**Bổ đề 2.** *Với mọi số nguyên dương $$n$$ thì*

$$v_2(F_n) = \begin{cases} 0 & \text{nếu } n \not\equiv 0 \pmod{3} \\ 1 & \text{nếu } n \equiv 3 \pmod{6} \\ v_2(n) + 2 & \text{nếu } n \equiv 0 \pmod{6}. \end{cases} \qquad (2)$$

Trong chứng minh Bổ đề 2, ta cần đến dãy số Lucas. Dãy Lucas $$(L_n)_{n \ge 0}$$ được xác định bởi $$L_0 = 2, L_1 = 1, L_{n+1} = L_n + L_{n-1}$$ với mọi $$n \ge 1$$. Chú ý rằng $$L_n = u^n + v^n$$ với mọi $$n \ge 0$$.

*Chứng minh.* Xét dãy $$(F_n)_{n \ge 0}$$ modulo $$4$$: $$0, 1, 1, 2, 3, 1, 0, 1, 1, 2, 3, \dots$$ Đây là một dãy tuần hoàn theo chu kỳ $$6$$. Dễ thấy $$(2)$$ đúng với $$n \le 6$$. Giả sử $$(2)$$ đúng với $$n < k$$ ($$k \ge 6, k \in \mathbb{Z}^+$$). Xét $$n = k$$. Ta chỉ cần xét trường hợp $$6 \mid k$$ vì nếu không $$v_2(F_k) = 0$$ khi $$3 \nmid k$$ và $$v_2(F_k) = 1$$ khi $$6 \mid (k - 3)$$.

Đặt $$k = 6m$$, với $$m \in \mathbb{Z}^+$$. Khi đó

$$F_n = \frac{u^{6m} - v^{6m}}{u - v} = \frac{u^{3m} - v^{3m}}{u - v}(u^{3m} + v^{3m}) = F_{3m}L_{3m}. \qquad (3)$$

Xét dãy $$(L_n)_{n \ge 0}$$ modulo $$8$$, dãy này có dạng: $$2, 1, 3, 4, 7, 3, 2, 5, 7, 4, 3, 7, 2, 1, 3, \dots$$ Từ đó suy ra dãy Lucas modulo $$8$$ tuần hoàn với chu kỳ $$12$$. Hơn nữa, $$8 \nmid L_n$$ với mọi $$n \in \mathbb{Z}^+$$ và

$$v_2(L_n) = \begin{cases} 0 & \text{nếu } n \equiv 1, 2 \pmod{3} \\ 2 & \text{nếu } n \equiv 3 \pmod{6} \\ 1 & \text{nếu } n \equiv 0 \pmod{6}. \end{cases} \qquad (4)$$

Nếu $$2 \nmid m$$ thì $$3m \equiv 3 \pmod{6}$$. Theo $$(4)$$ thì $$v_2(L_{3m}) = 2$$. Từ $$(3)$$ suy ra

$$v_2(F_{6m}) = v_2(F_{3m}) + 2 = 3.$$

Nếu $$2 \mid m$$ thì $$3m \equiv 0 \pmod{6}$$. Theo $$(4)$$ thì $$v_2(L_{3m}) = 1$$. Từ $$(3)$$ và $$(2)$$ suy ra

$$v_2(F_{6m}) = v_2(F_{3m}) + 1 = v_2(m) + 3.$$

Suy ra $$(2)$$ đúng với $$n = k$$. Bổ đề được chứng minh. $$\square$$

**Bổ đề 3.** *Với mọi số nguyên dương $$n$$ thì*

$$v_2(n!) \ge n - 1 - \log_2 n. \qquad (5)$$

*Chứng minh.* Giả sử $$n$$ có biểu diễn theo hệ nhị phân là

$$\overline{s_k s_{k-1} \dots s_1}_{(2)} = n.$$

Khi đó $$s_k = 1$$ và $$n \ge 2^{k-1}$$. Đặt $$S_2(n) = s_1 + s_2 + \dots + s_k$$. Thì

$$S_2(n) \le k \le 1 + \log_2 n.$$

Mặt khác theo công thức Legendre (công thức Legendre nói rằng với mọi số nguyên tố $$p$$ thì $$v_p(n!) = (n - S_p(n))/(p - 1)$$, trong đó $$S_p(n)$$ là tổng các chữ số trong biểu diễn cơ số $$p$$ của $$n$$) thì

$$v_2(n!) = n - S_2(n).$$

Nên

$$v_2(n!) \ge n - 1 - \log_2 n. \qquad \square$$

**Bổ đề 4.** *Với mọi số nguyên dương $$n \ge 15$$ thì*

$$2^{n-3} > n^3. \qquad (6)$$

*Chứng minh.* Với $$n = 15$$ thì $$(6)$$ đúng vì $$2^{12} = 4096 > 3375 = 15^3$$. Giả sử $$(6)$$ đúng với $$n = m \ge 15$$. Khi đó

$$2^{m+1-3} = 2 \cdot 2^{m-3} > 2m^3 = m^3 + m^3 \ge m^3 + 15m^2 = m^3 + 3m^2 + 3m + 1 + 3(m^2 - m) + (m^2 - 1) + 8m^2 > m^3 + 3m^2 + 3m + 1 = (m + 1)^3.$$

Suy ra $$(6)$$ đúng với $$n = m + 1$$. Theo quy nạp có $$(6)$$ đúng với mọi $$n \ge 15$$. $$\square$$

**Bổ đề 5.** *Với mọi số nguyên dương $$n \ge 2$$ thì*

$$u^{n^2} > 1 + \sqrt{5}n!, \qquad (7)$$

*trong đó $$u = (1 + \sqrt{5})/2$$.*

*Chứng minh.* Với $$n = 2$$ thì $$(7)$$ trở thành $$u^4 > 1 + 2\sqrt{5}$$, hay $$\frac{7 + 3\sqrt{5}}{2} > 1 + 2\sqrt{5}$$, hay, một cách tương đương, $$5 > \sqrt{5}$$, do đó hiển nhiên đúng.

Giả sử $$(7)$$ đúng với $$n = m \ge 2$$. Trước hết, để ý rằng $$u^2 = \frac{3 + \sqrt{5}}{2} > 2$$, nói riêng $$u^{2m} > 2^m = (1 + 1)^m = 1 + \binom{m}{1} + \dots > m + 1$$ với mọi $$m \ge 2$$. Từ đó,

$$u^{(m+1)^2} = u^{m^2} \cdot u^{2m+1} > u^{m^2} \cdot u^{2m} > (1 + \sqrt{5}m!)(m + 1) > 1 + \sqrt{5}(m + 1)!.$$

Suy ra $$(7)$$ đúng với $$n = m + 1$$. Như vậy, theo nguyên lý quy nạp thì $$(7)$$ đúng với mọi $$n \ge 2$$. $$\square$$

Bây giờ ta chứng minh Định lý 1.

*Chứng minh.* Giả sử tồn tại các số nguyên dương $$m, n$$ với $$n \ge 4$$ sao cho

$$F_n = m!. \qquad (8)$$

Do $$F_4 = 3$$ không là một số giai thừa nên ta phải có $$F_n \ge F_5 = 5$$, dẫn đến $$m \ge 3$$. Nếu $$m = 4$$ thì $$F_n = 24$$, điều này là vô lý do dãy Fibonacci là dãy số tăng kể từ số hạng thứ ba và $$F_8 = 21 < 24 < F_9 = 34$$. Suy ra $$m \ge 5$$. Khi đó $$3, 4, 5$$ đều là ước của $$m!$$ nên cũng là ước của $$F_n$$. Theo $$(2)$$ ta có $$6 \mid n$$.

Xét dãy $$(F_n)_{n \ge 0}$$ modulo $$3$$: $$0, 1, 1, 2, 0, 2, 2, 1, 0, 1, 1, \dots$$ Từ đó suy ra dãy Fibonacci modulo $$3$$ tuần hoàn với chu kỳ $$8$$ và $$3 \mid F_n$$ khi và chỉ khi $$4 \mid n$$.

Xét dãy $$(F_n)_{n \ge 0}$$ modulo $$5$$: $$0, 1, 1, 2, 3, 0, 3, 3, 1, 4, 0, 4, 4, 3, 2, 0, 2, 2, 4, 1, 0, 1, 1, \dots$$ Suy ra dãy Fibonacci modulo $$5$$ tuần hoàn với chu kỳ $$20$$ và $$5 \mid F_n$$ khi và chỉ khi $$5 \mid n$$.

Từ các lập luận trên ta suy ra $$4, 5, 6$$ đều là ước của $$n$$. Suy ra $$60 \mid n$$. Nói riêng, ta có $$n \ge 60$$. Chú ý rằng $$u^2 > 2$$ nên

$$m! = F_n \ge F_{60} > \frac{u^{60} - 1}{\sqrt{5}} > 15!.$$

Trong ước lượng trên, bất đẳng thức $$(u^{60} - 1)/(15!\sqrt{5}) > 1$$ có thể được kiểm tra bằng các tính toán trực tiếp dựa vào các phần mềm tính toán hoặc chỉ đơn giản bằng một chiếc máy tính cầm tay. Suy ra

$$m \ge 16.$$

Nhắc lại rằng, theo $$(2)$$ thì

$$v_2(F_n) = 2 + v_2(n).$$

Kết hợp điều này với $$(5)$$ ta suy ra

$$2 + v_2(n) = v_2(m!) \ge m - 1 - \log_2 m,$$

cho nên

$$v_2(n) \ge m - 3 - \log_2 m.$$

Do đó, ta có

$$n \ge 2^{v_2(n)} \ge \frac{2^{m-3}}{m}. \qquad (9)$$

Chú ý rằng $$m \ge 16$$ nên bằng cách kết hợp $$(6), (7)$$, và $$(9)$$ ta thu được

$$m! = F_n > \frac{u^n - 1}{\sqrt{5}} > \frac{u^{2^{m-3}/m} - 1}{\sqrt{5}} > \frac{u^{m^2} - 1}{\sqrt{5}} > m!,$$

vô lý. Định lý 1 được chứng minh. $$\square$$

## Tài liệu tham khảo

- [1] R. D. Carmichael, *On the numerical factors of the arithmetic forms $$\alpha^n \pm \beta^n$$*, Annals of Mathematics, 15 (1/4) (1913), 30–70.
- [2] J. H. E. Cohn, *Square Fibonacci numbers*, Fibonacci Quarterly, 2 (2) (1964), 109–113.
- [3] Fibonacci Quarterly. `https://www.fq.math.ca/`
- [4] Legendre's formula, Wikipedia. `https://en.wikipedia.org/wiki/Legendre%27s_formula`
- [5] S. Rajagopal và M. Griffiths, *On Fibonacci numbers that are factorials*, Mathematical Gazette, 98 (541) (March 2014), 104–107.
