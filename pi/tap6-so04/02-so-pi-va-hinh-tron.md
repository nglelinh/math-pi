---
layout: pi_article
issue_slug: "tap6-so04"
section: "Toán của Bi"
title: "Số Pi và hình tròn"
author: "Phan Thanh Hồng"
pages: "12–14"
lang: vi
permalink: /pi/tap6-so04/so-pi-va-hinh-tron/
---

# Số Pi và hình tròn

*Phan Thanh Hồng*

Trong khi việc tính chu vi, diện tích của hình vuông, hình chữ nhật, hình tam giác, ... tương đối dễ hiểu, việc tính những số đo này cho hình tròn đã khiến các nhà toán học thời cổ đại băn khoăn trong thời gian khá dài. Dường như tính “tròn trịa” của nó mang lại những thách thức không nhỏ!

Chúng ta hãy bắt đầu với bài toán tính chu vi hình tròn. Lấy một tấm bìa, các em hãy dùng compa vẽ lên đó một đường tròn. Để tìm chu vi hình tròn, ta hãy đặt tấm bìa lên một chiếc thước kẻ, đánh dấu vị trí tiếp xúc rồi lăn nó cho đến khi điểm tiếp xúc quay được đủ $$1$$ vòng. Chu vi hình tròn là độ dài đoạn $$AB$$ được minh họa trong hình vẽ sau.

![Đo chu vi hình tròn bằng cách lăn trên thước kẻ](/public/pi/tap6-so04/figures/fig09-lan-duong-tron.svg)

Bây giờ, ta gấp đôi bán kính hình tròn, thực hiện lại việc đo chu vi của hình tròn mới và so sánh kết quả với trường hợp đầu nhé.

Các em có nhận xét gì nào? Chu vi của hình tròn mới gấp đôi so với hình tròn cũ đúng không? Các em có thể thử thêm với hình tròn có đường kính gấp một số lần, chẳng hạn $$3, 4, \ldots$$ lần đường kính của hình tròn đã cho nữa nhé. Hẳn là các em đã đoán ra điều gì rồi phải không? Đúng thế, khi đường kính gấp lên $$k$$ lần chu vi sẽ gấp $$k$$ lần. Như vậy có nghĩa là tỷ số của chu vi hình tròn với đường kính của nó là một số cố định không phụ thuộc kích thước hình tròn!

![Khi đường kính gấp đôi thì chu vi cũng gấp đôi](/public/pi/tap6-so04/figures/fig10-gap-doi-duong-kinh.svg)

Ngược lại dòng thời gian, khoảng $$2000$$ năm trước công nguyên, người Babylon, Ai Cập và Trung Quốc một cách độc lập đã cùng đưa ra được nhận xét này. Sau này vào đầu thế kỉ 18 một nhà toán học tên là William Jones dùng $$\pi$$ để kí hiệu tỷ số trên, xuất phát từ $$\pi$$ là chữ cái đầu tiên trong chữ *“περιφέρεια”* của tiếng Hy Lạp và có nghĩa là “chu vi hình tròn”.

Từ đây ta có công thức tính chu vi hình tròn có bán kính $$r$$:

$$C = \pi \times 2 \times r.$$

Dường như, trong một thời gian dài không có thêm cải tiến nào cho việc tính xấp xỉ cũng như hiểu thêm về $$\pi$$. Sự kiện đột phá là phương pháp tính xấp xỉ của Archimedes, nhà bác học vĩ đại của Hy Lạp sống vào khoảng những năm $$250$$ TCN. Trong bài viết này ta sẽ tìm hiểu xem Archimedes đã tính xấp xỉ số $$\pi$$ và tính diện tích hình tròn như thế nào nhé.

Số $$\pi$$ gắn bó mật thiết với bài toán tính chu vi và diện tích hình tròn. Năm bài toán trong số những bài toán viết trên cuộn giấy Rhind có liên quan tới tính diện tích hình tròn, trong đó người ta xấp xỉ $$\pi$$ bằng một số gần bằng $$3$$ khi thực hiện việc tính toán.

*(Cuộn giấy Rhind: một cuộn giấy có nguồn gốc từ Ai Cập cổ, trên đó viết một số bài toán và cách giải chúng. Tên cuộn giấy được đặt theo tên nhà sưu tầm đồ cổ, Alexander Henry Rhind, người đã mua nó ở Ai Cập năm 1858.)*

## Xấp xỉ số $$\pi$$

Ý tưởng xấp xỉ của Archimedes xuất phát từ quan sát sau đây: Vẽ hai đa giác $$n$$ đỉnh, một đa giác nằm trong đường tròn, một đa giác chứa đường tròn bên trong. Nếu ta chọn đường tròn có đường kính bằng $$1$$ thì chu vi hình tròn chính là số $$\pi$$. Gọi chu vi các đa giác và hình tròn lần lượt là $$c_n, C_n$$ và $$C$$, khi đó:

$$c_n < C < C_n.$$

Chu vi đa giác màu đỏ $$<$$ chu vi hình tròn màu xanh lá $$<$$ chu vi đa giác màu xanh dương:

![Đa giác đều nội tiếp và ngoại tiếp đường tròn](/public/pi/tap6-so04/figures/fig11-da-giac-noi-ngoai-tiep.svg)

