---
layout: pi_article
issue_slug: "tap1-so10"
volume: 1
issue: 10
year: 2017
slug: "chuyen-pha-topo-va-giai-nobel-vat-ly-2016"
section: "Toán học và đời sống"
title: "Chuyển pha tôpô và giải Nobel Vật lý 2016"
author: "Cao Long Vân"
pages: "9-14"
lang: vi
permalink: /pi/tap1-so10/chuyen-pha-topo-va-giai-nobel-vat-ly-2016/
---

Toán học là lĩnh vực rất khó dự đoán những ứng dụng thực tế. Ví dụ điển hình mang tính thuyết phục là các kiến thức toán học trừu tượng lần lượt được dùng để mô tả sự xuất hiện và phát triển của Vũ trụ với một thế giới phong phú các hiện tượng xảy ra trong đó (xem bài viết trên Pi tháng 8/2017 của cùng tác giả). Chính sự khó dự đoán này là vẻ đẹp và sự hấp dẫn của "Bà Chúa" các ngành khoa học, vì như "người có bộ óc thiên tài của thế kỷ XX", nhà vật lý học Mỹ Richard Feynman (Nobel 1965) đã nói: "Sự thú vị, hấp dẫn thường chỉ có khi ta đang tìm kiếm, còn khi biết rõ rồi thì mọi thứ trở nên bình thường".

Thật là kỳ diệu khi một số khái niệm, định lý, và ngay cả một số lý thuyết toán học khác nhau, sau nhiều năm ẩn dật, bất chợt sáng chói khi được dùng để mô tả các hiện tượng tổng hợp của thiên nhiên. Gần đây nhất, giải Nobel về Vật lý được trao cho David Thouless, Duncan Haldane và Michael Kosterlitz do vì *"những phát minh lý thuyết cho các chuyển pha tôpô và các trạng thái tôpô của vật chất"*, một ứng dụng của tôpô học (lĩnh vực cơ bản và trừu tượng của Toán học) vào việc mô tả các loại chuyển pha mới trong vật chất, mở ra chân trời mới cho các loại vật liệu có tính chất cực kỳ thú vị, với những khả năng ứng dụng to lớn tiềm tàng.

*Hình 1. Giải Nobel 2016 cho các nhà vật lý: D. Thouless nhận $$1/4 + 1/4 = 1/2$$ giải, hai ông còn lại mỗi người nhận $$1/4$$ giải.*

Giải này gây sốc cho nhiều người, ngay cả trong số những người được giải. Duncan Haldane nói: "Tôi vốn là người Anh với bản tính chậm chạp, nên không bị ngất ngay khi nhận được tin giải này dành cho mình". Các phóng viên truyền thông có mặt trong buổi công bố giải đã gần như bị "bất tỉnh" khi giải được công bố. Đúng là giải năm nay so với những giải trước đó rất khó hiểu cho những người không phải trong ngành, song trên tinh thần *"sự đơn giản là đẹp đẽ"*, tác giả bài này sẽ cố giải thích đơn giản để người đọc có thể hiểu được giá trị của nó.

Trước hết ta hãy làm quen với tôpô học, một lĩnh vực toán học cơ bản rất trừu tượng nhưng thú vị.

## 1. Tôpô học là gì?

Có những khái niệm then chốt mà thiếu chúng khó có thể tưởng tượng ra sự tồn tại của toán học, ví dụ như các khái niệm số, tập hợp, hàm số... Khái niệm *liên tục* cũng thuộc loại này. Đây là một khái niệm phổ biến hàng ngày: nhiều tình huống, nhiều quá trình xảy ra một cách liên tục, việc làm liên tục, truyền thống liên tục... Nói chung liên tục là tính không ngắt quãng giữa các hiện tượng hay các vấn đề xảy ra. Trong toán học khái niệm liên tục cũng có nghĩa tương tự như vậy.

Từ chương trình toán trong trường trung học, khi nói đến hàm liên tục, ta tưởng tượng ngay ra một đường "không ngắt quãng" được vẽ trong một hệ tọa độ nào đó. Nhờ hàm liên tục ta có thể mô tả các hiện tượng, các quan hệ phong phú khác nhau. Tuy nhiên cũng có những tình huống mà sự thay đổi được mô tả như bước nhảy, và chúng thường được coi là hãn hữu và "kỳ dị". Ví dụ khi mô tả quy trình nạp tụ điện, nếu ta mô tả độ điện được tập trung trong tụ điện là một hàm của thời gian, thì hàm này bị "nhảy cóc": trước khi nạp, điện tích của tụ điện bằng không, khi bắt đầu nạp, tụ điện được nạp ngay đủ điện và không thể nạp thêm được nữa. Như vậy nếu ta quy ước thời điểm bắt đầu nạp tụ điện bằng không, hàm mô tả sẽ không liên tục ở điểm không, trong toán học được biết đến là hàm Heaviside (Hình 2).

