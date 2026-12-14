---
layout: pi_article
issue_slug: "tap6-so04"
section: "Toán học và Cuộc sống"
title: "Toán học trong máy chụp cắt lớp"
author: "Chris Budd, Cathryn Mitchell (Người dịch: Nguyễn Chu Gia Vượng)"
pages: "2–10"
lang: vi
permalink: /pi/tap6-so04/toan-hoc-trong-may-chup-cat-lop/
---

# Toán học trong máy chụp cắt lớp[^*]

*Chris Budd – Cathryn Mitchell*  
*(Người dịch: Nguyễn Chu Gia Vượng[^1])*

Toán học thực sự có thể cứu sống bạn? Tất nhiên là nó có thể! Toán học có ứng dụng trong nhiều vấn đề quan trọng liên quan đến sức khỏe và hạnh phúc của con người. Trong bài viết này, chúng tôi sẽ mô tả cách mà toán học trong công nghệ chụp cắt lớp đã trở thành một trong những ứng dụng quan trọng nhất của toán học trong những vấn đề giữ cho bạn sống sót. Y học hiện đại sử dụng nhiều các phương pháp chẩn đoán hình ảnh, khởi đầu từ việc sử dụng tia X vào đầu thế kỷ 20.

Về cơ bản, các phương pháp chẩn đoán hình ảnh này có hai dạng. Các phương pháp chụp X–quang và siêu âm sử dụng nguồn bức xạ bên ngoài cơ thể. Bức xạ được ghi lại sau khi nó đi qua cơ thể và hình ảnh y học được tạo ra từ cách mà nó được hấp thụ. Khi sử dụng tia X, quá trình này được gọi là *chụp cắt lớp vi tính trục* (tiếng Anh: computerized axial tomography) hay viết tắt là CAT. (Từ cắt lớp – tiếng Anh: tomography – có nguồn gốc từ tiếng Hy Lạp, “tomos” có nghĩa là “cắt” hoặc “lát”.) Bài viết này sẽ xem xét quá trình này một cách chi tiết.

Các phương pháp chẩn đoán hình ảnh khác sử dụng một nguồn bức xạ bên trong cơ thể. Chúng bao gồm phương pháp *chụp cộng hưởng từ* (MRI), *chụp cắt lớp phát xạ positron* (PET) và *chụp cắt lớp vi tính phát xạ photon đơn* (SPECT). Các phương pháp này có những ưu điểm nhất định so với CAT, cả về độ phân giải hình ảnh và độ an toàn, vì các tia X rất dễ làm tổn thương các mô mềm. Nền tảng toán học đằng sau phương pháp chụp cắt lớp đã được nhà toán học Johann Radon nghiên cứu vào năm 1917. Nhưng phải rất lâu sau đó, vào những năm 1960, Allan McLeod Cormack, với sự cộng tác của Godfrey Newbold Hounsfield, mới phát triển chiếc máy chụp cắt lớp đầu tiên có thể được dùng trong thực tế, chiếc máy chụp cắt lớp EMI nổi tiếng. Cormack đã giành được Giải thưởng Nobel cao quý với công trình này. Các mẫu máy đầu tiên chỉ có thể chụp một vật thể có kích thước bằng đầu người, nhưng các mẫu chụp toàn bộ cơ thể ra đời không lâu sau đó.

Phương pháp chẩn đoán hình ảnh y học hoạt động nhờ sự kết hợp của các kỹ thuật đo lường rất cẩn thận, các thuật toán máy tính phức tạp và lý thuyết toán học sâu sắc. Đó là thứ toán học mà chúng tôi sẽ mô tả ở đây. Chúng tôi cũng sẽ giới thiệu nhiều ứng dụng khác của lý thuyết toán học của phương pháp chụp cắt lớp, bao gồm kỹ thuật chụp ảnh khí quyển, dò mìn, và hơi phù phiếm hơn một chút, đó là giải các câu đố Sudoku.

## Bài toán giao sữa và Sudoku sát thủ

Trước khi tìm hiểu sâu hơn về khoa học y tế, chúng ta sẽ bắt đầu với một ví dụ đơn giản để minh họa các nguyên tắc của kỹ thuật chụp cắt lớp; nó liên hệ một cách đẹp đẽ với nhiều loại câu đố Sudoku phổ biến gần đây. Ví dụ này liên quan đến bài toán giao sữa. Hãy tưởng tượng rằng sữa và nước trái cây được giao trong các chai đặt trong các khay nhựa có $$9$$ ngăn, được sắp xếp như một lưới $$3 \times 3$$. Mỗi ngăn của một khay chứa một chai có thể là chai sữa, chai nước trái cây hoặc là chai rỗng. Câu hỏi đặt ra là: chai nào nằm ở ngăn nào?

