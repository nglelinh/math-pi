---
layout: pi_article
issue_slug: "tap5-so05"
volume: 5
issue: "5"
year: 2021
slug: "bai-toan-basel"
section: "Lịch sử Toán học"
title: "Bài toán Basel"
author: "Hoàng Ngự Huấn"
pages: "53–56"
lang: vi
permalink: /pi/tap5-so05/bai-toan-basel/
---

*Hoàng Ngự Huấn (Đại học Mỏ Địa chất).*

Trong lịch sử toán học, có rất nhiều trường hợp một bài toán xuất hiện và không có lời giải trong hàng chục năm, thậm chí là hàng thế kỷ. Thông thường, quá trình giải những bài như vậy dẫn tới xuất hiện những ngành toán học mới.

Trong nội dung bài báo này, chúng ta sẽ đề cập tới bài toán có lịch sử như vậy. Đó là *bài toán Basel* về tính tổng các nghịch đảo của các số chính phương (tên gọi Basel xuất phát từ tên của một thành phố của Thụy Sĩ). Nó được nêu ra trước các nhà toán học châu Âu vào năm 1644, và không có lời giải tương ứng cho tới năm 1734, khi Leonhard Euler công bố công trình của mình. Sau đây chúng ta sẽ thấy, lời giải của Euler là một phát minh vĩ đại, mặc dù hàm lượng toán học chứa trong nó không vượt quá kiến thức sơ cấp về đại số.

### Bài toán

Bài toán Basel được phát biểu rất đơn giản: tìm giá trị chính xác của tổng vô hạn sau:

$$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \sum_{n=1}^{\infty} \frac{1}{n^2}.$$

Cũng giống như mọi chuỗi vô hạn khác, xuất hiện một câu hỏi: chuỗi có hội tụ về một giá trị cụ thể không? Trên thực tế, mặc dù các số hạng của nó tiến tới $$0$$, nhưng điều này cũng không đảm bảo tính hội tụ. Ví dụ, chuỗi điều hòa sau

$$1 + \frac{1}{2} + \frac{1}{3} + \dots = \sum_{n=1}^{\infty} \frac{1}{n}$$

có tổng là vô hạn, tức là phân kỳ, mặc dù các số hạng của chúng tiến tới $$0$$ khi $$n$$ tiến tới vô cùng.

Sau đó, người ta đã chứng minh được rằng: chuỗi $$\sum_{n=1}^{\infty} \frac{1}{n^2}$$ hội tụ tới một số nhỏ hơn hai, còn cụ thể số đó là số nào thì cho đến lúc đó vẫn là câu hỏi mở.

### Hai đối thủ và thầy giáo của họ đều không thành công

Các nhà toán học tầm cỡ thế giới đầu tiên thử giải bài toán Basel là hai anh em người Thụy Sĩ: nhà toán học Jacob Bernoulli (1654 – 1705) và nhà toán học Johann Bernoulli (1667 – 1748). Lưu ý là bài toán mang tên Basel vì đây chính là thành phố quê hương của hai nhà toán học này. Anh em nhà Bernoulli là những người đầu tiên áp dụng phép tính vi phân để giải nó (họ đã học công cụ vi phân từ chính Gottfried Leibniz (1646 – 1716)). Đến năm 1690, hai anh em nhà Bernoulli đã trở thành những nhà toán học hàng đầu châu Âu. Rất đáng tiếc là thời điểm này hai anh em đã trở thành hai đối thủ kình địch, và mâu thuẫn đến độ muốn trừ khử nhau: họ có thể làm tất cả: nói dối, ăn cắp, sao chép bản quyền chỉ để chứng tỏ người này hơn người kia. Sự đối kháng và thù nghịch thậm chí còn không chấm hết ngay cả sau khi Jacob chết đi: người em Johann còn muốn công bố những công trình mà người anh chưa kịp công bố và nói là của mình; Johann cũng từ chối giúp đỡ việc công bố công trình của Jacob về lý thuyết xác suất vì lo sợ điều đó sẽ nâng uy tín của anh trai mình. Rất có thể, Johann chỉ đơn thuần là con người không tốt: khi con trai riêng của ông là Daniel giành được giải thưởng toán học (chính Johann cũng tranh cử giải này), ông đã đuổi Daniel ra khỏi nhà và tước quyền thừa kế của con trai mình.

Trong nhiều năm liền, anh em nhà Bernoulli cố gắng giải bài toán Basel, có lẽ một trong những động lực để họ đua tranh nhau là muốn chứng tỏ hơn người kia. Thế nhưng họ không thu được kết quả. Leibniz cũng đi tìm lời giải trong nhiều năm liền, nhưng cũng không thu được bất kỳ kết quả nào.

### Euler tham gia vào cuộc đua

