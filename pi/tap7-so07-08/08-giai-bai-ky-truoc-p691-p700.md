---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "08-giai-bai-ky-truoc-p691-p700"
section: "Thách thức Toán học"
title: "Giải bài kỳ trước (P691–P700)"
author: "Ban biên tập & bạn đọc"
pages: "21–28"
lang: vi
permalink: /pi/tap7-so07-08/08-giai-bai-ky-truoc-p691-p700/
---

Chuyên mục trình bày lời giải và bình luận cho $$10$$ bài toán P691–P700 đã đăng trên Tạp chí Pi số tháng 4/2023.

## P691 (Mức B)
**Đáp số:** $$769999$$.

*Tóm tắt lời giải.* Phân tích điều kiện về tổng các chữ số và tính chia hết, ta đánh giá cận trên cho số cần tìm theo từng hàng chữ số từ cao xuống thấp, rồi chỉ ra số lớn nhất thỏa mãn là $$769999$$.

## P692 (Mức B)
**Đáp số:** Số bi tối đa có thể lấy ra khỏi bảng là $$32$$ viên.

*Nhận xét của người chấm bài (Lê Huy).* Trong số các lời giải gửi về, chỉ có hai lời giải đúng và hoàn chỉnh; các lời giải khác thường mắc lỗi quen thuộc: mới chỉ chứng minh số bi lấy ra không vượt quá $$32$$ viên mà chưa chỉ ra một cách lấy (xây dựng ví dụ) đạt được đúng $$32$$ viên.

## P693 (Mức B)
**Đề bài.** Cho các số thực phân biệt $$a, b, c$$ thỏa mãn

$$\frac{(a+b)(b+c)(c+a)}{(a-b)(b-c)(c-a)} = \frac{23}{20}.$$

Tính

$$S = \frac{a}{a+b} + \frac{b}{b+c} + \frac{c}{c+a}.$$

*Lời giải (đáp án của Ban tổ chức VMTC 2023 — bình luận: Võ Quốc Bá Cẩn).* Đặt

$$x = \frac{a-b}{a+b}, \quad y = \frac{b-c}{b+c}, \quad z = \frac{c-a}{c+a}.$$

Ta có:

$$1 - x = \frac{2b}{a+b}, \quad 1 + x = \frac{2a}{a+b};$$

$$1 - y = \frac{2c}{b+c}, \quad 1 + y = \frac{2b}{b+c};$$

$$1 - z = \frac{2a}{c+a}, \quad 1 + z = \frac{2c}{c+a}.$$

Suy ra

$$(1-x)(1-y)(1-z) = (1+x)(1+y)(1+z) \iff x + y + z + xyz = 0.$$

Từ giả thiết $$xyz = \frac{20}{23}$$, suy ra $$x + y + z = -\frac{20}{23}$$. Do đó

$$S = \frac{1}{2}(x + y + z + 3) = \frac{1}{2}\left(3 - \frac{20}{23}\right) = \frac{49}{46}.$$

## P694 (Mức B)
**Đề bài.** Cho tập hợp $$S$$ gồm tất cả các số tự nhiên có ba chữ số. Chứng minh rằng trong $$106$$ số đôi một khác nhau tùy ý thuộc $$S$$, luôn tồn tại $$8$$ số sao cho có thể phân chia $$8$$ số này thành $$4$$ nhóm, mỗi nhóm có hai số, và các tổng hai số cùng nhóm bằng nhau.

*Lời giải.* Từ $$106$$ số đôi một khác nhau thuộc $$S$$, ta lập được

$$\frac{106 \cdot 105}{2} = 5565$$

nhóm đôi một khác nhau, mỗi nhóm gồm đúng hai số. Vì mỗi số có ba chữ số nên tổng hai số cùng nhóm thuộc đoạn số nguyên từ $$100 + 101 = 201$$ đến $$998 + 999 = 1997$$, tức là có $$1997 - 201 + 1 = 1797$$ giá trị có thể.

Theo nguyên lý Dirichlet, tồn tại ít nhất

$$\left\lfloor \frac{5565}{1797} \right\rfloor + 1 = 4$$

