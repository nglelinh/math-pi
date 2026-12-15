---
layout: pi_article
issue_slug: "tap7-so01-02"
section: "Đường vào Toán học"
title: "Định lý Bézout"
pages: "10–18"
lang: vi
permalink: /pi/tap7-so01-02/dinh-ly-bezout/
---

**PHÙNG HỒ HẢI**[^1]

[^1]: Viện Toán học.

Chúng ta biết rằng một đa thức bậc $$n \ge 1$$ với hệ số thực có không quá $$n$$ nghiệm thực. Điều này cũng có thể được minh họa là đồ thị của nó cắt trục hoành tại không quá $$n$$ điểm. Tổng quát hơn ta có: đồ thị đó cắt một đường thẳng bất kỳ cũng tại không quá $$n$$ điểm.

![Hình 1: Đồ thị đa thức bậc 3 cắt đường thẳng](/public/pi/tap7-so01-02/figures/fig04-bezout-hinh1-da-thuc-bac3.svg)

*Hình 1.*

Nếu cho hai đường elipse trên mặt phẳng cắt nhau ta thấy số giao điểm không thể quá 4. Điều này cũng đúng với các đường parabola và hyperbola.

Nếu cho một elipse cắt đồ thị của một đa thức bậc 3 thì số giao điểm có thể lên tới 6. Ta thấy, số giao điểm lớn nhất có thể liên quan tới bậc của các đường cong mà ta đang xét.

![Hình 2: Elip cắt đồ thị đa thức bậc 3 tại 6 điểm](/public/pi/tap7-so01-02/figures/fig05-bezout-hinh2-elip-bac3.svg)

*Hình 2.*

Nếu xét đa thức hệ số phức và các nghiệm phức, đồng thời tính cả bội thì một đa thức bậc $$n \ge 1$$ với hệ số phức có đúng $$n$$ nghiệm. Ta cũng có thể nói, "đồ thị" của đa thức này cắt "đường thẳng phức" tại đúng $$n$$ điểm nếu tính cả bội.

Định lý Bézout phát biểu rằng *hai đường cong đại số trên mặt phẳng xạ ảnh cắt nhau tại đúng $$n$$ điểm nếu kể cả bội, với $$n$$ là tích của bậc của hai đường cong (ngoại trừ trường hợp chúng trùng nhau một phần).*

Khẳng định về số giao điểm của hai đường cong trên mặt phẳng đã được phát biểu nhiều lần trong nhiều tác phẩm bởi các nhà toán học nổi tiếng như Newton (1665), Maclaurin (1720), Euler và Cramber (1748). Tuy nhiên trước Etienne Bézout (1730 – 1783), chưa có một chứng minh cụ thể nào được đưa ra.

Bézout đưa ra chứng minh năm 1779 trong cuốn sách *Théorie générale des équations algébriques* (Lý thuyết đại cương về phương trình đại số). Một đường cong đại số trên mặt phẳng được xác định như tập nghiệm của một đa thức hai biến. Như vậy khẳng định có thể được phát biểu như là số nghiệm của một hệ hai phương trình đa thức theo hai ẩn. Bézout đã đưa ra khái niệm *kết thức* để giải quyết bài toán. Cho hai đa thức $$F(x)$$ và $$G(x)$$ hệ số phức với bậc tương ứng là $$m$$ và $$n$$. Ký hiệu $$\mathbb{C}[x]_d$$ là không gian véc tơ các đa thức với bậc nhỏ hơn $$d$$. Xét ánh xạ tuyến tính "Bézout" cho bởi

$$\mathbb{C}[x]_n \times \mathbb{C}[x]_m \to \mathbb{C}[x]_{m+n}, \quad (A, B) \mapsto AF + BG.$$

Nhận xét là số chiều của hai không gian nguồn và đích cùng bằng $$m + n$$. Do đó ta có thể xét định thức của ánh xạ này. Đây chính là kết thức của $$F$$ và $$G$$. Theo bổ đề Bézout (xem Bổ đề 2 dưới đây), nếu $$F$$ và $$G$$ có nghiệm chung thì ánh xạ trên có hạch không tầm thường, từ đó kết thức bằng 0, và ngược lại.

Bằng cách coi hai đa thức theo $$x$$ và $$y$$ như là các đa thức theo biến $$y$$, thì kết thức của chúng sẽ là một đa thức theo $$x$$ với bậc không vượt quá tích các bậc của hai đa thức ban đầu. Từ đó Bézout có một chứng minh cho các đa thức (và do đó các đường cong) ở vị trí tổng quát.

Một chứng minh chặt chẽ và bao quát hết mọi khả năng chỉ được đưa ra bởi Georges–Henri Halphen năm 1873. Khó khăn trong việc phát biểu và chứng minh dạng tổng quát của định lý Bézout là việc định nghĩa khái niệm bội của giao điểm của hai đường cong đại số. J.–P. Serre (1965) đề xuất giải quyết vấn đề này một cách triệt để thông qua vành địa phương. Đây cũng có thể coi là một trong những điểm xuất phát của Hình học Đại số hiện đại.

