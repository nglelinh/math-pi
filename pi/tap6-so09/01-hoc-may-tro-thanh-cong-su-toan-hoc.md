---
layout: pi_article
issue_slug: "tap6-so09"
section: "Đường vào Toán học"
title: "Học máy trở thành cộng sự Toán học"
pages: "2–7"
lang: vi
permalink: /pi/tap6-so09/hoc-may-tro-thanh-cong-su-toan-hoc/
---

**KEYSEY HOUSTON-EDWARDS**[^1]

*(Người dịch: Huệ Chi[^2])*

[^1]: Theo *Quanta Magazine*.
[^2]: Hà Nội.

*Hai hợp tác gần đây giữa các nhà toán học và công ty DeepMind đã cho thấy tiềm năng của học máy trong việc giúp các nhà nghiên cứu đưa ra các giả thuyết mới trong toán học.*

Các nhà toán học thường làm việc cùng nhau khi muốn tìm kiếm những cái nhìn sâu sắc về một vấn đề khó. Đó là một kiểu quy trình cộng tác có vẻ như đòi hỏi hoàn toàn sự trao đổi giữa người và người.

Nhưng trong hai kết quả mới đây, máy móc đã thay thế một phần vai trò của người cộng tác khoa học. Các bài báo của kiểu hợp tác như vậy được hoàn thành vào cuối tháng 11 năm 2021, và được tóm tắt trong một bài báo gần đây trên tạp chí *Nature*.

Geordie Williamson, một nhà toán học của Đại học Sydney và là đồng tác giả của một trong những bài báo đó, cho biết: *"Những điều tôi yêu thích ở toán học là các khía cạnh trực giác và sáng tạo của nó. Các mô hình học máy đã hỗ trợ những điều đó theo cách mà trước đây tôi chưa từng cảm nhận được từ máy tính."*

Hai nhóm nhà toán học khác nhau đã làm việc cùng với công ty chuyên phát triển các hệ thống trí tuệ nhân tạo tiên tiến DeepMind, một công ty con của Alphabet (công ty mẹ của Google).

András Juhász và Marc Lackenby của Đại học Oxford đã dạy các mô hình học máy của DeepMind để tìm kiếm các mẫu lặp trong các đối tượng hình học có tên gọi là *nút*. Các mô hình đã phát hiện ra các kết nối mà Juhász và Lackenby xây dựng ra để liên kết hai lĩnh vực trong lý thuyết nút mà từ lâu các nhà toán học đã phỏng đoán là có liên quan với nhau. Trong một công trình khác, Williamson đã sử dụng các mô hình học máy để tinh chỉnh một giả thuyết cũ kết nối giữa đồ thị và đa thức.

Trong nhiều năm, máy tính đã hỗ trợ nghiên cứu toán học như một công cụ trợ giúp chứng minh nhằm đảm bảo tính đúng đắn trong các bước suy luận logic của một chứng minh toán học, hoặc như một công cụ mạnh có thể xử lý một lượng lớn các dữ liệu để tìm ra các phản ví dụ cho các giả thuyết.

Các công trình mới kể trên đại diện cho một hình thức hợp tác khác giữa con người và máy móc. Nó chỉ ra rằng bằng cách kết hợp một cách có chọn lọc học máy vào giai đoạn phát triển của nghiên cứu, các nhà toán học có thể phát hiện ra các manh mối mà có thể khó tìm thấy chúng nếu không có sự trợ giúp của máy móc.

Radmila Sazdanovic của Đại học Bang North Carolina cho biết: *"Điều tuyệt vời nhất về các công trình này – và nó thực sự là một bước đột phá lớn – là tất cả các mảnh ghép khớp lại với nhau và những người này đã làm việc như một nhóm. Đó thực sự là một hợp tác liên ngành."*

Tuy nhiên, một số nhà quan sát coi những hợp tác này không phải là một cuộc cách mạng trong cách thức tiến hành nghiên cứu toán học. Trong khi máy tính hướng các nhà toán học tới một loạt các mối quan hệ có thể có thì bản thân các nhà toán học cần xác định xem những mối quan hệ nào là đáng khám phá.

