---
layout: pi_article
issue_slug: "tap3-so12"
volume: 3
issue: 12
year: 2019
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "9-15"
lang: vi
permalink: /pi/tap3-so12/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P331.** Ban đầu, Jeny có một số tự nhiên. Bạn nhân số đó với $$17$$, sau đó đem cộng kết quả với $$213$$, được bao nhiêu thì chia cho $$4$$. Với số nhận được, bạn đem trừ đi $$9$$, rồi nhân với $$15$$ và cuối cùng thì trừ đi $$254$$. Kết quả cuối cùng mà Jeny nhận được là $$1111$$. Hỏi số ban đầu mà Jeny có là số nào?

**Lời giải** *(theo các lời giải Tòa soát nhận được)*.

Từ quá trình tính toán của Jeny, hiển nhiên suy ra số ban đầu Jeny có là:

$$(((1111 + 254) : 15 + 9) \cdot 4 - 213) : 17 = 11.$$

**Bình luận và Nhận xét.**

Tòa soạn đã nhận được lời giải của các bạn *Lê Ngọc Tùng* (lớp 9A, trường THCS Nguyễn Trực, Thanh Oai, Hà Nội) và *Nguyễn Hà Linh* (lớp 6, trường THCS Giảng Võ, Ba Đình, Hà Nội). Lời giải của hai bạn vừa nêu là các lời giải đúng.

*Lê Huy*

---

**P332.** Cho hai phân số không bằng nhau, một phân số có mẫu số bằng $$7$$, phân số còn lại có mẫu số bằng $$9$$. Hỏi hiệu số của phân số lớn hơn và phân số nhỏ hơn nhỏ nhất bằng bao nhiêu?

**Lời giải** *(theo lời giải của tác giả bài toán)*.

Giả sử $$\frac{a}{7}$$ và $$\frac{b}{9}$$, $$a, b \in \mathbb{Z}$$, tương ứng là phân số có mẫu số bằng $$7$$ và phân số có mẫu số bằng $$9$$. Khi đó, hiệu số của phân số lớn hơn và phân số nhỏ hơn sẽ là:

$$\left\lvert \frac{a}{7} - \frac{b}{9} \right\rvert = \left\lvert \frac{9a - 7b}{63} \right\rvert = \frac{\lvert 9a - 7b \rvert}{63}. \quad (1)$$

Vì $$a, b \in \mathbb{Z}$$ nên $$\lvert 9a - 7b \rvert \in \mathbb{Z}$$. (2)

Do $$\frac{a}{7} \neq \frac{b}{9}$$ (theo giả thiết) nên

$$9a - 7b \neq 0. \quad (3)$$

Từ (2) và (3) suy ra, $$\lvert 9a - 7b \rvert \ge 1$$. Kết hợp với (1), ta được:

$$\left\lvert \frac{a}{7} - \frac{b}{9} \right\rvert \ge \frac{1}{63}.$$

Hơn nữa, với $$a = 4, b = 5$$, ta có:

$$\left\lvert \frac{a}{7} - \frac{b}{9} \right\rvert = \left\lvert \frac{4}{7} - \frac{5}{9} \right\rvert = \frac{1}{63}.$$

Vì vậy, giá trị nhỏ nhất của hiệu số được nêu trong đề bài bằng $$\frac{1}{63}$$.

**Bình luận và Nhận xét.**

