---
layout: pi_article
issue_slug: "tap2-so06"
volume: 2
issue: 6
year: 2018
slug: "loi-giai-tu-tren-troi-roi-xuong-phan-1"
section: "Giải toán cùng bạn"
title: "Lời giải từ trên trời rơi xuống? (Phần 1)"
author: "Lê Huy"
pages: "23-26"
lang: vi
permalink: /pi/tap2-so06/loi-giai-tu-tren-troi-roi-xuong-phan-1/
---

*Lê Huy*

Khi đọc lời giải các bài toán khó (thường là các bài toán thi Olympic), không ít khi ta gặp phải tình huống là ngay từ đầu lời giải, tác giả đưa ra một định nghĩa, một đặt ẩn phụ, một đẳng thức hoặc bất đẳng thức trung gian, một dãy số, một hàm số... không rõ từ đâu mà có; cứ như “từ trên trời rơi xuống”, nhưng rồi dựa vào đó bài toán được giải quyết một cách hết sức gọn gàng. Các nhà sư phạm thường gọi đó là những “lời giải thiếu tự nhiên” hay “lời giải áp đặt”.

Tuy nhiên, trên thực tế thì những định nghĩa, dãy số, hàm số... “từ trên trời rơi xuống” ấy hiếm khi nào thực sự rơi từ trên trời xuống mà là kết quả của cả một quá trình suy nghĩ tìm tòi lời giải, được thực hiện với một số kỹ năng thông thường mà bất kỳ người học toán bình thường nào cũng có thể làm chủ được nếu biết chú ý luyện tập. Trong bài viết nhỏ này, chúng tôi muốn đề cập tới một phần của quá trình tìm tòi lời giải đó thông qua việc phân tích lời giải của một số bài toán cụ thể.

## Bài toán 1 (Romania 1978)

*Chứng minh rằng tồn tại hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thoả mãn điều kiện*

$$f(f(n)) = n^2 \quad \text{với mọi } n \in \mathbb{N}^*.$$

Trước hết ta hãy xem một lời giải sau đây:

### Lời giải

Ta gọi một số nguyên dương là *số chính phương* nếu nó là bình phương của một số nguyên dương khác. Giả sử $$n_1 < n_2 < \dots < n_k < \dots$$ là dãy tất cả các số nguyên dương không phải là số chính phương. Khi đó, mọi số nguyên dương $$n$$ đều được biểu diễn một cách duy nhất dưới dạng

$$n = (n_k)^{2^m} \quad \text{với } k \in \mathbb{N}^*, m \in \mathbb{N}.$$

Đặt $$n_{k,m} = (n_k)^{2^m}$$. Ta xác định hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ như sau:

$$f(n_{k,m}) = \begin{cases} n_{k+1,m} & \text{nếu } k \text{ lẻ}, \\ n_{k-1,m+1} & \text{nếu } k \text{ chẵn}. \end{cases}$$

Với định nghĩa hàm số $$f$$ như trên, ta có:
- Nếu $$k$$ lẻ thì $$k + 1$$ chẵn, nên

$$f(f(n_{k,m})) = f(n_{k+1,m}) = n_{k,m+1} = (n_k)^{2^{m+1}} = \left((n_k)^{2^m}\right)^2 = (n_{k,m})^2.$$

- Nếu $$k$$ chẵn thì $$k - 1$$ lẻ, nên

$$f(f(n_{k,m})) = f(n_{k-1,m+1}) = n_{k,m+1} = (n_{k,m})^2.$$

Như vậy, với mọi số nguyên dương $$n$$, ta đều có $$f(f(n)) = n^2$$. Vậy hàm số $$f$$ định nghĩa như trên là hàm số cần tìm. $$\square$$

---

Thoạt nhìn, cách định nghĩa hàm số $$f$$ như trên quả thật là “từ trên trời rơi xuống”. Nhưng trên thực tế thì sao?

Hãy đặt mình vào vị trí của người đầu tiên tìm cách giải bài toán này. Yêu cầu bài toán là **chứng minh sự tồn tại** của một hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thoả mãn $$f(f(n)) = n^2$$ với mọi $$n \in \mathbb{N}^*$$. Không có cách nào tốt hơn để chứng minh sự tồn tại đó bằng việc **chỉ ra** một hàm số như vậy. Nhưng bằng cách nào để có thể nghĩ ra hàm số $$f$$ trên?

Để tìm câu trả lời, bước tự nhiên đầu tiên là ta thử giả sử hàm số $$f$$ như vậy **đã tồn tại** rồi, và thử tìm hiểu xem nó phải có những tính chất gì. (Tất nhiên, biết đâu nhờ đó lại tìm được tất cả các hàm số thoả mãn điều kiện đề bài thì sao?!).

Nếu $$f(f(n)) = n^2$$ với mọi $$n \in \mathbb{N}^*$$, thì trước hết ta có:

$$f(n^2) = f(f(f(n))) = (f(n))^2 \quad \text{với mọi } n \in \mathbb{N}^*. \tag{1}$$

Tức là giá trị của $$f$$ tại $$n^2$$ được xác định hoàn toàn bởi giá trị của $$f$$ tại $$n$$. Áp dụng liên tiếp (1), ta có:

$$f\left(n^{2^k}\right) = (f(n))^{2^k} \quad \text{với mọi } k \in \mathbb{N}. \tag{2}$$

