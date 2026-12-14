---
layout: pi_article
issue_slug: "tap1-so05"
volume: 1
issue: 5
year: 2017
slug: cong-thuc-euler
section: "Toán học từ cổ điển đến hiện đại"
title: "Công thức Euler"
author: "Ngô Bảo Châu"
pages: "3–5"
lang: vi
permalink: /pi/tap1-so05/cong-thuc-euler/
---

Nếu là giám khảo tôi sẽ bầu công thức Euler

$$e^{i\pi} + 1 = 0 \tag{1}$$

là công thức đẹp nhất trong toán học. Trong một công thức ngắn gọn mà có tới ba hằng số quan trọng: đó là cơ số $$e$$ của hàm loga tự nhiên, đó là số $$\pi$$ – độ dài của nửa đường tròn đơn vị, và đó là số ảo $$i$$ – căn bậc hai của $$-1$$. Vẻ đẹp của công thức Euler có cả trong yếu tố bất ngờ của nó: làm thế nào mà một phép toán có vẻ phức tạp như $$e^{i\pi}$$ lại cho kết quả thật đơn giản là $$-1$$.

Mục đích của bài viết ngắn này là giải thích chứng minh công thức Euler. Công cụ cơ bản của chúng ta là lý thuyết phương trình vi phân. Mục đích thật của bài viết là để giới thiệu với bạn đọc một vài kiến thức sơ khởi của lý thuyết phương trình vi phân thường.

Trước khi đi đến chứng minh công thức Euler, chúng ta sẽ phải đưa ra một định nghĩa tường minh và hợp lý cho số $$e^{i\pi}$$. Tất nhiên bạn có thể định nghĩa số này bằng $$-1$$ ngay từ đầu nhưng như thế công thức Euler sẽ không còn ý nghĩa gì nữa. Cách làm của chúng ta là định nghĩa $$e^z$$ với mọi số phức một cách hợp lý và sau đó chứng minh rằng nếu đặt $$z = i\pi$$ thì ta có $$e^z = -1$$.

## Xây dựng hàm mũ biến thực

Ta sẽ không định nghĩa hàm mũ $$\exp(x) = e^x$$ xuất phát từ định nghĩa số $$e$$ mà ngược lại, ta sẽ định nghĩa hàm $$\exp$$ trước, và sau đó định nghĩa số $$e$$ như giá trị $$\exp(1)$$ của hàm mũ khi đặt biến số $$x = 1$$. Hàm $$\exp$$ được xác định bởi phương trình vi phân cơ bản

$$f'(x) = f(x) \tag{2}$$

với điều kiện ban đầu $$f(0) = 1$$.

Trước hết ta tìm cách dự đoán hàm $$f$$ bằng cách xét khai triển Taylor của nó ở một lân cận nào đó của $$0$$:

$$f(x) = a_0 + a_1 x + a_2 x^2 + \cdots$$

Đạo hàm một cách hình thức ta có

$$f'(x) = a_1 + 2a_2 x + 3a_3 x^2 + \cdots$$

Để thỏa mãn phương trình (2) với điều kiện ban đầu $$a_0 = 1$$, cân bằng hệ số chuỗi ta thấy các hệ số khác phải thỏa mãn: $$a_1 = 1$$, $$a_2 = 1/2$$, ..., và $$a_n = 1/n!$$ với mọi $$n \in \mathbb{N}$$.

Ta nhận thấy chuỗi lũy thừa

$$1 + x + \frac{x^2}{2} + \cdots + \frac{x^n}{n!} + \cdots \tag{3}$$

hội tụ tuyệt đối với mọi $$x \in \mathbb{R}$$ và định nghĩa $$f(x) = e^x$$ là giới hạn của nó. Chuỗi lũy thừa (3) hội tụ đều trên các khoảng đóng, ta có thể đạo hàm từng hạng tử của chuỗi và nhận thấy hàm $$e^x$$ thỏa mãn phương trình vi phân (2).

## Tính chất cơ bản của hàm mũ

Tính chất cơ bản của hàm mũ là biến phép cộng thành phép nhân:

$$e^{x+y} = e^x e^y$$

với mọi $$x, y \in \mathbb{R}$$. Ta có thể chứng minh công thức này bằng cách khai triển tích của hai chuỗi

$$\sum_{m=0}^{\infty} \frac{x^m}{m!} \sum_{n=0}^{\infty} \frac{y^n}{n!} = \sum_{m=0}^{\infty} \sum_{n=0}^{\infty} \frac{x^m y^n}{m!n!}.$$

Vì các chuỗi ta đang xét hội tụ tuyệt đối, ta có thể đảo vị trí các hạng tử bên vế phải mà không ảnh hưởng đến kết quả hội tụ. Ta nhận xét với mọi $$p \in \mathbb{N}$$ cho trước, tổng riêng các hạng tử tương ứng với cặp $$(m, n) \in \mathbb{N}^2$$ thỏa mãn $$m + n = p$$, có thể rút gọn lại

$$\sum_{m+n=p} \frac{x^m y^n}{m!n!} = \frac{(x + y)^p}{(m + n)!}$$

nhờ vào công thức nhị thức Newton. Từ đó ta có

$$\sum_{m=0}^{\infty} \frac{x^m}{m!} \sum_{n=0}^{\infty} \frac{y^n}{n!} = \sum_{p=0}^{\infty} \frac{(x + y)^p}{p!}.$$

