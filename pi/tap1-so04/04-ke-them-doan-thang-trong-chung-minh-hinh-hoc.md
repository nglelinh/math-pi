---
layout: pi_article
issue_slug: "tap1-so04"
volume: 1
issue: 4
year: 2017
slug: "04-ke-them-doan-thang-trong-chung-minh-hinh-hoc"
section: "Giải toán cùng bạn"
title: "Kẻ thêm đoạn thẳng trong chứng minh hình học"
author: "Vũ Hữu Bình"
pages: "13–16"
lang: vi
permalink: /pi/tap1-so04/04-ke-them-doan-thang-trong-chung-minh-hinh-hoc/
---

*Một đường nét được kẻ thêm*
*Biết bao quan hệ hiện lên rõ ràng*

Nhiều bài toán hình học đòi hỏi phải lấy thêm những điểm mới, vẽ thêm những đường mới (nói một cách khái quát là dựng thêm những hình mới), nhằm mục đích tạo ra các liên kết cần thiết giữa các yếu tố đã cho trong hình. Đôi khi, chỉ với một đoạn thẳng được vẽ thêm mà bài toán sẽ trở nên “sáng sủa” hơn rất nhiều. Không có một “lí thuyết” chung nào cho việc dựng thêm những hình mới cần thiết cho việc giải một bài toán hình học. Mỗi hình mới được dựng thêm để giải một bài toán hình học thể hiện một nét sáng tạo của người giải bài.

Trong bài viết này, thông qua việc phân tích các tình huống cụ thể, chúng ta sẽ cùng làm quen với việc kẻ thêm các đoạn thẳng để giải các bài toán hình học phẳng, trong phạm vi chương trình Hình học cấp Trung học cơ sở hiện hành. Đoạn thẳng cần được kẻ thêm có thể là một đường nối hai điểm đã có trong hình, là đường trung tuyến, đường phân giác hay đường cao của một tam giác, cũng có thể là một đoạn thẳng có độ dài bằng độ dài của một đoạn thẳng đã có, ...

**Bài 1.** Cho tam giác $$ABC$$ có $$\angle A = 105^\circ$$, $$\angle C = 30^\circ$$, đường trung tuyến $$BM$$ cắt đường phân giác $$CD$$ tại $$I$$. Chứng minh rằng $$IB = IC$$.

**Phân tích và giải.** Yêu cầu chứng minh $$IB = IC$$ tương đương với yêu cầu chứng minh tam giác $$BIC$$ cân tại $$I$$. Với chú ý rằng các dữ liệu cho trong giả thiết của bài ra là số đo của các góc, có thể nghĩ tới việc chứng minh tam giác $$BIC$$ cân tại $$I$$ thông qua việc tính góc $$\angle B_1$$ (xem Hình 1).

![Hình 1: Bài 1](/public/pi/tap1-so04/figures/fig-04-hinh-1.svg)

Theo hướng này, ta nghĩ tới việc dựng thêm các đường mới để kết nối góc $$\angle B_1$$ với các góc đã biết số đo.

Với chú ý

$$\angle B_1 = 180^\circ - (\angle A_1 + \angle C_1) = 45^\circ$$

và $$AM = MC$$, ta kẻ $$AH \perp BC$$ và kẻ đoạn thẳng $$HM$$, làm xuất hiện tam giác vuông cân $$AHB$$ và tam giác đều $$AHM$$, nhằm tạo ra tam giác cân $$BHM$$ có góc $$\angle B_1$$ là góc đáy.

Với việc kẻ thêm các đường mới như trên, ta sẽ có $$\angle BHM = 90^\circ + 60^\circ = 150^\circ$$. Suy ra

$$\angle B_1 = \frac{1}{2}(180^\circ - 150^\circ) = 15^\circ.$$

Mà $$\angle C_1 = \frac{1}{2}\angle C = 15^\circ$$ nên suy ra tam giác $$BIC$$ cân tại $$I$$. Vì thế $$IB = IC$$.

