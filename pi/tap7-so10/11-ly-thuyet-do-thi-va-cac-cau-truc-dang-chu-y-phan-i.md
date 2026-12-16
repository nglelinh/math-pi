---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "11-ly-thuyet-do-thi-va-cac-cau-truc-dang-chu-y-phan-i"
section: "Học cùng Pi"
title: "Lý thuyết đồ thị và các cấu trúc đáng chú ý (Phần I)"
author: "Hà Trung"
pages: "40-48"
lang: vi
permalink: /pi/tap7-so10/11-ly-thuyet-do-thi-va-cac-cau-truc-dang-chu-y-phan-i/
---

*Hà Trung*[^1]

[^1]: Giáo viên Toán trường THPT chuyên Lê Hồng Phong, Nam Định.

*Có thể nói rằng, sự ra đời của lý thuyết đồ thị được đánh dấu bằng bài báo bảy cây cầu ở thành phố Königsberg của Leonhard Euler. Trải qua hàng trăm năm, lý thuyết đồ thị đã trở thành một mảng kiến thức đồ sộ, là một trong những công cụ mạnh, được sử dụng nhiều trong cả hai phân môn Toán lý thuyết và Toán ứng dụng. Trong bài viết này, chúng tôi trình bày ngắn gọn một số kiến thức cơ sở của lý thuyết đồ thị, và một số ví dụ trong việc xây dựng mô hình đồ thị. Sau đó, chúng tôi giới thiệu hai cấu trúc đồ thị đặc biệt và một số bài tập liên quan.*

### 1. Sơ lược về lý thuyết đồ thị

Lý thuyết đồ thị có lịch sử phát triển lâu dài từ thế kỷ 18. Càng ngày, người ta càng thấy nhiều ứng dụng của lý thuyết đồ thị trong nhiều lĩnh vực của cuộc sống như giao thông, y sinh, tin học, thiên văn,.... Hình 1[^2] *(bản đồ các đường bay ở Châu Á – Thái Bình Dương của hãng hàng không United Airlines)* minh họa một mạng lưới đường bay thực tế.

[^2]: `https://www.airlineroutemaps.com/maps`

Trong hình này, nếu ta coi mỗi sân bay như một điểm, và mỗi đường bay như một cạnh nối hai điểm, thì đây chính là một mô hình bao gồm hai tập hợp: tập hợp điểm, và tập hợp cạnh thể hiện mối liên hệ giữa các điểm. Trong cả lý thuyết và thực tế, đôi khi ta gặp những mô hình có thể biểu diễn thông qua mô hình hai tập hợp này. Những mô hình như vậy đều có thể coi là một mô hình đồ thị. Ta đi đến định nghĩa sau về đồ thị (vô hướng):

**Định nghĩa 1.1 (Đồ thị).** Một *đồ thị* là một tập hợp các điểm (gọi là các *đỉnh* của đồ thị), và một tập hợp các đoạn (gọi là *cạnh* của đồ thị), sao cho mỗi đoạn này đều có hai đầu mút là hai đỉnh của đồ thị.

Theo định nghĩa 1.1, ta thấy rằng mỗi đồ thị $$\mathcal{G}$$ là một bộ $$(V, E)$$ gồm hai tập hợp: tập đỉnh $$V$$ và tập cạnh $$E$$. Vì vậy, ta thường ký hiệu đồ thị $$\mathcal{G} = (V, E)$$. Ta có một số lưu ý sau:

- Mỗi đồ thị không có khuyên (cạnh tự nối), và hai đỉnh bất kỳ được nối với nhau bằng nhiều nhất một cạnh gọi là một đồ thị đơn giản, hay ngắn gọn là *đồ thị đơn*. Ngược lại, đồ thị mà giữa hai đỉnh có thể có nhiều hơn một cạnh được gọi là *đa đồ thị*.
- Trong bài viết này, khi nói đến “đồ thị”, nếu không có lưu ý gì, ta hiểu đó là một đồ thị đơn và hữu hạn (nghĩa là tập đỉnh và tập cạnh là các tập hữu hạn).

Ta kết thúc phần này với một số định nghĩa, và một kết quả quen thuộc[^3].

[^3]: Một số khái niệm như đường đi có thể được định nghĩa hơi khác nhau giữa các tài liệu khác nhau (chú thích của BBT).

**Định nghĩa 1.2 (Một số định nghĩa quan trọng).**

1. Một đỉnh của đồ thị có *bậc* $$n$$ nếu nó là đầu mút của $$n$$ cạnh trong đồ thị. Ký hiệu bậc của đỉnh $$v$$ là $$\deg(v)$$.
2. Một *đường đi* trên đồ thị là một dãy các đỉnh $$u_1, u_2, \dots, u_k$$ sao cho giữa hai đỉnh liên tiếp $$u_i, u_{i+1}$$ trong dãy đều có một cạnh của đồ thị nối chúng. Đường đi trong đó mỗi đỉnh chỉ được đi qua nhiều nhất một lần gọi là *đường đi đơn*.
3. Đồ thị $$\mathcal{G}$$ được gọi là *liên thông* nếu với hai đỉnh $$u, v$$ tùy ý, tồn tại một đường đi từ $$u$$ đến $$v$$.
4. Một *chu trình* là một đường đi mà đỉnh xuất phát trùng với đỉnh kết thúc. Chu trình đi qua tất cả các đỉnh của đồ thị, mỗi đỉnh đúng một lần được gọi là *chu trình Hamilton*. Chu trình đi qua tất cả các cạnh của đồ thị, mỗi cạnh đúng một lần được gọi là *chu trình Euler*.
5. *Đồ thị đầy đủ* là đồ thị mà giữa hai đỉnh bất kỳ đều có một cạnh nối.
6. Đồ thị $$G$$ gọi là một *đồ thị con* của đồ thị $$\mathcal{G}$$ nếu tập đỉnh và tập cạnh của đồ thị $$G$$ lần lượt là tập con của tập đỉnh và tập cạnh của đồ thị $$\mathcal{G}$$.
7. Một *thành phần liên thông* của một đồ thị là một đồ thị con trong đó giữa bất kỳ hai đỉnh nào đều có đường đi đến nhau, và không thể nhận thêm bất kỳ một đỉnh hoặc một cạnh nào mà vẫn duy trì tính chất trên. Ta thấy ngay rằng một đồ thị bất kỳ có thể được phân tích một cách duy nhất thành hợp rời của các thành phần liên thông.

