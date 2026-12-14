---
layout: pi_article
issue_slug: "tap6-so03"
volume: 6
issue: "3"
year: 2022
slug: "basic-mathematical-operations"
section: "Toán của Bi"
title: "Basic Mathematical Operations"
author: "Ngô Văn Minh"
pages: "21–23"
lang: vi
permalink: /pi/tap6-so03/basic-mathematical-operations/
---

*Ngô Văn Minh* (Archimedes Academy)

In the last article of this series, you have learned what is counting and how to use it. In this article, we will dive into some other basic mathematical concepts: elementary arithmetic operations. At the end, you will learn how to use these operations as easy as you have learned about counting.

There are four elementary arithmetic operations: addition (written by using the plus sign $$+$$), subtraction ($$-$$), multiplication ($$\times$$ or $$\cdot$$), and division ($$:$$ or $$/$$).

- **Addition:** Addition is an arithmetic operation that combines objects from two different collections. Addition is denoted by the plus sign $$+$$.
  *For example, addition is a combination of three apples and two apples, making a total of five apples. This observation is equivalent to the mathematical expression $$3 + 2 = 5$$.*
- **Subtraction:** Subtraction is an arithmetic operation that represents the operation of removing objects from a collection. Subtraction is signified by the minus sign $$-$$.
  *For example, subtraction is to take two apples away from a pile of five apples, resulting in a remaining pile with three apples. The difference of $$5$$ and $$2$$ is $$3$$; that is $$5 - 2 = 3$$.*
- **Multiplication:** The multiplication of two numbers is equivalent to adding as many copies of one of them, the multiplicand, as the quantity of the other one, the multiplier. Both numbers can be referred to as factors.

$$a \times b = \underbrace{b + b + \dots + b}_{a \text{ times}}.$$

  *For example, $$4$$ multiplied by $$3$$ is written as $$3 \times 4 = 4 + 4 + 4 = 12$$.*
- **Division:** Division is a process of calculating the number of times one number is contained within another. This number of times need not be an integer.
  *For example, if $$20$$ apples are divided evenly between $$4$$ people, everyone receives $$5$$ apples.*

Some important properties of the operations:
- Addition and multiplication are **commutative**, meaning that order does not matter:

$$a + b = b + a \quad \text{and} \quad a \times b = b \times a.$$

- Addition and multiplication are also **associative**, meaning that when one uses the operation for more than two numbers, the order in which the operation is performed does not matter:

$$(a + b) + c = a + (b + c) \quad \text{and} \quad (a \times b) \times c = a \times (b \times c).$$

- Multiplication is **distributive** over addition:

$$a \times (b + c) = a \times b + a \times c.$$

---

**Problem 1.** Using only the digit $$8$$ and the addition operation, is it possible to obtain a result of $$1000$$?

*Remark.* There are two approaches to this problem.
In the first approach, one might observe that $$1000$$ is a multiple of $$8$$, thus it is a sum of a number of $$8$$.
The second approach looks at a block of $$8$$ as a number consisting of multiple digits of $$8$$ and perhaps, finding a way to sum these blocks up to be $$1000$$.

**Solution 1.**

$$\underbrace{8 + 8 + 8 + \dots + 8}_{125\text{ digits of }8} = 1000.$$

**Solution 2.**

$$888 + 88 + 8 + 8 + 8 = 1000.$$

---

**Problem 2.** The Figure 1 below is made of a number of blocks. Some are hidden from sight. How many blocks are there?

![Figure 1.](/public/pi/tap6-so03/figures/07-fig1-blocks.svg)
*Figure 1.*

**Solution.** There are $$4$$ vertical layers in the figure. The $$4^{\text{th}}$$ layer (the top one) has $$1$$ block, the $$3^{\text{rd}}$$ layer has $$1 + 2$$ blocks, the $$2^{\text{nd}}$$ layer has $$1 + 2 + 3$$ blocks, and the $$1^{\text{st}}$$ layer has $$1 + 2 + 3 + 4$$ blocks.

Thus, in total there are:

$$1 + (1 + 2) + (1 + 2 + 3) + (1 + 2 + 3 + 4) = 1 + 3 + 6 + 10 = 20\text{ blocks}.$$

---

**Problem 3.** Trang goes to elementary school. In January $$2021$$, her age is equal to the sum of digits of her birth year. What year was she born?

**Solution.** Let the year when Trang was born be $$\overline{20ab}$$. Since Trang's age is equal to the sum of the digits of her birth year:

$$2021 - \overline{20ab} = 2 + 0 + a + b \Rightarrow 21 - 10a - b = 2 + a + b \Rightarrow 11a + 2b = 19 \Rightarrow a = 1 \text{ and } b = 4.$$

Thus, Trang was born in $$2014$$.

---

**Problem 4.** Given the sequence:

$$C + 7, \quad F + 4, \quad P - 6, \quad S - 9, \quad \underline{\hspace{1.2cm}}$$

Choose the appropriate option to fill in the blank.
- (A) $$B + 6$$
- (B) $$I + 1$$
- (C) $$K - 2$$
- (D) $$R - 7$$

**Solution.** The sequence contains a number of sums and differences of numbers and letters. Let consider the relation of a letter to its position in the alphabet. Note that $$C$$'s position corresponds to the third, or $$3$$. $$F$$'s to $$6$$, $$P$$'s to $$16$$, and $$S$$'s to $$19$$, see Figure 2.

$$\begin{array}{cccccc}
A_1 & B_2 & C_3 & D_4 & E_5 & F_6 \\
G_7 & H_8 & I_9 & J_{10} & K_{11} & L_{12} \\
M_{13} & N_{14} & P_{15} & Q_{16} & R_{17} & S_{18} \\
T_{19} & U_{20} & V_{21} & W_{22} & X_{23} & Y_{24} \\
Z_{25} & & & & &
\end{array}$$

*Figure 2: Letters' positions in the alphabet.*

Thus, the expressions $$C + 7$$, $$F + 4$$, $$P - 6$$, and $$S - 9$$ all correspond to the value of $$10$$. Now, the expressions $$B + 6$$, $$K - 2$$, $$R - 7$$ all correspond to the value of $$9$$, except $$I + 1$$, which corresponds to the value of $$10$$.

Therefore, the proper value for the answer is $$(B)$$ for $$I + 1$$.

---

**Problem 5.** Find the value of the operation $$2022 : 1011 \times (1 + 1)$$.

**Solution.**

$$2022 : 1011 \times (1 + 1) = 2022 : 1011 \times 2 = 2 \times 2 = 4.$$

---

**Problem 6.** The Figure 3 shows $$3$$ triangles made from $$6$$ matchsticks. Can you move exactly $$2$$ matchsticks so that there will be no triangle?

![Figure 3.](/public/pi/tap6-so03/figures/07-fig3-matchsticks-3-triangles.svg)
*Figure 3.*

**Solution.** We observe that, geometrically, it is not possible to move $$2$$ matchsticks to remove all $$3$$ triangles. On the other hand the difference of two equal numbers is always $$0$$. Thus, $$2$$ matchsticks are removed to form an equation of $$\Delta - \Delta = 0$$.

![Figure 4: Two matchsticks moved.](/public/pi/tap6-so03/figures/07-fig4-matchsticks-equation.svg)
*Figure 4: Two matchsticks moved.*

---

**Exercise 1.** Fill in the appropriate number into the $$?$$ circle of the Figure 5 below.

![Figure 5.](/public/pi/tap6-so03/figures/07-fig5-triangle-puzzle.svg)
*Figure 5.*

**Exercise 2.** Tom wrote down two positive integers, whose digits are some of the following: $$1, 2, 3, 4, 5$$, and $$6$$. Each of the digits appeared in only one of the two numbers, and only once in that number. When Tom added up these numbers, he got $$750$$. What is the smallest positive integer that Tom could write?

**Exercise 3.** A nine-digit number is created by using the digits $$1, 2, 3, 4, 5, 6, 7, 8$$, and $$9$$, each once. Every digit of the number, from the second one from the left, is either greater by $$5$$ or smaller by $$4$$ than the preceding one. How many such numbers can be created?

---

### New words
- **Operation:** Phép tính
- **Layer:** Tầng/lớp
- **Addition:** Phép cộng
- **Correspond to:** Tương ứng với
- **Subtraction:** Phép trừ
- **Matchstick:** Que diêm
- **Multiplication:** Phép nhân
- **Triangle:** Tam giác
- **Division:** Phép chia
- **Geometry:** Hình học
- **Arithmetic:** Số học
- **Positive:** Dương
- **Properties:** Các tính chất
- **Integer:** Số nguyên
- **Commutative:** Giao hoán
- **Digit:** Chữ số
- **Associative:** Kết hợp
- **Occur:** Xuất hiện
- **Analyze/Analysis:** Phân tích
- **Preceeding:** Trước đó
