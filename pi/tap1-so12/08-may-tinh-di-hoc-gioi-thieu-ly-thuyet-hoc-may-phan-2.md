---
layout: pi_article
issue_slug: "tap1-so12"
volume: 1
issue: 12
year: 2017
slug: "may-tinh-di-hoc-gioi-thieu-ly-thuyet-hoc-may-phan-2"
section: "Khoa học máy tính"
title: "Máy tính đi học: Giới thiệu lý thuyết học máy (phần 2)"
author: "Nguyễn Hùng Sơn"
pages: "38-41"
lang: vi
permalink: /pi/tap1-so12/may-tinh-di-hoc-gioi-thuyet-hoc-may-phan-2/
---

Tiếp nối phần 1 về suy luận quy nạp, khái niệm học gần như chính xác (PAC learning) và tính có thể học được (learnability), phần 2 giới thiệu độ đo Vapnik-Chervonenkis ($$VCdim$$) nhằm phân biệt các lớp bài toán có thể và không thể học được, đồng thời đánh giá số mẫu huấn luyện tối thiểu cần thiết.

## Ví dụ về thuật toán PAC

Xét bài toán học khái niệm "đạt điểm chuẩn" vào một trường đại học từ khảo sát ngẫu nhiên các thí sinh. Không gian đối tượng là $$\mathcal{X} = \mathbb{R}$$, tập giả thuyết $$\mathbb{H}$$ gồm các hàm đặc trưng cho khoảng $$[\theta, \infty)$$:

$$\chi_\theta(x) = \begin{cases} 0, & \text{nếu } x < \theta \\ 1, & \text{nếu } x \ge \theta \end{cases}$$

Tập huấn luyện $$S = \{(x_1, d_1), \dots, (x_n, d_n)\}$$ gồm điểm số $$x_i \in \mathbb{R}$$ và nhãn $$d_i \in \{0, 1\}$$. Gọi $$\theta_0$$ là điểm chuẩn thực tế, xét thuật toán $$\mathcal{L}$$:

$$\mathcal{L}(S) = \begin{cases} \infty, & \text{nếu tất cả } d_i \text{ đều bằng } 0 \\ \min(\{x_i : d_i = 1\}), & \text{trong trường hợp ngược lại} \end{cases}$$

Giả sử $$\mu : \mathbb{R} \to \mathbb{R}^+$$ là một phân bố xác suất bất kỳ trên $$\mathbb{R}$$ ($$\int_{-\infty}^{\infty} \mu(x)\,dx = 1$$). Với mọi $$0 < \varepsilon, \delta < 1$$, tồn tại $$m_0 = m_0(\varepsilon, \delta)$$ sao cho với mọi $$m > m_0$$:

$$P_\mu(\{S \in \mathcal{S}(m, c) : error_c(\chi_{\lambda^*}) < \varepsilon\}) > 1 - \delta$$

trong đó $$\lambda^* = \mathcal{L}(S)$$ và $$c = \chi_{\lambda_0}$$. Ta có:

$$error_c(\chi_{\lambda^*}) = \mu([\lambda_0, \lambda^*)) = \int_{\lambda_0}^{\lambda^*} \mu(x)\,dx$$

![Khoảng sai số error_c](/public/pi/tap1-so12/figures/may-tinh-di-hoc-p40.svg)

Đặt $$\beta_0 = \sup\{\beta : \mu([\lambda_0, \beta)) < \varepsilon\}$$, khi đó:

$$error_c(\chi_{\lambda^*}) \ge \varepsilon \Leftrightarrow \forall x_i \in S : x_i \notin [\lambda_0, \beta_0].$$

Do đó $$P_\mu(\{(x_1, \dots, x_m) : \forall x_i \in S : x_i \notin [\lambda_0, \beta_0]\}) \le (1 - \varepsilon)^m$$, suy ra:

$$\mu^m\{S \in \mathcal{S}(m, f_{\lambda_0}) : er_\Omega(f_{\lambda^*}) < \varepsilon\} \ge 1 - (1 - \varepsilon)^m.$$

