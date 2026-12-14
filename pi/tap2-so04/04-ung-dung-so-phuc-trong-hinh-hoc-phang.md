---
layout: pi_article
issue_slug: "tap2-so04"
volume: 2
issue: 4
year: 2018
slug: "ung-dung-so-phuc-trong-hinh-hoc-phang"
section: "Giải toán cùng bạn"
title: "Ứng dụng số phức trong hình học phẳng"
author: "Nguyễn Hùng Sơn"
pages: "14-17"
lang: vi
permalink: /pi/tap2-so04/ung-dung-so-phuc-trong-hinh-hoc-phang/
---

Khi lời giải hình học cổ điển trở nên phức tạp, phương pháp dùng số phức là một công cụ hình học giải tích hiệu quả và đẹp mắt. Số phức được Rafael Bombelli (Bobielli) phát minh, Gerolamo Cardano lần đầu dùng để giải phương trình bậc ba ở thế kỷ XVI, và được D'Alembert, Euler, Gauss hoàn thiện. Trong phương pháp này, mỗi điểm $$A, B, C, D, \dots$$ trên mặt phẳng tương ứng với một số phức $$a, b, c, d, \dots$$.

## 1. Các tính chất cơ bản

- Mỗi số phức $$a \in \mathbb{C}$$ tương ứng với vector $$\overrightarrow{OA}$$ trên mặt phẳng phức, được biểu diễn qua phần thực và phần ảo, hoặc qua độ dài (module) và góc quay (argument).
- Tổng $$a + b$$ tương ứng với tổng vector $$\overrightarrow{OA} + \overrightarrow{OB}$$; vector $$\overrightarrow{AB}$$ ứng với $$b - a$$; trung điểm đoạn $$AB$$ ứng với $$\frac{a + b}{2}$$.
- Tích hai số phức có độ dài bằng tích hai độ dài và góc quay bằng tổng hai góc quay. Đặc biệt, $$iz$$ là ảnh của $$z$$ qua phép quay góc $$90^\circ$$.
- Số phức liên hợp $$\bar{z}$$ đối xứng với $$z$$ qua trục hoành; $$z$$ là số thực khi và chỉ khi $$z = \bar{z}$$. Ta có $$\overline{z + w} = \bar{z} + \bar{w}$$, $$\overline{z \cdot w} = \bar{z} \cdot \bar{w}$$, $$\lvert z \rvert^2 = z \cdot \bar{z}$$, và nếu $$\lvert z \rvert = 1$$ thì $$z^{-1} = \bar{z}$$.

## 2. Các công thức và định lý

Giả sử $$A, B, C, D, \dots$$ là các điểm trên mặt phẳng phức với tọa độ phức $$a, b, c, d, \dots$$ tương ứng:

- $$AB \parallel CD \iff \frac{a - b}{\bar{a} - \bar{b}} = \frac{c - d}{\bar{c} - \bar{d}}$$.
- $$A, B, C$$ thẳng hàng $$\iff \frac{a - b}{\bar{a} - \bar{b}} = \frac{b - c}{\bar{b} - \bar{c}}$$.
- $$AB \perp CD \iff \frac{a - b}{\bar{a} - \bar{b}} = -\frac{c - d}{\bar{c} - \bar{d}}$$.
- Hai góc định hướng $$\angle ABC$$ và $$\angle A'B'C'$$ bằng nhau (modulo $$\pi$$) $$\iff \frac{a - b}{c - b} : \frac{a' - b'}{c' - b'} \in \mathbb{R}$$. Do đó, bốn điểm $$A, B, C, D$$ cùng thuộc một đường tròn $$\iff \frac{a - c}{b - c} : \frac{a - d}{b - d} \in \mathbb{R}$$.
- Hai tam giác $$ABC$$ và $$A'B'C'$$:
  - đồng dạng cùng hướng $$\iff \frac{a - b}{c - b} = \frac{a' - b'}{c' - b'}$$;
  - đồng dạng ngược hướng $$\iff \frac{a - b}{c - b} = -\frac{\overline{a'} - \overline{b'}}{\overline{c'} - \overline{b'}}$$.
- Cho tam giác $$ABC$$ nội tiếp đường tròn đơn vị, khi đó trực tâm $$H$$, trọng tâm $$G$$ và tâm đường tròn Euler (đường tròn 9 điểm) $$E$$ có biểu diễn:

$$h = a + b + c, \qquad g = \frac{a + b + c}{3}, \qquad e = \frac{a + b + c}{2}.$$

- Nếu $$\triangle ABC$$ nội tiếp đường tròn đơn vị, luôn tồn tại các số phức $$a, b, c$$ sao cho $$a^2, b^2, c^2$$ là các đỉnh $$A, B, C$$, còn $$-bc, -ca, -ab$$ là trung điểm các cung $$BC, CA, AB$$ (không chứa $$A, B, C$$ tương ứng). Khi đó tâm nội tiếp $$I$$ và tâm bàng tiếp $$I_a$$ có biểu diễn:

$$i = -bc - ca - ab, \qquad i_a = ab - bc + ca$$

(tương tự cho $$I_b$$ và $$I_c$$).

Ngoài ra, trên đường tròn đơn vị ta có các công thức rút gọn hữu ích:

- Nếu $$A, B$$ nằm trên đường tròn đơn vị thì $$\frac{a - b}{\bar{a} - \bar{b}} = -ab$$.
- Điểm $$z$$ thuộc dây cung $$AB$$ của đường tròn đơn vị $$\iff z = \frac{a + b - \bar{z}}{ab}$$. Tiếp tuyến tại $$C$$ có phương trình $$z = \frac{2c - \bar{z}}{c^2}$$.
- Hình chiếu vuông góc $$Z'$$ của điểm $$Z$$ bất kỳ lên dây cung $$AB$$ của đường tròn đơn vị:

$$z' = \frac{a + b + z - ab\bar{z}}{2}.$$

- Giao điểm $$z$$ của hai dây cung $$AB$$ và $$CD$$ của đường tròn đơn vị:

$$z = \frac{ab(c + d) - cd(a + b)}{ab - cd}.$$

Đặc biệt, giao điểm $$z$$ của hai tiếp tuyến với đường tròn đơn vị tại $$A, B$$ là:

$$z = \frac{2ab}{a + b}.$$

## Một số ví dụ minh họa

**Ví dụ 1.** Cho 2 điểm cố định $$B, C$$ và $$A$$ là một điểm bất kỳ trên nửa mặt phẳng xác định bởi $$BC$$. Dựng ra phía ngoài tam giác $$ABC$$ các hình vuông $$ABDE$$ và $$ACFG$$. Gọi $$M$$ và $$N$$ là trung điểm các đoạn $$DG$$ và $$EF$$. Chứng minh rằng:
a) $$DF$$ luôn đi qua 1 điểm cố định.
b) Độ dài đoạn $$MN$$ là đại lượng cố định không phụ thuộc vào vị trí của điểm $$A$$.

**Lời giải.**

*Câu a:* Không mất tính tổng quát đặt $$b = -1$$ và $$c = 1$$.

![Ví dụ 1a](/public/pi/tap2-so04/figures/so-phuc-vd1a.svg)

Khi đó $$d - b = i(a - b)$$ và $$f - c = -i(a - c)$$, suy ra $$d + 1 = ia + i$$ và $$f - 1 = -ia + i$$. Do đó $$d + f = 2i$$, hay $$\frac{d + f}{2} = i$$. Vậy trung điểm đoạn $$DF$$ là điểm cố định $$i$$.

*Câu b:* Đặt $$a = 0$$ để tính toán gọn hơn.

![Ví dụ 1b](/public/pi/tap2-so04/figures/so-phuc-vd1b.svg)

Lúc đó $$g = ic$$, $$f = c + ic$$, $$b = ie$$ và $$d = e + ie$$. Trung điểm $$M, N$$ có tọa độ phức:

$$m = \frac{(e + ie) + ic}{2}, \qquad n = \frac{e + (c + ic)}{2}.$$

Từ đó suy ra:

$$\overrightarrow{MN} = n - m = \frac{e + c + ic - e - ie - ic}{2} = \frac{c - ie}{2} = \frac{c - b}{2} = \frac{1}{2}\overrightarrow{BC}.$$

Suy ra $$MN : BC = 1 : 2$$ (không đổi).

**Ví dụ 2.** Cho $$A_0A_1A_2A_3A_4A_5A_6$$ là thất giác đều. Chứng minh rằng:

$$\frac{1}{A_0A_1} = \frac{1}{A_0A_2} + \frac{1}{A_0A_3}.$$

**Lời giải.** Đặt $$a_k = \omega^{2k}$$ với $$\omega = \cos\frac{2\pi}{14} + i\sin\frac{2\pi}{14}$$ và $$0 \le k \le 6$$. Gọi $$a_1'$$ là ảnh của phép quay $$a_1$$ quanh $$a_0 = 1$$ góc $$\frac{2\pi}{14}$$, và $$a_2'$$ là ảnh của phép quay $$a_2$$ quanh $$a_0 = 1$$ góc $$\frac{2\pi}{7}$$. Ta thấy $$a_1'$$ và $$a_2'$$ cùng nằm trên đường thẳng qua $$a_0 = 1$$ và $$a_3$$. Do đó chỉ cần chứng minh:

$$\frac{1}{a_1' - 1} = \frac{1}{a_2' - 1} + \frac{1}{a_3 - 1}.$$

Vì $$a_1' - 1 = \omega^2(a_1 - 1) = \omega^2(\omega^2 - 1)$$ và $$a_2' - 1 = \omega(a_2 - 1) = \omega(\omega^4 - 1)$$, đẳng thức cần chứng minh trở thành:

$$\frac{1}{\omega^2(\omega^2 - 1)} = \frac{1}{\omega(\omega^4 - 1)} + \frac{1}{\omega^6 - 1},$$

tương đương với

$$\omega^6 + \omega^4 + \omega^2 + 1 = \omega^5 + \omega^3 + \omega.$$

Do $$\omega^{14} = 1$$ nên $$\omega^7 = -1$$, suy ra $$\omega^5 = -\omega^{12}$$, $$\omega^3 = -\omega^{10}$$, $$\omega = -\omega^8$$. Đẳng thức trở thành:

$$\omega^{12} + \omega^{10} + \omega^8 + \omega^6 + \omega^4 + \omega^2 + 1 = 0,$$

hiển nhiên đúng vì vế trái bằng $$\frac{\omega^{14} - 1}{\omega^2 - 1} = 0$$.

**Ví dụ 3.** Cho tam giác $$ABC$$ và $$P$$ là điểm bất kỳ trong mặt phẳng. Gọi $$a, b, c$$ là chiều dài các cạnh $$BC, CA, AB$$. Chứng minh rằng:

$$a\lvert PB \rvert \lvert PC \rvert + b\lvert PC \rvert \lvert PA \rvert + c\lvert PA \rvert \lvert PB \rvert \ge abc.$$

**Lời giải.** Chọn $$P$$ làm gốc tọa độ và gọi $$x, y, z$$ là các số phức ứng với $$A, B, C$$. Ta có hằng đẳng thức:

$$\frac{xy}{(z - x)(z - y)} + \frac{yz}{(x - y)(x - z)} + \frac{zx}{(y - x)(y - z)} = 1.$$

Lấy module hai vế và áp dụng bất đẳng thức tam giác:

$$\frac{\lvert x \rvert \lvert y \rvert}{\lvert z - x \rvert \lvert z - y \rvert} + \frac{\lvert y \rvert \lvert z \rvert}{\lvert x - y \rvert \lvert x - z \rvert} + \frac{\lvert z \rvert \lvert x \rvert}{\lvert y - x \rvert \lvert y - z \rvert} \ge 1.$$

Thay $$\lvert x - y \rvert = c$$, $$\lvert y - z \rvert = a$$, $$\lvert z - x \rvert = b$$ ta được:

$$\frac{\lvert PA \rvert \lvert PB \rvert}{ab} + \frac{\lvert PB \rvert \lvert PC \rvert}{bc} + \frac{\lvert PC \rvert \lvert PA \rvert}{ac} \ge 1,$$

tương đương với điều phải chứng minh.

## 3. Điểm mạnh và điểm yếu

**Điểm mạnh:**
- Đường tròn đơn vị: các bài toán có sẵn một đường tròn (ngoại tiếp tam giác, nội tiếp tam giác) dễ đưa về đường tròn đơn vị.
- Các điểm đặc biệt trong tam giác có công thức gọn gàng.
- Trung điểm (trung bình cộng), góc và phép quay, tính song song hoặc vuông góc, tam giác đồng dạng đều xử lý thuận lợi.

**Điểm yếu:**
- Nhiều đường tròn: điều kiện 4 điểm đồng viên thường dẫn đến biểu thức phức tạp.
- Giao điểm hai đường thẳng bất kỳ (ngoài giao điểm dây cung đường tròn đơn vị) thường rắc rối.
- Khoảng cách tổng quát: thường phải dùng căn số hoặc bình phương hai vế.

## 4. Bài tập tự rèn luyện

1. Hãy chứng minh định lý Napoleon bằng phương pháp số phức: Trên các cạnh của tam giác bất kỳ, dựng ra phía ngoài các tam giác đều. Chứng minh tâm các tam giác đều đó cũng là đỉnh của một tam giác đều.
2. Cho tam giác nhọn $$ABC$$ và $$P$$ là một điểm bên trong tam giác đó. Chứng minh rằng

$$a\lvert PB \rvert \lvert PC \rvert + b\lvert PC \rvert \lvert PA \rvert + c\lvert PA \rvert \lvert PB \rvert = abc$$

khi và chỉ khi $$P$$ là trực tâm tam giác $$ABC$$. *(Chinese Mathematical Olympiad 1998)*
3. Cho $$P$$ là điểm bất kỳ trên cung nhỏ $$A_{n-1}A_0$$ của đường tròn ngoại tiếp đa giác đều $$A_0A_1\dots A_{n-1}$$. Gọi $$h_1, h_2, \dots, h_n$$ lần lượt là khoảng cách từ $$P$$ đến các cạnh $$A_0A_1, A_1A_2, \dots, A_{n-1}A_0$$. Chứng minh rằng

$$\frac{1}{h_1} + \frac{1}{h_2} + \cdots + \frac{1}{h_{n-1}} = \frac{1}{h_n}.$$

### Tài liệu tham khảo

[1] Marko Radovanovic, *Complex Numbers in Geometry*, www.imomath.com
