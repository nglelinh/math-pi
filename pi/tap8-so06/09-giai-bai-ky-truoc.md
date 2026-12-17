---
layout: pi_article
issue_slug: "tap8-so06"
section: "Thách thức Toán học"
title: "Thách thức Toán học — Giải bài kỳ trước (P781–P789)"
pages: "27–36"
lang: vi
permalink: /pi/tap8-so06/giai-bai-ky-truoc/
---

## P781. *(Mức B)*

Chuẩn bị quà tặng cho nhân viên dịp Tết Giáp Thìn, hai doanh nghiệp $$A$$ và $$B$$ đến một cơ sở sản xuất rượu vang để mua hàng. Cơ sở này có 6 thùng rượu vang: Thùng 1 chứa $$310$$ lít, thùng 2 chứa $$200$$ lít, thùng 3 chứa $$190$$ lít, thùng 4 chứa $$180$$ lít, thùng 5 chứa $$160$$ lít, thùng 6 chứa $$150$$ lít. Doanh nghiệp $$A$$ mua 2 thùng, doanh nghiệp $$B$$ mua 3 thùng, và số lượng mua của doanh nghiệp $$B$$ gấp đôi số lượng mua của doanh nghiệp $$A$$. Theo bạn, cơ sở sản xuất rượu vang còn thùng nào chưa bán? Mỗi doanh nghiệp đã mua bao nhiêu lít rượu vang?

