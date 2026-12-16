---
layout: pi_article
issue_slug: "tap5-so01-02"
volume: 5
issue: "1-2"
year: 2021
slug: "01-kiem-toan-vien-su-dung-cac-vu-khi-toan-hoc"
section: "Đường vào Toán học"
title: "Kiểm toán viên sử dụng các vũ khí toán học để phát hiện gian lận trong kế toán"
author: "Jo Craven Mcginty (Dịch: Huệ Chi)"
pages: "3–6"
lang: vi
permalink: /pi/tap5-so01-02/01-kiem-toan-vien-su-dung-cac-vu-khi-toan-hoc/
---

*Jo Craven Mcginty — Người dịch: Huệ Chi. Nguồn: Wall Street Journal.*

Khi một nhóm kế toán pháp lý bắt đầu sàng lọc các khoản tiền hoàn trả do một trung tâm quốc gia chăm sóc khách hàng cung cấp, thì có điều gì đó không đúng lắm xảy ra: có quá nhiều chữ số $$4$$ trong dữ liệu. Và các kế toán viên phải tìm ra lý do tại sao.

Cho đến gần đây, một sự bất thường nhỏ như vậy có thể đã trôi đi mà không bị ai chú ý. Nhưng với hành vi gian lận của chính các nhân viên của mình, nước Mỹ bị thiệt hại ước tính khoảng $$300$$ tỷ đô la mỗi năm, các kế toán viên pháp lý đang ngày càng tăng việc sử dụng vũ khí toán học để bắt các vụ gian lận.

Timothy Hedley, một chuyên gia chống gian lận tại KPMG, công ty kiểm toán đã thực hiện cuộc kiểm toán tại trung tâm chăm sóc khách hàng đã nêu, cho biết: *"Tương lai của kế toán pháp lý nằm trong phân tích dữ liệu"*.

Trong trường hợp kỳ lạ của trung tâm chăm sóc khách hàng ta đang nói tới, hàng trăm nhân viên chăm sóc khách hàng trên toàn quốc được phép hoàn lại các khoản tiền lên đến $$50$$ đô la; còn đối với các khoản lớn hơn họ sẽ cần sự phê duyệt của người quản lý cấp cao hơn. Mỗi nhân viên chăm sóc khách hàng đã xử lý hơn $$10.000$$ khoản hoàn trả trong nhiều năm trời. Với số tiền lớn như vậy đã ra khỏi cửa, các hành vi gian lận có thể đã xảy ra, và KPMG quyết định kiểm tra tính hợp lệ của các khoản thanh toán bằng một phép thử có tên là *luật Benford*.

> *"Trong một thời gian dài, nghề kiểm toán đã không có nhiều đổi mới, một phần là do họ không biết về toán học."*

Luật Benford được đặt tên theo một nhà vật lý thời kỳ Suy thoái, người đã tính toán tần suất dự kiến của các chữ số trong các danh sách các số, các số bắt đầu bằng chữ số $$1$$ xuất hiện nhiều nhất, tiếp theo là những số bắt đầu bằng chữ số $$2$$, rồi các số bắt đầu bằng chữ số $$3$$, v.v.

Mark J. Nigrini, tác giả của cuốn sách *"Luật Benford: Ứng dụng vào Kế toán pháp lý, Kiểm toán và Phát hiện gian lận"*, đồng thời là một giáo sư về kế toán tại Đại học West Virginia, cho biết: *"Các chữ số nhỏ hơn được dự kiến xuất hiện thường xuyên hơn nhiều so với các chữ số lớn hơn. Điều này trái ngược với trực giác thông thường."*

Hầu hết mọi người đều nghĩ rằng các chữ số xuất hiện với một tần suất giống nhau. Nhưng theo luật Benford, nếu lấy ra chữ số đầu tiên từ mỗi con số trong các dữ liệu thì chữ số $$1$$ chiếm khoảng $$30\%$$ và mỗi số tiếp theo xuất hiện với một tỷ lệ nhỏ hơn, cho đến chữ số $$9$$, chiếm khoảng dưới $$5\%$$.

Trong đợt kiểm toán tại trung tâm chăm sóc khách hàng này, ông Hedley và các đồng nghiệp của mình đã lọc ra chữ số đầu tiên của các số tiền hoàn trả mà mỗi nhân viên chăm sóc khách hàng phê duyệt, sau đó tính toán tần suất xuất hiện và so sánh chúng với phân bố dự kiến.

Ông Hedley nói: *"Đối với một số nhân viên, các khoản tiền hoàn trả mà họ duyệt không tuân theo luật Benford. Ở đó, chữ số $$4$$ xuất hiện với tần suất cao đột biến. Điều đó khiến chúng tôi nghĩ rằng họ đã duyệt nhiều khoản tiền hoàn trả ngay dưới ngưỡng $$50$$ đô la."*

A ha!

Các kế toán viên xác định một số ít các nhân viên — chưa đến một chục — đã duyệt các khoản hoàn trả gian lận cho bản thân mình, cho bạn bè và gia đình của họ với tổng số tiền lên đến vài trăm nghìn đô la.

Nó tương ứng với rất nhiều khoản tiền hoàn trả $$40$$ đô la. Thế nhưng trước khi thực hiện phân tích Benford, cả công ty lẫn các kiểm toán viên đều không có bằng chứng về việc gian lận.

![Biểu đồ 1: Dữ liệu tài chính giai đoạn 2001–2011 và dữ liệu Enron năm 2000 so với tần suất Benford](/public/pi/tap5-so01-02/figures/benford-enron-chart.svg)

