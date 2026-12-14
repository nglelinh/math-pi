---
layout: pi_article
issue_slug: "tap3-so03"
volume: 3
issue: 3
year: 2019
slug: "02-mot-cach-tiep-can-bai-toan-dem-so-lop-tuong-duong"
section: "Giải toán cùng bạn"
title: "Một cách tiếp cận bài toán đếm số lớp tương đương"
author: "Nguyễn Khắc Minh"
pages: "10–18"
lang: vi
permalink: /pi/tap3-so03/02-mot-cach-tiep-can-bai-toan-dem-so-lop-tuong-duong/
---

Ở bài viết này, người viết bài muốn trao đổi với bạn đọc của Tạp chí Pi về một cách tiếp cận các tình huống yêu cầu đếm số lớp tương đương, được hình thành từ việc phân hoạch một tập hợp hữu hạn cho trước theo một quan hệ tương đương trên tập hợp đó.

Nội dung bài viết gồm hai phần chính:

- Phần I, có tiêu đề "Quan hệ tương đương và lớp tương đương", nhằm mục đích cùng bạn đọc ôn lại, hoặc làm quen, với hai khái niệm cơ bản của Toán học: "quan hệ tương đương" và "lớp tương đương";
- Phần II, có tiêu đề "Một cách tiếp cận các bài toán đếm số lớp tương đương", nhằm mục đích trao đổi với bạn đọc về một cách tiếp cận có thể giúp tìm ra lời giải cho một số bài toán đếm số lớp tương đương có thể gặp trong quá trình học Toán ở bậc phổ thông.

Như thế, ngay cả trong trường hợp bạn chưa biết, hoặc chưa hiểu ở mức tối thiểu cần thiết, các khái niệm "quan hệ tương đương" và "lớp tương đương", bạn vẫn hoàn toàn có thể đọc bài viết này mà không gặp chút khó khăn nào. Tùy theo năng lực của mình, bạn có thể đọc hoặc bỏ qua Chứng minh của Định lý ở phần I, vì việc bỏ qua này sẽ không ảnh hưởng gì tới việc đọc các phần tiếp theo của bài viết.

## I. Quan hệ tương đương và lớp tương đương

### 1. Quan hệ tương đương và lớp tương đương là gì?

Trong sinh hoạt, học tập hằng ngày, hẳn bạn thường nghe thấy từ "lớp": "học sinh lớp...", "lớp trẻ", "lớp già", "lớp đồng dư", "lớp các bài toán đếm", "lớp một lá mầm", "lớp hai lá mầm", ... Tuy nhiên, trong mọi trường hợp, sự ra đời của nó đều gắn liền với việc phân chia tất cả phần tử của một tập hợp nào đó thành các cụm phần tử, đôi một không có phần tử chung; mỗi cụm phần tử được gọi là một lớp. Chẳng hạn, "lớp" trong "lớp trẻ", "lớp già" được sinh ra từ việc phân chia mọi người thuộc một cộng đồng nào đó thành các nhóm đôi một rời nhau theo độ tuổi; hay "lớp" trong "lớp đồng dư" được sinh ra từ việc phân chia tất cả các số thuộc tập hợp số nguyên thành các nhóm đôi một rời nhau, theo số dư trong phép chia cho một số xác định nào đó. Việc phân chia tất cả phần tử của một tập hợp $$X$$ nào đó thành các cụm phần tử, đôi một không có phần tử chung, được nói vắn tắt là *phân lớp* các phần tử của tập hợp $$X$$, hay *phân hoạch* tập hợp $$X$$ thành các lớp (hay các tập con).

Để tâm một chút, bạn sẽ thấy, "lớp" hay các "biến thể" của nó là một khái niệm được sử dụng rộng rãi trong hầu hết các lĩnh vực hoạt động của con người. Khi cần tìm hiểu, nghiên cứu các phần tử của một tập hợp nào đó, người ta thường hướng tới việc phân hoạch tập hợp ấy thành các lớp, sao cho các phần tử thuộc cùng một lớp đều "hành xử" như nhau dưới "sức ép" của các tính chất mà người ta quan tâm, nhằm tạo ra cơ hội nghiên cứu toàn bộ một lớp thông qua một đại diện của lớp ấy.

