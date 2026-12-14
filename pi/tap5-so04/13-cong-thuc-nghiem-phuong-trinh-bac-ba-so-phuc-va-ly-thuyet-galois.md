---
layout: pi_article
issue_slug: "tap5-so04"
volume: 5
issue: "4"
year: 2021
slug: "cong-thuc-nghiem-phuong-trinh-bac-ba-so-phuc-va-ly-thuyet-galois"
section: "Lịch sử Toán học"
title: "Công thức nghiệm phương trình bậc ba, số phức và lý thuyết Galois"
author: "Phùng Hồ Hải"
pages: "50-57"
lang: vi
permalink: /pi/tap5-so04/cong-thuc-nghiem-phuong-trinh-bac-ba-so-phuc-va-ly-thuyet-galois/
---

*Phùng Hồ Hải* (Viện Toán học Việt Nam)

Các bạn học sinh phổ thông hẳn đã biết công thức Cardano giải phương trình bậc ba. Xung quanh công thức Cardano và các phương trình đã có rất nhiều câu chuyện ly kỳ. Bài viết này muốn giới thiệu một câu chuyện khác. Đó là hiểu cách giải phương trình bậc ba từ lý thuyết Galois.

## 1. Đôi dòng lịch sử

Girolamo Cardano (1501 – 1576) là một nhà toán học Ý nổi tiếng với công thức tính nghiệm của đa thức bậc ba. Thực ra Cardano không phải là người đầu tiên tìm ra công thức này, mà là người đầu tiên công bố công thức, trong cuốn sách nổi tiếng của ông *Artis Magnae, Sive de Regulis Algebraicis Liber Unus* (Nghệ thuật vĩ đại hay các quy tắc của đại số học), xuất bản năm 1545.

Trong khi công thức nghiệm cho phương trình bậc hai (thường gọi là công thức Viète) đã được biết đến từ thời cổ đại bởi người Babylon, người Ấn Độ, người Trung Hoa và người Ả–rập, công thức nghiệm cho phương trình bậc ba thực sự là sản phẩm của các nhà toán học phương Tây. Người đầu tiên đưa ra công thức nghiệm cho phương trình bậc ba là Scipione del Ferro (6/2/1465 – 5/11/1526, nhà toán học Ý, giáo sư Đại học Bologna). Tại thời điểm đó, del Ferro chỉ giải được phương trình bậc ba ở dạng “số chưa biết và lập phương của nó bằng một số”

$$x^3 + ax = b,$$

với $$a, b$$ là các số dương, và số phải tìm cũng dương. Mặc dù ngày nay chúng ta biết rằng mọi phương trình bậc ba đều đưa được về dạng nói trên, nhưng vào thế kỷ XVI, các nhà toán học phương Tây vẫn còn chưa xét đến số âm! Thậm chí họ còn chưa mô tả phương trình theo cách của chúng ta ngày nay – dấu “=” còn chưa được sử dụng. Những khó khăn đó tưởng như tầm thường nhưng lại khiến việc tư duy không hề đơn giản.

Del Ferro giữ bí mật của mình trong nhiều năm. Vào giai đoạn đầu của thời kỳ Phục Hưng, các nhà toán học Ý đôi khi hành động giống các hiệp sĩ thời Trung Cổ. Họ thách đấu nhau với vũ khí là phương pháp giải các bài toán. Lý do khiến del Ferro không công bố lời giải của mình là để đảm bảo có một “vũ khí bí mật” phòng khi có một nhà toán học khác cạnh tranh vị trí làm việc của mình. Chỉ tới năm 1526, khi đã ốm nặng, ông mới chia sẻ nó cho một học trò của mình là Antonio Fior.

Ngược lại, Fior là một nhà toán học nghèo, chưa có tên tuổi và vị trí. Vì thế Fior đã không giữ bí mật như thầy mình, mà tuyên bố rộng rãi rằng mình đã giải được phương trình bậc ba. Đó là một phát biểu chấn động. Vì một số nhà toán học lớn đương thời thậm chí cho rằng phương trình bậc ba không giải được (bằng căn thức). Niccolò Tartaglia ở Brescia cũng nghiên cứu bài toán này và vào quãng thời gian đó cũng tìm ra cách giải phương trình bậc ba ở dạng “bình phương và lập phương (của số chưa biết) bằng một số”:

$$x^3 + ax^2 = b.$$

Một cuộc thách đấu xảy ra vào năm 1535 giữa hai nhà toán học. Mỗi bên sẽ thách đối phương giải ba mươi phương trình. Không may cho Fior, ngay trước ngày thách đấu, Tartaglia đã tìm ra được lời giải cho dạng “số chưa biết và lập phương của nó bằng một số”. Fior quá chủ quan vào chiến thắng của mình nên đề xuất cả ba mươi bài toán ở dạng này, và Tartaglia giải toàn bộ chúng trong vòng chưa đầy hai giờ đồng hồ. Ngược lại, Fior chỉ giải được một số ít bài mà Tartaglia đưa ra.

Vào thời điểm đó, Girolamo Cardano cũng rất quan tâm tới lời giải phương trình bậc ba. Nghe tin về cuộc thách đấu, ông quyết tâm tự mình tìm lời giải nhưng không thành công. Thông qua người quen, Cardano liên lạc với Tartaglia để xin lời giải. Lúc đầu Tartaglia từ chối một cách thô lỗ. Nhưng cuối cùng ông lại đồng ý, do Cardano hứa sẽ giới thiệu Tartaglia với tổng trấn thành Milan. Tại thời điểm đó, Cardano đã là một nhà toán học, thầy thuốc, kỹ sư nổi tiếng, trong khi Tartaglia, mặc dù có nhiều cống hiến toán học xuất sắc, vẫn chỉ là một thầy giáo toán nghèo ở Venice. Tartaglia hy vọng cuộc gặp gỡ với tổng trấn thành Milan sẽ mang tới cho ông một cơ hội công việc. Tuy nhiên Tartaglia tiết lộ lời giải phương trình bậc ba cho Cardano với điều kiện tuyệt đối không được công bố nó, vì Tartaglia dự định sẽ tự công bố nó trong thời gian tới.

Cardano giữ lời hứa với Tartaglia. Trong khi chờ Tartaglia công bố công thức nghiệm phương trình bậc ba, Cardano cũng tự mình nghiên cứu lời giải của tất cả các dạng phương trình bậc ba. Dưới đây là lời giải của Cardano, theo ngôn ngữ toán học ngày nay, của phương trình

$$x^3 + px = q.$$

> Nhận xét rằng
>
> $$(r - s)^3 + 3rs(r - s) = r^3 - s^3.$$
>
> Vậy, nếu $$p$$ và $$q$$ thỏa mãn
>
> $$3rs = p \quad \text{và} \quad r^3 - s^3 = q,$$
>
> thì $$x = r - s$$ là nghiệm của phương trình $$x^3 + px = q$$. Mặt khác, từ $$s = p / 3r$$ suy ra
>
> $$r^3 - p^3 / 27r^3 = q,$$
>
> nghĩa là
>
> $$r^6 - qr^3 - p^3 / 27 = 0.$$
>
> Đây là phương trình bậc hai theo $$r^3$$, từ đó tính được $$r^3$$, lấy căn bậc ba ta thu được $$r$$, và tính được $$s$$. Từ đó $$x = r - s$$ là nghiệm phải tìm.

Khi khảo sát các phương trình, Cardano cũng phát hiện ra một hiện tượng “không bình thường”. Khi giải phương trình $$x^3 = 15x + 4$$, ông thu được một biểu thức có chứa $$\sqrt{-121}$$. Cardano hiểu rằng không thể lấy căn của một số âm, mặt khác phương trình nói trên lại có nghiệm $$x = 4$$. Ông viết thư cho Tartaglia để tham vấn về điều này, nhưng Tartaglia cũng không hiểu tại sao.

