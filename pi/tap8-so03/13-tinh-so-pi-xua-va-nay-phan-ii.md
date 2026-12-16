---
layout: pi_article
issue_slug: "tap8-so03"
volume: 8
issue: "3"
year: 2024
slug: "13-tinh-so-pi-xua-va-nay-phan-ii"
section: "Lịch sử Toán học"
title: "Tính số Pi: Xưa và nay — Phần II: Tính số Pi - từ thế kỷ XVII đến nay"
author: "Tạ Duy Phượng, Nguyễn Hoàng Vũ"
pages: "47–50"
lang: vi
permalink: /pi/tap8-so03/13-tinh-so-pi-xua-va-nay-phan-ii/
---

*Tạ Duy Phượng*[^1], *Nguyễn Hoàng Vũ*[^2]

## Lời dẫn

Số $$\pi$$ chắc chắn là hằng số nổi tiếng và hấp dẫn nhất trong Toán học.

Cái tên “Pi Day – Ngày $$\pi$$” lần đầu tiên được đề nghị bởi nhà Vật lý Larry Shaw, vào ngày 14 tháng Ba năm 1988 ở Bảo tàng Exploratorium, trung tâm San Francisco, vì 3,14 là giá trị gần đúng của số $$\pi$$, nó cũng trùng với ngày sinh của Albert Einstein (14–3–1879). Kể từ đó, rất nhiều người yêu toán trên thế giới cứ đến 14 tháng 3 lại tập trung kỷ niệm hằng số này và qua đó thể hiện tình yêu với toán học.

Phần 1 (Tạp chí Pi, tập 7, tháng 3–2023) đã giới thiệu Lịch sử tính số Pi cho tới thế kỷ XVII với phương pháp tính chủ yếu nhờ thuật toán nhân đôi số cạnh của đa giác đều nội ngoại tiếp hình tròn của Archimedes. Phần 2 tiếp tục giới thiệu cách tính gần đúng số Pi nhờ các công thức khai triển số $$\pi$$ dưới dạng chuỗi và trên máy tính, chủ yếu từ thế kỷ XVII cho tới nay.

## Tính gần đúng số Pi dưới dạng chuỗi

Madhava (1340–1425), nhà toán học Ấn Độ, là người đầu tiên sử dụng công thức chuỗi vô hạn dưới đây để tính số $$\pi$$:

$$\pi = \sqrt{12} \sum_{k=1}^{\infty} \frac{(-1)^{k+1}}{(2k - 1) \cdot 3^{k-1}}. \tag{1}$$

Công thức $$(1)$$ cũng được Leibniz, nhà toán học Đức tìm ra vào năm 1676. Công thức $$(1)$$ sau này được gọi là *chuỗi Madhava–Leibniz*.

Trong hai cuốn sách của ba nhà toán học Nhật Bản, Sawaguchi Kazayuki (1670, Hình 1), Machinag và Ohashi (1687, Hình 2) đã đưa ra công thức $$(2)$$ tính số $$\pi$$:

$$\pi = \lim_{n \to \infty} \frac{4}{n^2} \sum_{j=1}^n \sqrt{n^2 - j^2}. \tag{2}$$

*Giải thích công thức $$(2)$$:* Chia $$\dfrac{1}{4}$$ hình tròn bán kính $$OA = OB = 1$$ thành $$n$$ dải rộng bằng nhau. Vì (Hình 3) mỗi dải chữ nhật có chiều rộng bằng $$\dfrac{1}{n}$$ và chiều dài bằng (theo Định lý Pythagoras) $$\sqrt{1 - \left(\dfrac{j}{n}\right)^2}$$ nên diện tích của dải chữ nhật thứ $$j$$ bằng

$$S_j = \frac{1}{n}\sqrt{1 - \left(\frac{j}{n}\right)^2} = \frac{1}{n^2}\sqrt{n^2 - j^2}.$$

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-13-h3-riemann.svg" alt="Hình 3: Chia 1/4 hình tròn bán kính 1 thành n dải chữ nhật">
  <figcaption>Hình 3.</figcaption>
</figure>

