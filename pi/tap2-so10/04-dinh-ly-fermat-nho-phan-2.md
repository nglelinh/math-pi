---
layout: pi_article
issue_slug: "tap2-so10"
volume: 2
issue: 10
year: 2018
slug: "dinh-ly-fermat-nho-phan-2"
section: "Giải toán cùng bạn"
title: "Định lý Fermat nhỏ (phần 2)"
author: "V. Senderov, A. Spivak"
pages: "20-25"
lang: vi
permalink: /pi/tap2-so10/dinh-ly-fermat-nho-phan-2/
---

*V. Senderov, A. Spivak (Lê Huy phỏng dịch từ nguyên bản tiếng Nga trong Tạp chí Kvant số 1 năm 2000)*

## 3. Các bảng nhân

Xét tất cả các số dư khác 0 có thể trong phép chia cho $$n$$. Ta lập một bảng, gọi là *bảng nhân*, bằng cách ghi vào giao của cột thứ $$a$$ và hàng thứ $$b$$ số dư của phép chia tích $$ab$$ cho $$n$$. Ví dụ, với $$n = 5$$ ta nhận được Bảng 2, còn với $$n = 11$$ là Bảng 3:

**Bảng 2 ($$n = 5$$):**

| $$\times$$ | 1 | 2 | 3 | 4 |
| :---: | :-: | :-: | :-: | :-: |
| **1** | 1 | 2 | 3 | 4 |
| **2** | 2 | 4 | 1 | 3 |
| **3** | 3 | 1 | 4 | 2 |
| **4** | 4 | 3 | 2 | 1 |

**Bảng 3 ($$n = 11$$):**

| $$\times$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **1** | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| **2** | 2 | 4 | 6 | 8 | 10 | 1 | 3 | 5 | 7 | 9 |
| **3** | 3 | 6 | 9 | 1 | 4 | 7 | 10 | 2 | 5 | 8 |
| **4** | 4 | 8 | 1 | 5 | 9 | 2 | 6 | 10 | 3 | 7 |
| **5** | 5 | 10 | 4 | 9 | 3 | 8 | 2 | 7 | 1 | 6 |
| **6** | 6 | 1 | 7 | 2 | 8 | 3 | 9 | 4 | 10 | 5 |
| **7** | 7 | 3 | 10 | 6 | 2 | 9 | 5 | 1 | 8 | 4 |
| **8** | 8 | 5 | 2 | 10 | 7 | 4 | 1 | 9 | 6 | 3 |
| **9** | 9 | 7 | 5 | 3 | 1 | 10 | 8 | 6 | 4 | 2 |
| **10** | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 |

Vì trong cả hai ví dụ trên, $$n$$ đều là số nguyên tố nên ở mỗi hàng cũng như ở mỗi cột đều là một hoán vị của $$1, 2, \dots, n - 1$$. Nếu $$n$$ là hợp số thì chắc chắn trong bảng sẽ xuất hiện các số $$0$$ (ví dụ với $$n = 4$$ ở Bảng 4 và $$n = 12$$ ở Bảng 5):

**Bảng 4 ($$n = 4$$):**

| $$\times$$ | 1 | 2 | 3 |
| :---: | :-: | :-: | :-: |
| **1** | 1 | 2 | 3 |
| **2** | 2 | 0 | 2 |
| **3** | 3 | 2 | 1 |

Trong trường hợp tổng quát, các số $$0$$ có mặt ở và chỉ ở các hàng có số thứ tự không nguyên tố cùng nhau với $$n$$.

**Bài tập 29.** Quan sát các bảng từ 2 đến 5, bạn sẽ thấy mỗi bảng đều có tính đối xứng qua mỗi đường chéo trong hai đường chéo chính của mình. Hãy chứng minh bảng lập được trong trường hợp tổng quát ($$n > 1$$) cũng có tính chất đó.

## 4. Định lý Euler

Để khái quát định lý Fermat nhỏ cho trường hợp hợp số $$n$$, ta giữ lại trong bảng nhân chỉ những hàng và cột mà ở đó không có số 0 — nghĩa là chỉ xét các số dư nguyên tố cùng nhau với $$n$$. Ví dụ, với $$n = 4$$ ta thu được Bảng 6 (gồm 1, 3), và với $$n = 12$$ thu được Bảng 7 (gồm 1, 5, 7, 11):

**Bảng 6 ($$n = 4$$):**

| $$\times$$ | 1 | 3 |
| :---: | :-: | :-: |
| **1** | 1 | 3 |
| **3** | 3 | 1 |

**Bảng 7 ($$n = 12$$):**

