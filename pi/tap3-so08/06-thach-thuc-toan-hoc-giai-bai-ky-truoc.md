---
layout: pi_article
issue_slug: "tap3-so08"
volume: 3
issue: 8
year: 2019
slug: "thach-thuc-toan-hoc-giai-bai-ky-truoc"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước"
pages: "16-24"
lang: vi
permalink: /pi/tap3-so08/thach-thuc-toan-hoc-giai-bai-ky-truoc/
---

**P291.** Cân Anh (hay pao) là một đơn vị đo khối lượng truyền thống của các nước Anh, Mỹ, và một số quốc gia khác. Joe biết rằng để đổi từ cân Anh sang kilogam, cần chia đôi khối lượng tính bằng cân Anh rồi lấy số thu được giảm đi $$10\%$$. Từ đây Joe suy ra rằng nếu muốn đổi từ kilogam sang cân Anh, cần lấy khối lượng tính bằng kg nhân đôi lên rồi lấy số thu được tăng lên $$10\%$$. Nếu tính theo quy tắc này thì đáp số của Joe (khi đổi từ kilogam sang cân Anh) sẽ sai khác với đáp số đúng bao nhiêu phần trăm?

**Lời giải** *(dựa theo cách giải của người đề xuất bài toán).*

Theo cách tính đúng, $$1$$ pao sẽ tương ứng với

$$\frac{1}{2}(100\% - 10\%) = \frac{9}{20}\text{ (kg)}.$$

Do đó, $$1\text{ kg}$$ sẽ tương ứng với $$\frac{20}{9}$$ pao. Theo cách tính của Joe, $$1\text{ kg}$$ sẽ tương ứng với

$$2(100\% + 10\%) = \frac{11}{5}\text{ (pao)}.$$

Vì vậy, so với đáp số đúng, đáp số của Joe sai khác:

$$\frac{\left\lvert \frac{11}{5} - \frac{20}{9} \right\rvert}{\frac{20}{9}} = \frac{\frac{1}{45}}{\frac{20}{9}} = \frac{1}{100} = 1\%.$$

*Đào Mạnh Thắng*

---

**P292.** $$15$$ em học sinh xếp thành một vòng tròn. Thầy giáo có ba gói kẹo: một gói $$10$$ chiếc kẹo màu xanh, một gói $$10$$ chiếc kẹo màu đỏ, và một gói $$10$$ chiếc kẹo màu vàng. Thầy chia cho mỗi em học sinh hai chiếc kẹo. Sau khi chia, thầy giáo nhận thấy rằng, không có hai em học sinh cạnh nhau nào cùng có một chiếc kẹo cùng màu. Hỏi tổng số các em học sinh được chia hai chiếc kẹo khác màu nhiều nhất là bao nhiêu?

**Lời giải** *(dựa theo lời giải của bạn Trần Nguyễn Nam Hưng, lớp 11 Toán, trường PTNK, ĐHQG Tp. Hồ Chí Minh).*

*Nhận xét.* Trong hai học sinh đứng cạnh nhau bất kì, có ít nhất một em được chia hai cái kẹo cùng màu. *(Chứng minh: vì chỉ có ba màu kẹo nên trong bốn chiếc kẹo mà hai học sinh đứng cạnh nhau được chia có hai chiếc cùng màu, và hai chiếc kẹo này chỉ của một em, do hai em đứng cạnh nhau không cùng có kẹo cùng màu).*

Gọi $$x$$ là số học sinh có hai chiếc kẹo cùng màu, và $$y$$ là số học sinh có hai chiếc kẹo khác màu. Ta có $$x + y = 15$$. Từ $$15$$ em học sinh ta lập được $$15$$ cặp hai em đứng cạnh nhau, mỗi em thuộc đúng hai cặp. Mỗi cặp có ít nhất một em hai kẹo cùng màu, nên $$x \ge \frac{15}{2}$$, suy ra $$x \ge 8$$ và $$y = 15 - x \le 7$$.

Giả sử $$y = 7$$. Ký hiệu $$7$$ em có hai kẹo khác màu theo chiều kim đồng hồ là $$A_1, A_2, \dots, A_7$$ và $$d_i$$ là số học sinh đứng giữa $$A_i$$ và $$A_{i+1}$$ ($$A_8 \equiv A_1$$). Ta có

$$d_1 + d_2 + \dots + d_7 = 15 - 7 = 8.$$

