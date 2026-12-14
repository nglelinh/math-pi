---
layout: pi_article
issue_slug: "tap1-so10"
volume: 1
issue: 10
year: 2017
slug: "mot-mo-rong-cua-duong-thang-euler"
section: "Giải toán cùng bạn"
title: "Một mở rộng của đường thẳng Euler"
author: "Nguyễn Chương Chí, Nguyễn Hùng Sơn"
pages: "17-21"
lang: vi
permalink: /pi/tap1-so10/mot-mo-rong-cua-duong-thang-euler/
---

*LTS. Đường thẳng Euler do nhà Toán học vĩ đại Leonhard Euler tìm ra vào năm 1765. Trong bài viết dưới đây, các tác giả Nguyễn Chương Chí và Nguyễn Hùng Sơn (Đại học Tổng hợp Varsava, Ba Lan; Huy chương Bạc IMO 1986) giới thiệu với bạn đọc một phát hiện gần đây của họ xung quanh đường thẳng nổi tiếng nêu trên. Để hiểu nội dung bài viết, bạn cần biết Định lí Ceva (về các đường thẳng đồng qui) và cần có kiến thức hình học trong phạm vi Chương trình Hình học cấp THCS hiện hành.*

Quan niệm chung cho rằng, trong môn hình học phẳng cổ điển, tất cả mọi thứ đều đã được biết và hiện nay không còn gì để khám phá thêm. Trong bài viết này, chúng tôi sẽ trình bày một kết quả rất thú vị, nhưng dường như còn ít được biết đến; và bằng cách này, chúng tôi muốn chứng minh rằng quan niệm nêu trên là sai. Điều đáng chú ý là những phương pháp được dùng trong các chứng minh dưới đây hoàn toàn thuần túy hình học, không sử dụng đến công cụ giải tích.

Trước hết, xin nhắc lại một số khái niệm, định nghĩa và các tính chất quen thuộc.

**Định nghĩa 1.** Các điểm $$P$$ và $$Q$$ nằm trong tam giác $$ABC$$ được gọi là các điểm *liên hợp đẳng giác*, nếu ta có đồng thời các điều sau: $$\angle PAB = \angle QAC$$, $$\angle PBC = \angle QBA$$ và $$\angle PCA = \angle QCB$$.

**Định lí Pappus.** Trong mặt phẳng, cho hai đường thẳng phân biệt $$d$$ và $$d'$$. Trên đường thẳng $$d$$, lấy 3 điểm phân biệt $$A, B, C$$; trên đường thẳng $$d'$$, lấy 3 điểm phân biệt $$A', B', C'$$. Gọi $$X, Y, Z$$ lần lượt là giao điểm của các cặp đường thẳng $$AB'$$ và $$BA'$$, $$BC'$$ và $$CB'$$, $$CA'$$ và $$AC'$$; ta có $$X, Y, Z$$ là ba điểm thẳng hàng.

Định lí nêu trên là một kết quả kinh điển trong hình học phẳng và chắc hẳn rất quen thuộc với nhiều bạn đọc.

Có nhiều cách chứng minh định lí Pappus, trong đó, cách đơn giản hơn cả là sử dụng định lí Menelaus. Việc trình bày chứng minh định lí Pappus nằm ngoài khuôn khổ của bài viết này.

**Định nghĩa 2.** *Tam giác hình chiếu* của điểm $$P$$ đối với tam giác $$ABC$$ là tam giác có ba đỉnh là ba hình chiếu vuông góc của $$P$$ trên ba đường thẳng $$BC, CA$$ và $$AB$$.

Kết quả dưới đây sẽ cho thấy rằng, đối với mỗi tam giác hình chiếu, có thể chỉ ra một tam giác hình chiếu khác "liên kết" với nó.

