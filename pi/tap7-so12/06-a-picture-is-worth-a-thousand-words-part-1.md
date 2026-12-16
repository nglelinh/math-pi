---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "06-a-picture-is-worth-a-thousand-words-part-1"
section: "Toán của Bi"
title: "A picture is worth a thousand words (Part I)"
author: "Nghia Doan (Ottawa, Canada)"
pages: "22–24"
lang: vi
permalink: /pi/tap7-so12/06-a-picture-is-worth-a-thousand-words-part-1/
---

*Chuyên mục **Maths & English**: Khám phá các cách chứng minh đẳng thức diện tích cực kỳ trực quan chỉ bằng cách chia nhỏ và ghép hình mà không cần viết lời giải dài dòng. Ký hiệu $$[F]$$ chỉ diện tích của hình $$F$$.*

![Visual area proofs for Examples 1 and 5](/public/pi/tap7-so12/figures/picture-thousand-words-p1.svg)

---

## Example 1
Let $$E$$ be a point inside the parallelogram $$ABCD$$. Prove that:

$$[AEB] + [CED] = \frac{1}{2}[ABCD].$$

*Solution.* Draw lines through $$E$$ parallel to the sides of $$ABCD$$, dividing the parallelogram into four smaller parallelograms. Each smaller parallelogram is split by a diagonal into two congruent triangles of equal area (one shaded, one unshaded). Summing across all four smaller parallelograms gives $$[AEB] + [CED] = \frac{1}{2}[ABCD]$$. $$\blacksquare$$

## Example 2
Let $$E$$ and $$F$$ be the midpoints of $$BC$$ and $$DA$$ in the convex quadrilateral $$ABCD$$. Prove that:

$$[AECF] = \frac{1}{2}[ABCD].$$

*Solution.* Connect $$AC$$. Since $$E$$ is the midpoint of $$BC$$, we have $$[ABE] = [ACE]$$. Similarly, since $$F$$ is the midpoint of $$DA$$, we have $$[CDF] = [CAF]$$. Adding these two equalities yields:

$$[AECF] = [ACE] + [CAF] = \frac{1}{2}[ABC] + \frac{1}{2}[CDA] = \frac{1}{2}[ABCD]. \quad \blacksquare$$

## Example 3
Let $$I$$ be an arbitrary point on the diagonal $$BD$$ in the parallelogram $$ABCD$$. Lines through $$I$$ parallel to the sides of $$ABCD$$ intersect $$AB, BC, CD, DA$$ at $$E, F, G, H$$, respectively. Prove that:

$$[AEIH] = [FCGI].$$

*Solution.* Since $$BD$$ is a diagonal of $$ABCD$$, $$[ABD] = [BCD]$$. Likewise, $$[BEI] = [BFI]$$ and $$[HID] = [GID]$$. Subtracting gives:

$$[AEIH] = [ABD] - [BEI] - [HID] = [BCD] - [BFI] - [GID] = [FCGI]. \quad \blacksquare$$

## Example 4
Let $$G$$ and $$H$$ be the midpoints of $$BC$$ and $$CD$$ in the regular hexagon $$ABCDEF$$. The lines $$EG$$ and $$FH$$ intersect at $$I$$. Prove that:

$$[GCHI] = [EFI].$$

*Solution.* By rotational symmetry of the regular hexagon, the quadrilaterals $$GCDE$$ and $$HDEF$$ are congruent, hence $$[GCDE] = [HDEF]$$. Subtracting their common region $$HDEI$$ from both sides immediately gives $$[GCHI] = [EFI]$$. $$\blacksquare$$

## Example 5 (Varignon's Theorem)
Let $$E, F, G, H$$ be the midpoints of the sides $$AB, BC, CD, DA$$ in the convex quadrilateral $$ABCD$$. Prove that:

$$[EFGH] = \frac{1}{2}[ABCD].$$

*Solution.* Since $$EH$$ is the midsegment of $$\triangle ABD$$, $$[AEH] = \frac{1}{4}[ABD]$$. Similarly, $$[BEF] = \frac{1}{4}[ABC]$$, $$[CFG] = \frac{1}{4}[BCD]$$, and $$[GDH] = \frac{1}{4}[CDA]$$. Adding all four corner triangles gives:

$$[AEH] + [BEF] + [CFG] + [GDH] = \frac{1}{4}\bigl([ABD] + [BCD]\bigr) + \frac{1}{4}\bigl([ABC] + [CDA]\bigr) = \frac{1}{2}[ABCD],$$

so $$[EFGH] = \frac{1}{2}[ABCD]$$. $$\blacksquare$$

---

## Vocabulary
- **Arbitrary** *(adj)*: bất kỳ, tùy ý
- **Congruent** *(adj)*: bằng nhau
- **Convex** *(adj)*: lồi
- **Diagonal** *(n)*: đường chéo
- **Midpoint** *(n)*: trung điểm · **Midsegment** *(n)*: đường trung bình
- **Parallelogram** *(n)*: hình bình hành · **Quadrilateral** *(n)*: tứ giác · **Regular hexagon** *(n)*: lục giác đều
