---
layout: pi_article
issue_slug: "tap2-so10"
volume: 2
issue: 10
year: 2018
slug: "tu-loi-giai-bai-p200-den-cach-chung-minh-to-hop-dinh-ly-lucas"
section: "Giải toán cùng bạn"
title: "Từ lời giải bài P200 đến cách chứng minh tổ hợp định lý Lucas"
author: "Phan Thị Hà Dương"
pages: "15-19"
lang: vi
permalink: /pi/tap2-so10/tu-loi-giai-bai-p200-den-cach-chung-minh-to-hop-dinh-ly-lucas/
---

*Phan Thị Hà Dương*

Trong bài viết này, chúng tôi sẽ trao đổi cùng bạn đọc về một con đường tìm lời giải cho bài **P200** (*Tạp chí Pi*, tập 2, số tháng 7.2018); từ đó, chia sẻ cùng bạn đọc cách chứng minh định lý Lucas bằng phương pháp tổ hợp.

## 1. Đi tìm lời giải cho bài P200

**P200.** *Cho số nguyên tố $$p$$ và cho $$m, n$$ là hai số nguyên dương tùy ý. Chứng minh rằng $$C_{pn}^{pm}$$ và $$C_n^m$$ đồng dư với nhau theo:*
1) *modulo $$p$$;*
2) *modulo $$p^2$$;*
3) *modulo $$p^3$$ nếu $$p \ge 5$$.*

Rõ ràng, với $$m > n$$ thì các điều cần chứng minh là hiển nhiên, vì khi đó $$C_n^m = C_{pn}^{pm} = 0$$. Vì thế, dưới đây ta xét $$m \le n$$.

Với câu 1), định lý Lucas là một công cụ quen thuộc:

**Định lý Lucas.** *Cho $$m, n$$ là các số nguyên dương với $$m \le n$$, và $$p$$ là số nguyên tố. Giả sử $$m, n$$ có phân tích trong hệ cơ số $$p$$ là:*

$$m = m_k p^k + m_{k-1} p^{k-1} + \dots + m_1 p + m_0,$$

$$n = n_k p^k + n_{k-1} p^{k-1} + \dots + n_1 p + n_0,$$

*trong đó $$0 \le m_i, n_i < p$$. Khi đó, ta có*

$$C_n^m \equiv C_{n_k}^{m_k} C_{n_{k-1}}^{m_{k-1}} \cdots C_{n_1}^{m_1} C_{n_0}^{m_0} \pmod{p}.$$

Áp dụng định lý Lucas cho $$(m, n)$$ và $$(pm, pn)$$ sẽ ra ngay câu 1), nhưng không dùng được cho câu 2) và câu 3). Vì vậy, ta tìm một mô hình tổ hợp thống nhất cho cả ba câu.

Xét bảng ô vuông gồm $$n$$ cột và $$p$$ hàng (hay $$n$$ hàng, mỗi hàng $$p$$ ô, xem Hình 1).

![Hình 1. Bảng ô vuông kích thước p × n](/public/pi/tap2-so10/figures/lucas-bang-p-n.svg)

Khi đó, $$C_{pn}^{pm}$$ là số cách chọn ra $$pm$$ ô vuông con từ $$pn$$ ô vuông con của bảng; còn $$C_n^m$$ là số cách chọn $$m$$ hàng từ $$n$$ hàng của bảng. Ta chia các cách chọn $$pm$$ ô vuông con thành hai loại:
- **Loại 1:** Chọn $$pm$$ ô từ đúng $$m$$ hàng và ở mỗi hàng chọn toàn bộ $$p$$ ô. Số cách chọn loại 1 đúng bằng $$C_n^m$$.
- **Loại 2:** Các cách chọn còn lại.

Do đó:

$$C_{pn}^{pm} = C_n^m + s,$$

trong đó $$s$$ là số cách chọn loại 2. Ta cần chứng minh $$s \equiv 0 \pmod{p^2}$$ (để suy ra cả câu 1 và 2) và $$s \equiv 0 \pmod{p^3}$$ khi $$p \ge 5$$.

Ký hiệu $$X(x_1, x_2, \dots, x_n)$$ chỉ cách chọn $$X$$ mà ở hàng thứ $$i$$ có $$x_i$$ ô được chọn ($$0 \le x_i \le p$$). Hai cách chọn $$X(x_1, \dots, x_n)$$ và $$Y(y_1, \dots, y_n)$$ gọi là *tương đương* nếu $$x_i = y_i$$ với mọi $$i = 1, \dots, n$$. Quan hệ tương đương này phân hoạch tập các cách chọn loại 2 thành các nhóm $$G_1, G_2, \dots, G_k$$, sao cho:

$$s = \lvert G_1 \rvert + \lvert G_2 \rvert + \dots + \lvert G_k \rvert, \qquad \lvert G_i \rvert = C_p^{x_1} C_p^{x_2} \cdots C_p^{x_n}.$$