Thật không may, có các khay nhựa khác nằm ở bên trên và bên dưới chiếc khay mà chúng ta quan tâm, vì vậy chúng ta không thể nhìn từ trên xuống chiếc khay được. Thoạt nhìn, dường như không có cách nào giải quyết vấn đề này. Tuy nhiên, chúng ta có thể nhìn ngang qua các chai và đo lượng ánh sáng bị hấp thụ theo các hướng khác nhau. Các loại chai khác nhau hấp thụ lượng ánh sáng khác nhau. Các phép đo đạc cẩn thận chỉ ra rằng một chai sữa hấp thụ được $$3$$ đơn vị, một chai nước trái cây là $$2$$ đơn vị và một chai rỗng là $$1$$ đơn vị. Nếu một chùm ánh sáng được chiếu qua một số chai thì lượng ánh sáng bị hấp thụ này sẽ được cộng dồn lại. Ví dụ, nếu chùm ánh sáng chiếu qua một chai sữa và một chai nước trái cây thì có $$5$$ đơn vị ánh sáng bị hấp thụ. Nếu nó đi qua $$3$$ bình rỗng thì có $$3$$ đơn vị ánh sáng bị hấp thụ.

Trong ví dụ dưới đây, chúng tôi đã ghi lại lượng ánh sáng bị hấp thụ khi chiếu ánh sáng qua từng hàng và từng cột.

![Lượng ánh sáng bị hấp thụ qua từng hàng và từng cột](/public/pi/tap6-so04/figures/fig01-khay-sua.svg)

Để giải câu đố này, chúng ta phải đặt một chai với khả năng hấp thụ $$1, 2$$ hoặc $$3$$ đơn vị ánh sáng vào mỗi ngăn, với tổng lượng ánh sáng hấp thụ ở hàng thứ nhất bằng $$5$$ đơn vị, ở hàng thứ hai bằng $$6$$ đơn vị, v.v. Cột ở giữa có $$3$$ chai và hấp thụ tổng cộng $$3$$ đơn vị ánh sáng. Do đó chỉ có một khả năng duy nhất là mỗi ngăn của cột này chứa một chai rỗng (mỗi ngăn hấp thụ $$1$$ đơn vị ánh sáng). Còn những ngăn khác thì sao? Thật không may, chúng ta không (chưa) có đủ thông tin để giải câu đố này. Sau đây là hai lời giải khác nhau:

![Hai lời giải khác nhau cho bài toán khay sữa](/public/pi/tap6-so04/figures/fig02-hai-loi-giai-khay-sua.svg)

Chúng ta đang đối mặt với một tình huống khá bất thường đối với một nhà toán học là có hai lời giải hoàn toàn hợp lý cho cùng một bài toán. Các bài toán như thế này được gọi là *các bài toán đặt không chỉnh* và thường gặp trong các tình huống mà ta tìm cách trích xuất các thông tin từ một hình ảnh. Để biết chính xác cách sắp xếp của các chai, chúng ta cần thêm thông tin. Rõ ràng, ta có thể bổ sung thông tin bằng cách đo lượng ánh sáng bị hấp thụ dọc theo hai đường chéo của khay. Chúng ta làm điều này và thấy rằng $$6$$ đơn vị ánh sáng bị hấp thụ dọc theo đường chéo đi từ góc trên cùng bên trái tới góc dưới cùng bên phải và $$3$$ đơn vị ánh sáng bị hấp thụ dọc theo đường chéo đi từ góc dưới cùng bên trái tới góc trên cùng bên phải. Từ những thông tin bổ sung này, rõ ràng là chỉ có lời giải đầu tiên là khớp với các phép đo đã thực hiện, còn lời giải thứ hai thì không. Với một chút toán, có thể chỉ ra được rằng nếu có thể đo đạc được chính xác lượng ánh sáng bị hấp thụ bởi mỗi hàng, mỗi cột và hai đường chéo thì chúng ta có thể xác định được cách mà các chai được sắp xếp trong khay, và cách sắp xếp đó là duy nhất.

Vấn đề này trông có vẻ tầm thường, nhưng nó rất giống với bài toán về hình ảnh y học mà chúng ta sẽ mô tả trong phần tiếp theo, và cho thấy tầm quan trọng của việc thu thập đủ thông tin về một tình huống để đảm bảo rằng chúng ta biết chính xác những gì đang diễn ra.

Nếu bạn đọc có cảm giác quen thuộc ít nhiều với những gì trên đây thì quả đúng là như vậy. *Sudoku sát thủ* là một phiên bản nâng cao của trò chơi Sudoku phổ thông. Trong Sudoku sát thủ, cũng như trong Sudoku phổ thông, người chơi cần điền các số từ $$1$$ đến $$9$$ trong một lưới sao cho mỗi số xuất hiện đúng một lần trong mỗi hàng và mỗi cột. Tuy nhiên, thay vì cung cấp cho người chơi một số con số trong cấu hình ban đầu (như trong Sudoku), Sudoku sát thủ cho bạn biết tổng của một số các tổ hợp nhất định các con số. Điều này giống hệt với bài toán được mô tả ở trên.

