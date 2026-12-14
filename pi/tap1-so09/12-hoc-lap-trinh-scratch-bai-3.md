---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: "hoc-lap-trinh-scratch-bai-3"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 3: Chim bay"
author: "Bùi Việt Hà"
pages: "57–64"
lang: vi
permalink: /pi/tap1-so09/hoc-lap-trinh-scratch-bai-3/
---

HOANCUAIBI

HỌC LẬP TRÌNH SCRATCH
BÀI 3. CHIM BAY —

Mục tiêu:

Học xong bài này em sẽ biết:

~ Mô tả chim vỗ cánh như thế nào.

~ Mô tả chim bay trên trời.

~ Thể hiện các vật thể bay như thế nào.

Nội dung bài học

Mục đích của bài học này em sẽ xây dựng và thiết kế chương trình mô tả 1 con
chim bay trên trời, từ trái sang phải của màn hình. Chúng ta hãy bắt đầu một dự án
Scratch mới.

1. Có thể mô tả chim vỗ cánh bay được không?

Em hãy xóa nhân vật con Mèo (bằng cách ẩn đi hoặc nháy chuột phải lên Mèo và
thực hiện lệnh delete để xóa).

Bây giờ em sẽ bổ sung nhân vật con chim biết vỗ cánh.

- Nháy lên biểu tượng nhỏ 'Ÿ tại khu vực phía dưới sân khấu.

~ Cửa sổ sau xuất hiện. Em chọn con chim Parrot (con vẹu) như trong hình dưới

'Nháy chọn nhân vật
mới tại đây và nháy
nút OK,

lộP 1 Số 9 Thóng 9, 2017 Tọp chí Pi 57

¡SN Cung)


~ Hình ảnh nhân vật con chim mới xuất hiện trên màn hình như hình sau.

TOÁN CỦA BỊ

» Hình ảnh con chim
Seo:

trên màn hình chính.

các trang phục (Costumes) của con chim này, em sẽ thấy có 2 trang phục như hình

(a) Bây giờ chúng ta sẽ lập trình cho con Parrot vỗ cánh khi bay. Em hãy quan sát
 
Sau:
 

Trang phục Szss - cowme

Mưộc đánh GÌ se; —.— Nháy lên nút trang phục (Coslumes)

SỐ từ I.  của nhân vật con chim.
Mỗi trang
phục có
tên riêng
của mình.

Em sẽ nhìn thấy 2 hình ảnh (hay trang
phục) của nhân vật con chim này. 2
trang phục này sẽ giúp em lập trình
cho chỉm vỗ cánh bay.

Pamete

Mỗi trang phục có 1 tên riêng và số thứ tự riêng trong danh sách. Ví dụ đối với
Parrot thì 2 trang phục này được đánh số 1, 2 và có tên porro†-q và porrol-b
tương ứng.

“Trong Scratch có 2 lệnh điều khiển nhân vật thay đổi trang phục.

Chuyển trang phục có tên cho trước,

Ceemn Chuyển trang phục tiếp theo. Nếu đang ở cuối

danh sách thì quay lại trang phục đầu tiên.

Để mô tả con Parrot đập cánh liên tục chúng ta sẽ dùng lệnh BE vì dưa
vào bên trong một vòng lặp vô hạn, lệnh forever.

Nếu kiểm tra nhóm lệnh trên, em sẽ thấy chìm vỗ cánh
Để cho hợp lý hơn em hãy đưa thêm I lệnh chờ vào bên
sau:

quá nhanh, không hợp lý.
trong vòng lặp, ví dụ nhứ

= Tợp chí Pi Tộp 1 Số @ Thóng 9. 2017

—

Chương trình

mô phòng
chìm võ cánh Sau mỗi lần thay đổi trang phục, nhân chờ
dựa trên hình 0.2 giây để thực hiện tiếp lần thay đổi sau. Đây

ảnh của trang
phục:

chính là mô phỏng của chim vỗ cánh.

(b) Để mô tả việc vỗ cánh bay hoàn hão hơn chúng ta sẽ lập trình bổ sung cho
chim bay lên bay xuống trong quá trình bay.

Để mô tả động tác "bay lên, bay xuống” chúng ta sẽ dùng lệnh EBSSĐE), Giá
trị số của lệnh chính là độ cao (tính theo điểm - point của sân khấu) của chim khi
bay lên. Nếu số lớn hơn 0 thì chim bay lên, nếu nhỏ hơn 0 thì chim bay xuống.

