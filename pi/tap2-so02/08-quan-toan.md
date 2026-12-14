---
layout: pi_article
issue_slug: "tap2-so02"
volume: 2
issue: 2
year: 2018
slug: "quan-toan"
section: "Quán Toán"
title: "Quán Toán"
author: "Nhiều tác giả"
pages: "49-55"
lang: vi
permalink: /pi/tap2-so02/quan-toan/
---

## Bài toán "lát gạch" đã có lời giải sau 99 năm

*MaxiMe biên soạn (theo Science&Vie số 1023 tháng 12/2017)*

Bài toán xếp hình với các đa giác lồi giống hệt nhau để phủ khít mặt phẳng, được đặt ra từ cách đây 99 năm, cuối cùng đã tìm được lời giải nhờ sự giúp đỡ của máy tính.

Người ta đã biết rằng có thể dùng bất kỳ tam giác hay tứ giác nào (không phụ thuộc vào số đo góc hay độ dài cạnh) để phủ khít một mặt phẳng. Trong công trình nghiên cứu năm 1918, nhà toán học Đức **Karl Reinhardt** đã chỉ ra rằng có đúng $$3$$ dạng lục giác lồi có thể làm được điều này và sẽ không thể phủ khít được với các đa giác lồi có từ $$7$$ cạnh trở lên.

Với các hình ngũ giác lồi, từ năm 1918 đến đầu năm 2015, các nhà toán học chỉ tìm ra $$14$$ dạng ngũ giác có tính chất lát khít mặt phẳng. Đến cuối năm 2015, Casey Mann, Jennifer McLoud-Mann và sinh viên David Von Derau (Đại học Washington Bothell, Mỹ) đã bất ngờ tìm ra dạng thứ $$15$$.

Nhưng vẫn không ai biết liệu có tồn tại dạng ngũ giác nào khác nữa hay không. Tháng 8/2017, **Michaël Rao** (Phòng nghiên cứu Tin học, Đại học Claude Bernard, Pháp) đã công bố câu trả lời: **chỉ có đúng 15 dạng ngũ giác lồi** có thể phủ khít mặt phẳng. Bằng lý thuyết và tính toán, ông chứng minh mọi ngũ giác lồi lát được mặt phẳng đều phải thuộc một trong $$371$$ dạng có tỉ lệ góc đặc biệt, rồi cho máy tính kiểm tra toàn bộ để kết luận chỉ có đúng $$15$$ dạng đã biết.

![Lát gạch bằng ngũ giác lồi thứ 15 và đường hoa hồng 4 cánh](/public/pi/tap2-so02/figures/lat-gach-ngu-giac-15.svg)

**Đố vui:** Đố các bạn biết đường cong trên hình bên dưới tên gọi là gì? Phương trình của nó thế nào? *(Gợi ý: Đường hoa hồng 4 cánh trong tọa độ cực $$r = \cos(2\theta)$$).*

---

## Thừa giấy vẽ voi

*Đàm Thanh Sơn*

Có một bài viết hay của Freeman Dyson, *"A meeting with Enrico Fermi. How one intuitive physicist rescued a team from fruitless research"*, kể lại một sự kiện quan trọng năm 1953. Khi đó Dyson cùng học trò say sưa với lý thuyết tương tác mạnh "pseudoscalar meson theory" và thu được kết quả gần với thí nghiệm của Fermi. Ông đi xe buýt từ Ithaca, NY đến Chicago để trình bày với Fermi.

Khi tới văn phòng, Fermi hầu như không thèm nhìn các đồ thị, mà nói: *"Có hai cách tính toán trong vật lý lý thuyết. Một cách, là cách tôi thích hơn, đó là có một bức tranh vật lý rõ ràng về quá trình anh tính toán. Cách kia là có một hình thức luận toán học chính xác và nhất quán. Anh chẳng có bất kỳ cách nào cả."*