Tổng diện tích các hình chữ nhật bằng

$$S_n = \sum_{i=1}^n S_i = \frac{1}{n^2} \sum_{j=1}^n \sqrt{n^2 - j^2}.$$

Khi $$n \to \infty$$ thì $$S_n$$ tiến tới diện tích ($$= \dfrac{\pi}{4}$$) của $$\dfrac{1}{4}$$ hình tròn bán kính 1. Suy ra công thức $$(2)$$.

Về mặt lý thuyết, theo công thức $$(2)$$, người Nhật có thể tính gần đúng số $$\pi$$ với độ chính xác bất kỳ khi chọn số $$n$$ đủ lớn. Tuy nhiên, chuỗi này hội tụ rất chậm vì phải khai căn, giống như trong phương pháp của Archimedes hoặc công thức của François Viète (xem [1]).

Chưa có cơ sở để khẳng định người Nhật đã thực sự sử dụng công thức $$(2)$$ để tính gần đúng số $$\pi$$. Tuy nhiên, John Wallis đã tiếp cận tương tự: Vì $$\dfrac{1}{4}$$ đường tròn tâm $$O$$ bán kính bằng 1 trong góc phần tư thứ nhất có phương trình $$y = \sqrt{1 - x^2}$$ và có diện tích bằng $$\dfrac{\pi}{4}$$ nên theo ngôn ngữ tích phân hiện đại:

$$\frac{\pi}{4} = \int_0^1 \sqrt{1 - x^2}\,dx.$$

John Wallis trong cuốn *Arithmetica infinitorum* (1655) đã rất vất vả để tìm ra công thức mà bây giờ được gọi là *tích Wallis* hay *tích vô hạn*:

$$\frac{\pi}{2} = \frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdot \frac{8}{7} \cdot \frac{8}{9} \dots \tag{3}$$

Ngày nay, nhờ kỹ thuật tính tích phân từng phần, học sinh lớp 12 cũng có thể chứng minh được

$$\int_0^{\frac{\pi}{2}} \sin^{2m} x\,dx = \frac{1 \cdot 3 \cdot 5 \cdot \dots \cdot (2m - 1)}{2 \cdot 4 \cdot 6 \cdot \dots \cdot 2m} \frac{\pi}{2}$$

và

$$\int_0^{\frac{\pi}{2}} \sin^{2m+1} x\,dx = \frac{2 \cdot 4 \cdot 6 \cdot \dots \cdot 2m}{1 \cdot 3 \cdot 5 \cdot \dots \cdot (2m + 1)}.$$

Lấy giới hạn hai vế khi $$m \to \infty$$, và vì giới hạn của vế trái của chúng bằng nhau, nên giới hạn của vế phải bằng nhau và ta suy ra công thức Wallis $$(3)$$.

Công thức Wallis là một cột mốc quan trọng trong lịch sử tính số $$\pi$$: Wallis là người đầu tiên trong lịch sử tìm ra chuỗi vô hạn chỉ gồm các phép tính đơn giản, không có căn bậc hai gây khó khăn khi tính toán bằng số như trong các công thức của Archimedes hoặc Viète.

Vào những năm 1660, nhà khoa học người Anh Isaac Newton và nhà toán học người Đức Gottfried Wilhelm Leibniz đã xây dựng phép toán vi phân (calculus), dẫn tới phát hiện rất nhiều chuỗi vô hạn cho phép tính số $$\pi$$.

James Gregory vào năm 1672 và Leibniz vào năm 1674, độc lập nhau, đã đưa ra công thức (ngày nay được gọi là công thức Gregory–Leibnitz) tính $$\arctan$$ của $$t, \ 0 \le t \le 1$$:

$$\arctan t = t - \frac{t^3}{3} + \frac{t^5}{5} - \frac{t^7}{7} + \frac{t^9}{9} - \dots \tag{4}$$

*Giải thích:* Ta có

$$\arctan t = \int_0^t \frac{1}{1 + x^2}\,dx.$$

Vì $$\dfrac{1}{1 + u} = 1 - u + u^2 - u^3 + \dots$$ nên

