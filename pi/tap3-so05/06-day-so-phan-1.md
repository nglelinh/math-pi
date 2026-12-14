---
layout: pi_article
issue_slug: "tap3-so05"
volume: 3
issue: 5
year: 2019
slug: "day-so-phan-1"
section: "Học cùng Pi"
title: "Dãy số (phần I)"
author: "Phùng Hồ Hải"
pages: "30–36"
lang: vi
permalink: /pi/tap3-so05/day-so-phan-1/
---

*Phùng Hồ Hải (Viện Toán học Việt Nam)*

Có rất nhiều vấn đề trong cuộc sống mà người ta cần phải sử dụng các dãy số để mô tả. Nhìn một dãy số, ta có thể nói gì về các con số trong dãy, đó là một câu hỏi cơ bản của Toán học liên quan tới dãy số. Tất nhiên, trước khi tìm cách trả lời câu hỏi, ta sẽ bắt đầu bằng việc hiểu thế nào là “nhìn”.

## 1. Các phương pháp mô tả một dãy số

Có một số phương pháp cơ bản để mô tả dãy số. Phương pháp đơn giản nhất là liệt kê. Theo nguyên tắc thì các số hạng của dãy số được liệt kê theo thứ tự của nó. Việc đảo lộn thứ tự các số cho ta những dãy số khác nhau. Đó là một khác biệt cơ bản giữa dãy số và tập hợp các số. Chẳng hạn, ta có thể liệt kê một dãy các số như sau:

$$A = (1, 2, 3, 4, 5, 6, 7, 8, 9).$$

Ưu điểm của phương pháp liệt kê là trực quan, rõ ràng, cụ thể. Nhưng nó lại không mang tới cho ta nhiều thông tin và việc mô tả cũng rất hạn chế. Chẳng hạn, bạn sẽ nói gì về dãy số sau:

$$B = (2, 3, 5, 7, 13, 17, 19, 23).$$

Không phải ai cũng nói được ngay rằng đó là dãy 8 số nguyên tố đầu tiên, không kể số 11.

Trong rất nhiều trường hợp, phương pháp mô tả dãy số bằng tính chất thường tỏ ra hữu hiệu hơn nhiều so với phương pháp liệt kê. Chẳng hạn dãy $$A$$ ở trên có thể được mô tả như *dãy các số tự nhiên từ 1 đến 9*. Dãy $$B$$ có thể được mô tả như là *dãy các số nguyên tố nhỏ hơn 24, thiếu số 11, được xếp theo thứ tự tăng dần*.

Các dãy đề cập đến ở trên là những dãy hữu hạn, nghĩa là chỉ có hữu hạn số trong dãy. Người ta cũng xét cả những dãy có vô hạn số, thường gọi là *dãy vô hạn*. Chẳng hạn dãy

$$0, 1, 2, \dots, n, \dots$$

các số tự nhiên, hoặc dãy

$$1, 4, 9, 16, \dots$$

các số chính phương. Ta thường gọi các số trong một dãy số theo thứ tự là *số hạng thứ nhất, số hạng thứ hai, ..., số hạng thứ $$n$$...* Như vậy, một dãy số nói chung có dạng

$$a_1, a_2, \dots, a_n, \dots$$

trong đó $$a_n$$ là số hạng thứ $$n$$ của dãy. Ta cũng gọi số thứ tự của số hạng trong dãy số là *chỉ số* của nó.[^1]

Ta cũng sẽ viết tắt dãy này thành $$(a_n)$$. Như vậy, dãy số tự nhiên có thể được mô tả là dãy

$$(a_n = n - 1),$$

(vì dãy này bắt đầu từ 0), còn dãy các số nguyên dương chính phương có thể được mô tả là dãy

$$(a_n = n^2).$$

Trong các vấn đề liên quan tới toán học, một phương pháp rất thông dụng để mô tả dãy số là sử dụng *quy tắc toán học*. Một số quy tắc khá đơn giản có thể sử dụng bằng lời. Chẳng hạn cấp số cộng được mô tả như một dãy số mà mỗi số hạng sau hơn (kém) số ngay trước nó một lượng cố định (hằng số). Cấp số nhân là dãy số mà số hạng sau gấp số ngay trước nó một số lần cố định. Dãy số Fibonacci nổi tiếng là dãy mà mỗi số là tổng của hai số hạng ngay trước và hai số hạng đầu tiên đều là 1.