Tuyệt vọng, Dyson hỏi liệu Fermi có ấn tượng với việc các con số phù hợp với thực nghiệm không. Fermi hỏi lại: *"Anh đã dùng bao nhiêu tham số tự do trong các tính toán của anh?"* Dyson đáp: *"Bốn."* Fermi liền nói: *"Tôi nhớ ông bạn Johnny von Neumann của tôi từng nói, với bốn tham số tôi có thể mô tả được con voi, còn với năm tham số tôi có thể làm nó ngọ nguậy cái vòi."*

Fermi đã đúng: 20 năm sau người ta mới tìm ra lý thuyết đúng đắn của tương tác mạnh là **Sắc động lực học lượng tử** (QCD) mô tả tương tác giữa các quark.

Trở lại với vấn đề con voi: chỉ cần dùng $$2$$ tham số thực, ta có thể vẽ được bức tranh "con trăn nuốt con voi" trong truyện *Hoàng tử bé* của Saint-Exupéry qua đồ thị hàm số:

$$y = \exp(-x^2) + a \exp\big(-(x - b)^2\big)$$

với $$a = 0{,}8$$ và $$b = 1{,}75$$.

![Đồ thị hàm số y = exp(-x^2) + 0.8 exp(-(x - 1.75)^2)](/public/pi/tap2-so02/figures/thua-giay-ve-voi-do-thi.svg)

---

## Giải đáp bài "Chia bánh"

*(Xem Tạp chí Pi, Tập 1, Số 12.2017)*

Nguyên tắc vàng để ai cũng thấy vui vẻ khi chia bánh công bằng là **người chia bánh thành từng phần không bao giờ được chọn đầu tiên**.

- **Với 2 người:** Người thứ nhất chia bánh thành 2 phần mà theo anh ta là bằng nhau. Người thứ hai chọn trước phần mình cho là không ít hơn $$\frac{1}{2}$$ chiếc bánh; người thứ nhất nhận phần còn lại (cũng không ít hơn $$\frac{1}{2}$$ theo đánh giá của chính anh ta).
- **Với 3 người:** Hai người đầu chia bánh với nhau như trên để mỗi người có phần $$\ge \frac{1}{2}$$. Sau đó mỗi người trong hai người này chia phần bánh của mình thành 3 miếng đều nhau (mỗi miếng $$\ge \frac{1}{6}$$ chiếc bánh). Người thứ 3 chọn 1 miếng từ người thứ nhất và 1 miếng từ người thứ hai, nên nhận được $$\ge \frac{1}{6} + \frac{1}{6} = \frac{1}{3}$$ chiếc bánh; hai người kia giữ lại 2 miếng của mình cũng có $$\ge \frac{1}{3}$$ chiếc bánh.
- **Quy nạp cho $$n + 1$$ người:** Giả sử đã chia được cho $$n$$ người để mỗi người có $$\ge \frac{1}{n}$$ chiếc bánh. Mỗi người trong $$n$$ người đầu chia phần mình thành $$n + 1$$ miếng đều nhau. Người thứ $$n + 1$$ chọn từ mỗi người $$1$$ miếng, nhận được $$n \cdot \frac{1}{n(n+1)} = \frac{1}{n+1}$$ chiếc bánh. Mỗi người ban đầu còn lại $$\frac{1}{n} - \frac{1}{n(n+1)} = \frac{1}{n+1}$$ chiếc bánh.
- **Cách thứ 2:** Người đầu tiên cắt ra một phần mà anh ta cho là đúng $$\frac{1}{n}$$ cái bánh và chuyển cho người thứ 2. Nếu người thứ 2 thấy phần đó $$\ge \frac{1}{n}$$ thì nhận và rút lui (tiếp tục bài toán với $$n - 1$$ người còn lại). Nếu không, chuyển cho người thứ 3, cứ thế... Nếu không ai từ người 2 đến người $$n$$ nhận, phần bánh quay lại người đầu tiên (anh ta vui vẻ nhận vì chính mình đã cắt). Tiếp tục với $$n - 1$$ người còn lại.

