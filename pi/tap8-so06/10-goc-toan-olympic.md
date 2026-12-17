---
layout: pi_article
issue_slug: "tap8-so06"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "37–39"
lang: vi
permalink: /pi/tap8-so06/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi trình bày lời giải các bài toán trong kỳ thi Olympic Toán học trẻ của Hàn Quốc năm 2023 đăng trong số báo 3/2024.

## Lời giải các bài toán Olympic Toán học trẻ Hàn Quốc 2023 (OC64–OC66)

**OC64.** Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn

$$y^2 = x^3 + 2x^2 + 2x + 1.$$

*Lời giải.* Ta phân tích $$y^2 = (x + 1)(x^2 + x + 1)$$. Do $$x^2 + x + 1 > 0$$ nên $$x + 1 \ge 0$$.

- Với $$x = -1$$, ta có $$y = 0$$; cặp $$(-1, 0)$$ thỏa mãn.
- Với $$x \ge 0$$, do $$\gcd(x + 1, x^2 + x + 1) = \gcd(x + 1, x^2) = 1$$ nên $$x + 1 = a^2$$ và $$x^2 + x + 1 = b^2$$ với $$a, b \in \mathbb{N}$$, $$\gcd(a, b) = 1$$. Ta kẹp:

$$x^2 \le x^2 + x + 1 = b^2 \le (x + 1)^2.$$

Do đó $$x^2 + x + 1 = (x + 1)^2$$ (hoặc $$x^2$$, nhưng $$x + 1 > 0$$), suy ra $$x = 0$$ và $$y = \pm 1$$.

Tóm lại, có 3 cặp $$(x, y)$$ thỏa mãn là $$(-1, 0), (0, -1)$$ và $$(0, 1)$$.

---

**OC65.** Cho $$n$$ ($$n \ge 5$$) là một số nguyên dương. Có $$n$$ viên đá trắng và $$n$$ viên đá đen (tổng cộng $$2n$$ viên) xếp thành một hàng trong đó $$n$$ viên đầu tiên có màu trắng và $$n$$ viên tiếp theo có màu đen. Ta có thể thực hiện thao tác sau: chọn một số nguyên dương bất kỳ $$k$$ ($$k \le 2n - 5$$) và đổi chỗ viên đá ở vị trí thứ $$k$$ với viên đá ở vị trí thứ $$k + 5$$. Tìm tất cả các số nguyên dương $$n$$ sao cho chúng ta có thể làm cho $$n$$ viên đá đầu tiên có màu đen và $$n$$ viên đá tiếp theo có màu trắng sau một số hữu hạn lần thao tác.

*Lời giải.* Đáp án: tất cả các số nguyên dương $$n$$ chia hết cho $$5$$.

- **Với $$5 \mid n$$:** Xét dãy các vị trí cách nhau 5 đơn vị $$1, 6, \dots, n + 1$$; ta đổi từng cặp liên tiếp từ phải qua trái để đưa viên đen ở vị trí $$n + 1$$ về vị trí $$1$$ (đồng thời đẩy các viên trắng dịch sang phải 5 vị trí). Làm tương tự với các dãy $$k, k + 5, \dots, k + n$$ cho $$k = 2, 3, \dots, n$$, ta thu được cấu hình yêu cầu.
- **Với $$5 \nmid n$$:** Do chỉ đổi chỗ hai viên ở các vị trí cùng số dư modulo $$5$$, số viên trắng và đen trên mỗi lớp đồng dư modulo $$5$$ là bất biến.
  - *Trường hợp 1:* $$n = 5m + r$$ với $$r \in \{1, 2\}$$. Ban đầu ở các vị trí $$\equiv 1 \pmod{5}$$ có $$m + 1$$ viên trắng và $$m$$ viên đen; ở cấu hình đích có $$m$$ viên trắng và $$m + 1$$ viên đen — vô lý.
  - *Trường hợp 2:* $$n = 5m + r$$ với $$r \in \{3, 4\}$$. Ban đầu ở các vị trí $$\equiv 0 \pmod{5}$$ có $$m$$ viên trắng và $$m + 1$$ viên đen; ở cấu hình đích có $$m + 1$$ viên trắng và $$m$$ viên đen — vô lý.

---

**OC66.** Có $$2023$$ tay vợt tham gia một giải đấu quần vợt theo thể thức vòng tròn, hai tay vợt bất kỳ đấu với nhau đúng một trận. Biết rằng không có trận hòa và không có tay vợt nào thắng tất cả các tay vợt khác. Ta gọi tay vợt $$A$$ là *"có kỹ năng"* nếu với mỗi tay vợt $$B$$ thắng $$A$$, có một tay vợt $$C$$ thắng $$B$$ và thua $$A$$. Biết rằng có đúng $$N$$ ($$N > 0$$) tay vợt "có kỹ năng". Tìm giá trị nhỏ nhất của $$N$$.

