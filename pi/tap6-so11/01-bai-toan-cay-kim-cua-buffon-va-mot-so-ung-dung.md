---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "bai-toan-cay-kim-cua-buffon-va-mot-so-ung-dung"
section: "Toán học và Cuộc sống"
title: "Bài toán cây kim của Buffon và một số ứng dụng"
author: "Nguyễn Hoàng Vũ"
pages: "2–8"
lang: vi
permalink: /pi/tap6-so11/bai-toan-cay-kim-cua-buffon-va-mot-so-ung-dung/
---

*Nguyễn Hoàng Vũ*[^1]

[^1]: Hà Nội.

Bài toán cây kim của Buffon vẫn luôn xuất hiện trong sách giáo khoa toán dưới dạng một phương pháp để tính số $$\pi$$. Trong bài này, chúng ta hãy cùng Pi tìm hiểu chi tiết về bài toán này cũng như một số ứng dụng thú vị của nó trong thực tiễn.

## 1. Bài toán cây kim của Buffon

*Georges–Louis Leclerc, Bá tước Buffon (1707 – 1788).*

Nhà toán học Pháp thế kỷ 18, Georges Louis Leclerc, được phong Bá tước tại vùng có ngôi làng Buffon nên còn được gọi là Bá tước Buffon. Do đó các tài liệu thường gọi tắt là Buffon. Bài toán nổi tiếng mang tên ông có nội dung như sau:

“Trên một tờ giấy với các đường kẻ cách đều nhau khoảng cách $$d$$, thả ngẫu nhiên một cây kim chiều dài $$l$$ ($$d > l$$), hãy tìm xác suất để cây kim cắt một đường nằm ngang trên trang giấy”.

![Hình 1. Minh họa bài toán cây kim của Buffon](/public/pi/tap6-so11/figures/fig01-buffon-kim.svg)

Chúng ta hãy xét một lời giải không sử dụng tích phân được E. Barbier đưa ra năm 1860. Do $$l < d$$ nên chỉ có hai trường hợp xảy ra: cây kim cắt một đường kẻ và cây kim không đè lên đường kẻ nào; không tồn tại trường hợp cây kim cắt nhiều hơn một đường kẻ.

Gọi $$P(l)$$ là xác suất để cây kim có độ dài $$l$$ cắt một đường kẻ khi được thả. Lấy một điểm bất kỳ trên cây kim chia nó thành hai đoạn thẳng độ dài $$l_1$$ và $$l_2$$. Ta có:

$$P(l) = P(l_1) + P(l_2).$$

Quan hệ trên có thể được mở rộng ra thành dạng $$P(l) = n \cdot P\!\left(\frac{l}{n}\right)$$. Tức là xác suất để một cây kim cắt đường kẻ khi được thả sẽ bằng $$n$$ lần xác suất này của cây kim có độ dài bằng $$\frac{1}{n}$$ lần độ dài cây kim ban đầu.

Do đó, $$P(l) = c \cdot l$$ với $$c$$ là một hằng số, $$c = P(1)$$ (khi $$l = 1$$ và $$d > 1$$).

> **Giá trị kỳ vọng**
>
> Trong một thí nghiệm ngẫu nhiên, nếu kết quả $$x_i$$ có xác suất xảy ra là $$p_i$$ thì giá trị kỳ vọng của kết quả thu được được tính theo công thức:
>
> $$E = x_1 p_1 + x_2 p_2 + \cdots + x_n p_n.$$
>
> Ví dụ, với thí nghiệm gieo con xúc xắc, giá trị kỳ vọng của số chấm thu được là:
>
> $$E = \frac{1}{6}\cdot 1 + \frac{1}{6}\cdot 2 + \cdots + \frac{1}{6}\cdot 6 = 3{,}5.$$
>
> Chú ý rằng giá trị kỳ vọng có thể không trùng với một trong các giá trị có thể xảy ra. Theo luật số lớn trong xác suất, khi số lần thực hiện thí nghiệm càng lớn thì giá trị trung bình của các kết quả sẽ càng đến gần với giá trị kỳ vọng.

![Hình 2. Thả một đa giác cạnh l lên tờ giấy với các đường kẻ ngang cách đều nhau](/public/pi/tap6-so11/figures/fig02-da-giac-buffon.svg)