1. Lời giải của bạn *Lê Ngọc Tùng* (lớp 9A, trường THCS Nguyễn Trực, Thanh Oai, Hà Nội) là lời giải duy nhất mà Tòa soạn nhận được.
2. Lời giải của bạn Tùng là lời giải đúng, tuy trong lời giải có nhiều phần không cần thiết. Xin nhắc lại rằng:
- Số $$m$$ được gọi là *giá trị nhỏ nhất* của biểu thức $$P$$, nếu $$m$$ là một giá trị của biểu thức $$P$$, và mọi giá trị của biểu thức $$P$$ đều không nhỏ hơn $$m$$;
- Số $$M$$ được gọi là *giá trị lớn nhất* của biểu thức $$P$$, nếu $$M$$ là một giá trị của biểu thức $$P$$, và mọi giá trị của biểu thức $$P$$ đều không lớn hơn $$M$$;
- Để khẳng định số $$m$$ (hay $$M$$) là một giá trị của biểu thức $$P$$, *không cần* chỉ ra tất cả các giá trị của các biến số, mà tại đó biểu thức $$P$$ nhận giá trị bằng $$m$$ (hay $$M$$).

*Lưu Thị Thanh Hà*

---

**P333.** An và Bình cùng tham gia một giải đấu cờ. Hai kỳ thủ bất kỳ đấu với nhau đúng một trận. Trong mỗi trận đấu, kỳ thủ thắng được $$1$$ điểm, thua được $$0$$ điểm, còn nếu kết quả hòa thì mỗi kỳ thủ được $$0{,}5$$ điểm. Kết thúc giải đấu, tổng số điểm của An và Bình là $$6{,}5$$ điểm, còn tất cả các kỳ thủ còn lại đều có số điểm bằng nhau. Hãy tính số người tham gia giải đấu.

**Lời giải** *(dựa theo lời giải của tác giả bài toán)*.

Giả sử, ngoài An và Bình, còn có $$n$$ kỳ thủ tham gia giải đấu ($$n \in \mathbb{N}^*$$). Khi đó, tổng số trận đấu của toàn giải đấu sẽ là $$\frac{(n+1)(n+2)}{2}$$ trận.

Ta thấy, với cách cho điểm đã nêu trong đề bài, mỗi trận đấu đều đóng góp đúng $$1$$ điểm cho tổng điểm của giải đấu. Vì thế, tổng điểm của toàn giải đấu sẽ là $$\frac{(n+1)(n+2)}{2}$$ điểm.

Do đó, gọi $$x$$ là số điểm của mỗi kỳ thủ trong $$n$$ kỳ thủ nói trên, theo giả thiết của bài ra, ta có:

$$6{,}5 + x \cdot n = \frac{(n+1)(n+2)}{2}$$

hay

$$13 + 2x \cdot n = (n+1)(n+2).$$

Từ đó, ta được

$$n(n - 2x + 3) = 11. \quad (*)$$

Vì ở mỗi trận đấu, mỗi kỳ thủ sẽ được hoặc $$1$$ điểm, hoặc $$0{,}5$$ điểm, hoặc $$0$$ điểm nên, dễ thấy, $$2x$$ là số nguyên. Suy ra, $$n - 2x + 3$$ là một số nguyên. Vì thế, từ $$(*)$$, với lưu ý $$n \in \mathbb{N}^*$$ suy ra $$n$$ là một ước dương của $$11$$. Do đó, ta có $$n \in \{1; 11\}$$.

Nếu $$n = 1$$ thì từ $$(*)$$ ta có:

$$1 - 2x + 3 = 11;$$

suy ra, $$x = -3{,}5$$, là điều vô lý, do phải có $$x \ge 0$$.

Vì thế, phải có $$n = 11$$.

Như vậy, nếu có một giải đấu như đề bài mô tả thì giải đấu ấy phải có $$13$$ kỳ thủ tham gia, gồm An, Bình và $$11$$ kỳ thủ khác.

Ngược lại, xét một giải đấu cờ, có An, Bình và $$11$$ kỳ thủ khác tham gia, với diễn biến như sau:
- Hai kỳ thủ bất kì đấu với nhau đúng một trận;
- Mỗi kỳ thủ đều thắng Bình, và hòa với tất cả các kỳ thủ còn lại.

Dễ thấy, giải đấu nêu trên thỏa mãn tất cả các giả thiết được nêu trong đề bài. Vậy, với giải đấu cờ như đề bài mô tả, số kỳ thủ tham dự giải là $$13$$.

