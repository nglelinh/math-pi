---
layout: pi_article
issue_slug: "tap2-so09"
volume: 2
issue: 9
year: 2018
slug: "dinh-ly-fermat-nho-phan-1"
section: "Giải toán cùng bạn"
title: "Định lý Fermat nhỏ (phần 1)"
author: "V. Senderov, A. Spivak"
pages: "19–24"
lang: vi
permalink: /pi/tap2-so09/dinh-ly-fermat-nho-phan-1/
---

*LTS. Bài viết "Định lý Fermat nhỏ", được đăng thành nhiều kỳ trên Tạp chí Pi, sẽ giúp bạn đọc tìm hiểu về một kết quả rất đẹp và có nhiều ứng dụng trong Toán học cũng như trong cuộc sống, cùng một số vấn đề trong Toán học có liên quan mật thiết đến nó.*

*Phần 1 của bài viết đăng dưới đây sẽ giúp các bạn học sinh phổ thông ôn tập, củng cố các kiến thức số học đã được học theo Chương trình môn Toán lớp 7 cấp Trung học cơ sở hiện hành. Từ đó, giúp các bạn làm quen với định lý Fermat nhỏ và một cách chứng minh định lý đó. Các giáo viên môn Toán bậc phổ thông có thể sử dụng bài này như một tài liệu tham khảo trong việc dẫn dắt học sinh đến định lý Fermat nhỏ và một chứng minh của định lý đó.*

*(Lê Huy phỏng dịch từ nguyên bản tiếng Nga, Tạp chí Kvant số 1 năm 2000)*

Định lý được Pierre de Fermat (1601 – 1665), cố vấn Nghị viện Toulouse (Pháp), tìm ra vào năm 1640, và vì thế nó có tên gọi là định lý Fermat nhỏ. Định lý được phát biểu như sau:

**Định lý Fermat nhỏ.** *Nếu $$p$$ là một số nguyên tố, và $$a$$ là một số nguyên, thì $$a^p - a$$ chia hết cho $$p$$.*

Thoạt nhìn, chắc bạn không thể hiểu vì sao một khẳng định được phát biểu khiêm tốn như trên lại quan trọng tới mức người ta buộc phải đưa vào chương trình giảng dạy Toán học trong nhà trường phổ thông. Bài viết này sẽ giúp các bạn tìm ra câu trả lời cho câu hỏi đó.

Chúng ta hãy bắt đầu từ những điều đơn giản, mà một học sinh lớp 7 hoàn toàn có thể hiểu được.

## 1. Các trường hợp riêng

Ta biết rằng, trong hai số nguyên liên tiếp, $$a$$ và $$a + 1$$, luôn có một số chẵn và một số lẻ. Vì thế, tích

$$a(a + 1) = a^2 + a$$

là một số chẵn, với mọi số nguyên $$a$$.

Ta còn có thể chứng minh số $$a^2 + a$$ chia hết cho 2, bằng cách xét hai trường hợp:

- Nếu $$a$$ là số chẵn thì $$a^2$$ cũng là số chẵn; mà tổng của hai số chẵn là một số chẵn, nên $$a^2 + a$$ là một số chẵn;
- Nếu $$a$$ là số lẻ thì $$a^2$$ cũng là số lẻ; mà tổng của hai số lẻ là một số chẵn, nên $$a^2 + a$$ là một số chẵn.

Người ta đã chứng minh như thế một tính chất tuyệt vời của đa thức $$a^2 + a$$: tất cả các giá trị của đa thức này tại các điểm nguyên đều là số chẵn.

Để ý rằng

$$a^2 - a = a(a - 1),$$

và $$a - 1, a$$ là hai số nguyên liên tiếp, bạn sẽ thấy trong trường hợp $$p = 2$$, định lý Fermat nhỏ là một dạng phát biểu khác của kết quả đã được chứng minh trên đây.

Bây giờ, ta xét đa thức $$a^3 - a$$. Dễ thấy, ta có

$$a^3 - a = a(a^2 - 1) = a(a - 1)(a + 1).$$

Như thế, $$a^3 - a$$ là tích của ba số nguyên liên tiếp: $$a - 1, a$$ và $$a + 1$$. Như trên ta đã biết, tích này là một số chẵn. Hơn thế, vì trong ba số nguyên liên tiếp luôn có một số chia hết cho 3, nên tích đó chia hết cho 3 (và do đó, thậm chí chia hết cho 6).

