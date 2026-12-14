---
layout: pi_article
issue_slug: "tap5-so03"
volume: 5
issue: "3"
year: 2021
slug: "01-phep-lat-penrose"
section: "Đường vào Toán học"
title: "Phép lát Penrose: Những miếng lát \"thần giao cách cảm\""
author: "David Austin (Dịch: Đinh Thị Diệu Linh)"
pages: "2–11"
lang: vi
permalink: /pi/tap5-so03/01-phep-lat-penrose/
---

*David Austin (Grand Valley State University) — Người dịch: Đinh Thị Diệu Linh (lớp K61, khoa Toán-Tin, trường Đại học Sư phạm Hà Nội). Nguồn: Notices of the AMS.*

## Mở đầu: Các phép lát

Các phép lát xuất hiện ở rất nhiều nơi trong thế giới quanh ta, từ gạch lát sàn nhà bếp đến những tổ ong. Nhìn chung, chúng tạo cảm giác dễ chịu, thậm chí đầy hấp dẫn, và sự cân đối của chúng thường thể hiện một sự hài hòa tự nhiên.

Hầu hết chúng ta đều biết rằng các đa giác đều duy nhất có thể được dùng để lát kín mặt phẳng là hình tam giác đều, hình vuông, và hình lục giác đều.

Trong cuốn sách *Harmonices Mundi*, năm 1619, Johannes Kepler đã đưa ra danh sách đầy đủ đầu tiên bao gồm tất cả các *phép lát Archimedes* — các phép lát có thể được tạo bởi các tập hợp gồm các hình đa giác đều. Ngoài ba phép lát trên, ông còn tìm thấy thêm tám loại khác.

Các phép lát này có nhiều đối xứng. Ví dụ, ta nhận thấy các hình bình hành giống hệt nhau. Điều này có nghĩa chúng ta có thể xây dựng lại phép lát chỉ từ một hình bình hành, bằng cách xếp các bản sao của hình bình hành đó cạnh nhau. Theo đó, hình bình hành biểu diễn một đơn vị cơ bản của phép lát, và ta nói rằng phép lát đó là *tuần hoàn*.

Một cách diễn đạt khác cho điều này là phép lát đó có các đối xứng tịnh tiến. Nghĩa là, toàn bộ mặt phẳng có thể được dịch chuyển một đoạn bằng độ dài một cạnh của hình bình hành và theo phương song song với cạnh đó, và phép lát sẽ trùng khít với chính nó.

Các phép lát còn có cả các đối xứng quay. Ví dụ, tâm của mỗi hình tam giác đều là tâm của một đối xứng quay cấp $$3$$, tâm của mỗi hình vuông là tâm của một đối xứng quay cấp $$4$$, tâm của mỗi hình lục giác đều là tâm của một đối xứng quay cấp $$6$$. Bằng một lập luận đơn giản, ta có thể chỉ ra rằng một phép lát có đối xứng tịnh tiến thì *không thể* có đối xứng quay cấp $$5$$.

Một câu hỏi tự nhiên là: *Phải chăng mọi phép lát đều được xây dựng từ các đơn vị cơ bản lặp đi lặp lại một cách tuần hoàn, hay là tồn tại những phép lát "lộn xộn" không có tính tuần hoàn?* Thực ra không khó để tạo ra các phép lát không tuần hoàn. Tuy nhiên, các miếng lát thông thường thường có thể được sắp xếp lại để tạo ra một phép lát tuần hoàn.

Vào những năm 1960, Hao Wang (Vương Hạo, 1931–1995), xuất phát từ một câu hỏi trong logic ký hiệu, đã băn khoăn rằng liệu có tồn tại một tập hợp các miếng lát sao cho *mọi* phép lát sử dụng chúng đều không tuần hoàn. Nghĩa là mọi phép lát mặt phẳng gồm các miếng lát đó không có đối xứng tịnh tiến. Chỉ sau vài năm, Robert Berger đã tìm thấy một tập hợp thỏa mãn gồm $$20.426$$ miếng lát.

Vào đầu những năm 1970, Roger Penrose và Robert Ammann độc lập tìm ra các tập hợp với số lượng miếng lát ít hơn rất nhiều. Tập hợp đầu tiên mà Penrose tìm ra có $$6$$ miếng. Phép lát tạo bởi tập hợp này có một đối xứng quay cấp $$5$$ với tâm là tâm của hình ngũ giác sáng màu, điều này cho thấy phép lát này không tuần hoàn. Thực ra mọi phép lát được tạo bởi tập hợp các miếng lát này đều không tuần hoàn.

