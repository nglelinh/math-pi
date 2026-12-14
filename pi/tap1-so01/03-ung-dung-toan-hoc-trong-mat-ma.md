---
layout: pi_article
issue_slug: "tap1-so01"
volume: 1
issue: 1
year: 2017
slug: ung-dung-toan-hoc-trong-mat-ma
section: "Toán học và Đời sống"
title: "Ứng dụng Toán học trong mật mã và những giải pháp bất ngờ (Phần 1)"
author: "Phạm Huy Điển"
pages: "10–14"
lang: vi
permalink: /pi/tap1-so01/ung-dung-toan-hoc-trong-mat-ma/
---

*Sự hiện diện của các công cụ toán học trong kỹ thuật mật mã không chỉ giúp giải quyết được vấn đề hóc búa tồn tại trong suốt hơn 2 ngàn năm lịch sử của nó, mà còn mang lại khả năng đương đầu một cách hiệu quả với những thách thức hoàn toàn mới chưa từng có trước đây, và đặc biệt đã mang lại những ứng dụng độc đáo không ngờ tới.*

## Phần 1: Những vấn đề khó của an toàn thông tin và giải pháp từ Toán học

### Những vấn đề nan giải của an toàn thông tin ngày nay

**Chuyển chìa khóa mã — vấn đề nan giải ngàn năm của các hệ mã bí mật**

Với các hệ mã bí mật truyền thống thì việc lập mã và giải mã được thực hiện với cùng một chìa khóa mã hoặc là 2 chìa "liên thông" với nhau. Điều này làm nảy sinh vấn đề nan giải là phải chuyển chìa khóa mã từ người lập mã đến cho người giải mã. Khó khăn là ở chỗ con đường trung chuyển thường rất *không an toàn* (về nguyên tắc: nếu có được con đường an toàn thì có thể dùng nó để chuyển thông tin, hà tất cần đến mật mã!). Vấn đề này đã khiến giới làm mật mã đau đầu suốt hơn 2 ngàn năm qua, và thường chỉ được giải quyết bằng những giải pháp mang tính riêng rẽ, nhất thời cho từng vụ việc (với cái giá phải trả thường là rất đắt). Người ta rất cần một giải pháp xử lý tổng quát cho vấn đề này.

**Vấn đề toàn vẹn thông tin và ký văn bản điện tử**

Thông tin trên giấy không dễ dàng tẩy xóa (mà không lộ dấu vết), cho nên mọi ý đồ "chỉnh sửa, bóp méo" dễ dàng bị phát hiện. Trong khi đó, việc chỉnh sửa văn bản điện tử lại không hề để lại dấu vết, cho nên nội dung văn bản dễ dàng bị thay đổi và làm sai lệch. Làm sao để người ta có thể phát hiện ra?

Chữ ký tay trên một văn bản giấy là không thể tách rời ra khỏi văn bản, cho nên nó là nhân tố khẳng định chủ quyền của người ký đối với văn bản đó. Ngược lại, với văn bản điện tử thì mọi thành phần có thể được sao chép, cắt dán một cách dễ dàng từ văn bản này sang văn bản khác. Làm sao xác định được ai là người đã ký một văn bản điện tử, và liệu nội dung của nó có bị thay đổi sau khi ký hay không?

**Vấn đề "Ai là ai?" trong mạng thông tin điện tử**

Khi giao tiếp qua mạng máy tính, người ta không trực tiếp bắt tay nhau, và cũng không thể dùng hình ảnh mặt người hay dấu vân tay để nhận diện nhau (vì chúng dễ dàng được sao chép, chỉnh sửa). Trong bối cảnh ấy, làm sao có thể xác định được chính xác "ai là ai" qua mạng?

**Những đòi hỏi mới từ thực tiễn hiện tại**

Hiện nay, những vấn đề về an toàn thông tin điện tử không chỉ là của riêng giới chuyên môn mật mã, mà là của mọi người dân. Các giải pháp phục vụ cho cộng đồng luôn được đòi hỏi phải có tính *công khai, đại chúng và đơn giản* trong sử dụng. Những yêu cầu này là chưa từng có đối với các giải pháp trước đây (vốn nó chỉ dành cho các đối tượng có nghiệp vụ cơ yếu).

Như vậy, công tác an toàn thông tin thời nay không chỉ là việc che giấu thông tin (bằng các thuật toán mã ngày càng mạnh), mà là bao gồm tất cả các vấn đề đặt ra ở trên. Chính các yêu cầu này buộc người ta phải thay đổi cách làm truyền thống để tìm đến với các phương pháp hoàn toàn mới, và trên thực tế đã tìm được sự hỗ trợ đắc lực của Toán học.

### Một số bài toán khó trong Số học

