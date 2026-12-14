---
layout: pi_article
issue_slug: "tap2-so01"
volume: 2
issue: 1
year: 2018
slug: "fractal-mien-giao-thoa-phan-1"
section: "Toán học và đời sống"
title: "Fractal - miền giao thoa của Toán học, Nghệ thuật và Quy luật tự nhiên (Phần 1)"
author: "Phạm Huy Điển"
pages: "3–8"
lang: vi
permalink: /pi/tap2-so01/fractal-mien-giao-thoa-phan-1/
---

MIỄN GIAO THOA CỦA T0ÁN HỌC.
NGHỆ THUẬT VÀ 0UY LUẬT TỰ NHIÊN
= Phạm Huy Điễn -

Phần I. Khái niệm Fractal

1. Fractal là gì? “Thực sự hình này không biểu diễn cho những gì
Theo lời dạy của các cụ - “trăm nghe không _ mà ta cảm giác là “có vẻ như”. Đây không phải
bằng một thấy”, trước khi bắt đầu tìm hiểu là bức ảnh về cảnh quan trên trái đất, trên mặt
fractal là gì, ta hãy xem nó trông như thế nào, _ trăng, hay bất kỳ hành tỉnh nào khác. Nó cũng
Do vậy, xin bạn đọc bắt đầu bài báo này với việc _ không phải là bức tranh của một họa sĩ khoa học
xem xét cẩn thận hình minh họa dưới đây. viễn tưởng nhằm mô tả những cảnh quan nói

Hình 1: Một cảnh quan không hè có.

Tộp 2 Số ] Thóng 1. 2018 Tạp chí Pi 3

TOÁN HỌC VÀ ĐỜI SÓNG

trên, và càng không phải là một tác phẩm nghệ
„ Nó thực ra là “đồ giả hình học” 100%.
Nó là biểu diễn được tạo ra bằng máy tính và
được vẽ bằng máy tính, với hình hài khác hẳn
những gì mà ta thấy trong thế giới hình học cổ
điển (hay như ta thường gọi là hình học Eu-
clid), và là thành viên trong "gia đình” các hình
dạng hình học “quái đản” mà được người đời gọi
là f#acral.
Các hình dạng fractal tuy trông “khác thường”
nhưng thực ra rất đơn giản, theo nghĩa rằng mỗi
một chỉ tiết của chúng đã được sinh ra từ một vài
dòng lệnh đơn giản cho máy tính. Những hình
đạng này tuy rất liên quan nhưng lại hoàn toàn
không giống bất cứ thứ gì có trong môn hình
học cổ điển được biết đến trong chương trình
phổ thông. Tuy nhiên, fractal không phải là “hư
cầu hình học” mà là một phần của một chương
toán học vốn cũng là cổ điển nhưng bị che khuất
cho đến tận gần đây, vì thiếu các ứng dụng được
quan tâm rộng rãi.
Để xác định “fractal là gì?” người ta đã đưa ra
một số định nghĩa khá ngắn gọn và súc tích về
fractal nhưng, tiếc thay, chúng không nhất quán
và ta chỉ có thể hiểu được những định nghĩa này
sau khi trải nghiệm với đủ nhiều loại hình hài
fractal cụ thể.

2. Tập Mandelbrot

Hình dạng fractal tiếng nhất có lẽ là tập
Mandelbrot, mang tên nhà toán học đã khai sinh
và đặt tên cho bộ môn hình học này (cho dù
những hình dạng kiểu như vậy đã được biết đến
trước ông từ rất lâu). Tập Mandelbrot được tạo.
ra bởi một kỹ thuật tổng quát, theo đó một hàm
có đạn;

ko =/(a),
được sử dụng để tạo ra một dãy các số phức.

Trong trường hợp tập Mandelbrot thì hàm được
dùng chính là

Ẩn+l

ZŒn)

