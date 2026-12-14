---
layout: pi_article
issue_slug: "tap4-so05"
volume: 4
issue: 5
year: 2020
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "18-33"
lang: vi
permalink: /pi/tap4-so05/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

## P358

Trong mặt phẳng, cho 2019 điểm phân biệt, trong đó không có ba điểm nào thẳng hàng. Chứng minh rằng tồn tại ba điểm trong chúng tạo thành một tam giác, mà trực tâm của nó không trùng với điểm nào trong số 2016 điểm còn lại.

### Lời giải 1 *(phỏng theo ý tưởng giải của một bạn học sinh cấp THPT)*

- Nếu trong 2019 điểm đã cho, tồn tại ba điểm là ba đỉnh của một tam giác vuông, thì điều phải chứng minh là hiển nhiên.
- Xét trường hợp, trong 2019 điểm đã cho, không tồn tại ba điểm là ba đỉnh của một tam giác vuông.

Ta sẽ chứng minh khẳng định của bài ra bằng phương pháp phản chứng, trong trường hợp này.

Giả sử phản chứng, bất kỳ ba điểm nào, trong số 2019 điểm đã cho cũng là ba đỉnh của một tam giác, mà trực tâm của nó trùng với một trong số 2016 điểm còn lại.

Xét hai điểm $$X, Y$$ tùy ý, trong số 2019 điểm đã cho.

Vì ba điểm nào trong số 2019 điểm đã cho cũng không thẳng hàng và đồng thời, không phải là ba đỉnh của một tam giác vuông, nên từ giả sử phản chứng và tính duy nhất của trực tâm tam giác suy ra, với mỗi điểm $$P$$ trong 2017 điểm còn lại ($$P \neq X, Y$$), có duy nhất điểm $$Q$$, khác $$X, Y, P$$, trong số 2016 điểm còn lại, sao cho $$Q$$ là trực tâm của tam giác $$PXY$$. Từ đây, do $$Q$$ là trực tâm tam giác $$PXY$$ nên $$P$$ là trực tâm tam giác $$QXY$$, suy ra 2017 điểm còn lại được phân chia thành các cặp điểm đôi một không có điểm chung, sao cho mỗi điểm trong cặp là trực tâm của tam giác tạo bởi $$X, Y$$ và điểm còn lại trong cặp đó. Do 2017 là số lẻ, nên giả sử phản chứng ở trên là sai. Vì thế, ta có điều phải chứng minh theo yêu cầu đề bài.

### Lời giải 2 *(của người chấm bài)*

- Nếu trong 2019 điểm đã cho, tồn tại ba điểm là ba đỉnh của một tam giác vuông, thì điều phải chứng minh là hiển nhiên.
- Xét trường hợp, trong 2019 điểm đã cho, không tồn tại ba điểm là ba đỉnh của một tam giác vuông.

Do tập điểm đã cho gồm hữu hạn điểm (2019 điểm) và không có ba điểm nào trong chúng thẳng hàng, nên tồn tại một đa giác lồi có tất cả các đỉnh đều là điểm thuộc tập đó và đồng thời, ngoại trừ các điểm là đỉnh của đa giác, mọi điểm còn lại, thuộc tập ấy, đều nằm bên trong đa giác đó.

Đặt tên cho đa giác lồi nói trên là $$\mathrm{H}$$; và gọi $$n$$ là số đỉnh của nó ($$n \ge 3$$). Do trong 2019 điểm đã cho, không có ba điểm nào là ba đỉnh của một tam giác vuông nên mỗi góc trong của $$\mathrm{H}$$ đều hoặc là góc nhọn, hoặc là góc tù.

Ta biết rằng, tổng các góc trong của $$\mathrm{H}$$ bằng $$(n - 2) \cdot 180^\circ$$. Vì thế, do với $$n \ge 4$$ ta có

$$(n - 2) \cdot 180^\circ \ge n \cdot 90^\circ, \qquad (1)$$

nên suy ra, nếu $$n \ge 4$$, sẽ tồn tại một góc trong của $$\mathrm{H}$$ là góc tù (vì nếu ngược lại, mọi góc trong của $$\mathrm{H}$$ đều là góc nhọn, thì tổng các góc trong của $$\mathrm{H}$$ sẽ nhỏ hơn $$n \cdot 90^\circ$$, mâu thuẫn với $$(1)$$). Nói một cách khác, nếu $$n \ge 4$$, sẽ tồn tại ba đỉnh liên tiếp, gọi là $$X, Y, Z$$, của $$\mathrm{H}$$, sao cho $$XYZ$$ là tam giác tù tại $$Y$$ (xem Hình 1).

![Hình 1 — P358](/public/pi/tap4-so05/figures/p358-hinh-1.svg)

Do tam giác $$XYZ$$ tù tại $$Y$$ nên trực tâm của nó nằm trên tia đối của tia $$YY_1$$, và do đó, nằm ngoài $$\mathrm{H}$$. Vì thế, trực tâm của $$XYZ$$ không trùng với bất kỳ điểm nào trong số 2016 điểm còn lại (thuộc tập gồm 2019 điểm đã cho). Nghĩa là, $$X, Y, Z$$ là ba điểm thỏa mãn yêu cầu đề bài.

Xét $$n = 3$$, tức $$\mathrm{H}$$ là một tam giác. Ký hiệu ba đỉnh của tam giác $$\mathrm{H}$$ bởi $$A, B, C$$.

Rõ ràng, nếu $$ABC$$ là tam giác tù thì trực tâm của nó nằm ngoài tam giác; và do đó, không trùng với bất kỳ điểm nào trong số 2016 điểm còn lại. Vì thế, $$A, B, C$$ sẽ là ba điểm thỏa mãn yêu cầu đề bài.

Xét trường hợp $$ABC$$ là tam giác nhọn. Trong số 2016 điểm còn lại, xét điểm $$M$$ tùy ý, không là trực tâm của tam giác $$ABC$$ (xem Hình 2).

![Hình 2 — P358](/public/pi/tap4-so05/figures/p358-hinh-2.svg)

Ta có:

$$(\angle BAC + \angle BMC) + (\angle ACB + \angle AMB) + (\angle CBA + \angle CMA) = 180^\circ + 360^\circ = 540^\circ.$$

Do đó, theo nguyên lý Dirichlet, phải có một trong ba tổng nằm trong dấu ngoặc đơn ở đẳng thức trên lớn hơn hoặc bằng $$180^\circ$$. Không mất tính tổng quát, giả sử

$$\angle BAC + \angle BMC \ge 180^\circ. \qquad (2)$$

Xét tam giác $$BMC$$, và gọi $$H$$ là trực tâm của nó. Do $$M$$ không là trực tâm của tam giác $$ABC$$ nên $$H \neq A$$.

Do đó, nếu $$H$$ nằm trong hoặc trên biên của tam giác $$ABC$$ (xem Hình 3), thì với lưu ý điểm đối xứng qua $$BC$$ của $$H$$ nằm trên đường tròn ngoại tiếp tam giác $$BMC$$, ta sẽ có:

$$180^\circ = \angle BHC + \angle BMC > \angle BAC + \angle BMC,$$

mâu thuẫn với $$(2)$$.

Vì thế, $$H$$ nằm ngoài tam giác $$ABC$$; và do đó, $$B, M, C$$ là ba điểm thỏa mãn yêu cầu đề bài.

![Hình 3 — P358](/public/pi/tap4-so05/figures/p358-hinh-3.svg)

Khẳng định của bài ra được chứng minh hoàn toàn.

### Bình luận và Nhận xét

1. Lời giải 1 là một lời giải đẹp, và cũng là lời giải chung cho tất cả các bài toán, nhận được từ bài đã ra bằng cách thay 2019 bởi một số tự nhiên *lẻ tùy ý lớn hơn 4*. Tuy nhiên, lời giải này sẽ “mất hiệu lực”, khi thay 2019 bởi một số tự nhiên chẵn lớn hơn 4. Lời giải 2 là lời giải chung cho tất cả các bài toán, nhận được từ bài đã ra bằng cách thay 2019 bởi một số tự nhiên tùy ý lớn hơn 4.
2. Bạn đọc hãy tự tìm ra cách dựng đa giác lồi $$\mathrm{H}$$, được đề cập ở Lời giải 2.
3. Với ý tưởng và phương pháp chứng minh của Lời giải 2, bạn đọc có thể chứng minh được khẳng định mạnh hơn: *Trong số $$n \ge 6$$ điểm đôi một phân biệt, và không có ba điểm nào thẳng hàng, cho trước, tồn tại ba điểm, tạo thành một tam giác mà trực tâm của nó không trùng với điểm nào trong số các điểm đã cho.*
4. Tòa soạn nhận được hai lời giải. Cả hai lời giải này đều có ý tưởng giải như ở Lời giải 1 nhưng quên đề cập trường hợp tồn tại ba điểm là ba đỉnh của một tam giác vuông.