### 1. Đường cong cho bởi phương trình đa thức

Một đường thẳng trong mặt phẳng được xác định bởi phương trình

$$ax + by + c = 0$$

trong đó ít nhất một trong hai số $$a$$ hoặc $$b$$ khác 0. Tương tự, một đường cong bậc 2, còn gọi là đường conic, được xác định bởi phương trình

$$ax^2 + bxy + cy^2 + dx + ey + g = 0,$$

với ít nhất một trong các hệ số $$a, b, c$$ khác 0. Tổng quát, một *đường cong đại số* trên mặt phẳng (còn gọi tắt là đường cong phẳng) được định nghĩa như là tập nghiệm của một đa thức hai biến (khác hằng số):

$$F(x, y) = 0. \qquad (1)$$

Ở đây $$F$$ là một đa thức theo hai biến $$x$$ và $$y$$:

$$F(x, y) = \sum_{i,j} a_{ij} x^i y^j,$$

trong đó tổng ở vế phải là một tổng hữu hạn. Tổng lớn nhất các số mũ trong các đơn thức $$x^i y^j$$ ở vế phải được gọi là *bậc* của $$F$$, ký hiệu $$\deg F$$.

Xét họ các đường cong xác định bởi phương trình

$$(ax + by + c)^2 - \alpha = 0,$$

với $$\alpha$$ thay đổi. Khi $$\alpha \neq 0$$ phương trình này xác định một cặp hai đường thẳng song song. Khi $$\alpha$$ tiến tới 0, hai đường thẳng này tiến gần tới nhau và khi $$\alpha = 0$$, hai đường thẳng này tạo thành *một đường thẳng kép*.

Như vậy hình ảnh hình học của tập nghiệm không phản ánh hết bản chất đại số của phương trình, đặc biệt khi phương trình đó phụ thuộc vào tham số. Để giải quyết vấn đề này, ta sẽ sử dụng *ngôn ngữ đại số* để mô tả hình học. Định nghĩa của một đường cong đại số vì thế sẽ được phát biểu như sau.

> *Đường cong đại số trong mặt phẳng được xác định bởi một đa thức $$F \in \mathbb{C}[x, y]$$ có bậc lớn hơn hoặc bằng 1, tập các điểm hình học của nó là nghiệm của phương trình $$F = 0$$. Đường cong đại số này được gọi tắt là đường cong $$F$$.*

Trong Hình học Đại số, thay vì xét các tập nghiệm thực của phương trình (1), người ta xét các nghiệm phức. Có một số khác biệt căn bản giữa nghiệm thực và nghiệm phức, từ góc độ đại số cũng như từ góc độ hình học.

(1) Một trong những tính chất đại số quan trọng nhất của số phức là mọi đa thức hệ số phức với bậc $$n \ge 1$$ đều có đủ $$n$$ nghiệm phức, nếu tính cả bội.

(2) Từ góc độ hình học chúng ta biết rằng tập các số phức lập thành một mặt phẳng, thường gọi là *mặt phẳng phức*. Do đó tập các số phức có chiều hình học bằng 2. Như vậy, một đường cong phức cũng có số chiều bằng 2.

(3) Để phân biệt mặt phẳng phức với không gian tuyến tính phức hai chiều ta sẽ gọi không gian này là *mặt phẳng affine phức*. Chữ "affine" hàm ý ta chỉ xét nó như một không gian tuyến tính và chỉ quan tâm tới các tính chất song song hay cắt nhau của các đường thẳng, hoặc tính thẳng hàng hay không thẳng hàng của các điểm, mà không quan tâm tới các yếu tố như góc hay khoảng cách.

(4) Việc hình dung hình học các đường cong đại số phức tương đối khó. Ví dụ hai đường thẳng phức trong không gian phức hai chiều thường cắt nhau tại duy nhất một điểm. Nhìn từ góc độ hình học điều đó có nghĩa là hai mặt phẳng trong không gian bốn chiều cắt nhau tại một điểm.

(5) Do đó, để thuận tiện cho tư duy hình học, đôi khi ta sử dụng "phần thực" của một đường cong phức, khi nó được xác định như là tập nghiệm của một đa thức hệ số thực. Tuy nhiên chúng ta cần cảnh giác rằng nhiều kết luận đúng đối với phần thực, có thể không đúng đối với toàn bộ đường cong phức.

*Ví dụ* xét tập nghiệm của phương trình

$$xy - 1 = 0.$$

Đây là một hyperbola. Phần thực của nó bao gồm hai nhánh rời nhau. Thực hiện một phép đổi biến với hệ số phức: $$x' = (x + y)/2$$; $$y' = (x - y)/2i$$, ta có

$${x'}^2 + {y'}^2 = xy = 1.$$

