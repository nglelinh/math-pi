---
layout: pi_article
issue_slug: "tap7-so10"
volume: 7
issue: "10"
year: 2023
slug: "14-giai-cac-bai-toan-thuc-te-voi-phuong-thuc-thua-va-thieu"
section: "Diễn đàn Toán học"
title: "Giải các bài toán thực tế với phương thức thừa và thiếu"
author: "Nguyễn Hoàng Vũ"
pages: "58-62"
lang: vi
permalink: /pi/tap7-so10/14-giai-cac-bai-toan-thuc-te-voi-phuong-thuc-thua-va-thieu/
---

*Nguyễn Hoàng Vũ*[^1]

[^1]: Hà Nội.

Lưu Huy ($$220 - 280$$) là một nhà toán học Trung Quốc nổi tiếng với cuốn sách *Cửu chương toán thuật*. Trong đó, chương số $$7$$ mang tên *“Thừa và thiếu”* trình bày một phương pháp thú vị để giải các bài toán thực tế với nhiều ví dụ từ dễ đến khó. Bài viết này giới thiệu toàn bộ các bài tập trong chương này, trừ một số bài cuối là các bài toán tìm lời giải dạng gần đúng.

**Bài toán số 1.** Một nhóm người góp tiền mua hàng. Nếu mỗi người bỏ ra $$8$$ đồng thì thừa $$3$$ đồng. Nếu mỗi người bỏ ra $$7$$ đồng thì thiếu $$4$$ đồng. Hỏi có bao nhiêu người và họ bỏ ra bao nhiêu tiền?

*Phương pháp:* Để giải bài toán này, trước hết ta cần thiết lập công thức cho bài toán tổng quát:

- Mỗi người bỏ ra $$A$$ đồng thì mua được toàn bộ lượng hàng và thừa ra $$a$$ đồng.
- Mỗi người bỏ ra $$B$$ đồng thì khi mua toàn bộ lượng hàng sẽ thiếu $$b$$ đồng.

Phương pháp giải được tiến hành sao cho lượng tiền thừa và lượng tiền thiếu ở hai phát biểu bằng nhau. Ta lập luận như sau:

- Mỗi người bỏ ra $$Ab$$ đồng thì mua được $$b$$ lần lượng hàng và thừa ra $$ab$$ đồng.
- Mỗi người bỏ ra $$aB$$ đồng thì khi mua $$a$$ lần lượng hàng sẽ thiếu $$ab$$ đồng.

Khi cộng vào, lượng thừa và thiếu bằng nhau sẽ triệt tiêu hết, ta được: mỗi người bỏ ra $$Ab + aB$$ đồng thì mua được vừa đủ $$(a + b)$$ lần lượng hàng. Do đó số tiền thực tế mỗi người bỏ ra khi mua hàng là:

$$\frac{Ab + aB}{a + b}. \tag{1}$$

Ta nhận thấy khi số tiền mỗi người bỏ ra thay đổi từ $$A$$ thành $$B$$ thì tổng số tiền tất cả mọi người bỏ ra sẽ thay đổi từ thừa $$a$$ thành thiếu $$b$$, tức là giảm đi một lượng $$a + b$$. Do đó, số người là:

$$m = \frac{a + b}{A - B}.$$

Giá trị của lượng hàng sẽ bằng số tiền mỗi người bỏ ra nhân với số người, tức là:

$$\frac{Ab + aB}{a + b} \cdot \frac{a + b}{A - B} = \frac{Ab + aB}{A - B}.$$

Lưu Huy cũng trình bày một cách giải thứ hai cho dạng toán này. Trong đó, số người được tính theo lập luận như trên còn giá trị hàng hóa được tính trực tiếp theo $$n \cdot A - a$$ hoặc $$n \cdot B + b$$ *(bản gốc in $$n \cdot B - b$$)*.

Cách giải thứ hai này ngắn hơn nhưng cách giải thứ nhất sẽ trợ giúp chúng ta giải được những bài toán phức tạp hơn tiếp theo.

Việc cân bằng giữa đại lượng thừa và đại lượng thiếu là đặc trưng cơ bản của phương pháp này. Tên gọi đầy đủ của nó trong sách là “doanh bất túc thuật” (doanh: tràn đầy, bất túc: không đủ, thuật: phương pháp).

*Đáp số:* Với dữ liệu của bài toán số 1, ta có $$A = 8, a = 3, B = 7, b = 4$$. Thay vào công thức ta được số tiền mỗi người bỏ ra là $$\frac{53}{7}$$, số người là $$7$$, giá trị hàng hóa là $$53$$.

