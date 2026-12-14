---
layout: pi_article
issue_slug: "tap5-so06"
volume: 5
issue: "6"
year: 2021
slug: "nguyen-ly-dirichlet"
section: "Toán của Bi"
title: "Nguyên lý Dirichlet"
author: "Phạm Triều Dương"
pages: "21-26"
lang: vi
permalink: /pi/tap5-so06/nguyen-ly-dirichlet/
---

*¹ Đại học Sư phạm Hà Nội.*

Nguyên lý Dirichlet về những chiếc hộp và những quả bóng thường được phát biểu như sau:

*Nếu $$(n+1)$$ quả bóng được xếp vào $$n$$ chiếc hộp, thì ít nhất một chiếc hộp phải có nhiều hơn một quả bóng.*

Đây là một nguyên lý đơn giản trong tổ hợp được phát biểu lần đầu tiên và sử dụng bởi Dirichlet (1805 – 1859) trong số học. Tuy nó có vẻ đơn giản, nhưng có thể kể ra rất nhiều ứng dụng hoàn toàn bất ngờ của nguyên lý này. Thậm chí nhiều định lý sâu sắc có thể chứng minh bằng cách ứng dụng nguyên lý Dirichlet. F. P. Ramsey đã thực hiện khá nhiều mở rộng khái quát cho nguyên lý này, có hẳn cả một chủ đề về Các số Ramsey — đó là một trong những lĩnh vực quan trọng trong chuyên ngành Tổ hợp.

Chúng ta phải công nhận rằng hầu hết các bài toán liên quan tới sự tồn tại trong một tập hợp (hữu hạn hay vô hạn) đều sử dụng đến nguyên lý Dirichlet. Tuy nhiên, có thể thấy ngay, nguyên lý Dirichlet chỉ là một kết quả thuần túy về sự tồn tại. Nó không cho ta biết cách tìm chiếc hộp chứa nhiều hơn một quả bóng. Do đó câu hỏi đặt ra vẫn là cách chỉ ra cụ thể những chiếc hộp và những quả bóng.

Để giúp các bạn nhỏ trong độ tuổi $$9\text{--}10$$ tìm hiểu về phương pháp này, một vài buổi ngoại khóa bồi dưỡng Toán đã được tổ chức cùng với chủ điểm về Đếm cho các bạn nhỏ yêu toán ở Câu lạc bộ toán học Unicorn.

Trước tiên, để khởi động, giáo viên đưa ra một số bài toán dạng tình huống sau đây để giúp các em hình thành khái niệm của nguyên lý.

**1.** Các em học sinh xếp hàng mua nước giải khát có gas. Trên quầy hàng có $$6$$ loại soda. Mỗi em học sinh chỉ mua đúng một loại nước. Hỏi cần ít nhất bao nhiêu em học sinh xếp hàng để có ít nhất một loại nước soda được mua bởi ít nhất $$2$$ em học sinh?

**2.** Cũng câu hỏi như trên nếu trên quầy hàng có $$8$$ vị kem. Cần bao nhiêu em học sinh đứng xếp hàng để có ít nhất một vị kem được ít nhất $$3$$ em lựa chọn?

Để giúp tìm ra cách giải đối với bài 1, giáo viên giải thích với các em nhỏ rằng trong bài này người ta không yêu cầu tìm ra các thông tin sau:

- Chúng ta không đi tìm số học sinh ít nhất có thể xảy ra trên thực tế. Bởi các em thấy ngay số này là $$2$$: có thể hai học sinh đầu tiên trong hàng mua cùng một loại nước ngọt.
- Chúng ta cũng không chỉ ra được loại nước ngọt nào sẽ được mua ít nhất hai lần. Chúng ta cũng không yêu cầu rằng mỗi loại nước ngọt được mua cùng một số lần như nhau.