**Bình luận và Nhận xét.**

Theo đánh giá của người chấm bài, bài đã ra là một bài toán nhẹ nhàng, thuộc kiểu bài quen thuộc. Hướng giải quyết bài toán rất tự nhiên. Tuy thế, không rõ vì lý do gì, tới thời điểm bản thảo phải vào nhà in, Tòa soạn vẫn chưa nhận được một lời giải nào từ bạn đọc.

*Nguyễn Khắc Minh*

---

**P334.** Chứng minh rằng phương trình

$$2x^2 + 6xy - y^2 = 20$$

không có nghiệm nguyên.

**Lời giải** *(của người chấm bài)*.

Viết lại phương trình đã cho dưới dạng tương đương:

$$(2x + 3y)^2 = 11y^2 + 40. \quad (1)$$

Tiếp theo, ta sẽ giải bài đã ra bằng phương pháp phản chứng.

Giả sử ngược lại, tồn tại cặp số nguyên $$(x_0, y_0)$$ là nghiệm của phương trình đã cho. Khi đó, theo (1), ta có:

$$(2x_0 + 3y_0)^2 = 11y_0^2 + 40. \quad (2)$$

Đặt $$n = 2x_0 + 3y_0$$.

Do $$11y_0^2 + 40 \equiv 7 \pmod{11}$$ nên từ (2) suy ra

$$n^2 \equiv 7 \pmod{11}. \quad (3)$$

Do đó, $$n \not\equiv 0 \pmod{11}$$; mà $$11$$ là số nguyên tố nên $$(n, 11) = 1$$. Vì thế, theo định lý Fermat nhỏ, ta có:

$$n^{10} \equiv 1 \pmod{11}.$$

Kết hợp điều vừa nhận được với (3), ta được:

$$7^5 \equiv 1 \pmod{11},$$

là điều vô lý, do

$$7^5 \equiv (7^2)^2 \cdot 7 \equiv 5^2 \cdot 7 \equiv 3 \cdot 7 \equiv -1 \pmod{11}.$$

Điều vô lý nhận được chứng tỏ giả sử phản chứng ở trên là sai. Và vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét.**

1. Từ (3) (trong lời giải trên), còn có thể tìm ra điều vô lý bằng cách dựa vào kết quả sau:

*"Phép chia một số chính phương cho $$11$$, chỉ có thể có số dư là $$0, 1, 3, 4, 5$$, hoặc $$9$$."*

Có thể chứng minh kết quả vừa nêu trên, tức chứng minh phép chia số $$n^2$$, $$n \in \mathbb{Z}$$, cho $$11$$ chỉ có thể có số dư là $$0, 1, 3, 4, 5$$, hoặc $$9$$, bằng cách xét lần lượt từng trường hợp có thể xảy ra đối với số dư của phép chia $$n$$ cho $$11$$ (có $$11$$ trường hợp tất cả).

2. Phương pháp đã được sử dụng trong lời giải trên, để chứng minh không thể có (2) (tức, chứng minh phải có $$(2x_0 + 3y_0)^2 \neq 11y_0^2 + 40$$), là một phương pháp số học thông dụng trong việc chứng minh hai số nguyên $$a, b$$ khác nhau; đó là, để chứng minh hai số nguyên $$a, b$$ khác nhau, ta chứng minh chúng không đồng dư với nhau theo một modulo nào đó. Phương pháp này đã được đề cập nhiều lần trên Tạp chí Pi.

3. Theo đánh giá của người chấm bài, bài đã ra là một bài toán rất cơ bản về phương trình nghiệm nguyên, thích hợp cho các em học sinh lớp cuối cấp THCS, đang ôn thi vào lớp 10 chuyên Toán. Các thầy, cô giáo có thể tạo ra các bài toán kiểu này cho học sinh luyện tập, bằng cách thay các ẩn $$u, v$$ trong phương trình Pell

