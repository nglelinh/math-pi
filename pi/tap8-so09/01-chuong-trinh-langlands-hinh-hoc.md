---
layout: pi_article
issue_slug: "tap8-so09"
section: "Đường vào Toán học"
title: "Chương trình Langlands hình học"
author: "Erica Klarreich (Người dịch: Đào Văn Thịnh)"
pages: "2–8"
lang: vi
permalink: /pi/tap8-so09/chuong-trinh-langlands-hinh-hoc/
---

**Erica Klarreich** *(Người dịch: Đào Văn Thịnh, Viện Toán học — Nguồn: Quanta Magazine)*

**Giả thuyết Langlands hình học đã có chứng minh trọn vẹn sau 30 năm?**

Một nhóm gồm $$9$$ nhà toán học mới đưa ra một chứng minh cho giả thuyết Langlands hình học, một phần quan trọng của một trong những mô hình toán học sâu rộng nhất của toán học hiện đại có tên là chương trình Langlands.

Nhà toán học nổi tiếng Peter Scholze, làm việc tại Viện Toán học Max Planck (giải thưởng Fields 2014) nói về chứng minh được kết tinh từ ba thập kỷ cố gắng: *“Thật tuyệt vời khi chứng kiến vấn đề đã được giải quyết.”*

Chương trình Langlands được Robert Langlands khởi xướng vào những năm 1960. Đây là một mở rộng rất tổng quát của giải tích Fourier — một lý thuyết toán học sâu rộng ở đó các loại sóng phức tạp được biểu diễn thông qua các sóng mượt mà hình sin. Chương trình Langlands liên quan đến $$3$$ lĩnh vực toán học riêng biệt: số học, hình học, và một thứ gọi là trường hàm. Ba lĩnh vực này được kết nối với nhau bởi một mạng lưới các sự tương đồng, thường được gọi là *Phiến đá Rosetta của Toán học*.

Tới nay, một chuỗi các bài báo đã xử lý xong cột hình học trong Phiến đá Rosetta. *“Không có một cài đặt nào (khác) có kết quả toàn diện và mạnh mẽ như vậy”* — David Ben-Zvi, thuộc Đại học Texas, Austin, bình luận.

Alexander Beilinson, một trong những người tiên phong nghiên cứu phiên bản hình học của chương trình Langlands, nhận xét: *“Đây là thứ toán học đẹp đẽ, kết quả tốt nhất kiểu này.”*

Chứng minh gồm hơn $$800$$ trang, trải dài trong $$5$$ bài báo. Nó được viết bởi một nhóm các nhà toán học, dẫn đầu là Dennis Gaitsgory (đồng nghiệp của Peter Scholze tại Viện Toán học Max Planck) và Sam Raskin (Đại học Yale, Mỹ).

Gaitsgory đã dành $$30$$ năm nghiên cứu về giả thuyết Langlands hình học. Qua hàng thập kỷ, ông và đồng nghiệp đã phát triển một cụm các công trình toán học đồ sộ, mà chứng minh dựa vào đó. Vincent Lafforgue (Đại học Grenoble Alpes) đã ví những tiến bộ này như một “biển dâng”, như tinh thần của nhà toán học vĩ đại thế kỷ 20 Alexander Grothendieck, người đã luôn giải quyết các vấn đề khó bằng cách tạo ra các “biển dâng” ý tưởng xung quanh chúng.

Các nhà toán học sẽ phải mất một khoảng thời gian để kiểm chứng chứng minh kể trên, tuy nhiên nhiều người trong số họ đã thể hiện sự lạc quan về tính đúng đắn của những ý tưởng chính. *“Lý thuyết họ xây dựng có rất nhiều sự nhất quán nội tại, do đó rất khó tin có sự sai sót”* — Lafforgue nói.

*“Trong nhiều năm tìm đường chứng minh, nhóm nghiên cứu đã tạo ra không chỉ một mà là rất nhiều hướng đi dẫn tới ‘trái tim’ của vấn đề”* — Ben-Zvi nói. Ông bổ sung thêm: *“Sự hiểu biết mà nhóm đã phát triển là quá sâu rộng, họ bao vây bài toán từ mọi hướng. Không có cách nào để thoát được.”*

## Một lý thuyết thống nhất vĩ đại

