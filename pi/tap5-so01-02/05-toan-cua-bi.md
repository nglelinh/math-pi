---
layout: pi_article
issue_slug: "tap5-so01-02"
volume: 5
issue: "1-2"
year: 2021
slug: "05-toan-cua-bi"
section: "Toán của Bi"
title: "Toán của Bi — “Mẹo” đếm hình (Phần II), Vụ trộm ngân hàng và Các bài toán cho học sinh nhỏ tuổi"
author: "Nguyễn Thị Nhung, Gia Dương"
pages: "26–34"
lang: vi
permalink: /pi/tap5-so01-02/05-toan-cua-bi/
---

## “Mẹo” đếm hình: Đếm hình chữ nhật và hình vuông (Phần II)

*Nguyễn Thị Nhung (Đại học Thăng Long).*

Các bạn nhỏ thân mến, trong Tập 4, Số 12 của Tạp chí Pi, chúng ta đã cùng nhau xem xét bài toán đếm hình chữ nhật. Trong phần tiếp theo này chúng ta tiếp tục với bài toán đếm hình vuông. Dưới đây là nhiệm vụ thứ hai của chúng ta.

**Bài toán 2.** *Đếm hình vuông trong các hình chữ nhật kích thước $$m \times n$$ tạo bởi các hình vuông.*

Để tìm cách đếm bài toán hình vuông như thông thường, chúng ta cùng nhau làm một số bài toán đếm đơn giản sau đây.

**Ví dụ 4.** Trong mỗi hình sau có bao nhiêu hình vuông?

![Hình 6, Hình 7, Hình 8](/public/pi/tap5-so01-02/figures/bi-counting-6-7-8.svg)

**Lời giải.** Theo quy ước về cách gọi từ đầu bài viết, chúng ta thấy ngay Hình 6, Hình 7 và Hình 8 lần lượt là các hình vuông cạnh $$1$$, $$2$$ và $$3$$ tương ứng.

Ta có thể đếm được ngay Hình 6 có $$1$$ hình vuông, Hình 7 có $$5$$ hình vuông. Mất thời gian lâu hơn một chút, chúng ta cũng đếm được Hình 8 có $$14$$ hình vuông, trong đó có $$9$$ hình vuông cạnh $$1$$, $$4$$ hình vuông cạnh $$2$$ và $$1$$ hình vuông cạnh $$3$$.

Tuy nhiên, như chúng ta vẫn bình luận từ trong những bài viết đếm hình trước, khi cạnh hình vuông tăng lên, việc liệt kê bằng cách kết hợp các hình sẽ trở nên khó khăn, mất thời gian và rất dễ nhầm lẫn. Do đó, như thường lệ, chúng ta phải nhanh tìm ra "câu thần chú" trong trường hợp này nhé!

Để tìm ra quy luật, ta cùng xem số hình vuông trong một hình vuông cạnh $$3$$ được tính như thế nào.

Số hình vuông trong một hình vuông cạnh $$3$$ bằng tổng số hình vuông cạnh $$1$$, số hình vuông cạnh $$2$$ và số hình vuông cạnh $$3$$. Ta thấy:

- Số hình vuông cạnh $$1$$ là: $$3 \times 3 = 9$$;
- Số hình vuông cạnh $$2$$ được tạo từ các cách kết hợp $$2$$ dòng liên tiếp được suy như sau (minh họa trong Hình 8.1):
  +) có $$3 - 1 = 2$$ cách kết hợp $$2$$ dòng liên tiếp: dòng $$1$$ và dòng $$2$$; dòng $$2$$ và dòng $$3$$;
  +) trên mỗi một cách kết hợp $$2$$ dòng liên tiếp có $$3 - 1 = 2$$ hình vuông cạnh $$2$$.
  Vậy có $$2 \times 2$$ hình vuông cạnh $$2$$.
- Có $$1$$ hình vuông cạnh $$3$$.

Từ đó, số hình vuông trong Hình 8 là:

$$3 \times 3 + 2 \times 2 + 1 \times 1 = 14.$$

