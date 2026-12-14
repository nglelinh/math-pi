---
layout: pi_article
issue_slug: "tap4-so06"
volume: 4
issue: 6
year: 2020
slug: "ve-bai-toan-to-hop-trong-ky-thi-chon-doi-tuyen-truong-ptnk-nam-2013-2014"
section: "Học cùng Pi"
title: "Về bài toán tổ hợp trong kỳ thi chọn đội tuyển trường PTNK năm 2013–2014"
author: "Lê Phúc Lữ"
pages: "36–37"
lang: vi
permalink: /pi/tap4-so06/ve-bai-toan-to-hop-trong-ky-thi-chon-doi-tuyen-truong-ptnk-nam-2013-2014/
---

Trong kỳ thi chọn đội tuyển tham dự kỳ thi học sinh giỏi Toán quốc gia năm 2013–2014 của trường Phổ Thông Năng Khiếu, ĐH KHTN, ĐHQG Tp. HCM có bài toán sau đây:

**Bài toán.** *Trong một hội nghị khoa học có 5000 đại biểu tham dự, mỗi một đại biểu biết ít nhất một thứ tiếng. Một uỷ ban gồm một số đại biểu được gọi là uỷ ban làm việc nếu tất cả các thành viên uỷ ban đều biết chung một thứ tiếng, và được gọi là uỷ ban thách thức nếu không có hai thành viên nào của uỷ ban biết chung một thứ tiếng. Uỷ ban có thể gồm 1 thành viên, khi đó gọi là uỷ ban làm việc hay thách thức cũng được. Chứng minh rằng có thể chia các đại biểu thành đúng 100 uỷ ban, mỗi đại biểu thuộc 1 uỷ ban, sao cho các uỷ ban này hoặc là uỷ ban làm việc, hoặc uỷ ban thách thức.*

Ta thấy rằng các thông tin về hội nghị khoa học ở đây hầu như không có gì, liên hệ duy nhất giữa hai con số xuất hiện trong đề bài có lẽ là $$5000$$ chia hết cho $$100$$. Tuy nhiên, điều này không đủ để làm cho bài toán đúng. Thật vậy, phản ví dụ sau đây được bạn **Phạm Tuấn Huy**, thí sinh thi năm đó tìm thấy:

*Lấy 5000 đường thẳng (tương ứng với đại biểu) sao cho không có 3 đường thẳng nào đồng quy, 2 đường thẳng nào song song. Lấy tất cả các giao điểm của những đường thẳng trên và đặt tên cho mỗi giao điểm là một ngôn ngữ khác nhau. Những giao điểm nằm trên đường thẳng ứng với một đại biểu là những ngôn ngữ đại biểu đó biết. Như vậy 2 đại biểu bất kỳ đều biết chung một thứ tiếng, nên một uỷ ban thách thức phải có không quá 1 đại biểu. Mỗi uỷ ban làm việc chỉ có thể có tối đa 2 đại biểu vì mỗi ngôn ngữ (giao điểm của 2 đường thẳng) chỉ được biết bởi 2 đại biểu. Vì vậy không thể có cách chia thành 100 uỷ ban được.*

Tuy nhiên việc bài toán gốc không đúng lại đưa đến một câu hỏi khác: *Có thể sửa lại phát biểu của bài toán gốc để có một kết quả thú vị hay không?*

Trong bài viết này, chúng tôi xin đưa ra đề xuất như sau:

**Bài toán mới.** *Trong một hội nghị khoa học có 5000 đại biểu tham dự, trong đó có một nhóm gồm 260 người là ban tổ chức. Giả sử rằng mỗi thành viên của ban tổ chức thì quen tất cả thành viên khác của hội nghị. Một uỷ ban gồm một số đại biểu được gọi là uỷ ban làm việc nếu tất cả các thành viên trong đó đều quen nhau, và được gọi là uỷ ban thách thức nếu không có hai thành viên nào của uỷ ban quen nhau. Chứng minh rằng ta có thể phân hoạch các đại biểu (kể cả ban tổ chức) thành các ủy ban mà mỗi ủy ban gồm 5 đại biểu, sao cho các uỷ ban này hoặc là làm việc, hoặc là thách thức.*

