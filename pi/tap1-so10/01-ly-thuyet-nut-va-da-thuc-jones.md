---
layout: pi_article
issue_slug: "tap1-so10"
volume: 1
issue: 10
year: 2017
slug: "ly-thuyet-nut-va-da-thuc-jones"
section: "Toán học từ cổ điển đến hiện đại"
title: "Lý thuyết nút và đa thức Jones (tiếp theo)"
author: "Lê Tự Quốc Thắng"
pages: "3-8"
lang: vi
permalink: /pi/tap1-so10/ly-thuyet-nut-va-da-thuc-jones/
---

*(Tiếp theo)*

## 2. Lịch sử phát triển lý thuyết nút

### 2.1. Nút trong đời sống

Nút đi vào đời sống và văn hoá loài người từ rất sớm, được sử dụng nhiều trong xây dựng, trang trí... Nút gần nghĩa với "kết", tượng trưng cho sự kết hợp. Vì vậy trong tiếng Anh, kết hôn còn được gọi là "tying the knot" (thắt nút). Trong văn hoá Trung Quốc (và ảnh hưởng sang Việt Nam) nút "đồng tâm" được in trên các thiệp cưới. Ở thế kỷ 6 nút trở thành một nghệ thuật trang trí ở Trung Quốc, rồi phát triển đến bây giờ, qua các nước lân cận. Nút "endless" (tiếng Phạn *srivatsa*, Hình trên) là một biểu tượng quan trọng trong Phật giáo, được dùng nhiều ở Tây Tạng. Bạn hãy tìm xem nó là nút nào trong bảng phân loại ở Hình 9.

Theo truyền thuyết, ở thành phố Gordium (nay thuộc Thổ Nhĩ Kỳ) khoảng thế kỷ 4 trước công nguyên có một nút buộc vào một bánh xe bò cổ, gọi là nút Gordian. Thực chất đây là một không-nút. Tương truyền rằng ai tháo gỡ được nút này sẽ trở thành bá chủ châu Á. Vì vậy sau khi đánh chiếm Gordium, Alexander Đại Đế đã tìm mọi cách để tháo nút này, nhưng không thành công. Cuối cùng ông ta dùng gươm cắt đôi nút, và tuyên bố là đã thành công trong việc gỡ nút Gordian.

Ở nhiều nơi nút được sử dụng trước khi chữ viết ra đời để ghi lại một số sự kiện (nút càng to thì sự kiện càng to), hoặc được sử dụng như là các con dấu (hay chữ ký) của các thương gia. Người Inca ở Peru sử dụng nút để đếm. Một điều thú vị là một số loài gorilla cũng biết thắt nút khi làm chỗ ở của chúng.

Tuy nhiên, trong bài này ta chỉ xét đến lý thuyết toán học của nút. Bạn đọc có thể tham khảo [7] về ứng dụng của nút trong đời sống và văn hoá.

### 2.2. Lịch sử nút: thời kỳ sơ khai

Lịch sử toán học của nút và tôpô gắn liền mật thiết với nhau. Năm 1679, G. W. Leibnitz[^1] viết rằng, ngoài giải tích (và hình học giải tích) về các đại lượng đo được, chúng ta cũng cần một loại giải tích khác làm việc trực tiếp với vị trí của các vật thể. Leibnitz gọi đây là "geometria situs" (tiếng Latin, tạm dịch là "hình học của các vị trí"). Tuy nhiên Leibnitz không đưa ra một mô hình hay thí dụ cụ thể nào của loại giải tích mới này.