*Nguyễn Khắc Minh*

---

## P370

Cho tam giác $$ABC$$ có $$\angle C < \angle B < \angle A$$. Trên phân giác trong của góc $$C$$, lần lượt lấy các điểm $$D, E$$ sao cho

$$\angle DAC = \angle EBC = \angle BCA.$$

Trên trung trực của $$AB$$, cùng phía với $$C$$ đối với đường thẳng $$AB$$, lấy điểm $$F$$ sao cho

$$\angle BFA = 3\angle BCA.$$

a) Chứng minh rằng tam giác $$FDE$$ cân.

b) Các đường tròn ngoại tiếp tam giác $$ACD$$ và tam giác $$BEF$$, tương ứng, cắt $$BC$$ ở $$I$$ ($$I \neq C$$) và $$L$$ ($$L \neq B$$). Các đường tròn ngoại tiếp tam giác $$BCE$$ và tam giác $$ADF$$, tương ứng, cắt $$AC$$ ở $$J$$ ($$J \neq C$$) và $$K$$ ($$K \neq A$$). Chứng minh rằng, các tứ giác $$ILFD, JKEF$$ là các tứ giác nội tiếp, và $$L, F, K$$ thẳng hàng.

c) Chứng minh rằng, các đường tròn ngoại tiếp tứ giác $$JKEF$$ và tứ giác $$ILFD$$ cắt nhau tại một điểm nằm trên $$CD$$.

### Lời giải *(của tác giả bài toán)*

a) Gọi $$P$$ là giao điểm thứ hai của $$CD$$ và $$(O)$$. Ta có, $$P$$ là điểm chính giữa cung $$\widehat{AB}$$ của $$(O)$$.

![Hình 1 — P370](/public/pi/tap4-so05/figures/p370-hinh-1.svg)

Do $$\angle C < \angle B < \angle A$$, nên $$D, E$$ nằm trong tam giác $$ABC$$, và $$D$$ nằm giữa $$C$$ và $$E$$; hơn nữa, $$F$$ nằm bên trong tam giác $$PBC$$. (Xem Hình 1.)

Vì $$F$$ nằm trên trung trực của $$AB$$, $$PA = PB$$, và $$\angle BFA = 3\angle BCA$$ nên

$$\angle PFB = \frac{1}{2}\angle AFB = \frac{3}{2}\angle BCA = \angle ECB + \angle EBC = \angle PEB.$$

Từ đó, do $$E, F$$ ở về cùng một phía của $$PB$$, suy ra $$PBFE$$ là tứ giác nội tiếp.

Bằng cách tương tự, ta cũng chứng minh được $$PADF$$ là tứ giác nội tiếp.

Vì thế, ta có:

$$\begin{aligned}
\angle FED &= \angle FBP \\
&= \left(90^\circ - \frac{3}{2}\angle BCA\right) + \frac{1}{2}\angle BCA \\
&= 90^\circ - \angle BCA; \\
\angle EDF &= \angle PDF \\
&= \angle PAF = \frac{1}{2}\angle BCA + \left(90^\circ - \frac{3}{2}\angle BCA\right) \\
&= 90^\circ - \angle BCA.
\end{aligned}$$

Từ đó suy ra, tam giác $$FDE$$ cân tại $$F$$. Hơn nữa, $$\angle DFE = 2\angle BCA$$.

b)

![Hình 2 — P370](/public/pi/tap4-so05/figures/p370-hinh-2.svg)

Ta có:

$$\begin{aligned}
\angle FKJ &= \angle FKD + \angle DKJ = \angle FPD + \angle DPA \\
&= (180^\circ - \angle FDP - \angle DFP) + \angle CPA \\
&= \left(180^\circ - (90^\circ - \angle BCA) - \left(2\angle BCA + \frac{1}{2}\angle BCA + \angle ABC - \angle BCA\right)\right) + \angle ABC \\
&= 90^\circ - \frac{1}{2}\angle BCA. \qquad (1)
\end{aligned}$$

Suy ra, $$FK \perp DE$$. $$\qquad (2)$$

Do $$BEJC$$ và $$FEPB$$ là các tứ giác nội tiếp, nên

$$\begin{aligned}
\angle FEJ &= \angle BEJ - \angle BEF \\
&= (180^\circ - \angle BCA) - \angle BPF \\
&= (180^\circ - \angle BCA) - \left(90^\circ - \frac{1}{2}\angle BCA\right) \\
&= 90^\circ - \frac{1}{2}\angle BCA. \qquad (3)
\end{aligned}$$

Từ $$(1)$$ và $$(3)$$, suy ra $$\angle FKJ = \angle FEJ$$; do đó, $$JKEF$$ là tứ giác nội tiếp.

Do $$PBLF$$ là tứ giác nội tiếp, nên

$$\angle FLI = \angle FPB = 90^\circ - \frac{1}{2}\angle BCA. \qquad (4)$$

Suy ra, $$LF \perp DE$$. $$\qquad (5)$$

Do $$FPAD$$ và $$ADIC$$ là các tứ giác nội tiếp, nên

$$\begin{aligned}
\angle FDI &= 360^\circ - \angle FDA - \angle ADI \\
&= (180^\circ - \angle FDA) + (180^\circ - \angle ADI) \\
&= \angle FPA + \angle ACI = 90^\circ - \frac{1}{2}\angle BCA + \angle BCA \\
&= 90^\circ + \frac{1}{2}\angle BCA. \qquad (6)
\end{aligned}$$

Từ $$(4)$$ và $$(6)$$ suy ra, $$ILFD$$ là tứ giác nội tiếp. Từ $$(2)$$ và $$(5)$$ suy ra, ba điểm $$L, F, K$$ thẳng hàng; hơn nữa $$LK$$ là trung trực của $$DE$$.

c)

![Hình 3 — P370](/public/pi/tap4-so05/figures/p370-hinh-3.svg)

Do $$BCJE$$ là tứ giác nội tiếp, nên

$$\angle EJA = \angle EBC = \angle BCA.$$

Suy ra, $$EJ \parallel BC$$.

Bằng cách tương tự, ta cũng chứng minh được $$DI \parallel AC$$.

Từ đó, suy ra

$$\angle JEC = \angle ECI = \angle ECJ = \frac{1}{2}\angle BCA,$$

$$\angle IDC = \angle DCJ = \angle DCI = \frac{1}{2}\angle BCA.$$

Vì thế, $$CJE$$ và $$CID$$ là các tam giác cân đồng dạng.

Từ đó, để ý rằng, $$CDA$$ và $$CEB$$ là các tam giác đồng dạng, ta được:

$$\frac{CI}{CJ} = \frac{CD}{CE} = \frac{CA}{CB},$$

suy ra, $$CI \cdot CB = CJ \cdot CA$$. Do đó, $$ABIJ$$ là tứ giác nội tiếp.

Gọi $$Q$$ và $$M$$, theo thứ tự, là giao điểm thứ hai của đường tròn $$(CIJ)$$ với $$CD$$ và với $$(O)$$.

Dễ thấy, $$\triangle MJA \sim \triangle MQP$$; do đó

$$\angle MQE = \angle MQP = \angle MJA.$$

Suy ra

$$\angle MJA = \angle MQE = \angle MQJ + \angle JQE = \angle MCJ + \angle JQE;$$

dẫn tới

$$\angle JQE = \angle MJA - \angle MCJ = \angle CJM = 180^\circ - \angle CIJ = 180^\circ - \angle CAB. \qquad (7)$$

Mặt khác, do $$KL$$ là trung trực của $$DE$$ (theo kết quả phần b)), nên

$$\angle KED = \angle KDE = \angle KDP = \angle KFP = \angle PBL = \angle ABC + \frac{1}{2}\angle BCA.$$

Vì vậy

$$\angle EKD = 180^\circ - 2\angle KDE = 180^\circ - 2\angle ABC - \angle BCA = \angle CAB - \angle ABC.$$

Suy ra

$$\angle EKA = 180^\circ - \angle EKD - \angle DKC = 180^\circ - \angle CAB + \angle ABC - \angle DPA = 180^\circ - \angle CAB. \qquad (8)$$

Từ $$(7)$$ và $$(8)$$, ta được $$\angle JQE = \angle EKA$$, do đó, $$QEKJ$$ là tứ giác nội tiếp, hay $$Q \in (KJFE)$$.

Bằng cách tương tự, ta cũng chứng minh được $$Q \in (ILFD)$$.

Từ đó, do $$Q$$ nằm trên $$CD$$ nên các kết quả vừa nhận được ở trên chứng tỏ, các đường tròn $$(KJFE)$$ và $$(ILFD)$$ cắt nhau tại điểm thứ hai (khác $$F$$), nằm trên $$CD$$.