![Hình 8.1: Bốn hình vuông cạnh 2 trong hình vuông cạnh 3](/public/pi/tap5-so01-02/figures/bi-counting-8-1.svg)

Công thức tìm ra cũng đẹp đúng không các bạn? Thêm vào nữa là cách lập luận ở trên hoàn toàn có thể áp dụng cho trường hợp hình vuông cạnh $$n$$ bất kỳ. Từ đây, ta rút ra được quy tắc sau.

**Quy tắc 3.** *Số hình vuông trong một hình vuông cạnh $$n$$ bằng tổng của $$n$$ tích các số nguyên dương đầu tiên với chính nó:*

$$1 \times 1 + 2 \times 2 + \dots + n \times n = \frac{n(n+1)(2n+1)}{6}.$$

Hẳn các bạn nhỏ ai cũng biết bàn cờ vua gồm có $$64$$ ô vuông, nhưng đã bao giờ các bạn thử đếm xem bàn cờ vua có tổng cộng bao nhiêu hình vuông chưa? Chúng ta hãy sử dụng "câu thần chú" mầu nhiệm ở trên để làm việc này thông qua bài tập sau nhé.

**Bài tập 1.** Có bao nhiêu hình vuông trong bàn cờ vua hình vuông có cạnh $$8$$?

Ở trên chúng ta mới xét bài toán đếm số hình vuông trong một hình vuông cạnh $$n$$, tức là có số dòng và số cột bằng nhau. Tiếp đến, chúng ta thử xem quy tắc đưa ra sẽ là gì khi đếm số hình vuông trong một hình chữ nhật có số dòng và số cột khác nhau nhé.

**Ví dụ 5.** Hãy đếm số hình vuông trong hình sau đây.

![Hình 9: Hình chữ nhật 3x4](/public/pi/tap5-so01-02/figures/bi-counting-9.svg)

**Lời giải.** Để đếm số hình vuông trong Hình 9, ta sẽ làm giống như trong Ví dụ 4.

Số hình vuông trong hình chữ nhật kích thước $$3 \times 4$$ bằng tổng của số hình vuông cạnh $$1$$, số hình vuông cạnh $$2$$ và số hình vuông cạnh $$3$$. Ta thấy:

- Số hình vuông cạnh $$1$$ là:

$$3 \times 4 = 12.$$

- Số hình vuông cạnh $$2$$ được tạo từ các cách ghép $$2$$ dòng liên tiếp:
  +) có $$3 - 1 = 2$$ cách ghép $$2$$ dòng liên tiếp: dòng $$1$$ và dòng $$2$$; dòng $$2$$ và dòng $$3$$;
  +) có $$4 - 1 = 3$$ cách ghép $$2$$ cột liên tiếp: cột $$1$$ và cột $$2$$; cột $$2$$ và cột $$3$$; cột $$3$$ và cột $$4$$;
  Vậy có $$2 \times 3 = 6$$ hình vuông cạnh $$2$$.
- Số hình vuông cạnh $$3$$:
  +) có $$3 - 2 = 1$$ cách ghép $$3$$ dòng liên tiếp;
  +) có $$4 - 2 = 2$$ cách ghép $$3$$ cột liên tiếp;
  Từ đó, số hình vuông cạnh $$3$$ là:

$$1 \times 2 = 2.$$

Do đó, số hình vuông trong hình chữ nhật kích thước $$3 \times 4$$ là:

$$3 \times 4 + 2 \times 3 + 1 \times 2 = 20.$$

Một công thức cũng hay và dễ nhớ các bạn nhỉ, chúng ta cùng phát biểu quy tắc trong trường hợp này nhé.

**Quy tắc 4.** *Số hình vuông trong một hình chữ nhật kích thước $$m \times n$$ tạo thành từ các hình vuông bằng:*

- $$m \times n + (m - 1) \times (n - 1) + \dots + 1 \times (n - m + 1)$$, *khi* $$m \le n$$;
- $$n \times m + (n - 1) \times (m - 1) + \dots + 1 \times (m - n + 1)$$, *khi* $$m \ge n$$.

