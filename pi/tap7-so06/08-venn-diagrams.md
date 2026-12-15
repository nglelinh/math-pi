---
layout: pi_article
issue_slug: "tap7-so06"
section: "Maths & English"
title: "Venn Diagrams"
author: "Nghia Doan (Ottawa, Canada)"
pages: "23–25"
lang: vi
permalink: /pi/tap7-so06/venn-diagrams/
---

In this article, we explore the use of Venn diagrams through a few examples.

**Example (Overlapping rugs).** Three rugs have a combined area of $$200\text{ m}^2$$. The rugs are overlapped as shown in the diagram below. The overlapped rugs together cover a floor area of $$140\text{ m}^2$$. Furthermore, the area covered by exactly any two rugs is $$24\text{ m}^2$$. What is the total area covered by all the rugs?

![Overlapping rugs](/public/pi/tap7-so06/figures/fig18-venn-tham.svg)

*Solution.* The total area of the three rugs, when not overlapping, is the sum of the areas of the three rectangles, which is $$200\text{ m}^2$$. The region shown in the above diagram is formed by the overlapping rugs and has a total area of $$140\text{ m}^2$$. This means that $$200 - 140 = 60\text{ m}^2$$ is the total area of the three red dotted parts (because they are where the rugs overlapped once) plus twice the blue hatch part (because it is where the rugs overlapped twice).

In other words, if $$r$$ and $$b$$ are the areas of a red dotted and the blue hatch, respectively, then $$3r + 2b = 60$$. Furthermore, since the area of a red dotted part plus the blue hatch part is $$24\text{ m}^2$$, we have $$r + b = 24$$. Therefore

$$b = 3(r + b) - (3r + 2b) = 3 \cdot 24 - 60 = 12.$$

---

**Exercise (Overlapping circles).** Three circles with radii $$2, 3$$ and $$4$$ are overlapping each other. The largest circle is partitioned into the shaded region $$A$$ and two unshaded regions $$B$$ and $$C$$. If the total area of the shaded regions is $$17\pi$$, what is the area of the region $$A$$?

![Overlapping circles](/public/pi/tap7-so06/figures/fig19-venn-duong-tron.svg)

*Solution.* The total area of the three circles is the area of the shaded regions plus *twice* the area of the unshaded regions:

$$4\pi + 9\pi + 16\pi = 17\pi + 2(B + C) \implies B + C = 6\pi \implies A = 16\pi - (B + C) = 10\pi.$$

---

**Example (Alligators are ferocious and creepy crawlers).** If all alligators are ferocious creatures and some creepy crawlers are alligators. It is easy to verify that: (i) all alligators are creepy crawlers; (ii) some ferocious creatures are creepy crawlers; and (iii) some alligators are not creepy creatures.

Now, which statements below are true, false, or undecidable (you can't say it is true or false)?
- *S1.* Some of creepy creatures are ferocious.
- *S2.* Some ferocious creatures are creepy crawlers.
- *S3.* Some alligators are not creepy creatures.
- *S4.* Some ferocious crawlers are not alligators.
- *S5.* Alligators are ferocious and creepy crawlers.

*Solution.* To help the reasoning with visual cues, you can use Venn diagrams.

First, we draw a red circle depicting the set of alligators. In other words all alligators are in this circle. Since all alligators are ferocious creatures, thus the blue circle containing all ferocious creatures must cover the circle of alligators. Now, some creepy crawlers are alligators, thus the green circle containing all creepy crawlers must intersect and not contain the circle of alligators. Logically the circle of creepy crawlers then should intersect the circle of ferocious creatures and should not cover it. We get the diagram shown below.

![Venn diagram: Alligators, Ferocious creatures, Creepy creatures](/public/pi/tap7-so06/figures/fig20-venn-alligators.svg)

For *S1*, those creepy crawlers are alligators, they must be in the intersection of the red circle and green circle. Since the red circle resides within the blue circle, the intersection must be part of the blue circle. In other words, those creepy crawlers are ferocious creatures. Thus the statement *S1* is true.

It is also easy to verify that *S2* is true.

Since we know that *some creepy crawlers are alligators*, thus the green circle intersects and may not contain the whole red circle, thus *S3* is *undecidable*. We don't know if some alligators are not creepy.

The remaining two statements *S4* and *S5* are both *undecidable*. Try to prove it yourself.

---

**Exercise (Are boys good at math).** Let us assume that *all boys in the math club are good at math*. Which of the following statements must be true?
- *S1.* No boy whose math is not good is a member of the math club.
- *S2.* All boys whose math is good are members of the math club.
- *S3.* All boys who are not members of the math club are not good at math.
- *S4.* Every member of the math club whose math is good is a boy.
- *S5.* There is one boy in the math club whose math is not good.

Now decide whether the following is true or false. *A girl is good at math as a boy who is not member of the math club is not good at math as a boy who is member of the math club.*

*Solution.* Draw three circles that are pairwise intersecting. One circle is labeled *boys*; the girls are outside of this circle. One circle is labeled *math* meaning whoever in this circle is good at math; the students outside of this circle are not good at math. One circle is labeled *club* meaning whoever in this circle is a member of the math club; the students outside of this circle are not members of the math club. None of the circles can contain another one. The *club* circle must contain the intersection of the *boys* circle and the *math* circle. A diagram is shown below.

![Venn diagram: boys, math, club](/public/pi/tap7-so06/figures/fig21-venn-boys-math-club.svg)

For *S2*, *S3*, *S4*, and *S5*, it is easy to find a counterexample, thus none of them is true. The statement *S1* means that if a boy is not good at math, then he is not a member of the math club. This is obviously true. We conclude that *S1* is true.

## Vocabulary

| English | Tiếng Việt |
|---|---|
| Venn diagram (n) | sơ đồ Venn, biểu đồ Venn |
| intersection (n) | phần giao nhau |
| overlapping (adj) | chồng lên nhau |
| furthermore (adv) | hơn nữa |
| undecidable (adj) | không xác định được tính đúng/sai |
| suppose (v) | giả sử |
| suppose by contradiction (v) | giả sử bằng phản chứng |
| rug (n) | tấm thảm |
| alligator (n) | cá sấu |
| ferocious (adj) | hung dữ |
| creepy (adj) | rùng rợn |
| crawler (n) | loài bò sát |
| creature (n) | sinh vật |
