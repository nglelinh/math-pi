---
layout: pi_article
issue_slug: "tap7-so09"
volume: 7
issue: "9"
year: 2023
slug: "dinh-ly-phan-loai-mat-dong-trong-topo-hoc-phan-i"
section: "Đường vào Toán học"
title: "Định lý phân loại mặt đóng trong tôpô học (Phần I)"
author: "Nguyễn Mạnh Linh"
pages: "10-18"
lang: vi
permalink: /pi/tap7-so09/dinh-ly-phan-loai-mat-dong-trong-topo-hoc-phan-i/
---

*Nguyễn Mạnh Linh*[^1]

Định lý phân loại mặt đóng có lẽ là một trong những định lý cơ bản nhất của tôpô học. Trong ghi chú này, chúng ta giới thiệu và “chứng minh” định lý này một cách trực quan, bằng kiến thức toán học tối thiểu.

### 1. Một số định nghĩa tôpô

*Tôpô học* là lĩnh vực toán học nghiên cứu các hình dạng mà không quan tâm đến các đặc tính như khoảng cách hay diện tích... Thay vào đó, người ta quan tâm đến các đặc tính nội tại bất biến dưới các phép biến dạng liên tục nhưng không xé rách hay dán các hình dạng đó (các *tính chất tôpô*). Đối tượng làm việc của tôpô học là các *không gian tôpô*, đó là những tập hợp cùng với một cấu trúc cho phép ta nói về khái niệm gần nhau của các điểm cũng như khái niệm *lân cận* (nhưng không nhất thiết phải đo được khoảng cách giữa các điểm).

Cho $$X$$ là một không gian tôpô và $$x \in X$$ là một điểm. Nói chung, một lân cận của $$x$$ trong $$X$$ không phải là một tập con chứa $$x$$ bất kỳ của $$X$$. Đối với các không gian tôpô thông thường (chẳng hạn, trong toàn bộ ghi chú này), ta sẽ hiểu một cách không chính thức rằng một tập con $$U \subset X$$ là một lân cận của $$x$$ nếu $$x \in U$$ và ta có thể “di chuyển một cách tự do theo tất cả các hướng” xung quanh $$x$$ một khoảng đủ nhỏ sao cho vẫn nằm gọn trong $$U$$. Chẳng hạn, với $$X = \mathbb{R}$$ là đường thẳng thực, một tập con $$U \subset \mathbb{R}$$ là một lân cận của một số thực $$x$$ nếu nó chứa một khoảng $$(x - \varepsilon, x + \varepsilon)$$, với $$\varepsilon > 0$$ đủ nhỏ nào đó.

Định nghĩa sau đây sẽ đóng vai trò trung tâm trong việc xây dựng khái niệm mặt. Trong mặt phẳng $$\mathbb{R}^2$$, ta có khoảng cách giữa hai điểm $$x = (x_1, x_2)$$ và $$y = (y_1, y_2)$$, cho bởi công thức

$$\|x - y\| = \sqrt{(x_1 - y_1)^2 + (x_2 - y_2)^2}.$$

Ta định nghĩa *đĩa mở* với tâm $$x \in \mathbb{R}^2$$ và bán kính $$r > 0$$ bởi

$$\mathbb{D}(x, r) = \{y \in \mathbb{R}^2 : \|x - y\| < r\}$$

(đó là hình tròn tâm $$x$$ bán kính $$r$$ không kể biên), cũng như *đĩa đóng* tâm $$x$$ bán kính $$r$$ bởi

$$\overline{\mathbb{D}}(x, r) = \{y \in \mathbb{R}^2 : \|x - y\| \le r\}$$

(đó là hình tròn tâm $$x$$ bán kính $$r$$ kể cả biên). Với $$x = (0, 0)$$ là gốc tọa độ và $$r = 1$$, ta sẽ ký hiệu đơn giản $$\mathbb{D} = \mathbb{D}((0, 0), 1)$$, $$\overline{\mathbb{D}} = \overline{\mathbb{D}}((0, 0), 1)$$ và gọi chúng lần lượt là *đĩa mở đơn vị* và *đĩa đóng đơn vị*. Xét không gian $$X = \overline{\mathbb{D}}$$. Với $$x \in \mathbb{D}$$, một tập con của $$\overline{\mathbb{D}}$$ là một lân cận của $$x$$ nếu nó chứa một đĩa $$\mathbb{D}(x, r)$$ với $$r > 0$$ đủ nhỏ. Tuy nhiên, với $$x \in \overline{\mathbb{D}} \setminus \mathbb{D}$$, một tập con của $$\overline{\mathbb{D}}$$ là một lân cận của $$x$$ nếu nó chứa phần giao của một đĩa như vậy với $$\overline{\mathbb{D}}$$, giao này không phải là một đĩa.

