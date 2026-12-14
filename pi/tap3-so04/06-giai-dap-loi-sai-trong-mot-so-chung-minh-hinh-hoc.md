---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "giai-dap-loi-sai-trong-mot-so-chung-minh-hinh-hoc"
section: "Giải toán cùng bạn"
title: "Giải đáp lỗi sai trong một số chứng minh hình học"
author: "Hà Minh Thơ"
pages: "33-35"
lang: vi
permalink: /pi/tap3-so04/giai-dap-loi-sai-trong-mot-so-chung-minh-hinh-hoc/
---

*LTS. Như đã hẹn, trong bài viết “Những lỗi sai trong các chứng minh hình học” (Tạp chí Pi tập 3, số 1, tháng 1.2019), dưới đây, Pi sẽ giải đáp những lỗi sai trong các chứng minh hình học, được đề cập trong bài viết vừa nêu. Nhằm tạo điều kiện thuận lợi cho bạn đọc trong việc theo dõi, trong bài viết dưới đây, Pi sẽ nhắc lại các chứng minh đó, trước khi chỉ ra các lỗi sai.*

*Biên soạn: Hà Minh Thơ (dựa theo tư liệu trong Tạp chí Kvant, năm 1984)*

---

## 1. Chứng minh “tổng các góc trong của một tam giác bằng $$180^\circ$$”, không sử dụng tiên đề song song

Phân chia tam giác $$ABC$$ tùy ý thành hai tam giác (xem Hình 1).

![Hình 1](/public/pi/tap3-so04/figures/loi-sai-hinh-1.svg)

Ký hiệu $$x$$ là tổng các góc trong của một tam giác, mà hiện ta chưa biết bằng bao nhiêu. Khi đó

$$\angle 1 + \angle 2 + \angle 6 = x \quad \text{và} \quad \angle 3 + \angle 4 + \angle 5 = x.$$

Cộng hai đẳng thức trên, ta được:

$$\angle 1 + \angle 2 + \angle 3 + \angle 4 + \angle 5 + \angle 6 = 2x.$$

Mà $$\angle 5 + \angle 6 = 180^\circ$$, còn $$\angle 1 + \angle 2 + \angle 3 + \angle 4$$ là tổng các góc trong của tam giác $$ABC$$, nghĩa là bằng $$x$$, nên ta có:

$$x + 180^\circ = 2x;$$

từ đó, $$x = 180^\circ$$.

**Lỗi sai:**

Mệnh đề, được chứng minh trên đây, cần được hiểu một cách cặn kẽ là: “Tổng các góc trong của một tam giác *bất kì* là một hằng số, và hằng số ấy bằng $$180^\circ$$”. Như thế, để chứng minh mệnh đề đã phát biểu, ta cần chứng minh hai điều:

– Điều thứ nhất: Tổng các góc trong của một tam giác bất kì là một hằng số;

– Điều thứ hai: Hằng số nói trên bằng $$180^\circ$$.

Trong chứng minh nêu trên, ta đã *thừa nhận điều cần chứng minh thứ nhất* (khi gọi $$x$$ là tổng các góc trong của một tam giác bất kì), và sử dụng điều ấy làm giả thiết để chứng minh điều cần chứng minh thứ hai. Đây chính là lỗi sai trong chứng minh trên.

Việc thừa nhận vừa nêu trên tương đương với việc thừa nhận tiên đề song song. Thật vậy, trong hình học Lobachevsky, là bộ môn hình học mà ở đó tiên đề song song không được thỏa mãn, tổng các góc trong của một tam giác bất kì nhỏ hơn $$180^\circ$$, và hiệu giữa $$180^\circ$$ và tổng các góc trong của một tam giác tỉ lệ thuận với diện tích của tam giác ấy.

---

## 2. Chứng minh “Hình chữ nhật, nội tiếp một hình vuông, cũng là một hình vuông”

Xét hình vuông $$ABCD$$; giả sử $$KLMN$$ là một hình chữ nhật, nội tiếp hình vuông đó (xem Hình 2).

![Hình 2 và Hình 3](/public/pi/tap3-so04/figures/loi-sai-hinh-2-3.svg)

Gọi $$O$$ là tâm của hình vuông $$ABCD$$. Hạ các đoạn vuông góc $$KP \perp AD$$ và $$NQ \perp CD$$. Các đoạn vuông góc đó có độ dài bằng độ dài cạnh của hình vuông, và vì thế, chúng có độ dài bằng nhau. Các đoạn thẳng $$KM$$ và $$LN$$ cũng có độ dài bằng nhau, vì chúng là các đường chéo của hình chữ nhật $$KLMN$$. Suy ra, các tam giác vuông $$KPM$$ và $$NQL$$ bằng nhau, theo trường hợp cạnh huyền – cạnh góc vuông. Do đó, $$\angle KMP = \angle NLQ$$.

