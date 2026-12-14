---
layout: pi_article
issue_slug: "tap1-so04"
volume: 1
issue: 4
year: 2017
slug: "03-cac-doi-xung-c-p-va-t"
section: "Toán học và Đời sống"
title: "Các đối xứng C, P và T đã “chui” vào toán học thế nào?"
author: "Nguyễn Ái Việt"
pages: "7–12"
lang: vi
permalink: /pi/tap1-so04/03-cac-doi-xung-c-p-va-t/
---

Đối xứng $$P$$ (còn gọi là đối xứng gương) mà chúng ta đã quen thuộc trong trường phổ thông gắn liền với bảo toàn tính chẵn lẻ trong vật lý hạt sơ cấp. Bên cạnh đối xứng $$P$$, còn có đối xứng $$C$$ và $$T$$, gắn liền với việc tổng quát hóa các phép biến đổi Lorentz của lý thuyết tương đối hẹp thành nhóm $$SO(3,1)$$, đem lại những phát hiện rất lý thú về tự nhiên. Trong ứng dụng Toán học, những vấn đề đơn giản nhất cũng chứa đựng những chân lý sâu xa, mà mỗi bước suy luận đều phải phân tích ý nghĩa một cách cẩn thận dựa trên hiểu biết các khái niệm toán học một cách tinh tế.

### Đối xứng gương

Đối xứng gương có thể hiểu một cách đơn giản là khi bạn quan sát thế giới qua một cái gương. Nếu mọi hiện tượng quan sát được trong gương đều có thể dùng để suy ra các hiện tượng trong thế giới thực, thậm chí tồn tại trong thế giới thực, chúng ta sẽ có đối xứng gương hoàn hảo. Một cô gái có nốt ruồi trên má bên trái trong gương, trong thực tế sẽ có nốt ruồi trên má bên phải. Trong gương cầu thủ Hà Lan Robben sẽ thuận chân phải.

Trong Hình 1 có 3 bộ mặt. Bộ mặt thứ nhất là của một người thực không có đối xứng gương. Hai bộ mặt sau có đối xứng gương sinh từ hai nửa của bộ mặt thứ nhất. Như vậy, để thấy rằng đối xứng là vẻ đẹp toán học, nhưng cũng đem lại sự nhàm chán trong thực tế.

Hồi học phổ thông, suýt nữa thì tôi mất hết hứng thú học môn toán vì một lý do có liên quan đến đối xứng gương. Hồi đó học tới trường hợp bằng nhau cạnh cạnh cạnh của tam giác. Tôi bèn cắt hai hình tam giác bằng giấy có cạnh bằng nhau và thử chồng khít chúng lên nhau. Thật không may là giấy thời bấy giờ hai mặt không giống nhau như bây giờ, một mặt trơn và một mặt sần sùi sẫm màu. Tôi không thể nào “chồng khít” được hai tam giác lên nhau. Vì vậy, tôi kết luận là Toán học trong sách không đúng với thực tiễn, không phải là chặt chẽ về logic.

Bây giờ thì tôi hiểu, là hai tam giác đối xứng gương có ba cạnh bằng nhau chỉ có thể chồng khít lên nhau trong không gian 3 chiều và phải giả thiết mặt phía bên kia cũng vẫn là tam giác đó. Nếu như vậy một vật thể ba chiều thì không thể chồng khít lên ảnh đối xứng gương của nó trong không gian 3 chiều được. Vì vậy, việc dùng giấy có hai mặt khác nhau quyết định hai hình tam giác có thể chồng khít lên nhau hay không.

Tại Disney Land, có một trò chơi rất thú vị là “Đoàn tàu ma”. Bạn ngồi trên một đoàn tàu chạy bên cạnh một bức tường bằng gương và quan sát chính mình. Bỗng nhiên bạn sẽ thấy trong gương có một con ma gớm ghiếc xuất hiện, ngồi trên vai bạn nhăn nhở cười. Bất giác, bạn sẽ hoảng sợ nhìn lên vai mình. Cố nhiên là không có gì. Như vậy ảnh trong gương không nhất thiết phải giống hệt sự vật ngoài đời trong mọi hoàn cảnh.

