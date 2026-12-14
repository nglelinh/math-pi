---
layout: pi_article
issue_slug: "tap4-so06"
volume: 4
issue: 6
year: 2020
slug: "dao-ham-phan-2"
section: "Học cùng Pi"
title: "Đạo hàm (Phần II)"
author: "Phùng Hồ Hải và Nguyễn Hiệp"
pages: "28–35"
lang: vi
permalink: /pi/tap4-so06/dao-ham-phan-2/
---

## 3. Một số ứng dụng của đạo hàm

Trong phần thứ ba này chúng ta sẽ thảo luận về một số ứng dụng của đạo hàm bậc nhất và bậc hai vào việc xấp xỉ hàm số, khảo sát hàm lồi và tính giới hạn thông qua quy tắc l'Hôpital.

### 3.1. Xấp xỉ hàm số bằng đạo hàm

Ngày nay ai cũng hiểu Trái Đất có hình cầu. Tuy nhiên nếu không có ai nói cho bạn, không được đọc sách vở hay xem phim ảnh liên quan, liệu bạn có tự rút ra được kết luận đó không? Thực sự, cho đến thế kỷ XVII, ở Trung Hoa và cả Việt Nam, người ta vẫn cho rằng Trái Đất phẳng dẹt như một chiếc đĩa. Ở phương Tây, Pythagoras (thế kỷ VI TCN) được cho là người đầu tiên đưa ra ý niệm rằng Trái Đất có hình cầu. Đến thế kỷ IV TCN, Aristotle mới thực hiện những thí nghiệm chứng tỏ rằng Trái Đất có hình cầu và đến thế kỷ III TCN, Eratosthenes đã thực hiện việc tính toán tương đối chính xác bán kính của Trái Đất (khoảng 6.700 km). Quan niệm về Trái Đất tròn lan truyền một cách chậm chạp, từ thời Hy Lạp cổ đại sang các nền văn minh khác.

Rõ ràng, khó khăn lớn nhất để hình dung Trái Đất của chúng ta hình cầu là do tầm nhìn hạn hẹp. Ví dụ, một người quan sát với chiều cao 1,70 m đứng trên mặt đất, khoảng cách từ người đó đến đường chân trời là 4,65 km.[^3] Tất nhiên đó là trong điều kiện lý tưởng, khi tầm nhìn không bị chắn bởi các vật thể khác, ví dụ khi đứng trên bờ biển. Trong thực tế, ở trên đất liền, không thể có bất kỳ gợi ý nào cho chúng ta rằng Trái Đất hình cầu. Vì thế không phải vô lý mà người xưa nói "Trời tròn, Đất vuông" với hàm ý rằng mặt đất thì phẳng còn bầu trời giống như một hình cầu úp lên đó.

Từ góc độ toán học, người xưa đã thực hiện một phép xấp xỉ: do khoảng tác động của mỗi người vào mỗi thời điểm là rất bé (chỉ là một hình tròn bán kính không quá 5 km) nên chúng ta hoàn toàn có thể xấp xỉ phần nhỏ bé đó trên mặt cầu Trái Đất như một đĩa phẳng — chính điều này tạo ra cảm nhận Trái Đất phẳng như một chiếc đĩa.

Điều tương tự cũng xảy ra với đồ thị của một hàm số, nếu như hàm số đó có đạo hàm (nghĩa là đồ thị của nó đủ "trơn"). Trong trường hợp này, nếu chúng ta dùng kính lúp để soi đồ thị (hoặc, nếu sử dụng phần mềm để vẽ đồ thị, chúng ta thay đổi tỷ lệ xích để phóng to đồ thị) thì khi phóng to đủ lớn chúng ta sẽ thấy mỗi phần của đồ thị sẽ gần giống một đoạn thẳng. Do đó, nếu chỉ nghiên cứu một phần rất nhỏ của đồ thị, về cơ bản chúng ta cũng có thể coi phần đó giống như một đoạn thẳng. Việc xấp xỉ như thế gọi là xấp xỉ tuyến tính hay xấp xỉ bậc nhất.

**Xấp xỉ bậc nhất của hàm số.** Giả sử hàm số $$f(x)$$ xác định trên khoảng $$(a; b)$$ và có đạo hàm tại điểm $$x_0 \in (a; b)$$ thì hàm số

