---
layout: pi_article
issue_slug: "tap3-so09"
volume: 3
issue: 9
year: 2019
slug: "chia-doan-thang-bang-gap-giay-nhat-ban"
section: "Quán Toán"
title: "Chia đoạn thẳng bằng gấp giấy Nhật Bản"
author: "Nguyễn Thị Trà My"
pages: "30–32"
lang: vi
permalink: /pi/tap3-so09/chia-doan-thang-bang-gap-giay-nhat-ban/
---

*Nguyễn Thị Trà My (Đại học Thăng Long)*

Nghệ thuật gấp giấy Origami hẳn đã không còn xa lạ gì với các bạn nhỏ chúng mình. Tên gọi của bộ môn nghệ thuật này vốn được ghép từ hai từ "ori" là "gấp" hay "xếp" và "kami" là giấy. Như vậy, chỉ bằng những thao tác gấp đơn giản mà chúng mình có thể biến một mảnh giấy hình vuông thành những hình dạng khác nhau, có thể là con vật, bông hoa hay bất kỳ hình khối phức tạp nào đó.

Thông thường để chia một đoạn thẳng thành nhiều đoạn bằng nhau, người ta phải sử dụng thước kẻ và compa. Trong bài viết này, chúng ta hãy cùng Pi tìm hiểu một cách làm việc này bằng gấp giấy. Ta xem đoạn thẳng này là một cạnh của hình vuông có độ dài là $$1$$ đơn vị. Nào các em hãy chuẩn bị một mảnh giấy hình vuông, một chiếc bút chì để đánh dấu những điểm, chỉ thế thôi và không dùng thước kẻ hay compa đâu nhé.

Các nét gấp origami cơ bản liên quan đến thao tác đặt điểm lên điểm hoặc cạnh lên cạnh và tạo ra những nếp gấp. Hẳn là các em đều quen thuộc với 2 thao tác gấp giấy sau đây:

- **Kiểu gấp sách** (chập 2 cạnh đối diện của hình vuông vào nhau) (Hình 1a).
- **Kiểu gấp chéo** (đặt một đỉnh của hình vuông lên đỉnh đối diện) (Hình 1b).

![Nét gấp cơ bản](/public/pi/tap3-so09/figures/p30-hinh1-net-gap-co-ban.svg)

*Hình 1: Nét gấp cơ bản.*

Với thao tác gấp sách chúng ta đã xác định được trung điểm của cạnh hình vuông. Tức là ta đã chia đoạn thẳng thành hai phần bằng nhau. Chia đoạn thẳng đó thành 4 phần bằng nhau cũng thật dễ dàng phải không nào?

![Đánh dấu trung điểm của cạnh bằng kiểu gấp sách](/public/pi/tap3-so09/figures/p30-hinh2-gap-sach.svg)

*Hình 2: Đánh dấu trung điểm của cạnh bằng kiểu gấp sách.*

Nếu chúng ta muốn chia đoạn thẳng $$AB$$ có độ dài $$1$$ thành $$m$$ đoạn có độ dài như nhau, ta chỉ cần xác định được điểm $$M$$ trên $$AB$$ mà $$AM$$ hoặc $$BM$$ có độ dài là $$\frac{1}{m}$$. Điểm $$M$$ như vậy được gọi là *điểm chia $$m$$* của đoạn thẳng $$AB$$.

Bây giờ chúng ta cùng thực hiện thao tác như sau: lấy đỉnh ở cạnh đặt vào trung điểm vừa tìm được của cạnh trên và tạo nếp gấp.

![Đặt đỉnh bên phải phía dưới lên trung điểm vừa đánh dấu](/public/pi/tap3-so09/figures/p31-hinh3-gap-dinh.svg)

*Hình 3: Đặt đỉnh bên phải phía dưới lên trung điểm vừa đánh dấu.*

Ta đặt tên cho một số điểm như sau:

![Đặt tên cho các điểm](/public/pi/tap3-so09/figures/p31-hinh4-dat-ten.svg)

*Hình 4: Đặt tên cho các điểm.*

Chúng ta sẽ xem có những điều thú vị gì nhé!

Đầu tiên, xét tam giác $$\triangle DEF$$, ta sẽ tính độ dài cạnh $$DF$$. Đặt $$DF = a$$. Khi đó $$FC = 1 - a$$. Do cách gấp nên ta lại có $$EF = FC$$, và $$EF = 1 - a$$. Vì $$E$$ là trung điểm, $$DE = \frac{1}{2}$$. Áp dụng công thức Pythagore ta có:

$$(1 - a)^2 = a^2 + \left(\frac{1}{2}\right)^2.$$

Ta giải phương trình và được $$a = \frac{3}{8}$$. Do đó $$DF = \frac{3}{8}$$ và $$EF = 1 - a = \frac{5}{8}$$.

Tiếp theo, xét tam giác $$\triangle EAH$$. Vì đỉnh $$C$$ của hình vuông được đặt trùng lên trung điểm $$E$$, nên $$\widehat{HEF}$$ là góc vuông. Do đó hai tam giác $$\triangle EAH$$ và $$\triangle FDE$$ đồng dạng. Chính vì vậy $$\triangle AEH$$ cũng là tam giác Pythagore. Ta có tỉ lệ thức sau:

$$\frac{DF}{DE} = \frac{AE}{AH}.$$

