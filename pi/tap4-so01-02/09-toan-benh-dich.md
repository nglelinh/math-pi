---
layout: pi_article
issue_slug: "tap4-so01-02"
volume: 4
issue: "1-2"
year: 2020
slug: "toan-benh-dich"
section: "Quán Toán"
title: "Toán bệnh dịch"
author: "Vũ Hà Văn"
pages: "53–54"
lang: vi
permalink: /pi/tap4-so01-02/toan-benh-dich/
---

Mô hình toán học cho bệnh dịch thì có nhiều. Dĩ nhiên, mô hình nào cũng chỉ phản ánh một phần sự thật, và trong điều kiện nào ứng dụng mô hình nào là cả một môn khoa học phức tạp. Dưới đây là mô hình rất cơ bản của Kermack và McKendrick, tìm ra từ gần một thế kỷ trước [1].

Trong mô hình này, tổng dân số được chia làm 3 cụm: cụm chưa mắc bệnh, cụm đang mắc bệnh (và có thể gây nhiễm), cụm đã mắc bệnh (đã khỏi hoặc chết, không có khả năng gây nhiễm). Ta gọi ba tập hợp này là *Khỏe* ($$K$$), *Ốm* ($$O$$) và *Xong* ($$X$$).

Số người của từng tập hợp thay đổi theo từng ngày, ta gọi $$K(t)$$ là số người khỏe của ngày thứ $$t$$. Tổng số người trong vùng không thay đổi:

$$N = K(0) + O(0) + X(0) = K(t) + O(t) + X(t).$$

Diễn biến của dịch bệnh như sau. Hàng ngày, một số người ở cụm $$K$$ sẽ vào cụm $$O$$, và một số khác từ cụm $$O$$ sẽ vào cụm $$X$$. Như vậy số người Khỏe luôn giảm xuống và số người Xong luôn tăng lên. Số người Ốm có thể tăng có thể giảm.

Để viết các quan hệ này một cách tường minh, có hai hằng số ta cần quan tâm: $$b$$ là tỷ lệ gây bệnh và $$c$$ là tỷ lệ khỏi bệnh.

Nói một cách nôm na, $$b$$ là số người một người ốm có thể làm lây nhiễm trong một ngày. Chẳng hạn một ngày một người trung bình gặp 10 người khác, nhưng tỷ lệ lây nhiễm khi gặp là $$0{,}4$$, thì $$b = 4$$. Vì ngày $$t$$ có $$O(t)$$ người bệnh, nên số người bị lây nhiễm do họ gây ra là $$b O(t)$$. Nhưng vì trong số người này có thể có những người bản thân cũng đang bị bệnh, hay đã bị và khỏi rồi, nên thực sự số nạn nhân mới sẽ là $$b O(t) K(t) / N$$.

Ngoài ra, $$c$$ là tỷ lệ "xong" trong một ngày, trong số $$O(t)$$ người bệnh, sẽ có $$c O(t)$$ người chuyển sang tập $$X$$. Như vậy ta có 3 phương trình sau:

$$\begin{aligned}
K(t + 1) &= K(t) - \frac{b K(t) O(t)}{N} \\
O(t + 1) &= O(t) + \frac{b K(t) O(t)}{N} - c O(t) \\
X(t + 1) &= X(t) + c O(t).
\end{aligned}$$

Điểm mấu chốt ở đây là phương trình ở giữa có thể viết lại dưới dạng:

$$O(t + 1) - O(t) = \frac{b K(t) O(t)}{N} - c O(t).$$

Vế phải sẽ âm nếu $$\frac{b K(t)}{N} < c$$, hay $$\frac{K(t)}{N} < \frac{c}{b}$$.

Giá trị $$r = \frac{c}{b}$$ vì vậy rất quan trọng. Ta có thể rút ra ngay vài quan sát thú vị:

(1) Trong ngày đầu tiên, chỉ có vài người bị bệnh và tập $$X$$ là rỗng, nên $$K(0)/N$$ xấp xỉ $$1$$. Nếu $$c/b > 1$$, thì dịch bệnh sẽ không xảy ra. Điều này tương đối trực quan: $$c/b > 1$$ có nghĩa tỷ lệ khỏi bệnh lớn hơn tỷ lệ mắc bệnh (tức là khỏi nhanh hơn ốm), nên bệnh phải tắt rất nhanh.

