---
layout: pi_article
issue_slug: "tap1-so06"
volume: 1
issue: 6
year: 2017
slug: "07-thach-thuc-toan-hoc"
section: "Thách thức Toán học"
title: "Thách thức Toán học (Đính chính, P61–P70 và Giải bài kỳ trước)"
author: "Ban Biên tập"
pages: "24-39"
lang: vi
permalink: /pi/tap1-so06/07-thach-thuc-toan-hoc/
---

## Đính chính

**1. Tạp chí Pi tập 1 số 2, tháng 2.2017:**
- Trang 22, cột bên trái, dòng 11, 12 ↓:
  – Đã in: $$P_m(x, y, z) = \frac{ab + bc + ca + m(a + b + c) + 3m^2}{abc + m(ab + bc + ca) + m^2(a + b + c) + m^3}.$$
  – Nay sửa thành: $$P_m(x, y, z) = \frac{ab + bc + ca + 2m(a + b + c) + 3m^2}{abc + m(ab + bc + ca) + m^2(a + b + c) + m^3}.$$
- Trang 22, cột bên trái, dòng 13, 14 ↓: Bỏ hai dòng đã in: “Lại có $$abc = (x + y + z)(xy + yz + zx) - xyz \ge \frac{8}{27}$$”.
- Trang 22, cột bên trái, dòng 15 ↓: “do” sửa thành “Do”.
- Trang 22, cột bên trái, dòng 19, 20 ↓: Sửa đoạn “vì với $$0 < m < \frac{1}{3}$$ thì $$2m^3 < \frac{8}{27}$$” thành:

Nên

$$abc - m^2(a + b + c) - 2m^3 = (x + y + z)(xy + yz + zx) - xyz - 2m^2(x + y + z) - 2m^3$$

$$\ge (x + y + z)\left(\frac{1}{3} - 2m^2\right) - \left(\frac{1}{27} + 2m^3\right) > \frac{1}{9}(x + y + z) - \frac{1}{9} \ge 0$$

(vì với $$0 < m < \frac{1}{3}$$ thì $$\frac{1}{3} - 2m^2 > \frac{1}{9}$$ và $$\frac{1}{27} + 2m^3 < \frac{1}{9}$$). Suy ra $$m P_m(x, y, z) < 1$$, hay...

**2. Tạp chí Pi tập 1 số 3, tháng 3.2017:**
- Trang 28, cột bên phải, dòng 10 ↑: Đã in $$\max_{0 \le i \le 1} \lvert a^i P(i) \rvert \ge \left(\frac{a-1}{2}\right)^{n-1}$$; nay sửa thành $$\max_{0 \le i \le n+1} \lvert a^i - P(i) \rvert \ge \left(\frac{a-1}{2}\right)^{n+1}$$.
- Trang 28, cột bên phải, dòng 4 ↑: Đã in $$\max_{0 \le i \le 1} \lvert a^i P(i) \rvert = \max\{\lvert 1 - c \rvert, \lvert a - c \rvert\}$$; nay sửa thành $$\max_{0 \le i \le 1} \lvert a^i - P(i) \rvert = \max\{\lvert 1 - c \rvert, \lvert a - c \rvert\}$$.
- Trang 29, cột bên trái, dòng 11 ↓: Đã in $$(*) \Leftrightarrow \left\lvert a^k \frac{P(k - 1) - P(k)}{a - 1} \right\rvert \ge \left(\frac{a - 1}{2}\right)^{n - 1}$$; nay sửa thành $$(*) \Leftrightarrow \left\lvert a^k - \frac{P(k + 1) - P(k)}{a - 1} \right\rvert \ge \left(\frac{a - 1}{2}\right)^{n - 1}$$.

**3. Tạp chí Pi tập 1 số 4, tháng 4.2017:**
- Trang 26, cột bên trái, dòng 9 ↑: Đã in $$\ge \sqrt[6]{\frac{(a + b + c)^5}{5^5} \cdot \frac{729}{5(a + b + c)^5}}$$; nay sửa thành $$\ge 6\sqrt[6]{\frac{(a + b + c)^5}{5^5} \cdot \frac{729}{5(a + b + c)^5}}$$.

**4. Tạp chí Pi tập 1 số 5, tháng 5.2017:**
- Trang 21, cột bên trái, dòng 9 ↑: Đã in “lại cắt mỗi phần bánh thành 14 hoặc 20 phần”; nay sửa thành “cắt một phần bánh tùy ý thành 14 hoặc 20 phần”.
- Trang 24, cột bên phải, dòng 1 ↑: Đã in $$\Leftrightarrow 2(a^2 + a + 1) \vdots (a + b + 1)$$; nay sửa thành $$\Leftrightarrow 2(a^2 + a + 1) \vdots (a + b + 1). \quad (1)$$

---

## Thách thức kì này

### Dành cho cấp THCS

**P61.** Cho $$a, b, c$$ là độ dài ba cạnh của một tam giác. Chứng minh rằng

$$\frac{a}{b + c} + \frac{b}{c + a} + \frac{c}{a + b} + \frac{2(ab + bc + ca)}{a^2 + b^2 + c^2} \le \frac{7}{2}.$$

Hỏi dấu bằng xảy ra khi và chỉ khi nào?

*Nguyễn Tất Thu (Đồng Nai)*

**P62.** Cho tam giác nhọn, không cân $$ABC$$, có $$AD, BE, CF$$ là các đường cao; gọi $$H$$ là trực tâm của tam giác đó. Đường thẳng qua $$H$$ và song song với $$EF$$ cắt các đoạn thẳng $$DE, DF$$ lần lượt tại $$Q, P$$. Chứng minh rằng tiếp tuyến tại $$A$$ của đường tròn ngoại tiếp tam giác $$ABC$$ tiếp xúc với đường tròn bàng tiếp góc $$D$$ của tam giác $$DPQ$$.

*Lê Phúc Lữ (Tp. Hồ Chí Minh)*

**P63.** Cho $$p_1, p_2, \dots, p_{2017}$$ là 2017 số nguyên tố lẻ, đôi một phân biệt. Đặt $$n = p_1 p_2 \cdots p_{2017}$$. Một tam giác được gọi là *tam giác đẹp* nếu nó là một tam giác vuông, có độ dài các cạnh là các số nguyên và có bán kính đường tròn nội tiếp bằng $$n$$. Hãy tìm số các tam giác đẹp.

*Hà Duy Hưng (Hà Nội)*

**P64.** Cho một đa giác lồi, có 20 đỉnh. Ghi tất cả các số nguyên từ 1 đến 20 vào các đỉnh của đa giác đó sao cho mỗi số chỉ được ghi ở một đỉnh và ở mỗi đỉnh chỉ có một số được ghi.

a) Hỏi có thể ghi sao cho giá trị tuyệt đối của hiệu hai số được ghi ở hai đỉnh kề nhau tùy ý lớn hơn 4 và đồng thời nhỏ hơn 11 hay không?

b) Hỏi có thể ghi sao cho giá trị tuyệt đối của hiệu hai số được ghi ở hai đỉnh kề nhau tùy ý lớn hơn 5 và đồng thời nhỏ hơn 11 hay không?

*Nguyễn Văn Quý (Hà Nội)*

### Dành cho cấp THPT

