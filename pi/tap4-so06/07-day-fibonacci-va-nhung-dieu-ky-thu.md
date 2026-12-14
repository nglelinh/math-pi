---
layout: pi_article
issue_slug: "tap4-so06"
volume: 4
issue: 6
year: 2020
slug: "day-fibonacci-va-nhung-dieu-ky-thu"
section: "Quán Toán"
title: "Dãy Fibonacci và những điều kỳ thú"
author: "Bùi Thị Minh Hằng – Bùi Thị Thu Hiền"
pages: "51–54"
lang: vi
permalink: /pi/tap4-so06/day-fibonacci-va-nhung-dieu-ky-thu/
---

Fibonacci (1170–1250), tên đầy đủ là Leonardo Pisano, là nhà toán học tài ba nhất phương Tây thời Trung cổ. Ông có nhiều đóng góp cho sự phát triển Toán học ở châu Âu, nổi bật nhất là việc quảng bá hệ số Ả Rập–Ấn Độ tới châu Âu trong tác phẩm *Liber Abaci* (1202). Trong tác phẩm này, ông đã nêu ra bài toán phát triển dân số thông qua đàn thỏ dựa trên một giả thiết như sau:

*Có một đôi thỏ (gồm một thỏ đực và một thỏ cái); một đôi thỏ khi tròn 2 tháng tuổi, sau mỗi tháng đẻ được một đôi thỏ con (gồm một thỏ đực và thỏ cái), và quá trình sinh nở cứ thế tiếp diễn.*

Ban đầu có một đôi thỏ được sinh ra. Từ đó, sau từng tháng, số đôi thỏ trong gia đình nhà thỏ được thể hiện qua dãy số:

$$1, 1, 2, 3, 5, 8, 13, 21, 34, \dots$$

Dãy số đặc biệt này được mang tên nhà toán học phát hiện ra nó: **dãy Fibonacci**.

Cùng với thời gian, người ta phát hiện ra rằng dãy Fibonacci xuất hiện rất nhiều trong tự nhiên, trong cuộc sống và khoa học.

### Trong tự nhiên

Hóa ra số cánh của một bông hoa thường là các số Fibonacci (hoa 1 cánh, hoa 2 cánh, hoa 3 cánh, hoa 5 cánh...). Hay những đường xoắn ốc của một bông hoa hướng dương, trên một quả dứa cũng thường là một số trong dãy Fibonacci. Sự mọc chồi của cây cũng tuân theo qui luật này.

### Trong hội họa, kiến trúc

Các bạn hãy hình dung một hình chữ nhật mà độ dài cạnh của nó là hai số liên tiếp trong dãy Fibonacci. Ta có thể dựng được vô số hình chữ nhật như vậy.

Bây giờ ta thử vẽ một đường cong tiếp xúc với tất cả các cạnh của hình chữ nhật vừa dựng. Người ta gọi đường cong thu được là **Đường xoắn ốc vàng**.

![Hình chữ nhật Fibonacci và Đường xoắn ốc vàng](/public/pi/tap4-so06/figures/fig21_golden_spiral.svg)

Một điều thật thú vị — hầu hết các công trình kiến trúc nổi tiếng trên thế giới đều ẩn chứa đường xoắn ốc vàng trong nó (như Đền Parthenon ở Hy Lạp, Tháp Rùa ở Hồ Gươm, Bảo tàng Vatican ở Italia...). Không chỉ trong kiến trúc, mà trong hội họa, nhiếp ảnh, các danh họa hay nhiếp ảnh gia nổi tiếng trên thế giới đều sử dụng đường xoắn ốc vàng để tạo nên những tác phẩm kinh điển của mình.

### Tỷ số vàng

Thực ra, từ thời Hy Lạp cổ, người ta đã nói về một tỷ lệ của các kích thước khiến cho một khối hình trở nên cân đối nhất, đó là tỷ số vàng. Trong hình chữ nhật vàng, khi bỏ đi phần hình vuông bên trái, ta thu được hình chữ nhật bên phải đồng dạng với hình chữ nhật ban đầu, nghĩa là tỷ lệ hai cạnh của chúng bằng nhau. Tỷ lệ này chính là **Tỷ số vàng $$\Phi$$**, nó xấp xỉ bằng

