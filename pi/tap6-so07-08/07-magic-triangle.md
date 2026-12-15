---
layout: pi_article
issue_slug: "tap6-so07-08"
volume: 6
issue: "7-8"
year: 2022
slug: "magic-triangle"
section: "Toán của Bi"
title: "Magic Triangle"
author: "Ngô Văn Minh"
pages: "20–21"
lang: vi
permalink: /pi/tap6-so07-08/magic-triangle/
---

A Magic Triangle is an arrangement of the integers from 1 to $$n$$ on the sides of a triangle such that each side has the same number of integers, called the order of the triangle, and that the sum of integers on each side is a constant, called the magic sum of the triangle. A Magic Triangle is also called a Perimeter Magic Triangle.

Now let’s try to build some Magic Triangles!

**Problem 1** (Magic Triangle of order 3 and magic sum 9). Arrange the numbers from 1 to 6 into the circles in the triangle below so that the magic sum is equal to 9.

![Tam giác ma thuật bậc 3 trống](/public/pi/tap6-so07-08/figures/fig-07-order3-empty.svg)

*Solution:* Let $$a, b, c$$ be the numbers on the vertices of the triangle and $$S$$ be the sum of all numbers in a side (the magic sum).

Summing the 3 sides of the triangle, we get:

$$3S = 3 \times 9 = (1 + 2 + 3 + 4 + 5 + 6) + (a + b + c),$$

whence

$$a + b + c = 27 - 21 = 6.$$

There is only one three-number set $$(1, 2, 3)$$ which sums up to 6.

We place $$1, 2, 3$$ to the vertices of the triangle. Since the magic sum is 9, we can compute the other numbers right away.

![Tam giác ma thuật bậc 3 tổng bằng 9](/public/pi/tap6-so07-08/figures/fig-07-order3-sol9.svg)

We can either flip or rotate a given Magic Triangle and a new set of Magic Triangles will appear:

![Phép lật và phép xoay tam giác ma thuật](/public/pi/tap6-so07-08/figures/fig-07-flip-rotate.svg)

**Problem 2.** Arrange the numbers from 1 to 6 to make a Magic Triangle of order 3 so that the sum of each side is equal to 13.

*Solution:* Arguing as above, we have the following equation:

$$3S = 3 \times 13 = (1 + 2 + 3 + 4 + 5 + 6) + (a + b + c),$$

whence

$$a + b + c = 39 - 21 = 18.$$

There are apparently no three-number subset of $$\{1, 2, 3, 4, 5, 6\}$$ which sums up to 18 (the largest sum is: $$6 + 5 + 4 = 15$$). This means that there is no Magic Triangle with magic sum 13.

**Problem 3.** In the picture below, there are three big circles, each of which intersects the other two at four small circles (colored gray). Arrange the numbers from 1 to 6 into the small circles so that the sum of numbers on each big circle is equal to 14.

![Ba đường tròn lớn giao nhau tại 6 vòng tròn nhỏ](/public/pi/tap6-so07-08/figures/fig-07-circles-empty.svg)

*Solution:*

![Đặt nhãn a, b, c, d, e, f cho 6 vòng tròn nhỏ](/public/pi/tap6-so07-08/figures/fig-07-circles-labeled.svg)

As shown in the diagram, we call the numbers in the small circles $$a, b, c, d, e, f$$. Thus, we have:

$$a + b + c + d + e + f = 21, \qquad (1)$$

$$a + b + d + e = 14, \qquad (2)$$

$$a + f + d + c = 14. \qquad (3)$$

Adding Equations (2) and (3), we get:

$$(a + b + d + e) + (a + f + d + c) = 28,$$

or

$$(a + b + c + d + e + f) + (a + d) = 28.$$

Combining this equation with (1), we get:

$$a + d = 7. \qquad (4)$$

Plugging (4) in (3) and (2), we have:

$$c + f = 7,$$

and

$$e + b = 7.$$

We remark that each of the pairs $$(a, d), (c, f), (b, e)$$ is at the intersections of a pair of big circles. There are only three partitions of 7 into sums of two positive integers:

$$7 = 1 + 6 = 2 + 5 = 3 + 4.$$

Therefore, we could fill in the two-number sets $$(1, 6), (2, 5), (3, 4)$$ in any order into the pairs of small circles $$(a, d), (c, f), (b, e)$$, and we will get a different result for each choice. Two such examples are:

![Hai cách điền số cho Bài 3](/public/pi/tap6-so07-08/figures/fig-07-circles-sol1.svg)

![Cách điền số thứ hai cho Bài 3](/public/pi/tap6-so07-08/figures/fig-07-circles-sol2.svg)

Now, solve some exercises yourself!

**Exercise 1.** Arrange the numbers from 1 to 6 into the circles on the triangle so that the magic sum is equal to 10.

![Bài tập 1 - Tam giác ma thuật bậc 3](/public/pi/tap6-so07-08/figures/fig-07-order3-empty.svg)

**Exercise 2.** Arrange the numbers from 1 to 9 into the circles so that each side of the triangle sums up to 17.

![Bài tập 2 - Tam giác ma thuật bậc 4](/public/pi/tap6-so07-08/figures/fig-07-order4-empty.svg)

**Exercise 3.** Fill the numbers from 1 to 9 into the circles so that each side of the triangle sums up to $$N$$. Find the range of $$N$$ so that solutions exist.

![Bài tập 3 - Tam giác ma thuật bậc 4](/public/pi/tap6-so07-08/figures/fig-07-order4-empty.svg)

### New words

- Magic Triangle: Tam giác ma thuật
- vertex (n, plural vertices): đỉnh
- appear (v): xuất hiện
- order (n): cấp (bậc)
- arrange (v): sắp xếp
- analysis (n): sự phân tích
- arrangement (n): cách sắp xếp
- partition (n): phân hoạch
