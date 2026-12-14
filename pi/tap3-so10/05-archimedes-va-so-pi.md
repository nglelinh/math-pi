---
layout: pi_article
issue_slug: "tap3-so10"
volume: 3
issue: 10
year: 2019
slug: "archimedes-va-so-pi"
section: "Quán Toán"
title: "Archimedes và số π"
author: "Hà Huy Thái"
pages: "37-41"
lang: vi
permalink: /pi/tap3-so10/archimedes-va-so-pi/
---

Chúng ta đều biết định nghĩa số $$\pi$$ bằng chu vi đường tròn chia cho đường kính. Thế nhưng với định nghĩa đó, làm sao ta suy ra được rằng diện tích hình tròn bằng $$\pi$$ nhân với bình phương bán kính?

Archimedes, vào thế kỷ thứ ba trước Công nguyên, sử dụng đa giác đều $$96$$ cạnh, chứng minh được rằng số $$\pi$$ nằm giữa $$3{,}1415$$ và $$3{,}1416$$ — độ chính xác một phần mười nghìn ($$4$$ chữ số sau dấu phẩy). Vài thế kỷ sau, nhà toán học Trung Hoa thời Nam Bắc triều, Tổ Xung Chi ($$429 - 500$$), tính được số $$\pi$$ nằm giữa $$3{,}1415926$$ và $$3{,}1415927$$, với độ chính xác một phần mười triệu ($$7$$ chữ số sau dấu phẩy). Tương truyền để đạt được xấp xỉ đó của số $$\pi$$, Tổ Xung Chi đã sử dụng đa giác đều $$24576 = 3 \cdot 2^{13}$$ cạnh. Trong suốt gần một nghìn năm sau đó đây là xấp xỉ tốt nhất của số $$\pi$$.

**Tính diện tích hình tròn.** Với một bạn học sinh lớp 12 đang chuẩn bị thi tốt nghiệp và đại học, đây là một câu hỏi đơn giản. Sử dụng định lý Pythagore để viết phương trình cung một phần tư đường tròn, đổi biến sang hàm số lượng giác, sử dụng hằng đẳng thức lượng giác và công thức Newton–Leibniz, ta dễ dàng tính ra diện tích của một phần tư đường tròn bán kính $$R$$ là $$\dfrac{\pi R^2}{4}$$, và từ đó suy ra công thức diện tích hình tròn:

$$\int_0^R \sqrt{R^2 - x^2}\,dx = R^2 \int_0^{\pi/2} \cos^2 t\,dt = R^2 \int_0^{\pi/2} \frac{1 + \cos 2t}{2}\,dt = \frac{\pi R^2}{4}.$$

Rất đơn giản. Nhưng làm thế nào để giải thích công thức diện tích hình tròn với một bạn học sinh lớp 5?

Có nhiều cách giải thích khá trực giác cho câu hỏi này. Một trong những cách đơn giản và trực tiếp nhất là lấy một đa giác đều ngoại tiếp hình tròn. Ta chia đa giác đều đó ra thành những tam giác cân có độ dài đường cao bằng bán kính hình tròn $$R$$.

![Đa giác đều ngoại tiếp hình tròn](/public/pi/tap3-so10/figures/archimedes-h1.svg)

Diện tích mỗi tam giác sẽ bằng một phần hai của $$R$$ nhân với độ dài cạnh. Cộng các diện tích tam giác lại ta nhận được diện tích đa giác, lúc đó sẽ bằng một phần hai của $$R$$ nhân với chu vi đa giác. Khi số đỉnh của đa giác tiến tới vô cùng, diện tích và chu vi đa giác hội tụ tới diện tích và chu vi hình tròn. Diện tích hình tròn vậy là bằng một phần hai của $$R$$ nhân với chu vi $$2\pi R$$, và bằng $$\pi R^2$$.

