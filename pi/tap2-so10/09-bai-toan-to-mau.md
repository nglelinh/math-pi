---
layout: pi_article
issue_slug: "tap2-so10"
volume: 2
issue: 10
year: 2018
slug: "bai-toan-to-mau"
section: "Quán Toán"
title: "Bài toán tô màu"
author: "Hà Huy Khoái"
pages: "49-52"
lang: vi
permalink: /pi/tap2-so10/bai-toan-to-mau/
---

*Hà Huy Khoái*

## Khi “toán học nghiệp dư” có thể chiến thắng “chuyên nghiệp”

Có nhiều bài toán nổi tiếng của toán học mà trong quá trình nghiên cứu nó, nhiều nhà toán học nghiệp dư, sinh viên, thậm chí người hoàn toàn xa lạ với toán học lại có những phát kiến đột phá. Ví dụ kinh điển là bà nội trợ **Marjorie Rice**, người đã phát hiện ra 5 trong tổng số 15 loại ngũ giác có thể lát kín mặt phẳng (xem *Tạp chí Pi* Tập 2, số 2.2018).

Ví dụ tiếp theo xảy ra vào ngày 8 tháng 4 năm 2018, khi nhà y sinh học **Aubrey de Grey** có thành tựu đột phá trong **Bài toán tô màu các điểm trên mặt phẳng** (Bài toán Hadwiger–Nelson).

## Bài toán Hadwiger–Nelson

Nhắc lại *Bài toán bốn màu* nổi tiếng cho bản đồ phẳng (được Kenneth Appel và Wolfgang Haken chứng minh năm 1976 với sự trợ giúp của máy tính). Năm 1950, sinh viên Edward Nelson đặt câu hỏi:

> *Cần ít nhất bao nhiêu màu để tô tất cả các điểm của mặt phẳng, sao cho hai điểm tùy ý cách nhau đúng một đơn vị (chẳng hạn 1 cm) có màu khác nhau?*

Cho đến năm 1962, người ta chỉ biết số màu ít nhất cần thiết thuộc tập hợp $$\{4, 5, 6, 7\}$$:
- **9 màu là đủ:** Chia mặt phẳng thành lưới ô vuông cạnh $$0{,}51\text{ cm}$$ và tô tuần hoàn mỗi khối $$3 \times 3$$ bằng 9 màu khác nhau (Hình 1).
- **7 màu là đủ:** Tô mặt phẳng theo “lưới tổ ong” các lục giác đều có đường kính nhỏ hơn 1 một chút (Hình 2).

![Hình 1. Tô mặt phẳng bằng 9 màu theo lưới ô vuông](/public/pi/tap2-so10/figures/to-mau-luoi-vuong-9-mau.svg)

![Hình 2. Tô mặt phẳng bằng 7 màu theo lưới tổ ong](/public/pi/tap2-so10/figures/to-mau-luoi-luc-giac-7-mau.svg)

- **Ít nhất 4 màu:** Ví dụ đồ thị 7 đỉnh của Hadwiger (con thoi Moser, Hình 4) gồm hai hình thoi cạnh 1 là $$ABCD$$ và $$AEGF$$ ghép với nhau sao cho $$DG = 1$$. Dễ thấy đồ thị này có các cạnh độ dài 1 và không thể tô bằng 3 màu.

![Hình 4. Đồ thị Hadwiger (con thoi Moser) cần ít nhất 4 màu](/public/pi/tap2-so10/figures/to-mau-hadwiger-7-dinh.svg)

## Đột phá của Aubrey de Grey (2018)

Trong suốt 55 năm, tập hợp giá trị khả dĩ $$\{4, 5, 6, 7\}$$ không hề bị thu hẹp thêm. Ngày 8/4/2018, nhà sinh học Aubrey de Grey (người nổi tiếng với nghiên cứu chống lão hóa) công bố một đồ thị khoảng 1.581 đỉnh (ban đầu là 20.425 đỉnh rồi rút gọn dần xuống 1.567 và bổ sung 18 đỉnh sau kiểm tra) có mọi cạnh dài đúng 1 đơn vị nhưng **không thể tô bằng 4 màu**. Như vậy, số màu tối thiểu chỉ còn nằm trong tập $$\{5, 6, 7\}$$.

Ngay sau đó, theo gợi ý của Terence Tao, de Grey đưa bài toán lên Polymath Projects để tìm đồ thị nhỏ hơn; kết quả tốt nhất tiếp theo thuộc về Marijn Heule (Đại học Texas) với đồ thị gồm **826 đỉnh**.

---

*P.S. Tác giả cảm ơn Giáo sư Đàm Thanh Sơn đã gợi ý giới thiệu vấn đề này cho Tạp chí Pi. Bài viết dựa trên website “N+1” (`https://nplus1.ru/`).*