## CAT và phép biến đổi Radon

Cho đến tận gần đây, nếu có điều gì không ổn bên trong cơ thể, bạn sẽ phải được phẫu thuật để tìm hiểu xem nó là gì. Bất kỳ ca phẫu thuật nào như vậy đều mang những rủi ro đáng kể, đặc biệt là trong trường hợp có vấn đề về não. Tuy nhiên, ngày nay điều đó không còn nữa; như chúng tôi đã mô tả trong phần giới thiệu, các bác sĩ hiện nay có thể sử dụng nhiều kỹ thuật chụp cắt lớp khác nhau để quan sát bên trong cơ thể bạn một cách hoàn toàn an toàn.

Trong chiếc máy chụp cắt lớp, bệnh nhân nằm trên đệm và được dịch chuyển xuyên qua một lỗ hổng ở giữa thiết bị. Lỗ hổng này có một nguồn phát tia X quay xung quanh bệnh nhân. Tia X được phát ra từ nguồn này đi qua bệnh nhân và sau đó được thu lại ở phía bên kia. Cường độ của tia X có thể được đo đạc chính xác và kết quả thu được được xử lý. Các chùm tia X tạo ra được minh họa trong hình dưới đây (để cho thuận tiện, bệnh nhân được mô tả bởi một đường tròn).

![Các chùm tia X đi qua bệnh nhân](/public/pi/tap6-so04/figures/fig03-chum-tia-x.svg)

Khi tia X đi qua bệnh nhân, nó bị cản lại một phần và do đó giảm cường độ. Mức độ suy giảm phụ thuộc vào chất liệu mà nó đi qua: cường độ của nó giảm nhiều hơn khi đi qua xương so với khi đi qua cơ, cơ quan nội tạng hoặc một khối u. Bước quan trọng trong việc tái tạo hình ảnh của cơ thể từ một tập hợp các phép đo tia X là đo đạc một cách cẩn thận và chính xác mức hấp thụ tia X của các vật liệu khác nhau.

Khi một tia X đi qua một vật, nó sẽ đi theo một đường thẳng, và tổng lượng hấp thụ của nó bằng tổng lượng bị hấp thụ bởi các vật liệu mà nó đi qua. Để xem điều này diễn ra như thế nào, chúng ta cần sử dụng một ít toán giải tích. Hãy tưởng tượng rằng tia X di chuyển dọc theo một đường thẳng và ở khoảng cách $$s$$ sâu vào bên trong vật, nó có cường độ là $$I(s)$$. Khi $$s$$ tăng, $$I(s)$$ giảm do tia X bị hấp thụ một phần. Bây giờ, nếu tia X đi được một khoảng cách nhỏ là $$\delta s$$ thì cường độ của nó sẽ giảm đi một đại lượng nhỏ là $$\delta I$$. Sự giảm này phụ thuộc vào cả cường độ của tia X và *mật độ quang học* $$u(s)$$ của vật liệu. Nếu khoảng cách di chuyển là đủ nhỏ, sự giảm cường độ phụ thuộc vào mật độ quang học qua công thức

$$\delta I = -u(s)I(s)\delta s.$$

Bây giờ, giả sử tia X đi vào vật với cường độ ban đầu là $$I_{\text{bắt đầu}}$$ và ra khỏi vật với cường độ đo đạc được là $$I_{\text{kết thúc}}$$. Bằng cách tính đến tất cả những đóng góp vào việc giảm cường độ của tia X của tất cả các phần của vật mà nó đi qua, chúng ta thấy rằng sự suy giảm cường độ được cho bởi công thức

$$I_{\text{kết thúc}} = I_{\text{bắt đầu}}e^{-R},$$

trong đó $$R = \int u(s)\,ds$$.

Đây là sự suy giảm của một tia X và nó cung cấp một số thông tin về vật. Trong hình dưới đây, chúng ta thấy một vật thể bị chiếu xạ bởi một số tia X và cường độ của các tia được đo đạc trên một đầu thu. Ở đây một số tia X đi qua toàn bộ vật thể và bị hấp thụ mạnh nên cường độ của chúng (đo ở vị trí tâm của đầu thu) thấp, trong khi những tia khác đi qua vật thể ít hơn và ít bị hấp thụ hơn. Như vậy, vật thể tạo ra một “bóng râm” từ các tia X và nhờ vậy chúng ta có thể tính được các kích thước cơ bản của nó. Chúng ta minh họa điều này dưới đây.

![Bóng râm tia X trên đầu thu](/public/pi/tap6-so04/figures/fig04-bong-ram-tia-x.svg)

