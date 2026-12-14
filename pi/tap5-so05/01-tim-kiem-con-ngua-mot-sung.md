---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "tim-kiem-con-ngua-mot-sung"
section: "Toán học và Cuộc sống"
title: "Tìm kiếm con ngựa một sừng"
author: "F. Caron (Huệ Chi dịch)"
pages: "2–4"
lang: vi
permalink: /pi/tap5-so05/tim-kiem-con-ngua-mot-sung/
---

*Khi Bảo tàng Nghệ thuật Metropolitan ở New York muốn chụp một bức ảnh có độ phân giải rất cao của kiệt tác cuối thời Trung cổ này, thể hiện được chi tiết về sự đan xen của tất cả các sợi dệt của tấm thảm lớn này, họ đã vấp phải giới hạn của các công cụ phần mềm mà họ sở hữu. Hai nhà toán học liền được mời tới để giải cứu. Ban đầu, trông chừng như đây chỉ là một công việc trong vài ngày nhưng hóa ra lại trở thành một nhiệm vụ dài hơi kéo dài bốn tháng cùng với vô số phép tính, giải mã...*

Kể từ năm 1938, sau khi John D. Rockefeller tặng cho Bảo tàng Nghệ thuật Metropolitan thành phố New York loạt bảy tấm thảm *Cuộc đi săn con ngựa một sừng*[^1], được dệt vào khoảng năm 1500, công chúng có thể chiêm ngưỡng các tác phẩm này trong một phòng trưng bày tuyệt đẹp nằm trong bảo tàng The Cloisters, trực thuộc Bảo tàng Nghệ thuật Metropolitan, nằm ở phía Bắc của khu Manhattan[^2]. Năm 1998, trong quá trình cải tạo phòng trưng bày, người ta đã tháo những tấm thảm xuống và quyết định làm chúng bất tử bằng những bức ảnh có độ phân giải rất cao, sao cho có thể thể hiện lại tất cả các chi tiết về công việc của những nghệ nhân dệt thảm bậc thầy. Vì vậy, người ta trải các thảm trên sàn và lắp đặt một hệ thống đường ray trên trần nhà cho phép một chiếc máy ảnh có thể di chuyển chính xác trên đó và chụp lại các miền hình vuông có diện tích khoảng $$0{,}9\text{ m}^2$$, với mục đích là phục hồi từng tấm thảm bằng các kỹ thuật thông thường là "khâu" lại các tệp ảnh của các mảnh này.

Để đảm bảo có sự chồng lấn quan trọng giữa các mảnh, tấm thảm *Con ngựa một sừng bị nhốt*, có kích thước $$3{,}68\text{ m} \times 2{,}51\text{ m}$$, cần khoảng 30 tệp ảnh như trên.

Chỉ cho đến thời điểm tiến hành chế tạo tấm thảm kỹ thuật số đồ sộ này, người ta mới chợt nhận ra rằng số lượng điểm ảnh cần được xử lý cho mỗi tấm thảm vượt quá giới hạn của các công cụ phục hồi của các phần mềm xử lý ảnh hiện có. Và thế là các tệp ảnh đã lặng lẽ ngủ yên trong các đĩa CD trong suốt nhiều năm trời... cho đến khi những chàng hiệp sĩ dũng cảm đến đánh thức chúng, giống như trong những câu chuyện cổ tích đẹp đẽ...

### Công việc của anh em nhà toán học Chudnovsky

Hai anh em Gregory và David Chudnovsky là những nhà toán học người Mỹ gốc Ucraina, mà chủ đề nghiên cứu ưa thích là lý thuyết số và lý thuyết tính toán khoa học trợ giúp bằng máy tính. Ban đầu, với mục đích là để nghiên cứu các chữ số thập phân của số $$\pi$$, mà người ta dự đoán có những quy luật phân bố đều đặn cũng như có những mối liên hệ mật thiết nào đó với nhau, họ đã chế tạo một chiếc siêu máy tính của riêng mình từ những linh kiện được đặt hàng từ nhiều nơi khác nhau.

Vào năm 2003, khi người ta tìm đến họ để nhờ tạo dựng bức ảnh *Con ngựa một sừng bị nhốt*, họ nhanh chóng nhận lời vì tin rằng đó là một công việc chỉ kéo dài vài ngày. Việc "khâu" kỹ thuật số 30 mảnh lại với nhau thực chất không phải là một thử thách lớn đối với những thuật toán và chiếc siêu máy tính của họ, thế nhưng kết quả nhận được là một bức ảnh bị biến dạng, một tấm ảnh "kiểu Frankenstein" của chú ngựa một sừng. Người ta đoán rằng sự biến dạng đó đến từ khâu thao tác các tệp ảnh, hay là do các đường ray dẫn các máy ảnh bị lệch. Thế nhưng những giải thích kiểu đó đều bị các phân tích chuyên sâu hơn bác bỏ. Hai nhà toán học đành phải chấp nhận một thực tế: chú ngựa một sừng chuyển động. Ồ, không hẳn là do nó tự đi, hay nhờ những sức mạnh ma thuật nào đó, mà vì những lý do đời thường hơn nhiều. Thật vậy, khi tấm thảm được trải xuống sàn để chụp ảnh sau nhiều thế kỷ bị treo trên tường, các sợi dệt của tấm thảm dần dần nới lỏng. Điều này đã gây ra một chuyển động đủ để tạo ra một sự xê dịch có thể quan sát được giữa các bức ảnh liên tiếp chụp những phần khác nhau của tấm thảm. Bằng cách phân tích những xê dịch đó dựa vào $$15\,000$$ véctơ, họ đã bắt được chuyển động này, giống như một chuyển động mà người ta quan sát thấy trên bề mặt của một mặt hồ êm ả.

