---
layout: pi_article
issue_slug: "tap5-so10"
volume: 5
issue: "10"
year: 2021
slug: "hau-tan-cong-phan-1"
section: "Đường vào Toán học"
title: "Hậu, tấn công (Phần 1)"
author: "T.M. Brown (Đinh Thị Diệu Linh dịch)"
pages: "7–14"
lang: vi
permalink: /pi/tap5-so10/hau-tan-cong-phan-1/
---

*(Dịch từ bài báo "Queens, attack!" của T.M. Brown đăng trên Math. Intelligencer Vol 42, No 3, 2020.)*

Các nhà Toán học và các nhà khoa học máy tính có một lịch sử lâu dài suy nghĩ về những bài toán liên quan đến trò chơi cờ vua. Ví dụ, đã từng có rất nhiều nghiên cứu sâu về những bước đi và cách chiếm ưu thế, trên những bàn cờ có các kích thước và hình dạng khác nhau, với sự xuất hiện của những quân cờ không chính thống như quân siêu hậu (*superqueen*) – có thể di chuyển như cả hậu và mã, và quân mã tượng (*archbishop*) – có thể di chuyển như cả tượng và mã. Trong bài viết này, ta sẽ chỉ xem xét các quân cờ vua truyền thống – vua, hậu, tượng, mã, xe, và tốt – trên một bàn cờ $$n \times n$$ và đi tìm câu trả lời cho các câu hỏi về tính độc lập.

Ta sẽ sử dụng từ “tấn công” để miêu tả ô vuông hoặc các ô vuông mà một quân cờ có thể di chuyển đến và bắt một quân khác đang đứng ở ô đó. Các quân cờ đôi một không tấn công được nhau được gọi là *độc lập*. Mỗi quân cờ đều có cách thức tấn công của riêng nó. Quân vua tấn công đúng một ô vuông cạnh nó theo mọi hướng, bao gồm các hàng, các cột, và các đường chéo; trong khi đó, quân tốt thường chỉ tấn công bằng cách di chuyển chéo lên trên một ô. Quân mã di chuyển theo hình chữ “L”, có thể tấn công bất kỳ ô vuông nào mà nó đi đến được bằng cách tịnh tiến hai ô vuông theo hàng hoặc cột, rồi di chuyển một ô theo hướng vuông góc với bước đi trước đó. Nước đi của quân mã không bị ngăn cản bởi những quân cờ có trên đường đi. Khác với những cách tấn công tại một khoảng cách cố định, quân xe có thể di chuyển và tấn công một quân cờ khác dọc theo hàng hoặc cột với khoảng cách bất kỳ, miễn là không có các quân cờ khác trên đường đi. Quân tượng cũng di chuyển trên các đường chéo tương tự với nguyên lý di chuyển của quân xe trên các hàng và các cột; còn quân hậu có nước đi kết hợp của chuyển động của quân xe và quân tượng. Như đã được biết đến rộng rãi, trong một trận đấu cờ vua các quân cờ ban đầu thường được sắp xếp theo một cách nhất định, và người chơi lần lượt thay phiên di chuyển quân cờ, cố gắng để chiếm được vị trí thượng phong và bắt được nhiều quân của đối thủ với mục tiêu cuối cùng là chiếu hết đối thủ.

Tuy nhiên, nhiều câu hỏi thú vị nảy sinh bên lề một trận đấu truyền thống. Ví dụ, giả sử ta lấp đầy các ô trên bàn cờ với một đội quân giống nhau bao gồm duy nhất một loại quân cờ, chẳng hạn, nhiều tượng tấn công tượng hoặc hậu tấn công hậu. Ta để chúng bắt nhau và hỏi rằng khi nào thì trận đánh sẽ kết thúc, hay nói cách khác, khi nào trên bàn cờ sẽ xuất hiện một vị trí cân bằng với số quân cờ nhiều nhất sao cho không quân nào đang tấn công quân cờ khác? Những câu hỏi như vậy được gọi là những bài toán về tính độc lập: có bao nhiêu quân cờ thuộc mỗi loại nhất định có thể được xếp lên bàn cờ sao cho không có hai quân cờ nào đang tấn công nhau? Và ta còn có thể tìm hiểu thêm về số cách sắp xếp như vậy.

## Tấn công tại khoảng cách cố định

Đối với những quân cờ tấn công tại một khoảng cách cố định – tốt, vua, và mã – việc tìm các cách sắp xếp nhiều nhất các quân không tấn công nhau tương đối đơn giản. Quân tốt chỉ tấn công duy nhất bằng cách di chuyển chéo lên một ô, vì thế ta có thể sử dụng $$\frac{n^2}{2}$$ quân tốt với $$n$$ chẵn để lấp đầy và để trống các hàng một cách xen kẽ nhau. Để biết được số lượng này là nhiều nhất, ta cần lưu ý rằng mỗi miền $$2 \times 2$$ trên bàn cờ sẽ chứa nhiều nhất hai quân tốt không tấn công nhau, và vì thế không có nhiều hơn nửa bàn cờ được lấp bởi các quân tốt không tấn công nhau.

