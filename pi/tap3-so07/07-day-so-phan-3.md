---
layout: pi_article
issue_slug: "tap3-so07"
volume: 3
issue: 7
year: 2019
slug: "day-so-phan-3"
section: "Học cùng Pi"
title: "Dãy số (Phần III)"
author: "Phùng Hồ Hải"
pages: "49–55"
lang: vi
permalink: /pi/tap3-so07/day-so-phan-3/
---

*Viện Toán học Việt Nam*

Có lẽ với nhiều bạn đọc bài toán sau rất quen thuộc:

> Đầu năm học, mẹ định tặng cho ba anh em mười cuốn vở mới. Hỏi có bao nhiêu cách tặng, biết rằng hai cách tặng là khác nhau nếu có ít nhất một trong ba anh em có số vở khác nhau trong hai cách đó, và chấp nhận cả cách chia mà ai đó không nhận được cuốn nào?

Để khái quát hóa, ta cố định $$m = 3$$ học sinh và đặt:

$$a_n = \{\text{số cách chia } n \text{ cuốn vở cho ba bạn học sinh}\}.$$

Trong Phần III này, chúng ta tìm hiểu về **dãy số cho bởi hệ thức truy hồi** — trong đó mỗi số hạng được xác định theo các số hạng trước nó — và các cách tìm công thức số hạng tổng quát trong những trường hợp đơn giản.

---

## 1. Hệ thức truy hồi cấp một

Xét dãy số thỏa mãn hệ thức truy hồi dạng:

$$a_n = q a_{n-1} + c, \quad n \ge 1, \qquad (1)$$

với $$a_0$$ cho trước. Nếu $$q = 1$$, đây là cấp số cộng; nếu $$c = 0$$, đây là cấp số nhân.

Dạng (1) xuất hiện trong bài toán gửi tiết kiệm có rút tiền hàng tháng (Bài tập 6, Phần II, *Pi* tập 3 số 6): ông An gửi $$a_0 = 120$$ triệu đồng với lãi suất $$5\%$$ năm (tương đương $$5/12 \%$$ mỗi tháng) và mỗi tháng rút ra số tiền cố định $$x$$ triệu đồng sao cho sau $$24$$ tháng thì vừa hết ($$a_{24} = 0$$). Khi đó:

$$a_n = \left(1 + \frac{5}{1200}\right) a_{n-1} - x, \quad n \ge 1.$$

Để giải tổng quát (1) khi $$q \ne 1$$, ta tìm hằng số $$r$$ sao cho $$a_n + r = q(a_{n-1} + r)$$, suy ra:

$$r = \frac{c}{q - 1}.$$

Vì dãy $$(a_n + r)$$ là một cấp số nhân công bội $$q$$, nên:

$$a_n + r = q^n (a_0 + r) \implies a_n = q^n a_0 + \frac{q^n - 1}{q - 1} c.$$

---

## 2. Dãy số Fibonacci

Fibonacci (1170–1250) là nhà toán học người Ý thời cộng hòa Pisa. Năm 1202, trong cuốn *Liber Abaci* (Sách về tính toán), ông nêu bài toán sinh sản của thỏ: một đôi thỏ trưởng thành cứ sau mỗi tháng đẻ một đôi thỏ con; mỗi đôi thỏ con sau một tháng sẽ trưởng thành và từ đó cứ sau mỗi tháng lại đẻ một đôi con mới. Giả sử ban đầu có một đôi thỏ sơ sinh, hỏi sau một năm có bao nhiêu đôi thỏ?

Gọi $$F_n$$ là số đôi thỏ ở tháng thứ $$n$$. Ở tháng thứ $$n$$, số thỏ bằng số thỏ ở tháng thứ $$n-1$$ cộng với số thỏ sơ sinh (chính bằng số thỏ đã có từ tháng thứ $$n-2$$). Ta thu được hệ thức truy hồi:

$$F_n = F_{n-1} + F_{n-2}, \qquad (2)$$

với quy ước $$F_0 = 0, \, F_1 = 1$$. Bảng 15 số Fibonacci đầu tiên:

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $$F_n$$ | 1 | 1 | 2 | 3 | 5 | 8 | 13 | 21 | 34 | 55 | 89 | 144 | 233 | 377 | 610 |

