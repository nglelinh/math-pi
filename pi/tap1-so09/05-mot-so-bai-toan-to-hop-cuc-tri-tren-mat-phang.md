---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: mot-so-bai-toan-to-hop-cuc-tri-tren-mat-phang
section: "Giải toán cùng bạn"
title: "Một số bài toán tổ hợp cực trị trên mặt phẳng"
author: "Đỗ Thị Thu Thảo"
pages: "20–25"
lang: vi
permalink: /pi/tap1-so09/mot-so-bai-toan-to-hop-cuc-tri-tren-mat-phang/
---

*Học viện công nghệ Massachusetts, Hoa Kỳ. Email: thaodo@mit.edu*

## Giới thiệu

Hình phẳng là một lĩnh vực được nhiều bạn học sinh phổ thông yêu thích. Tuy nhiên lên đại học thì các bạn thấy rất ít sự xuất hiện của hình phẳng. Hình học cao cấp nếu không phải vô cùng trừu tượng như hình học đại số, hình tôpô thì cũng đầy rẫy tính toán như hình học giải tích. Có những lĩnh vực bớt trừu tượng hơn như bài toán xếp cam, hình học lồi, vân vân, nhưng đa số các bài toán này chỉ khó khi ở không gian nhiều chiều. Liệu có còn ai đang nghiên cứu về những bài toán hình học trên mặt phẳng (không gian hai chiều) chăng?

Câu trả lời là có. Vào những thập niên 1970s, Paul Erdős và George Purdy đã đặt ra nhiều câu hỏi thú vị trong lĩnh vực hình học cực trị. Những câu hỏi này nghe qua có vẻ rất ngây ngô đơn giản, nhưng hóa ra lại không hề đơn giản chút nào. Trong suốt mấy thập kỉ qua, có rất nhiều nhà toán học đã tham gia giải quyết những bài toán này. Nhiều kết quả toán học đẹp, nhiều phương pháp hay đã được sáng tạo ra. Những kết quả này, sau khi có sự phát triển của máy tính, đã giúp ích không nhỏ vào ngành hình học tính toán (computational geometry), giúp giải quyết nhiều vấn đề trong thực tế. Đến nay nhiều câu hỏi vẫn là những bài toán mở và là đề tài nghiên cứu của nhiều nhà toán học trên thế giới. Trong bài viết này, tôi xin được trích lại một vài bài toán thú vị đó. Sau đó, tôi sẽ giới thiệu một số công cụ trong hình học liên thuộc (incidence geometry) để bước đầu giải quyết những bài toán này.

## Một số bài toán tổ hợp cực trị trên mặt phẳng

Các bài toán sau đây thường bắt đầu bằng việc cho $$n$$ điểm trên mặt phẳng, và yêu cầu tìm cực trị của một đại lượng hình học nào đó, như là số khoảng cách bằng nhau, số tam giác có cùng diện tích, vân vân. Ở đây giá trị cực trị sẽ là một hàm theo biến $$n$$, và ta chỉ quan tâm đến mức độ tăng trưởng của đại lượng này khi $$n$$ tiến dần đến vô cùng.

Để thể hiện điều này, ta sẽ dùng những kí hiệu sau: cho hai hàm $$f, g \colon \mathbb{N} \to \mathbb{R}$$, ta viết

- $$f(n) \lesssim g(n)$$ (hoặc $$f(n) = O(g(n))$$) nếu tồn tại $$c > 0$$ và $$N_0$$ sao cho $$f(n) \le cg(n)$$ $$\forall n > N_0$$.
- $$f(n) \gtrsim g(n)$$ (hoặc $$f(n) = \Omega(g(n))$$) nếu tồn tại $$c > 0$$ và $$N_0$$ sao cho $$f(n) \ge cg(n)$$ $$\forall n > N_0$$.
- $$f(n) \sim g(n)$$ (hoặc $$f(n) = \theta(g(n))$$) nếu $$f(n) \lesssim g(n)$$ và $$f(n) \gtrsim g(n)$$.

Ví dụ $$n^2 + n \lesssim n^3$$, $$n^{3/2} \gtrsim n\log n$$ và $$e^n + n \sim 2e^n - n^{100}$$.

### Một số bài toán về khoảng cách

