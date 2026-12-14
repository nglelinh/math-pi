---
layout: pi_article
issue_slug: "tap5-so04"
volume: 5
issue: "4"
year: 2021
slug: "mot-so-bai-toan-dung-hinh-va-quy-tich-lien-quan-den-cac-duong-conic-cua-van-schooten"
section: "Học cùng Pi"
title: "Một số bài toán dựng hình và quỹ tích liên quan đến các đường conic của Van Schooten"
author: "Nguyễn Hoàng Vũ"
pages: "30-34"
lang: vi
permalink: /pi/tap5-so04/mot-so-bai-toan-dung-hinh-va-quy-tich-lien-quan-den-cac-duong-conic-cua-van-schooten/
---

*Nguyễn Hoàng Vũ* (Viện Sinh thái và Môi trường Đông Dương)

*Việc giảng dạy về các đường conic trong chương trình toán phổ thông thường nặng về biến đổi đại số và học sinh ít thấy được khía cạnh hình học của các đường này. Trong bài này, Tạp chí Pi sẽ đưa đến cho bạn đọc, nhất là giáo viên và học sinh, một cách nhìn khác về các đường conic thông qua các bài toán của nhà toán học Van Schooten.*

## 1. Mở đầu

Nhà toán học người Hà Lan, Frans van Schooten (1615 – 1660) được biết đến nhờ việc dịch bản thảo “Hình học” của Descartes sang tiếng Latin kèm theo chú giải chi tiết, giúp cho nhiều người tiếp cận được với hình học giải tích. Nếu như trong hình học cổ điển, bài toán được coi là giải xong nếu ta có thể dựng được một kết quả sử dụng thước thẳng và compa, thì với Descartes, các đường conic (ellipse, hyperbol, parabol) cũng có thể được sử dụng như là lời giải của các bài toán hình học. Vậy liệu có thể thiết kế được một dụng cụ có thể giúp ta vẽ chúng một cách liên tục hay không? Trong cuốn sách *De organica conicarum sectionum in plano descriptione, tractatus* của mình, Van Schooten đã đưa ra các thiết kế của nhiều công cụ khác nhau giúp vẽ các đường conic. Chúng ta hãy cùng tìm hiểu các thiết kế này với những bài toán dựng hình và quỹ tích độc đáo đằng sau chúng.

## 2. Các công cụ vẽ ellipse

Nói đến vẽ ellipse, công cụ đầu tiên mà người ta nghĩ ngay đến chính là sợi dây thừng. Dựa trên tính chất tổng khoảng cách từ mỗi điểm trên ellipse đến hai tiêu điểm là không đổi, khi ta chốt cố định hai đầu sợi dây, rồi kéo căng dây và di chuyển bút chì, quỹ đạo mà ta vạch được sẽ là một ellipse (Hình 1).

![Hình 1. Vẽ ellipse bằng sợi dây thừng – minh họa của Van Schooten](/public/pi/tap5-so04/figures/fig14-hinh1-ellipse-day.svg)

*Hình 1. Vẽ ellipse bằng sợi dây thừng – minh họa của Van Schooten.*

Cũng dựa trên tính chất này, Van Schooten còn đưa ra hai công cụ vẽ ellipse khác như trong Hình 2. Trường hợp ở Hình 2a tương đối đơn giản. Do $$E$$ nằm ở trên đường chéo của hình thoi $$IOGP$$ nên ta luôn có $$IE = EG$$ do tính đối xứng. Khi điểm $$E$$ di chuyển, dù góc của hình thoi có thay đổi, tính chất này luôn đúng và $$IE + EH = HE + EG = HG = \text{const}$$. Do đó quỹ đạo của điểm $$E$$ là một ellipse.

![Hình 2a và 2b. Một số công cụ vẽ ellipse của Van Schooten dựa trên Hình 1](/public/pi/tap5-so04/figures/fig15-hinh2a-2b-ellipse.svg)

*Hình 2a, 2b. Một số công cụ vẽ ellipse của Van Schooten dựa trên Hình 1.*