Ernest Davis, một nhà khoa học máy tính của Đại học New York, viết trong email: *"Tất cả những công việc khó khăn đều được thực hiện bởi con người – các nhà toán học."*

### Các mẫu lặp trong dữ liệu

Học máy dự đoán kết quả đầu ra dựa vào dữ liệu đầu vào: nếu cung cấp cho nó một dữ liệu điển hình về sức khỏe thì nó sẽ đưa ra một chẩn đoán lâm sàng; nếu đưa cho nó hình ảnh của một con vật thì nó sẽ cho biết tên của loài đó.

Điều này thường được thực hiện thông qua tiếp cận học máy có tên là *học có giám sát*, trong đó các nhà nghiên cứu chủ yếu dạy máy tính đưa ra dự đoán bằng cách cung cấp cho nó nhiều ví dụ.

Chẳng hạn, hãy tưởng tượng bạn muốn dạy một mô hình học máy xác định xem một bức ảnh chụp một con mèo hay là một con chó. Đầu tiên, các nhà nghiên cứu cung cấp cho mô hình học máy nhiều ví dụ về mỗi loài. Dựa trên các dữ liệu huấn luyện đó, máy tính xây dựng một hàm toán học cực kỳ phức tạp, mà về bản chất là một cỗ máy đưa ra các dự đoán. Sau đó, một khi chức năng dự đoán đã được thiết lập, các nhà nghiên cứu đưa ra một bức ảnh mới cho mô hình và nó sẽ trả lời đó là mèo hay chó với xác suất tương ứng.

Để khiến việc học có giám sát trở thành một công cụ nghiên cứu hữu ích, các nhà toán học phải tìm ra những câu hỏi phù hợp để DeepMind giải quyết. Họ cần các bài toán liên quan đến các đối tượng toán học mà ở đó có sẵn nhiều dữ liệu huấn luyện – một tiêu chí mà nhiều vấn đề toán học không đáp ứng được.

Họ cũng cần tìm cách tận dụng khả năng mạnh mẽ của DeepMind trong việc phát hiện các mối liên hệ tiềm ẩn, đồng thời khắc phục những hạn chế đáng kể của nó với vai trò là cộng tác viên khoa học. Thông thường, mô hình học máy hoạt động như một hộp đen, tạo ra kết quả đầu ra từ các dữ liệu đầu vào theo các quy tắc mà con người không thể giải mã được.

Alex Davies, một nhà nghiên cứu tại DeepMind, cho biết: *"[Máy tính] có thể nhìn thấy những điều bất thường, nhưng cũng phải vật lộn để giải thích một cách hiệu quả."*

Các nhà toán học không tìm đến DeepMind chỉ để có các câu trả lời đúng. Để thực sự có những tiến bộ khoa học, họ cần biết lý do vì sao lại có các mối liên hệ – bước mà máy tính không thể làm được.

### Kết nối các bất biến

Năm 2018, Williamson và Demis Hassabis, giám đốc điều hành và đồng sáng lập của DeepMind, cùng được bầu làm thành viên của Hội Khoa học Hoàng gia Anh (Royal Society), một tổ chức gồm các nhà khoa học xuất sắc của Anh. Trong giờ nghỉ giải lao tại buổi lễ kết nạp, họ nhận thấy có những mối quan tâm chung.

Williamson nói: *"Tôi đã suy nghĩ một chút ít về cách học máy có thể giúp ích cho toán học và anh ấy đã suy nghĩ rất nhiều về điều đó. Kiểu như chúng tôi nảy ra những ý tưởng từ nhau."*

Họ quyết định rằng một chuyên ngành toán học được gọi là lý thuyết nút sẽ là nền tảng thử nghiệm lý tưởng cho sự hợp tác giữa con người và máy tính. Nó liên quan đến các đối tượng toán học có tên gọi là nút, mà bạn có thể coi như những vòng dây chằng chịt. Lý thuyết nút phù hợp với các yêu cầu đối với học máy vì nó có dữ liệu phong phú – có hàng triệu nút tương đối đơn giản – và vì nhiều thuộc tính của nút thắt có thể được tính toán dễ dàng bằng phần mềm hiện có.