*Lời giải.* Giá trị nhỏ nhất của $$N$$ bằng $$3$$.

Chọn tay vợt $$A$$ có số trận thắng nhiều nhất trong cả giải. Đặt $$X$$ là tập các tay vợt thắng $$A$$ ($$X \ne \emptyset$$). Trong giải đấu con trên $$X$$, chọn $$B \in X$$ có số trận thắng nhiều nhất. Đặt $$Y$$ là tập các tay vợt thắng $$B$$ ($$Y \ne \emptyset$$); trong giải đấu con trên $$Y$$, chọn $$C \in Y$$ có số trận thắng nhiều nhất. Dễ thấy $$A, B, C$$ đôi một phân biệt và cả ba đều "có kỹ năng":
- Với mọi $$D$$ thắng $$A$$, nếu $$D$$ thắng mọi tay vợt thua $$A$$ thì số trận thắng của $$D$$ lớn hơn $$A$$, mâu thuẫn. Vậy $$A$$ có kỹ năng.
- Với mọi $$D$$ thắng $$B$$: nếu $$D$$ thua $$A$$ thì có $$A$$ thỏa mãn (vì $$B$$ thắng $$A$$); nếu $$D$$ thắng $$A$$ thì $$D \in X$$, và theo tính cực đại của $$B$$ trong $$X$$ tồn tại $$E \in X$$ thua $$B$$ nhưng thắng $$D$$. Vậy $$B$$ có kỹ năng.
- Tương tự, với mọi $$D$$ thắng $$C$$: nếu $$D$$ thua $$B$$ thì có $$B$$ thỏa mãn; nếu $$D$$ thắng $$B$$ thì $$D \in Y$$ và tồn tại $$E \in Y$$ thua $$C$$ nhưng thắng $$D$$. Vậy $$C$$ có kỹ năng.

*Ví dụ $$N = 3$$:* Cho $$A$$ thắng $$B$$, $$B$$ thắng $$C$$, $$C$$ thắng $$A$$; tất cả $$2020$$ tay vợt còn lại đều thua cả $$A, B, C$$ (các trận giữa họ tùy ý). Khi đó chỉ có đúng $$3$$ tay vợt "có kỹ năng" là $$A, B, C$$.

## Đề thi Sao chổi Tím (Purple Comet) cấp THCS năm 2024 (OC73–OC75)

**OC73.** Cho hình chữ nhật $$ABCD$$ có $$AB = 20$$ và $$AD = 19$$. Điểm $$E$$ nằm trên cạnh $$AD$$ với $$AE = 4$$. Giả sử đường tròn nội tiếp tam giác $$CDE$$ tiếp xúc với $$CE$$ tại $$F$$. Đường tròn tiếp xúc với $$AB, BC$$ và đồng thời tiếp xúc với $$CE$$ tại $$G$$. Khoảng cách $$FG$$ có thể viết được dưới dạng $$\frac{m}{n}$$, trong đó $$m$$ và $$n$$ là các số nguyên dương nguyên tố cùng nhau. Tìm $$m + n$$.

**OC74.** Tìm số cặp có thứ tự $$(A, B)$$ gồm 2 tập hợp $$A \subset B \subset \{1, 2, 3, 4, 5, 6\}$$ thỏa mãn số phần tử của tập $$A$$ cộng với số phần tử của tập hợp $$B$$ là chẵn.

**OC75.** Một đường ống dài $$25$$ mét nối hai hồ chứa được tạo thành từ các đoạn $$2$$ mét và $$3$$ mét xen kẽ nhau: $$2, 3, 2, 3, 2, 3, 2, 3, 2, 3$$. Giả sử ba trong số mười đoạn này được chọn ngẫu nhiên và bỏ ra khỏi đường ống. Khi đó có các số nguyên dương $$m$$ và $$n$$ nguyên tố cùng nhau sao cho $$\frac{m}{n}$$ là xác suất để ba đoạn đó có thể được lắp lại vào đường ống sao cho không có đoạn nào trong ba đoạn được lắp vào vị trí ban đầu và không có đoạn nào trong số bảy đoạn ống còn lại phải di chuyển (các đoạn $$2$$ mét và $$3$$ mét không nhất thiết phải xếp xen kẽ trong cách bố trí mới). Tìm $$m + n$$.