Trong rất nhiều trường hợp, người ta cũng cần những biểu thức toán học thực sự để mô tả dãy số. Một cách tự nhiên, ta sẽ muốn mô tả các số hạng trong dãy theo một công thức chỉ phụ thuộc vào chỉ số của nó. Nghĩa là mô tả $$a_n$$ như một biểu thức đại số theo $$n$$. Có thể nói đó là một trong những bài toán cơ bản liên quan đến dãy số. Khi nói “xác định số hạng trong dãy số sau”, ta luôn hiểu là mô tả công thức cho $$a_n$$ theo $$n$$. Tuy nhiên cần phải nói ngay rằng một công thức như vậy chưa chắc đã cho ta những thông tin mà chúng ta mong muốn về dãy số mà chúng ta quan tâm. Chẳng hạn, công thức của dãy Fibonacci

$$F_n = \frac{\left(\dfrac{1 + \sqrt{5}}{2}\right)^n - \left(\dfrac{1 - \sqrt{5}}{2}\right)^n}{\sqrt{5}}$$

trực quan mà nói, cho ta rất ít hình dung về dãy số, so với mô tả sau (Hình 1):

![Hình chữ nhật Fibonacci](/public/pi/tap3-so05/figures/p31-hinh1.svg)

*Hình 1*

## 2. Cấp số cộng

Cấp số cộng là một trong những loại dãy số đơn giản nhất, nhưng cũng có nhiều ứng dụng trong cuộc sống. Ví dụ, ở trong các nhà hát lớn, khi mà sân khấu có dạng tròn, các dãy ghế cũng được xếp thành những cung tròn lớn dần, và số các ghế trong mỗi dãy tăng theo cấp số cộng.

Cấp số cộng là một dãy số tăng dần hoặc giảm dần đều. Nói cách khác, hiệu hai số liên tiếp trong dãy số này là không đổi, số này được gọi là *công sai* của cấp số cộng:

$$a_{n+1} - a_n = d.$$

Dễ thấy, cấp số cộng sẽ được xác định duy nhất bởi công sai và số hạng đầu tiên. Công thức cho số hạng của một cấp số cộng là

$$a_n = a_1 + (n - 1)d,$$

với $$d$$ là công sai của cấp số đó. Trong nhiều bài toán ta sẽ cần phải tính tổng các số hạng của một cấp số cộng. Có nhiều cách để thực hiện điều này, trong đó cách đơn giản nhất, dựa theo ý tưởng của Gauss là như sau:[^2] Để tính $$n$$ số hạng đầu tiên của cấp số cộng, ta sắp chúng thành hai hàng ngược nhau:

| $$a_1$$ | $$a_2$$ | $$\dots$$ | $$a_{n-1}$$ | $$a_n$$ |
|---|---|---|---|---|
| $$a_n$$ | $$a_{n-1}$$ | $$\dots$$ | $$a_2$$ | $$a_1$$ |

và nhận xét rằng tổng của các số trên mỗi cột là không đổi:

$$a_1 + a_n = a_2 + a_{n-1} = \dots = 2a_1 + (n - 1)d.$$

Vì thế tổng của tất cả các số trên bảng bằng $$n(2a_1 + (n - 1)d)$$.

Từ đó tổng $$n$$ số hạng của dãy đã cho bằng $$na_1 + \dfrac{n(n - 1)}{2}d$$. Ta sẽ dùng ký hiệu sau để chỉ tổng $$n$$ số hạng đầu tiên của cấp số cộng:

$$\sum_{i=1}^n a_i = a_1 + a_2 + \dots + a_n.$$

Vậy ta có:[^3]

$$\sum_{i=1}^n a_i = na_1 + \frac{n(n - 1)}{2}d.$$

## 3. Cấp số nhân

**Bài toán vui:** *Biết rằng cây bèo sinh sản rất nhanh, mỗi cây bèo sau một ngày lại nở thành hai cây. Vào hôm mồng Một có một cây bèo rơi xuống ao. Đến hôm Rằm bèo vừa vặn phủ kín mặt ao. Hỏi hôm Mười Bốn bèo phủ bao nhiêu phần của ao?*

