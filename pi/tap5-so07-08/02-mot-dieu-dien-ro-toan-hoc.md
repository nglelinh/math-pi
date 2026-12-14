---
layout: pi_article
issue_slug: "tap5-so07-08"
volume: 5
issue: "7-8"
year: 2021
slug: "02-mot-dieu-dien-ro-toan-hoc"
section: "Đường vào Toán học"
title: "Một điều điên rồ toán học"
author: "J.-P. Delahaye (Dịch: Nguyên Kha)"
pages: "8–17"
lang: vi
permalink: /pi/tap5-so07-08/02-mot-dieu-dien-ro-toan-hoc/
---

*J.-P. Delahaye — Người dịch: Nguyên Kha. Nguồn: Pour la Science, N° 384.*

Việc có thể chứng minh được rằng (hầu như) tất cả đều có thể dự đoán được là một điều đáng lo ngại, và có lẽ làm dấy lên sự nghi ngờ về một số tiên đề dù bề ngoài ngây thơ nhưng có thể tạo ra những điều phi lý nghiêm trọng.

Lời giải của bài toán trong *Đố vui* số này sẽ đẩy chúng ta vào một tình huống giống như một điều điên rồ toán học, mà cho đến ngày nay sự nghiêm trọng của nó vẫn còn chưa được đo lường một cách đầy đủ.

Câu đố được phát biểu như sau:

Một tập hợp vô hạn những người chơi $$P(1), P(2), \dots, P(n), \dots$$ tham gia một trò chơi với các chiếc mũ mà mỗi chiếc mũ có một trong các màu $$C(1), C(2), \dots, C(n), \dots$$ (số màu mũ là vô hạn).

Sau một cuộc họp mà tại đó các người chơi có thể thống nhất với nhau một chiến lược để tuân theo, những người chơi sẽ không trao đổi bất kỳ thông tin nào nữa và trọng tài của trò chơi đặt lên đầu của mỗi người chơi một chiếc mũ theo cách bất kỳ mà ông ta muốn, với một màu bất kỳ, có thể có nhiều mũ có cùng một màu hay không có chiếc mũ nào có màu đó. Mỗi người chơi nhìn thấy tất cả các chiếc mũ ngoại trừ chiếc mũ của chính mình và tìm cách đoán màu sắc của chiếc mũ mà anh ta đội. Các người chơi đưa ra câu trả lời về màu mũ của mình cùng một lúc. Hỏi:

a) Các người chơi có thể có một chiến lược chơi để đảm bảo rằng, với mọi cách phân bổ các chiếc mũ của trọng tài, có ít nhất một người chơi đoán đúng màu mũ của mình hay không?

b) Các người chơi có thể có một chiến lược chơi để đảm bảo rằng, với mọi cách phân phối mũ của trọng tài, tất cả những người chơi, ngoại trừ một số hữu hạn người chơi, đều đoán đúng màu mũ của mình hay không?

Câu trả lời là **"CÓ"** với b) và do đó với a) cũng vậy.

Các độc giả tìm cách giải câu đố chắc hẳn sẽ rất ngạc nhiên vì tìm được lời giải cho a) có vẻ như đã là một điều không thể. Hơn nữa, chúng ta sẽ thấy rằng ý tưởng của lời giải dẫn đến những tình huống hoàn toàn phi lý, mà ta có thể diễn đạt một cách nôm na là *hầu hết mọi sự kiện đều có thể dự báo trước*. Và đây là các mở rộng của ý tưởng sử dụng trong lời giải đã dẫn Christopher Hardin và Alan Taylor đến những định lý say mê nhưng đầy bối rối về quy nạp khoa học. Các kết quả thuần túy toán học này đã thu hút sự chú ý của nhiều triết gia, họ thấy ở đó những thách thức mới đối với triết học khoa học.

## 1. Chỉ có một số hữu hạn những người chơi đoán sai

Hãy giải thích chiến lược cho phép tất cả mọi người chơi, ngoại trừ một số hữu hạn người, đoán đúng màu mũ của mình.

Các người chơi phân chia tập hợp tất cả các cách phân phối mũ có thể có thành các *gói* (tức là các lớp tương đương). Hai cách phân phối mũ $$A$$ và $$B$$ được đặt vào cùng một gói nếu màu mũ của người chơi $$P(n)$$ trong cách $$A$$ và trong cách $$B$$ chỉ khác nhau ở một số hữu hạn người chơi (tức tồn tại $$N$$ sao cho với mọi $$n > N$$, người chơi $$P(n)$$ đội cùng màu mũ trong cả $$A$$ và $$B$$).

