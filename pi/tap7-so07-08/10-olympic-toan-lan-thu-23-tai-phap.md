---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "10-olympic-toan-lan-thu-23-tai-phap"
section: "Các kỳ thi Toán"
title: "Về kỳ thi Olympic Toán lần thứ 23 tại Pháp"
author: "Bùi Văn Biên"
pages: "38–44"
lang: vi
permalink: /pi/tap7-so07-08/10-olympic-toan-lan-thu-23-tai-phap/
---

## Vài nét về kỳ thi

Kỳ thi **Olympic Toán quốc gia Pháp (Olympiades Nationales de Mathématiques)** được tổ chức lần đầu tiên vào năm 2000 bởi Bộ Giáo dục Pháp và hiệp hội Animath, dành cho học sinh lớp 11 theo học chương trình Toán của Pháp trong và ngoài nước. Kỳ thi lần thứ 23 diễn ra vào thứ Tư ngày 15/03/2023 gồm hai bài thi độc lập (mỗi bài 120 phút):
- **Bài thi cấp quốc gia** (thi cá nhân): gồm 3 bài tập; thí sinh làm Bài 1 (chung) và chọn Bài 2 (hệ chuyên) hoặc Bài 3 (hệ không chuyên).
- **Bài thi cấp tỉnh/học khu** (có thể thi cá nhân hoặc theo nhóm 2–3 học sinh, khuyến khích nhóm gồm cả nam và nữ).

Lễ trao giải cấp quốc gia năm 2023 được tổ chức vào ngày 07/06/2023 tại Viện nghiên cứu Thế giới Ả Rập (Paris).

![Minh họa Khối số học và Số xoắn ốc trong đề thi Olympic Pháp 2023](/public/pi/tap7-so07-08/figures/olympic-phap-23-khoi-xoan-oc.svg)

---

## Phần 1: Đề thi Olympic Toán cấp quốc gia năm 2023

### Bài 1 (Chung cho tất cả thí sinh) — *Mạnh hơn nữa!*
Một người chơi tráo bộ bài gồm $$n$$ quân bài đánh số từ $$1$$ tới $$n$$ ($$n \ge 3$$) và ghi lại thứ tự các quân bài nhận được, gọi là một *liste* có chiều dài $$n$$. Ví dụ với $$n = 8$$, một liste có thể là $$L = [2, 5, 7, 6, 1, 8, 4, 3]$$.

Người chơi ghi được $$1$$ điểm mỗi khi số của một quân bài lớn hơn số của quân bài đứng liền kề ngay trước nó. Tổng số điểm ghi được gọi là *score* của liste (ở ví dụ trên, score bằng $$3$$ tại các vị trí $$2 < 5, \; 5 < 7, \; 1 < 8$$).

1. *Ví dụ mở đầu:*
   a) Cho một ví dụ khác về liste có chiều dài $$8$$ và score bằng $$3$$.
   b) Liệt kê tất cả các liste có chiều dài $$n = 3$$ cùng score tương ứng.
2. Viết một hàm bằng ngôn ngữ Python nhận hai tham số là liste $$L$$ và chiều dài $$n$$, trả về score của $$L$$.
3. Chứng minh rằng score luôn là số tự nhiên thỏa mãn $$0 \le \text{score} \le n - 1$$. Tìm một liste có score bằng $$0$$ và một liste có score bằng $$n - 1$$.
4. Cho $$k$$ là số tự nhiên thỏa mãn $$1 \le k \le n - 2$$:
   a) Chứng minh tồn tại một liste có chiều dài $$n$$ và score bằng $$k$$.
   b) Có thể tìm được hai liste khác nhau cùng có chiều dài $$n$$ và score bằng $$k$$ không?
