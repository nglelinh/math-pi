---
layout: pi_article
issue_slug: "tap5-so12"
volume: 5
issue: "12"
year: 2021
slug: "tim-toi-sang-tao-tu-mot-bai-tap-hinh-hoc-quen-thuoc"
section: "Học cùng Pi"
title: "Tìm tòi, sáng tạo từ một bài tập hình học quen thuộc"
author: "Nguyễn Anh Vũ"
pages: "35–39"
lang: vi
permalink: /pi/tap5-so12/tim-toi-sang-tao-tu-mot-bai-tap-hinh-hoc-quen-thuoc/
---

*Nguyễn Anh Vũ (Trường THPT chuyên Chu Văn An, Hoài Nhơn, Bình Định)*

Việc giải được một bài toán là niềm vui của mỗi người học Toán. Tuy nhiên, nếu chỉ dừng lại ở việc giải được thì có lẽ niềm vui đó chưa lớn và trọn vẹn. Nếu nghiền ngẫm, suy nghĩ về bài toán với thái độ mở, thái độ động thì khi đó chúng ta có thể khám phá ra nhiều kết quả thú vị và học được rất nhiều điều bổ ích từ nó. Sau đây tác giả xin chia sẻ những trải nghiệm cá nhân qua một bài toán hình học phẳng quen thuộc.

**Bài toán 1.** *Cho hình vuông $$ABCD$$. Dựng bên trong hình vuông tam giác đều $$ABE$$. Tính các góc của tam giác $$ECD$$.*

**Gợi ý:** Dễ dàng chỉ ra tam giác $$DEC$$ cân tại $$E$$ và

$$\widehat{EDC} = \widehat{ECD} = 15^\circ, \qquad \widehat{DEC} = 150^\circ.$$

*Nhận xét:* Nếu độ dài cạnh hình vuông là $$a$$ thì bằng định lý Pitago ta tính được

$$DE = a\sqrt{2 - \sqrt{3}}.$$

Nếu dựng thêm một tam giác đều nữa bên trong hình vuông, ta có bài toán sau:

**Bài toán 2.** *Cho hình vuông $$ABCD$$. Dựng bên trong hình vuông hai tam giác đều $$ABE$$ và $$BCF$$. Chứng minh rằng $$DEF$$ là tam giác đều.*

![Hình vuông ABCD, hai tam giác đều ABE và BCF suy ra tam giác DEF đều](/public/pi/tap5-so12/figures/hinh-03-hinh-vuong-tam-giac-deu.svg)

**Lời giải:** Theo kết quả Bài toán 1 thì $$\triangle ADF$$ và $$\triangle DEC$$ là các tam giác cân tương ứng tại $$F, E$$ và đều có góc ở đáy bằng $$15^\circ$$. Mặt khác $$AD = DC$$, nên $$\triangle DFA = \triangle DEC$$ (c.g.c). Suy ra $$DF = DE$$, dẫn đến $$\triangle DEF$$ cân tại $$D$$. Lại có

$$\widehat{FDE} = \widehat{ADC} - \widehat{FDA} - \widehat{EDC} = 90^\circ - 15^\circ - 15^\circ = 60^\circ,$$

nên $$\triangle DEF$$ là tam giác đều.

*Nhận xét:* Từ kết luận của Bài toán 1 và 2 suy ra $$E, F$$ tương ứng là tâm đường tròn ngoại tiếp các tam giác $$CDF$$ và $$ADE$$.

Từ kết quả Bài toán 2, bằng cách đổi thể hình, kiểu hình, đảo giả thiết với kết luận, ta phát biểu được nhiều bài toán mới:

- **Bài toán 2.1.** *Cho tam giác $$ABC$$ vuông cân tại $$A$$. Trên nửa mặt phẳng bờ $$BC$$ không chứa $$A$$ dựng điểm $$E$$ sao cho $$\triangle ABE$$ đều; trên nửa mặt phẳng bờ $$BC$$ chứa $$A$$ dựng điểm $$D$$ sao cho $$\triangle CED$$ đều. Chứng minh rằng $$DA = DC$$.*
- **Bài toán 2.2.** *Cho tam giác đều $$ABC$$. Dựng về phía bên ngoài $$\triangle ABC$$ một tam giác $$ACD$$ cân tại $$A$$ và $$\widehat{CAD} = 30^\circ$$. Tính góc $$\widehat{BDC}$$.*
- **Bài toán 2.3.** *Cho tam giác $$ABC$$ vuông cân tại $$A$$, trên đoạn $$BC$$ lấy điểm $$I$$ sao cho $$\widehat{BIA} = 75^\circ$$. Trên nửa mặt phẳng bờ $$BC$$ không chứa $$A$$, dựng tia $$Cx$$ sao cho $$\widehat{BCx} = 30^\circ$$. Gọi $$E$$ là giao điểm của $$AI$$ với $$Cx$$. Chứng minh $$\triangle ABE$$ đều.*
- **Bài toán 2.4.** *Cho tam giác $$ABC$$ vuông cân tại $$A$$. Điểm $$D$$ nằm bên trong $$\triangle ABC$$ sao cho $$\widehat{ABD} = \widehat{BCD} = 30^\circ$$. Tính góc $$\widehat{CAD}$$.*

