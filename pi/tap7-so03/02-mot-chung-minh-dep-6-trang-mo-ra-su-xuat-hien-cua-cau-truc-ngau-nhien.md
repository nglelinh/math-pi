---
layout: pi_article
issue_slug: "tap7-so03"
volume: 7
issue: "3"
year: 2023
slug: "mot-chung-minh-dep-6-trang-mo-ra-su-xuat-hien-cua-cau-truc-ngau-nhien"
section: "Đường vào Toán học"
title: "Một chứng minh đẹp 6 trang mở ra sự xuất hiện của cấu trúc ngẫu nhiên"
author: "Jordana Cepelewicz (Người dịch: Ngô Trung Hiếu)"
pages: "10–15"
lang: vi
permalink: /pi/tap7-so03/mot-chung-minh-dep-6-trang-mo-ra-su-xuat-hien-cua-cau-truc-ngau-nhien/
---

*Hai nhà toán học trẻ đã khiến các đồng nghiệp kinh ngạc với một chứng minh hoàn chỉnh của giả thuyết Kahn–Kalai — một phát biểu bao quát về cách cấu trúc xuất hiện trong các tập hợp và đồ thị ngẫu nhiên.*

Khi các nhà toán học Jeff Kahn và Gil Kalai lần đầu tiên đưa ra giả thuyết "ngưỡng kỳ vọng" năm 2006, chính họ không tin vào nó. Phát biểu của họ — một khẳng định rộng về các đối tượng toán học gọi là các đồ thị ngẫu nhiên — trông có vẻ quá mạnh, quá bao quát, quá táo bạo để có thể là đúng. Tưởng chừng như đó là suy nghĩ mơ mộng hơn là một chiêm nghiệm về sự thật toán học. Ngay cả như thế, chưa ai có thể chỉ ra nó sai, và giả thuyết đã nhanh chóng trở thành một trong những bài toán mở quan trọng nhất trong lĩnh vực.

Giờ đây, hơn 15 năm sau, hai nhà toán học trẻ ở Đại học Stanford (Stanford University) đã làm điều mà Kahn và Kalai cho rằng không thể. Trong một tiền ấn phẩm ngắn đến ngạc nhiên đăng trên Internet mới chỉ một vài tuần trước, Jinyoung Park và Phạm Tuấn Huy đã đưa ra một chứng minh đầy đủ cho giả thuyết này.

*"Nó đơn giản và mới mẻ đến kinh ngạc,"* Kalai nói. *"Nó kỳ thú. Nó tuyệt vời."*

Kết quả trên tự động chứng tỏ hàng trăm các phát biểu riêng biệt khác, mà mỗi phát biểu này đều rất khó để chứng minh — và nó có cả những hệ quả sâu hơn cho hiểu biết của chúng ta về các đồ thị ngẫu nhiên và, tổng quát hơn, các tập hợp trong toán học.

*"Tôi gọi chứng minh của họ là ảo diệu,"* Jacob Fox — một nhà toán học tại Stanford, đồng thời là thầy hướng dẫn PhD của Tuấn Huy — nói. *"Đây sẽ là một phần chính của lĩnh vực trong tương lai."*

## Độ lớn bằng một đồ thị

Giả thuyết Kahn–Kalai rất rộng — nó được viết theo ngôn ngữ trừu tượng của các tập hợp và các phần tử của chúng — nhưng nó có thể được hiểu bằng cách xét một trường hợp đơn giản. Đầu tiên, tưởng tượng một đồ thị: một tập hợp các điểm, hoặc đỉnh, nối với nhau bởi các đường, hay cạnh. Để làm đồ thị trở nên ngẫu nhiên, lấy một đồng xu — không cần đều — đồng xu này lật ngửa với xác suất $$1\%$$, hay $$10\%$$, hay bất kỳ xác suất nào từ $$0\%$$ đến $$100\%$$ — và tung nó một lần với mỗi cặp đỉnh. Nếu đồng xu lật ngửa, nối cặp đỉnh ấy với một cạnh; nếu đồng xu lật sấp, không nối. Lặp lại quá trình này với mọi cặp đỉnh có thể.

Các nhà toán học muốn biết khi nào một đồ thị như thế có thể chứa một cấu trúc thú vị nào đó. Có thể nó chứa một tam giác. Hoặc có thể nó chứa một chu trình Hamilton, một chuỗi các cạnh khép kín đi qua mỗi đỉnh đúng một lần. Ta có thể nghĩ về bất kỳ thuộc tính nào, miễn là nó "tăng" — nghĩa là nếu ta bổ sung thêm các cạnh vào một đồ thị đã có thuộc tính đó thì ta sẽ không phá hỏng thuộc tính đó.