$$h_1(x) := \frac{f(x) - f(x_0)}{x - x_0} - f'(x_0)$$

xác định trên $$(a; b) \setminus \{x_0\}$$ và có giới hạn bằng $$0$$ khi $$x \to x_0$$. Vậy ta có

$$f(x) = f(x_0) + f'(x_0)(x - x_0) + h_1(x)(x - x_0), \qquad (1)$$

với $$\lim_{x \to x_0} h_1(x) = 0$$. Hàm số $$h_1(x)$$ chưa được định nghĩa tại vị trí $$x = x_0$$. Tuy nhiên, do $$\lim_{x \to x_0} h_1(x) = 0$$, nếu ta đặt $$h_1(x_0) = 0$$ thì ta sẽ thu được một hàm số liên tục tại $$x_0$$. Biểu thức $$(1)$$ được gọi là khai triển Taylor (đến) cấp một với phần dư dạng Peano.

Xấp xỉ

$$f(x) \approx f(x_0) + f'(x_0)(x - x_0)$$

với $$x$$ nằm trong một lân cận đủ nhỏ của $$x_0$$ được gọi là xấp xỉ bậc nhất (hoặc xấp xỉ tuyến tính) của $$f(x)$$ tại $$x_0$$.

Nhận xét rằng vế phải của xấp xỉ trên chính là hàm số mà đồ thị của nó là tiếp tuyến tới đồ thị của $$f(x)$$ tại $$x = x_0$$.

Đường thẳng tiếp tuyến tới đồ thị của $$f(x)$$ tại $$x = x_0$$ chạm vào đồ thị $$f(x)$$ tại điểm $$M(x_0; f(x_0))$$ và có hệ số góc đúng bằng đạo hàm của $$f(x)$$ tại $$x = x_0$$.

![Hàm số y = x + 1 là xấp xỉ bậc nhất của hàm e^x tại x = 0](/public/pi/tap4-so06/figures/fig18_exp_tangent.svg)

*Ví dụ.* Xét hàm số $$f(x) = \sqrt{x}$$ và $$x_0 = 4$$. Chúng ta có thể lấy xấp xỉ căn bậc hai của các số xấp xỉ 4, thông qua các giá trị $$f(4) = 2$$ và $$f'(4) = \frac{1}{2\sqrt{4}} = 0,25$$. Nếu $$x$$ xấp xỉ 4 thì

$$f(x) \approx f(4) + f'(4)(x - 4) = 2 + 0,25(x - 4).$$

Chẳng hạn $$\sqrt{5} \approx 2 + 0,25(5 - 4) = 2,25$$. Giá trị chính xác là $$2,23606\dots$$

**Nhận xét.** Đồ thị của một hàm số có đạo hàm trở nên thẳng hơn khi được phóng to. Ngược lại, nếu hàm số nào có đồ thị chứa các điểm gãy thì không có đạo hàm tại điểm đó. Ví dụ hàm số $$y = \lvert x \rvert$$ không có đạo hàm tại $$x = 0$$, vì đồ thị của nó ngoặt một góc vuông tại $$x = 0$$, và không có cách phóng to nào làm nó trông khác với một góc vuông.

**Xấp xỉ bậc hai của hàm số.** Tiếp theo ta giả thiết rằng hàm $$f(x)$$ có đạo hàm trên khoảng $$(a; b)$$, và đạo hàm của nó, hàm số $$f'(x)$$, có đạo hàm tại $$x = x_0$$. Khi đó ta có khai triển Taylor thứ hai cho $$f(x)$$:

$$f(x) = f(x_0) + f'(x_0)(x - x_0) + \frac{1}{2}f''(x_0)(x - x_0)^2 + h_2(x)(x - x_0)^2, \qquad (2)$$

với hàm số $$h_2(x)$$ được định nghĩa tại các giá trị $$x \neq x_0$$. Ta sẽ **chứng minh** rằng

$$\lim_{x \to x_0} h_2(x) = 0.$$

Ta chứng minh điều này bằng định lý giá trị trung bình suy rộng. Nhắc lại rằng định lý giá trị trung bình suy rộng phát biểu như sau:

> **Định lý giá trị trung bình suy rộng (Cauchy).** Cho hai hàm số $$f(x)$$ và $$g(x)$$ có đạo hàm trên đoạn $$[a; b]$$. Giả sử $$g(a) - g(b) \neq 0$$. Khi đó tồn tại $$c \in (a, b)$$ sao cho[^4]
>
> $$g'(c)\frac{f(a) - f(b)}{g(a) - g(b)} = f'(c).$$