$$u^2 - dv^2 = 1,$$

bởi các nhị thức bậc nhất thích hợp của hai biến $$x, y$$.

4. Tòa soạn đã nhận được tất cả hai lời giải từ bạn đọc, gồm một lời giải đúng, của bạn *Lê Ngọc Tùng* (lớp 9A, trường THCS Nguyễn Trực, Thanh Oai, Hà Nội), và một lời giải có ý giải đúng, nhưng chưa hoàn chỉnh, do lập luận thiếu chặt chẽ (áp dụng định lý Fermat nhỏ, nhưng chưa nêu ra đầy đủ các cơ sở cần thiết cho việc có thể áp dụng định lý đó).

*Lưu Thị Thanh Hà*

---

**P335.** Tại mỗi ô vuông của hình vuông $$3 \times 3$$, ta ghi một số nguyên. Biết rằng tổng các số trên mỗi hàng hoặc mỗi cột đều bằng $$0$$, còn tổng các số trong mỗi hình vuông $$2 \times 2$$ đều bằng $$1$$. Hãy tìm các số đã được ghi ở mỗi ô vuông.

**Lời giải** *(dựa theo lời giải của tác giả bài toán)*.

Kí hiệu các số được điền vào các ô vuông của hình vuông $$3 \times 3$$, như ở hình dưới đây:

| $$a$$ | $$b$$ | $$c$$ |
| :---: | :---: | :---: |
| $$d$$ | $$e$$ | $$f$$ |
| $$g$$ | $$h$$ | $$i$$ |

Hình vuông $$2 \times 2$$ chứa các số $$x, y, z, t$$ được kí hiệu bởi $$(x, y, z, t)$$.

Xét tất cả bốn hình vuông con $$2 \times 2$$ của hình vuông $$3 \times 3$$; theo giả thiết, ta có:

$$4 = (a + b + d + e) + (b + c + e + f) + (d + e + g + h) + (e + f + h + i)$$
$$= (a + b + c) + 2(d + e + f) + (b + e + h) + (g + h + i) + e = e.$$

Xét cặp hình vuông $$(a, b, d, e)$$ và $$(b, c, e, f)$$; theo giả thiết, ta có:

$$2 = (a + b + d + e) + (b + c + e + f) = (a + b + c) + (d + e + f) + b + e = b + 4;$$

suy ra, $$b = -2$$.

Bằng cách xét hoàn toàn tương tự, lần lượt đối với các cặp hình vuông $$(a, b, d, e)$$ và $$(d, e, g, h)$$, $$(b, c, e, f)$$ và $$(e, f, h, i)$$, $$(d, e, g, h)$$ và $$(e, f, h, i)$$, ta sẽ được: $$d = -2, f = -2, h = -2$$.

Như thế, đến đây, ta có bảng:

| $$a$$ | $$-2$$ | $$c$$ |
| :---: | :---: | :---: |
| $$-2$$ | $$4$$ | $$-2$$ |
| $$g$$ | $$-2$$ | $$i$$ |

Từ đó, bằng cách xét lần lượt các hình vuông con $$2 \times 2$$, theo thứ tự từ trái qua phải, từ trên xuống dưới, ta sẽ được: $$a = 1, c = 1, g = 1, i = 1$$.

Như vậy, ta có bảng với các số được điền như sau:

| $$1$$ | $$-2$$ | $$1$$ |
| :---: | :---: | :---: |
| $$-2$$ | $$4$$ | $$-2$$ |
| $$1$$ | $$-2$$ | $$1$$ |

Bằng kiểm tra trực tiếp, dễ thấy, bảng số trên thỏa mãn tất cả các điều kiện của đề bài.

Vậy, tất cả các số đã ghi ở mỗi ô vuông là các số được nêu trong bảng trên.

**Bình luận và Nhận xét.**

