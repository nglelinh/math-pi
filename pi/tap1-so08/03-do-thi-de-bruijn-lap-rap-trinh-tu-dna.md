---
layout: pi_article
issue_slug: "tap1-so08"
volume: 1
issue: 8
year: 2017
slug: "do-thi-de-bruijn-lap-rap-trinh-tu-dna"
section: "Toán học và Đời sống"
title: "Đồ thị de Bruijn: công cụ làm điều \"không thể\" thành \"có thể\" trong bài toán lắp ráp trình tự DNA"
author: "Nguyễn Hoàng Vũ"
pages: "11-14"
lang: vi
permalink: /pi/tap1-so08/do-thi-de-bruijn-lap-rap-trinh-tu-dna/
---

> **TÓM TẮT.** Hiện nay, việc giải các bài toán lắp ráp trình tự DNA thường được thực hiện trên máy tính điện tử năng lực lớn, do số lượng khổng lồ các đoạn DNA được cho ra từ các thiết bị giải trình tự. Hầu hết các phần mềm phổ biến hiện nay dùng cho việc giải bài toán này đều sử dụng lý thuyết đồ thị làm công cụ để xây dựng thuật toán, trong đó đồ thị de Bruijn tỏ ra có tầm quan trọng đặc biệt.

## 1. Bài toán lắp ráp trình tự DNA

Tất cả thông tin di truyền của một sinh vật đều được lưu giữ bằng một loại vật liệu gọi là DNA (DeoxyriboNucleic Acid) thường nằm trong nhân của tế bào hoặc ty thể. Bản chất của các đoạn DNA là các nucleotide nối liền nhau, gồm 4 loại được viết tắt bởi chữ cái đầu: A (adenine), C (cytosine), G (guanin), T (thymine). Thứ tự sắp xếp của các nucleotide này được gọi là trình tự của DNA. Trình tự DNA chính là bản ghi chép mà theo đó tế bào dùng để tổng hợp các protein thực thi các quá trình sống của sinh vật, quyết định nhiều mặt của đời sống sinh vật như trao đổi chất, tăng trưởng, sinh sản, khả năng chống chịu bệnh tật và môi trường,... Việc nghiên cứu DNA có vai trò quan trọng trong nhiều ngành như y tế, nông nghiệp, công nghệ sinh học,...

Về mặt toán học, ta có thể biểu diễn trình tự DNA của một sinh vật bằng một chuỗi ký tự chỉ chứa bốn ký tự A, C, G, T đại diện cho bốn loại nucleotide.

Để biết được trình tự DNA của một sinh vật, ta cần phải tiến hành công việc giải trình tự DNA. Đây là quá trình tìm ra thứ tự chính xác của các nucleotide trong một phân tử DNA hay nói cách khác là cho ra trình tự của đoạn DNA đó. Công việc này thường được tiến hành trong những phòng thí nghiệm sinh học. Cần phải nói ngay rằng việc xác định trình tự đầy đủ của một hệ gen sinh vật (với độ dài từ hàng triệu đến hàng tỷ nucleotide) là vô cùng khó khăn. Để đảm bảo chi phí phù hợp cũng như thời gian làm thí nghiệm, người ta không đặt vấn đề tìm ngay thứ tự của toàn bộ các nucleotide trong DNA. Thay vào đó, các công nghệ phổ biến và hiệu quả hiện nay chỉ cho ra các đoạn trình tự nucleotide có độ dài tương đối ngắn so với độ dài của hệ gen của sinh vật (chỉ vào khoảng 100 nucleotide). Từ đây người ta tiến hành công đoạn tiếp theo là lắp ráp trình tự DNA, một quá trình có đầu vào là các đoạn trình tự nucleotide ngắn tìm được ở trên và cho đầu ra là trình tự đầy đủ các nucleotide trong hệ gen của sinh vật mà ta quan tâm (dưới dạng chuỗi ký tự chứa A, C, G, T).

Để cho dễ hình dung, ta hãy xét một ví dụ đơn giản. Giả sử một sinh vật có một hệ gien vòng tròn (với 10 nucleotide) là `ATGGCGTGCA` và quá trình thí nghiệm giải trình tự cho ra 5 đoạn (mỗi đoạn có 7 nucleotide) là `CGTGCAA`, `ATGGCGT`, `CAATGGC`, `GGCGTGC` và `TGCAATG`. Khi đó, bài toán lắp ráp trình tự chính là việc xây dựng lại trình tự DNA ban đầu (có 10 nucleotide) từ 5 đoạn này. Chi tiết về ví dụ này sẽ được đề cập trong phần sau.