Về sau, Penrose đã tìm ra hai tập hợp chỉ gồm *hai* loại miếng lát: một tập hợp gồm hình cái diều và hình mũi tên, và một tập hợp khác gồm các hình thoi dày và dẹt. Cả hai tập hợp này đều lát được mặt phẳng và chỉ với các phép lát không tuần hoàn.

![Hai miếng lát hình thoi dày (72°/108°) và hình thoi dẹt (36°/144°) của Penrose](/public/pi/tap5-so03/figures/penrose-rhombs.svg)

Ba tập hợp mà Penrose tìm được đều có một điểm chung: từ một phép lát của một tập hợp, ta có thể tạo ra một phép lát của một tập hợp bất kỳ trong hai tập hợp còn lại.

## Quy tắc ghép

Các miếng lát của Penrose còn có một số cấu trúc khác. Để cho tiện, chúng ta tập trung vào các miếng lát hình thoi: hình thoi dày (góc $$72^\circ$$ và $$108^\circ$$) và hình thoi dẹt (góc $$36^\circ$$ và $$144^\circ$$).

Trên thực tế, những chỗ biến dạng trên các cạnh hạn chế các cách có thể đặt các miếng lát cạnh nhau. Một phương pháp phổ biến hơn được sử dụng để biểu diễn các hạn chế này là đánh dấu các cạnh hình thoi bằng các mũi tên và yêu cầu hai cạnh tiếp xúc nhau phải có cùng cả hướng lẫn số lượng mũi tên. Những điều kiện này thường được gọi là các *quy tắc ghép*.

Một phương pháp khác để biểu diễn quy tắc ghép là trang trí các hình thoi bằng các đường cong màu và yêu cầu các họa tiết của các hình thoi kề nhau phải luôn khớp với nhau. Các họa tiết làm nổi rõ hơn các quy luật. Ví dụ, ta thấy có những mảng xuất hiện nhiều lần trong phép lát. Tuy nhiên, khi xem xét kỹ một phần to hơn của phép lát, ta có thể chắc chắn rằng không có đối xứng tịnh tiến. Ngoài ra, mặc dù phép lát này không có đối xứng cấp $$5$$, nhưng có những miền, đôi khi khá lớn, lại có những đối xứng đó.

Một cách nữa để biểu diễn các quy tắc ghép, do Ammann tìm ra, là các đường kẻ bên trong các hình thoi, ngày nay được gọi là các *vạch Ammann*. Các quy tắc ghép yêu cầu các vạch của các hình thoi kề nhau phải khớp với nhau để tạo thành năm họ đường thẳng song song.

## Xây dựng các phép lát

Vì các hình thoi Penrose không thể lát kín mặt phẳng một cách tuần hoàn, các phép lát sử dụng các hình thoi này không có một đơn vị cơ bản nào cả. Vì thế, việc xây dựng một phép lát Penrose là một thách thức lớn.

Nếu bạn muốn xây dựng một phép lát mặt phẳng sử dụng các hình thoi Penrose — tức là nếu bạn muốn lấp đầy toàn bộ mặt phẳng bằng các miếng lát, không để thừa một kẽ hở nào — bạn có thể thử đặt một vài miếng lát xuống trước và quan sát liệu có một cách hiển nhiên nào để tiếp tục hay không. Nhiều khả năng là bạn sẽ nhận ra rằng mình đã đạt đến một cấu hình không thể mở rộng thêm (tạo ra các lỗ hổng không thể đặt tiếp bất kỳ hình thoi nào tuân theo quy tắc ghép).

## Sự phóng to

Ví dụ vừa rồi cho thấy các quy tắc ghép là không đủ để xây dựng các phép lát. Vì thế, ta cần xem xét thêm các quy tắc khác.

Ta chia mỗi hình thoi thành hai nửa. Chú ý vào một cạnh được đánh dấu mũi tên trên một nửa hình thoi, ta nhận thấy rằng mỗi loại nửa hình thoi chỉ có thể được ghép với hai loại nửa hình thoi khác. Điều này giới hạn chặt chẽ các cách sắp xếp các nửa hình thoi. Cụ thể, trong một phép lát Penrose, mọi nửa hình thoi đều nằm trong một trong hai mảng lát chuẩn hóa tạo nên các hình thoi dày và dẹt lớn hơn, với kích thước được phóng to theo tỉ lệ vàng

$$\phi = \frac{1 + \sqrt{5}}{2}.$$

