---
layout: pi_article
issue_slug: "tap4-so10"
volume: 4
issue: 10
year: 2020
slug: "toan-hoc-dieu-ky-trong-am-nhac"
section: "Toán học và Cuộc sống"
title: "Toán học diệu kỳ trong âm nhạc"
author: "Jeffrey Rosenthal (Người dịch: Nguyễn Bích Vân)"
pages: "2-9"
lang: vi
permalink: /pi/tap4-so10/toan-hoc-dieu-ky-trong-am-nhac/
---

*Vào năm 1623, nhà thiên văn học Galileo Galilei đã nhận thấy toàn bộ vũ trụ “được viết bằng ngôn ngữ của toán học” và thực sự mức độ chi phối khoa học và xã hội của những ý tưởng toán học rất đáng chú ý. Có lẽ điều đáng ngạc nhiên hơn nữa là Âm nhạc, chứa đựng tất cả niềm đam mê và cảm xúc, cũng dựa trên những mối liên hệ toán học. Tất cả những khái niệm Âm nhạc như quãng tám, hợp âm, âm giai, khóa nhạc đều có thể được làm sáng tỏ và được hiểu một cách logic bằng cách sử dụng toán học đơn giản.*

## Cao độ: những tần số sóng

Âm nhạc dường như được truyền đi bằng phép thuật, vang lên từ dàn âm thanh nổi đắt tiền của bạn, hoặc chiếc đài ồn ào trên xe ô tô đi ngang qua hoặc tiếng đàn của người nghệ sĩ ghi ta và kích thích màng nhĩ của bạn khi vọng đến. Trên thực tế, âm thanh lan truyền như một loại sóng thông qua không khí, và âm thanh không thể truyền đi nếu không có khí quyển. (Hay, nói như trong các bộ phim kinh dị: trong không gian, không ai có thể nghe thấy tiếng thét của bạn).

Một sóng âm tạo ra các túi không khí rất nhỏ có áp suất cao và thấp, và tất cả những âm thanh mà chúng ta nghe được là do những sự thay đổi áp suất này. Với âm nhạc, tần số các túi này chạm đến tai bạn kiểm soát cao độ mà bạn nghe thấy.

Lấy ví dụ, xét nốt “Đô trung” (đây thường là nốt nhạc được học đầu tiên khi học dương cầm). Nốt này có tần số khoảng $$262\text{ Hertz}$$.

Điều đó có nghĩa là khi người ta chơi nốt Đô trung, $$262$$ túi khí áp suất cao hơn chạm vào tai bạn mỗi giây. Tức là, các túi khí truyền đi nhanh đến mức một túi khí chạm vào tai bạn mỗi $$0{,}00382$$ giây. Chúng ta có thể vẽ một đồ thị bằng cách đánh dấu `X` mỗi khi một túi khí truyền đến:

![Các túi khí lần lượt đến: Đô trung](/public/pi/tap4-so10/figures/fig01-do-trung.svg)

Đồ thị này cho ta một bức tranh sơ lược về nốt Đô trung. Chỉ bản thân bức tranh này thì không cho chúng ta biết nhiều điều. Tuy nhiên, những đồ thị như thế đem đến một góc nhìn mới về các mối liên hệ giữa các nốt nhạc khác nhau.

Quy tắc cơ bản là những nốt nhạc có cao độ lớn hơn sẽ có tần số lớn hơn, tương ứng với việc các túi không khí truyền đến thường xuyên hơn. Lấy ví dụ, nốt Son trung (cao hơn nốt Đô trung $$7$$ nửa cung hay nửa tông) có tần số khoảng $$392\text{ Hertz}$$, tương ứng với $$392$$ túi khí trên một giây, hay một khoảng thời gian $$0{,}00255$$ giây giữa các lần truyền đến.

![Các túi khí lần lượt đến: Son trung](/public/pi/tap4-so10/figures/fig02-son-trung.svg)

Với nốt nhạc cao hơn (nốt Son trung), các túi không khí truyền đến thường xuyên hơn, tương ứng với một tần số cao hơn, và như vậy tương ứng với nhiều `X` hơn trên đồ thị.