Sau đó, trong cuộc họp trước khi chơi, những người chơi thống nhất với nhau chọn ra từ mỗi gói như vậy một cách phân phối *tiêu biểu* (đại diện).

Khi trò chơi bắt đầu, một người chơi nhìn được mũ của mọi người chơi khác nên anh ta biết được phân phối mũ mà trọng tài chọn nằm trong gói nào. Điều đó là bởi vì anh ta chỉ không biết màu mũ của chính anh ta (tức sai khác tại tối đa 1 vị trí, mà 1 là hữu hạn), nên điều đó không cản trở việc anh ta biết được cách phân phối mũ nằm trong gói nào.

Chiến lược của trò chơi, mà các người chơi đã thống nhất tuân theo trước khi trọng tài đội mũ, là mỗi người chơi sau khi xác định được gói chứa cách phân phối mà trọng tài đã lựa chọn sẽ mặc định coi rằng cách phân phối tiêu biểu của gói đó đã được trọng tài chọn, và sẽ đánh cược rằng màu mũ của mình là màu tương ứng trong cách phân phối tiêu biểu ấy.

Bởi vì cách phân phối thực tế của trọng tài và cách phân phối tiêu biểu nằm trong cùng một gói, chúng chỉ khác nhau ở một số hữu hạn vị trí! Do đó, ngoại trừ một số hữu hạn những người chơi ở các vị trí khác biệt đó, tất cả những người chơi còn lại đều đoán đúng chính xác màu mũ của mình!

Nếu ta định nghĩa xác suất để đoán đúng màu mũ, như cách thường lệ, là $$1$$ trừ đi tỉ số của số những trường hợp đoán sai (là một số hữu hạn) với tổng số trường hợp (là vô hạn) thì xác suất này bằng $$1$$: mỗi cá nhân *"chắc chắn"* đoán đúng màu sắc của chiếc mũ mà anh ta đội. Tuy nhiên, để có thể áp dụng quy trình đó, ta cần phải chấp nhận **tiên đề chọn** (AC — *Axiom of Choice*).

### Tiên đề chọn là gì?

Tiên đề chọn, dưới dạng đơn giản nhất, khẳng định điều hiển nhiên sau: nếu cho trước một tập hợp $$S$$ các tập hợp khác rỗng, đôi một rời nhau, chẳng hạn

$$S = \{\{10, 11, 276, \dots\}, \{a, b\}, \{\alpha, \beta, \gamma\}\},$$

thì tồn tại một tập hợp $$C$$ có đúng một phần tử chung với mỗi tập hợp đã cho, như ở trong ví dụ trên, có thể lấy $$C = \{276, a, \beta\}$$. Tập hợp $$C$$ nhận được bằng cách chọn ra một phần tử từ mỗi tập hợp trong $$S$$, điều này lý giải tên gọi của tiên đề.

Trong chứng minh của chúng ta, cuộc họp của các người chơi đã thống nhất xét tập hợp $$S$$ các gói (mỗi gói là khác rỗng và hai gói khác nhau là rời nhau) và chọn một cách phân phối mũ tiêu biểu từ mỗi gói. Sự tồn tại một phân phối *"mốc"*, một cách có hệ thống, trong mỗi gói là chìa khóa của lời giải, và sự tồn tại này đến từ việc sử dụng tiên đề chọn.

Tiên đề chọn này có một lịch sử đầy sóng gió. Nó được Zermelo phát biểu vào năm 1904 nhưng thật ra đã được nhiều nhà toán học sử dụng trước đó mà không nhận ra do vẻ ngoài rất tự nhiên và hiền lành của nó. Một ví dụ tiêu biểu là trường hợp của Émile Borel, một người mà khi cuộc tranh luận nổ ra đã đứng về phe những nhà toán học ủng hộ việc loại bỏ tiên đề chọn. Tiên đề này đóng một vai trò trung tâm trong chứng minh của nhiều định lý, một số trong chúng rất đơn giản, chẳng hạn như định lý khẳng định rằng kích cỡ của hai tập hợp — lực lượng của chúng — luôn có thể so sánh được với nhau (nghĩa là hoặc là lực lượng của chúng bằng nhau, hoặc là một tập hợp phải có lực lượng nhỏ hơn lực lượng của tập hợp còn lại).

