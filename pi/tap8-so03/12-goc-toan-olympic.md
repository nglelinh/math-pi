---
layout: pi_article
issue_slug: "tap8-so03"
volume: 8
issue: "3"
year: 2024
slug: "12-goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "45–46"
lang: vi
permalink: /pi/tap8-so03/12-goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày với các bạn lời giải các bài toán trong kỳ thi Olympic toán vùng Trung Mỹ và Caribê năm 2023 đăng trong số báo 11/2023.

## Lời giải các bài toán kỳ thi Olympic Toán Trung Mỹ và Caribê 2023

**OC55.** Tìm tất cả các cách tô màu các số nguyên dương sao cho điều kiện sau thỏa mãn:
- Mỗi số có màu xanh hoặc đỏ;
- Tổng của hai số (không nhất thiết phân biệt) cùng màu bất kỳ có màu xanh.

*Lời giải.* Từ điều kiện bài toán ta suy ra tất cả các số chẵn có màu xanh. Hơn nữa nếu $$2k + 1$$ là số lẻ đầu tiên có màu xanh thì tất cả các số lẻ tiếp theo đều có màu xanh do là tổng của 2 số màu xanh:

$$2k + 3 = (2k + 1) + 2, \quad 2k + 5 = (2k + 1) + 4, \dots$$

Như vậy cách tô màu thỏa mãn đầu bài có một trong hai dạng như sau:
- Tất cả các số chẵn tô màu xanh, tất cả các số lẻ tô màu đỏ.
- Các số lẻ $$1, 3, \dots, 2k - 1$$ ($$k \ge 1$$) tô màu đỏ, tất cả các số còn lại tô màu xanh.

Có thể dễ dàng kiểm tra các cách tô này đều thỏa mãn điều kiện đầu bài.

**OC56.** Octavio viết một số nguyên dương $$n$$ lên bảng và sau đó anh bắt đầu một quá trình trong đó, ở mỗi bước, anh xóa số nguyên $$k$$ được viết trên bảng và thay thế nó bằng một trong các số sau:

$$3k - 1, \qquad 2k + 1, \qquad \frac{k}{2},$$

với điều kiện số mới viết là số nguyên.

Chứng minh rằng với mọi số nguyên dương $$n$$, Octavio có thể viết lên bảng số $$3^{2023}$$ sau hữu hạn bước.

*Lời giải.* Ta sẽ chứng minh bằng quy nạp theo $$n$$. Ta có các nhận xét sau:

- **Nhận xét 1:** Nếu $$k$$ lẻ, từ $$k$$ ta có thể nhận được $$3k$$. Thật vậy:
  $$k \to 3k - 1 \to \frac{3k - 1}{2} \to 2 \cdot \frac{3k - 1}{2} + 1 = 3k.$$
- **Nhận xét 2:** Từ số $$k$$ ta có thể nhận được $$3k + 1$$. Thật vậy:
  $$k \to 2k + 1 \to 3(2k + 1) - 1 = 6k + 2 \to \frac{6k + 2}{2} = 3k + 1.$$

Theo Nhận xét 1, xuất phát từ số 1 ta sẽ nhận được số $$3^{2023}$$, tức là khẳng định đúng với $$n = 1$$. Giả sử khẳng định đúng với mọi số $$k < n$$, ta chứng minh nó cũng đúng với $$n$$.

Nếu $$n$$ chẵn, ta viết được $$\dfrac{n}{2}$$ và áp dụng giả thiết quy nạp, ta có điều cần chứng minh. Với $$n$$ lẻ, ta viết được $$3n - 1$$ và $$3n + 1$$ (theo Nhận xét 2). Chú ý rằng trong hai số chẵn liên tiếp $$3n - 1$$ và $$3n + 1$$ phải có ít nhất một số chia hết cho 4, như vậy ta sẽ viết được một số nhỏ hơn $$n$$ là $$\dfrac{3n - 1}{4}$$ hoặc $$\dfrac{3n + 1}{4}$$. Từ đó áp dụng quy nạp ta có điều phải chứng minh.

**OC57.** Trong một cái ao có $$n$$ ($$n \ge 3$$) hòn đá xếp thành vòng tròn. Một công chúa muốn đánh số những hòn đá với các số $$1, 2, \dots, n$$ theo thứ tự nào đó rồi đặt một số con cóc lên những hòn đá. Sau khi đặt tất cả các con cóc vào vị trí, chúng bắt đầu nhảy theo quy tắc sau: khi một con cóc đến hòn đá có đánh số $$k$$, nó đợi $$k$$ phút rồi nhảy sang hòn đá liền kề theo chiều kim đồng hồ.

Hỏi số lượng cóc nhiều nhất là bao nhiêu để công chúa có thể đánh số các hòn đá và đặt các con cóc sao cho không bao giờ có hai con cóc ở trên cùng một hòn đá trong thời gian từ một phút trở lên?

*Lời giải.* Ta nói hai con cóc gặp nhau nếu chúng ở trên cùng một hòn đá trong thời gian từ một phút trở lên. Ký hiệu $$a_1, a_2, \dots, a_n$$ là số của các hòn đá lần lượt theo chiều kim đồng hồ. Chúng ta coi các chỉ số modulo $$n$$, tức là $$a_{n+i} \equiv a_i$$.