![Lân cận của điểm trên R và trong đĩa đóng](/public/pi/tap7-so09/figures/fig09-topo-lan-can.svg)

*Hình 1–2: Lân cận của một điểm $$x \in \mathbb{R}$$ và lân cận trong $$\overline{\mathbb{D}}$$ của một điểm $$x \in \mathbb{D}$$ và một điểm $$x \in \overline{\mathbb{D}} \setminus \mathbb{D}$$.*

Đẳng thức là một khái niệm cơ bản của toán phổ thông, nó thể hiện sự đồng nhất tuyệt đối. Tuy nhiên, khi định nghĩa các đối tượng toán học có cấu trúc phức tạp hơn (các không gian tôpô chẳng hạn), để nói về sự giống nhau giữa chúng thì “bằng nhau” là một đòi hỏi quá đáng. Nó được thay bởi một định nghĩa rộng hơn là *đẳng cấu*, có thể hiểu là “về cơ bản là bằng nhau”. Trong ngữ cảnh của các không gian tôpô, sự đẳng cấu được thể hiện qua các *phép đồng phôi*. Trước hết, một ánh xạ $$f : X \to Y$$ giữa hai không gian tôpô được gọi là *liên tục* nếu với mỗi $$x \in X$$ và mỗi lân cận $$V \subset Y$$ của $$f(x)$$, tồn tại lân cận $$U \subset X$$ sao cho $$f(U) \subset V$$. Nói cách khác, khi $$y$$ thay đổi trên $$X$$, điểm $$f(y)$$ có thể gần (nằm trong lân cận nhỏ tùy ý của) $$f(x)$$, miễn là $$y$$ đủ gần $$x$$. Ta gọi $$f$$ là một *phép đồng phôi* nếu nó là một song ánh và ánh xạ ngược $$f^{-1} : Y \to X$$ cũng liên tục. Nếu tồn tại một phép đồng phôi như vậy, ta nói $$X$$ và $$Y$$ *đồng phôi* (với nhau) và viết $$X \approx Y$$. Ta có thể hiểu một phép đồng phôi là một biến dạng liên tục có thể đảo ngược: không xé rách, không dán không gian tôpô ban đầu (và quá trình ngược cũng là một biến dạng liên tục). Các thuộc tính của không gian tôpô được bảo toàn bởi các phép đồng phôi được gọi là các *bất biến tôpô*.

Chẳng hạn, trong mặt phẳng, xét (biên của) hình vuông đơn vị cho bởi phương trình $$\max\{\lvert x \rvert, \lvert y \rvert\} = 1$$ cũng như đường tròn đơn vị cho bởi phương trình $$x^2 + y^2 = 1$$. Chúng đồng phôi với nhau. Tương tự, mọi đa giác lồi trong mặt phẳng đều đồng phôi với đường tròn. Mọi đa diện lồi trong không gian $$3$$-chiều $$\mathbb{R}^3$$ đều đồng phôi với mặt cầu đơn vị

$$\mathbb{S} = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 + z^2 = 1\}.$$

Một ví dụ khác: đĩa mở đơn vị $$\mathbb{D} = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 < 1\}$$ đồng phôi với toàn bộ mặt phẳng $$\mathbb{R}^2$$ (mặc dù $$\mathbb{D}$$ có vẻ “hữu hạn” còn $$\mathbb{R}^2$$ thì vô hạn). Thật vậy, ánh xạ

$$f : \mathbb{D} \to \mathbb{R}^2, \quad f(x, y) = \left(\frac{x}{1 - x^2 - y^2}, \frac{y}{1 - x^2 - y^2}\right)$$

là một song ánh liên tục có ánh xạ ngược liên tục $$f^{-1} : \mathbb{R}^2 \to \mathbb{D}$$ cho bởi công thức

$$f^{-1}(x, y) = \left(\frac{2x}{1 + \sqrt{1 + 4(x^2 + y^2)}}, \frac{2y}{1 + \sqrt{1 + 4(x^2 + y^2)}}\right).$$

Tương tự, đoạn mở $$(0, 1)$$ đồng phôi với đường thẳng thực $$\mathbb{R}$$ (ta có thể xét $$f(x) = \frac{2x - 1}{x - x^2}$$).

Ta kết thúc mục này với ví dụ về sự đồng phôi, mà nhìn qua thì có vẻ không tầm thường, của $$3$$ không gian sau đây:

- *Đĩa thủng* $$\mathbb{D}^* = \mathbb{D} \setminus \{(0, 0)\}$$, hình tròn đơn vị (không kể biên) bỏ tâm.
- *Hình vành khăn* $$A = \{(x, y) \in \mathbb{R}^2 : 1 < x^2 + y^2 < 4\}$$, phần mặt phẳng nằm giữa (không kể biên) các đường tròn với tâm $$(0, 0)$$ và bán kính lần lượt là $$1$$ và $$2$$.
- *Mặt trụ* $$C = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 = 1\}$$.

![Đĩa thủng, hình vành khăn và mặt trụ đồng phôi với nhau](/public/pi/tap7-so09/figures/fig10-topo-dong-phoi.svg)

*Hình 5: Đĩa thủng, hình vành khăn và mặt trụ đồng phôi với nhau.*

Thật vậy, ta có các phép đồng phôi

$$f : \mathbb{D}^* \to A, \quad f(x, y) = \left(\left(\sqrt{x^2 + y^2} + 1\right)\frac{x}{\sqrt{x^2 + y^2}}, \left(\sqrt{x^2 + y^2} + 1\right)\frac{y}{\sqrt{x^2 + y^2}}\right)$$

và

$$g : A \to C, \quad g(x, y) = \left(\frac{x}{\sqrt{x^2 + y^2}}, \frac{y}{\sqrt{x^2 + y^2}}, \frac{x^2 + y^2 - 2}{(x^2 + y^2 - 1)(4 - x^2 - y^2)}\right).$$

### 2. Tam giác phân. Định nghĩa mặt

Để phát biểu định lý chính của ghi chú này, một thao tác cần thiết là định nghĩa khái niệm mặt (cong). Thực ra đây là một công việc rất khó. Về mặt trực giác, một mặt là một đối tượng hình học mà khi nhìn vào địa phương thì trông nó như mặt phẳng $$\mathbb{R}^2$$ (hoặc như một đĩa mở, vì ta đã biết rằng $$\mathbb{D} \approx \mathbb{R}^2$$). Chẳng hạn, bề mặt Trái Đất trông như một mặt phẳng khi nhìn vào lân cận của từng điểm.

Ta sẽ dùng trực giác trên như một định nghĩa không chính thức cho mặt. Về mặt toán học, chúng ta sẽ cần thêm một điều kiện kỹ thuật nữa, và thực ra điều kiện này sẽ giúp chúng ta làm việc được với chứng minh của định lý chính.

Ta xét tập hợp $$\Delta = \{(x, y) \in \mathbb{R}^2 : x, y \ge 0, x + y \le 1\}$$. Đó là một tam giác trong mặt phẳng, với ba đỉnh lần lượt là $$(0, 0)$$, $$(0, 1)$$ và $$(1, 0)$$. Nó có ba cạnh là ba đoạn thẳng, chúng đồng phôi với đoạn đóng $$[0, 1]$$. Ta gọi $$\Delta$$ là *tam giác tiêu chuẩn*. Một *tam giác cong* trên một không gian tôpô $$X$$ là một phép đồng phôi $$\tau : \Delta \to T$$, trong đó $$\Delta$$ là tam giác tiêu chuẩn và $$T \subset X$$ là một tập con. Ta nhấn mạnh rằng một tam giác cong trên $$X$$ không chỉ gồm một tập con $$T$$ của $$X$$ đồng phôi với $$\Delta$$, mà gồm cả một phép đồng phôi cụ thể $$\tau : \Delta \to T$$. Điều này cho phép ta nói về $$3$$ đỉnh và $$3$$ cạnh của tam giác cong, đó là ảnh của các đỉnh và các cạnh của $$\Delta$$ bởi $$\tau$$. Tuy nhiên, nếu không có gì nhầm lẫn, ta sẽ ngầm hiểu rằng tập con $$T$$ (cùng các đỉnh, các cạnh tương ứng) là một tam giác cong.

Một *phép tam giác phân* trên $$X$$ là một họ (có thể vô hạn) $$\mathcal{T}$$ các tam giác cong trên $$X$$ sao cho

- $$X = \bigcup_{T \in \mathcal{T}} T$$ (họ $$\mathcal{T}$$ phủ $$X$$);
- nếu $$T, T' \in \mathcal{T}$$ là hai tam giác phân biệt thì giao $$T \cap T'$$ hoặc bằng $$\varnothing$$, hoặc là một đỉnh chung của $$T$$ và $$T'$$, hoặc là một cạnh chung của $$T$$ và $$T'$$.