Nếu bạn lắng nghe chăm chú tiếng còi của một xe cấp cứu hoặc tiếng còi tàu, bạn sẽ nhận thấy âm thanh của nó cao hơn khi chiếc xe/tàu tiến đến gần, và thấp hơn khi chiếc xe/tàu rời xa. Đó là bởi vì việc chuyển động đến gần nén các dấu `X` lại với nhau, làm chúng đến thường xuyên hơn và tạo ra âm thanh có cao độ lớn hơn, trong khi chuyển động rời đi kéo giãn các dấu `X` và tạo ra âm thanh có cao độ thấp hơn. Đó chính là cách thức hoạt động của tần số âm nhạc.

Vậy những điều này giúp gì cho chúng ta? À, bằng cách sử dụng kiến thức về tần số âm thanh một cách kĩ lưỡng, những bí ẩn âm nhạc như các quãng tám, các hợp âm đều có thể được làm sáng tỏ.

## Nhân đôi niềm vui: các quãng tám

Không có những nốt nhạc nào tương đồng với nhau hơn là những nốt nhạc cách nhau đúng một quãng tám. Các cặp nốt như Đô trung và Đô cao, hay Son trung và Son cao. Những cặp nốt như vậy xuất hiện liên tục trong âm nhạc đại chúng, như hai nốt đầu tiên trong bản nhạc kinh điển *“Somewhere over the rainbow”* (Bên kia cầu vồng), hay trong đoạn mở đầu *“I’m sing...”* trong bài hát *“Singing in the rain”* (Hát trong mưa), hay hai nốt đầu tiên của dòng thứ ba của bài *“Happy Birthday”* (Chúc mừng sinh nhật).

Khá thường xuyên trong một dàn nhạc giao hưởng, một nhạc cụ (như vĩ cầm chẳng hạn) chơi một nốt cao hơn một quãng tám so với một nhạc cụ khác (như đàn con-tra-bát). Các bản nhạc cho đàn dương cầm chắc chắn chứa cùng một nốt nhạc nào đó nhưng nằm ở các quãng tám khác nhau. Khi chơi phong cách ngẫu hứng trong nhạc blues hay nhạc jazz, việc bạn lựa chọn chơi ở quãng tám nào là không quan trọng, mà chỉ quan trọng là việc bạn sẽ lựa chọn những nốt nào trong quãng tám đó để chơi. Các nốt cách nhau một quãng tám nghe gần giống như nhau, hay ít nhất giống như một biến thể mới của cùng một nốt.

Điều gì đã khiến các nốt cách nhau một quãng tám lại tương đồng với nhau đến thế? Hãy xét nốt Đô cao, nốt mà cao hơn nốt Đô trung đúng một quãng tám.

![Các túi khí lần lượt đến: Đô cao](/public/pi/tap4-so10/figures/fig03-do-cao.svg)

Với nốt Đô cao, các túi không khí truyền đến một lần mỗi $$0{,}00191$$ giây. Đó chính xác là một nửa chu kỳ thời gian (tức là gấp đôi tần số) của nốt Đô trung. Các lần truyền đến của nốt Đô cao không ngẫu nhiên, hay tùy ý, hay được lấy ra từ một chiếc mũ của một ảo thuật gia. Thật ra, các lần truyền đến này nhiều bằng đúng $$2$$ lần so với các lần truyền đến của nốt Đô trung.

Đó là chân lý về các quãng tám. Đi lên một quãng tám luôn luôn giống như việc nhân đôi tần số. Tần số của nốt Đô cao gấp đôi tần số của nốt Đô trung, vì thế tần số của nốt Rê cao cũng gấp đôi tần số của nốt Rê trung, v.v. Các nốt cách nhau một quãng tám luôn ràng buộc với nhau bởi mối liên hệ cơ bản này. Nếu chúng ta chơi cả nốt Đô trung và nốt Đô cao cùng một lúc, các túi không khí của chúng tương đồng với nhau như cùng một khuôn mẫu.

