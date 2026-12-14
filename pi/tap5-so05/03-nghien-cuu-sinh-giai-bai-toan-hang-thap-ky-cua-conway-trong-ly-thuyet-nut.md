---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "nghien-cuu-sinh-giai-bai-toan-hang-thap-ky-cua-conway-trong-ly-thuyet-nut"
section: "Đường vào Toán học"
title: "Nghiên cứu sinh giải bài toán hàng thập kỷ của Conway trong lý thuyết nút"
author: "E. Klarreich (Vũ Thế Khôi dịch)"
pages: "10–15"
lang: vi
permalink: /pi/tap5-so05/nghien-cuu-sinh-giai-bai-toan-hang-thap-ky-cua-conway-trong-ly-thuyet-nut/
---

*Theo Quanta Magazine. Người dịch: Vũ Thế Khôi (Viện Toán học Việt Nam).*

Vào mùa hè năm 2018, tại một hội nghị về hình học và tô pô chiều thấp, Lisa Piccirillo đã nghe về một bài toán nhỏ hấp dẫn. Đó dường như là một nơi thử nghiệm tốt cho một số kỹ thuật mà cô phát triển lúc đó, khi đang là nghiên cứu sinh tại Đại học Texas, Austin.

"Tôi không cho phép mình nghĩ bài toán đó vào ban ngày," cô nói, "bởi vì tôi không coi nó là một bài toán thực sự. Tôi đã nghĩ đó chỉ như một bài tập về nhà của mình."

Câu hỏi đặt ra rằng liệu nút Conway, một nút nổi tiếng được nhà toán học huyền thoại John Horton Conway phát hiện ra cách đây hơn nửa thế kỷ, có phải là một "lát cắt" của một nút có chiều cao hơn hay không. Tính chất "lát cắt" là một trong những câu hỏi tự nhiên đầu tiên mà các nhà lý thuyết nút đặt ra với các nút trong không gian, và các nhà toán học có câu trả lời cho tất cả hàng nghìn nút với không quá 12 điểm giao cắt — trừ một trường hợp ngoại lệ. Nút Conway, với 11 điểm giao cắt, đã khiến các nhà toán học phải quan tâm chú ý trong nhiều thập kỷ.

Chưa đến một tuần sau, Piccirillo đã có câu trả lời: nút Conway không phải là "lát cắt". Vài ngày sau, cô gặp Cameron Gordon, một giáo sư tại Đại học Texas Austin, và tình cờ đề cập đến lời giải của mình.

"Tôi đã nói: cái gì? kết quả này sẽ đăng ngay trên *Annals*!" Gordon kể lại, đề cập đến *Annals of Mathematics*, một trong những tạp chí hàng đầu của toán học.

Piccirillo, hiện là thực tập sau tiến sĩ tại Đại học Brandeis, cho biết: Ông ấy bắt đầu hét lên, "Tại sao bạn không thấy phấn khích hơn?" "Ông ấy có vẻ hơi hoảng."

Gordon kể: "Tôi không nghĩ rằng cô ấy nhận ra được bài toán này lâu đời và nổi tiếng đến mức nào."

Chứng minh của Piccirillo được đăng trên *Annals of Mathematics* vào tháng Hai năm 2020. Bài báo, cùng với các công trình khác của cô, đã mang cho cô một lời mời làm việc dài hạn tại Viện Công nghệ Massachusetts bắt đầu vào ngày 01/7/2020, chỉ 14 tháng sau khi cô có bằng tiến sĩ.

Câu hỏi về tính chất "lát cắt" của nút Conway nổi tiếng không phải chỉ vì người ta không có câu trả lời trong một thời gian dài. Các nút có tính "lát cắt" cho các nhà toán học một cách để thăm dò bản chất kỳ lạ của không gian 4 chiều, trong đó các hình cầu hai chiều có thể bị thắt nút, đôi khi theo những cách nhàu nát đến mức không thể làm trơn chúng. Charles Livingston, giáo sư hưu trí tại Đại học Indiana cho biết: "tính chất 'lát cắt' liên quan đến một số câu hỏi sâu sắc nhất trong tô pô 4 chiều hiện nay".