Cường độ của tia X tại điểm mà nó chạm vào đầu thu phụ thuộc vào chiều rộng của vật thể và chiều dài của đường đi, cả phần đi qua vật thể và phần đi qua không khí.

![Đồ thị cường độ tia X tại đầu thu](/public/pi/tap6-so04/figures/fig05-do-thi-cuong-do.svg)

Đồ thị này cho thấy cường độ của các tia khi chúng va vào đầu thu. Các tia đi qua toàn bộ chiều rộng của vật thể có cường độ thấp nhất, như chúng ta có thể quan sát thấy ở phần giữa lõm xuống của đồ thị. Các tia sượt qua vật thể có cường độ cao nhất, vì trong số các tia không đi qua vật thể thì chúng đi quãng đường ngắn nhất. Điều này được thể hiện qua hai đỉnh nhọn của đồ thị. Càng về phía hai bên rìa, đồ thị càng đi xuống, phản ánh việc các tia tương ứng đi qua một quãng đường ngày càng dài hơn.

Tuy nhiên, bí mật trong phương pháp chụp cắt lớp vi tính trục là để biết nhiều hơn về bản chất của vật thể, chứ không chỉ là các kích thước của nó, bằng cách xem xét sự suy giảm của càng nhiều tia X càng tốt. Để làm điều này, chúng ta cần xét đến một số tia X ở các góc $$\theta$$ khác nhau và khoảng cách $$\rho$$ từ tâm của vật thể. Một tia X điển hình như vậy được minh họa dưới đây.

![Tham số rho và theta của tia X](/public/pi/tap6-so04/figures/fig06-tham-so-radon.svg)

Tia X này sẽ đi qua một loạt các điểm $$(x, y)$$ mà tại đó mật độ quang học là $$u(x, y)$$. Bằng cách sử dụng công thức của phương trình đường thẳng, các điểm này có tọa độ được cho bởi:

$$(x, y) = (\rho\cos\theta - s\sin\theta,\, \rho\sin\theta + s\cos\theta),$$

trong đó $$s$$ là khoảng cách từ điểm $$(x, y)$$ tới hình chiếu vuông góc của gốc tọa độ lên tia X. Trong trường hợp này, chúng ta có

$$I_{\text{kết thúc}} = I_{\text{bắt đầu}}e^{-R(\rho, \theta)},$$

trong đó

$$R(\rho, \theta) = \int u(\rho\cos\theta - s\sin\theta,\, \rho\sin\theta + s\cos\theta)\,ds.$$

Hàm số $$R(\rho, \theta)$$ được gọi là *biến đổi Radon* của hàm số $$u(x, y)$$. Giá trị của $$R$$ càng lớn thì tia X quang theo hướng đó bị hấp thụ càng nhiều. Phép biến đổi này nằm ở trung tâm của các chiếc máy chụp CAT và toàn bộ các bài toán trong phương pháp chụp cắt lớp. Nó được Johann Radon nghiên cứu lần đầu tiên vào năm 1917. (Radon cũng nổi tiếng với một số khám phá rất quan trọng liên quan đến chuyên ngành toán học được gọi là lý thuyết độ đo, là cơ sở của lý thuyết tích phân.) Bằng cách đo sự suy giảm của tia X từ nhiều góc nhất có thể, có thể đo hàm số này với độ chính xác cao. Sau đó, câu hỏi lớn của toán học trong phương pháp chụp cắt lớp là bài toán đảo ngược phép biến đổi Radon (hay phép biến đổi Radon nghịch đảo). Nói cách khác,

*Có thể xác định được hàm $$u(x, y)$$ nếu biết hàm $$R(\rho, \theta)$$ hay không?*

Tình cờ, đây chính là bài toán giao sữa mà chúng ta đã gặp trong phần trước. Câu trả lời ngắn gọn cho câu hỏi này là CÓ, miễn là chúng ta có thể thực hiện đủ nhiều các phép đo chính xác. Bạn đọc quan tâm (và dũng cảm!) có thể tìm thấy những giải thích đầy đủ về điều này, cùng với cách tính nhanh $$R(\rho, \theta)$$, trong phần cuối của bài viết. Tuy nhiên, trước hết chúng ta sẽ đưa ra một ví dụ để có động lực cho điều đó. Trong hai hình dưới đây, chúng ta thấy ở bên trái một hình vuông và bên phải là biến đổi Radon của nó, trong đó các giá trị lớn của $$R(\rho, \theta)$$ được hiển thị bằng các điểm tối hơn.

![Hình vuông và biến đổi Radon của nó](/public/pi/tap6-so04/figures/fig07-bien-doi-radon-hinh-vuong.svg)