![Các túi khí lần lượt đến: Đô trung (trên) và nốt Đô cao (dưới)](/public/pi/tap4-so10/figures/fig04-do-trung-do-cao.svg)

Vì tần số của nốt Đô cao bằng đúng hai lần tần số của nốt Đô trung, hai nốt thẳng hàng một cách hoàn hảo. Cứ mỗi hai lần đến của các túi không khí của nốt Đô cao thì tương ứng với một lần đến của các túi không khí của nốt Đô trung. Các dấu `X` cho hai nốt nhạc hoàn toàn khớp với nhau. Đó là lý do vì sao hai nốt lại tương đồng với nhau đến thế, và thực sự nghe chúng gần như nhau. Các túi khí áp suất cao của chúng truyền đến đồng bộ một cách hoàn hảo.

Tương tự, đó là lí do vì sao nốt Rê cao tương đồng với nốt Rê trung đến thế, và thực sự một nốt bất kỳ tương đồng với nốt cao hơn hoặc thấp hơn nó một quãng tám. Trong mọi trường hợp, tần số của một nốt gấp đôi tần số của nốt kia, dẫn đến sự tương đồng hoàn hảo.

Ta dễ dàng quan sát thấy điều này trên một cây đàn ghi ta. Trong trường hợp này, nhấn một dây đàn ghi ta ở phím thứ mười hai sẽ chia dây này thành hai phần có độ dài bằng nhau. Việc này làm cho nó rung nhanh hơn đúng hai lần. Điều này dẫn đến tần số lớn gấp đôi, và như vậy tương ứng với một nốt cao hơn đúng một quãng tám. Lấy ví dụ, sợi dây đầu tiên của đàn ghi ta thường được lên dây là nốt Mi trung khi chơi dây buông. Nếu chơi dây đàn này khi nhấn nó ở phím thứ mười hai ta sẽ có nốt Mi cao – nốt nhạc cao hơn một quãng tám, với tần số lớn gấp đôi.

Mọi việc sẽ diễn ra y như thế khi chúng ta tiếp tục tăng các quãng tám lên. Nốt cao hơn Đô trung hai quãng tám (thỉnh thoảng được gọi là nốt Đô cao kép) có tần số gấp bốn lần tần số của nốt Đô trung. Và nốt cao hơn nốt này một quãng tám có tần số gấp tám lần tần số của nốt Đô trung. Về nguyên tắc, chúng ta có thể tiếp tục tăng các quãng tám và tăng gấp đôi tần số mãi mãi – nhưng sau một thời điểm nhất định, các nốt sẽ cao đến mức chỉ có các chú chó mới có thể nghe thấy.

## Sự hòa âm hoàn hảo

Các nốt cách nhau một quãng tám thực sự rất tương đồng với nhau. Theo một nghĩa nào đó, chúng *quá* tương đồng nhau. Nếu bạn chơi nốt Đô trung và nốt Đô cao cùng lúc, không hề có một sự lạc điệu nào. Tuy nhiên, âm thanh nghe được có vẻ trống rỗng, hoặc thậm chí nhàm chán. Ta sẽ nhận được những sự kết hợp thú vị hơn như các hợp âm, nếu ta lấy cả các nốt khác. Nhưng những nốt nào kết hợp với nhau nghe hay và những nốt nào thì không?

Xét các nốt Đô trung và Son trung. Trên thực tế, những nốt này tạo ra một quãng năm đúng và hợp tông với nhau. Nhưng tại sao lại thế? Ta hãy kiểm tra các đồ thị sóng của chúng cùng lúc:

![Các túi khí lần lượt đến: Đô trung (trên) và Son trung (dưới)](/public/pi/tap4-so10/figures/fig05-do-trung-son-trung.svg)

Ta thấy mỗi lần đến thứ hai của nốt Đô trung gần như trùng khớp với mỗi lần đến thứ ba của nốt Son trung. Lại một lần nữa, hai mô hình sóng khớp với nhau. Hai nốt bổ trợ cho nhau, chứ không xung đột nhau. Đó là lí do vì sao nhiều bản nhạc có các nốt Đô trung và Son trung – từ hai nốt đầu tiên của đoạn điệp khúc của bài hát *Land of the silver birch* (Vùng đất cây bạch dương bạc), cho đến hai nốt đầu tiên bản nhạc chủ đề của phim *Star Wars* (Chiến tranh giữa các vì sao).