| $$\times$$ | 1 | 5 | 7 | 11 |
| :---: | :-: | :-: | :-: | :-: |
| **1** | 1 | 5 | 7 | 11 |
| **5** | 5 | 1 | 11 | 7 |
| **7** | 7 | 11 | 1 | 5 |
| **11** | 11 | 7 | 5 | 1 |

Nếu ghi ra tất cả các số dư $$a_1, a_2, \dots, a_r$$ nguyên tố cùng nhau với $$n$$, rồi nhân mỗi số với số nguyên $$k$$ nguyên tố cùng nhau với $$n$$, thì $$ka_1, ka_2, \dots, ka_r$$ cũng nguyên tố cùng nhau với $$n$$ và đôi một khác nhau theo modulo $$n$$. Do đó:

$$(ka_1)(ka_2)\cdots(ka_r) \equiv a_1 a_2 \cdots a_r \pmod{n} \implies (k^r - 1) a_1 a_2 \cdots a_r \equiv 0 \pmod{n}.$$

Vì tích $$a_1 a_2 \cdots a_r$$ nguyên tố cùng nhau với $$n$$, ta đi đến **Định lý Euler**:

**Định lý 2.** *Nếu $$k$$ là số nguyên nguyên tố cùng nhau với số nguyên dương $$n$$ thì $$k^r - 1$$ chia hết cho $$n$$, trong đó $$r$$ là số các số nguyên dương nguyên tố cùng nhau với $$n$$ và không vượt quá $$n$$.*

### Các bài tập

- **Bài tập 30.** Chứng minh rằng, nếu số nguyên $$k$$ không chia hết cho 3 thì: a) $$k^3$$ chia 9 dư 1 hoặc dư 8; b) $$k^{81}$$ chia 243 dư 1 hoặc dư 242.
- **Bài tập 33.** Ba chữ số tận cùng trong biểu diễn thập phân của số $$7^{9999}$$ là ba chữ số nào?
- **Bài tập 34.** Chứng minh rằng nếu số nguyên $$a$$ nguyên tố cùng nhau với số nguyên dương $$n > 1$$ thì đồng dư $$ax \equiv b \pmod{n}$$ tương đương với đồng dư $$x \equiv a^{\varphi(n)-1} b \pmod{n}$$.
- **Bài tập 35.** Chứng minh rằng nếu $$n$$ là số nguyên dương lẻ thì $$2^{n!} - 1$$ chia hết cho $$n$$.
- **Bài tập 36\*.** Tìm tất cả các số nguyên dương $$n > 1$$ sao cho tổng $$\sum_{k=1}^{n-1} k^{n-1}$$ chia hết cho $$n$$.
- **Bài tập 37.** Chứng minh rằng với mỗi số nguyên dương $$s$$, tồn tại số nguyên dương $$n$$ chia hết cho $$s$$ và có tổng các chữ số bằng $$s$$.

## 5. Hàm số Euler

Vào năm 1763, Leonhard Euler (1707–1783) đưa vào ký hiệu $$\varphi(n)$$ để chỉ số lượng các số dư (trong phép chia cho $$n$$) nguyên tố cùng nhau với $$n$$. Ví dụ: $$\varphi(1) = 1$$, $$\varphi(4) = 2$$, $$\varphi(12) = 4$$.

Nếu $$p$$ là số nguyên tố thì $$\varphi(p) = p - 1$$, và tổng quát với mọi $$m \ge 1$$:

$$\varphi(p^m) = p^m - p^{m-1} = p^m \left(1 - \frac{1}{p}\right).$$

**Định lý 3 (Tính chất nhân tính).** *Với mọi số nguyên dương $$m, n$$ nguyên tố cùng nhau, ta luôn có*

$$\varphi(m \cdot n) = \varphi(m) \cdot \varphi(n).$$

**Hệ quả.** *Nếu $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$$ là phân tích tiêu chuẩn của $$n$$, thì*

$$\varphi(n) = n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)\cdots\left(1 - \frac{1}{p_k}\right).$$

*Chứng minh Định lý 3:* Xét bảng kích thước $$m \times n$$ gồm các số có dạng $$mx + ny$$ với $$0 \le x < n$$ và $$0 \le y < m$$ (ví dụ với $$n = 5, m = 8$$ ở Bảng 8):

**Bảng 8 ($$n = 5, m = 8$$):**

| $$x \setminus y$$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :---: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **0** | 0 | 5 | 10 | 15 | 20 | 25 | 30 | 35 |
| **1** | 8 | 13 | 18 | 23 | 28 | 33 | 38 | 43 |
| **2** | 16 | 21 | 26 | 31 | 36 | 41 | 46 | 51 |
| **3** | 24 | 29 | 34 | 39 | 44 | 49 | 54 | 59 |
| **4** | 32 | 37 | 42 | 47 | 52 | 57 | 62 | 67 |