**Định lí 1.** Cho $$P$$ là một điểm bất kì nằm trong tam giác nhọn $$ABC$$ và không trùng với tâm đường tròn nội tiếp tam giác đó. Gọi $$P_a P_b P_c$$ là tam giác hình chiếu của điểm $$P$$ ($$P_a \in BC, P_b \in CA$$ và $$P_c \in AB$$). Đường tròn ngoại tiếp tam giác $$P_a P_b P_c$$ cắt lại các cạnh $$BC, CA, AB$$ tương ứng tại $$Q_a, Q_b, Q_c$$. Khi đó, $$Q_a Q_b Q_c$$ cũng là tam giác hình chiếu của một điểm nào đó nằm trong tam giác $$ABC$$.

*Chứng minh.* Gọi $$D$$ là tâm đường tròn ngoại tiếp tam giác $$P_a P_b P_c$$ và gọi $$Q$$ là điểm đối xứng với $$P$$ qua $$D$$.

![Hình 1. Chứng minh Định lí 1](/public/pi/tap1-so10/figures/hinh-01-tam-giac-hinh-chieu-dinh-li-1.svg)

Gọi $$d$$ là đường trung trực của $$P_a Q_a$$. Rõ ràng ta có $$D \in d$$ và $$PP_a \parallel d$$ (do $$PP_a \perp P_a Q_a$$). Vì vậy, do $$D$$ là trung điểm của $$PQ$$ nên tứ giác $$PP_a Q_a Q$$ có cạnh $$PP_a$$ song song với đường thẳng đi qua trung điểm của hai cạnh $$P_a Q_a$$ và $$PQ$$. Do đó, $$PP_a Q_a Q$$ là hình thang. Suy ra $$QQ_a \perp BC$$. (1)

Bằng cách tương tự, ta cũng chứng minh được $$QQ_b \perp CA$$ và $$QQ_c \perp AB$$. (2)

Từ (1) và (2) suy ra $$Q_a Q_b Q_c$$ là tam giác hình chiếu của $$Q$$ đối với tam giác $$ABC$$.

Định lí 1 được chứng minh.

Lưu ý rằng, các tứ giác $$CP_a P P_b$$, $$CQ_a Q Q_b$$ và $$Q_a P_a P_b Q_b$$ là các tứ giác nội tiếp. Vì vậy

$$\angle PCP_b = \angle PP_a P_b = 90^\circ - \angle P_b P_a C = 90^\circ - \angle Q_a Q_b C = \angle QQ_b Q_a = \angle QCQ_a.$$

Tương tự, ta cũng có $$\angle PAP_a = \angle QAQ_c$$ và $$\angle PBP_a = \angle QBQ_c$$.

Như vậy, $$P$$ và $$Q$$ là các điểm liên hợp đẳng giác trong tam giác $$ABC$$.

Dưới đây là một tính chất của đường thẳng đi qua các điểm liên hợp đẳng giác trong một tam giác.

**Định lí 2.** Gọi $$P_a P_b P_c$$ và $$Q_a Q_b Q_c$$ là các tam giác hình chiếu của các điểm $$P$$ và $$Q$$ nằm trong tam giác nhọn $$ABC$$. Kí hiệu $$L, M, N$$ tương ứng là giao điểm của các cặp đường thẳng $$P_a Q_b$$ và $$Q_a P_b$$, $$P_a Q_c$$ và $$Q_a P_c$$, $$P_b Q_c$$ và $$Q_b P_c$$. Khi đó, nếu các điểm $$P$$ và $$Q$$ liên hợp đẳng giác thì $$L, M, N$$ nằm trên đường thẳng $$PQ$$.

![Hình 2. Định lí 2](/public/pi/tap1-so10/figures/hinh-02-dinh-li-2-pappus.svg)

*Chứng minh.* Gọi $$A_1, B_1$$ tương ứng là giao điểm của các cặp đường thẳng $$PP_b$$ và $$BC$$, $$PP_a$$ và $$CA$$; gọi $$J$$ là giao điểm của các đường thẳng $$Q_a B_1$$ và $$A_1 Q_b$$.

![Hình 3. Chứng minh Định lí 2](/public/pi/tap1-so10/figures/hinh-03-chung-minh-dinh-li-2.svg)

