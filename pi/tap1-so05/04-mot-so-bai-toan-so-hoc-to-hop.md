---
layout: pi_article
issue_slug: "tap1-so05"
volume: 1
issue: 5
year: 2017
slug: mot-so-bai-toan-so-hoc-to-hop
section: "Giải toán cùng bạn"
title: "Một số bài toán Số học - Tổ hợp (tiếp theo và hết)"
author: "Hà Huy Khoái"
pages: "17–19"
lang: vi
permalink: /pi/tap1-so05/mot-so-bai-toan-so-hoc-to-hop/
---

## 5. Trò chơi

**Bài toán 10.** Trên bàn có $$n > 1$$ que diêm. Có hai người luân phiên nhau lấy diêm ở trên bàn. Người lấy diêm ở lượt đầu tiên không được lấy quá $$n - 1$$ que; từ lượt thứ hai, mỗi người, đến lượt mình, được lấy một số que diêm tùy ý, không vượt quá số que diêm mà người kia vừa lấy ở lượt ngay trước. Người lấy được que diêm cuối cùng trên bàn được xem là người thắng cuộc và người còn lại bị coi là thua cuộc. Tìm tất cả các số $$n$$ sao cho người lấy diêm ở lượt đầu tiên có chiến lược thắng cuộc.

**Phân tích - Lời giải**

Để cho tiện, ta gọi hai người chơi là $$A, B$$ và $$A$$ là người lấy diêm ở lượt đầu tiên.

Dễ thấy rằng nếu $$n$$ là số lẻ thì $$A$$ chắc chắn thắng cuộc, bằng cách ở lượt đầu tiên, $$A$$ chỉ lấy một que diêm, vì khi đó, ở những lượt tiếp theo, mỗi người sẽ chỉ được lấy một que diêm.

Xét trường hợp $$n$$ là số chẵn. Rõ ràng, trong quá trình lấy diêm, người đầu tiên thực hiện việc lấy một số lẻ que diêm sẽ thua cuộc, vì khi đó sẽ giúp cho người kia "bắt đầu" cuộc chơi với một số lẻ que diêm có trên bàn và do đó, theo trường hợp đã xét ở trên, người này sẽ có cách lấy diêm để thắng cuộc. Vì thế, nếu muốn thắng, mỗi người đều phải lấy một số chẵn que diêm ở lượt của mình. Như vậy, có thể hình dung các que diêm được gắn thành từng cặp, và mỗi người, ở lượt của mình, sẽ lấy một số cặp nào đó.

1/ Nếu chỉ có một cặp ($$n = 2$$): $$A$$ sẽ thua, vì chỉ được lấy một que diêm ở lượt của mình.

2/ Nếu số cặp là số lẻ lớn hơn $$1$$ ($$n \equiv 2 \pmod{4}$$): ta trở về trường hợp $$n$$ lẻ (vì các que diêm đã được gắn thành cặp), và do đó $$A$$ là người thắng cuộc.

3/ Nếu số cặp là số chẵn ($$n \equiv 0 \pmod{4}$$): muốn thắng cuộc, mỗi người đều phải lấy một số chẵn cặp ở lượt của mình (vì nếu ngược lại thì ta trở về trường hợp 2/). Do đó, có thể hình dung các que diêm được gắn thành từng nhóm $$4$$ que. Tương tự trường hợp 1/ và 2/, ta thấy: nếu số nhóm bằng $$1$$ ($$n = 4$$) thì $$A$$ sẽ thua, nếu số nhóm là số lẻ lớn hơn $$1$$ ($$n \equiv 4 \pmod{8}$$) thì $$A$$ là người thắng cuộc. Nếu số nhóm là số chẵn ($$n \equiv 0 \pmod{8}$$), ta lại gắn các que diêm thành từng nhóm $$8$$ que, ...

Quá trình lập luận ở trên cho thấy, $$A$$ có chiến lược thắng khi và chỉ khi $$n$$ không phải là một lũy thừa của $$2$$ ($$n \neq 2^k$$).

Trên đây là một bài toán trò chơi với lời giải đơn giản. Dưới đây, chúng ta sẽ xem xét một bài toán trò chơi mang tính bao quát cao, theo nghĩa lời giải của nó hội tụ tương đối đầy đủ những khái niệm, vấn đề thường gặp trong các bài toán trò chơi. Ngoài ra, chúng ta lại một lần nữa thấy sự hiện diện của "tỷ số vàng".

**Bài toán 11.** Cho hai đống đá, một đống có $$a$$ hòn và một đống có $$b$$ hòn. Hai người chơi, $$A$$ và $$B$$, luân phiên nhau lấy đá từ các đống đó. Mỗi người, ở lượt của mình, được lấy một số tùy ý (lớn hơn $$0$$) hòn đá từ một trong hai đống, hoặc lấy từ mỗi đống số (lớn hơn $$0$$) hòn đá như nhau. Người lấy được hòn đá cuối cùng là người thắng cuộc. Biết rằng, $$A$$ là người đầu tiên thực hiện việc lấy đá. Tìm tất cả các cặp số nguyên dương $$(a, b)$$ sao cho $$B$$ có chiến lược thắng.