Ta cũng có thể tính diện tích hình tròn theo cách khác. Hãy hình dung hình tròn được tạo thành từ các đường tròn đồng tâm nằm bên trong nó ("phình" dần một đường tròn từ tâm cho tới khi nhận được hình tròn ban đầu). Vì chu vi mỗi đường tròn nhỏ bán kính $$r$$ bằng $$2\pi r$$, "tổng" đó sẽ bằng $$2\pi$$ nhân với "tổng" các đoạn thẳng độ dài từ $$0$$ tới $$R$$ được xếp liên tiếp nhau — tạo thành một tam giác vuông có hai cạnh góc vuông là $$R$$ và $$2\pi R$$ (hay tam giác vuông cân cạnh $$R$$ nhân thêm $$2\pi$$). Diện tích tam giác vuông cân cạnh $$R$$ bằng $$\dfrac{R^2}{2}$$, từ đó ta suy ra diện tích hình tròn bằng $$2\pi \cdot \dfrac{R^2}{2} = \pi R^2$$.

![Các đường tròn đồng tâm trải thành tam giác vuông](/public/pi/tap3-so10/figures/archimedes-h2.svg)

**Diện tích mặt cầu.** Hãy xem xét một bài toán đơn giản hơn: tính diện tích xung quanh của hình trụ độ cao $$h$$ và bán kính đáy $$R$$. Sử dụng cách tiếp cận thứ hai, phần diện tích đó bằng "tổng" chu vi các đường tròn tạo nên mặt bên, và như vậy sẽ bằng $$2\pi R \times h$$.

Sau khi đã tính được diện tích mặt bên của hình trụ, chúng ta sử dụng phương pháp của Archimedes để tính diện tích mặt cầu. Ta chia mặt cầu bằng các lát cắt song song thành những vành đai có bề rộng vô cùng nhỏ. Do bề dày vô cùng nhỏ, mỗi lát cắt có thể coi gần giống bề mặt xung quanh của một "hình trụ cong" với hai đáy là hai hình tròn có bán kính xấp xỉ nhau là $$r$$, nên diện tích xung quanh của lát cắt xấp xỉ bằng $$2\pi r \times \lvert AB \rvert$$.

![Mô phỏng hai chiều một lát cắt của mặt cầu](/public/pi/tap3-so10/figures/archimedes-h4-5.svg)

Gọi $$C$$ là hình chiếu của $$A$$ trên $$BB'$$. Khi $$A$$ và $$B$$ rất gần nhau, tia $$BA$$ gần như vuông góc với bán kính $$BO$$, do đó hai tam giác $$ABC$$ và $$BOB'$$ gần đồng dạng, suy ra:

$$\frac{AC}{r} \approx \frac{AB}{R} \implies \frac{A'B'}{r} \approx \frac{AB}{R} \implies r \times AB \approx R \times A'B'.$$

Vì diện tích mặt cầu bằng tổng diện tích mặt bên của các lát cắt, tức bằng tổng các thành phần $$2\pi r \times AB$$, ta nhận được diện tích mặt cầu bằng tổng các thành phần $$2\pi R \times A'B'$$. Vì tổng độ dài các đoạn $$A'B'$$ bằng $$2R$$, diện tích mặt cầu bằng:

$$2\pi R \times 2R = 4\pi R^2.$$

*Câu hỏi.* Vì sao ta không nên xấp xỉ cung tròn $$AB$$ bằng khoảng cách $$\lvert A'B' \rvert$$?

**Thể tích hình cầu.** Sau khi đã tính được diện tích mặt cầu, ta có thể dễ dàng tính ra thể tích hình cầu bằng cách sử dụng đa diện ngoại tiếp hình cầu với số đỉnh tiến ra vô cùng lớn. Chia đa diện thành rất nhiều hình chóp nhỏ có đỉnh là tâm hình cầu và đường cao bằng bán kính $$R$$. Vì thể tích mỗi hình chóp bằng $$\dfrac{1}{3}$$ đường cao nhân với diện tích đáy, thể tích đa diện bằng $$\dfrac{1}{3}R$$ nhân với diện tích đa diện. Cho số đỉnh tiến tới vô cùng, thể tích hình cầu bằng:

$$V = \frac{1}{3}R \cdot 4\pi R^2 = \frac{4}{3}\pi R^3.$$

Ta cũng có thể hình dung giống như cách "phình" một mặt cầu từ tâm cho tới bán kính $$R$$: thể tích hình cầu bằng "tổng" các diện tích $$4\pi r^2$$ với $$r$$ từ $$0$$ tới $$R$$, tức bằng $$4\pi$$ nhân với diện tích dưới đồ thị parabol $$y = r^2$$ trên đoạn $$[0; R]$$.

![Đoạn parabol cắt bởi đường thẳng](/public/pi/tap3-so10/figures/archimedes-h6.svg)

![Diện tích dưới đồ thị parabol y = r^2](/public/pi/tap3-so10/figures/archimedes-h7.svg)

Vì thể tích hình cầu là $$\dfrac{4}{3}\pi R^3$$, phần diện tích dưới parabol $$y = r^2$$ từ $$0$$ đến $$R$$ có giá trị đúng bằng $$\dfrac{R^3}{3}$$ — một kết quả nổi tiếng của Archimedes về cầu phương parabol!

**Thể tích hình trụ tròn xoay.** Lấy "tổng" diện tích các hình tròn xếp chồng lên nhau, ta nhận được thể tích hình trụ chiều cao $$h$$ và bán kính đáy $$R$$ bằng $$\pi R^2 \times h$$. Với một hình trụ ngoại tiếp một mặt cầu bán kính $$r$$, chiều cao hình trụ bằng $$2r$$ và bán kính đáy bằng $$r$$, nên thể tích hình trụ bằng $$\pi r^2 \times 2r = 2\pi r^3$$, còn diện tích toàn phần bằng $$2\pi r \cdot 2r + 2\pi r^2 = 6\pi r^2$$.

Ta nhận được kết quả của Archimedes trong tác phẩm *Hình cầu và hình trụ*: *"Một hình trụ có đáy bằng đường tròn lớn của một hình cầu, và độ cao bằng đường kính hình cầu này, thì thể tích bằng ba lần một nửa hình cầu, và diện tích toàn phần hình trụ cũng bằng ba lần một nửa diện tích mặt cầu đó."* Archimedes đã tự hào về kết quả này tới mức ông di chúc lại rằng trên bia mộ của ông sẽ khắc hình một hình cầu nội tiếp trong một hình trụ.

![Hình cầu nội tiếp trong hình trụ](/public/pi/tap3-so10/figures/archimedes-h8.svg)

Các chứng minh chặt chẽ về mặt toán học của Archimedes sử dụng phương pháp đòn bẩy (moment) và phương pháp "vét cạn" — tiền thân của phép tính vi phân và tích phân mà sau này sẽ được xây dựng bởi Newton ($$1643 - 1727$$) và Leibniz ($$1646 - 1716$$) trong thế kỷ 17, tiếp nối qua Cavalieri, Galilei và được chặt chẽ hóa dưới thời Cauchy ($$1789 - 1857$$).

Để kết thúc, trong suốt cả bài ta tin rằng tỷ lệ giữa chu vi và đường kính của mọi hình tròn là hằng số $$\pi$$. Mệnh đề này thực chất tương đương với tiên đề về đường thẳng song song của Euclid. Trên những bề mặt không thỏa mãn tiên đề Euclid — chẳng hạn mặt cầu nơi các "đường thẳng" là đường tròn lớn — nếu xét "hình tròn" tâm ở Bắc Cực có bán kính bằng một phần tư chu vi đường tròn lớn (tức nửa mặt cầu Bắc, đường biên là xích đạo), ta thấy diện tích của nó nhỏ hơn $$\pi$$ nhân với bình phương bán kính. Nhờ phép đo đạc cẩn thận như vậy, một nhà toán học dù không ra ngoài không gian vẫn có thể nhận ra mình đang sống trên một bề mặt có độ cong Gauss dương.
