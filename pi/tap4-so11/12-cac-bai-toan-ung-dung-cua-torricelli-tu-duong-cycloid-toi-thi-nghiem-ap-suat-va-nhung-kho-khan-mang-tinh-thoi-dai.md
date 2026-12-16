---
layout: pi_article
issue_slug: "tap4-so11"
volume: 4
issue: 11
year: 2020
slug: "cac-bai-toan-ung-dung-cua-torricelli-tu-duong-cycloid-toi-thi-nghiem-ap-suat-va-nhung-kho-khan-mang-tinh-thoi-dai"
section: "Lịch sử Toán học"
title: "Các bài toán ứng dụng của Torricelli: Từ đường cycloid tới thí nghiệm áp suất và những khó khăn mang tính thời đại"
author: "Nguyễn Hoàng Vũ (Viện Sinh học và Môi trường Đông Dương)"
pages: "49-53"
lang: vi
permalink: /pi/tap4-so11/cac-bai-toan-ung-dung-cua-torricelli-tu-duong-cycloid-toi-thi-nghiem-ap-suat-va-nhung-kho-khan-mang-tinh-thoi-dai/
---

*LTS. Pi tiếp tục giới thiệu những đóng góp quan trọng của Torricelli vào Toán học và Khoa học. Do những hoàn cảnh lịch sử, những đóng góp của ông đã không được người đương thời đánh giá đúng đắn. Sự ra đi quá sớm của ông là một tổn thất không nhỏ cho nền khoa học Italia.*

## 1. Torricelli và đường cycloid

Cũng không có gì quá ngạc nhiên khi Torricelli nghiên cứu về đường cycloid. Người thầy Galileo của ông là nhà toán học đầu tiên quan tâm đến đường cong này. Trong một lá thư cho Cavalieri năm 1640, Galileo nói rằng ông đã nghĩ về đường cycloid trong suốt 50 năm. Cũng chính Galileo là người đã đặt tên cho đường cong này theo tiếng Hy Lạp, cycloid có nghĩa: giống với đường tròn. Torricelli đã tiếp bước thầy mình và tính được diện tích của phần nằm dưới đường cong cycloid.

![Hình 1: Định nghĩa đường cycloid](/public/pi/tap4-so11/figures/fig32-cycloid-def.svg)

*Hình 1. Đường cycloid là quỹ đạo của một điểm trên một đường tròn khi đường tròn này lăn không trượt trên mặt phẳng nằm ngang. Đường nét đứt trong hình là quỹ đạo của điểm $$A$$ trong quá trình chuyển động này.*

Chúng ta hãy cùng tìm hiểu chứng minh của Torricelli. Xét một đường cong cycloid $$ABC$$ được sinh ra khi đường tròn $$CDEF$$ lăn không trượt trên đoạn $$AF$$[^1] (từ điểm $$F$$ tới điểm $$A$$). Lấy hai điểm $$H$$ và $$I$$ cách đều tâm $$G$$ trên đường kính $$CF$$. Kẻ $$HB, IL$$ và $$CM$$ song song với $$FA$$ ($$B, L$$ nằm trên đường cycloid). Các hình bán nguyệt $$OBP$$ và $$MLN$$ đi qua $$B$$ và $$L$$ sẽ bằng với hình bán nguyệt $$CDF$$ và tiếp xúc với mặt ngang ở $$P$$ và $$N$$.

![Hình 2: Chứng minh diện tích miền cycloid của Torricelli](/public/pi/tap4-so11/figures/fig33-torricelli-cycloid-proof.svg)

*Hình 2. Chứng minh diện tích miền cycloid của Torricelli.*

Các đoạn $$HD, IE, XB$$ và $$QL$$ bằng nhau. Các cung $$OB$$ và $$LN$$ cũng bằng nhau. Tương tự, do $$CH = IF$$, $$CR$$ và $$UA$$ cũng bằng nhau. Do đường tròn lăn không trượt nên $$AF$$ cũng bằng với độ dài của các cung bán nguyệt (ví dụ $$MLN$$). Tương tự, cung $$LN$$ có độ dài bằng đoạn $$AN$$ do khi đường tròn lăn đến $$N$$ thì điểm ban đầu tại $$A$$ sẽ chuyển động đến $$N$$. Cung $$LM$$ sẽ có độ dài bằng đoạn $$NF$$. Tương tự, cung $$BP$$ có độ dài bằng đoạn $$AP$$ và cung $$BO$$ có độ dài bằng đoạn $$PF$$.

