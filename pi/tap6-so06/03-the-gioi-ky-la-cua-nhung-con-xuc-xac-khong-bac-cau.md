---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "the-gioi-ky-la-cua-nhung-con-xuc-xac-khong-bac-cau"
section: "Quán Toán"
title: "Thế giới kỳ lạ của những con xúc xắc không bắc cầu"
author: "James Grime (Dịch: Nguyễn Hoàng Thạch)"
pages: "16–20"
lang: vi
permalink: /pi/tap6-so06/the-gioi-ky-la-cua-nhung-con-xuc-xac-khong-bac-cau/
---

*James Grime*[^1]  
*(Người dịch: Nguyễn Hoàng Thạch)*

Với những con xúc xắc không bắc cầu, bạn luôn có thể chọn một con xúc xắc có xác suất thắng lớn hơn con xúc xắc của đối thủ. Một số bộ ba và bộ bốn con xúc xắc không bắc cầu đã được biết đến rộng rãi. Trong bài viết này, chúng ta tìm cách tạo ra một bộ xúc xắc không bắc cầu cho phép thắng hai đối thủ cùng một lúc. Đã có một trò chơi ba người như vậy được thiết kế, với bảy con xúc xắc. Bằng cách khai thác tính đổi chiều của một số con xúc xắc, chúng tôi đưa ra một trò chơi ba người cải tiến với năm con xúc xắc.

Bạn có thể rủ một người bạn chơi trò chơi sau đây. Đó là một trò chơi hai người, sử dụng ba con xúc xắc. Tuy nhiên, đây không phải là những con xúc xắc thông thường, bởi các giá trị trên mặt của chúng không phải là các số từ $$1$$ đến $$6$$.

Trò chơi rất đơn giản: Mỗi người chọn và lăn một con xúc xắc, ai được nhiều điểm hơn thì thắng.

Trò chơi có vẻ khá cân bằng. Thế nhưng, trong một trò chơi, chẳng hạn, mười lượt, bạn luôn có thể chọn được một con xúc xắc có xác suất thắng lớn hơn, bất kể người bạn của bạn chọn con xúc xắc nào. Và bạn có thể tự làm những con xúc xắc này ở nhà.

Trong hình dưới đây[^2] là một bộ ba con xúc xắc đặc biệt như thế:

![Bộ ba con xúc xắc không bắc cầu và lược đồ cây](/public/pi/tap6-so06/figures/fig07-xuc-xac-3-luoc-do.svg)

Ta nói con xúc xắc $$A$$ thắng con xúc xắc $$B$$ nếu xác suất để $$A$$ thắng $$B$$ lớn hơn $$50\%$$. Có thể dễ dàng chứng minh con xúc xắc Đỏ thắng con xúc xắc Xanh da trời bằng lược đồ cây như trên.

Từ lược đồ cây, ta thấy Đỏ thắng Xanh da trời với xác suất $$7/12$$, vì vậy Đỏ là lựa chọn tốt hơn trong trường hợp này.

Tương tự, ta có thể tính được xác suất để Xanh da trời thắng Xanh lá cây là $$7/12$$, từ đó thiết lập được một chuỗi quan hệ thắng bại trong đó Đỏ thắng Xanh da trời, Xanh da trời thắng Xanh lá cây.

Từ thông tin này, sẽ là hoàn toàn hợp lý khi kỳ vọng rằng Đỏ thắng Xanh lá cây. Nếu quả đúng như vậy, ta nói rằng các con xúc xắc này có *tính bắc cầu*.

Thế nhưng điều đó lại không đúng. Kỳ quái làm sao, sự thực là Xanh lá cây lại thắng Đỏ với xác suất $$25/36$$. Nghĩa là chuỗi quan hệ thắng bại là một vòng tròn, giống như trò oẳn tù tì.

Đây chính là mẹo của trò chơi, bởi miễn là bạn nhường đối thủ chọn trước, bạn sẽ luôn chọn được một con xúc xắc có xác suất thắng lớn hơn.

### Thiệt đơn thiệt kép

Sau vài ván thua, đối thủ bắt đầu nghi ngờ, nhưng mọi chuyện vẫn chưa kết thúc. Sau khi giải thích chuỗi thắng bại vòng tròn của ba con xúc xắc, hãy thách bạn của bạn chơi một trò mới.

Lần này, bạn chọn trước, và đối thủ sẽ có thể chọn một con xúc xắc có xác suất thắng lớn hơn. Nhưng cả số tiền cược lẫn số lần gieo đều tăng: mỗi người gieo con xúc xắc của mình hai lần, ai được tổng điểm lớn hơn thì thắng.

