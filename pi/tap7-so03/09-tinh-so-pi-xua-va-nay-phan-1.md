---
layout: pi_article
issue_slug: "tap7-so03"
volume: 7
issue: "3"
year: 2023
slug: "tinh-so-pi-xua-va-nay-phan-1"
section: "Lịch sử Toán học"
title: "Tính số Pi: Xưa và nay — Phần I: Tính số Pi – Xưa"
author: "Tạ Duy Phượng, Đoàn Thị Lệ, Cung Thị Kim Thành, Mai Văn Thu, Nguyễn Hoàng Vũ"
pages: "44–51"
lang: vi
permalink: /pi/tap7-so03/tinh-so-pi-xua-va-nay-phan-1/
---

Một số vô tỷ rất quen thuộc và có nhiều ý nghĩa thực tế là tỷ số giữa chu vi đường tròn và đường kính của nó, lần đầu tiên được nhà toán học Anh William Jones (1675–1749) ký hiệu bằng chữ $$\pi$$ vào năm 1706 trong cuốn sách *Synopsis Palmariorum Matheseos* (*Nhập môn Toán học mới*). Chữ $$\pi$$ là chữ cái đầu tiên trong chữ Hy Lạp *periphereia* (viền ngoài, chu vi). Năm 1748, trong cuốn sách rất phổ biến, *Introductio in analysin infinitorum* (*Nhập môn Giải tích vô hạn*), Euler viết: *"để ngắn gọn, ta sẽ ký hiệu $$\pi$$ bằng một nửa chu vi của đường tròn bán kính bằng $$1$$"*. Từ đó $$\pi$$ được phổ biến ở châu Âu và ngày nay đã trở thành ký hiệu toán học quen thuộc với tất cả mọi người.

## Số Pi trước toán học Hy Lạp

Người Babylon (khoảng 1800–1600 trước Công nguyên) tính chu vi một đường tròn bằng ba lần đường kính của nó. Hơn nữa, họ còn chính xác hơn khi chọn diện tích hình tròn theo công thức $$S = \frac{L^2}{12}$$, trong đó $$L$$ là chu vi hình tròn. Như vậy, so với công thức đúng $$S = \frac{L^2}{4\pi}$$, giá trị $$\pi = 3$$ không chính xác với sai số gần $$5\%$$.

Bài toán 48 trong bản giấy cói Ahmes (*Ahmes Rhind Papyrus*, 1850 trước Công nguyên) phát biểu như sau: *Đường kính $$9$$ ke (đơn vị độ dài). Diện tích của hình tròn bằng bao nhiêu?*
*Giải:* Bỏ đi $$\frac{1}{9}$$ trong đường kính, cụ thể là $$1$$, còn $$8$$. Nhân $$8$$ với $$8$$, diện tích của nó là $$64$$.

Bài toán này cho thấy, người Ai Cập cổ đại đã tính diện tích $$S$$ của hình tròn có đường kính $$d$$ bằng diện tích hình vuông có cạnh bằng $$\frac{8}{9}d$$:

$$S = \left(d - \frac{1}{9}d\right)^2 = \left(\frac{8}{9}d\right)^2 = \frac{64}{81} d^2.$$

Từ đây ta có $$S = \frac{64}{81} d^2 \approx \frac{\pi d^2}{4}$$. Suy ra:

$$\pi \approx \frac{256}{81} \approx 3{,}16049.$$

Sai số của số này so với $$\pi \approx 3{,}14159$$ là gần $$0{,}6\%$$ và có phân số xấp xỉ là $$3\frac{1}{7} = \frac{22}{7} \approx 3{,}14286$$.

Nếu ta cắt ở $$4$$ góc của hình vuông cạnh $$9$$ (đơn vị dài) bốn tam giác vuông cân có cạnh góc vuông bằng $$3$$ thì hình bát giác nhận được (Hình 1) gần bằng diện tích hình tròn (có phần nằm trong, cũng có phần nằm ngoài). Diện tích hình bát giác là $$9^2 - 4 \times \frac{3 \times 3}{2} = 81 - 18 = 63 \approx 64 = \left(\frac{8}{9}d\right)^2$$ khi cho $$d = 9$$, là cơ sở để giải thích công thức tính diện tích hình tròn $$S = \frac{64}{81}d^2$$ của người Ai Cập.

