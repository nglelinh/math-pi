---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Lịch sử Toán học"
title: "Hình học Phi Euclid — Phần IV: Hình học trên đĩa Poincaré"
authors: "Lê Vũ Minh Trí và Nguyễn Duy Anh (THPT chuyên Hà Nội – Amsterdam)"
pages: "56–62"
lang: vi
permalink: /pi/tap8-so07-08/13-hinh-hoc-phi-euclid-phan-4/
---

## Mô hình đĩa Poincaré

Poincaré (1854–1912) là một nhà toán học đa năng, tác giả của một trong bảy bài toán thiên niên kỷ. Trong mô hình đĩa Poincaré, những điểm của hình học hyperbolic là các điểm nằm trong một đường tròn cố định $$\gamma$$ nào đó, y như mô hình của Beltrami–Klein.

Các "đường thẳng" sẽ được diễn giải khác. Cụ thể, với hai điểm $$A, B$$ cùng nằm trên một đường kính nào đó của $$\gamma$$, "đường thẳng" đi qua $$A$$ và $$B$$ được định nghĩa là đường kính của $$\gamma$$ đi qua $$A$$ và $$B$$ bỏ đi hai đầu mút. Trong các trường hợp còn lại thì cung mở trong $$\gamma$$ của đường tròn trực giao với $$\gamma$$ và đi qua $$A$$ và $$B$$ sẽ là "đường thẳng" đang nói ($$(O_1)$$ và $$(O_2)$$ trực giao nếu có giao điểm $$Y$$ và $$\angle O_1 Y O_2 = 90^\circ$$). Ta gọi những đường thẳng này là *đường thẳng Poincaré* (viết tắt là *đường $$P$$*).

Một lợi thế lớn của mô hình Poincaré là tính chất **bảo giác** (bảo toàn góc): góc giữa hai đường thẳng hyperbolic đơn giản là góc giữa hai đường $$P$$ theo nghĩa Euclid.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-13-poincare-disk.svg" alt="Mô hình đĩa Poincaré: tam giác hyperbolic, đường song song và độ dài Poincaré">
  <figcaption>Một số tính chất đặc trưng trên đĩa Poincaré: tam giác có tổng góc nhỏ hơn \(180^\circ\), vô số đường song song qua điểm \(P\) và định nghĩa khoảng cách \(d(AB) = \lvert\ln(AB, MN)\rvert\).</figcaption>
</figure>

Mọi mô hình của hình học hyperbolic đều "đẳng cấu". Để chuyển đổi từ mô hình Beltrami–Klein sang mô hình Poincaré, ta dựng mặt cầu tiếp xúc với mặt phẳng chứa đường tròn $$\gamma$$ tại tâm đường tròn, chiếu vuông góc dây mở trong mô hình Klein lên mặt cầu rồi chiếu xuyên tâm từ cực bắc $$N$$ của mặt cầu trở lại mặt phẳng chứa $$\gamma$$; dây mở của mô hình Klein trở thành đường Poincaré trong đường tròn đồng tâm bán kính gấp đôi $$\gamma$$, sau đó vị tự tâm $$O$$ tỷ số $$1/2$$ để đưa về $$\gamma$$.

**Định nghĩa 1.** Với hai điểm $$A, B$$ nằm bên trong đường tròn $$\gamma$$ và $$M, N$$ là hai "giao điểm" của đường Poincaré đi qua $$A, B$$ với $$\gamma$$. Độ dài trong mô hình Poincaré của đoạn $$AB$$ là:

$$d(AB) = \lvert\ln(AB, MN)\rvert.$$

Ta định nghĩa đoạn $$AB$$ bằng đoạn $$CD$$ trong hình học hyperbolic nếu $$d(AB) = d(CD)$$. Cố định điểm $$A$$ và cho $$B$$ chạy liên tục tới $$M$$ theo thứ tự $$N, A, B, M$$, tỷ số kép $$(AB, MN)$$ tăng liên tục từ $$1$$ đến $$+\infty$$, nên trên một tia bất kỳ luôn dựng được đoạn bằng đoạn cho trước.

Với điểm $$C$$ nằm giữa $$A$$ và $$B$$ theo thứ tự $$N - A - C - B - M$$, các tỷ số kép đều lớn hơn $$1$$ nên ta có tính cộng tính:

$$d(AC) + d(CB) = \ln(AC, MN) + \ln(CB, MN) = \ln\!\left(\frac{MA}{MC}\cdot\frac{NA}{NC}\cdot\frac{MC}{MB}\cdot\frac{NC}{NB}\right) = \ln(AB, MN) = d(AB).$$

## Mở rộng định nghĩa góc và sơ lược về phép nghịch đảo

Góc giữa hai đường cong (đường thẳng, đường tròn) cắt nhau tại $$Y$$ được định nghĩa là góc giữa hai tiếp tuyến của chúng tại $$Y$$.

Với điểm $$O$$ và số thực $$k \neq 0$$, **phép nghịch đảo** tâm $$O$$ phương tích $$k$$ biến mỗi điểm $$Q \neq O$$ thành $$Q'$$ trên đường thẳng $$OQ$$ sao cho $$\overline{OQ}\cdot\overline{OQ'} = k$$. Phép nghịch đảo qua đường tròn $$(O, R)$$ có phương tích $$R^2$$.

