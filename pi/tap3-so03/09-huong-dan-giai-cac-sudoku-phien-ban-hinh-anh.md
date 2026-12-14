---
layout: pi_article
issue_slug: "tap3-so03"
volume: 3
issue: 3
year: 2019
slug: "09-huong-dan-giai-cac-sudoku-phien-ban-hinh-anh"
section: "Toán của Bi"
title: "Hướng dẫn giải các Sudoku phiên bản hình ảnh"
author: "Lê Huy, Vũ Thị Hà"
pages: "59–63"
lang: vi
permalink: /pi/tap3-so03/09-huong-dan-giai-cac-sudoku-phien-ban-hinh-anh/
---

*(Xem Tạp chí Pi tập 2, số 10, tháng 10/2018)*

Qua *Tạp chí Pi* tập 2, số 10, Bi đã cùng các bé tìm hiểu và trải nghiệm việc giải các Sudoku hình ảnh, và chúng mình đã mang về nhà sáu Sudoku để tự giải. Trong bài này, Bi sẽ trao đổi với các bé về cách suy luận để giải sáu Sudoku ấy.

Trước hết, chúng mình cùng nhắc lại hai nguyên tắc chính:
1. Với mỗi ô còn trống, phải cân nhắc các khả năng điền rồi lựa chọn hình thích hợp. Ô trống nằm ở hàng hay cột nào đã có nhiều hình được điền sẽ có ít khả năng cần cân nhắc nhất.
2. Sẽ xác định được hình nằm ở một ô bất kỳ, nếu biết các hình nằm trong hàng và trong cột chứa ô đó.

Quy trình giải:
- Trước hết, quan sát bảng để tìm những hàng, cột đã có nhiều hình được điền nhất;
- Căn cứ vào các hình đã có ở hàng và cột đó để điền hình thích hợp vào ô trống.

![Minh họa Bài 1 và Bài 2 Sudoku 3x3](/public/pi/tap3-so03/figures/sudoku-3x3-examples.svg)

## Bài 1 (Bảng $$3 \times 3$$ quả đào, quả nho, quả táo)
*Đề bài:* Vẽ thêm quả đào, quả nho hoặc quả táo vào các ô vuông còn trống trong bảng ở Hình 1 (hàng 1 cột 1 có **Đào**, hàng 3 cột 3 có **Nho**), sao cho mỗi loại quả xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

*Suy luận:*
- Ô góc trên cùng bên phải (hàng 1, cột 3) nằm cùng hàng với Đào và cùng cột với Nho, nên ô đó phải là **Táo**.
- Từ đó, hàng 1 đã có Đào và Táo nên ô giữa hàng 1 (hàng 1, cột 2) là **Nho**; cột 3 đã có Táo và Nho nên ô giữa cột 3 (hàng 2, cột 3) là **Đào**.
- Tiếp theo, ô chính giữa bảng (hàng 2, cột 2) nằm cùng hàng với Đào và cùng cột với Nho nên phải là **Táo**. Các ô còn lại điền nốt dễ dàng!

## Bài 2 (Bảng $$3 \times 3$$ các chữ cái $$a, b, c$$)
*Đề bài:* Viết thêm chữ $$a, b$$ hoặc $$c$$ vào các ô trống (hàng 1 cột 1 là $$a$$, hàng 3 cột 3 là $$a$$), sao cho mỗi chữ cái xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

*Suy luận:* Hai ô góc trên phải (hàng 1, cột 3) và góc dưới trái (hàng 3, cột 1) đều không thể là $$a$$, nên chỉ có thể là $$b$$ hoặc $$c$$. Tuy nhiên, chúng không thể giống nhau (vì nếu cùng là $$b$$ hoặc cùng là $$c$$ thì hai ô ở hàng 2 cột 1 và hàng 2 cột 3 sẽ buộc phải giống nhau, vi phạm quy tắc hàng giữa). Do đó, ta chia hai phương án thử: hoặc (hàng 1 cột 3 là $$b$$, hàng 3 cột 1 là $$c$$), hoặc ngược lại, rồi điền tiếp các hàng, cột đã có 2 chữ.

## Bài 3 (Bảng $$4 \times 4$$ que kem, bánh, kẹo sữa, kẹo ngọt)
*Suy luận:* Chỉ cần áp dụng trực tiếp quy trình tìm hàng/cột đã có 3 hình được điền để xác định ngay hình còn thiếu, lần lượt điền kín cả bảng.

## Bài 4 (Bảng $$4 \times 4$$ cà chua, dưa chuột, cà rốt, cà tím)
*Suy luận:*
- Hàng trên cùng đã có 3 loại (cà chua, cà rốt, dưa chuột) nên ô trống còn lại ở hàng trên cùng là **cà tím**.
- Ở cột thứ 3 từ trái sang, hai ô trống còn lại là cà chua và dưa chuột. Vì hàng chứa ô 1 đã có cà chua nên ô 1 phải là **dưa chuột**, và ô 2 là **cà chua**.
- Tương tự ở cột ngoài cùng bên phải, hai ô trống là cà chua và cà tím; vì hàng chứa ô 3 đã có cà tím nên ô 3 là **cà chua**, ô 4 là **cà tím**. Các ô còn lại suy ra ngay lập tức.

## Bài 5 (Bảng $$4 \times 4$$ các chữ cái $$a, b, c, d$$)
*Hướng dẫn giải:* Áp dụng suy luận tương tự Bài 4 cho cột ngoài cùng bên trái, cột ngoài cùng bên phải, hàng dưới cùng và hàng trên cùng, sau đó điền nốt hai ô trống còn lại.

## Bài 6 (Bảng $$5 \times 5$$ tam giác, vuông, ngũ giác, ngôi sao, tròn)
*Hướng dẫn giải:*
- Hàng trên cùng, cột ngoài cùng bên trái và cột ngoài cùng bên phải đều đã có 4 hình được điền, nên ta điền ngay được các ô trống ở đó.
- Tiếp theo, hàng thứ 2 từ dưới lên và cột chính giữa lần lượt có đủ 4 hình, giúp xác định tiếp các ô trống ở đó.
- Cuối cùng chỉ còn 6 ô trống (2 ô ở hàng dưới cùng, 2 ô ở hàng thứ 3 từ dưới lên, 2 ô ở hàng thứ 2 từ trên xuống), giải hoàn toàn tương tự như Bài 4 và Bài 5.
