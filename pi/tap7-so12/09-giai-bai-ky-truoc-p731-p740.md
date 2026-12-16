---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "09-giai-bai-ky-truoc-p731-p740"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P731–P740)"
author: "Ban biên tập & bạn đọc"
pages: "32–41"
lang: vi
permalink: /pi/tap7-so12/09-giai-bai-ky-truoc-p731-p740/
---

Chuyên mục trình bày lời giải chi tiết và nhận xét cho $$10$$ bài toán P731–P740 (đăng trên số tháng 9/2023).

## P731 (Mức B)
**Đề bài.** Ghép chín hình vuông thành một hình chữ nhật (biết hình vuông nhỏ màu đen ở giữa có cạnh bằng $$1$$). Tìm chiều dài và chiều rộng của hình chữ nhật.

![Phân hoạch hình chữ nhật 33×32 thành 9 hình vuông trong bài P731](/public/pi/tap7-so12/figures/giai-bai-p731-9-hinh-vuong.svg)

*Lời giải (Bình luận: Hà Thanh).* Đặt tên các hình vuông $$A, B, C, D, E, F, G, H$$ với độ dài cạnh tương ứng $$a, b, c, d, e, x, g, h$$. Vì hình vuông đen có cạnh bằng $$1$$ nên lần lượt biểu diễn theo $$x$$:

$$e = x - 1, \quad b = e + x = 2x - 1, \quad h = x + 1, \quad g = h + 1 = x + 2,$$
$$d = g - (e - 1) = 4, \quad c = g + d = x + 6, \quad a = c + d = x + 10.$$

Từ đẳng thức hai cạnh đứng của hình chữ nhật $$a + c = b + x + h$$, ta có:

$$(x + 10) + (x + 6) = (2x - 1) + x + (x + 1) \implies 2x + 16 = 4x \implies x = 8.$$

Suy ra $$a = 18, \; b = 15, \; c = 14$$. Vậy hình chữ nhật có chiều dài $$18 + 15 = \mathbf{33}$$ và chiều rộng $$18 + 14 = \mathbf{32}$$.

---

## P732 (Mức B)
**Đề bài.** Xét bốn số thực $$a, b, c, d$$ có trị tuyệt đối không vượt quá $$\frac{1}{2}$$ sao cho tổng ba số bất kỳ là một số nguyên. Tìm tất cả các giá trị có thể của tổng $$s = a + b + c + d$$.

*Lời giải (theo Ngô Minh Chấn, Archimedes Đông Anh).* Đặt $$x = a+b+c, \; y = a+b+d, \; z = a+c+d, \; t = b+c+d \in \mathbb{Z}$$. Ta có $$\lvert x - y \rvert = \lvert c - d \rvert \le \lvert c \rvert + \lvert d \rvert \le 1$$, nên $$\lvert x - y \rvert \in \{0, 1\}$$. Nếu $$\lvert x - y \rvert = 1$$ thì $$\lvert c \rvert = \lvert d \rvert = \frac{1}{2}$$ và $$c + d = 0$$, suy ra $$z = a \in \mathbb{Z} \implies a = 0$$ và tương tự $$b = 0$$, dẫn tới $$x = c \in \mathbb{Z}$$ (vô lý vì $$\lvert c \rvert = \frac{1}{2}$$). Do đó $$x = y = z = t$$, suy ra $$3s = 4x \implies s = \frac{4}{3} x$$. Vì $$\lvert x \rvert \le \frac{3}{2}$$ nên $$x \in \{-1, 0, 1\}$$, kéo theo $$s \in \left\{-\frac{4}{3}, \; 0, \; \frac{4}{3}\right\}$$.

Kiểm tra trường hợp đạt dấu bằng: $$a = b = c = d = -\frac{1}{3}$$, $$a = b = c = d = 0$$ và $$a = b = c = d = \frac{1}{3}$$ đều thỏa mãn.  
**Đáp số:** $$s \in \left\{-\dfrac{4}{3}; \; 0; \; \dfrac{4}{3}\right\}$$.

---