Có lẽ với hai con xúc xắc thì đối thủ có xác suất thắng cũng gấp đôi? Nhưng không, thật kỳ diệu, với hai con xúc xắc, chuỗi thắng bại lại đảo chiều!

Nói cách khác, vòng tròn thắng trở thành vòng tròn bại, nhờ đó bạn tiếp tục thắng trong trò chơi mới!

### Bộ xúc xắc Efron

Bản chất nghịch lý của những con xúc xắc không bắc cầu được phát hiện vào năm 1959, bởi hai nhà toán học Ba Lan Hugo Steinhaus và Stanislaw Trybuła [3].

Tuy nhiên, tính chất đảo chiều đặc biệt không đúng cho mọi bộ xúc xắc không bắc cầu. Thí dụ, trong hình dưới đây là một bộ bốn con xúc xắc không bắc cầu được Martin Gardner giới thiệu vào năm 1970 [1]. Chúng được tìm ra bởi nhà thống kê học người Mỹ Brad Efron.

![Bộ xúc xắc Efron](/public/pi/tap6-so06/figures/fig08-xuc-xac-efron.svg)

*Bộ xúc xắc Efron.*

Ở đây, các con xúc xắc tạo thành một vòng tròn: Xanh da trời thắng Tím, Tím thắng Xanh lá cây, Xanh lá cây thắng Đỏ, và Đỏ thắng Xanh da trời, tất cả cùng với xác suất $$2/3$$.

Trong [5], Trybuła cũng chứng minh rằng luôn có thể tạo được một bộ xúc xắc không bắc cầu gồm $$m$$ con xúc xắc $$n$$ mặt, đồng thời chặn xác suất thắng nhỏ nhất của các con xúc xắc. Các xác suất thắng có thể đồng thời lớn hơn hoặc bằng, nhưng không thể đồng thời lớn hơn hẳn chặn này[^3].

Trong trường hợp xúc xắc sáu mặt, bộ ba con xúc xắc đầu tiên đạt được chặn này. Với số mặt bất kỳ, giá trị chặn lớn nhất cho ba con xúc xắc là tỷ lệ vàng $$\varphi = 0{,}618\dots$$ Giá trị này tăng theo số con xúc xắc và hội tụ tới $$3/4$$. Bộ xúc xắc Efron đạt được giá trị chặn $$2/3$$ cho bốn con xúc xắc. Nhưng không may, chúng không có tính chất đảo chiều khi gấp đôi số lần gieo. Một số quan hệ thắng bại đổi chiều, số khác thì không.

Nghe đồn rằng tỷ phú Mỹ Warren Buffet rất thích những con xúc xắc không bắc cầu. Khi ông thách người bạn Bill Gates chơi một trò chơi với bộ xúc xắc Efron, Bill Gates đã nghi hoặc và đòi Warren Buffet chọn trước. Có lẽ nếu Warren Buffet dùng một bộ xúc xắc có tính chất đảo chiều, ông đã có thể thắng Bill Gates – ông chỉ cần tuyên bố gieo một lần hay gieo hai lần sau khi cả hai đã chọn xong xúc xắc.

### Trò chơi ba người

Tôi muốn biết liệu có thể mở rộng ý tưởng xúc xắc không bắc cầu để tạo ra một trò chơi ba người hay không, nghĩa là có hay không một bộ xúc xắc sao cho sau khi hai người bạn mỗi người đã chọn một con xúc xắc, bạn có thể chọn một con xúc xắc thắng cả hai con xúc xắc của họ?

Hóa ra là có thể. M. Oskar van Deventer, nhà thiết kế trò chơi người Hà Lan, đã tìm ra một bộ bảy con xúc xắc với các giá trị từ $$1$$ đến $$21$$. Trong bộ xúc xắc này, hai đối thủ có thể chọn mỗi người một con xúc xắc bất kỳ, và luôn có một con xúc xắc thứ ba thắng được cả hai. Các xác suất thắng đối xứng một cách đẹp đẽ; mỗi mũi tên trong sơ đồ của bộ xúc xắc Oskar đều biểu diễn một xác suất thắng bằng $$5/9$$.

Điều này có nghĩa là bạn có thể đồng thời đấu với hai người. Tuy nhiên, vẫn không dễ thắng được cả hai cùng một lúc. Xác suất để thắng được cả hai cùng một lúc chỉ khoảng $$39\%$$.

Bộ bảy con xúc xắc này tạo thành một đồ thị có hướng đầy đủ. Một cách tương tự, trò chơi bốn người sẽ cần $$19$$ con xúc xắc. Chúng ta chưa biết liệu có tồn tại một bộ xúc xắc như vậy hay không.

