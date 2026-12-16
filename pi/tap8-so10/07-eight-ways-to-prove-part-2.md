---
layout: pi_article
issue_slug: "tap8-so10"
section: "Toán của Bi"
title: "Eight ways to prove (Part II)"
author: "Nghia Doan"
pages: "22–24"
lang: en
permalink: /pi/tap8-so10/eight-ways-to-prove-part-2/
---

*Nghia Doan (Ottawa, Canada)*

This article is the second part of the series on explore different ways to prove the same geometric problem.

> **Example (IMO 2014).** Let $$P$$ and $$Q$$ be on segment $$BC$$ of an acute triangle $$ABC$$ such that $$\angle PAB = \angle BCA$$, $$\angle CAQ = \angle ABC$$. Let $$M$$ and $$N$$ be points on lines $$AP$$ and $$AQ$$, respectively, such that $$P$$ and $$Q$$ are midpoints of $$AM$$ and $$AN$$, respectively. Prove that the intersection $$S$$ of $$BM$$ and $$CN$$ is on the circumcircle of $$\triangle ABC$$.

> **A converse of Pascal's Theorem.** Let $$\mathcal{P} = A_1A_2A_3A_4A_5A_6$$ be a hexagon, $$C_1 = A_1A_2 \cap A_4A_5$$, $$C_2 = A_2A_3 \cap A_5A_6$$, $$C_3 = A_3A_4 \cap A_6A_1$$. If $$C_1, C_2, C_3$$ are colinear and $$A_1, A_2, A_3, A_4, A_5$$ lie on a circle then $$A_6$$ also lies on the same circle.