Trong cuốn *Ars Magna*, Cardano cũng trình bày các tính toán đối với “số phức” để giải bài toán “tìm hai số có tổng bằng 10 và tích bằng 40”. Tuy nhiên bản thân ông cũng không hiểu ý nghĩa của chúng. Ông cho rằng chúng vừa *tinh vi vừa vô ích* (as subtle as it is useless). Các số phức đã có một sự ra đời không hề dễ dàng, chúng chỉ thực sự được nghiên cứu một cách hệ thống bởi Rafael Bombelli trong cuốn sách *Algebra* xuất bản năm 1572. Trong *Algebra*, Bombelli cũng đã thực hiện các tính toán đối với số âm như cách chúng ta làm hiện nay. Mặc dù vậy, Bombelli vẫn chỉ quan tâm tới nghiệm dương của phương trình.

Cardano khuyến khích học trò mình là Lodovico Ferrari (1522 – 1560) nghiên cứu lời giải phương trình bậc bốn. Ferrari đã thành công. Năm 1543, thầy trò Cardano tới Bologna và tìm thấy bản thảo của del Ferro từ tay Annibale della Nave, con rể del Ferro. Đây là minh chứng rằng không phải Tartaglia mà chính del Ferro là người đầu tiên giải được phương trình bậc ba. Trên cơ sở đó, Cardano quyết định công bố lời giải phương trình bậc ba cũng như bậc bốn trong *Ars Magna*. Việc công bố này, mặc dù có ghi nhận khám phá của Tartaglia, vẫn khiến cho Tartaglia vô cùng tức giận. Các tranh cãi dẫn tới cuộc thách đấu lần thứ hai, lần này giữa Tartaglia và Ferrari về việc giải phương trình bậc ba. Tuy nhiên, tới thời điểm này, Ferrari đã vượt xa Tartaglia trong hiểu biết về phương trình bậc ba. Tartaglia bỏ dở cuộc thách đấu.

Ngày nay, công thức tìm nghiệm phương trình bậc ba mang tên Cardano hoặc Cardano–Tartaglia, mặc dù người đầu tiên tìm ra công thức là Scipione del Ferro, một nghịch lý phổ biến trong việc ghi công tác giả trong Toán học.

## 2. Công thức nghiệm phương trình bậc ba và những cố gắng tiếp theo

Không ai biết del Ferro suy luận thế nào để tìm ra công thức. Người ta đoán rằng, ông đã phỏng theo công thức nghiệm (dương)

$$x = \sqrt{a + \sqrt{b}} + \sqrt{a - \sqrt{b}}$$

của phương trình

$$x^2 = \left(2\sqrt{a^2 - b}\right)x + 2a,$$

để phỏng đoán rằng

$$x = \sqrt[3]{a + \sqrt{b}} + \sqrt[3]{a - \sqrt{b}}$$

là nghiệm phương trình

$$x^3 = \left(3\sqrt[3]{a^2 - b}\right)x + 2a.$$

Bằng cách đổi biến thích hợp, del Ferro rút ra được công thức nghiệm cho phương trình dạng $$x^3 + px = q$$ là:

$$\sqrt[3]{\frac{q}{2} + \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} + \sqrt[3]{\frac{q}{2} - \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}}.$$

Như đã nói ở trên, tại thời điểm del Ferro nghiên cứu bài toán này, toán học châu Âu còn chưa quan tâm tới số âm, chưa nói đến số phức. Các cách tiếp cận của các nhà toán học như del Ferro, Tartaglia, Cardano hay Ferrari còn dựa vào rất nhiều tư duy hình học, như cách mà các nhà toán học thời Babylon giải phương trình bậc hai. Chẳng hạn, Cardano đã minh họa hệ thức

$$(r - s)^3 = r^3 - 3r^2s + 3rs^2 - s^3$$

bằng hình vẽ:

![Hình minh họa hệ thức lập phương của hiệu](/public/pi/tap5-so04/figures/fig21-cardano-cube.svg)

Từ đó, nếu chọn $$r$$ và $$s$$ sao cho $$p = 3rs$$ và $$q = r^3 - s^3$$ thì $$r - s$$ là nghiệm của phương trình $$x^3 + px = q$$, như chúng ta đã thấy ở trên.

Cách tiếp cận này không cho phép phát triển những tư duy đại số trừu tượng hơn. Phải chờ đến Leibniz, trong một bức thư gửi Huygens năm 1673, chúng ta mới có một chứng minh thuần túy đại số đầu tiên.

