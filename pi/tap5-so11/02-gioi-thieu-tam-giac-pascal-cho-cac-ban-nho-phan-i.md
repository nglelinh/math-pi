---
layout: pi_article
issue_slug: "tap5-so11"
section: "Toán của Bi"
title: "Giới thiệu Tam giác Pascal cho các bạn nhỏ (Phần I)"
author: "Phan Thanh Hồng, Nguyễn Thị Nhung"
pages: "8-11"
lang: vi
permalink: /pi/tap5-so11/gioi-thieu-tam-giac-pascal-cho-cac-ban-nho-phan-i/
---

**Phan Thanh Hồng – Nguyễn Thị Nhung**[^1]

Các em có biết tam giác dưới đây không? Một số bạn hẳn đã nhận ra đó là tam giác Pascal (tam giác này được đặt tên theo tên nhà toán học người Pháp Blaise Pascal (1623 – 1662)). Trong bài viết này, chúng ta cùng tìm hiểu về tam giác này thông qua một số bài toán nhé.

![Hình 1](/public/pi/tap5-so11/figures/fig04-tam-giac-pascal-mau.svg)

*Hình 1.*

## Bài toán đếm số đường về nhà

**Bài toán 1:** Khuê, Lâm, Minh, Ngọc, Oanh, Phương, Quang học cùng trường tiểu học trong khu phố của các bạn. Dưới đây là sơ đồ khu phố: Trường tiểu học được đánh dấu bằng ngôi sao màu đỏ và nhà của các bạn được đánh dấu bằng các chấm tròn màu xanh, được ký hiệu bởi các chữ cái $$K, L, M, N, O, P, Q$$. Bao giờ cũng thế cứ tan học các bạn sẽ trở về nhà thật nhanh trên đường đi ngắn nhất. Hôm nay, trong lúc nói chuyện với nhau, Minh bảo: “Tớ có rất nhiều cách đi từ trường về nhà”. Khuê thì nói “Lâu nay tớ chỉ đi mỗi một đường”. Ngọc trả lời: “Tớ mới có nhiều nhất”. Vậy ai có nhiều đường về nhà nhất nhỉ?

![Hình 2](/public/pi/tap5-so11/figures/fig05-so-duong-ve-nha-1.svg)

*Hình 2.*

![Hình 3](/public/pi/tap5-so11/figures/fig06-so-duong-ve-nha-huong.svg)

*Hình 3.*

Chúng ta nhận thấy rằng để về nhà bằng đường ngắn nhất thì tại những điểm giao cắt, các bạn chỉ đi theo một trong hai hướng mũi tên màu đỏ (như Hình 3) mà không đi ngược lại. Chẳng hạn, bạn Linh đang ở điểm vị trí chấm tròn màu đỏ sẽ về nhà theo đường màu đỏ chứ không đi theo đường màu tím.

Từ trường, Linh có thể đi theo hướng $$X$$ tới điểm giao cắt rồi tiếp tục theo hướng này $$4$$ lần nữa, đi tiếp theo hướng $$Y$$ tới điểm giao cắt, là về đến nhà.

![Hình 4](/public/pi/tap5-so11/figures/fig07-duong-di-linh.svg)

*Hình 4.*

Bây giờ ta sẽ đếm xem mỗi bạn có bao nhiêu con đường từ trường về nhà, nhớ là các bạn luôn đi đường ngắn nhất nhé.

Do sơ đồ đối xứng nên ta chỉ cần đếm số đường đi cho các bạn Khuê, Linh, Minh, Ngọc.

Một cách tự nhiên ta có thể nghĩ ngay đến là ta vẽ vào sơ đồ những lựa chọn của Linh, chẳng hạn như trong Hình 5.

![Hình 5](/public/pi/tap5-so11/figures/fig08-lua-chon-linh.svg)

*Hình 5.*

Các em hãy vẽ thêm vào Hình 5 xem Linh có mấy đường về nhà nhé. Có $$6$$ cách phải không? Nhưng cách này sẽ không hiệu quả vì các đường sẽ ngày càng nhiều và khó phân biệt. Thế đây chưa phải là cách đếm tốt rồi.

