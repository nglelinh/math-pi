---
layout: pi_article
issue_slug: "tap7-so09"
volume: 7
issue: "9"
year: 2023
slug: "goc-toan-olympic"
section: "Các kỳ thi Toán"
title: "Góc Toán Olympic"
pages: "56–57"
lang: vi
permalink: /pi/tap7-so09/goc-toan-olympic/
---

## Lời giải các bài toán kỳ thi Olympic Toán học trẻ của Thổ Nhĩ Kỳ (số 5/2023)

**OC40.** Cho $$x, y, z$$ là các số thực dương với $$x < 1$$. Chứng minh rằng

$$xy + y + 2z > 4\sqrt{xyz}.$$

*Lời giải.* Trong bài này có thể dùng giả thiết $$x < 1$$ theo các cách khác nhau dẫn đến những lời giải khác nhau.

- **Lời giải 1:** Do $$x < 1$$ ta có $$z > xz$$. Kết hợp với bất đẳng thức Cauchy, ta thu được

  $$xy + y + 2z > xy + y + z + zx = (x + 1)(y + z) \ge 2\sqrt{x} \cdot 2\sqrt{yz} = 4\sqrt{xyz}.$$

- **Lời giải 2:** Theo bất đẳng thức Cauchy, ta có

  $$xy + y + 2z = (x + 1)y + 2z \ge 2\sqrt{(x + 1)y \cdot 2z}.$$

  Từ giả thiết $$x < 1$$ ta có $$x + 1 > 2x$$, như vậy

  $$xy + y + 2z \ge 2\sqrt{(x + 1)y \cdot 2z} > 2\sqrt{2x \cdot y \cdot 2z} = 4\sqrt{xyz}.$$

---

**OC41.** Trong một trường có $$101$$ học sinh, mỗi học sinh có ít nhất một người bạn thân trong số các học sinh khác của trường. Chứng minh rằng với mọi số nguyên $$n$$ thỏa mãn $$2 \le n \le 101$$, ta có thể chọn một nhóm gồm $$n$$ học sinh sao cho mỗi học sinh này có ít nhất một bạn thân trong số $$n - 1$$ học sinh khác được chọn. (Biết rằng nếu $$A$$ là bạn thân của $$B$$ thì $$B$$ cũng là bạn thân của $$A$$.)

*Lời giải.* Với $$n = 2$$, kết luận đúng vì ta chỉ cần chọn ra $$1$$ học sinh cùng với $$1$$ bạn thân của người đó.

Nếu ta gọi $$d_i$$ là số bạn thân mà học sinh thứ $$i$$ có thì tổng $$S = \sum_{i=1}^{101} d_i$$ phải là số chẵn vì mỗi cặp bạn thân được tính $$2$$ lần trong tổng (ai biết về lý thuyết đồ thị sẽ nhận ra đây là một kết quả quen thuộc, thường được gọi là *Bổ đề bắt tay*). Như vậy không thể xảy ra trường hợp mỗi học sinh chỉ có đúng $$1$$ bạn thân vì khi đó $$S = 101$$ là số lẻ. Do đó, ta có thể chọn ra một bạn $$A$$ có ít nhất $$2$$ bạn thân. Nhóm gồm bạn $$A$$ và $$2$$ bạn thân của $$A$$ thỏa mãn điều kiện đầu bài, tức là kết luận đúng với $$n = 3$$.

Ta sẽ chứng minh rằng từ nhóm $$G$$ bất kỳ gồm $$m < 100$$ học sinh thỏa mãn đầu bài, ta luôn có thể thêm vào $$2$$ học sinh nữa để nhận được nhóm cũng thỏa mãn đầu bài. Thật vậy, xét hai học sinh $$A, B$$ không thuộc $$G$$. Nếu $$A$$ hoặc $$B$$ có một bạn thân không nằm trong $$G$$ thì ta có $$1$$ cặp bạn thân không thuộc $$G$$; bổ sung cặp bạn thân này vào $$G$$ ta được nhóm mới vẫn thỏa mãn đầu bài. Trường hợp còn lại, cả $$A$$ và $$B$$ đều phải có bạn thân trong $$G$$, lúc này nhóm $$G \cup \{A, B\}$$ hiển nhiên thỏa mãn đầu bài.

Như vậy, xuất phát với nhóm gồm $$2$$ hoặc $$3$$ học sinh thỏa mãn đầu bài ta có thể xây dựng được nhóm $$n$$ học sinh thỏa mãn đầu bài với mọi $$2 \le n \le 101$$.

---