![Converse of Pascal's Theorem](/public/pi/tap8-so10/figures/fig07-pascal-converse.svg)

## 5th proof based on Pascal's Theorem

Let $$\Omega$$ denote the circumcircle of $$ABC$$. Let points $$L = \Omega \cap AN$$, $$K = \Omega \cap AM$$. Since $$\angle LBC = \angle LAC = \angle CBA$$ and $$\angle KCB = \angle KAB = \angle BCA$$, thus $$X = BL \cap CK$$ is the image of $$A$$ by the reflection over the line $$BC$$.

Since $$Q$$ and $$P$$ are midpoints of $$AN$$ and $$AM$$, so $$X$$ must be on $$NM$$. Now apply Converse of Pascal's theorem to $$\mathcal{P} = ALBSCK$$, then since $$N = AL \cap SC$$, $$X = LB \cap CK$$, and $$M = BS \cap KA$$ are collinear we imply that $$ALBSCK$$ is cyclic. Therefore $$S$$ is on the circle $$(ABC)$$.

![Proof 5 based on Pascal's Theorem](/public/pi/tap8-so10/figures/fig08-imo2014-pascal.svg)

## 6th proof based on the Law of Sines

First $$\angle PAB = \angle BCA = \angle C$$, $$\angle CAQ = \angle ABC = \angle B$$. Thus $$\triangle PBA \sim \triangle QAC \sim \triangle ABC$$.

By the Law of Sines for $$\triangle QCN$$, and note that $$\angle QNC = \angle AQC - x = \angle A - x$$,

$$\frac{QN}{QC} = \frac{\sin\angle QCN}{\sin\angle QNC} = \frac{\sin x}{\sin(\angle A - x)},$$

$$QN = QA, \quad \frac{QA}{QC} = \frac{AB}{AC}$$

$$\Rightarrow \frac{AB}{AC} = \frac{QA}{QC} = \frac{QN}{QC} = \frac{\sin x}{\sin(\angle A - x)}. \qquad (1)$$

Similarly for $$\triangle PBM$$,

$$\frac{AC}{AB} = \frac{\sin y}{\sin(\angle A - y)}. \qquad (2)$$

![Proof 6 based on the Law of Sines](/public/pi/tap8-so10/figures/fig09-imo2014-sines.svg)

From $$(1)$$ and $$(2)$$, and note that $$\sin\alpha\sin\beta = \frac{1}{2}(\cos(\alpha - \beta) - \cos(\alpha + \beta))$$,

$$1 = \frac{AB}{AC} \cdot \frac{AC}{AB} = \frac{\sin x}{\sin(\angle A - x)} \cdot \frac{\sin y}{\sin(\angle A - y)}$$

$$\Rightarrow \sin(\angle A - x)\sin(\angle A - y) = \sin x \sin y$$

$$\Rightarrow \cos(y - x) - \cos(x + y - 2\angle A) = \cos(x - y) - \cos(x + y)$$

$$\Rightarrow \cos(2\angle A - (x + y)) = \cos(x + y). \qquad (3)$$

Since $$x < \angle A, y < \angle A$$, it follows from $$(3)$$ that either $$2\angle A - (x + y) = x + y$$ or $$2\angle A - (x + y) = -(x + y)$$. The latter case implies $$\angle A = 0$$, contradiction. The former case implies $$x + y = \angle A$$, thus $$\angle BSC = 180^\circ - \angle A$$.

Therefore $$ABSC$$ is cyclic and $$S$$ is on the circle $$(ABC)$$.

## 7th proof based on Analytical Geometry

By choosing a suitable coordinate system, we can assume that the points $$A, B, C, P$$ have coordinates: $$A(0, 2)$$, $$B(-2b, 0)$$, $$C(2c, 0)$$, $$P(2p, 0)$$ where $$0 < b < p < c$$. Let $$A, B, C$$ be the measures of $$\angle A, \angle B, \angle C$$, respectively;

![Proof 7 based on Analytical Geometry](/public/pi/tap8-so10/figures/fig10-imo2014-coord.svg)

$$\cot B = \frac{OB}{OA} = b, \quad \cot C = c,$$

$$\cot A = \cot(180^\circ - B - C) = -\cot(B + C) = \frac{1 - bc}{b + c}$$

$$\frac{PO}{AO} = \cot A \Rightarrow p = \cot\angle APB = \frac{1 - bc}{b + c},$$

$$\Rightarrow P\left(\frac{2(1 - bc)}{b + c}, 0\right), \quad Q\left(\frac{-2(1 - bc)}{b + c}, 0\right),$$

$$P, Q$$ are midpoints of $$AM, AN$$

$$\Rightarrow M\left(\frac{4(1 - bc)}{b + c}, -2\right), \quad N\left(\frac{-4(1 - bc)}{b + c}, -2\right).$$

The slope of line $$BM$$ is

$$\frac{-2 - 0}{\frac{4(1 - bc)}{b + c} - (-2b)} = -\frac{b + c}{b^2 - bc + 2}.$$

The equation of line $$BM$$ is

$$y - 0 = -\frac{b + c}{b^2 - bc + 2}x + 2b$$

$$\Rightarrow y = -\frac{b + c}{b^2 - bc + 2}x + \frac{2b(b^2 - bc + 2)}{b^2 - bc + 2}.$$

Let $$D$$ be the circumcentre of $$(ABC)$$. $$D_x = \frac{1}{2}(B_x + C_x) = \frac{2c + (-2b)}{2} = c - b$$. Line $$AC$$ is $$y = -\frac{1}{c}x + 2$$. The perpendicular bisector of $$AC$$ has the slope $$c$$ and is through $$(c, 1)$$. Thus, its equation is $$y = cx + (1 - c^2)$$. Therefore $$D_y = c(c - b) + (1 - c^2) = 1 - bc$$. Furthermore, the circumradius of $$(ABC)$$ is:

$$R = \frac{AB \cdot BC \cdot CA}{4[ABC]} = \frac{2\sqrt{1 + b^2} \cdot (2c + 2b) \cdot 2\sqrt{1 + c^2}}{4 \cdot \frac{1}{2}(2)(2c + 2b)} = \sqrt{(1 + b^2)(1 + c^2)}.$$

Thus, the equation of the circumcircle $$(ABC)$$ is $$[x - (c - b)]^2 + [y - (1 - bc)]^2 = (1 + b^2)(1 + c^2)$$. It is easy to verify that the intersection of $$BM$$ with $$(ABC)$$ is the same as the intersection of $$CN$$ with $$(ABC)$$, which is point $$S$$ with coordinates symmetric in regards to $$b$$ and $$c$$,

$$S\left(2\frac{(c - b)(2 - bc)}{(c - b)^2 + 4}, -2\frac{(c + b)^2}{(c - b)^2 + 4}\right) \Rightarrow S = BM \cap CN \in (ABC).$$

## 8th proof based on Complex Numbers

Let $$X(a, b)$$, a point on the complex plane, represent the complex number (still denoted by $$X$$) $$X = a + ib$$. In short, we write $$X$$, and interpret it as both complex number and a point on the complex plane (of course depending on what context).

Now, $$\triangle ABC \sim \triangle PBA$$, $$ABC$$ is anti-clockwise, while $$PBA$$ is clockwise, thus they have different orientations, therefore

$$\frac{A - P}{B - P} = \overline{\left(\frac{C - A}{B - A}\right)}. \qquad (1)$$

Similarly

$$\frac{C - Q}{A - Q} = \overline{\left(\frac{C - A}{B - A}\right)}. \qquad (2)$$

But $$P$$ and $$Q$$ are midpoints of $$AM$$ and $$AN$$, respectively, thus

$$\begin{cases} M - P = -(A - P) \\ N - Q = -(A - Q) \end{cases} \qquad (3)$$

From $$(1)$$, $$(2)$$, and $$(3)$$

$$\frac{M - P}{B - P} = \frac{C - Q}{N - Q}, \quad \text{thus } \triangle MPB \sim \triangle CQN.$$

From here it is easy to see that $$\angle BSC + \angle A = 180^\circ$$, thus $$BM \cap CN \in (ABC)$$.

### Vocabulary

- **Hexagon** (dt): lục giác
- **Cyclic hexagon** (dt): lục giác nội tiếp
- **Intersection point** (dt): giao điểm
- **Circumcircle** (dt): đường tròn ngoại tiếp
- **Circumradius** (dt): bán kính đường tròn ngoại tiếp
- **Circumcentre** (dt): tâm đường tròn ngoại tiếp
- **Similarity** (tt): đồng dạng
- **Collinear points**: cộng tuyến
- **Homothethy** (dt): phép vị tự
- **perpendicular** (tt): vuông góc
- **perpendicular bisector**: đường trung trực
- **Slope of a line**: hệ số góc hoặc độ dốc
- **Orientation** (dt): định hướng