Giáo sư Joshua Greene ở trường Cao đẳng Boston, người hướng dẫn luận văn tốt nghiệp cho Piccirillo khi cô còn là sinh viên, cho biết: "Câu hỏi này, liệu nút Conway có phải 'lát cắt' hay không, đã trở thành một thử thách cho rất nhiều sự phát triển hiện đại xung quanh lý thuyết nút. Thật sự rất vui khi thấy một người mà tôi quen biết bấy lâu nay đột nhiên rút được thanh kiếm ra khỏi tảng đá."

### Hình cầu ma thuật

Hầu hết chúng ta nghĩ một nút tồn tại trong một đoạn dây có hai đầu, còn trong mô hình của các nhà toán học hai đầu dây được nối với nhau, vì vậy nút không thể tháo gỡ ra được. Trong thế kỷ qua, các vòng nút thắt này đã làm sáng tỏ các chủ đề từ vật lý lượng tử đến cấu trúc của DNA, cũng như cấu trúc tô pô của không gian 3 chiều.

Nhưng thế giới của chúng ta, bao gồm cả chiều thời gian, là 4 chiều. Vì vậy một câu hỏi tự nhiên đặt ra là liệu có một lý thuyết tương ứng về các nút trong không gian 4 chiều hay không. Đây không chỉ là vấn đề lấy tất cả các nút chúng ta có trong không gian 3 chiều và đưa chúng vào trong không gian 4 chiều: trong không gian 4 chiều, bất kỳ nút nào cũng có thể gỡ được ra vì các sợi dây có thể di chuyển được qua nhau trong không gian 4 chiều.

Để tạo một đối tượng thắt nút trong không gian 4 chiều, bạn cần dùng một hình cầu 2 chiều chứ không phải là một vòng dây 1 chiều. Giống như không gian 3 chiều cung cấp đủ chỗ để tạo ra các vòng dây thắt nút nhưng không đủ chỗ cho ta tháo chúng ra, không gian 4 chiều cung cấp một môi trường như vậy cho các hình cầu thắt nút, điều đã được các nhà toán học xây dựng lần đầu tiên vào những năm 1920.

Thật khó để hình dung một quả cầu thắt nút trong không gian 4 chiều, sẽ dễ hơn nếu trước tiên bạn nghĩ về một quả cầu bình thường trong không gian 3 chiều. Khi cắt nó bằng một mặt phẳng, bạn sẽ nhận được các vòng tròn thông thường, không bị thắt nút. Nhưng khi bạn cắt qua một hình cầu bị thắt nút trong không gian 4 chiều, bạn có thể nhận được các nút thắt (hoặc có thể là một hay nhiều vòng tròn liên kết với nhau tùy thuộc vào vị trí bạn cắt). Khi một nút có thể nhận được bằng cách cắt một quả cầu thắt nút ta nói nó có tính chất "lát cắt". Một số nút không phải là "lát cắt", ví dụ như nút ba lá ở hình bên.

![Nút ba lá không phải "lát cắt"](/public/pi/tap5-so05/figures/fig03-trefoil-knot.svg)

Các nút "cung cấp một cầu nối giữa các câu chuyện 3 chiều và 4 chiều của lý thuyết nút", Greene nói.

Nhưng có một nếp nhăn tạo nên sự phong phú, đặc biệt cho câu chuyện 4 chiều: Trong tô pô 4 chiều, có hai định nghĩa khác nhau về thế nào là "lát cắt". Trong một loạt các phát triển mang tính cách mạng vào đầu những năm 1980 (đã mang về giải thưởng Fields cho cả Michael Freedman và Simon Donaldson), các nhà toán học đã phát hiện ra rằng không gian 4 chiều không chỉ chứa các hình cầu trơn nhẵn mà chúng ta hình dung bằng trực giác — nó còn chứa các hình cầu bị vò nhàu nát đến mức chúng không thể ủi trơn ra được. Câu hỏi nút nào là "lát cắt" còn tùy thuộc vào việc bạn có chọn những quả cầu nhàu nát này hay không.

Shelly Harvey từ Đại học Rice cho biết: "Đây là những vật thể rất, rất kỳ lạ, tồn tại như một phép màu." (Tại buổi nói chuyện của Harvey năm 2018, Piccirillo lần đầu tiên biết về vấn đề nút thắt Conway.)

