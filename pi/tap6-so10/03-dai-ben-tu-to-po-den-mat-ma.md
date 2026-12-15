---
layout: pi_article
issue_slug: "tap6-so10"
volume: 6
issue: "10"
year: 2022
slug: "dai-ben-tu-to-po-den-mat-ma"
section: "Đường vào Toán học"
title: "Dải Bện: Từ Tô-pô đến mật mã"
author: "Luis Paris (Dịch: Nguyễn Hoàng Thạch)"
pages: "12–21"
lang: vi
permalink: /pi/tap6-so10/dai-ben-tu-to-po-den-mat-ma/
---

*Nguồn: Images des Mathématiques (CNRS).*

## 1. Mở đầu

Dải bện đã tồn tại từ nhiều thế kỷ trong trang trí và đời sống (tết dây thừng, dây cáp). Bài viết này giới thiệu mô hình toán học của **lý thuyết bện** (*braid theory*) và các ứng dụng trong lý thuyết nút, lý thuyết thuật toán và mật mã học.

## 2. Dải bện trong toán học

Cố định số tự nhiên $$n$$ (chẳng hạn $$n = 4$$). Lấy hai hàng gồm $$n$$ điểm đối diện nhau và nối mỗi điểm ở hàng thứ nhất với một điểm ở hàng thứ hai bằng $$n$$ sợi dây (cọng) sao cho các cọng có thể vắt qua nhau nhưng không được vòng ngược lại. Hai dải bện được xem là giống nhau nếu có thể biến đổi liên tục thành nhau mà không cắt đứt dây.

- **Phép hợp thành**: Nối đuôi hai dải bện $$\alpha$$ và $$\beta$$ cho ta dải bện $$\alpha\beta$$. Chú ý phép hợp thành này nói chung **không giao hoán** ($$\alpha\beta \ne \beta\alpha$$ khi $$n \ge 3$$).
- **Nhóm bện $$B_n$$**: Cùng với dải bện tầm thường (các dây song song không vắt qua nhau) và dải bện đối xứng (ảnh gương), tập các dải bện $$n$$ cọng tạo thành một nhóm, được Emil Artin khởi xướng nghiên cứu từ năm 1925.

## 3. Từ dải bện đến lý thuyết nút

Một **nút** (*knot*) là một vòng dây khép kín trong không gian 3 chiều. Năm 1923, J. W. Alexander chứng minh mọi nút hay cuộn dây đều có thể thu được bằng cách nối hai đầu của một dải bện (tạo thành *dải bện đóng*). Để phân biệt các nút, các nhà toán học dùng các **bất biến nút** (như đa thức Alexander, đa thức Jones — công trình giúp Vaughan Jones giành Huy chương Fields năm 1990).

Ngược lại với bài toán nút, bài toán phân biệt hai dải bện có thuật toán giải quyết hoàn toàn và hiệu quả.

## 4. Từ dải bện đến thuật toán

Mỗi dải bện $$4$$ cọng có thể biểu diễn dưới dạng một **từ** trên bảng chữ cái $$\{a, b, c, A, B, C\}$$ (trong đó $$a, b, c$$ là các bện sơ cấp vắt cọng thứ $$i$$ qua cọng $$i+1$$, còn $$A, B, C$$ là nghịch đảo tương ứng) thỏa mãn các quan hệ Artin:

$$aA = Aa = \varepsilon, \quad bB = Bb = \varepsilon, \quad cC = Cc = \varepsilon, \qquad aba = bab, \quad ac = ca, \quad bcb = cbc.$$

![Đẳng thức cơ bản aba = bab trong nhóm bện](/public/pi/tap6-so10/figures/hinh-02-dai-ben-to-po.svg)

Hai bài toán quyết định trung tâm trong nhóm bện là:
- **Bài toán từ**: Cho hai từ, quyết định xem chúng có biểu diễn cùng một dải bện hay không.
- **Bài toán liên hợp**: Cho hai dải bện $$\alpha, \beta$$, tìm dải bện $$X$$ sao cho $$\alpha X = X \beta$$.

Năm 1969, Frank A. Garside đã giải quyết cả hai bài toán này, mở đường cho lý thuyết **nhóm Garside** hiện đại (do Dehornoy và Paris hệ thống hóa).

## 5. Từ dải bện đến mật mã

Trong **mật mã khóa công khai**, người gửi (Bob) dùng khóa công khai của người nhận (Alice) để mã hóa, và chỉ Alice mới giải mã được bằng khóa bí mật của mình. Dựa trên nhóm bện và nhóm Garside (nơi bài toán từ có thuật toán nhanh, nhưng bài toán liên hợp có độ phức tạp cao), các nhà toán học đã đề xuất những hệ mật mã mới: khóa bí mật là các dải bện $$X, Y$$, khóa công khai là cặp $$(\alpha, \beta)$$ với $$\beta = X\alpha Y$$. Mặc dù một số biến thể ban đầu đã bị phá giải, mật mã trên nhóm Garside vẫn là một hướng nghiên cứu sôi động.
