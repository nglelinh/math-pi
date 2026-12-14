---
layout: pi_article
issue_slug: "tap5-so12"
volume: 5
issue: "12"
year: 2021
slug: "toan-cua-bi"
section: "Toán của Bi"
title: "Giới thiệu tam giác Pascal cho các bạn nhỏ (Phần II), Năm sinh viên và một cuốn sách quý, Các bài toán cho học sinh nhỏ tuổi & Lời giải số 9/2021"
author: "Phan Thanh Hồng – Nguyễn Thị Nhung, Gia Dương"
pages: "14–24"
lang: vi
permalink: /pi/tap5-so12/toan-cua-bi/
---

## Giới thiệu tam giác Pascal cho các bạn nhỏ (Phần II)

*Phan Thanh Hồng – Nguyễn Thị Nhung (Đại học Thăng Long)*

Trong Phần I của bài viết (xem Pi số 1/2021), các em đã tìm hiểu về tam giác Pascal và một số tính chất thú vị của nó. Chúng ta cùng tiếp tục khám phá thêm về tam giác này trong Phần II này nhé!

### Số Fibonacci trong tam giác Pascal

Các em đã làm quen với dãy số Fibonacci:

$$1, 1, 2, 3, 5, 8, 13, 21, \dots$$

Dãy Fibonacci bắt đầu bởi hai số $$1$$ và các số tiếp theo được tính theo quy tắc: mỗi số bằng tổng hai số đứng ngay trước nó. Trước tiên ta hãy “xô” tam giác Pascal thành một tam giác vuông mới bằng cách viết các số trên đường chéo xuất phát từ những số $$1$$ ở rìa phải của tam giác Pascal thành các cột dọc và thấp dần tính từ trái sang phải.

**Bài toán 1:** Quan sát các số trên các đường chéo (căn chỉnh thành các dòng ngang) của tam giác Pascal sau khi “xô” lại:

- Dòng 1: $$1$$
- Dòng 2: $$1$$
- Dòng 3: $$1, 1$$
- Dòng 4: $$1, 2$$
- Dòng 5: $$1, 3, 1$$
- Dòng 6: $$1, 4, 3$$
- Dòng 7: $$1, 5, 6, 1$$
- Dòng 8: $$1, 6, 10, 4$$

a) Em hãy tính tổng các số trên từng dòng (lần lượt từ trên xuống dưới).  
b) Em có nhận xét gì về quy luật của dãy nhận được từ các tổng trong câu a)? Em có thể giải thích quy luật đó không?

**Lời giải:**

a) Tổng các số trên các dòng tính từ trên xuống lần lượt là:

$$1, 1, 2, 3, 5, 8, 13, 21, \dots$$

b) Dãy số nhận được ở câu a) chính là dãy số Fibonacci!

Trong tam giác vuông mới (đã căn chỉnh lại từ tam giác Pascal), mỗi số không nằm ở rìa tam giác là tổng của số ở ngay phía trên và số ở phía trên ngay bên trái nó (theo quy luật tam giác Pascal). Thêm các số $$0$$ ở hai bên, ta thấy mỗi số nằm trên một dòng đều là tổng của hai số ở hai dòng ngay phía trên nó. Do đó, tổng các số ở mỗi dòng bằng tổng các số ở hai dòng đứng liền trước. Vậy tổng các số trên mỗi đường chéo lập thành dãy số Fibonacci.

### Tam giác Sierpinski

Bây giờ, chúng ta cùng tô màu vàng cho những số lẻ trong tam giác Pascal. Sau khi tô màu vàng cho những số lẻ ta sẽ nhận được một hình có cấu trúc rất đẹp mang tên **tam giác Sierpinski**. Nó chứa bên trong rất nhiều tam giác đều có cạnh màu vàng với kích thước khác nhau và có cấu trúc *“fractal”* (tự đồng dạng): mỗi tam giác có cạnh màu vàng được tạo ra bởi $$3$$ tam giác bằng nhau có một tam giác trắng ở giữa, mỗi tam giác nhỏ đó lại được tạo bởi $$3$$ tam giác nhỏ hơn cũng bằng nhau và có ô trắng ở giữa, v.v.

