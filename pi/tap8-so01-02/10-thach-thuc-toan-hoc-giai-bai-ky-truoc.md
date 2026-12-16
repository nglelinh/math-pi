---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Thách thức Toán học — Giải bài kỳ trước (P741–P750)"
pages: "33–42"
lang: vi
permalink: /pi/tap8-so01-02/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P741. *(Mức B)*

Có 6 tô phở giống hệt nhau được xếp thành hai chồng: chồng 2 tô cao $$11\text{ cm}$$, chồng 4 tô cao $$17\text{ cm}$$. Hỏi nếu xếp cả 6 tô phở thành một chồng thì chiều cao của chồng đó là bao nhiêu?

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig20-p741-bowls.svg" alt="Minh họa bài toán xếp chồng tô phở P741" loading="lazy"/>
  <figcaption>Các chồng tô phở trong bài toán P741.</figcaption>
</figure>

**Lời giải** *(của các bạn: Phạm Đức Minh, lớp 10 Toán 2, trường THPT chuyên Lê Hồng Phong, tỉnh Nam Định, và Võ Hải Yến, lớp 11H, trường THPT chuyên Nguyễn Quang Diệu, tỉnh Đồng Tháp).*

Từ giả thiết của bài toán, ta thấy khi chồng thêm hai tô lên một chồng tô đã có thì chiều cao của chồng tô đã có đó sẽ tăng thêm

$$17 - 11 = 6\text{ (cm)}.$$

Vì vậy, do chồng gồm 4 tô cao $$17\text{ cm}$$, nên khi chồng thêm hai tô lên chồng đó, ta sẽ có một chồng gồm 6 tô, với chiều cao là:

$$17 + 6 = 23\text{ (cm)}.$$

*Đáp số:* $$23\text{ cm}$$.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán rất đơn giản, có thể sử dụng trong việc bồi dưỡng học sinh khá, giỏi Toán cấp Tiểu học.
2. Ngoại trừ hai bạn đã nêu tên ở phần Lời giải trên đây, hầu hết các bạn còn lại, trong số các bạn đã gửi lời giải tới Tạp chí, đều giải bài đã ra bằng cách lập hệ phương trình. Rất tiếc, trong số này, có một bạn có lời giải sai, do đã lập sai hệ phương trình.

*Hà Thanh*

---

## P742. *(Mức B)*

Cho 10 số hữu tỷ $$a_1, \dots, a_{10}$$ khác $$0$$ và thỏa mãn:

- i) $$a_1 + \dots + a_8 = a_1 a_2 \cdots a_8$$;
- ii) $$a_1 + \dots + a_9 = a_1 a_2 \cdots a_9$$;
- iii) $$a_1 + \dots + a_{10} = a_1 a_2 \cdots a_{10}$$.

Chứng minh rằng $$\frac{4 - 3a_{10}}{a_{10}}$$ là bình phương của một số hữu tỷ.

**Lời giải** *(dựa theo đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Từ i) và ii), suy ra

$$a_9 = a_1 a_2 \cdots a_8 \cdot (a_9 - 1). \tag{1}$$

Từ ii) và iii), suy ra

$$a_{10} = a_1 a_2 \cdots a_8 \cdot a_9 \cdot (a_{10} - 1). \tag{2}$$

Do $$a_i \ne 0$$ với mọi $$i = \overline{1, 9}$$ nên từ $$(1)$$ suy ra $$a_9 \ne 1$$. Vì thế, chia $$(2)$$ cho $$(1)$$, vế theo vế, ta được:

$$\frac{a_{10}}{a_9} = \frac{a_9 \cdot (a_{10} - 1)}{a_9 - 1},$$

do đó

$$a_{10}\!\left(a_9^2 - a_9 + 1\right) = a_9^2.$$

Suy ra

$$a_{10} = \frac{a_9^2}{a_9^2 - a_9 + 1},$$

vì vậy

$$\frac{4 - 3a_{10}}{a_{10}} = \frac{4}{a_{10}} - 3 = \frac{4\!\left(a_9^2 - a_9 + 1\right)}{a_9^2} - 3 = \frac{a_9^2 - 4a_9 + 4}{a_9^2} = \left(\frac{a_9 - 2}{a_9}\right)^2. \tag{3}$$

Do $$a_9$$ là số hữu tỷ, nên $$\frac{a_9 - 2}{a_9}$$ cũng là số hữu tỷ. Vì vậy, $$(3)$$ cho ta điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

Tất cả lời giải Tạp chí đã nhận được từ bạn đọc đều là lời giải đúng.

*Lưu Thị Thanh Hà*

---

## P743. *(Mức B)*

Cho tam giác $$ABC$$ không cân, có đường cao $$AH$$ và phân giác trong $$AD$$. Tiếp tuyến tại $$A$$ của đường tròn ngoại tiếp tam giác đó cắt đường thẳng $$BC$$ tại $$M$$. Gọi $$E$$ là hình chiếu vuông góc của $$B$$ trên đường phân giác ngoài của góc $$A$$. Chứng minh rằng các đường thẳng $$CE, AD$$ cắt nhau tại một điểm nằm trên đường tròn ngoại tiếp tam giác $$AMH$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig21-p743-circle.svg" alt="Hình minh họa lời giải bài P743" loading="lazy"/>
  <figcaption>Hình minh họa bài toán P743 (trường hợp \(AB < AC\)).</figcaption>
</figure>

**Lời giải** *(của người chấm bài).*

Ký hiệu $$(O)$$ là đường tròn ngoại tiếp tam giác $$ABC$$. Gọi $$I$$ là giao điểm của $$CA$$ và $$BE$$; $$J$$ là giao điểm của $$CE$$ và $$AD$$.

