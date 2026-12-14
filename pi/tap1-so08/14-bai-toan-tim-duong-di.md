---
layout: pi_article
issue_slug: "tap1-so08"
volume: 1
issue: 8
year: 2017
slug: "bai-toan-tim-duong-di"
section: "Toán của Bi"
title: "Bài toán tìm đường đi"
author: "Vũ Văn Luân"
pages: "59-62"
lang: vi
permalink: /pi/tap1-so08/bai-toan-tim-duong-di/
---

Trong ngôi làng Xa Thật Xa, ông của Bi nhờ Bi ra chợ mua rau và hỏi: *"Cháu có chọn đường ngắn nhất để đi không?"*. Để giúp Bi học cách tìm đường đi ngắn nhất và đếm số đường đi, ông đố Bi lần lượt các bài toán sau.

**Bài 1.** Có bao nhiêu cách sắp xếp hai củ cải đỏ và hai củ cải trắng trên cùng một hàng?

Bi liệt kê và đếm chính xác được **6 cách** sắp xếp hai củ cải đỏ và hai củ cải trắng trên cùng một hàng.

**Bài 2.** Chú mèo Oggy đang đứng ở góc dưới cùng bên trái trong một lưới ô vuông kích thước $$3 \times 3$$. Mỗi bước đi, mèo chỉ có thể đi tới ô liền kề bên phải, hoặc ô liền kề bên trên. Hỏi chú mèo Oggy có bao nhiêu cách đi tới ô trên cùng bên phải?

Bi vẽ 6 lưới ô vuông thể hiện tất cả các cách đi của mèo Oggy:

![6 cách đi của mèo Oggy trên lưới 3x3](/public/pi/tap1-so08/figures/oggy-3x3-paths.svg)

Như vậy mèo Oggy có **6 cách đi**. Theo gợi ý của ông, nếu ký hiệu mỗi bước đi lên trên là $$U$$ và mỗi bước đi sang phải là $$R$$, bài toán mèo Oggy tương đương với: *"Có bao nhiêu cách sắp xếp 2 kí hiệu $$U$$ và 2 kí hiệu $$R$$ trên cùng một hàng?"* — hoàn toàn giống Bài 1!

**Bài 3.** Anna — một bạn kiến nhỏ bé (chấm đen) — đang cần mang một viên đường về tổ (chấm đỏ) một cách nhanh nhất. Biết rằng tại mỗi bước di chuyển, bạn ấy có thể đi tới một ô có chung đỉnh và không được di chuyển vào các ô màu xanh. Hỏi Anna cần di chuyển tối thiểu bao nhiêu bước để về tổ?

Áp dụng phương pháp "lan sóng" theo từng bước (vòng sóng thứ $$k$$ gồm tất cả các ô có thể tới sau ít nhất $$k$$ bước), Bi lập được bảng sau:

![Bảng bước sóng tìm đường đi ngắn nhất của kiến Anna](/public/pi/tap1-so08/figures/anna-luoi-buoc-song.svg)

Số trong mỗi ô biểu thị thứ tự vòng sóng chứa ô ấy. Dựa vào đó, Bi thấy cần tối thiểu **6 bước** để Anna đi về tổ.

**Bài 4.** Cho một bàn cờ $$4 \times 4$$, đặt một quân tốt ở ô dưới cùng bên trái. Mỗi bước đi, quân tốt chỉ có thể đi một ô sang bên phải hoặc lên trên. Hỏi quân tốt có tất cả bao nhiêu cách để đi tới ô trên cùng bên phải?

**Trả lời:** Áp dụng cách thức di chuyển theo từng vòng sóng và nhận xét rằng số cách đi tới một ô bất kì bằng tổng số cách đi tới ô liền kề bên trái ($$a$$) và ô liền kề bên dưới ($$b$$) của nó ($$a + b$$), ta tính được bảng sau:

![Đếm số cách đi trên bàn cờ 4x4 theo từng vòng sóng](/public/pi/tap1-so08/figures/ban-co-4x4-buoc-song.svg)

Như vậy có **20 cách** di chuyển quân tốt từ ô dưới cùng bên trái tới ô trên cùng bên phải.

---

## Thử sức với mấy bài toán tìm đường

**Bài 1.** Để hoàn thiện một vi mạch điện tử, kĩ sư Bi phải hàn nối hai điểm $$S$$ và $$R$$ bằng những mảnh dây đồng thông qua những điểm kết nối màu vàng. Tuy nhiên, Bi phải tránh những điểm được nối sẵn; đồng thời bạn ấy chỉ được nối hai điểm cạnh nhau trên cùng hàng hoặc cùng một cột. Hỏi Bi có bao nhiêu cách nối hai điểm $$S$$ và $$R$$ sao cho số điểm kết nối là ít nhất? *(Kì thi thách thức tư duy thuật toán 2011)*

![Vi mạch nối hai điểm S và R](/public/pi/tap1-so08/figures/vi-mach-s-r.svg)

**Bài 2.** Cho một bàn cờ $$4 \times 4$$, đặt một quân xe ở ô dưới cùng bên trái. Tại mỗi bước đi, quân xe chỉ có thể di chuyển sang bên phải hoặc lên trên (mỗi bước đi một số ô tùy ý). Hỏi quân xe có tất cả bao nhiêu cách di chuyển tới ô trên cùng bên phải?

**Bài 3.** Trận chung kết Champions League giữa hai đội bóng Bibi và Pipi vừa kết thúc với tỉ số $$5 - 4$$ nghiêng về đội Bibi. Biết rằng trong suốt trận đấu, đội Bibi luôn dẫn trước, hỏi có thể có bao nhiêu phương án ghi bàn của hai đội?

**Bài 4.** Hằng ngày Bi phải đi qua một cầu thang cao 10 bậc để vào thư viện đọc sách. Biết rằng Bi có thể chọn đi 1 bậc, 2 bậc hoặc 3 bậc mỗi bước; đồng thời Bi không được phép đi lùi. Hỏi Bi có bao nhiêu cách leo chiếc cầu thang 10 bậc đó?

**Bài 5.** Hai người bạn Bi và Pi thường xuyên gửi thư trao đổi thông tin. Tuy nhiên dạo gần đây vì phát hiện có người hay đọc trộm thư của mình nên hai bạn quyết định sử dụng cách mã hóa các thông tin bằng các số 0 và 1 để truyền tải thông tin:

| Mã | Thông điệp |
| :--- | :--- |
| `0` | Đá bóng |
| `11` | Đi ăn |
| `101` | Đi học |
| `010` | Xem phim |
| `10` | Đọc Tạp chí Pi |

*Ví dụ:* Để gửi thông điệp *Đi học, xem phim*, Bi sẽ gửi cho Pi dãy số `101010`.

Hỏi Bi có bao nhiêu cách hiểu cho thông điệp `10101011` mà Pi gửi?
