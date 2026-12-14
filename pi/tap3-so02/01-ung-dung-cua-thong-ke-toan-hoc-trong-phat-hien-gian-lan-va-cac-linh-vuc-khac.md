---
layout: pi_article
issue_slug: "tap3-so02"
volume: 3
issue: 2
year: 2019
slug: "ung-dung-cua-thong-ke-toan-hoc-trong-phat-hien-gian-lan-va-cac-linh-vuc-khac"
section: "Toán học và đời sống"
title: "Ứng dụng của Thống kê toán học trong phát hiện gian lận và các lĩnh vực khác"
author: "Nguyễn Hoàng Vũ"
pages: "3-9"
lang: vi
permalink: /pi/tap3-so02/ung-dung-cua-thong-ke-toan-hoc-trong-phat-hien-gian-lan-va-cac-linh-vuc-khac/
---

**Adolphe Quetelet** (1796–1874) là một nhà thiên văn học, nhà toán học, nhà thống kê học, và nhà logic xã hội học người Bỉ. Ông sinh năm 1796 ở thành phố Gent (thuộc Bỉ), là con thứ năm trong một gia đình có 9 người con. Khi còn nhỏ, ông học rất giỏi, với năng khiếu toán được biểu hiện từ sớm. Ông đã dành phần lớn những năm đầu đời cho nghệ thuật: Quetelet xuất bản thơ, triển lãm tranh, nghiên cứu điêu khắc, tham gia sáng tác opera. Tuy nhiên, sau này ông chuyển sang toán học và bảo vệ luận án tiến sĩ về các đường conic ở Đại học Gent năm 1819, khi mới 23 tuổi. Sau đó, ông giảng dạy và nghiên cứu toán học, vật lý, thiên văn học ở Brussels. Ông giữ vai trò quan trọng trong việc lãnh đạo và phát triển Toán học ở Bỉ cho đến lúc mất.

## 1. Phát hiện gian lận nhờ phân phối chuẩn

Phát hiện gian lận trong đời sống xã hội (như trong thi cử, tuyển chọn, bầu cử, hay trong các hoạt động thương mại, tài chính, ...) luôn là một nhu cầu thiết yếu trong bất cứ xã hội nào. Câu hỏi đặt ra: Làm thế nào để nhận biết các dấu hiệu của gian lận, nhất là khi những gian lận ấy được ngụy trang một cách đủ tinh vi, kín đáo? Chẳng hạn, làm thế nào để nhận biết trong một kỳ thi có gian lận hay không, khi mọi thứ giấy tờ, văn bản liên quan (như Biên bản coi thi, Biên bản chấm thi, ...) đều khẳng định tất cả các khâu trong kỳ thi ấy đã được tiến hành một cách trung thực, đúng Quy chế?

Loài người đã nghĩ ra một ý tưởng, đó là tìm cách "cạy răng" các dữ liệu — những con số. Thống kê toán học chính là ngành khoa học đã giúp con người biến những con số tưởng như "vô hồn" thành những con số "biết nói". Như một ví dụ, dưới đây, chúng ta sẽ cùng tìm hiểu xem nhà toán học nổi tiếng đầu thế kỷ 19, Adolphe Quetelet, đã phát hiện gian lận trong việc nhập ngũ như thế nào.

Ta hãy xét dữ liệu được công bố năm 1817 về số đo vòng ngực của những người lính Scotland (thu được trong quá trình may đo quần áo). Khi tiến hành phân tích các dữ liệu này, Adolphe Quetelet nhận thấy chúng khớp với phân phối chuẩn (*Bảng 1*: cột 1 là chu vi vòng ngực tính theo inch; cột 2 và 3 là tần số và tần số tương đối cho 5738 cá nhân; cột 4–7 là các tính toán trung gian của Quetelet; cột 8 là phân phối tần số tương đối trên 10000 người sau khi đã khớp với phân phối chuẩn).

Bằng cách trên, Quetelet đã tiến hành phân tích các dữ liệu về chiều cao của 100000 người Pháp trong một đợt tuyển quân (xem *Bảng 2*).