**Bài tập 1.** Chứng minh rằng với mọi số nguyên $$a$$, tổng $$a^3 + 5a$$ chia hết cho 6.

Đa thức $$a^4 - a$$, tại $$a = 2$$ và $$a = 3$$, nhận các giá trị

$$2^4 - 2 = 14 \quad \text{và} \quad 3^4 - 3 = 78.$$

Các số trên đều là số chẵn, nhưng chúng không có ước số chung nào khác ngoài 2 (và 1); vì thế, không thể có $$a^4 - a$$ chia hết cho 4, với mọi số nguyên $$a$$. Định lý Fermat nhỏ không còn đúng, khi $$p = 4$$? Ồ không! 4 là hợp số, mà định lý Fermat nhỏ chỉ nói về các đa thức $$a^p - a$$, với $$p$$ là số nguyên tố. Bạn nhớ nhé!

Giả sử $$p = 5$$. Chúng ta hãy cùng tính giá trị của đa thức $$a^5 - a$$ tại một số điểm nguyên $$a$$ (tức, tại một số giá trị nguyên của $$a$$ – ND).

Tại $$a = \pm 1$$ và tại $$a = 0$$, đa thức nhận giá trị bằng 0. Tiếp theo, ta có:

$$2^5 - 2 = 30, \quad 3^5 - 3 = 240, \quad 4^5 - 4 = 1020, \quad 5^5 - 5 = 3120, \quad 6^5 - 6 = 7770, \dots$$

Ta thấy, tất cả các giá trị tính được đều chia hết cho 30. Điều này dẫn ta đến giả thuyết $$a^5 - a$$ chia hết cho 30, với mọi số nguyên $$a$$.

Vì $$30 = 2 \cdot 3 \cdot 5$$ nên để chứng minh giả thuyết nêu trên, ta cần chứng minh ba điều sau:

- $$a^5 - a$$ chia hết cho 2;
- $$a^5 - a$$ chia hết cho 3;
- $$a^5 - a$$ chia hết cho 5.

Điều thứ nhất là hiển nhiên, vì $$a^5$$ và $$a$$ hoặc cùng là số lẻ, hoặc cùng là số chẵn. Việc chứng minh điều thứ hai cũng không khó khăn gì, vì

$$a^5 - a = a(a^4 - 1) = a(a^2 - 1)(a^2 + 1) = (a - 1)a(a + 1)(a^2 + 1),$$

và tích của ba số nguyên liên tiếp chia hết cho 3.

Việc chứng minh điều thứ ba đã không còn đơn giản như thế. Tuy ta biết rằng, trong năm số nguyên liên tiếp luôn có một số chia hết cho 5, và vì thế, tích

$$(a - 2)(a - 1)a(a + 1)(a + 2)$$

chia hết cho 5; nhưng

$$a^2 + 1 \neq (a - 2)(a + 2).$$

Vậy phải làm sao?

Cách chân phương nhất là lần lượt xét tất cả các số dư có thể trong phép chia cho 5: số nguyên $$a$$, khi chia cho 5, sẽ cho số dư là 0, 1, 2, 3 hoặc 4. Nếu số dư là 0 thì thừa số thứ hai trong tích $$(a - 1)a(a + 1)(a^2 + 1)$$ sẽ chia hết cho 5; nếu số dư là 1 hoặc 4 thì thừa số thứ nhất hoặc thứ ba trong tích trên chia hết cho 5. Nếu số dư là 2 hoặc 3 thì thừa số thứ tư của tích đó sẽ chia hết cho 5. (Nếu bạn chưa thành thạo trong việc xử lý các số dư, chúng tôi giải thích rõ hơn cho bạn thế này: nếu $$a = 5b + 2$$, nghĩa là $$a$$ chia 5 dư 2, thì

$$a^2 + 1 = (5b + 2)^2 + 1 = 5(5b^2 + 4b + 1).$$

Và bạn có thể xét tương tự như thế cho trường hợp $$a = 5b + 3$$.)

Ngoài cách nêu trên, ta còn có cách khác như sau: vì

$$a^2 + 1 = (a - 2)(a + 2) + 5,$$

nên nếu chỉ quan tâm đến số dư trong phép chia cho 5, ta có thể thay $$a^2 + 1$$ bởi $$(a - 2)(a + 2)$$. Diễn đạt điều vừa nêu bằng công thức, ta viết:

$$a^2 + 1 \equiv (a - 2)(a + 2) \pmod 5.$$

