---
layout: pi_article
issue_slug: "tap6-so12"
volume: 6
issue: "12"
year: 2022
slug: "a-simple-geometry-problem"
section: "Toán của Bi"
title: "A simple geometry problem"
author: "Nghia Doan"
pages: "23–25"
lang: vi
permalink: /pi/tap6-so12/a-simple-geometry-problem/
---

*Ottawa, Canada.*

Usually approaching a problem from different angles help to see different nature of the problem, more importantly of what we learned, and how to apply them. In this article, we show five different approaches, or solutions, to a simple geometry problem.

**Example.** Let $$ABCD$$ be a square, $$E$$ be the midpoint of side $$AD$$, and $$F$$ be the foot of the altitude from $$C$$ to $$BE$$. Prove that $$DF = DC$$.

![Đề bài hình học](/public/pi/tap6-so12/figures/fig-06-geom-01.svg)

*First proof – Using congruent triangles.* Extending $$FE$$ to intersect $$CD$$ at $$G$$, see the diagram below. Since $$\angle AEB = \angle GED$$, $$AE = ED$$, $$\angle EAB = \angle EDA = 90^\circ$$, by the angle–side–angle (ASA) rule, the triangles $$EAB$$ and $$EDG$$ are equal, thus the corresponding pair of sides are the same, or $$DG = AB$$. Therefore $$DG = DC$$.

![Chứng minh thứ nhất — phần 1](/public/pi/tap6-so12/figures/fig-06-geom-02.svg)

![Chứng minh thứ nhất — phần 2](/public/pi/tap6-so12/figures/fig-06-geom-03.svg)

Now, it is a well-known fact that, *the midpoint of the hypotenuse of a right triangle is at equidistance from all vertices*. Using this fact for $$\triangle CFG$$ in the diagram in the figure above, $$DG = DC$$, $$\angle GFC = 90^\circ$$, thus $$DF = DG = DC$$.

*Second proof – Using median segment.* Let $$G$$ be the midpoint of $$BC$$, and let $$H$$ be the intersection of $$DG$$ and $$FC$$. By side–side–side (SSS) rule, the triangles $$EAB$$ and $$GCD$$ are equal, so $$\angle ABE = \angle CDG$$, implying $$EB \parallel DG$$.

![Chứng minh thứ hai — phần 1](/public/pi/tap6-so12/figures/fig-06-geom-04.svg)

![Chứng minh thứ hai — phần 2](/public/pi/tap6-so12/figures/fig-06-geom-05.svg)

Furthermore, in $$\triangle FBC$$, $$GH \parallel BF$$, $$G$$ is the midpoint of $$BC$$, so $$H$$ is the midpoint of $$FC$$. Finally, in $$\triangle DFC$$, $$DH \perp FC$$, $$H$$ is the midpoint of $$FC$$, thus by side–angle–side (SAS) rule, the triangles $$DHF$$ and $$DHC$$ are equal, hence $$DF = DC$$.

![Chứng minh thứ hai — phần 3](/public/pi/tap6-so12/figures/fig-06-geom-06.svg)

*Third proof – Using angles in circle.* The triangles $$EDC$$ and $$EFC$$ are right at $$D$$ and $$F$$ respectively. It follows that the points $$C, D, E$$ and $$F$$ are on the circle centered at $$G$$.

![Chứng minh thứ ba — phần 1](/public/pi/tap6-so12/figures/fig-06-geom-07.svg)

![Chứng minh thứ ba — phần 2](/public/pi/tap6-so12/figures/fig-06-geom-08.svg)

Note that the triangles $$EAB$$ and $$EDC$$ are congruent by side–angle–side rule. It follows that $$\angle DEC = \angle AEB = 180^\circ - \angle DEF = \angle DCF$$. Moreover, $$\angle DEC = \angle DFC$$ (subtended by the same arc $$DC$$). Therefore $$\angle DCF = \angle DFC$$; thus $$\triangle DCF$$ is isosceles and $$DC = DF$$.

*Fourth proof – Using triangle trigonometry.* First, by Pythagorean theorem, $$EB = \sqrt{AB^2 + AE^2} = \frac{a\sqrt{5}}{2}$$. Then, let $$\alpha = \angle DCF = \angle FBC = \angle AEB$$. It is easy to see that $$\cos\alpha = \frac{AE}{EB} = \frac{1}{\sqrt{5}}$$, and since $$\triangle FCB \sim \triangle ABE$$, $$\frac{FC}{BC} = \sin\alpha = \frac{AB}{EB} = \frac{2}{\sqrt{5}}$$, hence $$FC = BC\sin\alpha = \frac{2a}{\sqrt{5}}$$.

