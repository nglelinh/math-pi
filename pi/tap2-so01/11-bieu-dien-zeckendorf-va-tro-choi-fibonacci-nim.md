---
layout: pi_article
issue_slug: "tap2-so01"
volume: 2
issue: 1
year: 2018
slug: "bieu-dien-zeckendorf-va-tro-choi-fibonacci-nim"
section: "Đường vào Toán học"
title: "Biểu diễn Zeckendorf và trò chơi Fibonacci Nim"
author: "Nguyễn Châu Anh"
pages: "55–59"
lang: vi
permalink: /pi/tap2-so01/bieu-dien-zeckendorf-va-tro-choi-fibonacci-nim/
---

pƯỜNG VÀO TOÁN HỌC

BIỂU DIỄN W/-dtndnf

8 TRÒ CHƠI

~ Nguyễn Châu Anh! -

ĐÔI NÉT VỀ BIỂU DIỄN ZECKENDORF

Biểu diễn Zeckendorf tuy còn chưa thực sự phổ
biến nhưng lại là một đề tài toán học vị cùng
hấp dẫn và đầy tiềm năng, chúng ta cùng tìm
hiểu xem nó là gì và có điểu gì thú vị ở biểu
diễn này nhé!

Nguồn gốc sâu xa của biểu diễn Zeckendorf
chính là dãy Fibonacci vốn đã chẳng còn gì xa
lạ với chúng ta nữa. Như các bạn đã biết, dãy
Fibonacci là dãy vô hạn các số tự nhiên bắt đầu
bằng hai phần tử 0 và 1 hoặc 1 và 1, với quy
luật số liễn sau bằng tổng của hai số hạng liền
trước: 1, 1, 2, 3, 5, 8,... Tuy nhiên, đối với biểu
diễn Zeckendorf, để đảm bảo tính duy nhất, dãy
Fibonacci được sử dụng lại là dãy bắt đầu bằng
hai phần tử 1, 2 với công thức truy hồi là:

1 nếu „=1
Tạ=42, nếu „=2
F„-a+Fạ-i, nếun>2

Tiếp đến sẽ là khá niệm về Biểu diễn nhị phân
Tibonacci, một biểu diễn chỉ gồm hai phần tử
0 và 1, nhưng lại không, hề đơn điệu mà ngược
lại còn vô cùng thú vị ấy chứ! Một số tự nhiên
sẽ được chuyển vẻ dạng biển diễn nhị phân Fi-
bonacci theo các bước tuần tự:

Học sinh láp 11A, trường THPT TH School, số 4-6 Chù
 

Hbonacci Nim

e Phân tích số đó thành tổng của các số hạng
thuộc dãy Fibonacci.

e Theo thứ tự giảm dân, từ trái qua phải, số
hạng nào nằm trong tổng vừa phân tích thì
đánh số 1, số hạng nào không nằm trong
tổng đó thì đánh số 0.

Ví dụ: 23 =21+2= P; + F; = 1000010

Đối với Biểu điển nhị phân Fibonacci, ta có 2
tính chất thú vị:
'Tính chất 1: Mọi số tự nhiên đều viết được dưới
dạng biểu diễn nhị phân Fibonacci.

'Tính chất 2: số tự nhiên có thể viết được
đưới dạng nhiều biểu điễn nhị phân Eibonacci
khác nhau.

Hai tính chất này chứng minh rất đơn giản
không hề mắt quá nhiều thời gian. Ở tính cl ất
1, ta xét một số tự nhiên A bắt kì. Gọi #„ là số
Fibonacci lớn nhất bé hơn A. Khi đó A = F„ +
Af, Phân tích A” tương tự như phân tích A, lần
lượt như vậy đến hết, ta sẽ luôn biểu diễn được
A thành tổng của các số hạng nằm trong dãy
Fibonacci, từ đó biểu diỄn được thành biểu diễn
nhị phân Fibonacci.

Đối với tính chất 2, ta chỉ cần lấy một ví dụ cụ
thể là đã có thể chứng minh được:

19=13+5+l=§+F¿+F = 101001

la Bộc, Quang Trung, Đồng Đa, Hà Nội.

Tạp

Tộp 2 Số 1 Thóng 1. 2018

chí PI


 
 
 

19=13+3+2+1=ï+R++Fi
00111

