---
layout: pi_article
issue_slug: "tap1-so06"
volume: 1
issue: 6
year: 2017
slug: "04-bai-toan-fermat-va-bai-toan-steiner"
section: "Toán học và Đời sống"
title: "Bài toán Fermat và bài toán Steiner từ góc nhìn thực tiễn và lịch sử"
author: "Lê Văn Bình, Tạ Duy Phượng, Trần Lê Thủy, Trần Đình Xuyền"
pages: "13-18"
lang: vi
permalink: /pi/tap1-so06/04-bai-toan-fermat-va-bai-toan-steiner/
---

*Bài viết giới thiệu sơ lược một số hướng phát triển mới, hiện đại của bài toán Fermat – Torricelli.*

## 1. Lịch sử bài toán Fermat và bài toán Steiner

Trong Tập 1 (năm 1810) trang 196 của tạp chí *Annales de mathématiques pures et appliquées* (Tập san toán học lý thuyết và ứng dụng, do nhà toán học Pháp Joseph Diaz Gergonne (1771–1859) thành lập và xây dựng, nên thường được gọi là Annales de Gergonne) có bài toán sau đây.

**Bài toán 1.** *Một kĩ sư muốn thiết lập một mạng giao thông giữa ba thành phố (không nằm trên một đường thẳng), tạo thành từ ba nhánh xuất phát từ một điểm và đi tới ba thành phố đó. Câu hỏi là, hãy tìm điểm sao cho tổng độ dài của ba nhánh là nhỏ nhất có thể.*

Đây chính là phát biểu dưới dạng một bài toán thực tế của bài toán do Pierre de Fermat (1601–1665) nêu ra vào năm 1643 trong cuốn sách *Method for Determining Maxima and Minima and Tangents to Curved Lines* (và do đó sau này được gọi là bài toán Fermat): *Cho trước ba điểm $$A, B, C$$ trên mặt phẳng, hãy tìm điểm thứ tư sao cho tổng khoảng cách đến ba điểm đã cho là nhỏ nhất.*

Bài toán Fermat liên quan đến vấn đề được René Descartes (vào năm 1638) đề nghị Fermat nghiên cứu: Khảo sát đường cong

$$\sum_{i=1}^{4} \lVert p_i - x \rVert = c,$$

với $$p_i$$ là các điểm đã cho trên mặt phẳng và $$c$$ là hằng số, trong đó $$\lVert p_i - x \rVert = \sqrt{(p_{i1} - x_1)^2 + (p_{i2} - x_2)^2}$$ với $$p_i = (p_{i1}, p_{i2})$$, $$i = 1, 2, 3, 4$$ và $$x = (x_1, x_2)$$.

Như vậy, có thể coi các đường cong $$\sum_{i=1}^{4} \lVert p_i - x \rVert = c$$ như là các đường mức của hàm tổng khoảng cách từ điểm $$x$$ đến các điểm $$p_i$$ cho trước.

Nhà toán học Ý Evangelista Torricelli (1608–1647) là người đầu tiên đưa ra lời giải bài toán Fermat trong trường hợp tam giác $$ABC$$ có cả ba góc nhỏ hơn $$120^\circ$$ (điểm cần tìm là giao điểm của ba đường tròn ngoại tiếp ba tam giác đều dựng trên ba cạnh ở phía ngoài tam giác, Hình 1). Điểm là lời giải của bài toán Fermat sau này thường được gọi là *điểm Fermat* hoặc *điểm Torricelli* và bài toán Fermat cũng thường được gọi là *bài toán Fermat – Torricelli*.

![Hình 1: Phương pháp Torricelli](/public/pi/tap1-so06/figures/fermat-torricelli.svg)

*Hình 1: Phương pháp Torricelli*