> **Bài tập**
>
> 1. Trong Hình 2b, $$FG = HI$$, $$IF = GH$$.
>    a) Chứng minh $$IHFG$$ là một hình thang cân.
>    b) Chứng minh $$IE = EG$$, $$HE = EF$$.
>    c) Chứng minh tổng $$IE + HE$$ là không đổi.
> 2. Tính độ dài các bán trục của các quỹ tích ellipse trong Hình 2a và Hình 2b.

Một dạng công cụ thứ hai được Van Schooten thiết kế dựa trên cách vẽ ellipse dùng thước thẳng trượt trong một góc vuông (Hình 3). Cách vẽ này được cho là có từ thời Hy Lạp cổ đại, có thể là của Archimedes hoặc Proclus.

![Hình 3 và Hình 4. Vẽ ellipse dùng thước trượt trong góc vuông và công cụ gọn hơn](/public/pi/tap5-so04/figures/fig16-hinh3-4-thuoc-truot.svg)

*Hình 3. Vẽ ellipse dùng thước trượt trong góc vuông – minh họa của Van Schooten. Hình 4. Công cụ vẽ ellipse của Van Schooten dựa trên cách vẽ trong Hình 3.*

Khi cho hai đầu của thước thẳng trượt trên hai cạnh tương ứng của góc vuông (trong Hình 3, $$D$$ trượt trên cạnh $$AK$$, $$C$$ trượt trên cạnh $$AG$$), quỹ tích của điểm $$E$$ sẽ cho ta một ellipse. Thật vậy, đặt $$CE = a$$, $$DE = b$$, $$\angle ADE = \phi$$, ta có thể dễ dàng chứng minh được $$\sin\phi = \frac{y}{b}$$, $$\cos\phi = \frac{x}{a}$$ với $$(x, y)$$ là tọa độ của $$E$$. Do đó $$\left(\frac{x}{a}\right)^2 + \left(\frac{y}{b}\right)^2 = 1$$. Quỹ tích ellipse của $$E$$ có độ dài hai bán trục bằng với $$CE$$ và $$DE$$. Ta cũng có thể làm cho công cụ vẽ trở nên gọn hơn như Van Schooten đã làm trong Hình 4.

> **Bài tập**
>
> 3. Trong Hình 4, hai thanh $$AB$$ và $$BD$$ có độ dài bằng nhau. $$BD$$ kéo dài sẽ cắt tia $$AP$$ tại $$C$$.
>    a) Chứng minh $$CD = 2AB = \text{const}$$.
>    b) Dùng kết quả ở Hình 3 để chứng minh quỹ tích của $$E$$ là một ellipse.
>    c) Tính độ dài các bán trục của quỹ tích ellipse trong Hình 4.
>    d) Dùng hệ trục tọa độ, tính tọa độ của điểm $$E$$ theo các độ dài $$BD$$, $$EB$$ và góc $$\phi = \angle BAD$$ rồi kiểm tra lại $$E$$ nằm trên một ellipse.

Trong trường hợp điểm $$E$$ nằm ngoài đoạn $$CD$$ nhưng khoảng cách $$CE$$ và $$DE$$ cũng không đổi, quỹ tích của điểm $$E$$ khi hai điểm $$C, D$$ trượt trên hai cạnh của góc vuông cũng là một ellipse (Hình 5). Một công cụ tương tự như trong Hình 4 dựa trên cách vẽ này được minh họa trong Hình 6.

![Hình 5 và Hình 6. Thước trượt với E nằm ngoài đoạn CD](/public/pi/tap5-so04/figures/fig17-hinh5-6-ngoai-doan.svg)

*Hình 5. Thước trượt trong Hình 3 với điểm $$E$$ nằm ngoài đoạn $$CD$$ – minh họa của Van Schooten. Hình 6. Thước vẽ ellipse dựa trên kết quả trong Hình 5.*