5. Ký hiệu $$L_n(s)$$ là số lượng các liste có chiều dài $$n$$ và score bằng $$s$$. Xác định $$L_n(0)$$ và $$L_n(n - 1)$$.
6. *Công thức hồi quy (Số Euler):*
   a) Tính $$L_3(0), L_3(1), L_3(2)$$. Nêu cách chèn quân bài $$4$$ vào $$[3, 1, 2]$$ để được liste mới có score bằng $$1$$.
   b) Nêu cách chèn quân bài $$4$$ vào $$[3, 2, 1]$$ để được liste mới có score bằng $$0$$.
   c) Kiểm tra đẳng thức $$L_4(1) = 2 L_3(1) + 3 L_3(0)$$.
   d) Chứng minh rằng với mọi $$n \ge 3$$:
      $$L_{n+1}(1) = 2 L_n(1) + 3 L_n(0).$$
   e) Tổng quát hóa hệ thức truy hồi cho $$L_{n+1}(k)$$ theo $$L_n(k)$$ và $$L_n(k-1)$$, sau đó lập bảng giá trị $$L_n(k)$$ với $$n \in \{3, 4, 5\}$$ và $$k \in \{0, 1, 2, 3, 4\}$$.

### Bài 2 (Dành cho hệ chuyên) — *Phương trình Markov suy rộng*
Cho số tự nhiên $$a \ge 4$$. Xét phương trình ẩn nguyên $$(x_1, x_2, x_3) \in \mathbb{Z}^3$$:

$$(E): \quad x_1^2 + x_2^2 + x_3^2 = a x_1 x_2 x_3.$$

Mục đích của bài toán là chứng minh nghiệm nguyên duy nhất của $$(E)$$ là $$(0, 0, 0)$$ (phương pháp lùi vô hạn của Fermat / bước nhảy Viète).

- **Phần 1:** Xét tam thức bậc hai $$P(x) = x^2 + bx + c$$ có hai nghiệm phân biệt $$r_1, r_2$$. Biểu diễn $$b, c$$ theo $$r_1, r_2$$. Nếu $$b < 0$$ và $$c > 0$$ thì có nhận xét gì về dấu của $$r_1, r_2$$?
- **Phần 2:**
  1. Chứng minh nếu $$(x_1, x_2, x_3)$$ là nghiệm của $$(E)$$ thì $$(\lvert x_1 \rvert, \lvert x_2 \rvert, \lvert x_3 \rvert)$$ cũng là nghiệm của $$(E)$$. Suy ra nếu có nghiệm nguyên khác $$(0, 0, 0)$$ thì có nghiệm tự nhiên khác $$(0, 0, 0)$$.
  2. Nhận xét tính đối xứng của $$(E)$$ để suy ra có thể giả sử $$x_1 \le x_2 \le x_3$$.
- **Phần 3:** Giả sử tồn tại bộ ba số tự nhiên khác $$(0, 0, 0)$$ thỏa mãn $$(E)$$ với $$x_1 \le x_2 \le x_3$$.
  1. Chứng minh $$x_1 > 0$$.
  2. Xét $$Q(x) = x^2 - a x_1 x_2 x + x_1^2 + x_2^2$$.
     - Chứng minh $$(x_1, x_2, y)$$ là nghiệm của $$(E)$$ khi và chỉ khi $$Q(y) = 0$$.
     - Kiểm tra $$Q(x_2) = (2 - a x_1) x_2^2 + x_1^2 < 0$$ và $$Q(0) > 0$$.
     - Suy ra $$Q$$ có hai nghiệm phân biệt $$x_3$$ và $$y$$ thỏa mãn $$0 < y < x_2 \le x_3$$, đồng thời $$(x_1, x_2, y)$$ là bộ ba số tự nhiên khác $$(0, 0, 0)$$ thỏa mãn $$(E)$$ có tổng nhỏ hơn hẳn.
  3. Lặp lại quá trình lùi vô hạn để suy ra mâu thuẫn và kết luận nghiệm nguyên duy nhất của $$(E)$$ là $$(0, 0, 0)$$.
  4. *Mở rộng:* Chứng minh với mọi $$n \ge 2$$ và $$a > n$$, phương trình $$x_1^2 + x_2^2 + \dots + x_n^2 = a x_1 x_2 \cdots x_n$$ không có nghiệm nguyên nào khác $$(0, 0, \dots, 0)$$.