Xét tứ giác $$OLDM$$. Vì $$\angle OMP = \angle OLQ$$ nên tổng các góc $$OLD$$ và $$OMD$$ bằng $$180^\circ$$. Suy ra, tổng hai góc đối diện khác của tứ giác $$OLDM$$ cũng bằng $$180^\circ$$, nghĩa là

$$\angle MOL + \angle MDL = 180^\circ.$$

Nhưng $$\angle MDL = 90^\circ$$, nên $$\angle MOL$$ cũng là một góc vuông. Suy ra, $$KLMN$$ là một hình chữ nhật có hai đường chéo vuông góc với nhau, tức là một hình vuông.

**Lỗi sai:** Hãy lặp lại chứng minh trên cho cấu trúc hình ở Hình 3; từ đó, bạn sẽ thấy lỗi sai trong chứng minh trên là gì (trong cấu trúc hình của Hình 3, đỉnh $$M$$ không còn nằm ở bên trái chân đường vuông góc $$P$$, hoặc hai góc không còn bù nhau như đã lập luận khi đổi vị trí các đỉnh trên các cạnh).

---

## 3. Chứng minh “Đường vuông góc và đường xiên đối với cùng một đường thẳng không cắt nhau”

Xét đường xiên $$AP$$ và đường vuông góc $$BQ$$ đối với đoạn thẳng $$AB$$ (Hình 4).

![Hình 4](/public/pi/tap3-so04/figures/loi-sai-hinh-4.svg)

Gọi $$C$$ là trung điểm đoạn thẳng $$AB$$. Trên các tia $$AP$$ và $$BQ$$, tương ứng lấy các điểm $$A_1$$ và $$B_1$$ sao cho các đoạn thẳng $$AA_1$$ và $$BB_1$$ có độ dài bằng độ dài đoạn $$AC = BC$$. Ta sẽ chứng minh rằng, các tia $$AP$$ và $$BQ$$ không cắt nhau tại điểm nằm trên các đoạn thẳng $$AA_1$$ và $$BB_1$$.

Thật vậy, nếu như tồn tại giao điểm $$K$$ thì sẽ có tam giác $$AKB$$, với

$$AK \le AA_1 \quad \text{và} \quad BK \le BB_1;$$

suy ra

$$AK + KB \le AA_1 + BB_1 = AB.$$

Bất đẳng thức vừa nhận được mâu thuẫn với định lý “Trong một tam giác, tổng độ dài của hai cạnh bất kỳ lớn hơn độ dài cạnh còn lại”. Nối hai điểm $$A_1, B_1$$ với nhau, và lặp lại việc dựng điểm nêu trên. Ta sẽ thu được các điểm $$A_2$$ và $$B_2$$, với $$A_1A_2 = A_1C_1 = C_1B_1 = B_1B_2$$. Giống như trên, ta chứng minh được các tia $$AP$$ và $$BQ$$ không cắt nhau tại điểm nằm trên các đoạn thẳng $$A_1A_2$$ và $$B_1B_2$$. Từ đó, $$A_2$$ và $$B_2$$ là các điểm phân biệt, và quá trình dựng điểm có thể tiếp tục mãi mãi. Suy ra, các tia $$AP$$ và $$BQ$$ không cắt nhau.

**Lỗi sai:**

Với việc phân chia tia $$AP$$ thành các đoạn thẳng $$A_iA_{i+1}$$, và tia $$BQ$$ thành các đoạn thẳng $$B_iB_{i+1}$$ (coi $$A = A_0$$ và $$B = B_0$$), như ở chứng minh trên, để chứng minh $$AP$$ và $$BQ$$ không cắt nhau, ta cần chứng minh với mọi $$i, j \in \mathbb{N}$$, $$A_iA_{i+1}$$ và $$B_jB_{j+1}$$ không cắt nhau. Tuy nhiên, ở chứng minh trên, ta mới chỉ chứng minh được điều đó trong trường hợp $$i = j$$; trường hợp $$i \ne j$$ hoàn toàn chưa được xét tới.

---

## 4. Chứng minh “tất cả các đường tròn đều có cùng chu vi”

![Hình 5](/public/pi/tap3-so04/figures/loi-sai-hinh-5.svg)

