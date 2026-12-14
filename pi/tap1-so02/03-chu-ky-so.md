---
layout: pi_article
issue_slug: "tap1-so02"
volume: 1
issue: 2
year: 2017
slug: "03-chu-ky-so"
section: "Toán học và Đời sống"
title: "Chữ ký số - Một ứng dụng độc đáo của mã hóa phi đối xứng"
author: "Phạm Huy Điển"
pages: "7-11"
lang: vi
permalink: /pi/tap1-so02/03-chu-ky-so/
---

*Phần II của bài viết “Ứng dụng Toán học trong mật mã và những giải pháp bất ngờ” (tiếp theo kỳ trước).*

Văn bản trên giấy có tính “bước chân đi cấm kỳ trở lại” (những gì đã viết ra thì không thể thay đổi mà không để lại dấu vết), cho nên tự nó có được tính bảo toàn nội dung, không dễ bị “bóp méo” hay “xuyên tạc”. Với văn bản điện tử (VBĐT) thì thuộc tính này không còn nữa, người ta dễ dàng thay đổi nó mà không để lại dấu vết gì. Rõ ràng, với những văn bản cần được ký thì điều này là không thể chấp nhận được. Trước khi đi tìm một giải pháp cho việc ký VBĐT, ta cần tìm hiểu rõ hơn về các thuộc tính của chữ ký truyền thống (trên văn bản giấy). thể phủ nhận việc mình đã ký, còn người khác thì không thể tạo ra chữ ký đó).

## Ý nghĩa của chữ ký viết tay (trên văn bản giấy) Một cách lý tưởng thì chữ ký viết tay mang các ý nghĩa và thuộc tính sau đây: 1. Chữ ký là bằng chứng thể hiện người ký tán thành nội dung và có chủ định ký văn bản. 2. Chữ ký thể hiện chủ quyền người ký (cho biết ai là người ký văn bản). 3. Chữ ký không thể tái sử dụng, tức là nó chỉ có hiệu lực trên văn bản đã được ký. 4. Văn bản đã ký là không thể thay đổi được nội dung (việc tẩy xóa, sửa chữa sẽ làm cho nó mất hiệu lực). 5. Chữ ký là không thể chối bỏ và không thể giả mạo (người ký văn bản không

Như vậy, để ký một VBĐT người ta cần phải tạo ra một đối tượng có đủ 5 thuộc tính giống như là chữ ký tay trên văn bản giấy (đã nêu ở trên), để sao cho khi VBĐT đi cùng với đối tượng này thì nó sẽ có hiệu lực giống như là văn bản giấy sau khi được ký. Rõ ràng, nếu như ta có đưa được hình ảnh của chữ ký viết tay vào trong VBĐT thì nó cũng không thể có được 5 thuộc tính như đã nêu ở trên (vì người ta dễ dàng sao chép nó từ văn bản này sang văn bản khác, và cũng dễ dàng thay đổi nội dung văn bản mà không để lại dấu vết). Do vậy, với VBĐT cần phải có một giải pháp hoàn toàn khác. Thật bất ngờ là giải pháp cho vấn đề này lại đến từ mật mã phi đối xứng, một

công cụ sinh ra vốn để phục vụ cho các văn bản bí mật, chứ không phải là các văn bản mang tính công khai đại chúng.

## Giải pháp chữ ký số Giả sử những người tham gia vào hệ thống (trao đổi thông tin với nhau) có sử dụng một hệ mật mã phi đối xứng (như đã giới thiệu trong Phần I của bài viết này, xem trong Số 1). Khi ấy, mỗi cá thể được sở hữu một cặp chìa khóa <bí mật, công khai> riêng biệt (không ai giống ai), và người ta có thể đưa ra mô hình ký VBĐT dựa trên ý tưởng của hai nhà khoa học Diffie và Hellman ## Mô hình nguyên tắc cho việc ký văn bản điện tử (VBĐT)  Ông A ký văn bản bằng cách dùng chìa khoá bí mật của mình để mã hoá nó.  Ông B kiểm tra chữ ký bằng cách dùng chìa khoá công khai của ông A để giải mã văn bản. Nếu giải mã thành công thì văn bản đúng là đã được “ký” bởi ông A. Giao thức này mang đầy đủ các thuộc tính cơ bản của thủ tục ký tay trên giấy, thật vậy:

- “Văn bản được ký” (văn bản mã) là sản phẩm của người đã chủ động tạo ra nó, tức là người đã dùng chìa khoá bí mật của mình để mã hoá văn bản.

- “Văn bản được ký” cho biết người ký là ai (chính là chủ sở hữu của chiếc chìa khóa công khai đã được dùng để kiểm tra chữ ký).

- Chữ ký không thể tái sử dụng cho văn bản khác, vì 2 văn bản khác nhau thì có văn bản mã khác nhau.

- Văn bản đã ký không thể thay đổi được nội dung. Vì nếu “mở ra” (giải mã) để thay đổi nội dung thì không thể “ký lại” (mã hóa) được nữa, do không thể có chiếc chìa khóa bí mật của người đã ký trước đó.

- Không ai làm giả được chữ ký, vì rằng không ai có được chìa khoá bí mật của người đã “ký” (mã hoá) văn bản đó. Người ký văn bản không thể thoái thác việc mình đã ký, vì không còn ai khác có cái chìa khóa đã được dùng để “mã hóa” văn bản đó (kiểm tra bằng chìa khóa công khai). ## Những bất cập của mô hình nguyên tắc và công cụ khắc phục Quy trình ký nêu trên là phù hợp về mặt logic, nhưng cũng có những điều bất cập sau:

- Văn bản sau khi ký luôn ở trong dạng mã hóa, kể cả các văn bản cần công bố công khai, rộng rãi (điều này là không tự nhiên, dễ gây phản cảm).

- Tốc độ “ký” rất chậm (do mã hóa phi đối xứng có tốc độ chậm), sẽ gây “phản cảm” khi cần ký các văn bản dài (như các văn kiện, hợp đồng,...)

- “Chữ ký” là cả “Văn bản ký”, cho nên dài như một văn bản (điều này không giống như thông lệ). Cho nên, quy trình đã nêu chỉ mang tính nguyên tắc, mà không khả thi trong thực tiễn. Để khắc phục các bất cập và có được một quy trình khả thi, người ta cần đến sự trợ giúp của một công cụ nữa đến từ mật mã, đó là hàm băm mật mã. Hàm băm mật mã nhận giá trị đầu vào là VBĐT (độ dài tùy ý) và cho đầu ra là một xâu chữ số có độ dài xác định (tương đối ngắn, khoảng vài trăm ký tự), với các thuộc tính quan trọng như sau:

- Rất “nhạy” đối với các thay đổi của văn bản (Hai văn bản đầu vào khác nhau dù rất nhỏ, chẳng hạn như: dấu cách, dấu chấm, dấu phảy hay một dấu trong một chữ cái nào đó, thì cũng sẽ có các đầu ra khác biệt rõ rệt).

- Có tính “một chiều”. (Không thể tạo ra văn bản đầu vào khi có đầu ra cho trước).

- Tốc độ băm rất nhanh: thời gian tính cho mọi văn bản là không đáng kể.

Để kiểm tra chữ ký số của ông A trên văn bản P thì cần tiến hành các bước sau:

Việc thiết lập hàm băm có các thuộc tính trên là không đơn giản và là một ngành quan trọng của mật mã học. Ở đây ta không đề cập vấn đề này để tránh cho bài viết trở nên quá dài.

1. Tính đại diện của văn bản P (bằng hàm băm mật mã có sẵn trên hệ thống);

Đầu ra của hàm băm thường được gọi là mã băm. Từ các thuộc tính của hàm băm ta suy ra mã băm có tính đặc trưng rất cao: một khi văn bản bị thay đổi thì mã băm ắt phải thay đổi, và ngược lại khi thấy mã băm bị thay đổi thì ta biết chắc chắn văn bản đã bị thay đổi. Do vậy mã băm còn được gọi là đại diện của văn bản, tương tự như dấu vân tay của mỗi người có thể xem là đại diện của con người đó. Rõ ràng, để đảm bảo rằng nội dung văn bản không bị thay đổi, ta chỉ cần đảm bảo rằng đại diện của nó không bị thay đổi. Do vậy ta có một quy trình ký mới, tương đương với quy trình nguyên tắc đã nêu ở trên. ## Quy trình ký VBĐT và kiểm tra chữ ký trong thực tế Một cá thể A muốn ký một văn bản P thì cần thực hiện các bước sau đây: 1. Tính đại diện của văn bản P (bằng hàm băm mật mã sẵn có trên hệ thống); 2. Dùng chìa khoá bí mật của mình để mã hoá dãy số đại diện văn bản thu được và cho đi kèm với văn bản.