Thomas Simpson (1710–1761) năm 1750 đã đưa ra một phương pháp mới tìm điểm Torricelli: Ông kẻ các đường nối đỉnh của các tam giác đều nói trên với đỉnh của tam giác $$ABC$$ đối diện với đỉnh ấy. Ba đường nhận được (gọi là *đường thẳng Simpson*) cắt nhau tại một điểm $$M$$ và điểm này chính là điểm Torricelli.

Bài toán Fermat có liên hệ với định lí sau (thường được gọi là Định lí Napoleon) dưới đây.

**Định lí Napoleon.** *Về phía ngoài tam giác $$ABC$$ dựng ba tam giác đều $$BCA'$$, $$CAB'$$ và $$ABC'$$. Khi đó tâm ba tam giác đều $$BCA'$$, $$CAB'$$ và $$ABC'$$ tạo thành một tam giác đều và ba đường thẳng $$AA'$$, $$BB'$$ và $$CC'$$ đồng quy (tại điểm Torricelli).*

Phải đến năm 1834 nhà toán học Đức Franz Heinen mới giải trọn vẹn bài toán Fermat:

i) Nếu một trong các góc trong của tam giác được tạo thành từ ba điểm $$A, B, C$$ không nhỏ hơn $$120^\circ$$ thì điểm là lời giải của bài toán Fermat trùng với đỉnh của góc lớn nhất.

ii) Nếu các góc trong của tam giác $$ABC$$ nhỏ hơn $$120^\circ$$ thì điểm là lời giải của bài toán Fermat là giao điểm của các đường Simpson (điểm Torricelli) và là điểm cùng với các đỉnh $$A, B, C$$ tạo thành ba góc cùng bằng $$120^\circ$$.

Franz Heinen cũng chỉ ra rằng tổng khoảng cách từ điểm Torricelli đến ba đỉnh của tam giác bằng độ dài của các đường Simpson.

Dưới đây là lời ghi chú ở cuối trang 196 của tạp chí *Annales de Gergonne*, để tiện trình bày, ta gọi là Bài toán 2.

**Bài toán 2** *(Bài toán Fermat tổng quát).* *Hãy xác định một điểm trên mặt phẳng (trong không gian) sao cho tổng khoảng cách từ điểm đó đến các điểm cho trước trên mặt phẳng (trong không gian) ấy là tối thiểu.*

Trong bức thư gửi cho Carl Friedrich Gauss (1777–1855) đề ngày 19 tháng 3 năm 1836, nhà thiên văn học Đức – Đan Mạch Heinrich Christian Friedrich Schumacher (1780–1850) đã trình bày nghịch lí hiển nhiên liên quan đến bài toán Fermat – Torricelli cho bốn điểm: Điểm Fermat $$O$$ cho bốn đỉnh $$A, B, C, D$$ của tứ giác lồi chính là giao điểm của hai đường chéo. Tuy nhiên, khi cho điểm $$D$$ tiến tới điểm $$C$$ thì điểm $$O$$ cũng tiến tới điểm $$C$$ không phải là điểm Fermat cho ba điểm $$A, B, C$$.

Trong bức thư trả lời đề ngày 21 tháng 3 năm 1836, Gauss đã giải thích nghịch lí trên: Lời giải của bài toán Fermat – Torricelli cho bốn điểm về thực chất không trùng với lời giải bài toán nối bốn điểm đó bởi các đoạn thẳng sao cho tổng độ dài của các đoạn thẳng đó nhỏ nhất (như trong trường hợp ba điểm). Sau đó Gauss đã có nhận xét thú vị:

*Nếu phải thiết kế một mạng giao thông có độ dài ngắn nhất nối các đỉnh một tứ giác, thì ta gặp bài toán toán học thật sự thú vị, mà nó không xa lạ với tôi. Tôi đã biết tới nó khi xem xét tuyến đường sắt nối các thành phố Harburg, Bremen, Hannover và Braunschweig, ...*

![Hình 2: Bài toán Steiner](/public/pi/tap1-so06/figures/steiner-4-cities.svg)