**Bài 2.** Cho tam giác đều $$ABC$$. Trên tia đối của tia $$CB$$, lấy điểm $$D$$ sao cho $$\angle CAD = 15^\circ$$. Đường vuông góc với $$BC$$ tại $$C$$ cắt $$AD$$ ở $$E$$. Tia phân giác của góc $$B$$ cắt $$AD$$ ở $$K$$. Chứng minh rằng $$AK = ED$$.

**Phân tích và giải.** (Xem Hình 2)

![Hình 2: Bài 2](/public/pi/tap1-so04/figures/fig-04-hinh-2.svg)

Ta phát hiện hai tam giác cân trong hình vẽ:

– Tam giác $$DCE$$ vuông cân tại $$C$$ vì

$$\angle D = \angle ACB - \angle CAD = 60^\circ - 15^\circ = 45^\circ.$$

– Tam giác $$ABK$$ cân tại $$B$$ vì

$$\angle BAK = 60^\circ + 15^\circ = 75^\circ$$

và

$$\angle BKA = 180^\circ - \angle ABK - \angle BAK = 180^\circ - 30^\circ - 75^\circ = 75^\circ.$$

Với phát hiện đó, ta *kẻ $$BH$$ và $$CI$$ vuông góc với $$AD$$*. Xuất hiện quan hệ $$AH = \frac{1}{2}AK$$ và $$CI = IE = ID = \frac{1}{2}ED$$. Chỉ cần chứng minh $$AH = CI$$.

Dễ dàng chứng minh điều đó, vì $$\Delta ABH = \Delta ACI$$ (cạnh huyền – góc nhọn).

Từ đó $$AH = CI$$, suy ra $$AK = ED$$.

**Bài 3.** Cho tam giác $$ABC$$ vuông cân tại $$A$$, các điểm $$D$$ và $$E$$ thuộc cạnh $$BC$$ sao cho $$\angle DAE = 45^\circ$$ ($$D$$ nằm giữa $$B$$ và $$E$$). Chứng minh rằng $$BD^2 + CE^2 = DE^2$$.

**Phân tích và giải.** Ta sẽ tạo ra một tam giác vuông có ba cạnh bằng $$BD, CE, DE$$ (xem Hình 3).

*Kẻ $$CK \perp BC$$ và lấy $$CK = BD$$ ($$K$$ và $$A$$ cùng phía đối với $$BC$$).* Chỉ cần chứng minh $$KE = DE$$.

Ta có:

$$\angle C_2 = 90^\circ - \angle C_1 = 90^\circ - 45^\circ = \angle B$$

$$CK = BD \quad \text{(theo cách dựng)}$$

$$AC = AB \quad \text{(theo giả thiết)}.$$

Do đó $$\Delta ACK = \Delta ABD$$ (c.g.c).

Suy ra $$AK = AD$$ và $$\angle A_4 = \angle A_1$$.

Ta lại có $$\angle A_2 = 45^\circ$$ (giả thiết) nên $$\angle A_1 + \angle A_3 = 45^\circ$$.

Suy ra $$\angle EAK = \angle A_4 + \angle A_3 = 45^\circ = \angle EAD$$.

![Hình 3: Bài 3](/public/pi/tap1-so04/figures/fig-04-hinh-3.svg)

Do đó $$\Delta EAK = \Delta EAD$$ (c.g.c).

Suy ra $$KE = DE$$. Từ đây, hiển nhiên ta có điều phải chứng minh.

**Bài 4.** Cho tam giác $$ABC$$ vuông cân tại $$A$$. Điểm $$D$$ thuộc cạnh $$AB$$, điểm $$E$$ thuộc cạnh $$AC$$ sao cho $$AE = BD$$. Qua $$A$$ kẻ đường vuông góc với $$DE$$, cắt $$BC$$ ở $$K$$. Chứng minh rằng $$DE = AK$$.