| Chiều cao (đo bằng mét) | Số lượng người | Tần số tương đối | Số lượng sau khi khớp | Khác biệt |
| :--- | ---: | ---: | ---: | ---: |
| $$< 1{,}570$$ | 28620 | 0,2862 | 26345 | $$+2275$$ |
| $$1{,}570 - 1{,}597$$ | 11580 | 0,1158 | 13182 | $$-1602$$ |
| $$1{,}597 - 1{,}624$$ | 13990 | 0,1399 | 14502 | $$-512$$ |
| $$1{,}624 - 1{,}651$$ | 14410 | 0,1441 | 13982 | $$+428$$ |
| $$1{,}651 - 1{,}678$$ | 11410 | 0,1141 | 11803 | $$-393$$ |
| $$1{,}678 - 1{,}705$$ | 8780 | 0,0878 | 8725 | $$+55$$ |
| $$1{,}705 - 1{,}732$$ | 5530 | 0,0553 | 5627 | $$-97$$ |
| $$1{,}732 - 1{,}759$$ | 3190 | 0,0319 | 3189 | $$+1$$ |
| $$> 1{,}759$$ | 2490 | 0,0249 | 2645 | $$-155$$ |
| **Tổng** | **100000** | | **100000** | |

*Bảng 2. Số liệu chiều cao tuyển lính Pháp sau khi phân tích bởi Quetelet. Có sự khác biệt lớn giữa dữ liệu và phân phối chuẩn xung quanh ngưỡng không phải nhập ngũ (1,57 m).*

Ở đây, ông nhận thấy có một số lượng lớn người thuộc mức chiều cao thấp nhất, và sự thiếu hụt những người ở mức chiều cao ngay trên mức thấp nhất. Sau khi phân tích, Quetelet chỉ ra rằng dữ liệu này quá xa so với phân phối chuẩn xung quanh ngưỡng $$1{,}57\text{ m}$$, và kết luận rằng có sự gian lận theo cách nào đó từ phía sĩ quan kiểm tra hoặc những người được kiểm tra nhập ngũ; có khoảng 2275 người đã tránh được "đi lính" do sự gian lận này! Những người này có thể có chiều cao ngay trên mức $$1{,}57\text{ m}$$, nhưng bằng cách nào đó lại xuất hiện ở danh sách cao dưới $$1{,}57\text{ m}$$, dẫn đến sự bất thường về phân bố của dữ liệu.

Về mặt toán học, khi tiến hành khớp dữ liệu, Quetelet không sử dụng các công thức tính phân phối chuẩn dạng giải tích như của Bessel hay Laplace. Ông dựa trên định lý của Laplace, và tiến hành tính các giá trị cho phân phối chuẩn dựa trên phân phối nhị thức. Ông đã xây dựng một phân phối nhị thức đối xứng cho 1000 biến cố, với mỗi biến cố là một kết quả có thể xảy ra khi thực hiện phép thử "lấy ra ngẫu nhiên 999 quả bóng từ một chiếc thùng có chứa hai loại bóng, bóng trắng và bóng đen, với số lượng bóng trắng bằng số lượng bóng đen, và số lượng bóng có trong thùng là rất rất nhiều".

Ta biết rằng khi thực hiện phép thử vừa nêu sẽ xảy ra một trong 1000 biến cố: "có 0 quả bóng đen và 999 quả bóng trắng được lấy ra", "có 1 quả bóng đen và 998 quả bóng trắng được lấy ra", ..., "có 999 quả bóng đen và 0 quả bóng trắng được lấy ra". Ta ký hiệu $$P(X = n)$$ là xác suất của biến cố "có $$n$$ quả bóng đen và $$999 - n$$ quả bóng trắng được lấy ra", $$n \in \{0; 1; 2; \dots; 999\}$$. Do tính đối xứng nên ta có:

$$P(X = n) = P(X = 999 - n), \quad n = 500, 501, \dots, 999.$$

Để tính $$P(X = n)$$, $$n \in \{500; 501; \dots; 999\}$$, cần thực hiện một khối lượng tính toán rất lớn. Vì thế, Quetelet đã dựa vào việc quan sát tỷ lệ xảy ra của các kết quả thu được khi thực hiện 999 phép thử nêu trên để tìm ra một cách tính khác cho $$P(X = n)$$. Qua quan sát, ông đi đến nhận định:

$$P(X = n + 1) = P(X = n) \cdot \frac{999 - n}{n + 1}. \quad (*)$$

Từ nhận định trên, Quetelet đã tính $$P(X = n)$$, $$n = 500, 501, \dots, 999$$, như sau:
- Trước hết, sử dụng $$(*)$$, tính $$P(X = n)$$ với giả thiết $$P(X = 500) = 1$$; chẳng hạn, với giả thiết đó, ta có:

$$P(X = 502) = P(X = 501) \cdot \frac{999 - 501}{501 + 1} = P(X = 500) \cdot \frac{999 - 500}{500 + 1} \cdot \frac{498}{502} = \frac{499}{501} \cdot \frac{498}{502} = 0{,}988072;$$

ông gọi các giá trị tính được là *xác suất tương đối* (relative probability).
- Tiếp theo, lấy tổng tất cả các xác suất tương đối đã tính được, rồi lấy từng xác suất tương đối chia cho tổng đó, kết quả thu được được coi là giá trị của xác suất cần tính.

Với cách tính trên, Quetelet đã tính được chẳng hạn $$P(X = 504) = 0{,}024236$$. Hơn nữa, ông cũng chỉ tính $$P(X = n)$$ với $$n = 500, 501, \dots, 579$$, do thấy với các giá trị tiếp theo của $$n$$, $$P(X = n)$$ rất nhỏ. Quetelet đã sử dụng Bảng xác suất thu được theo cách trên cho các tính toán so khớp dữ liệu với phân phối chuẩn.

![Phân phối nhị thức đối xứng của Quetelet (1846)](/public/pi/tap3-so02/figures/quetelet-phan-phoi-nhi-thuc.svg)

*Hình 1. Phân phối nhị thức đối xứng, thu được theo cách tính trên đây của Quetelet (1846).*

## 2. Quetelet và thống kê trong y học

Năm 1823, để phục vụ việc xây dựng đài thiên văn ở Brussels, Adolphe Quetelet sang Paris để học thiên văn học với những nhà toán học nổi tiếng như Joseph Fourier, Siméon Poisson và Pierre Laplace. Họ đã giúp ông tiếp xúc với ứng dụng của xác suất thống kê, đặc biệt là phân phối chuẩn, trong thiên văn học. Khi đó, phân phối chuẩn hầu như chỉ được quan tâm trong lĩnh vực thiên văn học với những công trình nghiên cứu của Bessel. Tuy nhiên, Quetelet lại đem lý thuyết này ứng dụng vào những lĩnh vực khác. Do có sự yêu thích hội họa, Quetelet rất quan tâm đến các số đo của cơ thể người. Ông nghiên cứu các thông tin thu thập được về chiều cao và cân nặng của cư dân ở các vùng khác nhau.

Quetelet đã áp dụng phân phối chuẩn cho nhiều đặc điểm cơ thể khác nhau của con người; ví dụ như số đo vòng ngực mà ta đã thấy ở phần trên. Tuy nhiên, quan hệ giữa chiều cao và cân nặng lại không khớp với phân phối chuẩn. Sau khi tiến hành đánh giá những thay đổi về chiều cao và cân nặng ở các độ tuổi, tốc độ tăng trưởng về chiều cao và cân nặng ở các cá thể ở các thời điểm sau khi sinh ra, tuổi dậy thì và tuổi trưởng thành, Quetelet đã đề xuất lấy tỉ số giữa cân nặng và bình phương chiều cao làm chỉ số đánh giá cơ thể. Ông nhận thấy trong những dữ liệu quan sát được, chỉ số này phân bố theo phân phối chuẩn.

Đề xuất nêu trên của Quetelet sau đó đã bị lịch sử lãng quên một thời gian dài, do xã hội lúc đó, cũng như bản thân Quetelet, chưa quan tâm nhiều đến ảnh hưởng của cân nặng tới sức khỏe. Đến đầu thế kỷ 20, do sự phát triển của đời sống, số người thừa cân tăng lên nhanh chóng, và vì thế, sự liên quan giữa béo phì và các bệnh khác nhau được nghiên cứu nhiều hơn. Từ những năm 1940 đến cuối 1960, các nhà nghiên cứu tiến hành lập các bảng cân nặng lý tưởng cho từng độ tuổi. Nhiều chỉ số đánh giá cơ thể cũng được đưa ra, nhưng không có sức thuyết phục. Vào năm 1972, nhà nghiên cứu Ancel Keys và các đồng nghiệp đã tiến hành đo và nghiên cứu mật độ xương (đo cân nặng dưới nước) và chỉ số mỡ bằng thước kẹp trên da ở trên 7400 người khỏe mạnh thuộc năm quốc gia. Nghiên cứu này cho thấy chỉ số mà Quetelet đã đề xuất chính xác hơn hẳn so với các chỉ số khác. Từ đó, chỉ số Quetelet "cân nặng/bình phương chiều cao" được gọi là chỉ số khối lượng cơ thể (tiếng Anh: *Body Mass Index*, viết tắt là BMI). Ngày nay, chỉ số này được dùng phổ biến để đánh giá sức khỏe của con người. Để xác định chỉ số BMI, cân nặng được tính bằng đơn vị kg và chiều cao được tính bằng đơn vị mét; người có chỉ số BMI từ 18,5 đến 25 được coi là bình thường. Chỉ số BMI tuy có một số hạn chế, do nó đơn giản hóa cấu trúc bên trong của cơ thể, nhưng nó vẫn được sử dụng rộng rãi do cách tính đơn giản và tiện lợi.

