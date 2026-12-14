---
layout: pi_article
issue_slug: "tap3-so11"
volume: 3
issue: 11
year: 2019
slug: "tim-hieu-cac-mang-co-lon"
section: "Đường vào Toán học"
title: "Tìm hiểu những bản đồ cỡ lớn"
author: "Étienne Ghys (người dịch: Nguyễn Hoàng Thạch)"
pages: "1–10"
lang: vi
permalink: /pi/tap3-so11/tim-hieu-cac-mang-co-lon/
---

*"Chúng ta sống trong một thế giới kết nối."* Ngoài Facebook, Twitter hay internet, còn rất nhiều mạng khổng lồ khác: bộ não người với hàng tỷ nơ-ron nối nhau qua các sợi trục (*axon*), một vi mạch tích hợp chứa tới một tỷ transistor, mạng tinh thể, mạng xã hội, mạng lưới kinh doanh hay mạng điện thoại. Một thách thức quan trọng của toán học ngày nay là **"vẽ bản đồ"** những thế giới này — tức tìm biểu diễn trực quan giúp hiểu cách thức vận hành của chúng.

---

## 1. Từ bộ não người đến Internet và các ngành khoa học

### Bộ não người
Theo học thuyết nơ-ron (cuối thế kỷ XIX), bộ não là một mạng lưới gồm khoảng $$10^{10}$$ (mười tỷ) nơ-ron, mỗi nơ-ron kết nối với khoảng $$10\,000$$ nơ-ron khác. Năm 1888, Santiago Ramón y Cajal đã vẽ những ký họa đầu tiên về mạng nơ-ron. Trong thập niên 1930, Wilder Penfield kích thích các vùng não bằng điện cực khi phẫu thuật để lập bản đồ *homunculus* ("người tý hon") — một ánh xạ $$f : X \to Y$$ từ não bộ vào cơ thể người. Ngày nay, dù ảnh chụp y học rất chi tiết, ta vẫn chưa nhìn thấy được sự liên kết và cách vận hành tổng thể của mạng nơ-ron.

### Internet và Web
Tại thời điểm bài viết (2010), Web có khoảng $$10^{10}$$ trang mạng (cùng cỡ số nơ-ron não người), nhưng trung bình mỗi trang chỉ liên kết với khoảng $$20$$ trang khác. Những hình vẽ chi tiết toàn bộ internet (1998, hay Dự án Opte 2005) giống như ảnh chụp dưới kính hiển vi — đẹp nhưng không giúp hiểu cách vận hành chung.

Khoảng năm 2000, Broder và cộng sự đề xuất bản đồ ước lượng nổi tiếng gọi là **"Cái nơ"** (*bow-tie*), chia Web thành bốn vùng kích thước tương đương:
- **Vùng trung tâm (SCC — Strongly Connected Core):** khối các trang liên kết dày đặc với nhau.
- **Vùng OUT:** các trang được vùng trung tâm trỏ đến nhiều nhưng ít trỏ ra ngoài.
- **Vùng IN:** các trang trỏ vào vùng trung tâm nhiều nhưng hầu như không được trỏ đến.
- **Vùng cô lập:** các cộng đồng nhỏ ít hoặc không liên kết với vùng trung tâm.

### Các ngành khoa học
Thế kỷ XIX, Auguste Comte sắp xếp các ngành khoa học theo kim tự tháp từ trừu tượng đến cụ thể: Toán học (trên đỉnh), Thiên văn học, Vật lý học, Hóa học, Sinh học, Xã hội học. Ngày nay, bản đồ các ngành khoa học (như dự án *Eigenfactor*) được xây dựng từ cơ sở dữ liệu khoảng $$7000$$ tạp chí khoa học với $$60$$ triệu trích dẫn:
- Lập ma trận $$M(i, j)$$ đếm số bài báo trong tạp chí $$i$$ được trích dẫn bởi tạp chí $$j$$.
- Coi mỗi tạp chí là một vector trong không gian $$7000$$ chiều; tính góc giữa các vector để đo độ gần nhau về chủ đề.
- Phân cụm (*clustering*) thành $$88$$ ngành khoa học, lập ma trận $$88 \times 88$$ mới, rồi biểu diễn thành $$88$$ điểm trên mặt phẳng sao cho khoảng cách phản ánh các góc vừa tính.

---

## 2. Mạng, đồ thị và mô hình ngẫu nhiên Erdős–Rényi