Lý do tôi viết về biểu diễn nhị phân Fibonacci
ở trên đây là do: Biểu diễn Zeckendorƒ chính là
một biểu diễn nhị phân Fibonacci đặc biệt, ấy là
không có hai chữ số 1 nào đứng cạnh nhau, hay
hiểu một cách đơn giản là cách biểu diễn một
Số tự nhiên đưới dạng tổng của các số Fibonacci
không liên tiếp. Biểu diễn Zeckendorf cũng có
một tính chất khá quan trọng và cũng không
kém phần thú vị, ấy chính là Sự rồn rại đuy
nhất đã được phát biểu trong định lý Zeckendorf
như sau:

Định lý 1. Một số nguyên dương cho trước luôn
biểu diễn được dưới dạng một biểu diễn Zeck-
endorƒ duy nhát.

Để chứng minh tổn tại, ta có thể sử dụng nguyên
lý quy nạp, còn để chứng minh tính duy nhất của
biểu diễn Zeckendorf, bạn đọc có thể sử dụng
bổ đề sau:

Bổ đề 1. Mọi biểu diễn Zeckendorƒ có n chữ số
thì luôn bé hơn F„+a.

Bổ đề này được chứng minh đơn giản cũng bằng
nguyên lý quy nạp. Bạn đọc hãy thử chứng minh
bổ đề này và tính duy nhất của biểu diễn Zeck-
endorf xem nhé! Một gợi ý nhỏ để chứng minh
tính duy nhất dụng phương pháp phản
chứng, giả sử tồn tại hai biểu diễn Zeckendorf
của một số nguyên cho trước và lập luận chứng
minh điều đó là vô lý.

“Tiếp theo sẽ là lời giải đáp cho những thắc mắc.
về phương thức biểu diễn Zeckendorf được hình
thành, từ một số tự nhiên A bắt kì, và từ một
biểu diễn nhị phân Fibonacci vẫn tồn tại hai số
1 liên tiếp.

e Từ một số tự nhiên

Để chuyển một số tự nhiên A bất kì về
biểu diễn Zeckendorf, ta tiến hành tuần tự
ba bước:
Bước 1: Xét n sao cho F„ < A < Pạyi.
Bước 2: Ở hệ số của Z„ ta cho bằng 1.
Bước 3: Lấy hiệu của A — f„, ta xét các
trường hợp sau:

© A—F, # 0: quay về bước 1

© Á— F„ =0: kết thúc thuật toán

56 Tạp chí Pi

Khi đó ta có biểu diễn Zeckendorf của .
'Từ biểu diễn nhị phân Fibonacej ` _
Như các bạn đã biết về công thức của
Tibonacei là fị = ft + f-2 thì mỗi gi
0 1 1 sẽ được chuyển thành 1 00. Thực
phép chuyển từ t ái qua phải, ta sẽ giải quyết
được bất kì hai số một liên tiếp mào, Tu
nhiên, nếu chuyển như vậy thì mình phải
chạy lại vòng chuyển rất nhiều lần. Vị dụ Khí
chuyển nhóm 0 1 Ï thành l 00 thì nhóm
1 1 sẽ được viết thành 1 1 00, vẫn tồn t p;ị
số 1 liên tiếp nên phải chạy lại từ trái Sang
phải một lần nữa. Nếu đãy có nhiều nhám
như vậy, thời gian chạy của thuật toán rắt lớn,
độ phức tạp cao.

Qua thực nghiệm, chú
chạy vòng chuyển nhiều lần, mỗi nhóm có
dạng 1 0 1 0 1...0 1 1 (có vòng lặp nhóm
(01) ø lần ở giữa hai số 1) thì đều viết được vẻ
dưới đạng 1 0 0 0...0 (2n +-2 chữ số 0). Ví
dụ ta có phép chuyển: 10101011101
01100=>10110000=11000000
=> 10000000(n =3). Vì vậy, thay vì lìn
những nhóm 0 1 1 rồi chuyển thành I 00 và
phải chạy vòng lặp nhiều lần, ta sẽ ầm những

My

¡ xét thấy, khi

lỡ

