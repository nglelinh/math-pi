---
layout: pi_article
issue_slug: "tap6-so05"
volume: 6
issue: "5"
year: 2022
slug: "toan-cua-bi"
section: "Toán của Bi"
title: "Toán của Bi (Xúc xắc, Truy tìm kẻ xấu, Toán nhỏ tuổi & Maths and English)"
author: "Phan Ngọc Minh, Nguyễn Thị Nhung, Gia Dương, Nghia Doan & Catherine Doan"
pages: "12–23"
lang: vi
permalink: /pi/tap6-so05/toan-cua-bi/
---

## Mặt ẩn của con xúc xắc

*Phan Ngọc Minh – Nguyễn Thị Nhung*

Con xúc xắc tiêu chuẩn là một khối lập phương gồm $$6$$ mặt vuông và $$12$$ cạnh. Với một góc nhìn 3D cố định, ta chỉ thấy tối đa $$3$$ mặt và có ít nhất $$3$$ mặt bị ẩn đi. Bài toán thường gặp là từ một số góc nhìn hoặc từ hình trải phẳng 2D của khối lập phương, hãy xác định các cặp mặt đối diện nhau.

### Tính chất cơ bản và mô hình đồ thị

- Mỗi mặt vuông kề với đúng $$4$$ mặt khác dọc theo $$4$$ cạnh của nó.
- Hai mặt đối diện thì không kề nhau.
- Nếu ta biểu diễn mỗi mặt là một đỉnh và nối hai đỉnh tương ứng với hai mặt kề nhau, ta thu được **mô hình đồ thị phẳng** gồm $$6$$ đỉnh, mỗi đỉnh có bậc $$4$$.

![Mô hình đồ thị phẳng của con xúc xắc 6 mặt](/public/pi/tap6-so05/figures/hinh-02-do-thi-xuc-xac.svg)

### Quy tắc định hướng (thuận và ngược chiều kim đồng hồ)

Khi biết ít góc nhìn hơn (chẳng hạn chỉ có $$2$$ góc nhìn), ta kết hợp thêm hướng quay: một bộ ba mặt nhìn thấy từ một đỉnh tạo thành một chu trình theo chiều kim đồng hồ (hoặc ngược chiều kim đồng hồ) trên đồ thị. Ngoài ra, với hai bộ ba có chung hai mặt bên kề nhau nhưng chứa hai mặt đối diện (mặt trên và mặt dưới), chiều quay của chúng ngược nhau.

### Bài tập tự luyện

1. **Ví dụ 1 & 2**: Từ $$3$$ góc nhìn của con xúc xắc (ghi số hoặc tô màu), tìm mặt đối diện của từng mặt bằng cách đếm $$4$$ mặt kề.
2. **Ví dụ 3**: Từ $$2$$ góc nhìn, dùng mô hình đồ thị có hướng tìm các cặp mặt đối diện: $$(1, 6), (2, 4), (3, 5)$$.
3. **Ví dụ 4**: Cho hình trải phẳng của một con xúc xắc gồm $$6$$ ký hiệu, xác định hình khối 3D nào không thể gấp được từ hình phẳng đó bằng cách kiểm tra chiều quay trên đồ thị.

---

## Truy tìm kẻ xấu

*Gia Dương*

Thám tử Xuân Phong cần xác định đúng tên một kẻ lừa đảo trong nhóm $$8$$ người bạn thân thiết. Mỗi lần, Xuân Phong có thể chọn một nhóm bất kỳ (ít nhất $$2$$ người) và hỏi: *"Trong nhóm này có kẻ lừa đảo không?"* — nếu có, cả nhóm đều trả lời *"Có"*; nếu không, tất cả trả lời *"Không"*.

**Giải pháp (chỉ cần 3 câu hỏi):**
1. **Câu hỏi 1:** Chia $$8$$ người thành hai nhóm $$4$$ người. Nhóm trả lời *"Có"* chắc chắn chứa kẻ lừa đảo; nhóm còn lại gồm $$4$$ người vô tội.
2. **Câu hỏi 2:** Chia nhóm $$4$$ người tình nghi thành hai cặp $$2$$ người. Hỏi một cặp; qua câu trả lời xác định được cặp $$(E, F)$$ chứa kẻ lừa đảo.
3. **Câu hỏi 3:** Lấy một người vô tội $$G$$ từ $$6$$ người đã được loại trừ, ghép thành cặp $$(E, G)$$ và đặt câu hỏi. Nếu trả lời *"Có"* thì $$E$$ là thủ phạm; nếu *"Không"* thì $$F$$ là thủ phạm.

---

## Các bài toán cho học sinh nhỏ tuổi

