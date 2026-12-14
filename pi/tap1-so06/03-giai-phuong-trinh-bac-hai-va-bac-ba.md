---
layout: pi_article
issue_slug: "tap1-so06"
volume: 1
issue: 6
year: 2017
slug: "03-giai-phuong-trinh-bac-hai-va-bac-ba"
section: "Toán học từ cổ điển đến hiện đại"
title: "Giải phương trình bậc hai và bậc ba"
author: "Ngô Bảo Châu"
pages: "8-12"
lang: vi
permalink: /pi/tap1-so06/03-giai-phuong-trinh-bac-hai-va-bac-ba/
---

Bài toán tìm nghiệm phương trình đại số một ẩn xuất hiện rất sớm trong lịch sử toán học. Phương trình bậc hai được biết đến và tìm hiểu bởi hầu hết các nền văn minh cổ đại, từ Babylon, Ai Cập, Hy Lạp, Trung Hoa, cho đến khi nhà toán học Ấn Độ Brahmagupta tìm ra lời giải tổng quát. Sự phát triển của toán học dường như bị chững lại trong suốt thời kỳ trung cổ. Phải đợi đến Phục hưng, lời giải phương trình bậc ba mới được tìm ra bởi nhà toán học Ý Tartaglia, rồi sau đó là phương trình bậc bốn bởi Ferrari. Lời giải của Tartaglia và Ferrari phức tạp, có nhiều phép đổi biến lắt léo. Phải nhờ vào Lagrange người ta mới hiểu được bản chất phương pháp của Tartaglia và Ferrari. Tiếp bước Lagrange, Galois giải quyết trọn vẹn bài toán giải phương trình đại số một ẩn, và nhờ đó đặt nền móng cho đại số trừu tượng, một nhánh mới của toán học.

Chúng ta thường biết đến Galois như người đầu tiên chứng minh được rằng phương trình tổng quát bậc từ năm trở lên không có lời giải bằng căn thức. Trong bài viết này, chúng ta sẽ đặt mình vào vị trí của Lagrange để tìm hiểu lời giải phương trình bậc ba dưới ánh sáng của lý thuyết Galois. Qua đó chúng ta sẽ hiểu tại sao phương trình bậc năm trở lên không thể giải được bằng căn thức.

Để đọc bài viết này, người đọc cần được trang bị một số khái niệm cơ bản về đại số đại cương và đại số tuyến tính. Người đọc không nhất thiết phải nắm được các định lý khó và sâu sắc, nhưng cần hiểu nghĩa của một số thuật ngữ cơ bản như nhóm, vành, trường, không gian vector...

Ta sẽ cố định một trường $$k$$, và để loại bỏ những phiền phức không thuộc về bản chất của vấn đề, ta giả thiết $$k$$ có đặc số 0. Để tránh phiền phức trong thảo luận về căn thức, ta cũng không giả thiết rằng $$k$$ chứa đủ căn của đơn vị. Ta chỉ cần giả thiết $$k$$ chứa căn bậc ba nguyên thủy của đơn vị: tồn tại $$j \in k$$ khác 1 sao cho $$j^3 = 1$$, vì bài viết này hạn chế ở phương trình bậc ba.

## Công thức Vieta và đa thức đối xứng

Nếu $$t^n - a_1 t^{n-1} + \dots + (-1)^n a_n$$ là một đa thức tổng quát bậc $$n$$ với biến $$t$$ và $$x_1, \dots, x_n$$ là các nghiệm của nó, thì ta có đẳng thức:

$$t^n - a_1 t^{n-1} + \dots + (-1)^n a_n = (t - x_1)\dots(t - x_n).$$

Bằng cách cân bằng hệ số ở hai vế, ta có công thức Vieta

$$a_1 = x_1 + \dots + x_n,$$

$$a_2 = x_1 x_2 + x_1 x_3 + \dots + x_{n-1} x_n,$$

$$\dots$$

$$a_n = x_1 \dots x_n.$$

Giải phương trình tổng quát

$$t^n - a_1 t^{n-1} + \dots + (-1)^n a_n = 0$$

có nghĩa là tìm biểu thức đại số với căn thức để biểu diễn $$x_1, \dots, x_n$$ qua $$a_1, \dots, a_n$$.

Ký hiệu

$$R = k[x_1, \dots, x_n]$$

