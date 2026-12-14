---
layout: pi_article
issue_slug: "tap2-so11"
volume: 2
issue: 11
year: 2018
slug: "04-dinh-ly-fermat-nho-phan-3"
section: "Giải toán cùng bạn"
title: "Định lý Fermat nhỏ (Phần 3)"
author: "V. Senderov, A. Spivak (Lê Huy phỏng dịch)"
pages: "22–31"
lang: vi
permalink: /pi/tap2-so11/04-dinh-ly-fermat-nho-phan-3/
---

Tiếp nối phần 1 và phần 2, phần 3 khám phá **tính tuần hoàn** của dãy số dư khi chia các lũy thừa của một số nguyên $$a$$ cho một số nguyên tố $$p$$, dẫn tới một cách tiếp cận và chứng minh khác cho **Định lý Fermat nhỏ**.

## 6. Tính tuần hoàn của dãy số dư lũy thừa

Một dãy vô hạn $$(x_n)_{n \ge 1}$$ được gọi là **tuần hoàn** nếu tồn tại số nguyên dương $$T$$ sao cho $$x_n = x_{n+T}$$ với mọi $$n \ge 1$$; số nguyên dương $$T$$ nhỏ nhất như vậy gọi là *chu kỳ* của dãy.

Xét dãy số dư của $$2^n \pmod{11}$$ (Bảng 10):

| $$n$$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$2^n \bmod 11$$ | 2 | 4 | 8 | 5 | 10 | 9 | 7 | 3 | 6 | 1 | 2 | 4 |

![Tính tuần hoàn của 2^n mod 11](/public/pi/tap2-so11/figures/fermat-little-periodicity.svg)

Ta thấy dãy tuần hoàn thuần túy với chu kỳ $$T = 10 = 11 - 1$$, và tại $$n = 10$$ ta có $$2^{10} \equiv 1 \pmod{11}$$.

## Tổng quát hóa và Định lý Fermat nhỏ

Với mọi số nguyên tố $$p$$ và số nguyên $$a$$ không chia hết cho $$p$$:
1. Vì chỉ có $$p - 1$$ số dư khác 0 modulo $$p$$, theo nguyên lý Dirichlet dãy $$(a^n \bmod p)_{n \ge 1}$$ phải lặp lại.
2. Do $$\gcd(a, p) = 1$$, phép nhân cho $$a$$ là một song ánh trên tập các lớp thặng dư khác 0 modulo $$p$$, nên dãy tuần hoàn thuần túy với chu kỳ $$d$$ (gọi là **cấp** của $$a$$ modulo $$p$$).
3. Mọi phần tử trong tập $$\{1, 2, \dots, p-1\}$$ phân hoạch thành các lớp kề có kích thước bằng nhau đều bằng $$d$$, suy ra $$d \mid (p - 1)$$, và do đó:

$$a^{p-1} \equiv 1 \pmod p.$$