Nghĩa là nếu "cắt" đường cong phức $$xy - 1 = 0$$ bởi mặt phẳng thực căng trên hai véc tơ $$x'$$ và $$y'$$ thì ta thu được một đường tròn.

Thực tế, toàn bộ đường cong là một mặt hai chiều liên thông! Để thấy rõ hơn điều này ta biểu diễn các biến phức $$x$$ và $$y$$ theo các biến thực:

$$x = u + iv \quad \text{và} \quad y = w + iz.$$

Phương trình trên được đưa về dạng:

$$\begin{cases} uw - vz = 1 \\ uz + vw = 0. \end{cases}$$

Từ đó ta suy ra

$$t := \frac{u}{w} = -\frac{v}{z} \neq 0.$$

Thế vào phương trình đầu ta thu được

$$u^2 + v^2 = t.$$

![Hình 3: Mặt paraboloid tròn xoay thực](/public/pi/tap7-so01-02/figures/fig06-bezout-hinh3-paraboloid.svg)

*Hình 3.*

Như vậy:

> *trong không gian 3 chiều với các tọa độ là $$u, v, t$$, nghiệm của phương trình xác định đường hyperbola phức lập thành một mặt paraboloid tròn xoay thực, bỏ đi điểm $$(0, 0, 0)$$ (ứng với giá trị $$t = 0$$).*

### 2. Đường cong bất khả quy

Nếu đa thức $$F$$ phân tích thành hai đa thức $$G$$ và $$H$$, bậc $$> 0$$, thì tập nghiệm của $$F = 0$$ là hợp các tập nghiệm của $$G = 0$$ và $$H = 0$$. Một đa thức được gọi là *bất khả quy* nếu nó không có phân tích như trên. Đường cong xác định bởi đa thức này cũng được gọi là *bất khả quy*. Kết quả sau đây khẳng định rằng một đường cong đại số sẽ là hợp của các đường cong bất khả quy.

**Định lý 1.** *Một đa thức hai biến với hệ số phức luôn phân tích được theo một cách duy nhất (sai khác các hệ số khác 0) thành tích các đa thức bất khả quy.*

Phân tích đa thức $$F$$ ra các thành phần bất khả quy:

$$F = \prod_{i=1}^r F_i^{d_i}, \quad d_i \ge 1.$$

Khi đó đường cong $$F$$ là hợp của các đường cong $$F_i$$. Ta cũng nói mỗi đường cong $$F_i$$ là một *thành phần bất khả quy* của đường cong $$F$$. Số $$d_i$$ được gọi là số bội của thành phần bất khả quy tương ứng.

Chứng minh của định lý 1 là mẫu mực cho cách tiếp cận sơ cấp tới các đa thức nhiều biến. Ý tưởng cơ bản là đưa việc xét đa thức theo hai biến $$x, y$$ về việc xét các đa thức theo biến $$x$$ với hệ số là các đa thức theo biến $$y$$, sau đó ta mở rộng tập các hệ số ra các phân thức đại số theo $$y$$. Phương pháp này tương tự như khi ta sử dụng các đa thức với hệ số hữu tỷ để giải quyết bài toán cho các đa thức hệ số nguyên.

Các bạn học sinh giỏi toán bậc THPT rất nên thử tìm cách chứng minh định lý trên. Ý tưởng chứng minh sử dụng bổ đề quen thuộc của Bézout và Gauss cho đa thức hai biến.

Dưới đây là phát biểu của các bổ đề này cho các đa thức hệ số nguyên.

**Bổ đề 2 (Bézout).** *Cho hai số nguyên $$m$$ và $$n$$. Khi đó tồn tại các số nguyên $$k$$ và $$l$$ sao cho*

$$k \cdot m + l \cdot n = \text{UCLN}(m, n).$$

**Bổ đề 3 (Gauss).** *Đối với một đa thức $$P(x)$$ với hệ số nguyên ta định nghĩa dung lượng của $$P(x)$$ là ước chung lớn nhất của các hệ số của $$P(x)$$, ký hiệu là $$c(P)$$. Đa thức $$P(x)$$ được gọi là rút gọn nếu $$c(P) = 1$$. Với hai đa thức hệ số nguyên tùy ý $$P(x), Q(x)$$ ta luôn có*

$$c(P \cdot Q) = c(P) \cdot c(Q).$$

Vành đa thức $$\mathbb{C}[x]$$ có nhiều tính chất số học giống vành các số nguyên. Cụ thể, trong đó cũng có thể thực hiện được phép chia có dư. Tập các phân thức hữu tỷ $$\mathbb{C}(x)$$ đóng vai trò tương tự như tập các số hữu tỷ. Việc phát biểu và chứng minh các kết quả tương tự với bổ đề Gauss và Bézout cho các đa thức hai biến dành cho bạn đọc.

### 3. Điểm đơn và tiếp tuyến

Tiếp tuyến tới đồ thị của đa thức $$P(x)$$ tại điểm $$x = a, y = P(a)$$ được cho bởi phương trình