Vào năm 1967, Robert Langlands, khi đó mới $$30$$ tuổi và là giáo sư tại Đại học Princeton, trình bày ý tưởng của mình trong một bức thư tay $$17$$ trang viết cho André Weil (người sáng tạo ra Phiến đá Rosetta). Langlands viết rằng trong những cột số học và trường hàm của Phiến đá Rosetta, có thể tạo ra một tổng quát hóa của giải tích Fourier với sức mạnh và phạm vi ảnh hưởng đáng kinh ngạc.

Trong giải tích Fourier có một quy trình gọi là **Biến đổi Fourier**, tạo ra một tương ứng giữa hai cách nghĩ khác nhau về đồ thị của một sóng (ví dụ như sóng âm thanh). Một vế của tương ứng gồm chính các sóng đó (chúng ta sẽ gọi vế này là *vế sóng*). Nó bao gồm các loại sóng đơn giản hình sin (trong âm học người ta gọi là các âm thuần túy) và các sóng phức tạp hơn (tổ hợp của các sóng hình sin). Vế còn lại của tương ứng là phổ các biên độ (cao độ trong âm học) của các sóng hình sin, ta sẽ gọi đây là *vế phổ*.

![Biến đổi Fourier chuyển đổi giữa miền thời gian và miền tần số](/public/pi/tap8-so09/figures/fig01-bien-doi-fourier.svg)

Biến đổi Fourier là một phương thức qua lại giữa hai vế trên. Một chiều, nó giúp chúng ta phân hủy một sóng thành một tập các biên độ, và theo chiều ngược lại, nó giúp ta khôi phục lại sóng từ một tập các biên độ thành phần. Khả năng di chuyển qua lại ranh giới này là trọng tâm của nhiều ứng dụng — không có nó, chúng ta sẽ không có những dịch vụ viễn thông hiện đại, xử lý tín hiệu, công nghệ chụp cộng hưởng từ, hay nhiều công nghệ và dịch vụ thiết yếu khác của cuộc sống hiện đại.

Langlands đề xuất rằng một điều tương tự cũng xảy ra trong những cột số học và trường hàm của Phiến đá Rosetta, nhưng với các sóng và biên độ phức tạp hơn.

Trong mỗi cột đó, có một vế sóng bao gồm các hàm đặc biệt tương tự như các sóng tuần hoàn. Các hàm thuần túy nhất trong số đó được gọi là các *hàm riêng* (thuật ngữ mượn từ tiếng Đức có nghĩa là “đặc trưng”), đóng vai trò của các sóng hình sin. Mỗi hàm riêng có một biên độ đặc trưng. Nhưng khác với hàm sin, mà ở đó biên độ là một con số duy nhất, biên độ đặc trưng của hàm riêng là một tập vô hạn các số.

Cũng có một vế phổ. Nó bao gồm tập các đối tượng trong lý thuyết số, mà như Langlands lý luận, thể hiện phổ của các biên độ của các hàm riêng. Ông cũng đề xuất một quy trình tương tự như biến đổi Fourier, kết nối vế sóng và vế phổ. Ben-Zvi nói: *“Đó là một điều kỳ diệu. Đó không phải một thứ mà chúng ta có bất kỳ lý do nào đó để kỳ vọng.”*

Các sóng và biên độ của chúng đến từ các lĩnh vực toán học rất khác nhau, vì vậy tương ứng giữa chúng (nếu được chứng minh) thường đi kèm các phần thưởng hậu hĩnh. Ví dụ, một chứng minh vào những năm 1990 của Andrew Wiles và Richard Taylor về tương ứng Langlands số học cho một lớp khá nhỏ các hàm số đã giúp họ chứng minh Định lý Fermat Lớn, một trong những câu hỏi mở nổi tiếng nhất trong Toán học tồn tại suốt $$3$$ thế kỷ.

Chương trình Langlands đã được nhìn nhận, theo Edward Frenkel của Đại học California, Berkeley, như một “lý thuyết thống nhất vĩ đại của Toán học”. Tuy nhiên, ngay cả khi các nhà toán học nỗ lực chứng minh những phần lớn hơn trong tầm nhìn của Langlands, họ vẫn nhận thức được rằng tầm nhìn này vẫn chưa đầy đủ. Dường như nó không thể kể câu chuyện về sóng và tần số của chúng trong cột thứ ba của Phiến đá Rosetta — phần hình học.

## Một hạt cát