'Tùy theo hành vi của dãy tạo ra từ điểm ban đầu
zo = 0 mà điểm e được tô màu đen hay trắng
(tức là được phân hoạch trên mặt phẳng phức
thành 2 miễn đối lập về màu sắc). Những điểm
mà làm cho dãy số phức tạo ra bị chặn thì được
tô màu đen, còn ngược lại thì được tô màu trắng.

2+e.

'Tập các điểm màu đen chính là đập Mandelbroi,
và được vẽ không khó khăn với sự trợ giúp của
máy tính, như trong Hình 2 bên dưới.

Chỉ tiết hơn, người ta phân biệt các điểm trên
vùng màu trắng (những điểm c làm cho dãy số

![Tập Mandelbrot trên mặt phẳng phức](/public/pi/tap2-so01/figures/tap-mandelbrot.svg)

*Hình 2. Tập Mandelbrot trên mặt phẳng phức.*

phức sinh ra tiến tới vô cùng, gọi tắt là những
“điểm phân kỳ”) bằng cách tô màu cho mỗi
điểm e tùy thuộc vào tốc độ tiến ra vô cùng của
dãy tạo ra là nhanh hay chậm. Công việc gán
màu và đánh giá “tốc độ phân kỳ” tuy là thú vị,
nhưng cũng khá dài dòng, nên không được đẻ
cập trong bài viết này để tránh làm nó trở nên
quá dài. Với một cách gán màu phù hợp, người
ta có được hình vẽ sinh động như dưới đây.

Hình 3. Tập Mandelbror với các “điểm phân kỲ”
được tô màu.

Một cách tô màu khác, cũng dựa trên hành vì
của chuỗi tạo ra thuộc vào loại nào trong số Cấc
tình huồng sáu:

(a) giảm dẫn về 0;

4 Tạp chí PI

Tạp 2 Số 1 Thóng 1.2018


(b) tiến tới vô cùng;
(c) dao động giữa một số trạng thái;
(đ) không theo các khuôn mẫu nêu trên.

Khi ấy, tình huống (a) xảy ra ở phần bên trong
của tập Mandelbrot, (b) xây ra ở bên ngoài, còn
(c) và (d) xấy ra ở vùng biên của

Tính chất vùng biên của tập Mandelbrot
Biên của tập Mandelbrot thể hiện tính chỉ tiết và
sự biến thiên vô hạn. Nó không bao giờ là “mịn
màng” với bất kể tỷ lệ thu phóng nào. Khác hẳn
với những gì ta thấy trong hình học Euclid cổ
điển, khi phóng đại một khúc đường cong nhỏ
(như một mảnh của cung tròn) ta sẽ thấy nó
gần như là thẳng, nhưng với đường biên của tập
Mandelbrot thì điều này không xảy ra. Dù có
phóng đại đến cắp nào đi chăng nữa thì đường
biên của tập này trông vẫn xù xì gai góc như
khi chưa phóng đại. Chẳng hạn, khi phóng đại
“phần đầu” của tập ta thấy nó cũng “xù xì gai
góc” như khi chưa phóng đại (xem Hình 4), và
thậm chí còn thấy nó “mọc” thêm ra một “cái
đầu” nhỏ xíu như hạt gạo nữa

Hình 4. Phóng đại phần đâu của tập
Mandelbrot.

'Việc phóng đại tập Mandelbrot với các cắp độ
khác nhau, mặt khác, lại cho thấy nó có vẻ như
mang tính “tự đồng dạng”, nghĩa là mỗi mẩu con
của nó là đồng dạng với một phần lớn hơn. Tuy
nhiên, điều này chỉ là chính xác trong lân cận
của một số điểm đặc biệt. Nói chung, tập Man-
đelbrot chỉ có tính “gần như là tự đồng dạng”,

tức là có thể tìm được một bản sao nhỏ hơi khác
với chính nó ở bắt kỳ mức độ nhỏ bé nào. Các
bản sao bé nhỏ của tập Mandelbrot mà ta thấy
trong Hình 4 (bám xung quanh phần thân lớn
hơn) chỉ khác nhau tí chút, chủ yếu là ở những,