Do đó, $$AN = PF$$. Từ tính chất của các đường song song (tức định lý Thales) $$AT = SC$$. Mà $$CR = AU$$ nên $$UT = SR$$. Hai đoạn thẳng $$LU$$ và $$BR$$ khi cộng lại sẽ bằng với $$LQ$$ và $$BX$$ cộng lại và cũng bằng với $$EI$$ cộng $$DH$$. Tính chất này đúng với mọi cặp $$H, I$$ cách đều tâm $$G$$. Tất cả mọi đường thẳng tạo thành hình $$ALBCA$$ sẽ có tổng độ dài bằng với tất cả mọi đường thẳng tạo thành hình bán nguyệt $$CDEF$$.

Mà tam giác $$ACF$$ có diện tích bằng hai lần hình bán nguyệt $$CDEF$$ (do $$AF$$ bằng với độ dài cung $$CDEF$$). Do vậy, toàn bộ miền cycloid $$ALBCFA$$ sẽ có diện tích bằng $$1{,}5$$ lần diện tích tam giác $$ACF$$ và bằng ba lần hình bán nguyệt $$CDEF$$.

Cách chứng minh trên của Torricelli bắt nguồn từ phương pháp “các khoảng không thể phân chia” (indivisible) của Cavalieri[^2]. Trong đó, các đường thẳng được coi là một tập hợp vô hạn các điểm không có kích thước, diện tích bao gồm vô số các đường thẳng không có độ rộng và thể tích thì gồm vô số các mặt phẳng không có độ dày. Ta có thể tính tổng các đại lượng như vậy để cho ra độ dài, diện tích và thể tích. Phương pháp này được Cavalieri phát biểu như sau: nếu hai hình/khối có độ cao bằng nhau được cắt bởi các đường thẳng/mặt phẳng song song sao cho mỗi cặp độ dài/diện tích khớp nhau thì hai hình này diện tích/thể tích bằng nhau. Cách làm này là công cụ phổ biến để tính thể tích cho đến khi phép tính tích phân xuất hiện vào cuối thế kỷ 17. Trong các công trình của mình, Torricelli cũng đã dùng phương pháp này để tính thể tích của nhiều hình khác nhau.

![Hình 3: Các đoạn không thể chia của Cavalieri để tính thể tích](/public/pi/tap4-so11/figures/fig34-cavalieri-indivisibles.svg)

*Hình 3. Các đoạn không thể chia của Cavalieri để tính thể tích.*

Cách tiếp cận này cũng được Torricelli áp dụng vào các bài toán động học. Nếu vận tốc tức thời được biểu diễn bằng một đường thẳng thì miền tạo bởi tất cả các đường thẳng này sẽ có diện tích bằng quãng đường đi được, cho các chuyển động đều lẫn không đều. Phương pháp này rất gần với cách lấy tích phân trong cơ học ngày nay.

Tuy nhiên, cũng chính đường cycloid đã mang đến cho Torricelli nhiều rắc rối. Năm 1644, trong cuốn sách *Opera Geometrica* của mình, Torricelli viết: “Người ta vẫn đặt câu hỏi về diện tích của miền cycloid so với đường tròn tạo ra nó. Chúng tôi đã chỉ ra rằng (và tạ ơn Chúa) đáp án là $$3$$”. Khi đọc được những dòng này, một nhà toán học ở Pháp, Gilles Personne de Roberval đã rất tức tối.

Bản thân Roberval cũng đã tính ra được kết quả này sử dụng các đoạn không thể chia của Cavalieri theo một cách khác. Cùng lúc với điểm $$P$$ sinh ra đường cycloid khi vòng tròn tâm $$C$$ lăn từ $$A$$, ta cũng có thể theo dõi quỹ đạo của hình chiếu $$Q$$ của $$P$$ lên một đường kính nằm dọc theo phương thẳng đứng của đường tròn. Bạn đọc có thể dễ dàng thấy quỹ đạo của $$Q$$ chính là một đường hình sin.

![Hình 4: Chứng minh của Roberval](/public/pi/tap4-so11/figures/fig35-roberval-proof.svg)

*Hình 4. Chứng minh của Roberval.*