### Bình luận và Nhận xét

1. Bạn Nguyễn Huy Hoàng (lớp 10T, trường THPT chuyên Lê Quý Đôn, Bình Định) đưa ra nhận xét: giả thiết $$\angle B < \angle A$$ không thực sự cần thiết, chỉ cần giả thiết $$\angle A \ge \angle B$$. Bạn đọc hãy thử kiểm nghiệm!
2. Tất cả hai lời giải cho bài toán, mà Tòa soạn nhận được từ bạn đọc, đều là lời giải đúng.

*Hạ Vũ Anh*

---

## P371[^1]

Trên hành tinh Kỳ Ảo, mỗi bạn wico hoặc có sừng, hoặc có cánh, hoặc có cả sừng lẫn cánh. Theo thống kê, trong số các wico có sừng thì 25% là có cánh. Trong số các wico có cánh thì 10% là có sừng. Ngoài ra, người ta biết rằng, tổng số wico trên hành tinh là nhiều hơn 80, nhưng ít hơn 100. Hỏi có tất cả bao nhiêu wico trên hành tinh Kỳ Ảo?

### Lời giải *(dựa theo lời giải của các bạn Nguyễn Đức Minh, lớp 8A, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội; Đặng Cao Minh, lớp 10CA, trường Trung học thực hành, ĐH Sư phạm Tp. Hồ Chí Minh; và Trần Võ Tường Vinh, lớp 10T, trường THPT chuyên Bến Tre, tỉnh Bến Tre)*

Gọi $$a$$ là số wico vừa có sừng, vừa có cánh.

Hiển nhiên, các wico vừa có sừng, vừa có cánh, là số wico có cánh nằm trong số các wico có sừng, và cũng là số wico có sừng nằm trong số các wico có cánh. Vì thế, theo bài ra, ta có:
- Số wico có sừng là:

$$a : \frac{25}{100} = 4a \text{ (wico)};$$

- Số wico có cánh là:

$$a : \frac{10}{100} = 10a \text{ (wico)}.$$

Do đó, tổng số wico trên hành tinh Kỳ Ảo là:

$$4a + 10a - a = 13a \text{ (wico)}.$$

Theo bài ra, $$80 < 13a < 100$$, nên suy ra

$$\frac{80}{13} < a < \frac{100}{13},$$

hay $$6\frac{2}{13} < a < 7\frac{9}{13}$$.

Từ đó, do $$a$$ là số tự nhiên nên ta được $$a = 7$$. Vì thế tổng số wico trên hành tinh Kỳ Ảo là:

$$13 \cdot 7 = 91 \text{ (wico)}.$$

### Bình luận và Nhận xét

Tòa soạn đã nhận được năm lời giải cho bài đã ra, từ bạn đọc. Trong năm lời giải đó, chỉ có ba lời giải, của ba bạn đã được nêu tên ở phần lời giải trên đây, là lời giải đúng; hai lời giải còn lại là lời giải sai, do các bạn đã tính sai tổng số wico (theo số wico vừa có sừng, vừa có cánh, hoặc theo số wico có sừng). Từ hai lời giải sai, người chấm bài muốn lưu ý các bạn học sinh hai điều sau đây:

1. Khi lấy số wico có sừng cộng với số wico có cánh, thì số wico vừa có sừng, vừa có cánh đã bị tính hai lần.
2. Chỉ có khái niệm một số nguyên chia hết cho một số nguyên khác 0; không có khái niệm chia hết cho một phân số có mẫu số khác 1.
(Trong hai lời giải sai nêu trên, ở một lời giải, người giải bài đã khẳng định số wico là số chia hết cho 3,25, và ở lời giải còn lại: là số chia hết cho 3,5.)

*Lưu Thị Thanh Hà*

---

## P372

Biết rằng số $$2^{29}$$ là một số có chín chữ số, và hai chữ số bất kỳ trong chúng là khác nhau. Không dùng máy tính, hãy xác định chữ số duy nhất, trong các chữ số $$0, 1, \dots, 9$$, không xuất hiện trong số $$2^{29}$$.

### Lời giải *(dựa theo lời giải của các bạn Nguyễn Huy Hoàng, lớp 10T, trường THPT chuyên Lê Quý Đôn, Bình Định, và Trần Nguyễn Nam Hưng, lớp 11 Toán, trường PTNK, ĐHQG Tp. Hồ Chí Minh)*

Gọi $$a$$ là chữ số không xuất hiện trong biểu diễn thập phân của số $$2^{29}$$.

Ký hiệu $$S(2^{29})$$ là tổng các chữ số của biểu diễn thập phân của số $$2^{29}$$; từ giả thiết của bài ra, ta có:

$$S(2^{29}) = (0 + 1 + 2 + \dots + 9) - a = 45 - a. \qquad (*)$$

Lại có:

$$2^{29} = 2^5 \cdot 2^{24} = 32 \cdot \left(2^6\right)^4 = 32 \cdot 64^4.$$

Từ đó, vì 32 chia 9 dư 5, và $$64^4$$ chia 9 dư 1 (do 64 chia 9 dư 1), nên $$2^{29}$$ chia 9 dư 5. Mà $$S(2^{29})$$ và $$2^{29}$$ có cùng số dư trong phép chia cho 9, nên từ $$(*)$$ ta có $$45 - a$$ chia 9 dư 5, hay $$(40 - a) + 5$$ chia 9 dư 5. Suy ra, $$40 - a$$ chia hết cho 9. Mà 40 chia 9 dư 4 nên $$a$$ chia 9 dư 4. Từ đây, do $$a \in \{0; 1; 2; \dots; 9\}$$, ta được $$a = 4$$.

Vậy, chữ số duy nhất không xuất hiện trong biểu diễn thập phân của số $$2^{29}$$ là chữ số 4.

### Bình luận và Nhận xét

Tính tới thời điểm bản thảo lên trang, Tòa soạn đã nhận được bốn lời giải cho bài toán, từ bạn đọc. Trong bốn lời giải đó, có hai lời giải, của hai bạn có tên ở phần Lời giải trên đây, là lời giải đúng. Hai lời giải còn lại có kết quả đúng; tuy nhiên, một lời giải không được chấp nhận là đúng vì đã trình bày quá tắt một bước cần giải thích rõ ràng, cẩn thận, lời giải còn lại không được chấp nhận là đúng vì kết quả được suy ra từ một nhận xét sai. Cụ thể, bằng cách tính (nhẩm) các số $$2^1, 2^3, 2^5, 2^7, 2^9$$ người giải bài thấy rằng, trong biểu diễn thập phân của các số vừa nêu đều không có chữ số 4, nên kết luận rằng, trong biểu diễn thập phân của tất cả các số có dạng $$2^n$$ với $$n$$ là số tự nhiên lẻ, không có chữ số 4. Có thể thấy kết luận đó sai, do $$2^{11} = 2048$$.

*Lê Huy*

---

## P373

Một quả bóng hình cầu, với đường kính 4 cm, chạy dọc theo một đường rãnh, bắt đầu từ điểm $$A$$ (quả bóng tiếp xúc tại $$A$$), và kết thúc tại điểm $$B$$ (quả bóng tiếp xúc tại $$B$$). Đường rãnh gồm ba nửa đường tròn, có bán kính $$R_1 = 90\text{ cm}$$, $$R_2 = 60\text{ cm}$$ và $$R_3 = 70\text{ cm}$$ (xem Hình vẽ). Trong quá trình di chuyển, quả bóng luôn tiếp xúc với rãnh. Tính khoảng cách mà tâm quả bóng di chuyển được từ $$A$$ đến $$B$$.

![Đề bài P373](/public/pi/tap4-so05/figures/p373-hinh-1.svg)

### Lời giải *(dựa theo lời giải của các bạn Nguyễn Lương Mai Anh, lớp 7P2, trường THCS Colette, Quận 3, Tp. Hồ Chí Minh, và Trần Võ Tường Vinh, lớp 10T, trường THPT chuyên Bến Tre, tỉnh Bến Tre)*

Từ hình vẽ mô tả đường di chuyển của quả bóng suy ra, khi quả bóng lăn theo đường đó, từ điểm $$A$$ đến điểm $$B$$, tâm của nó sẽ vẽ nên ba nửa đường tròn: nửa đường tròn bán kính $$R_1 - r$$, nửa đường tròn bán kính $$R_2 + r$$ và nửa đường tròn bán kính $$R_3 - r$$ trong đó, $$r$$ là bán kính của quả bóng.

![Đường đi của tâm quả bóng — P373](/public/pi/tap4-so05/figures/p373-hinh-2.svg)

