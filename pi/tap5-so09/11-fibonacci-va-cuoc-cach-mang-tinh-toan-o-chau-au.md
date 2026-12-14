---
layout: pi_article
issue_slug: "tap5-so09"
volume: 5
issue: "9"
year: 2021
slug: "fibonacci-va-cuoc-cach-mang-tinh-toan-o-chau-au"
section: "Lịch sử Toán học"
title: "Fibonacci và cuộc cách mạng tính toán ở châu Âu"
author: "Nguyễn Hoàng Vũ"
pages: "44–50"
lang: vi
permalink: /pi/tap5-so09/fibonacci-va-cuoc-cach-mang-tinh-toan-o-chau-au/
---

*Nguyễn Hoàng Vũ[^1]*

[^1]: Viện Sinh học và Môi trường Đông Dương.

*Fibonacci thường được nhắc đến nhờ dãy số mang tên ông. Thế nhưng, vai trò của ông trong lịch sử còn lớn hơn nhiều. Chúng ta hãy cùng tìm hiểu những đóng góp của ông cho sự phát triển và truyền bá toán học ở châu Âu.*

### 1. Số học thời Trung cổ ở châu Âu

Cho đến tận thế kỷ 13, tất cả các tính toán trong đời sống ở châu Âu đều sử dụng các chữ số La Mã. Các chữ số này giúp người ta đếm và đánh số các sự vật thường gặp một cách khá thuận tiện. Để tiến hành tính toán với các số dạng này, người ta sử dụng các thiết bị được gọi là “bảng đếm” (counting board).

Bảng đếm gồm các dòng và các đường kẻ xen kẽ. Các đường kẻ ứng với các lũy thừa của 10: $$\text{I}$$ (1), $$\text{X}$$ (10), $$\text{C}$$ (100), $$\text{M}$$ (1000). Các dòng ứng với các chữ số ở giữa chúng: $$\text{V}$$ (5), $$\text{L}$$ (50), $$\text{D}$$ (500). Khi tiến hành phép cộng, người ta dùng các hòn bi biểu diễn số lượng chữ số mỗi loại của từng số ở các dòng và đường kẻ tương ứng.

Sau đó, phép cộng được tiến hành từ chữ số nhỏ nhất theo quy tắc gộp khá dễ hiểu:

$$5\text{I} = \text{V},\quad 2\text{V} = \text{X},\quad 5\text{X} = \text{L},\quad 2\text{L} = \text{C},\quad 5\text{C} = \text{D},\quad 2\text{D} = \text{M}.$$

Đây là một quá trình động, sau khi tính xong cả hai số ban đầu cũng như các bước trung gian sẽ biến mất và ta chỉ còn lại kết quả cuối cùng. Do đó, người ta không có cách nào kiểm tra lại phép tính đã thực hiện.

![Minh họa phép cộng với bảng đếm](/public/pi/tap5-so09/figures/fig15-bang-dem-phep-cong.svg)
*Hình 2. Minh họa phép cộng với bảng đếm.*

Phép trừ cũng có thể được tiến hành tương tự bằng việc trừ theo từng hàng trên bảng đếm. Ta có thể thấy một quy trình như vậy trong quá trình thu thuế của nước Anh ở thế kỷ 12. Trên một cái bàn, người ta đặt một mảnh vải lớn được kẻ ô bàn cờ (được gọi là Exchequer, theo tiếng Pháp là bàn cờ). Mỗi cột sẽ biểu diễn từng hàng ứng với các giá trị khác nhau. Một nhân viên sẽ đặt các quân cờ biểu diễn số tiền mà một quý tộc đã nộp. Một nhân viên khác biểu diễn con số mà quý tộc này phải nộp. Nếu hai số trừ hết cho nhau thì việc đóng thuế sẽ hoàn thành. Kết quả của phép tính được một người khác tiến hành ghi chép. Do đặc điểm này mà bộ phận quản lý quốc khố của Vương quốc Anh vẫn còn có tên gọi là Exchequer.