Những hình cầu kỳ lạ này không phải là một lỗi trong cấu trúc tô pô 4 chiều, mà là một tính chất đặc biệt. Việc các nút là "lát cắt tô pô" nhưng không phải là "lát cắt trơn" — có nghĩa chúng chỉ nhận được bằng cách cắt một số hình cầu không trơn — cho phép các nhà toán học xây dựng cái gọi là phiên bản "kỳ lạ" của không gian 4 chiều thông thường. Những phiên bản này trông giống như không gian 4 chiều thông thường từ quan điểm tô pô nhưng bị nhàu nát một cách không thể phục hồi được. Sự tồn tại của những không gian kỳ lạ này làm cho chiều 4 khác hẳn với tất cả các chiều không gian khác.

Câu hỏi về tính "lát cắt" là "sự thăm dò ở chiều thấp nhất" của những không gian 4 chiều kỳ lạ này, Greene nói.

Trong nhiều năm, các nhà toán học đã phát hiện ra một loạt nút có tính chất "lát cắt tô pô" nhưng không phải "lát cắt trơn". Tuy nhiên, trong số các nút có 12 điểm giao cắt trở xuống, dường như không có bất kỳ nút nào như vậy — ngoại trừ có thể là nút Conway. Các nhà toán học có thể xác định được tính chất lát cắt của tất cả các nút khác với 12 điểm giao cắt trở xuống, ngoại trừ nút Conway vẫn còn là bí ẩn.

Conway, người đã mất vì COVID-19 vào tháng 4/2020, nổi tiếng vì đã có những đóng góp lớn trong nhiều lĩnh vực khác nhau của toán học. Lần đầu tiên ông quan tâm đến các nút khi còn là một thiếu niên vào những năm 1950 và sau đó đã phát minh ra một cách đơn giản để liệt kê về cơ bản tất cả các nút thắt lên đến 11 điểm giao cắt (danh sách đầy đủ trước đó chỉ có 10 điểm giao cắt).

"Trong danh sách này có một nút thắt nổi bật. Tôi nghĩ, Conway nhận ra rằng có điều gì đó khá đặc biệt ở nó," Greene nói.

Nút Conway, như người ta đã biết, là một "lát cắt tô pô" — các nhà toán học đã nhận ra điều này dựa vào những khám phá mang tính cách mạng của những năm 1980. Nhưng họ không biết liệu nó có là "lát cắt trơn" hay không. Họ nghĩ rằng câu trả lời là không, bởi vì nó dường như thiếu một tính chất gọi là "ruy băng" thường đi kèm với tính chất "lát cắt trơn". Nhưng nó cũng có một đặc tính là nó dường như miễn dịch với mọi nỗ lực chứng minh rằng nó không phải "lát cắt trơn".

Cụ thể, nút Conway có một nút anh em với nó — được gọi là một đột biến của nó. Nếu bạn vẽ nút Conway trên giấy, cắt một phần nhất định của tờ giấy, lật ngược mảnh giấy và sau đó nối lại các đầu mút với nhau, bạn sẽ có một nút khác được gọi là nút Kinoshita–Terasaka.

![Nút Conway và nút Kinoshita–Terasaka](/public/pi/tap5-so05/figures/fig03-conway-vs-kt.svg)

Vấn đề là, nút mới này là "lát cắt trơn". Bởi vì nút Conway rất giống với nút mới này, nó có thể qua mặt được tất cả các công cụ (được gọi là *bất biến*) mà các nhà toán học sử dụng để phát hiện các nút không phải "lát cắt trơn". Greene nói: "Mỗi khi một bất biến mới xuất hiện, chúng tôi đều cố gắng kiểm tra nó với nút Conway. Với ví dụ cứng đầu này, có vẻ như, bất kể bạn nghĩ ra bất biến nào, nó cũng không cho bạn biết liệu nó có phải là 'lát cắt trơn' hay không."

Piccirillo nói rằng nút Conway "nằm ở giao của những điểm mù của những công cụ khác nhau."

Nhà toán học Mark Hughes ở Đại học Brigham Young, đã tạo ra một mạng nơ-ron sử dụng các bất biến của nút và các thông tin khác để đưa ra dự đoán về các tính chất chẳng hạn như "lát cắt". Đối với hầu hết các nút, mạng đưa ra dự đoán rõ ràng. Phỏng đoán về việc liệu nút Conway có phải "lát cắt trơn" hay không? Câu trả lời của nó là: năm mươi–năm mươi.

