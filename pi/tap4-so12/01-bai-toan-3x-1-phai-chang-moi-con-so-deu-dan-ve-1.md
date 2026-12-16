---
layout: pi_article
issue_slug: "tap4-so12"
volume: 4
issue: 12
year: 2020
slug: "bai-toan-3x-1-phai-chang-moi-con-so-deu-dan-ve-1"
section: "Đường vào Toán học"
title: "Bài toán 3X+1: phải chăng mọi con số đều dẫn về 1?"
author: "Nguyễn Chu Gia Vượng (Viện Toán học Việt Nam)"
pages: "2-7"
lang: vi
permalink: /pi/tap4-so12/bai-toan-3x-1-phai-chang-moi-con-so-deu-dan-ve-1/
---

## Giới thiệu bài toán

Xét thuật toán đơn giản sau đây. Bắt đầu với một số nguyên dương nào đó. Nếu nó là một số lẻ, ta nhân nó với $$3$$ rồi cộng thêm $$1$$; còn nếu nó là một số chẵn, ta chia nó cho $$2$$. Với số nguyên dương nhận được, ta lại tiến hành như trên. Và cứ tiếp tục như vậy. Sau đây là một số ví dụ:

- $$1 \to 4 \to 2 \to 1 \to 4 \to 2 \to 1 \to \cdots$$;
- $$2 \to 1 \to 4 \to 2 \to 1 \to \cdots$$;
- $$3 \to 10 \to 5 \to 16 \to 8 \to 4 \to 2 \to 1 \to 4 \to 2 \to 1 \to \cdots$$;
- $$11 \to 34 \to 17 \to 52 \to 26 \to 13 \to 40 \to 20 \to 10 \to 5 \to 16 \to 8 \to 4 \to 2 \to 1 \to \cdots$$;
- $$19 \to 58 \to 29 \to 88 \to 44 \to 22 \to 11 \to 34 \to 17 \to 52 \to 26 \to 13 \to 40 \to 20 \to 10 \to 5 \to 16 \to 8 \to 4 \to 2 \to 1 \to \cdots$$;
- $$336 \to 168 \to 84 \to 42 \to 21 \to 64 \to 32 \to 16 \to 8 \to 4 \to 2 \to 1 \to \cdots$$;

Bạn đọc chắc hẳn phát hiện ra điểm tương đồng trong các dãy số ở trên chứ: tất cả các dãy số đều dẫn tới số $$1$$! Điều đó gợi ý dự đoán sau đây, được biết đến dưới tên gọi *Giả thuyết $$3x + 1$$*, hay *Bài toán $$3x + 1$$*:

> **Giả thuyết $$3x + 1$$.** *Cho dù bắt đầu với số nguyên dương nào đi chăng nữa, sớm hay muộn, ta sẽ thu được số $$1$$.*

Mặc dù được phát biểu đơn giản như vậy, ngay cả các học sinh tiểu học cũng có thể hiểu được, giả thuyết này, còn được biết đến dưới nhiều tên gọi khác nhau như *Bài toán $$3x + 1$$*, *Giả thuyết Collatz*, *Bài toán Syracuse*, *Bài toán Kakutani*, *Thuật toán Hasse*, *Bài toán Ulam*, là một bài toán mở, và dường như rất khó để giải quyết.

Vào năm 1983, nhà toán học Paul Erdős, khi đề cập đến giả thuyết này, nhận định: *Toán học chưa đủ chín muồi đối với những câu hỏi như thế này.* Và sau đó gần 30 năm, Lagarias, một chuyên gia về bài toán này, vẫn cho rằng: *Đây là một vấn đề vô cùng khó, hoàn toàn vượt ngoài tầm với của Toán học hiện nay.*

