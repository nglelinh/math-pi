---
layout: pi_article
issue_slug: "tap5-so01-02"
volume: 5
issue: "1-2"
year: 2021
slug: "02-hoc-cach-gian-lan-hay-hoc-cach-phat-hien-gian-lan"
section: "Đường vào Toán học"
title: "Học cách gian lận hay học cách phát hiện gian lận?"
author: "Christiane Rousseau (Dịch: Nguyễn Hoàng Thạch)"
pages: "6–11"
lang: vi
permalink: /pi/tap5-so01-02/02-hoc-cach-gian-lan-hay-hoc-cach-phat-hien-gian-lan/
---

*Christiane Rousseau — Người dịch: Nguyễn Hoàng Thạch. Nguồn: Tạp chí Accromath, tập 5, 2010.*

Chúng ta hãy bắt đầu với một trò chơi. Mỗi lần thấy một con số, bạn hãy ghi lại chữ số có nghĩa đầu tiên của nó. Chẳng hạn, $$1$$ là chữ số dẫn đầu của $$1025$$ và $$0{,}0187$$, còn $$3$$ là chữ số có nghĩa đầu tiên của $$\pi$$. Số nào cũng được: giá các mặt hàng trong một cửa hàng, số điện thoại, dân số, khoảng cách, v.v.

Bạn hãy tính tần suất xuất hiện $$B(i)$$ của mỗi chữ số có nghĩa đầu tiên. Các tần suất bạn quan sát được sẽ xấp xỉ các giá trị trong Bảng 1.

Bảng tần suất này được gọi là **luật Benford**.

| Chữ số $$i$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ | $$6$$ | $$7$$ | $$8$$ | $$9$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Tần suất | $$0{,}30103$$ | $$0{,}17609$$ | $$0{,}12494$$ | $$0{,}09691$$ | $$0{,}07918$$ | $$0{,}06695$$ | $$0{,}05799$$ | $$0{,}05115$$ | $$0{,}04576$$ |
| $$B(i)$$ | $$\log_{10}\left(\frac{2}{1}\right)$$ | $$\log_{10}\left(\frac{3}{2}\right)$$ | $$\log_{10}\left(\frac{4}{3}\right)$$ | $$\log_{10}\left(\frac{5}{4}\right)$$ | $$\log_{10}\left(\frac{6}{5}\right)$$ | $$\log_{10}\left(\frac{7}{6}\right)$$ | $$\log_{10}\left(\frac{8}{7}\right)$$ | $$\log_{10}\left(\frac{9}{8}\right)$$ | $$\log_{10}\left(\frac{10}{9}\right)$$ |

*Bảng 1. Các tần suất của luật Benford.*

Chữ số $$1$$ xuất hiện ở vị trí đầu tiên khoảng $$30\%$$ số trường hợp, trong khi chữ số $$9$$ chỉ xuất hiện khoảng $$4{,}6\%$$! Cơ sở dữ liệu gồm $$215$$ triệu hằng số toán học do Simon Plouffe[^1] thu thập tuân theo luật Benford.

Bây giờ bạn hãy mở một phần mềm tính toán và tính các chữ số đầu tiên của $$n$$ số hạng đầu tiên của dãy Fibonacci ($$1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, \dots$$) với $$n$$ đủ lớn, rồi tính các tần suất xuất hiện của chúng. Bạn sẽ nhận được những tần suất tương tự. Và điều đó cũng đúng với $$n$$ lũy thừa đầu tiên của $$2$$!

![Hình 1: Phân bố các nước theo chữ số đầu tiên](/public/pi/tap5-so01-02/figures/benford-countries-chart.svg)

*Hình 1: Phân bố các nước theo chữ số đầu tiên. Ba cột bên trái lần lượt thể hiện diện tích theo km vuông, diện tích theo dặm vuông, dân số. Cột bên phải là tỉ lệ lý thuyết (xem Bảng 1).*

