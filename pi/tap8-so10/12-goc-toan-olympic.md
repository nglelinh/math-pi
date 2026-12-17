---
layout: pi_article
issue_slug: "tap8-so10"
section: "Các kỳ thi Toán"
title: "Góc toán Olympic"
pages: "53–54"
lang: vi
permalink: /pi/tap8-so10/goc-toan-olympic/
---

Trong phần đầu chuyên mục, chúng tôi sẽ trình bày với các bạn lời giải các bài toán trong kỳ thi toán Sao chổi Tím (*Purple Comet*) cấp THCS năm 2024 đăng trong số báo 6/2024.

**OC73.** Cho hình chữ nhật $$ABCD$$ có $$AB = 20$$ và $$AD = 19$$. Điểm $$E$$ nằm trên cạnh $$AD$$ với $$AE = 4$$. Giả sử đường tròn nội tiếp tam giác $$CDE$$ tiếp xúc với $$CE$$ tại $$F$$. Đường tròn tiếp xúc với $$AB, BC$$ và đồng thời tiếp xúc với $$CE$$ tại $$G$$. Khoảng cách $$FG$$ có thể viết được dưới dạng $$\frac{m}{n}$$, trong đó $$m$$ và $$n$$ là các số nguyên dương nguyên tố cùng nhau. Tìm $$m + n$$.

![Hình vẽ bài OC73](/public/pi/tap8-so10/figures/fig15-oc73-hinh-chu-nhat.svg)

*Lời giải.* Gọi $$H$$ là giao điểm của $$CE$$ và $$AB$$.

Ta dễ nhận thấy các tam giác vuông $$CDE, HAE, HBC$$ đôi một đồng dạng với nhau. Tam giác $$CDE$$ có tỷ lệ các cạnh $$DE : CD : EC$$ là $$3 : 4 : 5$$. Từ đó ta tính được

$$CE = 25, \quad AH = \frac{16}{3}, \quad EH = \frac{20}{3}.$$

Xét đường tròn nội tiếp tam giác $$CDE$$ ta có

$$CF = \frac{CD + CE - DE}{2} = 15.$$

Xét đường tròn nội tiếp tam giác $$BCH$$ ta có

$$CG = \frac{CH + BC - BH}{2} = \frac{38}{3}.$$

Như vậy khoảng cách cần tìm là $$FG = CF - CG = \frac{7}{3}$$. Tổng cần tìm là $$7 + 3 = 10$$.

**OC74.** Tìm số cặp có thứ tự $$(A, B)$$ gồm $$2$$ tập hợp $$A \subseteq B \subseteq \{1, 2, 3, 4, 5, 6\}$$ thỏa mãn số phần tử của tập $$A$$ cộng với số phần tử của tập hợp $$B$$ là chẵn.

*Lời giải.* Để chọn một cặp có thứ tự $$(A, B)$$ thỏa mãn

$$A \subseteq B \subseteq \{1, 2, 3, 4, 5, 6\},$$

ta xem xét các lựa chọn cho một phần tử của $$\{1, 2, 3, 4, 5, 6\}$$. Mỗi phần tử có thể có $$3$$ khả năng:

- Nằm trong cả $$A$$ và $$B$$;
- Chỉ nằm trong $$B$$ mà không nằm trong $$A$$;
- Không nằm trong cả $$A$$ lẫn $$B$$.

Như vậy có tất cả $$3^6 = 729$$ cặp có thứ tự $$(A, B)$$. Đối với mỗi tập con $$A$$, số lượng tập $$B$$ chứa nó có chẵn phần tử và lẻ phần tử là bằng nhau ngoại trừ một trường hợp $$A = B = \{1, 2, 3, 4, 5, 6\}$$. Do đó, phải có $$\dfrac{729 - 1}{2} + 1 = 365$$ cặp có thứ tự mà trong đó số phần tử của tập $$A$$ cộng với số phần tử của tập $$B$$ là chẵn.

**OC75.** Một đường ống dài $$25$$ mét nối hai hồ chứa được tạo thành từ các đoạn $$2$$ mét và $$3$$ mét xen kẽ nhau: $$2, 3, 2, 3, 2, 3, 2, 3, 2, 3$$. Giả sử ba trong số mười đoạn này được chọn ngẫu nhiên và bỏ ra khỏi đường ống. Khi đó có các số nguyên dương $$m$$ và $$n$$ nguyên tố cùng nhau, sao cho $$\frac{m}{n}$$ là xác suất để ba đoạn đó có thể được lắp lại vào đường ống sao cho không có đoạn nào trong ba đoạn được lắp vào vị trí ban đầu và không có đoạn nào trong số bảy đoạn ống còn lại phải di chuyển. Các đoạn $$2$$ mét và $$3$$ mét không nhất thiết phải xếp xen kẽ trong cách bố trí mới. Tìm $$m + n$$.

