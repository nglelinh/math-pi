---
layout: pi_article
issue_slug: "tap8-so07-08"
section: "Học cùng Pi"
title: "Thế nào là trọng tâm"
authors: "Nguyễn Hoàng Vũ (Hà Nội)"
pages: "41–49"
lang: vi
permalink: /pi/tap8-so07-08/10-the-nao-la-trong-tam/
---

Ta có thể cân bằng một miếng bìa hình tam giác trên đầu một chiếc bút chì nếu điểm tiếp xúc chính là giao điểm của ba đường trung tuyến. Giao điểm này vẫn được gọi là trọng tâm của tam giác. Trong bài viết này, chúng ta sẽ cùng tìm hiểu về khái niệm trọng tâm, cách xác định trọng tâm cùng một số ứng dụng toán học liên quan.

## 1. Trọng tâm và cân bằng tĩnh học

Ta hãy xét một hệ gồm $$n$$ chất điểm có khối lượng $$m_1, m_2, \dots, m_n$$. Tại một thời điểm, chúng có vector tọa độ lần lượt là $$\vec{r}_1, \vec{r}_2, \dots, \vec{r}_n$$. Trong cơ học, trọng tâm của hệ chất điểm này được định nghĩa là điểm $$G$$ có vector tọa độ:

$$\vec{r}_G = \frac{\sum_{i=1}^n m_i \vec{r}_i}{M}, \qquad (1)$$

với $$M = m_1 + m_2 + \dots + m_n$$.

Chuyển động của hệ này có thể được mô tả dưới dạng kết hợp của hai chuyển động: chuyển động tịnh tiến của trọng tâm và chuyển động quay của các chất điểm trong hệ quanh trọng tâm.

Thứ nhất, theo định luật 2 Newton, với mỗi vật trong hệ ta có phương trình $$m_i \vec{a}_i = \vec{F}_i + \vec{f}_i$$, ở đây $$\vec{a}_i$$ là gia tốc chuyển động của chất điểm thứ $$i$$, $$\vec{F}_i$$ là hợp lực của tất cả các lực bên ngoài hệ còn $$\vec{f}_i$$ là hợp lực của tất cả các lực bên trong hệ tác động lên nó. Lấy đạo hàm hai lần của $$(1)$$ theo thời gian ta được $$M\vec{a}_G = \sum_{i=1}^n m_i\vec{a}_i$$ với $$\vec{a}_G$$ là gia tốc chuyển động của trọng tâm. Do các lực bên trong hệ tồn tại dưới dạng các cặp lực trực đối (theo định luật 3 Newton) nên $$\sum_{i=1}^n \vec{f}_i = \vec{0}$$ và ta có $$M\vec{a}_G = \sum_{i=1}^n \vec{F}_i$$. Tức là định luật 2 Newton hoàn toàn có thể được áp dụng trực tiếp cho cả hệ chất điểm với tổng khối lượng $$M$$ đặt tại $$G$$.

Mặt khác, tổng mômen lực đối với $$G$$ của các trọng lực tác dụng lên các vật $$m_i$$ bằng $$\vec{0}$$, và mỗi cặp lực trực đối bên trong hệ cũng có tổng mômen đối với $$G$$ bằng $$\vec{0}$$. Do đó, chuyển động quay quanh trọng tâm của hệ vật chỉ phụ thuộc vào các mômen lực của các ngoại lực còn lại (trừ trọng lực).

Từ những nhận xét trên ta thấy hệ vật sẽ cân bằng (không tịnh tiến cũng như không quay) khi:
- Tổng các ngoại lực tác dụng lên hệ cân bằng với tổng trọng lực của hệ;
- Tổng các mômen lực của các ngoại lực đối với $$G$$ bằng $$\vec{0}$$.