Vì $$X$$ thuộc loại 2 nên tồn tại chỉ số $$x_j$$ với $$0 < x_j < p$$. Hơn nữa, vì $$\sum_{i=1}^n x_i = pm$$ là bội của $$p$$, nên không thể chỉ có đúng một chỉ số $$x_j$$ nằm trong khoảng $$(0, p)$$; do đó phải tồn tại ít nhất **hai** chỉ số phân biệt $$t, q$$ sao cho $$0 < x_t, x_q < p$$.

Vì $$p$$ là số nguyên tố nên $$C_p^x \equiv 0 \pmod{p}$$ với mọi $$0 < x < p$$. Suy ra $$\lvert G_i \rvert \equiv 0 \pmod{p^2}$$ với mọi $$i$$, dẫn tới $$s \equiv 0 \pmod{p^2}$$. Vậy câu 1) và câu 2) được chứng minh!

Để chứng minh câu 3) với $$p \ge 5$$, ta tách loại 2 thành hai loại nhỏ:
- **Loại 2.1:** Có ít nhất **ba** số $$x_i$$ thỏa mãn $$0 < x_i < p$$. Khi đó mỗi nhóm tương đương đều chia hết cho $$p^3$$, nên tổng số cách chọn loại 2.1 là $$s_1 \equiv 0 \pmod{p^3}$$.
- **Loại 2.2:** Có đúng **hai** số dương nhỏ hơn $$p$$, giả sử ở vị trí $$i < j$$. Khi đó bắt buộc $$x_i + x_j = p$$. Gộp các cách chọn theo cặp $$(i, j)$$: với mỗi cặp $$(i, j)$$ cố định, ta chọn $$m - 1$$ hàng đầy đủ từ $$n - 2$$ hàng còn lại (có $$C_{n-2}^{m-1}$$ cách), và chọn $$p$$ ô từ $$2p$$ ô của hai hàng $$i, j$$ (trừ đi 2 cách chọn toàn bộ hàng $$i$$ hoặc toàn bộ hàng $$j$$). Vậy số cách chọn loại 2.2 là:

$$s_2 = C_{n-2}^{m-1} \left(C_{2p}^p - 2\right).$$

Theo một kết quả kinh điển (định lý Wolstenholme), với mọi số nguyên tố $$p \ge 5$$, ta có $$C_{2p}^p - 2 \equiv 0 \pmod{p^3}$$ (bạn đọc có thể chứng minh bằng cách ghép cặp hoặc xét tổng $$\sum_{k=1}^{p-1} (C_p^k)^2$$ và dùng $$\sum_{k=1}^{p-1} \frac{1}{k} \equiv 0 \pmod{p^2}$$). Suy ra $$s_2 \equiv 0 \pmod{p^3}$$, hoàn tất chứng minh câu 3)!

## 2. Chứng minh tổ hợp của Định lý Lucas

Từ ý tưởng của bài P200, ta chứng minh định lý Lucas:

$$C_n^m \equiv C_{n_k}^{m_k} C_{n_{k-1}}^{m_{k-1}} \cdots C_{n_1}^{m_1} C_{n_0}^{m_0} \pmod{p}. \tag{7}$$

Ta xét bảng ô vuông gồm: $$n_0$$ hàng mỗi hàng 1 ô; $$n_1$$ hàng mỗi hàng $$p$$ ô; $$n_2$$ hàng mỗi hàng $$p^2$$ ô; ...; $$n_k$$ hàng mỗi hàng $$p^k$$ ô (xem Hình 2).

![Hình 2. Bảng ô vuông biểu diễn hệ cơ số p](/public/pi/tap2-so10/figures/lucas-bang-co-so-p.svg)

Tổng số ô của bảng đúng bằng $$n$$, nên số cách chọn $$m$$ ô từ bảng là $$C_n^m$$. Chia các cách chọn thành hai loại:
- **Loại 1:** Chọn toàn bộ các ô của đúng $$m_0$$ hàng loại 1 ô, $$m_1$$ hàng loại $$p$$ ô, ..., $$m_k$$ hàng loại $$p^k$$ ô. Số cách chọn loại 1 chính bằng $$C_{n_k}^{m_k} C_{n_{k-1}}^{m_{k-1}} \cdots C_{n_0}^{m_0}$$.
- **Loại 2:** Các cách chọn còn lại.

Tương tự như trên, ta phân hoạch các cách chọn loại 2 theo số ô được chọn trên mỗi hàng. Nếu $$X$$ là cách chọn loại 2, thì tồn tại ít nhất một hàng độ dài $$p^j$$ (với $$j \ge 1$$) mà số ô được chọn $$x$$ thỏa mãn $$0 < x < p^j$$ (vì nếu mọi hàng đều được chọn hết hoặc không chọn ô nào thì tổng số ô ở mỗi nhóm hàng cho ta đúng các chữ số $$m_j$$ trong biểu diễn duy nhất của $$m$$ theo cơ số $$p$$, tức là rơi vào loại 1!).

Vì $$C_{p^j}^x = \frac{p^j}{x} C_{p^j - 1}^{x - 1}$$ luôn chia hết cho $$p$$ khi $$0 < x < p^j$$, nên số cách chọn trong mỗi nhóm tương đương của loại 2 đều chia hết cho $$p$$. Do đó $$s \equiv 0 \pmod{p}$$, và (7) được chứng minh trọn vẹn!