Sau Ferrari, bài toán tìm công thức nghiệm bằng căn thức cho phương trình bậc năm trở lên thách thức các nhà toán học trong suốt 250 năm tiếp theo. Cuối thế kỷ XVIII, Paolo Ruffini (1765 – 1822) lần đầu tiên đưa ra một chứng minh cho tính không giải được bằng căn thức của phương trình bậc năm tổng quát. Chứng minh của Ruffini ngày nay được công nhận cơ bản là đúng, nhưng tại thời điểm cuối thế kỷ XVIII, giới toán học chưa sẵn sàng chấp nhận việc phương trình bậc năm không giải được bằng căn thức. Ruffini trong suốt 20 năm cuối đời của mình đã liên tục cố gắng thuyết phục các nhà toán học ở Ý, Pháp và Anh nhưng thất bại. Chỉ duy nhất Cauchy công nhận chứng minh của Ruffini là chính xác, trong một bức thư gửi Ruffini năm 1821, một năm trước khi Ruffini qua đời.

Ruffini là người đầu tiên đi đến ý tưởng liên hệ tính giải được bằng căn thức với các hoán vị. Ông là người đầu tiên đưa ra các khái niệm như cấp của một hoán vị, hoán vị liên hợp, khai triển hoán vị thành tích của các xích. Nhưng quan trọng hơn cả, ông là người đặt vấn đề, và chứng minh rằng phương trình bậc năm nói chung không giải được bằng căn thức. Trong suốt 200 năm trước đó, nhiều nhà toán học nổi tiếng đã tìm cách giải phương trình bậc năm. Có thể kể đến Ehrenfried Walter von Tschirnhausen (1651 – 1708), Étienne Bézout (1730 – 1783), Leonhard Euler (1707 – 1783), Alexandre–Theophile Vandermonde (1735 – 1796), Edward Waring (1736 – 1798), Joseph–Louis Lagrange (1736 – 1813).

Lúc này số phức đã được biết đến. Dựa trên các công thức của Cardano–Tartaglia và Ferrari, các nhà toán học đưa ra nhiều dự đoán khác nhau cho công thức nghiệm, tất cả đều ở dạng tổng các căn thức. Ý tưởng về xây dựng trường số từ các nghiệm của phương trình đã cho đã bắt đầu hình thành. Trước tiên, người ta hiểu rằng để có thể giải được phương trình, cần bổ sung các số phức là căn của đơn vị. Chẳng hạn, Bézout đặt vấn đề như sau khi giải phương trình $$x^3 + ax + b = 0$$. Ta tìm nghiệm ở dạng $$x = p\xi + q\xi^2$$, trong đó $$\xi$$ là căn bậc ba (không tầm thường) của đơn vị. Thế vào phương trình ta rút ra điều kiện:

$$3pq = -a \quad \text{và} \quad p^3 + q^3 = -b.$$

Các điều kiện này cho ta phương trình bậc hai theo $$p^3$$ và $$q^3$$. Tuy nhiên, ý tưởng này không khả thi đối với phương trình bậc năm trở lên, bởi vì một công thức dạng

$$\xi_1 A_1 + \xi_2 A_2 + \xi_3 A_3 + \xi_4 A_4,$$

với $$\xi_i$$ là các căn bậc năm không tầm thường của đơn vị, sẽ cho ta tới 24 nghiệm khác nhau của phương trình, trong khi chúng ta biết phương trình chỉ có 5 nghiệm. Các cố gắng của các nhà toán học thời kỳ này mặc dù không mang tới lời giải cho bài toán, đã đặt nền móng cho các nghiên cứu sau này của Abel và Galois. Chẳng hạn Vandermonde đã đề xuất các bước giải phương trình như sau:

*(i)* Tìm một hàm số theo các nghiệm của phương trình mà giá trị của nó là nghiệm của phương trình đã cho;

*(ii)* Tìm cách mô tả hàm số đó như là biểu thức bất biến đối với việc hoán vị các nghiệm;

*(iii)* Biểu diễn lại biểu thức dưới dạng hàm số theo các đa thức đối xứng cơ bản của các nghiệm, tức là các hệ số của phương trình ban đầu.

Ví dụ, đối với hai nghiệm $$x_1, x_2$$ của một phương trình $$x^2 + ax + b = 0$$ ta có thể xét biểu thức