Thí dụ đầu tiên, và rất ấn tượng, của *geometria situs* được đưa ra (năm 1735) bởi nhà toán học vĩ đại L. Euler, khi ông giải bài toán 7 chiếc cầu ở Königsberg[^2]. Mở đầu bài báo ngắn (nhưng có tầm ảnh hưởng rất lớn) của mình về bài toán 7 chiếc cầu, Euler nói "Ngành hình học làm việc với các đại lượng đo được đã được phát triển nhiều, nhưng còn có một ngành hình học chưa được biết đến (của Leibnitz). Ngành hình học này làm việc với các mối liên hệ giữa các vị trí của các vật thể, không liên quan đến các khoảng cách hoặc các đại lượng đo lường khác". Công trình này của Euler là định lý đầu tiên của tôpô, và đồng thời khai sinh ra ngành lý thuyết đồ thị. Tuy nhiên các khái niệm tôpô vẫn chưa được định nghĩa vào thời kỳ đó. Bạn đọc có thể xem về bài toán 7 chiếc cầu ở các sách giáo khoa về lý thuyết đồ thị, hoặc đọc trực tiếp bài báo nổi tiếng này của Euler (bản dịch tiếng Anh) tại [3].

A. T. Vandermonde (năm 1771) là người đầu tiên đề xuất nút như là một thí dụ về các đối tượng cần nghiên cứu của ngành *geometria situs*. Vandermonde nói rằng cái quan trọng không phải là chiều dài của các sợi dây, mà là cách chúng nó quấn nhau trong không gian. Tuy nhiên Vandermonde không đưa ra được lý thuyết toán học chính xác cho nút.

Người đầu tiên nghiên cứu nút một cách khoa học là nhà toán học vĩ đại K. F. Gauss. Năm 1833 Gauss đưa ra khái niệm *chỉ số kết* (linking number) của hai nút, là một số biểu thị số lần một nút quấn chung quanh nút kia. (Ta sẽ thảo luận chỉ số kết này trong Mục 3). Nếu chỉ số kết khác không thì hai nút phải "kết" với nhau và ta không thể kéo rời nút thứ nhất ra khỏi nút thứ hai. Xem thí dụ ở Hình 8.

![Hình 8. Các cặp nút với chỉ số kết khác nhau](/public/pi/tap1-so10/figures/hinh-08-chi-so-ket.svg)

*Hình 8. Cặp nút đầu tiên có chỉ số kết là 1. Hai cặp tiếp theo có chỉ số kết là 2. Còn cặp cuối cùng có chỉ số kết là bao nhiêu? Xem lời giải ở Mục 3.*

Cho hai nút, Gauss đã viết ra một công thức tích phân tính chỉ số kết của chúng. Gauss đi đến định lý về chỉ số kết này trong khi nghiên cứu một số bài toán trong vật lý, trong đó có lý thuyết trường điện từ. Sau đó Gauss cho rằng việc nghiên cứu nút là một vấn đề quan trọng của toán học, và đã khuyến khích một số học trò của mình nghiên cứu nút.

Một điều thú vị là tích phân khá đơn giản của Gauss đã được nhà toán học gốc Nga M. Kontsevich tổng quát hoá, 150 năm sau Gauss, thành một bất biến của nút. Bất biến của Kontsevich là một tích phân có nhiều bậc, mà bậc thấp nhất chính là tích phân của Gauss. Tích phân Kontsevich là một phát hiện rất hay của lý thuyết nút, và nó có liên quan nhiều đến lý thuyết số, lý thuyết biểu diễn, cũng như lý thuyết nhóm lượng tử. Một phần nhờ công trình này mà Kontsevich được nhận giải thưởng Fields năm 1998.

J. B. Listing là một trong số những học trò của Gauss nghiên cứu về nút. Trong bài báo về nút (năm 1847), Listing đã lần đầu tiên sử dụng thuật ngữ "topologie" có gốc Hy Lạp[^3] thay vì thuật ngữ Latin "geometria situs". Và ngày nay người ta tiếp tục sử dụng thuật ngữ này của Listing.[^4]

