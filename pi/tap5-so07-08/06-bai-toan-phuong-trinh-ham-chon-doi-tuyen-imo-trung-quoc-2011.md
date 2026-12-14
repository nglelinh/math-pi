---
layout: pi_article
issue_slug: "tap5-so07-08"
volume: 5
issue: "7-8"
year: 2021
slug: "06-bai-toan-phuong-trinh-ham-chon-doi-tuyen-imo-trung-quoc-2011"
section: "Học cùng Pi"
title: "Về một bài toán phương trình hàm trong đề chọn đội tuyển IMO Trung Quốc 2011"
author: "Nguyễn Tài Chung"
pages: "42–49"
lang: vi
permalink: /pi/tap5-so07-08/06-bai-toan-phuong-trinh-ham-chon-doi-tuyen-imo-trung-quoc-2011/
---

*Nguyễn Tài Chung (THPT chuyên Hùng Vương, Gia Lai).*

## 1. Giới thiệu

Trong đề thi chọn đội tuyển Trung Quốc dự thi Olympic toán quốc tế năm 2011 có bài toán sau:

**Bài 1 (Trung Quốc TST – 2011).** Cho $$n \in \mathbb{Z}, n \ge 2$$. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn:

$$f(x - f(y)) = f(x + y^n) + f(f(y) + y^n), \quad \forall x, y \in \mathbb{R}.$$

Đây là một bài toán hay và khó. Cũng đã có một vài bài toán với dạng tương tự, nhưng với mức độ dễ hơn. Chẳng hạn như những bài toán 2, 3 sau đây:

- **Bài 2** *(Bài toán 15, Tài liệu chuyên toán giải tích 12, trang 238)*. Cho $$n$$ là số nguyên dương chẵn. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - f(y)) = f(x + y) + f(y^n + f(y)) + 1, \quad \forall x, y \in \mathbb{R}.$$

- **Bài 3** *(T11/492 THTT tháng 6 năm 2018)*. Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - f(y)) = f(x + y^{2017}) + f(y^{2018} - f(y)), \quad \forall x, y \in \mathbb{R}.$$

Bài toán 2, 3 dễ hơn so với bài toán 1, vì tận dụng được tính chất: *"Mọi đa thức bậc lẻ đều có tập giá trị là $$\mathbb{R}$$"*. Còn bài toán 1, với giả thiết $$n \in \mathbb{Z}, n \ge 2$$ ($$n$$ có thể chẵn hoặc lẻ) thì ta không thể sử dụng trực tiếp tính chất đã nêu trên của đa thức. Trong bài viết này, chúng tôi xin được trình bày lời giải của bài toán 1, và sau đó sẽ xem xét phương trình hàm

$$f(x - f(y)) = f(x + y) + f(f(y) + y)$$

tức là trường hợp $$n = 1$$: một trường hợp tưởng chừng như tầm thường, dễ nhưng thực tế lại không phải như vậy!

## 2. Lời giải bài toán 1

Giả sử tồn tại hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - f(y)) = f(x + y^n) + f(f(y) + y^n), \quad \forall x, y \in \mathbb{R}. \quad (1)$$

Đặt $$f(0) = a$$. Thay $$x = f(y)$$ vào $$(1)$$, ta được

$$f(f(y) + y^n) = \frac{a}{2}, \quad \forall y \in \mathbb{R}. \quad (2)$$

Từ $$(1)$$ và $$(2)$$, ta có:

$$f(x - f(y)) = f(x + y^n) + \frac{a}{2}, \quad \forall x, y \in \mathbb{R}. \quad (3)$$

Thay $$y = 0$$ vào $$(3)$$ thu được

$$f(x - a) = f(x) + \frac{a}{2}, \quad \forall x \in \mathbb{R}. \quad (4)$$

Thay $$x$$ bởi $$x + y^n$$ vào $$(4)$$ và kết hợp với $$(3)$$, ta thu được

$$f(x + y^n - a) = f(x - f(y)), \quad \forall x, y \in \mathbb{R}. \quad (5)$$

Trong $$(5)$$, thay $$x$$ bởi $$x + f(y)$$ ta được

$$f(x) = f(x + y^n - a + f(y)), \quad \forall x, y \in \mathbb{R}. \quad (6)$$