$$\frac{x_1 + x_2}{2} + \frac{\sqrt{(x_1 - x_2)^2}}{2} = -\frac{a}{2} + \frac{\sqrt{a^2 - 4b}}{2}.$$

Tất nhiên, phương pháp này không mang tới thành công cho Vandermonde khi giải phương trình bậc năm. Tuy nhiên ông đã thành công khi áp dụng phương pháp này cho đa thức cầu (cyclotomic)

$$x^{16} + \dots + x + 1.$$

Tiếc rằng ông đã không nhận ra mình đã tìm được cách dựng đa giác đều 17 cạnh bằng thước và compa! Gần ba mươi năm sau, vinh dự này thuộc về K.F. Gauss (1798).

## 3. Lý thuyết Galois

Các công trình của những nhà toán học nhắc tới ở phần trước đã tạo cơ sở cho phát minh của Galois. Các ý tưởng về mối liên quan giữa biểu thức cho nghiệm của phương trình đại số và các hoán vị đã khá “lộ thiên” để Galois khai thác. Mặc dù vậy, ý tưởng của Galois vẫn quá độc đáo, khiến những nhà toán học lỗi lạc nhất đương thời, như Cauchy hay Poisson, cũng không hiểu nổi. Tất nhiên, những nội dung của Lý thuyết Galois mà chúng ta học ngày nay đã được xây dựng bởi nhiều nhà khoa học sau này. Theo ngôn ngữ ngày nay, điểm mấu chốt nhất trong ý tưởng của Galois là việc nhìn thấy các *đối xứng* của một đa thức thông qua các *mở rộng trường* cho bởi các nghiệm của đa thức đó. Công trình của Galois chỉ được công bố 14 năm sau khi ông qua đời. Mục đích các nghiên cứu của Galois không phải là tìm cách xác định một phương trình đa thức cụ thể nào đó có thể giải được bằng căn thức. Galois muốn tìm hiểu bản chất của vấn đề, muốn xây dựng một lý thuyết, thay vì trả lời một câu hỏi cụ thể.

> *Hãy tìm hiểu bản chất của những tính toán! Nhóm các phép toán lại. Phân loại chúng theo mức độ phức tạp thay vì vẻ bên ngoài! Tôi tin rằng đây là sứ mệnh của các nhà toán học tương lai. Đây là con đường mà tôi giải quyết vấn đề này.*
>
> — E. Galois

## 4. Tìm công thức nghiệm cho phương trình bậc ba theo lý thuyết Galois

Bạn đọc có thể tìm hiểu về lý thuyết Galois qua bài viết thú vị trên Pi tập 4, số 6, 2020 hoặc trong tài liệu [4]. Trong phần còn lại của bài viết này, để giúp các bạn học sinh trung học phổ thông có một chút cảm nhận về lý thuyết Galois, tôi sẽ giới thiệu cách giải phương trình bậc ba với cách nhìn từ lý thuyết Galois.

Galois nhìn nhận việc tìm nghiệm phương trình đại số như một quá trình *mở rộng trường*. Bắt đầu từ trường xác định bởi hệ số của đa thức, việc bổ sung các nghiệm của nó, chính là một mở rộng trường. Ví dụ đơn giản nhất là *mở rộng căn* – mở rộng xác định bởi đa thức dạng $$x^n = a$$. Như vậy, mở rộng căn không là gì khác hơn việc lấy căn của một số, hay một biểu thức. Với cách nhìn này, thì việc giải phương trình bằng căn thức chính là việc xây dựng liên tiếp các mở rộng căn để nhận được mở rộng cho bởi các nghiệm của phương trình đó.

Tiếp theo, Galois định nghĩa nhóm đối xứng của các trường này, chúng là các nhóm con của *nhóm các hoán vị* của các nghiệm.

### Đối xứng của phương trình bậc ba

Xét một phương trình bậc ba $$x^3 + ax^2 + bx + c = 0$$. *(Lưu ý: bản in ghi $$d = 0$$ ở dòng đầu nhưng các hệ thức Viète bên dưới dùng $$c$$.)* Giả sử $$x_1, x_2, x_3$$ là ba nghiệm của nó. Theo định lý Viète, ta có