Như vậy, một phép tam giác phân của $$X$$ là một cách biến dạng liên tục các phiên bản của tam giác chuẩn và dán chúng lại dọc theo các cạnh hoặc các đỉnh để thu được $$X$$. Dễ thấy một phép đồng phôi sẽ biến một phép tam giác phân của không gian này thành một phép tam giác phân của không gian kia. Ta có thể dễ dàng tam giác phân bất kỳ đa diện lồi nào. Chẳng hạn, tứ diện có thể được tam giác phân bởi $$4$$ mặt của nó (là các tam giác). Với hình hộp, ta có thể tam giác phân nó bởi $$12$$ tam giác, bằng cách chia đôi từng mặt (là các hình chữ nhật) theo một trong hai đường chéo. Đĩa đóng đơn vị $$\overline{\mathbb{D}}$$ đồng phôi với $$\Delta$$, ta có thể tam giác phân nó bởi một tam giác cong.

Mặt cầu đơn vị $$\mathbb{S}$$ trong không gian $$\mathbb{R}^3$$ được xây dựng bằng cách dán hai bán cầu dọc theo đường xích đạo. Dễ thấy mỗi bán cầu này đồng phôi với đĩa đóng đơn vị $$\overline{\mathbb{D}}$$, trong đó đường xích đạo ứng với đường tròn biên của đĩa. Từ đó ta có thể tam giác phân $$\mathbb{S}$$ bằng cách dán $$2$$ bản sao đồng phôi của $$\Delta$$ dọc theo đúng các cạnh $$xy$$, $$yz$$ và $$xz$$. Mặt phẳng $$\mathbb{R}^2$$ có thể được tam giác phân bởi một dãy vô hạn các tam giác cong.

Sau đây là định nghĩa quan trọng nhất của toàn bộ bài viết. Một *mặt* là một không gian tôpô $$X$$ sao cho:

- mỗi điểm $$x \in X$$ đều có một lân cận đồng phôi với đĩa đóng đơn vị $$\overline{\mathbb{D}}$$;
- $$X$$ liên thông, nghĩa là với mọi $$x, y \in X$$, tồn tại một ánh xạ liên tục $$\gamma : [0, 1] \to X$$ sao cho $$\gamma(0) = x$$ và $$\gamma(1) = y$$ (ta gọi $$\gamma$$ là một *đường* trên $$X$$ với điểm đầu $$x$$ và điểm cuối $$y$$);
- $$X$$ thừa nhận ít nhất một tam giác phân bởi một dãy (hữu hạn hoặc vô hạn) các tam giác cong $$T_1, T_2, T_3, \dots$$

Tính liên thông trong định nghĩa trên cũng có thể phát biểu lại như sau: với mọi $$x, y \in X$$ và mọi tam giác phân $$\mathcal{T}$$ của $$X$$, tồn tại một dãy hữu hạn $$T_0, \dots, T_n \in \mathcal{T}$$ sao cho $$x \in T_0$$, $$y \in T_n$$ và $$T_{i-1} \cap T_i \ne \varnothing$$ với $$1 \le i \le n$$.

Định nghĩa trên loại bỏ các mặt có *điểm kỳ dị*, chẳng hạn như mặt nón

$$C = \{(x, y, z) \in \mathbb{R}^3 : z^2 = x^2 + y^2\},$$

vì điểm $$(0, 0, 0) \in C$$ không có lân cận nào trong $$C$$ đồng phôi với $$\overline{\mathbb{D}}$$.

Nếu mặt $$X$$ thừa nhận một tam giác phân bởi một số hữu hạn các tam giác cong, ta nói $$X$$ là một mặt *compact*. Ta thấy ngay rằng tứ diện, hình hộp, đĩa đóng $$\overline{\mathbb{D}}$$ và mặt cầu $$\mathbb{S}$$ là các mặt compact. Dễ thấy mặt phẳng $$\mathbb{R}^2$$ không thể được tam giác phân bởi một số hữu hạn các tam giác cong, vì thế $$\mathbb{R}^2$$ không compact. Mà $$\mathbb{D} \approx \mathbb{R}^2$$ và tính compact là một bất biến tôpô nên đĩa mở $$\mathbb{D}$$ cũng không compact.

### 3. Tính đóng và định hướng. Trải phẳng

Trong định nghĩa về mặt, ta dùng đĩa đóng $$\overline{\mathbb{D}}$$ thay cho đĩa mở $$\mathbb{D}$$. Lý do là vì cách định nghĩa như vậy bao hàm các *mặt có biên*, như sau. Cho $$X$$ là một mặt. Ta nói một điểm $$x \in X$$ là *điểm trong* nếu nó có một lân cận đồng phôi với đĩa mở đơn vị $$\mathbb{D}$$. Ngược lại, ta gọi nó là một *điểm biên*. Tập hợp các điểm trong của $$X$$ được gọi là *phần trong* của $$X$$ và được ký hiệu bởi $$X^\circ$$. Tập hợp các điểm biên của $$X$$ được gọi là *biên* của $$X$$ và được ký hiệu bởi $$\partial X$$.