### Bài 3 (Dành cho hệ không chuyên) — *Mã dò và Mã hiệu chỉnh (Mã Hamming)*
Một tin nhắn là số tự nhiên $$M$$ từ $$0$$ đến $$15$$ được mã hóa thành bộ bốn nhị phân $$(x_1, x_2, x_3, x_4) \in \{0, 1\}^4$$ qua công thức:

$$M = x_1 + 2 x_2 + 4 x_3 + 8 x_4.$$

1. Chứng minh $$a + b$$ chẵn khi và chỉ khi $$a$$ và $$b$$ cùng tính chẵn lẻ.
2. Tìm tin nhắn $$M$$ ứng với $$(1, 0, 0, 1)$$; tìm mã hóa của $$M = 10$$; chứng minh mỗi số từ $$0$$ đến $$15$$ có duy nhất một mã hóa.
3. **Nguyên tắc bit chẵn lẻ:** Mở rộng $$(x_1, x_2, x_3, x_4)$$ thành bộ năm $$(x_1, x_2, x_3, x_4, y)$$ với $$y \equiv x_1 + x_2 + x_3 + x_4 \pmod{2}$$. Xác định $$y$$ cho $$M = 9$$; kiểm tra lỗi trên bộ nhận được $$(1, 1, 0, 1, 0)$$; phân tích khả năng phát hiện và định vị khi có $$1$$ hoặc $$2$$ bit bị sai.
4. **Nguyên tắc bit điều khiển:** Mở rộng thành bộ bảy $$(x_1, x_2, x_3, x_4, y_1, y_2, y_3)$$ với:
   $$y_1 \equiv x_1 + x_2 + x_3, \quad y_2 \equiv x_2 + x_3 + x_4, \quad y_3 \equiv x_1 + x_3 + x_4 \pmod{2}.$$
   - Tìm $$y_1, y_2, y_3$$ cho $$M = 9$$.
   - Giải thích vì sao bộ bảy $$(1, 1, 0, 1, 0, 0, 1)$$ bị lỗi.
   - Chứng minh nếu các bit điều khiển đúng và có đúng $$1$$ bit thông tin bị sai thì ta luôn **phát hiện, định vị chính xác và sửa được lỗi**; xét trường hợp có đúng $$2$$ bit thông tin bị sai.

---

## Phần 2: Đề thi Olympic Toán cấp tỉnh — Học khu Nice năm 2023

### Bài 1. Những Khối số học
Với $$n \ge 2$$, một **Khối kích thước $$n$$** là bảng vuông $$n \times n$$ tô đen một số ô sao cho: *nếu một ô màu đen thì ô nằm ngay dưới nó cũng có màu đen*.

Ta gán cho mỗi ô màu trắng số $$1$$, và mỗi ô màu đen ở cột thứ $$k$$ số nguyên tố thứ $$k$$ (cột 1 gán $$2$$, cột 2 gán $$3$$, cột 3 gán $$5$$, cột 4 gán $$7$$,...). Tích các số trong toàn bộ $$n^2$$ ô của Khối cho ta một số tự nhiên duy nhất $$i$$, và ta ký hiệu Khối đó là $$B_{i, n}$$ (ví dụ ở Hình 2: $$n = 3, \; i = 1^5 \times 2 \times 3^3 = 54$$ nên là $$B_{54, 3}$$).