### “Anh ấy chỉ là một quân tốt trong ván cờ của họ”

Quân tốt thường bị bỏ qua trong những bài toán về tính độc lập trong các tài liệu về toán học giải trí, có thể bởi vì không giống như các quân cờ khác, quân tốt chỉ có thể di chuyển theo một hướng. Vẫn là quân tốt, ta sẽ chỉ ra rằng với $$n$$ lẻ lớn hơn $$1$$, tối đa $$\frac{n(n+1)}{2}$$ quân tốt cùng màu không tấn công nhau có thể được đặt lên một bàn cờ $$n \times n$$. Bài toán được chứng minh theo cách quy nạp. Với bàn cờ $$1 \times 1$$, khẳng định trên hiển nhiên đúng, vì $$\frac{1(1+1)}{2} = 1$$ quân tốt được đặt.

Giả sử $$n > 1$$, chia bàn cờ thành bốn phần bằng cách đầu tiên bỏ một miền hình chữ “L” tương ứng với hai hàng cuối và hai cột ngoài cùng bên trái trên bàn cờ (xem Hình 1). Miền vuông trên cùng bên phải có chiều dài lẻ $$n - 2$$, và theo giả thuyết quy nạp, nhiều nhất $$\frac{(n-2)(n-1)}{2}$$ quân tốt độc lập có thể được đặt trong miền này. Sau đó, chia miếng hình chữ “L” còn lại thành $$3$$ miền: một miếng góc không đều – một hình vuông $$3 \times 3$$ mà hình vuông góc trên cùng bên phải bị bỏ, và hai dải còn lại – mỗi dải với kích thước $$2 \times (n - 3)$$. Tiếp, ta chia mỗi dải thành $$\frac{n-3}{2}$$ hình vuông với kích thước $$2 \times 2$$, mỗi hình vuông đó có thể chứa nhiều nhất $$2$$ quân tốt không tấn công nhau. Từ đó, hai dải có thể chứa nhiều nhất $$2 \times 2 \times \frac{n-3}{2} = 2(n - 3)$$. Dễ thấy miếng góc không đều chứa nhiều nhất $$5$$ quân tốt độc lập, bàn cờ với chiều dài $$n$$ lẻ có thể chứa nhiều nhất

$$\frac{(n-2)(n-1)}{2} + 2(n-3) + 5 = \frac{n(n+1)}{2}$$

quân tốt không tấn công nhau.

![Bàn cờ được chia thành bốn miền để giải quyết bài toán các quân tốt tấn công](/public/pi/tap5-so10/figures/chess-pawn-regions.svg)

*Hình 1. Bàn cờ được chia thành bốn miền để giải quyết bài toán các quân tốt tấn công.*

Vì chặn trên này luôn đạt được bằng cách đặt các quân tốt vào các hàng xen kẽ bắt đầu từ hàng đầu tiên, ta đã chứng minh kết luận trên. Bạn đọc có thể xem Hình 2(*a*) về một ví dụ kích thước $$7 \times 7$$. Ta có thể kết hợp các kết quả cho $$n$$ chẵn và lẻ và rút ra kết luận rằng số quân tốt không tấn công nhiều nhất có thể được đặt trên bàn cờ $$n \times n$$ là $$n \lceil \frac{n}{2} \rceil$$.