Điều này gợi ý cho ta rằng ta chỉ cần xác định giá trị của $$f$$ tại các số $$n$$ *không là số chính phương*, khi đó giá trị của $$f$$ tại mọi số nguyên dương khác sẽ tự động được xác định bởi (2). Hơn thế nữa, một điều tuyệt vời xảy ra là: nếu $$f$$ được xác định bởi (2) và thoả mãn $$f(f(n)) = n^2$$ với mọi $$n$$ *không là số chính phương* thì ta cũng sẽ có $$f(f(n)) = n^2$$ với **mọi** số nguyên dương $$n$$!

Thật vậy, giả sử $$n = a^{2^k}$$ với $$a$$ không là số chính phương. Khi đó:

$$f(f(n)) = f\left(f\left(a^{2^k}\right)\right) = f\left((f(a))^{2^k}\right) = (f(f(a)))^{2^k} = \left(a^2\right)^{2^k} = \left(a^{2^k}\right)^2 = n^2.$$

Một điều tuyệt vời nữa là: mọi số nguyên dương $$n$$ đều viết được một cách duy nhất dưới dạng $$n = a^{2^k}$$ với $$a$$ là số nguyên dương không chính phương và $$k \in \mathbb{N}$$. (Điều này dễ thấy: nếu $$n = 1$$ thì $$a = 1, k = 0$$? Khoan đã! Số 1 là số chính phương $$1 = 1^2$$, nên khi nói “không là số chính phương” ở đây ta phải cẩn thận với số 1!).

Hãy kiểm tra lại trường hợp $$n = 1$$! Nếu $$f(f(1)) = 1^2 = 1$$, ta có thể chọn ngay $$f(1) = 1$$. Với $$n > 1$$, bằng cách khai căn bậc hai liên tiếp cho đến khi không khai căn nguyên được nữa, mọi số nguyên dương $$n > 1$$ đều viết được duy nhất dưới dạng $$n = a^{2^k}$$ với $$a > 1$$ không là số chính phương và $$k \in \mathbb{N}$$.

*(Chú ý: trong lời giải mẫu ở trên, $$n_1 = 2, n_2 = 3, n_3 = 5, \dots$$ là các số không chính phương lớn hơn 1; còn với $$n = 1$$ thì phải định nghĩa riêng $$f(1) = 1$$, vì $$1 = 1^2$$ nên $$1$$ là số chính phương và $$f(f(1)) = 1$$ khi đặt $$f(1) = 1$$.)*

Bây giờ, gọi $$\overline{\mathrm{CP}}$$ là tập hợp tất cả các số nguyên dương lớn hơn 1 và không là số chính phương. Ta cần tìm cách xác định $$f(a)$$ với mỗi $$a \in \overline{\mathrm{CP}}$$ sao cho $$f(f(a)) = a^2$$.

Nhận xét quan trọng nhất: Nếu $$m \in \overline{\mathrm{CP}}$$ và ta gán $$f(m) = n$$ với $$n$$ cũng thuộc $$\overline{\mathrm{CP}}$$, thì theo (1) và điều kiện $$f(f(m)) = m^2$$, ta buộc phải có:

$$f(n) = f(f(m)) = m^2.$$

Khi đó, $$f(f(n)) = f(m^2) = (f(m))^2 = n^2$$ — tự động thoả mãn luôn!

Điều đó có nghĩa là: chỉ cần **phân hoạch** tập vô hạn đếm được $$\overline{\mathrm{CP}}$$ thành từng cặp rời nhau $$\{m_i, n_i\}$$ (với $$i = 1, 2, 3, \dots$$) và đặt

$$f(m_i) = n_i, \qquad f(n_i) = m_i^2,$$

rồi mở rộng ra toàn bộ $$\mathbb{N}^*$$ bằng công thức $$f\left(a^{2^k}\right) = (f(a))^{2^k}$$ và $$f(1) = 1$$, thì hàm số $$f$$ thu được chắc chắn thoả mãn $$f(f(n)) = n^2$$ với mọi $$n \in \mathbb{N}^*$$!

Và cách phân hoạch đơn giản nhất tập $$\overline{\mathrm{CP}} = \{n_1, n_2, n_3, n_4, \dots\}$$ thành các cặp rời nhau chính là ghép từng cặp liên tiếp: $$\{n_1, n_2\}, \{n_3, n_4\}, \dots$$, tức là $$f(n_k) = n_{k+1}$$ nếu $$k$$ lẻ và $$f(n_k) = n_{k-1}^2$$ nếu $$k$$ chẵn. Đó chính là lời giải “từ trên trời rơi xuống” mà ta đã thấy ở đầu bài!

*(Ghi chú vui: Để ghép cặp được hết tất cả phần tử của một tập hợp thì số phần tử phải là số chẵn. Tập $$\overline{\mathrm{CP}}$$ có vô hạn phần tử nên có thể hiểu vui rằng “vô cùng là một số chẵn” — nói chính xác là vô hạn đếm được!)*

## Bài toán 2 (Tìm tất cả các hàm số)

Từ phân tích trên, một câu hỏi tự nhiên được đặt ra: *Có thể tìm **tất cả** các hàm số $$f : \mathbb{N}^* \to \mathbb{N}^*$$ thoả mãn $$f(f(n)) = n^2$$ với mọi $$n \in \mathbb{N}^*$$ hay không?*

*(Bài toán này xin dành lại cho bạn đọc tiếp tục khám phá trong phần sau!)*