Điểm quan trọng cần lưu ý trong hai hình này là bốn đường thẳng tạo nên các cạnh của hình vuông trở thành các điểm có cường độ cao (được đánh dấu bằng mũi tên) trong phép biến đổi Radon. Các điểm được đánh dấu bằng mũi tên cung cấp cả hướng của các đường thẳng và khoảng cách từ chúng đến tâm của hình vuông. Lý do mà các đường thẳng khiến $$R$$ có giá trị của lớn tại một số điểm nhất định là do tia X đi dọc đường thẳng bị hấp thụ mạnh mẽ, trong khi nếu nó sượt qua đường thẳng, cho dù chỉ một chút, thì hầu như không bị hấp thụ.

Về cơ bản, phép biến đổi Radon rất tốt trong việc tìm kiếm các đường thẳng trong một hình ảnh. Một phương pháp để xác định $$u(x, y)$$ là sử dụng *thuật toán chiếu lọc trở lại* mà cách thức hoạt động nôm na của nó là giả định rằng hình ảnh ban đầu được tạo thành từ các đường thẳng, và vẽ các đường thẳng tương ứng với các giá trị lớn của $$R$$. Phương pháp này nhanh nhưng cho kết quả không chính xác lắm. Tuy nhiên, ta có thể xác định $$u(x, y)$$ một cách chính xác và nhanh chóng, và các thuật toán để thực hiện việc này được cài đặt trong các thiết bị chụp cắt lớp. Sự phát triển ban đầu của các thiết bị như vậy sử dụng phép *biến đổi Fourier* để đảo ngược phép biến đổi Radon.

Nếu quan tâm đến những thứ toán học nghiêm túc hơn, bạn hãy tìm đọc phần cuối của bài viết này. Hầu hết các kiến thức toán ở đó là trình độ đại học, nhưng nó cũng chứa một số ý tưởng toán học đẹp đẽ.

Phương pháp chụp cắt lớp có nhiều ứng dụng khá khác với so với các ứng dụng của nó trong y học. Một ví dụ thú vị đến từ khảo cổ học, trong đó chụp cắt lớp đã được sử dụng để xác định nguyên nhân cái chết của Tutankhamen. Kết quả chụp CAT của xác ướp tiết lộ một vết sưng tấy ở đầu gối, cho thấy nguyên nhân của cái chết là do nhiễm trùng nặng. Nguyên nhân của việc này có lẽ là một chấn thương do ngã. Tuy nhiên, việc Tutankhamen có bị đẩy hay cú ngã chỉ là một tai nạn thì vẫn còn là một bí ẩn mà ngay cả một chiếc máy quét CAT cũng không thể giải đáp được.

Rộng hơn, chúng ta có thể áp dụng phương pháp chụp cắt lớp cho các vấn đề mà chúng ta có thông tin về giá trị trung bình của một hàm số dọc theo mỗi đường thẳng. Nó cũng có thể được sử dụng để tìm kiếm các đường thẳng trong một hình ảnh (chẳng hạn như viền của một vật thể). Bây giờ, chúng ta sẽ mô tả hai ví dụ về cách mà phương pháp chụp cắt lớp được sử dụng.

## Chụp cắt lớp, định vị GPS và cách hạ cánh máy bay an toàn

Bay quay quanh Trái đất là một số lượng lớn các vệ tinh GPS (viết tắt của Global Position System: hệ thống định vị toàn cầu) liên tục truyền tín hiệu vô tuyến xuống mặt đất. Nếu bạn có thể thu được các tín hiệu và tìm được độ lệch pha giữa các tín hiệu từ một số vệ tinh khác nhau thì bạn có thể xác định vị trí của mình với độ chính xác cao. Phương pháp định vị GPS được sử dụng rất rộng rãi trong hệ thống định vị máy bay, thiết bị SATNAV và bởi những người leo núi. Tuy nhiên, một trong những vấn đề với hệ thống này là sự không đồng nhất của tầng điện ly (phần bên trên của khí quyển Trái Đất) có thể ảnh hưởng đến các tín hiệu vô tuyến và thay đổi pha của chúng một đại lượng nhỏ. Sự thay đổi về pha này có thể dẫn đến sai lệch về vị trí mà hệ thống GPS đưa ra. Sai lệch này không lớn lắm và nhìn chung là chấp nhận được khi sử dụng trong việc chỉ đường. Tuy nhiên, khi hạ cánh một chiếc máy bay, việc biết độ cao của nó với độ chính xác rất cao là một vấn đề sống còn, những sai sót về định vị cho dù rất nhỏ cũng có thể gây ra hậu quả lớn. Ở đây, sự hiểu biết chính xác về trạng thái của tầng điện ly là cốt yếu.

Có nhiều lý do khác lý giải vì sao sự hiểu biết về tầng điện ly lại quan trọng. Trong số đó, lý do quan trọng nhất là vì tầng điện ly có ảnh hưởng rất đáng kể đến việc truyền sóng vô tuyến và thông tin liên lạc nói chung. Nói một cách đại khái, sóng vô tuyến có thể bị dội lại tầng điện ly, khiến cho tầm hoạt động của nguồn phát vô tuyến tăng lên đáng kể.