Cấp số nhân là một dãy số được xác định tương tự cấp số cộng, nhưng thay vì xác định số hạng đứng sau hơn kém số hạng đứng ngay trước bao nhiêu đơn vị, ta xác định số hạng đứng sau gấp số hạng đứng trước bao nhiêu lần. Tỷ lệ đó được gọi là *công bội* của cấp số nhân. Cụ thể ta có

$$a_{n+1} = q a_n.$$

Trong bài toán về ao bèo ở trên, số lượng bèo trong ao tạo thành một cấp số nhân với công bội bằng 2. Như vậy, nếu hôm Rằm bèo phủ kín mặt ao thì hôm trước đó, bèo đã chiếm đúng một nửa mặt ao. Chúng ta có thể tính cụ thể số cây bèo trong ao vào hôm Rằm:

$$2^{14} = 16384.$$

Cấp số nhân xuất hiện nhiều trong thực tế vì có nhiều ứng dụng quan trọng trong cuộc sống. Chẳng hạn, kích thước chuẩn của các loại giấy được xác định bởi một cấp số nhân với công bội $$\frac{1}{\sqrt{2}}$$.

Khổ giấy lớn nhất là A0 có kích thước là $$1189 \times 841\text{ mm}$$. Ta có

$$\frac{1189}{841} \approx 1{,}41379\dots$$

giá trị này rất gần với $$\sqrt{2} = 1{,}41421\dots$$ Vì thế khi chia đôi tờ giấy A0, người ta được tờ giấy A1 với kích thước $$841 \times 594{,}5\text{ mm}$$ có tỷ lệ hai cạnh vẫn xấp xỉ bằng $$\sqrt{2}$$.

### Bạn có biết tỷ lệ vàng?

Tỷ lệ vàng được người Hy Lạp cổ cho là tỷ lệ đẹp nhất của các kích thước trong nhiều hình khối. Chúng ta hãy hình dung một hình chữ nhật có tính chất, nếu bỏ đi phần hình vuông có cạnh bằng chiều rộng của hình đó, thì phần còn lại là một hình chữ nhật đồng dạng với hình ban đầu (nghĩa là có tỷ lệ hai cạnh giống như của hình ban đầu):

![Hình chữ nhật vàng](/public/pi/tap3-so05/figures/p33-ty-le-vang.svg)

Để các hình chữ nhật lớn và nhỏ đồng dạng với nhau, ta cần có $$\dfrac{a+b}{a} = \dfrac{a}{b}$$. Chọn $$b = 1$$, ta có $$\dfrac{a+1}{a} = a$$. Từ đó, ta tính được

$$a = \frac{\sqrt{5} + 1}{2} = 1{,}618033988749895\dots$$

Số này được gọi là *tỷ lệ vàng*. Ta có thể tiếp tục cắt bớt một hình vuông từ hình chữ nhật nhỏ bên trên để nhận được một hình chữ nhật nhỏ hơn đồng dạng với các hình chữ nhật đã có, như hình vẽ bên phải ở trên. Sau mỗi lần kích thước của hình chữ nhật mới giảm đi với tỷ lệ luôn là $$\dfrac{\sqrt{5} + 1}{2}$$. Vậy chúng lập thành một cấp số nhân với công bội là nghịch đảo của số này: $$\dfrac{2}{\sqrt{5} + 1} = \dfrac{\sqrt{5} - 1}{2}$$. Ta có thể thấy, có nhiều hình dạng trong tự nhiên liên quan tới tỷ lệ vàng, chẳng hạn vỏ sò như Hình 3.

![Xoắn ốc tỷ lệ vàng](/public/pi/tap3-so05/figures/p33-hinh3.svg)

*Hình 3.*

**Câu hỏi.**

1. Bạn có thấy liên hệ gì giữa Hình 1 và Hình 3 ở trên?
2. Bạn có thấy mối liên hệ gì giữa tỷ số của các số liên tiếp trong dãy Fibonacci và tỷ lệ vàng? (Hãy dùng máy tính.)

### Tổng các số hạng trong một cấp số nhân