Em có thể nghĩ đến nhóm lệnh sau để mô tả chim bay lên bay xuống:

'Tuy nhiên quan sát em sẽ thấy con chim bị giật mỗi khi lên hoặc xuống. Do đó
chúng ta sẽ tìm 1 cách thể hiện khác. Sau đây là 1 cách thể hiện đó.

Chủ ình
Ki Vai bọn Chúng ta thay thể lệnh
chìm bay lên, bằng nhóm lệnh lặp.
bay xuống
nhịp nhàng. Š
change y by
Nhóm lệnh repedt (10) ở trên thực chất tương đương với lệnh nhưng
kết quả chim sẽ bay lên rất mượt. Tương tự mô tả khi chim bay xuống.
Như vậy em hãy viết chương trình điều khiển nhân vật chìm Parrot như sau
=..:)—
  next costume.

Tộp 1 Số ọ Thóng 9. 2017 Tọp chí Pi 5

l8 v© NVOL


SN

Em có nhận xét là thực chất chim vẫn không “bay” mà chỉ vỗ cánh và lên xuống
lô tả chim. bay

Đó chính là bí mật mắu chốt quan trọng nhất của bài học nà)
nhưng thực chất chim vẫn đứng yên.
đưa thêm vào các tòa nhà và điều khiển các tòa

Để mô tả chim bay chúng ta ‹
qua đó tạo ra hiệu ứng như chim đang bay từ trái

nhà này “bay” từ phải sang
sang phải.

2. Bổ sung tòa nhà biết “bay”,
Em thực hiện thao tác bổ sung thêm nhân vật, và lần này đưa thêm nhân vật có. tên
Building (tòa nhà) vào sân khấu như hình dưới đây.

Em thực hiện thao tác bổ sung thêm nhân vật, và lần này đưa thêm nhân vật có tên
Building (tòa nhà) vào sân khấu như hình dưới đây.