**Bài toán số 2.** Cùng mua gà, mỗi người trả $$9$$ thì thừa $$11$$, mỗi người trả $$6$$ thì thiếu $$16$$. Hỏi có bao nhiêu người và gà giá bao nhiêu.

*Đáp số:* Làm tương tự bài số 1, ta được đáp án là $$9$$ người và giá trị số gà là $$70$$.

Bài số 3 và bài số 4 tương tự bài số 1 và bài số 2 nhưng có sự xuất hiện của phân số. Bạn đọc có thể tự giải. Lưu Huy còn đưa ra phương pháp kết hợp việc quy đồng mẫu số vào trong quá trình giải, nhưng cách làm này phức tạp hơn và không quá cần thiết do học sinh đã quen thuộc với tính toán phân số nên sẽ không trình bày ở đây.

**Bài toán số 3.** Mỗi người bỏ ra $$\frac{1}{2}$$ đồng thì thừa $$4$$. Mỗi người bỏ ra $$\frac{1}{3}$$ đồng thì thiếu $$3$$. Hỏi có bao nhiêu người và giá mua là bao nhiêu?

**Bài toán số 4.** Hôm nay người ta cùng mua bò. Nếu cứ mỗi $$7$$ hộ trả chung $$190$$ thì thiếu $$330$$. Nếu mỗi $$9$$ hộ trả chung $$270$$ thì thừa $$30$$. Hỏi có bao nhiêu hộ và giá bò là bao nhiêu?

**Bài toán số 5.** Hôm nay người ta cùng mua vàng. Mỗi người bỏ ra $$400$$ thì thừa $$3400$$. Mỗi người bỏ $$300$$ thì thừa $$100$$. Hỏi có bao nhiêu người và giá vàng là bao nhiêu?

*Phương pháp:* Bắt đầu từ bài toán:

- Mỗi người bỏ ra $$A$$ đồng thì mua được toàn bộ lượng hàng và thừa ra $$a$$ đồng.
- Mỗi người bỏ ra $$B$$ đồng thì khi mua toàn bộ lượng hàng sẽ thừa $$b$$ đồng.

Lập luận như sau:

- Mỗi người bỏ ra $$Ab$$ đồng thì mua được $$b$$ lần lượng hàng và thừa ra $$ab$$ đồng.
- Mỗi người bỏ ra $$aB$$ đồng thì khi mua $$a$$ lần lượng hàng và thừa $$ab$$ đồng.

Thay vì cộng như trong bài số 1 thì ta tiến hành trừ để hai lượng tiền thừa ra triệt tiêu nhau. Bạn đọc có thể tự hoàn thiện các công thức còn thiếu để cho ra đáp số.

*Đáp số:* $$33$$ người, giá vàng là $$3800$$.

**Bài toán số 6.** Hôm nay người ta cùng mua cừu. Nếu mỗi người trả $$5$$ thì thiếu $$45$$. Nếu mỗi người trả $$7$$ thì thiếu $$3$$. Hỏi có bao nhiêu người và giá cừu là bao nhiêu.

*Phương pháp:* Bài toán thiếu và thiếu này tương tự như bài toán thừa và thừa, bạn đọc có thể tự giải.

**Bài toán số 7.** Hôm nay người ta cùng mua chó. Nếu mỗi người trả $$5$$ thì thiếu $$90$$. Nếu mỗi người trả $$50$$ thì vừa đủ. Hỏi có bao nhiêu người và giá chó là bao nhiêu?

*Phương pháp:* Bài toán thiếu và đủ này có thể được giải tương tự bài toán thừa thiếu theo cách 2 của bài số 1, với $$a = 0$$. Giá trị của số hàng có thể được tính trực tiếp theo công thức: $$n \cdot B$$.

*Đáp số:* Số người là $$\frac{90}{50 - 5} = 2$$. Giá chó là $$2 \cdot 50 = 100$$.

**Bài toán số 8.** Hôm nay người ta cùng mua lợn. Nếu mỗi người trả $$100$$ thì thừa $$100$$. Nếu mỗi người trả $$90$$ thì vừa đủ. Hỏi có bao nhiêu người và giá lợn là bao nhiêu?

*Phương pháp:* Bài toán thừa và đủ cũng tương tự bài toán thiếu và đủ, khi giải ta cho $$b = 0$$.

*Đáp số:* Số người là $$\frac{100}{100 - 90} = 10$$. Giá lợn là $$10 \cdot 90 = 900$$.