Ta hãy tiếp tục xét một đa giác đều $$N$$ cạnh có độ dài mỗi cạnh bằng $$l$$ (Hình 2). Ta đã biết ở trên rằng xác suất để mỗi cạnh của đa giác cắt một đường kẻ là $$P(l)$$. Đây cũng chính là giá trị kỳ vọng của số giao điểm của một cạnh với các đường kẻ, vì số giao điểm nói chung chỉ có thể là $$0$$ hoặc $$1$$ tương ứng với không cắt và cắt. Do tính chất cộng tính của kỳ vọng, giá trị kỳ vọng của số giao điểm của đa giác với các đường kẻ khi được thả lên tờ giấy là:

$$E = \sum_{i=1}^N P(l) = N \cdot P(l) = N \cdot c \cdot l = c \cdot L, \qquad (1)$$

với $$L = N \cdot l$$ là chu vi của đa giác đều.

Mặt khác, nếu giữ chu vi $$L$$ của đa giác không đổi, khi $$N \to \infty$$, đa giác của ta sẽ trở thành một hình tròn có chu vi $$L$$ và bán kính $$\frac{L}{2\pi}$$. Để tính hệ số $$c$$, ta xét một trường hợp đặc biệt, khi đường tròn có đường kính đúng bằng khoảng cách $$d$$ giữa các dòng kẻ. Khi đó, ta có $$L = \pi d$$.

![Hình 3. Đường tròn có đường kính d sẽ luôn cắt một đường kẻ tại hai điểm hoặc tiếp xúc hai đường kẻ](/public/pi/tap6-so11/figures/fig03-duong-tron-d.svg)

Đường tròn có đường kính $$d$$ sẽ luôn cắt một đường kẻ tại $$2$$ giao điểm hoặc tiếp xúc với $$2$$ đường kẻ liên tiếp (Hình 3), do đó với đường tròn này $$E = 2$$. Thay vào (1) ta có:

$$2 = c \cdot \pi d$$

hay $$c = \dfrac{2}{\pi d}$$.

Vậy xác suất để một cây kim khi thả cắt đường nằm ngang trên giấy là

$$P(l) = \frac{2l}{\pi d}. \qquad (2)$$

![Hình 4. Chứng minh công thức (2) sử dụng tích phân](/public/pi/tap6-so11/figures/fig04-tich-phan-buffon.svg)

Ta cũng có thể thu được công thức này bằng cách sử dụng tích phân. Cụ thể là ta xây dựng một mô hình xác suất cho vị trí rơi của cây kim. Gọi $$\alpha$$ ($$0 \le \alpha \le \frac{\pi}{2}$$) là góc mà cây kim tạo với phương nằm ngang (Hình 4). Hình chiếu của nó lên phương vuông góc với các đường kẻ sẽ có độ dài $$l\sin\alpha$$, mà khoảng cách giữa hai đường kẻ là $$d$$, do đó xác suất để nó cắt một đường kẻ là $$\frac{l\sin\alpha}{d}$$. Coi phân bố của $$\alpha$$ là đều trên khoảng $$\left[0, \frac{\pi}{2}\right]$$, ta tính giá trị trung bình bằng cách lấy tích phân trên khoảng này rồi chia cho $$\frac{\pi}{2}$$ để thu được (2):

$$P(l) = \frac{2}{\pi}\int_0^{\frac{\pi}{2}} \frac{l\sin\alpha}{d}\,d\alpha = \frac{2}{\pi}\frac{l}{d}\left[-\cos\alpha\right]\Big|_0^{\frac{\pi}{2}} = \frac{2}{\pi}\frac{l}{d}.$$

Với cây kim có độ dài lớn hơn $$d$$, xác suất để nó cắt ít nhất một đường kẻ trong khoảng $$\left[\arcsin\!\left(\frac{d}{l}\right), \frac{\pi}{2}\right]$$ sẽ luôn là $$1$$, do đó:

$$\begin{aligned}
P(l) &= \frac{2}{\pi}\left(\int_0^{\arcsin(d/l)} \frac{l\sin\alpha}{d}\,d\alpha + \int_{\arcsin(d/l)}^{\frac{\pi}{2}} 1\,d\alpha\right) \\
&= 1 + \frac{2}{\pi}\left(\frac{l}{d}\left(1 - \sqrt{1 - \frac{d^2}{l^2}}\right) - \arcsin\frac{d}{l}\right). \qquad (3)
\end{aligned}$$

Bài toán này cũng được Laplace mở rộng cho trường hợp lưới trên tờ giấy là lưới chữ nhật và để tính xác suất để cây kim không cắt một đường kẻ dọc hay ngang nào.