Câu hỏi đặt ra là liệu trong gương có thể có những việc không hề có trong thực tế hay không. Cố nhiên trong thực tế, sẽ có các cầu thủ thuận chân phải và các cô gái có nốt ruồi trên má trái. Tuy nhiên một cô gái hoặc một cầu thủ giống hệt như trong gương chưa chắc đã có trong đời thật. Thế giới thực của chúng ta không đối xứng gương hoàn toàn mà người ta chỉ có cảm giác như vậy vì đối xứng gương chỉ gần đúng thôi. Chúng bị vi phạm chút ít. Cũng giống như các hợp âm “chỏi” trong âm nhạc, tự thân chúng là chói tai nhưng phối hợp với các hợp âm chính, làm bài nhạc đỡ nhàm chán. Thế giới đẹp đẽ không phải bởi vì nó hoàn toàn đối xứng, mà bởi nó gần đối xứng với một chút ít vi phạm. Nếu mọi cô gái và mọi cầu thủ đều giống nhau, thế giới này sẽ buồn tẻ đến mức nào cho dù mỗi cô gái đều là một trang tuyệt sắc, mỗi cầu thủ đều là một Lionel Messi.

Trong thế giới vi mô của vật chất, vi phạm đối xứng gương còn trở nên quan trọng hơn. Từ năm 1899, Ernest Rutherford đã phát hiện ra rã bê-ta: mọi hạt nhân nguyên tử đều phát ra electron. Do hạt nhân nguyên tử trước và sau khi phát xạ có năng lượng xác định, năng lượng của hạt electron phát ra cũng phải xác định. Nhưng trong thực tế người ta quan sát được năng lượng của hạt electron trong rã bê-ta là liên tục. Điều đó suy ra là trong rã này phải có thêm một hạt thứ ba, không có khối lượng, không có điện tích là neutrino. Người phát hiện ra điều này năm 1930 là Wolfgang Pauli. Đến năm 1956, sự tồn tại của neutrino mới được chứng minh bằng thực nghiệm.

![Hình 2: Phân rã bê-ta](/public/pi/tap1-so04/figures/fig-03-hinh-2.svg)

Các hạt cơ bản có một tính chất là phân cực phải hoặc phân cực trái, tương tự như người thuận tay trái hoặc thuận tay phải. Ảnh trong gương của hạt phân cực phải sẽ có phân cực trái và ngược lại. Người ta quan sát được trong rã bê-ta, neutrino luôn có phân cực trái. Điều đó có nghĩa là hiện tượng rã bê-ta với neutrino “thuận tay phải” chỉ có trong gương chứ không có trong thực tế.

Đó chính là nội dung định luật vi phạm bảo toàn tính chẵn lẻ do Chen Ning Yang và Tsung Dao Lee tìm ra năm 1956. Các ông đã nhận giải thưởng Nobel do phát hiện này. Đó là một phát kiến lớn, nhưng dựa trên một khái niệm sơ cấp là đối xứng gương. Trong mọi khái niệm đơn giản nhất, đều chứa đựng những điều đáng suy nghĩ sâu xa, và đều có thể dẫn tới những phát kiến lớn. Thậm chí các tư tưởng triết học sâu sắc thay đổi cách nhìn, cách nghĩ của một thời đại.

### Đối xứng T và C

Về mặt toán học, đối xứng gương $$P$$, là phép đổi chiều của các trục tọa độ không gian. Nếu chúng ta có một lý thuyết toán học mô tả bởi các phương trình, công thức trong một hệ tọa độ 3 chiều $$(x, y, z)$$ và nếu mọi phương trình, công thức giữ nguyên khi chúng ta thay đổi tọa độ $$(-x, -y, -z)$$ thì khi đó lý thuyết có đối xứng $$P$$.