Từ đó, vì $$R_1 = 90\text{ cm}$$, $$R_2 = 60\text{ cm}$$, $$R_3 = 70\text{ cm}$$ và $$r = 4 : 2 = 2\text{ (cm)}$$, nên suy ra khi quả bóng di chuyển, tâm của nó sẽ vẽ nên ba nửa đường tròn: nửa đường tròn bán kính 88 cm, nửa đường tròn bán kính 62 cm, và nửa đường tròn bán kính 68 cm. Do đó, quãng đường mà tâm quả bóng đã đi được có độ dài là:

$$\pi \cdot 88 + \pi \cdot 62 + \pi \cdot 68 = 218\pi\text{ (cm)}.$$

Ta có điều phải tìm theo yêu cầu đề bài.

### Bình luận và Nhận xét

Tòa soạn nhận được ba lời giải, từ bạn đọc; trong đó, có hai lời giải đúng, và một lời giải sai do nhầm lẫn trong tính toán (thay vì tính nửa chu vi của các đường tròn, người giải bài đã tính cả chu vi của các đường tròn ấy).

*Hà Thanh*

---

## P374

Tìm tất cả các số nguyên dương $$x, y$$ thỏa mãn:

$$(x! + 2)(y! + 2) = (x + y)!.$$

(ký hiệu $$n!$$ chỉ tích $$n$$ số nguyên dương đầu tiên: $$n! = 1 \cdot 2 \cdot 3 \cdots n$$.)

### Lời giải *(dựa theo lời giải của bạn Nguyễn Đức Minh, lớp 8A, trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội)*

Giả sử $$(x, y)$$ là cặp số nguyên dương cần tìm; nghĩa là, ta có:

$$(x! + 2)(y! + 2) = (x + y)! \qquad (1)$$

Do $$x! \ge 1$$ và $$y! \ge 1$$ nên $$x! + 2 \ge 3$$ và $$y! + 2 \ge 3$$. Vì thế, từ $$(1)$$ suy ra

$$(x + y)! \ge 9;$$

do đó, $$x + y \ge 4$$. Thế nên $$(x + y)!$$ chia hết cho 3. Do vậy, với lưu ý 3 là số nguyên tố, từ $$(1)$$ suy ra, $$(x! + 2)$$ chia hết cho 3, hoặc $$(y! + 2)$$ chia hết cho 3.

Vì $$x$$ và $$y$$ có vai trò như nhau trong $$(1)$$ nên không mất tính tổng quát, giả sử $$(x! + 2)$$ chia hết cho 3. Khi đó, do 2 chia 3 dư 2, nên $$x!$$ chia 3 dư 1. Suy ra, $$x = 1$$, do $$x > 0$$, và với $$x = 2$$ thì $$x!$$ chia 3 dư 2, với $$x \ge 3$$ thì $$x!$$ chia hết cho 3.

Thay $$x = 1$$ vào $$(1)$$ ta được:

$$3 \cdot (y! + 2) = (1 + y)!. \qquad (2)$$

Ta có:

$$\begin{aligned}
(2) &\Leftrightarrow 3(y!) + 6 = (y!) \cdot (y + 1) \\
&\Leftrightarrow (y!)(y - 2) = 6.
\end{aligned}$$

Suy ra, $$y > 2$$ và $$y! \le 6$$; vì thế, $$y = 3$$ (do với $$y \ge 4$$ thì $$y! \ge 24$$).

Như vậy, nếu $$(x, y)$$ là cặp số nguyên dương thỏa mãn yêu cầu đề bài thì $$x = 1$$ và $$y = 3$$, hoặc $$x = 3$$ và $$y = 1$$ (do vai trò của $$x$$ và $$y$$ trong $$(1)$$ là như nhau).

Ngược lại, bằng cách thử trực tiếp, dễ thấy cả hai cặp số nguyên dương vừa tìm được ở trên đều thỏa mãn yêu cầu đề bài. Vì thế, chúng là tất cả các cặp số nguyên dương cần tìm.

### Bình luận và Nhận xét

Trong năm lời giải Tòa soạn nhận được, từ bạn đọc, tính tới thời điểm bản thảo lên trang, chỉ có hai lời giải đúng. Trong ba lời giải còn lại, có hai lời giải chưa đúng, do người giải bài không thực hiện bước thử lại, và một lời giải sai, do người giải bài đã ngộ nhận rằng, với $$a, b$$ là hai số nguyên dương, nếu tích $$ab$$ chia hết cho 10 thì một trong hai số $$a, b$$ phải chia 10 dư 5.

*Lưu Thị Thanh Hà*

---

## P375

Tại Vương quốc Ngọt Ngào, mỗi ngày, ít nhất hai phần ba người dân ở đó ăn kẹo. Biết rằng, có ít nhất 6 người dân ở đó. Chứng minh rằng, có thể tìm được 6 người dân sao cho mỗi ngày trong số 314 ngày vừa qua, ít nhất một người trong số họ ăn kẹo.

### Lời giải 1 *(phỏng theo ý tưởng giải của một bạn học sinh cấp THCS)*

Gọi $$n$$ là số người dân ở Vương quốc Ngọt Ngào ($$n \ge 6$$).

Gọi $$s_1, s_2, \dots, s_n$$ tương ứng là số ngày ăn kẹo của người dân thứ nhất, người dân thứ hai, ..., người dân thứ $$n$$, trong 314 ngày vừa qua. Khi đó

$$S = s_1 + s_2 + \dots + s_n$$

sẽ là tổng số ngày ăn kẹo (kể cả lặp) của $$n$$ người dân Vương quốc Ngọt Ngào.

Với mỗi $$i \in \{1; 2; \dots; 314\}$$, gọi $$t_i$$ là số người dân ăn kẹo trong ngày thứ $$i$$, trong $$S$$ ngày nói trên; ta có:

$$s_1 + s_2 + \dots + s_n = S = t_1 + t_2 + \dots + t_{314}. \qquad (1.1)$$

Hiển nhiên, với mỗi $$i \in \{1; 2; \dots; 314\}$$, $$t_i$$ chính bằng số người dân đã ăn kẹo trong ngày thứ $$i$$. Do đó, theo giả thiết của bài ra, ta có

$$t_i \ge \frac{2}{3} \cdot n,$$

với mọi $$i \in \{1; 2; \dots; 314\}$$.

Vì thế, từ $$(1.1)$$, ta được

$$s_1 + s_2 + \dots + s_n \ge \frac{2}{3} \cdot n \cdot 314. \qquad (1.2)$$

Từ $$(1.2)$$, theo nguyên lí Dirichlet, suy ra, tồn tại chỉ số $$k \in \{1; 2; \dots; n\}$$ sao cho

$$s_k \ge \frac{2}{3} \cdot 314;$$

từ đó, vì $$s_k$$ là số nguyên, ta được $$s_k \ge 210$$. Nghĩa là, trong số $$n$$ người dân của Vương quốc, tồn tại một người, gọi là $$A$$, ăn kẹo trong ít nhất 210 ngày, trong số 314 ngày vừa qua. Nói cách khác, $$A$$ chỉ không ăn kẹo trong tối đa

$$314 - 210 = 104 \text{ (ngày)}.$$

Lập luận tương tự trên cho 104 ngày vừa nêu, ta thấy, trong số $$n$$ người dân của Vương quốc, tồn tại một người, gọi là $$B$$ (có thể, người $$B$$ cũng chính là người $$A$$), ăn kẹo trong ít nhất

$$\left[\frac{2}{3} \cdot 104\right] + 1 = 70 \text{ (ngày)}$$

trong số 104 ngày ấy.

Như vậy, có không quá

$$104 - 70 = 34 \text{ (ngày)},$$

mà không người nào trong nhóm $$\{A, B\}$$ ăn kẹo vào những ngày ấy.

Lại lập luận tương tự, như đã lập luận cho 314 ngày, cho 34 ngày vừa nêu trên, ta được, trong số $$n$$ người dân của Vương quốc, tồn tại một người, gọi là $$C$$ (có thể, $$C \in \{A, B\}$$), ăn kẹo trong ít nhất

$$\left[\frac{2}{3} \cdot 34\right] + 1 = 23 \text{ (ngày)}$$

trong số 34 ngày ấy.

Như thế, có không quá

$$34 - 23 = 11 \text{ (ngày)},$$

mà không người nào trong nhóm $$\{A, B, C\}$$ ăn kẹo vào những ngày ấy.

Tiếp tục lập luận tương tự cho 11 ngày vừa nêu trên, ta được, trong số $$n$$ người dân của Vương quốc, tồn tại một người, gọi là $$D$$ (có thể, $$D \in \{A, B, C\}$$), ăn kẹo trong ít nhất

$$\left[\frac{2}{3} \cdot 11\right] + 1 = 8 \text{ (ngày)}$$

trong số 11 ngày ấy.

Vì thế, chỉ có không quá

$$11 - 8 = 3 \text{ (ngày)},$$