Ngay từ những công trình đầu tiên của Langlands, các nhà toán học đã có ý tưởng về phổ của một tương ứng Langlands hình học sẽ như thế nào. Cột thứ ba của Phiến đá Rosetta của Weil liên quan tới các diện Riemann compắc, ta có thể tưởng tượng chúng như các hình cầu, những chiếc bánh vòng, hoặc các chiếc bánh vòng có nhiều lỗ.

![Diện Riemann và nhóm cơ bản: sự thu gọn của các vòng kín trên mặt cầu và mặt xuyến](/public/pi/tap8-so09/figures/fig02-dien-riemann-nhom-co-ban.svg)

Một diện Riemann bất kỳ có một đối tượng toán học tương ứng gọi là *nhóm cơ bản*, một khái niệm toán học lưu trữ thông tin về cách một vòng kín có thể cuộn quanh bề mặt của diện Riemann đó. Các nhà toán học dự đoán rằng vế phổ của tương ứng Langlands hình học phải bao gồm một số chắt lọc nào đó của nhóm cơ bản, được biết đến như các “biểu diễn” của nó.

Nếu tương ứng Langlands xuất hiện trong cột hình học của Phiến đá Rosetta, thì mỗi biểu diễn của nhóm cơ bản của diện Riemann sẽ đóng vai trò là biên độ. Nhưng là biên độ của cái gì?

Các nhà toán học đã không thể tìm được tập các hàm riêng có biên độ là biểu diễn của nhóm cơ bản. Và rồi những năm 1980, Vladimir Drinfeld, hiện giờ làm việc tại Đại học Chicago, đã nhận ra rằng có thể thiết lập tương ứng Langlands hình học bằng cách thay thế các hàm riêng bởi các đối tượng phức tạp hơn, các *bó riêng*, tuy nhiên thời điểm đó ông cũng chỉ biết cách xây dựng một vài bó riêng đặc biệt.

Bó bí hiểm hơn nhiều so với các hàm, và các nhà số học đã không biết phải làm gì với người họ hàng hình học này của tương ứng Langlands. Tuy nhiên chương trình Langlands hình học, bất chấp sự trừu tượng về vế sóng, có một lợi thế lớn so với phiên bản số học của tương ứng Langlands. Trong tương ứng Langlands hình học, biên độ của một bó riêng được quản lý bởi các điểm trên diện Riemann, và các điểm trên hình cầu hay bánh vòng trông rất giống nhau nếu nhìn gần. Nhưng trong tương ứng Langlands số học, các biên độ được quản lý bởi các số nguyên tố, và mỗi số nguyên tố có những phẩm chất riêng. *“Các nhà toán học không biết làm thế nào để kết nối một số nguyên tố này với số nguyên tố khác”*, nhà số học Ana Caraiani của Đại học Imperial College London nói.

Diện Riemann đóng vai trò to lớn trong vật lý, đặc biệt trong lý thuyết trường bảo giác, một lý thuyết xem xét hành vi của các hạt hạ nguyên tử trong một số trường lực. Vào đầu những năm 1990, Beilinson và Drinfeld đã chỉ ra một cách xây dựng một vài bó riêng sử dụng lý thuyết trường bảo giác.

Lý thuyết trường bảo giác còn giúp Beilinson và Drinfeld nghĩ tới xây dựng một phiên bản của giải tích Fourier cho bó. *“Đó là một hạt cát nhỏ được kết tinh lại”*, Ben-Zvi bình luận.

Beilinson và Drinfeld đưa ra một tầm nhìn sâu rộng về cách thức hoạt động của tương ứng Langlands hình học. Nó không chỉ đơn giản rằng mỗi biểu diễn của nhóm cơ bản tương ứng biên độ của một bó riêng, mà hơn nữa tương ứng này còn phải tôn trọng các mối quan hệ quan trọng ở cả hai vế, một triển vọng mà Beilinson và Drinfeld gọi là “hy vọng tốt nhất”.

Vào giữa những năm 1990, Beilinson có một chuỗi bài giảng về bức tranh đang được phát triển này tại Đại học Tel Aviv. Gaitsgory, khi đó đang là một sinh viên sau đại học, nhớ lại: *“Tôi giống như một chú vịt mới nở choáng ngợp bởi những bài giảng của Beilinson.”*

## Biển dâng