Vì $$\gcd(m, n) = 1$$, tất cả $$mn$$ số trong bảng cho các số dư đôi một khác nhau khi chia cho $$mn$$. Mặt khác:

$$\gcd(mx + ny, m) = \gcd(ny, m) = \gcd(y, m), \qquad \gcd(mx + ny, n) = \gcd(mx, n) = \gcd(x, n).$$

Do đó, một số $$mx + ny$$ nguyên tố cùng nhau với $$mn$$ khi và chỉ khi $$y$$ nguyên tố cùng nhau với $$m$$ (có $$\varphi(m)$$ cột) và $$x$$ nguyên tố cùng nhau với $$n$$ (có $$\varphi(n)$$ hàng). Giao của chúng cho đúng $$\varphi(m)\varphi(n)$$ số. Vậy $$\varphi(mn) = \varphi(m)\varphi(n)$$. $$\square$$

### Các bài tập tiếp theo

- **Bài tập 38.** Hãy tìm $$\varphi(2^a \cdot 5^b)$$ với $$a, b$$ là các số nguyên dương.
- **Bài tập 39.** Cho $$p, q$$ là hai số nguyên tố khác nhau. Hãy tìm: a) $$\varphi(1000)$$; b) $$\varphi(p^a q^b)$$.
- **Bài tập 40.** Giải các phương trình: a) $$\varphi(7^x) = 294$$; b) $$\varphi(3^x \cdot 5^y) = 360$$.
- **Bài tập 43.** Chứng minh rằng với mọi số nguyên dương $$m, n$$:
  - a) $$\varphi(m)\varphi(n) = \varphi(\mathrm{BCNN}(m,n))\varphi(\text{ƯCLN}(m,n))$$;
  - b) $$\varphi(mn) = \varphi(\mathrm{BCNN}(m,n))\cdot \text{ƯCLN}(m,n)$$;
  - c) $$\varphi(m)\varphi(n)\cdot \text{ƯCLN}(m,n) = \varphi(mn)\varphi(\text{ƯCLN}(m,n))$$.
- **Bài tập 44.** Cho $$m, n$$ là các số nguyên dương không nguyên tố cùng nhau. Chứng minh rằng $$\varphi(mn) > \varphi(m)\varphi(n)$$.
- **Bài tập 45.** Giải các phương trình: a) $$\varphi(x) = 18$$; b) $$\varphi(x) = 12$$; c) $$x - \varphi(x) = 12$$; d) $$\varphi(x) = x/2$$; e) $$\varphi(x) = x/3$$; f) $$\varphi(x) = x/n$$ ($$n > 3$$); g) $$\varphi(nx) = \varphi(x)$$ ($$n > 1$$).

![Hình 1. Đa giác sao với n = 20](/public/pi/tap2-so10/figures/fermat-da-giac-sao-20.svg)

## Điều gì tiếp theo?

Trong phần 1 và phần 2, chúng tôi đã chứng minh định lý Fermat nhỏ và định lý Euler. Trong các phần tiếp theo, chúng tôi sẽ kể về các *số Carmichael*, các phương pháp tạo ra số nguyên tố lớn, và định lý về căn nguyên thủy. Để chuẩn bị, bạn đọc hãy thử sức với 5 bài toán sau:

1. Hỏi có tồn tại hay không hợp số $$n$$ sao cho với mọi số nguyên $$a$$, hiệu $$a^n - a$$ chia hết cho $$n$$?
2. Chứng minh rằng với mọi số nguyên dương $$n$$, số $$2^n + 1$$ không chia hết cho $$n + 1$$.
3. Chứng minh rằng nếu $$2^n + 1$$ chia hết cho $$n$$ thì $$n = 1$$ hoặc $$n$$ chia hết cho 3.
4. Với những số nguyên dương $$n$$ nào, ta có thể đặt các số $$1, 2, \dots, n - 1$$ lên một đường tròn sao cho với mọi nhóm ba số $$a, b, c$$ nằm liên tiếp theo thứ tự đó, hiệu $$b^2 - ac$$ chia hết cho $$n$$? *(Hình 2 thể hiện một cách đặt thỏa mãn với $$n = 7$$).*

![Hình 2. Cách đặt số trên đường tròn với n = 7](/public/pi/tap2-so10/figures/fermat-vong-tron-7.svg)

5. Với những số nguyên tố $$p$$ nào, sẽ tồn tại số nguyên $$a$$ sao cho $$a^4 + a^3 + a^2 + a + 1$$ chia hết cho $$p$$?