Do $$P_a$$ và $$P_b$$ cùng nhìn $$A_1 B_1$$ dưới một góc vuông nên $$P_a A_1 B_1 P_b$$ là tứ giác nội tiếp. Hơn nữa, theo chứng minh trên, ta cũng có $$P_a P_b Q_b Q_a$$ là tứ giác nội tiếp. Do đó

$$\angle B_1 A_1 C = \angle P_a P_b C = \angle Q_b Q_a C.$$

Suy ra $$A_1 B_1 \parallel Q_b Q_a$$.

Lại có $$PA_1 \parallel QQ_b$$ (do cùng vuông góc với $$AC$$) và $$PB_1 \parallel QQ_a$$ (do cùng vuông góc với $$BC$$).

Do đó, $$PA_1 B_1$$ và $$QQ_b Q_a$$ là các tam giác có cạnh tương ứng song song. Vì thế, các đường thẳng nối các cặp đỉnh tương ứng đồng qui. Suy ra điểm $$J$$ nằm trên đường thẳng $$PQ$$.

Áp dụng định lí Pappus cho hai bộ ba điểm thẳng hàng $$(P_a, A_1, Q_a)$$ và $$(P_b, B_1, Q_b)$$, với lưu ý rằng $$P$$ là giao điểm của $$P_a B_1$$ và $$P_b A_1$$, $$L$$ là giao điểm của $$P_a Q_b$$ và $$Q_a P_b$$, $$J$$ là giao điểm của $$Q_a B_1$$ và $$Q_b A_1$$, ta được $$P, L, J$$ là ba điểm thẳng hàng. Từ đó, do $$J$$ nằm trên đường thẳng $$PQ$$ và $$L$$ nằm trên đường thẳng $$PJ$$ nên $$L$$ nằm trên đường thẳng $$PQ$$.

Bằng cách tương tự, ta cũng chứng minh được các điểm $$M$$ và $$N$$ nằm trên đường thẳng $$PQ$$.

Định lí 2 được chứng minh.

Tiếp theo, chúng ta sẽ cùng tìm hiểu thêm một cách khác, tạo ra tam giác mới từ một điểm nằm trong tam giác.

**Định nghĩa 3.** *Tam giác cevian* của điểm $$R$$ nằm trong tam giác $$ABC$$ là tam giác $$R_a R_b R_c$$, trong đó, $$R_a, R_b, R_c$$ lần lượt là giao điểm của các cặp đường thẳng $$AR$$ và $$BC$$, $$BR$$ và $$CA$$, $$CR$$ và $$AB$$.

Một điều rất thú vị là đối với tam giác cevian, ta cũng có một kết quả tương tự như đối với tam giác hình chiếu.

**Định lí 3.** Cho $$R$$ là một điểm bất kì nằm trong tam giác nhọn $$ABC$$. Gọi $$R_a R_b R_c$$ là tam giác cevian của điểm $$R$$ ($$R_a \in BC, R_b \in CA$$ và $$R_c \in AB$$). Đường tròn ngoại tiếp tam giác $$R_a R_b R_c$$ cắt lại các cạnh $$BC, CA, AB$$ tương ứng tại $$S_a, S_b, S_c$$. Khi đó, các đường thẳng $$AS_a, BS_b, CS_c$$ sẽ cắt nhau tại một điểm (tức, $$S_a S_b S_c$$ cũng là một tam giác cevian).

![Hình 4. Định lí 3 về tam giác cevian](/public/pi/tap1-so10/figures/hinh-04-dinh-li-3-cevian.svg)

*Chứng minh.* Vì $$AR_a, BR_b, CR_c$$ đồng qui tại $$R$$ nên theo định lí Ceva, ta có

$$\frac{R_a B}{R_a C} \cdot \frac{R_b C}{R_b A} \cdot \frac{R_c A}{R_c B} = 1. \quad (3)$$

Vì 6 điểm $$R_a, R_b, S_b, R_c, S_c, S_a$$ cùng thuộc một đường tròn nên

$$AR_b \cdot AS_b = AS_c \cdot AR_c, \quad BR_c \cdot BS_c = BR_a \cdot BS_a, \quad CR_a \cdot CS_a = CR_b \cdot CS_b.$$

