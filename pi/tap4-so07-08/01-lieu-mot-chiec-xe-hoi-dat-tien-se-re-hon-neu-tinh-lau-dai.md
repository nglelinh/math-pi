---
layout: pi_article
issue_slug: "tap4-so07-08"
volume: 4
issue: "7-8"
year: 2020
slug: "lieu-mot-chiec-xe-hoi-dat-tien-se-re-hon-neu-tinh-lau-dai"
section: "Toán học và Cuộc sống"
title: "Liệu một chiếc xe hơi đắt tiền sẽ rẻ hơn nếu tính lâu dài?"
author: "Mikael Davidsson (Người dịch: Đinh Thị Diệu Linh)"
pages: "2–6"
lang: vi
permalink: /pi/tap4-so07-08/lieu-mot-chiec-xe-hoi-dat-tien-se-re-hon-neu-tinh-lau-dai/
---

*“Dumsnålhet” và việc giảm giá đối với những xe ô tô đã qua sử dụng.*

Có một từ là *“dumsnål”* trong tiếng Thụy Điển nghĩa là “rẻ đến nỗi mà cuối cùng bạn lại còn mất nhiều tiền hơn” (dịch nguyên gốc là “ki bo đần độn”). Đây là một khái niệm đầy hấp dẫn có nhiều liên hệ với *mệnh lệnh nhất quyết* của Kant, bởi cả hai cùng đề cập về các hoạt động “thất sách”, nhưng đáng ngạc nhiên là chúng lại xuất hiện rất phổ biến trong cuộc sống thường ngày. Đó có thể là những việc như:

- Lái xe cả một chặng đường dài và tiêu tốn rất nhiều xăng nhưng chỉ để mua một sản phẩm được giảm giá rất ít.
- Lựa chọn không đi xe taxi để tiết kiệm tiền, nhưng cuối cùng lại đến một cuộc phỏng vấn việc làm muộn.
- Mua thực phẩm không lành mạnh giá rẻ, để rồi phải trả giá cho các vấn đề về sức khỏe.
- Chỉ sử dụng một lượng nhỏ kem đánh răng, nhưng phải trả tiền cho một nha sĩ đắt tiền.
- Và, có lẽ, chủ đề của bài viết này, mua một chiếc xe giá rẻ.

Tôi đã luôn băn khoăn rằng phải chăng trên thực tế mua một chiếc xe giá rẻ sẽ tốn nhiều tiền hơn, và tôi cũng đã được nghe nhiều người bàn luận về vấn đề này.

Chi phí cho một chiếc xe hơi tốn bao nhiêu tiền là một câu hỏi phức tạp và liên quan đến nhiều yếu tố như giá nhiên liệu, các phụ tùng thay thế, cơ khí và giá mất đi theo thời gian. Trong bài viết này, tôi sẽ chỉ quan tâm đến yếu tố cuối cùng, giá mất đi.

## Giá mất đi

Ở Thụy Điển, việc bán lại xe của mình sau một vài năm là rất phổ biến, điều này làm cho giá thực sự của chiếc xe có lẽ được mô tả tốt nhất bởi $$(\text{giá mua} - \text{giá bán}) / \text{thời gian sở hữu chiếc xe}$$. Nói chung thường ngầm hiểu rằng những chiếc xe đắt tiền thì chắc hẳn sẽ có chất lượng và giữ giá tốt hơn so với các xe rẻ hơn, vậy sự chênh lệch là bao nhiêu?

### Tập dữ liệu

Để nghiên cứu vấn đề này, tôi đã quyết định sử dụng dữ liệu của trang web công khai về xe hơi Thụy Điển `bilpriser.se` (`carprices.se`). Đây là một trang web chủ yếu được mọi người sử dụng để định giá chiếc xe của họ hoặc một chiếc xe họ đang tìm mua. Số liệu thống kê dựa theo công ty Kvarndammens sở hữu các dữ liệu về mua–bán xe. Các con số về giá cả được tính theo đơn vị nghìn kronar Thụy Điển, và tại thời điểm thực hiện nghiên cứu, việc chuyển đổi sang đồng đô la là rất dễ dàng ($$10\text{ kr} = \\$1$$). Còn tỷ giá từ kr sang euro là $$10\text{ kr} = 0{,}93\text{ eu}$$.

Các điểm dữ liệu biểu diễn chi phí khấu hao trung bình của một số mẫu xe nhất định.

### Quan sát dữ liệu

Hãy vẽ biểu đồ biểu diễn giá mất đi sau 10 năm.

![Giá mất đi sau 10 năm so với chi phí ban đầu và hồi quy tuyến tính](/public/pi/tap4-so07-08/figures/fig01_depreciation_scatter.svg)

