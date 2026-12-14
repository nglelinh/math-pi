---
layout: pi_article
issue_slug: "tap2-so05"
volume: 2
issue: 5
year: 2018
slug: "hoc-lap-trinh-scratch-bai-11"
section: "Toán của Bi"
title: "Học lập trình Scratch - Bài 11: Giới thiệu phong cảnh quê hương"
author: "Bùi Việt Hà"
pages: "54–59"
lang: vi
permalink: /pi/tap2-so05/hoc-lap-trinh-scratch-bai-11/
---

Š
l
ầ

mm...
HỌC LẬP TRÌNH SCRATCH

BÀI 11. GIỚI THIỆU PHONG CẢNH QUÊ HƯƠNG

Mục tiêu:

Học xong bài này em sẽ biết:

~ Thông điệp giữa sân khấu và nhân vật.

— Tương tác giữa nhân vật và sân khấu như thế nào?

~ Thiết kế chương trình giới thiệu hình ảnh quê hương.

Nội dung bài học

1. Sân khẩu gửi và nhận thông điệp

Trong bài học trước, chúng ta đã biết nhân vật có thể gửi và nhận thông điệp từ các
nhân vật khá:
Sân khẩu cũng là một đối tượng có thể điều khiển thông qua cửa số lập trình, và dọ
đó sân khẩu cũng có thể gửi và nhận thông điệp. Các lệnh gửi và nhận thông điệp
của sân khẩu hoàn toàn tương tự của nhân vật.

Thông điệp loï®
của sân khẩu. pc?
VY
sân khấu
2. Lệnh chuyển nền sân khẩu
Lệnh chuyển nền sân khấu có thể thực hiện bởi nhân vật và chính sân khấu.
Mỗi nền sân khẩu có tên (backdrop name) và số thứ tự (backdrop #).
Phân tham số của lệnh này được phá'
tch backdrop to. e ' H Ä.
chọn tên của nên sốn khấu muốn tho để
sedtch badkdrop to neotbachdrop Có thể chọn các tham số của lệnh như 301

— theo tên của nền sân khẩu.

— next backdrop: nên sân khẩu tiếp th*?

(dưới) trong danh sách.

—PreViows backdrop: nên sân khẩu trước
nữ backfop (trên) trong danh sách.
previous backdrop

LÊ
E 0

Trong lệnh này biến nhớ s sẽ lưu trữ thông

swátch backdrop to tin của tên nễn sân khẩu hoặc thứ tự nêm

sân khẩu muốn chuyển.

I8 V0© NyOL

3. Quan hệ tương tác giữa nhân vật và sân khấu
và sân khấu có thể tương tác với nhau thông qua biến nhớ hoặc

Ngoài ra còn một lệnh nữa tạo quan hệ giữa sân khẩu và nhân vật. Khi sân khẩu
thay đổi nền, nó sẽ tạo ra một sự kiện, nhân vật (hoặc chính sân kháu) có thể sử
dụng sự kiện này để đưa ra các lệnh tương ứng.

when backdrop switches to. Home
—

Ô đây chỉ được phép chọn tên của nền
sân khẩu.

Ví dụ khi chuyển sang một nền sâu khấu, chúng ta muốn cho nhân vật xuất hiện.
Khi đó đoạn chương trình sẽ là:

when backdrop.wtchez' toi Home —-  
show

4. Chương trình giới thiệu hình ảnh quê hương
Bây giờ, chúng ta cùng thiết kế chương trình chính của bài học hôm nay: giới thiệu
phong cảnh đẹp của quê hương em.

Thiết lập bốn nên
sân khẩu tưởng ứng
với các tên: Home,
12,3.

1. Đồng bằng.

Nevspte Ở /

lm

Thiết lập ba nhân vật: Giáo viên,
nút Home và nút Next.

2 Số 5 Thóng 6. 2018 Tạp chíPi S5

S6

Trang chính (trang home).
Giáo viên giới thiệu:

Việt Nam là đất nước vô cùng tvợ
đẹp, với các vùng miền đa dạng sịn,
thái. Mời các bạn cùng tham quạn
đất nước chúng tôi. Hãy nháy lạn
nút mũi tên phải để tham đuan tiếp
theo, nút mũi tên lên để quay về màn
hình chính.

'Yêu cầu của chương trình như sau:

Các trang giới thiệu chính phong cảnh quê hương sẽ bao gồm:

Trang 1: Đồng bằng.

Giáo viên giới thiệu: Đồng bằng là vựa
lúa của Việt Nam, là cái nôi của văn hóa
Việt. Việt Nam có hai vùng đồng bằng
lớn ở Bắc Bộ và Nam Bộ. Các vùng
ven biển trải dài của đất nước cũng là
đồng bằng.

Trang 2: Nam Bộ.
Giáo viên giới thì
đất cực Nam của đất nước vi
kênh rạch đọc ngang, với rất nhiều nét
văn hóa độc đảo. Đây là vùng đất rất đặc
biệt với các đặc sản, cây trái, tập quấn
văn hóa lâu đời.

'Trang 3: Trung du, miền núi.

Giáo viên giới thiệu: Trung du, miền núi
chiếm 3⁄4 diện tích cä nước. Đó là Việt
Bắc, Tây Bắc, dãy núi Trường Sơn, Tây
Nguyên. Đây là nơi sinh sống của 54 dân
tộc cùng là người Việt Nam. Có rất n
danh lam, thắng cảnh du lịch đẹp tại các
vùng đổi núi của đắt nước.

— Chương trình bắt đầu từ trang chính. Giáo viên sẽ xuất hiện và nói lời giới thiêu
chung. Giới thiệu xong thì giáo viên ẩn đi để người dùng quan sát hình ảnh qUÊ

hương trên màn hình.

~— Người dùng nháy nút Next > để chuyển sang trang tiếp theo. Nháy nút Ho?

+ để chuyển về trang chính.

Tộp 2 Số 6 Tháng 5.1

— Mỗi khi chuyển sang trang mới, giáo viên lại xuất hiện và nói
chủ đề tương ứng. Giới thiệu xong thì giáo viên ẩn đi để người dùng quan sát
ảnh quê hương trên màn hình.

a) Thiết lập nhân vật t
'Thiết lập ba nhân vật: giáo viên, thũi tên Next và mũi tên Home như sau.