Chúng ta bắt đầu với hai bài toán rất nổi tiếng của Erdős trích từ [4] (1946): bài toán khoảng cách đơn vị (unit distance problem) và khoảng cách phân biệt (distinct distance problem).

**Bài toán 1.** Cho $$n$$ điểm trên mặt phẳng, hỏi có tối đa bao nhiêu cặp điểm có khoảng cách bằng một (gọi số tối đa này là $$f_1(n)$$)? có tối thiểu bao nhiêu khoảng cách khác nhau (gọi số tối thiểu này là $$f_2(n)$$)?

Nếu chọn $$n$$ điểm nguyên liên tiếp trên đường thẳng $$Ox$$ (trục hoành), ta dễ thấy có $$n - 1$$ cặp điểm có khoảng cách $$1$$ và có $$n - 1$$ khoảng cách khác nhau, do đó $$f_1(n) \gtrsim n$$ và $$f_2(n) \lesssim n$$. Tuy nhiên, ví dụ này chưa phải là tốt nhất. Erdős [4] chỉ ra rằng nếu đặt các điểm này vào một bảng nguyên $$\lfloor\sqrt{n}\rfloor \times \lfloor\sqrt{n}\rfloor$$ và chỉnh lại tỉ lệ thích hợp thì sẽ thu được $$\sim n\sqrt{\log n}$$ khoảng cách một và số khoảng cách khác nhau chỉ có $$\sim \frac{n}{\sqrt{\log n}}$$. Do đó ta có $$f_1(n) \gtrsim n\sqrt{n}$$ (hay $$n^{1 + c/\log\log n}$$) và $$f_2(n) \lesssim \frac{n}{\sqrt{\log n}}$$.

**Bài tập 2.** Chứng minh kết quả vừa nêu: trong một bảng nguyên $$\lfloor\sqrt{n}\rfloor \times \lfloor\sqrt{n}\rfloor$$ tồn tại một khoảng cách xuất hiện $$\sim n\sqrt{\log n}$$ lần và số khoảng cách khác nhau được tạo ra là $$\sim \frac{n}{\sqrt{\log n}}$$. *(Gợi ý: dùng lý thuyết số chỉ ra có một số nguyên được biểu diễn thành tổng hai số chính phương theo nhiều cách khác nhau).*

Erdős dự đoán rằng đây chính là đáp án $$f_1(n) \sim n\sqrt{\log n}$$ và $$f_2(n) \sim \frac{n}{\sqrt{\log n}}$$. Hai giả thuyết này đã thu hút được sự chú ý của nhiều nhà toán học trên khắp thế giới. Tuy nhiên, với bài toán khoảng cách đơn vị, cho tới nay người ta mới chứng minh được $$f_1(n) \lesssim n^{4/3}$$. Cách đây vài năm, kết quả tốt nhất cho bài toán khoảng cách phân biệt cũng còn rất xa với giả thuyết của Erdős $$f_2(n) \gtrsim n^{2/3}$$. Chúng ta sẽ chứng minh hai kết quả này ở phần tiếp theo của bài báo.

Vào năm 2015, Guth và Katz [5], hai nhà toán học người Mỹ, đã tạo ra một bước đột phá khi chứng minh được $$f_2(n) \gtrsim n/\log(n)$$, gần như giải quyết trọn vẹn bài toán khoảng cách phân biệt. Chứng minh của Guth–Katz đạt giải thưởng nghiên cứu của Viện toán học Clay cho kết quả toán học xuất sắc nhất năm 2015, và đã mở ra nhiều nghiên cứu mới trong hình học rời rạc (chỉ trong vòng 2 năm gần đây, bài báo đã được trích dẫn 247 lần).

Tiếp theo là hai bài toán về khoảng cách nhỏ nhất và lớn nhất (maximum and minimum distance problems).

**Bài toán 3.** Cho $$n$$ điểm trên mặt phẳng, giả sử khoảng cách lớn nhất giữa các điểm là $$D$$ và khoảng cách nhỏ nhất là $$d$$. Hỏi có tối đa bao nhiêu cặp điểm trong số $$n$$ điểm này có khoảng cách bằng $$D$$, gọi là $$f_3(n)$$? tối đa bao nhiêu cặp điểm có khoảng cách bằng $$d$$ (gọi là $$f_4(n)$$)?

