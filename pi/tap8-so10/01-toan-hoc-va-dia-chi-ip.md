---
layout: pi_article
issue_slug: "tap8-so10"
section: "Toán học và Cuộc sống"
title: "Toán học và địa chỉ IP"
author: "Nguyễn Hoàng Vũ"
pages: "2–7"
lang: vi
permalink: /pi/tap8-so10/toan-hoc-va-dia-chi-ip/
---

*Nguyễn Hoàng Vũ (Hà Nội)*

Địa chỉ IP là một khái niệm trong tin học mà chúng ta hay được nghe nhắc đến nhưng không phải ai cũng biết một cách chi tiết về nó. Trong bài viết này, chúng ta hãy cùng Pi tìm hiểu xem toán học có vai trò thế nào trong các tính toán liên quan đến địa chỉ IP.

## 1. TCP/IP – nền tảng của mạng máy tính

Vào năm 1969, theo đề xuất của một số nhà nghiên cứu, chính phủ Mỹ đã tài trợ cho việc xây dựng một hệ thống mạng có thể kết nối nhiều trung tâm nghiên cứu khoa học trong nước sử dụng các công nghệ mới về cả phần cứng lẫn phần mềm. Mang tên gọi ARPANET, nó bắt đầu được vận hành vào ngày 29 tháng 10 năm 1969.

Tin nhắn đầu tiên được gửi qua mạng ARPANET có nội dung chỉ gồm $$2$$ ký tự: `"lo"`. Người gửi lúc đó muốn gõ từ `"login"` nhưng do hệ thống bị sập nên chỉ có $$2$$ ký tự trên được gửi. Phải một tiếng sau, nó mới hoạt động bình thường và chuyển nốt phần còn lại. Tuy khởi đầu có phần trục trặc, ARPANET vẫn phát triển nhanh chóng. Với tốc độ $$56\text{ kbit/s}$$, nó đánh dấu một bước tiến lớn trong việc truyền thông tin và dần dần được mở rộng kết nối tới thêm nhiều trung tâm nghiên cứu ở Mỹ cũng như bên ngoài. Thông qua hệ thống mạng mới này, các đơn vị tham gia có thể trao đổi các tài liệu nghiên cứu mới nhất một cách tức thời không cần mất thời gian in văn bản rồi chuyển qua bưu điện.

Với số lượng người dùng tăng lên, NCP, hệ thống giao thức truyền tải của ARPANET, bắt đầu cần được thay thế bằng một giao thức tốt hơn. Robert Kahn và Vinton Cerf, hai trong số các tác giả của NCP, đã tiến hành xây dựng một giao thức mới để truyền thông giữa các trạm trong ARPANET.

Một ngày tháng 6 năm 1973, Cerf ngồi trong sảnh một khách sạn tại San Francisco khi đang tham dự một hội thảo. Ông và Kahn đã làm việc với nhau hơn ba tháng về việc xây dựng giao thức mới, đặc biệt là vấn đề truyền gói tin giữa các mạng khác nhau. Hệ thống ARPANET sử dụng công nghệ chuyển gói tin thay vì công nghệ chuyển mạch như đường truyền điện thoại. Băng thông được tận dụng tốt hơn nhưng việc chuyển thông tin đã được chia thành các gói nhỏ qua mạng lại phức tạp hơn nhiều.

Cerf bắt đầu vẽ lên mặt sau một tấm phong bì những ý tưởng mà hai người đã thảo luận. Các đám mây ($$N_1, N_2, N_3$$) biểu tượng cho ba mạng phục vụ chuyển gói: ARPANET, radio và vệ tinh. Các hình vuông biểu diễn các máy tính nối vào các mạng đó (ký hiệu $$H$$ – Host). Bản thân các mạng có sẵn là không thể sửa đổi được và chúng cũng không biết mình nằm trong một mạng Internet. Cerf bắt đầu thêm vào các máy tính khác: các *gateway* (ký hiệu $$G$$). Các máy tính này có thông tin về các mạng trong hệ thống.

![Sơ đồ TCP/IP của Vinton Cerf](/public/pi/tap8-so10/figures/fig01-tcp-ip-cerf.svg)