Ký hiệu "$$\equiv$$" (đọc là: đồng dư) được nhà toán học C. F. Gauss đề xuất vào năm 1801. Theo định nghĩa, $$a$$ đồng dư $$b$$ theo modulo $$n$$, nếu $$a - b$$ chia hết cho $$n$$, nghĩa là $$a - b = kn$$, với $$k$$ là một số nguyên. Ký hiệu

$$a \equiv b \pmod n$$

đã tỏ ra đắc dụng, vì các tính chất của đồng dư rất giống với các tính chất của các đẳng thức thông thường. Ta *có thể cộng các đồng dư*: nếu $$a \equiv b \pmod n$$ và $$c \equiv d \pmod n$$ thì

$$a + c \equiv b + d \pmod n.$$

Thật vậy, theo định nghĩa, ta có

$$a = b + kn \quad \text{và} \quad c = d + ln,$$

với $$k, l$$ là các số nguyên. Do đó

$$a + c = (b + kn) + (d + ln) = b + d + (k + l)n,$$

là điều phải chứng minh.

Tương tự, các công thức

$$a - c = (b + kn) - (d + ln) = b - d + (k - l)n,$$

$$ac = (b + kn)(d + ln) = bd + knd + bln + kln^2 = bd + (kd + bl + kln)n$$

cho phép khẳng định rằng, *có thể trừ và nhân các đồng dư*. Và một khi đã có thể nhân thì ta cũng có thể nâng lên lũy thừa: nếu $$a \equiv b \pmod n$$ thì với mọi số nguyên dương $$m$$, ta có

$$a^m \equiv b^m \pmod n.$$

Tuy nhiên, *cần thận trọng khi chia hai vế của các đồng dư*:

$$6 \equiv 36 \pmod{10},$$

nhưng $$1 \not\equiv 6 \pmod{10}$$.

### Các bài tập

**2.** Giải phương trình đồng dư

$$3x \equiv 11 \pmod{101}.$$

*(Nghĩa là, tìm tất cả các số nguyên $$x$$ sao cho $$3x \equiv 11 \pmod{101}$$).*

**3.** Giải phương trình đồng dư $$14x \equiv 0 \pmod{12}$$.

**4.** Giả sử $$k$$ là một số nguyên khác 0. Chứng minh rằng:
1) Nếu $$ka \equiv kb \pmod{kn}$$ thì $$a \equiv b \pmod n$$.
2) Nếu $$ka \equiv kb \pmod n$$, và các số $$k, n$$ nguyên tố cùng nhau, thì $$a \equiv b \pmod n$$.

Chúng ta tiếp tục tìm hiểu các đa thức có dạng $$a^p - a$$: ta sẽ chứng minh rằng với mọi số nguyên $$a$$, $$a^7 - a$$ chia hết cho 7. Như mọi khi, bạn có thể xét tất cả 7 số dư có thể trong phép chia $$a$$ cho 7:

$$0^7 - 0 = 0, \quad 1^7 - 1 = 0, \quad 2^7 - 2 = 126 = 7 \cdot 18, \quad \dots, \quad 6^7 - 6 = 279930 = 7 \cdot 39990.$$

Cách làm "hùng hục", bất cần suy xét, như trên sẽ chẳng bao giờ có thể giúp chúng ta tìm ra được điều gì thú vị trong học tập. Vì thế, tốt hơn, hãy xét phân tích ra thừa số của đa thức $$a^7 - a$$:

$$a^7 - a = a(a^6 - 1) = a(a^3 - 1)(a^3 + 1) = a(a - 1)(a^2 + a + 1)(a + 1)(a^2 - a + 1).$$

Vì

$$a^2 + a + 1 = (a^2 + a - 6) + 7 \equiv a^2 + a - 6 = (a - 2)(a + 3) \pmod 7$$

và

$$a^2 - a + 1 = (a^2 - a - 6) + 7 \equiv a^2 - a - 6 = (a + 2)(a - 3) \pmod 7$$

nên

$$a^7 - a \equiv a(a - 1)(a - 2)(a + 3)(a + 1)(a + 2)(a - 3) \pmod 7.$$

Tích của bảy số nguyên liên tiếp là một số chia hết cho 7 nên ta có điều cần chứng minh.