Hai bài toán này nghe có vẻ phức tạp hơn hai bài toán ở trên, nhưng thật ra lại khá đơn giản. Chúng đã được giải quyết trọn vẹn trong [4], các bạn hãy cùng thử sức chứng minh chúng ở bài tập sau đây.

**Bài tập 4.**
(i) Chứng minh $$f_3(n) \sim n$$. *(Gợi ý: hai đoạn thẳng có khoảng cách lớn nhất thì cắt nhau, hoặc với khoảng cách nhỏ nhất thì không cắt nhau, sử dụng công thức Euler ở bài tập).*
(ii) Chứng minh $$f_4(n) \sim n$$.

Tiếp theo là một bài toán về khoảng cách phân biệt trên hai đường thẳng.

**Bài toán 5.** Cho hai đường thẳng $$l_1$$ và $$l_2$$ trên mặt phẳng. Lấy $$n$$ điểm trên $$l_1$$, và $$n$$ điểm trên $$l_2$$, hỏi có tối thiểu bao nhiêu khoảng cách khác nhau giữa các điểm trên $$l_1$$ và các điểm trên $$l_2$$? gọi số này là $$f_5(n)$$.

Dễ thấy $$f_5(n) \ge n/2$$ vì một điểm trên $$l_1$$ sẽ tạo ra ít nhất từng ấy khoảng cách phân biệt đến các điểm trên $$l_2$$. Điều thú vị ở bài toán này là số khoảng cách phụ thuộc vào vị trí tương đối của hai đường thẳng. Nếu hai đường thẳng song song hoặc vuông góc ta có $$f_5(n) \sim n$$. Mặt khác khi hai đường thẳng không song song và không vuông góc, gần đây Sharir, Sheffer và Solymosi [8] chứng minh được $$f_5(n) \gtrsim n^{4/3}$$. Ta sẽ chứng minh kết quả này ở phần sau.

**Bài tập 6.** Chứng minh rằng nếu $$l_1$$ và $$l_2$$ song song hoặc vuông góc với nhau thì $$f_5(n) \sim n$$.

### Một số bài toán về tam giác, góc và đường thẳng

Ngoài các bài toán về khoảng cách, ta còn có nhiều bài toán về tam giác, đường thẳng, góc và hướng.

**Bài toán 7.** Cho $$n$$ điểm trên mặt phẳng, nối ba điểm bất kì không thẳng hàng trong số $$n$$ điểm này ta thu được một tam giác. Hỏi có tối đa bao nhiêu tam giác bằng nhau, kí hiệu là $$g_1(n)$$? tối đa bao nhiêu tam giác đồng dạng, kí hiệu là $$g_2(n)$$? tối đa bao nhiêu tam giác có cùng diện tích, kí hiệu là $$g_3(n)$$? có tối thiểu bao nhiêu tam giác có diện tích khác nhau được tạo ra, kí hiệu là $$g_4(n)$$?

**Bài toán 8.** Cho $$n$$ điểm trên mặt phẳng, hỏi có tối thiểu bao nhiêu góc phân biệt được tạo ra (bằng cách nối 3 điểm bằng 2 đoạn thẳng, góc tại điểm ở giữa)? có tối đa bao nhiêu góc bằng nhau được tạo ra?

**Bài toán 9.** Cho $$n$$ điểm trên mặt phẳng sao cho không có $$x$$ điểm thẳng hàng ($$3 \le x \le n$$). Hỏi có tối thiểu bao nhiêu đường thẳng được tạo ra (bằng cách nối hai điểm bất kì trong số $$n$$ điểm này)?

### Mở rộng ra không gian nhiều chiều

