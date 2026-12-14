---
layout: pi_article
issue_slug: "tap3-so12"
volume: 3
issue: 12
year: 2019
slug: "dan-phao-va-to-ong"
section: "Đường vào Toán học"
title: "Đạn pháo và Tổ ong"
author: "Thomas Hales (Người dịch: Nguyễn Xuân Thọ)"
pages: "41-54"
lang: vi
permalink: /pi/tap3-so12/dan-phao-va-to-ong/
---

*LTS. Giả thuyết Kepler, được đặt theo tên nhà toán học và thiên văn học người Đức Johannes Kepler, là một khẳng định nói về cách xếp tối ưu các hình cầu giống nhau trong không gian ba chiều. Tuy nhiên, phải sau gần 400 năm kể từ khi phát biểu, chứng minh đầu tiên được coi là chính xác mới được tìm ra bởi nhà toán học Mỹ, T. Hales. Tạp chí Pi giới thiệu với bạn đọc bài viết của ông về lịch sử và chứng minh của nó.*

Khi giới thiệu danh sách nổi tiếng gồm 23 bài toán của mình, Hilbert có nói tiêu chí để kiểm tra xem một bài toán hoàn hảo hay không là nội dung của nó có thể được giải thích cho một người bất kỳ trên phố không. Sau một thế kỷ, không phải bài toán Hilbert nào cũng được kiểm tra dựa trên tiêu chí này. Đã ai nói chuyện với một người tiếp thị qua mạng về giả thuyết Riemann hoặc trao đổi với một bác sỹ gia đình về luật thuận nghịch tổng quát? Một lần, vào năm 1999, một nhà báo từ Plymouth, New Zealand, đã làm một kiểm tra với bài toán Hilbert số 18. Một phần của bài toán có thể được hiểu như sau: có thể xếp các quả cam tốt hơn cách xếp chúng thành hình kim tự tháp không? (Hình 1).

Trong cách xếp kim tự tháp, các quả cam chỉ chiếm $$74\%$$ tổng thể tích. Liệu có một cách xếp khác tốt hơn không?

![Hình 1: Một cách xếp tối ưu các quả cầu bằng nhau: cách xếp lập phương](/public/pi/tap3-so12/figures/kepler-hinh-1-kim-tu-thap.svg)

*Hình 1: Một cách xếp tối ưu các quả cầu bằng nhau: cách xếp lập phương.*

Những người bán hoa quả ở Plymouth không bị ấn tượng bởi điều này. "Cha tôi đã dạy tôi cách xếp các quả cam khi tôi khoảng 4 tuổi", một người bán hàng tên Allen nói. Khi biết các nhà toán học đã giải quyết bài toán này sau 400 năm, người ta thử hỏi Allen xem đối với anh, để tìm ra cách xếp tốt nhất thì anh gặp khó khăn gì không. "Anh chỉ cần xếp quả này lên trên quả kia", anh ấy nói. "Nó chỉ mất khoảng 2 giây".

Không lâu sau khi tôi thông báo lời giải của bài toán, tôi nhận được một số cuộc gọi từ chợ nông trại vùng Ann Arbor. "Chúng tôi cần anh xuống đây ngay. Chúng tôi có thể xếp các quả cam, nhưng chúng tôi gặp khó khăn với các quả atisô".

Với tôi, một người nghiên cứu hình học rời rạc, có một câu hỏi nghiêm túc ẩn sau sự trêu đùa đó. Tại sao lại có một khoảng cách lớn như vậy giữa trực giác và chứng minh toán học? Hình học cười nhạo và thách thức chúng ta. Ví dụ, việc xếp các lon bia thì sao? Có ai nghi ngờ về việc xếp chúng thành các hàng song song từ dưới lên trên là cách xếp tốt nhất? Có thể xếp chúng không theo thứ tự mà tốn ít không gian hơn không? Ta nói chắc chắn là không, nhưng chứng minh điều đó lại vượt khỏi chúng ta. Hình nào gồm 3, 4, hoặc 5 bong bóng xà phòng có thể tích bằng nhau có tổng diện tích bề mặt nhỏ nhất? Chúng ta thổi các bong bóng và tìm ngay ra câu trả lời nhưng không thể chứng minh nó. Còn câu hỏi về các tổ ong thì sao? Thiết kế ba chiều của các tổ ong đang được loài ong sử dụng không phải là hiệu quả nhất. Vậy thiết kế hiệu quả nhất là gì?

Bài báo này nói về một số định lý gần đây mà lẽ ra chúng đã có thể được chứng minh từ vài thế kỷ trước nếu các công cụ thời đó sánh kịp với trực giác của chúng ta. Bài báo này miêu tả chứng minh cách tốt nhất để xếp các quả cam. Nhưng trước tiên, ta sẽ nói về một số thuật ngữ. Một cách *xếp hình cầu* luôn ám chỉ việc xếp các quả cầu đặc. (Chính xác hơn, chủ đề về xếp hình cầu lẽ ra nên được gọi hơn là xếp bóng). *Mật độ* là tỉ lệ của miền không gian lấp bởi các quả cầu đặc. Nếu miền này bị chặn, mật độ là tỉ lệ giữa tổng thể tích các hình cầu và thể tích của miền. Nếu có hình cầu vượt quá biên của miền, ta chỉ tính tổng thể tích của các phần hình cầu nằm bên trong miền. Nếu miền không bị chặn, trước tiên ta tính mật độ phần chung của miền với một quả cầu bán kính $$R$$ trước; sau đó mật độ của miền được định nghĩa như là giới hạn trên của mật độ đã nêu khi cho $$R$$ tiến tới vô cùng.

## Harriot và Kepler

Cách xếp các trái cam theo hình kim tự tháp được các nhà hóa học biết đến với tên gọi cách *xếp lập phương*. Nó cũng có tên gọi khác, cách xếp các quả đạn pháo, vì chúng hay được xếp như vậy trong các bảo tàng chiến tranh. Ví dụ cổ nhất mà tôi từng thấy là một kim tự tháp bằng đạn pháo từ thế kỷ 16 được đặt trước Bảo tàng Thành phố Munich. Công thức về số các quả đạn pháo trong mỗi kim tự tháp đã được biết từ rất lâu. Vào thế kỷ 16, Walter Raleigh đã giao cho trợ lý toán học của ông, Thomas Harriot, nhiệm vụ tìm công thức như vậy. Và Harriot đã giải bài toán này không mấy khó khăn.

Harriot dần trở thành một nhà khoa học nổi tiếng, và các quả cầu trở thành một chủ đề yêu thích của ông. Với ông, các nguyên tử cũng giống như các quả cầu. Và hiểu được chúng xếp với nhau như thế nào sẽ hiểu được tự nhiên. Các con số cũng từng được mô tả qua các quả cầu. Theo truyền thống của Pythagore, các số tam giác là số các quả cầu giống nhau được sắp xếp giống như một tam giác. Harriot cũng đã vẽ tam giác Pascal, nhưng với một cách xếp cầu và các quả cầu thay thế mỗi số.