"Theo thời gian, nó nổi lên như một nút mà chúng tôi không thể giải quyết được," Livingston nói.

### Phép xoắn thông minh

Piccirillo thích trực giác hình ảnh mà lý thuyết nút thắt mang lại, nhưng cô không nghĩ mình chủ yếu là một nhà lý thuyết nút thắt. "Thực ra tôi quan tâm đến các hình dạng 3 và 4 chiều, nhưng nghiên cứu về những hình này có liên kết sâu sắc với lý thuyết nút, vì vậy tôi cũng làm một chút về nút," cô viết trong một email.

Khi mới bắt đầu học toán ở trường đại học, cô ấy không nổi bật như một "thần đồng toán học tiêu biểu", Elisenda Grigsby, một trong những giáo sư của Piccirillo tại Cao đẳng Boston, cho biết. Đúng hơn, chính sự sáng tạo của Piccirillo đã lọt vào mắt xanh của Grigsby. "Cô ấy rất tin tưởng vào quan điểm của mình và luôn luôn như vậy."

Piccirillo gặp câu hỏi về nút Conway vào thời điểm cô ấy đang nghĩ về một cách khác mà hai nút có thể liên hệ với nhau ngoài sự đột biến. Mỗi nút đều có một hình dạng 4 chiều tương ứng được gọi là *vết* của nó, được tạo ra bằng cách đặt nút đó lên biên của một quả bóng 4 chiều và khâu một loại nắp lên quả bóng dọc theo nó. Vết của nút "mã hóa nút đó theo một cách rất mạnh", Gordon nói.

Các nút khác nhau có thể có cùng một vết 4 chiều, được gọi là *anh em vết* của nhau, và các nhà toán học đã biết rằng những nút là anh em vết luôn có cùng tính "lát cắt" — hoặc cả hai đều là "lát cắt" hoặc đều không phải "lát cắt". Nhưng Piccirillo và Allison Miller, người hiện làm nghiên cứu sau tiến sĩ tại Đại học Rice, đã chỉ ra rằng bất biến được sử dụng để nghiên cứu về tính "lát cắt" của những nút là anh em vết với nhau không nhất thiết phải bằng nhau.

Điều đó đã gợi ý cho Piccirillo một chiến lược để chứng minh rằng nút Conway không phải là "lát cắt": Nếu cô ấy xây dựng được một nút, là anh em vết của nút Conway, mà có thể dùng một trong những bất biến để phát hiện tính "lát cắt" của nó dễ dàng hơn so với nút Conway.

Xây dựng các nút là anh em vết là một công việc khó khăn, nhưng Piccirillo là một chuyên gia. "Đó như một thương vụ mà tôi tham gia," cô nói. "Vì vậy, tôi đã về nhà và giải quyết nó."

Thông qua sự kết hợp của các phép xoắn thông minh, Piccirillo đã tạo ra một nút phức tạp là anh em vết với nút Conway. Đối với nút đó, một công cụ có tên là $$s$$-bất biến của Rasmussen cho thấy nó không phải là "lát cắt trơn" — vì vậy nút Conway cũng không thể là "lát cắt trơn".

Gordon nói: "Đó là một chứng minh tuyệt đẹp". Không có lý do gì để mong đợi rằng nút mà Piccirillo xây dựng sẽ được khuất phục bởi $$s$$-bất biến của Rasmussen, ông nói. "Nhưng nó hoạt động... thật tuyệt vời."

Chứng minh của Piccirillo "phù hợp với khuôn mẫu của những chứng minh ngắn gọn, bất ngờ của các kết quả khó mà các nhà nghiên cứu trong chuyên ngành có thể nhanh chóng tiếp thu, ngưỡng mộ và tìm cách tổng quát hóa — chưa kể đến việc tự hỏi làm thế nào mà phải mất quá nhiều thời gian mới tìm ra được", Greene viết trong một email.

Vết của nút là một công cụ cổ điển đã có từ nhiều thập kỷ trước, nhưng là một công cụ mà Piccirillo hiểu sâu sắc hơn bất kỳ ai khác. Công trình nghiên cứu của cô đã chỉ ra rằng vết của nút trước đó đã không được đánh giá đúng, Greene nói. "Cô ấy đã nhặt một số công cụ có thể dính một chút bụi trên đó," ông nói. "Những người khác hiện đang làm theo."
