---
layout: pi_article
issue_slug: "tap3-so01"
volume: 3
issue: 1
year: 2019
slug: "cong-nghe-blockchain-voi-cac-ung-dung-thuc-tien-da-dang"
section: "Toán học và đời sống"
title: "Công nghệ blockchain với các ứng dụng thực tiễn đa dạng"
author: "Phạm Huy Điển"
pages: "6–13"
lang: vi
permalink: /pi/tap3-so01/cong-nghe-blockchain-voi-cac-ung-dung-thuc-tien-da-dang/
---

Trong những số đầu tiên của Pi, Tập 1 năm 2017, bạn đọc đã được làm quen với một số công cụ mật mã làm cơ sở cho việc tạo lập các hệ thống tiền mã (trong đó có Bitcoin) và một số nét cơ bản về khái niệm Blockchain (mà trong đó được tạm gọi là Xích khối). Những bài viết đó cũng đã đề cập đến những tiên đoán sắc sảo của giới chuyên gia về khả năng phát triển mạnh mẽ của các ứng dụng Blockchain trong thực tiễn, và thực tế mấy năm vừa qua đã minh chứng cho điều đó.

## BLOCKCHAIN LÀ GÌ?

Vào tháng 9 năm 2008, Satoshi Nakamoto đã giới thiệu hai ý tưởng có ảnh hưởng trong bài báo *"Bitcoin: Hệ thống tiền mặt điện tử ngang hàng"*. Ý tưởng đầu tiên là "Bitcoin" — một loại tiền tệ trực tuyến phi tập trung, ngang hàng có thể duy trì giá trị mà không có bất kỳ sự hỗ trợ nào từ một cơ quan trung ương. Sau khi thu được sự chú ý ngày càng tăng từ những người chấp nhận sớm và các nhà làm luật, Bitcoin được công nhận là một phương pháp rẻ tiền, nhanh chóng và đáng tin cậy trong việc luân chuyển giá trị kinh tế trên internet theo cách phi tập trung. Với hơn 4 triệu người dùng và hơn 125.000 giao dịch mỗi ngày (trong khoảng thời gian 1 năm, tính từ tháng 9 năm 2014 đến tháng 9 năm 2015), Bitcoin đã biến thành một trong những mạng máy tính mạnh nhất hiện thời.

Ý tưởng thứ hai, quan trọng không kém là "Blockchain", một cơ sở dữ liệu thời gian mang tính công khai của các giao dịch được ghi lại bởi một mạng lưới các agent (đại lý). Ở đây, các giao dịch riêng lẻ chứa thông tin chi tiết về ai đã gửi những gì cho ai được nhóm vào các tập dữ liệu được gọi là "các khối". Các khối chứa thông tin liên kết với nhau, theo cách khối sau chứa thông tin về khối trước, và qua đó như được "xích" vào với nhau.

Bây giờ, có thể chắc chắn rằng không mấy ai ở bạn đọc của Pi chưa từng nghe nói về Bitcoin và Blockchain, vì chúng là những chủ đề yêu thích của truyền thông những ngày này. Ngay cả những người chưa bao giờ "đào" tiền điện tử hoặc hiểu cách thức hoạt động của nó, cũng đang nói không ít về nó. Đương nhiên là họ đều muốn được hiểu rõ hơn về những thuật ngữ mới mẻ nhưng đã trở nên thông dụng này. Không ít bạn đọc của Pi có thể đã làm quen với tiền mật mã và Bitcoin, nhưng với Blockchain chưa hẳn đã là như vậy. Khuôn khổ eo hẹp của bài viết ngắn gọn về tiền mật mã trên Pi đã nói ở trên không cho phép đề cập đến Blockchain một cách thấu đáo, mà chỉ có thể nói sơ lược về khía cạnh toán học của nó. Tuy nhiên, bạn đọc của Pi không chỉ là những người học toán và làm toán, mà thậm chí phần đông là những người không đi sâu vào kỹ thuật, cho nên sẽ không lấy gì làm hấp dẫn khi ta chỉ nói về bản chất Toán học của những khái niệm này. Sẽ hợp lý hơn khi chúng được trình bày theo cách mà phần lớn người dùng internet thông thường đều có thể hiểu.