Ở một số công trình của mình, Quetelet đã nhấn mạnh vai trò của thống kê trong các ngành y khoa, và chống lại sự hoài nghi (gồm cả một số nguyên nhân bắt nguồn từ tôn giáo) đối với việc sử dụng thống kê trong điều trị. Ông chỉ ra rằng, khi một bác sĩ khám cho người bệnh và nói rằng mạch của người này là nhanh, hoặc người này bị khó thở, thì cần phải có một giá trị chuẩn mà dựa trên đó một đặc trưng nào đó của người bệnh được coi là khác thường, và độ lệch khỏi giới hạn của sự bình thường dẫn đến nguy hiểm cho sức khỏe. Quetelet chủ trương thu thập các số liệu y khoa để sử dụng trong điều trị. Do người bệnh thường không thể giữ các số liệu thường xuyên về bản thân, bác sĩ cần phải có một thang chung để so sánh giữa các bệnh nhân. Ông cũng chỉ ra rằng, do không có nguồn dữ liệu chính xác, những bác sĩ khác nhau đã đưa ra những nguyên nhân khác nhau, và cách điều trị khác nhau cho cùng một loại bệnh. Ông đề xuất phải có so sánh thống kê giữa các phương pháp điều trị khác nhau. Một số vấn đề y học ông nêu ra vẫn có giá trị đến ngày nay.

## 3. "Con người trung bình" và thống kê xã hội học

Với Quetelet, những đường cong quả chuông của phân phối chuẩn không chỉ tồn tại trong lĩnh vực khoa học tự nhiên. Ông đã sử dụng phân phối xác suất này trong nghiên cứu các hiện tượng xã hội, như tội phạm và hành vi của con người. Theo Quetelet, do mỗi cá nhân chịu ảnh hưởng của nhiều yếu tố khác nhau nên con người có các đặc điểm cơ thể và xã hội khác nhau. Tuy nhiên, khi xét trên một số lượng lớn và khi đặc trưng cần xét tuân theo phân phối chuẩn, ta có thể đưa ra khái niệm về một con người có các thông số trùng với các thông số trung bình của các đặc điểm vừa nêu, xét cho một số lượng đủ lớn người trong xã hội. Một con người như vậy được Quetelet gọi là *"con người trung bình"*.

Khái niệm "con người trung bình" không chỉ về mặt cơ thể mà về cả các đặc điểm xã hội đã mở đầu cho việc áp dụng thống kê vào những lĩnh vực trước đó được coi là hoàn toàn không thể áp dụng toán học. Trong một khoảng thời gian dài sau khi trở về từ Pháp, Quetelet có nhiều nghiên cứu theo hướng này. Trong cuốn sách *Luận về con người* (1835), ông trình bày các nghiên cứu về tội phạm ở nam và nữ theo độ tuổi. Trong ấn bản lần 2 năm 1869, ông chỉ ra các quan sát về sự lặp lại số lượng người tự tử theo từng năm, và tỉ lệ kết hôn ở mỗi nhóm tuổi và giới tính. Những tính toán này được ông xếp vào một bộ môn khoa học mới là *vật lý xã hội học* (social physics). Khái niệm này vốn được nhà triết học người Pháp Auguste Comte (1798–1857) đưa ra trước đó. Sau những công bố của Quetelet, Comte đã bỏ thuật ngữ này và chuyển sang sử dụng thuật ngữ *"xã hội học"*, do không tán thành các bộ sưu tập dữ liệu thống kê của Quetelet.