Ta có

$$h_2(x) = \frac{f(x) - f(x_0) - f'(x_0)(x - x_0)}{(x - x_0)^2} - \frac{1}{2}f''(x_0).$$

Theo định lý giá trị trung bình suy rộng Cauchy, áp dụng cho hàm số

$$g(x) = f(x) - f(x_0) - f'(x_0)(x - x_0), \qquad g'(x) = f'(x) - f'(x_0),$$

và hàm số

$$h(x) = (x - x_0)^2, \qquad h'(x) = 2(x - x_0),$$

tồn tại $$c$$ nằm giữa $$x$$ và $$x_0$$, sao cho

$$\frac{f(x) - f(x_0) - f'(x_0)(x - x_0)}{(x - x_0)^2} = \frac{f'(c) - f'(x_0)}{2(c - x_0)}.$$

Từ đó, theo định nghĩa của $$f''(x_0)$$,

$$\lim_{x \to x_0} h_2(x) = \lim_{c \to x_0} \frac{f'(c) - f'(x_0)}{2(c - x_0)} - \frac{1}{2}f''(x_0) = 0.$$

Do $$\lim_{x \to x_0} h_2(x) = 0$$ nên ta cũng có xấp xỉ

$$f(x) \approx f(x_0) + f'(x_0)(x - x_0) + \frac{1}{2}f''(x_0)(x - x_0)^2, \qquad (3)$$

khi $$x$$ nằm trong một lân cận đủ nhỏ của $$x_0$$, gọi là xấp xỉ bậc hai của $$f(x)$$ tại $$x = x_0$$.

![Hàm số y = 1/2 x^2 + x + 1 là xấp xỉ bậc hai của hàm e^x tại x = 0](/public/pi/tap4-so06/figures/fig19_exp_quad.svg)

Khai triển Taylor (đến) cấp hai của hàm số cho phép ta khảo sát được sâu hơn các điểm cực trị của hàm số.

> Nếu trên khoảng $$(a; b)$$ hàm số $$f(x)$$ có đạo hàm và tại điểm $$x_0 \in (a; b)$$ ta có $$f'(x_0) = 0$$, đồng thời $$f''(x_0)$$ tồn tại và nhận giá trị dương thì $$x_0$$ là một điểm cực tiểu địa phương của $$f(x)$$.

Thật vậy, trong khai triển ở $$(2)$$ nếu giả sử

$$f'(x_0) = 0 \quad \text{và} \quad f''(x_0) > 0,$$

thì từ giới hạn $$\lim_{x \to x_0} h_2(x) = 0$$ suy ra tồn tại một lân cận $$(x_0 - \varepsilon, x_0 + \varepsilon)$$ của $$x_0$$ mà trên đó

$$f''(x_0) > 2\lvert h_2(x) \rvert.$$

Từ đó ta có:

$$f(x) = f(x_0) + \frac{1}{2}f''(x_0)(x - x_0)^2 + h_2(x)(x - x_0)^2 > f(x_0),$$

với mọi $$x \in (x_0 - \varepsilon, x_0 + \varepsilon)$$ mà $$x \neq x_0$$.

Bạn đọc có thể tự phát biểu mệnh đề tương tự cho trường hợp đạo hàm $$f''(x_0) < 0$$ (khi đó ta nhận được một điểm **cực đại** địa phương).

### 3.2. Hàm lồi và hàm lõm

Hàm số $$f(x)$$ xác định trên khoảng $$(a; b)$$ được gọi là lồi nếu với mọi cặp điểm $$x_1, x_2 \in (a; b)$$ ta có bất đẳng thức

$$tf(x_1) + (1 - t)f(x_2) \ge f(tx_1 + (1 - t)x_2),$$

với mọi $$t \in [0; 1]$$. $$(4)$$

![Đồ thị hàm lồi và hình lồi](/public/pi/tap4-so06/figures/fig20_convex_func.svg)

Trong định nghĩa trên, ta có thể thay khoảng $$(a; b)$$ bằng một nửa khoảng hay một đoạn. Như vậy, $$f(x)$$ là lồi nếu với mọi cặp điểm $$x_1, x_2$$, dây cung nối hai điểm $$A(x_1, f(x_1))$$ và $$B(x_2, f(x_2))$$ nằm bên trên cung $$AB$$ của đồ thị hàm số $$f(x)$$.

Ta có thể hình dung đồ thị của hàm lồi như là biên của một hình lồi, cụ thể là phần mặt phẳng nằm phía trên đồ thị đó.

> Hình lồi là hình chứa một đoạn thẳng bất kỳ nếu nó chứa hai đầu mút của đoạn thẳng đó.

Nếu bất đẳng thức ở $$(4)$$ đảo chiều với mọi cặp điểm $$x_1, x_2$$ thì ta có định nghĩa của hàm lõm. Chú ý rằng, hàm lõm không phải là biên của một "hình lõm" — trong toán học không có khái niệm này. Thay vào đó, ta có thể hình dung đồ thị của một hàm lõm như là biên của một hình lồi khác — bao gồm các điểm của mặt phẳng tọa độ nằm dưới đồ thị.

Đôi khi, để phân biệt rõ ràng, người ta cũng nói hàm lồi là hàm (mà đồ thị của nó) *lồi xuống dưới* còn hàm lõm là hàm (mà đồ thị của nó) *lồi lên trên*.

Hàm số $$f(x)$$ được gọi là lồi chặt trên $$(a, b)$$ nếu với mọi $$x_1, x_2 \in (a, b)$$ và với mọi $$t \in (0, 1)$$ thì

$$tf(x_1) + (1 - t)f(x_2) > f(tx_1 + (1 - t)x_2), \quad \forall t \in (0, 1).$$

Hàm số $$f(x)$$ là hàm lõm (lõm chặt) nếu hàm số $$-f(x)$$ là hàm lồi (lồi chặt).

Ta có thể ứng dụng đạo hàm bậc hai vào việc khảo sát tính lồi, lõm của đồ thị một hàm số như sau.

> **Dấu hiệu của hàm lồi.** Cho hàm số $$f(x)$$ liên tục trên đoạn $$[a, b]$$ và có đạo hàm bậc nhất và bậc hai trên khoảng $$(a, b)$$. Giả sử rằng $$f''(x) \ge 0$$ với mọi $$x \in (a, b)$$. Khi đó $$f(x)$$ lồi trên đoạn $$[a, b]$$.

Ta cần kiểm tra bất đẳng thức $$(4)$$ đối với mọi cặp điểm $$x_1, x_2 \in [a, b]$$. Để đơn giản về ký hiệu, ta sẽ xét luôn cặp $$a, b$$. Nghĩa là ta cần chứng minh

$$g(t) = f(ta + (1 - t)b) - (tf(a) + (1 - t)f(b)) \le 0, \quad \forall t \in [0; 1].$$

Khảo sát hàm số $$g(t)$$ trên đoạn $$[0; 1]$$. Ta có $$g(0) = g(1) = 0$$;

$$g'(t) = (a - b)f'(ta + (1 - t)b) - (f(a) - f(b));$$

$$g''(t) = (a - b)^2 f''(ta + (1 - t)b) \ge 0.$$

Nếu ta có $$f''(x)$$ luôn dương trên khoảng $$(a; b)$$ thì theo mục trước, các giá trị cực trị của $$g(t)$$ trên $$(0, 1)$$ chỉ có thể là các giá trị cực tiểu, vậy $$g(t)$$ đạt giá trị cực đại tại $$0$$ và $$1$$. Nghĩa là

$$g(t) \le 0, \quad \forall t \in [0; 1].$$

Trường hợp $$f''(x)$$ có thể bằng $$0$$ trên khoảng $$(a; b)$$ phức tạp hơn một chút và sẽ dành để thách thức bạn đọc.

### 3.3. Quy tắc l'Hôpital (Lô-pi-tan)

Vào năm 1696, Hôpital đã xuất bản cuốn sách *Analyse des Infiniment Petits pour l'Intelligence des Lignes Courbes* (Giải tích vô cùng bé với ứng dụng cho các đường cong). Đây là cuốn sách giáo khoa đầu tiên về phép tính với các đại lượng vô cùng bé, trình bày các ý tưởng của phép tính vi phân và các ứng dụng của chúng đối với hình học vi phân của các đường cong một cách sáng sủa cùng với nhiều hình minh họa.

Hầu tước Guillaume François Antoine l'Hôpital (1661–1704) là một quý tộc Pháp. Ông nổi tiếng với quy tắc tính giới hạn bằng đạo hàm được đưa ra lần đầu tiên trong cuốn sách nhắc tới ở trên. Tuy nhiên, các nhà sử học đã xác minh được rằng người đưa ra quy tắc mà ngày nay mang tên Hôpital là Johann Bernoulli (1667–1748), một nhà toán học người Thụy Sĩ. l'Hôpital đã "mua" kết quả của Bernoulli và sau đó trình bày trong cuốn sách nổi tiếng của ông. Mặc dù vậy, tới nay người ta vẫn công nhận cuốn sách trên của l'Hôpital là một cuốn sách giáo khoa xuất sắc.

Quy tắc l'Hôpital là một công cụ hiệu quả để xác định các giới hạn ở dạng vô định $$\frac{0}{0}$$ hoặc $$\frac{\infty}{\infty}$$.

**Quy tắc l'Hôpital, trường hợp $$\frac{0}{0}$$, dạng đơn giản.** Cho các hàm số $$f(x), g(x)$$ có đạo hàm trên khoảng $$(a; b)$$, $$c \in (a, b)$$. Giả thiết rằng $$f(c) = g(c) = 0$$, $$g'(c) \neq 0$$ và ta muốn tính giới hạn

$$\lim_{x \to c} \frac{f(x)}{g(x)}.$$

Sử dụng xấp xỉ Taylor thứ nhất đối với $$f(x)$$ và $$g(x)$$ ta có, với giả thiết $$g'(c) \neq 0$$,

$$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(c)(x - c) + h_1(x)(x - c)}{g'(c)(x - c) + k_1(x)(x - c)} = \lim_{x \to c} \frac{f'(c) + h_1(x)}{g'(c) + k_1(x)} = \frac{f'(c)}{g'(c)},$$

do $$\lim_{x \to c} h_1(x) = \lim_{x \to c} k_1(x) = 0$$. Đây là trường hợp đơn giản nhất của quy tắc l'Hôpital.

*Ví dụ.* Ta có $$\lim_{x \to 0} \sin x = 0$$. Do $$(\sin x)' = \cos x$$ áp dụng quy tắc l'Hôpital, ta thu được

$$\lim_{x \to 0} \frac{\sin x}{x} = \frac{\cos 0}{1} = 1.$$

**Quy tắc l'Hôpital, trường hợp $$\frac{0}{0}$$ với cận hữu hạn.** Vấn đề sẽ phức tạp hơn nếu $$f'(c) = g'(c) = 0$$. Và đây là khi mà quy tắc l'Hôpital phát huy hiệu quả.

> **Quy tắc l'Hôpital (Giới hạn $$\frac{0}{0}$$).** Cho các hàm số $$f(x), g(x)$$ có đạo hàm trên khoảng $$(a; b) \setminus \{c\}$$, với $$c \in [a; b]$$, ngoài ra giả thiết $$g'(x) \neq 0$$ trên khoảng này. Giả sử các giới hạn $$\lim_{x \to c} f(x)$$ và $$\lim_{x \to c} g(x)$$ tồn tại và bằng $$0$$, đồng thời giả thiết tồn tại giới hạn $$\lim_{x \to c} \frac{f'(x)}{g'(x)}$$. Khi đó
>
> $$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)}.$$