Cũng chính Laplace đã đề xuất sử dụng thí nghiệm này để tính giá trị của số $$\pi$$. Đây cũng là khía cạnh được biết đến nhiều nhất về bài toán cây kim của Buffon. Thật vậy, nếu trong $$M$$ lần thả cây kim, ta thu được $$m$$ lần mà nó cắt một đường kẻ, công thức (2) cho ta:

$$\pi = \frac{2l}{d \cdot \left(\frac{m}{M}\right)},$$

với $$\frac{m}{M}$$ là xác suất thực nghiệm của sự kiện cây kim cắt một đường kẻ.

Đề xuất này của Laplace rất gần với phương pháp Monte Carlo của hơn một thế kỷ sau. Tuy vậy, về mặt thực tế, nó gặp phải một số vấn đề. Nhiều thí nghiệm được tiến hành và cho kết quả của $$\pi$$ không quá chính xác: $$3{,}1596$$; $$3{,}1553$$; $$3{,}137$$.

Năm 1901, Lazzarini công bố giá trị $$3{,}1415929$$ cho $$3408$$ lần thả cây kim, một giá trị khá chính xác (so với giá trị đã biết hiện nay, thì chỉ có chữ số cuối là không đúng). Tuy vậy, một số nghiên cứu đã chỉ ra kết quả này hầu như là ngụy tạo. Theo các lý thuyết về ước lượng tham số, để có độ chính xác đến $$6$$ chữ số sau dấu phẩy, cần phải tiến hành thí nghiệm trên $$1{,}34 \times 10^{14}$$ lần chứ không phải vài nghìn lần. Đồng thời, số liệu của Lazzarini sử dụng phân số $$\frac{355}{113}$$, một số hữu tỷ được biết là một xấp xỉ tốt cho $$\pi$$.

Ngay cả với máy tính điện tử thì việc ước lượng $$\pi$$ bằng cách sử dụng thí nghiệm Buffon cũng không đạt được độ chính xác quá cao do việc làm tròn số trên máy tính. Đồng thời, các chữ số của $$\pi$$ cũng có thể được tính toán một cách chính xác hơn bởi các phương pháp khác.

Tuy vậy, bài toán cây kim của Buffon có một ý nghĩa quan trọng trong lịch sử toán học bởi sự liên hệ giữa xác suất và hình học. Đây là một hướng tiếp cận mới khác với hướng tiếp cận xác suất sử dụng tổ hợp như truyền thống.

### Bài tập

1. Chứng minh rằng khi cây kim vô cùng dài thì một cách hầu chắc chắn nó sẽ luôn cắt ít nhất một đường kẻ, tức là biểu thức trong (3) có giới hạn là $$1$$ khi $$l \to \infty$$.
2. Trên tờ giấy với các đường kẻ ngang cách đều nhau một khoảng $$d$$, thả ngẫu nhiên một đường tròn với bán kính $$r < \frac{d}{2}$$. Hãy tính xác suất để đường tròn cắt và không cắt các đường kẻ.
3. Tương tự bài trên nhưng thả một hình vuông có cạnh $$a < d$$. Hãy tính xác suất để số giao điểm của các cạnh hình vuông với các đường kẻ ngang là:
   a) $$0$$ &emsp; b) $$1$$ &emsp; c) $$2$$ &emsp; d) $$3$$ &emsp; e) $$4$$
   *(Gợi ý: Xét trường hợp $$a < \dfrac{d}{\sqrt{2}}$$ và $$a > \dfrac{d}{\sqrt{2}}$$).*
4. Trong thí nghiệm Buffon, với cây kim có độ dài $$l > d$$, hãy chứng minh giá trị kỳ vọng của số giao điểm của cây kim với các đường kẻ ngang là $$E = \dfrac{2l}{\pi d}$$. *(Gợi ý: Gọi $$N$$ là số nguyên lớn nhất sao cho $$d < \dfrac{l}{N}$$, coi cây kim là hình gồm $$N$$ đoạn thẳng bằng nhau).*
5. *(Mở rộng của Laplace).* Trên một lưới chữ nhật với mỗi hình chữ nhật có chiều dài $$a$$ và chiều rộng $$b$$, thả ngẫu nhiên một cây kim chiều dài $$l$$ (nhỏ hơn cả $$a$$ và $$b$$). Hãy tính xác suất để cây kim không chạm bất kỳ cạnh nào của lưới.
6. *(Lưới Uspensky).* Cho một lưới tam giác đều như hình vẽ với $$d$$ là chiều cao của mỗi tam giác đều. Thả một cây kim chiều dài $$l < d$$ lên lưới tam giác đều này. Hãy tính xác suất để số giao điểm của cây kim với các đường trong lưới là:
   a) $$0$$ &emsp; b) $$1$$ &emsp; c) $$2$$ &emsp; d) $$3$$