mà không người nào trong nhóm $$\{A, B, C, D\}$$ ăn kẹo vào những ngày ấy.

Một lần nữa, lập luận tương tự, như đã lập luận cho 314 ngày, cho 3 ngày vừa nêu trên, ta được, trong số $$n$$ người dân của Vương quốc, tồn tại một người, gọi là $$E$$ (có thể, $$E \in \{A, B, C, D\}$$), ăn kẹo trong ít nhất

$$\left[\frac{2}{3} \cdot 3\right] = 2 \text{ (ngày)}$$

trong số 3 ngày ấy.

Do đó, chỉ có không quá

$$3 - 2 = 1 \text{ (ngày)},$$

mà không người nào trong nhóm $$\{A, B, C, D, E\}$$ ăn kẹo vào ngày ấy.

Do vào ngày vừa nêu trên phải có ít nhất $$\frac{2}{3} \cdot n$$ người dân ăn kẹo, và do $$n \ge 6$$, nên phải tồn tại một người, gọi là $$F$$, khác $$A, B, C, D, E$$, ăn kẹo vào ngày đó. Ghép $$F$$ vào nhóm $$\{A, B, C, D, E\}$$, ta được nhóm $$\{A, B, C, D, E, F\}$$, mà vào mỗi ngày trong số 314 ngày vừa qua, có ít nhất một người trong nhóm ăn kẹo.

Gọi $$m$$ là số người của nhóm $$N = \{A, B, C, D, E, F\}$$. Theo các lập luận ở trên, ta có $$2 \le m \le 6$$.

Nếu $$m = 6$$ thì $$\{A, B, C, D, E, F\}$$ là nhóm 6 người thỏa mãn yêu cầu đề bài.

Nếu $$2 \le m < 6$$ thì bằng cách bổ sung thêm $$6 - m$$ người tùy ý, trong số $$n$$ người dân của Vương quốc, vào nhóm $$N$$, ta sẽ có một nhóm 6 người thỏa mãn yêu cầu đề bài.

Khẳng định của bài ra được chứng minh hoàn toàn.

### Lời giải 2 *(dựa theo lời giải của bạn Trần Nguyễn Nam Hưng, lớp 11 Toán, trường PTNK, ĐHQG Tp. Hồ Chí Minh)*

Gọi $$n$$ là số người dân ở Vương quốc Ngọt Ngào ($$n \ge 6$$).

Dễ thấy, nếu $$6 \le n < 18$$ thì điều cần chứng minh theo yêu cầu đề bài là hiển nhiên, vì mỗi ngày chỉ có tối đa 5 người dân không ăn kẹo.

Xét $$n \ge 18$$.

Trong trường hợp này, ta sẽ chứng minh khẳng định của bài đã ra, bằng phương pháp phản chứng.

Giả sử phản chứng, với mỗi nhóm 6 người dân, đều tồn tại một ngày, trong số 314 ngày vừa qua, mà không người nào trong nhóm ăn kẹo vào ngày đó.

Ta gọi cặp $$(X, Y)$$, trong đó $$X$$ là một nhóm 6 người dân và $$Y$$ là một ngày trong số 314 ngày vừa qua, là cặp *Nhạt*, nếu cả 6 người thuộc nhóm $$X$$ đều không ăn kẹo vào ngày $$Y$$.

Đặt $$k = \left[\frac{n}{3}\right]$$. Vì $$n \ge 18$$ nên $$k \ge 6$$.

Do ở mỗi ngày chỉ có tối đa $$k$$ người dân không ăn kẹo, nên với mỗi ngày, chỉ có tối đa $$\mathrm{C}_k^6$$ cặp Nhạt có thành phần $$Y$$ là ngày đó. Vì thế, do có 314 ngày nên tổng số cặp Nhạt không vượt quá $$314\mathrm{C}_k^6$$. $$\qquad (1)$$

Mặt khác, theo giả thiết phản chứng, mỗi nhóm 6 người dân đều tạo nên ít nhất một cặp Nhạt. Do đó, tổng số cặp Nhạt không ít hơn $$\mathrm{C}_n^6$$. $$\qquad (2)$$

Từ $$(1)$$ và $$(2)$$, suy ra

$$\mathrm{C}_n^6 \le 314\mathrm{C}_k^6.$$

Do đó, với lưu ý $$n \ge 3k$$ và $$\mathrm{C}_k^6 > 0$$ (do $$k \ge 6$$), ta được:

$$314 \ge \frac{\mathrm{C}_n^6}{\mathrm{C}_k^6} \ge \frac{\mathrm{C}_{3k}^6}{\mathrm{C}_k^6} = \frac{3k}{k} \cdot \frac{3k - 1}{k - 1} \cdot \frac{3k - 2}{k - 2} \cdot \frac{3k - 3}{k - 3} \cdot \frac{3k - 4}{k - 4} \cdot \frac{3k - 5}{k - 5} > 3^6 = 729,$$

là điều vô lý. Vì thế, giả sử phản chứng là sai; và do đó, ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

Lời giải của bạn *Trần Nguyễn Nam Hưng* là lời giải duy nhất đúng, trong số ba lời giải mà người chấm bài nhận được từ Tòa soạn. Hai lời giải còn lại là hai lời giải theo ý tưởng của Lời giải 1. Trong hai lời giải đó, một lời giải là lời giải sai do người giải bài đã không ý thức được tình huống số người của nhóm $$N$$ (trong Lời giải 1) có thể nhỏ hơn 6; lời giải còn lại không được chấp nhận là đúng, do người giải bài tuy có ý thức được tình huống đó, nhưng không chỉ ra cách xử lý.

*Nguyễn Khắc Minh*

---

## P376

Cho tam giác nhọn $$ABC$$ nội tiếp đường tròn $$(O)$$. Đường tròn ngoại tiếp tam giác $$AOC$$ cắt lại các cạnh $$AB$$ và $$BC$$, lần lượt, tại các điểm $$E$$ (khác $$A$$) và $$F$$ (khác $$C$$). Biết rằng, diện tích tam giác $$BEF$$ bằng một nửa diện tích tam giác $$ABC$$. Tính góc $$B$$.

### Lời giải *(của người đề xuất bài toán)*

![Hình bài P376](/public/pi/tap4-so05/figures/p376-tam-giac-abc-o.svg)

Trong phần trình bày dưới đây, ta ký hiệu $$S_{XYZ}$$ là diện tích tam giác $$XYZ$$.

Do $$CAEF$$ là tứ giác nội tiếp nên xét phương tích của điểm $$B$$ đối với đường tròn $$(CAEF)$$, ta được:

$$BE \cdot BA = BC \cdot BF. \qquad (1)$$

Từ giả thiết của bài ra, ta có:

$$\frac{1}{2} = \frac{S_{BEF}}{S_{BAC}} = \frac{BE}{BA} \cdot \frac{BF}{BC}.$$

Suy ra

$$BA \cdot BC = 2BE \cdot BF;$$

do đó

$$BA^2 \cdot BC \cdot BF = 2BA \cdot BE \cdot BF^2. \qquad (2)$$

Từ $$(1)$$ và $$(2)$$, ta được:

$$BA^2 = 2BF^2. \qquad (3)$$

Do $$ABC$$ là tam giác nhọn, nên tâm $$O$$ của đường tròn ngoại tiếp nằm bên trong tam giác. Từ đó, do $$AOFC$$ là tứ giác nội tiếp, ta có:

$$2\angle ABF = 2\angle ABC = \angle AOC = \angle AFC = \angle ABF + \angle FAB;$$

suy ra

$$\angle ABF = \angle FAB.$$

Do đó, tam giác $$ABF$$ cân tại $$F$$. Vì thế, gọi $$M$$ là trung điểm $$AB$$, ta có $$FM \perp AB$$, và

$$4BM^2 = BA^2 = 2BF^2 \quad (\text{theo } (3)).$$

Suy ra

$$2BM^2 = BF^2 = BM^2 + MF^2;$$

do đó, $$BM = MF$$. Vì thế, $$BMF$$ là tam giác vuông cân tại $$M$$. Suy ra

$$\angle ABC = \angle MBF = 45^\circ.$$

Ta có điều phải tìm theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Ngoài cách tính ở lời giải trên đây, còn có thể tính số đo của góc $$B$$ thông qua việc tính một giá trị lượng giác của nó. Trong số bảy bạn đã gửi lời giải cho bài toán, có bốn bạn đã tính theo hướng này.
2. Tất cả bảy lời giải Tòa soạn nhận được đều là lời giải đúng.

*Hạ Vũ Anh*

---

## P377

Đặt $$f(x) = x^2 + x + 1$$. Tìm hệ số của $$x^2$$ trong đa thức $$f(f(f(f(f(x)))))$$.

### Lời giải *(dựa theo lời giải của bạn Nguyễn Hoàng Long, lớp 11 Toán, trường THPT Chu Văn An, Tp. Hà Nội)*