Hiện nay, việc giải các bài toán lắp ráp trình tự DNA thường được thực hiện trên máy tính điện tử năng lực lớn, do số lượng khổng lồ các đoạn DNA được cho ra từ các thiết bị giải trình tự. Hầu hết các phần mềm phổ biến hiện nay dùng cho việc giải bài toán này đều sử dụng lý thuyết đồ thị làm công cụ để xây dựng thuật toán, trong đó đồ thị de Bruijn tỏ ra có tầm quan trọng đặc biệt.

## 2. Sơ lược về đồ thị và mối liên quan tới bài toán lắp ráp trình tự DNA

Đồ thị toán học đã có một lịch sử lâu đời gần 300 năm từ thời kì của Euler. Thời ấy, ở thành phố Konigsberg nước Phổ, có bảy cây cầu nối liền bốn phần khác nhau của thành phố (hai phần dọc theo hai bờ sông Pregel và hai hòn đảo giữa sông) (Hình 1). Câu hỏi đặt ra là liệu một người có thể đi hết toàn bộ các phần của thành phố và trở về điểm ban đầu mà chỉ cần đi qua mỗi cây cầu một lần hay không. Nếu ta coi mỗi một vị trí trên bản đồ là một đỉnh và mỗi cây cầu là một cạnh nối hai đỉnh, ta sẽ có được một đồ thị – một mạng lưới các đỉnh được nối với nhau bởi các cạnh. Hiện nay, đồ thị toán học có rất nhiều ứng dụng trong thực tế để biểu diễn các quan hệ có dạng liên kết.

![Hình 1. Bản đồ thành phố Konigsberg và đồ thị toán học tương ứng](/public/pi/tap1-so08/figures/hinh-1-konigsberg.svg)

*Hình 1. Bản đồ thành phố Konigsberg và đồ thị toán học tương ứng*

Một khái niệm quan trọng trong lí thuyết đồ thị là *chu trình*. Đó là một đường đi đóng trong đồ thị, có điểm bắt đầu và điểm kết thúc trùng nhau. Nếu chu trình đi qua mỗi đỉnh của đồ thị đúng một lần và trở về vị trí ban đầu thì được gọi là **chu trình Hamilton**, còn chu trình đi qua mỗi cạnh của đồ thị đúng một lần và trở về vị trí ban đầu thì được gọi là **chu trình Euler**. Năm 1735, chính Euler đã đưa ra thuật toán tìm một chu trình kiểu này, qua đó đưa ra lời giải cho câu hỏi đặt ra ở trên và đồng thời khai sinh ra lĩnh vực lý thuyết đồ thị.

Hai loại chu trình nêu trên có liên quan mật thiết đến bài toán lắp ráp trình tự DNA. Cách lắp ráp trực tiếp nhất, được sử dụng trong dự án đầu tiên lắp ráp hệ gen người, là sử dụng một đồ thị mà mỗi đoạn trình tự được đọc ra đóng vai trò một đỉnh. Hai đỉnh sẽ được nối với nhau bằng một cạnh nếu hai đoạn trình tự của hai đỉnh này có trùng nhau ít nhất một số $$m$$ nào đó các nucleotide (như ở ví dụ nêu trên ta có $$m = 5$$). Khi ấy, việc lắp ráp trình tự chính là tìm một chu trình Hamilton của đồ thị này.

Để minh họa, ta xem xét ví dụ đã nói tới ở phần trên và được mô tả trong Hình 2 dưới đây. Trong những đường đi có thể trên đồ thị, nếu ta đi theo đường $$\text{ATGGCGT} \to \text{GGCGTGC} \to \text{CGTGCAA} \to \text{TGCAATG} \to \text{CAATGGC} \to \text{ATGGCGT}$$, như Hình 2-b, thì ta sẽ đi qua mỗi đỉnh đúng một lần và trở về với đỉnh ban đầu (một chu trình Hamilton). Khi ta lần lượt nối các đoạn trình tự nucleotide của các đỉnh liên tiếp dọc theo chu trình Hamilton (theo cách chỉ giữ lại 2 chữ cái đầu, bỏ đi $$m = 5$$ ký tự đã có trong đoạn của đỉnh tiếp theo, ngoại trừ đỉnh cuối cùng, như Hình 2-c), ta sẽ thu được chuỗi ký tự `ATGGCGTGCAATGGCGT`. Chu kỳ dãy lặp ở đây là `ATGGCGTGCA` và nó chính là hệ gen vòng tròn ban đầu (Hình 2-a).