Tương tự, đối xứng $$T$$ là đối xứng nghịch đảo chiều thời gian, khi chúng ta thay biến thời gian $$T$$ trong lý thuyết bằng $$-t$$. Điều đó tương tự với việc chúng ta xem một bộ phim quay ngược. Cảnh người nhảy từ trên mái nhà xuống đất, sẽ thành cảnh nhảy giật lùi từ mặt đất lên mái nhà.

Do dòng thời gian trong thực tế không thể đảo ngược, việc nghiên cứu trực tiếp đối xứng $$T$$ khó hơn đối xứng $$P$$ nhiều. Do đó vi phạm đối xứng $$T$$ thường được nghiên cứu gián tiếp thông qua tổ hợp của đối xứng $$P$$ và một đối xứng khác gọi là đối xứng $$C$$.

Phép biến đổi đối xứng $$C$$ là phép liên hợp điện tích có liên quan tới việc biến đổi giữa vật chất và phản vật chất. Để hiểu sâu sắc đối xứng này, chúng ta cần biết thêm chút ít kiến thức về toán học và vật lý hiện đại mà tôi sẽ trình bày trong một dịp khác. Ở đây tôi sẽ chỉ nêu các ý tưởng chính.

Năm 1928, Paul A.M. Dirac đã tìm được phương trình sau này mang tên ông để mô tả electron. Tuy nhiên, khi giải phương trình này, Dirac phát hiện ra có các nghiệm, mô tả một đối tượng mà khoa học chưa từng biết tới. Đây là một hạt có điện tích ngược dấu, nhưng có các tính chất khác hoàn toàn giống với electron. Sau này người ta phát hiện ra hạt này trong thực tế và gọi nó là hạt positron. Một cách tổng quát, mọi hạt vật chất đều có một phản hạt đi kèm, có điện tích ngược dấu. Nói rộng hơn nữa, thế giới của chúng ta có vật chất và phản vật chất. Về một mặt nào đó đối xứng $$C$$ không liên quan tới hình học một cách trực quan như các đối xứng $$P$$ và $$T$$.

Người ta kể rằng, hồi nhỏ Dirac tham gia một cuộc thi toán, có bài tính đố số cá câu được bằng một phương trình bậc hai. Phương trình này có một nghiệm âm và một nghiệm dương. Dirac lơ đễnh viết cả nghiệm âm vào đáp số và bị chế diễu. Khi tìm ra nghiệm phản vật chất của phương trình Dirac, hẳn ông vẫn còn nhớ về số âm con cá. Chắc hẳn ông vẫn chưa “tâm phục khẩu phục” và vẫn tìm ý nghĩa thực tế của số con cá âm. Tôi có quan điểm tương tự:

Nếu một phương trình mô tả một quy luật thực tế, mọi nghiệm của nó đều có ý nghĩa thực tiễn nào đó.

Chúng ta cũng có thể đặt các câu hỏi: Liệu đối xứng $$C$$ có bị vi phạm? Liệu có hạt nào không có phản vật chất hay không? Câu trả lời không hoàn toàn hiển nhiên.

Cho đến nay, người ta vẫn cho rằng thế giới vật lý của chúng ta đối xứng với tổ hợp của ba phép đối xứng $$CPT$$. Các định luật vật lý mô tả bằng các công thức toán học mà chúng ta biết đều bất biến với phép biến đổi $$CPT$$. Tuy nhiên, cho đến nay chúng ta đã biết rằng đối xứng $$P$$ bị vi phạm, tức là tổ hợp $$CT$$ cũng bị vi phạm.

Vi phạm đối xứng $$CP$$ được tìm thấy trong Mô hình Chuẩn (Standard Model) và được kiểm nghiệm trong thực tiễn. Điều đó cũng có nghĩa là đối xứng $$T$$ bị vi phạm.

Chúng ta chưa biết nhiều về đối xứng $$C$$ riêng rẽ, do phản vật chất cũng có phân cực ngược với vật chất. Phản vật chất và vật chất liên hệ qua đối xứng $$CP$$. Thế giới của chúng ta hình thành nhờ vi phạm đối xứng $$CP$$. Nếu vật chất và phản vật chất là cân bằng và đối xứng $$CP$$ là tuyệt đối, thế giới của chúng ta đã không tồn tại, do vật chất và phản vật chất sẽ hủy lẫn nhau để sinh năng lượng, như trong các lò phản ứng hiện nay.