Lời giải của bài toán mới dựa trên kết quả sau đây trong lý thuyết Ramsey:

**Bổ đề.** *Cho các số nguyên dương $$s, t$$. Trong một nhóm người gồm $$C_{s+t-2}^{s-1}$$ luôn tìm được $$s$$ người đôi một quen nhau hoặc $$t$$ người đôi một không quen nhau.*

*Chứng minh.* Ta chứng minh bằng quy nạp theo $$s + t$$. Trường hợp $$s + t = 2$$, hay một cách tương đương $$s = t = 1$$ là tầm thường. Giả sử khẳng định đúng với $$s + t = n - 1$$, trong đó $$n \ge 3$$. Xét một nhóm người bất kỳ gồm $$C_{s+t-2}^{s-1}$$ người với $$s + t = n$$. Xét một người $$A$$ bất kỳ của nhóm. Những người còn lại của nhóm được chia làm hai loại: những người quen với $$A$$, ký hiệu là $$X$$, và những người không quen với $$A$$, ký hiệu là $$Y$$. Như vậy, $$\lvert X \rvert + \lvert Y \rvert = C_{s+t-2}^{s-1} - 1$$. Chú ý rằng

$$C_{s+t-2}^{s-1} = C_{s+t-3}^{s-2} + C_{s+t-3}^{s-1}.$$

Do đó, ít nhất một trong hai bất đẳng thức $$\lvert X \rvert \ge C_{s+t-3}^{s-2}$$, $$\lvert Y \rvert \ge C_{s+t-3}^{s-1}$$ phải xảy ra. Nếu $$\lvert X \rvert \ge C_{s+t-3}^{s-2}$$ thì theo giả thiết quy nạp, áp dụng cho $$X$$, ta thấy rằng hoặc là có $$s - 1$$ người đôi một quen nhau trong $$X$$, khi đó cùng với $$A$$ ta có $$s$$ người đôi một quen nhau, hoặc là có $$t$$ người đôi một không quen nhau trong $$X$$, do đó kết luận quy nạp là đúng. Tương tự, nếu $$\lvert Y \rvert \ge C_{s+t-3}^{s-1}$$ thì vẫn giả thiết quy nạp, mà bây giờ áp dụng cho $$Y$$, ta tìm được $$s$$ người trong $$Y$$ đôi một quen nhau, hoặc $$t - 1$$ người trong $$Y$$ đôi một không quen nhau, khi đó, cùng với $$A$$ ta có $$t$$ người đôi một không quen nhau, vì thế kết luận quy nạp cũng đúng trong trường hợp này.

Nói riêng, với $$s = t = 5$$ thì Bổ đề trên đây nói rằng, trong một nhóm gồm $$C_8^4 = 70$$ người, luôn tìm được 5 người đôi một quen nhau hoặc 5 người đôi một không quen nhau. Ta hãy sử dụng điều này để giải quyết bài toán mới của chúng ta.

Xét $$5000 - 260 = 4740$$ người không thuộc ban tổ chức. Rõ ràng do $$4740 > 70$$ nên ta tìm được 5 người trong họ đôi một quen nhau hoặc đôi một không quen nhau để tạo thành một ủy ban. Bỏ 5 người này ra ta còn lại $$4735$$ người. Vẫn với lý do trên, ta có thể tìm được 5 người trong số $$4735$$ người này đôi một quen nhau hoặc đôi một không quen nhau để lập thành một uỷ ban. Cứ áp dụng điều này, ta nhận thấy rằng có thể lập được các uỷ ban 5 người đôi một quen nhau hoặc đôi một không quen nhau, cho đến khi còn lại 65 người thì ta không thể sử dụng lập luận trên được nữa. Tuy nhiên, nhóm từng người trong số 65 người này cùng với 4 người bất kỳ trong ban tổ chức, gồm $$260 = 4 \times 65$$ người, ta lại được các ủy ban gồm 5 người đôi một quen nhau. Điều này cho phép lập ra các uỷ ban như yêu cầu. Bài toán được giải quyết.
