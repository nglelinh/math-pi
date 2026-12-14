---
layout: pi_article
issue_slug: "tap5-so12"
volume: 5
issue: "12"
year: 2021
slug: "tro-choi-nguoi-thu-thue"
section: "Quán Toán"
title: "Trò chơi Người thu thuế"
author: "R. K. Moniot (Dịch: Nguyễn Quang Vũ)"
pages: "8–13"
lang: vi
permalink: /pi/tap5-so12/tro-choi-nguoi-thu-thue/
---

*R. K. Moniot*  
*(Người dịch: Nguyễn Quang Vũ)*

*Người thu thuế* là một trò chơi toán học đơn giản dành cho hai người, một trong hai người đóng vai người thu thuế, người còn lại tất nhiên phải đóng thuế. Người nào chiếm được nhiều điểm hơn sẽ chiến thắng. Trò chơi này có thể dễ dàng lập trình để chơi với máy – trong vai người thu thuế.

Trò chơi người thu thuế là một trò chơi máy tính “cổ lỗ sĩ”, từng được sử dụng như một bài tập trong các lớp lập trình nhập môn và trong các sách về máy tính giải trí từ những năm 1970.

Cách chơi như sau: bạn bắt đầu với một “giỏ số” bao gồm tất cả các số nguyên dương không vượt quá một số $$N$$ đã chọn. Bạn lấy một số trong giỏ và người thu thuế lấy tất cả các số còn lại trong giỏ là ước thực sự của nó. Số bạn chọn được cộng vào điểm của bạn, và những số do người thu thuế lấy được cộng vào điểm của anh ta. Quá trình này lặp lại cho đến khi không còn gì trong giỏ. Điều khiến trò chơi trở nên thú vị là người thu thuế phải lấy được ít nhất một số ở mỗi lượt, vì vậy bạn không thể chọn một số không còn ước nào trong giỏ. Và khi các số còn lại trong giỏ không chia hết cho số nào trong giỏ nữa, người thu thuế sẽ lấy hết phần còn lại của giỏ!