Hai điểm $$P$$ và $$Q$$ cùng bắt đầu ở $$A$$ và gặp nhau ở $$S$$. Khi điểm $$P$$ thay đổi, đoạn $$PQ$$ cũng thay đổi. Xét hệ quy chiếu gắn với đường tròn, tất cả các đoạn thẳng $$PQ$$ khác nhau khi $$P$$ đi từ $$A$$ đến $$S$$ sẽ tạo thành nửa đường tròn. Do đó, toàn bộ phần gạch ngang trong hình (cả hai nửa) sẽ có diện tích bằng đường tròn sinh ra đường cycloid. Do tính đối xứng nên miền nằm dưới đường cong $$AQSB$$ sẽ có diện tích bằng nửa diện tích hình chữ nhật $$ABVU$$. Hình chữ nhật này có hai cạnh bằng với đường kính và chu vi của đường tròn, do đó diện tích của nó bằng $$4$$ lần diện tích hình tròn. Từ đó ta có thể kết luận diện tích của đường cycloid bằng $$3$$ lần diện tích đường tròn.

Vấn đề ở đây là Roberval đã quyết định không công bố kết quả của mình khi phát hiện ra chúng. Ông là trưởng khoa Toán ở College Royal (Pháp). Vị trí trưởng khoa này được tuyển lại ba năm một lần và người ra đề là người tại nhiệm. Do đó, Roberval muốn giữ bí mật lời giải để giữ ưu thế cho mình. Các cách làm của ông không được công bố cho đến năm 1693, 18 năm sau khi ông mất.

Dù vậy, Roberval vẫn gửi thư tố cáo khi có bất cứ người nào đưa ra một định lý mới liên quan đến đường cycloid. Cho dù Torricelli là người đầu tiên có tài liệu được công bố về đường cong này, Roberval vẫn cáo buộc ở khắp nơi rằng Torricelli đã ăn cắp chứng minh của mình. Torricelli mất năm 1647, sau khi biết được những cáo buộc đạo văn này một thời gian ngắn. Một số tin đồn thất thiệt còn nói rằng Torricelli mất vì quá hổ thẹn khi bị cáo buộc làm một việc mất danh dự như vậy. Sự thật thì Torricelli đã mất vì bệnh trong khi đang thu thập tài liệu chứng minh cho tính hợp pháp về kết quả của mình. Tất nhiên, sau này khi nghiên cứu lại lịch sử, cả hai nhà toán học đều được công nhận rằng đã tìm ra diện tích của hình cycloid độc lập với nhau.

Ta cũng có thể tính diện tích phần nằm dưới đường cycloid bằng giải tích. Với $$\theta$$ là góc bánh xe đã quay kể từ khi bắt đầu lăn, phương trình của đường cycloid được sinh bởi đường tròn bán kính $$R$$ có dạng:

$$x = R(\theta - \sin\theta); \quad y = R(1 - \cos\theta).$$

Chú ý: $$R\theta$$ là độ dài cung mà điểm ta xét vạch ra so với tâm đường tròn và cũng bằng với độ dịch chuyển của tâm đường tròn theo phương ngang trong chuyển động lăn không trượt.

Khi bánh xe lăn được một vòng:

$$\int_0^{2\pi R} y\,dx = \int_0^{2\pi} R(1 - \cos\theta)\frac{dx}{d\theta}\,d\theta = R^2 \int_0^{2\pi} (1 - \cos\theta)^2\,d\theta = 3\pi R^2.$$

Do đó, diện tích của miền nằm dưới đường cycloid bằng $$3$$ lần diện tích đường tròn sinh ra nó.

## 2. Lời kết

Những công trình của Torricelli có vai trò quan trọng trong nhiều lĩnh vực ông tham gia. Tuy vậy, do hoàn cảnh lịch sử, ông không quá hăng hái trong việc phổ biến các kết quả của mình.

Với thí nghiệm về áp suất và chân không năm 1644, Torricelli đã không công bố ngay. Khái niệm chân không đã được đưa ra từ thời cổ đại nhưng đã bị các nhà triết học Hy Lạp như Plato và Aristotle phủ nhận. Ngay cả việc thảo luận về khái niệm này vào lúc đó cũng là một việc nguy hiểm. Sợ bị vướng vào tranh cãi, Torricelli chỉ nói về thí nghiệm áp suất này với người bạn, Michelangelo Ricci. Tháng 10 cùng năm 1644, nhà khoa học Pháp, Marin Mersenne, đến thăm Torricelli và cùng ông làm lại thí nghiệm này. Mersenne đem những phát hiện mới đến cho Pascal và thí nghiệm của Torricelli đã được công bố.