(2) Vì $$K(t)$$ luôn giảm, nên đến một lúc nào đó $$K(t)/N$$ phải nhỏ hơn $$r = c/b$$. Từ điểm đó trở đi, số người bị ốm sẽ giảm xuống hàng ngày, và bệnh dịch tắt dần. Bệnh tắt hẳn ở ngày $$T$$ khi $$O(T) = 0$$.

(3) Tiêm chủng là một phương pháp giảm tỷ lệ $$K(t)/N$$. Chú ý rằng khi có tiêm chủng, số nạn nhân mới sẽ không là $$b O(t) K(t)/N$$ nữa mà là $$b O(t)(K(t) - M(t))/N$$, khi $$M(t)$$ là số người trong tập Khỏe đã được tiêm. Điểm thú vị ở đây là để dập tắt bệnh dịch (làm tỷ lệ $$K(t)/N$$ giảm xuống mức cần thiết), không cần tiêm tất cả mọi người. Tất nhiên tiêm càng nhiều thì bệnh tắt càng nhanh, hay $$T$$ càng nhỏ đi.

(4) Việc cách ly người ốm khỏi người khỏe cũng giảm số nạn nhân $$b O(t) K(t)/N$$, bởi khi đó $$K(t)$$ sẽ được thay bằng một tập nhỏ hơn.

Các giá trị $$K(t), O(t), X(t)$$ có thể tính được, nếu ta biết các giá trị ban đầu $$K(0), O(0), X(0)$$ và các hằng số $$b$$ và $$c$$. Nếu viết hệ phương trình trên dưới dạng phương trình vi phân,

$$\begin{aligned}
\frac{\mathrm{d}K}{\mathrm{d}t} &= -\frac{b K O}{N} \\
\frac{\mathrm{d}O}{\mathrm{d}t} &= \frac{b K O}{N} - c O \\
\frac{\mathrm{d}X}{\mathrm{d}t} &= c O
\end{aligned}$$

thì có thể tính được công thức chính xác cho các hàm $$K, O, X$$.

Mô hình trên là mô hình cơ bản nhất, trong thực tế, thường tình hình phức tạp hơn.

(A) Có nhiều biến khác, như số trẻ con sinh ra, hay số người được tiêm thuốc hàng ngày, một số người đã ốm và khỏi có thể bị ốm lại v.v. Về nguyên lý toán học, thì giải quyết không khó lắm, chỉ cần sửa lại và mở rộng hệ phương trình để mô tả quan hệ của các biến mới này. Dĩ nhiên các hằng số như $$b$$ và $$c$$ cũng nhiều thêm lên. Chẳng hạn nếu một số người đã mắc bệnh rồi khỏi có thể bị lại, thì cần đo tỷ lệ của tập này trong tập $$X$$, và tập $$X$$ cũng được bổ sung hàng ngày bởi những người này. Hệ phương trình vi phân với không quá nhiều biến có thể giải được khá chính xác bằng máy tính. (Giải như thế nào lại là một vấn đề thú vị sẽ bàn lúc khác).

(B) Các biến $$K, O, X$$, thậm chí cả hằng số $$b, c$$, v.v. thực ra là các biến ngẫu nhiên. Để chính xác về mặt toán học, các kết luận rút ra được đều mang tính xác suất. Việc phân tích các phương trình vi phân với biến ngẫu nhiên cũng khó hơn.

(C) Và cuối cùng, như đã nói đầu bài, việc mô hình hóa phù hợp với thực tế đến mức nào khó đánh giá trước được. Chẳng hạn mô hình trên có vẻ hợp với một tỉnh mà mọi người sinh hoạt khá đồng đều. Nhưng nếu trong một tỉnh có nhiều huyện, và thói quen sinh hoạt các huyện rất khác nhau và sự lưu thông tương tác giữa các huyện cũng khác nhau thì vấn đề có thể phức tạp hơn.

---

[1] W. O. Kermack, A. G. McKendrick, "A Contribution to the Mathematical Theory of Epidemics", *Proceedings of the Royal Society of London. Series A*, Vol. 115, (1927), pp. 700–721.
