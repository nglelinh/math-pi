---
layout: pi_article
issue_slug: "tap2-so05"
volume: 2
issue: 5
year: 2018
slug: "cac-so-dong-du-tu-phuong-trinh-nghiem-nguyen-den-duong-cong-elliptic"
section: "Toán học từ cổ điển đến hiện đại"
title: "Các số đồng dư: từ phương trình nghiệm nguyên đến đường cong elliptic"
author: "Hà Huy Khoái"
pages: "11–14"
lang: vi
permalink: /pi/tap2-so05/cac-so-dong-du-tu-phuong-trinh-nghiem-nguyen-den-duong-cong-elliptic/
---

Các bạn tự mình thử thách tính kiên nhẫn một chút nhé. Đặt:

$$a = \frac{411340519227716149383203}{21666555693714761309610},$$

$$b = \frac{6803298487826435051217540}{411340519227716149383203},$$

$$c = \frac{224403517704336969924557513090674863160948472041}{8912332268928859588025535178967163570016480830}.$$

Chịu khó kiểm tra, các bạn sẽ thấy

$$a^2 + b^2 = c^2; \quad \frac{ab}{2} = 157. \qquad (1)$$

Như vậy, $$a, b, c$$ chính là ba cạnh của một tam giác vuông có diện tích bằng $$157$$. Điều ngạc nhiên ở đây là số đo của các cạnh đều là phân số tối giản (số hữu tỷ) với mẫu số khá lớn. Tam giác vuông có cạnh hữu tỷ và diện tích bằng $$157$$ trên đây được tìm ra khoảng năm 1980, bởi nhà toán học nổi tiếng người Đức Don Zagier.

Việc kiểm tra đẳng thức (1) là quá dễ dàng, nhưng việc tìm ra tam giác vuông đặc biệt đó lại không hề đơn giản. Don Zagier đã phải áp dụng lý thuyết đường cong elliptic, một lý thuyết rất quan trọng của Toán học mà ta sẽ còn nhiều lần nhắc đến.

**Định nghĩa.** Số nguyên dương $$n$$ được gọi là *số đồng dư* nếu tồn tại tam giác vuông có các cạnh với số đo hữu tỷ, và diện tích bằng $$n$$.

Như vậy, Zagier đã chỉ ra rằng $$157$$ là một số đồng dư. Ta có thể chỉ thêm nhiều số đồng dư khác, chẳng hạn $$6$$ là một số đồng dư vì nó là diện tích của tam giác vuông cạnh bằng $$3, 4, 5$$. Chú ý rằng tam giác với các cạnh $$\{3, 4, 5\}$$ không phải là tam giác vuông duy nhất có cạnh hữu tỷ, diện tích bằng $$6$$: tam giác với các cạnh $$\{120/7, 7/10, 1201/70\}$$ cũng có tính chất đó. Hơn nữa, có nhiều vô hạn tam giác cạnh hữu tỷ, diện tích bằng $$6$$ (điều này cũng được giải thích bởi lý thuyết đường cong elliptic).

Chỉ qua vài ví dụ trên đây, ta thấy rằng các số đồng dư – được định nghĩa rất "sơ cấp" – liên quan mật thiết đến lý thuyết đường cong elliptic, một lý thuyết sâu sắc của toán học hiện đại. Đường cong elliptic cũng đóng vai trò cơ bản trong chứng minh Định lý lớn Fermat, và là công cụ để xây dựng hệ mật mã khoá công khai được dùng rộng rãi nhất hiện nay.

Mối liên quan của số đồng dư với đường cong elliptic chỉ được biết đến từ năm 1952 trong công trình của Heegner, khi ông dùng lý thuyết đó để chứng minh rằng các số nguyên tố $$p \equiv 5 \pmod 8$$ hoặc $$p \equiv 7 \pmod 8$$ là những số đồng dư, trong khi các số đồng dư có lịch sử lâu đời hơn rất nhiều.

Các số đồng dư đã được nói đến trong những công trình của các nhà toán học Ả-rập từ thế kỷ thứ 10. Người Ả-rập đã biết các số sau đây là số đồng dư: $$5, 6, 14, 15, 21, 30, 34, 75, 70, 110, 154, 190, \dots$$ Trong danh sách của họ có mười số đồng dư lớn hơn $$100$$, chẳng hạn $$10374$$.