Một hệ quả quan trọng của công thức trên là ta có $$e^x \neq 0$$ với mọi $$x \in \mathbb{R}$$. Thật vậy, thay $$y = -x$$ trong công thức trên ta có $$e^x e^{-x} = 1$$ và từ đó suy ra $$e^x \neq 0$$.

## Nghiệm duy nhất của phương trình vi phân

Trong phần này ta chứng minh rằng $$e^x$$ là hàm khả vi duy nhất thỏa mãn phương trình vi phân (2) với điều kiện ban đầu $$f(0) = 1$$. Giả sử $$f$$ là hàm khả vi trên $$\mathbb{R}$$ thỏa mãn phương trình vi phân (2), xét hàm $$g(x) = e^{-x} f(x)$$ ta có

$$f(x) = e^x g(x).$$

Tính đạo hàm theo công thức Leibniz ta có

$$f'(x) = e^x g(x) + e^x g'(x).$$

So sánh với phương trình (2) ta thấy $$g'(x) = 0$$, nên $$g$$ phải là hàm hằng. Với điều kiện ban đầu $$f(0) = 1$$ ta có $$g(x) = 1$$ với mọi $$x \in \mathbb{R}$$.

Như vậy ta đã xây dựng hàm biến thực $$\exp(x) = e^x$$ và chứng minh rằng $$\exp$$ là hàm duy nhất thỏa mãn phương trình vi phân (2) với điều kiện ban đầu $$f(0) = 1$$. Lấy giá trị của $$\exp$$ tại $$x = 1$$ ta có số $$e$$.

## Hàm mũ biến phức

Chuỗi lũy thừa

$$\exp(z) := \sum_{n=0}^{\infty} \frac{z^n}{n!}$$

hội tụ tuyệt đối với mọi số phức $$z \in \mathbb{C}$$. Ta ký hiệu $$\exp(z)$$ là giá trị hội tụ của nó. Vì chuỗi trên hội tụ đều trên mọi tập con compact của $$\mathbb{C}$$ cho nên hàm $$\exp(z)$$ là một hàm giải tích phức. Nhắc lại rằng hàm giải tích phức là hàm biến phức $$f \colon U \to \mathbb{C}$$ xác định trên một miền mở $$U$$ của $$\mathbb{C}$$ với giá trị phức sao cho với mọi $$z \in U$$, giới hạn

$$\lim_{h \to 0} \frac{f(z + h) - f(z)}{h}$$

tồn tại khi $$h$$ là một số phức tiến dần về $$0$$. Trong trường hợp của hàm mũ $$f(z) = e^z$$, giới hạn này đúng bằng $$\exp(z)$$.

Tương tự như với biến thực, hàm mũ biến phức $$\exp(z)$$ thỏa mãn phương trình vi phân

$$f'(z) = f(z)$$

với điều kiện ban đầu $$f(0) = 1$$. Cũng tương tự như hàm biến thực, hàm mũ biến phức $$\exp(z)$$ cũng thỏa mãn tính chất cơ bản $$e^{z+z'} = e^z e^{z'}$$ với mọi $$z, z' \in \mathbb{C}$$, với hệ quả quan trọng là $$e^z \neq 0$$ với mọi $$z \in \mathbb{C}$$.

Sau khi đã định nghĩa hàm mũ biến phức $$e^z$$, ta có thể bắt tay vào chứng minh công thức Euler (1).

## Chứng minh công thức Euler

Ta sẽ chứng minh công thức Euler dựa vào ý tưởng của chứng minh tính duy nhất của nghiệm phương trình vi phân (2) với điều kiện ban đầu $$f(0) = 1$$.

Thay vì trục thực trên mặt phẳng phức, ta xét trục ảo $$z = iy$$ với $$y \in \mathbb{R}$$. Nếu đặt $$f(y) = \exp(iy)$$ ta nhận thấy $$f$$ là một hàm biến thực với giá trị phức thỏa mãn phương trình vi phân

$$f'(y) = i f(y) \tag{4}$$

với điều kiện ban đầu $$f(0) = 1$$. Tương tự như trong phần 3, ta thấy hàm $$f(y) = \exp(iy)$$ là hàm khả vi duy nhất thỏa mãn điều kiện này. Thật vậy nếu $$g$$ là một hàm khả vi khác thỏa mãn phương trình vi phân (4), sử dụng công thức Leibniz ta thấy hàm $$e^{-iy} g(y)$$ có đạo hàm bằng không. Điều này kéo theo $$e^{-iy} g(y)$$ phải là hàm hằng. Điều kiện ban đầu cho thấy hằng số này phải bằng $$1$$.

Mặt khác, ta nhận xét hàm lượng giác

$$g(y) = \cos(y) + i\sin(y)$$

cũng thỏa mãn phương trình vi phân (4) cũng như điều kiện ban đầu $$g(0) = 1$$. Vì vậy với mọi $$y \in \mathbb{R}$$ ta có

$$e^{iy} = \cos(y) + i\sin(y).$$

Đặt $$y = \pi$$, ta suy ra công thức Euler (1).

## Tài liệu tham khảo

Cách chứng minh công thức Euler trình bày ở đây ít nhiều dựa theo những trang đầu của sách *"Real and complex analysis"* của W. Rudin.