**P65.** Cho hàm số $$f(x)$$ xác định và liên tục trên đoạn $$[0; 1]$$, có đạo hàm bậc nhất và bậc hai tại mọi điểm thuộc đoạn này (ở hai đầu mút là các đạo hàm một phía). Biết rằng $$f(0) = f(1) = 0$$ và $$\lvert f''(x) \rvert \le 1$$ với mọi $$x$$ thuộc $$[0; 1]$$. Chứng minh rằng $$f(x) \le \frac{1}{8}$$ với mọi $$x$$ thuộc $$[0; 1]$$.

*Trần Nam Dũng (Tp. Hồ Chí Minh) st.*

**P66.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Phân giác trong của góc $$\angle BAC$$ cắt $$(O)$$ tại điểm thứ hai $$D$$ khác $$A$$. Trên đoạn thẳng $$AD$$ lấy điểm $$P$$ sao cho $$\angle BPC = 180^\circ - \angle BAC$$. $$PB, PC$$ theo thứ tự cắt $$CA, AB$$ tại $$E, F$$. Gọi $$K$$ là hình chiếu vuông góc của $$A$$ trên $$EF$$. $$M, Q, R$$ và $$I$$ lần lượt là trung điểm của các đoạn thẳng $$BC, AO, KM$$ và $$AD$$. $$QR$$ và trung trực của $$DM$$ cắt nhau tại $$J$$. Chứng minh rằng $$IJ \perp EF$$.

*Trần Quang Hùng (Hà Nội)*

**P67.** Hỏi có tồn tại hay không một đa thức với hệ số thực, khác hằng và nhận giá trị hữu tỉ tại mọi điểm vô tỉ?

*Vũ Tiến Việt (Hà Nội)*

**P68.** Tìm số thực $$k$$ nhỏ nhất sao cho với mọi số thực dương $$x, y, z$$ mà $$\min\{xy, yz, zx\} \ge 1$$, ta luôn có

$$\sqrt[3]{(x^2 + 1)(y^2 + 1)(z^2 + 1)} \le \left(\frac{x + y + z}{3}\right)^2 + k.$$

*Nguyễn Thanh Giang (Tp. Hồ Chí Minh) st.*

**P69.** Giả sử $$n, m, k, l$$ là các số nguyên dương, với $$n \neq 1$$ và $$k$$ không chia hết $$l$$, cũng như $$l$$ không chia hết $$k$$. Chứng minh rằng $$n^k + m n^l + 1$$ không chia hết $$n^{k + l} - 1$$.

*Nhóm TTTH st.*

**P70.** Cho số nguyên dương lẻ $$n \ge 3$$. Người ta dùng 3 màu để tô tất cả các đỉnh của một $$n$$-giác đều sao cho mỗi đỉnh được tô bởi một màu và mỗi màu được dùng để tô một số lẻ đỉnh. Chứng minh rằng tồn tại một tam giác cân có 3 đỉnh được tô bởi cả 3 màu khác nhau. (Một tam giác đều được coi là một tam giác cân).

*Hà Thanh (Cần Thơ) st.*

---

## Giải bài kì trước

**P31.** Cho tam giác nhọn, không cân $$ABC$$ nội tiếp đường tròn $$(O)$$. $$P$$ là một điểm nằm trong tam giác sao cho $$\angle PAB = \angle PAC$$. Gọi $$K$$ là tâm đường tròn ngoại tiếp tam giác $$PBC$$. $$PK$$ cắt trung trực của đoạn thẳng $$AP$$ tại $$L$$. Đường thẳng qua $$A$$ song song với $$BC$$ cắt đường tròn $$(O)$$ tại điểm thứ hai $$D$$ khác $$A$$. Trên đường thẳng $$AD$$, lấy $$E$$ khác $$A$$, sao cho $$LE = LA$$. Gọi $$F$$ là điểm đối xứng với $$A$$ qua $$OL$$. Chứng minh rằng đường tròn ngoại tiếp tam giác $$FED$$ tiếp xúc đường tròn ngoại tiếp tam giác $$PBC$$.

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Sỹ Tú, lớp 10 A1 Toán, trường THPT chuyên KHTN, ĐHKHTN, ĐHQGHN).*

![Hình vẽ bài P31](/public/pi/tap1-so06/figures/thach-thuc-p31.svg)

Do $$A$$ và $$F$$ đối xứng nhau qua trục $$OL$$ (giả thiết) nên $$A, E, P, F$$ cùng nằm trên đường tròn tâm $$L$$. Gọi $$G$$ là tâm đường tròn ngoại tiếp tam giác $$DEF$$. Từ các tính chất quen thuộc của tâm đường tròn ngoại tiếp và các giả thiết $$\angle PAB = \angle PAC$$, $$AD \parallel BC$$, ta có:

$$2\angle LEP = 180^\circ - \angle PLE = 180^\circ - 2\angle PAE$$

$$= 180^\circ - 2(\angle PAC + \angle CAD)$$

$$= 180^\circ - \angle BAC - \angle CAD - \angle BCA$$

$$= \angle BCD - \angle BCA = \angle ACD$$

$$= \angle AFD = \angle AFE + \angle EFD$$

$$= 90^\circ - \angle LEA + 90^\circ - \angle GED$$

$$= \angle LEG. \tag{1}$$

Từ (1), do tam giác $$LEP$$ cân tại $$L$$, suy ra

$$\angle PEG = \angle PEL = \angle EPL;$$

dẫn tới $$LP \parallel EG$$. (2)

Do $$BC$$ là dây cung chung của $$(O)$$ và $$(K)$$ nên $$OK \perp BC$$; do $$DF$$ là dây cung chung của $$(O)$$ và $$(G)$$ nên $$OG \perp DF$$. Suy ra

$$\angle KOG = \angle ADF. \tag{3}$$

Do $$EF$$ là dây cung chung của $$(L)$$ và $$(G)$$ nên

$$\angle LGE = \frac{1}{2}\angle EGF = \angle ADF. \tag{4}$$

Từ (2), suy ra $$\angle KLG = \angle LGE$$; kết hợp với (3) và (4), ta được

$$\angle KOG = \angle LGE = \angle KLG.$$

Do đó, tứ giác $$LOGK$$ là tứ giác nội tiếp. Vì vậy, $$\angle GKL = 180^\circ - \angle LOG$$. (5)

Do $$AF$$ là dây cung chung của $$(L)$$ và $$(O)$$ nên $$OL \perp AF$$; do $$DF$$ là dây cung chung của $$(O)$$ và $$(G)$$ nên $$OG \perp DF$$. Từ đó, do $$\angle AFD$$ là góc nhọn và $$\angle LOG$$ là góc tù nên suy ra

$$\angle AFD = 180^\circ - \angle LOG. \tag{6}$$

Từ (5) và (6), suy ra $$\angle GKL = \angle AFD$$. Mà $$\angle AFD = \angle LEG$$ (theo (1)) nên

$$\angle GKL = \angle LEG.$$

Kết hợp với (2) suy ra $$LE \parallel KG$$. (7)

Gọi $$X$$ là giao điểm của $$PE$$ và $$KG$$. Vì tam giác $$LPE$$ cân tại $$L$$ nên từ (7) ta được

$$\angle KPX = \angle LPE = \angle LEP = \angle KXP.$$

Do đó $$KP = KX$$. Suy ra $$X$$ thuộc $$(K)$$. (8)

Từ (2), do tam giác $$KPX$$ cân tại $$K$$, suy ra tam giác $$GEX$$ cân tại $$G$$. Suy ra $$X$$ thuộc $$(G)$$. (9)

