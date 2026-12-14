---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: tinh-tong-phan-ky-va-thac-trien-ham-bien-phuc
section: "Toán học từ cổ điển đến hiện đại"
title: "Tính tổng phân kỳ và thác triển hàm biến phức"
author: "Ngô Bảo Châu"
pages: "3–6"
lang: vi
permalink: /pi/tap1-so09/tinh-tong-phan-ky-va-thac-trien-ham-bien-phuc/
---

Khái niệm chuỗi hội tụ tuyệt đối là một trong những trụ cột của giải tích cổ điển. Ta có thể thao tác với các chuỗi hội tụ tuyệt đối hoàn toàn như với các tổng hữu hạn, chẳng hạn ta có thể hoán vị một cách tuỳ ý các hạng tử trong chuỗi mà không thay đổi tính chất hội tụ cũng như giá trị hội tụ. Bên cạnh đó, trong nhiều tình huống, ta phải thao tác với chuỗi không hội tụ tuyệt đối và cả những chuỗi không hội tụ và muốn gán cho chúng một giá trị hợp lý mà ví dụ điển hình là đẳng thức kỳ lạ của Ramanujan

$$1 + 2 + 3 + \cdots = -\frac{1}{12}. \tag{1}$$

Mục đích của bài viết này là giới thiệu một số phương pháp để gán một giá trị hợp lý cho một số dạng chuỗi phân kỳ mà trong đó phương pháp phổ biến nhất dựa trên khái niệm thác triển hàm phức.

## Hội tụ hay phân kỳ

Chuỗi $$a_1 + a_2 + \cdots$$ được gọi là hội tụ nếu các tổng từng phần $$s_n = a_1 + \cdots + a_n$$ lập thành một dãy hội tụ. Điều này có nghĩa là với mọi $$\varepsilon > 0$$, tồn tại $$n$$ đủ lớn sao cho với mọi $$m > n$$ ta có $$\lvert s_m - s_n\rvert < \varepsilon$$. Chuỗi $$a_1 + a_2 + \cdots$$ được gọi là hội tụ tuyệt đối nếu như chuỗi các giá trị tuyệt đối $$\lvert a_1\rvert + \lvert a_2\rvert + \cdots$$ là chuỗi hội tụ. Định nghĩa chuỗi hội tụ (tuyệt đối) có thể áp dụng cho cả chuỗi các số thực cũng như số phức.

Ví dụ chuỗi $$1 + 1/2 + 1/4 + \cdots$$ là chuỗi hội tụ tuyệt đối. Các tổng từng phần $$1 + 1/2 + \cdots + 1/2^n = 2 - 1/2^n$$ lập thành một dãy hội tụ về giá trị $$2$$. Ngược lại chuỗi $$1 + 2 + \cdots + 2^n + \cdots$$ không hội tụ vì dãy các tổng từng phần $$1 + 2 + \cdots + 2^n = 2^{n+1} - 1$$ không hội tụ. Ta gọi các chuỗi không hội tụ là chuỗi phân kỳ.

Chúng ta sẽ tìm hiểu một số phương pháp để gán giá trị hợp lý cho chuỗi phân kỳ, ví dụ như

$$1 + 2 + \cdots + 2^n + \cdots = -1, \tag{2}$$

hay là

$$1 - 1 + 1 - 1 + \cdots = \frac{1}{2}. \tag{3}$$

Nhiệm vụ của ta ở đây là giải thích ý nghĩa của dấu bằng trong các đẳng thức (1), (2) và (3).

## Phương pháp Cesaro

Định lý Cesaro khẳng định rằng nếu $$s_1, s_2, \dots$$ là một dãy hội tụ, và hội tụ về giá trị $$s$$, thì dãy các trung bình cộng

$$c_n = (s_1 + \cdots + s_n)/n \tag{4}$$

cũng hội tụ về $$s$$. Ngược lại, có nhiều trường hợp dãy các trung bình Cesaro $$c_1, c_2, \dots$$ hội tụ mà dãy $$s_1, s_2, \dots$$ không hội tụ. Trong trường hợp này ta nói rằng dãy $$s_1, s_2, \dots$$ hội tụ theo nghĩa Cesaro. Chuỗi $$a_1 + a_2 + \cdots$$ được gọi là có tổng Cesaro nếu dãy các tổng từng phần $$s_n = a_1 + \cdots + a_n$$ hội tụ theo nghĩa Cesaro.

