---
layout: pi_article
issue_slug: "tap2-so08"
volume: 2
issue: 8
year: 2018
slug: "giai-tich-va-cau-chuyen-ve-so-pi"
section: "Quán Toán"
title: "Giải tích và câu chuyện về số π"
author: "Trần Nam Dũng"
pages: "46-50"
lang: vi
permalink: /pi/tap2-so08/giai-tich-va-cau-chuyen-ve-so-pi/
---

Từ thời cổ đại với phương pháp đa giác nội, ngoại tiếp của Archimedes ($$3\frac{10}{71} < \pi < 3\frac{1}{7}$$) đến kỷ lục 35 chữ số thập phân của Ludolph van Ceulen (tính cạnh đa giác $$2^{62}$$ cạnh), cuộc đua tìm chữ số của $$\pi$$ chỉ thực sự bứt phá khi **Giải tích toán học** ra đời cuối thế kỷ 17.

## Kỷ nguyên của Giải tích toán học

Năm 1673, Gottfried Wilhelm Leibniz tìm ra chuỗi:

$$\frac{\pi}{4} = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \frac{1}{11} + \cdots \quad (1)$$

là trường hợp $$x = 1$$ của chuỗi James Gregory (1670):

$$\operatorname{arctg} x = x - \frac{x^3}{3} + \frac{x^5}{5} - \frac{x^7}{7} + \cdots \quad (\lvert x\rvert \le 1). \quad (2)$$

Thay $$x = \frac{\sqrt{3}}{3}$$ vào (2), Abraham Sharp (1699) đạt kỷ lục 71 chữ số đúng. Sau đó các nhà toán học dùng tổ hợp $$\operatorname{arctg}$$ hội tụ nhanh hơn, tiêu biểu là công thức **John Machin**:

$$\operatorname{arctg} 1 = 4\operatorname{arctg}\frac{1}{5} - \operatorname{arctg}\frac{1}{239}$$

giúp tính được 100 chữ số; tiếp nối bởi Euler ($$\operatorname{arctg}1 = \operatorname{arctg}\frac{1}{2} + \operatorname{arctg}\frac{1}{3}$$), De Lagny (127 chữ số), Vega (136/140 chữ số đúng), Dase (200 chữ số), Clausen (248 chữ số) và William Shanks (công bố 707 chữ số, nhưng sau này máy tính năm 1945 phát hiện ông sai từ chữ số thứ 528).

## Kỷ nguyên máy tính, sơ đồ nhân nhanh và thuật toán siêu hiệu quả

Năm 1949, John von Neumann cùng cộng sự tính 2.037 chữ số trên ENIAC; đến 1973, máy CDC-7600 vượt mốc 1 triệu chữ số. Bước nhảy vọt tiếp theo đến từ **thuật toán nhân nhanh**:
- **Thuật toán Karatsuba (1962)**: Dùng $$xy = (10^{2n} + 10^n)x_1 y_1 + 10^n(x_1 - x_0)(y_0 - y_1) + (10^n + 1)x_0 y_0$$ để giảm độ phức tạp nhân hai số $$n$$ chữ số xuống $$O(n^{\log_2 3})$$.
- **Thuật toán Schönhage–Strassen (1971)**: Dùng FFT để tăng tốc nhân các số cực lớn.

Năm 1987, Jonathan và Peter Borwein tìm ra chuỗi hội tụ mỗi số hạng thêm khoảng 25 chữ số:

$$\frac{\pi}{12} = \sum_{n=0}^{\infty} \frac{(-1)^n (6n)!}{(n!)^3 (3n)! \, 5280(236674 + 30303\sqrt{61})^{3n+3/2}} \cdot \left((212175710912\sqrt{61} + 1657145277365) + n(13773980892672\sqrt{61} + 107578229802750)\right)$$

và thuật toán lặp tăng gấp 4 lần số chữ số đúng sau mỗi bước (lấy cảm hứng từ Ramanujan): đặt $$y_0 = \sqrt{2} - 1, a_0 = 6 - 4\sqrt{2}$$, rồi

$$y_{n+1} = \frac{1 - \sqrt[4]{1 - y_n^4}}{1 + \sqrt[4]{1 + y_n^4}}, \qquad a_{n+1} = (1 + y_{n+1})^4 a_n - 2^{2n+3} y_{n+1}(1 + y_{n+1} + y_{n+1}^2)$$

với đánh giá $$0 < a_n - \frac{1}{\pi} < 2^{2n+3} e^{-2^{2n+1}\pi}$$ (chỉ cần $$a_4$$ đã cho 694 chữ số đúng).

## Những công thức nổi tiếng có số $$\pi$$

- **Hình học:** $$C = 2\pi R$$, $$S_{\text{tròn}} = \pi R^2$$, $$S_{\text{cầu}} = 4\pi R^2$$, $$V_{\text{cầu}} = \frac{4}{3}\pi R^3$$.
- **Công thức Viète (1593):** $$\frac{2}{\pi} = \frac{\sqrt{2}}{2} \cdot \frac{\sqrt{2+\sqrt{2}}}{2} \cdot \frac{\sqrt{2+\sqrt{2+\sqrt{2}}}}{2} \cdots$$
- **Công thức Wallis (1665):** $$\frac{\pi}{2} = \frac{2}{1}\cdot\frac{2}{3}\cdot\frac{4}{3}\cdot\frac{4}{5}\cdot\frac{6}{5}\cdot\frac{6}{7}\cdot\frac{8}{7}\cdot\frac{8}{9}\cdots$$
- **Chuỗi Euler (1735):** $$\frac{\pi^2}{6} = \frac{1}{1^2} + \frac{1}{2^2} + \frac{1}{3^2} + \frac{1}{4^2} + \cdots$$
- **Công thức Ramanujan:** $$\frac{1}{\pi} = \frac{2\sqrt{2}}{9801}\sum_{n=0}^{\infty}\frac{(4k)!(1103 + 26390k)}{(k!)^4 396^{4k}}$$ (và công thức Chudnovsky với $$(-640320)^{3k}$$).
- **Công thức Bailey–Borwein–Plouffe (BBP):** $$\pi = \sum_{n=0}^{\infty}\frac{1}{16^n}\left(\frac{4}{8n+1} - \frac{2}{8n+4} - \frac{1}{8n+5} - \frac{1}{8n+6}\right)$$.
- **Thuật toán Brent–Salamin:** $$a_0 = 1, b_0 = \frac{1}{\sqrt{2}}, t_0 = \frac{1}{4}, p_0 = 1$$; $$a_{n+1} = \frac{a_n+b_n}{2}, b_{n+1} = \sqrt{a_n b_n}, t_{n+1} = t_n - p_n(a_n-a_{n+1})^2, p_{n+1} = 2p_n \implies \pi \approx \frac{(a_n+b_n)^2}{4t_n}$$.
- **Đồng nhất thức Euler:** $$e^{i\pi} = -1$$.
- **Công thức & Chuỗi Stirling:** $$n! \approx \sqrt{2\pi n}\left(\frac{n}{e}\right)^n$$.
- **Tích phân Gauss:** $$\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}$$.
- **Chuỗi Fourier** (hệ số $$a_n = \frac{1}{\pi}\int_{-\pi}^{\pi} f(x)\cos(nx)\,dx$$), **phân bố chuẩn** $$f(x) = \frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/2\sigma^2}$$, **phân bố Cauchy chuẩn** $$f(x) = \frac{1}{\pi(1+x^2)}$$, và **tích phân Cauchy** $$f(a) = \frac{1}{2\pi i}\oint_C \frac{f(z)}{z-a}\,dz$$.