Từ (8) và (9), suy ra $$X$$ là điểm chung của $$(G)$$ và $$(K)$$. Mà $$G, K, X$$ thẳng hàng nên $$(G)$$ và $$(K)$$ tiếp xúc nhau tại $$X$$, hay $$(DEF)$$ và $$(PBC)$$ tiếp xúc với nhau.

*Nhận xét.*
1. Tất cả các bạn gửi lời giải tới Tòa soạn đều giải bài toán bằng cách “chỉ ra một điểm chung của $$(DEF)$$ và $$(PBC)$$, rồi chứng minh điểm chung đó là tiếp điểm”. Đây là một phương pháp thông dụng để chứng minh hai đường tròn tiếp xúc với nhau.
2. Các bạn *Cao Hoàng Đức* (lớp 10 CT1 THPT chuyên Lê Hồng Phong, Tp. Hồ Chí Minh), *Trần Vũ Duy* (Tp. Hồ Chí Minh) và *Trương Mạnh Tuấn* (lớp 11 Toán, trường THPT chuyên KHTN, ĐHKHTN, ĐHQGHN) cũng có lời giải đúng.

*Trần Quang Hùng*

---

**P32.** Chứng minh rằng có vô hạn số nguyên dương $$n$$ có tính chất: $$n!$$ chia hết cho $$n^3 - 1$$.

**Lời giải** *(phỏng theo cách giải của bạn Catherine Đoàn, lớp 6, trường Bessborough, Moncton, NB, Canada).*

Ta có $$n^3 - 1 = (n - 1)(n^2 + n + 1)$$.

Xét $$n = a^4$$, với $$a$$ là số nguyên lớn hơn 1. Khi đó

$$n^3 - 1 = (a^4 - 1)(a^8 + a^4 + 1)$$

$$= (a^4 - 1)((a^8 + 2a^4 + 1) - a^4)$$

$$= (a^4 - 1)(a^4 + a^2 + 1)(a^4 - a^2 + 1)$$

$$= (a^4 - 1)(a^2 + a + 1)(a^2 - a + 1)(a^4 - a^2 + 1).$$

Dễ thấy, với $$a > 1$$, các số $$a^4 - 1$$, $$a^2 + a + 1$$, $$a^2 - a + 1$$ và $$a^4 - a^2 + 1$$ đôi một khác nhau và đều nhỏ hơn $$a^4 = n$$.

Suy ra, với $$n = a^4$$, $$a \in \mathbb{N}$$ và $$a > 1$$, $$n!$$ chia hết cho $$n^3 - 1$$. Do đó, có vô số số nguyên dương $$n$$ sao cho $$n!$$ chia hết cho $$n^3 - 1$$.

*Nhận xét.* Ngoài lời giải của bạn *Catherine Đoàn*, các bạn *Trần Hoàng Phi*, *Trương Mạnh Tuấn* và một bạn khuyết danh cũng có lời giải đúng bằng cách chỉ ra vô hạn $$n$$ thỏa mãn $$(n - 1, n^2 + n + 1) = 1$$ và $$n^2 + n + 1 \mid n!$$ (ví dụ dãy $$a_1 = 16, a_n = a_{n-1}^2$$).

*Lưu Thanh Hà*

---

**P33.** Hỏi, trên mặt phẳng, có thể vẽ được nhiều nhất bao nhiêu tam giác mà hai tam giác bất kì (trong số đó) đều có đúng một đỉnh chung và không có điểm nào là đỉnh chung của tất cả các tam giác được vẽ?

**Lời giải.**

*Cách 1 (của tác giả bài toán).*

Xét $$n$$ tam giác thỏa mãn điều kiện đề bài ($$n \in \mathbb{N}^*$$, $$n \ge 3$$). Trong phần dưới đây, $$\lceil x \rceil$$ kí hiệu số nguyên nhỏ nhất không nhỏ hơn số thực $$x$$.

Xét một tam giác tùy ý trong số $$n$$ tam giác nêu trên, gọi là $$T_0$$.

Theo giả thiết của bài ra, $$T_0$$ phải có chung đúng một đỉnh với mỗi tam giác trong số $$n - 1$$ tam giác còn lại. Do đó, theo nguyên lí Dirichlet, trong số 3 đỉnh của $$T_0$$ phải có một đỉnh, gọi là $$A$$, là đỉnh chung của $$T_0$$ với ít nhất

$$k = \left\lceil \frac{n - 1}{3} \right\rceil$$

tam giác, gọi là $$T_1, T_2, \dots, T_k$$.

Vì không có đỉnh nào là đỉnh chung của tất cả các tam giác nên tồn tại một tam giác, gọi là $$T$$, không nhận $$A$$ làm đỉnh. Theo giả thiết của bài ra, $$T$$ có một đỉnh chung, khác $$A$$, với mỗi tam giác trong các tam giác $$T_0, T_1, T_2, \dots, T_k$$, và với $$i \neq j$$, đỉnh chung của $$T$$ với $$T_i$$ khác đỉnh chung của $$T$$ với $$T_j$$ (vì $$T_i$$ và $$T_j$$ đã có chung đỉnh $$A$$). Do đó, $$T$$ phải có ít nhất $$k + 1$$ đỉnh. Suy ra, phải có $$k + 1 \le 3$$, hay

$$k = \left\lceil \frac{n - 1}{3} \right\rceil \le 2.$$

Dẫn tới $$n \le 7$$.

Với $$n = 7$$, dễ thấy, 7 tam giác sau thỏa mãn các điều kiện của đề bài: $$ABC, ADE, AFG, AMN, BDM, BEN, CDN$$ (hoặc $$ABC, ADE, AFG, BDF, CDG, BEG, CEF$$). Vậy, chỉ có thể vẽ được tối đa 7 tam giác thỏa mãn yêu cầu đề bài.

*Cách 2 (phỏng theo cách giải của bạn Chu Thị Thanh, lớp 9E1, trường THCS Vĩnh Tường, huyện Vĩnh Tường, tỉnh Vĩnh Phúc).*

Xét $$n$$ tam giác thỏa mãn điều kiện đề bài ($$n \in \mathbb{N}^*$$, $$n \ge 3$$).

*Nhận xét:* Không có điểm nào là đỉnh chung của quá 3 tam giác.

*Chứng minh.* Giả sử ngược lại, tồn tại điểm $$A$$ là đỉnh chung của 4 tam giác, gọi là $$T_1, T_2, T_3, T_4$$. Do $$A$$ không thể là đỉnh chung của tất cả các tam giác (theo giả thiết của bài ra) nên phải tồn tại một tam giác, gọi là $$T_0$$, không nhận $$A$$ làm đỉnh. Theo giả thiết của bài ra, $$T_0$$ phải có chung đúng một đỉnh với mỗi tam giác trong số 4 tam giác nói trên và với $$i \neq j$$, đỉnh chung của $$T_0$$ với $$T_i$$ khác đỉnh chung của $$T_0$$ với $$T_j$$. Do đó, $$T_0$$ phải có ít nhất 4 đỉnh. Điều vô lý này chứng tỏ giả sử ban đầu là sai. Nhận xét được chứng minh.