Chứng minh quy tắc l'Hôpital trong trường hợp này là một ứng dụng đơn giản của định lý giá trị trung bình suy rộng. Nếu $$c \in (a, b)$$, xét hàm số trên khoảng $$(c, b)$$ (với khoảng $$(a, c)$$ làm tương tự), với mọi $$x \in (c, b)$$, tồn tại $$d \in (c, x)$$ sao cho

$$\frac{f(x)}{g(x)} = \frac{f(x) - f(c)}{g(x) - g(c)} = \frac{f'(d)}{g'(d)}.$$

Khi $$x \to c$$ thì $$d \to c$$, do đó nếu giới hạn vế phải tồn tại thì giới hạn vế trái cũng tồn tại và bằng nó.

Trong trường hợp $$c$$ trùng với $$a$$ (hoặc $$b$$), nhờ giả thiết giới hạn $$\lim_{x \to c} f(x)$$ và $$\lim_{x \to c} g(x)$$ tồn tại và bằng 0, ta có thể đặt $$f(a) = g(a) = 0$$ và nhận được các hàm số liên tục tại $$a$$. Do đó ta vẫn có thể áp dụng định lý giá trị trung bình suy rộng theo cách tương tự như trên.

Nhận xét rằng trong quy tắc trên, ta không hề giả thiết sự tồn tại của đạo hàm của $$f(x)$$ và $$g(x)$$ tại $$c$$ mà chỉ cần giả thiết rằng giới hạn của thương các đạo hàm tồn tại khi $$x$$ tiến tới $$c$$. Đây là điều rất quan trọng cho phép quy tắc l'Hôpital có thể được ứng dụng rất linh hoạt.

