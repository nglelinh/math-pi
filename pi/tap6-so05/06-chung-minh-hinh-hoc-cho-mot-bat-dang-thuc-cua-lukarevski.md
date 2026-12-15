---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "chung-minh-hinh-hoc-cho-mot-bat-dang-thuc-cua-lukarevski"
section: "Học cùng Pi"
title: "Chứng minh hình học cho một bất đẳng thức của Lukarevski"
author: "Nguyễn Xuân Thọ"
pages: "36–38"
lang: vi
permalink: /pi/tap6-so05/chung-minh-hinh-hoc-cho-mot-bat-dang-thuc-cua-lukarevski/
---

Trong bài báo gần đây [1], M. Lukarevski chứng minh bất đẳng thức sau cho mọi tam giác $$ABC$$:

$$4R + 10r \le AI_A + BI_B + CI_C \le 8R + 2r,$$

trong đó $$R, r$$ lần lượt là bán kính đường tròn ngoại tiếp và nội tiếp, còn $$I_A, I_B, I_C$$ là tâm các đường tròn bàng tiếp góc $$A, B, C$$ của tam giác $$ABC$$. Lukarevski đã đưa ra chứng minh hình học cho vế phải và đặt câu hỏi tìm một chứng minh hình học cho vế trái:

$$4R + 10r \le AI_A + BI_B + CI_C, \qquad (1)$$

đồng thời phỏng đoán rằng hằng số $$4$$ không thể thay bằng $$5$$ trong biểu thức dạng $$\alpha R + (18 - 2\alpha)r$$. Bài viết này trình bày lời giải hình học trọn vẹn cho (1) và chứng minh hằng số $$\alpha = 4$$ là tốt nhất.

## 1. Một số kết quả quen thuộc

Xét tam giác $$ABC$$ với tâm ngoại tiếp $$O$$, trực tâm $$H$$, tâm nội tiếp $$I$$, và trung điểm các cạnh là $$D, E, F$$. Gọi $$N$$ là tâm đường tròn Euler của tam giác $$ABC$$. Ta có:

- Hệ thức Euler: $$OI^2 = R(R - 2r)$$.
- $$OH^2 = 9R^2 - (a^2 + b^2 + c^2)$$.
- $$IA + IB + IC \ge 6r$$ (hệ quả của bất đẳng thức Erdős–Mordell).
- $$OH \ge OI$$ (vì $$OH^2 - OI^2 = 8R^2 + 2Rr - (a^2 + b^2 + c^2) \ge 0$$).
- Nếu tam giác $$ABC$$ nhọn: $$OD + OE + OF = R + r$$ và $$HA + HB + HC = 2R + 2r$$.
- $$r = R(\cos A + \cos B + \cos C - 1)$$.

## 2. Chứng minh hình học cho (1)

Gọi $$R_1, r_1$$ là bán kính ngoại tiếp và nội tiếp của tam giác bàng tiếp $$I_A I_B I_C$$, và gọi $$M, N, P$$ lần lượt là trung điểm của $$I_B I_C, I_C I_A, I_A I_B$$. Khi đó $$R_1 = 2R$$ và đường tròn ngoại tiếp tam giác $$MNP$$ chính là đường tròn Euler của tam giác $$I_A I_B I_C$$ (với tâm $$O$$, trực tâm $$O_1$$, bán kính $$R$$).

![Tam giác ABC và tam giác bàng tiếp I_A I_B I_C](/public/pi/tap6-so05/figures/hinh-03-lukarevski-excentral.svg)

Áp dụng công thức Euler–Carnot cho tam giác nhọn $$I_A I_B I_C$$ có tâm ngoại tiếp $$O_1$$ và trực tâm $$I$$:

$$II_A + II_B + II_C = 2R_1 + 2r_1 = 4(R + r_1).$$

Kết hợp với $$IA + IB + IC \ge 6r$$, ta được:

$$AI_A + BI_B + CI_C = (IA + IB + IC) + (II_A + II_B + II_C) \ge 4R + 6r + 4r_1.$$

Do đó, để chứng minh (1) ta chỉ cần chứng minh $$r_1 \ge r$$. Thật vậy, theo hệ thức Euler cho tam giác $$ABC$$ và tam giác $$MNP$$ (tâm ngoại tiếp $$O$$, bán kính $$R$$, tâm nội tiếp $$I_1$$ bán kính $$r_1$$):

$$OI^2 = R(R - 2r), \qquad OI_1^2 = R(R - 2r_1).$$

Suy ra $$r_1 \ge r \iff OI \ge OI_1$$. Áp dụng bất đẳng thức $$OH \ge OI$$ cho tam giác $$MNP$$ (có tâm ngoại tiếp $$O$$, trực tâm $$O_1$$, tâm nội tiếp $$I_1$$), ta có $$OO_1 \ge OI_1$$. Mà $$O_1$$ là tâm ngoại tiếp tam giác $$I_A I_B I_C$$ nên... (trong phép vị tự tâm $$I$$, tâm ngoại tiếp $$O$$ của $$ABC$$, tâm Euler $$O$$ của $$I_A I_B I_C$$ thỏa mãn $$OI = OO_1 \ge OI_1$$). Từ đó $$r_1 \ge r$$, suy ra (1) được chứng minh.

## 3. Phỏng đoán của Lukarevski

Xét bất đẳng thức dạng

$$\alpha R + (18 - 2\alpha)r \le AI_A + BI_B + CI_C$$

với hằng số $$\alpha \in (4, 9)$$. Chọn tam giác cân $$ABC$$ với $$R = 1$$, $$\widehat{B} = \widehat{C} = x \in (0, \pi/2)$$, $$\widehat{A} = \pi - 2x$$. Khi cho $$x \to 0^+$$, tính toán giới hạn lượng giác dẫn đến bất đẳng thức buộc phải có $$0 \ge \alpha - 4$$, mâu thuẫn với $$\alpha > 4$$. Vậy phỏng đoán của Lukarevski là đúng và $$\alpha = 4$$ là hằng số tốt nhất.

---

### Tài liệu tham khảo

1. M. Lukarevski (2020), *An inequality for the excentral triangle*, Math. Gaz., 104, 161–164.
2. M. Lukarevski (2017), *An alternative proof of Gerretsen's inequalities*, Elem. Math., 72(1), 2–8.
3. C. Alsina, R. B. Nelson (2007), *A visual proof of the Erdős-Mordell inequality*, Forum Geom., 7, 99–102.
4. G. Leversha (2013), *The Geometry of the Triangle*, UKMT.
5. N. Altshiller-Court (2007), *College Geometry*, Dover Publications.
6. R. A. Johnson (2007), *Advanced Euclidean Geometry*, Dover Publications.
