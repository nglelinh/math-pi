---
layout: pi_article
issue_slug: "tap6-so06"
volume: 6
issue: "6"
year: 2022
slug: "sequences"
section: "Toán của Bi"
title: "Sequences"
author: "Ngô Văn Minh"
pages: "28–30"
lang: vi
permalink: /pi/tap6-so06/sequences/
---

*Ngô Văn Minh*[^1]

[^1]: Archimedes Academy.

A sequence is an enumerated collection of objects (numbers, letters, functions, etc.) in which repetitions are allowed and the order of their appearances matters. For example,

$$(M, A, T, H, S)$$

is a sequence of letters with the letter ‘$$M$$’ first and ‘$$S$$’ last.

The members of a sequence are called its *terms* or *elements*. A sequence is said to be *finite* if it has a finite number of terms. In other words, the sequence ends. Not all sequence ends; a sequence which does not end is said to be *infinite*.

The position of an element in a sequence is called its *rank* or *index*. For example, we can represent a sequence with 5 terms as

$$a_1, a_2, a_3, a_4, a_5.$$

We often use the same letter with different subscripts to represent the terms. The expression $$\{a_n\}$$ is used to denote the sequence where the element in the $$n^{\text{th}}$$ position is $$a_n$$.

To present a sequence, finite or infinite, we often use a *pattern*. Many sequences have natural patterns, such as:

- The sequence of *natural numbers* $$0, 1, 2, 3, 4, \ldots$$: the pattern is that the terms are whole numbers starting from zero.
- The sequence of *odd natural numbers* $$1, 3, 5, 7, 9, \ldots$$: the pattern is that the terms are natural numbers which are odd.
- The sequence of *prime numbers* $$2, 3, 5, 7, 9, \ldots$$: the pattern is that the terms are whole numbers bigger than 1 which are only divisible by 1 and themselves.
- The sequence of *square numbers* $$1, 4, 9, 16, 25, 36, \ldots$$ The pattern for the $$i^{\text{th}}$$ element is

$$a_i = i^2.$$

The Fibonacci sequence $$1, 1, 2, 3, 5, 8, 13, 21, \ldots$$: the first and second terms are 1, and the pattern is that each term is equal to the sum of its two previous terms.

An *arithmetic progression* $$\{a_i\}$$: the pattern is $$a_i = a_{i-1} + d$$ for some fixed number $$d$$. The number $$d$$ is called the *common difference* of the sequence.

*For example*, $$2, 5, 8, 11, 14, \ldots$$ is an arithmetic progression with common difference 3.

A *geometric progression* $$\{a_i\}$$: the pattern is $$a_i = r \cdot a_{i-1}$$ for some fixed number $$r$$. The number $$r$$ is called the *common ratio* of the sequence.

We can also use other methods to present a sequence, for example, combining two given sequences into a new sequence.

*For example, we can form a new sequence by interlacing two given sequences: interlacing two sequences $$a_1, a_2, a_3, \ldots$$, and $$b_1, b_2, b_3, \ldots$$, we obtain the sequence $$a_1, b_1, a_2, b_2, a_3, b_3, \ldots$$*

In the problems below, you are asked to find the most natural pattern of a sequence to guess the missing terms in it.

> **Problem.** (What is the missing number?)
>
> $$\underline{\hspace{0.8cm}}, 1, 2, 6, 24, 120, 720.$$

*Solution.* We observe that

$$\begin{aligned}
1 &= 1!, \quad 2 = 1 \times 2 = 2!, \quad 6 = 1 \times 2 \times 3 = 3!, \\
24 &= 1 \times 2 \times 3 \times 4 = 4!, \\
120 &= 1 \times 2 \times 3 \times 4 \times 5 = 5!, \\
720 &= 1 \times 2 \times 3 \times 4 \times 5 \times 6 = 6!.
\end{aligned}$$

Therefore the missing term is $$0! = 1$$. The answer is 1.

> **Problem.** (What is the missing letter?)
>
> $$\underline{\hspace{0.8cm}}, \text{O}, \text{T}, \text{T}, \text{F}, \text{F}, \text{S}, \text{S}, \text{E}, \text{N}, \text{T}.$$

*Solution.* We observe that from the second term, each letter is the first letter of the words representing the first ten positive integers:

<u>O</u>ne, <u>T</u>wo, <u>T</u>hree, <u>F</u>our, <u>F</u>ive, <u>S</u>ix, <u>S</u>even, <u>E</u>ight, <u>N</u>ine, <u>T</u>en.

Therefore the missing term is Z, the first letter of Zero. The answer is Z.

> **Problem.** (Find the next term of the sequence)
>
> $$13, 57, 91, 11, 31, 51, \underline{\hspace{0.8cm}}.$$

*Solution.* By placing the terms one after another, we obtain

$$\underline{1}\,\underline{3}\,\underline{5}\,\underline{7}\,\underline{9}\,\underline{11}\,\underline{13}\,\underline{15}\,1\ldots$$

This is the sequence of odd numbers. The missing term is therefore 71. The answer is 71.

> **Problem.** (What is the missing letter?)
>
> $$\text{B}, \text{C}, \text{E}, \text{G}, \text{K}, \text{M}, \underline{\hspace{0.8cm}}.$$

*Solution.* The letters in the alphabet form a sequence with their positions in the sequence shown by the following table

| A | B | C | $$\ldots$$ | Z |
|---|---|---|---|---|
| 1 | 2 | 3 | $$\ldots$$ | 26 |

Now, let us look at the letters in the given sequence together with their positions in the alphabet:

| B | C | E | G | K | M |
|---|---|---|---|---|---|
| 2 | 3 | 5 | 7 | 11 | 13 |