![Hình 2. Hàm bậc thang Heaviside](/public/pi/tap1-so10/figures/hinh-02-ham-heaviside.svg)

*Hình 2. Hàm bậc thang Heaviside.*

Một ví dụ quan trọng về tính gián đoạn là mô hình nguyên tử Bohr, trong đó điện tử nhảy từ mức năng lượng này sang mức năng lượng khác. Vào đầu thế kỷ trước, khi Ernest Rutherford đề xuất mẫu hành tinh nguyên tử, trong đó điện tử chuyển động theo các quỹ đạo xung quanh hạt nhân, cả thế giới khoa học trầm trồ là Vũ trụ ở vùng vi mô cũng được mô tả theo một hệ thống nhất như trong vùng vĩ mô với Hệ Mặt Trời. Song những kết quả quan sát thực nghiệm với các vạch rời rạc trong phổ nguyên tử trái ngược với giả thiết là điện tử di chuyển liên tục từ quỹ đạo này sang quỹ đạo kia như sao chổi, mà ta luôn có thể xác định được đường đi và thời gian chuyển động. Điện tử nhảy tức thời từ quỹ đạo này sang quỹ đạo kia không qua các trạng thái trung gian nào. Giả thiết của Bohr dẫn đến sự xuất hiện cơ học lượng tử, một trong hai lý thuyết trụ cột mô tả thiên nhiên.

Các hiệu ứng mà trong đó tính liên tục bị phá vỡ thường được coi là "tai nạn". Cây cột nhà khi đỡ mái nặng bị cong đi, lúc đó ta vẫn coi biểu hiện đó là liên tục, chỉ có tính đối xứng trụ bị phá vỡ. Sự phá vỡ đối xứng là một đặc tính quan trọng để mô tả các hiệu ứng chuyển pha như ta thấy sau này. Khi cột chống bị gãy hoàn toàn, nhà bị sụp, ta coi đó là một tai nạn với tính liên tục bị phá hủy hoàn toàn.

Bây giờ ta dùng một trong những "phản xạ có điều kiện" của các nhà toán học: tổng quát hóa khái niệm hàm số với miền xác định là tập các số sang cái gọi là ánh xạ (các phép biến đổi) với "biến số" là các đối tượng bất kỳ, ví dụ các hình hình học. Một phép biến đổi với "miền xác định" và "miền giá trị" không nhất thiết là các số, mà là các đối tượng nào đó, được gọi là *ánh xạ*. Ta cũng nói được về tính liên tục của ánh xạ tổng quát này. Có những ánh xạ hình học rất quen thuộc như các phép tịnh tiến, các phép quay, hay làm biến dạng một cách liên tục các hình (như thể là chúng được tạo bằng cao su, có thể bóp bẹp, kéo to ra, vặn nó, song không được làm thủng hay xé rách chúng). Định nghĩa toán học chính xác cho tính liên tục của các ánh xạ chính là đối tượng nghiên cứu của tôpô học (Topology – theo tiếng Hy Lạp *topós* là *lân cận*, *lógos* là *khoa học*). Tôpô học nghiên cứu các tính chất bất biến của đối tượng ngay cả khi các đối tượng bị thay đổi hình dạng một cách cực đoan qua các ánh xạ liên tục, như có thể gấp, kéo, xoắn, song không được xé hay dính các phần khác nhau. Các hình thu được từ một hình qua các phép ánh xạ liên tục tạo thành một nhóm tương đương tôpô (Hình 3).

*Hình 3. Hình ảnh về các nhóm tương đương tôpô.*

Để hiểu được giải Nobel về vật lý 2016, ta phải hiểu khái niệm các pha vật chất và các hiệu ứng chuyển pha.

## 2. Các trạng thái vật chất, các pha vật chất và các hiệu ứng chuyển pha

Theo truyền thống có từ thế kỷ XVII, vật chất được coi là có ba trạng thái: rắn, lỏng và khí.