Ta sẽ cùng thử cách khác, đó là liệt kê. Trước hết để tiện cho việc mô tả con đường của các bạn chúng ta ký hiệu $$X$$ để chỉ đoạn đường theo hướng $$X$$ cho đến khi gặp điểm giao cắt đầu tiên, ký hiệu $$Y$$ để chỉ đoạn đường theo hướng $$Y$$ cho đến khi gặp điểm giao cắt đầu tiên. Khi đó ta có thể mô tả đường đi bằng hai ký hiệu này thay cho việc vẽ đường đi trên bản đồ như trên. Chẳng hạn, đường đi của Linh trong Hình 4 được mô tả bởi: $$XXXXXY$$. Ta có thể nói rằng $$XXXXXY$$ là một “đường đi” về nhà Linh.

Bây giờ ta liệt kê các lựa chọn của Minh. Các em có nhận thấy những “đường đi” để về nhà Minh đều có $$6$$ chữ cái, trong đó có $$2$$ chữ $$Y$$ và $$4$$ chữ $$X$$ (ứng với $$2$$ lần đi theo hướng $$Y$$, $$4$$ lần đi theo hướng $$X$$)? Điều này là do tại mỗi điểm giao cắt (chấm màu đỏ trên bản đồ mô tả như Hình 6) Minh cần chọn rẽ theo hướng $$X$$ hoặc $$Y$$ và di chuyển đến điểm giao cắt tiếp theo. Trong hình vẽ minh họa bên dưới ta đánh số các đường màu vàng gọi là đường chéo, đánh số các đường nét đứt màu đen gọi là hàng ngang. Mỗi lần đi theo hướng $$Y$$, Minh sẽ đến đường chéo màu vàng lớn hơn. Nếu theo hướng $$X$$, Minh vẫn đi tiếp trên đường chéo hiện tại. Trong cả hai trường hợp Minh đều sẽ đến hàng ngang lớn hơn. Để về nhà, Minh xuất phát từ trường trên đường chéo số $$1$$ và sẽ kết thúc ở đường chéo số $$3$$, nghĩa là bạn ấy di chuyển chính xác $$2$$ lần theo hướng $$Y$$. Và như vậy, số lần rẽ theo hướng $$X$$ của Minh là $$6 - 2 = 4$$.

![Hình 6](/public/pi/tap5-so11/figures/fig09-duong-cheo-hang-ngang.svg)

*Hình 6.*

Ta liệt kê những lựa chọn của Minh như sau:

$$YYXXXX, YXYXXX, YXXYXX, YXXXYX, YXXXXY,$$  
$$XYYXXX, XYXYXX, XYXXYX, XYXXXY,$$  
$$XXYYXX, XXYXYX, XXYXXY,$$  
$$XXXYYX, XXXYXY,$$  
$$XXXXYY.$$

Vậy số đường về nhà Minh là: $$5 + 4 + 3 + 2 + 1 = 15$$.

Bây giờ để đếm đường về nhà Ngọc. Ta có thể thực hiện chiến thuật tương tự nhưng các bạn thấy đấy: liệt kê thật là dài và nếu khu phố của các bạn rộng hơn và rộng hơn nữa thì việc này sẽ thật tốn thời gian. Ta muốn tìm một cách đếm hiệu quả hơn cách liệt kê nói trên. Xét bài toán đếm số đường đến một ngôi nhà bất kỳ trong sơ đồ! Có bạn nào nghĩ như vậy sẽ phức tạp hơn cả bài toán đếm số đường về nhà bạn Ngọc không? Ta cùng xem nhé.

Để giải bài toán này, ta hãy bắt đầu bằng những sơ đồ nhỏ. Chẳng hạn, ta xét sơ đồ sau với chỉ $$3$$ ngôi nhà của $$3$$ bạn $$A, B, C$$.

![Hình 7](/public/pi/tap5-so11/figures/fig10-so-do-3-nha.svg)

*Hình 7.*

Ta dễ dàng đếm được có $$1$$ đường về nhà $$A$$, $$2$$ đường về nhà $$B$$, $$1$$ đường về nhà $$C$$. Tiếp tục xét sơ đồ lớn hơn với $$4$$ ngôi nhà $$A, B, C$$ và $$D$$.