So với phép cộng và phép trừ, việc tiến hành phép nhân với các chữ số La Mã lại không đơn giản như vậy. Nếu nhân một số với một số nhỏ, ví dụ $$\text{MMCIII}$$ với $$\text{V}$$[^2], người ta có thể tiến hành các phép cộng liên tiếp. Với những trường hợp khác, việc tiến hành nhân, dù có các công cụ hỗ trợ như bảng đếm hoặc các công cụ tương tự đều cần sử dụng nhiều mẹo vặt hoặc quy tắc rối rắm. Phép chia thì lại càng khó khăn hơn. Ngoài một số công việc đơn giản, tính toán chữ số La Mã không thể giải quyết được những bài toán phức tạp hơn, cản trở sự phát triển của nhiều ngành nghề ở châu Âu, đặc biệt là khoa học và thương nghiệp. Việc chuyển đổi sang một hệ thống tính toán thuận tiện hơn trở thành một nhu cầu.

[^2]: Nghĩa là nhân 2103 với 5, người biên tập.

### 2. Fibonacci và sự ra đời của *Liber abaci*

Từ thế kỷ 11, sự suy giảm sức mạnh trên biển của đế quốc Byzantine và các thế lực Hồi giáo đã tạo điều kiện để các thành phố ven biển ở Italia phát triển hàng hải và thương nghiệp. Cuối thế kỷ 12, nước Cộng hòa Pisa đang phát triển mạnh mẽ, trở thành một trung tâm kinh tế và văn hóa ở khu vực Địa Trung Hải. Nhờ vị trí thuận lợi nằm ở giao điểm của hai dòng sông cách biển 15 km và có hải quân mạnh, Pisa có thể thuận lợi phát triển giao thương, thu hút các thương nhân trao đổi hàng hóa giữa cả ba châu lục Âu, Á, Phi. Do đặc thù đó, Pisa được lãnh đạo bởi tầng lớp thương nghiệp, giảm bớt sự lệ thuộc vào các thể chế phong kiến khác ở Châu Âu lúc đó, tạo nên một xã hội tương đối tự do và cởi mở.

Fibonacci, tên thật là Leonardo, sinh năm 1170 ở thành phố Pisa. Tòa tháp Pisa (sau này trở thành tháp nghiêng nổi tiếng) bắt đầu được xây dựng hai năm sau đó. Theo thông lệ thời đó, ông còn được gọi là Leonardo Pisano. Cha ông, Guilichmus, là một thương nhân sau trở thành nhân viên hải quan. Tên Fibonacci là do một nhà sử học người Pháp, Guilaume Libri, đặt.

Khi còn nhỏ, sau khi hoàn tất khóa học của Nhà Thờ về đọc viết và làm tính cơ bản, Leonardo đã học một số thao tác số học với bảng đếm ở nơi làm việc của một người bạn của cha. Năm 14 tuổi, ông đến thành phố Bugia ở Bắc Phi (ngày nay thuộc Algeria) nơi cha mình đang làm nhiệm vụ ngoại giao cho Pisa.

Tại Bugia, ông đã được tiếp xúc với các tài liệu cũng như thực tiễn cuộc sống về các chữ số Ả rập (có nguồn gốc từ Ấn Độ) và cách tính toán bằng cách đặt phép tính trên giấy với các chữ số này. Sau một giai đoạn tìm tòi học hỏi về phương pháp tính toán ở nhiều nơi khác nhau (Ai Cập, Syria, Hy Lạp, Sicily, Provence ở Pháp) trong các chuyến giao thương, Leonardo đi đến nhận định rằng cách tính toán có nguồn gốc từ Ấn Độ có ưu thế hơn hẳn so với cách tính toán bằng chữ số La Mã đang được sử dụng ở châu Âu.

Năm 1202, ở Pisa, ông xuất bản cuốn sách của mình, có tên *Liber abaci* (tạm dịch: *Sách về tính toán*), để phổ biến phương pháp tính trên. Ấn bản lần 2 (năm 1228) được viết dễ hiểu hơn chú trọng đến các ứng dụng trong thực tiễn với các bảng cửu chương và một số lượng lớn ví dụ để người đọc có thể nhìn và làm theo.