Để phân hoạch một tập hợp thành các lớp, người ta có thể sử dụng các dấu hiệu khác nhau, gắn liền với các phần tử của tập hợp ấy. Chẳng hạn, có thể phân hoạch tập hợp các vật thể theo màu sắc (xem Hình 2a; mỗi cụm vật thể trong hình là một lớp), hoặc theo hình dạng (xem Hình 2b; mỗi cụm vật thể trong hình là một lớp).

![Phân hoạch tập hợp các vật thể theo màu sắc (Hình 2a) và theo hình dạng (Hình 2b)](/public/pi/tap3-so03/figures/equivalence-partition-shapes.svg)

Rõ ràng, kết quả thu được khi phân hoạch tập hợp $$X$$ nào đó thành các lớp là một họ các lớp, mà mỗi phần tử của $$X$$ đều thuộc đúng một lớp, và mỗi lớp đều chỉ chứa các phần tử của $$X$$. Người ta gọi một họ lớp như thế là một *phân hoạch* của tập hợp $$X$$.

Đối với việc phân hoạch một tập hợp thành các lớp, ta không hẳn cần các tính chất của mỗi phần tử đơn lẻ, bằng cần những quy tắc cho biết phải xếp hai phần tử, được chọn tùy ý của tập hợp ấy, vào một lớp hay vào hai lớp khác nhau. Ví dụ, ta hoàn toàn có thể phân hoạch tập hợp tất cả các đường thẳng của mặt phẳng thành các lớp, khi dùng quy tắc "hai đường thẳng được xếp vào cùng một lớp khi và chỉ khi chúng không cắt nhau". Ở phân hoạch nhận được nhờ quy tắc này, hai đường thẳng bất kỳ thuộc cùng một lớp không cắt nhau, và hai đường thẳng tùy ý thuộc hai lớp khác nhau sẽ cắt nhau. Người ta nói, phân hoạch trong ví dụ đó là phân hoạch sinh bởi quan hệ "không cắt nhau" của tập hợp tất cả các đường thẳng trong mặt phẳng.

Như vậy, để phân hoạch một tập hợp thành các lớp, ta cần một quan hệ, mà mỗi cặp phần tử của tập hợp đó hoặc thỏa mãn hoặc không thỏa mãn quan hệ ấy. Một quan hệ như thế được gọi là *quan hệ hai ngôi* (binary relation) trên một tập hợp. Lưu ý rằng cặp phần tử của một tập hợp là một bộ gồm hai phần tử có tính đến thứ tự: với $$a, b$$ khác nhau thì $$(a, b)$$ và $$(b, a)$$ là hai cặp phần tử khác nhau.

Xét một tập hợp $$X$$ và một quan hệ $$R$$ giữa các phần tử của tập $$X$$. Để thể hiện phần tử $$x \in X$$ có quan hệ $$R$$ với phần tử $$y \in X$$ ta viết $$xRy$$. Ta nói cặp phần tử $$(x, y)$$, $$x, y \in X$$, thỏa mãn quan hệ $$R$$ nếu $$xRy$$ là một khẳng định đúng, và không thỏa mãn quan hệ $$R$$ nếu $$xRy$$ là một khẳng định sai.

**Định nghĩa 1.** Quan hệ $$R$$ giữa các phần tử của tập hợp $$X$$ được gọi là *quan hệ hai ngôi* trên tập hợp đó, nếu
$$P((x, y)) = xRy, \quad (x, y) \in X^2$$
là một mệnh đề chứa biến.

Để việc diễn đạt đỡ dài dòng, ta quy ước:
- "Quan hệ hai ngôi" được gọi tắt là "quan hệ", ngoại trừ một số trường hợp cần nói rõ;
- Khi viết $$aRb$$ thì hiểu rằng "$$a$$ có quan hệ $$R$$ với $$b$$" là một khẳng định (hay mệnh đề) đúng;
- Khi có đồng thời $$aRb$$ và $$bRa$$ thì nói rằng $$a$$ và $$b$$ có quan hệ $$R$$ với nhau.

