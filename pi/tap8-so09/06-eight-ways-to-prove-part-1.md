---
layout: pi_article
issue_slug: "tap8-so09"
section: "Maths & English"
title: "Eight ways to prove (Part I)"
author: "Nghia Doan"
pages: "19–20"
lang: vi
permalink: /pi/tap8-so09/eight-ways-to-prove-part-1/
---

**Nghia Doan** *(Ottawa, Canada)*

In this article, explore different ways to prove the same geometric problem.

> **Example (IMO 2014).** Let $$P$$ and $$Q$$ be on a segment $$BC$$ of an acute triangle $$ABC$$ such that $$\angle PAB = \angle BCA$$, $$\angle CAQ = \angle ABC$$. Let $$M$$ and $$N$$ be points on lines $$AP$$ and $$AQ$$, respectively, such that $$P$$ and $$Q$$ are midpoints of $$AM$$ and $$AN$$, respectively. Prove that the intersection $$S$$ of $$BM$$ and $$CN$$ is on the circumcircle of $$\triangle ABC$$.

### 1st proof based on angle chasing and Cyclic Quadrilaterals

First, $$\angle PAB = \angle BCA = \angle C$$, and $$\angle CAQ = \angle ABC = \angle B$$. Thus $$\triangle PBA \sim \triangle QAC \sim \triangle ABC$$.

![Illustration for the 1st proof using angle chasing and cyclic quadrilaterals](/public/pi/tap8-so09/figures/fig03-imo2014-proof1.svg)

Thus, $$\frac{PB}{PA} = \frac{QA}{QC}$$, or

$$\frac{PB}{PM} = \frac{QN}{QC}. \tag{1}$$

Now,

$$\angle BPM = \angle PAB + \angle PBA = \angle B + \angle C = \angle QAC + \angle QCA = \angle NQC. \tag{2}$$

From $$(1)$$ and $$(2)$$, $$\triangle BPM \sim \triangle NQC$$, so $$\angle SBC = \angle MBP$$, $$\angle SCB = \angle NCQ$$.

Thus, $$\triangle BSC \sim \triangle BPM$$, or $$\angle BSC = \angle BPM = \angle B + \angle C = 180^\circ - \angle A$$.

Therefore $$ABSC$$ is cyclic and $$S$$ is on the circle $$(ABC)$$.

### 2nd proof based on similarity and Cyclic Quadrilaterals

First, $$\angle PAB = \angle BCA = \angle C$$, $$\angle CAQ = \angle ABC = \angle B$$. Thus $$\triangle PBA \sim \triangle QAC \sim \triangle ABC$$.

Now, extend $$AB$$ and $$AC$$ to intersect the line $$MN$$ at $$Y$$ and $$Z$$, respectively.

Since $$Q, P$$ are midpoints, thus $$MN \parallel BC$$. Therefore $$\triangle AYM \sim \triangle ABP \sim \triangle CAQ \sim \triangle ZAN$$.

$$B$$ is the midpoint of $$AY$$ in $$\triangle AYM$$, $$C$$ is the midpoint of $$ZA$$ in $$\triangle ZAN$$. By similarity $$\angle BMY = \angle CNA$$.

![Illustration for the 2nd proof extending AB and AC to meet MN at Y and Z](/public/pi/tap8-so09/figures/fig04-imo2014-proof2.svg)

Therefore $$\angle SBC = \angle BMN = \angle CNQ$$, so $$BQSN$$ is cyclic, thus $$\angle NSB = \angle NQB = \angle CQA = \angle A$$.

Hence, $$\angle BSC = 180^\circ - \angle A$$, $$ABSC$$ is cyclic and $$S$$ is on the circle $$(ABC)$$.

### 3rd proof based on rigid transformations

First, $$\angle PAB = \angle BCA = \angle C$$, $$\angle CAQ = \angle ABC = \angle B$$. Thus $$\triangle PBA \sim \triangle QAC \sim \triangle ABC$$,

$$\frac{AP}{AB} = \frac{AC}{BC}, \quad \frac{AQ}{AC} = \frac{AB}{BC} \implies AP = AQ.$$

![Illustration for the 3rd proof using reflection over BC and translation by vector QP](/public/pi/tap8-so09/figures/fig05-imo2014-proof3.svg)

Thus, we can reflect the triangle $$ANC$$ over the line $$BC$$ to obtain $$A'N'C'$$, then translate it by the vector $$\overrightarrow{QP}$$ to be $$A''N''C''$$. Then segment $$AM \equiv N''A''$$.

$$P$$ is still the midpoint of $$AM \equiv N''A''$$, and $$\angle BPA = \angle CQA = 180^\circ - \angle C''PA$$. Thus $$C'', C, P, Q, B$$ are collinear.

In quadrilateral $$AC''A''B$$, $$\angle C''BA = \angle C''A''A$$, thus it is cyclic, therefore $$\angle A''BA + \angle A''C''A = 180^\circ$$.

Thus $$\angle ABS + \angle ACS = 180^\circ$$. Therefore $$ABSC$$ is cyclic and $$S$$ is on the circle $$(ABC)$$.

### 4th proof based on Homothety

Let $$X$$ and $$Y$$ be the midpoints of $$AB$$ and $$AC$$, respectively. Let $$Z$$ be the intersection of $$PX$$ and $$QY$$. $$\angle PAB = \angle BCA = \angle C$$, $$\angle CAQ = \angle ABC = \angle B$$. Thus $$\triangle PBA \sim \triangle QAC$$, thus $$\angle BXP = \angle AYQ$$. Therefore $$AXZY$$ is cyclic.

![Illustration for the 4th proof using homothety centered at A with factor 2](/public/pi/tap8-so09/figures/fig06-imo2014-proof4.svg)

The homothety $$\mathcal{H}_{(A,2)}$$ (center $$A$$ and factor $$2$$) sends $$X, Y, P, Q$$ to $$B, C, M, N$$, respectively.

$$S = MB \cap NC$$ ($$MB \cap NC$$ denotes the intersection of $$MB$$ and $$NC$$) thus it is the image of $$PX \cap QY = Z$$.

Since $$ABSC$$ is similar to the cyclic $$AXZY$$, it is cyclic too. Hence, $$S$$ is on the circle $$(ABC)$$.

### Vocabulary

- **Quadrilateral:** tứ giác
- **Hexagon:** lục giác
- **Cyclic quadrilateral:** tứ giác nội tiếp
- **Intersection point:** giao điểm
- **Circumcircle of a triangle:** đường tròn ngoại tiếp tam giác
- **Circumradius:** bán kính đường tròn ngoại tiếp
- **Similarity:** đồng dạng
- **Collinear points:** thẳng hàng, cùng nằm trên một đường thẳng
- **Rigid transformations:** phép dời hình
- **Homothety:** phép vị tự
- **Perpendicular:** vuông góc
- **Perpendicular bisector:** đường trung trực
- **Slope of a line:** hệ số góc hoặc độ dốc
- **Orientation:** định hướng