$$1,618033\dots$$

Các bạn hãy thử đo và kiểm chứng trên cơ thể của mình nhé:
- Chiều cao / đỉnh đầu đến đầu ngón tay $$\approx \Phi$$
- Đỉnh đầu tới đầu ngón tay / đỉnh đầu tới rốn (hoặc cùi chỏ) $$\approx \Phi$$
- Đỉnh đầu tới rốn (hoặc cùi chỏ) / đỉnh đầu tới ngực $$\approx \Phi$$
- Vai đến các đầu ngón tay / khuỷu tay đến các đầu ngón tay $$\approx \Phi\dots$$

Phải chăng Thượng đế đã tạo ra mọi vật trong tự nhiên theo cách riêng của Ngài?

### Dãy Fibonacci dưới lăng kính toán học

Về khía cạnh tính toán, chúng ta thấy đơn giản là:

$$\begin{aligned}
1 + 1 &= 2, & 1 + 2 &= 3, \\
2 + 3 &= 5, & 3 + 5 &= 8, \\
5 + 8 &= 13, & &\dots
\end{aligned}$$

Điều này được hiểu một cách đơn giản: Tổng của hai số liên tiếp tạo nên số tiếp theo. Nếu gọi số hạng thứ $$n$$ của dãy là $$F_n$$, thì ta có hệ thức

$$F_{n+1} = F_n + F_{n-1}.$$

Có vô vàn quy luật ẩn nấp bên trong dãy Fibonacci chờ đợi các bạn khám phá. Hãy thử kiểm tra một vài quy luật đó trong các bài tập dưới đây.

**Bài 1** *(bình phương của các số trong dãy Fibonacci).*

| $$F_n$$ | $$1$$ | $$1$$ | $$2$$ | $$3$$ | $$5$$ | $$8$$ | $$13$$ | $$21$$ | $$\dots$$ |
|---|---|---|---|---|---|---|---|---|---|
| $$F_n^2$$ | $$1$$ | $$1$$ | $$4$$ | $$9$$ | $$25$$ | $$64$$ | $$169$$ | $$441$$ | $$\dots$$ |

Nhưng điều gì sẽ xảy ra nếu ta cộng những bình phương này lại với nhau?

$$1 + 1 = 2, \qquad 1 + 4 = 5, \qquad 4 + 9 = 13, \qquad 9 + 25 = 34; \dots$$

Như vậy cộng những bình phương này lại với nhau ta lại được kết quả là các số Fibonacci trong dãy. Hãy chứng minh điều này.

**Bài 2.** Ta thử cộng tổng các bình phương liên tiếp từ đầu dãy:

$$1 + 1 + 4 = 6, \qquad 1 + 1 + 4 + 9 = 15, \qquad 1 + 1 + 4 + 9 + 25 = 40, \dots$$

Hãy xem nhé: $$6 = 2 \cdot 3$$, $$15 = 3 \cdot 5$$, $$40 = 5 \cdot 8$$, ... đây là tích của các số Fibonacci liên tiếp. Các bạn hãy tự thử chứng minh điều này và tiếp tục khám phá ra những quy luật tiếp theo nhé.

**Bài 3.** Bây giờ ta hãy thử tính tỷ số của hai số liên tiếp trong dãy Fibonacci:

$$\begin{aligned}
13 : 8 &= 1,625, & 21 : 13 &= 1,615\dots \\
34 : 21 &= 1,619\dots, & 55 : 34 &= 1,6176\dots \\
89 : 55 &= 1,61818\dots
\end{aligned}$$

Bạn có thấy điều gì đặc biệt không? Tất cả các tỉ số đều đang tiến dần tới con số thần thánh $$1,618033\dots$$ Các bạn có chứng minh được không?