$$y - P(a) = P'(a)(x - a).$$

Ta có thể mở rộng kết quả này cho một đường cong đại số bất kỳ cho bởi đa thức $$F(x, y)$$. Giả sử $$P(a, b)$$ là một điểm trên đường cong (nghĩa là $$F(a, b) = 0$$). Nếu một trong hai đạo hàm riêng

$$F_x := \frac{\partial F}{\partial x} \quad \text{hoặc} \quad F_y := \frac{\partial F}{\partial y}$$

khác 0 tại $$P$$ thì tiếp tuyến tại $$P$$ tới đường cong được cho bởi phương trình:

$$F_x(a, b)(x - a) + F_y(a, b)(y - b) = 0. \qquad (2)$$

Có nhiều cách để lý giải điều này. Cách đơn giản nhất là thông qua khai triển Taylor đối với $$F$$ tại điểm $$P(a, b)$$. Do $$F(a, b) = 0$$ nên khai triển này có dạng:

$$F(x, y) = F_1(x - a, y - b) + F_2(x - a, y - b) + \ldots,$$

trong đó $$F_1(x - a, y - b) = F_x(a, b)(x - a) + F_y(a, b)(y - b)$$, còn các số hạng $$F_2(x - a, y - b) \ldots$$ có bậc cao hơn theo $$x - a$$ và $$y - b$$. Do tiếp tuyến tới một đường cong tại một điểm $$P$$ trên đường cong mô tả *xấp xỉ tuyến tính* của phần đường cong tại xung quanh điểm $$P$$, ta kết luận, phương trình của tiếp tuyến được cho bởi công thức (2).

Nhận xét rằng khai triển Taylor của một đa thức thực ra chính là sắp xếp các đơn thức theo lũy thừa tăng dần, sau khi đã đổi biến đưa điểm đang xét về gốc tọa độ: $$(x, y) \mapsto (x - a, y - b)$$.

> *Một điểm trên đường cong $$F$$ được gọi là **điểm đơn** nếu ít nhất một đạo hàm riêng của $$F$$ tại điểm đó khác 0.*

**Ví dụ.** Khai triển Taylor của đa thức $$F(x, y) = x^2 + y^2$$ tại điểm $$A(1, 2)$$ được cho bởi

$$F(x, y) = ((x - 1) + 1)^2 + ((y - 2) + 2)^2 = F(1, 2) + [2(x - 1) + 4(y - 2)] + [(x - 1)^2 + (y - 2)^2].$$

Do điểm $$A(1, 2)$$ nằm trên đường cong $$F - 5 = 0$$ nên tiếp tuyến tại đó được cho bởi phương trình

$$2(x - 1) + 4(y - 2) = 0.$$

### 4. Điểm bội và tiếp tuyến

Một điểm trên đường cong $$F$$ được gọi là điểm bội nếu nó không phải là điểm đơn. Trước tiên ta sẽ xét trường hợp $$F$$ là một đa thức bất khả quy trong $$\mathbb{C}[x, y]$$. Để đơn giản ta sẽ giả thiết điểm đang xét là gốc tọa độ $$O(0, 0)$$. Các hình vẽ dưới đây mô tả "phần thực" của một số đường cong tại lân cận điểm $$O$$:

Nhắc lại rằng nếu điểm $$O(0, 0)$$ là điểm bội của $$F(x, y)$$ khai triển Taylor của $$F$$ tại $$O$$ có dạng

$$F = F_m + F_{m+1} + \ldots, \quad m \ge 2,$$

trong đó $$F_i$$ là các đa thức thuần nhất bậc $$i$$ theo $$x$$ và $$y$$.

![Hình 4: Các đường cong với kỳ dị tại O(0,0)](/public/pi/tap7-so01-02/figures/fig07-bezout-hinh4-ky-di.svg)

*Hình 4. Các đường cong với kỳ dị tại $$O(0, 0)$$.*

Trong các đồ thị ở hình 4, giá trị $$m$$ tương ứng là $$2, 2, 3, 4$$. Phương trình $$F_m = 0$$ tương ứng là:

$$y^2 = 0$$
$$x^2 - y^2 = 0$$
$$3x^2 y - y^3 = 0$$
$$4x^2 y^2 = 0.$$

Các phương trình này xác định các chùm đường thẳng (bao gồm cả đường thẳng kép) là các tiếp tuyến tới đường cong tại $$O$$.

Ta thấy giá trị của $$m$$ ứng với số các tiếp tuyến tới đường cong tại điểm $$O$$. Lý giải cho điều này rất đơn giản.

> *Trong một lân cận đủ nhỏ của $$O$$, $$F$$ được xấp xỉ bởi $$F_m$$, do đó đường cong $$F$$ được xấp xỉ bởi đường cong $$F_m$$.*

