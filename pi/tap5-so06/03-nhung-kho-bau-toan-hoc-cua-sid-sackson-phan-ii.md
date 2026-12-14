---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "nhung-kho-bau-toan-hoc-cua-sid-sackson-phan-ii"
section: "Quán Toán"
title: "Những kho báu toán học của Sid Sackson (Phần II: Các trò chơi Springerle, Bowling Solitaire và Lời kết)"
author: "J. Henle (Người dịch: Quốc Văn)"
pages: "16-20"
lang: vi
permalink: /pi/tap5-so06/nhung-kho-bau-toan-hoc-cua-sid-sackson-phan-ii/
---

*Theo Math Intelligencer 41, (2019).*

## Trò chơi *Springerle*

Sackson đã viết một loạt các cuốn sách đầy cảm hứng, mỗi cuốn bao gồm một bộ các trò chơi của ông trên một chủ đề chung. Một cuốn sách về các trò chơi hợp tác; một cuốn khác về các trò chơi solitaire; một cuốn về các trò chơi tính toán; một cuốn về các trò chơi chữ.

Trò chơi *Springer* dành cho hai người được giới thiệu trong một trong những cuốn sách này, *Vượt ra ngoài trò chơi Tic–Tac–Toe*. Trò chơi được đặt tên theo tên của họa sĩ và nghệ sỹ in người Đức Ferdinand Springer, mà một số tác phẩm của ông trông giống như một bảng *Springer* ở đoạn cuối trò chơi.

Ferdinand Springer là con trai của Ferdinand Springer Junior, cháu của Ferdinand Springer Senior, chắt của Julius Springer, người đã sáng lập nhà hãng xuất bản Springer–Verlag vào năm 1842, nhà xuất bản của tạp chí “*The Mathematical Intelligencer*”. Thật tình cờ, có một mối liên hệ giữa Springer và các trò chơi. Biểu trưng của công ty là một quân mã của cờ vua. Điều này một phần vì *Springer* là từ trong tiếng Đức để chỉ quân mã của cờ vua, và một phần đến từ tình yêu của Julius và Ferdinand Springer dành cho cờ vua.

*Springer* có một bảng lớn và một bộ các luật chơi hơi phức tạp cho những gì xác định chiến thắng. Tôi đã chuyển thể nó xuống một trò chơi đơn giản hơn, mà tôi gọi là *Springerle*.

*Springerle* được chơi trên bảng nhỏ này:

![Bảng chơi Springerle](/public/pi/tap5-so06/figures/fig13-springerle-ban-co.svg)

Người chơi luân phiên tô màu các hình tam giác bằng màu của họ (chẳng hạn, Người chơi 1 tô bằng màu xanh lam, Người chơi 2 tô bằng màu đỏ), với điều kiện là không có hai hình tam giác nào của cùng một người chơi được phép có chung cạnh.

Một người chơi thắng cuộc nếu các hình tam giác của anh ta tạo thành một mạng lưới được kết nối bởi các đỉnh của các tam giác và mạng lưới các tam giác chứa một phần của mỗi cạnh của hình vuông ban đầu. Hình bên phải trên đây là chiến thắng cho Người chơi 1 (màu xanh).

Bạn có thể nghĩ rằng người đi trước có lợi thế hơn. Thế nhưng hạn chế về các tam giác kề nhau tạo ra sự khác biệt. Ví dụ: nếu Người chơi 1 bắt đầu như hình bên trái dưới đây thì Người chơi 2 có thể đảm bảo Người chơi 1 thua bằng cách chơi như hình bên phải, bởi vì bây giờ Người chơi 1 không thể kẻ được một mạng lưới các tam giác chứa một phần của cạnh trên cùng của hình vuông.

![Ví dụ chiến lược chặn trong Springerle](/public/pi/tap5-so06/figures/fig14-springerle-chien-luoc.svg)

Ví dụ trên cũng cho thấy rằng trận hòa có thể xảy ra, nghĩa là không có người chơi nào thắng cuộc. Tuy nhiên, tôi đoán rằng Người chơi 1 có chiến lược thắng cuộc. Thế nhưng, tôi không chứng minh được điều đó. Ai đó có thể giúp đỡ tôi không?

Người ta có thể gọi *Springerle* là “*trò chơi vượt qua*”, giống như trò chơi *hex* (được phát minh độc lập bởi Piet Hein và John Nash). Có một chứng minh tuyệt vời dựa theo “*đánh cắp – chiến lược*” cho thấy Người chơi 1 có chiến lược chiến thắng trong trò chơi hex. Nó hoạt động như sau: nếu Người chơi 2 có chiến lược chiến thắng, thì Người chơi 1 có thể “đánh cắp” nó, tức là sử dụng nó để giành chiến thắng trong trò chơi. Ví dụ trên cho thấy rằng một chứng minh như vậy sẽ không hoạt động trong trò chơi này.

