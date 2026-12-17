---
layout: pi_article
issue_slug: "tap8-so09"
section: "Lịch sử Toán học"
title: "Hình học Phi Euclid — Phần V: Những hành trình tương lai"
author: "Lê Vũ Minh Trí, Nguyễn Duy Anh"
pages: "46–49"
lang: vi
permalink: /pi/tap8-so09/hinh-hoc-phi-euclid-phan-5/
---

*Lê Vũ Minh Trí và Nguyễn Duy Anh (Trường THPT chuyên Hà Nội – Amsterdam)*

---

Trong bốn phần trước của loạt bài, chúng ta đã đi qua hai nghìn năm lịch sử của tiên đề thứ năm Euclid, từ những nỗ lực chứng minh bất thành cho tới cuộc cách mạng của Bolyai, Lobachevsky và Gauss. Trong phần cuối này, ta cùng nhìn lại hệ tiên đề hiện đại của hình học, so sánh cấu trúc ba hình học cổ điển (Euclid, Hyperbolic, Elliptic), và bước vào chương mới do Bernhard Riemann mở ra — nền tảng hình học của Thuyết tương đối rộng.

## 1. Hoàn thiện hệ tiên đề hình học

Cuối thế kỷ XIX, các nhà toán học nhận thấy hệ tiên đề của Euclid trong *Cơ sở* tuy vĩ đại nhưng vẫn còn nhiều giả định ngầm về thứ tự điểm, tính liên tục và phép dời hình. Năm 1899, David Hilbert xuất bản cuốn *Grundlagen der Geometrie* (*Cơ sở hình học*), xây dựng một hệ thống chặt chẽ gồm **21 tiên đề** dựa trên **6 khái niệm nguyên thủy** (điểm, đường thẳng, mặt phẳng và ba quan hệ cơ bản: liên thuộc, ở giữa, tương đẳng).

Bên cạnh Hilbert, nhiều nhà toán học khác cũng đề xuất các hệ tiên đề gọn nhẹ và sâu sắc cho hình học Euclid: Giuseppe Peano, Mario Pieri (chỉ dùng đúng **2 khái niệm nguyên thủy** là "điểm" và "chuyển động"), Giuseppe Veronese, Oswald Veblen, R. M. Robinson, E. V. Huntington, H. G. Forder, và George Birkhoff (đưa thước đo và thước đo góc trực tiếp vào tiên đề). Việc tiên đề hóa triệt để giúp làm rõ vai trò độc lập của tiên đề song song và cho phép xây dựng các hình học phi Euclid một cách hoàn toàn nhất quán.

## 2. So sánh Hình học Hyperbolic, Euclid và Elliptic

Khi thay đổi tiên đề song song của Euclid, ta thu được những tính chất hình học khác biệt sâu sắc.

### Hình học Hyperbolic so với Hình học Euclid

- **Tứ giác Saccheri và Lambert:** Các góc đỉnh của tứ giác Saccheri (và góc thứ tư của tứ giác Lambert) đều là **góc nhọn**. Hệ quả trực tiếp là trong mặt phẳng hyperbolic **không tồn tại hình chữ nhật**.
- **Tổng ba góc và diện tích tam giác:** Tổng ba góc của mọi tam giác luôn nhỏ hơn $$180^\circ$$ (hay $$\pi$$). Diện tích của tam giác $$ABC$$ tỉ lệ thuận với *độ khuyết góc* (defect):

$$S_{\triangle ABC} = k^2 \bigl(\pi - (A + B + C)\bigr).$$

- **Tam giác đồng dạng:** Hai tam giác có ba góc tương ứng bằng nhau thì **bằng nhau** (không tồn tại phép vị tự khác đồng nhất bảo toàn góc).
- **Lượng giác và hàm hyperbolic:** Các công thức lượng giác tam giác trong hình học hyperbolic chuyển từ các hàm tròn sang hàm hyperbolic thông qua chuỗi lũy thừa:

$$\cos x = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n}}{(2n)!}, \qquad \sin x = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n+1}}{(2n+1)!},$$

$$\cosh x = \sum_{n=0}^{\infty} \frac{x^{2n}}{(2n)!}, \qquad \sinh x = \sum_{n=0}^{\infty} \frac{x^{2n+1}}{(2n+1)!}.$$

- **Đường thẳng song song:** Qua một điểm nằm ngoài đường thẳng $$d$$, có đúng **hai đường thẳng song song giới hạn** $$d_1, d_2$$ (tiến sát $$d$$ ở vô cực theo hai chiều) và **vô số đường thẳng siêu song song** (ultraparallel) không cắt $$d$$.
- **Chu vi đường tròn:** Trên mặt phẳng hyperbolic có độ cong hằng $$-1$$, chu vi đường tròn bán kính $$r$$ tăng theo hàm mũ:

$$C = 2\pi \sinh r.$$

### Hình học Elliptic so với Hình học Euclid

- **Thứ tự và tách điểm:** Vì các đường thẳng (như các đường tròn lớn trên mặt cầu) đều khép kín và cắt nhau, tiên đề "ở giữa" của hình học Euclid được thay thế bằng *tiên đề tách* (separation axiom) trên bốn điểm.
- **Tổng ba góc và diện tích tam giác:** Tổng ba góc của mọi tam giác luôn lớn hơn $$\pi$$, và diện tích tam giác tỉ lệ thuận với *độ dôi góc* (excess):