Chỉ có hai trường hợp sau có thể xảy ra:

- **Trường hợp 1:** $$y^n - a + f(y) = 0$$ $$\forall y \in \mathbb{R}$$, hay $$f(x) = -x^n + a$$ $$\forall x \in \mathbb{R}$$. Khi đó từ $$(4)$$ suy ra

$$-(x - a)^n + a = -x^n + a + \frac{a}{2}, \quad \forall x \in \mathbb{R}. \quad (7)$$

So sánh hệ số ứng với $$x^{n-1}$$ trong $$(7)$$ (do $$n \ge 2$$), ta được $$n a = 0 \implies a = 0$$, tức

$$f(x) = -x^n, \quad \forall x \in \mathbb{R}.$$

Thử lại ta thấy hàm này thỏa mãn điều kiện đề bài.

- **Trường hợp 2:** Tồn tại $$y_0$$ để $$c = y_0^n - a + f(y_0) \neq 0$$. Trong $$(6)$$, thay $$y = y_0$$, ta thu được

$$f(x) = f(x + c), \quad \forall x \in \mathbb{R}. \quad (8)$$

Trong $$(3)$$ thay $$y$$ bởi $$y + c$$ và kết hợp với $$(8)$$ ta được

$$f(x - f(y)) = f(x + (y + c)^n) + \frac{a}{2}, \quad \forall x, y \in \mathbb{R};$$

kết hợp kết quả này với $$(3)$$ ta được $$f(x + y^n) = f(x + (y + c)^n)$$ $$\forall x, y \in \mathbb{R}$$, hay

$$f(x) = f(x + (y + c)^n - y^n), \quad \forall x, y \in \mathbb{R}. \quad (9)$$

Nhận xét rằng $$g(y) = (y + c)^n - y^n$$ là đa thức bậc $$n - 1$$ (do $$c \neq 0$$) nên chỉ có hai trường hợp sau có thể xảy ra:

  - **Trường hợp 2a):** $$n$$ chẵn. Khi đó $$g(y)$$ là đa thức bậc lẻ nên tập giá trị của $$g(y)$$ là $$\mathbb{R}$$. Từ $$(9)$$ suy ra $$f(x) = b$$ ($$b$$ là hằng số). Thay vào $$(1)$$ ta thu được $$b = 0$$. Vậy hàm số $$f(x) = 0$$ thỏa mãn các yêu cầu đề bài.
  - **Trường hợp 2b):** $$n$$ lẻ (nên $$n \ge 3$$). Khi đó $$g(y)$$ là đa thức bậc chẵn (bậc $$n - 1$$), có hệ số cao nhất là $$nc$$.
    - Nếu $$c > 0$$ thì tồn tại $$M_1 \in \mathbb{R}$$ sao cho $$[M_1; +\infty) \subset g(\mathbb{R})$$. Từ $$(9)$$, ta có $$f(x) = f(x + t)$$ $$\forall x \in \mathbb{R}, \forall t \ge M_1$$. Với $$x, y$$ bất kỳ, chọn $$z > \max\{x + M_1, y + M_1\}$$, ta có $$z - x > M_1 \implies f(x) = f(x + (z - x)) = f(z)$$, và tương tự $$f(y) = f(z)$$, suy ra $$f(x) = f(y)$$.
    - Nếu $$c < 0$$ thì tồn tại $$M_2 \in \mathbb{R}$$ sao cho $$(-\infty; M_2] \subset g(\mathbb{R})$$. Tương tự, với $$x, y$$ bất kỳ chọn $$z < \min\{x + M_2, y + M_2\}$$, ta cũng suy ra $$f(x) = f(z) = f(y)$$.

Như thế, khi $$n$$ lẻ thì $$f(x) = f(y)$$ $$\forall x, y \in \mathbb{R}$$ hay $$f$$ là hàm hằng. Thay vào $$(1)$$ ta được $$f(x) = 0$$ với mọi $$x$$.

Vậy các hàm số thỏa mãn yêu cầu đề bài bao gồm:

$$f(x) = -x^n \quad \forall x \in \mathbb{R}; \qquad f(x) = 0 \quad \forall x \in \mathbb{R}.$$

## 3. Trường hợp $$n = 1$$

Bây giờ ta thử xem xét trường hợp $$n = 1$$, tức là xét bài toán 4 sau:

