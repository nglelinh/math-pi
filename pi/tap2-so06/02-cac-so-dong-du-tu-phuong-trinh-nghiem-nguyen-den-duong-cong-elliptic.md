---
layout: pi_article
issue_slug: "tap2-so06"
volume: 2
issue: 6
year: 2018
slug: "cac-so-dong-du-tu-phuong-trinh-nghiem-nguyen-den-duong-cong-elliptic"
section: "Toán học từ cổ điển đến hiện đại"
title: "Các số đồng dư: từ phương trình nghiệm nguyên đến đường cong elliptic (tiếp theo và hết)"
author: "Hà Huy Khoái"
pages: "9-12"
lang: vi
permalink: /pi/tap2-so06/cac-so-dong-du-tu-phuong-trinh-nghiem-nguyen-den-duong-cong-elliptic/
---

*Hà Huy Khoái*

## Phương trình nghiệm nguyên và đường cong đại số

Xét đường tròn với phương trình:

$$x^2 + y^2 = z^2.$$

Trong trường hợp bán kính $$z$$ là một số nguyên, điểm thuộc đường tròn với toạ độ nguyên $$(x, y)$$ trên mặt phẳng cho ta một nghiệm nguyên $$(x, y, z)$$ của phương trình, tức là một *bộ số Pythagore*. Bài toán tìm tất cả các bộ số Pythagore được trình bày trong hầu hết sách giáo khoa về Số học.

Nếu viết phương trình dưới dạng:

$$\left(\frac{x}{z}\right)^2 + \left(\frac{y}{z}\right)^2 = 1,$$

ta thấy bài toán tìm các điểm toạ độ nguyên trên đường tròn liên quan mật thiết đến bài toán tìm các nghiệm hữu tỷ của phương trình đại số.

Tập hợp các điểm với toạ độ $$(x, y)$$ thoả mãn phương trình đại số nào đó lập nên một đối tượng hình học, gọi là *đường cong đại số*. Chẳng hạn, các điểm toạ độ $$(x, y)$$ thoả mãn phương trình $$y = x^2$$ cho ta một parabol, $$xy = 1$$ cho ta một hyperbol.

Như vậy, bài toán tìm các nghiệm nguyên (hay nghiệm hữu tỷ) của một phương trình Điôphăng đại số có thể đưa về bài toán tìm những điểm toạ độ nguyên (hoặc hữu tỷ) trên một đường cong đại số. Ta thường gọi những điểm như vậy là *điểm nguyên* (hoặc *điểm hữu tỷ*).

Trong phần I của bài viết này, ta đã biết rằng, số $$n$$ là một số đồng dư khi và chỉ khi tồn tại $$x, y$$ hữu tỷ thoả mãn phương trình:

$$y^2 = x^3 - n^2 x. \tag{1}$$

Nói cách khác, $$n$$ là số đồng dư khi và chỉ khi đường cong đại số xác định bởi phương trình (1) có điểm hữu tỷ (khác các điểm tầm thường với $$y = 0$$).

Đường cong đang xét là một trường hợp riêng của lớp đường cong rất quan trọng trong toán học, gọi là *đường cong elliptic*. Đó là các đường cong bậc 3 cho bởi phương trình sau:

$$y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6, \tag{2}$$

ở đây, các hệ số là các phần tử của một *trường* nào đó, nhưng tạm thời, các bạn có thể xem chúng là những số thực.

Nhưng tại sao một đường cong với phương trình đơn giản như thế lại có vai trò quan trọng trong toán học? Câu trả lời nằm ở chỗ: trên đường cong đó, ta có thể định nghĩa phép toán “cộng” các điểm, như là làm phép cộng các số! Phép cộng này thoả mãn mọi tính chất thông thường của phép cộng: luật giao hoán, kết hợp. Nếu thêm vào đường cong một *điểm không*, ta lại có thể làm cả *phép trừ*. Như vậy thì làm việc với đường cong này chẳng khó gì hơn làm việc với các số nguyên. Chú ý rằng, đối với tập hợp các điểm trên đường tròn, không thể định nghĩa được một phép cộng các điểm với tính chất tốt như vậy.