1. Bài đã ra là một bài toán giải hệ phương trình bậc nhất $$9$$ ẩn, $$10$$ phương trình, được phát biểu dựa trên một mô hình tổ hợp. Vì thế, bài đã ra có thể được xem như thêm một gợi ý cho việc chuyển đổi các bài toán giải hệ phương trình nói riêng, và các bài toán đại số nói chung, sang các dạng phát biểu bằng ngôn ngữ tổ hợp. Điều này giúp cho việc dạy và học toán trở nên sinh động, thú vị hơn.
2. Tính tới thời điểm phải hoàn thiện bản thảo, Tòa soạn vẫn chưa nhận được một lời giải nào từ bạn đọc.

*Nguyễn Khắc Minh*

---

**P336.** Cho tứ giác $$ABCD$$ cố định, có hai đường chéo $$AC$$ và $$BD$$ cắt nhau tại $$P$$. Đường trung trực của các đoạn thẳng $$AC$$ và $$BD$$ cắt nhau tại $$K$$. Một đường thẳng $$d$$ thay đổi, đi qua $$K$$, cắt đường tròn ngoại tiếp tam giác $$PAB$$ tại $$Q, R$$. Chứng minh rằng trực tâm của tam giác $$PQR$$ luôn nằm trên một đường tròn cố định, khi đường thẳng $$d$$ thay đổi.

**Lời giải** *(của tác giả bài toán)*.

Trong lời giải này, đường tròn đi qua ba điểm $$X, Y, Z$$ được kí hiệu bởi $$(XYZ)$$.

Ta nhắc lại (không chứng minh) kết quả rất quen thuộc dưới đây:

**Bổ đề.** Một đường thẳng đi qua trung điểm một đường chéo của hình thang, và song song với hai đáy, sẽ đi qua trung điểm của đường chéo còn lại.

![Hình minh họa lời giải bài P336](/public/pi/tap3-so12/figures/p336-tu-giac-abcd-pqrst.svg)

Gọi $$S$$ và $$T$$ tương ứng là điểm đối xứng với $$P$$ qua tâm đường tròn $$(PCD)$$ và qua tâm đường tròn $$(PAB)$$. Ta có:

$$\angle TAC = \angle TAP = 90^\circ = \angle PCS = \angle ACS, \quad (1)$$

$$\angle TBD = \angle TBP = 90^\circ = \angle PDS = \angle BDS; \quad (2)$$

suy ra, $$AT \parallel SC$$ và $$TB \parallel DS$$. Do đó, $$ATCS$$ là hình thang với hai đáy là $$AT$$ và $$SC$$; $$TBSD$$ là hình thang với hai đáy là $$TB$$ và $$SD$$.

Cũng từ (1) và (2) suy ra, đường trung trực của $$AC$$ song song với hai đáy của hình thang $$ATCS$$, và đường trung trực của $$BD$$ song song với hai đáy của hình thang $$TBSD$$. Vì thế, theo bổ đề nêu trên, đường trung trực của $$AC$$ và đường trung trực của $$BD$$ cùng đi qua trung điểm của $$ST$$; do đó, $$K$$ là trung điểm của $$ST$$.

Gọi $$L, H$$ tương ứng là giao điểm, khác $$P$$, của đường thẳng đi qua $$P$$, vuông góc với $$QR$$, và các đường tròn $$(PAB)$$, $$(PCD)$$. Ta có:

$$\angle TLH = \angle TLP = 90^\circ = \angle PHS = \angle LHS; \quad (3)$$

suy ra, $$TL \parallel HS$$. Do đó, $$TLSH$$ là hình thang, với hai đáy là $$TL$$ và $$HS$$.