![Lưới Uspensky](/public/pi/tap6-so11/figures/fig05-luoi-uspensky.svg)

7. *(Bài toán sợi mì của Buffon).* Trên một tờ giấy với các đường kẻ ngang song song cách đều nhau một khoảng $$d$$, ném ngẫu nhiên một sợi mì ướt có độ dài $$l$$. Chứng minh rằng giá trị kỳ vọng của số giao điểm của sợi mì với các đường kẻ ngang là $$E = \dfrac{2l}{\pi d}$$. Giả sử rằng khi ném sợi mì, chiều dài của nó không đổi nhưng nó có thể uốn thành một đường cong bất kỳ.

## 2. Đo độ dài bằng phương pháp ngẫu nhiên

Với một số thay đổi, thí nghiệm của Buffon có thể được sử dụng để giải quyết một vấn đề thực tế trong khoa học: đo độ dài của rễ cây (Newman, 1966). Xét một bản thủy tinh mà trên đó một mẫu vật (ví dụ rễ cây) được trải phẳng. Khi quan sát mẫu vật qua kính hiển vi, người ta sử dụng một thị kính với một “đường sợi tóc” để soi các vùng khác nhau của bản thủy tinh.

Với mỗi lần quan sát, thị kính được quay một góc bất kỳ và đường sợi tóc cũng được quay theo. Sau đó, số giao điểm của đường sợi tóc với rễ cây sẽ được ghi lại. Cách thức này được lặp lại nhiều lần với các vị trí quan sát ngẫu nhiên khác nhau trên bản thủy tinh. Để tiện lợi hơn, ta có thể đặt bản thủy tinh trên một tấm giấy với các điểm ngẫu nhiên đã được đánh dấu trước. Các điểm quan sát cũng có thể là một lưới ô vuông các điểm cách đều.

![Hình 5. Thị kính của kính hiển vi và minh họa phép đo độ dài rễ cây](/public/pi/tap6-so11/figures/fig06-do-do-dai-re-cay.svg)

Về mặt bản chất, thay vì đếm số giao điểm của cây kim được thả ngẫu nhiên với các đường kẻ ngang, ta đếm số giao điểm của các đường sợi tóc được phân bố ngẫu nhiên với mẫu vật rễ cây (gồm nhiều đường cong) trên bản thủy tinh (Hình 5).

Độ dài của rễ cây có thể được tính theo công thức:

$$R = \frac{\pi N A}{2 H}, \qquad (4)$$

với $$N$$ là số giao điểm đã được đếm, $$A$$ là diện tích bản thủy tinh và $$H$$ là tổng độ dài của tất cả các đường sợi tóc.

Thật vậy, xét một đoạn rễ cây $$PQ$$ có chiều dài $$\Delta R$$ và một đường sợi tóc $$MN$$ chiều dài $$h$$. Nếu khoảng cách từ trung điểm $$D$$ của $$PQ$$ đến $$MN$$ lớn hơn $$\frac{1}{2}\Delta R$$ thì $$PQ$$ và $$MN$$ chắc chắn không cắt nhau. Miền giới hạn này được biểu diễn bằng đường nét đứt trong Hình 6. Giả sử $$\frac{\Delta R}{h}$$ là nhỏ, diện tích miền này có thể được xấp xỉ bằng $$\Delta R \cdot h$$. Do $$MN$$ được phân bố ngẫu nhiên trên bản thủy tinh, xác suất để $$D$$ nằm trong miền này là $$\frac{\Delta R \cdot h}{A}$$.

Khi $$D$$ nằm trong miền cách $$MN$$ một khoảng không quá $$\frac{1}{2}\Delta R$$, khoảng cách từ $$D$$ đến $$MN$$ cần phải không lớn hơn $$\frac{1}{2}\Delta R \lvert\sin\theta\rvert$$, với $$\theta$$ là góc tạo bởi hai đường thẳng $$PQ$$ và $$MN$$, để $$PQ$$ và $$MN$$ cắt nhau. Xác suất để $$PQ$$ và $$MN$$ cắt nhau biết rằng $$D$$ đã nằm trong miền trên và góc giữa $$PQ$$ và $$MN$$ là $$\theta$$ là:

$$\frac{\frac{1}{2}\Delta R \lvert\sin\theta\rvert}{\frac{1}{2}\Delta R} = \lvert\sin\theta\rvert.$$

Do đó, khi $$D$$ là một điểm bất kỳ trên bản thủy tinh sao cho góc giữa $$PQ$$ và $$MN$$ là $$\theta$$, xác suất để $$PQ$$ và $$MN$$ cắt nhau là:

$$p = \frac{\Delta R \cdot h}{A}\lvert\sin\theta\rvert.$$

![Hình 6. Đoạn rễ cây PQ và đường sợi tóc MN](/public/pi/tap6-so11/figures/fig07-doan-re-cay-pq.svg)

Tổng độ dài của các đoạn sợi tóc được phân bố ngẫu nhiên trên miền diện tích $$A$$ là $$H$$. Các góc $$\theta$$ nhận giá trị ngẫu nhiên trong khoảng $$[0, 2\pi]$$ nên giá trị kỳ vọng của số giao điểm của $$PQ$$ với các đường sợi tóc là:

$$\frac{1}{2\pi}\int_0^{2\pi}\frac{\Delta R \cdot H}{A}\lvert\sin\theta\rvert\,d\theta = \frac{2(\Delta R \cdot H)}{\pi A}.$$

Coi rễ cây là một hình với nhiều đoạn có độ dài $$\Delta R$$, ta được giá trị kỳ vọng của số giao điểm của rễ cây với tất cả các đường sợi tóc là:

$$N = \frac{2 R H}{\pi A}.$$

Do $$N$$ là giá trị kỳ vọng nên khi đo đạc người ta cần phải tiến hành nhiều lần quan sát với các vị trí ngẫu nhiên của đường sợi tóc để kết quả thí nghiệm gần với giá trị của $$N$$ trong công thức.

Ví dụ, với bản thủy tinh $$10\text{ cm} \times 20\text{ cm}$$, tiến hành quan sát $$40$$ lần, độ dài đường sợi tóc (đường kính của thị trường vùng quan sát được) là $$1{,}88\text{ cm}$$, số giao điểm quan sát được là $$344$$ thì tổng độ dài của rễ cây là:

$$R = \frac{\pi \cdot 344 \cdot 10 \cdot 20}{2 \cdot 40 \cdot 1{,}88} = 1436\text{ cm}.$$

Cách đo độ dài này đã được các nhà thực vật học sử dụng trong nhiều thập kỷ mãi cho đến gần đây mới được thay thế bởi các phần mềm xử lý ảnh từ các camera có độ phân giải cao.

## 3. Kiến biết đo diện tích bằng xác suất?

Phương pháp đo độ dài ở phần trước cũng có thể được biến đổi để tiến hành đo diện tích. Một nghiên cứu khá thú vị trên loài kiến *Leptothorax albipennis* đưa ra giả thuyết rằng, loài kiến này đã sử dụng xác suất để tính diện tích khi chọn tổ (kiến thường cố gắng chọn tổ có diện tích lớn nhất trong các vị trí khảo sát) (Mallon & Franks, 2000).

Khi sử dụng camera để theo dõi kiến trinh sát trong phòng thí nghiệm, người ta thấy trong lần thứ nhất đến một vị trí để khảo sát, con kiến sẽ đi một cách ngẫu nhiên trong hộp theo một đường cong bao phủ phần lớn các vị trí trong hộp (gọi là đường cong $$L$$). Trong những lần tiếp theo (thường nó sẽ quay lại lần thứ hai hoặc có thể là lần thứ ba), nó sẽ đi một đường cong đơn giản hơn (gọi là đường cong $$S$$). Đồng thời, khi đến các vị trí đã đi qua (kiến khi di chuyển có thể tiết ra pheromone để đánh dấu đường đi của mình), tức là các giao điểm của $$L$$ và $$S$$, kiến dành thời gian lâu hơn nhiều.

![Hình 7. Đường đi của kiến trinh sát khi khảo sát tổ trong lần thứ nhất, thứ hai và thứ ba](/public/pi/tap6-so11/figures/fig08-kien-duong-di.svg)

Theo các tác giả, số giao điểm của $$L$$ và $$S$$ được kiến trinh sát sử dụng để đánh giá diện tích của một vị trí làm tổ. Trong công thức (4), nếu ta thay các đường sợi tóc bằng một đường cong $$L$$ và rễ cây $$R$$ bằng đường cong $$S$$, công thức này vẫn đúng và diện tích có thể được xấp xỉ theo