**Bài 4.** Tìm tất cả các hàm số $$f : \mathbb{R} \to \mathbb{R}$$ thỏa mãn

$$f(x - f(y)) = f(x + y) + f(f(y) + y), \quad \forall x, y \in \mathbb{R}.$$

Dễ thấy rằng $$f(x) = -x$$ và $$f(x) = 0$$ là những nghiệm hàm của bài toán 4. Nhưng áp dụng cách giải của bài toán 1 thì chỉ làm được đến $$(8)$$ và không thu được thêm kết quả nào khác nữa! Bạn đọc có thể thấy ngay rằng hàm số

$$f(x) = -\{x\} \quad \forall x \in \mathbb{R}$$

(với $$\{x\} = x - \lfloor x \rfloor$$ là phần lẻ của $$x$$) cũng là một nghiệm hàm của bài toán 4. Và đây nữa, hàm số

$$f(x) = \lfloor \log_2(1 + \{x\}) \rfloor - \{x\}, \quad \forall x \in \mathbb{R}$$

cũng là một nghiệm hàm! Để tiếp cận bài toán 4, trước hết ta hãy xem xét phiên bản rời rạc trên $$\mathbb{Z}$$:

**Bài 5.** Tìm tất cả các hàm số $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn

$$f(x - f(y)) = f(x + y) + f(f(y) + y)$$

với mọi số nguyên $$x, y$$.

### Giải quyết Bài toán 5

Giả sử hàm số $$f : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn

$$f(x - f(y)) = f(x + y) + f(f(y) + y), \quad \forall x, y \in \mathbb{Z}. \quad (1)$$

Ký hiệu $$P(x, y)$$ là mệnh đề $$(1)$$. Đặt $$a = f(0)$$. Chú ý rằng:
- $$P(2a, 0) \implies f(2a) = 0$$;
- $$P(0, 2a) \implies a = 0$$;
- $$P(f(x), x) \implies f(x + f(x)) = 0$$ $$\forall x \in \mathbb{Z}$$.

Mệnh đề $$P(x + f(y), y)$$ cho ta:

$$f(x + f(y) + y) = f(x), \quad \forall x, y \in \mathbb{Z}. \quad (2)$$

Xét tập hợp

$$A = \{y \in \mathbb{Z} \mid f(x + y) = f(x), \ \forall x \in \mathbb{Z}\}.$$

Khi đó, với mọi số nguyên $$x$$, ta có $$x + f(x) \in A$$. Dễ dàng kiểm tra $$0 \in A$$, nếu $$a, b \in A$$ thì $$a + b \in A$$ và $$-a \in A$$, nên $$A$$ là một nhóm con của $$(\mathbb{Z}, +)$$.

- Nếu $$A = \{0\}$$, thì từ $$x + f(x) \in A$$ suy ra $$f(x) = -x$$ $$\forall x \in \mathbb{Z}$$.
- Nếu $$A \neq \{0\}$$, gọi $$k$$ là số nguyên dương nhỏ nhất thuộc $$A$$. Bằng phép chia có dư cho $$k$$, ta chứng minh được $$A = k\mathbb{Z}$$.

Kết hợp với $$x + f(x) \in A$$, tồn tại hàm $$g : \mathbb{Z} \to \mathbb{Z}$$ sao cho $$x + f(x) = k g(x)$$ $$\forall x \in \mathbb{Z}$$. Vì $$k \in A$$ nên $$f(x + k) = f(x)$$, dẫn đến:

$$(x + k) + f(x + k) = k g(x + k) \implies k g(x) + k = k g(x + k) \implies g(x + k) = g(x) + 1 \quad \forall x \in \mathbb{Z}. \quad (4)$$

Với $$x \in \mathbb{Z}$$, ký hiệu $$h(x) = g(x) - \left\lfloor \frac{x}{k} \right\rfloor$$. Khi đó $$h : \mathbb{Z} \to \mathbb{Z}$$ thỏa mãn:

$$h(x + k) = g(x + k) - \left\lfloor \frac{x + k}{k} \right\rfloor = g(x) + 1 - \left(\left\lfloor \frac{x}{k} \right\rfloor + 1\right) = h(x) \quad \forall x \in \mathbb{Z}.$$