Bởi vậy, không giống như các bài viết theo phong cách toán học truyền thống, thay vì trước hết tìm cách định nghĩa Blockchain, ta hãy hiểu cho rõ vấn đề mà nó giải quyết.

Hãy tưởng tượng, Bình là một anh bạn tốt của bạn. Anh ấy bất ngờ gặp sự cố khi đang đi du lịch nước ngoài, nên đã gọi cho bạn và nói: "Tớ cần một ít tiền để xử lý sự cố". Bạn trả lời: "Tớ sẽ gửi ngay" và gác máy.

Bạn ra ngân hàng để làm thủ tục chuyển khoản của bạn sang tài khoản của Bình. Nhân viên ngân hàng sẽ mở sổ đăng ký, kiểm tra số dư tài khoản của bạn để xem bạn có đủ số dư để chuyển \\$1000 cho Bình hay không. Nếu thấy đủ, anh ta đưa vào một mục trong sổ đăng ký như sau: `26/6/2017 11:00:00 am` (Bản ghi giao dịch).

Bạn gọi cho Bình và nói với anh ta: "Tớ đã chuyển tiền. Cậu đến ngân hàng của mình và có thể rút \\$1000 mà tớ vừa chuyển."

Chuyện gì vừa xảy ra vậy? Bạn và Bình đều tin tưởng ngân hàng quản lý tiền của bạn. Không có chuyển động thực sự của các tờ hóa đơn (vật lý) chuyển tiền. Tất cả những gì cần thiết là một mục tin nhập vào sổ đăng ký. Hay chính xác hơn, một mục trong sổ đăng ký mà cả bạn và Bình đều không kiểm soát hoặc sở hữu.

Và đó là vấn đề của các hệ thống hiện tại: Để tạo lập lòng tin giữa chúng ta, chúng ta phải phụ thuộc vào một bên thứ ba.

Trong nhiều năm, chúng ta đã phụ thuộc vào những "người trung gian" này để tin tưởng lẫn nhau.

Bạn có thể hỏi, "việc phụ thuộc vào họ thì có vấn đề gì?". Vấn đề là:

- Điều gì xảy ra nếu bản ghi giao dịch bị thiêu rụi trong một đám cháy?
- Điều gì xảy ra nếu người quản lý tài khoản đã nhầm lẫn, viết \\$1500 thay vì \\$1000?
- Điều gì sẽ xảy ra nếu anh ta không nhầm lẫn mà cố tình viết như thế trong bản ghi?

Câu hỏi nảy sinh tự nhiên là có chăng một hệ thống mà chúng ta vẫn có thể chuyển tiền cho nhau mà không cần ngân hàng?

Để trả lời câu hỏi này, cũng cần phải đi sâu hơn và tự hỏi mình một câu hỏi tốt hơn (xét cho cùng, chỉ những câu hỏi tốt hơn mới dẫn đến câu trả lời tốt hơn). Hãy suy nghĩ về nó trong một chút, chuyển tiền có nghĩa là gì? Chỉ là "đưa vào" một mục trong bản ghi. Câu hỏi tốt hơn sau đó sẽ là: *Có cách nào để chúng ta tự duy trì bản ghi, thay vì người khác làm điều đó cho chúng ta?*

Đó mới là một câu hỏi đáng để khám phá. Và câu trả lời là những gì bạn có thể đã đoán. Blockchain chính là câu trả lời cho câu hỏi sâu sắc đó. Đó là một phương pháp để duy trì bản ghi giữa chúng ta thay vì phụ thuộc vào người khác để làm điều đó cho chúng ta.