Trong trường hợp vật cân bằng chỉ có một điểm tựa, phản lực $$\vec{N}$$ tác dụng lên vật tại điểm tiếp xúc phải cùng phương, ngược chiều với trọng lực $$\vec{P}$$, đồng thời điểm tiếp xúc và $$G$$ phải cùng nằm trên một đường thẳng đứng.

## 2. Một số phương pháp xác định trọng tâm

### 2.1. Trọng tâm và tâm đối xứng

Với những hình có tâm đối xứng, ta có thể coi chúng như những tập hợp vô hạn các cặp điểm có cùng một trung điểm chính là tâm đối xứng. Do đó, theo công thức $$(1)$$, tâm đối xứng chính là trọng tâm của các hình dạng này, ví dụ:
- Trọng tâm của một đoạn thẳng là trung điểm của nó.
- Đường tròn hay hình tròn đều có trọng tâm chính là tâm của chúng.
- Hình bình hành có trọng tâm là giao điểm của hai đường chéo.
- Trọng tâm của một mặt cầu hoặc hình cầu đặc là tâm của nó.
- Trọng tâm của hình hộp chữ nhật chính là giao của các đường chéo chính.

### 2.2. Định luật đòn bẩy

Với những trường hợp phức tạp hơn, ta có thể chia đối tượng hình học thành các phần có trọng tâm đã biết rồi xác định trọng tâm của cả hệ nhờ **định luật đòn bẩy**:

> Giả sử hai vật khối lượng $$M$$ và $$m$$ được đặt trên một đòn bẩy (một thanh ngang không khối lượng được đặt trên một điểm tựa). Khoảng cách từ $$M$$ và $$m$$ đến điểm tựa lần lượt là $$D$$ và $$d$$. Hệ sẽ cân bằng khi và chỉ khi:
> $$M \cdot D = m \cdot d.$$

Điểm tựa để hệ cân bằng chính là trọng tâm $$G$$ của hệ hai vật.

Xét trường hợp một hình vuông bị cắt đi một phần tư (Hình 4). Hình vuông ban đầu có trọng tâm là giao điểm $$G$$ của hai đường chéo; phần bị cắt đi có trọng tâm $$K$$. Do phần còn lại có diện tích gấp $$3$$ phần bị cắt đi nên trọng tâm $$K'$$ của nó nằm trên đường thẳng $$GK$$, khác phía với $$K$$ đối với $$G$$ và có $$GK' = \frac{1}{3}GK$$.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-10-lever-archimedes.svg" alt="Định luật đòn bẩy, hình vuông cắt 1/4 và chứng minh Archimedes cho trọng tâm tam giác">
  <figcaption>Hình 3–5: Định luật đòn bẩy, xác định trọng tâm hình vuông cắt 1/4 và chứng minh của Archimedes cho trọng tâm tam giác.</figcaption>
</figure>

Mở rộng cho hệ nhiều vật: nếu hệ $$n$$ vật có trọng tâm $$G_n$$ và ta thêm vật thứ $$n + 1$$ khối lượng $$m_{n+1}$$, trọng tâm mới $$G_{n+1}$$ thỏa mãn

$$m_{n+1}(\vec{r}_{n+1} - \vec{r}_{G_{n+1}}) = (m_1 + m_2 + \dots + m_n)(\vec{r}_{G_{n+1}} - \vec{r}_{G_n}),$$

tức là có thể thay cả $$n$$ vật ban đầu bằng một vật tương đương đặt tại $$G_n$$ có khối lượng bằng tổng $$n$$ vật ban đầu.