Công thức tường minh (công thức Binet) tính $$F_n$$ đã được giới thiệu ở Phần I (*Pi* tập 3 số 5):

$$F_n = \frac{1}{\sqrt{5}}\left[\left(\frac{1+\sqrt{5}}{2}\right)^n - \left(\frac{1-\sqrt{5}}{2}\right)^n\right]. \qquad (3)$$

Trong đó $$\frac{1+\sqrt{5}}{2} = 1{,}61803398875\ldots$$ chính là **tỷ lệ vàng**, còn $$\frac{1-\sqrt{5}}{2} = \frac{-2}{1+\sqrt{5}} = -0{,}61803398875\ldots$$ có giá trị tuyệt đối bé hơn $$1$$. Vì thế khi $$n$$ đủ lớn:

$$F_n \sim \frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2}\right)^n \quad \text{và} \quad \lim_{n \to \infty} \frac{F_{n+1}}{F_n} = \frac{1+\sqrt{5}}{2}.$$

### Từ đâu ra con số $$\frac{1+\sqrt{5}}{2}$$? (Phương pháp "xuống thang")

Ta tìm hai số $$t$$ và $$q$$ sao cho:

$$F_n - t F_{n-1} = q(F_{n-1} - t F_{n-2}). \qquad (4)$$

Khai triển và so sánh với $$F_n = F_{n-1} + F_{n-2}$$, ta được hệ điều kiện:

$$\begin{cases} t + q = 1, \\ t \cdot q = -1. \end{cases}$$

Vậy $$t$$ và $$q$$ là hai nghiệm của phương trình $$x^2 - x - 1 = 0$$, tức là $$x_{1,2} = \frac{1 \pm \sqrt{5}}{2}$$.

Chọn $$t$$ là một nghiệm của $$x^2 - x - 1 = 0$$ (khi đó $$q = \frac{1}{t}$$). Đặt $$a_n = F_n - t F_{n-1}$$, ta có $$a_1 = F_1 - t F_0 = 1$$ và $$a_n = \frac{1}{t} a_{n-1}$$, suy ra $$a_n = t^{-(n-1)}$$, tức là:

$$F_n - t F_{n-1} = t^{-(n-1)}.$$

Nhân hai vế lần lượt với $$t^{-(n-1)}$$ với $$k = 1, 2, \dots, n$$ rồi cộng theo vế (dạng tổng sai phân rút gọn), vì $$F_0 = 0$$ nên ta thu được:

$$t^{-(n-1)} F_n = 1 + t^{-2} + \dots + t^{-2(n-1)} = \frac{1 - t^{-2n}}{1 - t^{-2}} \implies F_n = \frac{t^n - t^{-n}}{t - t^{-1}}.$$

Với $$t = \frac{1+\sqrt{5}}{2}$$ (hoặc $$t = \frac{1-\sqrt{5}}{2}$$), ta thu lại đúng công thức (3).

---

## 3. Dãy cho bởi hệ thức truy hồi cấp hai

Xét dãy tổng quát thỏa mãn:

$$a_{n+1} = M a_n + N a_{n-1}, \qquad (6)$$

với $$a_0, a_1$$ cho trước. Bằng phương pháp xuống thang $$a_{n+1} - t a_n = q(a_n - t a_{n-1})$$, ta có $$t + q = M$$ và $$t q = -N$$, nên $$t, q$$ là hai nghiệm của **phương trình đặc trưng**:

$$x^2 - M x - N = 0.$$

Nếu phương trình đặc trưng có hai nghiệm phân biệt $$x_1, x_2$$, thì mọi dãy có dạng:

$$d_n = k x_1^n + l x_2^n$$

đều thỏa mãn hệ thức truy hồi (6). Để trùng với $$a_0, a_1$$ đã cho, ta giải hệ:

$$\begin{cases} k + l = a_0, \\ x_1 k + x_2 l = a_1 \end{cases} \implies \begin{cases} k = \dfrac{a_0 x_2 - a_1}{x_2 - x_1}, \\[6pt] l = \dfrac{a_1 - a_0 x_1}{x_2 - x_1}. \end{cases}$$