Cách chia bàn cờ thành ba miền cũng đưa ra một cách chứng minh về tính duy nhất (sai khác phép đối xứng) của cách sắp xếp các quân tốt không tấn công trên các bàn cờ với chiều dài lẻ. Giả sử ta sử dụng giả thuyết quy nạp cho một bàn cờ với chiều dài lẻ $$n - 2$$, cách duy nhất để tạo ra một sắp xếp với số quân tốt không tấn công nhau tối đa là lấp đầy tốt vào các hàng hoặc cột xen kẽ bắt đầu từ hàng trên cùng hoặc cột ngoài cùng bên trái. Giờ ta chia bàn cờ $$n \times n$$ thành các miền như trên. Không mất tính tổng quát, ta sắp xếp các quân tốt vào các hàng xen kẽ của miền vuông kích thước $$(n - 2) \times (n - 2)$$, bắt đầu từ hàng trên cùng. Khi đó $$\frac{n-3}{2}$$ hình vuông với kích thước $$2 \times 2$$ được cắt từ bên dưới bàn cờ lại có hai ô vuông trên cùng ở thế bị tấn công, vì thế các quân tốt cần phải được đặt ở các hàng dưới cùng. Do đó, chỉ có một cách duy nhất để lấp đầy miền góc không đều với $$5$$ quân tốt là xếp $$3$$ quân ở hàng dưới cùng và $$2$$ quân ở hàng trên cùng. Còn lại hình vuông với kích thước $$2 \times 2$$ được cắt từ bên trái bàn cờ. Hình vuông thấp nhất trong miền này có hai ô vuông ở hàng dưới ở thế bị tấn công bởi hai quân tốt ở hàng trên của góc không đều, vì thế hai quân tốt phải được đặt ở hàng trên của hình vuông đó. Nếu vậy, các quân tốt lại đang tấn công hai ô vuông hàng dưới trong hình vuông $$2 \times 2$$ ở ngay trên nó, vì thế các quân tốt cũng phải được đặt ở hai hàng trên, và cứ tiếp tục lên phía trên bàn cờ. Chính vì vậy, tất cả các quân tốt được đặt trong các hình vuông $$2 \times 2$$ ngoài cùng bên trái đều phải được đặt ở hàng trên, và ta đã chứng minh được kết luận.

### “Tôi chắc rằng chúng ta đều hạnh phúc như những vị vua”

Có thể di chuyển theo nhiều hướng khác nhau, quân vua có những bước đi linh hoạt hơn quân tốt. Vua tấn công một ô vuông, nằm ở mỗi một trong tám hướng, và vì thế mỗi hình vuông $$2 \times 2$$ có thể chứa nhiều nhất $$1$$ quân vua. Một bàn cờ với chiều dài chẵn có thể được chia thành $$\frac{n^2}{4}$$ những hình vuông như thế, và một bàn cờ với chiều dài lẻ được chia thành $$\frac{(n-1)^2}{4}$$ hình vuông $$2 \times 2$$, cùng với $$(n - 1)$$ hình chữ nhật với kích thước $$2 \times 1$$ và $$1$$ hình vuông $$1 \times 1$$. Mỗi hình này có thể chứa nhiều nhất $$1$$ quân vua, và có tổng cộng nhiều nhất

$$\frac{(n-1)^2}{4} + (n-1) + 1 = \frac{(n+1)^2}{4}$$

quân vua. Vì thế chặn trên của số lượng các quân vua độc lập là $$\lceil \frac{n}{2} \rceil^2$$. Giá trị này có thể đạt được bằng cách đặt một quân vua vào mỗi hàng và cột xen kẽ, chẳng hạn như Hình 2(*b*), hoặc Madachy [22]. Hơn nữa, khi $$n$$ lẻ, cách sắp xếp này là duy nhất, và để đạt được giá trị lớn nhất, mỗi hàng hoặc cột không trống cần phải chứa chính xác $$\frac{n+1}{2}$$ quân vua. Cách sắp xếp duy nhất để có $$\frac{n+1}{2}$$ quân vua trên cùng một hàng là đặt một quân vua vào ô vuông ngoài cùng bên trái, rồi trong hàng đó, lần lượt cứ cách một ô thì đặt một quân vua cho tới khi một quân vua được đặt trong ô vuông ngoài cùng bên phải trong hàng đó. Mỗi cách sắp xếp hàng duy nhất này dẫn đến một cách sắp xếp tối đa duy nhất.

### “Những hiệp sĩ oai hùng”[^1]