“cái sợi” mỏng manh kết nối chúng với phần
thân của tập. Ngư
tập Mandelbrot có tính liên thôn 
tưởng như là hiểi
thường, nhưng khi hông 6 ¡ vùng biên của tập
lên nhiều nhiều lần thì ta sẽ thấy đây là diều
hoàn toàn không đơn giản.

Phóng đại vùng biên của tập Mandelbrot

Thoạt nhìn (xem Hình 2 và Hình 4) ta có thể
tưởng rằng vùng biên của tập Mandelbrot chỉ
đơn giản là những hạt nhỏ với những sợi tơ phất
phơ, nhưng khi phóng đại phiên bản được tô

delbrot là vô cùng phức tạp và kỳ lạ. Ch
ta sẽ thấy những sợi nhỏ mang đáng
những sợi “dây thừng” với các cầu trúc rất đa
đạng, ví dụ như trong hình sau đây.

Hình 5. Cấu trúc của những “sợi dây” được
phóng đại

Tộp 2 SỐ 1 Thóng 1. 2018

¬.

Tạp chíPi 5


TOÁN HỌC VÀ ĐỜI SÔNG

Nếu phóng to hơn nữa, ta lại thấy những “dây thừng
thành từ các “đám bụi” có cầu trúc còn đa dạng và pÌ
“đám bụi” li tỉ lên thật nhiều lần ta sẽ thấy một “thế

dạng), như một số ví dụ trong Hình 6 dưới đây.

” không phải được “bện” từ sợi mà dựụ,
hức tạp hơn nữa. Thật vậy, khỉ phóng qạị mạ
ê giới cầu trúc" cực kỳ độc đáo (và cũng rq ụ.

câu

Hình 6. Câu trúc đa dạng của những “đám bụi”

Rõ ràng, mỗi “đám bụi” cho ta một bức tranh kỳ
äo. Chỉ tiếc là ta không có đủ thời gian để tìm
cho hết những dáng vẻ đa dạng của chúng. Điều
thú vị là, nếu như ta phóng đại những vùng sáng
trong những “đám bụi” lên rất nhiều lần thì

ất gặp hình hài của chính tập Mandelrot
ban đầu (như trong Hình 7 bên dưới). Điều này
cho ta thêm một minh chứng về tính “tự đồng
dạng” của tập Mandelbrot.

con” ẩn trong

Hình 7. Một tập Mandelbrot
“đám bụi”.

Rõ ràng, mỗi một vùng nhỏ bé trên biên của tập
Mandelbrot là một thể giới vi mô vô cùng phúc
tạp và đa dạng. Chính điều này làm nên sức hắp
dẫn của các hình dạng fractal.

3. Tập Julia

Từ định nghĩa tập Mandelbrot, ta thấy ngay một
vấn đề cần nghiên cứu. Thay vì thay đổi tham
số c thì ta cho nó cố định mà cho thay đổi điểm
khởi đầu của dãy số phức tạo ra trong quá trình
lặp, tức là không nhất thiết lấy z¡ = /(0) mà cho
zi = ƒ(zo), với sọ là một số phức nào đó. Khi 3“
dựa trên tiêu chí bị chặn hay không bị chặn e1
dãy số phức được tạo (tùy theo điểm khởi đâu
zo) mà ta có thể phân hoạch mặt phẳng Phúc

ï với tham số zọ. Tập nhữhế
điểm zọ mà dãy số phức khởi đầu từ nó là mở
ày phụ

¡ chặn được gọi là tập Jui¿a. Tập nì )
ào tham số e và được ký hiệu là JÍC}

tham số e khác nhau.)

