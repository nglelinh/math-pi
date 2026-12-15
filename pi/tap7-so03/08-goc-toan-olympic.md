---
layout: pi_article
issue_slug: "tap7-so03"
volume: 7
issue: "3"
year: 2023
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic (Olympic Trẻ Canada 2022 & Khối Pháp ngữ 2022)"
author: "Nhiều tác giả"
pages: "42–43"
lang: vi
permalink: /pi/tap7-so03/goc-toan-olympic/
---

## Lời giải các bài toán Olympic Toán học Trẻ Canada 2022

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày *Lời giải* của các bài toán trong kỳ thi Olympic Toán học Trẻ của Canada năm học 2022 đăng trong số báo 11/2022.

![Minh họa bài OC25 và cách phủ bảng 4x4 trong bài OC26](/public/pi/tap7-so03/figures/hinh-05-olympic-oc25-oc26.svg)

**OC25.** Cho $$ABC$$ là tam giác nhọn nội tiếp đường tròn $$\Gamma$$. Đường thẳng qua $$A$$ vuông góc với $$BC$$ cắt $$\Gamma$$ tại $$D$$, và đường thẳng qua $$B$$ vuông góc với $$AC$$ cắt $$\Gamma$$ tại $$E$$. Chứng minh rằng nếu $$AB = DE$$, thì $$\widehat{ACB} = 60^\circ$$.

*Lời giải.* Do $$ABC$$ là tam giác nhọn nên các điểm $$D$$ và $$E$$ lần lượt nằm ở bên trong cung nhỏ $$BC$$ và $$AC$$ như trong hình vẽ. Như vậy $$\widehat{ECD}$$ lớn hơn $$\widehat{ACB}$$. Từ giả thiết $$AB = DE$$, ta có:

$$\widehat{ECD} = 180^\circ - \widehat{ACB}. \qquad (1)$$

Mặt khác ta có:

$$\widehat{ECD} = \widehat{ECA} + \widehat{ACB} + \widehat{BCD} = \widehat{EBA} + \widehat{ACB} + \widehat{BAD}$$

$$= (90^\circ - \widehat{BAC}) + \widehat{ACB} + (90^\circ - \widehat{ABC}) = (180^\circ - \widehat{BAC} - \widehat{ABC}) + \widehat{ACB} = 2\widehat{ACB}. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ suy ra $$2\widehat{ACB} = 180^\circ - \widehat{ACB}$$, do đó $$\widehat{ACB} = 60^\circ$$.

---

**OC26.** Giả sử bạn có vô hạn các hình chữ $$T$$ (bao gồm bốn hình vuông cạnh $$1$$) như trong hình vẽ, và một bảng ô vuông cỡ $$n \times n$$. Bạn được phép đặt một số hình trên bảng (có thể xoay chúng), miễn là không có hai hình nào chồng lên nhau và không có hình nào vượt ra khỏi bảng. Với những giá trị nào của $$n$$ thì bạn có thể phủ toàn bộ bảng?

*Lời giải.* Trước tiên ta nhận thấy mỗi hình chữ $$T$$ gồm $$4$$ ô, do đó nếu phủ kín được bảng thì diện tích của bảng phải chia hết cho $$4$$, tức là $$n$$ chẵn.

Với $$n$$ chia hết cho $$4$$ ta có thể chia bảng thành các bảng con cỡ $$4 \times 4$$ và phủ kín mỗi bảng con bằng $$4$$ hình chữ $$T$$ như hình vẽ.

Với $$n = 4k + 2$$, ta tô màu đen, trắng các ô trong bảng như bàn cờ vua. Để lát kín bảng cần tất cả $$\frac{n^2}{4} = (2k+1)^2$$ hình chữ $$T$$. Như vậy có một số lẻ hình chữ $$T$$ và mỗi hình phủ $$1$$ hoặc $$3$$ ô đen, tức là tổng số ô đen phải là lẻ. Nhưng thực tế có $$\frac{n^2}{2} = 2(2k+1)^2$$ ô đen (số chẵn). Do đó trường hợp này không thể phủ kín bảng như yêu cầu.