![Hình 4. Lược đồ trạng thái cổ điển](/public/pi/tap1-so10/figures/hinh-04-luoc-do-trang-thai.svg)

*Hình 4. Lược đồ trạng thái cổ điển cho một hệ nhiệt động lực học cho trước, với ba trạng thái khí, lỏng, rắn.*

Việc một vật chất cho trước nằm ở trạng thái nào phụ thuộc vào áp suất và nhiệt độ. Một lược đồ cổ điển có dạng như trong Hình 4, chỉ rõ trạng thái nào (khí, lỏng hay rắn) nằm ở trạng thái cân bằng trong những điều kiện áp suất và nhiệt độ nhất định, cùng cách thay đổi những tham số để chuyển từ trạng thái này sang trạng thái khác. Quá trình chuyển trạng thái từ khí sang lỏng là ngưng tụ (Sk) và từ lỏng sang khí là bốc hơi (P), từ lỏng sang rắn là đông đặc (hay tinh thể hóa K) và từ rắn sang lỏng là hòa tan (hay nóng chảy T), từ rắn sang khí là thăng hoa (S) hay từ khí sang rắn là tái đông đặc (R).

Một ví dụ cụ thể là lược đồ trạng thái đối với nước. Nước trong trạng thái lỏng dưới áp suất khí quyển bình thường (1 at) sẽ bốc hơi trở thành khí ở nhiệt độ $$100^\circ\text{C}$$, còn dưới $$0^\circ\text{C}$$ sẽ đóng băng thành trạng thái rắn. Ở một áp suất khác, ví dụ trên đỉnh núi cao với áp suất khí quyển thấp hơn, nước sẽ sôi dưới $$100^\circ\text{C}$$ và đóng băng trên $$0^\circ\text{C}$$.

Các phân tử nước chuyển động hỗn loạn, bất ngờ ở nhiệt độ $$0^\circ\text{C}$$ chịu sự sắp xếp "ngoan ngoãn" nằm ở các nút của mạng tinh thể. Bằng cách này chất lỏng hóa rắn, hỗn loạn trở thành trật tự, với sự "phá vỡ" đối xứng tự phát: trong nước không hề có một trục khác biệt nào như trong tinh thể của vật rắn.

![Hình 5. Lược đồ trạng thái của nước](/public/pi/tap1-so10/figures/hinh-05-trang-thai-nuoc.svg)

*Hình 5. Ở áp suất 1 atmosphere, nước đóng băng ở $$0^\circ\text{C}$$, bốc hơi ở $$100^\circ\text{C}$$.*

Tính chất của các vật trong các trạng thái khác nhau phụ thuộc vào sự sắp xếp của các nguyên tử và các phân tử cấu thành chúng. Những nghiên cứu mới cho thấy một trạng thái thực ra có thể chia thành nhiều hệ con thành phần đồng nhất về các tính chất vật lý cũng như hóa học, được gọi là *các pha của vật chất*. Hai pha của một hệ thường được tách biệt một cách cơ học (như giới hạn rõ ràng giữa băng và nước), song nếu theo định nghĩa chung, các pha được phân chia theo các tính chất hóa học và vật lý, như pha lỏng bình thường và siêu lỏng, pha dẫn điện bình thường và siêu dẫn v.v... thì sẽ khó có sự tách biệt cơ học này. Cần lưu ý là ở ta trong nhiều sách phổ thông vẫn gặp sự lẫn lộn giữa pha và trạng thái của vật chất. Nói tóm lại một trạng thái có thể có nhiều pha khác nhau. Ví dụ đến nay ta biết sự tồn tại 18 pha của băng (Hình 6).

Quá trình thay đổi giữa các pha được mô tả bởi *lý thuyết chuyển pha*, còn được gọi là lý thuyết các hiện tượng tới hạn. Đặc điểm cơ bản của tất cả các chuyển pha là sự biểu hiện tập thể của một nhóm các phần tử thay đổi đột ngột chứ không phải biểu hiện riêng của một phần tử nào của hệ, như các điện tử dẫn trong chất siêu dẫn, các mômen từ trong các chất sắt từ hay các nguyên tử trong các chất rắn... Do số lượng các phần tử của hệ thường rất lớn và tương tác giữa chúng rất phức tạp, việc giải thích các hiệu ứng chuyển pha là một thách thức lớn. Cho đến giờ kết quả lớn nhất đạt được là giải thích được hiện tượng siêu dẫn. Song như ta thấy dưới đây, việc ứng dụng lý thuyết tôpô để tìm ra các pha và chuyển pha lại không nằm trong khuôn khổ lý thuyết chuyển pha cổ điển, nhất là trong các hệ có số chiều thấp cần thiết cho việc vi hóa các thiết bị công nghệ cao, và đã đem lại một hướng phát triển mới cho lý thuyết chuyển pha truyền thống một chân trời rộng mở của các vật liệu mới với các tính chất lạ.