*Liber abaci* mô tả về 9 chữ số Ấn độ 1, 2, 3, 4, 5, 6, 7, 8, 9, cùng với chữ số 0, cách thực hiện các phép tính cộng, trừ, nhân, chia sử dụng các chữ số này, các thao tác liên quan đến phân số, hỗn số và căn, các cách giải các bài toán thực tế thường gặp trong thương mại: buôn bán, trao đổi hàng đổi hàng, chia lãi, quy đổi tiền dựa trên thành phần kim loại... Cuốn sách còn trình bày các phương pháp khác nhau giải các bài toán đố (thường liên quan đến tỷ số và tỷ lệ thức) cùng một số bài toán hình học có liên quan đến số học và đại số. Khác với những cuốn sách mang tính hàn lâm thời bấy giờ, *Liber abaci* được viết dưới góc nhìn của một người thực hành toán học với những trải nghiệm trong đời sống thực tiễn của tác giả.

![Nhân lưới giữa 712 và 23, và nhân lưới 4566 với 2572](/public/pi/tap5-so09/figures/fig16-nhan-luoi-fibonacci.svg)
*Hình 6. a) Kết quả nhân lưới giữa 712 và 23. Các chữ số được nhân theo cặp và điền vào ô tương ứng. Các số được cộng theo đường chéo để cho ra kết quả. b) Nếu phép cộng theo đường chéo có kết quả hai chữ số, hàng chục sẽ được sang đường chéo bên cạnh.*

Về phép nhân, Fibonacci trình bày cách nhân các số nhiều chữ số theo dạng lưới, tiền thân của cách nhân thông dụng của chúng ta ngày nay. Đồng thời, ông cũng cung cấp một số mẹo để kiểm tra lại kết quả phép tính nhân. Chẳng hạn, ta có thể tìm số dư của một số khi chia cho 9 bằng cách tìm số dư khi đem tổng các chữ số của nó chia cho 9. Do đó, ta có thể kiểm tra lại tích bằng cách tìm số dư của nó khi chia cho 9, xem có khớp với số dư khi chia cho 9 của tích các số dư khi chia cho 9 của hai thừa số không (theo ngôn ngữ toán học hiện đại, ta phải có: $$ab \bmod 9 = ((a \bmod 9) \cdot (b \bmod 9)) \bmod 9$$).

Ngoài các bài toán có tính thực tiễn, Fibonacci còn đưa ra các bài toán đố với các tình huống giả tưởng khác nhau cùng một số bài toán mang tính giải trí. Trong đó, bài toán nổi tiếng nhất là bài toán về đàn thỏ:

“Giả sử có một cặp thỏ mới sinh, một đực và một cái. Thỏ trưởng thành và cặp đôi khi một tháng tuổi. Sau khi cặp đôi một tháng, tức khi thỏ cái được hai tháng tuổi, nó sẽ cho ra đời một cặp mới, cũng một đực và một cái. Giả sử rằng thỏ không bị chết và con cái luôn sinh ra một cặp một đực một cái mỗi tháng. Hỏi có bao nhiêu cặp thỏ sau một năm.”

Đây cũng chính là bài toán cho ra đời dãy số Fibonacci nổi tiếng.

### 3. Cuộc cách mạng về tính toán

Từ cuối thế kỷ 13 cho đến thế kỷ 15, dưới ảnh hưởng của *Liber abaci*, đã có đến hàng nghìn cuốn sách, với chất lượng ở các mức độ khác nhau, được xuất bản để hướng dẫn cách tính toán theo các chữ số mới. Các trường dạy cách tính toán mới này cho trẻ em cũng được mở ở nhiều nơi ở Italia. Chúng thường được các thương nhân thành lập để đào tạo con cái mình phục vụ cho công việc sau này. Các giáo viên được thuê theo hợp đồng từ một đến ba năm với các ưu đãi về thuế và hỗ trợ phúc lợi khác. Nhiều người trưởng thành cũng tham gia học để phục vụ nghề nghiệp của mình. Như ở Florence, từ năm 1340 đến 1510 có khoảng 20 trường như vậy với số học sinh mỗi năm lên đến hàng nghìn, một con số khá lớn so với dân số thành phố lúc đó. Học viên sau khi nắm được các kỹ thuật số học cơ bản với các chữ số Ả rập sẽ được hướng dẫn về các bài toán liên quan đến buôn bán, đổi tiền, chia lợi nhuận, cách tính tiền lương... Những cuốn sách phỏng theo *Liber abaci* được dùng làm giáo trình trong những trường dạy tính toán như vậy.