Chọn $$m \ge m_0 = \left\lceil \frac{1}{\varepsilon}\ln\frac{1}{\delta} \right\rceil$$ thì điều kiện PAC được thỏa mãn. Theo Định lý 1 ở phần 1, chỉ cần $$\mathbb{H}$$ là tập khái niệm có thể học được thì mọi thuật toán "học sinh gương mẫu" (không mắc lỗi trên tập huấn luyện) đều là thuật toán PAC.

## Độ đo VC (VC dimension)

Xét không gian giả thuyết $$\mathbb{H}$$ trên không gian đối tượng $$\mathcal{X}$$. Với mỗi $$m \in \mathbb{N}$$ và tập $$S = \{x_1, x_2, \dots, x_m\} \subset \mathcal{X}$$, mỗi giả thuyết $$h \in \mathbb{H}$$ xác định một tập con $$h(S) = \{x \in S : h(x) = 1\}$$, biểu diễn dưới dạng vector:

$$h(S) = \langle h(x_1), h(x_2), \dots, h(x_m) \rangle \in \{0, 1\}^m.$$

Số tập con của $$S$$ có thể tách được bằng $$\mathbb{H}$$ là:

$$\Pi_\mathbb{H}(S) = \lvert \{\langle h(x_1), h(x_2), \dots, h(x_m) \rangle \in \{0, 1\}^m : h \in \mathbb{H}\} \rvert$$

và đặt:

$$\Pi_\mathbb{H}(m) = \max_{\lvert S \rvert = m} \{\Pi_\mathbb{H}(S)\} \le 2^m.$$

Nếu $$\Pi_\mathbb{H}(S) = 2^m$$, ta nói tập $$S$$ *bị băm* (shattered) bởi $$\mathbb{H}$$.

![Hình 1: Tập S_1 gồm 3 điểm thẳng hàng](/public/pi/tap1-so12/figures/may-tinh-di-hoc-hinh-1.svg)

*Hình 1: Với tập $$S_1$$ gồm 3 điểm thẳng hàng thì $$\Pi_\mathbb{H}(S_1) = 7$$.*

- **Ví dụ 1.** Với $$\mathcal{X} = \mathbb{R}^2$$ và $$\mathbb{H}$$ là tập các hình tròn: nếu $$S_1$$ gồm 3 điểm thẳng hàng thì $$\Pi_\mathbb{H}(S_1) = 7$$ (Hình 1); nếu $$S_2$$ gồm 3 điểm không thẳng hàng thì $$\Pi_\mathbb{H}(S_2) = 8$$ (Hình 2). Vậy $$\Pi_\mathbb{H}(3) = 8 = 2^3$$.

**Định nghĩa 1 (Độ đo Vapnik-Chervonenkis).** *Độ đo $$VCdim$$ của không gian giả thuyết $$\mathbb{H}$$ là:*

$$VCdim(\mathbb{H}) = \max\{m : \Pi_\mathbb{H}(m) = 2^m\}.$$

**Chú ý:** *Nếu tập $$\{m : \Pi_\mathbb{H}(m) = 2^m\}$$ là vô hạn thì $$VCdim(\mathbb{H}) = \infty$$.*

![Hình 2: Tập S_2 gồm 3 điểm không thẳng hàng](/public/pi/tap1-so12/figures/may-tinh-di-hoc-hinh-2.svg)

*Hình 2: Với tập $$S_2$$ gồm 3 điểm không thẳng hàng thì $$\Pi_\mathbb{H}(S_2) = 8 = 2^3$$.*

- **Ví dụ 2.** Với $$\mathbb{H}$$ là tập các hình tròn trên mặt phẳng, $$VCdim(\mathbb{H}) \ge 3$$. Với mọi bộ 4 điểm $$S = \{A, B, C, D\}$$, luôn tồn tại ít nhất một tập con không thể tách bởi một đường tròn, nên $$\Pi_\mathbb{H}(4) < 2^4$$ và $$VCdim(\mathbb{H}) = 3$$.

- **Ví dụ 3.** Xét $$\mathcal{X} = \mathbb{R}^2$$ và $$\mathbb{P}$$ là tập các hàm phân loại tuyến tính $$L(x, y) = \operatorname{sign}(ax + by + c)$$. Hình 3 minh họa 3 điểm không thẳng hàng bị băm bởi $$\mathbb{P}$$, cho thấy $$VCdim(\mathbb{P}) \ge 3$$.