**Bài toán phân tích ra thừa số nguyên tố**

Đây là bài toán kinh điển và có một quy trình khá đơn giản về mặt ý tưởng để thực hiện việc này: chỉ việc lấy số $$n$$ cần phân tích đem chia cho các số nguyên tố nhỏ hơn $$\sqrt{n}$$ (có trong *sàng Ơ-ra-tô-xten*). Tuy nhiên, khi $$n$$ là một số lớn thì cách làm này là không khả thi. Để hình dung ra được phần nào tính phức tạp của vấn đề, ta xem bảng dưới đây để biết khoảng thời gian cần thiết cho việc phân tích một số nguyên $$n$$ ra thừa số nguyên tố bằng thuật toán nhanh nhất được biết đến hiện nay (với máy tính có tốc độ 1 triệu phép tính trong 1 giây):

| Số chữ số thập phân | Thời gian |
| :---: | :---: |
| 75 | 104 ngày |
| 100 | 74 năm |
| 200 | 3,8 tỉ năm |

Nói chung, bài toán phân tích một số ra các thừa số nguyên tố cho đến hiện nay vẫn là một bài toán hết sức khó khăn.

**Bài toán tính logarit rời rạc và "khai căn" rời rạc**

Với $$a, m$$ là những số tự nhiên cho trước thì việc tính

$$k = a^n \bmod m \quad (*)$$

đối với mỗi số tự nhiên $$n$$, là khả thi và cũng khá nhanh (cho dù các số này có thể là rất lớn). Nhưng bài toán ngược lại, cho trước số tự nhiên $$k$$ và phải tìm số tự nhiên $$n$$ thỏa mãn $$(*)$$, lại là một bài toán vô cùng khó, và được gọi là tính *logarit rời rạc*. Ta biết rằng việc tính logarit thông thường (với số thực) thì không được xem là khó (và luôn khả thi với ngay cả máy tính cầm tay), thế nhưng việc tính logarit rời rạc thì hoàn toàn khác hẳn. Một trong những nguyên nhân làm nên tính khó giải của bài toán này là ở chỗ "hàm logarit rời rạc" biến thiên rất thất thường, khiến cho người ta dù biết được giá trị của hàm tại một điểm nào đó cũng chẳng thể nói gì về giá trị của hàm tại những điểm xung quanh.

Tương tự như vậy, khi biết trước các số tự nhiên $$k$$ và $$n$$ thì việc tìm số $$a$$ thỏa mãn $$(*)$$ cũng là một bài toán vô cùng khó, và được gọi là bài toán "khai căn rời rạc".

Thông thường, khi giải được những bài toán khó thì người ta thấy sung sướng, và khi giải không được thì sẽ thấy khó chịu. Nhưng ở đây có một nghịch lý: một khi những bài toán trên còn chưa được giải thì người ta còn thấy sung sướng, vì rằng tính khó giải của chúng đã trở thành chỗ dựa cho một số thuật toán mật mã không thể phá, và thậm chí còn là giải pháp cho cuộc cách mạng trong công nghệ mật mã hiện nay.

Để cho đơn giản, trên đây ta chỉ đề cập đến mấy bài toán phổ thông, còn trong thực tế, mã hóa ngày nay phát triển rất xa, dựa trên nhiều bài toán khó của toán học hiện đại mà ta không thể trình bày trong khuôn khổ một bài viết ngắn.

### Thuật toán mật mã dựa trên bài toán khó

Mã hóa hiện đại làm việc trên các dữ liệu số hóa, cho nên việc mã hóa dữ liệu (bao gồm cả văn bản, hình ảnh, âm thanh,...) đều trở thành việc mã hóa các con số, và khi ấy một "khối văn bản" cũng chính là một con số nào đó.

**Thuật toán mã mũ Pohlig – Hellman**

Chọn trước $$p$$ là một *số nguyên tố không nhỏ* (không cần giữ bí mật), và chọn một số tự nhiên $$e$$ làm chìa khóa, thỏa mãn điều kiện $$(e, p - 1) = 1$$ (tức là hai số này nguyên tố cùng nhau). Khi ấy, một khối văn bản $$N$$ được mã thành khối $$C$$ theo công thức sau

$$C \equiv N^e \bmod p.$$

Để giải mã, người ta không thể "khai căn rời rạc" vì bài toán này vô cùng khó, mà phải làm cách khác. Trước hết, tính số nghịch đảo của $$e$$ theo $$\bmod (p - 1)$$ tức là số $$d$$ thỏa mãn $$de \equiv 1 \bmod (p - 1)$$ (việc này không khó, theo thuật toán Euclid mở rộng), rồi sau đó áp dụng định lý Fermat (bé) để chỉ ra rằng

$$C^d \bmod p = N.$$

