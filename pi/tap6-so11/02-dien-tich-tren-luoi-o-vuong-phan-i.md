---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "dien-tich-tren-luoi-o-vuong-phan-i"
section: "Toán của Bi"
title: "Diện tích trên lưới ô vuông (Phần I)"
author: "Ngô Văn Minh, Phan Ngọc Minh và Nguyễn Thị Nhung"
pages: "10–14"
lang: vi
permalink: /pi/tap6-so11/dien-tich-tren-luoi-o-vuong-phan-i/
---

*Ngô Văn Minh, Phan Ngọc Minh và Nguyễn Thị Nhung*

Tính diện tích của một hình là một chủ đề hay và có nhiều điều thú vị dành cho các bạn nhỏ cuối cấp 1. Chủ đề này cũng được các thầy cô trong Câu lạc bộ Unicorn Math Circle (UMC) giảng dạy trong nhiều buổi với sự tham gia hào hứng của các bạn học sinh và có nhiều cách giải độc đáo đã được đưa ra. Chúng ta cùng bắt đầu với một bài toán tính diện tích hình trên lưới ô vuông. Với cách tính được trình bày trong bài viết này, các bạn nhỏ mặc dù chưa học đến những công thức tính diện tích vẫn có thể tính được diện tích của nhiều kiểu hình khác nhau chỉ dựa vào các ô vuông trên lưới. Hơn thế nữa, các em còn được khám phá những định lý nổi tiếng như Định lý Pythagoras, Định lý Pick và những tính chất hay khác của Toán học.

## 1. Diện tích của những hình cơ bản

![Hình 1. Lưới ô vuông đơn vị](/public/pi/tap6-so11/figures/fig10-luoi-don-vi.svg)

Như nhiều bạn đã biết, lưới ô vuông gồm các đường thẳng song song cách đều nhau theo cả chiều ngang cũng như chiều dọc và tạo thành những hình vuông mà ta quy ước là chiếm $$1$$ đơn vị diện tích. Hình vuông đơn vị này là cơ sở để chúng ta tính diện tích của các hình tạo ra trên lưới trong các phần dưới đây.

Trước hết ta bắt đầu với việc tìm diện tích của những hình rất đơn giản nhưng đóng vai trò quan trọng trong việc tính toán diện tích các hình ở các ví dụ sau.

Hình cơ bản đầu tiên cần tính diện tích là hình vuông và hình chữ nhật có các cạnh nằm trên các đường thẳng của lưới.

**Ví dụ 1.** *Tính diện tích của hai hình được tô đậm trong lưới ô vuông dưới đây.*

![Hình 2 và Hình 3. Hình vuông và hình chữ nhật trên lưới](/public/pi/tap6-so11/figures/fig11-vuong-hcn.svg)

*Lời giải.* Bằng cách đếm trực tiếp, ta thấy:

- Hình A có tổng cộng $$9$$ ô vuông nên có diện tích là $$9$$ (đơn vị diện tích);
- Hình B có tổng cộng $$12$$ ô vuông nên có diện tích phần hình bằng $$12$$ (đơn vị diện tích).

Các bạn mà học công thức tính diện tích hình vuông và hình chữ nhật rồi thì có thể nhận thấy ngay kết quả trên có thể tính được bằng cách sau:

- Cạnh của hình vuông là $$3$$ đơn vị nên diện tích là: $$3 \times 3 = 9$$ (đơn vị diện tích);
- Hình chữ nhật chiều dài và chiều rộng tương ứng là $$4$$ và $$3$$ đơn vị nên có diện tích là: $$4 \times 3 = 12$$ (đơn vị diện tích).

Chúng ta tiếp tục với một hình cơ bản nữa là tam giác có hai cạnh trùng với hai đường dọc và ngang của lưới ô vuông.

**Ví dụ 2.** *Tính diện tích tam giác được tô đậm trong hình dưới đây.*

![Hình 4. Tam giác vuông trên lưới](/public/pi/tap6-so11/figures/fig12-hinh4.svg)

*Lời giải.* Ở ví dụ này, các bạn nhỏ quan sát một chút thì sẽ thấy ngay diện tích của tam giác đã cho bằng một nửa hình chữ nhật màu cỡ $$6 \times 4$$ được tô màu xanh dương dưới đây.

![Hình 5. Nửa hình chữ nhật 6 x 4](/public/pi/tap6-so11/figures/fig13-hinh5.svg)