## VẬY NÓ LÀM NHƯ THẾ NÀO?

Bây giờ, khi một số câu hỏi đã bắt đầu xuất hiện trong đầu bạn, chúng ta sẽ có hứng thú để tìm hiểu cách hoạt động của kiểu lưu "bản ghi" phân tán này.

Yêu cầu của phương pháp này là phải có đủ số người cùng chí hướng, không muốn phụ thuộc vào bên thứ ba. Chỉ khi đó nhóm này có thể tự duy trì đăng ký của mình. Bao nhiêu là đủ? Ít nhất là ba, nhưng càng nhiều thì càng tốt. Trong ví dụ của mình, chúng ta giả sử rằng có mười cá nhân muốn từ bỏ ngân hàng hoặc bất kỳ bên thứ ba nào. Theo thỏa thuận chung, họ luôn có thông tin chi tiết về tài khoản của nhau mà không cần biết đến danh tính của người kia.

Mỗi người đều có một thư mục trống để bắt đầu. Khi tiến hành hoạt động, tất cả mười cá nhân này sẽ tiếp tục thêm các trang vào các thư mục hiện đang trống của họ. Và tập hợp các trang này sẽ tạo thành sổ đăng ký theo dõi các giao dịch.

Tiếp theo, mọi người trong mạng ngồi với một trang trống và một cây bút trong tay. Mọi người đều sẵn sàng viết bất kỳ giao dịch nào xảy ra trong hệ thống.

Bây giờ, giả sử người số #2 cần gửi \\$10 đến cho người số #9.

Để thực hiện giao dịch, người số #2 nói cho mọi người cùng nghe: "Tôi muốn chuyển \\$10 sang cho người số #9. Vậy, mọi người, xin vui lòng ghi điều đó trên các trang của mình." Mọi người kiểm tra xem #2 có đủ số dư trong tài khoản để chuyển \\$10 sang cho #9 hay không. Nếu người ấy có đủ số dư, mọi người sẽ ghi lại giao dịch trên các trang trống của họ.

Giao dịch sau đó được coi là hoàn thành. Thời gian trôi qua, nhiều người trong mạng cảm thấy cần phải chuyển tiền cho người khác. Bất cứ khi nào họ muốn thực hiện một giao dịch, họ thông báo cho mọi người khác. Ngay khi một người nghe thông báo, họ sẽ viết nó trên trang của mình.

Công việc này tiếp tục cho đến khi tất cả mọi người viết đầy trang hiện tại. Giả sử một trang có chỗ để ghi lại mười giao dịch, ngay sau khi giao dịch thứ mười được thực hiện, mọi người đều hết chỗ. Đó là lúc cần đặt trang đầy vào thư mục và đưa ra một trang mới, rồi lặp lại quy trình đã nêu ở trên.

Tuy nhiên, trước khi bỏ trang vào các thư mục của mình, ta cần niêm phong (đóng dấu) nó bằng một khóa duy nhất mà được mọi người trong mạng thống nhất. Bằng cách này, chúng ta sẽ đảm bảo rằng không ai có thể thực hiện bất kỳ thay đổi nào đối với nó một khi các bản sao của nó đã được đưa vào thư mục của mọi người. Nếu mọi người tin tưởng con dấu, thì mọi người đều tin tưởng vào nội dung của trang. Và việc niêm phong (đóng dấu) trang này chính là điểm mấu chốt của phương pháp này.

Trước đây, bên thứ ba (người trung gian) đã cho chúng ta niềm tin rằng bất cứ điều gì họ đã viết trong bản ghi thì sẽ không bao giờ bị thay đổi. Còn trong một hệ thống phân tán và phi tập trung như của chúng ta, sự tin tưởng đó được thay thế bằng con dấu niêm phong.