![Hình 2. Lắp ráp trình tự DNA dùng chu trình Hamilton](/public/pi/tap1-so08/figures/hinh-2-hamilton-dna.svg)

*Hình 2. Lắp ráp trình tự DNA dùng chu trình Hamilton*

## 3. Lắp ráp trình tự DNA với kích thước lớn và đồ thị de Bruijn

Một vấn đề của các hệ gen sinh vật phức tạp là có hệ gen dài, làm cho kích thước đồ thị tăng, khiến cho chi phí giải bài toán trở nên quá lớn. Khi ấy, chỉ riêng việc biết được hai đỉnh có thể nối được với nhau bằng một cạnh hay không đã là rất khó khăn. Chẳng hạn, một triệu ($$10^6$$) đoạn trình tự đầu vào sẽ cần $$10^{12}$$ phép gióng hàng để biết được điều này. Một tỉ ($$10^9$$) đoạn trình tự đầu vào lại cần đến $$10^{18}$$ phép gióng hàng. Hơn thế, hiện nay vẫn chưa có thuật toán hiệu quả nào để tìm một chu trình Hamilton cho một đồ thị cỡ lớn hàng triệu đỉnh (chứ không nói đến hàng tỉ).

Theo lý thuyết về độ phức tạp tính toán, bài toán tìm chu trình Hamilton thuộc lớp NP-đầy đủ, mà cho đến nay người ta vẫn chưa tìm được thuật toán nào hiệu quả cho việc xử lý các bài toán trong lớp này. Trong thực tế, thời gian để giải các bài toán NP-đầy đủ tăng rất nhanh khi kích thước bài toán tăng lên, và do vậy bài toán trở nên không thể giải nổi khi có kích thước lớn.

Chính do có chi phí quá lớn trong quá trình giải trình tự (cho vi sinh vật lần đầu vào năm 1995 và cho cá thể người lần đầu vào năm 2001) mà việc việc sử dụng chu trình Hamilton trở nên "bất khả thi", và từ đó không còn được sử dụng trong các dự án tiếp theo. Thay vào đó, người ta đã sử dụng một cách tiếp cận khác dùng loại đồ thị mang tên de Bruijn, một nhà toán học người Hà Lan.

Năm 1946 de Bruijn đã đưa ra một loại đồ thị đặc thù để giải *bài toán siêu chuỗi*: tìm một chuỗi tuần hoàn ngắn nhất chứa tất cả các chuỗi con với độ dài $$k$$ (được gọi là $$k$$-mer) của một bảng chữ cái đã cho. Ví dụ, với bảng chữ cái $$\{0, 1\}$$ thì có tất cả 8 chuỗi con với độ dài 3 (tức là 3-mer), đó là `000`, `001`, `010`, `011`, `100`, `101`, `110`, `111`. Bằng trực quan, ta dễ kiểm tra rằng siêu chuỗi tuần hoàn `0001110100` chính là chuỗi ngắn nhất chứa tất cả 8 đoạn 3-mer này, và chỉ chứa mỗi đoạn duy nhất một lần. Tuy nhiên, với trường hợp $$k = 4$$, ta có đến 16 đoạn 4-mer: `0000`, `0001`, `0011`, `0110`, `1100`, `1001`, `0111`, `1111`, `1110`, `1101`, `1010`, `0100`, `1000`, `0010`, `0101`, `1011` và việc tìm ra siêu chuỗi là khó hơn hẳn. Rõ ràng, với trường hợp $$k$$ bất kỳ và bảng chữ cái cũng là bất kỳ thì bài toán hoàn toàn không đơn giản.

De Bruijn đã tìm được lời giải tổng quát cho bài toán siêu chuỗi nêu trên dựa trên ý tưởng của Euler cho bài toán các cây cầu Konigsberg. Về mặt toán học, Euler đã chứng minh rằng cho một đồ thị vô hướng liên thông, chu trình Euler luôn tồn tại nếu tất cả các node đều có một số chẵn cạnh gắn với nó (đồ thị của bài toán các cây cầu Konigsberg không thỏa mãn điều kiện này và do đó không tồn tại con đường đi cần tìm). Trường hợp đồ thị có hướng cũng tương tự.

Một đồ thị có hướng gọi là *cân bằng* nếu tất cả các đỉnh đều có số cạnh đi ra khỏi đỉnh bằng số cạnh đi vào đỉnh đó. Định lý của Euler phát biểu rằng một đồ thị có hướng liên thông có chu trình Euler khi và chỉ khi nó là cân bằng.