Như vậy, công việc giải mã là khá dễ dàng khi ta biết số của $$e$$, và cùng với nó là $$d$$. Do vậy, cả hai số này đều phải cùng được giữ bí mật (vì biết số này thì dễ dàng tìm ra số kia, tức là chìa khóa lập mã và chìa khóa giải mã "liên thông nhau").

**Thuật toán chuyển chìa khóa Diffie–Hellman**

Với các hệ mã hiện đại, *chìa khóa mã* cũng chính là *một con số* nào đó. Rõ ràng, việc chuyển chìa khóa cũng tương đương với việc truyền thông tin cần thiết để hai bên cùng tính ra một con số chung làm chìa khóa.

Để làm việc này, ta chọn số nguyên tố $$p$$ đủ lớn và chọn $$g$$ là *phần tử sinh* của nhóm các thặng dư theo $$\bmod p$$. Để có chung chìa khóa cho một phiên giao dịch thì $$A$$ và $$B$$ làm như sau: $$A$$ chọn ngẫu nhiên một số $$x$$ và gửi cho $$B$$ số $$X = g^x$$; đồng thời $$B$$ cũng chọn ngẫu nhiên một số $$y$$ rồi gửi cho $$A$$ số $$Y = g^y$$. Khi ấy, cả $$A$$ và $$B$$ cùng tính được con số chung là

$$K = Y^x = (g^y)^x = (g^x)^y = X^y.$$

Trong khi đó, người ngoài cuộc không thể biết được gì ngoài các số $$X, Y$$ mà từ đó không thể nào tính ra được $$K$$.

*Nhận xét:* Như vậy, thuật toán Diffie–Hellman đã đem lại một giải pháp xử lý tuyệt vời cho vấn đề nan giải ngàn năm qua của giới làm mật mã.

**Thuật toán mã hóa khóa công khai RSA**

Những khó khăn trong việc chuyển chìa khóa mã (đối với các hệ mã truyền thống) đã khiến cho những người làm mật mã cuối thế kỉ XX nghĩ tới một mô hình hệ mã *phi đối xứng* với hai chìa khóa riêng biệt cho 2 việc lập mã và giải mã. Mỗi cá thể tham gia vào hệ thống như vậy sẽ được cấp một cặp chìa khóa, trong đó *chìa khóa lập mã* có thể được công bố công khai cho mọi người biết (nên được gọi là *chìa công khai*), còn chìa khóa giải mã thì chỉ một mình cá thể đó được biết (nên được gọi là *chìa bí mật* hay *chìa riêng*). Điều cần lưu ý là từ chìa công khai không thể tính ra được chìa bí mật. Mọi người trong hệ thống đều có thể mã hóa dữ liệu để gửi cho một cá thể nào đó (bằng chìa khóa công khai của cá thể này), và chỉ một mình cá thể này có thể giải mã được các tài liệu mật (được mã hóa bằng chìa công khai của mình). Điều này cũng giống như là mọi người đều có thể gửi thư mật cho một người thông qua cửa khe của hòm thư báo đặt trước cửa nhà, và chỉ có người ấy mới có chìa khóa mở thùng lấy thư ra đọc (ở đây cửa khe đóng vai trò *chìa khóa công khai*, còn *chìa khóa bí mật* chính là chìa mở thùng thư). Hệ mật mã như vậy còn được gọi là hệ mã có chìa khóa công khai (gọi tắt là *hệ mã khóa công khai*). Hệ mã này đã được "hiện thực hóa" vào những năm cuối của thập kỉ bảy mươi thế kỷ trước, nhờ sự thâm nhập của số học vào công nghệ mã.

**Hệ mã khóa công khai RSA**

Hệ mã này lần đầu tiên được công bố vào năm 1978 bởi ba nhà khoa học của Học viện Công nghệ Massachusetts (Hoa Kỳ) là R. Rivest, A. Shamir và L. Adleman. Để xây dựng hệ mã, người ta chọn hai số nguyên tố $$p$$ và $$q$$ đủ lớn (có độ dài vào cỡ 150 chữ số thập phân) và tính các số $$n = p \cdot q$$, $$\varphi = (p - 1)(q - 1)$$. Sau đó, chọn số tự nhiên $$e$$ thỏa mãn $$(e, \varphi) = 1$$ và tính số $$d = e^{-1} \bmod \varphi$$ bằng thuật toán Euclid mở rộng.

Dùng bộ số $$(e, n)$$ làm *chìa khóa công khai*, người ta mã hóa mỗi khối văn bản $$P$$ theo công thức

$$C = P^e \bmod n,$$

và số $$C$$ được gọi là khối văn bản mã tương ứng với $$P$$.