*Nhận xét.* Ta thấy Quy tắc 3 là trường hợp đặc biệt của Quy tắc 4 khi hình chữ nhật của chúng ta là hình vuông, tức là $$m = n$$.

Sau đây, ta sẽ vận dụng những "câu thần chú" cơ bản tìm ra được ở trên để làm những bài toán đếm hình vuông phức tạp hơn.

**Ví dụ 6.** Đếm số hình vuông trong các hình sau.

![Hình 10, Hình 11, Hình 12](/public/pi/tap5-so01-02/figures/bi-counting-10-11-12.svg)

**Lời giải.** Chúng ta sẽ cùng nhau phân tích và đếm hình vuông trong Hình 11, còn Hình 10 và Hình 12 dành cho các bạn nhỏ như là bài tập ôn luyện.

Ta nhận thấy Hình 11, cũng như Hình 10 hay Hình 12 đều không phải là những hình mà ta đã biết công thức đếm ở trên. Tuy nhiên, chúng ta sẽ tìm cách phân tách Hình 11 thành các hình mà ta đã biết cách đếm. Chẳng hạn, Hình 11 được phân tách như sau:

- $$1$$ hình vuông cạnh $$4$$ (Hình 11a): theo Quy tắc 3, số hình vuông trong Hình 11a là:

$$1 \times 1 + 2 \times 2 + 3 \times 3 + 4 \times 4 = 30.$$

- $$4$$ hình vuông nhỏ cạnh $$2$$ (Hình 11b): theo Quy tắc 3, số hình vuông trong mỗi Hình 11b là:

$$1 \times 1 + 2 \times 2 = 5.$$

Vậy số hình vuông trong Hình 11 là:

$$30 + 4 \times 5 = 50.$$

Bây giờ chúng ta cùng đến với một bài toán đếm hình cuối cùng trong bài viết này. Như thông thường, nhiệm vụ cuối cùng bao giờ cũng khó hơn một chút để thử thách nhé.

**Ví dụ 7.** Hình dưới đây có bao nhiêu hình vuông?

![Hình 13 và phân tách Hình 13a, Hình 13b](/public/pi/tap5-so01-02/figures/bi-counting-13.svg)

**Lời giải.** Đây là một hình khá phức tạp, việc của chúng ta bây giờ là phải phân tách hình này thành những hình đơn giản hơn mà ta đã biết cách đếm số hình vuông.

Ta thấy các hình vuông trong Hình 13 được tạo thành từ hai hình (Hình 13a) và (Hình 13b).

- Hình 13a là hình vuông cạnh $$4$$, do đó theo Quy tắc 3, số hình vuông trong Hình 13a là:

$$1 \times 1 + 2 \times 2 + 3 \times 3 + 4 \times 4 = 30.$$

- Hình 13b là một lưới ô vuông ta chưa có ngay công thức tính, ta tiếp tục phân trường hợp để đếm số hình vuông. Số hình vuông trong Hình 13b bao gồm các trường hợp sau:
  +) $$30$$ hình vuông trong phạm vi của hình vuông cạnh $$4$$ (Hình 13b.1);
  +) $$8$$ hình vuông đơn màu vàng (Hình 13b.2);
  +) $$4$$ hình vuông cạnh $$2$$ màu xanh (Hình 13b.3).

![Hình 13b.1, Hình 13b.2, Hình 13b.3](/public/pi/tap5-so01-02/figures/bi-counting-13b-parts.svg)

Do đó, Hình 13b có $$30 + 8 + 4 = 42$$ hình vuông.

Vậy Hình 13 có tất cả $$30 + 42 = 72$$ hình vuông.

Để ôn luyện lại những quy tắc và phương pháp đếm hình được giới thiệu ở trên, các bạn hãy làm một số bài tập sau nhé. Đây là một số bài toán đếm hình chọn từ kỳ thi SASMO của khối lớp 2, lớp 3 và lớp 4 trong một số năm gần đây. Nếu các bạn đã đọc các ví dụ ở trên thì sẽ thấy việc làm những ví dụ này dễ như "trở bàn tay" vậy.