> **Bài tập**
>
> 4. Trong Hình 5, đặt $$CE = a$$, $$ED = b$$, $$\angle ACD = \phi$$. Tọa độ của $$E$$ là $$(x, y)$$.
>    a) Chứng minh $$\sin\phi = \frac{x}{a}$$, $$\cos\phi = \frac{y}{b}$$.
>    b) Chỉ ra $$\left(\frac{x}{a}\right)^2 + \left(\frac{y}{b}\right)^2 = 1$$.
>    c) Quỹ tích của điểm $$E$$ là hình gì?
> 5. Trong Hình 6, $$A$$ được chốt cố định, $$B$$ là khớp nối, $$D$$ di chuyển trên thanh ngang; $$B, D, E$$ thẳng hàng. Biết $$AB = BD$$.
>    a) Đường thẳng $$BE$$ cắt trục thẳng đứng tại $$C$$. Chứng minh $$CE$$ có độ dài không thay đổi.
>    b) Dùng kết quả ở Hình 5 và câu a để chứng minh quỹ tích của $$E$$ là một ellipse.
>    c) Tính độ dài các bán trục của quỹ tích ellipse trên.
>    d) Dùng hệ trục tọa độ, tính tọa độ của điểm $$E$$ theo các độ dài $$AB, BE$$ và $$\phi = \angle BAD$$ rồi kiểm tra lại $$E$$ nằm trên một ellipse.

Ta hãy kết thúc phần này với một định lí của Van Schooten như sau:

*Cho một tam giác $$ABC$$ với độ dài các cạnh được giữ không đổi (tức hình dạng của tam giác không thay đổi). Hai đỉnh $$A, B$$ lần lượt trượt trên hai cạnh của một góc đỉnh $$S$$ (có độ lớn bất kì). Khi đó quỹ tích của đỉnh $$C$$ là một ellipse.*

![Hình 7a. Chứng minh hình học cho định lí của Van Schooten](/public/pi/tap5-so04/figures/fig18-hinh7-dinh-ly-van-schooten.svg)

*Hình 7a. Chứng minh hình học cho định lí của Van Schooten.*

*Chứng minh:* Vẽ đường tròn ngoại tiếp tam giác $$ABS$$ có tâm là $$M$$. Đường thẳng $$MC$$ cắt đường tròn này tại hai điểm $$P$$ và $$Q$$ như trong hình. Khi $$A, B$$ di chuyển, góc $$\angle ASB$$ không thay đổi nên góc $$\angle AMB$$ cũng không thay đổi (bằng hai lần góc kề bù với góc $$\angle ASB$$). Do góc $$\angle AMB$$ và độ dài dây cung $$AB$$ không đổi, bán kính đường tròn tâm $$M$$ cũng không đổi khi $$A, B$$ di chuyển. Do đó, khi $$A, B$$ di chuyển, thì điểm $$M$$ vẫn là cố định so với tam giác $$ABC$$. Cho nên $$P$$ và $$Q$$ thay đổi vị trí so với $$S$$ nhưng các cung $$AP$$ và $$AQ$$ có độ dài không đổi. Vì vậy, các góc $$\angle ASP$$ và $$\angle ASQ$$ cũng có độ lớn không thay đổi khi $$A, B$$ di chuyển. Có nghĩa là, khi $$A, B$$ di chuyển trên các cạnh cố định thì hai điểm $$P$$ và $$Q$$ cũng di chuyển trên hai tia cố định. Do $$PQ$$ là đường kính nên $$SP$$ vuông góc với $$SQ$$. Và $$C$$ nằm trên $$PQ$$ nên $$PC$$ và $$QC$$ có độ dài không đổi. Bài toán quy về trường hợp ở Hình 3 hoặc Hình 5 (tùy theo hình dạng của tam giác $$ABC$$). Vậy ta chứng minh được rằng quỹ đạo của $$C$$ là một ellipse.

Chứng minh trên cũng đúng khi tam giác bị suy biến (đỉnh thứ ba nằm trên đường thẳng chứa hai đỉnh di chuyển). Tức là khi hai đầu của một đoạn thẳng trượt trên hai cạnh của một góc có độ lớn bất kỳ thì quỹ đạo của bất kỳ điểm nào trên đường thẳng chứa hai đầu của đoạn thẳng này cũng là một ellipse.