Suy ra

$$\frac{R_c A}{R_b A} = \frac{S_b A}{S_c A}, \quad \frac{R_a B}{R_c B} = \frac{S_c B}{S_a B}, \quad \text{và} \quad \frac{R_b C}{R_a C} = \frac{S_a C}{S_b C}. \quad (4)$$

Thế (4) vào (3), ta được $$\dfrac{S_a C}{S_a B} \cdot \dfrac{S_c B}{S_c A} \cdot \dfrac{S_b A}{S_b C} = 1$$.

Vì thế, theo định lí Ceva đảo, các đường thẳng $$AS_a, BS_b, CS_c$$ đồng qui.

Định lí 3 được chứng minh.

Định lí 3 cho thấy, với mỗi điểm $$R$$ nằm trong tam giác $$ABC$$, tồn tại đúng một điểm $$S$$ "liên kết" với nó; đó là giao điểm của các đường thẳng $$AS_a, BS_b, CS_c$$. Ta gọi hai điểm $$R$$ và $$S$$ như thế là *hai điểm cevian "liên kết"* và gọi đường thẳng đi qua hai điểm ấy là *trục Ceva*. Dưới đây là một tính chất hay của trục Ceva.

**Định lí 4.** Cho $$R$$ và $$S$$ là hai điểm cevian "liên kết" trong tam giác nhọn $$ABC$$ và $$R_a R_b R_c, S_a S_b S_c$$ là các tam giác cevian tương ứng. Gọi $$X, Y, Z$$ lần lượt là giao điểm của các cặp đường thẳng $$S_a R_b$$ và $$S_b R_a$$, $$S_a R_c$$ và $$S_c R_a$$, $$S_b R_c$$ và $$S_c R_b$$. Khi đó, các điểm $$R, S, X, Y, Z$$ thẳng hàng (tạo nên trục Ceva $$RS$$).

![Hình 5. Định lí 4 về trục Ceva](/public/pi/tap1-so10/figures/hinh-05-dinh-li-4-truc-ceva.svg)

*Chứng minh.* Áp dụng định lí Pappus cho hai bộ ba điểm thẳng hàng $$(A, S_b, R_b)$$ và $$(B, S_a, R_a)$$, với lưu ý rằng $$AS_a$$ và $$BS_b$$ cắt nhau tại $$S$$, $$S_b R_a$$ và $$S_a R_b$$ cắt nhau tại $$X$$, $$AR_a$$ và $$BR_b$$ cắt nhau tại $$R$$, ta được $$S, X, R$$ là ba điểm thẳng hàng.

Bằng cách tương tự, ta cũng chứng minh được các điểm $$Y$$ và $$Z$$ cùng nằm trên đường thẳng $$SR$$.

Định lí 4 được chứng minh.

Các kết quả trên đây liên quan đến hai tam giác: tam giác hình chiếu và tam giác cevian. Đối với mỗi tam giác đó, ta có một trục tương ứng, kèm theo những điểm liên quan. Bây giờ, chúng ta sẽ quan tâm đến những tam giác vừa là tam giác hình chiếu, vừa là tam giác cevian.

**Định nghĩa 4.** Nếu đối với cùng một tam giác, tam giác hình chiếu của điểm $$P$$ cũng là tam giác cevian thì ta gọi $$P$$ là *điểm cevian hình chiếu* (tiếng Anh: *pedal - cevian point*) của tam giác đó, hay còn gọi là *điểm Darboux* của tam giác đó.

Chắc chắn, trong số những người yêu thích môn hình học, có nhiều người đã không chỉ một lần gặp các bài toán có liên quan đến các điểm cevian hình chiếu. Ví dụ về các điểm cevian hình chiếu trong một tam giác bất kì là: trực tâm, trọng tâm, tâm đường tròn nội tiếp và tâm đường tròn ngoại tiếp.

