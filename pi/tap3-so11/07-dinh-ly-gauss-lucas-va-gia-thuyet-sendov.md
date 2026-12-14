---
layout: pi_article
issue_slug: "tap3-so11"
volume: 3
issue: 11
year: 2019
slug: "dinh-ly-gauss-lucas-va-gia-thuyet-sendov"
section: "Toán học từ Cổ điển tới Hiện đại"
title: "Định lý Gauss-Lucas và giả thuyết Sendov"
author: "Phạm Thị Duyên, Nguyễn Thị Lương, Tạ Duy Phượng"
pages: "43–48"
lang: vi
permalink: /pi/tap3-so11/dinh-ly-gauss-lucas-va-gia-thuyet-sendov/
---

Bài viết giới thiệu **Định lý Gauss–Lucas** (mở rộng của Định lý Rolle trên trường phức) và **Giả thuyết Sendov** về mối quan hệ vị trí giữa nghiệm của đa thức phức và nghiệm của đa thức đạo hàm.

---

## 1. Định lý Gauss–Lucas

Nhắc lại **Định lý Rolle (1691):** Nếu $$f$$ khả vi trên $$[a, b]$$ và $$f(a) = f(b)$$, thì tồn tại ít nhất một điểm $$c \in (a, b)$$ sao cho $$f'(c) = 0$$.

Với đa thức hệ số thực $$P(x)$$ có $$m$$ nghiệm thực phân biệt $$x_1 < \dots < x_m$$, đạo hàm $$P'(x)$$ có ít nhất $$m - 1$$ nghiệm thực xen kẽ giữa các nghiệm của $$P(x)$$. Tuy nhiên:
- Nếu $$P(x)$$ không có đủ $$n$$ nghiệm thực (ví dụ $$P(x) = x^4 - x^2 - 12$$ hay $$P(x) = (x^2 - 2x - 3)(5x^2 - 52x + 138)$$), $$P'(x)$$ có thể có nhiều hơn một nghiệm trong khoảng giữa hai nghiệm hoặc có nghiệm nằm ngoài khoảng chứa các nghiệm thực của $$P$$.
- Trên trường phức, Định lý Rolle theo nghĩa "có nghiệm đạo hàm nằm trên đoạn nối hai nghiệm" không còn đúng! Chẳng hạn $$f(z) = e^{i\pi z} - 1$$ có hai nghiệm $$z_1 = 0, z_2 = 2$$ nhưng $$f'(z) = i\pi e^{i\pi z}$$ vô nghiệm; hoặc với đa thức:

$$P(z) = (z^2 - 1)(z - i\sqrt{3})$$

có ba nghiệm $$z_1 = -1, \, z_2 = 1, \, z_3 = i\sqrt{3}$$, còn đạo hàm $$P'(z) = 3z^2 - 2i\sqrt{3}z - 1 = 3\left(z - \frac{i}{\sqrt{3}}\right)^2$$ có nghiệm kép $$u_1 = u_2 = \frac{i}{\sqrt{3}}$$ không nằm trên cạnh nào của tam giác, nhưng **nằm bên trong** tam giác có ba đỉnh là ba nghiệm của $$P(z)$$.

