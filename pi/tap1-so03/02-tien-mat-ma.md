---
layout: pi_article
issue_slug: "tap1-so03"
volume: 1
issue: 3
year: 2017
slug: "02-tien-mat-ma"
section: "Toán học và Đời sống"
title: "Ứng dụng toán học trong mật mã và những giải pháp bất ngờ (Tiếp theo kỳ trước) — Tiền mật mã"
author: "Phạm Huy Điển"
pages: "6–10"
lang: vi
permalink: /pi/tap1-so03/02-tien-mat-ma/
---

## Phần III. Tiền mật mã — Một sản phẩm của quá trình Toán học hóa mật mã

Tầm quan trọng đặc biệt của chữ ký số, và cũng thể hiện tính hơn hẳn của nó so với chữ ký thông thường, là ở chỗ đảm bảo được sự tin tưởng giữa các bên đối tác, ngay cả khi họ hoàn toàn không có lòng tin vào nhau. Ta đã được thấy điều này trong việc giám sát hiệp ước hạn chế việc thử vũ khí hạt nhân giữa Liên Xô và Mỹ trước đây, và ta sẽ còn thấy điều này được thể hiện rõ nét hơn và phổ biến hơn với sự ra đời của một loại tiền đặc biệt, đó là tiền mật mã.

### Sự ra đời của tiền mật mã

Năm 2008, vụ khủng hoảng nhà đất ở Mỹ dẫn đến suy thoái kinh tế toàn cầu, châu Âu cũng rơi vào khủng hoảng vì nợ nần, cục Dự trữ Liên bang Hoa Kỳ (FED) bơm tiền vào cứu trợ nền kinh tế Mỹ. Trong bối cảnh này, lòng tin vào những đồng tiền của chính phủ suy giảm và bắt đầu nảy sinh nghi vấn về những đồng tiền này. Đây chính là thời cơ để cho một loại tiền mới xuất hiện, với tham vọng đáp ứng sự mong đợi của dân chúng bằng những thuộc tính đặc biệt:

1. Là một loại “tiền trung lập”, không phụ thuộc và không chịu sự can thiệp của bất cứ chính phủ nào, hay một ngân hàng nào trên thế giới;
2. Tiền được giao dịch qua mạng máy tính một cách trực tiếp, ẩn danh và không cần thông qua các ngân hàng (tức là một kiểu tiền mặt dùng trên môi trường mạng, hay có thể gọi là “tiền mặt điện tử”).

Thực ra, nhu cầu về đồng tiền với thuộc tính thứ 2 đã xuất hiện từ khá lâu rồi, do người ta mong muốn có được những giao dịch riêng tư, vượt ra khỏi vòng kiểm soát của các ngân hàng và chính phủ (nhiều người xem đây là một yếu tố cơ bản của quyền con người). Nhu cầu này được xem là chính đáng, một khi Chính phủ có những quyết sách đi ngược lại với xu thế tiến bộ (chẳng hạn như là chính phủ Mỹ đã từng cấm đoán người dân Mỹ ủng hộ Việt Nam trong thời gian xảy ra chiến tranh giữa hai nước). Để có được đồng tiền như thế thì phải có được giải pháp chống gian lận kiểu “chi tiêu 2 lần với 1 đồng tiền” (vì tiền điện tử dễ dàng được “nhân bản”). Đây là vấn đề nan giải mà tất cả các kiểu “tiền kỹ thuật số” ra đời trước năm 2008 đã không thể giải quyết được.

### Đồng Bitcoin

Loại tiền mới ra đời không chỉ giải quyết được vấn đề này, mà còn giải quyết hàng loạt vấn đề nan giải khác, nhờ bản chất của nó được xây dựng trên nền tảng của kỹ thuật mật mã, và do vậy được người ta gọi là *tiền mật mã* (crypto currency). Đại diện đầu tiên của loại tiền này là đồng Bitcoin. Vì những công cụ quan trọng nhất trong việc tạo ra, lưu trữ và lưu thông (giao dịch) đồng tiền này đều được lấy từ kỹ thuật mật mã, cho nên khẩu hiệu của đồng tiền này là “CHÚNG TA TIN VÀO MẬT MÃ” (*in cryptography we trust*), mà không phải là “CHÚNG TA TIN VÀO CHÚA TRỜI” như thấy trên đồng đô la Mỹ.

### Đặc tính nổi bật và các thành phần chính của hệ thống Bitcoin

Đặc tính nổi bật nhất của hệ thống Bitcoin là ở chỗ nó vận hành độc lập, không cần sự tham gia hoặc uỷ quyền của bất kỳ ngân hàng hay cơ quan chính phủ nào.

Các thành phần chính của hệ thống này bao gồm:

- **Ví người dùng** (*users' wallet*) là nơi lưu trữ bitcoin, mỗi ví có một cặp chìa khóa *⟨bí mật, công khai⟩* riêng. Để nâng cao tính ẩn danh thì mỗi người nên có nhiều ví.
- **Chữ ký số** (*digital signatures*) là phương tiện để thực hiện các giao dịch với bitcoin.
- **Các giao dịch** (*transactions*): mỗi giao dịch là một chuỗi bit có chứa các thông tin: khóa công khai của ví người chi trả và ví người thụ hưởng, số tiền, và một chữ ký số.
- **Xích khối** (*blockchains*) là khái niệm sáng tạo nổi bật của Bitcoin, dùng để thiết lập một trình tự thời gian của các giao dịch và qua đó tránh được việc “chi tiêu 2 lần” (với cùng một đồng tiền). Đây là một cuốn “sổ cái” công cộng liệt kê tất cả các giao dịch, mỗi giao dịch đều được xác nhận hợp lệ bởi một mạng lưới máy tính phân bố phi tập trung. Một khi thông tin về giao dịch đã được ghi vào sổ thì sẽ không bao giờ có thể bị thay đổi hay xóa đi (vì ngoài những giao dịch hiện tại, còn có thông tin liên kết tới khối trước nó, cùng với đáp án của một bài toán rất khó. Đáp án này là khác nhau cho mỗi khối thông tin).

### Cơ chế vận hành của Bitcoin

**Bitcoin có nền tảng mã nguồn mở và cơ chế mạng ngang hàng**

Bitcoin hoạt động dựa vào những thuật toán mật mã cao cấp. Nền tảng kiến trúc của bitcoin có mã nguồn mở (*open source*), cho phép những ai biết về lập trình đều có thể kiểm tra qua mã nguồn này.

Một mặt, bitcoin là một đơn vị tiền tệ; mặt khác, Bitcoin còn là một mạng lưới *chuyển giao tiền tệ* phi tập trung, ngang hàng, cho phép người ta có thể gửi bitcoin trực tiếp cho một người khác mà không cần qua một trung gian nào, với một lệ phí cực kì thấp, gần như bằng $$0$$.

Ở đây Bitcoin giải quyết được vấn đề mà từ trước đến nay người ta tưởng như không thể giải được – đó là vấn đề về lòng tin, tức là tạo ra cơ chế để cho người ta tin tưởng lẫn nhau (hay đúng hơn là “không thể lừa nhau”) – bằng việc sử dụng công cụ chữ ký số kết hợp với sáng kiến về xích khối, cùng với các giao thức giao dịch thông minh mang đậm nét mật mã học.

**Ai điều hành Bitcoin?**

Không một ai hay công ty nào điều hành Bitcoin. Nó được vận hành bởi tất cả những người đã đăng ký vào hệ thống dùng Bitcoin, tức là sử dụng phần mềm *Bitcoin Clients*, hay còn có một tên gọi thông thường là *Wallet* (ví tiền điện tử).

**Bitcoin được “đào” như thế nào?**

Một công cụ then chốt dùng cho **xích khối** là một *hàm băm mật mã* $$H$$. Cứ mỗi 10 phút thì các giao dịch hiện thời được “đóng gói” và được xác nhận (*validated*) bởi một thành viên nào đó có được lời giải cho bài toán tìm số nguyên $$x$$ thỏa mãn phương trình điều kiện sau cho hàm băm mật mã $$H$$:

$$H(h, x) = (0, \cdots, 0, *, *, *, \cdots),$$

trong đó $$h$$ là mã băm từ tập các giao dịch trước đó, còn số lượng các số $$0$$ được ấn định trước theo từng thời kỳ (để sao cho một máy tính đủ mạnh vào thời đó có thể tìm được $$x$$ như thế trong vòng 10 phút). Chính do tính *một chiều* của hàm băm mật mã mà bài toán trên là vô cùng khó. Thành viên tìm ra $$x$$ như thế sẽ nhận được phần thưởng bằng các bitcoin (số lượng cũng được ấn định theo từng thời kỳ). Những người tìm $$x$$ thường được gọi là “thợ mỏ” (như những thợ đào vàng ngày xưa). Việc đào bitcoin là một quá trình thi đua giữa các “thợ đào mỏ”. Vì công nghệ và kĩ thuật càng ngày càng tiến bộ nên các máy tính của các thợ đào cũng càng ngày càng mạnh để đương đầu với độ khó ngày càng gia tăng.

Hiện tại, những “thợ mỏ” chuyên nghiệp nhất đều sử dụng những máy tính song song chuyên dụng, thiết lập trên nền tảng các mạch tích hợp ứng dụng đặc thù ASIC (*application-specific integrated circuits*). Một số người không dùng ASIC, thường có rất ít khả năng tìm ra được $$x$$.

Đến nay năng lực tính toán của mạng lưới Bitcoin đã mạnh hơn gấp 256 lần Top 500 Siêu Máy Tính trên thế giới cộng lại! Như vậy, Bitcoin không phải “từ giấy mà ra” (như tiền của các chính phủ trên thế giới), mà cần phải tốn năng lượng và thời gian để vận hành những cỗ máy tính đào bitcoin, giống như cần phải hao tốn tài nguyên để đào vàng lên từ lòng đất.

### Với đồng bitcoin mọi việc thật đơn giản

Người dùng Bitcoin không cần phải đăng ký tài khoản, không cần nhà bank, không cần thẻ tín dụng, không cần email, không cần biết tên tuổi, địa chỉ, giới tính, quốc tịch,... để nhận hay gửi bitcoin. Số bitcoin người ta có được chỉ đơn giản nằm trong một hay nhiều cái ví điện tử (địa chỉ mạng) của người đó. Bitcoin trong ví thuộc về người nào đang giữ cái chìa khóa bí mật (nằm trong file `wallet.dat`), vì chỉ khi có được cái chìa khóa này thì mới có thể “ký” thực hiện giao dịch với bitcoin trong ví.

Người ta có thể biết được số bitcoin đang có trong một cái ví nào đó, nhưng không thể biết được đích danh ai đang sở hữu cái ví đó.

**Hiện tại đồng bitcoin có thể được dùng làm gì?**

Hiện tại bitcoin có thể được dùng để:

- *Mua hàng hóa*, như xe hơi, phần mềm, vé máy bay,... Hiện tại đã có hơn **122.000** nhà cung cấp tuyên bố chấp nhận bitcoin làm phương tiện thanh toán (trong đó có những tên tuổi nổi danh như: Microsoft, Dell, WordPress, Newegg, Lamborghini,...);
- *Chuyển tiền* với độ an toàn cao, chi phí thấp, mà không vướng phải rào cản từ phía các ngân hàng;
- *Đối phó với các chính sách “nhiễu nhương”* của các Chính phủ khi họ gặp khó khăn về tài chính. Chẳng hạn, tháng 3/2013, thế giới tài chính chấn động với sự kiện Nhà nước Cyprus quyết định thu giữ 10% số tiền của những người đã gửi tiền vào nhà bank, khiến dân chúng đổ xô đi mua Bitcoin làm giá tăng vọt. Khi một chính phủ nào đó gây ra lạm phát thì người dân nước đó sẽ mua Bitcoin, để giao dịch, thay cho đồng tiền đang mất giá, như tình trạng đã từng xảy ra ở Hi Lạp.
- Vì bitcoin trong ví không lưu xuất xứ của nó, nên khi bạn gửi bitcoin cho người khác thì họ có thể biết được số bitcoin đó là từ bạn gửi, nhưng không thể biết được ai là người đã sở hữu số bitcoin đó trước bạn.

### Giá trị đích thực của Bitcoin

Nhiều người lầm tưởng rằng giá trị của Bitcoin được tính bằng số tiền bạn có thể đổi ra được từ nó, hay nói cách khác, là giá một bitcoin quy ra tiền giấy (USD, Yen, Pounds, Euro, VN Đồng...). Thật sự thì đó không phải là giá trị đích thực của Bitcoin, mà chỉ là một mức giá, một hệ quả có được từ quy luật cung cầu. Giá trị thật sự của Bitcoin nằm ở chính mạng lưới đang vận hành, nơi mà khi người ta tham gia vào thì phải có những đồng xu bitcoin (cũng có thể xem như “cổ phiếu” của hệ thống này). Giá trị của nó nằm trong sự hữu dụng, tiện lợi, an toàn, bảo mật trong việc thanh toán, mua bán (mà không một nhà nước, ngân hàng, hay một công ty nào can thiệp vào được).

Một số mốc thời gian đáng ghi nhận:

- **THÁNG 8, 2008** – Tên miền `BITCOIN.ORG` được đăng ký.
- **THÁNG 10, 2008** – Bản thiết kế Bitcoin được công bố bởi **Satoshi Nakamoto**.
- **THÁNG 10, 2009** – Tỉ giá đầu tiên được công bố bởi New Liberty Standard: 1 USD đổi được 1309.03 Bitcoin.
- **THÁNG 11, 2010** – Giá trị của nền kinh tế Bitcoin vượt mức 1 triệu USD.
- **THÁNG 6, 2011** – Giá trị của nền kinh tế Bitcoin vượt mức 206 TRIỆU USD.
- **2012** – Tạp chí Bitcoin đầu tiên được công bố, lớp học về Bitcoin đầu tiên được dạy tại một trường công, xe hơi đầu tiên được mua bằng bitcoin, bệnh viện đầu tiên nhận bitcoin, website lớn đầu tiên nhận bitcoin.
- **2013** – Ngày 9/4: Một bitcoin đổi được 200 USD; Tháng 10: Máy Bitcoin ATM đầu tiên ra đời tại Vancouver, Canada.
- **2016** – Lượng bitcoin đang lưu thông trên thị trường có giá trị khoảng 6,5 tỷ USD. Tỷ giá đổi tiền công bố trên mạng (*XE Currency Converter*) là 1 bitcoin bằng 607.65 USD (tại thời điểm 14h21' ngày 6/10/2016, giờ HN).
- **2017** – Vào lúc 10h sáng ngày 13/2/2017 (thời điểm mà bản thảo này đang được hoàn thành), tỷ giá giữa bitcoin và đồng đô la Mỹ là 1 bitcoin bằng 1002.98 USD.

### Những ai có thể bị lừa vì Bitcoin?

Sự phát triển ấn tượng của nền kinh tế Bitcoin đã kéo theo sự ra đời của hàng loạt đồng tiền “ăn theo”, với những chiêu thức quảng cáo khác nhau, và không ít trong số đó đã trở thành công cụ lừa đảo. Khuôn khổ bài viết này không cho phép đề cập đến những đồng tiền đó, nhưng có một điều cần lưu ý là mỗi đồng tiền này thường có một vài đặc điểm riêng khác biệt (mà người ta thường nói là “cải tiến”) so với Bitcoin. Như đã biết, Bitcoin tạo ra cơ chế khiến cho người ta không thể lừa được nhau, nếu như tuân thủ đúng các quy trình giao dịch theo quy định. Do vậy, nếu như ai đó nói rằng mình bị lừa vì Bitcoin thì hoặc là người ấy có sự nhầm lẫn với một đồng tiền khác, hoặc là chưa biết rõ về đồng Bitcoin mà chỉ nghe phong phanh về nó qua sự dẫn dắt của những kẻ lừa đảo, có mưu đồ dẫn dụ người ta tham gia vào mạng lưới đầu tư tiền ảo mang màu sắc “đa cấp”.

### Những cản trở và triển vọng

Rõ ràng mục tiêu của Bitcoin là thoát ra khỏi sự kiểm soát của các chính phủ và ngân hàng, cho nên đương nhiên nó không thể nhận được sự ủng hộ của các cơ quan này. Trong thời gian đầu, Bitcoin bị hầu như tất cả các chính phủ và ngân hàng tẩy chay và khuyến cáo người dân nên tránh.

Tuy nhiên, với thời gian, các đặc tính ưu việt của Bitcoin ngày càng trở nên rõ ràng, khiến người ta không thể phủ nhận được. Trong giới quản lý và các tổ chức tài chính, sự hoài nghi đang dần nhường chỗ cho sự cảm tình, ủng hộ. Đến hôm nay, người ta đã không thể bỏ qua tiềm năng phi thường của xích khối, cùng với các công cụ mật mã khác cho phép những người không tin tưởng nhau có thể làm việc với nhau, mà không cần phải thông qua một cơ quan trung gian nào. Đơn giản là chúng đã làm nên một bộ máy để tạo ra sự tin tưởng.

Ngày càng có nhiều quốc gia thừa nhận Bitcoin (trong đó có cả cộng đồng Châu Âu). Thậm chí có những nước (như Thụy Điển, Singapore,...) đang có kế hoạch phát triển hệ thống tiền tệ kiểu Bitcoin cho đất nước mình. Các ngân hàng lớn trên thế giới cũng đã nhận ra tính ưu việt của công nghệ “xích khối” mà Bitcoin đã sáng tạo ra và mong muốn áp dụng nó. Tóm lại, công nghệ của Bitcoin đã được khẳng định và đang có xu thế được áp dụng ngày càng rộng rãi trên thế giới.

### Cha đẻ của Bitcoin là ai?

Tháng 12/2015 nhà mật mã người Úc là Craig Wright đã tiết lộ thông tin rằng mình là *Satoshi Nakamoto*, người sinh ra Bitcoin. Năm tháng sau ông đã khẳng định lại, và hiện đang đưa ra các bằng chứng cho điều này.

Sau khi tiếp cận với ông Wright, trang thông tin *The Economist* cho rằng nhiều khả năng ông ấy chính là Nakamoto, nhưng vẫn còn không ít nghi vấn xung quanh nguồn gốc Bitcoin. Vấn đề đang còn phụ thuộc vào những gì ông làm sau khi công khai các thông tin nêu trên. Ông cho biết đã tự gọi mình là Nakamoto theo tên của một triết gia Nhật Bản hồi thế kỷ 17, Tominaga Nakamoto.
