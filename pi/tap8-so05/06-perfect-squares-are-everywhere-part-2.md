---
layout: pi_article
issue_slug: "tap8-so05"
section: "Maths & English"
title: "Perfect squares are everywhere (Part II)"
author: "Nghia Doan"
pages: "18–19"
lang: vi
permalink: /pi/tap8-so05/perfect-squares-are-everywhere-part-2/
---

*In Part II of this bilingual Maths & English series, we continue exploring the elegance of perfect squares through five classic number theory problems (Examples 6–10).*

### Example 6
Let $$a, b, c$$ be positive integers such that $$ab$$ and $$bc$$ are perfect squares. Prove that $$ac$$ is also a perfect square.

**Solution.** Since $$ab$$ and $$bc$$ are perfect squares, their product $$(ab)(bc) = b^2(ac)$$ is a perfect square. Because $$b^2$$ is a positive perfect square, dividing by $$b^2$$ shows that $$ac$$ must also be a perfect square.

### Example 7 (Brahmagupta–Fibonacci identities)
Prove that the product of two sums of two squares is again a sum of two squares:

$$(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 = (ac + bd)^2 + (ad - bc)^2.$$

Similarly, for numbers of the form $$x^2 + 2y^2$$:

$$(a^2 + 2b^2)(c^2 + 2d^2) = (ac - 2bd)^2 + 2(ad + bc)^2.$$

**Remark.** Expanding both sides directly verifies these remarkable identities, which are fundamental in algebraic number theory and Diophantine equations.

### Example 8
Let $$x, y, z$$ be positive integers with $$\gcd(x, y, z) = 1$$ satisfying

$$\frac{1}{x} + \frac{1}{y} = \frac{1}{z}.$$

Prove that $$x + y$$ is a perfect square.

**Solution.** The equation is equivalent to $$z(x + y) = xy$$. Let $$d = \gcd(x, y)$$, so $$x = da$$ and $$y = db$$ with $$\gcd(a, b) = 1$$. Then

$$z(a + b) = dab.$$

Since $$\gcd(a, b) = 1$$, we have $$\gcd(a + b, ab) = 1$$, so $$a + b \mid d$$. Write $$d = k(a + b)$$; then $$z = kab$$. As $$\gcd(x, y, z) = 1$$, we must have $$k = 1$$, hence $$d = a + b$$. Therefore,

$$x + y = d(a + b) = (a + b)^2,$$

which is a perfect square!

### Example 9
Prove that if a positive integer $$N$$ can be written in the form $$3x^2 + 32y^2$$ for integers $$x, y$$, then $$97N$$ can also be written in the same form.

**Solution.** Note that $$97 = 1^2 + 3 \cdot 32 = 1^2 + 96$$ (or more directly, $$97 = 1^2 + 3 \cdot 32 \cdot 1^2$$). Using the generalized Brahmagupta identity

$$(u^2 + 96v^2)(3x^2 + 32y^2) = 3(ux + 32vy)^2 + 32(uy - 3vx)^2$$

with $$u = 1, v = 1$$, we obtain

$$97(3x^2 + 32y^2) = 3(x + 32y)^2 + 32(y - 3x)^2.$$

### Example 10
Define the sequence $$(a_n)$$ by $$a_0 = 9$$ and $$a_{n+1} = 10a_n + (-1)^n$$ for all $$n \ge 0$$. Determine whether the sequence contains any perfect squares for $$n \ge 1$$.

**Solution.** Computing the first few terms: $$a_0 = 9 = 3^2$$, $$a_1 = 91$$, $$a_2 = 909$$, $$a_3 = 9091, \dots$$
Checking modulo $$8$$:
- $$a_1 = 91 \equiv 3 \pmod 8$$,
- $$a_2 = 10 \cdot 91 - 1 = 909 \equiv 5 \pmod 8$$,
- $$a_3 = 10 \cdot 909 + 1 \equiv 2 \cdot 5 + 1 = 11 \equiv 3 \pmod 8$$.

By induction, for all $$n \ge 1$$, $$a_n \equiv 3$$ or $$5 \pmod 8$$. Since every odd perfect square is congruent to $$1 \pmod 8$$, no term $$a_n$$ with $$n \ge 1$$ is a perfect square.