Nếu xác suất đồng xu lật ngửa là thấp, thì các cạnh sẽ hiếm, và các thuộc tính như các chu trình Hamilton có vẻ sẽ không xuất hiện. Nhưng nếu bạn làm tăng xác suất, một điều kỳ lạ sẽ xảy ra. Mỗi thuộc tính có một thứ gọi là *ngưỡng*: một xác suất mà khi đó cấu trúc hiện ra thường rất đột ngột. Cũng giống như những tinh thể nước đá tạo thành khi nhiệt độ hạ xuống dưới $$0$$ độ Celsius, sự xuất hiện đột nhiên của một thuộc tính cụ thể trở nên cực kỳ giống như nhiều cạnh được bổ sung vào đồ thị. Khi các cạnh được thêm vào một đồ thị ngẫu nhiên có $$N$$ đỉnh với xác suất nhỏ hơn $$\log(N)/N$$, ví dụ, đồ thị sẽ hầu như không chứa một chu trình Hamilton nào. Nhưng khi xác suất được điều chỉnh nhỉnh hơn $$\log(N)/N$$ chỉ một sợi tóc, một chu trình Hamilton trở nên cực kỳ có thể.

Các nhà toán học muốn xác định các ngưỡng này cho nhiều thuộc tính đáng quan tâm. *"Các ngưỡng có lẽ là điều cơ bản nhất bạn muốn hiểu,"* Fox nói. *"Tôi nhìn một đối tượng ngẫu nhiên; nó có thuộc tính mà tôi quan tâm không?"* Trong khi ngưỡng đã được tính cho các chu trình Hamilton và một vài cấu trúc riêng biệt khác, trong hầu hết các trường hợp, việc xác định một ngưỡng chính xác, hoặc ngay cả một ước lượng tốt cho ngưỡng, cũng là rất khó.

Vì thế các nhà toán học thường dựa trên một tính toán dễ hơn, nhằm đưa ra một giá trị nhỏ nhất có thể, hoặc một chặn dưới, cho ngưỡng này. *"Ngưỡng kỳ vọng"* này được tính chủ yếu bằng cách lấy một trung bình có trọng số. *"Cái hay về ngưỡng kỳ vọng này là nó rất dễ tính,"* David Conlon — một nhà toán học tại Viện Công nghệ California (California Institute of Technology) — nói. *"Nói nôm na, bạn có thể tính ngưỡng kỳ vọng này chỉ trong hai dòng cho hầu như bất kỳ thứ gì."*

Nhưng các trung bình có thể đánh lừa. Ví dụ, với các chu trình Hamilton, ngưỡng kỳ vọng là $$1/N$$, thấp hơn giá trị thực $$\log(N)/N$$ bởi một thừa số $$\log(N)$$.

Năm 2006, Kahn và Kalai cho rằng đây có thể là tình huống xấu nhất. Giả thuyết mang tên của họ phát biểu rằng khoảng cách giữa ngưỡng kỳ vọng và ngưỡng thực tế không bao giờ lớn hơn một thừa số lô-ga-rít. Giả thuyết này, theo Conlon, *"về bản chất lấy câu hỏi trọng tâm về các đồ thị ngẫu nhiên và đưa ra một câu trả lời tổng quát cho nó."*

Nhưng đó chỉ là một trường hợp đơn giản. Giả thuyết liên quan với nhiều đồ thị ngẫu nhiên hơn. Nếu đúng, nó cũng đúng cho các dãy số ngẫu nhiên, cho các tổng quát hóa của các đồ thị gọi là các siêu đồ thị và ngay cả những kiểu hệ thống rộng hơn. Đó là vì Kahn và Kalai viết phát biểu của họ dưới dạng các tập hợp trừu tượng. Các đồ thị ngẫu nhiên đóng vai trò một trường hợp riêng biệt — một đồ thị ngẫu nhiên có thể xem như một tập con ngẫu nhiên của tập hợp tất cả các cạnh — nhưng có nhiều đối tượng khác cũng nằm trong phạm vi của giả thuyết.

*"Thật lạ lùng, khi bạn đang làm việc với các đồ thị, chứng minh nó trong ngữ cảnh đó là rất khó,"* Conlon nói. *"Nhưng một cách nào đó, nhảy sang ngữ cảnh trừu tượng này làm lộ ra cái rốn của nó."*