nhóm 1 0 10 1...0 1 1 (có vòng lặp nhóm
(01) n lần (w có thể bằng 0) ở giữa hai số )
rồi chuyển thành 1 00 0...0 (2n -Ƒ2 chữ số
0) thì sẽ không phải chạy lại, thời gian chạy
của thuật toán là tuyến tính, độ phức tạp là ø.
'Ví dụ: Chuyển biểu diễn A = I 0101110
1 1 thành biểu diễn Zeckendorf,
Xét nhóm thứ nhất: 10 1011 =>100
0000. Khi đó: A=10000001011
© Chuyển nhóm thứ hai, ta có: l 01 1 => 1
0000. Khi đó: A = 10000010000

Thử lại: 1010111011=#jo+fs+f+
Ts+ +; +Fị = 152 = Fịi +F=1000
0010000(Đứng)
Sau khi chuyển được vẻ biểu diễn Zeckendorf,
tôi xin phép được giới thiệu tới bạn đọc thuật

endorf với thời gian chạy tuyến tính (tức thời
gian thực hiện phép tính tương đương với cộng,
ở hệ thập phân) như sau:
+ Bước 1: Cộng đóng cột bình thường như
phép cộng hai số thập phân.
se Bước 2: Từ trái sang phải, thực hiện các
Phép đổi sau (trừ hai chữ số

9.011100(Đof-2+f„_¡ = Fạ)
e 0200—>1001
I=i-i ti =fjT.i+
=h.+-3)
se 00300= 10001
(Do 3*_¿ =2*ff2-2 + F,—¿ —
Tần +finna +. = Tạ + Fn—4)
se Bước 3: Xử lí hai chữ số cuối:
©0311
(Do3*ñi=2* + =f2+FI)
e 02310(Do2*j=;)
©13-110
(Do +3* = (2 + FỊ) + 2 * Fị
=B+P)
©20=101
(Do2*#= +; =ñ + (ị + Fi)
=h+h)
9212110
(o2 * + Fị =(f2+FJ) + Fạ
=R+)
930-111
(@o 3# =P+PD+R +
=Œ›+)+R+R =R+P+F)
©12
*012=>101
(Đo +2*ñ =Œ2+ BỊ) + Fị
=R+H)
*11221010
(Do (3 +2) +2 * Hị = Rị +2)
s Bước 4: Chuyển kết quả về biểu diễn

Zeckendorf,
Ví dụ:
10100301
10101
C.50C2 GÓI NÀ NI 3
Cộng dỏng hàng: 10110202
Chuyển: 100100

110010f1
ChuyểnVề Zeckendorf: 1 0 0 0 10 0 00

“Thử l: :10100101+10101=51+12=
63=100010000(Đúng)

Tập 2 số ] Tháng 1, 2018

Tợp chí Pi E

0H NVOL OVA ©NOnG



Ngoài phép chuyển và phép cộng như tôi đã
trình bày ở trên, bạn đọc có thể tìm đọc báo.
cáo “Biểu diễn nhị phân Fibonacci” (tác giả:
Nguyễn Châu Anh, Lê Ngọc Trường Giang)
trên website chính thức của trại hè Toán và khoa
học MaSSP: www.masspvn.com để hiểu thêm
về các phép tính trừ, nhân, chia, nâng lên lũy
thừa giữa hai biểu diễn Zeckendorf hay tham
khảo bài chứng minh định lý Zeckendorf hoàn
chỉnh nhé!

ỨNG DỤNG CỦA BIỂU DIỄN ZECKENDORF VÀO
TRÒ CHƠI FIBONACCI NIM

Biểu diễn Zeckendorf có khá nhiều ứng dụng
hay, đặc biệt là trong lĩnh vực
tuy nhiên tôi xin phép chỉ gi
giả một ứng dụng cơ bản và đơn giản nhất của
nó, ấy là ứng dụng vào trò chơi Fibonacci Nim.
Fibonacci Nim là một trò chơi toán học biến
thể từ trò chơi Nim truyền thống, được Michael
1. Whinihan mô tả lần đầu tiên vào năm 1963
và đã ghi nhận sáng chế cho Robert E. Gaskell,
tuy chưa thực sự phổ biến nhưng lại là một trò
chơi vô cùng hấp dẫn và thú vị, gây được nhiều
hứng thú.

Luật chơi

Eibonacci Nim! là một trò chơi dành cho hai
người. Luật chơi vô cùng đơn giản, người chơi
luân phiên nhau nhặt sỏi từ một đồng sỏi cho
trước. Trong lượt bốc đầu tiên, người chơi không
được bốc toàn bộ đống sỏi. Trong các lượt bốc
tiếp theo, người chơi không được bốc quá hai
lần lượng sỗi được bốc trong lượt bốc ngay liễn
trước đó. Tương tự như trò chơi Nim truyền
thống, ai bốc được viên sỏi cuối cùng sẽ là người
thắng cuộc.