Trong những năm 1860, nhà vật lý nổi tiếng W. Thomson, tức là Nam tước Kelvin (Lord Kelvin, chính xác hơn là Baron Kelvin of Largs) đưa ra lý thuyết cho rằng "hạt nhân là nút trong ether". Sự ổn định của các nguyên tử được giải thích là từ sự ổn định của các nút. Dù lý thuyết của Thompson chỉ tồn tại 20 năm, nó làm nhiều nhà vật lý nghiên cứu nút, trong đó có P. Tait. Nhà vật lý vĩ đại J. C. Maxwell, là bạn thân của Tait, cũng có thời gian nghiên cứu nút (trong các thư từ để lại của Maxwell có nhiều phát hiện về nút, thí dụ 3 phép biến đổi Reidemeister mà đến năm 1920 được Reidemeister tìm ra). Tait muốn làm một bảng liệt kê các nút, với ý nghĩ rằng bảng phân loại này sẽ giúp ông phân loại các nguyên tố.

Phương pháp của Tait và các đồng nghiệp của ông, T. Kirk và C. N. Little, chủ yếu là thực nghiệm (empirical). Trước hết, ta liệt kê ra tất cả các lược đồ nút, thí dụ có ít hơn hay bằng 7 giao điểm. Sau đó ta sẽ loại trừ các nút tương đương nhau trong bảng này bằng phương pháp mà ai cũng có thể làm được, đó là dùng dây buộc các nút, rồi thử tìm cách biến nút này thành nút kia bằng động tác thông thường như ta gỡ nút. Nếu sau khá nhiều thời gian mà không biến được nút thứ nhất thành nút thứ hai thì ta "xem rằng" chúng nó khác nhau. Chủ yếu bằng cách này Little đã làm một bảng phân loại các nút có ít hơn hay bằng 10 giao điểm. Xem một phần của bảng này ở Hình 9. Bảng này được sử dụng mãi cho đến những năm 1970, thậm chí trong cuốn sách nổi tiếng [5] về lý thuyết nút.

![Hình 9. Một phần bảng nút của Little](/public/pi/tap1-so10/figures/hinh-09-bang-nut-little.svg)

*Hình 9. Một phần bảng nút của Little. Khi số giao điểm $$\le 7$$ ta có 15 nút đơn. Ký hiệu $$7_4$$ nghĩa là đây là nút thứ tư trong những nút có 7 giao điểm. Hình lấy từ Wikipedia.*

Vào thời điểm đó, Tait và Little không thể nào chứng minh chặt chẽ một cách toán học là hai nút khác nhau trong bảng nút của họ là thực sự khác nhau! Thậm chí nút ba lá, là nút duy nhất có 3 giao điểm (không kể đối xứng gương của nó) khác với không-nút. Tait không biết là số các nút có vô hạn hay không. Tuy nhiên Tait khám phá ra nhiều hiện tượng và đã đặt ra nhiều giả thuyết (mà đến gần đây mới chứng minh được).

Một điều thú vị là bảng nút của Little có một cặp nút, được đánh số $$10_{161}$$ và $$10_{162}$$ trong sách của Rolfsen, xem Hình 10. Năm 1973 K. Perko, lúc đó đang là sinh viên luật ở Harvard (nhưng trước đó học lý thuyết nút tại đại học Princeton) phát triển một bất biến của nút, và hy vọng dùng nó để chứng minh rằng các nút ở trong bảng của Little là khác nhau. Vì không thể phân biệt 2 nút $$10_{161}$$ và $$10_{162}$$ bằng bất biến của mình, Perko nghĩ rằng chúng là như nhau. Bằng một sợi dây Perko đã chứng minh được điều này. Cái chính là Perko đã chứng minh rằng một "định lý" của Little, định lý về một bất biến mà Little dùng để phân biệt hai nút $$10_{161}$$ và $$10_{162}$$, là sai. Trước khi tôpô đại số được Poincaré phát triển, nhiều chứng minh trong tôpô mang tính trực quan và không được chặt chẽ.

![Hình 10. Cặp nút Perko](/public/pi/tap1-so10/figures/hinh-10-cap-nut-perko.svg)