Với sự phát triển của hàng hải ở khu vực Địa Trung Hải sau Fibonacci, các công ty thương nghiệp lớn dần hình thành, đòi hỏi phải có một đội ngũ chuyên nghiệp xử lý sổ sách. Các loại hình kinh doanh mới như ngân hàng và bảo hiểm cũng được ra đời. Cách thức tính toán mới được chấp nhận do ưu thế vượt trội về hiệu quả và khả năng lưu trữ, ghi chép so với cách cũ sử dụng số La Mã và bảng đếm.

Tuy vậy, quá trình chuyển đổi cũng không diễn ra ngay lập tức. Với công chúng, những người ít có hiểu biết về phương pháp mới, các tính toán trên giấy không mang tính trực quan với họ. Khi tính trên bàn tính, người ta nhìn thấy luôn các viên bi có thể đếm được. Trong khi đó, với phép tính trên giấy, người ta chỉ thấy toàn những ký hiệu, thậm chí có cả ký hiệu cho trường hợp không có gì cả (số 0) – một khái niệm tương đối trừu tượng vào thời bấy giờ. Những chữ số xa lạ có nguồn gốc từ một nền văn minh khác cũng khiến không ít người nghi ngại. Thêm vào đó, do hình dạng các chữ số này không được thống nhất và không phải ai cũng biết, đã có một số đối tượng lợi dụng để lừa đảo dẫn đến một số nơi cấm dùng các chữ số mới này.

Nhiều người đang tính toán bằng các chữ số La Mã với bàn tính cũng không muốn học kiến thức mới hoặc không chấp nhận sự cạnh tranh. Ví dụ như hiệp hội đổi tiền ở Florence thông báo không cho phép các thành viên sử dụng chữ số Ả rập vào năm 1299.

Tuy nhiên, sự phát triển kinh tế cùng các nhu cầu xử lý số liệu của nó đã làm cho việc thay đổi là không thể tránh khỏi. Các chữ số mới đã trở thành “các con số của thương mại” và hoàn toàn thay thế các chữ số La Mã ở Italia vào cuối thế kỷ 15. Một nhân vật nổi bật của giai đoạn này là Luca Pacioli. Ông là tác giả của *Summa de arithmetica, geometria, proportioni et proportionalita* (Tổng kết về số học, hình học, tỷ lệ và quan hệ tỷ lệ). Đây là một phiên bản của *Liber abaci* được mở rộng ra với các nội dung về số học trong kế toán được thêm vào. Pacioli được coi là cha đẻ của ngành kế toán hiện đại với sự phát minh ra quy trình ghi sổ kép. Với mỗi một công ty, người ta sẽ lưu dữ liệu theo hai cột: Nợ và Có. Mỗi một giao dịch sẽ xuất hiện là Nợ ở một mục và Có ở một mục khác. Do đó, việc cân bằng sổ sách và kiểm tra gian lận có thể được tiến hành một cách hệ thống. Số học đã bắt đầu thay đổi thương nghiệp và cả lịch sử của châu Âu. Chính bản thân Pacioli cũng thừa nhận sự kế thừa từ *Liber abaci* trong cuốn sách của mình.

Ngoài Italia, quá trình diễn ra chậm hơn ở các nước châu Âu khác. Ngay cả khi các chữ số Ả rập đã được chấp nhận, việc đặt phép tính trên giấy vẫn chưa thay thế hoàn toàn được bàn tính. Nhiều cuốn sách dạy tính toán ở các thế kỷ 16 vẫn hướng dẫn sử dụng bàn tính, kể cả cho các chữ số Ả rập. Tất nhiên, việc đặt phép tính trên giấy dùng các chữ số Ả rập, với những lợi thế đặc biệt cho phép nhân, chia đã dần trở thành phương pháp chủ đạo cho đến ngày nay.