*Hình 2. Mô phỏng hình vẽ nháp về TCP/IP ở khách sạn được Vinton Cerf vẽ lại sau này.*

Nhìn vào biểu đồ, Cerf nảy sinh một ý tưởng để giải quyết vấn đề. Ông miêu tả giải pháp của Kahn và mình giống với một bộ các bưu thiếp và phong bì. Gói tin được gửi đi cũng giống như một bưu thiếp được lồng trong phong bì. Bưu thiếp sẽ chứa tin nhắn và địa chỉ cần đến cuối cùng còn địa chỉ trên phong bì sẽ là địa chỉ của nơi đến trong mạng nội bộ hoặc địa chỉ của một gateway dẫn đến mạng tiếp theo trên đường đi đến địa chỉ cuối.

Khi một tin nhắn đi đến gateway tiếp theo, gateway này sẽ mở phong bì và kiểm tra địa chỉ trên bưu thiếp. Nếu địa chỉ nơi đến thuộc mạng mà gateway chịu trách nhiệm, nó sẽ đưa thông tin đến nơi cần bằng một phong bì phù hợp trong mạng nội bộ, còn nếu không, thông tin sẽ nằm trong một phong bì gửi đến một gateway khác trên đường đi. Quá trình này lặp lại cho đến khi tin nhắn đến địa chỉ cuối cùng. Đây cũng là ý tưởng cơ bản về cách hoạt động của mạng Internet cho đến ngày nay.

Giao thức mới được Cerf và Kahn đặt tên là TCP (Transmission Control Protocol – Giao thức kiểm soát truyền tải). TCP được hoàn thiện trong giai đoạn 1973–1974. Sau đó, nó được tách thành hai phần trong phiên bản 4. Phần xử lý truyền gói tin vẫn được giữ nguyên tên gọi TCP, còn phần định tuyến chịu trách nhiệm xác định đường đi của gói tin được đặt tên là IP (Internet Protocol – Giao thức Internet). Giao thức IP phiên bản 4 này còn được viết tắt là IPv4 (*v* viết tắt từ *version*). Giao thức TCP/IP nhanh chóng được chuẩn hóa trong ARPANET cũng như các mạng máy tính khác và trở thành cơ sở cho quá trình vận hành của các mạng máy tính cho đến ngày nay. Khi nói đến mạng Internet hiện tại, người ta hay nhắc đến Tim Berners-Lee với ý tưởng về mạng World Wide Web và giao thức HTTP, tuy nhiên những đóng góp của Kahn và Cerf liên quan đến TCP/IP cũng là nền tảng thiết yếu của hệ thống mạng mà chúng ta đang sử dụng.

> **Internet và Web**
>
> Internet và Web là hai thuật ngữ hay được dùng lẫn lộn. Tuy nhiên, về mặt kỹ thuật, Internet được dùng chỉ hệ thống mạng toàn cầu kết nối các mạng khác nhau lại thành một còn Web (tức World Wide Web) là tập hợp các thông tin được truy cập qua Internet dưới dạng các trang Web và hoạt động ở phía trên Internet. Ngoài Web, mạng Internet còn hỗ trợ các giao thức không liên quan đến Web, phục vụ việc gửi email hay truy cập file.

## 2. Hệ cơ số nhị phân và IPv4

Trong giao thức IP, để phân biệt các thiết bị trong một mạng (mạng Internet hoặc các mạng nhỏ hơn) với nhau, mỗi một thiết bị sẽ được gắn một địa chỉ IP. Địa chỉ IP có thể là riêng biệt cho thiết bị (IP tĩnh) hoặc được cấp phát mới từ những địa chỉ IP mà nhà cung cấp Internet còn trống vào thời điểm kết nối (IP động). Về cơ bản, mỗi một địa chỉ IP được lưu trong máy tính dưới dạng một chuỗi nhị phân $$32$$ bit. Mỗi bit sẽ nhận giá trị $$0$$ hoặc $$1$$. Địa chỉ IP được chia làm $$4$$ phần bằng nhau, mỗi phần ứng với một byte (tức $$8$$ bit). Khi hiển thị địa chỉ IP, máy tính sẽ chuyển giá trị của mỗi byte từ hệ cơ số nhị phân về hệ thập phân và dùng dấu chấm để ngăn cách. Ví dụ, địa chỉ có dạng bit:

$$11000000\ 10101000\ 00000101\ 10011010$$

sẽ được hiển thị là `192.168.5.154`. Chẳng hạn, với byte đầu tiên ta có:

$$1 \cdot 2^7 + 1 \cdot 2^6 + 0 \cdot 2^5 + 0 \cdot 2^4 + 0 \cdot 2^3 + 0 \cdot 2^2 + 0 \cdot 2^1 + 0 \cdot 2^0 = 192.$$

Bạn đọc có thể tự kiểm tra các byte còn lại. Do mỗi byte chỉ có $$8$$ bit nên giá trị trong hệ thập phân của mỗi byte chỉ có thể thuộc khoảng từ $$0$$ đến $$255$$.

> Trong thực tế, ta thường truy cập các trang web bằng tên miền có dạng ký tự, ví dụ `abc123.com`. Tên miền này sẽ được tra cứu qua một hệ thống máy chủ quản lý tên miền (DNS – Domain Name System) để cho ra địa chỉ IP tương ứng giúp tiến hành truyền tải thông tin.

Trong giao thức IP, phần đầu của địa chỉ IP sẽ là địa chỉ mạng. Các thiết bị đầu cuối từ cùng một tổ chức sẽ có phần địa chỉ mạng giống nhau và được phân biệt bằng các bit còn lại. Vào giai đoạn giao thức IP mới ra đời, chỉ có mỗi mình byte đầu tiên được sử dụng để chứa địa chỉ mạng, tức là toàn bộ mạng Internet chỉ có $$256$$ địa chỉ mạng, mỗi mạng kết nối đến $$16$$ triệu thiết bị. Lúc đó người ta coi như vậy là đã đủ cho nhu cầu của cả thế giới. Tuy nhiên, chỉ một thời gian ngắn sau, do nhu cầu cần phải có nhiều địa chỉ mạng hơn, một giải pháp tạm thời được tiến hành là tạo ra các lớp (*class*) địa chỉ mạng:

- **Lớp A** sử dụng byte đầu tiên cho địa chỉ mạng, và bit đầu tiên luôn là $$0$$. Sử dụng $$7$$ bit còn lại ta có $$128$$ địa chỉ mạng khác nhau, mỗi địa chỉ mạng đáp ứng được $$16$$ triệu thiết bị (ứng với $$3$$ byte cuối).
- **Lớp B** sử dụng $$2$$ byte (tức $$16$$ bit) đầu tiên cho địa chỉ mạng, và $$2$$ bit đầu tiên luôn là $$10$$ (để thuận tiện cho việc phân biệt với A). Sử dụng $$14$$ bit còn lại ta có hơn $$16$$ nghìn địa chỉ mạng, với hơn $$65000$$ thiết bị cho mỗi địa chỉ mạng (ứng với $$2$$ byte cuối).
- **Lớp C** sử dụng $$3$$ byte (tức $$24$$ bit) đầu tiên cho địa chỉ mạng và $$3$$ bit đầu luôn là $$110$$. Sử dụng $$21$$ bit còn lại ta có hơn $$2$$ triệu địa chỉ mạng, với $$256$$ thiết bị cho mỗi địa chỉ mạng ứng với byte cuối cùng (trong thực tế con số này là $$254$$, ta sẽ giải thích ở phía sau).

Lớp D và lớp E cũng được định nghĩa nhưng không sử dụng đại trà.

Để cho dễ đọc, các địa chỉ IP theo cách này sẽ được thêm số bit cho địa chỉ mạng vào đằng sau dấu `"/"`, ví dụ `126.10.11.12/8` là một địa chỉ thuộc lớp A.

