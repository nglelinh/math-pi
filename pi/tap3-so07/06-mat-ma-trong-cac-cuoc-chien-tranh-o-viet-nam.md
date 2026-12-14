---
layout: pi_article
issue_slug: "tap3-so07"
volume: 3
issue: 7
year: 2019
slug: "mat-ma-trong-cac-cuoc-chien-tranh-o-viet-nam"
section: "Lịch sử Toán học"
title: "Mật mã trong các cuộc chiến tranh chống Pháp và Mỹ ở Việt Nam (Phần 1)"
author: "Phan Dương Hiệu, Neal Koblitz (người dịch: Đinh Thị Diệu Linh)"
pages: "39–48"
lang: vi
permalink: /pi/tap3-so07/mat-ma-trong-cac-cuoc-chien-tranh-o-viet-nam/
---

> *"Bạn bè của chúng ta... ngưỡng mộ về sự quyết đoán và hy sinh của một đất nước, dân tộc nhỏ nhưng dám đứng lên chiến đấu với một đế quốc thuộc địa... Trận chiến của chúng ta tựa như câu chuyện David chống lại Goliath trong Kinh thánh."* — **Nguyễn Thị Bình** (nguyên Phó Chủ tịch nước, 2013)

Từ khi Việt Nam tuyên bố Độc lập vào ngày 2/9/1945, đến khi thoát khỏi chế độ thuộc địa và trở thành một quốc gia độc lập thống nhất vào ngày 30/4/1975, đất nước đã trải qua hai cuộc chiến tranh chống Pháp và Mỹ trường kỳ và khốc liệt. Mặc dù đối phương được trang bị những công nghệ tối tân vượt trội, nhưng những chuyên gia về tình báo thông tin liên lạc của Mặt trận Việt Minh, Mặt trận Dân tộc Giải phóng miền Nam Việt Nam (MTDTGP) và Chính phủ Việt Nam Dân chủ Cộng hòa (VNDCCH) đã có những thành công đáng kể không chỉ trong việc bảo vệ thông tin liên lạc của Việt Nam, mà còn thu và đọc được những tin bí mật mang tính chiến thuật và chiến lược của đối phương.

Nhìn chung, mật mã học và thiết kế giao thức đã đạt mức độ an toàn cao cho những nhiệm vụ quan trọng hàng đầu ở mức trung ương. Tuy nhiên việc áp dụng cho thông tin liên lạc chiến thuật trên chiến trường lại không hề dễ dàng và thực tế là đã xảy ra nhiều sai lầm từ tất cả các bên.

---

## 1. Mở đầu

Liệu mật mã học trong thời kỳ chiến tranh chống Pháp và Mỹ ở Việt Nam có liên quan gì đến mối quan tâm của những người làm trong ngành bảo mật thông tin ở thế kỷ XXI hiện nay? Có bốn lý do chính để kể lại câu chuyện này:

1. **Con người là yếu tố quyết định:** Chiến thắng của một dân tộc lạc hậu về công nghệ đối với hai cường quốc công nghiệp tiên tiến là sự kiện nổi bật của thế kỷ XX. Trong cả hai cuộc chiến tranh, có một sự đối xứng bất ngờ giữa các bên cả về tình báo thông tin tín hiệu (SIGINT) lẫn bảo mật thông tin liên lạc (COMSEC). Bài học rút ra là *con người* vẫn là yếu tố mang tính quyết định, còn công nghệ kỹ thuật chỉ là yếu tố thứ yếu — điều này vẫn đúng trong thời đại an ninh mạng ngày nay (như Ross Anderson đã nhấn mạnh trong *Security Engineering*).
2. **Bài học về đức tính khiêm tổn:** Những nhà mật mã học sẽ thất bại nếu họ đánh giá quá cao sự thông minh của mình mà quên đi bài học lịch sử.
3. **Tiềm năng bảo vệ bên yếu thế:** Mật mã học có tiềm năng to lớn trong việc bảo vệ bên yếu thế — những con người bình thường — trước những tổ chức quyền lực lớn. Cuộc chiến tranh Việt Nam chống lại Pháp và Mỹ là một minh chứng tiêu biểu cho trận đánh David – Goliath thời hiện đại.
4. **Tính tự chủ trong mật mã học:** Mật mã học hiện đại chịu ảnh hưởng lớn từ Hoa Kỳ, nhưng lịch sử cho thấy các quốc gia đang phát triển cần có chuyên gia riêng và phát triển độc lập để tránh phụ thuộc vào công nghệ và sản phẩm của nước ngoài.

---