Nguồn gốc chính xác của Bài toán $$3x + 1$$ là không thực sự rõ ràng, mặc dầu người ta vẫn thường công nhận nhà toán học ứng dụng người Đức Lothar Collatz (1910–1990) là người đầu tiên đưa ra nó. Tuy nhiên, có một điều kỳ lạ là trong số hơn 150 bài báo khoa học mà Collatz đã viết, không có một công trình nào về bài toán này. Theo Collatz, trong những năm tháng sinh viên của mình (1928–1933), dưới ảnh hưởng từ những bài giảng của các nhà toán học Edmund Landau, Oscar Perron, Issai Schur và một số người khác, ông quan tâm đến những vấn đề trong lĩnh vực các hàm số học và lý thuyết đồ thị. Đặc biệt, ý tưởng của ông là mô tả các hàm số học thông qua các đồ thị có hướng và quan tâm đến các câu hỏi về cấu trúc của các đồ thị xây dựng được. Theo nhà toán học Lagarias, một chuyên gia có tiếng về bài toán này, công bố toán học đầu tiên về Bài toán $$3x + 1$$ là một bài giảng của nhà toán học H.S.M. Coxeter vào năm 1971. Tuy nhiên, theo lời của Collatz, ông đã đề cập đến bài toán này tại các cuộc thảo luận tại các hội nghị và các báo cáo khoa học của mình. Cho dù có đôi chút hoài nghi về thời điểm xuất hiện và nguồn gốc chính xác của bài toán, nhưng có một điều chắc chắn là bài toán này đã được cộng đồng toán học biết đến vào những năm 1950.

Cũng vẫn theo lời kể của Collatz, nhân một lần tới Hamburg vào năm 1952, ông đã giải thích bài toán này với nhà toán học nổi tiếng Helmut Hasse. Bài toán đã thu hút sự quan tâm của Hasse và rồi chính Hasse phổ biến rộng rãi nó tới nhiều nhà toán học khác, điều này lý giải tên gọi *Thuật toán Hasse* của Bài toán $$3x + 1$$. Đối với tên gọi khác là *Bài toán Syracuse*, nó có nguồn gốc từ một lần viếng thăm Đại học Syracuse của Hasse vào những năm 1950. Vào khoảng những năm 1960, đến lượt nhà toán học S. Kakutani quan tâm đến bài toán này và lan truyền nó tới nhiều nhà toán học khác trong các cuộc gặp gỡ và nó nhanh chóng trở nên phổ biến. Theo lời kể của Kakutani, *Trong khoảng một tháng, mọi người ở Đại học Yale đều suy nghĩ về bài toán này nhưng không thu được kết quả gì. Hiện tượng tương tự cũng xảy ra khi tôi giới thiệu nó ở Đại học Chicago. Người ta nói đùa rằng bài toán này là một phần của một âm mưu muốn làm chậm sự phát triển của nghiên cứu toán học tại Mỹ!* Trong hành trình này, bài toán có thêm một cái tên mới là *Bài toán Kakutani*. Ngoài ra, có thể kể đến nhà toán học Stanislaw Ulam, người đã đưa bài toán này tới Los Alamos và nhiều nơi khác, dẫn tới tên gọi *Bài toán Ulam*.

## Một vài phát biểu khác của Bài toán $$3x + 1$$ và thử nghiệm số

Dưới ngôn ngữ toán học, Bài toán $$3x + 1$$ có thể được phát biểu như sau. Xét hàm số Collatz $$C(n)$$ xác định như sau:

$$C(n) = \begin{cases} 3n + 1 & \text{nếu } n \text{ lẻ}, \\ \dfrac{n}{2} & \text{nếu } n \text{ chẵn}. \end{cases}$$

Bây giờ, với mỗi số nguyên $$n$$, xét dãy số $$(a_i)$$ xác định bởi: $$a_0 = n$$ và với mọi $$i \ge 1$$,

$$a_i = C(a_{i-1}).$$

Như vậy, bắt đầu bằng số nguyên dương $$n$$, số hạng $$a_i$$ chính là số nhận được bằng cách áp dụng $$i$$ lần liên tiếp hàm số Collatz lên $$n$$.

Bài toán $$3x + 1$$ khẳng định rằng: *Với mọi số nguyên dương $$n$$, dãy $$(a_i)$$ xác định như trên luôn chứa một số hạng bằng $$1$$.*