2. Giải mã chữ ký số (bằng chìa khoá công khai của ông A) để có một xâu số rồi so sánh nó với đại diện của văn bản tính được ở bước trên. Nếu chúng khớp nhau thì văn bản P đã được ký bởi ông A và nội dung của nó đã không bị thay đổi sau khi ký.

Dễ thấy rằng quy trình này khắc phục được các điều bất cập đã nêu, cụ thể là:

- Văn bản sau khi ký không bị mã hóa (mà chỉ được đính thêm một xâu số chữ ký số);

- Thời gian tạo chữ ký là không đáng kể (vì việc lấy mã băm là rất nhanh, và việc mã hóa mã băm cũng nhanh, vì nó rất nhỏ so với văn bản).

- “Chữ ký” chỉ là một xâu chữ số ngắn đi kèm theo văn bản (mà không là cả văn bản); ## Khả năng mạo danh bằng cách đánh tráo chìa khóa công khai Trong mô hình chữ ký số nêu trên thì chữ ký số được tạo ra bằng chìa khóa bí mật của người ký, và được kiểm tra bằng chìa khóa công khai của người đó. Như vậy, nếu như kẻ gian có thể thay thế chìa khóa công khai của ông A nào đó bằng chìa khóa của mình thì kẻ đó có thể giả danh ông A một cách hoàn hảo, vì khi ấy mọi văn bản mà

hắn ký sẽ được hiểu là do ông A ký. Khi ấy hệ thống sẽ trở nên hỗn loạn khôn lường, vì kẻ gian có thể đóng vai một nhà lãnh đạo. Để không xảy ra tình trạng này thì phải có giải pháp ngăn chặn việc đánh tráo chìa khóa công khai, tức là xác định chính xác ai sở hữu chìa khóa công khai nào. Như vậy, vấn đề đặt ra là cần tìm một giải pháp để “gắn kết” một chìa khóa công khai với một thực thể, mà kẻ gian không thể nào phá vỡ được. Giải pháp cho vấn đề này đưa ta đến với khái niệm chứng minh thư điện tử (chứng minh thư số hay gọi tắt là chứng thư số). ## Khái niệm chứng thư số Chứng thư số là cơ chế chứng thực sử dụng chữ ký số để gắn một chìa khóa công khai với một thực thể (một cá nhân, một cơ quan, một công ty, một máy chủ, hay một phần mềm dịch vụ,...).

an toàn cao để gán cho chủ thể (người yêu cầu cấp chứng thư). Quy trình tạo chứng thư được mô tả như trong sơ đồ. ## Kiểm tra chứng thư số Thông tin trên chứng thư số của người dùng (trong đó có chìa khóa công khai) là chính xác nếu như chữ ký số ở trong chứng thư đó là chính xác. Đây là chữ ký của CA và để kiểm tra nó thì cần phải có được thông tin chính xác về chìa khoá công khai của CA. Thông tin này có trong chứng thư số của CA và chứng thư này là luôn sẵn có trên hệ thống, như yêu cầu đặt ra đối với một hệ thống xác thực chuẩn mực.

## Những ưu thế vượt trội của chữ ký số và tầm quan trọng của nó So với chữ ký thông thường (trên văn bản giấy), chữ ký số có những ưu thế vượt trội như:

- Các ý nghĩa và thuộc tính của chữ ký tay (đã nêu ở trên) chỉ mang tính “lý tưởng”, nhưng với chữ ký số thì đã trở thành hiện thực.

- Chữ ký số là chính xác tuyệt đối (không còn mối e ngại về việc chữ ký “không giống nhau mỗi lần ký”, như khi phải ký bằng tay);

Nội dung một chứng thư số luôn bao gồm một chìa khóa công khai, một số thông tin về thực thể sở hữu chìa khóa đó (tên, địa chỉ, đặc điểm,...), và một chữ ký số đảm bảo về mối liên kết của 2 phần thông tin đó. Chữ ký số này thuộc về cơ quan thẩm quyền phát hành chứng thư số (Certificate Authority, viết tắt là CA). ## Công cụ tạo chứng thư số: Hạ tầng mã hóa khóa công khai Để tạo ra một chứng thư số, CA phải sinh được một cặp chìa khoá phi đối xứng có độ