*Hình 10. Cặp nút Perko. Trông rất khác nhau, nhưng chúng tương đương. Hình lấy từ Wikipedia.*

### 2.3. Lý thuyết nút: Thời kỳ sau tôpô đại số

Mãi đến cuối thế kỷ 19 khi Poincaré đặt nền móng cho một ngành toán hoàn toàn mới, ngành tôpô đại số (mà ông gọi là "Analysis situs", tức là giải tích các vị trí), thì lý thuyết nút mới được nghiên cứu một cách bài bản, và mới có các kết quả chặt chẽ về mặt toán học. Lý thuyết nút là một phần quan trọng của tôpô số chiều thấp. Nhiều vấn đề của tôpô số chiều thấp được đưa về các vấn đề của lý thuyết nút.

Trong tôpô đại số người ta gắn cho mỗi vật thể tôpô một số các vật thể đại số, sao cho nếu hai vật thể tôpô tương đương thì các vật thể đại số tương ứng cũng tương đương. Điều này cho phép nghiên cứu các không gian tôpô bằng phương pháp đại số.[^5] Một trong những bất biến đại số mà Poincaré đưa ra đầu tiên là *nhóm cơ bản* của một không gian tôpô. Dehn và Tietze đã sử dụng *nhóm nút*, tức là nhóm cơ bản của phần bù của nút trong không gian 3 chiều, lần đầu tiên (năm 1908) chứng minh rằng nút ba lá khác không-nút.

Năm 1928 J. Alexander tìm ra được một bất biến nút, gọi là đa thức Alexander (đã được đề cập ở trên), là một đơn giản hoá của nhóm nút. Bất biến này rất dễ sử dụng vì nó là một đa thức. Việc tính đa thức Alexander của nút không khó lắm, xem Mục 3. Tuy nhiên có rất nhiều (vô hạn) nút không tương đương nhau nhưng có cùng đa thức Alexander, và cũng bằng 1 là đa thức Alexander của không-nút. Tức là đa thức Alexander không phân biệt được không-nút và các nút này.

Các công cụ của tôpô đại số, được phát triển mạnh trước những năm 1970, đã có những thành công lớn trong tôpô số chiều cao (lớn hơn hay bằng 5). Có 4–5 giải Fields dành cho các nhà tôpô đại số (hoặc liên quan mật thiết với tôpô đại số) trong thời gian 1958–1970. Nhưng các công cụ này không có hiệu quả lắm trong tôpô số chiều thấp. Một trong những lý do chính là bổ đề Whitney, một kết quả rất hay chứng minh sự tương đương của một kết luận đại số và một kết luận tôpô, chỉ đúng cho số chiều lớn hơn hay bằng 5. Theo một nghĩa nào đó, số chiều làm không gian loãng ra, và các vật thể tôpô có thể luồn lách dễ dàng hơn.

Trước những năm 1970, các công cụ của tôpô số chiều thấp sơ cấp hơn, chủ yếu là cắt ghép các mẫu đa tạp với nhau. Công cụ hơi xa rời với các ngành toán khác làm cho tôpô số chiều thấp hơi bị cô lập và ít được sự quan tâm của các chuyên gia ngoài ngành trong thời kỳ này. Nhưng sau đó nhiều ý tưởng mới đã làm tôpô số chiều thấp trở nên hấp dẫn, thành chủ lực phát triển của tôpô, lấn lướt tôpô đại số và tôpô số chiều cao.