TY Nhân vật
` tồa nhà
_ này có I0
=< ' trang phục
< E=s tương ứng
ä - nU to
- ' với 10
BI Ì kiểu nhà
ã. n) khác nhau.
<

tevsge Ó / GA

Bây giờ chúng ta sẽ lập trình điều khiển tòa nhà này “bay” từ phải sang trái để tạo
hiệu ứng nhìn thấy con chỉm vỗ cánh bay từ trấi sang phải.

'Tắt cä các tòa nhà (nếu có) phải được lập trình để dịch chuyển sang trái với cùng
một vận tốc. Chúng ta sẽ sử dụng lệnh ESSBEPE2 dể thực hiện diều này, ở đây
giá trị -2 chính là vận tốc dịch chuyển sang trái của tòa nhà. Đoạn chương trình có
thể như sau.

cần điều khiển sao cho khi đó tòa nhà biến mắt và xuất hiện lạ Lô bê ph mà
hình. Làm dược điều đó cần thực hiện điều sau:

Nếu tọa độ x của tòa nhà < —240 thì thiết lập lại tọa độ x của tòa nhà là 240.

Để có thể lập trình được yêu cầu trên chúng ta cần các lệnh hỗ trợ sau của ScralcP?

Tạp chí Pi Tộp 1 Số 9 Thóng 9. 2017

_


thức kiểm tra so sánh nhỏ hơn. Biểu thức này lấy từ

nhóm lệnh Opcrators.
S=== Giá trị này luôn chỉ ra chính xác tọe độ x của nhãn vật.
[—-=@  Lệnh thiết lập tợa độ cụ thể x của nhân vật.

tra nếu tòa nhà gặp cạnh trái màn hình sẽ tự biến

nhiên giữa 1 và 10. Đây là 1
iểu sâu hơn vẻ lệnh này trong

lệnh rất quan trọng của Scrztch. Chúng ta sẽ tì
bài học san.
“Tổng kết lại chúng ta có đã hoàn thành chương trình điều khiển tòa nhà.

Chương trình
điêu khiển tòa
nhà "bay" để
tạo hiệu ứng
bay của chỉm.

==—._-=..

3. Tạo thêm nhân vật và chương trình bằng cách sao chép.
Để cho hình ảnh các tòa nhà thêm phong phú chúng ta sẽ bổ sung thêm nhân vật
tòa nhà. Thực hiện các thao tác tương tự bước trên, em sẽ bổ sung thêm nhân vật

Building2.
Fan Bướng — B#mgEE

'Việc điều khiển Building2 hoàn toàn tương tự Building nên chúng ta cần sao chép.
đoạn chương trình có sẵn của Building sang cửa sổ lệnh của Building2. Thao tác
sao chép này rất đơn giản được mô tả trong hình sau.

éI

0 1 9ó 9 Thóng 9. 2017 Tọp chí Pi


T

TOÁN CỦA BỊ

3. Dùng chuột kéo thả I chương trình
sang biểu tượng của nhân vật đích để
sao chép chương trình này.

⁄< — S—_
E ———
ấ —--e.e)
cả y—c (742 RIEEEL-STC
» m
à *‹ Sứ
_— x _——.-0i  

1 Nháy chọn nhân 2. Đây là cửa số lệnh
vật gốc (đã có chương của nhân vật gốc (đã
trình) có chương trình).

4. Bổ sung nền trời cho sân khấu

Chúng ta sẽ bổ sung nền sân khấu là hình ảnh bầu trời đế chương trình thêm hấp
dẫn. Các bước thực hiện như sau:

- Nháy chuột lên nút #Ï ở phía dưới sân khấu.

- Xuất hiện cửa sổ các hình ảnh như sau. Em hãy chọn hình ảnh bầu trời, ví dụ
blue sky như hình dưới đây

- Chọn hình và nháy nút OK.

~ Nháy lên hình ảnh nền sân khấu phía dưới, phía trên nháy chọn nút Backdrops
sau đó nháy chọn nên sân khấu vừa tạo. k


5. Bổ sung các đám mây

Trong bước này, chúng ta sẽ bổ sung thêm các đám mây và điều khiển chúng
chuyển động tương tự các tòa nhà.
'Thao các bổ sung đám mây hoàn toàn tương tự trên. Trong Scratch đã có sẵn nhiều.

nhân vật như vậy, em hãy chọn nhân vật có tên Clouds vì nhân vật này có 4 trang
phục khác nhau.

'Việc lập trình cho đám mây sẽ gần tương tự như tòa nhà, do đó bước đầu em sao
chép đoạn chương trình đã có với tòa nhà sang nhân vật đám mây và sửa đi vài
chỗ.

'Đoạn chương trình điều khiển đám mây như sau:

Đám mây chuyển động
sang trái với vận tốc
giống như tòa nhà.

Chú ý tại đây, nhân
vật đám mây chỉ có
4 trang phục.

switch costume to Ếpáck random €Ề to €}

Điểm khác biệt lớn nhất giữa việc điều khiển đám mây và tòa nhà là ở tính chất
sau: các tòa nhà luôn phải cố định tọa độ y nhưng đám mây có thể thay đổi. Trên
màn hình các đám mây có thể xuất hiện ở bên phải với các độ cao khác nhau. Do.
đó chúng ta sẽ thêm 1 lệnh nữa điều chỉnh vị trí độ cao (hay tọa độ y) của đám
mây khi xuất hiện bên phải màn hình. Lệnh đó như sau:

Ý nghĩa: thiết lập tọa độ y là 1 giá trị ngẫu nhiên

giữa 50 và 170.

Lệnh này được đưa vào chương trình ở 2 vị trí, kết quả như sau:

1 Số 9 Thống 9. 2017


I8 v0 NyOL


TOÁN CỦA BỊ

Ị

Chương
trình hoàn
chỉnh điều
khiển nhân
vật đầm
mây,

Chương
trình hoàn
chỉnh điều
khiển nhân
vật máy
bay.

xet v to (PEEZsio 1o 6E
witch costume to PK vasdom €9 i5

———#“.2)

6. Bổ sung máy bay

Cuối cùng chúng ta sẽ bổ sung thêm 1 máy bay, cho máy bay chuyển động chậm
từ trái sang phải màn hình. Các thao tác tương tự như các bước trên.

Chương trình điều khiển máy bay như sau:

Hình ảnh cuối cùng của chương trình Chim bay của em hôm nay sẽ như sau:

_Tạp chíPl _= Tộp 1 Số 9 Thóng 9. 2017

