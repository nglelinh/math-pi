---
layout: pi_article
issue_slug: "tap6-so01-02"
volume: 6
issue: "1-2"
year: 2022
slug: "dinh-ly-green-tao-va-nhung-bi-mat-khac-cua-so-nguyen-to"
section: "Đường vào Toán học"
title: "Định lý Green-Tao và những bí mật khác của số nguyên tố"
author: "Michel Waldschmidt (Dịch: Nguyễn Hoàng Thạch)"
pages: "8–11"
lang: vi
permalink: /pi/tap6-so01-02/dinh-ly-green-tao-va-nhung-bi-mat-khac-cua-so-nguyen-to/
---

*Michel Waldschmidt[^1]*  
*(Người dịch: Nguyễn Hoàng Thạch)*[^*]

[^*]: © Société Mathématique de France/Société de Mathématiques Appliquées et Industrielles/Société Française de Statistiques/Fondation des Sciences Mathématiques de Paris 2013. *Translation of Mathématiques, l’explosion continue* originally published in French by SMF/SMAI/SFdS/FSMP 2013.
[^1]: Giáo sư Danh dự, Đại học Pierre và Marie Curie (Paris).

*Mặc dù đã được các nhà toán học quan tâm từ thời cổ đại, ngày nay các số nguyên tố vẫn còn nguyên sự quyến rũ. Chỉ cần cộng trừ chúng với nhau, ta đã có được vô số bài toán, trong đó có nhiều bài toán mở trong suốt một thời gian dài, thậm chí có những bài vẫn chưa có lời giải.*

Chỉ dùng số $$1$$ và dấu $$+$$, ta có thể dễ dàng tạo được mọi số nguyên dương: chỉ cần viết mỗi số nguyên dương $$n$$ dưới dạng $$1 + 1 + \dots + 1$$, với $$n$$ ký tự $$1$$ và $$(n-1)$$ ký tự $$+$$.

Ta hãy thay phép cộng bởi phép nhân và ký tự $$+$$ bởi ký tự $$\times$$ (hoặc $$\cdot$$). Để viết mọi số nguyên dương dưới dạng tích, ta cần những *viên gạch* đóng vai trò của số $$1$$ đối với phép cộng. Những viên gạch này là các *số nguyên tố*, là các số không thể viết được thành tích của các số nguyên dương nhỏ hơn. Mỗi số nguyên dương lớn hơn hoặc bằng $$2$$ là tích, một cách duy nhất (sai khác một hoán vị), của các số nguyên tố: đó chính là *định lý cơ bản của số học*. Ví dụ: $$4200 = 2 \times 2 \times 2 \times 3 \times 5 \times 5 \times 7$$.

### Những số lớn tùy ý

Những số nguyên tố đầu tiên là $$2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, \dots$$

Phần đầu của danh sách này có thể được tìm thấy trên mạng, trong *bách khoa toàn thư về các dãy số nguyên*[^2], một mỏ vàng thông tin cho những câu hỏi kiểu này. Các số lớn hơn $$1$$ mà không phải nguyên tố được gọi là *hợp số*. Những hợp số đầu tiên là $$4, 6, 8, 9, 10, 12, 14, 15, 16, \dots$$

[^2]: *The On-Line Encyclopedia of Integer Sequences*: `https://oeis.org/` – *Pi*.

Danh sách thứ hai này chứa tất cả các số chẵn bắt đầu từ $$4$$. Vì vậy có thể dễ dàng viết ra một hợp số lớn tùy ý. Trong khi đó, viết ra một số nguyên tố lớn tùy ý lại là một việc chúng ta vẫn chưa biết cách làm.

Số nguyên tố lớn nhất được biết đến tại thời điểm của bài viết này là $$2^{57885161} - 1$$, với $$17425170$$ chữ số trong hệ thập phân[^3]. Nếu mỗi cm viết được hai chữ số, thì khi được viết ra, số này sẽ dài đến $$87\text{ km}$$!