Đặc điểm chung của các pha vật chất cổ điển là sắp xếp trật tự vật chất không phụ thuộc vào thành phần hóa học, các pha có tính trật tự hơn ở những nhiệt độ thấp hơn. Khi gần độ không tuyệt đối, ảnh hưởng của các chuyển động nhiệt ngẫu nhiên sẽ giảm, khi đó các hiệu ứng lượng tử sẽ lộ rõ. Ở đây ta quan tâm đến các hệ với số chiều thấp hơn ba, vì chúng không có các chuyển pha cổ điển truyền thống liên quan đến phá vỡ đối xứng liên tục tự phát. Ở các hệ kiểu này ta có các pha tôpô và các chuyển pha tôpô, đối tượng được giải Nobel năm 2016.

*Hình 6. Một số pha trong 18 pha của băng (theo K. Umemoto et al. Phys. Rev. Lett. 115, 173005 (2015)).*

## 3. Các chuyển pha tôpô

Kosterlitz và Thouless đã quan tâm đến các hiệu ứng xảy ra trong các màng rất mỏng hai chiều, còn Haldane nghiên cứu các tính chất của vật chất trong các cấu trúc gần như là một chiều như các chuỗi nguyên tử.

Trong một thời gian dài, các nhà khoa học cho rằng, ngay cả ở nhiệt độ gần độ không tuyệt đối, các thăng giáng nhiệt sẽ phá hủy mọi trật tự trong màng mỏng vật chất, tức là không có các pha trật tự thì cũng không có các chuyển pha. Năm 1966 N. Mermin và H. Wagner đã chứng minh rằng, đối với các hệ một chiều hay hai chiều, các đối xứng liên tục không thể bị phá vỡ tự phát ở một nhiệt độ hữu hạn.

Song vào đầu những năm bảy mươi thế kỷ trước, Thouless và Kosterlitz đã cùng nghiên cứu phát hiện ra cái được gọi là chuyển pha BKT (các chữ cái đầu họ của các nhà phát hiện ra, B từ họ của Vadim Berezinski, nhà vật lý Nga đã mất, người đã rút ra các kết luận tương tự). Trong các vật liệu mỏng hai chiều, về mặt lý thuyết, có thể xuất hiện một sắp xếp trật tự theo một kiểu khác hoàn toàn sắp xếp cổ điển. Các mômen từ của các nguyên tử được sắp xếp tạo ra các xoáy địa phương (các "vòi rồng" từ nhỏ xíu). Ở những nhiệt độ thấp chúng tạo nên các cặp xoáy phải và trái (thường được gọi là xoáy và phản xoáy). Khi nhiệt độ tăng ta có chuyển pha: các xoáy bất chợt rời nhau rất xa và "bơi" trong vật liệu. Các chuyển pha này có bản chất khác hoàn toàn chuyển pha cổ điển: chúng có thể tồn tại ngoài sự bẻ gẫy đối xứng tự phát đã được nói đến ở trên. Những chuyển pha này được gọi là *những chuyển pha tôpô*.

*Hình 7. Chuyển pha tôpô: cặp xoáy-phản xoáy tách xa tạo ra các xoáy riêng biệt.*