Nếu lấy một phép lát và đánh dấu các hình thoi lớn được tạo thành từ các nửa hình thoi, chúng ta tạo được một phép lát mới gọi là *phép lát phóng to* của phép lát ban đầu. Phép lát phóng to quả thực là một phép lát với các hình thoi dày và dẹt (có thể kiểm tra rằng nó thỏa mãn các quy tắc ghép), và do đó chính nó cũng có một phép lát phóng to. Như vậy, từ một phép lát đầu tiên, chúng ta tạo được một dãy vô hạn các phép lát, mà cái sau là phóng to của cái liền trước. Để ý rằng mỗi lần phóng to, kích thước của các miếng lát tăng lên theo tỉ lệ $$\phi$$, vì thế tăng theo hàm mũ.

Dãy phóng to giải thích vì sao mọi phép lát Penrose không có đối xứng tịnh tiến. Vì phép lát phóng to là duy nhất, nên mọi đối xứng tịnh tiến của một phép lát cũng là một đối xứng tịnh tiến của phép lát phóng to của nó, từ đó là một đối xứng tịnh tiến của mọi phép lát trong dãy. Thế mà, kể từ một thời điểm nào đó, kích thước của miếng lát phóng to lớn hơn nhiều so với độ dài của phép tịnh tiến, vì vậy phép tịnh tiến không thể là một đối xứng của phép lát phóng to đó, từ đó không thể là một đối xứng của phép lát đầu tiên.

Hệ quả thứ hai của dãy phóng to cũng rất thú vị. Mọi mảng lát hữu hạn đều sẽ nằm trọn trong một miếng lát phóng to nếu chúng ta phóng to đủ nhiều lần, do đó mỗi khi miếng lát phóng to đó xuất hiện trong phép lát phóng to, mảng lát đang xét cũng phải xuất hiện trong phép lát ban đầu. Vì thế, mảng lát đó sẽ xuất hiện vô số lần trong phép lát ban đầu, và thực ra là cả mọi phép lát sau đó.

Kết hợp với nhau, hai điều trên khẳng định bản chất đặc biệt của các phép lát Penrose. Không tồn tại một phép tịnh tiến nào bảo toàn phép lát, và vì thế không có một đơn vị cơ bản nào sinh ra cả phép lát. Tuy nhiên, mọi mảng lát hữu hạn lại xuất hiện vô số lần trong phép lát.

Dãy phóng to cũng có thể được sử dụng trong việc xây dựng các phép lát: ngoài các quy tắc ghép, ta yêu cầu thêm rằng các hình thoi trong mảng lát đã có có thể được ghép với nhau để tạo thành một mảng lát phóng to mở rộng được.

## Tinh thể học

Mặc dù có nguồn gốc thuần túy toán học, các phép lát Penrose đã nhanh chóng được áp dụng để giải thích một hiện tượng mới trong tinh thể học, ngành khoa học nghiên cứu các chất rắn có "trật tự" ở một cấp vi mô. Trước đây, người ta cho rằng trật tự này được tạo bởi một sự lặp lại tuần hoàn của một đơn vị cơ bản. Thật vậy, sự ra đời của nhiễu xạ tia X dường như đã khẳng định giả thuyết này, bởi tất cả các quan sát được thực hiện trong suốt $$70$$ năm đều phù hợp với nó. Đặc biệt, việc các mẫu nhiễu xạ với đối xứng quay cấp $$5$$ chưa bao giờ được phát hiện được coi là xác nhận giả thuyết rằng trật tự trong các tinh thể được sinh ra bởi một cấu trúc tuần hoàn bên trong.

Năm 1982, Schechtman cùng các cộng sự đã làm lạnh nhanh một mẫu nhôm-mangan và quan sát thấy hợp kim này cho một hình nhiễu xạ có đối xứng quay cấp $$5$$. Mặc dù hình này không thể được tạo ra bởi một tinh thể tuần hoàn, nó phản ánh một trật tự nào đó trong mẫu hợp kim.

Sau phát hiện của Schechtman, nhiều ví dụ khác về hiện tượng này đã được quan sát. Sau nhiều tranh luận, ngày nay các loại vật chất được gọi là *tựa tinh thể* (*quasicrystal*) này được chấp nhận là các mô hình ba chiều của các phép lát Penrose. Thay vì tính tuần hoàn, sự phóng to tạo ra trật tự trong vật chất, khiến cho nó tạo ra hình nhiễu xạ.

## "Thần giao cách cảm"