Giả sử ta có tập hợp $$X$$ và một quan hệ hai ngôi $$R$$ trên tập đó. Khi đó:

**Định nghĩa 2.** Ta nói quan hệ $$R$$ có tính chất (hay tính) *phản xạ*, nếu với mọi phần tử $$x \in X$$ ta đều có $$xRx$$.

**Định nghĩa 3.** Ta nói quan hệ $$R$$ có tính chất (hay tính) *đối xứng*, nếu với mọi $$x, y \in X$$ ta đều có: nếu $$xRy$$ thì $$yRx$$.

**Định nghĩa 4.** Ta nói quan hệ $$R$$ có tính chất (hay tính) *bắc cầu*, nếu với mọi $$x, y, z \in X$$ ta đều có: nếu $$xRy$$ và $$yRz$$, thì $$xRz$$.

Ví dụ:
- Quan hệ "đồng dạng" trên tập hợp tất cả các tam giác trong mặt phẳng, hay quan hệ "đồng hương" trên tập hợp nhân loại, có đầy đủ cả ba tính chất: phản xạ, đối xứng và bắc cầu.
- Quan hệ "vuông góc" trên tập hợp tất cả các đường thẳng trong mặt phẳng không có tính chất phản xạ, không có tính chất bắc cầu, nhưng có tính chất đối xứng.
- Quan hệ "cha con" trên tập hợp nhân loại không có bất cứ tính chất nào trong ba tính chất: phản xạ, đối xứng, bắc cầu.

Câu hỏi đặt ra: *Quan hệ hai ngôi trên một tập hợp cần phải thỏa mãn những điều kiện nào để có thể sinh ra một phân hoạch của tập hợp ấy?* (tức là phân hoạch thành các lớp sao cho: (i) mỗi phần tử thuộc một lớp tùy ý có quan hệ $$R$$ với chính mình; (ii) hai phần tử bất kỳ thuộc cùng một lớp có quan hệ $$R$$ với nhau; (iii) trong hai phần tử bất kỳ thuộc hai lớp khác nhau, không có phần tử nào có quan hệ $$R$$ với phần tử còn lại).

**Định lý.** *Quan hệ hai ngôi $$R$$ trên tập hợp $$S$$ sẽ sinh ra một phân hoạch của tập hợp đó khi và chỉ khi $$R$$ có đồng thời các tính chất: phản xạ, đối xứng và bắc cầu.*

**Chứng minh.**

*Điều kiện cần ("chỉ khi"):* Giả sử quan hệ $$R$$ trên tập hợp $$S$$ sinh ra một phân hoạch của tập hợp đó, tức là thỏa mãn đồng thời ba điều kiện (i), (ii) và (iii). Khi đó:
- Theo (i), với $$a \in S$$ tùy ý ta luôn có $$aRa$$; vì thế $$R$$ có tính phản xạ.
- Nếu $$a \in S$$ có quan hệ $$R$$ với $$b \in S$$, theo (iii) thì $$a$$ và $$b$$ phải thuộc cùng một lớp; do đó theo (ii), $$bRa$$. Vậy $$R$$ có tính đối xứng.
- Xét $$a, b, c \in S$$ sao cho $$aRb$$ và $$bRc$$. Theo (iii), $$a, b$$ thuộc cùng một lớp và $$b, c$$ thuộc cùng một lớp, suy ra $$a, b, c$$ cùng thuộc một lớp. Do đó theo (ii), $$aRc$$. Vậy $$R$$ có tính bắc cầu.

*Điều kiện đủ ("khi"):* Giả sử quan hệ $$R$$ trên tập hợp $$S$$ có đầy đủ các tính chất: phản xạ, đối xứng và bắc cầu. Với mỗi phần tử $$a \in S$$, kí hiệu $$S_a$$ là tập con gồm tất cả các phần tử $$x \in S$$ mà $$aRx$$:
$$S_a = \{ x \in S \mid aRx \}.$$
Ta thu được một họ $$\mathcal{H}$$ các lớp. Ta chứng minh $$\mathcal{H}$$ là một phân hoạch của $$S$$ thỏa mãn (i), (ii), (iii).