![Hình 8](/public/pi/tap5-so11/figures/fig11-so-do-4-nha.svg)

*Hình 8.*

Ta vẫn thấy có $$1$$ đường về nhà $$A$$ và nhà $$D$$. Để về nhà $$B$$ cần đến vị trí màu đỏ sau đó rẽ trái hoặc đến vị trí cam rồi rẽ phải và ngoài ra không có cách nào khác. Như vậy số đường đến $$B$$ bằng $$1 + 2 = 3$$. Điều này cũng xảy ra ở những vị trí khác: Số đường dẫn tới một điểm giao cắt không ở phía rìa trái hay phải của bản đồ đều có thể tính bằng cách lấy tổng số đường tới hai điểm giao cắt ngay phía trên của nó. Vậy ta sẽ tìm được số đường về một ngôi nhà bất kỳ bằng cách điền vào các ô của tam giác trong Hình 9.

![Hình 9](/public/pi/tap5-so11/figures/fig12-tam-giac-duong-di.svg)

*Hình 9.*

Quay trở lại bài toán ban đầu. Do nhà của các bạn ở hàng ngang thứ $$6$$ của tam giác, nên số đường về nhà của các bạn là:

| Bạn | Số đường |
| --- | :---: |
| Khuê | $$1$$ |
| Linh | $$6$$ |
| Minh | $$15$$ |
| Ngọc | $$20$$ |
| Oanh | $$15$$ |
| Phương | $$6$$ |
| Quang | $$1$$ |

Các con số trong Hình 9 tạo thành một tam giác gọi là *Tam giác Pascal*.

**Tam giác Pascal** *gồm hai cạnh bên là các số $$1$$, các số khác được tính theo quy tắc: mỗi số là tổng của hai số ở ngay bên trên nó.*

Các em hãy viết tiếp các dòng tiếp theo vào tam giác trên nhé. Mỗi lần chúng ta điền tiếp, tam giác sẽ mở rộng thêm. Bằng cách đó chúng ta có thể đếm được số đường từ trường về một ngôi nhà bất kỳ trong khu phố.

**Bài tập 1.** Em hãy đếm số đường đi từ trường về nhà bạn Tùng ở vị trí $$T$$ trong hình sau.

![Bài tập 1](/public/pi/tap5-so11/figures/fig13-bai-tap-1-nha-tung.svg)

## Đường chéo của tam giác Pascal

Bây giờ ta hãy nhìn vào đường chéo của tam giác bắt đầu từ số $$1$$: chẳng hạn đường chéo được tô màu vàng sau đây.

![Quy luật gậy khúc côn cầu](/public/pi/tap5-so11/figures/fig14-gay-khuc-con-cau.svg)

Ta tính tổng của những số liên tiếp xuất phát từ $$1$$: $$1 + 6 = 7$$, $$1 + 6 + 21 = 28$$, $$1 + 6 + 21 + 56 = 84$$, $$1 + 6 + 21 + 56 + 126 = 210$$, ... Nhận thấy tổng của những dãy này chính là số nằm bên phải phía dưới của số hạng cuối trong từng tổng đó (số $$210$$ màu đỏ ở phía dưới bên phải số $$126$$). Điều này có đúng cho những đường chéo khác không? Câu trả lời là kết quả này đúng với những đường chéo xuất phát từ số $$1$$ ở rìa phải. Còn đối với đường chéo xuất phát từ số $$1$$ ở rìa trái của tam giác, tổng sẽ là số ở vị trí bên trái phía dưới của số hạng cuối trong tổng (ví dụ $$45$$ màu xanh lá ở phía dưới bên trái của $$36$$). Quy luật này gọi là quy luật “gậy khúc côn cầu”.

**Bài toán 2:** Em hãy giải thích quy luật gậy khúc côn cầu.