Tóm lại ta phủ kín được bảng bằng các hình chữ $$T$$ khi và chỉ khi $$n$$ chia hết cho $$4$$.

---

**OC27.** Giả sử rằng các số thực $$a$$ và $$b$$ thỏa mãn:

$$ab + \sqrt{ab + 1} + \sqrt{a^2 + b}\sqrt{b^2 + a} = 0.$$

Tìm giá trị của biểu thức:

$$S = a\sqrt{b^2 + a} + b\sqrt{a^2 + b}.$$

*Lời giải.* Từ đẳng thức trong bài, chuyển vế và bình phương hai vế ta có:

$$ab + \sqrt{a^2 + b}\sqrt{b^2 + a} = -\sqrt{ab + 1}$$

$$\implies a^2 b^2 + 2ab\sqrt{a^2 + b}\sqrt{b^2 + a} + (a^2 + b)(b^2 + a) = ab + 1$$

$$\iff (a^2 b^2 + a^3) + 2ab\sqrt{a^2 + b}\sqrt{b^2 + a} + (b^3 + a^2 b^2) = 1$$

$$\iff \left(a\sqrt{b^2 + a} + b\sqrt{a^2 + b}\right)^2 = 1.$$

Ta nhận được $$S = \pm 1$$. Ta sẽ chứng minh $$S$$ luôn dương. Thực vậy, từ giả thiết ta có:

$$ab = -\sqrt{ab + 1} - \sqrt{a^2 + b}\sqrt{b^2 + a} < 0.$$

Không mất tổng quát, ta có thể giả sử $$a > 0 > b$$. Khi đó, do $$a > \sqrt{a^2 + b}$$, ta có:

$$S = a\left(\sqrt{b^2 + a} + b\right) - b\left(a - \sqrt{a^2 + b}\right) > 0.$$

Do đó $$S = 1$$.

---

## Các bài toán Olympic Toán học trẻ khối Pháp ngữ 2022

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi Olympic Toán học trẻ khối Pháp ngữ năm 2022. Các bài toán này phù hợp với trình độ học sinh năm cuối cấp Trung học cơ sở.

**OC34.** Tìm tất cả các số nguyên dương $$n$$ sao cho $$\lfloor \sqrt{n} \rfloor$$ là ước của $$n$$.
*(Chú ý: $$\lfloor x \rfloor$$ ký hiệu phần nguyên của một số thực $$x$$, được định nghĩa là số nguyên lớn nhất nhỏ hơn hoặc bằng $$x$$. Ví dụ $$\lfloor 1{,}4 \rfloor = 1$$, $$\lfloor 2 \rfloor = 2$$, và $$\lfloor 2{,}9 \rfloor = 2$$.)*

**OC35.** Cho một bảng ô vuông cỡ $$n \times n$$ với $$n \ge 1$$. Aya muốn tô màu $$k$$ ô của bảng sao cho chỉ có duy nhất một cách để đặt $$n$$ đồng xu trên các ô vuông được tô màu sao cho không có hai đồng xu nào nằm trên cùng một hàng hoặc cột. Hỏi giá trị tối đa có thể của $$k$$ là bao nhiêu?

**OC36.** Cho tam giác $$ABC$$ và $$D$$ là giao điểm của đường phân giác của góc $$\widehat{BAC}$$ và đường trung trực của cạnh $$AC$$. Đường thẳng đi qua $$B$$ và song song với $$AC$$ cắt đường thẳng $$AD$$ tại $$X$$. Đường thẳng đi qua $$B$$ và song song với $$CX$$ cắt đường thẳng $$AC$$ tại $$Y$$. Đường tròn ngoại tiếp tam giác $$ABY$$ cắt đường thẳng $$BX$$ tại $$E$$. Chứng minh rằng ba điểm $$C, D$$ và $$E$$ thẳng hàng.