> **Bài tập**
>
> 6. Cho một đoạn thẳng $$AC$$ quay quanh điểm $$B$$ nằm trên đoạn thẳng này và ở giữa $$A$$ và $$C$$. Từ $$A$$ kẻ đường thẳng song song với trục thẳng đứng ($$EE'$$); từ $$C$$ kẻ đường thẳng song song với trục nằm ngang ($$DD'$$). Hai đường thẳng này cắt nhau tại $$P$$. Ta cần chứng minh rằng khi thanh quay thì quỹ đạo của $$P$$ là một ellipse. Đặt $$AB = a$$, $$BC = b$$, $$\angle ABN = \phi$$, tọa độ của $$P$$ là $$(x, y)$$.
>
> ![Hình minh họa Bài tập 6](/public/pi/tap5-so04/figures/fig19-bai-tap-6.svg)
>
>    a) Chứng minh $$\sin\phi = \frac{y}{b}$$, $$\cos\phi = \frac{x}{a}$$.
>    b) Chỉ ra $$\left(\frac{x}{a}\right)^2 + \left(\frac{y}{b}\right)^2 = 1$$ và cho biết quỹ tích của $$P$$ là hình gì?

## 3. Các công cụ vẽ parabol và hyperbol

Ta hãy xét công cụ vẽ hình parabol của Van Schooten trong Hình 8a. Công cụ này được thiết kế dựa theo định nghĩa hình học của parabol: các điểm trên parabol sẽ cách đều một đường thẳng và một tiêu điểm. Thật vậy, như trong Hình 8b, mỗi điểm $$D$$ trên parabol sẽ cách đều đường thẳng $$EG$$ và điểm $$B$$ ($$DG = DB$$).

![Hình 8b. Tính chất hình học của parabol](/public/pi/tap5-so04/figures/fig20-hinh8-parabol.svg)

*Hình 8. Minh họa của Van Schooten về tính chất hình học của parabol.*

Trong công cụ ở Hình 8a, khi $$G$$ di chuyển trên thanh ngang thì điểm $$D$$ di chuyển trên thanh $$DI$$ vuông góc với $$EG$$. Do $$BHGF$$ luôn là hình thoi, $$D$$ nằm trên đường kéo dài của đường chéo $$HF$$ nên do tính đối xứng, $$BD = DG$$. Do đó, quỹ tích của $$D$$ là một parabol theo như định nghĩa trong Hình 8b.

> **Bài tập**
>
> 7. Trong mặt phẳng tọa độ, lấy các điểm $$M(x, y)$$, $$F(x_0, y_0)$$ và đường thẳng $$d: y = a$$.
>    a) Tính khoảng cách từ $$M$$ đến đường thẳng $$d$$ và khoảng cách $$MF$$.
>    b) Chỉ ra rằng để hai khoảng cách trên bằng nhau, $$M$$ phải nằm trên một parabol.
>    c) Tính các tham số của parabol ở câu b.

Để vẽ hyperbol, các công cụ của Van Schooten đều được thiết kế dựa trên định nghĩa hình học: mỗi điểm trên hyperbol có hiệu hai khoảng cách đến hai tiêu điểm là không đổi. Bạn đọc có thể dễ dàng nhận ra điểm này ở các công cụ trong Hình 9.

> **Bài tập**
>
> 8. Hãy giải thích cơ chế hoạt động của các công cụ vẽ hyperbol trong Hình 9. Có thể liên hệ lại cơ chế hoạt động của các công cụ ở Hình 2.

## 4. Lời kết

Tác giả hy vọng rằng những bài toán trình bày ở các phần trên sẽ giúp cho các thầy cô và các bạn học sinh cảm thấy hứng thú hơn khi dạy và học về các đường conic. Bạn đọc là giáo viên có thể sử dụng những phần mềm như Geogebra để biểu diễn quỹ tích khi minh họa về các đường conic. Một số chủ đề khác liên quan đến các đường conic cũng sẽ được trình bày trong những số tiếp theo của Pi.

## Tài liệu tham khảo

- Dorrie, H. (1965). *100 great problems of elementary mathematics*. Dover Publications.
- Easton, J. B. (1965). A Historical Note on a Problem in This Monthly. *The American Mathematical Monthly*, Vol. 72, No. 1, 53–56.
- Maanen, J. V. (1992). Seventeenth Century Instruments for Drawing Conic Sections. *The Mathematical Gazette*, Vol. 76, No. 476, 222–230.
- Ostermann, A., & Wanner, G. (2012). *Geometry by Its History*. Springer.
- Wetzel, J. E. (2010). An ancient elliptic locus. *The American Mathematical Monthly*, Vol. 117, No. 2, 161–167.