We see that the sequence of their positions in the alphabet is the sequence of prime numbers. Thus, the missing letter is the letter at the position 17 in the alphabet, which is Q. The answer is Q.

> **Problem.** (Find the next term of the sequence)
>
> $$311, 220, 233, 112, 202, 331, \underline{\hspace{0.8cm}}.$$

*Solution.* By placing the terms one after another, we obtain

$$\underline{31122023}\,\underline{31122023}\,31\ldots$$

The pattern $$31122023$$ (December, 31, 2023) seems to repeat. From this observation, we deduce that the missing term is 122. The answer is 122.

> **Problem.** (Find the next term of the sequence)
>
> $$1, 1, 1, 3, 2, 5, 3, 7, 5, 9, 8, 11, 13, 13, \underline{\hspace{0.8cm}}.$$

*Solution.* We observe that the given sequence can be obtained by interlacing the following two sequences:

$$\begin{aligned}
&1, 1, 2, 3, 5, 8, 13, \ldots, \\
&1, 3, 5, 7, 9, 11, 13, \ldots
\end{aligned}$$

The first sequence is the Fibonacci sequence and the second one is the sequence of odd numbers. Thus, by this observation, the missing term is the term after 13 in the Fibonacci sequence, which is $$8 + 13 = 21$$. The answer is 21.

> **Problem.** (Find the missing term of the sequence)
>
> $$365824, 85636, \underline{\hspace{0.8cm}}, 5617, 658, 613, 64.$$

*Solution.* In the first term in the sequence, we separate its last two digits to split the term into two parts:

$$3658 \mid 24$$

By reversing the digits of the first part and adding the digits of the second part, we obtain

$$8563 \mid 6 \Longrightarrow 85636$$

This is the second term.

Applying the above procedure to the other terms, we have:

$$\begin{aligned}
5617 &\to 56 \mid 17 \to 65 \mid 8 \Longrightarrow 658 \\
658 &\to 6 \mid 58 \to 6 \mid 13 \Longrightarrow 613 \\
613 &\to 6 \mid 13 \to 6 \mid 4 \Longrightarrow 64
\end{aligned}$$

So the discovered rule seems to hold. Now, by applying this to the second term

$$85636 \to 856 \mid 36 \to 658 \mid 9 \Longrightarrow 6589$$

Thus, the missing term is 6589. The answer is 6589.

> **Problem.** (Find the next term of the sequence)
>
> $$5, 6, 6, 7, 8, 10, 13, 18, \underline{\hspace{0.8cm}}.$$

*Solution 1.* Observe that, from the second term, by subtracting each term from the previous one, we obtain

$$1, 0, 1, 1, 2, 3, 5, \ldots$$

This is a Fibonacci sequence. The next term in this sequence is 8. Thus missing term in the original sequence is $$18 + 8 = 26$$. The answer is 26.

*Solution 2.* Observe that, subtracting 5 from each term gives

$$0, 1, 1, 2, 3, 5, 8, 13, \ldots$$

This is a Fibonacci sequence. The next term in this sequence is $$8 + 13 = 21$$. Thus missing term in the original sequence is $$21 + 5 = 26$$. The answer is 26.

Now, can you try to complete some sequences?

> **Exercise.** (Find the missing term in each of the following sequences:)
>
> - $$1, 2, 4, 7, 12, \underline{\hspace{0.8cm}}$$
> - $$0, 2, 6, 12, 22, 38, \underline{\hspace{0.8cm}}$$
> - $$0, 1, 10, 11, 100, 101, 110, 111, \underline{\hspace{0.8cm}}$$
> - $$6, 12, 15, 21, 24, 30, 33, 39, \underline{\hspace{0.8cm}}$$
> - $$1, 11, 21, 1211, 111221, 312211, \underline{\hspace{0.8cm}}$$

---

### New Words

- **Sequence:** (dt) dãy
- **Enumerate:** (đt) đánh số
- **Enumerated collection:** tập hợp được đánh số
- **Repetition:** (dt) lặp lại
- **The order does matter:** thứ tự là quan trọng
- **The order does not matter:** thứ tự là không quan trọng
- **Term/element/member:** (dt) số hạng/phần tử
- **$$n^{\text{th}}$$ element:** phần tử thứ $$n$$
- **The previous term:** số hạng liền trước
- **The next term:** số hạng liền sau
- **Two consecutive terms:** hai số hạng liền nhau
- **Missing term:** phần tử còn thiếu
- **Finite:** (tt) hữu hạn
- **Infinite:** (tt) vô hạn
- **Subscript:** (dt) chỉ số dưới
- **Superscript:** (dt) chỉ số trên
- **The pattern of the sequence:** quy luật của dãy số
- **Natural number:** số tự nhiên
- **Odd number:** số lẻ
- **Even number:** số chẵn
- **Prime number:** số nguyên tố
- **Square number:** số chính phương
- **Cubic number:** số lập phương
- **Fibonacci sequence:** dãy Fibonacci
- **Arithmetic progression:** (dt) dãy số cộng (còn gọi là cấp số cộng)
- **Geometric sequence:** dãy số nhân (còn gọi là cấp số nhân)
- **Sequence of words:** dãy các từ
- **By placing the terms one after another:** bằng cách đặt các số hạng lần lượt
- **By subtracting each term from the previous one:** bằng cách trừ mỗi số hạng cho số hạng liền trước
- **By subtracting 5 from each term:** bằng cách trừ mỗi số hạng đi 5
- **Split into:** (đt) chia ra
- **Split at the tens digits into two parts:** chia tại chữ số hàng chục làm 2 phần
