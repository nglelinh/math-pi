---
layout: pi_article
issue_slug: "tap6-so11"
volume: 6
issue: "11"
year: 2022
slug: "numbers-and-their-digits"
section: "Toán của Bi"
title: "Numbers and their digits"
author: "Nghia Doan"
pages: "20–21"
lang: vi
permalink: /pi/tap6-so11/numbers-and-their-digits/
---

*Nghia Doan*[^1]

[^1]: Canada.

A number is made up of digits.

## Divisibility criteria

We start with some problems using the divisibility criteria for 3, 4, or 8.

**Problem 1.** *What is the greatest multiple of 8 whose digits are all different?*

*Solution.* The greatest multiple of 8 with different digits has at most ten digits. The divisibility rule for 8 states that its last three digits make a number divisible by 8. If we choose the first seven digits to be $$9876543$$, then there are digits $$0, 1$$ and $$2$$ left. The greatest multiple of 8 these three digits can compose is $$120$$. Thus the desired number is $$9876543120$$.

**Problem 2.** *What is the least multiple of 36 that contains only digits 4 and 5?*

*Solution.* Divisibility rule for 9 states that the sum of digits of the number must be $$9, 18, \ldots$$ Let’s examine the sum of the digits from the least possible value 9 and then going up. If the sum is 9, then $$45$$ or $$54$$ are not divisible by 4, so $$9 = 4 + 5$$ is not a possible sum. If the sum is 18, the 2-digit multiple of 4 can be made from two pairs of 4 and 5 is $$44$$. Thus the number is $$5544$$.

**Exercise 1.** Find a 7-digit number containing only digits 2 or digits 3 such that there are more of digits 2 than of digits 3 and the number is divisible by both 3 and 4.

## Remainders of perfect powers

Now we look at the remainders of a perfect power—a perfect square, a perfect cube, or a higher power of integer—when divided by an integer such as 3, 4, 8 or 10, 100 and so on.

**Problem 3.** *Is there a 5-digit perfect square whose sum of digits is 29?*

*Solution.* A perfect square is divisible by 3 or has a remainder of 1 when divided by 3 (why?). Since the remainder of a number when divided by 3 is the same as the remainder of its sum of digits when divided by 3, and 29 has a remainder of 2 when divided by 3 so there is no such number.

**Problem 4.** *Find the perfect cube $$n$$ such that all digits of $$n$$ are 9 except the unit digit, which is 6.*

*Solution.* There is no such perfect cube since a perfect cube has a remainder 0, 1, or 8 when divided by 9.

**Problem 5.** *What is the last digit of $$\left(\cdots\left((7^7)^7\right)\cdots\right)^7$$ (there are 1001 numbers 7)?*

*Solution.* Testing case by case we have $$7 \equiv 7 \pmod{10}$$, $$\left(7^7\right)^7 \equiv 7 \pmod{10}$$, $$\left(\left((7^7)^7\right)^7\right)^7 \equiv 7 \pmod{10}, \ldots$$ By Induction Principle, it can be proved that the last digit of the general expression is 7 if it has an odd amount of 7; otherwise it is 3. The given one has an odd number of 7, so its last digit is 7.

**Problem 6.** *In how many zeros can the number $$1^n + 2^n + 3^n + 4^n$$ end for a positive integer $$n$$?*

*Solution.* For $$n = 1$$, and 2, the sum ends in one and two zeros. Now, for all $$n \ge 3$$, $$2^n + 4^n$$ are divisible by 8, and $$1^n + 3^n$$ congruent to 2 or 4 modulo 8. Thus, the sum cannot end in three or more zeros.

**Exercise 2.** Find the last five digits of $$5^{1981}$$.

**Exercise 3.** Find $$n > 3$$ such that the $$(n+1)$$-digit binary number $$\overline{10\ldots 01}_2$$ is a perfect power of 3.

## Relations between digits of a number

**Problem 7.** *Digits $$a, b$$, and $$c$$ are used to form 3-digit numbers $$\overline{abc}, \overline{bca}$$, and $$\overline{cab}$$. The sum of these numbers is 1332, find $$a + b + c$$.*

*Solution.* $$\overline{abc} = 100a + 10b + c$$, similarly with others. Their sum is $$111(a + b + c) = 1332$$, $$a + b + c = 12$$.

**Problem 8.** *Find all 4-digit numbers $$n$$ whose sum of digits is $$2010 - n$$.*

*Solution.* Let $$n = \overline{abcd}$$. Then $$1001a + 101b + 11c + 2d = 2010$$. If $$a = 1$$, then $$b = 9$$, so $$11c + 2d = 100$$, so $$c = 8, d = 2$$. If $$a = 2$$, then $$b = c = 0, d = 4$$. The solutions are $$1982, 2004$$.

**Exercise 4.** Find a positive integer $$a$$ such that $$(1 + 2 + \dots + a) - 1000a$$ is a 3-digit number.

## Hints to the exercises

**Exercise 1.** First find the last two digits based on divisibility rule for 4. Then find the number of digits 2 in the first five digits.

**Exercise 2.** Let $$\overline{10\ldots 01}_2 = 2^n + 1 = 3^m$$. There are two cases: $$m$$ is odd or even.

**Exercise 3.** There are two cases, $$a < 1999$$ and $$a \ge 2000$$.

**Exercise 4.** Find the last 5 digits of $$5^{1981} - 5^5 = 5^5(5^{1976} - 1)$$.

## New Words

- **Binary (adj):** nhị phân
- **Criteria (n, pl):** dấu hiệu
- **Cube (n):** lập phương
- **Digit (n):** chữ số
- **Divisibility (n):** tính chia hết
- **Multiple (n):** bội số
- **Perfect (adj):** hoàn thiện
- **Perfect square (n):** số chính phương
- **Power (n):** lũy thừa
- **Relation (n):** hệ thức
- **Remainder (n):** số dư (trong phép chia)