Sau khi các bạn nhỏ bắt đầu hiểu được yêu cầu của bài 1 (và thậm chí đã một vài bạn ra được đáp số đúng), giáo viên gợi ý: “Các em hãy tìm ra một tình huống xấu nhất (worst-case scenario) để xác định số lớn nhất các học sinh có thể xếp hàng mà không thỏa mãn yêu cầu đặt ra của bài toán”. Không khó khăn lắm, các bạn nhỏ đều trả lời đó là $$6$$ (học sinh). Và cả lớp tìm ra được ngay đáp số của bài 1 là $$7$$ (học sinh).

Sau khi giải được bài 1, các bạn nhỏ đã dễ dàng chuyển sang bài 2 khi biết cách tạo ra tình huống xấu nhất gồm $$8 \cdot 2 = 16$$ (học sinh) và tìm ngay được câu trả lời cho bài 2 là $$16 + 1 = 17$$.

Bây giờ giáo viên có thể phát biểu nguyên lý Dirichlet dạng tổng quát để các em ghi nhớ:

**Nguyên lý Dirichlet mở rộng:** *Nếu có $$n \cdot k + 1$$ quả bóng được xếp vào $$n$$ cái hộp thì ít nhất một cái hộp chứa ít nhất $$k + 1$$ quả bóng.*

Nhà toán học người Đức Peter Dirichlet đã phát biểu nguyên lý này vào năm 1834. Một tên gọi khác của nó là nguyên lý Chuồng chim bồ câu (Pigeonhole Principle), tuy nhiên từ *pigeonhole* có thể được sử dụng để chỉ các hộp mở ra được hình chữ nhật, ví dụ như các hòm thư hoặc ngăn kéo tủ. Cũng chính Dirichlet đã sử dụng tên gọi: nguyên lý về các hộp ngăn kéo để đặt tên cho nguyên lý.

Tiếp theo, lớp học chuyển sang các bài tập tương đối khó hơn một chút. Ở những bài toán sau đây, giáo viên giải thích cho các em rằng cần phải xác định một cách sáng tạo đâu là các hộp và đâu là các quả bóng.

**3.** Có $$500$$ cái hòm chứa táo, mỗi hòm chứa không quá $$a$$ quả táo, không có hòm nào là rỗng. Hãy tìm giá trị lớn nhất có thể của $$a$$ sao cho ta luôn tìm được ít nhất $$3$$ cái hòm với số lượng táo bằng nhau.

**4.** Một nhà hát tổ chức một đợt biểu diễn gồm $$7$$ suất diễn. Có tất cả $$5$$ diễn viên, mỗi diễn viên được phân vai trong $$3$$ suất diễn. Hãy chứng tỏ có ít nhất $$1$$ suất diễn có sự tham gia của ít nhất $$3$$ diễn viên khác nhau.

**5.** Một kỳ thi chọn đội tuyển HSG có các thí sinh đến từ $$39$$ trường phổ thông. Hỏi cần ít nhất bao nhiêu em học sinh tham dự để có ít nhất $$100$$ thí sinh đến từ cùng một trường phổ thông?

**6.** Có $$5$$ đôi găng tay màu trắng giống nhau, $$7$$ đôi găng màu đen giống nhau và $$4$$ đôi găng màu xám giống nhau để trong ngăn tủ. Hỏi một người phải lấy ra ít nhất bao nhiêu chiếc găng từ ngăn tủ mà không lựa chọn để có ít nhất một đôi găng cùng màu hợp trái phải?

**7.** Có $$5$$ số nguyên khác nhau được lựa chọn trong $$8$$ số của $$\{1, 2, 3, \dots, 8\}$$. Hãy chứng tỏ có ít nhất hai số có tổng bằng $$9$$.