Có thể xếp được $$\lceil \frac{n}{2} \rceil^2 + \lfloor \frac{n}{2} \rfloor^2$$ quân mã độc lập trên bàn cờ nhờ bước đi hạn chế của quân mã. Xem Watkins [38] để có một cách chứng minh đầy đủ cho kết quả này. Chứng minh tận dụng một cách xây dựng được gọi là hành trình đi tuần của quân mã (*knight's tour*) – về cơ bản là một danh sách sắp thứ tự gồm tất cả các ô trên bàn cờ tương ứng với một tập các bước đi liên tiếp của quân mã. Cách sắp xếp các quân mã là một tập con của các ô vuông trong hành trình đó, và ta phải đặt quân mã vào các ô vuông xen kẽ trong hành trình sao cho cách sắp xếp cuối cùng vẫn đảm bảo không quân nào tấn công nhau. Với điều kiện hành trình đó tồn tại, ta có thể tìm ra một cách sắp xếp với $$\lceil \frac{n}{2} \rceil^2 + \lfloor \frac{n}{2} \rfloor^2$$ quân mã không tấn công nhau. Schwenk [34] đã chứng minh rằng với mỗi bàn cờ với chiều dài chẵn sẽ có $$1$$ hành trình đó, và với hành trình tìm thấy, ta biết rằng những cách sắp xếp khả thi chỉ được tạo ra bằng cách đặt các quân mã lên tất cả các ô vuông cùng màu, đơn giản bởi vì một quân mã chỉ tấn công các ô vuông khác màu. Xem Hình 2(*c*). (Có thể lập luận tương tự cho trường hợp lẻ; xem, chẳng hạn, Watkins [38] hoặc Dudeney [10]).

![Các cách sắp xếp tối đa của tốt, vua, mã trên bàn cờ 7x7](/public/pi/tap5-so10/figures/chess-7x7-pawns-kings-knights.svg)

*Hình 2. Các cách sắp xếp tối đa của (a) 28 quân tốt, (b) 16 quân vua, và (c) 25 quân mã trên bàn cờ $$7 \times 7$$.*

## Số các cách sắp xếp tối đa

Tính số cách khác nhau để sắp xếp tối đa các quân cờ độc lập đôi khi là một bài toán khó. Khi $$n$$ lẻ, các quân vua và mã độc lập luôn đối xứng dưới tác động của các phép phản xạ và phép quay, vì thế chỉ có một cách xếp duy nhất. Khi $$n$$ chẵn, các quân mã không tấn công nhau có thể được đặt trên các ô vuông đen hoặc trắng, tạo ra hai cách xếp khác nhau. Bài toán đếm các cách khác nhau để sắp xếp các quân vua trở nên thú vị hơn khi $$n$$ chẵn. Larson [19] đưa ra một ước lượng logarit cho trường hợp này, nhưng việc tìm một con số chính xác thì vẫn là một bài toán mở. (Số cách sắp xếp cho các bàn cờ với kích thước chẵn cho tới $$n = 26$$ được tìm thấy trong dãy $$A01887$$ trên Bách Khoa Toàn Thư Trực tuyến về Dãy số Nguyên [26]). Hơn nữa, khi $$n$$ lẻ, cách sắp xếp tối đa các quân tốt là đặt chúng theo các hàng hoặc cột xen kẽ, vì thế với $$n > 1$$, có hai phương án khả thi. Với $$n$$ chẵn, số cách sắp xếp tối đa là $$\binom{n}{n/2}^2$$, như tác giả đưa ra trong [5]. Để chứng minh kết quả này, ta chọn $$2$$ tập con của $$\frac{n}{2}$$ số nguyên từ tập $$\{1, 2, \dots, n\}$$ theo $$\binom{n}{n/2}^2$$ cách. Các tập con được sắp thứ tự, ghép cặp, và dịch chuyển để tạo một danh sách sắp thứ tự gồm $$\frac{n}{2}$$ cặp tọa độ. Những cặp này tương ứng với các ô vuông thuộc một ma trận $$(\frac{n}{2} + 1) \times (\frac{n}{2} + 1)$$ sao cho các phần tử của ma trận này là tất cả những cách sắp xếp tối đa $$n$$ quân tốt không tấn công lên bàn cờ hình chữ nhật $$2 \times n$$. Từ danh sách $$\frac{n}{2}$$ cặp tọa độ, ta chọn được $$\frac{n}{2}$$ cách sắp xếp $$n$$ quân tốt không tấn công trên một hình chữ nhật $$2 \times n$$; bằng cách lần lượt đặt các cách sắp xếp này chồng lên nhau từ trên xuống dưới, ta được một sắp xếp gồm $$\frac{n^2}{2}$$ quân tốt không tấn công.

Những thảo luận chi tiết hơn về các tập độc lập tối đa và các câu hỏi liệt kê khác về các cách sắp xếp các quân vua và mã, cũng như cách sắp xếp các quân xe và tượng được miêu tả trong phần tiếp theo, có thể được tìm thấy trong nhiều cuốn sách khác nhau, ví dụ Dudeney [10], Kraitchik [21], Madachy [22], Watkins [38], và Yaglom và Yaglom [39].

## Tấn công tại khoảng cách bất kỳ

Khác với tốt, vua và mã, quân xe, tượng và hậu không bị giới hạn bởi một khoảng cách ô vuông cố định khi tấn công.

### “Những con quạ[^2] thú vị thân thương”

Vì mỗi hàng hoặc cột chỉ có thể có một quân xe, nên một cách sắp xếp tối đa các quân xe chứa chính xác $$n$$ quân. Xem Hình 3(*a*) và 3(*b*) cho những ví dụ minh họa. Và đối lập với mã, có rất nhiều cách khác nhau để sắp xếp một tập tối đa các quân xe trên bàn cờ. Dễ thấy, một sắp xếp tối đa các quân xe tương ứng với một phép hoán vị trên $$n$$ phần tử, bởi ta có thể viết một hoán vị một dãy gồm các vị trí hàng của mỗi quân xe từ cột đầu tiên cho tới cuối cùng. Từ đó, ta có $$n!$$ cách sắp xếp tối đa khác nhau. Hình 3(*a*) biểu diễn kết quả cho hoán vị $$(7, 2, 5, 3, 4, 1, 6)$$.

![Các cách sắp xếp tối đa của 7 quân xe và 12 quân tượng trên bàn cờ 7x7](/public/pi/tap5-so10/figures/chess-7x7-rooks-bishops.svg)

*Hình 3. Các cách sắp xếp tối đa của 7 quân xe và 12 quân tượng trên bàn cờ $$7 \times 7$$.*

### “Bay đi! Ngài Giám mục[^3] đáng kính của tôi ơi, Bay đi”

Tương tự với hạn chế của việc có nhiều nhất một quân xe trong mỗi cột hoặc hàng, nhiều nhất một quân tượng sẽ xuất hiện trên một đường trong $$2n - 1$$ đường chéo có hệ số góc dương (hay còn gọi đường chéo tổng), và nhiều nhất một quân tượng sẽ xuất hiện trên một đường trong $$2n - 1$$ đường chéo có hệ số góc âm (hay còn gọi đường chéo hiệu)[^4]. Tuy nhiên chặn trên $$2n - 1$$ này không thể đạt được, vì các ô vuông $$(1, 1)$$ và $$(n, n)$$ – mỗi ô đều là một ô vuông duy nhất trên đường chéo tổng của nó, xuất hiện trên cùng một đường chéo hiệu. Ta chỉ có thể chọn nhiều nhất một trong hai ô vuông này, và từ đó ta có thể đặt nhiều nhất $$2n - 2$$ quân tượng. Giá trị này luôn luôn có thể đạt được, và các ví dụ minh họa trong Hình 3(*c*), (*d*).

Như trong trường hợp của xe, có nhiều cách khác nhau để sắp xếp tối đa các quân tượng độc lập trên bàn cờ. Số cách sắp xếp tối đa của $$2n - 2$$ quân tượng được trình bày trong cuốn sách bởi Yaglom và Yaglom [39] – người bắt đầu bằng chứng minh rằng các quân tượng phải xuất hiện trên cạnh ngoài cùng của bàn cờ trong một sắp xếp tối đa: Để chọn một tập gồm $$2n - 2$$ quân tượng, đầu tiên chọn lấy một trong $$n - 2$$ ô vuông trên cùng không nằm ở góc của bàn cờ. Bằng việc di chuyển dần xuống theo các đường chéo tổng và hiệu chứa ô vuông này, ta đến hai ô vuông tiếp theo, nằm trên hai cột ngoài cùng bên trái và phải của bàn cờ. Ta hoàn thiện tập gồm $$3$$ ô vuông với một ô vuông thứ tư bằng cách di chuyển xuống theo đường chéo hiệu của ô vuông nằm ngoài cùng bên trái tới ô vuông nằm ở hàng cuối cùng. Tập gồm $$4$$ ô vuông này cùng với các đường chéo tổng và hiệu tạo thành một hình chữ nhật có đúng một đỉnh nằm ở mỗi cạnh ngoài cùng của một trong $$4$$ cạnh của bàn cờ. Một quân tượng được đặt ở một đỉnh bất kỳ chỉ có thể tấn công $$2$$ đỉnh lân cận, từ đó ta đặt $$n - 2$$ cặp tượng không tấn công nhau trên hai đỉnh đối diện của các hình chữ nhật theo $$2^{n-2}$$ cách. Cùng với cách chọn một ô vuông ở góc, cuối mỗi một trong hai đường chéo chính tạo ra $$2^n$$ các sắp xếp khả thi cho $$2n - 2$$ quân tượng không tấn công nhau.

### “Nếu tôi là Hoàng hậu, tôi sẽ làm gì?”

Một quân hậu có thể tấn công như một quân xe, vì thế trên mỗi hàng hoặc cột chỉ có thể có nhiều nhất một quân hậu. Vì vậy, $$n$$ là giới hạn trên về số lượng tối đa của các quân hậu không tấn công nhau có thể được đặt trên một bàn cờ $$n \times n$$, và việc còn lại là chứng minh cách sắp xếp như vậy luôn tồn tại. Tuy nhiên, một quân hậu lại cũng có thể tấn công như một quân tượng, và hóa ra việc liệt kê số cách sắp xếp khác nhau các quân hậu không tấn công nhau tối đa trở thành một vấn đề khó nhằn hơn bài toán của quân xe và quân tượng, và cũng không có một công thức tổng quát nào để tính số các lời giải khác nhau hoặc số các lớp tương đương khác nhau của các lời giải tương ứng với phép quay và phép phản xạ. Đây là câu hỏi mà phần còn lại của bài viết sẽ tập trung chủ yếu, nhưng trước tiên ta hãy bàn đến một số bối cảnh lịch sử.

Câu hỏi đầu tiên được ghi lại về những quân hậu không tấn công đã được đặt ra bởi Max Bezzel [3] vào năm 1848. Ông đã muốn biết cách đặt $$8$$ quân hậu như vậy trên một bàn cờ $$8 \times 8$$. Bài toán này đã được Nauck [25] tìm ra lời giải $$2$$ năm sau đó, khi ông đưa ra cả một danh sách gồm $$92$$ cách cho một bàn cờ $$8 \times 8$$. (Mặc dù ông không chứng minh đây là một danh sách đầy đủ, nhưng hãy xét đến sự tỉ mỉ và dày công để tìm ra tất cả các cách đó trước khi máy tính được phát minh!). Nauck cũng đặt ra một bài toán tổng quát hơn với $$n$$ quân hậu, bài toán hỏi về cách đặt $$n$$ quân hậu không tấn công nhau trên một bàn cờ $$n \times n$$. Câu trả lời đầu tiên cho câu hỏi này được đưa ra bởi Pauls – người đã đưa ra một lời giải cho $$n$$ quân hậu (với mọi $$n > 3$$) vào năm 1874 [27, 28]. Lời giải của ông được minh họa trên một bàn cờ $$7 \times 7$$ trong Hình 4.

![Lời giải cho bài toán 7 hậu đầu tiên được đưa ra bởi Pauls](/public/pi/tap5-so10/figures/chess-7x7-queens-pauls.svg)

*Hình 4. Lời giải cho bài toán 7 hậu đầu tiên được đưa ra bởi Pauls.*

Trong những năm tiếp theo, bài toán $$n$$ hậu tiếp tục thu hút thêm nhiều sự hứng thú. Về mặt tính toán, các lời giải có thể được tìm thấy bằng cách sử dụng thuật toán quay lui (*backtracking algorithm*), và vì lý do đó, bài toán $$8$$ hậu thường được sử dụng để minh họa thuật toán đó trong các lớp học lập trình, đặc biệt bởi Dijkstra, như có thể thấy trong bài giảng của ông [9] trong một khóa học năm 1971. Các biến đổi trên bài toán này, ví dụ bài toán $$n$$ hậu hoàn chỉnh mà cũng được Nauck giới thiệu, hỏi với một bàn cờ cỡ $$n \times n$$ và một sắp xếp có sẵn ban đầu gồm ít hơn $$n$$ quân hậu không tấn công nhau, liệu có thể mở rộng sắp xếp này thành đủ $$n$$ hậu không. Gần đây Gent, Jefferson và Nightingale [15] đã chỉ ra bài toán này là một bài toán NP–đầy đủ (*NP-complete*) – tức là ta có thể dễ dàng kiểm tra tính đúng đắn của một lời giải trong thời gian đa thức – tuy nhiên hiện nay vẫn chưa có một thuật toán thời gian đa thức nào để luôn cho một mở rộng đủ $$n$$ hậu khi biết $$n$$. Có một số các kỹ thuật để nhanh chóng tìm ra các lời giải – ví dụ, xem Sosic và Gu [36] – tuy nhiên người ta chưa chứng minh được rằng các cách đó luôn luôn thành công. Hơn nữa, thuật toán quay lui được đề cập ở phía trên sẽ luôn luôn tìm ra một lời giải, nhưng nó lại không được đảm bảo để chạy trong thời gian đa thức.

Việc tính toán số cách sắp xếp tối đa các quân hậu độc lập cũng là một bài toán mở. Số lời giải cho bài toán $$n$$ hậu được biết đối với $$n$$ lên đến $$27$$ (xem dãy $$A00170$$ trên OEIS [26]), và Bảng 1 cho thấy các giá trị với $$3 \le n \le 15$$. Trong khi các kết quả cho các số $$n$$ bé đã được biết đến hơn 100 năm về trước, những giá trị lớn hơn có thể tính được thông qua các tính toán song song qua một khoảng thời gian dài. Việc tính toán cho $$n = 27$$, như trong bài báo của Prueser và Engelhardt [30], đã được hoàn thành vào năm 2016 với việc tính toán chạy hơn 1 năm. Một số tiến bộ cũng đã được tạo ra trong việc tìm kiếm các chặn trên và chặn dưới cho các giá trị này. Một chặn trên tầm thường là $$n!$$, bởi mỗi tập gồm $$n$$ hậu độc lập có thể có nhiều nhất một hậu ở mỗi hàng và cột. Gần đây hơn, Luria [20] đã đưa ra một chặn trên cho số lời giải có cỡ $$O\left(\frac{n^n}{e^{\alpha n}}\right)$$ với $$\alpha > 1$$, trong khi trước đó, Rivin, Vardi và Zimmerman [32] đã đưa ra một chặn dưới là $$2\sqrt{\frac{p-1}{2}}$$ cho các bàn cờ với chiều dài là số nguyên tố và cũng đã chứng minh số lời giải $$n$$ hậu lớn hơn $$4^{\frac{n}{5}}$$ với $$n$$ là một bội của $$5$$ và nguyên tố cùng nhau với $$6$$.

| $$n$$ | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Số cách** | 2 | 10 | 4 | 40 | 92 | 352 | 724 | 2680 | 14200 | 73712 | 365596 | 2279184 | 14772512 |

*Bảng 1. Số các cách sắp xếp $$n$$ hậu độc lập tối đa trên một bàn cờ $$n \times n$$ với $$3 \le n \le 15$$.*

Từ đây trở đi, ta tìm hiểu các lời giải cụ thể cho bài toán sắp xếp $$n$$ hậu. Biết càng nhiều tập lời giải và các loại lời giải khác nhau, ta càng có cơ hội cải tiến các chặn cho số lời giải. Các nhà nghiên cứu đã sử dụng nhiều chiến lược khác nhau để tìm ra các lời giải $$n$$ hậu tổng quát, trong đó chỉ có một số ít cách đòi hỏi các kết quả toán học phức tạp, giống như chính bản thân bài toán $$n$$ hậu, các kỹ thuật giải đều có thể dễ dàng tiếp cận được. Các lớp đồng dư $$6$$ đã được sử dụng một cách độc lập bởi Pauls [27, 28] và Franel [14], và nhiều người khác, để đưa ra lời giải. Trong những loại lời giải này, các bàn cờ được chia theo các lớp đồng dư modulo $$6$$ của độ dài, và một lời giải tổng quát khác nhau được đưa ra đối với mỗi lớp đồng dư này. Scheid [33] và Qui [31] đều dùng đồng dư modulo $$12$$, và Falkowski và Schmitz trong [13] đã chia các lời giải theo các lớp đồng dư modulo $$24$$. Các hướng toán học khác như các hình vuông ma thuật và các hình vuông Latin (*pandiagonal Latin squares*) được Planck [29] và Stern [37] lần lượt sử dụng để tìm lời giải, và Demirors, Rafraf, và Tanik [8] tạo ra một ánh xạ giữa các lời giải $$n$$ hậu và các hình vuông bán ma thuật chuẩn $$n \times n$$. Trong một kỹ thuật khác mà ta sẽ kiểm chứng trong phần tiếp theo, cả Clark [7] và Erbas và Tanik [11] sử dụng các ma trận luân hoàn để tạo ra các lời giải. Chúng tôi giới thiệu bài tổng quan của Bell và Stevens [2] để biết thêm những thông tin chuyên sâu hơn về kĩ thuật này và các kỹ thuật khác, và xem Bảng 2 như một bảng tổng kết các kết quả về các quân cờ không tấn công nhau đã được thảo luận cho đến giờ.

| Quân cờ | Số các quân cờ trong một sắp xếp tối đa | Số các cách sắp xếp tối đa khác nhau |
| :--- | :---: | :---: |
| Tốt | $$n\left\lceil\frac{n}{2}\right\rceil$$ | $$2$$ nếu $$n$$ lẻ, $$\binom{n}{\frac{n}{2}}^2$$ nếu $$n$$ chẵn |
| Mã | $$\left\lceil\frac{n}{2}\right\rceil^2 + \left\lfloor\frac{n}{2}\right\rfloor^2$$ | $$1$$ nếu $$n$$ lẻ, $$2$$ nếu $$n$$ chẵn |
| Vua | $$\left\lceil\frac{n}{2}\right\rceil^2$$ | $$1$$ nếu $$n$$ lẻ, chưa biết nếu $$n$$ chẵn $$> 26$$ |
| Xe | $$n$$ | $$n!$$ |
| Tượng | $$2n - 2$$ | $$2^n$$ |
| Hậu | $$n$$ | chưa biết nếu $$n > 27$$ |

*Bảng 2. Các kết quả tổng kết về các tập độc lập tối đa trên một bàn cờ $$n \times n$$ với $$n > 1$$.*

## Tài liệu tham khảo

- [2] J. Bell and B. Stevens. A survey of known results and research areas for $$n$$-queens. *Discrete Math.*, 309 (2009), 1–31.
- [3] M. Bezzel ("Schachfreund"). Proposal of 8-queens problem. *Berliner Schachzeitung* 3 (1848), 363.
- [7] D. Clark. A combinatorial theorem on circulant matrices. *Amer. Math. Monthly* 92 (1985), 725–729.
- [8] O. Demirors, N. Rafraf, and M. Tanik. Obtaining N-queens solutions from magic squares and constructing magic squares from n-queens solutions. *J. Recreat. Math.* 24 (1992), 272–280.
- [9] E. Dijkstra. EWD316: A Short Introduction to the Art of Programming. Available online at `cs.utexas.edu/users/EWD/transcriptions/EWD03xx/EWD316.9.html`, 1971.
- [10] H. E. Dudeney. *Amusements in Mathematics*. Edinburgh: Thomas Nelson & Sons, Limited, 1917.
- [11] C. Erbas and M. Tanik. Generating solutions to the $$N$$-queens problem using 2-circulants. *Math. Mag.* 68 (1995), 343–356.
- [13] B.-J. Falkowski and L. Schmitz. A note on the Queens problem. *Inform. Process. Lett.* 23 (1986), 39–46.
- [14] J. Franel. $$n$$-queens solution. *L'Intermédiaire des mathématiciens* Ser. I, 1 (1894), 41.
- [15] I. Gent, C. Jefferson, and P. Nightingale. Complexity of $$N$$-Queens Completion. *J. Artificial Intelligence Research* 59 (2017), 815–848.
- [19] M. Larson. The Problem of Kings. *Electron. J. Combin.* 2 (1995), 10 pp.
- [20] Z. Luria. New bounds on the number of $$n$$-queens configurations. `arxiv.org/abs/1705.05225`.
- [21] M. Kraitchik. *Mathematical Recreations*, Norton, 1942.
- [25] F. Nauck. Briefwechseln mit allen für alle. *Illustrirte Zeitung* 377 (1850), 182.
- [26] N. J. A. Sloane, editor. *The On-Line Encyclopedia of Integer Sequences*. Available online at `oeis.org`, 2018.
- [27] E. Pauls. Das Maximalproblem der Damen auf dem Schachbrette. *Deutsche Schachzeitung: Organ für das Gesammte Schachleben* 29 (1874), 129–134.
- [28] E. Pauls. Das Maximalproblem der Damen auf dem Schachbrette, II. *Deutsche Schachzeitung: Organ für das Gesammte Schachleben* 29 (1874), 257–261.
- [29] C. Planck. The $$n$$-queens problem. *British Chess Mag.* 20 (1900), 94–99.
- [30] T. B. Preußer and M. R. Engelhardt. Putting queens in carry chains. *J. Signal Processing Systems* 88 (2017), 185–201.
- [32] I. Rivin, I. Vardi, and P. Zimmerman. The $$n$$-queens problem. *Amer. Math. Monthly* 101 (1994), 629–639.
- [34] A. J. Schwenk. Which rectangular chessboards have a knight's tour? *Math. Mag.* 64 (1991), 325–332.
- [36] R. Sosic and J. Gu. Fast search algorithms for the $$n$$-queens problem. *IEEE Transactions on Systems, Man, and Cybernetics* 21 (1991), 1572–1576.
- [37] E. Stern. Über irreguläre pandiagonale lateinische Quadrate mit Primzahlseitenlänge und ihre Bedeutung für das $$n$$-Königinnenproblem sowie für die Bildung magischer Quadrate. *Nieuw Archief voor Wiskunde* 19 (1938), 257–370.
- [38] J. J. Watkins. *Across the Board: The Mathematics of Chessboard Problems*. Princeton University Press, 2004.
- [39] A. Yaglom and I. Yaglom. *Challenging Mathematical Problems with Elementary Solutions*. Vol I: Combinatorial Analysis and Probability Theory (trans. James McCawley, Jr.). Holden-Day, 1964.

---

[^1]: Nguyên văn: “The Knight Comes Riding Two and Two” – *Knight* (từ nhiều nghĩa): Hiệp sĩ, Mã (cờ vua).
[^2]: Nguyên văn: “The Dear Delightful Rooks” – *Rook* (từ nhiều nghĩa): con quạ (động vật học), quân xe (cờ vua).
[^3]: Nguyên văn: “Fly, My Lord Bishop, Fly” – *Bishop* (từ nhiều nghĩa): Giám mục, quân tượng (cờ vua).
[^4]: Theo thuật ngữ, nếu các ô vuông được đánh số từ trái qua phải và từ trên xuống dưới bắt đầu từ $$(1, 1)$$ ở góc trên cùng bên trái, thì các ô vuông thuộc một đường chéo có hệ số góc dương có tổng các tọa độ bằng nhau, và các ô vuông trên đường chéo có hệ số góc âm có hiệu các tọa độ bằng nhau.