Williamson đề nghị DeepMind liên hệ với Lackenby, một nhà lý thuyết nút có tiếng, để tìm ra một vấn đề toán học cụ thể để giải quyết.

Juhász và Lackenby hiểu rõ điểm mạnh và điểm yếu của học máy. Với những thứ đó, họ hy vọng sẽ sử dụng nó để tìm ra những mối liên hệ mới giữa các loại bất biến khác nhau, những thuộc tính được sử dụng để phân biệt các nút với nhau.

Hai nút được coi là khác nhau khi không thể tháo gỡ chúng (mà không cắt chúng) để chúng trông giống nhau. Bất biến là các thuộc tính bản chất của nút, không thay đổi trong quá trình tháo gỡ (do đó có tên là "bất biến"). Vì vậy, nếu hai nút có một bất biến nhận các giá trị khác nhau, thì không thể thao tác để chúng trở nên giống nhau.

Có nhiều loại bất biến nút khác nhau, được đặc trưng bởi cách mà chúng mô tả các nút. Một số trong chúng mang tính hình học nhiều hơn, một số khác mang tính đại số và một số thì có tính tổ hợp. Tuy nhiên, các nhà toán học chỉ có thể thiết lập được rất ít mối quan hệ giữa các bất biến thuộc các loại khác nhau. Họ thường không biết liệu các bất biến khác nhau có thực chất đo lường cùng một đặc điểm của nút từ các góc nhìn khác nhau hay không.

### Xác minh chữ ký

Để theo đuổi câu hỏi của Juhász và Lackenby, các nhà nghiên cứu tại DeepMind đã phát triển một bộ dữ liệu với hơn 2 triệu nút. Đối với mỗi nút, họ tính toán các bất biến khác nhau. Sau đó, họ sử dụng học máy để tìm kiếm các mẫu lặp gắn kết các bất biến với nhau. Máy tính phát hiện được nhiều mẫu, nhưng hầu hết trong số đó không quá thú vị đối với các nhà toán học.

*"Chúng tôi thấy khá nhiều mẫu lặp đã được biết đến hoặc đã được chỉ ra là không đúng,"* Lackenby nói. *"Là những nhà toán học, chúng tôi đã loại bỏ khá nhiều thứ mà máy tính gửi cho chúng tôi."*

Không giống như Juhász và Lackenby, hệ thống học máy không hiểu được lý thuyết toán học đằng sau. Dữ liệu đầu vào được tính toán từ các bất biến nút, nhưng máy tính chỉ nhìn thấy danh sách các con số.

Davis cho biết: *"Về phía hệ thống học máy, các con số đó cũng giống như doanh số bán hàng của nhiều món ăn khác nhau tại cửa hàng McDonald mà thôi."*

Cuối cùng, hai nhà toán học quyết định tìm cách dạy máy tính xuất ra một bất biến đại số quan trọng được gọi là "chữ ký" của một nút chỉ dựa trên thông tin về các bất biến hình học của nút.

Sau khi Juhász và Lackenby xác định được vấn đề, các nhà nghiên cứu tại DeepMind bắt đầu xây dựng thuật toán học máy cụ thể. Họ đã huấn luyện máy tính lấy 30 bất biến hình học của một nút làm đầu vào và xuất ra chữ ký của nút. Thuật toán hoạt động tốt và sau một vài tuần làm việc, DeepMind có thể dự đoán chính xác chữ ký của hầu hết các nút.

Tiếp theo, các nhà nghiên cứu cần tìm hiểu xem mô hình học máy đã đưa ra những dự đoán này như thế nào. Để làm điều đó, nhóm nghiên cứu tại DeepMind quay sang một kỹ thuật được gọi là phân tích độ quan trọng, được sử dụng để xác định xem đầu vào nào có tác động lớn nhất trong việc tạo ra kết quả đầu ra. Họ thay đổi một chút giá trị của từng đầu vào, mỗi lần chỉ thay đổi một giá trị, và kiểm tra xem thay đổi nào có tác động mạnh nhất đến kết quả đầu ra.