$$A = \frac{2 S L}{\pi N}, \qquad (5)$$

với $$N$$ là số giao điểm của $$S$$ và $$L$$.

Để kiểm chứng việc này, thí nghiệm được tiến hành với nhiều con kiến trinh sát khác nhau trên các loại hộp để làm tổ như trong Hình 8.

Trong thí nghiệm để chọn giữa hai tổ cùng chu vi (hình 8a và hình 8c), kiến luôn chọn tổ có diện tích lớn hơn sau khi khảo sát cả hai. Do đó, diện tích chứ không phải chu vi mới là tiêu chí chọn tổ. Vì các tổ có một tấm chắn ở giữa (hình 8d) cũng được chọn với khả năng tương tự như tổ bình thường, nên số lần va chạm với chướng ngại vật trong tổ cũng không phải nhân tố quyết định.

![Hình 8. Các loại tổ được sử dụng trong thí nghiệm về việc chọn tổ của kiến trinh sát](/public/pi/tap6-so11/figures/fig09-kien-loai-to.svg)

Thí nghiệm cũng cho thấy khi kiến trở lại lần thứ hai, nếu tổ đã được thay bằng một tổ mới hoặc một tổ đã được một con kiến khác đi qua, nó sẽ tiến hành khảo sát lại như là đang đi qua lần thứ nhất. Điều này cho thấy trong lần khảo sát thứ nhất, kiến sẽ lưu lại pheromone đánh dấu đường đi và pheromone này đặc trưng cho từng cá thể. Việc này cũng cho phép các con kiến không làm ảnh hưởng đến quá trình khảo sát của nhau khi một vị trí có thể được nhiều hơn một con kiến đến thăm dò.

Nếu kiến trở lại lần thứ ba hoặc sau đó, thời gian nó tiến hành khảo sát cũng không khác nhiều lắm so với lần thứ hai, do đó có thể thấy pheromone chỉ được rải ở lần thăm dò thứ nhất còn các lần lặp lại sau để tăng độ chính xác của việc ước lượng.

Loại tổ trong hình 8e được thiết kế đồng dạng với tổ trong hình 8a nhưng có diện tích bằng một nửa. Đồng thời, ở nền của loại tổ này, một nửa diện tích là các tấm đệm có thể lấy ra. Sau khi kiến khảo sát tổ dạng này lần thứ nhất, người ta sẽ lấy các tấm đệm ra trước khi kiến quay lại lần thứ hai. Khi trở lại, do các vị trí có đệm bị lấy ra không còn pheromone nên số giao điểm của đường đi của nó trong lần thứ hai với đường đi trong lần thứ nhất sẽ giảm một nửa. Trong thí nghiệm chọn giữa tổ dạng 8a và dạng 8e, một nửa số kiến chọn 8e dù diện tích chỉ có một nửa. Thí nghiệm với kích thước tổ lớn gấp đôi cho thấy khoảng cách $$L$$ của mỗi con kiến là không đổi giữa các tổ với diện tích khác nhau. Kết hợp với (5), có thể thấy kiến đánh giá diện tích theo tỷ lệ nghịch với tần số gặp giao điểm $$\frac{N}{S}$$.

Việc nghiên cứu những thuật toán liên quan đến hành vi của kiến không chỉ có ý nghĩa về mặt sinh học mà còn có nhiều ứng dụng khác, ví dụ như trong việc lập trình điều khiển hành vi của robot.

## 4. Lời kết

Lĩnh vực xác suất hình học còn có nhiều bài toán khác có giá trị về cả mặt lý thuyết lẫn thực tiễn. Pi cũng sẽ tiếp tục giới thiệu các bài toán này đến với độc giả trong tương lai không xa.

## Tài liệu tham khảo

1. Aigner, M., & Ziegler, G. (2004). *Proofs from THE BOOK.* Springer-Verlag.
2. Mallon, E. B., & Franks, N. R. (2000). Ants estimate area using Buffon’s needle. *Proc. R. Soc. Lond. B*(267), 765–770.
3. Mugford, S. T., Mallon, E. B., & Franks, N. R. (2001). The accuracy of Buffon’s needle: a rule of thumb used by ants to estimate area. *Behavioral Ecology*, 12(6), 655–658.
4. Newman, E. I. (1966). A Method of Estimating the Total Length of Root in a Sample. *Journal of Applied Ecology*, 139–145.
5. Ramaley, J. F. (1969). Buffon’s Noodle Problem. *The American Mathematical Monthly*, 78(8), 916–918.
