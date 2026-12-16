---
layout: pi_article
issue_slug: "tap8-so05"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P727 & P771–P780)"
author: "Ban biên tập"
pages: "23–36"
lang: vi
permalink: /pi/tap8-so05/giai-bai-ky-truoc-p727-p771-p780/
---

### P727. *(Mức $$A$$)*
Cho số nguyên $$k \ge 3$$. Xét các số thực không âm $$x, y, z$$ thỏa mãn $$x + y + z \le 1$$. Tìm giá trị lớn nhất của biểu thức

$$P = x^k(y^{k-1} + z^{k-1}) + y^k(z^{k-1} + x^{k-1}) + z^k(x^{k-1} + y^{k-1}).$$

**Tóm tắt lời giải.** Không mất tổng quát, giả sử $$x \ge y \ge z \ge 0$$. Sử dụng bổ đề: với hai số thực không âm $$a \ge b \ge 0$$ và số nguyên $$n \ge 2$$, ta có

$$a^n + b^n \le \left(a + \frac{b}{2}\right)^n.$$

Từ đó đánh giá đưa về trường hợp $$z = 0$$ và hai biến $$x, y \ge 0$$ với $$x + y \le 1$$:

$$P \le x^k y^{k-1} + y^k x^{k-1} = (xy)^{k-1}(x + y) \le \left(\frac{(x+y)^2}{4}\right)^{k-1}(x+y) \le \frac{1}{2^{2k-2}} \cdot \frac{1}{2} \cdot 2 = \frac{1}{2^{2k-2}}.$$

Kiểm tra chính xác với $$x = y = \frac{1}{2}, z = 0$$, ta được

$$P = 2 \cdot \left(\frac{1}{2}\right)^k \left(\frac{1}{2}\right)^{k-1} = \frac{1}{2^{2k-2}}.$$

*(Lưu ý: với $$x = y = \frac{1}{2}, z = 0$$, giá trị lớn nhất của $$P$$ là $$\frac{1}{2^{2k-2}}$$).*

---

### P771. *(Mức $$B$$)*
Cho các số thực dương thỏa mãn điều kiện bài toán. Chứng minh biểu thức đã cho lớn hơn $$63$$.

**Tóm tắt lời giải.** Áp dụng bất đẳng thức AM–GM và phân tích các đại lượng đối xứng theo biến chuẩn hóa, ta chỉ ra giá trị biểu thức không nhỏ hơn $$155 > 63$$.

### P772. *(Mức $$B$$)*
Tìm các giá trị của tham số thực $$b$$ thỏa mãn điều kiện bài toán về nghiệm/biểu thức căn thức.

**Đáp số:** $$b \in \{\sqrt{2}, \sqrt{3}, \sqrt{5}\}$$.

### P773. *(Mức $$B$$)*
Giải phương trình đại số quy về phương trình bậc ba $$2x^3 - 6x + 5 = 0$$.

**Tóm tắt lời giải.** Đặt $$x = t + \frac{1}{t}$$ (hoặc sử dụng công thức Cardano), phương trình $$2x^3 - 6x + 5 = 0$$ tương đương với

$$t^3 + \frac{1}{t^3} = -\frac{5}{2} \iff 2t^6 + 5t^3 + 2 = 0 \iff (2t^3 + 1)(t^3 + 2) = 0.$$

Suy ra $$t^3 = -\frac{1}{2}$$ hoặc $$t^3 = -2$$, dẫn tới nghiệm thực duy nhất

$$x = -\sqrt[3]{2} - \frac{1}{\sqrt[3]{2}}.$$

### P774. *(Mức $$B$$)*
Chứng minh bất đẳng thức đối xứng ba biến không âm.

**Tóm tắt lời giải.** Biến đổi tương đương và áp dụng bất đẳng thức Schur bậc ba:

$$a^3 + b^3 + c^3 + 3abc \ge ab(a+b) + bc(b+c) + ca(c+a),$$