*Ví dụ.* Ta có thể chứng minh công thức khai triển Taylor $$(2)$$ bằng quy tắc l'Hôpital. Cụ thể, ta sẽ chứng minh

$$\lim_{x \to x_0} \frac{f(x) - f(x_0) - f'(x_0)(x - x_0)}{(x - x_0)^2} - \frac{1}{2}f''(x_0) = 0.$$

Ký hiệu tử và mẫu của biểu thức tương ứng là $$g(x)$$ và $$h(x)$$, ta có

$$g'(x) = f'(x) - f'(x_0), \qquad h'(x) = 2(x - x_0).$$

Từ đó, áp dụng quy tắc l'Hôpital, ta có

$$\lim_{x \to x_0} \frac{g(x)}{h(x)} = \lim_{x \to x_0} \frac{g'(x)}{h'(x)} = \lim_{x \to x_0} \frac{f'(x) - f'(x_0)}{2(x - x_0)} = \frac{1}{2}f''(x_0).$$

Chúng ta thấy rằng chứng minh này về bản chất vẫn là sử dụng định lý giá trị trung bình suy rộng. Tuy nhiên, dưới góc nhìn của quy tắc l'Hôpital nó đơn giản và linh hoạt hơn. Chẳng hạn, nếu biết rằng hàm $$f(x)$$ khả vi liên tục hai lần thì ta có thể áp dụng quy tắc l'Hôpital hai lần và có ngay:

$$\lim_{x \to x_0} \frac{g(x)}{h(x)} = \lim_{x \to x_0} \frac{g'(x)}{h'(x)} = \lim_{x \to x_0} \frac{g''(x)}{h''(x)} = \frac{1}{2}f''(x_0).$$

Chú ý rằng trong quy tắc l'Hôpital có thể sẽ sai nếu ta không giả thiết sự tồn tại giới hạn của thương các đạo hàm.

*Ví dụ.* Xét hai hàm số $$f(x) = x^2 \sin(1/x)$$ và $$g(x) = x$$ trên khoảng $$(0; 1)$$. Dễ dàng kiểm tra rằng giới hạn $$f(x)/g(x)$$ tồn tại khi $$x$$ tiến tới $$0$$ nhưng giới hạn $$f'(x)/g'(x)$$ không tồn tại, vì

$$f'(x) = 2x \sin(1/x) - \cos(1/x),$$

không có giới hạn khi $$x$$ tiến tới $$0$$.

Ở trên ta xét với khoảng hữu hạn $$(a; b)$$, tuy nhiên kết luận vẫn đúng với khoảng vô hạn $$(a; +\infty)$$, $$(-\infty; c)$$ hoặc $$(-\infty; +\infty)$$ và $$c$$ nhận giá trị vô cùng, $$+\infty$$ hoặc $$-\infty$$.

> **Quy tắc l'Hôpital (Giới hạn $$\frac{0}{0}$$ với cận vô cùng).** Cho các hàm số $$f(x), g(x)$$ có đạo hàm trên khoảng $$(a; +\infty)$$, ngoài ra giả thiết $$g'(x) \neq 0$$ trên khoảng này. Giả sử các giới hạn $$\lim_{x \to +\infty} f(x)$$ và $$\lim_{x \to +\infty} g(x)$$ tồn tại và bằng $$0$$, đồng thời giả thiết tồn tại giới hạn $$\lim_{x \to +\infty} \frac{f'(x)}{g'(x)}$$. Khi đó
>
> $$\lim_{x \to +\infty} \frac{f(x)}{g(x)} = \lim_{x \to +\infty} \frac{f'(x)}{g'(x)}.$$

Chứng minh quy tắc l'Hôpital trong trường hợp này không sử dụng phương pháp nêu trên được nữa vì ta không có giá trị $$f(x)$$ và $$g(x)$$ tại $$x = +\infty$$. Ta vẫn sử dụng định lý giá trị trung bình nhưng theo một cách khéo léo hơn.

Do giả thiết tồn tại giới hạn $$\lim_{x \to +\infty} \frac{f'(x)}{g'(x)} = L$$, với mọi $$\varepsilon > 0$$, ta luôn tìm được một số $$N$$ đủ lớn sao cho:

$$L - \varepsilon < \frac{f'(x)}{g'(x)} < L + \varepsilon, \quad \forall x > N.$$

Cố định một giá trị $$x > N$$ và xét $$y \in (x; +\infty)$$, sử dụng định lý giá trị trung bình suy rộng, ta có

$$\frac{f(x) - f(y)}{g(x) - g(y)} = \frac{f'(c)}{g'(c)}$$

với $$c$$ nào đó trong khoảng $$(x; y)$$. Từ đó ta có

$$L - \varepsilon < \frac{f(x) - f(y)}{g(x) - g(y)} < L + \varepsilon.$$

Theo giả thiết $$\lim_{y \to +\infty} f(y) = \lim_{y \to +\infty} g(y) = 0$$, ta suy ra

$$L - \varepsilon \le \frac{f(x)}{g(x)} \le L + \varepsilon,$$

điều này đúng với mọi $$x > N$$. Từ đó ta kết luận

$$\lim_{x \to +\infty} \frac{f(x)}{g(x)} = L.$$

Chú ý rằng quy tắc l'Hôpital cũng sai nếu tồn tại vô hạn các giá trị tiến dần tới $$c$$ (hoặc tới vô cùng) mà tại đó $$g'(x)$$ triệt tiêu. Ví dụ minh họa điều này được đưa ra đầu tiên bởi Otto Stolz năm 1879:

$$f(x) = x + \sin x \cos x; \qquad g(x) = f(x) e^{\sin x}.$$

Dễ thấy thương của hai hàm này không có giới hạn khi $$x$$ tiến ra vô cùng. Tuy nhiên thương của các đạo hàm của chúng tiến tới 0 khi $$x$$ tiến ra vô cùng. Ở đây đạo hàm của $$g(x)$$ triệt tiêu tại các điểm có dạng $$x = \frac{\pi}{2} + k\pi$$, tức là tại các vị trí mà $$\cos x = 0$$.

**Quy tắc l'Hôpital, trường hợp $$\frac{\infty}{\infty}$$.** Trường hợp phức tạp nhất của quy tắc l'Hôpital là khi giới hạn của $$f(x)$$ và $$g(x)$$ bằng vô cùng.

> **Quy tắc l'Hôpital (Giới hạn $$\frac{\infty}{\infty}$$).** Cho các hàm số $$f(x), g(x)$$ có đạo hàm trên khoảng $$(a; b) \setminus \{c\}$$, với $$c \in [a; b]$$, trong đó $$a, b$$ và $$c$$ có thể nhận các giá trị vô cùng, ngoài ra giả thiết $$g'(x)$$ không triệt tiêu trên $$(a; b) \setminus \{c\}$$. Giả sử các giới hạn $$\lim_{x \to c} f(x)$$ và $$\lim_{x \to c} g(x)$$ tồn tại và bằng $$\infty$$, đồng thời giả thiết tồn tại giới hạn $$\lim_{x \to c} \frac{f'(x)}{g'(x)}$$. Khi đó
>
> $$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)}.$$