là vành các đa thức biến $$x_1, \dots, x_n$$ với hệ số trong trường $$k$$. Ký hiệu $$L = k(x_1, \dots, x_n)$$ là trường các thương của $$R$$, tức là trường các phân thức với biến $$x_1, \dots, x_n$$. Nhóm $$\mathfrak{S}_n$$ các hoán vị tác động lên $$R$$ và $$L$$ bằng cách hoán vị các biến $$x_1, \dots, x_n$$. Một phần tử $$f \in R$$ được gọi là đa thức đối xứng nếu $$\sigma(f) = f$$ với mọi $$\sigma \in \mathfrak{S}_n$$. Dễ thấy $$a_1, \dots, a_n \in R$$ cho bởi công thức Vieta là các đa thức đối xứng. Định lý cơ bản trong lý thuyết đa thức đối xứng khẳng định rằng, vành $$R^{\mathfrak{S}_n}$$ các đa thức đối xứng chính là vành

$$A = k[a_1, \dots, a_n]$$

các đa thức với biến $$a_1, \dots, a_n$$ và trường $$K = L^{\mathfrak{S}_n}$$ các phân thức đối xứng là trường $$K = k(a_1, \dots, a_n)$$ các thương của $$A$$, tức là trường các phân thức với biến $$a_1, \dots, a_n$$. Lưu ý rằng, xem như không gian vector trên $$K$$ thì $$L$$ có chiều bằng $$n!$$, tức là mở rộng trường $$L$$ của $$K$$ có bậc bằng $$n!$$.

Đa số các công thức phức tạp xuất hiện trong việc giải phương trình đại số một ẩn số có nguồn gốc từ việc biểu diễn một đa thức đối xứng với biến $$x_1, \dots, x_n$$ như một đa thức với biến $$a_1, \dots, a_n$$. Công đoạn này có thể thực hiện bằng thuật toán và thực ra không phải là khó khăn cốt lõi.

Bài toán giải phương trình một ẩn số bằng căn thức có thể quy về nghiên cứu mở rộng trường $$L/K$$. Thay vì việc nghiên cứu trường hợp tổng quát, trong bài viết này chúng ta sẽ hạn chế vào các trường hợp cụ thể $$n = 2$$ và $$n = 3$$. Hiểu rõ trường hợp bậc hai và ba, bạn đọc sẽ có thể tự nghiên cứu tìm cách giải phương trình bậc bốn và trả lời câu hỏi tại sao phương trình tổng quát bậc năm và bậc cao hơn thì không thể giải được bằng căn thức.

## Phương trình bậc hai

Vào thế kỷ thứ bảy trước công nguyên, nghiệm của phương trình bậc hai tổng quát

$$x^2 - a_1 x + a_2 = 0 \tag{1}$$

đã được Brahmagupta tìm ra ở dạng

$$\frac{a_1 \pm \sqrt{a_1^2 - 4a_2}}{2} \tag{2}$$

với $$\Delta = a_1^2 - 4a_2$$ là biệt thức của phương trình bậc hai. Nếu $$x_1, x_2$$ là hai nghiệm của (1), ta có $$\Delta = (x_1 - x_2)^2$$.

Chúng ta sẽ xem xét công thức này từ góc độ mở rộng trường. Trong trường hợp $$n = 2$$, trường $$L = k(x_1, x_2)$$ là không gian vector trên trường $$K = k(a_1, a_2)$$ với số chiều bằng hai. Nhóm hoán vị $$\mathfrak{S}_2$$ có hai phần tử bao gồm phần tử đơn vị và hoán vị $$\sigma$$ tác động lên $$L$$ theo công thức $$\sigma(x_1) = x_2$$ và $$\sigma(x_2) = x_1$$.

Ta có thể coi $$\sigma$$ như một biến đổi $$K$$-tuyến tính của không gian vector $$L$$ thoả mãn $$\sigma^2 = 1$$. Ta phân tích $$L$$ thành tổng trực tiếp của hai không gian con

$$L = L^+ \oplus L^-$$