**Phân tích và giải.** Xét $$AK$$ là cạnh của tam giác $$AKC$$, ta sẽ tạo ra tam giác bằng tam giác $$AKC$$ và có một cạnh là $$DE$$.

*Trên tia đối của tia $$AB$$, lấy điểm $$I$$ sao cho $$AI = AE = BD$$* (xem Hình 4).

Ta có:

$$DI = AD + AI = AD + BD = AB = AC$$

$$\angle D_1 = \angle A_1 \quad \text{(cùng phụ } \angle A_2\text{)}$$

$$\angle I = 45^\circ = \angle C.$$

![Hình 4: Bài 4](/public/pi/tap1-so04/figures/fig-04-hinh-4.svg)

Do đó $$\Delta DEI = \Delta AKC$$ (c.g.c).

Suy ra $$DE = AK$$.

**Bài 5.** Cho tam giác $$ABC$$ có $$\angle B = 2\angle C$$, $$AB = 4\text{ cm}$$, $$BC = 5\text{ cm}$$. Tính độ dài $$AC$$.

**Giải.** *Trên tia đối của tia $$BA$$, lấy điểm $$E$$ sao cho $$BE = BC = 5\text{ cm}$$* (xem Hình 5).

![Hình 5: Bài 5](/public/pi/tap1-so04/figures/fig-04-hinh-5.svg)

Đặt $$\angle E = \angle C_2 = \alpha$$, ta có

$$\angle B_1 = \angle E + \angle C_2 = 2\alpha.$$

Lại có $$\angle B_1 = 2\angle C_1$$ (giả thiết) nên $$\angle C_1 = \alpha$$.

Suy ra $$\angle ACE = 2\alpha = \angle ABC$$.

Do đó $$\Delta ACE \sim \Delta ABC$$ (g.g).

Suy ra

$$\frac{AC}{AB} = \frac{AE}{AC}.$$

Do đó

$$AC^2 = AB \cdot AE = 4 \cdot 9 = 36.$$

Vì vậy, $$AC = 6\text{ (cm)}$$.

---

Các bài tập dưới đây dành cho bạn đọc tự luyện.

**Bài 6.** Cho tam giác nhọn $$ABC$$ có đường trung tuyến $$BM$$ bằng đường cao $$CH$$. Tính số đo góc $$\angle ABM$$.

**Bài 7.** Cho tam giác $$ABC$$ vuông cân tại $$A$$, $$M$$ là trung điểm của $$BC$$. Lấy điểm $$D$$ tùy ý nằm giữa $$M$$ và $$C$$. Gọi $$H$$ là chân đường vuông góc kẻ từ điểm $$B$$ đến $$AD$$. Chứng minh rằng $$HM$$ là tia phân giác của góc $$\angle BHD$$.

**Bài 8.** Cho tam giác $$ABC$$ có $$\angle A = 60^\circ$$, $$\angle B > \angle C > 30^\circ$$. Điểm $$E$$ thuộc cạnh $$AC$$ sao cho $$\angle CBE = 30^\circ$$, điểm $$F$$ thuộc cạnh $$AB$$ sao cho $$\angle BCF = 30^\circ$$. Chứng minh rằng $$BF = CE$$.

**Bài 9.** Cho tam giác $$ABC$$ có $$AB = 4\text{ cm}$$, $$BC = 5\text{ cm}$$, $$AC = 6\text{ cm}$$. Chứng minh rằng $$\angle B = 2\angle C$$.

**Bài 10.** Cho đường tròn $$(O)$$ đường kính $$AB$$. Xét điểm $$M$$ di chuyển trên đường kính $$AB$$. Vẽ dây $$CD$$ đi qua $$M$$ sao cho $$\angle AMC = 45^\circ$$. Chứng minh rằng khi $$M$$ di chuyển trên đoạn $$AB$$ thì tổng $$MC^2 + MD^2$$ không đổi.