> ***Biển dâng*** là một phép ẩn dụ nổi tiếng của nhà toán học Grothendieck, mô tả triết lý toán học của ông. Theo đó, để giải quyết một vấn đề hóc búa, có thể nhúng nó vào những lý thuyết tổng quát và trừu tượng mà sau khi đạt được phát triển chín muồi thì vấn đề sẽ được giải quyết một cách dễ dàng. Điều đó tựa như việc để mở một hạt cứng, thay vì dùng búa và dùi đục để xuyên thủng lớp vỏ cứng, ta có thể nhúng nó vào những chất lỏng đơn giản như nước, sau đó tác động nhẹ nhàng lên hạt, cũng như để thời gian đủ để chất lỏng thẩm thấu qua lớp vỏ cứng (giống như nước biển dâng lên từ từ, dường như không ai hay) thì cuối cùng chiếc hạt tự khắc nứt ra.

Beilinson và Drinfeld chỉ phát biểu phỏng đoán một cách lỏng lẻo, và hóa ra là họ đã hơi quá đơn giản về cách thức hoạt động của các mối liên hệ trong “hy vọng tốt nhất”. Vào năm 2012, Gaitsgory cùng Dima Arinkin, thuộc Đại học Wisconsin, Madison, đã tìm ra cách biến “hy vọng tốt nhất” thành một phỏng đoán chính xác. Năm sau, Gaitsgory viết một phác thảo về cách mà chứng minh của giả thuyết Langlands hình học có thể được tiến hành như thế nào. Phác thảo đó phụ thuộc vào một loạt các mệnh đề trung gian chưa được chứng minh ở thời điểm đó. Gaitsgory và các cộng sự bắt tay vào chứng minh chúng.

Trong vài năm sau đó, Gaitsgory và Nick Rozenblyum, của Đại học Toronto, đã viết $$2$$ cuốn sách dài tổng cộng gần $$1000$$ trang về bó. Trong toàn bộ $$2$$ cuốn sách, chương trình Langlands hình học chỉ được đề cập đến đúng $$1$$ lần. *“Nhưng mục đích của chúng là tạo ra những nền tảng và về sau chúng tôi sử dụng rất nhiều”*, Gaitsgory nói.

Vào năm 2020, khi dịch Covid-19 hoành hành, Gaitsgory đột nhiên thấy lịch của mình trống. *“Tôi đã dành ba tháng nằm trên giường chỉ để suy nghĩ”*, anh nói. Những suy nghĩ đó cuối cùng dẫn tới một bài báo của $$6$$ tác giả mà cho dù nội dung ban đầu của nó chủ yếu là về cột trường hàm của chương trình Langlands, đã chứa mầm mống của cái mà sau này trở thành một thành phần quan trọng trong chứng minh của giả thuyết Langlands hình học. Cụ thể, công trình đó cung cấp một cách hiểu về đóng góp của mỗi bó riêng cho một đối tượng gọi là “nhiễu trắng”.

Trong xử lý tín hiệu cổ điển, các sóng âm thanh được xây dựng từ các sóng hình sin có biên độ tương ứng với các cao độ chứa trong âm thanh. Biết tất cả cao độ chứa trong âm thanh là chưa đủ để hiểu về âm thanh đó, ta cần phải biết độ lớn của mỗi cao độ nữa. Chính thông tin đó giúp chúng ta viết lại âm thanh như một tổ hợp các sóng hình sin: bắt đầu với các sóng sin với biên độ $$1$$, sau đó nhân mỗi sóng hình sin với một hệ số âm lượng thích hợp rồi cộng lại với nhau. Tổng của tất cả các sóng hình sin khác nhau với biên độ $$1$$ là cái chúng ta gọi là “nhiễu trắng”.

Trong thế giới của chương trình Langlands hình học, các bó riêng được cho là đóng vai trò của sóng hình sin. Gaitsgory và các đồng nghiệp đã xác định một bó gọi là *bó Poincaré* dường như đóng vai trò của “nhiễu trắng”. Nhưng họ không biết liệu mỗi bó riêng có nằm trong bó Poincaré hay không, chưa nói đến việc chúng có cùng biên độ hay không.

Vào mùa xuân năm 2022, Raskin, cùng với học trò của mình là Joakim Færgeman, chỉ ra cách sử dụng ý tưởng trong bài báo $$6$$ tác giả kể trên để chứng minh rằng mỗi bó riêng đều nằm trong bó Poincaré. *“Sau bài báo của Sam và Joakim, tôi đã biết chắc rằng chúng tôi sẽ hoàn thiện được chứng minh trong thời gian ngắn”*, Gaitsgory nói như vậy khi được hỏi về chứng minh của giả thuyết Langlands hình học.