Đáng chú ý là ta có thể theo dõi trạng thái của tầng điện ly bằng phương pháp chụp cắt lớp. Trong vấn đề chụp ảnh y học, người ta chiếu tia X qua cơ thể người bệnh. Để chụp ảnh tầng điện ly, người ta sử dụng các tín hiệu phát từ các vệ tinh GPS. Chúng tạo thành một tập hợp các *“đường thẳng”* rất thuận tiện, xuyên qua tầng điện ly. Các đường truyền của chúng được thể hiện trong hình bên dưới.

![Các đường truyền tín hiệu GPS xuyên qua tầng điện ly](/public/pi/tap6-so04/figures/fig08-gps-tang-dien-ly.svg)

Pha của sóng vô tuyến bị ảnh hưởng bởi mật độ electron của khí quyển, dẫn đến sự thay đổi tổng thể của pha tỷ lệ thuận với tích phân của mật độ electron dọc theo đường đi của tia. Nếu có thể đo những thay đổi pha này thì chúng ta có thể tính được tích phân mật độ electron và biến đổi Radon của mật độ electron. Dường như chúng ta đang ở trong một tình huống giống hệt như với các hình ảnh y học và do đó có thể tính được mật độ electron tại bất kỳ điểm nào trong khí quyển. Chà, không hoàn toàn như thế. Có hai sự khác biệt lớn giữa tình huống này và tình huống CAT. Thứ nhất, các vệ tinh thường di chuyển so với Trái Đất. Thứ hai, có nhiều phần rộng lớn trên bề mặt Trái Đất mà ở đó chúng ta không thể thực hiện được bất kỳ phép đo nào. Chẳng hạn, các đại dương, nơi không có trạm thu tín hiệu vệ tinh, hay hai cực của Trái Đất, nơi không có vệ tinh bay bên trên. Vì vậy, chúng ta có ít thông tin hơn so với trường hợp của các máy chụp cắt lớp. Điều này có nghĩa là chúng ta thường gặp phải tình huống người giao sữa không thể phân biệt được hai cách sắp xếp các chai khác nhau, trong đó cả hai cách đều dẫn đến cùng một bộ kết quả đo đạc.

Để giải quyết vấn đề này trong trường hợp của tầng điện ly, chúng ta phải sử dụng thông tin tiên nghiệm về trạng thái của tầng điện ly, hay nói cách khác là một dự đoán hợp lý về lời giải trông như thế nào. Điều này sẽ cho phép chúng ta loại đi những lời giải trông không giống như dự đoán này và chọn lời giải sát nhất có thể. May mắn thay, hiểu biết vật lý của chúng ta về tầng điện ly là đủ nhiều để có dự đoán hợp lý khá gần với thực tế. Bằng cách này (cùng với một số cải tiến thông minh khác), chúng ta có thể sử dụng phương pháp chụp cắt lớp để xác định trạng thái của tầng điện ly.

## Dò mìn

Mìn sát thương cá nhân là một trong những khía cạnh tàn ác nhất của chiến tranh hiện đại. Chúng thường được kích hoạt bởi các dây vướng gần như vô hình gắn với ngòi nổ. Bất kỳ thuật toán nào dùng để phát hiện các dây vướng phải hoạt động nhanh và không bị nhầm lẫn bởi các lá cây và tán lá che khuất dây vướng.

Tìm dây vướng liên quan đến việc tìm các đường thẳng bị che khuất một phần trong hình ảnh. May mắn thay, có một phương pháp làm đúng điều đó: phép biến đổi Radon! Đối với bài toán tìm dây vướng, chúng ta không cần tìm nghịch đảo, thay vào đó chúng ta có thể áp dụng trực tiếp phép biến đổi Radon cho hình ảnh. Tất nhiên, những hình ảnh trong thực tế của dây vướng không đơn giản như thế và cần phải thực hiện thêm một số công việc để có thể phát hiện ra chúng. Để áp dụng phép biến đổi Radon, hình ảnh phải được xử lý trước để làm nét các đường. Sau khi áp dụng phép biến đổi cho hình ảnh đã được làm nét, tiếp theo cần phải áp dụng một ngưỡng nào đó đối với các giá trị nhận được để phân biệt các đường thẳng do dây vướng tạo ra (tương ứng với các giá trị lớn của $$R$$) với các đường thẳng gây nhầm lẫn do những cuống lá ngắn tạo ra (các giá trị $$R$$ tương ứng không lớn bằng).

Sau một loạt các tính toán hiệu chỉnh và ước lượng tích phân với nhiều hình ảnh khác nhau, có thể đưa ra một thuật toán để phát hiện nhanh chóng các dây vướng bằng cách trước tiên lọc hình ảnh, sau đó áp dụng phép biến đổi Radon, tiếp sau đó áp dụng một ngưỡng và cuối cùng áp dụng biến đổi Radon nghịch đảo.