Từ Nhận xét trên, nhận thấy ta phải có $$n \le 7$$. Thật vậy, giả sử ngược lại, $$n \ge 8$$. Xét một tam giác bất kì, gọi là $$T$$. Theo giả thiết của bài ra, $$T$$ có một đỉnh chung với mỗi tam giác trong số $$n - 1 \ge 7$$ tam giác còn lại. Từ đó, do $$T$$ chỉ có 3 đỉnh nên theo nguyên lí Dirichlet phải có ít nhất một đỉnh là đỉnh chung của $$T$$ với ít nhất 3 tam giác khác. Như vậy, tồn tại một điểm là đỉnh chung của ít nhất 4 tam giác; mâu thuẫn với Nhận xét nêu trên. Điều này cho thấy phải có $$n \le 7$$.

Với $$n = 7$$, ta có 7 tam giác $$ABC, ADE, AFG, BDF, CDG, BEG, CEF$$ thỏa mãn các điều kiện đề bài. Vậy, số tối đa các tam giác có thể vẽ là 7.

*Nguyễn Khắc Minh*

---

**P34.** Cho $$a, b, c, d$$ là các số thực dương, có tổng bằng 4. Chứng minh rằng

$$\frac{1}{ab} + \frac{1}{cd} \ge \frac{a^2 + b^2 + c^2 + d^2}{2}.$$

Hỏi đẳng thức xảy ra khi và chỉ khi nào?

**Lời giải.**

*Cách 1 (dựa theo lời giải của bạn Phạm Thọ Hải Minh, sinh viên năm thứ 2, lớp K65TN, khoa Toán-Tin, trường ĐHSP Hà Nội).*

Do các cặp $$(a, b)$$ và $$(c, d)$$ có vai trò như nhau nên không mất tổng quát, có thể giả sử $$a + b \le c + d$$. Khi đó, $$a + b \le \frac{a + b + c + d}{2} = 2$$. Từ đó, do $$a, b > 0$$ nên $$2\sqrt{ab} \le a + b \le 2$$. Suy ra $$ab \le 1$$.

Kí hiệu (1) là bất đẳng thức cần chứng minh của đề bài, ta có

$$(1) \Leftrightarrow \frac{1}{ab} + \frac{1}{cd} \ge \frac{(a + b + c + d)^2 - 2(a + b)(c + d) - 2(ab + cd)}{2}$$

$$\Leftrightarrow \frac{1}{ab} + \frac{1}{cd} \ge 8 - (a + b)(c + d) - (ab + cd)$$

$$\Leftrightarrow \frac{1}{ab} + \frac{1}{cd} + (a + b)(4 - a - b) + ab + cd \ge 8. \tag{2}$$

Do $$c, d > 0$$ nên $$\frac{1}{cd} + cd \ge 2$$. Do đó, để chứng minh (2), ta sẽ chứng minh

$$\frac{1}{ab} + (a + b)(4 - a - b) + ab \ge 6. \tag{3}$$

Ta có Nhận xét đơn giản sau:

*Nhận xét.* Nếu $$0 < y \le x \le 1$$ thì $$y + \frac{1}{y} \ge x + \frac{1}{x}$$. (4)

Thật vậy, ta có $$(4) \Leftrightarrow \frac{(xy - 1)(y - x)}{xy} \ge 0$$ và bất đẳng thức sau là một bất đẳng thức đúng.

Do $$0 < ab \le \left(\frac{a + b}{2}\right)^2 \le 1$$ nên áp dụng (4), ta được

$$ab + \frac{1}{ab} \ge \frac{(a + b)^2}{4} + \frac{4}{(a + b)^2}.$$

Do vậy, để chứng minh (3), ta sẽ chứng minh

$$\frac{(a + b)^2}{4} + \frac{4}{(a + b)^2} + (a + b)(4 - a - b) \ge 6. \tag{5}$$

Đặt $$a + b = 2t$$, $$0 < t \le 1$$. Khi đó, (5) được viết lại thành

$$t^2 + \frac{1}{t^2} + 2t(4 - 2t) \ge 6. \tag{6}$$

Ta có $$(6) \Leftrightarrow (t - 1)^3(3t + 1) \le 0$$. (7)

(7) là bất đẳng thức đúng, do $$0 < t \le 1$$. Vì thế, (6) được chứng minh. Do đó, bất đẳng thức của đề bài được chứng minh.

Theo dõi các đánh giá trong chứng minh trên, ta thấy dấu bằng ở (1) xảy ra khi và chỉ khi

$$cd = 1, \quad a = b, \quad \text{và} \quad 1 = t = \frac{a + b}{2}.$$

Từ đó, kết hợp với điều kiện $$a + b + c + d = 4$$, dễ dàng giải ra $$a = b = c = d = 1$$.

*Cách 2 (của người chấm bài).*

Không mất tổng quát, giả sử $$a + b \le c + d$$. Khi đó, $$a + b \le 2$$ và $$ab \le \left(\frac{a + b}{2}\right)^2 \le 1$$.

Viết lại bất đẳng thức của đề bài dưới dạng

$$\frac{1}{ab} + ab + \frac{1}{cd} + cd \ge \frac{(a + b)^2 + (c + d)^2}{2}. \tag{1}$$

Ta có:

$$(1) \Leftrightarrow \frac{1}{ab} + ab - 2 + \frac{1}{cd} + cd - 2 \ge \frac{(4 - a - b)^2 + (a + b)^2}{2} - 4$$

$$\Leftrightarrow \left(\frac{1}{\sqrt{ab}} - \sqrt{ab}\right)^2 + \left(\frac{1}{\sqrt{cd}} - \sqrt{cd}\right)^2 \ge (2 - a - b)^2. \tag{2}$$

Vì $$\left(\frac{1}{\sqrt{cd}} - \sqrt{cd}\right)^2 \ge 0$$ nên để chứng minh (2), ta sẽ chứng minh

$$\left(\frac{1}{\sqrt{ab}} - \sqrt{ab}\right)^2 \ge (2 - a - b)^2. \tag{3}$$

Vì $$a + b \le 2$$ và $$\frac{1}{\sqrt{ab}} \ge \sqrt{ab}$$ nên

$$(3) \Leftrightarrow \frac{1}{\sqrt{ab}} - \sqrt{ab} \ge 2 - a - b \Leftrightarrow \frac{1}{\sqrt{ab}} + \sqrt{ab} - 2\sqrt{ab} \ge 2 - (a + b).$$

Bất đẳng thức cuối cùng là hiển nhiên do $$\frac{1}{\sqrt{ab}} + \sqrt{ab} \ge 2$$ và $$-2\sqrt{ab} \ge -(a + b)$$. Vì vậy, (3) được chứng minh và do đó (1) được chứng minh. Dấu bằng ở (1) xảy ra khi và chỉ khi $$ab = 1, a = b$$ và $$cd = 1$$. Kết hợp với $$a + b + c + d = 4$$, ta được $$a = b = c = d = 1$$.

*Trần Nam Dũng*

---

**P35.** Tìm tất cả các hàm số $$f$$ xác định, liên tục trên tập số thực $$\mathbb{R}$$, lấy giá trị trên $$\mathbb{R}$$ và thỏa mãn điều kiện

$$f(x + f(y + z + t)) + f(y + f(z + t + x)) + f(z + f(t + x + y)) + f(t + f(x + y + z)) = 0$$

với mọi $$x, y, z, t$$ thuộc $$\mathbb{R}$$.

**Lời giải** *(của tác giả bài toán).*