**Bài tập 5.** Chứng minh rằng:
1) Ước số chung lớn nhất của tất cả các số có dạng $$a^7 - a$$ bằng 42;
2) Ước số chung lớn nhất của tất cả các số có dạng $$a^9 - a$$ bằng 30. (Hãy để ý: 30 không chia hết cho 9, và điều này hoàn toàn phù hợp với định lý Fermat nhỏ, vì 9 không phải là số nguyên tố, mà là hợp số).

Bây giờ, ta sẽ xét số $$p = 11$$. Hiển nhiên có:

$$a^{11} - a = a(a^{10} - 1) = a(a^5 - 1)(a^5 + 1) = a(a - 1)(a^4 + a^3 + a^2 + a + 1) \times (a + 1)(a^4 - a^3 + a^2 - a + 1).$$

Không hẳn đơn giản để có thể đoán được cần làm gì tiếp theo. Nhưng dầu sao, ta vẫn còn khả năng kiểm tra lần lượt tất cả 11 số dư có thể. Nếu thực hiện điều này thì thực hiện xong bạn sẽ thấy, các giá trị của đa thức

$$a^4 + a^3 + a^2 + a + 1$$

chia hết cho 11, khi $$a \equiv 3, 4, 5$$ hoặc $$9 \pmod{11}$$; còn các giá trị của đa thức

$$a^4 - a^3 + a^2 - a + 1$$

chia hết cho 11, khi $$a \equiv 2, 6, 7$$ hoặc $$8 \pmod{11}$$.

Trong khi đó, nếu phá ngoặc ở tích

$$(a - 3)(a - 4)(a - 5)(a - 9),$$

bạn sẽ được

$$(a^2 - 7a + 12)(a^2 - 14a + 45) \equiv (a^2 + 4a + 1)(a^2 - 3a + 1) = a^4 + a^3 - 10a^2 + a + 1 \equiv a^4 + a^3 + a^2 + a + 1 \pmod{11}.$$

Bằng cách tương tự, bạn sẽ chứng minh được rằng

$$(a - 2)(a - 6)(a - 7)(a - 8) \equiv a^4 - a^3 + a^2 - a + 1 \pmod{11}.$$

Tiếp theo là gì? Với $$p = 13$$, nếu xử lý bằng phương pháp đã trình bày ở trên, ta sẽ phải nâng lên lũy thừa 12 các số nguyên từ 1 đến 12, hoặc sẽ phải phá các ngoặc trong tích của 13 thừa số: $$a - 6, a - 5, \dots, a + 5, a + 6$$. Thật chẳng dễ chịu chút nào, khi phải làm những điều như vậy, ngay cả khi chỉ hạn chế trong việc nâng lên lũy thừa 12 các số từ 1 đến 6, hoặc phải tính tích của "chỉ có" sáu thừa số:

$$(a^2 - 1)(a^2 - 4)(a^2 - 9)(a^2 - 16)(a^2 - 25)(a^2 - 36).$$

Giá trị của $$p$$ càng lớn thì số các khả năng phải xét càng nhiều. Vì thế, chúng ta sẽ dừng việc xem xét các trường hợp riêng tại đây, và chuyển sang tìm hiểu cách chứng minh định lý Fermat nhỏ trong trường hợp tổng quát.

### Các bài tập

**6.** Chứng minh rằng:
1) Tích của bốn số nguyên liên tiếp tùy ý chia hết cho 24.
2) Tích của năm số nguyên liên tiếp tùy ý chia hết cho 120.
3) Với mọi số nguyên $$a$$, $$a^5 - 5a^3 + 4a$$ chia hết cho 120.

**7.** Chứng minh rằng với mọi số nguyên dương $$a$$, số $$a^5$$ và số $$a$$ có cùng chữ số tận cùng trong biểu diễn thập phân của chúng.

**8.** Cho $$m$$ và $$n$$ là các số nguyên. Chứng minh rằng $$m^5 n - mn^5$$ chia hết cho 30.

**9.** Chứng minh rằng nếu số nguyên $$k$$ không chia hết cho 2, 3 và 5 thì $$k^4 - 1$$ chia hết cho 240.

**10.** Chứng minh rằng $$2222^{5555} + 5555^{2222}$$ chia hết cho 7.

**11.** Tìm số dư trong phép chia

$$(13^{14} + 15^{16})^{17} + 18^{19^{20}}$$

cho 7.

**12.** Chứng minh rằng $$11^{10} - 1$$ chia hết cho 100.

**13.** Tìm tất cả các số nguyên $$a$$ sao cho biểu diễn thập phân của số $$a^{10} + 1$$ có chữ số tận cùng là 0.