Tuy nhiên, tôi bắt đầu suy nghĩ xem liệu có thể tận dụng tính chất đảo chiều của một số con xúc xắc không bắc cầu để thiết kế một trò chơi ba người hơi khác đi một chút, với ít hơn bảy con xúc xắc.

### Bộ xúc xắc Grime

Ý tưởng về trò chơi ba người của tôi sử dụng năm con xúc xắc với hai chuỗi thắng bại vòng tròn. Khi gấp đôi số lần gieo, một chuỗi giữ nguyên, còn chuỗi kia đảo chiều. Khi đó, bằng cách chọn gieo một lần hay hai lần, bạn sẽ có thể đấu với hai người cùng một lúc bất kể họ chọn như thế nào.

Sau một hồi mò mẫm, tôi tìm được bộ năm con xúc xắc không bắc cầu dưới đây.

![Bộ xúc xắc Grime](/public/pi/tap6-so06/figures/fig09-xuc-xac-grime.svg)

*Bộ xúc xắc Grime.*

Có vẻ như đây là bộ tốt nhất tôi có thể tìm được. Tôi đã từng viết về chúng, và chúng được đặt tên là *bộ xúc xắc Grime*.

Với một lần gieo, ta có hai chuỗi thắng bại vòng tròn:
- Chuỗi thứ nhất theo thứ tự bảng chữ cái: Đỏ (Red) $$\to$$ Xanh da trời (Blue) $$\to$$ Xanh lá cây (Olive) $$\to$$ Vàng (Yellow) $$\to$$ Tím (Magenta) $$\to$$ Đỏ.
- Chuỗi thứ hai sắp xếp theo số chữ cái của từ tiếng Anh: Đỏ (3) $$\to$$ Vàng (6) $$\to$$ Xanh da trời (4) $$\to$$ Tím (7) $$\to$$ Xanh lá cây (5) $$\to$$ Đỏ.

Tất cả các xác suất thắng đều bằng $$5/9$$, và xác suất thắng trung bình là $$63\%$$ (việc kiểm tra các tính toán này được dành cho người đọc).

Bạn cũng có thể tìm thấy những bộ xúc xắc không bắc cầu nhỏ hơn. Chẳng hạn, ba con xúc xắc Đỏ, Xanh da trời, Xanh lá cây chính là bộ ba được mô tả ở đầu bài viết, với cùng các xác suất thắng và tính chất đảo chiều.

Với hai lần gieo, khi gấp đôi số lần gieo, vòng tròn bên ngoài đảo chiều còn ngôi sao bên trong giữ nguyên, nhưng có một ngoại lệ do tính chất đảo chiều của ba con xúc xắc Đỏ, Xanh da trời, Xanh lá cây.

Tuy nhiên, xác suất của ngoại lệ này rất gần với $$50\%$$ (chính xác là $$625/1296$$). Trong khi đó, trung bình của tất cả các xác suất thắng còn lại là $$62\%$$ (cao hơn hẳn so với bộ xúc xắc Oskar), do đó trong thực tế trò chơi ba người vẫn hiệu quả.

Khá là thú vị khi bộ năm con xúc xắc này chứa ba con xúc xắc có tính chất đảo chiều. Tuy nhiên, thú thực là chỗ ngoại lệ vẫn khiến tôi lăn tăn. Tôi muốn biết có tìm được bộ năm con xúc xắc không bắc cầu thỏa mãn các tính chất cần tìm, không có ngoại lệ, hay không, hay đây là bộ tốt nhất có thể.

### Đi tìm một bộ xúc xắc Grime mới

Tôi tìm đến sự trợ giúp của máy tính và sự trợ giúp vô giá của người bạn Brian Pollock, để tìm các bộ năm con xúc xắc không bắc cầu. Việc xem xét tất cả các bộ năm con xúc xắc cùng với các chuỗi thắng bại của chúng là một thách thức tính toán khổng lồ, vì vậy chúng tôi tạo ra một phép thử.

Ba con xúc xắc tạo ra một sơ đồ hoặc với ba mũi tên cùng chiều, mà ta gọi là *chuỗi không bắc cầu*, hoặc với chỉ hai mũi tên cùng chiều, mà ta gọi là *chuỗi bắc cầu*.

Chúng tôi muốn tạo ra một bộ năm con xúc xắc không bắc cầu với hai chuỗi không bắc cầu, sao cho khi nhân đôi số lần gieo, một chuỗi giữ nguyên còn một chuỗi đảo chiều. Điều này có nghĩa là với mọi bộ ba trong năm con xúc xắc, nếu chúng tạo thành một chuỗi không bắc cầu với một lần gieo, thì với hai lần gieo chúng sẽ tạo thành một chuỗi bắc cầu. Nếu một chuỗi giữ nguyên tính bắc cầu hoặc không bắc cầu khi gấp đôi số lần gieo, ta nói bộ ba con xúc xắc đó không qua được phép thử.

