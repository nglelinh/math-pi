---
layout: pi_article
issue_slug: "tap8-so06"
section: "Toán của Bi"
title: "Phép dời hình và công thức tính diện tích — Phần IV: Phép dời hình (tiếp theo)"
author: "Ngô Văn Minh, Phan Ngọc Minh và Nguyễn Thị Nhung"
pages: "10–14"
lang: vi
permalink: /pi/tap8-so06/phep-doi-hinh-va-cong-thuc-tinh-dien-tich-phan-iv/
---

## 4. Phép tịnh tiến

### Mô tả phép tịnh tiến

Phép dời hình cuối cùng được giới thiệu trong loạt bài viết này là **phép tịnh tiến**. Khi gạt hình $$ABCD$$ sang bên phải $$7$$ đơn vị ta được hình $$MNPQ$$, rồi đẩy tiếp hình $$MNPQ$$ lên trên $$4$$ đơn vị ta được hình $$A'B'C'D'$$. Khi đó, ta nói hình $$ABCD$$ được **tịnh tiến** thành hình $$A'B'C'D'$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig06-trans-quad.svg" alt="Phép tịnh tiến hình ABCD sang phải 7 đơn vị và lên trên 4 đơn vị" loading="lazy"/>
  <figcaption>Minh họa phép tịnh tiến tứ giác \(ABCD\) sang phải 7 đơn vị rồi lên trên 4 đơn vị.</figcaption>
</figure>

Như vậy, một hình $$A$$ được gọi là tịnh tiến đến hình $$A'$$ nếu $$A'$$ có được từ $$A$$ bằng cách gạt sang trái/phải một số đơn vị và đẩy lên/xuống một số đơn vị.

### Biểu diễn phép tịnh tiến

**Ví dụ 4.1.** Một hình bình hành được di chuyển từ góc trên bên trái xuống góc dưới bên phải bằng cách gạt mỗi điểm sang phải $$3$$ đơn vị rồi đẩy xuống dưới $$2$$ đơn vị.