Teacher

b) Thu âm trực tiếp lời thuyết mình
Thu âm trực tiếp bốn lời thuyết minh cho giáo viên theo đúng yêu cầu của chương.
trình và đặt tên các đối tượng âm thanh này là Home, 1, 2, 3.

mm sơ

c) Thiết lập nên sân khẩu

'Em cần tìm trên mạng bốn hình ảnh tương đương bồn chủ đề như chương trình đã
chỉ ra.

1. Home Page. Đắt nước Việt Nam.
2. Đồng bằng.
3. Nam Bộ.

Sau khi đã có bồn ảnh trên, em có thể đưa ảnh vào nền sân khẩu bằng cách nháy

4-
lên nút ÂÏ trong cửa sổ điều chỉnh nền sân khẩu dưới đây.

¡ Mewbackdrop: _,

NNháy nút này để đưa một tệp hình
ảnh từ bên ngoài vào tạo nên sân
khẩu mới.

lỘp 2 Số 5 Thóng 5. 2018 Tọp chí Pi g

I8 VAO NyOL

Đặt tên các nền sân khấu này lần lượt là Home, I, 2, 3.

4) Các biến nhớ cần thiết lập

Num

thuyet-minh

thiệu mới.  

e) Lập trình cụ thể
Các nút lệnh Home, Next.

+ =>

Nút này sẽ xuất hiện trên tất cả các   Nút này sẽ xuất hiện trên tắt cả các
trang, trừ ra trang chính. Nháy lên nút   trang, trừ ra trang cuối cùng. Nháy lên
này sẽ gửi thông điệp Home. nút này sẽ gửi thông điệp Next.

Sadelspz. Sf Stape.. < “Mam) TIẾT

hen th =prte chcked
EnmsdcSet No.

Sân khấu sẽ nhận và xử lý các thông điệp Next, Home.

Sân khẩu.

switch baciedrep to Home

when 1 receivel Home when 1 receivel Nex
swátch backdrop to Home _   switch backdrop to nextbackdrop
Giáo viên.

Giáo viên sẽ xử lý mỗi khi chuyển đổi nền sân khấu. Giáo viên sẽ phát âm thanh vÀ
thể hiện lời thuyết minh trên màn hình.
Sau khi giổi thiệu xong, đợi mười giây thì ẩn đi.

Đoạn chương trình sau mô tả sự kiện khi chuyển đổi sang trang chính.

58 Tọp chí Pi Tộp 2 Số 6 Thống 6. 201Ê

Việt Nam 12 đặt nưộc về cùng tụ

b
ỗ
den Mây nhảy lần nút môi tên phải để tham quan tiếp theo,

ĐJ sục mũi tàn lần để quay và mìn hình chính, j

\c trang khác, giáo viên sẽ xử lý tương tự.
Từ chương trình này, em có thể mở rộng để thiết kế chương trình tương tự với số
lượng trang thông tỉn không hạn chế.

Tọp chí Pi g9,