![Tam giác Pascal 16 hàng — Các số lẻ (vàng) tạo nên tam giác Sierpinski](/public/pi/tap5-so12/figures/hinh-02-tam-giac-pascal-sierpinski.svg)

**Bài toán 2:**

a) Đếm tổng số các số, số các số chẵn và số các số lẻ ở $$16$$ hàng đầu tiên trong tam giác Pascal.  
b) Cùng câu hỏi trên, nhưng bây giờ cho $$32$$ hàng đầu tiên.  
c) Cùng câu hỏi trên, nhưng cho $$64$$ hàng đầu tiên của tam giác Pascal.

**Lời giải:**

Hàng $$1$$ có $$1$$ số, hàng $$2$$ có $$2$$ số, hàng $$3$$ có $$3$$ số, ..., hàng $$n$$ có $$n$$ số. Vậy tổng số mảnh ghép (các số) ở $$16$$, $$32$$ và $$64$$ hàng đầu tiên lần lượt là:

$$\frac{16 \times 17}{2} = 136, \qquad \frac{32 \times 33}{2} = 528, \qquad \frac{64 \times 65}{2} = 2080.$$

Ta nhận thấy tam giác cạnh vàng kích thước $$2$$ có $$3$$ số lẻ. Tam giác kích thước $$4$$ chứa $$3$$ tam giác kích thước $$2$$ nên có $$3 \times 3 = 9$$ số lẻ. Tương tự, tam giác kích thước $$8$$ có $$3^3 = 27$$ số lẻ; kích thước $$16$$ có $$3^4 = 81$$ số lẻ; kích thước $$32$$ có $$3^5 = 243$$ số lẻ; kích thước $$64$$ có $$3^6 = 729$$ số lẻ. Số các số chẵn bằng tổng số các số trừ đi số các số lẻ:

| Số dòng đầu | Tổng số các số | Số các số lẻ | Số các số chẵn | Tỉ lệ số lẻ |
| :---: | :---: | :---: | :---: | :---: |
| $$1$$ | $$1$$ | $$1$$ | $$0$$ | $$100{,}0\%$$ |
| $$2$$ | $$3$$ | $$3$$ | $$0$$ | $$100{,}0\%$$ |
| $$4$$ | $$10$$ | $$9$$ | $$1$$ | $$90{,}0\%$$ |
| $$8$$ | $$36$$ | $$27$$ | $$9$$ | $$75{,}0\%$$ |
| $$16$$ | $$136$$ | $$81$$ | $$55$$ | $$59{,}56\%$$ |
| $$32$$ | $$528$$ | $$243$$ | $$285$$ | $$46{,}02\%$$ |
| $$64$$ | $$2080$$ | $$729$$ | $$1351$$ | $$35{,}05\%$$ |

**Bài toán 3:** Em hãy tính tỉ lệ phần trăm số các số lẻ và số các số chẵn trong các tam giác ở bảng trên. Em có nhận xét gì về tỉ lệ này khi kích thước của tam giác tăng lên?

**Lời giải:** Khi kích thước tam giác tăng lên, tỉ lệ số các số lẻ trên tổng số các số ngày càng nhỏ; ngược lại, tỉ lệ số chẵn ngày càng lớn. Ở các tam giác cỡ nhỏ ta có nhiều số lẻ hơn số chẵn, còn ở những tam giác cỡ lớn số lượng các số chẵn nhiều hơn hẳn so với số lẻ.

**Bài toán 4:** Theo quy luật chia đôi mỗi cạnh tam giác vàng rồi nối lại để bỏ đi tam giác trắng ở giữa (tam giác số $$1$$ có $$1$$ tam giác vàng, $$0$$ tam giác trắng; tam giác số $$2$$ có $$3$$ tam giác vàng, $$1$$ tam giác trắng...), em hãy đếm xem có bao nhiêu tam giác màu vàng và bao nhiêu tam giác màu trắng trong tam giác số $$6$$.

**Lời giải:** Ở mỗi bước, mỗi tam giác vàng được thay bằng $$3$$ tam giác vàng nhỏ hơn và sinh thêm $$1$$ tam giác trắng, còn các tam giác trắng cũ giữ nguyên. Do đó số tam giác vàng nhân lên $$3$$ lần qua mỗi bước, còn số tam giác trắng mới bằng tổng số tam giác trắng và số tam giác vàng ở bước trước:

| Tam giác số | Số tam giác màu vàng | Số tam giác màu trắng |
| :---: | :---: | :---: |
| $$1$$ | $$1$$ | $$0$$ |
| $$2$$ | $$3$$ | $$0 + 1 = 1$$ |
| $$3$$ | $$9$$ | $$1 + 3 = 4$$ |
| $$4$$ | $$27$$ | $$4 + 9 = 13$$ |
| $$5$$ | $$81$$ | $$13 + 27 = 40$$ |
| $$6$$ | $$243$$ | $$40 + 81 = 121$$ |

**Bài toán 5:** Vẽ $$8$$ hàng đầu của tam giác Sierpinski bằng cách tô màu vào các chấm tròn (chấm đen biểu diễn số lẻ, chấm trắng biểu diễn số chẵn).

**Lời giải:** Do tổng hai số chẵn là số chẵn, tổng một số chẵn với một số lẻ là số lẻ, tổng hai số lẻ là số chẵn, ta viết lại quy tắc tam giác Pascal dưới dạng:

- Trắng $$+$$ Trắng $$=$$ Trắng;
- Đen $$+$$ Trắng $$=$$ Đen;
- Đen $$+$$ Đen $$=$$ Trắng.

Áp dụng quy tắc này từ đỉnh là $$1$$ chấm đen, ta dễ dàng tô được $$8$$ hàng đầu tiên của tam giác Sierpinski.

**Bài toán 6:** Hãy giải thích tại sao trong tam giác Sierpinski, mỗi tam giác cạnh đen sẽ có hai tam giác ở phía dưới, đặt trên hai cạnh bên và bằng với nó.

**Lời giải:** Với tam giác đen cỡ $$4$$ (gồm $$4$$ hàng đầu), ở hàng thứ $$5$$ xuất hiện hai chấm đen ở hai đầu bị ngăn cách bởi $$3$$ chấm trắng. Mỗi chấm đen này đóng vai trò như chấm đen đỉnh đầu tiên, nên khi vẽ thêm $$3$$ hàng tiếp theo ta được $$2$$ tam giác đen cỡ $$4$$ đặt sát nhau dưới đáy, hợp cùng tam giác cỡ $$4$$ phía trên tạo thành tam giác đen cỡ $$8$$. Sang hàng $$9$$, hai chấm đen ở hai đầu bị ngăn cách bởi $$7$$ chấm trắng lại tiếp tục khởi tạo hai tam giác đen cỡ $$8$$ mới cho đến hàng $$16$$... Quá trình này lặp lại vô hạn theo quy nạp với mọi cỡ $$2^k$$.

*Tài liệu tham khảo:* A. Givental, M. Nemirovskaya, I. Zakharevich, *Math Circle by the Bay: Topics for Grades 1–5*, American Mathematical Society, 2019.

---

## Năm sinh viên và một cuốn sách quý

*Gia Dương*

Thanh tra Lê Kính gọi gấp cho thám tử Xuân Phong về một vụ điều tra: một sinh viên trong trường nội trú đã làm hư hỏng một cuốn sách cổ rất quý trong thư viện. Sinh viên vi phạm sống trong khu ký túc xá, tại một trong các phòng đánh số từ $$43$$ tới $$47$$ (từ trái sang phải). Năm sinh viên sống trong các phòng đó là Bình, Công, Dân, Khánh và Sinh; các môn học của họ là Lịch sử, Sinh vật, Kinh tế, Ngôn ngữ và Luật; họ khai sinh của năm sinh viên là Vũ, Phan, Trần, Tô và Lê.

Các thông tin thu thập được gồm:

1. Sinh viên họ Vũ sống trong phòng phía tay trái phòng của sinh viên học Kinh tế.
2. Bình và sinh viên họ Trần sống ở các phòng được đánh số chẵn.
3. Sinh viên ở phòng số $$45$$ học Luật.
4. Sinh viên họ Trần và sinh viên họ Tô là bạn thân, tuy nhiên họ lại không quen biết Khánh nhiều.
5. Khánh ở giữa hai phòng của sinh viên học Sinh vật và Công – sinh viên ngành Kinh tế.
6. Dân ở phòng số $$47$$, ngay sát cạnh phòng của sinh viên họ Lê người học môn Sinh vật.
7. Sinh viên họ Tô học ngành Ngôn ngữ và ở cách hai phòng về phía tay phải phòng của sinh viên vi phạm.

Em hãy giúp thám tử Xuân Phong ghép họ, tên, ngành học và số phòng của cả $$5$$ sinh viên, từ đó xác định sinh viên vi phạm kỷ luật.

### Lời giải

Từ các thông tin (6), (5), (3), (1) ta điền nhanh được: phòng 47 là Dân; phòng 46 là sinh viên họ Lê học Sinh vật; phòng 45 là Khánh học Luật; phòng 44 là Công học Kinh tế; phòng 43 là sinh viên họ Vũ.

Theo thông tin (2), Bình và sinh viên họ Trần sống tại các phòng chẵn (44 và 46). Vì ở phòng 46 có sinh viên họ Lê nên Bình ở phòng 46 (Lê Bình) và sinh viên họ Trần ở phòng 44 (Trần Công).

Theo thông tin (4), Khánh không mang họ Trần hay họ Tô, nên họ của Khánh là Phan (Phan Khánh). Từ đó Dân mang họ Tô (Tô Dân) và sinh viên họ Vũ ở phòng 43 tên là Sinh (Vũ Sinh).

Cuối cùng theo (7), Tô Dân học ngành Ngôn ngữ nên Vũ Sinh học ngành Lịch sử; đồng thời vì Tô Dân ở phòng 47 (cách phòng 45 đúng $$2$$ phòng về phía tay phải), sinh viên vi phạm chính là **Phan Khánh** (phòng 45).

| Số phòng | Họ | Tên | Ngành học |
| :---: | :---: | :---: | :---: |
| 43 | Vũ | Sinh | Lịch sử |
| 44 | Trần | Công | Kinh tế |
| 45 | Phan | Khánh | Luật |
| 46 | Lê | Bình | Sinh vật |
| 47 | Tô | Dân | Ngôn ngữ |

---

## Các bài toán cho học sinh nhỏ tuổi

1. Sắp đến thời gian các chú tí hon phải trở về thành phố Hoa, thi sĩ Hoa Giấy và thi sĩ Hoa Lan đều làm những bài thơ tặng các bạn của mình. Sáng sớm hôm sau, hai thi sĩ cùng xuất phát cùng một thời điểm để đến nhà nhau. Vì mải ngâm thơ dọc đường nên hai bạn không nhìn thấy nhau tại lúc gặp nhau giữa đường. Sau thời điểm gặp, Hoa Lan đến nhà Hoa Giấy sau đó $$4$$ phút, còn Hoa Giấy đến nhà Hoa Lan sau đó $$1$$ phút. Các bạn hãy tính xem mỗi thi sĩ đã đi đến nhà nhau mất bao nhiêu phút nhé.

2. Để làm kỷ niệm, Mắt Xanh và một số cô tí hon trong thành phố Xanh đã may túi tặng các chú tí hon. Mỗi cô trong nhóm đã may được một số lượng túi như nhau và cùng nhau mang túi đến tập hợp ở nhà Bạch Tuyết. Trên đường đi, các cô gặp một nhóm các chú tí hon và thật trùng hợp số chú tí hon trong nhóm đúng bằng số các cô tí hon; mỗi cô đã tặng mỗi chú tí hon một chiếc túi mà mình may được. Sau khi tặng túi, mỗi cô tí hon vẫn còn hơn $$1$$ chiếc và tập hợp tất cả lại được $$33$$ chiếc mang đến nhà Bạch Tuyết. Các bạn có tính được mỗi cô tí hon đã may bao nhiêu chiếc túi không?