với $$L^+$$ là không gian con các vector $$v \in L$$ thoả mãn $$\sigma(v) = v$$ và $$L^-$$ là không gian con các vector $$v \in L$$ thoả mãn $$\sigma(v) = -v$$. Ta biết $$L^+ = K$$ và $$L^-$$ là không gian $$K$$-vector một chiều sinh bởi phần tử $$\delta = x_1 - x_2$$. Vì $$\delta \in L^-$$, ta có $$\delta^2 \in L^+$$ và vì thế $$\Delta = \delta^2$$ là một phần tử của $$K$$. Tính toán cụ thể cho ta công thức $$\Delta = a_1^2 - 4a_2$$ nhưng nên lưu ý rằng điểm quan trọng là $$\Delta$$ là một phần tử của $$K$$, còn công thức tường minh biểu diễn $$\Delta$$ như đa thức với biến $$a_1, a_2$$ thực ra không quan trọng lắm.

Công thức (2) có thể xem như cách phân tích $$x_1 \in L$$ thành tổng

$$x_1 = \frac{x_1 + x_2}{2} + \frac{x_1 - x_2}{2} = \frac{a_1}{2} + \frac{\delta}{2}$$

với $$(x_1 + x_2)/2 \in L^+ = K$$ và $$(x_1 - x_2)/2 \in L^- = K\delta$$. Nghiệm $$x_1$$ viết được thành tổng của một phần tử thuộc $$K$$ và một phần tử có bình phương trong $$K$$. Như vậy ta biểu diễn được nghiệm $$x_1$$ như biểu thức đại số với căn bậc hai với các biến $$a_1, a_2$$.

## Phương trình bậc ba

Trong trường hợp $$n = 3$$, $$L = k(x_1, x_2, x_3)$$ là mở rộng bậc 6 của $$K = k(a_1, a_2, a_3)$$ với $$x_1, x_2, x_3$$ là nghiệm của phương trình

$$t^3 - a_1 t^2 + a_2 t - a_3 = 0. \tag{3}$$

Nhóm $$\mathfrak{S}_3$$ có 6 phần tử tác động lên $$L$$ bằng cách hoán vị các biến $$x_1, x_2, x_3$$.

Để giải phương trình bậc ba tổng quát, ta sẽ khảo sát nhóm đối xứng $$\mathfrak{S}_3$$. Ta sẽ ký hiệu một hoán vị cấp ba như ở ví dụ sau: $$(2, 3, 1)$$ là hoán vị $$x_1 \mapsto x_2, x_2 \mapsto x_3, x_3 \mapsto x_1$$. Nếu biểu diễn hoán vị như một đồ thị có hướng với đỉnh là $$x_1, x_2, x_3$$, đồ thị này sẽ là hợp của một số chu trình. Ví dụ đồ thị của hoán vị $$(2, 3, 1)$$ là một chu trình có độ dài bằng 3, trong khi đồ thị $$(2, 1, 3)$$ bao gồm chu trình $$(1, 2)$$ có độ dài bằng 2, và một chu trình có độ dài bằng 1. Sử dụng mô tả bằng chu trình, các phần tử của $$\mathfrak{S}_3$$ có thể được phân loại như sau:

- phần tử đơn vị $$(1, 2, 3)$$ có 3 chu trình độ dài bằng 1;
- các phần tử $$(2, 1, 3), (1, 3, 2), (3, 2, 1)$$ có 1 chu trình độ dài bằng 2 và 1 chu trình có độ dài bằng 1;
- các phần tử $$(2, 3, 1), (3, 1, 2)$$ có 1 chu trình có độ dài bằng 3.

Đồng cấu dấu $$\operatorname{sgn} : \mathfrak{S}_3 \to \{\pm 1\}$$ gán cho ba phần tử có 2-chu trình dấu $$-1$$ và gán cho ba phần tử còn lại dấu $$+1$$. Hạch của đồng cấu dấu $$\operatorname{sgn} : \mathfrak{S}_3 \to \{\pm 1\}$$ là nhóm luân phiên $$\mathfrak{A}_3$$. Nhóm này có 3 phần tử:

$$\mathfrak{A}_3 = \{(1, 2, 3), (2, 3, 1), (3, 1, 2)\}$$

và đẳng cấu với nhóm xích $$\mathbf{Z}/3\mathbf{Z}$$.

Nhờ vào nhóm luân phiên $$\mathfrak{A}_3$$, ta phát hiện ra một mở rộng trung gian $$M$$ nằm giữa $$K$$ và $$L$$:

$$K \subset M \subset L$$