Định luật đòn bẩy đã được **Archimedes** sử dụng trong cuốn *Về sự cân bằng của các mặt phẳng* để chứng minh rằng giao điểm của ba đường trung tuyến của tam giác chính là trọng tâm cơ học của nó (Hình 5). Giả sử phản chứng rằng trọng tâm cơ học $$H$$ của tam giác $$ABC$$ không nằm trên trung tuyến $$AD$$. Kẻ qua $$H$$ đường song song $$BC$$ cắt $$AD$$ tại $$I$$. Chia đôi liên tiếp $$BC$$ cho đến khi thu được đoạn $$DE < HI$$, rồi chia $$BD, DC$$ thành các đoạn bằng $$DE$$ và kẻ các đường song song $$AD$$ để tạo các hình bình hành có trọng tâm đều nằm trên $$AD$$, nên trọng tâm $$O$$ của phần hợp các hình bình hành nằm trên $$AD$$. Đặt $$n = \frac{DC}{DE}$$, ta có tỷ số diện tích $$\triangle ABC$$ với tổng diện tích các tam giác nhỏ bằng $$CA : AN$$. Vì $$DE < HI$$ nên $$CA : AN > VO : OH$$ (với $$V$$ là giao của đường qua $$C$$ song song $$AD$$ với $$OH$$). Lấy $$X$$ trên tia $$OV$$ sao cho $$CA : AN = XO : OH$$ thì theo định luật đòn bẩy $$X$$ phải là trọng tâm của hệ các tam giác nhỏ, mâu thuẫn vì toàn bộ các tam giác nhỏ nằm cùng một phía với đường qua $$X$$ song song $$AD$$. Do đó $$H \in AD$$; tương tự với hai trung tuyến còn lại, suy ra trọng tâm cơ học trùng với giao điểm ba đường trung tuyến.

### 2.3. Lát cắt và các khối trong không gian ba chiều

Với hình trụ, cắt bởi các mặt phẳng vuông góc trục chính cho các hình tròn bằng nhau có tâm trên trục, nên trọng tâm hình trụ là trung điểm $$G$$ của đoạn nối tâm hai đáy. Với hình nón, cắt bởi các mặt phẳng chứa trục cho các tam giác cân bằng nhau có chung trọng tâm cách đỉnh một khoảng bằng $$\frac{2}{3}$$ chiều cao (chú ý: với hình nón đặc 3 chiều, trọng tâm khối nón cách đỉnh $$\frac{3}{4}$$ chiều cao).

Archimedes cũng kết hợp lát cắt với định luật đòn bẩy để tính thể tích hình cầu không cần tích phân (Hình 8). Lồng hình cầu bán kính $$R$$ vào hình trụ bán kính đáy $$2R$$ và chiều cao $$AC = 2R$$, cùng một hình nón có đáy là một đáy hình trụ và đỉnh là tâm $$A$$ của đáy kia.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-10-sphere-volume.svg" alt="Chứng minh của Archimedes tính thể tích hình cầu sử dụng định luật đòn bẩy">
  <figcaption>Hình 8: Mặt cắt ngang của hình trụ, hình cầu và hình nón trong phép chứng minh thể tích hình cầu của Archimedes.</figcaption>
</figure>

Tại điểm $$R$$ trên trục $$AC$$, mặt phẳng vuông góc $$AC$$ cắt hình cầu, hình nón, hình trụ theo các hình tròn bán kính $$RQ, RP, RM$$. Ta có:

$$\frac{AC}{RA} = \frac{AC^2}{RA \cdot AC} = \frac{AC^2}{QA^2} = \frac{AC^2}{AR^2 + QR^2} = \frac{MR^2}{PR^2 + QR^2}.$$

Do đó, với $$H$$ là điểm đối xứng với $$C$$ qua $$A$$ ($$AH = AC$$):

$$MR^2 \cdot RA = (PR^2 + QR^2) \cdot AH.$$

Vì diện tích các thiết diện tròn tỷ lệ với bình phương bán kính, nếu dời toàn bộ lát cắt hình cầu và hình nón về điểm $$H$$ còn giữ nguyên hình trụ thì hệ cân bằng tại $$A$$:

$$(m_{\text{nón}} + m_{\text{cầu}}) \cdot AH = m_{\text{trụ}} \cdot \left(\frac{1}{2}AC\right) \implies V_{\text{nón}} + V_{\text{cầu}} = \frac{1}{2}V_{\text{trụ}}.$$