Chẳng hạn, ta thấy rằng $$\partial \overline{\mathbb{D}}$$ là đường tròn đơn vị và $$\overline{\mathbb{D}}^\circ = \mathbb{D}$$. Trong khi đó, hình hộp, hình cầu, mặt trụ... đều là các mặt không có biên (mọi điểm của chúng đều là điểm trong). Tính chất có biên hay không là các khái niệm tôpô, nên nếu $$f : X \to Y$$ là một phép đồng phôi thì $$f(\partial X) = \partial Y$$ và $$f(X^\circ) = Y^\circ$$.

Giả sử $$\mathcal{T}$$ là một phép tam giác phân trên một mặt $$X$$. Giả sử $$x$$ là một điểm nằm trên một cạnh $$a$$ của một tam giác cong $$T \in \mathcal{T}$$, nhưng không là hai đầu mút của $$a$$. Theo định nghĩa tam giác phân, với mọi $$T' \in \mathcal{T}$$ mà $$x \in T'$$ thì $$a$$ là một cạnh của $$T'$$. Từ đây ta thấy rằng nếu $$a$$ là một cạnh của ít nhất $$3$$ tam giác cong thuộc $$\mathcal{T}$$ thì $$x$$ không có bất kỳ lân cận nào đồng phôi với $$\overline{\mathbb{D}}$$.

- Nếu $$a$$ là cạnh của $$1$$ tam giác cong duy nhất $$T \in \mathcal{T}$$ thì $$x$$ không có lân cận nào đồng phôi với $$\mathbb{D}$$, nên $$x \in \partial X$$. Trong trường hợp này, mọi điểm của $$a$$ trừ hai đầu mút đều nằm trên $$\partial X$$. Hai đầu mút của $$a$$ cũng nằm trên $$\partial X$$, vì nếu có một đầu mút $$e \in X^\circ$$ thì theo định nghĩa, mọi điểm thuộc lân cận đủ nhỏ của $$e$$ (nói riêng, các điểm nằm trên $$a$$ đủ gần $$e$$) cũng phải thuộc $$X^\circ$$, mâu thuẫn. Vậy $$a \subset \partial X$$.
- Nếu $$a$$ là cạnh chung của $$2$$ tam giác cong phân biệt $$T, T' \in \mathcal{T}$$ thì $$x$$ có một lân cận $$D \approx \overline{\mathbb{D}}$$, và $$x \in D^\circ \approx \mathbb{D}$$, suy ra $$x \in X^\circ$$.

Tóm lại, khi ta có một tam giác phân $$\mathcal{T}$$ của một mặt $$X$$, mỗi cạnh của một tam giác cong đều nằm trong không quá $$2$$ tam giác cong, và biên $$\partial X$$ chính là hợp của tất cả các cạnh chỉ nằm trong đúng $$1$$ tam giác cong.

Quay lại với định nghĩa của mặt, ta có thể hiểu rằng một mặt $$X$$ là compact nếu nó “chứa mọi điểm biên có thể của nó”, hay chính xác hơn, nếu $$Y$$ là một mặt chứa $$X$$ và có cùng phần trong $$Y^\circ = X^\circ$$ thì ta phải có $$Y = X$$ (ta có thể đối chiếu với trường hợp đĩa mở $$\mathbb{D}$$ để hiểu trực giác này hơn). Định lý chính của chúng ta quan tâm đến các mặt *đóng*, tức là compact và không có biên. Hiển nhiên tính đóng là một bất biến tôpô. Chẳng hạn, mặt cầu $$\mathbb{S}$$ là một mặt đóng, trong khi đĩa đóng $$\overline{\mathbb{D}}$$ và đĩa mở $$\mathbb{D}$$ đều không phải các mặt đóng.

Sau đây là một ví dụ quan trọng, là một phần trong phát biểu của định lý chính. Ta gọi *mặt xuyến* là mặt tròn xoay $$\mathbb{T}$$ thu được khi xoay một đường tròn với bán kính $$r$$ trong mặt phẳng $$x = a$$ của $$\mathbb{R}^3$$, với $$a > r$$, quanh trục $$Oz$$. Đó chính là bề mặt của chiếc phao. Ta có thể thu được $$\mathbb{T}$$ từ $$\overline{\mathbb{D}}$$ như sau. Ta biết rằng $$\overline{\mathbb{D}}$$ đồng phôi với hình vuông đặc (gồm cả phần trong và biên). Ta “dán cùng chiều” cặp cạnh đối của hình vuông này (nghĩa là ta đồng nhất các cặp điểm tương ứng trên $$2$$ cạnh) để thu được mặt trụ compact $$C$$ – đây là một mặt với biên gồm $$2$$ đường tròn rời nhau ($$2$$ đường tròn này là cặp cạnh đối còn lại của hình vuông sau khi dán hai đầu mút). Cuối cùng, ta dán cùng chiều $$2$$ đường tròn biên của $$C$$ để thu được mặt xuyến $$\mathbb{T}$$. Đây là một mặt không có biên.