Ý nghĩa toán học sâu xa của các đối xứng $$C$$, $$P$$ và $$T$$ từ đâu mà có? Từ đâu mà chúng lại được thừa nhận là hiển nhiên trong vật lý để rồi sau đó, người ta lại phải cố công phát hiện rằng các đối xứng này thực tế bị vi phạm.

### Phép biến đổi Lorentz

Năm 1905, Einstein công bố Thuyết tương đối hẹp. Đây là công trình đỉnh cao tổng kết kết quả sáng tạo của ba nhà bác học vĩ đại Henrik Lorentz, Henri Poincaré và Albert Einstein.

Ngày nay chúng ta có thể hiểu lý thuyết tương đối hẹp dễ dàng dựa trên các phép quay trong không gian Minkowski 4 chiều mô tả bằng các tọa độ $$(x, y, z, t)$$, trong đó $$x, y, z$$ là các tọa độ không gian còn $$T$$ là thời gian. Không gian Minkowski $$M^4$$ hoàn toàn tương đương với không gian Euclid $$R^4$$, chỉ có một khác biệt duy nhất là khoảng trong không gian này được định nghĩa như sau

$$d^2 = x^2 + y^2 + z^2 - c^2 t^2. \qquad (1)$$

Khác biệt là ở dấu âm và có sự xuất hiện của vận tốc ánh sáng $$c = 300.000\text{ km/s}$$.

Các phép quay Lorentz giữ bất biến khoảng trong không gian Minkowski, tương tự như các phép quay giữ nguyên khoảng cách thông thường trong không gian Euclid. Do đó, các quay Lorentz đảm bảo vận tốc ánh sáng trong mọi hệ quy chiếu và theo mọi phương là không đổi. Điều này đã được các nhà vật lý Albert Michelson và Edward Morley kiểm chứng bằng thực nghiệm từ năm 1887.

Trong không gian Minkowski có 6 phép quay, 3 phép quay trong các mặt phẳng $$(x, y)$$, $$(y, z)$$ và $$(z, x)$$, 3 phép quay Lorentz trong các mặt phẳng $$(x, t)$$, $$(y, t)$$ và $$(z, t)$$. Poincaré là người đầu tiên nhận ra rằng các phép quay Lorentz chính là phép biến đổi một hệ quy chiếu thành một hệ quy chiếu khác chuyển động quán tính so với nó với một vận tốc không đổi. Như vậy các phép quay Lorentz là để chuyển đổi các tọa độ giữa các hệ quy chiếu chuyển động đều so với nhau, và đảm bảo vận tốc ánh sáng trong mọi hệ quy chiếu như thế đều phải như nhau.

Chúng ta hãy xét phép biến đổi Lorentz trong mặt phẳng $$(x, t)$$, biến đổi các tọa độ $$(x, y, z, t)$$ thành các tọa độ $$(x', y', z', t')$$ trong hệ quy chiếu chuyển động với vận tốc $$v$$ so với hệ ban đầu như sau

$$t' = \frac{1}{\sqrt{1 - v^2/c^2}}\left(t - \frac{vx}{c^2}\right)$$

$$x' = \frac{1}{\sqrt{1 - v^2/c^2}}(x - vt) \qquad (2)$$

$$y' = y, \quad z' = z$$

Chúng ta có thể kiểm tra dễ dàng bất biến khoảng giữa hai sự kiện bất kỳ khi thay đổi hệ tọa độ.

Với các vận tốc nhỏ hơn nhiều so với vận tốc ánh sáng $$v \ll c$$, phép biến đổi trên quy về phép biến đổi thông thường, chúng ta vẫn hay dùng trong trường trung học. Quy luật đổi hệ quy chiếu đẹp đẽ mà chúng ta biết cũng chỉ là gần đúng

$$t' = t, \quad x' = x - vt$$