Hơn nữa, Kurt Gödel và Paul Cohen đã chứng minh rằng tiên đề chọn là độc lập với các tiên đề khác của lý thuyết tập hợp quen thuộc (ký hiệu là $$\text{ZF}$$, theo tên các nhà toán học Zermelo–Fraenkel). Điều đó có nghĩa là nếu hệ tiên đề $$\text{ZF}$$ không mâu thuẫn thì hệ tiên đề $$\text{ZF} + \text{AC}$$ cũng không mâu thuẫn, và hệ tiên đề $$\text{ZF} + \neg\text{AC}$$ cũng không mâu thuẫn.

Do sự tiện ích lớn lao của nó, cũng như do phát biểu khá hiển nhiên cùng với kết quả về tính độc lập của nó cho nên hầu hết các nhà toán học chấp nhận nó. Ngày nay, $$\text{ZF} + \text{AC}$$ trên thực tế đã trở thành nền tảng tiên đề tiêu chuẩn của toán học.

## 2. Nhân đôi các hình cầu

Nhiều nghịch lý là hệ quả của việc sử dụng tiên đề chọn mà nổi tiếng nhất là định lý Banach–Tarski. Định lý này khẳng định rằng có thể cắt một hình cầu đặc trong không gian ba chiều thành một số hữu hạn mảnh rời nhau, sau đó dịch chuyển (quay và tịnh tiến) chúng trong không gian và ghép lại để tạo thành **hai** hình cầu giống hệt với hình cầu ban đầu.

Kết quả về phép nhân đôi màu nhiệm này không thực sự là một nghịch lý toán học thực sự bởi vì nó không dẫn đến một điều mâu thuẫn. Các mảnh cắt dùng để phân chia hình cầu rất phức tạp và chúng không đo được theo nghĩa của lý thuyết độ đo; điều đó dẫn đến nhận xét rằng kết quả này không đối lập với trực giác vì trực giác chỉ nhận biết các mảnh có độ đo dương của không gian. Các nhà toán học cho rằng phép cắt của Banach–Tarski thực sự tồn tại về mặt logic, nhưng nó không liên hệ với hình học thông thường cũng như vật lý.

### Sự tồn tại trong toán học

*"Chính vấn đề cổ điển và lớn về sự tồn tại trong toán học là trung tâm của cuộc tranh cãi xung quanh tiên đề chọn"*, Wacław Sierpiński giải thích.

Các nhà toán học theo trường phái trực giác và kiến tạo cho rằng một kết quả về sự tồn tại thuần túy chỉ có ý nghĩa nếu nó đi kèm với các phương pháp cụ thể để xây dựng các đối tượng mà sự tồn tại của chúng được khẳng định: vì thế họ chối bỏ tiên đề chọn.

Tuy nhiên, nhiều kết quả quan trọng sử dụng tiên đề chọn, chẳng hạn:
1. Hợp của một số đếm được các tập hợp đếm được cũng đếm được;
2. Nếu cho trước hai tập hợp $$A$$ và $$B$$ thì hoặc có một song ánh giữa chúng, hoặc một tập hợp có lực lượng nhỏ hơn thực sự so với tập hợp còn lại (phát biểu này tương đương với tiên đề chọn);
3. Tồn tại các tập hợp con không đo được của $$\mathbb{R}$$ và các tập hợp con không đo được (nghĩa là chúng không có diện tích) của $$\mathbb{R}^2$$.

Ngược lại, người ta đã chứng minh được rằng mọi kết quả trong số học nếu có thể được chứng minh trong hệ tiên đề $$\text{ZF} + \text{AC}$$ thì cũng có thể được chứng minh trong $$\text{ZF}$$, nghĩa là không cần tiên đề chọn.

Có một quan điểm dung hòa hơn được trình bày trong một cuốn sách của Horst Herrlich — quan điểm *thực dụng tập hợp*: ủng hộ việc khám phá cả hai lý thuyết toán học, một bên là sử dụng triệt để tiên đề chọn và một bên là tìm cách xem ta có thể làm gì mà không có nó hoặc thêm vào các tiên đề mâu thuẫn với nó.

## 3. Phá vỡ sự đối xứng

Ta hãy quay lại với lời giải của bài toán về các chiếc mũ và vai trò đặc biệt của tiên đề chọn trong đó. Trong nhiều tình huống, mặc dù phát biểu của bài toán là hoàn toàn đối xứng (các người chơi có vai trò bình đẳng với nhau), nhưng chúng chỉ có thể giải dựa vào việc phá vỡ sự đối xứng. Chiến lược thắng cuộc đã phá vỡ sự đối xứng của các cách phân phối mũ trong một gói: cách phân phối tiêu biểu được chọn trong mỗi gói đóng vai trò cốt yếu (không sử dụng tiên đề chọn thì việc chọn đồng thời đại diện cho vô hạn không đếm được các gói là bất khả thi).