Các tập Julia dưới đ
mẽ theo tham số c (chẳng hạn hai tập tro

4 siệnhÌ
ấy sự thay đổi mạn
cho thấy sự thay Hình

Tọp chí Pi

Tạo 2 SỐ ¡ Thống 1-2012


6 và Hình 7 có tham số khá gần nhau, nhưng lại
khác nhau rất rõ rệt). Các tập này đều không có
tính liên thông, tuy nhiên người ta chứng minh
được rằng với những tham số c nằm trong tập
Mandelbrot thì tập Julia tương ứng với nó là liên
thông. Còn những tham số nằm bên ngoài tập
Mandelbrot thì cho ra tập Julia có cấu trúc như
những “đám bụi” (và thường được gọi là “đám
bụi Fatou”).

Hình 8. Tập Julia với c xắp xỉ bằng —0.74— 0.11+¡

“sổ VỔ
K>-

Hình 9. Tập Julia với e bằng —0.15 +0.11*ï

in
vs} d6
Sa

Hình 10. Tập Julia với e bằng ~0.1 +0.651 xỉ

Để thấy rõ hơn các hình thái đa dạng của tập
Julia khi tham số c thay đổi bên trong và bên
ngoài tập Mandelbrot, ta hãy quan sát Hình I I
bên dưới. Trong hình là các tập Julia rất khác
nhau ứng với các điểm được tô màu đỏ trong.
mặt phẳng phức. Rõ ràng với các điểm màu đỏ ở
trên tập Mandelbrot (nằm ở trung tâm của hình)

Mandelbrot (như điểm
c* chẳng hạn) thì tập Julia ứng với nó trông như
một “đám bụï” (khá mờ, phải nhìn kỹ mới thấy).

Hình 11. Các hình thái đa dạng của tập Julia
Với một tham số đặc biệt khi c = 1 — Ø, trong
1+vŠ
đó ợ là tỷ lệ vàng tức ø= LÈYỂ „ 1,618),

thì tập Julia chẳng những liên thông mà còn là
một tập “đặc”, như thấy dưới đây

Hình 12. Tập Julia khi e = 1 — @, trong đó @ là
tỷ lệ vàng

Tộp 2 Số 1 Thóng 1. 2018

Tọp chí Pi

NVOL

'©NQS IQG VA 2ÒH


ø
c
°
le
ă

=
lồ

ÔNG

ï việc tô màu và phóng đại như đã làm đối
Ì tập Mandelbrot, người ta có thêm một thú
vui nữa với tập Julia, đó là quan sát sự thay đổi
của nó theo sự biên thiên của tham số e, nhất là
từ vùng bên trong rồi ra xung quanh tập Man-
đelbrot. Người ta sẽ thấy nó từ một “tập đặc”
(như trong Hình 12 ở trên) được biến đổi thành
các hình dạng kỳ lạ, như “con thoi đầu rồng”
trong Hình 13 bên dưới, trước khi biển hóa thành
những “đám bụi” (như thấy trong các Hình 8-10,
hay là tập ứng với điểm c* trong Hình 11).

Hình 13. "Con thoi đầu rồng” Julia.
(khi c= =0.8-+0.156%ï)

Tập Mandelbrot và tập Julia là hai ví dụ quen
thuộc nhất trong họ hàng nhà fractal. Chúng rất
đa dạng và phức tạp, nhưng lại được sinh ra từ
những thuật toán hết sức đơn giản. Mọi người
đều thừa nhận chúng có vẻ đẹp “kỳ ảo”, rất khó
giải thích nhưng lại dễ cảm nhận. Ta có thêm
Tmôt mỉnh chứng cho điều đã được nói đền nhiều
_ Vẻ đẹp của Toán học là ở sự đơn giản”.

Trên đây ta đã thấy những tẬp fractal thú vị được
sinh ra từ phép lặp với những công thức đại số
cực kỳ đơn giản. Điều gì sẽ xây ra khi một quy
trình lặp được áp dụng cho một hình đạng hình
học đơn giản? Ta sẽ cùng nhau khám phá điều
này trong phần tiếp theo của bài báo.

(Còn tiếp)

