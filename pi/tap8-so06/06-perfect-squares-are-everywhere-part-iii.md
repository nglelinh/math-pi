---
layout: pi_article
issue_slug: "tap8-so06"
section: "Toán của Bi"
title: "Perfect squares are everywhere (Part III)"
author: "Nghia Doan"
pages: "20–21"
lang: vi
permalink: /pi/tap8-so06/perfect-squares-are-everywhere-part-iii/
---

*Nghia Doan (Ottawa, Canada).*

This article is the third part of the series on expedition to find *Perfect Squares*.

**Example 11.** Prove that, for all distinct values of $$a, b$$, and $$c$$, such that

$$\frac{1}{b - c} + \frac{1}{c - a} + \frac{1}{a - b}$$

is an integer (not necessarily positive), then the expression

$$\frac{1}{(b - c)^2} + \frac{1}{(c - a)^2} + \frac{1}{(a - b)^2}$$

is a perfect square.

*Solution 1.* Let $$x = \frac{1}{b - c}$$, $$y = \frac{1}{c - a}$$, $$z = \frac{1}{a - b}$$, then

$$xy + yz + zx = \frac{(a - b) + (b - c) + (c - a)}{(a - b)(b - c)(c - a)} = 0 \Rightarrow x^2 + y^2 + z^2 = (x + y + z)^2.$$

Therefore,

$$\frac{1}{(b - c)^2} + \frac{1}{(c - a)^2} + \frac{1}{(a - b)^2} = \left(\frac{1}{b - c} + \frac{1}{c - a} + \frac{1}{a - b}\right)^2.$$

*Solution 2.* Let $$A = b - c$$, $$B = c - a$$, $$C = a - b$$, then $$A + B + C = 0$$, therefore:

$$\left(\frac{1}{A} + \frac{1}{B} + \frac{1}{C}\right)^2 = \frac{1}{A^2} + \frac{1}{B^2} + \frac{1}{C^2} + \frac{2ABC(A + B + C)}{(ABC)^2} = \frac{1}{(b - c)^2} + \frac{1}{(c - a)^2} + \frac{1}{(a - b)^2}.$$

The conclusion follows.

---

**Example 12.** Find all (including negative) integer solutions of

$$n^2(n - 1)^2 = 4(m^2 - 1).$$

*Solution 1.* The left hand side of the equation is a perfect square, thus the right hand side must be a perfect square, too. It means that $$m^2 - 1$$ is a perfect square. Since $$m^2$$ is a perfect square and the only pair of perfect squares with difference $$1$$ is $$(0, 1)$$, we have $$m^2 = 1$$, or $$m = \pm 1$$. Now $$n^2(n - 1)^2 = 0$$, so $$n = 0$$ or $$n = 1$$. Hence, the solutions are

$$\{(n, m)\} = \{(0, -1), (0, 1), (1, -1), (1, 1)\}.$$

*Solution 2.* Rewrite the equation as:

$$\left(n(n - 1)\right)^2 - (2m)^2 = -4 \quad \text{or} \quad (2m)^2 - \left(n(n - 1)\right)^2 = 4,$$

$$\left(2m - n(n - 1)\right)\left(2m + n(n - 1)\right) = 4.$$

Note that both $$n(n - 1)$$ and $$2m$$ are even, thus their sum and difference are even, too. Therefore both factors equal $$2$$ or both equal $$-2$$, giving $$n(n - 1) = 0$$ and $$m = \pm 1$$. Hence, the solutions are $$\{(n, m)\} = \{(0, -1), (0, 1), (1, -1), (1, 1)\}$$.

---

**Example 13.** Prove that for $$n$$ positive integer the following number is a perfect square:

$$m = 1\underbrace{77\dots 7}_{n}92\underbrace{88\dots 8}_{n-1}921.$$

*Solution.* Note that

$$\underbrace{77\dots 7}_{n} = \frac{7}{9}\underbrace{99\dots 9}_{n} = \frac{7}{9}(10^n - 1), \qquad \underbrace{88\dots 8}_{n-1} = \frac{8}{9}(10^{n-1} - 1).$$

Then

$$\begin{aligned} m &= 1 \cdot 10^{2n+4} + \frac{7}{9}(10^n - 1) \cdot 10^{n+4} + 92 \cdot 10^{n+2} + \frac{8}{9}(10^{n-1} - 1) \cdot 10^3 + 921 \\ &= \frac{1}{9}\left(16 \cdot 10^{2n+4} + 136 \cdot 10^{n+2} + 289\right) = \frac{1}{9}\left(4 \cdot 10^{n+2} + 17\right)^2. \end{aligned}$$