*Lời giải.* Nếu không có đoạn nào trong ba đoạn bị bỏ ra nằm cạnh nhau, khi đó để lắp lại ba đoạn đó sao cho không có đoạn nào ở vị trí ban đầu, thì cả ba đoạn phải có cùng độ dài.

Nếu có hai đoạn nằm cạnh nhau và đoạn thứ ba thì không, khi đó hai đoạn nằm cạnh nhau luôn có độ dài khác nhau và một trong số chúng có cùng độ dài với đoạn không nằm cạnh nhau. Do đó, hai đoạn có độ dài bằng nhau có thể đổi chỗ cho nhau, và sau đó hai đoạn nằm cạnh nhau cũng có thể đổi chỗ cho nhau sao cho không có đoạn nào trong ba đoạn nằm ở vị trí ban đầu.

Trường hợp cuối cùng, nếu cả ba đoạn bị bỏ ra đều nằm cạnh nhau, ta có thể hoán vị vòng quanh các đoạn đó để di chuyển mỗi đoạn đến một vị trí mới. Do đó, cách duy nhất để các đường ống không thể được lắp lại theo cách mong muốn là không có đoạn nào trong ba đoạn nằm cạnh nhau và các đoạn đó không phải tất cả đều có cùng độ dài.

Cho ba đoạn được chọn nằm ở vị trí $$a, b$$ và $$c$$ trong đó $$1 \le a < b < c \le 10$$ với $$b - a > 1$$ và $$c - b > 1$$. Khi đó $$1 \le a < b - 1 < c - 2 \le 8$$, do đó ta có $$\binom{8}{3} = 56$$ cách để chọn $$a, b$$ và $$c$$ như vậy. Trong số $$56$$ cách chọn này, có $$\binom{5}{2} = 10$$ cách để chọn ba đoạn đều dài $$2$$ mét và $$\binom{5}{2} = 10$$ cách để chọn ba đoạn đều dài $$3$$ mét. Do đó, có $$56 - 2 \times 10 = 36$$ cách để chọn ba đoạn không cạnh nhau và không cùng độ dài. Vì có $$\binom{10}{3} = 120$$ cách có xác suất như nhau để chọn ba đoạn, nên xác suất để chọn ba đoạn thỏa mãn đầu bài là

$$\frac{120 - 36}{120} = \frac{7}{10}.$$

Tổng số cần tìm là $$7 + 10 = 17$$.

---

Trong phần cuối của chuyên mục kỳ này, chúng tôi sẽ giới thiệu với bạn đọc một số bài toán chọn lọc trong kỳ thi Olympic Toán Lômônôxốp do trường Đại học Tổng hợp Quốc gia Mát-xcơ-va mang tên Lômônôxốp tổ chức. Các bài toán sau dành cho học sinh khối lớp 9.

**OC82.** Giả sử $$m$$ và $$n$$ là các số nguyên phân biệt sao cho các số $$\left(\frac{1}{m} - 2\right)$$ và $$\left(\frac{1}{n} - 2\right)$$ là nghiệm của phương trình bậc hai $$x^2 + ax + b = 0$$ với các hệ số $$a, b$$ nguyên. Tìm tất cả các giá trị có thể của biểu thức $$a + b$$.

**OC83.** Có $$5$$ bạn nữ, $$3$$ bạn nam và một giáo viên ngồi xem phim. Tất cả được ngồi ở một hàng ghế với số ghế được đánh số từ $$1$$ đến $$10$$. Do các bạn nữ thường nói chuyện với nhau, giáo viên quyết định rằng giữa hai bạn nữ bất kỳ phải có ít nhất một ghế trống, hoặc ghế do bạn nam hoặc giáo viên ngồi. Hỏi có bao nhiêu cách ngồi khác nhau? *(Hai cách ngồi là khác nhau nếu có ít nhất một người trong nhóm ngồi ở các ghế số khác nhau trong mỗi cách.)*

**OC84.** Một trường đua xe gồm ba cung đường hình tròn, đôi một tiếp xúc nhau như hình vẽ. Ô tô tại mỗi tiếp điểm đều có thể tiếp tục đi dọc theo bất kỳ tuyến đường nào trong hai tuyến đường có thể, nhưng không được phép quay đầu $$180^\circ$$. Một xe ô tô di chuyển với tốc độ riêng trên mỗi cung đường hình tròn sao cho:

- Quãng đường nửa đường tròn đường kính $$AB$$ dài $$15\text{ km}$$ đi trong $$7$$ phút;
- Quãng đường nửa đường tròn đường kính $$BC$$ dài $$25\text{ km}$$ đi trong $$11$$ phút;
- Quãng đường nửa đường tròn đường kính $$AC$$ đi trong $$7$$ phút.

Biết rằng xe xuất phát từ điểm $$A$$ và sau $$1$$ giờ $$25$$ phút dừng lại tại điểm $$A$$. Hỏi xe đã đi được bao nhiêu km?

![Hình vẽ bài OC84](/public/pi/tap8-so10/figures/fig16-oc84-truong-dua-xe.svg)