*Biểu đồ 1: Dữ liệu tài chính của tất cả các công ty trong giai đoạn 2001–2011 (bên trái) và của công ty Enron năm 2000 so với tần suất Benford do Amiram tổng hợp.*

Để khiến nghề kế toán áp dụng luật Benford và các phép thử tương tự là cả một quá trình chậm chạp. Giáo sư Nigrini đã dành hai thập kỷ để khắc sâu luật Benford vào cộng đồng kế toán và kiểm toán, quảng bá nó thông qua các bài báo, sách và bài giảng.

Kurt Schulzke, giáo sư kế toán tại Đại học Kennesaw ở bang Georgia, cho biết: *"Nó có tiềm năng tạo ra một giá trị lớn. Trong một thời gian dài, nghề kiểm toán đã không có nhiều đổi mới, một phần là do họ không biết về toán học."*

Giờ đây, Hiệp hội các Trường Tiên tiến về Kinh doanh nhấn mạnh tầm quan trọng của các khả năng phân tích. Các phần mềm kế toán pháp lý như IDEA và ACL có sẵn các phép thử của luật Benford. Ngay cả Ủy ban Giao dịch Chứng khoán cũng đang xem xét cách thức họ có thể sử dụng các biện pháp như vậy trong nỗ lực phát hiện gian lận của họ.

> *Một cảnh trong phim Mật danh: Kế toán (The Accountant). Nhân vật Chriss và Dana phát hiện tần suất cao đột biến của chữ số 3 trong các dữ liệu tài chính của công ty Living Robotics, bằng chứng cho thấy có gian lận trong kế toán tại công ty này.*

Gần đây, theo gợi ý của công ty KPMG, Dan Amiram, giáo sư kế toán tại Đại học Columbia, và các đồng tác giả của ông là Zahn Bozanic tại Đại học Bang Ohio và Ethan Rouen, một nghiên cứu sinh tại Đại học Columbia, đã trình bày phương pháp áp dụng luật Benford của họ với các dữ liệu được công bố công khai trong các bản báo cáo tài chính của các công ty, các bảng cân đối kế toán và báo cáo lưu chuyển tiền tệ. Chẳng hạn, khi xem xét đến trường hợp gian lận nghiêm trọng về kế toán của công ty Enron từ năm 2000[^1] đã cho thấy sự sai lệch rõ ràng so với luật Benford.

Luật Benford dự báo trong một danh sách các giao dịch tài chính có khoảng $$30{,}1\%$$ các con số bắt đầu bằng chữ số $$1$$. Mỗi chữ số tiếp theo được dự kiến xuất hiện với tỉ lệ nhỏ dần. Phần biểu đồ màu vàng chỉ tần suất xuất hiện mà luật Benford dự báo (xem Biểu đồ 1). Khi biểu đồ các tần suất xuất hiện của các chữ số đầu tiên sai lệch với hình mẫu của luật Benford thì có thể đã có gian lận xảy ra.

*"Chúng tôi quyết định sử dụng một cách tiếp cận khác,"* ông Amiram nói. *"Đó là sử dụng những báo cáo tài chính chính do các công ty báo cáo."*

Kiểm toán viên, những người được các công ty thuê để kiểm tra các tài khoản của họ, được cấp quyền tự do truy cập vào những dữ liệu có thể tiết lộ gian lận tiềm ẩn. Các nhà đầu tư và các cá nhân khác không có quyền đó. Tuy nhiên, ông Amiram cho biết, tất cả họ đều có cùng mục tiêu: *"Làm cho thị trường tài chính hiệu quả hơn và đảm bảo rằng kẻ xấu không lừa dối bất kỳ ai."*

Luật Benford không phải là một viên đạn ma thuật. Đó chỉ là một cách tiếp cận. Nó không phù hợp cho mọi tập dữ liệu. Và khi nó là một công cụ tốt cho công việc, nó chỉ đơn giản xác định các điểm bất thường trong các dữ liệu, và những điểm bất thường này phải được giải thích bằng các nghiên cứu sâu hơn. Trong nhiều trường hợp, có những giải thích hợp lý cho những điều không hợp lý.

Và giờ đây, khi mà luật Benford thu hút được nhiều sự quan tâm, có thể xảy trường hợp một số kẻ lừa đảo cố gắng tránh bị phát hiện trong khi vẫn gian lận. Nhưng Nigrini nói nó không phải đơn giản như thế.

*"Trong khi bạn đang thực hiện kế hoạch gian lận của mình, bạn không biết dữ liệu trông như thế nào,"* ông nói. *"Chính bởi vì bạn không biết những con số trông như thế nào khi bạn đang thực hiện hành vi gian lận cho nên sẽ hơi khó để đánh bại luật Benford."*

> **Bạn có biết:**
> Luật Benford đã được sử dụng làm bằng chứng cho việc có gian lận trong cuộc bầu cử Iran năm 2009. Một phân tích của Mebane, một nhà chính trị học và thống kê tại Đại học Michigan phát hiện ra rằng các chữ số thứ hai trong kết quả kiểm phiếu cho Tổng thống Mahmoud Ahmadinejad, người chiến thắng trong cuộc bầu cử đó, sai lệch đáng kể so với kỳ vọng của luật Benford.

[^1]: Vụ bê bối Enron, được phát hiện vào năm 2001, là một vụ bê bối về gian lận kế toán tại tập đoàn năng lượng khổng lồ Enron, kéo theo sự phá sản của tập đoàn này cùng với công ty kiểm toán lớn thứ 5 thế giới vào thời điểm đó là Andersen.