Kí hiệu (1) là hệ thức hàm đã cho trong đề bài. Giả sử $$f$$ là hàm số thỏa mãn các điều kiện của đề bài.

Trong (1), thay $$x = y = z = t = \frac{r}{3}$$, ta được:

$$f\left(\frac{r}{3} + f(r)\right) = 0 \tag{2}$$

với mọi $$r$$ thuộc $$\mathbb{R}$$.

Bằng quy nạp theo $$n \in \mathbb{N}^*$$, ta có

$$f\left(\frac{r}{3^n} + \frac{f(r)}{3^{n-1}}\right) = 0 \tag{3}$$

với mọi $$r$$ thuộc $$\mathbb{R}$$. Thật vậy, với $$n = 1$$ là (2); giả sử đúng với $$n$$, thay $$r$$ bởi $$\frac{r}{3} + f(r)$$ vào (3) và dùng (2) ta được

$$f\left(\frac{r}{3^{n+1}} + \frac{f(r)}{3^n}\right) = 0.$$

Từ (3), cho $$n \to +\infty$$, do $$f$$ là hàm liên tục trên $$\mathbb{R}$$ nên $$f(0) = 0$$.

Dễ thấy, hàm số $$f(x) \equiv 0$$ thỏa mãn các điều kiện của đề bài.

Tiếp theo, giả sử tồn tại $$r_0 \in \mathbb{R}$$ sao cho $$f(r_0) \neq 0$$. Trong (1), thay $$x = -2r$$ và $$y = z = t = r$$, ta được

$$f(3f(r) - 2r) = -3f(r) \tag{4}$$

với mọi $$r$$ thuộc $$\mathbb{R}$$. Xét dãy số $$(x_n)_{n \ge 1}$$, xác định bởi: $$x_1 = r_0$$ và $$x_{n+1} = 3f(x_n) - 2x_n$$ với mọi $$n \ge 1$$. Dựa vào (4), bằng quy nạp theo $$n$$, dễ dàng chứng minh được:

$$f(x_n) = (-3)^{n-1} \cdot f(r_0)$$

với mọi $$n \in \mathbb{N}^*$$. Suy ra:
- Nếu $$f(r_0) > 0$$ thì $$\lim_{n \to +\infty} f(x_{2n}) = -\infty$$ và $$\lim_{n \to +\infty} f(x_{2n+1}) = +\infty$$.
- Nếu $$f(r_0) < 0$$ thì $$\lim_{n \to +\infty} f(x_{2n}) = +\infty$$ và $$\lim_{n \to +\infty} f(x_{2n+1}) = -\infty$$.

Vì thế, do $$f$$ là hàm liên tục trên $$\mathbb{R}$$ nên tập giá trị của $$f$$ là $$\mathbb{R}$$. Do đó, $$f$$ là toàn ánh từ $$\mathbb{R}$$ đến $$\mathbb{R}$$.

Trong (1), thay $$y = z = t = 0$$, ta được

$$f(x) + 3f(f(x)) = 0, \quad \text{hay} \quad f(f(x)) = -\frac{f(x)}{3}, \tag{5}$$

với mọi $$x$$ thuộc $$\mathbb{R}$$. Từ đó, do (5) và $$f$$ toàn ánh, ta có $$f(x) = -\frac{x}{3}$$ với mọi $$x$$ thuộc $$\mathbb{R}$$. Dễ thấy hàm số này thỏa mãn các điều kiện của đề bài.

Vậy, tóm lại, $$f(x) \equiv 0$$ và $$f(x) = -\frac{x}{3}$$ là tất cả các hàm số cần tìm theo yêu cầu của đề bài.

*Võ Quốc Bá Cẩn*

---

**P36.** Cho số nguyên dương $$n$$. Chứng minh rằng tồn tại các số tự nhiên $$a, b$$ sao cho $$0 < b \le \sqrt{n} + 1$$ và $$\sqrt{n} \le \frac{a}{b} \le \sqrt{n + 1}$$.

**Lời giải** *(của tác giả bài toán).*

Gọi $$m$$ là số nguyên dương sao cho $$m^2 \le n < (m + 1)^2$$. Dễ thấy, có duy nhất số $$m$$ như vậy. Đặt $$s = n - m^2$$; ta có $$s$$ là số tự nhiên và $$0 \le s \le 2m$$.

Xét hai trường hợp sau:

- *Trường hợp 1:* $$s$$ là số chẵn. Ta có:

$$n = m^2 + s \le m^2 + s + \frac{s^2}{(2m)^2} \le m^2 + s + 1 = n + 1.$$

Suy ra $$\sqrt{n} \le m + \frac{s}{2m} \le \sqrt{n + 1}$$. Do đó, các số tự nhiên $$a = m^2 + \frac{s}{2}$$ và $$b = m$$ thỏa mãn yêu cầu đề bài.

- *Trường hợp 2:* $$s$$ là số lẻ. Ta có

$$n = m^2 + s = (m + 1)^2 - (2m + 1 - s) \le (m + 1)^2 - (2m + 1 - s) + \left(\frac{2m + 1 - s}{2(m + 1)}\right)^2$$

$$\le (m + 1)^2 - (2m + 1 - s) + 1 = n + 1.$$

Suy ra $$\sqrt{n} \le m + 1 - \frac{2m + 1 - s}{2(m + 1)} \le \sqrt{n + 1}$$. Do đó, các số tự nhiên $$a = (m + 1)^2 - m + \frac{s - 1}{2}$$ và $$b = m + 1$$ thỏa mãn yêu cầu đề bài.

*Nguyễn Khắc Minh*

---

**P37.** Cho dãy số thực $$(x_n)_{n \ge 1}$$ được xác định như sau: $$x_1 = 1$$ và $$x_n = x_{n-1} + \frac{1}{2x_{n-1}}$$ với mọi $$n \ge 2$$. Tính $$[x_{2017}]$$ ($$[x]$$ kí hiệu phần nguyên của số thực $$x$$).

**Lời giải** *(dựa theo lời giải của bạn Nguyễn Hữu Thắng, lớp 11A1, trường THPT chuyên Phan Bội Châu, Nghệ An).*

Với mọi $$k \ge 2$$, từ công thức xác định dãy số đã cho, ta thấy

$$x_k^2 - x_{k-1}^2 = \left(x_{k-1} + \frac{1}{2x_{k-1}}\right)^2 - x_{k-1}^2 = 1 + \frac{1}{4x_{k-1}^2}. \tag{1}$$

Vì thế

$$x_n^2 = x_1^2 + \sum_{k=2}^{n} (x_k^2 - x_{k-1}^2) \ge x_1^2 + \sum_{k=2}^{n} 1 = n \tag{2}$$

với mọi $$n \ge 2$$. Với mỗi $$n \ge 1$$, đặt $$H_n = \sum_{i=1}^{n} \frac{1}{i}$$; từ (1) và (2) suy ra

$$x_n^2 = x_1^2 + \sum_{k=2}^{n} (x_k^2 - x_{k-1}^2) \le x_1^2 + \sum_{k=2}^{n} \left(1 + \frac{1}{4(k - 1)}\right) = n + \frac{1}{4} H_{n-1} \tag{3}$$

với mọi $$n \ge 2$$. Tiếp theo, ta chứng minh Bổ đề sau:

**Bổ đề.** $$H_n \le 1 + \ln n$$ với mọi $$n \ge 1$$.

