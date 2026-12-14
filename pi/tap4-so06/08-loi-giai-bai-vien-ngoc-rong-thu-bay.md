---
layout: pi_article
issue_slug: "tap4-so06"
volume: 4
issue: 6
year: 2020
slug: "loi-giai-bai-vien-ngoc-rong-thu-bay"
section: "Quán Toán"
title: "Lời giải bài Viên ngọc rồng thứ bảy (số tháng 10/2018)"
pages: "54–55"
lang: vi
permalink: /pi/tap4-so06/loi-giai-bai-vien-ngoc-rong-thu-bay/
---

*(Xem Tạp chí Pi tập 2 số 10 tháng 10 năm 2018, trang 58.)*

*Bảy viên ngọc rồng* là bộ truyện tranh đã gắn với tuổi thơ của không ít bạn đọc nhỏ tuổi, với những câu chuyện hấp dẫn, kịch tính và không thiếu phần hài hước của Son Goku cùng nhóm bạn đi tìm bảy viên ngọc rồng. Trong truyện, Goku là cậu bé ngây thơ, dũng cảm và rất giỏi võ. Cậu sở hữu những bảo bối lợi hại như Cân đẩu vân, giúp đi mây về gió, gậy Như ý có thể phóng to thu nhỏ và đặc biệt là cậu nổi tiếng với tuyệt chiêu Kamejoko học từ Quy lão Tiên sinh. Người khởi xướng và rủ Son Goku đi tìm ngọc rồng chính là Bulma. Cô là đại tiểu thư thông minh, xinh đẹp của tập đoàn Capsule, và luôn có trong tay rất nhiều phát minh có ích. Không ít tình huống khó khăn trong hành trình tìm ngọc rồng đã được hóa giải nhờ những phát minh của Bulma. Trong thử thách dưới đây, một lần nữa Bulma lại dùng sự thông minh của mình để giúp cả nhóm tìm viên ngọc rồng thứ bảy. Các bạn hãy tiếp tục phiêu lưu cùng Goku và Bulma qua bài toán sau nhé.

### Đề bài

Chuyện kể rằng trên hành trình đi tìm viên ngọc rồng thứ bảy, cậu bé Son Goku, bà chị Bulma và các bạn đã đến một ngôi làng nọ. Theo máy định vị, cả nhóm tìm đến căn nhà nhỏ của một cụ già. Ông cụ đúng là đang cầm viên ngọc thật, nhưng không muốn bán. Cả nhóm phải thuyết phục mãi cụ già mới đồng ý bán, nhưng lại bảo:

— *Giá bán viên ngọc này không rẻ đâu. Các ngươi cứ tìm 1000 đồng về đây trước đã.*

Trong làng chỉ lưu hành một loại tiền xu mệnh giá 1 đồng, cả nhóm Goku đã phải làm rất nhiều việc để kiếm được 1000 đồng xu mang về. Lễ mễ mang được 1000 đồng xu về thì ông cụ lại ra thêm điều kiện:

— *Trong góc nhà ta có mười cái hũ, các ngươi hãy bỏ hết 1000 đồng vào mười cái hũ ấy, sau đó ta mới nói giá tiền. Nếu trong các hũ (đã được bỏ tiền), các ngươi tìm được những hũ mà tổng số tiền trong những hũ ấy đúng bằng giá tiền ta đã đưa ra thì ta mới bán viên ngọc, bằng không, các ngươi mang tiền về. Các ngươi yên tâm, giá của viên ngọc tất nhiên không quá 1000 đồng, và để dễ thanh toán, giá ấy là một số nguyên đồng thôi.*

Úi, sao mà khó thế! Goku thì chịu rồi, chưởng Kamejoko hay gậy Như ý cũng không giúp được, tình huống này chỉ còn biết trông chờ vào bà chị Bulma thông minh thôi. Bulma sau một hồi tính tính, toán toán đã tìm ra được cách bỏ tiền vào các hũ. Đúng là không hổ danh con của nhà khoa học nổi tiếng! Bulma đã làm thế nào ấy nhỉ? Các bạn hãy giải thích cho Pi với nhé.

### Đáp án

Tình huống của nhóm Songoku gặp phải đưa về bài toán:

**Bài toán 1:** *Tìm 10 số nguyên dương có tổng bằng $$1000$$ sao cho bằng cách lấy tổng của một số các số trong dãy này có thể tạo ra được mọi số nguyên dương từ $$1$$ đến $$1000$$.*

Ta xét trước bài toán sau:

**Bài toán 2:** *Tìm số nguyên dương $$k$$ nhỏ nhất sao cho tồn tại $$k$$ số nguyên dương có tổng bằng $$1000$$ mà khi lấy tổng của những số trong dãy có thể tạo ra được mọi số nguyên dương từ $$1$$ đến $$1000$$.*

Gọi $$k$$ số thỏa mãn giả thiết Bài toán 2 là $$a_1, a_2, \dots, a_k$$ với $$a_i, i = 1, \dots, k$$ được sắp theo thứ tự tăng dần.

Khi đó, ta thấy ngay $$a_1 = 1$$. Để số số trong dãy là ít nhất thì số sau bằng tổng các số trước đó cộng thêm $$1$$.

Từ đây, ta tính được: $$a_1 = 1, \; a_2 = 2, \; a_3 = 4 = 2^2$$. Đây là ba số hạng đầu tiên của cấp số nhân có công bội là $$2$$ và số hạng đầu là $$1$$.

Do $$1 + 2 + \dots + 2^{m-1} = 2^m - 1$$ nên $$a_m = 2^{m-1}$$ với $$m$$ là số nguyên dương mà $$1 + 2 + \dots + 2^{m-1} \le 1000$$.

Trước tiên ta có nhận xét rằng với một số tự nhiên $$n$$, nếu từ dãy số $$1, 2, \dots, 2^n$$, bằng cách lấy tổng một số số của dãy mà tạo ra được mọi số nguyên từ $$1$$ đến $$2^n$$ thì từ dãy này bằng cách lấy tổng như vậy cũng tạo ra được mọi số nguyên từ $$1$$ đến $$2^{n+1} - 1$$. Ngoài ra có thể dễ dàng chứng minh bằng phương pháp quy nạp rằng dãy số $$1, 2, \dots, 2^n$$ có thể tạo được mọi số nguyên từ $$1$$ đến $$2^n$$. Do đó bằng cách lấy tổng một số số hạng của dãy số $$1, 2, \dots, 2^n$$ ta có thể tạo ra được một số nguyên bất kì từ $$1$$ đến $$2^{n+1} - 1$$.

Như vậy, các số cần tìm trong Bài toán 2 là: $$a_1 = 1, \; a_2 = 2^1, \dots, a_m = 2^{m-1}$$ với $$m$$ thỏa mãn $$1 + 2 + \dots + 2^{m-1} \le 1000$$.

Để $$1 + 2 + \dots + 2^{m-1} \le 1000$$ thì $$2^m - 1 \le 1000$$. Từ đó suy ra $$m \le 9$$. Ta có $$1 + 2 + \dots + 2^8 = 511$$ nên $$a_1 = 1, \; a_2 = 2, \dots, a_9 = 2^8 = 256, \; a_{10} = 1000 - 511 = 489$$.

Vậy số $$k$$ nhỏ nhất thỏa mãn giả thiết của bài toán là $$k = 10$$.

Đây cũng chính là dãy số cần tìm trong Bài toán 1!

Do đó, Bulma và các bạn có thể chọn cách bỏ tiền xu vào các hũ như sau:

Từ hũ 1 đến hũ 9 số đồng xu lần lượt là $$1, 2, 4, 8, 16, 32, 64, 128, 256$$ và hũ thứ 10 là $$489$$.

Theo những phân tích trên, từ 9 hũ đầu nhóm bạn có thể đáp ứng được mọi giá của ông cụ đưa ra không vượt quá $$2^9 - 1 = 511$$. Khi giá đưa ra từ $$512$$ trở đi, nhóm bạn có thể dùng hũ thứ 10 và một số hũ trong 9 hũ đầu thì cũng có thể trả bất kỳ một giá nào trong khoảng này.

Như vậy, bằng cách bỏ tiền thế này, Songoku, Bulma và các bạn có thể yên tâm lấy được viên ngọc rồng thứ 7 rồi.