Chiến thuật tối ưu

Gọi g là số lượng sỏi lớn nhất hiện tại có thể
được bốc (g thay đổi theo mỗi lượt bốc sỏi), lượt
đầu tiên bốc một viên, các lượt sau bốc không
quá hai lần lượng sỏi được bốc trong lượt bốc
liền trước đó. Biểu diễn lượng. sỏi chưa được
bốc còn lại dưới dạng “Biểu điễn Zeckendorƒ”.
Một vị trí bốc bị xem là điển thua cho người

1o chơi này cân được phân biệt rõ rằng với một trò chơi khác cũng có tà
chỉ được bốc một lượng sỏi là số thuộc dãy Fibonaci trong mỗi lần bốc.

chuẩn bị bốc khi ø bé hơn số Fibonacci nhộ
trong biểu diễn và điểm thắng là TEƯỢC lại, Tại
điển thắng, người chơi có thể bốc toàn bộ số
sỏi còn lại (nếu được phép) hoặc bốc một lượn
sỏi bằng số Fibonacci nhỏ nhất trong biểu diễn.
Khi đó, đối thủ sẽ phải đối mặt với điểm thua,
vìg mới sẽ nhỏ hơn số Fibonacci nhỏ nhất trong

biểu diễn Zeckendorf của đồng sỏi còn lại, Tự
điển thua, bắt kì lượng bốc nào hợp lệ Cũng sẽ
dẫn đến điển thắng.

Đặc biệt, nếu trong đồng sỏi ban đầu có lượng
sỏi là một số Fibonacci, người thứ nhất sẽ thụa
xà người thứ hai dành chiến thắng. “Tuy nhiên,
nếu số lượng sỏi ban đầu không phải là một
số Fibonacci, người chơi thứ nhất sẽ luôn luôn
thắng với chiến thuật tối ưu này.

Vídụ

Giả sử lúc đầu ta có 10 viên sỏi. Biểu
endorf sẽ là 10 = 8 + 2. Khi đó,
thắng cho người chơi thứ nhất sẽ là bốc một
lượng sỏi bằng số Fibonacei nhỏ nhất trong biểu
diễn, trong trường hợp này sẽ là 2 viên, để lại 8
viên. Người chơi thứ 2 được bốc nhiều nhất là4
viên theo luật chơi, nhưng nếu bốc nhiều hơn 2
viên thì người chơi thứ nhất có thể bốc toàn bộ
đống sỏi còn lại và dành chiến thắng. Ta xét hai
trường hợp:

e Trường hợp 1: Giả sử người thứ 2 bốc 2
viên. Còn lại 6 = 5 + 1 viên sỏi, người thứ
nhất tiếp tục bốc. lột lượng
bonacci nhỏ nhất trong biểu diễn, tức lài
viên, để lại 5 viên. Người thứ 2 được bốc
nhiều nhất là 2 viên, nhưng nếu làm vậy tì
người chơi thứ nhất có thể bốc toàn bộ đồng
sối cồn lại và dành chiến thắng. Vậy ngưử
chỉ có thể bốc 1 viên. Lượng sỏi còn lại là $$4 = 3 + 1$$ viên.
=3 + I viên. Một lần nữa, theo chiến hộ.
tối ưu, người thứ nhất bốc 1 viêm, để lại 3

viên. Bây giờ người thứ 2 có thể bốc nhÌỄt
nhất 2 viên, nhưng dù bốc 1 hay 2 viên
người thứ nhất cũng sẽ dành chiến thắnE
có quyền bốc toàn bộ số sồi còn lại.
Trường hợp 2: Giả sử người thứ 2 Ì
viên. Còn lại 7 = 5 + 2 viên sỏi, nợt

n gọi là Fibonacci Nim, khi mà BẺ

E Tọp chí Pi

ñ
Tạp2 S6 1 móng I:28!