nhóm có tổng hai số cùng nhóm bằng nhau. Hơn nữa, bốn nhóm này đôi một không có phần tử chung, vì nếu hai nhóm $$\{x, t\}$$ và $$\{y, t\}$$ có cùng tổng thì $$x + t = y + t \implies x = y$$, mâu thuẫn với việc hai nhóm khác nhau. Vậy bốn nhóm đó cho ta $$8$$ số thỏa mãn đề bài. $$\blacksquare$$

## P695 (Mức B)
**Đề bài.** Tìm nghiệm nguyên dương của phương trình $$x^2 + 16 = 5^y$$.

*Lời giải.* Nếu $$y$$ lẻ thì $$5^y \equiv 5 \pmod{8}$$, trong khi $$x^2 + 16 \equiv x^2 \equiv 0, 1, 4 \pmod{8}$$, vô lý. Vậy $$y = 2k$$ chẵn ($$k \ge 1$$). Phương trình trở thành:

$$(5^k - x)(5^k + x) = 16.$$

Vì $$5^k + x > 5^k - x > 0$$ và hai thừa số cùng tính chẵn lẻ nên chúng đều là số chẵn. Xét các ước của $$16$$:
- $$5^k - x = 2, \; 5^k + x = 8 \implies 5^k = 5, \; x = 3 \implies k = 1, \; y = 2$$.
- $$5^k - x = 4, \; 5^k + x = 4 \implies x = 0$$ (loại).

Vậy nghiệm nguyên dương duy nhất là $$(x, y) = (3, 2)$$.

## P696 (Mức B)
**Đề bài.** Xét hình lục giác đều cạnh $$1$$ được phân chia hoặc chọn điểm sao cho tạo thành ít nhất $$3$$ tam giác có chu vi không nhỏ hơn $$3$$.

*Ý tưởng lời giải.* Sử dụng bất đẳng thức tam giác và đánh giá độ dài các đoạn nối giữa các đỉnh/điểm trên biên lục giác đều cạnh $$1$$ (đường chéo nhỏ dài $$\sqrt{3}$$, đường chéo lớn dài $$2$$), kết hợp nguyên lý Dirichlet để chỉ ra luôn tồn tại ít nhất $$3$$ tam giác có chu vi $$\ge 3$$.

## P697 (Mức A)
**Ý tưởng lời giải.** Bài toán bất đẳng thức đối xứng cho các số thực dương được giải gọn gàng bằng bất đẳng thức **AM–GM** kết hợp kỹ thuật đặt ẩn phụ chuẩn hóa và đánh giá từng số hạng bậc ba.

## P698 (Mức A)
**Ý tưởng lời giải.** Với $$m$$ số thực dương và tổng các căn bậc $$n$$, áp dụng bất đẳng thức **Hölder** (hoặc AM–GM suy rộng) để khử căn thức và đưa về dạng đánh giá tuyến tính theo tổng các số ban đầu.

## P699 (Mức A — Định lý Brokard)
**Ý tưởng lời giải.** Sử dụng tính chất **cực và đối cực** (hoặc tứ giác nội tiếp và phương tích – trục đẳng phương) để chứng minh trực tâm của tam giác tạo bởi các giao điểm đường chéo và cạnh đối của tứ giác nội tiếp trùng với tâm đường tròn ngoại tiếp — chính là nội dung **định lý Brokard** nổi tiếng.

## P700 (Mức A)
**Đề bài.** Có $$n+1$$ tấm thẻ ghi các số $$n^2, n^2 + 1, \dots, n^2 + n$$ được chia vào hai chiếc hộp màu xanh và màu đỏ.

*Ý tưởng lời giải.* Xét tổng các số trong mỗi hộp và sự chênh lệch lớn nhất có thể giữa hai tập con của $$\{n^2, n^2 + 1, \dots, n^2 + n\}$$. Bằng lập luận quy nạp và tính chất chia hết/đồng dư của tổng các số liên tiếp, ta chứng minh được điều kiện cần và đủ để tồn tại cách phân chia thỏa mãn đề bài.