Trước khi tìm hiểu làm thế nào chúng ta có thể niêm phong (đóng dấu) trang, ta cũng cần biết hoạt động của con dấu, nói chung. Và như điều kiện tiên quyết cho việc này là tìm hiểu về một thứ mà ta tạm gọi là *Máy ma thuật (Magic Machine)*.

Hãy tưởng tượng một cỗ máy được bao bọc bởi những bức tường dày, có đầu vào bên tay trái và đầu ra bên tay phải. Nếu bạn gửi một hộp có thứ gì đó bên trong vào bên trái, nó sẽ nhả ra một hộp chứa thứ khác ở bên phải.

*Lưu ý:* Theo thuật ngữ của giới chuyên môn thì máy này được gọi là "Hàm băm" (như chúng tôi đã đề cập đến trong bài viết đã nói ở trên, xem Pi số 1–2, Tập 1), nhưng bây giờ chúng ta không ở trong tâm trạng quá kỹ thuật và vì vậy, hãy chỉ xem đây là những "cỗ máy ma thuật". Những ai đã biết thế nào là hàm băm thì sẽ thấy máy này hoạt động giống như hàm băm, còn những ai chưa biết thì hãy xem dưới đây.

Giả sử, bạn gửi số `4` vào bên trái, và chúng ta thấy nó cho ra cụm từ `'dcbea'` ở phía bên phải. Làm thế nào mà nó chuyển đổi số `4` thành từ này? Tạm thời không cần biết. Nhưng điều cần biết là: đây là một quá trình không thể đảo ngược. Cụ thể, với từ cho ra là `'dcbea'`, người ta không thể biết máy được "cho ăn" gì ở bên trái. Nhưng mỗi khi bạn cho số `4` vào máy, nó sẽ luôn phun ra cùng một kết quả, đó là từ `'dcbea'`. Hãy thử gửi một số khác, chẳng hạn là `26`. Chúng ta nhận được `'94c8e'` lần này. Như vậy, các từ có thể chứa cả chữ lẫn số.

*"Ta nên gửi gì từ phía bên trái của máy để nhận được ở bên phải một từ bắt đầu với ba số 0 đằng trước? Ví dụ: `000ab` hoặc `00098` hoặc `000fa`, hoặc bất cứ thứ gì khác."*

Hãy suy nghĩ về câu hỏi một lát. Ta biết rằng không thể tính ra được những gì đã gửi từ bên trái sau khi chúng ta được cho đầu ra dự kiến ở bên phải. Với một chiếc máy như vậy, thử hỏi chúng ta làm thế nào để có thể trả lời câu hỏi đặt ra ở trên? Một giải pháp có thể là: thử từng số trong vũ trụ (từng cái một) cho đến khi nhận được một từ bắt đầu bằng ba số `0` đứng đầu?

Là người lạc quan, sau vài ngàn lần thử, cuối cùng ta cũng có một con số (ví dụ `11802`) mà sẽ mang đến đầu ra ở bên phải như là yêu cầu.

Điều thú vị là, tuy rất khó để tính toán đầu vào cho đầu ra, nhưng luôn cực kỳ dễ dàng để kiểm tra liệu đầu vào dự kiến có mang lại đầu ra như yêu cầu hay không. Tất cả những gì cần làm là ném số vào máy và xem những gì ta đã nhận được ở phía bên phải của nó có giống như yêu cầu hay không. Chỉ có vậy. Hãy nhớ thuộc tính này của "máy ma thuật" trong suốt phần còn lại của bài viết:

*Với đầu ra đã cho, việc tính toán đầu vào là cực kỳ khó khăn, nhưng khi được cho một đầu vào và đầu ra, khá dễ dàng để kiểm tra liệu đầu vào có dẫn đến đầu ra.*

## SỬ DỤNG MÁY NÀY ĐỂ NIÊM PHONG MỘT TRANG NHƯ THẾ NÀO?