nhất tiếp tục bốc một lượng sỏi bằng số
Fibonacci nhỏ nhất trong biểu diễn, tức là
2 viên, để lại 5 viên, Người thứ 2 được bốc
nhiều nhất là 4 viên. Ta xét các khã năng xây
ra Sau:
© Người thứ 2 bốc 4 viên, còn lại 1 viên.
Người thứ nhất có quyền bốc nhiều nhất
7 viên, nhưng chỉ cần bốc 1 viên sỏi cuối
cùng và đành chiến thắng.
Người thứ 2 bốc 3 viên, còn lại 2 viên.
Người thứ nhất có quyền bốc. nhiều nhất 6
viên nhưng chỉ cần bốc 2 viên cuối cùng
là cũng dành chiến thắng.
Người thứ 2 bốc 2 viên, còn lại 3, người
thứ nhất có quyền bốc nhiễu nhất là 4
viên, nhưng chỉ cần bốc 3 viên cuối cùng
là cũng dành chiến thắng.
Người thứ 2 bốc 1 viên. Lúc này còn lại
4= 3 + 1 viên sỗi. Người thứ nhất theo
chiến thuật tối ưu bốc 1 viên. Còn lại 3
viên. Người thứ 2 được bốc nhiều nhất là
2 viên :

+_ Người thứ 2 bốc 1 viên, còn lại 2 viên.
Người thứ nhất được bốc nhiều nhất
là 2 viên nên có thể bốc luôn 2 viên
cuối cùng và dành chiến thắng.
Người thứ 2 bốc 2 viên, còn lại 1 viên.
Người thứ nhất được bốc nhiều nhất
4 viên nên có thể bốc luôn viên cuối
cùng và đành chiến thắng.
Bạn đọc hãy thử thiết kế trò chơi của riêng mình
và kiểm nghiệm xem chiến thuật này đã tối ưu
chưa nhé! Qua thực nghiệm, biết đâu chúng ta.
có thể phát hiện ra những tính chất toán học mới
]ạ và vô cùng thú vị đấy!

°

°

°

Lời cuối cùng, cho. phép tôi, tác giả của bài viết
này, được gửi lời cảm ơn chân thành nhất đến
Viện nghiên cứu cao cấp về Toán VIASM với
vai trò đồng tổ chức trại hè Toán và khoa học
MaSSP 2017; chị Đỗ Thị Thu Thảo (nghiên

cứu sinh trường đại học MIT, Mỹ), anh Hồ
Đức (nghiên cứu sinh trường đại học Chicago,
Mỹ) với tư cách là head mentors môn Toán của
MaSSP 2017; anh Trần Hồng Quân, chị Triệu
“Thu Hà cùng các anh chị mentors khác, cũng
như các bạn trại viên của trại hè MaSSP 2017
đã hướng dẫn, giúp đỡ và tạo điều kiện hết mình
để chúng tôi có thể hoàn thành đề tài nghiên
cứu của mình và giới thiệu với độc giả trong bài
báo này.

Tài liệu tham khảo:

[1] Ahlbach, Connor and Usatine, Jeremy and
Pippenger, Nicholas. 2012. Ejicienr al-
sorithms for Zeckendorƒ aritlunetic. arXiv
preprint arXiv:1207.4497

Zeckendorf, Edouard. 1972. Représenta-
tion es nohbres nalurels par une somme
đe nombres de Fibonacci ou de nombres
đe Lucas. Bull. Soc. Roy. Sci. Liege. 41,
179-182.

[3] Alpert, Hannah. 2009. Diƒferences oƒ mul-
tiple Fibonacci numbers. Integers, 9(6),
145-140.

[4] Peter W.Shor, Stephen P.Jordan. 2008. Es-
timating Jones polynomials is a complete
problem for one clean qubit. Quantum Tn-
formation Computation. 8, 681-714.

[5] Vajda, Steven. 1992. Marhemarical

Games and how to Play Them. Ellis

Horwood series in mathematics and

its applications. EHis Horwood. URL:

https://books.google.com/books?id=Rinv

AAAAMAAI.

'Whinihan, Michael J. 1963. Fibonacci

Nim. Fibonacci Quarterly. 14): 9-13.

[7] Alfred, Brother U. 1963. Exploring Fi-
bonacei nưmbers. Eibonacci Quarterly. 1
(1): 57-63. See "Research project: Fi-
bonacci nim". p, 63.

lÙ

l6

Tộp 2 Số 1 Thóng ]. 2018 Tọp chí Pi s

ĐÖH NVOI OvA ©NOnG.