kết hợp đánh giá các đại lượng đối xứng cơ bản $$p = a+b+c$$, $$q = ab+bc+ca$$, $$r = abc$$ để hoàn tất chứng minh.

### P775. *(Mức $$B$$)*
Cho tam giác $$ABC$$ với các điểm $$D, E, K$$ dựng theo giả thiết thỏa mãn $$KD = KE$$. Chứng minh tam giác $$ABC$$ là tam giác cân hoặc tam giác vuông.

**Tóm tắt lời giải.** Phân tích đẳng thức độ dài $$KD = KE$$ qua góc nội tiếp và các tam giác đồng dạng (hoặc hệ thức lượng trong tam giác), ta thu được phương trình nhân tử dẫn tới hai khả năng: hoặc hai cạnh của tam giác bằng nhau (tam giác cân), hoặc một góc của tam giác bằng $$90^\circ$$ (tam giác vuông).

### P776. *(Mức $$B$$)*
Trò chơi trên bảng kích thước $$2 \times 6$$ giữa hai bạn.

**Tóm tắt lời giải.** Xây dựng chiến thuật đối xứng kết hợp ghép cặp các ô trên bảng $$2 \times 6$$ để chứng minh người chơi **Hưng** luôn có chiến thuật giành chiến thắng.

### P777. *(Mức $$A$$)*
Tìm tất cả các hàm số $$f$$ thỏa mãn phương trình hàm đã cho.

**Đáp số:** $$f(x) = \sqrt{4x + c}$$ (với $$c$$ là hằng số thích hợp theo miền xác định).

### P778. *(Mức $$A$$)*
Bài toán tọa độ nguyên / hình học tổ hợp trên lưới điểm nguyên.

**Tóm tắt lời giải.** Chỉ ra cấu hình nghiệm tiêu biểu với các đỉnh $$(0, 0)$$, $$(19p, 0)$$, $$(39p, 26p)$$ (với $$p$$ là tham số nguyên dương phù hợp) và chứng minh tính tối ưu.

### P779. *(Mức $$A$$)*
Chứng minh hai đường thẳng $$PQ$$ và $$RS$$ song song hoặc trùng nhau.

**Tóm tắt lời giải.** *(Hạ Vũ Anh bình luận)* Sử dụng tính chất đường thẳng Gauss của tứ giác toàn phần và phép chiếu xuyên tâm bảo toàn tỉ số kép. Gọi $$O$$ là giao điểm của $$FP$$ và $$GM$$, ta có

$$P(F, E; G, Q) = P(F, M; G, I) = (O, M; G, I) = F(P, M; E, I) = -1.$$

Do đó $$(PF, PE, PG, PQ)$$ là một chùm điều hòa. Vì $$G$$ là trung điểm của $$EF$$ nên $$PQ \parallel EF$$. Tương tự ta cũng có $$RS \parallel EF$$, suy ra $$PQ$$ và $$RS$$ hoặc song song, hoặc trùng nhau.

*Ghi nhận:* Bạn Vương Khám Toàn (lớp 11A1 Toán, THPT chuyên KHTN – ĐHQG Hà Nội) có lời giải đúng bằng phương pháp tọa độ tỉ cự.

### P780. *(Mức $$A$$)*
Ký hiệu $$D$$ là tập hợp tất cả các ước nguyên dương của $$6^{2023}$$. Tìm số nguyên dương $$k$$ nhỏ nhất có tính chất: trong $$k$$ số khác nhau bất kỳ thuộc $$D$$, luôn tồn tại ba số có tích là lập phương của một số nguyên.

**Lời giải.** *(Lưu Thị Thanh Hà bình luận)*
Vì $$6^{2023} = 2^{2023} \cdot 3^{2023}$$ nên mỗi $$d \in D$$ đều có dạng $$d = 2^a 3^b$$. Gọi $$r = a \bmod 3$$ và $$s = b \bmod 3$$ (với $$r, s \in \{0; 1; 2\}$$), ta gọi $$(r, s)$$ là *cặp sinh* của $$d$$. Ba số thuộc $$D$$ có tích là lập phương của một số nguyên khi và chỉ khi ba cặp sinh $$(x_1, y_1), (x_2, y_2), (x_3, y_3)$$ của chúng tạo thành một *nhóm đẹp*, tức là