Trong bài toán khác trên bảng đồng của người Babylon, số $$\pi$$ được chọn bằng $$\frac{25}{8} = 3{,}125$$. Khi đo đạc Đại kim tự tháp Giza (2500 trước Công nguyên), các nhà khảo cổ học đã nhận thấy người Ai Cập chọn số $$\pi$$ bằng $$\frac{22}{7} \approx 3{,}14$$. Người Do Thái cũng lấy $$\pi = 3$$, điều này được thấy trong kinh Cựu Ước, khi nói về bồn tắm tròn trong lâu đài của nhà vua Salomon.

## Số Pi trong toán học Hy Lạp

Thuật toán đầu tiên tính gần đúng số $$\pi$$ được nhà toán học Hy Lạp Archimedes (khoảng 287–212 trước Công nguyên) trình bày trong cuốn sách *Measurement of the Circle* (*Đo hình tròn*). Ông đã tính được:

$$3\frac{10}{71} < \pi < 3\frac{10}{70} \qquad (1)$$

bằng cách xét các đa giác đều $$96$$ cạnh nội tiếp và ngoại tiếp đường tròn như sau.

![Minh họa phương pháp Archimedes tính số Pi bằng đa giác nội tiếp và ngoại tiếp](/public/pi/tap7-so03/figures/hinh-06-tinh-so-pi-archimedes.svg)

Giả sử $$p_n$$ và $$P_n$$ là chu vi các đa giác đều $$n$$ cạnh nội tiếp và ngoại tiếp đường tròn chu vi $$C$$. Khi ấy ta có:

$$p_6 < p_{12} < p_{24} < p_{48} < p_{96} < \cdots < p_n < \cdots < C < \cdots < P_n < \cdots < P_{96} < P_{48} < P_{24} < P_{12} < P_6.$$

Dãy số $$\{p_n\}$$ là dãy số tăng, bị chặn trên bởi $$C$$ và $$\{P_n\}$$ là dãy số giảm bị chặn dưới bởi $$C$$. Do đó chúng có giới hạn và có thể chứng minh giới hạn chung của chúng là $$C$$.

Giả sử $$Z$$ là tâm hình tròn, và $$AB = 2t$$ và $$CD = 2s$$ tương ứng là độ dài một cạnh của các đa giác đều $$n$$ cạnh ngoại tiếp và nội tiếp hình tròn. Gọi $$M$$ là điểm giữa của $$AB$$, $$N$$ là điểm giữa của $$CD$$ và $$O$$ là giao điểm của tiếp tuyến tại điểm $$C$$ với $$MA$$ (Hình 2). Tương ứng $$OM = OC = t'$$ là nửa cạnh của đa giác đều $$2n$$ cạnh ngoại tiếp và $$MC = MD = 2s'$$ là cạnh của đa giác đều $$2n$$ cạnh nội tiếp đường tròn.

Vì $$ACO$$ và $$AMZ$$ là các tam giác vuông đồng dạng nên $$\frac{t'}{t - t'} = \frac{OC}{OA} = \frac{ZM}{ZA}$$. Theo Định lý Thales ta có $$\frac{s}{t} = \frac{NC}{MA} = \frac{CZ}{AZ}$$. Vì $$MZ = CZ$$ nên ta có:

$$\frac{t'}{t - t'} = \frac{s}{t} \implies t' = \frac{ts}{t + s}.$$

Vì các tam giác cân $$CMD$$ và $$COM$$ đồng dạng, nên ta có $$\frac{2s'}{2s} = \frac{t'}{2s'}$$, nghĩa là $$2{s'}^2 = st'$$.

Vì $$P_n$$ và $$p_n$$ là chu vi đa giác đều $$n$$ cạnh, $$P_{2n}$$ và $$p_{2n}$$ là chu vi đa giác đều $$2n$$ cạnh ngoại và nội tiếp hình tròn nên $$p_n = 2ns$$, $$P_n = 2nt$$, $$p_{2n} = 2ns'$$, $$P_{2n} = 2nt'$$.

Vậy $$P_{2n}$$ là trung bình điều hòa của $$p_n$$ và $$P_n$$:

$$P_{2n} = 2nt' = \frac{2nts}{t + s} = \frac{2nt \cdot 2ns}{2nt + 2ns} = \frac{p_n \cdot P_n}{p_n + P_n}, \qquad (2)$$

và $$p_{2n}$$ là trung bình nhân của $$p_n$$ và $$P_{2n}$$:

$$p_{2n} = 2ns' = 2n\sqrt{s \cdot t'} = \sqrt{2ns \cdot 2nt'} = \sqrt{p_n \cdot P_{2n}}. \qquad (3)$$

Bắt đầu từ $$n = 6$$: $$p_6 = 3d$$ và $$P_6 = 2\sqrt{3}d$$, trong đó $$d$$ là đường kính hình tròn, nhờ các công thức truy hồi $$(2)$$ và $$(3)$$, ta tìm được $$p_{96}$$ và $$P_{96}$$. Sử dụng đánh giá $$\frac{265}{153} < \sqrt{3} < \frac{1351}{780}$$, Archimedes tìm được tỷ số giữa chu vi đa giác đều $$96$$ cạnh và đường kính của hình tròn nội tiếp là:

$$14688 : 4673\frac{1}{2} = 3 + \frac{667\frac{1}{2}}{4673\frac{1}{2}} < 3\frac{1}{7} = 3\frac{10}{70},$$

và tỷ số giữa chu vi đa giác đều $$96$$ cạnh và đường kính của hình tròn ngoại tiếp là:

$$6336 : 2077\frac{1}{4} > 3\frac{10}{71}.$$

Vậy $$(1)$$ được chứng minh.

Ta cũng có thể tính toán cách khác như sau. Giả sử đường tròn tâm $$O$$ có bán kính bằng $$1$$. $$AB$$ là một cạnh của hình đa giác đều $$n$$ cạnh nội tiếp đường tròn, có độ dài là $$s_n$$. Trong tam giác $$OAB$$, kẻ $$OC$$ vuông góc với $$AB$$ cắt đường tròn tại $$D$$. Suy ra $$AD$$ và $$BD$$ là hai cạnh của đa giác đều $$2n$$ cạnh, có độ dài là $$s_{2n}$$ (Hình 3). Áp dụng định lý Pythagoras vào tam giác vuông $$ACD$$ và $$ACO$$ ta có:

$$AD^2 = AC^2 + (OD - \sqrt{OA^2 - AC^2})^2 \implies s_{2n}^2 = \left(\frac{s_n}{2}\right)^2 + \left(1 - \sqrt{1 - \left(\frac{s_n}{2}\right)^2}\right)^2 = 2 - \sqrt{4 - s_n^2}.$$

Suy ra:

$$s_{2n} = \sqrt{2 - \sqrt{4 - s_n^2}}. \qquad (4)$$

Sử dụng công thức $$(4)$$, với hình lục giác đều có cạnh bằng bán kính và bằng $$1$$, ta được:

$$s_{12} = \sqrt{2 - \sqrt{4 - 1}} = \sqrt{2 - \sqrt{3}}, \quad s_{24} = \sqrt{2 - \sqrt{2 + \sqrt{3}}}, \quad s_{48} = \sqrt{2 - \sqrt{2 + \sqrt{2 + \sqrt{3}}}},$$

$$s_{96} = \sqrt{2 - \sqrt{2 + \sqrt{2 + \sqrt{2 + \sqrt{3}}}}}.$$

Tỷ số chu vi của đa giác đều $$96$$ cạnh nội tiếp trên đường kính hình tròn bằng:

$$\frac{96 s_{96}}{2} = 48\sqrt{2 - \sqrt{2 + \sqrt{2 + \sqrt{2 + \sqrt{3}}}}} \approx 3{,}1410332.$$

Tương tự cho đa giác đều ngoại tiếp, ta có:

$$S_{2n} = \frac{2\sqrt{4 + S_n^2} - 4}{S_n} \quad \text{hoặc} \quad S_n = \frac{2 s_n}{\sqrt{4 - s_n^2}}. \qquad (5)$$

Bắt đầu với lục giác đều ngoại tiếp một đường tròn ($$S_6 = \frac{2}{\sqrt{3}}$$), từ $$(5)$$ tính được tỷ số chu vi của đa giác đều $$96$$ cạnh ngoại tiếp so với đường kính hình tròn là $$\frac{96 S_{96}}{2} \approx 3{,}14271315$$.

Khoảng năm 150 Công nguyên, nhà bác học Ptolemy, trong tác phẩm *Almagest*, dựa trên bảng tính các cung (*Table of Chords*), đã dùng biểu diễn gần đúng số Pi dưới dạng phân số sáu mươi:

$$3 + \frac{8}{60} + \frac{30}{60^2} = \frac{377}{120} \approx 3{,}141666667.$$

---

## Số Pi trong toán học Trung Quốc

Lúc đầu, người Trung Quốc chấp nhận giá trị $$\pi = 3$$. Đầu thế kỷ II, Trương Hành (Zhang Heng, 78–139) tìm được $$\pi \approx \sqrt{10} \approx 3{,}162$$. Bằng cách nội tiếp hình tròn bởi hình lục giác đều và gấp đôi số cạnh, Lưu Huy (Liu Hui, 220–280) trong cuốn sách *Cửu chương toán thuật* (263) đã tìm được $$\pi \approx 3{,}14$$ và sử dụng đa giác $$3072$$ cạnh để nhận được $$\pi \approx 3{,}14159$$. Tổ Xung Chi (Zu Chongzhi, 429–500), sử dụng thuật toán của Lưu Huy cho đa giác $$12288 = 3 \cdot 2^{12}$$ cạnh, đã tìm được:

$$3{,}1415926 < \pi < 3{,}1415927,$$

và ông chọn $$\pi \approx \frac{355}{113}$$ (gọi là mật suất) và $$\pi \approx \frac{22}{7}$$ (ước suất).

---

## Số Pi trong toán học Việt Nam

Lương Thế Vinh (1441–1497, [4]) và các nhà toán học sau ông, cho đến thế kỷ XVIII, chọn $$\pi = 3$$. Nguyễn Hữu Thận (1757–1831, [3]) đã sử dụng giá trị của số $$\pi$$ đúng đến $$8$$ chữ số thập phân ($$\pi = 3{,}14159265$$), trong khi sách *Tắt toán chỉ nam* của Nguyễn Cẩn in năm 1902 [1], sau Nguyễn Hữu Thận 80 năm vẫn dùng số $$\pi$$ bằng $$3{,}14$$ hoặc $$3{,}1416$$. Tương tự, Phạm Gia Kỳ, trong *Đại thành toán học chỉ minh* [2] viết khoảng 1840 cũng chỉ dùng $$\pi$$ bằng $$3{,}14$$ hoặc $$3{,}1416$$.

Quan hệ giữa đường kính và chu vi (thông qua số $$\pi$$) được Nguyễn Hữu Thận gọi là *định luật chu vi vòng kính*:

> *Định luật chu vi đường kính bằng:*
> Đường kính $$100000000$$, chu vi $$314159265$$.
> Lại có chu vi $$p = 100000000$$, đường kính $$31830988$$.

*Giải thích.* Nếu lấy $$\pi = 3{,}14159265$$, đường kính $$d = 100000000$$ thì chu vi đường tròn $$p = d\pi = 314159265$$ (chính xác đến $$8$$ chữ số). Nếu cho chu vi $$p = 100000000$$ thì đường kính $$d = \frac{100000000}{3{,}14159265} \approx 31830988$$ (chính xác đến $$8$$ chữ số).

Nguyễn Hữu Thận cũng viết *Phép rút gọn chu vi, đường kính*:
- Đường kính $$7$$, chu vi $$22$$ (sai số $$\lvert 22 - 7\pi \rvert \approx 0{,}00885$$);
- Đường kính $$50$$, chu vi $$157$$ (sai số $$\lvert 50\pi - 157 \rvert \approx 0{,}07963$$);
- Đường kính $$113$$, chu vi $$355$$ (sai số $$\lvert 355 - 113\pi \rvert \approx 0{,}00003$$ — chính xác nhất).

Ngoài ra, ông còn nêu rõ các định luật liên hệ giữa diện tích hình vuông và diện tích hình tròn (cả trường hợp bằng nhau về kích thước lẫn trường hợp bằng nhau về diện tích, với các cặp số $$100000000 \leftrightarrow 78539816$$, $$100000000 \leftrightarrow 127323954$$, $$100000000 \leftrightarrow 88622692$$, $$100000000 \leftrightarrow 112837916$$). Như vậy có thể khẳng định Nguyễn Hữu Thận (1757–1831) là người Việt Nam đầu tiên có cảm nhận toán học về số vô tỷ và giới hạn thông qua quan hệ giữa số $$\pi$$ và diện tích các đa giác đều nội, ngoại tiếp hình tròn khi gấp đôi số cạnh.

---

## Tiếp tục tính gần đúng số Pi

- Tính toán thiên văn trong *Siddhantas* (Ấn Độ, thế kỷ IV trước Công nguyên) dùng xấp xỉ $$\pi \approx \frac{3927}{1250} = 3{,}1416$$; nhà thiên văn Ấn Độ Aryabhata (476–550) sử dụng giá trị $$\pi = 3{,}1416$$.
- Fibonacci vào năm 1220 đã tính được $$\pi = 3{,}1418$$ độc lập với Archimedes.
- Mãi 8 thế kỷ sau Tổ Xung Chi, kỷ lục mới bị phá bởi nhà toán học Ba Tư Al-Kāshānī (1370–1450) với đa giác đều $$805\,306\,368$$ cạnh, tìm được số $$\pi$$ đúng tới $$17$$ chữ số ($$3{,}1415926535897932$$). Al-Kāshānī còn dự đoán $$\pi$$ là số vô tỷ (được chứng minh bởi Johann Heinrich Lambert năm 1761).
- Năm 1578, nhà toán học Pháp François Viète tính chính xác số $$\pi$$ đến $$9$$ chữ số nhờ sử dụng đa giác $$3 \times 2^{17}$$ cạnh dựa trên công thức:

$$\frac{2}{\pi} = \cos\frac{\pi}{4} \cdot \cos\frac{\pi}{8} \cdot \cos\frac{\pi}{16}\cdots = \sqrt{\frac{1}{2}} \cdot \sqrt{\frac{1}{2}\left(1 + \sqrt{\frac{1}{2}}\right)} \cdot \sqrt{\frac{1}{2}\left(1 + \sqrt{\frac{1}{2}\left(1 + \sqrt{\frac{1}{2}}\right)}\right)}\cdots \qquad (6)$$

- Năm 1593, Adriaan van Roomen tính xấp xỉ $$\pi$$ đến $$15$$ chữ số; năm 1596, Ludolph van Ceulen tính $$\pi$$ xấp xỉ đến $$35$$ chữ số; năm 1621, Willebrord Snellius đạt $$34$$ chữ số; năm 1630, Christoph Grienberger đạt $$38$$ chữ số bằng đa giác đều $$10^{40}$$ cạnh.
- Từ năm 1699, số $$\pi$$ được tính gần đúng bằng chuỗi lũy thừa và công cụ giải tích (sẽ trình bày trong Phần II).

## Biểu diễn số Pi dưới dạng phân số liên tục

Số $$\pi$$ có thể biểu diễn dưới dạng phân số liên tục như sau:

$$\pi = 3 + \cfrac{1}{7 + \cfrac{1}{15 + \cfrac{1}{1 + \cfrac{1}{292 + \cfrac{1}{1 + \cdots}}}}}$$

Cắt cụt phân số này ta lần lượt được các phân số xấp xỉ rất quen thuộc trong lịch sử:

$$3, \quad \frac{22}{7}, \quad \frac{333}{106}, \quad \frac{355}{113}, \dots$$

## Tài liệu trích dẫn

[1] Nguyễn Cẩn (1902), *Tắt toán chỉ nam*, Thư viện Viện nghiên cứu Hán Nôm, A.1031.
[2] Phạm Gia Kỳ (~1840), *Đại thành toán học chỉ minh*, Thư viện Viện nghiên cứu Hán Nôm, A.1555.
[3] Nguyễn Hữu Thận (1829), *Ý trai toán pháp nhất đắc lục*, Thư viện Viện nghiên cứu Hán Nôm, VHv.1184, A.1336.
[4] Lương Thế Vinh, *Đại thành toán pháp*, Thư viện Viện nghiên cứu Hán Nôm, A.2931 và VHv.1333.
[5] David M. Burton, *The History of Mathematics: An Introduction*, 7th Edition, McGraw-Hill, 2011.
[6] Heinrich Dörrie, *100 Great Problems of Elementary Mathematics*, Dover Publications, 1965.
[7] Thomas Heath, *A History of Greek Mathematics*, Oxford at the Clarendon Press, 1921.
[8] Lam Lay-Yong and Ang Tian-Se, *Circle Measurements in Ancient China*, Historia Mathematica, 13 (1986), 325–340.
[9] A. Volkov, *Calculation of $$\pi$$ in ancient China: From Liu Hui to Zu Chongzhi*, Historia Scientiarum, Vol. 4 (1994), No. 2, 139–157.
