---
layout: pi_article
issue_slug: "tap3-so03"
volume: 3
issue: 3
year: 2019
slug: "07-quan-toan"
section: "Quán Toán"
title: "Quán Toán (Thêm đôi điều về hệ mật mã khóa công khai RSA; Dò tìm mật khẩu; Có bao nhiêu tam giác; Giải đáp bài Cầu thang có bao nhiêu bậc)"
author: "Hà Minh Thơ, Phan Thanh Hồng, Nguyễn Thị Nhung, Lê Thanh"
pages: "51–56"
lang: vi
permalink: /pi/tap3-so03/07-quan-toan/
---

## Thêm đôi điều về hệ mật mã khóa công khai RSA

*Hà Minh Thơ*

*(LTS. Trong bài viết "Ứng dụng toán học trong mật mã và những giải pháp bất ngờ" đăng trên Tạp chí Pi tập 1, số 1, tháng 1/2017, tác giả Phạm Huy Điển đã giới thiệu tổng quan về Hệ mã khóa công khai RSA. Bài viết nhỏ dưới đây cung cấp thêm một số thông tin giúp bạn đọc hiểu rõ hơn về hệ mã này.)*

Một trong những mô tả đầu tiên của Hệ mật mã khóa công khai RSA (Rivest – Shamir – Adleman) là lời thách đố của ba nhà khoa học R. Rivest, A. Shamir, L. Adleman (MIT, Hoa Kỳ), được nhà toán học Martin Gardner công bố trên tạp chí *Scientific American* số tháng 8/1977. Ba tác giả đã thách giải mã dòng tin:
$$y = 9686961375462206147714092225435588290575991124574319874695120930816298225145708356931476622883989628013391990551829945157815154$$
kèm giải thưởng 100 đô la Mỹ. Họ mã hóa một câu tiếng Anh bằng cách thay $$a = 01, b = 02, \dots, z = 26$$, dấu cách $$= 00$$ để thu được số $$x$$ có 78 chữ số, lấy tích $$n = pq$$ của một số nguyên tố 64 chữ số $$p$$ và một số nguyên tố 65 chữ số $$q$$ ($$n$$ có 129 chữ số):
$$n = 114381625757888867669325779976146612010218296721242362562561842935706935245733897830597123563958705058989075147599290026879543541,$$
và tính $$y \equiv x^{9007} \pmod{n}$$.

Trong bài báo năm 1978 *"A Method for Obtaining Digital Signatures and Public-Key Cryptosystems"* trên *Communications of the ACM*, ba tác giả trình bày cơ sở toán học dựa trên định lý Euler: nếu $$ef = 1 + k \varphi(n)$$ thì với mọi $$x$$ nguyên tố cùng nhau với $$n$$, ta có:
$$x^{ef} = x \cdot \left(x^{\varphi(n)}\right)^k \equiv x \pmod{n}.$$
Do đó, cặp $$(e, n)$$ là khóa công khai dùng để mã hóa ($$y \equiv x^e \pmod{n}$$), còn cặp $$(f, n)$$ là khóa bí mật dùng để giải mã ($$x \equiv y^f \pmod{n}$$).

Độ an toàn của hệ RSA đặt cược hoàn toàn vào độ khó của bài toán phân tích số nguyên dương đủ lớn $$n$$ thành thừa số nguyên tố. Nếu biết $$p, q$$ thì tính được $$\varphi(n) = (p-1)(q-1)$$, từ đó dùng thuật toán Euclid mở rộng giải phương trình đồng dư $$ef \equiv 1 \pmod{\varphi(n)}$$ để tìm $$f$$. Ngược lại, nếu biết $$\varphi(n)$$ thì tìm ngay được $$p + q = n - \varphi(n) + 1$$ và $$p - q = \sqrt{(p + q)^2 - 4n}$$, suy ra $$p, q$$; thậm chí G. L. Miller (1975) đã chứng minh chỉ cần biết một bội bất kì của $$\varphi(n)$$ là có thể phân tích được $$n$$.

Dù các tác giả RSA tin rằng phải mất hàng trăm năm mới phá được số $$n$$ 129 chữ số, nhưng chỉ 17 năm sau, vào tháng 4/1994, bốn nhà khoa học Derek Atkins, Michael Graff, Arjen K. Lenstra và Paul Leyland cùng khoảng 600 tình nguyện viên và 1.600 máy tính kết nối qua Internet đã dùng phương pháp *sàng toàn phương* (quadratic sieve) trong 220 ngày để phân tích thành công $$n = pq$$ và giải mã ra câu tiếng Anh: *"The Magic Words are Squeamish Ossifrage"*. Ngày nay, với các số nguyên tố $$p, q$$ có khoảng 300 chữ số trở lên, nguồn tài nguyên tính toán hiện tại vẫn chưa thể phân tích được $$n = pq$$ trong thời gian khả thi.