Leonhard Euler (1707 – 1786) cũng sinh ra ở Basel. Điều thú vị là bố của ông biết Johann Bernoulli. Khi Euler 14 tuổi, ông mời Johann dạy con mình toán học. Johann đồng ý một cách bất đắc dĩ, nhưng sau đó nhanh chóng nhận ra rằng học trò mới của ông vượt trội hơn so với tất cả những người khác. Rất nhanh sau đó, vai trò được tráo đổi: Johann phải học từ chính Euler. Johann khuyên cha của Euler từ bỏ ý định nuôi dưỡng Euler thành mục sư, và thay vào đó là trở thành nhà toán học. Cũng nhờ uy tín của ông mà người cha đã đồng ý.

Sau một vài năm, Euler giữ chức sắc trong Viện hàn lâm Saint-Petersburg, nước Nga. Chính tại nơi đây, vào năm 1734, Euler đã tìm ra lời giải bài toán Basel. Kết quả là ngay lập tức, ông được coi là nhà toán học hàng đầu của châu Âu.

### Lời giải

Đầu tiên ta xem xét phương trình đại số bậc bốn như sau:

$$x^4 + a_1 x^3 + a_2 x^2 + a_3 x + a_4 = 0.$$

Giả sử rằng, nghiệm của nó là $$b, c, d$$ và $$e$$. Khi đó, ta có thể phân tích đa thức thành các nhân tử tuyến tính như sau:

$$(b - x)(c - x)(d - x)(e - x) = 0.$$

Nếu không có nghiệm nào bằng không, ta có thể viết lại dưới dạng sau:

$$\frac{(b - x)(c - x)(d - x)(e - x)}{bcde} = \left(1 - \frac{x}{b}\right)\left(1 - \frac{x}{c}\right)\left(1 - \frac{x}{d}\right)\left(1 - \frac{x}{e}\right) = 0.$$

Tiếp theo, chúng ta có đa thức với bậc vô cùng như sau:

$$\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$$

Những chuỗi đặc biệt như trên được công bố bởi Newton, ta cũng có thể dễ dàng thu được khai triển trên bằng công cụ giải tích. Ở đây, ta sẽ giả định là nó đúng. Chia cả hai vế cho $$x$$ tổng trở thành:

$$\frac{\sin x}{x} = 1 - \frac{x^2}{3!} + \frac{x^4}{5!} - \frac{x^6}{7!} + \dots \tag{1}$$

Chúng ta đã biết rằng, hàm $$\sin x$$ có các nghiệm là $$0, \pm\pi, \pm 2\pi, \dots$$ Ý tưởng đầu tiên của Euler là: ta có thể khai triển thành nhân tử đối với đa thức có bậc vô cùng:

$$\frac{\sin x}{x} = \left(1 - \frac{x}{\pi}\right)\left(1 + \frac{x}{\pi}\right)\left(1 - \frac{x}{2\pi}\right)\left(1 + \frac{x}{2\pi}\right)\left(1 - \frac{x}{3\pi}\right)\left(1 + \frac{x}{3\pi}\right)\dots$$

Để ý rằng mỗi cặp nhân tử có thể rút gọn lại theo hằng đẳng thức đáng nhớ $$(a - b)(a + b) = a^2 - b^2$$. Vì thế ta có thể viết lại:

$$\frac{\sin x}{x} = \left(1 - \frac{x^2}{\pi^2}\right)\left(1 - \frac{x^2}{4\pi^2}\right)\left(1 - \frac{x^2}{9\pi^2}\right)\dots \tag{2}$$

Tiếp đó, Euler coi rằng tổng vô hạn (1) và tích vô hạn (2) bằng nhau! (Hãy chú ý tới các mẫu số trong tích trên: chúng chứa bình phương của các số tự nhiên và cho ta liên tưởng tới tổng các bình phương nghịch đảo.)

Mặc dù tích chứa vô hạn các nhân tử, nhưng ta vẫn có thể làm rõ được hệ số của mỗi lũy thừa của $$x$$. Ta có thể xem xét qua ví dụ cụ thể là tích hữu hạn sau:

$$(a + b)(c + d)(e + f) = ace + acf + ade + adf + bce + bcf + bde + bdf.$$

Mỗi số hạng trong tổng thu được sau khi phá ngoặc: ví dụ như $$ace$$ bằng tích các số hạng đầu tiên trong mỗi dấu ngoặc. Và Euler phát hiện ra rằng: trong tích vô hạn trên, số hạng chứa $$x^2$$ bằng:

$$\left(-1 - \frac{1}{4} - \frac{1}{9} - \frac{1}{16} - \dots\right)\left(\frac{1}{\pi^2}\right) x^2.$$

Hơn nữa, tích vô hạn bằng tổng vô hạn, nên hệ số của $$x^2$$ là $$-\frac{1}{3!} = -\frac{1}{6}$$. Cho hai biểu thức của hệ số bằng nhau và cùng nhân với $$-\pi^2$$, ta thu được:

$$1 + \frac{1}{2^2} + \frac{1}{3^2} + \dots = \frac{\pi^2}{6} = 1{,}644934066848\dots$$

Như vậy sau 90 năm, bài toán được giải và nó là một trong những kết quả kỳ lạ và rất đỗi ngạc nhiên của toán học. Chúng ta liên hệ số $$\pi$$ với đường tròn, thế nhưng trong bài toán Basel thì là với chuỗi các nghịch đảo của số chính phương. Có lẽ đây cũng là một trong những lý do làm hàm $$\sin x$$ khác biệt trong lượng giác? Khi Johann Bernoulli nhìn thấy lời giải của Euler, ông đã phải thốt lên: "Giá mà anh trai tôi còn sống để được chiêm ngưỡng nó". Có lẽ, Johann đã nhẹ nhõm đi nhiều cùng năm tháng.

Không chỉ dừng lại ở đấy, trong công trình lịch sử của mình, bằng phương pháp tương tự, Euler đã chỉ ra rằng:

$$1 + \frac{1}{2^4} + \frac{1}{3^4} + \dots = \frac{\pi^4}{90},\qquad 1 + \frac{1}{2^6} + \frac{1}{3^6} + \dots = \frac{\pi^6}{945}.$$

Một câu hỏi tự nhiên xuất hiện: thế còn đối với tổng nghịch đảo của các lũy thừa bậc lẻ thì sao? Phương pháp nói trên không thể áp dụng được đối với các bậc lẻ. Trong suốt cuộc đời mình Euler đã nhiều lần thử tìm tổng của các chuỗi này, nhưng không đi đến kết quả nào. Cuối cùng, ông chỉ nói "bài toán khó". Khi mà Euler đã nói là bài toán khó, thì các nhà toán học thông thường có lẽ cũng không nên bận tâm tới việc đi tìm lời giải của nó. Và tất nhiên, cho tới ngày hôm nay, hơn 200 năm trôi qua, các tổng này vẫn chưa được tìm ra dạng đóng sơ cấp.

### Hệ quả

Những người có tư tưởng thực tế có thể đưa ra câu hỏi: phải chăng bao nhiêu công sức đổ ra để giải các bài toán trên nhưng lại không đem đến ứng dụng thực tế nào? Câu trả lời đơn giản là: bài toán trên xuất hiện trong lý thuyết số và trong lý thuyết này những câu hỏi tương tự không hề hiếm. Câu trả lời tao nhã hơn có thể là: lý thuyết số đôi khi cũng có con đường riêng trong thế giới thực. Một ví dụ tốt có thể lấy là định lý Fermat (được đưa ra năm 1640) và được biết đến với cái tên: Định lý Fermat nhỏ. Dựa trên kết quả của định lý này người ta xây dựng thuật toán mã hóa thông tin và được áp dụng trong Internet để truyền thông tin mật: chẳng hạn như số của thẻ tín dụng. Không có thuật toán này thì không thể có thương mại điện tử.

Quay lại bài toán Basel: sau này người ta thấy nó có mối liên hệ mật thiết với giả thuyết Riemann — cho tới ngày hôm nay vẫn là một trong những giả thuyết quan trọng mà chưa được giải đáp. Giả thuyết này được đưa ra vào năm 1859. Nó được coi là đúng nhưng vẫn chưa có ai có thể chứng minh được. Chúng ta cần một Leonhard Euler mới.

### Tài liệu tham khảo

1. Демьянов В. П. *Просто о неразрешимом. Бернхард Риман и его знаменитая нерешенная проблема в математике*. – Астрель, 2010.
2. Leonhard Euler biography.
3. Пойа Д. *Математика и правдоподобные рассуждения*. – Наука, 1975.
4. Euler, Leonhard. *De summis serierum reciprocarum*. Commentarii academiae scientiarum Petropolitanae (1740): 123–134.
5. Наварро Хоакин. *До предела чисел*, 2016.
6. *История математики*, Том III, 1972.
7. Антонио Дуран, 2014.
8. Вилейтнер Г. *История математики от Декарта до середины XIX столетия*. – М.: ГИФМЛ, 1960.
9. К. П. Кохась, *Сумма обратных квадратов*, Матем. просв., 2004, вып. 8, 142–163.
10. Фихтенгольц Г. М., 1966.
11. Cauchy A. L. *Cours d'analyse de l'École royale polytechnique*, 1821.
12. Bradley R. E., Sandifer C. E. *Cauchy's Cours d'analyse*, Springer, 2009.
13. Терещенко П. В. *Базельская задача и метод Коши и его обобщение*.
14. Robin Chapman. *Evaluating $$\zeta(2)$$*.
15. Жуков А. В. *Вездесущее число $$\pi$$*, М.: Издательство ЛКИ, 2007.
16. Leonhard Euler. *Institutiones calculi integralis*, Vol. 4, 1794.