## 2. Chiến tranh chống Pháp (1945–1954) và thời kỳ 1954–1960

### 2.1. Những năm đầu

Ngay từ những ngày đầu tiên, lãnh đạo ở Hà Nội đã nhận thức rõ tầm quan trọng của tình báo thông tin liên lạc. Tổ chức mật mã đầu tiên thuộc Bộ Tổng tham mưu Quân đội Nhân dân Việt Nam được thành lập vào ngày **12/9/1945**, chỉ mười ngày sau Tuyên ngôn Độc lập.

Tại thời điểm đó, trình độ mật mã ở Việt Nam còn hạn chế. Hệ thống mật mã sử dụng cuối năm 1945 và đầu năm 1946 tương tự như **mật mã Caesar** (đặt theo tên Julius Caesar, 100–44 TCN): văn bản tiếng Việt được chuyển sang bảng chữ cái Latin (bỏ dấu và gộp một số chữ cái như `ă`, `â`, `ê`), đánh số các chữ cái và dịch đi theo một đại lượng cố định (ví dụ khóa Caesar là $$10$$). Dãy các số thập phân thu được chính là bản mã.

Đến ngày **10/4/1946**, một hệ thống mã hóa kép tốt hơn được ban hành:
1. Thay những chữ cái và dấu thanh tiếng Việt bằng tổ hợp các chữ cái Latin (ví dụ `"Lê Thái"` trở thành `LEETHAIS`).
2. Chuyển sang các số bằng một hoán vị ngẫu nhiên cố định của các số từ $$0$$ đến $$22$$ (trong đó có $$3$$ chữ cái Latin không được sử dụng).
3. Mã hóa các chữ số thập phân với một khóa **Vigenère** độ dài $$5$$ (cộng từng chữ số modulo $$10$$).

Tuy nhiên, hệ thống này vẫn rất yếu: tầng thứ hai dễ bị giải mã và có thể gây nhập nhằng khi dịch ngược (ví dụ dãy `211` có thể đọc là `2 11` hoặc `21 1`), đồng thời phân tích tần số còn dễ hơn cả mã Vigenère thông thường vì số `1` và `2` xuất hiện với tần suất vượt trội.

Một nguyên nhân của sự thô sơ ban đầu là Việt Minh không nhận được sự viện trợ đáng kể nào về mật mã từ phía Mỹ, mặc dù đầu năm 1945 Cơ quan Tình báo Chiến lược Hoa Kỳ (OSS, tiền thân của CIA) do Đại tá Archimedes Patti dẫn đầu đã hợp tác với Việt Minh để thu thập tin tức tình báo chống Phát xít Nhật. Về sau, Mỹ không những không hỗ trợ Việt Minh mà còn quay sang tiếp tế cho lực lượng Pháp tại Điện Biên Phủ năm 1954.

Sự yếu kém về mật mã trong giai đoạn đầu từng dẫn đến lộ thông tin ngoại giao cho phía Pháp tại Hội nghị Đà Lạt và Hội nghị Fontainebleau (tháng 7–8/1946), phần vì thiết bị thiếu thốn, phần vì điện báo viên thiếu kinh nghiệm đôi khi truyền thẳng thông tin chưa mã hóa.

Tuy vậy, Việt Nam nhanh chóng nghiên cứu để cải thiện kiến thức mật mã, đặc biệt qua cuốn *Éléments de cryptographie* của Đại úy Roger Baudouin (Paris, 1939). Năm **1948**, Việt Minh xuất bản sách hướng dẫn mật mã học mang tên *Mật mã đại cương* do Hoàng Thành biên soạn (hiện lưu giữ tại Bảo tàng Mật mã học ở Hà Nội).

Một ví dụ thú vị được trưng bày tại Bảo tàng Công an Hà Nội là trận đánh chìm thông báo hạm *Amyot d'Inville* của Pháp ngày 27/9/1950 ngoài khơi vùng Thanh Hóa – Nghệ An – Hà Tĩnh. Tài liệu gốc cho thấy họ sử dụng mã Vigenère khóa 5 ký tự với từ khóa `TINHA`, nhưng cụm từ đầu tiên trong bản mã truyền đi lại chính là từ khóa `TINHA` dùng để mã hóa (vi phạm nguyên tắc Kerckhoffs), dù cuộc tấn công vẫn thành công vang dội.

---

### 2.2. Vai trò của Liên Xô và Trung Quốc