Hãy thử với chiều dài của các con sông trên thế giới. Những chữ số đầu tiên trong số đo chiều dài của chúng cũng tuân theo luật Benford! Tới đây, hẳn các bạn muốn ngắt lời tôi và đặt nghi vấn: *Chiều dài được đo theo đơn vị nào?* Thực ra điều đó không quan trọng! Nếu chiều dài theo ki-lô-mét tuân theo luật Benford, thì chiều dài theo dặm cũng tuân theo luật Benford. Thậm chí chiều dài theo hải lý cũng vậy. Một phép đổi đơn vị là một trường hợp đặc biệt của phép đổi thang đo, mà ta sẽ thảo luận ở bên dưới.

Trong Hình 1 là phân bố các nước theo chữ số đầu tiên của diện tích và dân số (do Anik Trahan thực hiện).

Các con số trong báo cáo tài chính của các công ty thường tuân theo luật Benford, và điều đó không phụ thuộc vào đơn vị tiền tệ. Vì thế, những kẻ gian lận làm giả báo cáo tài chính dễ bị phát hiện nếu không biết quy luật này.

**Vẫn nên hoài nghi một chút.** Chữ số có nghĩa đầu tiên là một khái niệm mang tính chủ quan, theo nghĩa nó phụ thuộc vào hệ cơ số được dùng. Theo luật Benford, tần suất của chữ số $$i$$ ở vị trí đầu tiên là

$$B(i) = \log_{10}\left(\frac{i+1}{i}\right).$$

tức là lô-ga-rít cơ số $$10$$ của $$\frac{i+1}{i}$$.

Trong cơ số $$b$$, chữ số có nghĩa đầu tiên có thể là $$1, 2, \dots, b - 1$$. Luật Benford trong cơ số $$b$$ gán cho chữ số $$i$$ tần suất xuất hiện ở vị trí đầu tiên là

$$B_b(i) = \log_b\left(\frac{i+1}{i}\right).$$

Dãy Fibonacci trong một hệ cơ số khác $$10$$ vẫn tuân theo luật Benford trong hệ cơ số mới!

## Vì sao lại như vậy?

Luật Benford là một luật phân phối xác suất. Các luật phân phối xác suất thường xuất hiện dưới dạng kết quả của một quá trình mô hình hóa. Nếu ta muốn mô hình hóa một phân phối xác suất của chữ số đầu tiên sao cho nó bất biến đối với phép đổi thang đo (chẳng hạn đổi đơn vị), ta nhất định sẽ gặp luật Benford.

Trước tiên, chúng ta cần kiểm tra rằng *luật Benford là bất biến đối với phép đổi thang đo*.

Gọi $$B(i)$$ là tần suất của chữ số $$i$$ ở vị trí có nghĩa đầu tiên. Nếu gấp đôi một số có chữ số $$1$$ đầu tiên, chúng ta sẽ thu được một số có chữ số đầu tiên là $$2$$ hoặc $$3$$; ngược lại, mọi số có chữ số đầu tiên là $$2$$ hoặc $$3$$ đều bằng hai lần một số có chữ số đầu tiên là $$1$$. Do đó $$B(1) = B(2) + B(3)$$. Chúng ta có thể kiểm tra:

$$B(2) + B(3) = \log_{10}\frac{3}{2} + \log_{10}\frac{4}{3} = \log_{10}\left(\frac{3}{2} \times \frac{4}{3}\right) = \log_{10} 2 = B(1).$$

Tương tự, bạn đọc có thể kiểm tra rằng bằng cách nhân với $$3$$, ta có $$B(1) = B(3) + B(4) + B(5)$$. Và cứ tiếp tục như vậy.

Có thể thấy là cách này có hạn chế, chẳng hạn nếu muốn chuyển từ ki-lô-mét sang dặm, ta cần phải chia cho $$1{,}6$$! Để xử lý những trường hợp như vậy, chúng ta cần mở rộng khái niệm chữ số có nghĩa đầu tiên. Ta nói về khái niệm *phần định trị* của một số.

**Định nghĩa.** *Phần định trị của một số thực dương $$x$$ là số thực $$y \in [1, 10)$$ sao cho $$x = 10^r y$$ với một số nguyên $$r$$ nào đó. Ta ký hiệu phần định trị của $$x$$ là $$m(x)$$.*

