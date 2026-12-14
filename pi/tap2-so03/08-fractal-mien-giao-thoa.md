---
layout: pi_article
issue_slug: "tap2-so03"
volume: 2
issue: 3
year: 2018
slug: "08-fractal-mien-giao-thoa"
section: "Toán học và Đời sống"
title: "Fractal – miền giao thoa của Toán học, Nghệ thuật và Quy luật tự nhiên (tiếp theo)"
author: "Phạm Huy Điển"
pages: "43–49"
lang: vi
permalink: /pi/tap2-so03/08-fractal-mien-giao-thoa/
---

## Phần II. Sự ra đời và phát triển của hình học fractal

Mặc dù Benoit Mandelbrot được ghi nhận là người sáng lập và phổ biến hình học fractal nhờ sức mạnh tính toán của máy tính, nền móng toán học của lĩnh vực này đã được xây dựng từ thế kỷ XIX–XX bởi Karl Weierstrass, Georg Cantor, Helge von Koch, Felix Hausdorff, Gaston Julia, Pierre Fatou và Paul Lévy.

### 1. Những "quái vật" của giải tích thế kỷ XIX

Ngày 18/7/1872, Karl Weierstrass công bố tại Viện Hàn lâm Khoa học Hoàng gia Phổ hàm số liên tục khắp nơi nhưng không khả vi tại bất kỳ điểm nào:

$$f(x) = \sum_{n=0}^{\infty} b^n \cos(a^n \pi x), \qquad 0 < b < 1, \quad a \text{ lẻ}, \quad ab > 1 + \frac{3\pi}{2}.$$

Những đường cong không khả vi kiểu này từng bị Charles Hermite gọi là các "quái vật" của giải tích. Năm 1883, Georg Cantor xây dựng **tập Cantor** — tập hợp vô hạn không đếm được nhưng có độ đo Lebesgue bằng 0 và mang tính **tự đồng dạng** (self-similarity): phóng to một phần của tập lại thu được cấu trúc giống hệt toàn bộ tập. Năm 1904, nhà toán học Thụy Điển Helge von Koch đưa ra đường cong bông tuyết Koch — một đường cong liên tục, không khả vi và có chiều dài vô hạn.

![Tập Cantor và đường cong Koch](/public/pi/tap2-so03/figures/fractal-koch-cantor.svg)

### 2. Số chiều Hausdorff và chiều fractal

Felix Hausdorff đề xuất khái niệm số chiều tổng quát (số chiều Hausdorff) để đo kích thước các tập hợp có cấu trúc tinh vi. Với các tập tự đồng dạng, nếu tăng kích thước tuyến tính lên $$K$$ lần mà số đo đặc trưng của tập tăng lên $$H$$ lần, thì số chiều fractal được tính bởi:

$$D = \frac{\log(H)}{\log(K)}.$$

Chẳng hạn, tập Cantor có $$D = \frac{\log 2}{\log 3} \approx 0{,}631$$ và đường cong Koch có $$D = \frac{\log 4}{\log 3} \approx 1{,}262$$.

### 3. Tập Julia, tập Mandelbrot và sự thống nhất

Trong giai đoạn đầu thế kỷ XX, Gaston Julia và Pierre Fatou nghiên cứu phép lặp các hàm phức (tạo nên **tập Julia** — có thể hoàn toàn rời rạc dạng "bụi" như tập Cantor hoặc liên thông). Năm 1967, Mandelbrot đặt câu hỏi *"Bờ biển nước Anh dài như thế nào?"* và đưa ra khái niệm *tự đồng dạng thống kê* cùng *số chiều phân số*. Với sự trợ giúp của máy tính tại IBM, ông vẽ tập hợp các giá trị $$c \in \mathbb{C}$$ sao cho tập Julia tương ứng là liên thông — tạo nên **tập Mandelbrot** trứ danh, mở ra nhịp cầu nối giữa toán học thuần túy, nghệ thuật thị giác và các quy luật tự nhiên.