$$x_1 + x_2 + x_3 \equiv y_1 + y_2 + y_3 \equiv 0 \pmod 3.$$

- **Chứng minh $$k \le 9$$:** Xét $$9$$ số phân biệt thuộc $$D$$ với $$9$$ cặp sinh tương ứng. Nếu có $$3$$ cặp giống nhau thì chúng tạo thành một nhóm đẹp. Ngược lại, mỗi cặp xuất hiện tối đa $$2$$ lần nên theo nguyên lý Dirichlet tồn tại ít nhất $$5$$ cặp sinh đôi một khác nhau $$(r_1, s_1), \dots, (r_5, s_5)$$.
  - *Trường hợp 1:* Có $$3$$ số trong $$r_1, \dots, r_5$$ bằng nhau, giả sử $$r_1 = r_2 = r_3$$. Vì các cặp đôi một khác nhau nên $$s_1, s_2, s_3$$ đôi một khác nhau, suy ra $$\{s_1, s_2, s_3\} = \{0; 1; 2\}$$, do đó ba cặp này lập thành nhóm đẹp.
  - *Trường hợp 2:* Không có $$3$$ số nào trong $$r_1, \dots, r_5$$ bằng nhau. Khi đó có đúng hai cặp giá trị trùng nhau và một giá trị xuất hiện một lần: giả sử $$r_1 = r_4$$, $$r_2 = r_5$$ và $$\{r_1, r_2, r_3\} = \{0; 1; 2\}$$. Khi đó $$s_1 \ne s_4$$ và $$s_2 \ne s_5$$. Xét hai khả năng con (trong bốn số $$s_1, s_2, s_4, s_5$$ có đúng hai số bằng $$s_3$$ hoặc có tối đa một số bằng $$s_3$$), trong cả hai trường hợp ta đều chọn được một bộ ba có hoành độ lập thành $$\{0; 1; 2\}$$ và tung độ hoặc bằng nhau cả ba, hoặc lập thành $$\{0; 1; 2\}$$, tức luôn tạo thành nhóm đẹp.
- **Chứng minh $$k > 8$$:** Xét $$8$$ số thuộc $$D$$ là

$$1,\; 2,\; 3,\; 6,\; 2^3,\; 3^3,\; 6^3,\; 6^4$$

*(có các cặp sinh tương ứng gồm bốn cặp $$(0,0), (1,0), (0,1), (1,1)$$, mỗi cặp xuất hiện đúng $$2$$ lần)*. Dễ kiểm tra không có ba số nào trong $$8$$ số này có tích là lập phương của một số nguyên.

Vậy số nguyên dương nhỏ nhất cần tìm là $$k = 9$$.

## Danh sách học sinh có lời giải đúng

- **Khối THCS:** Nguyễn Hoàng Nhật Đình (9C, THCS Nguyễn Thái Bình, Cà Mau: P771, P773, P774, P780); Bùi Hoàng Nam (9A10, THCS Ngô Quyền, Hải Phòng: P774).
- **Khối THPT:** Phan Tiến Đạt, Vũ Hải, Đỗ Dự Quang, Trần Thị Phương Thảo (THPT chuyên Nguyễn Quang Diêu, Đồng Tháp); Phạm Đức Cảnh (THPT chuyên Lê Hồng Phong, Nam Định); Nguyễn Phúc Hưng, Vũ Thị Ngân (THPT chuyên Hùng Vương, Phú Thọ); học sinh THPT chuyên Lương Văn Chánh (Phú Yên); Nguyễn Anh Minh (THPT chuyên Quốc học Huế); Trương Quang Đăng (THPT chuyên Vĩnh Phúc); Vương Khám Toàn (11A1 Toán, THPT chuyên KHTN – ĐHQG Hà Nội: P771–P775, P777, P778, P779).