Lưu ý rằng phương pháp này không chỉ phát hiện các dây vướng, mà chiều rộng của các sợi dây còn cho một dấu hiệu về độ tin cậy của phép tính.

Toán học thực sự cứu mạng sống!

## Phụ lục: Đảo ngược và tính toán biến đổi Radon bằng cách sử dụng biến đổi Fourier

Phần này phức tạp hơn nhiều về mặt toán học so với phần chính của bài viết. Hầu hết các nội dung toán ở đây là trình độ đại học.

Một trong những kỹ thuật toán học hữu ích nhất từng được phát minh được gọi là phép biến đổi Fourier. Để có một động lực để tìm hiểu nó, hãy tưởng tượng rằng bạn đang nghe một buổi hòa nhạc và bạn ghi lại cường độ của âm thanh $$u(t)$$ của dàn nhạc dưới dạng một hàm của thời gian $$t$$. Dàn nhạc bao gồm các nhạc cụ đều tạo ra âm thanh, mỗi âm thanh như vậy có một tần số $$\omega$$ và cường độ tương ứng $$U(\omega)$$. Âm thanh có tần số $$\omega$$ có biểu thức toán học $$e^{i\omega t}$$, trong đó $$i$$ là căn bậc hai của $$-1$$. Âm thanh mà chúng ta nghe được là sự kết hợp của tất cả các âm thanh này và nó có thể được diễn dưới dạng một tích phân như sau:

$$u(t) = \frac{1}{2\pi}\int_{-\infty}^{\infty} U(\omega)e^{i\omega t}\,d\omega.$$

Tích phân này, liên kết hai hàm $$U(\omega)$$ và $$u(t)$$, được gọi là *phép biến đổi Fourier nghịch đảo*, đặt theo tên nhà toán học người Pháp Joseph Fourier. Một điều đáng chú ý là có thể dễ dàng đảo ngược quá trình này. Nó được gọi là phép biến đổi Fourier và được cho bởi công thức

$$U(\omega) = \int_{-\infty}^{\infty} u(t)e^{-i\omega t}\,dt.$$

Biến đổi Fourier có vô số ứng dụng, từ viễn thông đến tinh thể học, từ nhận dạng giọng nói đến thiên văn học, từ radar đến điện thoại di động, và từ khí tượng học đến khảo cổ học. Nó thậm chí còn có các ứng dụng quan trọng trong mật mã. Toàn bộ ngành công nghiệp xử lý tín hiệu (thực sự là phần lớn của cuộc cách mạng kỹ thuật số) tồn tại nhờ vào phép biến đổi Fourier.

Một ứng dụng, rất quan trọng đối với chúng ta, là cách mà nó có thể được sử dụng để phân tích hình ảnh. Một bức ảnh điển hình được biểu diễn bằng các điểm ảnh, trong đó điểm ảnh tại điểm $$(x, y)$$ có cường độ là $$u(x, y)$$. Cũng giống như âm nhạc được đặc trưng bởi các sóng có tần số khác nhau, một bức ảnh có thể được đặc trưng bởi các mẫu lặp – “sóng” – theo hai hướng $$x$$ và $$y$$, với tần số lặp lại lần lượt là $$\alpha$$ và $$\beta$$. Biến đổi Fourier của một bức ảnh như vậy do đó được cho bởi tích phân kép

$$U(\alpha, \beta) = \iint e^{-i(\alpha x + \beta y)}u(x, y)\,dx\,dy.$$

Phép biến đổi này cũng có một nghịch đảo, cho bởi

$$u(x, y) = \frac{1}{4\pi^2} \iint e^{i(\alpha x + \beta y)}U(\alpha, \beta)\,d\alpha\,d\beta.$$

Cả biến đổi Fourier của một bức ảnh và nghịch đảo của nó đều có thể được tính toán nhanh chóng bằng *biến đổi Fourier nhanh* (FFT). Biến đổi Fourier của một bức ảnh có nhiều ứng dụng, bao gồm cả việc khử nhiễu khỏi ảnh và làm mờ ảnh. Tuy nhiên, điều quan trọng nhất đối với chúng ta là mối liên hệ giữa phép biến đổi Fourier và phép biến đổi Radon.

Để xác định mối liên hệ này, chúng ta cần cố định $$\theta$$ và tìm biến đổi Fourier $$r(\omega, \theta)$$ của biến đổi Radon. Điều này được cho bởi

$$r(\omega, \theta) = \int R(\rho, \theta)e^{-i\omega\rho}\,d\rho.$$