Since $$4 \cdot 10^{n+2} + 17$$ is divisible by $$3$$, $$\left(4 \cdot 10^{n+2} + 17\right)^2$$ is divisible by $$9$$, thus $$\frac{\left(4 \cdot 10^{n+2} + 17\right)^2}{9}$$ is a perfect square.

---

**Example 14.** $$N$$ is a 4-digit perfect square all of whose decimal digits are less than seven. Increasing each digit by three we obtain a perfect square again. Find $$N$$.

*Solution 1.* Let $$n^2 = N = \overline{abcd} = 10^3 a + 10^2 b + 10c + d$$, where $$a, b, c, d$$ are integers with $$1 \le a \le 6$$ and $$0 \le b, c, d \le 6$$. Then there exists an integer $$m$$ such that:

$$m^2 = 10^3(a + 3) + 10^2(b + 3) + 10(c + 3) + (d + 3) = n^2 + 3333 \Rightarrow (m - n)(m + n) = 3 \cdot 11 \cdot 101.$$

Since $$m \le 99$$ and $$n^2 \le 6666 \Rightarrow n \le 81$$, we have $$m + n = 101$$ and $$m - n = 33$$, so $$n = 34$$; hence $$N = 1156$$.

*Solution 2.* Note that the unit digit of the perfect square $$N$$ must be one of $$0, 1, 4, 6, 9$$. Since $$N + 3333$$ is also a perfect square, the unit digit of $$N$$ must be $$1$$ or $$6$$. Testing all 4-digit squares between $$1000$$ and $$6666$$ ending in $$1$$ or $$6$$ with all digits $$\le 6$$ yields $$N = 1156$$.

---

**Example 15.** $$n$$ is a non-negative integer; prove that

$$3^n + 2 \cdot 17^n$$

is never a perfect square.

*Solution 1.* First, $$3^n + 2 \cdot 17^n = 3$$ if $$n = 0$$, so it is not a perfect square. For $$n \ge 1$$, $$17^n \equiv 1 \pmod{8}$$, $$3^{2k} \equiv 1 \pmod{8}$$, $$3^{2k+1} \equiv 3 \pmod{8}$$, thus

$$3^n + 2 \cdot 17^n \equiv \begin{cases} 3 \pmod{8}, & \text{if } n \text{ is even,} \\ 5 \pmod{8}, & \text{if } n \text{ is odd.} \end{cases}$$

However, for any integer $$m$$, $$m^2 \equiv 0, 1, \text{ or } 4 \pmod{8}$$. Hence, $$3^n + 2 \cdot 17^n$$ is never a perfect square.

*Solution 2.* First, $$3^n + 2 \cdot 17^n = 3$$ if $$n = 0$$, not a perfect square. For $$n \ge 1$$, $$17^n \equiv 2^n \pmod{5}$$, so the sequence of remainders of $$2 \cdot 17^n$$ modulo $$5$$ is periodic with period $$4, 3, 1, 2$$, while the sequence of remainders of $$3^n$$ modulo $$5$$ is periodic with period $$3, 4, 2, 1$$. Therefore the remainders of $$3^n + 2 \cdot 17^n$$ modulo $$5$$ have period $$2, 2, 3, 3$$. However, any perfect square modulo $$5$$ leaves remainder $$0, 1$$, or $$4$$. Hence $$3^n + 2 \cdot 17^n$$ is never a perfect square.

## Vocabulary *(tr. 36)*

- **Conclusion** *(d.t)*: kết luận.
- **Decimal** *(t.t)*: thập phân, thuộc về hệ thập phân.
- **Difference** *(d.t)*: sai khác, hiệu số.
- **Digit** *(d.t)*: chữ số.
- **Distinct** *(t.t)*: phân biệt.
- **Equation** *(d.t)*: phương trình.
- **Expression** *(d.t)*: biểu thức.
- **Even** *(t.t)*: chẵn.
- **Integer** *(d.t)*: số nguyên.
- **Negative** *(t.t)*: âm.
- **Pair** *(d.t)*: cặp.
- **Periodic** *(t.t)*: tuần hoàn.
- **Positive** *(t.t)*: dương.
- **Remainder** *(d.t)*: số dư.
- **Solution** *(d.t)*: nghiệm, lời giải.
- **Sequence** *(d.t)*: dãy số.
- **Square** *(d.t)*: số chính phương; **perfect square**: số chính phương.
- **Sum** *(d.t)*: tổng.
- **Value** *(d.t)*: giá trị.
