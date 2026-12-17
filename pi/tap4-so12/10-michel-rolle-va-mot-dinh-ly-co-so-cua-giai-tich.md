---
layout: pi_article
issue_slug: "tap4-so12"
volume: 4
issue: 12
year: 2020
slug: "michel-rolle-va-mot-dinh-ly-co-so-cua-giai-tich"
section: "Lịch sử Toán học"
title: "Michel Rolle và một định lý cơ sở của Giải tích"
author: "Phùng Hồ Hải (Viện Toán học Việt Nam)"
pages: "46-48"
lang: vi
permalink: /pi/tap4-so12/michel-rolle-va-mot-dinh-ly-co-so-cua-giai-tich/
---

*Michel Rolle (21/4/1652 – 8/11/1719) là một nhà toán học Pháp. Tên ông gắn liền với một kết quả cơ bản của giải tích rất quen thuộc với các bạn học sinh phổ thông – định lý Rolle. Tuy nhiên, sinh thời Rolle lại là một người chống đối sự phát triển của giải tích. Bản thân định lý Rolle cũng được ông phát hiện khi nghiên cứu về nghiệm của đa thức mà thôi.*

Rolle sinh ra trong một gia đình bình dân ở Ambert, một thành phố nhỏ thuộc miền trung nước Pháp. Thân sinh ông là chủ một cửa hàng nhỏ. Ông chỉ học hết tiểu học, mọi kiến thức của ông chủ yếu do tự học mà có.

Năm 1675, Rolle lên Paris tìm việc làm. Mặc dù cuộc sống khó khăn, Rolle vẫn không ngừng nghiên cứu toán học, với mối quan tâm chủ yếu là đại số và phương trình Diophantine. Năm 1682, thành công đầu tiên đến với chàng thanh niên Rolle. Anh giải quyết được một bài toán do Jacques Ozanam đưa ra.

> *Tìm bốn số tự nhiên sao cho hai số bất kỳ sai khác nhau một số chính phương, đồng thời tổng của hai số bất kỳ trong ba số đầu tiên cũng là một số chính phương.*

Ozanam dự đoán rằng số bé nhất trong bộ bốn số thỏa mãn tính chất trên phải có ít nhất $$50$$ chữ số. Tuy nhiên Rolle đã tìm ra đáp án chỉ gồm các số có bảy chữ số. Thời gian đó, toán học rất được các nhà chính trị quan tâm và hỗ trợ. Thành tích trên đã giúp Rolle có một cuộc sống ổn định. Jean–Baptiste Colbert, Bộ trưởng Tài chính và Hải quân dưới thời vua Louis XIV, đã cấp cho Rolle một khoản trợ cấp. Một cơ may khác nữa đến với Rolle. Hầu tước Louvois, Bộ trưởng Chiến tranh, mời Rolle tới dạy thêm cho con trai mình. Ông cũng giới thiệu cho Rolle một vị trí hành chính trong Bộ Chiến tranh, tuy nhiên Rolle không thích công việc đó và nhanh chóng bỏ việc. Với sự ủng hộ của Louvois, Rolle được bầu vào Viện Hàn lâm khoa học Hoàng gia Pháp năm 1685.

Năm 1690, Rolle xuất bản công trình toán học quan trọng nhất của mình, *Traité d’algèbre* (Chuyên khảo về đại số), nghiên cứu về các phương trình đại số.

Đóng góp quan trọng nhất của công trình này là một phương pháp để xấp xỉ nghiệm của phương trình đa thức thông qua việc khảo sát các đạo hàm bậc cao của nó, mà Rolle gọi là các *cascades* (tầng). Nhà nghiên cứu Julius Shain đánh giá như sau về đóng góp của Rolle:

> *Phương pháp xếp tầng có một ý nghĩa lịch sử quan trọng. Một số nguyên tắc cơ bản trong nghiên cứu đa thức và trong giải tích chắc chắn có nguồn gốc từ một mệnh đề nào đó trong phương pháp này. Định lý Rolle, một mệnh đề quan trọng của giải tích, cũng có nguồn gốc từ phương pháp này.*