**Bài toán số 9.** Giả sử có một lượng gạo đã xát trong một cái thùng $$10$$ đấu, không rõ là có bao nhiêu gạo. Đổ đầy thùng bằng kê chưa xát. Sau khi xát được $$7$$ đấu cả gạo lẫn kê đã xát. Biết mỗi đấu kê chưa xát sau khi xát được $$6$$ thăng (đơn vị đo thể tích: $$1$$ đấu $$= 10$$ thăng). Hỏi ban đầu có bao nhiêu đấu gạo.

*Phương pháp:* Tuy phát biểu bài toán tương đối phức tạp, nhưng bài toán này có thể đưa về dạng thừa và thiếu, thừa và thừa hoặc thiếu và thiếu. Ta cần chọn hai giá trị bất kỳ cho số gạo ban đầu trong thùng để tiến hành thiết lập các giả định.

- Giả sử ban đầu có $$1$$ đấu gạo xát rồi trong thùng, vậy có $$9$$ đấu kê chưa xát. Sau khi xát được $$1$$ đấu gạo và $$5$$ đấu $$4$$ thăng kê. Tức là thiếu $$6$$ thăng so với thực tế.
- Giả sử ban đầu có $$3$$ đấu gạo xát rồi trong thùng, vậy có $$7$$ đấu kê chưa xát. Sau khi xát được $$3$$ đấu gạo và $$4$$ đấu $$2$$ thăng kê. Tức là thừa $$2$$ thăng so với thực tế.

Quy tất cả về thăng, ta được bài toán thừa và thiếu với $$A = 30, a = 2, B = 10, b = 6$$.

*Đáp số:* Dùng công thức để tính số tiền mỗi người phải đóng trong bài số 1, ta được số gạo ban đầu là:

$$\frac{30 \times 6 + 10 \times 2}{2 + 6} = 25 \text{ thăng}$$

tức $$2$$ đấu rưỡi.

*Nhận xét:* Trong bài toán số 1, cách giải đầu tiên sử dụng công thức $$(1)$$ có vẻ phức tạp hơn nhưng nó cho phép chúng ta tìm nhanh đáp án cho những bài toán phức tạp như bài toán số 9 này. Tùy vào các giá trị giả định mà ta thu được một trong ba dạng bài toán thừa và thiếu, thừa và thừa hoặc thiếu và thiếu.

*Mở rộng:* Thuật toán của Lưu Huy trong bài toán này thực tế là phương pháp nội suy cho hàm số tuyến tính $$y = ax + b$$. Trong một số trường hợp, $$a$$ và $$b$$ không xuất hiện trong đầu bài nhưng ta có thể tính được $$y$$ khi biết $$x$$ theo một phương thức khác nào đó như trên. Ta có thể chọn hai giá trị bất kỳ $$x_1, x_2$$ của $$x$$, tính các giá trị $$y_1, y_2$$ tương ứng rồi dùng nội suy để xác định giá trị $$x$$ sao cho $$y = 0$$ mà không cần tính trực tiếp $$a$$ và $$b$$. Ví dụ trong bài số 9 trên, $$x$$ là số đấu gạo ban đầu còn $$y$$ là mức độ chênh lệch giữa số đấu lương thực còn lại sau khi xát của trường hợp giả định so với thực tế. Trong khi đó, phương pháp giả thiết tạm mà nhiều sách tham khảo cho học sinh giỏi giới thiệu để giải các bài toán như bài *vừa gà vừa chó* dựa trên việc tìm một nghiệm thỏa mãn phương trình thứ nhất rồi thay đổi các biến nhưng vẫn giữ cho điều kiện này không đổi cho đến khi thỏa mãn điều kiện thứ hai. Với những trường hợp phức tạp hơn như bài số 9, việc suy luận tìm ra áp dụng phương pháp giả thiết tạm là tương đối khó trong khi phương pháp thừa và thiếu có thể được áp dụng một cách trực tiếp. Việc chọn hai giá trị nào để sử dụng cho phương pháp thừa và thiếu là bất kỳ. Ta cũng có thể sử dụng cách chọn giá trị của phương pháp giả thiết tạm (tất cả $$36$$ con vật toàn là gà hoặc toàn là chó trong bài *vừa gà vừa chó*): giả sử ban đầu $$10$$ đấu toàn là gạo, sau khi xát vẫn có $$10$$ đấu, thừa $$3$$ đấu so với thực tế; lại giả sử ban đầu tất cả là kê, sau khi xát được $$6$$ đấu, thiếu $$1$$ đấu so với thực tế. Khi đó: $$A = 100, a = 30, B = 0, b = 10$$. Cần chú ý rằng vào thời kỳ của Lưu Huy, toán học cổ Trung Quốc chưa có số $$0$$ đứng riêng biệt nên cách chọn như trên không xuất hiện trong chương $$7$$ của *Cửu chương toán thuật*.

