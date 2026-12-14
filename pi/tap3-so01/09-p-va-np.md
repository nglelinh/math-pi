---
layout: pi_article
issue_slug: "tap3-so01"
volume: 3
issue: 1
year: 2019
slug: "p-va-np"
section: "Quán Toán"
title: "P và NP"
author: "Nguyễn Hùng Sơn"
pages: "52–54"
lang: vi
permalink: /pi/tap3-so01/p-va-np/
---

*Nguyễn Hùng Sơn*

Mọi vấn đề tính toán trong Tin học đều có thể xem như một ánh xạ từ tập các dữ liệu đầu vào $$I$$ (*input*) đến tập các kết quả $$O$$ (*output*). Ta nói vấn đề $$\Pi: I \to O$$ có thể giải quyết được trong thời gian $$f(n)$$, nếu tồn tại một thuật toán (hoặc chương trình máy tính) $$A$$ sao cho với mọi dữ liệu đầu vào $$i \in I$$, thuật toán $$A$$ cho lời giải chính xác, tức là $$A(i) = \Pi(i)$$, trong thời gian không vượt quá $$f(\operatorname{size}(i))$$, với $$\operatorname{size}(i)$$ là ký hiệu về độ phức tạp của dữ liệu đầu vào $$i$$.

Rất nhiều vấn đề trong Tin học, như vấn đề giải các hệ phương trình tuyến tính hoặc vấn đề tìm đường đi ngắn nhất trong đồ thị (*graph*), có thể được giải quyết nhanh chóng bằng máy tính, và chúng tạo thành một lớp các vấn đề có thể xử lý được trong thời gian một hàm đa thức của độ lớn của các tham số đầu vào (gọi vắn tắt là *thời gian đa thức*). Người ta gọi lớp các vấn đề này là **$$P$$**.

Có thể coi $$P$$ là lớp các vấn đề dễ trong ngành công nghệ thông tin. Tuy nhiên, chúng ta cũng biết rằng, tồn tại những vấn đề không thể giải quyết được (*undecidable problems*) bằng máy tính; ví dụ như *halting problem*: cho một chương trình máy tính tùy ý và dữ liệu đầu vào, hỏi rằng chương trình sẽ ngừng chạy sau một thời gian hữu hạn (*halting*) hay sẽ chạy mãi mãi không dừng? Ngoài ra, cũng có rất nhiều vấn đề trong Tin học mà mặc dù chúng ta biết một số thuật toán để giải chúng (*decidable problems*), nhưng tất cả những thuật toán đó đều cần thời gian lớn hơn thời gian đa thức, và hiện nay vẫn chưa xác định được chúng có thuộc lớp $$P$$ hay không.

Vào năm 1971, Stephen Cook[^1] đã đưa ra định nghĩa lớp vấn đề $$P$$ (tạm gọi là *dễ tìm lời giải*). Cũng trong năm đó, hoàn toàn độc lập với Stephen Cook, Leonid Levin[^2] đã đưa ra khái niệm lớp các vấn đề $$NP$$, gồm những vấn đề mà nếu có ai đó đưa ra lời giải thì độ chính xác của lời giải đó có thể kiểm tra được trong thời gian đa thức. $$NP$$ còn được gọi là lớp các vấn đề *dễ xác minh lời giải* (hoặc *dễ kiểm chứng lời giải*).

Câu hỏi đặt ra: liệu mọi vấn đề, mà lời giải của nó có thể xác minh được trong thời gian đa thức (tức, thuộc lớp $$NP$$), đều có lời giải cũng trong thời gian đa thức (tức, thuộc lớp $$P$$) hay không?

Xét, chẳng hạn, vấn đề giải các bài toán tổ hợp, vấn đề tô màu bản đồ, hoặc bài toán lập thời khóa biểu. Thực tế là gần 50 năm qua, loài người vẫn chưa tìm được thuật toán giải các bài toán trên trong thời gian đa thức; dẫu việc xác minh lời giải của các bài toán đó có thể được thực hiện một cách chóng vánh. Có thể lấy một ví dụ điển hình trong ngành mật mã học là trong khi bài toán tìm kiếm khóa giải mã là một vấn đề đòi hỏi những tính toán với độ phức tạp rất cao, thì bài toán kiểm tra độ chính xác của khóa giải mã lại là một vấn đề rất đơn giản, xét về mặt tính toán. Còn có thể lấy nhiều ví dụ khác nữa trong các ngành của trí tuệ nhân tạo (như bài toán tự động chứng minh định lý — *automated theorem proving*, các hệ thống hỗ trợ quyết định — *decision support systems*, hay học máy — *machine learning*,...), trong Tin Sinh học, và thậm chí, cả trong Triết học, để thấy rằng, có thể có những vấn đề thuộc $$NP$$ mà không thuộc $$P$$. Chính vì vậy, một trăm năm sau chương trình Hilbert nổi tiếng, tại Hội nghị tháng 5 năm 2000 ở Paris, Viện Toán học Clay đã đưa giả thuyết $$P \ne NP$$ vào danh sách bảy vấn đề của Thiên Niên kỷ sắp tới, và đặt giải thưởng một triệu đô la cho mỗi lời giải hoàn chỉnh đầu tiên của các vấn đề đó.