Vào năm 1606, Kepler phàn nàn rằng cuốn sách mới của ông về quang học dựa hoàn toàn vào thần học. Ông tìm sự giúp đỡ từ Harriot, người đã thực hiện các thí nghiệm quang học trong nhiều năm. Trên thực tế, kiến thức về quang học của Harriot đã sâu sắc đến mức ông đã khám phá ra định luật Snell (định luật khúc xạ) – 20 năm trước cả Snell và 40 năm trước cả Descartes. Harriot cung cấp cho Kepler các số liệu quý giá về quang học, nhưng ông cũng cố gắng thuyết phục Kepler rằng những bí ẩn sâu hơn về quang học có thể được làm sáng tỏ bằng lý thuyết nguyên tử. Không giống như Kepler, Harriot là một nhà nguyên tử say mê, ông tin rằng các bí mật của vũ trụ sẽ được tiết lộ bằng cách nghiên cứu các mô hình và các cách xếp các nguyên tử nhỏ bé hình cầu. Kepler nghi ngờ về điều này. Thiên nhiên tạo ra các khoảng trống, và giữa các nguyên tử là những khoảng không.

Harriot vẫn kiên định về điều này. Và rồi Kepler đã bị thuyết phục. Năm 1661, Kepler viết cuốn sách nhỏ "Bông hoa tuyết 6 góc", công trình đã gây ảnh hưởng đến hướng phát triển của ngành tinh thể học trong suốt 2 thế kỷ tiếp theo. Bài luận nhỏ này là "bước đầu tiên hướng tới lý thuyết toán học về nguồn gốc của các dạng vô cơ và hữu cơ".[^4] Trong một thảo luận về xếp hình cầu, ông đã xây dựng cách xếp lập phương. Ông khẳng định rằng cách xếp này là "chặt nhất và không cách xếp nào khác có thể nhét nhiều viên bi hơn vào cùng một hộp chứa như vậy". Khẳng định này về sau được biết tới dưới tên gọi *Giả thuyết Kepler*. Nó được phát biểu nhưng không có chứng minh trong suốt gần 400 năm. Tới tháng 8 năm 1998, tôi tìm ra một chứng minh với sự giúp đỡ của nghiên cứu sinh Samuel P. Ferguson.

**Định lý (Giả thuyết Kepler).** *Không thể xếp các hình cầu có cùng bán kính trong không gian ba chiều với mật độ lớn hơn cách xếp lập phương.*

Cách xếp lập phương được xây dựng bằng cách xếp từng lớp các quả cầu lên nhau. Trong mỗi lớp, các quả cầu được xếp thành một mô hình lưới tam giác đều. Nhưng cũng có cách xếp khác có cùng mật độ ($$\frac{\pi}{\sqrt{18}} \approx 0{,}74$$) với cách xếp lập phương. Cách xếp khác nổi tiếng nhất là cách xếp lục giác. Mỗi lớp cầu trong cách xếp lục giác giống như lớp cầu trong cách xếp lập phương, nhưng chúng được bố trí theo cách khác (Hình 2) để tạo ra một cách xếp tổng thể khác với cùng mật độ. Tuy không có một danh sách đơn giản để liệt kê được tất cả các cách xếp có mật độ $$\frac{\pi}{\sqrt{18}}$$ nhưng có nhiều cách xếp khác cũng có mật độ $$\frac{\pi}{\sqrt{18}}$$. Mật độ của một cách xếp được định nghĩa thông qua việc lấy giới hạn, do đó việc loại bỏ một, hai, hoặc một trăm quả cầu không hề ảnh hưởng đến việc lấy giới hạn, và vì thế đến mật độ. Thậm chí, loại bỏ hẳn một lớp vô hạn các quả cầu cũng vậy.

![Hình 2: Hai cách tối ưu để xếp các lớp cầu lên nhau](/public/pi/tap3-so12/figures/kepler-hinh-2-xep-lop-cau.svg)

*Hình 2: Có hai cách tối ưu để xếp các lớp cầu lên nhau. Nhiều cách xếp tối ưu được xây dựng bằng việc thay đổi cách xếp các lớp cầu.*

Bài báo này phác thảo lời giải của Giả thuyết Kepler theo cách sơ cấp nhất có thể. Lời giải của Giả thuyết Kepler khá dài (282 trang), và mỗi khía cạnh của nó thậm chí còn dựa trên những tính toán máy tính dài hơn.

## Gauss (1777 – 1855)

Gauss là người đầu tiên chứng minh một số kết quả về Giả thuyết Kepler. Ông chỉ ra rằng nếu tâm các hình cầu tạo thành các nút của một lưới thì ta không thể làm tốt hơn cách xếp lập phương. Kết quả sơ cấp này không thực sự xứng với tên tuổi của ông. Chứng minh của nó chỉ mất vài dòng và không yêu cầu bất cứ tính toán nào. Trong trường hợp cách xếp là tốt nhất, hai quả cầu sẽ tiếp xúc nhau. Khi hai quả cầu tiếp xúc nhau, ràng buộc của lưới sẽ buộc các quả cầu xếp thành các chuỗi song song, giống như một hàng dày đặc các xiên nướng. Trong cách xếp tốt nhất, hai chuỗi cầu song song sẽ tiếp xúc. Ràng buộc của lưới sẽ khiến các quả cầu được bố trí thành các lớp giống hệt và song song với nhau. Tâm của bốn quả cầu trong một lớp sẽ tạo thành một hình bình hành (Hình 3). Các lớp phải được xếp gần nhau hết mức có thể. Quả cầu $$D$$ ở lớp trên sẽ được xếp vào khe hở giữa 3 quả cầu $$A, B, C$$ ở lớp dưới và tiếp xúc với chúng. Tam giác $$ABD$$ được tạo bởi các tâm cầu là một tam giác đều.

