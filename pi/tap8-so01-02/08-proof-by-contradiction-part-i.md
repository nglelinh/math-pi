---
layout: pi_article
issue_slug: "tap8-so01-02"
volume: 8
issue: "1-2"
year: 2024
slug: "proof-by-contradiction-part-i"
section: "Toán của Bi"
title: "Proof by contradiction (Part I)"
author: "Nghia Doan"
pages: "29–31"
lang: vi
permalink: /pi/tap8-so01-02/proof-by-contradiction-part-i/
---

*Nghia Doan*[^1]

[^1]: Ottawa, Canada.

Sometimes, when approaching a problem, we start by assuming that some fact or statement is true. Next, we demonstrate that the consequences of this assumption lead to an inconsistency. Therefore, we can conclude that our original assumption is incorrect. This approach of thinking about a problem is called **proof by contradiction**.

### Example 1

Together, $$5$$ soccer players scored $$14$$ goals, with every player scoring at least $$1$$. Prove that at least $$2$$ of them scored the same number of goals.

**Remark.** Let's say if a student comes up with a solution like this: *"If the first player scored 1 goal, the second player scored 2, and so on, then the total number of goals would be 15, which is more than 14. Problem solved."*

What's wrong with this? The main issue with this argument is that it deals with *only one specific scenario*: $$1$$ goal by the first player, $$2$$ by the second, and so on. What if no one scored exactly $$1$$ goal, or the third player scored $$7$$? We cannot use one case to prove the entire problem.

**Solution.** *Proof by contradiction* provides a simple framework for a proof. Let's start by assuming that no two players scored the same number of goals. If we order the players by their scores, then the first player scored *at least* $$1$$, the second one *at least* $$2$$, the third one *at least* $$3$$, the fourth one *at least* $$4$$, and the fifth one *at least* $$5$$. (Note that we never claim that a player achieved some specific score: we always use the word *at least*.) The players altogether scored at least

$$1 + 2 + 3 + 4 + 5 = 15.$$

However, the total score is $$14$$. This contradiction proves that *there must have been at least two players with the same score*.

### Example 2

The parliament of a certain country is formed by representatives from $$8$$ provinces. Fifty of these parliamentarians decide to form a committee. Prove that this committee will include $$8$$ people from the same province or people from all $$8$$ provinces.

**Solution.** *To the contrary, assume that we were able to find a group of $$50$$ parliamentarians such that no more than $$7$$ people are from the same province and at least $$1$$ province is not represented.* Then, since $$1$$ province is not there, at most $$7$$ provinces are included. At the same time, each province is represented by at most $$7$$ parliamentarians. So, there should be no more than $$7 \times 7 = 49$$ representatives altogether. This conclusion contradicts the fact that the group has $$50$$ people. Therefore, such a committee cannot be formed.

### Example 3

Can you find five odd numbers whose sum is $$100$$?

**Solution.** *Let's assume that we can.* We know that the sum of any two odd numbers is an even number, so the sum of any three odd numbers is an odd number, thus the sum of any four odd numbers is an even number, and finally the sum of any five odd numbers is an odd number. This contradicts the fact that $$100$$ is an even number.

### Example 4

Each node of a square grid is coloured either green or white. Prove that it is possible to find $$3$$ nodes of the same colour that are located at the vertices of a right triangle.

**Solution.** *Let's assume the opposite*, so no right triangle can have all three vertices with the same colour. Let $$\triangle ABC$$ be a right triangle such that $$A$$ and $$B$$ have the same colour, while $$C$$ has the other. Since we can always rotate the grid, let $$\triangle ABC$$ be coloured as shown in the diagram below.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so01-02/figures/fig17-contradiction-grid.svg" alt="Lưới ô vuông với tam giác vuông ABC và các điểm D, E, F" />
</figure>

Now, consider points $$D, E$$, and $$F$$ temporarily shown as red nodes. None of them can be the same colour as $$A$$ (and $$B$$). Thus all three of them have the same colour and they form a right triangle with three vertices of the same colour. This contradicts the assumption; thus it is possible to find $$3$$ nodes of the same colour that are located at the vertices of a right triangle.

### Example 5

A closed path is made up of $$11$$ line segments. Can one line, not containing a vertex of the path, intersect each of its segments?

**Solution.** No, it cannot. *Suppose we did have such a line.* If we trace the path, each time we intersect the given line we pass from the half-plane on one side of the line to the half-plane on the other side (any line divides a plane into two half-planes). Since the path is closed, we begin and end on the same side of the line. The sides of the line alternate, so the closed path would have evenly many vertices (and segments). This contradicts the fact that the closed path has $$11$$ segments.

### Vocabulary

- **Argument (n):** lập luận
- **Assume (v):** giả sử
- **Committee (n):** ủy ban
- **Contrary (n):** điều trái ngược (*to the contrary*: giả sử ngược lại)
- **Demonstrate (v):** chứng minh, chỉ ra
- **Diagram (n):** sơ đồ, hình vẽ
- **Even (adj):** chẵn (*even number*: số chẵn)
- **Fact (n):** sự kiện
- **Framework (n):** cái khung, sườn bài
- **Grid (n):** lưới (*square grid*: lưới ô vuông)
- **Inconsistency (n):** điều phi lý, vô lý
- **Issue (n):** vấn đề
- **Line (n):** đường thẳng
- **Node (n):** nút, nút giao
- **Odd (adj):** lẻ (*odd number*: số lẻ)
- **Order (v):** sắp xếp, sắp thứ tự
- **Parliament (n):** nghị viện
- **Path (n):** đường đi
- **Plane (n):** mặt phẳng (*half-plane*: nửa mặt phẳng)
- **Proof by contradiction:** chứng minh bằng phản chứng
- **Representative (n):** đại biểu
- **Rotate (v):** quay, xoay
- **Scenario (n):** kịch bản, tình huống
- **Score (v):** ghi bàn
- **Segment (n):** đoạn thẳng
- **Soccer (n):** bóng đá
- **Statement (n):** phát biểu, khẳng định
- **Sum (n):** tổng
- **Triangle (n):** tam giác
- **Vertex (n):** đỉnh (số nhiều: *vertices*)