Tháng 11/1950, Việt Nam cử các chuyên gia mật mã sang Trung Quốc tập huấn trong sáu tháng, giúp trình độ kỹ thuật được nâng lên rõ rệt. Một điểm khác biệt quan trọng là tiếng Việt dùng chữ cái Latin nên có thể mã hóa trực tiếp sau khi quy ước cách biểu diễn dấu thanh và phụ âm/nguyên âm đặc biệt qua mã Morse (ví dụ `ư` viết là `uw`, `ơ` viết là `ow`, và cụm `ươ` thường được rút gọn thành `wow` theo báo cáo giải mật của NSA).

Trong thập niên 1950, viện trợ bảo mật thông tin chủ yếu đến từ Trung Quốc; đến cuối thập niên 1950, Liên Xô bắt đầu thay thế. Trong giai đoạn 1959–1961, KGB thực hiện đề án *Vostok* (*Phương Đông*), cung cấp thiết bị và đào tạo giúp xây dựng mạng lưới liên lạc vô tuyến bảo mật rộng lớn trên toàn miền Bắc và mở rộng xuống miền Nam.

Do những căng thẳng trong quan hệ Xô – Trung thập niên 1960, dưới sự lãnh đạo của Chủ tịch Hồ Chí Minh, Việt Nam giữ lập trường trung lập và tự chủ phát triển các ý tưởng, tài liệu mật mã riêng, không phụ thuộc hoàn toàn vào bên nào. Điều này khiến công việc phá mã của Pháp và Mỹ trở nên khó khăn hơn nhiều. Đến cuối cuộc chiến chống Pháp và đầu cuộc chiến chống Mỹ, ngay cả các nhà phân tích của NSA cũng phải thừa nhận sự tiến bộ vượt bậc về trình độ mật mã của miền Bắc Việt Nam (năm 1961).

---

### 2.3. Mật mã của Pháp ở Việt Nam (1945–1954)

Dựa trên tài liệu lưu trữ của quân đội Pháp, hiệu quả sử dụng mật mã của Pháp và Việt Minh có nhiều điểm tương đồng. Dù Pháp sở hữu một số thiết bị hiện đại hơn (như máy mã `M-209` do Mỹ phát triển trong Thế chiến II), các hệ thống của họ về cơ bản vẫn là biến thể của mã Vigenère và thường xuyên gặp vấn đề đào tạo kém hoặc sai sót vận hành.

Có ba lý do khiến việc áp dụng mật mã của Pháp tại Đông Dương kém hiệu quả:
1. **Khoảng cách địa lý và nhân lực:** Đông Dương là thuộc địa ở xa chính quốc, những chuyên gia được cử sang thường không phải những người giỏi nhất.
2. **Đánh đổi tốc độ lấy bảo mật:** Một thử nghiệm ngày 7/12/1953 (3 tháng trước chiến dịch Điện Biên Phủ) so sánh 6 quy trình mã hóa mất từ $$17$$ đến $$44$$ phút cho một bản tin; quân đội Pháp chọn quy trình nhanh nhất ($$17$$ phút) chỉ dựa trên tốc độ mà bỏ qua mức độ an toàn.
3. **Lỗi con người và sự cẩu thả:** Báo cáo của tướng Babet ngày 11/12/1953 phàn nàn về sự khinh suất và vi phạm quy tắc bảo mật của sĩ quan, tạo điều kiện cho các cuộc tập kích bất ngờ của Việt Minh. Nhiều sĩ quan chỉ dùng dạng ngụy trang thô sơ (*camouflé*) thay vì mã hóa thực sự.

---

## Tài liệu tham khảo chọn lọc

1. Anderson, R. J. (2008). *Security Engineering: A Guide to Building Dependable Distributed Systems*, 2nd ed., Wiley.
2. Ban Cơ Yếu. *Cơ yếu Công an Nhân dân Biên niên Sự kiện (1945–1985)*.
3. Bình, N. T. (2013). *Gia đình, Bạn bè và Đất nước* (*Family, Friends, and Country*), NXB Tri Thức.
4. Goscha, C. (2012). *Comparative Studies in Society and History*, 54 (4): 798–831.
5. Hanyok, R. J. (2002). *Spartans in Darkness: American SIGINT and the Indochina War, 1945–1975*, NSA.
6. NSA & Trung tâm Lịch sử Mật mã (2014). *Essential Matters: History of the Cryptographic Branch of the People's Army of Vietnam 1945–1975*.
7. National Security Agency (2007). *Vietnam: A SIGINT Paradox (Part I)*.
8. Pribbenow, M. L. (2014). *The Sino-Vietnamese Intelligence Relationship during the Vietnam War: Cooperation and Conflict*.