Cuối những năm 1970 W. Thurston đưa hình học hyperbolic vào tôpô số chiều thấp và lý thuyết nút, và đưa ra giả thuyết hình học hoá đa tạp 3 chiều. Nói một cách đơn giản giả thuyết này khẳng định mọi đa tạp 3 chiều có thể cắt ra thành các mảnh nhỏ, mỗi mảnh có một cấu trúc hình học thuộc một trong 8 loại cho trước. Trong 8 loại này thì hình học hyperbolic là quan trọng nhất. Điều này rất thú vị, vì nó khẳng định mỗi một đa tạp 3 chiều (bất khả qui theo nghĩa nào đó) đều tự nhiên mang một cấu trúc hình học mà ta có thể dùng để đo đạc. Dù ta có muốn hay không muốn, thì cấu trúc hình học đó vẫn hiện hữu trong đa tạp. Điều này rất khác với đa tạp có số chiều cao hơn. Giả thuyết hình học hoá đa tạp 3 chiều của Thurston bao gồm cả giả thuyết Poincaré, khẳng định là nếu một đa tạp 3 chiều có nhóm cơ bản tầm thường thì nó là hình cầu 3 chiều.[^6] Thurston là người có những dự cảm hình học rất tốt, và ông đưa ra rất nhiều giả thuyết trong tôpô số chiều thấp.

Thurston đã chứng minh giả thuyết của mình cho nhiều trường hợp trong đó có không gian nút. Vì vậy công cụ của hình học hyperbolic được dùng để nghiên cứu nút. Nhờ công trình này Thurston đã được giải thưởng Fields năm 1982.[^7] Giả thuyết hình học hoá đa tạp 3 chiều của Thurston được giải quyết hoàn toàn năm 2003, khi G. Perelman dùng công cụ hình học vi phân giải quyết những trường hợp còn lại (trong đó có giả thuyết Poincaré). Vì công trình này Perelman được trao giải Fields (nhưng từ chối) năm 2006. Kết quả của Thurston và Perelman (đem hình học hyperbolic vào các đa tạp tôpô) và nhiều kết quả khác đã được I. Agol sử dụng để chứng minh nhiều giả thuyết cổ điển của đa tạp thấp chiều mà phát biểu của chúng không có hình học trong đó. Nhờ công trình này mà Agol đã được giải thưởng Breakthrough Prize in Mathematics (2016).

Năm 1984 nhà toán học gốc New Zealand V. Jones tình cờ phát hiện một bất biến thú vị của nút, rất khác với các bất biến khác có xuất phát từ tôpô đại số hay hình học, nay được gọi là đa thức Jones. Trong lúc nghiên cứu biểu diễn của các đại số Von Neumann, Jones tìm được một biểu diễn của nhóm bện, và dùng nó để định nghĩa bất biến của nút. Mới đầu ông ta nghĩ là mình chỉ tìm lại được đa thức Alexander. Nhưng thật ra ông ta đã tìm được một bất biến mới, và làm ngạc nhiên các nhà tôpô. Các tính chất của đa thức Jones và việc chứng minh sự tồn tại của nó rất đơn giản, và các nhà tôpô gãi đầu hỏi nhau tại sao chúng ta không phát hiện ra đa thức này sớm hơn mà phải đợi một người "ngoại đạo" là Jones. Thật ra điều này cũng xảy ra nhiều trong khoa học, có những người khi giải quyết vấn đề khác, ở ngành hoàn toàn khác, có thể khám phá ra những kết quả mà người trong ngành không tưởng tượng được. Một phần là họ không đi theo lối mòn của những người trong ngành đang đi, và phần nữa họ nhìn bài toán dưới một góc hoàn toàn khác, cho nên có thể thấy được những điều khác.

Phát hiện của Jones dẫn đến việc phát hiện ra rất nhiều bất biến mới của nút, tất cả đều là đa thức. Đây là kết quả của Kauffman, Reshetikhin, Turaev, và nhiều người khác với sự giúp đỡ của lý thuyết nhóm lượng tử được phát triển bởi nhóm các nhà toán học và vật lý lý thuyết ở Leningrad–St Petersburg (L. Faddev và cộng sự), V. Drinfeld (lúc đó ở Kharkov, Ukraine) và K. Jimbo (Kyoto, Nhật). Nếu trước đây ta chỉ có đa thức Alexander, thì nay ta có đến vô hạn các đa thức bất biến của nút! Các giả thuyết của Tait đặt ra từ thế kỷ 19, không chứng minh được bằng các phương pháp cổ điển, đã được giải quyết nhanh gọn bằng cách sử dụng đa thức Jones. Trong Mục 3 ta sẽ trình bày lý thuyết đa thức Jones.