[^3]: Bài viết gốc được đăng vào tháng 5/2013. Hiện tại (tháng 1/2022), số này đứng thứ tư trong danh sách các số nguyên tố lớn nhất được biết đến. Số đang giữ kỷ lục là $$2^{82589933} - 1$$, có $$24862048$$ chữ số – *Pi*.

$$2^{57885161} - 1 = 581887266232\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots\dots071724285951$$

Tuy nhiên, từ thời Euclid người ta đã biết là danh sách các số nguyên tố kéo dài vô tận: *có vô hạn các số nguyên tố*. Như vậy, dãy các số nguyên tố là một ví dụ về các dãy số ta biết là vô hạn, nhưng không biết cách chỉ rõ những số hạng lớn tùy ý.

### Những tính chất cộng tính lạ kỳ

Như ta đã thấy, sự xuất hiện của số nguyên tố trong số học bắt nguồn từ phép nhân. Do đó, việc tìm hiểu các tính chất cộng tính của chúng có vẻ là một ý tưởng kỳ cục. Tuy nhiên, nó lại dẫn đến những bài toán sâu sắc, mà việc nghiên cứu chúng dẫn đến những lý thuyết công phu vô cùng phong phú, đòi hỏi những công cụ toán học phức tạp. Điều quyến rũ hơn cả là lý thuyết này vẫn đang tiếp tục phát triển. Nó giúp giải quyết nhiều câu hỏi mở, nhưng nó vẫn chưa đủ mạnh để trả lời một số câu hỏi có phát biểu rất đơn giản.

Cộng hai số nguyên tố với nhau, ta thu được bảng sau đây:

| $$p$$ | $$2$$ | $$3$$ | $$5$$ | $$7$$ | $$11$$ | $$13$$ | $$17$$ | $$19$$ | $$23$$ | $$29$$ | $$31$$ | $$37$$ | $$\dots$$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $$p+2$$ | $$4$$ | $$5$$ | $$7$$ | $$9$$ | $$13$$ | $$15$$ | $$19$$ | $$21$$ | $$25$$ | $$31$$ | $$33$$ | $$39$$ | $$\dots$$ |
| $$p+3$$ | $$5$$ | $$6$$ | $$8$$ | $$10$$ | $$14$$ | $$16$$ | $$20$$ | $$22$$ | $$26$$ | $$32$$ | $$34$$ | $$40$$ | $$\dots$$ |
| $$p+5$$ | $$7$$ | $$8$$ | $$10$$ | $$12$$ | $$16$$ | $$18$$ | $$22$$ | $$24$$ | $$28$$ | $$34$$ | $$36$$ | $$42$$ | $$\dots$$ |
| $$p+7$$ | $$9$$ | $$10$$ | $$12$$ | $$14$$ | $$18$$ | $$20$$ | $$24$$ | $$26$$ | $$30$$ | $$36$$ | $$38$$ | $$44$$ | $$\dots$$ |
| $$p+11$$ | $$13$$ | $$14$$ | $$16$$ | $$18$$ | $$22$$ | $$24$$ | $$28$$ | $$30$$ | $$34$$ | $$40$$ | $$42$$ | $$48$$ | $$\dots$$ |
| $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ | $$\dots$$ |

Những số lẻ duy nhất trong bảng đều nằm ở hàng đầu tiên (ứng với $$p+2$$) và cột đầu tiên (ứng với $$2+p$$). Thật vậy, tổng của hai số lẻ phải là một số chẵn. Vì $$2$$ là số nguyên tố chẵn duy nhất, mọi tổng lẻ của hai số nguyên tố là tổng của $$2$$ và một số nguyên tố lẻ, và mọi tổng khác đều là chẵn.

Điều đáng chú ý là có vẻ như bảng này chứa tất cả các số chẵn bắt đầu từ $$4$$. Nhiều số chẵn có thể nhận được bằng nhiều cách khác nhau, chẳng hạn $$10 = 5+5 = 7+3$$, $$14 = 7+7 = 3+11, \dots$$.