Do đó

$$\frac{\frac{3}{8}}{\frac{1}{2}} = \frac{\frac{1}{2}}{AH}.$$

Vậy $$AH = \frac{2}{3}$$.

Giá trị của $$AH$$ cho thấy $$H$$ chính là *điểm chia 3* của cạnh của hình vuông!

Một điều thú vị nữa mà chúng ta có thể thấy sau thao tác gấp giấy vừa rồi, đó là $$\triangle DEF$$ là một tam giác Pythagore!

$$FD : DE : EF = \frac{3}{8} : \frac{1}{2} : \frac{5}{8} = 3 : 4 : 5.$$

Tam giác Pythagore được sử dụng bởi người Babylon, người Ai Cập cổ đại để khảo sát đất đai dọc lưu vực sông Nile. Chúng ta cũng biết rằng để dựng được tam giác Pythagore theo phương pháp của Euclid thì chúng ta cần thước kẻ và compa. Vậy mà bằng Origami, thật tuyệt vời chúng ta vừa tạo được tam giác Pythagore chỉ với một thao tác gấp giấy!

Quay trở lại bài toán ta đang xét, ta tiếp tục xét tam giác $$\triangle AEH$$, ta có:

$$\frac{DF}{EF} = \frac{AE}{HE}.$$

Do đó

$$\frac{\frac{3}{8}}{\frac{5}{8}} = \frac{\frac{1}{2}}{HE}.$$

Vậy $$HE = \frac{5}{6}$$. Như vậy điểm $$H$$ cho phép ta *chia 6* đoạn thẳng $$EI$$.

Lúc này ta lại xét tam giác vuông $$\triangle GIH$$. Ta có $$\widehat{GIH} = \widehat{EHA}$$ do hai góc đối đỉnh. Và do đó hai tam giác $$\triangle GIH$$ và $$\triangle EAH$$ đồng dạng. Như vậy

$$GI : IH : HG = 3 : 4 : 5.$$

Lại có $$EI = CB = 1$$ và $$HI = EI - EH = 1 - \frac{5}{6} = \frac{1}{6}$$.

Các em hãy thử xem xét những tam giác khác trong hình để khám phá thêm những tính chất khác sau một nét gấp đơn giản đó nhé.

Chúng ta xét tình huống tổng quát hơn: nếu ta lấy đỉnh dưới bên phải đặt lên một điểm nào đó của cạnh trên thay cho trung điểm ở phần trước thì sẽ thế nào nhỉ?

![Trường hợp tổng quát](/public/pi/tap3-so09/figures/p32-hinh5-tong-quat.svg)

Để thuận tiện ta đặt $$x$$ là độ dài đoạn $$DE$$ và độ dài những đoạn khác như trong hình sau đây.

Áp dụng định lý Pythagore cho tam giác $$DEF$$ ta được $$y_1 = \frac{1 - x^2}{2}$$. Ngoài ra, tam giác $$\triangle DEF$$ và $$\triangle AHE$$ đồng dạng nên $$y_3 = \frac{1 + x^2}{1 + x}$$.

Ta cũng có $$EC \perp GF$$. Do đó $$\triangle DEC$$, $$\triangle KFC$$ đồng dạng và $$\triangle CDE = \triangle GJF$$. Từ đó ta có $$FJ = x$$ và $$y_4 = \frac{(1 - x)^2}{2}$$.

Thử với một vài giá trị của $$x$$ ta có bảng sau:

| Đại lượng | $$x = \frac{1}{2}$$ | $$x = \frac{1}{4}$$ | $$x = \frac{3}{4}$$ |
| --- | --- | --- | --- |
| $$y_1$$ / $$1 - y_1$$ | $$\frac{3}{8}$$ / $$\frac{5}{8}$$ | $$\frac{15}{32}$$ / $$\frac{17}{32}$$ | $$\frac{7}{32}$$ / $$\frac{25}{32}$$ |
| $$y_2$$ / $$1 - y_2$$ | $$\frac{2}{3}$$ / $$\frac{1}{3}$$ | $$\frac{2}{5}$$ / $$\frac{3}{5}$$ | $$\frac{6}{7}$$ / $$\frac{1}{7}$$ |
| $$y_3$$ / $$1 - y_3$$ | $$\frac{5}{6}$$ / $$\frac{1}{6}$$ | $$\frac{17}{20}$$ / $$\frac{3}{20}$$ | $$\frac{25}{28}$$ / $$\frac{3}{28}$$ |
| $$y_4$$ / $$1 - y_4$$ | $$\frac{1}{8}$$ / $$\frac{7}{8}$$ | $$\frac{9}{32}$$ / $$\frac{23}{32}$$ | $$\frac{1}{32}$$ / $$\frac{31}{32}$$ |

Vậy là bằng Origami, ta có thể tìm được những điểm chia hai, ba, bốn, năm, sáu, bảy, tám cho một cạnh của hình vuông.

Vậy còn bài toán tổng quát với $$m$$ là số nguyên dương nào đó tìm điểm chia $$m$$ của đoạn thẳng thì sao? Các em hãy tìm tòi và gửi những suy nghĩ của mình về toà soạn Pi nhé.

### Tài liệu tham khảo

- Kazuo Haga, *Origamics Mathematical Explorations through Paper Folding*.
