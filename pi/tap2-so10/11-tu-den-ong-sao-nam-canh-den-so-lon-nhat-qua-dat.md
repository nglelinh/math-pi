---
layout: pi_article
issue_slug: "tap2-so10"
volume: 2
issue: 10
year: 2018
slug: "tu-den-ong-sao-nam-canh-den-so-lon-nhat-qua-dat"
section: "Quán Toán"
title: "Từ đèn ông sao năm cánh đến số lớn nhất quả đất"
author: "Nguyễn Hùng Sơn"
pages: "54-57"
lang: vi
permalink: /pi/tap2-so10/tu-den-ong-sao-nam-canh-den-so-lon-nhat-qua-dat/
---

*Nguyễn Hùng Sơn*

## Từ bữa tiệc sáu người đến Định lý Ramsey

Hãy tưởng tượng bạn được mời đi ăn tiệc và ngồi vào một bàn có 5 người khác (tổng cộng 6 người). Bạn luôn có thể kiểm chứng kết quả kinh điển sau:

**Định lý 1.** *Trong một nhóm sáu người tùy ý, luôn tìm thấy ba người đôi một quen nhau, hoặc đôi một không quen nhau.*

Bằng ngôn ngữ lý thuyết đồ thị: nếu tô tất cả các cạnh của đồ thị đầy đủ $$K_6$$ bởi hai màu, luôn tồn tại một tam giác $$K_3$$ có cả ba cạnh cùng màu (Hình 1).

![Hình 1. Minh họa chứng minh Định lý 1](/public/pi/tap2-so10/figures/ramsey-k6-chung-minh.svg)

Cuối năm 1928, nhà toán học người Anh Frank Ramsey (1903–1930) công bố định lý tổng quát:

**Định lý 2 (Ramsey, 1928).** *Với mỗi số nguyên dương $$k$$, tồn tại số nguyên dương $$n$$ sao cho trong một nhóm $$n$$ người tùy ý, luôn tìm được $$k$$ người đôi một quen nhau hoặc đôi một không quen nhau.*

Số nguyên dương $$n$$ nhỏ nhất thỏa mãn tính chất trên gọi là **số Ramsey thứ $$k$$**, ký hiệu $$R(k)$$.
- $$R(2) = 2$$.
- Với $$k = 3$$: đồ thị $$K_5$$ có thể tô bởi 2 màu mà không tạo thành $$K_3$$ cùng màu — chính là hình ảnh **Đèn Ông sao Năm cánh** (5 cạnh ngoài tô một màu, 5 cạnh ngôi sao bên trong tô màu kia, Hình 2). Do đó $$R(3) = 6$$.

![Hình 2. Đèn Ông sao Năm cánh minh họa cách tô K5 không có K3 cùng màu](/public/pi/tap2-so10/figures/ramsey-den-ong-sao-k5.svg)

- $$R(4) = 18$$.
- Với $$k = 5$$, loài người vẫn chưa biết chính xác $$R(5)$$, mới chỉ biết $$43 \le R(5) \le 48$$. Đồ thị $$K_{43}$$ có $$\frac{43 \cdot 42}{2} = 903$$ cạnh nên có tới $$2^{903} \approx 10^{271}$$ cách tô màu — ngay cả siêu máy tính mạnh nhất thế giới *Summit* ($$2 \cdot 10^{17}$$ phép tính/giây) cũng phải mất $$5 \cdot 10^{253}$$ giây mới kiểm tra hết!
- Với $$k \ge 6$$: $$102 \le R(6) \le 165$$, $$205 \le R(7) \le 540$$, $$282 \le R(8) \le 1870$$.

## Số Graham — “Số lớn nhất quả đất”

Năm 1971, Ronald Graham và Bruce Rothschild chứng minh định lý tổng quát về tô màu khối hộp $$n$$ chiều: tồn tại $$n$$ sao cho mọi cách tô hai màu các cạnh của khối lập phương $$n$$ chiều đều chứa một mặt phẳng 2 chiều có cả 4 cạnh và 2 đường chéo cùng màu. Để viết cận trên cho số $$n$$ đó, Donald Knuth đã dùng ký hiệu mũi tên lên:

$$a \uparrow^k b = a \underbrace{\uparrow \dots \uparrow}_{k\text{ lần}} b,$$

trong đó $$a \uparrow b = a^b$$, $$a \uparrow\uparrow b = a^{a^{\cdot^{\cdot^a}}}$$ ($$b$$ tầng), và các phép toán thực hiện từ phải sang trái:
- $$3 \uparrow\uparrow 3 = 3^{3^3} = 3^{27} = 7.625.597.484.987$$.
- $$3 \uparrow\uparrow\uparrow 3 = 3 \uparrow\uparrow 7.625.597.484.987$$ (tháp lũy thừa cao hơn 7,6 nghìn tỷ tầng số 3!).

Định nghĩa dãy $$(G_n)_{n \ge 0}$$ bởi:

$$G_0 = 3 \uparrow\uparrow\uparrow\uparrow 3, \qquad G_n = 3 \underbrace{\uparrow \dots \uparrow}_{G_{n-1}\text{ mũi tên}} 3 \quad (n \ge 1).$$

**Số Graham** là $$G = G_{64}$$ — con số lớn nhất từng được sử dụng một cách nghiêm túc trong một bài báo toán học và được ghi vào *Kỷ lục Guinness thế giới* năm 1997! (Về sau, một số cận dưới mới cho bài toán Graham–Rothschild như $$GR(1, 2, 2) > 10$$ cũng tiếp tục được các nhà toán học nghiên cứu).