Các nhà nghiên cứu cần chỉ ra rằng tất cả các bó riêng đóng vai trò như nhau trong bó Poincaré, và cuối cùng là các biểu diễn của nhóm cơ bản thể hiện tần số của những bó riêng này. Họ nhận ra rằng phần khó là xử lý các biểu diễn bất khả quy của nhóm cơ bản.

Lời giải cho các biểu diễn bất khả quy đến với Raskin vào thời điểm cuộc sống của ông đang tràn ngập hỗn loạn. Một vài tuần sau khi anh và Færgeman đăng bài báo của họ lên mạng, Raskin phải đưa người vợ đang mang bầu của mình vào bệnh viện, sau đó phải quay trở về nhà để đưa con trai đi học ngày đầu tiên của mẫu giáo. Vợ của Raskin ở lại bệnh viện cho tới khi sinh đứa con thứ hai $$6$$ tuần sau đó, và trong suốt thời gian đó cuộc sống của Raskin xoay quanh việc duy trì cuộc sống bình thường cho con trai mình và lái xe những vòng vô tận giữa nhà, trường học của con trai và bệnh viện. *“Toàn bộ cuộc sống của tôi là chiếc xe hơi và việc chăm sóc mọi người”*, anh nói.

Raskin thường xuyên gọi điện cho Gaitsgory trên xe để thảo luận về toán. Vào cuối những tuần đầu tiên đó, Raskin đã nhận ra rằng anh có thể rút gọn vấn đề về những biểu diễn bất khả quy về ba mệnh đề mà việc chứng minh là nằm trong tầm tay. *“Với tôi đó là khoảng thời gian tuyệt vời”*, anh nói. Cuộc sống cá nhân của anh “tràn ngập sự lo lắng và sợ hãi về tương lai”. *“Đối với tôi, toán học là một thứ gì đó nền tảng và thiền định giúp tôi thoát khỏi nỗi lo lắng đó.”*

Đến đầu năm 2023, Gaitsgory và Raskin, cùng với Arinkin, Rozenblyum, Færgeman và $$4$$ nhà nghiên cứu khác, đã hoàn thiện chứng minh cho “hy vọng tốt nhất” của Beilinson và Drinfeld. (Bốn nhà toán học khác bao gồm Dario Beraldo của Đại học College London, Lin Chen của Đại học Thanh Hoa, Bắc Kinh, Justin Campbell và Kevin Lin của Đại học Chicago.) Cả nhóm mất một năm nữa để viết ra chứng minh và công bố chứng minh lên mạng vào tháng 2 vừa rồi. Cho dù về tổng thể thì chứng minh của họ theo sát ý tưởng trong phác thảo của Gaitsgory năm 2013, tuy nhiên chứng minh còn đơn giản hóa cách tiếp cận của Gaitsgory cũng như đi xa hơn theo nhiều hướng. Lafforgue đã bình luận: *“Những con người rất thông minh đã đóng góp nhiều ý tưởng mới cho thành tựu to lớn này.”*

*“Họ không chỉ tiếp cận và chứng minh nó”*, Ben-Zvi nói, *“Họ đã phát triển các thế giới xung quanh nó.”*

## Các bến bờ xa hơn

Với Gaitsgory, hoàn thành ước mơ hàng thập kỷ của anh còn xa mới kết thúc câu chuyện. Một loạt các thách thức vẫn đang chờ đợi các nhà toán học, chẳng hạn như khám phá mối liên hệ sâu hơn với vật lý lượng tử, mở rộng kết quả cho diện Riemann với lỗ thủng, và khai thác các hệ quả của chúng cho những cột khác của Phiến đá Rosetta. *“Nó giống như (ít ra là đối với tôi) một mảnh của viên đá lớn đã bị đập vỡ, nhưng chúng ta vẫn còn xa mới chạm tới phần lõi”*, Gaitsgory viết trong một bức thư điện tử.

Các nhà nghiên cứu đang làm việc trong $$2$$ cột khác hiện đang háo hức phiên dịch những gì có thể. *“Việc một trong những mảnh quan trọng đã bị xô đổ sẽ có tác động lớn tới tương ứng Langlands”*, Ben-Zvi nói.