Do diện tích hình chữ nhật được tạo bởi $$24$$ ô vuông nên diện tích hình tam giác bằng $$\dfrac{24}{2} = 12$$ (đơn vị diện tích).

Ngoài ra, nếu bạn nhỏ nào đã biết công thức tính diện tích tam giác thì hình trong Ví dụ 2 là tam giác vuông với $$2$$ cạnh góc vuông là $$6$$ và $$4$$ đơn vị. Do đó diện tích của tam giác là $$\dfrac{1}{2} \times 6 \times 4 = 12$$ (đơn vị diện tích).

Hai ví dụ trên cho ta một cái nhìn trực quan về bài toán tính diện tích trên lưới ô vuông, ta chỉ đơn giản dùng cách đếm đơn thuần số ô vuông trên lưới. Trong các bài toán sau, có thể có nhiều cách giải khác nhau nhưng bài viết đưa ra cách giải mà chỉ dựa vào những hình cơ bản đã biết cách tính diện tích trong Ví dụ 1 và Ví dụ 2.

## 2. Diện tích hình chia thành những hình cơ bản

Chúng ta lại tiếp tục với tính diện tích của tam giác nhé. Lần này là tam giác chỉ có một cạnh trùng với đường dọc–ngang của lưới và nhận thấy ta không thể áp dụng luôn cách tính như trong Ví dụ 2. Tuy nhiên bằng cách chia tam giác đã cho thành các tam giác nhỏ có hai cạnh trùng với những đường thẳng của lưới, ta hoàn toàn có thể áp dụng cách tính diện tích tam giác như trong tình huống trên.

**Ví dụ 3.** *Tính diện tích tam giác được tô đậm trong hình cho ở dưới đây.*

![Hình 6. Tam giác trên lưới](/public/pi/tap6-so11/figures/fig14-hinh6.svg)

*Lời giải.* Ta chia hình tam giác lớn thành hai hình tam giác $$(1)$$ và $$(2)$$.

![Hình 7. Chia tam giác thành hai phần](/public/pi/tap6-so11/figures/fig15-hinh7.svg)

Sau đó tính diện tích từng tam giác, tương tự như trong Ví dụ 2.

![Hình 8. Tính diện tích từng tam giác qua nửa hình chữ nhật](/public/pi/tap6-so11/figures/fig16-hinh8.svg)

Hình tam giác $$(1)$$ có diện tích bằng một nửa hình chữ nhật bên trái nên có diện tích là: $$\dfrac{10}{2} = 5$$ (đơn vị diện tích).

Hình tam giác $$(2)$$ có diện tích bằng một nửa hình chữ nhật bên phải và do đó có diện tích là: $$\dfrac{20}{2} = 10$$ (đơn vị diện tích).

Suy ra hình cần tính có diện tích bằng $$5 + 10 = 15$$ (đơn vị diện tích).

Tính diện tích bằng cách chia hình thành những hình nhỏ hơn không chỉ dừng lại ở việc tính toán những dạng hình học quen thuộc như hình tam giác, hình chữ nhật, ... mà còn có thể áp dụng cho rất nhiều kiểu hình khác nhau. Chẳng hạn như hình “chú mèo” ngộ nghĩnh dưới đây.

**Ví dụ 4.** *Tính diện tích “chú mèo” được cho bởi phần tô đậm trong hình sau.*

![Hình 9. Chú mèo trên lưới ô vuông](/public/pi/tap6-so11/figures/fig17-chu-meo.svg)

*Lời giải.* Ở hình trên có những tam giác nửa, tức là tam giác có diện tích bằng một nửa hình vuông đơn vị và có diện tích là $$\frac{1}{2}$$ đơn vị diện tích. Ta đếm có tổng cộng $$8$$ hình vuông và $$6$$ hình tam giác nửa ($$2$$ tai, $$2$$ chân và cái đuôi). Vì thế “chú mèo” có diện tích bằng $$8 + \frac{1}{2} \times 6 = 11$$ (đơn vị diện tích).

Một chú ngựa xinh xắn cần tính diện tích cho các em luyện tập thêm nhé.

**Bài tập 1.** *Tìm diện tích “chú ngựa” trong hình sau.*

![Hình 10. Chú ngựa trên lưới ô vuông](/public/pi/tap6-so11/figures/fig18-chu-ngua.svg)

## 3. Diện tích hình tính theo phần bù