Có thể dùng ý tưởng nêu trên để chứng minh quy tắc l'Hôpital trong trường hợp này. Chi tiết dành cho bạn đọc.

*Ví dụ.* Tính giới hạn $$\lim_{x \to 0^+} x^x$$.

Ta có $$\ln x^x = x \cdot \ln x$$. Đặt $$f(x) = \ln x$$ và $$g(x) = 1/x$$. Khi đó sử dụng quy tắc l'Hôpital dạng $$\frac{\infty}{\infty}$$ trên khoảng $$(0; 1)$$ ta có

$$\lim_{x \to 0^+} x \ln x = \lim_{x \to 0^+} \frac{\ln x}{1/x} = \lim_{x \to 0^+} \frac{1/x}{-1/x^2} = \lim_{x \to 0^+} (-x) = 0.$$

Từ đó ta có

$$\lim_{x \to 0^+} x^x = \lim_{x \to 0^+} e^{x \ln x} = e^0 = 1.$$

### Bài tập

1. Sử dụng $$\ln e = 1$$, $$\sin \pi = 0$$, $$\arctan 1 = \frac{\pi}{4}$$ ước lượng $$\ln 3$$, $$\sin 3$$, $$\arctan \frac{11}{10}$$.

2. Chứng minh các tính chất sau của hàm lồi:
   - *a.* Hàm số vừa là hàm lồi, vừa là hàm lõm khi và chỉ khi nó là hàm tuyến tính.
   - *b.* Giả sử các hàm số $$f_i(x), i = \overline{1, n}$$ lồi trên $$(a; b)$$ và $$\lambda_i > 0$$ với mọi $$i = \overline{1, n}$$. Khi đó hàm số $$f(x) = \sum_{i=1}^n \lambda_i f_i(x)$$ cũng lồi trên $$(a; b)$$.
   - *c.* Giả sử các hàm số $$f_i(x), i = \overline{1, n}$$ lồi trên $$(a; b)$$. Khi đó hàm số $$f(x) = \max\{f_1(x), f_2(x), \dots, f_n(x)\}$$ cũng là hàm lồi trên $$(a; b)$$.
   - *d. (Bất đẳng thức Jensen)* Cho hàm số $$f(x)$$ lồi trên khoảng $$(a; b)$$. Khi đó với mọi bộ số $$x_1, x_2, \dots, x_n \in (a; b)$$ và với mọi $$\lambda_i \ge 0, i = \overline{1, n}, \sum_{i=1}^n \lambda_i = 1$$, ta có bất đẳng thức

   $$f\left(\sum_{i=1}^n \lambda_i x_i\right) \le \sum_{i=1}^n \lambda_i f(x_i).$$