Như mọi khi, chúng ta sẽ bắt đầu với một tình huống tưởng tượng. Hãy tưởng tượng tôi đưa cho bạn hai hộp. Hộp đầu tiên chứa số `20893`. Sau đó, tôi hỏi: "Bạn có thể tìm ra một số mà khi thêm vào số trong hộp đầu tiên rồi đưa vào máy sẽ cho chúng ta một từ bắt đầu bằng ba số `0` hay không?"

Đây là một tình huống tương tự như chúng ta đã thấy trước đây và chúng ta đã biết rằng cách khả dĩ nhất để tính một số như vậy là bằng cách thử mọi số có thể trên đời.

Sau vài nghìn lần thử, ta đụng phải một con số, ví dụ `21191`, mà khi được thêm vào `20893` (tức là $$21191 + 20893 = 42084$$) rồi được đưa vào máy, sẽ mang lại một từ thỏa mãn yêu cầu của chúng ta.

Trong trường hợp như vậy, số này, tức là `21191`, trở thành con dấu cho số `20893`. Giả sử có một trang có số `20893` được viết trên đó. Để đóng dấu trang đó (tức là không ai có thể thay đổi nội dung của nó), chúng ta sẽ đặt một biểu tượng có nhãn `21191` trên đầu trang. Ngay sau khi số niêm phong (tức là `21191`) dán trên trang, trang sẽ được niêm phong.

*Lưu ý:* Số niêm phong được gọi là "Minh chứng Công việc" (*Proof Of Work*), có nghĩa số này là bằng chứng cho thấy các nỗ lực đã được thực hiện để tính toán ra nó. Tuy nhiên, ta sẽ gọi nó là "số niêm phong" theo mục đích của mình.

Nếu bất cứ ai muốn xác minh xem trang có bị thay đổi hay không, tất cả những gì anh ta phải làm là — cộng nội dung của trang với số niêm phong và nạp vào máy ma thuật. Nếu máy cho ra một từ có ba số `0` đứng đầu, nội dung đã không bị động chạm. Nếu từ cho ra không đáp ứng yêu cầu này, chúng ta có thể vứt bỏ trang vì nội dung của nó đã bị xâm phạm và không còn sử dụng được.

Để niêm phong trang có chứa các giao dịch của mạng, chúng ta sẽ cần tìm ra một số mà khi nó được thêm vào danh sách các giao dịch rồi cho vào máy, chúng ta nhận được ở bên phải một từ bắt đầu với ba số `0` đứng đầu.

*Lưu ý:* Ta sử dụng cụm từ "từ có ba số 0 đứng đầu" chỉ để làm ví dụ. Nó minh họa cách hoạt động của Hàm băm. Những thách thức thực sự là phức tạp hơn nhiều so với điều này, nghĩa là số lượng số `0` đứng đầu không chỉ là ba, mà có thể nhiều gấp bội.

Một khi số đó được tính ra thì trang được niêm phong với số đó, và nó cho phép bất cứ ai xác minh tính toàn vẹn của trang.

Bây giờ ta đã biết về việc niêm phong trang, ta sẽ quay lại thời điểm mà chúng ta đã viết xong giao dịch thứ mười trên trang và ta đã hết dung lượng để viết thêm.

Ngay khi mọi người hết chỗ trong trang để viết thêm các giao dịch, họ sẽ tiến hành việc tính toán số niêm phong cho trang để có thể cất nó trong thư mục. Mọi người trong mạng đều tính toán. Người đầu tiên trong mạng tìm ra số niêm phong thông báo nó cho mọi người khác.

Ngay lập tức khi nghe được số niêm phong, mọi người xác minh xem nó có mang lại đầu ra như yêu cầu hay không. Nếu có, mọi người sẽ dán nhãn trang của họ bằng số này và bỏ nó vào thư mục của họ.