Diện tích cần tính dưới đây tiếp tục là một tam giác, nhưng lần này là một tam giác tùy ý không có cạnh nào trùng với những đường thẳng của lưới.

**Ví dụ 5.** *Tính diện tích của hình được tô đậm sau đây.*

![Hình 11. Tam giác tùy ý trên lưới](/public/pi/tap6-so11/figures/fig19-hinh11.svg)

*Lời giải.* Rõ ràng với tam giác này, việc tính trực tiếp phần bên trong là khó khăn. Tuy nhiên phần bù của tam giác trong hình chữ nhật bao quanh nó lại là những tam giác như trong Ví dụ 2 nên ta hoàn toàn có thể tính được ngay.

![Hình 12. Phần bù gồm ba tam giác vuông](/public/pi/tap6-so11/figures/fig20-hinh12.svg)

Lần lượt gọi ba tam giác phần bù được tô là $$(1)$$, $$(2)$$ và $$(3)$$. Ta thấy:

- Hình $$(1)$$ có diện tích bằng nửa hình chữ nhật cỡ $$6 \times 2$$, nên có diện tích bằng $$6$$ (đơn vị diện tích).
- Hình $$(2)$$ có diện tích bằng nửa hình chữ nhật cỡ $$4 \times 3$$, nên có diện tích bằng $$6$$ (đơn vị diện tích).
- Hình $$(3)$$ có diện tích bằng nửa hình chữ nhật cỡ $$5 \times 2$$, nên có diện tích bằng $$5$$ (đơn vị diện tích).

Vì phần bù được tạo thành bởi ba tam giác vuông $$(1)$$, $$(2)$$ và $$(3)$$ nên diện tích của chúng bằng $$6 + 6 + 5 = 17$$. Suy ra diện tích tam giác được tô đậm bằng $$30 - 17 = 13$$ (đơn vị diện tích).

Để rèn luyện thêm cách tính diện tích dựa trên phần bù, chúng ta cùng làm tiếp ví dụ sau.

**Ví dụ 6.** *Tính diện tích phần hình được tô đậm dưới đây.*

![Hình 13. Tứ giác trên lưới](/public/pi/tap6-so11/figures/fig21-hinh13.svg)

*Lời giải.* Trong ví dụ này, ta tiếp tục tính diện tích theo phần bù và chia phần bù của hình đã cho thành các hình quen thuộc đã biết cách tính diện tích. Mỗi bạn nhỏ có thể chọn những cách chia khác nhau, chẳng hạn ta có thể chia đơn giản như sau:

![Hình 14. Chia phần bù thành năm hình](/public/pi/tap6-so11/figures/fig22-hinh14.svg)

Phần bù của hình đã cho được chia thành năm hình $$(1)$$, $$(2)$$, $$(3)$$, $$(4)$$ và $$(5)$$. Khi đó:

- Hình tam giác $$(1)$$ có diện tích bằng $$\frac{1}{2} \times 5 = 2{,}5$$ (đơn vị diện tích)
- Hình tam giác $$(2)$$ có diện tích bằng $$\frac{1}{2} \times 9 = 4{,}5$$ (đơn vị diện tích)
- Hình tam giác $$(3)$$ có diện tích bằng $$\frac{1}{2} \times 21 = 10{,}5$$ (đơn vị diện tích)
- Hình chữ nhật $$(4)$$ có diện tích bằng $$6$$ (đơn vị diện tích)
- Hình tam giác $$(5)$$ có diện tích bằng $$\frac{1}{2} \times 3 = 1{,}5$$ (đơn vị diện tích)

Vậy tổng diện tích của chúng bằng $$2{,}5 + 4{,}5 + 10{,}5 + 6 + 1{,}5 = 25$$. Suy ra diện tích hình tô đậm bằng $$7 \times 7 - 25 = 24$$ (đơn vị diện tích).

Việc tính theo phần bù chỉ hiệu quả khi phần bù được cấu tạo bởi những hình cơ bản như hình chữ nhật, hình tam giác như trong hai ví dụ đầu tiên. Vì thế các bạn nhỏ cần chia thật khéo, sao cho mọi hình đều có dạng quen thuộc nhé!

Cô nàng “bướm” xinh đẹp dưới đây để thử tài chia hình của các bạn nhỏ.

**Bài tập 2.** *Tính diện tích phần được tô đậm trong hình sau.*