![Bài tập 2, Bài tập 3, Bài tập 4, Bài tập 5](/public/pi/tap5-so01-02/figures/bi-counting-ex2-5.svg)

**Bài tập 2.** *(SASMO 2016 – Lớp 2)* Có tất cả bao nhiêu hình vuông trong hình trên?

**Bài tập 3.** *(SASMO 2018 – Lớp 3)* Có bao nhiêu hình vuông trong hình trên?

(A) $$31$$ &nbsp;&nbsp;&nbsp; (B) $$20$$ &nbsp;&nbsp;&nbsp; (C) $$18$$ &nbsp;&nbsp;&nbsp; (D) $$19$$ &nbsp;&nbsp;&nbsp; (E) Đáp án khác

**Bài tập 4.** *(SASMO 2016 – Lớp 3)* Có bao nhiêu hình vuông trong hình trên?

(A) $$8$$ &nbsp;&nbsp;&nbsp; (B) $$9$$ &nbsp;&nbsp;&nbsp; (C) $$10$$ &nbsp;&nbsp;&nbsp; (D) $$11$$ &nbsp;&nbsp;&nbsp; (E) $$12$$

**Bài tập 5.** *(SASMO 2016 – Lớp 4)* Có bao nhiêu hình vuông trong hình trên?

(A) $$14$$ &nbsp;&nbsp;&nbsp; (B) $$15$$ &nbsp;&nbsp;&nbsp; (C) $$16$$ &nbsp;&nbsp;&nbsp; (D) $$17$$ &nbsp;&nbsp;&nbsp; (E) $$18$$

---

## Vụ trộm ngân hàng

*Gia Dương.*

Thanh tra Lê Kính và thám tử Xuân Phong cùng đi thẩm tra $$3$$ nhân viên ngân hàng: Linh, Minh và Nhân. Ba người này trong một khoảng thời gian đã phối hợp bài bản để rút tiền trái phép từ két sắt ngân hàng sau giờ làm. Một người đánh thêm chìa khóa ra vào ngân hàng, một người tra dò khóa số két sắt còn một người trực tiếp rút tiền bỏ vào túi.

Khi bị Xuân Phong tra hỏi, họ nghĩ rằng sẽ làm rối trí nhà thám tử tài ba bằng cách đưa ra các lời thú tội sai. Mỗi một người đều có $$2$$ lời khai trước mặt Lê Kính và Xuân Phong. Một người trong họ khai đúng cả $$2$$ lần, một người khai một câu đúng và một câu sai, còn một người thì lại khai sai cả $$2$$ lần.

*Bị can Linh:*
1. Tôi đánh thêm chìa khóa của ngân hàng.
2. Anh Minh tra mò ổ khóa số của két sắt.

*Bị can Minh:*
1. Anh Nhân đánh thêm chìa khóa.
2. Anh Linh đã thực hiện các vụ trộm tiền.

*Bị can Nhân:*
1. Anh Linh đã tra mò ổ khóa số của két.
2. Anh Minh đã đánh thêm chìa khóa.

Các bị can thật tinh quái phải không các em? Nhưng không gì qua được mắt Xuân Phong và tới sáng hôm sau bản kết luận vụ án đã được công bố dần cho cánh nhà báo háo hức đón theo dõi thông tin trước cổng văn phòng thám tử.

Vậy các em có thể cùng khám phá vụ án này cùng Xuân Phong để biết vai trò của các bị can trong vụ rút tiền này được không?

---

## Các bài toán cho học sinh nhỏ tuổi

1. Hãy cắt mảnh giấy kẻ ô vuông sau đây dọc theo các cạnh của các ô vuông con, thành $$4$$ mảnh giấy giống nhau, sao cho mỗi miếng chứa đúng một ô có ngôi sao.

![Mảnh giấy kẻ ô vuông 4x4 với 4 ngôi sao](/public/pi/tap5-so01-02/figures/bi-nho-tuoi-1.svg)