> Về mặt lịch sử, phương pháp sử dụng hai dự đoán không chính xác để từ đó tìm kết quả đúng cũng xuất hiện trong các tài liệu Arab thời Trung Cổ, với tên gọi *al-khatā'ayn* (sai kép). Qua các công trình của Fibonacci, phương pháp này cũng xuất hiện ở châu Âu thế kỷ 13 cũng với tên gọi này.

Bài toán chuyển động cũng có thể quy về dạng toán thừa và thiếu bằng cách giả định như bài số 9. Những bài toán này có công thức giải trực tiếp thuận tiện hơn nhiều nhưng vẫn được trình bày ở đây làm tài liệu tham khảo cho bạn đọc (bài số 10 và bài số 11).

**Bài toán số 10.** Bức tường cao $$9$$ thước. Từ nóc tường, cây dưa mọc xuống dưới mỗi ngày $$7$$ tấc (đơn vị đo độ dài: $$1$$ thước $$= 10$$ tấc). Từ chân tường, cây mướp mọc lên mỗi ngày $$1$$ thước. Hỏi sau bao nhiêu ngày chúng gặp nhau, và khi đó mỗi dây dài (cao) bao nhiêu?

*Phương pháp:* Ta cũng chọn hai giá trị thời gian bất kỳ để xét tính thừa thiếu.

- Giả sử thời gian hai cây đã mọc là $$1$$ ngày. Mỗi cây lần lượt mọc được $$7$$ tấc và $$1$$ thước, tổng cộng là $$17$$ tấc, thiếu $$73$$ tấc so với chiều cao của tường.
- Giả sử thời gian hai cây đã mọc là $$10$$ ngày. Mỗi cây lần lượt mọc được $$70$$ tấc và $$10$$ thước, tổng cộng là $$170$$ tấc, thừa $$80$$ tấc so với chiều cao của tường.

Ta được bài toán thừa và thiếu với $$A = 1, a = 73, B = 10, b = 80$$.

*Đáp số:* Thời gian gặp nhau của hai cây là

$$\frac{1 \times 80 + 10 \times 73}{73 + 80} = 5\frac{5}{17} \text{ ngày.}$$

**Bài toán số 11.** Cây thứ nhất ngày đầu tiên mọc được $$3$$ thước. Cây thứ hai ngày đầu tiên mọc được một thước. Sau đó, mỗi ngày cây thứ nhất mọc một nửa so với ngày đầu còn cây thứ hai mọc gấp đôi ngày đầu. Hỏi sau bao lâu hai cây cao bằng nhau?

*Phương pháp:* Tương tự bài số 10 nhưng ta đem so khoảng cách đã mọc của cây thứ hai với cây thứ nhất. Nếu nhỏ hơn thì là thiếu, nếu dài hơn thì là thừa. Bạn đọc có thể tự giải theo hướng này.

*Đáp số:* $$2\frac{6}{13}$$ ngày.

**Bài toán số 12.** Giả sử rằng một đấu rượu tốt có giá $$50$$ đồng còn một đấu rượu thường có giá $$10$$ đồng. Một người mua tổng cộng hai đấu rượu với giá $$30$$ đồng. Hỏi có bao nhiêu rượu tốt và rượu thường đã được mua.

*Phương pháp:* Bài này tương tự bài số 9. Ta chọn hai giá trị cho lượng rượu tốt trong tổng số $$2$$ đấu rượu (ví dụ $$1$$ đấu và $$2$$ đấu) rồi so tổng số tiền với số tiền rượu trong thực tế ($$30$$ đồng).

*Đáp số:* $$2$$ thăng rưỡi rượu tốt, $$1$$ đấu $$7$$ thăng rưỡi rượu thường.

**Bài toán số 13.** Giả sử rằng $$5$$ cái bình lớn và $$1$$ cái bình nhỏ chứa được $$3$$ hộc, $$1$$ cái bình lớn và $$5$$ cái bình nhỏ chứa được $$2$$ hộc. Hỏi mỗi bình lớn hoặc bình nhỏ chứa được bao nhiêu. (Chú thích: $$1$$ hộc $$= 10$$ đấu).

*Phương pháp:* Lưu Huy đưa bài toán này về dạng thừa và thiếu như sau:

- Giả sử bình lớn chứa được $$5$$ đấu, bình nhỏ cũng sẽ là $$5$$ đấu (do $$5$$ lớn $$+ 1$$ nhỏ chứa được $$3$$ hộc). Khi đó $$1$$ lớn $$+ 5$$ nhỏ sẽ chứa được $$3$$ hộc, nhiều hơn $$10$$ đấu so với thực tế ($$2$$ hộc).
- Tương tự, nếu bình lớn chứa được $$5$$ đấu rưỡi (tức $$5$$ đấu $$5$$ thăng) thì $$1$$ lớn $$+ 5$$ nhỏ sẽ bị thiếu $$2$$ đấu so với thực tế ($$2$$ hộc).

Bạn đọc có thể tự giải tiếp phần sau.

*Đáp số:* Bình lớn chứa được $$\frac{13}{24}$$ hộc. Bình nhỏ chứa được $$\frac{7}{24}$$ hộc.

**Bài toán số 14.** Giả sử có $$3$$ đấu sơn. Cứ $$3$$ thăng sơn đổi được $$4$$ thăng dầu, cứ $$4$$ thăng dầu trộn được với $$5$$ thăng sơn. Từ lượng sơn ban đầu, lấy ra một phần để đổi dầu đủ để trộn hết với lượng sơn còn lại. Hỏi phải lấy bao nhiêu sơn để đổi, thu được bao nhiêu dầu và trộn với bao nhiêu sơn?

*Phương pháp:* Tương tự bài số 9, giả sử hai giá trị khác nhau cho lượng sơn đem đi đổi dầu rồi xét khi trộn thì sơn bị thừa hay thiếu.

*Đáp số:* Lấy $$1$$ đấu $$\frac{11}{4}$$ thăng sơn đi đổi.

Các bài số 15, 16, 17, việc quy về dạng thừa và thiếu có thể tiến hành tương tự các bài trước, bạn đọc có thể tiến hành tự giải.

**Bài số 15.** Giả sử một khối ngọc hình lập phương có cạnh $$1$$ tấc thì nặng $$7$$ lượng, một khối đá hình lập phương có cạnh $$1$$ tấc thì nặng $$6$$ lượng. Giả sử ta có một khối đá lập phương cạnh $$3$$ tấc, bên trong có ngọc. Tổng khối lượng là $$11$$ cân ($$1$$ cân bằng $$16$$ lượng). Hỏi ngọc nặng bao nhiêu, đá nặng bao nhiêu?

**Bài số 16.** Một mẫu ruộng tốt giá $$300$$, $$7$$ mẫu ruộng xấu giá $$500$$. Người ta mua một khoảnh $$100$$ mẫu với giá $$1$$ vạn đồng. Hỏi có bao nhiêu ruộng tốt và bao nhiêu ruộng xấu?

**Bài số 17.** Giả sử $$9$$ thanh vàng nặng bằng $$11$$ thanh bạc. Sau khi đổi $$1$$ thanh vàng thành $$1$$ thanh bạc, bạc nặng hơn vàng là $$13$$ lượng. Hỏi ban đầu mỗi loại nặng bao nhiêu?

Các bài toán thừa và thiếu cũng xuất hiện nhiều trong các tài liệu Hán Nôm cổ của Việt Nam. Nhiều bài toán từ các nguồn này đã được PGS. TS. Tạ Duy Phượng giới thiệu trong các số $$188 + 189, 192 + 193$$, và $$209 + 210$$ của tạp chí *Toán Tuổi thơ 2*. Bạn đọc có thể tìm những số này để tham khảo thêm. Các bài toán trong bài viết cũng đã được tác giả giảng dạy cho lớp K3 của câu lạc bộ Toán học UMC do Pi và Viện Toán học phối hợp tổ chức. Hiện nay, *Cửu chương toán thuật* đã có các bản dịch ra nhiều ngôn ngữ nhưng chưa có bản tiếng Việt. Những nội dung khác có giá trị cho việc dạy và học toán từ cuốn sách này sẽ tiếp tục được Pi giới thiệu với độc giả khi có điều kiện.

### Tài liệu tham khảo

- [1] Boman, E. C. (2009). False Position, Double False Position and Cramer’s Rule. *The College Mathematics Journal*, 40(4), 279–283. `https://doi.org/10.4169/193113409x458732`
- [2] Schwartz, R. K. (2004). *Issues in the Origin and Development of Hisāb al-Khatā'ayn (Calculation by Double False Position)*. Presented at the Eighth Maghrebian Colloquium on the History of Arab Mathematics (COMHISMA8), Radès, Tunisia.