$$\begin{aligned}
-a &= x_1 + x_2 + x_3, \\
b &= x_1 x_2 + x_2 x_3 + x_3 x_1, \\
-c &= x_1 x_2 x_3.
\end{aligned}$$

Ta nói, $$a, b, c$$ là các *đa thức đối xứng cơ bản* theo các nghiệm $$x_1, x_2, x_3$$. Nhắc lại rằng một đa thức theo ba biến $$x_1, x_2, x_3$$ được gọi là *đối xứng* nếu nó không thay đổi khi ta hoán vị các biến. Các bạn học sinh có thể chứng minh được rằng mọi đa thức đối xứng theo các biến $$x_1, x_2, x_3$$ đều viết được dưới dạng các đa thức theo $$a, b$$ và $$c$$. Ví dụ:

$$\begin{aligned}
x_1^2 + x_2^2 + x_3^2 &= (x_1 + x_2 + x_3)^2 - 2(x_1 x_2 + x_2 x_3 + x_3 x_1) \\
&= a^2 - 2b.
\end{aligned}$$

Chúng ta có các hoán vị như sau của ba biến số $$x_1, x_2, x_3$$:

- *Hoán vị đồng nhất*, nghĩa là hoán vị không thay đổi biến số nào;
- *Chuyển vị* – hoán vị hai biến số cho nhau và giữ nguyên biến còn lại; có ba hoán vị như thế:

$$(x_1 \to x_2 \to x_1); \quad (x_2 \to x_3 \to x_2); \quad (x_1 \to x_3 \to x_1).$$

- *Hoán vị vòng quanh*:

$$(x_1 \to x_2 \to x_3 \to x_1) \quad \text{và} \quad (x_1 \to x_3 \to x_2 \to x_1).$$

Sáu hoán vị khác nhau của ba biến $$x_1, x_2, x_3$$ lập thành một “nhóm” – nghĩa là ta có thể *kết hợp* hai hoán vị để có một hoán vị mới, hay *đảo ngược* một hoán vị.

Chúng ta có khái niệm *nhóm con* – tập con của nhóm mà trong đó có thể thực hiện hai phép toán nêu trên. Ví dụ, mỗi chuyển vị cùng với hoán vị đồng nhất lập thành một nhóm con trong $$S_3$$, vì đảo ngược của một phép chuyển vị là chính nó.

Tương tự, các hoán vị vòng quanh $$(x_1 \to x_2 \to x_3 \to x_1)$$ và $$(x_1 \to x_3 \to x_2 \to x_1)$$ cùng với hoán vị đồng nhất cũng lập thành một nhóm con có 3 phần tử. Thật vậy, hoán vị ngược của hoán vị vòng quanh

$$(x_1 \to x_2 \to x_3 \to x_1)$$

chính là hoán vị vòng quanh

$$(x_1 \to x_3 \to x_2 \to x_1).$$

Ta sẽ ký hiệu nhóm các hoán vị của ba biến là $$S_3$$, còn nhóm con các hoán vị vòng quanh là $$A_3$$. Để đơn giản, thay vì xét hoán vị của các biến $$x_1, x_2, x_3$$, ta xét hoán vị của các số $$1, 2, 3$$, và hoán vị $$(1 \to 2 \to 3 \to 1)$$ sẽ được ký hiệu là $$(1, 2, 3)$$, còn hoán vị $$(1 \to 2 \to 1)$$ sẽ được ký hiệu là $$(1, 2)$$, v.v. Vậy ta có:

$$A_3 = \{(1), (1, 2, 3), (1, 3, 2)\}.$$

Theo Galois thì *mỗi phương trình bậc ba sẽ có một nhóm đối xứng, là nhóm con của $$S_3$$*.

### Biệt thức và mở rộng trường

Xét biểu thức

$$\Delta := (x_1 - x_2)(x_2 - x_3)(x_3 - x_1),$$