Chỉ số $$i$$ nhỏ nhất sao cho $$a_i = 1$$ được gọi là *thời gian kết thúc toàn bộ* của $$n$$. Như vậy, kết luận của Bài toán $$3x + 1$$ tương đương với: *Mọi số nguyên dương $$n$$ đều có một thời gian kết thúc toàn bộ xác định.* Chẳng hạn, các ví dụ trên đây cho thấy, thời gian kết thúc toàn bộ của $$2, 3, 11, 19, 336$$ lần lượt là $$1, 7, 14, 11, 20$$.

Bạn đọc có thể tính toán bằng tay hoặc sử dụng máy tính để tính thời gian kết thúc toàn bộ của một vài số nguyên dương ưa thích của mình, và đưa ra ý kiến của riêng mình về tính đúng đắn của giả thuyết này. Với các tính toán đã thực hiện, người ta đã kiểm tra được thời gian kết thúc toàn bộ của các số nguyên dương đầu tiên $$n = 1, 2, 3, \dots$$ được cho bởi dãy số sau đây:

$$0, 1, 7, 2, 5, 8, 16, 3, 19, 6, 14, 9, 9, 17, 17, 4,$$
$$12, 20, 20, 7, 7, 15, 15, 10, 23, 10, 111, 18,$$
$$18, 18, 106, 5, 26, 13, 13, 21, 21, 21, 34,$$
$$8, 109, 8, 29, 16, 16, 16, 104, 11, 24, 24, \dots$$

![Các số từ 1 đến 9999 và thời gian kết thúc toàn bộ của chúng](/public/pi/tap4-so12/figures/fig01-collatz-scatter.svg)

*Hình 2: Các số từ 1 đến 9999 và thời gian kết thúc toàn bộ của chúng (nguồn: wikipedia).*

Đặc biệt, cho đến thời điểm hiện tại (năm 2020), với sự hỗ trợ của các phần mềm máy tính, người ta đã kiểm tra được rằng tất cả các số nguyên dương $$n \le 2^{68}$$ ($$\simeq 2{,}95 \times 10^{20}$$) đều có thời gian kết thúc toàn bộ. Nói cách khác, giả thuyết $$3x + 1$$ đúng cho mọi số nguyên dương $$n \le 2^{68}$$. Các tính toán này, cho dù không đem lại câu trả lời cho giả thuyết $$3x + 1$$ nhưng càng củng cố niềm tin của đa số các nhà toán học về tính đúng đắn của giả thuyết. Có một điều chắc chắn là, nếu giả thuyết $$3x + 1$$ là sai thì một phản ví dụ cho nó không thể đến từ các tính toán chỉ sử dụng giấy và bút được!

Các biểu đồ trong Hình 2 và Hình 3 cho chúng ta một hình dung về sự biến thiên của thời gian kết thúc toàn bộ đối với giá trị ban đầu và thống kê về thời gian kết thúc toàn bộ.

![Thống kê về thời gian kết thúc toàn bộ](/public/pi/tap4-so12/figures/fig02-collatz-hist.svg)

*Hình 3: Thống kê về thời gian kết thúc toàn bộ của 100 triệu số nguyên dương đầu tiên, trong đó hoành độ chỉ thời gian kết thúc toàn bộ và tung độ chỉ số các số có thời gian kết thúc toàn bộ tương ứng (nguồn: wikipedia).*

Có thể nhận thấy rằng, thời gian kết thúc toàn bộ của một số nguyên dương $$n$$ biến thiên một cách khá hỗn loạn. Sau đây là các dãy các số nguyên dương $$n$$ mà thời gian kết thúc toàn bộ của nó lớn hơn thời gian kết thúc toàn bộ của mọi số nhỏ hơn nó:

$$1, 2, 3, 6, 7, 9, 18, 25, 27, 54, 73, 97, 129,$$
$$171, 231, 313, 327, 649, 703, 871, 1161,$$
$$2223, 2463, 2919, 3711, 6171, \dots$$

Chẳng hạn, thời gian kết thúc toàn bộ của $$6$$ là $$8$$, lớn hơn các số $$0, 1, 7, 2, 5$$, là thời gian kết thúc toàn bộ tương ứng của các số $$1, 2, 3, 4, 5$$.