Để giải mã khối văn bản mã $$C$$, người ta áp dụng định lý Euler (mở rộng định lí nhỏ của Fermat) và chỉ ra rằng

$$C^d \bmod n = P.$$

Như vậy, phép giải mã được tính tương tự như phép lập mã cho nên là khả thi, với tốc độ khá nhanh. Điểm mấu chốt của *quy trình giải mã* là phải biết được số $$d = e^{-1} \bmod \varphi$$, nên người ta gọi cặp hai số $$(d, n)$$ là chìa khóa giải mã (hay chìa bí mật).

Rõ ràng, từ $$e$$ muốn tính ra $$d$$ thì phải biết được $$\varphi$$ và điều này tương đương với việc phân tích số $$n$$ thành tích $$p \cdot q$$, một điều mà các máy tính mạnh nhất hiện nay không thể làm được trong cả ngàn năm khi số $$n$$ có chiều dài khoảng 300 chữ số thập phân.

**Độ an toàn của hệ mã RSA**

Sau khi Rivest, Shamir và Adleman công bố phát minh về hệ mã đã nêu, trên tạp chí *Nhà khoa học Mỹ* có đưa ra lời thách thức người đọc bẻ khóa một mẫu tin nhỏ đã được mã hóa với:

```text
n = 1143816257578888676692357799761
    466120102182967212423625625618429
    357069352457338978305971235639587
    05058989075147599290026879543541.
e = 9007.
```

Một mẫu tin ngắn dưới dạng mã (chưa đầy một dòng) chỉ được giải mã sau 6 năm, bằng một cố gắng tổng lực với việc sử dụng 1600 máy tính cực mạnh tấn công trong 8 tháng để phân tích số $$n$$ nêu trên ra thừa số nguyên tố. Điều này cho thấy thuật toán RSA là rất an toàn, vì trên thực tế hệ mã RSA tiêu chuẩn yêu cầu số $$n$$ có độ dài lớn hơn hai lần con số nêu trên, và việc phân tích đòi hỏi thời gian kéo dài trong nhiều ngàn năm.

**Phía sau trang lịch sử về RSA**

Thiên hạ ngày nay đều biết hệ mã RSA được phát minh ra vào năm 1978 bởi 3 nhà khoa học của học viện MIT (Hoa Kỳ) là Rivest, Shamir, và Adleman.

Thế nhưng vào năm 1997, Tổng hành dinh Thông tin Chính phủ Anh Quốc (GCHQ) đã tiết lộ sự thật về việc các chuyên gia mật mã của họ đã phát minh ra *thuật toán mã hóa phi đối xứng* giống như RSA vào năm 1972 bởi **Clifford Cocks** và *giao thức chuyển chìa khóa* kiểu Diffie–Hellman vào năm 1975 (bởi **Malcolm Williamson**). Cả hai người, C. Cocks và M. Williamson, đều từng là thành viên đội tuyển Anh đi thi toán quốc tế ở Moscow năm 1968 (đoạt Huy chương Bạc và Huy chương Vàng, theo thứ tự), và sau đó họ đều tốt nghiệp Đại học Cambridge về chuyên ngành lý thuyết số rồi cùng vào làm việc tại GCHQ.

Một điều khác biệt thú vị giữa hai nhóm phát minh nói trên là ở chỗ, các nhà khoa học "lão làng" tìm ra giải pháp sau nhiều tháng bàn cãi đến đau đầu, trong khi các "tân binh" trẻ tìm ra nó một cách khá nhanh chóng và nhẹ nhàng, đến mức họ không ý thức được tầm quan trọng của kết quả tìm được.

**Tương lai của các hệ mã phi đối xứng**

Trên đây chỉ là đôi nét "chấm phá" về bức tranh mã hóa thông tin thời nay mà ta có thể cảm nhận được từ góc nhìn của toán phổ thông. Như đã nói, mật mã hiện đại đã phát triển rất xa, dựa trên nhiều thành tựu mới của Toán học hiện đại, trong đó có hệ mã phi đối xứng dựa trên đường cong elliptic đang được dùng ngày càng phổ biến và sẽ thay thế RSA trong tương lai không xa.

Điều bất ngờ về mã hóa phi đối xứng là nó đã gây thất vọng lớn cho những người làm mật mã ngay sau khi ra đời chẳng bao lâu, khi họ phát hiện ra tốc độ của nó quá chậm chạp (chậm hơn cả ngàn lần so với các hệ mã đối xứng với cùng cấp độ bảo mật). Và điều bất ngờ hơn thì là chính nó lại trở thành công cụ đắc lực cho việc giải quyết các vấn đề hóc búa của an toàn thông tin hiện đại mà ta đã nêu ra ở trên, như sẽ thấy trong phần tiếp theo của bài viết này.