Giả thuyết rằng mọi số chẵn lớn hơn hoặc bằng $$4$$ đều viết được thành tổng của hai số nguyên tố được gọi là *bài toán Goldbach*. Nó được Euler đưa ra năm 1742 trong một bức thư trả lời Goldbach; trong bức thư trước đó, Goldbach phỏng đoán rằng mọi số tự nhiên lớn hơn hoặc bằng $$7$$ đều là tổng của ba số nguyên tố. Bài toán thứ hai yếu hơn bài toán đầu tiên, một chứng minh đã được Harald Helfgott công bố năm 2013[^4]. Nhưng bài toán Goldbach cho tổng hai số vẫn là một bài toán mở và là nguồn gốc của nhiều nghiên cứu trong suốt ba thế kỷ. Đó là một bài toán khó, từ nó đã nảy sinh nhiều lý thuyết phức tạp có những ứng dụng khác. Chẳng hạn, lý thuyết số cộng tính là một lý thuyết nghiên cứu về các tổng của các số nguyên trong một tập hợp nào đó (ở đây là tập hợp các số nguyên tố).

[^4]: Chứng minh này hiện vẫn đang được kiểm tra – *Pi*.

### Hiệu của hai số nguyên tố: một nguồn câu hỏi lý thú

Một cách khác để kết hợp các số nguyên tố với phép cộng là xem xét hiệu của các số nguyên tố liên tiếp.

Dãy các số nguyên tố là $$(p_1, p_2, p_3, \dots) = (2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37, \dots)$$ và dãy $$(p_n - p_{n-1})$$ các hiệu của hai số nguyên tố liên tiếp là $$1, 2, 2, 4, 2, 4, 2, 4, 6, 2, 6, \dots$$.

Có thể dễ dàng nhận thấy là ngoại trừ giá trị đầu tiên là $$1$$, tất cả các giá trị khác đều chẵn: đó là vì $$2$$ là số nguyên tố chẵn duy nhất. Liệu có vô hạn giá trị bằng $$2$$ trong dãy này không? Chúng ta vẫn chưa biết câu trả lời; đó là giả thuyết về các *cặp số nguyên tố sinh đôi* (hay *sánh đôi*). Giả thuyết này được phát biểu như sau: *Tồn tại vô số các số nguyên tố $$p$$ sao cho $$p+2$$ cũng là một số nguyên tố.*

Ta biết rằng dãy các hiệu của hai số nguyên tố liên tiếp không bị chặn: tồn tại những “hố” lớn tùy ý (các “hố” giữa các số nguyên tố đã được nghiên cứu từ thời Legendre và Gauss). Người ta cũng biết cách ước lượng độ lớn trung bình của các khoảng trống đó, nhờ *Định lý về các số nguyên tố*, được Hadamard và de la Vallée Poussin chứng minh năm 1896. Từng có một truyền thuyết rằng nhà toán học nào chứng minh được định lý này sẽ trường sinh bất tử. Một cách nào đó, Jacques Hadamard (1865 – 1963) và Charles de la Vallée Poussin (1866 – 1962) đã ghi tên mình vào lịch sử với định lý này, nhưng hai ông cũng hiện thực hóa lời tiên tri một cách trọn vẹn nhất có thể, vì cả hai đều sống gần trăm tuổi.

Gần đây hơn, đã có những bước tiến mới trong việc tìm hiểu về khoảng trống giữa các số nguyên tố. Giả thuyết Bertrand, được Chebyshev chứng minh vào những năm 1850, khẳng định rằng giữa một số tự nhiên và số gấp đôi nó luôn có một số nguyên tố. Thay vì nhân với $$2$$, ta có thể lấy một thừa số $$c > 1$$ bất kỳ: với $$n$$ đủ lớn, luôn có một số nguyên tố $$p$$ nằm giữa $$n$$ và $$cn$$. Điều này cho biết thêm thông tin về khoảng cách giữa hai số hạng liên tiếp của dãy các số nguyên tố. Định lý về các số nguyên tố chỉ ra cụ thể rằng khoảng cách giữa số nguyên tố thứ $$n$$, $$p_n$$, và số nguyên tố tiếp theo, $$p_{n+1}$$, có độ lớn cỡ $$\ln p_n$$, lô-ga-rít tự nhiên của $$p_n$$.