với $$M$$ là các phần tử $$x \in L$$ sao cho $$\sigma(x) = x$$ với mọi $$\sigma \in \mathfrak{A}_3$$. Theo lý thuyết Galois, ta biết rằng $$M$$ là mở rộng bậc 2 của $$K$$, và $$L$$ là mở rộng bậc 3 của $$M$$. Bước cơ bản của giải phương trình (3) là mô tả tường minh mở rộng trung gian $$M$$.

Vì nhóm luân phiên $$\mathfrak{A}_3$$ là nhóm con chuẩn tắc của $$\mathfrak{S}_3$$, nhóm $$\mathfrak{S}_3$$ tác động lên $$M = L^{\mathfrak{A}_3}$$ thông qua đồng cấu dấu $$\operatorname{sgn} : \mathfrak{S}_3 \to \{\pm 1\}$$. Tác động của nhóm $$\{\pm 1\}$$ lên $$M$$ cho ta phân tích $$M$$ thành tổng trực tiếp

$$M = M_+ \oplus M_-$$

với $$M_+$$ bao gồm các phần tử $$x \in M$$ sao cho $$\varepsilon(x) = x$$ và $$M_-$$ bao gồm các phần tử $$x \in M$$ sao cho $$\varepsilon(x) = -x$$, với $$\varepsilon$$ là phần tử không tầm thường của nhóm $$\{\pm 1\}$$. Ta biết $$M_+ = K$$ và vì thế $$M_-$$ là không gian vector một chiều trên $$K$$.

Như trong trường hợp phương trình bậc hai, ta muốn xây dựng một phần tử cụ thể của không gian một chiều $$M_-$$. Phần tử của $$M_-$$ là các đa thức phản đối xứng, theo nghĩa với mọi $$x \in M_-$$ ta có $$\sigma(x) = \operatorname{sgn}(\sigma)x$$. Cách thông thường để xây dựng một đa thức phản đối xứng là bắt đầu từ một phần tử $$x \in L$$ bất kỳ và xét tổng đan dấu

$$\sum_{\sigma \in \mathfrak{S}_3} \operatorname{sgn}(\sigma)\sigma(x) \in M_-.$$

Đây hiển nhiên là một đa thức phản đối xứng. Đa thức phản đối xứng đơn giản nhất xây dựng bằng phương pháp này tương ứng với $$x = x_1 x_2^2$$. Ứng với nó ta có

$$\sum_{\sigma \in \mathfrak{S}_3} \operatorname{sgn}(\sigma)\sigma(x) = (x_1 - x_2)(x_2 - x_3)(x_3 - x_1) = \delta$$

là phần tử sinh của $$M_-$$ như không gian vector một chiều trên trường $$K$$. Bình phương của $$\delta \in M_-$$ là một phần tử

$$\Delta = \delta^2 \in K \tag{4}$$

gọi là biệt thức. Nếu tính toán cụ thể ta sẽ có được một công thức khá phức tạp biểu diễn $$\Delta$$ như một đa thức với biến $$a_1, a_2, a_3$$. Như đã nhận xét, việc $$\Delta = \delta^2$$ là một phần tử của $$K$$ quan trọng hơn việc biểu diễn nó tường minh như đa thức của $$a_1, a_2, a_3$$.

Ta có thể làm tương tự như thế với mở rộng bậc ba $$L/M$$. Ký hiệu $$\sigma = (2, 3, 1)$$ là phần tử sinh của nhóm luân phiên $$\mathfrak{A}_3$$. Vì $$M = L^{\mathfrak{A}_3}$$, ta có thể coi tác động của $$\sigma$$ lên $$L$$ như một biến đổi $$M$$-tuyến tính của $$L$$ xem như không gian vector có ba chiều trên $$M$$. Vì $$\sigma^3 = 1$$, ta có phân tích $$L$$ thành tổng trực tiếp

$$L = L_0 \oplus L_1 \oplus L_2$$

với $$L_r$$ là không gian các vector $$x \in L$$ sao cho $$\sigma(x) = j^r x$$ với mọi $$r \in \{0, 1, 2\}$$ và $$j \in k$$ là căn bậc ba nguyên thủy của đơn vị đã cho từ đầu. Ta biết $$L_0, L_1$$ và $$L_2$$ là các không gian vector một chiều trên $$M$$. Hiển nhiên $$L_0 = M$$. Ta xây dựng phần tử sinh của $$L_1$$ và $$L_2$$ bằng giải thức Lagrange