Do $$AE$$ là phân giác ngoài của góc $$CAB$$ nên $$AE$$ là phân giác trong của góc $$BAI$$. Mà $$BI \perp AE$$ nên $$I$$ đối xứng với $$B$$ qua $$AE$$; do đó, $$E$$ là trung điểm của $$BI$$. $$\tag{1}$$

Do $$AD$$ và $$AE$$ tương ứng là phân giác trong và phân giác ngoài của góc $$BAC$$, nên $$AD \perp AE$$; mà $$BI \perp AE$$ nên $$AD \parallel IB$$. $$\tag{2}$$

Vì ba đường thẳng $$CA, CE, CB$$ đồng quy tại $$C$$, nên từ $$(1)$$ và $$(2)$$ suy ra $$J$$ là trung điểm của $$AD$$. $$\tag{3}$$

Tiếp theo, ta có:

- Nếu $$AB < AC$$ thì tia $$AB$$ nằm giữa hai tia $$AM$$ và $$AD$$. Do đó $$\angle MAB = \angle ACB$$ (vì $$MA$$ tiếp xúc $$(O)$$ tại $$A$$) và $$\angle MAD = \angle MAB + \angle BAD$$. Từ đó, với lưu ý $$AD$$ là phân giác trong của góc $$BAC$$, suy ra

$$\angle MAD = \angle ACB + \angle CAD = \angle ADM.$$

- Nếu $$AB > AC$$ thì tia $$AC$$ nằm giữa hai tia $$AM$$ và $$AD$$. Do đó $$\angle MAC = \angle ABC$$ (vì $$MA$$ tiếp xúc $$(O)$$ tại $$A$$) và $$\angle MAD = \angle MAC + \angle CAD$$. Từ đó, với lưu ý $$AD$$ là phân giác trong của góc $$CAB$$, suy ra

$$\angle MAD = \angle ABC + \angle BAD = \angle ADM.$$

Như vậy, với $$ABC$$ là tam giác không cân, ta có $$AMD$$ là tam giác cân tại $$M$$. Từ đây và $$(3)$$, suy ra $$MJ \perp AJ$$; do đó,

$$\angle AJM = 90^\circ = \angle AHM$$

(vì $$AH \perp BC$$, theo giả thiết). Vì vậy, bốn điểm $$A, J, H, M$$ cùng nằm trên một đường tròn; hay giao điểm của $$CE$$ và $$AD$$ nằm trên đường tròn ngoại tiếp tam giác $$AMH$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Do $$AMH$$ là tam giác vuông tại $$H$$ (theo giả thiết), nên đường tròn ngoại tiếp tam giác đó là đường tròn đường kính $$AM$$. Vì thế, kết luận của đề bài tương đương với $$MJ \perp AJ$$, trong đó $$J$$ là giao điểm của $$CE$$ và $$AD$$. Điều này gợi ý việc tìm hiểu tam giác $$AMD$$. Dễ dàng nhận ra tam giác $$AMD$$ cân tại $$M$$. Vì thế, $$MJ \perp AJ$$ tương đương với $$J$$ là trung điểm của $$AD$$. Để ý rằng $$DA \parallel BE$$, sẽ thấy ngay $$J$$ là trung điểm của $$AD$$ tương đương với $$E$$ là trung điểm của $$BI$$, trong đó $$I$$ là giao điểm của $$CA$$ và $$BE$$.
2. Những suy diễn đã nêu ở 1. cho thấy bài đã ra là một bài toán nhẹ nhàng, giúp người giải bài hình thành và rèn luyện tư duy hình học trong sáng.
3. Một số bạn đọc đã dùng những công cụ quá mạnh (hàng điểm điều hòa, chùm điều hòa, phương tích của một điểm đối với một đường tròn, ...) để giải bài đã ra.
4. Tất cả lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, đều là lời giải chưa đúng, do người giải bài chưa xét hết các cấu hình có thể, hoặc *ngộ nhận* rằng "không mất tổng quát, có thể giả sử $$AB < AC$$".

*Hạ Vũ Anh*

---

## P744. *(Mức B)*

Giải hệ phương trình

$$\begin{cases} x + y = 2 + \sqrt{xy(xy - 3)} \\ xy(x - y) = 2(2 - x). \end{cases}$$

**Lời giải** *(dựa theo cách giải của bạn Nguyễn Chánh Thiện, lớp 9/12, trường THCS Lê Quý Đôn, Quận 3, Tp. Hồ Chí Minh).*

Điều kiện xác định của hệ phương trình:

$$\begin{cases} xy \le 0 \quad \text{hoặc} \quad xy \ge 3. \end{cases} \tag{1}$$

Từ phương trình thứ nhất của hệ, dễ thấy nếu $$(x, y)$$ là nghiệm của hệ đã cho thì

$$x + y \ge 2. \tag{2}$$

Vì vậy, $$(x, y)$$ là nghiệm của hệ đã cho chỉ khi $$x, y$$ thỏa mãn đồng thời $$(1)$$ và $$(2)$$. Xét $$(x, y)$$ mà $$x, y$$ là các số thực thỏa mãn đồng thời $$(1)$$ và $$(2)$$. Khi đó, hệ đã cho tương đương với hệ:

$$\begin{cases} (x + y - 2)^2 = xy(xy - 3) \\ xy(x - y) = 2(2 - x). \end{cases} \tag{I}$$

Ta có:

$$\begin{aligned} (\text{I}) &\Leftrightarrow \begin{cases} (x + y)^2 - 4(x + y) - (x^2 y^2 - 3xy - 4) = 0 \\ xy(x - y) + (x - y) = 4 - (x + y) \end{cases} \\ &\Leftrightarrow \begin{cases} (x + y)(x + y - 4) - (xy + 1)(xy - 4) = 0 \\ (x - y)(xy + 1) = 4 - (x + y) \end{cases} \\ &\Leftrightarrow \begin{cases} (x + y)(y - x)(xy + 1) - (xy + 1)(xy - 4) = 0 \\ x + y - 4 = (y - x)(xy + 1) \end{cases} \\ &\Leftrightarrow \begin{cases} (xy + 1)(x^2 - y^2 + xy - 4) = 0 \\ x + y - 4 = (y - x)(xy + 1). \end{cases} \end{aligned}$$

Do đó $$(\text{I})$$ tương đương với một trong hai hệ sau:

$$\begin{cases} xy = -1 \\ x + y = 4, \end{cases} \tag{II}$$

hoặc

$$\begin{cases} x^2 - y^2 + xy - 4 = 0 \\ x + y - 4 = (y - x)(xy + 1). \end{cases} \tag{III}$$

Theo định lý Vi-ét đảo cho phương trình bậc hai, $$(x, y)$$ là nghiệm của hệ $$(\text{II})$$ khi và chỉ khi $$x, y$$ là hai nghiệm của phương trình (ẩn $$t$$): $$t^2 - 4t - 1 = 0$$. Vì thế:

$$(\text{II}) \Leftrightarrow (x, y) = \left(2 - \sqrt{5},\, 2 + \sqrt{5}\right) \quad \text{hoặc} \quad (x, y) = \left(2 + \sqrt{5},\, 2 - \sqrt{5}\right).$$

Hiển nhiên, hai cặp số $$(x, y)$$ vừa nêu trên thỏa mãn đồng thời $$(1)$$ và $$(2)$$. Vì thế, chúng là các nghiệm của hệ phương trình trong đề bài.

Xét hệ $$(\text{III})$$; ta có:

$$\begin{aligned} (\text{III}) &\Leftrightarrow \begin{cases} y(y - x) = x^2 - 4 \\ xy(y - x) = 2x - 4 \end{cases} \\ &\Leftrightarrow \begin{cases} y(y - x) = x^2 - 4 \\ x(x^2 - 4) = 2x - 4 \end{cases} \\ &\Leftrightarrow \begin{cases} y(y - x) = x^2 - 4 \\ (x - 2)(x^2 + 2x - 2) = 0. \end{cases} \end{aligned}$$

Ta thu được hai hệ con:

$$\begin{cases} x = 2 \\ y(y - 2) = 0, \end{cases} \tag{IV}$$

và

$$\begin{cases} x^2 + 2x - 2 = 0 \\ y(y - x) = x^2 - 4. \end{cases} \tag{V}$$

Giải hệ $$(\text{IV})$$, ta được $$(x, y) = (2, 0)$$ và $$(x, y) = (2, 2)$$. Dễ thấy, cả hai cặp số vừa nêu đều thỏa mãn đồng thời $$(1)$$ và $$(2)$$. Vì thế, chúng là các nghiệm của hệ phương trình trong đề bài.

Xét hệ $$(\text{V})$$; ta có:

$$(\text{V}) \Leftrightarrow \begin{cases} x^2 + 2x - 2 = 0 & (3) \\ y(y - x) = -2(x + 1). & (4) \end{cases}$$

Giải phương trình $$(3)$$, ta được $$x = -1 - \sqrt{3}$$ và $$x = -1 + \sqrt{3}$$.

- Thế $$x = -1 - \sqrt{3}$$ vào $$(4)$$, ta được $$y^2 + (1 + \sqrt{3})y - 2\sqrt{3} = 0$$. Giải phương trình vừa nêu trên, ta được

$$y_1 = \frac{-(1 + \sqrt{3}) - \sqrt{4 + 10\sqrt{3}}}{2}, \qquad y_2 = \frac{-(1 + \sqrt{3}) + \sqrt{4 + 10\sqrt{3}}}{2}.$$

Với $$(x, y) = (-1 - \sqrt{3}, y_1)$$, hiển nhiên có $$x + y < 0 < 2$$. Với $$(x, y) = (-1 - \sqrt{3}, y_2)$$, do $$\sqrt{4 + 10\sqrt{3}} < \sqrt{24} < 5 < 4 + 3(1 + \sqrt{3})$$, nên $$y_2 < 2 + (1 + \sqrt{3})$$; suy ra $$x + y = -(1 + \sqrt{3}) + y_2 < 2$$. Cả hai cặp số này đều không thỏa mãn $$(2)$$, nên không là nghiệm của hệ phương trình trong đề bài.

- Thế $$x = -1 + \sqrt{3}$$ vào $$(4)$$, ta được $$y^2 + (1 - \sqrt{3})y + 2\sqrt{3} = 0$$. Phương trình vừa nêu trên có $$\Delta = 4 - 10\sqrt{3} < 0$$, nên vô nghiệm.

Vậy, tóm lại, hệ phương trình trong đề bài có tất cả bốn nghiệm, là:

$$(x, y) = \left(2 - \sqrt{5},\, 2 + \sqrt{5}\right),\; \left(2 + \sqrt{5},\, 2 - \sqrt{5}\right),\; (2, 0)\; \text{và}\; (2, 2).$$

**Bình luận và Nhận xét**

Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có một lời giải sai, do người giải bài đã mắc lỗi kiến thức cơ bản, khi đồng nhất "hệ số" trong quá trình biến đổi các phương trình của hệ phương trình đã cho.

