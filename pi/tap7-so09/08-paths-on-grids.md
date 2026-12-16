---
layout: pi_article
issue_slug: "tap7-so09"
volume: 7
issue: "9"
year: 2023
slug: "paths-on-grids"
section: "Toán của Bi"
title: "Paths on grids"
author: "Nghia Doan"
pages: "31–33"
lang: vi
permalink: /pi/tap7-so09/paths-on-grids/
---

*Nghia Doan*[^1]

[^1]: Ottawa, Canada.

In this article, some problems of paths on boards are discussed. They highlight the relations of cells in same column or row.

### Example (Who is the taller one?)

One hundred students are positioned in a $$10 \times 10$$ grid, each of the rows and columns contains exactly $$10$$ students. From each of the $$10$$ columns the *shortest* student is selected, and the *tallest* of these $$10$$ students is tagged as $$T$$. Next the *tallest* student from each row is selected, and from these $$10$$ students the *shortest* is tagged as $$S$$. Which of the two tagged students is taller if they are two different people?

**Solution.** Suppose first that $$S$$ and $$T$$ are in the same column. Because $$T$$ is among the shortests selected from each column, $$T$$ is shortest in his/her own column. Therefore $$T$$ is shorter than $$S$$, who is in the same column as $$T$$ by assumption. Similarly, if $$S$$ and $$T$$ are in the same row, then $$S$$ is the tallest in his/her own row and hence is taller than $$T$$.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig15-grid-sit.svg" alt="Lưới 5x5 với vị trí S, T, I" />
</figure>

Now suppose that $$S$$ and $$T$$ are in different rows and columns. Let $$I$$ denote the person who is in the same row as $$S$$ and also in the same column as $$T$$. By definition, $$T$$ is shorter than $$I$$ and $$S$$ is taller than $$I$$. Therefore $$T$$ is shorter than $$S$$.

In both cases, we see that $$S$$ is taller than $$T$$.

### Example (How many ways to form the name?)

Thanh filled a triangle of squares with the letters of her name, as shown below. She counted all the $$5$$-letter paths that form her name T–H–A–N–H, each starts from the T letter in the middle of the bottom row, then goes left, right, or up. An example is also shown in the diagram. What number did she get?

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig16-grid-thanh-full.svg" alt="Tam giác chữ T-H-A-N-H và một đường đi minh họa" />
</figure>

**Solution.** Consider the "half" triangle shown in the diagram below. It is easy to see that in each path, there are two choices at each steps. One example is shown in the figure, when two A's can be chosen after a choice of H.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig17-grid-thanh-half.svg" alt="Nửa tam giác chữ T-H-A-N-H" />
</figure>

Therefore there are $$2^4 = 16$$ paths for a half triangle. In total there are $$2 \cdot 16 - 1 = 31$$ choices, because the vertical path formed by all the squares in the T column is shared by both half triangles.

Thus, the number that Thanh got is $$31$$.

### Example (What would be the largest number?)

In each square of an $$n \times n$$ chess board ($$n \ge 4$$), Antoine writes a number according to the following rules:

1. The number in each square is one of $$1, 2, \dots, n^2$$.
2. The two numbers in two neighbouring squares differ less than $$3$$.
3. The number $$3$$ is written in one of the squares.

What is the biggest number can Antoine write on the board?

**Solution.** Let $$m$$ be the biggest number that can be written on the board.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig18-grid-3im.svg" alt="Lưới 5x5 với hàng chứa 3, cột chứa m và giao điểm i" />
</figure>

In the figure above, there are at most $$(n - 1)$$ squares on the row of $$3$$, not including the square containing $$3$$, from the number $$3$$ to the intersection $$i$$ with the column of $$m$$. Similarly there are at most $$(n - 1)$$ squares on the column of $$m$$, not including the square containing $$m$$, from the intersection $$i$$ with the row of $$3$$ to the number $$m$$. Thus the difference between $$m$$ and $$3$$ cannot be more than

$$2 \cdot (n - 1) + 2 \cdot (n - 1) = 4(n - 1).$$

Therefore, the biggest possible value of $$m$$ is

$$3 + 4(n - 1) = 4n - 1.$$

### Example (Colouring the paths)

In the $$4 \times 4$$ grid below, each cell at row $$i$$ and column $$j$$ contains the value equal to $$i \times j$$. A *path* in the grid is a sequence of squares, such that consecutive squares share an edge and no square occurs twice in the sequence. Furthermore, the *score* of a path is the sum of the values of all squares in the path.

Determine the highest possible score of a path that begins at the bottom left corner of the grid (where the number $$1$$ stands) and ends at the top right corner (where the number $$16$$ stands).

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig19-grid-4x4-vals.svg" alt="Lưới 4x4 với giá trị i nhân j" />
</figure>

**Solution.** Let us colour the squares of the grid with a chessboard pattern of black and white, starting with black in the bottom left-hand corner, as shown below on the diagram. A path in the grid will alternate between black and white squares, beginning and ending on black. Therefore, no path contains all the $$8$$ white squares.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig20-grid-4x4-colour.svg" alt="Tô màu xen kẽ bàn cờ 4x4" />
  <figcaption>Figure 1. Alternate colouring.</figcaption>
</figure>

The path from $$1$$ to $$16$$ with the highest possible score should contain all the squares except for the square containing $$2$$ in the bottom row, as shown in the Figure 2.

<figure class="pi-figure">
  <img src="/public/pi/tap7-so09/figures/fig21-grid-4x4-path.svg" alt="Đường đi đạt tổng giá trị lớn nhất trên lưới 4x4" />
  <figcaption>Figure 2. Path with maximal value.</figcaption>
</figure>

The sum of the values of all the squares in this grid is

$$(1 + 2 + 3 + 4) + (2 + 4 + 6 + 8) + (3 + 6 + 9 + 12) + (4 + 8 + 12 + 16) = (1 + 2 + 3 + 4)(1 + 2 + 3 + 4) = 10^2 = 100.$$

Thus, the highest possible score is $$100 - 2 = 98$$.

### Vocabulary

- **path (n):** đường đi
- **grid (n):** lưới
- **board (n):** bàn cờ
- **neighbouring squares (n):** các ô vuông kề nhau
- **score (n):** số điểm
