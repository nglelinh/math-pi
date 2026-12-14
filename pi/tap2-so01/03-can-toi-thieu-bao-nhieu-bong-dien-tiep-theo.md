---
layout: pi_article
issue_slug: "tap2-so01"
volume: 2
issue: 1
year: 2018
slug: "can-toi-thieu-bao-nhieu-bong-dien-tiep-theo"
section: "Giải toán cùng bạn"
title: "Cần tối thiểu bao nhiêu bóng điện (tiếp theo)"
author: "Nguyễn Khắc Minh"
pages: "15–18"
lang: vi
permalink: /pi/tap2-so01/can-toi-thieu-bao-nhieu-bong-dien-tiep-theo/
---

Ở phần 1 của bài viết (xem Tạp chí Pi tập 1, số 12, tháng 12.2017, trang 13–17), sau khi trao đổi với bạn đọc về những “mày mò” trên con đường đi tìm lời giải cho bài P84 (Tạp chí Pi tập 1, số 8, tháng 8.2017, trang 19) và trình bày lời giải thu được sau những “mày mò” đó, chúng tôi có trưng cầu bạn đọc ý về một cảm nhận từ lời giải vừa nêu. Đó là, kích thước của bảng ô vuông chỉ ảnh hưởng tới phần tính số ô đen trong bảng; vì thế, bằng cách chỉnh sửa một cách thích hợp các dữ liệu trong công thức tính số ô đen ở lời giải đã trình bày của bài P84, ta sẽ có lời giải cho bài toán khái quát sau:

**Bài toán khái quát.** *Cho các số nguyên dương $$p$$ và $$q$$. Một cánh đồng trồng thanh long có dạng một bảng ô vuông kích thước $$p \times q$$ (bảng có $$p \cdot q$$ ô vuông đơn vị). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Để chiếu sáng cánh đồng về ban đêm, người ta cắm những cái que ở các nút (ở một nút cắm một que), ở đầu mỗi que có treo một bóng điện. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng toàn bộ các ô vuông đơn vị có chung nút mà ở đó có cắm que treo bóng điện ấy.*

*Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?*

Để kiểm chứng cảm nhận nêu trên, hiển nhiên, bạn cần chậm rãi đọc lại lời giải của bài P84, cũng như quá trình “mày mò” đi tới lời giải đó, để hiểu rõ hơn, kĩ hơn về lời giải và những điều ẩn chứa phía sau lời giải ấy. Khi đó, hẳn bạn sẽ thấy các con số 2017 và 2018 không hề “vô can” trong quá trình tìm ra lời giải cho bài P84, mức độ ảnh hưởng của các con số đó tới lời giải của bài toán cũng không đơn giản như đã nêu trong cảm nhận trên. Cụ thể, chính vì tính lẻ của 2017 và tính chẵn của 2018 mà trong quá trình suy xét, giữa cách phân chia bảng $$2016 \times 2018$$ thành các dãy hình vuông $$2 \times 2$$ nằm liên tiếp nhau theo chiều dọc và cách phân chia bảng đó thành các dãy hình vuông $$2 \times 2$$ nằm liên tiếp nhau theo chiều ngang, ta đã chọn cách phân chia theo chiều dọc. Chính vì 2017 là số lẻ nên theo cách suy xét của ta, số bóng điện tối thiểu cần dùng cho mỗi hình chữ nhật $$2017 \times 2$$ là một số chẵn; điều này cùng với phân bố của các bóng điện trong trường hợp tối ưu (theo nghĩa “tiết kiệm bóng điện nhất”) đã tạo cho ta cơ hội phân chia các bóng điện cần có (trong trường hợp tối ưu) thành các cặp, đôi một rời nhau; từ đó mà nảy sinh ra giải pháp tạo ra các ô đen làm “đại diện” cho các cặp bóng điện, làm cơ sở cho việc chỉ ra số bóng điện tối thiểu cần dùng.

Như thế, tính khả dụng của lời giải bài P84 đối với việc giải Bài toán khái quát không như ta đã vội tưởng, mà nó phụ thuộc vào tính chẵn, lẻ của các số nguyên dương $$p, q$$.

Hiển nhiên, lời giải bài P84 cho ta lời giải của Bài toán khái quát, trong trường hợp một trong hai số nguyên dương $$p, q$$ là số lẻ và số còn lại là số chẵn. Hơn nữa, dễ thấy, lời giải bài P84 còn cho ta lời giải của Bài toán khái quát, trong trường hợp cả hai số nguyên dương $$p, q$$ đều là số lẻ. Vì thế, lời giải bài P84 cho ta lời giải của Bài toán khái quát, trong trường hợp trong hai số nguyên dương $$p, q$$ có ít nhất một số lẻ. Nói cách khác, lời giải bài P84 cho ta lời giải của Bài toán sau, gọi là **P84’**:

**Bài P84’.** *Cho các số nguyên dương $$p$$ và $$q$$ mà trong đó có ít nhất một số là số lẻ. Một cánh đồng trồng thanh long có dạng một bảng ô vuông kích thước $$p \times q$$ (bảng có $$p \cdot q$$ ô vuông đơn vị). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Để chiếu sáng cánh đồng về ban đêm, người ta cắm những cái que ở các nút (ở một nút cắm một que), ở đầu mỗi que có treo một bóng điện. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng toàn bộ các ô vuông đơn vị có chung nút mà ở đó có cắm que treo bóng điện ấy.*

*Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?*

**Lời giải.**

Vì trong bài toán đang xét, hàng và cột của bảng có vai trò như nhau nên không mất tổng quát, giả sử $$p$$ là số lẻ.

Tô đen một số ô vuông đơn vị của bảng như ở Hình 1a, nếu $$q$$ là số chẵn, và như ở Hình 1b, nếu $$q$$ là số lẻ.

![Hình 1a (q chẵn)](/public/pi/tap2-so01/figures/bong-dien-hinh1a.svg)

*Hình 1a ($$q$$ chẵn).*

![Hình 1b (q lẻ)](/public/pi/tap2-so01/figures/bong-dien-hinh1b.svg)

*Hình 1b ($$q$$ lẻ).*

Ta sẽ gọi mỗi ô vuông đơn vị được tô đen là một *ô đen*.

Hiển nhiên, do việc chiếu sáng phải không bị ảnh hưởng khi có một bóng điện nào đó bị cháy, nên mỗi ô đen sẽ cần tối thiểu 2 bóng điện đảm bảo việc chiếu sáng. Vì bóng điện chiếu sáng ô đen này không thể chiếu sáng ô đen khác (do không có hai ô đen nào có chung nút) nên số bóng điện tối thiểu cần dùng để chiếu sáng tất cả các ô đen bằng $$2s$$, trong đó $$s$$ là số ô đen. Vì vậy, số bóng điện cần dùng để chiếu sáng toàn bộ cánh đồng không ít hơn $$2s$$.

Dễ thấy,

$$s = \frac{p+1}{2} \cdot \left[\frac{q+1}{2}\right] = \left[\frac{p+1}{2}\right] \cdot \left[\frac{q+1}{2}\right].$$

Do đó, theo trên, số bóng điện cần dùng để chiếu sáng toàn bộ cánh đồng không ít hơn $$2 \cdot \left[\frac{p+1}{2}\right] \cdot \left[\frac{q+1}{2}\right]$$.

Bằng cách bố trí $$2 \cdot \left[\frac{p+1}{2}\right] \cdot \left[\frac{q+1}{2}\right]$$ bóng điện như ở Hình 2a, nếu $$q$$ là số chẵn, và như ở Hình 2b, nếu $$q$$ là số lẻ, toàn bộ cánh đồng (tức, toàn bộ bảng) sẽ được chiếu sáng, kể cả trong trường hợp không may có một bóng điện bị cháy (trong các Hình, mỗi hình tròn nhỏ thể hiện một bóng điện).

![Hình 2a (q chẵn)](/public/pi/tap2-so01/figures/bong-dien-hinh2a.svg)

*Hình 2a ($$q$$ chẵn).*

![Hình 2b (q lẻ)](/public/pi/tap2-so01/figures/bong-dien-hinh2b.svg)

*Hình 2b ($$q$$ lẻ).*

Vậy, số bóng điện tối thiểu cần dùng để chiếu sáng toàn bộ cánh đồng theo yêu cầu đề bài là

$$2 \cdot \left[\frac{p+1}{2}\right] \cdot \left[\frac{q+1}{2}\right] \text{ (bóng)}.$$

Như vậy, để giải Bài toán khái quát, ta chỉ còn phải xét trường hợp cả hai số nguyên dương $$p, q$$ đều là số chẵn. Nói cách khác, ta cần tìm lời giải cho bài toán sau, gọi là **P84’’**:

**Bài P84’’.** *Cho các số nguyên dương chẵn $$p$$ và $$q$$. Một cánh đồng trồng thanh long có dạng một bảng ô vuông kích thước $$p \times q$$ (bảng có $$p \cdot q$$ ô vuông đơn vị). Ta gọi mỗi đỉnh của mỗi ô vuông đơn vị là một nút. Để chiếu sáng cánh đồng về ban đêm, người ta cắm những cái que ở các nút (ở một nút cắm một que), ở đầu mỗi que có treo một bóng điện. Biết rằng mỗi bóng điện chỉ có thể chiếu sáng toàn bộ các ô vuông đơn vị có chung nút mà ở đó có cắm que treo bóng điện ấy.*

*Hỏi cần dùng tối thiểu bao nhiêu bóng điện để có thể chiếu sáng toàn bộ cánh đồng, kể cả trong trường hợp không may có một bóng điện bị cháy?*

Rõ ràng, các ô đen được tạo ra theo cách ở lời giải bài P84’ đã không còn hữu dụng trong việc tìm ra đánh giá thỏa đáng cho số bóng điện tối thiểu cần dùng ở bài toán này. Hơn nữa, đối với tình huống đang xét, phương án bố trí các bóng điện như ở lời giải bài P84’ (và cũng là ở lời giải bài P84) không hẳn là phương án tiết kiệm bóng điện nhất (bạn có thể thấy điều này qua những thông tin thu được trong quá trình mày mò tìm lời giải cho bài P84). Như thế, bước chuyển từ bài P84 sang bài P84’’ là một bước khái quát đáng kể.