Trước hết, do $$R$$ có tính phản xạ nên với mỗi $$a \in S$$ ta có $$a \in S_a$$. Vì thế, mỗi phần tử của $$S$$ đều thuộc ít nhất một lớp trong họ $$\mathcal{H}$$. (1)

Tiếp theo, với hai phần tử $$a, b \in S$$ tùy ý, ta chứng minh: nếu $$S_a$$ và $$S_b$$ có phần tử chung thì $$S_a = S_b$$. (2)

Thật vậy, giả sử $$S_a$$ và $$S_b$$ có ít nhất một phần tử chung $$c$$. Khi đó $$aRc$$ (3) và $$bRc$$ (4). Vì $$R$$ đối xứng nên từ (3) suy ra $$cRa$$; kết hợp với (4) và tính bắc cầu suy ra $$bRa$$ (5). Xét $$d \in S_a$$ tùy ý, tức là $$aRd$$; kết hợp với (5) và tính bắc cầu suy ra $$bRd$$, nên $$d \in S_b$$. Tương tự, mọi phần tử thuộc $$S_b$$ đều thuộc $$S_a$$. Do đó $$S_a = S_b$$, tức (2) được chứng minh.

Từ (1) và (2) suy ra mỗi phần tử thuộc $$S$$ đều thuộc đúng một lớp thuộc họ $$\mathcal{H}$$, nên $$\mathcal{H}$$ là một phân hoạch của $$S$$.

Hơn nữa, vì $$\mathcal{H}$$ là phân hoạch và $$R$$ có tính phản xạ nên (i) thỏa mãn. Nếu $$a, b$$ thuộc cùng một lớp thì $$a \in S_a$$ kéo theo $$b \in S_a$$, tức $$aRb$$, và do đối xứng nên $$bRa$$; suy ra (ii) thỏa mãn. Nếu $$a, b$$ thuộc hai lớp khác nhau thì $$S_a \neq S_b$$ (6). Nếu có $$aRb$$ thì $$b \in S_a$$, dẫn đến $$S_a \cap S_b \neq \emptyset$$, theo (2) thì $$S_a = S_b$$, mâu thuẫn với (6). Tương tự, không thể có $$bRa$$. Vậy (iii) thỏa mãn. Điều kiện đủ được chứng minh. $$\square$$

**Định nghĩa 5.** Một quan hệ hai ngôi trên một tập hợp được gọi là một *quan hệ tương đương*, nếu quan hệ đó có đầy đủ ba tính chất: phản xạ, đối xứng và bắc cầu.

Mỗi lớp thuộc phân hoạch nhận được từ một quan hệ tương đương được gọi là một *lớp tương đương*.

### 2. Một số ví dụ

**Ví dụ I.1.** Xét tập hợp $$Q$$ gồm tất cả các phân số, tức gồm tất cả các số có dạng $$\frac{a}{b}$$ với $$a, b \in \mathbb{Z}$$ và $$b \neq 0$$.

Người ta định nghĩa: "Phân số $$\frac{a}{b}$$ được gọi là có quan hệ 'bằng' với phân số $$\frac{c}{d}$$, và viết $$\frac{a}{b} = \frac{c}{d}$$, nếu $$ad = bc$$."

Quan hệ "bằng" này là một quan hệ hai ngôi trên $$Q$$ và có đủ ba tính chất:
- *Phản xạ*: Với mọi $$\frac{a}{b} \in Q$$, do $$ab = ba$$ nên $$\frac{a}{b} = \frac{a}{b}$$.
- *Đối xứng*: Nếu $$\frac{a}{b} = \frac{c}{d}$$ thì $$ad = bc$$, suy ra $$cb = da$$, nên $$\frac{c}{d} = \frac{a}{b}$$.
- *Bắc cầu*: Nếu $$\frac{a}{b} = \frac{c}{d}$$ và $$\frac{c}{d} = \frac{e}{f}$$ thì $$ad = bc$$ và $$cf = de$$, suy ra $$adf = bcf = bde$$. Do $$d \neq 0$$ nên $$af = be$$, tức $$\frac{a}{b} = \frac{e}{f}$$.