Đặc biệt bất ngờ là các em nhỏ không bị lúng túng bởi ngữ cảnh nêu ra ở Bài 3. Mặc dù các vật như “cái hòm” và “quả táo” có thể bị lẫn với “chiếc hộp” và “quả bóng” trong phát biểu nguyên lý Dirichlet, tuy nhiên các em nhỏ nhanh chóng tìm ra ngay (thông qua xây dựng tình huống xấu nhất với $$a = 250$$, có đúng hai hòm chứa cùng một số $$k$$ táo, với $$k$$ từ $$1$$ đến $$250$$), và tìm được giá trị lớn nhất có thể của $$a$$ là $$249$$. Như vậy trong bài tập này, số “các hộp” lại là $$a$$, còn số “quả bóng” lại chính là $$500$$ ($$=$$ số các hòm trong đề bài).

Các bài từ 4 đến 6 đều được các em giải ra một cách nhanh chóng, trong đó bài số 6 có thể là một bài tập quen thuộc trong chương trình bồi dưỡng HSG. Riêng bài số 7, do được gợi ý là sử dụng Nguyên lý Dirichlet, các em đã biết cách xếp $$8$$ số tự nhiên dương đầu tiên vào $$4$$ “chiếc hộp”. Đó là các cặp $$(1, 8), (2, 7), (3, 6)$$ và $$(4, 5)$$, có tổng hai số ở mỗi cặp bằng $$9$$. Do có $$5$$ số được lựa chọn nên phải có hai số cùng nằm trong “một chiếc hộp”. Cách giải của bài tập này được tìm ra một cách tự nhiên, với sự giới thiệu về nguyên lý Dirichlet và những chiếc hộp.

Đến đây, có vẻ nhiều em trong lớp đã thốt lên: “Ôi dễ quá. Chúng em muốn có bài tập khó hơn cơ!” Chính vì vậy, giáo viên tiếp tục chuyển sang phần với những bài hóc búa hơn.

**8.** Có tất cả $$8$$ số nguyên dương đôi một khác nhau, mỗi số không vượt quá $$15$$. Hãy chứng tỏ có ít nhất $$3$$ cặp số khác nhau có cùng hiệu số là một số nguyên dương.

**9.** Có $$15$$ học sinh tham gia một kỳ thi. Điểm của mỗi em nhận được là một số tự nhiên. Biết rằng tổng số điểm của các em là $$100$$. Hãy chứng tỏ có ít nhất hai em học sinh nhận cùng một số điểm.

**10.** Có $$10$$ cái hộp dùng để đựng sticker, được đánh số từ $$1$$ đến $$10$$. Một chiếc hộp bất kỳ sẽ được cho là may mắn nếu trong hộp đó có số sticker không ít hơn số thứ tự của hộp. Hỏi cần ít nhất bao nhiêu sticker để luôn có ít nhất một hộp may mắn trong số $$10$$ hộp trên?

Mặc dù việc tìm ra đâu là “những quả bóng” và đâu là “những chiếc hộp” ở các bài tập này không phải hiển nhiên, nhưng các bạn nhỏ có thể tìm nhanh ra lời giải cũng bằng cách xây dựng tình huống xấu nhất. Dưới đây là cách cả lớp đã giải ra bài số 8.

Do các em đã học về công thức tổ hợp nên không khó khăn cả lớp tìm ra được số các cặp khác nhau là $$C(8, 2) = C_8^2 = 28$$ (cặp, tức là “quả bóng” theo ngôn ngữ của nguyên lý), và số các hiệu số có thể là $$14$$ (từ $$1$$ tới $$14$$). Nếu áp dụng trực tiếp nguyên lý Dirichlet, do $$28 : 14 = 2$$, ta chưa nhận ngay được kết quả. Tuy nhiên có một em nhỏ rất thông minh tìm thấy một ý sau đây. Chiếc hộp số $$14$$ (hiệu số $$= 14$$) chỉ có thể tương ứng với cặp duy nhất là $$(15, 1)$$, do đó chỉ có thể chứa $$1$$ “quả bóng”. Bạn đã lý luận tiếp “Nếu ta cất chiếc hộp này đi, thì ta còn lại $$13$$ chiếc hộp với $$27$$ quả bóng. Do đó theo nguyên lý Dirichlet phải có ít nhất một hộp có $$3$$ quả bóng (nghĩa là có $$3$$ cặp có cùng một hiệu số)”. Các bạn nhỏ thật thông minh để biết bổ sung lý luận trong loại trừ các trường hợp.

