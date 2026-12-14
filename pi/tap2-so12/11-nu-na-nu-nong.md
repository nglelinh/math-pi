---
layout: pi_article
issue_slug: "tap2-so12"
volume: 2
issue: 12
year: 2018
slug: "nu-na-nu-nong"
section: "Quán Toán"
title: "Nu na nu nống"
author: "Trần Việt Cường, Nguyễn Thọ Tùng"
pages: "50–52"
lang: vi
permalink: /pi/tap2-so12/nu-na-nu-nong/
---

Trò chơi dân gian *"Nu na nu nống"* gắn liền với bài đồng dao gồm $$4 \times 7 = 28$$ từ:

> *Nu na nu nống*  
> *Đánh trống phất cờ*  
> *Mở cuộc thi đua*  
> *Chân ai sạch sẽ*  
> *Gót đỏ hồng hào*  
> *Không bẩn tí nào*  
> *Được vào đánh trống.*

Xét phiên bản sửa đổi luật chơi: $$k$$ người chơi ngồi thành vòng tròn, lần lượt theo chiều kim đồng hồ vỗ tay theo từng từ của bài hát; người vỗ tay ở từ cuối cùng thắng lượt đó, và lượt sau bắt đầu từ người kế tiếp theo chiều kim đồng hồ.

## Bài toán 1

**Đề bài.** *Gọi $$k$$ là số người chơi. Tìm $$k$$ sao cho mỗi người chơi đều có thể thắng ít nhất một lần.*

**Lời giải.** Người thứ $$i$$ ($$i \in \{1, 2, \dots, k\}$$) có thể thắng khi và chỉ khi tồn tại các số tự nhiên $$m, n$$ sao cho

$$nk + i = 28m.$$

Nếu tồn tại nghiệm thì với $$i = 1$$ ta có $$nk + 1 = 28m$$, suy ra $$\gcd(28, k) = 1$$. Ngược lại, nếu $$\gcd(28, k) = 1$$ thì với mỗi $$i \in \{1, \dots, k\}$$, tập $$\{nk + i\}_{n=1}^{28}$$ là một hệ thặng dư đầy đủ modulo $$28$$, nên luôn tồn tại $$n$$ để $$28 \mid (nk + i)$$. Hơn nữa khi $$\gcd(28, k) = 1$$, sau $$k$$ lượt hát, mỗi người đều thắng đúng một lần.

*(Tổng quát: tồn tại hai số nguyên $$x, y$$ sao cho $$ax + by = c$$ khi và chỉ khi $$\gcd(a, b) \mid c$$.)*

## Biến thể với nhiều bài hát khác nhau

Gọi *độ dài* của một bài hát là số từ của bài hát đó. Hai bài hát độ dài $$a, b$$ gọi là *tương đương* nếu $$a \equiv b \pmod{k}$$. Nếu ở lượt thứ $$i$$ ta hát bài có độ dài $$a_i$$, thì sau $$k$$ lượt mỗi người thắng đúng một lần khi và chỉ khi

$$\{a_1,\; a_1 + a_2,\; \dots,\; a_1 + a_2 + \dots + a_k\}$$

là một hệ thặng dư đầy đủ modulo $$k$$.

**Bài toán 2.** *Tồn tại hay không $$k$$ bài hát đôi một không tương đương, sao cho nếu sử dụng $$k$$ bài hát này thì mỗi người, trong tổng số $$k$$ người chơi, đều có thể thắng đúng một lần sau $$k$$ lượt hát?*

Nói cách khác, tồn tại hay không một hệ thặng dư đầy đủ $$\{a_1, a_2, \dots, a_k\}$$ modulo $$k$$ sao cho $$\{a_1, a_1 + a_2, \dots, a_1 + \dots + a_k\}$$ cũng là một hệ thặng dư đầy đủ modulo $$k$$?

**Nhận xét 2.** *Nếu tồn tại $$k$$ bài hát thỏa mãn yêu cầu Bài toán 2 thì $$k$$ phải là số chẵn.*

*Chứng minh.* Vì $$\{a_1, a_1 + a_2, \dots, a_1 + \dots + a_k\}$$ là hệ thặng dư đầy đủ modulo $$k$$ nên $$k \nmid a_i$$ với mọi $$i = 2, \dots, k$$; còn $$\{a_1, \dots, a_k\}$$ là hệ thặng dư đầy đủ modulo $$k$$ nên $$k \mid a_1$$. Do đó $$k \nmid (a_1 + a_2 + \dots + a_k)$$. Mặt khác $$a_1 + a_2 + \dots + a_k \equiv \frac{k(k+1)}{2} \pmod{k}$$, suy ra $$k \nmid \frac{k(k+1)}{2}$$, tức $$k$$ chẵn.

Các ví dụ bộ $$(a_1, \dots, a_k)$$ tìm được bằng máy tính cho $$k$$ chẵn đến $$18$$:

- $$k = 2$$: $$(0, 1)$$
- $$k = 4$$: $$(0, 1, 2, 3)$$
- $$k = 6$$: $$(0, 1, 4, 3, 2, 5)$$
- $$k = 8$$: $$(0, 1, 2, 3, 4, 5, 6, 7)$$
- $$k = 10$$: $$(0, 1, 2, 3, 6, 7, 5, 4, 9, 8)$$
- $$k = 12$$: $$(0, 1, 2, 4, 7, 3, 6, 11, 10, 8, 5, 9)$$
- $$k = 14$$: $$(0, 1, 2, 3, 4, 8, 7, 12, 10, 11, 6, 5, 13, 9)$$
- $$k = 16$$: $$(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15)$$
- $$k = 18$$: $$(0, 1, 2, 3, 4, 5, 7, 8, 11, 6, 14, 9, 16, 17, 13, 12, 15, 10)$$

**Bài toán 3.** *Chứng minh rằng nếu $$k = 2^n$$ thì sẽ tồn tại $$k$$ bài hát thỏa mãn yêu cầu của Bài toán 2.*
