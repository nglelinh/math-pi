---
layout: pi_article
issue_slug: "tap3-so04"
volume: 3
issue: 4
year: 2019
slug: "sandwich-sudoku"
section: "Toán của Bi"
title: "Sandwich Sudoku"
author: "Hà Anh"
pages: "51-53"
lang: vi
permalink: /pi/tap3-so04/sandwich-sudoku/
---

*Tác giả: Hà Anh*

---

Tiếp nối bài viết *“Sudoku – trò chơi trí tuệ. Phần 2”* (Tạp chí Pi tập 2, số 11, tháng 11.2018, trang 59–63), bài viết này giới thiệu một biến thể thú vị hơn của Sudoku số: **Sandwich Sudoku**.

## Luật chơi Sandwich Sudoku

Ngoài yêu cầu quen thuộc của Sudoku số (mỗi hàng, mỗi cột và mỗi vùng $$2 \times 2$$ đều chứa các số $$1, 2, 3, 4$$ đúng một lần), **Sandwich Sudoku** bổ sung thêm điều kiện:

> *Tổng của các số được điền ở các ô nằm giữa (bị kẹp giữa) ô có số nhỏ nhất ($$1$$) và ô có số lớn nhất ($$4$$) trong một hàng hoặc cột phải bằng số ghi ở bên ngoài hàng hoặc cột ấy.*
> *(Quy ước: tổng của không số bằng $$0$$; tổng của một số bằng chính số ấy.)*

![Ví dụ Sandwich Sudoku và 4 vùng 2x2](/public/pi/tap3-so04/figures/sandwich-sudoku-vi-du.svg)

Ví dụ trên bảng ở Hình 1:
- **Hàng 2:** Giữa số $$4$$ và số $$1$$ có đúng một ô là số $$3$$, khớp với số $$3$$ ghi ngoài hàng.
- **Hàng 3:** Không có ô nào giữa số $$1$$ và số $$4$$, nên tổng bằng $$0$$, khớp với số $$0$$ ghi ngoài hàng.
- **Cột 4:** Giữa số $$4$$ và số $$1$$ có hai ô là $$2$$ và $$3$$, tổng bằng $$2 + 3 = 5$$, khớp với số $$5$$ ghi ngoài cột.

---

## Câu đố mẫu và hướng dẫn suy luận

**Câu đố:** Hãy điền các số $$1, 2, 3, 4$$ vào các ô vuông còn trống trong bảng ở Hình 3 để thu được một Sandwich Sudoku.

![Câu đố mẫu Hình 3 và đáp án Hình 9](/public/pi/tap3-so04/figures/sandwich-sudoku-giai.svg)

**Các bước suy luận:** *(hàng đếm từ trên xuống, cột đếm từ trái qua phải)*

1. **Hàng 1:** Tổng kẹp giữa bằng $$0$$ nên $$1$$ và $$4$$ phải đứng cạnh nhau. Vì ô $$(1,1)$$ là $$1$$, suy ra ô $$(1,2)$$ phải là $$4$$.
2. **Hàng 3:** Tổng kẹp giữa bằng $$5 = 2 + 3$$ nên giữa $$1$$ và $$4$$ có đúng hai ô; chúng phải nằm ở hai đầu hàng (cột 1 và cột 4). Vì cột 1 đã có $$1$$ ở hàng 1, suy ra ô $$(3,1)$$ là $$4$$ và ô $$(3,4)$$ là $$1$$.
3. **Hàng 4:** Tổng kẹp giữa bằng $$0$$ nên $$1$$ và $$4$$ đứng cạnh nhau. Vì cột 1 và cột 4 đã có $$1$$, nên $$1$$ chỉ có thể ở cột 2 hoặc cột 3. Nếu $$1$$ ở cột 3 thì vùng $$2 \times 2$$ góc dưới-phải sẽ có hai số $$1$$ (vô lý). Vậy ô $$(4,2)$$ là $$1$$, và vì cột 1 đã có $$4$$ nên ô $$(4,3)$$ là $$4$$.
4. **Cột 3:** Tổng kẹp giữa là $$2 \ne 0$$ và cũng không thể bằng $$2 + 3 = 5$$, nên giữa $$1$$ và $$4$$ có đúng một ô chứa số $$2$$. Suy ra ô $$(2,3)$$ là $$1$$ và ô $$(3,3)$$ là $$2$$.
5. Hoàn thiện các ô còn lại theo quy tắc Sudoku thông thường, ta được bảng đáp án ở Hình 9.

---

## Thử thách dành cho bạn

Hãy điền các số $$1, 2, 3, 4$$ vào các ô còn trống trong các bảng ở Hình 10, Hình 11 và Hình 12 để thu được một Sandwich Sudoku:

![Các bài tập Sandwich Sudoku: Hình 10, Hình 11, Hình 12](/public/pi/tap3-so04/figures/sandwich-sudoku-bai-tap.svg)