Với đa thức hệ số thực $$P(x) = \sum_{i=0}^n a_i x^i$$, ta có:

$$\begin{aligned}
f(P(x)) &= P^2(x) + P(x) + 1 \\
&= x^3 Q(x) + \left(a_1^2 + 2a_0 a_2 + a_2\right) x^2 + (2a_0 a_1 + a_1) x + a_0^2 + a_0 + 1. \qquad (*)
\end{aligned}$$

Áp dụng $$(*)$$ cho $$P(x) = f(x) = x^2 + x + 1$$, ta được:

$$f(f(x)) = f(P(x)) = x^3 Q_1(x) + 4x^2 + 3x + 3.$$

Tiếp theo, áp dụng $$(*)$$ cho $$P(x) = f(f(x))$$, ta được:

$$f(f(f(x))) = x^3 Q_2(x) + 37x^2 + 21x + 13.$$

Tiếp tục áp dụng $$(*)$$ cho $$P(x) = f(f(f(x)))$$, ta được:

$$f(f(f(f(x)))) = x^3 Q_3(x) + 1440x^2 + 567x + 183.$$

Theo bài ra, ta cần tính hệ số của $$x^2$$ trong đa thức $$f(P(x))$$, với

$$P(x) = x^3 Q_3(x) + 1440x^2 + 567x + 183.$$

Theo $$(*)$$, hệ số đó bằng

$$567^2 + 2 \cdot 1440 \cdot 183 + 1440 = 849969.$$

### Bình luận và Nhận xét

1. Bài đã ra là một bài toán khá cơ bản, liên quan đến hàm hợp và hệ số đa thức; cách xử lý là thiết lập hệ thức truy hồi, với chú ý rằng, các hệ số từ bậc 3 trở lên của $$P(x)$$ sẽ không ảnh hưởng gì đến các hệ số của $$x^2, x$$ và hệ số tự do trong $$f(P(x))$$.
2. Ngoài cách khai triển rồi nhóm các số hạng đồng dạng như ở lời giải trên, ta còn có thể thu được các công thức truy hồi, bằng cách sử dụng đạo hàm. Ta biết rằng, các hệ số $$a_0, a_1, a_2$$ trong $$P(x)$$ chính là $$P(0), P'(0)$$, và $$\frac{1}{2} P''(0)$$. Vì thế, với $$f(P(x)) = P^2(x) + P(x) + 1$$, ta có:

$$f(P(0)) = P^2(0) + P(0) + 1 = a_0^2 + a_0 + 1,$$

$$(f(P(x)))'\big|_{x=0} = f'(P(0)) \cdot P'(0) = (2a_0 + 1)a_1;$$