Sự thú vị của *Springerle* nằm ở chỗ một người chơi có thể dễ dàng bị ngăn không cho chạm vào một cạnh hình vuông. Điều đó gây khó khăn cho việc thiết kế một tấm bảng có kích thước lớn phù hợp. Điều này có thể giải thích các luật chơi phức tạp hơn của Sid Sackson cho bảng $$9 \times 9$$.

## Trò chơi *Bowling Solitaire*

Đây là một trò chơi solitaire sử dụng hai mươi quân bài. Lấy ra từ một bộ bài Tây hai quân của mỗi số từ $$2$$ đến $$10$$ và hai quân Át — chất bài không quan trọng, chỉ có số của quân bài là quan trọng, trong đó quân Át được hiểu là số $$1$$. Tôi sẽ giả thiết rằng bạn đọc đã quen với cách tính điểm trong trò chơi bowling.

Xáo các quân bài và xếp $$10$$ quân bài lật ngửa có dạng như cách sắp xếp các ki trong trò chơi bowling, và xếp $$10$$ quân thành các cọc năm quân, ba quân và hai quân úp xuống nhưng mỗi quân trên cùng của mỗi cọc được lật lên.

![Bố trí bài Bowling Solitaire và nước đi đầu tiên](/public/pi/tap5-so06/figures/fig15-bowling-solitaire.svg)

Mục đích của trò chơi, tất nhiên, là đánh đổ các ki. Bạn có thể đánh đổ một, hai hoặc ba quân bài kề nhau bằng cách sử dụng một quân bài từ một trong các cọc nếu tổng các quân bài kề nhau đó có cùng chữ số hàng đơn vị với quân bài lật ngửa của cọc. Ví dụ, bạn có thể sử dụng quân bài số $$4$$ ở cọc thứ hai để loại bỏ (đánh đổ) các quân bài $$6$$ và $$8$$ (do $$6 + 8 = 14$$ có cùng chữ số hàng đơn vị với quân bài $$4$$ của cọc thứ hai).

Quân số $$4$$ cũng có thể được sử dụng để đánh đổ các quân Át và $$3$$, hoặc các quân $$4, 3$$ và $$7$$. Nhưng bạn chỉ có thể dùng quân $$4$$ để làm một trong những điều đó mà thôi. Khi các ki bị đánh đổ, các quân bài đó cũng như quân bài từ cọc bài sẽ bị loại bỏ, đồng thời quân bài tiếp theo của cọc sẽ được lật lên.

**Luật chơi đặc biệt:** Bạn không được phép đánh đổ bất kỳ ki nào ở hàng sau cùng bằng quân bài đầu tiên.

Bạn tiếp tục đánh đổ các ki cho đến khi bạn không thể làm nữa, hoặc không còn muốn nữa. Đó là quả bóng (bowling) đầu tiên của bạn. (Đây là trò chơi bowling, bạn nhớ không?) Tại thời điểm này, bạn loại bỏ các quân bài trên cùng của các cọc và lật các quân bài trên cùng mới.

Bạn tiếp tục đánh đổ các ki; đây là quả bóng thứ hai của bạn. Khi bạn dừng lại, hãy loại bỏ các quân bài trên cùng của các cọc và lật các quân bài mới của cọc. Bạn lại tiếp tục đánh đổ các ki một lần nữa. Đó là quả bóng thứ ba của bạn.

Hãy suy nghĩ về cấu hình mà chúng ta nhận được sau khi chia bài ở trên. Chúng ta có thể đánh đổ các quân $$6$$ và $$8$$ với quân $$4$$. Sau đó, chúng ta có thể loại các quân $$2, 4$$ và $$3$$ với quân $$9$$. Hãy làm điều đó. Đầu tiên là các quân $$6$$ và $$8$$.

*(Lưu ý: Đây không phải là một ví dụ được xây dựng cẩn thận. Tôi đã xáo và chia bài và nhận được cấu hình này. Đây là ví dụ thực.)*

Ồ! Dưới quân $$4$$ là quân $$9$$. Bây giờ chúng ta hãy sử dụng một trong hai quân $$9$$.

Chúng ta có thể hạ quân Át và hai quân $$7$$ bằng quân $$5$$. Nhưng sau đó chúng ta sẽ không bao giờ loại được quân $$5$$ còn lại, bởi vì khi đó sẽ không còn quân $$5$$ nào nữa. Thay vào đó, chúng ta cũng có thể chơi đơn giản như sau: đánh đổ quân $$5$$ bằng quân $$5$$ và sau đó là quân $$7$$ và quân Át bằng quân $$8$$. Nhưng nếu chơi như vậy thì chúng ta sẽ còn lại các quân $$7$$ và quân $$10$$ và chúng ta sẽ không bao giờ có thể hạ gục tất cả chúng được (vì không còn quân $$7$$ nữa).

