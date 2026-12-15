---
layout: pi_article
issue_slug: "tap7-so05"
volume: 7
issue: "5"
year: 2023
slug: "bai-toan-thap-ha-noi"
section: "Quán Toán"
title: "Bài toán tháp Hà Nội"
author: "Hà Huy Khoái"
pages: "10–11"
lang: vi
permalink: /pi/tap7-so05/bai-toan-thap-ha-noi/
---

*Hà Huy Khoái*

Trò chơi “Tháp Hà Nội”, xếp những miếng gỗ trên ba chiếc cọc, đã rất quen thuộc với các bạn nhỏ Việt Nam cũng như nhiều bạn nhỏ trên thế giới. Thật là tuyệt vời khi một trò chơi nổi tiếng trên thế giới lại có tên liên quan đến thủ đô của nước ta đúng không. Các bạn đã biết về xuất xứ cùng với nhiều điều thú vị xung quanh bài toán “Tháp Hà Nội” chưa? Chúng ta hãy cùng ngược dòng thời gian để tìm hiểu qua bài viết dưới đây nhé.

Năm 1883, Eduard Lucas (Claus) công bố bức tranh quảng cáo “Tháp Hà Nội – trò chơi thực sự nát óc xứ Annam”.

Một năm sau, Lucas viết bài “Tháp Hà Nội, trò chơi toán học” đăng ở tạp chí *Science et Nature*, số 1 (1884) tr. 127 – 128. Có thể xem đó ngày khai sinh của “Bài toán Tháp Hà Nội”, một trong những bài toán nổi tiếng của toán học. Cho đến ngày nay, vẫn còn rất nhiều công trình nghiên cứu về bài toán tháp Hà Nội và những mở rộng của nó, vẫn còn nhiều giả thuyết đang chờ câu trả lời.

Bức ảnh chụp từ hiện vật trưng bày trong *Musée des arts et métiers – Cnam Paris* (Bảo tàng nghệ thuật và thủ công Paris) cho thấy:

Ta có ba cái cọc, và $$8$$ cái đĩa với kích thước khác nhau đôi một. Bài toán đặt ra là di chuyển toàn bộ $$8$$ cái đĩa sang một cọc khác sao cho vẫn giữ được thứ tự các đĩa với bán kính lớn dần từ trên xuống dưới. Quy tắc chuyển: mỗi lần chỉ được chuyển một đĩa và không bao giờ được đặt một đĩa lên đĩa khác có bán kính nhỏ hơn. Điều này có thể làm được nhờ sử dụng cọc “trung gian”.

Các bạn thử hình dung xem ta sẽ cần làm bao nhiêu phép chuyển đĩa?

Trước hết, ta thử làm bài toán dễ hơn: trên cọc chỉ có $$2$$ đĩa. Rõ ràng chỉ cần chuyển đĩa nhỏ sang cọc trung gian, đĩa lớn sang cọc còn lại, rồi chuyển đĩa nhỏ lên cọc đó. Số bước chuyển là $$3$$.

Nếu có $$3$$ đĩa trên cọc thì sao? Giả sử các đĩa đang ở cọc $$A$$, và ta cần chuyển sang cọc $$C$$. Ta chuyển hai đĩa trên cùng sang cọc trung gian $$B$$, rồi chuyển đĩa to nhất sang cọc $$C$$. Sau đó chỉ cần chuyển hai đĩa từ cọc $$B$$ sang cọc $$C$$. Phương pháp chuyển $$2$$ đĩa từ cọc này sang cọc khác thì ta đã biết. Như vậy, số phép chuyển phải làm khi có $$3$$ đĩa bằng $$2$$ lần số phép chuyển khi có $$2$$ đĩa, cộng thêm $$1$$ phép chuyển (đĩa to nhất).

Như vậy, số bước chuyển cần thiết của $$3$$ đĩa là: $$2 \times 3 + 1 = 7$$. Bằng quy nạp, dễ chứng minh nếu $$N$$ là số phép chuyển khi có $$n$$ đĩa thì với $$(n + 1)$$ đĩa, ta có thể thực hiện nhiệm vụ với $$(2N + 1)$$ phép chuyển. Từ đó, dễ suy ra, nhiệm vụ đặt ra trong bài toán Tháp Hà Nội với $$n$$ đĩa có thể thực hiện với $$2^n - 1$$ phép chuyển.

Có thể chứng minh $$2^n - 1$$ là số phép dịch chuyển tối thiểu cần thiết, nghĩa là không có cách gì thực hiện nhiệm vụ với số phép dịch chuyển ít hơn.

Người ta cho rằng, bài toán Tháp Hà Nội lấy ý tưởng từ câu chuyện cổ Ấn Độ sau đây. “Trong ngôi đền vĩ đại ở Benares, bên dưới mái vòm đánh dấu trung tâm thế giới, người ta đặt một chiếc đĩa bằng đồng, trên đó gắn cố định ba chiếc cọc kim cương, mỗi chiếc cao một mét và dày như thân của một con ong. Trên một trong những chiếc cọc kim cương đó, vào buổi sáng tạo, Thượng Đế đặt $$64$$ chiếc đĩa bằng vàng nguyên chất, theo thứ tự to dần từ trên xuống dưới. Ngày đêm không ngừng, những con quỷ chuyển các đĩa từ cọc kim cương này sang cọc kim cương khác theo nguyên tắc không được di chuyển nhiều hơn một đĩa cùng một lúc, và không được đặt đĩa nào lên trên cái nhỏ hơn nó. Khi $$64$$ chiếc đĩa được chuyển xong thì tiếng sét sẽ nổ ra, và thế giới tan biến”.

Những suy luận trên đây chỉ ra rằng, số phép dịch chuyển mà lũ quỷ phải làm ít nhất là

$$2^{64} - 1 = 18\,446\,744\,073\,709\,551\,615.$$

Giả sử lũ quỷ rất thạo “thuật toán dịch chuyển”, và mỗi giây chúng chuyển được một đĩa, thì phải mất khoảng $$585$$ tỷ năm. Có lẽ dù không có lũ quỷ, trái đất của chúng ta cũng không tồn tại được lâu đến thế!

Từ sau khi ra đời, bài toán Tháp Hà Nội nhận được sự quan tâm lớn của các nhà toán học và những người làm... đồ chơi. Rất nhiều phiên bản của bài toán Tháp Hà Nội xuất hiện, chẳng hạn như số cọc lớn hơn $$3$$, hoặc cách chơi có thay đổi. Cho đến ngày nay, Tháp Hà Nội và những biến thể của nó vẫn là bài toán quan trọng trong toán học rời rạc, lý thuyết đồ thị, khoa học máy tính, và tôpô (chẳng hạn, bài toán về đường cong tự cắt tại mọi điểm của nó!). Thậm chí, Tháp Hà Nội còn có ứng dụng rộng rãi trong nghiên cứu tâm lý học!

Người ta cho rằng, sở dĩ bài toán Tháp Hà Nội lôi cuốn được nhiều thế hệ các nhà toán học vì nó chứa đựng những yếu tố làm nên sức hấp dẫn của Toán học: đẹp, thú vị, hữu ích, và bất ngờ.