Năm 1225, Fibonacci được Hoàng đế Fredric II ra câu đố sau: *tìm ba số hữu tỷ mà các bình phương của chúng lập thành cấp số cộng với công sai bằng $$5$$*, tức là tìm các số hữu tỷ $$r, z, s$$ thoả mãn

$$r^2 - z^2 = z^2 - s^2 = 5.$$

Nếu các số hữu tỷ như thế tồn tại, thì bằng cách đặt

$$a = r - s, \quad b = r + s, \quad c = 2z,$$

ta có tam giác vuông cạnh hữu tỷ $$\{a, b, c\}$$ với diện tích bằng $$5$$. Ngược lại, nếu có tam giác vuông cạnh hữu tỷ và diện tích bằng $$5$$ thì ta dễ có cấp số cộng thoả mãn bài ra. Như vậy, để trả lời câu đố của Vua Fredric II, chỉ cần chứng tỏ $$5$$ là số đồng dư. Fibonacci đã chỉ ra rằng $$5$$ và $$7$$ là những số đồng dư, các tam giác có diện tích bằng $$5$$ và $$7$$ mà ông đưa ra có các cạnh tương ứng là $$3/2, 20/3, 41/6$$ và $$35/12, 24/5, 337/60$$.

Fibonacci cũng phát biểu, mà không chứng minh, rằng số $$1$$ và tất cả các số chính phương đều không phải là những số đồng dư. Điều này được Fermat chứng minh nhờ phương pháp *quy nạp lùi* nổi tiếng của ông.

**Định lý.** *Số $$1$$ không phải là số đồng dư.*

*Chứng minh.* Giả sử $$1$$ là số đồng dư. Khi đó dễ thấy tồn tại các số nguyên dương $$x, y, z, t$$ thoả mãn:

$$x^2 + y^2 = z^2; \quad xy = 2t^2, \qquad (2)$$

trong đó $$x, y, z$$ nguyên tố cùng nhau đôi một. Như vậy, $$x, y, z$$ là một bộ Pythagore nguyên thuỷ (xem sách *Số học*, Hà Huy Khoái, NXB Giáo dục, 2003). Có thể xem $$x$$ lẻ, $$y$$ chẵn, và do tính chất của bộ Pythagore nguyên thuỷ, tồn tại các số nguyên dương $$m, n$$ với $$n$$ lẻ thoả mãn $$x = n^2, y = 2m^2$$. Khi đó, ta có

$$x^2 + 4m^4 = z^2.$$

Như vậy

$$\frac{z + x}{2} \cdot \frac{z - x}{2} = m^4.$$

Vì $$x, z$$ lẻ, nguyên tố cùng nhau nên $$\frac{z + x}{2}$$ và $$\frac{z - x}{2}$$ là những số nguyên dương nguyên tố cùng nhau. Do đó, mỗi một trong chúng là luỹ thừa bậc $$4$$ của số nguyên dương, tức là tồn tại các số nguyên dương nguyên tố cùng nhau $$k$$ và $$l$$ sao cho:

$$k^4 = \frac{z + x}{2}, \quad l^4 = \frac{z - x}{2}.$$

Như vậy

$$n^2 = x = k^4 - l^4 = (k^2 + l^2)(k^2 - l^2),$$

$$z = k^4 + l^4.$$

Nếu $$(k^2 + l^2)$$ và $$(k^2 - l^2)$$ có ước chung $$d$$ thì $$d$$ phải chia hết $$2k^2$$ và $$2l^2$$. Vì $$x$$ lẻ, $$n$$ lẻ nên $$d$$ lẻ. Như vậy $$d$$ phải chia hết $$k$$ và $$l$$, mà $$k, l$$ nguyên tố cùng nhau nên $$d = 1$$. Tích các số $$(k^2 + l^2)$$ và $$(k^2 - l^2)$$ là số chính phương, mà chúng nguyên tố cùng nhau nên mỗi số đều là số chính phương, suy ra tồn tại các số nguyên dương nguyên tố cùng nhau $$r$$ và $$s$$ sao cho

$$r^2 = k^2 + l^2; \quad s^2 = k^2 - l^2.$$

Do $$n$$ lẻ nên $$r$$ và $$s$$ đều lẻ. Ta có

$$k^2 = \frac{r^2 + s^2}{2} = \left(\frac{r + s}{2}\right)^2 + \left(\frac{r - s}{2}\right)^2,$$

