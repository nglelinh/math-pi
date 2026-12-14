---
layout: pi_article
issue_slug: "tap4-so04"
volume: 4
issue: 4
year: 2020
slug: "cuu-chuong-toan-thuat"
section: "Lịch sử Toán học"
title: "Cửu chương toán thuật và thuật toán Gauss giải hệ phương trình tuyến tính"
author: "Ya-Xiang Yuan (Người dịch: Dương Thị Hoàng Linh)"
pages: "42–45"
lang: vi
permalink: /pi/tap4-so04/cuu-chuong-toan-thuat/
---

*Bài đăng trên Documenta Mathematica, Extra Volume ISMP (2012), 9–14.*

*Cửu chương toán thuật* là một cuốn sách cổ kinh điển của toán học Trung Hoa, được biên soạn qua nhiều thế hệ học giả từ thế kỷ 10 đến thế kỷ 2 trước Công nguyên. Lưu Huy (225–295) đã biên tập, chú giải và xuất bản bộ sách vào năm 263, ghi lại vai trò của Trương Thương (256–152 TCN) và Cảnh Thọ Xương trong việc khôi phục tài liệu cổ sau thời Tần Thủy Hoàng đốt sách.

## Cấu trúc 9 chương của *Cửu chương toán thuật*

1. **Chương 1 (Phương điền):** tính diện tích hình vuông, hình chữ nhật, hình tròn (dùng $$\pi \approx 3$$), hình vành khăn...
2. **Chương 2 (Túc mễ):** các bài toán thu thuế và tỉ lệ quy đổi thóc gạo.
3. **Chương 3 (Suy phân):** bài toán chia tỉ lệ, quy tắc tam suất đơn và kép.
4. **Chương 4 (Thiếu quảng):** quy tắc khai căn bậc hai và bậc ba.
5. **Chương 5 (Thương công):** tính toán kích thước và thể tích trong xây dựng tường thành, đê điều.
6. **Chương 6 (Quân thâu):** bài toán cấp số cộng, làm chung công việc.
7. **Chương 7 (Doanh bất túc):** bài toán dẫn đến phương trình và hệ phương trình tuyến tính.
8. **Chương 8 (Phương trận):** giải hệ phương trình tuyến tính.
9. **Chương 9 (Câu cổ):** đo khoảng cách, chiều cao nhờ định lý Câu Cổ (Pythagore) và tam giác đồng dạng.

## Chương 8 (Phương trận) và phép khử Gauss cổ đại

Chương 8 gồm 18 bài toán giải hệ phương trình tuyến tính (từ 2 đến 5 ẩn; riêng bài toán 13 là hệ vô định 5 phương trình 6 ẩn). Kĩ thuật dùng để giải các hệ này chính là **phương pháp khử**, thường được gọi là *phương pháp khử Gauss* ở phương Tây.

**Bài toán 1.** Lúa được phân loại thành ba hạng: tốt, thường và xấu. Ba bó tốt, hai bó thường và một bó xấu cho 39 đẩu thóc (1 đẩu $$\approx 10$$ lít). Hai bó tốt, ba bó thường và một bó xấu cho 34 đẩu thóc. Một bó tốt, hai bó thường và ba bó xấu cho 26 đẩu thóc. Hỏi mỗi bó lúa tốt, thường, xấu cho bao nhiêu đẩu thóc?

Trong *Cửu chương toán thuật*, các hệ số được xếp theo **cột từ phải sang trái**:

$$\begin{array}{ccc} 1 & 2 & 3 \\ 2 & 3 & 2 \\ 3 & 1 & 1 \\ 26 & 34 & 39 \end{array}$$

Thuật toán bằng que tính (*Vận trù*) thực hiện từng bước:
1. Nhân cột giữa với 3 rồi trừ đi cột phải hai lần để khử phần tử đầu của cột giữa:

$$\begin{array}{ccc} 1 & 2\times 3 & 3 \\ 2 & 3\times 3 & 2 \\ 3 & 1\times 3 & 1 \\ 26 & 34\times 3 & 39 \end{array} \Rightarrow \begin{array}{ccc} 1 & 0 & 3 \\ 2 & 5 & 2 \\ 3 & 1 & 1 \\ 26 & 24 & 39 \end{array}$$

2. Tương tự, nhân cột trái với 3 rồi trừ đi cột phải:

$$\begin{array}{ccc} 1\times 3 - 3 & 0 & 3 \\ 2\times 3 - 2 & 5 & 2 \\ 3\times 3 - 1 & 1 & 1 \\ 26\times 3 - 39 & 24 & 39 \end{array} \Rightarrow \begin{array}{ccc} 0 & 0 & 3 \\ 4 & 5 & 2 \\ 8 & 1 & 1 \\ 39 & 24 & 39 \end{array}$$

3. Nhân cột trái với 5 rồi trừ đi 4 lần cột giữa để khử tiếp:

$$\begin{array}{ccc} 0 & 0 & 3 \\ 4\cdot 5 - 5\cdot 4 & 5 & 2 \\ 8\cdot 5 - 1\cdot 4 & 1 & 1 \\ 39\cdot 5 - 24\cdot 4 & 24 & 39 \end{array} \Rightarrow \begin{array}{ccc} 0 & 0 & 3 \\ 0 & 5 & 2 \\ 36 & 1 & 1 \\ 99 & 24 & 39 \end{array}$$

Từ cột trái, sản lượng mỗi bó lúa xấu là $$\frac{99}{36} = 2\frac{3}{4}$$ đẩu. Thế ngược lên cột giữa:

$$\text{Lúa thường} = \frac{24 - 1 \times 2\frac{3}{4}}{5} = 4\frac{1}{4} \text{ đẩu}.$$

Thế ngược lên cột phải:

$$\text{Lúa tốt} = \frac{39 - 2 \times 4\frac{1}{4} - 1 \times 2\frac{3}{4}}{3} = 9\frac{1}{4} \text{ đẩu}.$$

Nếu xoay các bảng chữ nhật trên ngược chiều kim đồng hồ $$90^\circ$$, ta thu được đúng các ma trận của **phép khử Gauss** cho hệ phương trình tuyến tính:

$$\begin{cases} 3x + 2y + z = 39 \\ 2x + 3y + z = 34 \\ x + 2y + 3z = 26 \end{cases}$$

Điều này chứng tỏ thuật toán khử Gauss đã được phát hiện tại Trung Hoa cổ đại ít nhất 2200 năm trước.

## Tài liệu tham khảo

1. P. Gabriel, *Matrizen Geometrie Lineare Algebra*, Birkhäuser, 1997.
2. G.H. Golub and C.F. Van Loan, *Matrix Computations* (3rd ed.), Johns Hopkins, 1996.
3. J.F. Grcar, *How ordinary elimination became Gaussian elimination*, Historia Mathematica 38(2), 163–218, 2011.
4. J.F. Grcar, *Mathematicians of Gaussian elimination*, Notices of the AMS, 58(6), 782–792, 2011.
5. H. Liu, *Jiu Zhang Suan Shu Zhu* (in Chinese), 263.
6. C.D. Meyer, *Matrix Analysis and Applied Linear Algebra*, SIAM, 2000.
