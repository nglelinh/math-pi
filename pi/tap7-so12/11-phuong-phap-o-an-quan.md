---
layout: pi_article
issue_slug: "tap7-so12"
volume: 7
issue: "12"
year: 2023
slug: "11-phuong-phap-o-an-quan"
section: "Diễn đàn Dạy và Học Toán"
title: "Phương pháp ô ăn quan"
author: "Ngô Quốc Chung, Nguyễn Thị Hiến"
pages: "44–48"
lang: vi
permalink: /pi/tap7-so12/11-phuong-phap-o-an-quan/
---

*Bài viết đạt giải trong kỳ thi Bài giảng Toán học Hoàng Tụy năm 2022, giới thiệu cách tiếp cận trực quan mang tên **phương pháp "Ô ăn quan"** (dùng các ô vuông và thao tác rải sỏi / rải thẻ) để giải từ các bài toán dân gian tiểu học đến các bài toán tập hợp nhiều biến ở THPT.*

![Minh họa phương pháp Ô ăn quan qua bài toán Thuyền to - Thuyền nhỏ](/public/pi/tap7-so12/figures/phuong-phap-o-an-quan.svg)

## 1. Giải các bài toán cổ bằng cách rải sỏi

**Bài toán 1 (Vừa gà vừa chó):** *36 con, 100 chân chẵn.*  
Vẽ $$36$$ ô và chuẩn bị $$100$$ viên sỏi. Rải trước mỗi ô $$2$$ viên sỏi (hết $$72$$ viên), còn dư $$28$$ viên. Rải tiếp mỗi ô thêm $$2$$ viên cho $$14$$ ô. Kết quả: $$14$$ ô có $$4$$ sỏi ($$14$$ con chó) và $$22$$ ô có $$2$$ sỏi ($$22$$ con gà).

**Bài toán 2 (Thuyền to – Thuyền nhỏ):** *Thuyền to chở 6 người, thuyền nhỏ chở 4 người; đoàn 100 người, trên bờ còn 48 người đợi sang, dưới sông có 10 thuyền.*  
Số người đang trên thuyền là $$100 - 48 = 52$$. Vẽ $$10$$ ô, dùng $$52$$ viên sỏi. Rải trước mỗi ô $$4$$ viên (hết $$40$$ viên), còn dư $$12$$ viên; rải thêm mỗi ô $$2$$ viên vào $$6$$ ô. Vậy có **$$6$$ thuyền to** và **$$4$$ thuyền nhỏ**.

**Bài toán 3 (Lợn và gà):** *50 cái đầu, 120 chân.*  
Vẽ $$50$$ ô, rải trước mỗi ô $$2$$ sỏi (hết $$100$$), còn $$20$$ sỏi rải thêm $$2$$ sỏi/ô vào $$10$$ ô. Kết quả: **$$10$$ con lợn** và **$$40$$ con gà**.

**Bài toán 4 (Yêu nhau cau sáu bổ ba):** *17 quả cau bổ thành 100 miếng (yêu bổ 3, ghét bổ 10).*  
Vẽ $$17$$ ô, dùng $$100$$ sỏi. Rải mỗi ô $$3$$ sỏi (hết $$51$$), còn $$49$$ sỏi; rải thêm mỗi ô $$7$$ sỏi vào $$7$$ ô. Kết quả: $$7$$ ô chứa $$10$$ sỏi ($$7$$ quả cau ghét = $$70$$ người ghét) và $$10$$ ô chứa $$3$$ sỏi ($$10$$ quả cau yêu = $$30$$ người yêu).

**Bài toán 6 (Buôn cà phê):** *Trộn 50 kg cà phê gồm loại tốt giá \\$18/kg và loại xấu giá \\$12/kg, tổng trả \\$780.*  
Chọn $$1$$ viên sỏi ứng với \\$6 (là $$\gcd(12, 18)$$), tổng $$780 : 6 = 130$$ viên sỏi cho $$50$$ ô. Mỗi ô nhận $$2$$ sỏi (\\$12) hoặc $$3$$ sỏi (\\$18). Rải trước mỗi ô $$2$$ sỏi hết $$100$$ viên, dư $$30$$ viên rải thêm $$1$$ viên vào $$30$$ ô. Vậy có **$$30\text{ kg}$$ cà phê tốt** và **$$20\text{ kg}$$ cà phê xấu**.

## 2. Mở rộng sang các bài toán tập hợp nhiều biến (rải thẻ)

**Bài toán 7 (Lớp 5A thi 3 bài toán):** *Lớp 5A có 35 học sinh. Có 20 em giải được bài 1, 14 em giải được bài 2, 10 em giải được bài 3; 2 em giải được bài 1 & 2, 5 em giải được bài 2 & 3, 6 em giải được bài 1 & 3, 1 em giải cả 3 bài; mọi em giải được bài 3 đều làm thêm được ít nhất 1 bài khác. Hỏi có bao nhiêu em không dự thi?*

*Giải bằng rải thẻ.* Vẽ $$35$$ ô ứng với $$35$$ học sinh. Chuẩn bị $$20$$ thẻ `B1`, $$14$$ thẻ `B2`, $$10$$ thẻ `B3`:
- Rải $$20$$ thẻ `B1` vào $$20$$ ô đầu.
- Rải $$2$$ thẻ `B2` vào $$2$$ ô đã có `B1` và $$12$$ thẻ `B2` vào $$12$$ ô trống tiếp theo (tổng đã dùng $$32$$ ô).
- Rải $$10$$ thẻ `B3`: $$1$$ thẻ vào ô đã có cả `B1, B2`; $$5$$ thẻ vào ô chỉ có `B1`; $$4$$ thẻ còn lại vào ô chỉ có `B2` (vì mọi em làm bài 3 đều làm thêm ít nhất 1 bài khác).
- Sau khi rải hết thẻ, còn lại đúng **$$3$$ ô trống** $$\implies$$ có **$$3$$ học sinh** không dự thi!

**Bài toán 8 (100 đại biểu hội nghị):** *Mỗi đại biểu nói 1 hoặc 2 trong 3 thứ tiếng Anh (`A`), Pháp (`P`), Nga (`N`). Có 39 người chỉ nói tiếng Anh, 35 người nói tiếng Pháp, 12 người biết 2 thứ tiếng (trong đó 8 người nói Anh & Nga).*

*Giải bằng rải thẻ.* Trên $$100$$ ô: rải $$39$$ thẻ `A` đơn lẻ vào $$39$$ ô; rải $$35$$ thẻ `P` vào $$35$$ ô khác; rải $$8$$ cặp thẻ `AN` vào $$8$$ ô tiếp theo (rời với `P` vì không ai biết cả 3 thứ tiếng). Số ô còn lại là $$100 - 39 - 35 - 8 = \mathbf{18}$$ ô chỉ chứa `N` ($$18$$ người chỉ nói tiếng Nga). Trong $$35$$ ô chứa `P`, có $$12 - 8 = 4$$ ô chứa cặp `AP` hoặc `NP`, nên còn $$35 - 4 = \mathbf{31}$$ người chỉ nói tiếng Pháp.

## 3. Bài tập đề xuất
Bài viết kết thúc với $$10$$ bài tập vận dụng phương pháp ô ăn quan chọn lọc từ các đề kiểm tra và sách giáo khoa Toán 10 mới (*Cánh Diều*, *Chân trời sáng tạo*, *Đại số 10 Nâng cao*), giúp học sinh làm quen tư duy nguyên lý bù trừ một cách trực quan nhất.