## P733 (Mức B)
**Đề bài.** Tìm giá trị nhỏ nhất của $$S = \left\lfloor \frac{b+c}{a} \right\rfloor + \left\lfloor \frac{c+a}{b} \right\rfloor + \left\lfloor \frac{a+b}{c} \right\rfloor$$ với $$a, b, c \in \mathbb{N}^*$$.

*Lời giải (Lưu Thị Thanh Hà).* Vì $$\lfloor x \rfloor > x - 1$$ với mọi $$x \in \mathbb{R}$$ nên theo AM–GM:

$$S > \left(\frac{b}{a} + \frac{a}{b}\right) + \left(\frac{c}{a} + \frac{a}{c}\right) + \left(\frac{c}{b} + \frac{b}{c}\right) - 3 \ge 2 + 2 + 2 - 3 = 3.$$

Do $$S \in \mathbb{Z}$$ nên $$S \ge 4$$. Dấu bằng đạt được chẳng hạn tại $$a = 3, \; b = c = 4$$ (khi đó $$S = 2 + 1 + 1 = 4$$).  
**Đáp số:** $$\min S = \mathbf{4}$$.

---

## P734 (Mức B)
**Đề bài.** Cho hình vuông $$ABCD$$, $$E$$ là trung điểm $$AD$$, $$H$$ là hình chiếu của $$B$$ lên $$CE$$, $$M \in AC$$ sao cho $$AM = \frac{3}{5} AC$$. Chứng minh $$ME \parallel DH$$.

*Lời giải (theo Nguyễn Nguyên Chính, Phú Yên).* Kẻ qua $$C$$ đường thẳng song song $$ME$$ cắt $$AD$$ tại $$N$$. Theo định lý Thales, $$\frac{AN}{AE} = \frac{AC}{AM} = \frac{5}{3} \implies \frac{DN}{DE} = \frac{5}{3} - 2 = -\frac{1}{3}$$ (hay lấy độ dài $$DN = \frac{1}{3} DE$$ về phía thích hợp, ta có $$\frac{DE}{ND} = \frac{3}{1}$$, chính xác hơn $$\frac{CD}{DE} = 2$$ và $$EC = \frac{\sqrt{5}}{2} CD$$). Từ $$\triangle CBH \sim \triangle CED$$, tính được $$CH = \frac{CD^2}{CE} = \frac{4}{5} CE$$, suy ra $$\frac{EH}{CH} = \frac{1}{4}$$ đúng bằng $$\frac{DN}{EN}$$ (hoặc $$\frac{DN}{DA}$$ theo tỉ lệ Thales đảo), suy ra $$DH \parallel NC \parallel ME$$. $$\blacksquare$$

---

## P735 (Mức B)
**Đề bài.** Tìm tất cả số nguyên dương $$n$$ sao cho $$n! + n$$ là lũy thừa với số mũ nguyên dương của một số nguyên tố.

*Lời giải (Lưu Thị Thanh Hà).* Giả sử $$n! + n = n\bigl((n-1)! + 1\bigr) = p^\alpha$$ ($$p$$ nguyên tố, $$\alpha \ge 1$$). Đặt $$n = p^\beta$$ với $$0 \le \beta < \alpha$$. Nếu $$\beta \ge 2$$ thì $$p \mid (n-1)!$$, mâu thuẫn với $$p \mid (n-1)! + 1$$.
- Với $$\beta = 0 \implies n = 1$$ (thỏa mãn: $$1! + 1 = 2$$).
- Với $$\beta = 1 \implies n = p$$ và $$(p-1)! + 1 = p^{\alpha - 1}$$. Nếu $$p > 5$$ thì $$\alpha \ge 3$$ và $$(p-2)! = p^{\alpha - 2} + \dots + p + 1 \equiv \alpha - 1 \pmod{p-1}$$. Mặt khác $$p - 1$$ là hợp số lớn hơn $$4$$ nên $$(p-2)! \equiv 0 \pmod{p-1}$$, suy ra $$\alpha - 1 \ge p - 1 \implies p^{\alpha - 1} \ge p^{p-1} > (p-1)! + 1$$, vô lý.

