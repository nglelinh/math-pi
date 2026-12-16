---
layout: pi_article
issue_slug: "tap7-so07-08"
volume: 7
issue: "7-8"
year: 2023
slug: "06-principles-in-games"
section: "Toán của Bi"
title: "Principles in games"
author: "Nghĩa Đoàn"
pages: "15–17"
lang: vi
permalink: /pi/tap7-so07-08/06-principles-in-games/
---

*Bài viết bằng tiếng Anh trong chuyên mục Toán của Bi giới thiệu các nguyên lý toán học nền tảng thường xuất hiện trong các trò chơi tư duy và toán tổ hợp: Nguyên lý Dirichlet (Pigeonhole Principle), Nguyên lý Bất biến (Invariant Principle), Nguyên lý Sắp thứ tự tốt (Well-Ordering Principle) và Chiến lược vị trí thắng–thua (Winning & Losing Positions).*

---

## 1. The Pigeonhole Principle

**Problem 1.** Each cell of a $$3 \times 3$$ board is filled with one of the numbers $$-1, 0, 1$$. Show that among the $$8$$ sums of the $$3$$ rows, $$3$$ columns, and $$2$$ main diagonals, at least two sums must be equal.

*Solution.* Each line (row, column, or diagonal) consists of $$3$$ numbers from $$\{-1, 0, 1\}$$, so its sum must be an integer between $$-3$$ and $$3$$. There are only $$7$$ possible values for a sum:

$$\{-3, -2, -1, 0, 1, 2, 3\}.$$

Since there are $$8$$ sums (pigeons) and only $$7$$ possible values (pigeonholes), by the Pigeonhole Principle at least two of the $$8$$ sums are equal. $$\blacksquare$$

## 2. The Invariant Principle

**Problem 2.** On a board filled with $$+$$ and $$-$$ signs, in each move we are allowed to flip all signs in an entire row or an entire column (or a specified sub-block). Can we transform a given initial configuration into a target configuration?

*Key idea.* Identify a quantity that never changes under a legal move — for instance, the **parity** (even/odd) of the number of $$-$$ signs in a certain subset of cells, or the **product** of all entries when $$+$$ is replaced by $$+1$$ and $$-$$ is replaced by $$-1$$. If the invariant differs between the starting state and the target state, the transformation is impossible.

## 3. The Well-Ordering Principle

**Problem 3 (Power outage and 10 students' shoes).** Ten students leave their shoes in a dark hallway before a power outage. Afterward, each student puts on one left shoe and one right shoe. Using the Well-Ordering Principle (every non-empty set of positive integers has a smallest element) or extremal argument on shoe sizes, we analyze whether everyone can end up with wearable shoes or find the minimum number of swaps needed to restore every pair.

## 4. Invariant with a Twist

**Problem 4 (31 tails-up nickels on two tables).** There are $$31$$ nickels lying tails-up across two tables. At each step, a player selects a prescribed number of coins and flips them (or moves coins between tables while flipping). By tracking the parity of the number of heads/tails on each table (or modulo $$2$$ / modulo $$3$$ invariants), we determine which final states can be reached.

## 5. Winning and Losing Positions

**Problem 5 (Marble removal game).** Two players, **Cherry** (first player) and her opponent, take turns removing **$$2$$, $$4$$, or $$5$$ marbles** from a single pile. A player who cannot make a legal move loses. For which starting pile sizes $$n \in \{8, 9, \dots, 21\}$$ does Cherry have a winning strategy?

*Solution.* Label each position $$n$$ as **W** (Winning — the player to move can force a win) or **L** (Losing — every legal move leads to a **W** position for the opponent):

- $$0, 1$$: **L** (no legal move).
- $$2$$: **W** (remove $$2 \to 0$$).
- $$3$$: **W** (remove $$2 \to 1$$).
- $$4$$: **W** (remove $$4 \to 0$$).
- $$5$$: **W** (remove $$5 \to 0$$).
- $$6$$: **W** (remove $$5 \to 1$$).
- $$7$$: **L** (moves go to $$5, 3, 2$$ — all **W**).
- $$8$$: **L** (moves go to $$6, 4, 3$$ — all **W**).

Notice the pattern! Let us check the sequence from $$n = 0$$ to $$n = 21$$:

| $$n$$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Status | L | L | W | W | W | W | W | L | L | W | W | W | W | W | L | L | W | W | W | W | W | L |

The status is **periodic with period $$7$$**: a position $$n$$ is **L** if and only if $$n \equiv 0 \text{ or } 1 \pmod{7}$$, and **W** otherwise!

Therefore, among $$n \in \{8, 9, \dots, 21\}$$:
- The **second player** has a winning strategy for $$n \in \{8, 14, 15, 21\}$$ (these are the **L** positions).
- The **first player** has a winning strategy for all remaining values $$n \in \{9, 10, 11, 12, 13, 16, 17, 18, 19, 20\}$$.