Ở trên, chúng ta đã thấy những lựa chọn ban đầu trong quá trình lát có thể dẫn tới các mảng lát không mở rộng thêm được. Tính chất này càng trở nên bí ẩn hơn khi xem xét sự tăng trưởng của tựa tinh thể. Các quy tắc ghép thường được đặt ra bởi tính chất hóa học của các nguyên tử và các liên kết giữa chúng. Tuy nhiên, chúng ta đã thấy các quy tắc ghép là không đủ để tránh tạo thành các mảng ghép không thể mở rộng. Vậy tựa tinh thể lựa chọn như thế nào để có thể lớn lên mãi?

Nếu xét một dải mảnh lát ban đầu và muốn đặt thêm các miếng lát vào hai bên: ta có thể đặt một hình thoi dẹt ở một đầu và một hình thoi dày ở đầu còn lại, khi đó mảng lát có thể được mở rộng vô hạn. Tuy nhiên, nếu ta đặt hình thoi dẹt ở *cả hai đầu*, thì sau bốn lần phóng to, ta bắt buộc phải đi đến một cấu hình không thể phủ được lỗ hổng ở phép lát phóng to thứ tư — tức mảng lát ban đầu *không thể được mở rộng vô hạn*.

Điều đó có nghĩa là sự hiện diện của một hình thoi dẹt ảnh hưởng đến việc hình thoi nào sẽ được đặt ở một vị trí cách xa nó! Có thể tìm thêm những ví dụ tương tự, trong đó sự có mặt của một miếng lát ảnh hưởng đến một vị trí khác ở xa tùy ý. Các quy tắc ghép là ràng buộc địa phương, còn dãy phóng to đặt ra các điều kiện toàn cục cũng cần được thỏa mãn.

Tất nhiên, điều này đặt ra câu hỏi về cách mà tựa tinh thể phát triển: Làm thế nào mà tựa tinh thể có thể phối hợp được sự mở rộng tại hai điểm có thể cách nhau khá xa? Một số cách giải thích đã được đề xuất. Ví dụ, Joshua Socolar đã mô tả một thuật toán tăng trưởng sửa lại các miếng lát để tránh vấn đề này. Tuy nhiên, Penrose lại cảm thấy có gì đó bí ẩn hơn đang xảy ra và lập luận rằng hiện tượng này là kết quả của tương tác lượng tử từ xa. Dù thế nào đi nữa, có vẻ như vấn đề này vẫn chưa có một câu trả lời thỏa đáng.

## Tài liệu tham khảo

**Tài liệu chung về hoa văn và mở rộng Penrose:**
- N. G. de Bruijn, *Updown generation of Penrose tilings*, Indagationes Mathematicae, New Series 1(2), 1990, 201–219.
- M. Gardner, *Extraordinary nonperiodic tiling that enriches the theory of tiles*, Scientific American, January 1977, 110–121.
- B. Grünbaum and G. C. Shephard, *Tilings and patterns*, W.H. Freeman, New York, 1987.
- M. Senechal, *Quasicrystals and geometry*, Cambridge University Press, Cambridge, 1995.
- R. Penrose, *Pentaplexity*, Eureka 39, 1978, 16–22.

**Lịch sử và tiểu sử:**
- J. V. Field, *Kepler's star polyhedra*, Vistas Astronomy 23(2), 1979, 109–141.
- M. Senechal, *The Mysterious Mr. Ammann*, Mathematical Intelligencer 26, 2004, 10–21.

**Tựa tinh thể:**
- R. Lifschitz, *The rebirth of crystallography*, Zeitschrift für Kristallographie 217, 2002, 342–343.
- R. Lifschitz, *Quasicrystals: A matter of definition*, Foundations of Physics 33, 2003, 1703–1711.
- D. Schechtman et al., *Metallic phase with long range orientational order and no translational symmetry*, Physical Review Letters 53, 1984, 1951–1954.

**Tính chất không cục bộ của hoa văn Penrose:**
- R. Penrose, *Tilings and quasicrystals; a nonlocal growth problem?*, in *Introduction to the Mathematics of Quasicrystals*, edited by Marko Jaric, Academic Press, 1989, 53–80.
- J. Socolar, *Growth rules for quasicrystals*, in *Quasicrystals: the state of the art*, edited by D. DiVincenzo and P. J. Steinhardt, World Scientific Publishers, 213–238.

**Bằng sáng chế Penrose:**
- S. Mirsky, *The Emperor's New Toilet Paper*, Scientific American, July 1991, 24.
- U.S. Patent and Trademark Office, patent 4,133,152.