*(Trường hợp phương trình đặc trưng có nghiệm kép $$x_1 = x_2$$ được dành cho bạn đọc qua Bài tập 2.)*

---

## 4. Sai phân của dãy số và Tam giác Pascal

Quay lại bài toán chia $$n$$ cuốn vở cho ba bạn $$A, B, C$$:
- Nếu $$A$$ có ít nhất $$1$$ cuốn: bớt $$1$$ cuốn của $$A$$, số cách chia bằng $$a_{n-1}$$.
- Nếu $$A$$ không nhận cuốn nào: số cách chia bằng $$b_n$$ = số cách chia $$n$$ cuốn vở cho hai bạn $$B, C$$.

Do đó $$a_n - a_{n-1} = b_n$$, hay:

$$a_n - a_0 = b_1 + b_2 + \dots + b_n. \qquad (7)$$

Cho dãy $$(a_n, \, n \ge 0)$$, dãy $$(b_n, \, n \ge 1)$$ xác định bởi $$b_n = a_n - a_{n-1}$$ được gọi là **dãy sai phân thứ nhất** của $$(a_n)$$.

- Sai phân của dãy các số chính phương $$(n^2)$$ là dãy các số lẻ liên tiếp: $$n^2 - (n-1)^2 = 2n - 1$$.
- Sai phân của dãy các số lập phương $$(n^3)$$ là một dãy bậc hai: $$n^3 - (n-1)^3 = 3n^2 - 3n + 1$$.
- **Mệnh đề tổng quát:** Nếu $$a_n = P(n)$$ với $$P$$ là đa thức bậc $$d$$, thì tồn tại đa thức $$Q(x) = P(x) - P(x-1)$$ bậc $$d - 1$$ sao cho $$b_n = Q(n)$$.

Trên **Tam giác Pascal**, cột ngoài cùng toàn số $$1$$ (số cách chia $$n$$ cuốn vở cho $$1$$ học sinh), cột thứ hai là dãy số tự nhiên $$1, 2, 3, 4, \dots$$ (số cách chia $$n$$ cuốn vở cho $$2$$ học sinh: $$n+1$$ cách), cột thứ ba là $$1, 3, 6, 10, \dots$$ (số cách chia $$n$$ cuốn vở cho $$3$$ học sinh).

Đặc biệt, các số Fibonacci cũng xuất hiện trên Tam giác Pascal dưới dạng tổng các số trên các đường chéo phụ:

![Số Fibonacci trên các đường chéo phụ của Tam giác Pascal](/public/pi/tap3-so07/figures/fibonacci-pascal-diagonal.svg)

---

## Bài tập

1. Hãy sử dụng phương pháp xuống thang để xác định số hạng tổng quát của dãy số cho bởi $$a_{n+1} = 4a_n - 4a_{n-1}$$, $$a_0 = 0$$, $$a_1 = 1$$.
2. *(Khó)* Dãy $$(a_n)$$ được cho bởi hệ thức truy hồi $$a_n = 2t a_{n-1} - t^2 a_{n-2}$$, với $$a_0$$ và $$a_1$$ cho trước. Chứng minh rằng số hạng tổng quát của dãy này có dạng $$a_n = k t^n + l n t^{n-1}$$ với $$k$$ và $$l$$ là các hằng số chỉ phụ thuộc vào $$a_0$$ và $$a_1$$.
3. Chứng minh công thức liên hệ giữa các số Fibonacci và các hệ số của nhị thức Newton:

$$\sum_{k=0}^{[n/2]} C_{n-k}^k = F_{n+1},$$

trong đó $$[n/2]$$ ký hiệu phần nguyên của số $$n/2$$.
4. Ông An vay ngân hàng một tỷ đồng để kinh doanh, lãi suất $$9\%$$ năm. Ông dự định hàng tháng sẽ trả một phần nợ cho ngân hàng để sao cho sau năm năm sẽ trả hết cho ngân hàng, cả vốn và lãi. Theo thỏa thuận vay với ngân hàng, mỗi lần ông An trả lại tiền cho ngân hàng, khoản tiền đó sẽ được trừ vào nợ rồi mới tính lãi tiếp. Nếu ông An định trả cho ngân hàng một số tiền cố định mỗi tháng, thì sẽ phải trả bao nhiêu tiền hàng tháng?