Giống như trên đường cao tốc, những người lái xe phối hợp với nhau bằng quy ước tất cả cùng lái xe ở phía bên phải đường. Sự phá vỡ đối xứng này là tùy ý nhưng không thể thiếu. Trong thế giới vô hạn, hệ tiên đề $$\text{ZF}$$ thiếu công cụ để phá vỡ vô hạn sự đối xứng như vậy, và tiên đề chọn đóng vai trò quyết định.

## 4. Thời gian rời rạc và bài toán quy nạp

Một biến thể kỳ lạ khác của bài toán đưa chúng ta đến gần với bài toán quy nạp khoa học, do Yuval Gabay và Michael O'Connor đưa ra vào năm 2004, thời điểm họ vẫn còn là sinh viên tại Đại học Cornell, Mỹ.

Tình huống bây giờ là các người chơi được xếp thành một hàng ngang. Các người chơi quay đầu sang trái. Người chơi $$P(1)$$ nhìn thấy mũ của tất cả các người chơi khác $$P(2), P(3), \dots$$. Người chơi $$P(2)$$ nhìn thấy mũ của $$P(3), P(4), \dots$$. Người chơi $$P(3)$$ nhìn thấy mũ của $$P(4), P(5), \dots$$. Và cứ tiếp tục như thế.

Chiến lược chơi và lập luận như đã trình bày ở trên vẫn hoạt động hoàn hảo trong tình huống mới này! Với mọi cách phân phối mũ của trọng tài, tất cả các người chơi, ngoại trừ một số hữu hạn người, vẫn đoán được chính xác màu mũ của mình cho dù mỗi người chỉ nhìn thấy một phần của hàng.

Cấu hình của biến thể này có một diễn đạt dựa vào *thời gian*: chiếc mũ của người chơi $$P(n)$$ bây giờ diễn tả trạng thái của thế giới ở thời điểm $$-n$$. Một người chơi duy nhất (*người chơi tạm thời*) ở thời điểm $$-n$$ biết về mọi lịch sử của thế giới tại các thời điểm $$-n - 1, -n - 2, -n - 3, \dots$$ và anh ta tìm cách đoán trạng thái của thế giới hiện tại (màu mũ ở thời điểm $$-n$$).

Chiến lược trên đem lại một kết quả bất ngờ: với thời gian rời rạc, một người quan sát biết về quá khứ có thể dự đoán chính xác trạng thái của thế giới mà chỉ nhầm lẫn cùng lắm là một số lần hữu hạn mà thôi — ngay cả khi các trạng thái của thế giới thay đổi hoàn toàn ngẫu nhiên từ giây này sang giây khác mà không có bất kỳ quy luật logic nào! Nếu các trạng thái chỉ đơn giản là tung đồng xu sấp/ngửa, người chơi tạm thời có thể dự đoán trước kết quả tung đồng xu mà hầu như không bao giờ nhầm. Thật là một tình huống điên rồ!

## 5. Thời gian liên tục

Vào năm 2008, Christopher Hardin và Alan Taylor đã chứng minh một kết quả thậm chí còn đáng lo ngại hơn trong trường hợp thời gian liên tục [1], [2].

Thế giới được mô tả bằng một hàm số $$f(t)$$ với $$t \in \mathbb{R}$$ mô tả thời gian, và $$f(t) \in E$$ (tập các trạng thái có thể của thế giới). Ở thời điểm $$t_0$$, người chơi tạm thời biết được giá trị của $$f(t)$$ với mọi $$t < t_0$$ và cần dự đoán giá trị của $$f(t_0)$$.

Việc sử dụng tiên đề chọn dẫn đến kết luận: tồn tại một phương pháp dự báo đảm bảo người chơi tạm thời luôn luôn đoán được chính xác giá trị của $$f(t)$$, trừ khi $$t$$ thuộc một tập hợp $$S$$ (tập hợp các dự đoán sai) có các tính chất:

- a) $$S$$ là tập đếm được;
- b) $$S$$ có độ đo bằng $$0$$;
- c) $$S$$ không trù mật tại bất kỳ điểm nào.

Cả ba tính chất trên đều diễn tả rằng tập hợp các thời điểm dự đoán sai là vô cùng nhỏ so với các thời điểm dự đoán đúng.

### Thứ tự tốt gần như không thể trên $$\mathbb{R}$$

