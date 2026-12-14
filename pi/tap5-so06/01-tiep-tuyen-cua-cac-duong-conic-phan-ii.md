---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "tiep-tuyen-cua-cac-duong-conic-phan-ii"
section: "Toán học và Cuộc sống"
title: "Tiếp tuyến của các đường conic trong một số bài toán vật lý (Phần II: Tiếp tuyến của đường ellipse)"
author: "Nguyễn Hoàng Vũ"
pages: "2-7"
lang: vi
permalink: /pi/tap5-so06/tiep-tuyen-cua-cac-duong-conic-phan-ii/
---

*Viện Sinh học và Môi trường Đông Dương.*

## 1. Tiếp tuyến của đường ellipse

Ta hãy cùng nhau đi trả lời câu hỏi: làm thế nào để vẽ tiếp tuyến tại một điểm trên đường ellipse.

![Hình 1. Tiếp tuyến của ellipse](/public/pi/tap5-so06/figures/fig01-tiep-tuyen-ellipse.svg)

*Hình 1. Tiếp tuyến của ellipse.*

Xét một ellipse cho trước với hai tiêu điểm có tọa độ $$A(-c, 0)$$ và $$B(c, 0)$$. Điểm $$M(x, y)$$ nằm trên ellipse này. Nối $$M$$ với $$A$$ và $$B$$, ta có các véc tơ $$\overrightarrow{MA} = (x+c, y)$$ và $$\overrightarrow{MB} = (x-c, y)$$. Các véc tơ đơn vị (véc tơ có độ dài bằng $$1$$) cùng phương, cùng chiều với hai véc tơ này sẽ bằng:

$$\overrightarrow{u_1} = \left(\frac{x+c}{\sqrt{(x+c)^2+y^2}}, \frac{y}{\sqrt{(x+c)^2+y^2}}\right)$$

và

$$\overrightarrow{u_2} = \left(\frac{x-c}{\sqrt{(x-c)^2+y^2}}, \frac{y}{\sqrt{(x-c)^2+y^2}}\right).$$