Vì $$d_i \ge 1$$ với mọi $$i$$ nên trong $$7$$ số $$d_i$$ có sáu số bằng $$1$$ và một số bằng $$2$$. Không mất tính tổng quát, giả sử $$d_1 = 2$$ và $$A_2$$ có một kẹo xanh, một kẹo đỏ. Khi đó với mọi $$i = 2, 3, \dots, 7$$, đứng giữa $$A_i$$ và $$A_{i+1}$$ có đúng một học sinh và học sinh này phải có hai chiếc kẹo màu vàng. Suy ra số kẹo màu vàng không ít hơn $$2 \cdot 6 = 12$$, vô lý (chỉ có $$10$$ chiếc kẹo màu vàng). Do đó $$y \le 6$$.

![Phương án chia kẹo đạt tối đa 6 học sinh có hai kẹo khác màu](/public/pi/tap3-so08/figures/p292-vong-tron-keo.svg)

Với cách chia minh họa trên hình (X: xanh, Đ: đỏ, V: vàng), có đúng $$6$$ học sinh nhận hai kẹo khác màu. Vậy số tối đa là **$$6$$**.

*Nguyễn Khắc Minh*

---

**P293.** Tìm tất cả các số có sáu chữ số $$\overline{abcdef}$$, lập từ các chữ số $$1, 2, 3, 4, 5, 6$$ (mỗi chữ số dùng đúng một lần) sao cho $$\overline{ab}$$ chia hết cho $$2$$, $$\overline{abc}$$ chia hết cho $$3$$, $$\overline{abcd}$$ chia hết cho $$4$$, $$\overline{abcde}$$ chia hết cho $$5$$, và $$\overline{abcdef}$$ chia hết cho $$6$$.

**Lời giải** *(dựa theo lời giải do Nhóm TTTH cung cấp).*

- Vì $$\overline{abcde} \vdots 5$$ nên $$e = 5$$.
- Vì $$\overline{ab}, \overline{abcd}, \overline{abcdef}$$ đều chẵn nên $$\{b; d; f\} = \{2; 4; 6\}$$, suy ra $$\{a; c\} = \{1; 3\}$$.
- Vì $$\overline{abc} \vdots 3$$ nên $$a + b + c = 4 + b \vdots 3$$, suy ra $$b = 2$$.
- Vì $$\overline{abcd} \vdots 4$$ nên $$(10c + d) \vdots 4$$. Do $$c \in \{1; 3\}$$ nên $$10c \equiv 2 \pmod{4}$$, suy ra $$d \equiv 2 \pmod{4}$$. Kết hợp $$\{d; f\} = \{4; 6\}$$ ta được $$d = 6$$ và $$f = 4$$.

Thử trực tiếp cả hai số **$$123654$$** và **$$321654$$** đều thỏa mãn. Vậy có đúng hai số là $$123654$$ và $$321654$$.

*Lưu Thị Thanh Hà*

---

**P294.** Cho tam giác $$ABC$$ cân tại $$B$$. Gọi $$M$$ là trung điểm $$CA$$. Phân giác của góc $$BMC$$ cắt $$BC$$ tại $$N$$. Đường thẳng qua $$N$$, vuông góc với $$AB$$, cắt $$AB$$ tại $$Q$$. Chứng minh rằng, $$MN^2 = NC \cdot NQ$$.

![Hình vẽ bài P294](/public/pi/tap3-so08/figures/p294-tam-giac-can-abc.svg)

**Lời giải** *(của người chấm bài).*

Gọi $$P$$ là giao điểm của $$NQ$$ và $$BM$$; $$I, J$$ lần lượt là hình chiếu vuông góc của $$N$$ trên $$MC, MB$$.

Vì $$\triangle ABC$$ cân tại $$B$$ và $$M$$ là trung điểm $$CA$$ nên $$\angle MBA = \angle MBC$$ và $$BM \perp CA$$, suy ra $$NI \parallel BM$$. Tứ giác $$BNJQ$$ nội tiếp (vì $$\angle NJB = \angle NQB = 90^\circ$$), nên

$$\angle JNQ = \angle JBQ = \angle MBC = \angle INC.$$

Mặt khác $$MN$$ là phân giác $$\angle BMC$$ nên $$NJ = NI$$. Suy ra $$\triangle NJP = \triangle NIC$$ (g.c.g), dẫn đến $$NP = NC$$ và $$JP = IC$$. Tứ giác $$MJNI$$ là hình vuông nên $$MJ = MI$$, từ đó $$MP = MC = MA$$. Do đó $$\triangle CPA$$ vuông cân tại $$P$$, và tứ giác $$AMPQ$$ nội tiếp (vì $$\angle AMP = \angle AQP = 90^\circ$$). Suy ra

$$\angle PQM = \angle PAM = 45^\circ = \angle PMN.$$