Mở rộng phân tích ở trên cho một điểm bất kỳ trên đường cong ta có định nghĩa sau. Cho $$F \in \mathbb{C}[x, y]$$ là đa thức bất khả quy và $$P(a, b)$$ là một điểm trên đường cong $$F$$.

> *Bội của $$P$$ trên đường cong, ký hiệu là $$\mu_P(F)$$, là lũy thừa nhỏ nhất trong khai triển Taylor của $$F$$ tại $$P$$;*
>
> $$F(x, y) = F_m(x - a, y - b) + F_{m+1}(x - a, y - b) + \ldots$$
>
> *Phương trình $$F_m(x - a, y - b) = 0$$ xác định các đường thẳng tiếp xúc với đường cong tại $$P$$.*

Nếu hai đường cong $$F$$ và $$G$$ cắt nhau tại điểm $$P$$, thì bội giao tại $$P$$ của hai đường cong phụ thuộc vào vị trí tương đối của các tiếp tuyến của hai đường cong. Trong trường hợp các tiếp tuyến là đôi một phân biệt thì bội giao sẽ là tích của số các tiếp tuyến. Nhưng trong trường hợp có sự trùng lặp thì vấn đề chưa rõ ràng.

Về nguyên tắc, để xác định được bội giao, người ta thực hiện một phép biến dạng nhỏ hai đường cong tại lân cận của giao điểm, sau đó đếm số giao điểm của hai đường cong trong lân cận đó. Đó là phương pháp của Giải tích. Trong Hình học Đại số, ta sẽ sử dụng tiếp cận khác, trong đó ta sẽ trừu tượng hóa vấn đề lên để qua đó nhìn thấy sâu hơn bản chất của nó. Bội giao của hai đường cong sẽ được nhìn nhận như chiều của các không gian véc tơ. Công cụ để triển khai việc này là *vành địa phương*.

### 5. Vành địa phương và bội của điểm trên đường cong

Thay vì xác định bội của một điểm trên đường cong như là số các giao điểm nào đó, ta có thể xác định số bội này thông qua vành địa phương. Ý tưởng mấu chốt ở đây là vành địa phương tại một điểm trên đường cong *chứa toàn bộ thông tin về hình học* của đường cong trong lân cận của điểm đó. Sau khi đã nhìn thấy điều đó thì việc xây dựng các công thức là vấn đề mang tính kỹ thuật.

Nhắc lại rằng số bội của một điểm $$P$$ trên đường cong $$F$$ được xác định nhờ khai triển Taylor của $$F$$ tại điểm đó. Ta sẽ định nghĩa số bội này thông qua số chiều của các không gian véc tơ được xây dựng từ vành địa phương của $$P$$. Ưu điểm của cách làm này là nó cho một mô tả trừu tượng về số bội, cho chúng ta hiểu biết sâu sắc hơn về nó, để từ đó cho phép phát triển những phương pháp hiện đại hơn khi nghiên cứu số bội.

*Vành địa phương tại một điểm trong mặt phẳng affine (phức)* được hiểu là tập các hàm số xác định trên một lân cận nào đó của điểm đã cho. Do ta chỉ xét các hàm "đại số" nên định nghĩa của một hàm địa phương là như sau.

> *Vành địa phương $$\mathcal{O}_P$$ tại điểm $$P(a, b)$$ trong mặt phẳng affine là tập hợp các phân thức đại số $$F/G$$ với tính chất $$G(P) := G(a, b) \neq 0$$.*

Tập hợp các phân thức trong $$\mathcal{O}_P$$ triệt tiêu tại $$P$$ lập thành ideal cực đại duy nhất trong vành này, ký hiệu là $$\mathfrak{m}_P$$.

$$\mathfrak{m}_P = \{F/G \mid F(P) = 0, G(P) \neq 0\}.$$

Trong Đại số Giao hoán, một vành với duy nhất ideal cực đại được gọi là **vành địa phương**.

Cho $$P(a, b)$$ là một điểm trên đường cong bất khả quy $$F$$. Các hàm địa phương trên mặt phẳng affine tại $$P$$ khi hạn chế lên đường cong này xác định các hàm địa phương trên đó. Ta nhận thấy rằng hai hàm khi hạn chế lên đường cong sẽ bằng nhau nếu chúng sai khác nhau bởi một bội số của $$F$$. Do đó,

> *vành các hàm địa phương tại $$P$$ trên đường cong $$F$$ là vành thương $$\mathcal{O}_P(F) := \mathcal{O}_P / (F)$$,*

trong đó $$(F)$$ là ideal sinh bởi $$F$$ trong vành $$\mathcal{O}_P$$. Vành $$\mathcal{O}_P(F)$$ cũng là vành địa phương với ideal cực đại duy nhất: $$\mathfrak{m}_P(F) = \mathfrak{m}_P / (F)$$.