Một trong những vấn đề còn bí ẩn và rất thú vị là sự liên hệ giữa đa thức Jones và bất biến cổ điển như nhóm nút. Nhóm nút gần như hoàn toàn xác định nút. Với một lớp rất lớn các nút, nhóm nút xác định hoàn toàn nút. Vậy nếu nhóm nút của một nút trong lớp này được cho, làm sao để tính được đa thức Jones? Đây là một câu hỏi vẫn chưa có câu trả lời.

Không tìm được mối liên hệ trực tiếp giữa đa thức Jones và tôpô cổ điển, nhưng các nhà toán học qua việc nghiên cứu đa thức Jones tìm thấy mối liên hệ giữa lý thuyết nút và nhiều ngành khác tưởng chừng rất xa như lý thuyết đại số Lie, lý thuyết số, vật lý thống kê,..., và đặc biệt là lý thuyết trường lượng tử trong vật lý (qua công trình của E. Witten). Những mối liên hệ này làm lý thuyết nút trở nên hấp dẫn, thu hút sự quan tâm của nhiều chuyên gia ở các lãnh vực khác. Ông Rolfsen, tác giả cuốn sách kinh điển về nút [5], nói rằng sau phát hiện của Jones, số người làm lý thuyết nút tăng lên khoảng 10 lần. Nhiều cấu trúc đại số quan trọng đã thoát thai hoặc liên quan rất chặt chẽ với lý thuyết nút, như lý thuyết đại số phẳng, lý thuyết nhóm lượng tử... Năm 1990 Drinfeld, Jones, Witten là 3 trong số 4 người được giải Fields, và cả 3 đều có công trình liên quan đến lý thuyết nút. Nếu trước năm 1974 các công trình giải Fields về tôpô đại số đều liên quan đến đa tạp nhiều chiều, thì từ năm 1978 trở về sau, các công trình giải thưởng Fields về tôpô hoặc liên quan nhiều đến tôpô (có khoảng 8–9 giải Fields như vậy) đều là tôpô số chiều thấp.

Những năm 1990 còn chứng kiến sự ra đời của nhiều bất biến mới: đồng điều Floer, bất biến Seiberg-Witten, bất biến Ozsváth-Szabo. Một điểm chung của các bất biến này và đa thức Jones là chúng đều được đặt trong một cái khung gọi là *lý thuyết trường tôpô lượng tử*. M. Atiyah đã nói trường tôpô lượng tử là một phương pháp mới để nghiên cứu tôpô số chiều thấp. Với nhiều bất biến mới, rất nhiều giả thuyết trong lý thuyết nút và tôpô số chiều thấp đã được chứng minh trong những năm gần đây. Một trong những kết quả thú vị của các lý thuyết mới trong tôpô số chiều thấp là không gian Euclide 4 chiều $$\mathbb{R}^4$$ có vô hạn (continuum) cấu trúc khả vi khác nhau, trong khi nếu $$n \neq 4$$ thì không gian $$n$$ chiều $$\mathbb{R}^n$$ chỉ có một cấu trúc khả vi duy nhất.

Ngoài ra gần đây lý thuyết nút cũng được sử dụng trong sinh học để nghiên cứu DNA, và trong lý thuyết máy tính lượng tử. Microsoft đã thuê M. Freedman, một nhà tôpô được giải Fields năm 1984, để nghiên cứu lý thuyết máy tính lượng tử dựa trên cơ sở tôpô lượng tử – lý thuyết bất biến Jones.

Bạn đọc có thể tìm hiểu thêm về lịch sử lý thuyết nút và ứng dụng của nó ở [4, 8, 1, 6].

*(Còn tiếp)*

## Tài liệu tham khảo