Tương tự như đối với cấp số cộng, công thức của số hạng tổng quát trong cấp số nhân được tính một cách đơn giản thông qua số hạng đầu tiên và công bội:

$$a_n = q^{n-1} a_1.$$

Việc tính tổng $$n$$ số hạng đầu tiên trong một cấp số nhân phức tạp hơn, tất nhiên ta không gộp các số hạng đầu cuối thành cặp như đối với cấp số cộng được, vì các tổng đó không bằng nhau. Để tính tổng này, ta có thể sử dụng mẹo như sau. Chú ý rằng đây là một mẹo rất kinh điển và có thể sử dụng ý tưởng này cho nhiều bài toán khác nữa. Cụ thể, ta nhận xét rằng nếu nhân một số hạng của cấp số nhân với công bội thì ta được số tiếp theo, có thể hình dung là ta “nhảy sang phải một bước”. Ta hãy mô tả quá trình này như bảng bên dưới:

| $$a_1$$ | $$a_2$$ | $$\dots$$ | $$a_{n-1}$$ | $$a_n$$ | |
|---|---|---|---|---|---|
| $$q \times \leadsto$$ | $$a_2$$ | $$a_3$$ | $$\dots$$ | $$a_n$$ | $$a_{n+1}$$ |

So sánh tổng của các số ở hai hàng của bảng trên ta có:

$$q(a_1 + a_2 + \dots + a_n) = a_2 + a_3 + \dots + a_{n+1} = (a_1 + a_2 + \dots + a_n) - a_1 + a_{n+1}.$$

Như vậy, nếu đặt

$$A := \sum_{i=1}^n a_i = (a_1 + a_2 + \dots + a_n)$$

thì

$$qA = A - a_1 + a_{n+1}.$$

Từ đó

$$(q - 1)A = a_{n+1} - a_1 = q^n a_1 - a_1,$$

với giả thiết $$q \ne 1$$ ta suy ra

$$\sum_{i=1}^n a_i = \frac{q^n - 1}{q - 1} a_1.$$

Chú ý rằng công thức này hay được dùng khi công bội $$q > 1$$. Khi $$q < 1$$, ta thường viết nó dưới dạng

$$\sum_{i=1}^n a_i = \frac{1 - q^n}{1 - q} a_1.$$

Ta hãy xét ví dụ về khổ giấy. Ta nhận thấy, từ một tờ A0 ta có thể cắt thành một loạt các tờ A1, A2, ... Ý nghĩa toán học của điều đó là gì?

Để cho đơn giản trong việc tính toán, chúng ta sẽ coi diện tích của tờ A0 là một đơn vị diện tích (chẳng hạn gọi là diện tích chuẩn của tờ giấy A0). Khi đó, tờ A1 sẽ có diện tích bằng $$1/2$$ đơn vị. Tờ A2 sẽ có diện tích bằng $$1/4$$ đơn vị, ... Vậy tổng diện tích của các tờ giấy ở nửa bên trái là

$$\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots$$

Tổng này bằng bao nhiêu? Theo công thức ở trên, đây là cấp số nhân có số hạng đầu tiên bằng $$1/2$$, công bội bằng $$1/2$$, vậy tổng của 5 số đầu tiên (tức là tổng diện tích của các tờ giấy từ A1 tới A5) sẽ bằng

$$\frac{\frac{1}{2} - \left(\frac{1}{2}\right)^6}{1 - \frac{1}{2}} = 1 - \left(\frac{1}{2}\right)^5.$$

Chênh lệch so với diện tích ban đầu bằng đúng diện tích một tờ A5. Nếu ta tiếp tục cắt tiếp thì phần thừa lại cứ nhỏ dần và *tiến tới 0*. Ta nói, tổng vô hạn

$$\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \dots = 1 \quad (!)$$

### Bạn có biết?

Cấp số cộng trong tiếng Anh được gọi là “cấp số số học” (*arithmetic progression*). Đó là vì các số hạng trong một cấp số cộng có tính chất *mỗi số hạng là trung bình cộng của số đứng trước và đứng sau*:

$$a_n = \frac{a_{n-1} + a_{n+1}}{2},$$

