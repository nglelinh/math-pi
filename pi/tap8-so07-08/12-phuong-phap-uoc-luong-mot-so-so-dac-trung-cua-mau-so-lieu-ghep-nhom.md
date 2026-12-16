---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Diễn đàn Dạy và Học Toán"
title: "Phương pháp ước lượng một số số đặc trưng của mẫu số liệu ghép nhóm"
authors: "Ngô Hoàng Long (Khoa Toán–Tin, Trường Đại học Sư phạm Hà Nội)"
pages: "52–55"
lang: vi
permalink: /pi/tap8-so07-08/12-phuong-phap-uoc-luong-mot-so-so-dac-trung-cua-mau-so-lieu-ghep-nhom/
---

Nội dung Thống kê ở các lớp 11 và 12 trong Chương trình phổ thông môn Toán năm 2018 tập trung vào việc xác định các số đặc trưng đo xu thế trung tâm và đo mức độ phân tán của mẫu số liệu ghép nhóm. Trong bài viết ngắn này, chúng ta sẽ tìm hiểu một cách tiếp cận để xây dựng lại hai công thức được quan tâm nhất là công thức ước lượng các tứ phân vị và công thức ước lượng mốt của mẫu số liệu ghép nhóm.

## 1. Mẫu ngẫu nhiên

Trong thực tế, để tìm hiểu quy luật của một đại lượng $$X$$ nào đó của các cá thể trong một quần thể, người ta chọn ngẫu nhiên $$N$$ đối tượng và xác định giá trị $$X_i$$ của từng đối tượng. Dãy $$X_1, X_2, \dots, X_N$$ gọi là *mẫu ngẫu nhiên* quan sát được từ $$X$$.

Khi cỡ mẫu $$N$$ rất lớn, người ta biểu diễn mẫu số liệu dưới dạng bảng số liệu ghép nhóm gồm $$k$$ nhóm $$[a_1; a_2), [a_2; a_3), \dots, [a_k; a_{k+1})$$ với các tần số tương ứng $$m_1, m_2, \dots, m_k$$ ($$N = m_1 + \dots + m_k$$). Theo luật số lớn, xác suất $$P[X \in [a_i; a_{i+1})]$$ xấp xỉ bằng tần suất thực nghiệm $$\frac{m_i}{N}$$ khi cỡ mẫu $$N$$ đủ lớn.

## 2. Tứ phân vị của mẫu số liệu ghép nhóm

Xét bảng số liệu ghép nhóm với độ rộng mỗi nhóm $$h = a_{i+1} - a_i$$ ($$a_i = a_1 + (i - 1)h$$). Gọi $$cf_i = m_1 + \dots + m_i$$ là *tần số tích luỹ* của nhóm $$[a_i; a_{i+1})$$. Biểu diễn các điểm $$(a_1; 0), (a_2; cf_1), \dots, (a_{k+1}; cf_k)$$ lên mặt phẳng tọa độ $$Oxy$$ và nối chúng lại ta thu được *biểu đồ tần số tích luỹ*.

Để ước lượng ba tứ phân vị, ta vẽ các đường thẳng $$y = \frac{\ell N}{4}$$ với $$\ell = 1, 2, 3$$. Giả sử đường thẳng $$y = \frac{\ell N}{4}$$ cắt biểu đồ tần số tích luỹ tại điểm có hoành độ $$\widehat{Q}_\ell \in [a_j; a_{j+1})$$. Vì đường thẳng đi qua $$(a_j; cf_{j-1})$$ và $$(a_{j+1}; cf_j)$$ có phương trình

$$\frac{y - cf_{j-1}}{cf_j - cf_{j-1}} = \frac{x - a_j}{a_{j+1} - a_j},$$

nên $$\frac{\frac{\ell N}{4} - cf_{j-1}}{m_j} = \frac{\widehat{Q}_\ell - a_j}{a_{j+1} - a_j}$$. Từ đó thu được công thức ước lượng tứ phân vị thứ $$\ell$$ như trong sách Toán lớp 11:

$$\widehat{Q}_\ell = a_j + \frac{\frac{\ell N}{4} - cf_{j-1}}{m_j}(a_{j+1} - a_j).$$

### Cơ sở toán học

Với đại lượng ngẫu nhiên liên tục $$X$$, tứ phân vị thứ $$\ell$$ thỏa mãn $$P[X < Q_\ell] = \frac{\ell}{4}$$ ($$\ell = 1, 2, 3$$). Nếu $$cf_{j-1} < \frac{\ell N}{4} \le cf_j$$ thì $$[a_j; a_{j+1})$$ là nhóm chứa tứ phân vị thứ $$\ell$$ và

$$\frac{\ell}{4} = P[X < Q_\ell] = P[X < a_j] + P[a_j \le X < Q_\ell]. \qquad (1)$$

Theo luật số lớn, khi $$N$$ lớn:

$$P[X < a_j] \approx \frac{cf_{j-1}}{N}, \qquad P[a_j \le X < a_{j+1}] \approx \frac{m_j}{N}. \qquad (2)$$

Áp dụng công thức nhân xác suất và xấp xỉ đều trên khoảng hẹp $$[a_j; a_{j+1})$$:

$$P[a_j \le X < Q_\ell] = P[a_j \le X < Q_\ell \mid a_j \le X < a_{j+1}] \cdot P[a_j \le X < a_{j+1}] \approx \frac{Q_\ell - a_j}{a_{j+1} - a_j} \cdot \frac{m_j}{N}. \qquad (3)$$

Kết hợp $$(1), (2), (3)$$ ta được:

$$\frac{\ell}{4} \approx \frac{cf_{j-1}}{N} + \frac{Q_\ell - a_j}{a_{j+1} - a_j}\cdot\frac{m_j}{N} \implies Q_\ell \approx a_j + \frac{\frac{\ell N}{4} - cf_{j-1}}{m_j}(a_{j+1} - a_j). \qquad (4)$$

Công thức $$(4)$$ vẫn áp dụng được khi các nhóm dữ liệu có độ dài khác nhau.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-12-ogive-mode.svg" alt="Biểu đồ tần số tích lũy ước lượng tứ phân vị và parabol ước lượng mốt">
  <figcaption>Minh họa trực quan: Biểu đồ tần số tích lũy cho tứ phân vị (trái) và xấp xỉ parabol qua ba điểm A, B, C cho mốt M₀ (phải).</figcaption>
</figure>

## 3. Mốt của mẫu số liệu ghép nhóm

Trước tiên ta cần bổ đề sơ cấp sau về ước lượng điểm cực trị của hàm khả vi liên tục đến cấp hai khi biết giá trị tại $$3$$ điểm cách đều:

**Bổ đề.** Cho hàm số $$y = f(x)$$ khả vi liên tục đến cấp hai trên khoảng $$I \subset \mathbb{R}$$. Giả sử $$f(x)$$ đạt cực trị tại $$x_0 \in (a; a + 2h) \subset I$$. Khi đó

$$x_0 \approx a + \frac{1}{2}h + \frac{f(a+h) - f(a)}{2f(a+h) - f(a) - f(a+2h)}\,h.$$

*Chứng minh.* Khai triển Taylor đến cấp hai của $$f$$ tại $$x_0$$ (với $$f'(x_0) = 0$$):

$$\begin{aligned}
f(a) &= f(x_0) + \frac{1}{2}(a - x_0)^2 f''(x_0) + o(h^2), \\
f(a+h) &= f(x_0) + \frac{1}{2}(a + h - x_0)^2 f''(x_0) + o(h^2), \\
f(a+2h) &= f(x_0) + \frac{1}{2}(a + 2h - x_0)^2 f''(x_0) + o(h^2).
\end{aligned}$$

Do đó

$$2f(a+h) - f(a) - f(a+2h) = -h^2 f''(x_0) + o(h^2)$$

và

$$f(a+h) - f(a) = \frac{1}{2}h(2a - 2x_0 + h)f''(x_0) + o(h^2).$$

Chia hai vế ta thu được:

$$\frac{f(a+h) - f(a)}{2f(a+h) - f(a) - f(a+2h)} \approx \frac{x_0 - a - \frac{1}{2}h}{h} \implies x_0 \approx a + \frac{1}{2}h + \frac{f(a+h) - f(a)}{2f(a+h) - f(a) - f(a+2h)}\,h.$$

Áp dụng cho mẫu số liệu ghép nhóm với nhóm chứa mốt là $$[a_j; a_{j+1})$$ (quy ước $$m_0 = m_{k+1} = 0$$ và xét trường hợp $$m_{j-1}, m_j, m_{j+1}$$ không đồng thời bằng nhau). Theo luật số lớn và tính chất hàm mật độ $$f$$:

$$\frac{m_i}{N} \approx P[a_i \le X < a_{i+1}] = \int_{a_i}^{a_{i+1}} f(x)\,dx \approx f\!\left(\frac{a_i + a_{i+1}}{2}\right)h.$$

Đặt $$a = a_{j-1} + \frac{1}{2}h$$ là giá trị đại diện của nhóm $$[a_{j-1}; a_j)$$, thì $$a + h, a + 2h$$ lần lượt là giá trị đại diện của hai nhóm kế tiếp và

$$f(a) \approx \frac{m_{j-1}}{Nh}, \qquad f(a+h) \approx \frac{m_j}{Nh}, \qquad f(a+2h) \approx \frac{m_{j+1}}{Nh}.$$

Áp dụng Bổ đề trên (chú ý $$a + \frac{1}{2}h = a_j$$), ta thu được công thức ước lượng mốt $$M_0$$:

$$M_0 \approx a_j + \frac{m_j - m_{j-1}}{2m_j - m_{j-1} - m_{j+1}}(a_{j+1} - a_j).$$

### Cách tiếp cận trực quan bằng parabol nội suy

Xấp xỉ hàm mật độ $$y = f(x)$$ trên đoạn $$[a; a + 2h]$$ bởi parabol $$y = P(x)$$ đi qua ba điểm $$A\!\left(a; \frac{m_{j-1}}{Nh}\right)$$, $$B\!\left(a+h; \frac{m_j}{Nh}\right)$$ và $$C\!\left(a+2h; \frac{m_{j+1}}{Nh}\right)$$. Theo công thức nội suy Lagrange:

$$2Nh^2 P(x) = (x - a)(x - a - h)m_{j+1} - 2(x - a)(x - a - 2h)m_j + (x - a - h)(x - a - 2h)m_{j-1}.$$

Đạo hàm hai vế và giải phương trình $$P'(x) = 0$$, ta tìm được hoành độ đỉnh của parabol $$y = P(x)$$ đúng bằng:

$$x = a + \frac{1}{2}h + \frac{m_j - m_{j-1}}{2m_j - m_{j-1} - m_{j+1}}h = a_j + \frac{m_j - m_{j-1}}{2m_j - m_{j-1} - m_{j+1}}(a_{j+1} - a_j).$$

Trong trường hợp $$m_{j-1} = m_j = m_{j+1}$$, ta có thể ước lượng $$M_0$$ tương tự bằng cách xét khai triển Taylor tại $$M_0$$ tại ba điểm $$\frac{a_{j-2} + a_{j-1}}{2}$$, $$\frac{a_j + a_{j+1}}{2}$$ và $$\frac{a_{j+2} + a_{j+3}}{2}$$.