Sau đây là một số biến thể có lời giải đẹp của Bài toán 2:

**Bài toán 2.5.** *Cho tam giác $$ABC$$ vuông tại $$A$$ và có $$\widehat{ABC} = 60^\circ$$. Trên đoạn $$BC$$ lấy điểm $$D$$ sao cho $$\widehat{DAC} = 15^\circ$$. Chứng minh rằng các tam giác $$ABD$$ và $$ACD$$ có chu vi bằng nhau.*

**Lời giải (Cách 1):** Trên tia đối của tia $$BA$$ lấy $$H$$ sao cho $$BH = BD$$, trên tia đối của tia $$CA$$ lấy $$E$$ sao cho $$CE = CD$$. Khi đó $$\triangle HBD$$ cân tại $$B$$ với $$\widehat{HBD} = 120^\circ \implies \widehat{BHD} = \widehat{BDH} = 30^\circ$$; tương tự $$\widehat{CDE} = \widehat{CED} = 15^\circ$$. Kết hợp $$\widehat{DAC} = 15^\circ$$, suy ra $$\triangle ADE$$ cân tại $$D$$ và $$\widehat{ADE} = 150^\circ$$. Mặt khác $$\widehat{BAD} = 75^\circ, \widehat{BDH} = 30^\circ \implies \widehat{ADH} = 75^\circ$$. Dựng tam giác đều $$AHK$$ sao cho $$K$$ cùng phía với $$C$$ so với $$AB$$. Do $$\widehat{DHB} = 30^\circ = \frac{1}{2}\widehat{KHA}$$ nên $$HD$$ là phân giác trong và là trung trực của $$AK$$, suy ra $$\triangle ADK$$ cân tại $$D$$ và $$\widehat{ADK} = 2\widehat{ADH} = 150^\circ$$. Do đó $$\triangle ADK = \triangle ADE$$ (c.g.c), suy ra $$AK = AE \implies AH = AE \implies AB + BD = AC + CD$$.

**Lời giải (Cách 2):** Gọi $$AH$$ là đường cao và $$M$$ là trung điểm $$BC$$. Ta có $$BC = 2AB$$, $$AB = 2BH$$, $$AC = 2AH$$ và $$\triangle ABM$$ đều. Lại có $$\widehat{HAD} = \widehat{BAD} - \widehat{BAH} = 75^\circ - 30^\circ = 45^\circ$$, nên $$\triangle AHD$$ vuông cân tại $$H$$, suy ra $$HD = AH$$. Do đó:

$$2AB + 2BD = BC + 2(BH + HD) = BC + AB + 2AH = BD + DC + AB + AC,$$

suy ra $$AB + BD = AC + CD$$, hay hai tam giác $$ABD$$ và $$ACD$$ có chu vi bằng nhau.

**Bài toán 2.5*.** *(Bài toán ngược)* *Cho tam giác $$ABC$$ vuông tại $$A$$ và có $$\widehat{ABC} = 60^\circ$$. Trên cạnh $$BC$$ lấy điểm $$D$$ sao cho $$AD$$ chia $$\triangle ABC$$ thành hai tam giác có chu vi bằng nhau. Gọi $$M$$ là trung điểm của $$BC$$. Chứng minh $$AD$$ là phân giác của góc $$\widehat{MAC}$$.*

**Bài toán 2.6.** *Cho tam giác $$ABC$$ vuông cân tại $$A$$. Dựng tam giác đều $$ACE$$ sao cho $$E$$ nằm cùng phía với $$C$$ so với đường thẳng $$AB$$ (tạo với $$AB$$ điểm giao $$F$$ của $$AB$$ và $$CE$$). Chứng minh rằng $$CF = 2\sqrt{AC \cdot AF}$$.*