Viện Clay cũng đã đưa ra ví dụ dưới đây, để giúp những người không chuyên về lĩnh vực Tin học có thể hiểu được vấn đề $$P$$ và $$NP$$ là như thế nào:

> Giả sử một trường có 400 sinh viên có nhu cầu chỗ ở, nhưng ký túc xá của trường chỉ có chỗ ở cho 100 sinh viên. Ban quản lý sinh viên của trường đã chuẩn bị một danh sách các cặp sinh viên có mâu thuẫn cá nhân và yêu cầu bạn chọn ra 100 sinh viên vào ở trong ký túc xá, sao cho trong 100 sinh viên đó không có cặp sinh viên nào nằm trong danh sách “mâu thuẫn cá nhân” vừa nêu.

Tình huống toán học đặt ra ở ví dụ nêu trên là một vấn đề thuộc lớp $$NP$$: thật dễ dàng để kiểm tra xem một danh sách 100 sinh viên có đáp ứng yêu cầu đặt ra hay không. Tuy nhiên, việc lập được một danh sách như vậy là rất khó khăn; thậm chí, trong thực tế, máy tính hiện đại cũng chưa giải quyết được. Số cách bạn có thể chọn ra 100 sinh viên từ 400 sinh viên lớn hơn số lượng nguyên tử trong Vũ trụ. Chúng ta chưa có khả năng lắp đặt một siêu máy tính có khả năng giải quyết vấn đề này, tức là tạo ra mọi tổ hợp gồm 100 sinh viên (từ 400 sinh viên).

Phải chăng khó khăn trên đây là do sự yếu kém của lập trình viên? Biết đâu có thể tồn tại một thuật toán thông minh hơn để giải quyết bài toán một cách nhanh và khéo léo hơn (chẳng hạn, đưa về một vấn đề tương đương trong lớp $$P$$)? Cho đến nay, chưa ai tìm ra được thuật toán giải quyết bài toán trên trong thời gian đa thức, nhưng cũng chưa ai chứng minh được rằng không tồn tại một thuật toán như thế.

Những năm gần đây đã xảy ra rất nhiều câu chuyện thú vị xung quanh giả thuyết $$P \ne NP$$; nhiều lời giải có triển vọng nhận giải thưởng Thiên Niên kỷ — một triệu đô la — đã xuất hiện. Tuy nhiên, các giải thưởng vẫn chưa có chủ. Tính đến tháng 9 năm 2016, đã có 116 bài báo được công bố[^3]. Nếu đọc các bài báo đó, các bạn sẽ thấy các tác giả đã đi đến các kết quả, nói một cách nhẹ nhàng, rất khác biệt. Có 62 bài báo chứng minh rằng $$P = NP$$, 50 bài khác cho rằng $$P \ne NP$$, một bài cho rằng đây là một trong những vấn đề không thể quyết định được (*undecidable*), một bài khác nữa không đưa ra kết luận cụ thể nào và hai bài còn lại cho rằng, bài toán không thể chứng minh được (*unprovable*). Không có bài báo nào trong số này có thể chịu được thử thách của thời gian; sớm hay muộn, mọi lời giải đều bị phát hiện là chứng minh phạm sai lầm.

Khoảng cuối năm 2017, Giáo sư tin học người Đức Norbert Blum đã trình bày một giải pháp đầy hứa hẹn cho giả thuyết $$P \ne NP$$. Tuy nhiên, sự chỉ trích đến rất nhanh. Nếu bạn cảm thấy vững vàng với các kiến thức đại số và lý thuyết về độ phức tạp của tính toán thì bạn có thể theo dõi các cuộc tranh luận trên trang web Stack Exchange[^4]. Những cuộc tranh luận này đủ để bản thân Blum tự thừa nhận rằng chứng minh của mình là không chính xác[^5].

Để giúp những người muốn thử sức mình với giả thuyết $$P \ne NP$$, Giáo sư tin học lượng tử ở Texas, Scott Aaronson, đã cho ra mắt trang web `haspvsnpbeensolve.com`, nơi bạn có thể nhập URL của bài báo của mình để các chuyên gia giúp bạn kiểm tra và để... thuyết phục bạn rằng, giả thuyết $$P \ne NP$$ vẫn chưa được chứng minh. Đây là một trò đùa, tất nhiên, nhưng các bài báo vẫn liên tục được gửi đến. Đôi khi có những lời giải rất kỳ dị.

Gần đây, trên Tạp chí *Artificial Intelligence Research*, các tác giả Ian P. Gent, Christopher Jefferson và Peter Nightingale đã đăng một bài báo có tựa đề *Complexity of n-Queens Completion* (*Sự phức tạp của bài toán $$n$$ quân Hậu trên bàn cờ*). Họ đã thách thức các lập trình viên bằng tuyên bố: những người có thể tìm ra giải pháp cho câu đố quen thuộc trên bàn cờ này sẽ đồng thời giải quyết được vấn đề Thiên Niên kỷ với giải thưởng một triệu đô la.