Các bài toán trên đều có thể mở rộng lên không gian nhiều chiều: cho $$n$$ điểm trong không gian $$d$$ chiều $$\mathbb{R}^d$$, hỏi có tối đa bao nhiêu khoảng cách đơn vị, khoảng cách tối đa, tối thiểu và tối thiểu bao nhiêu khoảng cách phân biệt? Cho hai hình trong không gian nhiều chiều (2 hình này có thể là hai đường thẳng, đường tròn, mặt phẳng, vân vân), trên mỗi hình lấy $$n$$ điểm thì tạo ra tối thiểu bao nhiêu khoảng cách phân biệt? Cho $$n$$ điểm trong $$\mathbb{R}^3$$, hỏi chúng có thể tạo ra tối đa bao nhiêu hình tứ diện bằng nhau, tứ diện đồng dạng, hay tứ diện có cùng thể tích? Nếu không có $$x$$ điểm nào cùng thuộc một mặt phẳng thì $$n$$ điểm sẽ tạo ra tối thiểu bao nhiêu mặt phẳng? Để tìm hiểu thêm các bạn có thể xem ở [3], cuốn sách giới thiệu về các bài toán nghiên cứu trong hình học tổ hợp. Trong bài viết này, chúng ta chỉ quan tâm đến các bài toán trong mặt phẳng.

## Hình học liên thuộc và ứng dụng

### Liên thuộc giữa điểm và đường thẳng hoặc đường cong

Gọi $$S$$ là một tập $$n$$ điểm và $$L$$ là một tập $$m$$ đường (có thể là đường thẳng, đường tròn, e-líp, vân vân) trên mặt phẳng. Ta nói một điểm $$s \in S$$ và một đường $$l \in L$$ liên thuộc với nhau nếu $$s \in l$$. Gọi $$I(S, L)$$ là số các cặp liên thuộc

$$I(S, L) := \#\{(s, l) : s \in S,\, l \in L,\, s \in l\}.$$

Trong hình học liên thuộc (incidence geometry), ta mong muốn tìm được giá trị lớn nhất của đại lượng này trong tất cả các cấu hình (configuration) của $$S$$ và $$L$$; ta kí hiệu giá trị lớn nhất này là $$I(m, n)$$. Dễ thấy $$I(m, n) < mn$$, nhưng trong nhiều trường hợp $$I(m, n)$$ không thể bằng $$mn$$ được. Ví dụ nếu $$L$$ là tập $$n$$ đường thẳng, vì qua hai điểm chỉ tồn tại một đường thẳng duy nhất, ta không thể tạo ra $$mn$$ liên thuộc được. Thậm chí chỉ bằng một số biến đổi đơn giản ta có kết quả sau.