**Mệnh đề 4** *(Bội của điểm trên đường cong).* *Cho $$F \in \mathbb{C}[x, y]$$ là đa thức bất khả quy và $$P$$ là một điểm trên đường cong $$F$$. Khi đó với mọi $$n \ge \mu := \mu_P(F)$$ ta có*

$$\dim_{\mathbb{C}} \mathcal{O}_P(F) / (\mathfrak{m}_P(F)^n) = \mu \cdot n - \binom{\mu}{2}.$$

Trong trường hợp $$P$$ là một điểm đơn trên đường cong, nghĩa là $$\mu_P(F) = 1$$, từ công thức trên ta suy ra:

$$\dim_{\mathbb{C}} \mathfrak{m}_P(F)^n / \mathfrak{m}_P(F)^{n+1} = 1$$

với mọi $$n$$.

### 6. Giao điểm của hai đường cong

Xét hai đường cong $$F$$ và $$G$$. Khi đó hệ phương trình

$$\begin{cases} F = 0 \\ G = 0 \end{cases}$$

xác định tập giao của hai đường cong này.

**Định lý 5.** *Giả thiết hai đường cong $$F$$ và $$G$$ không chứa chung một thành phần, khi đó chúng giao nhau tại một tập hữu hạn điểm.*

*Chứng minh.* Theo giả thiết thì hai đa thức $$F$$ và $$G$$ không có ước chung trong $$\mathbb{C}[x, y]$$. Khi đó hai đa thức này cũng không có ước chung trong $$\mathbb{C}(x)[y]$$ – tập các đa thức theo $$y$$ với hệ số trong $$\mathbb{C}(x)$$. Từ đó, theo bổ đề Bézout, tồn tại hai đa thức $$A$$ và $$B$$ trong $$\mathbb{C}(x)[y]$$ sao cho

$$1 = AF + BG.$$

Sau khi quy đồng mẫu số các hệ số của $$A$$ và $$B$$ ta thu được đẳng thức

$$C = A'F + B'G,$$

với $$0 \neq C \in \mathbb{C}[x]$$, $$A', B' \in \mathbb{C}[x, y]$$. Như vậy nghiệm của hệ $$(F = 0, G = 0)$$ có tọa độ theo trục $$x$$ là nghiệm của đa thức *một biến* $$C$$, do đó là tập hữu hạn. Lý luận tương tự đối với tọa độ $$y$$ ta suy ra điều phải chứng minh.

### 7. Xạ ảnh hóa mặt phẳng affine

Trong mặt phẳng affine phức, tồn tại các đường cong không giao nhau tại điểm nào, ví dụ hai đường thẳng song song. Đây có thể được hiểu như một trường hợp *suy biến*. Xét hệ sau:

$$\begin{cases} \alpha x + y + 1 = 0 \\ y = 0 \end{cases}$$

Với mọi $$\alpha \neq 0$$, hệ có duy nhất nghiệm, với $$\alpha = 0$$, hệ vô nghiệm.

Ta hình dung khi $$\alpha$$ tiến tới 0, giao điểm của hai đường thẳng $$y = 0$$ và $$\alpha x + y + 1 = 0$$ *chạy ra vô cùng*. Ta sẽ bổ sung *điểm ở vô cùng* này vào mặt phẳng affine. Mỗi đường thẳng trên mặt phẳng affine sẽ xác định một điểm ở vô cùng. Hai đường thẳng song song cùng xác định một điểm tại vô cùng là điểm mà chúng cắt nhau.

Mặt phẳng affine bổ sung thêm các điểm ở vô cùng được gọi là *mặt phẳng xạ ảnh*. Các điểm trong mặt phẳng xạ ảnh (thực hoặc phức) được mô tả thuận tiện nhất thông qua các tọa độ thuần nhất. Một tọa độ thuần nhất là một dãy tỷ lệ $$[a_0 : a_1 : a_2]$$ trong đó có ít nhất một trong các tọa độ $$a_i \neq 0$$. Nhắc lại rằng hai dãy tỷ lệ $$[a_0 : a_1 : a_2]$$ và $$[b_0 : b_1 : b_2]$$ được gọi là bằng nhau nếu tồn tại $$\lambda \neq 0$$ sao cho

$$a_i = \lambda b_i, \quad i = 0, 1, 2.$$

Một điểm trong mặt phẳng affine với tọa độ $$(a_0, a_1)$$ sẽ có tọa độ thuần nhất $$[a_0 : a_1 : 1]$$. Các điểm ở vô cùng có tọa độ dạng $$[a_0 : a_1 : 0]$$ (với ít nhất một trong hai số $$a_0, a_1$$ khác 0). Điểm này ứng với đường thẳng chứa các điểm $$(\lambda a_0, \lambda a_1)$$ trên mặt phẳng affine.

Các đường thẳng trong không gian xạ ảnh thông thường được tạo thành từ một đường thẳng trong không gian affine và một điểm ở vô cùng. Ngoại lệ duy nhất là đường thẳng ở vô cùng – nó bao gồm tất cả các điểm ở vô cùng. Phương trình đường thẳng trong mặt phẳng xạ ảnh có dạng