**Bổ đề 1.1 (Bổ đề bắt tay).** Cho đồ thị $$\mathcal{G} = (V, E)$$. Khi đó:

$$\sum_{v \in V} \deg(v) = 2\lvert E \rvert.$$

Việc chứng minh bổ đề không có gì là khó khăn và ta thu được ngay một hệ quả là: số đỉnh bậc lẻ trong mọi đồ thị luôn là một số chẵn.

### 2. Phát hiện và sử dụng mô hình đồ thị

Kỹ năng đầu tiên cần rèn luyện khi sử dụng lý thuyết đồ thị là phát hiện được mô hình. Trong rất nhiều bài toán, ý tưởng về một mô hình đồ thị được ẩn đi một cách khéo léo. Chúng ta cùng xét một số ví dụ.

**Ví dụ 2.1 (Olympic Ấn Độ năm 2023).** Cho $$S$$ là một tập hợp gồm hữu hạn số nguyên dương. Giả sử rằng có đúng $$2023$$ cặp $$(x, y)$$ trong $$S \times S$$, sao cho tích $$xy$$ là số chính phương. Chứng minh rằng có thể tìm được ít nhất bốn số phân biệt trong $$S$$ sao cho tích của hai số bất kỳ trong bốn số này không là số chính phương.

*Lời giải.* Ta xây dựng đồ thị $$\mathcal{G}$$ với tập đỉnh chính là tập $$S$$, hai đỉnh $$x, y$$ của nó được nối với nhau bằng một cạnh nếu $$xy$$ là số chính phương. Ta có nhận xét quan trọng sau: nếu $$x - y$$ và $$y - z$$ là hai cạnh của đồ thị thì $$x - z$$ cũng là cạnh của đồ thị. Thật vậy, nếu $$xy = a^2, yz = b^2$$ thì $$xz = (ab)^2 / y^2$$. Bạn đọc có thể chứng minh được rằng vế phải là một số chính phương, do đó $$xz$$ cũng là số chính phương.

Từ nhận xét trên, ta thấy ngay cấu trúc của đồ thị $$\mathcal{G}$$ là như sau: nó gồm các thành phần liên thông mà mỗi thành phần liên thông là một đồ thị đầy đủ. Từ đây, bài toán quy về chứng minh đồ thị $$\mathcal{G}$$ có ít nhất bốn thành phần liên thông. Thật vậy, giả sử $$\mathcal{G}$$ có ít hơn bốn thành phần liên thông, ta gọi số đỉnh của các thành phần liên thông này là $$a_1, a_2, a_3$$ (các $$a_i$$ có thể bằng $$0$$). Mỗi đồ thị (đơn) đầy đủ trên $$a$$ đỉnh có $$\frac{a(a - 1)}{2}$$ cạnh, và mỗi cạnh đóng góp $$2$$ đơn vị vào số cặp $$(x, y)$$ để $$xy$$ là một số chính phương. Tuy nhiên, ta chú ý rằng mỗi đỉnh tương ứng với số $$s \in S$$, mặc dù không nối với chính nó do tính đơn của đồ thị, nhưng thỏa mãn $$ss$$ là một số chính phương, nên cũng đóng góp $$1$$ đơn vị vào số cặp $$(x, y)$$ để $$xy$$ là một số chính phương. Chính vì vậy, mỗi thành phần liên thông trên $$a$$ đỉnh có $$a(a - 1) + a = a^2$$ cặp $$(x, y)$$ như vậy. Suy ra số cặp $$(x, y)$$ trong $$S \times S$$, sao cho tích $$xy$$ là một số chính phương bằng

$$a_1^2 + a_2^2 + a_3^2 = 2023.$$

Mặt khác, một số chính phương khi chia cho $$8$$ có số dư thuộc tập hợp $$\{0; 1; 4\}$$. Do đó, vế trái là tổng của ba số chính phương, nên không thể chia $$8$$ dư $$7$$, trong khi đó $$2023$$ chia $$8$$ dư $$7$$. Điều này là mâu thuẫn!

**Ví dụ 2.2 (Bài toán dự tuyển thi IMO năm 2018, Armenia đề xuất).** Queenie và Horst chơi một trò chơi trên một bàn cờ kích thước $$20 \times 20$$. Ban đầu, bàn cờ chưa có quân cờ nào. Ở mỗi lượt đi, Horst đặt một quân mã đen vào một ô còn trống sao cho quân mã này không thể ăn được bất cứ quân mã nào đã đặt trước đó; sau đó, Queenie đặt một quân hậu vào một ô trống tùy ý. Trò chơi kết thúc khi một trong hai người không thể đặt thêm quân lên bàn cờ. Tìm số nguyên dương $$K$$ lớn nhất sao cho với mọi chiến thuật chơi của Queenie, Horst có thể đặt được ít nhất $$K$$ quân mã lên bàn cờ.

*Lời giải.* Ta chỉ ra giá trị lớn nhất của $$K$$ là $$K = 100$$ qua hai bước. Đầu tiên, ta chỉ ra một chiến lược mà Horst có thể đặt được ít nhất $$100$$ quân mã lên bàn cờ. Sau đó, ta chỉ ra một chiến lược của Queenie mà Horst không thể đặt quá $$100$$ quân mã lên bàn cờ.

