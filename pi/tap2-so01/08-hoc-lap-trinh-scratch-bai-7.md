---
layout: pi_article
issue_slug: "tap2-so01"
volume: 2
issue: 1
year: 2018
slug: "hoc-lap-trinh-scratch-bai-7"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 7: Vẽ thú trong rừng"
author: "Bùi Việt Hà"
pages: "45–51"
lang: vi
permalink: /pi/tap2-so01/hoc-lap-trinh-scratch-bai-7/
---

TOÁN CỦA BỊ

HỌC LẬP TRÌNH SCRATCH

Bùi Việt Hà

BÀI 7. VẼ THÚ TRONG RỪNG

Mục tiêu:

Học xong bài này em sẽ biết:

~ Lệnh thiết lập giá trị cho màu sắc.

- Thay đổi màu sắc và nét bút vẽ.

- Vẽ hoa với nhiều màu sắc khác nhau.

- Lệnh stamp và một số ứng dụng.

- Thiết lập chương trình tự làm họa sĩ: vẽ các con thú trong rừng.
Nội dung bài học

1. Thay đổi nét bút và màu sắc

“Trong bài trước em đã biết lệnh thiết lập màu sắc cho nhân vật vẽ bằng cách chọn
mầu trực tiếp.

Ngoài cách trên Scratch còn cho phép thiết lập màu của bút vẽ bằng các giá trị số
cụ thể. Đó là lệnh sau:

Giá trị số của màu vẽ được qui định từ 0 đến 200, dải các màu sắc như sau:

vồng của
Scraich. 0 30 70 100 130 170 200
Ví dụ:
ñ Đỏ  70  Xanhlácây  130 [Xanhthẩm
[30 [Vâng  100   Xanhười 170   Hồng
:
_ Tộp 2 Số 1 Thống 1. 2018 Tạp chíPi P

k


Kết quả chương
trình bên.

4ó

Nếu chú ý quan sát em sẽ thấy đải màu của Scratch chính là sắc màu của cậu
thật là tuyệt đúng không.
Các lệnh thay đổi nét bút và thay đổi màu sắc như sau:

Thự dã
"Thay đổi giá trị màu sắc của bút theo giá trị ghị tn

lệnh.

vụ

ộ rộng nét bút theo giá trị ghỉ trong lạnh

'Ví dụ em có thể dùng đoạn chương trình sau để vẽ hình ảnh đải màu trên;

set pen size to
set pen color to @}.

Thiết lập độ rộng nét bát 50, màu 0 (đỏ),
hạ bút.

Vòng lặp 200, mỗi lần đi 2 bước và tăng
giá trị màu lên 1. Như vậy hắt vòng lặp
vừa văn thể hiện đủ 200 màu.

,mave Ø stepz

change pen colop by ẾỀ

2. Vẽ hoa với nhiều màu sắc

Bây giờ chúng ta sẽ sử dụng các lệnh trên để vẽ cánh hoa nhé. 2 chương tình sa"
cùng vẽ 1 cách hoa dài 75 bước nhưng cách thể hiện màu sắc khác nhau.

set ben sec to Œ

set pen size to ẾĐ

Í move € =tep=
change pen size by ẾỀ

change pen se by ẾỀ
change pen color by @)

Xuất phát với nét bút = 1, đi 75 Xuất phát với nét bút = 1, đi 75 bước, sau
bước, sau mỗi 3 bước thì tăng mỗi 3 bước thì tăng kích thước bút vẽ lên Ï
kích thước bút vẽ lên 1 đơn vị. và màu vẽ lên 2 đơn vị,

Dựa trên cách vẽ bông hoa nhiều cánh từ bài học trước chúng ta sẽ vẽ các bông ""#
ø cánh có dạng như các hình sau.

a. Mỗi cánh hoa là 1 màu khác nhau. Ð, Mỗi cánh hoa là 1 rập hợp nhiềt
màu khác nhau.

Tọp chí PI Tạp 2 Số 1 ThớnØ ˆ

Cách vẽ hoa
n cánh, mỗi
cánh dài đ
bước.

Chương trình
vẽ hoa 7
cánh, mỗi
cánh là 1
mầu khác
nhau.

vẽ hình nhân
vật trên sân

khẩu.

“Thuật toán tạo các hoa này như sau.

Lặp lại n lần
Vẽ cánh hoa (theo 1 trong 2 cách trên).
Đi lùi lại đ bước.
Xoay trái 1 góc = 360/n độ.

Chương trình sau minh họa cho vẽ hoa kiểu a. trong hình trên.

+ Thiết lập các thông số ban đâu:

set en color to ˆ pick random Ể) to h
= cc e giá trị màu ngẫu nhiên, nét bút =

set pen size to ẾS 1, hạ bút.

Vồng lặp ngoài = số cánh hoa.

Đoạn chương trình vẽ 1 cánh hoa
(chiều dài = 75) có 1 màu duy
nhất.

change pen se by ẾS

  set men se to ẾS "an
Sẽ“... ) Thiết lập nét bút =1 và lùi 75 bước.
CON 259/7. 1 Xoay trái để vẽ cánh hoa khác.

16 6 20), CC Thay đổi màu cho cánh họa
tiếp theo.

Em hãy tự thiết kế chương trình vẽ bông hoa dạng b. nhé, chú ý rằng hoa dạng b.
khó hơn đạng a.

3. Lệnh stamp.

'Trong các chức năng vẽ đồ họa của Scratch không thể không nhắc đến 1 lệnh đặc
biệt: lệnh stamp.

Lệnh stamp sẽ vẽ hình ảnh nhân vật hiện thời lên màn hình. Ví dụ:

#
gử
t#®©a

Bây giờ chúng ta cùng nhau khám phá sức mạnh của lệnh stamp này nhé.

Em hãy tạo 1 nhân vật mới bằng cách vẽ 1 hình vuông trên màn hình, các bước
như sau:

go to random positlon

Chương trình ngắn trên sẽ vẽ 10
con mèo ngẫu nhiên trên màn hình
như hình bên.

- Nháy chuột lên biểu tượng ⁄ tại khu vực điều khiển nhân vật để tạo 1 nhân vật
mới bằng cách vẽ đồ họa trực tiếp.

Tộp 2 Số 1 Thớng 1. 2018. Tạp chí Pi


I8 VAO NVOL



Newsprie: # ⁄ @l

Em

Vẽ trực tiếp,

~ Trong cửa sổ vẽ đồ họa nháy nút Convert to Vector. để chuyển sang chế độ vy 4
hợa bằng các đối tượng, Màn hình sẽ thay đổi như hình sau với thanh công cụ vệ

nằm ở bên phải màn hình. Thực hiện tiếp theo chỉ dẫn.

tưryi —ừớ— .e `.“ ..
II 1. Chọn công cụnày
= để vẽ hình vuông/
chữ nhật.
ì Ô 4, Vẽ ] hình vưông
trên màn hình, chí
ý giữ phím Shiƒt
_= saa   ông khiyế
3. Chọn 2. Chọn màu
hình rỗng. vẽ tại khung này.

~ Tiếp theo, chúng ta thiết lập tâm của nhân vật tại góc trái dưới hình vuông. Các
bước làm như sau: `

1. Nháy vào núm)
để vào chức nãn§
"xác định tâm nhân
vật (xuất hiện 2
vuông góc}:

——mm .e SE CRƯ
tron 8

teenOH⁄* 2

2, Kéo thả chuột tế
vị trí góc trấi

của hình vô
nhà chuột:

ị

Tạp chí Pi Tạp28ố 1


Chú ý quan trọng.

'Vì sao cần xác định tâm của nhân vật? Vì các nhân vật sẽ xoay xung quanh tâm của
mình nên cần làm việc này. Trong các bước sau em sẽ hiểu vì sao cần xác định lại
tâm của hình vuông này.

Bây giờ chúng ta có thể khám phá lệnh stamp với hình vuông vừa tạo.

Em hãy viết và thực hiện đoạn chương trình ngắn sau đây và chạy thử, kết quả sẽ
như hình bên phải.

Chú ý là cần cho hình vuông xoay 1 góc đầy 360 độ.

2 giá trị này phải
thỏa mãn
4x90=360

=tamp.

turn ) TỔ degree=

Bây giờ chúng ta thay đổi 2 giá trị số (vòng lặp, xoay), cho vòng lặp tăng lên em sẽ
thấy hình ảnh thu được trên màn hình sẽ rắt đẹp.

ztamp
turn K) €R) degree=
K2;

=tamp.

turn K2 €B) degrees
E;

turn ) Ẩ) degrecs
~

Từ ví dụ này em có thể sáng tạo ra nhiều hình vẽ đẹp hơn nữa, sử dụng các hình
ảnh khác nhau của nhân vật,

4, Vẽ các con thú trong rừng

'Bây giờ chúng ta sẽ cùng thiết kế chương trình chính của bài học hôm nay: vẽ thú
trong rừng.

Tộp 2 Số 1 Thóng 1. 2018 Tợp chí Pi 40

I8 v© NyOL


€ thự trong
rung.sb2

Chương trình sẽ tự động
về hình ảnh các con thứ
trong rừng. Con thú và
nền sân khẩu được thể
hiện ngẫu nhiên.

4) Thiết lập các nhân vật
Em chỉ cần thiết lập 1 nhân vật duy nhất là 1 con thú trong rừng.

TE)_B7 Thurơng eng, TT --

san
Sau khi thiết lập 1
nhân vật đâu tiên,
nháy vào đây để bổ
sung thêm trang phục
là các con thú khác

muốn đưa vào bức
tranh của em.

test Ở /đị@

=

*/an

Thiết lập 1 nhân vật
với nhiều trang phục
khác nhau, mỗi hình
ảnh là 1 con thú mà
em định vẽ trong tranh.

SSố lượng trang phục
không hạn chế.

sa

Tợp chí PI Tạp2S61


b) Thiết lập nền sân khẩu.

B7 Thu tong tưng

Nháy vào nút này để bổ
sung nên sân khấu. Có thể
bổ sung không hạn chế số
lượng nên sân khấu chính
là nên của bức tranh em
định vẽ.

tersple. Ó / CN

©) Lập trình cho sân khẩu
Sân khấu sẽ hiện ngẫu nhiên một trong các hình ảnh nền sâu khấu.

=wätch backdrop to pick random ẾĐ to €}

4) Lập trình tự động vẽ các con thú trong rừng

Chương trình rất đơn giản, chỉ bao gồm 1 vòng lặp theo số lượng trang phục nhân
'Tại mỗi bước lặp, nhân vật sẽ chuyển động đến 1 vị trí ngẫu nhiên trên màn
hình, thực hiện lệnh stamp và chuyển sang trang phục và vòng lặp tiếp theo.

Đoạn chương
trình chính
Yế thứ trong
rừng bằng
lệnh stamp.

Bài học hôm nay đến đây kết thúc. Hy vọng các em cảm thấy vô cùng bổ ích và thú
vị qua bài học này.

Tộp 2 Số 1 Thóng 1. 2018 Tợp chí Pi 81

I8 V9 NVOL