Xét một nửa ellipse chứa $$M$$. Ta có thể coi $$y$$ là hàm số của $$x$$. Tiếp tuyến tại $$M$$ sẽ có véc tơ chỉ phương $$\vec{v} = (1, y')$$, với $$y'$$ là đạo hàm của $$y$$ theo $$x$$.

Mặt khác:

$$MA + MB = \text{const},$$

$$\sqrt{(x+c)^2+y^2} + \sqrt{(x-c)^2+y^2} = \text{const}.$$

Lấy đạo hàm hai vế ta được:

$$\frac{2(x+c)+2yy'}{2\sqrt{(x+c)^2+y^2}} + \frac{2(x-c)+2yy'}{2\sqrt{(x-c)^2+y^2}} = 0.$$

Nhóm các số hạng ta được:

$$\left(\frac{x+c}{\sqrt{(x+c)^2+y^2}} + \frac{x-c}{\sqrt{(x-c)^2+y^2}}\right) \cdot 1 + \left(\frac{y}{\sqrt{(x+c)^2+y^2}} + \frac{y}{\sqrt{(x-c)^2+y^2}}\right) \cdot y' = 0,$$

hay:

$$(\overrightarrow{u_1} + \overrightarrow{u_2}) \cdot \vec{v} = 0.$$

Mà $$\overrightarrow{u_1} + \overrightarrow{u_2}$$ chính là véc tơ chỉ phương của phân giác của góc $$\widehat{AMB}$$. Vậy ta đã chứng minh được rằng tiếp tuyến tại $$M$$ sẽ vuông góc với phân giác của góc $$\widehat{AMB}$$.

Tính chất vừa chứng minh được giúp ta giải thích hiện tượng “căn phòng thầm thì”. Trong những căn phòng hình ellipse, khi một người đứng ở một tiêu điểm nói rất nhỏ thì một người dù ở cách xa nhưng ở một tiêu điểm khác của ellipse vẫn sẽ nghe rõ người kia nói gì. Hiện tượng này là do sóng âm từ một tiêu điểm bị phản xạ tại vách tường sẽ đến tiêu điểm còn lại (góc tới bằng góc phản xạ theo chứng minh ở trên).

![Hình 2. Căn phòng thầm thì](/public/pi/tap5-so06/figures/fig02-can-phong-tham-thi.svg)

*Hình 2. Căn phòng thầm thì.*

## 2. Định luật 1 của Kepler

Từ tính chất trên của tiếp tuyến ellipse, kết hợp với một số công thức vật lý và một số công thức toán đơn giản, chúng ta sẽ cùng nhau chứng minh một trong ba định luật nổi tiếng của Kepler. Định luật 1 của Kepler (được Kepler công bố năm 1609) như sau:

*Quỹ đạo của một hành tinh quanh Mặt trời là một ellipse với Mặt trời là một tiêu điểm.*

Để chứng minh điều này, trước hết ta cần dùng đến một định luật bảo toàn quan trọng trong vật lý: định luật bảo toàn momen động lượng.

Nhiều bạn đọc sau khi học qua Vật lý ở lớp 10 đều đã quen thuộc với định luật bảo toàn động lượng: khi tổng hợp lực của các ngoại lực tác dụng lên vật bằng $$0$$ thì động lượng của vật không đổi.

Định luật bảo toàn momen động lượng cũng tương tự như vậy: khi tổng momen lực tác dụng lên vật (so với một trục quay) bằng $$0$$ thì momen động lượng của vật so với trục quay đó không đổi. Ở đây, momen động lượng chính là tích có hướng của véc tơ động lượng của vật với véc tơ bán kính (từ trục quay đến vị trí vật): $$m = \vec{v} \times \vec{r}$$. Về mặt độ lớn:

$$L = mvr\sin\alpha \qquad (1)$$

với $$\alpha$$ là góc giữa véc tơ vận tốc và véc tơ bán kính.

Do lực hấp dẫn của Mặt trời lên một hành tinh luôn có phương bán kính nên momen động lượng của hành tinh khi chuyển động quanh Mặt trời là không đổi và ta có $$L = mvr\sin\alpha = \text{const}$$.

Mặt khác, theo định luật bảo toàn năng lượng, tổng động năng và thế năng hấp dẫn (do bị Mặt trời hút) của hành tinh là không đổi (ở đây ta không xét đến lực hấp dẫn giữa các hành tinh, tuy nhỏ hơn nhiều lực hấp dẫn của Mặt trời nhưng cũng có vai trò làm lệch quỹ đạo của các hành tinh khác):

$$\frac{mv^2}{2} - \frac{GMm}{r} = E. \qquad (2)$$

Ở đây, $$G$$ là hằng số hấp dẫn, $$M$$ là khối lượng Mặt trời, $$m$$ là khối lượng hành tinh đang xét. $$-\frac{GMm}{r}$$ là thế năng hấp dẫn do lực hấp dẫn gây ra (đây là chủ đề thú vị mà Pi sẽ bàn đến trong tương lai không xa). Ta hãy xét trường hợp khi $$E < 0$$ (lý do sẽ thể hiện rõ ở phần sau).

Vai trò của vật lý đến đây là kết thúc. Ta hãy tiến hành xử lý dùng toán học. Thay $$(1)$$ vào $$(2)$$, ta được:

$$\frac{L^2}{2mr^2\sin^2\alpha} - \frac{GMm}{r} = E. \qquad (3)$$

Về mặt toán học, ta cần tìm đường cong quỹ tích của các điểm thỏa mãn phương trình $$(3)$$. Trong đó, $$r$$ là khoảng cách từ điểm cần tìm đến một điểm cố định còn $$\alpha$$ là góc giữa tiếp tuyến tại điểm đó với đường cong.

Lúc này, việc chứng minh định luật 1 của Kepler quy về việc chứng minh rằng đường ellipse như trong Hình 1 sẽ thỏa mãn:

$$\frac{C_1}{MA^2\sin^2\alpha} - \frac{C_2}{MA} = -C_3 \qquad (4)$$

với các hằng số $$C_1, C_2, C_3 > 0$$.

![Hình 3. Chứng minh định luật I của Kepler](/public/pi/tap5-so06/figures/fig03-dinh-luat-kepler-1.svg)

*Hình 3. Chứng minh định luật I của Kepler.*

Thật vậy, đặt $$\phi = \widehat{AMB}$$. Do tính chất của tiếp tuyến của ellipse đã chứng minh ở phần 1, vì $$\alpha$$ là góc tạo bởi tiếp tuyến tại $$M$$ với véc tơ $$\overrightarrow{MA}$$, nên $$\sin\alpha = \cos\left(\frac{\phi}{2}\right)$$.

Ta có:

$$\sin^2\alpha = \cos^2\left(\frac{\phi}{2}\right) = \frac{1}{2}(1+\cos\phi).$$

Áp dụng định lý hàm số cosine vào tam giác $$AMB$$:

$$AB^2 = MA^2 + MB^2 - 2MA \cdot MB\cos\phi,$$

$$AB^2 = (MA + MB)^2 - 2MA \cdot MB(1 + \cos\phi)$$

hay:

$$1 + \cos\phi = \frac{H}{2MA \cdot MB}.$$

Ở đây $$H$$ là một hằng số $$> 0$$ do $$AB$$ và tổng $$MA + MB$$ đều là không đổi với hình ellipse. Ta có:

$$MB = \frac{H}{2MA(1 + \cos\phi)}.$$

Mà $$MA + MB = T > 0$$ không đổi nên:

$$MA + \frac{H}{2MA(1 + \cos\phi)} = T,$$

$$\frac{H}{4MA\sin^2\alpha} + MA = T,$$

$$\frac{H}{4MA^2\sin^2\alpha} - \frac{T}{MA} = -1. \qquad (5)$$

$$(5)$$ và $$(4)$$ là hai phương trình có dạng giống nhau.

Vậy là ta đã chứng minh được định luật 1 Kepler bằng cách sử dụng:

- Định luật bảo toàn momen động lượng và định luật bảo toàn năng lượng;
- Tính chất về góc của tiếp tuyến của ellipse ở mục 1;
- Tính chất tổng khoảng cách đến 2 tiêu điểm là không đổi của ellipse;
- Định lý hàm số cosine trong tam giác $$AMB$$;
- Công thức liên hệ giữa $$\sin\alpha$$ và $$\cos 2\alpha$$.

Những chứng minh cho định luật 1 của Kepler trong các sách giáo trình vật lý học hoặc thiên văn học thường sử dụng các công thức của toán cao cấp và phức tạp hơn nhiều. Có thể thấy, việc kết hợp các định luật vật lý và các công thức toán sơ cấp một cách khéo léo có thể mang đến hiệu quả đáng kinh ngạc.

## 3. Các quỹ đạo dạng conic

Định luật 1 của Kepler là một bước tiến cực kì quan trọng của vật lý. Lần đầu tiên trong lịch sử khoa học, con người đã có thể xác định được dạng quỹ đạo của các hành tinh quay quanh Mặt trời. Nó cũng đúng với tất cả các vật thể chuyển động dưới tác dụng của lực hấp dẫn từ một vật thể khác như Mặt trăng và các vệ tinh nhân tạo quanh Trái đất.

![Hình 4. Các hành tinh chuyển động quanh Mặt trời với quỹ đạo ellipse](/public/pi/tap5-so06/figures/fig04-quy-dao-hanh-tinh.svg)

*Hình 4. Các hành tinh chuyển động quanh Mặt trời với quỹ đạo ellipse. Mặt trời nằm ở một tiêu điểm của quỹ đạo.*

Trong quá trình chứng minh trên, ta đã xét trường hợp $$E < 0$$ ở phương trình $$(2)$$. Vậy còn các trường hợp khác thì sao?

Trước hết, ta thấy rằng thế năng hấp dẫn $$-\frac{GMm}{r}$$ có giá trị âm còn động năng có giá trị dương. Dấu âm của thế năng biểu diễn việc hành tinh sẽ bị Mặt trời hút về gần phía mình. Giá trị $$E < 0$$ của tổng năng lượng cho thấy rằng hành tinh sẽ luôn không thoát khỏi lực hấp dẫn của Mặt trời. Điều này thể hiện rõ ở quỹ đạo kín dạng ellipse.

Ta hãy xét trường hợp $$E = 0$$. Khi đó, $$(4)$$ trở thành:

$$\frac{C_1}{MA^2\sin^2\alpha} - \frac{C_2}{MA} = 0$$

hay

$$MA\sin^2\alpha = C_4 > 0. \qquad (6)$$

Ta sẽ chứng minh quỹ đạo lúc này là một đường parabol.

![Hình 5. Trường hợp E = 0, quỹ đạo là một parabol](/public/pi/tap5-so06/figures/fig05-quy-dao-parabol.svg)

*Hình 5. Trường hợp $$E = 0$$, quỹ đạo là một parabol.*

Xét một parabol có tiêu điểm $$A$$ và đường directrix là $$d$$. Lấy điểm $$M$$ trên parabol và kẻ tiếp tuyến. Đường vuông góc với $$d$$ tại $$M$$ cắt $$d$$ ở $$B$$. Góc giữa tiếp tuyến và véc tơ $$\overrightarrow{MA}$$ là $$\alpha$$. Do tính chất của tiếp tuyến của parabol, $$\widehat{AMB} = 2\alpha$$.

Ta có:

$$MA\sin^2\alpha = \frac{MA}{2}(1 - \cos 2\alpha) = \frac{1}{2}(MA - MA\cos\phi) = \frac{1}{2}(MA - ME).$$

Mà $$MA = MB$$ theo định nghĩa hình học của parabol nên

$$MA\sin^2\alpha = \frac{1}{2}(MB - ME) = \frac{1}{2}EB.$$

Có thể thấy, $$EB$$ cũng bằng khoảng cách từ $$A$$ đến đường thẳng $$d$$. Do đó, $$MA\sin^2\alpha$$ có giá trị không đổi. Ta đã chứng minh được $$(6)$$. Khi vận tốc của vật thể đạt đến một giá trị đủ lớn $$v = \sqrt{\frac{2GM}{r}}$$, nó sẽ thoát khỏi lực hấp dẫn theo quỹ đạo parabol.

Vậy còn khi vận tốc của vật lớn hơn giá trị này thì sao? Lúc đó, $$(4)$$ sẽ trở thành:

$$\frac{C_1}{MA^2\sin^2\alpha} - \frac{C_2}{MA} = C_3 \qquad (7)$$

với $$C_1, C_2, C_3 > 0$$.

Ta sẽ chứng minh rằng đây là một quỹ đạo dạng hyperbol.

![Hình 6. Trường hợp E > 0, quỹ đạo là một hyperbol](/public/pi/tap5-so06/figures/fig06-quy-dao-hyperbol.svg)

*Hình 6. Trường hợp $$E > 0$$, quỹ đạo là một hyperbol.*

Dùng cách chứng minh tương tự như cho ellipse, ta có thể chứng minh được rằng tiếp tuyến tại điểm $$M$$ trên một đường hyperbol có hai tiêu điểm là $$A$$ và $$B$$ sẽ là phân giác của góc $$\widehat{AMB}$$ (chứ không vuông góc như trường hợp ellipse).

Đặt $$\phi = \widehat{AMB}$$, áp dụng định lý hàm số cosine cho tam giác $$AMB$$:

$$AB^2 = MA^2 + MB^2 - 2MA \cdot MB\cos\phi,$$

$$AB^2 = (MA - MB)^2 + 2MA \cdot MB(1 - \cos\phi),$$

$$AB^2 = (MA - MB)^2 + 4MA \cdot MB\sin^2\frac{\phi}{2}.$$

Do $$\alpha = \frac{\phi}{2}$$ nên:

$$MB = \frac{H}{MA\sin^2\alpha}$$

với $$H > 0$$ là hằng số.

Xét nhánh hyperbol chứa $$M$$ (bên trái trong trường hợp này):

$$MB - MA = T > 0,$$

$$\frac{H}{MA\sin^2\alpha} - MA = T,$$

$$\frac{H}{MA^2\sin^2\alpha} - \frac{T}{MA} = 1.$$

Và ta thu được một phương trình có dạng giống với $$(7)$$. Khi vận tốc vật đủ lớn để động năng của nó thắng được thế năng hấp dẫn thì nó sẽ thoát khỏi vật thể hút nó với một quỹ đạo dạng hyperbol.

Một điều đáng chú ý là nhà văn Jules Verne, tác giả của nhiều tiểu thuyết viễn tưởng nổi tiếng như “Hai vạn dặm dưới biển”, đã trình bày một số tính toán về vận tốc cần thiết để đưa một vật thể thoát khỏi Trái đất và đi lên Mặt trăng trong cuốn tiểu thuyết “Từ Trái đất lên Mặt trăng” của mình.

Các tính toán của ông trong tiểu thuyết cho kết quả $$11067\text{ m/s}$$, một kết quả tương đối chính xác. Ông cũng đã dự đoán được rằng nước Mỹ (đất nước tổ chức đưa người lên Mặt trăng trong cuốn tiểu thuyết, một dự đoán cũng trùng hợp với lịch sử sau này) sẽ tiến hành phóng phi thuyền ở Florida, do vị trí này gần với xích đạo nhất.

Thật vậy, khi phóng vật thể cùng với chiều quay của Trái đất, ta có thể lợi dụng chuyển động quay của Trái đất để tăng thêm vận tốc của vật thể khi nó đi vào vũ trụ còn khi phóng ngược chiều quay thì vận tốc cần thiết ở mặt đất của ta sẽ phải tăng lên. Do vận tốc quay của Trái đất ở xích đạo là lớn nhất, nên các vị trí phóng tên lửa lên vũ trụ của các nước đều đặt ở những nơi có vĩ độ thấp nhất của mình.

Ngày nay, những bài toán cần giải quyết về quỹ đạo của vật thể, đặc biệt là cho các vệ tinh đến các khu vực khác của hệ Mặt trời, càng ngày càng trở nên phức tạp. Vì vậy, Toán học và tính toán khoa học lại càng thể hiện vai trò thiết yếu trong quá trình khám phá vũ trụ của con người.

## 4. Lời kết

Trong phần trước và phần này của bài viết, chúng ta đã cùng tìm hiểu nhiều bài toán thực tiễn khác nhau có liên quan đến tiếp tuyến của các đường conic. Tác giả mong rằng những bài toán này sẽ giúp việc dạy và học về các đường conic trở nên hấp dẫn hơn. Xung quanh chủ đề về các đường cong này còn rất nhiều nội dung hay và lý thú mà Pi sẽ mang đến với bạn trong các số sau.