Vậy $$MN$$ tiếp xúc với đường tròn $$(PQM)$$ tại $$M$$, suy ra $$NM^2 = NP \cdot NQ = NC \cdot NQ$$.

*Hạ Vũ Anh*

---

**P295.** Có thể sắp xếp được hay không các số $$2, 3, \dots$$ thành một dãy số $$a_1, a_2, \dots, a_n, \dots$$ sao cho chỉ có một số hữu hạn các số tự nhiên $$n$$ thỏa mãn $$a_n > n$$?

**Lời giải** *(dựa theo lời giải của bạn Phạm Công Tài, lớp 12 Toán 1, trường THPT chuyên Hà Tĩnh).*

Giả sử có thể sắp xếp được như vậy. Gọi $$A$$ là tập tất cả các số tự nhiên $$n$$ thỏa mãn $$a_n > n$$. Vì $$a_1 \ge 2 > 1$$ nên $$1 \in A$$; $$A$$ hữu hạn khác rỗng nên có phần tử lớn nhất $$N$$. Đặt

$$M = \max\{a_1, a_2, \dots, a_N\}.$$

Với mọi $$n$$ thỏa mãn $$N < n \le M$$, ta có $$a_n \le n \le M$$ (do $$n \notin A$$). Vì thế

$$M = \max\{a_1, a_2, \dots, a_N, a_{N+1}, \dots, a_M\}.$$

Từ đó, $$a_n \ge 2$$ với mọi $$n \ge 1$$ và $$a_1, a_2, \dots, a_M$$ là $$M$$ số nguyên đôi một phân biệt nằm trong đoạn $$[2; M]$$ — điều này vô lý vì đoạn $$[2; M]$$ chỉ có $$M - 1$$ số nguyên. Vậy **không thể** sắp xếp được.

*Nguyễn Duy Thái Sơn*

---

**P296.** Cho $$ABCD$$ và $$XYZT$$ là hai hình vuông sao cho $$B, A$$ lần lượt nằm trên cạnh $$XY, XT$$, còn $$Z$$ nằm trên cạnh $$CD$$. Các đoạn thẳng $$ZY, ZT$$ theo thứ tự cắt $$BC, AD$$ tại các điểm $$E, F$$. Các đoạn thẳng $$ZY, ZT$$ theo thứ tự cắt $$CA, DB$$ tại các điểm $$M, N$$. Đoạn thẳng $$FM$$ cắt $$EN$$ tại $$P$$, đoạn thẳng $$XZ$$ cắt $$AB$$ tại $$Q$$. Chứng minh rằng, $$PQ \perp CD$$.

![Hình vẽ bài P296](/public/pi/tap3-so08/figures/p296-hai-hinh-vuong.svg)

**Lời giải** *(của người đề xuất bài toán).*

Gọi $$O$$ là tâm hình vuông $$ABCD$$. Vì $$\angle AXB = \angle AOB = 90^\circ$$ nên $$AOBX$$ nội tiếp, suy ra $$\angle TXO = \angle AXO = \angle ABO = 45^\circ = \angle OXY$$, nên $$O \in XZ$$. Vì $$\angle MON = \angle MZN = 90^\circ$$ nên $$OMZN$$ nội tiếp, suy ra $$\angle OMN = \angle OZN = 45^\circ = \angle OCD$$, nên $$MN \parallel CD \parallel AB$$.

Ta có $$\angle DFZ = \angle AFT = 90^\circ - \angle FAT = \angle XAB = \angle XOB = \angle DOZ$$, suy ra $$DFOZ$$ nội tiếp và $$\angle FOZ = 180^\circ - \angle FDZ = 90^\circ$$. Tương tự $$\angle EOZ = 90^\circ$$, nên $$E, O, F$$ thẳng hàng.

Tiếp theo, $$\angle OFZ = \angle ODZ = 45^\circ$$ và $$\angle OEZ = \angle OCZ = 45^\circ$$, nên $$\triangle FZE$$ vuông cân tại $$Z$$. Lại có $$AQOF$$ và $$QBEO$$ nội tiếp nên $$\angle OFQ = \angle OEQ = 45^\circ$$, suy ra $$QEZF$$ là hình vuông. Do đó $$F$$ là ảnh của $$Q$$ qua phép quay tâm $$O$$ góc $$90^\circ$$ ngược chiều kim đồng hồ.

Vì $$\triangle NOM$$ cũng vuông cân tại $$O$$ nên $$M$$ là ảnh của $$N$$ qua cùng phép quay đó. Suy ra $$MF \perp NQ$$; tương tự $$NE \perp QM$$. Do đó $$P$$ là trực tâm $$\triangle NQM$$, nên $$PQ \perp MN \parallel CD$$.