Nếu chỉ nhìn thoáng qua, dường như xuất hiện một mối quan hệ tuyến tính giữa chi phí ban đầu và giá mất đi. Nhưng để chắc chắn, ta hãy cùng thử kiểm tra một vài biến hồi quy độc lập từ thư viện Scikit Learn (Hồi quy tuyến tính, Hồi quy đa thức bậc 2, 3 và 6, Biến hồi quy độc lập Random Forest (rừng ngẫu nhiên)).

Để đánh giá các mô hình khác nhau, chúng ta sẽ sử dụng trị số $$R^2$$. Trị số $$R^2$$ cho phép ta so sánh mô hình của chúng ta với một mô hình đơn giản hơn rất nhiều: Một đường nằm ngang tại giá trị trung bình của tất cả các điểm dữ liệu.

Chia dữ liệu thành hai tập (rất nhiều lần): một tập huấn luyện (*training set*) và một tập thử nghiệm (*test set*) và tính giá trị $$R^2$$ cho ra kết quả:

- Hồi quy tuyến tính: $$0{,}824$$
- Hồi quy đa thức bậc 2: $$0{,}816$$
- Hồi quy đa thức bậc 3: $$0{,}812$$
- Hồi quy đa thức bậc 6: $$-8{,}27$$
- Biến hồi quy độc lập Random Forest: $$0{,}784$$

Ta thấy hồi quy tuyến tính là mô hình chính xác nhất đối với dữ liệu này. Dựa vào mô hình, ta có mối quan hệ sau:

$$\text{giá mất đi} = 0{,}61 \times \text{giá ban đầu} + 33{,}6.$$

Điều này có thể được diễn giải là: Sau 10 năm, giá của tất cả các xe đều giảm đi là: $$33{,}6$$ nghìn kr $$+ 61\%$$ giá ban đầu của nó. Nghĩa là, tính trung bình, việc sở hữu một chiếc xe đắt tiền tốn nhiều hơn một chiếc xe rẻ hơn. Điều này không đồng nghĩa với việc sở hữu chiếc xe giá rẻ nói chung tốn ít tiền hơn chiếc xe đắt tiền, đây chỉ là một xu hướng chung mà thôi. Đánh giá này cũng được kiểm chứng bằng cách xem xét hệ số tương correlation (hệ số tương quan) giữa chi phí và giá mất đi, là dương $$92{,}5\%$$:

| | giá ban đầu | giá mất đi |
| :--- | ---: | ---: |
| **giá ban đầu** | 1.000000 | 0.925453 |
| **giá mất đi** | 0.925453 | 1.000000 |

Đường thẳng hồi quy cho 5 năm và 2 năm là:

$$\begin{aligned}
\text{mất đi}_5 &= 0{,}41 \times \text{ban đầu} + 7{,}9 \\
\text{mất đi}_2 &= 0{,}54 \times \text{ban đầu} + 23{,}8.
\end{aligned}$$

### So sánh các chiếc xe ở các độ tuổi khác nhau

Phần trước, chúng ta đã nhìn qua giá mất đi của những chiếc xe đời mới. Vậy nếu chúng ta so sánh những chiếc xe ở những độ tuổi khác nhau thì sao?

Thật khó nhìn trong biểu đồ phân tán 3D này, chúng ta sẽ cùng thực hiện một số hồi quy và biểu diễn kết quả. Mô hình hồi quy phù hợp nhất trong trường hợp này là hồi quy đa thức bậc 3, với một trị số $$R^2$$ là $$0{,}865$$.

Giống như trước đó, xu hướng chung là các xe càng đắt tiền thì càng mất giá nhiều, tuy nhiên, cũng có thể nhìn thấy một dấu hiệu của sự gia tăng về phía các xe cũ hơn trong phân khúc xe giá rẻ và các xe mới hơn trong phân khúc xe đắt tiền. Để có một cái nhìn toàn cảnh hơn, chúng ta sẽ vẽ các đường đồng mức của phần trên (các đường thẳng của các giá mất đi liên tục).

Như ta thấy, một chiếc xe mới trị giá khoảng $$180.000\text{ kr}$$ có giá mất đi bằng một chiếc xe 5 năm tuổi có giá khoảng $$170.000\text{ kr}$$. Điều này cho thấy rằng một chiếc có tuổi đời 5 năm có giá khoảng $$175.000\text{ kr}$$ có giá mất đi cao hơn so với một chiếc xe mới trị giá $$180.000\text{ kr}$$. Như vậy, quả thực có lẽ hơi *“dumsnål”* nếu quyết định mua chiếc xe $$175.000\text{ kr}$$ trong tình huống này. Tuy nhiên, mối tương quan này lại đảo ngược khi xét các mẫu xe đắt tiền hơn.

