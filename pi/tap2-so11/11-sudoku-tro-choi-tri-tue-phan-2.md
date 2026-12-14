---
layout: pi_article
issue_slug: "tap2-so11"
volume: 2
issue: 11
year: 2018
slug: "11-sudoku-tro-choi-tri-tue-phan-2"
section: "Toán của Bi"
title: "Sudoku – trò chơi trí tuệ (Phần 2)"
author: "Trịnh Thị Lộc"
pages: "59–63"
lang: vi
permalink: /pi/tap2-so11/11-sudoku-tro-choi-tri-tue-phan-2/
---

Tiếp nối phần 1 (Sudoku phiên bản hình ảnh dành cho các bạn nhỏ), phần 2 giới thiệu phiên bản nguyên thủy của trò chơi **Sudoku số** dành cho học sinh từ 7 tuổi trở lên.

![Bảng Sudoku 4x4 và các vùng 2x2](/public/pi/tap2-so11/figures/sudoku-4x4-grid.svg)

## Luật chơi Sudoku $$4 \times 4$$

Bảng gồm $$4 \times 4 = 16$$ ô vuông, chia thành bốn **vùng** kích thước $$2 \times 2$$. Nhiệm vụ của người chơi là điền các số $$1, 2, 3, 4$$ vào các ô trống sao cho:
1. Mỗi **hàng** có đủ bốn số $$1, 2, 3, 4$$ (không lặp lại).
2. Mỗi **cột** có đủ bốn số $$1, 2, 3, 4$$ (không lặp lại).
3. Mỗi **vùng $$2 \times 2$$** có đủ bốn số $$1, 2, 3, 4$$ (không lặp lại).

## Chiến lược suy luận loại trừ

- **Bước 1:** Tìm hàng, cột hoặc vùng $$2 \times 2$$ đã có sẵn nhiều số nhất (ví dụ đã có 3 số thì ô còn lại xác định duy nhất).
- **Bước 2:** Sử dụng phương pháp loại trừ chéo: nếu một số đã xuất hiện ở hàng hoặc cột đi qua một vùng, nó không thể nằm ở các ô tương ứng trong vùng đó, giúp xác định vị trí duy nhất cho số ấy.
- **Mở rộng:** Sau khi thành thạo bảng $$4 \times 4$$ (Bài 1–5), các em có thể thử sức với bảng $$6 \times 6$$ (6 vùng $$2 \times 3$$) và bảng tiêu chuẩn $$9 \times 9$$ (9 vùng $$3 \times 3$$).
