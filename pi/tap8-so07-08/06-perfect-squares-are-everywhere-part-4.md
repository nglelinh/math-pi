---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Maths & English"
title: "Perfect squares are everywhere (Part IV)"
authors: "Nghia Doan (Ottawa, Canada)"
pages: "23–24"
lang: vi
permalink: /pi/tap8-so07-08/06-perfect-squares-are-everywhere-part-4/
---

This article is the fourth part of the series on the expedition to find *Perfect Squares*.

**Example 16.** $$n$$ is an arbitrary positive integer. Find positive integer $$m$$ such that

$$\binom{m}{2} = 3\binom{n}{4}.$$

*Solution.* First we prove the following claim:

> The product of $$4$$ consecutive positive integers plus one is always a perfect square.

Let $$n$$ be an arbitrary positive integer $$> 3$$, we have

$$\begin{aligned}
n(n-1)(n-2)(n-3) + 1 &= n(n-3)\cdot(n-1)(n-2) + 1 \\
&= (n^2 - 3n)(n^2 - 3n + 2) + 1 \\
&= \bigl((n^2 - 3n) + 1\bigr)^2.
\end{aligned}$$

Now come back to our problem, by the claim we have:

$$\begin{aligned}
\binom{m}{2} = 3\binom{n}{4}
&\iff \frac{m(m-1)}{2} = \frac{3n(n-1)(n-2)(n-3)}{1\cdot 2\cdot 3\cdot 4} \\
&\iff 4m(m-1) = n(n-1)(n-2)(n-3) = \bigl((n^2 - 3n) + 1\bigr)^2 - 1 \\
&\iff (2m - 1)^2 = \bigl((n^2 - 3n) + 1\bigr)^2 \\
&\iff m = \frac{1}{2}(n^2 - 3n + 2) = \frac{(n-1)(n-2)}{2} = \binom{n-1}{2}.
\end{aligned}$$

**Example 17.** Prove that if the sum $$x + y$$ can be written as a sum of a perfect square and thrice of another perfect square, then the sum $$x^3 + y^3$$ can also be written as a sum of a perfect square and thrice of another perfect square. In other words, if there exist integers $$a, b$$ such that $$x + y = a^2 + 3b^2$$, then there exist integers $$c, d$$ such that

$$x^3 + y^3 = c^2 + 3d^2.$$

*Solution.* First we prove the following claim:

> If $$x$$ and $$y$$ are sums of a perfect square and thrice of another perfect square, then $$xy$$ is also a sum of a perfect square and thrice of another perfect square. In other words, if there are integers $$a, b, c, d$$ such that $$x = a^2 + 3b^2$$, $$y = c^2 + 3d^2$$, then $$xy = (a^2 + 3b^2)(c^2 + 3d^2)$$ can be written as a sum of a perfect square and thrice of another perfect square.

It is easy to verify that

$$(a^2 + 3b^2)(c^2 + 3d^2) = (ac - 3bd)^2 + 3(ad + bc)^2.$$

Now, write $$x + y = a^2 + 3b^2$$, we have that $$x^3 + y^3 = (x + y)(x^2 - xy + y^2)$$, where (assuming without loss of generality that $$x$$ is even in the second case):

$$x^2 - xy + y^2 = \begin{cases} \left(\dfrac{x+y}{2}\right)^2 + 3\left(\dfrac{x-y}{2}\right)^2, & \text{if } x, y \text{ have the same parity,} \\ \left(\dfrac{x}{2} - y\right)^2 + 3\left(\dfrac{x}{2}\right)^2, & \text{if } x, y \text{ have different parity.} \end{cases}$$

Thus, $$x^2 - xy + y^2$$ can be written as a sum of a perfect square and thrice of another perfect square. Hence, $$x^3 + y^3$$ can be written as a sum of a perfect square and thrice of another perfect square.

**Example 18.** Prove that for integers $$x, y$$ such that

$$2x^2 + x = 3y^2 + y,$$

then $$2x + 2y + 1$$ and $$3x + 3y + 1$$ are perfect squares.

*Solution.* First, note that:

$$\begin{aligned}
(2x + 2y + 1)(x - y) &= 2x^2 - 2xy + 2yx - 2y^2 + x - y \\
&= 2x^2 - 2y^2 + 3y^2 - 2x^2 = y^2, \\
(3x + 3y + 1)(x - y) &= 3x^2 - 3xy + 3yx - 3y^2 + x - y \\
&= 3x^2 - 3y^2 + 3y^2 - 2x^2 = x^2.
\end{aligned}$$

Now, $$(2x + 2y + 1)(3x + 3y + 1)(x - y)^2 = (xy)^2$$. If $$xy = 0$$, then $$x = 0$$ or $$y = 0$$. From the given equality, we see that both numbers $$x$$ and $$y$$ are equal to $$0$$ if one of them is $$0$$. Then both $$2x + 2y + 1$$ and $$3x + 3y + 1$$ are $$1$$ and thus are perfect squares.

Now, suppose that $$xy \neq 0$$. Let $$d \mid \gcd(2x + 2y + 1, 3x + 3y + 1)$$, then $$d \mid (3x + 3y + 1) - (2x + 2y + 1) = x + y$$. This implies that $$d \mid (2x + 2y + 1) - 2(x + y) = 1$$. Therefore $$\gcd(2x + 2y + 1, 3x + 3y + 1) = 1$$, and since $$(2x + 2y + 1)(3x + 3y + 1)(x - y)^2 = (xy)^2$$, each of $$2x + 2y + 1$$ and $$3x + 3y + 1$$ is a perfect square.

**Example 19.** Prove that the sum of squares of twelve positive consecutive integers is not divisible by the sum of them. In other words, if $$n$$ is a non-negative integer, then

$$(n+1) + (n+2) + \dots + (n+12) \nmid (n+1)^2 + (n+2)^2 + \dots + (n+12)^2.$$

*Solution.* First, note that the sum of any three positive consecutive integers is divisible by $$3$$, thus the sum of twelve positive consecutive integers is divisible by $$3$$, too. On the other hand, the sum of squares of three consecutive integers when divided by $$3$$ leaves a remainder of $$2$$, so the sum of squares of twelve positive consecutive integers when divided by $$3$$ has a remainder $$2$$ (since $$4 \times 2 = 8 \equiv 2 \pmod{3}$$). The conclusion follows.

**Example 20.** Let $$N$$ be a $$16$$-digit number, where none of its digits can be $$0, 1, 4,$$ or $$9$$. Prove that there exist some of its consecutive digits such that their product is a perfect square.

*Solution.* Let $$N = \overline{a_1 a_2 \dots a_{16}}$$. Consider the following sequence of $$16$$ terms:

$$a_1,\; a_1 a_2,\; \dots,\; a_1 a_2 \dots a_{16}. \qquad (*)$$

Note that since each of $$a_1, a_2, \dots, a_{16}$$ can only be $$2, 3, 5, 6, 7, 8$$, each of the terms can only be factored as

$$2^{2\alpha_2 + \beta_2} \cdot 3^{2\alpha_3 + \beta_3} \cdot 5^{2\alpha_5 + \beta_5} \cdot 7^{2\alpha_7 + \beta_7},$$

where $$\alpha_i$$ ($$i = 2, 3, 5, 7$$) are non-negative integers, and $$\beta_i$$ ($$i = 2, 3, 5, 7$$) are $$0$$ or $$1$$.

Thus, the sequence $$(*)$$ is one-to-one corresponding to a sequence of four-digit binaries $$\beta_2\beta_3\beta_5\beta_7$$. If there is a $$0000$$ binary, then it is the term in $$(*)$$ which is a perfect square. If there is no such binary, then among $$16$$ terms, two should have the same four-digit binaries $$\beta_2\beta_3\beta_5\beta_7$$ (by the Pigeonhole Principle, as there are only $$2^4 - 1 = 15$$ non-zero four-digit binaries). Let assume that they are $$a_1 a_2 \dots a_i$$ and $$a_1 a_2 \dots a_j$$, where $$i < j$$, then

$$\frac{a_1 a_2 \dots a_j}{a_1 a_2 \dots a_i} = a_{i+1} a_{i+2} \dots a_j$$

has a $$0000$$ binary representation of its prime factorization. This product is a perfect square.

Note that $$16$$ is the best possible lower limit. For $$15$$, the following number $$232523272325232$$ is a counterexample.
