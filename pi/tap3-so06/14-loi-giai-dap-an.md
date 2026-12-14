---
layout: pi_article
issue_slug: "tap3-so06"
volume: 3
issue: 6
year: 2019
slug: "loi-giai-dap-an"
section: "Lời giải, đáp án"
title: "Lời giải, đáp án"
pages: "63"
lang: vi
permalink: /pi/tap3-so06/loi-giai-dap-an/
---

## Đường vào Toán học

1. Để ý rằng $$n = n - 1 + \frac{1}{1}$$ với mọi số tự nhiên $$n$$.
2. Gọi $$x = [1; \overline{1}]$$, hãy chứng minh rằng $$x$$ là số thực lớn hơn 1 thỏa mãn phương trình $$x^2 - x - 1 = 0$$ (khi đó $$x = \frac{\sqrt{5}+1}{2}$$; tương tự cho $$[0; \overline{1}]$$ thỏa mãn $$x^2 + x - 1 = 0$$).
3. $$[a; \overline{2a}]$$.
4. Nếu nhập số $$0{,}19532$$ cho thuật toán 4.1 hoặc hai số $$K = 19532$$ và $$M = 100000$$ cho thuật toán 4.2, ta sẽ được kết quả là $$\frac{19}{97}$$ (hoặc theo tạp chí: 192/983).
5. Đáp số: $$1 + \frac{29}{70} = \frac{99}{70}$$.
6. Gọi $$x_n = [0; 2, 3, \dots, n]$$, hãy chứng minh $$\lvert x_n - x_{n+1}\rvert < \frac{1}{n! \cdot (n+1)!}$$ bằng phương pháp quy nạp.
7. Để ý rằng $$a = \frac{1}{2 + \frac{m}{n}}$$ và $$b = \frac{1}{1 + \frac{1}{1 + \frac{m}{n}}}$$ với $$m, n$$ là hai số hữu tỉ dương nào đó. Từ đó suy ra điều phải chứng minh.

## Học cùng Pi

**1. c).** Dãy $$a_n = \sin n$$ không hội tụ. Để thấy điều đó ta sẽ chứng minh rằng tồn tại vô số số $$n$$ mà $$\sin n$$ rất gần 0, đồng thời tồn tại vô số số $$n$$ mà $$\sin n$$ rất gần 1.

Để giá trị của $$\sin n$$ gần 0, ta sẽ chọn $$n$$ sao cho $$n \bmod \pi$$ gần 0, nghĩa là $$\lvert n - k\pi\rvert$$ nhận giá trị đủ bé. Ví dụ, ta sẽ chứng minh tồn tại vô hạn $$n$$ sao cho

$$\lvert n - k\pi\rvert < \frac{1}{4}.$$

Vì $$\pi$$ là số vô tỷ nên các số $$1/\pi, 2/\pi, 3/\pi\dots$$ đều là các số vô tỷ. Đặt

$$a_n = \left[\frac{n}{\pi}\right], \qquad b_n = \frac{n}{\pi} - a_n,$$

nghĩa là, $$a_n$$ là phần nguyên của số $$\frac{n}{\pi}$$ — số nguyên lớn nhất bé hơn $$\frac{n}{\pi}$$, còn $$b_n$$ là phần phân của $$\frac{n}{\pi}$$. Vì $$\frac{n}{\pi}$$ là số vô tỷ nên $$b_n$$ luôn khác 0, và theo định nghĩa của $$a_n$$ ta có

$$0 < b_n < 1.$$

Vì các số $$b_n$$ "dồn cục" trong khoảng $$(0, 1)$$, nên tồn tại vô hạn cặp $$m < n$$ mà khoảng cách giữa $$m, n$$ ngày càng lớn còn khoảng cách giữa $$b_m$$ và $$b_n$$ bé hơn $$\frac{1}{4\pi}$$. Khi đó chọn $$k = a_n - a_m$$, ta sẽ có

$$\lvert (n - m) - k\pi\rvert = \pi \lvert (a_n + b_n) - (a_m + b_m) - k\rvert = \pi \lvert b_n - b_m\rvert < \frac{1}{4}.$$

Mệnh đề thứ hai, tồn tại vô hạn $$n$$ để $$\sin n$$ gần 1, dành cho bạn đọc tự chứng minh.

Thực ra dãy $$b_n$$ thỏa mãn tính chất đẹp đẽ hơn nhiều: chúng "rải" đều trên đoạn $$(0, 1)$$. Kết quả này được chứng minh bởi các nhà toán học H. Weyl (Đức), W. Sierpiński (Ba Lan) và Piers Bohl (Latvia) và mang tên *"Định lý phân bố đều"*.

**6.** Nếu gọi $$a_0$$ là số tiền gửi ban đầu, $$r$$ là lãi suất, $$c$$ là số tiền rút ra hàng tháng, thì ta có

$$a_1 = (1 + r)a_0 - c,$$

và tương tự

$$a_{n+1} = (1 + r)a_n - c.$$

Theo giả thiết $$a_0 = 120.000.000$$, $$r = 0{,}5\% = 0{,}005$$, và cần tìm $$c$$ để sao cho $$a_{24} = 0$$. Công thức cho $$a_n$$ là

$$a_n = (1 + r)^n a_0 - \frac{(1 + r)^n - 1}{r} c.$$

Ta cần xác định $$c$$ sao cho $$a_{24} = 0$$. Đáp số:

$$c \approx 5.318.473.$$

Như vậy mỗi tháng, ông An có thể lấy thêm khoảng gần 320 ngàn so với dự kiến.

## Đố vui

Đáp án là b).

## Toán của Bi

*Xuân Phong thám tử truyện.*

Kết luận của thanh tra Kính là chưa chính xác! Do vậy, thám tử Xuân Phong sẽ không đồng ý với kết luận của thanh tra Kính.

Nhắc lại rằng, theo báo cáo của cảnh sát thì có hai tên trộm. Ngoài ra, bằng chứng tại hiện trường cho thấy trong những tên trộm phải có một kẻ dong dỏng cao, một kẻ hút thuốc, một thuận tay trái, một kẻ có nuôi chó. Do chỉ có Dụ và Fong nuôi chó nên (ít nhất) một trong hai người này tham gia vào vụ trộm. Tương tự, chỉ có Áng và Elly thuận tay trái nên (ít nhất) một trong hai người này tham gia vào vụ trộm. Như vậy, nếu xét đến các bằng chứng về việc nuôi chó và thuận tay trái thì có bốn khả năng sau đây:

- Khả năng 1: Dụ và Áng là thủ phạm;
- Khả năng 2: Dụ và Elly là thủ phạm;
- Khả năng 3: Fong và Áng là thủ phạm;
- Khả năng 4: Fong và Elly là thủ phạm.

Ta biết rằng cả Dụ, Elly, Fong đều hút thuốc nên cả bốn khả năng trên đều hợp lý nếu xét trên bằng chứng về tàn thuốc. Ngoài ra, do trong bốn người Dụ, Áng, Fong, Elly thì Dụ và Áng có dáng cao nên khả năng 4 bị loại trừ. Do vậy, còn lại ba khả năng 1, 2, 3 và chúng đều có thể xảy ra. Chính vì thế, với các bằng chứng đang có, không thể kết luận được rằng Fong và Áng là thủ phạm.
