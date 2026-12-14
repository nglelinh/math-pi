---
layout: pi_article
issue_slug: "tap1-so03"
volume: 1
issue: 3
year: 2017
slug: "03-bai-toan-brachistochrone"
section: "Toán học và Đời sống"
title: "Bài toán Brachistochrone: Từ lời thách đố đến điều khiển tối ưu"
author: "Nguyễn Bảo Huy"
pages: "11–14"
lang: vi
permalink: /pi/tap1-so03/03-bai-toan-brachistochrone/
---

### Lời thách đố những nhà toán học xuất sắc nhất thế giới

Số Tháng Sáu năm 1696 của tờ *Acta Eruditorum* có đăng một bài toán như sau:

> Cho một chất điểm trượt không ma sát dưới tác dụng của trọng lực. Tìm hình dạng của mặt trượt sao cho thời gian vật trượt từ điểm $$A$$ đến điểm $$B$$ là nhỏ nhất.

![Minh họa bài toán brachistochrone](/public/pi/tap1-so03/figures/brachistochrone.svg)

*Hình 1: Minh họa bài toán brachistochrone.*

Thoạt nhìn thì tưởng như đơn giản, nhưng nó không hề tầm thường. Đi kèm bài toán là một lời thách đố như sau (tạm dịch từ bản dịch tiếng Anh, bản gốc là tiếng Latin):

> “Tôi, Johann Bernoulli, gửi đến những nhà toán học xuất sắc nhất thế giới. Đối với những con người thông tuệ, không có gì hấp dẫn hơn một bài toán hiểm hóc nan giải, mà lời giải đúng sẽ đem đến cho chủ nhân của nó danh vọng và trường tồn như một tượng đài. Ta đã thấy những ví dụ, như Pascal, Fermat, v.v.. Tôi mong rằng sẽ có được sự ghi nhận của cộng đồng khoa học, khi đặt trước mặt những nhà toán học xuất sắc nhất của thời đại chúng ta một bài toán thử thách các phương pháp và sức mạnh trí tuệ của họ. Nếu ai đó gửi cho tôi lời giải của bài toán này, tôi sẽ tuyên bố công khai, với những lời ngợi ca xứng đáng.”

Cuối cùng, có 5 (năm) nhà toán học đã gửi lời giải cho Johann Bernoulli là:

- Newton, bác này đã quen thuộc với hầu như tất cả mọi người.
- Jacob Bernoulli, anh trai của bác Johann, tác giả của Luật Số lớn trong lý thuyết Xác suất.
- Leibniz, bác này độc lập phát minh phép tính vi phân và tích phân (và tranh chấp cùng với Newton), bác còn là một nhà triết học.
- l’Hôpital, chính là bác đưa ra quy tắc tính giới hạn $$0/0$$ và $$\infty/\infty$$ quen thuộc.
- Tschirnhaus, bác này là một nhà toán học, nhà vật lý, bác sĩ và nhà triết học tài ba.

Để giải bài toán, Jacob Bernoulli đã phát minh ra một phương pháp mới, mà sau này Euler đã tinh chế lại, dẫn đến sự ra đời của một lĩnh vực toán học quan trọng là phép tính biến phân (*calculus of variations*), và từ đó dẫn tới các ứng dụng trong lý thuyết điều khiển tối ưu (*optimal control*).

### Có phải là bài toán tối ưu hóa?

Bài toán brachistochrone đặt ra mục đích đạt được thời gian nhanh nhất, vậy phải chăng nó là một bài toán tối ưu hóa (*optimization*)? Một bài toán tối ưu hóa được phát biểu như sau:

Cho $$J$$ là một hàm số của biến $$x$$:

$$J = J(x).$$

Tìm giá trị của $$x$$ mà tại đó $$J(x)$$ đạt giá trị nhỏ nhất (hoặc lớn nhất, thì cũng quy được về bài toán nhỏ nhất).

Hàm số $$J$$ này được gọi là *hàm mục tiêu* (*cost function*). Trong ứng dụng, nó có thể là chi phí sản xuất, thời gian đáp ứng, năng lượng cần thiết, năng lượng tổn thất, v.v. Tối ưu hóa là một lĩnh vực toán ứng dụng được phát triển liên tục cho đến nay.

Bài toán brachistochrone lại không phát biểu thành bài toán tối ưu hóa như vậy được. Vì cái cần tìm là cả *một quỹ đạo* của chất điểm, chứ không phải chỉ là một giá trị $$x$$. Quỹ đạo đó chính là đồ thị của một hàm số của $$x$$, ký hiệu là $$f(x)$$. Như vậy, bài toán được phát biểu như sau:

Tìm hàm số $$f(x)$$ sao cho:

$$J = J(f(x))$$

đạt giá trị nhỏ nhất.

Lúc này, $$J$$ là một “hàm số của hàm số”, được đặt tên mới là *phiếm hàm* (*functional*, còn *hàm số* là *function*). Việc tìm một hàm số để cực tiểu hóa một phiếm hàm chính là nội dung của *phép tính biến phân*.

### Tại sao lại liên quan đến điều khiển tối ưu?

**Bài toán điều khiển**

Trước khi nói tới điều khiển tối ưu, ta nói một chút về điều khiển. Đối tượng của điều khiển là một hệ có đầu vào và đầu ra; mục đích của điều khiển là tác động tới đầu vào, gọi là *luật điều khiển*, sao cho đầu ra có chất lượng như mong muốn (xem Hình 3). Ví dụ, khi ta điều chỉnh chân/tay ga để chiếc xe đạt tới tốc độ 60 km/h thì đó chính là điều khiển; đối tượng là chiếc xe, người lái xe là bộ điều khiển.

![Cấu trúc một hệ điều khiển](/public/pi/tap1-so03/figures/control-system-block.svg)

*Hình 3: Cấu trúc một hệ điều khiển.*

Làm sao để thực hiện được việc đó một cách *tự động* (chẳng hạn như xe tự lái đang là trào lưu phát triển hiện nay)? Lúc đó ta cần đến Toán học. Mối quan hệ giữa đầu vào và đầu ra cần được biểu diễn bởi các phương trình toán học, việc làm này gọi là *mô hình hóa* (*modeling*). Đối tượng của điều khiển trong thực tế luôn là các *hệ động lực* (*dynamical system*), chúng có mô hình toán học tổng quát như sau:

$$\frac{\mathrm{d}x(t)}{\mathrm{d}t} = f(x(t), u(t)),$$

trong đó:

- $$u$$ là đầu vào của đối tượng, cũng là biến điều khiển cần tác động.
- $$x$$ là biến trạng thái, cũng là đầu ra của đối tượng cần được điều khiển. Nói một cách chặt chẽ thì đầu ra là những trạng thái mà ta đo được. Để tránh những tiểu tiết về kỹ thuật, ở đây ta coi trạng thái là đầu ra của hệ.
- $$t$$ là thời gian. $$x(t)$$ và $$u(t)$$ là các hàm số, tức là giá trị của chúng biến đổi theo thời gian.
- $$\mathrm{d}/\mathrm{d}t$$ là phép tính đạo hàm (theo biến số là thời gian $$t$$). Phương trình có chứa đạo hàm gọi là *phương trình vi phân* (*differential equation*). Đạo hàm đặc trưng cho *xu thế biến thiên* của hàm số (chiều tăng hay giảm, tốc độ biến thiên nhanh hay chậm).

Phương trình này có ý nghĩa rằng: *sự biến thiên của trạng thái phụ thuộc vào bản thân trạng thái đó (tức là đặc tính tự thân vốn có của hệ thống) và phụ thuộc vào đầu vào tác động lên hệ thống.*

Lấy nguyên hàm ở cả hai vế của phương trình trên, ta sẽ được:

$$x(t) = \int f(x(t), u(t)) \, \mathrm{d}t.$$

Phương trình này lại có ý nghĩa rằng: trạng thái hiện tại là *sự tích lũy* của các trạng thái và đầu vào trong quá khứ của hệ thống, chứ không phải chỉ là kết quả của những tác động đầu vào ở thời điểm hiện tại.

Ta hình dung các tính chất này của hệ động lực qua hình ảnh quen thuộc của Định luật 2 Newton trong Hình 4. Tác động đầu vào là lực $$F(t)$$, biến trạng thái là vận tốc $$v(t)$$, đặc trưng động học của hệ là khối lượng $$M$$ (mang ý nghĩa là *quán tính* của hệ).

![Hệ động lực minh họa bằng Định luật 2 Newton](/public/pi/tap1-so03/figures/newton-second-law-system.svg)

*Hình 4: Hệ động lực minh họa bằng Định luật 2 Newton.*

Sự biến thiên của vận tốc (tức là gia tốc) phụ thuộc vào lực tác động và khối lượng của hệ.

Mặt khác, dù ta có tác động một lực lớn đến đâu đi chăng nữa thì hệ vẫn cần một khoảng thời gian tích lũy năng lượng để thay đổi vận tốc của nó. Nếu muốn thay đổi vận tốc *ngay lập tức* thì lực phải *lớn vô cùng*, đó là điều bất khả thi trong thực tế. Đó là những đặc tính phổ quát của các hệ động lực trong tự nhiên, khiến cho bài toán điều khiển trở nên thú vị.