Ta cũng có thể mô tả lại ánh xạ Collatz thông qua ngôn ngữ đồ thị, giống như ý tưởng ban đầu của Collatz, như sau. Xét đồ thị có hướng với tập hợp các đỉnh là các số nguyên dương. Có một cạnh của đồ thị đi từ đỉnh $$a$$ tới đỉnh $$b$$ nếu $$b = C(a)$$.

![Một phần của đồ thị Collatz](/public/pi/tap4-so12/figures/fig03-collatz-graph.svg)

*Hình 4: Một phần của đồ thị Collatz.*

Giả thuyết Collatz có thể được phát biểu lại dưới dạng như sau: Mọi đỉnh của đồ thị đều có một đường đi, dọc theo các mũi tên, tới $$1$$. Nói một cách khác đồ thị Collatz có dạng một *cây*, với gốc được đánh số bởi $$1$$. Thậm chí, không khó để chỉ ra rằng, Giả thuyết Collatz tương đương với: *Đồ thị Collatz là một đồ thị liên thông yếu.* Ở đây, ta nói một đồ thị có hướng là liên thông yếu nếu đồ thị vô hướng tương ứng (bỏ định hướng của các cạnh) là liên thông, nghĩa là từ một đỉnh bất kỳ có thể đi được đến một đỉnh bất kỳ khác bằng cách sử dụng các cạnh của đồ thị, trong đó cho phép đi ngược chiều các mũi tên.

Hình vẽ đẹp đẽ trong Hình 5 mô tả phần của đồ thị Collatz bao gồm tất cả các đỉnh có thể đi tới $$1$$ sau không quá $$20$$ bước.

![Các số có thể tới 1 sau không quá 20 bước](/public/pi/tap4-so12/figures/fig04-collatz-radial.svg)

*Hình 5: Các số có thể tới 1 sau không quá 20 bước (nguồn: wikipedia).*

## Một số kết quả về Giả thuyết $$3x + 1$$

Để có thể phát biểu một cách dễ dàng hơn một số kết quả đáng lưu ý về Giả thuyết $$3x + 1$$, ta đưa vào một biến thể khác của hàm số Collatz. Với mỗi số nguyên dương $$n$$, đặt

$$T(n) = \begin{cases} \dfrac{3n + 1}{2} & \text{nếu } n \text{ lẻ}, \\ \dfrac{n}{2} & \text{nếu } n \text{ chẵn}. \end{cases}$$

Lưu ý rằng, định nghĩa của $$T$$ khác biệt so với hàm số Collatz ở hệ số $$\frac{1}{2}$$ khi $$n$$ là số nguyên dương lẻ. Dễ thấy $$T(n)$$ vẫn là một số nguyên dương với mọi $$n$$ và Giả thuyết $$3x + 1$$ tương đương với kết luận: *Với mọi số nguyên dương $$n$$, bằng cách áp dụng liên tiếp hàm số $$T$$, đến một lúc nào đó ta sẽ nhận được số $$1$$.* Nghĩa là

$$T^k(n) = 1$$

với một số nguyên dương $$k$$ nào đó, trong đó $$T^k$$ là hợp thành $$k$$ lần của $$T$$. Lưu ý rằng, điều này cũng tương đương với kết luận sau:

> **Dạng khác của giả thuyết $$3x + 1$$.** *Với mọi số nguyên $$n > 1$$, tồn tại $$k$$ sao cho $$T^k(n) < n$$.*

Thật vậy, một mặt, nếu Giả thuyết $$3x + 1$$ là đúng thì hiển nhiên mệnh đề trên đây là đúng. Đảo lại, nếu kết luận của mệnh đề trên đây là đúng thì bắt đầu với một số nguyên $$n > 1$$ bất kỳ, sau một số lần áp dụng hàm số $$T$$, ta thu được một số nguyên nhỏ hơn $$n$$. Nếu số nhận được vẫn lớn hơn $$1$$ thì kết luận trên đây lại cho thấy sau một số lần áp dụng hàm số $$T$$ nữa, ta thu được một số nhỏ hơn, vân vân, và vì thế sớm hay muộn ta cũng nhận được số $$1$$.

