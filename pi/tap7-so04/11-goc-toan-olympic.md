---
layout: pi_article
issue_slug: "tap7-so04"
volume: 7
issue: "4"
year: 2023
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "42-43"
lang: vi
permalink: /pi/tap7-so04/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày với các bạn lời giải của các bài toán trong kỳ thi Olympic Toán học vùng Cáp-ca năm học 2022 (Caucasus Math Olympiad), đăng trong số báo tháng 12/2022.

### OC28

Cho trước các số nguyên dương $$a, b, c$$. Biết rằng $$\frac{c}{b} = \frac{b}{a}$$, và $$b^2 - a - c + 1$$ là số nguyên tố. Chứng minh rằng $$\frac{a}{2}$$ và $$\frac{c}{2}$$ là các số chính phương.

*Lời giải.* Từ đầu bài ta có $$b^2 = ac$$, từ đó thu được $$b^2 - a - c + 1 = (a - 1)(c - 1)$$ là số nguyên tố. Như vậy một trong hai số $$a$$ hoặc $$c$$ phải bằng $$2$$. Không mất tính tổng quát, giả sử $$a = 2$$, khi đó $$b^2 = 2c$$ như vậy $$b$$ là chẵn. Đặt $$b = 2k$$, thì $$c = 2k^2$$. Như vậy ta có điều cần chứng minh: $$\frac{a}{2} = 1$$ và $$\frac{c}{2} = k^2$$.

---

### OC29

Cho hình bình hành $$ABCD$$, các điểm $$E$$ và $$F$$ lần lượt nằm trên các đoạn $$AD$$ và $$CD$$ sao cho $$\angle BCE = \angle BAF$$. Các điểm $$K$$ và $$L$$ lần lượt nằm trên các đoạn $$AD$$ và $$CD$$ sao cho $$AK = ED$$ và $$CL = FD$$. Chứng minh rằng $$\angle BKD = \angle BLD$$.

![Hình vẽ bài OC29](/public/pi/tap7-so04/figures/fig25-oc29-hinh-binh-hanh.svg)

*Lời giải.* Từ giả thiết, ta có

$$\angle ECD = \angle BCD - \angle BCE = \angle BAD - \angle BAF = \angle FAD.$$

Ta thu được hai tam giác $$ECD$$ và $$FAD$$ đồng dạng và từ đó có đẳng thức $$\frac{ED}{FD} = \frac{DC}{DA}$$. Mặt khác ta có $$\frac{ED}{FD} = \frac{AK}{CL}$$ và $$\frac{DC}{DA} = \frac{AB}{CB}$$. Do đó ta nhận được $$\frac{AK}{CL} = \frac{AB}{CB}$$, suy ra hai tam giác $$AKB$$ và $$CLB$$ đồng dạng.

Như vậy, ta có $$\angle AKB = \angle CLB$$ do đó nhận được $$\angle BKD = \angle BLD$$.

---

### OC30

Peter viết ra $$21$$ số nguyên dương đôi một phân biệt, mỗi số không lớn hơn $$10^6$$. Đối với mỗi cặp số $$(a, b)$$ được Peter viết ra, Nick viết số

$$F(a, b) = a + b - \gcd(a, b)$$

trên mảnh giấy của mình (ở đây $$\gcd$$ ký hiệu ước chung lớn nhất).

Chứng minh rằng một trong những số mà Nick viết khác với tất cả những số mà Peter viết.

*Lời giải.* Ta chứng minh bằng phản chứng. Giả sử mọi số mà Nick viết ra đều trùng với một trong các số mà Peter đã viết. Ta xếp các số Peter viết theo thứ tự tăng dần:

$$a_1 < a_2 < \dots < a_{20} < a_{21}.$$

Khi đó, do $$\gcd(a_{20}, a_{21}) \le a_{20}$$, ta có $$F(a_{20}, a_{21}) = a_{20} + a_{21} - \gcd(a_{20}, a_{21}) \ge a_{21}$$. Như vậy dấu bằng phải xảy ra, tức là $$\gcd(a_{20}, a_{21}) = a_{20}$$ ta suy ra $$a_{21}$$ là bội của $$a_{20}$$.

Ta sẽ chứng minh $$a_{k+1}$$ là bội của $$a_k$$ với mọi $$k = 1, \dots, 20$$. Thật vậy, với $$k = 20$$ điều này đúng. Giả sử trái lại, gọi $$k < 20$$ là số lớn nhất mà $$a_{k+1}$$ không là bội của $$a_k$$. Khi đó, lý luận như trên ta có $$F(a_k, a_{k+1}) > a_{k+1}$$. Mặt khác, do $$a_{k+2}$$ là bội của $$a_{k+1}$$, ta có

$$F(a_k, a_{k+1}) = a_k + a_{k+1} - \gcd(a_k, a_{k+1}) < a_k + a_{k+1} < 2a_{k+1} \le a_{k+2}.$$

Như vậy $$F(a_k, a_{k+1})$$ không trùng với bất kỳ số nào Peter viết ra, điều này mâu thuẫn với giả thiết phản chứng. Vậy ta chứng minh được $$a_{k+1}$$ là bội của $$a_k$$ với mọi $$k = 1, \dots, 20$$.

Từ đây ta có

$$a_{21} \ge 2a_{20} \ge 2^2 a_{19} \ge \dots \ge 2^{19} a_2 \ge 2^{20} a_1 \ge 2^{20} > 10^6.$$

Điều này trái với giả thiết, như vậy ta có điều cần chứng minh.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong kỳ thi toán của Đan Mạch mang tên nhà toán học Georg Mohr. Các bài toán này phù hợp với trình độ học sinh lớp $$5$$ – $$7$$.

### OC37

Một con ếch nhảy vào các số nguyên trên trục số. Nếu đang ở một số $$n$$ chẵn, bước tiếp theo nó sẽ nhảy đến số $$\frac{n}{2}$$. Nếu đang ở một số $$n$$ lẻ, nó sẽ nhảy đến số $$n + 5$$. Tại một thời điểm nó nhảy vào số $$25$$. Hỏi trước đó $$3$$ bước nó có thể ở những vị trí nào?

### OC38

Các số $$1, 2, 3, \dots, 16$$ được đặt trong $$16$$ ô vuông xung quanh một bảng ô vuông cỡ $$5 \times 5$$ như hình bên sao cho tổng của $$5$$ số trên mỗi cạnh của hình vuông là bằng nhau. Tổng nhỏ nhất có thể có của bốn số trong các ô vuông ở góc là bao nhiêu?

![Bảng 5x5 bài OC38](/public/pi/tap7-so04/figures/fig26-oc38-bang-5x5.svg)

### OC39

Cho hình đa giác đều $$9$$ cạnh $$ABCDEFGHI$$ như hình vẽ. Chứng minh rằng $$AB + AC = AE$$.

![Đa giác đều 9 cạnh bài OC39](/public/pi/tap7-so04/figures/fig27-oc39-da-giac-9-canh.svg)