$$l^2 = \frac{r^2 - s^2}{2}.$$

Đặt

$$x_1 = \frac{r + s}{2}, \quad y_1 = \frac{r - s}{2}, \quad z_1 = k.$$

Do $$r, s$$ lẻ nên $$x_1, y_1$$ là những số nguyên. Ta cũng có

$$x_1 y_1 = \frac{r^2 - s^2}{4} = 2 \left(\frac{l}{2}\right)^2.$$

Do $$s$$ lẻ nên $$s^2 \equiv 1 \pmod 4$$. Như vậy $$k^2 - l^2 \equiv 1 \pmod 4$$, suy ra $$l$$ chẵn, nên $$t_1 = l/2$$ là số nguyên. Như vậy, tồn tại bốn số nguyên $$x_1, y_1, z_1, t_1$$ thoả mãn:

$$x_1^2 + y_1^2 = z_1^2, \quad x_1 y_1 = 2t_1^2.$$

Hơn nữa, $$z = k^4 + l^4 > k^4 \ge k = z_1 > 0$$. Như vậy, ta tìm được dãy các số nguyên dương $$\{x_n, y_n, z_n, t_n\}$$ thoả mãn phương trình (2). Vì $$0 < z_{n+1} < z_n$$ nên dãy $$z_n$$ hội tụ. Nhưng đó là dãy số nguyên dương, nên từ lúc nào đó $$z_n$$ là hằng số, mâu thuẫn. Điều này kết thúc chứng minh.

**Nhận xét.** Do $$1$$ không là số đồng dư, nên suy ra mọi số chính phương đều không là số đồng dư.

Thật vậy, nếu $$n^2$$ là số đồng dư thì tồn tại các số nguyên dương $$x, y, z, t$$ thoả mãn

$$x^2 + y^2 = z^2, \quad xy = 2n^2 t^2.$$

Khi đó, tam giác với các cạnh $$x/nt, y/nt, z/nt$$ sẽ là tam giác vuông cạnh hữu tỷ và diện tích bằng $$1$$, suy ra $$1$$ là số đồng dư, mâu thuẫn.

Nhận xét trên đây cũng cho thấy rằng, nếu số $$n$$ nào đó là số đồng dư, thì $$nt^2$$ cũng là số đồng dư với mọi số nguyên dương $$t$$. Như vậy, do mỗi số nguyên dương đều có thể viết dưới dạng $$nt^2$$, trong đó $$n$$ là tích những số nguyên tố khác nhau, nên bài toán các số đồng dư chỉ cần xét với những số $$n$$ không có ước chính phương khác $$1$$ (các số *squarefree*).

Việc xét số squarefree có là số đồng dư hay không lại dẫn ta một cách tự nhiên đến với các *đường cong elliptic*. Ta có Mệnh đề sau:

**Mệnh đề.** *Giả sử $$n$$ là số nguyên dương không có ước chính phương khác $$1$$. Khi đó, các mệnh đề sau là tương đương:*

1. *Tồn tại số hữu tỷ $$z$$ sao cho $$r = \sqrt{z^2 + n}$$ và $$s = \sqrt{z^2 - n}$$ cũng là các số hữu tỷ.*
2. *$$n$$ là số đồng dư.*
3. *Có thể viết $$n = \lambda^2 pq (p^2 - q^2)$$, trong đó $$\lambda$$ là số hữu tỷ khác không và $$p, q$$ là các số nguyên khác không và nguyên tố cùng nhau.*
4. *Tồn tại nghiệm hữu tỷ $$x$$ và $$y \neq 0$$ của phương trình:*

$$y^2 = x^3 - n^2 x. \qquad (3)$$

*Chứng minh.*

- $$1 \Rightarrow 2$$: Ta có $$2n = r^2 - s^2 = (r + s)(r - s)$$. Đặt $$a = r - s, b = r + s$$, ta có: $$a^2 + b^2 = 2(r^2 + s^2) = 4z^2 = (2z)^2$$. Vì vậy, ta có thể đặt $$c = 2z$$. Vì $$a, b$$ và $$c$$ là các số hữu tỷ nên $$n$$ là số đồng dư.
- $$2 \Rightarrow 3$$: Từ những nhận xét trên đây, có thể thấy mỗi số đồng dư là số đo diện tích của một tam giác vuông cạnh *nguyên dương*. Giả sử $$n$$ là số đo diện tích của tam giác vuông có các cạnh $$a, b, c$$ nguyên, $$2n = ab$$, ta có

