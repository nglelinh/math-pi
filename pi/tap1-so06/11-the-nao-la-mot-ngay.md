---
layout: pi_article
issue_slug: "tap1-so06"
volume: 1
issue: 6
year: 2017
slug: "11-the-nao-la-mot-ngay"
section: "Trạm thiên văn"
title: "Thế nào là một ngày?"
author: "Phạm Vũ Lộc"
pages: "52-54"
lang: vi
permalink: /pi/tap1-so06/11-the-nao-la-mot-ngay/
---

Ngày và đêm là hiện tượng tự nhiên quen thuộc có nguyên nhân từ chuyển động tự quay của Trái Đất. Thời điểm bắt đầu ngày mới trong tập quán dân gian (khác với quy ước thiên văn) gắn với thời điểm chuyển giao ngày và đêm, tuy nhiên tùy vào vùng miền và lịch pháp cũng rất đa dạng. Thời điểm giao ngày có thể bắt đầu từ lúc nửa đêm (kèm giờ cố định hay không), lúc bình minh, hay lúc hoàng hôn, thậm chí vào giữa trưa (một số ít văn hóa và trong thiên văn học trước năm 1925).

Việc đếm số ngày, lập lịch và đặt tên ngày cũng thay đổi rất nhiều trong lịch sử, nhưng có quy luật chung là người xưa thường gắn kết với các chu kỳ tự nhiên rõ ràng hơn như tuần trăng hay năm. Ở nước ta và một số nước lân cận có truyền thống dùng lịch can chi để đếm ngày, tương tự cách dùng lịch tuần 7 ngày của người Do Thái xưa, sau này trở nên phổ biến trên thế giới. Người La Mã đặt tên các ngày trong tháng theo số ngày còn lại tính đến ba ngày cố định là Kalends (ngày đầu tháng), Nones (ngày thứ 5 hoặc 7), Ides (ngày giữa tháng). Cách tính theo tuần 7 ngày không dựa trên quy luật thiên văn mà có nguồn gốc tôn giáo và chiêm tinh học. Ở Việt Nam, một số địa phương còn có lịch họp chợ theo con giáp (chu kỳ 12 ngày) hoặc theo ngày âm lịch, và nhiều nơi vẫn dùng song song lịch âm và lịch dương.

Khi định nghĩa một ngày theo thiên văn học, người ta dựa vào chuyển động biểu kiến của Mặt Trời trên bầu trời. Thời điểm quan trọng nhất là hai lần Mặt Trời đi qua *kinh tuyến trời* tại hai điểm gọi là *trung thiên*. Mặt Trời tại điểm có cao độ (độ cao so với mặt đất) cao hơn thì là giữa trưa – gọi là *trung thiên trên*, tại điểm có cao độ thấp hơn thì là nửa đêm – gọi là *trung thiên dưới*. Để dễ hình dung, trung thiên trên có cao độ dương thì Mặt Trời giữa trưa ở trên chân trời, trung thiên dưới có cao độ âm thì Mặt Trời lúc nửa đêm lặn dưới chân trời (Hình 1). Tuy nhiên, ở những vĩ độ cao, cả hai trung thiên có thể có cao độ cùng dương hay âm, tức là hiện tượng ngày trắng và đêm trắng ở các vùng cực (xem lại bài toán ở Pi số 1.2017).

![Hình 1: Kinh tuyến trời và hai điểm trung thiên](/public/pi/tap1-so06/figures/thien-van-thien-cau.svg)

*Hình 1: Kinh tuyến trời và hai điểm trung thiên*

Thời gian để Mặt Trời quay trở lại trung thiên trên gọi là *ngày mặt trời thực* (NMTT). NMTT dài ngắn không đều trong năm, người ta gọi giá trị trung bình của nó là *ngày mặt trời trung bình* (NMTTB). Đây chính là khái niệm “ngày” theo cách hiểu thông thường, dài 24 giờ. Trái Đất quay từ Tây sang Đông đúng một vòng hết một ngày sao. Mặt Trời di chuyển trên Hoàng đạo từ Tây sang Đông mỗi vòng hết một năm sao. Nên nếu tính từ giữa trưa, sau một *ngày sao* (dựa vào một sao làm mốc trên nền trời), Trái Đất phải quay thêm một chút để Mặt Trời lại tới trung thiên (Hình 2). Ta có phương trình:

$$\frac{1}{\text{ngày sao}} - \frac{1}{\text{năm sao}} = \frac{1}{\text{NMTTB}}$$

$$\Rightarrow \text{ngày sao} = \left(\frac{1}{365{,}24219} + \frac{1}{1}\right)^{-1} \times 24\text{h} = 23\text{h } 56\text{m } 4{,}09\text{s}.$$

![Hình 2: Ngày sao và ngày mặt trời trung bình](/public/pi/tap1-so06/figures/thien-van-ngay-sao.svg)

*Hình 2: Ngày sao và ngày mặt trời trung bình*

Giả sử có một mặt trời ảo di chuyển đều trên Xích đạo trời từ Đông sang Tây với chu kỳ một năm sao, gọi là mặt trời trung bình (MTTB). Cứ sau một NMTTB thì MTTB lại trở lại trung thiên trên vào giữa trưa. Sở dĩ NMTT dài ngắn không đều, hay là trong một ngày Mặt Trời đến trung thiên sớm hay muộn hơn MTTB, là do có hai yếu tố ảnh hưởng đến vị trí của Mặt Trời theo phương Đông Tây (dọc theo Xích đạo trời, chính là phương quay của Trái Đất).

Thứ nhất là vì địa trục nghiêng nên Hoàng đạo lệch với Xích đạo trời góc $$23{,}44^\circ$$, khiến vận tốc tương đối của Mặt Trời trên Hoàng đạo so với Xích đạo trời sẽ có dạng hình sin với chu kỳ nửa năm. Khi Mặt Trời ở hai ngày Chí thì hướng đi của nó song song với Xích đạo, vận tốc theo phương Đông Tây lớn nhất. Khi Mặt Trời ở hai ngày Phân thì hướng đi chếch một góc $$23{,}44^\circ$$, vận tốc theo phương Đông Tây nhỏ nhất.

Thứ hai là do quỹ đạo Trái Đất là hình elip nên vận tốc quay quanh Mặt Trời của Trái Đất thay đổi theo định luật Kepler thứ hai, tạo ra sự chênh lệch theo chu kỳ một năm. Tổng hợp hai yếu tố này gọi là *phương trình thời gian* (equation of time), làm cho độ dài của ngày mặt trời thực dao động quanh giá trị 24 giờ trong năm.
