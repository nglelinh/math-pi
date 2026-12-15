---
layout: pi_article
issue_slug: "tap6-so12"
volume: 6
issue: "12"
year: 2022
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "44–45"
lang: vi
permalink: /pi/tap6-so12/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày lời giải của các bài toán trong kỳ thi Olympic Toán thành phố Kiev (Ukraina), năm 2022, đăng trong số báo 8/2022.

**OC19.** Viết phân số $$\frac{1}{2021}$$ thành hiệu của hai phân số tối giản có mẫu số nhỏ hơn.

*Lời giải.* Chú ý rằng $$2021$$ là tích của hai số nguyên tố: $$2021 = 43 \times 47$$.

Ta cần tìm $$a, b$$ để $$\frac{a}{43} - \frac{b}{47} = \frac{1}{2021}$$. Điều này tương đương với $$47a - 43b = 1$$. Như vậy $$47a \equiv 1 \pmod{43}$$, hay $$4a \equiv 1 \pmod{43}$$. Dễ thấy ngay rằng giá trị $$a = 11$$ thỏa mãn. Giá trị tương ứng của $$b$$ là $$12$$. Ta có

$$\frac{11}{43} - \frac{12}{47} = \frac{1}{2021}.$$

Bằng cách tương tự ta cũng tìm được một cách viết khác:

$$\frac{35}{47} - \frac{32}{43} = \frac{1}{2021}.$$

---

**OC20.** Có $$n$$ tấm thẻ, trên đó viết lần lượt các số thực (không nhất thiết phân biệt): $$a_1, a_2, \dots, a_n$$. Xét tất cả $$2^n - 1$$ cách chọn ra một tập khác rỗng các tấm thẻ và tính tổng các số trên mỗi tập thẻ đã chọn. Hỏi trong số $$2^n - 1$$ tổng nhận được có thể có nhiều nhất bao nhiêu số bằng $$1$$?

*Ví dụ:* với 3 tấm thẻ có số $$-1, 2, 2$$, thì các tổng thu được là $$4, 3, 2, 2, 1, 1, -1$$. Do đó có hai tổng bằng $$1$$.

*Lời giải.* Trường hợp cả $$n$$ số trên thẻ đều bằng 0 thì không có tổng nào bằng 1. Ta chỉ cần xét trường hợp có một số, giả sử là $$a_1$$ khác 0. Ta có thể chia tất cả $$2^n$$ tập con của tập $$n$$ tấm thẻ thành $$2^{n-1}$$ cặp bằng cách ghép một tập $$A$$ không chứa thẻ $$a_1$$ với tập $$A \cup \{\text{thẻ chứa } a_1\}$$. Do trong mỗi cặp hai tổng nhận được có chênh lệch bằng $$a_1$$ nên chỉ có nhiều nhất một tập có tổng bằng 1 (quy ước tập rỗng có tổng bằng 0).

Như vậy trong mọi trường hợp đều có không quá $$2^{n-1}$$ tổng bằng 1. Ta dễ dàng chỉ ra ví dụ có đúng $$2^{n-1}$$ tổng bằng 1: có 1 tấm thẻ ghi số 1, các tấm thẻ khác đều ghi số 0. Như vậy có thể có nhiều nhất là $$2^{n-1}$$ tổng bằng 1.

---

**OC21.** Trong tam giác $$ABC$$, đường trung tuyến $$BM$$ bằng một nửa cạnh $$BC$$. Chứng minh rằng $$\angle ABM = \angle BCA + \angle BAC$$.

![Hình minh họa bài OC21](/public/pi/tap6-so12/figures/fig-10-oc21.svg)

*Lời giải.* Gọi $$N$$ là trung điểm $$BC$$, ta nối đường trung bình $$MN$$. Khi đó ta có hai góc so le trong bằng nhau:

$$\angle ABM = \angle BMN. \qquad (1)$$

Từ giả thiết ta có $$BM = BN$$ nên tam giác $$BMN$$ cân tại $$B$$. Như vậy

$$\angle BMN = \angle BNM. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$ ta nhận được

$$\angle ABM = \angle BNM. \qquad (3)$$

Mặt khác ta cũng có hai góc đồng vị bằng nhau: $$\angle BAC = \angle NMC$$. Do đó

$$\angle BNM = \angle NCM + \angle NMC = \angle BCA + \angle BAC. \qquad (4)$$

Từ $$(3)$$ và $$(4)$$ ta có đẳng thức cần chứng minh.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc các bài toán trong kỳ thi Olympic Toán học vùng Cáp-ca năm 2022 (Caucasus Math Olympiad). Các bài toán này phù hợp với trình độ học sinh lớp 8 – 9.

**OC28.** Cho trước các số nguyên dương $$a, b, c$$. Biết rằng $$\frac{c}{b} = \frac{b}{a}$$, và $$b^2 - a - c + 1$$ là số nguyên tố. Chứng minh rằng $$\frac{a}{2}$$ và $$\frac{c}{2}$$ là các số chính phương.

**OC29.** Cho hình bình hành $$ABCD$$, các điểm $$E$$ và $$F$$ lần lượt nằm trên các đoạn $$AD$$ và $$CD$$ sao cho $$\angle BCE = \angle BAF$$. Các điểm $$K$$ và $$L$$ lần lượt nằm trên các đoạn $$AD$$ và $$CD$$ sao cho $$AK = ED$$ và $$CL = FD$$. Chứng minh rằng $$\angle BKD = \angle BLD$$.

**OC30.** Peter viết ra 21 số nguyên dương đôi một phân biệt, mỗi số không lớn hơn $$10^6$$. Đối với mỗi cặp số $$(a, b)$$ được Peter viết ra, Nick viết số

$$F(a, b) = a + b - \gcd(a, b)$$

trên mảnh giấy của mình (ở đây $$\gcd$$ ký hiệu ước chung lớn nhất).

Chứng minh rằng một trong những số mà Nick viết khác với tất cả những số mà Peter viết.

---

## Lời giải, đáp án

### Đố vui

Khối pho mát $$1 \times 1 \times 1$$ ở giữa có tất cả sáu mặt và mỗi mặt phải được tạo ra từ một lần cắt nào đó. Hơn nữa, chú ý rằng không thể dùng một lần cắt để làm lộ ra hai hay nhiều hơn những mặt này. Vì vậy, cần ít nhất 6 lần cắt. Cuối cùng, với 6 lần cắt, ta có thể tạo ra 27 miếng pho mát như yêu cầu bằng cách cắt song song với các mặt của khối lập phương.

![Khối pho mát 3x3x3](/public/pi/tap6-so12/figures/fig-10-cheese.svg)

*Đáp số:* 6 lần cắt.

### Hòn đảo kỳ lạ

Xuân Phong luôn có cách để biết chính xác tuổi của mỗi người ngồi xung quanh bàn, từ đó biết được người ngồi cạnh anh ta nói thật (đến từ tộc Tutu) hay nói dối (đến từ tộc Titi). Cách xác định tuổi như sau.

Ta chọn ra người dân cần xác định tuổi. Đặt tên anh ta, giả sử là Toto. Ta sẽ gán cho mỗi người ngồi xung quanh bàn một trong hai màu: xanh và đỏ (một cách tưởng tượng) như sau: bắt đầu gán cho Toto màu đỏ, sau đó cứ cách một người ta lại gán cho màu đỏ, những người còn lại gán cho màu xanh. Như vậy các màu xanh đỏ được ngồi xen kẽ quanh bàn, còn bản thân Toto được gán màu đỏ. *(Xem tiếp trang 25.)*