Thử $$p \in \{2, 3, 5\}$$ đều thỏa mãn ($$2!+2 = 4, \; 3!+3 = 9, \; 5!+5 = 125$$).  
**Đáp số:** $$n \in \{1, 2, 3, 5\}$$.

---

## P736 (Mức B)
**Đề bài.** Có $$8$$ quả cân nguyên dương $$\le 8\text{ kg}$$ có tổng khối lượng $$16\text{ kg}$$. Chứng minh có thể chia thành hai nhóm tổng bằng nhau (mỗi nhóm $$8\text{ kg}$$).

*Lời giải (theo Phạm Đức Minh, Nam Định; bình luận: Nguyễn Khắc Minh).* Nếu cả $$8$$ quả cân bằng nhau (đều $$2\text{ kg}$$) thì hiển nhiên. Ngược lại, chọn hai quả cân khác khối lượng $$m_1 \neq m_2$$ và lập $$8$$ tổng tiền tố: $$S_1 = m_1, \; S_2 = m_2, \; S_3 = m_1 + m_2, \; S_4 = S_3 + m_3, \dots, S_8 = S_7 + m_7$$ (tất cả đều $$< 16$$).
- Nếu có $$S_i \equiv 0 \pmod{8}$$ thì $$S_i = 8$$ (xong).
- Nếu không có $$S_i$$ nào chia hết cho $$8$$, theo Dirichlet có $$S_p \equiv S_q \pmod{8}$$ ($$1 \le p < q \le 8$$). Không thể xảy ra $$(p, q) = (1, 2)$$ vì $$m_1 \neq m_2$$ và $$1 \le m_1, m_2 \le 8$$. Khi đó hiệu $$T = S_q - S_p$$ là tổng của một tập con quả cân thỏa mãn $$0 < T < 16$$ và $$T \equiv 0 \pmod{8}$$, suy ra $$T = 8$$. $$\blacksquare$$

---

## P737 (Mức A)
**Đề bài.** Cho $$a, b, c > 0$$ thỏa mãn $$a^2 + b^2 + c^2 = 1$$. Tìm giá trị nhỏ nhất của $$S = 2(a^3 + b^3 + c^3) - (a + b + c)$$.

*Lời giải (Võ Quốc Bá Cẩn).* Theo Cauchy–Schwarz:
$$(a + b + c)^2 \le 3(a^2 + b^2 + c^2) = 3 \implies a + b + c \le \sqrt{3},$$
và $$(a^3 + b^3 + c^3)(a + b + c) \ge (a^2 + b^2 + c^2)^2 = 1 \implies a^3 + b^3 + c^3 \ge \frac{1}{a+b+c} \ge \frac{1}{\sqrt{3}}$$.

Suy ra $$S \ge \frac{2}{\sqrt{3}} - \sqrt{3} = -\frac{1}{\sqrt{3}} = -\frac{\sqrt{3}}{3}$$. Dấu bằng xảy ra tại $$a = b = c = \frac{1}{\sqrt{3}}$$.

---

## P738 (Mức A)
**Đề bài.** Cho $$\triangle ABC$$ nội tiếp đường tròn $$(I)$$, $$J$$ là tâm bàng tiếp góc $$A$$. Lấy $$D \in BC$$ ($$A, I, D$$ không thẳng hàng); $$AD$$ cắt $$IB, IC$$ tại $$E, F$$. Gọi $$K$$ là trung điểm $$AD$$ và $$H$$ là trực tâm $$\triangle IEF$$. Chứng minh $$K, J, H$$ thẳng hàng.