*Hoàng Phúc*

---

## P745. *(Mức B)*

Xét ba số nguyên dương $$x, y, z$$ thỏa mãn

$$\sqrt{x} + \sqrt{y} + \sqrt{z} = \sqrt{2023}.$$

Hãy tìm giá trị lớn nhất của tích ba số đó.

**Lời giải** *(của người chấm bài).*

Từ hệ thức đã cho trong đề bài, suy ra

$$\left(\sqrt{y} + \sqrt{z}\right)^2 = \left(\sqrt{2023} - \sqrt{x}\right)^2.$$

Do đó

$$\sqrt{yz} = \frac{2023 - y - z + x}{2} - \sqrt{2023x}. \tag{1}$$

Đặt $$t = \frac{2023 - y - z + x}{2}$$; ta có $$t \in \mathbb{Q}$$ (do $$x, y, z \in \mathbb{N}^*$$), và từ $$(1)$$ suy ra

$$yz = t^2 - 34t\sqrt{7x} + 2023x \qquad (\text{do } 2023 = 7 \cdot 17^2).$$

Do đó

$$\sqrt{7x} = \frac{t^2 - yz + 2023x}{34t}. \tag{2}$$

Vì $$t \in \mathbb{Q}$$ và $$x, y, z \in \mathbb{N}^*$$, nên từ $$(2)$$ suy ra $$\sqrt{7x} \in \mathbb{Q}$$. $$\tag{3}$$

Ta biết rằng, với $$m \in \mathbb{N}^*$$, $$\sqrt{m}$$ hoặc là số vô tỷ, hoặc là số nguyên dương. Vì thế, từ $$(3)$$, do $$7x \in \mathbb{N}^*$$, ta có $$\sqrt{7x} \in \mathbb{N}^*$$. Suy ra $$7x$$ là số chính phương; mà $$7$$ là số nguyên tố, nên

$$x = 7a^2,$$

với $$a$$ là một số nguyên dương. Bằng cách hoàn toàn tương tự, ta cũng chứng minh được $$y = 7b^2$$ và $$z = 7c^2$$, với $$b, c$$ là các số nguyên dương. Do đó

$$xyz = 7^3 \cdot (abc)^2, \tag{4}$$

$$17\sqrt{7} = \sqrt{2023} = \sqrt{x} + \sqrt{y} + \sqrt{z} = \sqrt{7}(a + b + c). \tag{5}$$

Từ $$(5)$$ suy ra $$a + b + c = 17$$. $$\tag{6}$$

Vì thế, áp dụng bất đẳng thức trung bình cộng – trung bình nhân cho ba số dương $$a, b, c$$, ta được:

$$abc \le \left(\frac{a + b + c}{3}\right)^3 = \left(\frac{17}{3}\right)^3.$$

Từ đó, do $$abc \in \mathbb{N}^*$$, suy ra

$$abc \le \left[\left(\frac{17}{3}\right)^3\right] = 181. \tag{7}$$

Vì $$181$$ là số nguyên tố (dễ dàng kiểm tra) và $$a, b, c$$ là các số nguyên dương nhỏ hơn $$17$$ (do $$(6)$$), nên $$abc \ne 181$$. Do đó, từ $$(7)$$ ta có:

$$abc \le 180. \tag{8}$$

Vì $$a, b, c > 0$$, nên từ $$(4)$$ và $$(8)$$, suy ra

$$xyz \le 7^3 \cdot 180^2 = 7^3 \cdot 6^4 \cdot 5^2.$$

Hơn nữa, với $$x = y = 7 \cdot 6^2, z = 7 \cdot 5^2$$, ta có $$x, y, z \in \mathbb{N}^*$$, $$\sqrt{x} + \sqrt{y} + \sqrt{z} = \sqrt{7}(6 + 6 + 5) = \sqrt{2023}$$ và $$xyz = 7^3 \cdot 6^4 \cdot 5^2$$.

Vì vậy, giá trị lớn nhất của tích $$xyz$$ bằng $$7^3 \cdot 6^4 \cdot 5^2$$, hay $$11\,113\,200$$.

**Bình luận và Nhận xét**

Tất cả các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, đều là lời giải chưa đúng, do người giải bài hoặc mắc sai sót về kiến thức cơ bản (chẳng hạn, xét phép chia hết cho một số vô tỷ), hoặc mắc lỗi logic cơ bản (khẳng định giá trị lớn nhất của $$xyz$$ bằng $$11\,113\,200$$ ngay sau khi mới chỉ chứng minh được $$xyz \le 11\,113\,200$$, không kiểm tra các số $$x, y, z$$ có tích bằng $$11\,113\,200$$ có thỏa mãn hay không các ràng buộc đã nêu trong đề bài).

*Hoàng Phúc*

---

## P747. *(Mức A)*

Cho $$a, b, c$$ là các số thực dương thỏa mãn $$a^2 + b^2 + c^2 = 3abc$$. Chứng minh rằng

$$\frac{1}{a^2} + \frac{1}{b^2} + \frac{1}{c^2} - \frac{9}{4(ab + bc + ca)} \le \frac{9}{4}. \tag{1}$$