**14.** Chứng minh rằng với mọi số nguyên $$a$$, chữ số tận cùng trong biểu diễn thập phân của số $$a^{100} + 1$$ khác 0.

**15.** Cho số nguyên dương chẵn $$n$$. Tìm ước số chung lớn nhất của tất cả các số có dạng $$a^n - a$$, với $$a$$ là một số nguyên.

**16.** Cho số nguyên $$n > 1$$. Chứng minh rằng ước số chung lớn nhất của tất cả các số có dạng $$a^n - a$$, với $$a$$ là một số nguyên, bằng ước số chung lớn nhất của tất cả các số $$a^n - a$$, với $$a = 1, 2, 3, \dots, 2^n$$. *(Hãy lưu ý: từ đó sẽ suy ra được rằng, ước số chung lớn nhất của tất cả các số có dạng $$a^n - a$$, với $$a$$ là một số nguyên, bằng ước số chung lớn nhất của tất cả các số có dạng đó, với $$a$$ là số nguyên dương.)*

## 2. Trường hợp tổng quát

Xét số nguyên tố $$p$$ tùy ý.

Chúng ta sẽ viết tất cả các số $$1, 2, \dots, p - 1$$ thành một hàng ngang, rồi nhân mỗi số với số nguyên dương $$a$$, không là bội của $$p$$, và xét số dư của các số đó trong phép chia cho $$p$$. Chẳng hạn, với $$p = 19$$ và $$a = 4$$, ta sẽ có Bảng 1 dưới đây:

| $$r$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$4r$$ | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 | 64 | 68 | 72 |
| $$4r \pmod{19}$$ | 4 | 8 | 12 | 16 | 1 | 5 | 9 | 13 | 17 | 2 | 6 | 10 | 14 | 18 | 3 | 7 | 11 | 15 |

*Bảng 1*

Quan sát Bảng 1, bạn sẽ thấy, tất cả các số nằm ở hàng cuối cùng cũng chính là các số nằm ở hàng đầu tiên, được viết theo một thứ tự khác!

Bạn có thể lập thêm một số bảng khác, ứng với các giá trị $$p$$ và $$a$$ khác, và bạn sẽ thấy các bảng lập được cũng có tính chất tương tự tính chất nêu trên của Bảng 1. Điều này dẫn ta đến ý nghĩ, phải chăng *với mọi số nguyên tố $$p$$ và với mọi số nguyên $$a$$, không là bội của $$p$$, các số ở hàng cuối cùng của bảng lập được cũng chính là các số ở hàng đầu tiên, có thể, được viết theo một thứ tự khác?*

Nào, chúng ta hãy cùng suy xét.

Trước hết, nhận thấy rằng, ở hàng cuối cùng không thể có số 0, vì tích của hai số, mà mỗi số đều không là bội của số nguyên tố $$p$$, không thể là một số chia hết cho $$p$$.

Tiếp theo, chúng ta thấy, các số ở hàng cuối cùng phải đôi một khác nhau, vì nếu ngược lại, có hai số $$r_1 \cdot a$$ và $$r_2 \cdot a$$ có cùng số dư trong phép chia cho $$p$$, thì sẽ có hiệu

$$r_1 \cdot a - r_2 \cdot a = (r_1 - r_2) a$$

chia hết cho $$p$$, là điều không thể, do $$r_1 - r_2$$ không chia hết cho $$p$$.

Hai nhận xét trên đây hiển nhiên cho thấy điều "phải chăng" nêu trên là một khẳng định đúng: tất cả các số dư khác 0 trong phép chia cho $$p$$ phải xuất hiện ở dòng cuối cùng của bảng lập được, mỗi số xuất hiện đúng một lần.

### Các bài tập

**17.** Hỏi có tồn tại hay không số nguyên dương $$n$$ sao cho biểu diễn thập phân của số $$1999n$$ tận cùng bởi $$987654321$$?

**18.** Chứng minh rằng nếu số nguyên $$k$$ nguyên tố cùng nhau với số nguyên dương $$n$$ thì tồn tại số nguyên dương $$x$$, sao cho $$kx - 1$$ chia hết cho $$n$$.

**19.** Chứng minh rằng nếu hai số nguyên $$a$$ và $$b$$ nguyên tố cùng nhau thì bất kỳ số nguyên $$c$$ nào cũng có thể được biểu diễn dưới dạng