**Phân tích - Lời giải**

Việc cho phép lấy hoặc một số đá tùy ý từ một trong hai đống, hoặc lấy số đá như nhau từ mỗi đống gợi cho ta hình ảnh: số đá trong hai đống sẽ giảm hoặc theo chiều ngang, hoặc theo chiều dọc, hoặc theo đường chéo. Để mô tả tình huống đó, ta dùng một đồ thị (graph) có hướng.

Xét một đồ thị $$G$$ mà các đỉnh là các điểm có tọa độ nguyên không âm trên mặt phẳng tọa độ, các cạnh (có hướng) là những mũi tên nối hai điểm, nằm trên những đường thẳng song song với các trục tọa độ và trên những đường song song với đường thẳng $$y = x$$; các mũi tên có hướng từ phải sang trái hoặc từ trên xuống dưới. Với bài toán có hai đống đá với số đá là $$a, b$$, ta có mỗi quá trình chơi là một đường đi (có hướng) hữu hạn trong $$G$$, với đỉnh xuất phát là điểm có tọa độ $$(a, b)$$ (do trong quá trình chơi, mỗi người, đến lượt mình, sẽ xuất phát từ đỉnh đối thủ vừa đến, đi theo một cạnh để đến một đỉnh mới của $$G$$ và nếu người chơi đi từ đỉnh $$(x, y)$$ đến đỉnh $$(x', y')$$ thì $$x' + y' < x + y$$). Người chiến thắng là người đến được đỉnh $$(0, 0)$$.

Dễ thấy, cặp số nguyên dương $$(a, b)$$ thỏa mãn bài ra khi và chỉ khi đỉnh $$(a, b)$$ của $$G$$ là một *vị trí thắng*, theo định nghĩa sau:

**Định nghĩa 1.** Ta gọi đỉnh $$(x, y)$$ của $$G$$ là một *vị trí thắng* nếu người chơi nào, ở lượt đi của mình, đến được đỉnh đó thì người ấy sẽ có cách đến được đỉnh $$(0, 0)$$, không phụ thuộc cách đi của đối thủ.

Như vậy, bài toán đặt ra là tìm tập hợp các vị trí thắng.

Quy ước, nói đỉnh $$(x, y)$$ kề với đỉnh $$(x', y')$$ nếu $$(x, y)$$ là đỉnh đầu và $$(x', y')$$ là đỉnh cuối của một cạnh.

**Định nghĩa 2.** Giả sử $$R$$ là một tập hợp một số đỉnh nào đó của $$G$$.

Tập hợp $$R$$ được gọi là *ổn định trong* nếu mỗi đỉnh thuộc $$R$$ không kề với bất kì đỉnh nào khác cũng thuộc $$R$$ và mỗi đỉnh thuộc $$R$$ đều kề với ít nhất một đỉnh không thuộc $$R$$.

Tập hợp $$R$$ được gọi là *ổn định ngoài* nếu mỗi đỉnh không thuộc $$R$$ đều kề với ít nhất một đỉnh thuộc $$R$$.

Tập hợp $$R$$ vừa ổn định trong, vừa ổn định ngoài được gọi là một *lời giải*.

![Tập hợp các đỉnh đậm là một lời giải](/public/pi/tap1-so05/figures/graph-loi-giai.svg)

*Tập hợp các đỉnh đậm là một lời giải.*

Rõ ràng, đỉnh $$(a, b)$$ là một vị trí thắng nếu và chỉ nếu nó thuộc một lời giải nào đó có chứa đỉnh $$(0, 0)$$. Do đó, bài toán đòi hỏi tìm tập các lời giải có chứa đỉnh $$(0, 0)$$.

**Bổ đề 1.** *Tồn tại không quá một lời giải có chứa đỉnh $$(0, 0)$$.*

*Chứng minh.* Giả sử $$R$$ và $$S$$ là hai lời giải khác nhau cùng chứa đỉnh $$(0, 0)$$.

Do $$R$$ và $$S$$ khác nhau nên tồn tại đỉnh $$s_1$$ mà $$s_1 \in S$$ và $$s_1 \notin R$$.

Từ đó, do $$R$$ và $$S$$ là các lời giải nên $$s_1$$ phải kề với đỉnh $$r_1$$ mà $$r_1 \in R$$ và $$r_1 \notin S$$. Tương tự, lại do $$R$$ và $$S$$ là các lời giải nên $$r_1$$ phải kề với đỉnh $$s_2$$ mà $$s_2 \in S$$ và $$s_2 \notin R$$. Tiếp tục quá trình suy luận này, với lưu ý rằng nếu đỉnh $$(x, y)$$ kề với đỉnh $$(x', y')$$ thì $$x' + y' < x + y$$, ta sẽ thu được dãy đỉnh $$s_1, r_1, s_2, r_2, \dots, (0, 0)$$, mà mỗi đỉnh trong dãy chỉ thuộc đúng một trong hai lời giải $$R, S$$. Suy ra đỉnh $$(0, 0)$$ chỉ thuộc đúng một trong hai lời giải $$R, S$$, mâu thuẫn với giả thiết.