Bạn đọc có thể tìm thấy rất nhiều tính chất của các điểm cevian hình chiếu trong công trình nghiên cứu của Darboux. Một trong những kết quả được biết đến nhiều (được tìm thấy bằng các phương pháp đại số) là: các điểm cevian hình chiếu của một tam giác cho trước tạo thành đường cong bậc 3 Darboux[^1]; vì vậy, số lượng các điểm như vậy là vô hạn.

Đã đến lúc chúng tôi muốn giới thiệu với bạn đọc một tính chất hết sức thú vị của các điểm cevian hình chiếu. Chúng tôi chưa tìm thấy một công bố nào gần với kết quả này; vì vậy, có nhiều khả năng đây là một kết quả hoàn toàn mới. Không phụ thuộc vào sự đúng đắn của giả định trên, chúng tôi cho rằng những bạn yêu thích hình học sẽ tìm thấy vẻ đẹp uyển chuyển của nó.

**Định lí 5.** Gọi $$P_a P_b P_c$$ là tam giác hình chiếu của điểm $$P$$ nằm trong tam giác nhọn $$ABC$$ và không trùng với tâm đường tròn nội tiếp tam giác đó. Giả sử các đường thẳng $$AP_a, BP_b, CP_c$$ đồng qui tại $$R$$. Khi đó, các điểm $$P, R$$ và tâm đường tròn ngoại tiếp tam giác $$P_a P_b P_c$$ cùng nằm trên một đường thẳng.

![Hình 6. Định lí 5](/public/pi/tap1-so10/figures/hinh-06-dinh-li-5-darboux.svg)

*Chứng minh.* Gọi $$D$$ là tâm đường tròn ngoại tiếp tam giác $$P_a P_b P_c$$ và gọi $$Q$$ là điểm đối xứng với $$P$$ qua $$D$$. Gọi $$L, M, N$$ là các điểm được định nghĩa như trong phần giả thiết của định lí 2.

Theo các kết quả đã trình bày ở phần đầu của bài viết, $$P$$ và $$Q$$ là các điểm liên hợp đẳng giác. Vì thế, theo định lí 2, các điểm $$L, M, N, P, D$$ thẳng hàng.

Mặt khác, do $$AP_a, BP_b, CP_c$$ đồng qui nên tam giác $$P_a P_b P_c$$ cũng là tam giác cevian đối với tam giác $$ABC$$. Vì thế, dễ dàng chứng minh được rằng các điểm $$L, M, N$$ cũng chính là các điểm $$X, Y, Z$$ được định nghĩa như ở phần giả thiết của định lí 4 ($$L \equiv X, M \equiv Y, N \equiv Z$$). Do đó, theo định lí vừa nêu, đường thẳng đi qua $$L, M, N$$ phải đi qua $$R$$.

Từ các lập luận trên đây, hiển nhiên ta có $$P, R, D$$ thẳng hàng.

Định lí 5 được chứng minh.

Chúng tôi lưu ý bạn đọc rằng, các định lí nêu trên vẫn đúng khi $$ABC$$ là một tam giác tùy ý (không bắt buộc phải nhọn); hơn nữa, định lí 5 vẫn đúng khi thay giả thiết "$$P$$ nằm trong tam giác $$ABC$$" bởi giả thiết "$$P$$ là một điểm tùy ý nằm trong mặt phẳng". Việc kiểm chứng những điều vừa nêu xin dành cho bạn đọc.

Bây giờ, chúng ta hãy cùng suy xét xem, điều gì sẽ xảy ra nếu ta lấy $$P$$ là tâm đường tròn ngoại tiếp tam giác $$ABC$$. Hóa ra đường tròn ngoại tiếp tam giác $$P_a P_b P_c$$ chính là đường tròn 9 điểm nổi tiếng! Vì thế, trong tình huống này, điểm $$Q$$ được nói tới ở định lí 1 chính là trực tâm tam giác $$ABC$$ và điểm $$R$$ được nói tới ở định lí 5 chính là trọng tâm tam giác đó. Như vậy, một hệ quả của định lí 5 là sự thẳng hàng của tâm đường tròn ngoại tiếp, tâm đường tròn 9 điểm, trực tâm và trọng tâm của một tam giác. Hẳn các bạn đã nhận ra, đó chính là đường thẳng Euler.