Với diện tích đáy hình trụ $$S = \pi(2R)^2$$ và $$AC = 2R$$, ta có $$V_{\text{nón}} = \frac{1}{3}S \cdot AC$$, $$V_{\text{trụ}} = S \cdot AC$$, suy ra:

$$V_{\text{cầu}} = \frac{1}{2}S \cdot AC - \frac{1}{3}S \cdot AC = \frac{1}{6}S \cdot AC = \frac{4}{3}\pi R^3.$$

### Xác định trọng tâm bằng tích phân

Dạng liên tục một chiều của $$(1)$$ là $$x_G = \frac{1}{M}\int_a^b \rho x\,dx$$, với $$\rho$$ là hàm mật độ trên đoạn $$[a, b]$$. Với các hình phẳng, khối ba chiều, đường cong và mặt cong phức tạp hơn, ta sử dụng tích phân bội hai, bội ba, tích phân đường và tích phân mặt.

### Bài tập (Phần 2)

1. a) Cho tam giác $$ABC$$. Trên các cạnh $$AB$$ và $$AC$$ lần lượt lấy $$D$$ và $$E$$ sao cho $$DE \parallel BC$$ và $$\frac{AD}{AB} = k$$. Hãy xác định trọng tâm của hình thang $$DBCE$$.
   b) Hãy tìm trọng tâm của hình thang cân có độ dài hai đáy lần lượt là $$a$$ và $$b$$ ($$a < b$$) và độ dài cạnh bên là $$d$$.
2. a) Hãy xác định trọng tâm của miếng bìa hình chữ L (kích thước cao $$9\text{ cm}$$, đáy dưới $$10\text{ cm}$$, phần khuyết rộng $$6\text{ cm}$$, nhánh dưới cao $$2\text{ cm}$$, xem hình vẽ).
   b) Hãy tìm trọng tâm của phần hình lưỡi liềm được tô màu tạo bởi hai đường tròn tâm $$A$$ và tâm $$B$$ có bán kính bằng nhau, đường tròn tâm $$B$$ đi qua $$A$$.
3. Trên ba cạnh kế tiếp nhau của một lục giác đều, dựng thêm các tam giác đều ra phía ngoài. Hãy tìm trọng tâm của hình này.
4. Cho hình tứ diện $$ABCD$$. Tam giác $$BCD$$ có trọng tâm là $$M$$.
   a) Cắt tứ diện bằng một mặt phẳng song song với $$(BCD)$$ được tam giác $$B'C'D'$$. Chứng minh rằng trọng tâm tam giác này luôn nằm trên $$AM$$.
   b) Lấy điểm $$K$$ di chuyển trên $$CD$$. Tìm quỹ tích các trọng tâm của tam giác $$ABK$$.
   c) Từ hai câu trên, hãy chỉ ra vị trí trọng tâm của hình tứ diện.
5. a) Từ kết quả câu 4, hãy nêu cách tìm trọng tâm của hình chóp có đáy là một đa giác $$n$$ cạnh.
   b) Hãy nêu cách xác định trọng tâm của hình chóp cụt và hình nón cụt.
6. Cho một hình cầu và khoét khỏi nó một hình cầu có đường kính chính là một bán kính của hình cầu ban đầu. Hãy tìm trọng tâm phần còn lại.

## 3. Định lý Pappus – Guldin

Định lý Pappus – Guldin bao gồm hai công thức để tính diện tích bề mặt và thể tích của các vật thể tròn xoay:
- Cho một đường cong $$C$$ độ dài $$L$$ với trọng tâm tại $$G$$ và một trục quay đồng phẳng, không cắt đường cong. Khi quay $$C$$ quanh trục quay thì diện tích bề mặt của mặt tròn xoay được tạo thành là $$A = L \cdot d$$, với $$d$$ là độ dài cung tròn mà $$G$$ đã di chuyển trong quá trình quay.
- Cho một hình phẳng diện tích $$A$$, trọng tâm tại $$G$$ quay quanh một trục quay đồng phẳng và không cắt nó. Thể tích khối tròn xoay được tạo thành là $$V = A \cdot d$$, với $$d$$ là độ dài cung tròn mà $$G$$ đã di chuyển.