Nếu một thuật toán được thiết kế để dự đoán liệu bức ảnh có phải là của một con mèo hay không, khi thực hiện phân tích độ quan trọng, các nhà nghiên cứu sẽ làm mờ một số mảnh nhỏ của bức ảnh và sau đó kiểm tra xem máy tính có còn nhận ra con mèo hay không. Chẳng hạn, họ có thể nhận thấy rằng các điểm ảnh ở góc của bức ảnh ít quan trọng hơn so với các điểm ảnh tạo nên tai mèo.

Khi các nhà nghiên cứu áp dụng kỹ thuật phân tích độ quan trọng vào dữ liệu về nút, họ quan sát được rằng 3 trong số 30 bất biến hình học dường như đặc biệt quan trọng đối với cách mà mô hình học máy đưa ra dự đoán. Cả ba bất biến này đều đo lường các đặc điểm về mũi của nút, một ống rỗng bao quanh nút, giống như lớp cao su bọc xung quanh một sợi cáp.

Dựa trên thông tin này, Juhász và Lackenby xây dựng một công thức liên hệ chữ ký của một nút với ba bất biến hình học đó. Công thức cũng sử dụng một bất biến phổ biến khác, là thể tích của một hình cầu mà nút được khoét ra từ đó. Khi họ kiểm tra công thức trên các nút cụ thể, nó có vẻ như là đúng, nhưng điều đó không đủ để khẳng định một định lý toán học mới. Các nhà toán học tìm kiếm một phát biểu phù hợp mà họ có thể chứng minh là đúng – và điều đó còn khó hơn.

*"Mọi chuyện diễn ra không suôn sẻ lắm,"* Lackenby kể.

Trực giác của Juhász và Lackenby, được hình thành qua nhiều năm nghiên cứu các vấn đề tương tự, cho họ biết rằng công thức vẫn còn thiếu một thứ gì đó. Họ nhận ra rằng cần phải đưa ra một bất biến hình học khác, gọi là bán kính đơn ánh, nôm na đo lường chiều dài của một số đường cong liên quan đến nút. Đó là một bước sử dụng thứ trực giác được rèn giũa của các nhà toán học, nhưng được kích hoạt nhờ những hiểu biết cụ thể mà họ thu thập được từ những mối liên kết thô mà mô hình học máy của DeepMind xác định được.

*"Thật tốt là các mô hình học máy có những điểm mạnh và điểm yếu hoàn toàn ngược với con người,"* Adam Zsolt Wagner, Đại học Tel Aviv, nói.

Việc điều chỉnh đã thành công. Bằng cách kết hợp thông tin về bán kính đơn ánh với ba bất biến hình học được DeepMind xác định, Juhász và Lackenby tạo ra được một công thức chặt chẽ để tính chữ ký của một nút. Kết quả cuối cùng có tinh thần của một sự hợp tác thực sự.

*"Đó quả thực là một quá trình nhiều bước, có sự tham gia của cả các chuyên gia học máy của DeepMind và chúng tôi"*, Lackenby kể lại.

### Chuyển đổi đồ thị thành đa thức

Dựa trên đà phát triển của dự án về lý thuyết nút, vào đầu năm 2020, DeepMind quay sang Williamson để xem liệu anh có muốn thử nghiệm một quy trình tương tự trong lĩnh vực của mình, lý thuyết biểu diễn, hay không. Lý thuyết biểu diễn là một nhánh của toán học nghiên cứu các cách kết hợp các yếu tố cơ bản của toán học như các đối xứng để tạo ra các đối tượng phức tạp hơn.

Trong chuyên ngành này, các đa thức Kazhdan–Lusztig là các đối tượng đặc biệt quan trọng. Chúng được xây dựng dựa trên các cách sắp xếp lại các vật nào đó – chẳng hạn như cách hoán đổi thứ tự của hai vật trong một danh sách các vật cho trước – được gọi là hoán vị. Mỗi đa thức Kazhdan–Lusztig được xây dựng từ một cặp hoán vị và mã hóa thông tin về mối quan hệ của chúng. Chúng rất bí ẩn và có các hệ số thường rất khó tính toán.