Ví dụ điển hình là chuỗi $$1 - 1 + 1 - 1 + \cdots$$ với $$a_n = (-1)^{n-1}$$. Các tổng từng phần $$s_1, s_2, \dots$$ nhận giá trị $$0$$ hay $$1$$ tuỳ theo $$n$$ là số chẵn hay lẻ. Dãy các trung bình Cesaro (4) ít dao động hơn. Ta có

$$\sigma_n = \frac{\lfloor (n + 1)/2\rfloor}{n}$$

và dễ thấy dãy này hội tụ về $$1/2$$. Như vậy chuỗi $$1 - 1 + 1 - 1 + \cdots$$ có tổng Cesaro bằng $$1/2$$.

Trong nhiều trường hợp, phương pháp Cesaro không thể áp dụng được. Phương pháp mạnh hơn để tính tổng phân kỳ là sử dụng khái niệm thác triển của hàm biến phức.

## Tính tổng các lũy thừa

Với mọi số phức $$\lvert z\rvert < 1$$, chuỗi các lũy thừa $$1 + z + z^2 + \cdots$$ hội tụ về giá trị $$1/(1 - z)$$. Ví dụ khi $$z = 1/2$$, chuỗi lũy thừa $$1 + 1/2 + 1/4 + \cdots$$ hội tụ về $$2$$. Khi $$z = 2$$, chuỗi $$1 + 2 + 2^2 + \cdots$$ không hội tụ, nhưng ta có thể coi tổng của nó bằng $$1/(1 - 2) = -1$$. Cơ sở toán học cho nhận định này là khái niệm thác triển hàm biến phức.

## Thác triển hàm chỉnh hình

Trong mục này, ta tiếp cận với khái niệm ít sơ cấp nhất trong cả bài viết. Đó là khái niệm hàm chỉnh hình, còn được gọi là hàm giải tích biến phức.

Cho $$\Omega \subset \mathbb{C}$$ là một tập con mở của mặt phẳng phức. Hàm giá trị phức $$f \colon \Omega \to \mathbb{C}$$ được gọi là chỉnh hình nếu tại mỗi điểm $$z_0$$ trong miền mở $$\Omega$$, tồn tại số phức $$f'(z_0) \in \mathbb{C}$$ sao cho ta có