Một tam giác phân của $$\mathbb{T}$$ có thể được cho bởi Hình 13 (khi đếm số đỉnh và số cạnh, chú ý đến các cạnh đã được dán lại với nhau). Nói riêng, $$\mathbb{T}$$ compact, vì thế đóng.

![Tam giác phân mặt xuyến bằng 9 đỉnh, 27 cạnh và 18 tam giác cong](/public/pi/tap7-so09/figures/fig11-topo-tam-giac-phan-xuyen.svg)

*Hình 13: Tam giác phân mặt xuyến bằng 9 đỉnh, 27 cạnh và 18 tam giác cong.*

Tổng quát hơn, cho $$X$$ là một mặt compact tùy ý và $$\mathcal{T}$$ là một tam giác phân của $$X$$. Ta đặt tất cả các tam giác cong của $$\mathcal{T}$$ (kể cả biên) vào các vị trí rời nhau trên mặt phẳng. Sau đó, ta lần lượt dán các tam giác cong có ít nhất một cặp cạnh chung theo đúng chiều của cặp cạnh chung đó, rồi xóa cặp cạnh chung đó đi. Sau một số hữu hạn thao tác như vậy, do tính compact và tính liên thông của $$X$$, ta thu được một “đa giác” mà ở đó một số cặp cạnh được đồng nhất với nhau theo chiều nào đó. Đó là một *trải phẳng* của mặt $$X$$. Chú ý rằng có nhiều thứ tự thực hiện phép dán các cặp cạnh chung, nên một mặt có thể có những trải phẳng khác nhau. Chú ý thêm rằng hoàn toàn có thể có những cạnh chỉ xuất hiện một lần, những cạnh này tạo thành biên của mặt $$X$$. Nói riêng, nếu mặt $$X$$ đóng (không có biên) thì đa giác sau cùng thu được có số cạnh chẵn.

Tiếp theo, ta nói về định hướng. Đây là một khái niệm tương đối khó định nghĩa chặt chẽ (ngay cả định nghĩa cho mặt phẳng cũng cần đến đại số tuyến tính). Chúng ta sẽ chỉ đưa ra định nghĩa trực giác như sau. Một mặt $$X$$ được gọi là *hai phía* hay *khả định hướng* nếu với mọi điểm $$x \in X^\circ$$ và mọi đường $$\gamma \subset X^\circ$$ xuất phát và kết thúc tại $$x$$, nếu ta đi dọc theo $$\gamma$$ thì ta vẫn ở cùng phía của mặt như khi bắt đầu. Ngược lại, ta nói $$X$$ là *một phía* hay *bất khả định hướng*.

Nói cách khác, mặt $$X$$ là một phía nếu ta có thể đi từ phía này sang phía kia của một điểm trong mà không cần đi qua biên của mặt. Tính một/hai phía là một bất biến tôpô, một mặt một phía không thể đồng phôi với một mặt hai phía. Các mặt đã giới thiệu như đĩa đóng, đĩa mở, mặt cầu, mặt trụ, mặt xuyến... đều là các mặt hai phía. Ví dụ đầu tiên và rất nổi tiếng về mặt một phía là *băng Möbius* $$\mathbb{M}$$, mặt thu được khi dán ngược chiều một cặp cạnh đối của một hình vuông.

Tổng quát hơn, bất cứ mặt nào chứa một tập con đồng phôi với $$\mathbb{M}$$ đều là mặt một phía. Sau đây là các ví dụ khác về các mặt đóng (không có biên) và một phía. Chúng được xây dựng bằng cách dán các cặp cạnh đối của hình vuông tương tự như mặt xuyến, nhưng theo các chiều khác nhau. *Chai Klein* $$\mathbb{K}$$ thu được từ hình vuông bằng cách dán cùng chiều một cặp cạnh của hình vuông, và dán ngược chiều cặp cạnh còn lại. Trong khi đó, *mặt phẳng xạ ảnh* $$\mathbb{P}$$ thu được từ hình vuông bằng cách dán ngược chiều các cặp cạnh của hình vuông. Không giống như mặt xuyến và băng Möbius, hai mặt vừa xây dựng đều không phải là các thực thể có ở ngoài đời thực (chúng không “nhúng” được vào $$\mathbb{R}^3$$).

![Trải phẳng của mặt xuyến, chai Klein, mặt phẳng xạ ảnh và băng Möbius](/public/pi/tap7-so09/figures/fig12-topo-trai-phang-4mat.svg)