Không phải mọi thứ có thể tìm ra đối tượng tương đồng. Ví dụ như, trong cột số học và trường hàm, không có sự tương tự của việc sử dụng lý thuyết trường bảo giác để xây dựng bó riêng đặc biệt trong bối cảnh của giả thuyết Langlands hình học. *“Rất nhiều phần của chứng minh sẽ cần thay đổi trước khi nó có thể áp dụng cho 2 cột còn lại”*, Tony Feng, của Đại học Berkeley, cảnh báo. Anh nói vẫn còn phải xem liệu *“chúng ta có thể chuyển các ý tưởng sang một bối cảnh khác, nơi nó không được thiết kế để hoạt động, hay không”*.

Tuy nhiên nhiều nhà toán học rất lạc quan rằng biển các ý tưởng ngày càng dâng lên cuối cùng sẽ chạm tới các miền còn lại. *“Nó sẽ xuyên qua tất cả rào cản giữa các đối tượng đó”*, Ben-Zvi nói.

Trong thập kỷ qua, các nhà nghiên cứu đã bắt đầu tìm ra những mối liên hệ bất ngờ giữa cột hình học và hai cột còn lại. *“Nếu [giả thuyết hình học Langlands] được chứng minh cách đây 10 năm, thì kết quả sẽ rất khác”*, Feng nói. *“Sẽ không được đánh giá cao nếu nó có khả năng gây ra sự phân nhánh bên ngoài cộng đồng [Langlands hình học].”*

Gaitsgory, Raskin và các cộng sự đã tạo ra một số tiến bộ trong việc chuyển dịch chứng minh Langlands hình học của họ sang trường hàm. (Một số khám phá mà Gaitsgory và Raskin thực hiện trên những chuyến lái ô tô dài ngày của Raskin “vẫn sắp ra mắt”, Raskin hé lộ.) Nếu thành công, bản chuyển dịch này sẽ chứng minh một phiên bản trường hàm chính xác hơn nhiều của giả thuyết Langlands so với những gì mà các nhà toán học đã biết hoặc thậm chí là phỏng đoán trước đây.

Hầu hết các bản dịch từ cột hình học sang cột số học đều đi qua cột trường hàm trong suốt quá trình. Nhưng vào năm 2021, Laurent Fargues, thuộc Viện Toán học Jussieu, Paris, và Scholze đã phát minh ra một cái mà Scholze gọi là *lỗ sâu đục* giúp mang những ý tưởng từ cột hình học trực tiếp đến một phần của chương trình Langlands số học.

*“Tôi chính là một trong những người đang cố gắng dịch chuyển tất cả thứ Langlands hình học này”*, Scholze nói. *“Với biển dâng tràn vào hàng nghìn trang giấy, đây sẽ không phải chuyện dễ dàng. Hiện giờ vẫn chậm một số bài báo của họ so với những bài báo mới nhất, tôi đang cố gắng hiểu những gì họ làm vào những năm 2010.”*

Giờ đây, khi các nhà nghiên cứu về giả thuyết Langlands hình học cuối cùng đã có được chứng minh dài dòng của họ trên giấy, Caraiani hy vọng họ sẽ có nhiều thời gian hơn để thảo luận với các nhà nghiên cứu về giả thuyết Langlands số học. Cô nói: *“Đó là những người có cách suy nghĩ rất khác nhau về mọi việc và luôn có lợi nếu họ cố gắng chậm lại và thảo luận với nhau cũng như nhìn ra quan điểm của người khác.”* Cô dự đoán, chỉ là vấn đề thời gian trước khi những ý tưởng từ công trình mới thẩm thấu vào chương trình Langlands số học.

Như Ben-Zvi đã nói: *“Những kết quả này mạnh mẽ đến mức khi bạn bắt đầu thì thật khó để dừng lại.”*

> ***Phiến đá Rosetta*** là tên gọi của một chiếc bia đá được quân đội Pháp phát hiện tại vùng Rosetta, Ai Cập vào năm 1799. Trên Phiến đá Rosetta một sắc lệnh của Vua Ptolemy ban hành năm 197 trước Công Nguyên được khắc đồng thời bằng ba loại chữ viết: chữ tượng hình Ai Cập (*hieroglyph*), chữ Ai Cập cổ (*demotic*) và chữ Hy Lạp cổ. Do người ta vẫn còn hiểu được các hệ chữ demotic và Hy Lạp cổ, dựa vào Phiến đá Rosetta, các nhà khoa học giải mã được hệ chữ tượng hình Ai Cập và từ đó toàn bộ lịch sử Ai Cập cổ đại được hé lộ sau hai nghìn năm im lặng.