![Hình 3: Bốn quả cầu A, B, C, A' tạo thành hình bình hành](/public/pi/tap3-so12/figures/kepler-hinh-3-luoi-hinh-binh-hanh.svg)

*Hình 3: Trong cách xếp lưới tối ưu, một quả cầu ở lớp trên sẽ tiếp xúc với 3 quả cầu $$A$$ (hoặc $$A'$$), $$B$$, và $$C$$ ở lớp dưới.*

Bây giờ ta sẽ thay đổi cách nhìn. Ta nhìn tất cả các quả cầu được xếp theo các mặt phẳng song song với $$ABD$$. Trên mỗi lớp, tâm của các quả cầu lặp lại cấu trúc tam giác đều $$ABD$$. Các quả cầu ở lớp trên nằm trên khe hở giữa ba quả cầu ở dưới nó. Mạng lưới mà cách xếp này miêu tả tạo thành cách xếp lập phương.

## Thue (1863 – 1922)

Phiên bản hai chiều của giả thuyết Kepler miêu tả cách xếp các hình tròn đơn vị trên mặt phẳng với mật độ lớn nhất. Nếu ta lấy mỗi hình tròn đơn vị nội tiếp trong một hình lục giác đều trong cách phủ mặt phẳng bởi các lục giác đều bằng nhau thì mật độ của cách xếp này là $$\frac{\pi}{\sqrt{12}} \approx 0{,}9069$$. Định lý Thue, được công bố năm 1890, chỉ ra đây là mật độ lớn nhất có thể. Có một sự nhầm lẫn rằng cách chứng minh định lý Thue là không sơ cấp. Chứng minh được đưa ra ở đây dựa trên ý tưởng của Roger và không sử dụng giải tích. Cách trình bày lý tưởng của chứng minh này có lẽ là một trình bày triển khai tương tác trên màn hình máy tính mà không cần sử dụng ngôn từ. Nhưng tôi chưa bao giờ tìm được thời gian để viết một chương trình máy tính như vậy, và do đó tôi phải dùng ngôn từ ở đây.

Xét một cách xếp bất kỳ các hình tròn bán kính 1 không chồng nhau trên mặt phẳng. Ta sẽ phân chia mặt phẳng thành một số miền và chỉ ra mỗi miền có mật độ không vượt quá $$\frac{\pi}{\sqrt{12}}$$. Quanh mỗi hình tròn bán kính 1, vẽ một hình tròn đồng tâm lớn hơn với bán kính $$\frac{2}{\sqrt{3}}$$. Mỗi khi hai đường tròn lớn như vậy cắt nhau, kẻ đoạn thẳng nối hai giao điểm và vẽ hai tam giác cân bằng nhau có đáy là đoạn thẳng vừa nối và có đỉnh là tâm hai đường tròn đó. Không có điểm nào nằm ở miền trong của cả ba đường tròn lớn. Thật vậy, trong trường hợp xấu nhất, ba đường tròn lớn cắt nhau tại một điểm là tâm của một tam giác đều có cạnh bằng 2.[^5]

Điều đó cho ta một phân hoạch của mặt phẳng: các miền nằm ngoài tất cả các đường tròn lớn, các tam giác cân, và phần mặt phẳng nằm ngoài các tam giác cân nhưng nằm trong các đường tròn lớn. Những miền mặt phẳng nằm ngoài các hình tròn lớn có mật độ bằng 0, do đó hiển nhiên nhỏ hơn $$\frac{\pi}{\sqrt{12}}$$. Mật độ của miền trong hình tròn lớn bằng $$3/4$$, chính là bình phương của tỉ số $$(1 : 2/\sqrt{3})$$ giữa bán kính hình tròn đơn vị và bán kính hình tròn lớn, và số này nhỏ hơn $$\frac{\pi}{\sqrt{12}}$$. Bất đẳng thức này có thể được chứng minh một cách hình học bằng cách vẽ một hình lục giác đều ngoại tiếp hình tròn nhỏ và nội tiếp hình tròn lớn. Hình lục giác có mật độ $$\frac{\pi}{\sqrt{12}}$$ và lớn hơn mật độ của hình tròn lớn.

![Hình 4: Phép biến đổi tuyến tính](/public/pi/tap3-so12/figures/kepler-hinh-4-bien-doi-tuyen-tinh.svg)

*Hình 4: Hình nhận được bên phải, qua phép biến đổi tuyến tính, chiếm một phần nhỏ hơn trong tam giác đều so với phần bên trong hình bên trong đĩa đơn vị.*

Để tính mật độ của hình tam giác cân, ta dùng một biến đổi tuyến tính (bảo toàn tỉ lệ diện tích và do đó bảo toàn mật độ) biến tam giác cân thành một tam giác đều với cạnh bằng $$2/\sqrt{3}$$. Phép biến đổi tuyến tính mà ta nói tới ở đây co dãn dọc theo hai trục vuông góc là cạnh đáy và đường cao của tam giác cân và cố định đỉnh $$v$$ đối diện với cạnh đáy của tam giác cân. Hình tròn đơn vị được biến thành hình elíp. Phép biến đổi tuyến tính bảo toàn độ dài hai cạnh bên của tam giác cân. Do đó hình elíp cắt các cạnh này tại các điểm có khoảng cách bằng 1 tới đỉnh $$v$$. Điều này xác định bốn điểm là các giao điểm của hai hình conic là elíp và đường tròn đơn vị có tâm tại $$v$$ (Hình 4). Từ bốn điểm này, ta suy ra giao của hình elíp với miền trong của tam giác đều nằm trong một đĩa tròn bán kính 1 có tâm tại $$v$$. Nói riêng, mật độ của tam giác đều được tăng lên bằng cách thay hình elíp bởi một hình tròn bán kính 1. Các tam giác đều khớp với nhau thành một hình lục giác đều nằm trong một đĩa bán kính 1. Mật độ của hình lục giác này bằng $$\frac{\pi}{\sqrt{12}}$$, do đó mật độ của các tam giác cũng vậy. Điều này hoàn tất chứng minh của định lý Thue.

## Ba chiều

Chúng ta quay lại với không gian ba chiều để tiếp tục thảo luận về chứng minh của Giả thuyết Kepler. Để tránh những chi tiết khó chịu gây ra bởi những hiệu ứng biên xuất hiện trong các cách xếp hữu hạn, chúng ta chỉ nghiên cứu các cách sắp xếp cho toàn bộ không gian Euclid. Mỗi cách xếp hình cầu được xác định bởi một tập vô hạn đếm được các tham số là tọa độ các tâm cầu. Người ta đã chỉ ra vào năm 1950 rằng giả thuyết Kepler có thể được chứng minh bằng cách xét đồng thời một số hữu hạn các hình cầu. Với ý tưởng trong tâm trí, ta thảo luận một nhóm hữu hạn các hình cầu.

## Voronoi (1868 – 1908)

Mỗi quả cầu trong một cách xếp cần phải được tô bởi một màu từ một tập hữu hạn các màu. Ta cần đến các màu này trong một số xây dựng để giải quyết vấn đề suy biến, để làm trơn một số hàm trơn từng đoạn, và giữ tính chất com–pắc cho các miền. Các màu này sẽ giúp ta tránh đơn giản hóa quá mức việc trình bày. Nhưng đi vào chi tiết việc tô màu sẽ che lấp những ý chính trong chứng minh Giả thuyết Kepler. Vì thế, bây giờ ta giả sử các quả cầu được tô màu, mà bạn đọc có thể coi các quả cầu được tô màu đen nếu muốn.

Xét $$t$$ là một số thực lớn hơn 1. Chúng ta định nghĩa một cụm các quả cầu là một tập hợp các quả cầu (được tô màu) không giao nhau xung quanh một quả cầu cố định nằm ở gốc tọa độ, sao cho khoảng cách từ tâm các quả cầu đến gốc tọa độ không vượt quá $$2t$$. Một cụm gồm $$n$$ quả cầu được xác định bởi $$3n$$ tọa độ của các tâm cầu. Các tọa độ này cho ta một tô pô trên tập $$C = C(t)$$ gồm tất cả các cụm cầu, khiến nó trở thành một tập com–pắc. Hai cụm với số quả cầu khác nhau hoặc được tô màu khác nhau nằm trong các thành phần liên thông khác nhau của $$C$$.

*Hình 5: Cách xếp lập phương được xây dựng bằng cách nhét mỗi hình cầu vào trong khối 12 mặt hình thoi.*

Quả cầu ở tâm các cụm được chứa trong một *ngăn Voronoi cắt cụt*. Theo định nghĩa, ngăn Voronoi là tập hợp tất cả các điểm có khoảng cách tới gốc tọa độ nhỏ hơn khoảng cách tới tâm của bất kỳ quả cầu nào (khác quả cầu ở tâm) của cụm. Ngăn Voronoi cắt cụt $$V_t(p)$$ là giao của ngăn Voronoi với một quả cầu bán kính $$t$$ đặt ở gốc tọa độ. Chúng ta đã bắt gặp các ngăn Voronoi trong chứng minh định lý Thue mà không gọi tên của chúng. Những hình lục giác đều trong chứng minh định lý Thue là các ngăn Voronoi của cách xếp tối ưu. Và các hình đĩa lớn, được cắt để tạo thành các tam giác cân, là các ngăn Voronoi cắt cụt ($$t = 2/\sqrt{3}$$). Việc cắt cụt chỉ đơn thuần là một cách thuận tiện để giúp việc ước lượng thể tích của các ngăn Voronoi dễ dàng hơn.

Các ngăn Voronoi cắt cụt cho ta một chặn của mật độ các cách xếp cầu. Ta đặt mỗi quả cầu của một cách sắp xếp trong ngăn Voronoi cắt cụt của nó. Các ngăn Voronoi không giao nhau, một điểm đồng thời nằm trong hai ngăn Voronoi đóng thì có cùng khoảng cách đến tâm của hai quả cầu, do đó nằm trên biên của cả hai ngăn. Các phần không gian nằm ngoài các ngăn Voronoi không có điểm chung với bất kỳ quả cầu nào và có mật độ bằng 0. Mật độ của cách xếp cầu không vượt quá mật độ của ngăn Voronoi cắt cụt đặc nhất. Tức là, tỉ số lớn nhất giữa thể tích của quả cầu và thể tích của ngăn Voronoi cắt cụt của nó là một chặn trên của mật độ của cách xếp cầu ấy.

Các ngăn Voronoi của cách xếp lập phương là các khối 12 mặt thoi bằng nhau (Hình 5). Gọi $$v_{fcc}$$ là thể tích của một khối 12 mặt thoi. Mật độ của cách xếp lập phương là tỉ số giữa thể tích của một hình cầu đơn vị và $$v_{fcc}$$:

$$\frac{4\pi/3}{v_{fcc}} = \frac{\pi}{\sqrt{18}} \approx 0{,}74.$$

Khoảng cách xa nhất từ một đỉnh của khối 12 mặt thoi tới tâm của nó là $$\sqrt{2}$$. Do đó, nếu $$t \ge \sqrt{2}$$ thì phép cắt cụt không làm thay đổi gì (so với việc không cắt cụt). Nếu $$t < \sqrt{2}$$ thì phép cắt cụt sẽ cắt vào khối 12 mặt thoi và sẽ phá hủy mối liên hệ giữa thể tích của nó và cái đích hướng tới $$\frac{\pi}{\sqrt{18}}$$ của chúng ta.

Từ nay, ta cố định phép cắt cụt tương ứng với giá trị $$t = \sqrt{2}$$, giá trị hữu dụng nhỏ nhất của $$t$$, đồng thời bỏ $$t$$ trong các ký hiệu và viết $$V(p) = V_t(p)$$.

Thể tích nhỏ nhất của một ngăn Voronoi (bị cắt hoặc không bị cắt với $$t = \sqrt{2}$$) được tìm ra bởi Sean McLaughlin. Với kết quả này, anh được trao giải AMS–MAA–SIAM Morgan vào tháng 1 năm 2000. Nó khẳng định một giả thuyết đề ra bởi L. Fejes Tóth gần sáu mươi năm trước đó.

**Định lý (McLaughlin).** *Thể tích của ngăn Voronoi của một cụm hình cầu $$p$$ trong một cách xếp cầu chỉ nhận giá trị nhỏ nhất bởi một khối 12 mặt đều có bán kính trong 1.*

Cụm quả cầu cho ngăn Voronoi có dạng hình khối 12 mặt đều là một cụm với một quả cầu ở giữa và 12 quả cầu khác tiếp xúc với nó, có tâm là tâm của các mặt của một khối 12 mặt đều.

Tỉ số thể tích giữa hình cầu đơn vị và khối 12 mặt đều là một chặn trên cho mật độ một cách xếp cầu. Tỉ số này xấp xỉ $$0{,}75$$. Trong trường hợp 2 chiều, các ngăn Voronoi với diện tích nhỏ nhất là các hình lục giác đều, chúng phủ mặt phẳng để tạo nên một cách xếp tối ưu. Trong trường hợp 3 chiều, các ngăn Voronoi với thể tích nhỏ nhất không phủ được hết không gian 3 chiều. Hình tối ưu địa phương, khối 12 mặt đều, không cho ta hình tối ưu toàn cục, phép phủ không gian 3 chiều bởi khối 12 mặt thoi. Đây là nguồn gốc của sự phức tạp trong chứng minh Giả thuyết Kepler.

Ta thêm một biểu thức sửa $$f$$ vào việc cực tiểu hóa thể tích ngăn Voronoi; cụ thể, ta định nghĩa một hàm liên tục $$f$$ trên $$C$$ và xét bài toán tìm giá trị nhỏ nhất

$$\min_p \left(\operatorname{vol}(V(p)) + f(p)\right).$$

Ta nói $$f$$ là *fcc–tương thích* nếu giá trị nhỏ nhất của $$\operatorname{vol}(V(p)) + f(p)$$ là $$v_{fcc}$$, thể tích của khối 12 mặt thoi.

Gọi $$\Lambda$$ là tập hợp các tâm cầu trong một cách xếp. Với $$\lambda \in \Lambda$$, xét các quả cầu có tâm cách $$\lambda$$ không vượt quá $$2t = 2\sqrt{2}$$. Ta có thể dịch cụm cầu này về gốc tọa độ và có một cụm $$p_\lambda$$ trong $$C$$. Đặt $$\Lambda_R = \Lambda \cap B_R$$ là tập hợp các tâm cầu có khoảng cách tới gốc tọa độ không vượt quá $$R$$. Ta nói $$f$$ là *ngắn ngủi* nếu

$$\sum_{\lambda \in \Lambda_R} f(p_\lambda) = o(R^3).$$

Giả sử rằng $$f$$ là *fcc–tương thích* và ngắn ngủi. Bằng cách cộng các bất đẳng thức

$$v_{fcc} \le \operatorname{vol}(V(p)) + f(p)$$

trên $$\Lambda_R$$, ta có

$$\lvert \Lambda_R \rvert v_{fcc} \le \operatorname{vol}(B_R) + o(R^3).$$

Chia cả hai vế cho $$R^3 v_{fcc}$$ để được mật độ của cách xếp cầu chứa trong hình cầu có bán kính $$R$$:

$$\frac{\lvert \Lambda_R \rvert}{R^3} \le \frac{4\pi/3}{v_{fcc}} + o(1) = \frac{\pi}{\sqrt{18}} + o(1).$$

Lấy giới hạn khi $$R \to \infty$$, ta được chặn trên $$\frac{\pi}{\sqrt{18}}$$ của cách xếp cầu.

Từ đó giả thuyết Kepler sẽ được chứng minh nếu ta tìm được một hàm số $$f$$ có tính chất *fcc–tương thích* và *ngắn ngủi*. Để thiết lập tính chất *fcc–tương thích*, cần phải giải một bài toán tối ưu phi tuyến tính rất khó trên $$C$$. Ta chọn hàm số $$f$$ từ các hàm có tính chất ngắn ngủi, và dĩ nhiên tính chất ngắn ngủi sẽ tự động được thỏa mãn.

## Fejes Tóth (1915 – 2005)

Liệu biểu thức sửa với các tính chất yêu cầu tồn tại? Bằng chứng cho thấy có rất nhiều hàm như thế. Biểu thức sửa đầu tiên được đề xuất với Fejes Tóth nhưng những cụm cầu của ông lớn hơn nhiều so với những cụm được dùng trong bài báo này. Các cụm cầu ông dùng chứa rất nhiều quả cầu và tính chất *fcc–tương thích* không được thỏa mãn. Tuy nhiên, đề xuất của ông là một bước tiến đáng kể, vì nó đưa ra những bằng chứng đầu tiên rằng Giả thuyết Kepler có thể được chứng minh bằng cách giải quyết bài toán tối ưu một số hữu hạn biến. Ông đề xuất vào năm 1964 rằng máy tính có thể giúp ích trong việc xác định giá trị nhỏ nhất. Do đó, chiến thuật tổng quát đã được đề ra.

Hàm sửa $$f$$ được dựa trên một nghiên cứu cẩn thận về hình học địa phương của các cách xếp cầu. Hàm sửa $$f(p)$$ của Fejes Tóth có dạng

$$\sum_q a(p, q) v(q),$$

với $$q$$ chạy trên các tâm cầu trong một cụm $$p$$ trong vòng một bán kính cố định với tâm của cụm. Biểu thức $$v(q)$$ là thể tích của một ngăn Voronoi cắt cụt[^6] có tâm tại $$q$$. Tổng các hằng số $$a(q, p)$$ bằng 0, $$\sum_p a(q, p) = 0$$, cho tất cả các cụm $$p$$ trong một cách xếp. Điều kiện tổng bằng không này làm triệt tiêu tổng $$\sum_p f(p)$$, và do đó thiết lập tính chất ngắn ngủi của $$f$$. Ví dụ này minh họa một chiến thuật tổng quát về cách tìm biểu thức sửa: $$f$$ được xây dựng bằng cách cộng các thể tích trong $$p$$ và rồi trừ các thể tích trong $$q$$. Biểu thức $$f(q)$$ giống như một tổng luân phiên $$1 - 1 + 1 - 1 + 1 - \dots$$, và mỗi số hạng trong tổng bị khử bởi số hạng liền sau nó. Tính chất ngắn ngủi được suy ra từ sự triệt tiêu này.

Dĩ nhiên, các thể tích được xáo trộn giữa $$p$$ và $$q$$ không nhất thiết phải là các ngăn Voronoi. Một trong nhiều khả năng khác được biết đến là phép phân hoạch Delaunay. Trong phân hoạch này, một cạnh được nối giữa tâm hai quả cầu nếu các ngăn Voronoi của chúng có một mặt chung. Các cạnh tạo thành các đơn hình, được biết đến như là đơn hình Delaunay, và các đơn hình này phân hoạch không gian 3 chiều.

Khi được hỏi về phần khó nhất trong chứng minh Giả thuyết Kepler, tôi trả lời không chút do dự rằng đó là việc thiết kế một phân hoạch không gian 3 chiều ẩn trong $$f$$. Tôi đã từng làm việc với các ngăn Voronoi và không thành công, và cũng từng thử các đơn hình Delaunay. Hai cách tiếp cận này rất phức tạp và vượt quá khả năng của tôi để có thể hiểu chúng. Cuối cùng, vào một ngày tháng 11 năm 1994, tôi nhận ra một cách để kết hợp hai hướng tiếp cận này thành một phân hoạch lai tạp mà vẫn giữ những tính chất tốt nhất của chúng. Từ ngày đó, tôi càng tin tưởng rằng Giả thuyết Kepler có thể được chứng minh bằng cách tiếp cận lai tạp này.

Các biểu thức sửa lai tạp rất linh động và được xây dựng một cách dễ dàng, và không lâu sau đó Samuel Ferguson và tôi nhận ra rằng bất cứ khi nào chúng tôi gặp khó khăn với bài toán giá trị nhỏ nhất, chúng tôi có thể điều chỉnh $$f$$ để tránh khó khăn này. Hàm số $$f$$ trở nên phức tạp, nhưng mỗi thay đổi của $$f$$ giúp chúng tôi bớt đi hàng tháng, thậm chí là hàng năm làm việc. Những việc nhỏ nhặt không ngừng nghỉ này ít gây hứng thú với các đồng nghiệp của tôi. Mỗi lần báo cáo những tiến bộ trong công việc của mình tại một hội thảo khoa học, tôi lại tìm giá trị nhỏ nhất của một hàm số mới. Thậm chí, hàm sửa trong những bài báo đầu của tôi khác với hàm sửa trong bài báo cuối cùng, điều này khiến tôi phải quay lại và sửa những bài báo cũ. Hàm sửa chỉ trở nên cố định khi Ferguson bảo vệ luận án Tiến sĩ và chúng tôi phải dừng việc xáo trộn nó lại. Tuy nhiên, nếu phải xem lại chứng minh và tìm cách đơn giản hóa nó, điều đầu tiên tôi sẽ làm là lại tìm một hàm sửa mới. Nó là chìa khóa cho một chứng minh đơn giản hơn.

## Các cấu trúc tổ hợp

Với một hàm ngắn ngủi $$f$$ cố định, điều còn lại là bài toán giá trị nhỏ nhất: chỉ ra giá trị của thể tích được sửa $$F(p) = \operatorname{vol}(V(p)) + f(p)$$ với $$p \in C$$ không nhỏ hơn giá trị $$v_{fcc}$$ của thể tích khối 12 mặt thoi. Không gian các cụm $$C$$ phức tạp đến mức chúng tôi không thể trực tiếp tối ưu hóa $$F$$. Chúng tôi gắn mỗi cụm $$p \in C$$ với một đồ thị phẳng phản ánh những tính chất hình học nổi trội nhất của mỗi cụm. Sau đó chúng tôi đưa ra một chặn dưới của $$F(p)$$ chỉ phụ thuộc vào cấu trúc tổ hợp của đồ thị phẳng này cho các giá trị $$F(p)$$. Trong đa số các trường hợp, chặn dưới của $$F(p)$$ lớn hơn $$v_{fcc}$$ như được mong đợi. Xấp xỉ tổ hợp của $$F(p)$$ khá thô, và đôi khi chúng không cho giá trị ta muốn. Bằng cách dùng máy tính, chúng tôi tìm ra tất cả các đồ thị phẳng có chặn dưới thấp hơn $$v_{fcc}$$. Nếu $$F(p) < v_{fcc}$$ thì đồ thị phẳng gắn với $$p$$ phải nằm trong danh sách các đồ thị được chúng tôi tìm ra bằng máy tính. Danh sách này gồm khoảng 5000 đồ thị.

![Hình 6: Hình tứ diện cắt từ quả cầu đơn vị ra một tam giác cầu](/public/pi/tap3-so12/figures/kepler-hinh-6-tam-giac-cau.svg)

*Hình 6: Hình tứ diện cắt từ quả cầu đơn vị ra một tam giác cầu.*

![Hình 7: Cấu hình này phải bị loại bỏ vì nó tạo ra các cạnh giao nhau trên hình cầu](/public/pi/tap3-so12/figures/kepler-hinh-7-cau-hinh-loai-bo.svg)

*Hình 7: Cấu hình này phải bị loại bỏ vì nó tạo ra các cạnh giao nhau trên hình cầu.*

Đồ thị phẳng của một cụm $$p$$ rất dễ xây dựng. Mỗi cạnh của đồ thị tương ứng với một cặp cầu gần với gốc tọa độ và gần với nhau. Đặt $$\tau = 4\sqrt{3/7} \approx 2{,}619$$. Tính gần nhau được xác định bởi một tham số[^7] $$T \in (2, \tau)$$. Nếu khoảng cách giữa hai tâm cầu và khoảng cách từ mỗi tâm cầu tới gốc tọa độ đều không lớn hơn $$T$$, ta vẽ một cung tròn trên quả cầu đơn vị nối hai véctơ đơn vị có hướng từ gốc tọa độ đến tâm của hai quả cầu (Hình 6).

Các cung tròn này không cắt nhau, ngoại trừ điểm đầu và cuối của chúng. Điều này là lý do ta yêu cầu $$T < \tau$$. Nếu $$T = \tau$$, ta có một cấu hình các tâm cầu như Hình 7. Các cạnh có độ dài 2 hoặc $$\tau$$, và các cạnh có độ dài $$\tau$$ được đánh dấu bởi đường in đậm. Các cạnh $$A$$ và $$B$$ cho ta hai cung giao nhau trên hình cầu có tâm là gốc tọa độ $$O$$. Với những giá trị nhỏ hơn $$\tau$$ của $$T$$, các cung tròn không giao nhau.

Đồ thị phẳng, hay chính xác hơn là đồ thị cung tròn, được gắn với mỗi cụm $$p$$ là đồ thị được tạo bởi các cung tròn này trên hình cầu đơn vị. Ví dụ, đồ thị được gắn với cách xếp lập phương là một mô hình đan xen giữa các tam giác đều và hình vuông, mỗi đỉnh của đồ thị là đỉnh của hai tam giác và hai hình vuông gặp nhau. Đồ thị được gắn với một cụm 12 mặt đều là một đồ thị 20 mặt với 12 tam giác, mỗi đỉnh là đỉnh của 5 tam giác.

Trong phần bù của tập hợp các cung tròn trên hình cầu đơn vị, ta gọi bao đóng của mỗi thành phần liên thông một *miền chuẩn*. Trong những trường hợp đơn giản, các miền chuẩn này là các đa giác cầu trên hình cầu đơn vị. Nhưng nói chung, chúng có thể phức tạp hơn rất nhiều. Các ước lượng khó nhất trong chứng minh Giả thuyết Kepler là việc chỉ ra các miền chuẩn phức tạp không phải tối ưu. Điều này được thực hiện bằng cách tạo các xấp xỉ tổ hợp cho bài toán cực tiểu. Chúng tôi tính được một cận dưới của $$F(p)$$ mà chỉ phụ thuộc vào cấu trúc tổ hợp của đồ thị phẳng gắn với $$p$$.

Từ năm 1995 đến năm 1998, tôi dành hầu hết thời gian để chứng minh cho những chặn dưới tổ hợp này. Tôi đã biết những chặn dưới này từ năm 1994 nhưng chứng minh của chúng vẫn tránh né tôi. Khó khăn chính nằm ở các miền chuẩn với số lượng cạnh lớn. Khi số cạnh tăng lên, kích cỡ trở nên quá lớn để tôi tính toán bằng tay.

Cuối cùng cách chứng minh cũng được hình thành nhờ vào khả năng của máy tính. Nếu máy tính trở nên mạnh hơn, việc chứng minh sẽ trở nên ngắn hơn rõ rệt. Nếu máy tính yếu hơn, tôi sẽ vẫn phải làm việc để có một lời giải. Như một hệ quả trong sự phát triển của máy tính, chứng minh Giả thuyết Kepler trong 50 năm tới sẽ hoàn toàn khác với chứng minh giả thuyết Kepler bây giờ.

Một phán đoán đơn giản cho tôi biết mình có thể làm được gì với một cái máy tính. Nói chung máy tính của tôi có thể chứng minh các khẳng định về tứ diện đơn, nhưng lại thất bại trong việc chứng minh bất kỳ điều gì trong những khối hình học phức tạp hơn. Nói cách khác, máy tính của tôi có thể cho tôi biết về không gian 6 chiều biểu diễn độ dài các cạnh của một hình tứ diện, nhưng lại quá chậm để xử lý 7 chiều. Giả thuyết Kepler là một bài toán tối ưu trong không gian 70 chiều, tôi thấy khó chịu bởi sự giới hạn này. Thách thức của bài toán là tiến tới các hiểu biết chi tiết về 6 chiều của một không gian 70 chiều.

## 5000 trường hợp

Trong một số trường hợp, các chặn tổ hợp thô sơ là không đủ tốt. Có một trường hợp trở nên phức tạp hơn các trường hợp khác rất nhiều và nó trở thành đề tài trong luận văn của Ferguson. Tất cả, vào khoảng 4999, các đồ thị phẳng còn lại được phân tích theo từng trường hợp một. Mỗi đồ thị đòi hỏi việc giải một bài toán tối ưu phi tính cỡ lớn. Tìm giá trị nhỏ nhất của $$F(p)$$ với điều kiện cụm các hình cầu $$p$$ được gắn với đồ thị phẳng ta đang xét. Việc giải chặt chẽ một bài toán tối ưu phi tuyến tính cỡ này có thể khó một cách vô vọng. Chúng tôi có thể đến gần lời giải một cách dễ dàng nhưng lại bị chặn lại bởi những điều kiện không tuyến tính. Nhưng một quan sát mới đã đưa chúng tôi về phía trước: cấu trúc cỡ lớn của bài toán là tuyến tính và có thể được giải bằng các phương pháp của lý thuyết quy hoạch tuyến tính.

Những tính chất tuyến tính với kích cỡ lớn của bài toán có thể được hiểu tốt nhất bằng cách trở lại với bài toán đã được giải bởi McLaughlin, tìm thể tích nhỏ nhất của một ngăn Voronoi cắt cụt. Ở đây không có biểu thức sửa nào, tức là $$f = 0$$. Để trình bày được đơn giản, ta giả sử ngăn Voronoi không bị cắt cụt và do đó nằm trong hình cầu có bán kính $$\sqrt{2}$$ ở gốc tọa độ. Ta chia ngăn Voronoi thành các đơn hình ứng với một số lược đồ thích hợp. Để hình dung, sau đây là một khả năng. Từ tâm của ngăn Voronoi hạ vuông góc xuống một mặt nào đó, và gọi $$v$$ là chân đường vuông góc đó. Từ $$v$$ lại hạ vuông góc xuống một cạnh của mặt chứa $$v$$, và gọi $$w$$ là chân đường vuông góc đó. Khi đó đơn hình là tứ diện gồm tâm của ngăn Voronoi, $$v, w$$ và một trong hai đầu của cạnh chứa $$w$$. Các đơn hình này phân hoạch ngăn Voronoi.

Thay vì trực tiếp tìm giá trị nhỏ nhất của thể tích ngăn Voronoi, ta đưa vào các biến $$x_i$$ biểu diễn thể tích các đơn hình. Ta cực tiểu hóa tổng của các $$x_i$$ (một hàm tuyến tính trên các biến $$x_i$$), với điều kiện các đơn hình khớp với nhau. Các điều kiện về tính khớp được là tuyến tính. Có những điều kiện dạng $$z = z'$$ (tuyến tính theo $$z$$ và $$z'$$), với $$z$$ là độ dài cạnh của một đơn hình và $$z'$$ là độ dài cạnh của một đơn hình thứ hai có cạnh chung với đơn hình thứ nhất. Có những điều kiện có dạng $$\alpha_1 + \alpha_2 + \dots + \alpha_k = 2\pi$$ (tuyến tính theo $$\alpha_i$$), đây là điều kiện khẳng định rằng các góc nhị diện của các đơn hình xung quanh một cạnh trong phải có tổng bằng $$2\pi$$. Và có những điều kiện tuyến tính tương tự về các cạnh của cùng một mặt của ngăn Voronoi. Bài toán trở thành một bài toán quy hoạch tuyến tính đồ sộ.

Có một lỗi trong lập luận trên: ta không thể tránh khỏi những tham số không tuyến tính. Các thể tích $$x_i$$ và các góc nhị diện $$\alpha_i$$ là các hàm *phi tuyến* theo độ dài các cạnh của các đơn hình. Tuy vậy, cấu trúc cỡ lớn của bài toán vẫn tuyến tính. Nhưng quan hệ phi tuyến là các quan hệ tương ứng với một đơn hình đơn lẻ. Các quan hệ phi tuyến này chỉ liên quan tới một số nhỏ các biến số và có thể được xử lý bằng máy tính dựa theo nguyên tắc tự tìm tòi đã được đề cập trên: máy tính có thể cho ta biết bất cứ điều gì về một đơn hình. Cụ thể, máy tính kiểm tra được các bất đẳng thức giữa thể tích, góc nhị diện, độ dài cạnh, và các bất đẳng thức này được sử dụng như các thay thế tuyến tính cho các quan hệ phi tuyến.

Nếu ta trở lại với Giả thuyết Kepler với biểu thức sửa $$f$$ khác 0, cấu trúc cỡ lớn của bài toán vẫn là tuyến tính. Thật vậy, hàm số $$f$$ được định nghĩa hình học như một tổ hợp tuyến tính của các thể tích. Biết quy hoạch tuyến tính là một phần thiết yếu của phép chứng minh, tôi đã cẩn thận chọn một hàm $$f$$ đáp ứng được điều đó. Bằng cách chia nhỏ các đối tượng lớn hơn thành các đối tượng nhỏ hơn, chúng tôi có thể miêu tả bài toán giá trị nhỏ nhất theo các đại lượng đơn giản như diện tích của các tam giác cầu, thể tích của các đơn hình với các ràng buộc tuyến tính. Tất cả các điều kiện không tuyến tính của bài toán được hạn chế trong một số nhỏ các biến số.

## Quy hoạch tuyến tính

Phần tuyến tính của bài toán được giải bằng một gói các quy hoạch tuyến tính. Một bài toán tối ưu tuyến tính tiêu biểu gồm khoảng 200 biến số và có lẽ 2000 ràng buộc. Tôi ước lượng rằng cần phải giải khoảng $$10^5$$ bài toán quy hoạch tuyến tính với kích cỡ này. Đây là một khối lượng tính toán tương đối nhỏ nếu so với các bài toán về quy hoạch tuyến tính đang được ứng dụng trong công nghiệp.

Một số biến số biểu diễn các khoảng cách giữa các quả cầu trong một số hữu hạn các cụm cầu. Các biến số khác biểu diễn các góc nhị diện, thể tích, góc khối, và thể tích được sửa của các ngăn Voronoi. Một số ràng buộc biểu diễn mối liên hệ hình học giữa các biến số. Những ràng buộc khác giới hạn các độ dài, góc, sao cho về mặt vật lý cách xếp cầu có thể thực hiện được. Bài toán quy hoạch tuyến tính cực tiểu hóa thể tích được sửa dưới những ràng buộc này. Bằng cách kiểm tra rằng trong mọi trường hợp, thể tích được sửa luôn không nhỏ hơn thể tích khối 12 mặt thoi, Giả thuyết Kepler được chứng minh.

## Tổ ong

Nếu ta đọc trang sau Giả thuyết Kepler trong cuốn *"Bông hoa tuyết 6 góc"* của Kepler, ta sẽ thấy một thảo luận về cấu trúc các tổ ong. Khối 12 mặt thoi được Kepler khám phá trong một quan sát tinh tế về tổ ong. Một tổ ong là một lăng trụ 6 cạnh với một đầu được đóng lại bởi 3 hình thoi. Bằng cách đóng đầu còn lại bởi 3 hình thoi, một tổ ong biến thành một khối 12 mặt thoi.

Trong thế kỷ 18, các nhà toán học đã tập trung nghiên cứu về tính chất đẳng chu của các tổ ong và tin rằng tổ ong là thiết kế tốt nhất có thể. Ví dụ, năm 1743, C. MacLaurin, trong khảo sát của ông về các đáy hình thoi của các tổ ong, kết luận rằng: "Các ngăn, là hình lục giác, chứa nhiều không gian hơn bất cứ hình đều nào khác không có kẽ hở giữa chúng, tương ứng với diện tích của chúng, và có đáy hoàn hảo nhất". Tuy nhiên, câu trả lời hiển nhiên từ các tổ ong hóa ra lại sai. Làm thất vọng những quan niệm phổ biến, L. Fejes Tóth khám phá rằng các ngăn tổ ong 3 chiều không phải là hình tối ưu nhất. Cho đến giờ, mẫu hình tối ưu nhất vẫn chưa bao giờ được tìm ra.

Cách xếp đạn pháo dẫn tới các ngăn tổ ong. Nó cũng có liên hệ với những bài toán tổng quát hơn về bọt biển. Nếu chúng ta phủ không gian bởi các khối 12 mặt thoi rỗng và tưởng tượng rằng các mặt ngăn giữa các hình trụ được tạo bởi các lớp xà phòng linh hoạt (flexible soap film), ta có một ví dụ về bọt biển.

## Kelvin (1824 – 1907)

Bài toán về bọt biển lần đầu tiên được đề cập bởi Lord Kelvin, dễ phát biểu nhưng khó để giải. Làm sao chia không gian thành các khoang có cùng thể tích nhưng có tổng diện tích bề mặt nhỏ nhất? Các khối 12 mặt thoi vẫn còn xa về mặt tối ưu. Kelvin đề xuất lời giải sau. Các khối bát diện cắt cụt phủ không gian (Hình 9). Thật vậy, tiết diện ngang của chúng là các hình bát giác đều, và các hình bát giác đều phủ gần hết mặt phẳng, chỉ để lại các lỗ hổng hình vuông. Mỗi hình bát diện cắt cụt chứa các đầu hình vuông, do đó lớp tiếp theo của các hình bát diện sẽ khớp vào các lỗ hổng hình vuông của lớp trước.

Kelvin khám phá rằng bằng cách làm cong các mặt của hình bát diện cắt cụt một chút, ông có thể tạo ra một miếng bọt biển với tổng diện tích bề mặt nhỏ hơn tổng diện tích bề mặt các ngăn của hình bát diện cụt. Đó là lời giải mà Kelvin đề xuất. Nó thỏa mãn những điều kiện được tìm ra bởi Plateau về những bong bóng xà phòng cực tiểu. Mọi người có vẻ hài lòng với lời giải của Kelvin, chỉ duy nhất chứng minh về tính cực tiểu là bị thiếu.

Thế nhưng Kelvin và những người ủng hộ ông đã sai, như các nhà vật lý D. Phelan và R. Weaire cho thấy vào năm 1994. Họ tạo ra một tấm bọt biển với các khoang trống có cùng thể tích nhưng có tổng diện tích bề mặt nhỏ hơn đáng kể so với tấm bọt biển của Kelvin. Tấm bọt biển Phelan–Weaire chứa hai loại khoang trống, một loại với 14 mặt, và một loại với 12 mặt. Hãy tưởng tượng có một hình lập phương với các quả cầu nhỏ ở mỗi đỉnh và tâm. Thêm hai quả cầu vào mỗi mặt của hình lập phương, như Hình 11. Sau đó, tạo các ngăn Voronoi xung quanh mỗi quả cầu và chỉnh sao cho chúng có cùng thể tích. Nếu làm cong bề mặt các ngăn Voronoi một chút, ta thu được phản ví dụ của Phelan–Weaire cho giả thuyết của Kelvin.

![Hình 11: Tâm của các ngăn Phelan–Weaire trên hình lập phương](/public/pi/tap3-so12/figures/kepler-hinh-11-phelan-weaire.svg)

*Hình 11: Tâm của các ngăn Phelan–Weaire ở các góc, các chấm điểm đánh dấu trên mặt, và ở tâm của hình lập phương.*

Phiên bản hữu hạn của bài toán này có thể dễ được xử lý hơn. Hình nào có diện tích bề mặt nhỏ nhất nếu tấm bọt biển chỉ chứa một số hữu hạn các quả bong bóng xà phòng cùng thể tích? Nếu chỉ có một quả bong bóng, thì đây là bài toán đẳng chu cổ điển. Hình cầu cực tiểu hóa diện tích bề mặt trong các hình có cùng thể tích. Bài toán về hai quả cầu, được biết đến như là giả thuyết bong bóng đôi, chỉ mới được giải gần đây bởi J. Hass, M. Hutchings, và R. Schlafy.[^8] Bài toán với nhiều hơn 2 bong bóng vẫn là những bài toán mở.

Giả thuyết Kepler và Bài toán Kelvin là các trường hợp đặc biệt của một bài toán tổng quát hơn về bong bóng. Phelan và Weaire yêu cầu chúng ta tưởng tượng các vách ngăn (của các bong bóng) có độ dày đo được. Ta tự ý thêm vào giả thuyết Kepler và bài toán Kelvin một tham số $$w$$ (độ ẩm của các lớp) chỉ tỉ lệ phần không gian chiếm bởi các vách ngăn, và $$1 - w$$ chỉ tỉ lệ phần không gian chiếm bởi các khoang rỗng. Nếu tấm bọt biển khô thì $$w = 0$$, và các vách ngăn là các bề mặt. Bài toán Kelvin hỏi cách thiết kế tốt nhất. Khi tấm bọt biển trở nên đủ ướt, $$w$$ tiến gần tới 1, và các khoang có thể được tự do nhào nặn. Bất đẳng thức đẳng chu nói rằng diện tích bề mặt cực tiểu khi chúng tạo thành các hình cầu. Bài toán Kepler hỏi giá trị nhỏ nhất của $$w$$ để mọi khoang đều là một hình cầu.

R. Weaire đang viết một cuốn sách về xếp cầu trong khi tôi hoàn thành chứng minh Giả thuyết Kepler và chúng tôi bắt đầu trao đổi với nhau. Dưới sự ảnh hưởng của anh ấy, tôi quan tâm đến phiên bản mặt phẳng của bài toán bọt biển. Bài toán này trở về với lịch sử từ hai ngàn năm trước. Phân hoạch nào của mặt phẳng thành các hình có diện tích bằng nhau là hiệu quả nhất? Giả thuyết Tổ ong khẳng định rằng câu trả lời được cho bởi các tổ ong hình lục giác đều.

## Pappus

Vào khoảng năm 36 trước công nguyên, học giả người La Mã Marcus Terentius Varro viết một cuốn sách về nông nghiệp, trong đó ông miêu tả cấu trúc lục giác của tổ ong. Có hai học thuyết thời đó về cấu trúc lục giác. Một học thuyết cho rằng các tổ ong hình lục giác tiện lợi hơn cho 6 chân của các chú ong. Một học thuyết khác, được các nhà toán học thời đó ủng hộ, cho rằng cấu trúc của tổ ong được giải thích bằng tính chất đẳng chu của hình lục giác đều. Varro viết: "Không phải các khoang trong tổ ong có 6 góc hay sao? Các nhà hình học đã chỉ ra rằng hình lục giác đều nội tiếp trong một hình tròn bao quanh khoảng không lớn nhất."

Chứng minh cổ đại này bị thất lạc, trừ khi nó là chứng minh được trình bày vài thế kỷ sau đó bởi Pappus, đến từ Alexandria, trong lời tựa cho cuốn sách thứ năm của ông. Lập luận của Pappus là không đầy đủ. Thật vậy, nó chỉ là việc so sánh giữa 3 trường hợp được gợi ý. Từ thời Pythagore, người ta biết rằng chỉ có 3 hình đa giác đều có thể phủ kín mặt phẳng là: tam giác đều, hình vuông, và lục giác đều. Pappus khẳng định rằng nếu sử dụng cùng một lượng chất liệu thì hình lục giác đều sẽ chứa được nhiều ong hơn. Lý do mà Pappus chỉ xét các hình đa giác đều phủ được mặt phẳng không đến từ toán học (ông tránh các hình không giống nhau). Ông cũng loại trừ những khoảng trống giữa các ngăn tổ ong mà không dùng lập luận toán học. "Nếu các ngăn tổ ong không liền nhau, các tạp chất bên ngoài sẽ chen vào các khe hở và làm hỏng sự tinh khiết của sản phẩm."[^9]

Vào năm 1943, L. Fejes Tóth đưa ra một chứng minh cho Giả thuyết Tổ ong dưới điều kiện các hình là các đa giác lồi. Ông khẳng định rằng giả thuyết tổng quát vẫn "đứng vững trước mọi cố gắng chứng minh nó". Vào năm 1999, tôi tìm ra một chứng minh tổng quát đầu tiên:

**Định lý (Giả thuyết Tổ ong).** *Một phân hoạch bất kỳ của mặt phẳng thành các hình có cùng diện tích sẽ có chu vi không nhỏ hơn phân hoạch tạo bởi các hình tổ ong lục giác đều.*

Thành phần chính của chứng minh là một bất đẳng thức đẳng chu mới nhận hình lục giác đều là hình cực tiểu duy nhất.

Nhưng kỳ vọng của tôi về toán học đã được định hình bởi Giả thuyết Kepler. Tôi đã dự đoán rằng mọi định lý đều đòi hỏi những sự cố gắng khủng khiếp. Tôi không được chuẩn bị về mặt tâm lý cho chứng minh nhẹ nhàng dài 20 trang của Giả thuyết Tổ ong. Nó không dùng máy tính một cách đáng kể và chỉ tốn 6 tháng để hoàn thành. Trái ngược với hàng năm trời làm việc về Giả thuyết Kepler, tôi có cảm giác như vừa trúng vé số.

Bài toán tổ ong là sự chuẩn bị cho Bài toán Kelvin. Tìm phân hoạch tốt nhất của không gian 3 chiều thành các hình có thể tích bằng nhau? Liệu có phải là tấm bọt biển Phelan–Weaire?

Trong năm nay (2000) với những hứng thú đặc biệt về các bài toán của Hilbert, nhiều nhà toán học đã đề cử các bài toán mới. Đề cử của tôi cho các bài toán thiên niên kỷ của Hilbert là Bài toán Kelvin. Nó có một lịch sử phong phú. Lời giải của nó yêu cầu những ý tưởng mới về lý thuyết độ đo hình học. Frank Morgan đã dự đoán rằng Bài toán Kelvin sẽ tốn một thế kỷ nữa mới có lời giải. Cho những người bắt đầu: Liệu một lời giải tối ưu tồn tại?

## Tài liệu

1. S. P. FERGUSON and T. C. HALES, *A formulation of the Kepler Conjecture*, LANL e-print Archive math.MG/9811072.
2. T. C. HALES, *An overview of Kepler conjecture*, LANL e-print Archive math.MC/9811071.
3. T. C. HALES, *The Honeycomb conjecture*, LANL print Archive math.MG/9906042.
4. T. C. HALES and S. MCLAUGHLIN, *A proof of the dodecahedral conjecture*, LANL e-print Archive math.MG/9811079.

---
*Chú thích:*
1. *T. C. Hales, Cannonballs and Honeycombs, Notice of the American Mathematics Society, April 2000, Vol 47, No 4.*
2. *Trường Đại học Pittsburg.*
3. *Trường Đại học Bách Khoa Hà Nội.*
4. *L. L. Whyte, trong The Six-Cornered Snowflake, Oxford Clarendon Press, Oxford, 1966.*
5. *LTS: Bạn đọc thử chứng minh xem!*
6. *Một hằng số cắt cụt khác được sử dụng trong hướng tiếp cận này.*
7. *Chúng tôi dùng T = 2,51, nhưng giá trị này nói chung là tùy ý.*
8. *The double bubble conjecture, Electron. Res. Announc. Amer. Math. Soc. 1 (1995), no. 3, 98–102.*
9. *T. Heath, A History of Greek Mathematics, Vol. II, Oxford, 1922, trang 390.*