*Chứng minh.* Xét hàm số $$f(x) = \ln(x + 1) - \ln x - \frac{1}{x + 1}$$ trên $$(0; +\infty)$$. Ta có

$$f'(x) = \frac{1}{x + 1} - \frac{1}{x} + \frac{1}{(x + 1)^2} = \frac{-1}{x(x + 1)^2} < 0 \quad \forall x \in (0; +\infty).$$

Do đó, $$f$$ nghịch biến trên $$(0; +\infty)$$. Mà $$\lim_{x \to +\infty} f(x) = 0$$ nên suy ra $$f(x) > 0$$ $$\forall x \in (0; +\infty)$$; tức là

$$\frac{1}{x + 1} < \ln(x + 1) - \ln x \quad \forall x \in (0; +\infty). \tag{4}$$

Với $$n = 1$$ bất đẳng thức hiển nhiên đúng. Với $$n \ge 2$$, theo (4), ta có

$$H_n = 1 + \sum_{i=1}^{n-1} \frac{1}{i + 1} < 1 + \sum_{i=1}^{n-1} (\ln(i + 1) - \ln i) = 1 + \ln n.$$

Bổ đề được chứng minh.

Theo Bổ đề, từ (3) ta có

$$x_n^2 \le n + \frac{1}{4}(1 + \ln(n - 1)) \tag{5}$$

với mọi $$n \ge 2$$. Dễ thấy $$x_n > 0$$ $$\forall n \in \mathbb{N}^*$$. Do đó, từ (2) và (5) suy ra

$$\sqrt{n} \le x_n \le \frac{1}{2}\sqrt{4n + 1 + \ln(n - 1)} \quad \forall n \ge 2.$$

Vì thế,

$$\sqrt{2017} \le x_{2017} \le \frac{1}{2}\sqrt{8069 + \ln 2016}. \tag{6}$$

Do $$44^2 = 1936 < 2017$$ nên $$44 < \sqrt{2017}$$. (7)

Do $$e^{31} > 2^{31} > 2016$$ nên $$\ln 2016 < 31$$, hay $$8069 + \ln 2016 < 90^2$$. Do đó, $$\frac{1}{2}\sqrt{8069 + \ln 2016} < 45$$. (8)

Từ (6), (7) và (8), suy ra $$[x_{2017}] = 44$$.

*Nguyễn Duy Thái Sơn*

---

**P38.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. Gọi $$D$$ là hình chiếu vuông góc của $$A$$ trên $$BC$$. Các điểm $$E, F$$ di động trên $$(O)$$ sao cho $$EF \parallel BC$$. $$M, N$$ theo thứ tự là hình chiếu vuông góc của $$B, C$$ trên $$AE$$. $$P, Q$$ theo thứ tự là hình chiếu vuông góc của $$B, C$$ trên $$AF$$. Chứng minh rằng tâm vị tự ngoài và tâm vị tự trong của các đường tròn $$(DMQ)$$ và $$(DNP)$$ là các điểm cố định.

**Lời giải** *(của tác giả bài toán).*

Trước hết, ta chứng minh Bổ đề sau:

**Bổ đề.** Cho tam giác $$ABC$$ nội tiếp đường tròn $$(O)$$. $$F$$ là một điểm bất kì trên $$(O)$$. $$D$$ là hình chiếu vuông góc của $$A$$ trên $$BC$$. $$P, Q$$ theo thứ tự là hình chiếu vuông góc của $$B, C$$ trên $$AF$$. Khi đó tâm đường tròn $$(DPQ)$$ thuộc đường tròn Euler của tam giác $$ABC$$.

![Hình vẽ bổ đề P38](/public/pi/tap1-so06/figures/thach-thuc-p38-lema.svg)

*Chứng minh.* Gọi $$T$$ là tâm đường tròn $$(DPQ)$$; $$X, Y, Z$$ theo thứ tự là trung điểm của $$BC, CA, AB$$. Dễ thấy $$TD = TQ, YD = YQ$$ và $$TD = TP, ZD = ZP$$. Do đó $$TY \perp DQ$$ và $$TZ \perp DP$$.

Từ đó, chú ý rằng mỗi bộ bốn điểm $$(A, C, D, Q)$$, $$(A, B, D, P)$$ đều là bộ 4 điểm cùng thuộc một đường tròn, $$XY \parallel AB$$ và $$XZ \parallel AC$$, ta có

$$(TY, TZ) \equiv (DQ, DP) \equiv (DQ, AQ) + (AP, DP)$$

$$\equiv (DC, AC) + (AB, DB) \equiv (AB, AC) \equiv (XY, XZ) \pmod{\pi}.$$

Do đó, $$T$$ thuộc đường tròn $$(XYZ)$$ - đường tròn Euler của tam giác $$ABC$$. Bổ đề được chứng minh.

Trở lại bài toán. Có hai trường hợp xảy ra.

*Trường hợp 1:* $$AB \neq AC$$.

![Hình vẽ P38 trường hợp 1](/public/pi/tap1-so06/figures/thach-thuc-p38-th1.svg)

Gọi $$D$$ là hình chiếu vuông góc của $$A$$ trên $$BC$$; $$X, Y, Z, U, V$$ theo thứ tự là trung điểm của $$BC, CA, AB, MN, PQ$$; $$W, W'$$ và $$R, R'$$ theo thứ tự là tâm và bán kính của các đường tròn $$(DMQ), (DNP)$$; $$K, K'$$ là các giao điểm của $$OX$$ và $$(O)$$; $$H$$ là trực tâm của tam giác $$ABC$$; $$S, S'$$ theo thứ tự là giao điểm của $$WW'$$ và $$HK, HK'$$; $$T$$ là tâm của đường tròn $$(DPQ)$$.

Dễ thấy, mỗi bộ năm điểm $$(A, B, M, P, D)$$, $$(A, C, N, Q, D)$$ đều là bộ 5 điểm cùng thuộc một đường tròn và các tam giác $$ABM, ACQ$$ đồng dạng ngược hướng. (1)

Suy ra

$$(PM, PQ) \equiv (PM, PA) \equiv (BM, BA) \equiv (CA, CQ) \equiv (NA, NQ) \equiv (NM, NQ) \pmod{\pi}.$$

Do đó, bốn điểm $$M, N, P, Q$$ cùng thuộc một đường tròn.

Vì $$BM \perp AE, CN \perp AE$$ và $$X, U$$ theo thứ tự là trung điểm của $$BC, MN$$ nên $$BM \parallel CN$$ và $$\frac{\overline{XB}}{\overline{XC}} = -1 = \frac{\overline{UM}}{\overline{UN}}$$. Do đó, theo định lí Thales đảo, $$XU \parallel BM \parallel CN$$. Mà $$CN \perp MN$$ nên $$XU \perp MN$$. Do đó, $$XU$$ là trung trực của $$MN$$. Bằng cách tương tự, ta cũng chứng minh được $$XV$$ là trung trực của $$PQ$$. Vì vậy, $$X$$ là tâm của đường tròn $$(MNPQ)$$. (2)

Từ (1) và (2) suy ra

$$(XM, XQ) \equiv (\overrightarrow{XM}, \overrightarrow{XQ}) \equiv \frac{1}{2}(\overrightarrow{XM}, \overrightarrow{XQ}) + \frac{1}{2}(\overrightarrow{XM}, \overrightarrow{XQ})$$