Đáp ứng đầu ra của hệ chính là nghiệm $$x(t)$$ của phương trình vi phân nói trên. Thông thường, nếu chỉ có một mình đối tượng thì đáp ứng này không như ta mong muốn. Đó là lý do ta cần thiết kế bộ điều khiển với một lượng đặt mong muốn, tín hiệu phản hồi, và một *mô hình toán học của bộ điều khiển* đó. Về bản chất, điều đó có nghĩa là ta cần có một hệ phương trình vi phân mới của cả hệ thống, thay cho mô hình của riêng đối tượng. Hệ phương trình mới này sẽ được tính toán (thiết kế bộ điều khiển) sao cho nghiệm của nó có đặc tính như mong muốn.

**Điều khiển tối ưu**

Bài toán điều khiển cổ điển đặt ra mục đích đưa hệ thống đến trạng thái mong muốn. Trong khi đó, bài toán điều khiển tối ưu muốn điều khiển trạng thái của hệ sao cho một số *chỉ tiêu chất lượng* đạt tối ưu (tốt nhất). Bài toán điều khiển tối ưu được phát biểu như sau:

Tìm luật điều khiển $$u(t)$$ tác động vào hệ thống có mô hình toán học:

$$\frac{\mathrm{d}x(t)}{\mathrm{d}t} = f(x(t), u(t)),$$

sao cho hàm mục tiêu (phản ánh các chỉ tiêu chất lượng cần đạt):

$$J = J(x(t), u(t)),$$

đạt giá trị nhỏ nhất.

Ta thấy:

- $$J$$ là một hàm số của thời gian $$t$$;
- $$J$$ lại là một phiếm hàm của $$x(t)$$ và $$u(t)$$.

Cái ta cần tìm không phải là một thời điểm $$t$$ nào đó mà hàm $$J$$ đạt giá trị nhỏ nhất. Cái ta cần tìm là cả một luật điều khiển $$u(t)$$, là một hàm số, khiến cho phiếm hàm $$J$$ đạt giá trị nhỏ nhất. Bởi vậy, có thể ứng dụng phép tính biến phân nói ở trên để làm việc này. Điều này đã được nhà toán học Liên Xô Pontryagin thực hiện với *nguyên lý cực đại* mang tên ông. Đây là một trong hai trụ cột của điều khiển tối ưu cổ điển. Trụ cột còn lại là *quy hoạch động* (*dynamic programming*) của Bellman, nhà toán học người Mỹ, cùng thời với Pontryagin. Nếu có dịp ta sẽ nói tiếp về những chuyện này.

Quay lại bài toán *brachistochrone*, hệ có thể được mô hình hóa với vận tốc và vị trí của chất điểm là các biến trạng thái, thời gian di chuyển là phiếm hàm mục tiêu cần tối ưu, và hình dáng của mặt trượt là biến điều khiển. (Các thành phần của trọng lực tác dụng lên chất điểm là hàm của mặt trượt). Ta thấy rằng một bài toán khi phát biểu lên thì không thấy liên quan đến khái niệm “điều khiển”, nhưng lại hoàn toàn có thể giải quyết bằng kỹ thuật điều khiển. Và khi đã được “định dạng” (*problem formulation*) dưới dạng một bài toán điều khiển tối ưu thì ta có thể giải bài toán đó không chỉ bằng phép biến phân và nguyên lý Pontryagin, mà còn có thể sử dụng rất nhiều kỹ thuật khác của điều khiển tối ưu. Ta tạm khép lại câu chuyện ở đây với một câu nói của John Dewey.

> “Một bài toán, hay vấn đề, nếu được đặt ra đúng cách thì đã giải quyết được một nửa”
>
> *“A problem well put is half-solved”*
>
> **JOHN DEWEY**

### Lời người viết

Các thông tin lịch sử và chuyên môn được tham khảo từ các nguồn tài liệu. Bạn đọc quan tâm có thể dễ dàng tìm kiếm qua những từ khóa đã được cung cấp bằng tiếng Anh. Bài này được viết với mục đích đảm bảo bạn đọc không cần biết về điều khiển và chỉ cần những kiến thức cơ bản của toán phổ thông là có thể hiểu được. Nếu bạn thấy hay và dễ hiểu thì đó là do sức hấp dẫn của Toán và kỹ thuật điều khiển. Nếu bạn thấy dở và khó hiểu thì đó là do lỗi của tôi.
