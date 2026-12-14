---
layout: pi_article
issue_slug: "tap5-so09"
volume: 5
issue: "9"
year: 2021
slug: "bo-phieu-cong-bang-di-tim-vang-thau"
section: "Toán học và Cuộc sống"
title: "Bỏ phiếu công bằng: Đi tìm vàng thau"
author: "Gabriel Rosenberg và Mark Iwen (Dịch: Phạm Triều Dương)"
pages: "2-7"
lang: vi
permalink: /pi/tap5-so09/bo-phieu-cong-bang-di-tim-vang-thau/
---

*Gabriel Rosenberg và Mark Iwen* (Người dịch: *Phạm Triều Dương*)

*(Bài gốc đăng tại Fair voting: the quest for gold &#124; Klein Project Blog.)*

Có một sự kiện ít được mọi người biết đến là có tới hai bộ huy chương vàng đã được trao cho cùng một môn thi trượt băng nghệ thuật đôi tại Thế vận hội mùa đông 2002. Hai huy chương này là kết quả cuối cùng của một cuộc bỏ phiếu gây tranh cãi mà quyết định ban đầu đã dẫn đến việc những vận động viên được khán giả đánh giá là vượt trội lại không giành được huy chương vàng. Sự phẫn nộ trước quyết định này lớn đến mức Ủy ban Olympic Quốc tế (IOC) cuối cùng đã phải trao huy chương vàng thứ hai cho cặp trượt băng nghệ thuật về vị trí thứ hai để giải quyết vụ bê bối. Cũng nhờ vào vụ việc này mà kể từ sau đó, hệ thống bỏ phiếu để quyết định vận động viên trượt băng nghệ thuật nào xứng đáng nhận được huy chương đã được thay đổi (NB: Trước năm 2003, các giám khảo chấm điểm một cách độc lập cho những thí sinh và sử dụng những kết quả này để xếp hạng các vận động viên. Sau đó, người ta tổng hợp các thứ hạng này (không phải là các điểm số) để xét giải chung cuộc.)

Hãy tưởng tượng rằng bạn tham gia IOC vào năm 2003 và được giao nhiệm vụ phát triển một hệ thống bình chọn tốt hơn để đánh giá các cuộc thi trượt băng nghệ thuật trong tương lai. Bạn sẽ chọn hệ thống bình chọn nào để xếp hạng các vận động viên trượt băng nghệ thuật? Làm thế nào bạn đảm bảo rằng hệ thống bỏ phiếu là công bằng? Không có gì ngạc nhiên khi toán học có thể giúp chúng ta trả lời những câu hỏi này!

## Các hàm số tới cứu trợ: Sức mạnh của sự trừu tượng

Một cách suy nghĩ về việc tạo ra một hệ thống bỏ phiếu mới để đánh giá vận động viên trượt băng nghệ thuật (hoặc một hệ thống bỏ phiếu mới cho bất kỳ mục đích nào khác) là bắt đầu bằng cách xem xét *tất cả các hệ thống bỏ phiếu có thể có*. Sau đó, chúng ta có thể xây dựng một *hệ thống bỏ phiếu tốt* bằng cách từ từ thu hẹp tất cả các hệ thống có thể xuống thành một nhóm nhỏ hơn các lựa chọn thay thế mong muốn. Tiếp tục theo cách này, chúng ta có thể hy vọng sẽ không bỏ qua nhiều lựa chọn tốt, do đó giữ cho các lựa chọn của chúng ta là “mở” nhất có thể.

Hãy bắt đầu quá trình này bằng cách lập mô hình (là một lớp rất tổng quát) của tất cả các hệ thống bỏ phiếu có thể có. Bất kỳ hệ thống bỏ phiếu nào trong cách đặt tình huống này cuối cùng sẽ quan tâm đến việc xếp hạng một nhóm vận động viên trượt băng dựa trên *đầu vào* được cung cấp bởi một nhóm cử tri (ví dụ: các giám khảo Olympic). Giả sử rằng tập hợp các vận động viên trượt băng tham gia tranh tài của chúng ta là $$S = \{\text{Asada}, \text{Berezhnaya}, \text{Cohen}, \text{Dijkstra}, \dots\}$$, mỗi người trong số họ được chấm điểm bởi các giám khảo từ hội đồng giám khảo sau đây $$J = \{\text{Afghanistan}, \text{Bulgaria}, \text{China}, \text{Denmark}, \text{Ecuador}, \text{France}, \text{Germany}, \text{Honduras}, \text{India}\}$$.

Mỗi giám khảo ấn định điểm số cho các vận động viên trượt băng và đưa ra một thứ hạng của mình về các vận động viên trượt băng. Ví dụ: các điểm số của các giám khảo cho một cuộc thi cụ thể có thể dẫn đến bảng xếp hạng cá nhân sau (xem Bảng 1).

| Giám khảo | Hạng 1 | Hạng 2 | Hạng 3 | Hạng 4 |
| :--- | :---: | :---: | :---: | :---: |
| **Afg.** | A | C | B | D |
| **Bul.** | A | C | B | D |
| **Chi.** | A | C | B | D |
| **Den.** | D | B | A | C |
| **Eca.** | D | B | A | C |
| **Fra.** | D | B | A | C |
| **Ger.** | C | A | B | D |
| **Hon.** | C | A | B | D |
| **Ind.** | C | A | B | D |

*Bảng 1. Ví dụ về các xếp hạng đánh giá của các giám khảo.*

Bất kỳ hệ thống bỏ phiếu nào cũng phải lấy bộ gồm chín xếp hạng cá nhân này của từng giám khảo và đưa ra xếp thứ hạng cuối cùng để xác định người chiến thắng ở vị trí thứ nhất (vàng), thứ hai (bạc), thứ ba (đồng), thứ tư, thứ năm, v.v. từ tập hợp $$S$$ tất cả các vận động viên tham gia. Về mặt toán học, chúng ta có thể thấy rằng hệ thống bỏ phiếu của chúng ta chính là tập hợp các hàm nhận $$\lvert J\rvert$$ xếp thứ hạng của $$S$$ là đầu vào, và tạo ra một thứ hạng cuối cùng của $$S$$ là đầu ra. Ở đây $$\lvert J\rvert$$ ký hiệu số lượng các giám khảo trong $$J$$.

## Một số tiêu chí về chất lượng đối với một hệ thống bỏ phiếu tốt

Tất nhiên, chúng ta có thể thấy ngay rằng tập hợp gồm các hàm số này là quá tổng quát để công bằng. Ví dụ: hàm số mà luôn ấn định vận động viên trượt băng thứ hai (tức là Berezhnaya trong trường hợp này) đoạt huy chương vàng, bất kể các trọng tài thực sự bỏ phiếu như thế nào, vẫn là một hệ thống bỏ phiếu có thể xảy ra. Rõ ràng, chúng ta cần hạn chế hơn nữa các hàm bỏ phiếu có thể có của chúng ta để loại bỏ được các hệ thống bỏ phiếu không công bằng như vậy.

### Tôn trọng ý kiến nhất trí 100%: Điều kiện Pareto

Điều kiện Pareto là một trong những yêu cầu chất lượng mà hầu hết mọi người đều đồng ý rằng một hệ thống bỏ phiếu tốt cần phải có. Nói một cách dễ hiểu, điều kiện Pareto cho chúng ta biết rằng nếu một vận động viên trượt băng nghệ thuật cụ thể nào đó được tất cả các giám khảo xếp hạng cao hơn vận động viên trượt băng khác, thì một hệ thống bình chọn tốt cuối cùng sẽ xếp vận động viên trượt băng được nhất trí đánh giá cao hơn hạng vận động viên trượt băng kia (ví dụ: nếu Cohen được xếp hạng trên Berezhnaya bởi tất cả giám khảo, sau đó Cohen nên được xếp trên Berezhnaya trên bảng xếp hạng cuối cùng). Điều kiện này đại khái đảm bảo rằng một hệ thống bỏ phiếu sẽ tôn trọng các ý kiến nhất trí của cử tri.

Mặc dù rất khó để hình dung một hệ thống bỏ phiếu tự nhiên có thể dẫn đến kết quả là tất cả các người bỏ phiếu không ưa thích người xếp thứ nhất, nhưng điều này thực sự có thể xảy ra khi hệ thống bỏ phiếu là có thứ bậc về bản chất. Ví dụ, hãy xem xét bốn vận động viên trượt băng của chúng ta trình bày bài thi theo thứ tự sau: Asada, Dijkstra, Cohen và Berezhnaya. Asada và Dijkstra là hai người đầu tiên trượt băng, và sau khi họ trượt, các trọng tài thích Asada hơn với tỷ số cách biệt $$6 - 3$$. Sau đó, sau khi Cohen biểu diễn bài trượt băng của mình, các giám khảo lại bỏ phiếu với cách biệt $$6 - 3$$ rằng Cohen là vận động viên trượt băng giỏi hơn Asada. Cuối cùng, Berezhnaya ra trượt băng và các trọng tài tin chắc rằng Berezhnaya là người trượt tốt hơn Cohen và bỏ phiếu cho cô với một cách biệt $$6 - 3$$ rõ ràng. Hệ thống bỏ phiếu dựa trên các so sánh theo cặp tuần tự này sau đó có thể dẫn đến xếp hạng cuối cùng để trao huy chương là Berezhnaya (vàng), Cohen (bạc), Asada (đồng) và Dijkstra (không xếp hạng). Tuy nhiên, khi các giám khảo viết ra thứ hạng yêu thích của họ (như trong Bảng 2, mỗi hàng đại diện cho một giám khảo xếp hạng từ vị trí cao nhất ở bên trái đến vị trí thấp nhất ở bên phải), họ đã bị sốc khi phát hiện ra rằng tất cả chín người trong số họ đều nghĩ rằng Dijkstra đã trượt băng tốt hơn Berezhnaya. Huy chương vàng đã thuộc về một vận động viên trượt băng nghệ thuật được mọi người nhất trí là kém hơn người được xếp ở vị trí thứ 4!

| Giám khảo | Hạng 1 | Hạng 2 | Hạng 3 | Hạng 4 |
| :--- | :---: | :---: | :---: | :---: |
| **Afg.** | A | D | B | C |
| **Bul.** | A | D | B | C |
| **Chi.** | A | D | B | C |
| **Den.** | D | B | C | A |
| **Eca.** | D | B | C | A |
| **Fra.** | D | B | C | A |
| **Ger.** | C | A | D | B |
| **Hon.** | C | A | D | B |
| **Ind.** | C | A | D | B |

*Bảng 2. Một sắp xếp thi đấu tuần tự dẫn tới huy chương vàng dành cho Berezhnaya!*

### Tính Độc lập đối với các phương án lựa chọn không liên quan

Hãy tưởng tượng tình huống sau: Giả sử Asada và Berezhnaya đã trượt băng xong, nhưng Cohen vẫn chưa ra trượt. Trong tình huống này, tất cả các giám khảo đã quyết định xem họ thích vận động viên trượt băng nào hơn trong hai vận động viên đầu tiên, nhưng vẫn chưa chắc chắn Cohen sẽ so sánh như thế nào với họ vì cô ấy chưa biểu diễn. Tuy nhiên, các quan chức lập bảng kết quả muốn biết mọi thứ hiện giờ như thế nào (chẳng hạn, trước giờ nghỉ quảng cáo). Vì vậy, các quan chức yêu cầu ban giám khảo xếp hạng Cohen tại thời điểm này dựa trên những dự đoán tốt nhất của họ về cách cô ấy sẽ thi đấu để các quan chức có thể thông báo Asada sẽ kết thúc ra sao so với Berezhnaya. Hàm số bình chọn được tính toán, và nó xác định rằng Asada sẽ xếp hạng cao hơn Berezhnaya trên bục. Hàm bình chọn cũng đặt Cohen ở đâu đó trên bục, nhưng mọi người đều biết rằng thứ hạng chỉ là phỏng đoán và có thể sẽ thay đổi một khi Cohen thực sự ra sân trượt băng.

Sau đó, sau giờ nghỉ quảng cáo, Cohen ra trượt băng và một số giám khảo thay đổi lá phiếu của họ theo cách Cohen trình diễn. Tuy nhiên, họ không thay đổi việc họ xếp hạng Asada cao hơn Berezhnaya hay ngược lại. Nhưng khi kết quả chính thức được lập bảng thông qua chức năng bình chọn, bây giờ thì Berezhnaya đã xếp cao hơn Asada trên bục nhận giải! Điều này vừa có vẻ không công bằng, vừa khiến chương trình truyền hình tệ hại phải khởi động lại! Tại sao vị trí của Cohen lại phải xác định xem ai trong số hai vận động viên trượt băng kia tốt hơn? Một hệ thống mà ở đó hành vi kỳ lạ này không thể xảy ra được gọi là đáp ứng Tính độc lập vào các lựa chọn Không liên quan, gọi tắt là IIA. Nói một cách đại khái, một hệ thống bình chọn đáp ứng IIA sẽ không thay đổi thứ hạng từng phần đã được thiết lập trước đó dựa trên các màn biểu diễn thực hiện trong tương lai.

### Các ý kiến cải thiện không bao giờ được gây tổn hại: Tính đơn điệu

Tiếp theo, hãy tưởng tượng một tình huống trong đó kết quả huy chương được công bố với Asada giành huy chương vàng, Berezhnaya giải bạc và Cohen đồng. Tuy nhiên, giám khảo người Bulgaria sau đó bước lên phía trước và tuyên bố rằng lá phiếu của cô đã bị đọc sai. Lá phiếu của cô ấy được đọc là: Asada, Berezhnaya, Cohen, mặc dù cô ấy thực tế đã bầu Berezhnaya, Asada, Cohen. Các quan chức tính toán lại kết quả và thông báo rằng bây giờ Berezhnaya chỉ có thể đoạt được chiếc huy chương đồng. Điều này có vẻ khá kỳ lạ – việc được giám khảo xếp hạng cao hơn bằng cách nào đó đã khiến cho kết quả xếp hạng của Berezhnaya bị tổn hại đi! Một hệ thống mà một tình huống kỳ lạ như vậy không bao giờ có thể xảy ra được cho là thỏa mãn tính đơn điệu.

Thoạt nhìn, có vẻ kỳ lạ khi xem xét một tính chất như vậy. Loại hệ thống bỏ phiếu nào sẽ khiến vận động viên trượt băng bị thiệt khi được xếp hạng cao hơn? Tuy nhiên, hãy nhớ lại rằng một hệ thống bỏ phiếu tiềm năng đơn thuần chỉ là một hàm số và không có gì đòi hỏi nó phải hợp lý trong một ngữ cảnh. Việc của chúng ta chính là xác định xem những yếu tố gì sẽ làm cho hệ thống trở nên hợp lý.

Điều thú vị cần lưu ý là tính chất có vẻ hợp lý này lại KHÔNG được một số hệ thống bỏ phiếu đang rất phổ biến hiện nay đáp ứng. Trên thực tế, bất kỳ hệ thống nào có sử dụng một loạt các cuộc bỏ phiếu nước rút, chẳng hạn như hệ thống bỏ phiếu được IOC sử dụng để chọn một thành phố đăng cai Thế vận hội, đều không đáp ứng được tính chất đơn điệu. Mức độ thường xuyên xảy ra các tình huống phi đơn điệu như vậy luôn là chủ đề của nhiều nghiên cứu và tranh luận, nhưng thực tế là tình huống như vậy có thể xảy ra trong một hệ thống bỏ phiếu đang được sử dụng hiện nay, có thể sẽ khiến chúng ta phải đi tìm kiếm một hệ thống bỏ phiếu khác.

### Tính bình đẳng: Trung lập và Ẩn danh

Một tính chất khác mà chúng ta có thể mong muốn hệ thống bỏ phiếu của mình ắt phải có, dưới góc độ của sự công bằng, là hệ thống đối xử bình đẳng với tất cả các vận động viên trượt băng. Có nghĩa là, các cá nhân giống nhau sẽ phải giành chiến thắng một cách độc lập với thứ tự trượt băng, tên, quốc tịch, v.v. Chúng ta sẽ nói rằng một hệ thống có đặc điểm này đáp ứng được tính trung lập. Tương tự, chúng ta có thể mong muốn hệ thống bỏ phiếu đối xử bình đẳng với tất cả các giám khảo. Nghĩa là, phiếu bầu của giám khảo được tính để xác định xếp hạng cuối cùng của vận động viên trượt băng cũng không phụ thuộc vào thứ tự bỏ phiếu của ban giám khảo, tên, quốc tịch, v.v. Một hệ thống bỏ phiếu đáp ứng tính chất này được cho là ẩn danh.

Thật thú vị, chúng ta có thể phát hiện ra các hệ thống bỏ phiếu (thậm chí là dân chủ!) phổ biến hiện nay thiếu những đặc tính này. Ví dụ, bất kỳ quốc gia nào bầu người lãnh đạo của mình dựa trên kết quả bầu cử được tích lũy từ các khu vực địa lý khác nhau đều không đáp ứng được yêu cầu ẩn danh. Chẳng hạn, ở Hoa Kỳ, cử tri từ các tiểu bang với đa số ủng hộ một đảng chính trị có thể làm cho phiếu bầu của họ “có giá trị hơn” bằng cách tạm thời chuyển đến một tiểu bang khác mà ở đó cuộc bầu cử cạnh tranh sít sao hơn. Điều này là do cử tri từ các “bang dao động” có nhiều quyền tác động hơn để ảnh hưởng đến việc ứng cử viên nào sẽ nhận được phiếu đại cử tri ở bang của họ.

## Một vài tin xấu: Định lý Arrow

Bây giờ chúng ta đã có một số tiêu chí hợp lý mà ta muốn hệ thống bỏ phiếu Olympic của chúng ta phải đáp ứng. Trong phần này, chúng ta sẽ cố gắng xác định một tập hợp các hệ thống bỏ phiếu tốt có tất cả các thuộc tính mà chúng ta đã thảo luận ở trên. Như phần trên, chúng ta sẽ tập trung vào một hội đồng gồm 9 giám khảo xếp hạng ba vận động viên trượt băng.

Giả sử chúng ta quyết định thử nghiệm một hệ thống bình bầu bỏ phiếu mới mà ta biết nó thỏa mãn các điều kiện IIA, tính đơn điệu và tính trung lập. Để giúp cho việc kiểm tra hệ thống mới này, chúng ta hãy xem xét một trường hợp có ba nhóm giám khảo. Giả sử ba giám khảo từ các quốc gia châu Á đều ưa muốn ba vận động viên trượt băng phải được đứng trên bục theo thứ tự là Asada, Berezhnaya, Cohen. Hơn nữa, giả sử rằng hai giám khảo khu vực Bắc Mỹ thích trao huy chương cho các vận động viên trượt băng theo thứ tự là Cohen, Asada, Berezhnaya. Cuối cùng, giả sử rằng bốn giám khảo châu Âu thích các VĐV trượt băng được xếp hạng theo thứ tự là Berezhnaya, Cohen, Asada. Hệ thống bỏ phiếu của chúng ta phải đưa ra kết quả là một thứ tự nào đó cho bục trao giải.

Tiếp tục ví dụ của chúng ta, giả sử rằng hệ thống bỏ phiếu tốt của ta dẫn đến thứ tự trên bục với Berezhnaya đứng cao hơn Asada. Vì chúng ta biết rằng hệ thống của ta đáp ứng IIA, điều này ngụ ý rằng bất cứ khi nào bốn giám khảo châu Âu xếp hạng Berezhnaya trước Asada và năm giám khảo khác xếp hạng Asada trước Berezhnaya, chúng ta sẽ phải dẫn đến kết quả với Berezhnaya cao hơn Asada trên bục trao giải (tức là vị trí của Cohen sẽ không thể thay đổi bất cứ điều gì liên quan tới kết quả tương quan của Berezhnaya so với Asada!). Vì chúng ta biết hệ thống của ta là đơn điệu, kết quả này chắc chắn sẽ vẫn xảy ra ngay cả khi một số trong số năm giám khảo khác cũng xếp hạng Berezhnaya trước Asada (tức là làm như vậy chỉ cải thiện vị trí của Berezhnaya!). Điều này có nghĩa là bốn giám khảo châu Âu nắm giữ một số quyền lực độc tài theo nghĩa là BẤT KỲ KHI NÀO họ xếp Berezhnaya trước Asada, họ luôn được đảm bảo rằng Berezhnaya sẽ xếp chung cuộc trước Asada. Vì chúng ta giả định rằng hệ thống bỏ phiếu ta là trung lập, không có thông tin gì đặc biệt về Berezhnaya và Asada trong ví dụ này. BẤT KỲ KHI NÀO các giám khảo Châu Âu xếp hạng một vận động viên trượt băng trước một vận động viên trượt băng khác, các vận động viên trượt băng PHẢI hoàn thành bài thi được xếp hạng theo thứ tự đó trên bục. Vì vậy, nếu các giám khảo châu Âu bỏ phiếu với tư cách là một khối (tất cả đều bỏ phiếu theo cùng một cách), kết quả trên bục sẽ trùng với phiếu bầu của họ bất kể khối khác đã bỏ phiếu như thế nào. Chúng ta có thể nói rằng các giám khảo châu Âu có một quyền lực độc tài.

Theo kết quả của thảo luận của chúng ta trong đoạn trước, ta có thể tranh luận rằng tình huống ở trên không nên dẫn đến việc Berezhnaya xếp hạng trước Asada trên bục nhận giải. Thay vào đó, chúng ta hãy giả sử rằng về kết quả Asada phải đứng cao hơn Berezhnaya. Nhưng, sau đó chúng ta có thể xem xét nên đặt Cohen ở đâu so với Berezhnaya. Nếu thứ tự trên bục có Cohen trước Berezhnaya, thì chúng ta lại đang ở trong tình huống mà hai giám khảo Bắc Mỹ là những người duy nhất xếp Cohen trước Berezhnaya (dẫn đến việc là thứ tự trên bục phản ánh ý kiến của họ). Sử dụng cùng một lý luận mà chúng ta đã sử dụng trước đây với các thẩm phán châu Âu, điều này có nghĩa là các giám khảo Bắc Mỹ có quyền lực độc tài! Nếu chúng ta không muốn một thiểu số nắm quyền độc tài, thì chúng ta buộc phải đặt Asada cao hơn Berezhnaya cao hơn Cohen trên bục trao giải. Nhưng, điều đó suy ra rằng Asada đang xếp hạng cao hơn Cohen. Vì ba giám khảo châu Á là những người duy nhất xếp Asada trước Cohen trong bảng xếp hạng của họ, quy trình lập luận tương tự mà chúng ta đã sử dụng với các giám khảo châu Âu giờ đây sẽ cho thấy các giám khảo châu Á có quyền lực độc tài. Chế độ độc tài là không thể tránh khỏi!

Vì hệ thống bỏ phiếu của chúng ta phải dẫn đến một xếp hạng nào đó trên bục trao giải cho tình huống cụ thể này, một trong ba nhóm giám khảo của chúng ta phải có quyền lực độc tài. Có nghĩa là, trong mọi tình huống mà nhóm đó bình chọn như một khối với cùng các sắp xếp thứ hạng, kết quả trên bục sẽ đồng ý với phiếu bầu của họ. Điều này khá tệ ở chỗ chúng ta sẽ có một nhóm bao gồm một số thiểu số các giám khảo có quyền lực khi cùng phối hợp có thể kiểm soát kết quả của hệ thống bỏ phiếu. Tuy nhiên, vấn đề thậm chí còn tồi tệ hơn. Khi chúng ta có một nhóm độc tài, chúng ta có thể chia nhóm đó thành hai nhóm con và sử dụng lập luận tương tự như trên cho thấy rằng một trong những nhóm con đó là độc tài. Bằng cách tiếp tục chia nhỏ hơn nữa các nhóm độc tài này, cuối cùng chúng ta chỉ còn lại một nhóm bao gồm một giám khảo duy nhất – một nhà độc tài. Kenneth Arrow đã chứng minh những kết quả này vào năm 1950 ngay cả trong những điều kiện yếu hơn là hệ thống bỏ phiếu chỉ thỏa mãn IIA và điều kiện Pareto.

## Lý thuyết bỏ phiếu

Arrow là một trong những người đầu tiên nghiên cứu công việc bỏ phiếu từ góc độ toán học này, nghĩa là, coi đó là các hàm số có thể có hoặc không có các thuộc tính mong muốn nhất định. Tuy nhiên, công trình của ông đã mở ra cánh cửa cho một lĩnh vực nghiên cứu hoàn toàn mới, trong đó các nhà toán học, kinh tế học và khoa học chính trị vượt qua các ranh giới và chia sẻ ý tưởng về những gì có thể và những gì mong muốn. Ví dụ, Allan Gibbard vào năm 1973 và Mark Satterthwaite vào năm 1975 đã xem xét tính chất liệu một hệ thống bỏ phiếu có thuộc tính nào đó (dường như không mong muốn) mà nó có thể bị thao túng hay không. Nói cách khác, có thể có những tình huống mà ai đó có thể đạt được kết quả mong muốn hơn bằng cách nói dối về phiếu bầu của họ. Công trình của họ đã dẫn đến kết luận rằng những hệ thống bỏ phiếu không thể thao túng hoặc có một nhà độc tài duy nhất, hoặc có ít nhất một tình huống trong đó không bao giờ chọn được người chiến thắng. Các nhà nghiên cứu tiếp theo đã xem xét các câu hỏi như hiện tượng thao túng như vậy có thể xảy ra thường xuyên ra sao, và khả năng hiện tượng xảy ra là thế nào.

## Lời kết

Chúng ta thấy được rằng lý luận toán học, thông qua các định nghĩa chính xác cẩn thận và chứng minh logic, có thể được áp dụng cho các tình huống ngoài toán học và khoa học tự nhiên. Lập luận như vậy có thể cần thiết để thuyết phục được bản thân về một kết quả thoạt nhìn có vẻ phản trực giác. Trong bối cảnh của ví dụ về Thế vận hội của chúng ta, ta có thể thấy rằng trên thực tế không thể đáp ứng cả bốn đặc tính tốt mà chúng ta mong muốn hệ thống bỏ phiếu của mình có được, ít nhất là nếu nó chỉ dựa trên thứ hạng được xếp của ban giám khảo.

Tuy nhiên, ta không nên chìm đắm trong tuyệt vọng. Phân tích của chúng ta ở trên cho ta biết rằng, một cách đơn giản, ta phải xem xét một lớp lớn hơn các sơ đồ bỏ phiếu trong quá trình tìm kiếm ra một hệ thống tốt. Các giải pháp ví dụ gồm có việc thực sự sử dụng điểm bằng số mà mỗi giám khảo Thế vận hội tạo ra để biểu diễn một tiêu chuẩn nào đó, ngoài việc chỉ xếp hạng theo thứ tự yêu thích riêng của họ. Các phiên bản chỉnh sửa khác bao gồm cả việc đưa một lượng nhỏ đại lượng ngẫu nhiên vào sơ đồ bỏ phiếu. Ví dụ, thỉnh thoảng chúng ta có thể bỏ ngẫu nhiên một số điểm của các giám khảo, do đó thiết lập một sơ đồ bỏ phiếu không phải là một hàm có dạng mà ta đã xem xét. Trên thực tế, giải pháp cuối cùng này là một trong những khía cạnh đã được thông qua như một phần của phương pháp bình chọn cho môn trượt băng nghệ thuật mới được triển khai vào năm 2004!

## Tài liệu tham khảo

1. *For All Practical Purposes* by COMAP, 8th ed., W.H. Freeman & Company, 2008.
2. G. Szpiro, *Numbers Rule: The Vexing Mathematics of Democracy, from Plato to the Present*, Princeton University Press, 2010.
