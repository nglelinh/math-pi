---
layout: pi_article
issue_slug: "tap2-so12"
volume: 2
issue: 12
year: 2018
slug: "ly-thuyet-mo-hinh-va-cach-mang-cong-nghiep-lan-thu-tu"
section: "Toán học và Đời sống"
title: "Lý thuyết mô hình và Cách mạng công nghiệp lần thứ tư"
author: "Lê Quyết Thắng"
pages: "3–6"
lang: vi
permalink: /pi/tap2-so12/ly-thuyet-mo-hinh-va-cach-mang-cong-nghiep-lan-thu-tu/
---

*Khoa Công nghệ thông tin, trường Đại học Cần Thơ*

Bốn cuộc cách mạng công nghiệp ra đời đều nhờ vào các đột phá trong nghiên cứu khoa học. Các cuộc Cách mạng công nghiệp từ lần thứ nhất đến lần thứ ba đều dựa trên các nghiên cứu đột phá trong lĩnh vực Vật lý thực nghiệm. Nhưng cuộc Cách mạng công nghiệp lần thứ tư hoàn toàn dựa vào một kết quả toán học thuần túy, được hoàn chỉnh sau hàng chục năm trời — **Lý thuyết mô hình**.

## 1. Mở đầu

Cách mạng công nghiệp lần thứ nhất (1760–1830) tạo ra Xã hội Công nghiệp trên nền tảng Động cơ hơi nước. Cách mạng công nghiệp lần thứ hai (từ 1870 đến nửa đầu Thế kỷ XX) xây dựng Xã hội Điện khí hóa. Cách mạng công nghiệp lần thứ ba (từ 1965 đến nay) tạo ra Xã hội Thông tin nhờ năng lực tính toán của máy tính. Cách mạng công nghiệp lần thứ tư đang hình thành Xã hội Tri thức dựa trên Kết nối vạn vật (IoT) và Trí tuệ nhân tạo (AI), với nền móng là Lý thuyết mô hình (Model Theory).

Lý thuyết mô hình bắt đầu nghiên cứu từ năm 1915 và đến năm 1997 được Wilfrid Hodges tổng hợp hoàn chỉnh. Việc chuyển từ giả thuyết Thế giới đóng (Closed World Assumption) sang Thế giới mở (Open World Assumption) cùng quan niệm chân trị tương đối đã mở đường cho các giải pháp công nghệ khai thác tri thức:

- Biểu diễn tri thức với Logic mô tả;
- Quản trị Hệ tri thức với cấu trúc ba thành phần: Bộ Luật Rbox, bộ Khái niệm Tbox và bộ Xác thực Abox;
- Phân tích Hệ tri thức với Sơ đồ khung tri thức;
- Cài đặt Hệ tri thức với Ngôn ngữ Ontology.

## 2. Lý thuyết mô hình

### 2.1. Những khái niệm đầu tiên

Trong Lý thuyết mô hình, ngôn ngữ biểu diễn $$\mathcal{L}$$ là bộ các ký hiệu gồm ba loại:

- Ký hiệu hàm số: $$f, \dots$$
- Ký hiệu quan hệ: $$R, \dots$$
- Ký hiệu hằng: $$c$$.

Vạn vật $$M$$ là tập hợp tất cả các đối tượng được xem xét (diễn dịch hay giá trị cụ thể của các hằng $$c$$ và các biến $$x$$). Các đối tượng của $$M$$ có thể thay đổi theo thời gian và không gian nên đây là những chân trị tương đối.

Hàm được diễn dịch như ánh xạ $$n$$ ngôi ($$n$$-ary) $$f : M^n \to M$$, còn quan hệ là phép phân lớp các đối tượng trong $$M$$ dạng $$R(x_1, x_2, \dots, x_n)$$ với $$x_1, x_2, \dots, x_n \in M$$. Cặp $$(M, \mathcal{L})$$ được gọi là **cấu trúc của $$M$$** (gọi tắt là cấu trúc $$M$$).

### 2.2. Biểu thức và Cấu trúc mở rộng sơ cấp

**Biểu thức** (term) là một liên kết logic đúng cú pháp giữa các biến $$x$$, ký hiệu hàm, ký hiệu quan hệ và hằng $$c$$ của ngôn ngữ $$\mathcal{L}$$ theo cú pháp Logic bậc một FOL (First Order Logic) với các ký hiệu liên kết $$\land$$ (và), $$\lor$$ (hoặc), $$\neg$$ (phủ định), $$\Rightarrow$$ (suy ra) và các ký hiệu lượng từ $$\exists$$ (tồn tại), $$\forall$$ (với mọi).