Câu đố rất quen thuộc đó như sau: *Trên bàn cờ có kích thước $$n \times n$$, hãy tìm mọi cách sắp xếp $$n$$ quân Hậu sao cho không quân nào có thể tấn công được các quân khác — tức là, không được có hai quân Hậu nào cùng nằm trên một hàng ngang, một cột dọc hoặc một đường chéo.* Hình 1 thể hiện một cách sắp xếp như thế trên bàn cờ $$8 \times 8$$, còn Hình 2 thể hiện một cách sắp xếp trên bàn cờ $$9 \times 9$$.

![Cách sắp xếp 8 quân Hậu trên bàn cờ 8x8](/public/pi/tap3-so01/figures/p54-hinh1.svg)

*Hình 1*

![Cách sắp xếp 9 quân Hậu trên bàn cờ 9x9](/public/pi/tap3-so01/figures/p54-hinh2.svg)

*Hình 2*

Với $$n < 20$$ (ngoại trừ $$n = 2$$ và $$n = 3$$), ta có thể dùng sức mạnh của máy tính để thử hết các khả năng, nhưng với các số $$n$$ lớn hơn, sự phức tạp của vấn đề bắt đầu gây khó khăn cho các siêu máy tính mạnh nhất hành tinh. Đối với bàn cờ $$8 \times 8$$, chúng ta có $$4\,426\,165\,368$$ cách sắp xếp tám quân Hậu, nhưng chỉ có $$92$$ cách sắp xếp thỏa mãn yêu cầu đặt ra.

Tuyên bố trên đây của các tác giả bài báo về các quân Hậu có vẻ gây sốc, nhưng thực sự họ đã sử dụng nền tảng của lý thuyết về độ phức tạp của các vấn đề tính toán. Các nhà khoa học đã chứng minh được rằng, mọi thuật toán tìm được lời giải cho câu đố về $$n$$ quân Hậu trong thời gian đa thức đều có thể được sử dụng để tìm lời giải của mọi vấn đề thuộc lớp $$NP$$, cũng trong thời gian đa thức.

Ngày càng rõ ràng rằng, giả thuyết $$P \ne NP$$ sẽ vẫn là một vấn đề mà các phương pháp toán học không đủ để giải quyết, và hầu hết các nhà khoa học cùng lắm chỉ có thể đưa ra các tuyên bố về lòng tin của họ đối với vấn đề này mà thôi; nói một cách khác, cho đến nay, mối quan hệ giữa hai lớp $$P$$ và $$NP$$ chỉ có thể xem như vấn đề niềm tin của các nhà toán học. Năm 2012, một cuộc khảo sát đã được thực hiện trong cộng đồng các nhà toán – tin. Có 151 người đã tham gia khảo sát, và kết quả là 83% nghĩ rằng $$P \ne NP$$, 12% cho rằng $$P = NP$$, 3% cho rằng việc chứng minh $$P \ne NP$$ là không thể, 5% cảm thấy rằng họ không biết hoặc không muốn giải quyết vấn đề này.

[^1]: Stephen Cook sinh ngày 14/12/1939. Ông là một nhà toán học, và cũng là một nhà khoa học máy tính. Ông học tập tại Mỹ, nhận học vị Tiến sỹ tại khoa Toán, Đại học Harvard, vào năm 1966. Từ năm 1966 đến 1970, ông giảng dạy tại khoa Toán, Đại học California (Mỹ), với tư cách Phó Giáo sư. Từ năm 1970 đến nay, ông giảng dạy tại khoa Toán và khoa Khoa học Máy tính, Đại học Toronto (Canada), với tư cách Phó Giáo sư (1970 đến 1975) và Giáo sư (từ 1975 đến nay).
[^2]: Leonid Levin sinh ngày 02/11/1948. Ông là một nhà khoa học máy tính. Ông sinh ra ở Liên Xô (cũ); học tập tại Liên Xô (cũ), nhận học vị Phó Tiến sỹ các khoa học Toán – Lý tại khoa Toán, Đại học Tổng hợp Quốc gia Lomonosov (MGU) vào năm 1972. Năm 1978, ông chuyển sang định cư tại Mỹ, và vào năm 1978 ông nhận học vị Tiến sỹ tại Viện Công nghệ Massachusetts (MIT). Từ năm 1980 đến nay, ông giảng dạy tại Đại học Boston (Mỹ), với tư cách Giáo sư.
[^3]: <https://www.win.tue.nl/~gwoegi/P-versus-NP.htm>.
[^4]: <https://cstheory.stackexchange.com/questions/38803/is-norbert-blums-2017-proof-that-p-ne-np-correct/38836#38836>.
[^5]: <https://arxiv.org/abs/1708.03486>.