Thí dụ, $$\pi$$ là phần định trị của chính nó, với $$r = 0$$; phần định trị của $$12345$$ là $$1{,}2345$$, với $$r = 4$$; phần định trị của $$1/2$$ là $$5$$, với $$r = -1$$.

Tần suất của chữ số $$i$$ ở vị trí đầu tiên của một số $$x$$, tức là giá trị $$B(i)$$ trong luật Benford, chính là xác suất để chữ số đầu tiên là $$i$$. Xác suất này chính bằng xác suất để phần định trị của $$x$$ nằm trong khoảng $$[i, i+1)$$:

$$B(i) = \mathbf{P}\big(m(x) \in [i, i+1)\big).$$

Luật Benford tổng quát, hay luật định trị, khẳng định rằng:

$$\mathbf{P}\big(m(x) < d\big) = \log_{10} d, \text{ với mọi } d \in [1, 10).$$

Chúng ta kiểm tra một số trường hợp đặc biệt để thấy rằng luật này chính là một mở rộng của luật Benford. Trước hết, $$\mathbf{P}\big(m(x) \in [1, 10)\big) = \log_{10} 10 = 1$$. Và:

$$\mathbf{P}\big(m(x) \in [i, i+1)\big) = \log_{10}(i+1) - \log_{10} i = \log_{10}\frac{i+1}{i} = B(i).$$

Một cách tổng quát:

$$\mathbf{P}\big(m(x) \in [a, b)\big) = \log_{10}\frac{b}{a}.$$

Như vậy, luật Benford tổng quát, hay luật định trị, bất biến đối với phép đổi thang đo, nghĩa là nếu phần định trị của một số thực dương $$x$$ tuân theo luật Benford, thì phần định trị của số $$z = cx$$ cũng thế.

Hơn nữa, luật Benford là luật xác suất duy nhất trên khoảng $$[1, 10)$$ thỏa mãn tính bất biến này! Chứng minh của tính chất này được trình bày ở phụ lục **B**.

Còn bây giờ, chúng ta hãy cùng giải thích vì sao luật Benford xuất hiện trong trò chơi ở đầu bài viết, cũng như trong các con số của báo cáo tài chính. Không phải tập hợp số nào cũng tuân theo luật Benford. Chẳng hạn các số được sinh bởi một hàm ngẫu nhiên trong máy tính, vì chúng ta muốn các chữ số đầu tiên có tần suất đều nhau. Hoặc nếu chúng ta giới hạn trong một tập hợp rất cụ thể, chẳng hạn giá một lít sữa trong các cửa hàng khác nhau, thì có khi chỉ có một hoặc hai chữ số đầu tiên xuất hiện. Đó là vì tập hợp giá một lít sữa trong các cửa hàng khác nhau có một *thang đo* cụ thể. Nếu nhân những giá sữa này với một hằng số, chẳng hạn bằng cách đổi đơn vị tiền tệ, ta đổi sang thang đo khác. Nhưng nếu bạn chơi trò chơi của chúng ta với tất cả các con số bắt gặp, bạn đã trộn lẫn các con số thuộc các tập hợp có nhiều thang đo khác nhau thành một tập hợp [như thể] *không có thang đo*. Thực vậy, nếu nhân tất cả các số này với một hằng số, bạn thay đổi các thang đo khác nhau, nhưng tập hợp mới vẫn có nhiều thang đo khác nhau và có thể được coi là không có thang đo.

Nhưng liệu có thể kết luận là có gian lận nếu các con số trong báo cáo tài chính của một công ty không tuân theo luật Benford? Không nhất thiết: các con số đó có thể có một thang đo đặc biệt vì một lý do nào đó. Tuy nhiên, với những thanh tra không có điều kiện tìm hiểu sâu tất cả các báo cáo tài chính, phép thử sử dụng luật Benford cho phép phân loại chúng và chỉ cần tập trung vào một số trường hợp có nhiều khả năng xảy ra gian lận hơn.

## Bất biến đối với phép đổi hệ cơ số