---

## Dò tìm mật khẩu

*Phan Thanh Hồng – Nguyễn Thị Nhung*

Vừa thấy Vinh, Phong đã chạy đến hỏi:
– Cậu đã đọc xong truyện chưa? Hay lắm đúng không?
Vinh buồn bã:
– Hic, tớ đang đọc thì bị chị tớ tịch thu rồi. Tại tớ trêu chị ấy nên chị ấy tức, lấy truyện cho vào vali của chị ấy và khóa lại. Vali có mật khẩu gồm sáu chữ số nên vẫn chưa lấy lại được.
– Thế không dò chị ấy được à?
– Tớ cũng thử hỏi, đến ngày hôm sau chị bảo: "Chị cho hỏi một lần duy nhất, thích hỏi gì cũng được, nhưng không được quá 20 câu; với mỗi câu hỏi chị chỉ trả lời Đúng hoặc Sai. Với những câu trả lời của chị mà ra được mật khẩu thì trả truyện cho mà đọc."
– Hic, một triệu phương án (từ $$000000$$ đến $$999999$$), mà chỉ cho hỏi tối đa 20 câu Đúng/Sai thì thấm vào đâu! Nhưng thôi, để tớ về nghĩ xem có cách nào không nhé.

Ngày hôm sau đến lớp, Phong đưa cho Vinh một tờ giấy ghi 20 câu hỏi. Mấy hôm sau, Vinh mặt hớn hở cầm cuốn truyện đưa cho Phong:
– Nó đây rồi! Hì hì.

Không biết Phong đã bày cho Vinh những câu hỏi gì, và cậu ta đã làm thế nào để tìm ra mật khẩu nhờ 20 câu trả lời Đúng/Sai nhỉ? Các bạn biết thì nói ngay cho Pi với nhé!

*(Gợi ý tư duy: $$2^{20} = 1{,}048{,}576 > 10^6$$!)*

---

## Có bao nhiêu tam giác?

*Lê Thanh*

**Bài toán.** *Cho $$n$$ là một số nguyên dương. Hỏi $$n$$ đường thẳng cắt nhau trong mặt phẳng sẽ tạo ra tối đa bao nhiêu tam giác, đôi một không có điểm chung trong?*

Với $$n = 3, 4, 5, 6$$, bằng cách xét tất cả các thế hình có thể, người ta đã tìm ra số tối đa các tam giác như vậy tương ứng là $$1, 2, 5, 7$$ (xem các hình dưới đây).

![Số tối đa các tam giác không chồng lấn tạo bởi n = 3, 4, 5, 6 đường thẳng](/public/pi/tap3-so03/figures/max-triangles-lines.svg)

Bạn hãy thử giải bài toán trong các trường hợp $$n = 7, 8$$, và gửi lời giải về cho Pi nhé. Cho tới thời điểm này, bài toán vẫn chưa có lời giải trong trường hợp tổng quát.

---

## Giải đáp bài "Cầu thang có bao nhiêu bậc"

*(Xem Tạp chí Pi tập 2, số 9, tháng 9/2018, trang 45)*

Bằng cách đếm số bậc cầu thang trong bức ảnh Nhài chụp, Điệp thấy rằng: khi người thứ nhất (bước mỗi lần 3 bậc) còn cách đích 1 bậc, thì người thứ hai (bước mỗi lần 4 bậc) còn cách đích 7 bậc, và người thứ ba (bước mỗi lần 5 bậc) còn cách đích 14 bậc.

Từ đó suy ra, để bước hết các bậc của cầu thang, nếu bước mỗi lần 3 bậc thì lần cuối cần bước 1 bậc; nếu bước mỗi lần 4 bậc thì lần cuối cần bước 3 bậc (do $$7 \equiv 3 \pmod{4}$$); và nếu bước mỗi lần 5 bậc thì lần cuối cần bước 4 bậc (do $$14 \equiv 4 \pmod{5}$$). Do đó, số bậc của cầu thang là một số chia 3 dư 1, chia 4 dư 3, và chia 5 dư 4. Dễ dàng tính được số nhỏ nhất thỏa mãn các điều kiện vừa nêu là $$19$$. Vậy cầu thang trong trò chơi phải có ít nhất 19 bậc.