Giải pháp chia lớp cũng không trì hoãn việc thiếu hụt địa chỉ mạng được lâu. Do số lượng thiết bị của một địa chỉ mạng lớp C quá thấp, các tổ chức cỡ trung thường chọn sử dụng địa chỉ mạng lớp B dù không dùng hết số lượng thiết bị của lớp này. Đến đầu những năm 90, khi mạng Internet được thương mại hóa, số lượng địa chỉ mạng lớp B gần cạn trong khi lớp C lại thừa rất nhiều. Giải pháp triệt để hơn được đưa ra là không cố định số lượng bit của phần địa chỉ mạng nữa. Phương pháp này được đặt tên là CIDR (Classless Internet Domain Routing).

Trong CIDR, số bit sử dụng cho địa chỉ mạng sẽ được viết sau dấu `"/"`, tương tự như với trường hợp của địa chỉ IP dạng lớp, ví dụ `192.168.5.154/26`. Để tìm địa chỉ mạng, ta cần tạo một *subnet mask* dựa trên số bit này. Subnet mask cũng có $$32$$ bit. Những bit ứng với phần địa chỉ mạng có giá trị bằng $$1$$ còn tất cả những bit còn lại phía sau sẽ nhận giá trị bằng $$0$$. Địa chỉ mạng sẽ được tính bằng cách sử dụng toán tử logic AND cho từng cặp bit tương ứng của địa chỉ IP và subnet mask.

Toán tử logic AND là phép toán giữa hai bit nhị phân có công thức như sau:

$$0 \text{ AND } 0 = 0$$
$$0 \text{ AND } 1 = 0$$
$$1 \text{ AND } 0 = 0$$
$$1 \text{ AND } 1 = 1$$

Với địa chỉ IP `192.168.5.154/26` ở trên, ta sẽ tính như sau:

| | Dạng nhị phân | Dạng thập phân |
| :--- | :---: | :---: |
| Địa chỉ IP | `11000000.10101000.00000101.10011010` | `192.168.5.154` |
| Subnet mask | `11111111.11111111.11111111.11000000` | `255.255.255.192` |
| Địa chỉ mạng | `11000000.10101000.00000101.10000000` | `192.168.5.128` |

Thông thường khi quản trị mạng, người ta cũng có thể nhập subnet mask dưới dạng thập phân như ở trên. Những byte nào được sử dụng cả $$8$$ bit sẽ có giá trị thập phân là $$255$$. Với byte chỉ sử dụng một phần, cần chuyển đổi từ dạng nhị phân về dạng thập phân, ví dụ: $$1 \cdot 2^7 + 1 \cdot 2^6 = 192$$.

Một bài toán khá thú vị là tìm khoảng các địa chỉ IP có cùng một địa chỉ mạng. Như ta đã thấy, tất cả các bit phía sau của địa chỉ mạng sẽ bằng $$0$$. Lật tất cả các bit này ngược lại thành $$1$$, ta được một địa chỉ đặc biệt, gọi là địa chỉ *broadcast*. Địa chỉ này được dùng để gửi gói tin đến tất cả các thiết bị thuộc cùng địa chỉ mạng này. Địa chỉ IP của một thiết bị sử dụng địa chỉ mạng trên sẽ có giá trị (nhị phân hoặc thập phân) lớn hơn của địa chỉ mạng nhưng nhỏ hơn địa chỉ broadcast.

Ví dụ, với địa chỉ mạng `192.168.5.128/26` ở trên, ta tính địa chỉ broadcast như sau:

| | Dạng nhị phân | Dạng thập phân |
| :--- | :---: | :---: |
| Subnet mask | `11111111.11111111.11111111.11000000` | `255.255.255.192` |
| Địa chỉ mạng | `11000000.10101000.00000101.10000000` | `192.168.5.128` |
| Địa chỉ broadcast | `11000000.10101000.00000101.10111111` | `192.168.5.191` |

Các thiết bị sử dụng địa chỉ mạng này sẽ có thể được gắn địa chỉ IP trong khoảng từ `192.168.5.129` đến `192.168.5.190`. Một điều đáng chú ý là dạng thập phân của byte cuối của một địa chỉ IP có thể bằng $$0$$, ví dụ `192.168.5.0/22`. Đồng thời, byte cuối của địa chỉ broadcast cũng không nhất thiết phải là $$255$$, ví dụ `192.168.5.191/26`. Những ngộ nhận trên thường xảy ra do mọi người quen với trường hợp các byte được sử dụng trọn vẹn cho địa chỉ mạng như trong dạng phân lớp.

