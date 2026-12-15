---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "13-goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "55-56"
lang: vi
permalink: /pi/tap7-so10/13-goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán học trẻ của Áo năm $$2022$$ đăng trong số báo $$6/2022$$.

### OC43

Người ta muốn lát kín một bảng ô vuông kích thước $$2 \times 13$$ ($$2$$ hàng, $$13$$ cột) bằng các tấm bìa kích thước $$1 \times 2$$ và $$1 \times 3$$ sao cho các tấm bìa không được chồng lên nhau hay phủ ra ngoài bảng. Có bao nhiêu cách lát nếu ta được phép xoay các tấm bìa nhưng cạnh dài của tất cả các tấm đều phải song song với nhau? (số lượng mỗi tấm không hạn chế).

*Lời giải.* Theo giả thiết trong đầu bài, ta chỉ cần xét $$2$$ trường hợp:

- **Trường hợp 1:** các tấm bìa đều xếp thẳng đứng. Như vậy chỉ có thể dùng các tấm $$1 \times 2$$ và trường hợp này chỉ có đúng $$1$$ cách lát.
- **Trường hợp 2:** các tấm bìa đều xếp nằm ngang. Trước tiên ta đếm số cách lát một hàng ngang gồm $$13$$ ô vuông. Gọi $$x$$ là số tấm độ dài $$2$$ và $$y$$ là số tấm độ dài $$3$$ thì $$2x + 3y = 13$$. Ta dễ dàng thấy phương trình có $$2$$ nghiệm nguyên không âm là $$(x, y) = (2, 3)$$ và $$(x, y) = (5, 1)$$. Với trường hợp $$(x, y) = (2, 3)$$ ta có $$5$$ tấm và một cách lát sẽ được xác định duy nhất bởi thứ tự các tấm trên hàng ngang. Như vậy trong trường hợp này, số cách lát bằng số cách chọn ra $$2$$ vị trí đặt các tấm $$1 \times 2$$ trong $$5$$ vị trí và bằng $$\binom{5}{2} = 10$$. Lý luận tương tự, trường hợp $$(x, y) = (5, 1)$$ có $$\binom{6}{5} = 6$$ cách lát. Tổng cộng ta có $$16$$ cách lát một hàng ngang. Do đó, theo quy tắc nhân, trong trường hợp 2 ta có $$16^2 = 256$$ cách lát.

Tổng cộng cả hai trường hợp, ta nhận được đáp số là $$257$$ cách lát thỏa mãn yêu cầu trong bài.

### OC44

Cho đoạn thẳng $$AB$$ với trung điểm $$M$$. Dựng nửa đường tròn tâm $$M$$, đường kính $$AB$$. Cho $$P$$ là một điểm trên nửa đường tròn ($$P$$ khác với $$A, B$$) và $$Q$$ là trung điểm của cung $$AP$$. Gọi giao điểm của đường thẳng $$BP$$ với đường thẳng đi qua $$M$$ song song $$PQ$$ là $$S$$. Chứng minh rằng $$PM = PS$$.

*Lời giải.*

![Hình bài OC44](/public/pi/tap7-so10/figures/fig-13-oc44.svg)

Vì $$Q$$ là trung điểm của cung $$AP$$ nên $$MQ$$ vuông góc với $$AP$$. Vì đường thẳng $$BP$$ cũng vuông góc với $$AP$$, nên suy ra rằng hai đường thẳng $$MQ$$ và $$BP$$ song song với nhau. Hơn nữa, theo giả thiết $$MS$$ và $$PQ$$ song song với nhau nên tứ giác $$MSPQ$$ là hình bình hành. Do đó $$PS = QM = PM$$, vì $$QM, PM$$ là bán kính đường tròn. Ta nhận được điều phải chứng minh.

### OC45

Tìm tất cả các số nguyên tố $$p, q$$ và $$r$$ thỏa mãn $$p + q^2 = r^4$$.

*Lời giải.* Ta có thể viết lại đẳng thức trong đầu bài dưới dạng $$p = r^4 - q^2 = (r^2 - q)(r^2 + q)$$. Vì $$p$$ là số nguyên tố nên từ đẳng thức trên ta suy ra $$r^2 - q = 1$$ và $$r^2 + q = p$$. Từ $$r^2 - q = 1$$ ta có $$q = r^2 - 1 = (r - 1)(r + 1)$$. Vì $$q$$ là số nguyên tố nên ta lại có $$r - 1 = 1$$ hay $$r = 2$$ và $$q = 3$$. Do $$r^2 + q = p$$ ta có $$p = 7$$.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong cuộc thi Cúp Toán học Châu Âu năm $$2022$$. Đây là một cuộc thi toán dành cho học sinh THPT và cuối cấp THCS được tổ chức bởi Hiệp hội Tài năng Toán học Trẻ mang tên Marin Getaldić của Croatia.

### OC52

Tìm tất cả các số nguyên dương $$n$$ thỏa mãn: tồn tại ba ước dương $$a, b, c$$ của $$n$$, với $$a > b > c$$, sao cho ba số $$a^2 - b^2, b^2 - c^2, a^2 - c^2$$ cũng là các ước của $$n$$.

### OC53

Cho tam giác nhọn $$ABC$$ với $$BC < AC$$. Giả sử đường tròn $$\tau$$ nội tiếp tam giác $$ABC$$ có tâm $$I$$ và tiếp xúc với $$BC, AC$$ lần lượt tại $$D, E$$. Lấy điểm $$M$$ nằm trên đường tròn $$\tau$$ sao cho $$BM$$ song song với $$DE$$ và hai điểm $$M, B$$ nằm về cùng một phía của đường phân giác góc $$BCA$$. Gọi $$F$$ và $$H$$ lần lượt là giao điểm (khác $$M$$) của $$\tau$$ với $$BM$$ và $$CM$$. Gọi $$J$$ là một điểm trên đường thẳng $$AC$$ sao cho $$JM$$ song song với $$EH$$. Gọi $$K$$ là giao điểm (khác $$F$$) của $$JF$$ với $$\tau$$. Chứng minh hai đường thẳng $$ME$$ và $$KH$$ song song.

### OC54

Cho $$n \ge 3$$ là số nguyên dương. Alice và Bob chơi một trò chơi trong đó họ thay phiên nhau tô màu các đỉnh của đa giác đều $$n$$ cạnh. Alice đi đầu tiên. Cả hai người chơi bắt đầu trò chơi với $$0$$ điểm. Trong mỗi lượt, người chơi chọn một đỉnh $$V$$ chưa được tô màu và tô màu nó. Sau đó, họ cộng $$k$$ điểm vào tổng số điểm của mình, trong đó $$k$$ là số đỉnh nằm cạnh $$V$$ đã được tô màu. (Như vậy, $$k$$ sẽ có giá trị $$0, 1$$ hoặc $$2$$.) Trò chơi kết thúc khi tất cả các đỉnh đã được tô màu và người chơi nào có nhiều điểm hơn sẽ thắng. Xác định người chơi nào có chiến lược để luôn chiến thắng.