Kết quả sau đây được chứng minh vào năm 1976:

> **Định lý 1 (Terras, 1976).** *Tập hợp các số nguyên dương $$S_k = \{n \ge 2 \mid \exists i \le k, T^i(n) < n\}$$ có mật độ tiệm cận có giới hạn $$F(k)$$, nghĩa là tồn tại giới hạn*
>
> $$F(k) = \lim_{x \to +\infty} \frac{1}{x} \sharp \{2 \le n < x \mid \exists i \le k, T^i(n) < n\}.$$
>
> *Hơn nữa, $$\lim_{k \to +\infty} F(k) = 1$$. Nói riêng, với hầu hết các số nguyên dương $$n$$ thì Giả thuyết $$3x + 1$$ là đúng.*

Năm 1993, Eliahou đưa ra một chặn dưới cho độ dài của một chu trình của đồ thị Collatz, nếu tồn tại:

> **Định lý 2 (Eliahou, 1993).** *Giả sử $$n$$ là một số nguyên lớn hơn $$1$$ sao cho tồn tại số nguyên dương $$k$$ sao cho $$T^k(n) = n$$. Thế thì $$k \ge 17087915$$.*

Kết quả của Terras về sau được nhiều nhà toán học cải tiến và bổ sung. Chẳng hạn như:

> **Định lý 3 (Allouche, 1979).** *Với hầu hết các số nguyên dương $$n$$, nếu bắt đầu bằng $$n$$ thì sau một số lần áp dụng ánh xạ $$T$$, ta thu được một số nhỏ hơn $$n^{0{,}869}$$.*

> **Định lý 4 (Krasikov, Lagarias, 2003).** *Với mọi $$x$$ đủ lớn, có ít nhất $$x^{0{,}83}$$ số nguyên $$n$$ trong khoảng $$[1, x)$$ có tính chất: nếu bắt đầu bằng $$n$$ thì sau một số lần áp dụng ánh xạ $$T$$, ta thu được một số nhỏ hơn $$n$$.*

Và mới đây, Terrence Tao chỉ ra rằng:

> **Định lý 5 (Tao, 2019).** *Cho trước một hàm số $$f : \mathbb{Z}_+ \to \mathbb{R}$$ sao cho $$\lim_{k \to +\infty} f(k) = +\infty$$. Với hầu hết các số nguyên dương $$n$$, nếu bắt đầu bằng $$n$$ thì sau một số lần áp dụng ánh xạ $$T$$, ta thu được một số nhỏ hơn $$f(n)$$.*

Chẳng hạn, kết quả trên đây nói rằng, với hầu hết các số nguyên dương $$n$$, sau một số lần áp dụng ánh xạ $$T$$, ta thu được một số nhỏ hơn $$\log(\log(\log(n)))$$.

Kết quả của Terrence Tao đã gây được một tiếng vang lớn trong và ngoài cộng đồng toán học. Tờ báo *The popular mechanics* coi đây là một trong 10 đột phá trong Toán học của năm 2019. Và thủ tướng Lý Hiển Long của Singapore thậm chí tuyên bố trên trang Facebook của mình dành một phần thời gian của kỳ nghỉ cuối năm 2019 của mình để *giải mã phương pháp của Terrence Tao*.

## Một vài chỉ dẫn về tài liệu tham khảo và bài tập

Bạn đọc quan tâm tới Giả thuyết $$3x + 1$$ có thể tìm đọc các tài liệu [3], [4], cũng như các tài liệu tham khảo trong đó, để biết thêm nhiều chi tiết hơn về lịch sử của bài toán, một số kết quả đáng lưu ý đạt được trước công trình của Terrence Tao. Ngoài ra, bạn đọc có thể tìm thấy trong đó các mối liên hệ của Giả thuyết $$3x + 1$$ với một số ngành khác nhau của Toán học.

Để kết thúc bài viết, bạn đọc, đặc biệt là các bạn học sinh phổ thông, có thể thử sức với các bài toán sau đây để có đôi điều cảm nhận về Giả thuyết $$3x + 1$$.

