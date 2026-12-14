---
layout: pi_article
issue_slug: "tap1-so09"
volume: 1
issue: 9
year: 2017
slug: ly-thuyet-nut-va-da-thuc-jones
section: "Toán học từ cổ điển đến hiện đại"
title: "Lý thuyết nút và đa thức Jones"
author: "Lê Tự Quốc Thắng"
pages: "7–9"
lang: vi
permalink: /pi/tap1-so09/ly-thuyet-nut-va-da-thuc-jones/
---

## 1. Mở đầu

Từ nhỏ có lẽ chúng ta ai cũng biết thắt vài nút đơn giản từ một đoạn dây, xem thí dụ ở Hình 1. Trực quan cho ta thấy rằng các nút ở Hình 1 là "khác nhau". Nhưng thế nào là các nút khác nhau? Làm sao phân loại được các nút?

![Hình 1: Một đoạn dây và vài nút thắt](/public/pi/tap1-so09/figures/nut-hinh1-day-va-nut.svg)

*Hình 1. Một đoạn dây và vài nút thắt.*

Như D. Hilbert[^1] đã nói, việc phát biểu bài toán một cách chính xác về mặt toán học là một bước rất lớn trong việc giải quyết bài toán này. Việc phát biểu bài toán phân loại nút một cách chính xác được hoàn thành chỉ sau khi lý thuyết tôpô được phát triển.

![Hình 2: Nối hai đầu dây của các nút ở Hình 1](/public/pi/tap1-so09/figures/nut-hinh2-khep-kin.svg)

*Hình 2. Nối hai đầu dây của các nút ở Hình 1.*

Ta hãy nối hai đầu của sợi dây lại, để các nút trong Hình 1 trở thành các nút như trong Hình 2. Ta có thể định nghĩa một nút là một đường cong khép kín trong không gian 3 chiều, và hai nút là tương đương nếu ta có thể dịch chuyển một cách liên tục nút thứ nhất thành nút thứ hai sao cho trong quá trình dịch chuyển ta không làm nút trở nên tự cắt. Định nghĩa chính xác sẽ được đưa ra trong Mục 3. Thí dụ bạn đọc có thể dùng một sợi dây chứng minh bốn nút ở Hình 3 và nút thứ hai của Hình 1 là tương đương, và chúng được gọi là nút ba lá (trefoil). Thông thường thì ta sẽ đồng nhất một nút với bất kỳ nút nào tương đương với nó.

Nút đầu tiên ở Hình 2 được gọi là không-nút (unknot), vì ta không phải thật sự thắt nút để tạo nên nó. Dễ dàng thấy rằng nút thứ hai ở Hình 4 cũng là không-nút. Nút thứ ba ở Hình 4 cũng là một không-nút, mặc dù thoạt nhìn thì hình như nó không giống lắm. Bạn hãy thử "gỡ" nút này (dùng một sợi dây) để chứng minh rằng nó cũng là một không-nút.

Một hình vẽ của một nút trên mặt phẳng được gọi là một *lược đồ* (diagram) của nút đó. Thí dụ trong Hình 3 ta có bốn lược đồ của nút ba lá và ở Hình 4 ta có ba lược đồ của không-nút. Ta sẽ định nghĩa chính xác lược đồ nút ở Mục 3. Lược đồ thứ nhất của Hình 4 có 0 giao điểm, lược đồ thứ hai có 2 giao điểm, và lược đồ thứ ba (có tên là lược đồ Ochiai) có 13 giao điểm.

Trực giác cho ta thấy rằng nút ba lá (ở Hình 3) không phải là một không-nút. Các nhà toán học thế kỷ 19 đã tìm mọi cách nhưng không chứng minh được điều này. Mãi đến đầu thế kỷ 20, M. Dehn và H. Tietze mới chứng minh được nút ba lá không phải là không-nút bằng các công cụ của tôpô đại số, một ngành toàn mới được xây dựng trước đó không lâu bởi nhà toán học vĩ đại H. Poincaré. Nhưng phương pháp đầu tiên của Dehn và Tietze không cho phép phân biệt hai nút của Hình 5. Trong hình này nút thứ hai là ảnh của nút thứ nhất (là nút ba lá) dưới phép đối xứng qua mặt phẳng của trang giấy. Ta gọi nút thứ hai là *đối xứng gương* của nút thứ nhất.

![Hình 5: Nút ba lá và đối xứng gương của nó](/public/pi/tap1-so09/figures/nut-hinh5-ba-la-guong.svg)

*Hình 5. Nút ba lá và đối xứng gương của nó.*

Để phân biệt các nút người ta sử dụng *bất biến nút*: Với mỗi nút $$K$$ ta gắn một đại lượng đại số $$I(K)$$, thí dụ một số, một đa thức, hoặc phức tạp hơn là một nhóm, sao cho nếu ta dịch chuyển $$K$$ một tí để thành $$K'$$ thì ta vẫn có $$I(K) = I(K')$$. Khi đó thì $$I(K_1) = I(K_2)$$ nếu $$K_1$$ và $$K_2$$ tương đương. Như vậy nếu $$I(K_1) \neq I(K_2)$$ thì $$K_1$$ và $$K_2$$ là hai nút khác nhau.