Nhưng điều gì sẽ xảy ra nếu đối với ai đó, giả sử người số #7, số niêm phong được công bố không mang lại đầu ra như yêu cầu? Những trường hợp như vậy không phải là bất thường, vì những lý do cho việc này có thể là:

- Anh ta có thể đã nghe nhầm các giao dịch được công bố trên mạng;
- Anh ta có thể đã viết sai các giao dịch được công bố trên mạng;
- Anh ta có thể đã định gian lận hoặc không trung thực khi viết giao dịch, để làm lợi cho bản thân hoặc người khác trong mạng.

Bất kể lý do là gì, người số #7 chỉ có một lựa chọn – loại bỏ trang của mình và sao chép nó từ người khác để anh ta cũng có thể đặt nó vào thư mục giống như mọi người, nếu anh ta muốn được tiếp tục là một phần của mạng.

Bất cứ số niêm phong nào được đa số đồng ý, sẽ trở thành số niêm phong trung thực.

Vậy thì tại sao mọi người lại dành tài nguyên để thực hiện việc tính toán khi họ biết rằng người khác sẽ tính toán và thông báo cho họ? Tại sao không ngồi yên và chờ thông báo?

Câu hỏi tuyệt vời. Đây là lúc nói đến chuyện phần thưởng và ưu đãi. Mọi người là thành phần của Blockchain đều đủ điều kiện nhận phần thưởng. Người đầu tiên tính ra số niêm phong được thưởng bằng tiền cho những nỗ lực của anh ta (cho cả việc sử dụng năng lượng CPU và điện).

Đơn giản hãy tưởng tượng, nếu số #5 tính toán số niêm phong của một trang, anh ta sẽ được thưởng một số tiền, giả sử là \\$1. Nói cách khác, số dư tài khoản của #5 được tăng lên với \\$1 mà không làm giảm số dư tài khoản của bất kỳ ai khác.

Đó là cách Bitcoin ra đời. Nó là loại tiền đầu tiên được giao dịch trên Blockchain (các bản ghi phân tán). Và đổi lại, để giữ cho những nỗ lực đang diễn ra trong mạng, mọi người đã được thưởng Bitcoin. Khi có đủ nhiều người sở hữu Bitcoin, chúng sẽ tăng về giá trị, khiến người khác muốn có Bitcoin; làm cho chúng tăng giá trị hơn nữa; làm cho nhiều người thậm chí muốn Bitcoin hơn; làm cho chúng tăng trưởng về giá trị hơn nữa; và cứ như thế...

Một khi mọi người bỏ trang vào các thư mục của họ, họ đưa ra một trang trống mới và lặp lại toàn bộ quá trình trên toàn bộ trang này và cứ như thế mãi.

Hãy xem một trang đơn lẻ như là một Khối các giao dịch, và khi ấy việc xem thư mục là tập của các trang (các Khối) đã biến nó thành một chuỗi khối. Đây là thuật ngữ tiếng Việt thường được dùng khi nói về Blockchain.

Tuy nhiên, đây vẫn chưa phải là tất cả. Vẫn còn một điều mà tôi chưa nói với bạn.

Hãy tưởng tượng có năm trang trong thư mục đã được niêm phong. Điều gì sẽ xảy ra nếu tôi quay lại trang thứ ba và sửa đổi một giao dịch để làm lợi cho bản thân? Số niêm phong sẽ cho phép bất cứ ai phát hiện sự không nhất quán trong các giao dịch, phải không? Điều gì sẽ xảy ra nếu tôi tính toán lại một số niêm phong mới cho các giao dịch được sửa đổi và thay vào đó gắn nhãn cho trang đó? Rõ ràng đây là vấn đề vô cùng hệ trọng.

Để ngăn chặn khả năng một người nào đó quay lại và sửa đổi một trang (Khối) cũng như số niêm phong, cần có một chút thay đổi trong cách tính số niêm phong, như sau đây.