**OC42.** Cho $$m, n, a, k$$ là các số nguyên dương với $$k > 1$$ sao cho đẳng thức sau thỏa mãn

$$5^m + 63n + 49 = a^k.$$

Tìm giá trị nhỏ nhất của $$k$$.

*Lời giải.* Ta sẽ chứng minh trường hợp $$k = 2, 3, 4$$ không xảy ra.

Giả sử $$k = 2$$, xét đẳng thức $$5^m + 63n + 49 = a^2$$. Xét modulo $$7$$ ta có

$$5^m \equiv a^2 \equiv 0, 1, 2, 4 \pmod{7}.$$

Do $$5^6 \equiv 1 \pmod{7}$$, ta nhận được $$m \equiv 0, 2, 4 \pmod{6}$$. Như vậy $$m$$ là số chẵn. Tiếp tục xét modulo $$3$$ ta có

$$5^m + 63n + 49 \equiv (-1)^m + 1 \equiv 2 \pmod{3}.$$

Tuy nhiên điều này dẫn đến $$a^2 \equiv 2 \pmod{3}$$, mâu thuẫn.

Giả sử $$k = 3$$. Xét modulo $$7$$, ta có

$$5^m \equiv a^3 \equiv 0, 1, 6 \pmod{7}.$$

Từ đó suy ra $$m \equiv 0, 3 \pmod{6}$$, tức là $$m = 3l$$. Tiếp tục xét modulo $$9$$, ta có

$$5^m + 63n + 49 \equiv (5^3)^l + 4 \equiv (-1)^l + 4 \equiv 3, 5 \pmod{9}.$$

Tuy nhiên điều này dẫn đến mâu thuẫn vì $$a^3 \equiv 0, 1, 8 \pmod{9}$$.

Do trường hợp $$k = 2$$ không xảy ra nên $$k = 4$$ cũng không xảy ra vì ta có thể viết $$5^m + 63n + 49 = (a^2)^2$$.

Với $$k = 5$$, ta tìm được bộ $$m = 1, n = 3, a = 3$$ thỏa mãn đẳng thức ($$5^1 + 63 \cdot 3 + 49 = 243 = 3^5$$). Như vậy giá trị nhỏ nhất có thể của $$k$$ là $$5$$.

---

## Đề thi Kỳ thi toán Dürer lần thứ XVI (Hungary)

*Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc ba bài toán trong Kỳ thi toán Dürer lần thứ XVI được tổ chức tại Hungary. Đây là kỳ thi toán đồng đội mang tên Albrecht Dürer, một nghệ sĩ, nhà tư tưởng nổi tiếng thời kỳ Phục hưng. Các bài toán sau phù hợp với trình độ học sinh lớp 7–9.*

**OC49.** Cho $$ABC$$ là tam giác cân. Cạnh đáy $$BC$$ dài $$1\text{ cm}$$, cạnh $$AB$$ và $$AC$$ dài $$2\text{ cm}$$. Gọi $$F$$ là trung điểm của $$AB$$ và $$G$$ là trung điểm của $$AC$$. Gọi $$(k)$$ là đường tròn tiếp xúc với $$AB$$ và $$AC$$ tương ứng tại $$F$$ và $$G$$. Chứng minh rằng giao điểm của $$CF$$ và $$BG$$ thuộc đường tròn $$(k)$$.

**OC50.** Khi Andris bước vào phòng, có các số $$3$$ và $$24$$ trên bảng. Trong một bước, nếu đã có các số (không nhất thiết phải khác nhau) $$k$$ và $$n$$ trên bảng, thì Andris có thể viết thêm số $$kn + k + n$$ lên bảng.

- *(a)* Liệu Andris có thể viết số $$9999999$$ lên bảng sau một số bước?
- *(b)* Cùng câu hỏi như phần (a) cho số $$99999999$$?
- *(c)* Cùng câu hỏi như phần (a) cho số $$48999999$$?

**OC51.** Có một trò chơi với một bảng ô vuông cỡ $$3 \times 3$$. Trong mỗi bước, người chơi lần lượt điền một trong các số $$1, 2$$ hoặc $$3$$ vào một ô trống sao cho không có hai số giống nhau trong cùng một hàng hoặc trong cùng một cột. Nếu tất cả $$9$$ ô của bảng đều được điền số, người chơi đầu tiên thắng; nhưng nếu trước đó có một thời điểm không thể điền số được nữa thì người chơi thứ hai thắng.

Hỏi có cách nào để luôn chiến thắng nếu bạn được phép tùy chọn đi trước hoặc đi sau?