Khả năng cuối cùng là sử dụng quân $$9$$ còn lại để đánh đổ các quân $$5$$ và hai quân $$7$$. Điều đó đem lại chúng ta một cơ hội để có một Gục (*Strike*) hay một Dư (*Spare*). Chúng ta hãy chơi như vậy nhé.

Phù! Ta đã kết thúc quả bóng đầu tiên. Chúng ta đã đánh đổ được tám ki. Chúng ta nhận được gì cho quả bóng tiếp theo? (Còn lại hai ki là Át và $$10$$; các cọc lật lên $$5, 3, 8$$).

Ồ không! Chúng ta không đánh đổ được ki nào cả (sau khi bỏ trên cùng, còn lại cọc $$6$$).

Và cho quả bóng cuối cùng? (Lật lên quân $$10$$).

Tốt! Cũng được đấy chứ! Hãy hạ quân $$10$$ bằng quân $$10$$ và lật quân bài mới. Có hai quân bài bên dưới quân $$10$$ của cọc còn lại. Ta biết chúng gồm một quân $$2$$ và một quân Át. Nghĩa là chúng ta có $$50\%$$ cơ hội giành được Mười điểm cho lượt chơi này. Tuyệt!

## Trò chơi *Lời kết*

Tôi sẽ kết thúc bài viết bằng một trò chơi nữa của Sackson. Đó là một trò chơi chữ, nhưng vẫn có tính toán học theo định nghĩa mà tôi đã đưa ra ở đầu bài viết: nó có thể được mô tả một cách đầy đủ và rõ ràng (khi một từ điển đã được chọn). Đây là một trò chơi tuyệt vời. Việc đây là một trò chơi chữ có nghĩa là nó không có tính thẩm mỹ của sự đơn giản, bởi vì bộ quy tắc của nó chứa toàn bộ từ điển tiếng Anh. Tuy nhiên, nó là một trò chơi tuyệt vời, tao nhã theo góc độ toán học. Đây là một trò chơi đố chữ đầy thử thách, thú vị mà chỉ cần tới một tờ giấy và một cây bút chì. Chơi nó trên một chuyến đi máy bay và thời gian sẽ trôi qua nhanh chóng.

*Lời kết* được chơi trên bảng ô vuông $$9 \times 9$$. Bắt đầu bằng cách điền vào chín ô vuông ở giữa bằng bất kỳ chữ cái nào bạn thích. Tôi thường lấy một cuốn sách, giở một trang nào đó và điền vào những chữ cái đầu tiên tôi nhìn thấy. Thế nhưng chúng ta đang ở trên một chiếc máy bay nên không có sẵn sách; tôi nhìn thấy gì nhỉ? *“Fasten seat belts”* (Thắt dây an toàn.) À được rồi (`FAS / TEN / SEA`).

![Bảng 9x9 trò chơi Lời kết](/public/pi/tap5-so06/figures/fig16-loi-ket-9x9.svg)

Ở mỗi nước đi, bạn điền một chữ cái vào một ô vuông bên cạnh một chữ cái đã được điền. Bạn ghi được một số điểm bằng cách sắp xếp lại các chữ cái liên tiếp theo một hướng nào đó để tạo thành một từ. Ví dụ: bằng cách điền chữ `P` bên cạnh chữ `S` ở góc trên cùng bên phải, bạn có thể nhận được từ `SAP` theo hướng nằm ngang và từ `PEN` theo đường chéo. Bạn không được phép nhảy qua các chữ cái, chẳng hạn không được phép sử dụng `S` và `F` mà không sử dụng `A`.

`SAP` và `PEN` là những từ có ba chữ cái, nhưng số điểm mà bạn ghi được không phải là tổng mà là tích của số các chữ cái của các từ được tạo ra. Nghĩa là, với nước đi này bạn ghi được chín điểm.

Tuy nhiên, đó không phải là nước đi đầu tiên tốt nhất. Nếu đặt chữ `T` ở cùng vị trí đó sẽ cho chúng ta các từ `FAST` và `TEN`. Cách chơi đó sẽ đem lại mười hai điểm.

Thậm chí, ta có thể chơi tốt hơn bằng cách đặt chữ `I` bên cạnh chữ `T`.

Với nước đi này bạn ghi được mười sáu điểm, điều này đến từ các từ `IF`, `TINE` và `IS`.

Điều đặc biệt hay của trò chơi này nằm ở các giai đoạn sau, điểm số ghi được sẽ rất cao, lên đến hàng trăm điểm, do đó bạn có thể tạm bị dẫn với chênh lệch điểm số lớn nhưng vẫn có thể đuổi kịp nhanh chóng. Nhân tiện, bạn có thấy rằng nếu Người chơi 1 đặt chữ `I` như ở trên, thì Người chơi 2 có thể ghi được $$24$$ điểm không?

Trò chơi kết thúc khi cả bốn cạnh của hình vuông đều có chữ cái.