1. Vẽ tất cả các Khối kích thước $$2$$.
2. Có bao nhiêu Khối kích thước $$6$$? *(Mỗi cột có $$7$$ mức cao, nên có $$7^6$$ Khối.)*
3. Vẽ Khối $$B_{90, 3}$$.
4. Có tồn tại Khối kích thước $$3$$ ứng với số $$2500$$ không?
5. Xác định số tự nhiên lớn nhất liên kết với Khối kích thước $$3$$ ($$2^3 \cdot 3^3 \cdot 5^3 = 27000$$).
6. Định nghĩa *Khối $$B_{i,n}$$ nằm khít trên Khối $$B_{j,n}$$* nếu mọi ô đen của $$B_{i,n}$$ đều là ô đen của $$B_{j,n}$$.
   - Vẽ tất cả các Khối nằm khít trên Khối Hình 5 và tìm các số $$i$$ tương ứng.
7. Chứng minh: $$B_{i,n}$$ nằm khít trên $$B_{j,n}$$ khi và chỉ khi $$i \mid j$$. Từ đó tính số ước dương của số ứng với Khối kích thước $$6$$ đã cho, và tìm các số $$i$$ ứng với Khối kích thước $$3$$ có đúng $$18$$ ước dương (hoặc đúng $$5$$ ước dương).
8. Một Khối gọi là **Khối phản chiếu** nếu nó có ít nhất một trục đối xứng. Xét tính đúng sai của 5 mệnh đề về số trục đối xứng, Khối $$B_{270, 3}$$, số lượng Khối phản chiếu kích thước $$3$$, và sự tồn tại Khối phản chiếu có đúng $$36$$ ước (hoặc đúng $$k$$ ước).

### Bài 2. Số xoắn ốc
Viết các số nguyên dương $$1, 2, 3, \dots$$ theo hình xoắn ốc quanh số $$1$$ tạo thành các vành đồng tâm: Vành 1 gồm $$2 \dots 9$$ ($$8$$ số), Vành 2 gồm $$10 \dots 25$$ ($$16$$ số), Vành 3 gồm $$26 \dots 49$$,...

- **Phần A (Từ vành này qua vành khác):** Tính số lượng số tự nhiên thuộc Vành 2, Vành 3, Vành 6 và tổng quát Vành $$n$$ ($$8n$$ số).
- **Phần B (Đa thức sinh bởi đường chéo):** Xét dãy tăng $$(u_n)_{n \in \mathbb{N}}$$ gồm các số nằm thẳng hàng trên một đường chéo đi qua các vành liên tiếp.
  1. *Đường chéo 1:* $$u_n = 4n^2 + 12n + 7$$. Trong $$5$$ số hạng đầu tiên có bao nhiêu số nguyên tố?
  2. *Đường chéo 2:* $$u_0 = 1, u_1 = 9, u_2 = 25, u_3 = 49, u_4 = 81, \dots$$ Tìm công thức tổng quát $$u_n = (2n+1)^2$$.
  3. *Đường chéo 3:* $$u_0 = 4, u_1 = 16, u_2 = 36, u_3 = 64, \dots$$ Tìm $$a, b, c$$ để $$u_n = an^2 + bn + c$$ ($$4n^2 + 8n + 4$$).
  4. *Tổng quát hóa:* Đặt $$v_n = u_n - u_{n-1}$$ với $$v_{n+1} = v_n + 8$$. Chứng minh $$u_n - u_0 = 4n(n-1) + n v_1$$, suy ra $$u_n = 4n^2 + dn + e$$. Áp dụng cho đường chéo bắt đầu bằng $$u_0 = 5, u_1 = 19$$ và tìm giá trị lớn nhất của $$n$$ để $$u_n$$ là số nguyên tố.
- **Phần C (Một vành cho một năm):**
  1. Số $$2023$$ nằm trên vành thứ bao nhiêu? *(Vì $$43^2 = 1849 < 2023 \le 2025 = 45^2$$ và $$45 = 2 \cdot 22 + 1$$ nên $$2023$$ nằm trên **Vành 22**.)*
  2. Xác định số nhỏ nhất ($$1850$$) và số lớn nhất ($$2025$$) của vành đó.