Một thứ tự tốt trên một tập hợp $$S$$ là một thứ tự trên đó sao cho mọi tập hợp con $$T$$ khác rỗng của $$S$$ đều có một phần tử nhỏ nhất. Thứ tự quen thuộc trên $$\mathbb{N} = \{0, 1, 2, \dots\}$$ là một thứ tự tốt, còn thứ tự thông thường trên $$\mathbb{Z}$$ hay $$\mathbb{R}$$ thì không. Định lý Zermelo (tương đương với tiên đề chọn) khẳng định rằng mọi tập hợp đều có thể sắp thứ tự tốt. Tuy nhiên, mọi nỗ lực nhằm chỉ ra một cách tường minh một thứ tự tốt trên $$\mathbb{R}$$ đều thất bại.

## 6. Nhìn thấy được tương lai

Bằng cách làm mịn hơn phương pháp của mình, Ch. Hardin và A. Taylor thậm chí còn thiết lập những kết quả nghiêm trọng hơn:

- Không cần giả thiết biết *mọi* quá khứ nữa mà chỉ cần biết các giá trị của $$f(t)$$ trong một khoảng nhỏ $$(t_0 - \varepsilon, t_0)$$ có độ dài hữu hạn bất kỳ ngay trước $$t_0$$.
- Người chơi tạm thời không chỉ dự đoán $$f(t_0)$$ mà dự báo được trên một khoảng nhỏ $$[t_0, t_0 + \delta)$$ của tương lai!

Kết quả vẫn còn đúng: bằng cách sử dụng tiên đề chọn, tập hợp các thời điểm dự đoán sai vẫn là đếm được, có độ đo bằng $$0$$ và không trù mật ở bất kỳ đâu — ngay cả khi vũ trụ chỉ là một dãy hỗn độn các trạng thái nối tiếp nhau không theo bất kỳ quy tắc nào!

## Làm sao quay trở lại trạng thái thăng bằng?

Làm thế nào để vượt qua — một cách toán học — điều điên rồ đó? Có thể hình dung nhiều chiến lược biện hộ:

- **Chối bỏ sự vô hạn**, hay ít ra là không sử dụng nó trong một số trường hợp. Tuy nhiên trong vật lý học hiện đại, không ai có cách làm mà không dùng đến sự vô hạn.
- **Từ bỏ lý thuyết tập hợp cổ điển hay chuyển sang toán học kiến tạo.** Điều này sẽ giải quyết các nghịch lý dự đoán, nhưng dẫn đến rắc rối ở hầu khắp các chuyên ngành toán học.
- **Từ bỏ tiên đề chọn.** Giải pháp này vẫn còn cồng kềnh và ít nhà toán học hay vật lý học đồng ý áp dụng.
- **Lập luận rằng chúng ta gán những năng lực phi thực tế cho người chơi tạm thời:** (a) đòi hỏi ký ức vô hạn không đếm được để ghi nhớ toàn bộ khoảng thời gian liên tục của quá khứ; (b) trước khi chơi phải cố định một đại diện trong mỗi gói trong số vô hạn không đếm được gói tin.
- **Lập luận rằng tập hợp các dự đoán sai thực chất lớn hơn trực giác, hoặc trạng thái thế giới không thể đóng gói vào một tập hợp cố định $$E$$, hoặc viện dẫn thuyết tương đối tổng quát / cơ học lượng tử** để phản đối mô hình thời gian liên tục đơn giản này.

Những nghịch lý phi thường này cho thấy lý thuyết tập hợp thông thường là một công cụ tổng quát, tiện lợi, nhưng đôi khi không hợp lý để mô tả thế giới thực. Cần phải cảnh giác với các biểu diễn toán học sử dụng không hạn chế sự vô hạn không mang tính xây dựng. Rõ ràng, những nghịch lý này ít liên quan đến quy nạp trong khoa học tự nhiên, vốn dựa trên giả định rằng vũ trụ được điều khiển bởi các quy luật tự nhiên mà chúng ta cần phải khám phá.

## Tài liệu tham khảo

1. Christopher Hardin and Alan Taylor, "A peculiar connection between the Axiom of Choice and predicting the future," *American Mathematical Monthly*, 115 (2008), 91–96; và "An introduction to infinite hat problems," *Mathematical Intelligencer*, 30 (2008).
2. Christopher Hardin and Alan Taylor, *The Mathematics of Coordinated Inference: A Study of Generalized Hat Problems*, Springer, 2013.
3. Horst Herrlich, *Axiom of Choice*, Lecture Notes in Mathematics 1876, Springer-Verlag, 2006.