3. *(Bất đẳng thức Cauchy)* Cho $$n$$ số thực không âm $$a_1, a_2, \dots, a_n$$. Chứng minh rằng

$$\frac{a_1 + a_2 + \dots + a_n}{n} \ge \sqrt[n]{a_1 a_2 \dots a_n}.$$

4. Sử dụng quy tắc l'Hôpital để tính các giới hạn sau đây:
   - *a)* $$\lim_{x \to 0} \frac{e^x - 1}{\sin x};$$
   - *b)* $$\lim_{x \to 0} \frac{e^x - x - 1}{\cos x - 1};$$
   - *c)* $$\lim_{x \to +\infty} \frac{x^p}{\ln x}, \; p > 0.$$

5. *(Khai triển Taylor)* Giả sử hàm số $$f(x)$$ có đạo hàm tới cấp $$n$$ trên khoảng $$(a; b)$$. Chứng minh rằng với mọi $$x_0 \in (a; b), x \neq x_0$$, ta có

$$f(x) = f(x_0) + f'(x_0)(x - x_0) + \dots + \frac{1}{n!}f^{(n)}(x_0)(x - x_0)^n + h_n(x)(x - x_0)^n,$$

với hàm số $$h_n(x)$$ thỏa mãn $$\lim_{x \to x_0} h_n(x) = 0$$.

### Tài liệu tham khảo

1. Wikipedia tiếng Anh, Nga, Đức, Pháp.

[^3]: Đối với một tháp với độ cao 100 m, khoảng cách từ đỉnh tháp đến đường chân trời là 35,7 km. Như vậy, một người quan sát trên mặt đất liền có thể nhìn thấy tháp miễn là nó cách người đó không quá 35,7 km. Ngược lại nếu một người quan sát trên mặt đất liền ($$h = 1,7\text{ m}$$) đi ra biển thì có thể nhìn thấy ngọn cây trên mặt đất liền gần đó nếu cây này cao khoảng 16 m.
[^4]: Phát biểu của Định lý giá trị trung bình suy rộng trong phần II của bài viết, *Pi* Tập 4 – Số 5, chứa một sai sót: công thức ở đó chỉ có nghĩa khi đạo hàm $$g'(c) \neq 0$$. Công thức phát biểu ở đây là phiên bản chính xác. Các tác giả thành thật xin lỗi bạn đọc.