Để giải bài toán siêu chuỗi, de Bruijn dựng một đồ thị với các đỉnh là tất cả các $$(k - 1)$$-mer có thể. Để ngắn gọn, người ta gọi *tiền tố* của một chuỗi chữ cái là phần còn lại sau khi lược bỏ chữ cái cuối cùng, còn *hậu tố* là phần sau khi lược bỏ chữ cái đầu tiên. Hai đỉnh của đồ thị được nối với nhau bằng một cạnh nếu có một $$k$$-mer với tiền tố nằm ở đỉnh đi và hậu tố nằm ở đỉnh đến (điều này kéo theo hậu tố của đỉnh đi phải trùng với tiền tố của đỉnh đến, vì cùng bằng phần còn lại của $$k$$-mer sau khi loại bỏ chữ đầu và chữ cuối). Một chu trình Euler của đồ thị này sẽ cho ra lời giải của bài toán. Đồ thị sử dụng các $$(k - 1)$$-mer để làm đỉnh, thay vì dùng các $$k$$-mer làm cạnh, được gọi là **đồ thị de Bruijn**.

![Hình 3. Đồ thị de Bruijn cho bài toán siêu chuỗi k=4 với bảng chữ cái 0,1](/public/pi/tap1-so08/figures/hinh-3-de-bruijn-k4.svg)

*Hình 3. Đồ thị de Bruijn cho bài toán siêu chuỗi $$k = 4$$ với bảng chữ cái $$0, 1$$ và các chuỗi con 4 kí tự (các chuỗi con 4-mer nằm trên các cạnh của đồ thị, các đỉnh chứa các chuỗi 3-mer).*

Để minh họa, ta xét bài toán với các 4-mer đã được nói ở trên. Hình 3 miêu tả đồ thị de Bruijn cho trường hợp bài toán $$k = 4$$ với bảng chữ cái $$\{0, 1\}$$ và các đoạn 4-mer đã nêu. Đồ thị này có chu trình Euler bởi mỗi đỉnh có số cạnh ra và vào đều bằng 2. Các đỉnh là những 3-mer (có 8 cái cả thảy). Hai đỉnh được nối với nhau nếu 2 chữ cái cuối đỉnh đi trùng với 2 chữ cái đầu của đỉnh đến. Ví dụ đỉnh `001` được nối với đỉnh `010` (có phần trùng nhau `01`), và cạnh nối chính là `0010`. Đi theo các cạnh với thứ tự lần lượt là: `0000`, `0001`, `0011`, `0110`, `1100`, `1001`, `0010`, `0101`, `1011`, `0111`, `1111`, `1110`, `1101`, `1010`, `0100`, `1000` (được đánh dấu từ 1 đến 16) ta được một chu trình Euler. Nối tất cả các chữ cái đầu của mỗi cạnh lại ta được siêu chuỗi cần tìm là **`0000110010111101`**.

Ta hãy trở lại với bài toán lắp ráp trình tự DNA. Mỗi đoạn trình tự sẽ được tách ra thành các đoạn độ dài $$k$$ (cũng gọi là $$k$$-mer) ngắn hơn độ dài của một đoạn trình tự đầu vào. Sau đó, mỗi đoạn tiền tố hoặc hậu tố độ dài $$(k - 1)$$ của một $$k$$-mer sẽ được coi là một đỉnh của đồ thị de Bruijn. Cần chú ý là mỗi $$(k - 1)$$-mer riêng biệt chỉ xuất hiện một lần duy nhất trong đồ thị. Tiếp theo, ta nối hai đỉnh $$x, y$$ bằng một cạnh có hướng nếu tồn tại một $$k$$-mer với tiền tố là $$x$$ và hậu tố là $$y$$. Nếu ta tìm được chu trình Euler của đồ thị này thì ta sẽ tìm được trình tự DNA đầy đủ. Cách làm này khác hẳn với cách làm trước đây là tìm chu trình Hamilton cho đồ thị với các đỉnh là các $$k$$-mer.