Năm 2013, Yitang Xang[^*] chứng minh rằng tồn tại vô hạn các cặp số nguyên tố có khoảng cách nhỏ hơn 70 triệu.

[^*]: Trong bài gốc ghi là Yitang Xang (Yitang Zhang).

Kết quả này vẫn còn cách đích rất xa, nếu chúng ta nghĩ đến giả thuyết về các số nguyên tố sinh đôi ở trên, mà theo đó hiệu của hai số nguyên tố liên tiếp bằng $$2$$ vô hạn lần. Nhưng nó đã là một bước tiến lớn so với những gì ta biết trước đó.

### Cấp số cộng

Nghiên cứu về hiệu giữa các số nguyên tố có thể được tổng quát hóa theo một cách khác, bằng cách tìm hiểu các cấp số cộng gồm các số nguyên tố. Một dãy số tạo thành một *cấp số cộng* nếu hiệu giữa hai số hạng liên tiếp là hằng số, giá trị này được gọi là *công sai*[^5] của dãy số.

[^5]: Nghĩa là “hiệu chung” – *Pi*.

Ví dụ, dãy $$5, 11, 17, 23, 29$$ là một cấp số cộng gồm $$5$$ số hạng và có công sai bằng $$6$$. Dãy số $$7, 37, 67, 97, 127, 157$$ là một cấp số cộng gồm $$6$$ số hạng với công sai bằng $$30$$ và dãy $$199, 409, 619, 829, 1039, 1249, 1459, 1669, 1879, 2089$$ là một cấp số cộng gồm $$10$$ số hạng với công sai bằng $$210$$. Trong cả ba ví dụ này, các số hạng của các dãy số đều là các số nguyên tố.

Cấp số cộng gồm toàn các số nguyên tố dài nhất được biết một cách tường minh có $$26$$ số hạng, với công sai bằng $$23681770 \times 223092870$$. Số hạng tổng quát của dãy là $$43142746595714191 + 23681770 \times 223092870 n$$, với $$n$$ nhận các giá trị từ $$0$$ đến $$25$$. Dãy này được tìm ra bởi Benoit Perichon.

Có hay không những cấp số cộng với độ dài tùy ý chỉ gồm các số nguyên tố? Đây là một bài toán mở trong suốt một thời gian dài, một thách thức nữa đối với các nhà toán học. Một lời giải cuối cùng đã được đưa ra năm 2004, kết quả của sự hợp tác giữa hai nhà toán học Ben Green và Terence Tao. Định lý của họ trả lời rằng: tồn tại những cấp số cộng với độ dài tùy ý và chỉ gồm các số nguyên tố. Chứng minh của họ không phải là một chứng minh xây dựng, nghĩa là định lý không cho biết làm thế nào để tạo ra một dãy như thế!

**Để biết thêm về nội dung**

Tenenbaum G., Mendes–France M., (1997). *Les Nombres premiers*; Presses Universitaires de France (PUF), coll. Que Sais–je.

Ribenboim P., (2000). *Nombres premiers: mystères et records*; Presses Universitaires de France (PUF), coll. Mathématiques.

Hardy G.H., Wright E.M., (2008). *An Introduction to the Theory of Numbers*; Oxford Science Publications, sixth ed. Oxford: Oxford University Press. Revised by D. R. Heath–Brown and J. H. Silverman, With a foreword by Andrew Wiles.

**Trên web**

- `http://www.mersenne.org/`
- `http://primes.utm.edu/largest.html`
- `https://oeis.org/`
- `http://terrytao.wordpress.com/`