và trung bình cộng trong tiếng Anh được gọi là “trung bình số học” (*arithmetic mean*), để phân biệt với trung bình nhân mà người Anh gọi là “trung bình hình học” (*geometric mean*). Dễ thấy các số hạng của cấp số nhân có tính chất *mỗi số hạng là trung bình nhân của số đứng trước và đứng sau*.

Khái niệm trung bình nhân có ý nghĩa hình học vì nó liên quan tới bài toán “dựng hình vuông có diện tích bằng diện tích hình chữ nhật cho trước”. Dễ thấy cạnh hình vuông phải tìm là trung bình nhân của hai cạnh hình chữ nhật. Việc xác định trung bình nhân có thể sử dụng thước và compa như hình vẽ sau:

![Dựng trung bình nhân bằng thước và compa](/public/pi/tap3-so05/figures/p34-hinh4.svg)

$$\lvert AD \rvert^2 = \lvert AB \rvert \cdot \lvert AC \rvert$$

*Hình 4.*

## Bài tập

1. Điền vào các số còn thiếu:
   a) $$4, 7, 12, 21, 38, \dots$$;
   b) $$2, 3, 5, 9, \dots, 33$$;
   c) $$10, 8, 11, 9, 12, 10, 13, \dots, \dots$$;
   d) $$1, 5, 6, 11, 28, \dots$$;
2. Một người ngoài hành tinh đáp xuống Trái Đất. Vào thứ Hai, anh ta kêu lên OA! Thứ Ba, anh ta kêu OAAO! Thứ Tư, anh ta kêu OAAOAOOA! Hỏi thứ Bảy, anh ta kêu thế nào?
3. Trên tờ giấy ô vuông, người ta dựng một hình vẽ theo cách dưới đây: ở hàng đầu chọn một ô vuông, ở hàng thứ hai chọn ba ô, v.v.

   ![Tháp ô vuông lẻ](/public/pi/tap3-so05/figures/p35-bt3-hinh.svg)

   Chứng minh rằng tổng số các ô vuông trên hình vẽ nhận được luôn là một số chính phương.
4. Chứng minh rằng các số có dạng $$16, 1156, 111556, \dots$$ (mỗi lần bổ sung thêm số 15 vào chính giữa) đều là các số chính phương.
5. Hỏi có thể viết một dãy gồm 2000 số sao cho tổng của ba số liên tiếp trong dãy luôn luôn âm, nhưng tổng của tất cả các số trong dãy là một số dương?
6. a) Xác định cấp số cộng khi biết số hạng thứ 100, $$a_{100} = 200$$ và công sai bằng 5.
   b) Xác định cấp số cộng khi biết hai số hạng $$a_{100} = 200$$ và $$a_{102} = 210$$.
7. Trong một rạp hát, các hàng ghế được sắp xếp tăng đều theo cấp số cộng, hàng sau hơn hàng trước 2 ghế. Biết rằng hàng đầu có 20 ghế còn hàng cuối cùng có 30 ghế.
   a) Hỏi trong rạp hát có cả thảy bao nhiêu hàng ghế; cả thảy có bao nhiêu ghế trong rạp hát?
   b) Tại sao trong rạp hát, khi xếp ghế thành hình vòng cung thì số ghế lại thường tăng dần đều (lập thành cấp số cộng)?
8. Tính số gạch để xây một bức tường hình tam giác, khi biết độ cao của bức tường là $$2\text{ m}$$, độ dày của mỗi lớp gạch là $$6\text{ cm}$$, mỗi lớp gạch bên dưới nhiều hơn lớp gạch bên trên nửa viên. Chân của bức tường có độ dài khoảng bao nhiêu nếu biết mỗi viên gạch dài $$20\text{ cm}$$?
9. Cho một cấp số cộng vô hạn bao gồm các số tự nhiên. Chứng minh rằng trong đó tồn tại số mà trong cách viết thập phân của nó có một trăm chữ số 9 liên tiếp.
10. Dãy số $$1, 2, 3, \dots$$ được chia thành (một số hữu hạn) các cấp số cộng.[^4] Chứng minh rằng tồn tại một cấp số cộng mà số hạng đầu tiên chia hết cho công sai.
11. Khổ giấy.
    a) Hãy xác định kích thước của giấy khổ A4 và so sánh với thực tế.
    b) Giấy khổ A bao nhiêu sẽ có kích thước bằng một cái bàn làm việc?