$$y' = y, \quad z' = z \qquad (3)$$

Với các vận tốc $$v$$ đủ lớn, chúng ta không thể áp dụng được phép tính gần đúng nữa. Chẳng hạn với $$v = \frac{1}{2}c$$, phép biến đổi Lorentz trong công thức (2) sẽ trở thành

$$t' = \frac{2}{\sqrt{3}}\left(t - \frac{x}{2c}\right), \quad x' = \frac{2}{\sqrt{3}}\left(x - \frac{ct}{2}\right)$$

$$y' = y, \quad z' = z. \qquad (4)$$

Như vậy, thời gian trên hai hệ quy chiếu trôi đi không giống nhau, như trong công thức biến đổi (3) thông thường giữa các hệ chuyển động với vận tốc nhỏ. Việc mỗi hệ quy chiếu có thời gian riêng đảo lộn hệ thống thế giới đã được Newton xây dựng với thời gian tuyệt đối giống nhau cho mọi hệ quy chiếu. Trong ứng dụng thực tiễn, không được phép giả thiết bất cứ điều gì, hay tin ở giáo điều nào chưa qua kiểm nghiệm. Nếu bạn nói một điều là hiển nhiên, xin hãy chứng minh, hoặc bạn phải nói bạn là Toán cho một thế giới khác với giả thiết mới. Hệ quả của việc đồng hồ (giả thiết đều hoạt động chính xác) chạy với thời gian khác nhau trên các hệ quy chiếu chuyển động tương đối làm thay đổi một số quan niệm cũ của chúng ta. Trước hết là khái niệm đồng thời. Giả sử trên hệ quy chiếu ban đầu, có hai sự kiện xảy ra đồng thời tại cùng thời điểm $$t_1 = t_2 = t$$ tại hai điểm $$x_1$$ và $$x_2$$. Khi đó trên hệ quy chiếu chuyển động với tốc độ $$v = \frac{1}{2}c$$ áp dụng công thức (4) chúng ta sẽ có

$$t'_1 - t'_2 = \frac{x_2 - x_1}{c\sqrt{3}} \neq 0. \qquad (5)$$

Giả sử có hai sự kiện xảy ra cùng một nơi $$x_1 = x_2 = x$$ tại hai thời điểm $$t_1$$ và $$t_2 = t_1 + t_0$$ cách nhau một khoảng thời gian $$t_0$$.

Khi đó, trên hệ quy chiếu thứ hai ta sẽ có

$$t'_1 - t'_2 = \frac{2t_0}{\sqrt{3}} \sim 1{,}15 t_0. \qquad (6)$$

Như vậy, thời gian giữa hai sự kiện quan sát từ hệ quy chiếu thứ hai sẽ dài hơn so với khi quan sát trên sự kiện thứ nhất.

Một cách tổng quát, hai sự kiện xảy ra đồng thời trong hệ quy chiếu này sẽ không còn là đồng thời nếu quan sát từ hệ quy chiếu khác. Các phép đo thời gian và độ dài trong các hệ quy chiếu khác nhau đều thay đổi.

Phép biến đổi Lorentz còn cho phép suy ra công thức nổi tiếng liên hệ giữa năng lượng và khối lượng của một vật

$$E = mc^2 \qquad (7)$$

Thay vì sử dụng công thức này để sản xuất năng lượng phục vụ phát triển, con người đã nghĩ ngay tới việc sản xuất ra bom nguyên tử có sức tàn sát chưa từng có trong lịch sử. Đó là lỗi của con người còn để những ý đồ xấu điều khiển, không phải là lỗi của khoa học.

### Nhóm $$SO(3,1)$$

Các phép quay không gian thông thường và các phép biến đổi Lorentz lập thành nhóm Lorentz. Nếu chỉ như vậy, sẽ không có gì liên quan tới các phép biến đổi $$CPT$$.