![Nghiệm của P'(z) nằm trong bao lồi các nghiệm của P(z)](/public/pi/tap3-so11/figures/gauss-lucas-triangle.svg)

**Định lý Gauss–Lucas (Gauss 1836, Lucas 1874):** *Các điểm dừng (nghiệm của $$P'(z)$$) của đa thức $$P(z)$$ với hệ số phức đều nằm trong bao lồi $$\operatorname{co}(H)$$ của tập $$H$$ gồm tất cả các nghiệm của $$P(z)$$. Nếu các nghiệm của $$P(z)$$ không cùng nằm trên một đường thẳng thì không có điểm tới hạn nào nằm trên biên của $$\operatorname{co}(H)$$ trừ khi đó là nghiệm bội của $$P(z)$$.*

**Ý tưởng chứng minh:** Phân tích $$P(z) = a_n \prod_{k=1}^n (z - z_k)$$, lấy đạo hàm logarit thu được:

$$\frac{P'(z)}{P(z)} = \sum_{k=1}^n \frac{1}{z - z_k}.$$

Nếu $$z$$ nằm ngoài một nửa mặt phẳng đóng $$H$$ chứa tất cả các nghiệm $$z_k$$ (mô tả bởi $$\operatorname{Im}\left(\frac{z - a}{b}\right) \le 0$$), thì với mọi $$k$$ ta có $$\operatorname{Im}\left(\frac{z - z_k}{b}\right) > 0$$, suy ra $$\operatorname{Im}\left(\frac{b}{z - z_k}\right) < 0$$. Cộng lại thu được $$\operatorname{Im}\left(\frac{b P'(z)}{P(z)}\right) < 0$$, nên $$P'(z) \ne 0$$. Vì bao lồi của các nghiệm là giao của các nửa mặt phẳng đóng chứa chúng, mọi nghiệm của $$P'(z)$$ buộc phải thuộc bao lồi đó.

**Hệ quả (Hình tròn):** Mọi hình tròn chứa tất cả các nghiệm của $$P(z)$$ cũng chứa tất cả các nghiệm của $$P'(z)$$.

**Định lý về trọng tâm:** Trọng tâm của hệ các điểm nghiệm của đa thức $$P(z)$$ trùng với trọng tâm của hệ các điểm nghiệm của đa thức đạo hàm $$P'(z)$$:

$$\frac{z_1 + z_2 + \dots + z_n}{n} = -\frac{a_{n-1}}{n a_n} = \frac{u_1 + u_2 + \dots + u_{n-1}}{n - 1}.$$

---

## 2. Giả thuyết Sendov

Từ Hệ quả hình tròn, nếu mọi nghiệm của $$P(z)$$ nằm trong đĩa đóng $$\overline{D}(0, r) = \{z \in \mathbb{C} : \lvert z \rvert \le r\}$$ và $$z_1$$ là một nghiệm của $$P(z)$$, thì đĩa $$\overline{D}(z_1, 2r)$$ chứa tất cả các nghiệm của $$P'(z)$$.

Năm 1958, nhà toán học Bulgaria **Blagovest Sendov** (khi đó 26 tuổi) đặt câu hỏi: có thể thay $$2r$$ bằng $$r$$ nếu chỉ đòi hỏi tồn tại *ít nhất một* nghiệm của $$P'(z)$$ hay không? Chuẩn hóa về đĩa đơn vị $$r = 1$$, ta có:

**Giả thuyết Sendov:** *Giả sử mọi nghiệm của đa thức $$P_n(z) = a_0 z^n + \dots + a_n$$ nằm trong đĩa đơn vị đóng $$\overline{D}(0, 1) = \{z \in \mathbb{C} : \lvert z \rvert \le 1\}$$. Khi ấy, nếu $$z_1$$ là một nghiệm của $$P_n(z)$$ thì tồn tại ít nhất một nghiệm $$u_1$$ của đa thức đạo hàm $$P_n'(z)$$ nằm trong đĩa đơn vị đóng tâm $$z_1$$, tức là:*

$$u_1 \in \overline{D}(z_1, 1) = \{z \in \mathbb{C} : \lvert z - z_1 \rvert \le 1\}.$$

*(Xét $$P(z) = z^n - 1$$ và $$P'(z) = n z^{n-1}$$: mọi nghiệm của $$P$$ nằm trên đường tròn đơn vị, còn $$P'$$ chỉ có nghiệm $$0$$, khoảng cách từ mỗi nghiệm đến $$0$$ đúng bằng $$1$$, nên không thể thay bán kính $$1$$ bằng số bé hơn.)*

![Miền giao hai hình tròn đơn vị trong Giả thuyết Sendov](/public/pi/tap3-so11/figures/sendov-conjecture-lens.svg)

### Tổng quan tiến trình giải quyết Giả thuyết Sendov
- **$$n = 2$$:** Hiển nhiên đúng vì $$u_1 = \frac{z_1 + z_2}{2}$$, suy ra $$\lvert u_1 - z_k \rvert = \frac{\lvert z_2 - z_1 \rvert}{2} \le 1$$.
- **$$n = 3, 4$$:** Chứng minh bởi D. A. Brannan (1968), Z. Rubinstein (1968), A. Joyal & G. Schmeisser (1969), cùng nhiều tác giả khác.
- **$$n \le 5$$:** Chứng minh bởi A. Meir & A. Sharma (1969), Gacs (1971), Kumar & Shenoy (1992).
- **$$n = 6$$:** J. Brown (1988, 1991), Katsoprinakis (1992, hoàn chỉnh 1996), J. Borcea (1996).
- **$$n = 7$$:** J. Borcea (1996) và J. Brown (1997).
- **$$n = 8$$:** J. Brown và G. Xiang (1999) — kỷ lục cho trường hợp tổng quát bậc nhỏ.
- **$$n$$ lớn với điều kiện phụ:** Jérôme Dégot (2014).

Sau hơn 60 năm, Giả thuyết Sendov cho trường hợp tổng quát $$n \ge 9$$ vẫn là bài toán mở nổi tiếng.

## Tài liệu tham khảo

1. Dégot, J. (2014). *Sendov conjecture for high degree polynomials*, Proc. AMS, 142(4), 1337–1349.
2. Gardner, R. (2011). *The Sendov Conjecture*, ETSU.
3. Marden, M. (1966). *Geometry of Polynomials*, 2nd ed., AMS.
4. Sendov, Bl. (1995). *Generalization of a conjecture in the geometry of polynomials*, Serdica Math. J. 21.