Từ (3) và định nghĩa của $$H, L$$ suy ra, $$QR \parallel TL \parallel HS$$. Vì thế, do $$QR$$ đi qua trung điểm $$K$$ của đường chéo $$TS$$ của hình thang $$TLSH$$, nên theo bổ đề nêu trên, $$QR$$ đi qua trung điểm của $$LH$$. Do đó, $$L$$ và $$H$$ đối xứng với nhau qua $$QR$$. Mà $$L$$ nằm trên đường tròn ngoại tiếp tam giác $$PQR$$ (do $$Q, R$$ nằm trên đường tròn $$(PAB)$$, theo giả thiết). Ta lại có $$PH \perp QR$$, nên suy ra $$H$$ là trực tâm tam giác $$PQR$$. Mà $$H$$ nằm trên đường tròn $$(PCD)$$ cố định nên điều vừa chứng minh được cho ta điều phải chứng minh theo yêu cầu của bài ra.

**Bình luận và Nhận xét.**

1. Theo đánh giá của người chấm bài, bài đã ra là một bài toán khó, mặc dù những kiến thức cần dùng để giải bài rất cơ bản, đơn giản. Dường như, điều khó khăn nhất gặp phải, khi giải bài toán này, là vẽ hình; phải chăng, việc lựa chọn hình dạng của tứ giác $$ABCD$$, lựa chọn vị trí của đường thẳng $$d$$, sao cho các điểm, như $$L, P, Q, H$$, đủ "xa nhau", đã làm nản lòng các bạn? Vì thế mà tới thời điểm bản thảo lên khuôn, Tòa soạn vẫn chưa nhận được lời giải nào từ bạn đọc?
2. Gọi $$U, V$$ là giao điểm của đường thẳng $$d$$ và đường tròn ngoại tiếp tam giác $$PCD$$, bằng cách tương tự lời giải trên đây, ta cũng chứng minh được trực tâm tam giác $$PUV$$ luôn nằm trên một đường tròn cố định, khi $$d$$ thay đổi.

*Hạ Vũ Anh*

---

**P337.** Tìm tất cả các số tự nhiên $$n$$ sao cho $$3^n + n^2 + 3$$ là số chính phương.

**Lời giải** *(dựa theo các lời giải Tòa soạn nhận được)*.

Trước hết, ta có các Nhận xét đơn giản sau, mà việc chứng minh xin được dành cho bạn đọc.

- **Nhận xét 1.** Nếu $$a$$ là số chính phương lẻ thì $$a \equiv 1 \pmod{4}$$.
- **Nhận xét 2.** Với mọi số nguyên $$k \ge 3$$, luôn có $$3^k > 2k^2 + 1$$.

Giả sử $$n$$ là số tự nhiên thỏa mãn yêu cầu đề bài. Khi đó, tồn tại số nguyên dương $$a$$ sao cho $$a^2 = 3^n + n^2 + 3$$. Nhận thấy, nếu $$n$$ là số lẻ thì $$3^{n-1}, n^2, a^2$$ là các số chính phương lẻ; do đó, theo Nhận xét 1, ta có:

$$a^2 \equiv 3^{n-1} \equiv n^2 \equiv 1 \pmod{4};$$

suy ra

$$1 \equiv a^2 = 3^n + n^2 + 3 \equiv 3 \cdot 1 + 1 + 3 \equiv 3 \pmod{4},$$

là điều vô lý. Vì thế, $$n$$ phải là số chẵn.

Đặt $$n = 2k, k \in \mathbb{N}$$. Xét $$k \ge 3$$. Khi đó, theo Nhận xét 2, ta có:

$$3^k > 2k^2 + 1;$$

suy ra

$$a^2 = 3^{2k} + 4k^2 + 3 = 3^{2k} + 2(2k^2 + 1) + 1 < 3^{2k} + 2 \cdot 3^k + 1 = (3^k + 1)^2.$$

Do đó, $$a < 3^k + 1$$.

Mặt khác, hiển nhiên có:

$$a^2 = 3^{2k} + 4k^2 + 3 > 3^{2k};$$

suy ra, $$a > 3^k$$. Như thế, ta có:

$$3^k < a < 3^k + 1,$$

là điều vô lý, do $$a$$ là số nguyên.