**Lời giải:** Dễ tính được $$\widehat{ACE} = 75^\circ$$, nên $$\triangle ACF$$ vuông tại $$A$$ có $$\widehat{ACF} = 75^\circ, \widehat{AFC} = 15^\circ$$. Gọi $$O$$ là trung điểm $$FC$$ và $$AI$$ là đường cao của $$\triangle AFC$$. Khi đó $$\triangle OAC$$ cân tại $$O$$ có $$\widehat{AOC} = 30^\circ$$, nên trong $$\triangle OAI$$ vuông tại $$I$$ có $$\widehat{OAI} = 60^\circ$$, suy ra $$AI = \frac{1}{2}AO = \frac{1}{4}CF$$. Mặt khác $$\triangle AIF \sim \triangle CAF \implies AI \cdot CF = CA \cdot AF \implies \frac{1}{4}CF^2 = AC \cdot AF \implies CF = 2\sqrt{AC \cdot AF}$$.

**Bài toán 2.7.** *Cho tam giác $$ABC$$ vuông cân tại $$A$$. Trên nửa mặt phẳng bờ $$AB$$ chứa $$C$$, dựng điểm $$E$$ sao cho $$\triangle ABE$$ đều. Gọi $$N, D, I$$ tương ứng là tâm đường tròn ngoại tiếp $$\triangle ABC, \triangle ACE, \triangle ABE$$. Tính các góc của $$\triangle NID$$.*

**Lời giải:** Gọi $$M, K$$ là trung điểm $$AB, BE$$. Khi đó $$I = AK \cap EM$$, $$N$$ là trung điểm $$BC$$ nên $$MN \parallel AC \implies MN \perp AB$$. Do $$EM \perp AB$$ nên $$E, N, M$$ thẳng hàng. Ngoài ra $$D, N$$ cùng thuộc trung trực của $$AC$$ nên $$ND \perp AC \implies ND \parallel AB$$, suy ra $$ND \perp NM$$ hay $$\widehat{DNI} = 90^\circ$$. Cuối cùng $$B, I, F$$ (hoặc $$D, I$$ theo đối xứng) cho $$\widehat{DIN} = 60^\circ, \widehat{IDN} = 30^\circ$$.

Nếu dựng bên trong hình vuông **bốn** tam giác đều, hoặc kết hợp bên trong – bên ngoài hình vuông, ta thu được các bài toán mở rộng thú vị sau:

- **Bài toán 3.** *Cho hình vuông $$ABCD$$, dựng bên trong hình vuông bốn tam giác đều $$ABE, BCF, DCG$$ và $$DAH$$. Chứng minh tứ giác $$EFGH$$ là hình vuông.* (Cạnh hình vuông $$EFGH$$ là $$a\sqrt{2 - \sqrt{3}}$$; phần giao của tám đoạn thẳng tạo thành một bát giác đều).
- **Bài toán 4.** *Cho hình vuông $$ABCD$$. Dựng bên trong hình vuông tam giác đều $$ABE$$ và bên ngoài hình vuông tam giác đều $$ADF$$. Chứng minh ba điểm $$C, E, F$$ thẳng hàng.*
- **Bài toán 5.** *Cho hình vuông $$ABCD$$. Dựng bên trong hình vuông tam giác đều $$ABE$$. Dựng hình vuông $$AEFG$$ sao cho $$F, G$$ nằm khác phía với $$C$$ so với đường thẳng $$AE$$. Chứng minh tứ giác $$ECDF$$ là hình thang cân có đáy nhỏ bằng cạnh bên.*
- **Bài toán 6.** *Cho hình vuông $$ABCD$$. Gọi $$E, F$$ là hai điểm nằm bên trong hình vuông và $$G, H$$ là hai điểm bên ngoài hình vuông sao cho $$BAE, ADF, DCG, CBH$$ là các tam giác đều. Chứng minh tứ giác $$EFGH$$ là hình thang cân.*
- **Bài toán 7.** *Cho hình vuông $$ABCD$$. Gọi $$E, F$$ nằm bên trong hình vuông và $$G, H$$ nằm bên ngoài hình vuông sao cho $$BAE, ADF, DCG, CBH$$ là các tam giác đều. Chứng minh tứ giác $$EHFG$$ là hình thoi.*

Học là một quá trình trải nghiệm và khám phá. Việc kết nối kết quả của một bài toán quen thuộc với những điều đã biết, thay đổi dữ kiện, đảo giả thiết và kết luận sẽ mở ra cả một chân trời các bài toán mới đầy bất ngờ thú vị.