Vì ba chu kỳ của nốt Son trung tương ứng với hai chu kỳ của nốt Đô trung, ta cũng có thể nói rằng tần số của nốt Son trung bằng khoảng $$\frac{3}{2}$$ lần tần số của nốt Đô trung. Vì $$\frac{3}{2}$$ là một phân số đơn giản, đẹp, nên Đô trung và Son trung kết hợp với nhau nghe hay.

Ngược lại, các nốt Đô trung và Fa thăng trung không hợp tông với nhau. Nếu những nốt này kết hợp với nhau, chúng nghe không hay. Chúng hiếm khi xuất hiện như một cặp trong các bản nhạc hay bài hát thuộc bất kỳ thể loại nào, hay ít nhất là sự ghép cặp của chúng không được duy trì thường xuyên. Nếu nhìn vào các đồ thị của chúng, ta sẽ hiểu tại sao:

![Các túi khí lần lượt đến: Đô trung (trên) và Fa thăng trung (dưới)](/public/pi/tap4-so10/figures/fig06-do-trung-fa-thang.svg)

Trong trường hợp này, các dấu `X` không thẳng hàng với nhau. Chúng không có mối liên hệ đơn giản nào với nhau. (À, đúng là $$5$$ chu kỳ thời gian của nốt Đô trung không quá xa so với $$7$$ chu kỳ thời gian của Fa thăng trung. Nhưng chúng cũng không quá gần, và dù sao, $$7$$ cũng là một số lượng chu kỳ thời gian quá lớn phải chờ đợi.) Vì thế, kết hợp Đô trung và Fa thăng trung nghe không hay, còn kết hợp Đô trung và Son trung thì nghe hay. Những chân lý cơ bản này đúng với bất kỳ thể loại âm nhạc nào mà bạn yêu thích.

## Chơi một hợp âm

Việc kết hợp các nốt Đô trung và Son trung tạo ra một âm thanh hay, nhưng chưa thú vị lắm. Để có được âm thanh thực sự như ý, hãy thêm một nốt thứ ba – nốt Mi trung. Nốt Mi trung cao hơn nốt Đô trung $$4$$ nửa cung ($$1$$ “quãng ba trưởng”) và thấp hơn nốt Son $$3$$ nửa cung ($$1$$ “quãng ba thứ”). Khi ba nốt này được chơi cùng lúc, chúng sẽ tạo thành “hợp âm Đô trưởng”, một âm thanh hài hòa, vui vẻ một cách ngọt ngào, giống như một bộ tứ hát nhạc a capella. Đó là nền tảng âm nhạc cho nhiều thể loại âm nhạc khác nhau, từ bài hát ru *Row, row, row your boat* (Chèo thuyền) cho đến các bản giao hưởng cung Đô trưởng của Mozart, Beethoven và Schubert.

Vì sao ba nốt này kết hợp với nhau nghe hay thế? Chúng ta hãy nhìn vào hình vẽ dưới đây.

![Các túi khí lần lượt đến: Đô trung (trên), Mi trung (giữa) và Son trung (dưới)](/public/pi/tap4-so10/figures/fig07-hop-am-do-truong.svg)

Chúng ta thấy rằng một số dấu `X` thẳng hàng nhau một cách hoàn hảo. Sự thực là, $$4$$ chu kỳ thời gian của nốt Đô trung, $$5$$ chu kỳ thời gian của nốt Mi trung, $$6$$ chu kỳ thời gian của nốt Son trung, tất cả đều bằng nhau. Vì thế, cứ khoảng mỗi $$0{,}015$$ giây, tất cả các dấu `X` đều thẳng hàng.