$$\equiv (PM, PQ) + (NM, NQ) \equiv (PM, PA) + (NA, NQ) \equiv (DM, DA) + (DA, DQ) \equiv (DM, DQ) \pmod{\pi}.$$

Do đó, $$X$$ thuộc đường tròn $$(DMQ)$$. Bằng cách tương tự, ta cũng có $$X$$ thuộc đường tròn $$(DNP)$$. Suy ra $$WW'$$ là trung trực của $$DX$$. (3)

Từ (3), chú ý rằng $$WW' \parallel KK'$$, suy ra $$S, S'$$ theo thứ tự là trung điểm của $$HK, HK'$$. (4)

Do $$H$$ là trực tâm của tam giác $$ABC$$ và đường tròn $$(XYZ)$$ là đường tròn Euler của tam giác đó nên $$(XYZ)$$ là ảnh của $$(O)$$ qua phép vị tự tâm $$H$$, tỉ số $$\frac{1}{2}$$. Vì thế, từ (4) suy ra $$S, S'$$ thuộc đường tròn $$(XYZ)$$. (5)

Từ (3) và (5) suy ra $$SS'$$ là đường kính của đường tròn $$(XYZ)$$. Theo Bổ đề, $$T$$ thuộc đường tròn $$(XYZ)$$. Dễ thấy, $$D$$ thuộc đường tròn $$(XYZ)$$. Do vậy $$TS, TS'$$ là phân giác của các góc tạo bởi $$TY$$ và $$TZ$$; $$DS \perp DS'$$. (6)

Dễ thấy, $$Y$$ là tâm của đường tròn $$(DQAC)$$. Từ đó, chú ý rằng $$T, W'$$ theo thứ tự là tâm của các đường tròn $$(DQP)$$ và $$(DQM)$$, suy ra $$Y, T, W'$$ thẳng hàng. Tương tự, $$Z, T, W$$ thẳng hàng. Vì vậy, chú ý tới (6), ta có