Có nhiều bất biến nút, nhưng ta muốn tìm những bất biến dễ tính, và đủ mạnh để phân biệt được các nút. Một trong những bất biến nổi tiếng nhất là đa thức Alexander $$\Delta_K(t)$$. Bất biến này khá dễ tính (xem Mục 3). Với không-nút ta có $$\Delta_K(t) = 1$$, và với nút ba lá ta có $$\Delta_K(t) = 1 - t + t^2$$. Vì vậy nếu ta đã phát triển được lý thuyết đa thức Alexander, thì ta có thể dễ dàng chứng minh nút ba lá không phải là không-nút. Ý tưởng gắn một nút với một bất biến đại số là ý tưởng chính của ngành tôpô đại số. Trong Mục 3 ta sẽ chứng minh rằng các nút ở Hình 2 là khác nhau, cũng như các nút ở Hình 5 là khác nhau, bằng cách sử dụng bất biến Jones.

Cũng như bất cứ ngành toán học nào, vấn đề chính của lý thuyết nút là phân loại các đối tượng nghiên cứu của nó, tức là phân loại các nút. Trường hợp đặc biệt, rất thú vị và chiếm vị trí quan trọng, là bài toán nhận dạng không-nút, tức là xác định xem một nút cho trước có phải là không-nút không. Với một lược đồ có nhiều giao điểm, bài toán không dễ tí nào. Nếu không tin, bạn hãy thử "tháo gỡ" lược đồ Gordian của W. Haken (xem Hình 6), nó là một không-nút.

Người đầu tiên đưa ra thuật toán nhận dạng không-nút là nhà toán học gốc Đức W. Haken (năm 1970), và cùng với Henion ông đã tìm ra thuật toán phân loại nút. Haken cũng là người (cùng với Appel) năm 1976 đã giải bài toán 4 màu bằng cách sử dụng computer. Nhưng thuật toán nhận dạng không-nút của Haken phức tạp đến nỗi nó hầu như không được sử dụng. Với lược đồ có hơn 30 giao điểm thì thuật toán Haken lâu đến nỗi gần như vô dụng.

Trên thực tế, nếu ta nghi rằng một nút là không-nút, thì ta cố gắng "gỡ" nút ấy cho thành không-nút bằng cách sử dụng một sợi dây. Còn nếu ta nghi rằng nó không phải là không-nút thì ta dùng các bất biến để chứng minh điều này. Phương pháp này thường sẽ nhanh hơn việc dùng thuật toán của Haken. Nhưng nó không phải lúc nào cũng đưa ra được câu trả lời nhất định, và chỉ có thuật toán phân biệt nút mới luôn cho ra kết quả xác định.

Với các công cụ toán học hiện đại và computer, hiện nay người ta đã liệt kê và chứng minh rằng có đúng 1.701.936 nút có ít hơn 17 giao điểm.[^2]

Cho đến nay người ta chứng minh được độ phức tạp của bài toán nhận dạng không-nút thuộc một lớp gọi là lớp *NP* [2], và đang có nhiều nỗ lực chứng minh bài toán này thuộc (hoặc không thuộc) lớp nhỏ hơn là lớp *P*. Vấn đề này cũng liên quan đến bài toán $$P = NP$$, một trong 7 bài toán thiên niên kỷ được M. Atiyah đưa ra vào năm 2000.

Một điểm cần chú ý là về mặt nội tại (intrinsic) các nút đều như nhau. Điều này có nghĩa như sau. Ta hãy thay mỗi nút (là một đường cong trong không gian 3 chiều) bởi một ống nhỏ chạy dọc theo đường cong của nút. Một người sống trong cái ống này sẽ không có cách nào phân biệt được sự khác nhau giữa các nút. Chỉ có đứng bên ngoài nút quan sát không gian 3 chiều thì ta mới có thể phân biệt được các nút! Về mặt toán học điều này nghĩa là bất kỳ 2 nút nào cũng như nhau như là các đa tạp một chiều, chỉ có phép nhúng của chúng vào không gian 3 chiều là khác nhau.

Lý thuyết nút ngày nay là một nhánh của tôpô, và phát triển mạnh, đặc biệt trong 30 năm gần đây, vì những phát hiện mang tính cách mạng mà ta sẽ đề cập đến sau, cũng như những ứng dụng bất ngờ vào sinh học và lý thuyết máy tính lượng tử.

*(Còn tiếp)*

[^1]: Nhà toán học vĩ đại người Đức đã đặt rất nhiều bài toán nổi tiếng cho giới toán học, trong đó có 23 bài toán thế kỷ, năm 1900.
[^2]: Không tính đối xứng gương, và chỉ tính các nút đơn.