Suy ra $$h$$ là hàm tuần hoàn chu kỳ $$k$$, tức hoàn toàn xác định bởi các giá trị tại $$0, 1, \dots, k - 1$$, với điều kiện $$h(0) = 0$$ (để $$f(0) = 0$$). Như vậy:

$$f(x) = -x + k\left\lfloor \frac{x}{k} \right\rfloor + k \, h\left(x - k\left\lfloor \frac{x}{k} \right\rfloor\right), \quad \forall x \in \mathbb{Z}. \quad (8)$$

Kiểm tra lại thấy mọi hàm có dạng $$(8)$$ đều thỏa mãn $$(1)$$. Chẳng hạn, ứng với $$k = 1$$ ta được $$f(x) = 0$$; ứng với $$k = 2$$ ta được

$$f(x) = \begin{cases} 0 & \text{khi } x \text{ chẵn}, \\ 2q - 1 & \text{khi } x \text{ lẻ} \end{cases}$$

(với $$q$$ là hằng số nguyên).

### Giải quyết trọn vẹn Bài toán 4

Sử dụng ý tưởng nhóm con tương tự trên $$\mathbb{R}$$:

1. Giả sử $$A$$ là một nhóm con của $$(\mathbb{R}, +)$$. Xét quan hệ tương đương trên $$\mathbb{R}$$: $$x \sim y \iff x - y \in A$$. Tập $$\mathbb{R}$$ được phân hoạch thành các lớp tương đương. Theo Tiên đề chọn, từ mỗi lớp tương đương $$c$$ ta chọn một phần tử đại diện $$y_c \in c$$, và định nghĩa hàm $$r : \mathbb{R} \to \mathbb{R}$$ bởi $$r(x) = y_c$$ với $$x \in c$$. Khi đó $$x - r(x) \in A$$ với mọi $$x \in \mathbb{R}$$.
2. Giả sử $$g : \mathbb{R} \to A$$ là một hàm số bất kỳ thỏa mãn $$g(r(0)) = r(0)$$. Khi đó hàm số

$$f(x) = g(r(x)) - r(x), \quad \forall x \in \mathbb{R} \quad (1)$$

thỏa mãn mọi yêu cầu của Bài toán 4. Thật vậy, với mọi $$x, y \in \mathbb{R}$$, ta có

$$(x + y + f(y)) - x = y + g(r(y)) - r(y) = (y - r(y)) + g(r(y)) \in A,$$

suy ra $$r(x + y + f(y)) = r(x)$$, dẫn đến $$f(x + y + f(y)) = f(x)$$. Từ đó suy ra $$f(y + f(y)) = f(0) = g(r(0)) - r(0) = 0$$ và $$f(x - f(y)) = f(x + y) = f(x + y) + f(f(y) + y)$$.

3. Ngược lại, nếu $$f$$ thỏa mãn Bài toán 4, đặt $$A = \{y \in \mathbb{R} \mid f(x + y) = f(x), \ \forall x \in \mathbb{R}\}$$, ta chứng minh được $$A$$ là nhóm con của $$(\mathbb{R}, +)$$ và $$x + f(x) \in A$$ $$\forall x \in \mathbb{R}$$. Xây dựng hàm $$r(x)$$ như trên, ta có $$x - r(x) \in A$$ nên

$$f(x) = f\big(r(x) + (x - r(x))\big) = f(r(x)).$$

Đặt $$g(x) = f(x) + x \in A$$ ($$\forall x \in \mathbb{R}$$), ta được $$f(x) = f(r(x)) = g(r(x)) - r(x)$$ và $$g(r(0)) - r(0) = f(0) = 0$$.

Như vậy, công thức $$(1)$$ mô tả **tất cả** các nghiệm hàm của Bài toán 4! Chẳng hạn:
- Chọn $$A = \mathbb{R}$$ cho ta $$f(x) = 0$$;
- Chọn $$A = \{0\}$$ cho ta $$f(x) = -x$$;
- Chọn $$A = \mathbb{Z}$$, $$r(x) = \{x\}$$ và $$g(y) = \lfloor 2021\sin(2\pi y) \rfloor$$ cho ta nghiệm hàm thú vị:

$$f(x) = \lfloor 2021\sin(2\pi x) \rfloor - \{x\}, \quad \forall x \in \mathbb{R}.$$