1. **Đoàn tàu**: Tâm và Bảo ngồi ở hai toa liền kề nhau. Toa của Tâm là toa thứ $$5$$ tính từ đầu tàu, toa của Bảo là toa thứ $$7$$ tính từ đuôi tàu. Hỏi đoàn tàu có bao nhiêu toa? *(Có hai trường hợp: $$11$$ toa hoặc $$12$$ toa.)*
2. **Qua sông cùng tủ lạnh**: Ba người bạn muốn dùng ca nô qua sông cùng một cái tủ lạnh nặng (chỉ đủ sức $$3$$ người khiêng lên ca nô, nhưng ca nô chỉ chở được tối đa $$2$$ người cùng tủ lạnh, hoặc $$3$$ người không có tủ lạnh). Hỏi có qua được sông không?
3. **Thật thà và Dối trá**: $$10$$ người lần lượt bước vào nhà; trừ người cuối cùng, mỗi người viết giấy báo người kế tiếp là Thật thà hay Dối trá. Nếu tin vào $$9$$ mảnh giấy thì toàn là người Dối trá đã vào nhà. Hỏi thực tế có tất cả bao nhiêu người Dối trá?
4. **Hai máy bơm**: Hai máy bơm cùng bơm đầy bể trong $$2$$ giờ. Thời gian bơm riêng của mỗi máy (tính theo giờ) là các số nguyên khác nhau. Tìm thời gian của mỗi máy.
5. **Ba thổ dân**: Ba người Tit, Te, Tu gặp nhau. Một người nói *"Tit và Te đều nói dối"*, người khác nói *"Tit và Tu đều nói dối"*. Hỏi có bao nhiêu người nói dối trong ba người?
6. **10 hộp bút chì**: Có $$10$$ hộp bút chì màu khác rỗng với số bút đôi một khác nhau; trong mỗi hộp các bút có màu khác nhau. Chứng minh có thể chọn từ mỗi hộp $$1$$ chiếc bút sao cho $$10$$ chiếc thu được có màu hoàn toàn khác nhau.

---

## Lời giải các bài toán cho học sinh nhỏ tuổi (Số 1–2 năm 2022)

1. **Tuổi của An, Bình, Nguyên**: Gọi tuổi An là $$a$$, tuổi Nguyên là $$b$$, tuổi Bình là $$a - 3$$. Từ $$b(a - 3) = a(a - 6) + 9$$ suy ra $$(a - 3)(a - b - 3) = 0$$. Vì $$a > 3$$ nên $$a - b = 3$$: An lớn hơn Nguyên $$3$$ tuổi.
2. **Bộ 19 quả cân**: $$9$$ quả sắt và $$9$$ quả đồng có tổng khối lượng chênh nhau $$90\text{ g}$$ khi và chỉ khi nhóm nhẹ là $$1, 2, \dots, 9\text{ g}$$ và nhóm nặng là $$11, 12, \dots, 19\text{ g}$$. Vậy quả cân vàng nặng $$10\text{ g}$$.
3. **Mâm kẹo phiên chợ Tết**: Mỗi bạn đều lấy đúng $$\frac{N}{10}$$ chiếc kẹo (không phụ thuộc thứ tự). Do đó có $$10$$ bạn nhỏ và mỗi bạn nhận số kẹo bằng nhau.
4. **Chia mảnh vải**: Chia mảnh vải của bác Lan thành hai phần ghép lại thành tấm khăn vuông.
5. **Virus và vi khuẩn**: Sau mỗi lượt giao tranh, đếm ngược từ trạng thái cân bằng cuối cùng $$(M, M)$$ cho thấy ban đầu có $$9M$$ vi khuẩn và $$31M$$ virus. Từ $$40M = 2000 \implies M = 50$$: cuối cùng còn $$50$$ virus và $$50$$ vi khuẩn.
6. **Gạch số từ 1 đến 100**: Ghép $$100$$ số thành $$50$$ cặp có tổng $$101$$. Nếu trong $$25$$ số ban đầu có $$k$$ cặp đủ, ta bổ sung $$25 - 2k$$ số để đủ $$25 - k$$ cặp bị gạch, rồi gạch thêm $$k$$ cặp bất kỳ trong $$25 + k$$ cặp còn lại. Khi đó $$25$$ cặp bị gạch và $$25$$ cặp còn lại có tổng bằng nhau.

---

## Maths & English — Mathematical Reasoning: How to defeat King Haggard?

*Nghia Doan & Catherine Doan (Toronto, Ontario, Canada)*

Bài viết giới thiệu hai phương pháp suy luận logic cơ bản qua các câu đố kinh điển:
- **Who is younger?** (Hai anh em nói về việc ai nhỏ tuổi hơn, biết ít nhất một người nói dối): kiểm tra mọi khả năng (*evaluate all possible truths*) hoặc mọi giả thiết (*evaluate all possible assumptions*) để suy ra người anh nói dối và cả hai đều nói dối.
- **Two camels**: Hai con lạc đà quay mặt về hướng Đông và hướng Tây hoàn toàn có thể nhìn thấy nhau nếu chúng đứng **đối diện nhau**.
- **Defeat King Haggard**: Trong rừng có $$10$$ cái giếng độc đánh số từ $$1$$ đến $$10$$; nước giếng số cao hơn là thuốc giải độc cho giếng số thấp hơn. Trước cuộc đấu tay đôi uống cốc nước do đối thủ đưa, Hoàng tử Martin đã uống trước nước từ một giếng số nhỏ hơn $$10$$, khiến cốc nước từ giếng số $$10$$ của Vua Haggard trở thành thuốc giải độc cứu sống chàng, còn Vua Haggard uống nước lã tinh khiết do Martin đưa nên bị độc từ giếng số $$10$$ giết chết!