![Hình 15. Cô nàng bướm trên lưới](/public/pi/tap6-so11/figures/fig23-buom.svg)

Bây giờ chúng ta sẽ vận dụng cách tính diện tích được giới thiệu ở trên để làm một điều rất thú vị, đó là chứng minh một định lý rất quen thuộc trong Toán học: Định lý Pythagoras.

## 4. Diện tích và định lý Pythagoras

Hẳn nhiều bạn nhỏ đã biết về định lý Pythagoras rồi đúng không. Định lý Pythagoras phát biểu rằng: “Trong một tam giác vuông, bình phương của cạnh huyền bằng tổng bình phương của hai cạnh góc vuông”, ở đây bình phương của số $$a$$, ký hiệu là $$a^2$$ là tích của $$a$$ nhân với $$a$$, $$a^2 = a \times a$$.

Giả sử tam giác vuông có hai cạnh góc vuông là $$a$$ và $$b$$, cạnh huyền là $$c$$. Khi đó, định lý Pythagoras cho ta đẳng thức: $$a^2 + b^2 = c^2$$.

Trong bài viết này, ta xét $$a, b$$ và $$c$$ là các số tự nhiên khác không, tuy nhiên những lập luận dưới đây đúng cho tam giác vuông với các cạnh không cần là số tự nhiên các em nhé.

![Hình 16. Tam giác vuông với các cạnh a, b, c](/public/pi/tap6-so11/figures/fig24-pythagoras-tam-giac.svg)

Bây giờ chúng ta cùng xem chứng minh định lý Pythagoras dựa trên việc tính diện tích các hình thế nào.

Trước hết nhận thấy rằng $$a^2$$, $$b^2$$ hay $$c^2$$ chính là diện tích của các hình vuông với cạnh tương ứng là $$a$$, $$b$$ hay $$c$$. Ở đây, chúng ta sẽ dựa trên việc tính diện tích của các hình này để suy ra định lý Pythagoras.

![Hình 17. Ba hình vuông dựng trên ba cạnh của tam giác vuông](/public/pi/tap6-so11/figures/fig25-pythagoras-3-vuong.svg)

Đầu tiên là ta tính diện tích của hình vuông cạnh $$c$$ được tô màu hồng trong Hình 18. Diện tích của hình vuông này có thể được tính bằng cách lấy phần bù trong hình vuông bao quanh với cạnh là $$a + b$$. Các em có thể thấy ngay phần bù của hình vuông cần tính là $$4$$ tam giác vuông có diện tích bằng diện tích của tam giác vuông đã cho.

![Hình 18. Hình vuông cạnh c trong hình vuông cạnh a+b](/public/pi/tap6-so11/figures/fig26-pythagoras-c2.svg)

Tiếp đến ta tính diện tích của hai hình vuông màu hồng có cạnh tương ứng là $$a$$ và $$b$$ trong Hình 19. Phần bù của tổng diện tích hai hình vuông này trong hình vuông bao quanh (cạnh là $$a + b$$) cũng là $$4$$ tam giác vuông có diện tích bằng tam giác đã cho.

![Hình 19. Hai hình vuông cạnh a và b trong hình vuông cạnh a+b](/public/pi/tap6-so11/figures/fig27-pythagoras-a2b2.svg)

Do hai hình vuông bao quanh đều có cạnh là $$a + b$$ nên có cùng diện tích. Từ đó ta có ngay: $$a^2 + b^2 = c^2$$ và chứng minh được định lý Pythagoras!

![Hình 20. So sánh trực quan a^2 + b^2 = c^2](/public/pi/tap6-so11/figures/fig28-pythagoras-so-sanh.svg)

Vậy là bằng cách tính diện tích của những hình cơ bản là hình vuông và tam giác vuông mà chúng ta đã chứng minh được một định lý rất nổi tiếng. Thật là kỳ diệu phải không các em!

Trong phần đầu tiên của chủ đề này, chúng ta đã cùng nhau tìm hiểu những phương pháp thường được sử dụng khi tính diện tích của một hình trên lưới ô vuông. Những cách đưa ra dù rất đơn giản nhưng lại giúp ta làm được một điều rất hữu ích – chứng minh được định lý Pythagoras. Chủ đề diện tích trên lưới ô vuông vẫn còn nhiều thú vị nữa các bạn nhỏ nhé, các em hãy đón đọc Phần 2 của chủ đề trong số sau của Pi.