![Hình 7. Đường thẳng Euler](/public/pi/tap1-so10/figures/hinh-07-duong-thang-euler.svg)

Cuối cùng, chúng tôi muốn nhấn mạnh rằng, đường thẳng Euler không được xác định trong trường hợp tam giác đều, còn trục $$PQRSD$$ thì luôn tồn tại, một khi $$P$$ không phải là tâm đường tròn nội tiếp tam giác. Chúng tôi hi vọng, các bạn yêu thích hình học sẽ tìm thấy các đường thẳng thú vị trong tam giác, bởi sự tồn tại của chúng đã được khẳng định trong định lí 5.

## Đôi điều về Leonhard Euler và đường thẳng Euler

Leonhard Euler sinh ngày 15.04.1707 tại Basel, Cộng hòa Thụy Sĩ và mất ngày 18.09.1783 tại thành phố Sank-Peterburg, Cộng hòa liên bang Nga. Ông là nhà Toán học và Vật lí học vĩ đại của Thế kỉ XVIII, với một khối công trình đồ sộ, được ông xuất bản trong 75 tập sách. Đặc biệt, một nửa số công trình của ông được viết trong 17 năm cuối đời, khi ông đã hoàn toàn bị mù.

Euler là người đầu tiên sử dụng khái niệm hàm số. Ông cũng được coi là cha đẻ của Lí thuyết đồ thị (Graph Theory) và là người sáng lập ra phương trình vi phân (calculus of variations). Cùng với đó, Euler còn có rất nhiều đóng góp trong các lĩnh vực phổ thông hơn, như Lí thuyết số và Hình học. Euler có ít nhất 3 định lí nổi tiếng trong lĩnh vực hình học phẳng; đó là:

- **Đường thẳng Euler:** *Trực tâm $$H$$, trọng tâm $$G$$ và tâm đường tròn ngoại tiếp $$O$$ của một tam giác không đều luôn nằm trên một đường thẳng. Hơn nữa, $$G$$ chia đoạn thẳng $$HO$$ theo tỉ lệ $$2 : 1$$.*
- **Đường tròn Euler:** *Trong một tam giác bất kì, ba chân đường cao, ba trung điểm của ba cạnh và ba trung điểm của ba đoạn thẳng nối ba đỉnh với trực tâm cùng nằm trên một đường tròn. Tâm của đường tròn này nằm trên đường thẳng Euler và là trung điểm của đoạn thẳng nối trực tâm $$H$$ với tâm đường tròn ngoại tiếp $$O$$ của tam giác.*

Đường tròn Euler còn có tên gọi là đường tròn 9 điểm.

- **Bất đẳng thức Euler:** *Cho một tam giác bất kì. Gọi $$O$$ và $$R$$ tương ứng là tâm và bán kính đường tròn ngoại tiếp, $$I$$ và $$r$$ tương ứng là tâm và bán kính đường tròn nội tiếp tam giác đó. Gọi $$d$$ là độ dài đoạn thẳng $$OI$$. Ta có:*

$$d^2 = R^2 - 2Rr.$$

Từ đó suy ra: $$R \ge 2r$$.

Nhà toán học người Pháp Victor Thebault (1882 – 1960) đã tìm ra kết quả thú vị dưới đây về mối liên hệ giữa các đường thẳng Euler và đường tròn Euler:

- **Định lí Thebault:** *Cho tam giác $$ABC$$ với các đường cao $$AA', BB'$$ và $$CC'$$. Các đường thẳng Euler của các tam giác $$AB'C', A'BC', A'B'C$$ đồng quy trên đường tròn Euler của tam giác $$ABC$$, tại một điểm $$P$$ có tính chất: trong ba khoảng cách $$PA', PB', PC'$$ có một khoảng cách bằng tổng hai khoảng cách còn lại.*

---

[^1]: `http://bernard.gibert.pagesperso-orange.fr/Exemples/k004.html`