**Bất biến đối với phép đổi hệ cơ số thì tinh tế hơn nhiều.** Thực vậy, khi viết $$x = m(x)10^r$$ và muốn đổi từ cơ số $$10$$ sang cơ số $$b$$, ta không chỉ cần biến đổi phần định trị $$m(x)$$, mà còn cần chuyển cả phần $$10^r$$ sang hệ cơ số mới. Chúng ta sẽ không nói về cách xây dựng một luật phân phối xác suất bất biến đối với phép đổi hệ cơ số, thay vào đó ta sẽ giải thích vì sao dãy Fibonacci và dãy các lũy thừa của $$2$$ tuân theo luật Benford trong mọi hệ cơ số.

### Dãy Fibonacci

Đối với dãy Fibonacci, điều này đến từ công thức số hạng tổng quát:

$$F_n = \frac{1}{\sqrt{5}}\left(\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right).$$

Với $$n$$ đủ lớn, ta có $$F_n \sim c\alpha^n$$, với $$\alpha = (1+\sqrt{5})/2$$ và $$c = 1/\sqrt{5}$$.

Như vậy, với hầu hết $$n$$, chữ số đầu tiên của $$F_n$$ là chữ số đầu tiên của $$c\alpha^n$$. Vì luật Benford bất biến đối với phép đổi thang đo, dãy $$(c\alpha^n)$$ tuân theo luật Benford nếu và chỉ nếu dãy $$(\alpha^n)$$ cũng tuân theo luật Benford.

Để phân tích dãy $$(\alpha^n)$$ và dãy định trị tương ứng, biểu diễn bởi một biến ngẫu nhiên $$Y$$, chúng ta xét biến ngẫu nhiên $$Z = \log_{10} Y$$. Vì $$x = 10^r m(x) = 10^r y$$, ta có

$$v := \log_{10} x = r + \log_{10} y = r + z.$$

Thế mà $$r$$ nguyên và $$z \in [0, 1)$$, nên tính phần định trị của $$x$$ tương đương với tính phần lẻ của $$v$$, tức là tính toán modulo $$1$$. Với $$x_n = \alpha^n$$, ta có:

$$v_n = n \log_{10} \alpha.$$

Suy ra $$z_n = n z_1 \bmod 1$$, ở đó $$(z_n)$$ là dãy các phần lẻ của các số $$v_n$$. Chúng ta cần chỉ ra rằng dãy $$(z_n)$$ được phân bố đều trong khoảng $$[0, 1)$$ (xem phụ lục **C**). Xét biểu diễn hình học của các số $$n z_1 \bmod 1$$ như trong Hình 2: $$z_1$$ là một điểm trên đường tròn, tương ứng với một cung tròn; $$z_n$$ là ảnh của $$z_1$$ qua một phép quay $$n z_1$$ vòng. Các điểm này được phân bố đều trên đường tròn nếu và chỉ nếu $$z_1 = \log_{10} \alpha$$ là một số vô tỷ.

![Hình 2: Biểu diễn dãy (z_n) trên đường tròn](/public/pi/tap5-so01-02/figures/benford-circle-zn.svg)

*Hình 2: Biểu diễn dãy $$(z_n)$$ trên đường tròn.*

Nếu muốn xét hệ cơ số $$b$$ thay vì hệ cơ số $$10$$, ta chỉ cần thay $$10$$ bởi $$b$$ trong các tính toán trên đây, và rút ra: **dãy $$(\alpha^n)$$ tuân theo luật Benford trong hệ cơ số $$b$$ nếu và chỉ nếu $$\log_b \alpha$$ là vô tỷ.**

Để chỉ ra rằng dãy Fibonacci tuân theo luật Benford trong mọi hệ cơ số, ta chỉ cần chứng minh rằng $$\log_b\big((1+\sqrt{5})/2\big)$$ là một số vô tỷ với mọi số nguyên $$b > 1$$. Giả sử điều ngược lại, tức là

$$\log_b \frac{1+\sqrt{5}}{2} = \frac{p}{q}.$$

Áp dụng hàm mũ cơ số $$b$$ vào hai vế, ta thu được

$$\frac{1+\sqrt{5}}{2} = b^{\frac{p}{q}},$$