Như vậy, ta đã chứng minh được tính duy nhất của lời giải có chứa đỉnh $$(0, 0)$$, nếu tồn tại. Do đó, vấn đề còn lại là chỉ ra một lời giải như vậy. Quan sát trên đồ thị dẫn ta đến Bổ đề sau:

**Bổ đề 2.** *Giả sử $$R$$ là một tập hợp các đỉnh, có các tính chất sau:*
1. $$(0, 0) \in R$$;
2. *Nếu $$(a, b) \in R$$ thì $$(b, a) \in R$$;*
3. *Với mọi $$a \in \mathbb{N}^*$$ tồn tại duy nhất $$b \in \mathbb{N}^*$$ sao cho $$(a, b) \in R$$;*
4. *Với mọi $$d \in \mathbb{N}^*$$ tồn tại duy nhất $$(a, b) \in R$$ sao cho $$a - b = d$$;*
5. *Nếu $$(a, b), (k, l) \in R$$, $$a < b, k < l$$, $$b - a < l - k$$, thì $$a < k, b < l$$.*

*Khi đó $$R$$ là một lời giải.*

*Chứng minh.* Từ các tính chất 3 và 2 suy ra rằng mỗi số nguyên dương là tọa độ (hoành độ hoặc tung độ) của một cặp đỉnh đối xứng thuộc $$R$$. Ta sẽ chứng minh tính ổn định trong và ổn định ngoài của $$R$$.

a/ *Tính ổn định trong.* Giả sử $$(a, b) \in R$$ và đỉnh $$(a, b)$$ kề với đỉnh $$(a', b')$$. Khi đó, xảy ra đúng 1 trong 3 khả năng sau:

- $$a' < a$$ và $$b' = b$$;
- $$a' = a$$ và $$b' < b$$;
- $$a - a' = b - b' > 0$$.

Nếu xảy ra 1 trong 2 khả năng đầu thì $$(a', b') \notin R$$, theo tính chất 3.

Nếu xảy ra khả năng thứ ba thì $$(a', b') \notin R$$, theo tính chất 4.

b/ *Tính ổn định ngoài.* Giả sử $$(a, b) \notin R$$.

Nếu $$a = b$$ thì hiển nhiên đỉnh $$(a, b)$$ kề với đỉnh $$(0, 0) \in R$$.

Xét $$a \neq b$$. Nhờ tính chất 2, có thể giả sử $$a < b$$. Trường hợp $$a > b$$ được xét tương tự.

Theo tính chất 3 tồn tại duy nhất $$c$$ sao cho $$(a, c) \in R$$.

- Nếu $$c < b$$ thì đỉnh $$(a, b)$$ kề với đỉnh $$(a, c)$$.
- Xét $$c > b$$. Theo tính chất 4, tồn tại duy nhất cặp $$(k, l)$$ sao cho $$(k, l) \in R$$ và $$l - k = b - a$$. Khi đó, do $$c - a > b - a = l - k$$ nên theo tính chất 5, $$c > l$$ và $$a > k$$. Suy ra, đỉnh $$(a, b)$$ kề với đỉnh $$(k, l)$$, vì $$a - k = b - l$$.

Bổ đề 2 được chứng minh. Suy ra, để chỉ ra một lời giải có chứa đỉnh $$(0, 0)$$, chỉ cần tìm một tập hợp các đỉnh của $$G$$, thỏa mãn các tính chất 1–5. Một tập hợp như thế ta đã từng gặp trong Bài toán 2 (xem bài "Một số bài toán số học - tổ hợp", trang 15–18, Tạp chí Pi tập 1 số 3, tháng 3 năm 2017).

Thật vậy, bạn đọc có thể dễ dàng chứng minh được rằng tập các đỉnh

$$R = \{(0, 0)\} \cup \{(a_n, b_n), (b_n, a_n) ; n \in \mathbb{N}^*\},$$

trong đó $$(a_n)_{n \ge 1}$$ và $$(b_n)_{n \ge 1}$$ là các dãy số nguyên dương thỏa mãn các điều kiện nêu trong Bài toán 2 nói trên, thỏa mãn đầy đủ các tính chất 1–5 nêu trong Bổ đề 2.

Vậy, theo kết quả Bài toán 2, tập hợp các cặp số nguyên dương thỏa mãn yêu cầu bài ra là:

$$\left\{ \left( \left[ \frac{1 + \sqrt{5}}{2} n \right], \left[ \frac{3 + \sqrt{5}}{2} n \right] \right), \left( \left[ \frac{3 + \sqrt{5}}{2} n \right], \left[ \frac{1 + \sqrt{5}}{2} n \right] \right) ; n \in \mathbb{N}^* \right\}.$$