$$\begin{aligned}
\frac{1}{2}(f(P(x)))''\big|_{x=0} &= \frac{1}{2}\left(f''(P(0)) \cdot P'(0) \cdot P'(0) + f'(P(0)) \cdot P''(0)\right) \\
&= \frac{1}{2}\left(2a_1^2 + (2a_0 + 1) \cdot 2a_2\right) \\
&= a_1^2 + 2a_0 a_2 + a_2.
\end{aligned}$$

3. Tòa soạn đã nhận được bốn lời giải cho bài toán, từ bạn đọc. Trong bốn lời giải đó, có ba lời giải đúng và một lời giải sai. Ở lời giải sai, người giải bài đã có ý tưởng sử dụng đạo hàm để giải, nhưng đã làm sai ngay từ bước tính đạo hàm của hàm hợp.

*Trần Nam Dũng*

---

## P378

Có 55 kỳ thủ tham gia một giải thi đấu cờ Vua theo thể thức loại trực tiếp, nghĩa là kỳ thủ thua sẽ bị loại ngay (không có trận nào hòa xảy ra). Ban tổ chức qui định: hai kỳ thủ chỉ được thi đấu với nhau, nếu chênh lệch số trận thắng của họ không quá 1. Biết rằng, cuối cùng, chỉ còn lại đúng một kỳ thủ vô địch, tất cả kỳ thủ khác đều đã bị loại. Hỏi kỳ thủ đó đã thắng nhiều nhất bao nhiêu trận.

### Lời giải *(phỏng theo lời giải của bạn Trần Nguyễn Nam Hưng, lớp 11 Toán, trường PTNK, ĐHQG Tp. Hồ Chí Minh)*

Ta sẽ gọi một giải đấu được tổ chức theo phương thức mà đề bài đã mô tả là *giải đấu Pi*.

Với mỗi số nguyên dương $$n$$, ký hiệu $$S_n$$ là số kỳ thủ ít nhất cần huy động tham gia một giải đấu Pi, sao cho có thể sắp xếp lịch thi đấu để kỳ thủ vô địch thắng đúng $$n$$ trận, trong giải đấu đó.

Nhận thấy, do giải đấu Pi được tiến hành theo thể thức loại trực tiếp nên với hai kỳ thủ $$X, Y$$ tùy ý, tập hợp các kỳ thủ mà $$X$$ thắng trong một giải đấu và tập hợp các kỳ thủ mà $$Y$$ thắng trong cùng giải đấu đó là hai tập hợp rời nhau.

Xét một giải đấu Pi tùy ý, và giả sử ở giải đấu này, hai kỳ thủ thi đấu với nhau ở trận chung kết (tức trận cuối cùng của giải) là $$X$$ và $$Y$$. Từ nhận xét vừa nêu trên, dễ thấy, tất cả các trận đấu của giải được phân chia thành hai nhánh, một nhánh, gọi là nhánh $$X$$, gồm và chỉ gồm các trận đấu có ảnh hưởng đến việc vào chung kết của $$X$$, và nhánh còn lại, gọi là nhánh $$Y$$, gồm và chỉ gồm các trận đấu có ảnh hưởng đến việc vào chung kết của $$Y$$. Hơn nữa, các trận đấu thuộc mỗi nhánh đều thỏa mãn đầy đủ các yêu cầu của một giải đấu Pi. Vì thế, kỳ thủ $$X$$ có thể được coi là kỳ thủ vô địch của một giải đấu Pi, nhận được từ giải đang xét bằng cách loại ra khỏi giải này kỳ thủ $$Y$$ cùng tất cả những kỳ thủ đã thi đấu ở ít nhất một trận thuộc nhánh $$Y$$; tương tự như thế cho kỳ thủ $$Y$$. Từ đây, hiển nhiên suy ra

$$S_n < S_{n+1} \quad \forall n \in \mathbb{N}^* \qquad (1)$$

(vì nếu ngược lại thì theo các lập luận vừa nêu, sẽ có một giải đấu Pi mà ta có thể sắp xếp lịch thi đấu sao cho kỳ thủ vô địch thắng đúng $$n$$ trận, với số người tham gia giải ít hơn $$S_n$$).

Xét một giải đấu Pi mà kỳ thủ vô địch, gọi là $$C$$, thắng đúng $$n + 2$$ trận ($$n \in \mathbb{N}^*$$); và giả sử, ở trận chung kết, $$C$$ thi đấu với kỳ thủ $$L$$. Khi đó, do khi bước vào trận chung kết, $$C$$ đã thắng đúng $$n + 1$$ trận, nên theo qui định của giải đấu, $$L$$ đã thắng ít nhất $$n$$ trận. Vì thế, ở nhánh $$C$$ có ít nhất $$S_{n+1}$$ kỳ thủ tham gia thi đấu (kể cả $$C$$), và theo $$(1)$$, ở nhánh $$L$$ có ít nhất $$S_n$$ kỳ thủ tham gia thi đấu (kể cả $$L$$). Do đó, nếu gọi $$S$$ là số kỳ thủ tham gia thi đấu ở giải đang xét thì

$$S \ge S_{n+1} + S_n. \qquad (2)$$

Hơn nữa, theo định nghĩa của $$S_k$$, ta có thể tổ chức một giải Pi có $$S_{n+1}$$ kỳ thủ tham gia, sao cho kỳ thủ vô địch thắng đúng $$n + 1$$ trận; cũng như, có thể tổ chức một giải Pi có $$S_n$$ kỳ thủ tham gia, sao cho kỳ thủ vô địch thắng đúng $$n$$ trận. Ghép hai giải Pi này với nhau, và giả thiết rằng, kỳ thủ vô địch ở giải có $$S_{n+1}$$ kỳ thủ tham gia sẽ thắng trong trận gặp kỳ thủ vô địch ở giải có $$S_n$$ kỳ thủ tham gia, ta sẽ có một giải Pi với $$S_{n+1} + S_n$$ kỳ thủ tham gia, và kỳ thủ vô địch thắng đúng $$n + 2$$ trận. Từ đây và $$(2)$$, ta được:

$$S_{n+2} = S_{n+1} + S_n \quad \forall n \in \mathbb{N}^*. \qquad (3)$$

Dễ thấy, ta có $$S_1 = 2$$ và $$S_2 = 3$$. Từ đây, bằng cách sử dụng công thức $$(3)$$, ta tính được

$$S_9 = 55. \qquad (4)$$

Từ $$(4)$$ và $$(1)$$, do ở giải đấu của đề bài có đúng 55 kỳ thủ tham dự, hiển nhiên suy ra, số trận thắng nhiều nhất có thể của kỳ thủ vô địch ở giải đấu đó là 8.

### Bình luận và Nhận xét

Tòa soạn đã nhận được ba lời giải cho bài toán, từ bạn đọc; trong đó, có hai lời giải đúng. Lời giải còn lại là một lời giải sai, do học sinh giải bài đã căn cứ vào một kiểu sắp xếp lịch thi đấu cụ thể, để kết luận về số trận thắng nhiều nhất có thể của kỳ thủ vô địch (ở kiểu sắp xếp lịch thi đấu của học sinh này, kỳ thủ vô địch đã thắng đúng 7 trận).

*Nguyễn Khắc Minh*

---

## P379

Cho $$p \ge 7$$ là số nguyên tố. Hỏi có bao nhiêu bộ ba số nguyên phân biệt $$(x, y, z)$$, với $$x, y, z \in \{2; \dots; p - 1\}$$ và sao cho tồn tại hai số nguyên $$a, b$$ thỏa:

$$\begin{cases}
xyz \equiv a^2 \pmod p \\
(1 - x)(1 - y)(1 - z) \equiv b^2 \pmod p.
\end{cases}$$

### Lời giải *(phỏng theo lời giải của tác giả bài toán)*

Trước hết, ta nhắc lại về ký hiệu Legendre.

**Ký hiệu Legendre.** Với $$a$$ là một số nguyên dương và $$p$$ là một số nguyên tố lẻ, ta ký hiệu $$\left(\frac{a}{p}\right)$$ là số, được xác định như sau:

$$\left(\frac{a}{p}\right) = \begin{cases}
0 & \text{nếu } a \equiv 0 \pmod p \\
1 & \text{nếu } a \not\equiv 0 \pmod p \text{ và } \exists x \in \mathbb{Z} : x^2 \equiv a \pmod p \\
-1 & \text{nếu } a \not\equiv 0 \pmod p \text{ và } \nexists x \in \mathbb{Z} : x^2 \equiv a \pmod p.
\end{cases}$$

Ký hiệu $$\left(\frac{a}{p}\right)$$ được gọi là *ký hiệu Legendre*.

**Trở lại bài toán.**

Ký hiệu $$S$$ là tập hợp $$\{2; 3; \dots; p - 1\}$$.

Theo bài ra, ta cần tính số bộ ba số nguyên dương phân biệt $$(x, y, z)$$, thỏa mãn đồng thời các điều kiện sau:

i/ $$x, y, z \in S$$;

ii/ $$\left(\frac{xyz}{p}\right) = \left(\frac{(1 - x)(1 - y)(1 - z)}{p}\right) = 1$$.

Ký hiệu $$T$$ là tập các bộ ba số nguyên dương $$(x, y, z)$$ thỏa mãn các điều kiện nêu trên.

Theo tính chất của ký hiệu Legendre, ta có:

$$\left(\frac{xyz}{p}\right) = \left(\frac{x}{p}\right) \cdot \left(\frac{y}{p}\right) \cdot \left(\frac{z}{p}\right),$$

$$\left(\frac{(1 - x)(1 - y)(1 - z)}{p}\right) = \left(\frac{1 - x}{p}\right) \cdot \left(\frac{1 - y}{p}\right) \cdot \left(\frac{1 - z}{p}\right).$$

Vì thế, $$(x, y, z)$$ là một bộ ba số nguyên dương, thỏa mãn các điều kiện nêu trên, khi và chỉ khi ta có:
- $$x, y, z \in A$$; hoặc
- một trong ba số $$x, y, z$$ thuộc $$A$$, hai số còn lại thuộc $$B$$; hoặc
- một trong ba số $$x, y, z$$ thuộc $$A$$, hai số còn lại thuộc $$C$$; hoặc
- một trong ba số $$x, y, z$$ thuộc $$A$$, hai số còn lại thuộc $$D$$; hoặc
- trong ba số $$x, y, z$$, có một số thuộc $$B$$, một số thuộc $$C$$, và số còn lại thuộc $$D$$;

với $$A, B, C, D$$ là các tập hợp sau:

$$\begin{aligned}
A &= \left\{m \in S \,\middle|\, \left(\frac{m}{p}\right) = \left(\frac{1 - m}{p}\right) = 1\right\}, \\
B &= \left\{m \in S \,\middle|\, \left(\frac{m}{p}\right) = 1 \text{ và } \left(\frac{1 - m}{p}\right) = -1\right\}, \\
C &= \left\{m \in S \,\middle|\, \left(\frac{m}{p}\right) = -1 \text{ và } \left(\frac{1 - m}{p}\right) = 1\right\}, \\
D &= \left\{m \in S \,\middle|\, \left(\frac{m}{p}\right) = \left(\frac{1 - m}{p}\right) = -1\right\}.
\end{aligned}$$

Từ đó, ta có:

$$\lvert T\rvert = 3!\left(\mathrm{C}_{\lvert A\rvert}^3 + \lvert A\rvert \cdot \left(\mathrm{C}_{\lvert B\rvert}^2 + \mathrm{C}_{\lvert C\rvert}^2 + \mathrm{C}_{\lvert D\rvert}^2\right) + \lvert B\rvert \cdot \lvert C\rvert \cdot \lvert D\rvert\right). \qquad (*)$$

Như thế, để tính $$\lvert T\rvert$$, ta cần tính $$\lvert A\rvert, \lvert B\rvert, \lvert C\rvert$$, và $$\lvert D\rvert$$.

Trong Lý thuyết số, người ta đã chứng minh được rằng:
- Nếu $$p = 4k + 1, k \in \mathbb{N}^*$$, thì

$$\lvert A\rvert = \frac{p - 5}{4}, \text{ và } \lvert B\rvert = \lvert C\rvert = \lvert D\rvert = \frac{p - 1}{4};$$

- Nếu $$p = 4k + 3, k \in \mathbb{N}^*$$, thì

$$\lvert A\rvert = \lvert B\rvert = \lvert C\rvert = \frac{p - 3}{4}, \text{ và } \lvert D\rvert = \frac{p + 1}{4}.$$

Từ đó, theo công thức $$(*)$$, ta sẽ thu được kết quả sau:
- Nếu $$p = 4k + 1, k \in \mathbb{N}^*$$, thì

$$\lvert T\rvert = \frac{p^3 - 9p^2 + 35p - 51}{4};$$

- Nếu $$p = 4k + 3, k \in \mathbb{N}^*$$, thì

$$\lvert T\rvert = \frac{(p + 1)(p^2 + 2p + 3)}{4}.$$

### Bình luận và Nhận xét

1. Để giải được bài toán bạn đọc cần có kiến thức rộng, và hiểu biết tốt, về số chính phương modulo nguyên tố, cũng như có kỹ năng thành thạo trong việc thực hiện các biến đổi trên ký hiệu Legendre.
2. Tòa soạn không nhận được lời giải nào cho bài toán.

*Lê Huy*

*Lời Ban biên tập.* Trong một số Tạp chí trong thời gian tới, Tạp chí Pi sẽ đăng tải một bài viết đề cập cụ thể, chi tiết việc tính số phần tử của các tập $$A, B, C, D$$ trong lời giải trên đây.

---

## P380

Cho tam giác $$ABC$$ có trung tuyến $$AM$$. $$D$$ nằm trên cạnh $$BC$$ sao cho $$\angle BAD = \angle MAC$$. $$P$$ là điểm nằm trong tam giác $$ABC$$ sao cho $$\angle PBA = \angle PCA$$. $$K$$ là hình chiếu vuông góc của $$P$$ trên $$AD$$. Chứng minh rằng các đường tròn ngoại tiếp hai tam giác $$KDM$$ và $$PBC$$ tiếp xúc nhau.

### Lời giải *(của người chấm bài)*

Dễ thấy, nếu $$AB = AC$$ thì $$D \equiv M$$, đường tròn ngoại tiếp tam giác $$KDM$$ suy biến thành đường tròn đường kính $$KM$$. Trong trường hợp này, ta thấy đường tròn ngoại tiếp tam giác $$PBC$$ và đường tròn đường kính $$KM$$ tiếp xúc nhau (do $$P$$ là điểm chính giữa cung $$BC$$ chứa $$P$$ của đường tròn $$(BPC)$$, và $$K \equiv P$$).

*Phần trình bày dưới đây là lời giải cho bài đã ra trong trường hợp tam giác $$ABC$$ không cân tại $$A$$.*

Trước hết, ta nhắc lại (không chứng minh) ba kết quả quen thuộc sau.

- **Bổ đề 1.** Cho tứ giác lồi $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$E$$ là giao điểm của hai đường chéo $$AC, BD$$. Gọi $$F$$ là giao điểm thứ hai (khác $$E$$) của đường tròn ngoại tiếp tam giác $$EAB$$ và đường tròn ngoại tiếp tam giác $$ECD$$. Khi đó, $$OF \perp EF$$.
- **Bổ đề 2 (Định lí Brocard).** Cho tứ giác lồi $$ABCD$$ nội tiếp đường tròn $$(O)$$. Gọi $$P$$ là giao điểm của hai đường chéo $$AC, BD$$. Gọi $$Q$$ là giao điểm của $$AB$$ và $$CD$$, $$R$$ là giao điểm của $$AD$$ và $$BC$$. Khi đó, $$O$$ là trực tâm tam giác $$PQR$$.
- **Bổ đề 3.** Cho hai đường tròn $$(O_1), (O_2)$$ cắt nhau tại hai điểm phân biệt $$A, B$$. Lấy các điểm $$M_1, N_1 \in (O_1)$$ và $$M_2, N_2 \in (O_2)$$, sao cho $$M_1, B, M_2$$ thẳng hàng, và $$N_1, B, N_2$$ thẳng hàng. Khi đó, các tam giác $$AM_1M_2$$ và $$AN_1N_2$$ đồng dạng.

**Trở lại bài toán.**

![Hình 1 — P380](/public/pi/tap4-so05/figures/p380-hinh-1.svg)

Giả sử $$AB < AC$$. Trường hợp $$AB > AC$$ được xét tương tự.

Gọi $$E$$ là giao điểm của $$PB$$ và $$CA$$, $$F$$ là giao điểm của $$PC$$ và $$AB$$. Do $$P$$ nằm trong tam giác $$ABC$$, nên $$E$$ nằm giữa $$C$$ và $$A$$, $$F$$ nằm giữa $$A$$ và $$B$$. (Xem Hình 1.)

Do $$\angle PBA = \angle PCA$$ nên

$$\angle EBF = \angle PBA = \angle PCA = \angle FCE;$$

suy ra, $$BCEF$$ là tứ giác nội tiếp.

Gọi $$L$$ là tâm đường tròn $$(BCEF)$$; gọi $$G$$ là giao điểm của $$BC$$ và $$EF$$. Gọi $$S$$ là giao điểm thứ hai, khác $$P$$, của hai đường tròn $$(PEF)$$ và $$(PBC)$$.

Áp dụng Bổ đề 1 cho tứ giác nội tiếp $$BCEF$$, ta được $$PS \perp LS$$. $$\qquad (1)$$

Áp dụng Bổ đề 2 cho tứ giác nội tiếp $$BCEF$$, ta được $$L$$ là trực tâm của tam giác $$AGP$$; suy ra, $$AP \perp GL$$. $$\qquad (2)$$

Xét phương tích của $$G$$ đối với các đường tròn $$(PEF), (PBC)$$, và $$(BCEF)$$, ta có

$$\mathcal{P}_{G/(PBC)} = \overline{GB} \cdot \overline{GC} = \mathcal{P}_{G/(BCEF)} = \overline{GE} \cdot \overline{GF} = \mathcal{P}_{G/(PEF)}.$$

Do đó, $$G$$ nằm trên trục đẳng phương của hai đường tròn $$(PEF)$$ và $$(PBC)$$, hay $$G \in PS$$. Từ đây và $$(1)$$, suy ra, $$GS \perp SL$$. $$\qquad (3)$$

Do $$L$$ là tâm đường tròn $$(BCEF)$$, $$M$$ là trung điểm $$BC$$, nên $$LM \perp BC$$. $$\qquad (4)$$

Từ $$(2), (3)$$, và $$(4)$$, với lưu ý $$PK \perp AD$$, suy ra $$GSLM$$ và $$APKS$$ là các tứ giác nội tiếp. Vì thế

$$\angle SMD = \angle SMG = \angle SLG = \angle SPA = \angle SKA.$$

Do đó, $$SMDK$$ là tứ giác nội tiếp, hay $$S \in (KMD)$$. $$\qquad (5)$$

Kẻ tiếp tuyến tại $$S$$ của đường tròn $$(PBC)$$, cắt $$BC$$ tại $$T$$ (xem Hình 2).

![Hình 2 — P380](/public/pi/tap4-so05/figures/p380-hinh-2.svg)

Vì $$\triangle SBE \sim \triangle SCF$$ (theo Bổ đề 3), và do $$D$$ là chân đường đối trung kẻ từ $$A$$ của tam giác $$ABC$$, $$T$$ là chân đường đối trung ngoài kẻ từ $$S$$ của tam giác $$SBC$$, nên

$$\frac{TB}{TC} = \frac{SB^2}{SC^2} = \frac{BE^2}{CF^2} = \frac{AB^2}{AC^2} = \frac{DB}{DC}.$$

Suy ra, $$(BCTD) = -1$$. Từ đây, do $$M$$ là trung điểm $$BC$$, theo hệ thức Maclaurin, ta có:

$$\overline{TM} \cdot \overline{TD} = \overline{TB} \cdot \overline{TC} = TS^2. \qquad (6)$$

Từ $$(5)$$ và $$(6)$$ suy ra, $$TS$$ tiếp xúc với đường tròn $$(KMD)$$ tại $$S$$. Điều này cho thấy, hai đường tròn $$(PBC)$$ và $$(KMD)$$ tiếp xúc với nhau (tại $$S$$). Ta có điều phải chứng minh theo yêu cầu đề bài.

### Bình luận và Nhận xét

1. Để giải được bài toán, học sinh phải biết, và có kỹ năng vận dụng tương đối thành thạo, những kết quả về phương tích của một điểm đối với một đường tròn, về hàng điểm điều hòa, về định lý Brocard, ...
2. Tòa soạn nhận được năm lời giải, đều là lời giải đúng, từ phía bạn đọc.

*Hạ Vũ Anh*

---

## Danh sách học sinh có lời giải đúng

*Trong các ngoặc đơn ở phần dưới đây, sau tên lớp là mã hiệu của các bài toán mà học sinh có lời giải đúng.*

**Khối THCS**
- Trường THCS Nguyễn Trực, Thanh Oai, Tp. Hà Nội: *Lê Ngọc Tùng* (lớp 9A; P374, P376).
- Trường THPT chuyên Hà Nội – Amsterdam, Tp. Hà Nội: *Nguyễn Đức Minh* (lớp 8A; P371, P374, P376).
- Trường THCS Colette, Quận 3, Tp. Hồ Chí Minh: *Nguyễn Lương Mai Anh* (lớp 7P2; P373).
- Trường THCS Hồ Xuân Hương, Huyện Quỳnh Lưu, Tỉnh Nghệ An: *Phạm Ngọc Trinh* (lớp 9B; P376).

**Khối THPT**
- Trường THPT chuyên Bến Tre, Tỉnh Bến Tre: *Trần Võ Tường Vinh* (lớp 10T; P371, P373, P376, P377).
- Trường THPT chuyên Lê Quý Đôn, Bình Định: *Nguyễn Huy Hoàng* (lớp 10T; P370, P372, P376, P377, P380).
- Trường THPT chuyên Hà Tĩnh, Tỉnh Hà Tĩnh: *Nguyễn Thị Hà Chi* (lớp 10 Toán 1; P376).
- Trường THPT Chu Văn An, Tp. Hà Nội: *Nguyễn Hoàng Long* (lớp 11 Toán; P377, P378, P380).
- Trường THPT chuyên Nguyễn Huệ, Tp. Hà Nội: *Tạ Đức Duy* (lớp 11 Toán 1; P376, P380).
- Trường THPT chuyên Thăng Long, Tỉnh Lâm Đồng: *Nguyễn Phạm Ngọc Dũng* (lớp 11 Toán; P380).
- Trường THPT chuyên Lê Hồng Phong, Nam Định: *Đoàn Thái Bảo* (lớp 11 Toán 1; P380).
- Trường THPT chuyên Lương Văn Chánh, Phú Yên: *Nguyễn Thanh Phúc* (lớp 11 Toán 1; P370).
- Trường Trung học thực hành – ĐH Sư phạm Tp. Hồ Chí Minh: *Đặng Cao Minh* (lớp 10CA; P371).
- Trường Phổ thông Năng khiếu – ĐHQG TP. Hồ Chí Minh: *Trần Nguyễn Nam Hưng* (lớp 11 Toán; P372, P375, P378).

---

[^1]: Do sơ suất, bài toán này được đánh số nhầm thành P361 trong Tập 4 Số 1 – 2, 2020.