hay

$$(1+\sqrt{5})^q = 2^q b^p.$$

Điều này không thể xảy ra, vì vế trái là vô tỷ trong khi vế phải là hữu tỷ.

Tương tự, dãy $$(2^n)$$ tuân theo luật Benford trong mọi hệ cơ số $$b$$ với $$b$$ không phải là một lũy thừa của $$2$$. Chứng minh chi tiết được dành cho bạn đọc.

### Luật của chữ số thứ hai

Chúng ta đã giải thích luật Benford cho tần suất của chữ số đầu tiên, cũng như phiên bản tổng quát của nó là luật định trị. Luật thứ hai có vẻ quá khó, và bạn hài lòng với luật đầu tiên? Hãy coi chừng: nếu bạn định gian lận và bắt chước luật Benford, bạn có thể bị phát giác bởi chữ số thứ hai! Luật của chữ số đó là gì? Liệu nó có cùng quy luật với chữ số đầu tiên? Hay là nó được phân bố đều?

Thực ra cả hai câu trả lời đều là không phải. Nhưng luật định trị cho phép chúng ta tính các tần suất của chữ số thứ hai, như trong Bảng 2.

| Chữ số thứ hai | $$0$$ | $$1$$ | $$2$$ | $$3$$ | $$4$$ | $$5$$ | $$6$$ | $$7$$ | $$8$$ | $$9$$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Tần suất | $$0{,}11968$$ | $$0{,}11389$$ | $$0{,}10882$$ | $$0{,}10433$$ | $$0{,}10031$$ | $$0{,}09668$$ | $$0{,}09337$$ | $$0{,}09035$$ | $$0{,}08757$$ | $$0{,}08500$$ |

*Bảng 2: Các tần suất của chữ số thứ hai.*

Cần chú ý rằng chữ số thứ hai có thể bằng $$0$$! Việc tính ra những tần suất này khá đơn giản, dù hơi dài.

Chữ số thứ hai bằng $$2$$ có nghĩa là gì? Điều đó có nghĩa phần định trị nằm trong hợp của chín khoảng sau:

$$I = [1{,}2; 1{,}3) \cup [2{,}2; 2{,}3) \cup \dots \cup [9{,}2; 9{,}3).$$

Xác suất để $$Y$$ nằm trong khoảng $$I$$ được cho bởi:

$$\sum_{i=1}^9 \big(F(i, 3) - F(i, 2)\big) = \sum_{i=1}^9 \log_{10}\left(\frac{i + \frac{3}{10}}{i + \frac{2}{10}}\right) = \sum_{i=1}^9 \log_{10}\left(1 + \frac{1}{10i + 2}\right).$$

Giờ thì bạn đã hiểu và có thể tính tần suất của chữ số thứ ba, thứ tư, v.v., tất nhiên là với sự trợ giúp của máy tính, vì số trường hợp là rất nhiều!

## Phụ lục

### A. Một chút lịch sử

Người đầu tiên phát hiện luật Benford là nhà thiên văn học Simon Newcomb ($$1835 - 1909$$). Ông để ý thấy trong thư viện, những cuốn bảng lô-ga-rít tương ứng với những số có chữ số có nghĩa đầu tiên nhỏ thì cũ sờn hơn so với những cuốn tương ứng với chữ số có nghĩa đầu tiên lớn. Ông công bố định luật của mình vào năm $$1881$$. Luật này đã bị lãng quên và chỉ được khám phá lại một cách độc lập vào khoảng năm $$1938$$, bởi nhà vật lý và kỹ sư người Mỹ Frank Benford ($$1883 - 1948$$). Ông này đã lập danh mục cho hàng chục nghìn dữ liệu đủ mọi nguồn gốc.

*Simon Newcomb (1835 – 1909) là một nhà thiên văn và nhà toán học người Canada. Ông là người đầu tiên phát hiện ra định luật sau này mang tên ... Benford!*

*Frank Benford (1883 – 1948) là một kỹ sư điện và là một nhà vật lý người Mỹ. Ông là người đã phát hiện lại quy luật thống kê về các chữ số đầu tiên, sau này được đặt theo tên của ông, luật Benford.*