12. Hãy giải thích bằng công thức toán học việc hình chữ nhật lớn nhất bằng tổng diện tích các hình vuông cắt liên tục như ở Hình 3.
13. Tính tổng $$9 + 99 + 990 + \dots + 990\dots 990$$ số cuối có 100 chữ số 9.
14. Buratinô mũi dài rất lười học toán. Cha Carlo gửi cậu ta vào một lớp học thêm và hứa: giải đúng bài toán đầu tiên được thưởng 1 đồng, bài thứ hai được thưởng 2 đồng, cứ như thế...
    a) Sau một tháng, Buratinô được thưởng cả thảy 65.535 đồng. Hỏi cậu ta đã giải đúng bao nhiêu bài toán?
    b) Giả sử rằng vào tháng thứ hai, Buratinô tiếp tục học tốt và giải được số bài bằng số bài trong tháng đầu. Liệu cha Carlo có thể giữ lời hứa thưởng tiền cho Buratinô không?
15. Số hạng đầu tiên của một cấp số cộng bao gồm các số tự nhiên bằng 1. Chứng minh rằng tồn tại 100 số hạng trong đó lập thành một cấp số nhân.
16. Một lữ khách vào ở một nhà trọ. Anh ta thỏa thuận với chủ nhà trọ giá cho 11 đêm là một chuỗi nhẫn, được nối lại từ 11 chiếc nhẫn bạc giống hệt nhau. Điều kiện chủ nhà trọ yêu cầu sau mỗi đêm phải trả thêm một chiếc nhẫn. Hỏi lữ khách phải cắt ít nhất bao nhiêu chiếc nhẫn để có thể đáp ứng yêu cầu của chủ nhà trọ.
    Hỏi chuỗi nhẫn cần phải được nối từ bao nhiêu chiếc nhẫn để lữ khách có thể ở nhà trọ lâu nhất nếu chỉ muốn cắt tối đa $$n$$ chiếc nhẫn?
17. Một công ty nhận thầu rải nhựa đường cho một đoạn đường dài $$100\text{ km}$$. Ngày đầu tiên, họ rải được $$1\text{ km}$$ đường. Tuy nhiên sau đó, tốc độ rải nhựa đường chậm dần. Mỗi ngày họ chỉ rải thêm được một đoạn đường dài $$1/x\text{ km}$$, trong đó $$x$$ là độ dài đoạn đường đã được rải nhựa trước đó (tính bằng $$\text{km}$$). Chứng minh rằng cuối cùng công ty cũng rải hết được đoạn đường $$100\text{ km}$$ đó.

*Bài viết này có tham khảo các thông tin từ [1] và một số bài tập được lấy từ [2].*

### Tài liệu

[1] Wikipedia, <https://en.wikipedia.org/wiki/>
[2] Problems, <http://problems.ru> (tiếng Nga).

[^1]: Thông thường, người ta sẽ đánh số các số của một dãy số bằng các số tự nhiên, bắt đầu từ 0 hoặc từ 1. Trong bài viết này, ta sẽ thống nhất việc đánh số các số trong dãy bắt đầu từ 1.
[^2]: Có một giai thoại về Gauss khi còn là học sinh tiểu học. Lớp học của Gauss được thầy giáo cho bài toán “Tính tổng các số tự nhiên từ 1 đến 100”. Thầy giáo nghĩ rằng các học sinh sẽ phải tính rất lâu. Tuy nhiên, thầy rất bất ngờ khi học trò Gauss đã nghĩ ra cách tính rất nhanh: lấy số đầu cộng số cuối, số thứ hai cộng số ngay trước số cuối..., tất cả các tổng nhận được đều bằng 101. Vì có 50 cặp số như thế, kết quả phải tìm là $$50 \times 101 = 5050$$.
[^3]: Với cách lập luận như thế này, ta không cần phải phân biệt hai trường hợp $$n$$ chẵn hay lẻ.
[^4]: Mỗi số tự nhiên nằm trong ít nhất một cấp số cộng.