Sau bài số 8, bài số 9 trở nên dễ dàng hơn với các em nhỏ. Rất ngạc nhiên là các em chuyển ngay được sang cách xây dựng tình huống xấu nhất mà không phải áp dụng máy móc nguyên lý Dirichlet với những chiếc hộp gỗ. Các bạn giả sử $$15$$ điểm nhận được của $$15$$ học sinh là khác nhau. Trong tình huống xấu nhất, điểm của các học sinh sẽ là $$\{0, 1, 2, \dots, 14\}$$. Đến đây, cả lớp biết ngay cách cộng tổng $$15$$ số này $$= 14 \cdot 15 / 2 = 105$$, vượt quá tổng số điểm là $$100$$. Điều mâu thuẫn này chỉ ra điểm của $$15$$ học sinh không thể khác nhau đôi một.

Bài số 10 cũng được giải ra nhanh chóng với gợi ý về tìm tình huống xấu nhất. Trong trường hợp đó số các sticker sẽ là $$0 + 1 + 2 + \dots + 9 = 45$$. Vậy phải cần ít nhất $$46$$ chiếc sticker.

Sau đây là phần bài học với những ứng dụng của nguyên lý Dirichlet trong các bài toán về hình học, bàn cờ.

**11.** Có một tam giác và một đường thẳng cắt tam giác đó, tuy nhiên không đi qua đỉnh nào của tam giác. Em hãy chứng tỏ đường thẳng này có giao với đúng hai cạnh của tam giác (tại các điểm trong của các cạnh đó).

**12.** Các ô vuông của một bàn cờ $$3 \times 7$$ được tô bởi một trong $$2$$ màu trắng và đen một cách tùy ý. Hãy chứng tỏ luôn có một hình chữ nhật với các cạnh song song với cạnh của bàn cờ và với các góc là các ô vuông được tô bởi cùng một màu. Hãy chỉ ra cách tô bàn cờ $$3 \times 6$$ bởi $$2$$ màu mà không có hình chữ nhật nào như trên yêu cầu.

**13.** Mỗi một ô vuông của một bàn cờ $$10 \times 10$$ được đánh số bởi một số nguyên sao cho $$2$$ ô cạnh nhau được đánh số bởi $$2$$ số chênh lệch nhau không quá $$5$$ đơn vị. Hãy chứng tỏ có ít nhất $$2$$ ô vuông của bàn cờ được đánh số bởi hai số nguyên bằng nhau. (Hai ô vuông gọi là cạnh nhau nếu chúng có chung một cạnh.)

**14.** Một hình lục giác lồi có diện tích bằng $$1\text{ m}^2$$. Hãy chứng tỏ luôn có một đường chéo của lục giác đó cắt ra một tam giác có diện tích không quá $$1/6\text{ m}^2$$.

**15.** Trên một lưới ca-rô bất kỳ chọn tùy ý ra $$5$$ điểm là các đỉnh của lưới. Hãy chứng tỏ có ít nhất hai trong số $$5$$ điểm trên mà đoạn thẳng nối chúng đi qua một điểm thứ ba cũng là đỉnh của lưới ca-rô.

Trong khuôn khổ của bài viết này, chúng tôi tập trung vào cách các em nhỏ đã tìm ra lời giải của $$2$$ bài đầu tiên (bài số 11 và số 12).