*“Định lý Rolle”* được phát biểu trong công trình năm 1691, *Démonstration d’une Méthode pour resoudre les Egalitez de tous les degrez* (Về một phương pháp giải phương trình bậc tùy ý). Mục đích của công trình này là đưa ra chứng minh cho một số phương pháp xếp tầng trình bày trong cuốn sách nói trên.

Ý tưởng của Rolle trong việc xấp xỉ nghiệm của một đa thức là khảo sát các đạo hàm của nó, mà ông gọi là các tầng. Bắt đầu bằng một đa thức $$P(x)$$ có nghiệm thực $$a$$ và $$b$$ (có thể kiểm chứng[^1] điều này chẳng hạn qua việc sử dụng định lý Bolzano – xác định các vị trí $$P(x)$$ nhận giá trị âm, dương). Rolle biến đổi $$P(x)$$ để các nghiệm của nó đều dương (bằng cách thế $$x$$ bởi $$x - c$$). Sau đó Rolle xây dựng đa thức $$P'(x)$$ sao cho $$P'(b) = (b - a)Q(x)$$ với $$Q(x)$$ có bậc thấp hơn. $$P'(x)$$ được Rolle gọi là “tầng thứ nhất”. $$P'(x)$$ chính là nguồn gốc cho khái niệm đạo hàm của $$P(x)$$, nhưng được xây dựng một cách hoàn toàn đại số. Bạn đọc có thể tham khảo bài toán P459, trên Pi tập 4, số 11/2020 về cách xây dựng $$P'(x)$$. Tính chất đặc biệt của $$P'(x)$$ là nó có một nghiệm nằm giữa $$a$$ và $$b$$, tức là giữa hai nghiệm của $$P(x)$$. Đây chính là ý tưởng ban đầu cho định lý cơ bản của giải tích.

> **Định lý Rolle:** Cho $$f(x)$$ là một hàm liên tục trên đoạn $$[a, b]$$ và có đạo hàm trên khoảng $$(a, b)$$. Giả sử $$f(a) = f(b)$$. Khi đó, tồn tại $$c \in (a, b)$$ sao cho $$f'(c) = 0$$.

Tên gọi “Định lý Rolle” được Giusto Bellavitis sử dụng lần đầu tiên năm 1846, hơn một thế kỷ sau khi Rolle mất. Ngày nay, kết quả này được coi như một trong những định lý cơ bản của Giải tích. Tuy nhiên, sinh thời, Rolle lại là người chống đối mạnh mẽ các ý tưởng của giải tích – phép tính với các đại lượng vô cùng bé, được khởi xướng bởi Newton và Leibniz.

Chúng ta có thể thấy, Rolle chứng minh định lý của mình chỉ cho đa thức, và chứng minh dựa trên nguyên lý liên tục, ngày nay thường mang tên Định lý Bolzano hay Định lý giá trị trung gian: *nếu hàm số liên tục trên một đoạn, nhận giá trị trái dấu ở hai đầu mút của đoạn đó thì có nghiệm trên đoạn đã cho.* Chứng minh định lý Rolle tổng quát cần sử dụng nguyên lý cực trị: *nếu một hàm khả vi (có đạo hàm) có cực trị tại một điểm thì đạo hàm của nó tại đó bằng $$0$$.*

Rolle thậm chí mô tả phép tính với các đại lượng vô cùng bé như một mớ ngụy biện khéo léo và việc sử dụng chúng dẫn tới sai lầm và dẫn dắt một cuộc tranh cãi lớn tại Viện hàn lâm khoa học Pháp. Cuộc tranh cãi giữa Rolle và Pierre Varignon[^2] kết thúc bằng một phiên náo động Viện hàn lâm, khiến họ phải thành lập một hội đồng để phân xử đúng sai. Để củng cố cho lập luận của mình, Rolle xây dựng các phản ví dụ. Dưới đây là một ví dụ của Rolle. Xét hàm số (giả thiết $$a, b$$ khác nhau và khác $$0$$)