### B. Luật xác suất bất biến đối với phép đổi thang đo

Chúng ta hãy cùng xây dựng một luật xác suất trên phần định trị $$y = m(x)$$, sao cho nó có tính chất bất biến đối với phép đổi thang đo. Gọi $$Y$$ là biến ngẫu nhiên biểu diễn phần định trị, và đặt $$F(y) = \mathbf{P}(Y < y)$$.

Đặt $$Z = m(cY)$$, với $$c$$ là một hằng số dương. Theo giả thiết, $$Z$$ có cùng phân phối với $$Y$$, do đó với $$z \in [1, 10)$$, $$\mathbf{P}(Z < z) = F(z)$$.

Lấy $$y \in [1, 10)$$ và $$c \in [1, 10)$$ sao cho $$cy < 10$$. Khi đó:

$$\begin{aligned}
\mathbf{P}(Y < y) &= \mathbf{P}(1 \le Y < y) \\
&= \mathbf{P}(c \le cY < cy) \\
&= \mathbf{P}(c \le Z < cy) \\
&= F(cy) - F(c).
\end{aligned}$$

Như vậy $$F(y) = F(cy) - F(c)$$. Thay $$c = 1 + \varepsilon$$ và biến đổi một chút, và chú ý $$F(1) = 0$$, ta được:

$$\frac{F\big(y(1+\varepsilon)\big) - F(y)}{y\varepsilon} = \frac{F(1+\varepsilon) - F(1)}{y\varepsilon}.$$

Cho $$\varepsilon \to 0$$ ta thu được phương trình vi phân

$$F'(y) = \frac{F'(1)}{y},$$

với điều kiện ban đầu $$F(1) = 0$$. Từ đó $$F(y) = F'(1) \ln y$$.

Mặt khác, $$F(10) = 1$$ nên $$F'(1) = 1/\ln 10$$, và $$F(y) = \log_{10} y$$. Vậy $$Y$$ tuân theo luật Benford!

### C. Điều kiện để dãy $$(a^n)$$ tuân theo luật Benford

Để chứng minh dãy Fibonacci tuân theo luật Benford, chúng ta cần đến kết quả sau: *Cho $$Y$$ là một biến ngẫu nhiên trên khoảng $$[1, 10)$$. Khi đó $$Y$$ tuân theo luật Benford nếu và chỉ nếu biến ngẫu nhiên $$Z = \log_{10} Y$$ tuân theo phân phối đều trên khoảng $$[0, 1)$$.*

*Chứng minh:* Đặt $$G(z) = \mathbf{P}(0 \le Z < z)$$ và $$F(y) = \mathbf{P}(1 \le Y < y)$$. Ta có:

$$\begin{aligned}
G(z) &= \mathbf{P}(0 \le Z < z) \\
&= \mathbf{P}(0 \le \log_{10} Y < z) \\
&= \mathbf{P}(1 \le Y < 10^z) \\
&= F(10^z).
\end{aligned}$$

Từ đó $$G(z) = z$$ (tức là $$Z$$ có phân bố đều trên khoảng $$[0, 1)$$) nếu và chỉ nếu $$F(10^z) = z$$, hay $$F(y) = \log_{10} y$$ (nói cách khác, $$Y$$ tuân theo luật Benford).

### D. Đóng góp của Theodore Hill, năm 1995

Trong một loạt bài báo về luật Benford, Theodore Hill đã chứng minh rằng:

- Luật Benford là luật duy nhất trên phần định trị thỏa mãn tính bất biến đối với phép đổi thang đo;
- Nếu ta xây dựng một phân phối xác suất bất biến đối với phép đổi hệ cơ số, ta nhận được luật Benford;
- Nếu ta trộn các số được lấy từ nhiều phân phối khác nhau, thì dưới những giả thiết thích hợp, tập hợp các số này có tính chất như một phân phối không có thang đo, và do đó tuân theo luật Benford. Kết quả này là một dạng định lý giới hạn trung tâm.

[^1]: Nhà toán học người Canada — chú thích của Pi.