**Lời giải** *(phỏng theo ý giải của đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Ký hiệu $$(1)$$ là bất đẳng thức cần chứng minh theo yêu cầu đề bài. Ta có:

$$\begin{aligned} (1) &\Leftrightarrow 4\!\left(a^2 b^2 + b^2 c^2 + c^2 a^2\right) - \frac{9a^2 b^2 c^2}{ab + bc + ca} \le 9a^2 b^2 c^2 \\ &\Leftrightarrow 4\!\left(a^2 b^2 + b^2 c^2 + c^2 a^2\right) - \frac{9a^2 b^2 c^2}{ab + bc + ca} \le \left(a^2 + b^2 + c^2\right)^2 \quad (\text{do } a^2 + b^2 + c^2 = 3abc) \\ &\Leftrightarrow a^4 + b^4 + c^4 + \frac{9a^2 b^2 c^2}{ab + bc + ca} \ge 2\!\left(a^2 b^2 + b^2 c^2 + c^2 a^2\right). \tag{2} \end{aligned}$$

Áp dụng bất đẳng thức Schur cho ba số dương $$a^2, b^2, c^2$$, ta được:

$$a^4 + b^4 + c^4 + \frac{9a^2 b^2 c^2}{a^2 + b^2 + c^2} \ge 2\!\left(a^2 b^2 + b^2 c^2 + c^2 a^2\right). \tag{3}$$

Vì $$a, b, c > 0$$ và $$a^2 + b^2 + c^2 \ge ab + bc + ca$$, nên

$$\frac{9a^2 b^2 c^2}{ab + bc + ca} \ge \frac{9a^2 b^2 c^2}{a^2 + b^2 + c^2}. \tag{4}$$

Từ $$(4)$$ và $$(3)$$ hiển nhiên suy ra $$(2)$$; vì vậy, $$(1)$$ được chứng minh.

**Bình luận và Nhận xét**

1. Từ lời giải trên, dễ thấy dấu "$$=$$" ở bất đẳng thức của đề bài xảy ra khi và chỉ khi $$a = b = c = 1$$.
2. *Bất đẳng thức Schur*, cho ba số thực không âm $$x, y, z$$, có bốn dạng cơ bản sau:
   - $$x^3 + y^3 + z^3 + 3xyz \ge x^2(y + z) + y^2(z + x) + z^2(x + y)$$.
   - $$(x + y - z)(y + z - x)(z + x - y) \le xyz$$.
   - $$x(x - y)(x - z) + y(y - z)(y - x) + z(z - x)(z - y) \ge 0$$ *(ở dạng thứ ba này, bất đẳng thức Schur được mở rộng thành $$x^r(x - y)(x - z) + y^r(y - z)(y - x) + z^r(z - x)(z - y) \ge 0$$, trong đó $$r$$ là một số thực tùy ý)*.
   - $$xyz \ge \frac{4(x + y + z)(xy + yz + zx) - (x + y + z)^3}{9}$$.
   Ở lời giải trên, ta đã sử dụng bất đẳng thức Schur ở dạng thứ tư trong liệt kê trên.
3. Trong số các lời giải Tạp chí đã nhận được từ bạn đọc, rất tiếc, có hai lời giải tuy có hướng giải đúng, nhưng một số lập luận trong lời giải không đúng.

*Võ Quốc Bá Cẩn*

---

## P748. *(Mức A)*

Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$, có $$M$$ là trung điểm $$BC$$. Các tiếp tuyến tại $$B, C$$ của $$(O)$$ cắt nhau tại $$D$$. Gọi $$N$$ là hình chiếu vuông góc của $$O$$ trên $$AD$$. Trên đường trung trực của $$BC$$ lấy điểm $$K$$, không nằm trên $$(O)$$ và khác $$M$$. Đường tròn ngoại tiếp tam giác $$KBC$$ cắt đường thẳng $$AK$$ tại điểm thứ hai $$F$$. Các đường thẳng $$NF$$ và $$AM$$ cắt nhau tại $$E$$. Chứng minh rằng tam giác $$AEF$$ cân.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so01-02/figures/fig22-p748-circle.svg" alt="Hình minh họa lời giải bài P748" loading="lazy"/>
  <figcaption>Hình minh họa lời giải bài toán P748.</figcaption>
</figure>

**Lời giải** *(dựa theo Đáp án của BBT).*

*Phần trình bày dưới đây là lời giải cho bài toán, trong trường hợp tam giác $$ABC$$ không cân tại $$A$$. (Với trường hợp tam giác $$ABC$$ cân tại $$A$$, xin xem ở phần "Bình luận và Nhận xét" dưới đây.)*

Gọi $$L, A'$$ tương ứng là giao điểm thứ hai của các đường thẳng $$AD, AM$$ với $$(O)$$.

Do $$AD$$ là đường đối trung của tam giác $$ABC$$ nên $$LA' \parallel BC$$. Do đó, tứ giác $$BCA'L$$ là một hình thang cân; suy ra $$L$$ và $$A'$$ đối xứng với nhau qua $$KM$$.

Gọi $$I$$ là điểm đối xứng với $$A$$ qua $$KM$$; do $$O$$ thuộc $$KM$$ và $$A$$ thuộc $$(O)$$, nên $$I$$ thuộc $$(O)$$. Hơn nữa, do $$I, M, L$$ tương ứng đối xứng với $$A, M, A'$$ qua $$KM$$, và $$A, M, A'$$ thẳng hàng, nên $$I, M, L$$ thẳng hàng.

Gọi $$P$$ là giao điểm thứ hai của $$KM$$ và đường tròn $$(BKC)$$. Do $$PK$$ là trung trực của $$BC$$, nên $$PK$$ là một đường kính của $$(BKC)$$. Do đó

$$PF \perp KF. \tag{1}$$

Tiếp theo, ta có:

$$\overline{MK} \cdot \overline{MP} = P_{M/(BKC)} = \overline{MB} \cdot \overline{MC} = P_{M/(O)} = \overline{ML} \cdot \overline{MI}.$$

Do đó, bốn điểm $$K, P, L, I$$ cùng thuộc một đường tròn.

Gọi $$G$$ là giao điểm thứ hai, khác $$K$$, của $$AF$$ và đường tròn $$(KPLI)$$. Do $$A$$ và $$I$$ đối xứng với nhau qua $$KM$$, nên

$$(GP; GA) \equiv (GP; GK) \equiv (IP; IK) \equiv (AK; AP) \equiv (AG; AP) \pmod{\pi}.$$

Do đó, tam giác $$PGA$$ cân tại $$P$$. Từ đây và $$(1)$$, suy ra $$F$$ là trung điểm của $$AG$$. $$\tag{2}$$

Do $$N$$ là hình chiếu vuông góc của tâm $$O$$ trên dây cung $$AL$$, nên $$N$$ là trung điểm của $$AL$$. Từ đây và $$(2)$$, suy ra $$FN$$ là đường trung bình của tam giác $$AGL$$; do đó, $$FN \parallel GL$$. Vì thế, ta có:

$$(FA; FE) \equiv (GK; GL) \equiv (IK; IL) \equiv (AA'; AK) \equiv (AE; AF) \pmod{\pi}.$$

Do đó, tam giác $$AEF$$ cân tại $$E$$. Ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Dễ thấy, nếu tam giác $$ABC$$ cân tại $$A$$ thì $$N \equiv O$$ và năm điểm $$A, K, N, M, F$$ thẳng hàng. Do đó, $$NF$$ và $$AM$$ là hai đường thẳng trùng nhau; vì thế, điểm $$E$$ không tồn tại. Do vậy, để bài đã ra là một bài toán chuẩn xác, cần bổ sung thêm giả thiết *"tam giác $$ABC$$ không cân tại $$A$$"*.
2. Khi xem xét, đánh giá các lời giải Tạp chí đã nhận được từ bạn đọc, người chấm bài đã mặc định đó là lời giải cho bài đã ra với giả thiết bổ sung nêu trên.
3. Trong số các bạn đọc đã gửi lời giải tới Tạp chí, có một bạn đã sử dụng phép nghịch đảo – đối xứng để giải bài, và cho một lời giải đẹp, ngắn gọn. Tuy nhiên, rất đáng tiếc, lời giải đó không đúng trong trường hợp $$K$$ là giao điểm của $$OM$$ và $$AC$$.

*Hạ Vũ Anh*

---

## P749. *(Mức A)*

Cho dãy số $$(a_n)$$ với $$a_1 = a$$ là một số nguyên và

$$a_{n+1} = a_n^3 + 2a_n^2 - 3a_n - 8 \quad \text{với mọi } n \ge 1.$$

Tìm tất cả các số nguyên $$a$$ sao cho

$$a_{2023} \equiv 508 \pmod{2024}.$$

**Lời giải** *(của người chấm bài).*

Trước hết, ta nhắc lại kết quả quen biết sau:

**Bổ đề.** Với mọi số nguyên $$m$$, số $$m^2 + 1$$ không có ước nguyên tố dạng $$4k + 3, k \in \mathbb{N}$$.

*Chứng minh.* Giả sử ngược lại, tồn tại số nguyên $$m$$ và số nguyên tố $$p = 4k + 3, k \in \mathbb{N}$$, sao cho

$$m^2 + 1 \equiv 0 \pmod{p}. \tag{1}$$

Vì $$p \nmid 1$$ và $$p$$ là số nguyên tố, nên từ $$(1)$$ ta có $$p \nmid m$$; do đó $$(p, m) = 1$$. Vì vậy, theo định lý Fermat nhỏ,

$$m^{p - 1} \equiv 1 \pmod{p}. \tag{2}$$

Mặt khác, do $$p = 4k + 3$$, nên

$$m^{p - 1} = m^{4k + 2} = \left(m^2\right)^{2k + 1} \equiv (-1)^{2k + 1} \equiv -1 \pmod{p} \qquad (\text{do } (1)),$$

mâu thuẫn với $$(2)$$. Mâu thuẫn nhận được cho ta điều cần chứng minh theo yêu cầu của Bổ đề.

*Trở lại bài toán.* Do $$2024$$ có phân tích chuẩn là $$2024 = 2^3 \cdot 11 \cdot 23$$ nên

$$a_{2023} \equiv 508 \pmod{2024} \Leftrightarrow \begin{cases} a_{2023} \equiv 4 \pmod{8} \\ a_{2023} \equiv 2 \pmod{11} \\ a_{2023} \equiv 2 \pmod{23}. \end{cases} \tag{3}$$

Ta có:

$$a_{n+1} - 2 = (a_n - 2)\!\left(a_n^2 + 4a_n + 5\right) = (a_n - 2)\!\left((a_n + 2)^2 + 1\right), \quad \forall n \in \mathbb{N}^*. \tag{4}$$

Vì $$11$$ và $$23$$ là các số nguyên tố có dạng $$4k + 3$$, nên theo Bổ đề, với mọi $$n \in \mathbb{N}^*$$,

$$(a_n + 2)^2 + 1 \not\equiv 0 \pmod{11}, \qquad (a_n + 2)^2 + 1 \not\equiv 0 \pmod{23}.$$

Do đó, từ $$(4)$$ suy ra, với mọi $$n \ge 2$$,

$$a_n \equiv 2 \pmod{11} \Leftrightarrow a_{n-1} \equiv 2 \pmod{11}, \qquad a_n \equiv 2 \pmod{23} \Leftrightarrow a_{n-1} \equiv 2 \pmod{23}.$$

Vì vậy

$$a_{2023} \equiv 2 \pmod{11} \Leftrightarrow a \equiv 2 \pmod{11}, \tag{5}$$

$$a_{2023} \equiv 2 \pmod{23} \Leftrightarrow a \equiv 2 \pmod{23}. \tag{6}$$

Tiếp theo, với $$n$$ là số nguyên dương tùy ý, ký hiệu $$r$$ và $$s$$ tương ứng là số dư của $$a_n$$ và $$a_{n+1}$$ trong phép chia cho $$8$$. Từ công thức xác định dãy $$(a_n)$$, ta có bảng sau:

| $$r$$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $$s$$ | 0 | 0 | 2 | 4 | 4 | 0 | 6 | 4 |

Từ bảng trên và tính tùy ý của $$n$$, suy ra $$s$$ là số chẵn với mọi $$n \ge 2$$. Do đó, $$a_n$$ là số chẵn với mọi $$n \ge 2$$. Vì vậy, từ bảng trên, ta có:

$$a_{2023} \equiv 4 \pmod{8} \Leftrightarrow a_2 \equiv 4 \pmod{8} \Leftrightarrow a \equiv 3,\, 4,\, \text{hoặc } 7 \pmod{8}. \tag{7}$$

Do $$\begin{cases} a \equiv 2 \pmod{11} \\ a \equiv 2 \pmod{23} \end{cases} \Leftrightarrow a \equiv 2 \pmod{253}$$, nên từ $$(3), (5), (6)$$ và $$(7)$$, suy ra $$a_{2023} \equiv 508 \pmod{2024}$$ khi và chỉ khi $$a$$ là nghiệm của một trong các hệ phương trình đồng dư sau:

$$\begin{cases} a \equiv 3 \pmod{8} \\ a \equiv 2 \pmod{253}, \end{cases} \qquad \begin{cases} a \equiv 4 \pmod{8} \\ a \equiv 2 \pmod{253}, \end{cases} \qquad \begin{cases} a \equiv 7 \pmod{8} \\ a \equiv 2 \pmod{253}. \end{cases}$$

Sử dụng định lý Trung Quốc về phần dư, lần lượt giải các hệ trên, ta được:

$$a \equiv 1267 \pmod{2024}, \qquad a \equiv 508 \pmod{2024}, \qquad a \equiv 255 \pmod{2024}.$$

Vậy, tất cả các số nguyên $$a$$ cần tìm theo yêu cầu đề bài là tất cả các số nguyên có số dư là $$255$$, hoặc $$508$$, hoặc $$1267$$ trong phép chia cho $$2024$$.

**Bình luận và Nhận xét**

1. Bài đã ra là một bài toán mộc mạc, chân phương, giúp người giải bài rèn luyện kỹ năng giải phương trình đồng dư bậc ba và phương trình đồng dư tuyến tính.
2. Tất cả các lời giải Tạp chí nhận được từ bạn đọc, rất tiếc, đều là các lời giải không đúng.

*Lưu Thị Thanh Hà*

---

## P750. *(Mức A)*

Một cuộc thi Olympic Toán học diễn ra hàng năm trong 2 ngày thi, mỗi ngày thi có 3 bài toán, mỗi bài toán có điểm tối đa là 7. Năm nay, cuộc thi này có sự tham gia của 40 đội tuyển (mỗi đội tuyển có ít nhất 1 học sinh). Thống kê điểm sau khi hoàn tất khâu chấm thi, ban giám khảo nhận thấy rằng số điểm các em đạt được là những số nguyên từ 14 đến 42. Chứng minh rằng ta có thể chọn ra một nhóm có ít nhất 9 em học sinh, sao cho với mỗi em trong nhóm, số học sinh cùng điểm với em đó lớn hơn số học sinh cùng đội tuyển với em đó.

**Lời giải** *(dựa theo ý giải của Đáp án do BBT cung cấp).*

Đánh số thứ tự các đội tuyển lần lượt bởi $$1, 2, \dots, 40$$. Ta gọi đội tuyển có số thứ tự $$k$$, $$k \in \{1; 2; \dots; 40\}$$, là đội tuyển $$k$$.

Với mỗi cặp số nguyên dương $$(m, k)$$, mà $$m \in \{14; 15; \dots; 42\}$$ và $$k \in \{1; 2; \dots; 40\}$$, ký hiệu $$x_{m, k}$$ là số học sinh đạt $$m$$ điểm của đội tuyển $$k$$.

Với mỗi $$m \in \{14; 15; \dots; 42\}$$, ký hiệu $$c_m$$ là số học sinh đạt $$m$$ điểm của tất cả 40 đội; và với mỗi $$k \in \{1; 2; \dots; 40\}$$, ký hiệu $$s_k$$ là số học sinh của đội tuyển $$k$$.

Theo giả thiết của bài ra, $$x_{m, k} \in \mathbb{N}$$ với mọi $$m \in \{14; 15; \dots; 42\}$$ và với mọi $$k \in \{1; 2; \dots; 40\}$$; $$c_m \in \mathbb{N}$$ với mọi $$m \in \{14; 15; \dots; 42\}$$; và $$s_k \in \mathbb{N}^*$$ với mọi $$k \in \{1; 2; \dots; 40\}$$.

Dễ thấy, điều phải chứng minh theo yêu cầu đề bài tương đương với việc tồn tại ít nhất 9 cặp $$(m, k)$$ đôi một phân biệt, $$m \in \{14; 15; \dots; 42\}$$ và $$k \in \{1; 2; \dots; 40\}$$, sao cho $$x_{m, k} \ge 1$$ và $$c_m > s_k$$. $$\tag{1}$$

Theo định nghĩa của $$x_{m, k}, c_m$$ và $$s_k$$, ta có:

$$c_m = \sum_{k=1}^{40} x_{m, k} \quad \forall m \in \{14; 15; \dots; 42\}, \tag{2}$$

$$s_k = \sum_{m=14}^{42} x_{m, k} \quad \forall k \in \{1; 2; \dots; 40\}. \tag{3}$$

Do $$x_{m, k} \in \mathbb{N}$$, nên từ $$(2)$$ suy ra $$c_m = 0 \Leftrightarrow x_{m, k} = 0\;\forall k \in \{1; 2; \dots; 40\}$$. Do đó, từ $$(3)$$ ta có:

$$s_k = \sum_{\substack{m=14 \\ c_m \ne 0}}^{42} x_{m, k} \quad \forall k \in \{1; 2; \dots; 40\}. \tag{4}$$

Do $$(2)$$ và $$(4)$$, nên

$$\begin{aligned} T &= \sum_{\substack{m=14 \\ c_m \ne 0}}^{42} \sum_{k=1}^{40} x_{m, k}\!\left(\frac{1}{s_k} - \frac{1}{c_m}\right) \\ &= \sum_{k=1}^{40} \frac{\sum\limits_{\substack{m=14 \\ c_m \ne 0}}^{42} x_{m, k}}{s_k} - \sum_{\substack{m=14 \\ c_m \ne 0}}^{42} \frac{\sum\limits_{k=1}^{40} x_{m, k}}{c_m} \\ &= \sum_{k=1}^{40} 1 - \sum_{\substack{m=14 \\ c_m \ne 0}}^{42} 1 \ge \sum_{k=1}^{40} 1 - \sum_{m=14}^{42} 1 = 11. \tag{5} \end{aligned}$$

Mà

$$x_{m, k}\!\left(\frac{1}{s_k} - \frac{1}{c_m}\right) < \frac{x_{m, k}}{s_k} \le 1,$$

với mọi $$k \in \{1; 2; \dots; 40\}$$ và với mọi $$m \in \{14; 15; \dots; 42\}$$ thỏa mãn $$c_m \ne 0$$; nên từ $$(5)$$ suy ra trong tổng $$T$$ phải có ít nhất 12 số hạng là số dương. Nghĩa là phải tồn tại ít nhất 12 cặp $$(m, k)$$ đôi một phân biệt, $$m \in \{14; 15; \dots; 42\}$$ và $$k \in \{1; 2; \dots; 40\}$$, sao cho $$x_{m, k} \ge 1$$ và $$c_m > s_k$$. Vì $$12 > 9$$ nên theo $$(1)$$, ta có điều phải chứng minh theo yêu cầu đề bài.

**Bình luận và Nhận xét**

1. Hiển nhiên thấy, các thông tin về số ngày thi, số bài toán thi trong mỗi ngày, và điểm tối đa cho mỗi bài toán thi là những thông tin có thể lược bỏ trong phát biểu của đề bài.
2. Cho tới thời điểm bản thảo vào Nhà in, Tạp chí vẫn chưa nhận được lời giải nào từ bạn đọc.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

### Khối THCS

- **Trường THCS Nguyễn Thái Bình**, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P741, P742, P744).
- **Trường TH&THCS Archimedes Đông Anh**, Tp. Hà Nội: *Ngô Minh Chấn* (lớp 9A3; P747).
- **Trường THCS Lê Văn Thiêm**, Tp. Hà Tĩnh, tỉnh Hà Tĩnh: *Nguyễn Thị Ánh Ngọc* (lớp 6A3; P741).
- **Trường THCS Lê Quý Đôn**, Quận 3, Tp. Hồ Chí Minh: *Nguyễn Chánh Thiện* (lớp 9/12; P741, P742, P744, P747).

### Khối THPT

- **Trường THPT chuyên Lê Quý Đôn**, tỉnh Bình Định: *Nguyễn Nguyên Thịnh* (lớp 10T; P747).
- **Trường THPT chuyên Nguyễn Quang Diệu**, tỉnh Đồng Tháp: *Đỗ Duy Quang* (lớp 12T1; P741, P742), *Huỳnh Ngọc Anh Thư* (lớp 10T2; P741, P742), *Nguyễn Thanh Anh Thư* (lớp 10T2; P742), *Võ Hải Yến* (lớp 11H; P741).
- **Trường THPT Chi Lăng**, tỉnh Gia Lai: *Phan Trần Ngọc Hải* (lớp 10A7; P742), *Nguyễn Như Ý* (lớp 10A7; P741).
- **Trường THPT chuyên Lê Hồng Phong**, tỉnh Nam Định: *Phạm Đức Minh* (lớp 10 Toán 2; P741, P742, P744, P747).
- **Trường THPT chuyên Lương Văn Chánh**, tỉnh Phú Yên: *Nguyễn Tấn Nguyên Chương* (lớp 11 Toán 1; P748), *Huỳnh Trần Gia Huy* (lớp 10 Toán 1; P747), *Đặng Kỳ Nam* (lớp 10 Toán 1; P741, P742), *Lê Phi Truyền* (lớp 11 Toán 1; P747).
- **Trường THPT chuyên Tiền Giang**, tỉnh Tiền Giang: *Võ Trần Tiến* (lớp 10 Toán 2; P741), *Lê Minh Thịnh* (lớp 12 Toán; P744).
- **Trường THPT chuyên Tự nhiên**, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 11A1 Toán; P742, P744, P747, P748).