Còn một điều kiện nữa, đường cong của chúng ta phải *trơn*, tức là có tiếp tuyến tại mọi điểm.

Để mô tả phép cộng trên đường cong elliptic cho bởi phương trình (2), ta sẽ không sa vào công thức chi tiết, mà thể hiện điều đó qua hình vẽ (đồ thị của đường cong).

Ta gọi đường cong đang xét là đường cong $$C$$. Chọn một điểm $$O$$ làm *điểm không* ($$O$$ có thể nằm trên đường cong, hoặc là điểm *tại vô cùng* — quy ước là nằm trên đường song song với trục tung, nhưng ở “xa vô tận”). Giả sử $$P, Q$$ là hai điểm trên đường cong $$C$$. Khi đó, đường thẳng nối $$P, Q$$ sẽ cắt đường cong tại một điểm thứ 3, ký hiệu là $$P * Q$$. (Khi tính $$P + P$$, tức là tính $$2P$$ thì đường nối hai điểm được thay bởi tiếp tuyến của đường cong tại $$P$$). Nối $$O$$ với $$P * Q$$, đường thẳng này lại cắt đường cong $$C$$ tại điểm khác nữa, mà ta xem là tổng hai điểm $$P, Q$$, tức là $$P + Q$$. Dễ thấy rằng, trong trường hợp điểm $$O$$ là điểm “ở vô hạn”, đường thẳng nối $$P * Q$$ với $$O$$ sẽ cắt đường cong $$C$$ tại điểm đối xứng với $$P * Q$$ qua trục hoành.

![Hình 1. Phép cộng các điểm trên C](/public/pi/tap2-so06/figures/elliptic-hinh-01-phep-cong.svg)

![Hình 2. Phép cộng các điểm trên C khi lấy điểm không tại vô hạn](/public/pi/tap2-so06/figures/elliptic-hinh-02-diem-o-vo-han.svg)

Bằng hình ảnh (vẽ các đường đã mô tả), dễ “chứng minh” được rằng, phép cộng các điểm vừa nêu trên thoả mãn tính chất giao hoán, kết hợp của phép cộng, trong đó điểm $$O$$ (hoặc “điểm ở vô hạn”) đóng vai trò điểm không (vì mọi điểm đều không đổi khi cộng với nó).

![Hình 3. Minh họa tính chất kết hợp](/public/pi/tap2-so06/figures/elliptic-hinh-03-ket-hop.svg)

Bây giờ giả sử $$C$$ là một đường cong elliptic. Điểm $$P(x, y)$$ trên $$C$$ được gọi là *điểm hữu tỷ* nếu $$x, y$$ là các số hữu tỷ. Ta ký hiệu tập hợp tất cả các điểm hữu tỷ trên $$C$$ là $$C(\mathbb{Q})$$.

Bằng cách thêm điểm $$O$$ ở vô cực vào $$C(\mathbb{Q})$$, $$(C(\mathbb{Q}), +)$$ là một nhóm với $$O$$ là phần tử đơn vị, và được gọi là *nhóm các điểm hữu tỷ trên $$C$$*. Những ai chưa làm quen với khái niệm nhóm, có thể hiểu đơn giản đó là một cấu trúc tương tự như tập hợp số nguyên với phép cộng và phép trừ.

Trên đây, ta đã mô tả đường cong elliptic trên trường số thực. Ứng dụng chủ yếu của đường cong elliptic trong Số học lại là các *đường cong elliptic trên trường hữu hạn*.

Những ai chưa làm quen với lý thuyết trường, cũng có thể hình dung đơn giản như sau. Giả sử $$p$$ là số nguyên tố. Khi đó, trên tập hợp các lớp đồng dư modulo $$p$$, ký hiệu qua $$\mathbb{F}_p$$, ta có thể đưa vào phép toán cộng, trừ, nhân, chia (do các số nhỏ hơn $$p$$ và khác 0 đều có nghịch đảo modulo $$p$$). Bằng các biến đổi sơ cấp (bạn đọc có thể dễ dàng làm được), phương trình (2), trong đó các hệ số đều nguyên, có thể đưa về dạng sau đây:

$$C : y^2 = f(x) = x^3 + ax^2 + bx + c. \tag{3}$$

Trừ ra một số hữu hạn số nguyên tố $$p$$, khi ta xét phương trình đường cong trong $$\mathbb{F}_p$$ (tức là thay cho các hệ số, ta lấy thặng dư dương modulo $$p$$ của chúng), ta vẫn được một đường cong trơn. Đường cong như thế gọi là *thu gọn* của $$C$$ trên $$\mathbb{F}_p$$. Ký hiệu:

$$a_p := p + 1 - \#C(\mathbb{F}_p),$$

trong đó $$\#C(\mathbb{F}_p)$$ là số điểm của đường cong elliptic $$C$$ trên $$\mathbb{F}_p$$ (tức là số nghiệm của phương trình (3) xét trên $$\mathbb{F}_p$$).

Ta định nghĩa *$$L$$-hàm* của đường cong $$C$$ bởi công thức sau:

$$L(C, s) := \prod \frac{1}{1 - a_p p^{-s} + p^{1-2s}},$$

trong đó, tích được lấy theo các số nguyên tố mà khi thu gọn, ta được đường cong elliptic trên $$\mathbb{F}_p$$ (nghĩa là chỉ trừ ra hữu hạn số nguyên tố), $$s$$ là biến phức.

Cho đến nay, giả thuyết nổi tiếng sau đây vẫn còn chưa được chứng minh (hay bác bỏ):

**Giả thuyết Birch và Swinnerton–Dyer:** *$$L(C, 1) = 0$$ nếu và chỉ nếu $$C$$ có vô hạn điểm hữu tỷ.*

## Đường cong elliptic và số đồng dư

Cho $$n$$ là một số nguyên dương không có ước chính phương khác 1 (số squarefree), và $$C_n$$ là một đường cong bậc ba được định nghĩa bởi:

$$y^2 = f(x) = x^3 - n^2 x. \tag{4}$$

$$C_n$$ là một đường cong elliptic.

Năm 1983, J. Tunnell đã có đóng góp xuất sắc vào bài toán số đồng dư, khi cho một tiêu chuẩn để số $$n$$ là số đồng dư, nếu thừa nhận giả thuyết Birch–Swinnerton–Dyer là đúng:

**Tiêu chuẩn Tunnell.** Giả sử $$n$$ là số nguyên dương không có ước chính phương khác 1, $$n$$ lẻ (tương ứng, chẵn). Nếu $$n$$ là số đồng dư thì ta có:

$$\#\{(x, y, z) \in \mathbb{Z}^3 : 2x^2 + y^2 + 8z^2 = n\} = 2\#\{(x, y, z) \in \mathbb{Z}^3 : 2x^2 + y^2 + 32z^2 = n\} \tag{5}$$