![Chứng minh thứ tư](/public/pi/tap6-so12/figures/fig-06-geom-09.svg)

By the Law of Cosines,

$$DF = \sqrt{DC^2 + FC^2 - 2\cdot DC\cdot FC\cdot\cos\alpha} = \sqrt{a^2 + \left(\frac{2a}{\sqrt{5}}\right)^2 - 2a\cdot\frac{2a}{\sqrt{5}}\cdot\frac{1}{\sqrt{5}}} = a.$$

*Fifth proof – Using Ptolemy theorem.* Similar to the previous proof, let $$DC = a$$, then $$EB = EC = \frac{a\sqrt{5}}{2}$$. Since $$\frac{FC}{BC} = \frac{AB}{EB}$$ we have $$FC = \frac{2a}{\sqrt{5}}$$. Since $$\frac{FB}{BC} = \frac{AE}{EB}$$ we have $$FB = \frac{a}{\sqrt{5}}$$.

![Chứng minh thứ năm](/public/pi/tap6-so12/figures/fig-06-geom-10.svg)

By Ptolemy theorem for the cyclic quadrilateral $$CDEF$$,

$$DF \cdot EC = ED \cdot FC + EF \cdot DC = \frac{a}{2}\cdot\frac{2a}{\sqrt{5}} + \left(\frac{a\sqrt{5}}{2} - \frac{a}{\sqrt{5}}\right)\cdot a = \frac{a^2\sqrt{5}}{2}.$$

It follows that $$DF = a$$.

Be open minded. Look for alternative approaches. Try to use your own toolbox before looking for something else. Often, you know more than you think you know.

## Vocabulary

- **Geometry**: (dt) hình học
- **Angle**: (dt) góc
- **Triangle**: (dt) tam giác
- **Square**: (dt) hình vuông
- **Quadrilateral**: (dt) tứ giác
- **Circle**: (dt) đường tròn
- **Midpoint**: (dt) trung điểm
- **Median**: (dt) đường trung bình
- **Vertex**: (dt) đỉnh; (số nhiều: vertices)
- **Altitude**: (dt) đường cao
- **Congruent**: (tt) bằng nhau; congruent triangles: tam giác bằng nhau
- **Side**: (dt) cạnh
- **Hypotenuse**: (dt) cạnh huyền
- **Right**: (tt) vuông; right angle: góc vuông
- **Isosceles**: (tt) cân; isosceles triangle: (dt) tam giác cân
- **Arc**: (dt) cung

## Lời giải, đáp án

Tiếp theo ta đánh số các thổ dân có màu xanh ngồi tiếp theo Toto theo chiều kim đồng hồ là $$1, 2, 3, \dots, 25$$.

Ta nhận thấy mỗi một thổ dân luôn nói đúng tổng số tuổi của hai người ngồi cạnh mình. Ta sẽ lấy tổng các số tuổi được các thổ dân màu xanh ở vị trí số $$1, 3, 5, \dots, 23, 25$$ nói ra. Đó chính là tổng số tuổi của tất cả các thổ dân màu đỏ, cộng thêm tuổi của Toto. Sau đó ta lại lấy tổng các số tuổi được các thổ dân màu xanh ở vị trí số $$2, 4, \dots, 22, 24$$ nói ra. Đây lại chính là tổng số tuổi của tất cả các thổ dân màu đỏ, trừ đi tuổi của Toto. Lấy tổng đầu tiên trừ đi tổng thứ hai rồi chia đôi, ta nhận được ngay tuổi của anh Toto. Như vậy có thể biết tuổi của bất kỳ ai trong số 50 thổ dân ăn mặc rất đẹp kia.

Vậy em đã biết cách Xuân Phong xác định được ai là người đến từ tộc Tutu hay đến từ tộc Titi rồi chứ. Chắc hẳn Xuân Phong và Lê Kính đã có một kỳ nghỉ tuyệt vời bên cạnh những người thổ dân vui tính thật đặc biệt này.

### Góc cờ

**1.b8/H+ Vxb8 2.Vb6 Ta2 3.Xc2 Tb3 4.Xb2!**

![Thế cờ giải đáp Góc cờ](/public/pi/tap6-so12/figures/fig-06-chess-sol.svg)

**4...Te6** [4...Tf7 5.Xf2 Te6 6.Xf8+ Tc8 7.Xd8; 4...Ta4 5.Va5+; 4...Td5 5.Xd2 Tb7 6.Xd8+ Tc8 7.Xf8]

**5.Xe2 Td7 6.Xh2 Vc8 7.Xh8+ Te8 8.Xxe8+**