Khi một quan niệm mới tồn tại trong thực tế, ta có thể mở rộng cấu trúc $$M$$ bằng cách thêm quan niệm đó như một đối tượng mới, gọi là **Cấu trúc mở rộng sơ cấp** của $$M$$. Nguyên lý Thế giới mở chính là việc không giới hạn mở rộng ngôn ngữ và mở rộng cấu trúc.

### 2.3. Công thức và Thỏa đúng

**Công thức** là phương thức diễn đạt mệnh đề chứa biến, tạo từ mối quan hệ giữa các biểu thức khác nhau hoặc ánh xạ $$f$$ từ tập biểu thức đến chính nó. Công thức $$\varphi(x_1, x_2, \dots, x_n)$$ được coi là **thỏa đúng** trên cấu trúc $$M$$ nếu tồn tại $$(x_1, x_2, \dots, x_n) \in M^n$$ để $$\varphi(x_1, x_2, \dots, x_n)$$ là mệnh đề đúng.

### 2.4. Hệ tri thức

Một bộ các mệnh đề chứa biến cần kiểm chứng trên cấu trúc $$M$$ được gọi là một **Học thuyết** $$T$$. Nếu tất cả các mệnh đề thuộc $$T$$ đều thỏa đúng trên $$M$$ thì cặp $$\mathcal{K} = \{T, M\}$$ được gọi là một **Hệ tri thức**.

### 2.5. Học thuyết và Mô hình

Nếu tất cả các công thức của học thuyết $$T$$ đều thỏa đúng trên cấu trúc $$M$$ thì $$M$$ là một **mô hình** của $$T$$. Ý nghĩa của mô hình mang tính tương đối: với học thuyết $$T$$ về Phở có mệnh đề *"Phở ngon có vị ngọt của đường"*, tập đối tượng $$M$$ gồm người dân Nam bộ là mô hình của $$T$$, còn tập $$M'$$ gồm người dân Hà Nội thì không.

### 2.6. Các định lý cơ bản của Lý thuyết mô hình

Phép chứng minh "kéo theo" dạng "$$A \Rightarrow B$$" gồm hai bước:

- **Bước 1 (Suy luận đúng)**: Khẳng định tồn tại dãy hữu hạn các mệnh đề chứa biến thuộc $$T$$:
  $$\varphi_0(x) = \text{"}A = A_0 \Rightarrow A_1\text{"}, \quad \varphi_1(x) = \text{"}A_1 \Rightarrow A_2\text{"}, \quad \dots, \quad \varphi_k(x) = \text{"}A_k \Rightarrow A_{k+1} = B\text{"}.$$
- **Bước 2 (Có ngữ nghĩa)**: Khẳng định tồn tại $$x = x^* \in M$$ sao cho $$\varphi_0(x^*), \varphi_1(x^*), \dots, \varphi_k(x^*)$$ là các mệnh đề đúng.

Các định lý cơ bản:

- **Định lý Truyền âm**: Nếu $$\mathcal{K} = \{T, M\}$$ là một hệ tri thức thì với mọi $$x \in M$$, không thể tìm được mệnh đề chứa biến $$\varphi(x)$$ tự mâu thuẫn (tức mệnh đề $$\forall x \, (x \neq x)$$); với $$\varphi(x)$$ tùy ý thuộc $$T$$, luôn có $$x^*$$ sao cho $$\varphi(x^*)$$ đúng.
- **Định lý Đầy đủ**: Đối với cặp $$\{T, M\}$$, nếu không thể tìm được mệnh đề $$\forall x \, (x \neq x)$$ thì $$M$$ là mô hình của $$T$$, hay $$\mathcal{K} = \{T, M\}$$ là một hệ tri thức.
- **Định lý Tinh gọn**: Nếu tất cả $$N \subset M$$ đều là mô hình của $$T$$ thì $$M$$ là mô hình của $$T$$.

Định lý Tinh gọn cho phép xây dựng kiến trúc của hệ tri thức $$\mathcal{K} = \{T, M\}$$ dưới dạng **Ontology** gồm 3 thành phần:

- **Rbox**: Các mệnh đề của $$T$$ biểu diễn dưới dạng quan hệ hai ngôi trên $$M$$, sắp xếp theo luật RIA (Role Inclusion Axioms).
- **Tbox**: Các mệnh đề của $$T$$ biểu diễn dưới dạng quan niệm (công thức trên $$M$$), sắp xếp theo luật GCI (General Concept Inclusion).
- **Abox**: Toàn bộ các đối tượng của $$M$$ tổ chức thành các Ontology, liên kết với nhau theo các luật từ Tbox và Rbox.

*(Còn tiếp)*