Một số tính chất cơ bản của phép nghịch đảo qua $$(O, R)$$:
- Là một phép đối hợp (tự nghịch), tập điểm bất động là đường tròn $$(O, R)$$.
- Biến $$P \mapsto P'$$, $$Q \mapsto Q'$$ ($$O, P, Q$$ không thẳng hàng) thì $$\triangle OPQ \sim \triangle OQ'P'$$ và $$A'B' = \lvert k \rvert \cdot \frac{AB}{OA \cdot OB}$$.
- Đường thẳng qua $$O$$ biến thành chính nó; đường thẳng không qua $$O$$ biến thành đường tròn đi qua $$O$$ (và ngược lại); đường tròn không qua $$O$$ biến thành đường tròn không qua $$O$$.
- Đường tròn trực giao với đường tròn nghịch đảo biến thành chính nó.
- Bảo toàn góc (đảo chiều) và bảo toàn tỷ số kép, từ đó bảo toàn độ dài Poincaré.

**Định lý 2.** Cho đường tròn $$(O, R)$$ và điểm $$P$$ khác tâm, không nằm trên đường tròn. Đường tròn $$(O')$$ đi qua $$P$$ trực giao với $$(O)$$ khi và chỉ khi $$(O')$$ đi qua $$P'$$ — ảnh của $$P$$ qua phép nghịch đảo $$(O, R)$$.

**Hệ quả 3.** Quỹ tích tâm các đường tròn trực giao với $$(O)$$ và đi qua $$P$$ chính là trung trực $$PP'$$.

Nhờ Định lý 2, để dựng đường Poincaré qua hai điểm $$M, N$$ không thẳng hàng với tâm của $$\gamma$$, ta lấy $$M'$$ là ảnh nghịch đảo của $$M$$ qua $$\gamma$$ rồi vẽ đường tròn ngoại tiếp $$\triangle MM'N$$.

## Các tiên đề về sự bằng nhau

Để chứng minh trường hợp bằng nhau cạnh–góc–cạnh (c.g.c.) của các tam giác Poincaré, ta dùng hai kết quả về phép $$P$$-đối xứng:

**Định lý 4.** Cho $$(O)$$ trực giao $$(O')$$. Phép nghịch đảo qua $$(O')$$ biến $$(O)$$ thành $$(O)$$ và phần bên trong $$(O)$$ thành chính nó, đồng thời bảo toàn các quan hệ nằm trên, đi qua, nằm giữa và bằng nhau trong mô hình Poincaré. Ta gọi phép biến hình này là *phép $$P$$-đối xứng* với $$(O')$$ (tương tự, phép đối xứng trục qua đường thẳng $$d$$ đi qua $$O$$ cũng là một phép $$P$$-đối xứng).

**Định lý 5 (Xây dựng phép $$P$$-đối xứng).** Với mỗi hai điểm $$A, B$$ trong $$\gamma$$, tồn tại đường Poincaré $$\delta$$ sao cho phép $$P$$-đối xứng qua $$\delta$$ biến $$A$$ thành $$B$$. Giao điểm của đường Poincaré nối $$A, B$$ với $$\delta$$ chính là trung điểm Poincaré của $$AB$$.

**Định lý 8 (Trường hợp bằng nhau c.g.c.).** Cho hai tam giác $$ABC$$ và $$XYZ$$ có $$\angle A = \angle X$$, $$d(AB) = d(XY)$$, $$d(AC) = d(XZ)$$. Khi ấy hai tam giác này bằng nhau: $$d(BC) = d(YZ)$$, $$\angle B = \angle Y$$, $$\angle C = \angle Z$$.

*Chứng minh.* Dùng phép $$P$$-đối xứng đưa $$A$$ và $$X$$ về tâm $$O$$, biến $$\triangle ABC \mapsto \triangle OB'C'$$ và $$\triangle XYZ \mapsto \triangle OY'Z'$$. Nhờ **Bổ đề 9**: với $$r$$ là bán kính của $$\gamma$$ và $$d = d(OB)$$, ta có

$$e^d = (OB, PQ) = \frac{r + OB}{r - OB} \implies OB = r\,\frac{e^d - 1}{e^d + 1},$$

nên $$d(OX) = d(OY) \iff OX = OY$$ theo nghĩa Euclid. Từ đó $$OB' = OY'$$, $$OC' = OZ'$$ và $$\angle B'OC' = \angle Y'OZ'$$. Một phép quay tâm $$O$$ (kết hợp đối xứng trục qua $$O$$ nếu cần) đưa $$\triangle OB'C'$$ trùng khít lên $$\triangle OY'Z'$$, hoàn tất chứng minh.

Cụ thể hơn: hai tam giác bằng nhau trong mô hình Poincaré khi và chỉ khi có hữu hạn phép $$P$$-đối xứng biến tam giác này thành tam giác kia.

**Định lý 10.** Một đường tròn kiểu Poincaré chính là một đường tròn kiểu Euclid nằm trong $$\gamma$$ và ngược lại. Tuy nhiên tâm Poincaré chỉ trùng với tâm Euclid khi nó là $$O$$.

**Hệ quả 11.** Nguyên lý liên tục đường tròn – đường tròn đúng trong mô hình Poincaré.

Tóm lại, chúng ta đã dịch được toàn bộ các tiên đề của hình học hyperbolic thành định lý của hình học Euclid trong mô hình đĩa Poincaré. Điều đó khẳng định: nếu hình học phẳng Euclid không chứa mâu thuẫn thì hình học hyperbolic cũng vậy.

## Tài liệu tham khảo

1. E. T. Bell, *Men of Mathematics: The Lives and Achievements of the Great Mathematicians from Zeno to Poincaré*.
2. David M. Burton, *The History of Mathematics: An Introduction*.
3. M. J. Greenberg, *Euclidean and Non-Euclidean Geometries: Development and History*.
4. Wikipedia tiếng Anh & các nguồn trực tuyến về hình học phi Euclid.