$$y = b + \frac{(x^2 - 2ax + a^2 - b^2)^{2/3}}{a^{1/3}}.$$

![Đồ thị hàm số y trong phản ví dụ của Rolle](/public/pi/tap4-so12/figures/fig38-rolle-fx.svg)

Lấy đạo hàm ta nhận được

$$y' = \frac{4(x - a)}{3(ax^2 - 2a^2 x + a^3 - ab^2)^{1/3}}.$$

![Đồ thị đạo hàm y' trong phản ví dụ của Rolle](/public/pi/tap4-so12/figures/fig39-rolle-dfx.svg)

Từ đó suy ra cực trị xảy ra duy nhất tại $$x = a$$. Điều này không đúng, theo Rolle, vì bằng phương pháp cũ (theo cách của Hudde) thì đồ thị này có thêm hai điểm cực trị nữa, tại $$x = a - b$$ và $$x = a + b$$. Varignon nhìn thấy điểm tinh tế trong ví dụ này của Rolle. Các giá trị $$x = a \pm b$$ là nơi mẫu số trong vế phải của biểu thức trên triệt tiêu, ở đó tiếp tuyến tới đường cong vuông góc với trục hoành, thay vì song song.

Các bạn học sinh trung học phổ thông ngày nay đều thấy được sai sót của Rolle: $$y'$$ không xác định (chính xác hơn là tiến tới vô cùng) tại $$x = a + b$$ và $$x = a - b$$, đồ thị của $$y'$$ có hai tiệm cận đứng tại $$x = a + b$$ và $$x = a - b$$. Do đó không thể khảo sát hàm số này theo cách thông thường được.

Cuối cùng thì Rolle cũng công nhận mình sai với Varignon và các nhà toán học khác. Có thể nói đây là một kết thúc đẹp. Các bạn học sinh phổ thông có thể ngạc nhiên tại sao một câu hỏi đơn giản, ở trình độ toán phổ thông bây giờ, lại có thể là một đề tài gai góc vậy ở giữa Viện hàn lâm khoa học Pháp. Thực ra, điều này cho thấy những khó khăn để một ý tưởng mới có thể được trình bày một cách mạch lạc và thuyết phục được các chuyên gia đương thời. Chúng ta cũng hình dung rằng các phát biểu toán học thời kỳ đó không đơn giản như bây giờ. Chẳng hạn, dấu “$$=$$”, một trong những ký hiệu quan trọng nhất của toán học, chỉ bắt đầu được sử dụng một cách thống nhất từ chính các công trình của Rolle. Có thể nói, những tranh luận về phép tính vi phân do Rolle khởi xướng đã khiến người ta hiểu rõ về phép tính này hơn.

### Tài liệu tham khảo

1. J. Barrow–Green, *From cascades to calculus: Rolle’s theorem*, In: Eleanor Robson and Jacqueline A. Stedall (eds.), The Oxford handbook of the history of mathematics, Oxford University Press, pp. 737–754 (2009).
2. J. J. O’Connor và E. F. Robertson, *Michel Rolle*, MacTutor History of Mathematics archive, `https://mathshistory.st-andrews.ac.uk/Biographies/Rolle/`
3. J. Itard, *Biography in Dictionary of Scientific Biography* (New York 1970–1990).
4. J. Shain, *The Method of Cascades*, Amer. Math. Monthly 44 (1), 24–29 (1937).

[^1]: Bạn đọc có thể tham khảo bài viết *Đạo hàm*, trên Pi tập 4, số 5/2020 về đạo hàm, định lý Rolle và các định lý quan trọng khác của Giải tích.
[^2]: Pierre Varignon (1654–1722) là một nhà toán học Pháp, nghiên cứu về thống kê sơ đồ và cơ học.