được gọi là *biệt thức* của phương trình bậc ba *(ta thấy $$\Delta \neq 0$$ khi và chỉ khi các nghiệm đôi một khác nhau, nên được gọi là “biệt thức”)*, tương tự như trong trường hợp phương trình bậc hai. Nhận xét rằng $$\Delta^2$$ là một đa thức đối xứng theo $$x_1, x_2, x_3$$, còn $$\Delta$$ không phải là đa thức đối xứng, nhưng nó không thay đổi nếu ta hoán vị vòng quanh các biến, nói cách khác, $$\Delta$$ đối xứng đối với nhóm $$A_3$$.

> Biệt thức $$\Delta$$ là đối xứng đối với nhóm con $$A_3$$ của nhóm $$S_3$$.

Bạn đọc có thể dễ dàng kiểm tra rằng trong $$S_3$$ chỉ có cả thảy bốn nhóm con thực sự và không tầm thường *(nhóm con luôn chứa phần tử đơn vị; nhóm con chỉ bao gồm duy nhất phần tử đơn vị được gọi là nhóm con tầm thường)*, đó là nhóm $$A_3$$ cùng với ba nhóm con, mỗi nhóm bao gồm phép chuyển vị và hoán vị đồng nhất, đã nêu ở trên.

> Điểm đặc biệt của $$A_3$$ là nó là nhóm con *chuẩn tắc* trong $$S_3$$. Nôm na là ta có thể xác định “nhóm thương $$S_3 / A_3$$”. Khái niệm nhóm con chuẩn tắc được Galois đưa ra và sử dụng nó để nghiên cứu tính giải được của các phương trình đại số. Ngày nay nó là một khái niệm cơ bản của lý thuyết nhóm.

Lý thuyết Galois cho ta biết: *các nghiệm của phương trình bậc ba có thể biểu diễn được bằng căn thức qua $$\Delta$$ và các hệ số của đa thức.* Cụ thể hơn, do $$A_3$$ là nhóm *cyclic* cấp 3 và $$S_3 / A_3$$ là nhóm *cyclic* cấp 2, từ đó:

- *$$\Delta$$ có thể biểu diễn bằng biểu thức chứa căn bậc hai của các hệ số của đa thức;*
- *Các nghiệm có thể biểu diễn bằng biểu thức chứa căn bậc ba của $$\Delta$$ và các hệ số của đa thức.*

Công thức biểu diễn $$\Delta^2$$ theo $$a, b, c$$ tương đối phức tạp. Để đơn giản, ta sẽ biến đổi phương trình ban đầu về dạng rút gọn, trong đó hệ số của $$x^2$$ bằng $$0$$:

$$x^3 + px - q = 0.$$

Như vậy ta có $$x_1 + x_2 + x_3 = 0$$, hay $$x_3 = -(x_1 + x_2)$$. Ta sẽ viết biệt thức ở dạng $$\Delta = A - B$$, trong đó $$A, B$$ cũng là các đa thức đối xứng đối với nhóm $$A_3$$:

$$\begin{aligned}
A &= x_1 x_2^2 + x_2 x_3^2 + x_3 x_1^2, \\
B &= x_1^2 x_2 + x_2^2 x_3 + x_3^2 x_1.
\end{aligned}$$

Ta có

$$\begin{aligned}
A &= x_2^3 - x_1^3 + 3x_1 x_2^2; \\
B &= x_1^3 - x_2^3 + 3x_1^2 x_2.
\end{aligned}$$

Từ đó

$$\begin{aligned}
A + B &= -3q; \\
\Delta^2 = (A - B)^2 &= -(4p^3 + 27q^2).
\end{aligned}$$

Vậy, $$\Delta = \pm\sqrt{-(4p^3 + 27q^2)}$$ *(trong bản in viết nhầm dấu trừ bên ngoài thành $$\pm\sqrt{4p^3 + 27q^2}$$, nhưng dòng sau dùng $$\Delta$$ với thừa số $$i$$ ở mẫu số)* và

$$A = \frac{-3q + \Delta}{2}; \quad B = \frac{-3q - \Delta}{2}.$$

### Làm thế nào để tính được các nghiệm từ $$\Delta$$?

Lý thuyết Galois nói rằng các nghiệm sẽ là những đa thức theo căn bậc ba của một đa thức bậc nhất theo $$\Delta$$. Thay vì sử dụng $$\Delta$$, ta sẽ sử dụng hai giá trị $$A$$ và $$B$$.