Trong toán học, mỗi mạng được mô tả bởi một **đồ thị** gồm tập các **đỉnh** (nơ-ron, trang web, tạp chí...) và các **cạnh** nối hai đỉnh (liên kết thần kinh, *hyperlink*, trích dẫn...).

Một mô hình toán học kinh điển là **đồ thị ngẫu nhiên Erdős–Rényi**: xét $$n$$ đỉnh và nối mỗi cặp đỉnh bằng một cạnh một cách ngẫu nhiên, độc lập với xác suất $$p$$ (ví dụ $$n = 100$$, $$p = 5/100$$). Tuy nhiên, đồ thị Web không hoàn toàn ngẫu nhiên kiểu Erdős–Rényi mà có cấu trúc riêng.

---

## 3. Định lý Szemerédi (Bổ đề đều Szemerédi)

Với đồ thị có hàng tỷ đỉnh (lại liên tục thay đổi như Web hay não bộ), ta không thể xét từng đỉnh mà chỉ có thể mô tả gần đúng, chẳng hạn với độ chính xác $$1\%$$.

![Đồ thị và Phân hoạch đều theo Định lý Szemerédi](/public/pi/tap3-so11/figures/szemeredi-graph-partition.svg)

Xét hai tập hợp con rời nhau $$A, B$$ của tập đỉnh đồ thị $$G$$. Với $$X \subseteq A$$ và $$Y \subseteq B$$, ký hiệu $$N(X, Y)$$ là số cạnh nối một đỉnh thuộc $$X$$ với một đỉnh thuộc $$Y$$, và $$N(X), N(Y)$$ là số đỉnh của $$X, Y$$. Tỷ số

$$p_{X, Y} = \frac{N(X, Y)}{N(X) N(Y)}$$

được coi là mật độ (hay xác suất) kết nối giữa $$X$$ và $$Y$$. Ta nói $$A$$ và $$B$$ **được kết nối tốt (đều)** với độ chính xác $$1\%$$ nếu tồn tại số $$p_{A, B} \in [0, 1]$$ sao cho với mọi tập con $$X \subseteq A, \, Y \subseteq B$$ "đủ lớn" (chứa ít nhất $$1\%$$ số đỉnh của $$A$$ và $$B$$):

$$0{,}99 \, p_{A, B} \le \frac{N(X, Y)}{N(X) N(Y)} \le 1{,}01 \, p_{A, B}.$$

Một **phân hoạch gần đều** của đồ thị $$G$$ thành $$n$$ phần $$A_1, A_2, \dots, A_n$$ (đôi một rời nhau, hợp lại bằng toàn bộ tập đỉnh) thỏa mãn:

$$\left\lvert N(A_i) - \frac{N(G)}{n} \right\rvert \le 1 \quad \forall i.$$

**Định lý (Szemerédi, thập niên 1970):** *Với mỗi độ chính xác cho trước (ví dụ $$1\%$$), tồn tại một số tự nhiên $$n$$ (chỉ phụ thuộc vào độ chính xác, không phụ thuộc vào kích thước của đồ thị) sao cho mọi đồ thị $$G$$ dù lớn đến đâu đều có một phân hoạch gần đều gồm $$n$$ phần mà hầu hết (ít nhất $$99\%$$) các cặp $$(A_i, A_j)$$ được kết nối tốt với nhau.*

Nhờ định lý này, ta có thể vẽ một "bản đồ" thu gọn gồm $$n$$ điểm đại diện cho $$n$$ cụm $$A_1, \dots, A_n$$, với trọng số $$p_{A_i, A_j}$$ ghi trên đoạn nối giữa $$i$$ và $$j$$, phản ánh cấu trúc tổng thể của mạng khổng lồ với sai số không quá $$1\%$$.

Hai hạn chế thực tiễn đang tiếp tục được nghiên cứu:
1. Số $$n$$ đảm bảo bởi định lý rất lớn (ước lượng của Timothy Gowers cho thấy $$n$$ cỡ nghịch đảo bình phương độ chính xác hoặc lớn hơn).
2. Định lý khẳng định sự *tồn tại*, nhưng việc tìm thuật toán hiệu quả để *xác định* phân hoạch đó trên các đồ thị cực lớn vẫn là bài toán mở thú vị.

## Tài liệu tham khảo

- Lovász, L. *Very large graphs*, `https://arxiv.org/abs/0902.0132`.
- Bonato, A. (2008). *A Course on the Web Graph*, AMS.
- Broder, A. et al. (2000). *Graph structure in the Web*, Computer Networks, 33(1–6), 309–320.