Dưới đây là hai ván chơi thử với $$N = 10$$ (giỏ ban đầu gồm $$\{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$). Ở ván đầu tiên, ta thử chiến lược luôn lấy số lớn nhất có thể:

- Chọn $$10$$ $$\to$$ Người thu thuế lấy $$1, 2, 5$$ (tổng $$8$$). Còn lại: $$3, 4, 6, 7, 8, 9$$.
- Chọn $$9$$ $$\to$$ Người thu thuế lấy $$3$$. Còn lại: $$4, 6, 7, 8$$.
- Chọn $$8$$ $$\to$$ Người thu thuế lấy $$4$$. Còn lại: $$6, 7$$.
- Không số nào trong $$\{6, 7\}$$ còn ước trong giỏ, nên người thu thuế lấy cả $$6$$ và $$7$$.
- Kết quả: Điểm của bạn $$= 10 + 9 + 8 = 27$$, điểm của người thu thuế $$= (1+2+5) + 3 + 4 + (6+7) = 28$$. **Bạn thua.**

Tuy nhiên, nếu lựa chọn các con số cẩn thận hơn, ta có thể thắng đậm với $$N = 10$$:

- Chọn $$7$$ $$\to$$ Người thu thuế lấy $$1$$. Còn lại: $$2, 3, 4, 5, 6, 8, 9, 10$$.
- Chọn $$9$$ $$\to$$ Người thu thuế lấy $$3$$. Còn lại: $$2, 4, 5, 6, 8, 10$$.
- Chọn $$6$$ $$\to$$ Người thu thuế lấy $$2$$. Còn lại: $$4, 5, 8, 10$$.
- Chọn $$8$$ $$\to$$ Người thu thuế lấy $$4$$. Còn lại: $$5, 10$$.
- Chọn $$10$$ $$\to$$ Người thu thuế lấy $$5$$.
- Kết quả: Điểm của bạn $$= 7 + 9 + 6 + 8 + 10 = 40$$, điểm của người thu thuế $$= 1 + 3 + 2 + 4 + 5 = 15$$. **Bạn thắng!**

Trong ván thứ hai, ta đã giới hạn số lượng số mà người thu thuế lấy được chỉ còn $$1$$ ở mỗi nước đi và không có số nào bị bỏ lại ở cuối ván.

## 1. Một số chiến lược cơ bản

Vì mỗi số từ $$1$$ đến $$N$$ cuối cùng đều thuộc về người chơi hoặc người thu thuế, tổng điểm của hai bên luôn bằng:

$$\sum_{k=1}^N k = \frac{N(N+1)}{2}.$$

Do đó, đây là một trò chơi có tổng bằng không (sau khi trừ đi một hằng số): điểm người thu thuế càng nhỏ thì điểm của bạn càng lớn.

Người thu thuế luôn lấy được số $$1$$ và tất cả các số nguyên tố nằm trong giỏ ban đầu, ngoại trừ nhiều nhất là một số (bởi lượt đầu tiên là lượt duy nhất bạn có thể chọn một số nguyên tố khi số $$1$$ vẫn còn trong giỏ). Dựa vào xấp xỉ mật độ số nguyên tố $$\sim 1/\ln x$$, đối với giỏ cỡ $$N$$, người thu thuế đảm bảo lấy được khoảng $$1/\ln N$$ tổng giá trị của giỏ ban đầu chỉ từ các số nguyên tố (tỉ lệ này giảm dần khi $$N$$ tăng: khoảng $$30\%$$ với $$N = 30$$ và khoảng $$15\%$$ với $$N = 1000$$).

Mặt khác, điều tốt nhất mà người chơi có thể hy vọng là lấy được số lượng các số nhiều bằng người thu thuế, điều này chỉ xảy ra khi $$N$$ chẵn và bạn lấy được toàn bộ nửa trên từ $$N/2 + 1$$ đến $$N$$, để lại các số từ $$1$$ đến $$N/2$$ cho người thu thuế (như ván thắng với $$N = 10$$ ở trên). Khi đó điểm của người thu thuế là:

$$\frac{N/2 \cdot (N/2 + 1)}{2} = \frac{N(N+2)}{8}.$$

Tỉ lệ phần mà người thu thuế lấy được so với tổng giá trị giỏ là:

$$\frac{N+2}{4(N+1)} > \frac{1}{4}.$$

Điều này có nghĩa là ngay cả trong trường hợp lý tưởng nhất, người chơi cũng chỉ có thể lấy được gần $$75\%$$ tổng giá trị của giỏ.

## 2. Chiến lược tối ưu

Một *chiến lược tối ưu* là chiến lược luôn mang lại cho người chơi số điểm lớn nhất có thể với một số $$N$$ cho trước. Về nước đi đầu tiên: **lựa chọn tốt nhất cho bước đi đầu tiên luôn là số nguyên tố lớn nhất $$p_{\max}$$ không vượt quá $$N$$.**

Thật vậy, giả sử một dãy lựa chọn tối ưu là $$m_1, m_2, \dots, m_k$$ và $$m_1$$ không phải là số nguyên tố. Nếu ta thay $$m_1$$ bởi $$p_{\max}$$, thì mọi ước của các số $$m_2, \dots, m_k$$ vẫn còn trong giỏ: vì $$p_{\max}$$ không chia hết cho bất kỳ số nào khác trong giỏ (ngoài $$1$$), và bội số nhỏ nhất của $$p_{\max}$$ là $$2p_{\max}$$ cũng không thể nằm trong giỏ (theo định lý Bertrand–Chebyshev, luôn có một số nguyên tố nằm giữa $$p_{\max}$$ và $$2p_{\max}$$, mâu thuẫn với việc $$p_{\max}$$ là số nguyên tố lớn nhất $$\le N$$). Hơn nữa, vì các số sau đều hợp số nên chúng đều có ước khác $$1$$. Nếu $$m_1$$ là một số nguyên tố nhỏ hơn $$p_{\max}$$, việc thay $$m_1$$ bằng $$p_{\max}$$ vẫn giữ nguyên tính hợp lệ của toàn bộ dãy nước đi sau đó và làm tăng điểm thêm $$p_{\max} - m_1$$.

Từ kết quả này suy ra nếu bản thân $$N$$ là số nguyên tố, thì dãy các lựa chọn tối ưu cho giỏ cỡ $$N$$ cũng giống như cho giỏ cỡ $$N - 1$$, ngoại trừ lượt đầu tiên ta chọn $$N$$ thay vì số nguyên tố lớn nhất nhỏ hơn $$N$$.

## 3. Một chiến lược phán đoán (Heuristic)

Ngoài lựa chọn đầu tiên, dường như không có quy tắc đơn giản nào cho toàn bộ dãy nước đi tối ưu. Trong tình huống như vậy, ta thường dùng một chiến lược *phán đoán* (heuristic).

Do đây là trò chơi tổng không đổi, thước đo lợi nhuận thực sự ở mỗi bước không phải là giá trị số bạn chọn, mà là **hiệu số** giữa số bạn lấy và tổng các ước còn lại của số đó mà người thu thuế nhận được. Một phán đoán tham lam hợp lý là ở mỗi lượt chọn số tối đa hóa hiệu số này.

Tuy nhiên, các thử nghiệm cho thấy phương pháp tham lam đôi khi bỏ qua *“các lựa chọn tự do”* – là những số có thể được chọn trước bước chọn tham lam mà tập các ước người thu thuế nhận được là một tập con thực sự của tập các ước trong bước tham lam đó (và số tự do này không phải là ước của bất kỳ số nào khác trong dãy tham lam về sau).

Ví dụ với $$N = 15$$: ở lượt đầu ta chọn $$13$$ (số nguyên tố lớn nhất). Lựa chọn tham lam tiếp theo là $$15$$ (với các ước còn lại là $$3$$ và $$5$$). Nhưng ta có thể chọn $$9$$ trước (người thu thuế chỉ lấy $$3$$), rồi sau đó vẫn chọn được $$15$$ (người thu thuế lấy $$5$$). Ở đây $$9$$ là một lựa chọn tự do.

Bằng cách quét và chèn các số tự do vào trước mỗi bước chọn tham lam, ta thu được phán đoán **“tham lam cải tiến”**. Dù không phải lúc nào cũng đạt điểm tối ưu tuyệt đối, chiến lược này giúp đánh bại người thu thuế với mọi $$N \le 1000$$ (ngoại trừ $$N = 3$$ chỉ có thể hòa).

## 4. Kết quả tìm kiếm các lựa chọn tối ưu

Tác giả đã sử dụng máy tính để tìm kiếm dãy nước đi tối ưu tuyệt đối cho các giỏ lên đến $$N = 49$$ (chạm giới hạn tính toán của máy tính cá nhân khi đó). Một số phát hiện đáng chú ý:

- Trường hợp người chơi lấy được toàn bộ nửa trên của giỏ (điểm cao nhất tuyệt đối) chỉ xảy ra với $$N = 2, 4, 6$$ và $$10$$. Với $$N = 8$$ và mọi $$N > 10$$, luôn có ít nhất hai số nguyên tố ở nửa trên của giỏ, nên người thu thuế chắc chắn lấy được ít nhất một số trong đó. Với $$N = 10$$, tỉ lệ điểm đạt được là $$40/55 \approx 73\%$$.
- Chiến lược tham lam cải tiến đạt điểm tối ưu tuyệt đối trong khoảng một nửa số trường hợp đã kiểm tra, và trên miền $$N \le 1000$$, nó luôn đưa ra bước đầu tiên tối ưu, luôn thắng (trừ $$N = 3$$ hòa) và mang lại trung bình khoảng $$60\%$$ tổng giá trị của giỏ.
- Các kết quả thử nghiệm cho thấy một đặc điểm thú vị: **lượt chọn thứ hai tối ưu hầu như luôn là số lớn nhất có dạng bình phương của một số nguyên tố** (các ngoại lệ duy nhất tìm thấy dưới $$49$$ là $$N = 8$$ và $$N = 20$$).

## 5. Một số câu hỏi mở

Nhiều câu hỏi về trò chơi Người thu thuế vẫn còn bỏ ngỏ:

1. Liệu phán đoán tham lam có luôn đưa ra lựa chọn đầu tiên tối ưu (tức số nguyên tố lớn nhất) hay không? Điều này đã được kiểm chứng bằng máy tính đến $$N = 500\,000$$ nhưng chưa có chứng minh tổng quát.
2. Có tồn tại một chiến lược chiến thắng đơn giản nào đảm bảo thắng với mọi $$N \ge 4$$ (ngay cả khi không tối ưu) hay không? Chiến lược tham lam cải tiến là một ứng cử viên sáng giá (đã kiểm chứng đến $$N = 1000$$) nhưng vẫn chưa được chứng minh tổng quát.
3. Việc chọn số lớn nhất là bình phương của một số nguyên tố ở bước thứ hai có luôn tối ưu với mọi $$N > 20$$ hay không?
4. Ngoài trường hợp $$N$$ nguyên tố liên hệ với $$N - 1$$, liệu có mối liên hệ hệ thống nào giữa dãy lựa chọn tối ưu cho các giá trị $$N$$ liên tiếp hay không?