Trong ví dụ về phương pháp chụp cắt lớp của chúng ta, $$R(\rho, \theta)$$ đo độ suy giảm của tia tương ứng với khoảng cách $$\rho$$ và góc $$\theta$$. Khi cho $$\rho$$ thay đổi, chúng ta sẽ có một bức tranh về sự thay đổi của độ suy giảm. Phép biến đổi Fourier tách bức tranh này thành các “sóng” cấu thành ra nó: $$r(\omega, \theta)$$ đo lường sự đóng góp của tần số lặp lại $$\omega$$ vào bức ảnh. Sau đó, thế vào biểu thức của phép biến đổi Radon, chúng ta thu được

$$r(\omega, \theta) = \iint u(\rho\cos\theta - s\sin\theta,\, \rho\sin\theta + s\cos\theta) e^{-i\omega\rho}\,ds\,d\rho.$$

Công thức tuyệt vời này được gọi là *định lý lát cắt Fourier*. Nó cho chúng ta biết rằng biến đổi Radon của hàm $$u(x, y)$$ chính là biến đổi Fourier của nó, lấy giá tại một điểm cụ thể.

Có thể sử dụng công thức này bằng nhiều cách khác nhau. Thứ nhất, nó cung cấp cho chúng ta một cách tính toán nhanh chóng biến đổi Radon của hàm $$u$$. Tất nhiên, trong hình ảnh y học, phép biến đổi Radon được “tính toán” tự động bằng cách đo độ suy giảm của tia X xuyên qua cơ thể. Tuy nhiên, trong các ứng dụng khác, chẳng hạn như bài toán dò mìn sát thương cá nhân mô tả ở phần sau của bài viết chính, điều quan trọng là phải tính toán biến đổi Radon càng nhanh càng tốt. Chúng ta có thể làm điều này bằng cách kết hợp sử dụng FFT và định lý lát cắt Fourier như sau:

- Tính biến đổi Fourier $$U(\alpha, \beta)$$ của $$u(x, y)$$ bằng FFT;
- Đặt $$(\alpha, \beta) = (\omega\cos\theta, \omega\sin\theta)$$ và sử dụng FFT để tính biến đổi Fourier ngược của hàm $$r(\omega\cos\theta, \omega\sin\theta)$$ để tìm $$R(\rho, \theta)$$.

Ứng dụng quan trọng thứ hai là định lý lát cắt Fourier đem lại cho chúng ta một cách nghịch đảo biến đổi Radon, cho phép chúng ta tìm được hàm $$u(x, y)$$ khi biết $$R$$. Đặc biệt, thay công thức của phép biến đổi Fourier ngược vào định lý lát cắt Fourier và áp dụng một phép biến đổi biến, ta thu được

$$u(x, y) = \frac{1}{4\pi^2} \iint U(\alpha, \beta)e^{i(x\alpha + y\beta)}\,d\alpha\,d\beta = \frac{1}{4\pi^2} \iint r(\omega, \theta)e^{i(x\omega\cos\theta + y\omega\sin\theta)}\omega\,d\omega\,d\theta.$$

Kết hợp mọi thứ lại với nhau, chúng ta nhận được công thức nghịch đảo

$$u(x, y) = \frac{1}{4\pi^2} \iiint R(\rho, \theta)e^{i\omega(x\cos\theta + y\sin\theta - \rho)}\omega\,d\rho\,d\omega\,d\theta.$$

Đây rồi! Bây giờ, mỗi khi biết $$R$$, chúng ta có thể xác định được $$u$$.

Ồ, không hoàn toàn như thế. Giống như tất cả các bài toán nghịch đảo trong chụp cắt lớp và các ứng dụng khác, công thức chỉ hoạt động tốt nếu chúng ta biết $$R$$ một cách rất chính xác và không có quá nhiều nhiễu trong kết quả. Hơn nữa, có khá nhiều việc phải làm để tính tất cả các số hạng trong tích phân này và các sai số có thể gia tăng khá dễ dàng. Trong thực tế, công thức này có thể thiếu ổn định một chút và khó thực hiện chính xác. Tuy nhiên, nó là cơ sở cho tất cả các công thức khác được sử dụng để tìm $$u$$ từ $$R$$. Thật vậy, một cách diễn đạt công thức nghịch đảo là lưu ý rằng

$$x\cos\theta + y\sin\theta - \rho = 0$$

là phương trình của đường thẳng có góc $$\theta$$ (so với trục hoành) và khoảng cách $$\rho$$ từ gốc tọa độ, và công thức nghịch đảo kết hợp phần đóng góp của $$R$$ dọc theo mỗi đường thẳng này. Việc phát triển mối liên hệ này dẫn đến *phương pháp chiếu ngược lọc*, một thuật toán ổn định hơn, thường được sử dụng trong các thiết bị chụp cắt lớp thực tế.

[^*]: Nguồn: `https://plus.maths.org/content/saving-lives-mathematics-tomography`.
[^1]: Viện Toán học.