1. Erica Flapan. *When topology meets chemistry*. Outlooks. Cambridge University Press, Cambridge; Mathematical Association of America, Washington, DC, 2000. A topological look at molecular chirality.
2. Joel Hass, Jeffrey C. Lagarias, and Nicholas Pippenger. The computational complexity of knot and link problems. *J. ACM*, 46(2):185–211, 1999.
3. James R. Newman. *The world of mathematics*. Vols. I–IV. Simon & Schuster, New York, 1956. A small library of the literature of mathematics from A'h-mosé the Scribe to Albert Einstein, presented with commentaries and notes.
4. Józef H. Przytycki. History of the knot theory from Vandermonde to Jones. In *XXIVth National Congress of the Mexican Mathematical Society (Spanish)* (Oaxtepec, 1991), volume 11 of *Aportaciones Mat. Comun.*, pages 173–185. Soc. Mat. Mexicana, México, 1992.
5. Dale Rolfsen. *Knots and links*. Publish or Perish, Inc., Berkeley, Calif., 1976. Mathematics Lecture Series, No. 7.
6. De Witt Sumners. DNA, knots and tangles. In *The mathematics of knots*, volume 1 of *Contrib. Math. Comput. Sci.*, pages 327–353. Springer, Heidelberg, 2011.
7. J. C. Turner and P. van de Griend, editors. *History and science of knots*, volume 11 of *Series on Knots and Everything*. World Scientific Publishing Co., Inc., River Edge, NJ, 1996.
8. Pieter van de Griend. A history of topological knot theory. In *History and science of knots*, volume 11 of *Ser. Knots Everything*, pages 205–260. World Sci. Publ., River Edge, NJ, 1996.

---

[^1]: Người độc lập và cùng thời với I. Newton sáng lập ra giải tích (lý thuyết vi tích phân).
[^2]: Thành phố Königsberg, ngày nay là Kaliningrad, nằm trên hai bờ $$A_1$$ và $$A_2$$ của một con sông và có hai đảo $$B_1$$ và $$B_2$$ giữa lòng sông. Bảy chiếc cầu nối hai bờ và hai đảo như trong sơ đồ sau:
    ![Sơ đồ 7 chiếc cầu ở Königsberg](/public/pi/tap1-so10/figures/konigsberg-bridges.svg)
    Dân chúng thành phố Konigsberg muốn biết có thể hay không đi dạo quanh thành phố, bắt đầu từ một điểm nào đó hoặc ở đất liền hoặc trên một đảo, đi qua tất cả các cầu, và mỗi cầu chỉ qua đúng một lần? Euler chứng minh rằng câu trả lời là không. Chúng ta có thể thấy rằng trong bài toán này, chiều dài các cầu, diện tích các đảo, cầu cong hay thẳng, đảo tròn hay vuông, là không quan trọng. Cái quan trọng là vị trí tương đối giữa các cầu, các đảo, và hai bờ. Đây là một thí dụ của "geometria situs".
[^3]: Từ này là ghép hai từ của tiếng Hy Lạp: "topos" nghĩa là vị trí, và "logos" nghĩa là lý lẽ, nghiên cứu.
[^4]: Listing, độc lập với Mobius, đã tìm ra mặt Mobius, được cho là trước cả Mobius. Ít ra là công trình của Listing về mặt Mobius xuất bản trước công trình của Mobius.
[^5]: Với toạ độ Descartes trong hình học, chúng ta có thể nghiên cứu hình học bằng đại số, nhưng về bản chất thì các vật thể đại số xuất hiện trong tôpô đại số rất khác với toạ độ, và phức tạp hơn.
[^6]: Giả thuyết Poincaré là một trong 7 bài toán thiên niên kỷ, được chọn lọc và đề xuất bởi M. Atiyah, với giải thưởng 1 triệu dollars cho mỗi bài.
[^7]: Thực ra 1983. Vì biến cố chính trị ở Ba Lan nên đại hội toán học năm 1982 được dời lại năm 1983.