Trước tiên ta chứng minh nhận xét sau: Giả sử có các con cóc trên hòn đá số $$a_l$$ và $$a_k$$, khi đó chúng sẽ không bao giờ gặp nhau nếu và chỉ nếu $$a_l + a_{l+1} + \dots + a_{k-1} \ge a_m$$ với mọi $$1 \le m \le n$$.

*Chứng minh.* Giả sử hai con cóc không bao giờ gặp nhau. Nếu tồn tại $$m$$ để $$a_l + a_{l+1} + \dots + a_{k-1} < a_m$$ thì

$$a_l + a_{l+1} + \dots + a_{k-1} + a_k + a_{k+1} + \dots + a_{m-1} < a_k + a_{k+1} + \dots + a_{m-1} + a_m.$$

Như vậy hai con cóc sẽ gặp nhau tại hòn đá $$a_m$$ sau $$a_l + a_{l+1} + \dots + a_{m-1}$$ phút và dẫn đến mâu thuẫn.

Chiều ngược lại giả sử $$a_l + a_{l+1} + \dots + a_{k-1} \ge a_m$$ với mọi $$1 \le m \le n$$. Nếu hai con cóc gặp nhau tại hòn đá $$a_m$$ thì ta có $$a_l + \dots + a_{k-1} + a_k + \dots + a_{m-1} < a_k + \dots + a_{m-1} + a_m$$ và điều này dẫn đến mâu thuẫn.

Ta sẽ chứng minh số lượng cóc nhiều nhất có thể là $$\left\lceil \dfrac{n}{2} \right\rceil$$. Thật vậy, nếu công chúa đặt $$\left\lceil \dfrac{n}{2} \right\rceil + 1$$ con cóc. Với mỗi con cóc ở hòn đá $$a_i$$ ta xét hòn đá $$a_{i+1}$$. Phải có ít nhất 2 giá trị $$i$$ mà hòn đá $$a_{i+1}$$ cũng có cóc vì nếu trái lại thì có ít nhất $$\left\lceil \dfrac{n}{2} \right\rceil$$ hòn đá trống và điều này mâu thuẫn vì dẫn đến số cóc bé hơn $$\left\lceil \dfrac{n}{2} \right\rceil + 1$$. Ta suy ra phải có số $$a_i < n$$ mà trên cả hai hòn đá $$a_i$$ và $$a_{i+1}$$ đều có cóc. Như vậy, theo nhận xét trên thì hai con cóc trên đó sẽ gặp nhau tại hòn đá có số $$n$$, điều này mâu thuẫn với giả thiết.

Bây giờ giả sử có $$\left\lceil \dfrac{n}{2} \right\rceil$$ con cóc. Công chúa đánh số các hòn đá lần lượt theo chiều kim đồng hồ như sau:

$$n, 1, n - 1, 2, n - 2, \dots, k, n - k, \dots$$

Nếu công chúa đặt các con cóc vào hòn đá số $$n$$ và các hòn số $$k < \dfrac{n}{2}$$ thì điều kiện trong nhận xét thỏa mãn và các con cóc không bao giờ gặp nhau. Như vậy số lượng cóc nhiều nhất có thể xếp là $$\left\lceil \dfrac{n}{2} \right\rceil$$.

---

## Đề chọn lọc Olympic Toán học trẻ Hàn Quốc 2023

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc các bài toán chọn lọc trong kỳ thi Olympic toán học trẻ của Hàn Quốc năm 2023. Các bài toán này phù hợp với trình độ học sinh lớp 8–10.

**OC64.** Tìm tất cả các cặp số nguyên $$(x, y)$$ thỏa mãn

$$y^2 = x^3 + 2x^2 + 2x + 1.$$

**OC65.** Cho $$n$$ ($$n \ge 5$$) là một số nguyên dương. Có $$n$$ viên đá trắng và $$n$$ viên đá đen (tổng cộng $$2n$$ viên) xếp thành một hàng trong đó $$n$$ viên đầu tiên có màu trắng và $$n$$ viên tiếp theo có màu đen.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so03/figures/fig-12-oc65.svg" alt="Hình vẽ bài OC65">
</figure>

Ta có thể thực hiện thao tác sau: chọn một số nguyên dương bất kỳ $$k$$ ($$k \le 2n - 5$$) và đổi chỗ viên đá ở vị trí thứ $$k$$ với viên đá ở vị trí thứ $$(k + 5)$$.

Tìm tất cả các số nguyên dương $$n$$ sao cho chúng ta có thể làm cho $$n$$ viên đá đầu tiên có màu đen và $$n$$ viên đá tiếp theo có màu trắng sau một số hữu hạn lần thao tác.

**OC66.** Có 2023 tay vợt tham gia một giải đấu quần vợt theo thể thức vòng tròn, hai tay vợt bất kỳ đấu với nhau đúng một trận. Biết rằng không có trận hòa và không có tay vợt nào thắng tất cả các tay vợt khác. Ta gọi tay vợt $$A$$ là “có kỹ năng” nếu với mỗi tay vợt $$B$$ thắng $$A$$, có một tay vợt $$C$$ thắng $$B$$ và thua $$A$$.

Biết rằng có đúng $$N$$ ($$N \ge 0$$) tay vợt “có kỹ năng”. Tìm giá trị nhỏ nhất của $$N$$.