2. Ba bạn nhỏ gồm Hồng, Linh và Vũ có $$12$$, $$14$$, và $$22$$ chiếc kẹo. Khi Hồng đưa cho Linh số kẹo bằng đúng số kẹo của Linh, sau đó Linh đưa cho Vũ số kẹo của Vũ, và sau tiếp Vũ lại đưa cho Hồng số kẹo bằng số kẹo Hồng còn lại, thì số kẹo của các bạn nhỏ đều bằng nhau. Hỏi số kẹo của từng bạn lúc ban đầu là bao nhiêu?

3. Một lần nọ Hòa nhặt được trên cầu thang một cuốn vở kỳ lạ. Trong đó có ghi $$100$$ câu sau đây:
   - "Trong cuốn vở này có đúng $$1$$ câu phát biểu sai".
   - "Trong cuốn vở này có đúng $$2$$ câu phát biểu sai".
   - ...
   - "Trong cuốn vở này có đúng $$100$$ câu phát biểu sai".
   Hỏi câu nào trong số các câu trên là phát biểu đúng?

4. Ban đầu, An dùng một số mảnh bìa hình vuông có kích thước bằng nhau để ghép lại thành một hình chữ nhật. (Trong hình minh họa, một hình chữ nhật được ghép từ $$6$$ mảnh bìa). Sau đó, An bỏ ra khỏi hình chữ nhật tổng cộng là $$33$$ mảnh bìa hình vuông và thu được một hình chữ nhật có các cạnh tương ứng giảm đi ba lần và bốn lần so với các cạnh của hình chữ nhật ban đầu. Hỏi trong hình chữ nhật ban đầu, có bao nhiêu hình vuông có cạnh là $$5$$ mảnh bìa? (Trong hình minh họa có tất cả $$2$$ hình vuông có cạnh là $$2$$ mảnh bìa: $$AFGD$$ và $$EBCH$$.)

![Hình chữ nhật ABCD ghép từ 6 mảnh bìa](/public/pi/tap5-so01-02/figures/bi-nho-tuoi-4.svg)

---

## Lời giải các bài toán cho học sinh nhỏ tuổi (Số 10 năm 2020)

*Gia Dương, Hà Nội.*

1. Một ban nhạc gồm $$4$$ nhạc công phải đi bộ tới một buổi biểu diễn vào ban đêm. Họ quyết định đi tắt, nhưng vì thế phải đi qua một chiếc cầu gỗ khá chênh vênh. Thật là may, họ có một chiếc đèn pin. Do các nhạc cụ của họ có kích thước khác nhau, nên mỗi người cần một khoảng thời gian khác nhau để đi qua được chiếc cầu. Người thứ nhất cần $$1$$ phút, người thứ hai cần $$2$$ phút, người thứ ba cần $$5$$ phút và người thứ tư cần tận $$10$$ phút.

   Họ cần phải đi qua cầu theo từng cặp với vận tốc chậm nhất, ví dụ như nếu người đi $$1$$ phút đi cùng với người đi $$10$$ phút, thì cần phải mất đúng $$10$$ phút mới qua cầu. Do họ chỉ có một chiếc đèn pin, nên một người phải quay lại đầu cầu bên kia, và sau đó một cặp khác lại đi sang tiếp. Họ chỉ có đúng $$17$$ phút để đi vượt qua cầu để tới buổi trình diễn đúng giờ. Vậy họ sẽ đi qua cầu theo thứ tự nào để tất cả bốn thành viên đều vượt qua được cầu và tới buổi hòa nhạc?

   *Lời giải.* Đầu tiên, người $$1$$ phút và người $$2$$ phút cùng qua cầu — mất đúng $$2$$ phút. Sau đó người $$1$$ phút quay lại với chiếc đèn pin — vậy là mất $$3$$ phút. Người $$5$$ phút và người $$10$$ phút cùng đi tiếp sang cầu — vậy là mất tổng cộng $$13$$ phút. Bây giờ người $$2$$ phút sẽ qua lại (và mất tổng cộng giờ là $$15$$ phút) và đi sang cùng người $$1$$ phút. Cuối cùng họ sang hết bên kia cầu mất tổng cộng đúng $$17$$ phút.

