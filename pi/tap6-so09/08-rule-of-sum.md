---
layout: pi_article
issue_slug: "tap6-so09"
section: "Maths & English"
title: "Rule of Sum"
pages: "20–21"
lang: vi
permalink: /pi/tap6-so09/rule-of-sum/
---

**NGÔ VĂN MINH**[^1]

[^1]: Trường THCS Archimedes, Hà Nội.

**Problem 1.** How many ways are there to go from $$A$$ to $$B$$ in the directions indicated by the pink arrows?

![Problem 1 grid](/public/pi/tap6-so09/figures/fig07-rule-of-sum-p1-grid.svg)

**Rule of Sum:** Suppose that we have to do two independent jobs $$A$$ and $$B$$, and that there are $$m$$ ways to do job $$A$$ and $$n$$ ways to do job $$B$$. We cannot do both jobs at the same time, therefore there are $$(m + n)$$ ways to do one of the two jobs (either job $$A$$ or job $$B$$).

*Solution:* In the picture below, the number at each node indicates how many ways we can go from $$A$$ to that node.

![Problem 1 solution](/public/pi/tap6-so09/figures/fig08-rule-of-sum-p1-sol.svg)

To go from $$A$$ to $$B$$, we must pass through one of the three points which lie directly in front of $$B$$ in the directions of the arrows. These are the points indicated by the numbers $$5, 3, 5$$. Thus, the number of ways to go from $$A$$ to $$B$$ is given by

$$\text{Rule of Sum: } 5 + 3 + 5 = 13.$$

**Problem 2.** How many ways are there to go from $$A$$ to $$B$$ in the directions indicated by the given blue arrows?

![Problem 2 cube](/public/pi/tap6-so09/figures/fig09-rule-of-sum-p2-cube.svg)

*Solution:* Using the same argument as in Problem 1, we have:

$$\text{Rule of Sum: } 2 + 2 + 2 = 6.$$

![Problem 2 solution](/public/pi/tap6-so09/figures/fig10-rule-of-sum-p2-sol.svg)

**Problem 3.** How many different moves can a knight on an $$8 \times 8$$ chessboard make?

*Problem analysis:* A knight can go from any of the $$64$$ squares on a chessboard.

- If the knight stands on a corner square, it has two possible moves.
- If the knight stands on a side square next to a corner square, it has three possible moves.
- If the knight stands on another side square, it has four possible moves, and so on.
- The maximum number of moves for a knight is eight when it stands on a square where it can move in all possible directions.

The table below shows the number of moves a knight can make from each square on the board:

| 2 | 3 | 4 | 4 | 4 | 4 | 3 | 2 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 3 | 4 | 6 | 6 | 6 | 6 | 4 | 3 |
| 4 | 6 | 8 | 8 | 8 | 8 | 6 | 4 |
| 4 | 6 | 8 | 8 | 8 | 8 | 6 | 4 |
| 4 | 6 | 8 | 8 | 8 | 8 | 6 | 4 |
| 4 | 6 | 8 | 8 | 8 | 8 | 6 | 4 |
| 3 | 4 | 6 | 6 | 6 | 6 | 4 | 3 |
| 2 | 3 | 4 | 4 | 4 | 4 | 3 | 2 |

Thus, the total number of moves that the knight can make on an $$8 \times 8$$ chessboard is:

$$\text{Rule of Sum: } 2 \times 4 + 3 \times 8 + 4 \times 20 + 6 \times 16 + 8 \times 16 = 336.$$

**Exercise 1.** How many ways are there to go from $$A$$ to $$B$$ in the directions indicated by the pink arrows?

![Exercise 1 triangle grid](/public/pi/tap6-so09/figures/fig11-rule-of-sum-ex1-triangle.svg)

**Exercise 2.** A bug walks along the lines on the grid in the directions indicated by the blue arrows. In how many ways can it get from $$A$$ to $$B$$?

![Exercise 2 2x2x2 cube](/public/pi/tap6-so09/figures/fig12-rule-of-sum-ex2-cube2x2x2.svg)

**Exercise 3.** How many different moves can a bishop on an $$8 \times 8$$ chessboard make?

### New words

- arrow: mũi tên
- move: nước đi
- node: điểm nút (lưới)
- knight: quân mã
- bishop: quân tượng
- bug: con bọ
