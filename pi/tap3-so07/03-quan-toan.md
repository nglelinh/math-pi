---
layout: pi_article
issue_slug: "tap3-so07"
volume: 3
issue: 7
year: 2019
slug: "03-quan-toan"
section: "Quán Toán"
title: "Quán Toán (Các nhà toán học nào xuất hiện trên tiền giấy?; Aladdin và nhà thông thái; Chứng minh không lời: Diện tích hình Arbelos)"
author: "Ngô Việt Trung, Quỳnh Lam, Roger B. Nelsen"
pages: "14–20"
lang: vi
permalink: /pi/tap3-so07/03-quan-toan/
---

## Các nhà toán học nào xuất hiện trên tiền giấy?

*Ngô Việt Trung*

Cuối năm 2018, Ngân hàng Anh tuyên bố sẽ chọn chân dung một nhà khoa học đưa lên mặt tờ tiền 50 bảng Anh mới. Hôm 15/7/2019, Giám đốc Ngân hàng Anh công bố họ đã chọn nhà toán học **Alan Turing**, cha đẻ của máy tính hiện đại và là người đóng vai trò chủ chốt trong chương trình giải mã phát xít Đức của Anh trong Chiến tranh Thế giới thứ hai.

Nhân sự kiện này, tác giả điểm lại các nhà toán học từng xuất hiện trên tiền giấy các nước:
- **Niels Henrik Abel** (tờ 500 Kroner của Na Uy, 1948);
- **Carl Friedrich Gauss** (tờ 10 Mark của Đức, 1991);
- **Leonhard Euler** (tờ 10 Francs của Thụy Sỹ, 1979);
- **Georg Vega** (tờ 50 Tolars của Slovenia, 1992 — người soạn các bảng logarithm và hàm lượng giác đầu tiên);
- **Cahit Arf** (tờ 10 Lira của Thổ Nhĩ Kỳ, 2009 — nổi tiếng với bất biến Arf, nửa nhóm Arf và vành Arf);
- Ngoài ra còn có ý tưởng đưa **Andrew Wiles** (người chứng minh Định lý lớn Fermat) lên tờ 20 bảng Anh.

---

## Aladdin và nhà thông thái

*Quỳnh Lam*

Aladdin được $$X$$ đưa tới gặp người thông thái nhất của xứ sở Vô cùng bé để tìm cách tính tổng số tiền vàng nhận được sau $$n$$ ngày (ngày thứ nhất 1 đồng, ngày thứ hai $$\frac{1}{2}$$ đồng, ngày thứ ba $$\frac{1}{3}$$ đồng, ..., ngày thứ $$n$$ là $$\frac{1}{n}$$ đồng).

Nhà thông thái gợi ý vẽ mỗi đồng tiền thành một hình chữ nhật có bề rộng $$1$$ và chiều cao lần lượt là $$1, \frac{1}{2}, \frac{1}{3}, \dots, \frac{1}{n}$$ đặt cạnh nhau trên hệ trục tọa độ, rồi nối các đỉnh bởi đồ thị hàm số $$y = \frac{1}{x}$$. Khi đó, sự chênh lệch giữa tổng điều hòa $$1 + \frac{1}{2} + \dots + \frac{1}{n}$$ và diện tích hình thang cong giới hạn bởi $$y = \frac{1}{x}$$ trên đoạn $$[1; n]$$ không vượt quá $$1$$:
$$0 < \left(1 + \frac{1}{2} + \dots + \frac{1}{n}\right) - \ln n < 1.$$

Kí hiệu $$S(a, b)$$ là diện tích hình thang cong giới hạn bởi đồ thị $$y = \frac{1}{x}$$ trên đoạn $$[a; b]$$ ($$a, b > 0$$). Nếu $$a : b = c : d$$ thì $$S(a, b) = S(c, d)$$, từ đó suy ra tính chất đặc trưng của hàm logarithm:
$$S(1, ab) = S(1, a) + S(a, ab) = S(1, a) + S(1, b).$$
Gọi $$e \approx 2{,}7182\ldots$$ là số sao cho $$S(1, e) = 1$$ ($$e$$ là số siêu việt). Khi đó $$S(1, a) = \log_e a = \ln a$$.

Nhờ công thức xấp xỉ trên, để có được 30 đồng tiền vàng, Aladdin cần khoảng $$e^{30} \approx 10{,}686{,}474{,}581{,}524$$ ngày (tức hơn 29 triệu năm)! Trước khi chia tay, nhà thông thái tiết lộ tên mình: **Leonhard Euler** từ Thụy Sỹ.

### Bài tập (dành cho học sinh THPT)

1. Sử dụng công thức $$\ln a = \int_1^a \frac{1}{x}\,dx$$ ($$a > 0$$) để chứng minh rằng $$\ln(ab) = \ln a + \ln b$$.
2. Trên parabola $$y = x^2$$ lấy hai điểm $$A, B$$.
   - i) Xét điểm $$C$$ trên parabola sao cho tiếp tuyến tới parabola tại $$C$$ song song với $$AB$$. Chứng minh rằng hoành độ của $$C$$ cách đều hoành độ của $$A$$ và $$B$$.
   - ii) Lặp lại quá trình trên với hai điểm $$A, C$$ được điểm $$D$$. Hãy so sánh diện tích tam giác $$ABC$$ và diện tích hai tam giác $$ACD, BCD$$.
   - iii) Hãy dùng (ii) để so sánh diện tích tam giác $$ABC$$ với diện tích phần mặt phẳng chắn bởi cung $$AB$$ và dây cung $$AB$$.

---

## Chứng minh không lời: Diện tích hình Arbelos

*Theo Roger B. Nelsen*

Nhà toán học Ác-si-mét được cho là người đầu tiên nghiên cứu các tính chất toán học của các hình *arbelos*. Một trong số đó là kết quả sau đây (*Cuốn sách về các bổ đề*, Mệnh đề 4, Ác-si-mét):

**Định lí.** *Cho $$P, Q, R$$ là ba điểm nằm trên một đường thẳng, trong đó $$Q$$ nằm giữa $$P$$ và $$R$$. Kẻ các nửa đường tròn đường kính $$PQ, QR, RP$$ cùng nằm trên một phía đối với đường thẳng đã cho. Đường thẳng đi qua $$Q$$ và vuông góc với $$PR$$ cắt nửa đường tròn đường kính $$PR$$ tại $$S$$. Thế thì diện tích của miền giới hạn bởi ba nửa đường tròn (hình arbelos) bằng diện tích của hình tròn đường kính $$QS$$.*

![Chứng minh không lời: Diện tích hình Arbelos bằng diện tích hình tròn đường kính QS](/public/pi/tap3-so07/figures/arbelos-proof-without-words.svg)

**Chứng minh:**
$$A + A_1 + A_2 = B_1 + B_2, \qquad B_1 = A_1 + C_1, \qquad B_2 = A_2 + C_2$$
$$\implies A + A_1 + A_2 = A_1 + C_1 + A_2 + C_2 \implies A = C_1 + C_2 = C.$$