Theo quan điểm toán học, xoáy là một "khuyết tật tôpô", tức là một cấu trúc không hủy được bằng các biến đổi liên tục như kéo hay gập vật liệu. Chỉ có thể hủy được cấu trúc này bằng các cách cực đoan, như xé vật liệu ra, tương tự như khi ta hàn quai ấm chè (cấu trúc hai lỗ), nó sẽ có cấu trúc tôpô như chiếc cốc với một lỗ, tương tự như việc chuyển pha trong vật liệu được mô tả. Chuyển pha kiểu BKT đã được chứng minh trong thực nghiệm, và như vậy, một lý thuyết toán học đẹp đẽ như tôpô học đã được kiểm nghiệm trong thực tiễn. Người ta đã phát hiện ra các trạng thái (pha) tôpô khác nhau với các chuyển pha tôpô trong các màng mỏng từ, các lớp siêu dẫn và trong hê-li siêu lỏng. Các tính chất của vật chất trong một pha tôpô không phụ thuộc vào việc nó được cấu thành từ cái gì, mà chỉ phụ thuộc vào các tham số toàn cục (là một số các bất biến tôpô như số lỗ đã được mô tả ở trên). Các chất cách điện, các vật liệu siêu dẫn và các kim loại tôpô là một trong những đề tài nghiên cứu "nóng hổi" hiện nay trong khoa học vật liệu mới, một trong những nhân tố quan trọng của cuộc cách mạng công nghiệp lần thứ tư đang được thế giới quan tâm.

## 4. Các trạng thái tôpô của vật chất

Trong những năm tám mươi thế kỷ trước, Thouless và Haldane đã công bố các công trình lý thuyết mang tính chất bước ngoặt xem xét lại các lý thuyết dẫn điện của vật liệu. Thouless dùng tôpô học để mô tả hiệu ứng Hall lượng tử nguyên (Nobel 1985) về những thay đổi điện trở trong các lớp mỏng dẫn điện đặt giữa hai lớp bán dẫn trong từ trường rất mạnh ở gần độ không tuyệt đối. Những thay đổi này chỉ có thể ở dạng bậc thang với các giá trị nguyên được xác định chính xác (1, 2, 3...), không có các trạng thái trung gian (còn có hiệu ứng Hall lượng tử phân số - giải Nobel 1998). Thouless và Haldane đã chỉ ra rằng tôpô học là chìa khóa thích hợp để giải thích hiệu ứng này. Các điện tử trong lớp dẫn giữa các lớp bán dẫn chuyển động tự do tạo ra cái gọi là chất lỏng lượng tử tôpô. Những thay đổi điện trở đã bị "lượng tử hóa", thay đổi kiểu bậc thang chứ không liên tục.

![Hình 8. Hiệu ứng Hall lượng tử với dạng bậc thang của độ dẫn](/public/pi/tap1-so10/figures/hinh-08-hieu-ung-hall-luong-tu.svg)

*Hình 8. Hiệu ứng Hall lượng tử với dạng bậc thang của độ dẫn (là nghịch đảo của điện trở), liên quan đến thay đổi bậc thang của điện trở.*

Năm 1988, Haldane công bố kết quả quan trọng là các chất lỏng lượng tử kiểu này có thể được tạo ra ngay cả khi không có từ trường. Năm 2014, kết quả này được chứng minh bằng thực nghiệm qua việc nghiên cứu biểu hiện của các nguyên tử được làm lạnh đến nhiệt độ gần độ không tuyệt đối.

Trước đó Haldane còn dự đoán một hiệu ứng kỳ lạ hơn. Năm 1982 ông công bố các công trình lý thuyết về các chuỗi nguyên tử từ có trong một số vật liệu. Các tính chất của chúng hoàn toàn khác biệt phụ thuộc vào đặc tính của các "nam châm nguyên tử". Chúng được chia thành hai loại chẵn và lẻ. Haldane đã chỉ ra rằng các nam châm chẵn tạo ra các chuỗi tôpô, còn các nam châm lẻ tạo ra các chuỗi phi tôpô.

Những nghiên cứu tiếp theo trong lĩnh vực này đưa đến việc phát hiện ra những trạng thái (pha) tôpô không chỉ cho các chuỗi hay các màng mỏng mà cho cả các vật liệu ba chiều bình thường. Như đã nhấn mạnh ở trên, các chất cách điện tôpô, các vật liệu siêu dẫn tôpô hay các kim loại tôpô đang là các đề tài nghiên cứu nóng hổi thu hút sự quan tâm của những nhà vật lý xuất sắc nhất hiện nay. Nhờ những phát minh của các nhà vật lý nhận giải thưởng Nobel năm 2016 mà ta hiểu tốt hơn các tính chất của vật chất.

Những tiến bộ trong nghiên cứu lý thuyết có thể dẫn đến việc tìm ra những vật liệu mới, thúc đẩy sự phát triển cho việc thiết kế các hệ công nghệ cao như các máy tính lượng tử, dẫn đến cuộc cách mạng trong tin học.