### Đính chính
Tạp chí Pi số 1.2018, trang 41, cột 2, dòng 2:
- Đã in: *Dễ thấy, với $$k \ge 3$$, Phương trình Diophantine $$(**)$$ vô nghiệm.*
- Nay sửa thành: *Phải chăng, với $$k \ge 3$$, phương trình Diophantine $$(**)$$ vô nghiệm?*

---

## Thể lệ cuộc thi "Cùng Pi giải toán"

1. **Mục đích:** Khuyến khích phong trào học Toán qua các bài toán.
2. **Thời gian tổ chức:** Hằng năm, bắt đầu từ tháng 1 năm 2018.
3. **Đối tượng dự thi:** Học sinh phổ thông và sinh viên đại học, cao đẳng năm thứ nhất.
4. **Các bài toán thi:** Tất cả các bài toán được đăng tải trong mục *Thách thức kì này* và *Quán Toán* của Tạp chí Pi, từ số 1 đến số 12 của năm tổ chức cuộc thi.
5. **Bài dự thi hợp lệ:** Gửi tới Tòa soạn trước ngày mùng 1 của tháng phát hành số Tạp chí đăng tải các lời giải đó.
6. **Phương thức chấm bài:** Mỗi lời giải đúng được $$1$$ điểm; đúng và ngắn gọn được thưởng thêm không quá $$1$$ điểm (tối đa $$2$$ điểm); đúng, ngắn gọn và trình bày mạch lạc, sáng sủa được thưởng thêm không quá $$2$$ điểm (tối đa $$3$$ điểm).
7. **Phương thức tính điểm xét giải:**
   - Học sinh cấp THCS: $$s = a + b \cdot \frac{\pi}{2} + c.$$
   - Học sinh cấp THPT và sinh viên năm thứ nhất: $$s = a \cdot \frac{\pi}{4} + b + c.$$
   (Trong đó $$a, b, c$$ lần lượt là tổng điểm các bài cấp THCS, cấp THPT và Quán Toán).
8. **Phương thức xét giải:** Chỉ xét giải cho học sinh có điểm xét giải không ít hơn $$9\pi$$ (nhóm 1: THCS) và $$23\pi$$ (nhóm 2: THPT và sinh viên năm nhất).
9. **Cơ cấu giải và mức thưởng (mỗi nhóm):**
   - Không quá $$\pi$$ giải Nhất: $$9\pi$$ tiền mặt, 1 năm Tạp chí Pi và 1 áo Pi.
   - Không quá $$3\pi$$ giải Nhì: $$6\pi$$ tiền mặt, 1 năm Tạp chí Pi và 1 áo Pi.
   - Không quá $$10\pi$$ giải Ba: $$3\pi$$ tiền mặt, 1 năm Tạp chí Pi và 1 áo Pi.
   - Không quá $$15\pi$$ giải Pi ($$\pi$$): 1 năm Tạp chí Pi và 1 áo Pi.
   - *Ghi chú:* $$1\pi$$ tiền mặt $$= 314.159$$ đồng. Giải Đặc biệt (nếu có): $$15\pi$$ tiền mặt, 1 năm Tạp chí Pi và 1 áo Pi.
   - Học sinh đạt giải Nhất và Đặc biệt được GS. Ngô Bảo Châu viết thư giới thiệu với các trường đại học ở nước ngoài; đạt từ giải Nhì trở lên được ưu tiên xét tuyển vào Hệ đào tạo cử nhân Toán học chất lượng cao (ĐH Thăng Long – Viện Toán học).
10. **Thời gian công bố và trao thưởng:** Công bố trên Tạp chí Pi số tháng 3 năm liền sau; trao thưởng vào ngày 31/3 tại Hà Nội và TP. Hồ Chí Minh.
11. **Ban giám khảo:** Trưởng ban: GS. Hà Huy Khoái; Phó Trưởng ban thường trực: Nguyễn Khắc Minh; Phó Trưởng ban: Trần Nam Dũng; Thư kí: Nguyễn Thị Lê Hương; Các ủy viên: Thành viên Nhóm Thách thức Toán học Tạp chí Pi.