$$\lim_{h \to 0} \frac{f(z_0 + h) - f(z_0) - f'(z_0)h}{h} = 0.$$

Nói cách khác $$f$$ có đạo hàm phức tại điểm $$z_0$$ và giá trị của đạo hàm bằng $$f'(z_0)$$. Một tính chất rất đặc biệt của hàm biến phức, so với hàm biến thực, là sự tồn tại của đạo hàm bậc một kéo theo sự tồn tại của đạo hàm bậc tuỳ ý. Hơn nữa ta có tính hội tụ của chuỗi Taylor: với mọi đĩa mở $$D \subset \Omega$$ có tâm là $$z_0$$ và có bán kính bằng $$r$$, chuỗi $$\sum_{n=0}^{\infty} a_n h^n$$ với $$a_n = f^{(n)}(z_0)/n!$$ hội tụ tuyệt đối với mọi $$\lvert h\rvert < r$$, và hội tụ về

$$\sum_{n=0}^{\infty} a_n h^n = f(z_0 + h).$$

Đây là một nguyên lý thực sự kỳ diệu của hàm biến phức. Ta thấy rằng một hàm biến phức có đạo hàm phức tại mọi điểm sẽ phải khả vi phức vô hạn lần. Ngoài ra tính khả vi, vốn rất địa phương, kéo theo tính hội tụ toàn cục của chuỗi Taylor trên đĩa mở. Cả hai tính chất này đều không đúng với hàm biến thực. Thật vậy, có nhiều hàm khả vi cấp một mà không khả vi cấp hai. Mặt khác, tồn tại những hàm khả vi vô hạn lần mà chuỗi Taylor không hội tụ về giá trị của hàm. Ví dụ ta có thể xây dựng một hàm khả vi vô hạn lần trên một lân cận của $$0 \in \mathbb{R}$$, khác không, nhưng mọi đạo hàm cấp tuỳ ý ở điểm không đều bằng không. Trong trường hợp này, chuỗi Taylor không thể hội tụ về giá trị của hàm.

![Miền hội tụ của các chuỗi Taylor là các đĩa mở chồng lấn nhau](/public/pi/tap1-so09/figures/thac-trien-dia-hoi-tu.svg)

Xét ví dụ hàm biến phức $$f(z) = 1/(1 - z)$$ xác định trên miền mở $$\Omega = \mathbb{C} \setminus \{1\}$$. Ở tâm điểm là $$z_0 = 0$$, chuỗi Taylor hội tụ tuyệt đối trên đĩa mở với bán kính bằng $$1$$. Ở tâm điểm $$z_0 \neq 1$$ bất kỳ, chuỗi Taylor hội tụ tuyệt đối trên đĩa mở với bán kính bằng $$\lvert z_0 - 1\rvert$$. Trong hình minh hoạ, miền hội tụ của các chuỗi Taylor là các đĩa mở được tô màu khác nhau.

Ta nhận thấy rằng nếu ở trên một trong các đĩa hội tụ, chuỗi Taylor bằng không thì chuỗi Taylor phải bằng không ở trên mọi đĩa hội tụ, với giả thiết miền mở $$\Omega$$ là liên thông. Thật vậy nếu hàm chỉnh hình $$f$$ bằng không trên một đĩa hội tụ, nó phải bằng không trên các đĩa hội tụ có chồng lấn.

Như vậy thác triển chỉnh hình của một hàm chỉnh hình $$f \colon \Omega \to \mathbb{C}$$ ra một miền $$\Omega'$$ lớn hơn, nếu tồn tại thì phải duy nhất.

Trong trường hợp của chuỗi lũy thừa $$\sum_{n=0}^{\infty} z^n$$ hội tụ trên đĩa mở đơn vị, ta thấy thác triển chỉnh hình duy nhất của nó là hàm hữu tỉ $$1/(1 - z)$$ xác định trên $$\Omega = \mathbb{C} \setminus \{1\}$$. Vì vậy giá trị hợp lý duy nhất của chuỗi phân kỳ $$\sum_{n=0}^{\infty} 2^n$$ là $$1/(1 - 2) = -1$$.

## Hàm $$\Gamma$$ của Legendre

Một trong những hàm đặc biệt xuất hiện trong rất nhiều lĩnh vực của toán học là hàm $$\Gamma$$. Ta đề cập đến hàm $$\Gamma$$ ở đây để có cơ hội nhắc đến chứng minh kinh điển cho sự tồn tại thác triển của nó.

Hàm $$\Gamma$$ có thể xem như hàm nội suy các số giai thừa. Với mọi số tự nhiên $$n \in \mathbb{N}$$ số giai thừa $$n!$$ có thể biểu diễn dưới dạng tích phân xác định

$$n! = \int_0^{\infty} x^n e^{-x}\,dx.$$

Với mọi số phức $$z$$ với phần thực dương $$\Re(z) > 0$$, tích phân

$$\Gamma(z) = \int_0^{\infty} x^{z-1} e^{-x}\,dx \tag{5}$$

hội tụ tuyệt đối. Biểu diễn tích phân này và ký hiệu $$\Gamma$$ xuất hiện đầu tiên trong công trình của nhà toán học Pháp Legendre. Với định nghĩa này, $$\Gamma$$ là một hàm chỉnh hình xác định trên miền mở $$\Omega$$ bao gồm tất cả các số phức với phần thực dương. Ta có $$\Gamma(n) = (n - 1)!$$.

Các số giai thừa tuân theo luật cơ bản

$$n! = n(n - 1)!.$$

Tương tự như vậy, hàm $$\Gamma$$ thoả mãn phương trình hàm

$$\Gamma(z + 1) = z\Gamma(z). \tag{6}$$

Ta có thể dễ dàng chứng minh công thức này bằng cách áp dụng công thức tích phân từng phần.

Phương trình hàm (6) cho phép ta thác triển $$\Gamma$$ ra cả mặt phẳng phức loại trừ các điểm nguyên âm. Thật vậy, ban đầu $$\Gamma$$ định nghĩa bằng tích phân Legendre (5) là một hàm chỉnh hình trên nửa mặt phẳng $$\Re(z) > 0$$. Áp dụng phương trình hàm (6) cho phép ta thác triển $$\Gamma$$ ra nửa mặt phẳng $$\Re(z) > -1$$ với cực tại $$0$$. Áp dụng phương trình hàm (6) lần nữa cho phép ta thác triển $$\Gamma$$ ra nửa mặt phẳng $$\Re(z) > -2$$ với cực tại $$0$$ và $$-1$$. Tiếp diễn quá trình này nhiều lần cho phép ta thác triển $$\Gamma$$ ra cả mặt phẳng phức với cực tại các số nguyên âm.

Một tính chất cơ bản của hàm $$\Gamma$$ là tồn tại thác triển ra cả mặt phẳng phức với cực ở các số nguyên âm. Đồ thị của $$\lvert \Gamma(z)\rvert$$ có tiệm cận đứng tại các điểm nguyên âm của mặt phẳng phức.

## Hàm $$\zeta$$ của Riemann

Hàm $$\zeta$$ của Riemann là hàm biến phức có vai trò rất quan trọng trong số học. Trên nửa mặt phẳng $$\Re(z) > 1$$, hàm $$\zeta$$ được định nghĩa bởi chuỗi hội tụ tuyệt đối

$$\zeta(s) = \sum_{n=1}^{\infty} n^{-s}. \tag{7}$$

Ý nghĩa số học của hàm $$\zeta$$ chủ yếu nằm ở công thức tích Euler

$$\zeta(s) = \prod_p (1 - p^{-s})^{-1}; \tag{8}$$

tích vô hạn này chạy trên tập tất cả các số nguyên tố. Công thức tích Euler cũng chỉ có giá trị trên nửa mặt phẳng $$\Re(z) > 1$$. So sánh khai triển thành tổng vô hạn của vế phải của (8) với vế phải của (7) ta thấy chúng chỉ khác nhau ở vị trí các số hạng vì mỗi số tự nhiên $$n$$ có phân tích duy nhất thành tích các số nguyên tố. Vì vế phải của (7) hội tụ tuyệt đối, đảo thứ tự các số hạng không làm thay đổi giá trị hội tụ.

Phát hiện thiên tài của Riemann là ta có thể hiểu rõ phân bố các số nguyên tố nếu biết rõ vị trí các không điểm của hàm $$\zeta$$. Ta sẽ quay lại chủ đề quan trọng này ở một bài viết khác. Trong bài viết này ta tập trung vào việc sử dụng thác triển của hàm $$\zeta$$ để gán giá trị hợp lý cho một số tổng phân kỳ.

Riemann chứng minh rằng hàm $$\zeta$$ có thác triển ra cả mặt phẳng phức với một cực duy nhất ở $$1$$. Hơn nữa hàm $$\zeta$$ sau thác triển thoả mãn phương trình hàm

$$\zeta(s) = 2^s \pi^{s-1} \sin\left(\frac{\pi s}{2}\right) \Gamma(1 - s) \zeta(1 - s). \tag{9}$$

Chứng minh sự tồn tại thác triển và phương trình hàm của hàm $$\zeta$$ khó hơn nhiều so với hàm $$\Gamma$$. Ở đây ta chỉ lưu ý rằng phương trình hàm (9) cho phép ta tính $$\zeta(s)$$ nếu biết $$\zeta(1 - s)$$ vì các thừa số khác có thể coi như tính được.

Ví dụ điển hình là trường hợp $$s = -1$$ và $$1 - s = 2$$. Nhờ vào lời giải của Euler cho bài toán Basel ta biết giá trị $$\zeta(2)$$

$$\zeta(2) = \sum_{n=1}^{\infty} n^{-2} = \frac{\pi^2}{6}.$$

Áp dụng phương trình hàm (9) ta có

$$\zeta(-1) = -\frac{1}{12}.$$

Đấy là ý nghĩa của công thức Ramanujan (1).