*Trần Quang Hùng*

---

**P297.** Cho số nguyên $$a$$ và số nguyên $$m > 2$$. Xét dãy số $$(x_n)$$, với $$x_0 = 0, x_1 = 1$$, và $$x_{n+2} = ax_{n+1} + x_n$$, với mọi $$n \ge 0$$. Chứng minh rằng:
a) Tồn tại số nguyên dương $$T$$ thỏa mãn $$x_{n+T} \equiv x_n \pmod{m}$$, với mọi $$n \in \mathbb{N}$$.
b) Nếu $$T$$ thỏa mãn điều kiện trên thì $$T$$ là số chẵn.

**Lời giải** *(dựa theo ý tưởng giải của bạn Trần Nguyễn Nam Hưng, lớp 11 Toán, trường PTNK, ĐHQG Tp. Hồ Chí Minh).*

a) Ký hiệu $$r_n$$ là số dư của $$x_n$$ khi chia cho $$m$$. Trong $$m^2 + 1$$ cặp $$(r_0, r_1), \dots, (r_{m^2}, r_{m^2+1})$$ có hai cặp bằng nhau $$(r_i, r_{i+1}) = (r_j, r_{j+1})$$ với $$0 \le i < j \le m^2$$. Đặt $$T = j - i > 0$$. Dùng hệ thức $$x_{k-1} = x_{k+1} - ax_k$$ truy ngược về $$0$$ ta được $$x_0 \equiv x_T \pmod{m}$$ và $$x_1 \equiv x_{1+T} \pmod{m}$$, từ đó quy nạp suy ra $$x_{n+T} \equiv x_n \pmod{m}$$ với mọi $$n \in \mathbb{N}$$.

b) Mở rộng dãy $$(x_n)$$ sang chỉ số âm bằng công thức $$x_n = x_{n+2} - ax_{n+1}$$ (với $$x_{-1} = 1$$). Tính tuần hoàn theo môđun $$m$$ vẫn đúng với mọi $$n \in \mathbb{Z}$$. Bằng quy nạp chứng minh được $$x_{-n} = x_n$$ nếu $$n$$ lẻ và $$x_{-n} = -x_n$$ nếu $$n$$ chẵn. Nếu $$T$$ lẻ thì $$x_{T-1} = -x_{1-T}$$, suy ra $$x_{-1} \equiv -x_1 \pmod{m}$$, hay $$1 \equiv -1 \pmod{m}$$, vô lý vì $$m > 2$$. Vậy $$T$$ chẵn.

*Hà Duy Hưng*

---

**P298.** Tính đến thời điểm bản thảo lên trang, Tòa soạn vẫn chưa nhận được một lời giải nào từ bạn đọc. Tác giả sẽ trao đổi với bạn đọc về bài toán này trong mục “Học cùng Pi” trong một số báo khác.

---

**P299.** Có $$n$$ tên cướp lấy được một thùng vàng, có tổng số $$m \times n$$ lạng vàng, trong đó $$m, n$$ là các số nguyên dương. Các thỏi vàng trong thùng có khối lượng (tính theo lạng) không đều nhau, tuy nhiên đều là các số nguyên dương. Hơn nữa, có một số nguyên dương $$r < m$$ với tính chất: mỗi thỏi vàng nặng không quá $$r + 1$$ lạng, và có ít nhất $$rn$$ thỏi vàng nặng $$1$$ lạng. Chứng minh rằng, bọn cướp có thể chia đều số vàng trên mà không cần phải cắt nhỏ các thỏi vàng.

**Lời giải** *(dựa theo lời giải của tác giả bài toán).*

Quy nạp theo $$n \in \mathbb{N}^*$$. Với $$n = 1$$ hiển nhiên đúng. Giả sử đúng đến $$n = k$$, xét $$n = k + 1$$:
- Nếu có thể chọn một số thỏi nặng hơn $$1$$ lạng có tổng bằng $$m$$ lạng, một tên cướp lấy phần này; $$k$$ tên còn lại chia đều $$mk$$ lạng còn lại (vẫn còn ít nhất $$r(k+1) > rk$$ thỏi $$1$$ lạng) theo giả thiết quy nạp.
- Nếu không thể chọn như vậy, xét phần gồm các thỏi nặng hơn $$1$$ lạng có tổng khối lượng nhỏ hơn $$m$$ lạng đạt giá trị lớn nhất là $$x$$ lạng:
  - *Trường hợp 1 ($$x < m - r$$):* Không còn thỏi nào nặng hơn $$1$$ lạng ngoài phần đã chọn (vì nếu thêm vào sẽ vẫn $$< m$$), nên toàn bộ các thỏi còn lại đều nặng $$1$$ lạng và dễ dàng chia đều.
  - *Trường hợp 2 ($$x \ge m - r$$):* Thêm không quá $$r$$ thỏi $$1$$ lạng vào phần đã chọn để đủ $$m$$ lạng cho một tên cướp; phần còn lại có tổng $$mk$$ lạng và ít nhất $$r(k+1) - r = rk$$ thỏi $$1$$ lạng, chia được theo giả thiết quy nạp.