$$aX + bY + cZ = 0,$$

trong đó có ít nhất một trong các hệ số $$a, b, c$$ khác 0. Phương trình $$Z = 0$$ xác định *đường thẳng ở vô cùng* – rõ ràng các nghiệm của nó có dạng $$[a : b : 0]$$.

Với mỗi đa thức $$F \in \mathbb{C}[x, y]$$, ta định nghĩa đa thức $$\widehat{F}(X, Y, Z) \in \mathbb{C}[X, Y, Z]$$ theo công thức

$$\widehat{F}(X, Y, Z) := Z^{\deg F} F(X/Z, Y/Z).$$

Trong đa thức $$\widehat{F}$$ tất cả các đơn thức đều có cùng bậc, chính là bậc của đa thức $$F$$ ban đầu. Ta nói $$\widehat{F}$$ là một *đa thức thuần nhất*. Các điểm trong mặt phẳng xạ ảnh với tọa độ thuần nhất là nghiệm của phương trình

$$\widehat{F}(X, Y, Z) = 0$$

xác định một đường cong trong không gian xạ ảnh, được gọi là *xạ ảnh hóa* của đường cong $$F$$.

Các điểm ở vô cùng của đường cong xạ ảnh hóa ứng với nghiệm chung của hai phương trình $$\widehat{F} = 0, Z = 0$$. Hay nói cách khác, là nghiệm của phương trình

$$\widehat{F}(X, Y, 0) = 0.$$

Xét khai triển Taylor của $$F$$ tại $$(0, 0)$$:

$$F = F_0 + F_1 + \ldots + F_m.$$

Khi đó $$F_i$$ là tổng tất cả các đơn thức bậc $$i$$ trong $$F$$. Do đó

$$\widehat{F}(X, Y, 0) = F_m(X, Y).$$

Vậy các điểm ở vô cùng của $$F$$ là các điểm có tọa độ thuần nhất $$[a : b : 0]$$ trong đó $$(a, b)$$ là nghiệm không tầm thường của $$F_m = 0$$.

**Ví dụ.** Xét đường cong $$xy - 1 = 0$$. Xạ ảnh hóa ta thu được đường cong

$$XY - Z^2 = 0.$$

Giao của nó với đường thẳng ở vô cùng $$Z = 0$$ được xác định bởi phương trình $$XY = 0$$. Vậy ta có hai điểm $$[1 : 0 : 0]$$ và $$[0 : 1 : 0]$$ ứng với hai tập nghiệm $$(a, 0)$$ và $$(0, b)$$ của phương trình trên. Hai điểm ở vô cùng này tương ứng với điểm $$(0, 0, 0)$$ trên mặt paraboloid tròn xoay mô tả ở mục 1 (điểm còn lại là điểm ở vô cùng của mặt paraboloid).

Trong mặt phẳng xạ ảnh phức, hai đường thẳng bất kỳ luôn cắt nhau. Điều này cũng đúng với các đường cong bất kỳ.

**Mệnh đề 6.** *Hai đường cong đại số trong mặt phẳng xạ ảnh luôn giao nhau.*

### 8. Bội giao của hai đường cong tại một điểm

Chúng ta sẽ minh họa định nghĩa bội giao của hai đường cong bất khả quy $$F$$ và $$G$$ tại một điểm $$P$$ trong trường hợp $$P$$ là điểm đơn trên $$F$$. Giả thiết $$P$$ là gốc tọa độ. Trong một lân cận đủ nhỏ của $$P$$, $$F$$ có thể được xấp xỉ bởi một đường thẳng, giả sử là $$x = 0$$. Khi đó số giao điểm của hai đường cong tại $$P$$ bằng số nghiệm (kể cả bội) của phương trình

$$G(0, y) = 0$$

trong một lân cận của 0. Như vậy ta có thể thay $$G$$ bằng cách nhân với một hàm không triệt tiêu trong một lân cận của $$P$$ mà không làm thay đổi số nghiệm. Chẳng hạn, ta có thể biến đổi $$G$$ để

$$G(0, y) = \prod_{j=1}^d (y - b_j),$$

với các số $$b_j$$ nằm trong một lân cận đủ nhỏ của 0, với $$d$$ là số giao điểm. Theo tinh thần ở mục trước $$d$$ chính là chiều của không gian véc tơ

$$\mathcal{O}_P / (F, G).$$

Đây là cơ sở cho định nghĩa sau.

> *Bội giao của hai đường cong $$F$$ và $$G$$ tại điểm $$P$$ được định nghĩa là số*
>
> $$\mu_P(F, G) := \dim_{\mathbb{C}} \mathcal{O}_P / (F, G).$$

Đối với mọi điểm $$B$$ không là giao điểm ta định nghĩa $$\mu_B(F, G) = 0$$. Ta có các tính chất cơ bản sau đây của bội giao.