Pascal thấy ngay được tầm quan trọng của thí nghiệm này và lặp lại vào năm 1648. Ông cho rằng áp suất khí quyển sẽ giảm theo độ cao nên đã cùng với người anh rể và một số người bạn mang một áp kế thủy ngân lên một đỉnh núi ở miền nam nước Pháp. Thí nghiệm này đã chứng minh rằng áp suất giảm theo độ cao, đánh dấu sự ra đời của khí tượng học. Áp kế thủy ngân sau đó được sử dụng rộng rãi, không chỉ ở mặt đất mà còn trên các thiết bị thám không như khinh khí cầu. Đến năm 1977, Cục khí tượng Mỹ mới thay thế áp kế này bằng dụng cụ sử dụng tinh thể quartz.

Tuy Torricelli là người đã tìm ra khái niệm áp suất, đơn vị áp suất trong hệ đơn vị đo lường quốc tế (SI) lại là Pa, đặt theo Pascal. Đơn vị Torr (bằng với áp suất của cột thủy ngân $$1\text{ mm}$$) tuy vẫn được sử dụng nhưng không phải là đơn vị chuẩn. Một điều trớ trêu khác là Pascal cũng đứng về phía Roberval trong cáo buộc liên quan đến đường cycloid.

Trong lĩnh vực toán học, Torricelli cũng rất cẩn thận khi nói về các công trình của mình. Năm 1647, tức 3 năm sau khi *Opera Geometrica* ra đời, Torricelli nhận được bức thư từ sĩ quan pháo binh *Giovanni Renieri* với các câu hỏi về sự khác biệt giữa các kết quả trong sách và thực tế khi bắn đại bác. Trong các trao đổi sau đó, Torricelli còn nói thêm rằng các công trình của mình chỉ là nghiên cứu toán học, còn nếu đạn đại bác không tuân theo các nguyên lý của Galileo và ông, thì cũng không cần xét đến những thí nghiệm đó nữa. Ta phải xét đến phát biểu này vào hoàn cảnh lịch sử lúc đó. Tuy trong sách ông bàn về những vấn đề rất thật, viên đạn trong các hình vẽ cùng thiết kế thước đo hoàn toàn liên quan đến pháo binh, Torricelli lại không dám khẳng định về việc áp dụng toán học vào vật lý trong thực tế. Bản thân Torricelli quá hiểu những hậu quả đáng tiếc đã xảy đến với người thầy Galileo của mình. Nhà thờ sẽ không chấp nhận bất cứ giả thuyết nào ngược lại với giáo lý, dù chỉ là trong sách toán học. Ngay cả ở trang đầu cuốn sách, Torricelli cũng chỉ sử dụng danh hiệu nhà toán học chứ không phải nhà triết học (đến tận thời của Newton, vật lý vẫn thuộc triết học). Ông cố gắng đứng ở biên giới của toán học và không muốn chạm đến vật lý, đặc biệt là các chủ đề về thiên văn học. Dù vậy, các công trình của Torricelli lại có ảnh hưởng lớn đến vật lý sau này. Tuy Torricelli vẫn luôn phải phủ nhận tính ứng dụng trong các nghiên cứu của mình và luôn khẳng định rằng các định luật về chuyển động của Galileo chỉ là phỏng đoán toán học thuần túy và không có tính quyết định tới thực tế, các công trình của ông và người thầy của mình về mặt bản chất vẫn luôn có một mục tiêu: dùng toán học để giải thích tự nhiên.

Torricelli mất năm 1647, cùng năm với Cavalieri, khi mới 39 tuổi. Trong một khoảng thời gian một thập kỷ, toán học Italia đã mất đi ba người khổng lồ (bao gồm cả Galileo). Viviani, một người học trò khác của Galileo, đã không thể hoàn thành việc tiếp tục công việc còn bỏ dở của những người đi trước. Toán học và khoa học ở Italia bị chững lại, trong khi các nền toán học khác ở châu Âu lại có bước tiến nhảy vọt, đặc biệt là sự ra đời của giải tích cuối thế kỷ 17 cùng những ứng dụng đột phá của nó trong vật lý.

### Tài liệu tham khảo

- Segre, M. (1983). Torricelli’s correspondence on ballistics. *Annals of Science*, 489–499.
- Torricelli, E. (1644). *Opera Geometrica*.

### Bài tập

1. Chứng minh đường cong Roberval vẽ thêm là đường hình sin và diện tích dưới đường cong này bằng nửa diện tích hình chữ nhật trong hình.

[^1]: Do tính đối xứng, ta có thể chỉ xét đến một nửa cycloid đỉnh ở $$C$$ và một nửa đường tròn để đơn giản hơn việc tính toán.
[^2]: Bạn đọc có thể tham khảo thêm về phương pháp tính diện tích này trong bài viết *Archimedes và Số Pi* trên Pi, tập 3, số 10/2019.