**Chiến lược của Horst.** Ta tô màu đen, trắng các ô của bàn cờ một cách đan xen như bàn cờ vua thông thường. Horst chỉ cần lần lượt đặt các quân mã lên một ô đen còn trống. Để ý rằng bàn cờ có $$20 \cdot 20 / 2 = 200$$ ô đen và hai con mã ở hai ô cùng màu không thể ăn nhau. Do sau mỗi lượt đi, số ô đen còn trống giảm đi không quá $$2$$ nên trò chơi chỉ kết thúc sau ít nhất $$100$$ lượt đi và vì thế Horst có thể đặt được $$100$$ quân mã.

**Chiến lược của Queenie.** Xét một bảng con $$4 \times 4$$ của bảng $$20 \times 20$$ ban đầu. Coi mỗi ô vuông đơn vị như một đỉnh đồ thị, hai đỉnh được nối với nhau khi và chỉ khi con mã có thể đi từ ô nọ đến ô kia sau một nước đi. Khi đó, trong bảng $$4 \times 4$$, ta xây dựng được $$4$$ chu trình có độ dài $$4$$ như hình minh họa. Chú ý rằng mỗi ô trong bảng $$4 \times 4$$ nằm trên đúng một chu trình. Chia bảng $$20 \times 20$$ thành $$25$$ bảng $$4 \times 4$$ và xây dựng các chu trình như trên. Như vậy, ta thu được $$100$$ chu trình có độ dài $$4$$.

![4 chu trình độ dài 4 của quân mã trong bảng 4x4](/public/pi/tap7-so10/figures/fig-11-knight-4x4.svg)

Với mỗi chu trình $$A - B - C - D - A$$, Queenie có thể chơi như sau. Mỗi khi Horst đặt một quân mã vào ô $$A$$ trong một chu trình, Queenie lập tức đặt một quân hậu vào ô $$C$$ đối diện ô $$A$$ trong chu trình.

![Chu trình A-B-C-D với quân Mã tại A và quân Hậu tại C](/public/pi/tap7-so10/figures/fig-11-knight-cycle.svg)

Rõ ràng, sau đó Horst không thể đặt một quân mã vào ba ô $$B, C, D$$. Do đó, nếu Queenie chơi theo chiến lược này thì Horst chỉ đặt được tối đa $$100$$ quân mã lên bàn cờ.

Tóm lại, số quân mã nhiều nhất mà Horst có thể đặt được lên bàn cờ là $$K = 100$$.

**Ví dụ 2.3 (Bài toán dự tuyển thi IMO năm 2020, Hungary đề xuất).** Có $$4n$$ viên sỏi có khối lượng lần lượt là $$1, 2, \dots, 4n$$. Mỗi viên sỏi có một trong $$n$$ màu và mỗi màu có đúng $$4$$ viên. Chứng minh rằng có thể phân hoạch các viên sỏi thành hai tập có tổng khối lượng bằng nhau, sao cho trong mỗi tập, mỗi màu đều có đúng hai viên sỏi.

*Lời giải.* *(Dựa theo lời giải của Evan Chen.)* Để ý rằng

$$1 + 4n = 2 + (4n - 1) = 3 + (4n - 2) = \cdots$$

Ta đặt các viên sỏi vào $$n$$ hộp, mỗi hộp chứa $$4$$ viên sỏi cùng màu. Với mỗi số nguyên $$k = 1, 2, \dots, 2n$$, ta nối một cạnh giữa viên sỏi có khối lượng $$k$$ với viên sỏi có khối lượng $$4n + 1 - k$$.

![Hình 2. Minh họa trường hợp có n = 5 hộp](/public/pi/tap7-so10/figures/fig-11-pebbles-5boxes.svg)

Để giải quyết bài toán, ta chỉ cần tô màu các cạnh trên, mỗi cạnh bằng màu xanh hoặc màu đỏ, sao cho mỗi hộp chứa hai viên sỏi là đầu mút của hai cạnh xanh và hai viên sỏi là đầu mút của hai cạnh đỏ. *Chú ý rằng, nếu các viên sỏi có khối lượng $$k$$ và $$4n + 1 - k$$ nằm trong cùng một hộp thì cạnh nối chúng sẽ được tính hai lần.* Cách xây dựng này đem lại một mô hình đồ thị không nhất thiết đơn. Cụ thể, đồ thị của chúng ta có $$n$$ đỉnh, mỗi đỉnh là một chiếc hộp, và bậc của mỗi đỉnh đúng bằng $$4$$.

Vậy, để kết thúc bài toán chỉ cần chứng minh bổ đề sau:

**Bổ đề.** Cho đồ thị (có thể không đơn) $$n$$ đỉnh, mỗi đỉnh đều có bậc bằng $$4$$. Khi đó, ta có thể tô màu các cạnh của nó bằng hai màu xanh và đỏ, sao cho mỗi đỉnh là đầu mút của đúng hai cạnh màu xanh và đúng hai cạnh màu đỏ.

*Chứng minh.* Ta nhắc lại một kết quả nổi tiếng sau đây: một đồ thị có chu trình Euler khi và chỉ khi nó liên thông và mỗi đỉnh của nó đều có bậc chẵn.

Mỗi thành phần liên thông của đồ thị sẽ chứa một chu trình Euler vì $$4$$ là một số chẵn. Hơn nữa, dựa theo bổ đề bắt tay, mỗi thành phần liên thông có $$k$$ đỉnh sẽ có $$4k/2 = 2k$$ cạnh. Do đó, ta có thể tô màu các cạnh trong chu trình này xanh, đỏ một cách đan xen. Bổ đề được chứng minh.

