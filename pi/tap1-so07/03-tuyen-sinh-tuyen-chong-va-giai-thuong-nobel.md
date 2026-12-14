---
layout: pi_article
issue_slug: "tap1-so07"
volume: 1
issue: 7
year: 2017
slug: "03-tuyen-sinh-tuyen-chong-va-giai-thuong-nobel"
section: "Toán học và Đời sống"
title: "Tuyển sinh, tuyển chồng và giải thưởng Nobel!"
author: "Hà Huy Khoái"
pages: "11–15"
lang: vi
permalink: /pi/tap1-so07/03-tuyen-sinh-tuyen-chong-va-giai-thuong-nobel/
---

Một điểm mới trong kỳ thi tuyển sinh đại học năm 2017 là thí sinh có thể đăng ký nhiều nguyện vọng xếp theo thứ tự ưu tiên; phần mềm sẽ xét sao cho mỗi thí sinh được xếp vào nguyện vọng cao nhất có thể. Cơ sở toán học bảo đảm cho quy trình đó chính là **thuật toán chấp nhận trì hoãn** (*deferred acceptance algorithm*), công trình từng mang lại giải Nobel Kinh tế năm 2012 cho **Alvin Roth** và **Lloyd Shapley** (cùng bài báo kinh điển năm 1962 của **David Gale** và **Lloyd Shapley**: *College admissions and the stability of marriage*).

## Tiền đề thực tiễn của lý thuyết Roth và Shapley

Trong nhiều thị trường phi giá cả như tuyển dụng bác sĩ nội trú ở Mỹ (từ thập niên 1940–1950) hay phân bổ học sinh vào các trường công lập ở New York (trước năm 2003, mỗi năm có khoảng $$30\,000$$ học sinh không trúng tuyển bất kỳ nguyện vọng nào trong 5 nguyện vọng và phải chấp nhận sắp xếp của thành phố), việc ghép cặp thiếu cơ chế điều phối gây ra tắc nghẽn và thiếu ổn định. Năm 1984, Alvin Roth nhận ra các trung tâm điều phối bác sĩ ở Mỹ thực chất đã vận hành gần giống thuật toán của Gale và Shapley.

Một cơ chế ghép cặp hai phía tốt cần bảo đảm ba yêu cầu:
1. **Ổn định:** Không xảy ra tình trạng "nguyện vọng chéo" (ứng viên $$A$$ muốn vào $$Y$$ hơn $$X$$, đồng thời $$Y$$ cũng muốn nhận $$A$$ hơn $$B$$).
2. **Khuyến khích sự thành thật:** Thí sinh khai đúng thứ tự ưu tiên thật sự luôn có lợi hơn việc tính toán gian dối.
3. **Đơn giản, dễ áp dụng.**

## Thuật toán chấp nhận trì hoãn (Gale–Shapley)

Xét thị trường hai phía gồm các ứng viên (hoặc chàng trai) và các nhà tuyển dụng (hoặc cô gái), mỗi bên có danh sách ưu tiên của mình:

- **Bước 1:** Mỗi ứng viên nộp đơn vào lựa chọn số 1 của mình. Mỗi trường/cô gái tạm thời giữ lại những ứng viên tốt nhất theo bảng ưu tiên của mình cho đến khi đủ chỉ tiêu và từ chối những người còn lại.
- **Bước thứ $$k$$:** Mỗi ứng viên bị từ chối ở các bước trước nộp đơn vào lựa chọn tiếp theo trong danh sách ưu tiên của mình. Các trường/cô gái xét chung tập ứng viên mới nộp cùng những người đang được giữ tạm thời, tiếp tục giữ tạm thời người ưu tiên cao hơn và từ chối phần còn lại.
- **Kết thúc:** Khi không còn ứng viên nào bị từ chối (hoặc đã hết danh sách nguyện vọng).

### Ví dụ minh họa (4 chàng trai, 3 cô gái)

Giả sử 4 chàng trai **Adam, Bob, Charlie, Don** theo đuổi 3 cô gái **Mary, Jane, Kate** với bảng thứ tự ưu tiên:

| Thứ tự | Adam | Bob | Charlie | Don | | Mary | Jane | Kate |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Mary | Jane | Mary | Mary | | Charlie | Bob | Don |
| 2 | Jane | Mary | Kate | Kate | | Adam | Charlie | Charlie |
| 3 | Kate | Kate | Jane | Jane | | Bob | Adam | Adam |
| 4 | — | — | — | — | | Don | Don | Bob |

Diễn biến qua từng ngày:
- **Ngày 1:** Adam, Charlie, Don cầu hôn Mary $$\to$$ Mary tạm giữ **Charlie**, từ chối Adam và Don. Bob cầu hôn Jane $$\to$$ Jane tạm giữ **Bob**.
- **Ngày 2:** Adam (bị từ chối) chuyển sang cầu hôn Jane; Jane ưu tiên **Bob** hơn Adam nên từ chối Adam. Don chuyển sang cầu hôn Kate $$\to$$ Kate tạm giữ **Don**.
- **Ngày 3:** Adam chuyển sang cầu hôn Kate; Kate giữ **Don**, từ chối Adam. (Adam đã bị cả 3 cô gái từ chối và dừng cuộc chơi.)
- **Kết quả ổn định:** **Mary – Charlie**, **Jane – Bob**, **Kate – Don** (trong bản in minh họa ghép cặp cuối cùng có thể thay đổi theo thứ tự bảng ưu tiên của từng bên, nhưng luôn hội tụ sau hữu hạn bước).

Gale và Shapley chứng minh rằng thuật toán luôn kết thúc sau hữu hạn bước, cho một ghép cặp **ổn định**, áp dụng được ngay cả khi số lượng hai bên không bằng nhau, và luôn **tốt nhất cho phía chủ động đề xuất**.

## Thiết kế thị trường và thị trường một phía

Roth và các cộng sự đã đưa lý thuyết ghép cặp vào thực tiễn: tại New York, số học sinh không vào được nguyện vọng nào giảm từ khoảng $$30\,000$$ xuống còn khoảng $$3\,000$$ mỗi năm; Boston áp dụng từ năm 2005, cùng nhiều nước như Anh, Canada, Nhật Bản.

Bên cạnh thị trường hai phía, **Shapley và Scarf (1974)** còn nghiên cứu thị trường một phía (trao đổi tài sản không dùng tiền) thông qua **thuật toán chu trình thương mại hàng đầu** (*top-trading cycle algorithm*) của Gale: vẽ mũi tên từ mỗi người $$A$$ tới người $$B$$ đang giữ tài sản mà $$A$$ thích nhất; đồ thị hữu hạn có hướng luôn tồn tại ít nhất một chu trình, những người trong chu trình trao đổi cho nhau và rời hệ thống, lặp lại đến hết. Năm 1977, Roth và Postlewaite chứng minh phân phối này là duy nhất và ổn định. Cơ chế này được áp dụng hiệu quả tại Anh để điều phối **hiến tặng thận chéo** giữa các cặp người hiến – người nhận không tương thích nhóm máu.