Với $$2$$ địa chỉ IP được cho, để tìm một địa chỉ mạng chung cho chúng, ta cần đi từ bên trái và chỉ dừng khi các bit của hai địa chỉ bắt đầu khác nhau. Khi biết vị trí này, ta có thể xây dựng một subnet mask tương ứng và tìm được địa chỉ mạng (cho tất cả các bit bên phải bằng $$0$$) và địa chỉ broadcast (cho tất cả các bit bên phải bằng $$1$$). Ví dụ như trường hợp dưới:

| | Dạng nhị phân | Dạng thập phân |
| :--- | :---: | :---: |
| Địa chỉ IP A | `11000000.10101000.11001001.11110101` | `192.168.201.245` |
| Địa chỉ IP B | `11000000.10101000.11010001.10011001` | `192.168.209.153` |
| Subnet mask | `11111111.11111111.11100000.00000000` | `255.255.224.0` |
| Địa chỉ mạng | `11000000.10101000.11000000.00000000` | `192.168.192.0` |
| Địa chỉ broadcast | `11000000.10101000.11011111.11111111` | `192.168.223.255` |

Ở đây $$19$$ bit đầu tiên của hai địa chỉ là giống nhau và ta tìm được địa chỉ mạng là `192.168.192.0/19`.

Đồng thời khi quản trị các thiết bị trong cùng một mạng, người ta cũng có thể thay đổi số bit có giá trị $$1$$ trong subnet mask để chia mạng này thành nhiều mạng con khác nhau. Chúng ta sẽ không đi sâu về mặt chi tiết của kỹ thuật này.

## 3. Hệ cơ số 16 và IPv6

Tổng số địa chỉ IP mà IPv4 hỗ trợ là $$4,3$$ tỷ. Số lượng này là phù hợp với giai đoạn Internet bắt đầu được thương mại hóa vào đầu những năm 1990. Tuy nhiên, nhu cầu sử dụng của thế kỷ 21 bắt đầu tăng vọt với sự phổ biến của các thiết bị cá nhân kết nối mạng như điện thoại thông minh, đồng hồ thông minh,... Việc giá thành chip điện tử rẻ đi và băng thông Internet tăng lên cũng tạo cơ hội cho nhiều dạng thiết bị khác nhau tham gia kết nối Internet từ các đồ điện gia dụng như tủ lạnh hay máy pha cà phê đến những cảm biến và máy móc trong sản xuất công nghiệp, giao thông vận tải và y tế. Để tăng số lượng địa chỉ, người ta bắt đầu chuyển sang sử dụng địa chỉ dạng IPv6.

Một địa chỉ IPv6 được viết sử dụng hệ cơ số $$16$$. Nó gồm $$32$$ chữ số thuộc hệ cơ số này. Các chữ số được chia làm $$8$$ nhóm, mỗi nhóm $$4$$ chữ số cách nhau bằng dấu `":"`. Ví dụ: `2001:0db8:0000:0000:0000:7a6e:0680:9668`. Để cho gọn, người ta qui ước có thể thay `0000:0000` bằng `::` (việc này chỉ được phép thực hiện tại nhiều nhất một vị trí trong địa chỉ) và các số $$0$$ đầu tiên của một nhóm có thể bỏ đi. Chẳng hạn địa chỉ vừa nêu có thể viết gọn thành `2001:db8::7a6e:680:9668`. Trong thực tế, mỗi chữ số hệ cơ số $$16$$ sẽ được lưu bằng $$4$$ bit trong hệ nhị phân nên khi lưu trong bộ nhớ máy tính, một địa chỉ IPv6 sẽ chiếm $$128$$ bit trong bộ nhớ. $$64$$ bit đầu của địa chỉ IPv6 được dùng để định tuyến mạng còn $$64$$ bit còn lại giúp nhận diện giao diện của thiết bị.