$$\xi_1 = j^2 x_1 + j x_2 + x_3 \quad \text{và} \quad \xi_2 = x_1 + j x_2 + j^2 x_3.$$

Vì $$\xi_1 \in L_1$$ và $$\xi_2 \in L_2$$ ta có $$\xi_1^3, \xi_2^3 \in M$$. Vì $$M = K \oplus M_-$$ ta có thể biểu diễn một cách duy nhất

$$\xi_1^3 = \alpha_1 + \beta_1 \delta \quad \text{và} \quad \xi_2^3 = \alpha_2 + \beta_2 \delta \tag{5}$$

với $$\alpha_1, \beta_1, \alpha_2, \beta_2 \in K$$ là các đa thức với biến $$a_1, a_2, a_3$$ có thể làm tường minh.

Đến đây bài toán giải phương trình bậc ba đã được giải quyết về cơ bản. Ta phân tích $$x_1$$ như tổ hợp tuyến tính của $$1, \xi_1$$ và $$\xi_2$$:

$$x_1 = \frac{x_1 + x_2 + x_3}{3} + \frac{x_1 + j^2 x_2 + j x_3}{3} + \frac{x_1 + j x_2 + j^2 x_3}{3} = \frac{a_1}{3} + \frac{j \xi_1}{3} + \frac{\xi_2}{3}$$

sau đó sử dụng công thức (5) cho lũy thừa bậc ba của $$\xi_1$$ và $$\xi_2$$, và sử dụng công thức (4) cho bình phương của $$\delta$$. Để có lời giải đầy đủ, cần biểu đạt các đại lượng $$\Delta, \alpha_1, \alpha_2, \beta_1, \beta_2$$ qua các đa thức với biến $$a_1, a_2, a_3$$.

## Phương trình bậc bốn

Điểm mấu chốt của lời giải tổng quát cho phương trình bậc ba không nằm trong những tính toán tương đối phức tạp với đa thức đối xứng, mà ở cấu trúc của nhóm hoán vị $$\mathfrak{S}_3$$. Nhóm hoán vị $$\mathfrak{S}_3$$ có nhóm con chuẩn tắc là nhóm luân phiên $$\mathfrak{A}_3 \simeq \mathbf{Z}/3\mathbf{Z}$$ với nhóm thương là $$\{\pm 1\}$$.

Trong trường hợp phương trình bậc bốn, $$L/K$$ là một mở rộng trường bậc 24. Nhóm tác động lên $$L$$ là nhóm $$\mathfrak{S}_4$$ có 24 phần tử. Để giải phương trình bậc 4 bằng căn thức ta cần nghiên cứu cấu trúc của $$\mathfrak{S}_4$$. Ta có thể xây dựng các nhóm con chuẩn tắc của $$\mathfrak{S}_4$$

$$0 \subset G_1 \subset G_2 \subset \mathfrak{S}_4$$

với $$G_1 = \mathbf{Z}/2\mathbf{Z} \times \mathbf{Z}/2\mathbf{Z}$$, $$G_2/G_1 = \mathbf{Z}/3\mathbf{Z}$$ và $$\mathfrak{S}_4/G_2 = \mathbf{Z}/2\mathbf{Z}$$. Từ đó ta xây dựng được các mở rộng trung gian giữa $$L/K$$

$$K \subset K_1 \subset K_2 \subset L$$

với $$K_1 = L^{G_2}$$ và $$K_2 = L^{G_1}$$. Các mở rộng trung gian này đều ổn định dưới tác động của $$\mathfrak{S}_4$$ có bậc $$[K_1 : K] = 2$$, $$[K_2 : K_1] = 3$$ và $$[L : K_2] = 4$$. Sau đó, ta có thể suy luận hoàn toàn tương tự như trong trường hợp phương trình bậc ba.

Phương pháp này không thực hiện được với phương trình bậc năm trở lên vì nhóm luân phiên $$\mathfrak{A}_n$$ của $$\mathfrak{S}_n$$ là nhóm đơn với mọi $$n \ge 5$$. Nhờ vào lý thuyết Galois, chúng ta biết rằng không chỉ phương pháp trình bày ở trên không thực hiện được mà việc giải bằng căn thức phương trình tổng quát bậc năm và bậc cao hơn là không thể.