Chính mức tổng quát này khiến phát biểu dường như không thể tin được. *"Đó là một giả thuyết rất dũng cảm,"* Shachar Lovett — một nhà khoa học máy tính ở Đại học California, San Diego — nói. Vì một lẽ, nó sẽ ngay lập tức đơn giản hóa một nỗ lực to lớn trong tổ hợp — cố gắng tính các ngưỡng cho các thuộc tính khác nhau. *"Các câu hỏi dường như cần những chứng minh rất dài và phức tạp đột ngột biến mất ngay,"* Alan Frieze — một nhà toán học tại Đại học Carnegie Mellon — nói. *"Nó sẽ dẫn đến các chứng minh tầm thường của những bài toán có vẻ không liên quan có tầm cỡ đồ sộ."*

Việc nhiều bài toán có vẻ không liên quan có thể được giải quyết bằng một giả thuyết rộng như thế có vẻ như quá mức đối với nhiều nhà toán học. *"Nói thật, nó có vẻ hoàn toàn điên rồ,"* Conlon nói. Sau khi tạo ra giả thuyết này, Kahn và Kalai đã không cố gắng chứng minh nó. Họ đã nghiên cứu nhằm tìm ra phản ví dụ. *"Có rất nhiều ngữ cảnh để khám phá, họ nghĩ rằng thế nào họ cũng gặp được một cái [phản ví dụ]."*

*"Nhưng câu chuyện tiến triển theo một cách rất khác so với họ mong đợi,"* Kalai nói.

## Con đường hoa hướng dương

Các phương pháp mà sau này sẽ dẫn đến một chứng minh mới cho giả thuyết Kahn–Kalai bắt đầu từ một hướng nghiên cứu khác tưởng chừng chẳng liên quan. Theo nhiều cách, câu chuyện bắt đầu với giả thuyết hoa hướng dương, một câu hỏi đưa ra bởi các nhà toán học Paul Erdős và Richard Rado năm 1960. Giả thuyết hoa hướng dương xem xét liệu các bộ tập hợp (collections of sets) lớn bất kỳ có chứa một cấu trúc đối xứng được xây dựng theo cách giống hoa hướng dương hay không.

Năm 2019, Lovett là thành viên của một nhóm bốn nhà khoa học đã công bố một lời giải đột phá cho giả thuyết hoa hướng dương. Tại thời điểm đó, kết quả của họ tưởng chừng hoàn toàn tách biệt với giả thuyết Kahn–Kalai. *"Tôi không chắc là có ai trong nhóm của chúng tôi biết về bất kỳ kết nối nào với giả thuyết của Kahn và Kalai,"* ông nói. Nhưng Kahn, Park (lúc đó là nghiên cứu sinh của Kahn) và đồng nghiệp đã liên kết hai lĩnh vực lại với nhau. Họ đã dùng những kỹ thuật từ bài báo hoa hướng dương để chứng minh một phiên bản lỏng hơn của giả thuyết Kahn–Kalai một vài tháng sau đó. (Chứng minh của họ đã được công bố trên tạp chí *Annals of Mathematics* năm 2021.) Giả thuyết yếu hơn này phát biểu bởi nhà toán học Pháp Michel Talagrand, thay ngưỡng kỳ vọng Kahn–Kalai bởi một ngưỡng kỳ vọng "phân số" — về bản chất là một cách khác để lấy trung bình có trọng số.

Nhóm của Kahn và Park nhận thấy rằng họ có thể trích xuất các kỹ thuật từ kết quả hoa hướng dương năm 2019, tinh chỉnh chúng, và áp dụng vào giả thuyết Talagrand. Các nhà toán học dùng một cách tiếp cận vòng lặp cho bài toán. Mục tiêu của họ là chứng tỏ rằng nếu họ chọn một tập hợp ngẫu nhiên — ví dụ một đồ thị ngẫu nhiên — nó có thể chứa một cấu trúc ví dụ như một chu trình Hamilton. Nhưng thay vì chọn toàn bộ một tập hợp ngẫu nhiên ngay một lúc, họ chọn nó theo từng phần.

Để làm điều này, nhóm nghiên cứu sử dụng một khái niệm về ngẫu nhiên gọi là *trải* (spread). Nếu các chu trình Hamilton "trải ra" một cách đồng đều giữa các tập con các cạnh của đồ thị — *"một cách nào đó, bộ các tập hợp trải ra đẹp trong không gian,"* Tuấn Huy nói, *"nó không quá co cụm hoặc tập trung trên bất kỳ phần nào"* — thì quá trình lấy ngẫu nhiên theo từng phần sẽ tạo được thành công ít nhất một chu trình Hamilton.