$$n = \frac{ab}{2} = \frac{\lambda(p^2 - q^2)(2\lambda pq)}{2} = \lambda^2 pq (p^2 - q^2).$$

- $$3 \Rightarrow 4$$: Đặt $$x = \frac{np}{q}$$ và $$y = \frac{n^2}{\lambda q^2} \neq 0$$. Do đó, ta có $$x$$ và $$y \neq 0$$ sao cho $$y^2 = x^3 - n^2 x$$.
- $$4 \Rightarrow 1$$: Nhận xét rằng từ phương trình (3), ta có thể nhận được các cạnh của một tam giác vuông sao cho:

$$a = \left\lvert \frac{nx}{y} \right\rvert, \quad b = \left\lvert \frac{n^2 - x^2}{y} \right\rvert, \quad c = \left\lvert \frac{n^2 + x^2}{y} \right\rvert.$$

Đặt

$$z = \frac{n^2 + x^2}{\lvert 2y \rvert}.$$

Khi đó

$$z^2 \pm n = \frac{1}{4y^2} (x^4 + 2n^2 x^2 + n^4 \pm 4y^2 n) = \frac{1}{4y^2} (x^4 \pm 4nx^3 + 2n^2 x^2 \mp 4n^3 x + n^4) = \frac{1}{4y^2} (x^2 \pm 2nx - n^2)^2.$$

Vì vậy, $$r = \sqrt{z^2 + n} = \left\lvert \frac{x^2 + 2nx - n^2}{2y} \right\rvert$$ và $$s = \sqrt{z^2 - n} = \left\lvert \frac{x^2 - 2nx - n^2}{2y} \right\rvert$$ cũng là các số hữu tỷ do $$x$$ và $$y \neq 0$$ là các số hữu tỷ.

Sử dụng phần 3/ của Mệnh đề trên, ta có thể lập một danh sách những số đồng dư, chẳng hạn:

| $$p$$ | $$q$$ | $$n$$ | $$a, b, c$$ |
|---|---|---|---|
| 2 | 1 | 6 | $$3, 4, 5$$ |
| 3 | 2 | 30 | $$5, 12, 13$$ |
| 4 | 1 | 15 | $$15/2, 4, 17/2$$ |
| 4 | 3 | 21 | $$7/2, 12, 25/2$$ |
| 5 | 2 | 210 | $$21, 20, 29$$ |
| 5 | 4 | 5 | $$3/2, 20/3, 41/6$$ |
| 8 | 1 | 14 | $$63/6, 8/3, 65/6$$ |
| 9 | 8 | 34 | $$17/6, 24, 145/6$$ |
| 9 | 4 | 65 | $$65/6, 12, 97/6$$ |
| 16 | 9 | 7 | $$35/12, 24/5, 337/60$$ |
| 25 | 16 | 41 | $$123/20, 40/3, 881/60$$ |

Như đã thấy, ta có thể xây dựng một thuật toán để đưa ra một danh sách các số đồng dư bằng cách thay đổi $$p$$ và $$q$$. Đáng tiếc là chúng ta không thể biết một số nguyên cho trước nào đó có là số đồng dư hay không. Ví dụ, số $$13$$ không nằm trong danh sách trên nhưng nó là một số đồng dư.

Để trả lời câu hỏi: *khi nào $$n$$ là một số đồng dư*, ta phải sử dụng lý thuyết các đường cong elliptic. Đây là một trong những lý thuyết phong phú nhất của toán học, và trong bài này, ta chỉ có thể giới hạn ở việc tìm hiểu rất sơ lược về đường cong elliptic.

Nhưng tại sao một bài toán về phương trình nghiệm nguyên lại liên quan chặt chẽ đến "đường cong"?

Tại sao bài toán về số đồng dư lại phải chờ câu hỏi đến từ một trong những giả thuyết khó nhất của toán học: giả thuyết Birch–Swinnerton-Dyer về L-hàm của đường cong elliptic (vẫn còn là giả thuyết chưa được chứng minh hay bác bỏ)?

Thực ra, số và đường có "duyên nợ" từ khi mới sinh ra, như sách *"Cơ sở"* của Euclid đã chỉ rõ. Nhưng đây là một đề tài dài, và sẽ là nội dung của Phần II bài viết này.

*(còn nữa)*