Thế là họ triển khai nhiệm vụ táo bạo là loại bỏ sự dịch chuyển của những mảnh ghép của bức tranh ghép bằng cách sử dụng những kỹ thuật xử lý ảnh dựa vào nhận dạng thống kê những quy luật kết hợp với đại số tuyến tính của những phép biến đổi véctơ. Các kỹ thuật này, còn được gọi là "warping", tìm cách phát hiện ra những quy tắc trong những vật giống nhau, nhưng không hoàn toàn trùng nhau. Chúng cũng được sử dụng trong lĩnh vực nhận dạng chữ viết hay giọng nói. Mỗi một điểm ảnh trong số 240 triệu điểm ảnh được liên kết với một tập hợp các phương trình liên hệ nó với những điểm ảnh xung quanh. Việc giải một hệ phương trình như vậy đòi hỏi hàng triệu phép tính cho mỗi điểm ảnh, sau đó kết quả tìm được lại có thể cần phải được điều chỉnh cho phù hợp hơn và thế là quá trình này lại cần tới một vòng tính toán mới. Vòng cuối đã cần tới 30 giờ tính toán của chiếc siêu máy tính và cuối cùng đem lại một hình ảnh hoàn hảo của chú ngựa một sừng bị nhốt...

Từ phòng nghiên cứu của họ tại Brooklyn, thuộc Viện Bách khoa của Đại học New York, hai anh em Chudnovsky tiếp tục theo đuổi những nghiên cứu về tính toán khoa học ở quy mô lớn mà họ có thể sử dụng, tùy thuộc vào nhu cầu đặt ra, để xác định những quy luật trong việc phân tích các trình tự gien trong di truyền sinh học, hoặc để tái tạo lại các kiệt tác hội họa đến từng chi tiết ba chiều của các nét cọ của các danh họa. Công việc của hai nhà nghiên cứu này là một minh họa tốt về phạm vi ứng dụng của toán học và sức mạnh của nó khi được liên kết khéo léo với khoa học máy tính, thông qua việc nghiên cứu và sử dụng các thuật toán. Trong khi cho rằng "hầu hết các máy tính ngày nay đều chỉ được sử dụng dưới công suất", hai nhà toán học này muốn nhắc lại rằng "toán học là ngôn ngữ" mà với nó ta có thể vừa suy nghĩ khoa học vừa có thể lập trình máy tính.

Chắc chắn đó không phải là phép thuật, nhưng có lẽ thậm chí còn tốt hơn rất nhiều.

Cho dù không gì có thể sánh được với một chuyến viếng thăm bảo tàng The Cloisters để chiêm ngưỡng những nét sống động và bừng sáng của tác phẩm độc nhất này, công việc toán học mà việc chụp ảnh nó với một độ phân giải rất cao đòi hỏi khiến chúng ta từ nay hình dung về nó như một vật thể động, gần như là sống động, với một sự phức tạp chỉ càng làm tăng sức mạnh mê hoặc của nó.

---

### Bạn có biết?

Hai anh em David và Gregory Chudnovsky nổi tiếng với thuật toán, về sau mang tên các ông, tính giá trị của số $$\pi$$, dựa vào công thức sau đây mà các ông phát hiện ra vào năm 1987:

$$\frac{1}{\pi} = 12 \sum_{k=0}^\infty \frac{(-1)^k (6k)! (5545140134k + 13591409)}{(3k)!(k!)^3 (640320)^{3k+3/2}}$$

Cho đến nay, thuật toán đó vẫn thường xuyên được sử dụng để thiết lập các kỷ lục thế giới về tính toán số $$\pi$$ như kỷ lục hiện nay (lập vào năm 2020): 50 nghìn tỷ chữ số đầu tiên của $$\pi$$.

---

[^1]: Theo tạp chí *Accromath*, 2014.
[^2]: Theo phỏng đoán được nhiều người chấp nhận nhất, các tấm thảm này được đặt làm để mừng đám cưới của nữ công tước Anne xứ Bretagne với vua Louis XII. John D. Rockefeller mua những tấm thảm này của dòng họ La Rochefoucauld người Pháp, những người đã sở hữu chúng trong nhiều thế kỷ, với giá một triệu đô la.