Do đó, các nhà toán học cố gắng hiểu đa thức Kazhdan–Lusztig thông qua các đối tượng dễ làm việc hơn, gọi là đồ thị Bruhat. Mỗi đỉnh của đồ thị Bruhat biểu diễn một hoán vị của cùng một số các vật cụ thể. Các cạnh nối các đỉnh tương ứng với các hoán vị chỉ khác nhau một phép hoán đổi thứ tự của hai vật trong đó.

Vào những năm 1980, George Lusztig và Matthew Dyer, một cách độc lập với nhau, đã dự đoán rằng phải có mối quan hệ giữa đồ thị Bruhat và đa thức Kazhdan–Lusztig. Mối quan hệ như vậy sẽ hữu ích vì đa thức là đối tượng nền tảng hơn, trong khi đồ thị lại đơn giản hơn trong các tính toán.

Và, cũng giống như bài toán dự đoán một bất biến nút bằng cách sử dụng một bất biến nút khác, bài toán này rất phù hợp với năng lực của DeepMind. Ban đầu, nhóm nghiên cứu của DeepMind huấn luyện mô hình học máy trên gần 20.000 đồ thị ghép đôi Bruhat và đa thức Kazhdan–Lusztig.

Sau một thời gian ngắn, nó có thể thường xuyên dự đoán đúng đa thức Kazhdan–Lusztig từ đồ thị Bruhat. Nhưng để viết ra được cách thức chuyển từ cái này sang cái kia, Williamson cần biết máy tính đã đưa ra dự đoán của nó như thế nào.

### Một công thức, nếu bạn có thể chứng minh nó

Ở đây, một lần nữa, các nhà nghiên cứu DeepMind đã sử dụng kỹ thuật xác định độ quan trọng. Đồ thị Bruhat rất lớn, nhưng các dự đoán của máy tính chủ yếu dựa trên một số lượng nhỏ các cạnh. Các cạnh biểu diễn các sự hoán đổi vị trí của các số cách xa nhau (như 1 và 9) có vai trò quan trọng trong việc dự đoán hơn là các cạnh kết nối các hoán vị đảo vị trí các số liền nhau (như 4 và 5). Đó là một manh mối mà Williamson sau đó phải phát triển thêm.

Williamson kể lại: *"Alex [Davies] liên tục nói với tôi rằng những cạnh này, không hiểu vì lý do gì, quan trọng hơn rất nhiều so với những cạnh khác. Quả bóng lại bay về sân của tôi, và tôi đã nhìn chằm chằm vào chúng trong vài tháng."*

Sau đó Williamson nghĩ ra khoảng 10 công thức chuyển đổi đồ thị Bruhat thành đa thức Kazhdan–Lusztig. Sau đó, nhóm nghiên cứu của DeepMind kiểm tra chúng trên hàng triệu ví dụ về đồ thị Bruhat. Đối với những công thức đầu tiên của Williamson, nhóm của DeepMind đã nhanh chóng tìm thấy các phản ví dụ – và cho thấy các công thức đưa ra là không đúng.

Nhưng cuối cùng Williamson đã tìm ra một công thức có vẻ phù hợp. Nó liên quan đến việc chia nhỏ đồ thị Bruhat thành các phần giống như hình khối và sử dụng thông tin đó để tính đa thức Kazhdan–Lusztig. Kể từ đó, các nhà nghiên cứu của DeepMind đã xác thực công thức đó trên hàng triệu ví dụ. Giờ đây, Williamson và các nhà toán học khác phải chứng minh công thức đó là đúng.

Sử dụng máy tính để kiểm tra các ví dụ là một phần quen thuộc trong nghiên cứu toán học. Nhưng những hợp tác gần đây làm cho máy tính trở nên hữu ích theo một cách mới. Đối với các bài toán nặng về dữ liệu, học máy có thể giúp chỉ dẫn các nhà toán học theo những hướng mới, giống như một đồng nghiệp thường đưa ra một đề xuất vậy.