- Chữ ký số có thể được kiểm định một cách dễ dàng. Mọi sự giả mạo, gian lận vì thế đều bị phát hiện tức khắc. (Trong khi việc kiểm định chữ ký viết tay, con dấu giả,... là không đơn giản và thường đòi hỏi phương tiện kỹ thuật đặc biệt). Ngày nay, văn bản điện tử đang dần thay thế các văn bản giấy trên mọi bình diện, do tính ưu việt của nó như: tra cứu dễ dàng, lưu trữ thuận tiện (với chi phí thấp) và thuận tiện cho công tác bảo mật, luân chuyển nhanh và an toàn (khó thất lạc), phổ biến dễ dàng, nhanh chóng và rộng khắp,... Cho nên chữ ký số là công cụ không thể thiếu, và là điều kiện tiên quyết cho việc vận hành mọi mô hình Chính phủ

điện tử mà các quốc gia trên thế giới đang hướng tới. Tầm quan trọng đặc biệt của chữ ký số (và cũng thể hiện tính hơn hẳn của nó so với chữ ký thông thường) là ở chỗ đảm bảo được sự tin tưởng giữa các bên đối tác, ngay cả khi họ hoàn toàn không có lòng tin vào nhau, như trường hợp của Liên Xô và Mỹ trong việc kiểm soát Hiệp ước cấm thử vũ khí hạt nhân mà hai bên đã ký kết trong những năm cuối của thế kỷ trước. Trước khi có công nghệ chữ ký số, việc kiểm soát là vô cùng khó khăn và phức tạp. Khó khăn là ở chỗ bên này không có được thông tin đầy đủ về các vụ nổ mà bên kia tiến hành (trong giới hạn được phép), còn thông tin về các vụ nổ mà bên này cung cấp cho bên kia (dưới dạng các dữ liệu thông tin đo đạc địa chấn) thì lại không được bên kia tin tưởng. Đơn giản là vì bên nào cũng chỉ tin vào thông tin do máy đo của bên mình cung cấp. Khoảng cách xa xôi giữa hai bên không cho phép máy đo đặt bên này có thể đo đạc thông tin các vụ nổ tiến hành trên đất bên kia. Nếu như cho phép bên A đặt máy đo trên đất bên B rồi truyền qua một kênh thông tin an toàn về bên A thì sẽ phát

sinh lo ngại về việc máy có thể đo và cung cấp các thông tin mà bên B không kiểm soát được. Nếu cho phép bên B kiểm soát thông tin kết quả đo thì lại phát sinh lo lại về việc bên B có thể làm thay đổi thông tin đo trước khi cho truyền về bên A. Chính những khó khăn này đã làm cho công tác kiểm soát của hai bên là vô cùng khó khăn và phức tạp trong những năm đầu (khi chưa có công nghệ chữ ký số). Với công nghệ chữ ký số, việc này đã trở nên đơn giản hơn rất nhiều. Người ta chỉ cần thêm vào máy đo một chức năng mới là ký số các kết quả đo đạc của chính nó. Khi ấy bên A có thể đặt máy đo trên đất bên B và cho phép bên B xem xét toàn bộ kết quả đo đạc của máy, mà không sợ bên B thay đổi các kết quả này, bởi vì mọi hành vi sửa đổi kết quả đo của bên B (nếu có) sẽ bị lật tẩy bởi chữ ký số (như ta đã biết). Khả năng tạo niềm tin giữa các bên đối tác (hay đúng hơn là làm cho họ không thể lừa được nhau) của chữ ký số còn được thể hiện rõ nét và rộng rãi hơn trong ứng dụng làm nên tiền mật mã (như sẽ thấy trong phần tiếp theo của bài báo này).

Viện Nghiên cứu cao cấp về Toán (VIASM) chào đón chuyến viếng thăm và làm việc của các chuyên gia hàng đầu thế giới về mật mã học, trong đó có người đã khai sinh ra hệ mã RSA nổi tiếng (A. Shamir, người đứng giữa) và người đã khai sinh ra mật mã đường cong elliptic (N. Koblitz, người thứ 2 từ bên phải).