$$D(SS'WW') = (SS'WW') = T(SS'WW') = T(SS'XY) = -1.$$

Từ đó, lại chú ý tới (6), suy ra $$DS, DS'$$ là phân giác của các góc tạo bởi $$DW$$ và $$DW'$$. Do đó, theo tính chất đường phân giác, ta có

$$\frac{\overline{SW}}{\overline{SW'}} = \frac{DW}{DW'} = \frac{R}{R'} \quad \text{và} \quad \frac{\overline{S'W}}{\overline{S'W'}} = -\frac{DW}{DW'} = -\frac{R}{R'}. \tag{7}$$

Do vậy, $$TS, TS'$$ là các đường phân giác của các góc tạo bởi các đường thẳng $$TW'$$ và $$TW$$. Từ đó, chú ý rằng $$S, S', W, W'$$ thẳng hàng, suy ra $$(SS'WW') = -1$$. (8)

Từ (7) và (8), suy ra $$S$$ là tâm vị tự ngoài của các đường tròn $$(DMQ)$$ và $$(DNP)$$, $$S'$$ là tâm vị tự trong của hai đường tròn đó. Mà $$S$$ và $$S'$$ là các điểm cố định nên ta có điều phải chứng minh.

*Trường hợp 2:* $$AB = AC$$.

![Hình vẽ P38 trường hợp 2](/public/pi/tap1-so06/figures/thach-thuc-p38-th2.svg)

Gọi $$X, Y, Z$$ theo thứ tự là trung điểm của $$BC, CA, AB$$ (chú ý $$X \equiv D$$); $$W, W'$$ theo thứ tự là tâm của các đường tròn $$(DMQ), (DNP)$$; $$S, S'$$ là các giao điểm của $$AD$$ và đường tròn $$(XYZ)$$ (chú ý $$S' \equiv D \equiv X$$); $$T$$ là tâm của đường tròn $$(DPQ)$$.

Dễ thấy, các đường tròn $$(DMQ)$$ và $$(DNP)$$ tiếp xúc trong với nhau tại $$S'$$. Do đó, tâm vị tự trong của các đường tròn $$(DMQ)$$ và $$(DNP)$$ là điểm cố định $$S'$$. (7)

Hiển nhiên, $$SS'$$ là đường kính của đường tròn $$(XYZ)$$. Vì vậy, $$TS, TS'$$ là các đường phân giác của các góc tạo bởi các đường thẳng $$TY$$ và $$TZ$$. Tương tự như trường hợp 1, $$D, T$$ thuộc đường tròn $$(XYZ)$$ và mỗi bộ ba điểm $$(Y, T, W'), (Z, T, W)$$ là một bộ 3 điểm thẳng hàng. Suy ra $$S, S'$$ tương ứng là tâm vị tự ngoài và tâm vị tự trong của hai đường tròn $$(DMQ)$$ và $$(DNP)$$, đều là điểm cố định.

*Nguyễn Minh Hà*

---

**P39.** Kí hiệu $$S$$ là tập hợp gồm 2017 số nguyên dương đầu tiên. Hỏi có nhiều nhất bao nhiêu phần tử của $$S$$ là những số hạng của cùng một cấp số nhân tăng, có các số hạng là số thực và công bội lớn hơn 1?

**Lời giải** *(dựa theo lời giải của bạn Trịnh Khánh Hiệp, lớp 11 Toán, trường THPT chuyên Trần Phú, Tp. Hải Phòng).*

Với $$n$$ là số nguyên dương và $$p$$ là số nguyên tố, ta kí hiệu $$v_p(n)$$ là số lớn nhất trong các số tự nhiên $$k$$ mà $$p^k \mid n$$. Dễ thấy

$$v_p(mn) = v_p(m) + v_p(n),$$

với mọi số nguyên dương $$m, n$$ và với mọi số nguyên tố $$p$$.

Giả sử $$x_1 < x_2 < \dots < x_n$$ là các số nguyên dương vừa thuộc $$S$$ vừa là các số hạng của một cấp số nhân tăng, có công bội $$q > 1$$. Vì $$1, 2, 4, 8, 16 \in S$$ và $$1, 2, 4, 8, 16$$ cũng là các số hạng của một cấp số nhân tăng có công bội lớn hơn 1 nên có thể giả sử $$n \ge 5$$.

Vì $$x_1 < x_2 < \dots < x_n$$ là các số hạng của một cấp số nhân tăng với công bội $$q$$ nên tồn tại các số nguyên dương $$a_1, a_2, \dots, a_{n-1}$$ sao cho $$x_{i+1} = x_i \cdot q^{a_i}$$ với mọi $$i = \overline{1, n - 1}$$ hay $$\frac{x_{i+1}}{x_i} = q^{a_i}$$ với mọi $$i = \overline{1, n - 1}$$. Suy ra, với mỗi $$i = 1, 2, \dots, n - 2$$, ta có

$$\left(\frac{x_{i+1}}{x_i}\right)^{a_{i+1}} = q^{a_i \cdot a_{i+1}} = \left(\frac{x_{i+2}}{x_{i+1}}\right)^{a_i}.$$

Do đó,

$$x_i^{a_{i+1}} \cdot x_{i+2}^{a_i} = x_{i+1}^{a_i + a_{i+1}}$$

với mỗi $$i = 1, 2, \dots, n - 2$$. Vì vậy, với $$p$$ là số nguyên tố tùy ý, ta có

$$(a_i + a_{i+1}) v_p(x_{i+1}) = a_{i+1} v_p(x_i) + a_i v_p(x_{i+2})$$

với mỗi $$i = 1, 2, \dots, n - 2$$. Suy ra, với $$p$$ là số nguyên tố tùy ý, ta có

$$v_p(x_i) < v_p(x_{i+1}) \Leftrightarrow v_p(x_{i+1}) < v_p(x_{i+2})$$

với mọi $$i = \overline{1, n - 2}$$. Dễ thấy, tồn tại số nguyên tố $$p$$ sao cho $$v_p(x_1) < v_p(x_2)$$ (vì nếu ngược lại, $$v_p(x_1) \ge v_p(x_2)$$ với mọi $$p$$ nguyên tố thì $$x_2 \mid x_1$$, trái với giả thiết $$x_1 < x_2$$).

Từ đó, suy ra tồn tại số nguyên tố $$p$$ sao cho

$$v_p(x_1) < v_p(x_2) < \dots < v_p(x_n).$$

Do đó, $$v_p(x_n) \ge n - 1$$. Suy ra $$p^{n-1} \mid x_n$$. Mà $$x_n \le 2017$$ nên $$p^{n-1} \le 2017$$. Vì thế, $$2^{n-1} \le 2017$$. Suy ra, $$n \le 11$$.

Dễ thấy, $$1, 2, 2^2, 2^3, \dots, 2^{10} \in S$$ và các số đó lập thành một cấp số nhân tăng, có công bội lớn hơn 1. Vậy, có tối đa 11 phần tử thuộc $$S$$ là các số hạng của một cấp số nhân tăng, có công bội lớn hơn 1.

*Hà Duy Hưng*

---

**P40.** Chuẩn bị cho buổi giao lưu của Pi với các bạn học sinh Tiểu học yêu Toán, cô Lê Hương được giao nhiệm vụ chia 500 thanh chocolate (sô-cô-la) thành các gói sao cho mỗi gói đều có một số lẻ thanh; cô Cẩm Thơ được giao nhiệm vụ chia 500 cái kẹo mút thành các gói sao cho không có 2 gói nào có số kẹo bằng nhau. Kí hiệu $$s$$ và $$t$$ tương ứng là số cách mà cô Lê Hương và cô Cẩm Thơ có thể thực hiện. Hãy so sánh $$s$$ và $$t$$.

**Lời giải** *(dựa theo cách giải của bạn Trịnh Khánh Hiệp, lớp 11 Toán, trường THPT chuyên Trần Phú, Tp. Hải Phòng).*

Nhận thấy:
- Mỗi cách chia chocolate của cô Lê Hương là một cách phân tích 500 thành tổng của các số nguyên dương lẻ.
- Mỗi cách chia kẹo mút của cô Cẩm Thơ là một cách phân tích 500 thành tổng của các số nguyên dương đôi một khác nhau.

Như vậy:
- $$s$$ chính là số phần tử của tập $$S$$ gồm tất cả các cách phân tích 500 thành tổng của các số nguyên dương lẻ;
- $$t$$ chính là số phần tử của tập $$T$$ gồm tất cả các cách phân tích 500 thành tổng của các số nguyên dương đôi một khác nhau.

Ta sẽ so sánh $$s$$ và $$t$$ nhờ việc xây dựng một ánh xạ thích hợp từ $$T$$ đến $$S$$.

Xét $$a$$ tùy ý thuộc $$T$$ và giả sử $$a$$ là cách phân tích 500 thành tổng của $$m \ge 1$$ số nguyên dương đôi một khác nhau $$a_1, a_2, \dots, a_m$$.

Với mỗi $$i = \overline{1, m}$$, $$a_i$$ có duy nhất biểu diễn dạng $$a_i = 2^{n_i} \cdot b_i$$ ($$*$$) trong đó $$b_i$$ là một số nguyên dương lẻ và $$n_i$$ là một số tự nhiên. Vì thế, trong cách phân tích $$a$$, khi thay mỗi $$a_i$$ bởi tổng của $$2^{n_i}$$ số nguyên dương lẻ $$b_i$$, ta sẽ có một cách phân tích (gọi là $$b$$) 500 thành tổng của các số nguyên dương lẻ; nói cách khác, ta sẽ có một cách phân tích $$b$$ thuộc tập $$S$$. Hơn nữa, do tính duy nhất của biểu diễn ($$*$$) nên cách phân tích $$b$$ được xác định như trên là duy nhất.

Do đó, phép đặt tương ứng mỗi cách phân tích $$a$$ thuộc $$T$$ với cách phân tích $$b$$ được xác định như trên xác lập một ánh xạ, gọi là $$f$$, từ $$T$$ đến $$S$$.

Xét $$b = f(a)$$ với $$a \in T$$. Giả sử $$b$$ là cách phân tích 500 thành tổng của $$m_1$$ số nguyên dương lẻ $$b_1$$, $$m_2$$ số nguyên dương lẻ $$b_2$$, ..., $$m_k$$ số nguyên dương lẻ $$b_k$$. Khi đó, từ cách xác định $$b$$, dễ thấy, mỗi $$m_i$$, $$i = \overline{1, k}$$, là một tổng các lũy thừa của 2. Từ đó, do tính duy nhất của biểu diễn dạng ($$*$$) và tính duy nhất của biểu diễn trong hệ nhị phân của các số nguyên dương, dễ dàng suy ra, nếu $$a$$ và $$a'$$ là hai phần tử khác nhau thuộc $$T$$ thì $$f(a)$$ và $$f(a')$$ là hai phần tử khác nhau thuộc $$S$$. Điều này cho thấy $$f$$ là đơn ánh. (1)

Tiếp theo, ta sẽ chứng minh $$f$$ là toàn ánh. Xét phần tử $$b$$ tùy ý thuộc $$S$$ và giả sử $$b$$ là cách phân tích 500 thành tổng của $$m_1$$ số nguyên dương lẻ $$b_1$$, $$m_2$$ số nguyên dương lẻ $$b_2$$, ..., $$m_k$$ số nguyên dương lẻ $$b_k$$. Khi đó, ta có

$$500 = m_1 b_1 + m_2 b_2 + \dots + m_k b_k. \tag{2}$$

Biểu diễn $$m_1$$ trong hệ nhị phân:

$$m_1 = 2^{s_1} + 2^{s_2} + \dots + 2^{s_j},$$

trong đó, $$s_1, s_2, \dots, s_j$$ là các số tự nhiên đôi một khác nhau. Trong tổng (2), thay $$m_1 b_1$$ bởi tổng của các số $$2^{s_1} \cdot b_1, 2^{s_2} \cdot b_1, \dots, 2^{s_j} \cdot b_1$$. Làm tương tự như vậy đối với $$m_2 b_2, \dots, m_k b_k$$. Khi đó, dễ thấy, ta sẽ có một phân tích của 500 thành tổng của các số nguyên dương đôi một khác nhau; nghĩa là, ta sẽ có một phần tử của $$T$$. Hiển nhiên, $$b$$ là ảnh của phần tử này qua $$f$$. Như vậy, với mỗi phần tử $$b \in S$$, luôn tồn tại phần tử $$a \in T$$ sao cho $$f(a) = b$$. Do đó, $$f$$ là toàn ánh. (3)

Từ (1) và (3), suy ra $$f$$ là song ánh. Vì thế, $$s = t$$.

*Nguyễn Khắc Minh*