(1) Nếu các đa thức $$G$$ và $$H$$ không có ước chung với $$F$$ thì

$$\mu_P(F, GH) = \mu_P(F, G) + \mu_P(F, H).$$

(2) $$\mu_P(F, G) \ge \mu_P(F) \cdot \mu_P(G)$$ với dấu bằng xảy ra khi và chỉ khi $$F$$ và $$G$$ không có chung tiếp tuyến tại $$P$$;

(3) Nếu $$P$$ là điểm đơn trên $$F$$ thì $$\mu_P(F, G)$$ bằng định giá của $$G$$ trong vành $$\mathcal{O}_P(F)$$.

**Định lý 7 (Bézout).** *Cho $$\widehat{F} = 0$$ và $$\widehat{G} = 0$$ là hai đường cong trong mặt phẳng xạ ảnh với bậc tương ứng là $$m$$ và $$n$$. Giả sử chúng không có thành phần chung. Khi đó*

$$\sum_P \mu_P(\widehat{F}, \widehat{G}) = m \cdot n.$$

Giả sử giao điểm của $$\widehat{F} = 0$$ và $$\widehat{G} = 0$$ đều nằm trong mặt phẳng affine $$Z \neq 0$$. Khi đó định lý Bézout là hệ quả của hai mệnh đề:

(1) Đặt $$F(x, y) := \widehat{F}(x, y, 1)$$, $$G(x, y) := \widehat{G}(x, y, 1)$$, thì

$$\sum_P \mu_P(\widehat{F}, \widehat{G}) = \dim_{\mathbb{C}} R / (F, G);$$

(2) Nếu hai đường cong $$F$$ và $$G$$ không giao nhau tại vô cùng thì

$$\dim_{\mathbb{C}} \mathbb{C}[x, y] / (F, G) = m \cdot n.$$

Mệnh đề (1) là hệ quả của đẳng cấu

$$\varphi : \mathbb{C}[x, y] / (F, G) \simeq \prod_P \mathcal{O}_P / (F, G).$$

Nói cách khác, **vành tọa độ** của giao hai đường cong là tích của các vành địa phương tại mỗi giao điểm.

Mệnh đề (2) được rút ra từ **dãy khớp** sau đây. Đặt $$R := \mathbb{C}[x, y]$$ và $$R_d$$ là tập các đa thức trong $$R$$ với bậc $$< d$$. Với mỗi $$d \ge m + n$$, dãy các ánh xạ tuyến tính sau là khớp (nghĩa là ảnh của ánh xạ trước trùng với hạch của ánh xạ sau):

$$0 \longrightarrow R_{d-m-n} \xrightarrow{\ \beta\ } R_{d-m} \oplus R_{d-n} \xrightarrow{\ \alpha\ } R_d \xrightarrow{\ \pi\ } R / (F, G) \longrightarrow 0$$

trong đó

$$\alpha : (A, B) \longmapsto AF + BG,$$
$$\beta : C \longmapsto (CG, -CF),$$

còn $$\pi$$ là hạn chế của ánh xạ thương lên $$R_d$$. Từ đó, bằng cách so sánh số chiều ta có

$$\dim_{\mathbb{C}} \operatorname{im} \pi = \dim_{\mathbb{C}} R_d - \dim_{\mathbb{C}} \ker \pi = \dim_{\mathbb{C}} R_d - \dim_{\mathbb{C}} \operatorname{im} \alpha = \dim_{\mathbb{C}} R_d - \dim_{\mathbb{C}} R_{d-m} - \dim_{\mathbb{C}} R_{d-n} + \dim_{\mathbb{C}} R_{d-m-n}.$$

Do

$$\dim_{\mathbb{C}} R_k = \binom{k + 1}{2}$$

ta thu được

$$\dim_{\mathbb{C}} \operatorname{im} \pi = m \cdot n.$$

Nhận xét rằng trong các chứng minh đều xuất hiện biểu thức dạng

$$AF + BG.$$

Biểu thức này rõ ràng có nguồn gốc từ khai triển Bézout cũng như liên quan tới kết thức của hai đa thức.

**Lời cảm ơn:** Tác giả trân trọng cảm ơn TS. Nguyễn Đăng Hợp và TS. Đào Văn Thịnh đã đọc kỹ và có nhiều góp ý giá trị giúp hoàn thiện bài viết.

### Tài liệu tham khảo

[1] W. Fulton. *Algebraic curves, An Introduction to Algebraic Geometry*, 2008. https://dept.math.lsa.umich.edu/~wfulton/CurveBook.pdf

[2] A. Gathmann. *Plane Algebraic Curves*, TU Kaiserslautern 2018. https://www.mathematik.uni-kl.de/~gathmann/class/curves-2018/curves-2018.pdf

[3] Ngô Việt Trung. *Nhập môn Đại số Giao hoán & Hình học Đại số*, NXB Khoa học Tự nhiên và Công nghệ, 2012.