Vì vậy, phải có $$k \in \{0; 1; 2\}$$; suy ra, $$n \in \{0; 2; 4\}$$.

Ngược lại, với $$n \in \{0; 2; 4\}$$, bằng cách kiểm tra trực tiếp, dễ thấy, cả ba giá trị $$n = 0, n = 2$$ và $$n = 4$$, đều thỏa mãn yêu cầu đề bài. Vì thế, chúng là tất cả các số tự nhiên $$n$$ cần tìm.

**Bình luận và Nhận xét.**

Cho tới thời điểm bản thảo lên trang, Tòa soạn chỉ nhận được hai lời giải, đều là các lời giải đúng từ các bạn *Lê Ngọc Tùng* (lớp 9A, trường THCS Nguyễn Trực, Thanh Oai, Hà Nội), và *Phạm Công Tài* (lớp 12 Toán 1, trường THPT chuyên Hà Tĩnh).

*Hà Duy Hưng*

---

**P338.** Cho các số thực $$x, y, z$$ khác $$1$$ thỏa mãn $$xyz = 1$$. Chứng minh rằng

$$\frac{x}{(x-1)^2} + \frac{5y}{(y-1)^2} + \frac{8z}{(z-1)^2} \ge -\frac{5}{2}.$$

Dấu bằng xảy ra khi nào?

**Lời giải** *(dựa theo lời giải của bạn Lê Ngọc Tùng, lớp 9A, trường THCS Nguyễn Trực, Thanh Oai, Hà Nội)*.

Viết lại bất đẳng thức cần chứng minh của đề bài dưới dạng tương đương:

$$\left(\frac{4x}{(x-1)^2} + 1\right) + 5\left(\frac{4y}{(y-1)^2} + 1\right) + 8\left(\frac{4z}{(z-1)^2} + 1\right) \ge 4$$

hay

$$\left(\frac{x+1}{x-1}\right)^2 + 5\left(\frac{y+1}{y-1}\right)^2 + 8\left(\frac{z+1}{z-1}\right)^2 \ge 4. \quad (1)$$

Đặt $$a = \frac{x+1}{x-1}$$, $$b = \frac{y+1}{y-1}$$, $$c = \frac{z+1}{z-1}$$. (2)

Khi đó, (1) được viết lại dưới dạng

$$a^2 + 5b^2 + 8c^2 \ge 4. \quad (3)$$

Từ (2), ta có $$x = \frac{a+1}{a-1}$$, $$y = \frac{b+1}{b-1}$$, $$z = \frac{c+1}{c-1}$$. Vì $$xyz = 1$$ nên

$$(a+1)(b+1)(c+1) = (a-1)(b-1)(c-1);$$

suy ra, $$ab + bc + ca = -1$$.

Do đó

$$(a^2 + 5b^2 + 8c^2) - 4 = a^2 + 5b^2 + 8c^2 + 4(ab + bc + ca) = (a + 2b + 2c)^2 + (b - 2c)^2 \ge 0.$$

Vì thế, (3) được chứng minh; và do đó, bất đẳng thức của đề bài được chứng minh.

Dấu bằng ở (3) xảy ra khi và chỉ khi

$$\begin{cases} ab + bc + ca = -1 \\ a + 2b + 2c = 0 \\ b - 2c = 0. \end{cases}$$

Giải hệ trên, ta được

$$(a, b, c) \in \left\{ \left(\frac{3}{2}, -\frac{1}{2}, -\frac{1}{4}\right); \left(-\frac{3}{2}, \frac{1}{2}, \frac{1}{4}\right) \right\}.$$

Suy ra, dấu bằng ở bất đẳng thức của đề bài xảy ra khi và chỉ khi

$$(x, y, z) \in \left\{ \left(\frac{1}{5}, -3, -\frac{5}{3}\right); \left(5, -\frac{1}{3}, -\frac{3}{5}\right) \right\}.$$

**Bình luận và Nhận xét.**