*Hà Thanh*

---

**P300.** Cho hai đường tròn $$(O_1), (O_2)$$ có bán kính khác nhau và tiếp xúc ngoài với nhau. Đường thẳng $$\Delta$$ là một tiếp tuyến chung ngoài của $$(O_1), (O_2)$$, theo thứ tự tiếp xúc với $$(O_1), (O_2)$$ tại $$D, C$$. Một đường tròn $$\omega$$ thay đổi, đi qua $$C, D$$, tương ứng cắt lại $$(O_1)$$ và $$(O_2)$$ tại $$M$$ và $$N$$. Chứng minh rằng, khi $$\omega$$ thay đổi, nhưng luôn đi qua $$C, D$$, đường thẳng $$MN$$ luôn đi qua một điểm cố định.

![Hình vẽ bài P300](/public/pi/tap3-so08/figures/p300-hai-duong-tron-tiep-xuc.svg)

**Lời giải** *(của người chấm bài).*

Gọi $$S$$ là giao điểm cố định của $$CD$$ và $$O_1O_2$$; $$\Delta'$$ là tiếp tuyến chung ngoài thứ hai tiếp xúc với $$(O_1), (O_2)$$ tại $$A, B$$. Khi đó $$ABCD$$ là hình thang cân (nội tiếp).

Nếu $$M \equiv A$$ thì $$N \equiv B$$ (và ngược lại), nên $$MN$$ đi qua $$S$$. Xét $$M \not\equiv A, N \not\equiv B$$. Do $$MNCD$$ nội tiếp và $$AB, CD$$ tiếp xúc với $$(O_1), (O_2)$$, sử dụng góc định hướng:

$$(MN, MA) \equiv (MN, MD) + (MD, MA) \equiv (CN, CD) + (AD, AB) \equiv (BN, BC) + (BC, BA) \equiv (BN, BA) \pmod{\pi}.$$

Suy ra $$A, B, N, M$$ đồng viên, nên $$MN$$ là trục đẳng phương của $$\omega$$ và $$(ABNM)$$. Xét phương tích của $$S$$ đối với các đường tròn $$(ABCD)$$, $$(MNCD)$$ và $$(ABNM)$$:

$$P_{S/\omega} = \overline{SC} \cdot \overline{SD} = P_{S/(ABCD)} = \overline{SA} \cdot \overline{SB} = P_{S/(ABNM)}.$$

Vậy $$S$$ nằm trên trục đẳng phương $$MN$$ của $$\omega$$ và $$(ABNM)$$, hay $$MN$$ luôn đi qua điểm $$S$$ cố định.

*Hạ Vũ Anh*

---

## Danh sách học sinh có lời giải đúng

- **Khối THCS:** Trường THCS Nguyễn Trực, Thanh Oai, Tp. Hà Nội: *Lê Ngọc Tùng* (lớp 9A; P294); Trường THPT chuyên Hà Nội – Amsterdam, Hà Nội: *Nhữ Hà Xuân Anh* (lớp 8D; P294).
- **Khối THPT:** Trường THPT chuyên Bến Tre: *Đào Trọng Toàn* (lớp 10T; P292), *Trần Võ Tường Vinh* (lớp 10T; P293, P294); Trường THPT chuyên Nguyễn Huệ, Hà Nội: *Tạ Đức Duy* (lớp 11T1; P294, P296); Trường THPT chuyên Hà Tĩnh: *Phạm Công Tài* (lớp 12 Toán 1; P291, P295, P300); Trường THPT chuyên Lương Văn Chánh, Phú Yên: *Lê Khánh Huy* (lớp 12 Toán 1; P292), *Nguyễn Thanh Phúc* (lớp 10 Toán 1; P293, P294, P295, P296, P297, P300); Trường Phổ thông Năng khiếu – ĐHQG TP. Hồ Chí Minh: *Trần Nguyễn Nam Hưng* (lớp 11 Toán; P291, P292, P295, P296, P297).