(tương ứng,

$$\#\left\{(x, y, z) \in \mathbb{Z}^3 : 4x^2 + y^2 + 8z^2 = \frac{n}{2}\right\} = 2\#\left\{(x, y, z) \in \mathbb{Z}^3 : 4x^2 + y^2 + 32z^2 = \frac{n}{2}\right\}). \tag{6}$$

Hơn thế nữa, nếu giả thuyết Birch–Swinnerton–Dyer đúng cho đường cong $$C_n$$ thì các điều kiện (5) và (6) là *điều kiện cần và đủ* để $$n$$ là số đồng dư.

Sau đây ta xét một số biến cố trong quá trình nghiên cứu bài toán số đồng dư.

Năm 1952, Heegner đã chứng minh rằng nếu $$p$$ là số nguyên tố và $$p \equiv 5 \text{ hoặc } 7 \pmod{8}$$ thì $$p$$ là số đồng dư. (Thú vị là, khi đó chứng minh của Heegner được coi là không hoàn hảo và bị ngờ vực, phải đến gần 20 năm sau mới được xác nhận là đúng!).

Trường hợp $$p \equiv 3 \pmod{8}$$ đã biết từ lâu: bằng các bài toán số học sơ cấp, với số nguyên tố $$p \equiv 3 \pmod{8}$$ thì không là số đồng dư.

Sử dụng tiêu chuẩn Tunnell và tính toán trên máy tính, có thể tìm được tất cả các số đồng dư cho đến một giới hạn nào đó. Chẳng hạn, 10 số đồng dư đầu tiên là:

$$5, 6, 7, 13, 14, 15, 20, 21, 22, 23.$$

Cần lưu ý rằng, việc tìm các cạnh của tam giác vuông ứng với một số đồng dư có thể là bài toán cực kỳ phức tạp! Chẳng hạn, đối với $$n = 157$$, bằng phương pháp dùng đường cong elliptic, người ta tìm được tam giác vuông có diện tích bằng 157, nhưng có các cạnh là những phân số tối giản với tử số và mẫu số cỡ trên 20 chữ số! Bạn đọc nào muốn biết ba cạnh đó thì xin xem bài của Phạm Huy Điển (*Tạp chí Pi*, Tập 1, các số 7 và 8).

Tất nhiên, không cần phải nói thêm, bài toán về số đồng dư hiện vẫn là một bài toán mở nổi tiếng, và việc chứng minh (hay bác bỏ) giả thuyết Birch–Swinnerton–Dyer là một trong 7 *Bài toán Thiên niên kỷ* (với giải thưởng 1 triệu USD cho ai giải quyết được nó!).

## Một số ứng dụng khác của đường cong elliptic

Đường cong elliptic là một đối tượng toán học tuyệt đẹp, vừa có cấu trúc hình học, cấu trúc đại số, vừa có cấu trúc giải tích. Cũng vì thế, đường cong elliptic đã trở thành một công cụ đầy uy lực trong toán học, đồng thời là một công cụ thực sự hữu ích trong ứng dụng.

Một trong những ứng dụng quan trọng nhất hiện nay của đường cong elliptic là ứng dụng trong *mật mã* (Cryptography).

Các thuật toán mã hoá dựa trên tính chất của đường cong elliptic (gọi tắt là ECC — Elliptic Curve Cryptography) dựa trên sự phức tạp của bài toán logarit rời rạc trên đường cong elliptic.

Nếu trên đường cong elliptic $$C$$ trên một trường hữu hạn $$\mathbb{F}_q$$ ta lấy một điểm $$P$$, rồi cộng nó với chính nó $$k$$ lần để được $$Q = kP$$, thì việc tính $$Q$$ rất dễ thực hiện trên máy tính (chỉ cần dùng thuật toán nhân đôi và cộng, chẳng hạn để tính $$205P$$ chỉ cần biểu diễn $$205 = 128 + 64 + 8 + 4 + 1$$). Nhưng bài toán ngược lại: cho $$P$$ và $$Q$$, tìm số nguyên $$k$$ sao cho $$kP = Q$$ lại là bài toán cực kỳ khó! Chính tính chất một chiều này làm nền tảng cho các hệ mật mã khoá công khai hiện đại sử dụng đường cong elliptic.

Cuối cùng, không thể không nhắc đến một chiến công lừng lẫy của đường cong elliptic trong Toán học thuần túy: **chứng minh Định lý Lớn Fermat**.

Như chúng ta đã biết, Định lý Fermat khẳng định phương trình $$a^p + b^p = c^p$$ (với $$p \ge 3$$) không có nghiệm nguyên dương. Nếu giả sử có một nghiệm $$(a, b, c)$$ như thế, Gerhard Frey đã đề xuất xét đường cong elliptic (gọi là *đường cong Frey*):

$$y^2 = x(x - a^p)(x + b^p).$$

Bằng việc chứng minh rằng một đường cong elliptic như vậy không thể tồn tại (thông qua giả thuyết Shimura–Taniyama–Weil), nhà toán học người Anh **Andrew Wiles** đã chứng minh trọn vẹn Định lý Lớn Fermat vào năm 1994, khép lại hành trình tìm kiếm lời giải kéo dài hơn 350 năm!