Một điều đáng chú ý là trước Fibonacci, một nhà toán học Pháp, Gerbert d’Aurillac (950 – 1003) – người sau này trở thành giáo hoàng Sylvester II, cũng đã có ý tưởng thay thế chữ số La Mã. Sau khi tiếp xúc với các chữ số Ả rập khi học ở Catalonia (nằm sát với các vương quốc Hồi giáo ở Tây Ban Nha thời Trung cổ), Gerbert đã đưa ra một bảng tính cải tiến, thay các viên bi bằng các quân cờ có chữ số. Tuy vậy, cải tiến này mang nặng tính hình thức, không sử dụng chữ số 0, khá lủng củng do phải liên tục thay quân cờ khi tính toán, do đó không tận dụng được ưu điểm của những chữ số mới này. Trong vòng 150 năm sau cuốn sách của Gerbert về dạng bảng tính mới này, có đến 15 cuốn sách của các thầy tu khác viết về chủ đề này. Tất cả chúng đều buồn tẻ, phức tạp và cách tính toán của Gerbert chỉ được lưu truyền trong một bộ phận giáo chức tôn giáo còn bình dân thì hầu như không biết gì về nó.

Trong khi đó, thắng lợi của cuộc cách mạng mà Fibonacci tiến hành ba thế kỷ sau Gerbert có được do sự xuất sắc của tác phẩm *Liber abaci*. Các nội dung trong sách mang tính thực tiễn phù hợp với nhu cầu của thời đại, đặc biệt là thương nghiệp. Sách có số lượng lớn ví dụ minh họa với lời giải kèm theo để người học có thể luyện tập. Cách giải các dạng toán được trình bày với các quy tắc rõ ràng cùng các bài tập dạng “thay số” có thể áp dụng ngay cho các trường hợp thực tế tương tự. Những kiến thức từ các tài liệu trước đó, chủ yếu bằng tiếng Ả rập, đã được Fibonacci tiến hành chọn lọc, bổ sung và cải tiến cho phù hợp với nhu cầu của thời đại mình. Có thể nói, *Liber abaci* đã định hình về mặt sư phạm cho cách viết sách dạy toán cho nhiều thế kỷ sau, thậm chí đến thời hiện đại.

### 4. Lời kết

Nhược điểm duy nhất của *Liber abaci* là nó được viết bằng tiếng Latin nên không được truyền bá rộng rãi như các cuốn sách ăn theo nó. Tuy các cuốn sách dạy tính toán bằng nhiều ngôn ngữ khác nhau được viết sau đó hầu hết đều dựa trên *Liber abaci*, tên của Fibonacci không được các tác giả nhắc đến (vào thời đó, việc trích dẫn nguồn tư liệu và vấn đề bản quyền còn chưa được trọng). Đến thế kỷ 18, Fibonacci đã bị lịch sử lãng quên, lẫn vào giữa hàng nghìn tác giả thuộc trào lưu mà ông khởi xướng. Nhà toán học Pietro Cossali (1748 – 1815) sau khi bắt gặp tên của ông trong cuốn sách của Pacioli mới đi tiến hành tìm hiểu tài liệu lịch sử về Fibonacci và viết sách về ông. Sự kiện này cũng đánh dấu sự ra đời của ngành lịch sử toán học.

Sau một quá trình nghiên cứu lâu dài (đến tận năm 2003) với sự đóng góp của nhiều nhà khoa học sau Cossali, người ta đã có thể khẳng định chắc chắn vai trò của Fibonacci với tư cách người khởi đầu cho cuộc cách mạng đem số 0 đến với châu Âu. Hầu hết những gì chúng ta biết về Fibonacci ngày nay là do quá trình nghiên cứu lịch sử này.

Ngày nay, *Liber abaci* vẫn là một cuốn sách đáng quan tâm, không những cho ngành lịch sử toán học, mà còn cho những người dạy và học toán cũng như bất cứ ai yêu thích toán học.

**Tài liệu tham khảo**

1. Brown, N. M. (2010). *The Abacus and the Cross: The Story of the Pope who brought the Light of Science to the Dark Ages*. Basic Books.
2. Devlin, K. (2012). *The Man of Numbers: Fibonacci*. Bloomsbury.
3. Kaplan, R. (1999). *The nothing that is, a natural history of zero*. Oxford University Press.
4. Oliver, J. (1997). Calculations in Medieval Europe. *Mathematics in School*, 26(3), 12 – 14.