Cách tiếp cận này là khả thi nhờ một tương đương quan trọng: sự trải có thể được định lượng theo một cách liên quan trực tiếp tới ngưỡng kỳ vọng phân số. Thú vị làm sao, chứng minh tiền đề yếu hơn này đủ để giải quyết một loạt các bài toán liên quan tới ngưỡng. *"Mỗi hệ quả của giả thuyết đầy đủ mà chúng ta biết cũng là một hệ quả của giả thuyết yếu hơn,"* Kahn nói. Trong khi các nhà toán học khác cố gắng chứng minh sự tương đương giữa hai ngưỡng kỳ vọng, Park và Tuấn Huy tìm ra một cách tiếp cận hoàn toàn mới.

*"Jinyoung và Tuấn Huy tìm thấy một lập luận trực tiếp đến kinh ngạc, ngắn đến kinh ngạc, xuyên qua tất cả những thứ đó,"* Conlon nói. *"Thật là phi thường. Tôi không hề trông đợi điều này."*

Kahn đồng ý: *"Đây là một trong những điều rất đẹp trong toán học. Những thứ mà mọi người nghĩ rằng vô vọng thực ra không chỉ không vô vọng, mà còn chẳng khó nữa."*

## Một tiếp cận bất ngờ

Thoạt tiên, cả Park và Tuấn Huy đều không có ý định tấn công giả thuyết ban đầu. Thay vào đó, họ đang làm việc với một giả thuyết khác đưa ra bởi Talagrand khi họ bị đánh thức *"bởi một phép màu"*, Tuấn Huy nói. Họ nhận ra rằng những ý tưởng mà họ đang có mạnh hơn vẻ bề ngoài và có thể đủ mạnh để đưa thẳng tới một chứng minh cho bài toán Kahn–Kalai.

*"Trong suốt một đêm không ngủ vào tháng Ba, họ đã tìm ra cách chứng minh."*

Không giống như ngưỡng kỳ vọng phân số, ngưỡng kỳ vọng kiểu cũ không liên quan tới trải. Thay vào đó, họ nghĩ về bài toán theo ngôn ngữ của một đối tượng toán học gọi là *một phủ* (cover). Một phủ là một bộ các tập hợp, mà mỗi đối tượng với một thuộc tính nào đó chứa ít nhất một trong các tập hợp này. Ví dụ, một phủ của mọi chu trình Hamilton là bộ tất cả các cạnh. Mọi chu trình Hamilton sẽ chứa một trong các cạnh này.

Park và Tuấn Huy viết lại giả thuyết Kahn–Kalai theo ngôn ngữ phủ: nếu một tập hợp ngẫu nhiên ít khả năng chứa cấu trúc được quan tâm, phải tồn tại một phủ nhỏ cho mọi cấu trúc như vậy. Phần chính trong chứng minh của họ dành cho việc xây dựng phủ nhỏ này, bằng cách sử dụng quá trình lấy mẫu theo từng phần kết hợp với một lập luận đếm rất thông minh. Một tuần sau đêm không ngủ, họ đăng một bài báo chỉ dài 6 trang lên mạng.

*"Họ dùng ý tưởng cơ bản mà chúng tôi đã phát triển và thêm một bước chuyển vào nó,"* Lovett nói. *"Và với bước chuyển mới này, mọi thứ một cách nào đó trở nên dễ hơn rất nhiều."*

Chứng minh của Park và Tuấn Huy không chỉ tự động dẫn đến một loạt các giả thuyết liên quan, mà còn mở ra một kỹ thuật chứng minh mạnh mẽ cho nhiều bài toán mở khác. *"Hiện tại, chúng tôi nghĩ rằng với kỹ thuật hiệu quả mà chúng tôi có, hy vọng chúng tôi có thể xác định các ngưỡng này một cách chính xác hơn nhiều,"* Tuấn Huy nói.

> **Phạm Tuấn Huy nhận Học bổng Nghiên cứu Clay 2023**
>
> Viện Toán học Clay (Clay Mathematics Institute) thông báo rằng Phạm Tuấn Huy đã được trao tặng Học bổng Nghiên cứu Clay (Clay Research Fellowship) năm 2023. Phạm Tuấn Huy nhận bằng tiến sĩ từ Đại học Stanford năm 2023, dưới sự hướng dẫn của Jacob Fox, và được bổ nhiệm làm Nghiên cứu viên Clay trong 5 năm bắt đầu từ 01/07/2023.

*Nguồn: Quanta Magazine — [https://www.quantamagazine.org/a-6-page-proof-reveals-when-structure-emerges-in-random-sets-20220421/](https://www.quantamagazine.org/a-6-page-proof-reveals-when-structure-emerges-in-random-sets-20220421/)*