Tuy vậy trong Toán học người ta thường dùng bất biến để định nghĩa các nhóm. Bởi nhóm Lorentz bảo toàn bất biến khoảng cách trong công thức (1), người ta định nghĩa nhóm $$SO(3,1)$$ là nhóm đối xứng làm bất biến khoảng này. Ở đây có một sự khác biệt tinh tế về mặt toán học giữa nhóm Lorentz và nhóm $$SO(3,1)$$.

Nhóm $$SO(3,1)$$ không phải là nhóm Lie liên thông mà gồm có 4 tờ liên thông. Một tờ liên thông trong số đó là nhóm Lorentz. Ba tờ kia sinh ra do nhân các phép biến đổi Lorentz với các phép biến đổi rời rạc $$C, P$$ và $$T$$. Như vậy cách định nghĩa nhóm đối xứng thông qua khoảng cách bất biến đã vô tình làm các đối xứng $$C, P$$ và $$T$$, vốn không có trong lý thuyết tương đối hẹp, “chui” vào vật lý.

Mặt khác, các nhà vật lý cũng góp phần giúp cho việc “nhập lậu” các đối xứng $$CPT$$ vào vật lý mà chưa kiểm nghiệm. Họ thường chọn những mô hình toán học đẹp đẽ và thường là tự động có đối xứng $$C, P$$ và $$T$$. Trước năm 1956, không có ai đặt vấn đề nghi ngờ ở đối xứng với nhóm biến đổi $$SO(3,1)$$.

Trong trường hợp phương trình Dirac, cũng đã có việc “nhập lậu” đối xứng $$CP$$. Đúng ra, nếu đi tìm phương trình chỉ mô tả electron, đáng lẽ Dirac phải tìm cách sử dụng biểu diễn tối giản của nhóm $$SO(3,1)$$. Các hạt cơ bản, cũng như các trường vật lý khác nhau thuộc về các biểu diễn tối giản khác nhau của nhóm đối xứng. Hàm sóng Dirac, mô tả bằng các spinor 4 chiều Dirac thực chất là tổng trực tiếp của 2 biểu diễn tối giản của nhóm $$SO(3,1)$$ liên hệ với nhau qua phép liên hợp điện tích.

Trong trường hợp này chúng ta gặp may, thiếu chặt chẽ trong toán học đã dẫn tới phát kiến ra phản vật chất, một trong những thành tựu rực rỡ nhất của nhân loại. Người ta thường nói hai cái sai có khi thành một cái đúng. Việc sử dụng biểu diễn không tối giản kết hợp với nghiệm có năng lượng âm đã mở đường tới phương trình Dirac và phản vật chất.

### Kết luận

Chân lý chỉ có một, nhưng có nhiều con đường đi tới chân lý. Qua câu chuyện về đối xứng $$CPT$$ được nhập lậu vào vật lý, chúng ta có thể học được vài điều thú vị, có thể có ích khi ứng dụng Toán học vào thực tiễn.

Trước hết, về mặt Toán học cần phải chặt chẽ, luôn cẩn thận kiểm nghiệm trước khi chấp nhận những chân lý hay giáo điều được coi là hiển nhiên. Thực tế thường không thích bị gò bó bởi các giáo điều.

Thứ hai, cũng không cần cầu toàn quá với các giả thiết. Một giả thiết đôi khi có ích, trong việc xây dựng một mô hình Toán học ứng dụng dù là ở mức gần đúng nào đó. Sau đó chúng ta có thể qua kiểm nghiệm thực tế để điều chỉnh nó.

Nếu ngay từ đầu các nhà vật lý đã đòi hỏi xây dựng một lý thuyết có đầy đủ vi phạm $$CP$$, có lẽ chúng ta đã không thể có lý thuyết Chuẩn thống nhất các tương tác điện từ và tương tác yếu cùng với các cơ chế sinh khối lượng cho vật chất.

Điều may mắn của chúng ta là sống trong một thế giới có chân lý thường ở gần cái đẹp, dù sai lệch chút ít. Sự sai lệch chút ít này làm con người phải cố gắng tự hoàn thiện mình để tôn vinh cái đẹp và chân lý. Chính vì thế cuộc sống của chúng ta có ý nghĩa hơn.