Ví dụ với hình trụ chiều cao $$h$$, bán kính đáy $$r$$:
- Quay đoạn thẳng dài $$h$$ song song và cách trục một khoảng $$r$$: trọng tâm di chuyển quãng đường $$2\pi r$$, nên diện tích mặt trụ là $$A = 2\pi r h$$.
- Quay hình chữ nhật kích thước $$r \times h$$ quanh cạnh $$h$$: trọng tâm cách trục $$\frac{r}{2}$$, di chuyển quãng đường $$\pi r$$, nên thể tích hình trụ là $$V = (rh)(\pi r) = \pi r^2 h$$.

### Bài tập (Phần 3)

7. Hãy dùng định lý Pappus – Guldin cho diện tích bề mặt khối tròn xoay để tìm:
   a) diện tích xung quanh của hình nón;
   b) trọng tâm của cung bán nguyệt biết diện tích xung quanh của hình cầu bán kính $$r$$ là $$4\pi r^2$$.
8. Hãy dùng định lý Pappus – Guldin cho thể tích khối tròn xoay để tìm:
   a) thể tích hình nón;
   b) trọng tâm của miền có hình bán nguyệt biết thể tích hình cầu bán kính $$r$$ là $$\frac{4}{3}\pi r^3$$.
9. Khối torus (xuyến) là hình thu được bằng cách quay một hình tròn bán kính $$r$$ quanh một trục đồng phẳng không cắt nó, với khoảng cách từ tâm đường tròn đến trục quay là $$R$$. Hãy dùng các định lý Pappus – Guldin để chỉ ra rằng nó có diện tích xung quanh là $$A = 4\pi^2 Rr$$ và thể tích là $$V = 2\pi^2 R r^2$$.
10. Dùng kết quả từ các bài trước để tìm trọng tâm của hình vòm (chữ nhật đáy $$11\text{ m}$$, cạnh bên $$9\text{ m}$$ gắn phía trên một hình bán nguyệt).
11. a) Tìm trọng tâm của hình tròn bị khoét đi một hình tròn tiếp xúc trong có bán kính bằng một nửa bán kính hình tròn ban đầu theo hai cách: dùng định luật đòn bẩy hoặc định lý Pappus – Guldin (với công thức thể tích khối torus).
    b) Hình *arbelos* ("lưỡi dao của thợ giày") được tạo thành từ việc khoét hai hình bán nguyệt đường kính $$r$$ và $$1 - r$$ khỏi một hình bán nguyệt đường kính $$1$$. Hãy xác định trọng tâm của hình arbelos theo hai cách.

<figure class="pi-figure">
  <img src="/public/pi/tap8-so07-08/figures/fig-10-exercises.svg" alt="Hình minh họa các bài tập 2a, 10, 11a và 11b">
  <figcaption>Hình vẽ minh họa cho các Bài tập 2a, 10, 11a và 11b (hình arbelos).</figcaption>
</figure>

## 4. Lời kết

Sử dụng đòn bẩy và trọng tâm trong chứng minh hình học là một nội dung thú vị giúp học sinh liên kết các kiến thức vật lý với toán học. Tác giả hy vọng rằng bài viết này có thể giúp ích cho việc dạy và học toán ở các chủ đề có liên quan.

## Tài liệu tham khảo

1. Archimedes (1897). *The Works of Archimedes*. Cambridge University Press.
2. Koch, A. (2008). *Archimedes, the Center of Gravity, and the First Law of Mechanics*. Apeiron Montreal.
3. Morin, D. (2008). *Introduction to Classical Mechanics*. Cambridge University Press.