**Ví dụ 2.4 (Bài toán dự tuyển thi IMO năm 2015, Liên bang Nga đề xuất).** Trong một công ty, có một số người là kẻ thù của nhau. Một nhóm người được gọi là *không hòa đồng* nếu số thành viên của nhóm này là một số lẻ lớn hơn $$2$$ và có thể sắp xếp những thành viên của nhóm này quanh một bàn tròn sao cho hai người ngồi kề nhau bất kỳ là kẻ thù của nhau. Biết rằng có không quá $$2015$$ nhóm người không hòa đồng. Chứng minh rằng, có thể chia những người trong công ty này thành $$11$$ nhóm sao cho không có hai người nào trong cùng một nhóm là kẻ thù của nhau.

*Lời giải.* Xét đồ thị $$G = (V, E)$$ với tập đỉnh $$V$$ là những người trong công ty và $$2$$ người là kẻ thù của nhau được nối với nhau bằng một cạnh. Như vậy, kết luận của bài toán tương đương với việc có thể tô màu các đỉnh của đồ thị bởi $$11$$ màu sao cho hai đỉnh kề nhau bất kỳ không cùng màu. Ta sẽ đi chứng minh một kết quả tổng quát hơn.

**Bổ đề 1.** Cho đồ thị $$G$$ có sắc số $$k \ge 3$$. Khi đó, đồ thị $$G$$ chứa ít nhất $$2^{k - 1} - k$$ nhóm không hòa đồng.

Trước hết, nhắc lại rằng *sắc số* của đồ thị $$G$$ là số nguyên dương $$k$$ nhỏ nhất sao cho có thể tô màu các đỉnh của $$G$$ bằng $$k$$ màu sao cho $$2$$ đỉnh kề nhau bất kỳ không cùng màu. Một cách tô màu như vậy tương ứng với một cách phân hoạch tập đỉnh sao cho hai đỉnh bất kỳ trong cùng một tập con không kề nhau. Cụ thể, ta phân hoạch tập đỉnh

$$V = V_1 \sqcup \cdots \sqcup V_k, \tag{1}$$

trong đó $$V_i$$ gồm các đỉnh được tô màu $$i$$. Nếu Bổ đề 1 được chứng minh, kết hợp với $$2^{11} - 12 > 2015$$ ta có ngay kết luận của bài toán.