Do đó, mặc dù với ba nốt này, vẫn có một số dấu `X` không thẳng hàng, nhưng có khá nhiều dấu `X` thẳng hàng. Sự kết hợp đa dạng và nhất quán này là những gì cần thiết để tạo ra hợp âm Đô trưởng – một trong những âm thanh êm tai nhất mà nhân loại biết tới, và là nền tảng của biết bao nhiêu giai điệu từ những bản nhạc của nhà soạn nhạc Mendelssohn cho tới những bài hát của ban nhạc Metallica.

Vì thế, cuộc tìm kiếm những bản nhạc tuyệt đẹp của nhân loại thực ra quy về việc tìm ra những cách kết hợp thú vị và sáng tạo để sắp thẳng hàng những túi khí `X` của những nốt nhạc khác nhau.

## Thang âm

Vì sao nốt Đô và nốt Son hợp tông với nhau, còn nốt Đô và Fa thăng thì không? Ai quyết định những nốt nào sẽ có các dấu `X` thẳng hàng và những nốt nào sẽ không có? Câu trả lời là, toán học quyết định điều đó!

Hãy nhớ rằng nốt Đô cao có tần số gấp đôi tần số của nốt Đô trung. Mặt khác, nốt Đô cao cao hơn nốt Đô trung $$12$$ nửa cung. Có $$11$$ nốt khác: Đô thăng, Rê, Rê thăng, Mi, v.v. xen giữa nốt Đô và nốt Đô cao. Tần số của chúng thế nào? Chúng phù hợp với nhau như thế nào?

Những nhạc sĩ thuở đầu, thời xa xưa như nhà toán học và nhạc sĩ người Hy Lạp Pi-ta-go ở thế kỷ thứ sáu trước công nguyên chỉnh âm các nhạc cụ theo các thang âm riêng biệt cho mỗi khóa nhạc. Lấy ví dụ, khi chơi với khóa Đô, nốt Son cần phải được điều chỉnh sao cho tần số của nó đúng bằng $$\frac{3}{2}$$ tần số của nốt Đô. Việc này sẽ làm cho các dấu `X` thẳng hàng một cách hoàn hảo, vì thế các nốt sẽ tương đồng với nhau một cách chuẩn xác. Tuy nhiên, hệ thống này đòi hỏi những sự chỉnh âm khác nhau phụ thuộc vào những nốt nhạc nào mà bạn định chơi, hay bản nhạc của bạn được viết trong khóa nào.

Trong vài trăm năm qua, một hệ thống phổ quát hơn đã được sử dụng để thay thế. Hệ thống này được gọi là *hệ thống thang âm đều*, một biến thể của hệ thống thang âm ôn hòa[^1]: làm cho $$12$$ nốt của một quãng tám cách đều nhau. Theo cách này, một thang âm duy nhất có thể dùng cho bất kỳ khóa nhạc nào mà bạn chọn hay bất kỳ bản nhạc nào mà bạn chơi.

Thang âm đều là một hệ thống chia mỗi quãng tám thành $$12$$ nửa cung bằng nhau. Vì một quãng tám biểu thị cho việc nhân tần số với $$2$$, nên mỗi nửa cung biểu thị cho việc nhân tần số với căn bậc $$12$$ của $$2$$ (số mà nếu nhân nó $$12$$ lần với nhau thì nhận được số $$2$$). Số này bằng khoảng $$1{,}059463$$, vì $$12$$ bản sao của số này nhân với nhau bằng $$2$$.

Điều này có nghĩa gì? Nếu chúng ta bắt đầu với nốt Đô trung làm cơ sở, khi đó nốt Đô thăng, nốt cao hơn nốt Đô trung $$1$$ nửa cung, có tần số bằng $$1{,}059463$$ lần tần số của nốt Đô trung. Tiếp theo, nốt Rê, nốt cao hơn nốt Đô trung $$2$$ nửa cung, có tần số là $$1{,}059463$$ nhân với $$1{,}059463$$, hay $$1{,}122462$$ lần tần số của nốt Đô trung.

Cứ tiếp tục như vậy, cuối cùng chúng ta sẽ lên đến nốt Son trung, nốt cao hơn nốt Đô trung $$7$$ nửa cung. Tần số của nốt Son trung bằng $$1{,}498307$$ lần tần số của nốt Đô.