**Lời giải** *(dựa theo đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Vì lượng rượu doanh nghiệp $$B$$ đã mua gấp đôi lượng rượu doanh nghiệp $$A$$ đã mua (tính theo đơn vị lít), nên tổng lượng rượu chứa trong 5 thùng mà hai doanh nghiệp đã mua là một số chia hết cho $$3$$. $$\tag{1}$$

Nhận thấy $$180$$ và $$150$$ chia hết cho $$3$$; $$310, 190$$ và $$160$$ chia $$3$$ dư $$1$$; $$200$$ chia $$3$$ dư $$2$$. $$\tag{2}$$

Do đó, tổng lượng rượu chứa trong cả 6 thùng của cơ sở sản xuất là một số chia $$3$$ dư $$2$$. $$\tag{3}$$

Từ $$(1)$$ và $$(3)$$ suy ra thùng còn lại chưa được bán có lượng rượu chia $$3$$ dư $$2$$. Từ đây và $$(2)$$, thùng chưa được bán là **Thùng 2** (chứa $$200$$ lít). Vậy tổng lượng rượu mà hai doanh nghiệp đã mua là:

$$310 + 190 + 180 + 160 + 150 = 990\text{ (lít)}.$$

Suy ra doanh nghiệp $$A$$ đã mua $$990 : 3 = 330$$ lít và doanh nghiệp $$B$$ đã mua $$330 \times 2 = 660$$ lít.

*Đáp số:* Thùng chưa bán: Thùng 2; Doanh nghiệp $$A$$: $$330$$ lít; Doanh nghiệp $$B$$: $$660$$ lít.

**Bình luận và Nhận xét:** Hai thùng doanh nghiệp $$A$$ mua là thùng 4 và thùng 6; ba thùng doanh nghiệp $$B$$ mua là thùng 1, thùng 3 và thùng 5. Tất cả các lời giải Tạp chí nhận được từ bạn đọc đều đúng.

*Nguyễn Khắc Minh*

---

## P782. *(Mức B)*

Cho tam giác $$ABC$$ cân tại $$B$$, có $$\angle ABC = 40^\circ$$. Gọi $$M$$ là điểm nằm trong tam giác sao cho $$BM = AC$$ và $$\angle ABM = 10^\circ$$. Tìm số đo của góc $$AMC$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig10-p782-tri.svg" alt="Hình minh họa lời giải bài toán P782" loading="lazy"/>
  <figcaption>Hình minh họa lời giải bài toán P782.</figcaption>
</figure>

**Lời giải** *(của người chấm bài).*

Từ giả thiết về tam giác $$ABC$$, ta có:

$$\angle BAC = \angle BCA = \frac{1}{2}(180^\circ - 40^\circ) = 70^\circ. \tag{1}$$

Do $$60^\circ < 70^\circ$$, ta có thể lấy điểm $$J$$ nằm trong tam giác $$ABC$$ sao cho $$AJC$$ là tam giác đều. Khi đó, do $$JA = JC$$ và $$BA = BC$$ nên $$BJ$$ là đường trung trực của $$AC$$, suy ra $$BJ$$ là phân giác trong của $$\angle ABC$$. Vì thế:

$$\angle ABJ = \frac{1}{2} \cdot 40^\circ = 20^\circ, \tag{2}$$

$$\angle MBJ = 20^\circ - 10^\circ = 10^\circ. \tag{3}$$

Do $$AJC$$ là tam giác đều, từ $$(1)$$ suy ra $$\angle BAJ = \angle BAC - \angle JAC = 70^\circ - 60^\circ = 10^\circ = \angle ABM$$ $$(4)$$, và từ giả thiết $$BM = AC$$ suy ra $$BM = AJ$$ $$(5)$$.

Gọi $$J'$$ là điểm đối xứng của $$M$$ qua đường trung trực $$d$$ của $$AB$$. Khi đó tứ giác $$ABJ'M$$ là hình thang cân với hai đáy $$AB$$ và $$MJ'$$ $$(6)$$, suy ra $$\angle BAJ' = \angle ABM = \angle BAJ$$ và $$AJ' = BM = AJ$$. Do $$M$$ và $$J$$ nằm cùng phía đối với $$AB$$ nên $$J' \equiv J$$; vậy $$ABJM$$ là hình thang cân có hai đáy $$AB$$ và $$MJ$$. Suy ra:

$$\angle BAM = \angle ABJ = 20^\circ, \tag{9}$$

$$\angle MAJ = \angle MBJ = \angle BAJ = \angle MJA = 10^\circ. \tag{10}$$

Từ $$(10)$$ suy ra $$\triangle AMJ$$ cân tại $$M$$, do đó $$MA = MJ$$. Mà $$CA = CJ$$ nên $$CM$$ là trung trực của $$AJ$$, tức $$CM$$ là phân giác trong của $$\angle ACJ$$, suy ra $$\angle MCA = \frac{1}{2} \cdot 60^\circ = 30^\circ$$.

Từ $$(1)$$ và $$(9)$$ suy ra $$\angle MAC = 70^\circ - 20^\circ = 50^\circ$$. Vì vậy:

$$\angle AMC = 180^\circ - (\angle MAC + \angle MCA) = 180^\circ - (50^\circ + 30^\circ) = 100^\circ.$$

*Hạ Vũ Anh*

---

## P783. *(Mức B)*

Cho các số hữu tỷ $$a, b, c$$ thỏa mãn $$(a + bc)(b + ac)(a + b) \ne 0$$ và

$$\frac{1}{a + bc} + \frac{1}{b + ac} = \frac{2}{a + b}.$$

Chứng minh rằng $$c^2 - 1$$ là bình phương của một số hữu tỷ.

**Lời giải** *(dựa theo ý giải của đa số lời giải Tạp chí đã nhận được từ bạn đọc).*

Ta có:

$$\begin{aligned} \frac{1}{a + bc} + \frac{1}{b + ac} = \frac{2}{a + b} &\Leftrightarrow \frac{(a + b)(c + 1)}{(a + bc)(b + ac)} = \frac{2}{a + b} \\ &\Leftrightarrow (c + 1)(a + b)^2 = 2(a + bc)(b + ac) \\ &\Leftrightarrow 2abc + a^2 + b^2 = ca^2 + cb^2 + 2abc^2 \\ &\Leftrightarrow (c - 1)(a^2 + b^2 + 2abc) = 0 \\ &\Leftrightarrow c = 1 \quad \text{hoặc} \quad a^2 + b^2 = -2abc. \end{aligned}$$

- Nếu $$c = 1$$ thì $$c^2 - 1 = 0 = 0^2$$, là bình phương của một số hữu tỷ.
- Xét $$a^2 + b^2 = -2abc$$ $$(1)$$. Nếu $$ab = 0$$ thì từ $$(1)$$ có $$a^2 + b^2 = 0 \Rightarrow a = b = 0$$, trái giả thiết $$a + b \ne 0$$. Vì vậy $$ab \ne 0$$, suy ra $$c = -\frac{a^2 + b^2}{2ab}$$ và

$$c^2 - 1 = \left(\frac{a^2 + b^2}{2ab}\right)^2 - 1 = \left(\frac{a^2 - b^2}{2ab}\right)^2. \tag{2}$$

Vì $$a, b$$ hữu tỷ nên $$\frac{a^2 - b^2}{2ab}$$ hữu tỷ, do đó $$c^2 - 1$$ là bình phương của một số hữu tỷ.

*Lưu Thị Thanh Hà*

---

## P784. *(Mức B)*

Tồn tại hay không $$2024$$ số nguyên tố lẻ đôi một phân biệt, sao cho tổng của $$11$$ số bất kỳ trong $$2024$$ số đó là hợp số?

**Lời giải** *(dựa theo lời giải của bạn Trần Khánh Hưng, lớp 10T1, trường THPT chuyên Hùng Vương, tỉnh Bình Dương).*

Do có vô số số nguyên tố (theo định lý Euclid), và do $$2$$ là số nguyên tố chẵn duy nhất, nên có vô số số nguyên tố lẻ. $$\tag{*}$$

Do chỉ có $$11$$ số dư có thể trong phép chia một số nguyên cho $$11$$ (là $$0, 1, \dots, 10$$), nên theo nguyên lý Dirichlet (dạng vô hạn) từ $$(*)$$ phải tồn tại $$r \in \{0; 1; \dots; 10\}$$ sao cho có vô số số nguyên tố lẻ đôi một phân biệt đều chia $$11$$ dư $$r$$.

Hiển nhiên, tổng của $$11$$ số bất kỳ trong số các số nguyên tố như vậy là một số lớn hơn $$11$$ và chia hết cho $$11$$, nên là một hợp số. Vậy câu trả lời là **"Có"**.

*Lưu Thị Thanh Hà*

---

## P785. *(Mức B)*

Cho 6 số thực $$a, b, c, x, y, z$$ thỏa mãn $$ax + by + cz = 0$$ và $$a^2 + b^2 + 1 = c^2$$. Chứng minh rằng $$x^2 + y^2 - z^2 \ge 0$$.

**Lời giải** *(dựa theo lời giải của các bạn: Bùi Hoàng Nam, lớp 9A10, trường THCS Ngô Quyền, Tp. Hải Phòng và Đỗ Viết Hoàng Long, lớp 11A, trường THPT chuyên Quang Trung, tỉnh Bình Phước).*

Từ $$a^2 + b^2 + 1 = c^2$$ suy ra $$c \ne 0$$. Do đó từ $$ax + by + cz = 0$$ ta có $$z = -\frac{ax + by}{c}$$. Áp dụng bất đẳng thức Cauchy–Schwarz:

$$z^2 = \frac{(ax + by)^2}{c^2} \le \frac{(a^2 + b^2)(x^2 + y^2)}{c^2} = \frac{(c^2 - 1)(x^2 + y^2)}{c^2} \le \frac{c^2(x^2 + y^2)}{c^2} = x^2 + y^2.$$

Suy ra $$x^2 + y^2 - z^2 \ge 0$$.

*Nguyễn Khắc Minh*

---

## P786. *(Mức B)*

Cho số nguyên dương $$n \ge 4$$, và cho $$n$$ điểm phân biệt trên mặt phẳng sao cho không có ba điểm nào thẳng hàng. Bạn Trung vẽ $$n + 1$$ đoạn thẳng sao cho mỗi đoạn đều có cả hai đầu mút là các điểm đã cho. Chứng minh rằng tồn tại hai đoạn thẳng không có điểm chung.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig11-p786-pts.svg" alt="Hình minh họa hai đoạn thẳng không có điểm chung trong bài P786" loading="lazy"/>
  <figcaption>Minh họa trường hợp quy nạp trong bài toán P786: \(AD\) và \(BE\) nằm về hai phía của \(AB\).</figcaption>
</figure>

**Lời giải** *(dựa theo Đáp án do BBT cung cấp).*

Gọi hai điểm là *kề nhau* nếu chúng là hai đầu mút của một đoạn thẳng đã vẽ. Ta chứng minh bằng quy nạp theo $$n \ge 4$$:

- **Với $$n = 4$$:** Có 5 đoạn thẳng nên có ít nhất một điểm $$A$$ kề với cả ba điểm còn lại $$B, C, D$$. Không mất tổng quát, giả sử tia $$AB$$ nằm giữa tia $$AC$$ và tia $$AD$$. Vì có 5 đoạn thẳng nên trong hai đoạn $$BC, BD$$ có ít nhất một đoạn được vẽ, giả sử là $$BC$$. Khi đó $$AD$$ và $$BC$$ nằm trong hai nửa mặt phẳng đối nhau bờ $$AB$$ (với $$A \ne B$$) nên không có điểm chung.
- **Bước quy nạp:** Giả sử đúng với $$n = k \ge 4$$. Xét $$n = k + 1$$ điểm và $$k + 2$$ đoạn thẳng:
  - *Trường hợp 1:* Có điểm $$X$$ không kề điểm nào. Xóa $$X$$, còn $$k$$ điểm và $$k + 2$$ đoạn; chọn tùy ý $$k + 1$$ đoạn và áp dụng giả thiết quy nạp.
  - *Trường hợp 2:* Có điểm $$X$$ kề đúng một điểm. Xóa $$X$$ và đoạn nối với nó, còn $$k$$ điểm và $$k + 1$$ đoạn; áp dụng giả thiết quy nạp.
  - *Trường hợp 3:* Mọi điểm đều kề với ít nhất hai điểm khác. Vì $$\frac{2(k+1)}{2} = k + 1 < k + 2$$, phải có một điểm $$A$$ kề ít nhất ba điểm $$B, C, D$$. Giả sử tia $$AB$$ nằm giữa tia $$AC$$ và tia $$AD$$. Vì $$B$$ kề ít nhất hai điểm nên có $$E \ne A$$ kề với $$B$$. Không mất tổng quát giả sử $$E$$ cùng phía với $$C$$ so với $$AB$$. Khi đó $$AD$$ và $$BE$$ không có điểm chung.

Theo nguyên lý quy nạp, bài toán được chứng minh.

*Nguyễn Khắc Minh*

---

## P787. *(Mức A)*

Xét các số thực $$a, b, c$$ thỏa mãn

$$ab^2 + bc^2 + ca^2 = 6\sqrt{3} + ac^2 + cb^2 + ba^2.$$

Tìm giá trị nhỏ nhất của biểu thức $$P = a^2 + b^2 + c^2$$.

**Lời giải** *(dựa theo cách giải của bạn Nguyễn Tấn Nguyên Chương, lớp 11T1, trường THPT chuyên Lương Văn Chánh, tỉnh Phú Yên).*

Biến đổi giả thiết:

$$ab^2 + bc^2 + ca^2 - ac^2 - cb^2 - ba^2 = 6\sqrt{3} \Leftrightarrow (a - b)(b - c)(c - a) = 6\sqrt{3}. \tag{*}$$

Do tính đối xứng vòng quanh, không mất tổng quát giả sử $$a = \max\{a, b, c\}$$, suy ra $$a - b \ge 0$$. Áp dụng bất đẳng thức $$xy \le \frac{(x + y)^2}{4}$$ cho $$x = b - c$$ và $$y = c - a$$:

$$6\sqrt{3} \le (a - b)\frac{((b - c) + (c - a))^2}{4} = \frac{(a - b)^3}{4} \Rightarrow a - b \ge 2\sqrt{3}.$$

Áp dụng $$x^2 + y^2 \ge \frac{(x + y)^2}{2}$$, ta có:

$$P = a^2 + b^2 + c^2 \ge a^2 + (-b)^2 \ge \frac{(a - b)^2}{2} \ge \frac{(2\sqrt{3})^2}{2} = 6.$$

Với $$a = \sqrt{3}, b = -\sqrt{3}, c = 0$$, giả thiết thỏa mãn và $$P = 6$$. Vậy giá trị nhỏ nhất của $$P$$ là $$6$$.

*Võ Quốc Bá Cẩn*

---

## P788. *(Mức A)*

Cho tam giác nhọn $$ABC$$ có $$AD, BE, CF$$ là các đường cao. $$X$$ là điểm di động trên tia $$DE$$, $$Y$$ là điểm di động trên tia $$DF$$ sao cho $$X, Y$$ không trùng $$D$$ và $$DX = DY$$. Giả sử các đường tròn $$(CDX)$$ và $$(BDY)$$ cắt nhau tại điểm thứ hai $$P$$ khác $$D$$. Chứng minh rằng điểm $$P$$ di động trên một đường thẳng cố định.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig12-p788-inversion.svg" alt="Hình minh họa phép nghịch đảo trong bài toán P788" loading="lazy"/>
  <figcaption>Hình minh họa lời giải bài toán P788 bằng phép nghịch đảo cực \(D\).</figcaption>
</figure>

**Lời giải** *(dựa theo tất cả lời giải Tạp chí đã nhận được từ bạn đọc).*

Do $$D, E, F$$ là chân các đường cao của tam giác nhọn $$ABC$$ nên $$DA$$ là phân giác trong của $$\angle EDF$$. $$\tag{1}$$

Xét phép nghịch đảo $$f$$ cực $$D$$, phương tích $$\overline{DB} \cdot \overline{DC}$$. Ta có $$f : B \mapsto C, C \mapsto B$$. Gọi $$X', Y', P'$$ tương ứng là ảnh của $$X, Y, P$$ qua $$f$$. Khi đó:

$$\overline{DX} \cdot \overline{DX'} = \overline{DB} \cdot \overline{DC} = \overline{DY} \cdot \overline{DY'}.$$

Mà $$DX = DY$$ nên $$DX' = DY'$$, tức $$\triangle X'DY'$$ cân tại $$D$$. $$\tag{2}$$

Từ $$(1)$$ và $$(2)$$, với lưu ý $$\angle XDY$$ và $$\angle X'DY'$$ đối đỉnh, suy ra $$AD$$ là trung trực của $$X'Y'$$; vì thế $$X'Y' \parallel BC$$. $$\tag{3}$$

Ảnh của $$(BDY)$$ và $$(CDX)$$ qua $$f$$ lần lượt là các đường thẳng $$CY'$$ và $$BX'$$, nên $$P' = CY' \cap BX'$$. Gọi $$Q = PD \cap X'Y'$$; từ $$(3)$$ theo định lý Thales ta có:

$$\frac{QX'}{QY'} = \frac{DB}{DC} = \text{const}. \tag{4}$$

Vì $$X', Y'$$ chạy trên hai tia cố định đối của $$DE, DF$$ sao cho $$X'Y' \parallel BC$$, từ $$(4)$$ suy ra tia $$DQ$$ cố định. Mà $$P \in DQ$$ nên $$P$$ luôn nằm trên đường thẳng cố định $$DQ$$.

*Hạ Vũ Anh*

---

## P789. *(Mức A)*

Trong mặt phẳng tọa độ, xét $$100$$ điểm có tọa độ nguyên, sao cho khoảng cách giữa hai điểm bất kỳ là một số tự nhiên. Hỏi có ít nhất bao nhiêu khoảng cách là số chẵn?

**Lời giải** *(dựa theo ý giải của một bạn học sinh cấp THPT).*

**Nhận xét.** Cho hai điểm nguyên $$A(x_A, y_A)$$ và $$B(x_B, y_B)$$ có độ dài $$AB \in \mathbb{N}$$. Khi đó $$AB$$ là số chẵn khi và chỉ khi $$x_A + y_A \equiv x_B + y_B \pmod{2}$$.

*Chứng minh.*

$$\begin{aligned} AB \text{ chẵn} &\Leftrightarrow (x_A - x_B)^2 + (y_A - y_B)^2 \equiv 0 \pmod{2} \\ &\Leftrightarrow x_A - x_B \equiv y_A - y_B \pmod{2} \Leftrightarrow x_A + y_A \equiv x_B + y_B \pmod{2}. \end{aligned}$$

*Trở lại bài toán.* Chia $$100$$ điểm đã cho thành hai tập rời nhau: $$S$$ gồm các điểm có $$x_i + y_i$$ chẵn và $$T$$ gồm các điểm có $$x_i + y_i$$ lẻ. Ta có $$\lvert S\rvert + \lvert T\rvert = 100$$. Theo Nhận xét, khoảng cách giữa hai điểm là số chẵn khi và chỉ khi chúng thuộc cùng một tập. Do đó số khoảng cách chẵn là:

$$n = C_{\lvert S\rvert}^2 + C_{100 - \lvert S\rvert}^2 = \frac{\lvert S\rvert(\lvert S\rvert - 1) + (100 - \lvert S\rvert)(99 - \lvert S\rvert)}{2} = (\lvert S\rvert - 50)^2 + 2450 \ge 2450.$$

Đẳng thức xảy ra với $$100$$ điểm $$X_i(0, i)$$ ($$i = 1, 2, \dots, 100$$), vì khoảng cách giữa $$X_m$$ và $$X_k$$ là $$\lvert m - k\rvert \in \mathbb{N}$$, và có đúng $$50$$ số chẵn, $$50$$ số lẻ nên số khoảng cách chẵn là $$C_{50}^2 + C_{50}^2 = 2450$$.

Vậy có ít nhất $$2450$$ khoảng cách là số chẵn.

*Nguyễn Khắc Minh*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

### Khối THCS

- **Trường THCS Nguyễn Thái Bình**, Tp. Cà Mau, tỉnh Cà Mau: *Lê Nguyễn Hoàng Nhật Đình* (lớp 9C; P781, P782).
- **Trường THCS Lê Văn Thiêm**, Tp. Hà Tĩnh, tỉnh Hà Tĩnh: *Nguyễn Thị Ánh Ngọc* (lớp 6A3; P781).
- **Trường THCS Ngô Quyền**, Tp. Hải Phòng: *Bùi Hoàng Nam* (lớp 9A10; P785).
- **Trường THCS Lê Hồng Phong**, huyện Hưng Nguyên, tỉnh Nghệ An: *Tô Bá Hiếu* (lớp 9A; P783).
- **Trường THCS Nguyễn Quang Bích**, huyện Tam Nông, tỉnh Phú Thọ: *Nguyễn Thanh Mai* (lớp 7A; P781, P782).
- **Trường THCS Nguyễn Nghiêm**, Tp. Quảng Ngãi, tỉnh Quảng Ngãi: *Ngô Trường Phúc* (lớp 7B1; P781).
- **Trường THCS Nhữ Bá Sỹ**, huyện Hoằng Hóa, tỉnh Thanh Hóa: *Nguyễn Bảo Khánh* (lớp 9C; P781, P782, P783, P784, P785, P787).

### Khối THPT

- **Trường THPT chuyên Hùng Vương**, tỉnh Bình Dương: *Trần Khánh Hưng* (lớp 10T1; P781, P784, P785).
- **Trường THPT chuyên Quang Trung**, tỉnh Bình Phước: *Đỗ Viết Hoàng Long* (lớp 11A; P783, P784, P785, P788).
- **Trường THPT chuyên Nguyễn Quang Diệu**, tỉnh Đồng Tháp: *Phạm Tiến Đạt* (lớp 10T1; P782), *Huỳnh Phúc Vĩnh Nguyên* (lớp 10T1; P781), *Đỗ Duy Quang* (lớp 12T1; P781, P782, P783), *Trần Thị Phương Thảo* (lớp 10T1; P781), *Huỳnh Ngọc Anh Thư* (lớp 10T2; P781).
- **Trường THPT chuyên Hà Nội – Amsterdam**, Tp. Hà Nội: *An Tuấn Kiệt* (lớp 11 Toán 2; P781, P782, P785), *Tạ Minh Tuấn* (lớp 11T2; P783).
- **Trường THPT chuyên Lương Văn Chánh**, tỉnh Phú Yên: *Nguyễn Tấn Nguyên Chương* (lớp 11T1; P787, P788), *Huỳnh Trần Gia Huy* (lớp 10 Toán 1; P787).
- **Trường THPT chuyên Quốc học Huế**, tỉnh Thừa Thiên – Huế: *Nguyễn Anh Minh* (lớp 10 Toán 1; P783).
- **Trường THPT chuyên Vĩnh Phúc**, tỉnh Vĩnh Phúc: *Trương Anh Dũng* (lớp 10A1; P781, P785).
- **Trường THPT chuyên Tự nhiên**, ĐH Khoa học Tự nhiên – ĐHQG Hà Nội: *Vương Khánh Toàn* (lớp 11A1 Toán; P781, P782, P784, P785).