Khi đọc đề bài số 11, không ít các em nhỏ thốt lên, “Ơ, hiển nhiên là thế. Đường thẳng đi qua thì phải cắt $$2$$ cạnh, muốn cắt $$3$$ cạnh thì phải uốn cong cạnh này à?”. Sau khi được yêu cầu trình bày lập luận một cách rõ ràng hơn, một bạn nhỏ trong Câu lạc bộ toán học Unicorn đã tìm ra ý tưởng sau: “Theo con, một đường thẳng thì phải chia tờ giấy ra hai nửa, như là một con sông có bên này và bên kia. Con muốn đi từ đỉnh này sang đỉnh bên kia thì phải cắt đường thẳng. Bây giờ có một tam giác thì làm sao mà cả $$3$$ đỉnh xếp ra sao để con sông đi qua được ạ!”. Bạn nhỏ đã có một ý tưởng rất rõ ràng về tính chất của đường thẳng trên mặt phẳng. Tuy chưa lập luận được một cách chặt chẽ, bạn đã tìm được phương hướng để giải bài toán cho cả lớp. Sau khi được giáo viên hướng dẫn cách dùng nguyên lý Dirichlet với $$3$$ đỉnh của tam giác và hai nửa mặt phẳng (có thể diễn tả là hai bên của dòng sông), các em nhỏ đã hiểu được vì sao chỉ có đúng $$2$$ cạnh tam giác có giao với đường thẳng đã cho.

Bài số 12 là một bài tập về nhà. Trong vòng một tuần, các bạn có thời gian suy nghĩ, và tìm tòi lời giải hay nhất. Bài này gồm hai phần, chứng minh với bàn cờ $$3 \times 7$$ và vẽ ra một cách tô màu phản ví dụ với bàn cờ $$3 \times 6$$. Trong buổi gặp gỡ tiếp theo, các bạn nhỏ đều nóng lòng muốn được chữa bài tập này. Trước tiên giáo viên đưa ra một lời giải như sau:

- Xét một cột $$3 \times 1$$ bất kỳ của bàn cờ $$3 \times 7$$. Do có $$3$$ ô, nên phải có ít nhất $$2$$ ô được tô bởi cùng một màu (theo nguyên lý Dirichlet). Ta gọi cột đó là $$T$$ nếu có ít nhất $$2$$ ô trắng, hoặc $$D$$ nếu có ít nhất $$2$$ ô đen. Như vậy $$7$$ cột được đánh nhãn bởi $$2$$ nhãn $$T$$ và $$D$$. Ta lại áp dụng nguyên lý Dirichlet suy ra phải có ít nhất $$4$$ cột có cùng $$1$$ nhãn. Ví dụ, gọi đó là $$4$$ cột có nhãn $$T$$. Tuy nhiên trên một cột bất kỳ kích thước $$3 \times 1$$ chỉ có $$3$$ cách đặt $$2$$ ô có màu trắng (ô còn lại có thể có màu tùy ý) là $$(T, x, T), (T, T, x), (x, T, T)$$ ($$x$$ có màu tùy ý), vì thế lại theo nguyên lý Dirichlet phải có hai cột có cách xếp $$2$$ ô màu Trắng là như nhau. Hình chữ nhật có $$4$$ đỉnh là các ô Trắng này là hình cần tìm.

Tuy nhiên một bạn nhỏ đã đưa ra một lời giải còn hay hơn cách của giáo viên.

- Con cũng xét $$7$$ cột kích thước $$3 \times 1$$. Có tất cả $$2^3 = 8$$ cách tô các ô của cột bằng $$2$$ màu. Vì thế chưa áp dụng được nguyên lý Dirichlet. Bây giờ xét **trường hợp 1**: giả sử có một cột là $$(T, T, T)$$.
  - Nếu một trong $$6$$ cột còn lại có một cột được tô bởi $$2$$ ô trắng thì xong.
  - Như vậy còn trường hợp $$6$$ cột còn lại, mỗi cột có tối đa $$1$$ ô trắng. Chỉ có $$4$$ kiểu tô các cột theo kiểu đó là $$(D, D, D), (D, T, D), (D, D, T), (T, D, D)$$. Như vậy theo nguyên lý Dirichlet, có $$2$$ cột tô giống nhau và khi đặt hai cột đó với nhau, ta có hình chữ nhật có $$4$$ đỉnh tô đen như bài toán yêu cầu.