**Bài tập 10.** Chứng minh rằng với $$S$$ là $$n$$ điểm và $$L$$ là $$m$$ đường thẳng trên mặt phẳng thì $$I(S, L) \lesssim mn^{1/2} + n$$. *(Gợi ý: đếm số bộ ba $$\#\{(A, B, l) \in S \times S \times L : A, B \in l\}$$ bằng hai cách khác nhau, và sử dụng bất đẳng thức Cauchy–Schwarz và việc qua hai điểm chỉ có tối đa một đường thẳng).*

Tuy nhiên kết quả này cũng chưa phải chặt nhất. Định lý sau đây là một trong những kết quả quan trọng và nổi tiếng nhất trong hình học liên thuộc.

**Định lý 11 (Szemerédi–Trotter 1983 [9]).** *Số liên thuộc lớn nhất giữa $$n$$ điểm và $$m$$ đường thẳng trên mặt phẳng là*

$$I(m, n) \lesssim m^{2/3} n^{2/3} + m + n.$$

Để thấy rằng kết quả này chặt hơn kết quả ở bài tập trên, ta có thể so sánh một số giá trị của chúng, ví dụ như khi $$m = n$$: định lý này cho ra chặn $$O(n^{4/3})$$ chặt hơn $$O(n^{3/2})$$ ở bài tập trên. Trên thực tế, định lý này là tốt nhất có thể.

**Bài tập 12.** Cho $$S$$ là tập $$n$$ điểm trong bảng nguyên $$\lfloor\sqrt{n}\rfloor \times \lfloor\sqrt{n}\rfloor$$. Cho $$k = n^{2/3} m^{-1/3}$$. Từ mỗi điểm của $$S$$, vẽ $$k$$ đường thẳng qua đó với độ dốc (slope) $$\frac{a}{b}$$ với $$a, b \in \{1, \dots, \lfloor\sqrt{k}\rfloor\}$$. Chứng minh rằng số đường thẳng tạo ra là $$\sim m$$ và số liên thuộc giữa $$S$$ với các đường thẳng này là $$\sim m^{2/3} n^{2/3}$$.

Nếu thay vì đường thẳng, ta cho $$L$$ là một tập các đường tròn, đường e-lip thì sao? Lưu ý rằng ở trên ta sử dụng một tính chất vô cùng quan trọng của đường thẳng là qua hai điểm chỉ có duy nhất một đường thẳng, và ngược lại 2 đường thẳng cắt nhau tại nhiều nhất một điểm. Pach–Sharir đưa ra khái niệm tổng quát hơn của việc này: Một hệ các đường cong được gọi là có $$k$$-độ tự do (degree of freedom) và số bội (multiplicity) $$s$$ nếu qua $$k$$ điểm có tối đa $$s$$ đường, và hai đường giao nhau tại nhiều nhất $$s$$ điểm. Kết quả sau đây là mở rộng của định lý Szemerédi–Trotter kể trên.

**Định lý 13 (Pach–Sharir 1998 [7]).** *Nếu $$S$$ là tập $$m$$ điểm và $$L$$ là tập $$n$$ đường cong đơn giản với độ tự do $$k$$ trên mặt phẳng thì*

$$I(C, S) = O_{k,s}\left(m^{(2k-2)/(2k-1)} n^{k/(2k-1)} + m + n\right).$$

Đường thẳng là một hệ có độ tự do bằng $$2$$, thay $$k = 2$$ ta thu được định lý 11. Đây cũng là trường hợp duy nhất mà định lý này là chặt. Khi $$L$$ là các đường tròn hoặc elip, một số kết quả mạnh hơn đã được tìm ra.

### Ứng dụng của hình học liên thuộc

Định lý Szemerédi–Trotter và Pach–Sharir có rất nhiều ứng dụng trong hình học tổ hợp và tổ hợp cộng (additive combinatorics) mà ta không thể kể hết được. Trong phần này chúng ta sẽ áp dụng hai định lý đó để bước đầu giải quyết một số bài toán đã giới thiệu ở mục trước.

**Bài tập 14.** Cho một tập $$S$$ gồm $$n$$ điểm trên mặt phẳng.

(a) Chứng minh số khoảng cách đơn vị $$f_1(n) \lesssim n^{4/3}$$. *(Gợi ý: từ mỗi điểm vẽ một đường tròn đơn vị, sử dụng định lý cho tập $$n$$ điểm và $$n$$ đường tròn này).*

(b) Chứng minh số khoảng cách khác nhau $$f_2(n) \gtrsim n^{2/3}$$. *(Gợi ý: kí hiệu tất cả các khoảng cách khác nhau là $$d_1, \dots, d_t$$, từ mỗi điểm vẽ $$t$$ đường tròn với bán kính $$d_1, \dots, d_t$$ rồi áp dụng định lý cho tập $$n$$ điểm và $$nt$$ đường tròn này).*

(c) Chứng minh rằng số tam giác có diện tích đơn vị là $$g_3(n) \le n^{7/3}$$. *(Gợi ý: cố định một điểm $$A$$, với mỗi $$B, C \in S$$, tam giác $$ABC$$ có diện tích $$1$$ nếu $$C$$ nằm trên một trong hai đường thẳng có khoảng cách $$2/AB$$ tới đường thẳng $$AB$$, đếm số liên thuộc giữa các đường thẳng này với tập $$S$$ rồi sử dụng định lý).*

(d) Bằng cách tương tự, đưa ra một chặn trên hợp lý cho số tam giác bằng nhau, số tam giác đồng dạng và số góc được tạo ra.

**Bài tập 15 (Khoảng cách phân biệt trên hai đường thẳng [8]).** Bài tập này dùng để chứng minh số khoảng cách phân biệt giữa $$n$$ điểm trên 2 đường thẳng $$l_1, l_2$$ không song song không vuông góc là ít nhất $$f_5(n) \gtrsim n^{4/3}$$.

(a) Gọi $$Q$$ là số bộ tư $$\{(A, B, X, Y) : A, B \in l_1,\, X, Y \in l_2,\, AX = BY\}$$. Dùng bất đẳng thức Cauchy–Schwarz để chứng minh $$f_5(n) \gtrsim n^4/Q$$.

(b) Chứng minh $$Q \lesssim n^{8/3}$$. *(Gợi ý: giả sử $$l_1 \cap l_2 = O$$, dùng $$a, b, x, y$$ kí hiệu khoảng cách từ $$A, B, X, Y$$ tới $$O$$, biểu diễn đẳng thức $$AX = BY$$ dưới dạng một phương trình bậc hai của $$a, b, x, y$$ và góc giữa 2 đường thẳng. Gọi $$\gamma_{a,b}$$ là đường cong bậc hai xác định bởi phương trình này. Chuyển việc đếm $$Q$$ thành việc đếm số liên thuộc giữa các đường cong này và các điểm $$(x, y)$$ rồi áp dụng định lý).*

**Bài tập 16 (Định lý của Beck [2]).** Trong bài tập này chúng ta sẽ chứng minh với một tập $$S$$ gồm $$n$$ điểm trên mặt phẳng, nếu không có $$x$$ điểm thẳng hàng thì số đường thẳng được tạo ra là ít nhất $$h(n) \gtrsim x(n - x)$$.

(a) Chứng minh rằng tồn tại một hằng số $$c$$ sao cho nếu không có $$cn$$ điểm nào thẳng hàng thì $$h(n) \gtrsim n^2$$. *(Gợi ý: ta đếm số bộ ba $$\{(A, B, l) : A, B \in S,\, l \text{ là một đường thẳng chứa } A, B\}$$ bằng hai cách. Từ định lý [9], ta có số đường thẳng chứa ít nhất $$k$$ điểm của $$S$$ không quá $$n^2/k^3 + n/k$$).*

(b) Chứng minh rằng nếu $$x > cn$$ thì $$h(n) \gtrsim x(n - x)$$ vẫn đúng. *(Gợi ý: gọi $$l$$ là đường thẳng chứa $$x$$ điểm của $$S$$, ghép mỗi điểm trên $$l$$ và một điểm ngoài $$l$$ tạo ra một đường thẳng, có thể một trong số chúng sẽ trùng nhau, nhưng sẽ không quá nhiều cặp trùng nhau vì ta có chặn của $$n - x < (1 - c)n$$).*

### Chứng minh định lý Szemerédi–Trotter và định lý Pach–Sharir

Trong phần này chúng ta sẽ sơ lược cách chứng minh định lý bằng phương pháp số điểm cắt (crossing number) trong lý thuyết đồ thị. Cho một đồ thị đơn giản vô hướng (không có vòng, mỗi cạnh chỉ xuất hiện một lần) $$G$$, ta dùng $$\mathrm{cr}(G)$$ kí hiệu số cặp cạnh cắt chéo nhau ít nhất có thể khi ta vẽ $$G$$ trên mặt phẳng. Ví dụ như $$\mathrm{cr}(K_3) = 0$$ vì ta có thể dễ dàng vẽ một tam giác trên mặt phẳng mà không có hai cạnh nào cắt chéo nhau; những đồ thị có $$\mathrm{cr}(G) = 0$$ còn gọi là đồ thị phẳng (planar graphs). Ngược lại, $$\mathrm{cr}(K_{3,3}) = 1$$ vì khi vẽ đồ thị $$K_{3,3}$$ trên mặt phẳng luôn có ít nhất một cặp cạnh cắt chéo nhau. Ở đây $$K_{3,3}$$ là đồ thị hai phía đầy đủ (complete bipartite graph), mỗi phía có 3 điểm. Định lý nổi tiếng sau đây được chứng minh độc lập bởi Ajtai, Chvátal, Newborn, Szemerédi [1] và Leighton [6].

**Định lý 17.** *Nếu đồ thị $$G$$ có $$V$$ đỉnh, $$E$$ cạnh và $$E \ge 4V$$ thì $$\mathrm{cr}(G) \ge E^3/(64V^2)$$.*

Ta sơ lược chứng minh của định lý này ở bài tập sau.

**Bài tập 18.**

(a) [Công thức Euler] Giả sử $$G$$ là một đồ thị phẳng với $$V$$ đỉnh, $$E$$ cạnh và khi vẽ $$G$$ trên mặt phẳng tạo ra $$F$$ mặt. Chứng minh rằng $$V - E + F = 2$$. Dựa vào việc mỗi mặt có ít nhất ba cạnh bao quanh, chứng minh $$E \le 3V - 6$$.

(b) Giả sử $$G$$ không phẳng, chứng minh $$\mathrm{cr}(G) \ge E - 3V$$. *(Gợi ý: với mỗi cặp cạnh cắt chéo, xóa đi một cạnh để thu được một đồ thị phẳng).*

(c) Chứng minh định lý trên. *(Gợi ý: cho $$p \in (0, 1)$$ sẽ được chọn sau. Ta xóa mỗi cạnh của $$G$$ với xác suất $$1 - p$$ một cách độc lập với nhau rồi sử dụng kết quả câu (b) cho đồ thị mới này).*

(d) Mở rộng kết quả cho đồ thị không đơn giản: nếu giữa hai đỉnh có tối đa $$k$$ cạnh thì $$\mathrm{cr}(G) \gtrsim E^3/(64k V^2)$$.

Tiếp theo ta sẽ chỉ ra cách chứng minh định lý 11 và định lý 13 dựa vào kết quả trên.

**Bài tập 19.** Cho tập $$S$$ gồm $$n$$ điểm và tập $$L$$ gồm $$m$$ đường thẳng trên mặt phẳng, gọi $$G$$ là đồ thị với các đỉnh thuộc $$S$$, và hai đỉnh tạo thành một cạnh nếu hai điểm tương ứng trong $$S$$ được nối với nhau bằng một đoạn thẳng thuộc một đường thẳng nào đó trong $$L$$. Áp dụng định lý cho $$G$$ để chứng minh định lý Szemerédi–Trotter $$I(m, n) \lesssim m^{2/3} n^{2/3} + m + n$$. *(Gợi ý: $$\mathrm{cr}(G)$$ không thể vượt quá $$m^2$$).* Tương tự, sử dụng phần (d) trong bài tập trên để chứng minh định lý 13.

## Kết luận

Bài viết là một chuỗi liệt kê các kết quả thú vị trong hình học tổ hợp cực trị trên mặt phẳng, thông qua rất nhiều bài tập để bạn đọc suy ngẫm. Qua bài viết, tác giả hi vọng bạn đọc sẽ phần nào thấy được vẻ đẹp của các bài toán này, những bài toán có phát biểu vô cùng đơn giản nhưng đã làm đau đầu nhiều thế hệ các nhà toán học trên thế giới. Ngoài hai định lý về hình học liên thuộc được trình bày trong bài viết, còn có rất nhiều công cụ khác đã được phát triển trong thời gian gần đây, với sự liên kết sâu sắc tới những phân môn khác của toán như hình học đại số, hình tôpô, mà bài viết không thể kể ra hết được. Bạn đọc nào quan tâm xin hãy email cho tác giả qua địa chỉ email `thaodo@mit.edu` hoặc tìm hiểu thêm ở các tài liệu tham khảo bên dưới.

## Tài liệu tham khảo

1. M. Ajtai, V. Chvátal; M. M. Newborn, E. Szemerédi. Crossing-free subgraphs. *Theory and practice of combinatorics*, 9–12, North-Holland Math. Stud., 60, Ann. Discrete Math., 12, North-Holland, Amsterdam, 1982.
2. J. Beck, On the lattice property of the plane and some problems of Dirac, Motzkin and Erdős in combinatorial geometry, *Combinatorica* **3**(1983), 281–297.
3. P. Brass, W. Moser, J. Pach, *Research problems in discrete geometry*, Springer, New York, 2005.
4. P. Erdős, On sets of distances of $$n$$ points, *Amer. Math. Monthly*, **53**(1946), 248–250.
5. L. Guth, N.H. Katz, On the Erdős distinct distances problem in the plane, *Annal Math*, **181**(2015), 155–190.
6. T. Leighton, *Complexity Issues in VLSI, Foundations of Computing Series*, Cambridge, MA: MIT Press, 1983.
7. J. Pach and M. Sharir. On the number of incidences between points and curves. *Combinat. Probab. Comput.* **7**(1998), 121–127.
8. M. Sharir, A. Sheffer, J. Solymosi, Distinct distance on two lines, *J. Combin. Theory, Ser. A*, **20**(2013), 1732–1736.
9. E. Szemerédi, W.T. Trotter, Extremal problems in discrete geometry, *Combinatorica*, **3**(1983), 381–392.