Nhưng, khoan đã! $$1{,}498307$$ gần như bằng $$1{,}5$$ hay $$\frac{3}{2}$$. Điều này giải thích vì sao mỗi $$3$$ chu kỳ thời gian của nốt Son trung tương ứng với $$2$$ chu kỳ thời gian của nốt Đô trung. Hai tần số có một tỷ lệ đẹp và đơn giản, $$\frac{3}{2}$$, và đó là lý do tại sao chúng hợp tông với nhau đến thế.

Tương tự, tần số của nốt Mi trung bằng $$1{,}259921$$ lần tần số của nốt Đô trung. Tỷ lệ này rất gần với $$1{,}25$$, hay $$\frac{5}{4}$$, và nó giải thích tại sao mỗi $$5$$ chu kỳ thời gian của nốt Mi trung tương ứng với $$4$$ chu kỳ thời gian của nốt Đô trung. Do đó, cũng giống như nốt Son trung, nốt Mi trung hợp tông với nốt Đô trung. Một ví dụ hay khác là nốt Fa trung với tần số bằng $$1{,}334840$$ lần tần số của nốt Đô trung. Số này rất gần với $$1{,}333333$$, tức là $$\frac{4}{3}$$. Và thực sự, nốt Đô trung và nốt Fa trung cũng hợp tông với nhau (khoảng cách giữa chúng được gọi là “quãng bốn đúng”). Mặt khác, nốt Fa thăng trung có tần số bằng $$1{,}414214$$ lần tần số của nốt Đô trung. Số $$1{,}414214$$ không quá gần bất kỳ phân số đẹp đơn giản nào (nó không quá khác biệt $$1{,}4$$, hay $$\frac{7}{5}$$, nhưng những con số như $$7$$ quá lớn nên không có nhiều tác dụng). Đó là lý do vì sao nốt Fa thăng và nốt Đô không hợp tông với nhau.

Vì thế, để biết được những nốt nào hợp tông với nhau, chúng ta không cần phải đoán, phải thử lần lượt hay nghiên cứu nhạc lý trong nhiều năm. Chúng ta chỉ cần ghi nhớ nguyên lý thang âm đều, và nhân các số $$1{,}059463$$ với nhau lại để xem liệu chúng ta có nhận được một tỷ lệ tần số đơn giản.

## Giải mã khóa nhạc

Những nhạc công giàu kinh nghiệm luôn thảo luận về việc chơi ở khóa nhạc nào. Không có khoảnh khắc nào tuyệt vời hơn đối với một nhạc công nhạc jazz khi được yêu cầu chơi bản nhạc *I got rhythm* (Tôi đã bắt được nhịp), và họ có thể trả lời “Chắc chắn rồi, anh bạn. Nhưng anh muốn tôi chơi theo khóa nào?”

Việc thay đổi khóa nhạc của một bài hát làm tăng hay giảm tất cả các nốt theo một mức độ giống nhau. Sự thay đổi này có thể làm cho việc chơi bài hát trên một nhạc cụ cụ thể thuận tiện hơn, hoặc một ca sỹ hát theo dễ dàng hơn. Nếu được thực hiện đúng cách, sự thay đổi khóa nhạc về cơ bản không ảnh hưởng đến “âm” của bài hát, với khóa nhạc mới nó vẫn phải dễ dàng nhận biết được, vẫn tuyệt đẹp, hấp dẫn như với khóa nhạc cũ. Sự thực là nó vẫn chính là bài hát ấy, chỉ là được trình diễn với cao độ cao hơn hoặc thấp hơn.

Làm cách nào để làm được như thế? Làm sao để cùng là một bài hát nhưng lại khác nhau? Chúng ta có thể thay đổi cao độ mà không thay đổi âm như thế nào?

Với hiểu biết của chúng ta về tần số, câu trả lời đã rõ ràng. Để làm cho các nốt cao hơn, chúng ta làm cho tần số của chúng lớn hơn, tức là làm cho các dấu `X` gần nhau hơn. Nhưng để giai điệu bài hát vẫn giữ nguyên, chúng ta vẫn giữ các mối liên hệ giữa các dấu `X` như trước. Chúng ta nén các dòng dấu `X` theo cùng một hệ số. Một cách tương đương, chúng ta tăng mỗi nốt lên cùng một số nửa cung.