$$\int_0^t \frac{1}{1 + x^2}\,dx = \int_0^t (1 - x^2 + x^4 - x^6 + \dots)\,dx = t - \frac{t^3}{3} + \frac{t^5}{5} - \frac{t^7}{7} + \dots$$

Suy ra công thức Gregory–Leibnitz $$(4)$$.

Cho $$t = 1$$ ta có

$$\frac{\pi}{4} = \arctan 1 = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} + \dots$$

Tuy nhiên, chuỗi này hội tụ rất chậm, thí dụ, cần phải tính hơn 300 số hạng để nhận được số $$\pi$$ chính xác đến hai chữ số thập phân, và số gần đúng này không chính xác bằng $$3\dfrac{1}{7}$$, giá trị mà Archimedes đã nhận được hơn 2000 năm trước.

Vì vậy, cần xem xét công thức $$(4)$$ tỉ mỉ hơn.

Năm 1699, nhà toán học người Anh Abraham Sharp đã dùng chuỗi Gregory–Leibnitz $$(4)$$ với $$t = \dfrac{1}{\sqrt{3}}$$ để tính số $$\pi$$ chính xác đến 71 chữ số:

$$\frac{\pi}{6} = \arctan \frac{1}{\sqrt{3}} = \frac{1}{\sqrt{3}}\left(1 - \frac{1}{3 \cdot 3} + \frac{1}{5 \cdot 3^2} - \dots\right). \tag{5}$$

Kỷ lục này phá vỡ kỷ lục tính gần đúng số $$\pi$$ đến 39 chữ số được thiết lập nhờ thuật toán Archimedes và cho thấy sức mạnh của Giải tích.

Năm 1719, nhà toán học người Pháp de Lagny đã tính gần đúng số $$\pi$$ đến 127 chữ số thập phân (có 100 chữ số chính xác) nhờ chuỗi Sharp $$(5)$$.

Năm 1706, John Machin (1680–1752) sử dụng mẹo sau đây để tăng tốc độ hội tụ của chuỗi Gregory–Leibnitz $$(4)$$: Với $$\tan \beta = \dfrac{1}{5}$$ ta có

$$\tan 2\beta = \frac{2\tan\beta}{1 - \tan^2\beta} = \frac{5}{12}$$

và

$$\tan 4\beta = \frac{2\tan 2\beta}{1 - \tan^2 2\beta} = \frac{120}{119}.$$

Suy ra

$$\tan\!\left(4\beta - \frac{\pi}{4}\right) = \frac{\tan 4\beta - \tan\frac{\pi}{4}}{1 + \tan 4\beta \tan\frac{\pi}{4}} = \frac{\frac{120}{119} - 1}{1 + \frac{120}{119}} = \frac{1}{239}.$$

Vậy

$$\arctan \frac{1}{239} = 4\beta - \frac{\pi}{4} = 4\arctan \frac{1}{5} - \frac{\pi}{4}.$$

Áp dụng công thức $$(4)$$ ta được

$$\begin{aligned}
\frac{\pi}{4} &= 4\arctan \frac{1}{5} - \arctan \frac{1}{239} \\
&= 4\left(\frac{1}{5} - \frac{1}{3 \cdot 5^3} + \frac{1}{5 \cdot 5^5} - \dots\right) - \left(\frac{1}{239} - \frac{1}{3 \cdot 239^3} + \frac{1}{5 \cdot 239^5} - \dots\right). \tag{6}
\end{aligned}$$

Vì 239 là đủ lớn, nên $$\arctan \dfrac{1}{239}$$ là số đủ nhỏ. Hơn nữa, do các số hạng liên tiếp trong phân tích chuỗi $$\arctan \dfrac{1}{5}$$ chỉ chênh nhau một đại lượng $$\dfrac{1}{5^2} = 0,04$$ nên có thể dễ dàng tính bằng tay $$\arctan \dfrac{1}{5}$$. Từ nhận xét này, John Machin đã tính bằng tay xấp xỉ số $$\pi$$ đến 100 chữ số.

Dưới đây là một số công thức được Euler (1707–1783) phát hiện và trình bày trong cuốn sách *Introductio in Analysin infinitorum* (1748).