*Hình 15–16: Trải phẳng của mặt xuyến $$\mathbb{T}$$, chai Klein $$\mathbb{K}$$, mặt phẳng xạ ảnh $$\mathbb{P}$$ và băng Möbius $$\mathbb{M}$$.*

Các mặt $$\mathbb{K}$$ và $$\mathbb{P}$$ đều là mặt một phía, vì chúng chứa một tập con đồng phôi với $$\mathbb{M}$$.

Như đã thấy ở các ví dụ trên, trải phẳng là một công cụ đắc lực để mô tả các mặt. Chúng ta sẽ sớm thấy rằng nó đóng vai trò quan trọng trong chứng minh của định lý chính. Trước khi kết thúc mục này, nhận xét rằng ta có thể xây dựng một mặt tùy ý bằng cách dán (cùng chiều hoặc ngược chiều) một số cặp cạnh của một “đa giác cong” (không tự cắt, hay còn gọi là *đơn*) trên mặt phẳng. Đa giác cong ở đây có thể có số cạnh bằng $$2$$, khác với khái niệm đa giác lồi theo nghĩa cổ điển (ít nhất phải có $$3$$ cạnh). Điều này cho phép ta thu được hai trải phẳng đơn giản hơn của mặt cầu $$\mathbb{S}$$ và mặt phẳng xạ ảnh $$\mathbb{P}$$ như trong Hình 18.

![Trải phẳng của mặt cầu và mặt phẳng xạ ảnh bằng nhị giác](/public/pi/tap7-so09/figures/fig13-topo-nhi-giac.svg)

*Hình 18: Trải phẳng của mặt cầu và mặt phẳng xạ ảnh bằng “nhị giác”.*

### 4. Tổng liên thông. Phát biểu định lý

Khi đã định nghĩa các mặt đóng cơ bản: mặt cầu $$\mathbb{S}$$, mặt xuyến $$\mathbb{T}$$, mặt phẳng xạ ảnh $$\mathbb{P}$$... ta có thể xây dựng thêm các mặt mới từ chúng bằng phép toán sau đây.

Cho $$X$$ và $$Y$$ là hai mặt. Ta xét hai đĩa đóng $$\overline{\mathbb{D}} \approx D_1 \subset X^\circ$$ và $$\overline{\mathbb{D}} \approx D_2 \subset Y^\circ$$. Khi đó, $$X \setminus D_1^\circ$$, $$Y \setminus D_2^\circ$$ là các mặt có biên lần lượt là $$\partial X \sqcup \partial D_1$$ và $$\partial Y \sqcup \partial D_2$$ (ở đây, ta dùng ký hiệu $$\sqcup$$ – *hợp rời* – để nhấn mạnh rằng đó là hợp của hai tập hợp rời nhau). Ta dán hai mặt có biên này dọc theo hai đường tròn $$\partial D_1$$ và $$\partial D_2$$ với nhau. Điều thú vị nhất là cách xây dựng này không phụ thuộc vào cách chọn các đĩa $$D_1, D_2$$ và cách dán $$\partial D_1$$ với $$\partial D_2$$ (nghĩa là với hai cách lựa chọn các dữ liệu này khác nhau, ta thu được hai mặt đồng phôi). Ta bỏ qua chứng minh của tính chất này vì tính kỹ thuật của nó. Mặt thu được (sai khác đồng phôi) là một mặt được ký hiệu bởi $$X \# Y$$ và được gọi là *tổng liên thông* của $$X$$ và $$Y$$.

Giả sử $$\mathcal{T}$$ và $$\mathcal{T}'$$ lần lượt là các tam giác phân của $$X$$ và $$Y$$ sao cho có ít nhất một tam giác cong $$T \in \mathcal{T}$$ nằm trong $$X^\circ$$ và ít nhất một tam giác cong $$T' \in \mathcal{T}'$$ nằm trong $$Y^\circ$$. Khi đó, ta có thể dễ dàng xây dựng một phép tam giác phân của $$X \# Y$$ bằng cách dán $$X \setminus T^\circ$$ với $$Y \setminus T'^\circ$$ dọc theo từng cạnh $$T$$ với từng cạnh của $$T'$$ (nhắc lại rằng $$T \approx T' \approx \Delta \approx \overline{\mathbb{D}}$$). Nói riêng, nếu $$X$$ và $$Y$$ compact thì $$X \# Y$$ cũng compact. Ngoài ra, biên của $$X \# Y$$ là $$\partial(X \# Y) = \partial X \sqcup \partial Y$$. Vì thế, nếu $$X$$ và $$Y$$ là các mặt đóng thì $$X \# Y$$ cũng vậy.