Theo Quetelet, những phân phối thống kê về hành vi của con người không phải là thành quả của một thế lực siêu nhiên điều khiển cuộc sống con người, mà là do các điều kiện xã hội. Khi những điều kiện này thay đổi, hành vi của con người cũng thay đổi. Cho dù bản thân cá thể có ý chí tự do, dẫn đến sự khác biệt giữa các cá thể, một số lượng lớn các cá thể trong cùng một xã hội vẫn tuân theo một phân phối nhị thức hoặc phân phối chuẩn. Quetelet đã viết trong một cuốn sách xuất bản vào năm 1835: *"Xã hội chuẩn bị cho tội ác, và người phạm tội chỉ là công cụ thực hiện việc đó."* Ông cũng nhận xét về sự lặp lại của tội phạm theo năm, về sự biến thiên theo mùa, và rằng tỉ lệ của các loại tội phạm không đổi theo năm: *"Ta có thể dự đoán hàng năm có bao nhiêu người sẽ dính máu của người khác trên tay, bao nhiêu người sẽ giả mạo, bao nhiêu người sẽ đầu độc người khác, cũng giống như cách ta dự đoán tỉ lệ sinh và tỉ lệ chết hàng năm."* Trong những xã hội ổn định, hành vi con người tuân theo một trạng thái cân bằng, nhưng cân bằng này cũng dịch chuyển, do con người có thể thay đổi hoàn cảnh và mang đến sự tiến bộ.

Những nghiên cứu ứng dụng thống kê toán học vào việc nghiên cứu hành vi con người đóng vai trò tiên phong, khởi đầu cho ngành thống kê xã hội học, và là tiền đề cho sự phát triển và ứng dụng của ngành này vào các vấn đề xã hội trong suốt thế kỷ 19 và cả thế kỷ 20. Quan điểm về tính đối lập giữa sự ngẫu nhiên của ý thức con người và tính tất định theo quy luật ở quy mô lớn của xã hội vẫn là một vấn đề phức tạp cho đến ngày nay.

## 4. Lời kết

Những nghiên cứu của Quetelet đánh dấu giai đoạn phát triển quan trọng của thống kê, từ các tính toán đặc thù cho thiên văn học chuyển sang các ngành khác, đặc biệt là y học và khoa học xã hội. Đồng thời, thống kê cũng không chỉ dừng lại ở việc thu thập số liệu mà bắt đầu chuyển sang phân tích (ví dụ, khớp dữ liệu với phân phối chuẩn). Tuy nhiên, các nghiên cứu Quetelet đã tiến hành vẫn có một số hạn chế, do sự so khớp với phân phối chuẩn không được đánh giá một cách định lượng. Những tính toán này được hoàn thiện dần với sự ra đời của hồi quy và tương quan vào giai đoạn cuối thế kỷ 19, đầu thế kỷ 20, với những công trình của Galton, Edgeworth và Pearson.

Quetelet có ảnh hưởng lớn đến những nhà khoa học lớn của các ngành khác trong giai đoạn cuối thế kỷ 19: Francis Galton (tâm lý học), Thomas Buckle (lịch sử), Émile Durkheim (xã hội học), Edward Tylor (cha đẻ của nhân chủng học). Có thể Karl Marx cũng chịu ảnh hưởng của Quetelet trong việc đánh giá các tiến triển của xã hội cũng tuân theo quy luật, mà sự duy ý chí không thể thay đổi được:

> *"Khi một xã hội đã tuân theo các quy luật tự nhiên về phát triển của nó — mà mục đích chính của cuốn sách này là chỉ ra quy luật phát triển kinh tế của xã hội hiện đại — nó không thể nhảy cóc các giai đoạn phát triển tự nhiên, hoặc vượt qua chúng bằng cách ban bố các sắc lệnh."* (Tư bản, 1867)

Quetelet có vai trò quan trọng trong việc thiết lập ngành thống kê với tư cách là một ngành toán học, thay vì là một công cụ cho các ngành khác. Ông đã tổ chức Đại hội Thống kê Quốc tế lần thứ nhất vào năm 1853. Đồng thời, trong suốt cuộc đời hoạt động và nghiên cứu của mình, Quetelet luôn góp phần đề cao vai trò của việc thu thập dữ liệu và phân tích thống kê trong các hoạt động đời sống. Để ghi nhận những đóng góp của Quetelet cho khoa học Bỉ nói riêng và thế giới nói chung, Viện Khoa học Hoàng gia Bỉ đã cho dựng tượng ông ở Brussels. Trong bức tượng, Quetelet ôm quả địa cầu bên tay trái, thể hiện sự ghi nhận những đóng góp khoa học của ông cho nhân loại.