Mỗi bộ năm con xúc xắc có $$10$$ bộ ba. Mọi bộ ba đều cần qua được phép thử. Hơn nữa, nếu mọi bộ ba qua được phép thử thì chúng ta đã tìm được một bộ năm con xúc xắc thỏa mãn.

Phép thử này cho phép chúng tôi tốn ít tính toán hơn để loại các bộ không thỏa mãn. Ban đầu, chúng tôi chỉ xét các con xúc xắc có các giá trị từ $$0$$ đến $$9$$. Các bộ có kết quả hòa thì không hay lắm. Nhưng sau khi loại các bộ có kết quả hòa, không có bộ năm con xúc xắc nào qua được phép thử.

Chỉ có một số ít bộ bốn con xúc xắc qua được phép thử, chúng chính là bộ xúc xắc Grime bỏ đi một con. Điều này chứng tỏ bộ xúc xắc Grime quả đúng là bộ tốt nhất với các giá trị từ $$0$$ đến $$9$$ và không có hòa.

### Với giá trị lớn hơn

Một cách tự nhiên, bước tiếp theo là thử tìm những con xúc xắc với giá trị lớn hơn. Vẫn với tiêu chuẩn không hòa, kết quả đầu tiên sử dụng các giá trị từ $$0$$ đến $$13$$.

| Xúc xắc | Mặt 1 | Mặt 2 | Mặt 3 | Mặt 4 | Mặt 5 | Mặt 6 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$A$$ | $$4$$ | $$4$$ | $$4$$ | $$4$$ | $$4$$ | $$9$$ |
| $$B$$ | $$2$$ | $$2$$ | $$2$$ | $$7$$ | $$7$$ | $$12$$ |
| $$C$$ | $$0$$ | $$5$$ | $$5$$ | $$5$$ | $$5$$ | $$10$$ |
| $$D$$ | $$3$$ | $$3$$ | $$3$$ | $$3$$ | $$8$$ | $$13$$ |
| $$E$$ | $$1$$ | $$1$$ | $$6$$ | $$6$$ | $$6$$ | $$11$$ |

Có hai bộ như vậy sử dụng các giá trị từ $$0$$ đến $$13$$, bộ thứ hai chỉ khác bộ trên một chút xíu. Chúng cũng là những bộ năm duy nhất với các giá trị liên tiếp.

Tôi rất sung sướng với kết quả này, nhưng xác suất thắng trung bình chỉ là $$59\%$$, thấp hơn bộ xúc xắc Grime. Vì vậy, chúng tôi tiếp tục đi tìm một bộ với xác suất thắng lớn hơn. Xác suất thắng tăng một cách chậm chạp theo các giá trị trên mặt xúc xắc. Dưới đây là một trong những bộ mạnh nhất, sử dụng các giá trị từ $$0$$ đến $$17$$.

| Xúc xắc | Mặt 1 | Mặt 2 | Mặt 3 | Mặt 4 | Mặt 5 | Mặt 6 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$A$$ | $$4$$ | $$4$$ | $$8$$ | $$8$$ | $$8$$ | $$17$$ |
| $$B$$ | $$2$$ | $$2$$ | $$2$$ | $$15$$ | $$15$$ | $$15$$ |
| $$C$$ | $$0$$ | $$9$$ | $$9$$ | $$9$$ | $$9$$ | $$9$$ |
| $$D$$ | $$3$$ | $$3$$ | $$3$$ | $$3$$ | $$16$$ | $$16$$ |
| $$E$$ | $$1$$ | $$1$$ | $$10$$ | $$10$$ | $$10$$ | $$10$$ |

Đến lúc này, tăng giá trị không cải thiện xác suất thắng nữa. Vì các giá trị không còn là các số liên tiếp, một số giá trị có thể xê dịch trong các khoảng mà không ảnh hưởng đến xác suất thắng, nghĩa là bộ này có thể lặp lại dưới những dạng hơi khác đi một chút. Việc tìm kiếm những bộ tốt hơn đã chững lại.

Vì lý do thẩm mỹ, tôi quyết định bớt đi $$8$$ ở mỗi mặt, kết quả nhận được là một bộ xúc xắc Grime mới, với các giá trị từ $$-8$$ đến $$9$$:
- Đỏ: $$-4, -4, 0, 0, 0, 9$$
- Xanh da trời: $$-6, -6, -6, 7, 7, 7$$
- Xanh lá cây: $$-8, 1, 1, 1, 1, 1$$
- Vàng: $$-5, -5, -5, -5, 8, 8$$
- Tím: $$-7, -7, 2, 2, 2, 2$$