*Ý tưởng lời giải (Hạ Vũ Anh).* Gọi $$G = AJ \cap BC$$ và $$M, N$$ là giao của $$AD$$ với $$BJ, CJ$$. Do $$(AGIJ) = -1$$, chiếu từ $$B$$ và $$C$$ cho $$(ADEM) = (ADFN) = -1$$. Vì $$K$$ là trung điểm $$AD$$ nên theo hệ thức Newton, $$KD^2 = KE \cdot KM = KF \cdot KN \implies \frac{KE}{KN} = \frac{KF}{KM}$$. Xét phép vị tự tâm $$K$$ biến $$M \mapsto F$$ và $$N \mapsto E$$: vì $$FH \perp IE \parallel \dots$$ (chính xác $$FH \parallel MJ$$ do cùng vuông góc $$IB$$ và $$EH \parallel NJ$$ do cùng vuông góc $$IC$$), phép vị tự tâm $$K$$ biến $$J = MJ \cap NJ$$ thành $$H = FH \cap EH$$. Vậy $$K, J, H$$ thẳng hàng! $$\blacksquare$$

---

## P739 (Mức A)
**Đề bài.** Cho dãy $$a_n = \left\lfloor \frac{n}{\sqrt{2}} \right\rfloor + \left\lfloor \frac{n}{\sqrt{3}} \right\rfloor$$. Chứng minh $$(a_n)$$ chứa vô hạn số chẵn và vô hạn số lẻ.

*Lời giải (theo Huỳnh Nguyễn Khánh Duy, Tiền Giang).* Đặt $$u_n = \left\lfloor \frac{n+1}{\sqrt{2}} \right\rfloor - \left\lfloor \frac{n}{\sqrt{2}} \right\rfloor \in \{0, 1\}$$ và $$v_n = \left\lfloor \frac{n+1}{\sqrt{3}} \right\rfloor - \left\lfloor \frac{n}{\sqrt{3}} \right\rfloor \in \{0, 1\}$$. Trong $$101$$ chỉ số liên tiếp $$k, k+1, \dots, k+100$$, tổng $$\sum u_n > \frac{101}{\sqrt{2}} - 1 > 70$$ nên có ít nhất $$71$$ số $$u_n = 1$$; trong khi $$\sum v_n < \frac{101}{\sqrt{3}} + 1 < 60$$ nên có tối đa $$59$$ số $$v_n = 1$$. Suy ra luôn tồn tại $$m \in \{k, \dots, k+100\}$$ sao cho $$u_m = 1, \; v_m = 0$$, khi đó $$a_{m+1} - a_m = 1$$ nên $$a_m$$ và $$a_{m+1}$$ khác tính chẵn lẻ. Vì $$k$$ tùy ý, dãy $$(a_n)$$ có vô hạn số chẵn và vô hạn số lẻ. $$\blacksquare$$

---

## P740 (Mức A)
**Đề bài.** Trên bảng $$2023 \times 2023$$, tìm số nguyên dương $$n$$ nhỏ nhất để có thể đặt $$n$$ viên bi (mỗi ô tối đa $$1$$ bi) sao cho với mọi ô trống, tổng số bi trên hàng và cột chứa ô đó $$\ge 2023$$.

*Lời giải (theo Nguyễn Gia Khánh, Hưng Yên).* Gọi $$a_i, b_j$$ là số bi ở hàng $$i$$ và cột $$j$$ ($$\sum a_i = \sum b_j = n$$). Cộng bất đẳng thức $$a_i + b_j \ge 2023$$ trên tất cả $$2023^2 - n$$ ô trống, ta được:

$$2023(2023^2 - n) \le \sum_{i=1}^{2023} (2023 - a_i) a_i + \sum_{j=1}^{2023} (2023 - b_j) b_j = 2 \cdot 2023 n - \sum_{i=1}^{2023} (a_i^2 + b_i^2).$$

Theo Cauchy–Schwarz, $$\sum (a_i^2 + b_i^2) \ge \frac{2n^2}{2023}$$, suy ra:

$$2n^2 - 3 \cdot 2023^2 n + 2023^4 \le 0 \implies n \ge \frac{2023^2}{2} = 1011^2 + 1012^2 - \frac{1}{2} \implies n \ge 1011^2 + 1012^2.$$

Dấu bằng đạt được bằng cách điền kín hai khối vuông chéo nhau cỡ $$1011 \times 1011$$ và $$1012 \times 1012$$!  
**Đáp số:** $$n_{\min} = 1011^2 + 1012^2$$.