Lấy ví dụ, giả sử bạn đang chơi một bài hát ở khóa Đô và đang sử dụng hợp âm Đô trưởng, với các nốt Đô, Mi, Son như trước. Bạn muốn đổi sang khóa Mi và dùng hợp âm Mi trưởng thay thế. Bạn làm việc này như thế nào?

À, để đổi từ nốt Đô trung sang nốt Mi trung, bạn cần phải tăng nốt nhạc lên $$4$$ nửa cung, tức là nhân tần số với $$1{,}259921$$. Để bảo toàn được âm thanh của hợp âm, bạn phải làm chính xác như vậy với hai nốt còn lại. Nốt Mi trung cũng phải được tăng lên $$4$$ nửa cung, với tần số nhân lên với $$1{,}259921$$, và chuyển thành nốt Son thăng trung. Và nốt Son cũng được tăng lên $$4$$ nửa cung thành nốt Si cao. Các lần đến của các túi khí khi đó sẽ trông như thế này:

![Các túi khí lần lượt đến: Mi trung (trên), Son thăng trung (giữa) và Si cao (dưới)](/public/pi/tap4-so10/figures/fig08-hop-am-mi-truong.svg)

Chúng ta vừa tạo ra hợp âm Mi trưởng, một hợp âm cũng giống như hợp âm Đô trưởng, nhưng cao hơn $$4$$ nửa cung (tức là tần số nhân với $$1{,}259921$$). Hợp âm Mi trưởng nghe cũng ngọt ngào, êm tai như hợp âm Đô trưởng trước đó. Điều khác biệt duy nhất là, hợp âm Mi trưởng có cao độ lớn hơn một chút. Chúng ta đã đổi khóa thành công, từ khóa Đô sang khóa Mi.

Có nhiều sự tương đồng giữa hợp âm Mi trưởng (gồm các nốt Mi, Son thăng, Si) và hợp âm Đô trưởng trước đó (gồm các nốt Đô, Mi, Son). Trong mỗi hợp âm này, mỗi $$4$$ khoảng cách ở dòng trên cùng, mỗi $$5$$ khoảng cách ở dòng giữa, và $$6$$ khoảng cách ở dòng dưới cùng đều thẳng hàng nhau. Vì thế, cứ sau một khoảng thời gian ngắn, các dấu `X` trên cả $$3$$ dòng lại thẳng hàng với nhau. Đó là lí do vì sao $$2$$ hợp âm nghe êm tai như nhau.

Mặt khác, với hợp âm Mi trưởng sự hòa quyện này xảy ra nhanh hơn. Trong khi với hợp âm Đô trưởng các dấu `X` thẳng hàng sau khoảng mỗi $$0{,}015$$ giây, thì với hợp âm Mi trưởng chúng thẳng hàng sau mỗi $$0{,}012$$ giây. Đó là lí do vì sao hợp âm Mi trưởng dù nghe tương tự như hợp âm Đô trưởng về nhiều khía cạnh, nhưng vẫn cao hơn một chút, một điều mà một ca sỹ có thể ưa thích hơn.

Vì vậy, lần tới, khi bạn đệm nhạc cho một ngôi sao ca nhạc xinh đẹp trong màn trình diễn đầy hân hoan bản hit nhạc jazz mới nhất của cô ấy, và cô ấy lại gần bạn và nháy mắt, nói: “Lần này hãy chơi theo khóa Mi thay cho khóa Đô”, thì hãy đừng hoảng hốt. Chỉ cần tăng tất cả tần số lên $$1{,}259921$$ lần và chờ đợi tiếng vỗ tay cuồng nhiệt của khán giả.

---

*Nguồn:* `https://plus.maths.org/content/os/issue35/features/rosenthal/index`.  
*Người dịch:* Viện Toán học Việt Nam.

[^1]: Còn được gọi là *Hệ thống bình quân luật* (Người biên tập).