Xét tương tự với **trường hợp 2**: nếu có một cột là $$(D, D, D)$$. Con chỉ đảo lại ký hiệu ở trường hợp 1.

Như vậy chỉ còn **trường hợp 3**: không có các cột tô cùng một màu là $$(T, T, T), (D, D, D)$$. Nhưng như thế chỉ có $$8 - 2 = 6$$ cách tô $$7$$ cột bởi $$2$$ màu. Và thế là xong (theo nguyên lý Dirichlet, phải có $$2$$ cột tô giống nhau)!

Cách giải thứ hai này tuy dài hơn một chút nhưng rất tự nhiên và thú vị. Thậm chí cách chia trường hợp của bạn tỏ ra khá gần gũi với phương pháp suy nghĩ hiện đại hơn.

Đến phần xây dựng phản ví dụ với bàn cờ $$3 \times 6$$, một bạn đã nhanh chóng tìm ra một hình vẽ không có hình chữ nhật nào thỏa mãn tính chất đã cho. Khi được giáo viên hỏi vì sao tìm được nhanh vậy, bạn nhỏ trả lời “thì con theo lời giải đầu tiên, tô màu $$3$$ cột trước và sau đó đảo lại màu cho $$3$$ cột tiếp theo”. Rất thú vị vì bạn đã phát hiện ra $$6$$ cột là tình huống xấu nhất xuất hiện trong lập luận của cách giải thứ nhất. Đồng thời bạn cũng đã biết dùng khái niệm “đảo” màu theo lập luận của cách giải thứ 2.

Các bài tiếp theo được thảo luận trong lớp học là những bài quen thuộc thường xuất hiện trong áp dụng của nguyên lý Dirichlet. Các bạn nhỏ thử sức cùng giải chúng cùng các bạn trong Câu lạc bộ toán học Unicorn nhé.

**16.** Có $$51$$ con côn trùng nhỏ nằm trong một hình vuông có cạnh $$1\text{ m}$$. Hãy chứng tỏ có ít nhất $$3$$ con côn trùng được nằm trọn trong một hình tròn có bán kính $$1/7\text{ m}$$.

**17.** Có $$7$$ mũi tên được phi vào một tấm bảng đích có dạng hình tròn với bán kính là $$10\text{ cm}$$. Hãy chứng tỏ luôn có $$2$$ mũi tên với khoảng cách không quá $$10\text{ cm}$$. Giải bài toán này trong trường hợp có $$6$$ mũi tên.

**18.** Có $$9$$ tấm thảm hình dạng bất kỳ, diện tích của mỗi tấm thảm bằng $$1\text{ m}^2$$, trải trên một sàn nhà có diện tích là $$5\text{ m}^2$$. Các tấm không được cuộn hoặc gấp lại. Hãy chỉ ra có ít nhất hai tấm thảm có diện tích của phần phủ trùng lên nhau ít hơn hoặc bằng $$1/9\text{ m}^2$$.

**Lời kết:** Khi đưa ra nguyên lý mang tên mình, Dirichlet cũng chưa biết được các ứng dụng rộng khắp của nó trong các chứng minh toán học. Việc giới thiệu nguyên lý Dirichlet đối với các em học sinh tiểu học ham muốn học toán không chỉ là để giới thiệu một công thức tính toán, hay một công cụ vạn năng để giải các bài tập về tồn tại. Các em có thể mở rộng được một phương hướng suy nghĩ về cách xây dựng các tình huống “xấu nhất” để các điều kiện đặt ra chưa được thỏa mãn, loại trừ những trường hợp không mong muốn trong quá trình lập luận. Đồng thời, những khái niệm mới về toán có thể được hình thành một cách tự nhiên, như đối với bài toán về đường thẳng cắt $$2$$ cạnh tam giác. Đó cũng chính là những mục đích về tư duy nên được hướng tới trong những buổi giới thiệu về toán với các bạn nhỏ yêu thích vẻ đẹp kỳ diệu của toán học.