![Hình 3: 3 điểm bị băm bởi các hàm phân loại tuyến tính](/public/pi/tap1-so12/figures/may-tinh-di-hoc-hinh-3.svg)

*Hình 3: Ví dụ 3 điểm trên mặt phẳng bị băm bởi các hàm phân loại tuyến tính.*

Để chứng minh $$VCdim(\mathbb{P}) \le 3$$, ta dùng định lý sau:

**Định lý 1 (Định lý Radon).** *Với mọi tập $$S$$ gồm $$(n + 2)$$ điểm trong không gian $$\mathbb{R}^n$$ tồn tại tập con $$E \subset S$$ sao cho*

$$\operatorname{convex}(E) \cup \operatorname{convex}(S - E) \ne \emptyset$$

*(với $$\operatorname{convex}(E)$$ là bao lồi của $$E$$).*

Từ định lý Radon suy ra lớp các hàm phân loại tuyến tính trong $$\mathbb{R}^n$$ có $$VCdim = n + 1$$.

## Các định lý cơ bản của lý thuyết học máy

**Định lý 2 (Điều kiện cần).** *Nếu $$VCdim(\mathbb{H}) = \infty$$ thì $$\mathbb{H}$$ không phải là tập có thể học được.*

Ví dụ: Với $$\mathcal{X} = \mathbb{R}$$ và $$\mathbb{H} = \{f : x \mapsto \operatorname{sign}(\sin(ax)) : a \in \mathbb{R}^+\}$$, ta có $$VCdim(\mathbb{H}) = \infty$$ nên không thể học được trong không gian giả thuyết này.

**Định lý 3 (Định lý cơ bản của lý thuyết học máy).** *Nếu $$VCdim(\mathbb{H})$$ hữu hạn thì tập $$\mathbb{H}$$ có thể học được.*

**Định lý 4.** *Giả sử $$VCdim(\mathbb{H}) = d$$ với $$1 \le d < \infty$$. Khi đó nếu $$\mathcal{L}$$ là thuật toán học sinh gương mẫu thì $$\mathcal{L}$$ là thuật toán PAC, và số mẫu huấn luyện cần thiết thỏa mãn:*

$$m_L(\mathbb{H}, \delta, \varepsilon) \le \left\lceil \frac{4}{\varepsilon}\left(d\log\frac{12}{\varepsilon} + \log\frac{2}{\delta}\right) \right\rceil.$$

## Các mốc quan trọng của học máy (Machine Learning)

Học máy (ML) là nhánh của trí tuệ nhân tạo (AI) nghiên cứu các thuật toán giúp chương trình tự học từ dữ liệu thay vì lập trình cứng trước.

- **1950:** Trắc nghiệm Turing.
- **1952:** Arthur Samuel viết chương trình chơi cờ ca-rô đầu tiên.
- **1957:** Frank Rosenblatt đề xuất mạng nơ-rôn đầu tiên (Perceptron).
- **1967:** Thuật toán $$k - NN$$.
- **1979:** Xe tự hành Stanford Cart (Moravec) vượt qua phòng có nhiều chướng ngại vật trong 5 giờ.
- **1981:** Gerald Dejong giới thiệu Explanation Based Learning (EBL).
- **1985:** Terry Sejnowski phát triển NetTalk học phát âm.
- **1990–:** Chuyển dịch từ *knowledge-driven approach* sang *data-driven approach*.
- **1997:** Deep Blue (IBM) thắng nhà vô địch cờ vua thế giới.
- **2006:** "Deep learning" (Geoffrey Hinton).
- **2010:** Kinect (Microsoft) nhận diện 30 cử chỉ người dùng.
- **2011:** Watson (IBM) thắng cuộc thi Jeopardy; Google xây dựng hệ thống Brain phân loại vật thể.
- **2012:** Google X Lab tự động nhận diện mèo trong video YouTube.
- **2014:** DeepFace (Facebook) nhận dạng khuôn mặt trong ảnh.
- **2015:** Amazon ra mắt nền tảng học máy; Microsoft ra mắt Distributed Machine Learning Toolkit; lời kêu gọi chống vũ khí tự điều khiển.
- **2016:** AlphaGo (Google) thắng kiện tướng cờ vây.
