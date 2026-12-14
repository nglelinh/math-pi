---
layout: pi_article
issue_slug: "tap4-so09"
volume: 4
issue: 9
year: 2020
slug: "bai-toan-hinh-hoc-100-tuoi"
section: "Quán Toán"
title: "Hai nhà toán học vừa giải quyết được một bài toán hình học 100 tuổi; Giải đáp bài Chuyện Thất hiệp mùa dịch"
author: "Caroline Delbert (dịch: Phạm Triều Dương), Hà Huy Khoái"
pages: "8–11"
lang: vi
permalink: /pi/tap4-so09/bai-toan-hinh-hoc-100-tuoi/
---

## Hai nhà toán học vừa giải quyết được một bài toán hình học 100 tuổi (Caroline Delbert — Người dịch: Phạm Triều Dương)

*(Nguồn: `https://www.popularmechanics.com/`)*

Năm 1911, nhà toán học Đức **Otto Toeplitz** đặt ra **bài toán về hình vuông nội tiếp** (*inscribed square problem*), dự đoán rằng: *"Mọi đường cong đóng đều chứa $$4$$ điểm có thể nối với nhau để tạo ra một hình vuông."* Hơn một thế kỷ trôi qua, bài toán tổng quát này vẫn chưa có lời giải trọn vẹn.

Mới đây, hai nhà toán học **Joshua Greene** và **Andrew Lobb** đã tận dụng thời gian giãn cách xã hội để giải quyết thành công một biến thể quan trọng của bài toán 100 năm tuổi này: họ chứng minh rằng **mọi đường cong kín trơn, liên tục đều chứa $$4$$ điểm tạo thành một hình chữ nhật với tỉ lệ cạnh tùy ý cho trước** (bài toán *rectangular peg problem*).

### Ý tưởng từ dải Möbius đến chai Klein trong không gian symplectic

- Cuối thập niên 1970, Herbert Vaughan nhận thấy khi xét tất cả các cặp điểm không phân biệt thứ tự $$(x, y)$$ trên một đường cong kín, tập hợp đó tạo thành một **dải Möbius**; hai cặp điểm tạo nên một hình chữ nhật tương ứng với hai đoạn thẳng có cùng trung điểm và cùng độ dài.
- Trong chứng minh mới, Greene và Lobb nhúng các đường cong kín trơn vào **không gian bốn chiều symplectic** và biểu diễn bài toán qua một **chai Klein**; theo tính chất của không gian symplectic, những chai Klein này bắt buộc phải có điểm tự chồng lấn (*self-intersection*), và khi quay trở về không gian hai chiều, điểm tự chồng lấn đó tương ứng chính xác với $$4$$ đỉnh của một hình chữ nhật thỏa mãn yêu cầu.

Công trình là minh chứng đẹp cho sức mạnh của việc kết hợp những tích lũy lý thuyết qua nhiều thế hệ với một góc nhìn hình học – tôpô mới mẻ.

---

## Giải đáp bài *Chuyện Thất hiệp mùa dịch* (Hà Huy Khoái, trang 11)

*(Xem Tạp chí Pi tập 4, số 5 tháng 5 năm 2020, trang 55)*

Gọi bảy người ở phủ Khai Phong lần lượt là *Đại hiệp, Nhị hiệp, ..., Thất hiệp*, và gọi $$N_1, N_2, \dots, N_7$$ là số người ngồi cách từng vị tương ứng đúng $$2\,\text{m}$$. Không mất tính tổng quát, giả sử:

$$N_1 \ge N_2 \ge \dots \ge N_7.$$

- Những người cách Đại hiệp $$2\,\text{m}$$ nằm trên đường tròn tâm Đại hiệp bán kính $$2\,\text{m}$$, những người cách Nhị hiệp $$2\,\text{m}$$ nằm trên đường tròn tâm Nhị hiệp bán kính $$2\,\text{m}$$. Số người trên hai đường tròn này không vượt quá $$N_1 + N_2 - 2$$ (tính cả khả năng Đại hiệp và Nhị hiệp cách nhau đúng $$2\,\text{m}$$), và tổng số người là $$7$$, suy ra:

$$N_1 + N_2 \le 9.$$

- Xét bốn người đầu tiên: không thể có cả bốn người đôi một cách nhau đúng $$2\,\text{m}$$ (vì không tồn tại tứ giác có $$4$$ cạnh và $$2$$ đường chéo đều bằng $$2\,\text{m}$$). Chọn hai hiệp khách $$i, j \in \{1, 2, 3, 4\}$$ cách nhau khác $$2\,\text{m}$$; khi đó hai người này không nằm trên hai đường tròn bán kính $$2\,\text{m}$$ của nhau, nên tương tự:

$$(N_i + N_j - 2) + 2 = N_i + N_j \le 7.$$

Vì $$N_3 + N_4$$ nhỏ nhất trong các tổng $$N_i + N_j$$ ($${1 \le i < j \le 4}$$), ta có $$N_3 + N_4 \le 7$$; kết hợp $$N_4 \le N_3$$ suy ra $$N_4 \le 3$$, kéo theo $$N_4, N_5, N_6, N_7 \le 3$$. Do đó:

$$N_1 + N_2 + N_3 + N_4 + N_5 + N_6 + N_7 \le 9 + 7 + 3 + 3 + 3 = 25.$$

Mỗi cặp cách nhau đúng $$2\,\text{m}$$ được đếm $$2$$ lần trong tổng trên, nên số cặp cách nhau đúng $$2\,\text{m}$$ không vượt quá $$12{,}5$$, tức tối đa là **$$12$$ cặp**. Cách sắp xếp mà Triển Chiêu đề xuất đạt đúng $$12$$ cặp nên là phương án tối ưu.