Như vậy, quan hệ "bằng" trên $$Q$$ là một quan hệ tương đương. Theo Định lý ở mục 1, quan hệ đó sinh ra một phân hoạch của tập $$Q$$ thành các lớp tương đương. Người ta gọi mỗi lớp tương đương thuộc phân hoạch ấy là một *số hữu tỉ*.

**Ví dụ I.2.** Kí hiệu $$X$$ là tập hợp các phương trình một ẩn xét trên tập số thực $$\mathbb{R}$$. Cho $$M \subset \mathbb{R}$$. Ta nói phương trình (a) có quan hệ $$R$$ với phương trình (b) nếu tập nghiệm trên $$M$$ của (a) bằng tập nghiệm trên $$M$$ của (b). Dễ thấy $$R$$ là một quan hệ tương đương trên $$X$$. Mỗi lớp tương đương gồm các phương trình có cùng tập nghiệm trên $$M$$, được gọi là các *phương trình tương đương trên $$M$$*. Toàn bộ quá trình sử dụng các phép biến đổi tương đương khi giải phương trình chính là quá trình tìm đến phương trình dễ giải nhất trong lớp tương đương chứa phương trình ấy.

---

### Bài tập củng cố

**Bài tập 1.** Hỏi, quan hệ "$$\le$$" ("nhỏ hơn hoặc bằng") trên tập số thực $$\mathbb{R}$$ có những tính chất nào, trong các tính chất: phản xạ, đối xứng, bắc cầu?

**Bài tập 2.** Hỏi, quan hệ "trùng nhau hoặc vuông góc với nhau" trên tập hợp tất cả các đường thẳng trong mặt phẳng có những tính chất nào, trong các tính chất: phản xạ, đối xứng, bắc cầu?

**Bài tập 3.** Chứng minh rằng các tính chất phản xạ, đối xứng, bắc cầu của một quan hệ hai ngôi trên một tập hợp đôi một độc lập với nhau (nghĩa là, không có tính chất nào là hệ quả của hai tính chất còn lại).

*Gợi ý:* Hãy chỉ ra các ví dụ cho thấy tồn tại một quan hệ hai ngôi trên một tập hợp, mà tuy có hai trong ba tính chất, nhưng không có tính chất còn lại.

**Bài tập 4.** Cho tập hợp $$S$$. Cho $$R_1$$ và $$R_2$$ là hai quan hệ tương đương trên $$S$$. Hỏi quan hệ $$R$$ trong mỗi trường hợp sau có phải là quan hệ tương đương trên $$S$$ hay không?
1) Phần tử $$a \in S$$ có quan hệ $$R$$ với $$b \in S$$ khi và chỉ khi $$aR_1b$$ hoặc $$aR_2b$$.
2) Phần tử $$a \in S$$ có quan hệ $$R$$ với $$b \in S$$ khi và chỉ khi $$aR_1b$$ và đồng thời $$aR_2b$$.
3) Phần tử $$a \in S$$ có quan hệ $$R$$ với $$b \in S$$ khi và chỉ khi $$aR_1b$$ và đồng thời $$a$$ không có quan hệ $$R_2$$ với $$b$$.

**Bài tập 5.** Xét hàm số $$f$$ xác định trên tập số thực $$\mathbb{R}$$. Ta nói số thực $$a$$ có quan hệ $$R_f$$ với số thực $$b$$ nếu $$f(a) = b$$.
1) Bạn có thể nói gì về đồ thị của hàm số $$f$$ nếu quan hệ $$R_f$$ trên $$\mathbb{R}$$ có tính đối xứng?
2) Tìm tất cả các hàm số $$f$$ sao cho quan hệ $$R_f$$ trên $$\mathbb{R}$$ là một quan hệ tương đương. Hỏi khi đó, các lớp tương đương là các tập hợp nào?

*(Còn nữa)*