Từ công thức đã được Newton chứng minh

$$\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots,$$

Euler đặt $$x^2 = y$$ và xét phương trình

$$\sin x = 0 \tag{7}$$

như phương trình bậc vô hạn, ta có (với $$y \ne 0$$):

$$1 - \frac{y}{3!} + \frac{y^2}{5!} - \frac{y^3}{7!} + \dots = 0. \tag{8}$$

Nghiệm của phương trình $$(7)$$ là $$0, \pm\pi, \pm 2\pi, \dots$$ Do đó nghiệm của $$(8)$$ là $$\pi^2, (2\pi)^2, \dots$$

Theo tính chất của phương trình bậc vô hạn, tổng nghịch đảo của các nghiệm của $$(8)$$ ngược dấu hệ số của $$y$$, tức là

$$\frac{1}{\pi^2} + \frac{1}{(2\pi)^2} + \frac{1}{(3\pi)^2} + \dots = \frac{1}{3!}$$

hay

$$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \frac{\pi^2}{6}. \tag{9}$$

Lưu ý rằng Jacques Bernoulli (và cả Leibniz) tuy chứng minh được sự hội tụ của chuỗi $$(9)$$, nhưng đã không tính được tổng này.

Tương tự cho $$\cos x$$, Euler tính được

$$\frac{\pi^2}{8} = \frac{1}{1^2} + \frac{1}{3^2} + \frac{1}{5^2} + \dots \tag{10}$$

Nhân $$(10)$$ với 2 và trừ cho $$(9)$$, ta được

$$\frac{\pi^2}{12} = \frac{1}{1^2} - \frac{1}{2^2} + \frac{1}{3^2} - \frac{1}{4^2} + \frac{1}{5^2} + \dots$$

Euler đã dùng công thức

$$\frac{\pi^2}{6} = \frac{2^2}{2^2 - 1} \cdot \frac{3^2}{3^2 - 1} \cdot \frac{5^2}{5^2 - 1} \cdot \frac{7^2}{7^2 - 1} \cdot \dots$$

để tính logarithm của $$\pi$$.

Euler cũng đã chứng minh công thức

$$\arctan \frac{1}{p} = \arctan \frac{1}{p + q} + \arctan \frac{q}{p^2 + pq + 1}.$$

Cho $$p = q = 1$$ ta được

$$\frac{\pi}{4} = \arctan 1 = \arctan \frac{1}{2} + \arctan \frac{1}{3}.$$

Tính $$\arctan \dfrac{1}{7}$$ và $$\arctan \dfrac{3}{79}$$ trong công thức

$$\pi = 20\arctan \frac{1}{7} + 8\arctan \frac{3}{79}$$

theo công thức hội tụ nhanh

$$\arctan x = \frac{y}{x}\left(1 + \frac{2}{3}y + \frac{2 \cdot 4}{3 \cdot 5}y^2 + \frac{2 \cdot 4 \cdot 6}{3 \cdot 5 \cdot 7}y^3 + \dots\right)$$

với $$y = \dfrac{x^2}{1 + x^2}$$, Euler đã tính gần đúng số $$\pi$$ đến 20 chữ số trong vòng 1 giờ.

Trên đây chỉ là một số trong rất nhiều công thức của Euler tính gần đúng số $$\pi$$ theo chuỗi.

## Tài liệu tham khảo

1. Tạ Duy Phượng, Đoàn Thị Lệ, Cung Thị Kim Thành, Mai Văn Thu, Nguyễn Hoàng Vũ, *Tính số Pi: Xưa và Nay, Phần 1: Tính số Pi: Xưa*, Tạp chí Pi, Tập 7, số 3, 2023.
2. Petr Beckmann, *A History of $$\pi$$ (Pi)*, St. Martin's Press, New York, in lần thứ ba, 1974.
3. Lennart Berggren, Jonathan Borwein, Peter Borwein, *Pi: A Source Book* (Second Edition), Springer, 2000.
4. Một số tư liệu trên Internet.

[^1]: Viện Toán học.
[^2]: Hà Nội.