Chúng ta xét đường chéo xuất phát từ số $$1$$, được tô màu vàng trên đây. Tổng hai số đầu tiên của dãy số này là $$1 + 6$$ cũng là tổng hai số $$6$$ và $$1$$ ở hàng ngang thứ $$7$$ của tam giác. Do hai số $$6$$ và $$1$$ này ở vị trí cạnh nhau trong cùng một hàng nên theo quy tắc của tam giác Pascal tổng của chúng là số ở vị trí ngay bên dưới của chúng. Bây giờ xét tổng ba số hạng đầu tiên của dãy là $$1 + 6 + 21$$, do tổng của $$1 + 6$$ là $$7$$ mà $$21$$ và $$7$$ lại ở cạnh nhau trên cùng hàng nên tổng của chúng là số $$28$$ ở hàng dưới (vẫn là do quy tắc của tam giác). Tiếp đó $$56$$ và $$28$$ lại ở cạnh nhau trên cùng hàng nên tổng $$1 + 6 + 21 + 56$$ là $$84$$. Cuối cùng, tương tự ta có $$1 + 6 + 21 + 56 + 126$$ chính là $$210$$. Toàn bộ tam giác của ta tuân theo quy tắc của tam giác Pascal nên quy luật gậy khúc côn cầu sẽ đúng cho bất kỳ đường chéo nào xuất phát từ $$1$$. Ngoài ra, do tính đối xứng, khi xuất phát từ số $$1$$ cùng hàng ngang ở rìa phải hay trái của tam giác, thì tổng của cùng số lượng những số đầu tiên trên hai đường chéo là bằng nhau.

**Bài tập 2.** Em hãy tính tổng $$8$$ số hạng đầu tiên của các số trong đường chéo thứ $$3$$ của tam giác.

## Các dòng của tam giác Pascal

**Bài toán 3.** Em hãy tính tổng các số trên mỗi dòng của tam giác Pascal.

Ta thực hiện tính tổng trên một số dòng đầu tiên của tam giác, kết quả được viết bên phải trong hình vẽ sau. Các em có nhận xét gì không?

$$\begin{array}{ccccccccc}
 & & & & 1 & & & & \longrightarrow 1 \\
 & & & 1 & & 1 & & & \longrightarrow 2 \\
 & & 1 & & 2 & & 1 & & \longrightarrow 4 \\
 & 1 & & 3 & & 3 & & 1 & \longrightarrow 8 \\
1 & & 4 & & 6 & & 4 & & 1 \longrightarrow 16 \\
\end{array}$$

*(và các dòng tiếp theo: dòng $$1, 5, 10, 10, 5, 1$$ có tổng $$32$$; dòng $$1, 6, 15, 20, 15, 6, 1$$ có tổng $$64$$).*

Hẳn là các em đều thấy tổng sẽ gấp đôi sau mỗi hàng. Liệu quy luật này có đúng cho những dòng kế tiếp không nhỉ?

Theo quy tắc của tam giác, mỗi số của dòng dưới mà không phải ở ngoài đường biên của tam giác là tổng của hai số của dòng trên. Khi thực hiện phép cộng các số ở dòng dưới ta tách mỗi số hạng không nằm ở biên thành tổng của hai số ở dòng trên, do vậy mỗi số của dòng trên đều xuất hiện hai lần trong tổng của dòng dưới. Do đó, tổng dòng dưới gấp đôi tổng của dòng ngay trên của nó.

![Hình 11](/public/pi/tap5-so11/figures/fig15-tong-dong-pascal.svg)

*Hình 11.*

**Bài tập 3.** Ở Hình 11 ta đã tính được tổng các số ở $$7$$ hàng đầu tiên của tam giác, các em hãy áp dụng quy luật về tổng trên các hàng ngang để tính tổng các số ở hàng thứ $$10$$ nhé.

Sau đây là một bài tập khó hơn một chút.

**Bài tập 4.** Em hãy tính tổng các số ở $$10$$ dòng đầu tiên của tam giác.

Các em hãy tìm hiểu thêm về tam giác Pascal để xem còn những điều gì thú vị về nó nhé.

## Tài liệu

*Math Circle by the Bay Topics for Grades 1 – 5*, L. Givental, M. Nemirovskaya, I. Zakharevich, American Mathematical Society, 2019.

[^1]: Đại học Thăng Long.