> Trong khi hệ thập phân sử dụng các chữ số từ $$0$$ đến $$9$$ thì hệ cơ số $$16$$ sử dụng các chữ số $$0, 1, 2, \dots, 9, a, b, c, d, e, f$$. Trong đó các chữ số từ $$a$$ đến $$f$$ nhận giá trị từ $$10$$ đến $$15$$ trong hệ thập phân. Để tính toán với hệ cơ số này, thay vì lũy thừa của $$10$$, ta sử dụng lũy thừa của $$16$$. Ví dụ `a1b5` trong hệ cơ số $$16$$ ứng với
>
> $$10 \cdot 16^3 + 1 \cdot 16^2 + 11 \cdot 16^1 + 5 \cdot 16^0 = 41397$$
>
> trong hệ thập phân.

Một địa chỉ khác cũng sử dụng hệ cơ số $$16$$ là địa chỉ MAC (Media Access Control). Địa chỉ này có $$12$$ chữ số (trong bài viết gốc ghi nhầm là $$12$$ bit, thực chất là $$12$$ chữ số hệ cơ số $$16$$ hay $$48$$ bit) và được gán một cách duy nhất lúc sản xuất cho mỗi phần cứng có kết nối mạng, ví dụ `00-00-5E-00-53-FF`. Một thiết bị điện tử mà ta sử dụng có thể có nhiều địa chỉ MAC. Ví dụ một laptop có thể có hai địa chỉ MAC, một qua kết nối mạng cổng Ethernet và một qua kết nối Wifi, bởi hai cách kết nối này sử dụng hai thiết bị phần cứng bên trong khác nhau. Địa chỉ MAC có thể được dùng để phân biệt các thiết bị trong cùng một mạng địa phương. Trong một số phiên bản của IPv6, địa chỉ MAC cũng được sử dụng để thiết lập $$64$$ bit phía sau của địa chỉ IP.

IPv6 bắt đầu được phát triển từ năm 1998 và đến năm 2017 mới được chuẩn hóa. IPv6 giúp giải quyết vấn đề thiếu hụt địa chỉ IP trên mạng Internet đồng thời có một số lợi ích khác, tuy nhiên do IPv6 không tương thích với IPv4 nên thông thường cả hai loại địa chỉ IP này sẽ được dùng song song. Các phức tạp về kỹ thuật khi chuyển đổi cũng như chi phí thiết bị cao hơn làm quá trình phổ cập IPv6 diễn ra chậm chạp. Thống kê cuối năm 2023 cho thấy mới có khoảng hơn $$1/3$$ lưu lượng Internet trên thế giới sử dụng IPv6 và sẽ còn phải mất rất nhiều năm cho đến khi IPv4 hoàn toàn bị thay thế trên mạng Internet.

### Tại sao không có IPv5?

Một phiên bản IP thử nghiệm từng được một số công ty như Apple, neXT và Sun phát triển sử dụng mã phiên bản là $$5$$ một cách không chính thức. Giao thức này chủ yếu giải quyết vấn đề liên quan đến truyền tải âm thanh và hình ảnh. Để tránh gây nhầm lẫn, phiên bản chính thức sau IPv4 được đặt tên là IPv6.

## 4. Lời kết

Phương diện toán học của địa chỉ IP là một chủ đề khá thú vị có thể được sử dụng khi dạy và học về các hệ cơ số. Tác giả hy vọng rằng bài viết có thể giúp làm phong phú hơn cho việc giảng dạy về chủ đề này. Pi cũng sẽ tiếp tục giới thiệu đến bạn đọc nhiều ứng dụng thú vị khác của toán học liên quan đến công nghệ thông tin trong các số tiếp theo.

### Tài liệu tham khảo

[1] Blank, Andrew G. *TCP/IP Foundations*. Sybex, 2004.

[2] Fall, Kevin R, and W. Richard Stevens. *TCP/IP Illustrated, Volume 1*. Addison-Wesley, 8 Nov. 2011.

[3] Hafner, Katie, and Matthew Lyon. *Where Wizards Stay up Late: the Origins of the Internet*. New York: Simon & Schuster Paperbacks, 2006.