Cũng như bộ xúc xắc Grime gốc, bộ này tạo ra hai chuỗi không bắc cầu, một theo thứ tự bảng chữ cái, một theo số chữ cái. Khi gieo hai lần, chuỗi thứ nhất giữ nguyên, trong khi chuỗi thứ hai đảo chiều.

Trong trò chơi một lần gieo, bộ Grime mới có xác suất thắng giống hệt bộ Grime gốc. Khi gieo hai lần, bộ mới nói chung yếu hơn, với xác suất thắng trung bình $$60{,}4\%$$, kém $$0{,}7\%$$ so với bộ gốc. Tuy nhiên, điểm quan trọng là mọi xác suất thắng đều lớn hơn $$50\%$$, từ đó cho phép tạo ra một trò chơi ba người thực sự như sau.

Mời hai người mỗi người chọn một con xúc xắc, nhưng không nói trước sẽ gieo một lần hay hai lần. Bất kể họ chọn thế nào, bạn cũng sẽ chọn được một con xúc xắc thắng được cả hai. Nếu họ chọn hai con xúc xắc liền nhau theo thứ tự bảng chữ cái, hãy chơi phiên bản một lần gieo. Nếu họ chọn hai con xúc xắc liền nhau theo số chữ cái, hãy chơi phiên bản hai lần gieo.

### Một trò cá cược

Liệu chúng ta có thể kỳ vọng thắng cả hai người? Chúng ta dĩ nhiên đã cải thiện cơ hội, với xác suất trung bình để thắng cả hai người vào khoảng $$44\%$$, tăng $$5\%$$ so với bộ xúc xắc Oskar. Nhưng như vậy, với xác suất thắng cả hai dưới $$50\%$$, chúng ta làm thế nào để thắng? Hãy xét trò chơi sau đây.

Thách hai người bạn chơi một trò xúc xắc, trong đó bạn đồng thời đấu với cả hai. Nếu thua, bạn mất $$1$$ đô-la cho đối thủ, ngược lại, đối thủ đưa cho bạn $$1$$ đô-la. Như vậy, nếu thắng cả hai, bạn được $$2$$ đô-la; nếu thua cả hai, bạn mất $$2$$ đô-la; và nếu thắng một thua một thì bạn hòa vốn. Bạn và hai người bạn sẽ chơi $$100$$ ván.

Với những con xúc xắc tiêu chuẩn, mỗi người chơi đều kỳ vọng hòa vốn, vì số lần thắng và số lần thua như nhau.

Tuy nhiên, với bộ xúc xắc Oskar, bạn kỳ vọng thắng cả hai trong $$39\%$$ số lần chơi, thua cả hai trong $$28\%$$, và lãi $$22$$ đô-la.

Nhưng thậm chí tốt hơn, với bộ xúc xắc Grime mới, bạn có thể kỳ vọng thắng cả hai trong $$44{,}1\%$$ số lần chơi và chỉ thua cả hai trong $$23{,}6\%$$, lãi gần $$41$$ đô-la (và rất có thể "lỗ" mất hai người bạn)!

Mời các bạn hãy tự thử trò chơi này và trải nghiệm cả cảm giác thành công cũng như thất bại!

### Tài liệu tham khảo

1. M. Gardner, The paradox of the nontransitive dice and the elusive principle of indifference, *Sci. Amer.* 223 no. 6 (1970) 110–114.
2. R. P. Savage Jr., The paradox of nontransitive dice, *Amer. Math. Monthly* 101 (1994) 429–436.
3. H. Steinhaus, S. Trybuła, On a paradox in applied probabilities, *Bull. Acad. Polon. Sci.* 7 (1959) 67–69.
4. S. Trybuła, On the paradox of three random variables, *Zastos. Mat.* 5 (1960/1961) 321–332.
5. S. Trybuła, On the paradox of random variables, *Zastos. Mat.* 8 (1965) 143–154.

[^1]: *The Bizarre World of Nontransitive Dice: Games for Two or More Players*, *The College Mathematics Journal*, Vol. 48, No. 1 (January 2017), pp. 2–9.
[^2]: Chúng tôi giữ nguyên các tên màu bằng tiếng Anh trong hình vẽ, vì lý do sẽ được làm rõ ở phần sau của bài viết.
[^3]: Nói cách khác, cận trên đúng của xác suất thắng nhỏ nhất – *ND*.