Thủy chung (vì chưa thấy lí do để phải thay đổi) với ý tưởng “tạo ra các vùng ‘đen’, để từ đánh giá về số bóng điện tối thiểu cần dùng ở các vùng đó, đưa ra đánh giá về số bóng điện tối thiểu cần dùng cho toàn bảng”, ta sẽ đi tìm một phương án bố trí tối ưu các bóng điện; từ đó, tìm cách tạo ra các vùng “đen” thích hợp.

Với định hướng trên, bằng các suy xét như khi đi tìm lời giải cho bài P84, bạn có thể tìm ra lời giải dưới đây cho bài P84’’ (bạn hãy tự làm rõ các suy xét này nha).

**Lời giải bài P84’’.**

Vì trong bài toán đang xét, hàng và cột của bảng có vai trò như nhau nên không mất tổng quát, giả sử $$p \le q$$.

Tô đen một số ô vuông đơn vị của bảng theo cách sau:

– Phân chia bảng đã cho thành $$\frac{p}{2}$$ hình chữ nhật $$2 \times q$$.

– Với mỗi $$k \in \{1; 2; \dots; \frac{p}{2}\}$$, tô đen một số ô vuông đơn vị của hình chữ nhật thứ $$k$$ (kể từ dưới lên trên) như ở Hình 3 dưới đây:

![Hình 3](/public/pi/tap2-so01/figures/bong-dien-hinh3.svg)

*Hình 3.*

Ta gọi mỗi hình

![Hình thước thợ](/public/pi/tap2-so01/figures/bong-dien-thuoc-tho.svg)

là một *hình thước thợ*.

Gọi mỗi hình thước thợ được tô đen là một *hình thước thợ đen*; gọi mỗi ô vuông đơn vị được tô đen và không thuộc hình thước thợ đen là một *ô đen*. Hình thước thợ đen và ô đen được gọi chung là *vùng đen*.

Do việc chiếu sáng phải không bị ảnh hưởng khi có một bóng điện nào đó bị cháy, nên mỗi hình thước thợ đen sẽ cần tối thiểu 3 bóng điện (dễ thấy), mỗi ô đen sẽ cần tối thiểu 2 bóng điện.

Vì bóng điện chiếu sáng vùng đen này không thể chiếu sáng vùng đen khác (do không có hai vùng đen nào có chung nút) nên số bóng điện tối thiểu cần dùng để chiếu sáng tất cả các vùng đen bằng $$3m + 2n$$, trong đó $$m$$ là số hình thước thợ đen trong toàn bảng và $$n$$ là số ô đen trong toàn bảng. Vì vậy, số bóng điện cần dùng để chiếu sáng toàn bộ cánh đồng không ít hơn $$3m + 2n$$.

Dễ thấy, ta có

$$m = \frac{p}{2} \quad \text{và} \quad n = \frac{q}{2} \cdot \frac{p}{2} - \frac{p}{2}.$$

Do đó

$$3m + 2n = \frac{pq}{2} + \frac{p}{2} = \frac{1}{2}(pq + p).$$

Bằng cách bố trí $$\frac{1}{2}(pq + p)$$ bóng điện như ở Hình 4, toàn bộ cánh đồng (tức, toàn bộ bảng) sẽ được chiếu sáng, kể cả trong trường hợp không may có một bóng điện bị cháy (trong Hình, mỗi hình tròn nhỏ thể hiện một bóng điện).

![Hình 4](/public/pi/tap2-so01/figures/bong-dien-hinh4.svg)

*Hình 4.*

Vậy, tóm lại, với lưu ý tới giả sử $$p \le q$$, ta có số bóng điện tối thiểu cần dùng để chiếu sáng toàn bộ cánh đồng (tức, toàn bảng $$p \times q$$) theo yêu cầu của đề bài là:

$$\frac{1}{2}(pq + p) = \frac{1}{2}(pq + \min\{p, q\}).$$

Bài P84’’ được giải và do đó, Bài toán khái quát được giải quyết trọn vẹn.

---

**ĐÍNH CHÍNH**

Tạp chí Pi tập 1, số 12, tháng 12.2017, trang 16, cột trái, các dòng từ 19 đến 22 trên xuống:

+ Đã in: thì khẳng định từ số bóng điện tối thiểu cần dùng cho một hình chữ nhật $$2017 \times 2$$ có thể đưa ra đánh giá cho số bóng tối thiểu cần dùng cho toàn bảng lại còn khó hơn!

+ Nay sửa thành: thì khẳng định số bóng điện tối thiểu cần dùng cho một hình chữ nhật $$2017 \times 2$$ bằng các lập luận toán học chặt chẽ đã khó, khẳng định từ số bóng điện tối thiểu cần dùng cho một hình chữ nhật $$2017 \times 2$$ có thể đưa ra đánh giá cho số bóng tối thiểu cần dùng cho toàn bảng lại còn khó hơn!

*Chân thành cáo lỗi cùng bạn đọc.*