Nhận thấy khi tăng $$n$$ thì $$c_n, C_n$$ sẽ ngày càng gần $$C$$ tức ngày càng gần $$\pi$$. Như vậy, việc tính được diện tích của các đa giác sẽ giúp ta tính được gần đúng $$\pi$$. Hơn nữa, các đa giác càng nhiều đỉnh thì việc xấp xỉ càng chính xác. Archimedes lựa chọn các đa giác đều để thuận lợi hơn cho việc tính độ dài các cạnh của nó: Xuất phát từ tam giác đều rồi lục giác đều, ... và cuối cùng bằng những kiến thức hình học của mình, ông đã sử dụng đa giác đều có $$96$$ đỉnh và tìm được $$\pi$$ nằm giữa $$3 + 10/70$$ và $$3 + 10/71$$ ($$3{,}1408$$ và $$3{,}1429$$). Thật tuyệt!

Với những kiến thức sẽ được học ở các cấp học sau và với sự trợ giúp của máy tính, các em có thể tính được số $$\pi$$ nằm giữa những cặp giá trị trong bảng sau bằng cách dùng những đa giác đều tương tự như Archimedes đã dùng.

| Số cạnh đa giác ($$n$$) | $$c_n$$ | $$C_n$$ |
| :---: | :---: | :---: |
| $$3$$ | $$2{,}5981$$ | $$5{,}1962$$ |
| $$6$$ | $$3$$ | $$3{,}4641$$ |
| $$12$$ | $$3{,}1058$$ | $$3{,}2154$$ |
| $$24$$ | $$3{,}1326$$ | $$3{,}1596$$ |
| $$48$$ | $$3{,}1394$$ | $$3{,}1461$$ |
| $$96$$ | $$3{,}1410$$ | $$3{,}1427$$ |

Đến đây các em đã hiểu tại sao người ta lấy $$3{,}14$$ làm số xấp xỉ $$\pi$$ rồi phải không? Từ đây, ta cũng có công thức tính chu vi đường tròn như sau

$$C = 3{,}14 \times 2 \times r.$$

Sau Archimedes, nhiều nhà toán học tiếp tục tìm cách xấp xỉ $$\pi$$ bằng nhiều phương pháp khác nhau. Ngày nay với sự trợ giúp của máy tính chúng ta có thể xấp xỉ $$\pi$$ với độ chính xác rất cao.

## Diện tích hình tròn

Với ý tưởng tương tự, Archimedes xem xét cách tính diện tích của hình tròn có bán kính $$r$$. Ông chia nó ra thành nhiều mảnh bằng nhau. Diện tích của hình tròn là tổng diện tích những mảnh nhỏ đó.

![Chia hình tròn thành các mảnh bằng nhau](/public/pi/tap6-so04/figures/fig12-chia-hinh-tron.svg)

Nếu ta chia hình tròn thành $$4$$ mảnh và sau đó ta ghép chúng lại thì được hình sau. Ta có thể thấy ngay đường viền màu đỏ là nửa chu vi, đường màu xanh bằng bán kính $$r$$.

![Chia hình tròn thành 4 mảnh và ghép lại](/public/pi/tap6-so04/figures/fig13-ghep-4-manh.svg)

Trông nó thật lạ các em nhỉ! Ta thử tiếp bằng cách chia hình tròn thành $$8$$ phần (bằng cách chia đôi những mảnh nhỏ ở trên) và sau đó ghép lại.

![Chia hình tròn thành 8 mảnh và ghép lại](/public/pi/tap6-so04/figures/fig14-ghep-8-manh.svg)

Ta cũng quan sát thấy điều tương tự: đường màu đỏ là nửa chu vi và màu xanh là bán kính. Trông nó khá giống một hình bình hành phải không? Ta dùng kéo cắt hai đầu và ghép lại một lần nữa để được một hình trông khá giống một hình chữ nhật. Tương tự ta vẫn có đường màu đỏ có độ dài nửa chu vi hình tròn, bằng $$C/2$$, đường màu xanh có độ dài bằng bán kính $$r$$ như trên.

Ta tiếp tục cắt đôi mỗi mảnh và ghép lại theo cách tương tự. Các em có nhận xét gì về độ nhấp nhô của đường màu đỏ? Dường như càng ngày nó càng “thẳng” hơn. Tưởng tượng xem nếu ta cứ tiếp tục như thế thật lâu ta sẽ thu được hình càng ngày càng gần với một hình chữ nhật có một cạnh là $$C/2$$, cạnh còn lại là $$r$$. Quan sát thấy điều đó Archimedes kết luận rằng diện tích hình tròn chính là diện tích hình chữ nhật “lý tưởng” nói trên. Ý tưởng chia thật nhỏ và ghép lại này thật là hay!

![Hình chữ nhật lý tưởng có hai cạnh C/2 và r](/public/pi/tap6-so04/figures/fig15-hinh-chu-nhat-ly-tuong.svg)

Vậy ta thu được công thức tính diện tích hình tròn có bán kính $$r$$ là

$$S = \frac{C}{2} \times r = \pi \times r \times r \approx 3{,}14 \times r \times r.$$

Ý tưởng của Archimedes được sử dụng và phát triển trong nhiều lĩnh vực khác của toán học mà đáng chú ý nhất có lẽ là trong giải tích, một lĩnh vực toán học có rất nhiều ứng dụng trong thực tiễn.

## Tài liệu tham khảo

[1] R. L. Cooke, *“The history of mathematics”*, John Wiley & Sons, Inc, 2013.

[2] S. Strogatz, *“Infinite Powers How Calculus Reveals the Secrets of the Universe”*, Houghton Mifflin Harcourt Publishing Company, 2019.

[3] *Infinite Powers How Calculus Reveals the Secrets of the Universe* by Steven H. Strogatz (z-lib.org).pdf

[4] *How Archimedes showed that $$\pi$$ is approximately equal to 22/7*. DaminiD.B. and AbhishekDhar

[5] `http://www.ams.org/publicoutreach/feature-column/fc-2012-02`

[6] *From 0 to Infinity in 26 Centuries: The Extraordinary Story of Maths*