Gọi $$\xi$$ là căn bậc ba phức của đơn vị:

$$\xi = \frac{1 + i\sqrt{3}}{2}, \quad \xi^2 = \frac{1 - i\sqrt{3}}{2}.$$

*(Lưu ý: với $$\xi = \frac{-1 + i\sqrt{3}}{2}$$ thì $$1 + \xi + \xi^2 = 0$$ và $$\xi^3 = 1$$; bản in ghi dấu cộng ở tử số là lỗi in ấn nhỏ.)*

Chú ý rằng $$1 + \xi + \xi^2 = 0$$, từ đó ta có

$$\begin{aligned}
A - \xi B &= \xi^2(\xi x_1 - x_2)^3 \\
A - \xi^2 B &= \xi(\xi^2 x_1 - x_2)^3.
\end{aligned}$$

Nhớ rằng $$\xi^3 = 1$$, nên khai căn và trừ theo vế ta có ngay

$$(\xi - \xi^2)x_1 = \sqrt[3]{\xi A - \xi^2 B} - \sqrt[3]{\xi^2 A - \xi B}.$$

Từ đó

$$x_1 = \sqrt[3]{\frac{q}{2} - \frac{\Delta}{6i\sqrt{3}}} + \sqrt[3]{\frac{q}{2} + \frac{\Delta}{6i\sqrt{3}}}.$$

Sau khi thế giá trị của $$\Delta$$ vào, ta nhận được công thức Cardano–Tartaglia.

## 5. Lời kết

Bạn đọc có thể cảm nhận rằng việc giải phương trình bậc ba theo Lý thuyết Galois hóa ra còn phức tạp hơn cách giải trước đó của del Ferro, Tartaglia hay Cardano. Đúng vậy. Mục đích của Lý thuyết Galois không phải là đưa ra lời giải cho các phương trình mà là hiểu bản chất của việc giải phương trình bằng căn thức cũng như tính giải được (bằng căn thức) của một phương trình cụ thể. Galois, trên cơ sở các thành tựu của các nhà toán học tiền bối, đã chỉ ra bản chất của việc giải phương trình đại số là quá trình mở rộng các trường số thông qua việc bổ sung các nghiệm, và nhìn thấy các đối xứng của phương trình từ các trường số này.

Trong mục trước chúng ta đã minh họa lý thuyết Galois thông qua việc giải phương trình bậc ba. Cụ thể, ta sử dụng yếu tố trung gian là biệt thức, mà bình phương của nó biểu diễn được như đa thức qua các hệ số của phương trình ban đầu. Bước tiếp theo là mô tả các nghiệm thông qua biệt thức. Bản chất của quá trình này được thể hiện trong cấu trúc của nhóm $$S_3$$. Ta cũng có thể thực hiện phương pháp tương tự cho nhóm $$S_4$$ để giải phương trình bậc bốn. Tuy nhiên, nhóm $$S_5$$ quá phức tạp – nó không giải được, và do đó, phương trình bậc năm nói chung không giải được. Điều này cũng đúng với tất cả các nhóm hoán vị bậc cao hơn.

## Tài liệu tham khảo

1. Raymond G. Ayoub, *Paolo Ruffini’s Contributions to the Quintic*, Archive for History of Exact Sciences, Vol. 23, No. 3 (30.XII.1980), pp. 253 – 277.
2. J. J. O’Connor và E. F. Robertson, *Mac Tutor History of Mathematics*, [https://mathshistory.st-andrews.ac.uk/](https://mathshistory.st-andrews.ac.uk/)
3. Heinz Klaus Strick, *Girolamo Cardano & Niccolò Tartaglia*, [https://www.spektrum.de/wissen/girolamo-cardano-1501-1576-und-Niccolo-tartaglia-1500-1557/1160795](https://www.spektrum.de/wissen/girolamo-cardano-1501-1576-und-Niccolo-tartaglia-1500-1557/1160795)
4. Ngô Việt Trung, *Lý thuyết Galois*, NXB ĐHQG 2006.
5. Wikipedia, [https://en.wikipedia.org/wiki/](https://en.wikipedia.org/wiki/)