2. Một anh thợ săn gặp hai người mục đồng, một người có $$3$$ ổ bánh mỳ còn người kia có $$5$$ ổ bánh. Tất cả các ổ bánh đều có kích cỡ giống nhau. Ba người đồng ý chia đều $$8$$ chiếc bánh thành các phần bằng nhau cho mỗi người. Sau khi ăn uống no nê, người thợ săn đưa hai mục đồng $$8$$ đồng xu bằng bạc trả cho bữa ăn ngon lành. Vậy hai mục đồng sẽ chia số tiền này thế nào cho công bằng?

   *Lời giải.* Người mục đồng có $$3$$ chiếc bánh sẽ nhận được $$1$$ đồng xu bằng bạc, còn người có $$5$$ chiếc sẽ nhận $$7$$ đồng xu bằng bạc. Nếu tất cả có $$8$$ ổ bánh và $$3$$ người ăn, mỗi người sẽ ăn $$2$$ ổ cộng với thêm $$2/3$$ ổ nữa. Như vậy mục đồng thứ nhất đã đưa cho anh thợ săn $$1/3$$ ổ bánh và mục đồng thứ hai đã đưa $$2$$ và $$1/3$$ ổ. Vì thế người đưa $$1/3$$ ổ phải nhận $$1$$ đồng xu bạc và người đưa $$7/3$$ ổ phải nhận $$7$$ đồng xu bạc.

3. Ốc sên Garry tuyên bố với các bạn mình rằng cậu có thể bò với tốc độ là $$5$$ mét mỗi giờ. Thế nhưng không ai tin cậu cả. Và thực tế là Garry đã nhầm lẫn trong một số thứ: bạn tưởng rằng chiếc thước $$40$$ centimét có độ dài $$1$$ mét và rằng mỗi giờ có $$100$$ phút. Theo em thì Garry bò được bao nhiêu mét mỗi giờ?

   *Lời giải.* Vì $$1$$ mét của Garry thực tế chỉ dài $$40$$ centimét, quãng đường $$5$$ mét của Garry có độ dài thực tế là:

   $$5 \times 40 = 200 \text{ (cm)}.$$

   Mà $$1$$ giờ của Garry thì thực tế kéo dài $$100$$ phút, cho nên trên thực tế, Garry đã bò $$200$$ cm mỗi $$100$$ phút. Như vậy, mỗi phút bạn đã bò được quãng đường là:

   $$200 : 100 = 2 \text{ (cm)}.$$

   Ta biết rằng $$1$$ giờ bằng $$60$$ phút nên sau mỗi giờ, thực tế Garry bò được:

   $$2 \times 60 = 120 \text{ (cm)}.$$

   Đổi: $$120\text{ cm} = 1{,}2\text{ m}$$. Vậy, trên thực tế thì Garry đã bò được $$1{,}2$$ mét mỗi giờ.

4. Có $$100$$ quý cô đỏng đảnh tham dự một lễ tiệc ra mắt. Ban tổ chức thấy có:
   - $$85$$ cô mang túi xách màu trắng;
   - $$75$$ cô đi giày đen;
   - $$60$$ cô mang theo ô;
   - $$90$$ cô đeo nhẫn;

   Hỏi có ít nhất bao nhiêu quý cô mang đủ $$4$$ món đồ trên?

   *Lời giải.* Ta thấy có:
   - $$15$$ cô không có túi xách trắng;
   - $$25$$ cô không có giày đen;
   - $$40$$ cô không cầm theo ô;
   - $$10$$ cô không đeo nhẫn.

   Vậy nhiều nhất là $$15 + 25 + 40 + 10 = 90$$ cô không có đủ $$4$$ món đồ trên. Do đó ít nhất phải có $$100 - 90 = 10$$ (cô) có đủ $$4$$ món đồ cầu kỳ để đi dự tiệc.