$$c = ax + by,$$

với $$x$$ và $$y$$ là các số nguyên.

Nhắc lại rằng, định lý Fermat nhỏ khẳng định: *với mọi số nguyên $$a$$ và với mọi số nguyên tố $$p$$, số*

$$a^p - a = a(a^{p-1} - 1)$$

*chia hết cho $$p$$.*

Điều nêu trên cho thấy, đối với các số nguyên $$a$$ không chia hết cho $$p$$, có thể phát biểu định lý Fermat nhỏ như sau:

**Định lý 1.** *Nếu số nguyên $$a$$ không chia hết cho số nguyên tố $$p$$ thì $$a^{p-1}$$ sẽ cho số dư bằng 1 trong phép chia cho $$p$$.*

*Chứng minh.* Vì các số dư trong phép chia cho $$p$$ của các số $$a, 2a, \dots, (p - 1)a$$, xét về tổng thể (tức, không nhất thiết phải theo thứ tự tương ứng), là các số: $$1, 2, \dots, p - 1$$, nên ta có:

$$a \cdot 2a \cdot 3a \cdots (p - 1)a \equiv 1 \cdot 2 \cdot 3 \cdots (p - 1) \pmod p;$$

do đó

$$a^{p-1} \cdot (p - 1)! \equiv (p - 1)! \pmod p.$$

Chia cả hai vế cho $$(p - 1)!$$, ta được

$$a^{p-1} \equiv 1 \pmod p.$$

Nếu bạn chưa giải bài tập 4 ý 2) ở trên, và do đó, chưa biết vì sao có thể chia hai vế của một đồng dư (cho một số, nguyên tố cùng nhau với modulo), thì bạn có thể lập luận như sau: vì tích

$$(a^{p-1} - 1) \cdot (p - 1)!$$

chia hết cho $$p$$, mà $$(p - 1)!$$ không chia hết cho $$p$$ nên $$a^{p-1} - 1$$ chia hết cho $$p$$.

### Các bài tập

**20.** Hãy tìm số dư trong phép chia số $$3^{2000}$$ cho 43.

**21.** Chứng minh rằng nếu số nguyên $$a$$ không chia hết cho 17 thì cả hai số $$a^8 - 1$$ và $$a^8 + 1$$ đều chia hết cho 17. *(Lưu ý: một trong hai số $$a^8 - 1$$ và $$a^8 + 1$$ chia hết cho 17.)*

**22.** Chứng minh rằng với mọi số nguyên $$m$$ và $$n$$, $$m^{61} n - mn^{61}$$ chia hết cho $$56786730$$.

**23.** Tìm tất cả các số nguyên tố $$p$$ sao cho $$5^{p^2} + 1$$ chia hết cho $$p$$.

**24.** Cho số nguyên tố $$p \neq 2$$. Chứng minh rằng $$7^p - 5^p - 2$$ chia hết cho $$6p$$.

**25.** Chứng minh rằng nếu $$p$$ là số nguyên tố thì tổng

$$1^{p-1} + 2^{p-1} + \dots + (p - 1)^{p-1}$$

sẽ có số dư bằng $$p - 1$$, trong phép chia cho $$p$$.

**26.** Cho một số có sáu chữ số chia hết cho 7. Xóa chữ số đầu tiên, đồng thời, ghi chữ số vừa xóa vào sau chữ số cuối cùng của số đó. Chứng minh rằng số nhận được cũng chia hết cho 7. (Ví dụ, từ các số chia hết cho 7 như 632387 và 200004, bằng cách đã nêu, ta sẽ nhận được các số 323876 và 42, cũng là các số chia hết cho 7.)

**27.** Cho số nguyên tố $$p$$, khác 2, 3 và 5. Chứng minh rằng số, nhận được bằng cách ghi liên tiếp $$p - 1$$ chữ số 1, chia hết cho $$p$$. (Ví dụ, 111111 chia hết cho 7.)

**28.** Chứng minh rằng với $$p$$ là số nguyên tố tùy ý, số $$11\dots 1122\dots 22\dots 99\dots 99$$, gồm $$9p$$ chữ số (khởi đầu là $$p$$ chữ số 1, sau đó là $$p$$ chữ số 2, tiếp theo là $$p$$ chữ số 3, ..., và cuối cùng là $$p$$ chữ số 9), có cùng số dư với số $$123456789$$, trong phép chia cho $$p$$.

*(còn tiếp)*
