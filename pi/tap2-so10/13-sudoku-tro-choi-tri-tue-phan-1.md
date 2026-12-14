---
layout: pi_article
issue_slug: "tap2-so10"
volume: 2
issue: 10
year: 2018
slug: "sudoku-tro-choi-tri-tue-phan-1"
section: "Toán của Bi"
title: "Sudoku - trò chơi trí tuệ (Phần 1)"
author: "Trịnh Thị Lộc"
pages: "60-63"
lang: vi
permalink: /pi/tap2-so10/sudoku-tro-choi-tri-tue-phan-1/
---

*Trịnh Thị Lộc*

**Sudoku**, ban đầu có tên gọi là *Number Place*, là một trò chơi điền các số từ 1 đến 9 vào các ô trống của một bảng vuông $$9 \times 9$$ sao cho mỗi hàng, mỗi cột và mỗi bảng con $$3 \times 3$$ đều có đủ các số tự nhiên từ 1 đến 9 (Hình 1).

![Hình 1. Bảng Sudoku 9 × 9 gồm chín bảng con 3 × 3](/public/pi/tap2-so10/figures/sudoku-bang-9x9.svg)

Trò chơi xuất hiện ở Pháp cuối thế kỷ 19, đến năm 1979 xuất hiện trên tạp chí *Dell* ở Mỹ với tên *Number Place*, rồi được Nikoli đưa về Nhật Bản năm 1984 với tên *Suuji wa dokushin ni kagiru* (viết gọn là **Sudoku** bởi Maki Kaji). Trong số báo này, Bi giới thiệu phiên bản **Sudoku hình ảnh** rất thích hợp cho các bé từ 5 đến 7 tuổi.

## Ví dụ 1 (Hình học $$3 \times 3$$)

Vẽ thêm hình vuông, hình tròn hoặc hình tam giác vào các ô trống trong bảng ở Hình 2, sao cho mỗi hình chỉ xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

![Hình 2. Ví dụ 1 Sudoku hình học 3 × 3](/public/pi/tap2-so10/figures/sudoku-vi-du-1.svg)

**Cùng Bi suy luận:** Bắt đầu từ các hàng hoặc cột đã có sẵn 2 hình (chỉ còn 1 ô trống):
- Hàng trên cùng đã có hình tròn và hình vuông $$\implies$$ ô giữa là **hình tam giác**.
- Hàng dưới cùng đã có hình tam giác và hình vuông $$\implies$$ ô cuối là **hình tròn**.
- Cột đầu tiên đã có hình tròn và hình tam giác $$\implies$$ ô giữa là **hình vuông**.
- Tiếp tục xét cột 2 và cột 3 sẽ điền trọn vẹn cả bảng!

## Ví dụ 2 (Trái cây $$3 \times 3$$)

Vẽ thêm quả cam, quả táo hoặc quả chuối vào bảng ở Hình 4 sao cho mỗi loại quả xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

![Hình 4. Ví dụ 2 Sudoku trái cây 3 × 3](/public/pi/tap2-so10/figures/sudoku-vi-du-2.svg)

**Cùng Bi suy luận:** Ở bảng này mỗi hàng và mỗi cột mới chỉ có đúng 1 loại quả. Hãy xét ô ở hàng 2 cột 3:
- Hàng 2 đã có **quả cam** $$\implies$$ ô này không thể là cam.
- Cột 3 đã có **quả chuối** $$\implies$$ ô này không thể là chuối.
- Vậy ô ở hàng 2 cột 3 chắc chắn phải là **quả táo**! Từ đó, các hàng và cột khác đều đã có 2 quả và ta giải tiếp tương tự Ví dụ 1.

## Tự luyện tập

- **Bài 1:** Điền quả đào, quả nho, quả xoài vào bảng $$3 \times 3$$ (ô `(1,1)` có đào, `(3,3)` có nho).
- **Bài 2:** Viết thêm chữ **a**, **b** hoặc **c** vào các ô vuông còn trống trong Hình 9 sao cho mỗi chữ cái chỉ xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

![Hình 9. Sudoku chữ cái 3 × 3](/public/pi/tap2-so10/figures/sudoku-hinh-09-abc.svg)

- **Bài 3 & Bài 4:** Điền bộ 4 hình (kem, bánh, kẹo sữa, kẹo ngọt; hoặc cà chua, dưa chuột, cà rốt, cà tím) vào bảng $$4 \times 4$$.
- **Bài 5:** Viết thêm chữ **a**, **b**, **c** hoặc **d** vào các ô trống trong Hình 12 sao cho mỗi chữ cái xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

![Hình 12. Sudoku chữ cái 4 × 4](/public/pi/tap2-so10/figures/sudoku-hinh-12-abcd.svg)

- **Bài 6:** Vẽ thêm hình tam giác, hình vuông, hình ngũ giác, hình ngôi sao hoặc hình tròn vào các ô trống trong Hình 13 sao cho mỗi loại hình xuất hiện đúng một lần trong mỗi hàng và mỗi cột.

![Hình 13. Sudoku hình học 5 × 5](/public/pi/tap2-so10/figures/sudoku-hinh-13-5x5.svg)