**Bài 1.** Chứng minh rằng tồn tại vô hạn số nguyên dương $$n$$ sao cho giả thuyết $$3x + 1$$ là đúng với $$n$$.

**Bài 2.** Tìm tất cả các số nguyên dương $$n$$ sao cho, bắt đầu bằng số $$n$$, bằng cách áp dụng thuật toán ở phần đầu bài toán, sau đúng $$5$$ bước (và không ít hơn), ta thu được số $$1$$.

**Bài 3.** Hãy lý giải vì sao Giả thuyết $$3x + 1$$ tương đương với việc đồ thị Collatz là liên thông yếu.

**Bài 4.** Thay vì hàm số Collatz, ta hãy xét biến thể sau đây. Với mỗi số nguyên dương $$n$$, đặt

$$D(n) = \begin{cases} 3n - 1 & \text{nếu } n \text{ lẻ}, \\ \dfrac{n}{2} & \text{nếu } n \text{ chẵn}. \end{cases}$$

Giống như với đồ thị Collatz, xây dựng đồ thị có hướng trên tập các số nguyên dương bằng cách nối một cạnh có hướng từ một đỉnh $$a$$ tới đỉnh $$b$$ nếu $$D(a) = b$$. Chứng minh rằng đồ thị có $$2$$ chu trình rời nhau. Từ đó suy ra rằng kết luận tương tự của Giả thuyết $$3x + 1$$, với hàm Collatz được thay thế bởi hàm $$D$$ trên đây, là không còn đúng nữa.

**Bài 5.** Xét trò chơi sau đây. Ban đầu trên bảng được viết số $$1$$. Sau đó, tại mỗi bước, nếu trên bảng có một số nguyên dương $$n$$ thì xóa nó đi và thay thế nó bởi $$2n$$ hoặc $$\frac{2n - 1}{3}$$, miễn là số được viết là một số nguyên dương. Chứng minh rằng giả thuyết $$3x + 1$$ tương đương với kết luận sau đây: *Với mọi số nguyên dương $$n$$, với luật chơi trên, ta luôn có thể viết được số $$n$$ sau một số bước nào đó.*

## Tài liệu

[1] Eliahou, S. *The $$3x + 1$$ problem: new lower bounds on nontrivial cycle lengths*. Discrete Mathematics. 118 (1): 45–56, (1993).

[2] Krasikov, Ilia; Lagarias, Jeffrey C. *Bounds for the $$3x + 1$$ problem using difference inequalities*. Acta Arithmetica. 109 (3): 237–258 (2003).

[3] Lagarias, Jeffrey C. *The $$3x + 1$$ problem and its generalizations*. The American Mathematical Monthly 92 (1): 3–23 (1985).

[4] Lagarias, Jeffrey C. ed. *The ultimate challenge: the $$3x + 1$$ problem*. American Mathematical Society (2010).

[5] Tao, T. *Almost all Collatz orbits attain almost bounded values*. Tiền ấn phẩm (2019).

[6] Trang wikipedia về giả thuyết Collatz: `https://en.wikipedia.org/wiki/Collatz_conjecture`

---

## Lời giải, đáp án

**Đố vui**

Câu trả lời là có. Chẳng hạn, đặt quân Mã lên ô `a3`, khi đó nó có thể lần lượt ăn hết các con tốt theo thứ tự sau: `c2, b4, d3, b2, c4, d2, b3, d4, e6, g7, f5, e7, g6, e5, f7, g5`.

**Kế hoạch sụp đổ**

Từ câu trả lời Nắm Đấm và câu trả lời của Mặt Sẹo, ta thấy hai câu này trùng nhau ở miêu tả vị trí thứ nhất là phòng bếp và vị trí thứ tư là phòng thư viện. Vì Nắm Đấm nói sai hết cả $$4$$ chỗ, nên $$2$$ vị trí này đều sai. Do Mặt Sẹo nhớ đúng $$2$$ vị trí, nên từ câu trả lời của hắn, ta thấy phòng thứ hai là phòng học và phòng thứ ba là phòng chơi thể thao.