*Hình 2: Bài toán Steiner*

Bài toán mà Gauss nói tới đã được Karl Bopp (1856–1905) giải quyết một cách triệt để năm 1879 trong luận án Tiến sĩ của ông với tên *Über das kürzeste Verbindungssystem zwischen vier Punkten* (Về hệ mạng ngắn nhất cho bốn điểm). Hệ thống đường sắt tối ưu được bổ sung thêm một điểm, chính là điểm Torricelli của tam giác với ba đỉnh là ba thành phố Harburg, Bremen, Hannover, và Braunschweig được nối với Hannover bởi một tuyến đường sắt chạy thẳng (Hình 2, xem [1]).

Bài toán này thường được biết đến dưới tên Bài toán Steiner, bởi nó được trình bày và gọi như vậy trong cuốn sách *What is Mathematics* của Courant và Robbins [5].

**Bài toán 3** *(Bài toán Steiner).* *Cho trước $$n$$ điểm trên mặt phẳng, hãy nối các điểm này với nhau bởi các đoạn thẳng có tổng độ dài nhỏ nhất.*

Khác với bài toán Fermat (tìm *chỉ một điểm*), bài toán Steiner cho phép có thể *bổ sung thêm một số điểm mới*, miễn là tổng độ dài các đoạn thẳng nối tất cả các điểm đã cho là nhỏ nhất. Các điểm thêm vào được gọi là *điểm Steiner* (Steiner's points).

Bài toán Steiner cho tập hợp gồm ba điểm cho trước chính là bài toán Fermat. Nhưng với tập hợp có bốn điểm trở lên, lời giải của bài toán Steiner không còn trùng với lời giải bài toán Fermat nữa. Hình 3 dưới đây cho lời giải của bài toán Steiner với bốn điểm là đỉnh của hình vuông (thêm hai điểm $$s_1$$ và $$s_2$$) với tổng độ dài bằng $$1 + \sqrt{3} \approx 2{,}732$$, còn Hình 4 cho lời giải của bài toán Fermat với tổng độ dài bằng $$2\sqrt{2} \approx 2{,}828$$.

![Hình 3: Bài toán Steiner cho bốn điểm](/public/pi/tap1-so06/figures/steiner-4-points.svg)

*Hình 3: Bài toán Steiner cho bốn điểm*

![Hình 4: Bài toán Fermat cho bốn điểm](/public/pi/tap1-so06/figures/fermat-4-points.svg)

*Hình 4: Bài toán Fermat cho bốn điểm*

Thực ra, bài toán Steiner đã được Joseph Diaz Gergonne nghiên cứu từ những năm 1810–1811. Bài toán sau đã được phát biểu tại trang 292 Tập 1 (1810) của *Annales de Gergonne*:

*Một số thành phố được định vị tại các vị trí đã biết trên mặt phẳng. Bài toán đặt ra là hãy nối chúng với nhau bởi một hệ thống kênh đào sao cho tổng độ dài các kênh là nhỏ nhất có thể.*

Đây là phát biểu đầu tiên được biết cho tới nay của bài toán Steiner. Ở trang 375, Gergonne đã phát biểu lại bài toán dưới dạng bài toán hình học tổng quát:

*Cho một số điểm bất kì trên mặt phẳng. Hãy nối các điểm đã cho bởi một hệ các đoạn thẳng sao cho tổng độ dài là nhỏ nhất có thể.*

Lời giải bài toán Steiner được Gergonne chia làm hai phần: phần Phân tích (Analysis) và Thiết kế (Construction).

Lời giải của Gergonne sau này được rất nhiều nhà nghiên cứu khác phát triển (xem [4]). Đặc biệt, Z. A. Melzak [7] và những người tiếp theo (xem [4]) đã xây dựng chương trình *GeoSteiner* tính toán hữu hiệu trong thời gian hợp lí cho mạng gồm hàng nghìn điểm (ví dụ mạng 532 thành phố ở Mỹ bằng thuật toán GeoSteiner).

Bài toán Steiner có nhiều ứng dụng quan trọng trong thực tế: trong thiết kế mạng giao thông, thiết kế đường ống dẫn dầu, mạng cáp quang, mạng internet, đường đi của máy hàn trên bảng nối các vi mạch,... Thí dụ, năm 1967, Edgar Gilbert (tại phòng thí nghiệm của hãng Bell) đã nghiên cứu bài toán Steiner có trọng số và ứng dụng vào mạng truyền thông (xem [4]).

## 2. Một số bài toán mở rộng khác

Vào đầu thế kỉ 20, xuất phát từ nhu cầu thực tiễn, nhà kinh tế học người Đức Alfred Weber đã đưa thêm các trọng số (weights) vào bài toán Fermat. Ta có

**Bài toán 4** *(Bài toán Fermat – Weber).* Cho trước một tập hợp hữu hạn các điểm $$a_i$$, $$i = 1, 2, \dots, m$$ trong không gian Euclide hữu hạn chiều $$\mathbb{R}^n$$ và các trọng số tương ứng $$\omega_i > 0$$, $$i = 1, 2, \dots, m$$. Hãy tìm cực tiểu của hàm $$f(x)$$ trên $$\mathbb{R}^n$$, trong đó

$$f(x) = \sum_{i=1}^{m} \omega_i \lVert x - a_i \rVert \quad \text{với } x \in \mathbb{R}^n.$$

Bài toán Fermat – Weber (FW) còn có một số tên gọi khác: bài toán định vị Fermat-Weber (the Fermat - Weber location problem), bài toán Fermat, bài toán Weber,...

Đây là bài toán *tối ưu không ràng buộc* ($$x$$ thay đổi trên toàn không gian $$\mathbb{R}^n$$) nhưng chuẩn $$\lVert x \rVert = \sqrt{x_1^2 + \dots + x_n^2}$$ với $$x = (x_1, \dots, x_n)$$ là một hàm không khả vi tại $$x = 0$$ nên là bài toán *tối ưu không khả vi*.

Bài toán tổng quát này khó có thể giải được chính xác. Năm 1937, Endre Weiszfeld (người Hungary, lúc ấy mới 16 tuổi) đã đưa ra một thuật toán giải gần đúng bài toán Fermat – Weber (xem [9]). Sau này phương pháp của Weiszfeld đã được nhiều nhà nghiên cứu toán tối ưu và kinh tế bổ sung, phát triển và ứng dụng (xem, thí dụ, [3; 10]).

**Bài toán 5** *(Bài toán Fermat trong không gian metric).* Trong thực tế (tối ưu đường đi trên bảng vi mạch điện tử, mạng internet, v.v,...), có thể ta không có khoảng cách Euclid thông thường, mà chỉ có các metric (khoảng cách) được xây dựng phù hợp, thí dụ, metric chữ nhật trong bài toán thiết kế đường đi trên bảng vi mạch. Vì vậy, phải giải bài toán Fermat không phải với khoảng cách thông thường trên mặt phẳng hay trong không gian, mà phải giải với metric tổng quát.

**Bài toán 6** *(Bài toán Fermat-Weber suy rộng).* Nhu cầu giải quyết các bài toán thực tế dẫn đến đòi hỏi phải mở rộng bài toán Fermat – Weber theo hướng: Thay các điểm bằng các tập lồi đóng và thay khoảng cách giữa các điểm bằng khoảng cách từ điểm đến tập lồi đóng. Để giải bài toán này ta phải thay khái niệm đạo hàm bằng khái niệm đạo hàm suy rộng, ... (xem [2]).

## 3. Thay lời kết

Một bài toán hình học tưởng chừng là *đơn giản* và *cổ điển* là bài toán Fermat: *Tìm điểm có tổng khoảng cách ngắn nhất tới ba điểm đã cho trong mặt phẳng*, nhưng đằng sau nó ẩn tàng nhiều khả năng *khái quát và mở rộng* để có thể áp dụng được vào việc giải các bài toán thực tế: bài toán tối ưu hóa, khái niệm khoảng cách, lí thuyết đồ thị, tính gần đúng, ... Bài toán này đã được *hiện đại hóa và tổng quát* theo nhiều hướng khác nhau (Bài toán Steiner, bài toán Fermat - Weber, bài toán phân cụm, bài toán Fermat - Weber suy rộng, ...), nhằm đáp ứng nhu cầu của *phát triển trí tuệ* và nhu cầu của *thực tiễn đa dạng*: từ mở rộng thuần túy hình học, đến các bài toán của kinh tế và kĩ thuật. Để giải quyết những bài toán mở rộng, nhằm áp dụng được vào các bài toán thực tiễn, đòi hỏi các *công cụ toán học mới*, vượt ra ngoài tầm của toán học phổ thông: khái niệm metric (mở rộng của khái niệm khoảng cách), khoảng cách từ điểm đến tập, đạo hàm suy rộng (mở rộng của đạo hàm thông thường) và các phương pháp mới (thuật toán tìm gần đúng nghiệm của phương trình, tìm gần đúng nghiệm của bài toán tối ưu, ...), sử dụng các lí thuyết mới của toán học (lí thuyết đồ thị, công cụ của giải tích và giải tích hàm, ...), sử dụng sức mạnh của công nghệ thông tin và tính toán khoa học, ...

## Lời cám ơn

Các tác giả chân thành cám ơn PGS TSKH Phạm Huy Điển đã góp ý “tái cấu trúc” bản thảo để bài viết có dạng như hiện nay.

## Tài liệu tham khảo

1. Vũ Đình Hòa, *Bài toán Steiner*, `http://vie.math.ac.vn/~mathclub/vdhoa.pdf`.
2. Nguyen Thai An, *Variational analysis and some special optimization problems (Giải tích biến phân và một số bài toán tối ưu đặc biệt)*, Luận án Tiến sỹ Toán học, Viện Toán học, 2016.
3. Amir Beck, Shoham Sabach (2013), *Weiszfeld method: Old and New Results*, JOTA, 2015, Vol. 164, No 1, pp. 1–40.
4. Marcus Brazil, Ronald L. Graham, Doreen A. Thomas, Martin Zachariasen, *On the History of the Euclidean Steiner Tree Problem*, `http://www.math.ucsd.edu/~ronspubs/14_02_Steiner.pdf`.
5. Richard Courant, Herbert Robbins, *What is Mathematics, An Elementary Approach to Ideas and Methods*, Second Edition (Revised by Ian Stewart), Oxford University Press, New York, 1996. Bản dịch tiếng Việt: Richard Courant, Herbert Robbins, *Toán học là gì* (Người dịch: Hàn Liên Hải), Nhà xuất bản Khoa học kĩ thuật, 1984.
6. M. Hanan, *On Steiner’s Problem with Rectilinear Distance*, SIAM Journal on Applied Mathematics, Vol 14, No. 2, 1966, pp. 255–265.
7. Z. A. Melzak, *On the problem of Steiner*, Canad. Math. Bull., 1961.
8. Germander Soothill, *The Euclidean Steiner Problem*, `http://www.maths.dur.ac.uk/Ug/projects/highlights/CM3/Soothill_Steiner_report.pdf`.
9. E. Weiszfeld, *Sur le point pour lequel la somme des distances de n points donnés est minimum*, Tohoku Math. J., 43 (1937), pp. 355–386.
10. E. Weiszfeld and F. Plastria, *On the point for which the sum of the distances to n given points is minimum*, Annals of Operations Research, Vol. 167 (2009), No 1, pp. 7–41.