Đường tròn lớn ở Hình 5 thực hiện đúng một vòng quay, khi lăn từ điểm $$A$$ đến điểm $$B$$. Suy ra, khoảng cách $$AB$$ bằng chu vi đường tròn lớn. Đường tròn nhỏ nằm trong đường tròn lớn cũng thực hiện đúng một vòng quay, khi lăn từ điểm $$C$$ đến điểm $$D$$. Suy ra, $$CD$$ bằng chu vi đường tròn nhỏ. Vì các đoạn thẳng $$AB$$ và $$CD$$, hiển nhiên, có độ dài bằng nhau, nên cả hai đường tròn có cùng chu vi.

**Lỗi sai:**

Nếu như đường tròn lớn lăn và không trượt trong quá trình lăn thì đường tròn nhỏ bắt buộc phải vừa lăn, vừa trượt. Vì thế, độ dài đoạn thẳng $$CD$$ không bằng chu vi của đường tròn nhỏ.

---

## 5. Chứng minh “chu vi đường tròn bằng hai lần đường kính của nó”

Dựng nửa đường tròn đường kính $$AB$$ (Hình 6).

![Hình 6 và Hình 7](/public/pi/tap3-so04/figures/loi-sai-hinh-6-7.svg)

Chia đoạn thẳng $$AB$$ thành hai phần bằng nhau bởi điểm $$C$$, rồi dựng trên các đoạn thẳng $$AC$$ và $$CB$$ hai nửa đường tròn, nằm ở hai nửa mặt phẳng đối nhau, bờ $$AB$$. Mỗi nửa đường tròn dựng được có đường kính bằng một nửa đường kính của nửa đường tròn ban đầu. Vì thế, chu vi của chúng bằng một nửa chu vi của nửa đường tròn ban đầu. Suy ra, độ dài của đường lượn sóng, được đánh dấu bởi 1 trong Hình 6, bằng chu vi của nửa đường tròn ban đầu.

Bây giờ, chia mỗi đoạn thẳng $$AC$$ và $$CB$$ thành hai phần bằng nhau, rồi dựng đường lượn sóng 2. Độ dài của đường lượn sóng này cũng bằng chu vi của nửa đường tròn ban đầu. Tiếp tục quá trình trên, ta sẽ nhận được ở mỗi bước một đường lượn sóng, có độ dài bằng độ dài đường lượn sóng dựng được ở bước ngay trước. Khoảng cách từ các điểm nằm trên mỗi đường lượn sóng đến đường thẳng $$AB$$ không vượt quá bán kính của các nửa đường tròn tạo nên đường lượn sóng ấy, nghĩa là, tiến đến $$0$$.

Suy ra, dãy các đường lượn sóng tiến đến đoạn thẳng $$AB$$. Vì độ dài của mỗi đường lượn sóng thuộc dãy đều bằng chu vi của nửa đường tròn ban đầu, nên độ dài của đoạn thẳng $$AB$$ cũng phải bằng như thế. Do đó, chu vi của đường tròn bằng hai lần đường kính của nó.

**Lỗi sai:**

Từ “dãy các đường lượn sóng tiến đến đoạn thẳng $$AB$$” không thể suy ra “dãy các độ dài của các đường lượn sóng tiến đến độ dài của đoạn thẳng $$AB$$”.

---

## 6. Chứng minh “diện tích của mặt cầu bán kính $$R$$ bằng $$\pi^2 R^2$$”

Xét nửa mặt cầu với cực $$O$$ và chia đường xích đạo của nó thành $$n$$ phần bằng nhau (Hình 7). Diện tích của nửa mặt cầu gấp $$n$$ lần diện tích của mỗi tam giác cầu nhỏ, được biểu thị ở Hình 7.

Xét một tam giác cầu nhỏ. Cạnh đáy của nó bằng $$2\pi R / n$$, và độ dài đường cao tiến đến $$\pi R / 2$$, khi $$n \to +\infty$$. Suy ra, diện tích của nó tiến đến $$\pi^2 R^2 / (2n)$$. Vì thế, diện tích của nửa mặt cầu bằng

$$n \cdot \frac{\pi^2 R^2}{2n} = \frac{\pi^2 R^2}{2},$$

và do đó, diện tích của mặt cầu bằng $$\pi^2 R^2$$.

**Lỗi sai:**

Trong chứng minh trên, ta đã ngầm thừa nhận rằng, mỗi tam giác cầu nhỏ đều có thể được trải phẳng (thể hiện qua việc ta đã dùng công thức tính diện tích của tam giác trong mặt phẳng để tính diện tích của mỗi tam giác cầu nhỏ). Tuy nhiên, trên thực tế, không thể trải phẳng bất cứ một tam giác cầu nào. Trong trường hợp tam giác cầu nhỏ ở chứng minh trên, điều vừa nêu được suy ra từ việc mỗi tam giác cầu nhỏ đều có hai góc vuông, trong khi không có tam giác nào trong mặt phẳng có thể có tính chất ấy.