Hãy nhớ là tôi nói với bạn rằng tôi đưa cho bạn hai hộp – một hộp chứa số `20893` và hộp trống khác để bạn ghi kết quả tính toán? Trong thực tế, để tính con số dùng cho niêm phong trong Blockchain, thay vì hai hộp, cần có ba cái, trong đó hai được điền sẵn và một để ghi kết quả tính toán. Cụ thể là, một hộp chứa danh sách các giao dịch, một hộp sẽ chứa số niêm phong tính được, còn hộp thứ ba chứa đầu ra của cỗ máy ma thuật đối với trang trước (một con số đáp ứng các điều kiện đã yêu cầu, cho trang trước). Và khi nội dung của cả ba hộp được cộng lại và đưa vào máy, kết quả cho ra phía bên phải cần đáp ứng các điều kiện đã yêu cầu.

Với thủ thuật nhỏ gọn này chúng ta đã đảm bảo được rằng mọi trang đều phụ thuộc vào trang trước đó. Do đó, nếu ai đó phải sửa đổi một trang đã qua, anh ta cũng sẽ phải thay đổi nội dung và số niêm phong của tất cả các trang sau đó, để giữ cho được sự thống nhất.

Đến đây mới có thể xem là tạm đủ về Blockchain, và bạn hiểu vì sao trong bài viết về tiền mật mã (xem Pi, Tập 1, số 3, 2017) chúng tôi sử dụng thuật ngữ "Xích khối" mà không dùng "Chuỗi khối". Đơn giản chúng tôi muốn nhấn mạnh rằng các khối dữ liệu ở đây được "móc nối" với nhau theo kiểu các mắt xích (trong xe đạp), mà không phải được xâu vào với nhau như kiểu chuỗi hạt.

Nếu một cá nhân, trong số mười người nói tới lúc ban đầu, cố gắng gian lận và sửa đổi nội dung của chuỗi khối (thư mục chứa các trang có danh sách các giao dịch), anh ta sẽ phải điều chỉnh một số trang và cũng phải tính toán số niêm phong mới cho tất cả các trang này. Chúng ta biết việc tính toán số niêm phong là khó khăn như thế nào. Do đó, một kẻ bất lương trong mạng lưới không thể đánh bại chín người trung thực.

Điều sẽ xảy ra là, từ trang mà anh chàng không trung thực cố gắng gian lận, anh ta sẽ tạo ra một xích khác trong mạng, nhưng xích đó sẽ không bao giờ có thể bắt kịp xích trung thực — đơn giản vì những nỗ lực và tốc độ của một anh chàng không thể đánh bại nỗ lực và tốc độ được tích lũy của chín. Qua đó, đảm bảo rằng xích dài nhất trong mạng là xích trung thực.

Khi tôi nói với bạn rằng một kẻ bất lương không thể đánh bại chín người trung thực thì liệu có gì "lăn tăn" gợn lên trong đầu bạn hay không? Điều gì sẽ xảy ra nếu, thay vì một, có tới sáu kẻ biến thành không trung thực? Nếu phần lớn các cá nhân trong xã hội quyết định biến thành không trung thực và lừa gạt phần còn lại của xã hội, thì Blockchain sẽ không còn đạt được mục đích của mình, vì nó không được thiết kế cho một xã hội như vậy. Giới chuyên môn gọi đây là kiểu "Tấn công 51%" đối với Blockchain.

Hi vọng rằng đến đây bạn đọc đã hiểu được khái niệm Blockchain một cách "dân dã". Để hiểu nó một cách thấu đáo và khoa học hơn, xin các bạn vui lòng đối chiếu với những gì đã được viết trong những số đầu của Pi đã nói tới ở trên, với lưu ý rằng cái "máy ma thuật" chính là hàm băm mật mã SHA-256. Để thấy được những ứng dụng độc đáo của Blockchain trong thực tiễn hiện nay, xin vui lòng xem các bài viết tiếp theo.