Một tính chất nữa chúng ta nhắc đến (mà không chứng minh) là:

*Tổng liên thông của hai mặt hai phía lại là một mặt hai phía. Tổng liên thông của một mặt một phía với một mặt hai phía là một mặt một phía.*

Tuy nhiên, tổng liên thông của hai mặt một phía vẫn có thể là một mặt một phía. Chẳng hạn, ta có $$\mathbb{P} \# \mathbb{P} \approx \mathbb{K}$$ (bằng cách thực hiện hai thao tác trên trải phẳng là *cắt* đa giác để tạo ra một cặp cạnh mới và *dán* dọc theo một cặp cạnh khác).

Tổng liên thông có tính giao hoán (sai khác đồng phôi), $$X \# Y \approx Y \# X$$, cũng như tính kết hợp, $$(X \# Y) \# Z \approx X \# (Y \# Z)$$. Chúng cho phép ta định nghĩa tổng liên thông của một số hữu hạn bất kỳ các mặt. Với $$g$$ là số nguyên dương, ta sẽ ký hiệu tổng liên thông của $$g$$ mặt (đồng phôi với) $$X$$ bởi $$X^{\# g}$$. Mặt cầu $$\mathbb{S}$$ đóng vai trò như phần tử trung lập của tổng liên thông (vì thế, ta quy ước $$X^{\# 0} := \mathbb{S}$$). Thật vậy, xét một mặt $$X$$ tùy ý và một đĩa $$\overline{\mathbb{D}} \approx D \subset X^\circ$$. Xét mặt cầu $$\mathbb{S} = U \cup V$$, trong đó $$U \approx V \approx \overline{\mathbb{D}}$$ là hai bán cầu (đóng), và $$U \cap V = \partial U = \partial V$$ là một đường tròn (đường xích đạo). Rõ ràng, khi dán $$X \setminus D^\circ$$ với $$\mathbb{S} \setminus U^\circ = V$$ dọc theo $$\partial D \approx \partial V$$, ta thu được một mặt đồng phôi với $$X$$, vì $$V^\circ \approx \mathbb{D} \approx D^\circ$$. Vậy $$X \# \mathbb{S} \approx X$$.

Một họ các mặt mới mà ta thu được bằng phép toán “$$\#$$” là “mặt xuyến với $$g$$ quai cầm” $$\mathbb{T}^{\# g}$$, với $$g \ge 1$$. Chẳng hạn, tổng liên thông $$\mathbb{T}^{\# 2} \approx \mathbb{T} \# \mathbb{T}$$ có trải phẳng là một bát giác. Tương tự, mặt $$\mathbb{T}^{\# g}$$ có trải phẳng là một $$4g$$-giác.

![Tổng liên thông của 2 mặt xuyến và trải phẳng bát giác](/public/pi/tap7-so09/figures/fig14-topo-tong-lien-thong-2xuyen.svg)

*Hình 20–21: Tổng liên thông của 2 mặt xuyến trong không gian 3-chiều và trải phẳng bát giác.*

Chúng ta đã sẵn sàng phát biểu định lý chính của bài viết này.

> **Định lý phân loại mặt đóng.** *Mọi mặt đóng đều đồng phôi với duy nhất một trong các mặt sau đây:*
> - *Mặt cầu $$\mathbb{S}$$.*
> - *Tổng liên thông $$\mathbb{T}^{\# g}$$ của $$g$$ mặt xuyến, với $$g$$ là một số nguyên dương.*
> - *Tổng liên thông $$\mathbb{P}^{\# g}$$ của $$g$$ mặt phẳng xạ ảnh, với $$g$$ là một số nguyên dương.*

Trước khi bắt đầu chứng minh định lý chính ở mục sau, ta kết thúc mục này bằng ví dụ thú vị sau đây (nó cũng đóng vai trò trong chứng minh của định lý). Hiển nhiên mặt xuyến $$\mathbb{T}$$ và chai Klein $$\mathbb{K}$$ không đồng phôi, tuy nhiên, ta sẽ chỉ ra rằng $$\mathbb{P} \# \mathbb{T} \approx \mathbb{P} \# \mathbb{K}$$ (nói riêng, ta không có tính chất giản ước cho phép toán “$$\#$$” như đối với phép cộng và phép nhân thông thường). Tương tự như khi đã chỉ ra rằng $$\mathbb{K} \approx \mathbb{P}^{\# 2}$$, bằng cách thực hiện các thao tác cắt dán trên trải phẳng, ta thấy rằng $$\mathbb{P} \# \mathbb{T} \approx \mathbb{P} \# \mathbb{K} \approx \mathbb{P}^{\# 3}$$.

*(Còn tiếp)*

[^1]: Université Paris-Saclay.