1. Bạn đọc có thể củng cố thêm hiểu biết về phương pháp chứng minh bất đẳng thức, đã được sử dụng trong lời giải trên, qua việc tìm hiểu lời giải của Câu a) Bài 2 Đề thi IMO 2008:

*Chứng minh rằng*

$$\frac{x^2}{(x-1)^2} + \frac{y^2}{(y-1)^2} + \frac{z^2}{(z-1)^2} \ge 1,$$

*với mọi số thực $$x, y, z$$ khác $$1$$, và thỏa mãn điều kiện $$xyz = 1$$.*

Ngoài ra, để tìm hiểu thêm về ý tưởng của phương pháp nói trên, bạn đọc có thể tham khảo bài viết *"Sử dụng đẳng thức để chứng minh bất đẳng thức"* của người chữa bài, đăng trên Tạp chí THTT, số 10 năm 2008.

2. Bài đã ra không phải là một bài toán khó. Nhưng tiếc rằng, ngoài lời giải của bạn *Lê Ngọc Tùng*, Tòa soạn không nhận được thêm một lời giải nào khác.

*Võ Quốc Bá Cẩn*

*Lời giải của các bài **P339** và **P340** sẽ được trình bày trong Tạp chí Pi tập 4 số 1 tháng 1 năm 2020.*

---

## LỜI GIẢI, ĐÁP ÁN

**Đố vui**

Bạn đọc có thể thấy rằng mỗi số xuất hiện trong hình đều tương ứng với số các "tấm kính" chữ nhật chồng lên trên điểm tương ứng của mặt phẳng. Do đó theo logic trên đây thì tại điểm được đánh dấu ?, ta sẽ điền số $$4$$.

**Ba anh em hai tính cách**

Trả lời: Nếu gặp ba anh em kia, ta sẽ hỏi họ câu sau đây: *"Anh là Kiên à?"*.
- Khâm sẽ trả lời "Không phải" vì trung thực;
- Kiên cũng trả lời "Không phải" vì chuyên nói dối;
- Khanh sẽ trả lời "Đúng" vì anh ta cũng chuyên nói dối.

Như vậy, anh chàng nào trả lời "Đúng" chính là Khanh. Chắc chắn là Lu-lu sẽ được về nhà các bạn nhỉ!

**Dãy truy hồi tuyến tính cấp một**

**Bài 3.2.1.** 1) Từ công thức (13) suy ra $$t = \frac{x_n - \pi n d_0}{\pi n (n - 1)}$$ với $$d_0 = 5\text{ cm}$$, $$x_n = 1025\text{ cm}$$, $$n = 60$$ ta được $$t = 0{,}007420235\text{ cm}$$. Trên thực tế, giấy hoặc lá nhôm thường rất mỏng và dễ nén lại, do đó khó lòng có thể *đo chính xác*, nhưng như ta thấy ở đây, ta có thể *tính chính xác* được độ dày của nó. Điều này thể hiện *thế mạnh* của toán học so với các khoa học thực nghiệm.

2) Đường kính trong của cuộn giấy là $$5{,}0\text{ cm}$$. Từ công thức (11) suy ra $$n = \frac{d_n - d_0}{2t} = 30$$. Vậy chiều dài của cuộn nhôm tính theo công thức (13) bằng $$490{,}3711973 \approx 490\text{ cm}$$.

**Bài 3.3.1.** Với lãi suất $$r = 0{,}5\%$$/tháng và hàng tháng rút ra $$d = -50$$ đôla, ta có: $$x_1 = (1 + r\%)x_0 + d = qx_0 + d, \dots, x_{n+1} = qx_n + d$$. Đây chính là dãy truy hồi (5). Áp dụng công thức (6) với $$r = 0{,}5\%, x_0 = 1000, d = -50$$ và $$n = 12$$ ta được $$x_{12} = 444{,}8996932 \approx 444{,}90$$ đôla.