$$S_{\triangle ABC} = R^2 \bigl((A + B + C) - \pi\bigr).$$

- **Tứ giác Saccheri và Lambert:** Các góc đỉnh của tứ giác Saccheri và góc thứ tư của tứ giác Lambert đều là **góc tù**.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so09/figures/fig11-ba-mo-hinh-hinh-hoc.svg" alt="Ba mô hình hình học: Hyperbolic (mặt yên ngựa, K < 0), Euclid (mặt phẳng, K = 0) và Elliptic (mặt cầu, K > 0)">
  <figcaption>So sánh ba mô hình hình học cổ điển ứng với độ cong Gauss âm, bằng không và dương.</figcaption>
</figure>

## 3. Cuộc cách mạng của Bernhard Riemann

Ngày **10 tháng 6 năm 1854**, tại Đại học Göttingen, Bernhard Riemann (1826–1866) trình bày bài giảng nhậm chức (Habilitation) huyền thoại trước hội đồng có mặt Carl Friedrich Gauss (bài giảng được xuất bản năm 1868 sau khi Riemann qua đời). Thay vì chỉ xét ba không gian có độ cong hằng, Riemann đặt câu hỏi tổng quát: *Không gian là gì, và ta có thể đo đạc khoảng cách trên một đa tạp nhiều chiều cong bất kỳ như thế nào?*

### Độ cong của đường cong và mặt cong

- Đối với một đường cong phẳng tại điểm $$P$$, **đường tròn mật tiếp** (osculating circle) là đường tròn xấp xỉ tốt nhất đường cong quanh $$P$$. Nếu bán kính đường tròn mật tiếp là $$r$$, thì **độ cong** tại $$P$$ là

$$k = \pm \frac{1}{r}.$$

- Xét một mặt cong **định hướng được** (chẳng hạn mặt cầu, mặt yên ngựa — khác với *dải Möbius* là mặt không định hướng được). Tại mỗi điểm $$P$$ trên mặt, kẻ vectơ pháp tuyến đơn vị $$N$$. Mỗi mặt phẳng chứa $$N$$ cắt mặt cong theo một đường cong phẳng có độ cong $$k$$.
- Leonhard Euler chứng minh rằng khi quay mặt phẳng quanh $$N$$, độ cong đạt giá trị cực đại $$k_1$$ và cực tiểu $$k_2$$ dọc theo **hai đường cong chính** vuông góc với nhau tại $$P$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so09/figures/fig12-hai-duong-cong-chinh.svg" alt="Mặt yên ngựa với pháp tuyến N và hai đường cong chính vuông góc tại điểm P">
  <figcaption>Hai đường cong chính vuông góc tại điểm P trên mặt yên ngựa có độ cong trái dấu nên độ cong Gauss K = k₁k₂ &lt; 0.</figcaption>
</figure>

- **Độ cong Gauss** tại $$P$$ được định nghĩa là tích $$K = k_1 k_2$$. Trong *Định lý tuyệt diệu* (*Theorema Egregium*), Gauss chứng minh một kết quả kinh ngạc: $$K$$ là một đại lượng **nội tại** — chỉ phụ thuộc vào phép đo độ dài trên mặt mà không phụ thuộc vào cách mặt đó được nhúng trong không gian ba chiều. Nói cách khác, sinh vật hai chiều sống trên mặt có thể tự đo được độ cong Gauss của thế giới mình mà không cần bước ra không gian ngoài.

Riemann đã mở rộng tư tưởng nội tại này lên không gian $$n$$ chiều bất kỳ với một metric thay đổi từ điểm này sang điểm khác, khai sinh ra **Hình học Riemann**.

## 4. Từ hình học đến vũ trụ của Einstein

Sáu mươi năm sau bài nói chuyện vượt thời gian của Riemann tại Göttingen, một lý thuyết mới đã làm khuynh đảo Vật lý đương thời — **Thuyết Tương đối** của Albert Einstein. Thuyết Tương đối rộng chỉ ra rằng thời gian và không gian có thể bị cong dựa vào khối lượng vật chất tại một vị trí. Vì vậy, hình học của lý thuyết ấy, hóa ra, lại chẳng phải hình học Euclid, mà là hình học mà những Bolyai, Lobachevsky và Riemann phát triển. Một cách kiểm chứng rực rỡ cho những gì những con người tiên phong ấy đã viết nên.

---

## Tài liệu tham khảo

1. E. T. Bell, *Men of Mathematics: The Lives and Achievements of the Great Mathematicians from Zeno to Poincaré*.
2. David M. Burton, *The History of Mathematics: An Introduction*.
3. M. J. Greenberg, *Euclidean and Non-Euclidean Geometries – Development and History*.
4. David Hilbert, *Grundlagen der Geometrie (Foundations of Geometry)*, Translation by E. J. Townsend, The Open Court Publishing Company, 1950.
5. `https://rosetta.vn/lequanganh/wp-content/uploads/sites/7/2018/07/Riemann.pdf`