## Kết luận

Khi chỉ so sánh những chiếc xe mới với nhau, thì thực chất không hề *“dumsnål”* khi lựa chọn mua một chiếc xe giá rẻ, vì thực tế thì nó rẻ hơn. Tuy nhiên, do các chi phí cố định, giá mất đi tương đối của một chiếc xe đắt tiền thực tế ít hơn. Vì vậy, nếu việc bỏ ra số tiền gấp đôi cho một chiếc xe hơi mà đem lại cho bạn gấp đôi về tiện nghi và các tính năng khác thì mua một chiếc xe đắt hơn thực ra lại là hời hơn. Tất nhiên điều này tuân theo đường cong $$(0{,}61x + 33{,}6)/x$$ trên mô hình hồi quy tuyến tính.

![Tỷ lệ mất giá theo giá ban đầu và chi phí mất đi theo phần trăm hàng năm](/public/pi/tap4-so07-08/figures/fig02_relative_depreciation.svg)

Đối với những xe đã qua sử dụng và so sánh các xe ở các độ tuổi khác nhau, thực tế xuất hiện nhiều trường hợp cho thấy việc mua những xe giá rẻ hơn về lâu dài lại tốn nhiều tiền hơn, trong khi hiệu quả rất nhỏ.

## Bổ sung thêm: một số quan sát khác về các dữ liệu

### Chi phí mất đi trung bình hàng năm

Có thể thấy việc mua một chiếc xe 1 năm tuổi đời và bán lại nó chỉ sau một vài năm là có lợi nhất. Thú vị là, chiếc xe càng cũ thì chi phí mất đi càng biến động nhiều hơn giữa các mẫu xe khác nhau.

### Chi phí khấu hao của từng hãng xe

| hãng xe | giá ban đầu | tỷ lệ mất giá | giá mất đi | giá mất đi tuyệt đối chuẩn |
| :--- | ---: | ---: | ---: | ---: |
| BMW | 403.966667 | 0.380255 | 156.466667 | -18.581260 |
| VW | 201.740000 | 0.411610 | 79.160000 | -12.194410 |
| Mercedes | 329.533333 | 0.420376 | 138.633333 | -5.609618 |
| Honda | 234.840000 | 0.426095 | 100.160000 | -4.893174 |
| Volvo | 285.500000 | 0.423754 | 123.333333 | -2.685985 |
| Toyota | 250.640000 | 0.435130 | 110.840000 | -0.752161 |
| Peugeot | 174.933333 | 0.465258 | 80.016667 | -0.243538 |
| Audi | 319.766667 | 0.422849 | 139.966667 | -0.234253 |
| Hyundai | 213.700000 | 0.472977 | 101.316667 | 5.012492 |
| Ford | 175.800000 | 0.531380 | 91.400000 | 10.781117 |
| Citroen | 228.640000 | 0.520084 | 121.660000 | 19.214144 |

Một số thương hiệu xe hơi có thể giữ giá tốt hơn. Phân loại theo “Giá mất đi tuyệt đối chuẩn” được chuẩn hóa theo đường thẳng hồi quy tuyến tính.

Tôi nghĩ rằng điều quan trọng cần lưu ý là mức giá mất đi không thực sự phản ánh được chất lượng của phương tiện, mà là cách tiếp nhận về chất lượng của người sử dụng.

### Giá mất đi theo từng nước

Bảng dưới đây nói về thị trường Thụy Điển, các xe của Đức được xem như có chất lượng tốt/sang, và các xe Nhật Bản hay Thụy Điển được xem như đáng tin cậy, vì thế kết quả không hề ngạc nhiên.

| quốc gia | giá ban đầu | tỷ lệ mất giá | giá mất đi | giá mất đi tuyệt đối chuẩn |
| :--- | ---: | ---: | ---: | ---: |
| Germany | 313.751667 | 0.408773 | 128.556667 | -9.154885 |
| Japan | 242.740000 | 0.430613 | 105.500000 | -2.822668 |
| Sweden | 285.500000 | 0.423754 | 123.333333 | -2.685985 |
| Korea | 213.700000 | 0.472977 | 101.316667 | 5.012492 |
| France | 201.736667 | 0.492671 | 100.838333 | 9.485303 |
| USA | 175.800000 | 0.531380 | 91.400000 | 10.781117 |

Điều này kết thúc cho bài phân tích của chúng ta về giá mất đi của xe hơi.

---
*Nguồn gốc:* `https://towardsdatascience.com/`
*Người dịch:* Lớp K67 Khoa Toán – Tin, trường Đại học Sư phạm Hà Nội.
