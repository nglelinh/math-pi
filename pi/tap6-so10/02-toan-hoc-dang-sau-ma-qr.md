---
layout: pi_article
issue_slug: "tap6-so10"
volume: 6
issue: "10"
year: 2022
slug: "toan-hoc-dang-sau-ma-qr"
section: "Toán học và Cuộc sống"
title: "Toán học đằng sau mã QR"
author: "Nguyễn Hoàng Vũ"
pages: "4–11"
lang: vi
permalink: /pi/tap6-so10/toan-hoc-dang-sau-ma-qr/
---

Mã QR đã trở nên rất quen thuộc trong đời sống hàng ngày, mang lại sự tiện lợi lớn cho thanh toán và trao đổi thông tin. Trong bài viết này, chúng ta cùng tìm hiểu vai trò của toán học — từ mã phát hiện lỗi, mã Hamming đến trường hữu hạn Galois và mã Reed–Solomon — đằng sau những ô vuông đen trắng tưởng chừng đơn giản ấy.

## 1. Mã sửa lỗi và sự ra đời của mã Reed–Solomon

Khi truyền thông tin, tín hiệu nhị phân có thể bị nhiễu (bit $$0$$ biến thành $$1$$ hoặc ngược lại). Để kiểm tra tính đúng đắn, người ta dùng **mã phát hiện lỗi**, chẳng hạn mã số tạp chí ISSN của *Pi* là `2525-2437`. Ta nhân $$7$$ chữ số đầu với trọng số từ $$8$$ đến $$2$$:

$$2\cdot 8 + 5\cdot 7 + 2\cdot 6 + 5\cdot 5 + 2\cdot 4 + 4\cdot 3 + 3\cdot 2 = 114.$$

Chia $$114$$ cho số nguyên tố $$11$$ được dư $$4$$; lấy $$11 - 4 = 7$$ chính là chữ số kiểm tra cuối cùng.

Để không chỉ phát hiện mà còn **tự sửa lỗi**, năm 1950 Richard Hamming đề xuất **mã Hamming**. Nếu biểu diễn các từ mã $$n$$ bit dưới dạng đỉnh của hình lập phương $$n$$ chiều, **khoảng cách Hamming** giữa hai từ mã là số vị trí bit khác nhau. Với mã $$3$$ bit, nếu chọn hai đỉnh đối diện `000` và `111` (khoảng cách bằng $$3$$), ta sửa được tối đa $$1$$ bit lỗi. Với mã Hamming $$(7, 4)$$, ta dùng $$3$$ bit kiểm tra chẵn lẻ để mã hóa $$4$$ bit dữ liệu ($$16$$ từ mã độ dài $$7$$ bit), cho phép xác định chính xác vị trí bit sai qua ma trận kiểm tra.

![Khoảng cách Hamming 3 bit và ô vuông định vị mã QR](/public/pi/tap6-so10/figures/hinh-01-ma-qr-hamming.svg)

Năm 1960, Irving Reed và Gustave Solomon công bố **mã Reed–Solomon**, sử dụng đa thức trên trường hữu hạn **Galois** $$GF(2^n)$$. Mã Reed–Solomon có khả năng sửa lỗi chùm (*burst errors*) vượt trội và hiệu suất truyền cao hơn hẳn.

## 2. Mã QR

Mã QR (*Quick Response*) được kỹ sư Nhật Bản Masahiro Hara (công ty Denso Wave) thiết kế năm 1994 nhằm thay thế mã vạch 1 chiều (vốn chỉ lưu được khoảng $$20$$ ký tự).

- **Ô vuông định vị ở 3 góc**: Nhóm của Masahiro phát hiện tỷ lệ các dải đen/trắng `1 : 1 : 3 : 1 : 1` theo mọi góc quét là ít xuất hiện nhất trên văn bản và bao bì thực tế, giúp máy quét định vị tức thì vùng mã QR.
- **Sửa lỗi bằng mã Reed–Solomon**: Dữ liệu và thông tin sửa lỗi được mã hóa thành các bit đen ($$1$$) và trắng ($$0$$). Nhờ mã Reed–Solomon, ngay cả khi mã QR bị bẩn hoặc rách một phần (tới khoảng $$7\%$$–$$30\%$$ tùy mức sửa lỗi), máy quét vẫn khôi phục chính xác dữ liệu gốc.

## 3. Một số ứng dụng khác của mã Reed–Solomon

Ngoài mã QR, mã Reed–Solomon còn được ứng dụng rộng rãi trong:
- Đĩa quang CD, DVD, Blu-ray.
- Truyền tin không gian của NASA (tàu thăm dò *Voyager 1*).
- Hệ thống lưu trữ dữ liệu **RAID 6** trên nhiều ổ cứng để khôi phục dữ liệu khi có ổ bị hỏng.

## Phụ lục: Trường Galois và mã Reed–Solomon

Trên trường hữu hạn $$GF(2^n)$$, phép cộng hai đa thức thực hiện theo modulo $$2$$ (không có nhớ, tức $$1 + 1 = 0$$), còn phép nhân thực hiện theo modulo một đa thức đặc trưng bất khả quy bậc $$n$$ (ví dụ $$x^3 + x^2 + 1$$ cho $$GF(2^3)$$).

Trong mã Reed–Solomon, gói gồm $$k$$ phần tử $$(m_0, m_1, \dots, m_{k-1}) \in GF(2^n)^k$$ được xem là hệ số của đa thức

$$P(x) = m_0 + m_1 x + \dots + m_{k-1} x^{k-1}.$$

Từ mã gửi đi là bộ giá trị $$(P(0), P(\alpha), P(\alpha^2), \dots, P(\alpha^{n-1}))$$ với $$\alpha$$ là phần tử sinh của $$GF(2^n)$$. Khi nhận được $$n$$ giá trị (trong đó có tối đa $$t$$ giá trị bị lỗi), nếu $$\binom{n - t}{k} > \binom{t + k - 1}{k}$$ thì phép biểu quyết đa số cho phép khôi phục chính xác đa thức $$P(x)$$ ban đầu; số lỗi sửa được tối đa là $$\left\lfloor \frac{q - k + 1}{2} \right\rfloor$$ (hay $$\left\lfloor \frac{n - k}{2} \right\rfloor$$ theo độ dài khối).

---

### Tài liệu tham khảo

1. C. Akras (2017), *The evolution and emergence of QR code*, Cambridge Scholars Publishing.
2. I. S. Reed, G. Solomon (1960), *Polynomial Codes Over Certain Finite Fields*, SIAM J. Appl. Math., 8(2), 300–304.
3. S. B. Wicker, V. K. Bhargava (1994), *Reed–Solomon codes and their applications*, IEEE.
