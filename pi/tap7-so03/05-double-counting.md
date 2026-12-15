---
layout: pi_article
issue_slug: "tap7-so03"
volume: 7
issue: "3"
year: 2023
slug: "double-counting"
section: "Toán của Bi"
title: "Double Counting"
author: "Nghĩa Đoàn"
pages: "21–22"
lang: vi
permalink: /pi/tap7-so03/double-counting/
---

*(Maths & English — Nghĩa Đoàn, Ottawa, Canada)*

In this article, we introduce some problems which can be solved by the method of double counting. In other words, we will count a quantity in two different ways.

![Double Counting diagrams: Parallelogram areas and King Anthony's lodge](/public/pi/tap7-so03/figures/hinh-02-double-counting.svg)

## Example 1 (Areas)

Let $$ABCD$$ be a parallelogram. Let $$E$$ and $$F$$ be two points on the line segments $$AB$$ and $$BC$$ respectively. The lines $$AF, CE, DE$$ and $$DF$$ divide the parallelogram into $$8$$ different regions, the areas of which are written in the figure. Find the sum of the areas $$a + b + c$$.

**Solution.** From the properties of the parallelogram $$ABCD$$, the following triangle pairs, with the same base and height, have the same area:

$$\begin{cases} [AFB] = [DFB] \\ [CEB] = [DEB] \end{cases} \implies [AFB] + [CEB] = [DFB] + [DEB] = [DEBF].$$

Therefore:

$$(a + 47 + b) + (c + 32 + b) = (323 + 47 + b + 32) \implies a + b + c = 323.$$

---

## Example 2 (How many knights are needed to protect King Anthony?)

King Anthony went hunting with his knights. At night, they stayed in one of the king's hunting lodges in the forest. In this house, there are nine rooms. The king slept in the central room. The knights stayed in the eight surrounding rooms such that in each direction north, south, east, west the total number of knights in the *three rooms* facing that direction should always be *nine*. For example, the diagram shows a possible case where each room has $$3$$ knights. The letter $$K$$ denotes the King staying in the central room.

What is the smallest possible number of knights? What is the largest?

**Solution.** Let $$a_1, a_2, a_3, a_4, b_1, b_2, b_3$$, and $$b_4$$ be the numbers of knights in each room as shown in the diagram. Let $$S = a_1 + a_2 + a_3 + a_4 + b_1 + b_2 + b_3 + b_4$$. We have:

$$36 = (a_1 + b_1 + a_2) + (a_2 + b_2 + a_3) + (a_3 + b_3 + a_4) + (a_4 + b_4 + a_1)$$

$$\implies \begin{cases} S = 36 - (a_1 + a_2 + a_3 + a_4) \\ S = \frac{1}{2}\bigl(36 + (b_1 + b_2 + b_3 + b_4)\bigr). \end{cases}$$

Thus, the smallest possible value of $$S$$ is $$18$$ (achieved when $$b_1 = b_2 = b_3 = b_4 = 0$$ and $$a_1 = a_2 = a_3 = a_4 = 4.5$$? Wait: knights must be integers, so $$a_1 = 5, a_2 = 4, a_3 = 5, a_4 = 4$$ gives $$S = 18$$ — and indeed $$5+0+4=9, 4+0+5=9$$!). The largest value of $$S$$ is $$36$$ (achieved when $$a_1 = a_2 = a_3 = a_4 = 0$$ and $$b_1 = b_2 = b_3 = b_4 = 9$$).

---

## Example 3 (What are the family names of the sisters?)

Four pairs of brother–sister share $$32$$ cookies. Among the sisters, Lan got one, Mai got two, Na got three, and Quynh got four cookies. Danny Tran took as many as his sister, Elvin Nguyen twice as many as his sister, Franklin Pham three times as many as his sister, and Williams Quach four times as many as his sister. What are the family names of the girls?

**Solution.** Let $$x, 2y, 3z$$ and $$4w$$ be the numbers of cookies that Danny Tran, Elvin Nguyen, Franklin Pham and Williams Quach took. Their sisters took $$x, y, z$$ and $$w$$ cookies respectively. Therefore:

$$x + 2y + 3z + 4w + x + y + z + w = 32 \implies 2x + 3y + 4z + 5w = 32.$$

Note that $$x, y, z, w$$ form a permutation of $$1, 2, 3, 4$$, so $$x + y + z + w = 10$$. Therefore:

$$-x + z + 2w = 32 - 3(x + y + z + w) = 2 \implies x + 2 = z + 2w.$$

Since $$2w$$ is even, $$x$$ and $$z$$ have the same parity:
- **Case 1:** $$x = 1, z = 3 \implies 1 + 2 = 3 + 2w \implies w = 0$$, impossible.
- **Case 2:** $$x = 2, z = 4 \implies 2 + 2 = 4 + 2w \implies w = 0$$, impossible.
- **Case 3:** $$x = 3, z = 1 \implies 3 + 2 = 1 + 2w \implies w = 2 \implies y = 4$$.
- **Case 4:** $$x = 4, z = 2 \implies 4 + 2 = 2 + 2w \implies w = 2 = z$$, impossible.

Now, Lan got one, Mai got two, Na got three, and Quynh got four cookies:
- $$x = 3$$, so the girl who took three cookies, Na, is the sister of Danny Tran, hence she is **Na Tran**.
- $$y = 4$$, so the girl who took four cookies, Quynh, is the sister of Elvin Nguyen, hence she is **Quynh Nguyen**.
- $$z = 1$$, so the girl who took one cookie, Lan, is the sister of Franklin Pham, hence she is **Lan Pham**.
- $$w = 2$$, so the girl who took two cookies, Mai, is the sister of Williams Quach, hence she is **Mai Quach**.

Thus the girls' names are **Na Tran, Quynh Nguyen, Lan Pham, Mai Quach**.

---

## Vocabulary

| Từ tiếng Anh | Nghĩa tiếng Việt |
| :--- | :--- |
| **Area** (n) | diện tích |
| **Base** (n) | đáy |
| **Case** (n) | trường hợp |
| **Cookie** (n) | bánh quy |
| **Counting** (n) | đếm (*double counting*: đếm bằng hai cách) |
| **Direction** (n) | hướng |
| **Diagram** (n) | sơ đồ |
| **East** (n) | hướng Đông |
| **Figure** (n) | hình |
| **Height** (n) | chiều cao |
| **Hunt** (v) | săn bắn |
| **Knight** (n) | hiệp sỹ |
| **Line** (n) | đường thẳng |
| **Lodge** (n) | nhà nghỉ (*hunting lodge*: nhà nghỉ ở nơi săn bắn) |
| **Name** (n) | tên (*family name*: họ) |
| **North** (n) | hướng Bắc |
| **Parallelogram** (n) | hình bình hành |
| **Permutation** (n) | hoán vị |
| **Possible** (adj) | có thể |
| **Protect** (v) | bảo vệ |
| **Region** (n) | vùng, miền |
| **Respectively** (adv) | tương ứng |
| **Segment** (n) | đoạn thẳng |
| **South** (n) | hướng Nam |
| **Stay** (v) | ở |
| **West** (n) | hướng Tây |