**Ví dụ 4.2.** Hãy mô tả phép tịnh tiến biến tam giác $$ABC$$ thành tam giác $$A'B'C'$$ ở hình vẽ sau.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig07-trans-tri.svg" alt="Phép tịnh tiến tam giác ABC thành tam giác A'B'C'" loading="lazy"/>
  <figcaption>Phép tịnh tiến biến tam giác \(ABC\) thành tam giác \(A'B'C'\): sang phải 5 đơn vị, lên trên 2 đơn vị.</figcaption>
</figure>

*Lời giải.* Để điểm $$A$$ biến thành điểm $$A'$$ ta cần gạt $$A$$ sang bên phải $$5$$ đơn vị và đẩy lên trên $$2$$ đơn vị. Như vậy phép tịnh tiến biến tam giác $$ABC$$ thành tam giác $$A'B'C'$$ bằng cách gạt tam giác $$ABC$$ sang phải $$5$$ đơn vị rồi đẩy lên $$2$$ đơn vị.

Từ các ví dụ trên ta có các nhận xét:

- Việc gạt một hình sang trái/phải $$a$$ đơn vị rồi đẩy lên/xuống $$b$$ đơn vị tương đương với đẩy lên/xuống $$b$$ đơn vị rồi gạt sang trái/phải $$a$$ đơn vị. Nói cách khác, thứ tự đẩy lên/xuống và gạt trái/phải là không quan trọng.
- Việc gạt sang trái/phải $$a$$ đơn vị rồi đẩy lên/xuống $$b$$ đơn vị tương đương với việc tịnh tiến hình đó theo đường chéo của hình chữ nhật cỡ $$a \times b$$.
- Phép tịnh tiến chỉ di chuyển một hình mà không xoay, lật, hay thay đổi hình dạng cũng như kích thước của nó và do đó không làm thay đổi diện tích của hình đã cho. Mỗi điểm được di chuyển theo cùng một khoảng cách và cùng một hướng.

**Bài tập 4.1.** Mô tả phép tịnh tiến từ tam giác $$ABC$$ sang tam giác $$A'B'C'$$ trên lưới ô vuông.

**Ví dụ 4.3.** Hãy tịnh tiến hình thang $$ABCD$$ bằng cách di chuyển sang trái $$7$$ đơn vị và lên trên $$3$$ đơn vị.

*Lời giải.* Ta lần lượt gạt 4 điểm $$A, B, C, D$$ sang trái $$7$$ đơn vị rồi đẩy lên trên $$3$$ đơn vị (hoặc lên trên $$3$$ đơn vị rồi sang trái $$7$$ đơn vị) để thu được hình thang $$A'B'C'D'$$.

**Bài tập 4.2.** Hãy tịnh tiến một đa giác cho trước trên lưới ô vuông bằng cách gạt sang phải $$5$$ đơn vị và đẩy lên trên $$3$$ đơn vị.

### Liên hệ phép tịnh tiến và những phép dời hình khác

**Ví dụ 4.4.** Một hình lớn được ghép từ 9 hình nhỏ giống nhau (đánh số từ 1 đến 9), mỗi hình đều được sinh ra từ hình 1 thông qua phép tịnh tiến, phép phản xạ hoặc phép xoay:

- Xoay hình 1 một góc $$180^\circ$$ để thu được hình 2.
- Phản xạ hình 1 theo trục nằm ngang để thu được hình 3.
- Gạt hình 1 sang phải $$2$$ đơn vị rồi đẩy xuống $$2$$ đơn vị để thu được hình 4.
- Gạt hình 1 sang phải $$4$$ đơn vị rồi đẩy xuống $$2$$ đơn vị, sau đó xoay một góc $$180^\circ$$ để thu được hình 5.
- Đẩy hình 1 xuống dưới $$4$$ đơn vị để thu được hình 6.
- Đẩy hình 1 xuống dưới $$3$$ đơn vị rồi gạt sang phải $$1$$ đơn vị để thu được hình 7.
- Đẩy hình 1 xuống dưới $$4$$ đơn vị rồi gạt sang phải $$2$$ đơn vị, sau đó phản xạ theo trục thẳng đứng để thu được hình 8.
- Đẩy hình 1 xuống dưới $$4$$ đơn vị rồi gạt sang phải $$2$$ đơn vị để thu được hình 9.

**Bài tập 4.3.** Tương tự Ví dụ 4.4, hãy mô tả cách sinh ra các hình từ 2 đến 9 từ hình 1 thông qua các phép dời hình cơ bản.

Một kết quả rất thú vị là: **Khi một hình được lấy phản xạ liên tiếp qua hai đường thẳng song song thì sẽ thu được một hình là ảnh tịnh tiến của hình đã cho.**

**Ví dụ 4.5.** Cho tam giác $$ABC$$ và hai đường thẳng $$m, n$$ song song với nhau, cách nhau một khoảng $$d = 6$$ đơn vị. Thực hiện phép phản xạ lần thứ nhất qua đường thẳng $$m$$ thu được $$\triangle A_1B_1C_1$$; tiếp tục phản xạ qua đường thẳng $$n$$ thu được $$\triangle A_2B_2C_2$$. Rõ ràng nếu tịnh tiến $$\triangle ABC$$ sang bên phải $$2d = 12$$ đơn vị, ta cũng nhận được đúng $$\triangle A_2B_2C_2$$.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig08-double-refl.svg" alt="Phản xạ liên tiếp qua hai đường thẳng song song m và n tạo thành phép tịnh tiến" loading="lazy"/>
  <figcaption>Phản xạ liên tiếp qua hai đường thẳng song song \(m\) và \(n\) tương đương một phép tịnh tiến.</figcaption>
</figure>

**Bài tập 4.4.** Tìm ảnh của hình chữ nhật $$ABCD$$ qua phép phản xạ lần lượt qua hai đường thẳng $$m$$ và $$n$$ song song. Liệu có thể tìm ảnh đó trực tiếp bằng một phép tịnh tiến không?

### Ứng dụng của phép tịnh tiến trong cuộc sống

Những viên gạch trên bức tường, gạch lát trên sàn nhà hay các bậc cầu thang là những minh họa sinh động cho phép tịnh tiến. Từ những viên gạch hình chữ nhật cỡ $$1 \times 2$$, khi kết hợp phép tịnh tiến, phép phản xạ và phép xoay, ta tạo ra nhiều kiểu hoa văn tường đẹp mắt:

- **Tường xây ngang truyền thống:** các viên gạch được tịnh tiến theo hàng ngang, mỗi hàng đặt xen kẽ so với hàng bên dưới.
- **Tường xây hình xương cá:** một phần các viên gạch được xoay $$90^\circ$$ và tịnh tiến theo mẫu chữ L.
- **Tường xây hình giỏ đan:** các viên gạch sắp xếp xen kẽ giữa hàng ngang và hàng dọc.

<figure class="pi-fig">
  <img src="/public/pi/tap8-so06/figures/fig09-brick-patterns.svg" alt="Ba kiểu lát gạch tường từ phép tịnh tiến và phép quay" loading="lazy"/>
  <figcaption>Ba kiểu xếp gạch phổ biến: xây ngang truyền thống, hình xương cá và hình giỏ đan.</figcaption>
</figure>

**Bài tập 4.5.** Từ một viên gạch có hình dạng cho trước, các bạn nhỏ hãy tự sáng tạo những bức tường hoa văn của riêng mình nhé!