3. Cuối buổi vũ hội, các cô chú tí hon xếp thành một vòng tròn để nghe Hoa Giấy và Hoa Lan đọc thơ. Mít Đặc và Tròn Xoay cùng đi theo một chiều để đếm số người trong vòng tròn nhưng bắt đầu từ những người khác nhau: người thứ $$20$$ theo cách đếm của Mít Đặc lại là người thứ $$7$$ theo cách đếm của Tròn Xoay, còn người thứ $$7$$ theo cách đếm của Mít Đặc lại là người thứ $$94$$ theo cách của Tròn Xoay. Hỏi vòng tròn này có bao nhiêu cô chú tí hon?

4. Trong thư gửi cho Mắt Xanh, Mít Đặc viết: “Chúng tớ đang làm khinh khí cầu rồi. Biết Tuốt đã dự tính một số ngày. Nếu mỗi người bọn tớ làm $$6$$ ngày công thì sẽ thừa ra $$20$$ ngày, còn nếu mỗi người chỉ làm $$4$$ ngày công thì vừa đủ so với dự tính. Cậu thử tính xem Biết Tuốt dự kiến bao nhiêu ngày”. Các bạn hãy tính cùng Mắt Xanh nhé.

---

## Lời giải số 9/2021

*(Bài toán tô màu bảng vuông $$4 \times 4$$ gồm các ô đánh số từ $$1$$ đến $$16$$ bằng $$5$$ màu sao cho hai ô cùng màu không nằm trên cùng một hàng ngang, cột dọc hay đường chéo).*

Đầu tiên, Mít Đặc tô màu xanh trước. Do yêu cầu các ô cùng màu không nằm cùng hàng ngang, dọc hay chéo nên mỗi ô màu xanh sẽ nằm trên một hàng khác nhau. Nhận thấy màu xanh ở hàng $$1$$ không thể tô ở các ô góc: thật vậy, nếu màu xanh đầu được tô ở ô góc số $$1$$ thì ở hàng $$2$$ ô màu xanh chỉ có thể tô ở ô $$7$$ hoặc ô $$8$$:

- Nếu hàng $$2$$ tô ô $$7$$ thì hàng $$3$$ không còn ô nào thỏa mãn (Hình 1).
- Nếu hàng $$2$$ tô ô $$8$$ thì hàng $$3$$ phải tô ô $$10$$, nhưng khi đó hàng $$4$$ không còn ô nào thỏa mãn (Hình 2).

Do đó, trên hàng đầu tiên, màu xanh chỉ có thể tô ở ô số $$2$$ hoặc ô số $$3$$. Xét trường hợp ô số $$2$$ (trường hợp ô số $$3$$ thực hiện tương tự): khi hàng $$1$$ tô ô $$2$$ thì hàng $$2$$ phải là ô $$8$$, hàng $$3$$ là ô $$9$$ và hàng $$4$$ là ô $$15$$ (Hình 3).

Tiếp đến, Mít Đặc tô $$4$$ màu còn lại. Do mỗi màu không thể cùng nằm trên một đường chéo nên mỗi ô vuông ở mỗi góc tương ứng với một màu khác nhau: chẳng hạn góc trên trái (ô $$1$$) tô đỏ, góc trên phải (ô $$4$$) tô vàng, góc dưới trái (ô $$13$$) tô tím, góc dưới phải (ô $$16$$) tô nâu (Hình 4).

Tiếp theo xét màu đỏ: vị trí của $$3$$ ô màu đỏ có thể là $$\{1, 7, 14\}$$ hoặc $$\{1, 12, 14\}$$. Nếu màu đỏ tô ở các ô $$1, 12, 14$$ (Hình 6) thì màu tím không có cách nào tô đủ $$3$$ ô thỏa mãn. Do đó màu đỏ được tô ở các ô $$1, 7, 14$$ (Hình 5).

Từ đó, màu vàng tô ở các ô $$4, 5, 11$$, màu tím tô ở các ô $$6, 12, 13$$, và các ô còn lại dành cho màu nâu là $$3, 10, 16$$ (Hình 7).

Như vậy, cách tô màu hoàn chỉnh gồm:
- **Xanh:** $$2, 8, 9, 15$$;
- **Đỏ:** $$1, 7, 14$$;
- **Vàng:** $$4, 5, 11$$;
- **Tím:** $$6, 12, 13$$;
- **Nâu:** $$3, 10, 16$$.