*Chứng minh Bổ đề 1.* Giả sử sắc số của đồ thị $$G$$ là $$k$$. Ta biết rằng, với một đồ thị có sắc số $$k$$, có thể có nhiều hơn $$1$$ cách tô màu các đỉnh của nó sao cho hai đỉnh cùng màu bất kỳ không kề nhau. Chúng ta sẽ xét một cách tô màu đặc biệt. Ta nói rằng cách tô màu $$(1)$$ của $$G$$ là *theo thứ tự* nếu số $$n_1 = \lvert V_1 \rvert$$ là nhỏ nhất có thể; số $$n_2 = \lvert V_2 \rvert$$ là nhỏ nhất có thể với điều kiện $$\lvert V_1 \rvert = n_1$$,..., tương tự như vậy, số $$n_k = \lvert V_k \rvert$$ là nhỏ nhất có thể với điều kiện $$\lvert V_1 \rvert = n_1, \lvert V_2 \rvert = n_2, \dots, \lvert V_{k - 1} \rvert = n_{k - 1}$$. Ta nhận xét rằng trong một cách tô màu theo thứ tự, mọi đỉnh $$u \in V_i$$ phải kề với ít nhất một đỉnh trong $$V_{i + 1}$$ (thật vậy, nếu có một đỉnh $$u \in V_i$$ không kề với đỉnh nào trong $$V_{i + 1}$$, ta đổi màu $$u$$ từ $$i$$ thành $$i + 1$$ và nhận được một cách tô màu mới với $$\lvert V'_i \rvert = n_i - 1$$). Ta có bổ đề sau:

**Bổ đề 2.** Giả sử $$G = (V, E)$$ là một đồ thị với sắc số $$k \ge 3$$ và lẻ. Giả sử $$(1)$$ là một cách tô theo thứ tự. Khi đó $$G$$ chứa một chu trình đi qua một số lẻ đỉnh và tất cả $$k$$ màu đều xuất hiện ở các đỉnh của chu trình này.

*Chứng minh.* Xét cách tô màu theo thứ tự $$(1)$$ (các đỉnh của $$V_i$$ được tô màu $$i$$). Ta gọi một chu trình là *đẹp* nếu nó có đủ $$k$$ màu. Lấy $$v \in V_1$$. Ta sẽ xây dựng một chu trình có đúng một đỉnh trong $$V_1$$ là $$v$$.

Trước hết, ta xây dựng một đồ thị con của $$G$$ như sau. Lấy đỉnh $$v$$ làm tâm, sắp xếp các tập $$V_2, \dots, V_k$$ trên một đường tròn tâm $$v$$ theo chiều ngược chiều kim đồng hồ. Để thuận tiện, ta coi $$V_{k + 1} = V_2$$. Ta sẽ kẻ thêm một số mũi tên trên một số cạnh của $$G$$ để định hướng chúng. (Ví dụ, với một cạnh $$AB$$ nào đó, ta có thể định hướng nó từ $$A$$ đến $$B$$ bằng cách kẻ mũi tên trên cạnh $$AB$$ hướng vào $$B$$). Đầu tiên, ta kẻ các mũi tên từ $$v$$ đến tất cả các đỉnh kề nó trong $$V_2$$ và đánh dấu các đỉnh trong $$V_2$$ này. Giả sử một đỉnh $$u \in V_i$$ với $$i = 2, 3, \dots, k$$ đã được đánh dấu. Ta vẽ mũi tên từ đỉnh $$u$$ này đến những đỉnh kề với $$u$$ mà chưa được đánh dấu trong tập $$V_{i + 1}$$, đồng thời đánh dấu tất cả những đỉnh trong $$V_{i + 1}$$ này. Ta cứ tiếp tục quá trình trên chừng nào còn có thể. Rõ ràng, vì tập đỉnh là hữu hạn và sau mỗi lần, số đỉnh được đánh dấu tăng lên nên quá trình sẽ dừng sau một số bước. Quy trình này được minh họa trong hình sau.

![Hình 3. Quy trình xây dựng chu trình](/public/pi/tap7-so10/figures/fig-11-cycle-proc.svg)

Chú ý rằng, với cách đánh dấu các đỉnh, sau khi quy trình kết thúc; các đỉnh đã đánh dấu ở $$V_i$$ sẽ không có đỉnh kề trong $$V_{i + 1}$$ mà đỉnh kề này lại chưa được đánh dấu. Hơn nữa, $$v$$ sẽ liên thông với tất cả các đỉnh được đánh dấu bởi một đường đi có hướng (đi theo chiều các mũi tên).

Bây giờ, ta chuyển mỗi đỉnh được đánh dấu thuộc tập $$V_i$$ sang tập $$V_{i + 1}$$ (các đỉnh từ $$V_i$$ sang $$V_{i + 1}$$ bây giờ sẽ được tô lại màu $$i + 1$$ thay vì $$i$$). Theo nhận xét ở trên, ta thu được một cách tô màu mới vẫn thỏa mãn $$2$$ đỉnh kề nhau không cùng màu. Ký hiệu cách tô này là

$$V_1 \cup W_2 \cup \cdots \cup W_k.$$

Quan sát rằng $$v$$ kề với một đỉnh $$w \in W_2$$ nào đó vì nếu không

$$(V_1 \setminus \{v\}) \cup (W_2 \cup \{v\}) \cup W_3 \cup \cdots \cup W_k$$

sẽ là một cách tô màu mới mà rõ ràng $$\lvert V_1 \setminus \{v\} \rvert < \lvert V_1 \rvert$$, mâu thuẫn với cách chọn để $$(1)$$ là một cách tô màu theo thứ tự. Nếu $$w$$ không được đánh dấu thì nghĩa là ban đầu $$w \in V_2$$. Nhưng khi đó ở bước đầu tiên của quy trình, đỉnh $$w$$ phải được đánh dấu và như vậy nó sẽ phải được chuyển sang $$V_3$$, nhưng điều này không xảy ra. Vì vậy $$w$$ là một đỉnh được đánh dấu và như vậy nó được chuyển từ $$V_k$$ sang $$V_2$$, nghĩa là ban đầu $$w \in V_k$$.

Cũng do $$w$$ được đánh dấu, tồn tại một đường đi có hướng từ $$v$$ đến $$w$$, ta thấy đường đi này đi xoay vòng qua tất cả các đỉnh thuộc $$V_2, \dots, V_k$$, vì thế có số cạnh chia hết cho $$k - 1$$, vì nói riêng là một số chẵn. Chỉ cần nối thêm cạnh từ $$w$$ đến $$v$$; ta có ngay một chu trình có một số lẻ cạnh. Vậy ta đã xây dựng được một chu trình lẻ cạnh và có đủ $$k$$ màu và Bổ đề 2 được chứng minh.

Quay trở lại việc chứng minh Bổ đề 1. Ta chọn một cách tô có thứ tự của $$G$$ như $$(1)$$. Tương tự như trong Bổ đề 2, ta đánh số các màu từ $$1$$ đến $$k$$. Với mọi tập con $$C \subset \{1; 2; \dots; k\}$$ sao cho $$\lvert C \rvert$$ là số lẻ lớn hơn $$1$$, ta sẽ chỉ ra một chu trình đi qua một số lẻ đỉnh và có đủ tất cả các màu trong $$C$$. Tính chất này sẽ đảm bảo rằng: hai tập $$C$$ khác nhau cho hai chu trình khác nhau. Điều đó kéo theo Bổ đề 1 được chứng minh, vì có đúng $$2^{k - 1} - k$$ tập $$C$$ có lực lượng là số lẻ lớn hơn $$1$$.

Ký hiệu $$V_C = \bigcup_{c \in C} V_c$$ và $$G_C$$ là đồ thị con của $$G$$ cảm sinh từ $$V_C$$, nghĩa là đồ thị có tập đỉnh là $$V_C$$ và hai đỉnh bất kỳ của $$V_C$$ kề nhau trong $$G_C$$ khi và chỉ khi chúng kề nhau trong $$G$$. Rõ ràng, cách tô màu $$G$$ bằng $$k$$ màu cảm sinh một cách tô màu $$G_C$$ bằng $$\lvert C \rvert$$ màu. Hơn nữa, cách tô màu này cũng là một cách tô màu tối ưu và theo thứ tự của $$G_C$$, vì nếu có một cách tô màu $$(W_c)_{c \in C}$$ khác dùng ít màu hơn, hoặc dùng đúng $$\lvert C \rvert$$ màu và là một cách tô màu theo thứ tự của $$G_C$$; thì kết hợp cách tô $$(W_c)_{c \in C}$$ và cách tô các $$V_i$$ mà $$i \notin C$$, ta sẽ thu được một cách tô màu tốt hơn, hoặc là một cách tô có thứ tự khác với cách tô $$(1)$$, vô lý!

Từ đó, áp dụng Bổ đề 2 cho đồ thị $$G_C$$ và cách tô màu theo thứ tự tương ứng là $$(V_c)_{c \in C}$$, ta thu được một chu trình lẻ và có đủ các màu trong $$C$$. Vậy Bổ đề 1 được chứng minh và do đó bài toán được giải quyết.

Nói chung, những lời giải sử dụng mô hình đồ thị, đặc biệt là với những bài toán mà mô hình đồ thị được ẩn đi luôn đem lại hứng thú và sự phấn khích lớn. Đào sâu thêm, ta thấy rằng, dù mô hình đồ thị có thể giúp ta diễn đạt và hình dung bài toán trực quan hơn, nhưng trong một số trường hợp, điều đó là chưa đủ. Đôi khi, sau khi có được một mô hình đồ thị, ta còn cần phải phát hiện thêm các tính chất đặc biệt của đồ thị này. Tiếp theo, chúng ta cùng tìm hiểu hai loại đồ thị với cấu trúc đặc biệt.

### 3. Đồ thị lưỡng phân

Khi gặp một đồ thị có rất nhiều cạnh và đỉnh, để nhìn thấy cấu trúc của đồ thị, thường ta sẽ phân hoạch tập đỉnh thành các tập con, sao cho mỗi cạnh của đồ thị có hai đầu thuộc hai tập con khác nhau. Một đồ thị mà tập đỉnh có thể được phân hoạch thành hai tập con có tính chất như vậy được gọi là một đồ thị lưỡng phân, hay còn gọi là đồ thị hai phần.

**Định nghĩa 3.1 (Đồ thị lưỡng phân).** Đồ thị $$\mathcal{G} = (V, E)$$ gọi là *lưỡng phân* (hay *hai phần*) nếu tập đỉnh $$V$$ có thể phân hoạch thành hai tập hợp $$V_1, V_2$$, sao cho mỗi cạnh của đồ thị $$\mathcal{G}$$ đều có một đầu mút thuộc $$V_1$$ và đầu mút còn lại thuộc $$V_2$$.

![Hình 4. Minh họa đồ thị lưỡng phân](/public/pi/tap7-so10/figures/fig-11-bipartite.svg)

Đồ thị lưỡng phân có những tính chất tương đối dễ thấy. Ví dụ, nếu tập đỉnh $$V$$ được phân hoạch thành hai tập hợp $$V_1, V_2$$, thì $$\sum_{v \in V_1} \deg(v) = \sum_{v \in V_2} \deg(v) = \lvert E \rvert$$. Ngoài ra, số cạnh của đồ thị lưỡng phân $$\mathcal{G}$$ không vượt quá $$\lvert V_1 \rvert \lvert V_2 \rvert$$. Khi dấu bằng xảy ra, ta còn gọi đồ thị $$\mathcal{G}$$ là một đồ thị lưỡng phân đầy đủ và ký hiệu là $$K_{a, b}$$, với $$a, b$$ lần lượt là số phần tử của $$V_1, V_2$$. Tiếp theo, ta có một định lý để kiểm tra một đồ thị có là đồ thị lưỡng phân hay không.

**Định lý 3.1 (Dấu hiệu nhận biết).** Cho $$\mathcal{G} = (V, E)$$ là một đồ thị liên thông. Khi đó, các phát biểu sau là tương đương:

1. Đồ thị $$\mathcal{G}$$ lưỡng phân.
2. Các đỉnh của đồ thị $$\mathcal{G}$$ có thể tô bằng hai màu, sao cho hai đỉnh kề nhau không cùng màu.
3. Đồ thị $$\mathcal{G}$$ không chứa chu trình có số cạnh là lẻ.

*Chứng minh.* Ta dễ thấy rằng phát biểu (1) tương đương với phát biểu (2) vì $$\mathcal{G}$$ lưỡng phân tương đương với việc tập đỉnh của nó được phân hoạch thành hai tập $$A, B$$ mà mọi cạnh của $$\mathcal{G}$$ đều có một đầu thuộc $$A$$, một đầu thuộc $$B$$; và ta có thể tô các đỉnh thuộc $$A$$ bằng màu đen và các đỉnh thuộc $$B$$ màu trắng.

Tiếp theo, ta chứng minh từ (2) suy ra (3). Nếu các đỉnh của $$\mathcal{G}$$ có thể được tô bằng hai màu sao cho hai đỉnh kề nhau bất kỳ khác màu mà có một chu trình lẻ cạnh thì dọc theo chu trình này, các đỉnh có màu đan xen nhau, vì thế đỉnh đầu và đỉnh cuối cùng màu, vô lý!

Đảo lại, nếu $$\mathcal{G}$$ không chứa chu trình có số lẻ cạnh, ta có thể tô màu các đỉnh của nó như sau. Chọn một đỉnh gốc $$u$$ và tô đen, với mỗi đỉnh $$v$$, lấy tùy ý một đường đi từ $$u$$ đến $$v$$ (đường đi này luôn tồn tại vì $$\mathcal{G}$$ liên thông). Nếu đường đi này độ dài chẵn thì tô $$v$$ màu đen, nếu lẻ thì tô $$v$$ màu trắng. Cách tô này không phụ thuộc vào việc lựa chọn đường đi nào, vì mọi đường đi từ $$u$$ đến $$v$$ phải cùng tính chẵn lẻ, nếu không bằng cách ghép một đường đi độ dài chẵn với một đường đi độ dài lẻ, ta thu được một chu trình độ dài lẻ. Hơn nữa, có thể thấy ngay cách tô này đảm bảo hai đỉnh kề nhau không cùng màu.

*Lưu ý.* Giả thiết đồ thị $$\mathcal{G}$$ liên thông chỉ giúp ta dễ dàng hơn trong việc trình bày chứng minh trên. Kết quả của định lý trên vẫn đúng nếu ta bỏ đi giả thiết $$\mathcal{G}$$ liên thông. Tiếp theo, ta cùng xét một số ví dụ minh họa.

**Ví dụ 3.1 (Olympic Canada năm 2019).** Cho $$n \ge 3$$ điểm trên mặt phẳng sao cho không có ba điểm nào thẳng hàng. Hai người chơi một trò chơi như sau. Họ luân phiên chơi. Ở mỗi lượt chơi, người đến lượt chọn hai điểm chưa được nối và nối chúng lại với nhau. Người đầu tiên tạo ra một chu trình có số cạnh là lẻ thua cuộc. Tìm tất cả các giá trị của $$n$$ sao cho người chơi đầu tiên có chiến lược thắng cuộc.

*Nhận xét.* Mô hình đồ thị là rất rõ trong bài toán này. Do bài toán đề cập đến chu trình lẻ cạnh, nên ta nghĩ đến cấu trúc đồ thị lưỡng phân.

*Lời giải.* Gọi hai người chơi là $$A, B$$ và giả sử $$A$$ là người chơi đầu tiên.

Ở mọi thời điểm, khi người chơi vẫn có thể nối thêm một đường, thì đồ thị $$\mathcal{G}$$ vẫn chưa chứa chu trình lẻ cạnh. Do đó, nó vẫn là đồ thị lưỡng phân. Vì vậy, nếu người chơi $$P$$ thua, nghĩa là ở lượt chơi tiếp theo, với mọi cách nối hai điểm chưa được nối với nhau, anh ta đều tạo ra một đồ thị không còn là đồ thị lưỡng phân. Nói cách khác, đồ thị $$\mathcal{G}$$ ở thời điểm đó phải là đồ thị lưỡng phân đầy đủ $$K_{a, b}$$; với $$a, b$$ là các số nguyên không âm thỏa mãn $$a + b = n$$. Vì vậy, số cạnh của $$\mathcal{G}$$ khi đó là $$ab$$.

Để $$A$$ giành chiến thắng, rõ ràng $$ab$$ phải là số lẻ. Nếu $$n$$ lẻ, thì chắc chắn một trong hai số $$a, b$$ chẵn. Suy ra $$ab$$ chẵn, và $$A$$ sẽ thua.

Nếu $$n$$ chẵn, chúng ta dự đoán trạng thái cuối cùng của đồ thị $$\mathcal{G}$$ sẽ là $$K_{n/2, n/2}$$ nếu cả $$A$$ và $$B$$ đều chơi một cách tối ưu. Vì vậy, nếu $$n \equiv 0 \pmod{4}$$ thì $$a = b = n/2$$ đều chẵn và $$A$$ thua. Nếu $$n \equiv 2 \pmod{4}$$ thì $$a = b = n/2$$ đều lẻ và $$A$$ thắng. Bây giờ, chúng ta sẽ chứng minh dự đoán trên.

Chúng ta sẽ gọi một đồ thị lưỡng phân liên thông là *cân bằng* nếu các tập đỉnh đen và trắng của nó (như trong Định lý 3.1) có lực lượng bằng nhau. (Điều kiện liên thông đảm bảo rằng cách tô màu là duy nhất, sai khác hoán vị các màu.) Tổng quát, một đồ thị hai phần được gọi là cân bằng nếu mỗi thành phần liên thông có nhiều hơn $$1$$ đỉnh của nó là cân bằng.

Chiến lược chơi của người thắng cuộc là đảm bảo rằng sau mỗi lần anh ta chơi, đồ thị luôn là cân bằng và nói riêng số các đỉnh độc lập luôn là số chẵn.

- *Trường hợp 1:* $$n \equiv 2 \pmod{4}$$. Người chơi $$A$$ có thể sử dụng chiến lược sau đây để đưa $$\mathcal{G}$$ về dạng $$K_{n/2, n/2}$$, và giành chiến thắng. Nhắc lại rằng, khi trò chơi chưa kết thúc, đồ thị là lưỡng phân. Hiển nhiên rằng ở nước đi đầu tiên $$A$$ sẽ nối $$2$$ đỉnh nào đó lại với nhau và do đó sau nước đi này thì đồ thị là cân bằng và số đỉnh cô lập là số chẵn. Ở mỗi lượt chơi sau đó của mình, tùy theo cách chơi của $$B$$ mà $$A$$ sẽ có cách chơi tương ứng:
  - Nếu $$B$$ nối một đỉnh cô lập với một đỉnh $$S$$ nào đó thuộc một thành phần liên thông không tầm thường (của đồ thị cân bằng đang có sau nước đi của $$A$$) thì $$A$$ sẽ nối một đỉnh cô lập khác với một đỉnh $$T$$ thuộc thành phần liên thông đó sao cho $$S$$ và $$T$$ có màu khác nhau.
  - Nếu $$B$$ nối $$2$$ đỉnh cô lập với nhau, hoặc nối $$2$$ đỉnh khác màu của một thành phần liên thông, hoặc nối $$1$$ đỉnh của một thành phần liên thông với $$1$$ đỉnh của một thành phần liên thông khác thì sau nước đi của $$B$$, đồ thị vẫn là cân bằng (và có số đỉnh cô lập là số chẵn). Khi này, $$A$$ chỉ cần nối $$2$$ đỉnh cô lập (nếu có) hoặc $$2$$ đỉnh không cô lập bất kỳ miễn là chúng không cùng màu.

Ta dễ dàng kiểm tra được rằng cách chơi của $$A$$ đảm bảo rằng đồ thị luôn là cân bằng và đồ thị cuối cùng mà anh ta nhận được là $$K_{n/2, n/2}$$.

- *Trường hợp 2:* $$n \equiv 0 \pmod{4}$$. Người chơi $$B$$ có thể sử dụng chiến lược giống hệt người chơi $$A$$ để đưa $$\mathcal{G}$$ về dạng $$K_{n/2, n/2}$$, và giành chiến thắng.

Vậy người chơi $$A$$ có chiến lược thắng khi và chỉ khi $$n$$ chia $$4$$ dư $$2$$.

**Ví dụ 3.2 (Olympic Trung Quốc năm 2021).** Một hội nghị có $$n > 3$$ nhà khoa học, một số họ là bạn của nhau (quan hệ bạn bè là hai chiều và không có ai là bạn của chính bản thân mình). Người ta nhận thấy rằng, với mọi cách phân hoạch các nhà khoa học thành hai tập hợp khác rỗng, luôn tồn tại hai người cùng thuộc một tập là bạn của nhau và hai người không cùng thuộc một tập là bạn của nhau.

Trong ngày đầu tiên, mỗi nhà khoa học đưa ra một số nguyên không âm. Ở ngày thứ $$k$$, mỗi nhà khoa học thay đổi con số của mình bằng phần nguyên của trung bình cộng của các số của tất cả các bạn của mình trong ngày $$k - 1$$. Chứng minh rằng, sau một số hữu hạn ngày, tất cả các nhà khoa học sẽ cùng đưa ra một con số.

*Lời giải.* Chúng ta sẽ sử dụng mô hình đồ thị $$\mathcal{G} = (V, E)$$, trong đó mỗi nhà khoa học là một đỉnh và hai đỉnh nối với nhau nếu hai nhà khoa học này là bạn của nhau. Ta có $$7$$ nhận xét nhỏ như sau:

1. Đồ thị $$\mathcal{G}$$ liên thông. Thật vậy, giả sử $$\mathcal{G}$$ có ít nhất hai thành phần liên thông; gọi $$S$$ là một trong các thành phần liên thông. Xét phân hoạch $$(V, V \setminus S)$$ *(chính xác là $$(S, V \setminus S)$$)*: phân hoạch này không chứa hai người khác tập nhưng là bạn của nhau, mâu thuẫn.
2. Đồ thị $$\mathcal{G}$$ không là đồ thị lưỡng phân, vì nếu nó là đồ thị lưỡng phân thì ta phân hoạch tập đỉnh thành hai phía tương ứng. Khi đó, sẽ không tồn tại hai người là bạn của nhau cùng thuộc một tập. Điều này kéo theo đồ thị $$\mathcal{G}$$ phải chứa chu trình có số lẻ cạnh. Gọi một chu trình như vậy là $$(P)$$.
3. Nhận xét trên kéo theo, giữa hai đỉnh bất kỳ $$u, v$$, tồn tại một đường đi từ $$u$$ đến $$v$$ có một số chẵn cạnh. Thật vậy, lấy một đỉnh $$w$$ thuộc chu trình $$(P)$$. Xét một đường đi có dạng $$u - w - v$$. Nếu đường đi này có một số chẵn cạnh thì ta có điều phải chứng minh; nếu nó có một số lẻ cạnh thì ta xét đường đi $$u - w(P)w - v$$, nghĩa là đường đi như trên, bổ sung thêm đường đi quanh $$w$$ bằng chu trình $$(P)$$: vì $$(P)$$ có một số lẻ cạnh nên đường đi này có một số chẵn cạnh.
4. Xét dãy $$(a_n)$$, trong đó $$a_n$$ là số lớn nhất ở ngày thứ $$n$$. Dãy này không tăng. Thật vậy, giả sử các nhà khoa học ở ngày thứ $$n$$ có số lớn nhất là $$a_n$$. Khi đó ở ngày $$n + 1$$, mỗi nhà khoa học có số mới là phần nguyên trung bình cộng của các bạn của mình nên nó nhỏ hơn hoặc bằng $$a_n$$.
5. Mặt khác, dãy số nguyên $$(a_n)$$ bị chặn dưới bởi $$0$$, nên nó có giới hạn bằng $$M$$. Điều này có nghĩa là kể từ ngày thứ $$N$$ đủ lớn nào đó, ta luôn có $$a_n = M$$ với mọi $$n \ge N$$.
6. *Kể từ ngày thứ $$N$$, tất cả các nhà khoa học đều có số là $$M$$.* Để chỉ ra điều đó, ta sử dụng phương pháp phản chứng. Giả sử tồn tại nhà khoa học $$v$$ có số nhỏ hơn $$M$$ ở ngày thứ $$k > N$$, khi đó ở ngày thứ $$k + 1$$, số của tất cả các bạn của $$v$$ sẽ nhỏ hơn $$M$$. Gọi khoảng cách giữa $$2$$ đỉnh (của một đồ thị liên thông) là số cạnh của đường đi ngắn nhất (sử dụng ít cạnh nhất) giữa chúng, ta sẽ có một dãy các sự kiện ở các ngày tiếp theo như sau:
   - Ở ngày $$k + 1$$, tất cả các đỉnh có khoảng cách bằng $$1$$ đến $$v$$ đều có số nhỏ hơn $$M$$.
   - Ở ngày $$k + 2$$, tất cả các đỉnh có khoảng cách bằng $$0, 2$$ đến $$v$$ đều có số nhỏ hơn $$M$$.
   - Ở ngày $$k + 3$$, tất cả các đỉnh có khoảng cách bằng $$1, 3$$ đến $$v$$ đều có số nhỏ hơn $$M$$.
   - ...
   - Ở ngày $$k + 2l$$, tất cả các đỉnh có khoảng cách bằng $$0, 2, \dots, 2l$$ đến $$v$$ đều có số nhỏ hơn $$M$$.
7. Tuy nhiên, vì giữa hai đỉnh $$u, v$$ bất kỳ đều tồn tại một đường đi có số chẵn cạnh, nên với $$l$$ đủ lớn, ở ngày $$k + 2l$$, tất cả các nhà khoa học đều có số nhỏ hơn $$M$$, mâu thuẫn!

Như vậy, ta có điều cần chứng minh.

Trong các đồ thị lưỡng phân, có một loại đồ thị đặc biệt. Ở phần tiếp theo, ta sẽ cùng tìm hiểu loại đồ thị này.

### Tài liệu

- [1] Đỗ Đức Thái, *Chuyên đề học tập toán 11*. NXB Đại học Sư phạm Hà Nội.
- [2] Hà Huy Khoái, *Chuyên đề học tập toán 11*. NXB Giáo dục Việt Nam.
- [3] Asratian, Armen S.; Denley, Tristan M. J.; Häggkvist, Roland, *Bipartite Graphs and their Applications*. Cambridge University Press, 1998.
- [4] Bender, Edward A.; Williamson, S. Gill, *Lists, Decisions and Graphs With an Introduction to Probability*, 2010.
- [5] Titu Andreescu, Bogdan Enescu, *Mathematical Olympiad Treasures*. Springer, 2011.
- [6] Website `https://artofproblemsolving.com`.