Hình 4 cho ta minh họa của 2 cách tiếp cận trong trường hợp đơn giản, khi có 10 đoạn trình tự với độ dài 3-mer cần được lắp ráp, đó là: `ATG`, `TGG`, `GGC`, `GCG`, `CGT`, `GTG`, `TGC`, `GCA`, `CAA`, `AAT`. Bên trái là đồ thị với các đỉnh là các 3-mer này (với các cạnh được nối giữa các đỉnh có $$m = 2$$ chữ cái giống nhau, như đã nói ở trên), còn bên phải là đồ thị de Bruijn với các đỉnh là các 2-mer (và các cạnh là các 3-mer đã cho). Với đồ thị bên trái người ta tìm được chu trình Hamilton đi qua các đỉnh đúng một lần, theo con đường đi qua các cạnh được đánh dấu từ 1 đến 10 (không cần đi qua hết các cạnh). Với đồ thị bên phải người ta tìm được chu trình Euler đi qua các cạnh đúng một lần, theo thứ tự được đánh dấu từ 1 đến 10 (có thể vào-ra một đỉnh nhiều lần). Cả hai giải pháp đều đưa đến cùng một quy trình lắp ráp mô tả ở phần ở giữa của Hình 4.

![Hình 4. Qui trình lắp ráp trình tự DNA theo hai hướng tiếp cận khác nhau](/public/pi/tap1-so08/figures/hinh-4-hamilton-vs-euler.svg)

*Hình 4. Qui trình lắp ráp trình tự DNA theo hai hướng tiếp cận khác nhau: dùng chu trình Hamilton cho đồ thị có các đỉnh là các 3-mer (trái) và chu trình Euler cho đồ thị có các đỉnh là các 2-mer và các cạnh là các 3-mer (phải)*

Vậy tại sao các phần mềm hiện nay lại chọn việc sử dụng đồ thị de Bruijn để tìm chu trình Euler thay vì tìm trực tiếp chu trình Hamilton? Câu trả lời nằm ở độ phức tạp của thuật toán. Các thuật toán phổ biến cho việc tìm chu trình Euler như thuật toán Hierholzer có độ phức tạp tỉ lệ tuyến tính với số cạnh của đồ thị. Do đó ngay cả khi kích thước đồ thị tăng lên nhiều lần, thời gian tiến hành giải thuật cũng không trở nên bùng nổ như trong trường hợp tìm chu trình Hamilton. Trên các máy tính hiện đại, thuật toán này có thể tìm chu trình Euler một cách hiệu quả ngay cả cho các đồ thị có hàng tỉ đỉnh. Việc chuyển mục tiêu từ tìm kiếm chu trình Hamilton trên đồ thị thông thường sang tìm kiếm chu trình Euler trên đồ thị de Bruijn đã giúp các nhà khoa học giải trình tự DNA các sinh vật phức tạp với kích thước gen lớn trong thời gian chấp nhận được, giúp chúng ta hiểu sâu hơn các cơ chế di truyền với nhiều ứng dụng trong phát hiện và điều trị bệnh, chọn giống vật nuôi,...

Một điều nữa cần ghi nhận là, trong trường hợp đồ thị de Bruijn cho lắp ráp trình tự DNA, định lý Euler còn giúp ta khẳng định luôn sự tồn tại một chu trình Euler mà từ đó ta có thể dựng lại trình tự DNA đầy đủ nếu ta có đủ các $$k$$-mer của trình tự đó. Thật vậy, cho bất kì đỉnh nào, số lượng cạnh vào hay ra bằng với số lần các $$(k - 1)$$-mer được gắn vào đỉnh đó xuất hiện trong trình tự DNA đầy đủ.

Về mặt toán học, ta có thể thấy được sự tương đương của hai cách làm. Khi chuyển sang dùng đồ thị de Bruijn, ta đã biến đỉnh thành cạnh ($$k$$-mer ở đỉnh bây giờ nằm trên cạnh) và qui bài toán tìm chu trình Hamilton về tìm chu trình Euler. Dù bản chất toán học của lời giải vẫn giữ nguyên, chi phí tính toán thực tế lại được giảm đi rất lớn, bài toán từ chỗ không thể thực hiện được đã có thể được tiến hành trên các máy tính hiện có. Không chỉ trong bài toán này, mà cả trong nhiều bài toán khác, nếu biết cách đào sâu suy nghĩ, ta có thể đưa vấn đề cần giải quyết về một vấn đề tương đương nhưng lại có chi phí tính toán thấp hơn nhiều để cho ra lời giải có thể áp dụng được trong thực tế khoa học.

---

### Tài liệu tham khảo

1. Compeau, P. E., Pevzner, P. A., & Tesler, G. (2011). How to apply de Bruijn graphs to genome assembly. *Nature Biotechnology*.
2. Pevzner, J. (2015). *Bioinformatics and Functional Genomics*. Wiley-Blackwell.