Cũng từ câu nói của Mặt Sẹo, ta xếp lại vị trí đúng của phòng thứ nhất là phòng thư viện và phòng thứ tư là phòng bếp.

Vậy $$4$$ phòng theo đúng vị trí là phòng thư viện, phòng học, phòng chơi thể thao, phòng bếp.

Các em cũng thấy để tìm ra đúng vị trí $$4$$ căn phòng, ta không cần dùng tới câu trả lời của Chỉ Trỏ. Đây là thông tin dạng “đánh lạc hướng” trong suy luận, có thể dắt tới ngõ cụt. Vì thế để học làm thám tử, ta cũng cần có cảm nhận rất tốt để lựa chọn thông tin nào hữu ích nhất giúp tìm ra câu trả lời cuối cùng, phải không nào?

**Góc cờ**

**Bài 1.**
`1.Te6 Va7` [`1...Va8 2.Vb6 Vb8 3.Ma6+ Va8 4.Td5#`]
`2.Vc7 Va8 3.Vb6 Vb8 4.Ma6+ Va8 5.Td5#`

**Bài 2.** Có 2 cách giải:
`1.Vf2` [ hoặc `1.Vg3 Vg1 2.Tc4 Vh1 3.Mg5 Vg1 4.Mh3+ Vh1 5.Td5#`]
`1...Vh2 2.Te6 Vh1 3.Md2 Vh2 4.Mf1+ Vh1 5.Td5#`

**Bài 3.**
`1.Tb4+ Va2` [`1...Va4 2.Mc5#` (`2.Mb2#`)]
`2.Vc3 Vb1` [`2...Va1 3.Vc2 Va2 4.Mc1+ Va1 5.Tc3#`]
`3.Vb3 Va1 4.Vc2 Va2 5.Mc1+ Va1 6.Tc3#`

*(Xem tiếp trang 59)*

**Đường vào Toán học**

**Bài 1.** Áp dụng thuật toán đã nêu cho số $$2^k$$, với số nguyên dương $$k$$ bất kỳ, thì sau $$k$$ bước ta sẽ nhận được số $$1$$.

**Bài 2.** Các số $$32$$ và $$5$$ đều dẫn về $$1$$ sau đúng $$5$$ bước. Bạn đọc có thể chứng minh được đây là các số duy nhất có tính chất như vậy không?

**Bài 3.** Một mặt, nếu giả thuyết $$3x + 1$$ là đúng thì đồ thị Collatz hiển nhiên là liên thông yếu do mọi đỉnh đều có một đường đi tới $$1$$ (do đó có thể đi từ một đỉnh bất kỳ đến một đỉnh bất kỳ khác, chẳng hạn, sử dụng đường đi tới $$1$$). Đảo lại, giả sử đồ thị Collatz là liên thông yếu. Nói riêng từ một đỉnh $$n > 1$$ bất kỳ có thể đi tới $$1$$. Xét một đường đi ngắn nhất như vậy, chẳng hạn $$a_k, a_{k-1}, \dots, a_1, a_0 = 1$$. Khi đó, không khó để kiểm tra rằng với mọi $$i = 1, 2, \dots, k$$, ta có $$a_{i-1} = C(a_i)$$, trong đó $$C$$ là hàm số Collatz. Điều này có nghĩa là thuật toán của chúng ta sẽ đưa $$n$$ về $$1$$ sau $$k$$ bước.

**Bài 4.** Chẳng hạn, ta có hai chu trình rời nhau của đồ thị này là $$5 \to 14 \to 7 \to 20 \to 10 \to 5$$ và $$17 \to 50 \to 25 \to 74 \to 37 \to 110 \to 55 \to 164 \to 82 \to 41 \to 122 \to 61 \to 182 \to 91 \to 272 \to 136 \to 68 \to 34 \to 17$$.

**Bài 5.** Luật chơi của bài toán mô tả việc di chuyển đồ thị Collatz (chính xác là đối với ánh xạ $$T$$ thay vì $$C$$) bằng cách đi ngược chiều các mũi tên.
